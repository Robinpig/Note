## Introduction

> 版本基线：**Lettuce 6.8.2**（实读 `lettuce-core-6.8.2.RELEASE-sources.jar`）；服务端 Redis 8.12.2。选型对比见 [三客户端选型对照](/docs/CS/DB/Redis/Clients.md)，另两个客户端见 [Jedis](/docs/CS/DB/Redis/Jedis.md)、[Redisson](/docs/CS/DB/Redis/Redisson.md)。

Lettuce 是基于 **Netty 的可伸缩 Redis 客户端**（Spring Boot 2.x 起的默认客户端）。它与 Jedis 的关键差异只有一句：**连接线程安全且天生异步**。

这句话改变了整个并发模型。Jedis 里并发度受限于池大小，每条命令独占一条连接；Lettuce 里一条连接就是一个 Netty Channel，多个线程的命令编码进同一条 TCP 流，回包按顺序回来后分发给各自的 Future。于是"几百 QPS 只用一条连接"成立，也才有"一条连接上同时挂几千条在途命令"。

代价前移到别处：**队头阻塞、命令队列无界、超时语义不直观**——线上问题几乎都落在这三件事上。

![池化独占与单连接多路复用的对比](/docs/CS/DB/Redis/img/lettuce-multiplex.svg)

图读法：左边是 Jedis 的模型——并发度等于池大小，连接数随并发线性增长，但一条命令独占一条连接、互不干扰；右边把并发压进一条 TCP 流，连接极少，代价从"连接数"转移到"队列与队头阻塞"。中间那行是实践结论：普通命令、阻塞命令、Pub/Sub 要分连接。

三个与 Jedis 相反的默认值，先记住：

| 项 | Lettuce 6.8.2 | Jedis 7.5.2 |
| :-- | :-- | :-- |
| 协议 | **RESP3**（`ProtocolVersion.newestSupported()`） | RESP2，需显式开启 |
| 命令超时 | **60s**（`RedisURI.DEFAULT_TIMEOUT`） | 2s（`Protocol.DEFAULT_TIMEOUT`） |
| 超时实现 | 客户端定时器（无 socket `SO_TIMEOUT`） | socket 读超时 |

## Mental Model

四句话概括全册，也是后面四篇的分界线：

| 事实 | 推论 | 详见 |
| :-- | :-- | :-- |
| 回包**不带命令标识**，只能按发出顺序配对 | 任何"跳过一条回包"都会让后续全部错配，所以超时不关连接 | [Channel](/docs/CS/DB/Redis/lettuce/Channel.md) |
| 超时只是客户端完成 Future，命令仍占队列头 | "一次超时"表现为"同连接所有请求一起变慢" | [Timeout](/docs/CS/DB/Redis/lettuce/Timeout.md) |
| `requestQueueSize` 默认无界，`disconnectedBehavior` 默认接受 | 断连期间命令积压，极端情况是 OOM 而不是超时 | [Timeout](/docs/CS/DB/Redis/lettuce/Timeout.md) |
| 周期刷新与自适应触发器默认**都关** | 扩容后长期 `MOVED`，"重启一下就好"的根因 | [Cluster](/docs/CS/DB/Redis/lettuce/Cluster.md) |

![Lettuce 命令在 Netty 事件循环里的路径](/docs/CS/DB/Redis/img/lettuce-command-path.svg)

图读法：上排是写方向——命令经编码器变成字节、写进 Channel、由 IO 线程刷到 socket；下排是读方向——回包按命令队列的发出顺序取出、解码，push 帧另行分流；底部两段说明超时与断连为什么不能用同一种处置。

## Three Calling Methods

| API | 等待方式 | 适合 |
| :-- | :-- | :-- |
| `sync()` | 动态代理（`FutureSyncInvocationHandler`），`Futures.awaitOrCancel` 阻塞在 Future 上 | 命令式代码、迁移成本最低 |
| `async()` | 立即返回 `RedisFuture` | 自行编排并发 |
| `reactive()` | `Mono`/`Flux` | WebFlux 栈 |

三套 API **共享同一条连接与同一个命令队列**：`sync()` 不是另开线程，而是对 async 方法的动态代理。所以混用不会多开连接，也意味着三种调用方式共享队列深度——一条 `sync()` 的慢命令会拖住同连接上的 `async()` 调用。

`RedisFuture` 一个必须记住的特性：**超时后命令不会从连接上撤销**。Redis 可能已经收到并执行了它，客户端只是不再等回复。写命令超时后重试仍有重复写的风险，详见 [Timeout](/docs/CS/DB/Redis/lettuce/Timeout.md)。

## Sub-guides

| 分册 | 主要问题 |
| :-- | :-- |
| [Channel](/docs/CS/DB/Redis/lettuce/Channel.md) | 命令怎么写进 Channel、回包怎么配对、push 帧为什么不会错位、队列上限在哪 |
| [Timeout](/docs/CS/DB/Redis/lettuce/Timeout.md) | 60s 从哪来、超时为什么不关连接、断连后命令去哪了、keepalive 默认为什么是关的 |
| [Cluster](/docs/CS/DB/Redis/lettuce/Cluster.md) | 三条拓扑刷新路径的默认状态、五个自适应触发器、`MOVED` 之后的五步 |
| [Observability](/docs/CS/DB/Redis/lettuce/Observability.md) | 事件总线、命令级延迟指标、OpenTelemetry 追踪、池与客户端缓存 |

## Pool

Lettuce 本身不需要池：一条连接就能承载多线程。需要池的只有两类场景——**阻塞命令**和**需要独占连接的事务**。

| 方式 | 实现 | 特点 |
| :-- | :-- | :-- |
| `ConnectionPoolSupport.createGenericObjectPool` | commons-pool2 | 阻塞式借还，接线简单 |
| `AsyncConnectionPoolSupport.createBoundedObjectPool` | `BoundedAsyncPool`（6.3+） | 非阻塞借还，适合 reactive/async 栈 |

`BoundedPoolConfig` 默认 `maxTotal = 8`、`maxIdle = 8`，与 Jedis 的 commons-pool2 默认一致。**同步代码用异步池是反模式**——借还都变成 `future.get()`，比 commons-pool2 更绕。

## Pipeline and Transaction

| 手段 | 机制 | 原子性 |
| :-- | :-- | :-- |
| 天然流水 | 多线程的命令同时写在一条连接上 | 无 |
| `setAutoFlushCommands(false)` + `flushCommands()` | 手工攒批再刷 | 无 |
| 事务（`MULTI`/`EXEC`） | 服务端包裹 | 节点内原子 |

"Lettuce 天生 pipeline"容易被误解：它只是把并发调用的命令都写进同一个 buffer，**不会**自动合并成批。要省往返必须显式攒批；要原子必须用事务。手工攒批最大的坑是忘了 `flushCommands()`——所有调用都返回了 `RedisFuture`，但一个都不会完成。

## Client-side Caching

`support/caching` 提供基于 RESP3 `CLIENT TRACKING` 的客户端缓存：

```java
ClientSideCaching.enable(connection, codec, TrackingArgs.Builder.enabled());
```

失效通知走 push 帧（`PushListener`），与命令回包分流在同一 Channel 上。语义与所有客户端缓存一致：**失效到达前读到旧值**，断连期间丢失的通知不会补发。实现挂在连接级，一条连接一个缓存视图——用池时每个池化连接各持一份，命中率会被池大小摊薄。细节见 [Observability](/docs/CS/DB/Redis/lettuce/Observability.md)。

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

- [Channel（编码、队列与 push 分流）](/docs/CS/DB/Redis/lettuce/Channel.md)
- [Timeout（超时、断连与重连）](/docs/CS/DB/Redis/lettuce/Timeout.md)
- [Cluster（拓扑刷新与重定向）](/docs/CS/DB/Redis/lettuce/Cluster.md)
- [Observability（事件、指标与追踪）](/docs/CS/DB/Redis/lettuce/Observability.md)
- [三客户端选型对照](/docs/CS/DB/Redis/Clients.md)
- [protocol（RESP3 与 push 帧）](/docs/CS/DB/Redis/protocol.md)

## References

1. [Lettuce 参考文档](https://lettuce.io/core/release/reference/)
2. [redis/lettuce](https://github.com/redis/lettuce)
3. [Redis CLIENT TRACKING](https://redis.io/docs/latest/commands/client-tracking/)
