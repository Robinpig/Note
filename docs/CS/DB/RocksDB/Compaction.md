> [!IMPORTANT]
> 本篇符号与默认值取 RocksDB v11.14.0（2026-12-02 发布）。

## Introduction

压实（compaction）是 LSM 唯一的重写动作：把多个已排序文件归并成新文件，顺手丢掉被覆盖的旧版本和被删除的 key。它同时服务三个目标——**控制读放大**（层数有界）、**控制空间放大**（回收旧版本）、**控制写放大**（尽量少搬数据）。

这三个目标互相拉扯：越勤快地压实，读越快、空间越省，写放大越高；越懒，写越省，读越慢。RocksDB 的选择是让压实**由数据形状驱动**：按「分数」决定谁该压，按「重叠量」决定挑哪个文件，按「风格」决定压到哪里。

压实有一条必须守住的不变量：**除 L0 之外，同一层内的文件区间互不重叠，且每个文件内的 key 有序**。整篇的算法都是为了让这条不变量在重写过程中不破。

## When Compaction Triggers

触发来源有五类，性质不同：

| 触发源 | 判定 | 说明 |
| :--- | :--- | :--- |
| 尺寸/分数 | `CompactionScore(level) >= 1` | 最主要的来源，见下节 |
| 待压实字节 | `estimated_compaction_needed_bytes()` 超过软/硬阈值 | 只影响写停顿，不直接产生压实任务 |
| 文件被标记 | `files_marked_for_compaction` | TTL、`periodic_compaction_seconds`、手动标记的文件 |
| 时间 | `periodic_compaction_seconds`（默认解析为 30 天） | 为了回收墓碑，即使尺寸没超也压 |
| 手动/事件 | `CompactRange`、`CompactFiles`、flush 完成 | 运维与 flush 后的立即跟进 |

**flush 本身不是压实，但会推高 L0 分数**。L0 一旦越过 `level0_file_num_compaction_trigger = 4`，分数就 ≥ 1，后台马上会挑一次 L0→base 的压实。

## Scoring and Picking

`SetupInitialFiles` 的流程是「逐层问一遍分数」，且带两个硬性约束：

1. **分数必须单调不增**（源码里有断言）：`CompactionScore(i) <= CompactionScore(i-1)`。所以永远先处理最该处理的那一层。
2. **L0→base 在途时，base 层跳过**：否则 L0→base 与 base→base+1 会互相抢同一批文件，「L0 压实可能饿死」。

分数公式区分 L0 与 Ln：

- L0：`score = L0 文件数 / level0_file_num_compaction_trigger`
- Ln（n ≥ 1）：`score = 该层总字节 / MaxBytesForLevel(n)`

`MaxBytesForLevel` 又取决于 `level_compaction_dynamic_level_bytes`：

| 模式 | 层容量 | 后果 |
| :--- | :--- | :--- |
| `false`（传统） | L1 = `max_bytes_for_level_base`（256 MB），逐层 ×`max_bytes_for_level_multiplier`（10） | 空层也占预算，数据稀疏时机器「白等」 |
| `true`（**v11 默认**） | 依据实际数据量反推每层目标，空层可为 0 | 小库不必填满 L1；但**不能让所有数据挤在 L0/L1**，否则压不动 |

挑文件有两层：先按 `compaction_pri` 给候选排序，再用 `NextCompactionIndex` 游标轮转，避免总盯同一批文件。

| `compaction_pri` | 排序依据 | 适用 |
| :--- | :--- | :--- |
| `kMinOverlappingRatio`（**默认**） | 与下一层重叠字节 / 文件大小 | 写放大优先，绝大多数场景的最优起点 |
| `kByCompensatedSize` | 文件大小（考虑已删除条目） | 想尽快回收空间 |
| `kOldestLargestSeqFirst` | 序号最大、最老 | 更新极不均衡的工作负载 |
| `kRoundRobin` | 轮转 | 避免热点文件被反复选中 |

选中起点文件后用 `ExpandInputsToCleanCut` 扩到「干净切割」：把与起点区间相交的下一层文件全部纳入，保证输出仍满足「层内不重叠」。这一步决定了**实际的写放大量**——一个起点文件往往拖进好几个下一层文件。

L0 还有一条独立的 `PickIntraL0Compaction`：当 L0 文件过多但上层腾不出空间时，先把 L0 内部压成更少的文件；门槛是 `kMinFilesForIntraL0Compaction = 4`。它只减少文件数，不改变层，是「缓解停写」的急救手段。

![图 1. 压实三问：读法——先问「谁超了」定层，再问「挑谁」定文件，最后问「哪种风格」定落点；右下角是三类副作用](./img/rocksdb-compaction.svg)

## Trivial Move

如果起点文件与下一层**完全没有区间重叠**，就没必要重写数据：直接改 `VersionEdit` 把文件下沉一层即可，这叫 trivial move。

- 它把「压缩 + 重写」降为零 IO 的元数据操作，是 `kMinOverlappingRatio` 策略最想制造的局面。
- 单次压实最多下沉 `kMaxMultiTrivialMove = 4` 个文件（`TryPickL0TrivialMove` / `TryExtendNonL0TrivialMove`）；再多就退化为真正重写。
- 代价是**文件大小不均衡**：trivial move 不重写，层内文件大小会长短不一，后续压实更容易踩到「大文件拖一串小文件」的局面。

## Compaction Styles

| 风格 | 形态 | 适用 | 代价 |
| :--- | :--- | :--- | :--- |
| `kCompactionStyleLevel`（**默认**） | 分层、层内不重叠、逐层下沉 | 通用 OLTP/HTAP | 写放大最高（每层都要重写一遍） |
| `kCompactionStyleUniversal` | 全量归并成少数大文件（size-tiered） | 写密集、更新少、能接受空间放大 | 读放大与空间放大高 |
| `kCompactionStyleFIFO` | 按时间淘汰最旧文件，`max_table_files_size` 默认 1 GB | 时序/日志/缓存型 | 不回收旧版本，靠 TTL 删除 |
| `kCompactionStyleNone` | 不压实 | 只读导入、外部编排 | 写入必停，必须自行管理 |

FIFO 在 11.x 多了两个新旋钮：`max_data_files_size`（非零时优先于 `max_table_files_size`，并对空间放大打分生效）与 `use_kv_ratio_compaction`（默认 false；开启后按 SST/blob 实际比例反推目标文件大小，配合 BlobDB 产生均匀文件，便于可预测的 FIFO 裁剪）。这是 BlobDB 场景下 FIFO 第一次有了「按容量推目标」的正经算法。

## Key Parameters

| 参数 | 默认 | 作用 |
| :--- | :--- | :--- |
| `target_file_size_base` | 64 MB | L1 的目标文件大小，逐层 ×`target_file_size_multiplier`（默认 1） |
| `max_bytes_for_level_base` | 256 MB | L1 容量基准（dynamic 模式下变成水位参考） |
| `max_bytes_for_level_multiplier` | 10 | 每层容量倍率 |
| `level_compaction_dynamic_level_bytes` | true | 按真实数据量反推层容量 |
| `max_compaction_bytes` | `target_file_size_base × 25`（**解析后 1.6 GB**） | 单次压实的输入字节上限，软约束 |
| `compression` | **LZ4（若编译支持，否则 Snappy）** | 逐层压缩算法 |
| `compression_per_level` | 空 | 按层指定算法，空则用 `compression` |
| `bottommost_compression` | `kDisableCompressionOption` | 只在最底层单独换算法（如 ZSTD） |
| `max_subcompactions` | 1 | 一次压实切成几份并行跑 |
| `max_background_jobs` | 2 | 压实与 flush 共用的后台线程总数 |
| `num_levels` | 7 | 层数 |
| `ttl` / `periodic_compaction_seconds` | 哨兵值 → 30 天 | 到点强制压实，回收墓碑 |

`max_compaction_bytes` 的默认值常被记成「2 GB」，实际是 `target_file_size_base × 25`——把 `target_file_size_base` 调到 128 MB，这个上限就悄然变成 3.2 GB。

## Bottommost and Tombstone Reclaim

删除在 LSM 里不会立即消失：`kTypeDeletion` 只是一条新记录。只有当这条墓碑被压到**最底层**、且确认下方没有更旧的值时，才能连同旧值一起丢弃。

因此「空间不降」的典型原因是：墓碑还在中间层，或者最底层还没被重新压实。对策有三条，按代价递增：

1. 调小 `periodic_compaction_seconds`（或设 TTL），让文件到期即压。
2. 用 `CompactRange` 针对热点区间手动压到底（可配 `bottommost_level_compaction`）。
3. 换 `bottommost_compression` 为更省空间的算法，降低底部体积。

## 11.9–11.14 的压实变化

- **11.9**：`CompressionOptions::auto_skip` 成为一等特性，压缩自动跳过不再需要单独的 manager；按列族 `AbortCompactions()` / `ResumeCompactions()`。
- **11.10**：新增 `periodic_compaction_phase_recovery_percent`，让周期压实可断点续做。
- **11.12**：`creation_time` 更名 `oldest_ancestor_time`（更准确：它记录的是最老祖先文件的创建时间）。
- **11.13**：`max_bgerror_resume_count <= 0` 时压实 IO 错误直接变硬错误，需 `DB::Resume()`。
- **11.14**：`CompactionFilter::GetMergeOrder` 允许过滤器决定合并顺序；BlobDB 支持远端压实（`use_separate_remote_compaction_pool`）；`CompactRangeOptions` 增加 `skip_missing_blob_files`；`SplitDB`/`MergeDB` 让「按 key 区间拆分数据库」成为库内操作。

## Pitfalls

- 只看 `level0_file_num_compaction_trigger` 调大来「消除停写」，会让 L0 变成线性扫描的坟场。
- `max_background_jobs = 2` 在 NVMe 上是明显的瓶颈；但把它调大而不调 `max_subcompactions`，单次压实仍只用一个线程。
- `kMinOverlappingRatio` 下 trivia move 越多，文件大小越不均衡，最终会以「一次超大压实」的形式还债。
- FIFO 不回收旧版本，只按文件时间淘汰；「写同一个 key 十万次」在 FIFO 下不会省空间。
- `bottommost_compression` 只作用于**有文件的最底层**，`num_levels = 1` 时行为未定义——不要拿它当全局压缩开关。

## Links

- [RocksDB](/docs/CS/DB/RocksDB/RocksDB.md)
- [Write Path](/docs/CS/DB/RocksDB/Write_Path.md)
- [Read Path](/docs/CS/DB/RocksDB/Read_Path.md)
- [Table Format](/docs/CS/DB/RocksDB/Table_Format.md)
- [LSM Tree](/docs/CS/Algorithms/tree/LSM.md)

## References

1. [Wiki: Leveled Compaction](https://github.com/facebook/rocksdb/wiki/Leveled-Compaction)
2. [Wiki: Universal Compaction](https://github.com/facebook/rocksdb/wiki/Universal-Compaction)
3. [Wiki: FIFO Compaction](https://github.com/facebook/rocksdb/wiki/FIFO-compaction-style)
4. [Wiki: Compaction](https://github.com/facebook/rocksdb/wiki/Compaction)
5. [Source: db/compaction/compaction_picker_level.cc @ v11.14.0](https://github.com/facebook/rocksdb/blob/v11.14.0/db/compaction/compaction_picker_level.cc)
6. [Source: include/rocksdb/advanced_options.h @ v11.14.0](https://github.com/facebook/rocksdb/blob/v11.14.0/include/rocksdb/advanced_options.h)
