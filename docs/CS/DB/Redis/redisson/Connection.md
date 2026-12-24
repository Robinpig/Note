## Introduction

> 版本基线：**Redisson 4.6.1**；服务端 Redis 8.12.2。本篇讲"一条命令怎么出去、怎么回来"：装配、连接、拓扑、重试、编解码、批处理。锁的机制见 [Redisson](/docs/CS/DB/Redis/Redisson.md)，分布式对象见 [Objects](/docs/CS/DB/Redis/redisson/Objects.md)，信号量/延迟队列/执行器见 [Coordination](/docs/CS/DB/Redis/redisson/Coordination.md)。

Redisson 的 API 看起来像在操作本地 Java 对象，但每条调用的背后是一次编码、一次槽路由、一次连接选取、可能还有若干次重试。**性能问题和"玄学超时"几乎都出在这一层**，而不是业务代码里。

所以这一篇不列 API，只讲四个决定行为的结构：连接怎么分池、拓扑怎么刷新、失败怎么退避、编码怎么选。

## Service Assembly

`Redisson.create(config)` 做的事可以用四个装配件概括：

| 装配件 | 职责 | 可替换点 |
| :-- | :-- | :-- |
| `Config` | 连接、线程池、编解码、看门狗的集中配置 | `nettyThreads`、`executor`、`nameMapper` |
| `ServiceManager` | 生命周期与 ID 生成（锁的持有者标识就来自这里） | 一般不替换 |
| `ConnectionManager` | 按形态选实现：单机 / 主从 / 哨兵 / 集群 | 由 `useXxx` 决定 |
| `CommandAsyncExecutor` | 编码、路由、发送、重试、批量的统一入口 | 自定义 `CommandMapper` 等 |

`nameMapper` 是容易被忽略的一项：默认 `NameMapper.direct()` 表示 key 原样写进 Redis，改成前缀式（`prefix:name`）就能把同一套代码部署到多个环境而互不干扰——比在每个 key 上手写前缀可靠。

## Connections

Redisson 不共用一条连接，而是按用途分成几类：

| 用途 | 为什么单独一条 | 相关配置 |
| :-- | :-- | :-- |
| 普通命令 | 请求-响应严格配对 | `connectionPoolSize`（默认 64）、`connectionMinimumIdleSize`（默认 24） |
| Pub/Sub 订阅 | 进入订阅态后只能发受限命令 | `subscriptionsPerConnection`（默认 5）、`subscriptionConnectionPoolSize` |
| 阻塞命令 | `BRPOP`/`BLPOP` 会占住连接直到超时 | 同普通池，但占用时间长 |

分池的直接收益是**不会因为一个阻塞命令把整条连接堵住**，这也是它相对 Lettuce 单连接模型的主要优势。代价是连接数：64 个命令连接 + 订阅连接，在几百个应用实例的规模下会显著抬高 Redis 的 `connected_clients`。

订阅侧的两个默认值值得记：`subscriptionsPerConnection = 5`，即一条订阅连接最多挂 5 个频道，第 6 个锁名的订阅就要另开连接；`subscriptionConnectionPoolSize` 决定上限。锁数量上去之后 `SUBSCRIBE` 超时并提示调整这两个参数，就是这条链路的容量到了。

## Topology

四种部署形态对应四个 `ConnectionManager`，行为差异集中在"拓扑变化怎么被发现"：

| 形态 | 拓扑来源 | 变化发现 |
| :-- | :-- | :-- |
| 单机 | 配置里的地址 | 不需要 |
| 主从 / 哨兵 | 哨兵推送或配置的从库列表 | 事件驱动（哨兵） |
| 集群 | `CLUSTER NODES` | 定时扫描，`scanInterval` 默认 5000ms |

集群的 5 秒扫描意味着：主从切换后最多 5 秒内客户端还在往旧节点发命令。这期间的请求靠 `MOVED` / `ASK` 重定向兜住——客户端收到重定向会更新本地槽表并重发，所以**表现为延迟毛刺而不是错误**。如果看到持续的 `MOVED` 循环，那是槽表打架，通常是集群本身没收敛。

DNS 变化由专门的监视器处理（`DNSMonitor` 与几种 `AddressResolverGroupFactory`）：容器环境里 Redis 地址是域名且 IP 会变，静态解析会在重建 Pod 后连不上，这类问题的典型现象是"运行几天后突然连不上，重启应用就好"。

## Command Path

![一次命令在 Redisson 里的路径](../img/redisson-command-path.svg)

图读法：从左到右是编码、路由、选连接、发送；失败走下方的重试回路，按退避策略等待后再来一遍；成功则沿右侧回到解码。底部三行是决定"慢"和"重试风暴"长什么样的一组默认值。

编码只做一次，之后整条链路复用的是编码后的字节。路由只对集群有意义（`calcSlot` 用 CRC16 算槽），单机与主从直接选主节点。重试是**按命令粒度**的，不是按调用粒度：一个批处理里某条命令失败只重试那一条。

## Retry

| 参数 | 默认 | 作用 |
| :-- | :-- | :-- |
| `timeout` | 3000ms | 单次命令的响应超时 |
| `retryAttempts` | 4 | 失败后的重试次数 |
| `retryDelay` | `EqualJitterDelay(1000ms, 2000ms)` | 4.x 默认的抖动退避 |
| `retryInterval` | 1500ms | 一旦调用 `setRetryInterval`，退避退化成等间隔 `ConstantDelay` |

两个默认值组合起来的语义是：一次失败后等 1~2 秒之间的随机时间再试，最多 4 次。抖动的作用是避免大量客户端在同一个瞬间重试，把一次抖动放大成雪崩。

`retryInterval` 与 `retryDelay` 互斥：设置前者会把后者替换成固定间隔。老代码里常见 `setRetryInterval(1500)`，在 4.x 里等于主动关掉了抖动，集群抖动场景下更容易出现重试同步。

关于重试必须记住一条：**客户端超时不等于服务端没执行**。命令已经写进去了、回包在路上丢了，重试会再执行一次。所以 Redisson 内部对非幂等的脚本用 `syncedEvalNoRetry`（不重试），用户自己写 Lua 时也要判断能否重试。

## Codec

编码器决定"存进去的字节长什么样"，也决定运维能不能看懂数据：

| Codec | 适用 | 代价 |
| :-- | :-- | :-- |
| `Kryo5Codec` | 体积小、速度快，类结构变化敏感 | 版本升级后旧数据可能读不出 |
| `JsonJacksonCodec` / `JsonJackson3Codec` | 可读、跨语言 | 体积大、需处理多态类型 |
| `ForyCodec` | 新一代高性能序列化 | 兼容性要求同 Kryo |
| `SerializationCodec` | JDK 原生序列化 | 体积与安全都不理想，仅兼容历史数据 |
| `LZ4Codec` | 包裹型，给其他 Codec 加压缩 | 大 value 才有收益，小 value 反而变慢 |
| `CompositeCodec` | **key 用一种、value 用另一种** | 需要显式构造两个 Codec |

`CompositeCodec` 是生产上最实用的组合：key 用 `StringCodec`、value 用 JSON。这样 `SCAN`/`KEYS` 出来的 key 可读，`MEMORY USAGE`、大 key 排查、人工 `GET` 都能直接用；而 value 保持结构化。

`CodecProvider` 则解决"不同对象不同 Codec"的问题：按类名或注解选择，不用给每个对象单独传 Codec。

## Batch and Transaction

`RBatch` 的四种执行模式，差别在于"哪一层保证原子"：

| 模式 | 命令怎么发 | 原子性 |
| :-- | :-- | :-- |
| `IN_MEMORY`（默认） | 客户端排队后流水发送，不同节点并行 | 无 |
| `IN_MEMORY_ATOMIC` | 同上，但每个节点的命令首尾加 `MULTI` / `EXEC` | 节点内原子 |
| `REDIS_READ_ATOMIC` | 排队到齐后统一发，只读优化 | 节点内原子 |
| `REDIS_WRITE_ATOMIC` | 同上，写优化 | 节点内原子 |

原子档的实现是在每个节点的命令列表首部插 `MULTI`、尾部插 `EXEC`；跨节点仍然是多个独立事务，**没有一个全局事务**。这一点经常被误解成"批量 = 原子"，实际只有同槽（同节点）的命令才在同一个 `MULTI` 里。

同一段逻辑还提供两个省流量的开关：

- `skipResult(true)`：首尾包 `CLIENT REPLY OFF` / `CLIENT REPLY ON`，服务端不回包，适合"只写不读"的批量导入
- `syncSlaves(n, timeout)`：在 `EXEC` 之后追加 `WAIT`（或 `WAITAOF`），等 n 个副本确认

`RTransaction` 走的是 `IN_MEMORY_ATOMIC`，并且默认按可用从库数设置 `syncSlaves`。也就是说 Redisson 的事务是"客户端排队 + 节点内 MULTI/EXEC + 可选复制确认"，与原生 `MULTI`/`EXEC` 的语义一致：**命令按顺序执行、出错不回滚**（Redis 事务没有回滚）。真正的回滚要靠业务补偿或 `WATCH` 乐观锁。

## Pitfalls

| 现象 | 原因 | 处置 |
| :-- | :-- | :-- |
| 间歇性 `RedisTimeoutException` 但服务端无慢查询 | 网络抖动 + 重试等待被算进调用耗时 | 单次超时不是总耗时：总预算约 `timeout × (retryAttempts + 1)` 加退避 |
| 写入重复 | 客户端超时后重试，服务端其实已执行 | 关键写操作幂等；或用带闩锁的脚本 |
| `crossslot` 报错 | 批量/事务跨槽 | 用 `{hashtag}` 保证同槽，或拆成多个批 |
| 连接数暴涨 | 池配置过大、或订阅频道过多 | 核算 `connectionPoolSize × 实例数` 与订阅频道数 |
| 运行几天后连不上 | DNS 缓存了旧 IP | 用 DNS 监视器；或改用固定地址 |
| 大量 `MOVED` | 集群槽表未收敛 | 查集群状态，别在客户端加重试次数 |

## Links

- [Redisson（锁与整体定位）](/docs/CS/DB/Redis/Redisson.md)
- [Objects（分布式对象与本地缓存）](/docs/CS/DB/Redis/redisson/Objects.md)
- [Coordination（信号量、延迟队列、执行器）](/docs/CS/DB/Redis/redisson/Coordination.md)
- [Lua](/docs/CS/DB/Redis/Lua.md)
- [cluster](/docs/CS/DB/Redis/cluster.md)
- [protocol](/docs/CS/DB/Redis/protocol.md)

## References

1. [Redisson 配置文档](https://github.com/redisson/redisson/wiki/2.-Configuration)
2. [redisson/redisson](https://github.com/redisson/redisson)
3. [Redis WAITAOF](https://redis.io/docs/latest/commands/waitaof/)
