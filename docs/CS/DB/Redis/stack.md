## Introduction

> [!IMPORTANT]
> 版本基线 **Redis 8.12.2** 与随其分发的 **Stack 模块**（modules.yaml 里 pin 的是 `redisjson v8.12.0`、`redistimeseries v8.12.0`）。本页讲最常被直接当"数据类型"用的这两个：命令清单、路径语义、chunk 布局与写入约束都以 `modules/` 下的 pinned 源码为准。
> 模块**加载机制**（`RedisModule_OnLoad`、注册流程、卸载闸门）见 [module](/docs/CS/DB/Redis/module.md)；查询引擎与向量检索见 [RediSearch](/docs/CS/DB/Redis/RediSearch.md)；布隆/布谷鸟见 [BloomFilter](/docs/CS/DB/Redis/struct/BloomFilter.md)。

两者的共同点是：**它们不是新的编码，而是给"一个 key"新增了模块自定义类型**。所以过期、淘汰、ACL、复制、RDB/AOF 这些机制对它们照常生效，坑都集中在各自的数据模型语义上。

| 模块 | pin 版本 | 产物 | 类型名 | 本页覆盖 |
| :-- | :-- | :-- | :-- | :-- |
| RedisJSON | `redisjson v8.12.0` | `rejson.so` | `ReJSON-RL` | JSONPath 方言、命令分组、合并与类型 |
| RedisTimeSeries | `redistimeseries v8.12.0` | `redistimeseries.so` | `TSDB-TYPE` | chunk 布局、压缩、写入单调性、规则与查询 |
| RediSearch | `redisearch v8.12.1` | `redisearch.so` | — | 见 [RediSearch](/docs/CS/DB/Redis/RediSearch.md) |
| RedisBloom | `redisbloom v8.12.0` | `redisbloom.so` | — | 见 [BloomFilter](/docs/CS/DB/Redis/struct/BloomFilter.md) |

## Module Type Semantics

先把"模块键"这个身份讲清楚，后面两个模块的行为都由它决定。

类型名必须**恰好 9 个字符**（64 符号集、每字符 6 bit，共 54 bit）+ 低 10 bit 的 `encver`——`ReJSON-RL` 与 `TSDB-TYPE` 都是 9 字符，这不是巧合。注册走 `RedisModule_CreateDataType(ctx, "TSDB-TYPE", TS_LATEST_ENCVER, &tm)`，`encver` 是模块自己的版本号，**跨版本读 RDB 时的兼容判断由模块实现**（Redis 只负责把 `encver` 传回去）。

| 行为 | 模块键的实际表现 | 影响 |
| :-- | :-- | :-- |
| `TYPE` | 返回模块类型名（`ReJSON-RL` / `TSDB-TYPE`） | 客户端要按名字分支，不能当成 `string` |
| `OBJECT ENCODING` | 返回 `raw` | 模块对象是 `createObject(OBJ_MODULE, mv)`，encoding 被置为 `OBJ_ENCODING_RAW`；`strEncoding` 没有模块分支，所以这**不代表它是字符串** |
| `MEMORY USAGE` | `zmalloc_size(obj) + moduleGetMemUsage(...)` | 走模块实现的 `mem_usage2` 回调；不准的地方在模块侧，不在 Redis 侧 |
| RDB / AOF | 模块自定义序列化（`rdb_save` / `rdb_load` / `aof_rewrite`） | 目标实例**必须加载同名同类型模块**，否则整键读不出来 |
| 复制 | 命令按普通写命令传播 | 模块命令不声明写标志就不会传播——这是模块最常犯的错，见 [module](/docs/CS/DB/Redis/module.md) |
| 过期 / 淘汰 | 与内置类型一致 | 模块可实现 `free_effort` 与 `defrag` 回调，但不实现也能正常淘汰 |

`TYPE` 与 `OBJECT ENCODING` 这两条合起来解释了一个高频困惑：一个 JSON 键 `TYPE` 是 `ReJSON-RL`、`OBJECT ENCODING` 却是 `raw`，两个都不等于"字符串"，但都不影响它被 `EXPIRE`、被 LRU 淘汰、被 `DUMP` 导出。

## RedisJSON

JSON 的行为差异几乎全部来自**路径写法**，而不是命令本身。

| 写法 | 名称 | 返回形状 | 用途 |
| :-- | :-- | :-- | :-- |
| `$.a.b` | JSONPath | **数组**（即使只匹配一个） | 需要明确"可能多值"的读写 |
| `.a.b` / 空 | legacy path | 单值，多值时报错 | 老客户端兼容；`JSON.GET` 默认整键 |

两条路径的分流在编译期就定死了：`Path::is_legacy()` 的实现只有一行 `self.fixed_path.is_some()`——能编译成"固定路径"的（不含 `$` 前缀的简单 `.a.b`）走 legacy，其余都进 JSONPath 求值器。**同一条命令在两种路径下回复结构不同**，这是客户端反序列化报错最常见的原因。

`JSON.GET` 的格式化选项：

```text
JSON.GET <key>
        [INDENT indentation-string]
        [NEWLINE line-break-string]
        [SPACE space-string]
        [FORMAT {STRING|EXPAND1|EXPAND}]      /* default is STRING */
        [path ...]
```

`FORMAT STRING` 返回一段 JSON 文本；`EXPAND` / `EXPAND1` 直接把 JSON 展开成 RESP 结构（配合 RESP3 更自然）。这条路径绕过了"客户端再解析一次 JSON"的开销，但也绕过了"文本可 diff"的好处。注意 `INDENT` / `NEWLINE` / `SPACE` **只影响回复格式，不影响存储**——存储里从来没有空白的痕量。

### Path Dialect

8.12 的 JSONPath 是一套用 pest 文法（`json_path/src/grammar.pest`）实现的完整方言，比很多客户端库自带的子集要宽。段类型：

| 段 | 写法 | 说明 |
| :-- | :-- | :-- |
| 字段 | `.a` / `["a"]` | 字段名可含 `- _ / : $ ^ # %` 等；带 `~` 的字段只能用 `["a~b"]` |
| 通配 | `.*` / `[*]` | 对象取全部成员、数组取全部元素 |
| 递归下降 | `..a` / `..*` / `..[0]` | 深度优先遍历全部后代再匹配 |
| 切片 | `[0:5]` / `[0:5:2]` / `[:3]` / `[-1:]` | 三段式，step 可省 |
| 多下标 | `[1,3]` / `["a","b"]` | 并集，不要求连续 |
| 过滤 | `[?<expr>]` | 见下表 |

过滤器表达式能用的东西比想象的多（`grammar.pest` 的 `op` / `filter` 规则）：

| 类别 | 写法 |
| :-- | :-- |
| 比较 | `==` `!=` `<` `<=` `>` `>=` |
| 正则匹配 | `=~`，如 `[?@.name =~ "a.*"]` |
| 集合成员 | `in` / `nin`，如 `[?@.tag in ["a","b"]]` |
| 集合关系 | `subsetof` / `anyof` / `noneof`，两侧都是数组 |
| 尺寸与空 | `sizeof`（别名 `size`）、`empty`，作用于数组或字符串 |
| 逻辑 | `&&` `\|\|` `!`，`!` 结合更紧 |
| 算术 | `+ - * / %`，`*` `/` `%` 优先于 `+` `-` |
| 函数 | `length(@)`、`match(@.s, "a.*")` 等过滤器函数 |
| 后缀方法 | `$.arr.length()`、`$.arr.index(2)`、`$.obj.keys()` |
| 取键 | `$.obj~` / `$~`，输出对象的成员名 |
| 字面量操作数 | `?@==[1]`、`?@=={"a":1}` |

四个必须记的边界：

- **算术运算符必须带空格**。字段名的字符集本身就吃 `+ - / %`，所以 `@.a+1` 是一个叫 `a+1` 的字段，`@.a + 1` 才是加法。这条写错不报错，只是静默匹配不到东西。
- **纯词操作符不能当首个路径段**。`$in`、`@size` 不再解析成"取 `in` 字段"，要用 `$.in` / `$["size"]`。
- **嵌套深度上限 128**（`select_value.rs` 的 `MAX_DEPTH`）。构造深层嵌套文档时超了会报错而不是截断。
- **空白只认空格**（文法里 `WHITESPACE = " "`），换行与 tab 不进忽略集。

顶层本身就是一条算术表达式（`query = arith_expr`），所以 `$.a + $.b` 这类**投影表达式**是合法的——它返回计算结果而不是路径值。这一层能力常被忽略，但它意味着"在服务端做简单算术"不需要脚本。

### Command Groups

| 组 | 命令 | 要点 |
| :-- | :-- | :-- |
| 整体读写 | `JSON.SET`、`JSON.GET`、`JSON.MGET`、`JSON.MSET`、`JSON.DEL`、`JSON.TYPE` | `SET` 支持 `NX`/`XX`；`TYPE` 返回 `object/array/string/integer/number/boolean/null` |
| 对象 | `JSON.OBJKEYS`、`JSON.OBJLEN`、`JSON.MERGE` | `MERGE` 是 RFC 7396 式合并 |
| 字符串 | `JSON.STRAPPEND`、`JSON.STRLEN` | 只能作用于字符串节点 |
| 数值 | `JSON.NUMINCRBY`、`JSON.NUMMULTBY`、`JSON.NUMPOWBY` | 整数溢出会被识别，浮点按 double |
| 数组 | `JSON.ARRAPPEND`、`JSON.ARRINDEX`、`JSON.ARRINSERT`、`JSON.ARRLEN`、`JSON.ARRPOP`、`JSON.ARRTRIM` | `ARRINSERT` 的 index 支持负数；超界报错而非截断 |
| 布尔/清空 | `JSON.TOGGLE`、`JSON.CLEAR` | `CLEAR` 是把容器清空、字符串置空，**不删键** |
| 互操作 | `JSON.RESP`、`JSON.DEBUG` | `RESP` 把 JSON 树映射成 RESP2/RESP3 类型；`DEBUG MEMORY <key> [path]` 给子树的内存估算 |

`JSON.MERGE` 的语义值得单独记：它按 RFC 7396 合并，**目标里显式写 `null` 表示删这个键**，而不是"设成 null"。所以"我只想改一个字段"用 `MERGE` 是安全的，"我要把某字段清空"必须用 `CLEAR` 或删键重写。它的 `FORMAT` 有 `STRING`/`JSON`/`BSON` 三种。

性能上的本质约束只有一条：**文档是整体读写的**。`JSON.SET` 一个新值要整棵替换，`JSON.GET` 要把命中的子树序列化成文本，没有"只更新某个字段的索引"，也没有二级结构。所以单个 JSON key 适合"整体取出、整体写回"的配置/档案类数据，不适合"高频改一个计数器字段"——后者用 Hash 或独立 key 更划算。

### Memory and Concurrency

JSON 键的内存远大于同一份数据的文本长度：文档在内存里是带类型标记的树，每个对象成员、数组元素都是独立节点，而不是一段字符串。测占比要用 `JSON.DEBUG MEMORY <key> [path]` 看子树，`STRLEN` 或序列化后的文本长度只能当"数据量"的粗略指标。

`JSON.SET` 是整棵替换：旧文档释放、新文档分配，写入瞬间的峰值内存接近**两份之和**。大文档高频整值替换会同时制造 GC 压力和内存毛刺，容量规划要按 2 倍留余量。`JSON.MERGE` 与 `JSON.ARRAPPEND`、`JSON.NUMINCRBY` 这类原地修改只动命中的子树，不会复制整棵树，是改动局部字段的正确工具。

并发上的硬约束是**没有版本号或 CAS**。典型的"读出来—改一个字段—写回去"在三步之间会丢更新，两个客户端各自读到旧值、各自写回，后写的覆盖前写的。要原子性只有三条路：用原地改命令（`NUMINCRBY`、`ARRAPPEND`、`STRAPPEND`）、放进 Lua 脚本、或 `WATCH` + 事务重试。分布式锁也能用，但代价比前三条都高。

与 RediSearch 配合建索引时，索引是异步维护的：

```text
FT.CREATE idx ON JSON PREFIX 1 doc: SCHEMA $.title AS title TEXT $.price AS price NUMERIC
```

字段的路径写在 schema 里（JSONPath），文档变更后由后台线程重新索引，`FT.INFO` 的 `indexing` 反映是否追平。所以"写完立刻搜不到"是正常延迟，不是索引损坏；反过来，大文档高频整值替换会让重索引变成常态开销——这类数据要么改成 Hash 分字段存，要么把被索引的字段独立成 key。

### ACL Categories

RedisJSON 的每条命令都带 `acl_categories: [Read, Single("json")]` 或 `[Write, Single("json")]`，所以 `ACL CAT json` 能列出全部、`+@json` 能整体授权。**`ACL CAT` 的输出取决于已加载模块**——没加载 RedisJSON 时 `json` 分类不存在，脚本里写死 `+@json` 会在加载 ACL 文件时报错。细节见 [acl](/docs/CS/DB/Redis/acl.md)。

## RedisTimeSeries

TimeSeries 的 key 是一串 `(timestamp, value)` 样本，按 chunk 存放、可压缩。它的核心约束只有一条：**同一个 key 的样本必须按时间递增写入**。

```c
"TSDB: timestamp must be equal to or higher than the maximum existing timestamp"
```

这条报错覆盖了绝大多数"写入失败"：补历史数据、乱序上报、时钟回拨，全都撞它。时间戳**相等**是允许的，此时由 `DUPLICATE_POLICY` 决定怎么办。

### Chunk Layout

series 本体很小（`Series` 结构 + key 名 + 标签 + 规则链），样本都躺在 chunk 链里，chunk 用一个 dict 按起始时间索引——所以范围查询是"按 dict 迭代 + 每个 chunk 内顺序/二分"，不是遍历全部样本。

| 项 | 值 | 出处 |
| :-- | :-- | :-- |
| 默认 chunk 大小 | `4096` 字节 | `Chunk_SIZE_BYTES_SECS`，注释写的是 "fills one page 4096" |
| 未压缩每样本 | `sizeof(Sample)`（时间戳 + double） | `chunk.c` 里 `size += sizeof(Sample)` 累加 |
| 压缩编码 | Gorilla 式变长（时间戳 delta-of-delta、值 XOR） | `compressed_chunk.c` |
| chunk 类型字段 | `TS.INFO` 的 `chunkType` | `COMPRESSED` / `UNCOMPRESSED` |
| chunk 计数 | `TS.INFO` 的 `chunkCount`，取 `RedisModule_DictSize(series->chunks)` | `module.c` |

按 4096 字节、每样本 16 字节估算，一个未压缩 chunk 装两百多个样本；压缩后同样字节数能装更多，代价是**随机读要先解压整块**。这就是 `ENCODING` 那行"压缩省内存但随机读要解压"的真实含义：解压粒度是 chunk，不是样本。

`RETENTION` 也不是"到点删数据"。`TS.INFO` 的 `firstTimestamp` 由 `getFirstValidTimestamp` 算，内部是 `minTimestamp = lastTimestamp - retentionTime` 后从 chunk 里往前跳过超窗样本，并把跳过的条数从 `totalSamples` 里减掉。也就是说**保留期是读取期的过滤条件**，物理样本可能还在 chunk 里。规划容量时不要把 `RETENTION` 当"内存会自己回收"的承诺。

### TS.CREATE

| 选项 | 取值 | 默认 | 影响 |
| :-- | :-- | :-- | :-- |
| `RETENTION` | 毫秒 | `0`（永久） | 超过窗口的老样本在读取时被过滤（见上节） |
| `ENCODING` | `COMPRESSED` / `UNCOMPRESSED` | `COMPRESSED` | 压缩省内存但随机读要解压整块 |
| `CHUNK_SIZE` | 字节 | `4096` | 单 chunk 大小；过小导致 chunk 数爆炸，过大导致写放大 |
| `DUPLICATE_POLICY` | `BLOCK` / `FIRST` / `LAST` / `MIN` / `MAX` / `SUM` | `BLOCK` | 时间戳重复时：报错 / 保留旧 / 用新 / 取极值 / 累加 |
| `LABELS` | `label value` 对 | 无 | `TS.MRANGE`/`TS.MGET` 的检索维度，不是数据本身 |
| `IGNORE` | `maxTimeDiff maxValDiff` | 无 | 写入去抖：变化太小就丢弃这次写入 |

`DUPLICATE_POLICY` 默认是 `BLOCK`（`consts.h` 的 `DEFAULT_DUPLICATE_POLICY`），也就是**重复时间戳直接报错**。改成 `LAST` 才是"覆盖写"，改成 `SUM` 就变成"同毫秒累加计数器"——后者的常见用法是秒级计数器，但**同一秒内的高频累加会被压成一个样本**，别指望它保留明细。

`TS.INFO` 里 `duplicatePolicy` 可能是 `null`：series 本身策略未设（`DP_NONE`），此时每次写入可以用 `TS.ADD ... ON_DUPLICATE <policy>` 临时指定。`TS.ADD` 的 timestamp 写 `*` 表示用服务器当前时间；`TS.INCRBY` / `TS.DECRBY` 是"对最新样本累加"，带 `IGNORE ignoreMaxTimeDiff ignoreMaxValDiff` 用于降采样场景。

### Rules

`TS.CREATERULE source dest AGGREGATOR avg bucketDuration [alignTimestamp]` 会建立一条**写入时触发**的规则：源 key 收到样本时，顺带更新目标 key 的桶。规则只接受**一个**聚合器：

```c
        return RTS_ReplyGeneralError(ctx, "TSDB: CREATERULE requires exactly one aggregation type");
```

聚合器不止 `avg/sum/min/max/first/last/range/count`，解析走的是和查询同一套 `ParseAggSpec`，所以 `twa`（时间加权平均）、`std.p` / `std.s`、`var.p` / `var.s`、`countnan` / `countall` 都可用。

规则在 `TS.INFO` 的 `rules` 里以四元组呈现：`destKey` / `bucketDuration` / `aggType` / `timestampAlignment`。最后一项就是建规则时给的 `alignTimestamp`——它决定桶边界从哪个时刻起算，把 `alignTimestamp` 对齐到"整点"是让多个 series 的聚合桶可横向比较的前提。

三个实际约束：

- **目标 key 必须先建**（规则不帮你创建），且目标 key 不能是别的规则的源。
- **只对规则建立之后的样本生效**：历史数据不会回溯计算。需要历史聚合就手动 `TS.RANGE ... AGGREGATION` 导一次。
- **规则不做乱序修正**：源端如果靠 `DUPLICATE_POLICY` 覆盖了已聚合的桶，目标桶不会回滚重算。

### Queries

| 选项 | 作用 |
| :-- | :-- |
| `LATEST` | 把规则目标的最新桶也算进来（否则聚合桶要等桶关闭才可见） |
| `ALIGN` / `BUCKETTIMESTAMP` | 对齐桶边界；默认按 `fromTimestamp` 对齐 |
| `AGGREGATION <agg> <bucketDuration>` | 查询时聚合，与规则聚合是两套 |
| `EMPTY` | 输出空桶（默认省略），配合 `LAST` 可做 LOCF 填充；位置有硬约束：必须是 `AGGREGATION` 之后第 3 或第 5 个参数 |
| `FILTER_BY_TS` / `FILTER_BY_VALUE` | 先按时间点/值域裁剪，再聚合 |
| `COUNT` | 限制返回样本数，注意它作用在**聚合前**的样本上 |

`TS.MRANGE` 额外有 `FILTER <l=v>`（必须给，且 `l=` 表示"有这个标签"）、`WITHLABELS` / `SELECTED_LABELS`、`GROUPBY label REDUCE reducer`、`EXCLUDEEMPTY`（8.10 新增）。

| 8.10 新增 | 特点 |
| :-- | :-- |
| `TS.NRANGE` / `TS.NREVRANGE` | **按 timestamp 透视**：一行一个时间点，一列一个 key |
| `TS.READ` | 阻塞读：`BLOCK <ms> <min_count>`，等到够数或超时才返回 |
| `TS.QUERYLABELS` | 枚举标签名，或某标签的全部取值——做"筛选项下拉框"很省事 |

`TS.READ` 的阻塞语义要小心：它在 `MULTI/EXEC` 里被拒（`Can not run multi sharded command inside a multi exec` / `blocking TS.READ (with BLOCK) is not allowed`），因为它会占住连接等数据。

集群下还有一个结构性限制：`TS.MRANGE` 的 `FILTER` 是标签维度的检索，**标签索引是每分片各自的**，所以跨 slot 的标签查询要么客户端聚合各分片结果，要么把同标签组的 series 用 hash tag 固定到同一 slot。`GROUPBY` / `REDUCE` 同理——分片各算一次再合并，在"跨 key 求平均"这类 reducer 上与单机算一次不等价。

### TS.INFO

`TS.INFO <key> [DEBUG]` 默认返回 14 个字段（`DEBUG` 时 16 个），顺序固定：

| 字段 | 含义 |
| :-- | :-- |
| `totalSamples` | 样本数，**已减去** retention 窗口外被跳过的 |
| `memoryUsage` | 该 key 的内存占用，含标签索引的摊销（`SeriesMemUsage` 调 `IndexMemUsage`） |
| `firstTimestamp` / `lastTimestamp` | 有效首样本与最后样本 |
| `retentionTime` | 保留窗口（毫秒） |
| `chunkCount` / `chunkSize` / `chunkType` | chunk 数量、单块字节数、压缩类型 |
| `duplicatePolicy` | 可为 `null`（表示按次指定） |
| `labels` | 标签表 |
| `sourceKey` | 如果是某规则的目标，指向源 key |
| `rules` | 作为源时，每条规则的 `destKey` / `bucketDuration` / `aggType` / `timestampAlignment` |
| `ignoreMaxTimeDiff` / `ignoreMaxValDiff` | 写入去抖阈值 |

`memoryUsage` 的构成值得单独说：它是 `Series` 结构 + key 名 + 规则 + 标签 + chunk + **索引** 之和。因为索引部分被算进每个 key，把一批同标签的 series 的 `memoryUsage` 相加会**大于**用 `INFO memory` 看到的增量。做容量规划时用单 key 值做相对比较可以，做绝对汇总不行。

![JSON 与 TimeSeries 的数据模型](img/stack-modules.svg)

图读法：左边是 JSON 的路径树——`$` 与 legacy `.` 两条取值路径给出不同的返回形状；右边是 TimeSeries 的 chunk 链与规则支路——写入只能往右推进，重复时间戳交给 `DUPLICATE_POLICY`，规则在写入路径上更新目标桶；底部标出两个模块都必须遵守的通用机制（过期、淘汰、ACL、持久化）。

![JSONPath 方言与过滤器能力](img/json-path.svg)

图读法：上半是路径段类型（字段 / 通配 / 递归下降 / 切片 / 多下标 / 过滤），下半是过滤器表达式的四类操作数——比较与正则、集合关系、算术与函数、逻辑组合；右下角标出三条会静默失效的写法。

![TimeSeries chunk 布局与保留期](img/ts-chunk.svg)

图读法：左侧是 series 到 chunk dict 再到 chunk 链的层次，单块默认 4096 字节、未压缩每样本 16 字节；中间标出压缩块的时间戳与值两条位流；右侧是规则支路与 retention 窗口——窗口外的样本仍在 chunk 里，只是读取时被跳过。

## Common Pitfalls

| 现象 | 原因 | 处理 |
| :-- | :-- | :-- |
| `ACL CAT` 里没有 `json` | 模块没加载 | ACL 文件里避免硬编码模块分类 |
| `TYPE` 返回 `ReJSON-RL`、`ENCODING` 却是 `raw` | 模块对象复用 `OBJ_ENCODING_RAW` | 别据此判断类型，看 `TYPE` |
| `TS.ADD` 报 timestamp 错 | 违反单调递增 | 补历史要先建临时 key 再合并，或干脆不用 TS |
| `JSON.GET` 返回 `[...]` 而客户端要对象 | 用了 `$` 路径 | 改 legacy 路径或在客户端取第 0 项 |
| 过滤器 `@.a+1` 不生效 | 算术运算符没带空格 | 写成 `@.a + 1` |
| `TS.RANGE` 看不到刚写的聚合桶 | 桶未关闭 | 加 `LATEST` |
| `TS.INFO` 的 `totalSamples` 比写入次数少 | retention 窗口外的样本被跳过 | 这是读取期过滤，不是丢数据 |
| 备份/迁移后模块键变空 | 目标端未加载同名模块 | 见 [Backup](/docs/CS/DB/Redis/Backup.md) 的 payload 兼容 |

## Links

- [Redis](/docs/CS/DB/Redis/Redis.md)
- [module](/docs/CS/DB/Redis/module.md)
- [RediSearch](/docs/CS/DB/Redis/RediSearch.md)
- [struct/BloomFilter](/docs/CS/DB/Redis/struct/BloomFilter.md)
- [Backup](/docs/CS/DB/Redis/Backup.md)
- [acl](/docs/CS/DB/Redis/acl.md)

## References

1. [Redis JSON docs](https://redis.io/docs/latest/develop/data-types/json/)
2. [Redis time series docs](https://redis.io/docs/latest/develop/data-types/timeseries/)
3. [RedisJSON source](https://github.com/RedisJSON/RedisJSON)
4. [RedisTimeSeries source](https://github.com/RedisTimeSeries/RedisTimeSeries)
