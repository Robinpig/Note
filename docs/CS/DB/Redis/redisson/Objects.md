## Introduction

> 版本基线：**Redisson 4.6.1**；服务端 Redis 8.12.2。本篇讲分布式对象：一个 `RMap` 在 Redis 里到底长什么样、哪个操作是原子的、带过期的对象怎么在后台被清理。连接与重试见 [Connection](/docs/CS/DB/Redis/redisson/Connection.md)，锁与信号量见 [Redisson](/docs/CS/DB/Redis/Redisson.md) 与 [Coordination](/docs/CS/DB/Redis/redisson/Coordination.md)。

用 Redisson 的对象接口时，最容易产生的错觉是"我在操作一个 Map"。实际上每个对象都是**一组约定好的 key 加上一组 Lua 脚本**，而这组 key 的布局一旦上线就成了契约：升级、排查、迁移、给别的语言写客户端，全都要按它来读。

所以这一篇的重心是 key 布局与原子边界，而不是接口清单。

## Key Layout as a Contract

| 对象 | Redis 结构 | 关键点 |
| :-- | :-- | :-- |
| `RMap` | 一个 hash | `entryName` 即 hash 名，`toString()` 会带出结构类型 |
| `RMapCache` | hash + 两张 zset | 到期时间与空闲时间各一张，后台任务负责搬运 |
| `RSet` | 一个 set | 无成员级过期 |
| `RSetCache` | set + 临时 key | 借 Lua 在临时 key 上完成"查过期 + 清理 + 写入" |
| `RList` | quicklist | `RDeque` 是同一结构的双向视角 |
| `RQueue` / `RBlockingQueue` | list + 频道 | 阻塞版靠 Pub/Sub 唤醒，不是轮询 |
| `RScoredSortedSet` | zset | score 是 `double`，`addAndGet` 走 `ZINCRBY` |
| `RBucket` | string | `compareAndSet` 只能用 Lua |
| `RBitSet` / `RHyperLogLog` / `RGeo` | string / string / zset | 都是既有类型的封装 |
| `RStream` | stream + 消费组 | 可靠主题就建在它上面 |

这张表为什么叫契约：只要 hash 名与 field 的编码方式不变，**换客户端实现也能读到同一份数据**。反过来，改了 `nameMapper` 或 `Codec`，旧数据就读不出来了——这也是升级 Codec 必须做数据迁移的原因。

## Map

`RMap` 的几个"看起来该是本地的判断"，实际都压到服务端：

| 方法 | 实现方式 | 为什么不能用本地判断 |
| :-- | :-- | :-- |
| `putIfAbsent` | `HSETNX` | 一次往返即原子，本地先 `containsKey` 再 `put` 会丢并发 |
| `remove(k, v)` | `HEXISTS` 后在脚本内比对再删 | 读-比-删三步必须在一个脚本里 |
| `replace(k, old, new)` | 同上 | 乐观更新语义 |
| `fastPut` | 直接 `HSET`，返回值只表示"是否新增" | 少一次读，代价是丢掉旧值 |

`RMap` 与 `RMapCache` 的关系不是"后者多了个 TTL 参数"，而是**多了两个后台维护的结构**。`RMapCache` 写入时同时更新 hash、到期 zset 与空闲 zset，三者的一致性由 `EvictionScheduler` 的后台任务保证——它按固定节奏扫描到期集合，把到点的 field 从 hash 里删掉。

这带来两个必须知道的性质：

- **过期不是实时的**。到点之后、后台任务跑之前，`get` 仍可能返回旧值；判断"是否真的过期"要看 zset 的 score，而不是靠 hash 里还在不在。
- **`maxIdle` 与 TTL 是两套机制**，分别用两张 zset 记录，同时开启时以先到者为准。

## Expiring Objects

`RSetCache` 走的是另一条路：不设后台任务，而是在每次操作时用 Lua 在临时 key（`__redisson_cache_temp`）上完成"查这个成员的到期时间 → 过期就删 → 未过期就继续"。

两者对比：

| | `RMapCache` | `RSetCache` |
| :-- | :-- | :-- |
| 清理方式 | 后台任务搬运 | 操作时就地判断 |
| 额外结构 | 两张 zset | 一个临时 key |
| 内存代价 | 每个 field 有两份时间戳 | 只在实际访问时产生临时数据 |
| 适用 | field 多、需要 `maxIdle`、需要遍历 | 成员数中等、读多写少 |

## Set, List, Queue, ZSet

| 对象 | 结构 | 原子操作 | 非原子（读后写） |
| :-- | :-- | :-- | :-- |
| `RSet` | set | `SADD`/`SREM`/`SISMEMBER` | `removeAll` 大集合时是分批的 |
| `RList` | quicklist | `LPUSH`/`RPOP`/`LINSERT` | `indexOf` + 后续操作 |
| `RQueue` | list | `LPUSH` + `RPOP` | 先 `peek` 再 `poll` |
| `RBlockingQueue` | list + 频道 | `BRPOP` 与订阅唤醒 | —— |
| `RScoredSortedSet` | zset | `ZADD`/`ZINCRBY`/`ZRANGEBYSCORE` | `valueRange` 后本地过滤 |

`RScoredSortedSet` 是这里面最容易被误用的：score 是 `double`，`addAndGet` 用 `ZINCRBY` 是原子的，但**根据 score 做业务判断**（比如"排名进前十就发奖"）需要把判断也放进 Lua，否则两个客户端会同时判定成功。

`RBlockingQueue` 的唤醒机制与锁同构：先 `BRPOP` 拿不到，再订阅频道等通知。这也解释了它为什么不消耗轮询——代价是订阅连接数（见 [Connection](/docs/CS/DB/Redis/redisson/Connection.md) 的连接分池）。

## Local Cached Map

![本地缓存的三种同步策略](../img/redisson-localcache.svg)

图读法：三列是三种 `SyncStrategy`，从上到下都是"写 Redis → 广播什么 → 本地怎么变"；每列底部两行分别是一致性窗口和代价。下方是 `StoreMode`、断连策略与淘汰策略三组开关。

选型按"能接受多旧的数据"来定：要接近实时就用 `UPDATE`（广播完整值，带宽换一致性），要省带宽就用 `INVALIDATE`（广播 16 字节 hash，读时可能回源一次），完全不介意旧值就用 `NONE`。

`StoreMode` 是两个完全不同的东西，容易被配置错：

- `LOCALCACHE`：数据**只存本地**，Redis 仅作为失效消息的通道。读不发命令，但**本机重启后数据全丢**，且新实例上线时本地是空的。
- `LOCALCACHE_REDIS`：两边都写，Redis 是真相源，本地是加速层。

`ReconnectionStrategy` 解决断连风暴：`CLEAR` 一断连就清空（安全但会把缓存全打掉），`LOAD` 把失效记录写进日志、断连 10 分钟内按日志逐条补齐，超过 10 分钟才整体清空。

## Iteration

所有"遍历"接口都建在 `SCAN` 家族上，因此都是**弱一致**的：

- `RMap.keySet()`、`RSet`、`RScoredSortedSet` 用 `HSCAN` / `SSCAN` / `ZSCAN` 分批拉取
- 遍历期间新增或删除的条目，可能被看到、也可能被漏掉
- 遍历开销由 `count` 参数和本地批大小控制，大集合上不要一次 `toArray()`

需要强一致遍历的场景只能用 `WATCH` + 重试，或者接受"导出的是快照"。

## MapReduce

`RMapReduce` 是 `RMap` 上的离线聚合：按 `HSCAN` 分区把 field 分给多个 reducer，各自在本地做 map，最后汇总。

它适合"每天跑一次统计"，不适合在线请求路径——因为它会在客户端产生大量扫描流量，且不保证读到同一时刻的快照。在线聚合应该用 `ZINCRBY`、HyperLogLog 这类服务端结构。

## Keys and Less Common Types

剩下这批用得少、但选错代价不小：

| 对象 | 结构 | 什么时候用它 |
| :-- | :-- | :-- |
| `RKeys` | 客户端视图 | 批量 `delete`/`unlink`、`countExists`、按模式取键 |
| `RBinaryStream` | 分块的多个 key | 大对象（文件、序列化快照），避免单 value 超过 512MB |
| `RMultimap` | hash<field, collection> 或 set of sets | 一对多关系，`get(k)` 返回整个集合 |
| `RRingBuffer` | list + 容量上限 | 定长最新 N 条，写入自动淘汰最旧 |
| `RTimeSeries` | 模块类型 | 指标打点，与 `stack.md` 里的 TS 一致 |
| `RShardedTopic` | 分片 Pub/Sub | 消息量大、需要按 key 分片广播（7.0+） |
| `RFunction` | Redis Functions | 想复用 `FUNCTION LOAD` 注册的库函数而非 `EVALSHA` |

`RKeys.delete` 与 `unlink` 的差别值得记：`DEL` 是同步释放内存，大 key 会阻塞主线程；`UNLINK` 只摘链、由后台线程回收。**批量清理大 key 时用 `unlink`**，这也是 4.x 默认更推荐的那一个。

`RBinaryStream` 解决的是单 value 上限问题：它把对象切成若干块（默认每块 64MB 级别），读的时候按块拼。它的代价是"这不是一个原子对象"——并发写同一块会互相覆盖，只适合一次写多次读的场景。

## Pitfalls

| 现象 | 原因 | 处置 |
| :-- | :-- | :-- |
| 明明设了 TTL，`get` 还返回值 | 后台任务还没扫到 | 以到期集合为准；不要依赖"秒级精确过期" |
| 换 Codec 后读不出旧数据 | 字节格式变了 | 做在线迁移，或双写过渡 |
| `LOCALCACHE` 模式下别的实例看不到新值 | 数据只落本地 | 改 `LOCALCACHE_REDIS`，或确认业务本就不需要共享 |
| 大 Map 遍历把 Redis 打满 | `HSCAN` 无节制 + 大 count | 限流、分批、错峰 |
| `remove(k,v)` 偶尔不生效 | 用成了 `fastRemove` 或本地先判断 | 走带比对的脚本版本 |
| zset 排名判定出现双发奖 | 判定在客户端 | 把判定与写入合进一个 Lua |

## Links

- [Redisson（锁与整体定位）](/docs/CS/DB/Redis/Redisson.md)
- [Connection（连接、重试、编解码、批处理）](/docs/CS/DB/Redis/redisson/Connection.md)
- [Coordination（信号量、延迟队列、执行器）](/docs/CS/DB/Redis/redisson/Coordination.md)
- [struct](/docs/CS/DB/Redis/struct/struct.md)
- [Cache](/docs/CS/DB/Redis/Cache.md)
- [memory](/docs/CS/DB/Redis/memory.md)

## References

1. [Redisson 分布式对象与集合](https://github.com/redisson/redisson/wiki/7.-Distributed-collections)
2. [Redisson Local Cached Map](https://github.com/redisson/redisson/wiki/7.-Distributed-collections#713-local-cached-map)
3. [Redis SCAN](https://redis.io/docs/latest/commands/scan/)
