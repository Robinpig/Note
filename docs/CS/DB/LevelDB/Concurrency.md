> [!IMPORTANT]
> 本篇常数与默认值取 LevelDB **1.23**（tag `1.23`，commit `99b3c03`）。

## Introduction

LevelDB 的并发模型只有一句话：**一把互斥锁守住所有元数据，读写各自在必要时放锁，后台只有一条压实线程**。复杂之处不在锁的多，而在「哪些阶段必须放锁」——放得太少会把读阻塞在 fsync 上，放得太多就得靠引用计数保证对象不被销毁。

本篇按三个角色走：写者（排队 + 组批 + 放锁写日志）、读者（放锁查数据）、后台（单线程 + 重新调度）。

![图 1. 一条写路径上的锁边界：读法——`writers_` 队列决定谁当组长，组长在 WAL 与 memtable 阶段放锁，等它做完才唤醒整组；后台压实只在提交元数据时短暂拿锁](./img/leveldb-concurrency.svg)

## The Lock

`DBImpl::mutex_` 保护的东西可以列成一张表：

| 受保护 | 说明 |
| :--- | :--- |
| `mem_` / `imm_` | 指针与生命周期（对象本身靠引用计数） |
| `versions_` | 当前版本、最后序号、文件号分配 |
| `writers_` | 写队列 |
| `background_compaction_scheduled_` | 后台是否已有任务 |
| `shutting_down_` / `bg_error_` | 关闭标志、粘性错误 |
| `manual_compaction_` | 手动压实的进度 |

不在锁内的东西同样重要：memtable 内部的跳表写入、WAL 的追加、文件的读写全部在**放锁**状态完成。锁保护的是「谁指向谁」，不是「内容是什么」。

## Writer Queue and Group Commit

`Write` 的排队结构是一个 `std::deque<Writer*>` 与每个 `Writer` 自带的条件变量：

| 角色 | 行为 |
| :--- | :--- |
| 入队 | 拿锁后 `writers_.push_back(&w)` |
| 等待 | 只要「自己没完成」且「自己不是队首」就 `cv.Wait()`（释放锁让别人进） |
| 组长 | 队首负责执行整批：`MakeRoomForWrite` → `BuildBatchGroup` → 写 WAL → 写 memtable |
| 收尾 | 组长把从队首到自己（`last_writer`）的所有 `Writer` 依次唤醒并置状态 |

组批的边界被两个常量卡住：

| 规则 | 数值 |
| :--- | :--- |
| 上限 | `1 MiB` |
| 小批增速限制 | 若首批 ≤ 128 KiB，则上限改为 `首批大小 + 128 KiB` |
| sync 隔离 | 遇到「sync 的写」而组长不是 sync 时**停止合并**，避免把一次 fsync 摊给非 sync 写者 |
| 结果缓冲 | 合并结果写进 `tmp_batch_`，不破坏调用方的 `WriteBatch` |

「小批增速限制」是最容易被忽略的一条：它防止「一个 10 字节的写被塞进 1 MB 的组里，被迫等 1 MB 的 fsync 与插表」。

## Lock Release Points

写路径上有三处明确的放锁，每一处的理由都不同：

| 位置 | 放锁做什么 | 为什么必须放 |
| :--- | :--- | :--- |
| `MakeRoomForWrite` | 睡 1 ms（L0 减速）或等后台信号 | 持锁睡会把所有读与写一起冻住 |
| `log_->AddRecord` + `logfile_->Sync()` | 追加 WAL 并 fsync | fsync 可能几十毫秒，持锁会让并发读全部排队 |
| `WriteBatchInternal::InsertInto(mem_)` | 批量插 memtable | 组长是唯一写者，天然互斥；放锁让读者继续读旧数据 |

第三处依赖一个不变量：**同一时刻只有一个组长在写 memtable**。它由队首机制保证——其他写者卡在 `cv.Wait()`，不在锁内，也不可能插表。

处理完这些之后，组长重新拿锁，更新 `LastSequence`、唤醒整组、把队首让给下一位。如果 fsync 失败，会调用 `RecordBackgroundError` 把库置为「后续写全部失败」——因为此时日志状态不确定，继续写可能造成序号错乱。

## Readers

读路径的放锁点更简单：`Get` 在持锁时**先 Ref** `mem_`、`imm_`、`current`，然后整段查找都在锁外：

| 阶段 | 是否持锁 |
| :--- | :--- |
| 取快照序号、Ref 三件对象 | 持锁 |
| memtable / imm / 文件的全部查找 | **放锁** |
| `UpdateStats` 与可能的 `MaybeScheduleCompaction` | 重新持锁 |

这里的安全论证只有一条：**引用计数比锁更强**。读期间后台可能 flush 掉 `imm_`、可能用新版本替换 `current`，但读者手上的引用保证对象不会析构；`Version` 的 `files_` 是不可变的，所以文件集合也不会在半途变化。

## Background Thread

后台只有一条线程，调度器是 `MaybeScheduleCompaction`，它按顺序判四个条件：

| 条件 | 结果 |
| :--- | :--- |
| `background_compaction_scheduled_` 已为真 | 什么都不做（已有任务会自己再调度） |
| `shutting_down_` | 不再调度 |
| `bg_error_` 非 ok | 不再调度 |
| `imm_ == nullptr` 且无手动压实且 `!NeedsCompaction()` | 无活可干 |

四条都不满足才置位并 `env_->Schedule(&DBImpl::BGWork, this)`。后台任务结束时**再调一次** `MaybeScheduleCompaction`，形成「做完一件再看还有没有下一件」的自驱动链条。

`BackgroundCompaction` 的顺序也有讲究：

| 优先 | 动作 |
| :--- | :--- |
| 1 | 有 `imm_` 就先 `CompactMemTable()`（先解决写阻塞） |
| 2 | 手动压实（`CompactRange`） |
| 3 | 打分挑文件（`PickCompaction`） |
| 3a | 若 `IsTrivialMove()`：只改元数据把文件挪到下一层，不重写数据 |
| 3b | 否则 `DoCompactionWork`：读输入、归并、写输出 |

`IsTrivialMove` 是 LevelDB 少见的「免费优化」：当某文件与下层没有重叠时，压实退化成一次 `LogAndApply`，代价从「重写整个文件」变成「追加一条 VersionEdit」。

## Shutdown and Sticky Errors

两个收尾机制都靠标志位 + 条件变量：

| 机制 | 行为 |
| :--- | :--- |
| 优雅关闭 | 析构时置 `shutting_down_`，然后 `while (background_compaction_scheduled_) bg_cv_.Wait()` 等后台退出 |
| 后台错误 | 任何后台步骤失败都 `RecordBackgroundError`，此后 `MaybeScheduleCompaction` 不再调度、`MakeRoomForWrite` 直接返回该错误 |
| 关闭时的错误 | 后台在 `shutting_down_` 期间遇到的错误被忽略（不再记日志），避免关库时刷一堆无意义错误 |

`bg_error_` 的粘性是有意的：一次压实失败（例如磁盘满）之后继续服务，会让「已经写坏的状态」被当成正常状态继续扩大。

## Concurrency Budget

把上面的机制折算成「能同时发生什么」：

| 场景 | 并发度 |
| :--- | :--- |
| 多个读者并行 | 是（全部在锁外查数据） |
| 一个写者 + 多个读者 | 是（组长写日志时读者照常读） |
| 多个写者并行 | **否**（排队 + 组批，实质串行） |
| 前台写 + 后台压实 | 是（压实大部分时间不持锁） |
| 两个后台任务 | 否（单线程 + 单标志位） |

所以 LevelDB 的写吞吐靠「组批摊薄 fsync」，不靠「多线程并行写」。这一点与 RocksDB 的多线程写 + 组提交形成鲜明对比。

## Pitfalls

- **以为多线程 `Put` 能并行**：它们在 `writers_` 里排队，只有组长真正执行；提升吞吐的手段是让并发写「同时到达」以形成更大的组。
- **以为 `sync` 会合并到非 sync 组里**：`BuildBatchGroup` 遇到 sync 写会截断，不会把 fsync 摊给别人。
- **在 `sync` 失败后继续写**：库已进入粘性错误状态，后续写会立刻失败，正确做法是关库重开并检查日志。
- **以为后台有线程池**：只有一条，`imm_` 与普通压实共用它；flush 慢会直接表现为写阻塞。
- **在析构时不等后台**：`bg_cv_` 的等待是必须的，否则后台可能访问已释放的 `versions_`。

## Links

- [LevelDB](/docs/CS/DB/LevelDB/LevelDB.md)
- [Write_Path](/docs/CS/DB/LevelDB/Write_Path.md)
- [Read_Path](/docs/CS/DB/LevelDB/Read_Path.md)
- [Iterators](/docs/CS/DB/LevelDB/Iterators.md)
- [WAL_And_Recovery](/docs/CS/DB/LevelDB/WAL_And_Recovery.md)
- [Versions_and_Compaction](/docs/CS/DB/LevelDB/Versions_and_Compaction.md)

## References

- 源码：`db/db_impl.cc/.h`（`Write` / `BuildBatchGroup` / `MakeRoomForWrite` / `MaybeScheduleCompaction` / `BackgroundCompaction` / 析构）、`db/db_iter.cc`、`db/version_set.cc`（v1.23）
- 设计文档：`doc/impl.md`
