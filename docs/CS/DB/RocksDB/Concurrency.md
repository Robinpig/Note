> [!IMPORTANT]
> 本篇符号与默认值取 RocksDB v11.14.0（2026-12-02 发布）。

## Introduction

RocksDB 的写入并发不是「一把锁 + 多线程」，而是一条**流水线**：多个用户线程排进 `WriteThread`，其中一个被选为 leader，替整组人写一次 WAL、插一次 memtable，其余人只等结果。默认配置下这条流水线已经能让 memtable 插入并行，而 WAL 仍是一次组写。

四种写队列模式的区别，本质上只回答一个问题：**谁必须等谁**。搞清这一点，就不会把 `unordered_write` 当成「免费加速」。

## One Write, Step by Step

一次 `Put` 在写线程里要过五道关（细节见 [Write_Path](/docs/CS/DB/RocksDB/Write_Path.md)）：

1. 进队：写入者进入 `WriteThread` 的队列，尝试成为 leader。
2. 组写 WAL：leader 把队列里所有可组的 batch 拼成一次 `WriteToWAL`，可选 `sync`。
3. 插 memtable：把每个 batch 的键值插进 memtable（默认**并行**）。
4. 发布序号：`last_sequence` 推进到本组最大序号。
5. 唤醒 follower：整组返回。

关键点是「序号发布」这一步：**只有当所有小于该序号的写都完成时，序号才能前进**，否则快照就不再是不可变视图。四种模式改的就是这一步与第 3 步的相对顺序。

![图 1. 四种写并发模式：读法——每一行是一个模式，差别只在 WAL 与 memtable 之间谁等谁](./img/rocksdb-concurrency.svg)

## Four Modes

| 模式 | 开关 | 默认 | WAL | memtable | 一致性 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 单队列组提交 | — | **是** | 一次组写 | 各线程并行插 | 完整 |
| 双队列 | `two_write_queues = true` | false | 主队列 + 第二队列（仅 WAL） | 主队列内并行 | 完整（可提前 sync） |
| 流水线 | `enable_pipelined_write = true` | false | 先写 WAL | 后写 memtable，与下一组 WAL 重叠 | 完整 |
| 乱序 | `unordered_write = true` | false | 顺序 | 允许乱序落地 | **快照不可变被放宽** |

## The Default: Group Commit + Parallel Insert

默认路径有三个必须记住的事实：

- **`allow_concurrent_memtable_write = true`**：follower 不必等 leader 插完 memtable，大家并行往 skiplist 里插。这个能力**只对 `SkipListFactory` 有效**，且与 `inplace_update_support`、`filter_deletes` 不兼容。
- **`enable_write_thread_adaptive_yield = true`**：follower 先自旋一小段时间再睡，避免「刚放开锁就被唤醒」的上下文切换。官方建议开并发插 memtable 时一定开它。
- **组大小受 `max_write_batch_group_size_bytes` 约束**（默认 1 MB）：leader 的写量超过该上限的 1/8 时就会截断本组，避免一组太大拖长尾延迟。

关掉并发插 memtable 的影响是线性的：`allow_concurrent_memtable_write = false` 时 follower 要等 leader 插完才返回，吞吐随线程数增加反而下降。

## two_write_queues

置 `two_write_queues = true` 后出现两个队列：

- **主队列**：写 WAL 并插 memtable，**序号只由它发布**。
- **第二队列**：只写 WAL，不插 memtable，因此可以**提前 `sync`** 而不必等 memtable 插入完成。

它存在的意义是两阶段提交的 prepare 阶段：事务 prepare 必须尽快落盘（否则崩溃会丢 prepared 状态），但它又不需要立即可见。把「落盘」与「可见」拆到两个队列，prepare 的延迟就从「等 memtable」降到「等 WAL」。

对普通 `Put`，这个模式几乎没有收益，反而多一层队列开销。

## Pipelined Write

`enable_pipelined_write = true` 是另一种拆法：同一个写线程**先**进 WAL 写队列，写完再进 memtable 写队列。于是「第 N 组的 memtable 插入」可以和「第 N+1 组的 WAL 写」重叠。

头文件给出的收益是写吞吐提升、以及**两阶段提交 prepare 阶段延迟下降**；代价是队列结构更复杂，`WriteThread` 内部要维护两组状态。

注意它与 `two_write_queues` 的关系：两者都拆队列，但拆的维度不同——前者按「阶段」拆，后者按「是否需要 memtable」拆。官方不建议同时开（语义叠加后收益递减、排查困难）。

## unordered_write

`unordered_write = true` 是唯一一个**主动放宽一致性**的开关。头文件的措辞很明确：它牺牲「快照的不可变性」，因此 `Get(snapshot)`、`MultiGet`、`Iterator` 的「一致时间点视图」都不再成立。

但有一条底线被保留：**Read-Your-Own-Write 仍然成立**——你自己刚写的、序号更大的记录，自己一定读得到。被放宽的是反面：拿快照之后，**序号更小但尚未落 memtable 的写**仍可能在稍后变得对快照可见。

如果应用不能接受，官方的出路是：用 `TransactionDB` + `WRITE_PREPARED` 写策略 + `two_write_queues = true`，这样既拿到 `unordered_write` 的吞吐，又恢复不可变快照。这也是为什么这两个开关经常一起出现。

一个实用判断：**只要业务依赖「快照读出一致的历史视图」（备份、导出、长迭代器），就不要开 `unordered_write`**。

## Rate Limiting and Stalls

写并发还有一个「反方向」的控制器：`WriteController`。

- 默认限速 **32 MB/s**，低优先级写（`low_pri_rate_bytes_per_sec`）默认 **1 MB/s**，每 1 ms 补充一次令牌。
- 限速触发时，写线程不是失败，而是**睡一小段**（最小 1 ms）再继续。
- 限速之上还有六档写停顿（见 [Write_Path](/docs/CS/DB/RocksDB/Write_Path.md)）：`max_write_buffer_number`、L0 文件数、pending compaction bytes 分别给出 STOP 与 DELAY。

因此「写变慢」在 RocksDB 里通常不是锁的问题，而是**限速或停顿**：先看 `rocksdb.stall-micros`、`rocksdb.actual-delayed-write-rate`，再看 `rocksdb.num-running-flushes/compactions`，最后才怀疑并发模式。

## 11.x 的变化

- **11.9**：按列族粒度的 `AbortCompactions`/`ResumeCompactions` 让「临时停写」不必影响整库的后台线程。
- **11.10**：`WriteBufferFlushPolicy`（11.12 完善）允许对 memtable 的 flush 时机做策略化控制，间接影响写队列的阻塞点。
- **11.13**：`max_bgerror_resume_count <= 0` 时，压实/flush 的可重试 IO 错误升级为硬错误，必须 `DB::Resume()`——写线程会看到「卡住」而不是「重试」。
- **11.14**：实验性 live tuning 允许运行时改一部分选项，包括限速相关参数；`use_separate_remote_compaction_pool` 把远端压实从本地线程池里剥离。

## Pitfalls

- 开 `unordered_write` 却仍用快照做一致性导出：结果是「同一快照两次读到不同数据」。
- 同时开 `two_write_queues` 与 `enable_pipelined_write`：收益不叠加，问题叠加。
- 自定义 memtable 工厂 + `allow_concurrent_memtable_write = true`：除 skiplist 外都不支持并发插，表现为断言失败或隐性串行。
- 用 `SyncPoint`/`WriteOptions::sync = true` 逐条刷盘：组提交被拆碎，吞吐掉一个量级；正确做法是批量写 + 组内 sync。
- 把写停顿当成「磁盘慢」：先确认是 L0 文件数还是 pending compaction bytes 触发的，再决定加线程还是调阈值。

## Links

- [RocksDB](/docs/CS/DB/RocksDB/RocksDB.md)
- [Write Path](/docs/CS/DB/RocksDB/Write_Path.md)
- [Compaction](/docs/CS/DB/RocksDB/Compaction.md)
- [Transactions](/docs/CS/DB/RocksDB/Transactions.md)
- [Column Families](/docs/CS/DB/RocksDB/Column_Families.md)

## References

1. [Wiki: Write Stalls](https://github.com/facebook/rocksdb/wiki/Write-Stalls)
2. [Wiki: Two-Phase Commit](https://github.com/facebook/rocksdb/wiki/Two-Phase-Commit-Implementation)
3. [Source: include/rocksdb/options.h @ v11.14.0](https://github.com/facebook/rocksdb/blob/v11.14.0/include/rocksdb/options.h)
4. [Source: db/write_thread.h @ v11.14.0](https://github.com/facebook/rocksdb/blob/v11.14.0/db/write_thread.h)
5. [Source: db/write_controller.h @ v11.14.0](https://github.com/facebook/rocksdb/blob/v11.14.0/db/write_controller.h)
