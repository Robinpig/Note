> [!IMPORTANT]
> 本篇符号与默认值取 RocksDB v11.14.0（2026-12-02 发布）。

## Introduction

RocksDB 是嵌入式的：没有 DBA、没有 `pg_dump`、没有主从复制面板。**备份、恢复、灌数据、过期回收、观测，全都发生在你自己的进程里**。这一页把这些「运维能力」按官方接口的真实语义整理出来，并给出按症状排查的入口。

先把四件工具的分工说清：**Checkpoint 快速拿同盘一致快照，BackupEngine 做跨盘可去重的备份，SstFileWriter + Ingest 批量灌数据，Secondary 提供只读追随者**。它们都受同一条约束支配——WAL 是否覆盖了未 flush 的 memtable。

![图 1. 运维四件套：读法——左侧是「拿一份一致视图」的两种方式（硬链接 / 复制去重），右侧是「往库里塞数据」与「只读追随」，中间那条线是 WAL 覆盖的边界](./img/rocksdb-ops.svg)

## Checkpoint: Second-Scale Snapshots on One Filesystem

`Checkpoint::Create` 的核心机制是**硬链接**：与数据库同文件系统时，SST 与 blob 文件只是被链接到新目录，不复制数据，因此创建几乎瞬时、也不额外占盘。两个边界条件由此而来：**跨文件系统就退化成真复制**；而 checkpoint 是**一致性**的——正在进行的 flush/compaction 不会污染它。

两个必须知道的行为：

- **存在 2PC prepared 事务时，创建 checkpoint 必定触发一次 flush**，因为不能只链接「一半已提交」的日志状态。
- v11 把 checkpoint 与 backup 收敛到同一套选项基类：`CheckpointOrBackupEngineOptions`、`CreateCheckpointOptions`，并新增返回 `IOStatus`、可回填 `sequence_number_ptr` 的新签名；旧 `Status` 签名仍并存。

`CreateCheckpoint(dir, log_size_for_flush)` 的 `log_size_for_flush` 决定「WAL 超过多大就先 flush」，0 表示总是 flush——这是拿「列举文件更完整」换「创建更慢」。

## BackupEngine: Durable Backups Across Filesystems

`BackupEngine::Open` → `CreateNewBackup` / `CreateNewBackupWithMetadata`，保留策略用 **`PurgeOldBackups(num_backups_to_keep)`**（注意大小写，不是小写下划线的变体）。

它的价值在**跨设备**：备份目录可以和 DB 不同文件系统，内部按 shared / exclusive 两类文件组织去重。关键选项：

| 选项 | 默认 | 作用 |
| :--- | :--- | :--- |
| `share_files_with_checksum` | true（`BackupEngineOptions` 构造时） | 按校验和共享文件，去重率高；要求 SST 不被原地改动 |
| `share_files_with_checksum_naming` | 见 `ShareFilesNaming` | 控制共享文件的命名方案，影响跨版本兼容 |
| `restore_rate_limiter` | `nullptr` | 限制恢复时的读带宽，避免打爆线上盘 |

**Checkpoint 与 Backup 的取舍**：前者同盘、硬链接、瞬时、不能跨设备；后者可跨设备、可增量去重、要真复制数据。二者都依赖 WAL 覆盖未 flush 的 memtable——所以**用了 `disableWAL` 就必须 `flush_before_backup = true`**（见 [Write_Path](/docs/CS/DB/RocksDB/Write_Path.md)），否则备份里就是缺的数据。

11.14 还修了一个老坑：`BlobFileBuilder` 在 GC 压实里把 SST 路径误传给 `OnBlobFileCompleted()`，导致 `SstFileManager` 记账错误、部分文件系统上压实失败。

## External File Ingestion

`SstFileWriter` 在库外生成合法 SST，再用 `DB::IngestExternalFile` 原子挂进某列族的某一层的元数据里，**绕开 memtable 与 WAL**，也避免灌数据把 L0 打满触发写停顿。

`SstFileWriter` 支持 `Put` / `PutEntity` / `Merge` / `Delete` / `DeleteRange` / `Finish`。两个版本断点：`Add()` 与构造参数 `skip_filters` 已在 11.0.0 移除；要把 blob 内嵌进 SST 需要 `format_version >= 7`。

`IngestExternalFileOptions` 的默认值：

| 选项 | 默认 | 含义 |
| :--- | :--- | :--- |
| `move_files` | false | 移动而非复制；为 true 后源文件不能再被使用 |
| `link_files` | false | 硬链接方式摄取（比 move 更保守） |
| `failed_move_fall_back_to_copy` | true | move 失败自动退回复制 |
| `snapshot_consistency` | true | 为 true 时会 flush memtable，保证已有快照仍能读到旧状态 |
| `allow_global_seqno` | true | 允许把文件内序号改成全局序号 |
| `allow_blocking_flush` | true | 允许为摄取而 flush |
| `ingest_behind` | false | 历史数据回填：插到所有已有 key 之后 |
| `fail_if_not_bottommost_level` | false | 要求只能落在最底层 |
| `allow_db_generated_files` | false | 是否接受「DB 自己生成」的文件（如 11.12 的 `FullExternalTableFactory`） |

`ingest_behind` 值得单独记：数仓/回溯场景里「补一年前的数据但不覆盖现有值」正是它的语义。开关在建库时给，且 **`DBOptions::allow_ingest_behind` 已 DEPRECATED**，改用 `ColumnFamilyOptions::cf_allow_ingest_behind`（按列族粒度更合理，因为摄取只影响单个 CF）。

`ingest_behind` 的代价是**读路径要同时看「新」与「旧」两套文件**，且要求目标层以下没有重叠数据，误用会把读放大翻倍。

## TTL and Expiry Reclamation

`DBWithTTL` 用 `OpenTtlDB(options, name, &dbptr, ttl)` 打开，单列族或多列族（`vector<int32_t>`）两种重载。

实现方式很朴素：**每个 value 后面追加一个 `int32_t` 创建时间戳**，过期数据**只在压实时才被删除**。由此产生三条硬事实：

- `Get`/迭代器**可能返回已过期的条目**（还没压实到），语义是「尽力而为」而不是「准时消失」。
- **TTL 到期不等于空间释放**：没被压实到的数据仍在 SST 里占盘、仍参与读路径的跳过。
- **必须始终用 `OpenTtlDB` 打开**：直接用 `DB::Open` 打开 TTL 库会读到「value 尾部多了 4 字节」的损坏数据，且没有任何过期效果——头文件对此有明确 WARNING。

要立刻回收就安排一次压实（`CompactRange`，或调低 `ttl` / `periodic_compaction_seconds`，见 [Compaction](/docs/CS/DB/RocksDB/Compaction.md)）。FIFO 的 `age_for_warm` 已 DEPRECATED，同类需求改用 `file_temperature_age_thresholds`。

## Secondary Instance: Read-Only Follower

`DB::OpenAsSecondary` 打开一个**只读副本实例**，通过 `TryCatchUpWithPrimary()` 追主实例的新版本。用途是「不干扰主写入的前提下做备份扫描、分析、校验」。

特性边界要记清：

- secondary **不会做 flush/compaction**（自动关闭），也不写 WAL。
- 多个 secondary 可以共存。
- **主实例之后新建的列族会被 secondary 忽略**——它只追随打开时已知的 CF。
- 11.9 起 `max_open_files = -1` 在 secondary 上不再保证「pin 住全部当前 SST」：后台异步打开文件后，主库删掉的文件可能让读返回 IO 错误；修好后需重开 secondary。

## Observability

**属性**：`DB::GetProperty` / `GetMapProperty` / `GetIntProperty`，键名统一 `rocksdb.` 前缀。高频项：

| 属性 | 用途 |
| :--- | :--- |
| `num-files-at-level<N>` | 每层文件数，判断 L0 是否堆积 |
| `cfstats` / `defaultcf.stats` | 单列族的层统计与读写量 |
| `mem-table-flush-pending` / `compaction-pending` | 后台是否卡住 |
| `num-running-compactions` | 后台并行度是否用满 |
| `estimate-num-keys` / `estimate-live-data-size` | 容量估算（含墓碑，偏大） |
| `estimate-pending-compaction-bytes` | 写停顿的第三级判据 |
| `live-sst-files-size` / `background-errors` | 实际占盘与后台错误 |
| `num-snapshots` | 是否有长事务钉住旧版本 |

**计数器与直方图**：`CreateDBStatistics()` 配 `histogram_type`。常用的 ticker 包括 `BLOCK_CACHE_HIT`、`BLOCK_CACHE_BYTES_READ`、`STALL_MICROS`（写停顿的直接指标）、`COMPACT_READ_BYTES`、`FLUSH_WRITE_BYTES`、`WAL_FILE_SYNCED`、`NUMBER_KEYS_WRITTEN`、`BYTES_READ`，以及读放大估算用的 `READ_AMP_ESTIMATE_USEFUL_BYTES` / `READ_AMP_TOTAL_READ_BYTES`。**`NUMBER_DELETION_SKIPPED` 并不存在**，跳过删除标记的计数在 PerfContext 里。

**线程级细粒度**：`PerfContext`（头文件 `include/rocksdb/perf_context.h`）提供 `user_key_comparison_count`、`block_cache_hit_count`、`block_read_count`、`internal_key_skipped_count`、`internal_delete_skipped_count`、`seek_on_memtable_count` 等，还能按层看（`PerfContextByLevel`）。开关是 `SetPerfLevel()`；**级别不够时这些计数全为 0**，这是「查不到数据」的最常见原因。

**事件回调**：字段名是 `DBOptions::listeners` / `Options::listeners`，**没有 `EventListeners` 这个类型**。监听 flush/compaction/stall 就实现 `EventListener`；`WriteStallInfo` 事件能直接告诉你「哪个 CF、哪一级触发」。

## IO and the File System

| 选项 | 默认 | 说明 |
| :--- | :--- | :--- |
| `use_direct_reads` | false | 读绕过 OS page cache（已有 block cache 时省双缓存） |
| `use_direct_io_for_flush_and_compaction` | false | 后台写走 direct IO |
| `allow_mmap_reads` | false | mmap 读（只读/分析场景收益明显） |
| `allow_mmap_writes` | false | mmap 写 |
| `use_adaptive_mutex` | false | 高争用下自旋 |
| `allow_fallocate` | true | 预分配 |
| `bytes_per_sync` / `wal_bytes_per_sync` / `strict_bytes_per_sync` | 0 / 0 / false | 平滑大文件 fsync 抖动 |
| `background_close_inactive_wals` | false（**DEPRECATED**） | 旧行为回退开关，仅在 `Close()` 有性能问题时考虑 |

注意 `fallocate_with_keep_size_hint` 这个名字不存在，真实字段是 `EnvOptions::fallocate_with_keep_size`。架构上 `Env` 并非 `FileSystem` 的子类，而是持有一个 `file_system_` 并通过 `GetFileSystem()` 暴露；`Env::Name()` 已标注「将在某大版本移除」。至于「Env 将被 FileSystem 完全取代」，在 v11.14 头文件里仍没有明文承诺。

## Remote Compaction, Live Tune, Split/Merge

11.14 补齐了三块运维能力：

- **远端压实**：`compaction_service` 把压实任务外派到独立服务，本地只做「挑文件 + 应用结果」；`use_separate_remote_compaction_pool`（默认 false）让远端结果落地不占本地后台线程池，BlobDB 也支持远端压实。
- **在线调参**：实验性 live tuning（`StartLiveTuneCycle` 一类入口），目标是不重启就按工作负载调整参数。
- **拆分与合并**：`SplitDB` / `DeleteSplitRanges` / `MergeDB` 配合 `db_split_merge` 工具，可以按 key 区间把一个库拆成多个、或把多个合并成一个——这是「按租户/时间切库」第一次成为库内操作，而不是「导出再导入」。

## Troubleshooting by Symptom

- **写卡住 / `Incomplete("Write stall")`** → 先定归因（L0 文件数、pending compaction bytes、memtable 积压），再看是哪个 CF：`STALL_MICROS` + `compaction-pending` + `num-files-at-level0`。见 [Write_Path](/docs/CS/DB/RocksDB/Write_Path.md)。
- **点查毛刺** → 确认 `filter_policy` 是否真的配了（默认 `nullptr`）、`internal_key_skipped_count` / `internal_delete_skipped_count` 是否高、`block_cache_hit_count` 比例。见 [Read_Path](/docs/CS/DB/RocksDB/Read_Path.md)。
- **盘占用远超有效数据** → 空间放大：未释放的快照/长事务钉住旧版本、TTL 未压实、底部压实被跳过、BlobDB GC 关闭（默认就是关）。
- **打开很慢** → MANIFEST 重放与列族数量；也可能是 WAL 太大（恢复要重放全部未 flush 写）。见 [Recovery](/docs/CS/DB/RocksDB/Recovery.md)。
- **内存超预算** → `列族数 × write_buffer_size × max_write_buffer_number` 加上 block cache；用 `WriteBufferManager` 统一封顶。
- **备份缺数据** → 检查是否 `disableWAL` 且没设 `flush_before_backup`。

## Links

- [RocksDB](/docs/CS/DB/RocksDB/RocksDB.md)
- [Recovery](/docs/CS/DB/RocksDB/Recovery.md)
- [Write Path](/docs/CS/DB/RocksDB/Write_Path.md)
- [Compaction](/docs/CS/DB/RocksDB/Compaction.md)
- [Column Families](/docs/CS/DB/RocksDB/Column_Families.md)
- [BlobDB](/docs/CS/DB/RocksDB/BlobDB.md)

## References

1. [Wiki: Checkpoints](https://github.com/facebook/rocksdb/wiki/Checkpoints)
2. [Wiki: How to backup RocksDB](https://github.com/facebook/rocksdb/wiki/How-to-backup-RocksDB%3F)
3. [Wiki: Statistics](https://github.com/facebook/rocksdb/wiki/Statistics)
4. [Wiki: RocksDB Tuning Guide](https://github.com/facebook/rocksdb/wiki/RocksDB-Tuning-Guide)
5. [Source: include/rocksdb/utilities/backup_engine.h @ v11.14.0](https://github.com/facebook/rocksdb/blob/v11.14.0/include/rocksdb/utilities/backup_engine.h)
6. [Source: include/rocksdb/utilities/db_ttl.h @ v11.14.0](https://github.com/facebook/rocksdb/blob/v11.14.0/include/rocksdb/utilities/db_ttl.h)
