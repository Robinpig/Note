> [!IMPORTANT]
> 本篇与整棵子树的符号、默认值均取 RocksDB v11.14.0（2026-12-02 发布）。

## Introduction

RocksDB 是一个**嵌入式的 LSM 键值存储库**：以静态/动态库的形式链接进宿主进程，没有独立服务进程、没有网络协议，调用方直接拿到 `DB*` 指针。它由 Facebook 在 Google [LevelDB](/docs/CS/DB/LevelDB/LevelDB.md) 的代码骨架上重写而来——保留了 LSM-tree 的形态与「`Version`/`VersionEdit`/`MANIFEST`」这套账本，但把 LevelDB 刻意写死的每一处都做成了可配置项。现实中的宿主包括 MyRocks（MySQL 的存储引擎）、TiKV、Pika、Kafka Streams、Ceph BlueStore 的元数据层，共同诉求是**写多、跑在本地 SSD、要可控的尾延迟而不是花哨的查询能力**。

理解它只需要先抓住一条因果链：**LSM 用「顺序写」换掉了「随机写」，代价是把混乱推给了读和空间**。同一份数据被反复重写叫写放大，一次点查要碰多个文件叫读放大，旧版本与删除标记迟迟不清叫空间放大。RocksDB 的全部参数，本质上都是在三根轴之间选边——它把 LevelDB 的「一层不变的策略」拆成了三组独立旋钮。

第二件必须先知道的事是**默认值漂移得极快**。本子树写的每个数字都对应 v11.14.0 的头文件：`checksum` 的默认已是 **XXH3**（不是旧文里的 CRC32C）、`block_cache` 为空时内部建的是 **32 MB 的 AutoHCC**（不是 LRU）、`filter_policy` 默认 **`nullptr`（默认不建 Bloom）**、`format_version` 默认仍是 **7**（8 是可选项）、`level_compaction_dynamic_level_bytes` 默认 **true**。凭印象写 RocksDB 几乎一定会写错。

读这棵子树的方式：先在本页建立五层账本与三条链路，再按「写入 / 读出 / 压实」三册进入机制，最后用表格式、事务、键值分离、恢复与运维五册补齐边界。

## Version Baseline

| 项 | 取值 | 说明 |
| :--- | :--- | :--- |
| 基线版本 | **v11.14.0** | 2026-12-02 发布（`HISTORY.md` 记 11/05/2026，含发布前收尾提交） |
| 上一分支 | v11.13.2 / v11.13.0 | 11.13 引入 MANIFEST 跟踪 OPTIONS 文件号、错误恢复语义收紧 |
| 大版本节奏 | 11.x 约每 2 周一个 minor | 11.14 新增 `SplitDB`/`MergeDB`、live tuning、快照分片 |
| 取证方式 | 官方 release tag 的 `include/rocksdb/*.h` 与 `db/` 核心源 | 每个默认值都能在对应头文件里直接看到 |

## Mental Model

把 RocksDB 想成**五层账本**：越往下越接近磁盘，越往上越接近调用方；每一层只回答一个问题。

| 层 | 回答的问题 | 关键结构 | 这一层坏掉的后果 |
| :--- | :--- | :--- | :--- |
| 接口层 | 调用方看到什么 | `DB`、`ColumnFamilyHandle`、`WriteBatch`/`WriteBatchWithIndex`、`ReadOptions`/`WriteOptions`、`Snapshot` | 语义错用（如 `disableWAL` 配备份） |
| 一致性与序号 | 谁可见、谁能活下来 | `SequenceNumber`、`LastPublishedSequence`、`SnapshotList`、WAL | 读到未提交数据、恢复出洞 |
| 内存层 | 可丢的那部分 | Active/Immutable MemTable、MergeOperand、`WriteBufferManager` | 写停顿、内存超限 |
| 版本层 | 文件集合的账 | `VersionSet`、`Version`/`VersionEdit`、`MANIFEST`+`CURRENT`、`SuperVersion` | 元数据损坏、文件无法归属 |
| 文件与设备层 | 磁盘上真正的东西 | SST（BlockBased）、Blob files、WAL `.log`/`archive/`、`OPTIONS-*`、`Env` | IO 错误、空间放大 |

![图 1. 五层账本：读法——自上而下是「语义 → 可见性 → 缓存 → 账本 → 文件」，每层只解决一个问题，故障也沿这条线归因](./img/rocksdb-mental-model.svg)

这五层的边界不是抽象的：调用方只拿 `SuperVersion` 与序号，永远不直接碰文件；`VersionSet` 是文件集合的唯一记账者；`Env` 是唯一碰设备的抽象（限速、direct IO、mmap 都挂在这里）。

## 进程内的角色与所有权

一个 RocksDB 实例里有明确的「谁持有锁、谁只读视图、谁在后台干活」的分工：

| 角色 | 归属 | 职责 | 关键性质 |
| :--- | :--- | :--- | :--- |
| `WriteThread` | 每 DB | writer 排队、把并发写并成 batch group | leader 代表全组写一次 WAL |
| `WriteController` | 每 DB（跨 CF 共享） | 计算 delay/stop 的令牌与速率 | **判定按 CF，限速全实例生效** |
| `MemTableList` | 每 CF | imm 队列、flush 请求 | 积压到 `max_write_buffer_number` 即停写 |
| `VersionSet` | 每 DB | 应用 `VersionEdit`、写 MANIFEST、安装新版本 | `LogAndApply` 必须串行 |
| `SuperVersion` | 每 CF，多次发布 | `{mem, imm, current, mutable_cf_options}` 的原子视图 | 读侧靠它免锁 |
| `TableCache` + `BlockCache` | 每 DB | SST 句柄与块缓存 | 默认缓存实现是 AutoHCC |

![图 2. 角色与所有权：读法——左侧调用线程只做三件小事，中间是唯一被共享的状态，右侧后台线程把内存换成文件](./img/rocksdb-roles.svg)

## 三条链路

RocksDB 的所有行为都能落到三条链路上，它们共享同一份「序号 + 文件集合」：

- **写**：`PreprocessWrite`（限速、切 WAL、排 flush）→ 组提交 → 一次性写 WAL → 插 memtable → 发布序号。详见 [Write_Path](/docs/CS/DB/RocksDB/Write_Path.md)。
- **读**：pin `SuperVersion` → Active → Immutable → SST（L0 全扫、Ln 二分）→ 快照可见性 + merge 求值。详见 [Read_Path](/docs/CS/DB/RocksDB/Read_Path.md)。
- **压实**：按分数/字节/时间触发 → 按优先序挑文件 → 归并重写（可 trivial move、可并行）→ `VersionEdit` 落 MANIFEST → 安装新 `SuperVersion`。详见 [Compaction](/docs/CS/DB/RocksDB/Compaction.md)。

![图 3. 三条链路：读法——写只追加、读只观察、压实只改账本；三者的交点就是「序号」与「文件集合」](./img/rocksdb-three-paths.svg)

## 子册导读

| 册 | 主题 | 什么时候读 |
| :--- | :--- | :--- |
| [Write_Path](/docs/CS/DB/RocksDB/Write_Path.md) | 组提交、WAL、memtable、写停顿六级判定 | 写入延迟毛刺、`Incomplete("Write stall")` |
| [Concurrency](/docs/CS/DB/RocksDB/Concurrency.md) | 四种写队列模式、并发插 memtable、限速与停顿 | 多线程写吞吐上不去、想开 `unordered_write` |
| [MemTable](/docs/CS/DB/RocksDB/MemTable.md) | arena 与三种 Rep、immutable 队列、flush 选谁 | 想懂 memtable 停写、多 CF flush 不公 |
| [SkipList_Internals](/docs/CS/DB/RocksDB/SkipList_Internals.md) | InlineSkipList 内存布局、高度分布、Splice 复用、CAS 并发插入 | memtable 内存占用偏高、并发写退化、seek 偏慢 |
| [Hash_MemTable](/docs/CS/DB/RocksDB/Hash_MemTable.md) | 哈希 rep 三种结构、HashLinkList 四态桶、能力矩阵与全量迭代的真实成本 | 键有稳定前缀、想省比较、怀疑桶偏斜 |
| [WriteBufferManager](/docs/CS/DB/RocksDB/WriteBufferManager.md) | 共享预算、两个计数器、三种刷盘策略与跨库协调 | 多列族多库内存失控、停写原因不明 |
| [WriteBatch](/docs/CS/DB/RocksDB/WriteBatch.md) | `rep_` 字节布局、savepoint、WBWI 索引 | 自造批量写、想懂组提交搬的是什么 |
| [Iterators](/docs/CS/DB/RocksDB/Iterators.md) | 归并与折叠两层、四道边界、预读与异步、墓碑转换 | 扫描慢、前缀 seek 结果不对、长扫抖动 |
| [Read_Path](/docs/CS/DB/RocksDB/Read_Path.md) | 查找顺序、Bloom/索引、迭代器与快照、MergeOperator | 点查慢、`internal_key_skipped_count` 高 |
| [Merge_Operator](/docs/CS/DB/RocksDB/Merge_Operator.md) | 读时折叠、合并契约、链长治理 | 计数/累加类写放大、读一次要折叠几十个 operand |
| [Snapshots_And_MVCC](/docs/CS/DB/RocksDB/Snapshots_And_MVCC.md) | 序号即快照、16 片快照列表、与压实/事务的关系 | 快照泄漏导致磁盘涨、想懂可见性判定 |
| [User_Defined_Timestamps](/docs/CS/DB/RocksDB/User_Defined_Timestamps.md) | 时间戳进 key、两个 Slice 指针、持久化与 `full_history_ts_low` | 自管多版本历史、要按时间戳读旧版 |
| [Compaction](/docs/CS/DB/RocksDB/Compaction.md) | 打分与挑文件、三种风格、subcompaction、底部重压缩 | 写放大高、磁盘涨、后台跑不完 |
| [Compaction_Picker](/docs/CS/DB/RocksDB/Compaction_Picker.md) | 层级分数、七档原因阶梯、四种选文件策略与 trivial move | 该压的不压、写放大忽高忽低 |
| [Compaction_Job](/docs/CS/DB/RocksDB/Compaction_Job.md) | 五段执行、锚点切分、输出封口八条判据、收尾校验 | 子压实负载倾斜、输出碎成一片、记录数对不上 |
| [CompactionIterator](/docs/CS/DB/RocksDB/CompactionIterator.md) | 单键折叠流水：快照可见性、删除与单删契约、merge 结算、过滤器时序 | 墓碑该丢没丢、单删删错、快照读到新值 |
| [Compaction_Filter_And_TTL](/docs/CS/DB/RocksDB/Compaction_Filter_And_TTL.md) | 建表期逐条裁决、两种合并顺序、`DBWithTTL` 值尾时间戳 | 想「不打墓碑就删」、按时间过期 |
| [Versioning_And_Manifest](/docs/CS/DB/RocksDB/Versioning_And_Manifest.md) | VersionEdit tag、MANIFEST 滚动、SuperVersion 与 obsolete 文件 | 启动变慢、想读懂 MANIFEST / CURRENT |
| [Obsolete_Files](/docs/CS/DB/RocksDB/Obsolete_Files.md) | 两阶段清理、文件号三道保护线、DeleteScheduler 限速 | 磁盘只涨不降、备份期间文件被删 |
| [Table_Format](/docs/CS/DB/RocksDB/Table_Format.md) | BlockBased 布局、format_version、索引/过滤器/压缩 | 想懂「一次读到底读了几块」 |
| [Compression](/docs/CS/DB/RocksDB/Compression.md) | 算法菜单、按层映射、字典与并行压缩、逐块阈值与 AutoSkip | 压缩率不及预期、压实时 CPU 打满 |
| [Filter_And_Prefix](/docs/CS/DB/RocksDB/Filter_And_Prefix.md) | Bloom 与 Ribbon 的取舍、分区过滤器、前缀 seek 三条件 | 配了过滤器不加速、前缀 seek 结果不对 |
| [Table_Properties](/docs/CS/DB/RocksDB/Table_Properties.md) | 三类来源、四组字段、收集器链与读侧跳表 | 想按属性跳表、自定义收集器 |
| [Env_And_FileSystem](/docs/CS/DB/RocksDB/Env_And_FileSystem.md) | `IOOptions` 交接面、四个直连 IO 开关、异步读三代接口 | 想换文件系统、调直连 IO 或异步读 |
| [WideColumn](/docs/CS/DB/RocksDB/WideColumn.md) | 实体的 V1/V2 序列化、零拷贝读、列名约束 | 单 key 多属性、想用 PutEntity/GetEntity |
| [Cache](/docs/CS/DB/RocksDB/Cache.md) | AutoHCC 与 LRU、charge 与淘汰语义、二级缓存 | 命中率上不去、缓存占用超预算 |
| [Statistics](/docs/CS/DB/RocksDB/Statistics.md) | Ticker / Histogram / PerfContext 三层观测与两个档位 | 指标全 0、要定位单次慢请求 |
| [Listeners_And_Events](/docs/CS/DB/RocksDB/Listeners_And_Events.md) | 事件回调时序、文件 IO 载荷、错误与停顿入口 | 要落审计日志、查「哪次压实慢」 |
| [Column_Families](/docs/CS/DB/RocksDB/Column_Families.md) | 列族与共享 WAL、atomic flush、内存预算 | 多租户单实例、flush 卡住 |
| [Column_Family_Options](/docs/CS/DB/RocksDB/Column_Family_Options.md) | 四层作用域、67 个可变字段、SetOptions 五步与待安装标记 | 改了参数没生效、想批量改多列族 |
| [Transactions](/docs/CS/DB/RocksDB/Transactions.md) | 三种 write policy、锁与死锁、WBWI | 需要多 key 原子性与冲突检测 |
| [BlobDB](/docs/CS/DB/RocksDB/BlobDB.md) | 键值分离、blob 文件与 GC | 大 value、更新频繁、SST 膨胀 |
| [Blob_GC](/docs/CS/DB/RocksDB/Blob_GC.md) | 三本账（元数据/流入流出/强制名单）、默认值组合与搬家成本 | 开了 BlobDB 空间不降、GC 该跑不跑 |
| [Recovery](/docs/CS/DB/RocksDB/Recovery.md) | `DB::Open` 恢复、WAL 生命周期、RepairDB | 掉电、误删文件、日志堆积 |
| [DB_Open](/docs/CS/DB/RocksDB/DB_Open.md) | 五阶段、号修正、收尾七步与开库成本模型 | 开库慢、开完就卡、OPTIONS 写不下 |
| [RateLimiter_And_SstFileManager](/docs/CS/DB/RocksDB/RateLimiter_And_SstFileManager.md) | 令牌桶限速、空间配额、删除节流 | 后台 IO 抢带宽、盘快满、删除拖垮前台 |
| [SstFileWriter_And_Checksums](/docs/CS/DB/RocksDB/SstFileWriter_And_Checksums.md) | 外部 SST 生成、整文件校验和链路 | 自造 SST、摄入校验失败 |
| [Ingest_And_Checkpoint](/docs/CS/DB/RocksDB/Ingest_And_Checkpoint.md) | 外部 SST 摄入流水、checkpoint 与局部导出 | 批量导入、历史回填、快速克隆库 |
| [Secondary_Instance](/docs/CS/DB/RocksDB/Secondary_Instance.md) | 只读跟随视图、追赶、文件共存的三类坑 | 读扩展、从二级做备份 |
| [Backup_Engine](/docs/CS/DB/RocksDB/Backup_Engine.md) | 增量备份链、共享命名、恢复三档 | 定期备份、异地恢复、备份占空间 |
| [Operations](/docs/CS/DB/RocksDB/Operations.md) | Checkpoint、BackupEngine、远端压实、工具 | 备份恢复、灰度升级、容量规划 |
| [Live_Tuning](/docs/CS/DB/RocksDB/Live_Tuning.md) | 基线-轨迹-建议-校验-观察五步、Wilson 下界与回滚语义 | 想在跑着的库上试参数并随时退回 |

## Comparison

同样是嵌入式 LSM 引擎，接口与取舍差别很大：

| 维度 | **RocksDB v11.14** | LevelDB | Pebble（Go） | Badger（Go） | LMDB |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 结构 | LSM，可配置 leveled/universal/FIFO | 固定 leveled | LSM，RocksDB 兼容的格式 | LSM + value log（键值分离） | B+tree，mmap |
| 并发写 | 多线程 + 组提交 | 单写者 | 多线程 | 多线程 | 单写者 |
| 事务 | `TransactionDB` 悲观/乐观、三种 policy | 仅原子 batch | 原子 batch | 事务（SSI） | 单写事务 |
| 列族 | 有（共享一份 WAL） | 无 | 有 | 无（用 prefix） | 有（子库） |
| 压缩 | LZ4/ZSTD/Snappy/自定义 + 分层策略 | Snappy | 同 RocksDB 格式 | ZSTD/Snappy | 无 |
| 读放大控制 | Bloom/Ribbon、分区索引、块缓存 | 整表 filter | 同左 | 键值分离降低搬移 | 无 LSM 读放大 |
| 典型宿主 | MyRocks、TiKV、Pika、Kafka Streams | 早期 Chrome、历史系统 | CockroachDB | Dgraph | 大量只读快照场景 |

一句话概括取舍：**LevelDB 用「什么都不给你选」换简单，RocksDB 用「什么都可以调」换性能上限与运维复杂度；Pebble/Badger 是在 Go 生态里对同一权衡的再实现**。

## Facts

1. 内部键 = `user_key + (sequence << 8 | ValueType)`，`kMaxSequenceNumber = (1 << 56) - 1`；同一 user key 下序号大的排在前面，所以「取最新版本」退化成一次顺序读。
2. `ValueType` 实测取值：`kTypeDeletion=0x0`、`kTypeValue=0x1`、`kTypeMerge=0x2`、`kTypeSingleDeletion=0x7`、`kTypeRangeDeletion=0xF`（只进 meta block）、`kTypeBlobIndex=0x11`、`kTypeWideColumnEntity=0x16`、`kTypeValuePreferredSeqno=0x18`。
3. `write_buffer_size = 64 MB`、`max_write_buffer_number = 2`、`level0_file_num_compaction_trigger = 4`、`level0_slowdown_writes_trigger = 20`、`level0_stop_writes_trigger = 36`。
4. `soft_pending_compaction_bytes_limit = 64 GiB`、`hard_pending_compaction_bytes_limit = 256 GiB`；两者都以「自动压实开启」为前提。
5. 停写判定顺序是**固定**的：memtable 停 → L0 停 → 待压实字节停 → memtable 延迟（要求 `max_write_buffer_number > 3`）→ L0 延迟 → 软阈值延迟，先命中先生效。
6. `num_levels = 7`、`target_file_size_base = 64 MB`、`max_bytes_for_level_base = 256 MB`、`max_bytes_for_level_multiplier = 10`、`level_compaction_dynamic_level_bytes = true`。
7. `compaction_pri` 默认 `kMinOverlappingRatio`：挑与下一层重叠最小的文件，直接压低写放大；另有 `kRoundRobin` 等策略。
8. `max_background_jobs = 2`、`max_subcompactions = 1`；`max_background_compactions` 与 `max_background_flushes` **已废弃**。
9. SST 默认 `checksum = kXXH3`（可换 CRC32c/xxHash/xxHash64）、`block_size = 4 KiB`、`block_restart_interval = 16`、`metadata_block_size = 4 KiB`、`format_version = 7`。
10. `block_cache = nullptr` 时内部建 **32 MB AutoHCC**（正好一个 shard）；`filter_policy = nullptr` 即默认无 Bloom；`index_type` 默认二分，分区索引需要 `kTwoLevelIndexSearch` + `partition_filters` 同时开。
11. `format_version = 8` 是**可选**特性：`optimize_key_common_prefix` 让每个块只存一次公共前缀；11.14 修掉了 11.10–11.13 写入的反向字节序比较器损坏问题。
12. 一个 DB 只有**一份 WAL**，所有列族共享；只有当每个 CF 都 flush 过、且日志记录全部落盘，这份 WAL 才可删。
13. 组提交的单组上限 `max_write_batch_group_size_bytes = 1 MB`（`1 << 20`）。
14. `ttl` 与 `periodic_compaction_seconds` 默认是哨兵值 `0xfffffffffffffffe`，解析为 **30 天**；**设 0 才是关闭**。
15. BlobDB 默认关闭；`min_blob_size = 0`（开了就全分离）、`blob_file_size = 256 MB`、`blob_compression_type = kNoCompression`、GC `age_cutoff = 0.25`。
16. 事务默认 `TxnDBWritePolicy::WRITE_COMMITTED`；锁表按 key hash 分 `num_stripes = 16` 条，`transaction_lock_timeout` 与 `default_lock_timeout` 均为 1000 ms。
17. 11.9 起 `TransactionLogIterator` 更名为 `WalIterator`（头文件 `wal_iterator.h`）；`CreateAutoSkipCompressionManager()` 删除，改由 `CompressionOptions::auto_skip` 承担。
18. 11.13 起 `max_bgerror_resume_count <= 0` 时，压实/flush 的可重试 IO 错误直接升级为**硬后台错误**，必须 `DB::Resume()` 才继续。
19. 11.14 起主库上的 `GetSnapshot()`/`ReleaseSnapshot()` 在常见路径上**不再抢 DB mutex**：快照列表拆成 16 个 per-CPU shard。
20. 11.14 新增 `SplitDB`/`MergeDB`/`DeleteSplitRanges` 与 `db_split_merge` 工具、实验性 live tuning（`StartLiveTuneCycle`），以及 `CompactionFilter::GetMergeOrder`。
21. `RateLimiter` 默认 `refill_period_us = 100 ms`、`fairness = 10`、`mode = kWritesOnly`、`auto_tuned = false`；`Request()` 是**阻塞等 token**而不是失败；限速只作用于 flush 与压实，**WAL 写不受限**。
22. `SstFileManager` 默认 `max_trash_db_ratio = 0.25`、`bytes_max_delete_chunk = 64 MB`；它跟踪 SST 与 blob 体积、**不跟踪 WAL**，但控制 WAL 删除速率；`max_allowed_space` 是软上限（超限表现为写被阻塞）。
23. `Checkpoint` 的 `use_link_file_when_available` 默认 true、`log_size_for_flush = 0` 表示**总是 flush**（2PC 必 flush）；二级实例推荐 `max_open_files = -1`，且该保护仅在 `open_files_async = false`（11.1 新增，默认 false）时成立。
24. `WriteBatch::rep_` = `sequence:fixed64` + `count:fixed32` + `record[count]`，字符串一律 `varint32` 长度前缀；带列族的记录自带 `varint32 cf_id`，所以一个 batch 能原子写多个 CF。
25. `arena_block_size` 默认 0 → 取 `write_buffer_size / 10` 向上取整到 4 KB 且不超过 1 MB；合法区间 `[4 KB, 2 GB]`，需按 CPU 字长对齐。
26. `BackupEngineOptions` 默认 `share_table_files=true`、`share_files_with_checksum=true`、`sync=true`、`backup_log_files=true`、`max_background_operations=1`；共享文件默认命名 `kUseDbSessionId \| kFlagIncludeFileSize`。
27. `SstFileWriter` 写出的 key 序号恒为 0；`file_checksum_gen_factory` 默认 nullptr 即**不产生整文件校验和**，标准实现名 `FileChecksumCrc32c`。
28. `MergingIterator` **不去重**（同一键在 K 个子迭代器里就吐 K 次），去重由 `DBIter` 完成；`min_tombstones_for_range_conversion` 的读路径区间墓碑转换只对 `kReadAllTier` 生效。
29. `use_direct_io_for_compaction_reads`（11.5 引入，默认 false）只让压实输入走 O_DIRECT；与 `allow_mmap_reads` 同开会被 `DB::Open` 拒绝，不支持 O_DIRECT 的文件系统在 Open 阶段拿 MANIFEST 探测即失败。
30. `persist_user_defined_timestamps` 默认 true；设 false 时 SST 不存时间戳但 WAL 仍存，且与 `atomic_flush`、`allow_concurrent_memtable_write` 不兼容。
31. `CompactionFilter::GetMergeOrder()` 默认 `kFilterBeforeMerge`；`kMergeBeforeFilter` 与用户定义时间戳、WritePrepared/WriteUnprepared、stacked BlobDB 互斥，Open 时直接拒绝。
32. 废弃文件清理分两阶段：`FindObsoleteFiles` 持锁算差集、`PurgeObsoleteFiles` 不持锁删除；`delete_obsolete_files_period_micros` 默认 **6 小时**，Find 跑过就必须配对一次 Purge。
33. `OnTableFileCreated` 的载荷含 `file_size`、整份 `table_properties`、`status`、`file_checksum` 与 `file_checksum_func_name`；文件 IO 回调默认关闭，需 `ShouldBeNotifiedOnFileIO()` 返回 true。
34. `TableProperties` 的 `orig_file_number`（0 为未知）+ `db_session_id` 才唯一确定一个文件；`key_largest_seqno` / `key_smallest_seqno` 用 `UINT64_MAX` 作哨兵。
35. 「能动态改」的权威清单是结构体本身：`MutableCFOptions` 67 个字段、`MutableDBOptions` 28 个字段；新值先写进内存并置 `options_install_pending_`，下一次 SuperVersion 安装才对外可见。
36. `WriteBufferManager::ShouldFlush()` 两条阈值：活跃量超预算的 **7/8**，或总量超预算且活跃量仍过半；跨库协调的周期是 **20 ms**、同时在途的刷盘下发上限 **4** 个。
37. live tuning 的默认闸门：`max_changes = 3`、`max_step_ratio = 2`、`min_confidence = 0.8`、`max_validation_windows = 20`，默认约束只针对 `stall_micros`（不许任何增长）。
38. 层级分数以 1.0 为阈值，超出后再乘 **10**；动态层级下 L1+ 的分母会加上游即将压下的字节，空层排空优先级是 `10×(1.001+0.001×深度)`。
39. 挑选按七档原因阶梯（分数 → 标记文件 → 最底层墓碑 → TTL → periodic → 强制 blob GC → 读放大），跳过 L0 后禁止再从 base 往下压；trivial move 单次最多连搬 **4** 个文件。
40. 开库收尾顺序即语义：`TrackExistingDataFiles` 必须早于 `DeleteObsoleteFiles`（否则配额与删除限速失效），`ReserveDiskBuffer` 预留一个 `write_buffer_size`，自动恢复只在单路径部署启用。
41. 压实切分按「锚点均分」：每输入文件约 **128** 个锚点，目标是 `max(总字节/份数, 层目标文件大小)`；锚点区间重叠会让估算偏小，负载实际偏向后几份。
42. 输出封口八条判据里，祖层三条最反直觉：重叠超 `max_compaction_bytes` 必断、跨 3 个边界且新增重叠 > 目标/8 要断、预切阈值是 `50% + 5%×已跨边界数`（封顶 90%）。
43. 压实迭代器按「可见性 → 删除/单删 → merge → 过滤器 → 改编码」排序；墓碑只在最底层消失，`kRemoveAndSkipUntil` 会让输入计数失真，核对照样放宽。
44. 压缩的逐块门槛与 AutoSkip 共用 `max_compressed_bytes_per_kb`（默认 896 = 1024×7/8，最小可接受压缩比 ≈1.143）；AutoSkip 的 EWMA 刻意不对称（α=1/8 变好、1/16 变差）、首块必试、跳过期每 64 块采样，放弃上界恰好 12.5%。
45. 过滤器混用靠 `CompatibilityName` 族名：Bloom 与 Ribbon 互读，`bloom_before_level` 默认 0（只 flush 用 Bloom，flush 算 level −1）且可运行时改；`NewBloomFilterPolicy` 的第二个参数在 v11.14 已被忽略，块内过滤器形态不再可选。
46. 两种哈希 memtable 都**不声明** `IsInsertConcurrentlySupported`（声明者为 `SkipListFactory` 与 `VectorRepFactory`），靠单写者省掉 CAS；`GetIterator()` 会新建 Arena + 新建跳表把全部键重插一遍，全量迭代是重建而非遍历。

## Reading Path

1. **先建立形状**：本页的 Mental Model 与三条链路，配合 [Table_Format](/docs/CS/DB/RocksDB/Table_Format.md) 弄清「一次读到底读了几块」。
2. **再进写读**：[Write_Path](/docs/CS/DB/RocksDB/Write_Path.md) 看到组提交与六级停顿，[Concurrency](/docs/CS/DB/RocksDB/Concurrency.md) 解释四种写队列模式，[Read_Path](/docs/CS/DB/RocksDB/Read_Path.md) 看到查找顺序与读放大，[Snapshots_And_MVCC](/docs/CS/DB/RocksDB/Snapshots_And_MVCC.md) 解释「读到哪个版本」。
3. **然后看压实与账本**：[Compaction](/docs/CS/DB/RocksDB/Compaction.md) 的打分与挑文件，是「为什么写放大降不下来」的标准答案；[Versioning_And_Manifest](/docs/CS/DB/RocksDB/Versioning_And_Manifest.md) 回答「这些文件凭什么算数」。
4. **收边界**：[Column_Families](/docs/CS/DB/RocksDB/Column_Families.md) 解释多 CF 的内存与 flush 耦合，[Cache](/docs/CS/DB/RocksDB/Cache.md) 解释内存里那 32 MB 起什么作用，[Recovery](/docs/CS/DB/RocksDB/Recovery.md) 解释崩溃后凭什么能恢复。
5. **上强度**：[Transactions](/docs/CS/DB/RocksDB/Transactions.md)、[Merge_Operator](/docs/CS/DB/RocksDB/Merge_Operator.md)、[WideColumn](/docs/CS/DB/RocksDB/WideColumn.md) 与 [BlobDB](/docs/CS/DB/RocksDB/BlobDB.md) 是「需要 ACID」「读改写太贵」「一个 key 多属性」「value 太大」四类诉求的解法。
6. **最后是观测**：[Statistics](/docs/CS/DB/RocksDB/Statistics.md) 把 Ticker / Histogram / PerfContext 三层串起来，[Operations](/docs/CS/DB/RocksDB/Operations.md) 收运维。
7. **收资源与搬运**：[RateLimiter_And_SstFileManager](/docs/CS/DB/RocksDB/RateLimiter_And_SstFileManager.md) 讲两个刹车，[Ingest_And_Checkpoint](/docs/CS/DB/RocksDB/Ingest_And_Checkpoint.md) 与 [Secondary_Instance](/docs/CS/DB/RocksDB/Secondary_Instance.md) 讲「不进过写路径、不进过读路径」的两条旁路，以及旁路带来的文件共存风险。
8. **补数据结构**：[MemTable](/docs/CS/DB/RocksDB/MemTable.md) 与 [WriteBatch](/docs/CS/DB/RocksDB/WriteBatch.md) 把写路径从「流程图」落到「字节与指针」，[SstFileWriter_And_Checksums](/docs/CS/DB/RocksDB/SstFileWriter_And_Checksums.md) 与 [Backup_Engine](/docs/CS/DB/RocksDB/Backup_Engine.md) 则补完「文件怎么造出来、怎么搬出去」的两端。
9. **看横切面**：[Iterators](/docs/CS/DB/RocksDB/Iterators.md) 把「一次扫描」拆成归并、折叠与四道边界，[User_Defined_Timestamps](/docs/CS/DB/RocksDB/User_Defined_Timestamps.md) 解释应用自管版本的代价，[Compaction_Filter_And_TTL](/docs/CS/DB/RocksDB/Compaction_Filter_And_TTL.md) 给出两条「不打墓碑的删除」通道，[Env_And_FileSystem](/docs/CS/DB/RocksDB/Env_And_FileSystem.md) 则落到系统调用那一层。
10. **收文件与观测两侧**：[Obsolete_Files](/docs/CS/DB/RocksDB/Obsolete_Files.md) 讲「谁还引用、删得多快」，[Table_Properties](/docs/CS/DB/RocksDB/Table_Properties.md) 讲「每张表自己怎么说」，[Listeners_And_Events](/docs/CS/DB/RocksDB/Listeners_And_Events.md) 则把两者串成事件流。
11. **调参与自省**：[Column_Family_Options](/docs/CS/DB/RocksDB/Column_Family_Options.md) 把「改哪个参数、为什么没生效」一次讲透，[WriteBufferManager](/docs/CS/DB/RocksDB/WriteBufferManager.md) 负责跨族跨库的内存预算，[Live_Tuning](/docs/CS/DB/RocksDB/Live_Tuning.md) 则把调参变成可回滚的闭环。
12. **两条纵切**：[DB_Open](/docs/CS/DB/RocksDB/DB_Open.md) 把「开库到可服务」的收尾顺序摊开，[Compaction_Picker](/docs/CS/DB/RocksDB/Compaction_Picker.md) 解释「为什么压这一层、这个文件」，[Blob_GC](/docs/CS/DB/RocksDB/Blob_GC.md) 则是键值分离下唯一能回收空间的通道。
14. **写读两侧的两块底层**：[Hash_MemTable](/docs/CS/DB/RocksDB/Hash_MemTable.md) 讲哈希 rep 用「跨前缀无序」换「省一次比较」的完整账，[Compression](/docs/CS/DB/RocksDB/Compression.md) 与 [Filter_And_Prefix](/docs/CS/DB/RocksDB/Filter_And_Prefix.md) 则把 SST 上最贵的两个字节级决策——压不压、过不过滤——拆到阈值与前缀语义一层。
13. **压实的执行侧**：[Compaction_Job](/docs/CS/DB/RocksDB/Compaction_Job.md) 讲子压实怎么切、输出文件在哪封口、收尾校验顺序；[CompactionIterator](/docs/CS/DB/RocksDB/CompactionIterator.md) 讲一条键怎样被折叠成「读时不必再判断」的形态；[SkipList_Internals](/docs/CS/DB/RocksDB/SkipList_Internals.md) 回到写路径最底层，解释 memtable 那点内存是怎么省下来的。

## Links

- [LevelDB](/docs/CS/DB/LevelDB/LevelDB.md)
- [LSM Tree](/docs/CS/Algorithms/tree/LSM.md)
- [WAL](/docs/CS/DB/Concept/WAL.md)
- [Bloom Filter](/docs/CS/Algorithms/struct/BloomFilter.md)
- [Pika](/docs/CS/DB/Pika/Pika.md)
- [DataBases](/docs/CS/DB/DB.md)

## References

1. [RocksDB official site](https://rocksdb.org/)
2. [RocksDB source at tag v11.14.0](https://github.com/facebook/rocksdb/tree/v11.14.0)
3. [RocksDB HISTORY.md（11.9–11.14 变更）](https://github.com/facebook/rocksdb/blob/v11.14.0/HISTORY.md)
4. [Wiki: Write Stalls](https://github.com/facebook/rocksdb/wiki/Write-Stalls)
5. [Wiki: Compaction](https://github.com/facebook/rocksdb/wiki/Compaction)
6. [Wiki: Column Families](https://github.com/facebook/rocksdb/wiki/Column-Families)
