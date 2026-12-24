## Introduction

> 版本基线：**Jedis 7.5.2**、**Lettuce 6.8.2**、**Redisson 4.6.1**；服务端 Redis 8.12.2。三个客户端各自的源码级细节见三个枢纽页 [Jedis](/docs/CS/DB/Redis/Jedis.md)、[Lettuce](/docs/CS/DB/Redis/Lettuce.md)、[Redisson](/docs/CS/DB/Redis/Redisson.md)；Jedis 与 Lettuce 各拆四册（Connection/Pool/Cluster/Commands 与 Channel/Timeout/Cluster/Observability），本页只做横向对照，不重复纵向拆解。

一句话结论：**默认选 Lettuce；要把连接与超时握在手里选 Jedis；要分布式协调能力选 Redisson**。三者不是替代关系，同一应用里各管一类流量是常见且合理的。

但选型不能只凭一句口号——真正决定线上表现的，是下面四组默认值的差异：协议、超时、失败语义、连接数公式。

![三个客户端的结构性差异](img/client-decision.svg)

图读法：三张卡片各写三行——连接模型、超时与重试、失败语义；中间是连接数估算公式，这是三者最容易被算错的一项；底部按三个问题给出结论，并指出两种应当避免的搭配。

## Connection Model

| 维度 | Jedis | Lettuce | Redisson |
| :-- | :-- | :-- | :-- |
| IO 模型 | BIO，同步阻塞 | Netty NIO | Netty NIO |
| 连接对象线程安全 | 否 | 是 | 是 |
| 并发上限 | 池内连接数 | 单连接在途命令数 | 单连接多路复用 + 可选连接池 |
| 队头阻塞 | 无（每条命令独占连接） | 有（回包按序配对） | 有（同 Lettuce） |
| 一条连接跑阻塞命令 | 可以，但要独占 | 会阻塞同连接全部请求 | 由专用连接池承接 |

前两行的差异决定了并发模型：Jedis 用"多连接"换并发，Lettuce/Redisson 用"单连接多路复用"换连接数。第四行是 Lettuce 的使用前提——**阻塞命令、Pub/Sub 必须分连接**，否则一条 `BLPOP` 会把整条连接堵住。

## Defaults That Bite

| 默认项 | Jedis | Lettuce | Redisson |
| :-- | :-- | :-- | :-- |
| 协议版本 | RESP2 | **RESP3** | RESP2 |
| 命令超时 | 2s（socket 读超时） | **60s**（客户端定时器） | 3s（`timeout`） |
| 连接超时 | 2s | 10s | 10s |
| 失败后重试 | 无（集群重定向除外） | 默认不重放 | **4 次**，默认抖动退避 1~2s |
| 在途队列上限 | 1（同步一进一出） | **无界**（`Integer.MAX_VALUE`） | —（无显式上限） |
| 池默认大小 | 8 | 8（需要时才建池） | 64（`connectionPoolSize`） |
| 拓扑刷新 | 收到 `MOVED` 时刷新 | **默认关闭**，需显式启用 | 集群 `scanInterval` 5s 定时扫 |

三处最容易踩的坑都在表里：

- **超时相差 30 倍**。Jedis 的 2 秒对阻塞命令是致命的；Lettuce 的 60 秒让"卡住"很难被及时发现。两边都要按命令最坏耗时重设。
- **Lettuce 的队列无界**。上游 QPS 超过 Redis 处理能力时，内存会先于错误爆掉，必须显式设 `requestQueueSize`。
- **Lettuce 的拓扑刷新默认关**。集群扩容后持续报 `MOVED`，重启应用就好——这就是没开周期刷新。

## Failure Semantics

这一组差异比性能更重要，因为它决定"超时之后你用不用重试"。

| 问题 | Jedis | Lettuce | Redisson |
| :-- | :-- | :-- | :-- |
| 命令超时后连接怎样 | 判为损坏，**销毁** | **保留**，迟到的回包按序丢弃 | 保留，按配置重试 |
| 超时后命令是否可能已生效 | 可能 | 可能 | 可能 |
| 断连期间的新命令 | 借连接失败，抛异常 | 默认**排队**，重连后发出 | 排队并重试 |
| 投递语义 | at-most-once | at-most-once（可配重放） | **at-least-once**（脚本多不重试） |
| 重试放大风险 | 低（不重试） | 低（不重放） | **高**（4 次 × 4 步） |

结论很直接：**Redisson 的重试最强，也最需要幂等**。它默认会重试 4 次，非幂等写命令在有网络抖动时会重复执行；这也是它内部对关键脚本用不重试版本的原因。

Jedis 的销毁式超时则是另一种代价：一次超时换来一次建连（TCP + TLS + AUTH），"偶尔超时后延迟整体抬高"就是连接被批量重建的表现。

## Capability Matrix

| 能力 | Jedis | Lettuce | Redisson |
| :-- | :-- | :-- | :-- |
| 原生命令覆盖 | 全（代码生成） | 全 | 大部分（部分走对象 API） |
| 管道 | `Pipeline` | `Batch` / `flushCommands` | `RBatch`（四档执行模式） |
| 事务 | `Transaction`（`MULTI`） | `MULTI` + `Batch` | `RTransaction` |
| Pub/Sub | 需独占连接 | 需独占连接 | `RTopic` / 可靠主题（Stream） |
| 阻塞命令 | 7.x 按 `BLOCKING` flag 自动放宽超时，连接仍被独占 | 需专用连接 | 专用连接池 |
| 集群 / 哨兵 | 支持 | 支持（拓扑刷新需配） | 支持（定时扫描） |
| 客户端缓存 | `@Experimental` | `ClientSideCaching` | `RMapCache` 本地缓存六枚举 |
| 分布式锁 / 信号量 / 限流 | 无 | 无 | 有 |
| 分布式集合 / 延迟队列 | 无 | 无 | 有 |
| 优先级队列 / 原子对象 | 无 | 无 | 有 |

前六行三者都能做，差别在易用性；后四行是 Redisson 独有的领域——它本质上是"用 Redis 实现的一层分布式数据结构库"，客户端属性只是副产品。

## Observability

混合部署时这条差异最容易被低估：**故障复盘时能不能自证"慢在客户端还是慢在 Redis"**。

| 维度 | Jedis | Lettuce | Redisson |
| :-- | :-- | :-- | :-- |
| 命令级延迟 | 无 | 内置收集器 + `MicrometerCommandLatencyRecorder` | 无 |
| 连接池指标 | commons-pool2 JMX（`NumActive`/`NumWaiters`/evictor 计数） | 需自行接池的 JMX 或 Micrometer | 无内置，靠监听器 |
| 分布式追踪 | 无 | `RedisObservation`（Micrometer / Brave） | 无 |
| 事件总线 | 无 | `DefaultEventBus`（连接/集群/JFR） | 连接与拓扑监听器 |
| 客户端标识 | `ClientSetInfoConfig` 可控，可关 | 默认发 `CLIENT SETINFO lib-name`/`lib-ver` | 可设 `clientName` |

三者最终都要回到服务端取证（`CLIENT LIST`、`INFO commandstats`、`SLOWLOG`，见 [monitoring](/docs/CS/DB/Redis/monitoring.md)）；差别在客户端侧能否提供对照数据。用 Jedis 时要提前把池 JMX 接出来，用 Redisson 时别指望有命令级延迟——这两条决定了大促前要不要额外埋点。

## Connection Math

连接数是容量规划的硬约束，三者的公式完全不同：

| 客户端 | 估算式 | 例：20 实例 × 3 主节点，池 8 |
| :-- | :-- | :-- |
| Jedis | 池大小 × 实例数 × 主节点数 | 480（每节点 160） |
| Lettuce | 实例数 × 节点数 + 专用连接 | 60 + 订阅/阻塞连接 |
| Redisson | 实例数 × 每节点池大小 | 1200（`connectionPoolSize` 64） |

Redisson 的默认池是 64，比另两个的 8 大一个量级——**它默认按"高并发"配，不按"省连接"配**。几十个实例就会把 `maxclients` 顶穿，这是从 Jedis 迁到 Redisson 时最常见的容量事故。

另有两类连接容易漏算：Pub/Sub 订阅（Redisson 每条连接默认挂 5 个频道）与阻塞命令专用连接。

## Same App, Two Clients

混用是合理做法，典型组合：

| 流量 | 用谁 | 理由 |
| :-- | :-- | :-- |
| 业务读写 | Lettuce | 连接少、Spring 生态默认 |
| 分布式锁 / 限流 | Redisson | 语义完整、带看门狗 |
| 批处理导入 | Jedis 或 `RBatch` | 管道简单直接 |
| 阻塞队列消费 | 独立 Jedis 连接 | 超时可控、不受队头阻塞影响 |

混用时只有一条纪律：**连接数合并核算**。两套客户端各自"看起来不多"，加起来就是 `maxclients` 的两倍。

## Migration Notes

| 迁移 | 必须先处理的事 |
| :-- | :-- |
| Jedis → Lettuce | 阻塞命令与 Pub/Sub 拆到专用连接；打开拓扑刷新；设 `requestQueueSize`；把 2s 超时改成按命令设定 |
| Jedis → Redisson | 把连接池从 8 调到 64 以下（按 `maxclients` 反算）；写操作幂等，或关掉重试；接受 RESP2 |
| Lettuce → Jedis | 并发模型从"一条连接多线程"变成"池大小即并发"，池要按并发重算 |
| 任一 → 混用 | 先算出合并连接数，再决定谁减量 |

从 Jedis 迁 Lettuce 时，**最容易被忽略的是"响应式/异步接口变了但语义没变"**：`RedisFuture` 超时后命令仍在连接上，重试仍有重复写风险，这一点与 Jedis 超时后销毁连接的行为不同。

## Choosing

| 如果你的情况是 | 选 |
| :-- | :-- |
| 新项目、Spring Boot、并发中高 | Lettuce，先把拓扑刷新与队列上限配好 |
| 命令式代码、要精确控制超时、连接数可控 | Jedis |
| 要锁、信号量、限流、本地缓存、延迟队列 | Redisson |
| 单实例低并发、排查要简单 | Jedis（一连接一命令，栈最直白） |
| 几百实例、连接数敏感 | Lettuce（连接数与 QPS 脱钩） |
| 已经在用 Jedis 且没出过问题 | 不必迁，先补 `minIdle` 与 `maxWait` |

## Links

- [Jedis](/docs/CS/DB/Redis/Jedis.md)
- [Lettuce](/docs/CS/DB/Redis/Lettuce.md)
- [Redisson](/docs/CS/DB/Redis/Redisson.md)
- [protocol（RESP2/RESP3 差异）](/docs/CS/DB/Redis/protocol.md)
- [cluster（槽迁移与重定向）](/docs/CS/DB/Redis/cluster.md)
- [monitoring（连接数与 CLIENT LIST）](/docs/CS/DB/Redis/monitoring.md)

## References

1. [redis/jedis](https://github.com/redis/jedis)
2. [redis/lettuce](https://github.com/redis/lettuce)
3. [redisson/redisson](https://github.com/redisson/redisson)
