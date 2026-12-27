# Presto

> [!IMPORTANT]
> 本文以 Presto **0.300** 为基线。

## Version Baseline

| 版本 | 与本文相关的关键变化 |
| :-- | :-- |
| 0.296 / 0.297 / 0.298 | 2026 年的常规迭代版本，connector 与优化器规则持续增补 |
| 0.298.1 | 0.298 的补丁版，只修缺陷不改接口 |
| 0.299 | 0.300 之前的最后一个特性版本 |
| **0.300** | 2026-11-04 发布；**引擎核心从 `presto-main` 迁到 `presto-main-base`**，`presto-main` 退化为服务装配层 |

最后一条是读源码时最容易踩坑的地方：在 0.300 里 `presto-main/src/main/java/.../execution/` 只剩两个文件，`SqlQueryExecution`、`SqlStageExecution`、`SqlTask`、`TaskExecutor`、`Driver`、算子、内存管理、spiller、调度器全部搬到了 `presto-main-base`。按 0.29x 的目录结构去找类会找不到，这不是版本不对，是模块被拆了。

## Introduction

Presto 是 Facebook 在 2012 年开源的**分布式 SQL 查询引擎**，一句话定位：**自己不存数据，只把散落在别处的数据当成表来查**。

它有三个决定性选择，后面所有机制都是这三条的推论：

1. **存算彻底分离**。数据留在 Hive/HDFS/S3/MySQL/Kafka 里，Presto 只通过 connector 读取。于是扩容是加 worker，不是重分布数据；代价是每次查询都要跨网络把数据拉进内存。
2. **MPP + 流水线**。一条 SQL 被切成 stage，stage 内再切成可以并行的 split，split 编译成算子流水线，页面（page）在流水线上逐批流动，不等上游全量完成。
3. **一切状态都在内存里**。哈希表、join build 侧、排序缓冲全放内存，溢出才落盘（spill）。这决定了 Presto 的失败模式是"OOM / 查询被杀"，而不是"变慢"。

所以 Presto 的调优从来不是"调存储引擎参数"，而是**在内存预算、并行度、网络流量三者之间找平衡**。

## Mental Model

Presto 的问题几乎都能落到四层里的一层。先分层，再决定翻哪一册：

| 层 | 承担什么 | 关键对象 | 出问题时的表象 |
|---|---|---|---|
| SQL 与计划层 | 解析、语义分析、规则改写、代价优化、切 fragment | `SqlQueryExecution`、`PlanFragment`、优化器规则 | 计划离谱、join 顺序差、明明有过滤却扫了全表 |
| 调度层 | 把 stage 摊成 task，把 split 派给 driver，控制并发与优先级 | `SqlStageExecution`、`StageScheduler`、`TaskExecutor`、`MultilevelSplitQueue` | 查询排队、长尾 split、CPU 打不满或抖动 |
| 内存层 | 配额、预留、可回收内存、溢出、低内存杀查询 | `MemoryPool`、`QueryContext`、`Spiller`、`LowMemoryKiller` | `Exceeded memory limit`、spill 写爆磁盘、查询被 kill |
| 接入层 | connector 元数据、split 枚举、谓词下推、页面产出 | `ConnectorMetadata`、`ConnectorSplitManager`、`ConnectorPageSource` | 扫描量巨大、下推没生效、单 split 太大拖尾 |

![图 1. Presto 的四层账本：读法——先判断这次异常属于计划、调度、内存还是接入，再决定翻哪一册](./img/presto-mental-model.svg)

一句话记法：**计划差看优化器，慢且不均看调度，被杀看内存，扫太多看下推**。

## Architecture

进程只有两种角色，没有第三个：

- **Coordinator**：接收 SQL，做解析/优化/切分，维护查询与 stage 状态机，把 split 派给 worker，汇总结果。它同时是元数据缓存与调度中心，**是单点**。
- **Worker**：执行 task —— 拉数据、跑算子、通过 exchange 把页面推给下游 stage。worker 之间不共享内存，也不共享磁盘。

两者之间只有 HTTP：worker 定期向 coordinator 上报心跳（discovery），coordinator 通过 task 资源接口下发 task 与 split；stage 之间的 exchange 也是 worker 直连 worker 的 HTTP 拉取。没有 RPC 框架、没有共享存储、没有 ZooKeeper。

![图 2. 协调者与工作者的进程形状：读法——注意所有箭头都是 HTTP，且 catalog 元数据只在 coordinator 侧](./img/presto-architecture.svg)

细节见 [Architecture](/docs/CS/DB/Presto/Architecture.md)。

## Planner

一条 SQL 进入 coordinator 后走固定五步：**解析 → 语义分析 → 逻辑计划 → 规则优化 + 代价优化 → 切成 fragment**。

两个最影响体感的点：

- **join 分发方式**。小表走 broadcast（阈值 `join_max_broadcast_table_size`，默认 100MB；0.300 默认开启 `size_based_join_distribution_type_enabled`，按统计信息自动选），大表走 partitioned（两边按 join key 重分布）。选错就是网络风暴或单点 OOM。
- **动态过滤（dynamic filtering）**。build 侧算出的 min/max 或 distinct 值会反向推给 probe 侧的扫描，把"扫完再丢"变成"根本不读"。0.300 里这条链路有三档：进程内直接下发、跨 stage 走 `DynamicFilterService`（默认最多等 2 秒、单次上限 1MB）、以及给 connector 的 `TableScanDynamicFilter`。

细节见 [Planner](/docs/CS/DB/Presto/Planner.md)。

## Execution

执行模型的最小单元不是 task，而是 **driver**：一个 driver 就是一条算子链（table scan → filter → hash build → …）的实例。task 是 driver 的容器，stage 是 task 的集合，query 是 stage 的 DAG。

0.300 里最值得记住的两件事：

- **pipeline 与 driver 生命周期是两个正交维度**。同一 pipeline 里的 driver 形状完全相同（同一组 `OperatorFactory` 造出来），同一生命周期里的 driver 处理同一批数据（比如同一个 bucket）。
- **split 调度是五级优先队列**。按"累计已调度 CPU 时间"把 split 分到 5 档（阈值 0 秒 / 1 秒 / 10 秒 / 60 秒 / 300 秒），短任务优先跑，长任务逐级下移但不会被饿死——这是 Presto 抗长尾的核心手段。

细节见 [Execution](/docs/CS/DB/Presto/Execution.md)。

## Memory and Spill

内存被切成三层配额：**cluster 级（`query.max-memory`，默认 20GB）→ node 级（`query.max-memory-per-node`，默认可用堆的 10%）→ query 级（user memory / total memory，各带 soft 版本）**。除了 user memory，还有一类特殊配额 **revocable memory**：算子声明"这块内存可以被抢走"，内存紧张时系统先抢它，而不是直接杀查询。

真抢不动了才落盘：`Spiller` 把哈希表或聚合状态写成本地文件，读回时按分区流式合并。落盘不是免费午餐——它把内存压力换成了磁盘 IO 与延迟尖刺。

细节见 [Memory_and_Spill](/docs/CS/DB/Presto/Memory_and_Spill.md)。

## Connector

connector 是 Presto "不存数据"的物理实现。一次扫描要过四个 SPI：

1. `ConnectorMetadata`：这库有什么 schema/表/列、统计信息多少；
2. `ConnectorTableHandle` + `applyFilter`：把谓词尽量压给源端；
3. `ConnectorSplitManager`：把一次扫描切成若干个 split（一个文件、一个分区、一个 Kafka partition）；
4. `ConnectorPageSource`：每个 split 产出一页页列式 `Page`。

**并行度的上限由 split 数量决定**，不是由 worker 数量决定。一个 1GB 的不可切分文件，只能由一个 driver 读——这是数据湖上最常见的"加机器不提速"原因。

细节见 [Connector](/docs/CS/DB/Presto/Connector.md)。

## Resource Management

coordinator 上有三道闸门：**资源组队列**（按用户/团队分池，配额 + 并发上限 + 排队策略）、**并发与排队上限**（`query.max-concurrent-queries` 默认 1000、`query.max-queued-queries` 默认 5000）、**内存杀手**（低内存时按策略挑查询杀）。此外还有一层"重试"：通信失败导致的查询可以重跑（`per-query-retry-limit`，且只在 5 分钟内允许重试）。

细节见 [Resource_Management](/docs/CS/DB/Presto/Resource_Management.md)。

## Operations

运维 Presto 的三件事：**JVM 与堆**（内存配额全是堆内存的百分比函数，堆算错则所有配额一起错）、**spill 目录**（本地盘、容量、加密）、**排障定位**（先看 query 的 stage 时间线，再看 split 分布，最后看内存峰值）。

细节见 [Operations](/docs/CS/DB/Presto/Operations.md)。

## Comparison

| 维度 | Presto 0.300 | Trino | Spark SQL | Impala | Doris / StarRocks | ClickHouse | DuckDB |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- |
| 定位 | 联邦查询引擎 | 同源分支，迭代更快 | 批处理 + SQL | Hadoop 上的 MPP | 存算一体 MPP 数仓 | 单机/分布式列存 OLAP | 进程内分析引擎 |
| 存数据吗 | 否，全走 connector | 否 | 否（表格式 + 文件） | 否（HDFS/Parquet） | 是 | 是 | 是（文件即库） |
| 执行模型 | MPP + 流水线 + page | 同 | stage 落盘式 shuffle | MPP + 流水线 | MPP + 流水线 | 向量化 + 多线程 | 向量化 + 单进程 |
| 中间结果 | 内存为主，可 spill | 同 | 落盘 shuffle | 内存，可 spill | 内存，可 spill | 落盘 | 内存 + 临时文件 |
| 强项 | 跨源联邦、数据湖即席 | 同，且生态更活跃 | 大规模 ETL | Hive 上的低延迟查询 | 高并发点查 + 聚合 | 单表大聚合极强 | 单机/嵌入式分析 |
| 弱项 | 高并发点查、强事务 | 同 | 交互式延迟高 | 生态收缩 | 弹性与联邦能力弱 | 复杂 join 与并发一般 | 无集群、无并发写入 |

选型可以压缩成一句话：**要"一份 SQL 打通多个源"选 Presto/Trino；要"存算一体、高并发"选 Doris/StarRocks；要"单机把文件查明白"选 DuckDB；要"极致的单表扫描聚合"选 [ClickHouse](/docs/CS/DB/ClickHouse/ClickHouse.md)**。

## Facts Worth Knowing

| 事实 | 影响 |
| :-- | :-- |
| 0.300 把引擎核心搬到 `presto-main-base` | 按 0.29x 路径找类会找不到；`presto-main` 只剩装配 |
| `query.max-memory` 默认 20GB，是**整个集群**的 user memory 上限 | 小集群上这个默认值形同不限，必须先按堆总量收紧 |
| node 级配额默认 = 可用堆 × 10%，headroom 默认 = 30% | 堆改大不改配置，配额会跟着涨，反而更容易打满 |
| split 五级队列阈值 0/1/10/60/300 秒 | 长 split 会被降级但不能被饿死，长尾不会消失只会被压平 |
| `task_concurrency` 默认 16，`min_drivers_per_task` 默认 3 | 单 task 并发不够时 CPU 打不满，表现是"worker 很闲但查询很慢" |
| broadcast join 阈值默认 100MB | 统计信息缺失时估错大小，会退化成广播大表 → 网络风暴 |
| 动态过滤默认最多等 2 秒、单次上限 1MB | 跨 stage 动态过滤是"有预算的优化"，不是必然生效 |
| 并行度上限 = split 数，不是 worker 数 | 不可切分的大文件是数据湖查询的共同瓶颈 |
| `per-query-retry-max-execution-time` 默认 5 分钟 | 跑超过 5 分钟的查询失败后不会自动重试 |

## Reading Path

| 你想搞清楚 | 翻这一册 |
| :-- | :-- |
| coordinator 与 worker 怎么发现彼此、task 怎么下发 | [Architecture](/docs/CS/DB/Presto/Architecture.md) |
| SQL 怎么变成 fragment，join 顺序与分发方式谁决定 | [Planner](/docs/CS/DB/Presto/Planner.md) |
| driver / pipeline / split 三者关系，为什么会有长尾 | [Execution](/docs/CS/DB/Presto/Execution.md) |
| 为什么会 OOM、spill 什么时候触发、revocable memory 是什么 | [Memory_and_Spill](/docs/CS/DB/Presto/Memory_and_Spill.md) |
| 谓词下推怎么生效、split 怎么切、page 长什么样 | [Connector](/docs/CS/DB/Presto/Connector.md) |
| 怎么分队列限流、低内存时谁被杀 | [Resource_Management](/docs/CS/DB/Presto/Resource_Management.md) |
| 怎么部署、怎么调堆、怎么排障 | [Operations](/docs/CS/DB/Presto/Operations.md) |

## Links

- [DataBases](/docs/CS/DB/DB.md)
- [SQL Engine](/docs/CS/BigData/SQL_Engine.md)
- [ClickHouse](/docs/CS/DB/ClickHouse/ClickHouse.md)
- [Doris](/docs/CS/DB/Doris/Doris.md)
- [DuckDB](/docs/CS/DB/DuckDB/DuckDB.md)
- [Hive](/docs/CS/DB/Hive/Hive.md)
- [Storage Format](/docs/CS/BigData/Storage_Format.md)

## References

1. [Presto 源码仓库（0.300）](https://github.com/prestodb/presto/tree/0.300)
2. [Presto: SQL on Everything（论文）](https://research.facebook.com/publications/presto-sql-on-everything/)
3. [PrestoDB 官方文档](https://prestodb.io/docs/current/)
