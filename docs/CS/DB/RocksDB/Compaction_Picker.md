> [!IMPORTANT]
> 本篇符号、默认值取 RocksDB v11.14.0（2026-12-02 发布）。

## Introduction

压实调度每一轮都在回答三个问题，顺序固定：

| 问题 | 由谁回答 | 答错的后果 |
| :--- | :--- | :--- |
| 哪一层该压？ | `VersionStorageInfo::ComputeCompactionScore` | 该压的不压 → 写停；不该压的压 → 写放大暴涨 |
| 这一层的哪个文件该压？ | `UpdateFilesByCompactionPri` 给出的排序 | 反复压同一批文件，或永远漏掉冷文件 |
| 输入范围到哪为止？ | `ExpandInputsToCleanCut` + 输出层重叠检查 | 破坏 LSM 的「层内不重叠」不变量 → 读结果错 |

三者是流水线关系，但**都能被配置影响**，所以「压实行为怪」要先定位是哪一环。

![图 1. 压实挑选三级流水线：读法——第一级算分数并排序，第二级在选中层里按优先级找文件，第三级把范围扩到 clean cut 并判断能否 trivial move](./img/rocksdb-picker.svg)

## Level Score

分数定义是「实际量 / 目标量」，**≥ 1 触发**。但 11.14 的实现比这个定义复杂得多，因为引入了两处缩放：

```text
kScoreScale = 10.0
score > 1.0 时再乘 10 —— 保留 1.0 阈值，同时把「刚过线」与「严重超标」拉开档次
```

### L0: 按文件数

| 风格 | 分数 |
| :--- | :--- |
| 通用 | `未在压实的 L0 文件数 / level0_file_num_compaction_trigger`（默认 4） |
| universal | L0 的分数代表**全库**：把各层的非空层数也加进 L0 计数 |
| FIFO | `有效大小 / max_table_files_size`；配 `max_data_files_size` 时把 blob 文件大小也计入 |

L0 之所以按文件数而不是字节，注释给了两条理由：`write_buffer_size` 调大后不该跟着多压；L0 文件每次读都要归并，文件一多就得压，与字节无关。

level-based 还有一层加权：`level_compaction_dynamic_level_bytes = true`（默认）时，若 L0 总量 ≥ `max_bytes_for_level_base`，分数至少抬到 **1.01**；若 L0 比 base level 还大，则用 `L0 大小 / max(base_level 实际大小, base_level 目标大小)` 作为分数。这两条都是为了**避免 L0 一直压不动、base level 越涨越肥**。

### L1+: 按字节，但分母会变

| 条件 | 分数 |
| :--- | :--- |
| `dynamic_level_bytes = false` | `未压实字节 / MaxBytesForLevel(level)` |
| `dynamic_level_bytes = true` 且未超目标 | 同上 |
| `dynamic_level_bytes = true` 且已超目标 | `字节 / (目标 + total_downcompact_bytes) × 10` |

第三行的 `total_downcompact_bytes` 是**上游即将压下来的字节量**。含义很直接：如果马上有几 GB 要从上一层灌下来，这一层现在「超标」很可能只是暂时的，先别急着压它——否则压完立刻又被灌满。

### 空层排放

`dynamic_level_bytes = true` 时可能出现「层区间是空的」（因为 base level 会往上跳）。这些空层会被赋予「排空」优先级：

```text
score = 10 × (1.001 + 0.001 × (lowest_unnecessary_level - level))
```

系数很小但单调：越靠下的空层越优先被排空，且**整体低于 L0 达标时的优先级**（1.001 起步 vs L0 的倍数级提升）。这样「把数据往下搬、腾出层」不会挤掉更紧急的 L0 压实。

排序用冒泡（层数 ≤ 7，冒泡的常数比 `std::sort` 更划算），排完得到一个「层号序列 + 分数序列」，`CompactionScore(i)`/`CompactionScoreLevel(i)` 按序取用。

## Reason Ladder

分数只决定「候选顺序」。真正选中哪一次压实，还要走一张**优先级阶梯**——前一档找不到才落到下一档：

| 顺序 | 触发原因 | 说明 |
| :--- | :--- | :--- |
| 1 | `kLevelL0FilesNum` / `kLevelMaxLevelSize` | 按分数，从高到低逐层尝试；L0 走 base level，L1+ 走下一层 |
| 2 | `kFilesMarkedForCompaction` | 被显式标记的文件（`CompactRange` 遗留、`being_compacted` 之外的手工标记） |
| 3 | `kBottommostFiles` | 最底层「墓碑占比过高」的文件，专治删除残留 |
| 4 | `kTtl` / `kRoundRobinTtl` | TTL 到期文件；round-robin 策略下走单独的路径以保持游标语义 |
| 5 | `kPeriodicCompaction` | `periodic_compaction_seconds` 到期；是否允许跨层取决于 `dynamic_level_bytes` |
| 6 | `kForcedBlobGC` | blob 垃圾率超阈值的 SST（详见 [Blob_GC](/docs/CS/DB/RocksDB/Blob_GC.md)） |
| 7 | `kReadTriggered` | 读放大超阈值的文件（`read_triggered_compaction_threshold`） |

这张阶梯解释了一个常被问的问题：「为什么明明 L1 超标，压的却是 TTL 文件」——因为 TTL 档在 L1 之后，**只有 L1 挑不出东西时才轮到它**；反过来 L1 挑得出时，TTL 会一直等着。

### 两个防饿死机制

1. **L0→base 优先**：如果本轮跳过了 L0（因为 L0→base 被正在跑的压实挡住），那么**不允许**再从 base level 往下压。否则「base→base+1」会不断抢资源，L0 永远等不到。
2. **L0 只允许一个压实**：`level0_compactions_in_progress` 非空时不再挑 L0 文件（L0 文件互相重叠，并发压会写出重叠结果）。此时退一步尝试 **intra-L0**（L0 内部选一段连续文件互相压），把文件数降下来，缓解写停压力。

## File Ordering

选定层之后，层内文件按 `compaction_pri` 排序，取第一个未在压实的：

| `compaction_pri` | 排序依据 | 适用 |
| :--- | :--- | :--- |
| `kByCompensatedSize` | 补偿大小降序（小文件权重高） | 老策略，偏向先清小文件 |
| `kOldestSmallestSeqFirst` | `smallest_seqno` 升序 | 偏向最老的数据 |
| `kOldestLargestSeqFirst` | `largest_seqno` 升序 | 偏向「整体最老」的文件 |
| `kMinOverlappingRatio`（默认） | 重叠比升序 | 写放大最小 |
| `kRoundRobin` | 游标轮转 | 保证每个文件都有机会 |

`kMinOverlappingRatio` 的分数是：

```text
order = 与下一层重叠的字节 × 1024 / 本文件补偿大小 / TTL 加成
```

三个因子各有分工：

- **重叠字节**决定「压它会不会顺带搬一大堆下一层数据」——这是写放大的主要来源；
- **补偿大小**（`compensated_file_size`，含压实成本估计）做归一化，避免大文件天然吃亏；
- **TTL 加成**让临期文件排名前移，防止「永远挑最便宜的文件压，临期文件一直等到过期」。

排序只对**前 `kNumberFilesToSort` 个文件**做，其余保留原序——因为文件数可能上万，全排会让每次版本变更都变慢。

`kRoundRobin` 有个前置条件：L0 必须「非重叠」（`level0_non_overlapping_`）。游标还要持久化进 MANIFEST，否则重启后从头开始，冷文件永远轮不到。

## Clean Cut and Range Expansion

挑出一个文件后，范围还要扩到「干净切口」（clean cut）：**同一层里与它 user-key 相邻的文件必须一起进来**，否则压完会出现两个文件共享边界键，破坏层内不重叠。

扩展带来两个连锁判断：

1. **输出层重叠**：范围内与下一层重叠的文件必须全部纳入输入。
2. **与正在跑的压实冲突**：`FilesRangeOverlapWithCompaction` 检查目标层（以及 proximal level 的评估结果）是否已被占用；冲突就放弃这个文件，换下一个候选。

`ExpandInputsToCleanCut` 返回 false 有两类原因：边界键相同（必须一起压）或拉进来的文件正在被压（只能放弃）。后者在 `kRoundRobin` 下直接返回失败——因为不能推进游标，否则会跳过被占用的文件。

L0 特殊：所有 L0 文件互相可能重叠，所以 `GetOverlappingL0Files` 会把范围内**所有重叠的 L0 文件**都收进来，这也解释了「L0 压实输入常常很大」。

## Trivial Move

如果输入范围内**下一层没有任何重叠文件**，压实退化成一次元数据操作：把文件从 Lv 挪到 Lv+1，不读写数据。

| 优化 | 规则 |
| :--- | :--- |
| `TryPickL0TrivialMove` | L0 整数个文件与 base level 完全不重叠时整批下移 |
| `TryExtendNonL0TrivialMove` | 非 L0 层可把相邻文件一起下移，上限 **4** 个（`kMaxMultiTrivialMove`）；round-robin 策略下只能向右扩 |

这条优化是**写放大的头号杀手**：调得好时，绝大多数 L0→L1 都是 trivial move，写放大接近 1。它成立的前提是「L0 文件与 L1 键区间不重叠」，所以**均匀随机写入的负载受益最大，范围写（时间序列、单调递增键）几乎享受不到**。

`GetCompaction()` 里明确写了 `TryPickL0TrivialMove()` 不适用于「L0 压到 L0」的场景——那本来就不是下移。

## Validation and Statistics

`AssertCleanCut`（仅 DEBUG）会在选完输入后断言：被选中的首/末文件与**未选中**的相邻文件之间，`largest` 与 `smallest` 不比相等。这条断言是 LSM 不变量的最后一道保险，生产版没有它，所以任何破坏不变量的 bug 都会先在 DEBUG 构建里炸。

可观测侧：

| 读数 | 用途 |
| :--- | :--- |
| `rocksdb.compaction-pending` | 是否有待压实（1/0） |
| `rocksdb.levelstats` | 每层文件数、大小、**分数**（一眼看出哪层最急） |
| `rocksdb.num-files-at-levelN` | 层内文件数 |
| Ticker 里按 reason 分类的压实计数 | 确认「TTL/periodic/blob GC/read-triggered」是否真的在跑 |

排查顺序建议：先看 `levelstats` 的分数分布（判断该压哪层），再看日志里的 reason（判断实际压了哪层），两者不一致就是阶梯在起作用。

## Pitfalls

| 现象 | 原因 |
| :--- | :--- |
| 某层分数长期很高却不压 | 该层文件全部 `being_compacted`，或被上游 L0→base 挡住（`skipped_l0_to_base`） |
| 反复压同几个文件 | `compaction_pri` 不是 round-robin，或 `kNumberFilesToSort` 之外的冷文件永远排不上 |
| 写放大接近 1 但读放大高 | 大量 trivial move 让文件没被真正合并，层内重叠在 L0 之外仍然存在（比如 range delete 残留） |
| 改小 `target_file_size_base` 后压实次数暴涨 | 单位压实搬的字节变少，同样字节量需要更多次作业 |
| TTL 文件一直不压 | 阶梯里排在「标记文件、最底层墓碑、periodic」之后；或 `ttl` 与 `periodic_compaction_seconds` 都未配 |

## Version Notes

| 版本 | 变化 |
| :--- | :--- |
| 11.2 | 新增 `read_triggered_compaction_threshold`（按 `采样读次数 / 文件大小` 标记热文件，默认 0 关闭）；新增 `max_compaction_trigger_wakeup_seconds`（默认 **43200 秒 / 12 小时**），让静默库也能周期性重算分数 |
| 11.10 | 修 `kBottommostFiles` 的无限压实循环（levelled + `preserve_internal_time_seconds` / `preclude_last_level_data_seconds` 等组合）；新增 `periodic_compaction_phase_recovery_percent` 打散「整机同时触发」 |
| 11.9 | `avoid_unnecessary_blocking_io` 影响挑选阶段的 IO 行为 |

## References

1. [Source: `db/version_set.cc`](https://github.com/facebook/rocksdb/blob/v11.14.0/db/version_set.cc)
2. [Source: `db/compaction/compaction_picker.cc`](https://github.com/facebook/rocksdb/blob/v11.14.0/db/compaction/compaction_picker.cc)
3. [Source: `db/compaction/compaction_picker_level.cc`](https://github.com/facebook/rocksdb/blob/v11.14.0/db/compaction/compaction_picker_level.cc)
4. [Source: `include/rocksdb/advanced_options.h`](https://github.com/facebook/rocksdb/blob/v11.14.0/include/rocksdb/advanced_options.h)
5. [Wiki: RocksDB Wiki](https://github.com/facebook/rocksdb/wiki)
