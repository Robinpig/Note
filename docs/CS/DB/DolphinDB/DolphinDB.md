# DolphinDB

> [!IMPORTANT]
> 本文以 DolphinDB **3.00.6** 为基线，维护线对照 2.00.19。

## Version Baseline

| 版本 | 时间 | 与本文相关的关键变化 |
| :-- | :-- | :-- |
| 2.0 | — | TSDB 存储引擎引入，PAX 行列混存 + sortColumns 稀疏索引 |
| **3.00.0** | — | 3.00 主线上线；多模引擎扩充到七套；VECTORDB 向量检索进入主线 |
| 3.00.1 | — | TSDB 提供 `allowTSDBLevel3Compaction`，可开启 Level 3 层文件合并（仅 `keepDuplicates` 为 `FIRST`/`LAST` 时） |
| 3.00.6 | 2026-07 | 与 2.00.19 同发；流计算高可用（HA 流表、HaMvccTable）加强；JIT 支持类型标注直出机器码、覆盖 Class/CEP 场景；动态脚本优化开关改为 Session 级；`getDatabaseDDL`/`getDBTableDDL` 自动生成建库建表语句；AES-256-CBC 字符串加解密、加密狗校验 |
| 2.00.19 | 2026-07 | 2.00 维护线同步版本，能力集与 3.00.6 大体对齐（3.00 独占项见发布说明） |

两个容易沿用旧资料的地方：**引擎不止五套**——3.x 的 `multimodal_storage` 已列出 TSDB / OLAP / PKEY / IMOLTP / VECTORDB / TextDB / IOT 七套；**社区版不是"集群随便跑"**——许可以节点数与核数封顶，见下。

## Introduction

DolphinDB 是浙江智臾科技（2016 年成立于杭州）自研的 C++ 实时计算平台，定位是「以高性能时序数据库为核心，向上覆盖复杂分析、流计算与机器学习的一体化数据底座」。它在本库其它时序产品里的位置比较特殊：TDengine 是纯存储引擎，InfluxDB 3.x 是可观测三信号，而 DolphinDB 把**多模存储引擎 + 内置编程语言 + 流批一体的计算框架**打包进同一个集群——用户面对的不只是一个库，而是一个「库内编程」的分析平台。

这个定位决定了它最不像数据库的三处：

1. **表引擎是建库时决定的，不是建表时**。`database(..., engine="TSDB")` 一旦落定，整库所有表共用一种引擎，且**不可改**；要换引擎只能建新库迁数据。
2. **索引由排序列隐式产生**。TSDB/PKEY 没有 `CREATE INDEX` 那种入口，索引键来自 `sortColumns` 前 n-1 列的组合值，配错就是全表扫。
3. **计算能力是产品的一半**。脚本语言、流引擎、向量检索都在库内，SQL 只是其中一种入口。

## License Tiers

三档授权，差别不只是"能不能商用"，而是**节点数与资源上限**：

| 版本 | 节点 / 资源上限 | 部署形态 | 适用 |
| :-- | :-- | :-- | :-- |
| 社区版 | 2 节点，每节点 **2 核 / 8 GB**；许可永久有效 | 单机或多机 | 学习、小团队开发、教学 |
| 社区版 Pro | 2 节点，每节点 **2 核 / 16 GB**；按年订阅 | **仅单机** | 中等规模、专业开发者 |
| 企业版 | 按需配置 CPU 与内存，支持高可用集群 | 集群 | 生产关键业务，含 5×8 技术支持 |

两个实践含义：**社区版跑不出"多核压测"结论**（2 核封顶），性能评估必须用企业版环境；**集群能力不等于授权**，3 个 Controller + 多 DataNode 的拓扑在社区版里会被许可挡住。

另有集中授权形态：场地授权时部署专用 **license server** 节点（`isLicenseServer=true`，必须搭配 type 3 许可证或加密狗），按心跳动态给各节点分配核数与内存配额。

## Mental Model

按五层定位问题，每层的失败样貌不同：

| 层 | 承担什么 | 关键对象 | 出问题时的表象 |
| :-- | :-- | :-- | :-- |
| 语言层 | 脚本 / SQL / 向量化 / JIT | 解析器、`context by`、JIT 编译器 | 同一条 SQL 写法不同差 100 倍 |
| 计算层 | 批（Map-Reduce）、流、GPU | `mr`/`imr`、流引擎、Shark | CPU 打满但数据不动、流延迟堆积 |
| 引擎层 | 七套存储引擎的读写路径 | TSDB / OLAP / PKEY / IMOLTP / VECTORDB | 点查慢、更新贵、内存涨 |
| 分布式层 | 分区、副本、事务、DFS | Controller、2PC、MVCC、CHUNK | 写入报错回滚、副本 recovery、元数据不可用 |
| 运维层 | 内存配额、合并、备份、许可 | `maxMemSize`、compaction、`backup`/`restoreDB` | OOM、CPU 被合并吃掉、恢复很慢 |

![图 1. DolphinDB 的五层账本：读法——先判断问题落在语言、计算、引擎、分布式还是运维层，再翻对应分册](./img/dolphindb-mental-model.svg)

一句话记法：**算得慢看语言层，算不动看计算层，查不快看引擎层，写失败看分布式层，跑不稳看运维层**。

## Cluster Shape

集群模式由四类进程组成，单节点模式把 Controller 与 DataNode 合进一个进程（本地验证与小规模试用）：

| 组件 | 职责 |
| :-- | :-- |
| Controller | 元数据管家：分区与副本分布、分区版本号、事务日志。多个 Controller 组成 **Raft 组**，只有 Leader 与数据节点交互；日志同步到多数派后才告知提交，Leader 宕机立即重选 |
| Agent | 接收 Controller 指令，管理本机节点启停 |
| DataNode | 数据存储 + 主要查询与计算任务 |
| ComputeNode | 只算不存，用于存算分离 |

高可用分四层，覆盖的故障类型不同：

| 层 | 机制 | 一句话 |
| :-- | :-- | :-- |
| 数据 | 分区多副本 + **两阶段提交（2PC）** | 共识只用在元数据上，数据副本走 2PC；生产建议副本数 > 2 |
| 集群 | Controller 的 Raft 组 | 至少 3 个 Controller，容忍少于半数故障 |
| 流表 | **Raft Learner** 跨集群复制 | Learner 同步日志但不投票，只允许跨集群部署（Voter 必须同集群） |
| 客户端 | API 自动重连与切换 | 节点宕机后透明切到其它可用节点 |

注意"高可用**只对节点级故障**生效"：宕机、系统崩溃、硬盘损坏、节点不可达会触发切换；**CPU/内存打满或节点变慢但不死**不会触发——这类问题只能靠监控与限流，不能指望 HA。

分布式底座是 shared-nothing：自研分布式文件系统 + Controller 统一管元数据，支持在线/离线扩缩容与数据再平衡，另有备份恢复与跨集群异步复制。

![图 2. 四类进程与四层高可用：读法——先看谁管元数据、谁管数据，再看每层故障由哪个机制兜住](./img/dolphindb-cluster.svg)

## Storage Engines

七套引擎并存，按库选择，共享同一套 SQL 与分布式调度：

| 引擎 | 布局 | 解决的问题 |
| :-- | :-- | :-- |
| **TSDB** | PAX 行列混存，LSM 式分级 Level File | 大多数时序场景：分析 + 点查兼顾，支持去重 |
| **OLAP** | 列式，一个分区一列一个文件 | 长时间跨度、少数列的扫描聚合 |
| **PKEY** | 列式 + LSM，Merge-on-Write（delete bitmap） | 从 OLTP 主键表 CDC 进来做分析，要主键唯一 + 实时更新 |
| **IMOLTP** | 内存行存 + B+ 树索引 | 高并发低延迟事务，数据量必须装进内存 |
| **VECTORDB** | 向量索引（Flat/PQ/IVF/IVFPQ/HNSW） | 大规模向量检索，支撑库内 RAG |
| **TextDB** | 全文检索 | 市场情绪分析、海量日志的搜索与分析 |
| **IOT** | 面向海量点位 | 电网、车联网、工业制造的点位数据管理 |

选引擎只有一条主线：**先问"写入模式"再问"查询模式"**。追加写 + 范围扫 → TSDB/OLAP；频繁按主键改 → PKEY；纯内存高并发事务 → IMOLTP；找相似向量 → VECTORDB。细节见 [Storage_Engines](/docs/CS/DB/DolphinDB/Storage_Engines.md)。

## TSDB at a Glance

TSDB 的设计可以压成一句：**用 sortKey 换索引，用 block 换压缩**。

`sortColumns` 决定三件事——索引键值、数据排序、数据去重；最后一列必须是时间或整型，其余列组合成 sortKey，每个 sortKey 的数据按列连续存放。落盘后生成 Level File，尾部挂两类元数据：**zonemap**（每列每 sortKey 的 min/max/sum/notnullcount）与 **indexes**（sortKey 计数、每列 block 的文件偏移与 checksum）。查询因此是"indexes 定位 sortKey → zonemap 过滤 block → 读取并解压目标 block"三步。

细节见 [TSDB](/docs/CS/DB/DolphinDB/TSDB.md)。

## Partitioning and Transactions

分区类型六种（SEQ / RANGE / HASH / VALUE / LIST / COMPO），组合分区最多三级；**分区方案一经确定不可更改**，只有 VALUE 可追加分区、RANGE 可在尾部追加区间。官方给的分区大小口径是 **100MB–1GB**，太碎会放大元数据、太大会拖慢单分区扫描。

事务是 **2PC + MVCC**：一次写入涉及的所有分区、所有副本，要么全成功要么全回滚；隔离靠版本链，查询按 snapshot id 取"可见的最大 cid"。细节见 [Partitioning_and_Transactions](/docs/CS/DB/DolphinDB/Partitioning_and_Transactions.md)。

## Query Language

内置图灵完备脚本语言，命令式、函数式、向量化、SQL 四种范式混编，配套 2000+ 内置函数；SQL 兼容 SQL-92 并扩展 `context by`、透视表等，兼容 Oracle/MySQL 主流方言；另有 JIT 编译（3.00.6 起可按类型标注直出机器码）与 Map-Reduce / `imr` 分布式算子。

细节见 [Query_Language](/docs/CS/DB/DolphinDB/Query_Language.md)。

## Stream Processing

流表负责订阅发布，10+ 内置流引擎负责计算（时间序列聚合、横截面、响应式状态、异常检测、会话窗口、多表关联等），支持历史回放（1 对 1、N 对 N、N 对 1）、CEP 与流批一体；HA 流表基于 Raft 提供 **Exactly-Once** 语义。

细节见 [Stream_Processing](/docs/CS/DB/DolphinDB/Stream_Processing.md)。

## Vector and AI

VECTORDB 支持 Flat / PQ / IVF / IVFPQ / HNSW 五种索引，建库必须 `engine="TSDB"`、建表必须 `keepDuplicates=ALL`、只能为一列 `FLOAT[]` 建索引且维度一致；LibTorch 插件可在库内加载 PyTorch 模型，Shark 承接 GPU 计算，3.00 起原生支持 MCP 协议。

细节见 [Vector_and_AI](/docs/CS/DB/DolphinDB/Vector_and_AI.md)。

## Operations

内存有三级配额（`maxMemSize` / `reservedMemSize` / `emergencyMemSize`），各引擎另有自己的 cache（`TSDBCacheEngineSize`、`PKEYCacheEngineSize`、`TSDBLevelFileIndexCacheSize` 等），合并、备份、许可与排障都在这一层。

细节见 [Operations](/docs/CS/DB/DolphinDB/Operations.md)。

## Comparison

| 维度 | DolphinDB 3.00.6 | TDengine | InfluxDB 3.x | ClickHouse | TimescaleDB |
| :-- | :-- | :-- | :-- | :-- | :-- |
| 语言 | C++ | C | Rust | C++ | C（PG 扩展） |
| 定位 | 时序 + 分析 + 流计算平台 | 纯时序数据库 | 可观测三信号 | 列式 OLAP | 关系 + 时序混合 |
| 存储引擎 | 七引擎多模 | 列式 LSM | Arrow + Parquet + DataFusion | MergeTree | PG 行存 + 列式压缩 |
| 集群共识 | Controller Raft；数据副本 2PC | mnode Raft | 无共识（对象存储） | 复制表 / ZooKeeper | 靠 PG 复制 |
| 索引模型 | sortColumns 隐式 sortKey + zonemap | 一设备一表 | 时间分区 | 主键排序键 + 跳数索引 | B-tree + BRIN |
| 流计算 | 10+ 引擎 + CEP + 流批一体 | 连续查询 | ❌ | 物化视图 | 连续聚合 |
| 许可 | 社区版 2 节点 × 2 核 8GB | AGPL | MIT/Apache | Apache-2.0 | Apache-2.0 |
| 典型场景 | 金融量化、电力、工业高频数据 | 国内 IoT、电力 | 可观测一体化 | 通用 OLAP、日志 | 关系 + 时序混合 |

与 TDengine 对比最能看出路线差异：TDengine 用"一设备一表"把 schema 决策前移，DolphinDB 用 sortKey + 分区把索引决策交给库内脚本，换取分析表达能力的上限；与 ClickHouse 对比，DolphinDB 多了流批一体、多模引擎与库内语言，ClickHouse 的生态与纯 OLAP 性能仍是更稳的选择。

## Facts Worth Knowing

| 事实 | 影响 |
| :-- | :-- |
| 引擎在建库时确定且不可改 | 换引擎 = 建新库 + 迁数据，选型要在建库前定 |
| 分区方案不可改，只有 VALUE/RANGE 可追加 | 分区列选错只能重建库 |
| 建议每分区 100MB–1GB | 太碎放大元数据，太大拖慢扫描 |
| sortKey 组合数宜 < 1000，可用 `sortKeyMappingFunction` 降维 | 组合过多会让元数据膨胀，极端可到 50 倍 |
| TSDB 索引缓存默认 `5% × maxMemSize` | 配小了索引频繁置换，点查变慢 |
| `TSDBCacheEngineSize` 达一半即开始刷盘，达上限阻塞写 | 写抖动常是刷盘跟不上 |
| Level 0 文件 32MB、L1 256MB、L2 2GB、L3 16GB | 合并按层做，写入高峰合并会抢 CPU |
| 同一 volume 的合并是单线程 | 合并任务多时耗时会很久，宜定时手动触发 |
| 社区版 2 节点 × 2 核 8GB | 别用社区版做多核性能结论 |
| HA 不覆盖"慢节点" | CPU/内存打满不触发切换，只能靠监控 |

## Reading Path

| 你想搞清楚 | 翻这一册 |
| :-- | :-- |
| 七套引擎怎么选、同一个库能不能混用 | [Storage_Engines](/docs/CS/DB/DolphinDB/Storage_Engines.md) |
| sortColumns 怎么定、Level File 怎么合并 | [TSDB](/docs/CS/DB/DolphinDB/TSDB.md) |
| 分区怎么切、2PC 与 MVCC 怎么保证 ACID | [Partitioning_and_Transactions](/docs/CS/DB/DolphinDB/Partitioning_and_Transactions.md) |
| `context by` 与向量化、JIT 的边界 | [Query_Language](/docs/CS/DB/DolphinDB/Query_Language.md) |
| 流表、流引擎、回放与 Exactly-Once | [Stream_Processing](/docs/CS/DB/DolphinDB/Stream_Processing.md) |
| 向量索引怎么选、库内怎么跑模型 | [Vector_and_AI](/docs/CS/DB/DolphinDB/Vector_and_AI.md) |
| 内存怎么配、合并与备份怎么排 | [Operations](/docs/CS/DB/DolphinDB/Operations.md) |

## Links

- [DataBases](/docs/CS/DB/DB.md)
- [Timeseries](/docs/CS/DB/Concept/Timeseries.md)
- [LSM Tree](/docs/CS/Algorithms/tree/LSM.md)
- [WAL](/docs/CS/DB/Concept/WAL.md)
- [ClickHouse](/docs/CS/DB/ClickHouse/ClickHouse.md)
- [TDengine](/docs/CS/DB/TDengine/TDengine.md)
- [InfluxDB](/docs/CS/DB/InfluxDB/InfluxDB.md)
- [vector](/docs/CS/DB/Concept/vector.md)

## References

1. [DolphinDB 官方文档中心](https://docs.dolphindb.cn/)
2. [多模态存储](https://docs.dolphindb.cn/zh/db_distr_comp/db/multimodal_storage.html)
3. [TSDB 存储引擎](https://docs.dolphindb.cn/zh/db_distr_comp/db/tsdb.html)
4. [数据分区](https://docs.dolphindb.cn/zh/db_distr_comp/db/db_partitioning.html)
5. [分布式事务](https://docs.dolphindb.cn/zh/db_distr_comp/db/transaction.html)
6. [高可用](https://docs.dolphindb.cn/zh/db_distr_comp/db/ha.html)
7. [流数据](https://docs.dolphindb.cn/zh/stream/str_intro.html)
8. [向量存储引擎](https://docs.dolphindb.cn/zh/db_distr_comp/db/vectordb.html)
9. [功能配置](https://docs.dolphindb.cn/zh/db_distr_comp/cfg/function_configuration.html)
10. [DolphinDB V3.00.6 & V2.00.19 发布说明](https://www.dolphindb.com/news/detail/242)
