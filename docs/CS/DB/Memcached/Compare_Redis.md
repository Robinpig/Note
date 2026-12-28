## Introduction

Memcached 与 Redis 常被当成「同一类东西的两个牌子」，实际是两个相反的起点：Memcached 从「一台极快的字节缓存」出发，凡是不利于这个目标的能力一律不做；Redis 从「一个内存数据结构服务器」出发，把表达能力放在第一位，再为缓存场景补上淘汰策略。

> [!IMPORTANT]
> Memcached 侧基线 1.6.47（commit `0f8c174`），Redis 侧基线 8.12.2；对照的 Valkey 9.2.2 与 Redis 在本文涉及的机制上基本同构，差异只在许可与治理。

![图 1. 五个机制上的分岔——读法：逐行看左右两栏的因果链，注意每一项都是取舍而不是强弱。](./img/mc-vs-redis.svg)

## Data Model

| | Memcached | Redis |
| :-- | :-- | :-- |
| value | 不透明字节串，长度 ≤ `-I`（默认 1 MB） | `robj`，带类型：String / List / Hash / Set / ZSet / Stream / Bitmap / HLL / JSON |
| 服务端能做什么 | 存、取、整段替换、追加、`incr/decr` | 按字段/成员读写、范围查询、集合运算、脚本 |
| 客户端负担 | 序列化与反序列化全在应用侧 | 结构语义交给服务端，客户端只发命令 |

这条差异决定了后面所有机制的形态。不透明字节让 Memcached 可以完全不懂内容，于是能只用「定长 chunk + 指针」管理内存、只在字节层面做 CAS；Redis 必须维护每种类型的编码（如 Hash 的 listpack → hashtable 转换、ZSet 的 listpack → skiplist 转换），因此每个对象的元数据开销与编码策略都成了调优对象。

一个常被忽略的推论：**Memcached 的 `incr` 只是「恰好能解析成整数」的偶然能力**，它不改 chunk、不重新编码；而 Redis 的 `INCR` 是类型语义的一部分，还参与 `OBJECT ENCODING` 的判断。

## Memory

| 维度 | Memcached | Redis |
| :-- | :-- | :-- |
| 分配器 | 自建 slab：页切成等长 chunk，`-n 48`、`-f 1.25` 生成 class 阶梯 | jemalloc（默认），按 size class 分配 |
| 碎片 | 无外部碎片；内部浪费取决于 class 阶梯与 value 分布 | 有外部碎片风险，`activedefrag` 可选开启 |
| 每 key 开销 | 48 B 头 + CAS 8 B + key + 可选 4 B flags（见 [Item](/docs/CS/DB/Memcached/Item.md)） | `robj` 16 B + `dictEntry` 24 B + sds 头 + key 副本 |
| 大 value | 超过 512 KB 走 chunk 链；超过 1 MB 直接拒绝 | 单个 String 可到 512 MB，但会阻塞命令执行 |
| 观测内存 | `stats slabs` / `stats items` / `stats sizes`（需 `-o track_sizes`） | `MEMORY USAGE key`、`INFO memory`、`MEMORY STATS` |

两者的「内存效率」经常被拿来做基准对比，但结论高度依赖 value 分布：小 value 多时，Memcached 的定长 chunk 内部浪费明显（一个 100 B 的 item 也占 120 B 的 chunk）；大 value 且分布集中时，slab 反而更省，因为没有 per-key 的通用分配器元数据。**任何声称「A 比 B 省 30% 内存」的结论都必须绑定 value 分布与 key 数量。**

## Eviction and Expiration

| 维度 | Memcached | Redis |
| :-- | :-- | :-- |
| 淘汰候选 | 四段 LRU（HOT/WARM/COLD/TEMP），`lru_pull_tail` 从 COLD 尾取 | `maxmemory-policy`：`noeviction` / `allkeys-lru` / `volatile-lru` / `allkeys-random` / `volatile-ttl` / `allkeys-lfu` … |
| 精度 | 精确的四段队列 + 两个命中标记（`FETCHED`/`ACTIVE`） | **近似** LRU/LFU：每个 key 存 24 位访问时钟，淘汰时采样 `maxmemory-samples`（默认 5）个候选取最旧 |
| 过期清理 | LRU crawler 主动爬行，按 class 分片、可 `metadump` 导出；另有 lazy 过期 | 惰性删除 + 主动过期循环（`active-expire-effort` 1~10，默认 1） |
| 内存不足时 | 先淘汰、再考虑 `slab_automove` 搬页；`extstore` 可把冷数据写盘 | 达到 `maxmemory` 即按策略淘汰；无「搬页」概念 |

语义差别值得单独说明：Redis 的近似 LRU 是**为了不引入额外链表与锁**——采样取最旧，精度换吞吐；Memcached 的四段 LRU 是**用链表换精度**，代价是每次命中都可能要动链表（因此才有 `ITEM_UPDATE_INTERVAL` 60 秒的节流与异步 bump 队列）。

## Threading and Latency

Memcached 从 1.4 起就是**多 worker 线程**模型：`-t` 个 worker，各自持有一个 event loop，连接绑定到 worker，共享 slab 与哈希表（锁粒度细到桶与 class）。所以它能靠核数近线性扩展读吞吐。

Redis 的命令执行是**单线程**的（每个实例一个主线程），可选的 `io-threads` 只分担 socket 读写与协议解析；数据操作仍串行。横向扩展靠 Cluster 分片，而不是单实例多核。

这带来两个直接后果：

- **单命令阻塞的影响不同**：Memcached 里一个慢请求只卡住它所在 worker 的连接；Redis 里一条 `KEYS`、一个大 `ZRANGE` 会卡住整个实例。反过来，Redis 也提供了 `UNLINK`、`SCAN` 这类「把工作拆小」的手段。
- **尾延迟结构不同**：Memcached 的锁竞争会表现为「多核也上不去」，Redis 的尾延迟更多来自单线程排队与后台 fork（RDB/AOF 重写）。

值得注意的是，Memcached 的 1 MB 单 value 上限在这里反而成了优势：它天然限制了单命令的最坏耗时。

## Protocol

| | Memcached | Redis |
| :-- | :-- | :-- |
| 协议族 | 文本、二进制、Meta（三种可同端口混用） | RESP2 / RESP3 |
| 多 key 取 | `get k1 k2 …`，一次往返；`gat` 可带 TTL | `MGET` |
| 元信息 | Meta 协议用单字符 flag 组合（`mg k v f t c`…）返回 TTL、CAS、命中标记 | RESP3 的 map/set 类型 + `OBJECT`、`TTL` 等独立命令 |
| 客户端缓存 | 无内建；靠 Meta 的 `N`/`T` 等 flag 自行实现 | RESP3 + `CLIENT TRACKING` 内建失效通知 |

Meta 协议是 Memcached 近年最重要的协议演进：它把「取 value + 取 TTL + 取 CAS」压进一次往返，且仍兼容文本解析器的性能特征，本质上是**在极简协议上加了一层可组合的元数据**。

## Distribution and Atomicity

Memcached 没有任何跨节点协调（详见 [Distributed](/docs/CS/DB/Memcached/Distributed.md)）：分片在客户端或代理，节点间不通信；原子性只有单 key 的 `cas`。

Redis Cluster 是服务端分片：16384 槽、CRC16 取模、Gossip 交换拓扑、槽迁移在线进行；多 key 命令要求同槽（或用 `{hash tag}` 强制同槽），`MULTI/EXEC` 与 Lua 脚本在单节点内原子。

选择点很实际：**如果你的应用本来就能改客户端、且缓存可丢**，Memcached 的零协调意味着没有集群状态要维护、没有槽迁移要担心；**如果需要服务端分片 + 多 key 原子性**，那就不是 Memcached 的赛道。

## Persistence and Restart

Memcached 完全不落盘：重启即冷启动，恢复靠上游回源。优点是没有 fsync、没有 fork、没有 AOF 重写，内存全部给数据；缺点是冷启动期的回源风暴可能压垮数据库——这也是实践中必须做「分批预热 + 限流」的原因。

Redis 有 RDB 与 AOF（`appendfsync everysec` 默认），重启不必回源，但代价是：fork 造成的延迟抖动、AOF 缓冲区内存、以及「持久化成功 ≠ 数据安全」的语义边界（`everysec` 最坏丢 1 秒）。

## Observability

Memcached 是一套扁平计数器 + `stats <sub>` 家族（见 [Stats And Observability](/docs/CS/DB/Memcached/Stats_And_Observability.md)），配合 `watch` 事件流；没有慢查询日志，因为单命令没有「慢」的定义（除磁盘读）。

Redis 的观测面更宽：`INFO` 分节、`SLOWLOG`、`LATENCY` 子系统、`COMMANDSTATS`、keyspace notifications。代价是采集本身可能成为负担（`INFO all` 在命令量极大时也有成本）。

## Reading Benchmarks Honestly

缓存基准测试的结论极易被三个变量翻转，比较前先对齐：

| 变量 | 影响 |
| :-- | :-- |
| value 大小与分布 | 决定 Memcached 的 chunk 命中率、Redis 的编码与分配开销 |
| pipeline 深度 | 深度越大，网络 RTT 的权重越低，单线程模型的差距被压缩 |
| 连接数与线程数 | Memcached 需要 `-t` 匹配核数；Redis 需要足够的连接并行度 |

因此「Memcached 比 Redis 快 N 倍」这类结论只对特定负载成立；反过来「Redis 单线程所以慢」也不成立——在 pipeline 深的场景里，单线程往往更省上下文切换。

## Decision Checklist

| 问题 | 选 Memcached | 选 Redis / Valkey |
| :-- | :-- | :-- |
| value 需要服务端理解（字段级读写、范围查询）？ | 否 | 是 |
| 缓存丢失可接受（能回源）？ | 是 | 否 |
| 需要服务端分片与多 key 原子性？ | 否 | 是 |
| 想用单机多核把读吞吐打满？ | 是 | 需 Cluster |
| 需要 Pub/Sub、Stream、Lua？ | 否 | 是 |

## Links

- [Memcached](/docs/CS/DB/Memcached.md)
- [Comparison](/docs/CS/DB/Memcached/Comparison.md)
- [Distributed](/docs/CS/DB/Memcached/Distributed.md)
- [Redis](/docs/CS/DB/Redis/Redis.md)
- [Valkey](/docs/CS/DB/Valkey/Valkey.md)

## References

1. [Redis — Key eviction](https://redis.io/docs/latest/develop/reference/eviction/) — 近似 LRU/LFU 与 `maxmemory-samples`
2. [Redis — Expiration](https://redis.io/docs/latest/develop/reference/eviction/#active-expiration) — 主动过期循环与 `active-expire-effort`
3. [Memcached — doc/protocol.txt](https://github.com/memcached/memcached/blob/master/doc/protocol.txt) — 文本/二进制/Meta 三协议
4. [Redis — Cluster specification](https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/) — 16384 槽与 hash tag
