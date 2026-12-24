## Introduction

> 版本基线：**Lettuce 6.8.2**。本篇讲 Lettuce 的三层可观测能力：事件总线、延迟指标、分布式追踪。命令通道见 [Channel](/docs/CS/DB/Redis/lettuce/Channel.md)，超时与断连见 [Timeout](/docs/CS/DB/Redis/lettuce/Timeout.md)。

先给结论：**Lettuce 是三客户端里唯一内置"命令级延迟"和"OpenTelemetry 追踪"的**。Jedis 只有池的 JMX，Redisson 基本没有——这个差异应该在选型时被明确计入，而不是等出故障时才补埋点。

## Event Bus

`DefaultEventBus` 是内置的事件发布器，事件按包分五类：

| 包 | 事件 | 典型用途 |
| :-- | :-- | :-- |
| `connection` | 连接建立/断开 | 断连风暴、重连次数 |
| `cluster` | `ClusterTopologyChangedEvent`、`AdaptiveRefreshTriggeredEvent` | 拓扑变化与刷新触发 |
| `command` | 命令相关事件 | 命令生命周期观测 |
| `metrics` | 指标相关 | 延迟收集器自身的观测 |
| `jfr` | JFR 事件 | 低开销采样，可被 JFR 录制接受 |

两个配置决定它的行为：

| 配置 | 默认 | 说明 |
| :-- | :-- | :-- |
| `EventPublisherOptions.emitInterval` | 创建时指定（常用 10s） | 事件按周期批量发布，不是每条即时发 |
| 事件发布线程 | 独立单线程 | 订阅者的处理逻辑不能阻塞 |

"按周期批量"这一点很重要：订阅连接事件做告警时，**延迟至少一个周期**。不要用它做秒级检测。

## Latency Metrics

两代实现并存：

| 实现 | 类 | 状态 |
| :-- | :-- | :-- |
| 内置收集器 | `CommandLatencyCollector` / `DefaultCommandLatencyCollector` | 传统方案，读 `getLatencyMetrics()` 拿百分位 |
| Micrometer | `MicrometerCommandLatencyRecorder` + `MicrometerOptions` | 推荐，接 Micrometer 注册表 |

`CommandMetrics` 按 `CommandLatencyId`（命令名 + 本地/远端地址）分组，能区分"同一个命令打到不同节点"的延迟差异——排查"只有一个节点慢"这类问题时，这是关键维度。

默认是关闭的。开启方式：

```java
ClientResources resources = ClientResources.builder()
    .commandLatencyRecorder(
        new MicrometerCommandLatencyRecorder(meterRegistry, MicrometerOptions.create()))
    .tracing(MicrometerTracing.builder(observationRegistry).build())
    .build();

RedisClient client = RedisClient.create(resources, "redis://localhost:6379");
```

要注意收集本身的成本：每个命令都要记时间戳并进 histogram，高 QPS 下不是零成本。按需开、按维度收（`MicrometerOptions` 可以只保留需要的百分位）。

## Tracing

`tracing` 包把每次命令包成一个 `RedisObservation`：

| 类 | 角色 |
| :-- | :-- |
| `RedisObservation` / `LettuceObservationContext` | 观测语义：命令名、地址、耗时 |
| `DefaultLettuceObservationConvention` | 命名与标签约定 |
| `MicrometerTracing` | 桥到 Micrometer Tracing（OpenTelemetry / Brave 后端） |
| `BraveTracing` | 直连 Brave |
| `NoOpTracing` | 关闭 |

它与 Micrometer 指标共享 `ClientResources`：指标回答"多慢"，追踪回答"慢在哪一跳"。跨服务链路里 Lettuce 的 span 会把"应用 → Redis"这一跳补上，是区分"应用慢"和"Redis 慢"的直接证据。

## Client Identity

握手完成后 `RedisHandshake.postHandshake` 会发一条 `CLIENT SETINFO lib-name`（值为 Lettuce 的库名与版本），以及 lib-ver。

这让 `CLIENT LIST` 能直接看出连上来的是谁：

```text
id=12 addr=10.0.0.5:51234 ... cmd=client|setinfo lib-name=Lettuce lib-ver=6.8.2.Final
```

三客户端对比：Jedis 用 `ClientSetInfoConfig` 控制是否发 `SETINFO`（可关），Lettuce 默认发，Redisson 通常只设 `clientName`。排查"谁在打满连接"时这是第一手证据。

## Connection Pools

Lettuce 的池是**可选的**（多路复用本身不需要池），两套：

| 支持类 | 底层 | 形态 |
| :-- | :-- | :-- |
| `ConnectionPoolSupport.createGenericObjectPool` | commons-pool2 | 同步阻塞借还 |
| `AsyncConnectionPoolSupport.createBoundedObjectPool` | `BoundedAsyncPool`（6.3+） | 异步借还，无阻塞 |

`BoundedPoolConfig` 默认 `maxTotal = 8`、`maxIdle = 8`；`BasePoolConfig` 的 `testOnCreate/Acquire/Release` 默认全为 false。

异步池的价值在"借连接"这一步不阻塞线程：同步池在耗尽时会阻塞调用线程，异步池返回一个不完成的 `CompletableFuture`。高并发 + 池较小的场景差别明显。

## Client-side Caching

`support/caching` 是 RESP3 的客户端缓存（tracking）实现：

| 类 | 作用 |
| :-- | :-- |
| `ClientSideCaching` | 入口，`enable(connection, codec, TrackingArgs)` |
| `CacheFrontend` | 读路径拦截，命中直接返回 |
| `DefaultRedisCache` / `MapCacheAccessor` | 本地缓存与存取抽象 |

`ClientSideCaching.enable` 内部会发 `CLIENT TRACKING`，失效通知通过 [Channel](/docs/CS/DB/Redis/lettuce/Channel.md) 里那条 push 帧分支送达。

要注意它的一致性边界：失效通知是**异步且可能丢失**的（断连期间的通知不会补发），所以只适合"能容忍短暂陈旧"的读多写少数据。把它当强一致缓存用，会在网络抖动后看到长期脏读。

## Failure Modes

| 现象 | 根因 | 处置 |
| :-- | :-- | :-- |
| 指标里没有命令延迟 | 收集器默认未开 | 装 `MicrometerCommandLatencyRecorder` |
| 告警总是晚一步 | 事件按 `emitInterval` 批量发 | 缩短周期，或改用指标告警 |
| 追踪里 Redis 那跳缺失 | 未装 `MicrometerTracing`/`BraveTracing` | 在 `ClientResources` 里配置 |
| 客户端缓存脏读 | 失效通知丢失（断连） | 缩短 TTL，或只在容忍陈旧的场景用 |
| 同步池借连接阻塞业务线程 | commons-pool2 阻塞语义 | 换 `AsyncConnectionPoolSupport` |
| 看不出谁占满连接 | 未设标识 | Lettuce 默认发 `SETINFO`，检查是否被关 |

## Links

- [Lettuce 枢纽页](/docs/CS/DB/Redis/Lettuce.md)
- [Channel（push 帧与客户端缓存）](/docs/CS/DB/Redis/lettuce/Channel.md)
- [Timeout（断连事件与重连）](/docs/CS/DB/Redis/lettuce/Timeout.md)
- [Cluster（拓扑变化事件）](/docs/CS/DB/Redis/lettuce/Cluster.md)
- [monitoring（服务端侧观测）](/docs/CS/DB/Redis/monitoring.md)

## References

1. [Lettuce 指标与追踪](https://lettuce.io/core/release/reference/#_metrics)
2. [Micrometer Tracing](https://micrometer.io/docs/tracing)
3. [Redis 客户端缓存](https://redis.io/docs/latest/develop/clients/client-side-caching/)
