## Introduction

Memcached 不分层、不留碎片，靠的是一套**自己管的固定尺寸内存池**。它启动时就向系统要下 `-m` 指定的全部内存（默认 64 MB），之后不再走通用 malloc：需要内存时按整页（1 MB）向自己的池里切，页再被等切成固定大小的 chunk，chunk 反复复用。

这套设计的收益是 O(1) 分配、零堆碎片、可按 class 报出精确的用量；代价是**尺寸不连续**——一个 96 字节物品和一个 120 字节物品各占不同 class 的页，某个 class 可能吃满淘汰而另一个 class 大量空闲，于是才有了后文的 slab 迁移机制。

## Slab Class Hierarchy

启动时 `slabs_init` 会一次性把 class 表算好。规则极简：从 `sizeof(item) + chunk_size` 起步，每级乘增长因子，8 字节对齐，直到装不下更大尺寸为止。

![图 1. slabclass：96 字节起步、512 KB 封顶——读法：先看一页怎么切，再看阶梯怎么长，最后看一个具体 item 会被塞进哪一级。](./img/mc-slab-classes.svg)

- 首个 class 的 chunk = `sizeof(item)`（64 位下 48 字节）+ `settings.chunk_size`（默认 48）= **96 字节**。本文档早期版本写成「102 字节」，那是把老版本 `sizeof(item)` 的估算当成了真实值，以 96 为准。
- 第 i 级的 chunk = 上一级 `× factor`（默认 1.25），再向上对齐到 8 字节。
- 循环退出条件是 `size >= slab_chunk_size_max / factor`；退出后单独补一个 class，尺寸固定为 `slab_chunk_size_max`（默认 1 MB 页的一半 = **512 KB**）。
- `MAX_NUMBER_OF_SLAB_CLASSES = 64`，索引 0 不使用，1～63 可用；默认参数下大约用到 40 多级。
- class 0 不是「保留给重分配」，而是**不存在的空位**：`slabs_clsid` 返回 0 表示「这个 item 没有 class 装得下」，调用方据此回错误。

```text
class 1   96 B      perslab 10922
class 2  120 B      perslab 8738
class 3  152 B      perslab 6898
class 4  192 B      perslab 5461
...      ×1.25 ...
max      512 KB     perslab 2
```

`perslab = slab_page_size / chunk_size`，这是**每页能切几份**。96 字节的小 chunk 一页能切上万份，512 KB 的大 chunk 一页只放 2 份——所以大对象的「页浪费」在统计上会非常显眼。

## Chunk Selection

写入时先算出 item 的总长度 `ntotal`，再在 class 表里找**能装下它的最小 chunk**：

```text
ntotal = sizeof(item) + nkey + 1 + nsuffix + nbytes（开 CAS 再 +8）
```

其中 `nsuffix` 是 flags 等元数据的文本表示，`nbytes` 是 value 长度加两个字节的 `\r\n`。`slabs_clsid(ntotal)` 找不到合适 class（即 `ntotal > item_size_max`）时返回 0，协议层直接回：

```text
SERVER_ERROR object too large for cache
```

注意「最小 chunk」意味着**向上取整**：一个 100 字节的 item 会占掉 120 字节的 chunk，浪费的 20 字节不会给别的 item 用。这就是增长因子越小越省内存、但 class 越多越容易出现「某个 class 被饿死」的原因。

## Slab Allocation

页是向系统取内存的基本单位，默认 1 MB。取到页之后立刻按当前 class 的 chunk 尺寸等切，全部挂进该 class 的 freelist。

| 动作 | 发生位置 | 说明 |
| :-- | :-- | :-- |
| 申请页 | `slabs_alloc` / `do_slabs_newslab` | 从全局内存池切一页，`mem_malloced` 递增 |
| 切 chunk | `do_slabs_newslab` | 按 `size` 切 `perslab` 份，逐份入 freelist |
| 取 chunk | `do_item_alloc_pull` | 从 freelist 头部摘一个，refcount 置 1 |
| 归还 | `do_slabs_free` | 塞回 freelist 头部，不做合并 |

页一旦分给某个 class，就**不会被自动收走**，除非 slab maintainer 主动迁移。所以「内存明明够却报 OOM」的典型现场是：小对象 class 吃满、页都在大对象 class 的空闲 freelist 里躺着。

### Item Layout

chunk 内只有一种东西：item。头部固定 48 字节（64 位），其后的 `data[]` 依次是可选 CAS、key、可选 client flags、value：

```text
┌──────────┬────────┬─────────┬────────────┬──────────────┐
│ item 头   │ CAS 8B │ key + \0 │ flags 4B   │ value + \r\n │
│ 48 B     │ 可选    │         │ 仅 flags≠0 │ 计入 nbytes   │
└──────────┴────────┴─────────┴────────────┴──────────────┘
```

头部字段与锁的分工、每个标志位的翻转时机、refcount 的三条规则，见 [Item](/docs/CS/DB/Memcached/Item.md)；这里只记一句：`ITEM_ntotal()` 把上面各段长度相加后决定 item 进哪个 class。

## Large Items

`item_size_max` 是 1 MB，但最大 class 只有 512 KB，两者之间的差距靠**分块**填平：

1. `ntotal > slab_chunk_size_max` 时，`do_item_alloc` 先从一个小 class 取「头部 chunk」，尺寸只算 key+suffix+`sizeof(item)`+`sizeof(item_chunk)`。
2. value 在 `conn_nread` 里边读边切：每段是「`item_chunk` 头 + 一段数据」的链，链接在头部 item 上。
3. 整体上仍是一个 item、一个哈希表节点、一条 LRU 位置，只是数据分散在多个 chunk 里，`it_flags` 带 `ITEM_CHUNKED`。
4. 超过 1 MB 依旧拒绝；把 `-I` 调大可以放宽上限，但每调大一档都要重新评估页大小与分块粒度。

这套机制让「大 value」不必挤占一个大 class，代价是读取时要沿链拼装 iovec。

## Slab Automover

1.6.6 起默认开启，开关是 `-o slab_automove`（不是 `slab_automover`），判据由 `slab_automove_ratio`（默认 0.8）与 `slab_automove_window`（默认 10）控制。完整判据、搬页三步与 busy 重扫见 [Slab Automove](/docs/CS/DB/Memcached/Slab_Automove.md)，这里只讲它在内存账上的位置。

判断逻辑写在 `slab_automove.c` 的 `slab_automove_run`：它周期性比较各 class 的「回收次数」与「空闲 chunk 比例」，挑一个**饿得最狠**的作为目标、一个**闲得最多**的作为来源，然后交给 `slabs_mover.c` 的搬页线程执行。

搬页不是把页指针一换了事，因为页里可能还有活 item：

- 锁住来源 class 的 LRU 与 slab 锁，逐 chunk 检查；
- 空闲 chunk 直接丢；
- 活 item 复制到目标 class 的空闲 chunk，改 `slabs_clsid`，再把它从原 LRU 摘链挂到新 class 的 COLD；
- 全部搬完才把页交还全局池，再分给目标 class。

整个过程是「先搬后换」，所以 `stats slabs` 里会看到 `slab_reassign_running` 短暂的 1。关闭它（`-o slab_automove=0`）并不会停掉手工 `slabs reassign` 命令，两者共用同一套 mover。

## Memory Lifecycle

| 阶段 | 触发点 | 内存动作 |
| :-- | :-- | :-- |
| 写入 | `set` / `add` / `cas` | 定 class → 取 chunk（或申请新页）→ 填 item |
| 命中 | `get` | 只读，可能触发 bump（换段不换 chunk） |
| 过期 | 访问时发现、或 crawler 扫到 | 摘哈希链 + 摘 LRU + 归还 chunk |
| 淘汰 | `lru_pull_tail` | 从 COLD 尾部取，refcount 为 0 才真正释放 |
| 迁页 | slab maintainer | chunk 内容整体搬到目标 class |

关键结论：**chunk 只在写入与释放时换手**，命中与 bump 都只动指针。所以热点 key 反复 GET 不会造成内存抖动，只会造成段锁争用。

## Links

- [Memcached](/docs/CS/DB/Memcached.md)
- [Hash Table](/docs/CS/DB/Memcached/Hash_Table.md)
- [Eviction](/docs/CS/DB/Memcached/Eviction.md)
- [Configuration](/docs/CS/DB/Memcached/Configuration.md)

## References

1. [Memcached GitHub — slabs.c](https://github.com/memcached/memcached/blob/master/slabs.c) — class 生成、页分配、freelist
2. [Memcached GitHub — items.c](https://github.com/memcached/memcached/blob/master/items.c) — item 分配、分块、链接与释放
3. [Memcached GitHub — slab_automove.c](https://github.com/memcached/memcached/blob/master/slab_automove.c) — 迁页决策
