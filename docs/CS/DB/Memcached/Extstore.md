## Introduction

extstore 是 1.6 引入的**外部存储（external storage）**：把冷 item 的 value 写到本地 SSD/闪存文件，内存里只留一个 `item_hdr` 占位符。它是 Memcached 里最容易被误读的机制——名字像「内存扩展」，实际做的是**把整页内存还给 slab**。

> [!IMPORTANT]
> 基线 Memcached 1.6.47（tag `1.6.47`，commit `0f8c174`），实现分布在 `storage.c`（写 / 压缩 / 读回调）与 `extstore.c`（页、写缓冲、IO 线程）。

![图 1. extstore 的写盘与读盘——读法：先看后台写线程怎么把 COLD 尾 item 搬上盘并腾出整页，再看读盘为什么必须先拿到内存，最后看压缩如何回收 page 碎片。](./img/mc-extstore.svg)

## Why Not Just More Memory

要理解 extstore，先要接受一个前提：**slab 的内存分配是「页」粒度**。某个 class 一旦分到页，即使里头全是冷数据，这些页也不能直接给别的 class 用——这正是 `slab_automove` 存在的理由，而搬页有代价、也有延迟。

extstore 走的是另一条路：

| 做法 | 内存侧效果 | 代价 |
| :-- | :-- | :-- |
| 加内存 | 容量线性增长 | 贵，且换机器要重启 |
| `slab_automove` 搬页 | 页在 class 间重分配 | 搬页时该页锁住，影响延迟 |
| eviction 直接丢 | 立刻腾出 chunk | 数据丢失，回源压力大 |
| **extstore** | 冷数据 value 落盘，item 只剩 header | 命中要读盘；读回需重新分配内存 |

它换来的是**同一份内存里能容纳的 key 数量上限大幅提高**，代价是冷数据的读取延迟从内存级（百纳秒）变成闪存级（几十微秒以上）。

## Write Path

写盘不是由请求线程触发的，而是由独立的 `storage_write_thread` 驱动，逻辑在 `storage_write()`：

1. 按 slab class **从大到小**遍历，每个 class 调 `lru_pull_tail(clsid, COLD_LRU, ...)` 从 COLD 尾部摘一个 item。
2. 判断是否值得存盘：尺寸 ≥ `ext_item_size`（默认 512 B）；且满足「空闲 chunk 低于目标页数」或「item 空闲时间 > `ext_item_age`」。
3. 分配一个只装 `item_hdr` 的小 item，把原 item 的内容（含 chunk 链）顺序拷进写缓冲（`ext_wbuf_size`，默认 4 MB），同时算 CRC32C。
4. 替换哈希表里的指针：`item_replace` 让这个小 header 顶替原 item，原 item 被释放——**它的 chunk 立刻回到所属 class**。
5. 数据先写进 4 MB 的写缓冲，再以写缓冲为单位追加到页上；一页（`ext_page_size`，默认 64 MB）写满后封闭、转为只读并参与后续读盘。页按 bucket 分开管理（源码里 `PAGE_BUCKET_COUNT = 6`）：默认桶、`ITEM_CHUNKED` 大对象桶、`LOWTTL` 桶（TTL < `ext_low_ttl` 的 item 单独放，便于整页丢弃）。

关键在第 4 步：存盘之后，那个 class 的若干 chunk 变成空闲，页腾空后回到 global page pool，`slab_automove` 才有页可分给真正热的 class。**这才是 extstore 的收益来源。**

### Header Layout

内存里剩下的 header 极小：

| 字段 | 作用 |
| :-- | :-- |
| `page_id` / `page_version` | 定位到哪个 extstore 页；版本用于识别页是否已被回收复用 |
| `offset` / `len` | 页内偏移与长度 |
| CRC32C | 存在盘上 item 的 `exptime` 字段里（复用了该字段） |

`it_flags` 里置 `ITEM_HDR`，凡是需要真实 value 的操作（`append` / `prepend`）会直接拒绝——源码注释写的就是「block append/prepend from working with extstore-d items」。

## Read Path

读盘发生在 `storage_get_item()`（`storage.c`），流程与写盘对称但不阻塞 worker：

1. `GET` 命中一个 `ITEM_HDR` item，先从 `thread_io_queue` 取一个 `io_pending_storage_t`。
2. **先分配同等大小的内存 item**：尺寸超过 `slab_chunk_size_max` 时分配 chunk 链；否则 `do_item_alloc_pull()` ——注意这一步本身就可能触发 COLD 淘汰来腾位置。
3. 构造 `obj_io`（page_id / offset / len / mode=READ / 回调 `storage_return_cb`），把响应挂到 `resp->io_pending`，入队后立即返回。
4. IO 线程批量取出（受 `ext_io_depth` 限制）、读盘、校验 CRC，回调里把数据填进第 2 步分配的 item，响应继续走原来的连接状态机。

因此**读盘延迟不等于 worker 阻塞**：这条连接的其他请求、甚至同线程的其他连接都能继续被处理。失败路径有三种，都能在 `stats` 里看到：`miss_from_extstore`（页已回收 / 过期）、`badcrc_from_extstore`、`get_oom_extstore`（内存里腾不出位置）。

### Recache

读回来只是「这一次命中」。要让热数据回到内存常驻，靠 `recache_or_free()` 的判定：

- header item 必须带 `LINKED|FETCHED|ACTIVE`，且最近 60 秒（`ITEM_UPDATE_INTERVAL`）内被访问过（即**至少命中两次**）；
- 并且 `c->recache_counter++ % ext_recache_rate == 0`（默认每 2000 次访问放一个）。

满足时才用读回的 item `item_replace` 掉 header，完成「盘上数据晋升为内存数据」。不满足就把刚分配的内存立刻 `slabs_free` 掉——**每次读盘命中都要付一次分配+释放的代价**，这是它在随机访问模式下表现不佳的根本原因。

## Compaction

盘上的页会因 item 过期、被覆盖而产生空洞。压缩由 `storage_compact_thread` 负责，参数含义如下：

| 参数 | 默认 | 含义 |
| :-- | :-- | :-- |
| `ext_max_frag` | 0.8 | 页的空闲比例低于此值才值得重写（越满越值得搬） |
| `ext_compact_under` | 总页数 1%（≥1） | 空闲页少于此数开始压缩 |
| `ext_drop_under` | 总页数 1%（≥1） | 空闲页少于此数时直接丢弃未读 item |
| `ext_drop_unread` | false | 压缩时是否跳过从未被读过的 item（跳过=丢数据，省 IO） |
| `ext_low_ttl` | 0 | TTL 低于此值的 item 进 LOWTTL 桶，**不参与压缩** |

压缩的本质是「读一整页、把还活着的 item 重新写到别的页、把空页回收」。因此它天然是 CPU + IO 双开销，源码里刻意把压缩检查的触发频率压到「每写满一页才检查一次」。

## Startup Options

| 选项 | 默认 | 说明 |
| :-- | :-- | :-- |
| `ext_path=file:size` | 无 | 必填，形如 `/mnt/ext1/extstore:64G`，文件不存在会创建 |
| `ext_page_size` | 64 MB | 页大小 |
| `ext_wbuf_size` | 4 MB | 写缓冲大小，数量必须 ≥ 页 bucket 数（6） |
| `ext_threads` | 1 | IO 线程数 |
| `ext_io_depth` | 1 | 单线程一次取多少个 IO |
| `ext_item_size` | 512 | 大于等于该尺寸的 item 才考虑存盘 |
| `ext_item_age` | 无限制 | item 空闲多久后才允许存盘 |
| `ext_recache_rate` | 2000 | 每 N 次访问晋升一个 |
| `ext_max_sleep` | 1 s | 后台线程最大睡眠 |

启用方式只有一个：`memcached -o ext_path=/mnt/ext1/extstore:64G`。注意 **extstore 与 `-e` restart 模式不兼容**（启动时会直接打印 not presently supported），因为它把数据责任交给了磁盘文件。

## Limits and When to Use

**适合**：value 偏大（KB 级）、访问有明显长尾——热集合能被内存装下，长尾走盘但很少被读。典型是图片缩略图、序列化对象、模板片段。

**不适合**：

- 均匀随机访问：每次命中都要「分配 → 读盘 → 释放」，延迟与 CPU 双输。
- 小 value（< 512 B）：header 相对开销太大，源码注释里甚至为此给小的 slab class 加了「最多搬 3~5 页」的硬限制，防止 header 反噬。
- 需要 `append` / `prepend` 的场景：extstore 后的 item 直接不支持。
- 依赖 `restart` 快速重启：两者不可同时启用。

## Observability

| 指标 | 含义 |
| :-- | :-- |
| `extstore_bytes_written` / `objects_written` | 累计写盘量 |
| `extstore_pages_used` / `pages_free` | 页占用与空闲，压缩阈值的判断依据 |
| `get_extstore` | 触发读盘的次数 |
| `recache_from_extstore` | 晋升回内存的次数 |
| `miss_from_extstore` / `badcrc_from_extstore` / `get_oom_extstore` | 三类失败 |

判断配置是否合理，先看 `get_extstore / cmd_get` 的比例：比例高说明热集合没被内存装住，extstore 变成了「慢缓存」；再看 `miss_from_extstore`，它高意味着页回收太快，需要加 `ext_path` 容量或降低写盘速度。

## Links

- [Memcached](/docs/CS/DB/Memcached.md)
- [Memory Allocation](/docs/CS/DB/Memcached/Memory_Allocation.md)
- [Eviction](/docs/CS/DB/Memcached/Eviction.md)
- [Configuration](/docs/CS/DB/Memcached/Configuration.md)

## References

1. [Memcached wiki — Extstore](https://github.com/memcached/memcached/wiki/Extstore) — 官方设计与调参说明
2. [storage.c](https://github.com/memcached/memcached/blob/master/storage.c) — 写线程、压缩线程、读回调
3. [extstore.c](https://github.com/memcached/memcached/blob/master/extstore.c) — 页管理、写缓冲、IO 线程
