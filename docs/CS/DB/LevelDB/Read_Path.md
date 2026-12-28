> [!IMPORTANT]
> 本篇符号与默认值取 LevelDB **1.23**（tag `1.23`，commit `99b3c03`）。

## Introduction

一次 `Get(key, &value)` 的成本由三件事决定：**查几层**、**每层查几个文件**、**每次查文件读几块**。LevelDB 把前两件事写死在几何里（7 层、L0 可重叠、层内二分），第三件事交给索引块、过滤块与 block cache。

本篇按调用顺序把这条路径走完，重点在三个常被跳过的细节：**快照序号怎么进查找键**、**L0 为什么要按文件号倒序**、**「多读了一个文件」这件事怎么被记成压实理由**。

![图 1. 一次点查的完整路径：读法——先取快照序号拼出查找键，memtable 与 imm 各一次 seek，然后逐层查文件；L0 全扫重叠文件、L1..L6 只查一个，每读一个文件都要过索引、过滤区与块缓存](./img/leveldb-read-path.svg)

## Snapshot and LookupKey

读的第一件事不是查数据，而是**定一个序号**：

| 情形 | 取的序号 |
| :--- | :--- |
| 未传 `ReadOptions::snapshot` | `VersionSet::LastSequence()`，即「此刻已提交的最大序号」 |
| 传了快照 | 该快照登记时的序号 |

拿到序号后拼 `LookupKey`：

```text
varint32(internal_key_size) | user_key | fixed64(seq << 8 | kValueTypeForSeek)
```

尾部类型用 `kValueTypeForSeek = kTypeValue = 1`，这是全篇最巧妙的一行：类型值越大，同序号下的内部键排序越靠后；用最大的类型值，就保证 `Seek` 落在「同 user key 的第一条版本」之前——因为同 key 的版本按序号降序排在前面，而序号相同的情况下不会有两条类型不同的记录（同一个序号只属于一条写入）。

所以一次读只需要「一次 seek + 最多几次逐条前进」，不需要在文件里回退。

## MemTable First

`DBImpl::Get` 在持锁状态下**先 Ref 三样东西**（`mem_`、`imm_`、`current`），然后立刻释放锁去查：

1. `mem->Get(lkey, ...)`；
2. `imm->Get(lkey, ...)`（若存在）；
3. 都未命中才进 `current->Get(...)`。

先 Ref 后放锁是关键：读的过程中后台可能把 `imm_` flush 掉、把 `current` 换成新版本；引用计数保证这些对象在本次读结束前不被销毁。版本号更低但还没 flush 的数据一定在 `imm_` 里，所以「mem → imm → 文件」这个顺序不会漏数据。

memtable 的查找是一段**前缀扫描**而不是精确匹配：从 `Seek` 位置开始逐条前进，直到 user key 变化就停；遇到第一条「序号 ≤ 快照」的记录即返回，遇见删除标记则返回 `NotFound`。

## Levels and Files

`Version::Get` 遍历所有可能包含该 user key 的文件，规则按层不同：

| 层 | 选文件方式 | 最坏读文件数 |
| :--- | :--- | :--- |
| L0 | 先筛出 `smallest ≤ user_key ≤ largest` 的文件，再**按文件号倒序**（`NewestFirst`） | 全部重叠文件 |
| L1..L6 | 按内部键二分（`FindFile` 找第一个 `largest >= internal_key`），命中后再判 `smallest > user_key` 则跳过 | **1 个** |

L0 必须倒序的原因不是性能而是**正确性**：L0 文件来自不同 memtable，序号区间互相重叠，同一个 user key 在多个文件里都可能有版本；新文件里的版本序号更大，先读到它才能得到「最新的可见版本」。

层内二分用**内部键**而不是 user key 比较，所以 `largest` 与查找键的关系是「先比 user key，再比序号」。多版本并存时，这一条保证了「同一 user key 的旧版本文件不会被误跳过」。

## Seek Accounting

「读放大」在 LevelDB 里不只是统计，它**直接驱动压实**：

| 机制 | 做法 |
| :--- | :--- |
| 判定 | 一次 `Get` 里若 `Match` 被调用第二次，就把**第一个**被读的文件记为 `seek_file` |
| 记账 | `UpdateStats` 把 `seek_file->allowed_seeks` 减 1 |
| 初值 | 文件进入版本时按 `file_size / 16 KiB` 计算，下限 100 |
| 后果 | 归零且当前没有候选时，把该文件设为 `file_to_compact_`，触发一次「只为一个文件」的压实 |

所以「读得贵」在这里会被换算成「写一次把它搬走」：读放大用写放大来偿还。反过来，`allowed_seeks` 的下限 100 意味着一个很小的文件至少要挨 100 次冤枉读才值得搬。

## Table and Block

轮到文件时，读取链是四段：

| 步骤 | 动作 | 缓存 |
| :--- | :--- | :--- |
| 1 | `TableCache::Get` 拿 table 句柄 | 句柄 LRU，命中即省一次 open |
| 2 | 索引块 `Seek(internal_key)` 得到 `BlockHandle` | 索引块常驻 table 句柄 |
| 3 | 过滤块按 `handle.offset() / 2048` 找区，`KeyMayMatch` | 过滤块同样挂在句柄上 |
| 4 | `BlockReader` 读数据块：先查 block cache，再读、解压、校验 CRC、插缓存 | 块缓存按「cache_id + 块偏移」为键 |

第 3 步的位置很关键：过滤判断发生在**解码 `BlockHandle` 之后、读数据块之前**，用的是块的**文件偏移**而不是键。因为过滤块本身是按偏移分区的，这正是它能用的唯一方式。

第 4 步的缓存键是 `(cache_id, offset)`，`cache_id` 由 `block_cache->NewId()` 在 `Table::Open` 时分配：同一份打开的表里，同一偏移永远对应同一块；表被关掉后 `cache_id` 不复用，旧块自然失效，不需要版本号参与。

## Read Amplification

把上面的路径折算成「一次点查读几个文件」：

| 情形 | 文件数 | 备注 |
| :--- | :--- | :--- |
| 命中 memtable | 0 | 只花一次跳表 seek |
| 命中 imm | 0 | 同上 |
| 未命中、L0 有 k 个重叠文件 | k | 每个都要过索引与过滤区 |
| 逐层未命中到底 | 6 | 每层最多一个文件 |
| 开过滤器的深层未命中 | 约 6 × p | p 是假阳性率，10 位约 0.84% |

这张表解释了两件事：为什么 `Put` 之后立刻 `Get` 很快（memtable 命中），以及为什么「大量查不存在的键」在不开过滤器时最贵（每层一次真读盘）。

## Iterator vs Get

迭代器走的是另一条路径，代价结构不同：

| 维度 | `Get` | 迭代器 |
| :--- | :--- | :--- |
| 结构 | 逐层直接查文件 | `MergingIterator` 持有每层一个子迭代器 |
| 重叠处理 | 命中即返回 | 每个子迭代器都可能吐同一个 user key，由上层去重 |
| 计费 | 一次读触达多文件即记账 | 每次跨文件 seek 时 `RecordReadSample` 记账 |
| 快照 | 单次读内固定 | 迭代器创建时固定，之后不再变化 |

`DBIter` 的职责是「把一个可能有多版本、多墓碑的流折叠成对外可见的键值流」，细节留在迭代器专题；这里只需记住：**点查是「找到就停」，迭代是「按序推进并持续过滤」**。

## Pitfalls

- **在长事务里长期持有快照**：读会一直按旧序号查，压实无法回收旧版本，磁盘与读放大同时上涨。
- **以为 L0 会按 key 排序查**：L0 按文件号倒序，一旦顺序反过来就会读到旧版本。
- **把 `allowed_seeks` 当成「读次数上限」**：它只在「一次读读多个文件」时递减，单文件命中永远不扣。
- **以为开了过滤器就能省层数**：过滤器只把「读进去发现没有」削掉，层数不变；6 层仍然要 6 次索引查找。
- **用 `Get` 做前缀扫描**：`Get` 只支持精确键；前缀扫描必须用迭代器 + `Seek(prefix)`，且 LevelDB 没有前缀过滤器可用。

## Links

- [LevelDB](/docs/CS/DB/LevelDB/LevelDB.md)
- [Write_Path](/docs/CS/DB/LevelDB/Write_Path.md)
- [Table_Format](/docs/CS/DB/LevelDB/Table_Format.md)
- [MemTable_And_SkipList](/docs/CS/DB/LevelDB/MemTable_And_SkipList.md)
- [Versions_and_Compaction](/docs/CS/DB/LevelDB/Versions_and_Compaction.md)
- [BloomFilter](/docs/CS/DB/LevelDB/BloomFilter.md)

## References

- 源码：`db/db_impl.cc`（`Get`）、`db/version_set.cc`（`Get` / `ForEachOverlapping` / `UpdateStats`）、`db/table_cache.cc`、`table/table.cc`（`InternalGet`）、`table/block.cc`、`db/dbformat.cc`（`LookupKey`）（v1.23）
- 设计文档：`doc/impl.md`（随源码分发）
- Wiki: LevelDB Wiki → https://github.com/google/leveldb/wiki
