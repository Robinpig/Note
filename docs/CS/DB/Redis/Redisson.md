## Introduction

> 版本基线：**Redisson 4.6.1**（源码树 `org.redisson:redisson:4.6.1`，Apache-2.0）；服务端 Redis 8.12.2。

Redisson 与 [Jedis](/docs/CS/DB/Redis/Jedis.md)、[Lettuce](/docs/CS/DB/Redis/Lettuce.md) 的定位不同：后两者是"把命令发出去"的驱动，Redisson 是**在 Redis 之上造了一层 Java 对象**——`RLock`、`RMap`、`RSet`、`RBucket`、`RSemaphore`、`RRateLimiter`，以及 JCache、Spring Cache 的适配。

它的价值不在于"又一个客户端"，而在于把**分布式协调的语义**（可重入、看门狗续期、公平性、围栏令牌）用一套经过生产验证的 Lua 脚本固化下来。自己拿 `SETNX` 拼分布式锁，几乎必踩后文列出的每一个坑。

代价是每条高层 API 背后都是若干条 Lua 脚本加一条 Pub/Sub 频道，Redis 侧看到的命令数与"看起来的调用次数"完全不是一回事。排查时要按 Lua 视角看（见 [Lua.md](/docs/CS/DB/Redis/Lua.md)），评估容量时要按"锁数量 × 频道数 + 续期批次"算。

本篇把 4.6.1 的锁这条线拆到源码层：key 怎么布局、脚本怎么写、失败之后怎么等、看门狗怎么批量推、解锁怎么做到幂等。通用分布式锁的理论问题（误删、主从切换、RedLock 争议）见 [Lock.md](/docs/CS/DB/Redis/Lock.md)，两篇不重复。

![看门狗的续期时序与固定租期的差别](img/redisson-watchdog.svg)

图读法：横轴是时间。`lock()` 拿到 30s 的 TTL，每 10s 被看门狗续回 30s，直到 `unlock()` 删掉 key；进程一旦死掉续期就停，锁在 TTL 到期后自动释放——锁不会比持有者活得更久。下半部分对比固定租期：不续期，到期无条件释放，业务跑超时就出现两个持有者。

## Object Model

### Key Layout

不同类型的锁用不同的 key 组合，但"持有者"的表示是一致的：`serviceManagerId + ":" + threadId`。

| 用途 | key 形态 | 结构 | 说明 |
| :-- | :-- | :-- | :-- |
| 锁本体 | `<lockName>` | hash | field 为 `UUID:threadId`，value 为重入计数 |
| 唤醒频道 | `redisson_lock__channel:<lockName>` | Pub/Sub | 解锁时 `PUBLISH` 一条 `0` |
| 解锁闩锁 | `redisson_unlock_latch:<lockName>:<requestId>` | string | 存上次解锁结果，带 px 过期 |
| 公平锁队列 | `redisson_lock_queue:<lockName>` | list | 按 `RPUSH` 顺序排队 |
| 公平锁超时表 | `redisson_lock_timeout:<lockName>` | zset | score 为该线程预计拿到锁的绝对时间 |
| 批锁 | 单个 key | hash | field 为资源名，另加 `:expire_time`、`:lock_count` 后缀字段 |

那个 `UUID` 是 `getServiceManager().getId()`，**每个 `RedissonClient` 实例一个**。由此推出三个日常故障：

- 同一线程在另一个实例里是"另一个持有者"，所以跨实例解锁会失败，尽管线程 ID 相同
- 进程重启后 UUID 变了，旧锁要等到 TTL 到期才释放，新进程无法续期也无法解锁
- 把锁对象传给线程池里的另一个线程去 `unlock()` 必然抛 `IllegalMonitorStateException`——`threadId` 对不上

### Entry Name

锁名在本地还有一个 `entryName = UUID + ":" + 锁名`，用于本地订阅登记：同一个锁名在同一个实例内只维持一个订阅，多个线程共用这条订阅的许可（`Semaphore`）。所以"每个锁一条频道"的准确说法是"每个锁名一条频道、每个实例一条订阅"。

## Bootstrap

```java
Config config = new Config();
config.useSingleServer()
      .setAddress("redis://127.0.0.1:6379")
      .setConnectionPoolSize(32)
      .setConnectionMinimumIdleSize(8)
      .setTimeout(3000);
config.setLockWatchdogTimeout(30_000);   // 默认就是 30s
config.setLockWatchdogBatchSize(100);    // 默认 100，一次续期脚本覆盖的锁数

RedissonClient redisson = Redisson.create(config);
RLock lock = redisson.getLock("order:1001");
```

连接按用途分池：普通命令、Pub/Sub、阻塞命令各走各的，这比 Lettuce 的单连接模型更不容易队头阻塞，代价是连接数更多。等锁线程挂在订阅连接上，锁数量大时这条连接池会成为瓶颈（见后文可运维项）。

三种部署形态对应三个 `useXxx`：`useSingleServer()`、`useMasterSlaveServers()`、`useClusterServers()` / `useSentinelServers()`，配置项名字相近但语义不同。

## Acquire Path

一次 `lock()` 分四段：先试、失败则订阅等待、拿到后续期、最后解锁。真正的实现里第一段和第三段都是一次 Lua 往返，只有等待是客户端的重活。

![一次 lock() 的四个阶段](img/redisson-lock-lifecycle.svg)

图读法：四段自上而下。① 是一条 EVAL，成败都在脚本内判定；② 才进入客户端循环，订阅频道后用信号量等待；③ 把锁名登记到全局续期调度器；④ 解锁同样是一条 EVAL，附带把结果写进闩锁 key。

### Acquire Script

```lua
if ((redis.call('exists', KEYS[1]) == 0)
    or (redis.call('hexists', KEYS[1], ARGV[2]) == 1)) then
    redis.call('hincrby', KEYS[1], ARGV[2], 1);
    redis.call('pexpire', KEYS[1], ARGV[1]);
    return nil;
end;
return redis.call('pttl', KEYS[1]);
```

四行脚本把三件事做完了：

- **判空与判重入合在一个条件里**：key 不存在，或 key 里已经有自己的 field，都算"可以拿"。后者就是重入——但不重新计算 TTL 起点以外的东西，只是计数加一
- **`pexpire` 落在这里而不是客户端**：所以"拿到锁"与"设置过期"之间没有窗口，进程在这两步之间崩溃不会留下永不过期的锁
- **失败返回 `pttl` 而不是 0**：调用方拿到剩余存活时间，直接用它作为等待上限（见下节），避免空转

返回 `nil` 表示成功，返回正整数表示被占用且还剩这么多毫秒。这个"失败也带信息"的设计是后面等待逻辑能高效的基础。

### First Try, Then Subscribe

`tryLock(waitTime, ...)` 的流程不是"先订阅再抢"，而是**先抢一次，抢不到才订阅**：

```text
ttl = tryAcquire()            // 一次 EVAL，无订阅开销
if (ttl == null) return true
subscribe(channel)            // 失败才建订阅
while (true) {
    ttl = tryAcquire()        // 醒来或超时后再试
    if (ttl == null) return true
    latch.tryAcquire(min(ttl, remainTime))
}
```

这个顺序的意义在于：无竞争的锁（生产中占绝大多数）完全不会产生订阅，也就不占 Pub/Sub 连接、不增加 `SUBSCRIBE`/`UNSUBSCRIBE` 的命令量。只有真的撞上了才付这份成本。

### Waiting and Waking

等待用的是本地 `Semaphore`，唤醒靠频道消息，两条路径各有含义：

| 消息 | 谁发 | 唤醒几个 | 场景 |
| :-- | :-- | :-- | :-- |
| `0`（`UNLOCK_MESSAGE`） | 解锁方 `PUBLISH` | 一个（`release()`） | 互斥锁，只该有一个赢家 |
| `1`（`READ_UNLOCK_MESSAGE`） | 读锁释放 | 全部（`release(queueLength)`） | 读写锁，读读可并行 |

等待上限取 `min(ttl, 剩余等待时间)`，这是整个等待机制里最关键的一行：**解锁消息丢了也会醒**。Pub/Sub 是至多一次投递，订阅端重连、网络抖动都可能漏消息；没有这个上限，漏一条消息就意味着一个线程永久挂死。

醒来之后不是直接认为自己拿到锁，而是回到循环重试 `tryAcquire`——因为唤醒可能对应多个等待者，也可能被第三个线程抢走。

### Copy Confirmation

4.x 的加锁 EVAL 不是裸发出去的。非单机配置下，命令经 `syncedEval` 走批处理，**同批附带 `WAIT` 或 `WAITAOF`**，等副本确认这段写入已生效；单机配置则跳过整段。

这一步直接对症"主从异步复制丢锁"：拿到锁却在切换后消失，是单实例分布式锁最经典的失效路径。`SyncMode` 三档控制等什么：

| 模式 | 等待的确认 |
| :-- | :-- |
| `AUTO`（默认） | 有 AOF 时等 AOF 落盘确认，否则退回等副本内存确认；两者都不可用则不做同步 |
| `ACK` | 只等副本内存确认 |
| `ACK_AOF` | 等 AOF 落盘确认（要求 Redis 7.2+ 或 Valkey 的 `WAITAOF`） |

确认失败抛的是 `NoSyncedSlavesException`，而 Redisson 对它的处理是**回滚**：`handleNoSync` 捕获后调用一次 `unlockInnerAsync` 把刚拿到的锁放掉，再把异常抛给调用方。否则会出现"客户端认为失败、Redis 里却留着锁"的悬挂状态。

代价是每次加锁多一个 RTT 量级的等待，以及"副本不可用就加不了锁"的可用性取舍——这恰恰是它想换的东西。

## Lease and Watchdog

### Lease Time Disables Renewal

`lock()` 与 `lock(10, SECONDS)` 的差别不在参数，而在续期是否启动：

```text
ttl = tryLockInnerAsync(leaseTime > 0 ? leaseTime : internalLockLeaseTime)
if (锁拿到) {
    if (leaseTime > 0) internalLockLeaseTime = leaseTime;   // 不续期
    else               scheduleExpirationRenewal(threadId); // 启动续期
}
```

给了显式租期就**只设一次 TTL，永不续期**，到点无条件释放。业务执行时间超过租期时，临界区里会有两个线程同时跑。只有明确知道执行时间上界时才用固定租期。

### The 4.x Renewal Pipeline

4.x 把续期从"每个锁对象一个 `Timeout`"重构成"全局单例调度器 + 批量脚本"，这是 3.x 到 4.x 在锁这条线上最大的结构变化。

![看门狗在 4.x 的重构](img/redisson-watchdog-batch.svg)

图读法：上排是旧模型，每个锁各自注册定时器、各自发一条 `PEXPIRE`，命令数随锁数量线性增长；下排是 4.6.1，所有锁收敛进一个 `RenewalTask`，一次 `EVAL` 覆盖最多 `lockWatchdogBatchSize`（默认 100）个 key。集群下还要先按槽分组，因为多 key 的 `EVAL` 必须同槽。

续期脚本本体：

```lua
local result = {}
for i = 1, #KEYS, 1 do
    if (redis.call('hexists', KEYS[i], ARGV[i + 1]) == 1) then
        redis.call('pexpire', KEYS[i], ARGV[1]);
        table.insert(result, 1);
    else
        table.insert(result, 0);
    end;
end;
return result;
```

返回值是一个 0/1 数组，语义很关键：`0` 表示"这个锁里已经没有我的 field"，也就是**锁已经不属于自己**（被强删、过期后被抢、或者被 `forceUnlock`），此时客户端会把它从 `name2entry` 里摘掉并停止续期。看门狗从不"复活"一把已经丢掉的锁——这是它和"无脑刷新 TTL"的本质区别。

调度侧的三条约束：

- 周期仍是 `lockWatchdogTimeout / 3`（默认 10s），单次续期把 TTL 重置回 30s，容忍两次续期失败
- `RenewalTask` 用 CAS 保证同一时刻只有一个调度在跑，出错也要重新 `schedule()`，不能因为一次网络抖动就停摆
- 集群下 `slot2names` 先按槽归类、逐槽执行，因为 `syncedEval` 的多个 key 必须落在同一槽

批量化的收益是命令数从 `N` 降到 `ceil(N / 100)`；代价是单次脚本要遍历更多 key，所以脚本内只做 `HEXISTS` + `PEXPIRE` 这种 O(1) 操作，绝不在这里做范围查询。

### What Watchdog Cannot Fix

看门狗保护的是"持有者还活着但业务没跑完"，它治不了下面三种：

- **进程卡死但没死**：JVM 满 GC、死循环、线程池耗尽，续期线程还在跑，锁被无限续期，等于死锁。业务操作本身必须有超时
- **GC 停顿超过租期**：`unlock` 前世界停住 31 秒，锁已过期被别人拿走，醒来后继续改数据。这是 RedLock 也解决不了的问题，只能靠围栏令牌
- **网络分区**：客户端与 Redis 断连，续期失败、锁过期，客户端却以为还持有。恢复后它会去 `unlock`，脚本因 field 不匹配而返回 `nil`，表现为解锁失败而不是静默成功

## Unlock Path

### Unlock Script

```lua
local val = redis.call('get', KEYS[3]);
if val ~= false then
    return tonumber(val);
end;
if (redis.call('hexists', KEYS[1], ARGV[3]) == 0) then
    return nil;
end;
local counter = redis.call('hincrby', KEYS[1], ARGV[3], -1);
if (counter > 0) then
    redis.call('pexpire', KEYS[1], ARGV[2]);
    redis.call('set', KEYS[3], 0, 'px', ARGV[5]);
    return 0;
else
    redis.call('del', KEYS[1]);
    redis.call(ARGV[4], KEYS[2], ARGV[1]);
    redis.call('set', KEYS[3], 1, 'px', ARGV[5]);
    return 1;
end;
```

三个分支对应三件事：先是幂等检查，再判持有者（不是自己就返回 `nil`，不会误删别人的锁），最后按重入计数决定"只减计数并续期"还是"删 key 并广播"。

`ARGV[4]` 是发布命令名（`PUBLISH` 或集群下的 `SPUBLISH`），由订阅服务按部署形态传入——分片 Pub/Sub 与普通 Pub/Sub 是两套互不相通的通道，选错就唤不醒等待者。

### Idempotent Unlock

`redisson_unlock_latch:<lockName>:<requestId>` 是 4.x 为解锁重试准备的闩锁，机制是三步：

1. 每次 `unlock()` 生成一个 `requestId`，随脚本一起传
2. 脚本第一步读 `KEYS[3]`（闩锁 key）：已经有值，说明这次解锁**已经执行过**，直接返回上次的结果，不再动 hash
3. 执行完把结果（`0` 或 `1`）写进闩锁，过期时间按 `(timeout + 重试延迟总和) × 重试次数` 算，足够覆盖客户端的重试窗口；调用方拿到结果后再把闩锁 `DEL` 掉

它防的是一种很难复现的事故：解锁命令在服务端执行成功、回包在网络上丢了，客户端重试，第二次 `HINCRBY -1` 把计数减到负——如果此时锁已经被别的线程拿到，就等于把别人刚加的一层重入计数抹掉了，后续 `unlock` 会提前删 key，临界区失守。

没有这个闩锁时，只能靠"解锁失败就告警、人工介入"，而幂等闩锁把这类问题收敛成了自动重试。

### Force Unlock

`forceUnlock()` 走 `DEL` 加广播，不看持有者，用于"确认业务已宕机、需要立刻腾出锁"的运维场景。它不检查重入计数，也会把别人的锁删掉，只能人工触发。删完之后原持有者的下一次续期会因 `HEXISTS = 0` 而自动停止——这条联动就是续期脚本返回 0/1 数组的用途之一。

## Fair Lock

公平锁在普通锁的三个 key 之外，多了队列与超时表两个结构，用它们保证 FIFO：

| key | 结构 | 含义 |
| :-- | :-- | :-- |
| `<lockName>` | hash | 同普通锁，重入计数 |
| `redisson_lock_queue:<lockName>` | list | 排队顺序，`RPUSH` 入队、`LPOP` 出队 |
| `redisson_lock_timeout:<lockName>` | zset | member 为 `UUID:threadId`，score 为预计拿锁的绝对时间 |

加锁脚本的判定顺序是："队列为空或队首是我"才真正加锁；否则查自己在 zset 里的 score，把自己插到队尾，score 取**前一个排队者的预计时间加等待间隔**，返回 `pttl` 让客户端睡到那时候。

这就是公平锁贵的地方：一次加锁要在三个 key 上做 `lindex`/`zscore`/`zadd`/`rpush`，O(log N) 而非 O(1)；排队者崩溃时还会在 zset 里留下僵尸条目，需要靠后续的清理分支收拾。**只有当顺序本身是业务要求时才用它**，否则普通锁的吞吐更好。

## Multi Lock

三种"多锁"模型的差别全在"多少个 key"和"允不允许部分失败"：

| 类型 | key 分布 | 成功条件 | 失败处理 | 状态 |
| :-- | :-- | :-- | :-- | :-- |
| `RedissonMultiLock` | 每个成员锁各自的 key，可跨实例 | 全部成功（`failedLocksLimit = 0`） | 任一失败即回滚已拿到的 | 推荐 |
| `RedissonRedLock` | 同上，要求 N 个**独立**主节点 | 过半数成功，`N/2 + 1` | 回滚已拿到的 | 4.6.1 已标 `@Deprecated` |
| `RedissonFasterMultiLock` | 同一个 key 的多个 field | 全部成功 | 移除自己的 field | 4.x 新增 |

`MultiLock` 的等待时间按 `remainTime / locks.size()` 平摊到每个成员锁，避免第一个锁吃光全部预算、后面直接超时。

### RedLock Is Deprecated

`RedissonRedLock` 在 4.6.1 的源码里带 `@Deprecated`，`failedLocksLimit()` 返回 `locks.size() - (locks.size()/2 + 1)`，也就是"最多允许 `N - 多数派` 个失败"。

它被弃用的原因不是实现有问题，而是**这个算法的收益配不上复杂度**：要真的有效，N 个节点必须是完全独立的主节点（不同机房、不同故障域），一旦共用交换机或共用运维通道，多数派假设就失效；而它仍然解决不了 GC 停顿导致的"锁过期后继续操作"。对这些场景，正确解法是围栏令牌（`FencedLock`）而不是更多的 Redis 实例。

可以这样决策：**只要能用单实例 `RLock` + 围栏令牌，就不要用 RedLock**；只有"外部资源无法校验令牌、又必须降低单点丢锁概率"时，RedLock 才是退而求其次的选择，而且要知道它只是降低概率。

### FasterMultiLock Layout

`RedissonFasterMultiLock` 把 N 个成员锁塞进**同一个 hash key**：field 是资源名，value 是 `UUID:threadId`，另外两个后缀字段管过期与计数：

| field | 含义 |
| :-- | :-- |
| `<资源名>` | 持有者 `UUID:threadId` |
| `<资源名>:<持有者>:expire_time` | 逻辑过期时间（毫秒时间戳），不是 Redis TTL |
| `<资源名>:<持有者>:lock_count` | 该资源上的重入计数 |

因为整个 hash 只有一个物理 TTL，每个 field 的"过期"只能用逻辑时间戳表达：加锁时取各 field 里最大的 `expire_time` 来推整个 key 的 `PEXPIRE`，解锁与续期时逐 field 判断。这样一次 EVAL 就能同时拿 N 把锁，往返数从 N 降到 1。

限制也很明确：所有 field 在同一个 key 上，**必然同实例同槽**，跨实例的多锁只能退回 `MultiLock`。它适合"同一聚合根下的多个成员"这类天然同槽的场景。

## Other Data Structures

| 接口 | 底层结构 | 与 JDK 的差异 |
| :-- | :-- | :-- |
| `RMap` | hash | 支持 `localCache`（near cache，读走本地） |
| `RSet` | set | 支持 `RSetCache`（带 TTL 的成员） |
| `RList` / `RDeque` / `RQueue` | list | 有阻塞版本 `RBlockingQueue` |
| `RScoredSortedSet` | zset | 提供 `Rank`/`ScoreRange` 语义 |
| `RBucket` / `RAtomicLong` | string | `RBucket` 可存任意序列化对象 |
| `RSemaphore` / `RCountDownLatch` | string + Lua | 无 JDK 对应物 |
| `RRateLimiter` | 令牌桶 Lua | 实现与取舍见 [RateLimit](/docs/CS/DB/Redis/RateLimit.md) |
| `RBloomFilter` | 模块/位图 | 误判率可配，见 [BloomFilter](/docs/CS/DB/Redis/struct/BloomFilter.md) |
| `RStream` | Stream | 封装消费组 |

`localCache` 值得单独提：开启后 `RMap.get()` 先查本地，命中则完全不发命令，失效靠 Pub/Sub 广播。它把读放大成"零网络"，代价是一致性窗口——广播到达前各实例可能读到旧值。适合配置下发，不适合余额。

## Failure Modes

| 现象 | 根因 | 处置 |
| :-- | :-- | :-- |
| 锁在切换后消失 | 主从不保证同步复制 | 依赖 `SyncMode` 的副本确认；重要资源加围栏令牌 |
| 两个线程同时进临界区 | 用了固定租期且业务跑超时 | 去掉租期交给看门狗，或缩短临界区 |
| 锁永不释放 | 进程卡死但续期还在跑 | 业务侧超时；必要时人工 `forceUnlock` |
| `unlock` 抛 `IllegalMonitorStateException` | 跨线程/跨实例解锁 | 锁的获取与释放放在同一线程、同一实例 |
| 重启后旧锁仍被持有 | UUID 变了，旧 field 残留 | 等 TTL 自然过期；或按业务键重建锁名 |
| 等待线程永久挂住 | 理论上不会：等待上限取 `min(pttl, 剩余时间)` | 若真发生，查订阅连接是否被打满 |

## Operational Caveats

| 现象 | 原因 | 处置 |
| :-- | :-- | :-- |
| 大量 `PUBLISH`/`SUBSCRIBE` | 每个锁名一条频道 | 锁数量大时改用 `RedissonSpinLock`（退避轮询，不订阅） |
| `SUBSCRIBE` 超时报"increase subscriptionsPerConnection" | 单连接订阅数上限被打满 | 调 `subscriptionsPerConnection` 与 `subscriptionConnectionPoolSize` |
| Redis 侧看到 `NOSCRIPT` 后紧跟 `EVAL` | 脚本缓存被清（重启、`SCRIPT FLUSH`） | 自动回退，无需处理；容量估算时按 EVAL 计 |
| 续期命令突然变多 | 锁数量增长，`ceil(N/100)` 随之增长 | 观察批次大小，必要时调 `lockWatchdogBatchSize` |
| 集群下加锁报 `CROSSSLOT` | 自定义脚本跨槽使用多个 key | 用 `{hashtag}` 保证同槽，或改用 `RedissonFasterMultiLock` |

## Links

- [Redis](/docs/CS/DB/Redis/Redis.md)
- [Jedis](/docs/CS/DB/Redis/Jedis.md)
- [Lettuce](/docs/CS/DB/Redis/Lettuce.md)
- [Lock（分布式锁的通用问题）](/docs/CS/DB/Redis/Lock.md)
- [Lua（锁脚本的执行与复制语义）](/docs/CS/DB/Redis/Lua.md)
- [RateLimit](/docs/CS/DB/Redis/RateLimit.md)
- [redisson/Connection（连接、重试、编解码、批处理）](/docs/CS/DB/Redis/redisson/Connection.md)
- [redisson/Objects（分布式对象与本地缓存）](/docs/CS/DB/Redis/redisson/Objects.md)
- [redisson/Coordination（信号量、延迟队列、执行器）](/docs/CS/DB/Redis/redisson/Coordination.md)

## References

1. [Redisson 官网](https://redisson.org/)
2. [redisson/redisson](https://github.com/redisson/redisson)
3. [How to do distributed locking（Kleppmann）](https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html)
4. [Redis WAITAOF](https://redis.io/docs/latest/commands/waitaof/)
