> [!IMPORTANT]
> 本篇符号与默认值取 LevelDB **1.23**（tag `1.23`，commit `99b3c03`，2021-02 发布，至今仍是最后一个 release）。

## Introduction

LevelDB 是 Google 写的一个嵌入式有序键值库：一个目录、一份文件集合、一个进程内写者，把 `string key` 映射到 `string value`，支持点查、范围扫描、快照与批量写。它不提供 SQL、不提供 server 或网络协议、不提供二级索引、schema、列族与复制——这些「没有」不是缺陷，而是它被设计成**别人系统里的一个组件**：SSDB、Pika、RocksDB 都是在这个骨架上长出外壳或改造内核。

理解 LevelDB 的关键是它的几何结构**是冻结的**，不是可调的：7 个 level、每层 `10 MB × 10^(n-1)` 的字节预算、L0 的 4 / 8 / 12 三级写限速、过滤器的 2 KiB 粒度、WAL 的 32 KiB 块，全是编译期常量而不是 option。所以它的问题从来不是「怎么调参」，而是「一次写、一次读、一次刷盘、一次压实、一次崩溃恢复，到底发生了什么」——这也是本篇及其子册的叙述顺序。

两处必须提前声明的事实，否则会读错代码：

- **1.23 动过目录**。读侧在 `table/table.cc` 与 `include/leveldb/table.h`，写侧在 `table/table_builder.cc`；`db/block.*`、`db/format.*`、`db/filter_block.*` 全部迁入 `table/`；`db/internal_stats.*` 被整个删除——**1.23 没有 properties 块**，大量博客里描述的 `TableBuilder::AddProperty`、`SSTABLE_PROPERTIES` 在这个版本不存在。
- **网上多数「LevelDB 分析」其实在描述 RocksDB**。`ColumnFamily`、`VersionStorageInfo`、`WriteController`、可回收 WAL 记录、`RibbonFilterPolicy` 在这里统统没有；对照见 [Versions_and_Compaction](/docs/CS/DB/LevelDB/Versions_and_Compaction.md) 与 [RocksDB](/docs/CS/DB/RocksDB/RocksDB.md)。

## Version Baseline

| 项 | 值 |
| :--- | :--- |
| 版本 | 1.23（`tag 1.23`，commit `99b3c03`），2021-02 |
| 语言/标准 | C++11，约 2 万行核心代码 |
| 可选依赖 | snappy（压缩）、crc32c（非 SSE4.2 机器上的校验） |
| 构建 | CMake（另有 `Makefile` 与 Bazel 描述） |
| 维护状态 | 只做修复，不加功能；`master` 有少量 1.23 之后的健壮性修复 |

## Mental Model

把 LevelDB 想成**五本账**，每本账有自己的所有权与失效方式。搞清「这笔账由谁改、什么时候作废」，比记住任何一条代码路径都值钱。

| # | 账 | 载体 | 谁拥有 | 作废/清空的时机 |
| :--- | :--- | :--- | :--- | :--- |
| 1 | 批 | `WriteBatch`（12 字节头 + 记录序列） | 调用者，栈上 | 写进 WAL 与 memtable 后即丢 |
| 2 | 日志 | `NNNNNN.log`，32 KiB 块 + 7 字节头 | `DBImpl::log_` | memtable 落盘后转为 obsolete |
| 3 | 内存表 | arena + 跳表，阈值 `write_buffer_size` = 4 MB | `DBImpl::mem_` / `imm_` | `mem_` 冻结为 `imm_`，再被 flush 成 L0 文件 |
| 4 | 表 | 7 层 SST，文件目标 2 MB，块 4 KiB | `Version::files_` | 被压实改写；无人引用后进 obsolete 队列 |
| 5 | 元数据 | `MANIFEST-000005` 追加流 + `CURRENT` 指针 + 内存 `Version` | `VersionSet` | 每次 `LogAndApply` 追加一条 `VersionEdit` |

第一本账到第二本账是同一次 `write()` 系统调用里的两半，第四本账到第五本账之间是**唯一的原子性边界**：文件先落盘，再追加 `VersionEdit`，最后才可能被读路径看见。

![图 1. 五本账与各自的所有权：读法——从上到下每一层都只由上一层的完成动作推进；只有第 4→5 层之间有一次显式的原子提交，其余都是「先做后记账」的松散推进](./img/leveldb-mental-model.svg)

## 进程内的角色与所有权

| 角色 | 职责 | 关键约束 |
| :--- | :--- | :--- |
| `DBImpl` | 唯一写者，`mutex_` 保护 mem/imm/版本切换 | 所有写串行在 `Write()` 里，靠 `BuildBatchGroup` 合并成组提交 |
| `VersionSet` | 版本链、`LogAndApply`、MANIFEST 写、压实打分 | 只有它能改「哪批文件有效」 |
| `Version` / `FileMetaData` | 不可变文件集合快照 + 单文件元信息 | 引用计数归零才回收；`allowed_seeks` 驱动 seek 压实 |
| `TableCache` | 打开的 table 句柄 LRU（容量 `max_open_files − 10`） | 句柄里带 block cache，淘汰即关文件 |
| `Cache` | 默认 8 MB、16 分片的 LRU，存解压后的 block | 容量按字节计，不是条目数 |
| `SnapshotList` | 双向链表维护活跃快照序号 | 序号即快照，没有额外结构 |
| 后台压实线程 | `MaybeScheduleCompaction` 置位后循环跑 | 同一时刻只有一次压实 |

`max_open_files` 会被钳到 `[74, 50000]`（下界即 `64 + 10`），table cache 容量是它减 10——这 10 个名额留给 MANIFEST、CURRENT、LOCK、LOG、正在写的 log 等非表文件。

## 三条链路

| 链路 | 路径 | 卡点 |
| :--- | :--- | :--- |
| 写 | `WriteBatch` → 组批 → `log_->AddRecord` → `mem_->Add` → 满则冻结 → flush 成 L0 | L0 文件数到 8 开始 1 ms 延迟，到 12 直接阻塞 |
| 读 | `mem_` → `imm_` → L0（按文件号新到旧）→ L1..L6（层内二分定位单文件） | 每层最多一个文件，加上 L0 的全部重叠文件 |
| 压实 | 打分（`字节 / MaxBytesForLevel`，L0 用 `文件数 / 4`）→ 挑一个文件 → 与下层重叠文件归并 → 切 2 MB 输出 → `LogAndApply` | 输出进 L0+1；`kMaxMemCompactLevel=2` 让 flush 也能直接落到 L1/L2 |

层预算决定了「为什么写放大约等于 10」：L1 10 MB、L2 100 MB、L3 1 GB、L4 10 GB、L5 100 GB、L6 1 TB；每往下一层，同一份数据要被重写约 10 次。

![图 2. 三条链路与七层预算：读法——写从左上进入 WAL 与 memtable，flush 后在 L0 堆积，压实沿斜线逐层搬运；读从 memtable 出发自上而下，只有 L0 需要扫多个文件](./img/leveldb-three-paths.svg)

## 目录与文件名

一个 LevelDB 目录里只有八类文件，名字就是语义：

| 文件 | 作用 | 生命周期 |
| :--- | :--- | :--- |
| `CURRENT` | 单行文本，指向当前 MANIFEST 号 | 每次新建 MANIFEST 时以「临时文件 + rename」原子替换 |
| `MANIFEST-NNNNNN` | `VersionEdit` 追加流，重建世界的唯一依据 | 新建时写全量快照，之后只追加差分 |
| `NNNNNN.log` | WAL，32 KiB 一块 | memtable 落盘后失效 |
| `NNNNNN.ldb` / `NNNNNN.sst` | SST 表，两种后缀都认 | 被压实替换后进 obsolete |
| `LOCK` | `fcntl` 建议锁，保证单进程独占 | 进程存活期 |
| `LOG` / `LOG.old` | 人读的信息日志，与 WAL 无关 | 每次 Open 轮转 |
| `NNNNNN.dbtmp` | 正在写的 MANIFEST 临时名 | rename 后消失 |

`LOG` 与 `.log` 是两件完全不同的东西，这是排查现场时最常见的误判源：前者是给人看的日志，后者是崩溃恢复用的预写日志。

![图 3. 目录里的八类文件与谁写谁读：读法——CURRENT 只指向 MANIFEST，MANIFEST 只记 VersionEdit，SST 与 WAL 才是数据本体；LOCK 与 LOG 是运维面，不参与恢复](./img/leveldb-files.svg)

## 子册导读

| 册 | 主题 | 什么时候读 |
| :--- | :--- | :--- |
| [Write_Path](/docs/CS/DB/LevelDB/Write_Path.md) | `WriteBatch` 字节布局、组批、WAL 追加、memtable 插入、`MakeRoomForWrite` 三级限速 | 写延迟毛刺、`Put` 卡住、想懂组提交合并了什么 |
| [Read_Path](/docs/CS/DB/LevelDB/Read_Path.md) | 快照序号如何进查找键、L0 为何倒序、层内二分与「整文件跳过」、文件内部四步、`allowed_seeks` 记账 | 读变慢、读放大归因、想知道一次 `Get` 到底碰了几个文件 |
| [MemTable_And_SkipList](/docs/CS/DB/LevelDB/MemTable_And_SkipList.md) | Arena 的 4 KiB 与 >1 KiB 规则、跳表节点变长与 1/4 分支、无锁插入的发布顺序、内存账 | 算内存峰值、判断「4 MB 是否等于内存上限」、想懂单写多读为何不用锁 |
| [Table_Format](/docs/CS/DB/LevelDB/Table_Format.md) | SST 物理布局、block 前缀压缩与 restart、filter block 的 2 KiB 区域、footer 48 字节与 CRC32C mask | 想懂一次读到底读了几块、自造 SST、排除文件损坏 |
| [Versions_and_Compaction](/docs/CS/DB/LevelDB/Versions_and_Compaction.md) | `Version`/`VersionEdit`/MANIFEST、快照序号、压实挑选与打分、写限速、废弃文件、恢复顺序 | 磁盘涨、压实不跑、启动慢、想懂「哪些文件算数」 |
| [WAL_And_Recovery](/docs/CS/DB/LevelDB/WAL_And_Recovery.md) | 7 字节记录头、分片状态机、四种损坏的判定顺序、`RecoverLogFile` 的回放与中途落盘、`RepairDB` 的「全放 L0」 | 崩溃后打不开、恢复慢、`lost/` 目录从哪来、`paranoid_checks` 到底影响什么 |
| [Iterators](/docs/CS/DB/LevelDB/Iterators.md) | `DBIter`/合并/两级/块内四层栈、`FindNextUserEntry` 折叠表、方向切换的重定位、`Prev` 回溯 restart、按字节的读采样 | 顺序扫描慢、正反混用卡顿、迭代器与压实的关系 |
| [Concurrency](/docs/CS/DB/LevelDB/Concurrency.md) | `writers_` 队列与组批上限、三段放锁（睡/fsync/插表）、后台四条件调度、`IsTrivialMove`、粘性错误与优雅关闭 | 写吞吐上不去、`sync` 行为、关库卡住、想知道后台到底几条线程 |
| [Cache_And_TableCache](/docs/CS/DB/LevelDB/Cache_And_TableCache.md) | 表缓存按条目 / 块缓存按字节、16 分片 LRU、`in_use_` 与 `lru_` 双链表、`cache_id` 键、两层缓存的容量账 | 调内存参数、读命中率上不去、想知道 990 与 8 MB 这两个数怎么来的 |
| [Options_And_Tuning](/docs/CS/DB/LevelDB/Options_And_Tuning.md) | 14 个字段全表、4 项静默钳制区间、改不动的编译期常量、8 个旋钮的「一换一」代价、三组保守配置 | 要给库设参数、想确认某个值是否真生效、评估内存与磁盘 |
| [BloomFilter](/docs/CS/DB/LevelDB/BloomFilter.md) | 布隆参数推导（`k = bits × 0.69`）、2 KiB 粒度的假阳性曲线、与读放大的换算 | 配 `filter_policy` 前后对比、误判率与内存的取舍 |

## Comparison

| 维度 | **LevelDB 1.23** | RocksDB v11.14 | LMDB | BerkeleyDB |
| :--- | :--- | :--- | :--- | :--- |
| 结构 | LSM，7 层固定 | LSM，层数/风格可配 | B+tree，mmap | B+tree / hash |
| 可调性 | 几乎为零（常量） | 上千个选项 | 少量 | 中等 |
| 并发写 | 单写者 + 组提交 | 多线程写 + 组提交 | 单写者 | 页级锁 |
| 事务/隔离 | 快照 + 原子批 | 事务 DB、两阶段 | 单写事务 | 支持 |
| 压缩 | Snappy（默认）或不压 | LZ4/ZSTD/自定义 + 分层 | 无 | 无 |
| 读放大控制 | Bloom + block cache | Bloom/Ribbon、分区索引、二级缓存 | 无 LSM 读放大 | 无 |
| 典型定位 | 参考实现、嵌入式底座 | 生产级嵌入式引擎 | 只读快照多的场景 | 传统嵌入式库 |

一句话：**LevelDB 用「什么都不给你选」换可读性与可预测性；RocksDB 在同一骨架上把每个常量变成旋钮，代价是复杂度与运维面**。

## Facts

1. `kNumLevels = 7`（L0..L6）；L0 触发压实 4 个文件、减速 8 个、停写 12 个；`kMaxMemCompactLevel = 2`。
2. 层预算 `MaxBytesForLevel`：level>0 时 `10 MB × 10^(level-1)`，即 L1 10 MB → L6 1 TB；L0 没有字节预算，只有文件数上限。
3. `write_buffer_size` 默认 4 MB，memtable 用量超过它就冻结；`max_file_size` 默认 2 MB，钳制区间 `[1 MB, 1 GB]`，flush 与压实输出都按它切。
4. `block_size` 默认 4 KiB，`block_restart_interval` 默认 16；data 块与 index 块都用「前缀压缩 + restart 数组」。
5. 默认 block cache 是 `NewLRUCache(8 << 20)`——8 MB、16 分片的 LRU，容量按字节计。
6. table cache 容量 = `max_open_files − 10`，`max_open_files` 默认 1000 且被钳到 `[74, 50000]`；那 10 个名额留给 MANIFEST/CURRENT/LOCK/LOG 等非表文件。
7. 表文件 magic 是 `0xdb4775248b80fb57`，footer 固定 48 字节：两个 `BlockHandle`（varint64 offset + varint64 size，各最多 20 字节）+ 补齐 + 8 字节 magic。
8. 每块 trailer 是 4 字节 CRC32C，校验对象是「块体 + 1 字节压缩类型」；落盘前做 mask（`((crc >> 15) | (crc << 17)) + 0xa282ead8`），避免把 CRC 本身当成数据特征。
9. 过滤块粒度为 2 KiB：`StartBlock` 按 `block_offset / 2048` 归区，每区独立生成一个布隆；`filter_policy` 默认 **nullptr**，即默认不建布隆。
10. 布隆探测数 `k = bits × 0.69`（夹到 `[1, 30]`），`k` 存在过滤器最后一个字节；10 bits/key 时 `k=6`、实际假阳性约 0.84%，最小过滤器不小于 64 位。
11. WAL 以 32 KiB 为块，每块内记录头 7 字节（CRC32C 4 + 长度 2 + 类型 1），类型为 Full/First/Middle/Last，另有 Zero 覆盖预分配区域。
12. `WriteBatch` 头 12 字节（8 字节起始序号 + 4 字节条数），记录类型只有 `kTypeDeletion=0` 与 `kTypeValue=1`；组批上限 1 MB。
13. `kMaxSequenceNumber = 2^56 − 1`；内部键尾 8 字节 = 7 字节序号 + 1 字节类型，类型的排序值决定「同一 user key 的版本按序号降序」。
14. 读快照就是「读一个序号」：无快照时取 `LastSequence`，有快照时取快照值；没有额外的可见性表。
15. 跳表 `kMaxHeight = 12`、`kBranching = 4`（升高一层的概率 1/4）；节点按自身高度一次分配，层指针紧跟在 key 之后。
16. 压实打分：level>0 时 `该层字节 / MaxBytesForLevel`，L0 时 `文件数 / 4`；最高分 > 1 才触发。
17. `FileMetaData::allowed_seeks` 在文件加入版本时按 `file_size / 16 KiB` 计算（下限 100）；只有「一次读触达了多个文件」才扣 1，归零后该文件被强制列为压实候选。
18. 压实一次只挑一个文件，与下层全部重叠文件归并；输出按 2 MB 切片，并避免切断下下层已有文件边界。
19. MANIFEST 是 `VersionEdit` 的追加日志，`CURRENT` 用「写临时文件 + rename」原子切换；恢复时只读 `CURRENT` 指向的那一份。
20. `compression` 默认 `kSnappyCompression`，但构建时未链接 snappy 则压缩静默退化为不压缩——磁盘占用变大而不报错。
21. 索引块为每个数据块存「该块最后一个 key」的缩短键：块间用 `FindShortestSeparator(最后一个 key, 下一块第一个 key)`，整个文件最后一块用 `FindShortSuccessor`；索引键保留完整 8 字节内部键尾，所以同一 user key 的多个版本天然按序号降序排在索引里。
22. 删除只写一条 `kTypeDeletion`；空间回收只在压实里发生，且只有「该键在更下层不存在」时墓碑才会被丢掉。
23. `LookupKey` = `varint32(内部键长) | user_key | fixed64(seq << 8 | type)`，尾部类型固定取 `kValueTypeForSeek`（即 `kTypeValue = 1`，最大的类型值），保证一次 seek 落在「该键最高版本之前」。
24. memtable 的 Arena 以 4 KiB 为块；单次请求 > 1 KiB 时单独开块、不切分；`ApproximateMemoryUsage()` 只返回 arena 用量，不含跳表头节点与 `MemTable` 对象。
25. memtable 查找是「seek + 前缀扫描」：从 `Seek` 位置逐条前进，user key 一变即停；第一条序号 ≤ 快照的记录决定返回「值」还是「墓碑即 `NotFound`」。
26. 跳表插入把每层前驱记在栈上 `prev[12]`，断言内部键唯一后自底向上按 release 语义发布；`max_height_` 用 relaxed 原子，读侧看到旧值只会少走几层。
27. 过滤判断发生在「解码 `BlockHandle` 之后、读数据块之前」，按块的**文件偏移**归区；block cache 的键是 `(cache_id, 块偏移)`，`cache_id` 在 `Table::Open` 时由缓存分配，不含版本号。
28. `kNumNonTableCacheFiles = 10`，表缓存容量 = `max_open_files − 10`，而 `max_open_files` 的钳制下界是 `64 + 10 = 74`；表缓存按**条目**计费（`charge = 1`），块缓存按**解压后字节**计费。
29. 块缓存是 16 分片的 `ShardedLRUCache`（`kNumShardBits = 4`），每片容量 `(capacity + 15) / 16`；淘汰只发生在 `lru_` 链表上，被引用的条目（`in_use_`）动不了，所以 `usage_` 可临时超过 `capacity_`。
30. 表缓存里**不缓存打开失败**：错误可能是临时的或文件被修复，下次读会重试；文件变 obsolete 时由 `RemoveObsoleteFiles` 调 `table_cache_->Evict(number)` 摘除。
31. WAL 记录头 7 字节 = CRC32C(4，落盘前 mask) + 长度(2) + 类型(1)，CRC 校验范围是「类型字节 + 本片数据」，**不含长度字段**；因此长度越界必须由读侧单独判定。
32. 损坏处理顺序：长度越界（未到 EOF 报 `bad record length`，到 EOF 视为写者死在载荷中）→ Zero 空洞静默跳过 → CRC 不匹配则**丢弃整块剩余**重新对齐；逻辑记录层面半条永不返回。
33. 恢复回放时 memtable 超过 `write_buffer_size` 不冻结切换，而是同步 `WriteLevel0Table` 落成 L0 再新建；`reuse_logs` 且最后一个日志且零次落盘时以追加模式重开。
34. `RepairDB` 不信 MANIFEST：扫目录 → `.log` 逐个转 `.ldb` → 逐键扫描重算 `smallest`/`largest`/`max_sequence`（footer 缺失则整文件丢）→ **所有文件一律放 L0**（源码 TODO 未做分层）、`LogNumber = 0`；被丢弃文件移入 `lost/`。
35. 迭代器是四层栈：`DBIter`（折叠版本）→ `MergingIterator`（归并内部键）→ `TwoLevelIterator`（索引块/数据块）→ `Block::Iter`（restart 二分）；归并取极值是线性扫描，不做堆。
36. 第一次 `Prev` 要让所有非 current 子迭代器各自 `Seek(key())` 再 `Prev`（无效则 `SeekToLast`），方向每换一次就重付一次；块内 `Prev` 还要退回当前 restart 点再前扫，最多 16 条。
37. 迭代器的读采样按**字节**触发：`kReadBytesPeriod = 1 MiB`，实际周期 `Uniform(0, 2 MiB)`；且必须横跨 **≥2 个文件**才扣 `allowed_seeks`（1 MB 读 ≈ 1 次 seek）。
38. 迭代器固定创建时刻的序号，并 `Ref` mem/imm/`Version`；析构时通过登记的回调释放，所以后台压实可以在迭代期间删文件，但长期持有的迭代器会钉住旧文件。
39. 写入靠 `writers_` 队列串行：队首当组长，`BuildBatchGroup` 上限 1 MiB（首批 ≤128 KiB 时改为「首批 + 128 KiB」），sync 写不会被并入非 sync 组，合并结果写进 `tmp_batch_`。
40. 写路径三段放锁：`MakeRoomForWrite` 睡 1 ms、`log_->AddRecord` + `Sync()`、`InsertInto(mem_)`；fsync 失败即 `RecordBackgroundError`，库进入粘性错误、后续写全部失败。
41. 后台单线程：`MaybeScheduleCompaction` 依次判「已调度 / 正在关库 / 有 bg_error / 无活可干」，否则 `Schedule(BGWork)`，任务结束再判一次；无重叠时走 `IsTrivialMove` 只追加一条 VersionEdit。
42. 析构必须等 `background_compaction_scheduled_` 归零（`bg_cv_` 等待）；`shutting_down_` 期间的后台错误被忽略，不再记日志。
43. `Options` 只有 14 个字段，其中 4 个被 `SanitizeOptions` **静默钳制**：`max_open_files` `[74, 50000]`、`write_buffer_size` `[64 KiB, 1 GiB]`、`max_file_size` `[1 MiB, 1 GiB]`、`block_size` `[1 KiB, 4 MiB]`；钳制后的 `max_file_size` 继续推导 grandparent 阈值（×10）与扩展上限（×25）。
44. `block_cache` 传 `nullptr` **不是关缓存**，而是被替换成 `NewLRUCache(8 << 20)`；`filter_policy` 会被包成 `InternalFilterPolicy`（剥掉 8 字节内部键尾），`comparator` 会被 `InternalKeyComparator` 覆盖。
45. 压实打分为两套公式并存取最大值：L0 `文件数 / 4`，L≥1 `字节 / MaxBytesForLevel`；`PickCompaction` 优先 size 压实，起点由 `compact_pointer_` 轮转决定（找不到回绕到本层第一个文件），L0 需用 `GetOverlappingInputs` 重建输入集。
46. 扩展输入只在「不新增 L+1 文件数」且总大小 < `25 × max_file_size`（默认 50 MB）时才进行；`IsTrivialMove` 需「1 个输入 + 0 个 L+1 + grandparent ≤ `10 × max_file_size`（默认 20 MB）」同时成立。

## Reading Path

1. **先建立形状**：本页 Mental Model 与三条链路，记住「只有第 4→5 层之间是原子提交」。
2. **进写入**：[Write_Path](/docs/CS/DB/LevelDB/Write_Path.md) 走一遍组批、WAL、memtable 与三级限速。
3. **进内存**：[MemTable_And_SkipList](/docs/CS/DB/LevelDB/MemTable_And_SkipList.md) 看清 Arena 与跳表，明白「追加 + 无锁」是怎么同时成立的。
4. **进读取**：[Read_Path](/docs/CS/DB/LevelDB/Read_Path.md) 把一次 `Get` 折成「几层 × 几个文件 × 几块」，并理解读放大如何变成压实理由。
5. **进存储**：[Table_Format](/docs/CS/DB/LevelDB/Table_Format.md) 把 2 MB 的文件拆到 4 KiB 的块，理解读放大与块缓存命中。
6. **进元数据**：[Versions_and_Compaction](/docs/CS/DB/LevelDB/Versions_and_Compaction.md) 解释「哪些文件算数、谁在什么时候改它」，以及压实与写限速如何互相牵制。
7. **进缓存**：[Cache_And_TableCache](/docs/CS/DB/LevelDB/Cache_And_TableCache.md) 把 990 条目与 8 MB 两个默认值算成内存账。
8. **进恢复**：[WAL_And_Recovery](/docs/CS/DB/LevelDB/WAL_And_Recovery.md) 走一遍崩溃后的打开顺序，理解「跳过坏字节」为什么等于「回滚那一次写」。
9. **进迭代器**：[Iterators](/docs/CS/DB/LevelDB/Iterators.md) 把「顺序扫描」与「随机前后跳」的成本分开算。
10. **进并发**：[Concurrency](/docs/CS/DB/LevelDB/Concurrency.md) 弄清锁边界与后台调度，明白写吞吐为什么靠组批而不是并行。
11. **看过滤器**：[BloomFilter](/docs/CS/DB/LevelDB/BloomFilter.md) 把 2 KiB 粒度与假阳性率算到可验证的数字。
12. **定参数**：[Options_And_Tuning](/docs/CS/DB/LevelDB/Options_And_Tuning.md) 核对 4 项钳制区间，按负载选一组保守配置。
13. **对照读**：[RocksDB](/docs/CS/DB/RocksDB/RocksDB.md) 是同一骨架的可调版本，逐条对照能看清「哪些是 LSM 的必然、哪些只是 LevelDB 的选择」。

## Links

- [LSM Tree](/docs/CS/Algorithms/tree/LSM.md)
- [WAL](/docs/CS/DB/Concept/WAL.md)
- [Bloom Filter](/docs/CS/Algorithms/struct/BloomFilter.md)
- [RocksDB](/docs/CS/DB/RocksDB/RocksDB.md)
- [Bigtable](/docs/CS/Distributed/Bigtable.md)
- [DataBases](/docs/CS/DB/DB.md)

## References

- 源码：`google/leveldb` 1.23（commit `99b3c03`）：`db/db_impl.cc`、`db/dbformat.h`、`db/version_set.cc`、`db/builder.cc`、`table/table_builder.cc`、`table/format.cc`、`table/filter_block.cc`、`util/bloom.cc`、`db/log_format.h`、`db/write_batch.cc`
- 设计文档：`doc/impl.md`、`doc/table_format.md`（随源码分发）
- Wiki: LevelDB Wiki → https://github.com/google/leveldb/wiki
