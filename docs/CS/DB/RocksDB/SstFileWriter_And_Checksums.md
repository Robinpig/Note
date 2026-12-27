> [!IMPORTANT]
> 本篇符号与默认值取 RocksDB v11.14.0（2026-12-02 发布）。

## Introduction

`SstFileWriter` 是「在库外造一个合法的 SST」的唯一官方途径。它写出的**每个 key 序号都是 0**——这不是缺陷，而是设计前提：序号要等摄入时由库统一赋值（`allow_global_seqno`），否则外部文件的时间线无从对齐。

它同时也是理解 MANIFEST 里 `file_checksum` 从哪来的地方：**校验和不是文件格式的一部分，而是写入方算出来、由账本记住的一份声明**。

![图 1. 外部 SST 的生成侧与校验和：读法——左边是写入流水与约束，中间是产出物字段，右侧是校验和从工厂到 MANIFEST 的合流](./img/rocksdb-sst-writer.svg)

## Writing

构造与生命周期：

```text
SstFileWriter(env_options, options,
              ColumnFamilyHandle* cf = nullptr,
              bool invalidate_page_cache = true,
              Env::IOPriority io_priority = IO_TOTAL)
  -> Open(path, Temperature::kUnknown)
  -> Put / Put(ts) / PutEntity / Merge / Delete / DeleteRange
  -> Finish(&ExternalSstFileInfo)
```

三个参数各有目的：

- **`cf`**：告诉写入方「这份文件将来进哪个列族」，用于校验比较器与表工厂是否匹配；传 nullptr 表示不确定。
- **`invalidate_page_cache`**：每写 1 MB 就给 OS 一个「这页不用留」的提示，避免大批量生成时把页缓存挤掉。
- **`io_priority`**：小于 `IO_TOTAL` 时，写入会计入 `RateLimiter`。

### 写入约束

- **key 必须严格递增**（按比较器序）。写错顺序只能重新生成文件，没有「排序后补救」的接口。
- 非时间戳重载要求**比较器不感知 timestamp**；带 timestamp 的重载要求 timestamp 长度与比较器期望一致。
- `DeleteRange` 可与点键**任意顺序**交织，且**不删同文件内的点键**——它只是写一条区间墓碑。
- **非线程安全**：一个 writer 只能一个线程用；并行生成要每线程一个 writer、每文件一个路径。
- 序号恒为 0，所以同一个文件里不可能出现「同一 key 的两个版本」。

### 两个特殊模式

| 模式 | 说明 |
| :--- | :--- |
| `OpenWithEmbeddedBlobs(path, opts, temp)` | 实验：把 ≥ 2 KB（`min_blob_size = 2048`）的 value 以内嵌 blob 形式写进**同一文件**的头部区段，表项里存 same-file `BlobIndex`。要求 `format_version ≥ 7`，产物需 RocksDB ≥ 11.6.0 才能读；`compression_type` / `compression_options` 目前是占位、未实现 |
| 带 timestamp 的 `Put` / `Delete` | `persist_user_defined_timestamps = false` 时只接受最小 timestamp，且不落盘 |

注意 `OpenWithEmbeddedBlobs` 的定位：它**不提供**标准 blob 那种「压实搬 key 不搬 value」的写放大收益，只是「小文件里也想让大 value 脱离数据块」的折中。

## Finish and Info

`Finish(&info)` 会做三件事：关闭文件、把 footer / 索引 / 过滤器落盘、填充 `ExternalSstFileInfo`。

```text
ExternalSstFileInfo {
  file_path, smallest_key, largest_key,
  smallest_range_del_key, largest_range_del_key,
  file_checksum, file_checksum_func_name,
  sequence_number(=0), file_size, num_entries,
  num_range_del_entries, version,
  prepared_file_info   // 可直接喂给 IngestExternalFileArg::file_infos
}
```

`prepared_file_info` 是最容易被忽略的优化：把它传给摄入接口后，RocksDB **不必重新打开文件、重新扫描 key 范围**，因为生成方已经知道这些信息。

两个边界：

- **`target_file_size_base` 不会切分 `SstFileWriter` 的输出**：一个 writer 一个文件，想控制大小只能自己分批。
- **trie 索引在 `offset`/`size` 超过 `UINT32_MAX` 时会让 `Finish()` 失败**（11.14 起显式返回 `NotSupported`）——不是「文件大于 4 GiB 就失败」，而是「单个块的偏移/长度超限」，但实践上意味着大文件要提前关掉 trie 索引或改 `kStandardOnly`。

## File-Level Checksums

块级校验和（`checksum` 选项，默认 XXH3）保护的是**块内容**；整文件校验和保护的是**整个文件**，两者独立。整文件校验和由工厂产生：

```text
FileChecksumGenFactory::CreateFileChecksumGenerator(context)
  -> FileChecksumGenerator::Update(data, n) / Finalize() / GetChecksum() / Name()
```

四个必须记住的事实：

- **默认 `file_checksum_gen_factory = nullptr`，也就是不产生整文件校验和。** 没配工厂，MANIFEST 里就没有这份声明，`verify_file_checksum` 也只能退化成「比对函数名」。
- 标准实现是 `FileChecksumGenCrc32c`，函数名常量 `FileChecksumCrc32c`。
- 三种「没有值」的状态要分清：`Unknown`（写的时候没配工厂）、`Unavailable`（打开时根本没有元数据可传）、空串（未知校验和）。
- 每次创建 SST 新建一个 generator，所以生成器**不必线程安全**；`FileChecksumList` 用于承载「一堆文件的校验和」，由 `DB::GetLiveFilesChecksumInfo()` 一次取出。

### 与摄入的接口

`IngestExternalFileOptions` 的两个校验开关配合使用：

| 开关 | 默认 | 作用 |
| :--- | :--- | :--- |
| `verify_file_checksum` | true | true：摄入时**现算**文件校验和，比对函数名与值，不符则失败；相符则写入 MANIFEST。false：只比对函数名，信任外部给的值并直接记进 MANIFEST；文件没带校验信息时才自己算 |
| `verify_checksums_before_ingest` | false | 逐**块**校验，需要把文件读一遍（`verify_checksums_readahead_size` 控制预读），代价明显 |

所以「用 `SstFileWriter` 生成 + 带校验和 → 摄入」是一条完整链路：生成侧算、账本记、后续每次打开与备份都能比对。而「手搓一个 SST 但没带校验和」的后果是：一旦配了工厂，摄入时会替它算一份；没配工厂，这份文件就永久没有整文件校验和。

## 11.x 的变化

- **11.9**：`SstFileWriter` 的创建原因记为 `kSstFileWriter`（不再是 `kMisc`），自定义过滤器/压缩策略能据此区分「外部文件」与「库内 flush」。
- **11.10**：`AtomicReplaceRange` 支持部分重叠（需 universal 压实 + 支持 range deletion 的表工厂），区间改为半开 `[start, limit)`。
- **11.11**：`checksum = kCRC32c` 时，块与 trailer 的 CRC32C 可由表构建器交给文件写入器，用于缓冲校验与在途写保护。
- **11.12**：移除 `write_global_seqno` 与 `TableProperties::external_sst_file_global_seqno_offset`；老文件若改过 global seqno 但没更新 properties 校验和，仍然可读。
- **11.14**：① `Finish()` 在 trie 索引偏移超 `UINT32_MAX` 时显式失败；② `SstFileWriter` 写出的文件**现在会记录创建时间**（此前会推迟 periodic compaction 与 TTL 判定）；③ 摄入/导入的文件**保留文件自带的最早创建时间（不超过当前时间）**，于是「导入三年前的历史数据」会立刻接近 TTL/周期压实阈值——这正是新增 `reject_too_old_file` 的动机；④ FIFO TTL 现在能删掉摄入的 `SstFileWriter` 文件（此前它会挡住自己与所有更新文件的过期删除）。

## Pitfalls

- 写乱序 key：`Put()` 直接返回错误，文件已写部分作废。
- 忘了 `Finish()`：文件缺少 footer，摄入时报损坏。
- 拿「文件大小」当唯一约束：trie 索引的失败条件是**偏移/长度**超 4 GiB，不是文件大小。
- 认为 `DeleteRange` 能删同文件的点键：不能，它只写墓碑。
- 多线程共用一个 writer：非线程安全，行为未定义。
- 配了工厂却用 `verify_file_checksum = false`：只比函数名，等于「信任外部值」。
- 导入很老的数据却不设 `reject_too_old_file`：库一进来就被判定「该过期」，随后的 TTL 删除会让人措手不及。

## Links

- [RocksDB](/docs/CS/DB/RocksDB/RocksDB.md)
- [Ingest and Checkpoint](/docs/CS/DB/RocksDB/Ingest_And_Checkpoint.md)
- [Table Format](/docs/CS/DB/RocksDB/Table_Format.md)
- [Backup Engine](/docs/CS/DB/RocksDB/Backup_Engine.md)
- [Versioning and Manifest](/docs/CS/DB/RocksDB/Versioning_And_Manifest.md)

## References

1. [Wiki: Creating and Ingesting SST files](https://github.com/facebook/rocksdb/wiki/Creating-and-Ingesting-SST-files)
2. [Source: include/rocksdb/sst_file_writer.h @ v11.14.0](https://github.com/facebook/rocksdb/blob/v11.14.0/include/rocksdb/sst_file_writer.h)
3. [Source: include/rocksdb/file_checksum.h @ v11.14.0](https://github.com/facebook/rocksdb/blob/v11.14.0/include/rocksdb/file_checksum.h)
4. [Source: include/rocksdb/options.h（IngestExternalFileOptions）@ v11.14.0](https://github.com/facebook/rocksdb/blob/v11.14.0/include/rocksdb/options.h)
5. [Source: include/rocksdb/db.h（GetLiveFilesChecksumInfo）@ v11.14.0](https://github.com/facebook/rocksdb/blob/v11.14.0/include/rocksdb/db.h)
