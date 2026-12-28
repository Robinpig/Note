## Introduction

Memcached 的观测体系有三层，代价从低到高：**累计计数器**（读一次就聚合，几乎免费）、**采样快照**（要遍历或加锁，随规模变贵）、**事件流**（`watch`，实时但会丢）。绝大多数排障失败不是「没数据」，而是**用错了层**——比如拿单点计数判断突发，或在压测里高频调 `stats sizes`。

> [!IMPORTANT]
> 基线 Memcached 1.6.47（tag `1.6.47`，commit `0f8c174`），计数聚合在 `thread.c` / `memcached.c`，事件流在 `logger.c`。

![图 1. 三层观测面与各自代价——读法：先看计数器如何在线程间聚合，再看快照类命令为什么贵，最后看 watch 的事件类别与丢弃语义。](./img/mc-stats.svg)

## Counters

计数的存储方式是「每线程一份 + 读时汇总」：

- 每个 worker 有自己的 `thread_stats`，命令处理路径只在**无锁**状态下改自己那份（`STATS_LOCK` 只保护全局 `stats` 的少数累加）。
- `stats` 命令执行时通过 `get_stats()` 遍历所有线程的计数并相加，同时输出连接状态（`curr_connections`）、内存状态（`bytes`、`limit_maxbytes`）等全局量。
- 因此**计数读取是精确的、但有瞬时不一致**：跨线程累加过程中新到的请求会被算进下一次采样。

常用派生指标：

| 指标 | 算法 | 读法 |
| :-- | :-- | :-- |
| 命中率 | `get_hits / cmd_get` | 低于 80% 时先确认这不是「刚重启」造成的 |
| 淘汰率 | `Δevictions / Δcmd_set` | 持续 > 0 说明内存不足或 class 分配失衡 |
| 连接压力 | `Δtotal_connections` 与 `curr_connections` | 前者猛涨后者不高 = 短连接风暴 |
| 回收情况 | `stats items` 里各 class 的 `reclaimed` | 回收占比高说明 TTL 设得太短 |

`stats reset` 只清计数（`stats_reset()` 里同时清 `thread_stats` 与 prefix 统计），不动配置与 `uptime`，所以监控平台抓速率时应以两次采样差值为准，而不是绝对值。

## Snapshots

| 命令 | 内容 | 代价与注意 |
| :-- | :-- | :-- |
| `stats items` | 各 class 的 item 数、age、evicted、reclaimed | 遍历 256 个 class 的 LRU 头，需持各 class 锁 |
| `stats slabs` | 各 class 的 chunk 尺寸、总量、在用、页数 | 同上，额外读 slab 全局统计 |
| `stats conns` | 每条连接的地址、状态机、读写字节 | **刻意不加锁**：`conns` 数组永不释放，源码注释写明「宁可输出略有不一致，也不引入锁」 |
| `stats sizes` | 按 32 字节桶统计 item 数 | 全表遍历，需 `-o track_sizes`；生产环境慎用 |
| `stats extstore` | 页数、空闲页、读写字节 | 仅在启用 extstore 时存在 |
| `stats proxy` / `proxybe` / `proxyfuncs` | 代理层与后端的运行态 | 仅在启用 proxy 时存在 |
| `stats cachedump <class> <limit>` | 某 class 的 key 列表 | 受 `-X`（`dump_enabled`）控制 |
| `stats detail on\|off\|dump` | 按 key 前缀聚合 get/hit/set/del | 同样受 `-X` 控制，分隔符默认 `:` |

`stats sizes` 的代价值得单独强调：它要遍历哈希表里的所有 item，是 **O(总 item 数)** 的操作。把它放进 1 秒一次的监控探针，等于给自己制造周期性延迟尖峰——正确做法是启动时开 `track_sizes`、排障时手工调一次，或改用 `stats items` 看 class 维度分布。

`-X` 关闭的是「元数据导出」这一整类能力（`stats cachedump`、`stats detail`、`lru_crawler metadump` 等）：对外暴露的实例应默认关闭，否则任何能连上来的人都能拉走全部 key 名单。

## Event Stream

`watch` 把逐条事件推给当前连接，实现是一个固定大小的 per-thread 环形缓冲（`logger.c`，条目上限 2 KB、单 watcher 缓冲 256 KB）：

```text
watch fetchers evictions mutations
```

| 类别 | 内容 |
| :-- | :-- |
| `rawcmds` | 原始命令文本（诊断协议层问题） |
| `fetchers` | 每次 `get` 的 key、命中与否、耗时 |
| `mutations` | `set` / `add` / `delete` 等写操作 |
| `evictions` | 被淘汰的 item（含 class 与原因） |
| `sysevents` | crawler 状态、slab 搬页 |
| `connevents` | 新连接、关闭、错误、TLS 错误 |
| `proxyreqs` / `proxyevents` | 代理层的请求与事件 |

三个必须知道的限制：**缓冲满即丢**（丢的是旧事件，不是新事件）、**watch 连接不能 pipelining 其他命令**（`ERROR cannot pipeline other commands before watch`）、`-W` 可以整体关闭该能力。所以它适合「现场抓 30 秒」这种诊断用法，不适合当审计日志。

## Reading the Numbers Together

排障时按固定顺序看，能少走弯路：

1. **命中率掉** → 先看 `stats items` 的 age 与 `evicted`：age 突然变小说明淘汰在加速；再确认 `curr_items` 是否被打满。
2. **CPU 高但 QPS 不高** → 看 `cmd_get` 与 `get_hits` 比例、`threads` 数、以及是否有 `stats sizes` 类命令被高频调用。
3. **延迟抖动** → 看 `listen_disabled_num`（达到 `maxconns` 后被拒绝的次数）与 `conn_yields`（事件循环因单连接活动过多而主动让出）；两者非零都意味着「不是缓存慢，是排队」。
4. **单 key 异常** → `lru_crawler metadump all` 找出该 key 所在的 class 与状态，再用 `watch fetchers` 观察它的访问模式。
5. **内存对不上** → 对比 `stats slabs` 的 `total_pages` 与 `-m`，差额通常是 chunk 内部浪费（见 [Memory Allocation](/docs/CS/DB/Memcached/Memory_Allocation.md)）或 extstore header。

## Links

- [Memcached](/docs/CS/DB/Memcached.md)
- [Commands](/docs/CS/DB/Memcached/Commands.md)
- [Eviction](/docs/CS/DB/Memcached/Eviction.md)
- [Extstore](/docs/CS/DB/Memcached/Extstore.md)
- [Configuration](/docs/CS/DB/Memcached/Configuration.md)

## References

1. [protocol.txt — Stats](https://github.com/memcached/memcached/blob/master/doc/protocol.txt) — `stats` 各子命令的权威字段说明
2. [logger.c](https://github.com/memcached/memcached/blob/master/logger.c) — watch 事件缓冲实现
3. [stats_prefix.c](https://github.com/memcached/memcached/blob/master/stats_prefix.c) — 前缀维度统计
