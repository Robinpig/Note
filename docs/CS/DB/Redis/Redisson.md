## Introduction

> 版本基线：Redis 8.12.2。

Redisson 与前两篇的定位不同：[Jedis](/docs/CS/DB/Redis/Jedis.md) 和 [Lettuce](/docs/CS/DB/Redis/Lettuce.md) 是"把 Redis 命令发出去"的驱动，Redisson 是**在 Redis 之上造了一层 Java 对象**——`RLock`、`RMap`、`RSet`、`RBucket`、`RSemaphore`、`RRateLimiter`，以及 `JCache`、`Spring Cache` 的适配。

它的价值不在于"又一个客户端"，而在于把**分布式协调的语义**（锁的可重入、看门狗续期、公平性、读写分离）用一套经过大量生产验证的实现固化下来。自己拿 `SETNX` 拼分布式锁，几乎必踩下面几节列的坑。

代价是：每条高层 API 背后是若干条 Lua 脚本 + Pub/Sub 频道，Redis 侧看到的命令数与"看起来的调用次数"不是一回事，排查时要按 Lua 视角看（见 [Lua.md](/docs/CS/DB/Redis/Lua.md)）。

![看门狗的续期时序与固定租期的差别](img/redisson-watchdog.svg)

图读法：横轴是时间。`lock()` 拿到 30s 的 TTL，每 10s 被看门狗续回 30s，直到 `unlock()` 删掉 key；进程一旦死掉续期就停，锁在 TTL 到期后自动释放——**锁不会比持有者活得更久**。下半部分对比固定租期：不续期，到期无条件释放，业务跑超时就会出现两个持有者。右侧是重入与释放依赖的 `UUID:threadId` 结构，也是「跨线程解锁会失败」的原因。

## Bootstrap

```java
Config config = new Config();
config.useSingleServer()
      .setAddress("redis://127.0.0.1:6379")
      .setConnectionMinimumIdleSize(8)
      .setConnectionPoolSize(32)
      .setTimeout(3000);

RedissonClient redisson = Redisson.create(config);
RMap<String, String> map = redisson.getMap("m");
map.put("k", "v");
```

Redisson 自己维护连接池（`connectionPoolSize` / `connectionMinimumIdleSize`），并按用途区分连接类型：普通命令、Pub/Sub、阻塞命令各走各的池。这一点比 Lettuce 的单连接模型更容易避免队头阻塞，代价是连接数更多。

三种部署形态对应三个 `useXxx`：`useSingleServer()`、`useMasterSlaveServers()`、`useClusterServers()` / `useSentinelServers()`，配置项名字相近但语义不同（集群有 `scanInterval` 拓扑扫描、`slaveConnectionMinimumIdleSize` 等）。

## Locks and synchronizers

Redisson 提供多种分布式锁类型。它们共享相同的 API 范式和看门狗行为，主要区别在于保证顺序、是否分发围栏令牌以及等待线程的通知方式。

| Lock type               | Reentrant | Fair / FIFO | Fencing token | Waiting mechanism | Typical use case                                             |
|:------------------------| :-------- | :---------- | :------------ | :---------------- | :----------------------------------------------------------- |
| Lock                    | ✔️         | ❌           | ❌             | Pub/sub           | General mutual exclusion                                     |
| Non-Reentrant Lock      | ❌         | ❌           | ❌             | Pub/sub           | Mutual exclusion where the same thread must not re-enter     |
| Fair Lock               | ✔️         | ✔️           | ❌             | Pub/sub           | Acquisition must follow request order (FIFO)                 |
| Non-Reentrant Fair Lock | ❌         | ❌           | ❌             | Pub/sub           | FIFO ordering without reentrancy                             |
| MultiLock               | ✔️         | ❌           | ❌             | Pub/sub           | Lock several keys together as a single unit                  |
| ReadWriteLock           | ✔️         | ❌           | ❌             | Pub/sub           | Many concurrent readers, one exclusive writer                |
| Spin Lock               | ✔️         | ❌           | ❌             | Backoff polling   | Very large numbers of locks, where one pub/sub subscription per lock is too costly |
| Fenced Lock             | ✔️         | ❌           | ✔️             | Pub/sub           | Guarding an external resource against a stale lock holder    |

分布式重入 Lock 对象，适用于 Java，并实现了 `Lock` 接口。使用 pub/sub 通道通知所有 Redisson 实例中等待获取锁的其他线程——这是它比 `SETNX` 自旋更省资源的原因：等锁线程不轮询，而是挂在频道上，锁释放时被唤醒。

```java
RLock lock = redisson.getLock("myLock");

// traditional lock method
lock.lock();

// or acquire lock and automatically unlock it after 10 seconds
lock.lock(10, TimeUnit.SECONDS);

// or wait for lock acquisition up to 100 seconds and auto-unlock after 10 seconds
boolean res = lock.tryLock(100, 10, TimeUnit.SECONDS);
if (res) {
    try {
        // ...
    } finally {
        lock.unlock();
    }
}
```

三种调用的区别只在**租期**：

| 调用 | 租期 | 谁负责续期 |
|---|---|---|
| `lock()` | 不指定（默认 30s），看门狗自动续 | Redisson 后台任务 |
| `lock(10, SECONDS)` | 固定 10s | 无人续期，到点自动释放 |
| `tryLock(100, 10, SECONDS)` | 最多等 100s，租期 10s | 无人续期 |

`lock(leaseTime)` 与 `lock()` 的语义差异是线上最容易出事的地方：前者到期**无条件释放**，如果业务执行超过租期，锁已经被别人拿走了，临界区里会有两个线程同时跑。只有明确知道执行时间上界时才用固定租期。

## Watchdog

如果 Redisson 实例获得锁后崩溃，该锁可能会永远挂在获得状态。为避免这种情况，Redisson 维护锁的看门狗，延长锁的到期时间，而锁持有者 Redisson 实例仍在。默认情况下锁的看门狗超时是 30 秒，可通过 `Config.lockWatchdogTimeout` 设置。

看门狗的机制细节：

- 只在**没有显式租期**时生效（`lock()` / `tryLock(wait, TimeUnit)`）；给了 `leaseTime` 就不续期。
- 续期周期是 `lockWatchdogTimeout / 3`，即默认每 10s 续一次，把过期时间重置回 30s。
- 续期由 `RedissonClient` 内部的定时任务做，用的是**持锁那个客户端实例**的连接。客户端进程被 `kill -9`、机器断电、网络分区，续期都会停——这正是看门狗设计的目的：**锁不能比持有者活得更久**。
- 续期是"检查锁是不是自己的，是才续"。所以如果有人手动删了 key，续期不会把它"复活"。

反过来，看门狗也带来风险：**业务卡死但进程还活着**时，锁会被无限续期，等于死锁。对这类场景要给业务操作本身加超时，或者干脆用固定租期 + 幂等。

## Lock Implementation Details

`RLock` 的 key 是一个 hash：`{锁名: UUID:线程ID} → 重入次数`。这套结构同时解决了三个问题：

| 需求 | 实现 |
|---|---|
| 可重入 | 同一 `UUID:threadId` 再拿锁时 `HINCRBY` 计数 +1，不刷新持有者 |
| 只能由持有者释放 | `unlock()` 校验 hash 里的 `UUID:threadId` 与当前线程一致 |
| 计数归零才删 key | `unlock()` 先 `HINCRBY -1`，为 0 才 `DEL` 并 `PUBLISH` 唤醒等待者 |

**跨线程/跨进程解锁会失败**——因为 `threadId` 对不上，Lua 脚本会拒绝。这个限制在"把锁传到线程池里执行"时立刻暴露，是常见 bug。

锁的获取、续期、释放都是 Lua 脚本，所以是原子的（见 [Lua.md](/docs/CS/DB/Redis/Lua.md) 的 effects replication 一节：脚本的写效果按命令传播给从节点与 AOF，不是重放脚本）。

## RedLock and Its Controversy

`RedissonRedLock`（多主 RedLock 算法）要求向 N 个**独立** Redis 实例依次加锁，超过半数成功才算拿到。它的目标是消除"单实例主从切换导致锁丢失"的窗口。

但这条路径的争议从未停止，结论是务实的：

| 立场 | 理由 |
|---|---|
| 支持 | 多实例独立部署时，单点故障与主从异步复制导致的锁丢失概率大幅下降 |
| 反对（Kleppmann） | 算法依赖各节点时钟推进速率有界；GC 停顿、网络延迟都可能让持有者以为自己还持锁而实际已过期 |
| Redisson 的回应 | 反对意见针对的是"用锁保证互斥来保护外部资源"，这类场景应改用 **fencing token** |

真正的结论：**需要强互斥的外部资源，必须有单调递增的 fencing token，由被保护的资源侧拒绝旧 token**。RedLock 解决不了 GC 停顿，`FencedLock` 才能。如果只是"降低重复执行概率"，单实例 `RLock` 就够了，不必上 RedLock。

## Other Data Structures

Redisson 把常用结构都封成了 Java 接口，语义尽量贴近 JDK：

| 接口 | 底层 Redis 结构 | 与 JDK 的差异 |
|---|---|---|
| `RMap` | hash | 支持 `localCache`（near cache，读走本地） |
| `RSet` | set | 支持 `RSetCache`（带 TTL 的成员） |
| `RList` / `RDeque` / `RQueue` | list | 支持阻塞版本 `RBlockingQueue` |
| `RScoredSortedSet` | zset | 提供 `Rank`/`ScoreRange` 语义 |
| `RBucket` / `RAtomicLong` | string | `RBucket` 可存任意序列化对象 |
| `RSemaphore` / `RCountDownLatch` | string + Lua | 无 JDK 对应物 |
| `RRateLimiter` | 令牌桶 Lua | 无 JDK 对应物 |
| `RBloomFilter` | 模块/位图 | 误判率可配，语义见 [BloomFilter](/docs/CS/DB/Redis/struct/BloomFilter.md) |
| `RHyperLogLog` | HyperLogLog | 基数估算 |
| `RStream` | Stream | 封装消费组 |

`localCache` 值得单独提：开启后 `RMap.get()` 先查本地缓存，命中则完全不发命令，失效靠 Pub/Sub 广播。它把读放大成"零网络"，但引入了**一致性窗口**——广播到达前，各实例可能读到旧值。这对"配置下发"类场景合适，对余额类场景绝对不行。

## Operational Caveats

| 现象 | 原因 | 处置 |
|---|---|---|
| 锁一直不释放 | 持锁进程卡死，看门狗持续续期 | 业务侧加超时；或用固定租期 |
| `unlock()` 抛 `IllegalMonitorStateException` | 跨线程解锁，`threadId` 不匹配 | 锁在同一线程内获取与释放 |
| 大量 `PUBLISH`/`SUBSCRIBE` 命令 | 每个锁对象一个频道 | 锁数量大时改用 `SpinLock` |
| Redis 侧 `EVALSHA` 报 `NOSCRIPT` | 脚本缓存被清（重启/`SCRIPT FLUSH`） | Redisson 自动回退 `EVAL`，无需处理，但会看到两类命令 |
| 集群模式下 key 落在不同 slot | `MultiLock` 的多个锁分属不同节点 | MultiLock 本就支持跨节点；但单个 `RMap` 的多 key 操作会受限 |

## Links

- [Redis](/docs/CS/DB/Redis/Redis.md)
- [Jedis](/docs/CS/DB/Redis/Jedis.md)
- [Lettuce](/docs/CS/DB/Redis/Lettuce.md)
- [Lock（分布式锁的通用问题）](/docs/CS/DB/Redis/Lock.md)
- [Lua（锁脚本的执行与复制语义）](/docs/CS/DB/Redis/Lua.md)
- [struct/BloomFilter](/docs/CS/DB/Redis/struct/BloomFilter.md)

## References

1. [Redisson](https://redisson.org/)
2. [redisson/redisson](https://github.com/redisson/redisson)
3. [How to do distributed locking (Kleppmann)](https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html)
