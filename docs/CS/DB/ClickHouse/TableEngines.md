## Introduction

ClickHouse 的"表引擎"不是存储插件的同义词，而是**数据怎么存、怎么读、怎么合并的全套约定**。选错引擎，后面所有调优都是在错误的地基上打补丁。

> [!IMPORTANT]
> 基线：ClickHouse 26.8 LTS。

## Decision First

先按"数据要不要落地、要不要去重、要不要预聚合"分流，而不是先看引擎名字：

| 需求 | 引擎 | 关键点 |
| :--- | :--- | :--- |
| 明细落地 + 大范围扫描 | `MergeTree` | 默认起点，`ORDER BY` 必须按查询设计 |
| 按主键保留最新版本 | `ReplacingMergeTree` | 去重发生在合并期，查询要 `FINAL` 或 `argMax` 兜底 |
| 写入即预聚合 | `SummingMergeTree` / `AggregatingMergeTree` | 只能聚合可加指标；后者配 `-State` / `-Merge` 函数 |
| 用标记行表达增删改 | `CollapsingMergeTree` / `VersionedCollapsingMergeTree` | 写入顺序敏感，乱序会折叠错 |
| 多副本 | `Replicated*MergeTree` | 依赖 Keeper，见 [Replication](/docs/CS/DB/ClickHouse/Replication.md) |
| 跨分片逻辑表 | `Distributed` | **不存数据**，只是路由层 |
| 小表 / 临时数据 | `Log` / `TinyLog` / `Memory` | 无索引、无合并，重启可能丢 |
| 联邦查询 | `MySQL` / `PostgreSQL` / `S3` / `Kafka` / `URL` | 数据在外部，ClickHouse 只做读取 |

## MergeTree Family

### Plain MergeTree

唯一必填的是 `ORDER BY`：它同时是排序键与主键（可用 `PRIMARY KEY` 单独指定，但必须是 `ORDER BY` 的前缀）。分区、TTL、采样、codec 都是可选。细节见 [Storage Engine](/docs/CS/DB/ClickHouse/StorageEngine.md)。

### ReplacingMergeTree

合并时按排序键去重，保留 `ver` 列最大的那一行（不指定 `ver` 则保留最后插入的）。两个必须知道的限制：

1. **去重只在合并期发生**，合并没有时间承诺，所以查询期必须兜底：`FINAL`（强制去重，代价大）或 `argMax(col, ver) GROUP BY key`（推荐）；
2. **跨分区不去重**：同一个 key 落在两个分区里就是两行，所以分区键不能切碎主键。

这也是"用 Replacing 做 CDC 落地"的正确姿势：写入侧只管追加，读取侧用 `argMax` 或窗口函数取最新。

### SummingMergeTree / AggregatingMergeTree

- `SummingMergeTree`：合并时对指定的数值列求和，非数值列保留任意一行。只适用于可加指标（PV、金额），不能用于去重计数与平均值。
- `AggregatingMergeTree`：合并时对 `AggregateFunction` 类型的列做状态合并，写入用 `-State` 函数，读取用 `-Merge` 函数。它能力强得多（支持 `uniq`、`quantile` 这类不可加聚合），代价是写入与查询都必须用对应函数，不能直接 `SELECT` 原列。

两者都常与**物化视图**配合：物化视图把原始表的写入转成对聚合表的写入，查询读聚合表。

### CollapsingMergeTree

用 `sign` 列（1 / -1）表达"这一行是新增还是撤销"，合并时成对抵消。它的硬约束是**写入顺序**：`sign=1` 必须在 `-1` 之前到达，否则折叠结果错误。乱序场景应换 `VersionedCollapsingMergeTree`（多一个 `version` 列，按版本折叠）。

### Replicated Variants

`ReplicatedMergeTree` 等副本变体在参数里多两个必填项：Keeper 路径与副本名。数据落在本地盘，副本间通过 Keeper 协调"谁该有哪个 part"。机制见 [Replication](/docs/CS/DB/ClickHouse/Replication.md)。

## Other Engines

- **`Distributed`**：逻辑表，持有集群与分片键定义，`INSERT` 会按分片键分发，`SELECT` 会下发到各分片并合并结果。它自己不存数据，`DROP` 它不会删数据。
- **`Merge`**：把同库多张表当成一张读（常用于"按天分表"的历史遗留），不是写入目标。
- **`Buffer`**：内存缓冲，攒够再刷到目标表。异步插入与它思路相同，新版本一般直接配异步插入，不再手搭 `Buffer`。
- **外部引擎**：`MySQL` / `PostgreSQL` / `S3` / `HDFS` / `Kafka` / `URL` / `File` —— 这些表本身不存数据，每次查询去外部拉，常用于联邦查询与导入导出；`Kafka` 引擎配合物化视图是最常见的流式入库方案。
- **`Dictionary`**：把外部字典（如 MySQL 维表）映射成可 join 的字典对象，`dictGet` 按下标直接取，避免 join。
- **`Null`**：黑洞表，用于压测写入链路时不真正落盘。

## Anti-Patterns

| 反模式 | 后果 | 正解 |
| :--- | :--- | :--- |
| 用 `MergeTree` 存需要"按行更新"的状态表 | 只能靠 mutation，重写整 part | 换 `ReplacingMergeTree` + 查询期取最新 |
| 用 `SummingMergeTree` 存行为明细 | 明细被合并掉，无法回查 | 明细用 `MergeTree`，聚合另建物化视图 |
| 把 `Distributed` 表当数据表 `INSERT` 后想 `ALTER` | 只能改逻辑表结构，不改底层表 | 底层表统一 `ON CLUSTER` 建，DDL 同步 |
| 一张表几十个 `Log` 引擎小表 | 无索引无合并，查询全扫 | 合并成一张 `MergeTree` |
| `Buffer` 表与目标表列顺序不一致 | 静默写错列 | 新版本用异步插入替代 `Buffer` |

## Links

- [ClickHouse](/docs/CS/DB/ClickHouse/ClickHouse.md)
- [Storage Engine](/docs/CS/DB/ClickHouse/StorageEngine.md)
- [Indexing](/docs/CS/DB/ClickHouse/Indexing.md)
- [Replication](/docs/CS/DB/ClickHouse/Replication.md)

## References

- [ClickHouse Table Engines](https://clickhouse.com/docs/engines/table-engines)
- [ClickHouse MergeTree Family](https://clickhouse.com/docs/engines/table-engines/mergetree-family)
