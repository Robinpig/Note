> [!IMPORTANT]
> 本篇符号与默认值取 RocksDB v11.14.0（2026-12-02 发布）。

## Introduction

Checkpoint 是「当前时刻的一份硬链接视图」，只能全量；**BackupEngine 才是增量**：它把「文件号 + 内容校验和」当作身份，已经出现在备份目录里的文件直接跳过，只搬新增的那些。

代价是它必须自己维护一套账本：

| 目录 | 放什么 | 谁生成 |
| :--- | :--- | :--- |
| `private/<id>/` | 该备份**独有**的文件（WAL 等） | 每次备份 |
| `meta/<id>` | 该备份的**文件清单**（账本本体） | 每次备份 |
| `shared/` | 按文件号共享（`share_files_with_checksum = false` 时） | 首次出现的文件 |
| `shared_checksum/` | 按「文件号 + 会话 + 大小」共享（**默认**） | 首次出现的文件 |

创建过程中用 `<id>.tmp`、`meta/.<id>.tmp` 占位，成功后**一次改名**发布；失败留下的残骸由下一次 `GarbageCollect()` 清掉。

![图 1. 备份引擎的目录、增量与恢复：读法——四类目录决定「共享还是私有」，左侧流水是一次增量备份，右侧是共享文件命名与恢复三档](./img/rocksdb-backup.svg)

## Options That Matter

工厂默认值集中在构造函数里，改之前先认清每一个的后果：

| 选项 | 默认 | 设错会怎样 |
| :--- | :--- | :--- |
| `backup_dir` | 必填 | 必须与 DB 目录不同；惯例是 `dbname/backups` |
| `backup_env` | nullptr | nullptr 表示用 DB 的 Env；非空则备份 IO 走这个 Env（跨盘/远端时必设） |
| `share_table_files` | true | false 时每次备份独立、不再增量，空间换隔离 |
| `share_files_with_checksum` | true | **设 false 已废弃且危险**：从非最新备份恢复、再写、再备份后，不同历史的同号文件会混为一谈 |
| `sync` | true | true 才保证崩溃后备份/恢复一致；false 只保证「已完成的备份不被改动」 |
| `backup_log_files` | true | 内存库/表文件不在盘上时设 false，否则会去搬不存在的 WAL |
| `destroy_old_data` | false | true 等于「打开即清空备份目录」，误配会毁掉全部备份 |
| `restore_rate_limit` | 0 | **只限写**；要同时限读必须传 `restore_rate_limiter`（`kAllIo` 模式），且此时该项被忽略 |
| `max_valid_backups_to_open` | INT_MAX | 只对 `BackupEngineReadOnly` 有效；可写引擎会忽略它（否则无法正确统计共享文件） |
| `callback_trigger_interval_size` | 4 MiB | 进度回调的触发粒度；回调抛异常 → 操作返回 `Aborted` |
| `schema_version` | 1 | 2 才能保存文件温度元数据，且要求读方 ≥ 6.19 |

另有一个继承自 `CheckpointOrBackupEngineOptions` 的组：`backup_rate_limit` / `backup_rate_limiter`（备份侧限速，和恢复侧分开）与 `max_background_operations`（**默认 1**，搬运并行度）。

## Creating a Backup

`CreateNewBackup(options, db, &new_backup_id)` 的语义：

1. 可选 flush。`flush_before_backup = false` 是默认，意味着**memtable 里的未刷数据不会进备份**；2PC 场景无论如何都会 flush。
2. 取活文件清单（SST + blob + 可选 WAL）。
3. 逐文件判定：已在共享目录里 → 跳过；否则链接或拷贝。
4. 写 `meta/<new_id>`，改名发布。

`atomic_flush = true` 只在 `flush_before_backup = true` 时生效，作用是「所有列族一起刷」，于是 `backup_log_files = false` 也能拿到跨 CF 一致的视图——这是多 CF 库省掉 WAL 备份的标准做法。

两个容易忽略的约束：

- `db_paths` / `cf_paths` 让 DB 跨多个目录时**不支持备份**（返回 `NotSupported`），因为它无法用一条相对路径清单表达多目录布局。
- 用 `LockWAL()` 且存在「关了 WAL 的写」时，备份可能**等 `UnlockWAL()` 才能 flush**，表现为备份卡住而不是失败。

### 排除文件

`exclude_files_callback` 允许调用方对一批**共享文件**说「不用搬，别处有」。这是高级功能：正确性由调用方负责，恢复时必须用 `RestoreOptions::alternate_dirs` 提供这些文件，否则恢复出来的库是残缺的。

### 停止与清理

- `StopBackup()` 是**单向**的：本次 `CreateNewBackup` 返回 `Incomplete`，而且此后在同一实例上的所有创建请求都会失败——要继续必须新开一个 `BackupEngine`。
- `GarbageCollect()` 只清「未完成的创建/删除」留下的残骸，**不删损坏的备份**；在并发语义上它算 Append 操作，会和别的 Append/Write 互斥。

## Naming Shared Files

`shared_checksum/` 里的名字决定「哪些文件算同一个」：

| 方案 | 形态 | 适用 |
| :--- | :--- | :--- |
| 默认 `kUseDbSessionId` + `kFlagIncludeFileSize` | `<file_number>_s<db_session_id>_<size>.sst` | 规模大、要避免三元组碰撞 |
| `kLegacyCrc32cAndFileSize` | `<file_number>_<crc32c十进制>_<size>.sst` | 只为兼容旧行为 |

两条现实约束：

- **blob 文件只能用 legacy 命名**，因为 blob 文件格式里没有 `db_session_id`。
- 老 SST 没有 session id 时自动退回 legacy 命名，所以同一个目录里**允许混用**两种命名。换方案不会破坏兼容，代价只是「同一个文件可能在新名字下再存一份」。

## Restoring

`RestoreDBFromBackup(options, backup_id, db_dir, wal_dir)`，以及从「最新的非损坏备份」恢复的 `RestoreDBFromLatestBackup`。三档模式是同一件事的不同信任级别：

| 模式 | 行为 | 什么时候用 |
| :--- | :--- | :--- |
| `kKeepLatestDbSessionIdFiles`（默认档值） | 尽量保留目标目录里已存在的同名文件；也会尝试在 DB 目录里找被排除的文件 | 常态恢复、不完整拷贝的修复 |
| `kVerifyChecksum` | 对目标目录里的文件现算校验和，与备份元数据比对，相符就保留、不符才替换 | 怀疑目标盘/文件损坏 |
| `kPurgeAllFiles` | 清空目标目录，全部从备份重放 | 零信任、迁移到新机器 |

`keep_log_files = true` 时不覆盖 `wal_dir` 里已有的 WAL，并把归档目录的日志搬回 `wal_dir`——配合 `backup_log_files = false` 用于「持久化内存库」。

## Verifying

`VerifyBackup(backup_id, verify_with_checksum = false)` 的默认行为是**只查存在性与大小**：

- 若该备份是**本引擎创建的**：拿当前大小/校验和与「创建时写入的字节数/算出的校验和」比。
- 若是**打开时读到的**（本引擎没创建过）：拿当前状态与「打开那一刻的状态」比。

所以「`VerifyBackup` 通过」只等于「没被改过或删过」，不等于「内容正确」。要内容级校验，传 `true`，并确保写入侧配了 `file_checksum_gen_factory`（见 [SstFileWriter_And_Checksums](/docs/CS/DB/RocksDB/SstFileWriter_And_Checksums.md)）——没有工厂就没有整文件校验和，`true` 也只能退化成大小比对。

## Concurrency

同一个 `BackupEngine*` 上的操作（6.20 起用读写锁保护）：

| op1 \ op2 | Read | Append | Write |
| :--- | :--- | :--- | :--- |
| Read | 并发 | 阻塞 | 阻塞 |
| Append | 阻塞 | 阻塞 | 阻塞 |
| Write | 阻塞 | 阻塞 | 阻塞 |

同一个 `backup_dir` 上开**多个**引擎则大多属于未定义行为（「内存安全但可能把目录搞坏」）。其中 `Open` 带 `destroy_old_data = true` 等价于 Write。实践口径：**一个 backup_dir 只开一个可写引擎**，只读校验用 `BackupEngineReadOnly`。

## 11.x 的变化

- **11.9**：`SstFileWriter` 产出的文件在 `TableFileCreationReason` 里记为 `kSstFileWriter`（不再是笼统的 `kMisc`），`FilterBuildingContext` 增加 `db_name` 与 `is_remote_compaction`，备份/摄入文件的自定义过滤器能拿到上下文。
- **11.10**：`backup_dir` 打开时的错误恢复更稳（不再把不完整原子组的尾部当成有效数据）。
- **11.11**：`checksum = kCRC32c` 时块与 trailer 的校验和可从表构建器交给文件写入器，备份搬运时的缓冲校验更便宜。
- **11.13**：`max_bgerror_resume_count <= 0` 时后台 IO 错误升级为硬错误，备份期间遇到的错误不再被静默重试掉。
- **11.14**：`reject_too_old_file`（`IngestExternalFileOptions` / `ImportColumnFamilyOptions`）会拒绝「数据已老于该 CF 的 `periodic_compaction_seconds`（FIFO 则看 `ttl`）」的文件——从备份恢复后立刻摄入老数据会被挡住；`SstFileMetaData` 增加 `db_ownership_start_time` 与 `data_file_provenance`，可追溯「这份文件是 flush、压实、摄入还是导入来的」。

## Pitfalls

- `share_files_with_checksum = false`：最危险的一个开关，跨备份恢复后写入再备份可能丢数据。
- 默认 `flush_before_backup = false` 却期望「备份里有刚写的 key」：memtable 数据不在备份里。
- 备份目录与 DB 同盘：链接失效退化为拷贝，备份期间 IO 与前台抢带宽。
- `max_background_operations` 留 1：大库首次全量备份会非常慢。
- 用 `VerifyBackup` 当完整性检查：默认只查大小。
- `StopBackup()` 后继续用同一实例：所有创建请求都返回 `Incomplete`。
- 多目录 DB（`db_paths`/`cf_paths`）上做备份：直接 `NotSupported`。

## Links

- [RocksDB](/docs/CS/DB/RocksDB/RocksDB.md)
- [Operations](/docs/CS/DB/RocksDB/Operations.md)
- [Ingest and Checkpoint](/docs/CS/DB/RocksDB/Ingest_And_Checkpoint.md)
- [SstFileWriter and Checksums](/docs/CS/DB/RocksDB/SstFileWriter_And_Checksums.md)
- [RateLimiter and SstFileManager](/docs/CS/DB/RocksDB/RateLimiter_And_SstFileManager.md)

## References

1. [Wiki: How to backup RocksDB](https://github.com/facebook/rocksdb/wiki/How-to-backup-RocksDB%3F)
2. [Wiki: Checkpoints](https://github.com/facebook/rocksdb/wiki/Checkpoints)
3. [Source: include/rocksdb/utilities/backup_engine.h @ v11.14.0](https://github.com/facebook/rocksdb/blob/v11.14.0/include/rocksdb/utilities/backup_engine.h)
4. [Source: utilities/backup/backup_engine.cc @ v11.14.0](https://github.com/facebook/rocksdb/blob/v11.14.0/utilities/backup/backup_engine.cc)
5. [Source: include/rocksdb/file_checksum.h @ v11.14.0](https://github.com/facebook/rocksdb/blob/v11.14.0/include/rocksdb/file_checksum.h)
