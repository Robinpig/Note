# Doris

> [!IMPORTANT]
> 本文以 **Apache Doris 4.1.6**（4.1 线，2026-12）为基线。

## Version Baseline

| 版本 | 关键变化 |
| :-- | :-- |
| 2.0 | Nereids 优化器成为默认 CBO；Unique 模型统一走 merge-on-write |
| 2.1 | 异步物化视图；Group Commit；倒排索引成熟 |
| 3.0 | 存算分离（cloud mode）：计算与存储解耦，元数据交给 Meta Service |
| 4.0 | 向量检索与湖仓能力成体系 |
| **4.1** | **Segment V3 存储格式**、AI + Search（混合检索、长上下文、超宽表）、湖格式全生命周期管理 |

4.1 线持续打补丁（4.1.x），小版本之间兼容；跨大版本升级前要核对存储格式与默认参数变化。

## Introduction

Apache Doris 是 MPP 架构的实时分析型数据库，对外说 MySQL 协议，对内是"FE + BE"两类进程：FE 管元数据与查询规划，BE 管存储与执行。它的定位是**把"报表、即席查询、数仓、湖仓加速"这四类需求塞进一套系统**，用运维一体化换掉此前常见的"多套引擎拼装"。

这套定位决定了它的结构：没有"只做计算的节点"和"只做存储的节点"的强绑定（3.0 起可选解耦），也没有独立的元数据服务（除 cloud mode 的 Meta Service），集群最小形态就是 FE + BE 两类进程。

## Mental Model

Doris 的所有问题都能落到四层之一，判断瓶颈时先定位层，再谈参数：

| 层 | 在哪里 | 关键对象 | 出问题时的表象 |
|---|---|---|---|
| SQL 层 | FE（Java） | Nereids 优化器、Catalog、物化视图 | 扫描量异常大、计划选错、统计信息过期 |
| 执行层 | BE（C++） | Fragment、Pipeline、Runtime Filter | CPU 打不满或跑不满核、join 溢出 |
| 存储层 | BE 本地盘 / 对象存储 | Tablet、Rowset、Segment、Compaction | 版本堆积、空间不回收、随机读慢 |
| 湖仓层 | 外部 Catalog / 对象存储 | Hive、Iceberg、Hudi、Paimon | 外表扫描慢、文件裁剪不生效 |

![图 1. Doris 的四层账本：读法——先问这个瓶颈属于哪一层，再决定翻哪一册](./img/doris-mental-model.svg)

一句话记法：**慢在"扫太多"是 SQL 层，慢在"扫不快"是执行层，慢在"版本太多"是存储层，慢在"读了远端文件"是湖仓层**。

## Architecture

FE 有 Leader / Follower / Observer 三种角色，元数据一致性靠 BDB JE（Leader 选举 + journal 复制）：Leader 唯一，Follower 参与选举，Observer 只读、用来横向扩展查询并发。BE 存 tablet、执行 Fragment。

3.0 起支持**存算分离**（cloud mode）：FE 无状态、BE 只做带缓存的算力节点，元数据交给 Meta Service、数据放对象存储。两种形态共用 SQL 与存储格式，但缓存命中率与 IO 特征完全不同。

细节见 [Architecture](/docs/CS/DB/Doris/Architecture.md)。

## Data Model

三种模型决定"同 key 怎么合并"：Duplicate 不去重、Aggregate 按聚合函数合并、Unique 用 merge-on-write 只保留最新一行。

两级切分决定"怎么并行"：Partition 按时间/范围切大块（决定能裁掉多少），Bucket 按 hash 切并行单元（决定一个分区能被多少 BE 同时处理），两者相乘就是 Tablet——副本、compaction、迁移的最小单位。

细节见 [Data_Model](/docs/CS/DB/Doris/Data_Model.md)。

## Storage

写入不是原地改文件：每次导入生成一个带版本号的 Rowset，查询时按版本合并可见结果，后台 compaction 负责把版本收敛。版本积压是"导入很顺但查询变慢"的最常见原因。

4.1 的 Segment V3 把列元数据从文件尾 footer 里抽出来按需加载：官方在 7000 列 / 10000 个 segment 上，打开耗时从 65s 降到 4s、内存从 60GB 降到 1GB 以下——这是为超宽表与随机读准备的。

细节见 [Storage](/docs/CS/DB/Doris/Storage.md)。

## Query

一条 SQL 过四关：改写（物化视图透明替换、谓词下推）→ Nereids 用 CBO 选计划 → Pipeline + 向量化执行 → Runtime Filter 边跑边裁剪。

分布方式直接决定网络成本：Colocate Join 几乎不搬数据，Bucket Shuffle 搬一边，Shuffle 两边都搬。所以"join 慢"先问分布是否对齐。

细节见 [Query](/docs/CS/DB/Doris/Query.md)。

## Ingestion

四条导入路：Stream Load（应用推）、Broker Load（Doris 拉）、Routine Load（常驻消费 Kafka）、Insert Into（SQL 直写）。事务语义靠 **label 幂等 + 版本原子可见**：一批数据一个版本，失败整批不可见，重发同 label 不会写两遍；跨系统一致性用 2PC。

细节见 [Ingestion](/docs/CS/DB/Doris/Ingestion.md)。

## Lakehouse

Multi-Catalog 把"数据在哪"抽象掉：内部表、Hive、Iceberg、Hudi、Paimon、JDBC、Elasticsearch 都能用一条 SQL 访问。4.1 把这套能力扩到"全生命周期"——不止读，还包括写入与元数据维护。

同一版本还把结构化过滤、全文检索、向量检索放进同一个计划：先按条件裁数据、再算相似度，顺序反了就等于丢掉 ANN 索引的收益。

细节见 [Lakehouse](/docs/CS/DB/Doris/Lakehouse.md)。

## Operations

四个后台循环决定稳定性：compaction（版本收敛与空间回收）、副本修复、BE 内存管理、扩缩容迁移。三个最该看的信号：版本数与 pending compaction、tablet 数与分桶粒度、查询 profile 里的扫描行数。

细节见 [Operations](/docs/CS/DB/Doris/Operations.md)。

## Comparison

| 维度 | Doris 4.1 | ClickHouse | Druid | DuckDB |
|---|---|---|---|---|
| 定位 | MPP 实时数仓 + 湖仓加速 | 单表极速分析 | 实时时序/事件分析 | 进程内分析引擎 |
| 架构 | FE + BE（可选存算分离） | 单进程多分片（可选集群） | 多角色集群（摄取/查询/协调） | 单进程、无服务 |
| 多表 join | 强项（CBO + colocate） | 近年增强，非主战场 | 弱（预聚合为主） | 单机内强 |
| 更新模型 | Unique MoW 支持更新/删除 | 依赖 MergeTree 变体 | 不可变分片 + 预聚合 | 事务内更新 |
| 数据湖 | Multi-Catalog 读写 | 外表 + 部分引擎 | 摄取为主 | 直读 Parquet/CSV/S3 |
| 运维形态 | 两类进程 + 一体化运维 | 单机简单、集群较松 | 角色多、组件多 | 零运维 |

选择问三句：是否需要频繁多表 join 与统一数仓（Doris）；是否以单表大宽表扫描为主且能接受较弱 join（ClickHouse）；是否以不可变事件流 + 预聚合为主（Druid）；是否要嵌进进程里直接查文件（DuckDB）。

## Reading Path

| 想解决的问题 | 读哪一页 |
|---|---|
| FE/BE 各管什么、存算分离差在哪 | [Architecture](/docs/CS/DB/Doris/Architecture.md) |
| 三种模型怎么选、tablet 怎么切 | [Data_Model](/docs/CS/DB/Doris/Data_Model.md) |
| 版本堆积、空间不回收、随机读慢 | [Storage](/docs/CS/DB/Doris/Storage.md) |
| 一条 SQL 慢在哪、join 为什么搬数据 | [Query](/docs/CS/DB/Doris/Query.md) |
| 导入怎么保证不重不丢 | [Ingestion](/docs/CS/DB/Doris/Ingestion.md) |
| 外表慢、混合检索怎么写 | [Lakehouse](/docs/CS/DB/Doris/Lakehouse.md) |
| 扩缩容、compaction 调优、升级顺序 | [Operations](/docs/CS/DB/Doris/Operations.md) |

## Links

- [ClickHouse](/docs/CS/DB/ClickHouse/ClickHouse.md)
- [Druid](/docs/CS/DB/Druid/Druid.md)
- [DuckDB](/docs/CS/DB/DuckDB/DuckDB.md)
- [DataBases](/docs/CS/DB/DB.md)

## References

1. [Apache Doris 官网](https://doris.apache.org/)
2. [Apache Doris 4.1.0 Release Notes](https://doris.apache.org/zh-CN/releases/v4.1/release-4.1.0/)
3. [Apache Doris 4.1：面向 AI + Search 的统一数据存储与检索底座](https://selectdb.com/blog/1681)
4. [apache/doris GitHub](https://github.com/apache/doris)
