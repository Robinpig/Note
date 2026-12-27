> [!IMPORTANT]
> 本篇符号与默认值取 RocksDB v11.14.0（2026-12-02 发布）。

## Introduction

RocksDB 的观测面有三层：`Statistics` 给累计计数与时延直方图，`PerfContext` 给单次调用的分阶段耗时，`EventListener` 给**带上下文的事件**——哪个列族、哪个文件、哪次作业、成功还是失败。

三者的定位差别很大：统计回答「多少」，事件回答「哪一次、为什么」。所以需要落审计日志、需要把「这次压实为什么跑了 40 秒」记下来、需要在建表完成的第一时间拿走表属性时，只能用 `EventListener`。

它的代价也随之而来：**所有回调都在库内部线程上同步执行**。这决定了「能在回调里做什么」的边界比「能拿到什么」更值得先记住。

![图 1. EventListener 的事件面：读法——上半是一次压实触发的回调顺序，中间是文件 IO 回调带的事实，下半是错误/停顿/压力三类排障入口](./img/rocksdb-listener.svg)

## Flush, Compaction, Table Files

一次压实的完整回调链：

| 回调 | 时机 |
| :--- | :--- |
| `OnCompactionBegin` | 作业开始，拿 `CompactionJobInfo` |
| `OnSubcompactionBegin` / `OnSubcompactionCompleted` | 每个子压实 |
| `OnTableFileCreationStarted` | 输出文件开始写，只有 brief 信息 |
| `OnTableFileCreated` | 输出文件写完，带大小、表属性、状态、校验和 |
| `OnCompactionPreCommit` | 作业结束、**输入文件仍未释放**（`being_compacted` 还是 true） |
| `OnCompactionCompleted` | 作业收尾 |

`OnCompactionPreCommit`（v11.3.0 引入）存在的理由很具体：如果监听器自己维护「哪些文件正在被压实」的记账，它需要一个「文件还没被放回可挑池」的时点做清理。否则另一个线程可能在 `being_compacted` 翻回 false 之后、`OnCompactionCompleted` 之前就把同一批文件挑走，造成竞态。

flush 侧对称，但多两个细节：

- `OnManualFlushScheduled`：用户主动请求的 flush 在排队时就通知；
- `FlushOptions::listener_wait`（v11.9.0，默认 **false**）：设 true 且 `wait = true` 时，`DB::Flush()` 会一直等到这次 flush 的 `OnFlushCompleted` 回调**跑完**才返回。默认 false 时，`wait = true` 只保证结果已提交，回调可能还在后台线程上跑。

建表回调的载荷差异值得单独记：

| 回调 | 载荷 |
| :--- | :--- |
| `OnTableFileCreationStarted` | `TableFileCreationBriefInfo`：库名、列族、路径、job id、原因 |
| `OnTableFileCreated` | `TableFileCreationInfo` = brief + `file_size` + `table_properties` + `status` + `file_checksum` + `file_checksum_func_name` |

最后两个字段是整文件校验和链路在事件层的出口：想在外面维护一份「文件 → 校验和」的清单，只能从这里拿。

其他按对象划分的回调：`OnMemTableSealed`（memtable 封口，带 `first_seqno` 与一个「不晚于本表任何键」的序号上界）、`OnColumnFamilyHandleDeletionStarted`、`OnExternalFileIngested`、`OnTableFileDeleted` / `OnBlobFileDeleted`、`OnBlobFileCreationStarted` / `OnBlobFileCreated`、`OnDBShutdownBegin`（v11.4.0 起，每次关闭只打一次，**包括一次失败的 `DB::Open()` 的清理**）。

## File IO Events

文件级回调是七件套：`OnFileReadFinish`、`OnFileWriteFinish`、`OnFileFlushFinish`、`OnFileSyncFinish`、`OnFileRangeSyncFinish`、`OnFileTruncateFinish`、`OnFileCloseFinish`，载荷统一是 `FileOperationInfo`：

| 字段 | 说明 |
| :--- | :--- |
| `type` | `FileOperationType`，共 12 种：read / write / truncate / close / flush / sync / fsync / range sync / append / positioned append / open / verify |
| `path` | 文件路径（引用，不是拷贝） |
| `temperature` | 文件冷热层；**尽力提供，不保证** |
| `offset` / `length` | 这次操作的区间 |
| `duration` | 纳秒时长 |
| `start_ts` | 系统时钟 + 单调时钟的组合起点 |
| `status` | 成功与否 |

`FileOperationInfo` 用了「引用 + 常量」的设计（`path` 是 `const std::string&`，`duration` 是 `const`），意味着它只在回调期间有效，想留存必须自己拷贝。

这套回调默认是关的：`ShouldBeNotifiedOnFileIO()` 返回 false。原因写在名字里——一个块读就是一次回调，读路径会被直接拖死。只在排查「这次读到底走了哪个文件、多久」时才打开，并且最好配合采样。

## Errors, Stalls, Pressure

| 回调 | 载荷与用途 |
| :--- | :--- |
| `OnBackgroundError(reason, status)` | `BackgroundErrorReason` 覆盖 flush / compaction / write callback / memtable / manifest 写 / 无 WAL 变体 / 异步打开文件 |
| `OnErrorRecoveryBegin` / `OnErrorRecoveryCompleted` / `OnErrorRecoveryEnd` | 软错误恢复的三段 |
| `OnStallConditionsChanged` | `WriteStallInfo`：cf 名 + `cur` / `prev` 两个 `WriteStallCondition`，能直接画出「什么时候进了哪一级减速」 |
| `OnIOError` | 单次 FileSystem 操作失败的路径与状态 |
| `OnBackgroundJobPressureChanged` | 后台作业压力变化 |

`OnStallConditionsChanged` 是排障里性价比最高的一个：它给的是**状态迁移**而不是计数，配合六级停写判定能还原出「先 memtable 停、再 L0 停」的完整过程。

`CompactionJobInfo` 里还带了几项容易忽略的事实：`cf_id` / `cf_name`、`status`、`thread_id`、`job_id`（同线程内唯一）、`num_l0_files`，以及 `separate_remote_compaction_pool_selected`——这个作业是否被分到了远端压实池。v11.14.0 起，FIFO 因温度变化而拷贝的文件也会被计入 `OnTableFileCreationStarted` / `OnTableFileCreated`（带原文件的表属性）与 `CompactionJobInfo::table_properties`，此前这类拷贝在事件层是隐形的。

## Rules of the Road

四条硬规则，违反任何一条都会出问题：

1. **不要在回调里再进库**。回调与库共享线程与锁的边界，递归调用 `DB` 的接口可能直接死锁。
2. **不要在回调里做重活**。它在后台线程上同步执行，压实线程被你的日志/网络调用拖住，写放大就变成延迟放大。
3. **不要让异常穿出去**。RocksDB 不是异常安全的，回调抛异常属于未定义行为。
4. **不要假设顺序之外的时序**。同一个作业里回调顺序是稳定的；跨作业、跨线程没有任何顺序保证（`OnSubcompactionBegin` 尤其如此）。

`EventListener` 继承 `Customizable`，`Name()` 非空且注册进 `ObjectRegistry` 后可以随 OPTIONS 文件序列化/反序列化——这也是为什么它的名字必须稳定。

## 11.x 的变化

- **11.3**：新增 `OnCompactionPreCommit`，给「自己记账压实中文件」的监听器一个无竞态的清理时点。
- **11.4**：新增 `OnDBShutdownBegin`，失败的 `DB::Open()` 清理也会触发。
- **11.9**：`ReadOptions::table_filter` 改为指针（`ReadOptions` 变廉价可拷贝）；新增 `FlushOptions::listener_wait`。
- **11.11**：`uncompressed_data_size` 真正落盘、`lsm_info_at_creation` 记录建表时的层与是否底层、`compression_options` 记录完整配置——三者都通过表属性出现在 `OnTableFileCreated` 里。
- **11.14**：FIFO 温度拷贝纳入建表事件与 `CompactionJobInfo::table_properties`；修掉 `DB::OpenAndCompact()` 在 `allow_resumption` 下恢复失败时漏调 `OnSubcompactionCompleted` 的问题。

## Pitfalls

- 默认就打开文件 IO 回调：每个块读一次回调，读吞吐断崖式下跌。
- 在 `OnFlushCompleted` 里做远程上报并假设 `Flush(wait=true)` 会等它：默认 `listener_wait=false`，不等。
- 用 `OnCompactionCompleted` 清理「压实中文件」的记账：应在 `OnCompactionPreCommit` 做。
- 在回调里调 `DB::Get()` 查一下上下文：死锁风险。
- 缓存 `FileOperationInfo::path` 的引用：回调返回后即失效。
- 依赖 `temperature` 一定准确：它明确是尽力提供。
- 把 `OnSubcompactionBegin/Completed` 当严格嵌套：并发子压实之间没有顺序。

## Links

- [RocksDB](/docs/CS/DB/RocksDB/RocksDB.md)
- [Statistics](/docs/CS/DB/RocksDB/Statistics.md)
- [Table Properties](/docs/CS/DB/RocksDB/Table_Properties.md)
- [Obsolete Files](/docs/CS/DB/RocksDB/Obsolete_Files.md)
- [Compaction](/docs/CS/DB/RocksDB/Compaction.md)

## References

1. [Source: include/rocksdb/listener.h @ v11.14.0](https://github.com/facebook/rocksdb/blob/v11.14.0/include/rocksdb/listener.h)
2. [Source: include/rocksdb/table_properties.h @ v11.14.0](https://github.com/facebook/rocksdb/blob/v11.14.0/include/rocksdb/table_properties.h)
3. [Wiki: RocksDB Wiki](https://github.com/facebook/rocksdb/wiki)
