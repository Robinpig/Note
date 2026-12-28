## Introduction

惰性过期只在「有人来取」时才回收：一个过期 item 如果从此没人访问，就会一直占着 chunk，直到被 LRU 尾部挤出。在 segmented LRU 下这个问题更明显——热段里的过期 item 要等它自己降级到 COLD 才可能被碰到，而 COLD 又可能很长。

LRU Crawler 是专门解决这件事的后台线程：按 slab class 把 LRU 队列从尾到头走一遍，遇到过期、被 `flush_all` 作废、或 extstore 校验失败的 item 就回收，顺手统计「从未命中就过期」的比例和剩余 TTL 分布。

> [!IMPORTANT]
> 本文基线 1.6.47（commit `0f8c174`），实现分布在 `crawler.c`（遍历与三种消费者）与 `items.c` 的 `lru_maintainer_thread`（自动调度）两处。

![图 1. 假 item 沿队列上游走——读法：先看①的机械动作，再看②的三个 eval 分支，最后看③的 1% 水位判据。](./img/mc-crawler.svg)

## The Fake Item

Crawler 不复制链表、不做时间点快照，而是**把自己当成一个 item 插进队列**：

| 字段 | 取值 | 作用 |
| :-- | :-- | :-- |
| `it_flags` | `1` | 标记「这是一个 crawler 游标」；腾出来的正常 item 不会是 1 |
| `nbytes` | `0` | 占位符，没有 value |
| `slabs_clsid` | 目标 class（含 LRU 段位） | 决定挂在哪个 `heads/tails` 队列 |
| `remaining` | 0 / n / `LRU_CRAWLER_CAP_REMAINING` | 0 = 一直走到 NULL；n = 只走 n 个（内部记成 n+1 作计数）；`-1` = 用当前队列长度 |

`do_lru_crawler_start` 用 `do_item_linktail_q` 把它挂在队尾，然后每一步调用 `do_item_crawl_q`：如果 `prev` 为 0 说明已到 HEAD，把自己从队头摘掉并返回 NULL（本轮结束）；否则与 `prev` **交换位置**，于是游标往前挪一格。

这个设计带来两个直接后果：

- **中途被 bump 到前面的 item 会被跳过**，不会被重复检查；被 bump 到游标后面的 item 也不会漏——它仍在游标上游。
- **整轮期间要持有该 class 的 `lru_locks[i]`**，因为游标就串在真实链表里，任何并发插删都会破坏它的 `prev/next`。

## Three Consumers

同一个遍历器挂了三个模块，区别只在 `eval` 与两个开关：

| 模块 | 触发方式 | `needs_lock` | `needs_client` | 动作与输出 |
| :-- | :-- | :-- | :-- | :-- |
| `crawler_expired` | 自动（maintainer）与 `lru_crawler crawl` | true | false | 回收过期 / 被 flush / extstore 校验失败的 item |
| `crawler_metadump` | `lru_crawler metadump` | false | true | 每行 `key=… exp=… la=… cas=… fetch=… cls=… size=… flags=…`，末尾 `END` |
| `crawler_mgdump` | `lru_crawler mgdump` | false | true | 每行 `mg <key>`（二进制 key 转 base64 并标 `b`），末尾 `EN` |

`needs_lock` 是关键区别：`metadump`/`mgdump` 要往 socket 写，写可能阻塞在 `POLLOUT` 上，所以**必须先放 class 锁再写**；而过期回收的判定与摘链必须在锁内完成，否则 item 可能已被别人取走。

`metadump` 的字段值得逐个对上语义：`exp` 是**绝对时间戳**（无 TTL 输出 `-1`），`la` 是最后访问时间（同样换算成绝对时间），`size` 是 `ITEM_ntotal`（含头与 `\r\n`），`flags` 是客户端 flags，extstore 下的 item 额外带 `ext_page`/`ext_offset`。这让它可以直接当「热数据画像」的数据源——按 `exp` 与 `fetch` 两列就能算出多少 item 从未命中、多少即将过期。

## Concurrency Rules

遍历线程是一个独立的后台线程，它遵守四条例：

1. **整轮持 `lru_crawler_lock`**，只在 `usleep` 与写 socket 期间释放。因此 `lru_crawler_pause`/`lru_crawler_resume` 能把它整体冻住——`pause_threads(PAUSE_ALL_THREADS)` 会调用它们，所以哈希表扩容、slab 重分配这类需要全局静止的操作不会被 crawler 干扰。
2. **每个 item 先 `item_trylock(hv)`**：桶正被写就跳过这个 item（`continue`），不做重试——反正下一轮还会来。
3. **`refcount_incr` 必须等于 2** 才处理；大于 2 说明有人正在读或正要搬页，直接 `refcount_decr` 走人。
4. **`eval` 结束时 item 的引用已交还**：回收分支走 `do_item_unlink_nolock` + `do_item_remove`，存活分支只 `refcount_decr`。

只有一趟 crawl 能跑：`stats_state.lru_crawler_running` 为真时，新的手动请求返回 `BUSY`；自动爬行（`CRAWLER_AUTOEXPIRE`）允许在同一模块内重启各子 LRU。

## Sleep and Pace

遍历本身很快，风险在于「一遍扫完几千万 item」会把 CPU 吃满并和 worker 抢锁。两个旋钮控制节奏：

| 旋钮 | 默认 | 语义 |
| :-- | :-- | :-- |
| `lru_crawler_sleep` | 100 µs | 每处理 `crawls_persleep` 个 item 后睡这么久；`-o` 允许 0~1000000，运行时 `lru_crawler sleep` 超过 1 秒直接拒绝 |
| `crawls_persleep` | 1000 | 睡之前处理多少个 item（内部常量，无命令行开关） |

`sleep = 0` 时仍然会在每个 item 之后**释放并重新获取 `lru_crawler_lock`**——这是给 `pause_threads` 留出抢锁窗口，否则暂停请求可能一直等不到。

## Auto Scheduling

手动 `lru_crawler crawl` 适合排障，生产上真正干活的是 maintainer 每秒一次的判断。判据按 class 独立计算：

1. 取上一轮的 `crawlerstats`：`seen`（存活 item 数，回收的不计入）与 `noexp`（无 TTL 的数量），**可回收上限** `possible = seen - noexp`。
2. **水位** `low_watermark = possible / 100 + 1`——至少要能回收 1% 才值得爬一趟。
3. 把 `histo[0..59]`（每格 60 秒的剩余 TTL 直方图）从前向后累加，第一次超过水位的那一格 `x` 决定**期望等待** `x * 60` 秒；累计不到水位说明「近期没东西会过期」，等待再 `+60` 秒。
4. `next_crawl_wait` 向期望值靠拢（每次调整 60 秒），上限 `MAX_MAINTCRAWL_WAIT = 3600` 秒——保证每小时至少扫一次。
5. `skip_wait` 触发时看上一轮战果：`reclaimed > low_watermark` 说明还有油水，等待置 0 立刻再跑；否则至少等 60 秒。
6. 实际启动时间记作 `current_time + wait + 5`（5 秒余量）。

真正启动时还会算 `tocrawl_limit`：取本轮要扫的各 class 中队列长度最大值，再被 `settings.lru_crawler_tocrawl`（非 0 时）截断——这就是「一次最多扫多少个」的来源。

一个容易忽略的联动：**手动请求撞上自动爬行时，代码会把 `block_ae_until` 设成 60 秒后**，即自动爬行被压住一分钟。频繁手动 `crawl` 反而会让过期清理变慢。

## Commands

| 子命令 | 说明 | 返回 |
| :-- | :-- | :-- |
| `lru_crawler crawl all` | 扫所有 class（每 class 的四个 LRU 段都标记） | `OK` / `BUSY` / `NOTSTARTED` |
| `lru_crawler crawl 1,2` | 只扫指定 class；内部会把 `sid|HOT/WARM/COLD/TEMP` 全置位 | 同上，越界返回 `BADCLASS` |
| `lru_crawler metadump all\|hash\|1` | 导出元数据，`hash` 走哈希表而非 LRU 队列 | 数据流 + `END` |
| `lru_crawler mgdump ...` | 只导出 key，可对接 `mg` 批量取 | 数据流 + `EN` |
| `lru_crawler tocrawl <n>` | 设置每 class 每轮上限，0 = 不限 | `OK` |
| `lru_crawler sleep <µs>` | 设置 item 间睡眠，≤ 1000000 | `OK` |
| `lru_crawler enable\|disable` | 启停 crawler 线程本身 | `OK` |

默认状态要先说清，否则很容易误判：`settings.lru_crawler` 的初值确实是 `false`，但那只是「线程还没跑」的初始值——crawler 线程**默认就在开机时启动**（`start_lru_crawler = true`），线程一进主循环就把该标志置 `true`。因此默认实例里 `lru_crawler crawl`、`metadump`、`mgdump` 全部可用，maintainer 每秒的自动爬行也不看这个标志，只看线程是否活着。真正关掉 crawler 只有两条路：启动时 `-o no_lru_crawler`（线程不起，maintainer 的自动爬行随之失效），或运行时 `lru_crawler disable`。

三个边界必须记住：

- `metadump`/`mgdump` 需要 `dump_enabled`，`-X` 启动会让它们直接返回 `ERROR`。
- 两者都**不能 pipeline**：连接会被切到 `conn_watch` 状态（复用 watch 的租借机制），前面堆了命令就报 `ERROR cannot pipeline other commands before metadump`。
- 输出走 crawler 自己的 socket 写路径：缓冲从 128 KB 起步，剩不足 8 KB 就翻倍；单行必须能塞进 8 KB（因此二进制 key 走 base64）；写超时以 1 秒为粒度轮询 1800 次后断连，避免慢客户端把内存拖爆。

## Failure Modes

| 现象 | 成因 | 处理 |
| :-- | :-- | :-- |
| `ERROR locked try again later` | `metadump hash` 走哈希表，但 `assoc_get_iterator()` 拿不到（扩容进行中） | 重试；扩容结束后即可 |
| `BUSY currently processing crawler request` | 已有一轮在跑 | 等它结束；注意这会顺带压住自动爬行 60 秒 |
| `NOTSTARTED no items to crawl` | 目标队列为空 | 正常，不是错误 |
| crawler 长期不启动 | `histo` 累积不到 1% 水位（大量无 TTL 或无即将过期） | 属正常节能；确需清理就手动 `crawl` |
| 过期 item 仍占内存 | 启动时带了 `-o no_lru_crawler`，或运行过 `lru_crawler disable` | 见 [Configuration](/docs/CS/DB/Memcached/Configuration.md) |
| metadump 卡住不动 | 客户端不读，写缓冲翻倍到超时 | 断连；用独立连接分批导出 |

`metadump hash` 还有一个隐含代价：`assoc_get_iterator()` 会**阻塞哈希表扩容**直到遍历结束，所以对超大实例做全表导出时，写入触发的扩容会被推迟——导出期间应关注 `hash_power_level` 是否卡住不动。

## Observability

| 指标 | 位置 | 读法 |
| :-- | :-- | :-- |
| `crawler_reclaimed` | `stats items`（每 class 与合计） | 累计回收数；增长停滞说明水位判据一直没被满足 |
| `crawler_items_checked` | `stats items` | 累计检查数，与 reclaimed 相除得回收率 |
| `lru_crawler_starts` | `stats` | 启动次数，用来判断自动爬行频率是否符合预期 |
| `lru_crawler_running` | `stats` | 当前是否有一轮在跑 |
| `lru_crawler_sleep` / `lru_crawler_tocrawl` | `stats settings` | 回读运行时改过的值，确认调参生效 |
| `CRAWLER_STATUS` 日志行 | logger（`-o verbose` 打开后可见） | 含水位、可回收量、距上轮时间、下轮等待、耗时、seen、reclaimed |

那行日志是排「为什么 crawler 不动」最快的入口：如果 `available_reclaims` 始终低于 `low_watermark`，说明实例里可回收的东西确实不多，此时该看的是淘汰与 TTL 设计，而不是 crawler 配置。

## Turn It On or Off

默认就该开着（线程本就默认起，自动爬行也在跑，不需要额外开任何开关）。它的成本被两个旋钮压得很低（每 1000 个 item 睡 100 µs，等于把 CPU 占用摊到几乎不可见），收益是**精确回收**——这是近似 LRU 做不到的：采样淘汰可能放过一个早已过期的 item，而 crawler 是按队列顺序逐个判定。

真正需要关掉它的场景只有一类：**极端延迟敏感 + TTL 极短 + 命中率极高**的实例，此时过期 item 会被访问路径顺手带走，crawler 的收益接近零；关掉后请确认 `slab_automove` 仍能回收空间，否则 chunk 会被死 item 钉住。

## Links

- [Memcached](/docs/CS/DB/Memcached.md)
- [Eviction](/docs/CS/DB/Memcached/Eviction.md)
- [Item](/docs/CS/DB/Memcached/Item.md)
- [Slab_Automove](/docs/CS/DB/Memcached/Slab_Automove.md)
- [Configuration](/docs/CS/DB/Memcached/Configuration.md)
- [Stats_And_Observability](/docs/CS/DB/Memcached/Stats_And_Observability.md)
- [Hash_Table](/docs/CS/DB/Memcached/Hash_Table.md)

## References

1. [memcached — doc/new_lru.txt](https://github.com/memcached/memcached/blob/master/doc/new_lru.txt) — segmented LRU 与 crawler 的官方说明
2. [memcached — doc/protocol.txt](https://github.com/memcached/memcached/blob/master/doc/protocol.txt) — `lru_crawler` 子命令与 metadump 输出格式
3. [memcached 1.6.47 Release Notes](https://github.com/memcached/memcached/wiki/ReleaseNotes1647) — 本轮基线的变更记录
