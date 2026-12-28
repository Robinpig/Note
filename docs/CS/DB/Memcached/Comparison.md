## Introduction

「Memcached 该不该换成 Redis」这个问题问得太窄。真实决策发生在六个候选之间：Redis 与 Valkey 同源分叉、Dragonfly 用另一种并发模型重做协议兼容层、Pika 与 SSDB 把数据放到盘上换容量。它们不是同一物的不同版本，而是沿两条轴分布的一族工具。

本页是选型入口：先给候选定位，再指出每个分岔该读哪一册。**逐机制的深度对照不在本页**，Memcached 与 Redis 的五处机制差异见 [Compare Redis](/docs/CS/DB/Memcached/Compare_Redis.md)。

> [!IMPORTANT]
> 候选基线：Memcached 1.6.47、Redis 8.12.2、Valkey 9.2.2、Dragonfly 2.2.1、Pika 3.5.7、SSDB 1.9.9；跨产品数字一律标注来源性质（实测 / 厂商宣称）。

![图 1. 内存键值缓存的光谱——读法：先在两轴上给业务定位，再看附近有谁；Memcached 固定在左下角，这是定位而非缺陷。](./img/mc-cache-spectrum.svg)

## The Two Axes

两条轴解释了这一族工具的全部分歧：

- **语义轴**：value 是不透明字节，还是带类型的结构。它决定了内存治理方式（定长 chunk vs 通用分配器）、协议能力（Meta flag vs 类型命令）、以及客户端负担（序列化全在应用侧 vs 交给服务端）。
- **责任轴**：数据能不能丢。它决定了有没有持久化、有没有 fsync 抖动、重启时是回源还是加载、以及要不要为「进程挂了数据还在」付内存与延迟成本。

Memcached 站在左下角：两条轴都取最小值，于是换来了最简单的运维模型——没有落盘、没有分片状态、没有类型编解码，节点之间互不通信。

## Candidate Matrix

| 维度 | Memcached 1.6.47 | Redis 8.12.2 | Valkey 9.2.2 | Dragonfly 2.2.1 | Pika 3.5.7 | SSDB 1.9.9 |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- |
| 定位 | 纯字节缓存 | 内存数据结构服务器 | Redis 的 BSD 分叉 | 协议兼容的高吞吐重写 | 盘上大容量 KV | LevelDB 之上的 KV |
| value 语义 | 不透明字节 | 强类型 + 编码自适应 | 同 Redis | 同 Redis（协议兼容） | 同 Redis（协议兼容） | 字节 / 有序集合等少量结构 |
| 存储引擎 | 纯内存 slab | 纯内存 + RDB/AOF | 同 Redis | 纯内存 DashTable | RocksDB | LevelDB |
| 持久化 | 无 | RDB / AOF | RDB / AOF | RDB / AOF | binlog + 文件全量 | binlog |
| 淘汰 | 四段 LRU + crawler + automove | 近似 LRU/LFU 采样 | 同 Redis | 随机淘汰（stash 桶击穿） | 依赖引擎 compaction + 内存缓冲 | 依赖引擎 |
| 并发模型 | worker 线程池，锁到桶 | 命令执行单线程 + io-threads | 同 Redis | thread-per-core | 多线程 + 引擎后台线程 | 多线程 |
| 分片 | 客户端 / 代理 | Cluster 16384 槽 | 同 Redis | 单实例多核 + 集群模式 | 社区版无原生集群 | 客户端 |
| 协议 | 文本 / 二进制 / Meta | RESP2 / RESP3 | RESP2 / RESP3 | RESP + Memcached 文本 + HTTP | RESP | 自有文本协议 |
| 许可 | BSD-3 | RSALv2 / SSPLv1 / AGPLv3 | BSD-3 | DSAL（2.1 起） | BSD-3 | BSD-3 |

两处口径需要纠正，旧资料里流传很广：

- **Dragonfly 的淘汰不是 LFRU/2Q**，2.2.1 源码里是按 stash 桶击穿的随机淘汰；**许可证也不是 BSL 1.1**，2.1 起为 DSAL（详见 [Dragonfly](/docs/CS/DB/Dragonfly/Dragonfly.md)）。
- **Pika 的瓶颈常在磁盘而不是 CPU**：延迟升高而 CPU 不满，先看 compaction 与全量同步，而不是加线程。

## Where the Fork Happens

### Opaque Bytes vs Typed Values

这是最本质的一条，也是唯一无法靠加机器绕过的差异。

- Memcached 收到的 value 就是字节，服务端不解码：省掉类型解析，也就意味着**任何字段级操作都要「取出 → 改 → 写回」**，并因此承担 CAS 冲突。
- Redis 系（含 Valkey、Dragonfly、Pika）知道结构，能 `HSET user:1 age 31` 只改一个字段；代价是每种类型要维护编码与元数据（listpack ↔ hashtable、skiplist 等），内存与 CPU 都要为通用性付费。

推论：如果 value 本来就是 protobuf / JSON 的整体 blob，缓存层的「类型」能力毫无用处，Memcached 的极简反而更快；如果需要在缓存里做 `HGETALL`、`ZRANGE`、集合运算，Memcached 直接出局。

### Volatile vs Durable

Memcached 不落盘，重启冷启动。三条连带后果：

1. 内存全部给数据，没有 RDB fork、没有 AOF 缓冲。
2. 启动是常数时间，不需要加载索引。
3. 冷启动期必须限流 + 分批预热，否则回源风暴会打穿数据库。

Redis/Valkey/Dragonfly 有 RDB + AOF：重启不必回源，但 `appendfsync everysec` 最坏丢 1 秒，且 fork 会带来尾延迟抖动。Pika/SSDB 把数据放盘，容量换延迟——它们的「内存」是缓存层而非数据本体。

### Client-Side vs Server-Side Sharding

| | 客户端分片 | 服务端分片 |
| :-- | :-- | :-- |
| 代表 | Memcached + ketama 客户端 / 代理 | Redis Cluster、Valkey Cluster |
| 分片感知者 | 应用或代理 | 服务端内部 |
| 多 key 操作 | 需 scatter-gather | 跨槽失败，需 `{hash tag}` |
| 故障恢复 | 客户端剔除故障节点 | 槽迁移 + 故障转移 |
| 运维面 | 节点列表在配置里 | 集群状态 + 迁移进度 |

Memcached 选左侧的根因是「零协调」：节点间不通信，就没有集群状态、没有迁移、没有投票。这条取舍在 [Distributed](/docs/CS/DB/Memcached/Distributed.md) 里展开。

## The Rest of the Family

除了直接候选，还有两类东西会出现在选型讨论里：

- **代理层**：Twemproxy 与 Mcrouter 都在客户端与 Memcached 之间做分片与连接复用。Twemproxy 是通用代理，Mcrouter 是 Facebook 为 memcached 写的路由层（支持前缀路由、故障转移、shadow 流量）。代理的代价是多一跳 RTT 与单点扩容问题；收益是应用零改造。Memcached 自 1.6 起还内置了 **proxy 模式**（`-o proxy_config=...`，Lua 配置，见 [Proxy](/docs/CS/DB/Memcached/Proxy.md)），把路由下沉到服务端进程内。
- **混合内存产品**：Aerospike 把索引放内存、数据放 SSD；Couchbase 的 memcached bucket 协议兼容但不持久化，Couchbase bucket 则持久化。它们解决的是「数据集远大于内存但仍要低延迟」的问题，代价是运维复杂度上一个台阶。

## Decision Path

三个问题足够定位，按顺序问：

1. **这份缓存能不能丢？** 能丢 → 继续；不能丢（计数器、排行榜、会话状态）→ 直接排除 Memcached，去 Redis/Valkey 或盘上方案。
2. **value 需要服务端理解吗？** 需要字段级读写、范围查询、集合运算、Pub/Sub、Lua → 排除 Memcached。
3. **数据量是否远大于内存，且能接受毫秒级盘上延迟？** 是 → Pika / SSDB / Aerospike 一类；否 → 留在内存方案。

三个问题都答「能丢 / 不需要 / 内存够」，Memcached 就是最省的那一档；任何一条翻转，它都不该被选中——这不是性能问题，是能力边界。

## Subvolume Pointers

| 想弄清的事 | 读哪一册 |
| :-- | :-- |
| Memcached 与 Redis 的五处机制差异 | [Compare Redis](/docs/CS/DB/Memcached/Compare_Redis.md) |
| 客户端分片、ketama、Twemproxy | [Distributed](/docs/CS/DB/Memcached/Distributed.md) |
| 内置 proxy 模式与 Lua 配置 | [Proxy](/docs/CS/DB/Memcached/Proxy.md) |
| slab 与 chunk 的内部浪费从哪来 | [Memory Allocation](/docs/CS/DB/Memcached/Memory_Allocation.md) |
| 淘汰与过期清理的判据 | [Eviction](/docs/CS/DB/Memcached/Eviction.md) |
| 内存不够时的盘上扩展 | [Extstore](/docs/CS/DB/Memcached/Extstore.md) |

## Memory Claims, Handled Carefully

跨产品内存对比几乎没有可迁移的结论，原因在分母：

- Memcached 的定长 chunk 在 value 分布集中时效率很高，在「大量小 value」时内部浪费明显；Redis 的 per-key 元数据（`robj` + `dictEntry` + sds 头）在小 value 场景占比更高，但编码自适应（listpack）能扳回一部分。
- 因此「同内存下有效 item 多 15%~30%」「内存比 Redis 低 30%」这类说法，只在特定 value 分布与 key 数量下成立，属于压测结论或厂商宣称，不能当作选型依据。

正确的比较方式是拿**自己的 key/value 分布**跑一遍：Memcached 用 `stats sizes`（需 `-o track_sizes`）与 `stats items` 看 chunk 利用率，Redis 用 `MEMORY USAGE` 抽样估算。

## Links

- [Memcached](/docs/CS/DB/Memcached.md)
- [Compare Redis](/docs/CS/DB/Memcached/Compare_Redis.md)
- [Redis](/docs/CS/DB/Redis/Redis.md)
- [Valkey](/docs/CS/DB/Valkey/Valkey.md)
- [Dragonfly](/docs/CS/DB/Dragonfly/Dragonfly.md)
- [Pika](/docs/CS/DB/Pika/Pika.md)
- [SSDB](/docs/CS/DB/SSDB/SSDB.md)

## References

1. [Memcached — doc/protocol.txt](https://github.com/memcached/memcached/blob/master/doc/protocol.txt) — 三协议与 Meta 规范
2. [Redis — Key eviction](https://redis.io/docs/latest/develop/reference/eviction/) — 近似 LRU/LFU 与采样
3. [Redis — Cluster specification](https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/) — 16384 槽
4. [Valkey — Documentation](https://valkey.io/docs/) — 分叉后的许可与版本线
5. [Dragonfly — GitHub](https://github.com/dragonflydb/dragonfly) — 并发模型与许可
