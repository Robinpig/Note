> [!IMPORTANT]
> 本篇符号与默认值取 RocksDB v11.14.0（2026-12-02 发布）。

## Introduction

RocksDB 的 MVCC 比大多数人想的便宜：**快照（Snapshot）不是一份数据拷贝，而是一个序号**。

一次 `DB::GetSnapshot()` 只做两件事：读一下当前的 `last_sequence`，把这个数字记进一个 `SnapshotImpl`。没有内存分配潮、没有写时复制、没有阻塞写入。之后所有「读到哪个版本」的判断，都退化成一句比较：**记录的序号大于快照序号，就跳过**。

正因为这么轻，它容易被误用——尤其是「快照能阻止文件被删」这个直觉，只在**最旧快照**身上成立。

![图 1. 快照的序号语义与 16 片列表：读法——第一行是「取号、过滤」，第二行是 16 片快照列表，第三行是摄入阶段的 BlockNew 门闸](./img/rocksdb-snapshot.svg)

## A Snapshot Is a Sequence Number

写路径的每条记录都以 `(seq, type)` 结尾（见 [Table_Format](/docs/CS/DB/RocksDB/Table_Format.md)），`seq` 就是版本号。`Snapshot` 抽象类暴露三个读法：

| 方法 | 内容 |
| :--- | :--- |
| `GetSequenceNumber()` | 快照捕获的序号，可见性判断的唯一依据 |
| `GetUnixTime()` | 创建时刻（秒），用于诊断「快照开了多久没释放」 |
| `GetTimestamp()` | 用户时间戳（timestamp API 下的逻辑时间） |

`ManagedSnapshot` 是 RAII 包装：构造建快照、析构释放。**没有 RAII 的代码里，`ReleaseSnapshot` 漏掉就是内存与「旧版本无法回收」双重泄漏**。

`SnapshotImpl` 里还有两个不该被忽略的字段：

- `min_uncommitted_`：建快照时「最小的未提交序号」，初值 `kMinUnCommittedSeq`。`WritePrepared` 事务靠它把 `IsInSnapshot` 的查询范围卡住——否则一个快照要检查整张 prepared 集合。
- `is_write_conflict_boundary_`：标记「这个快照是否被事务用作写冲突检查边界」。只有这种快照才会参与 `oldest_write_conflict_snapshot` 的计算，也就是说**普通只读快照不会拖慢冲突检测**。

## Read Semantics

读一个 key 时，查找顺序不变（mem → imm → L0 → Ln），变的是「接受哪个版本」：

1. 自新向旧扫描，取**第一条** `seq <= snapshot_seq` 的记录。
2. 中间遇到的更新版本直接跳过，计入「跳过的内部键」统计。
3. 若没有快照，就用「读时刻的 last_sequence」——这正是 `ReadOptions::snapshot = nullptr` 的语义：读到一个隐式的一致点。

两个推论值得记住：

- **Read-Your-Own-Write**：写完成后 `last_sequence` 已推进，所以不传快照的读一定能看到自己的写。
- **快照的不可变性依赖写入侧的顺序**：`unordered_write = true` 会放宽这一点（见 [Concurrency](/docs/CS/DB/RocksDB/Concurrency.md)），此时拿快照后仍可能有更小序号的写「稍后变得可见」。

## The Snapshot List

v11.14 把「一张全局快照链表 + 一把锁」改成了 **16 片（`kNumShards = 16`）**：

- 建快照时按 `port::PhysicalCoreID() & 15` 选片，取不到物理核号则用线程级回退值。
- 每片一把 mutex、一条按序号升序的双向链表；**创建与释放只碰自己那一片**，所以不同 CPU 上的高频建/释快照不再共享一把锁。
- `shard` 锁是**叶子锁**：允许「持 DB mutex 再拿 shard 锁」，反向不允许；需要多片时按**下标顺序**加锁，避免死锁。
- `OldestOr()` 会锁全片后返回最旧序号（或回调给出的空值），并在持锁状态下读 `last_sequence`——保证「此刻之后新建的快照序号不会更小」。

分片带来一个必须接受的语义：`GetAll()` 是**逐片拷贝**的，并发创建的快照可能不出现在结果里。这对「算 oldest」无害（保守即可），对「精确枚举」就不适用。

## BlockNew: The Ingestion Gate

外部 SST 摄入（ingest）需要「先检查没有冲突快照，再安装文件」的串行语义。分片之后这个语义靠一个门闸实现：

- 摄入方调用 `BlockNew()`，此后**不持 DB mutex 的创建者**会被要求「带 DB mutex 重试」（`kRetryWithDBMutex`）。
- 已经持有 DB mutex 的调用方仍可直接建快照——`LogAndApply` 中途故意放开 DB mutex 时，快照创建不会被这个门闸卡死。
- `AnySnapshotWhileNewBlocked()` 在门闸生效期间逐片检查，避免一次性锁住全部 16 片（摄入方可能已持有很多列族锁）。

这是一处很典型的设计权衡：**用「重试」换「不阻塞」**。

## Snapshots and Compaction

快照本身不删数据，但它通过「最旧快照」影响压实与文件清理：

- 压实不会丢掉「比最旧快照更旧」的版本——否则快照读不到历史。
- 底部层压实的「单删除 / 删除」优化，在存在快照时会被保守化处理。
- obsolete 文件判定要保证「所有仍被 Version 引用或快照需要的文件」都在（见 [Versioning_And_Manifest](/docs/CS/DB/RocksDB/Versioning_And_Manifest.md)）。

所以「快照泄漏」的后果不是内存涨，而是**磁盘涨 + 压实效率下降**：一张长期不放的快照会把所有被它覆盖的历史版本钉在盘上。生产环境里应监控最旧快照的 `GetUnixTime()`，超时就告警。

## Snapshot, Transaction, Timestamp

三种「时间点」不要混：

| 机制 | 捕获什么 | 用途 |
| :--- | :--- | :--- |
| DB `Snapshot` | 一个 `SequenceNumber` | 只读的一致视图、备份、长迭代 |
| 事务快照 | 序号 + `min_uncommitted_` + 冲突边界标记 | 乐观事务的冲突检测、`WritePrepared` 的可见性 |
| 时间戳快照（timestamp API） | 用户提供的 `ts` | 按业务时间读历史（`GetSnapshot(ts)` 走 `TimestampedSnapshotList`） |

`TimestampedSnapshotList` 按 `ts` 建索引，支持「给我 ≤ 某 ts 的最新快照」与「按区间批量释放旧快照」，但它**所有操作都必须在 DB mutex 下**——它是慢路径，不是高频路径。

一个实践口径：**业务用时间戳快照表达「读历史」，用序号快照表达「读一致」，两者不要互相替代**。时间戳需要 `persist_user_defined_timestamps` 与比较器配合，序号快照则完全不需要额外配置。

## 11.x 的变化

- **11.9**：快照列表分片（16 片、按物理核选片），`GetSnapshot`/`ReleaseSnapshot` 常见路径不再抢 DB mutex。
- **11.9**：惰性实体读让「快照下读宽列」不必整实体物化。
- **11.12**：`creation_time` 语义改为 `oldest_ancestor_time`，快照相关的「文件年龄」判断随之变化。
- **11.14**：`SplitDB`/`MergeDB` 让快照与文件归属跨 DB 拆分时需要考虑 `db_ownership_start_time`。

## Pitfalls

- 认为快照会「冻结」整个 DB：它只冻结可见性，写入照常进行。
- 忘记 `ReleaseSnapshot`：内存泄漏是小事，磁盘与压实退化是大事；用 `ManagedSnapshot` 或 `WriteBatch` 的作用域包住。
- 在 `unordered_write = true` 下依赖快照做一致性导出：会读到「本该更旧却刚可见」的数据。
- 用时间戳快照做高频读：它走 DB mutex，吞吐上不去。
- 把「最旧快照」当成「快照总数」指标：真正要盯的是最旧快照的年龄，而不是数量。

## Links

- [RocksDB](/docs/CS/DB/RocksDB/RocksDB.md)
- [Read Path](/docs/CS/DB/RocksDB/Read_Path.md)
- [Transactions](/docs/CS/DB/RocksDB/Transactions.md)
- [Compaction](/docs/CS/DB/RocksDB/Compaction.md)
- [Versioning and Manifest](/docs/CS/DB/RocksDB/Versioning_And_Manifest.md)

## References

1. [Wiki: Transactions](https://github.com/facebook/rocksdb/wiki/Transactions)
2. [Wiki: Timestamp](https://github.com/facebook/rocksdb/wiki/Timestamp)
3. [Source: include/rocksdb/snapshot.h @ v11.14.0](https://github.com/facebook/rocksdb/blob/v11.14.0/include/rocksdb/snapshot.h)
4. [Source: db/snapshot_impl.h @ v11.14.0](https://github.com/facebook/rocksdb/blob/v11.14.0/db/snapshot_impl.h)
5. [Source: db/snapshot_impl.cc @ v11.14.0](https://github.com/facebook/rocksdb/blob/v11.14.0/db/snapshot_impl.cc)
