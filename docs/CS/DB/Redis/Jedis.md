## Introduction

> 版本基线：**Jedis 7.5.2**（实读 `jedis-7.5.2-sources.jar`）；服务端 Redis 8.12.2。选型对比见 [三客户端选型对照](/docs/CS/DB/Redis/Clients.md)，另两个客户端见 [Lettuce](/docs/CS/DB/Redis/Lettuce.md)、[Redisson](/docs/CS/DB/Redis/Redisson.md)。

Jedis 的定位从来没变：**一个连接，一条命令，一次往返**。它不隐藏网络，也不替你重试；连接要么从池里借，要么自己持有。正因为不隐藏，行为最好预测——出问题时能准确说出哪一步失败、哪条连接被销毁。

7.x 相比 4.x 有三处结构性变化，理解了它们后面就顺了：

| 变化 | 具体表现 | 影响 |
| :-- | :-- | :-- |
| 门面换代 | `RedisClient` / `RedisClusterClient` / `RedisSentinelClient` 走 builder，`JedisPool` 系标记 `@Deprecated` | 新代码别再用 `JedisPool` + `JedisPoolConfig` |
| 命令元数据代码生成 | `CommandObjects`、`PipeliningBase` 各五千余行，由 Redis 命令表生成 | key 位置与 flags 与 Redis 版本绑定 |
| 协议可切 | 默认仍是 RESP2，显式 `protocol(RESP3)` 才 `HELLO 3` | 回包类型会变，解析器要跟着换 |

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

## Connection and Command Path

![Jedis 连接生命周期与集群重试](img/jedis-connection-lifecycle.svg)

图读法：上半是连接从借出到归还的五步，任何一步 IO 失败都会把它推向销毁；下半是集群执行器的尝试循环，三类失败各有处置；最底部是两个必须记住的默认超时。

`Connection.sendCommand(CommandArguments)` 最终落到 `Protocol.sendCommand(outputStream, args)`：按 RESP 编码写进 `BufferedOutputStream`，**此时并没有 flush**。每条同步命令读完参数后自己 `flush()`，然后读**一条**回包。Jedis 做不了自动流水线，根因就在这里——它没有"攒一批再发"的位置。

`Connection.close()` 是归还逻辑的落点：属于池（`memberOf != null`）时按 `broken` 标记决定 `returnResource` 还是 `returnBrokenResource`，不属于池就直接断开。`forceDisconnect()` 有一处值得学的顺序：**先 `setBroken()` 再关 socket**，否则并发 close 会把一条已关闭的连接当成健康连接归还进池。

`broken` 一旦置位不可恢复。读超时、协议解析异常、写失败都会置位，所以"一次超时"的代价不是"这次慢了"，而是"这条连接没了"。

## Pool

`ConnectionPool` 继承 `Pool`，`Pool` 直接继承 commons-pool2 的 `GenericObjectPool`——池的行为完全由 commons-pool2 决定，Jedis 只包了一层异常翻译。

所以默认值不是 Jedis 定的：

| 参数 | 默认 | 后果 |
| :-- | :-- | :-- |
| `maxTotal` | 8 | 并发超过 8 开始排队 |
| `maxIdle` | 8 | 空闲连接不超过 8 |
| `minIdle` | 0 | **空闲时缩到 0**，突发流量要重建连接 |
| `maxWait` | -1 | 借不到就**无限期阻塞**，没有超时 |
| `testOnBorrow` / `testOnReturn` | false | 拿到的不一定是活的 |

`ConnectionPoolConfig` 在这个基础上补了四项，让空闲连接能被主动清理：

| 配置 | 值 | 作用 |
| :-- | :-- | :-- |
| `testWhileIdle` | true | 空闲检测时 `PING`，死连接不会一直躺着 |
| `timeBetweenEvictionRuns` | 30s | 检测周期 |
| `minEvictableIdleTime` | 60s | 空闲多久可被回收 |
| `numTestsPerEvictionRun` | -1 | 每轮检测全部空闲连接 |

`maxWait = -1` 最容易出事：池被占满时请求线程一直挂着，既不报错也不超时，表现是"接口卡住、CPU 不高、堆栈停在 `borrowObject`"。要么设正数换一个明确的异常，要么把池开够大并配 `minIdle`。

`minIdle = 0` 与"连接销毁"叠加就是典型锯齿：一波超时销毁若干连接 → 池缩到 0 → 下一波全部新建 → 握手开销推高延迟 → 更容易超时。

## Warm-up

池在构造时**不创建任何连接**，`maxTotal`、`minIdle` 都只是数字。第一次 `borrow` 发现池空才建连。所以冷启动后的一小段时间里，每个新并发都要付一次建连成本。

```java
RedisClient client = RedisClient.builder().host("localhost").port(6379).build();
// 按 minIdle 预热：并发借出再归还，池里即留下 minIdle 条可用连接
```

建连成本不只是 TCP 三次握手：开了 `requirepass` / ACL / TLS 还要走 `AUTH`、`HELLO` 与 TLS 握手往返。预热同时验证了三件事——Redis 可达、认证正确、TLS 参数没问题，比等第一笔业务请求时才发现要好。

## Timeouts

| 超时 | 默认 | 管什么 |
| :-- | :-- | :-- |
| `connectionTimeout` | 2000ms | TCP 建连（含 TLS 握手） |
| `socketTimeout` | 2000ms | 命令发出后等回复 |

两个 2000 都来自 `Protocol.DEFAULT_TIMEOUT`，`DefaultJedisClientConfig` 直接引用。这对普通命令偏保守，对**阻塞命令是致命的**：`BLPOP`/`BRPOP`/`SUBSCRIBE` 的正常等待本就超过 2 秒，于是每条阻塞命令都会在 2 秒时抛 `JedisSocketTimeoutException`，并把连接判为损坏。

正确做法是给阻塞用途单独一条连接（或单独一个池），`socketTimeout` 设 0（不限）或大于最大阻塞时长。反过来，**`socketTimeout` 设 0 对普通命令是最危险的配置**：Redis 卡住（大 key 删除、AOF fsync 抖动、主线程被脚本占住）时调用线程永久挂住，线程池很快耗尽，而 Redis 侧看不出异常连接增长。

超时按命令的**最坏执行时间**定，不是平均时间：`DEL` 一个大 hash、`SMEMBERS` 一个大 set、`ZRANGE` 取大区间，都可能从毫秒跳到秒。

## Pipeline

`Pipeline` 不是新连接，而是在已有 `Connection` 上换一种发送方式：

| 阶段 | 行为 |
| :-- | :-- |
| 追加命令 | 编码后直接写进输出流，**不 flush**，返回一个 `Response` 占位 |
| `sync()` | 一次 `connection.getMany(n)`，flush 后按序读回 n 条，逐条回填 `Response` |
| `syncAndReturnAll()` | 同上但多做类型转换，能用 `sync()` 就别用它 |

7.x 有个细节：`Pipeline` 构造时会按连接协议重建 `CommandObjects`。原因是 RESP3 下 `HGETALL`、`CONFIG GET` 的回包从扁平数组变成 map，解析器必须知道按哪种模式读。**同一个 `Pipeline` 不能跨协议混用**。

管道的收益是省往返，代价是错误定位变难：一条失败，前面已执行的不会回滚，异常要到 `Response.get()` 才抛。

## Transaction

`Transaction` 是在一个连接上手工发 `MULTI`，后续命令排队，最后 `EXEC`。源码级要点：

- `new Transaction(connection, doMulti)` 的 `doMulti=false` 用于**手动**控制 `WATCH`/`UNWATCH`/`MULTI` 时机；默认 `true` 会在第一条命令前自动 `MULTI`
- `EXEC` 前任何一条命令入队失败，服务端以 `EXECABORT` 丢弃整个事务，`exec()` 里显式处理了这种情况
- 没有 `MULTI` 就调 `exec()` 或 `discard()` 抛 `IllegalStateException`——这是客户端侧保护，不是服务端错误
- 事务**没有回滚**：`EXEC` 之后某条运行期报错，其余照常生效

所以 Jedis 的事务只解决"命令之间不被插入"，不解决"要么全成功"。要后者只能靠 `WATCH` 乐观锁重试，或写成一段 Lua。

## Cluster

`JedisCluster` 继承 `UnifiedJedis`，把单机 executor 换成集群 executor：维护一张"槽 → 连接池"的缓存，命令先算槽再选池。所以集群侧的总连接上限是 **`maxTotal × 主节点数`**，估算 Redis 连接数时常被漏算。

重试机器是这一层最值得读的部分：

| 失败类型 | 处置 | 是否刷新槽缓存 |
| :-- | :-- | :-- |
| `MOVED` | 记下目标节点，下一轮直接连过去 | 是，`renewSlotCache` |
| `ASK` | 先对目标节点发 `ASKING`，再重发原命令 | 否，只影响迁移中的这一条 |
| 连接异常 | 计一次连续失败，退避后重试 | 视失败次数而定 |
| 次数用尽 | 抛 `JedisClusterOperationException` | —— |

默认 `maxAttempts = 5`，另有 `maxTotalRetriesDuration` 兜总时长，超时抛 "Cluster retry deadline exceeded"。退避时长按剩余预算除以尝试次数的平方递减（`millisLeft / attemptsLeft²`）——这是"剩下的时间不多了，快点试完"，不是标准指数退避。

实践含义：**看到"次数用尽"不要调大 `maxAttempts`**。5 次重定向说明槽表在持续变化，那是集群在抖动或迁移，客户端重试只会把失败时间拉长。

集群下还有一个绕不开的约束：跨槽的 `MGET`/`MSET`/Lua 会被拆开或直接报错，`{hashtag}` 是唯一可靠的同槽手段。

## Sentinel

哨兵的职责只有一件：问出当前主节点地址，再照常用那个主节点的池。切换时会重建池，**切换窗口内的在途命令失败**。

它不做读写分离，也不缓存拓扑以外的信息；要读副本只能按 `SENTINEL replicas` 的结果自己再建池。

## RESP3 and Client-side Cache

Jedis 默认走 **RESP2**，要 `protocol(RESP3)`（或 URI 带协议标识）才 `HELLO 3`。切换后回包出现 map/set/double 等新类型，这是 `CommandObjects` 与 `Pipeline` 必须按协议重建的原因。

客户端缓存（`CLIENT TRACKING`）在 7.x 已可用，但整包标了 `@Experimental`：

| 部件 | 作用 |
| :-- | :-- |
| `csc/Cache` | 本地缓存抽象，`DefaultCache` 带 LRU 淘汰 |
| `csc/CacheConnection` | 承载 tracking 的连接，失效通知从这里进来 |
| `csc/CacheConfig` | 容量、淘汰策略、是否跟踪全部 key |

它解决"热点 key 每次回源"，代价与 Redisson 的本地缓存一样：**失效通知到达前会读到旧值**。标 `@Experimental` 意味着 API 还可能变。

## Code-generated Command Metadata

7.x 把命令定义从手写搬到了代码生成：

| 生成物 | 规模 | 内容 |
| :-- | :-- | :-- |
| `CommandObjects` | 5000+ 行 | 每个命令的参数构造与 key 位置 |
| `PipeliningBase` | 5000+ 行 | 每个命令的管道版本 |
| `ClusterCommandArguments` | —— | 集群场景下的 key 计算 |
| `CommandFlagsRegistry` | 接口 | 命令 flags（`READONLY`/`WRITE`/`FAST`…）映射 |

`CommandFlagsRegistry` 是关键：它把 Redis 自己的命令 flags 搬进客户端，"这条命令能不能发副本"变成一次查表。这也解释了 7.x 追新命令的节奏为什么能跟上 Redis 本身——命令表更新后重新生成即可。

对使用者的影响是隐性的但真实：升级大版本时**命令的 key 位置与 flags 可能变**，依赖这些元数据的自定义 executor 会受影响。

## Troubleshooting: Could not get a resource from the pool

![连接池的借还路径与三个超时环节](img/jedis-pool.svg)

图读法：上面是"借出 → 独占 → 归还"的完整路径；左边池里真正被管理的是 idle 队列与活跃计数；右边三个超时分别管建连、等回复、等连接；下面把"池耗尽"拆成五类原因与区分它们的证据。

```text
redis.clients.jedis.exceptions.JedisConnectionException:
  Could not get a resource from the pool
  Caused by: java.util.NoSuchElementException: Timeout waiting for idle object
```

这条异常只说一句：**在 `maxWait` 内没借到连接**。它不是 Redis 报的错，是池报的错，排查方向在池和调用方：

| 方向 | 现象 | 处置 |
| :-- | :-- | :-- |
| 连接泄漏 | 占用持续爬升不回落，重启恢复 | 检查每次 `borrow` 是否都在 try-with-resources 里，管道/事务异常路径是否也 `close()` |
| 池太小 | 占用长期贴 `maxTotal`，等待随 QPS 上升 | 先算"并发 × 单命令耗时"再调 `maxTotal` |
| 慢命令占连接 | 少数连接长时间不归还 | 找大 key / 慢查询，见 [monitoring](/docs/CS/DB/Redis/monitoring.md) |
| 网络与 DNS | 建连阶段就慢，或解析抖动 | 用 IP 直连排除 DNS；检查静默断连（靠 `testWhileIdle`） |
| 认证/TLS 配错 | 每次建连都失败，池里始终没连接 | 看 cause 链底部的 `NOAUTH` / `WRONGPASS` / `SSLHandshakeException` |

`CLIENT LIST` 是这条链路最有效的证据：`age`、`idle`、`cmd` 三列就能区分"连接被业务长期占着"和"连接空闲却借不出去"。更多诊断手段见 [monitoring](/docs/CS/DB/Redis/monitoring.md)。

## Choosing

| 场景 | 建议 |
| :-- | :-- |
| 命令式、请求-响应、并发中等 | Jedis 够用，延迟最可预测 |
| 超高并发、想少开连接 | [Lettuce](/docs/CS/DB/Redis/Lettuce.md)，单连接多路复用 |
| 需要锁、信号量、限流器 | [Redisson](/docs/CS/DB/Redis/Redisson.md) |
| 已在 Spring Boot 2+ 默认栈上 | 默认就是 Lettuce，换 Jedis 要显式排除 |
| 要精确控制每条命令的超时与连接 | Jedis 更透明 |

三条的逐项对照在 [三客户端选型对照](/docs/CS/DB/Redis/Clients.md)。

## Links

- [三客户端选型对照](/docs/CS/DB/Redis/Clients.md)
- [Lettuce](/docs/CS/DB/Redis/Lettuce.md)
- [Redisson](/docs/CS/DB/Redis/Redisson.md)
- [protocol（RESP2/RESP3 与命令编码）](/docs/CS/DB/Redis/protocol.md)
- [cluster（槽、重定向与迁移）](/docs/CS/DB/Redis/cluster.md)
- [monitoring（CLIENT LIST 与慢查询排查）](/docs/CS/DB/Redis/monitoring.md)

## References

1. [redis/jedis](https://github.com/redis/jedis)
2. [Jedis 文档](https://redis.github.io/jedis/)
3. [commons-pool2 GenericObjectPoolConfig](https://commons.apache.org/proper/commons-pool/apidocs/org/apache/commons/pool2/impl/GenericObjectPoolConfig.html)
