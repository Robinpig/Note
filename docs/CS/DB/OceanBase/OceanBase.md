# OceanBase

> [!IMPORTANT]
> 本文以 **OceanBase 社区版 4.4.2（v4.4.2_CE_BP3，LTS）** 为基线；4.5.0 / 4.6.0 / 5.0.1 等后续敏捷线的增量单列说明。

## Version Baseline

| 版本 | 时间 | 定位 |
| :-- | :-- | :-- |
| 4.2.5 LTS | 2023 起 | 事务处理线（TP） |
| 4.3.5 LTS | 2024 起 | 分析处理线（AP） |
| 4.4.0 | 2025-07-08 | **同时支持 Shared-Nothing 与 Shared-Storage**；引入独立日志服务 LogService |
| 4.4.1 | 2026 | 功能与性能增强 |
| **4.4.2 LTS** | 2026 | **TP/AP 大融合**：集成 4.2.5 的事务能力与 4.3.5 的分析能力 |
| 4.5.0_CE | 2025-12-03 | 面向 AI 场景的敏捷迭代版本 |
| 4.6.0 | 2026-07-17 | 原生 SQL 混合检索、列存副本、Skip Index、Append-Only 表、Compaction TTL |
| 5.0.1 | 2026-07-24 | 4.6.0 的延续版本 |

社区版**仅提供 MySQL 模式**（Oracle 兼容模式在企业版），License 为 Apache 2.0。

> [!WARNING]
> 网上大量「OB 3.x 合并/转储」「RootServer 集群」的资料不能直接套用：4.x 是架构级重写，复制单位从「分区」变成「日志流」，元数据与资源模型也重做过。看旧文先确认版本线。

## Introduction

OceanBase 是蚂蚁集团自研的分布式关系型数据库：Shared-Nothing 集群 + Paxos 复制，跑在通用服务器上，兼容 MySQL 协议与生态。最常见的入口场景就是「单机 MySQL 顶不住了」。

官方给出的能力边界：单集群 1500+ 节点、PB 级数据、单表超万亿行；RPO = 0、RTO < 8 秒；存储成本相比传统方案省 70%–90%（来自编码压缩 + 增量/基线分层的存储结构）；同一集群内支持 HTAP。

这四组数字分别对应四套机制：**扩展性来自 Tablet 分区，RPO 来自日志流多数派，RTO 来自重新选举，成本来自 LSM 式分层压缩**。

## Mental Model

OceanBase 的问题都能落到四层，判断时先定位层：

| 层 | 关键对象 | 决定什么 | 出问题的表象 |
|---|---|---|---|
| 接入层 | OBProxy（ODP） | SQL 路由、切换透明 | 连接失败、路由到错节点 |
| 事务层 | GTS、两阶段提交 | 提交原子性、可见性 | 提交慢、跨分区事务吞吐低 |
| 日志流 | Paxos 组、主副本 | RPO = 0、RTO | 副本落后、选举频繁 |
| 存储层 | MemTable、SSTable | 读放大、空间、合并窗口 | 查询变慢、空间不降、IO 抖动 |

![图 1. OceanBase 的四层账本：读法——先判断形态（SN / SS），再判断层（接入 / 事务 / 日志流 / 存储）](./img/ob-mental-model.svg)

另外必须先分清**部署形态**：Shared-Nothing（数据在本地盘，日志流承载复制）与 Shared-Storage（4.4 起，数据在共享存储，LogService 独立持久化日志，OBServer 变成无状态计算节点）。同一个词「副本」在两种形态下的含义不同。

## Architecture

集群由多个对等节点（OBServer）组成，每个节点是一个 `observer` 单进程，内部同时跑 SQL、事务与存储引擎。一组可用性相近的节点构成 Zone（带 IDC 与 Region 属性），容灾布局就是围绕 Zone 表达的。

表按分区拆，每个物理分区是一个 **Tablet**；4.x 用**日志流**统一日志与复制：Tablet 归属日志流，日志流多副本分布在不同 Zone，副本间用自研 Paxos 维持共识，主副本唯一接受写入，多数派持久化成功才确认写入。

接入层 OBProxy 无状态，把 SQL 路由到正确节点，主副本切换与扩缩容对应用透明。

细节见 [Architecture](/docs/CS/DB/OceanBase/Architecture.md)。

## Storage

写路径是 LSM 式增量 + 基线分层：DML 写 MemTable → 冻结转储成 L0 SSTable → L0 合并成 L1 → 每天低峰期归并成只读的 **Major SSTable**（合并）。

分层换来两件事：基线只读 + 高压缩比（这就是 70%–90% 存储成本优势的来源），但也欠下读放大——一次读要叠多个 SSTable。所以监控要同时盯「转储/合并是否积压」与「内存水位」。

细节见 [Storage](/docs/CS/DB/OceanBase/Storage.md)。

## Transaction

时间戳统一由 **GTS**（租户内连续递增时间戳服务）提供：提交时取一个时间戳作为提交版本号，读数据时跳过版本号更大的版本——快照读与写入互不阻塞就靠这一条。

跨分区 DML 走优化过的两阶段提交；分区键选得散，跨分区事务比例就高，代价体现在整体吞吐而不是单条 SQL 耗时上。

细节见 [Transaction](/docs/CS/DB/OceanBase/Transaction.md)。

## Tenants

资源按 **Unit → 资源池 → 租户** 三层分配：Unit 是 observer 进程内按租户切出的虚拟容器（CPU、内存、日志盘配额），同一租户分布在各节点的 Unit 组成资源池，租户绑定资源池。

隔离发生在进程内部，所以一套集群能承载大量小库，而不必像 MySQL 那样一库一实例。集群自带 `sys` 系统租户，业务应另建租户。

细节见 [Tenants](/docs/CS/DB/OceanBase/Tenants.md)。

## Deployment

两条路线：Docker 镜像（`oceanbase/oceanbase-ce`）只用于快速起测试环境，单实例、不适用生产与 K8s（K8s 用 ob-operator）；生产用 OBD 按 YAML 拓扑拉起集群。

最容易踩的不是参数，而是**端口与用户名写法**：2881 SQL / 2882 RPC / 2883 OBProxy / 2884 指标；直连 `user@tenant`，经代理 `user@tenant#cluster`。

细节见 [Deployment](/docs/CS/DB/OceanBase/Deployment.md)。

## Migration

迁移走 OMS 社区版四段：结构迁移 → 全量迁移 → 增量同步（订阅源库 binlog）→ 数据校验，支持反向增量以便回退。

兼容是「协议 + 语法」层面，不等于逐条等价：必须显式建主键、主键要包含分区键、用户名带租户、隔离级别默认是 RC 而非 MySQL 的 RR。

细节见 [Migration](/docs/CS/DB/OceanBase/Migration.md)。

## HTAP and AI

4.4.2 把 TP 与分析两条 LTS 线合并，但「同一集群既能 TP 又能 AP」不等于互不影响：AP 查询照样争 CPU 与内存，隔离靠租户与 Unit 配额。

后续敏捷线继续加码：4.6 引入列存副本（分析走列存、路由按负载）、Skip Index、Append-Only 表与原生混合检索（HNSW / IVF 向量索引）。

细节见 [HTAP_AI](/docs/CS/DB/OceanBase/HTAP_AI.md)。

## Comparison

| 维度 | OceanBase 4.4.2 | TiDB | PolarDB | MySQL |
|---|---|---|---|---|
| 复制与一致性 | 日志流 + 自研 Paxos，RPO=0 | Raft（Multi-Raft） | 共享存储 + 多副本 | 主从 binlog（异步/半同步） |
| 存储引擎 | LSM 式增量 + 基线（行存，4.6 起可列存副本） | TiKV（RocksDB） | 共享存储 + 本地缓存 | InnoDB（B+ 树原地更新） |
| 多租户 | 原生（Unit / Pool / Tenant） | 无原生租户隔离 | 多集群形态 | 一库一实例 |
| 存算分离 | 4.4 起支持（SS + LogService） | 近年推进 | 天生共享存储 | 不支持 |
| 兼容 | MySQL 模式（社区版） | MySQL 协议 | MySQL / PG 双引擎 | — |
| 典型入口 | 单机 MySQL 顶不住、要金融级 RPO=0 | 分库分表改造、HTAP | 云上弹性 | 单机 |

选择问三句：是否必须 RPO=0 且能接受 LSM 的读放大（OceanBase）；是否更看重 MySQL 生态与水平扩展的成熟度（TiDB）；是否在云上、要存储与计算分别弹性（PolarDB）。

## Reading Path

| 想解决的问题 | 读哪一页 |
|---|---|
| 节点、Zone、Tablet、日志流怎么组织 | [Architecture](/docs/CS/DB/OceanBase/Architecture.md) |
| 转储/合并/压缩与读放大的关系 | [Storage](/docs/CS/DB/OceanBase/Storage.md) |
| 提交慢、跨分区事务多怎么办 | [Transaction](/docs/CS/DB/OceanBase/Transaction.md) |
| 租户怎么建、资源怎么隔离 | [Tenants](/docs/CS/DB/OceanBase/Tenants.md) |
| 起测试环境或部署生产集群 | [Deployment](/docs/CS/DB/OceanBase/Deployment.md) |
| 从 MySQL 迁过来要注意什么 | [Migration](/docs/CS/DB/OceanBase/Migration.md) |
| HTAP 怎么隔离、AI 能力在哪个版本 | [HTAP_AI](/docs/CS/DB/OceanBase/HTAP_AI.md) |

## Links

- [DB](/docs/CS/DB/DB.md)
- [MySQL](/docs/CS/DB/MySQL/MySQL.md)
- [TiDB](/docs/CS/DB/TiDB/TiDB.md)
- [PolarDB](/docs/CS/DB/PolarDB/PolarDB.md)
- [canal](/docs/CS/DB/Middleware/canal.md)

## References

1. [OceanBase 版本发布记录（社区版）](https://www.oceanbase.com/docs/community-observer-cn-1000000001940808)
2. [OceanBase 系统架构（社区版文档）](https://www.oceanbase.com/docs/community-observer-cn-10000000000901181)
3. [OceanBase 整体架构（V4.0 社区版文档）](https://www.oceanbase.com/docs/community-observer-cn-10000000000900890)
4. [使用 Docker 部署 OceanBase](https://github.com/oceanbase/docker-images/blob/main/oceanbase-ce/README_CN.md)
5. [OMS 社区版概述](https://www.oceanbase.com/docs/community-oms-cn-1000000006682591)
6. [迁移 MySQL 数据至 OceanBase 社区版](https://www.oceanbase.com/docs/community-oms-cn-1000000006682553)
