## Introduction

> 版本基线：**Redisson 4.6.1**；服务端 Redis 8.12.2。本篇讲协调类对象：信号量、闩锁、延迟队列、限流器、分布式执行器、可靠主题。锁见 [Redisson](/docs/CS/DB/Redis/Redisson.md)，数据对象见 [Objects](/docs/CS/DB/Redis/redisson/Objects.md)，连接与订阅池见 [Connection](/docs/CS/DB/Redis/redisson/Connection.md)。

这一类对象有个共同特征：**它们不存业务数据，只协调"谁能进、什么时候到、谁来算"**。因此它们的正确性完全取决于"状态 + 通知"这一对机制，而不是数据结构本身。

理解了这一点，就能预判每个对象的失败模式：通知丢了会怎样、状态和通知不同步会怎样、客户端在等待期间崩了会怎样。

## Semaphore

`RSemaphore` 的状态就是一个 string 计数器：

- `tryAcquire()` → `DECRBY`，结果 ≥ 0 表示拿到许可
- 失败则订阅该名字的频道，等 `release()` 时 `INCRBY` 并 `PUBLISH`
- 醒来后**重新走 `tryAcquire`**，而不是被直接授予

它和锁的骨架几乎一样（先试一次、失败再订阅、被唤醒后重试），差别在三处：

| | `RLock` | `RSemaphore` |
| :-- | :-- | :-- |
| 状态 | hash，field 是持有者标识 | string 计数器 |
| 可重入 | 是，value 记重入次数 | 无重入概念 |
| 看门狗 | 有，持有期间自动续期 | 无，许可一旦拿到不会自动归还 |
| 释放 | 只能由持有者释放 | 任何客户端都能 `release()` |

最后一行是关键差异：**信号量没有归属**。这意味着"谁 release 的"无法校验，业务上必须自己保证配对，否则一次多 release 就永久多出一个许可。

`RCountDownLatch` 是同一个机制的变体：计数从 N 递减到 0 时广播，`await()` 订阅等待。它没有"归还"的概念，用完即废，所以每次都要新建。

## Delayed Queue

![信号量与延迟队列的结构](../img/redisson-coordination.svg)

图读法：上半是信号量的"先试再等"回路——`release` 通过频道把等待者唤醒，但没有轮询；下半是延迟队列的三张 key 与搬运方向：写只进 zset，后台任务到点搬进 list 再广播。

延迟队列不是"在线程里 sleep"，而是把到期时间写进 zset，由后台搬运任务定期把 `score ≤ now` 的成员原子地搬进 list：

| | 线程 sleep | `RDelayedQueue` |
| :-- | :-- | :-- |
| 进程重启 | 消息丢失 | 还在 zset 里，重启后继续 |
| 多实例 | 各睡各的 | 共享同一份队列 |
| 精度 | 取决于 `sleep` | 等于搬运周期 |
| 内存 | 无 | 未到点的消息一直占着 zset |

两个运维事实：**积压量看 zset 而不是 list**（未到点的消息在 zset 里，list 看起来永远是空的）；**取消要靠 `remove`**，直接把元素从 zset 删掉，否则它会一直待到过期被搬走。

## Rate Limiter

`RedissonRateLimiter` 用三段状态实现：一个 hash 存参数（`rate` 速率、`interval` 窗口、`type` 类型），一个 string 存当前窗口的计数，一个 zset 存已发放许可的时间戳并负责清理过期许可。

它支持两种作用域：

- `OVERALL`：整个集群共享一份配额
- `PER_CLIENT`：按 `clientId` 隔离，各自独立计数

与通用算法相比，它更接近"固定窗口 + 许可时间戳"的组合，而不是令牌桶或 GCRA。要精确的平滑限速、要按请求成本加权、要多维度组合，仍建议自己在 Lua 里实现——算法与脚本见 [RateLimit](/docs/CS/DB/Redis/RateLimit.md)。

## Executor Service

`RExecutorService` 是这一类里最"重"的：它把 Java 任务**序列化后放进 Redis**，由任意一个 worker 取走执行。

支撑它的是一组 key：任务队列、调度队列、worker 频道、worker 信号量、worker 计数、任务计数、状态、请求/响应队列、闩锁，十余个名字协同工作。

最关键的一处实现是 `class2body`：**任务类的字节码会随任务一起传输**。所以提交任务的 JVM 和执行的 JVM 之间不要求 classpath 里有同一个类——worker 用类加载器从字节流里还原出类再执行。

这带来几个必须接受的前提：

- 任务必须可序列化，且**捕获的闭包变量都要能被序列化**（匿名类里引用外部对象是最常见的失败点）
- 任务**不是幂等的**：worker 执行到一半崩溃，任务会被重新投递
- worker 之间不共享内存，只能通过 Redis 交换结果
- 排查困难：异常堆栈在响应队列里，不在 worker 日志里

它适合"离线批处理、跨语言调度的重活"，不适合高频小任务——每次提交都是几次往返加上一次类字节码传输。

## Reliable Topic

`RReliableTopic` 建在 stream 加消费组之上，不是 Pub/Sub：

| | `RTopic` | `RReliableTopic` |
| :-- | :-- | :-- |
| 底层 | Pub/Sub | Stream + 消费组 |
| 投递语义 | at-most-once，订阅者离线就丢 | at-least-once，靠 PEL 与 ack |
| 积压 | 无 | 有，需要 trim |
| 顺序 | 单连接内有序 | 流内有序 |

选择只看一个问题：**订阅者掉线时，消息能不能丢**。能丢就用 `RTopic`（轻、无积压），不能丢就用 `RReliableTopic`，同时接受"要 trim、要处理重复投递"。

可靠主题的消费确认、PEL 恢复与 `XAUTOCLAIM` 语义，与原生 stream 完全一致，细节见 [MQ](/docs/CS/DB/Redis/MQ.md)。

## LiveObject

4.x 仍然保留 `liveobject` 包（`LiveObjectTemplate`、`LiveObjectSearch`、条件构造器）。它的思路是把对象存进 `RMap`，再用额外的索引结构支持按字段查询，接近"Redis 上的轻量对象库"。

实用建议是**谨慎**：索引的维护成本随字段数增长，查询能力远不如真正的搜索引擎或关系库，而且索引与主数据的一致性靠自己保证。真要做二级索引，明确的 `RMap` + 手工维护的 `RSet` 往往更好排查。

## Choosing

| 需求 | 对象 | 一句话提醒 |
| :-- | :-- | :-- |
| 互斥访问 | `RLock` | 有归属、有看门狗 |
| 限制并发数 | `RSemaphore` | 无归属，靠业务配对 |
| 等多个条件齐备 | `RCountDownLatch` | 一次性，用完即废 |
| 延迟投递 | `RDelayedQueue` | 精度 = 搬运周期 |
| 限速 | `RRateLimiter` / 自写 Lua | 固定窗口 vs 平滑限速 |
| 异步执行重活 | `RExecutorService` | 任务需可序列化、不幂等 |
| 不丢的广播 | `RReliableTopic` | 要 trim、要 ack |

共同前提：**等待都发生在客户端，Redis 只存状态与通道**。所以订阅连接数是这一类组件的隐性上限，见 [Connection](/docs/CS/DB/Redis/redisson/Connection.md) 的连接分池。

## Pitfalls

| 现象 | 原因 | 处置 |
| :-- | :-- | :-- |
| 许可越用越多 | 多 release 或少 acquire | 业务侧保证配对；必要时用带闩锁的脚本 |
| 延迟消息迟迟不消费 | 搬运任务没跑或 zset 积压 | 看 zset 长度与 `score` 分布，不看 list |
| 任务提交后无人执行 | 没有 worker 注册，或 worker 频道名不一致 | 查 worker 计数与频道；确认服务已启动 |
| 任务反序列化失败 | 闭包捕获了不可序列化对象 | 任务只带数据，不带外部引用 |
| 可靠主题内存涨 | 没 trim | 按时间或长度 trim，并监控 stream 长度 |
| 信号量 release 后没人醒 | 订阅连接不足或频道名错 | 查 `subscriptionsPerConnection` 与订阅数 |

## Links

- [Redisson（锁与整体定位）](/docs/CS/DB/Redis/Redisson.md)
- [Connection（连接、重试、编解码、批处理）](/docs/CS/DB/Redis/redisson/Connection.md)
- [Objects（分布式对象与本地缓存）](/docs/CS/DB/Redis/redisson/Objects.md)
- [RateLimit](/docs/CS/DB/Redis/RateLimit.md)
- [MQ（Stream 与消费组）](/docs/CS/DB/Redis/MQ.md)
- [Lua](/docs/CS/DB/Redis/Lua.md)

## References

1. [Redisson 分布式服务](https://github.com/redisson/redisson/wiki/9.-Distributed-services)
2. [Redisson 分布式锁与同步器](https://github.com/redisson/redisson/wiki/8.-Distributed-locks-and-synchronizers)
3. [Redis Streams 消费组](https://redis.io/docs/latest/develop/data-types/streams/)
