## Introduction

> 版本基线：**Jedis 7.5.2**。本篇讲集群：槽缓存长什么样、一条命令遇到重定向后怎么走、管道和跨槽命令的边界。单连接的建连与超时见 [Connection](/docs/CS/DB/Redis/jedis/Connection.md)，槽迁移的服务端流程见 [cluster](/docs/CS/DB/Redis/cluster.md)。

Jedis 的集群实现有个很朴素的设计：**16384 个槽位就是 16384 个数组下标**。没有区间树，没有二分查找，取连接是一次 `slots[slot]`。代价是每次拓扑变化要整体换血，收益是路由路径极短且可预测。

## The Slot Cache

![JedisCluster 的槽缓存与重试机](/docs/CS/DB/Redis/img/jedis-cluster-retry.svg)

图读法：上半是缓存的数据结构与三把锁的分工，下半是一条集群命令的四类结局；底部两行区分"次数用完"和"时间用完"这两种不同的失败。

`JedisClusterInfoCache` 的字段构成一张完整的路由表：

| 字段 | 类型 | 作用 |
| :-- | :-- | :-- |
| `slots` | `ConnectionPool[16384]` | 槽 → 主节点池，路由的直接依据 |
| `slotNodes` | `HostAndPort[16384]` | 槽 → 地址，重定向与日志用 |
| `replicaSlots` | `List<ConnectionPool>[16384]` | 槽 → 副本池列表，读副本用 |
| `nodes` / `primaryNodesCache` | `Map<String, ConnectionPool>` | 地址 → 池，避免重复建池 |

锁的分工是这套设计的关键：

| 锁 | 保护什么 | 效果 |
| :-- | :-- | :-- |
| 读写锁（`rwl`） | `slots` / `slotNodes` / `nodes` 的读写 | 读连接走读锁，换血走写锁 |
| `rediscoverLock` | 拓扑重建过程本身 | **同一时刻只有一条线程拉 `CLUSTER SLOTS`**，其余阻塞等待 |

`rediscoverLock` 决定了集群抖动时的形态：不是所有线程一起去问集群（那会把 `CLUSTER SLOTS` 打成风暴），而是所有线程堆在锁上排队。所以**看到线程堆栈里大量 `rediscoverLock`，说明拓扑在反复失效，而不是网络断了**。

## Redirection and Retry

`ClusterCommandExecutor` 的循环结构很简单，但每个分支的行为不同：

| 结局 | 处置 | 副作用 |
| :-- | :-- | :-- |
| 成功 | 返回结果 | 连接在 `finally` 里归还（broken 则销毁） |
| `MOVED` | 记下 `redirect`，下一轮连目标节点 | **刷新槽缓存**（`renewSlotCache`） |
| `ASK` | 先向目标节点发 `ASKING`，再发原命令 | 只影响这一条，不改缓存 |
| 连接异常 | 连续失败计数 +1，退避后重试 | 连续失败达到阈值时会重置 `redirect` |

退避公式值得单独写出来：

```text
sleepMillis = 剩余预算 / attemptsLeft²   （不超过 millisLeft / attemptsLeft² 的上界）
```

不是指数退避，而是**越到后面间隔越短**。设计意图明确：时间不多了，快点把剩下的次数用完，好尽早把失败返回给调用方。

两道硬约束：

- `maxAttempts = 5`（`JedisCluster.DEFAULT_MAX_ATTEMPTS`）
- `maxTotalRetriesDuration`：总预算，默认按 `timeout × maxAttempts` 推算

所以"`No more cluster attempts left`"有两种含义：次数用完，或 `deadline` 已过（后者报 "Cluster retry deadline exceeded"）。前者说明槽在持续变化，后者说明单次命令本身就慢——处置完全不同：前者查集群收敛状态，后者查慢命令。

写完超时重试必须补一句：**重试意味着命令可能被执行多次**。`MOVED`/`ASK` 只会在命令未执行时发生（服务端在解析阶段就返回重定向），但连接异常的重试无法区分"没发出去"和"发出去了回包丢了"。写命令要幂等。

## Replica Reads

读副本不是开关，而是三个条件同时满足：

1. `readOnlyForRedisClusterReplicas` 打开（否则不发 `READONLY`）
2. 命令被判定为只读（`CommandFlagsRegistry` 的 `READONLY` flag）
3. 该槽有副本池（`replicaSlots[slot]` 非空）

第一条容易被漏：`READONLY` 是**逐连接**发的（见 [Connection](/docs/CS/DB/Redis/jedis/Connection.md) 的初始化命令链），新建的连接若没走标准初始化路径，就会静默退化成读主节点。

第二条解释了为什么"我明明配了读副本，某些命令还是打到主节点"：写命令、以及被标记为 `MOVABLEKEYS` 或未标记只读的命令，永远不会发副本。

## Pipelines in Cluster

`ClusterPipeline` 继承 `MultiNodePipelineBase`，与单机 `Pipeline` 的差别只在"按节点分组"：

| 环节 | 单机 | 集群 |
| :-- | :-- | :-- |
| 追加命令 | 写入唯一输出流 | 按槽算出节点，写进该节点的流 |
| `sync()` | 读 n 条回包 | **每个节点各读各的**，再按命令顺序拼回结果 |
| 原子性 | 无 | 无（不同节点不可能有共同事务） |

集群管道的正确用法是"批量但不同槽"的场景（如批量预热缓存）。要原子就必须让 key 落在同一槽——`{hashtag}` 是唯一可靠手段，否则 `MULTI` 直接报跨槽错误。

## Cross-slot

| 命令 | 集群下行为 |
| :-- | :-- |
| `MGET` / `MSET` / `DEL` 多 key | Jedis 侧拆成按槽分组的多次调用 |
| `SUNION` / `SINTERSTORE` 多 key | 必须同槽，否则 `CROSSSLOT` |
| Lua（`EVAL`） | `KEYS` 必须同槽 |
| 事务 `MULTI` | 所有 key 必须同槽 |

这条约束在"从单机迁集群"时最容易爆：单机跑得好好的 Lua 脚本，迁过去就报 `CROSSSLOT`。改造手段只有两种——给 key 加统一的 `{tag}`，或把脚本拆成多次调用并在应用层保证顺序。

## Sentinel

哨兵只解决"找主节点"这一件事：

| 版本 | 形态 | 状态 |
| :-- | :-- | :-- |
| `JedisSentinelPool` | 池内部通过哨兵查主节点，切主后重建池 | **7.x 已 `@Deprecated`** |
| `RedisSentinelClient` | 新门面，走 builder | 推荐 |

两种形态的共同限制：**切换窗口内在途命令会失败**，业务侧必须能重试。哨兵不提供读写分离，要读副本得自己按 `SENTINEL replicas` 的结果建池。

## Failure Modes

| 现象 | 根因 | 证据 |
| :-- | :-- | :-- |
| `No more cluster attempts left` 频繁 | 槽在持续变化 | 集群 `CLUSTER INFO` 的 `cluster_state`、迁移中的槽数 |
| `Cluster retry deadline exceeded` | 单次命令慢，预算被一条命令吃光 | `SLOWLOG`，`timeout` 设置 |
| 大量线程阻塞在同一处 | `rediscoverLock` 排队 | 线程栈里集中在 `renewSlotCache` |
| 读请求不走副本 | 缺 `READONLY` 或命令非只读 | `CLIENT LIST` 的 `flags` 列 |
| `CROSSSLOT` | key 跨槽 | 检查 `{hashtag}` 是否统一 |
| 切主后短时全失败 | 池随主节点重建 | 业务侧重试 + 哨兵事件监控 |

## Links

- [Jedis 枢纽页](/docs/CS/DB/Redis/Jedis.md)
- [Connection（建连初始化与 broken）](/docs/CS/DB/Redis/jedis/Connection.md)
- [Pool（每节点一个池）](/docs/CS/DB/Redis/jedis/Pool.md)
- [Commands（命令 flags 与只读判定）](/docs/CS/DB/Redis/jedis/Commands.md)
- [cluster（槽、迁移与重定向的服务端视角）](/docs/CS/DB/Redis/cluster.md)

## References

1. [Redis Cluster 规范](https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/)
2. [redis/jedis](https://github.com/redis/jedis)
3. [CLUSTER SLOTS](https://redis.io/docs/latest/commands/cluster-slots/)
