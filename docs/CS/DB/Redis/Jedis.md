## Introduction

> 版本基线：**Jedis 7.5.2**（实读 `jedis-7.5.2-sources.jar`）；服务端 Redis 8.12.2。选型对比见 [三客户端选型对照](/docs/CS/DB/Redis/Clients.md)，另两个客户端见 [Lettuce](/docs/CS/DB/Redis/Lettuce.md)、[Redisson](/docs/CS/DB/Redis/Redisson.md)。

Jedis 的定位从来没变：**一个连接，一条命令，一次往返**。它不隐藏网络，也不替你重试；连接要么从池里借，要么自己持有。正因为不隐藏，行为最好预测——出问题时能准确说出哪一步失败、哪条连接被销毁。

7.x 相比 4.x 有三处结构性变化，理解了它们后面就顺了：

| 变化 | 具体表现 | 影响 |
| :-- | :-- | :-- |
| 门面换代 | `RedisClient` / `RedisClusterClient` / `RedisSentinelClient` 走 builder，`JedisPool` 系标记 `@Deprecated` | 新代码别再用 `JedisPool` + `JedisPoolConfig` |
| 命令元数据代码生成 | `CommandObjects`、`PipeliningBase` 各五千余行，由 Redis 命令表生成 | key 位置与 flags 与 Redis 版本绑定 |
| 协议可切 | 默认仍是 RESP2，显式 `protocol(RESP3)` 才 `HELLO 3` | 回包类型会变，解析器要跟着换 |

![Jedis 连接生命周期与集群重试](/docs/CS/DB/Redis/img/jedis-connection-lifecycle.svg)

图读法：上半是连接从借出到归还的五步，任何一步 IO 失败都会把它推向销毁；下半是集群执行器的尝试循环，三类失败各有处置；最底部是两个必须记住的默认超时。这张图是全册的索引——每一段细节都在下面某一篇里展开。

## API Shape

| 类型 | 持有物 | 线程安全 | 说明 |
| :-- | :-- | :-- | :-- |
| `Connection` | 一个 socket + 读写流 | 否 | 底层连接，管道与事务都建在它上面 |
| `Jedis` | 一个 `Connection` | 否 | 单连接 + 全量命令接口 |
| `UnifiedJedis` | 一个 `CommandExecutor` | 是 | 统一门面，单机/集群只差 executor |
| `RedisClient` | 池 + 单机 executor | 是 | 7.x 推荐入口，builder 配置 |
| `JedisPooled` | 池 + 单机 executor | 是 | 4.x 起的老入口，仍然可用 |
| `JedisCluster` | 槽缓存 + 集群 executor | 是 | 集群形态 |

`Jedis` 这一个类直接实现了几十个命令接口（`JedisCommands`、`ServerCommands`、`DatabaseCommands`……），体积巨大但不含状态机。真正的分派在两个 `CommandExecutor` 实现里：单机按需借连接，集群按 key 算槽再选节点。

判断用哪个只需一问：**能不能保证同一时刻只有一个线程用这个对象**。不能，就必须借还。

## Mental Model

三句话概括全册，也是后面四篇的分界线：

| 事实 | 推论 | 详见 |
| :-- | :-- | :-- |
| 建连即"跑完一整条初始化命令链"，且其中一批只写不等回执 | 认证/TLS 配错在借连接时就暴露；初始化失败不会留下半成品连接 | [Connection](/docs/CS/DB/Redis/jedis/Connection.md) |
| 读写失败会把连接标 `broken`，且**不可恢复** | 一次读超时的代价是"这条连接没了"，不是"这次慢了" | [Connection](/docs/CS/DB/Redis/jedis/Connection.md) |
| 池就是 commons-pool2，Jedis 只做异常翻译 | 所有池的默认值（8 / -1 / 0）都是别人的默认值，不是 Jedis 的选择 | [Pool](/docs/CS/DB/Redis/jedis/Pool.md) |
| 集群路由是 16384 个数组下标 + 一把重建锁 | 拓扑抖动时线程堆在锁上，而不是一起去问集群 | [Cluster](/docs/CS/DB/Redis/jedis/Cluster.md) |
| 命令元数据由代码生成，flags 决定路由 | "配了读副本却不生效"只有一个原因：缺 `READONLY` 或命令非只读 | [Commands](/docs/CS/DB/Redis/jedis/Commands.md) |

两个 2000 毫秒值得单独记住：`connectionTimeout = 2000`（TCP 建连含 TLS）、`socketTimeout = 2000`（等回复），都来自 `Protocol.DEFAULT_TIMEOUT`。但在 7.x 里阻塞命令不再靠人工名单——`CommandArguments.isBlocking()` 查生成的 `BLOCKING` flag，命中就临时把 socket 超时设成无限。上一代文档里"阻塞命令必须单独配一条连接把超时设 0"的说法因此已经过时。

## The Four Defaults That Bite

`ConnectionPoolConfig` 把 commons-pool2 的四处默认值改了（`testWhileIdle` / `timeBetweenEvictionRuns` / `minEvictableIdleTime` / `numTestsPerEvictionRun`），但下面四个没改：

| 参数 | 默认 | 后果 |
| :-- | :-- | :-- |
| `maxTotal` | 8 | 并发超过 8 开始排队 |
| `maxIdle` | 8 | 空闲连接不超过 8 |
| `minIdle` | 0 | **空闲时缩到 0**，突发流量要重建连接 |
| `maxWait` | -1 | 借不到就**无限期阻塞**，且不会抛"借不到" |

`maxWait = -1` 最容易出事：池满时请求线程一直挂着，既不报错也不超时，表现是"接口卡住、CPU 不高、堆栈停在 `borrowObject`"。另外别忘了 `testOnBorrow` 默认 false——**借出时不验证**，验证挪到了后台的 `testWhileIdle`。默认值来源、借还回调、耗尽排查见 [Pool](/docs/CS/DB/Redis/jedis/Pool.md)。

## Sub-guides

| 分册 | 主要问题 |
| :-- | :-- |
| [Connection](/docs/CS/DB/Redis/jedis/Connection.md) | 建连时到底发了哪几条命令？两个超时怎么分工？`broken` 为什么是一扇单向门？ |
| [Pool](/docs/CS/DB/Redis/jedis/Pool.md) | 默认值从哪来？借还时发生什么？池耗尽的五种原因怎么区分？ |
| [Cluster](/docs/CS/DB/Redis/jedis/Cluster.md) | 槽缓存怎么组织？`MOVED`/`ASK`/连接异常分别怎么处置？跨槽边界在哪？ |
| [Commands](/docs/CS/DB/Redis/jedis/Commands.md) | 代码生成的命令元数据有哪些？flags 如何决定只读与阻塞？模块命令覆盖到什么程度？ |

管道与事务没有单独成册，因为它们都建在 `Connection` 上、语义差异集中在一处，放在 [Connection](/docs/CS/DB/Redis/jedis/Connection.md) 的配套小节里最省跨页跳转；RESP3 回包类型与客户端缓存（`csc` 包，仍标 `@Experimental`）见 [protocol](/docs/CS/DB/Redis/protocol.md)。

## Choosing

| 场景 | 建议 |
| :-- | :-- |
| 命令式、请求-响应、并发中等 | Jedis 够用，延迟最可预测 |
| 超高并发、想少开连接 | [Lettuce](/docs/CS/DB/Redis/Lettuce.md)，单连接多路复用 |
| 需要锁、信号量、限流器 | [Redisson](/docs/CS/DB/Redis/Redisson.md) |
| 已在 Spring Boot 2+ 默认栈上 | 默认就是 Lettuce，换 Jedis 要显式排除 |
| 要精确控制每条命令的超时与连接 | Jedis 更透明 |

逐项对照在 [三客户端选型对照](/docs/CS/DB/Redis/Clients.md)。

## Links

- [Connection（建连初始化与 broken）](/docs/CS/DB/Redis/jedis/Connection.md)
- [Pool（默认值、借还与耗尽）](/docs/CS/DB/Redis/jedis/Pool.md)
- [Cluster（槽缓存与重定向）](/docs/CS/DB/Redis/jedis/Cluster.md)
- [Commands（生成式元数据与 flags）](/docs/CS/DB/Redis/jedis/Commands.md)
- [三客户端选型对照](/docs/CS/DB/Redis/Clients.md)
- [Lettuce](/docs/CS/DB/Redis/Lettuce.md)

## References

1. [redis/jedis](https://github.com/redis/jedis)
2. [Jedis 文档](https://redis.github.io/jedis/)
3. [commons-pool2 GenericObjectPoolConfig](https://commons.apache.org/proper/commons-pool/apidocs/org/apache/commons/pool2/impl/GenericObjectPoolConfig.html)
