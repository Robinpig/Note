## Introduction

> 版本基线：**Lettuce 6.8.2**。本篇讲一条命令在 Netty 通道里怎么走：编码、排队、解码、配对，以及 push 帧为什么不会打乱顺序。超时与断连见 [Timeout](/docs/CS/DB/Redis/lettuce/Timeout.md)，集群见 [Cluster](/docs/CS/DB/Redis/lettuce/Cluster.md)。

Lettuce 的所有"怪现象"都源自一个设计：**一条连接承载所有并发，回包不带命令标识，只能按发出顺序配对**。理解这一句，队列上限、队头阻塞、超时不关连接三件事就都变成了推论。

![Lettuce 命令在 Netty 事件循环里的路径](/docs/CS/DB/Redis/img/lettuce-command-path.svg)

图读法：上排是写方向，下排是读方向；读方向的第一步是"按 stack 顺序取"，这是全部正确性的来源；右下角说明 push 帧走的是另一条解码分支。

## Write Path

| 步骤 | 实现 | 说明 |
| :-- | :-- | :-- |
| 命令构造 | `RedisCommandBuilder` → `CommandArgs` | 参数编码成 RESP 字节 |
| 进入写出链 | `RedisChannelWriter` 链 | 依次是超时、集群分发、连接写出 |
| 编码 | `CommandEncoder` → `ByteBuf` | 写进 outbound buffer |
| 刷出 | Netty IO 线程 | 除非关了 auto-flush |

`RedisChannelWriter` 是一条可组合的链，同一份命令会穿过几层：

| 层 | 何时加入 | 职责 |
| :-- | :-- | :-- |
| `CommandExpiryWriter` | 命令超时启用时 | 挂定时任务，见 [Timeout](/docs/CS/DB/Redis/lettuce/Timeout.md) |
| `ClusterDistributionChannelWriter` | 集群模式 | 按槽选节点、处理重定向 |
| `CommandHandler` | 每个连接一个 | 命令入队 + 解码回包 |

## The Command Stack

`CommandHandler` 里有一个队列，这是整条链路最关键的单一结构：

| 特性 | 值 | 意义 |
| :-- | :-- | :-- |
| 实现 | `HashIndexedQueue`（`useHashIndexedQueue = true`） | 能 O(1) 移除已取消的命令 |
| 备选 | `ArrayDeque` | 取消是 O(n) |
| 上限 | `requestQueueSize`，默认 `Integer.MAX_VALUE` | **默认无界** |
| 超限行为 | 抛 `RedisException("Internal stack size exceeded")` | 唯一能防住内存膨胀的闸门 |

`HashIndexedQueue` 存在的理由不是性能炫技，而是**取消**：命令超时或调用方放弃时，需要把它从队列中间摘掉，否则它的回包到达时会错配给下一条命令。数组实现只能线性找，队列一长就是灾难。

## Push Frames

RESP3 引入了与命令无关的 push 帧：客户端缓存的失效通知、Pub/Sub 消息、`CLIENT TRACKING` 的 `invalidate`。它们**不占用命令队列**：

1. 解码前先判断帧类型（`isPushDecode`）
2. push 帧走 `PushOutput`，解出来后交给 `PushListener`
3. 普通帧才进 `stack.poll()` 配对

这条分流必须存在，否则一条 push 消息会把后面所有命令的配对整体错位一格——那也是"为什么客户端缓存的失效通知不会打乱 `GET` 的返回值"。

## Flushing and Batching

| 手段 | 机制 | 适用 |
| :-- | :-- | :-- |
| 默认 | 每条命令写完即刷 | 延迟敏感 |
| `setAutoFlushCommands(false)` + `flushCommands()` | 攒一批再刷 | 高吞吐批量写 |
| `Batch` | 一批命令 + 一次 `EXEC`/一次刷新 | 需要批量语义 |

`flushCommands()` 是 `RedisChannelWriter` 上的方法，不是连接的私有能力；集群模式下它会遍历所有节点的连接各刷一次。手工攒批的坑在于**忘了 flush 就等于命令永不出门**——表现是"调用都返回了 Future，但一个都不完成"。

## Decode Buffer

`decodeBufferPolicy` 的默认值是 `DecodeBufferPolicies.ratio(3)`：当累积到一定字节数后，按比例收缩读缓冲。

| 策略 | 行为 |
| :-- | :-- |
| `ratio(n)`（默认 3） | 读缓冲超过上次容量的 n 倍时收缩 |
| `always()` | 每次读完都收缩，CPU 换内存 |
| `never()` | 从不收缩，内存换 CPU |

大 value 场景（一次读几十 MB）会让读缓冲涨上去；默认策略让它慢慢缩回来，而不是每次读都付一次分配成本。如果观察到堆外内存长期偏高，先看这条策略与最大回包大小。

## Connection Lifecycle Hooks

| 钩子 | 位置 | 作用 |
| :-- | :-- | :-- |
| `pingBeforeActivateConnection` | 连接激活前 | 发 `PING`，避免把半死连接交给业务 |
| `RedisHandshake` | 建连时 | `HELLO` 协商 RESP3，失败回退 RESP2 |
| `ConnectionWatchdog` | 断连时 | 重连，见 [Timeout](/docs/CS/DB/Redis/lettuce/Timeout.md) |
| `ConnectionEvents` | 连接状态变化 | `Connected` / `Disconnected` 事件，可订阅 |

`RedisHandshake` 协商出来的协议版本会决定后续命令对象的构造方式（RESP3 的 map/双精度类型与 RESP2 不同），这一点与 [Jedis 的协议重建](/docs/CS/DB/Redis/jedis/Commands.md) 是同一类问题，只是 Lettuce 在握手阶段就一次性定下来了。

## Failure Modes

| 现象 | 根因 | 证据 |
| :-- | :-- | :-- |
| Future 全部不完成 | 关了 auto-flush 却没 `flushCommands()` | 命令队列长度持续增长 |
| 内存涨到 OOM | `requestQueueSize` 无界 | 队列长度指标 |
| 某条命令之后全部错位 | 手工动了 `stack`（自定义 handler 常见） | 回包值与命令明显不匹配 |
| 一条 `BLPOP` 拖垮整条连接 | 阻塞命令没走专用连接 | `CLIENT LIST` 里该连接 `cmd=blpop` 长时间不变 |
| 客户端缓存失效不生效 | push 帧没订阅（`PushListener` 未注册） | `CLIENT TRACKINGINFO` 查询 |

## Links

- [Lettuce 枢纽页](/docs/CS/DB/Redis/Lettuce.md)
- [Timeout（超时与断连语义）](/docs/CS/DB/Redis/lettuce/Timeout.md)
- [Cluster（拓扑刷新与重定向）](/docs/CS/DB/Redis/lettuce/Cluster.md)
- [Observability（指标、追踪与事件）](/docs/CS/DB/Redis/lettuce/Observability.md)
- [protocol（RESP3 与 push 帧）](/docs/CS/DB/Redis/protocol.md)

## References

1. [Lettuce 参考文档](https://lettuce.io/core/release/reference/)
2. [redis/lettuce](https://github.com/redis/lettuce)
3. [Netty 用户指南](https://netty.io/wiki/user-guide-for-4.x.html)
