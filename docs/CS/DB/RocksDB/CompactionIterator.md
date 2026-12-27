> [!IMPORTANT]
> 本篇符号与默认值取 RocksDB v11.14.0（2026-12-02 发布）。

## Introduction

压实看到的输入是一个「按 user key 升序、同 key 内按 seqno 降序」的内部键流。同一 user key 上可能堆着十几条历史：旧值、覆盖写、墓碑、单删、merge 操作数。把它们折叠成「读的时候不需要再判断」的最小集合，是 `CompactionIterator` 的全部工作。

它的输出直接决定三件事：

| 输出形态 | 影响 |
| :--- | :--- |
| 丢掉本该保留的版本 | 快照读错、事务读到不该看见的值 |
| 留下本该丢掉的墓碑 | 空间不回收，最底层越来越肥 |
| 折叠顺序错 | merge 结果错误，或单删把别人的 put 删掉 |

所以这一层不是「优化」，而是**正确性边界**。[CompactionJob](/docs/CS/DB/RocksDB/Compaction_Job.md) 负责切分与落盘，这里负责「哪些键允许离开」。

![图 1. 一条键的折叠流水：读法——输入按 user key 分组，依次做快照可见性判断、删除与单删裁决、merge 折叠、过滤器调用，最后在输出端做 seqno 清零与 blob 拆分，任何一步判定丢弃就回到输入取下一条](./img/rocksdb-compaction-iterator.svg)

## One Key at a Time

`NextFromInput` 的主循环只有一个出口条件：`Valid()`。循环里先把当前输入键解析成 `ParsedInternalKey`：

- 解析失败 → `num_input_corrupt_records` 加一，**整个压实失败**。内部键损坏不是「跳过就好」，因为顺序不变量已经破了。
- `IsDeleteRangeSentinelKey()` 为真 → 区间墓碑的哨兵键，直接以 `kRangeDeletion` 置为有效，交给上层聚合。

然后按「当前 user key 是否变化」分支：变了就重置该键的上下文（`current_user_key_sequence_`、`has_outputted_key_`、`last_key_seq_zeroed_`、`current_key_committed_`），并在**第一条已提交版本**上调用一次压实过滤器；没变就在同一键内继续往下走。

`KeyCommitted` 是在为事务服务：2PC 未提交的版本不允许被过滤器看见，也不允许被丢弃。

## Visibility: Which Versions Are Real

判断一个版本是否必须保留，靠 `findEarliestVisibleSnapshot(seq, &prev_snapshot)`：在快照列表里二分，找出「这个 seqno 最早被哪个快照看见」。由此得到三种状态：

| 状态 | 含义 | 处理 |
| :--- | :--- | :--- |
| 被当前快照看见 | 是这条版本链的「当前值」 | 必须输出 |
| 只被更旧快照看见 | 历史版本 | 若没有快照需要它 → 可丢 |
| 无快照需要 | 已完全过期 | 丢弃，计入 `num_record_drop_hidden` |

压实时 `earliest_snapshot` 是关键闸门：**比它更旧的版本，只要不是链上第一条可见值，都可以丢**。快照本身在压实期间可能被释放（`released_snapshots_` 就是为此维护的集合），`SnapshotChecker` 会告诉迭代器「这个 seqno 是否在 job snapshot 里可见」，避免读到已释放快照的中间态。

## Deletions

删除的处理分三种，语义完全不同，混淆是常见 bug 源：

| 类型 | 何时可以消失 | 条件 |
| :--- | :--- | :--- |
| `kTypeDeletion`（墓碑） | 到达最底层，且下方再无该键 | `KeyNotExistsBeyondOutputLevel` 返回真 |
| `kTypeDeletion`（非最底层） | **不能消失** | 否则更下层的老值会「复活」 |
| `kTypeSingleDeletion` | 与配对的 put 一起消失 | 必须满足单删契约，见下 |

墓碑在最底层被丢掉的路径写得最谨慎：它先确认「输出层之下没有这个键」，再往下看一条输入——如果下一条还是同一个键，处理方式取决于类型（连续单删、被单删覆盖等），不是简单丢弃。此处也是 `num_expired_deletion_records` 的来源。

单删是「一次 put 对应一次单删」的强契约。`enforce_single_del_contracts`（默认 **true**）开启时，`NextFromInput` 会把违反契约的情形直接判为错误：

| 违约情形 | 计数 | 后果 |
| :--- | :--- | :--- |
| 单删后面跟的不是 put（是另一个单删、merge、或别的键） | `num_single_del_mismatch` | 严格执行时报错，否则按普通删除处理 |
| 单删后面没有键（落空） | `num_single_del_fallthru` | 退化为墓碑输出（非最底层时） |

最底层的特例值得单记：如果上一条输出的键已经被清零 seqno（`last_key_seq_zeroed_`），说明它与单删同属「最后一个快照可见的版本」，此时单删和它配对的键可以**一起丢**——因为在任何快照里它们都互相抵消。这条规则写得非常窄，正是为了避免把「不同快照的 put」误伤。

## Merges

merge 操作数不能单独判断存亡：它的语义取决于下面还有没有基值。所以迭代器把同一 user key 上的连续 merge 收集进 `MergeHelper`，遇到以下任一情况才「结算」：

- 遇到同键的 put/base 值 → 基值 + 操作数折叠成最终值；
- 遇到同键的删除 → 操作数整体失效；
- 键结束或到达快照边界 → 只保留可见部分，剩余操作数原样输出（留给读路径继续折叠）。

折叠发生在 `SelectMergeOutput` / `PrefilterUncombinedOutputs` 之间：前者决定要不要产出合并结果，后者在「没有基值、且过滤器允许」的情况下把操作数链瘦身。`Merge_Operator` 自己的契约（结合律、幂等性）在这里被直接依赖——压实不会验证它。

## The Filter in the Middle

压实过滤器在最底层**以上**的每一层都会跑，且**只跑在每个 user key 的第一条已提交版本上**。三个返回值对应三条不同路径：

| 返回值 | 迭代器动作 |
| :--- | :--- |
| `kKeep` | 继续常规折叠 |
| `kRemove` | 丢掉当前键的**所有版本**，计入 `num_records_replaced` 之外的丢弃统计 |
| `kChangeValue` | 换值后继续输出（不改类型） |
| `kPurge` | 按删除处理（值/实体上等价 `kRemove`，对 merge 操作数不支持） |
| `kRemoveAndSkipUntil` | 用 `skip_until` 直接 `Seek` 到目标键，**跳过中间所有输入** |
| `kUndetermined` | 仅 `FilterBlobByKey` 使用：信息不足，改为取回值再判 |

最后一条是 `num_input_records` 不准的根源：`Seek` 不会逐条计数。这就是 `must_count_input_entries` 存在的理由——传 true 时迭代器宁可退化成顺序 `Next()` 也要保证计数精确（更慢），传 false 时只在没发生 `Seek` 的情况下可信，使用前必须先看 `HasNumInputEntryScanned()`。`CompactionJobStats::has_accurate_num_input_records` 就是把这个标志透传给使用方。

过滤器与快照的关系是另一处反直觉：`IgnoreSnapshots()` 为真时，过滤器可以把「某个快照还要看的版本」判死。RocksDB 的处理是**一旦发现这种冲突就报错**（`kFilterViolation`），而不是悄悄放宽——因为静默放宽会让快照读返回新值，破坏一致性。

## Range Tombstones

区间墓碑（`DeleteRange`）不占「某个键」，它占「一段键空间」，因此走的是一条旁路：

| 环节 | 行为 |
| :--- | :--- |
| 输入 | 区间墓碑以一个**哨兵键**混在点键流里，`IsDeleteRangeSentinelKey()` 为真 |
| 迭代器 | 碰到哨兵直接以 `kRangeDeletion` 置为有效，**不做快照折叠**，交给 `CompactionRangeDelAggregator` |
| 点键裁决 | 每个候选输出键问一次 `ShouldDelete(key, kForwardTraversal)`，命中则丢，计入 `num_record_drop_range_del` |
| 输出 | 区间墓碑在 compaction 输出里被重新写回（聚合后的区间），最底层的墓碑在「无更老快照」时才可整段消失 |

聚合器是按 **`earliest_snapshot`** 构造的：比最早快照更旧的区间会被裁断，因为老快照读不到新数据，不需要保留这段删除意图。这一裁剪是「区间墓碑最终能被回收」的唯一依据——如果不裁，最底层会永远留着一段覆盖全库的墓碑。

一个容易忽略的细节在单删配对里：找「单删后面那条键」时要先跳过**同 user key 的区间墓碑哨兵键**。哨兵不是真实点键，如果把它当成配对对象，就会得出「单删没配上 put」的错误结论，进而触发 `num_single_del_mismatch`。反过来，若真的把哨兵当成 put 而丢弃单删，则会丢掉一条有效删除。

区间墓碑在子压实边界上还有一次裁剪：每个子压实的区间是 `[start, end)`，聚合器只会看到落在该范围内的部分，所以同一条 `DeleteRange` 可能被多个子压实各写一段——合起来语义等价，但**单个子压实的输出不完整**。这也是为什么输出文件必须靠 `VersionEdit` 统一入账，而不能让子压实各自宣布「我已经写完」。

## PrepareOutput

折叠完成、决定输出的键还要过一次 `PrepareOutput`，这一步改动的是**键的编码**：

- **seqno 清零**：只在最底层、且该键在所有快照下都是同一个值时进行。清零后写 `seqno = 0`，读路径就不必再比较 seqno。带时间戳（UDT）时还有额外条件：必须低于 `full_history_ts_low`，且若键里带外部 blob 引用，则时间戳要一并对待，实现里为此专门做了一次 `OutputHasExternalBlobReferences` 探测。
- **blob 拆分**：`ExtractLargeValueIfNeeded` 把超过 `min_blob_size` 的值写进 blob 文件，键里的值替换成 `kTypeBlobIndex` 引用；宽列实体另有 `ExtractLargeColumnValuesIfNeeded`，按列判断。两者都属于「输出形态改写」，不改变可见性判定。
- **blob 回收**：`GarbageCollectBlobIfNeeded` 处理落在 GC 截止文件号之前的 blob 引用，按设置要么搬家到新 blob 文件，要么内联回 SST。

顺序不能反：先做可见性折叠，再做 blob 拆分。反过来的话，一个即将被丢弃的键会白写一份 blob。

## Pitfalls

- **「最底层也不该丢」的直觉是错的**：墓碑在最底层丢掉是正确行为，前提是输出层之下确认无该键；判错这一条会让老值复活。
- **单删契约默认是硬约束**：`enforce_single_del_contracts = true` 时违约直接失败，压测脚本里出现 `single_del_mismatch` 就该先查写入端，而不是关开关。
- **`IgnoreSnapshots` 与快照并存会报错**：这是设计选择，不是 bug；要过滤就必须保证过滤器不碰快照可见性。
- **记录数对不上先看是否发生 `Seek`**：`kRemoveAndSkipUntil` 一跳，输入计数就少一截。
- **seqno 清零依赖「最底层」判定**：`allow_ingest_behind` 打开时最底层可能有 ingest 进来的文件，最底层判定会被放宽，此时清零条件必须重新核对。

## Links

- [Compaction_Job](/docs/CS/DB/RocksDB/Compaction_Job.md)
- [Compaction_Filter_And_TTL](/docs/CS/DB/RocksDB/Compaction_Filter_And_TTL.md)
- [Snapshots_And_MVCC](/docs/CS/DB/RocksDB/Snapshots_And_MVCC.md)
- [Merge_Operator](/docs/CS/DB/RocksDB/Merge_Operator.md)
- [User_Defined_Timestamps](/docs/CS/DB/RocksDB/User_Defined_Timestamps.md)
- [BlobDB](/docs/CS/DB/RocksDB/BlobDB.md)

## References

- 源码：`db/compaction/compaction_iterator.{h,cc}`、`db/compaction/clipping_iterator.h`、`db/compaction/compaction_outputs.cc`（v11.14.0）
- Wiki: RocksDB Wiki → https://github.com/facebook/rocksdb/wiki
