## Introduction

> [!IMPORTANT]
> 版本基线 **Redis 8.12.2**。本页讲随 8.x 一起分发的 **Stack 模块**里最常被直接当"数据类型"用的两个：**RedisJSON** 与 **RedisTimeSeries**。命令清单、路径语义、写入约束都以 `modules/` 下的 pinned 源码为准。
> 模块**加载机制**（`RedisModule_OnLoad`、注册流程）见 [module](/docs/CS/DB/Redis/module.md)；查询引擎与向量检索见 [RediSearch](/docs/CS/DB/Redis/RediSearch.md)；布隆/布谷鸟见 [BloomFilter](/docs/CS/DB/Redis/struct/BloomFilter.md)。

两者的共同点是：**它们不是新的编码，而是给"一个 key"新增了模块自定义类型**。所以过期、淘汰、ACL、复制、RDB/AOF 这些机制对它们照常生效，坑都集中在各自的数据模型语义上。

| 模块 | pin 版本 | 产物 | 本页覆盖 |
| :-- | :-- | :-- | :-- |
| RedisJSON | `redisjson v8.12.0` | `rejson.so` | 路径语法、25 条命令的分组、合并与类型 |
| RedisTimeSeries | `redistimeseries v8.12.0` | `redistimeseries.so` | chunk/压缩、写入单调性、规则与聚合 |
| RediSearch | `redisearch v8.12.1` | `redisearch.so` | 见 [RediSearch](/docs/CS/DB/Redis/RediSearch.md) |
| RedisBloom | `redisbloom v8.12.0` | `redisbloom.so` | 见 [BloomFilter](/docs/CS/DB/Redis/struct/BloomFilter.md) |

## RedisJSON

JSON 的行为差异几乎全部来自**路径写法**，而不是命令本身。

| 写法 | 名称 | 返回形状 | 用途 |
| :-- | :-- | :-- | :-- |
| `$.a.b` | JSONPath | **数组**（即使只匹配一个） | 需要明确"可能多值"的读写 |
| `.a.b` / 空 | legacy path | 单值，多值时报错 | 老客户端兼容；`JSON.GET` 默认整键 |

源码里由 `path.is_legacy()` 分流，`JSON.GET`、`JSON.SET`、`JSON.ARRAPPEND` 等都在两个分支里各写一套回复逻辑。**同一条命令在两种路径下回复结构不同**，这是客户端反序列化报错最常见的原因。

`JSON.GET` 的格式化选项（`commands.rs` 注释原文）：

```rust
/// JSON.GET <key>
///         [INDENT indentation-string]
///         [NEWLINE line-break-string]
///         [SPACE space-string]
///         [FORMAT {STRING|EXPAND1|EXPAND}]      /* default is STRING */
///         [path ...]
```

`FORMAT STRING` 返回一段 JSON 文本；`EXPAND` / `EXPAND1` 直接把 JSON 展开成 RESP 结构（配合 RESP3 更自然）。这条路径绕过了"客户端再解析一次 JSON"的开销，但也绕过了"文本可 diff"的好处。

### Command Groups

| 组 | 命令 | 要点 |
| :-- | :-- | :-- |
| 整体读写 | `JSON.SET`、`JSON.GET`、`JSON.MGET`、`JSON.MSET`、`JSON.DEL`、`JSON.TYPE` | `SET` 支持 `NX`/`XX`；`TYPE` 返回 `object/array/string/integer/number/boolean/null` |
| 对象 | `JSON.OBJKEYS`、`JSON.OBJLEN`、`JSON.MERGE` | `MERGE` 是 RFC 7396 式合并 |
| 字符串 | `JSON.STRAPPEND`、`JSON.STRLEN` | 只能作用于字符串节点 |
| 数值 | `JSON.NUMINCRBY`、`JSON.NUMMULTBY`、`JSON.NUMPOWBY` | 整数溢出会被识别，浮点按 double |
| 数组 | `JSON.ARRAPPEND`、`JSON.ARRINDEX`、`JSON.ARRINSERT`、`JSON.ARRLEN`、`JSON.ARRPOP`、`JSON.ARRTRIM` | `ARRINSERT` 的 index 支持负数；超界报错而非截断 |
| 布尔/清空 | `JSON.TOGGLE`、`JSON.CLEAR` | `CLEAR` 是把容器清空、字符串置空，**不删键** |
| 互操作 | `JSON.RESP`、`JSON.DEBUG` | `RESP` 把 JSON 树映射成 RESP2/RESP3 类型 |

`JSON.MERGE` 的语义值得单独记：它按 RFC 7396 合并，**目标里显式写 `null` 表示删这个键**，而不是"设成 null"。所以"我只想改一个字段"用 `MERGE` 是安全的，"我要把某字段清空"必须用 `CLEAR` 或删键重写。它的 `FORMAT` 有 `STRING`/`JSON`/`BSON` 三种。

### ACL Categories

RedisJSON 的每条命令都带 `acl_categories: [Read, Single("json")]` 或 `[Write, Single("json")]`，所以 `ACL CAT json` 能列出全部、`+@json` 能整体授权。**`ACL CAT` 的输出取决于已加载模块**——没加载 RedisJSON 时 `json` 分类不存在，脚本里写死 `+@json` 会在启动加载 ACL 文件时报错。细节见 [acl](/docs/CS/DB/Redis/acl.md)。

## RedisTimeSeries

TimeSeries 的 key 是一串 `(timestamp, value)` 样本，按 chunk 存放、可压缩。它的核心约束只有一条：**同一个 key 的样本必须按时间递增写入**。

```c
"TSDB: timestamp must be equal to or higher than the maximum existing timestamp"
```

这条报错覆盖了绝大多数"写入失败"：补历史数据、乱序上报、时钟回拨，全都撞它。时间戳**相等**是允许的，此时由 `DUPLICATE_POLICY` 决定怎么办。

### TS.CREATE

| 选项 | 取值 | 默认 | 影响 |
| :-- | :-- | :-- | :-- |
| `RETENTION` | 毫秒 | `0`（永久） | 超过窗口的老样本被裁掉；窗口越小内存越省 |
| `ENCODING` | `COMPRESSED` / `UNCOMPRESSED` | `COMPRESSED` | 压缩省内存但随机读要解压 |
| `CHUNK_SIZE` | 字节 | 模块默认 | 单 chunk 大小；过小导致 chunk 数爆炸，过大导致写放大 |
| `DUPLICATE_POLICY` | `BLOCK` / `FIRST` / `LAST` / `MIN` / `MAX` / `SUM` | `BLOCK` | 时间戳重复时：报错 / 保留旧 / 用新 / 取极值 / 累加 |
| `LABELS` | `label value` 对 | 无 | `TS.MRANGE`/`TS.MGET` 的检索维度，不是数据本身 |

`DUPLICATE_POLICY` 默认是 `BLOCK`（`consts.h` 的 `DEFAULT_DUPLICATE_POLICY`），也就是**重复时间戳直接报错**。改成 `LAST` 才是"覆盖写"，改成 `SUM` 就变成"同毫秒累加计数器"——后者的常见用法是秒级计数器，但**同一秒内的高频累加会被压成一个样本**，别指望它保留明细。

`TS.ADD` 的 timestamp 写 `*` 表示用服务器当前时间。`TS.INCRBY` / `TS.DECRBY` 则是"对最新样本累加"，还带两个防抖参数 `IGNORE ignoreMaxTimeDiff ignoreMaxValDiff`——用于"变化太小就不写"的降采样场景。

### Rules

`TS.CREATERULE source dest AGGREGATOR avg bucketDuration [alignTimestamp]` 会建立一条**写入时触发**的规则：源 key 收到样本时，顺带更新目标 key 的桶。规则只接受**一个**聚合器：

```c
        return RTS_ReplyGeneralError(ctx, "TSDB: CREATERULE requires exactly one aggregation type");
```

聚合器不止 `avg/sum/min/max/first/last/range/count`，解析走的是和查询同一套 `ParseAggSpec`，所以 `twa`（时间加权平均）、`std.p` / `std.s`、`var.p` / `var.s`、`countnan` / `countall` 都可用。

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

![JSON 与 TimeSeries 的数据模型](img/stack-modules.svg)

图读法：左边是 JSON 的路径树——`$` 与 legacy `.` 两条取值路径给出不同的返回形状；右边是 TimeSeries 的 chunk 链与规则支路——写入只能往右推进，重复时间戳交给 `DUPLICATE_POLICY`，规则在写入路径上更新目标桶；底部标出两个模块都必须遵守的通用机制（过期、淘汰、ACL、持久化）。

## Common Pitfalls

| 现象 | 原因 | 处理 |
| :-- | :-- | :-- |
| `ACL CAT` 里没有 `json` | 模块没加载 | ACL 文件里避免硬编码模块分类 |
| `TS.ADD` 报 timestamp 错 | 违反单调递增 | 补历史要先建临时 key 再合并，或干脆不用 TS |
| `JSON.GET` 返回 `[...]` 而客户端要对象 | 用了 `$` 路径 | 改 legacy 路径或在客户端取第 0 项 |
| `TS.RANGE` 看不到刚写的聚合桶 | 桶未关闭 | 加 `LATEST` |
| 备份/迁移后模块键变空 | 目标端未加载同名模块 | 见 [Backup](/docs/CS/DB/Redis/Backup.md) 的 payload 兼容 |

## Links

- [Redis](/docs/CS/DB/Redis/Redis.md)
- [module](/docs/CS/DB/Redis/module.md)
- [RediSearch](/docs/CS/DB/Redis/RediSearch.md)
- [struct/BloomFilter](/docs/CS/DB/Redis/struct/BloomFilter.md)
- [Backup](/docs/CS/DB/Redis/Backup.md)

## References

1. [Redis JSON docs](https://redis.io/docs/latest/develop/data-types/json/)
2. [Redis time series docs](https://redis.io/docs/latest/develop/data-types/timeseries/)
3. [RedisJSON source](https://github.com/RedisJSON/RedisJSON)
4. [RedisTimeSeries source](https://github.com/RedisTimeSeries/RedisTimeSeries)
