## Introduction

> 版本基线：**Jedis 7.5.2**。本篇讲 7.x 最结构性的一次改动：命令不再是手写的，而是从 Redis 的命令表**代码生成**。这决定了 key 位置、只读判定、阻塞判定、以及管道与集群能不能复用同一套定义。

之所以值得单独成篇：这些元数据不进业务代码，却在暗中决定路由、复制、超时与跨槽行为。升级大版本时"什么都没改却坏了"，多半就坏在这里。

## Generated Artifacts

| 生成物 | 规模 | 内容 |
| :-- | :-- | :-- |
| `CommandObjects` | 5000+ 行 | 每个命令的参数构造器与返回类型 |
| `PipeliningBase` | 5000+ 行 | 每个命令的管道版本（返回 `Response`） |
| `ClusterCommandObjects` / `ClusterCommandArguments` | 数百行 | 集群场景下的 key 抽取与分槽 |
| `CommandFlagsRegistry` | 接口 | 命令 → flags 的映射 |

这套东西的存在意义：**同一个命令定义，同时喂给单机、管道、集群、事务四个执行面**。手写时代它们是四份代码，四个地方各错各的。

## Flags

`CommandFlagsRegistry` 把 Redis 自己的命令 flags 搬进客户端，成员包括：

| flag | 含义 | 谁在用 |
| :-- | :-- | :-- |
| `READONLY` / `WRITE` | 是否修改数据 | 副本路由判定 |
| `BLOCKING` | 命令可能阻塞客户端 | **临时切换 `SO_TIMEOUT`** |
| `MOVABLEKEYS` | key 位置不固定 | 集群分槽时保守处理 |
| `DENYOOM` / `ADMIN` / `PUBSUB` | 内存、管理、订阅类 | 权限与代理层校验 |
| `FAST` | O(1) 复杂度 | 客户端侧做批量决策时的参考 |
| `NO_AUTH` / `ASKING` / `STALE` | 特殊状态相关 | 连接状态机 |
| `SKIP_MONITOR` / `SKIP_SLOWLOG` | 不进 MONITOR / SLOWLOG | 观测口径 |

其中 `BLOCKING` 是 7.x 一个实打实的正确性收益：`BLPOP` 这类命令不再靠人工名单识别，`CommandArguments.isBlocking()` 查的就是这个标记，进而触发 [Connection](/docs/CS/DB/Redis/jedis/Connection.md) 里的 `setTimeoutInfinite()`。

`READONLY` 则是读副本的唯一判据。它和"命令名看起来像读"不是一回事：某些命令读数据但标记为 `WRITE`（因为可能写 AOF 或被复制），这类命令永远不会被发到副本——这解释了"配了读副本，某些查询还是打主节点"。

## Key Positions

`CommandKeyArgumentPreProcessor` 负责从参数里抽出 key 的位置，供两处使用：

- 集群分槽：算出 slot，再选池
- 客户端缓存：算出要跟踪的 key

它同时也是 `MOVABLEKEYS` 存在的理由：像 `ZADD`、`EVAL`、`SORT` 这类命令的 key 位置依赖参数内容，无法静态确定，只能逐个命令写规则。

## Modules

7.x 把模块命令做成了独立包，与核心命令分离：

| 包 | 类数 | 覆盖 |
| :-- | --: | :-- |
| `search` | 31 | `FT.CREATE`/`FT.SEARCH`/`FT.AGGREGATE` 及 `SearchProtocol` 定义 |
| `timeseries` | 22 | `TS.CREATE`/`TS.ADD`/`TS.RANGE` 等 |
| `json` | 9 | `JSON.SET`/`JSON.GET`/`JSONPATH` 相关 |
| 向量相关 | 若干响应类型 | `VADD`/`VSIM` 的结果解析（`RawVector`、`VSimScoreAttribs`） |

这意味着用 Jedis 时不需要自己拼 `sendCommand` 就能用模块能力——但也要注意：**模块命令不走核心的 flags 表**，它们的分槽与只读判定由 `SearchProtocol` 一类独立定义，行为可能与核心命令不一致。

## Protocol Switching

`CommandObjects` 是**按协议构造**的：`Pipeline` 在创建时会从连接读出协议并重建命令对象。原因是 RESP3 改了回包类型：

| 命令 | RESP2 回包 | RESP3 回包 |
| :-- | :-- | :-- |
| `HGETALL` | 扁平数组 | map |
| `CONFIG GET` | 扁平数组 | map |
| `ZSCORE` | 字符串 | double |
| `XPENDING` | 数组 | 结构化 |

所以同一个 `Pipeline` 不能跨协议混用，`CommandObjects` 也不能在 RESP2 的解析器上读 RESP3 的字节。切协议是个"全链路"动作，不只是 `HELLO 3` 一条命令。

## Replica Routing

只读路由的判定链是元数据驱动的：

```text
commandObject.getArguments() → flags 含 READONLY?
    → 是：provider.getReplicaConnection(args) → 该槽的副本池
    → 否：provider.getConnection(args)        → 该槽的主节点池
```

三个前提缺一不可：连接上发过 `READONLY`、命令标记只读、该槽有副本池。任一缺失就静默回落主节点——**这是"读副本看起来没生效"的唯一原因**，没有第二种。

## Failure Modes

| 现象 | 根因 | 处置 |
| :-- | :-- | :-- |
| 升级后 key 位置算错、命令打错节点 | 大版本改变了 key 位置元数据 | 升级时核对 `ClusterCommandArguments` 行为，别只跑连通性测试 |
| RESP3 下解析异常 | 命令对象与连接协议不一致 | 统一走标准初始化路径，别手工换协议 |
| 自写 executor 的只读判定失效 | 依赖了私有 flags 实现 | 用公开的 `CommandFlagsRegistry`，不要反射内部类 |
| 模块命令分槽错误 | 模块协议的 key 定义与核心不一致 | 手动指定 key 或用 `{hashtag}` |
| 阻塞命令超时异常 | 依赖了手写名单而非 `BLOCKING` 标记 | 走 `CommandObjects` 构造命令，别裸拼参数 |

## Links

- [Jedis 枢纽页](/docs/CS/DB/Redis/Jedis.md)
- [Connection（`BLOCKING` 如何切换超时）](/docs/CS/DB/Redis/jedis/Connection.md)
- [Cluster（`READONLY` 与副本路由）](/docs/CS/DB/Redis/jedis/Cluster.md)
- [command（Redis 侧的命令元数据与 flags）](/docs/CS/DB/Redis/command.md)
- [protocol（RESP3 的类型差异）](/docs/CS/DB/Redis/protocol.md)

## References

1. [Redis command flags](https://redis.io/docs/latest/commands/command/#flags)
2. [redis/jedis](https://github.com/redis/jedis)
3. [Redis JSON / Search / TimeSeries](https://redis.io/docs/latest/develop/data-types/)
