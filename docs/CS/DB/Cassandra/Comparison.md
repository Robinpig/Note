## Introduction

Cassandra 不是“万能数据库”，选它意味着接受其设计权衡。本页把它与相近系统横向对比，并给出选型判断框架，帮助决定“何时用、何时换”。

> 基线：Cassandra 5.0.9。对照项含 HBase、MongoDB、DynamoDB、ScyllaDB、TiDB/CockroachDB。

## One Table, Six Systems

先看总表，再看后面的逐项差异。横向读这一张，比逐篇读六份介绍更快定位"我到底缺哪一条能力"：

| 系统 | 数据模型 | 分区与扩展 | 一致性能力 | 事务边界 | 二级索引 | 运维形态 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Cassandra 5.0.9 | 宽列（partition + clustering） | 哈希 token 环 + vnode，无主 | 可调 CL；LWT 单分区线性一致 | 单分区 LWT，无跨分区 ACID | 本地索引 + SAI（不支持 `LIKE`） | 自建，节点对等 |
| HBase | 宽列，按 rowkey 有序 | rowkey 区间切 region，有主 | 行级强一致 | 单行原子，跨行需自建 | 弱，常外挂 Phoenix / ES | 依赖 HDFS + ZooKeeper |
| MongoDB | 文档（BSON） | 分片集群，mongos + config server | 副本集，可调 read/write concern | 多文档 ACID 事务 | 丰富（复合、多键、文本、地理） | 自建或 Atlas |
| DynamoDB | KV / 文档 | 托管哈希分区 | 最终一致或强一致读 | 单表事务与有限批量事务 | GSI / LSI，能力受限 | 全托管，受配额约束 |
| ScyllaDB | 宽列，CQL 兼容 | shard-per-core，无主 | 与 Cassandra 同语义 | 同 Cassandra 路线 | 跟随 Cassandra 版本进度 | 自建或商业版 |
| TiDB | 关系表（KV 底座） | region 分片 + PD 调度 | 快照隔离 | 完整 ACID，含跨行 | 完整二级索引 | 类 MySQL 运维 |

这张表的读法是**先删后比**：先划掉事务边界不够的，再划掉查询表达力不够的，最后剩下的才比性能和成本。

## Where the Write Amplification Lands

同为 LSM 家族，Cassandra / HBase / ScyllaDB 的放大点几乎一致：写放大来自 compaction，读放大来自"要合并的版本数"。差别只在合并的实现与调参自由度——Cassandra 用 STCS/LCS/TWCS/UCS 表达策略，HBase 用 minor/major compaction 与 stripe，ScyllaDB 用 shard 内更少锁竞争的合并线程。

文档库与分布式 SQL 的放大点不同：MongoDB 的写放大更多来自索引数量与 WiredTiger 的 checkpoints，TiDB 则来自 MVCC 版本链与 region 分裂迁移。**"谁更快"这个问题必须先固定成"在哪种放大上更省"，否则横向数字没有可比性。**

## Cassandra vs HBase

| 维度 | Cassandra | HBase |
| --- | --- | --- |
| 架构 | 无主 P2P | HMaster + RegionServer（有主） |
| 外部依赖 | 自带 | 强依赖 HDFS + ZooKeeper |
| 一致性 | 可调；quorum + read repair，LWT 单分区线性一致 | 行级强一致 |
| 多 DC | 内建、一等公民 | 外部复制、较繁琐 |
| 读写模型 | LSM、cell timestamp / LWW | LSM、LWW |
| 运维复杂度 | 中（节点对等） | 高（组件多） |
| 适用 | 写多、多地域、AP | 强一致、Hadoop 生态内 |

两者都是 LSM + LWW 的宽列存储，但 HBase 把“强一致 + 生态”做到极致，Cassandra 把“去中心 + 多 DC + 易扩展”做到极致。这里的“一致”都不能脱离 CL、拓扑和故障窗口理解。

## Cassandra vs MongoDB

- MongoDB 是**文档模型**（嵌套 JSON、灵活 schema、聚合管道），Cassandra 是**宽列 + 按查询建表**。
- MongoDB 4.0+ 有**多文档 ACID 事务**；Cassandra 5.0.9 只有单 partition LWT，logged batch 提供 batchlog 恢复，不是跨文档/跨分区 ACID。
- 选 MongoDB：需要灵活文档、复杂查询、事务；选 Cassandra：需要线性写扩展、多 DC、极致可用。

## Cassandra vs DynamoDB

- DynamoDB 是 AWS 托管、按容量/按请求计费的“Cassandra 精神续作”：同样以哈希主键定位，提供可调一致性与多 AZ。
- 区别在于 DynamoDB 免运维但锁定云、成本模型不同，并受 service/item/partition 配额约束；Cassandra 自建可控、可跨云/混合，但 partition、mutation 与 compaction 仍有自身保护阈值，并非“没有大小上限”。
- 许多团队在两者间迁移，拐点通常是成本、云锁定、吞吐模型、运维能力或查询建模，而不是单纯性能数字。

## Cassandra vs ScyllaDB

- **ScyllaDB** 是 Cassandra 的 **C++ / Seastar 重写**，保持 CQL/协议兼容路线，用 shard-per-core、无 GC 的架构争取更低尾延迟与更高吞吐。
- 代价是生态/工具差异、商业版特性，以及不同版本对 SAI、Vector、Trie/BTI 等新能力的兼容进度。
- 若现有 Cassandra 受 GC 尾延迟或堆压力困扰，ScyllaDB 是直接对标的解法，但迁移前必须按目标版本逐项验证 schema、驱动、工具链和运维流程。

## Cassandra vs Distributed SQL

- TiDB / CockroachDB 提供**分布式 SQL + 跨 region ACID**（CockroachDB 使用 TrueTime/HLC 类机制，TiDB 基于 Percolator），牺牲部分写扩展换“强一致 + 标准 SQL + join”。
- 选分布式 SQL：需要事务与 SQL 表达力优先；选 Cassandra：写吞吐、多 DC 可用性与简单 KV/宽列访问优先。

## Modernization Note

5.0 削弱了多条旧经验法则，但新能力仍有边界：

- **SAI 不是万能索引**——它支持标量等值/范围、集合包含、索引列 `AND`/`OR`/`IN` 与实验性 ANN，不支持 `LIKE`，也不消除无 partition 约束时的 fan-out，见 [Indexing](/docs/CS/DB/Cassandra/Indexing.md)。
- **LWT 延迟降低但语义未变**——Paxos v2 将写路径从默认 v1 的约四轮往返降至约两轮；仍是单 partition CAS，不是跨分区事务，见 [Consistency](/docs/CS/DB/Cassandra/Consistency.md)。
- **UCS 统一 compaction 参数空间**——CEP-26 让 STCS/LCS/TWCS 的选择更连续，但标准 profile 默认仍是 STCS；采用 `cassandra_latest.yaml` 或表级配置才会默认使用 UCS，见 [Compaction](/docs/CS/DB/Cassandra/Compaction.md)。
- **Trie/BTI 不是版本号自动解锁**——Trie memtable 由 profile/表选项选择，BTI 由全局 `sstable.selected_format` 选择；滚动升级还要核对 `storage_compatibility_mode`，该模式不统一门控 SAI。
- **Vector Search 仍 experimental**——5.0.9 ANN 限制 CL、分页、聚合、过滤与数据目录布局，不能按成熟向量数据库评估。

## Three Questions Before Choosing

选型可以用三个问题收敛，顺序不能换：

1. **一致性边界在哪？** 只有单分区需要原子性 → Cassandra 的 LWT 够用；需要跨行跨表事务 → 直接排除 Cassandra 与 DynamoDB。
2. **查询是"按主键取"还是"按条件找"？** 按主键取是 Cassandra 的主场；需要 ad-hoc 组合条件、聚合、join → 要么前置搜索/OLAP 系统，要么选分布式 SQL。
3. **谁来运维、要不要跨云？** 没有专职 SRE 或希望按量付费 → 托管（DynamoDB / Atlas）；要求跨云、混合部署、数据主权 → 自建 Cassandra 系列。

三个问题都通过之后，才轮到比较延迟与成本；在这之前比性能，等于拿不同放大模型下的数字互相证明。

## Selection Framework

**倾向选 Cassandra 当**：写多读少或读写均衡、需要多数据中心容灾、追求线性扩展与节点对等运维、能接受按查询建表、不需要跨分区事务/复杂 join。

**不应选 Cassandra 当**：需要复杂 ad-hoc 查询/聚合、需要跨行 ACID 事务、团队不愿做反范式建模、数据量小到单机就能扛，或需要成熟的分词全文/向量检索。

## Links

- [Cassandra](/docs/CS/DB/Cassandra/Cassandra.md)
- [HBase](/docs/CS/DB/HBase/HBase.md)

## References

- [Apache Cassandra](https://cassandra.apache.org/)
- [Cassandra Case Studies](https://cassandra.apache.org/_/case-studies.html)
- [Cassandra 5.0.9 Source](https://github.com/apache/cassandra/tree/cassandra-5.0.9)
