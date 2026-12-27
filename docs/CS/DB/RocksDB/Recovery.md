> [!IMPORTANT]
> 本篇符号与默认值取 RocksDB v11.14.0（2026-12-02 发布）。

## Introduction

「崩溃后还能打开」是 RocksDB 最硬的承诺，它的实现只依赖两样东西：**MANIFEST 里记的文件账**，和**WAL 里记的增量**。两者合起来才能推出「崩溃那一刻的数据是什么」。

恢复的本质是一次**重演**：先用 MANIFEST 重建出「最后一次持久化的文件集合」，再把之后的所有写从 WAL 一条条重放进 memtable。所以恢复时间正比于「未 flush 的 WAL 字节数」，而恢复的正确性取决于「MANIFEST 与文件系统是否一致」。

## Open 的恢复流程

`DB::Open` 的恢复路径可以拆成五步：

1. **读 `CURRENT`** 得到当前 MANIFEST 文件名，加载 MANIFEST。
2. **逐条重放 `VersionEdit`**，重建出每个列族的 `Version`（文件列表、层归属、seqno、blob 文件表）。
3. **校验文件存在与元数据**：SST/blob 文件是否在、大小是否与记录一致、unique id 是否匹配（`skip_checking_sst_file_sizes_on_db_open` 可跳过大小检查换启动速度）。
4. **打开并重放 WAL**：按 WAL 编号顺序回放，把记录插进对应列族的 memtable；`wal_recovery_mode` 决定遇到损坏时怎么办。
5. **安装 `SuperVersion` 并收尾**：默认会在恢复结束前把 memtable flush 成 L0（`avoid_flush_during_recovery` 可关掉），然后才允许对外服务。

![图 1. Open 的恢复路径：读法——上半是「用 MANIFEST 重建文件账」，下半是「用 WAL 重演增量」，两半在「安装 SuperVersion」处汇合](./img/rocksdb-recovery.svg)

一个关键设计：**恢复期间还没有对外服务，所以没有并发读写**。这意味着重放不需要加锁、不需要走组提交，可以用最直接的路径把 batch 塞进 memtable——这也是为什么「恢复比正常写快」。

## WAL Recovery Modes

`wal_recovery_mode` 的默认是 **`kPointInTimeRecovery`**（不是很多人以为的「容忍尾部损坏」），四种模式语义差别很大：

| 模式 | 遇到损坏时 | 适用 |
| :--- | :--- | :--- |
| `kTolerateCorruptedTailRecords` | 只容忍「最后一条记录不完整」，其他损坏一律拒绝打开 | 一旦写入就必须生效、不能回滚的业务 |
| `kAbsoluteConsistency` | 任何损坏都拒绝打开 | 单测、极高一致性要求的场景 |
| `kPointInTimeRecovery`（**默认**） | 在损坏点**之前**停下，恢复到一个合法的时间点 | 带盘控缓存、无掉电保护的 SSD（最常见） |
| `kSkipAnyCorruptedRecords` | 忽略所有损坏，尽量多捞数据 | 灾难恢复、数据质量要求低 |

默认选「恢复到损坏前一刻」而不是「拒绝打开」的原因很实在：消费级 SSD 的盘控缓存掉电会写出尾部垃圾，若一律拒绝打开，等于让一次掉电变成一次长期不可用。

`WalFilter`（默认 `nullptr`）可以在重放时干预记录，用于「按列族跳过某些写」或「做兼容性转换」。

## best_efforts_recovery

`best_efforts_recovery`（默认 **false**）是另一条路：**容忍 MANIFEST 与文件系统不一致**，尽量恢复到一个「某个历史时间点」的合法状态。它的适用场景非常具体——**不完整的物理拷贝**（文件缺失或被截断），以及「SST 被同尺寸的另一个文件替换」（需 MANIFEST 记录 unique id 才能发现）。

它有几条必须知道的边界：

- **至少需要一个有效 MANIFEST** 才能恢复到非平凡状态（这点与 `ldb repair` 不同，后者可以完全重建）。
- **不恢复 WAL**：只重演 MANIFEST 里的文件账，WAL 中的增量不会被捞回。
- **与 `atomic_flush = true` 冲突**：MANIFEST 里的 AtomicGroup 要求组内所有 CF 一起恢复，一个无关的、文件系统状态损坏的 CF 就能卡住整组恢复。
- 不保证「修复其他类型的损坏」，那属于 `DB::VerifyChecksum()` 的职责。

## Flush Control Around Recovery

| 选项 | 默认 | 作用 |
| :--- | :--- | :--- |
| `avoid_flush_during_recovery` | false | 恢复后不立即 flush，留到后续写触发；缩短启动时间、增加恢复期内存占用 |
| `avoid_flush_during_shutdown` | false | 关闭时不 flush，靠下次 WAL 重放 |
| `wal_recovery_mode` | `kPointInTimeRecovery` | 见上 |
| `best_efforts_recovery` | false | 见上 |
| `paranoid_checks` | true | 打开时与运行中做额外校验，出问题立即报错 |

注意 11.12 之后的一个交互：一旦 `WriteBufferManager` 触发了 flush，它会**覆盖** `avoid_flush_during_recovery`——内存压力优先于启动速度。

## Background Errors and Resume

运行期的 IO 错误不是「重试就完事」，RocksDB 有一套显式的状态机：

- `max_bgerror_resume_count`（默认 `INT_MAX`）：后台可重试错误（flush/WAL 写失败）自动调 `DB::Resume()` 的次数上限，`bgerror_resume_retry_interval`（默认 1,000,000 微秒）控制重试间隔。
- **11.13 起的语义收紧**：设成 `<= 0` 时不再自动恢复，**任何可重试的后台 IO 错误（含压实的）都会停下写**，直到应用显式调用 `DB::Resume()`。这是一处行为变更，升级时要检查配置。
- `allow_data_in_errors`（默认 false）：是否在错误消息里带出损坏的 key/value。默认关闭是为了不把用户数据泄进日志。

判断「库是不是真坏了」的标准动作是 `DB::VerifyChecksum()` 与 `DB::VerifyFileChecksums()`：前者校验读路径上的数据，后者逐文件校验 checksum。两者都通过，问题通常在 WAL 或 MANIFEST，而不是数据文件。

## WAL 生命周期与恢复窗口

恢复时间与 WAL 体积成正比，而 WAL 何时能删由三条规则共同决定：

1. **memtable 是否 flush**：日志覆盖的写全落进 SST 才能删。
2. **`max_total_wal_size`**：超限强制 flush「被最老 WAL 覆盖」的列族（多 CF 时生效）。
3. **归档策略**：`WAL_ttl_seconds` 与 `WAL_size_limit_MB` 只作用于**归档**的 WAL；两者都为 0 时作废日志直接删除、不归档。

实践建议：把「未 flush 的 WAL 字节」当成一项可观测指标（`rocksdb.cur-size-all-mem-tables`、`rocksdb.size-all-mem-tables`），它同时是「恢复要多久」与「掉电会丢多少」的度量。

## Repair versus Best-Efforts

| 手段 | 需要 MANIFEST | 能否捞 WAL | 风险 |
| :--- | :--- | :--- | :--- |
| `best_efforts_recovery = true` | **需要**至少一个有效 MANIFEST | **不能** | 恢复到历史时点，可能丢最近数据 |
| `RepairDB` / `ldb repair` | 不严格要求，可重建 | 有限 | 会「猜测」文件归属，可能制造不一致版本 |
| `DB::VerifyChecksum()` | 需要可打开 | — | 只诊断不修复 |

对生产库的原则是：**先 `VerifyChecksum` 定位，再决定走 best-efforts 还是 repair**；repair 是最后手段，它产出的库必须再跑一次全量校验。

## Pitfalls

- 以为默认「容忍尾部损坏」：默认是 `kPointInTimeRecovery`，会**在损坏点前停下**，表现为「丢掉了最后几条写」而不是「打不开」。
- 把 `best_efforts_recovery` 当万能修复：它不重放 WAL，且遇到 atomic group 会被无关 CF 卡住。
- 恢复很慢却去调 `max_background_jobs`：恢复是单线程重放，真正该做的是缩短 WAL（多 flush、调 `max_total_wal_size`）。
- `avoid_flush_during_recovery = true` 后忘记内存预算：恢复完的 memtable 占用会直接叠到正常写的预算上。
- 升级到 11.13+ 却保留 `max_bgerror_resume_count = 0` 的老配置：一次可重试 IO 错误就会停写，看起来像「库挂了」。

## Links

- [RocksDB](/docs/CS/DB/RocksDB/RocksDB.md)
- [Write Path](/docs/CS/DB/RocksDB/Write_Path.md)
- [Column Families](/docs/CS/DB/RocksDB/Column_Families.md)
- [Operations](/docs/CS/DB/RocksDB/Operations.md)
- [WAL](/docs/CS/DB/Concept/WAL.md)

## References

1. [Wiki: WAL Recovery Modes](https://github.com/facebook/rocksdb/wiki/WAL-Recovery-Modes)
2. [Wiki: How to backup RocksDB](https://github.com/facebook/rocksdb/wiki/How-to-backup-RocksDB%3F)
3. [Wiki: Basic Operations](https://github.com/facebook/rocksdb/wiki/Basic-Operations)
4. [Source: include/rocksdb/options.h @ v11.14.0](https://github.com/facebook/rocksdb/blob/v11.14.0/include/rocksdb/options.h)
5. [Source: db/version_set.cc @ v11.14.0](https://github.com/facebook/rocksdb/blob/v11.14.0/db/version_set.cc)
