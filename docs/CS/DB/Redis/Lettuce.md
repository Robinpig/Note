## Introduction

> 版本基线：Redis 8.12.2。

Lettuce 是基于 **Netty 的可伸缩 Redis 客户端**（Spring Data Redis / Spring Boot 2.x 起的默认客户端）。它与老牌 [Jedis](/docs/CS/DB/Redis/Jedis.md) 的关键差异只有一句：**连接线程安全且天生异步**。

这条差异改变了整个并发模型。Jedis 里，并发度受限于连接池大小，每条命令独占一条连接；Lettuce 里，一条连接对应一个 Netty Channel，多个线程的命令被编码进同一条 TCP 流，回复按顺序回来后再分发给各自的 Future。所以它可以做到"几百 QPS 只用一条连接"，也可以做"一条连接上同时挂着几千个在途命令"。

代价前移到别处：**队头阻塞、命令队列无界增长、超时语义不直观**——这三件事是 Lettuce 线上问题的主要来源。

![池化独占与单连接多路复用的对比](img/lettuce-multiplex.svg)

图读法：左边是 Jedis 的模型——并发度等于池大小，连接数随并发线性增长，但一条命令独占一条连接、互不干扰；右边把并发压进一条 TCP 流，连接极少，代价随之从「连接数」转移到「队列与队头阻塞」。中间那行是实践结论：普通命令、阻塞命令、Pub/Sub 要分连接，不能混在一条上。

## Netty Pipeline

一次调用的路径：

1. 业务线程调 `conn.sync().get("k")`（或 `async()`），命令被编码成 RESP 字节写入 Channel 的 outbound buffer；
2. Netty 事件循环线程（IO 线程）把 buffer 刷到 socket；
3. 回复到达，`RedisChannelHandler` 的解码器按**发送顺序**逐条匹配到对应的 `RedisCommand`，完成它的 Promise；
4. 同步 API 在这一步被唤醒，异步/响应式 API 各自往下游发信号。

关键推论：

- **一条连接上的命令是串行执行的**——Redis 本身就单线程处理命令，客户端再多路复用也改变不了这一点；
- 慢命令（`KEYS`、大 `SMEMBERS`、大 key `DEL`）会堵住同一条连接上的**所有**后续命令，这就是队头阻塞；
- 因此 Lettuce 的正确用法是"按用途分连接"：普通命令一条、阻塞命令（`BLPOP`）一条、Pub/Sub 每条订阅独占一条。

## Three Calling Methods

```java
RedisClient client = RedisClient.create("redis://localhost:6379");
StatefulRedisConnection<String, String> conn = client.connect();
RedisStringCommands<String, String> sync = conn.sync();

String v = sync.get("k");                       // 同步
RedisFuture<String> f = conn.async().get("k"); // 异步（Netty Future/Promise）
conn.reactive().get("k").subscribe(v -> {});   // 响应式（Reactor Flux/Mono）

conn.close(); client.shutdown();
```

| API | 阻塞行为 | 适合 |
|---|---|---|
| `sync()` | 阻塞当前线程直到回复 | 传统命令式代码、迁移成本最低 |
| `async()` | 立即返回 `RedisFuture` | 批量并发、自行编排 |
| `reactive()` | 返回 `Mono`/`Flux` | WebFlux、虚拟线程之外的响应式栈 |

三套 API **共享同一条连接**：`sync()` 内部就是把 `async()` 的 Future 阻塞等待。所以混用不会额外开连接，但也意味着三种调用方式共享同一条连接的队列深度。

`RedisFuture` 的一个重要特性：**超时后命令不会从连接上撤销**。Redis 已经收到并可能已经执行了它，Lettuce 只是丢弃迟到的回复。这与"取消"有本质区别——写命令超时后仍然可能生效，重试就有重复写的风险。

## Comparison with Jedis/Redisson

| 维度 | Jedis | Lettuce | Redisson |
|------|-------|---------|----------|
| IO 模型 | BIO，同步阻塞 | Netty NIO，多路复用 | Netty NIO |
| 线程模型 | 连接非线程安全，靠连接池 | 连接线程安全，可单连接共享 | 线程安全 |
| API | 贴近原生命令 | sync/async/reactive | 高层对象（分布式锁、集合、布隆过滤器） |
| 特色 | 简单直接、开销小 | Spring 默认、拓扑刷新 | 分布式协调能力最全，见 [Redisson](/docs/CS/DB/Redis/Redisson.md) |
| 连接开销 | 池内连接数多 | 极少连接 | 少 |
| 主要风险 | 池耗尽、超时设为 0 | 队头阻塞、队列无界、超时语义 | 看门狗与锁语义 |

## Cluster and Topology Refresh

Lettuce 支持 Sentinel、Cluster、Pipeline、事务、Pub/Sub。集群模式下它是**每个节点一条连接**，按 slot 路由，槽位迁移（resharding）期间服务端会回 `MOVED`（永久迁移）或 `ASK`（迁移中临时重定向）。

问题在于**拓扑是客户端缓存的**。刷新策略默认偏保守，迁移过程中旧拓扑会持续失效：

```java
ClusterTopologyRefreshOptions opt = ClusterTopologyRefreshOptions.builder()
        .enablePeriodicRefresh(Duration.ofSeconds(30))      // 周期刷新
        .enableAllAdaptiveRefreshTriggers()                 // MOVED/ASK/重连等事件触发
        .build();
```

| 触发方式 | 作用 | 不开的后果 |
|---|---|---|
| 周期刷新 | 定时 `CLUSTER NODES`/`SLOTS` 重建视图 | 拓扑变化后长时间报 `MOVED` |
| 自适应刷新 | 收到 `MOVED`/`ASK`/重连时立即刷新 | 迁移期反复重定向，延迟抖动 |
| 动态刷新 | 按需刷新（自适应的一种实现） | 同上 |

这是从 Jedis 迁到 Lettuce 后最常见的线上坑：集群扩容后一直报 `MOVED`，重启应用就好了——因为重启重建了拓扑缓存。

另一个易忽略点：`ASK` 重定向要求客户端先发 `ASKING` 再发命令，且**只对这一次请求有效**。Lettuce 内部处理了，但如果自己实现了路由层，漏了 `ASKING` 会得到 `MOVED` 或空结果。

## Timeout and Connection Management

Lettuce 的超时是分层的，混在一起看会得出错误结论：

| 超时 | 配在哪 | 语义 |
|---|---|---|
| 连接超时 | `RedisURI` / `ClientOptions` | 建连（含 TLS）最长等多久 |
| 命令超时 | `RedisURI.setTimeout()` / `ClientOptions.timeoutOptions` | 命令发出到回复的等待上限 |
| 订阅超时 | `TimeoutOptions` | Pub/Sub 空闲多久算断 |

几个必须知道的默认行为：

- **自动重连默认开启**。断线期间命令默认**排队等待**重连，而不是立即失败。这意味着 Redis 重启窗口内的请求会堆积，重连成功后一次性打过去——如果命令是写操作，要评估幂等性。
- 排队行为可配置为拒绝（`DisconnectedBehavior.REJECT_COMMANDS`），对延迟敏感的服务建议改成拒绝，让失败快速暴露而不是积压。
- **命令队列默认无界**。上游 QPS 远超 Redis 处理能力时，队列会一直长，内存涨、延迟涨，最终 OOM 而不是超时。需要显式设置队列上限。
- **阻塞型命令（`BLPOP`）会独占连接**：它们在服务端挂起，同连接上的其它命令全部排队。必须用独立连接跑阻塞命令，或用 `RedisClient.connectPubSub()` 类似的专用连接。

```java
ClientOptions opts = ClientOptions.builder()
        .autoReconnect(true)
        .disconnectedBehavior(ClientOptions.DisconnectedBehavior.REJECT_COMMANDS)
        .timeoutOptions(TimeoutOptions.enabled(Duration.ofMillis(500)))
        .build();
```

## Pipelining and Batching

Lettuce 的"天然 pipeline"容易被误解：它只是把并发调用的命令都写进同一个 buffer，**不会**自动合并成批。真正的显式批处理要用 `Batch`：

```java
Batch<String, String> batch = conn.newBatch();
batch.set("k1", "v1");
batch.get("k2");
RedisFuture<List<?>> done = batch.execute();   // 一次往返
```

需要原子性时用事务模式（`MULTI/EXEC` 由服务端包裹），与 Jedis 的 `multi()` 语义一致：批处理（`Batch`）不保证中间不插队，事务才保证。

## Virtual Threads

Lettuce 的 `sync()` 在虚拟线程上表现良好——阻塞等待的是 Future，不是平台线程，虚拟线程可以大量堆积。但要注意两点：

- 阻塞期间连接上的**在途命令**仍然受队列上限约束，虚拟线程数量不等于吞吐；
- 若把 `sync()` 用在平台线程池里，线程数就是并发上限，此时 Lettuce 相对 Jedis 的优势只剩"少开连接"。

## Links

- [Redis](/docs/CS/DB/Redis/Redis.md)
- [Jedis](/docs/CS/DB/Redis/Jedis.md)
- [Redisson](/docs/CS/DB/Redis/Redisson.md)
- [Netty](/docs/CS/Framework/Netty/Netty.md)
- [Redis 分布式锁](/docs/CS/DB/Redis/Lock.md)
- [cluster（MOVED/ASK 与槽位迁移）](/docs/CS/DB/Redis/cluster.md)

## References

1. [Lettuce 官方文档](https://lettuce.io/core/release/reference/)
2. [Lettuce GitHub](https://github.com/redis/lettuce)
