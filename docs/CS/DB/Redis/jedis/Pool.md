## Introduction

> 版本基线：**Jedis 7.5.2**。本篇讲连接池：默认值从哪来、借还时发生了什么、为什么"池耗尽"有五种截然不同的原因。连接本身的生命周期见 [Connection](/docs/CS/DB/Redis/jedis/Connection.md)。

先给结论：**Jedis 没有自己的池**。`ConnectionPool` 只是 `Pool` 的子类，`Pool` 直接继承 commons-pool2 的 `GenericObjectPool`。所以池的每一个默认值都是 commons-pool2 的默认值，Jedis 只做了两件事——把异常翻译成人话，以及在借出时打上"我属于哪个池"的标记。

## Where the Defaults Come From

| 参数 | commons-pool2 默认 | `ConnectionPoolConfig` 覆盖 | 后果 |
| :-- | :-- | :-- | :-- |
| `maxTotal` | 8 | 不变 | 并发超过 8 开始排队 |
| `maxIdle` | 8 | 不变 | 空闲连接不超过 8 |
| `minIdle` | 0 | 不变 | **空闲时缩到 0** |
| `maxWait` | -1 | 不变 | 借不到就**无限阻塞** |
| `blockWhenExhausted` | true | 不变 | 池满时阻塞而非立即失败 |
| `testOnCreate` / `testOnBorrow` / `testOnReturn` | false | 不变 | 借出的不一定是活的 |
| `testWhileIdle` | false | **true** | 空闲检测会 `PING` |
| `timeBetweenEvictionRuns` | -1（不开线程） | **30s** | 检测周期 |
| `minEvictableIdleTime` | 30min | **60s** | 空闲多久可回收 |
| `numTestsPerEvictionRun` | 3 | **-1（全部）** | 一轮测完所有空闲连接 |
| `jmxEnabled` | true | 不变 | 池会注册 JMX MBean |

`ConnectionPoolConfig` 的四处覆盖是有意为之：把"空闲连接放久了变死连接"这件事交给定期 `PING` 处理，而不是在借出时增加延迟。这也解释了为什么 `testOnBorrow` 保持关闭——检测成本被挪到了后台线程。

## What Happens on Borrow and Return

`Pool.getResource()` 就是 `borrowObject()` 加一层异常翻译，但真正的行为差异在工厂回调里：

| 回调 | 实现 | 影响 |
| :-- | :-- | :-- |
| `makeObject` | `new Jedis(socketFactory, clientConfig)` | **借出时才建连**，构造池不建连接 |
| `activateObject` | 库号变了就补一次 `SELECT` | 防住"上一个用户切库后归还"的脏状态 |
| `passivateObject` | 空实现 | 归还时不做任何清理（不重置超时、不 `UNWATCH`） |
| `validateObject` | 目标地址未变 + 连接在 + `PING` 得 `PONG` | 空闲检测与 `testOnBorrow` 都调它 |
| `destroyObject` | 连接着就 `close()` | 销毁走的是 socket 关闭，不是归还 |

`passivateObject` 是空实现，这一条值得记住：**归还时不会 `UNWATCH`、不会复位 `SELECT`**（复位交给了下次 `activateObject`）、也不会清掉 `CLIENT REPLY` 之类的连接级状态。自己用裸命令把连接搞成怪状态，池不会替你收拾。

`validateObject` 里的 `PING` 是真实往返：`testWhileIdle` 开着时，每 30 秒会对所有空闲连接各发一次 `PING`。空闲连接多、实例多时这是一笔可观测的基线流量（`INFO commandstats` 里 `ping` 的 calls 会持续增长）。

## Pool Exhaustion

```text
Could not get a resource from the pool
  Caused by: java.util.NoSuchElementException: Timeout waiting for idle object
```

这句话只说明"在 `maxWait` 内没借到"，而 `maxWait` 默认是 -1——**默认配置下这条异常根本不会出现，线程会一直等**。所以看到它，说明有人把 `maxWait` 设成了正数，或者 `blockWhenExhausted` 被关掉了。

按代价从低到高排查：

| 方向 | 证据 | 处置 |
| :-- | :-- | :-- |
| 连接泄漏 | 活跃数只增不减，重启恢复 | 检查每次 `getResource()` 是否在 try-with-resources 内；管道/事务异常路径是否也 `close()` |
| 池太小 | 活跃长期贴 `maxTotal`，等待随 QPS 上升 | 按"并发 × 单命令耗时"重算 |
| 慢命令占连接 | `CLIENT LIST` 里个别连接 `idle=0` 且 `cmd` 长时间不变 | 找大 key / 慢查询，见 [monitoring](/docs/CS/DB/Redis/monitoring.md) |
| 建连慢 | `createdCount` 持续增长、`borrowedCount` 远大于它 | 查 TLS 握手、DNS、认证 |
| 空闲检测把连接测死 | `destroyedByEvictorCount` 陡增 | 检查网络是否静默断连（NAT 超时、LB 空闲回收） |

最后一类是"池自己在杀连接"：`testWhileIdle` + `PING` 失败会让 evictor 直接销毁连接。如果网络中间设备会静默丢连接，这个数字会很高，表现为"池一直在重建连接"。

## JMX

`jmxEnabled` 默认 true，commons-pool2 会为每个池注册 MBean，暴露 `NumActive`、`NumIdle`、`NumWaiters`、`CreatedCount`、`DestroyedByEvictorCount` 等指标。

这是 Jedis 唯一的"开箱指标"：**客户端本身没有命令级延迟统计**（这一点与 [Lettuce](/docs/CS/DB/Redis/lettuce/Observability.md) 相反）。所以用 Jedis 时，池的 JMX 加上 Redis 侧的 `INFO commandstats` / `SLOWLOG`，基本就是全部可观测面。

`NumWaiters` 尤其值得报警：它大于 0 就意味着有线程在等连接，而不是"可能等"。

## Warm-up

池构造时不建连接，`maxTotal` / `minIdle` 只是数字。第一次 `borrow` 发现池空才建连，所以冷启动后的一小段里每个新并发都要付一次完整初始化成本（TCP + TLS + HELLO + AUTH + SETNAME + SETINFO + SELECT）。

预热就是启动时按 `minIdle` 借出再归还：

```java
List<Jedis> warm = new ArrayList<>();
for (int i = 0; i < minIdle; i++) warm.add(pool.getResource());
for (Jedis j : warm) j.close();
```

它同时验证了三件事：Redis 可达、认证配置正确、TLS 参数没问题。比等第一笔业务请求时才发现要好。

注意预热之后池不会自动维持在 `minIdle`：只有开了 evictor（`timeBetweenEvictionRuns` > 0，`ConnectionPoolConfig` 默认就是 30s）才会补足空闲连接。用裸 `GenericObjectPoolConfig` 且 `timeBetweenEvictionRuns = -1` 时，`minIdle` 实际上不会被维持。

## Failure Modes

| 现象 | 根因 | 处置 |
| :-- | :-- | :-- |
| 线程卡在 `borrowObject` 不返回 | `maxWait = -1` + 池满 | 设正数 `maxWait`，把等待变成可观测的异常 |
| 高峰期一直新建连接 | `minIdle = 0` 且 evictor 把空闲全回收 | 设 `minIdle`，并确认 evictor 在跑 |
| 归还的连接带着脏状态 | `passivateObject` 空实现 | 自己复位库号/事务状态 |
| `ping` 命令量异常高 | `testWhileIdle` + 空闲连接多 | 减少空闲连接数，或加大检测周期 |
| 池的 `NumActive` 归零后又暴涨 | 连接被批量销毁 | 见 [Connection](/docs/CS/DB/Redis/jedis/Connection.md) 的 broken 一节 |

## Links

- [Jedis 枢纽页](/docs/CS/DB/Redis/Jedis.md)
- [Connection（建连初始化与 broken）](/docs/CS/DB/Redis/jedis/Connection.md)
- [Cluster（每节点一个池）](/docs/CS/DB/Redis/jedis/Cluster.md)
- [monitoring（CLIENT LIST 与慢查询）](/docs/CS/DB/Redis/monitoring.md)
- [三客户端选型对照](/docs/CS/DB/Redis/Clients.md)

## References

1. [commons-pool2 GenericObjectPool](https://commons.apache.org/proper/commons-pool/apidocs/org/apache/commons/pool2/impl/GenericObjectPool.html)
2. [redis/jedis](https://github.com/redis/jedis)
3. [Jedis 池配置说明](https://github.com/redis/jedis/wiki/Getting-started)
