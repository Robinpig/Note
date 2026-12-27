> [!IMPORTANT]
> 本篇符号与默认值取 RocksDB v11.14.0（2026-12-02 发布）。

## Introduction

[Compaction](/docs/CS/DB/RocksDB/Compaction.md) 回答「压哪一层、压哪个文件」，[Compaction_Picker](/docs/CS/DB/RocksDB/Compaction_Picker.md) 回答「为什么是它」。这两步结束时，一个 `Compaction` 对象已经把输入文件集、层级、输出层锁定；接下来发生的事全在 `CompactionJob` 里。

一个作业要同时满足三个互相拉扯的目标：

| 目标 | 手段 | 代价 |
| :--- | :--- | :--- |
| 吞吐 | 把输入切成多个子压实并行跑 | 切分不准 → 负载倾斜；边界处理错 → 键重复或丢失 |
| 未来的写放大 | 让输出文件与爷爷层「对齐」 | 切得太碎 → 文件数暴涨、读放大上升 |
| 可验证 | 记录数、校验和、目录同步逐项核对 | 校验本身要读盘，作业尾巴变长 |

本篇只讲执行侧：切分、切文件、收尾与失败处理。**压实为什么要发生**、**哪个文件被选中**不在这里。

![图 1. 一次压实作业的五段执行：读法——准备阶段定好读选项与过滤器，切分阶段算出子压实边界，执行阶段每个子压实各建一套迭代器写文件，收尾阶段校验、同步目录、填属性，最后 Install 才把输出写进账本](./img/rocksdb-compaction-job.svg)

## Phases of One Job

`CompactionJob::Run()` 把五段串成一条直线，顺序不可交换：

| 阶段 | 关键动作 | 失败后的状态 |
| :--- | :--- | :--- |
| Prepare | 建 blob 文件构造器、校验压实过滤器、初始化读选项与边界 | 还没产出文件，直接返回 |
| Plan | `GenSubcompactionBoundaries` 决定切几份、边界键是什么 | 同上 |
| Execute | `RunSubcompactions` 并发跑，每份一个 `CompactionIterator` | 已产出的文件都是垃圾，需清理 |
| Verify | `SyncOutputDirectories` → `VerifyOutputFiles` → `SetOutputTableProperties` → 聚合统计 → 核对记录数 | 文件在盘上但未入账 |
| Install | 组装 `VersionEdit` 交给 `VersionSet::LogAndApply` | 到这里输出才「存在」 |

这条线决定了一个排查顺序：**输出文件出现在目录里但 `MANIFEST` 里没有**，说明卡在 Verify 或 Install；**有文件、有账、但读出来不对**，说明问题在 Execute 的迭代器语义，而不是切分。

`Install` 之后还有 `RemoveEmptyOutputs`：子压实可能因为输入全被过滤器删掉而一份文件都没产出，这种空组必须在入账前剔除，否则账本里会留下零文件的层记录。

## Splitting Input

`max_subcompactions` 默认 **1**，即不切。一旦设成 2 以上（或用了 round-robin 优先级），`GenSubcompactionBoundaries` 才真正干活。它的做法不是「按文件均分」，而是**按数据量近似均分**：

1. 对每个输入文件，请 `TableReader` 扫索引块，给出约 **128 个锚点**（user key + 该段字节数）；
2. 所有文件的锚点合并后全局排序，去重；
3. 目标区间大小 `target_range_size = max(总字节 / 计划子压实数, 该层目标文件大小)`；
4. 沿锚点累加，跨过阈值就落一个边界键。

第 3 步的 `max` 有两个意图：一侧防止「层目标文件大小很大、但数据很少」时切出大量空区间；另一侧防止切得太碎，让每个子压实的输出比目标文件还小。

这里有个**故意的低估**：锚点区间之间是重叠的，`a1..b1` 的字节数与 `a2..b2` 的字节数会重复计算同一段数据。极端情况下只压 N 个 L0 文件时，一个区间可能与其余 N-1 个区间全部重叠。因为每文件取了 128 段，误差被摊薄到可接受范围——代价是**实际负载会比估算更偏向后面几个子压实**。

三个旁路要记住：

- `PlainTable` 不参与切分（拿不到索引块锚点）。
- round-robin 优先级下，计划数先取 L0 输入**文件数**；超过当前上限时先 `AcquireSubcompactionResources` 申请额外线程与配额，再重新取上限——所以它的子压实数**可以超过** `max_subcompactions`。
- 子压实数最终可能被降到 1（例如 `target_range_size >= 总字节`），此时退化成单线程作业，不做任何切分。

每个 `SubcompactionState` 的区间约定是 **`start` 含、`end` 不含、空表示无界**，且**任意两个子压实的键区间不重叠**。这是「子压实可以并发、互不看到对方输出」的唯一依据。

## Cutting Output Files

输入切完了，输出还得再切一次。`CompactionOutputs::ShouldStopBefore` 每输出一个键就问一次「该不该在这里封口」，判据按优先级如下：

| 判据 | 触发条件 | 目的 |
| :--- | :--- | :--- |
| TTL 状态切换 | `UpdateFilesToCutForTTLStates` 认为此处 TTL 分界必须断开 | 让不同 TTL 的数据落在不同文件，TTL 压实才能整文件淘汰 |
| Partitioner | 用户分区器要求分区（`kRequired`），或前缀快路径发现前缀已变 | 业务自定义分区 |
| L0 输出 | 输出层是 L0 → 一律不切 | L0 文件之间允许重叠，切了没有收益 |
| 尺寸 | `当前大小 + 预估尾部` ≥ `max_output_file_size` | 基本盘；`target_file_size_is_upper_bound` 为真时把 builder 的尾部估算一并计入 |
| round-robin 游标 | 键越过 `GetOutputSplitKey()` 的游标且尚未切过 | 保证 round-robin 的轮转文件严格按游标断开 |
| 爷爷层：超限 | `已重叠祖层字节 + 当前文件大小 > max_compaction_bytes` | 防止未来的压实输入超过上限 |
| 爷爷层：可跳过 | 跨过 3 个连续边界（在祖层间隙里是 2 个），且新增重叠 > 目标文件大小 / 8 | 让祖层留下「可以整文件跳过」的碎片，减少后续读放大 |
| 爷爷层：预切 | 当前大小 ≥ 目标大小 × (50% + 5% × 已跨边界数)，上限 90% | 边界越密集，越可能很快再遇到边界，提前断更划算 |

预切那条是经验产物：固定 75% 阈值也能工作，但「50% 起、每跨一个边界加 5%、封顶 90%」在实测里既保住了文件体积，又保住了写放大改善。它的直觉是——**如果这段数据已经在祖层反复跨文件，说明边界密集，别硬撑到目标大小**。

`UpdateGrandparentBoundaryInfo` 只对 `output_level > 0` 生效，它维护三件东西：`grandparent_index_`（当前键落在祖层哪个文件）、`being_grandparent_gap_`（当前键是否落在两个祖层文件的空隙里）、`grandparent_overlapped_bytes_`（累计重叠字节）。同一个键可能同时落在多个祖层文件里（跨文件边界的键），所以累加时要向前回溯。

## Per-Subcompaction Isolation

一个子压实内部的所有东西都是**私有**的，这是并行正确的关键：

- 每个子压实有自己的 `CompactionIterator`，边界由 `ClippingIterator` 负责裁剪——读到的键一旦越过 `end` 就停，绝不会把邻段数据写进自己的输出。
- 每个子压实有自己的 `CompactionOutputs` 与文件号；文件号申请是加锁的唯一热点。
- 每个子压实有自己的 blob 文件构造器与统计增量（`UpdateSubcompactionJobStatsIncrementally`），最后才汇总。
- 每个子压实可以有自己的 `CompactionFilter::MergeOrder`（11.14 引入的合并顺序选择），与整作业的过滤器实例**共享**——这也是过滤器被要求线程安全的原因。

11.14 还引入了「proximal level outputs」：`SubcompactionState` 里除常规输出组外还有一组近端层输出，由 `current` 指针在 `AddToOutput` 时按 key 决定写入哪一组。这是 per-key placement 压实的基础设施，属于实验特性，默认路径始终指向常规输出组。

## Verification and Failure

收尾的每一步都在堵一个具体的坑：

| 步骤 | 堵的坑 |
| :--- | :--- |
| `CollectSubcompactionErrors` | 某个子压实的错误被其它子压实的成功覆盖 |
| `CleanupAbortedSubcompactions` | 手动压实被暂停后，已完成的子压实输出成为孤儿文件（有进度写入器时跳过，因为那些文件要留给断点续跑） |
| `SyncOutputDirectories` | 文件已写完但目录项没落盘，断电后「文件名丢失、数据成孤块」 |
| `VerifyOutputFiles` | 输出文件的校验和、元数据块自洽性 |
| `VerifyCompactionRecordCounts` | 「输入记录数 = 输出 + 丢弃」对不上，通常意味着键被重复或漏写；`has_accurate_num_input_records` 为假时（部分子压实跳过了计数）这项核对会放宽 |
| `SetOutputTableProperties` | 输出文件缺了上层依赖的属性（如 `num_entries`、时间戳范围），后续压实读不到 |

记录的账有两套，别混：`CompactionJobStats` 是**给人看的作业画像**（输入/输出字节、记录数、被替换记录数、过期删除数、单删穿透/不匹配、前后缀键、IO 时间，后四项需 `report_bg_io_stats = true`）；`InternalStats` 是**给 DB 自己用的累计账**，会写进 `CFStats` 与属性。作业画像只在监听器与 `GetCompactionJobInfo` 里出现，不做决策。

## Cost Model and Knobs

把一次作业的成本按阶段拆开，能解释大部分「调了没效果」：

| 阶段 | 成本量级 | 与什么成正比 |
| :--- | :--- | :--- |
| Plan | 扫每个输入文件的索引块（约 128 锚点） | **输入文件数**，与数据量弱相关 |
| Execute | 读输入 + 排序归并 + 写输出 | 输入字节 × 读放大，与线程数成反比 |
| Sync | 每个输出目录 fsync | 输出文件数 × 目录数 |
| Verify | 读输出文件尾部元数据 + 校验 | 输出文件数 |
| Install | 一次 `LogAndApply` | 输出文件数（`VersionEdit` 大小） |

两个「与文件数成正比」的阶段解释了为什么**小文件多的库压实特别慢**：切分开销、同步、校验、入账全部按文件数计费，而这四项都不产出任何数据。

调参时有四条因果链要认清：

| 旋钮 | 直接作用 | 副作用 |
| :--- | :--- | :--- |
| `max_subcompactions` | 并行度 | 切分开销；round-robin 下会突破此值 |
| `target_file_size_base` | 输出文件大小 | 调小 → 文件数暴涨 → Sync/Verify/Install 变贵，且祖层预切更容易触发 |
| `max_compaction_bytes` | 单次压实输入上限 | 调大 → 单作业更重，`GetSubcompactionsLimit` 之外还会挤占其它层 |
| `target_file_size_is_upper_bound` | 是否把 builder 尾部估算计入 | 打开后输出更严格小于目标，但文件更小更多 |

`SstPartitioner` 只影响「在哪断」，不影响「断不断」——返回值只有 `kRequired` 与 `kNotRequired` 两态，前者强制断、后者交给后面的尺寸与祖层规则；分区器也是唯一能让同一个 user key 的前缀落在不同文件的自定义入口，默认不启用。

## Pitfalls

- **`max_subcompactions` 调大不等于变快**：切分要扫索引块（每文件 128 锚点），小文件多、数据少时切分本身成了开销；`target_range_size` 的 `max` 已经把「切了也没用」的情况挡回去了，但边界扫描仍要付。
- **输出文件数与 `target_file_size` 不匹配**：看到输出文件远小于目标大小，先查祖层预切规则与 `max_compaction_bytes`，而不是怀疑目标大小没生效。
- **round-robin 的 `max_subcompactions` 是软上限**：它会申请额外资源突破配置值，作业并发度会高于你配的数，压测时别把线程池按 `max_subcompactions × 层数` 算死。
- **手动压实暂停后残留文件**：带 `CompactionProgress` 写入器的作业不清孤儿文件（要续跑），此时目录里看到「没人认领」的 SST 是预期行为，别手工删。
- **记录数核对失败先看过滤器**：`CompactionFilter` 返回 `kRemove` 与 `IgnoreSnapshots` 的组合最容易让计数口径错位，`has_accurate_num_input_records` 就是为这种场景留的缺口。

## Links

- [Compaction](/docs/CS/DB/RocksDB/Compaction.md)
- [Compaction_Picker](/docs/CS/DB/RocksDB/Compaction_Picker.md)
- [CompactionIterator](/docs/CS/DB/RocksDB/CompactionIterator.md)
- [Compaction_Filter_And_TTL](/docs/CS/DB/RocksDB/Compaction_Filter_And_TTL.md)
- [Versioning_And_Manifest](/docs/CS/DB/RocksDB/Versioning_And_Manifest.md)
- [BlobDB](/docs/CS/DB/RocksDB/BlobDB.md)

## References

- 源码：`db/compaction/compaction_job.{h,cc}`、`db/compaction/compaction_outputs.{h,cc}`、`db/compaction/subcompaction_state.h`、`db/compaction/clipping_iterator.h`、`include/rocksdb/compaction_job_stats.h`（v11.14.0）
- Wiki: RocksDB Wiki → https://github.com/facebook/rocksdb/wiki
