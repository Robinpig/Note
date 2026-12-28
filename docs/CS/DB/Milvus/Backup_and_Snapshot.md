# Backup and Snapshot

> [!IMPORTANT]
> 本文基线 **Milvus v3.0.8**（commit `5cb562ac`）。本页只讲仓内实现：`CreateSnapshot` / `ListSnapshots` / `RestoreSnapshot` / `ListRestoreSnapshotJobs` 与 DataCoord 的 `internal/datacoord/snapshot/`。仓外的独立备份工具（如 milvus-backup）不在源码内，行为一律标 Unverified。

## Introduction

先纠一个常见误解：**Milvus 的快照不是"复制一份数据文件"**。段数据与索引文件本身就不可变（sealed segment 一旦落盘就不再改写），所以快照只需要做两件事：

1. 记住"此刻这个集合由哪些段、哪些索引构建组成"；
2. 保证这些段与索引**在快照生命周期内不被 GC 或压实动到**。

于是快照的本质是**一份引用集合 + 两套保护规则**。恢复也不是"把字节搬回来"，而是"按引用关系把段重新登记到一个新集合名下"——这也是为什么多 TB 的恢复能在分钟级完成（参数文档里明确写了 restore copies segments by S3 object reference, no data rewrite）。

## Snapshot Model: Two Sources of Truth

`internal/datacoord/snapshot/meta.go` 的 `SnapshotMeta` 把状态拆成两个来源，可用性完全不同：

| 来源 | 内容 | 何时可用 |
| :--- | :--- | :--- |
| etcd / KV（`SnapshotID2Info`） | `SnapshotInfo`：名字、集合、创建时刻、压缩保护到期时间等 | **立即**可用，随元数据一起恢复 |
| 对象存储（`SnapshotID2RefIndex`） | `SnapshotRefIndex`：该快照引用的 segmentID 集合与 buildID 集合 | **异步**加载，状态为 Loaded / Failed，失败会周期性重试 |

为什么要拆？因为 RefIndex 的大小与集合规模成正比，把它塞进 etcd 会让元数据面随数据量膨胀。代价是启动后有一段时间"知道有快照、但不知道它引用了哪些段"，这段时间里的保护只能粗放——下一节就是讲这个粗放期怎么保证不误删。

两个二级索引是为查询性能准备的：`snapshotName2ID`（集合 ID → 名字 → 快照 ID）与 `collectionID2Snapshots`（集合 ID → 快照 ID 集合），后者用 `UniqueSet` + `RWMutex`，注释特意说明"读多写少，读并发写互斥"。

## Protection: Two Sets, One Rebuild

快照对后台任务的影响必须分成两套规则，源码把这件事写得比文档清楚（`SnapshotMeta` 字段注释）：

| 保护 | 约束 | 谁受影响 |
| :--- | :--- | :--- |
| **压实保护**（TTL 约束） | 只有 `CompactionExpireTime` 仍在未来的快照才贡献保护；到期后段重新可压实，即使快照还在 | compaction 选段 |
| **GC 保护**（无条件） | 只要快照存在，它引用的段与 buildID 就**不许删**——快照需要它们做 PIT 恢复，与 TTL 无关 | GC 回收 |

两者由**同一个** `rebuildAllSegmentProtection` 在同一把锁下原子重建，但状态集分开维护：`SegmentProtectionUntil`（段 → 最晚到期时间，多个快照取最晚）与 `gcBlockedCollections`。

关键在于**加载期**的 fail-closed 设计：RefIndex 还没从对象存储读回来时，系统不知道这个快照引用了哪些段，于是把**整个集合**标记为 blocked——GC 与 compaction 在这个集合上整体停手。这是有意的取舍："宁可多留几天存储，也不能删掉快照要用的段"。为了避免一个卡住的 S3 读把全局 loader 拖死，加载是**逐快照超时**的（`dataCoord.snapshot.refIndexLoadTimeout` 默认 30s），超时即标 Failed 等下一轮；loader 的整体节奏是 `refIndexLoadInterval`（默认 60s）。

压实保护也不是无限的：`dataCoord.snapshot.maxCompactionProtectionSeconds` 默认 **604800（7 天）**，即任何快照最多把段"钉住"一周。超过这个窗口，存储会开始被压实回收——这是容量与"能恢复到多久以前"之间的硬边界，必须提前告知业务方。

## Restore: Pins, References, Slots

恢复到另一个集合的流程有三个约束，都是"防止半途而废留下垃圾"：

1. **pin**：恢复任务在**源快照**上 claim 一个 pin，TTL 由 `dataCoord.snapshot.restorePinTTLSeconds` 决定，默认 **86400s（24h）**。它的作用是兜底回收：DataCoord 崩溃或任务创建失败会留下孤儿 pin，靠 TTL 清掉。参数文档给了两条硬规则——`≤0` 会被强制改回默认（否则会造出没有管理 API 可救的永久 pin），`< 300s` 同样被改回默认。默认 24h 的依据也写在那儿：因为恢复按对象引用复制、不重写数据，多 TB 恢复也只需分钟级，24h 远大于最坏耗时。
2. **按引用复制**：段的 copy 任务把对象存储上的对象复制（或直接引用）到目标位置，不做数据重写。跨桶复制需要显式白名单 `dataCoord.snapshot.crossBucketEndpointAllowlist`（自定义 endpoint 的场景），云厂商标准 endpoint 由 `cloud_provider` + region 推导，不需要白名单。
3. **调度槽位**：每个快照导出/恢复任务占 `dataCoord.snapshot.taskSlotUsage` 个调度槽（默认 1，3.0.7 引入），**在任务创建时冻结**——中途改配置不会让在跑的任务变重或变轻。

另外，`dataCoord.snapshot.pendingTimeout`（默认 60 分钟）负责把长期停在 pending 的快照清掉，避免"建了一半"的快照永远占着名字。

## Export: Copying a Snapshot Out

`SnapshotExportManager` 把"快照"变成"你自己的桶里的一份可用数据"，实现上是一个 job + 每段一个 copy task：

- 持久记录是 `datapb.ExportSnapshotJob` 与 `SnapshotExportCopyTask`，**进度是易失的**（任务注释：One scheduler task owns a segment range. Progress is volatile.）；
- 元数据发布有明确的重试节奏：发布尝试超时 30s，退避 2s → 30s，发布宽限期 10 分钟；pin 的安全余量是 5 分钟——三者一起保证"job 结束前 pin 不会被提前回收"；
- job 生命周期由 `dataCoord.snapshot.exportJobTimeout`（默认 **43200s = 12h**，含排队时间）与 `exportJobRetention`（默认 **10800s = 3h**，完成后保留 job 记录时长）约束，失败或完成后再清理 pin；
- 复制并发不再由 `dataCoord.snapshot.exportCopyConcurrency` 控制——该键已标 **Deprecated**，改为 `dataNode.snapshot.copyConcurrencyPerCPUCore`（按 CPU 核数放大，节点级统一）；
- 导出目录固定在快照命名空间的 `exports` 子路径下。

## API Surface and Ordering

对外接口都挂在 Proxy 上，`internal/proxy/snapshot_impl.go` 里的 `CreateSnapshot` 走 `node.sched.DdQueue.Enqueue(t)`——也就是说**建快照与 DDL 共享同一个串行队列**，这保证了"同一集合上先 drop 再建快照"这类顺序不会乱。列表与恢复任务查询是只读路径，不进 DdQueue。

权限上有一处特例必须记住：恢复到**另一个数据库**时需要集群级授权（`db="*"`），因为那等于在目标库里新建集合，只校验源库会漏掉"在别人的库里造东西"。细节见 [Security and Access](/docs/CS/DB/Milvus/Security_and_Access.md)。

![图 1. 快照的三件事：读法——中间是快照本体（etcd 里的 info 立即可用，S3 里的 RefIndex 异步加载）；左边两套保护分别约束压实（带 7 天上限）与 GC（无条件）；右边两条出口：restore 在源快照上钉 pin 后按引用重建集合，export 把段复制到你自己的桶里；加载期间整集合 fail-closed 是这张图的重点](./img/milvus-snapshot.svg)

## Configuration Surface

| 配置键 | 默认值 | 语义 |
| :--- | :--- | :--- |
| `dataCoord.snapshot.pendingTimeout` | 60（分钟） | pending 快照被 GC 回收的超时 |
| `dataCoord.snapshot.refIndexLoadInterval` | 60s | 从 S3 加载 RefIndex 的周期 |
| `dataCoord.snapshot.refIndexLoadTimeout` | 30s | 单个快照 RefIndex 加载超时，超时标 Failed 待重试 |
| `dataCoord.snapshot.maxCompactionProtectionSeconds` | 604800（7 天） | 压实保护的最长时长 |
| `dataCoord.snapshot.restorePinTTLSeconds` | 86400（24h） | 恢复 pin 的兜底 TTL，<300 或 ≤0 会被改回默认 |
| `dataCoord.snapshot.crossBucketEndpointAllowlist` | 空 | 跨桶复制允许的自定义 endpoint 白名单 |
| `dataCoord.snapshot.taskSlotUsage` | 1 | 每个导出/恢复任务占用的调度槽，创建时冻结 |
| `dataCoord.snapshot.exportJobTimeout` | 43200（12h） | 导出 job 的最长存活时间（含排队） |
| `dataCoord.snapshot.exportJobRetention` | 10800（3h） | 完成/失败后 job 记录保留时长 |
| `dataCoord.snapshot.exportMaxConcurrentJobs` | 见配置 | 并发导出 job 上限 |
| `dataCoord.snapshot.exportCopyConcurrency` | 16（已废弃） | 旧键，改用 `dataNode.snapshot.copyConcurrencyPerCPUCore` |

## Links

- [Milvus](/docs/CS/DB/Milvus/Milvus.md)
- [Compaction and Lifecycle](/docs/CS/DB/Milvus/Compaction_and_Lifecycle.md)
- [Storage Layer](/docs/CS/DB/Milvus/Storage_Layer.md)
- [External Tables](/docs/CS/DB/Milvus/External_Tables.md)
- [Security and Access](/docs/CS/DB/Milvus/Security_and_Access.md)

## References

- [Milvus v3.0.8 snapshot meta](https://github.com/milvus-io/milvus/blob/v3.0.8/internal/datacoord/snapshot/meta.go)
- [Milvus v3.0.8 snapshot export manager](https://github.com/milvus-io/milvus/blob/v3.0.8/internal/datacoord/snapshot/export_manager.go)
- [Milvus v3.0.8 snapshot export task](https://github.com/milvus-io/milvus/blob/v3.0.8/internal/datacoord/snapshot/export_task.go)
- [Milvus v3.0.8 proxy snapshot impl](https://github.com/milvus-io/milvus/blob/v3.0.8/internal/proxy/snapshot_impl.go)
- [Milvus v3.0.8 paramtable component_param.go](https://github.com/milvus-io/milvus/blob/v3.0.8/pkg/util/paramtable/component_param.go)
