> [!IMPORTANT]
> 本篇符号与默认值取 RocksDB v11.14.0（2026-12-02 发布）。

## Introduction

`WriteBatch` 是 RocksDB 里唯一被「组提交、WAL、memtable、事务、摄入」共同使用的载荷格式。它的定义简单到可以写在注释里，并且**逐字节可重放**——这正是它能横跨这些子系统的原因。

`rep_` 的布局：

```text
sequence : fixed64
count    : fixed32
data     : record[count]
```

8 + 4 字节的定长头，后面跟 `count` 条记录。遍历时不需要额外索引：读头拿 count，然后顺序解析。字符串一律是 `varstring = varint32 长度 + 字节`。

![图 1. WriteBatch 的字节布局与索引：读法——上方是 rep_ 的三段结构，中间是记录族谱，下方是回滚、上限与 WBWI 三个附加物](./img/rocksdb-writebatch.svg)

## Records

每条记录以 `kType` 开头，据此决定后面跟什么：

| 记录 | 载荷 |
| :--- | :--- |
| `kTypeValue` | `varstring key`、`varstring value` |
| `kTypeDeletion` / `kTypeSingleDeletion` | `varstring key` |
| `kTypeMerge` | `varstring key`、`varstring operand` |
| `kTypeRangeDeletion` | `varstring begin`、`varstring end` |
| `kTypeColumnFamily*` 系列 | `varint32 cf_id` + 上述对应载荷 |
| `kTypeWideColumnEntity` / `kTypeColumnFamilyWideColumnEntity` | `varstring key`、`varstring 序列化实体` |
| `kTypeNoop` | 无载荷，只占位（用于对齐/占位场景） |
| 两阶段提交系列 | `kTypeBeginPrepareXID` / `kTypeEndPrepareXID` / `kTypeCommitXID` / `kTypeCommitXIDAndTimestamp` / `kTypeRollbackXID` / `kTypeBeginPersistedPrepareXID` / `kTypeBeginUnprepareXID` |

两条推论：

- **带列族的记录自带 `cf_id`**，所以一个 batch 可以原子地写多个列族——这正是跨 CF 原子写的基础。
- **事务的 prepare 记录是同一格式的扩展**，不是另一套编码。因此 WAL 里的事务状态与普通写是同一种可重放日志（见 [Transactions](/docs/CS/DB/RocksDB/Transactions.md)）。

## Reading a Batch Back

重放由 `Handler` 完成，它按记录类型分派：`PutCF` / `PutEntityCF` / `DeleteCF` / `DeleteRangeCF` / `MergeCF` / `PutBlobIndexCF` 等。

两个易错点：

- 自定义 Handler 若没实现某一族（例如 `PutEntityCF`），**默认返回 `NotSupported`**，而不是静默丢弃这条记录——所以「遍历成功」不代表「所有记录都被处理」。
- `HasPutEntity()` / `HasDeleteRange()` 是**预判位**：只有 batch 里确实有这类记录时才为真，遍历前用它决定要不要走重路径。

`sequence` 字段在 batch 被写进 WAL 之前只是「建议值」，真正生效的序号由 DB 在组提交时分配；`count` 则由每次 Append 累加（`SetCount(Count + 1)`）。

## Savepoints

回滚不需要第二份内存，因为「回滚点」就是一个三元组：

```text
SavePoint { size, count, content_flags }
```

- `SetSavePoint()` 记下当前 `rep_` 长度、记录数、以及「是否含 blob 引用/宽列」这类内容标记。
- `RollbackToSavePoint()` 把 `rep_` 截回该偏移并把 count 还原——**O(1)**，不搬数据。
- `PopSavePoint()` 只丢掉最近的标记，不改内容；没有标记时返回 `NotFound`。

另有一个独立概念：`wal_term_point`（`GetWalTerminationPoint()`），记录「这条 batch 在 WAL 里应终止于哪个点」，供事务在「先写 batch、后写提交标记」的两步之间切分使用——它和 savepoint 不是一回事。

## Bounding Memory

`SetMaxBytes(max_bytes)` 给 batch 设内存上界：超过后继续 Append 会失败，而不是无限增长。按批构造大 batch 的应用（离线导入、批量回填）要用它兜底，否则一次误构造就能把进程打爆。

## WBWI: The Indexed Batch

`WriteBatchWithIndex`（WBWI）在 `rep_` 旁边挂一棵有序索引，用于「先改、后读自己改的」：

| 能力 | 语义 |
| :--- | :--- |
| 构造 `WriteBatchWithIndex(reserved_bytes = 0, overwrite_key = false, max_bytes)` | `overwrite_key` 决定索引粒度 |
| `overwrite_key = false`（默认） | 每次更新各成一条，按 `(key, 序号)` 排序 |
| `overwrite_key = true` | 每个 key 只留一条，并维护 `count`（更新了几次） |
| `NewIterator(cf)` | 只看 batch 内的 delta |
| `NewIteratorWithBase(base)` | 「batch + DB」合成一个视图：batch 覆盖 DB |
| `GetFromBatch` / `GetFromBatchAndDB` / `MultiGetFromBatchAndDB` | 点查版本，后者把 batch 与 DB 合成一次查找 |

`WBWIIterator` 的 `count()` 只在 `overwrite_key = true` 时有效——`false` 时它不维护更新次数，读到的值没有意义。

一个内部细节：WBWI 内部按「子 batch」分组（`SubBatchCnt()`），因为跨列族的记录必须落到不同子 batch，才能各自保持有序。

## Where It Flows

同一个 `rep_` 会被四个子系统依次消费：

1. **组提交**：写线程把自己的 batch 交给 leader，leader 把它们拼成一次 WAL 写；单组上限 `max_write_batch_group_size_bytes = 1 MB`。
2. **WAL**：batch 字节原样落盘，头里的 sequence/count 决定重放边界。
3. **memtable**：`InsertInto` 逐条拆解，按 `cf_id` 分发到对应列族的 memtable（见 [MemTable](/docs/CS/DB/RocksDB/MemTable.md)）。
4. **事务**：悲观/乐观事务用 WBWI 累积改动，提交时把子 batch 展开写入。

正因为「写进去的字节和重放读到的字节完全一致」，崩溃恢复只需要会解析这一种格式。

## 11.x 的变化

- **11.10**：`atomic_replace_range` 允许部分重叠（universal 压实），并改为半开区间；与 batch 无关但同属「原子改动」的语义收敛。
- **11.11**：`DB::MultiGet` 走 `ExternalTableReader::MultiGet()`，不再逐 key 回退到单点读；带 timestamp 的 batch 记录在重放时按比较器期望的长度校验。
- **11.12**：移除 `write_global_seqno` 与 `TableProperties::external_sst_file_global_seqno_offset`，摄入路径不再改写 properties 校验和。
- **11.14**：修复「batch 写了一部分 value 到 blob 文件后失败」的记账——已写的 blob 现在计为垃圾，其 blob 文件仍可被删除；同时 `MultiGetEntityLazy` 在一个 CF 的 SuperVersion pin 下批量解析，宽列 batch 的读放大会明显下降。

## Pitfalls

- 以为 `Iterate()` 返回 OK 就等于「每条记录都处理了」：未实现的 Handler 族会返回 `NotSupported`。
- `overwrite_key = false` 却去读 `WBWIIterator::count()`：值无意义。
- 用 `WriteBatch` 构造超大 batch 而不设 `SetMaxBytes`：内存无上限。
- 把 savepoint 当「事务回滚」：它只回滚 batch 内容，不回滚已经写进 WAL/memtable 的部分。
- 依赖 batch 头里的 `sequence`：真正序号由 DB 分配。
- 混用「batch 内 cf_id」与「调用时传的 cf handle」：以记录里的 `cf_id` 为准，传错 handle 不会自动纠正。

## Links

- [RocksDB](/docs/CS/DB/RocksDB/RocksDB.md)
- [Write Path](/docs/CS/DB/RocksDB/Write_Path.md)
- [Concurrency](/docs/CS/DB/RocksDB/Concurrency.md)
- [MemTable](/docs/CS/DB/RocksDB/MemTable.md)
- [Transactions](/docs/CS/DB/RocksDB/Transactions.md)

## References

1. [Wiki: WriteBatch](https://github.com/facebook/rocksdb/wiki/Basic-Operations#writes)
2. [Wiki: Transactions](https://github.com/facebook/rocksdb/wiki/Transactions)
3. [Source: include/rocksdb/write_batch.h @ v11.14.0](https://github.com/facebook/rocksdb/blob/v11.14.0/include/rocksdb/write_batch.h)
4. [Source: db/write_batch.cc @ v11.14.0](https://github.com/facebook/rocksdb/blob/v11.14.0/db/write_batch.cc)
5. [Source: include/rocksdb/utilities/write_batch_with_index.h @ v11.14.0](https://github.com/facebook/rocksdb/blob/v11.14.0/include/rocksdb/utilities/write_batch_with_index.h)
