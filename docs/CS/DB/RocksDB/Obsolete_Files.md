> [!IMPORTANT]
> 本篇符号与默认值取 RocksDB v11.14.0（2026-12-02 发布）。

## Introduction

LSM 引擎的磁盘占用从来不是「写了多少」，而是「写了多少 + 还没删多少」。RocksDB 里「删」分成两半：

- **逻辑删除**：压实把旧文件判定为 obsolete，账本（MANIFEST / `Version`）里不再引用它；
- **物理删除**：从文件系统里真的 unlink。

这两半分开的理由很硬：判定「谁还引用」必须持有 DB mutex 才能与压实、快照、摄入、备份达成一致；而 unlink 是不可逆的慢操作，还会吃掉 IO 带宽。于是流程被切成两段——`FindObsoleteFiles()` 在锁内算差集，`PurgeObsoleteFiles()` 在锁外按限速真删。

![图 1. 废弃文件的两阶段清理：读法——上半是「算」与「删」的分工，中间是三道用文件号表达的保护线，下半是限速执行与两个计数器](./img/rocksdb-file-lifecycle.svg)

## Two Phases

| 阶段 | 持锁 | 做什么 |
| :--- | :--- | :--- |
| `FindObsoleteFiles(job_context, force, no_full_scan)` | 是 | 用「活文件清单 − 磁盘文件」求候选，同时收走 `sst_delete_files` / `log_delete_files` 队列 |
| `PurgeObsoleteFiles(job_context, schedule_only)` | **否** | 删候选 + 删队列；`schedule_only` 只投递到后台 |

三个参数/开关决定频率：

- `delete_obsolete_files_period_micros` 默认 **6 小时**：非 `force` 调用若距上次不满这个间隔，直接跳过；
- `no_full_scan = true` 只做增量差集，不列全目录——适合已知「刚产生一批候选」的场景；
- `SchedulePurge()` 把 Purge 丢进后台作业队列，避免调用方线程被删除拖住。

有一条容易违反的配对规则写在 `DBImpl` 的注释里：**只要 `FindObsoleteFiles()` 跑过，就必须再跑一次 `PurgeObsoleteFiles()`**，即使此刻正处在「禁止删除」状态——否则那批候选会一直挂在 `JobContext` 里，等下一次 Find 才被重新发现。

## File Numbers as the Guard

物理删除的正确性全靠一条不变量：**文件号单调增长**。于是「刚造出来、还没记进账本」的文件只要文件号大于所有在途作业的起点号，就一定能被保护住。

| 保护结构 | 挡什么 |
| :--- | :--- |
| `pending_outputs_` | 每个后台作业开始时记录当时的文件号；大于其中任何一个的文件都不删。作业结束后摘号，从那一刻起它才可能被清 |
| `pending_ingestion_outputs_` | 外部摄入预留的号段；全量扫时保护这些 SST，直到摄入提交或清理 |
| `min_options_file_numbers_` | `OPTIONS-*` 文件的保留下界（与 SST 同样的思路，但单独一条线） |

两个下界接口用来回答「最小能删到哪个号」：`MinObsoleteSstNumberToKeep()` 与 `MinOptionsFileNumberToKeep()`；`GetObsoleteSstFilesSize()` 给出「已经废弃但还没删掉」的字节数（对应属性 `rocksdb.obsolete-sst-files-size-property`）。

v11.14.0 修过一个和这条线直接相关的 bug：**prepared 状态的摄入会连带保住一批无关的过期 SST**，直到提交或中止。修复后每个 prepared 摄入只保护自己暂存的那几个文件。

同一版本还修了另一个更凶的问题：`recycle_log_file_num > 0` 时，一个旧 WAL 可能在旧写者还开着的时候被回收复用，旧写者关闭时按旧长度截断，把新 WAL 里已经 fsync 过的写全丢了。它表面是 WAL 复用，本质是「废弃判定与回收复用之间的竞态」。

## Deletion Execution

真删不是 `unlink` 一句话，而是先经 `DeleteScheduler`：

| 机制 | 作用 |
| :--- | :--- |
| `rate_bytes_per_sec` | 按字节限速；**设 0 则立即删** |
| trash 目录 | 先 rename 进垃圾目录，再延迟删除——rename 之后原路径立刻不可见，但空间还没还 |
| `max_trash_db_ratio` | 垃圾目录占库体积的比例上限，超了就不再往 trash 挪 |
| `bytes_max_delete_chunk` | 单次删除的字节块上限 |

`DeleteFile(fname, dir_to_sync, ...)` 与 `DeleteFileImmediately(...)` 是两条入口，后者只给「不能再等」的场景用。`SstFileManager` 接管后，连 `DB::Open` 阶段的清理也走同一套限速——历史上这里曾经漏掉过，导致「打开库时同步删除一大批文件，把启动拖到分钟级」。

## Counters and Events

| 状态 | 语义 |
| :--- | :--- |
| `disable_delete_obsolete_files_` | 可嵌套的计数器，`>0` 时叶节点不删文件；`Enable/DisableFileDeletions()` 增减它 |
| `pending_purge_obsolete_files_` | Find 已找到可删文件、Purge 还没跑完的次数——「删除堵住」的第一手信号 |
| `delete_obsolete_files_last_run_` | 上次全量扫的时间，初值是启动时间 |

`DisableFileDeletions()` 的典型用途是备份与 checkpoint：先把文件「按住」，让 `BackupEngine` 或 checkpoint 有机会链接/拷贝，再放开。这类调用必须成对，忘记 `Enable` 的表现是磁盘只涨不降、而 MANIFEST 里一切正常。

删除真正完成之后才回调 `OnTableFileDeleted` / `OnBlobFileDeleted`，参数是 `FileDeletionInfo`：`db_name`、`file_path`、`job_id`、`status`。它标记的是「物理删除的结局」，与「账本里不再引用」不是同一时刻——这两者之间的窗口正是磁盘占用虚高的来源。

## Which Files

同样叫「过期」，五类文件的判定路径并不相同：

| 文件 | 谁判定 | 保护依据 |
| :--- | :--- | :--- |
| SST | 本流程（`sst_delete_files` + 全量差集） | 账本引用、`pending_outputs_`、快照与迭代器持有的 `SuperVersion` |
| blob | 本流程（与 blob 元数据一起判定） | 同上，且 blob 文件被多个 SST 引用时要等最后一个引用消失 |
| WAL | `WalManager` 的回收逻辑，按「已被 memtable flush 覆盖」判定 | 每个 CF 都 flush 过、日志记录才可删 |
| `OPTIONS-*` | 本流程，用独立的号段 `min_options_file_numbers_` | 号段下界，而不是账本引用 |
| 临时文件（`<number>.tmp`、`manifest`/`CURRENT` 的副本） | 直接按文件名模式识别 | 创建成功后会改名，残留即为可删 |

这解释了为什么「磁盘涨了但 MANIFEST 里文件数正常」经常是 WAL 或 OPTIONS 的问题：它们不在 SST 的账本里，`rocksdb.obsolete-sst-files-size-property` 也照不到。

还有一个不在主流程里的旁路：`ReadOptions::background_purge_on_iterator_cleanup = true` 时，迭代器析构要删的过期文件会丢进 flush 作业队列后台删——目的是避免在持有迭代器状态清理路径上做同步 unlink。

## 11.x 的变化

- **11.9**：`avoid_unnecessary_blocking_io = true` 时，`DB::Open` 发现的过期 `OPTIONS-*` 文件改由后台 purge 删除，不再同步阻塞打开线程。
- **11.11**：`use_session_tmp_dir_for_remote_compaction` 把远端压实的输出目录统一放到 `<dbname>/session_tmp/`，`DB::Open` 在恢复后清理该目录下的陈旧内容——此前这些目录直接建在 `<dbname>` 下，很难安全区分「哪些可以删」。
- **11.13**：`track_options_file_number_in_manifest` 让 OPTIONS 文件的号也进账本，回收判定不必再靠猜。
- **11.14**：prepared 摄入只保护自己暂存的文件；`recycle_log_file_num` 与 WAL 复用的截断竞态被修掉。

## Pitfalls

- `DisableFileDeletions()` 后忘记 `EnableFileDeletions()`：磁盘只涨不降，而 MANIFEST 与日志看起来一切正常。
- Find 跑过却不配对 Purge：候选挂在 `JobContext` 里，直到下一次 Find。
- 把 `delete_obsolete_files_period_micros` 调到很大：常规清理被节流，突发删除要靠 `force` 才跟得上。
- 只盯 `pending_purge_obsolete_files_` 不看 trash 目录：删除可能卡在限速而不是卡在锁。
- `rate_bytes_per_sec = 0` 以为「没限速更安全」：大批删除会直接抢前台 IO。
- 备份期间没按文件号保护，反而靠「先别删」的直觉：正确做法是 Disable + 备份完成后 Enable。
- 用文件大小猜「删没删」：账本取消引用与物理 unlink 之间有一段窗口。

## Links

- [RocksDB](/docs/CS/DB/RocksDB/RocksDB.md)
- [Versioning and Manifest](/docs/CS/DB/RocksDB/Versioning_And_Manifest.md)
- [Compaction](/docs/CS/DB/RocksDB/Compaction.md)
- [RateLimiter and SstFileManager](/docs/CS/DB/RocksDB/RateLimiter_And_SstFileManager.md)
- [Backup Engine](/docs/CS/DB/RocksDB/Backup_Engine.md)
- [Listeners and Events](/docs/CS/DB/RocksDB/Listeners_And_Events.md)

## References

1. [Source: db/db_impl/db_impl.h @ v11.14.0](https://github.com/facebook/rocksdb/blob/v11.14.0/db/db_impl/db_impl.h)
2. [Source: file/delete_scheduler.h @ v11.14.0](https://github.com/facebook/rocksdb/blob/v11.14.0/file/delete_scheduler.h)
3. [Source: include/rocksdb/listener.h @ v11.14.0](https://github.com/facebook/rocksdb/blob/v11.14.0/include/rocksdb/listener.h)
4. [Wiki: RocksDB Wiki](https://github.com/facebook/rocksdb/wiki)
