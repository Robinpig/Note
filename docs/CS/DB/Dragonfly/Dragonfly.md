# Dragonfly

> [!IMPORTANT]
> 本文以 Dragonfly **v2.2.1** 为基线。

## Version Baseline

| 版本 | 日期 | 与本文相关的关键变化 |
| :-- | :-- | :-- |
| 2.0.0 | 2026-09-16 | 三年后首次主版本号跃迁，性能与生产成熟度分水岭 |
| **2.1** | 2026-11-04 | **许可证从 BUSL-1.1 改为 DSAL**（Dragonfly Source-Available License） |
| 2.2.0 | 2026-12-09 | AOF 从「能写」变成「能用」：可立即服务、跨分片数重放、容忍截断、副本可开、自动 checkpoint；搜索支持模糊匹配与 `ismissing()`；RESP3 回复对齐；**副本默认不再自行删除过期键** |
| 2.2.1 | 2026-12-16 | AOF 加固：重放不再按当前时钟判过期、全量同步崩溃的节点在重定基前拒绝写入；修事务队列顺序与 cache_mode 的 bump 缺陷 |

两处必须纠正的旧口径：**许可证不是 BSL 1.1**（2.1 起为 DSAL，见下），**缓存淘汰也不是 2Q/LFRU**（v2.2 源码里是按 stash 桶击穿的随机淘汰）。这两条在旧资料里流传很广，本文按 2.2.1 源码改写。

## Introduction

Dragonfly 是面向多核机器重写的内存存储，兼容 Redis 与 Memcached 协议，可作为**直接替换**。它的全部设计围绕一句话：**把 Redis 集群压进一个进程**。

三个决定性选择：

1. **thread-per-core + shared-nothing**。每核一个 proactor 线程，键空间切成与该线程数相同数量的 shard，每个 shard 只被自己的线程碰，跨线程只传消息，不共享锁。这解决了 Redis「单核天花板」问题，代价是跨分片操作必须走事务子系统。
2. **DashTable 取代 Redis dict**。链式哈希表在多线程下要么加锁要么退化，DashTable 用分段开放寻址 + 桶版本号做到无锁读、增量分裂。
3. **把容量与持久化也做进引擎**。SSD tiering 让「内存装不下」不再是硬上限；AOF + 无 fork 快照让「重启」不再依赖 fork 与 COW。

## License: DSAL, Not BSL

`LICENSE.md` 就是 DSAL 全文，关键约束只有几条，但每条都影响架构选型：

| 条款 | 内容 | 实践含义 |
| :-- | :-- | :-- |
| 生效版本 | 从 **2.1** 起，含后续版本 | 2.0.x 仍是 BUSL-1.1，混跑要注意 |
| Usage Limit | 生产环境**最多 100 vCPU**（同一 Licensee 及其关联方所有实例合计） | 单机 128 核 = 已超限，需商业许可 |
| 非生产 | 不限量、不计入限额 | 测试/CI 可以随便用 |
| 分发 | 可嵌入自家应用分发，但**不得作为独立数据库/缓存产品**转售 | 托管服务需要商业许可 |
| 监控 | 不得移除或干扰用量监控组件 | 别改二进制里的计数逻辑 |

一句话：**自用免费（100 vCPU 以内），卖 DBaaS 不行**。

## Mental Model

Dragonfly 的问题可以按四层定位，每层有独立的失败样貌：

| 层 | 承担什么 | 关键对象 | 出问题时的表象 |
|---|---|---|---|
| 接口层 | RESP2/3、Memcached、HTTP 控制台共用端口 | `DragonflyConnection`、`ServiceInterface` | 客户端连上但命令报错、协议降级 |
| 调度层 | 连接 fiber、分片、事务跳、squashing | `EngineShardSet`、`Transaction`、`FiberQueue` | 延迟抖动、跨分片命令变慢、单核打满 |
| 存储层 | DashTable、对象编码、TTL、淘汰 | `PrimeTable`、`CompactObj`、`DenseSet` | 内存涨、命中率掉、`Out of memory` |
| 持久层 | 快照、AOF、复制、tiering | `RdbSaver`、`AofManifest`、`Journal`、`TieredStorage` | 重启慢、副本追不上、磁盘写满 |

![图 1. Dragonfly 的四层账本：读法——先判断问题出在接口、调度、存储还是持久层，再翻对应分册](./img/dragonfly-mental-model.svg)

一句话记法：**报错看协议层，抖动看调度层，涨内存看存储层，重启与复制看持久层**。

## Architecture

进程启动时按固定顺序做五件事：解析 flag（开着 swap 会警告）→ 定 `maxmemory`（给 0 取可用内存 × 0.8）→ **校验 `maxmemory ≥ 线程数 × 256MiB`**，不满足直接退出 → 起 proactor 线程池（Linux 上是 io_uring）→ 建 `EngineShardSet`（shard 数默认等于线程数，且不允许超过）。第三步是最容易被忽略的启动失败原因：2 核容器配 `--maxmemory=256MB` 起不来。

**线程**（事件循环 + fiber 调度器）与 **shard**（键空间分区）必须分开看：一个 shard 独占一个线程，所以分片内严格串行——Redis 那套"不用加锁"的假设在分片内依然成立，只是范围从全局缩到了分片。`num_shards` 不是调优旋钮，是硬件的函数。

一条命令从 socket 到数据经过五站：

1. **连接 fiber**：在自己的 fiber 里读 socket、解析 RESP；
2. **命令查表**：`CommandRegistry` 按名字查到 `CommandId`（arity、flags、ACL 类别）；
3. **定位 shard**：对 key 算哈希，映射到目标分片；
4. **投递**：把回调装成 `SuspendedCommand` 投进该 shard 的 `FiberQueue`（MPSC），当前 fiber 挂起等结果；
5. **分片执行**：目标线程上的 consumer fiber 取出执行，结果通过 future 唤醒原 fiber。

同一连接上连续到达的命令不逐条调度，而是按 `pipeline_squash`（默认 1）压扁成批：

| 参数 | 默认 | 作用 |
|---|---|---|
| `pipeline_squash_limit` | 1 GB | 单批压扁的数据量上限 |
| `max_squashed_cmd_num` | 100 | 单批命令条数上限 |
| `max_busy_squash_usec` | 1000 μs | 压扁占用线程的时间片上限 |

收益是摊薄调度开销（100 条 `GET` 只做一次跨线程投递），代价是批内按 shard 重排执行顺序——所以只对无依赖命令成立。

每个 shard 的持有关系是：`EngineShard` → `DbSlice[0..15]` → `PrimeTable`（DashTable 实例），外加 `TxQueue`、journal（复制与 AOF 共用）、`TieredStorage`。这解释了三个现象：`SELECT` 只影响当前分片的 `DbSlice`；`FLUSHALL` 要在所有分片执行；AOF 与 journal 是分片级的。

阻塞命令（`BLPOP`、`WAIT`）不阻塞线程，而是挂起事务：`BlockingController` 按 shard 记录"谁在等哪些 key"，挂起时打 `WAS_SUSPENDED`、唤醒时打 `AWAKED_Q`，这两个标记加 `OUT_OF_ORDER` 构成 `kDirectPollMask`——**只有它们能跳过队列顺序**，因为等的是外部事件。于是"一万个连接同时 `BLPOP`"只消耗一万个 fiber 栈，而不是一万个线程。

分配器与端点：全局 `operator new/delete` 路由到 mimalloc，默认关透明大页（`mi_option_purge_delay=0` 与 2MiB 大页配合会抖 RSS）；主端口默认允许 HTTP（`primary_port_http_enabled=true`），浏览器打开是控制台，`/metrics` 与 `/healthz` 同端口暴露；`--admin_port` 可单开管理端口，`--expose_http_api` 才会开放 `POST /api`。

![图 2. 进程、线程与分片的对应关系：读法——纵向是线程，横向是分片，交叉点决定了锁的边界](./img/dragonfly-architecture.svg)

## DashTable

DashTable 是 Dragonfly 替换 Redis `dict` 的核心结构：**全局目录 + 固定大小段 + 段内开放寻址**。

v2.2.1 的具体尺寸（源码常量）：每段 **64 个常规桶 + 4 个 stash 桶**，每桶 **12 个槽位**，即单段 816 个槽位；每个桶带版本号（`VersionedBB<12>`），让读路径可以无锁校验"我读的这格有没有被并发改过"。段满即分裂，分裂失败可回滚合并（buddy merge），整个过程没有 stop-the-world。

![图 3. DashTable 的分段与分裂：读法——目录只增不减，段内靠开放寻址，满了才分裂](./img/dragonfly-dashtable.svg)

细节见 [DashTable](/docs/CS/DB/Dragonfly/DashTable.md)。

## Data Structures

Redis 的对象编码是一套历史包袱（ziplist/quicklist/intset/listpack 逐代叠加），Dragonfly 重新做了一套：

| 结构 | 表示 | 切换阈值 |
|---|---|---|
| string | `CompactObj` 内联 ≤ 16 字节，超出走 SDS | 16 字节 |
| hash | listpack 序列化 → 哈希表 | 字段长 ≤ 64 且总字节 ≤ 1KB |
| set / hash / zset 小集合 | `DenseSet`（8 字节/桶，邻位插入） | 按元素数 |
| zset | `bptree_set` 或 listpack | 按元素数 |
| TTL | 直接编进 key 的 SDS tag（`SDS_TTL_TAG`） | 无独立过期表 |

TTL 编进 key 这一条最值得记：**没有 `expires` 字典，也没有定时采样**，过期判断就是解码 key 时顺手读一个时间戳——省内存、省一次查找，代价是「过期扫描」这类操作要靠遍历。

细节见 [Data_Structures](/docs/CS/DB/Dragonfly/Data_Structures.md)。

## Transactions

单 key 命令走**单跳（single hop）**：把回调投进目标 shard 队列，执行完就地返回，全程无锁。

跨分片命令走 `Transaction`：先 `InitByArgs` 算出要碰的 shard 集合，再按 `MultiMode` 决定语义：

| 模式 | 含义 |
|---|---|
| `LOCK_AHEAD` | 调度时提前锁住所有 key，多跳间保持原子 |
| `NON_ATOMIC` | 各命令独立执行，等价于 pipeline |
| `GLOBAL` | 全局事务（不按 key 定位 shard） |

`MULTI/EXEC` 与 Lua 里连续的单 shard 命令会被 **squashing** 成一次跳转：给每个 shard 造一个 stub 事务，直接在目标线程内联执行，省掉 N 次调度。这是 Dragonfly 在小命令密集场景跑赢 Redis 的关键手段之一。

细节见 [Transactions](/docs/CS/DB/Dragonfly/Transactions.md)。

## Caching

`--cache_mode=true` 才启用淘汰；不开就是 `noeviction`，写满直接报 `Out of memory`。

v2.2.1 的淘汰**不是 LRU/LFU/2Q**，而是：内存低于预算阈值时，在心跳里按哈希挑一个 stash 桶，从桶尾开始删，跳过 STICK 项与已加锁项、跳过正在序列化的桶，每次最多删 `max_eviction_per_heartbeat`（默认 100）个键。它的目标函数不是"淘汰最冷"，而是"用极小元数据把内存压回预算内"。

另有一道 **RSS 守卫**：RSS 超过 `maxmemory × 1.25` 时，`DENYOOM` 类命令直接失败、主端口拒新连接——因为 RSS 才是 OOM killer 看到的数字。

细节见 [Caching](/docs/CS/DB/Dragonfly/Caching.md)。

## Persistence

两条路并存，职责不同：

- **快照**：无 fork。每个 shard 对自己的数据做版本化遍历，边服务边序列化，落 RDB（Redis 兼容）或 DFS（自有格式，默认）。`--snapshot_cron` 按 cron 触发，正常退出也落一份 `dump-{timestamp}`。
- **AOF**（`--aof`，2.2 起可用）：每 shard 一个段文件（`DFAOF1` 魔数），段头记 shard_id / shard_count / seq，块头 25 字节带 CRC 与 LSN 范围，单块负载上限 8KB；`appendonly.manifest` 记 base 快照与每 shard 的起点（seq + lsn），采用 tmp→fdatasync→rename→fsync(dir) 的原子替换。

两者解决的问题不同：快照给"快速恢复"，AOF 给"少丢数据"。2.2.1 的两个修复正好说明这条链的难点——**重放不能按当前时钟判过期**、**全量同步崩溃后必须先重定基才能收写**。

细节见 [Persistence](/docs/CS/DB/Dragonfly/Persistence.md)。

## Replication

复制走 journal 流：master 把写命令追加进分片 journal，副本按 LSN 拉取。backlog 的保留策略是**时间 + 字节双上限**（`shard_repl_backlog_time_ms` 默认 5000ms，`shard_repl_backlog_max_bytes` 默认 0 表示按预算自动），而不是固定长度。

协议版本见 `DflyVersion`：VER1 起支持副本 ACK，VER3 加 ACL 复制，VER4 加周期 lag 检查，VER5 支持跨 master 部分同步，VER6 加分片级搜索索引与 HNSW 序列化，VER7 加 Valkey 的 hash 字段过期编码，`CURRENT_VER = VER7`。

集群有两种模式：`--cluster_mode=emulated`（单实例假装成多节点集群，客户端无需改）与 `yes`（真分片，带槽迁移）。CRC16 用 Barrett reduction 而不是查表。

细节见 [Replication](/docs/CS/DB/Dragonfly/Replication.md)。

## Tiering

`--tiering=<路径前缀>` 开启 SSD 分层：key 与小元数据留内存，大 value 溢出到本地 NVMe。

三个阈值构成一个滞回环：空闲内存比例低于 **0.5** 开始 offload，低于 **0.1** 停止回传（upload），在途 IO 总量上限 `tiered_max_pending_bytes`（默认 256KB）提供背压。小 value 不是一值一页，而是攒进 **4KB 页**（`SmallBins`），否则每页只放几十字节等于把 SSD 当磁带用。

细节见 [Tiering](/docs/CS/DB/Dragonfly/Tiering.md)。

## Compatibility and Operations

同一个端口同时说 RESP2、RESP3 与 HTTP（`primary_port_http_enabled` 默认开），Memcached 协议走独立的 `--memcached_port`。TLS（`--tls`）、ACL（`--aclfile`）、Lua 5.4（带 `lua_max_stall_ms` 兜底）、搜索（`FT.*`，含 HNSW 向量与模糊匹配）都是原生能力。

运维上要记住：`maxmemory=0` 的含义是**可用内存的 80%**（不是不限），每线程至少 256MiB 否则拒绝启动；`maxmemory` 只约束 RAM，开 tiering 后它不代表总容量。

细节见 [Compatibility_and_Operations](/docs/CS/DB/Dragonfly/Compatibility_and_Operations.md)。

## Comparison

| 维度 | Dragonfly v2.2.1 | Redis 8 | Valkey 9 |
| :-- | :-- | :-- | :-- |
| 执行模型 | thread-per-core，shard 内串行、shard 间并行 | 命令执行单线程（I/O 多线程） | 同 Redis |
| 扩展方式 | 垂直：单机吃满核与内存 | 水平：Cluster 分片 | 水平：Cluster 分片 |
| 哈希表 | DashTable（分段开放寻址 + 桶版本） | dict（链式 + 增量 rehash） | 同 Redis |
| 分配器 | mimalloc，默认关 THP | jemalloc，`activedefrag` | jemalloc |
| 淘汰 | `cache_mode` 下桶采样淘汰；默认 noeviction | 10 种策略 | 8 种策略 |
| 持久化 | 无 fork 快照（RDB/DFS）+ AOF（2.2 起） | RDB fork + AOF | RDB + AOF |
| SSD 分层 | 内建（社区版即有能力） | 无（Redis 8 有 Flash，需看许可/版本） | 无 |
| 许可证 | DSAL：生产 ≤ 100 vCPU 免费 | RSALv2 / SSPLv1 / AGPLv3 三选一 | BSD-3 |

选型判断很短：**单机能装下、要抗单核瓶颈、能接受 source-available 许可与 100 vCPU 上限 → Dragonfly；要纯开源许可或无上限水平扩展 → Valkey/Redis Cluster**。

## Facts Worth Knowing

| 事实 | 影响 |
| :-- | :-- |
| 2.1 起许可证为 DSAL，生产上限 100 vCPU | 大机器部署前先算 vCPU 账，别默认"开源免费" |
| `num_shards=0` 自动 = proactor 线程数，且不允许超过 | shard 数不是调优旋钮，是硬件函数 |
| 每 proactor 线程至少 256MiB，否则启动失败 | 小容器里 `--maxmemory` 设太小会起不来 |
| `maxmemory=0` = 可用内存 × 0.8 | 不是"不限"；容器里要显式配 |
| 默认 `cache_mode=false`，即 noeviction | 写满报 OOM，不会自动淘汰 |
| TTL 编进 key（`SDS_TTL_TAG`） | 没有独立过期表，`DBSIZE` 类操作要自己过滤 |
| DashTable 段 = 64+4 桶 × 12 槽，带桶版本号 | 读无锁靠版本校验，分裂被快照版本阻塞 |
| AOF 块负载上限 8KB，段头 64 字节 | 大批量写会产生大量小段，注意文件数 |
| `shard_repl_backlog_time_ms` 默认 5000 | 副本断线 5 秒内可部分同步，超了要全量 |
| tiering 开时 `maxmemory` 只算 RAM | 别拿 RSS 当容量上限做告警 |

## Reading Path

| 你想搞清楚 | 翻这一册 |
| :-- | :-- |
| 哈希表为什么能无锁读、分裂与合并怎么做 | [DashTable](/docs/CS/DB/Dragonfly/DashTable.md) |
| string/hash/zset 各用什么编码、TTL 存在哪 | [Data_Structures](/docs/CS/DB/Dragonfly/Data_Structures.md) |
| 跨分片命令怎么保证原子、squashing 是什么 | [Transactions](/docs/CS/DB/Dragonfly/Transactions.md) |
| 淘汰到底按什么挑键、RSS 守卫怎么触发 | [Caching](/docs/CS/DB/Dragonfly/Caching.md) |
| 快照与 AOF 的磁盘格式、恢复流程 | [Persistence](/docs/CS/DB/Dragonfly/Persistence.md) |
| 副本怎么追日志、集群槽怎么迁移 | [Replication](/docs/CS/DB/Dragonfly/Replication.md) |
| SSD 分层怎么排水、为什么小值要攒页 | [Tiering](/docs/CS/DB/Dragonfly/Tiering.md) |
| 怎么配、怎么监控、怎么排障、怎么升级 | [Compatibility_and_Operations](/docs/CS/DB/Dragonfly/Compatibility_and_Operations.md) |

## Links

- [DataBases](/docs/CS/DB/DB.md)
- [Redis](/docs/CS/DB/Redis/Redis.md)
- [Valkey](/docs/CS/DB/Valkey/Valkey.md)
- [Memcached](/docs/CS/DB/Memcached.md)
- [SSDB](/docs/CS/DB/SSDB/SSDB.md)
- [Pika](/docs/CS/DB/Pika/Pika.md)

## References

1. [Dragonfly 源码仓库（v2.2.1）](https://github.com/dragonflydb/dragonfly/tree/v2.2.1)
2. [Dragonfly Source-Available License](https://github.com/dragonflydb/dragonfly/blob/v2.2.1/LICENSE.md)
3. [Announcing Dragonfly 2.0](https://www.dragonflydb.io/blog/announcing-dragonfly-2-0)
4. [Dash: Scalable Hashing on Persistent Memory（VLDB 2020）](https://arxiv.org/abs/2003.07302)
5. [Dragonfly 官网](https://dragonflydb.io/)
