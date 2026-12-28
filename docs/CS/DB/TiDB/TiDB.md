> [!IMPORTANT]
> 本篇及整棵 TiDB 子树的源码事实取 **TiDB v26.9.0 / PD v26.9.1 / TiKV v8.5.8 / TiFlash v26.9.0 / client-go v2.0.7**（均以官方仓库 tag 为准），行为对照官方文档 **v8.5 LTS** 稳定线。

## Introduction

TiDB 是一个**计算存储分离的分布式关系型数据库**：对外只说 MySQL 协议，对内把单机数据库拆成四个独立进程重新实现一遍——SQL 解析与优化在 TiDB Server，事务与一致性由 Percolator 模型跨 TiDB Server 与 TiKV 协作完成，元信息与调度在 PD，列存与 MPP 计算在 TiFlash。

它最容易讲错的地方是把它当成「MySQL 外面加一层分片代理」。真正的差别在于：分片代理（本库 [ShardingSphere](/docs/CS/DB/Middleware/ShardingSphere.md)、[TDDL](/docs/CS/DB/Middleware/TDDL.md)）在应用侧切库切表、跨片事务靠应用或中间件拼；TiDB 把分片、再均衡、跨片事务全部做进内核，应用只看到单一 endpoint 和标准 SQL。代价也写在同一条链上：**任何一次写都要过 Raft 共识，跨 Region 的写还要过两阶段提交**，单行点写的下限因此被这条链路钉住。

理解 TiDB 的正确顺序是三层往下：先看清「SQL 层无状态、存储层分片多副本、元数据层授时与调度」这三层各管什么，再进入 KV 映射这条地基（关系模型怎么变成有序 KV），最后才是各组件内部的机制。本页负责第一层与第二层，第三层分给十二个分册。

## Version Baseline

| 项 | 取值 | 说明 |
| :--- | :--- | :--- |
| TiDB 源码基线 | **v26.9.0** | 仓库已切日历版本号（CalVer），tag 对象 `85688714`；`/releases/tags/v26.9.0` 无 release 记录，只有 tag |
| 官方文档线 | **v8.5 LTS**（v8.5.8，2026-08-27） | LTS 只出补丁不出新功能；行为描述以 LTS 文档为对照 |
| PD | **v26.9.1** | 与 TiDB 同步 CalVer，比 TiDB 多一个补丁号 |
| TiKV | **v8.5.8** | TiKV **未**采用 CalVer，`v9.0.0-beta.2.pre` 是预发布 |
| TiFlash | **v26.9.0** | 列存与 MPP 计算节点 |
| client-go | **v2.0.7** | 2PC 与 KV 客户端语义的真实实现位置 |
| 取证陷阱 | GitHub `releases/latest` 返回 **v7.5.8** | 因为早期 LTS 被标成 latest，**不能**当作当前基线 |

**为什么基线与文档线要分开写**：TiDB Cloud 的 Starter/Essential/Premium 跑在新内核 TiDB X 上，版本号是 `TiDB-X-CLOUD.YYYYMM.x`，仓库 master 标签同步成 `v26.3` / `v26.9` 这种形态；而自建生产集群的主流仍是 v8.5 LTS。两者在本文涉及的机制（Percolator、Region、TSO、DeltaTree）上同源，差异集中在 DDL 调度重构、资源管控与新执行器上，遇到分叉本文会在对应分册点名。

## Mental Model

把整个集群想成**三层账本 + 一条时间轴**：

| 层 | 谁负责 | 状态在哪 | 可否水平扩 |
| :--- | :--- | :--- | :--- |
| SQL 层 | TiDB Server：协议、解析、优化、分布式执行 | 只在内存与会话里，落盘状态为零 | 是，节点完全对等 |
| 存储层 | TiKV 行存 / TiFlash 列存：Region + Raft + 本地引擎 | 每个 Region 三个副本，各自落本地 RocksDB / DeltaTree | 是，扩缩容触发 Region 迁移 |
| 元数据层 | PD：TSO 授时、路由表、调度决策、Placement Rules | PD 内嵌 etcd（Raft 复制） | 只能奇数台扩，3 或 5 |

那条**时间轴**是 TSO：所有读写版本、事务可见性、GC 水位都由它定义。`physical << 18 | logical` 这一个 64 位整数，同时是 MVCC 版本号、事务开始时间与提交时间、Region 快照时间。TiDB 的强一致不是「锁得多」，而是「所有事都排在同一条单调递增的时间线上」。

第二层心智模型是**关系模型压在 KV 之上**：表是 key 前缀，行是 key 区间里的一个 key，索引是另一段有序 key 区间。于是「SQL 优化」在这里退化成两种动作——按 key 前缀切区间、把计算尽量推到区间所在的存储节点。Coprocessor 与 MPP 都是后者的产物。

## Component Topology

一个集群由四类必选组件构成，外加两个可选组件（接入代理 TiProxy、变更捕获 TiCDC）：

![图 1. TiDB 集群拓扑与一条 SQL 的落点：读法——自上而下是客户端接入、SQL 层、存储层与元数据层；PD 的三条射线分别是授时、路由与调度，任何一条断掉都会立刻体现在事务成功率上](./img/tidb-topology.svg)

| 组件 | 角色 | 有状态 | 典型实例数 | 端口 |
| :--- | :--- | :--- | :--- | :--- |
| TiDB Server | SQL 层：协议接入、解析、优化、distsql 执行 | 无状态 | ≥2 | 4000（MySQL 协议）/ 10080（状态） |
| PD | 元信息、TSO、调度大脑 | 有状态（内嵌 etcd） | 3（奇数） | 2379 |
| TiKV | 行存：Region + multi-raft + RocksDB + MVCC | 有状态 | 3 | 20160 |
| TiFlash | 列存：Raft Learner + DeltaTree + MPP | 有状态 | ≥2（可选启用） | 9000 / 3930 |
| TiProxy | 官方代理：连接保持、服务发现、故障转移 | 无状态 | ≥2（可选） | 4000 |
| TiCDC | 增量变更捕获，输出到下游 | 有状态（owner） | ≥1（可选） | 8300 |

**计算存储分离的实际含义**：TiDB Server 不存任何用户数据，只把 SQL 翻译成对 TiKV/TiFlash 的 KV 调用并组装结果。所以它挂掉不丢数据、加机器立刻提升并发；但同时它也不能像 MySQL 那样把连接状态当资产——本地临时表、会话变量、`LAST_INSERT_ID` 这类状态绑在单条连接上，跨节点不迁移，这是负载均衡层必须做连接保持的原因。

## One SQL's Life

一条 `SELECT` 走完全程的固定顺序：

1. 客户端经负载均衡（TiProxy / LVS / HAProxy / F5）落到某个 TiDB Server，说的是 MySQL 协议；
2. TiDB Server 做语法解析 → 语义校验 → 逻辑优化（谓词下推、列裁剪、常量折叠）→ 代价优化，产出物理计划；
3. 计划按 task 分派：能下推的扫描与聚合变成 `cop task` 打给 TiKV/TiFlash，跨 Region 的 join/聚合留在 `root task`，TiFlash 侧还可以升级成 `mpp task` 做跨节点 shuffle；
4. 执行器向 PD 要 key→Region 的路由（本地有缓存，Region 变化时失效重取），然后直接与对应 TiKV/TiFlash 交互；
5. 若语句带写，`BEGIN` 时从 PD 取 `start_ts`，提交走 Percolator 两阶段提交（见 [Transaction](/docs/CS/DB/TiDB/Transaction.md)）。

PD 在这条链上出场三次：**授时**（TSO）、**路由**（Region 位置）、**后台调度**（副本均衡、热点打散）。表结构的全局版本号也在 PD（`/tidb/ddl/global_schema_version`），表数据本身体在 TiKV。

## Key-Value Mapping

SQL 表到 KV 的映射是整个系统的地基，四条规则概括完：

| 对象 | Key 形态 | Value |
| :--- | :--- | :--- |
| 行数据 | `t{TableID}_r{RowID}` | 按 schema 顺序编码的列值 |
| 整数主键 | 直接复用主键值当 `RowID` | 同上 |
| 唯一索引 | `t{TableID}_i{IndexID}_{索引列值}` | 索引列值（`_tidb_rowid` 场景下是 RowID） |
| 普通二级索引 | `t{TableID}_i{IndexID}_{索引列值}_{RowID}` | 空 |

前缀常量是 `tablePrefix='t'`、`recordPrefixSep='r'`、`indexPrefixSep='i'`；库表元信息（`DB`/`Table` 结构）用 `m_` 前缀同样存在 TiKV 里，所以「元信息全在 PD」是误解——PD 只存元信息的**协调状态**，DDL 的 schema 内容仍在 TiKV。

![图 2. 关系模型到有序 KV 的映射：读法——左侧一张表被拆成行区间与索引区间两段有序 key 空间，右侧展示同一行在 MVCC 下的三个版本如何按 commit_ts 降序排列，最左侧 `m_` 前缀是元信息](./img/tidb-kv-encode.svg)

两个由映射直接推出的结论：

- **所有索引查询最终都是 KV 范围扫描**，索引选择问题等价于「扫哪段 key 更短」，这就是优化器要统计信息的原因；
- **行内列的顺序即编码顺序**，加列只能追加、不能插队，所以 `ADD COLUMN` 在 TiDB 里是一个相对轻的操作——但 `ADD INDEX` 不是，它要真扫一遍全表（见 [DDL](/docs/CS/DB/TiDB/DDL.md)）。

## Deployment Shapes

| 形态 | 是什么 | 适用 |
| :--- | :--- | :--- |
| **TiUP cluster** | 命令行部署运维（v4.0 引入），覆盖部署/扩缩容/升级/参数管理，也能带起 TiFlash、TiCDC 与监控 | 自建物理机、虚拟机，事实标准 |
| **TiDB Operator** | Kubernetes Operator，以 CRD（`TidbCluster`）管全生命周期 | 云原生环境，TiDB Cloud 自身也构建其上 |
| **TiDB Cloud** | 全托管 DBaaS，Starter / Essential / Premium / Dedicated / BYOC / Lake 多条产品线 | 不想自运维 |

生产最小规模通常是 **2 TiDB + 3 PD + 3 TiKV**，TiFlash 与 TiProxy 按需加。v8.5 官方建议的硬件基线：

| 组件 | CPU | 内存 | 磁盘 | 实例数 |
| :--- | :--- | :--- | :--- | :--- |
| TiDB | 16 核+ | 48 GB+ | SSD | 2 |
| PD | 8 核+ | 16 GB+ | SSD | 3 |
| TiKV | 16 核+ | 64 GB+ | SSD（NVMe 更佳） | 3 |
| TiFlash | 48 核+ | 128 GB+ | 一块以上 SSD | 2 |
| TiProxy | 8 核+ | 16 GB+ | SAS | 2 |

网络要求万兆网卡；信创环境还要回到官方软硬件要求页逐版本核对操作系统（RHEL / Rocky / openEuler 之外，v8.5 明确支持银河麒麟 V10 SP1~SP3、统信 UOS V20）。

## Version Lineage

- TiDB 传统用 `X.Y.Z`：LTS 约半年一发、生命周期内只出补丁；DMR（开发里程碑，v6.0.0 起引入）约两月一发且**不提供补丁**，官方不建议上生产。
- LTS 序列：6.5 / 7.1 / 7.5 / 8.1 / 8.5；**8.4.0-DMR 是最后一个 DMR**，8.5 线没有 DMR 后缀版本，创新节奏实质收敛到 LTS。
- **v9.0 从未 GA**：只有 `v9.0.0-beta.1`（2025-03-24）。官方发布历史、仓库标签、文档版本路径三处互证，写「TiDB 9」的二手文章不可信。
- 新内核 **TiDB X** 走 CalVer：`TiDB-X-CLOUD.YYYYMM.x` 中 `202603` 表示基线分支创建于 2026 年 3 月，与发布日期无关；仓库侧对应 `v26.3` / `v26.9` 这类标签。

## Comparison at a Glance

| 维度 | TiDB | MySQL 分库分表（ShardingSphere 等） | OceanBase | PolarDB | CockroachDB |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 分片归属 | 内核自动切 Region | 应用/中间件切分片键 | 内核分区 + Paxos 副本 | 共享存储，一写多读 | 内核切 Range |
| 跨片事务 | Percolator 2PC | 中间件拼装，能力受限 | 分布式事务 | 单主多副本，事务在存储侧 | 2PC over Raft |
| 副本一致性 | Raft（multi-raft） | 依赖 MySQL 主从 | Paxos | 共享存储 + 物理复制 | Raft |
| 列存/HTAP | TiFlash（Learner 复制） | 需另建数仓 | 行列混存同一副本 | 有列存/内存列索引 | 无内置列存 |
| 协议兼容 | MySQL 协议 | 原生 MySQL | MySQL 协议 | MySQL 协议 | PostgreSQL 协议 |
| 主要代价 | 写路径长、Region 调度开销 | 扩容与跨片查询成本 | 部署与运维复杂度 | 存储层绑定厂商 | 写放大与延迟 |

选型结论落在一条线上：**要「应用不改、单库语义、水平扩」就选 TiDB 这类内核分片路线；要「极致单机性能 + 可控改造」就留在分库分表**。逐项机制对照放在 [Comparison](/docs/CS/DB/TiDB/Comparison.md)。

## Facts Worth Remembering

| 事实 | 取值 | 出处 |
| :--- | :--- | :--- |
| TSO 编码 | `physical_ms << 18 \| logical`，每毫秒 `2^18 = 262144` 个逻辑位 | PD `pkg/utils/tsoutil`、`pkg/tso` |
| 锁 TTL | 小事务 3 s；大事务 `6000 × sqrt(sizeMiB)`，夹在 [3 s, 20 s] | client-go `txnkv/transaction/2pc.go` |
| 事务最长 | 24 小时（`MaxTxnTimeUse`） | 同上 `transaction/txn.go` |
| 大事务预分裂 | 写集超 10 万 key 或 32 MiB 时先切 Region | 同上 `2pc.go` |
| Region 切分阈值 | 分裂 256 MiB / 最大 384 MiB；分裂 256 万 key / 最大 384 万 key | TiKV v8.5.8 `raftstore/coprocessor/config.rs` |
| GC 节奏 | 每分钟 tick、leader 租约 2 min、每轮默认 10 min、生命周期默认 10 min | TiDB `pkg/store/gcworker` |
| 自动统计触发 | `tidb_auto_analyze_ratio` 默认 0.5，统计版本默认 2 | `pkg/sessionctx/vardef` |
| 内存超限动作 | `tidb_mem_oom_action` 默认 `CANCEL`，告警水位 0.7 | 同上 |
| 默认事务模式 | 悲观（`PessimisticTxnMode`） | 同上 |
| DDL 任务表 | `mysql.tidb_ddl_job`，任务分 `general` / `reorg` | `pkg/ddl/job_scheduler.go` |

## Map of This Section

按「一条 SQL → 一次事务 → 一份数据 → 一次调度 → 一次变更」的顺序读：

1. [TiDB_Server](/docs/CS/DB/TiDB/TiDB_Server.md) —— SQL 层内部：协议、parser、计划缓存、executor 与 distsql，point get 与 cop 请求的分界。
2. [Transaction](/docs/CS/DB/TiDB/Transaction.md) —— Percolator 两阶段提交的每一步、乐观与悲观、锁 TTL 与 1PC/异步提交、24 小时事务上限。
3. [MVCC_And_GC](/docs/CS/DB/TiDB/MVCC_And_GC.md) —— 三个列族的版本写入规则、safepoint 怎么定、Resolve Locks / Delete Ranges / Do GC 三步与 compaction filter GC。
4. [TiKV](/docs/CS/DB/TiDB/TiKV.md) —— Region 与 multi-raft、raftstore 线程模型、双 RocksDB 与 Titan、resolved-ts 如何为 TiFlash 与读请求提供进度锚点。
5. [PD](/docs/CS/DB/TiDB/PD.md) —— TSO 的持久化窗口、checker → operator → step 的调度流水线、Placement Rules 与故障场景。
6. [TiFlash](/docs/CS/DB/TiDB/TiFlash.md) —— Learner 副本为什么既不拖慢写也不读脏数据、DeltaTree 的 Delta/Stable 两层、MPP 的 Exchange。
7. [Coprocessor_And_MPP](/docs/CS/DB/TiDB/Coprocessor_And_MPP.md) —— 下推的边界：DAG 请求的算子白名单、TiKV 与 TiFlash 两条 MPP 路径的差别。
8. [DDL](/docs/CS/DB/TiDB/DDL.md) —— `tidb_ddl_job` 任务表、owner 与 job scheduler/worker 的分工、schema version +1、MDL 与 backfill。
9. [Statistics_And_Optimizer](/docs/CS/DB/TiDB/Statistics_And_Optimizer.md) —— 直方图 / TopN / CMS 三类统计、auto analyze 触发条件、计划缓存与代价模型。
10. [Memory_And_Resource_Control](/docs/CS/DB/TiDB/Memory_And_Resource_Control.md) —— 内存 tracker 的层级、`ActionOnExceed` 的链式降级、RU 与资源组的真实语义。
11. [Tools](/docs/CS/DB/TiDB/Tools.md) —— TiUP / Operator / BR / Lightning / DM / TiCDC 的分工与替代关系。
12. [Comparison](/docs/CS/DB/TiDB/Comparison.md) —— 与 MySQL 分库分表、OceanBase、PolarDB、CockroachDB 的机制级对照。

读完这条链应能回答三个问题：一条 SQL 在哪一层被切断成 KV 调用；一次写在 Raft 与 RocksDB 上如何落盘、何时可见；PD 在哪些路径上不可缺席、缺席多久会出事。

## Links

- [DataBases](/docs/CS/DB/DB.md)
- [MySQL](/docs/CS/DB/MySQL/MySQL.md)
- [PostgreSQL](/docs/CS/DB/PostgreSQL/PostgreSQL.md)
- [RocksDB](/docs/CS/DB/RocksDB/RocksDB.md)
- [OceanBase](/docs/CS/DB/OceanBase/OceanBase.md)
- [PolarDB](/docs/CS/DB/PolarDB/PolarDB.md)
- [CockroachDB](/docs/CS/Distributed/CockroachDB.md)

## References

- [TiDB 整体架构（v8.5）](https://docs.pingcap.com/zh/tidb/v8.5/tidb-architecture/)
- [TiDB 数据库的计算](https://docs.pingcap.com/zh/tidb/v8.5/tidb-computing/)
- [TiDB 数据库的存储](https://docs.pingcap.com/zh/tidb/v8.5/tidb-storage/)
- [TiDB 版本规则](https://docs.pingcap.com/zh/tidb/v8.5/versioning/)
- [TiDB 版本发布历史](https://docs.pingcap.com/zh/tidb/v8.5/release-notes/)
- [软硬件环境要求](https://docs.pingcap.com/zh/tidb/v8.5/hardware-and-software-requirements/)
- https://github.com/pingcap/tidb
- https://github.com/tikv/pd
- https://github.com/tikv/tikv
