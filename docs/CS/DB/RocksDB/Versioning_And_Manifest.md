> [!IMPORTANT]
> 本篇符号与默认值取 RocksDB v11.14.0（2026-12-02 发布）。

## Introduction

LSM 的元数据比数据更难维护：文件会不断新增、删除、搬层，而任何一次「搬动」都必须让读侧看到**一个自洽的文件集合**。RocksDB 用三件东西完成这件事：

- `VersionEdit`：一条**增量**，描述「加了哪些文件、删了哪些文件、列族怎么变」。
- `MANIFEST`：只追加的**账本文件**，按顺序记录所有 `VersionEdit`。
- `SuperVersion`：读侧持有的**不可变视图**，把 memtable、immutable memtable 与当前 `Version` 绑在一起。

一句话概括整套机制：**先记账，再换视图**。

![图 1. 版本账本的四个环节：读法——左到右是变更来源到 MANIFEST，第二行是从安装视图到清理旧文件](./img/rocksdb-version.svg)

## VersionEdit: The Delta

`VersionEdit` 是一个序列化的 tag-value 列表，每个 tag 对应一种变更。理解 tag 编号就能读懂 MANIFEST 的字节流：

| Tag | 值 | 含义 |
| :--- | :--- | :--- |
| `kComparator` | 1 | 比较器名（DB 级） |
| `kLogNumber` | 2 | 当前 WAL 编号 |
| `kNextFileNumber` | 3 | 下一个可用文件号 |
| `kLastSequence` | 4 | 已发布的最大序号 |
| `kDeletedFile` | 6 | 删除某层某个文件 |
| `kNewFile` / `kNewFile2` / `kNewFile3` / `kNewFile4` | 7 / 100 / 102 / **103** | 新增文件，四代格式，103 是最完整的一代 |
| `kPrevLogNumber` | 9 | 旧 WAL 编号（历史字段） |
| `kColumnFamily` | 200 | 当前编辑属于哪个列族 |
| `kColumnFamilyAdd` / `kColumnFamilyDrop` | 201 / 202 | 增删列族 |
| `kMaxColumnFamily` | 203 | 列族号上界 |
| `kInAtomicGroup` | 300 | 后面 N 条属于一个原子组 |
| `kBlobFileAddition` / `kBlobFileGarbage` | 400 / … | blob 文件新增与垃圾回收 |
| `kWalAddition` / `kWalDeletion` | … | WAL 文件的登记与作废 |
| `kFullHistoryTsLow` | … | 时间戳下界（时间戳 API） |

两个设计细节值得单独记：

- **前向兼容靠 `kTagSafeIgnoreMask`（`1 << 13`）**：未知 tag 如果带这个位，旧版本会**安全地跳过**它，而不是拒绝打开 DB。因此新增「纯附加信息」类 tag 时可以不给 DB 加格式版本。
- **原子组是恢复期的语义**：`kInAtomicGroup` 后面跟一个计数，表示「这 N 条要么全部生效，要么全不生效」。`atomic_flush = true` 时多个列族的 flush 就靠它保证「重启后不会只有一个列族多出一批数据」。

## MANIFEST: Append-Only Ledger

MANIFEST 是一个只追加的日志文件，命名 `MANIFEST-000123`；`CURRENT` 是一个一行的指针文件，内容是当前 MANIFEST 的文件名。

一次 flush 或压实结束时，后台线程会构造 `VersionEdit` 并调用 `LogAndApply`：

1. 把 edit 序列化后追加进 MANIFEST（`ManifestWriter` 负责写）。
2. 若产生新 MANIFEST（滚动），先写新文件、`fsync`，再原子地更新 `CURRENT`。
3. 在内存里把 edit 应用到 `VersionSet`，得到新的 `Version`。
4. 安装新的 `SuperVersion`，让新读请求看到新视图。

`LogAndApply` 是**串行提交**点：同一时刻只允许一个写者调用（内部有专门的互斥），因此 MANIFEST 的顺序就是全局的提交顺序。它允许在创建新文件这类慢操作期间**暂时释放 DB mutex**，但「追加 MANIFEST + 更新内存 Version」这一段必须独占。

### 什么时候滚动

`max_manifest_file_size` 默认 **1 GiB**，但它是「下限」而不是「固定值」：实际滚动阈值是

\[
\max(\text{max\_manifest\_file\_size},\ \text{est\_compacted\_manifest\_size} \times (1 + \text{max\_manifest\_space\_amp\_pct}/100))
\]

`max_manifest_space_amp_pct` 默认 **500**，即允许「压缩后体积的 6 倍」。这样设计的原因是：刚建库时 MANIFEST 增长极快，若严格按 1 GiB 滚，反复滚动本身就成了写放大；所以先让它长大，等「压缩后体积」这个估计值变得可信，再按放大比例控制。

滚动之所以必须存在：恢复时要**顺序重放**整个 MANIFEST，账本越长，启动越慢。旧 MANIFEST 不会被立即删除，`best-efforts` 恢复在遇到损坏时会尝试回退到更早的一份。

## Version: The Snapshot of Files

`Version` 是「某一时刻所有列族所有层的文件集合」，核心字段与行为：

- 每层一个文件列表；**L0 按文件号（即新旧）排序**，因为 L0 文件之间可能重叠，读时必须从新到旧全扫。
- L1+ 层内文件按 key 有序且不重叠，因此可以二分定位。
- 记录 `compaction_score`、`base_level`、每层总字节等，压实选择器据此决策。
- **引用计数**：任何持有 `Version*` 的读者都要 pin 它，最后一个引用释放时才允许删除它的文件。

`VersionSet` 是「所有 Version 的容器 + 当前指针」，同时维护全局的 `next_file_number`、`last_sequence`、`manifest_file_number` 等，这些值也通过 `VersionEdit` 持久化——所以「文件号」与「序号」的连续性本身就是账本的一部分。

## SuperVersion: What Readers See

`SuperVersion` 是读路径真正的入口，一个列族一个：

```text
SuperVersion = { mem, imm, current(Version*), mutable_cf_options }
```

它的价值在于**一次原子替换**：读线程既不能看到「新 memtable 已就位但旧 Version 已释放」这样的中间态，也不必为每次读加锁。实现方式是「引用计数 + 原子指针」——读者先 pin 当前 `SuperVersion`，用完再 unpin；安装新版本时生成新对象，旧对象等引用归零后回收。

`mutable_cf_options` 放进 `SuperVersion` 也是同一个道理：压实相关的动态选项（如 `target_file_size_base` 的自动调整）必须与「这一版文件集合」配对生效，否则读侧会用新阈值解释旧文件。

## Obsolete Files: The Other Half

账本只解决「哪些文件算数」，还要解决「哪些文件可以删」。判定依据是**当前所有 Version 的引用集合**：

- 不在任何 `Version` 里的 SST、blob 文件是 obsolete。
- 不属于当前或历史 WAL 集合的 WAL 是 obsolete（`kWalAddition`/`kWalDeletion` 让 WAL 生命周期也进账本）。
- 旧的 MANIFEST、过期的 `OPTIONS-*` 文件同理；11.13 起 `track_options_file_number_in_manifest` 让 OPTIONS 文件号也写进 MANIFEST，避免误删正在使用的选项快照。

清理动作（`PurgeObsoleteFiles`）在后台执行，默认**不阻塞**前台；`avoid_unnecessary_blocking_io = true`（默认）时会尽量把删除推迟到不敏感时刻，代价是磁盘空间回收略有延迟。

## Recovery: Replay the Ledger

打开 DB 时（细节见 [Recovery](/docs/CS/DB/RocksDB/Recovery.md)）：

1. 读 `CURRENT` 得到 MANIFEST 名。
2. 顺序重放 MANIFEST 里的 `VersionEdit`，重建每个列族的 `Version`。
3. 按 `kLogNumber` 找到 WAL，按 `wal_recovery_mode`（默认 `kPointInTimeRecovery`）重放到一致点。
4. 触发一次 flush，把重放出的 memtable 落成 L0 文件，并写一条新的 `VersionEdit` 关闭这一轮。

如果 MANIFEST 尾部被截断（崩溃时最后一条没写完），恢复会停在最后一条完整记录处——这正是「先记账再换视图」的意义：**账本最多落后一条未提交的变更，永远不会超前于数据**。

## 11.x 的变化

- **11.9**：`AbortCompactions`/`ResumeCompactions` 支持按列族中止压实，`VersionSet` 需要处理「部分文件已被搬动」的中间状态。
- **11.10**：`periodic_compaction_phase_recovery_percent` 让周期压实的进度可恢复，等价于把「压实进度」也变成可重放的账本信息。
- **11.12**：`creation_time` 语义改为 `oldest_ancestor_time`，文件元数据里多一列「血统时间」，随 `kNewFile4` 一起持久化。
- **11.13**：`track_options_file_number_in_manifest`（见上）；`max_bgerror_resume_count <= 0` 时 IO 错误升级为硬错误，恢复路径不再「无限重试」。
- **11.14**：`SplitDB`/`DeleteSplitRanges`/`MergeDB` 让「一个 DB 的账本」可以被拆分到多个 DB，`SstFileMetaData` 增加 `db_ownership_start_time` 与 `data_file_provenance` 记录文件归属来源。

## Pitfalls

- 手工编辑 `CURRENT` 或 MANIFEST：等于伪造账本，恢复必然失败；需要修复用 `ldb` 的 repair 而不是手改。
- 把 `max_manifest_file_size` 调到很小（如 1 MB）：滚动过于频繁，写放大与启动抖动都会上来。
- 认为 `atomic_flush` 只影响刷盘时机：它真正的语义是「多列族同一原子组」，恢复期才体现价值。
- 依赖 `Version` 指针而不 pin：文件可能在后台被删除，表现为「读到已删文件」或段错误。
- 把 `best-efforts` 恢复当常规恢复：它会**丢弃**无法解析的尾部并继续，可能静默丢掉最近的写入。

## Links

- [RocksDB](/docs/CS/DB/RocksDB/RocksDB.md)
- [Recovery](/docs/CS/DB/RocksDB/Recovery.md)
- [Column Families](/docs/CS/DB/RocksDB/Column_Families.md)
- [Compaction](/docs/CS/DB/RocksDB/Compaction.md)
- [Table Format](/docs/CS/DB/RocksDB/Table_Format.md)

## References

1. [Wiki: MANIFEST](https://github.com/facebook/rocksdb/wiki/MANIFEST)
2. [Wiki: Atomic Flush](https://github.com/facebook/rocksdb/wiki/Atomic-flush)
3. [Source: db/version_edit.h @ v11.14.0](https://github.com/facebook/rocksdb/blob/v11.14.0/db/version_edit.h)
4. [Source: db/version_set.cc @ v11.14.0](https://github.com/facebook/rocksdb/blob/v11.14.0/db/version_set.cc)
5. [Source: db/version_set.h @ v11.14.0](https://github.com/facebook/rocksdb/blob/v11.14.0/db/version_set.h)
