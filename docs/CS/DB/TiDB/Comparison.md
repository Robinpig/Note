> [!IMPORTANT]
> 本篇只做**机制级对照**：TiDB 侧事实取 v26.9.0 / v8.5 LTS 源码与文档，对照产品的结论取各自主流架构口径，具体默认值以对方版本文档为准。

## Introduction

「TiDB 和 X 有什么区别」这个问题在选型会上反复出现，但大多数回答都停在功能表——都支持分布式、都支持 MySQL 协议、都能水平扩。真正决定运维成本与性能下限的，是四个机制问题的答案：

1. **分片是谁做的**（应用 / 中间件 / 内核）？
2. **副本一致性用什么协议**（Raft / Paxos / 共享存储 / 主从）？
3. **跨分片事务怎么保证原子性**（2PC / 单机事务 / 不保证）？
4. **分析负载怎么承接**（独立数仓 / 内置列存 / 行列混存）？

本页就按这四个问题把 TiDB 与四类主要对手摆在一起：MySQL 分库分表、OceanBase、PolarDB、CockroachDB。

## The Four Questions

| 问题 | 答案决定什么 |
| :--- | :--- |
| 分片归属 | 应用改造量、扩容是否需要迁移数据、跨片查询能不能做 |
| 副本协议 | 写延迟下限（几跳网络）、故障切换时间、脑裂风险 |
| 跨片事务 | 能否用单库语义写业务、是否需要最终一致兜底 |
| 分析承接 | 是否要维护第二套系统、数据新鲜度（T+1 还是秒级） |

## Comparison Table

| 维度 | TiDB | MySQL 分库分表 | OceanBase | PolarDB | CockroachDB |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 分片 | 内核按 Range 切 Region | 应用/中间件按分片键 | 内核分区 + 多副本 | 共享存储，一写多读 | 内核按 Range 切 |
| 副本协议 | Raft（multi-raft，每组独立） | MySQL 主从（异步/半同步） | Paxos（多副本强一致） | 共享存储 + 物理复制 | Raft |
| 跨片事务 | Percolator 2PC + TSO | 中间件拼装，通常不保证 | 分布式事务（两阶段） | 单主多副本，事务在存储侧 | 2PC over Raft（intent） |
| 授时 | PD TSO（`physical<<18\|logical`） | 无全局时钟 | 全局时间服务 | 无全局授时需求 | HLC（混合逻辑时钟） |
| 列存/HTAP | TiFlash（Learner 复制 + MPP） | 需外挂数仓 | 行列混存同一副本 | 列存 + 内存列索引 | 无内置列存 |
| 协议兼容 | MySQL | 原生 MySQL | MySQL | MySQL | PostgreSQL |
| 扩容代价 | Region 迁移（自动、在线） | 数据重分布（通常要停机/双写） | 分区迁移 | 加只读节点几乎零迁移 | Range 迁移 |
| 典型写延迟下限 | 2PC + Raft 多数派 | 单机事务（最快） | Paxos 多数派 | 共享存储写 | 2PC + Raft |
| 主要代价 | 链路长、Region 调度开销 | 应用改造、扩容痛苦 | 部署与运维复杂 | 存储绑定厂商 | 写放大、SQL 兼容面窄 |

## Vs MySQL Sharding

分库分表（[ShardingSphere](/docs/CS/DB/Middleware/ShardingSphere.md)、[TDDL](/docs/CS/DB/Middleware/TDDL.md)）的本质是**把分片逻辑留在应用侧**：

- 分片键由人定，跨片查询要么广播要么建冗余表；
- 跨片事务靠「本地事务 + 补偿」或干脆放弃，最终一致由业务兜底；
- 扩容是**最难的一步**：要搬迁存量数据，通常伴随双写与灰度。

TiDB 把这些全搬进内核，代价是**每一次写都多了 2PC 与 Raft 两段固定开销**。所以边界很清楚：**单机 MySQL 能满足容量与并发时，分库分表更省事；一旦「跨片事务/在线扩容/跨片聚合」成为常态需求，内核分片路线才划算**。

一个具体的量化直觉：单行点写在 MySQL 上是「一次 B+ 树更新」，在 TiDB 上是「一次 Raft 多数派 + 一次 2PC 的 prewrite/commit」。这也是为什么 TiDB 适合「单表能撑但总量撑不住」的场景，而不适合「极致单行 QPS」的场景。

## Vs OceanBase

两者常被放在一起比，因为都是「国产分布式关系型 + MySQL 兼容」。机制差异集中在三处：

| 差异点 | TiDB | OceanBase |
| :--- | :--- | :--- |
| 一致性协议 | Raft（multi-raft，每 Region 一组） | Paxos（多副本，副本组粒度不同） |
| 存储组织 | 行存 TiKV + 列存 TiFlash（两套引擎） | 行列混存于同一副本（同一份数据两种组织） |
| 部署形态 | 无共享（shared-nothing），计算存储进程分离 | 单进程多租户，资源按租户隔离 |

由此推出的实践差别：

- **TiFlash 是「另一份副本」**，建列存就要多一份存储；OceanBase 的行列混存是同一副本内的不同组织，空间开销小但实现耦合更紧；
- **TiDB 的 SQL 层与存储层可独立扩缩**（分开部署），OceanBase 的扩缩容以「租户/Zone」为单位；
- 两者的成本模型不同：TiDB 的列存副本有额外存储成本，OceanBase 的混合存储对单机资源要求更高。

## Vs PolarDB

PolarDB 走的是**共享存储**路线（PolarFS + 一写多读），这与 TiDB 的 shared-nothing 是两条根本不同的路：

| 维度 | TiDB | PolarDB |
| :--- | :--- | :--- |
| 存储 | 每个 TiKV 本地盘，三副本 | 共享存储层，多节点访问同一份数据 |
| 写路径 | Raft 多数派 + 2PC | 单写节点写共享存储，物理复制给只读节点 |
| 读扩展 | 加 TiKV/TiFlash 节点，数据要迁移 | 加只读节点，几乎不迁数据 |
| 跨节点事务 | Percolator 2PC | 事务在存储层完成，应用只见单写节点 |
| 故障切换 | PD 调度 + Raft 选主 | 存储层切换 + 只读节点提升 |

一句话取舍：**PolarDB 的读扩展几乎免费、写仍受单写节点上限约束；TiDB 的读写都能水平扩，但每份数据要付三副本 + 迁移成本**。分析场景里 PolarDB 靠列存/内存列索引，TiDB 靠 TiFlash 的 MPP。

## Vs CockroachDB

CockroachDB（[CockroachDB](/docs/CS/Distributed/CockroachDB.md)）与 TiDB 是「同族异种」：都受 Spanner/Percolator 影响，都按 Range 分片 + Raft 复制，但取舍不同：

| 差异 | TiDB | CockroachDB |
| :--- | :--- | :--- |
| 时间戳 | 集中式 TSO（PD） | HLC（混合逻辑时钟，节点本地推进 + 最大时钟偏移容忍） |
| 单点依赖 | PD 是授时单点（3 副本容错） | 无集中授时，靠时钟偏移上界保证正确性 |
| 事务 | Percolator（锁 + Write 记录） | Intent 记录 + 2PC，读写都走 Range |
| 协议 | MySQL | PostgreSQL |
| 列存 | TiFlash | 无内置列存 |
| 写放大 | MVCC + Raft + LSM | MVCC + Raft + Pebble，写放大同样显著 |

**集中式 TSO vs HLC** 是最值得记的一处对照：TSO 让「提交顺序」完全由 PD 定义，简单、严格单调，代价是 PD 成为关键路径；HLC 不依赖中心，代价是必须假设节点时钟偏移不超过一个上界（超过就要重启节点重同步），并且读要处理「不确定区间」。两种设计都能给出外部一致性，只是把复杂度放在了不同位置。

## How to Choose

| 你的处境 | 更合适的路线 |
| :--- | :--- |
| 单机 MySQL 还没跑满，只是担心未来容量 | 先分库分表或读写分离，别急着上分布式 |
| 已有大量跨片 join/事务，应用改造痛苦 | 内核分片（TiDB 类） |
| 需要秒级新鲜度的分析，不想维护数仓 | 内置列存（TiFlash / 行列混存） |
| 读多写少、希望读扩展近乎免费 | 共享存储（PolarDB 类） |
| 强合规、要国产化与单机多租户 | OceanBase 类 |
| 团队熟 PostgreSQL、要无中心授时 | CockroachDB 类 |

最后一句判断标准：**分布式数据库不是性能工具，是运维与容量的工具**。单机能扛住的负载，任何分布式方案都会更慢；它买到的是「扩容不需要停机」「跨片事务不用应用兜底」「故障自愈不需要人值守」。

## Links

- [TiDB](/docs/CS/DB/TiDB/TiDB.md)
- [Transaction](/docs/CS/DB/TiDB/Transaction.md)
- [TiFlash](/docs/CS/DB/TiDB/TiFlash.md)
- [PD](/docs/CS/DB/TiDB/PD.md)
- [MySQL](/docs/CS/DB/MySQL/MySQL.md)
- [OceanBase](/docs/CS/DB/OceanBase/OceanBase.md)
- [PolarDB](/docs/CS/DB/PolarDB/PolarDB.md)
- [CockroachDB](/docs/CS/Distributed/CockroachDB.md)
- [ShardingSphere](/docs/CS/DB/Middleware/ShardingSphere.md)

## References

- [TiDB 整体架构](https://docs.pingcap.com/zh/tidb/v8.5/tidb-architecture/)
- [Percolator 论文（OSDI 2010）](https://www.usenix.org/legacy/event/osdi10/tech/full_papers/Peng.pdf)
- https://www.oceanbase.com/docs
- https://help.aliyun.com/product/172538.html
- https://www.cockroachlabs.com/docs/stable/architecture/overview
