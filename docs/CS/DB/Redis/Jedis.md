## Introduction

> 版本基线：Redis 8.12.2。

Jedis 是最早也最直白的 Java 客户端：**一个 `Jedis` 对象就是一条连接**，方法调用直接对应一条 RESP 命令，返回值就是这条命令的回复。它不做线程安全的封装，也不隐藏协议——正因为如此，"连接怎么管"成了用 Jedis 时唯一需要想清楚的事。

这与 [Lettuce](/docs/CS/DB/Redis/Lettuce.md) 是两种相反的取舍：Lettuce 用 Netty 把一条连接做成多路复用的事件循环，Jedis 用线程池式的"借—用—还"把并发摊到多条连接上。代价是连接数随并发线性增长，好处是模型简单、延迟可预测、出问题时一眼能看出卡在哪。

版本线上三个分水岭：

| 版本 | 变化 | 影响 |
|---|---|---|
| 3.x | `Jedis` + `JedisPool` + `JedisCluster` 各成一套 | 连接池只能靠 commons-pool2 手配 |
| 4.0 | 引入 `UnifiedJedis`、`JedisPooled` | 单机/集群/哨兵共用一套 API 面 |
| 5.x | 支持 RESP3（`RedisProtocol.RESP3`）、`DefaultJedisClientConfig` 统一配置 | 可用 `HELLO 3` 的推送与 map 类型回复 |

![连接池的借还路径与三个超时环节](img/jedis-pool.svg)

图读法：上面是"借出 → 独占 → 归还"的完整路径；左边池里真正被管理的是 idle 队列与活跃计数；右边三个超时分别管建连、等回复、等连接，混为一谈会得出错误结论；下面把"池耗尽"这一句报错拆成五类原因，以及区分它们的证据（`CLIENT LIST` 三列）。

## The Connection Model

```java
JedisPool pool = new JedisPool("localhost", 6379);
try (Jedis jedis = pool.getResource()) {
  jedis.set("clientName", "Jedis");
}
```

`getResource()` 从池里借一条连接，`close()` 归还（不是关闭 TCP）。**在借出期间这条连接被当前线程独占**，因此：

- `Jedis` 实例**不是线程安全的**，绝不能存成单例字段被多个线程共用；
- 并发上限等于池内连接数，池满了后来的线程只能等（或超时）；
- 一条连接上同一时刻只能跑一条命令，`Pipeline` 是"攒批"而不是"并发"。

`Pipeline` 与事务都建立在"独占一条连接"之上：

```java
try (Jedis jedis = pool.getResource()) {
    Pipeline p = jedis.pipelined();
    p.set("a", "1");
    p.incr("a");
    List<Object> rs = p.syncAndReturnAll();   // 一次往返拿回全部回复

    Transaction t = jedis.multi();
    t.set("b", "1");
    t.incr("b");
    List<Object> ex = t.exec();               // 服务端 MULTI/EXEC 包裹
}
```

两者的区别在于**原子性来源**：`pipelined()` 只是把多条命令攒在一个 TCP 段里发出去，服务端仍然逐条执行、中间可能插入别的客户端；`multi()` 才由服务端保证中间不插队。用 Pipeline 做"读-改-写"是常见错误。

## Pool Configuration

连接池基于 Apache commons-pool2，`JedisPoolConfig` 只是给 `GenericObjectPoolConfig` 设了一组适合 Redis 的默认值：

```java
public class JedisPoolConfig extends GenericObjectPoolConfig {
  public JedisPoolConfig() {
    setTestWhileIdle(true);
    setMinEvictableIdleTimeMillis(60000);
    setTimeBetweenEvictionRunsMillis(30000);
    setNumTestsPerEvictionRun(-1);
    }
}
```

参数的真实含义与默认值：

| 参数 | 默认 | 含义 | 配错的后果 |
|---|---|---|---|
| `maxTotal` | 8 | 池内连接上限 | 太小：高并发时大量线程等连接；太大：Redis 侧连接数爆、`maxclients` 被打满 |
| `maxIdle` | 8 | 最大空闲连接 | 小于 `maxTotal` 时高峰过后会频繁销毁/重建 |
| `minIdle` | 0 | 最小空闲连接 | 为 0 时低峰期池被清空，突发流量要现建连接 |
| `maxWaitMillis` | -1 | 借连接的等待上限，-1 为无限等 | 无限等会把线程池拖死，所有请求堆在 `getResource()` |
| `testWhileIdle` | true | 空闲检测时 `PING` | 关掉后网络中断留下的死连接会被借出去 |
| `timeBetweenEvictionRunsMillis` | 30000 | 空闲检测周期 | 太长：死连接存活更久；太短：`PING` 浪费 |
| `minEvictableIdleTimeMillis` | 60000 | 空闲多久可被回收 | 太大：池长期占着连接 |
| `numTestsPerEvictionRun` | -1 | 每轮检测全部空闲连接 | 调小则一批死连接要几轮才清完 |

`minIdle` 与 `maxWaitMillis` 是最常被忽略的两个：前者决定**冷启动的第一波请求要不要付建连成本**，后者决定**池打满时系统是降级还是雪崩**。

建连成本不只是 TCP 握手。若开了 `requirepass` / ACL / TLS，一次新连接还要走 `AUTH`、可能的 `HELLO` 与握手往返——这就是下面"预热"存在的原因。

## Warm-up

`JedisPool` 在构造时**不会**创建任何连接：`maxTotal`、`minIdle` 都只是数字。第一次 `getResource()` 发现池空才 `new Jedis()`，用完再放回。于是冷启动后的一小段时间里，每个新并发都要付一次建连开销。

推荐做法是启动时按 `minIdle` 预热：

```java
List<Jedis> warm = new ArrayList<>();
for (int i = 0; i < minIdle; i++) warm.add(pool.getResource());
for (Jedis j : warm) j.close();   // 归还，池中即有 minIdle 条可用连接
```

预热同时验证了三件事：Redis 可达、认证配置正确、网络与 TLS 参数没问题——比等到第一笔业务请求才发现要好。

## Cluster and Sentinel

`JedisCluster` 的连接模型是"**每个节点一个 `JedisPool`**"：构造时按种子节点拉取 `CLUSTER SLOTS`，为每个主节点建一个池，之后按 key 的 slot 路由。所以集群模式下的总连接上限是 `maxTotal × 主节点数`，这一点在估算 Redis 侧连接数时常被漏算。

它自带重试：`maxAttempts`（默认 5）在遇到 `MOVED` / `ASK` / 连接异常时重新计算路由并重试。默认值偏大——一次失败会放大成 5 次请求，对有写语义的命令要谨慎。

`JedisSentinelPool` 则把"找主节点"交给哨兵：构造时传 master name，池内部通过哨兵查询当前主节点地址，主从切换后重建池。切换窗口内的请求会失败，需要业务侧重试。

```java
Set<String> sentinels = Set.of("10.0.0.1:26379", "10.0.0.2:26379");
try (JedisSentinelPool pool = new JedisSentinelPool("mymaster", sentinels)) {
    try (Jedis jedis = pool.getResource()) { jedis.set("k", "v"); }
}
```

## Timeout

Jedis 有两个独立的超时，必须分开看：

| 超时 | 配在哪 | 管什么 |
|---|---|---|
| 连接超时 | `connectionTimeoutMillis` | TCP 建连（含 TLS 握手）最长等多久 |
| 读写超时 | `socketTimeoutMillis` | 命令发出后等回复最长等多久 |

**`socketTimeoutMillis` 设 0 等于无限等待**，这是线上最危险的一种配置：Redis 卡住（大 key 删除、`KEYS`、AOF fsync 抖动、主线程被脚本占住）时，调用线程会永久挂住，线程池很快被耗尽，表现为整个服务无响应而 Redis 侧看不出异常连接增长。

超时值要按命令的**最坏执行时间**定，而不是平均时间：`DEL` 一个大 hash、`SMEMBERS` 一个大 set、`ZRANGE` 取大区间，都可能是毫秒级到秒级的差距。对这类命令要么拆小、要么单独走一条超时更长的连接。

## Troubleshooting: Could not get a resource from the pool

```text
redis.clients.jedis.exceptions.JedisConnectionException:
  Could not get a resource from the pool
  Caused by: java.util.NoSuchElementException: Timeout waiting for idle object
```

这条异常的含义只有一句：**在 `maxWaitMillis` 内没借到连接**。它不是 Redis 报的错，是池报的错，所以排查方向在池和调用方，不在 Redis 命令本身。按代价从低到高：

| 方向 | 现象 | 处置 |
|---|---|---|
| 连接泄漏 | 池占用持续爬升不回落，重启后恢复 | 检查每个 `getResource()` 是否都在 try-with-resources 里；`Pipeline`/`Transaction` 异常路径是否也 `close()` |
| 池太小 | 占用长期贴 `maxTotal`，等待时间随 QPS 上升 | 先算"并发 × 单命令耗时"再调 `maxTotal` |
| 慢命令占连接 | 少数连接长时间不归还，`CLIENT LIST` 里有长 `cmd` | 找出大 key / 慢查询，见 [monitoring](/docs/CS/DB/Redis/monitoring.md) |
| 网络与 DNS | 建连阶段就慢，或解析抖动 | 用 IP 直连排除 DNS；检查中间设备是否静默断连（需 `testWhileIdle`） |
| 认证/TLS 配置错 | 每次建连都失败，池里始终没连接 | 看 cause 链底部的 `NOAUTH` / `WRONGPASS` / `SSLHandshakeException` |

`CLIENT LIST` 是这条链路最有效的证据：`age`（连接存活时长）、`idle`（空闲时长）、`cmd`（最后一条命令）三项就能区分"连接被业务长期占着"和"连接空闲却借不出去"。

## When to Choose Jedis

| 场景 | 建议 |
|---|---|
| 命令式、请求-响应、并发中等 | Jedis 够用，延迟最可预测 |
| 超高并发、想少开连接 | Lettuce（单连接多路复用） |
| 需要分布式锁、信号量、限流器 | Redisson（见 [Redisson](/docs/CS/DB/Redis/Redisson.md)） |
| 已经在 Spring Boot 2+ 默认栈上 | 默认就是 Lettuce，换 Jedis 要显式排除 |
| 需要精确控制每条命令的超时与连接 | Jedis 更透明 |

## Links

- [Redis](/docs/CS/DB/Redis/Redis.md)
- [Lettuce](/docs/CS/DB/Redis/Lettuce.md)
- [Redisson](/docs/CS/DB/Redis/Redisson.md)
- [monitoring（CLIENT LIST 与慢查询排查）](/docs/CS/DB/Redis/monitoring.md)
- [protocol（RESP2/RESP3 与连接建立）](/docs/CS/DB/Redis/protocol.md)

## References

1. [Jedis GitHub](https://github.com/redis/jedis)
2. [Jedis 文档](https://redis.github.io/jedis/)
3. [Apache Commons Pool](https://commons.apache.org/proper/commons-pool/)
