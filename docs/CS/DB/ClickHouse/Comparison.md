## Introduction

同一类需求（"把大表扫出报表"）在 2026 年有一堆候选：ClickHouse、Doris / StarRocks、Druid、Presto / Trino、DuckDB。它们不是同一层的东西，硬比"谁快"没有意义。本页先给一张能筛掉错误选项的总表，再解释每种系统的"放大点"在哪。

> [!IMPORTANT]
> 基线：ClickHouse 26.8 LTS；对照项的版本口径按其各自分册。

## One Table, Six Systems

| 系统 | 定位 | 数据归属 | 强项 | 明显短板 |
| :--- | :--- | :--- | :--- | :--- |
| ClickHouse | 单机极致扫描、存算一体 | 自带 MergeTree | 大宽表单表聚合、日志分析、时序指标 | 无事务、点查差、复杂 join 弱、高并发靠副本 |
| Doris / StarRocks | MPP 分析型数仓 | 自带（列存 + 多副本） | 多维分析、join 与物化视图、兼容 MySQL 协议 | 单机极致扫描不如 ClickHouse、组件更多 |
| Druid | 实时分析集群 | 自带（不可变时间分片） | 实时摄取 + 亚秒聚合、多角色弹性 | 不支持 join（后加有限支持）、SQL 表达力弱、运维角色多 |
| Presto / Trino | 联邦查询引擎 | **不存数据** | 跨源 join、湖上查询、SQL 表达力 | 无本地存储层、性能取决于源系统 |
| DuckDB | 进程内分析引擎 | 本地文件 / 对象存储 | 单机即开即用、直接查 Parquet | 无服务、无并发写入、无集群 |
| PostgreSQL（列存扩展） | 事务 + 列存混合 | 自带 | 事务与分析共存的小规模场景 | 十亿行级别扫描吞吐不及专用列存 |

筛选顺序是**从"数据归谁"开始**：数据已在湖上、要跨源 join → Presto / Trino；数据要自己存、要高并发多维分析 → Doris / StarRocks；数据自己存、要极致扫描吞吐且查询形态简单 → ClickHouse；只在单机分析文件 → DuckDB。

## Where Each One Amplifies

"快"这个词必须先换成"在哪种放大上更省"：

| 系统 | 主要放大点 | 触发条件 |
| :--- | :--- | :--- |
| ClickHouse | 合并（写放大）与 granule 解码（读放大） | 小批插入、排序键与查询不匹配 |
| Doris / StarRocks | 导入与 compaction，join 的 shuffle | 高并发点查、超大 join |
| Druid | 段（segment）构建与 handoff | 实时任务堆积、段粒度过细 |
| Presto / Trino | 网络 shuffle 与源系统扫描 | 大表 join、源端无谓词下推 |
| DuckDB | 单机内存与并行度 | 数据量超过内存、并发查询 |

## ClickHouse vs Doris

- **架构**：ClickHouse 是"对等节点 + 逻辑路由表"；Doris 是 FE（元数据与规划）+ BE（存储与执行）的角色分工。
- **协议**：Doris 兼容 MySQL 协议，生态工具接入成本低；ClickHouse 有 HTTP 与 native 两套协议，MySQL 协议是有限兼容。
- **能力**：Doris 的 join、物化视图、多表建模更完整；ClickHouse 的单表扫描吞吐与压缩比更强，函数库更"工程师友好"。
- **选型判据**：查询形态以"单表宽扫描 + 聚合"为主、能接受自己管分片 → ClickHouse；要多维建模、频繁多表 join、希望 MySQL 生态无缝接入 → Doris / StarRocks。

## ClickHouse vs Druid

Druid 的卖点是**实时摄取 + 多角色弹性**：摄取、历史、查询角色分离，段（segment）不可变，适合"数据一进来就要能查"的监控大盘。它的代价是角色多、SQL 表达力弱、join 支持有限。

ClickHouse 是"一个进程干所有事"：部署简单、扫描更快、SQL 更完整，但实时摄取要靠 Kafka 引擎 + 物化视图自己搭，弹性也不如 Druid 的多角色模型。判据是"实时性要求是否高于查询表达力"。

## ClickHouse vs Presto

两者根本不在一个层次：Presto 不存数据，是查询层；ClickHouse 存数据，是数据库。组合用法很常见——Presto 把 ClickHouse 当 connector 之一，做跨源联邦查询；ClickHouse 负责"重活"，Presto 负责"拼接"。

把 Presto 当 ClickHouse 用（指望它替代列存库）会得到"什么都能查、什么都慢"的结果。

## ClickHouse vs DuckDB

DuckDB 是同一套"列存 + 向量化"思想在单进程里的实现：没有服务、没有副本，直接读 Parquet / CSV / S3。它适合本地分析与数据科学流程，不适合多用户并发与服务化。

判据非常干净：**要不要 7×24 在线服务**——要就 ClickHouse，不要就 DuckDB，成本差一个量级。

## Selection Checklist

1. 查询是不是"宽表窄取的大范围扫描"？不是 → 先排除 ClickHouse。
2. 需要跨行事务吗？需要 → 排除所有列存引擎，去看 [TiDB](/docs/CS/DB/TiDB/TiDB.md) / [PostgreSQL](/docs/CS/DB/PostgreSQL/PostgreSQL.md)。
3. 需要频繁多表 join 与多维建模吗？需要 → Doris / StarRocks 更省事。
4. 数据已经在湖上、只要联邦查询吗？是 → Presto / Trino。
5. 只在单机分析文件吗？是 → DuckDB。
6. 上面都否、且能接受自己运维分片与副本 → ClickHouse。

## Links

- [ClickHouse](/docs/CS/DB/ClickHouse/ClickHouse.md)
- [Doris](/docs/CS/DB/Doris/Doris.md)
- [Presto](/docs/CS/DB/Presto/Presto.md)
- [Druid](/docs/CS/DB/Druid/Druid.md)
- [DuckDB](/docs/CS/DB/DuckDB/DuckDB.md)

## References

- [ClickHouse vs Others](https://clickhouse.com/docs/faq/general)
- [Apache Doris](https://doris.apache.org/)
- [Trino](https://trino.io/)
