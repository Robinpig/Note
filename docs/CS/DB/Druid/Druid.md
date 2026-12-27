> [!IMPORTANT]
> 基线：Apache Druid 39.0.0（2026-11-19；运行需 Java 25）。

## Introduction

Apache Druid 是面向**实时分析**的分布式数据存储：事件流到达即可查，在高基数、高维度的数据上做亚秒级切片（slice-and-dice）查询，并支撑每秒数百到十万次的并发。它和「先建数仓、再跑报表」的路线相反——不预定义查询，也不缓存查询本身。

理解 Druid 只需抓住三条底色，其余特性都是它们的推论：

- **不可变的分片（segment）是唯一的存储与分发单位**。数据按时间切成区间、区间内切成段；段内按列组织，字符串列做字典编码加位图倒排。段一旦写入就不再修改，"更新"等于生成新版本段替换旧段，于是天然得到一套基于段版本的 MVCC。
- **摄取与查询解耦，中间夹一层深存储**。段文件放对象存储/HDFS，目录（段记录、任务、规则）放 MySQL/PostgreSQL，计算节点无状态地从深存储拉段。存算分离换来弹性，也换来「段加载」这个 Druid 独有的运维面。
- **集群是六个松耦合角色，不是单体**。Coordinator 决定段放哪、Overlord 派任务、MiddleManager/Peon 干活、Historical 服务段、Broker 做 scatter/gather、Router 做统一入口。Druid 的多数困惑，本质是没分清哪个角色负责什么。

## Version Baseline

| 项 | 值 |
|----|-----|
| 当前版本 | **39.0.0**（2026-11-19）；前一版 38.0.0（2026-10-01），再前一版 37.0.0（2026-05-08） |
| 运行时 | **39.0.0 只支持 Java 25**；38.0.0 支持 Java 21 / 25（17 已移除），21 在 39 被移除 |
| 段格式 | 默认 **v9**；v10 自 36.0.0 起实验性（`druid.indexer.task.buildV10=true`），与 v9 互不兼容 |
| 查询引擎 | native（默认，GA）· MSQ task（35.0.0 起核心）· Dart（31.0.0 引入，**仍实验性**） |
| 协调层 | 38.0.0 起 ZooKeeper 只负责选主、服务发现、Overlord→MiddleManager 任务管理；可用 37.0.0 的 Consul 扩展替掉 |
| 元数据 / 深存储 | MySQL 或 PostgreSQL（Derby 仅开发）/ S3、HDFS、GCS、Azure、本地盘 |

版本节奏是每年三到四个大版本，**跨版本升级必须逐版读 upgrade notes**，因为不兼容变更集中在「配置项被删」而不是「行为变慢」——残留的旧属性会让进程直接启动失败。

## Mental Model

一句话：**段是硬通货，其余一切都在搬运、索引、调度这些段**。

| 层 | 职责 | 出问题时的表象 | 去哪一册 |
|----|------|----------------|----------|
| 查询面 | Broker 拆段、scatter/gather、结果缓存 | 查询变慢但各 Historical 都不忙 | [Query_Engine](/docs/CS/DB/Druid/Query_Engine.md) |
| 服务面 | Historical 加载段、mmap、按段执行 | 段加载排队、命中率低、磁盘打满 | [Data_Management](/docs/CS/DB/Druid/Data_Management.md) |
| 摄取面 | Overlord 派任务、Peon 生成段、发布 | 摄取 lag、任务反复失败、段过大过小 | [Ingestion](/docs/CS/DB/Druid/Ingestion.md) |
| 存储面 | 段文件格式与编码、深存储 | 段读不了、格式降级失败、压缩不生效 | [Storage_Format](/docs/CS/DB/Druid/Storage_Format.md) |
| 协调面 | 元数据库、选主、规则计算 | 集群只读、段分配不动、任务锁卡住 | 本节 + [Operations](/docs/CS/DB/Druid/Operations.md) |

记法：**查询慢看段完整性与缓存，摄取慢看任务数与段大小，数据查不到看发布与版本，集群不动看协调面**。

![图 1. 五层账本与段的单向流：读法——左边五层各自负责段的一面，右边是段从产生到被消费的四步，先定位层再谈调优](./img/druid-mental-model.svg)

## 集群形状：六类角色与三个外部依赖

六个角色都是同一个发行包里用不同 `role` 参数启动的 JVM 进程：

| 角色 | 职责 | 关键点 |
|------|------|--------|
| **Coordinator** | 决定段在 Historical 上的分布：负载规则、加载/卸载/淘汰 | 挂了不影响在途查询（Broker 有段缓存），但集群不再重新分配 |
| **Overlord** | 接收摄取任务并派给 worker，管理 supervisor 与任务锁 | 任务锁竞争、supervisor 常驻管理都在这 |
| **MiddleManager / Peon** | MiddleManager 管进程，Peon 是真正跑任务的 JVM（一任务一进程） | K8s 可用 overlord 扩展直接起 task pod，绕开 MiddleManager |
| **Historical** | 从深存储下载段到本地，回答涉及这些段的查询 | 按 tier 分组；本地盘缓存容量是硬约束 |
| **Broker** | 接收查询、按段 fan-out、合并结果、持结果缓存 | 自身不存段（Dart 模式下当控制器） |
| **Router**（可选） | 统一入口、按策略路由、托管 Web 控制台 | 控制台依赖 `druid.router.managementProxy.enabled` |

三处最容易混淆的边界：Coordinator 不服务查询、Broker 不服务段；实时任务在**发布前**也服务查询（这就是「实时段」）；一个 MiddleManager 挂掉只损失它手上的 Peon。

三个外部依赖划清了「目录」和「文件库」：

- **元数据库**：段记录、任务、规则、supervisor、压实状态（`druid_segments`、`druid_tasks`、`druid_rules`、`druid_indexingStates`）。它是集群的事实来源，挂了集群进入只读/不可分配。
- **深存储**：只放段文件本体。任务写、Historical 读，两者互不通信。
- **协调层**：ZooKeeper（或 Consul）负责选主与服务发现；38.0.0 起 ZK 上不再承载段与任务。

![图 2. 六类角色、三个外部依赖与三处边界：读法——读路径 Broker→Historical、写路径 Overlord→Peon，下面一行是外部依赖，右侧是三条最容易混的边界](./img/druid-cluster.svg)

## 三条链路

Druid 的运行可以拆成三条互不阻塞的链路，几乎所有「为什么慢/为什么看不到数据」都能落到其中一条：

- **摄取链路**：外部源 → Overlord → MiddleManager/Peon → 生成段 → 深存储 + 元数据库记录。任务不长期持有数据，所以任务失败可重跑、节点宕机不丢数据。
- **服务链路**：Coordinator 算规则 → HTTP 通知 Historical 加载/卸载 → Historical 从深存储拉段 → 上报已加载集合。自 25.0.0 起全走 HTTP，ZK 的段加载队列在 30.0.0 被移除。
- **查询链路**：Client → Broker → 按段时间线拆查询 → scatter 到持有相关段的 Historical 与实时任务 → gather 合并 → 返回。

三者只通过「段」耦合：摄取产出段，服务加载段，查询消费段。于是**段是唯一需要对齐的事实**——这也解释了为什么段大小、段完整性、段版本会同时影响三条链路。

![图 3. 一条查询的四段旅程：读法——入口路由、拆段、scatter、gather 合并，缓存命中就短路，段不完整就等](./img/druid-query-journey.svg)

### Dart：第二条查询拓扑

31.0.0 引入的实验性引擎 Dart 改的是查询拓扑，不是存储格式：**Broker 退化成控制器，Historical 直接当 worker**，多线程执行并用内存 shuffle。甜点是大 join（并行 sort-merge）与高基数精确 groupBy；代价是 Historical 的资源占用（`druid.msq.dart.worker.heapFraction` 默认 0.35）与「实验性」三个字。39.0.0 把 Dart worker 的公告/发现改由 Broker 侧的 `DartWorkerService` 承担，**升级时先重启 Historical 再重启 Broker，降级相反**。

## 七册导读

- **[Storage_Format](/docs/CS/DB/Druid/Storage_Format.md)**——「段里到底有什么」。段 ID 规则、字典/列表/位图三件套、null 与多值列、LZ4 与 Roaring、smoosh 与 2 GB mmap 上限、v9→v10 的单向门、rollup 与 projections 的边界。
- **[Query_Engine](/docs/CS/DB/Druid/Query_Engine.md)**——「查询怎么跑」。六种原生查询、Calcite SQL 层、三套引擎的分工、join 的 broadcast 与 sortMerge 两条路、三层缓存、近似聚合的语义代价。
- **[Ingestion](/docs/CS/DB/Druid/Ingestion.md)**——「数据怎么进来」。规格五段结构、批与流两条路径、输入源×格式矩阵、发布边界与 exactly-once、39.0.0 的 Kafka 头过滤与目录 DDL。
- **[Data_Management](/docs/CS/DB/Druid/Data_Management.md)**——「段之后怎么管」。负载/淘汰规则、tier 与 QoS、压实的换代、reindex 与原子性边界、均衡与加载加速。
- **[Extensions](/docs/CS/DB/Druid/Extensions.md)**——「能力从哪来」。core 与 contrib 两级、`loadList` 与 `pull-deps`、按角色最小化、lookup 机制、K8s 三条路、安全扩展。
- **[Ecosystem](/docs/CS/DB/Druid/Ecosystem.md)**——「数据从哪来、到哪去」。客户端与 API、BI 与可视化、Trino/Flink 反向集成、与邻居的定位差异。
- **[Operations](/docs/CS/DB/Druid/Operations.md)**——「怎么部署、怎么排障」。部署形态、内存两套账、监控指标、安全基线、升级顺序、排障六步。

## Comparison

| 维度 | Druid | ClickHouse | Pinot | Doris |
|------|-------|------------|-------|-------|
| 数据组织 | 时间分区 + 不可变段 | 表 → part → granule | 表 → 段 | 表 → tablet |
| 摄取实时性 | 原生流摄取（exactly-once） | Kafka 表引擎 | 原生流摄取 | Routine Load / Flink |
| 更新能力 | 换段（reindex/compaction） | 支持 UPDATE/DELETE（异步 mutation） | 换段 | 支持部分更新 |
| 并行模型 | 段级 scatter/gather | 向量化单机极快 | 段级 scatter/gather | MPP |
| 部署复杂度 | 高（六角色 + 三依赖） | 低（可单机） | 中高 | 中 |
| 甜点场景 | 高并发即席看板、事件流 | 大宽表极速扫描 | 实时 OLAP、与 Kafka 深耦合 | 兼容 MySQL 的 MPP 数仓 |

一句话：**Druid 卖的是「实时摄取 + 高并发查询」的形状，代价是段管理与角色运维**；要极简部署选 ClickHouse，要 MySQL 生态与 join 能力选 Doris。

## Facts Worth Pinning Down

1. **39.0.0 起只支持 Java 25**：38.0.0 移除 Java 17、39.0.0 移除 Java 21，升级前先换 JDK，否则直接起不来。
2. **ZooKeeper 的职责已被掏空三代**：25.0.0 段发现与任务管理默认改 HTTP，30.0.0 移除 ZK 段加载，38.0.0 连 ZK 段公告与 ZK RemoteTaskRunner 也删了（配置里残留旧属性直接启动失败）。38 起 ZK 只剩选主、服务发现、Overlord→MiddleManager 任务管理；要彻底去掉它，用 37.0.0 的 `druid-consul-extensions`。
3. **Hadoop 摄取已经不存在**：34.0.0 起需 opt-in，37.0.0 整体移除。老的 MapReduce 入湖任务必须改成 SQL 摄取或外部预写 Parquet。
4. **流摄取的 `parser` 在 37.0.0 被移除**：Kafka/Kinesis supervisor 必须改用 `ioConfig` 上的 `inputSource`/`inputFormat`。
5. **MSQ 自 35.0.0 起是核心能力**：`druid.extensions.loadList` 里还写着 `druid-multi-stage-query` 的集群必须删掉；Dart 至今仍是实验性。
6. **段大小的甜点区是 300–700 MB**：`targetRowsPerSegment` 从 500 万行起调。39.0.0 起超限不再静默——原生批摄取会记警告并上报 `ingest/segments/oversized` 指标，任务报告里给出 `oversizedSegments` 计数。
7. **39.0.0 新增官方 JDBC 驱动**，走 `/druid/v2/sql/`，官方建议替换 Avatica：驱动侧连接管理（不要求 sticky 负载均衡）、流式结果、支持 `SET`、支持非 native 引擎。
8. **39.0.0 把 HTTP 客户端从 Netty 3 换成 Netty 4.2**：多了一层直接内存与池化缓冲，跑在 `-XX:MaxDirectMemorySize` 边缘的集群要调大预算；新旋钮是 `druid.global.http.*` 与 `druid.broker.http.*` 的 `connectTimeout` / `allocator`。
9. **CVE-2026-111799（重要，CVSS 8.8）**：37.0.0–38.0.0 的 MSQ 把整份查询上下文复制进 worker 任务上下文，而任务运行器会认 `druid.indexer.runner.javaOpts*`、`druid.indexer.fork.property.*` 这类键，于是「只有读权限」的用户能借查询上下文在任务进程身份下执行代码。39.0.0 修复（worker 只传必要的上下文）。**升不上去时的缓解**：`druid.auth.authorizeQueryContextParams=true` + `druid.auth.unsecuredContextKeys` 白名单，绝不能把这几个 `druid.indexer.*` 键放进白名单。默认 `authorizeQueryContextParams=false`，也就是**默认受影响**。详见 [Operations](/docs/CS/DB/Druid/Operations.md)。
10. **catalog DDL 是 39.0.0 的实验特性**：可用 `CREATE`/`ALTER` 声明表的列、时间分区、聚簇、聚合 projections 与物理布局，替代在每个摄取规格里重复配置；默认关闭，开 `druid.sql.planner.enableCatalogDdl=true`。
11. **压实（compaction）在 37.0.0 换代**：compaction supervisor 成为 GA 与推荐默认，任务前缀从 `coordinator-issued` 改为 `auto`；元数据侧新增 `druid_indexingStates` 表，段只存 `indexing_state_fingerprint` 引用。
12. **39.0.0 有破坏性指标变更**：`tier/required/capacity`、`tier/total/capacity` 弃用，改用 `tier/storage/required`、`tier/storage/capacity`；`task/run/time` 增加 `taskStatus` 维度。看板与告警要先改，否则升级后指标断流（断的是「没有数据」，不是报警）。
13. **`druid-histogram` 扩展已废弃**，近似分位数用 `druid-datasketches` 的 quantiles；sketch 可在摄取时直接落库（`finalizeAggregations=false`），查询时再终结。
14. **Druid Operator 在 37.0.0 迁出主仓**，独立仓库 `apache/druid-operator`；K8s 上「只要弹性跑任务」则用 `druid-kubernetes-overlord-extensions`（不经 MiddleManager 直接起 task pod）。
15. **39.0.0 改了两处权限语义**：查询无 READ 权限的表从「forbidden」变成「not found」（`druid.sql.planner.authorizeTableVisibility=false` 可回退旧行为）；`INSERT` / `REPLACE` 需要目标表的 READ + WRITE 双权限，`INFORMATION_SCHEMA` 只列有 READ 权限的表。
16. **MariaDB 元数据库要改 URI**：Connector/J 升到 3.5.10 后，`org.mariadb.jdbc.Driver` 必须用 `jdbc:mariadb:`；老 `jdbc:mysql:` 只有带 `permitMysqlScheme` 才可用。另外 `SysMonitor` 在 39.0.0 被删除，换 `OshiSysMonitor`。

## Reading Path

- 想先搞清集群长什么样、谁负责什么 → 本节「集群形状」+ [Operations](/docs/CS/DB/Druid/Operations.md)
- 想知道段文件里到底是什么、为什么查询这么快 → [Storage_Format](/docs/CS/DB/Druid/Storage_Format.md)
- 想知道一条 SQL 会被哪套引擎执行 → [Query_Engine](/docs/CS/DB/Druid/Query_Engine.md)
- 数据进不来 / lag 不降 → [Ingestion](/docs/CS/DB/Druid/Ingestion.md)
- 段太多太碎 / 磁盘不释放 / 想改历史数据 → [Data_Management](/docs/CS/DB/Druid/Data_Management.md)
- 「Druid 支持 X 吗」→ [Extensions](/docs/CS/DB/Druid/Extensions.md)
- 要在组织里给它定位、或和 ClickHouse/Pinot 比 → [Ecosystem](/docs/CS/DB/Druid/Ecosystem.md)

## Links

- [DB](/docs/CS/DB/DB.md)
- [ClickHouse](/docs/CS/DB/ClickHouse/ClickHouse.md)
- [Doris](/docs/CS/DB/Doris/Doris.md)
- [Kafka](/docs/CS/MQ/Kafka/Kafka.md)
- [ZooKeeper](/docs/CS/Framework/ZooKeeper/ZooKeeper.md)
- [Table Format](/docs/CS/BigData/Table_Format.md)

## References

1. [Apache Druid Documentation](https://druid.apache.org/docs/)
2. [Apache Druid 39.0.0 Release Notes](https://druid.apache.org/docs/latest/release-info/release-notes/)
3. [Apache Druid Downloads（版本与发布日期）](https://druid.apache.org/downloads/)
4. [Apache Druid Upgrade Notes](https://druid.apache.org/docs/latest/release-info/upgrade-notes)
5. [CVE-2026-111799 官方公告（MSQ 查询上下文 RCE，修复于 39.0.0）](https://lists.apache.org/thread/dmhpq4bh2lkg5qv3hs5pzxtfnpvwg5k8)
6. [Druid Design: Processes and Servers](https://druid.apache.org/docs/latest/design/processes/)
7. [Druid: A Real-time Analytical Data Store (SIGMOD 2014)](https://dl.acm.org/doi/10.1145/2588555.2595631)
