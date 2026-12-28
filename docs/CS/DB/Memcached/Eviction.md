## Introduction

Memcached 的淘汰策略经历过一次彻底重写。1.5.0 之前，每个 slabclass 只有一条 LRU：新 item 头插、淘汰尾取、命中就 bump 到头部。这套「单段 LRU」在专用缓存节点上很快暴露两个问题：

- **过期 item 占坑**：TTL 到了不会主动释放，只要没人访问就一直躺在链表里，等到被淘汰时才顺带发现它已经过期。
- **锁争用**：所有 bump 与淘汰都抢同一把 LRU 锁，读密集负载下多核扩展被卡住。

1.5.0 起默认启用的 **Segmented LRU** 把每个 slabclass 的 LRU 拆成几条队列，把「准入」「再访问」「淘汰」三个阶段分开记在不同链上，并交给后台线程维护；同时把每段的锁独立出来。这就是 `settings.lru_segmented = true`（默认）的含义。

## Segmented LRU

每个 slabclass 有四条独立双向链表，共用 item 上的 `next`/`prev` 指针，但各有自己的 `lru_locks[id]`。

![图 1. Segmented LRU：四条队列、两个活动位、两条出口——读法：先看 item 从哪进、被 fetch 后往哪走，再看三条出口。](./img/mc-segmented-lru.svg)

| 队列 | 准入条件 | 出口 |
| :-- | :-- | :-- |
| **HOT** | 新 item 一律先进 HOT | 尾部 `ACTIVE` → WARM，否则 → COLD |
| **WARM** | 被 fetch 过至少两次（`FETCHED`+`ACTIVE`） | 尾部 inactive → COLD |
| **COLD** | HOT/WARM 下沉 | 尾部即淘汰受害者 |
| **TEMP** | `temp_lru` 开启且 TTL ≤ `temporary_ttl` | 只等 crawler 回收，不 bump、不流动 |

### Two Activity Bits

item 头部有两位专门服务这套策略（`it_flags`）：

- `ITEM_FETCHED`（8）：生命周期内被 GET 过一次。
- `ITEM_ACTIVE`（16）：fetch 时置位、LRU 搬移时清除，表示「刚刚还被访问」。

两位的组合决定了 item 的去向：`FETCHED` 没置位的 HOT 尾部 item 是「进来后没人再看一眼」的一次性数据，直接下沉到 COLD；带 `ACTIVE` 的尾部 item 说明仍在被读，允许留在 WARM。

### Bump Rules

| 位置 | 命中时的动作 | 原因 |
| :-- | :-- | :-- |
| HOT | **不 bump** | HOT 是试用区，几乎全是新数据，bump 等于白锁一次 |
| WARM 尾部且 ACTIVE | 移到 WARM 头部 | 确认是回访热点，保住它的位置 |
| WARM 非尾部 | 只置 ACTIVE | 省一次锁 |
| COLD | 异步 bump 队列 | 避免 worker 在 COLD 锁上阻塞；队列满则降级为概率性 bump |

COLD 的异步 bump 是关键取舍：COLD 是淘汰源，命中 COLD 说明这个 item 值得救，但同步搬移会让读请求在段锁上排队。于是 worker 只把它塞进 `bump_buf`，由 maintainer 批量搬到 WARM 头。

### Size and Age Limits

HOT 与 WARM 都受「占比 + 尾部年龄」双重约束：

| 设置项 | 默认值 | 含义 |
| :-- | :-- | :-- |
| `hot_lru_pct` | **20** | HOT 可占该 class 内存的比例 |
| `warm_lru_pct` | **40** | WARM 可占该 class 内存的比例 |
| `hot_max_factor` | **0.2** | HOT 尾 item 的年龄上限 = COLD 尾年龄 × 0.2 |
| `warm_max_factor` | **2.0** | WARM 尾 item 的年龄上限 = COLD 尾年龄 × 2.0 |

年龄因子解决的是「老 item 赖在热队列」的问题：如果 COLD 尾部已经是两小时前访问的，而 WARM 尾部还有一个三小时前的 item，那么它即便带 `ACTIVE` 也会被强制下沉。占比与年龄是**或**关系——任一超限就下沉。

注意 `lru tune` 会校验 `hot% + warm% <= 80`，剩余至少 20% 留给 COLD，否则没有淘汰空间。

## LRU Maintainer

`items.c` 里的 `lru_maintainer_thread` 是整套机制的心跳，大约每秒被 `lru_maintainer_juggles` 唤醒一次，逐个 slabclass 做四件事：

1. **限长**：HOT 超 20%、WARM 超 40% 时，从尾部按 `ACTIVE` 位分流下沉。
2. **限龄**：按 `hot_max_factor` / `warm_max_factor` 与 COLD 尾年龄比较，超限就下沉。
3. **处理 COLD bump 队列**：把 `bump_buf` 里的 item 搬到 WARM 头。
4. **清理尾部过期 item**：尾部已过 TTL 的直接摘哈希链 + 归还 chunk。

它不处理链表中间的数据——那是 crawler 的活。两者分工明确：maintainer 管「头尾的秩序」，crawler 管「中间的垃圾」。

## LRU Crawler

Crawler 是 1.5.0 引入的第二个后台线程，代码在 `crawler.c`。它解决的是「过期 item 散落在链表中部，尾部回收看不到」的问题：maintainer 管头尾的秩序，crawler 管中间的垃圾。

一句话概括机制：在每个段尾挂一个**伪装 item**（`it_flags == 1`、`nbytes == 0`），让它沿 `prev` 指针一格一格往头部「挤」，每步对当前 item 做 `item_trylock` 与 `refcount == 2` 校验，判定过期就摘链归还 chunk。

两处细节容易记错，这里只留结论：

- **默认不需要开任何开关**：crawler 线程开机即启动，maintainer 每秒的自动爬行也不看 `settings.lru_crawler`；真正关闭是 `-o no_lru_crawler` 或运行时 `lru_crawler disable`。
- **调度判据是 1% 水位**：可回收量（`seen - noexp`）的 1% 是门槛，再由 TTL 直方图决定下一轮等 60 的多少倍，上限 1 小时。

遍历算法（假 item 与 `do_item_crawl_q`）、三种消费者（expired / metadump / mgdump）、并发规则、全部子命令与故障模式见 [Crawler](/docs/CS/DB/Memcached/Crawler.md)。

## Direct Reclaim

淘汰的常规顺序是「COLD 尾 → 不行就 HOT/WARM 尾」，但有一种极端情况：**COLD 完全是空的**（该 class 刚建好，或所有 item 都还活跃）。此时 worker 需要新 chunk 却无处可淘，于是进入 Direct Reclaim：

- worker 自己持段锁，从 HOT 或 WARM 尾部强制挤 item 到 COLD，直到 COLD 有可淘汰对象；
- 整个过程在请求路径上同步完成，会拉高该请求的延迟；
- 触发即意味着「内存不足 + 分布极端」，属于需要扩容或调 `-f` 的信号，不应作为常态。

另一处细节：若 COLD 尾 item 的 `refcount > 0`（正被别的连接读），默认 `tail_repair_time = 0` 表示**不做修复等待**，直接跳过这个 item 去看下一个；调大该值会让 worker 等待一段时间再重试，适合读极多、引用持有时间长的场景。

## Flat vs Segmented

运行时可以切换：

```text
lru mode flat         # 退回单段 COLD LRU（1.4 兼容行为）
lru mode segmented    # 恢复四段（默认）
```

切换只改 `settings.lru_segmented`，maintainer 会在后台把 HOT/WARM 的 item 逐步 drain 到 COLD；期间命中率会短暂下降。`lru mode` 与 `lru temp_ttl` 都要求 `lru_maintainer_thread` 处于开启状态。

## Tuning

### Commands

| 命令 | 作用 |
| :-- | :-- |
| `lru tune <hot%> <warm%> <hot_factor> <warm_factor>` | 四个参数依次对应占比与年龄因子，`hot%+warm%` 不得超过 80 |
| `lru temp_ttl <seconds>` | 开启 TEMP LRU 并设定阈值；`-1` 关闭 |
| `lru mode flat\|segmented` | 切换 LRU 模式 |

`lru_crawler` 一族命令（`crawl` / `metadump` / `mgdump` / `tocrawl` / `sleep` / `enable` / `disable`）不在本页展开，见 [Crawler](/docs/CS/DB/Memcached/Crawler.md)。

### Startup Options

| 参数 | 默认 | 含义 |
| :-- | :-- | :-- |
| `-o lru_segmented` | 开 | 四段 LRU（历史的 `modern` 已是默认行为，`no_modern` 可回退 1.4 默认） |
| `-o hot_lru_pct=<n>` | 20 | HOT 占比 |
| `-o warm_lru_pct=<n>` | 40 | WARM 占比 |
| `-o hot_max_factor=<f>` | 0.2 | HOT 尾部年龄因子 |
| `-o warm_max_factor=<f>` | 2.0 | WARM 尾部年龄因子 |
| `-o temp_lru` | 关 | 启用 TEMP LRU |
| `-o temporary_ttl=<n>` | 61 | TEMP 的 TTL 阈值（秒），仅在 `temp_lru` 开启后生效 |
| `-o tail_repair_time=<n>` | 0 | 尾部引用修复等待秒数，0 表示不等待 |

### Practical Reading

- **命中率低但内存满**：先看 `stats items` 的 `evicted` 与 `stats slabs` 的 `free_chunks`，判断是「总量不足」还是「class 不均」。
- **HOT 溢出严重**：说明写入量远大于回访量，可下调 `hot_lru_pct`，让一次性数据更快到 COLD。
- **COLD bump 频繁**：说明热集大于 WARM 容量，上调 `warm_lru_pct` 或扩容。
- **过期比例高**：开启 `lru_crawler enable` 并调小 `lru_crawler_sleep`，或缩短 TTL。

## Links

- [Memcached](/docs/CS/DB/Memcached.md)
- [Memory Allocation](/docs/CS/DB/Memcached/Memory_Allocation.md)
- [Hash Table](/docs/CS/DB/Memcached/Hash_Table.md)
- [Configuration](/docs/CS/DB/Memcached/Configuration.md)

## References

1. [Replacing the Cache Replacement Algorithm in Memcached](https://memcached.org/blog/modern-lru) — Segmented LRU 的设计动机
2. [Memcached GitHub — items.c](https://github.com/memcached/memcached/blob/master/items.c) — `lru_pull_tail`、bump、maintainer 线程
3. [Memcached GitHub — crawler.c](https://github.com/memcached/memcached/blob/master/crawler.c) — crawler 走链与直方图调度
