## Introduction

Memcached 的索引是一张**链式哈希表**：一次 hash 定位 bucket，遍历该 bucket 的单向链表比 key。它要同时满足两个互相冲突的要求——查找必须是常数级，扩容时又不能停顿服务。解法是「桶数翻倍 + 扩容期双表并存 + 后台逐步搬迁」，代价是一次额外链表查找和一小段双表内存。

索引本身不存数据，只存 item 指针；item 的 `h_next` 串起同桶链表。所以「表里有什么」和「内存里有什么」是两件事：`assoc_delete` 只是摘链，chunk 的归还在别处（见 [Memory Allocation](/docs/CS/DB/Memcached/Memory_Allocation.md)）。

![图 1. 哈希表与渐进式扩容——读法：先看桶与锁的对应，再看扩容时游标把表劈成两半，最后理解为什么查询要查两次。](./img/mc-hash-assoc.svg)

## Two Tables, Two Bit Ranges

最容易看错的一点：Memcached 里有**两张按 hash 值索引的表**，规模由完全不同的参数决定。

| 表 | 元素 | 规模 | 由谁决定 |
| :-- | :-- | :-- | :-- |
| 桶表 `primary_hashtable` | 每桶一个 item 头指针 | `1 << hashpower`，默认 65536 | `-o hashpower`（初始）、运行期自动扩容 |
| 锁表 `item_locks` | 每格一把 `pthread_mutex_t` | `1 << item_lock_hashpower` | `-t`（worker 线程数），启动时定死 |

取值方式都是「取 hv 的低若干位」：锁下标用 `hv & hashmask(item_lock_hashpower)`，桶下标用 `hv & hashmask(hashpower)`。源码注释点明了关键性质——**桶的位数 N 大于锁的位数 M**，所以一把锁覆盖的是一整批桶。这让搬表线程可以只抢一把锁就安全搬完旧表的某个桶，不需要任何全局锁。

![图 2. 锁表与桶表的规模来源——读法：先看同一个 hv 被切成「低位给锁、其余给桶」，再看两张表的规模各自随什么变化，最后理解共享一把锁的后果。](./img/mc-hash-locks.svg)

### Lock Table Sizing

锁表规模完全跟着线程数走（`memcached_thread_init`）：

| worker 数 | 锁表大小 |
| :-- | :-- |
| `< 3` | 2^10 = 1024 |
| `= 3` | 2^11 = 2048 |
| `= 4`（默认） | 2^12 = 4096 |
| `≤ 10` | 2^13 = 8192 |
| `≤ 20` | 2^14 = 16384 |
| `> 20` | 2^15 = 32768 |

启动时还有一条硬校验：**`hashpower` 必须大于锁表的 power**，否则直接打印

```text
Hash table power size (16) cannot be equal to or less than item lock table (12)
```

然后退出。这条约束保证了「一把锁覆盖的桶集合」在搬表时是自洽的。

默认 4 线程 = 4096 把锁，对应 65536 个桶，平均 **16 个桶共用一把锁**。所以热点 key 的争用不取决于桶数，而取决于它们 hash 低位是否撞在同一把锁上。

## Incremental Expansion

扩容的触发点在插入路径上：`assoc_insert` 之后检查

```text
curr_items > (hashsize(hashpower) * 3) / 2 && hashpower < HASHPOWER_MAX
```

成立就 signal 搬表线程。也就是说阈值是**负载因子 1.5**，不是某个固定 item 数；`-o hashpower` 只改初始规模，改不了扩容规则。

扩容两段执行：

1. **插入线程**只做极轻的事（`assoc_start_expand`）：`pthread_mutex_trylock(maintenance_lock)` 成功才 signal。用 trylock 是为了让请求线程永不阻塞在搬表线程的锁上——扩容期间这条路径的开销只是一次失败的 trylock。
2. **搬表线程**（`assoc_maintenance_thread`）醒来后先做一次性动作 `assoc_expand()`：`pause_threads(PAUSE_ALL_THREADS)` 暂停所有 worker → `hashpower++`、申请新表、把旧表挂到 `old_hashtable`、`expand_bucket` 归零 → 再 `RESUME`。这一步是**短促的全线程暂停**，之后才进入逐桶搬运。
3. 逐桶搬运阶段每轮处理 `hash_bulk_move` 个桶（默认 1，`DEFAULT_HASH_BULK_MOVE`，可用环境变量 `MEMCACHED_HASH_BULK_MOVE` 覆盖，`0` 会被重置为 1），每搬一个桶 `item_trylock(expand_bucket)`：抢不到就留到下一轮。搬完的桶把游标前移；游标走到旧表末尾时释放旧表、`old_hashtable = NULL`。

`hash_bulk_move` 调大能缩短扩容窗口，代价是与前台请求抢同一把锁更频繁；但真正不可压缩的是那次 `pause_threads`——它决定了扩容对尾延迟的下限影响。

### Double-Table Lookup

扩容期的查找顺序是「先新后旧」：

```text
hv = hash(key)
item_lock(hv)                       // 一把锁护住这批桶
查 primary_hashtable[hv & hashmask(hashpower)]
  未命中且 old_hashtable 存在 → 查 old_hashtable[hv & hashmask(hashpower - 1)]
```

两张表掩码不同（`hashpower` 与 `hashpower - 1`），这正是桶数翻倍的体现：旧表一个桶里的 item，搬到新表后会按多出来的一位分到两个桶。

**写入的正确语义经常被记错**：`assoc_insert` 会判断该 key 对应的旧桶是否已搬完——

- 未搬完（`oldbucket >= expand_bucket`）：新 item **插到旧表**，保证「游标之前已搬、之后未搬」的不变式；
- 已搬完：插到新表。

删除则两表都要找（`_hashitem_before` 会按同样顺序查两处），因为待删 item 可能在任何一侧。

### Why Not Full Rehash

一次性重哈希百万级 item 意味着遍历全部桶、重置每个 `h_next`。单线程执行会带来几十毫秒停顿，对 P99 是灾难。增量扩容把成本摊进后台线程的无数个短临界区，前台只多付「一次额外链表查找」。

代价同样真实：扩容期内存约 1.5 倍（新旧两张指针数组），命中旧表的请求多走一次链表。所以扩容窗口越短越好——但缩短窗口意味着更多锁争用，这是一个明确的权衡点。

## Lookup Path

一次 GET 的索引部分只有四步：

1. `hv = hash(key)`，`item_lock(hv)`。
2. 从主表对应桶的头指针开始，沿 `h_next` 逐个 `memcmp(key, ITEM_key(it), nkey)`。
3. 命中则 `refcount++`、检查过期（过期 item 走 lazy free），释放锁返回。
4. 未命中且 `old_hashtable` 非空，再查旧表；仍未命中才回 `END`。

SET 类命令先走一遍同样的查找：同 key 存在则替换 value（新 chunk + 新 CAS + 新过期时间），不存在才头插。`append` / `prepend` 不重新分配 chunk，而是尝试在已有 chunk 尾部扩展，这正是它们对 `ITEM_CHUNKED` 大 item、以及 extstore 化的 `ITEM_HDR` item 有额外限制的原因。

## Contention and Sizing

| 现象 | 原因 | 处置 |
| :-- | :-- | :-- |
| 高并发写 CPU 花在 mutex 上 | 多个热点 key 的低 M 位撞同一把锁 | 加大 `-t`（扩锁表）、打散 key 前缀 |
| 扩容期延迟抖动 | 搬表与前台抢同一把桶锁 | 维持默认 `hash_bulk_move = 1`，让搬表更慢更轻 |
| 内存涨约 1.5 倍 | 扩容期双表并存 | 按预估 item 数提前设 `hashpower` |
| `hash_power_level` 一直涨 | item 数持续超过桶数 × 1.5 | 正常扩容；不超过 32 无需干预 |
| 启动报 hashpower 校验失败 | `hashpower ≤ item_lock_hashpower` | 提高 `-o hashpower` 或降低 `-t` |

`stats` 里 `hash_power_level` 与 `hash_bytes` 是最直接的观测点：`hash_bytes` 就是桶数 × 8 字节（64 位指针），据此可以算出索引本身吃掉多少内存——它和 `limit_maxbytes` 是同一笔账的一部分。

## Links

- [Memcached](/docs/CS/DB/Memcached.md)
- [Memory Allocation](/docs/CS/DB/Memcached/Memory_Allocation.md)
- [Slab Automove](/docs/CS/DB/Memcached/Slab_Automove.md)
- [Eviction](/docs/CS/DB/Memcached/Eviction.md)
- [Stats And Observability](/docs/CS/DB/Memcached/Stats_And_Observability.md)

## References

1. [assoc.c](https://github.com/memcached/memcached/blob/master/assoc.c) — 桶表、扩容游标、搬表线程
2. [thread.c](https://github.com/memcached/memcached/blob/master/thread.c) — `item_locks` 创建与按线程数分档
3. [memcached.h](https://github.com/memcached/memcached/blob/master/memcached.h) — `HASHPOWER_MAX`、`hashsize`/`hashmask` 宏
