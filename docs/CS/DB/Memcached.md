# Memcached

> [!IMPORTANT]
> 本页及 `Memcached/` 子树的默认值、命令可用性与版本节点，一律以 **Memcached 1.6.47（2026-12-12，tag `1.6.47`，commit `0f8c174`）** 源码为准。

## Introduction

[Memcached](https://memcached.org/) 是纯内存键值缓存，2003 年由 Brad Fitzpatrick 为 LiveJournal 的数据库减压而写。它的边界刻意划得很死：**不持久化、不提供数据结构、不做服务端分片**——服务端只认「key → 一段不透明的字节」，其余复杂度全部推给客户端与上层应用。

这决定了它和 Redis 的取舍方向完全不同：Redis 把服务端做成数据结构服务器，Memcached 把服务端做成一台「极快的、带淘汰策略的哈希表 + 内存池」。因此它换来了三件事：

- **单机百万级 QPS**：主线程只负责 accept，四个（默认）worker 各跑自己的 event loop，命令解析到回包全在一个线程内闭环。
- **可预测的内存行为**：启动时按增长因子生成 slabclass 阶梯，运行时只申请整页、只切固定尺寸 chunk，不做通用 malloc，几乎没有堆碎片。
- **极简协议**：文本协议十来条命令就能跑通业务，二进制协议与 Meta 协议（1.6.0 起）负责更低延迟与更强的条件更新语义。

代价同样明确：value 没有类型语义（客户端自己序列化）、没有事务与持久化、单 key 上限 1 MB、节点间不通信（分片靠客户端）。

```text
set 一个 key，服务端要做四件事：
  1. 在 worker 线程里解析协议，拿到 key/value
  2. 按 item 总长度挑一个 slabclass，从 freelist 取 chunk，写入 item
  3. 把 item 挂进哈希表对应 bucket（取桶级锁）
  4. 把 item 挂到该 class 的 HOT LRU 头部
```

这四步正好落在四套互不相同的结构上，也就是下面这张图的四本账。

## Mental Model

Memcached 内部没有「一个缓存对象」，只有四套结构，同一个 key 必须在四套结构里都占好位置才算「存在」。理解它的性能与故障，基本等于理解这四本账各自怎么记账、各自被哪把锁保护。

![图 1. Memcached 的四本账：连接、索引、内存、淘汰——读法：左半是「命令怎么进来」，右半是「数据落到哪」，四套结构各持独立锁。](./img/mc-mental-model.svg)

| 账本 | 数据结构 | 记账单位 | 谁在写 |
| :-- | :-- | :-- | :-- |
| 连接与线程 | `main_base` + 每 worker 一个 `event_base` + CQ | 连接（fd） | 主线程 accept，worker 执行 |
| 索引 | `primary_hashtable` / `old_hashtable` + `item_lock[]` | bucket | worker 直接写，扩容时 maintenance 线程搬 |
| 内存 | `slabclass[]` + 每 class 的 freelist + slab 页 | chunk | worker 申请、slab maintainer 迁页 |
| 淘汰 | 每 class 四条 LRU（HOT/WARM/COLD/TEMP）+ `lru_locks[]` | item | worker bump、maintainer 迁移、crawler 回收 |

四本账的耦合点只有一个：**item 指针**。item 同时是哈希表链表节点、LRU 双向链表节点、chunk 的所有者。任何一次「从哈希表摘链 + 从 LRU 摘链 + 归还 chunk」必须按顺序完成，这就是删除路径要小心 refcount 与 `ITEM_LINKED` 位的原因。

## Runtime Structure

线程模型是理解「为什么它不打一把全局锁也能跑满多核」的入口。

![图 2. 线程分工：1 个 accept 线程 + N 个 worker + 后台维护线程——读法：主线程只做 accept 与唤醒，worker 独占连接，后台线程只动共享结构。](./img/mc-threads.svg)

### Accept and Dispatch

主线程在 `main_base` 上只挂三类事件：监听 socket 的 `conn_listening`、`clock` 定时器、以及连接数上限事件。它自己**不解析任何命令**，accept 到新 fd 后立刻走 `dispatch_conn_new`。

分发策略有两种：默认 `select_thread_round_robin` 轮转；若开启了 NAPI id（`num_napi_ids`），则按网卡队列亲和选线程。选好线程后，fd 被包装成 `CQ_ITEM` 塞进该线程的环形队列，然后向它的 `notify_pipe` 写一个字节——worker 的 event loop 正在等这个可读事件，被唤醒后从队列取 fd，`conn_new` 注册进自己的 `event_base`。

这条「CQ + 一次唤醒」的路径是主线程与 worker 之间**唯一**的同步点：队列是 `STAILQ` 加每队列一把互斥锁（省掉的是 `malloc`，靠固定尺寸对象缓存），唤醒在 Linux 上走 `eventfd`，pipe 只是回退路径。细节见 [Threads_And_Networking](/docs/CS/DB/Memcached/Threads_And_Networking.md)。

### Worker State Machine

worker 内部是一个显式的连接状态机，`drive_machine` 按 `conn_state` 推进：

| 状态 | 职责 |
| :-- | :-- |
| `conn_listening` | 仅存在于主线程，accept 新连接 |
| `conn_new_cmd` | 复位解析缓冲，准备读下一条命令 |
| `conn_parse_cmd` | 文本/Meta/二进制协议分派，决定是否需要读 value |
| `conn_nread` | 按 `bytes` 读取 value 到 item 的 chunk 里 |
| `conn_swallow` | 丢弃不合法请求的剩余字节，保持连接可用 |
| `conn_mwrite` | 把响应从 iovec 批量写回，必要时挂 `conn_write` |
| `conn_closing` | 释放连接、归还 item 引用 |

这个状态机的意义在于：**慢客户端不会阻塞其他连接**。读 value 读到一半、写回包写到一半，都可以挂回 event loop 等下一次可读/可写。

### Background Threads

后台线程不接客户端请求，只维持缓存健康度，且默认全部启动（`start_lru_maintainer`、`start_lru_crawler`、`slab_reassign` 在启动期均为 true）：

| 线程 | 源码位置 | 职责 |
| :-- | :-- | :-- |
| LRU Maintainer | `items.c` | 四段间迁移、按百分比与尾部年龄限长、处理 bump 请求 |
| LRU Crawler | `crawler.c` | 沿各段爬行回收过期 item，并记录 TTL 直方图 |
| Slab Maintainer | `slab_automove.c` / `slabs_mover.c` | 把空闲页从富余 class 迁到频繁淘汰的 class |
| Stats / Logger | `stats_prefix.c` / `logger.c` | 聚合线程级统计、异步写日志 |
| Extstore | `extstore.c` | 开启外存时负责读写与压缩线程 |

注意一处容易读错的默认值：`settings.lru_maintainer_thread` 与 `settings.lru_crawler` 在 `settings` 结构里都是 `false`，那只是「线程还没进主循环」的初值；真正的启动开关是 `main()` 里的 `start_lru_maintainer` / `start_lru_crawler`，默认 `true`。因此**默认实例里自动爬行就在跑**，maintainer 的判据不看 `settings.lru_crawler`，只查线程是否活着；关掉它的手段是 `-o no_lru_crawler`（见 [Crawler](/docs/CS/DB/Memcached/Crawler.md)）。

### Locking Granularity

| 结构 | 锁 | 粒度 |
| :-- | :-- | :-- |
| 哈希表 | `item_lock(hv)` | 每个 bucket 一把；扩容时主表与旧表各自加锁 |
| LRU | `lru_locks[id]` | 每个 slabclass 的每一段一把 |
| slabclass freelist | `slabs_lock` | 只在申请/归还 chunk 与迁页时短暂持有 |
| 统计 | `stats mutex` / 原子量 | 只在聚合与读取时争用 |

扩容期还有一个 `maintenance_lock` + 条件变量，负责唤醒搬表线程。除此之外没有「全局大锁」出现在 GET/SET 热路径上——这是它能在多核上线性扩展的根本原因。

## The Three Paths

### Write Path

`set` 的完整链路是「定 class → 取 chunk → 填 item → 挂表 → 挂 LRU」：

1. `item_make_header` 算出 `ntotal = sizeof(item) + nkey + 1 + nsuffix + nbytes`（开 CAS 再加 8 字节）。
2. `slabs_clsid` 在 class 表中做二分/线性查找，返回能装下的最小 class id；超过 `item_size_max` 直接返回 0，协议层回 `SERVER_ERROR object too large for cache`。
3. `do_item_alloc` 从该 class 的 freelist 摘一个 chunk；摘不到就 `slabs_alloc` 申请新页；仍失败则先尝试从 LRU 尾部回收（`lru_pull_tail`），再失败才回 `SERVER_ERROR out of memory storing object`。
4. 若 `ntotal > slab_chunk_size_max`（默认 512 KB），item 变成 `ITEM_CHUNKED`：头部从一个小 class 取，value 边读边按 `item_chunk` 链切段，直到 1 MB 上限。
5. `assoc_insert` 用 `item_lock(hv)` 把 item 头插进 bucket 链表，`curr_items++`；同时检查 `curr_items > hashsize(hashpower) * 3 / 2`，满足则唤醒搬表线程。
6. `do_item_link` 给 item 置 `ITEM_LINKED`，挂到该 class 的 `HOT_LRU` 头部。

### Read Path

`get` 是一条「一次哈希 + 一次链表走 + 可能的 bump」：

1. 用 `hv = hash(key)` 定位 bucket，`item_lock(hv)` 后在链表里逐个 `memcmp` key。
2. 找到后 `refcount++`，检查 `exptime` 是否已过；过期则从哈希表摘除并归还 chunk（所谓 lazy expiration）。
3. 命中则读 `it->it_flags` 决定 bump：COLD 命中提到 WARM 头；WARM 尾部且 `ACTIVE` 时回 WARM 头；HOT 内不 bump。
4. 把 key/value/flags/cas 写进响应 iovec，交给 `conn_mwrite`。

一次 `get` 通常只需要一把桶锁，且临界区只有指针遍历；bump 才需要第二把锁（段锁）。

### Eviction Path

内存不够时不是随机淘汰，而是按段淘汰：

1. worker 在 `do_item_alloc` 取不到 chunk 时调用 `lru_pull_tail`。
2. 先从 COLD 尾部取：若 item 已过期直接回收；否则看 `refcount`，为 0 才摘链归还 chunk，非 0 则做 tail repair（等待 `tail_repair_time`）。
3. COLD 空或锁不到，就按「HOT → WARM」顺序尝试；再不行进入 Direct Reclaim 模式强挤尾部。
4. 与此同时 Crawler 在后台沿四段扫过期 item，Maintainer 按百分比（HOT 20%、WARM 40%）与尾部年龄因子（0.2 / 2.0）把超限 item 挤到下一段。

## Source Layout

| 文件 | 内容 |
| :-- | :-- |
| `memcached.c` | `main()`、settings 默认值、连接状态机 `drive_machine`、文本协议入口 |
| `thread.c` | worker 线程与 event base、CQ、`dispatch_conn_new`、notify pipe |
| `items.c` | item 分配/链接/摘链、bump、`lru_pull_tail`、LRU maintainer 线程 |
| `assoc.c` | 哈希表、桶级锁、渐进式扩容与搬表线程 |
| `slabs.c` | slabclass 生成、页分配、freelist |
| `slab_automove.c` / `slabs_mover.c` | 跨 class 迁页的决策与执行 |
| `crawler.c` | 过期扫描线程、TTL 直方图、`metadump` |
| `proto_text.c` / `proto_bin.c` / `proto_proxy.c` | 三套协议实现 |
| `storage.c` / `extstore.c` | 内存 + 外存分层存储 |
| `doc/protocol.txt` / `doc/meta-commands.txt` | 官方协议规范，最权威的命令语义来源 |

## Subvolumes

| 子册 | 回答的问题 |
| :-- | :-- |
| [Memory_Allocation](/docs/CS/DB/Memcached/Memory_Allocation.md) | slabclass 阶梯怎么长出来的，chunk 从哪来，大 item 怎么分块 |
| [Item](/docs/CS/DB/Memcached/Item.md) | 48 字节头逐字段、标志位生命周期、refcount 与两跳 ACTIVE 规则 |
| [Slab_Automove](/docs/CS/DB/Memcached/Slab_Automove.md) | 谁该让出一页：窗口判据、搬页三步与 busy 重扫 |
| [Hash_Table](/docs/CS/DB/Memcached/Hash_Table.md) | 桶级锁与渐进式扩容，为什么扩容期要查两张表 |
| [Eviction](/docs/CS/DB/Memcached/Eviction.md) | 四段 LRU 的准入、bump、限长与淘汰顺序 |
| [Crawler](/docs/CS/DB/Memcached/Crawler.md) | 假 item 怎么沿队列上游走、三种消费者、1% 水位调度与全部子命令 |
| [Extstore](/docs/CS/DB/Memcached/Extstore.md) | 冷 item 落盘：header 占位、读盘回填、压缩与 recache |
| [Threads_And_Networking](/docs/CS/DB/Memcached/Threads_And_Networking.md) | accept 闸门、CQ 递送与唤醒、nreqs 预算、空闲超时与暂停机制 |
| [Protocol](/docs/CS/DB/Memcached/Protocol.md) | 文本 / 二进制 / Meta 三套协议的字段与边界 |
| [Commands](/docs/CS/DB/Memcached/Commands.md) | 命令集、响应码与常见踩坑 |
| [Configuration](/docs/CS/DB/Memcached/Configuration.md) | 启动参数、`-o` 子选项、运行时调参 |
| [Distributed](/docs/CS/DB/Memcached/Distributed.md) | 客户端分片与一致性哈希 |
| [Proxy](/docs/CS/DB/Memcached/Proxy.md) | 1.6.0 起的内建 Lua 代理 |
| [Stats_And_Observability](/docs/CS/DB/Memcached/Stats_And_Observability.md) | 计数器 / 快照 / watch 三层观测与用错层的代价 |
| [Comparison](/docs/CS/DB/Memcached/Comparison.md) | 六个候选的定位与选型入口 |
| [Compare_Redis](/docs/CS/DB/Memcached/Compare_Redis.md) | 与 Redis 的五处机制分岔：内存、淘汰、并发、协议、分发 |

## Comparison

一句话定位差异：**Redis 是内存数据结构服务器，Dragonfly 是用另一种并发模型重做协议兼容的高吞吐替身，Memcached 是最轻的纯字节缓存。**

| 维度 | Memcached | Redis | Dragonfly |
| :-- | :-- | :-- | :-- |
| value 语义 | 不透明字节 | 强类型 + 编码自适应 | 兼容 Redis 类型 |
| 线程模型 | 多 worker + 桶/class 级锁 | 命令执行单线程（io-threads 只做读写） | thread-per-core |
| 内存管理 | slabclass + chunk，无外部碎片 | jemalloc + listpack 等编码压缩 | DashTable 分片哈希表 |
| 淘汰 | 分段 LRU + crawler + slab 搬页 | 近似 LRU/LFU 采样 + 主动过期 | 随机淘汰（stash 桶击穿） |
| 持久化 | 无 | RDB / AOF | RDB / AOF（兼容 Redis 格式） |
| 典型定位 | 会话、页面片段、热点行缓存 | 缓存 + 队列 + 计数 + 分布式锁 | 单机多核高吞吐替身 |

候选全家（含 Valkey、Pika、SSDB 与代理层）见 [Comparison](/docs/CS/DB/Memcached/Comparison.md)；与 Redis 的逐机制分岔见 [Compare Redis](/docs/CS/DB/Memcached/Compare_Redis.md)。

## Facts

1. `maxbytes` 默认 64 MB，`maxconns` 默认 1024（源码注释写着「把连接相关内存限制在约 5 MB」）。
2. `slab_page_size` 默认 1 MB，`item_size_max` 默认 1 MB，`slab_chunk_size_max` 默认 `page/2` = 512 KB。
3. `factor` 默认 1.25，`chunk_size` 默认 48；首个 class 的 chunk 是 `sizeof(item) 48 + 48 = 96` 字节，再按 8 字节对齐。
4. class 生成循环的退出条件是 `size >= slab_chunk_size_max / factor`；最后一个 class 固定为 512 KB，`perslab = 2`。
5. class 总数上限是 `MAX_NUMBER_OF_SLAB_CLASSES = 64`，`POWER_LARGEST = 256`。
6. `num_threads` 默认 4；worker 数就是 `-t`。
7. 哈希表初始 `hashpower = 16`（65536 个 bucket），上限 `HASHPOWER_MAX = 32`，且只增不减。
8. 触发扩容的条件是 `curr_items > hashsize(hashpower) * 3 / 2`，即负载因子 1.5；扩容是 `hashpower + 1`（桶数翻倍）。
9. 搬表线程每轮只搬 `hash_bulk_move` 个 bucket，默认值为 **1**（`DEFAULT_HASH_BULK_MOVE`），不是成批搬 1024 个 item。
10. 哈希表锁是桶级的 `item_lock(hv)`；搬表时用 `item_trylock`，抢不到就跳过该桶，下轮再来。
11. `hot_lru_pct = 20`、`warm_lru_pct = 40`；`hot_max_factor = 0.2`、`warm_max_factor = 2.0` 控制尾部年龄相对 COLD 尾部的倍数。
12. `lru_segmented` 默认 true；关闭后退化成单段 COLD LRU（1.4 兼容模式）。
13. `temp_lru` 默认 false，`temporary_ttl` 默认 61 秒；开启后 TTL ≤ 61s 的 item 直接进 TEMP，且不参与 bump。
14. item 活动位：`ITEM_FETCHED = 8`、`ITEM_ACTIVE = 16`；`ITEM_CHUNKED = 32`、`ITEM_CHUNK = 64`，`ITEM_HDR = 128` 表示数据在 extstore 外存。
15. 超过 512 KB 的 item 用 `ITEM_CHUNKED`：头 chunk 从小编号 class 取，value 按 `item_chunk` 链切段，上限 1 MB。
16. 启动期开关默认值：`start_lru_maintainer = true`、`start_lru_crawler = true`、`slab_reassign = true`、`slab_automove = 1`、`slab_automove_ratio = 0.8`。
17. 1.6.47 的 LRU maintainer 代码在 `items.c` 里（不再有 `lru_maintainer.c`），crawler 在 `crawler.c`。
18. 连接分发走 `dispatch_conn_new`：默认 round-robin，开启 NAPI 后按 `select_thread_by_napi_id` 亲和；随后写 `notify_pipe` 唤醒 worker。
19. `item` 头 48 字节：next/prev 归 LRU 锁、h_next 归 item 锁；后面依次是 CAS(8，可省)、key+`\0`、client flags(4，仅 flags≠0)、value（含 `\r\n`）。`slabs_clsid` 低 6 位存 class、高 2 位存 LRU 段。
20. 命中两跳才「热」：首次只置 `ITEM_FETCHED`，再次命中才置 `ITEM_ACTIVE`；COLD 段的晋升走异步 bump 队列，失败即清位。refcount 1 = 只有 LRU 持有，2 = 有人正在用，搬页只救 ==2 的。
21. automove 默认 `slab_automove=1`、`window=10`、`ratio=0.8`：窗口填满一轮后，仅当热 class 年龄 < 冷 class 年龄 × ratio 且它本窗口确实在淘汰，才搬一页；搬页按 chunk 逐格判定，busy 即整页重扫并翻倍退避。
22. extstore 不是扩内存：value ≥ `ext_item_size`（512 B）的冷 item 写盘后只留 `item_hdr`，收益是把整页 chunk 还给 global page pool；页 64 MB、写缓冲 4 MB、`ext_recache_rate` 2000（且需 60 s 内命中两次才晋升）。
23. `stats sizes` 需 `-o track_sizes` 且是全表遍历；`-X` 关闭 `stats cachedump` / `stats detail` 等元数据导出；`watch` 事件缓冲满即丢，只适合现场诊断。
24. 1.6.46（2026-11-28）是安全修复版：含 `incr` 全空格 value 泄露旧内存、非法 set 长度不断连、crawler 意外多线程等修复。
25. 1.6.47（2026-12-12）是大修复版：proxy 后端连接关闭 Nagle、修复重连期间请求导致的挂起、auth 失败即断连、`slab reassign` 关闭时不再误迁移等。
26. crawler 线程**开机默认启动**（`start_lru_crawler = true`），`settings.lru_crawler` 初值 `false` 只表示「线程还没进主循环」；真正的关闭手段是 `-o no_lru_crawler` 或运行时 `lru_crawler disable`。
27. crawler 的游标是**插进 LRU 队列的假 item**（`it_flags = 1`、`nbytes = 0`），每步与 `prev` 交换位置；`remaining` 的 0 表示扫到 NULL，n 表示只扫 n 个（内部以 n+1 作计数），`metadump` 用 `LRU_CRAWLER_CAP_REMAINING`(-1) 取当前队列长度。
28. 自动爬行门槛 `low_watermark = (seen − noexp)/100 + 1`（即 1% 可回收量）；`histo[0..59]` 每格 60 秒，首次超过门槛的格 `x` 决定等待 `x*60` 秒，上限 `MAX_MAINTCRAWL_WAIT` 3600 秒；上一轮 `reclaimed` 超过门槛则等待 0 立刻再跑。
29. 节奏参数：`crawls_persleep` 默认 **1000** 个 item，`lru_crawler_sleep` 默认 **100 µs**（`-o` 与运行时都限 ≤ 1000000），`lru_crawler_tocrawl` 默认 **0** 表示不限。
30. `metadump`/`mgdump` 需要 `dump_enabled`（`-X` 关闭），前面堆了命令会报错（不能 pipeline）；输出缓冲 128 KB 起、不足 8 KB 就翻倍，单行必须 < 8 KB，写超时按 1 秒轮询 1800 次后断连。
31. 手动 `lru_crawler crawl` 撞上正在运行的爬行会返回 `BUSY`，同时把自动爬行压到 60 秒后（`block_ae_until`）——频繁手动清理反而让过期回收变慢。
32. 默认 `maxconns = 1024`（注释：把连接相关内存限制在约 5 MB）、`backlog = 1024`、`reqs_per_event = 20`、`READ_BUFFER_SIZE = 16 KB`、`read_buf_mem_limit = 0`（不限）。
33. accept 后的拒连判据是 `sfd >= maxconns - 1`（按 fd 号近似，不是活跃连接数），命中即回 `ERROR Too many open connections` 并 `close()`，计入 `rejected_conns`；`EMFILE` 则摘掉监听、计入 `listen_disabled_num`。
34. 跨线程递送用 `STAILQ` + 每队列一把互斥锁 + 固定尺寸对象缓存（每批 64 个），**不是无锁环**；唤醒在 Linux 上走 `eventfd`（写一个 uint64 计数），没有才退回 pipe 写 1 字节，pipe 路径一次最多处理 32 个连接。
35. worker 的公平性预算 `nreqs = reqs_per_event`（默认 20），用尽即 `conn_yields++` 并让出；若 `c->rbytes` 还有残留，代码把事件改成 `EV_WRITE` 强行回调一次。
36. 空闲超时线程默认关闭（`idle_timeout = 0`），开启后按 `CONNS_PER_SLICE = 100` 分片扫描 `conns[]`，只处理 TCP 且状态为 `conn_new_cmd`/`conn_read` 的连接，超时通过 `queue_timeout` 交回原 worker 关闭。

## Reading Path

1. 先读本页 Mental Model 与 Runtime Structure，把「四本账 + 一个 item 指针」记住。
2. 读 [Memory_Allocation](/docs/CS/DB/Memcached/Memory_Allocation.md)，弄清 chunk 从哪来、为什么 1 MB 是硬上限。
3. 读 [Item](/docs/CS/DB/Memcached/Item.md)，把「一个 item 长什么样、谁在改它的位」建立成直觉。
4. 读 [Slab_Automove](/docs/CS/DB/Memcached/Slab_Automove.md)，理解页在 class 间怎么搬、为什么常常搬不动。
5. 读 [Hash_Table](/docs/CS/DB/Memcached/Hash_Table.md)，理解桶级锁与扩容期双表查找。
6. 读 [Eviction](/docs/CS/DB/Memcached/Eviction.md)，把四段 LRU 的准入、bump、出口串起来。
7. 读 [Crawler](/docs/CS/DB/Memcached/Crawler.md)，弄清链表中间那些过期 item 由谁收、按什么节奏收。
8. 读 [Extstore](/docs/CS/DB/Memcached/Extstore.md)，理解「内存装不下的冷数据」被放到哪、命中要付什么代价。
9. 读 [Threads_And_Networking](/docs/CS/DB/Memcached/Threads_And_Networking.md)，把连接从 accept 到 worker 的递送与限流走一遍。
10. 读 [Protocol](/docs/CS/DB/Memcached/Protocol.md) 与 [Commands](/docs/CS/DB/Memcached/Commands.md)，把协议字段与命令边界对齐。
11. 读 [Configuration](/docs/CS/DB/Memcached/Configuration.md)，把前面所有默认值换算成实际调参动作。
12. 读 [Stats_And_Observability](/docs/CS/DB/Memcached/Stats_And_Observability.md)，掌握上线后怎么判断「哪里不对」。
13. 读 [Distributed](/docs/CS/DB/Memcached/Distributed.md) 与 [Proxy](/docs/CS/DB/Memcached/Proxy.md)，理解「服务端不分片」与「服务端代理」两种扩展路线。
14. 最后读 [Compare_Redis](/docs/CS/DB/Memcached/Compare_Redis.md) 与 [Comparison](/docs/CS/DB/Memcached/Comparison.md)，把机制差异收敛成选型判断。

## Links

- [DataBases](/docs/CS/DB/DB.md)
- [Redis](/docs/CS/DB/Redis/Redis.md)
- [Dragonfly](/docs/CS/DB/Dragonfly/Dragonfly.md)
- [Cache](/docs/CS/SE/Cache.md)

## References

1. [Memcached GitHub Repository](https://github.com/memcached/memcached) — 源码基线，`doc/protocol.txt` 与 `doc/meta-commands.txt` 是协议权威
2. [Memcached Release Notes](https://github.com/memcached/memcached/wiki/ReleaseNotes) — 1.6.x 各版本变更（`ChangeLog` 自 2010 年起已停止维护）
3. [Replacing the Cache Replacement Algorithm in Memcached](https://memcached.org/blog/modern-lru) — Segmented LRU 与 LRU Crawler 的设计动机
4. [Scaling Memcached at Facebook](https://www.usenix.org/system/files/conference/nsdi13/nsdi13-final170_update.pdf) — NSDI 2013，大规模集群实践
