## Introduction

> 版本基线：**Lettuce 6.8.2**。本篇讲集群模式：拓扑从哪来、过期后怎么刷、"自适应刷新"到底是什么条件触发的。命令通道见 [Channel](/docs/CS/DB/Redis/lettuce/Channel.md)，槽与迁移的服务端视角见 [cluster](/docs/CS/DB/Redis/cluster.md)。

与 Jedis"16384 个数组下标"不同，Lettuce 的槽映射是**按节点分区 + 共享拓扑视图**：连接按节点池化，槽到节点的映射由 `ClusterPartitionParser` 解析 `CLUSTER NODES`/`CLUSTER SLOTS` 得到，供 `ClusterDistributionChannelWriter` 选择连接。

## Topology Refresh

![Lettuce 集群拓扑刷新的三条路径](/docs/CS/DB/Redis/img/lettuce-topology.svg)

图读法：左侧三条刷新路径并排，其中周期刷新与自适应触发器默认都是关/空——真正默认生效的只有"命令失败后按动态刷新源重建"这一条；右侧五步是 `MOVED` 之后的完整动作序列。

三条刷新路径的默认状态是这套设计里最容易被误读的部分：

| 路径 | 默认 | 配置项 |
| :-- | :-- | :-- |
| 周期刷新 | **关闭** | `periodicRefreshEnabled(false)`，周期本身默认 60s |
| 自适应触发器 | **空集** | `adaptiveRefreshTriggers(emptySet())`，自适应超时默认 30s |
| 命令失败触发 | **开启** | `dynamicRefreshSources(true)` |

也就是说开箱即用的行为是：**平时不刷拓扑，只有命令失败（重定向、未知节点、未覆盖槽、持续重连）才刷**。想让拓扑变化被主动发现，必须显式打开周期刷新或注册触发器。

## Adaptive Triggers

五个触发器枚举，都需要显式注册：

| 触发器 | 什么时候发 | 成本 |
| :-- | :-- | :-- |
| `MOVED_REDIRECT` | 收到 `MOVED` | 低，重定向本就意味着视图过期 |
| `ASK_REDIRECT` | 收到 `ASK` | 低，但迁移期会密集触发 |
| `PERSISTENT_RECONNECTS` | 同一节点反复重连 | 中，`refreshTriggersReconnectAttempts` 默认 5 次后触发 |
| `UNCOVERED_SLOT` | 命令落在没有主节点的槽 | 低，说明视图缺片 |
| `UNKNOWN_NODE` | 遇到未在视图中的节点 | 低，扩容后的典型症状 |

触发器不是直接刷，而是发一个 `AdaptiveRefreshTriggeredEvent`，由 `ClusterTopologyRefreshScheduler` 接收后决定是否真的刷（内部有自适应超时窗口，默认 30s，防止迁移期刷新风暴）。

`ASK_REDIRECT` 单独列出的理由：迁移期每个 key 都可能 `ASK`，若把它也当刷新信号又不加窗口限制，会变成"每个请求刷一次拓扑"。这解释了自适应超时窗口存在的必要性。

## Redirect Handling

`ClusterCommand` 是包装类，携带 `executionLimit`（来自 `maxRedirects`，默认 5）：

| 回包 | 动作 |
| :-- | :-- |
| 正常 | 完成命令 |
| `MOVED` | 更新槽映射，在新节点重发，`executionLimit--` |
| `ASK` | 不发 `ASKING` 就不重发；发了才在新节点重发，同样 `executionLimit--` |
| 限额耗尽 | 抛 `RedisCommandExecutionException`（重定向过多） |

`MOVED` 之后的五步（图中的右侧序列）：解析目标地址 → 更新本地槽映射 → 必要时建新连接 → 重发命令 → 用尽限额则失败。

`ASK` 与 `MOVED` 的差别只有一处：**`ASK` 不更新本地槽映射**，因为那个槽还没迁完。所以迁移期的读请求会反复 `ASK`（每条都多一次往返），而不会把视图改坏。

## Batch and Slot Intent

管道/批量在集群里必须按节点分组：

| 结构 | 作用 |
| :-- | :-- |
| `SlotIntent` | 记录每条命令的目标槽 |
| `ClusterDistributionChannelWriter` 的批量路径 | 按 `SlotIntent` 分区到各节点 |

与 Jedis 一样，**跨节点的批量没有原子性**。要原子就只能 `{hashtag}` 到同槽，见 [Jedis 的 Cross-slot 一节](/docs/CS/DB/Redis/jedis/Cluster.md)。

## Cluster Options

| 配置 | 默认 | 影响 |
| :-- | :-- | :-- |
| `maxRedirects` | 5 | 单条命令最多重定向几次 |
| `validateClusterNodeMembership` | true | 拒绝发往不在视图中的节点 |
| `closeStaleConnections` | true | 刷新后关闭已失效节点的连接 |
| `refreshClusterView` | **false** | 不等视图过期就重建 |
| `dynamicRefreshSources` | true | 刷新时可向发现的任意节点要视图 |

`validateClusterNodeMembership` 与 `dynamicRefreshSources` 是一对需要一起想的开关：前者限制"能不能发"，后者决定"向谁要视图"。生产上两者保持默认基本正确；把 `validate` 关掉会让故障节点收到请求（表现为莫名其妙的超时而非明确的重定向失败）。

## Sentinel

哨兵不是集群，是两个不同的拓扑来源：

| 模式 | 入口 | 拓扑来源 |
| :-- | :-- | :-- |
| Cluster | `RedisClusterClient` | `CLUSTER NODES` / `CLUSTER SLOTS` |
| Sentinel | `connectSentinel` + `StatefulRedisSentinelConnection` | `SENTINEL get-master-addr-by-name` 等命令 |

哨兵模式下 Lettuce 不替你建"主从池"：`connectSentinel` 给你的是与哨兵对话的连接，主节点地址要自己查、自己建客户端、自己处理切换。这一点与 Jedis 的 `JedisSentinelPool` 思路相反（后者把切换包进池里），迁移时要意识到责任边界变了。

## Failure Modes

| 现象 | 根因 | 证据 |
| :-- | :-- | :-- |
| 扩容后长时间有请求失败 | 周期刷新与触发器都默认关 | 拓扑事件里长期没有 `ClusterTopologyChangedEvent` |
| 迁移期 QPS 掉一半 | 每条命令多一次 `ASK` 往返 | 慢日志里成对出现 `ASKING` |
| 重定向过多异常 | `maxRedirects` 用尽 | 拓扑持续不稳定，先治集群 |
| 刷新风暴 | 触发器注册过全，窗口又被调小 | 拓扑刷新次数指标 |
| 切主后短时全失败 | 视图未刷新 | 依赖重定向或开周期刷新 |

## Links

- [Lettuce 枢纽页](/docs/CS/DB/Redis/Lettuce.md)
- [Channel（命令如何进连接）](/docs/CS/DB/Redis/lettuce/Channel.md)
- [Timeout（断连与重连）](/docs/CS/DB/Redis/lettuce/Timeout.md)
- [Observability（拓扑变化事件）](/docs/CS/DB/Redis/lettuce/Observability.md)
- [cluster（槽、迁移与故障转移）](/docs/CS/DB/Redis/cluster.md)

## References

1. [Lettuce 集群文档](https://lettuce.io/core/release/reference/#_cluster)
2. [redis/lettuce](https://github.com/redis/lettuce)
3. [Redis Cluster 规范](https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/)
