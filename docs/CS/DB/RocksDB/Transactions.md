> [!IMPORTANT]
> 本篇符号与默认值取 RocksDB v11.14.0（2026-12-02 发布）。

## Introduction

RocksDB 本体只保证两件事：**一个 `WriteBatch` 内的写入原子**，以及**快照下的一致性读**（见 [Read_Path](/docs/CS/DB/RocksDB/Read_Path.md)）。多个 key 上的 ACID 事务由 `utilities/` 层提供，两套实现各有清晰边界：

- **`TransactionDB`（悲观）**：读写时对 key 加锁，写冲突当场阻塞或失败。
- **`OptimisticTransactionDB`（乐观）**：写时只记录读集/写集，`Commit` 时校验冲突，冲突则整体重试。

两者都不是 LSM 的一部分，而是**架在 LSM 之上的事务管理层**：数据仍落在同一批 memtable/SST 里，因此事务的代价最终都变成锁等待与写放大。理解事务，先要理解「写下去的数据什么时候可见」——这正是 `TxnDBWritePolicy` 在回答的问题。

## Three Write Policies

| policy | 数据落库时点 | 可见性判定 | 成熟度 |
| :--- | :--- | :--- | :--- |
| `WRITE_COMMITTED`（**默认**） | `Commit` 时把整批写进 DB | 直接靠序号，最简单 | 生产可用 |
| `WRITE_PREPARED` | `Prepare` 阶段就写进 DB，提交号另记 | 提交缓存 + 延迟 prepared 列表 + `max_evicted_seq_` 反推 | EXPERIMENTAL |
| `WRITE_UNPREPARED` | `Prepare` **之前**就写进 DB | 依赖 `kTypeBeginUnprepareXID` 标记与回滚逻辑 | EXPERIMENTAL |

官方注释写得很直白：除 `WRITE_COMMITTED` 外的两种「不如前者成熟、验证充分、与其他特性兼容」。它们存在的理由是**两阶段提交（2PC）**：`Prepare` 之后进程崩溃，重启必须能判定「这个事务到底提交没有」，而 `WRITE_COMMITTED` 把数据推迟到 commit 才写，prepared 状态只存在于 WAL 标记里。

两种 2PC 路线的取舍：

- `WRITE_PREPARED` 先把数据写进 DB（带保留序号），提交时只更新提交缓存。读侧要判断「某条 prepared 数据是否算已提交」需要查提交缓存，为此引入 `IsInSnapshot` 的复合判定：先看 `max_evicted_seq_` 是否已越过、再看 `delayed_prepared_`、最后查 commit cache，任何一步不确定都按「已提交」保守处理。
- `WRITE_UNPREPARED` 更极端，数据在 prepare 前就写，回滚要靠专门的 unprepare 逻辑；它换来的是「prepare 阶段无需再写一次」，代价是回滚路径复杂、与 merge operand 等特性的配合要单独处理（`rollback_merge_operands` 默认 false）。

![图 1. 三种写策略的时点：读法——横轴是 2PC 的箭头，`WRITE_COMMITTED` 最靠右（提交才写）、`WRITE_PREPARED` 在中间、`WRITE_UNPREPARED` 最靠左（prepare 前就写）](./img/rocksdb-txn-policies.svg)

WAL 里能直接看到 2PC 的痕迹，这些标记只出现在 WAL、不进 SST：

| 标记 | 值 | 作用 |
| :--- | :--- | :--- |
| `kTypeBeginPrepareXID` | 0x9 | 一段 prepared batch 开始 |
| `kTypeEndPrepareXID` | 0xA | prepared batch 结束（记录 XID） |
| `kTypeCommitXID` | 0xB | 提交（记录 XID） |
| `kTypeRollbackXID` | 0xC | 回滚 |
| `kTypeBeginPersistedPrepareXID` | 0x12 | `WRITE_PREPARED` 的数据已持久化 |
| `kTypeBeginUnprepareXID` | 0x13 | `WRITE_UNPREPARED` 的提前写入 |
| `kTypeCommitXIDAndTimestamp` | 0x15 | 带时间戳的提交 |

## Pessimistic Locking

`TransactionDB` 的并发控制全在 `LockManager`：

| 组成 | 实现 | 关键参数 |
| :--- | :--- | :--- |
| 点锁 | `PointLockManager` | `num_stripes = 16`（按 key hash 分条，每条一把锁） |
| 范围锁 | `RangeLockManager`（`NewRangeLockManager()`） | 用于 `GetRangeLock`，支持区间互斥 |
| 锁表上限 | — | `max_num_locks = -1`（不限），设正值可防「长事务吃满内存」 |
| 等锁超时 | — | `transaction_lock_timeout` / `default_lock_timeout` 均为 **1000 ms** |
| 死锁检测 | 等待图 | `kInitialMaxDeadlocks = 5` 次探测上限 |

并发控制的基本动作：

1. `Transaction::Put/Delete/Merge` 只进 write batch，不立即写 DB。
2. `GetForUpdate` 才真正加锁——**读不加锁、读后要更新才加锁**，这是悲观事务的正确用法。
3. `Commit` 时把 write batch 一次性写下去。
4. 冲突时按超时策略返回 `Busy`/`TimedOut`；检测到死锁返回 `Deadlock`。

几个容易踩的点：`num_stripes` 是**锁的分片数**而不是锁的数量上限，调大减少伪冲突、增加内存；`max_num_locks` 限制的是单事务持有锁数；`GetForUpdate` 的 `exclusive` 参数决定排他/共享，共享锁只防别人写、不防别人读。

## Optimistic Transactions

`OptimisticTransactionDB` 不持锁，靠「提交时校验」：

- 事务在内存里记录**读集**（读过哪些 key、当时的序号）与写集。
- `Commit` 前逐条校验读集对应 key 的当前序号是否还等于读时的序号；不一致就返回 `Busy`，由调用方重试。
- 校验与写入之间有一段窗口，因此**乐观事务的语义是「冲突可检测，不是「绝不冲突」」**；高并发下重试率可能极高。

适合的场景是「读多写少、冲突稀疏」；一旦热点集中在少数 key 上，乐观事务的失败率会迅速上升，此时应该换悲观事务或改用单 key 原子操作。

## WriteBatchWithIndex

事务层读写都要经过 `WriteBatchWithIndex`（WBWI），它比裸 `WriteBatch` 多了三件事：

- **先写后读**：`GetFromBatchAndDB` 让事务看到自己尚未提交的写。
- **索引化查找**：按 key 建 `WriteBatchIndexEntry` 索引，支持在 batch 内做 `Seek`/`Get`。
- **Merge 累积**：batch 内的 `Merge` 记录会被保存为 operand 列表，读时与 DB 里的 base value 一起求值。

一个实现细节值得记住：WBWI 的 `overwrite_key` 默认 true，重复写同一 key 会**覆盖**前一条而不是追加——这与「batch 是操作日志」的直觉相反，目的是让「同一事务内反复改同一 key」不产生垃圾。

## Savepoints and Rollback

- `SetSavepoint()` 记录当前 batch 位置；`RollbackToSavepoint()` 把 batch 截断回去。它**只回滚本事务已写入的部分**，不影响 DB，也**不释放已经拿到的锁**。
- `Transaction::Rollback()` 丢弃整个 batch；对悲观事务而言，锁在事务结束时统一释放。
- 回滚的正确性边界：WBWI 里被覆盖的 key 无法「恢复成上一个值」（因为旧值从未写入），所以 savepoint 只适合「整段重做」的语义，不适合「部分撤销」。

## 11.9–11.14 的事务相关变化

- **11.11**：外部表可使用 DB 分配的 global seqno，事务写入的外部数据也能参与可见性判定。
- **11.12**：删除 `IngestExternalFileOptions::write_global_seqno`；新增 `rollback_deletion_type_callback`，允许应用在回滚时决定删除的语义。
- **11.14**：主库 `GetSnapshot()`/`ReleaseSnapshot()` 在常见路径不再抢 DB mutex，快照列表拆 16 个 per-CPU shard——**事务持有的读视图获取成本显著下降**，这是长事务场景里最实在的一处改进。

## Pitfalls

- `WRITE_PREPARED`/`WRITE_UNPREPARED` 仍是 EXPERIMENTAL，别在没有充分验证的业务里当默认选项。
- 悲观事务默认等锁 1 秒，热点行上表现为「偶发 `TimedOut`」；要么调大超时，要么缩短事务。
- `Get` 不加锁再 `Put` 会丢更新；需要「读-改-写」原子性必须 `GetForUpdate`。
- 事务里做大批量扫描（几万个 key）会把锁表吃满、并拉长提交窗口，事务应尽量短小。
- 乐观事务不保证不冲突，只保证冲突可检测；调用方必须实现重试。
- 跨库/跨系统的原子性**不在这层提供**，2PC 只是本库内的两阶段，外部协调仍要自己做。

## Links

- [RocksDB](/docs/CS/DB/RocksDB/RocksDB.md)
- [Write Path](/docs/CS/DB/RocksDB/Write_Path.md)
- [Column Families](/docs/CS/DB/RocksDB/Column_Families.md)
- [Read Path](/docs/CS/DB/RocksDB/Read_Path.md)
- [WAL](/docs/CS/DB/Concept/WAL.md)

## References

1. [Wiki: Transactions](https://github.com/facebook/rocksdb/wiki/Transactions)
2. [Wiki: Two-Phase Commit](https://github.com/facebook/rocksdb/wiki/Two-Phase-Commit)
3. [Source: include/rocksdb/utilities/transaction_db.h @ v11.14.0](https://github.com/facebook/rocksdb/blob/v11.14.0/include/rocksdb/utilities/transaction_db.h)
4. [Source: utilities/transactions/write_prepared_txn_db.h @ v11.14.0](https://github.com/facebook/rocksdb/blob/v11.14.0/utilities/transactions/write_prepared_txn_db.h)
5. [Source: db/dbformat.h @ v11.14.0](https://github.com/facebook/rocksdb/blob/v11.14.0/db/dbformat.h)
