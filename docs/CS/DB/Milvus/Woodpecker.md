## Introduction

Kafka 与 Pulsar 提供的是「独立 MQ 集群」形态的 WAL：数据先写 broker，由 broker 负责副本复制与保留，Milvus 只是其上的一个消费者。这带来一套固定运维成本——集群要部署、扩容、调优、跨 AZ 保活，而这份数据只服务 Milvus 一家。Woodpecker 是 Zilliz 为 Milvus 自研的云原生日志存储（仓库 `github.com/zilliztech/woodpecker`，**Milvus v3.0.8 依赖 v0.1.50**，commit `e5746e10`）：把持久化交给对象存储或本地盘，把排队、复制与仲裁收进客户端与轻量 LogStore，设计上沿用 BookKeeper 式分段日志的模型。

> 本篇锚定 **woodpecker v0.1.50** 源码与 Milvus v3.0.8 的 `pkg/streaming/walimpls/impls/wp/` 适配层。凡标注「配置默认值」的数字，均取 `config/woodpecker.yaml`（服务端）或 `configs/milvus.yaml`（Milvus 侧），两者同名不同默认的地方会分别标出。

它在 Milvus 里是第四种 WAL 后端。三种落地形态的取舍是全篇主线：**embed + minio** 零额外常驻服务、直写对象存储；**embed + local** 只允许单机；**service** 引入独立 LogStore 副本组，以本地盘先落、rolling 后上传换来低延迟与拓扑感知。`configs/milvus.yaml` 的注释明确建议新实例显式选 Woodpecker。

边界：四后端横向对比与选择算法在 [Deployment and Ops](/docs/CS/DB/Milvus/Deployment_and_Ops.md)；WAL 抽象层与 PChannel/VChannel 归 [WAL and StreamingNode](/docs/CS/DB/Milvus/WAL_and_StreamingNode.md)；端到端写链路归 [Write Path](/docs/CS/DB/Milvus/Write_Path.md)；部署实操归 [Deploy](/docs/CS/DB/Milvus/Deploy.md)。本篇聚焦数据路径、仲裁、fence、读路径、维护任务与元数据模型。

## Position in Milvus

Milvus 的 WAL 后端按注册制装配：每个后端实现一个 builder 注册自己的 `message.WALName`。Woodpecker 的适配层位于 `pkg/streaming/walimpls/impls/wp/`（`builder.go` / `opener.go` / `scanner.go` / `wal.go` / `message_id.go`），注册名 "woodpecker"。选择由 `mq.type` 决定，可选值 `default / pulsar / kafka / rocksmq / woodpecker`；`default` 的解析优先级是 standalone 下 rocksmq > Pulsar > Kafka > Woodpecker，cluster 下 Pulsar > Kafka > Woodpecker。

`mq.type` 不可热切：启动时解析出具体名字并注册为进程默认，协调者再把它固化进 etcd，此后全集群角色读到同一个选择；解析结果故意不写回本进程配置 overlay，否则 overlay 会长期盖过 etcd 源。

选中后，opener 的 `Open` 对每个 PChannel 执行 `LogExists → CreateLog → OpenLog → OpenLogWriter`，即一个 PChannel 对应一个 log，log 名就是 channel 名。`Append` 返回 `{SegmentId, EntryId}` 二元组消息 ID（先比 Segment 再比 Entry）；`Read` 支持 All / Latest / StartFrom / StartAfter 四种 deliver policy。与 Kafka/Pulsar 的本质差异是谁负责持久化：broker 形态由 MQ 集群收下并复制；Woodpecker 的权威副本最终在对象存储或本地盘，副本组只承担低延迟与仲裁，**复制协调发生在客户端进程内**。写栅栏的可见信号是 `ErrLogWriterLockLost`，Milvus 把它标记成 `walimpls.ErrFenced` 传播；WAL 只在 read-write 模式下允许 `Append` / `Truncate`。

## Three Deployment Shapes

builder 按 `woodpecker.storage.type` 分流。注意合法值有三个而不是两个，`service` 之外的两个都算 embed：

| 维度 | embed + `minio`（默认） | embed + `local` | `service` |
| --- | --- | --- | --- |
| 客户端 | `NewEmbedClient`，LogStore 在 Milvus 进程内 | 同左 | `NewClient`，gRPC 连独立 LogStore |
| 额外常驻服务 | 无（etcd + 对象存储） | 无 | LogStore 副本组 3 或 5 节点 |
| 数据路径 | 内存攒批 → 对象存储 | 内存攒批 → 本地盘 | 先写 LogStore 本地盘，rolling/compaction 后上传对象存储 |
| 约束 | 需要可条件写的对象存储 | 仅单机，cluster 下启动即 panic | 需要可达的 LogStore 集群与 gossip 种子 |
| 适用 | 云上标准形态 | 单机、边缘、无对象存储 | 低延迟生产集群、跨 AZ 放置 |

![图 1. Woodpecker 的三种落地形态：读法——三列只差「谁最终持有字节」，客户端与 append 语义完全相同；embed 两列的区别只是持久化介质，service 列多了一层可独立扩缩容的 LogStore](./img/milvus-wp-shapes.svg)

embed 的关键词是零额外基础设施：LogStore 作为库嵌进 Milvus 进程，代价是所有写入按 sync 策略攒批，单条消息的确认延迟上界约等于一个 sync 间隔。service 把 LogStore 拆成独立进程，节点间用 memberlist gossip 互相发现，写入先落节点本地盘、段 rolling 后整段上传对象存储，本地只留最近少量未 rolling 的段，以压缩恢复面与本地存储成本。

## Write Path: Admission, Batching, Quorum

把一次 `Append` 拆开看，客户端里有四道关卡，每一道都对应一个可配置的边界。

**第一道：准入（admission）。** 每个 segment 一个 `segmentAppender`，它维护两个额度：条数 `queueSize`（默认 10000）与字节 `maxPendingBytes`（默认 64MB）。额度不是「发出即还」，而是**等三个条件都满足才归还**——回调已交付、每个副本都有最终结果、记录从待完成表里摘除。源码里这条链叫 `reclaimUnsafe`：先看 `callbackDone`，再遍历 `replicasDone`，全绿才 `release`。这个设计解释了一个常见疑问：为什么「写进去很快、内存却不释放」——慢副本的最终结果没回来之前，条目一直占着额度。

**第二道：合批。** 合批由 `BatchingSequentialExecutor` 完成：`maxBatchEntries` 默认 1000、`maxBatchBytes` 默认 2MB，两者任一满足即封批。合批是**机会主义**的，只合并已在队列里的 append，低负载不额外等待；把 `maxBatchEntries` 设为 1 即关闭。批内条目按提交顺序编号，`lastPushed` 记录「已发到哪」，`lastAddConfirmed`（LAC）记录「已确认到哪」，两者之差就是流水线上的条目。

**第三道：每副本独立发送。** 每个 quorum 节点一个 `replicaAppender`，自带重试（`maxRetries` 默认 3，含首次发送）与独立的待完成队列；只有 service 模式才给每个副本单独的缓冲区，embed 的单副本直接调用。每个副本的结果是「每条目每副本」的一条 `replicaResult`，由 appender 汇总；某个副本长期失败会触发 `onReplicaFailure`，由上层决定剔除或重建副本。

**第四道：仲裁。** 写仲裁 WQ = E（数据发往全部副本），确认仲裁 AQ = E/2 + 1——E=3 时 2 个副本落到持久介质即对调用方成功，因此 3 副本可容忍 1 个节点不可用。回调**按条目顺序**触发，不会出现「后一条先返回」；这也是 Milvus 侧能把 append 结果当单调事实使用的前提。

![图 2. 一次 append 的准入、合批与仲裁：读法——上面一行是稳态写入的四道关卡（1 万条准入、1000 条合批、3 副本扇出、多数确认），下面一条是把「段结束在哪」写进元数据的两阶段流程](./img/milvus-wp-write-quorum.svg)

## Completion and Fence

段写满或被关闭时，客户端不是「发一个 complete 就完事」，而是三段式，顺序不能换：

1. **Fence 定基准。** `prepareComplete` 向副本组询问「你最后确认到哪」，重试 3 次（500ms 起步、指数退避到 5s 封顶），成功后得到的 `targetLAC` **被冻结**——后续所有 Complete 重试都打这个目标，不会因为重试期间又有新数据而漂移。
2. **Complete 扇出。** 只重试扇出这一步，目标固定，因此重试是幂等的。
3. **落地元数据。** 只有当 Aq 个副本在 `targetLAC` 上完成 finalize，才关闭写入并写 `Completed` 元数据。任何一步重试用尽都会走 `failAndCloseWithoutMeta`：**停掉本地 writer、但不发布 Completed**——因为「段结束在哪」没有事实依据，宁可让上层重建 writer，也不能写一个假终点。

段滚动（rolling）也走同一套闸门：滚动时先 `stopAdmission`（错误码 `ErrSegmentHandleSegmentRolling`），新 append 被拒，已入队的条目继续按序完成，然后在宽限期收尾。

两个模式的栅栏手段不同：

| 模式 | 防脑裂手段 | 关键配置 |
| --- | --- | --- |
| embed（对象存储） | 写锁对象 `write.lock` 用条件创建（`If-None-Match: *`），陈旧 writer 的写被对象存储以 precondition 拒绝 | `logstore.fencePolicy.conditionWrite` = `auto` / `enable` / `disable` |
| service（LogStore） | 服务端 `FenceSegment` 在同一段上收敛出唯一 writer，返回可用的 `lastEntryId` 作为 LAC | 由 quorum 副本组仲裁 |

`conditionWrite` 的 `auto` 判定发生在 embed client 构造期：先查 etcd 是否已有历史判定，有则沿用；没有则实际探测对象存储能力——探测成功把 true 持久化，失败直接报错，且**从不持久化 false**（避免一次误判永久降级）。

## Read Path

读侧是「段扫描 + 尾部追读」的组合：`logBatchReaderImpl` 按 segment 顺序批量取条目，**只有读到该段 EOF 才推进到下一段**；读的是活跃段时走 tail read，从最新段的最新位置开始追。任何「条目暂时取不到」都归一为 `ErrEntryNotFound`，读者原地等待重试——这条语义让「还没写」与「写失败」在读者眼里长一个样，由上层用截断点与 skip range 区分。

三种「找不到」必须分清楚，否则会把「还没写」误判成「丢了」：

- **段缺失且 id ≤ 截断点**：已被物理 GC。回收只删到截断点为止，所以向旧方向找不到的段一定是回收掉的，读者直接向前跳到仍存在的最旧段。
- **段缺失且 id > 截断点**：尚未写出，原地等，不跳。
- **log 从未截断（截断点 < 0）**：任何缺失都当「还没写」。

截断点读不到时会退化成「在 [pending, latest] 内跳过缺失段」的保守扫描，而不是阻塞——宁可少读一段，也不让读者挂死。

另有两条与「跳过」有关的机制：**skip range** 是运维声明的废弃区间（`wp log skip-range`），客户端缓存这份记录（`skipRangeRefreshInterval` 默认 10s），只在读者「位置没动」的报告点上去查，避免空闲读者反复打 etcd；**read frontier** 只是观测指标，读路径不回头消费它，所以它滞后不代表读滞后。

![图 3. 读路径与三种「找不到」：读法——横向是「读哪一段」，纵向是「读不到时怎么解释」；截断点是回收语义，skip range 是运维裁决，二者都不能混作「数据丢失」](./img/milvus-wp-read-path.svg)

## Compaction, Retention and Maintenance

每个 log writer 自带一个 auditor，周期 `client.auditor.maxInterval` 默认 10s，启动相位按 writer 创建时间抖动，避免所有 writer 同时扫。它每轮做几件互不相同的事，且各有预算：

| 任务 | 触发/预算 | 说明 |
| --- | --- | --- |
| 段压缩 | 每轮 `compactionPassBudget` 默认 60s；单次请求 `compactionAttemptTimeout` 默认 330s | 达到预算后不再启动新压缩，已启动的允许跑完，一轮最多超出一个段的时间 |
| 压缩标记分发 | 仅 service 模式 | 把「该段已压缩」的标记推给持有本地 staged 数据的节点，触发其清理 |
| 截断段收集 | 每轮 | 收集已截断段，交给回收流程在 `retentionPolicy.ttl`（默认 72h）之后物理删除 |
| 孤儿清理 | 每轮 | 清理既不在元数据、也不在回收记录里的残留对象 |

压缩本身在 LogStore 侧执行，参数在 `logstore.segmentCompactionPolicy`：合并后块上限 `maxBytes` 2MB，并行上传 4、并行读 8，单次超时 300s；**并发压缩的内存预算是绝对值** `maxInflightMemory` 1GB，超预算的压缩会被**拒绝而不是排队**（客户端换下一个副本、auditor 下一轮再试），再叠一道 `memoryHighWatermark` 0.7，节点内存吃紧时停止接新压缩。

本地盘还有一道水位保护（`logstore.diskWatermarkPolicy`，service/local 生效）：使用率过 `softThresholdRatio` 0.80 打 WARN 并开始按概率拒绝 append，过 `hardThresholdRatio` 0.90 直接以可重试错误拒绝，`minFreeBytes` 1GB 是绝对下限。注意 local 模式下「每段就是一个文件」，压缩被显式跳过——这也是 local 只适合单机小规模的原因之一。

删除与保留是两套语义，不要混：`retentionPolicy.ttl` 约束的是**已截断段**多久后可被回收；显式删除（delete log）走 `maintenanceStrategy.deleteGracePeriod` 5s + `deleteReclaimInterval` 2s，分钟级内消失。

## Quorum Placement and Load Awareness

service 模式的副本组由 `client.quorum` 决定，选点流程在 `woodpecker/quorum/discovery.go`：

- `quorumBufferPools` 给「区域池 → 种子节点」，`selectNodesTimeout` 默认 2s；某个种子不应答就换下一个，避免单点拖死 append（新段是在 append 路径上创建的）。
- `quorumSelectStrategy.replicas` 只接受 **3 或 5**；`strategy` 合法值是 `random`、`single-az-single-rg`、`single-az-multi-rg`、`multi-az-single-rg`、`multi-az-multi-rg`、`cross-region`、`custom`，`custom` 需用 `customPlacement` 逐副本指定 region / az / resourceGroup。
- `affinityMode` 为 `soft` 时规则优先但不强制、凑不齐可降级；`hard` 时凑不齐即失败。
- 选点允许**部分成功**：单个 region 返回的候选可以不全，但拼装后的结果必须凑够 E 个；失败节点会进排除列表，下一轮换人补齐。
- 这三个键可被嵌入方按运行时覆盖（Milvus 把它们绑成动态源），因此**改配在下一个新段生效、无需重启**。

节点选择还带负载感知（`logstore.nodeSelectionPolicy`，默认开启）：节点每 10s 上报一次自身负载，`loadTTL` 30s 过期即视为未知，内存占比过 `memSoftThreshold` 0.85 时抬高负载因子，`ewmaAlpha` 0.5 做平滑——目的是让新段别落在已经吃紧的节点上。

## Metadata Model

Woodpecker 的元数据只支持 etcd（`woodpecker.meta.type` 仅 `etcd`），但它的并发模型很值得单独说：**per-log 的元数据写不加任何进程锁**，每条写都是一个自带 compare 的 etcd 事务——建段比「父 log 存在 + 段不存在」，改段比 `ModRevision`，删段比 `CreateRevision`，删 log 比 log 键的 `ModRevision`。源码注释给的理由很直白：另一个客户端进程不受本进程任何互斥量约束，真正让并发写正确的是 etcd 的 CAS，而不是本地 mutex。

保留下来的锁只有两个，各有明确理由：`skipRangeCache` 的刷新闸（同一时刻只允许一次刷新，读路径完全不碰 etcd）与 `instanceMu`（串行化 `CreateLog` 的 log id 分配与 `ClearMeta` 的清库重建，二者都极低频）。此外每个 log 有一个 `SessionLock`（`AcquireLogWriterLock`），用于表达「这个 log 的写者是谁」，租约失效即写者失效。

## Configuration Surface

Milvus 侧（`configs/milvus.yaml`）与 Woodpecker 服务端（`config/woodpecker.yaml`）同名不同默认的键最容易踩：

| 键 | Milvus 默认 | 服务端默认 | 语义 |
| --- | --- | --- | --- |
| `client.segmentAppend.queueSize` | 10000 | 10000 | 单段准入条数 |
| `client.segmentAppend.maxBatchEntries` / `maxBatchBytes` | 1000 / 2MB | 1000 / 2MB | 合批阈值 |
| `client.segmentAppend.maxPendingBytes` | 64MB | 64MB | 单段在途字节预算 |
| `client.segmentRollingPolicy.maxSize` / `maxInterval` | 256MB / 10m | 256MB / 600s | 段滚动触发 |
| `logstore.segmentSyncPolicy.maxInterval` | 200ms | 200ms | 对象/本地通用 sync 间隔 |
| `logstore.segmentSyncPolicy.maxIntervalForService` | 10ms | **1ms** | 只被 service 模式的 staged writer 消费 |
| `logstore.segmentSyncPolicy.maxEntries` / `maxBytes` | 10000 / 256MB | 10000 / 256MB | 缓冲刷盘阈值 |
| `logstore.retentionPolicy.ttl` | — | 259200s（72h） | 已截断段的保留期 |
| `client.directRead.enabled` | true | true | service 模式 sealed 段直读对象存储 |

Milvus 侧该键的回退键是 `streaming.walTruncate.retentionInterval`；`maxIntervalForService` 在 embed 模式下不会被消费，它是给独立部署的 LogStore 服务端用的。

## Operational Boundaries

| 边界 | 事实 | 处置 |
| --- | --- | --- |
| 健康检查是假的 | v3.0.8 的 MQ 健康检查对 Woodpecker 未实现，`factory.go` 直接返回 `Health = true`（源码标注 TODO） | 靠 LogStore 指标与 gossip 状态判断，别信该健康位 |
| local 不能进集群 | `validateWALName` 在 cluster 下拒绝 `local` 并 panic，唯一逃生门 `storage.forceLocalStorage` 未导出且注释明确不推荐 | 集群用 minio 或 service |
| 元数据只有 etcd | `meta.type` 仅 `etcd` | etcd 容量规划要把它算进去 |
| 段大小是延迟与恢复的折中 | `maxSize` 越大、段越少，但单段恢复越慢；`maxInterval` 10m 保证空闲 log 也会滚动 | 高吞吐场景可上调 `maxSize` |
| 直读依赖对象存储 | service 模式 `directRead` 直读 sealed 段，对象存储慢就整体慢（`settledTimeout` 默认 20s） | 对象存储带宽要按读放大规划 |

## Links

- [Milvus](/docs/CS/DB/Milvus/Milvus.md)
- [WAL and StreamingNode](/docs/CS/DB/Milvus/WAL_and_StreamingNode.md)
- [Write Path](/docs/CS/DB/Milvus/Write_Path.md)
- [Deploy](/docs/CS/DB/Milvus/Deploy.md)
- [WAL](/docs/CS/DB/Concept/WAL.md)
- [Message Queues](/docs/CS/MQ/MQ.md)

## References

- [Woodpecker v0.1.50 repository](https://github.com/zilliztech/woodpecker/tree/v0.1.50)
- [Woodpecker v0.1.50 config/woodpecker.yaml](https://github.com/zilliztech/woodpecker/blob/v0.1.50/config/woodpecker.yaml)
- [Woodpecker segment appender](https://github.com/zilliztech/woodpecker/blob/v0.1.50/woodpecker/segment/segment_appender.go)
- [Woodpecker completion manager](https://github.com/zilliztech/woodpecker/blob/v0.1.50/woodpecker/segment/completion_manager.go)
- [Woodpecker log reader](https://github.com/zilliztech/woodpecker/blob/v0.1.50/woodpecker/log/log_reader.go)
- [Woodpecker log auditor](https://github.com/zilliztech/woodpecker/blob/v0.1.50/woodpecker/log/log_auditor.go)
- [Woodpecker quorum discovery](https://github.com/zilliztech/woodpecker/blob/v0.1.50/woodpecker/quorum/discovery.go)
- [Woodpecker etcd metadata](https://github.com/zilliztech/woodpecker/blob/v0.1.50/meta/metadata_etcd.go)
- [Milvus Woodpecker integration](https://github.com/milvus-io/milvus/tree/v3.0.8/pkg/streaming/walimpls/impls/wp)
- [Apache BookKeeper](https://github.com/apache/bookkeeper)
