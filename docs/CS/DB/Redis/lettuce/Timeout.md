## Introduction

> 版本基线：**Lettuce 6.8.2**。本篇讲两件最容易误判的事：命令超时到底怎么实现、断连之后那些在途命令去哪了。通道与队列结构见 [Channel](/docs/CS/DB/Redis/lettuce/Channel.md)。

Lettuce 的超时是**客户端定时器**，不是 socket 的 `SO_TIMEOUT`。这一个事实衍生出三个反直觉的结论：超时不会关闭连接、超时的命令仍占着队列头、以及"取消"并不等于"撤销"。

## Command Timeout

| 项 | 默认 | 来源 |
| :-- | :-- | :-- |
| 命令超时 | **60s** | `RedisURI.DEFAULT_TIMEOUT` |
| 连接超时 | 10s | `SocketOptions.DEFAULT_CONNECT_TIMEOUT` |
| 超时来源 | 跟随连接超时 | `TimeoutOptions.enabled()`（`applyConnectionTimeout`） |
| 是否启用 | 启用 | `ClientOptions.DEFAULT_TIMEOUT_OPTIONS` |

注意这里有个容易读反的地方：`TimeoutOptions.DEFAULT_TIMEOUT_COMMANDS` 是 `false`，但 `ClientOptions` 的默认值是 `TimeoutOptions.enabled()`——它打开的是"用连接超时作为命令超时"。所以**默认行为是命令会在 60 秒后失败**，而不是永不超时。要显式指定，用 `TimeoutOptions.enabled(Duration)` 或自定义 `TimeoutSource`（可以按命令类型给不同超时）。

## What Happens at Expiry

`CommandExpiryWriter` 在**写命令时**挂一个定时任务：

| 阶段 | 动作 |
| :-- | :-- |
| 写命令 | `timer.newTimeout(...)`，超时值来自 `TimeoutSource` |
| 到点且未完成 | `command.completeExceptionally(RedisCommandTimeoutException)` |
| 已完成 | 定时任务被取消（`onComplete` 回调里 cancel） |

关键在第二行**没有做的事**：不关连接、不清队列、不发 `CLIENT KILL`。命令仍然待在 `CommandHandler` 的队列里，等那条迟到的回包到达时按位置被消费掉。

为什么不直接关连接？因为回包不带命令标识。一旦跳过一条回包，后面所有命令的配对都会错位一格——把"一条命令超时"变成"整条连接的数据全部错乱"。**用一次超时换一次错配，是不可接受的交易**。

代价也很清楚：

- 超时的那条命令**占着队列头**，同连接上排在它后面的命令只能等迟到的回包
- 于是"一次超时"表现为"同连接上所有请求一起变慢"，而不是"只有这一条失败"
- 要让队列尽快恢复，只能等 Redis 把那条命令执行完（如果它真在跑），或直接关连接重连（主动放弃那条迟到回包）

## Sync API Timeout

`sync()` 是动态代理，等待走 `Futures.awaitOrCancel(command, timeout, unit)`：

| 行为 | 说明 |
| :-- | :-- |
| 阻塞位置 | 当前线程阻塞在 Future 上，不占用 IO 线程 |
| 超时后 | 取消 Future（`awaitOrCancel` 的语义），抛 `RedisCommandTimeoutException` |
| 底层命令 | **仍在连接上**，取消只是让调用方不再等 |

所以"同步接口超时"和"命令没执行"是两件无关的事。写命令超时后重试，仍有重复执行的风险。

## Disconnect Behavior

| 配置 | 默认 | 含义 |
| :-- | :-- | :-- |
| `autoReconnect` | true | 断连后自动重建 |
| `disconnectedBehavior` | `DEFAULT` | 自动重连开着 → **接受**命令（排队）；关着 → 拒绝 |
| `replayFilter` | 拒绝一切 | 重连后**不重放**，at-most-once |
| `requestQueueSize` | `Integer.MAX_VALUE` | 排队上限，默认无界 |
| `pingBeforeActivateConnection` | true | 激活前 `PING` |
| `suspendReconnectOnProtocolFailure` | false | 协议级失败是否暂停重连 |
| TCP keepalive | **false** | `SocketOptions.DEFAULT_SO_KEEPALIVE` |

`DEFAULT` 这个默认值的实际后果，是 Redis 重启窗口内的请求全部**积压**，重连成功后一次性打过去。写操作要么幂等，要么把行为改成 `REJECT_COMMANDS` 让失败快速暴露。

`replayFilter` 默认拒绝一切，意味着断连瞬间在途命令直接失败——这是 at-most-once 的显式表达。想做到"重连后重发"，需要自己写过滤器放行，并接受非幂等命令被重复执行。

`requestQueueSize` 无界与"断连期间接受命令"叠加，就是最危险的一对组合：Redis 挂 10 分钟，队列能长到把堆吃掉，最终不是抛超时而是 OOM。**生产上这两项要一起配**：要么限制队列，要么关掉断连期接受。

## Keepalive

| 机制 | 默认 | 何时启用 |
| :-- | :-- | :-- |
| TCP keepalive | 关闭 | 需要穿过会静默回收空闲连接的网络设备时 |
| `KeepAliveOptions` | 可配 idle / interval / count | 默认内核参数通常是 2 小时，对 Redis 太长 |
| `pingBeforeActivateConnection` | 开启 | 握完手先 `PING`，挡住半死连接 |

三者解决的是同一类问题（连接看起来还在、实际已断），但层次不同：TCP keepalive 在内核、`PING` 在应用层、`pingBeforeActivateConnection` 只在激活时做一次。

集群/云环境下最常见的故障形态是"连接空闲 5 分钟后被 LB 静默丢弃，下一次写命中了死连接"。Lettuce 的应对是重连 + 命令失败；要减少这种失败率，得把 keepalive 或应用层心跳配上。

## Failure Modes

| 现象 | 根因 | 处置 |
| :-- | :-- | :-- |
| 一次超时后同连接全变慢 | 超时命令仍占队列头 | 缩短命令粒度；必要时主动重连 |
| 断连后内存暴涨 | 队列无界 + 断连期接受命令 | 设 `requestQueueSize`，或 `REJECT_COMMANDS` |
| 重连后写重复 | 放行了 replayFilter 且写不幂等 | 关掉重放，或让写幂等 |
| 空闲连接失效 | TCP keepalive 默认关闭 | 开 keepalive，调小 `KeepAliveOptions` |
| 超时值形同虚设 | 只设了 `RedisURI.timeout` 却以为管的是命令 | 用 `TimeoutOptions.enabled(Duration)` 明确命令超时 |
| 重连风暴 | 大量连接同时重建 | 关注事件总线里的连接事件，见 [Observability](/docs/CS/DB/Redis/lettuce/Observability.md) |

## Links

- [Lettuce 枢纽页](/docs/CS/DB/Redis/Lettuce.md)
- [Channel（队列与 push 分流）](/docs/CS/DB/Redis/lettuce/Channel.md)
- [Cluster（拓扑与重定向）](/docs/CS/DB/Redis/lettuce/Cluster.md)
- [Observability（连接事件与指标）](/docs/CS/DB/Redis/lettuce/Observability.md)
- [三客户端选型对照](/docs/CS/DB/Redis/Clients.md)

## References

1. [Lettuce 超时与重连](https://lettuce.io/core/release/reference/#clientoptions)
2. [redis/lettuce](https://github.com/redis/lettuce)
3. [Redis 客户端超时语义](https://redis.io/docs/latest/develop/clients/)
