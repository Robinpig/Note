> [!IMPORTANT]
> 本篇符号、字段与默认值取 RocksDB v11.14.0（2026-12-02 发布）；live tuning 仍标注为 EXPERIMENTAL。

## Introduction

调参有两个彼此矛盾的前提：

- 好参数**依赖负载**。「读多写少」的最优 `block_size` 与「写多读少」的不一样，同一套参数在白天与夜间的表现也不一样。
- 负载在跑，人不在。等观测到问题再改，往往已经错过窗口；而改坏了要能**立刻退回去**。

11.14 的 live tuning 把这件事做成一次**可验证、可回滚的闭环**：测量基线 → 采样一段查询轨迹 → 让「顾问」给出改哪些选项、按什么目标衡量 → 校验后通过 `SetOptions`/`SetDBOptions` 应用 → 逐窗口观察，达标保留、破约束立即回滚。

三个必须一开始就说清的限制：

1. 只能改**可变选项**（与 [Column_Family_Options](/docs/CS/DB/RocksDB/Column_Family_Options.md) 同一套清单）；
2. 一次 `StartLiveTuneCycle()` 只跑一轮，**不常驻**；
3. 它是实验特性，接口与字段都可能变。

![图 1. 一次调优闭环：读法——上半是「测基线 → 取轨迹 → 顾问提建议 → 校验并应用」，下半是「逐窗口观察，达标保留 / 破约束回滚」的两条出口](./img/rocksdb-live-tune.svg)

## One Cycle, Five Steps

| 步骤 | 做什么 | 默认值 |
| :--- | :--- | :--- |
| 1. Baseline | 连续测 `baseline_windows` 个窗口，取各指标均值 | `window_sec = 600`、`baseline_windows = 3`（即先跑 30 分钟） |
| 2. Trace | 采一小段查询轨迹，交给 `LiveTuneTraceAnalyzer` 汇总 | `trace_window_sec = 10`、`trace_sampling_frequency = 1`（即 10 秒全采） |
| 3. Recommend | 把意图、当前值、基线、轨迹摘要、历史建议一起交给 `LiveTuneAdvisor` | 顾问必填，无默认 |
| 4. Check & Apply | 校验推荐，通过则 `SetOptions`/`SetDBOptions` 应用 | `max_changes = 3`、`max_step_ratio = 2` |
| 5. Watch | 逐窗口与基线比较，由 `LiveTuneVerdict` 决定继续/保留/回滚 | `min_confidence = 0.8`、`max_validation_windows = 20` |

轨迹默认写在 DB 目录下的 `LIVE_TUNE_TRACE`，用完即删；上一次周期若因进程崩溃留下残留，下一次启动时清掉。如果应用自己已经用 `DB::StartTrace()` 起了轨迹，本轮就不采（`traced` 事件状态为 Busy）；反过来，若周期正在采而应用起了自己的，则**周期的轨迹让路**。

## What Is Measured

指标分三类，名字都是字符串，所以可以扩展：

| 类别 | 指标 |
| :--- | :--- |
| 每窗口的压实成本 | `compaction_write_bytes`、`compaction_read_bytes`、`compaction_cpu_micros`、`compaction_count` |
| 整库写入与停顿 | `user_bytes_written`、`user_keys_written`、`wal_bytes_written`、`stall_micros` |
| 窗口末的形态 | `l0_files`、`pending_compaction_bytes`、`sst_bytes`、`memtable_bytes`、`running_compactions`、`sst_entries`、`sst_deletions`、`tombstone_ratio` |
| 表属性视角 | `avg_data_block_bytes`、`index_bytes`、`filter_bytes` |
| 派生指标 | `write_amplification`（含 flush）、`sst_read_latency_avg_micros`、`sst_file_reads_per_key`、`db_block_cache_data_hit_ratio`、`window_sec` |

两个口径陷阱写在头文件里，值得单独记一句：

- `db_` 前缀的指标来自 ticker，**统计整个 `Statistics` 对象的全部列族、甚至共享同一对象的其他 DB**。多库共享 Statistics 时，`db_keys_read` 一类的读数不能当作单库读数。
- `sst_file_reads_per_key` 的分母包含其他活跃列族的 key 数，同理会被稀释。

`LiveTuneMetricsProvider` 可以补应用自己的指标（QPS、P99、业务队列深度）：每轮窗口开始时调一次、结束时调一次，实现方按「与上次调用的差」上报增量。

## Intent, Objective, Constraint

应用说「想要什么」，顾问说「怎么衡量」，两者分开是有意的：

| 结构 | 谁填 | 内容 |
| :--- | :--- | :--- |
| `LiveTuneIntent` | 应用 | `goal`（一句人话，如「同样读写量下少读 SST 字节，且不要更多停写」）、`constraints`、`allowed_options`、`column_family` |
| `LiveTuneObjective` | 顾问 | `metric` + `minimize` + `weight`，多个目标按权重合成 |
| `LiveTuneConstraint` | 应用 + 顾问 | `max` / `min` / `max_increase_pct` / `max_decrease_pct`，逐窗口强制检查 |

约束的语义有一个尖锐的边角：**基线为 0 的指标，任何增长都会破 `max_increase_pct`**。`stall_micros` 常常基线为 0，于是 `default_constraints` 里 `stall_micros` 的 `max_increase_pct = 0.0` 就等于「一次都不许新增停写」——这个默认值解释了为什么很多保守推荐会被判失败。

约束必须作用在**基线测过的指标**上，否则周期在测完基线后立刻以 `rejected: intent constraint metric <name> is not measured` 结束。这是刻意的早失败：宁可当场报错，也不要拿一个永远判不出来的约束跑满 20 个窗口。

### allowed_options 的写法

- `{"write_buffer_size": {32<<20, 256<<20}}`：显式给上下界；
- `"*"`（`kLiveTuneAnyOption`）：允许所有其他可变选项，**并且不设上下界**（自身给的范围被忽略）；
- 嵌套字段用点号：`block_based_table_factory.block_size`、`compaction_options_universal.size_ratio`；
- `table_factory` 本身**不能**作为名字出现——它是不可变项，只能改它的字段。

## Checks Before Apply

推荐在落地前过五道闸：

1. **只碰允许项**：不在 `allowed_options` 里的名字直接拒。
2. **在界内**：显式范围的按下界/上界判。
3. **步长限制**：每个数值项的变动不超过 `max_step_ratio`（默认 2 倍）相对于**应用前一刻的值**。
4. **零/负值特殊**：从 0 或负值出发、或回到 0 或负值，只能在意图给的界内发生（避免「从 0 调到 1」这种数量级跳变）。
5. **目标与约束可判定**：`objectives` 与 `constraints` 的指标都必须在基线里存在；有改动时 `objectives` 必填。

另外还有一个「产物属性」的专门处理：如果推荐改的是**只对之后写出的 SST 生效**的选项（`block_size`、`compression` 一类），推荐必须标 `requires_compaction`。此时要么 `allow_compaction = true` 让周期先 `CompactRange` 一次再观察，要么直接拒掉。这条规则封住了一个隐蔽的错判：不改文件、直接观察窗口，看到的还是旧块的性能。

`skip_apply = true` 时周期停在「校验通过」这一步，outcome 为 `recommended`，什么都不改——这是**先试用顾问**的安全模式。

## Watch and Decide

应用之后进入观察期。每个窗口算两件事：

- **增益** `gain`：各目标相对基线的加权平均改善（正为好）；
- **是否破约束**：任一强制约束被破，立刻记 `broken`。

判定默认逻辑（`LiveTuneVerdict::GetWindowDecision`）：

| 情况 | 动作 |
| :--- | :--- |
| 破了约束 | 立即 `kRevert`，理由 `constraint: <name>` |
| 未破约束且有正增益 | 记一次 `win` |
| `win / windows` 的**单侧 95% Wilson 下界** ≥ `min_confidence` | `kKeep` |
| 到 `max_validation_windows` 仍未达标 | `kRevert`，理由 `inconclusive` |
| 其他 | `kContinue` |

用 Wilson 下界而不是「胜率 > 50%」，是因为窗口数很少：20 个窗口里 15 胜的朴素胜率是 75%，但置信下界只有 0.53 左右，远不到 0.8。头文件给了一个具体数字：**每个窗口都赢时，`min_confidence = 0.8` 需要 11 个窗口**。这也解释了默认 `max_validation_windows = 20` 的宽裕——它给了「不是每窗都赢、但稳定改善」的方案一次机会。

回滚不是「重设成默认值」，而是**恢复到应用前记录下来的 `previous` 值**（`LiveTuneWatch::previous`）。若回滚本身失败，outcome 追加 `; revert failed: <status>`，`GetLiveTuneAppliedOptions()` 仍会列出这个改动——这是让应用知道自己「被留在了半改状态」的唯一渠道。

## Lifecycle and Events

| 接口 | 语义 |
| :--- | :--- |
| `StartLiveTuneCycle(db, options)` | 起一轮，立刻返回；同一 DB 已有周期时返回 `Busy`；只读/Secondary/FOLLOWER 实例返回 `NotSupported` |
| `GetLiveTuneStatus(db, &status)` | 取当前阶段与结果；`Phase` 七态：`kIdle`/`kBaseline`/`kTracing`/`kRecommending`/`kCompacting`/`kWatching`/`kDone` |
| `StopLiveTuneCycle(db)` | 结束并**回滚正在观察的改动**，等待周期退出 |
| `GetLiveTuneAppliedOptions(db, &map)` | 列出「当前仍在生效」的调优改动，供应用自己的配置管理避免覆盖 |

`LiveTuneEventListener::OnEvent` 按顺序收到 `started → baseline_window → baseline → trace_started → traced → request → recommendation → (no_change|rejected) → applied → compacting → compacted → window → reverted → done`，同一条 JSON 也以 `LIVE_TUNE <json>` 写进 info log。

两个重入规则要记住：

- 在事件回调里调 `StartLiveTuneCycle` 必然 `Busy`——想「跑完一轮再来一轮」，要等 `done` 事件、在**另一个线程**起下一轮；
- `OnCycleDone` 在 `done` 事件之前调用，返回前周期仍算运行中，因此这里也不能起新周期。它的用途是「把保留下来的改动同步到别处」——比如写回中心配置，让其他 DB 也用上。

## Outcome Taxonomy

`LiveTuneStatus::outcome` 的取值就是排查入口：

| outcome | 含义 |
| :--- | :--- |
| `kept` | 保留，改动已在库的选项里 |
| `recommended` | 校验通过但 `skip_apply` 未应用 |
| `no change` | 顾问没给改动 |
| `rejected: <why>` | 校验失败（越界、未允许、缺目标、需压实但未允许…） |
| `constraint: <name>` | 观察期破约束，已回滚 |
| `inconclusive` | 到窗口上限仍未达置信度，已回滚 |
| `stopped` | 被 `StopLiveTuneCycle` 或关闭 DB 结束 |
| `advisor failed: <status>` / `apply failed: <status>` / `compaction failed: <status>` | 三个阶段各自失败 |

## When Not to Use It

| 不适用 | 原因 |
| :--- | :--- |
| 想一次改很多项 | `max_changes = 3`；更多改动互相干扰，无法归因 |
| 负载本身不稳定（批处理与在线混跑） | 基线与窗口不可比，最终多半 `inconclusive` |
| 需要改 `block_size` 一类产物属性但不愿压实 | 只能被拒 |
| 无人值守的长跑系统 | 实验特性 + 依赖外部顾问的可靠性；失败路径比收益更难运维 |

## References

1. [Source: `include/rocksdb/live_tune.h`](https://github.com/facebook/rocksdb/blob/v11.14.0/include/rocksdb/live_tune.h)
2. [Source: `include/rocksdb/options.h`](https://github.com/facebook/rocksdb/blob/v11.14.0/include/rocksdb/options.h)
3. [Source: `include/rocksdb/trace_reader_writer.h`](https://github.com/facebook/rocksdb/blob/v11.14.0/include/rocksdb/trace_reader_writer.h)
4. [Source: `utilities/live_tune/live_tuner.cc`](https://github.com/facebook/rocksdb/blob/v11.14.0/utilities/live_tune/live_tuner.cc)
5. [Wiki: RocksDB Wiki](https://github.com/facebook/rocksdb/wiki)
