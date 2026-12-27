> [!IMPORTANT]
> 本篇符号与默认值取 RocksDB v11.14.0（2026-12-02 发布）。

## Introduction

有两种「不重写数据」的搬运需求，实现路径完全不同：

- **往库里塞**：把已经写好的外部 SST 直接装进 LSM，只改账本、不碰字节 —— `IngestExternalFile`。
- **把库搬走**：把当前所有文件硬链接（或拷贝）成一份**可独立打开**的目录 —— `CreateCheckpoint`。

两者共享同一个关键技巧：**硬链接 + 一条元数据**。只要文件还在同一个文件系统上，搬运成本与数据量无关，只与文件数有关。

![图 1. 两条搬运路径：读法——左列是 ingest 的流水与垫底模式，右列是 checkpoint 的流水、局部导出，最后一行说明两者不该混用](./img/rocksdb-ingest-checkpoint.svg)

## Ingest: Put an SST Into the LSM

一次 `IngestExternalFile` 的完整流水：

1. 外部 SST 由 `SstFileWriter` 生成（或用 `ExportColumnFamily` 导出的文件）。
2. 可选校验：`verify_checksums_before_ingest` 逐块校验；`verify_file_checksum` 比对生成方给的整文件校验和。
3. 落位：`move_files` / `link_files` 用**硬链接**把文件挂进 DB 目录（不是 `rename`，因为要能在失败时回滚），失败按 `failed_move_fall_back_to_copy` 退化为拷贝。
4. 一致性检查：与 memtable 重叠则按 `allow_blocking_flush` 决定「阻塞 flush」还是「直接失败」；与已有 key 范围重叠则按 `allow_global_seqno` 决定「统一赋全局序号」还是「拒绝」。
5. 安装：写一条 `VersionEdit`（见 [Versioning_And_Manifest](/docs/CS/DB/RocksDB/Versioning_And_Manifest.md)），文件进入目标层。

### 选项表

| 选项 | 默认 | 含义 |
| :--- | :--- | :--- |
| `move_files` / `link_files` | false / false | 两者**互斥**；move 成功后 unlink 输入，link 不 unlink |
| `failed_move_fall_back_to_copy` | true | 硬链接失败（跨盘、文件系统不支持）时退化为拷贝 |
| `snapshot_consistency` | true | false 时，新摄入的 key 可能出现在「摄入前创建的快照」里 |
| `allow_global_seqno` | true | 给整文件赋同一个全局序号；false 时按原序号、重叠即失败 |
| `allow_blocking_flush` | true | 与 memtable 重叠时阻塞 flush；false 则直接失败 |
| `ingest_behind` | false | 垫到最底层、seqno=0、**永不覆盖**已有数据 |
| `verify_checksums_before_ingest` | false | 逐块校验（要读一遍文件，慢） |
| `verify_checksums_readahead_size` | 0 | 校验时的预读大小，0 用默认 |
| `verify_file_checksum` | true | 比对整文件校验和并写进 MANIFEST |
| `fail_if_not_bottommost_level` | false | 放不进最后一层就返回 `TryAgain` |
| `allow_db_generated_files` | 实验 | 允许摄入「活库产出的 SST」，不重排序号 |

三条最容易踩的语义：

- **`snapshot_consistency = false` 是一个语义降级**：摄入的数据对已有快照也可能可见，等于「时间线被插队」。只有明确不需要快照一致时才关。
- **`ingest_behind` 有前置条件**：该列族必须自创建起就是 `cf_allow_ingest_behind = true`。它把所有文件放在最底层、`seqno = 0`，因此**只补历史、不覆盖现状**，是「回填三年历史数据」的正解。
- **`allow_db_generated_files` 要求「不与现有数据重叠」且「文件之间可以重叠但序号必须递增」**：从多个层批量搬一个 CF 时，要按「低层先、高层后」的顺序摄入，否则破坏 LSM 的「新数据在高层」不变量。

### 原子性与代价

- 一次调用内是**原子**的：要么全部文件进账本，要么一个都不进（失败会回滚硬链接）。
- 代价集中在两处：`verify_checksums_before_ingest`（读一遍文件）和「与 memtable 重叠导致的 flush」。
- 摄入**不触发压实**，但会让目标层瞬间变大，随后由正常压实消化——所以大批量摄入后常能看到一波压实高峰。

## Checkpoint: A Consistent Directory

`CreateCheckpoint` 做的事：

1. 按 `log_size_for_flush` 决定是否 flush：**默认 0 = 总是 flush**；非 0 时「WAL 总量 ≥ 该值才 flush」，代价是**可能丢掉最近的写**（若 WAL 写不是常开）。
2. SST 与 blob 文件：**同文件系统硬链接**，跨盘则拷贝（`use_link_file_when_available` 默认 true）。
3. `MANIFEST` / `CURRENT` / `OPTIONS` 等元数据**总是拷贝**（它们小，且必须保证一致）。
4. 返回一个可直接 `DB::Open` 的目录；可选用 `sequence_number_ptr` 拿到「保证属于本库的某个序号」。

两个限制：

- `db_paths` / `cf_paths` 让 DB 跨多个目录时，checkpoint **不支持**（返回 `NotSupported`）——因为它无法用一条硬链接覆盖多目录布局。
- 两阶段提交（2PC）场景**总是 flush**，不受 `log_size_for_flush` 影响。

### 局部 checkpoint 与导出

v11 起支持两个更细的粒度：

| 能力 | 作用 |
| :--- | :--- |
| `CreateCheckpoint(dir, column_families, ...)` | 只搬指定列族；其余列族在 MANIFEST 里记为 **dropped**，所以检查点仍能在默认 `paranoid_checks` 下干净打开 |
| `ExportColumnFamily(handle, dir, &metadata)` | 只导出一个 CF 的活 SST + 元数据，产物可直接拿去 ingest |
| `CheckpointEngine` | 可复用的引擎：一次 Open、任意 DB、后台线程池（`max_background_operations`）并行搬运 |

局部 checkpoint 的两条硬规则：**默认列族永远包含**（不能 drop），**打开检查点时必须列出「这些列族 + default」**——少列一个都打不开。

`ExportColumnFamily` + `IngestExternalFile` 是一条常用的「租户迁移」路径：导出一个 CF → 传到目标库 → 摄入，全程不重写数据。

## Ingest vs Checkpoint vs Backup

| 维度 | Ingest | Checkpoint | BackupEngine |
| :--- | :--- | :--- | :--- |
| 方向 | 进（外部 → 库） | 出（库 → 目录） | 出（增量、带元数据） |
| 单位 | 一个或多个 SST | 整库或部分列族 | 若干备份 + 增量链 |
| 是否可增量 | 不适用 | **否**，每次是全量视图 | 是 |
| 产物形态 | 进入某个层的文件 | 可独立打开的 DB 目录 | 备份目录（需 restore） |
| 典型用途 | 批量导入、历史回填、CF 迁移 | 快速克隆、灰度验证、导出快照 | 定期备份、异地恢复 |

**不要拿 checkpoint 当增量备份**：它每次都是「当前时刻的完整文件集合」，磁盘占用与库同量级；需要增量就用 BackupEngine（见 [Operations](/docs/CS/DB/RocksDB/Operations.md)）。

## 11.x 的变化

- **11.9**：`ReadOptions::table_filter` 改为**指针**（调用方持有），`ReadOptions` 变成可平凡拷贝；摄入后的读路径裁剪因此更便宜。压缩 auto-skip 成为块表构建器的一等特性（`CompressionOptions::auto_skip`）。
- **11.10**：`IngestExternalFileArg::atomic_replace_range` 支持**部分重叠**区间（需 universal 压实 + 支持 range deletion 的表工厂，且区间改为半开 `[start, limit)`）；新增不可变选项 `external_table_config`，会写进 OPTIONS 并传给外部表工厂。
- **11.11**：外部表在开启 `allow_global_seqno` 后，可**跨多个层**摄入互相重叠的外部表（前提是压实已禁用）；同时 `BlockBasedTableOptions::checksum = kCRC32c` 支持把块与 trailer 的 CRC32C 从表构建器交给文件写入器，用于缓冲校验与在途写保护。
- **11.12**：删掉 `IngestExternalFileOptions::write_global_seqno` 及其 C/Java/`ldb` 接口、`TableProperties::external_sst_file_global_seqno_offset`。
- **11.13**：`track_options_file_number_in_manifest`（实验）让 `OPTIONS-*` 文件号记进 MANIFEST，checkpoint 不会误删仍在使用的选项文件。
- **11.14**：`SplitDB` / `DeleteSplitRanges` / `MergeDB`（`rocksdb/utilities/db_split_merge.h` + `db_split_merge` 工具）让「按 CF 的 key 区间拆库/并库」成为原生能力；`SstFileMetaData` 增加 `db_ownership_start_time` 与 `data_file_provenance`（`DataFileProvenance` 可解码），记录文件何时进入本库、以何方式（flush / compaction / ingestion / import）；`CompactRangeOptions::skip_missing_blob_files`（默认 false，仅用于离线修复）删除引用「已不在 Version 元数据里的外部 blob 文件」的值并本地重写 SST，FIFO 压实与传统 BlobDB 不支持。

## Pitfalls

- 同时设 `move_files` 与 `link_files`：直接报错（互斥）。
- `allow_global_seqno = false` 又摄入了重叠文件：失败，且用户往往误以为是「文件损坏」。
- `snapshot_consistency = false` 后仍用老快照做导出：数据比快照「新」，导出的视图不自洽。
- `ingest_behind` 用在「创建时没开 `cf_allow_ingest_behind`」的 CF 上：直接失败，且无法补救（只能重建 CF）。
- checkpoint 目录已存在：API 要求目录**不存在**，会自己创建。
- 拿 checkpoint 做「增量恢复」：每次都是全量，磁盘与时间都浪费。
- 局部 checkpoint 打开时没列全列族：打不开，报列族缺失。

## Links

- [RocksDB](/docs/CS/DB/RocksDB/RocksDB.md)
- [Versioning and Manifest](/docs/CS/DB/RocksDB/Versioning_And_Manifest.md)
- [Column Families](/docs/CS/DB/RocksDB/Column_Families.md)
- [Operations](/docs/CS/DB/RocksDB/Operations.md)
- [Snapshots and MVCC](/docs/CS/DB/RocksDB/Snapshots_And_MVCC.md)

## References

1. [Wiki: Ingesting External SST Files](https://github.com/facebook/rocksdb/wiki/Creating-and-Ingesting-SST-files)
2. [Wiki: Checkpoints](https://github.com/facebook/rocksdb/wiki/Checkpoints)
3. [Source: include/rocksdb/options.h（IngestExternalFileOptions）@ v11.14.0](https://github.com/facebook/rocksdb/blob/v11.14.0/include/rocksdb/options.h)
4. [Source: include/rocksdb/utilities/checkpoint.h @ v11.14.0](https://github.com/facebook/rocksdb/blob/v11.14.0/include/rocksdb/utilities/checkpoint.h)
5. [Source: db/external_sst_file_ingestion_job.h @ v11.14.0](https://github.com/facebook/rocksdb/blob/v11.14.0/db/external_sst_file_ingestion_job.h)
