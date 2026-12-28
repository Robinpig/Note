## Introduction

Memcached 里所有数据的最小单位是 `item`——一个变长结构，头部 48 字节，后面紧跟 key 与 value。整套机制（哈希链、LRU 队列、chunk 分配、CAS、extstore）都围绕这个结构上的**指针、标志位和引用计数**运转。

> [!IMPORTANT]
> 基线 Memcached 1.6.47（tag `1.6.47`，commit `0f8c174`），结构定义与布局宏在 `memcached.h`，生命周期操作在 `items.c`。

![图 1. item 的字节布局与标志位——读法：先把 48 字节头对上两把锁，再把两个命中标记对应到 LRU 段间迁移，最后用 refcount 解释搬页与回收为什么会被顶住。](./img/mc-item-flags.svg)

## Byte Layout

头部的字段顺序就是它的加锁分工：

| 字段 | 偏移（64 位） | 由谁保护 | 作用 |
| :-- | :-- | :-- | :-- |
| `next` / `prev` | 0 / 8 | LRU 锁 | 在 HOT/WARM/COLD/TEMP 某一队列里的双向链 |
| `h_next` | 16 | item 锁 | 哈希桶内的单向链 |
| `time` | 24 | item 锁 | 最近访问时间（bump 时更新） |
| `exptime` | 28 | item 锁 | 过期时刻（相对时间，`0` = 永不过期） |
| `nbytes` | 32 | item 锁 | value 长度，**含结尾 `\r\n` 两字节** |
| `refcount` | 36 | item 锁 | 引用计数，1 = 只有 LRU 拿着 |
| `it_flags` | 38 | item 锁 | 下文那张标志位表 |
| `slabs_clsid` | 40 | item 锁 | 低 6 位 class id + 高 2 位 LRU 段 |
| `nkey` | 41 | item 锁 | key 长度（不含 `\0`） |

`data[]` 是柔性数组，布局由 `ITEM_*` 宏算出，顺序是：

```text
[item 头 48 B] [CAS 8 B（可选）] [key + \0] [client flags 4 B（可选）] [value + \r\n]
```

三个「可选」都对应实打实的内存差异：

- **CAS**：`settings.use_cas`（`-C` 关闭）为假时完全省掉 8 字节；`ITEM_get_cas` / `ITEM_set_cas` 都先查 `ITEM_CAS` 位。
- **client flags**：只有当客户端传了非零 flags 才存 4 字节（`ITEM_CFLAGS`），否则宏直接跳过——这就是「flags=0 的 item 少 4 字节」的由来。
- **`\0` 与 `\r\n`**：key 带终止符，value 带协议结尾，两者都算进 `ITEM_ntotal`，所以一个 `set k 0 0 1` 的最小 item 也要 96 字节左右（48 头 + 8 CAS + 2 key + 3 value）。

### One Byte, Two Meanings

`slabs_clsid` 是一个字段塞两份信息：

- 低 6 位 = slab class（0~63，`MAX_NUMBER_OF_SLAB_CLASSES = 64`）。
- 高 2 位 = LRU 段（`HOT/WARM/COLD/TEMP`，`ITEM_lruid` 取出）。

段间迁移不需要改别的字段，改高位再挂到另一条队列即可——这是「搬 LRU」几乎零成本的原因。`SLAB_GLOBAL_PAGE_POOL = 0` 这个 magic class 则专门表示「页在全局池里、不属于任何 class」。

## Flags

| 位 | 名字 | 何时置 | 何时清 |
| :-- | :-- | :-- | :-- |
| 1 | `ITEM_LINKED` | `do_item_link` 插入哈希与 LRU 后 | `do_item_unlink` |
| 2 | `ITEM_CAS` | 分配时按 `use_cas` 决定 | 不单独清 |
| 4 | `ITEM_SLABBED` | chunk 归还给 slab、退化为空闲槽位 | 被重新分配为 item |
| 8 | `ITEM_FETCHED` | 第一次被 `get` 命中 | 随 item 消失；`PRESERVE_FLAGS` 会带到新 item |
| 16 | `ITEM_ACTIVE` | 第二次命中（或已 FETCHED 后再命中） | bump 到 WARM 后清；异步 bump 失败也清 |
| 32 | `ITEM_CHUNKED` | 大 item（超过 `slab_chunk_size_max`）用链式 chunk 存 | 不单独清 |
| 64 | `ITEM_CHUNK` | 该结构其实是 chunk 节点而非 item 头 | 不单独清 |
| 128 | `ITEM_HDR` | extstore 把 value 写盘后，内存只留 header | 数据被读回并晋升 |
| 256 | `ITEM_CFLAGS` | 客户端 flags ≠ 0，需在 key 后多存 4 字节 | 不单独清 |
| 512/2048/4096 | `ITEM_TOKEN_SENT` / `ITEM_STALE` / `ITEM_KEY_BINARY` | Meta 协议与 stale 语义 | 视命令而定 |

`ITEM_PRESERVE_FLAGS = FETCHED | TOKEN_SENT | STALE | KEY_BINARY`：凡是要把 item「换壳」（replace、搬页、extstore 存盘后重建 header）的路径，都要把这些状态带过去，否则一个被反复访问的热 key 会在换壳后被当冷数据处理。

## The Two-Hit Rule

`do_item_bump()` 把「热」定义成一个两段式状态机，这是 segmented LRU 能工作的前提：

```text
首次命中   → 置 ITEM_FETCHED（这辈子被访问过）
再次命中   → 置 ITEM_ACTIVE（当前是热的）
```

置 `ACTIVE` 之后按所在段分流：

- 在 **COLD**：不立即搬队列，而是丢进 `lru_bump_async()` 的缓冲，由 bump 线程统一搬到 WARM 并清 `ACTIVE`。异步化是为了避免在 `get` 的临界区里做链表操作；入队失败则立刻清 `ACTIVE`（宁可这次不晋升，也不能让标志位和队列状态不一致）。
- 在 **HOT/WARM**：只更新 `time`，不挪队列——已经在热段，没必要再动。

在非 segmented 下（`-o no_lru_maintainer` 会把 `lru_segmented` 一起关掉，`-o no_modern` 同样），逻辑退化为「置 FETCHED + `do_item_update`」，而 `do_item_update` 还会检查 `ITEM_UPDATE_INTERVAL`（60 秒），避免同一 key 的高频访问反复抢 LRU 锁。

## Refcount

引用计数是整套机制里最容易出 bug 的地方，规则只有三条：

1. `slabs_alloc` 把新 item 的 `refcount` 置 **1**（此时「只有 LRU 持有」）。
2. `do_item_get` 命中后 **+1**（变成 2），调用方拿到指针；用完后 `do_item_remove` 减回 1。
3. 只有 `refcount == 1` 的 item 才能被 unlink 后回收；`> 1` 说明有人正在读写。

由此推出两个重要结论：

- **搬页只救 `refcount == 2` 的 item**——2 表示「LRU 一份 + 搬页线程一份」，可以原地拷贝走；`> 2` 只能登记 busy、整页重扫（见 [Slab Automove](/docs/CS/DB/Memcached/Slab_Automove.md)）。
- **持有 item 期间阻塞 = 灾难**：一个卡住的线程会把某个 item 的 refcount 钉在 2，页搬不动、淘汰也走不到它；`tail_repair_time` 是专门用来在低内存时强行收割这类「疑似死锁」item 的开关，默认 `0`（关闭），因为误判会丢数据。

## Large Items and Extstore

两条「item 不是一块连续内存」的路径，共用同一套标志位语义：

| 形态 | 标志 | 结构 |
| :-- | :-- | :-- |
| 大 value（> `slab_chunk_size_max`，默认 512 KB） | `ITEM_CHUNKED` + 链上 `ITEM_CHUNK` | 头部来自一个小的 header class，value 按 chunk 链分配，总长受 `-I`（默认 1 MB）限制 |
| extstore 化 | `ITEM_HDR` | 内存里只剩 `page_id + page_version + offset + crc32c`，value 在盘上（见 [Extstore](/docs/CS/DB/Memcached/Extstore.md)） |

两者都让「item 在内存里是连续的」这一假设失效，所以 `append` / `prepend`、`incr` 的原地改写、以及部分搬页逻辑都要显式排除这些形态。

## Sizing Consequences

把这些字节摊开算，就能解释很多默认值：

- **最小 item 有效长 61 字节**：48 头 + 8 CAS + `k\0`(2) + `1\r\n`(3)；它落在第一个 slab class 的 96 B chunk 里，因此实际占用 96 字节。
- **`ext_item_size = 512` 的合理性**：小于 512 B 的 item 里 header 占比过高，存盘只会让 header 反噬内存。
- **`-I` 上限 1 MB**：单 item 总长上限，也是「大 item 只能分块」的阈值来源（`slab_chunk_size_max = slab_page_size / 2`）。
- **`-C` 关 CAS 的收益**：每个 item 省 8 字节。存 500 万个小 item 时约省 40 MB——但代价是失去 `cas` 命令与并发写保护。

## Links

- [Memcached](/docs/CS/DB/Memcached.md)
- [Memory Allocation](/docs/CS/DB/Memcached/Memory_Allocation.md)
- [Eviction](/docs/CS/DB/Memcached/Eviction.md)
- [Slab Automove](/docs/CS/DB/Memcached/Slab_Automove.md)
- [Extstore](/docs/CS/DB/Memcached/Extstore.md)

## References

1. [memcached.h](https://github.com/memcached/memcached/blob/master/memcached.h) — `item` 结构与 `ITEM_*` 宏
2. [items.c](https://github.com/memcached/memcached/blob/master/items.c) — `do_item_alloc` / `do_item_link` / `do_item_bump` / `do_item_update`
3. [doc/new_lru.txt](https://github.com/memcached/memcached/blob/master/doc/new_lru.txt) — segmented LRU 与 FETCHED/ACTIVE 的设计说明
