> [!IMPORTANT]
> 本篇常数与默认值取 LevelDB **1.23**（tag `1.23`，commit `99b3c03`）。

## Introduction

LevelDB 里有两层缓存，名字很像、账法完全不同：

| 缓存 | 缓存的是什么 | 容量单位 | 默认容量 |
| :--- | :--- | :--- | :--- |
| table cache | 打开的 `Table` 句柄（含 `RandomAccessFile`、索引块、过滤块） | **条目数** | `max_open_files − 10`，默认 990 |
| block cache | 解压后的数据块 | **字节** | 8 MB |

一个是「别重复 open 文件」，一个是「别重复读盘」。两者共用同一个 `Cache` 接口（`LRUCache`），也共用同一套「引用计数决定谁能被淘汰」的规则。

![图 1. 两层缓存与句柄生命周期：读法——先按文件号在表缓存里换到 Table 句柄，再用 cache_id + 偏移在块缓存里换到数据块；被淘汰的只是「没人引用」的那一份](./img/leveldb-cache.svg)

## LRUCache Internals

`ShardedLRUCache` 是外层壳，把请求按哈希高位分到 16 个分片（`kNumShardBits = 4`），每片一个独立互斥锁：

| 组成 | 作用 |
| :--- | :--- |
| `table_`（哈希表） | 键 → `LRUHandle`，带引用计数 |
| `in_use_` 双向链表 | 正在被使用的条目，**不参与淘汰** |
| `lru_` 双向链表 | 可淘汰条目，队首最旧 |
| `usage_` / `capacity_` | 已用与上限，按 `charge` 累加 |

每片容量是 `(capacity + 15) / 16`——所以 8 MB 的块缓存实际是 16 × 512 KB，**单条超过 512 KB 的数据块在不空闲的分片里很难留下**。

条目的引用计数规则是整个设计的核心：

| 时机 | refs |
| :--- | :--- |
| `Insert` 后（调用方持有句柄） | 1（调用方）+ 1（缓存在表里）= 2 |
| 放进 `in_use_` 链表 | 同上，但**不可淘汰** |
| 调用方 `Release` | 减到 1，从 `in_use_` 移到 `lru_` 队尾 |
| 淘汰时被选中 | 从表里摘除并调用 deleter，但若 refs > 1 则只是摘除，等最后一个引用释放才真正销毁 |

`Insert` 里的 `while (usage_ > capacity_ && lru_.next != &lru_)` 只在 `lru_` 链表上淘汰，这保证了**正在被读的块绝不会被释放**——读者手上的指针永远有效。

## TableCache

表缓存的键是 8 字节的文件号，值是 `{RandomAccessFile, Table}`，`charge = 1`（按条目计）：

| 操作 | 行为 |
| :--- | :--- |
| `FindTable` | `Lookup` 命中即返回句柄；未命中则 `NewRandomAccessFile` + `Table::Open`（读 footer、索引块、过滤块）后 `Insert` |
| 打开失败 | **不缓存错误**，下次再试——理由写在源码注释里：错误可能是临时的，或文件被修复了 |
| `Get` | 拿到句柄后 `t->InternalGet(...)`，再 `Release(handle)`；释放前 table 不会被淘汰 |
| `Evict(number)` | 在文件成为 obsolete 时被调用，`Erase` 掉对应条目 |

`Table::Open` 的成本就是「一次随机读 footer + 一次读索引块 + 一次读过滤块」，所以句柄缓存的实际收益是**省掉 3 次小读**，而不是省掉整个文件的读取。

`max_open_files − 10` 里的 10 个名额，是留给 MANIFEST、CURRENT、LOCK、LOG、正在写的 `.log`、`.dbtmp` 等非表文件的。这个减法解释了为什么 `max_open_files` 被钳到 `[74, 50000]`：低于 74 时表缓存会小到不足以支撑一次压实（压实要同时持有输入与输出文件）。

## Block Cache

块缓存的键是 16 字节：`cache_id`（8 字节，`Table::Open` 时由 `block_cache->NewId()` 分配）+ 块偏移（8 字节）。`charge` 是块的**内存大小**（`block->size()`），不是磁盘上的压缩后大小。

为什么要 `cache_id` 而不是文件号：文件号会被复用（obsolete 之后可能被新文件拿到），而 `cache_id` 单调递增、永不复用。这样「旧表的块」与「新表的块」在缓存里天然是两个键，不需要任何版本判断。

读块的四步顺序在这里体现得最清楚：

1. 查块缓存，命中即用；
2. 未命中则按 `BlockHandle` 从文件读 `size + 5` 字节（含 trailer）；
3. 校验 CRC，按 trailer 的类型字节决定是否 Snappy 解压；
4. 插入缓存（charge = 解压后大小），并把清理回调登记给迭代器——迭代器析构时 `Release`。

第 4 步的「清理回调」是块缓存能安全工作的关键：块指针被交给迭代器，缓存的引用由回调在迭代器销毁时释放，期间该块不会被淘汰。

## Sizing

把两个缓存放在一起，才能算出「一个库实际要吃多少内存」：

| 项 | 默认 | 备注 |
| :--- | :--- | :--- |
| block cache | 8 MB | 16 分片，每片 512 KB |
| table cache | 990 条目 | 每条约「索引块 + 过滤块 + 两个文件句柄」 |
| memtable | 4 MB × 2 | 正在写 + 正在 flush |
| 快照/迭代器持有的块 | 不计入容量上限之外的额外占用 | 引用中的块不淘汰，会把 `usage_` 推过 `capacity_` |

最后一行是现场最常见的误判：**`usage_` 可以临时超过 `capacity_`**，因为淘汰只能从 `lru_` 链上摘，正在被引用的块动不了。所以「块缓存 8 MB」是目标值，不是硬上限。

## Interaction with Compaction

压实与缓存的关系是「制造废弃 + 及时清理」：

| 动作 | 对缓存的影响 |
| :--- | :--- |
| 压实产出新文件 | 打开新表、插入表缓存；新块按需进块缓存 |
| 文件变 obsolete | `RemoveObsoleteFiles` 里对每个废弃文件调 `table_cache_->Evict(number)` |
| 表被淘汰 | 它的 `cache_id` 不再被引用，旧块成为「永远不会命中的垃圾」，靠 LRU 自然挤出 |
| 迭代器跨压实存活 | 旧文件被删除但句柄仍被迭代器持有，`unlink` 后文件在最后一个句柄关闭时才真正消失 |

第 3 行是 LevelDB 一个不明显但有意为之的取舍：**块缓存不主动清旧表的块**，因为清它需要遍历 16 个分片并比对 `cache_id`，代价大于收益；反正这些块不会再命中，LRU 会自然把它们挤掉。

## Pitfalls

- **以为调大 `max_open_files` 就能提升读性能**：它只影响表缓存条目数，块缓存是独立参数（`Options::block_cache`）。
- **以为块缓存容量的单位是「块数」**：按字节计，`charge` 是解压后的内存大小，压缩率高时同一份磁盘数据会占更多缓存。
- **忽略 16 分片**：单个超大块（例如把 `block_size` 调到 256 KB 后仍遇到超长记录）可能挤不进某个分片。
- **在 `Options` 里自建 `block_cache` 后忘了共享**：多个 DB 共享同一个 `Cache` 是合法且常见的用法，但容量与淘汰是全局的，容量要按「所有库合计」来设。
- **以为表缓存的 10 个保留名额可配**：它是编译期常量 `kNumNonTableCacheFiles`，`max_open_files` 再怎么调也不会变。

## Links

- [LevelDB](/docs/CS/DB/LevelDB/LevelDB.md)
- [Read_Path](/docs/CS/DB/LevelDB/Read_Path.md)
- [Table_Format](/docs/CS/DB/LevelDB/Table_Format.md)
- [WAL_And_Recovery](/docs/CS/DB/LevelDB/WAL_And_Recovery.md)
- [Versions_and_Compaction](/docs/CS/DB/LevelDB/Versions_and_Compaction.md)

## References

- 源码：`util/cache.cc`（`LRUCache` / `ShardedLRUCache`）、`db/table_cache.cc`、`table/table.cc`（`Open` / `BlockReader`）、`db/filename.cc`、`include/leveldb/options.h`（v1.23）
- 设计文档：`doc/impl.md`
