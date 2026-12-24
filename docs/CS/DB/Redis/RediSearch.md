# Redis RediSearch

## Introduction

> 版本基线：Redis 8.12.2；内建 Query Engine 的模块源码 pin 在 `v8.12.1`（`modules/modules.yaml` 里 `target_module: search-community/redisearch.so`）。

RediSearch 是 Redis 的**查询与索引引擎**（query and indexing engine）：在已有的 HASH / JSON key 之上**旁挂**一套索引（倒排、数值树、TAG、向量），对外用 `FT.*` 提供全文检索、二级索引、向量相似度与聚合。**它在 8.0.0 起以 Query Engine 形态内建进 Redis Open Source**，`FT.CREATE` / `FT.SEARCH` 开箱可用，不再是需要手写 `--loadmodule` 的外挂模块；8.x 默认直接用内建版本。

一个必须先建立的直觉：**索引不是 key 的值**。数据仍然是普通 HASH/JSON，索引是额外的内存结构（8.x 的向量索引也可落盘），由 keyspace 通知驱动更新。这决定了它的三个特性：写入不阻塞索引、索引可能滞后、schema 变更代价高。

![RediSearch 的写入路径、索引结构与查询路径](img/redisearch-index.svg)

图读法：左边写数据（应用只写 HASH/JSON，索引靠通知驱动），中间是一个 index 的四种结构（schema 决定字段怎么进这些结构），右边一条查询穿过解析、改写、迭代器树、装配四层；底部两个常被问到的操作——alias 热切重建与 8.4 起的 `FT.HYBRID`。

> [!NOTE]
> 只有「独立 module 发行版」的场景才需要自己编译：仓库 `RedisLabsModules/RediSearch` 已 301 到 **`RediSearch/RediSearch`**，对应的是可单独加载的 `redisearch.so`。部署 7.x、或想脱离内建版本单独跟踪上游时才用它。该仓库未归档，自述为「A query and indexing engine for Redis, providing secondary indexing, full-text search, vector similarity search and aggregations」。

```shell
git clone https://github.com/RediSearch/RediSearch.git
cd RediSearch
make all
```

```shell
src/redis-server redis.conf --loadmodule ../RediSearch/src/redisearch.so
```

## Index Model

一个 index 由三样东西定义：**索引哪些 key**（`ON HASH|JSON` + `PREFIX` + `FILTER`）、**每个字段怎么进索引**（`SCHEMA`）、以及**索引自身的选项**（临时索引、停用词、省内存开关等）。index 有自己的名字，`FT._LIST` 列全部，`FT.INFO` 看单个。

`FT.CREATE` 的索引级选项：

| 选项 | 作用 | 注意 |
| :--- | :--- | :--- |
| `ON HASH` / `ON JSON` | 索引哪类 key | 默认 HASH；JSON 的字段写 JSONPath |
| `PREFIX n p…` | 只索引指定前缀的 key | 不写就是全部同类 key |
| `FILTER expr` | 按字段值筛 key（只对 HASH） | 与 `PREFIX` 取交集 |
| `LANGUAGE` / `LANGUAGE_FIELD` | 分词语言 | 中文场景要配分词器，或改用 TAG |
| `SCORE` / `SCORE_FIELD` | 文档基础权重 | 影响 `WITHSCORES` 排序 |
| `PAYLOAD_FIELD` | 附加 payload | 需要 `WITHPAYLOADS` 才回 |
| `TEMPORARY seconds` | 到期自动删索引 | 调试/临时分析常用 |
| `STOPWORDS n …` | 覆盖默认停用词 | 空列表表示不过滤停用词 |
| `MAXTEXTFIELDS` | 放宽 TEXT 字段数上限 | 字段多时索引更占内存 |
| `NOOFFSETS` / `NOHL` / `NOFIELDS` / `NOFREQS` | 省内存四件套 | 关掉后高亮/词频/字段过滤能力相应丧失 |
| `SKIPINITIALSCAN` | 不扫存量 key | 只索引「建索引之后写入」的数据 |

省内存四件套是最容易被忽略的取舍：`NOOFFSETS` 去掉 term 位置信息后**无法做短语/邻近查询**（`"a b"`、`SLOP`、`INORDER` 失效），`NOHL` 让 `HIGHLIGHT`/`SUMMARIZE` 失效，`NOFIELDS` 让 `@field:` 限定失效，`NOFREQS` 让词频类评分退化。**先想清楚要哪几个查询能力，再决定省哪一项。**

命令面按用途分五组（31 条，含 8.4 的 `FT.HYBRID` 与 8.10 的 `FT.ALIASLIST`）：

| 组 | 命令 |
| :--- | :--- |
| 索引生命周期 | `FT.CREATE`、`FT.ALTER`、`FT.DROPINDEX`、`FT.INFO`、`FT._LIST` |
| 别名 | `FT.ALIASADD`、`FT.ALIASUPDATE`、`FT.ALIASDEL`、`FT.ALIASLIST` |
| 检索 | `FT.SEARCH`、`FT.AGGREGATE`、`FT.HYBRID`、`FT.CURSOR READ`、`FT.CURSOR DEL`、`FT.EXPLAIN`、`FT.EXPLAINCLI`、`FT.PROFILE` |
| 词表与纠错 | `FT.SPELLCHECK`、`FT.SYNUPDATE`、`FT.SYNDUMP`、`FT.DICTADD`、`FT.DICTDEL`、`FT.DICTDUMP` |
| 自动补全与取值 | `FT.SUGADD`、`FT.SUGGET`、`FT.SUGDEL`、`FT.SUGLEN`、`FT.TAGVALS`、`FT.CONFIG GET/SET/HELP` |

## Schema

`SCHEMA` 后面是「字段名 [AS 别名] 类型 [修饰…]」的序列，六种类型：

| 类型 | 存什么 | 关键修饰 | 典型查询 |
| :--- | :--- | :--- | :--- |
| `TEXT` | 分词后的全文 | `WEIGHT`、`NOSTEM`、`PHONETIC`、`WITHSUFFIXTRIE` | `@title:redis`、`"exact phrase"`、`%fuzzy%` |
| `TAG` | 精确标签（多值） | `SEPARATOR`、`CASESENSITIVE` | `@tags:{redis \| cache}` |
| `NUMERIC` | 数值/时间戳 | `SORTABLE`、`UNF` | `@price:[10 100]`、`SORTBY price` |
| `GEO` | 经纬度字符串 | — | `GEOFILTER`、`@loc:[lon lat radius unit]` |
| `GEOSHAPE` | GeoJSON 多边形 | — | 区域内包含判断 |
| `VECTOR` | 向量 | `ALGORITHM`、`TYPE`、`DIM`、`DISTANCE_METRIC` | `=>[KNN k @vec $blob]` |

通用修饰：`SORTABLE`（为排序额外存一份规范化值，`UNF` 表示不做归一化）、`NOINDEX`（只存不索引，常用于只想排序/返回的字段）、`INDEXEMPTY` / `INDEXMISSING`（空值/缺失值也参与索引与查询）。

向量字段的参数在 `src/vector_index.h` 里集中定义，四算法 × 多数据类型 × 三度量：

| 维度 | 取值 |
| :--- | :--- |
| `ALGORITHM` | `FLAT`（暴力、精确）、`HNSW`、`TIERED`（HNSW + 暴力分层）、`SVS-VAMANA`（磁盘/压缩友好） |
| `TYPE` | `FLOAT32`、`FLOAT64`、`FLOAT16`、`INT8`、`UINT8`、`INT32`、`INT64` |
| `DISTANCE_METRIC` | `L2`、`IP`、`COSINE` |
| HNSW 参数 | `M`、`EF_CONSTRUCTION`、`EF_RUNTIME` |
| 混合检索候选策略 | `HYBRID_POLICY`（`ADHOC` / `BATCHES`）+ `BATCH_SIZE` |
| 压缩（SVS 系） | `COMPRESSION`（`SQ8` / `LVQ4` / `LVQ8` / `LVQ4x4` / `LVQ4x8` / `LeanVec4x8` / `LeanVec8x8`） |

一个带向量字段的索引长这样（`384` 维、余弦距离、HNSW）：

```text
FT.CREATE doc_idx ON HASH PREFIX 1 doc:
  SCHEMA title TEXT WEIGHT 2.0
         tags TAG SEPARATOR ","
         price NUMERIC SORTABLE
         emb VECTOR HNSW 6 TYPE FLOAT32 DIM 384 DISTANCE_METRIC COSINE
```

**schema 建完基本不可变**：`FT.ALTER` 只能追加新字段，而且**不会回溯重扫已存在的文档**（那些文档在新字段上就是「缺失」）。改类型、改维度、改分隔符一律走重建 + alias 切换。

## Write Path and Indexing Lag

应用的写入路径完全不感知索引：`HSET` / `JSON.SET` / `DEL` 照常执行，模块通过 keyspace 通知接手，把「这个 key 变了」投给索引管线，再由它按 schema 抽取字段、写倒排/数值/向量结构、更新 doc table。

这条链路带来几个必然结论：

- **写完立刻查可能查不到**。刚 `HSET` 的文档要等索引管线处理完才可见；批量导入后立刻 `FT.SEARCH` 命中数偏少是正常现象。
- **`FT.INFO` 的 `indexing` 字段**表示「初始扫描是否还在跑」。`FT.CREATE` 之后第一次全量扫描可能是分钟级，这段时间查询只覆盖已扫到的部分。
- **`hash_indexing_failures` 是最该盯的计数器**。它涨说明有文档写不进索引——典型原因是类型不匹配（把非数字写进 `NUMERIC` 字段）、TAG 分隔符与数据格式不一致、JSONPath 取不到值。这些文档不会报错给写入方，只在这里计数。
- **`SKIPINITIALSCAN` 决定建索引时是否扫存量**。分片/迁移场景里先用它建好 schema、再回填数据，可以避免一次巨大的全量扫描。

索引线程与批量行为由模块配置控制（`search-workers` 等，见 [Operations](#operations)），写入量大时索引会追不上写入——这是「索引是旁路结构」的固有代价，不是 bug。

## Query

`FT.SEARCH` 的查询串是一套自己的小语法，先记住这几条最常用的：

| 写法 | 含义 |
| :--- | :--- |
| `hello world` | 两个词都要命中（默认 AND） |
| `hello \| world` | 或 |
| `-word` | 排除 |
| `"hello world"` | 短语（需要位置信息，`NOOFFSETS` 下失效） |
| `%helo%` | 模糊匹配（编辑距离 1） |
| `@title:redis` | 限定字段 |
| `@price:[10 100]` | 数值区间，开区间写 `(10`，无穷写 `-inf` / `+inf` |
| `@tags:{redis \| cache}` | TAG 多值匹配 |
| `*` | 全量 |

命令行参数控制「结果怎么给」：`NOCONTENT`（只要 key）、`WITHSCORES`、`RETURN n f…`、`SORTBY f [ASC|DESC]`、`LIMIT offset num`、`TIMEOUT ms`、`PARAMS n k v…`、`DIALECT n`。其中 `LIMIT 0 0` 是「只要总数」的常用写法（仍然要执行查询，只是不取内容）。

**参数化查询要 `DIALECT 2`**。`PARAMS` + `$name` 的占位符是 dialect 2 引入的，官方测试里 KNN 查询也一律配 `DIALECT 2`；dialect 1 只为兼容老客户端保留，语法更宽松、错误更晚暴露。

向量检索是**查询串里的语法，不是命令行参数**——这点最容易踩：

```text
FT.SEARCH doc_idx "(@tags:{book})=>[KNN 10 @emb $blob AS score]"
  PARAMS 2 blob <binary-vector>
  SORTBY score
  DIALECT 2
```

- `=>[KNN k @field $param AS alias]` 里 `k` 是**取多少个近邻**，`LIMIT` 是**输出多少条**。`KNN 100` 配 `LIMIT 0 10` 表示「先在 100 个候选里排序，再只回 10 条」；反过来 `KNN 10` 配 `LIMIT 0 100` 只会回 10 条。
- `=>` 左边是**过滤条件**，先缩小候选集再做 KNN，等价于「标量过滤 + 向量召回」。
- 近邻距离通过 `AS score` 暴露成一个可排序字段，所以要 `SORTBY score`（余弦距离下越小越近）。
- 混合检索的候选策略 `HYBRID_POLICY ADHOC|BATCHES` 决定「过滤条件很挑时」怎么补候选。

返回形状随协议变：

```c
/* modules/redisearch/src/module.c */
  // RESP3: attributes, warning, total_results, format, results. RESP2 is a flat array: the total,
  // then each result's fields in sequence, all already counted in the buffer.
```

即 RESP2 是 `[总数, key1, [字段, 值, …], key2, …]` 的扁平数组，RESP3 是带 `attributes` / `warning` / `total_results` / `format` / `results` 的 map。客户端库对两者的解析路径完全不同，切换协议时务必回归。

`FT.EXPLAIN` / `FT.EXPLAINCLI` 把查询串翻译成迭代器树（能看到「哪些 term 求交、走了哪个索引」），`FT.PROFILE` 在此基础上给出每步耗时——排查「为什么这条查询慢」从这两个命令开始，而不是先猜。

## Aggregation and Cursor

`FT.AGGREGATE` 是「检索 + 管道」：先按查询串筛文档，然后依次 `LOAD` → `APPLY`（表达式）→ `GROUPBY` + `REDUCE` → `SORTBY` → `LIMIT`。

```text
FT.AGGREGATE doc_idx "@price:[0 100]"
  LOAD 2 @tags @price
  GROUPBY 1 @tags
  REDUCE COUNT 0 AS cnt
  REDUCE AVG 1 @price AS avg_price
  SORTBY 2 @cnt DESC
  LIMIT 0 10
```

结果集大时用游标分页，而不是反复 `LIMIT` 深翻：

```text
FT.AGGREGATE doc_idx "*" GROUPBY 1 @tags REDUCE COUNT 0 AS cnt WITHCURSOR COUNT 100
FT.CURSOR READ <id> COUNT 100
FT.CURSOR DEL <id>
```

游标在服务端保留一份结果快照，**不 `FT.CURSOR DEL` 就会一直占内存**，`search-index-cursor-limit` 控制上限。深分页用 `LIMIT 100000 10` 的代价是每次都要重跑查询并丢弃前 10 万条，游标则是「一次算完、分批取」。

## Hybrid Search

8.4 起有 `FT.HYBRID`，把「全文条件」和「向量条件」放进一条命令，并**强制要求融合方式**：

```text
FT.HYBRID doc_idx
  SEARCH "@title:redis"
  VSIM @emb KNN 2 K 50
  COMBINE RRF 4 WINDOW 20
  LIMIT 0 10
```

`COMBINE` 有两种：

- `RRF`（Reciprocal Rank Fusion）：按**排名**融合，不依赖两路分数的量纲，几乎不用调参；`CONSTANT`（默认 60）控制排名衰减，`WINDOW` 限制每路参与融合的条数。
- `LINEAR`：按权重线性组合两路分数，必须给 `ALPHA` / `BETA`，且**先要把两路分数归一化到同一量纲**——不同算法（BM25 与余弦距离）直接加权是最常见的错误。

`VSIM` 子句内还支持 `FILTER` + `POLICY ADHOC|BATCHES`（过滤很挑时的候选补齐策略）、`RERANK` 与 `SHARD_K_RATIO`（分片场景下放大每片的 K）。若只是「向量 + 标量」，用 `FT.SEARCH` 的 `=>[KNN]` 更直接；`FT.HYBRID` 的价值在**全文相关性 + 向量相似度同时参与排序**。

## Operations

**先看 `FT.INFO` 的哪几个字段**。它是一棵大字典型结构，排查时按顺序读：

| 字段 | 读法 |
| :--- | :--- |
| `indexing` | 1 表示初始/重扫还在跑，此刻的命中数不完整 |
| `number_of_docs` | 已进索引的文档数；与 `DBSIZE`/前缀 key 数对比能发现漏索引 |
| `hash_indexing_failures` | 非 0 说明有文档写不进索引，配合日志找是哪个字段 |
| `inverted_size`、`vector_index_size`、`doc_table_size`、`sortable_values_size`、`total_index_memory_sz_mb` | 内存去向；`SORTABLE` 字段多时 `sortable_values_size` 会明显偏高 |
| `records_per_doc_avg`、`bytes_per_record_avg` | 索引膨胀程度，TEXT 分词粒度不合理时这两个值会异常大 |
| `gc` 相关 | 删除文档后倒排里的垃圾回收进度 |

**零停机重建**是这套系统最重要的运维模式，因为 schema 不可变：

```text
FT.CREATE idx_v2 ...（新 schema，同 PREFIX）
（等 FT.INFO 的 indexing 归零，即存量扫完；或按需回填）
FT.ALIASUPDATE alias_doc idx_v2
FT.DROPINDEX idx_v1
```

应用侧只认 alias（`alias_doc`），切换是一条原子命令；`FT.DROPINDEX` **不带 `DD` 不会删文档**，只删索引结构。`FT.ALIASADD` 是新增、`FT.ALIASUPDATE` 是改指，二者不能混用。

**模块配置已经并入原生配置系统**：`FT.CONFIG` 的每个参数现在都有 `search-` 前缀的对应项，调用它会提示弃用：

```text
FT.CONFIG is deprecated, please use CONFIG search-... instead
```

所以线上调参统一走 [config](/docs/CS/DB/Redis/config.md) 那套（`CONFIG SET search-workers 8`、`CONFIG SET search-timeout 500`、`CONFIG SET search-on-timeout return`），并享受同样的两阶段与回滚语义。`search-on-timeout` 决定超时是「返回部分结果」还是「直接报错」，批量任务与在线查询应该用不同策略。

**高频坑**：

| 现象 | 原因 | 处置 |
| :--- | :--- | :--- |
| 刚写入查不到 | 索引异步，`indexing` 仍为 1 | 等 `FT.INFO` 的 `indexing` 归零，或按 key 直查 |
| TAG 查询全 miss | `SEPARATOR` 与实际分隔符不一致；JSON 数组路径没写 `[*]` | 对齐分隔符 / 改 JSONPath |
| `SORTBY` 报字段不可排序 | 字段没标 `SORTABLE` | 重建索引加 `SORTABLE`（代价是多存一份值） |
| 短语/邻近查询失效 | 建索引时开了 `NOOFFSETS` | 只能重建 |
| `KNN` 结果条数少于预期 | `K` 与 `LIMIT` 混用 | 记住「先 K 后 LIMIT」 |
| `FT.HYBRID` 排序很怪 | `LINEAR` 未归一化两路分数量纲 | 换 `RRF`，或自己归一化后给权重 |
| 内存远超数据量 | `SORTABLE` + `MAXTEXTFIELDS` + 未开省内存项 | 按查询能力裁剪，用 `FT.INFO` 定位哪块大 |

## Where It Fits

和 [VectorSet](/docs/CS/DB/Redis/struct/VectorSet.md) 的分工是这块最常见的选型问题，一句话概括：**「只有向量、想立刻查、单集合」用 Vector Set；「已经是文档、要混查文本/数值、要排序聚合」用 RediSearch。**

| 维度 | RediSearch | Vector Set |
| :--- | :--- | :--- |
| 数据载体 | 旁挂索引，数据仍是 HASH/JSON | key 本身就是集合，无旁挂结构 |
| 一致性 | 索引滞后（`indexing` 可观测） | 写完立刻可见 |
| 过滤能力 | `TEXT`/`TAG`/`NUMERIC`/`GEO` 全套 + 聚合 | 元素 JSON 上的单表达式 `FILTER` |
| 排序聚合 | `SORTBY`、`FT.AGGREGATE`、`FT.HYBRID` 融合 | 只有相似度排序 |
| 结构变更 | schema 不可变，靠重建 + alias | 建 key 时定死量化/维度/`M`，同样只能重建 |
| 召回自检 | `FT.PROFILE` 看执行计划 | `VSIM … TRUTH` 直接算 recall |
| 扩展 | 索引内部分片 + 协调层 | 客户端按元素哈希拆 key |

如果已经在用 `FT.CREATE` 管文档，**不要为了向量检索再引入 Vector Set**——两套索引写同一份数据的维护成本远高于收益；反过来，如果只有「一堆向量 + 一个标签」，Vector Set 省掉了 schema、重建和索引滞后的全部麻烦。

## Links

- [Redis](/docs/CS/DB/Redis/Redis.md)
- [VectorSet](/docs/CS/DB/Redis/struct/VectorSet.md)
- [config](/docs/CS/DB/Redis/config.md)
- [module](/docs/CS/DB/Redis/module.md)
- [stack](/docs/CS/DB/Redis/stack.md)
- [monitoring](/docs/CS/DB/Redis/monitoring.md)

## References

- [RediSearch](https://github.com/RediSearch/RediSearch)
- [Redis Query Engine](https://redis.io/docs/latest/develop/ai/search-and-query/)
- [redis/redis 8.12.2 modules/modules.yaml](https://github.com/redis/redis/blob/8.12.2/modules/modules.yaml)
