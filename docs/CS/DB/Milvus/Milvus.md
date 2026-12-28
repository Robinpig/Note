## Introduction

Milvus 是一个开源云原生向量数据库，专为在海量向量数据集上进行高性能相似性搜索而设计。它把 ANN 检索与数据库该有的东西——schema、事务边界、一致性级别、多租户、备份恢复、权限——装进同一套存算分离架构里，因此理解它的成本几乎全部落在「组件之间如何传递事实」这一件事上。

> 本目录锚定 **Milvus v3.0.8**（commit `5cb562ac`，2026-12-16 发布，`prerelease=false`），配套 **milvus-proto v3.0.8**、**Woodpecker v0.1.50**、**etcd v3.5.33**、Go 1.26.9。上一代 LTS 线的最新补丁是 v2.6.28（2026-12-09），本目录只把它当版本漂移的参照，不当作正文基线：3.0 相对 2.x 做了一次架构级迁移，凭 2.x 印象写出来的组件职责大多是错的。

向量数据库这个门类本身的原理与选型坐标不在这里重复，见 [vector](/docs/CS/DB/Concept/vector.md)；本页只回答「Milvus 为什么长成这样」。

## Mental Model

先认层，再认组件。Milvus 的所有讨论都可以落在四层上，每一层只回答一个问题：

| 层 | 回答的问题 | 主要对象 | 事实落在哪 |
| --- | --- | --- | --- |
| 逻辑层 | 你要的是什么 | Database、Collection、Partition、字段与 schema | etcd 元数据 |
| 通道层 | 谁先谁后 | Shard、VChannel、PChannel、TimeTick、Term | WAL（日志本体）+ etcd（归属） |
| 段与索引层 | 字节在哪、能不能查 | Growing / Sealed 段、L0 / L1 / L2、binlog、索引、manifest | 对象存储 |
| 协调与执行层 | 谁做决定、谁干活 | MixCoord、Proxy、StreamingNode、QueryNode、DataNode、CDC | 进程与 gRPC 端口 |

![图 1. Milvus 的四层心智模型：读法——自上而下是「语义 → 顺序 → 字节 → 决策」，跨层只传两类事实：时间戳（TSO / TimeTick）与通道归属（PChannel + Term）](./img/milvus-mental-model.svg)

这个分层不是装饰：它直接对应排障时的四个问题——**schema 对不对**（逻辑层）、**消息有没有丢序**（通道层）、**段有没有封口与建索引**（段与索引层）、**协调者有没有把目标视图推进**（协调与执行层）。看到「查不到数据」时，先定位它卡在哪一层，比翻日志有效得多。

## Two Architectural Ruptures

2.x 的资料里，写入是「Proxy 投 DML channel → DataNode 消费 → DataNode flush」，索引构建由独立的 IndexNode 承担。v3.0.8 两条都不成立：

| 主题 | 2.x 的讲法 | v3.0.8 的事实 |
| --- | --- | --- |
| 落盘 | DataNode 订阅 DML channel 消费 WAL 后 flush | **StreamingNode 的 flusher 是唯一落盘路径**；DataNode 的 `WatchDmChannels` 是 no-op |
| 日志角色 | 一条旁路消息总线（msgstream） | **WAL 是唯一事实来源**，读、恢复、复制都以它为准，msgstream 只剩一层壳 |
| 索引构建 | IndexNode 独立进程 | 由 **DataNode 本地执行**（`types.DataNode` 同时实现 `workerpb.IndexNodeServer`） |
| 协调者 | RootCoord / DataCoord / QueryCoord 三进程 | 合并成单进程 **MixCoord**（外加 StreamingCoord），只开一个 gRPC 端口 |
| 段分配 | Proxy 向 DataCoord 调 `AssignSegmentID` | 生产路径不再调用，segment 创建下沉到 WAL 的 shard interceptor 并广播 `CreateSegment` |

![图 2. 2.x 印象与 3.0 事实的六处分岔：读法——左边是「凭旧资料写会错」的说法，右边是 3.0 的补偿机制；六条里前五条解释了为什么网上 3.0 的资料彼此矛盾](./img/milvus-2x-to-3x.svg)

`MILVUS_STREAMING_SERVICE_ENABLED` 由 `cmd/main.go` 恒置为 1，它已不是可关的灰度开关，而是等清理完 2.x 分支后的过渡残留——这解释了为什么代码里仍能看到两套落盘模型。

## Component Model

组件按「协调者管元数据与调度，节点执行实际工作」划分，接口集中在 `internal/types/types.go`，全部实现统一的 `Component` 生命周期（`Init` / `Start` / `Stop` / `Register`）。v3.0.8 的 `cmd/roles/roles.go` 只认六个角色开关（`ENABLE_PROXY`、`ENABLE_ROOT_COORD`（即 MixCoord）、`ENABLE_QUERY_NODE`、`ENABLE_DATA_NODE`、`ENABLE_STREAMING_NODE`、`ENABLE_CDC`），再由 `Local` / `Embedded` 标志裁剪成四种形态。

| 角色 | 进程 | 职责 |
| --- | --- | --- |
| MixCoord | 协调者 | 单进程承载 RootCoord（DDL/DCL、TSO、RBAC）+ DataCoord（段生命周期、compaction、索引调度、GC）+ QueryCoord（目标视图、replica、balance）+ StreamingCoord（通道分配、原子广播） |
| Proxy | 接入层 | 校验、限流、任务调度、按 shard 扇出与结果汇聚；对外只开 19530 |
| StreamingNode | 执行者 | 持有 WAL 分区，提供 append / consume / broadcast，内含 flusher |
| QueryNode | 执行者 | 加载段与索引，经 segcore 执行 search / query |
| DataNode | 执行者 | 执行 compaction、索引构建、stats、import 等任务 |
| CDC | 执行者 | 跨集群 WAL 复制 |

同一个二进制按 `milvus run <serverType>` 装配不同角色组合，就变成 Lite / Embedded / Standalone / Cluster 四种形态，装配细节、端口与关停顺序见 [Deployment and Ops](/docs/CS/DB/Milvus/Deployment_and_Ops.md)。

端口只有三个是运维必须记住的：**19530**（Proxy 的 gRPC / REST 入口）、**9091**（指标、健康检查与 `/management/*` 管理端点，v3.0.8 新增 `common.security.adminAuthEnabled` 可给它加 Root 认证）、etcd 默认 **2379**。除 19530 之外，组件之间的通信全走内部 gRPC，不需要对外暴露。

## Data Model

逻辑对象与物理结构的对应关系是一张表就能讲清的，剩下的细节都在各机制册里：

| 层级 | 对象 | 语义 | 物理对应 |
| --- | --- | --- | --- |
| 逻辑 | Database | 顶层命名空间，承载库级配额与权限 | etcd 键前缀 |
| 逻辑 | Collection | 类似关系库的表，绑定 schema 与索引定义 | 一组 shard + 段 |
| 逻辑 | Partition / Partition Key | 物理隔离与查询裁剪；partition key 按键哈希落分区 | 段的标签，不改变通道 |
| 通道 | Shard → VChannel | 一个 collection 划成若干 shard，决定写入并行度 | 每 shard 一条逻辑通道 |
| 通道 | PChannel | 物理日志分区，可被多个 VChannel 复用 | WAL 的 topic / 分区 |
| 物理 | Segment | 存储、索引、加载、查询扇出的基本单位 | 对象存储上的一组文件 |
| 物理 | L0 / L1 / L2 | 只装删除的段 / 普通段 / 带 clustering 分布的段 | 同左，靠元数据区分 |

段的状态轨迹比想象中短：`Growing → Flushed（不可见）→ Flushed（可见、已排序或已建索引）→ Dropped`，中间那些 `Flushing`、`NotExist` 之类要么是兼容残留，要么是并行标记，展开见 [Compaction and Lifecycle](/docs/CS/DB/Milvus/Compaction_and_Lifecycle.md)。

字段类型上，v3.0.8 除 dense 向量外还支持 sparse 向量、binary / float16 / bfloat16 / int8 向量、JSON 与 array、动态字段（dynamic field）以及函数字段（function field，如 text 生成 embedding 或 BM25 稀疏向量）——它们各自能建什么索引、支持哪些检索算子，见 [Index and Vector Engine](/docs/CS/DB/Milvus/Index_and_Vector_Engine.md) 与 [Full Text Search](/docs/CS/DB/Milvus/Full_Text_Search.md)。

## Metadata and Schema

Schema 不是一次定终身：加字段、改字段、加别名、调 analyzer 都要经过 DDL，而每次 DDL 在分布式架构里都是「元数据变更 + 广播 + 缓存失效」的组合动作。[Schema and DDL](/docs/CS/DB/Milvus/Schema_and_DDL.md) 讲清演进的能力边界（哪些改动允许、哪些必须重建集合、dynamic field 与 nullable 的语义），以及 DDL callback 框架与 catalog 的顺序落地。v3.0.8 这一版还补了两处演进能力：外部集合的 Struct Array schema 演进，以及 element 级 nullability。

DDL 之后「为什么所有节点立刻看到新事实」是另一个问题：Proxy 不可能每次请求都回源 etcd，于是有了缓存；缓存的一致性靠**广播失效**来兜——一次 AlterCollection 的完整链路（元数据落地 → 广播 → 各 Proxy 失效 → 下一次请求重建）见 [Metadata Cache](/docs/CS/DB/Milvus/Metadata_Cache.md)。

## The WAL Convergence

要理解 3.0 的一切，先接受一个前提：**数据不再「写进存储」，而是「追加进日志」**。[WAL and StreamingNode](/docs/CS/DB/Milvus/WAL_and_StreamingNode.md) 从后端抽象讲起——`pkg/streaming/walimpls` 把 RocksMQ、Pulsar、Kafka、Woodpecker 注册成可替换实现，之上是 PChannel / VChannel / CChannel 三层通道模型，用一个结构同时满足「多 collection 共享一条物理日志」「单 collection 内严格保序」「集群级变更需要唯一排序点」。日志的持有者是 StreamingNode，它靠单调递增的 Term 隔离失效归属，靠 TimeTick 划出 MVCC 的可见性边界；这也是 WAL 敢当真相源的底气。

四种后端并非等价替换，`configs/milvus.yaml` 把默认选择规则写在注释里，且**首次启动就把结果钉进 etcd，之后不可热换**：

| 形态 | 默认优先级 | 说明 |
| --- | --- | --- |
| standalone / local | rocksmq > Pulsar > Kafka > Woodpecker | rocksmq 是嵌入的 RocksDB 实现，零外部依赖 |
| cluster | Pulsar > Kafka > Woodpecker | cluster 模式不支持 rocksmq |

官方注释同时给了一条建议：**新实例显式选 Woodpecker**，为的是运维简单与容量成本；存量实例保持原优先级以兼容。Woodpecker 是官方自研的云原生日志，用「quorum + 对象存储」同时买到低运维与无限容量，两种运行模式（embedded / service）与取舍单独成篇：[Woodpecker](/docs/CS/DB/Milvus/Woodpecker.md)。

有了这层地基，[Write Path](/docs/CS/DB/Milvus/Write_Path.md) 讲的端到端链路就变得顺理成章：Proxy 完成校验与取号后把 DML 打成 WAL 消息，TSO、RowID、TimeTick 三个号码都源自 MixCoord——正因取号频率如此之高，3.0 把四个协调者合进单进程才有意义。落盘只是 WAL 的第一路消费者，QueryNode 的实时可见是第二路，两条路互不等待，所以「写完立刻能读」不需要等 flush。更细的机制各自成篇：写事务不是锁加隔离级别的套餐，而是 WAL 上的消息分组——一组 append 由 `Begin` / `CommitTxn` 圈起、提交前对读者不可见，防并发竞争的锁则是 append 路径上的 key 级闸门，见 [Transactions and Locking](/docs/CS/DB/Milvus/Transactions_and_Locking.md)。

![图 3. 读写两路与组件全景：读法——横向是请求进来的方向（SDK → Proxy → 协调者取号），纵向是数据落下的方向（WAL → StreamingNode → 对象存储）；QueryNode 的实时可见来自 WAL 的第二路消费](./img/milvus-io-panorama.svg)

## Serving a Search

查询侧的难点不是算得快，而是**一次请求要横跨十几个 shard，还得让它们给出同一个时间点的答案**。[Query Path](/docs/CS/DB/Milvus/Query_Path.md) 沿这条线展开：一致性级别如何落成一个具体要等待的时间戳（`common.gracefulTime` 在 v3.0.8 是 60000 ms，不是老资料里的 5000）、QueryCoord 为什么用「目标视图」而不是直接分配段、shard leader 的 delegator 如何把内存里的 growing 段与对象存储上的 sealed 段合成一份答案、以及删除墓碑（L0 段）在读取时才被应用成位图。真正做向量检索的是 C++ 的 segcore，Go 与它之间只过 plan、placeholder 与 bitset——segcore 内部如何同时服务无锁追加的 growing 段与按 chunk 组织的 sealed 段、计划树与表达式在那里怎么执行、检索与归并的分界在哪，见 [Segcore](/docs/CS/DB/Milvus/Segcore.md)。

检索质量的天花板则由索引决定。[Index and Vector Engine](/docs/CS/DB/Milvus/Index_and_Vector_Engine.md) 给出 v3.0.8 的完整能力面：Knowhere 承担的算法层、稠密与稀疏索引的类型矩阵、每种索引支持哪些向量数据类型、mmap 与磁盘型索引如何换取内存、标量与 JSON 与全文倒排索引各自适合什么谓词。补丁层面有两处会改结论：v3.0.7 起 Linux x86-64 **默认启用 SVS**，并加了 FMINDEX 加速的正则过滤。

语义相似之外还有一类需求是**精确词项匹配**——订单号、错误码、专有名词；Milvus 用 analyzer 链加 tantivy 倒排补齐这块能力，并让文本字段经 function 直接产出 BM25 稀疏向量，与向量检索共存于同一次混合查询，见 [Full Text Search](/docs/CS/DB/Milvus/Full_Text_Search.md)。v3.0.8 又扩了一轮 tokenizer 与文本匹配能力，所以这一册必须按 3.0.8 读，不能沿用 2.x 的 analyzer 清单。

## Durability and Cost

数据封口之后才是账单的大头。[Storage Layer](/docs/CS/DB/Milvus/Storage_Layer.md) 讲清三层存储模型与段在对象存储上的产物，并处理一个容易踩的坑：binlog 的 storage v1 与基于 manifest 的新引擎并非「旧的已过时」，v3.0.8 里三个版本常量共存、按字段类型与开关决定走哪条路；v3.0.4 起 Storage V3 还加了列组懒加载，直接改变「一次查询要读多少列」。元数据则走 etcd 或 TiKV，这层容量与事务批大小直接决定协调者的调度节奏。

[Compaction and Lifecycle](/docs/CS/DB/Milvus/Compaction_and_Lifecycle.md) 处理封口之后的所有事：段状态机、各类 compaction 的触发阈值与优先级、L0 删除段的消化、GC 为什么让「删了数据对象存储却没变小」、以及 TTL 这类**配置项存在但没有守护任务**的伪功能。

![图 4. 段的生命周期一图流：读法——横向是状态迁移，虚线是 L0 的旁路，向下的蓝线是压实；「可见」由索引版本、墓碑与 GC 判定三件事共同决定，不由「写完」决定](./img/milvus-segment-lifecycle.svg)

这几节里对 LSM-tree 的对比，可以连着 [RocksDB](/docs/CS/DB/RocksDB/RocksDB.md) 与 [LevelDB](/docs/CS/DB/LevelDB/LevelDB.md) 一起看：Milvus 的段就是「按列存组织的 SST」，L0 段就是 tombstone 文件，压实语言几乎可以逐条翻译。

## Running It

形态与选型是部署的真正分水岭：同一套代码在 Lite / Standalone / Cluster 之间切换，查询与写入机制完全相同，生产可用性由三个外部依赖决定——WAL 后端、元数据 KV、对象存储。

| 形态 | 组件装配 | 外部依赖 | 适用 |
| --- | --- | --- | --- |
| Milvus Lite | Python 进程内嵌 | 仅本地文件 | 原型、Notebook、边缘设备 |
| Standalone | 全部角色一个进程 | etcd + 对象存储（WAL 可落 rocksmq） | 功能验证、小规模生产 |
| Cluster | 每角色独立进程或 Pod | etcd + 对象存储 + 稳定的 WAL 后端 | 生产，组件可独立扩缩容 |

[Deployment and Ops](/docs/CS/DB/Milvus/Deployment_and_Ops.md) 给出四后端对比与选择算法、配置三层叠加与「哪些改动必须重启」、可观测性入口、配额与限流为什么是写请求被拒的第一嫌疑、以及 Database / RBAC / Resource Group / Partition Key 四层多租户各自的事实落在哪个组件。瓶颈定位之后的调优取舍面——段大小、索引选型、一致性等待、内存水位、配额保护——收拢在 [Performance Tuning](/docs/CS/DB/Milvus/Performance_Tuning.md)：每个旋钮换来什么、牺牲什么，都链回它的机制篇。

两件横切的事也在这条线上：跨集群容灾不在同一套 WAL 之内——CDC 角色从源集群日志读消息、经目标集群 Proxy 落入目标 WAL，复制的是变更流而非存储快照，见 [CDC and Replication](/docs/CS/DB/Milvus/CDC_and_Replication.md)；而跨进程、跨语言（Go↔C++）、跨协议（gRPC/REST）的失败语义由统一错误契约 merr 承担，排障时看到的每一个错误码都出自那里，见 [Error Model](/docs/CS/DB/Milvus/Error_Model.md)。

动手环节全在 [Deploy](/docs/CS/DB/Milvus/Deploy.md)：官方 compose 逐段拆解、etcd 与对象存储的准备、四种 MQ 的选型与配置、集群部署与监控接入。

## Comparison

Milvus 不是一个孤立选项。把它放进同一张表里，选型的分界线就清楚了——**关键在于数据规模能否摊平这套分布式架构的运维成本**：

| 维度 | Milvus 3.0.8 | pgvector | Qdrant | Elasticsearch |
| --- | --- | --- | --- | --- |
| 形态 | 存算分离，独立系统 | PostgreSQL 扩展 | Rust 单体服务 | 搜索集群 |
| 写入模型 | WAL 为准，日志即事实 | 事务提交 | 段 + WAL | 段 + translog |
| 扩缩容 | 角色独立扩，Proxy 无状态 | 跟随 PG 主从 | 分片 + 副本 | 分片 + 副本 |
| 索引 | HNSW / IVF / DiskANN / SVS / 稀疏与倒排 | HNSW / IVFFlat | HNSW 为主 | HNSW / 倒排 |
| 混合检索 | 向量 + 标量 + 全文 + 稀疏，同一次查询 | SQL 表达 | 过滤条件 | 倒排 + 向量 |
| 最强项 | 规模、多租户、一致性可调 | 事务与运维复用 | 部署轻、延迟低 | 既有全文体系 |
| 代价 | 组件与外部依赖多 | 单机上限 | 规模上限 | 向量能力非原生 |
| 与本库的对照 | — | [PostgreSQL](/docs/CS/DB/PostgreSQL/PostgreSQL.md) | — | — |

一句话取法：**已经有 PG 且数据在千万级以内**，pgvector 的运维复用几乎无脑；**要的是毫秒级延迟与极简部署**，Qdrant 更省；**已经有 ES 且向量只是补充**，别引第二套系统；**要上亿向量、要按租户与一致性做取舍、要跨集群容灾**，才轮到 Milvus 这套架构回本。

## Patch Drift

v3.0.8 到 v3.0.8 之间，有四处补丁会改正文结论，读旧版资料时必须对齐：

| 补丁 | 变化 | 影响 |
| --- | --- | --- |
| v3.0.4 | Storage V3 列组懒加载；bulk import / compaction / 过滤与分组检索提速 | Storage Layer、Query Path |
| v3.0.5 | QueryCoord 引入 resource-group 维度的 load status | Query Path、Deployment and Ops |
| v3.0.7 | Linux x86-64 默认 SVS；FMINDEX 加速正则过滤；REST v2 float 向量可选 Base64 输出 | Index and Vector Engine、Error Model |
| v3.0.8 | tokenizer 与文本匹配扩展；外部集合 Struct Array schema 演进；重负载检索性能 | Full Text Search、Schema and DDL |

## Facts

| 事实 | v3.0.8 的值 | 归属 |
| --- | --- | --- |
| 初始 PChannel 数，同时封顶单集合 shard 数 | `rootCoord.dmlChannelNum` 16 | WAL and StreamingNode |
| 段封口：目标大小 / 最小比例 / 抖动 | `dataCoord.segment.maxSize` 1024 MB、`sealProportion` 0.12、`sealProportionJitter` 0.1 | Write Path |
| L0 删除段落盘阈值 | `streaming.flush.l0` 50 万行 / 32 MB / 10 分钟；背压阈值另有 `blockingL0EntryNum` 500 万、`blockingL0SizeInMB` 64 | Compaction and Lifecycle |
| 对象存储回收 | `dataCoord.gc.interval` 3600s、`dataCoord.gc.dropTolerance` 10800s；compaction 任务清理 `dropTolerance` 3600s | Compaction and Lifecycle |
| 新存储引擎开关 | `useLoonFFI` 默认 false，未全量切换；`common.storageType` 默认 `remote` | Storage Layer |
| WAL 后端 | `mq.type` 默认 `default`，按形态推断；**首次启动即钉进 etcd，不可热换** | Deployment and Ops |
| Bounded 一致性的回退量 | `common.gracefulTime` 60000 ms | Query Path |
| 元数据缓存 | 无 TTL、无容量上限，一致性全靠广播失效 | Metadata Cache |
| WAL 分段与恢复点 | Woodpecker 日志段滚动 `maxSize` 256 MB / `maxInterval` 10 min；`streaming.walRecovery.persistInterval` 10s | WAL and StreamingNode |
| 内存保护水位 | 0.85 开始线性降速、0.95 直接拒写 | Deployment and Ops |
| 授权与管理员端点 | `authorizationEnabled` 默认 false；`adminAuthEnabled` 默认 false（9091 的 `/management/*`） | Deployment and Ops |
| 官方 standalone compose | 钉 `milvusdb/milvus:v3.0.7`、`quay.io/coreos/etcd:v3.5.25`、`milvusdb/minio:RELEASE.2024-12-18T13-15-44Z`，含一次性 `milvus-volume-init` | Deploy |

## Reading Path

三条路径，按你想解决的问题挑一条：

1. **想搞懂一条数据从写入到可查**：Two Architectural Ruptures → [WAL and StreamingNode](/docs/CS/DB/Milvus/WAL_and_StreamingNode.md) → [Write Path](/docs/CS/DB/Milvus/Write_Path.md) → [Compaction and Lifecycle](/docs/CS/DB/Milvus/Compaction_and_Lifecycle.md) → [Query Path](/docs/CS/DB/Milvus/Query_Path.md)。
2. **想搞懂一次检索为什么慢或不准**：[Query Path](/docs/CS/DB/Milvus/Query_Path.md) → [Segcore](/docs/CS/DB/Milvus/Segcore.md) → [Index and Vector Engine](/docs/CS/DB/Milvus/Index_and_Vector_Engine.md) → [Performance Tuning](/docs/CS/DB/Milvus/Performance_Tuning.md)。
3. **想把它跑起来并守住**：[Deploy](/docs/CS/DB/Milvus/Deploy.md) → [Deployment and Ops](/docs/CS/DB/Milvus/Deployment_and_Ops.md) → [Security and Access](/docs/CS/DB/Milvus/Security_and_Access.md) → [Error Model](/docs/CS/DB/Milvus/Error_Model.md) → [Backup and Snapshot](/docs/CS/DB/Milvus/Backup_and_Snapshot.md) → [CDC and Replication](/docs/CS/DB/Milvus/CDC_and_Replication.md)。

子册导读（22 册 + 1 归档页，按主题分组）：

| 组 | 册 | 一句话 |
| --- | --- | --- |
| 写 | [WAL and StreamingNode](/docs/CS/DB/Milvus/WAL_and_StreamingNode.md) | 三层通道、Term 栅栏、TimeTick 可见性边界 |
| 写 | [Woodpecker](/docs/CS/DB/Milvus/Woodpecker.md) | 自研日志的 embedded / service 两种形态 |
| 写 | [Write Path](/docs/CS/DB/Milvus/Write_Path.md) | Proxy 取号到 flusher 落盘的完整链路 |
| 写 | [Transactions and Locking](/docs/CS/DB/Milvus/Transactions_and_Locking.md) | 消息分组的写事务与 key 级锁 |
| 读 | [Query Path](/docs/CS/DB/Milvus/Query_Path.md) | 一致性级别、目标视图、delegator 合并 |
| 读 | [Segcore](/docs/CS/DB/Milvus/Segcore.md) | C++ 执行核：双段实现、计划树、归并 |
| 读 | [Index and Vector Engine](/docs/CS/DB/Milvus/Index_and_Vector_Engine.md) | Knowhere、索引矩阵、能力边界 |
| 读 | [Full Text Search](/docs/CS/DB/Milvus/Full_Text_Search.md) | analyzer 链、tantivy 倒排、BM25 函数 |
| 存储 | [Storage Layer](/docs/CS/DB/Milvus/Storage_Layer.md) | 三层存储、V1/V2/V3 引擎、etcd 容量 |
| 存储 | [Compaction and Lifecycle](/docs/CS/DB/Milvus/Compaction_and_Lifecycle.md) | 段状态机、压实、GC、TTL 真相 |
| 存储 | [Schema and DDL](/docs/CS/DB/Milvus/Schema_and_DDL.md) | 演进边界、dynamic 与 nullable |
| 存储 | [Metadata Cache](/docs/CS/DB/Milvus/Metadata_Cache.md) | 广播失效与无版本号缓存 |
| 存储 | [External Tables](/docs/CS/DB/Milvus/External_Tables.md) | 只读外部集合：虚拟主键、refresh、take 取列 |
| 存储 | [Backup and Snapshot](/docs/CS/DB/Milvus/Backup_and_Snapshot.md) | 引用式快照、两套保护、按引用恢复与导出 |
| 运维 | [Deploy](/docs/CS/DB/Milvus/Deploy.md) | 官方 compose、四后端 MQ、集群与监控 |
| 运维 | [Deployment and Ops](/docs/CS/DB/Milvus/Deployment_and_Ops.md) | 形态装配、配置层级、多租户四层 |
| 运维 | [Performance Tuning](/docs/CS/DB/Milvus/Performance_Tuning.md) | 旋钮与症状的对应关系 |
| 运维 | [Error Model](/docs/CS/DB/Milvus/Error_Model.md) | merr 错误契约与协议映射 |
| 运维 | [CDC and Replication](/docs/CS/DB/Milvus/CDC_and_Replication.md) | 跨集群变更流复制与切换 |
| 运维 | [Coordinators](/docs/CS/DB/Milvus/Coordinators.md) | MixCoord 四合一、TSO 与 ID 同源、主备会话 |
| 运维 | [Security and Access](/docs/CS/DB/Milvus/Security_and_Access.md) | 认证、casbin RBAC、9091 运维面与凭据 |
| 枢纽 | [Milvus](/docs/CS/DB/Milvus/Milvus.md) | 本页 |

## Links

- [Deploy](/docs/CS/DB/Milvus/Deploy.md)
- [Deploy 2.x Archive](/docs/CS/DB/Milvus/Deploy_2x_Archive.md)
- [Write Path](/docs/CS/DB/Milvus/Write_Path.md)
- [Query Path](/docs/CS/DB/Milvus/Query_Path.md)
- [Coordinators](/docs/CS/DB/Milvus/Coordinators.md)
- [Security and Access](/docs/CS/DB/Milvus/Security_and_Access.md)
- [External Tables](/docs/CS/DB/Milvus/External_Tables.md)
- [Backup and Snapshot](/docs/CS/DB/Milvus/Backup_and_Snapshot.md)
- [vector](/docs/CS/DB/Concept/vector.md)
- [WAL](/docs/CS/DB/Concept/WAL.md)
- [RocksDB](/docs/CS/DB/RocksDB/RocksDB.md)
- [DataBases](/docs/CS/DB/DB.md)

## References

- [Milvus v3.0.8 Release](https://github.com/milvus-io/milvus/releases/tag/v3.0.8)
- [Milvus v3.0.8 go.mod](https://github.com/milvus-io/milvus/blob/v3.0.8/go.mod)
- [Milvus v3.0.8 configs/milvus.yaml](https://github.com/milvus-io/milvus/blob/v3.0.8/configs/milvus.yaml)
- [Milvus v3.0.8 cmd/roles/roles.go](https://github.com/milvus-io/milvus/blob/v3.0.8/cmd/roles/roles.go)
- [Milvus v3.0.8 standalone compose](https://github.com/milvus-io/milvus/blob/v3.0.8/deployments/docker/standalone/docker-compose.yml)
- [milvus-proto v3.0.8](https://github.com/milvus-io/milvus-proto/tree/v3.0.8)
- [Knowhere](https://github.com/zilliztech/knowhere)
- [Woodpecker Log Store](https://github.com/zilliztech/woodpecker)
- [Milvus Lite](https://github.com/milvus-io/milvus-lite)
