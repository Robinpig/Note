## Introduction

> 版本基线：**Lettuce 6.8.2**（实读 `lettuce-core-6.8.2.RELEASE-sources.jar`）；服务端 Redis 8.12.2。选型对比见 [三客户端选型对照](/docs/CS/DB/Redis/Clients.md)，另两个客户端见 [Jedis](/docs/CS/DB/Redis/Jedis.md)、[Redisson](/docs/CS/DB/Redis/Redisson.md)。

Lettuce 是基于 **Netty 的可伸缩 Redis 客户端**（Spring Boot 2.x 起的默认客户端）。它与 Jedis 的关键差异只有一句：**连接线程安全且天生异步**。

这句话改变了整个并发模型。Jedis 里并发度受限于池大小，每条命令独占一条连接；Lettuce 里一条连接就是一个 Netty Channel，多个线程的命令编码进同一条 TCP 流，回包按顺序回来后分发给各自的 Future。于是"几百 QPS 只用一条连接"成立，也才有"一条连接上同时挂几千条在途命令"。

代价前移到别处：**队头阻塞、命令队列无界、超时语义不直观**——线上问题几乎都落在这三件事上。

![池化独占与单连接多路复用的对比](img/lettuce-multiplex.svg)

图读法：左边是 Jedis 的模型——并发度等于池大小，连接数随并发线性增长，但一条命令独占一条连接、互不干扰；右边把并发压进一条 TCP 流，连接极少，代价从"连接数"转移到"队列与队头阻塞"。中间那行是实践结论：普通命令、阻塞命令、Pub/Sub 要分连接。

三个与 Jedis 相反的默认值，先记住：

| 项 | Lettuce 6.8.2 | Jedis 7.5.2 |
| :-- | :-- | :-- |
| 协议 | **RESP3**（`ProtocolVersion.newestSupported()`） | RESP2，需显式开启 |
| 命令超时 | **60s**（`RedisURI.DEFAULT_TIMEOUT`） | 2s（`Protocol.DEFAULT_TIMEOUT`） |
| 超时实现 | 客户端定时器（无 socket SO_TIMEOUT） | socket 读超时 |

## Netty Pipeline

![Lettuce 命令在 Netty 事件循环里的路径](img/lettuce-command-path.svg)

图读法：上排是写方向——命令经编码器变成字节、写进 Channel、由 IO 线程刷到 socket；下排是读方向——回包按**命令队列的发出顺序**取出、解码，push 帧另行分流；底部两段说明超时与断连为什么不能用同一种处置。

一次调用的完整路径：

1. 业务线程调 `conn.sync().get("k")`，命令被 `CommandArgs` 编码成 RESP 字节；
2. `RedisChannelWriter` 链把它写进 Channel；默认立即写，除非关了 `autoFlushCommands`
3. 回包到达，`CommandHandler` 从队列里 `poll` 出**最早发出、尚未完成**的那条命令，把结果交给它
4. `sync()` 的动态代理在这一步被唤醒，`async()`/`reactive()` 各自往下游发信号

顺序是这套设计的命门：**回包不带命令标识**，只能按发出顺序配对。所以任何"跳过一条回包"的行为都会让后续全部错配。这也解释了下面超时为什么不能关连接。

三个实现细节值得记：

- `CommandHandler` 里的队列默认是 `HashIndexedQueue`（`useHashIndexedQueue = true`），为的是能 O(1) 移除已取消的命令；换成普通 `ArrayDeque` 时取消是 O(n)
- RESP3 的 push 帧（客户端缓存失效、Pub/Sub）在解码前先判断帧类型，走 `PushOutput` 转给 `PushListener`，不占用命令队列
- 队列长度检查在写入侧：超过 `requestQueueSize` 直接抛"Commands are not accepted until the stack size drops"，这是唯一能防住队列无限增长的闸门

## Three Calling Methods

| API | 等待方式 | 适合 |
| :-- | :-- | :-- |
| `sync()` | 动态代理，阻塞在 future 上（`awaitOrCancel`） | 命令式代码、迁移成本最低 |
| `async()` | 立即返回 `RedisFuture` | 自行编排并发 |
| `reactive()` | `Mono`/`Flux` | WebFlux 栈 |

三套 API **共享同一条连接**：`sync()` 不是另开线程，而是对 async 方法的动态代理，内部 `Futures.awaitOrCancel(command, timeout, unit)`。所以混用不会多开连接，也意味着三种调用方式共享同一条命令队列的深度。

`RedisFuture` 有一个必须记住的特性：**超时后命令不会从连接上撤销**。Redis 可能已经收到并执行了它，客户端只是丢弃迟到的回复。这与"取消"有本质区别——写命令超时后仍然可能生效，重试就有重复写的风险。

## Timeout

Lettuce 不用 socket 的 `SO_TIMEOUT`，而是在**写命令时**挂一个定时任务（`CommandExpiryWriter`）：

| 项 | 默认 | 说明 |
| :-- | :-- | :-- |
| 命令超时 | 60s | 来自 `RedisURI.DEFAULT_TIMEOUT` |
| 连接超时 | 10s | `SocketOptions.DEFAULT_CONNECT_TIMEOUT` |
| 超时来源 | `TimeoutOptions.enabled()`（跟随连接超时） | 可改固定值，或按命令动态取 |

到点后只做一件事：`completeExceptionally(RedisCommandTimeoutException)`。**连接不关、命令仍在队列里**，等那条迟到的回包到达时按位置消费掉——这是保证后续命令不错配的关键。

代价随之而来：超时的那条命令会一直占着队列头，同连接上排在它后面的命令只能陪着等。"一次超时导致同连接所有请求变慢"就是这个机制的直接结果。所以长耗时命令（`KEYS`、大 `SMEMBERS`、大 key `DEL`）要么拆小，要么走独立连接。

## Connection and Reconnect

| 配置 | 默认 | 含义 |
| :-- | :-- | :-- |
| `autoReconnect` | true | 断线自动重建连接 |
| `disconnectedBehavior` | `DEFAULT` | 自动重连开着时**接受**命令（排队），关着时拒绝 |
| `requestQueueSize` | `Integer.MAX_VALUE` | 在途命令上限，**默认无界** |
| `pingBeforeActivateConnection` | true | 连接激活前 `PING`，避免拿到半死连接 |
| `replayFilter` | 拒绝一切 | 重连后**不重放**命令，语义是 at-most-once |

`disconnectedBehavior` 的 `DEFAULT` 是个容易误判的默认：Redis 重启窗口里的请求会**积压**，重连成功后一次性打过去。对写操作要么评估幂等性，要么改成 `REJECT_COMMANDS` 让失败快速暴露。

`requestQueueSize` 无界是更隐蔽的坑：上游 QPS 远超 Redis 处理能力时，队列一直长、内存涨、延迟涨，最终不是抛超时而是 OOM。**生产上应该显式设一个上限**，把它变成一个可观测的拒绝。

`replayFilter` 默认拒绝，意味着"断连瞬间在途的命令直接失败"。要 at-least-once 得自己配过滤器放行，并接受非幂等命令被重复执行——这与 [Redisson](/docs/CS/DB/Redis/Redisson.md) 的重试语义是同一类取舍。

## Cluster

集群模式下 Lettuce **每个节点一条连接**，按槽路由。重定向由 `ClusterDistributionChannelWriter` 处理：

| 机制 | 行为 |
| :-- | :-- |
| `ClusterCommand` | 每条命令包一层，带执行次数上限（`maxRedirects`，默认 5） |
| `MOVED` | 转发到目标节点并重建该槽的路由 |
| `ASK` | 先向目标节点发 `ASKING`，再发原命令；只对这一次生效 |
| 批量写 | 先按 `SlotIntent` 分区，再按节点分发送 |
| 超过上限 | 命令以重定向异常结束，不再重试 |

拓扑刷新的默认值是这一层最大的陷阱：

| 刷新方式 | 默认 | 不配的后果 |
| :-- | :-- | :-- |
| 周期刷新 | **关闭**（周期 60s 但需显式启用） | 拓扑变化后长时间报 `MOVED` |
| 自适应刷新 | **触发器为空集**，需显式启用 | 迁移期反复重定向，延迟抖动 |

五个触发器各有来源：`MOVED_REDIRECT`、`ASK_REDIRECT`、`PERSISTENT_RECONNECTS`（连续重连超过阈值）、`UNCOVERED_SLOT`（用到未知槽）、`UNKNOWN_NODE`（连到未知节点）。它们以事件形式触发一次拓扑重建（`AdaptiveRefreshTriggeredEvent`），并有节流窗口避免风暴。

"集群扩容后一直报 `MOVED`，重启应用就好了"——原因就是重启重建了拓扑缓存，而周期刷新本来没开。这是从 Jedis 迁到 Lettuce 后最常见的线上事故，也是 [cluster](/docs/CS/DB/Redis/cluster.md) 里槽迁移流程的客户端侧写照。

## Pool

Lettuce 本身不需要池：一条连接就能承载多线程。需要池的只有两类场景——**阻塞命令**和**需要独占连接的事务**。

两种池并存：

| 方式 | 实现 | 特点 |
| :-- | :-- | :-- |
| `ConnectionPoolSupport.createGenericObjectPool` | commons-pool2 | 阻塞式借还，接线简单 |
| `AsyncConnectionPoolSupport.createBoundedObjectPool` | 原生异步池 `BoundedAsyncPool` | 非阻塞借还，适合 reactive/async 栈 |

默认 `maxTotal = 8`、`maxIdle = 8`、`minIdle = 0`，与 Jedis 的 commons-pool2 默认一致。**同步代码用异步池是反模式**——借还都变成 `future.get()`，比 commons-pool2 更绕。

## Pipeline and Batching

| 手段 | 机制 | 原子性 |
| :-- | :-- | :-- |
| 天然流水 | 多个线程的命令同时写在一条连接上 | 无 |
| `setAutoFlushCommands(false)` + `flushCommands()` | 手工攒批再刷 | 无 |
| `Batch` | 一批命令一次 `EXEC`/一次刷新 | 无（服务端逐条执行） |
| 事务（`MULTI`/`EXEC`） | 服务端包裹 | 节点内原子 |

"Lettuce 天生 pipeline"容易被误解：它只是把并发调用的命令都写进同一个 buffer，**不会**自动合并成批。要省往返必须显式攒批；要原子必须用事务。三者的边界与 [Connection](/docs/CS/DB/Redis/redisson/Connection.md) 里 Redisson 的四档执行模式可以对照看。

## Client-side Caching

6.x 提供了基于 RESP3 `CLIENT TRACKING` 的客户端缓存：

```java
ClientSideCaching.enable(cacheAccessor, connection, TrackingArgs.Builder.enabled());
```

失效通知走 push 帧（`PushListener`），与命令回包分流在同一 Channel 上。它的语义与所有客户端缓存一致：**失效到达前读到旧值**。区别在于 Lettuce 的实现挂在连接级，一条连接一个缓存视图——用池时每个池化连接各自持有一份，命中率会被池大小摊薄。

## Virtual Threads

`sync()` 在虚拟线程上表现良好：阻塞等待的是 Future，不是平台线程，可以开很多。两点要注意：

- 在途命令仍受 `requestQueueSize` 约束，虚拟线程数量不等于吞吐；
- 若把 `sync()` 放进固定大小的平台线程池，线程数就是并发上限，此时 Lettuce 相对 Jedis 的优势只剩"少开连接"。

## Failure Modes

| 现象 | 根因 | 处置 |
| :-- | :-- | :-- |
| 一条慢命令拖慢同连接所有请求 | 回包按序配对，队头阻塞 | 慢命令走独立连接，或拆小 |
| 超时后延迟持续偏高 | 超时命令仍占队列头，连接未重建 | 缩短命令粒度；必要时主动重连 |
| 内存持续上涨最后 OOM | `requestQueueSize` 无界 | 显式设上限并监控拒绝 |
| Redis 重启后写入重复 | `DEFAULT` 行为下断连命令被排队，重连后重发 | 改 `REJECT_COMMANDS`，或让写幂等 |
| 集群扩容后持续 `MOVED` | 周期/自适应刷新默认关闭 | 显式 `enablePeriodicRefresh` + 自适应触发器 |
| 连接激活即失败 | `pingBeforeActivateConnection` 暴露了半死连接 | 这是保护，排查网络而非关掉它 |
| 客户端缓存命中率低 | 池化后每个连接一份缓存 | 减少池化，或改用集中式缓存方案 |

## Choosing

| 场景 | 建议 |
| :-- | :-- |
| 高并发、想少开连接、Spring Boot 默认栈 | Lettuce，注意先把拓扑刷新与队列上限配上 |
| 命令式、延迟要可预测、连接要可控 | [Jedis](/docs/CS/DB/Redis/Jedis.md) |
| 需要锁、信号量、本地缓存、延迟队列 | [Redisson](/docs/CS/DB/Redis/Redisson.md) |

逐项对照见 [三客户端选型对照](/docs/CS/DB/Redis/Clients.md)。

## Links

- [三客户端选型对照](/docs/CS/DB/Redis/Clients.md)
- [Jedis](/docs/CS/DB/Redis/Jedis.md)
- [Redisson](/docs/CS/DB/Redis/Redisson.md)
- [cluster（MOVED/ASK 与槽位迁移）](/docs/CS/DB/Redis/cluster.md)
- [protocol（RESP3 与 push 帧）](/docs/CS/DB/Redis/protocol.md)
- [Netty](/docs/CS/Framework/Netty/Netty.md)

## References

1. [Lettuce 参考文档](https://lettuce.io/core/release/reference/)
2. [redis/lettuce](https://github.com/redis/lettuce)
3. [Redis CLIENT TRACKING](https://redis.io/docs/latest/commands/client-tracking/)
