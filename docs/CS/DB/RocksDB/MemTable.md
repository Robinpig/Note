> [!IMPORTANT]
> 本篇符号与默认值取 RocksDB v11.14.0（2026-12-02 发布）。

## Introduction

写路径上真正「可写」的地方只有一个：当前列族的 **mutable memtable**。它做三件事——把字节追加进 arena、把指针插进有序结构、记录「自己有多大」。

一旦它被写满，生命周期就分成两段：

- **可写**：`mutable`，所有写线程往这里插；
- **只读待刷**：`immutable`，插到 `MemTableList` 队列尾部，等 flush 线程把它变成 L0 文件。

这两段之间只靠一个原子位衔接：`imm_flush_needed`。

![图 1. MemTable 的内部与队列：读法——上半是「一个 MemTable 里有什么」，中间是三种 Rep 的取舍，下半是 mutable → immutable → flush 的状态机](./img/rocksdb-memtable.svg)

## Inside One MemTable

`MemTable` 是 `ReadOnlyMemTable` 的子类，关键成员：

| 成员 | 作用 |
| :--- | :--- |
| `ConcurrentArena arena_` | 所有 key/value 字节都从这里分配，按块增长 |
| `MemTableRep`（默认 SkipList） | 只存**指针 + 内部键**的有序结构 |
| `range_del_table_` | 区间墓碑单独一张表，与点键分开 |
| `edits_`（`VersionEdit`） | flush 时直接交给账本，不必再扫一遍 |
| `flush_state_` | 标记「是否正在被 flush」 |

分配策略由 `arena_block_size` 决定：默认 0，表示取 `write_buffer_size / 10` 向上取整到 4 KB，且**不超过 1 MB**；合法范围是 `[4 KB, 2 GB]`，并要求按 CPU 字长对齐（不合法会被自动修正）。

两个「大小」接口要分清：

- `ApproximateMemoryUsage()` 把 rep、range_del、arena 三部分相加——这是**真实占用**，用来判断要不要停写。
- `ApproximateMemoryUsageFast()` 是廉价估算，用于高频采样——不要拿它做容量决策。

`ShouldFlushNow()` 就是这个判断的落点：它综合 arena 分配量与配置阈值，决定这块表是否已经「该封口」。

## Rep Families

「有序结构」是可替换的，`MemTableRep` 只约定接口（`Allocate` / `Insert` / `InsertKey` / `InsertWithHint` / `InsertConcurrently`），字节永远在 arena 里，Rep 只持有 `KeyHandle`（即 `void*`）。

| Rep | 结构 | 适合 | 代价 |
| :--- | :--- | :--- | :--- |
| `SkipListRep`（默认） | 跳表 | 通用；支持并发插入与重复 `<key,seq>` 检测 | 每次插入要走指针链 |
| `HashSkipListRep` | 哈希桶 + 桶内跳表 | `prefix:suffix` 型 key，前缀内迭代多、跨前缀少 | 全表迭代要重建一棵有序跳表 |
| `HashLinkListRep` | 哈希桶 + 四态桶（单节点 / 链表 / 跳表） | 前缀多、桶内条目少且偏斜 | 同上，且需 `prefix_extractor` |
| `VectorRep` | 无序 vector | 写多读少、迭代极少 | 迭代前要排序；`MarkReadOnly()` 后只排一次 |

交叉约束：

- `allow_concurrent_memtable_write` 默认 true，但只对**声明** `IsInsertConcurrentlySupported()` 的工厂有效：`SkipListFactory` 与 `VectorRepFactory`。两种哈希 rep 不声明（基类默认 false），写入会被串行化——它们省的正是原子操作。
- 并发 memtable 写与 `inplace_update_support`、`filter_deletes` **不兼容**。
- `VectorRep` 的并发靠「每批写线程本地缓冲」，官方建议配合 `unordered_write` 与批量写才有收益。
- `SkipListFactory(lookahead)` 的 `lookahead` 参数是给「连续 key 的多次 seek」用的：每次 seek 从上次位置起步，最多走 `lookahead` 步。

## MemTableList

`MemTableList` 管理「一个列族的 mutable + 一串 immutable」，核心状态只有几个：

| 字段 / 方法 | 语义 |
| :--- | :--- |
| `imm_flush_needed`（原子 bool） | 「有表等着刷」的唯一信号 |
| `num_flush_not_started_` | 还没被任何 flush 认领的 immutable 数量 |
| `IsFlushPending()` | 只有 `num_flush_not_started_ > 0` 时才为真 |
| `IsFlushPendingOrRunning()` | 有排队或有正在跑的 |

为什么 `IsFlushPending()` 要额外看计数？因为 `imm_flush_needed` 可能在「最后一个待刷表刚被认领」的竞态窗口里仍为 true——只看这个位会重复排队。代码在插入 immutable 时才把位打开，并要求计数 > 0 才认作「有待刷」。

切换流程（写路径视角）：

1. mutable 写满（`ShouldFlushNow()`）→ 建新 mutable；
2. 旧表 `MarkImmutable()`，插入 immutable 队列；
3. 置 `imm_flush_needed`，唤醒 `FlushScheduler`；
4. flush 线程认领、`SetFlushInProgress(true)`、生成 L0 文件、把 `edits_` 写进 MANIFEST；
5. 从队列移除，`ScheduleFreeMem()` 归还内存额度。

### 该刷哪个列族

v11.14.0 里有独立的 `FlushInitiator`（`memtable/flush_initiator.h`）承担「选谁刷」：

- `ReserveMem(mem, memtable_mem)` / `ScheduleFreeMem(mem)` 维护「可刷内存」总量；
- `TrySetLargestFlushableCFMem(...)` 缓存「可刷内存最大的列族」；
- `GetFlushableMemUsage()` / `HasAccurateFlushableMemUsage()` 给出判定依据与「计数是否正在重建」的状态。

它解决的是多列族场景的不公平：按 CF 顺序轮转会让小 CF 抢走 flush 机会、大 CF 越积越多；按「最大的可刷 CF 优先」，总内存压力下降最快。这也解释了为什么 `FlushReason` 需要被记录——flush 的成因（普通、恢复重试 `kErrorRecoveryRetryFlush` 等）会影响它是否算「恢复流程」，`IsRecoveryFlush()` 就是这条判据。

## Why the States Matter

三个下游行为都依赖这一层的状态：

- **写停顿的第一级**是「memtable 停写」：可写表数量耗尽（`max_write_buffer_number`）时直接拒绝新写。
- **第二级延迟**只有在 `max_write_buffer_number > 3` 时才可能触发，本质是「immutable 队列太长，该主动减速」。
- **原子 flush**（`atomic_flush = true`）要求所有列族的 immutable 一起刷，因此它看的不是单个 `MemTableList`，而是全库的集合——这也是它与 WAL 回收强耦合的原因（见 [Column_Families](/docs/CS/DB/RocksDB/Column_Families.md)）。

## 11.x 的变化

- **11.9**：压缩 auto-skip 成为块表构建器的一等特性，flush 写出时可按收益跳过压缩，memtable 落盘成本下降。
- **11.10**：修复「并发写持续产生正常 flush 请求导致库长期卡在软错误恢复」的活性 bug——它正是 memtable 与 flush 调度的交界问题。
- **11.9**：`ReadOptions::table_filter` 改为指针，读侧不再为每次读拷贝 `std::function`，减少读路径上对 memtable 视图的额外持有。
- **11.13**：`max_bgerror_resume_count <= 0` 时，flush 期间的 IO 错误从「软错误、写继续但 flush 停住」升级为**硬错误**，必须 `Resume()`；memtable 层面的表现是「表一直积压、写被停」。
- **11.14**：`FlushInitiator` 作为独立的「选谁刷」组件出现；`GetSnapshot()` 在常见路径不再抢 DB mutex（快照列表拆 16 片），减少了 flush 持锁期间对快照创建的阻塞。

## Pitfalls

- `arena_block_size` 设得很小：arena 块碎、分配开销上升；设到 1 MB 以上收益递减。
- 以为 `ApproximateMemoryUsageFast()` 能做限额判断：它是估算。
- 开了 `allow_concurrent_memtable_write` 又换非 SkipList 的 Rep：并发退化为串行（该 Rep 不支持）。
- `VectorRep` 用在「边写边迭代」的场景：迭代会触发排序，延迟尖刺。
- 只盯着 `write_buffer_size`：真正决定「何时封口」的是 `ShouldFlushNow()` 综合出来的占用。
- 多 CF 库按 CF 顺序 flush：小 CF 抢机会，大 CF 积压——这正是 `FlushInitiator` 要解决的问题。

## Links

- [RocksDB](/docs/CS/DB/RocksDB/RocksDB.md)
- [Write Path](/docs/CS/DB/RocksDB/Write_Path.md)
- [Concurrency](/docs/CS/DB/RocksDB/Concurrency.md)
- [Column Families](/docs/CS/DB/RocksDB/Column_Families.md)
- [WriteBatch](/docs/CS/DB/RocksDB/WriteBatch.md)

## References

1. [Wiki: MemTable](https://github.com/facebook/rocksdb/wiki/MemTable)
2. [Wiki: Write Stalls](https://github.com/facebook/rocksdb/wiki/Write-Stalls)
3. [Source: include/rocksdb/memtablerep.h @ v11.14.0](https://github.com/facebook/rocksdb/blob/v11.14.0/include/rocksdb/memtablerep.h)
4. [Source: db/memtable.h @ v11.14.0](https://github.com/facebook/rocksdb/blob/v11.14.0/db/memtable.h)
5. [Source: memtable/flush_initiator.h @ v11.14.0](https://github.com/facebook/rocksdb/blob/v11.14.0/memtable/flush_initiator.h)
