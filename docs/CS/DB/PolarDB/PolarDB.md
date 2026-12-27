> [!IMPORTANT]
> 基线：PolarDB MySQL 8.0.2 / PolarDB PostgreSQL 17（合并社区 17.10）/ PolarDB-X V2.5；官方文档 2026-12 更新。

## Introduction

「PolarDB」在阿里云的产品谱里其实是**两个架构完全不同的系统**，选型前必须先分清，否则会把「加节点扩读」和「加分片扩容」混为一谈：

| 产品 | 架构 | 解决的问题 | 本库分册 |
|------|------|------------|----------|
| **PolarDB 云原生版**（MySQL / PostgreSQL） | 共享存储、计算存储分离 | 一份数据多人算：读扩展、备份快照、秒级切换 | 存储层 / 复制 / 刷脏 / HTAP / 多主 |
| **PolarDB-X 分布式版** | Shared-nothing，CN 与 DN 分离 | 一份数据装不下一个库：分片、分布式事务、MPP | [PolarDB-X](/docs/CS/DB/PolarDB/PolarDB_X.md) |

本文以云原生版为主线，最后一节对照分布式版与同类云原生数据库。判断该用哪条线只需两个问题：**单库能不能装下？写入有没有压满单节点？** 能装下且没压满，就不该引入分片键设计的复杂度。

## Version Baseline

| 项 | 值 |
|----|-----|
| PolarDB MySQL 版 | 大版本 5.6 / 5.7 / 8.0.1 / **8.0.2**；形态为企业版集群版、标准版、多主集群（Limitless） |
| PolarDB PostgreSQL 版 | 大版本 11 / 14 / 15 / 16 / **17** / 18；17 线已合并社区 **17.10** |
| PolarDB-X | **V2.5**（开源版全内核开源：CN / DN / GMS / CDC / Columnar） |
| 集群类型 | 集群版（共享存储，一写多读或多主）、标准版（计算存储分离，共享 ESSD 或 PolarStore） |
| 文档 | 阿里云帮助中心 PolarDB 文档，本轮以 2026-12 更新页为准 |

两个容易记错的点：**MySQL 版最新大版本是 8.0.2，不是 8.4**；**PostgreSQL 版同时维护 11 到 18 六条线**，选型时按社区版本的生态兼容性挑，而不是「越新越好」。

## Mental Model

PolarDB 的所有特性都可以从一句话推出来：**数据只存一份、放在远端多副本存储里，计算节点无状态**。

| 层 | 职责 | 出问题时的表象 | 去哪一册 |
|----|------|----------------|----------|
| 接入层 | 代理、连接复用、读写分离、路由 | 读到自己刚写的旧值、切换后连接不回来 | [计算节点与复制](/docs/CS/DB/PolarDB/Compute_Nodes_and_Replication.md) |
| 计算层 | RW/RO 节点、buffer pool、SQL 执行、并行 | CPU 打满、命中率下降、回放延迟涨 | [刷脏与缓存](/docs/CS/DB/PolarDB/Buffer_Flush_and_Checkpoint.md) |
| 日志层 | redo、LogIndex、binlog、回放 | 只读延迟、恢复时间长、全局 binlog 缺失 | [计算节点与复制](/docs/CS/DB/PolarDB/Compute_Nodes_and_Replication.md) |
| 存储层 | chunk server、副本、ParallelRaft、RDMA | 时延抬升但 QPS 不高、扩缩容卡住 | [PolarStore](/docs/CS/DB/PolarDB/PolarStore_and_PolarFS.md) |
| 形态层 | 一写多读 / 多主 / 分布式 | 加节点不涨 QPS、跨节点查询报错 | [多主](/docs/CS/DB/PolarDB/Multi_Master_Limitless.md)、[PolarDB-X](/docs/CS/DB/PolarDB/PolarDB_X.md) |

记法：**读慢先看命中率，写慢先看存储带宽，只读脏数据看回放延迟，加节点无效看形态是否选错**。

![图 1. PolarDB 的五层账本：读法——从代理到存储五层，每一层都有专属的失败表象，先定位层再谈调优](./img/polardb-mental-model.svg)

## 共享存储架构全景

- **计算节点**：RW 承接写入并生成 redo；RO 只读，靠回放 redo 保持一致。每个节点有独立的 buffer pool，**不共享缓存**。
- **PolarStore**：数据按 chunk 打散到多台 chunk server，每 chunk 多副本用 ParallelRaft 保证一致；PolarCtl 管元数据，PolarSwitch 做路由，计算节点通过 libpfs 挂载。
- **网络**：RDMA 连接计算与存储，软件侧用状态机绕过内核调度，把单次 IO 的开销压到微秒级。
- **代理**：应用连代理地址，按 SQL 类型与路由表分流到 RW 或 RO。

![图 2. 架构全景：读法——上排计算节点各自缓存、下排 chunk server 多副本，中间的 RDMA 网络是新的关键路径](./img/polardb-architecture.svg)

这套架构带来三个直接红利与一个新故障源：

- 红利一：加只读节点不拷数据，分钟级生效。
- 红利二：备份走存储快照，秒级、不占计算资源。
- 红利三：主库故障时 RO 提升为主，配合 LogIndex 追平，切换窗口压到秒级。
- 新故障源：**网络与存储集群**。它通常更可靠，但故障表现是「整体变慢」而不是「报错」，需要专门的时延监控。

## 三种集群形态

| 形态 | 写入能力 | 数据分布 | 跨节点查询 | 适用 |
|------|----------|----------|------------|------|
| **一写多读** | 单节点 | 全量一份 | 天然支持 | 读多写少、报表分离 |
| **多主（Limitless）** | 多节点，库/表级路由 | 全量一份 | **不支持**，需全局只读节点 | SaaS 多租户、游戏分区 |
| **分布式（PolarDB-X）** | 多分片 | 按分区键打散 | 支持（代价高） | 单库装不下、超大并发 |

三者的扩展维度完全不同：一写多读扩的是**读**，多主扩的是**按库/表的写**，分布式扩的是**按分片的写与容量**。

![图 3. 三种集群形态的扩展维度：读法——左扩读、中扩库表级写、右扩分片，选错形态会出现「加了资源不涨性能」](./img/polardb-cluster-shapes.svg)

## 存储层：为什么读也要走网络

数据只存一份，意味着每次未命中的读都要经 RDMA 到 chunk server 取页。这在 OLTP 上可行的前提是「单次 IO 足够快 + 命中率足够高」：

- 快：用户态协议栈 + 状态机调度，避免内核上下文切换。
- 命中：buffer pool 足够大，让绝大多数读走内存。

所以 PolarDB 的性能模型与本地盘 MySQL 有一处根本差异——**buffer pool 命中率是第一指标，磁盘 IOPS 不再是**。命中率一掉，代价直接落在网络上。

细节见 [PolarStore 与 PolarFS](/docs/CS/DB/PolarDB/PolarStore_and_PolarFS.md)（chunk/副本/ParallelRaft/RDMA、读写路径、与 Aurora 的存储层对照）。

## 复制与只读一致性

RO 节点在内存里重建页：读 redo、应用、放回 buffer pool。**LogIndex** 让 RO 只回放自己必须访问的页，并能并行回放——既提速同步，也提速「RO 提升为主」的切换。

对应用而言要记住三档读语义：最终一致（默认）、会话一致、强一致。**事务内一律走主库**，否则同一事务里两次读可能落在延迟不同的节点上。

细节见 [计算节点与复制](/docs/CS/DB/PolarDB/Compute_Nodes_and_Replication.md)（节点角色、LogIndex、三档语义、弹性边界、备份提速原理）。

## 刷脏、缓存与热点

共享存储下刷脏的目的从「让数据文件追上 redo」变成了「控制脏页比例、保住命中率」。两个后果：

- 页写原子性由存储层多副本保证，数据库层不必再维护 doublewrite 副本——但这是**前提依赖**，不能当通用结论搬到自建 MySQL。
- 每个节点各自缓存热点，不共享缓存：没有跨节点等待（不像 RAC 的 `gc` 等待），代价是**热点数据集要在每个 RO 各存一份**。装不下时，加节点不涨 QPS。

细节见 [刷脏与缓存](/docs/CS/DB/PolarDB/Buffer_Flush_and_Checkpoint.md)（写放大链、doublewrite 责任转移、读放大、长事务与 purge 的连锁反应）。

## HTAP：两条路线

- **列存索引（IMCI）**，MySQL 版：为指定表建内存列存副本，优化器自动路由 AP 查询。
- **跨机并行（ePQ）**，PostgreSQL 版：把查询切成 slice 分发到多个 RO，靠共享存储与虚拟分区免去数据重分布。

两者的共同前提都是「数据只有一份、计算可以加」，共同瓶颈都是「存储读带宽」而不是 CPU。

细节见 [HTAP 与 ePQ](/docs/CS/DB/PolarDB/HTAP_ePQ.md)（执行模型、buffer pool 亲和性、三条限制、与专用列存引擎的边界）。

## 多主：把写也扩出去

多主集群（Limitless）用「库/表级路由」代替「分布式事务」：每个对象只能在一个 RW 上写，冲突在路由层被消灭。代价是三条硬限制——**不支持跨 RW 查询、一个对象只有一个写节点、全局只读节点只读**。

细节见 [多主集群](/docs/CS/DB/PolarDB/Multi_Master_Limitless.md)（CC 组件、对象级隔离、63 写节点、多主互备的容量陷阱）。

## 分布式版：另一种扩展

PolarDB-X 走 Shared-nothing：CN 做路由与 2PC 协调、DN 存分片并跑 Paxos、GMS 提供元数据与 TSO、CDC 出 binlog、Columnar 建列存。

细节见 [PolarDB-X](/docs/CS/DB/PolarDB/PolarDB_X.md)（五组件、分区键与 Table Group、TSO+2PC+MVCC、与 OceanBase/TiDB 对照）。

## 运维与成本

备份是快照、恢复是「挂载 + 少量日志回放」；冷数据归档到对象存储；弹性分「加只读 / 升规格 / 扩存储」三类，成本与影响完全不同。

细节见 [运维与成本](/docs/CS/DB/PolarDB/Operations_and_Cost.md)（备份四类、闪回与归档、容量规划三条经验、迁移四必测、成本结构）。

## Comparison

| 维度 | PolarDB 云原生版 | 传统 MySQL 主从 | PolarDB-X / TiDB |
|------|------------------|------------------|-------------------|
| 数据份数 | 1 份（存储层多副本） | N 份 | N 份（分片） |
| 扩读 | 挂载同一份存储 | 拷全量 + 追日志 | 加只读副本 |
| 扩写 | 多主按库/表路由 | 分库分表 | 加分片 |
| 跨节点查询 | 天然支持（一写多读） | 天然支持 | 支持但代价高 |
| 备份 | 存储快照，秒级 | 物理备份，与数据量成正比 | 备份 + 分片协调 |
| 切换 | RO 提升 + LogIndex 追平 | 选主 + 补日志 | 多数派选主 |
| 新故障源 | 网络 + 存储集群 | 磁盘 | 跨分片网络 |

## Facts

| 项 | 值 |
|----|-----|
| MySQL 最新大版本 | 8.0.2（另有 5.6 / 5.7 / 8.0.1） |
| PostgreSQL 版本线 | 11 / 14 / 15 / 16 / 17 / 18；17 线已合并社区 17.10 |
| PolarDB-X 版本 | V2.5 |
| 存储一致性协议 | chunk 副本间 ParallelRaft |
| 计算存储互联 | RDMA（用户态协议栈，绕过内核调度） |
| 只读节点缓存 | 各节点独立 buffer pool，不共享 |
| 多主最大写节点数 | 63 |
| 多主隔离粒度 | 默认库级，可切到数据对象级 |
| 加只读节点耗时 | 分钟级 |
| 备份形态 | 存储快照 + 日志（redo/binlog） |
| 冷数据去处 | 对象存储（OSS），支持按分区 / IBD / TTL 归档 |

## Reading Path

- 想搞懂「数据只存一份怎么保证不丢」→ [PolarStore 与 PolarFS](/docs/CS/DB/PolarDB/PolarStore_and_PolarFS.md)
- 想搞懂「只读节点为什么会有延迟」→ [计算节点与复制](/docs/CS/DB/PolarDB/Compute_Nodes_and_Replication.md)
- 想搞懂「为什么加了节点不涨 QPS」→ [刷脏与缓存](/docs/CS/DB/PolarDB/Buffer_Flush_and_Checkpoint.md)
- 想做实时分析 → [HTAP 与 ePQ](/docs/CS/DB/PolarDB/HTAP_ePQ.md)
- 写入压满单节点 → [多主集群](/docs/CS/DB/PolarDB/Multi_Master_Limitless.md)
- 单库装不下 → [PolarDB-X](/docs/CS/DB/PolarDB/PolarDB_X.md)
- 要做备份、归档、成本核算 → [运维与成本](/docs/CS/DB/PolarDB/Operations_and_Cost.md)
- 想横向看云原生数据库 → [云原生横向对照](/docs/CS/DB/PolarDB/Cloud_Native_Comparison.md)

## Links

- [DB](/docs/CS/DB/DB.md)
- [OceanBase](/docs/CS/DB/OceanBase/OceanBase.md)
- [MySQL](/docs/CS/DB/MySQL/MySQL.md)
- [PostgreSQL](/docs/CS/DB/PostgreSQL/PostgreSQL.md)
- [TiDB](/docs/CS/DB/TiDB/TiDB.md)
- [Oracle](/docs/CS/DB/Oracle/Oracle.md)

## References

1. [PolarDB 技术解读（共享存储与关键特性）](https://help.aliyun.com/zh/polardb/polardb-for-mysql/polardb-key-technologies/)
2. [PolarDB MySQL 版各版本功能对照](https://help.aliyun.com/zh/polardb/polardb-for-mysql/version-comparison)
3. [PolarDB MySQL 版发布记录](https://help.aliyun.com/zh/polardb/polardb-for-mysql/release-notes)
4. [多主集群（Limitless）库表多主形态](https://help.aliyun.com/zh/polardb/polardb-for-mysql/user-guide/multi-master-cluster-edition-database-or-table)
5. [多主集群使用说明与限制](https://help.aliyun.com/zh/polardb/polardb-for-mysql/user-guide/usage-1)
6. [PolarDB PostgreSQL 版 ePQ 架构原理](https://help.aliyun.com/zh/polardb/polardb-for-postgresql/polardb-for-postgresql-htap-architecture)
7. [PolarDB for PostgreSQL LogIndex](https://polardb.github.io/polardb-pg-docs/theory/logindex.html)
8. [PolarDB-X V2.4 列存引擎开源（五组件架构）](https://www.alibabacloud.com/blog/official-open-source-of-polardb-x-v2-4-columnar-engine_601302)
9. [PolarDB Limitless 集群与分布式扩展的技术细节](https://www.alibabacloud.com/blog/technical-secrets-of-polardb-limitless-clusters-and-distributed-scaling_602130)
10. [PolarDB PostgreSQL 版 17 版本说明（合并社区 17.10）](https://help.aliyun.com/zh/polardb/polardb-for-postgresql/2026-pg-17)
