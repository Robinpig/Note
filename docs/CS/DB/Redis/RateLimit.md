## Introduction

> 版本基线：Redis 8.12.2。

限流的核心不是算法，而是"多个进程要共享同一个计数器"。单机限流用信号量就够了，一旦水平扩容，每个实例各算一份，实际放行量就是配额的 N 倍。Redis 之所以成为限流的默认载体，是因为它同时提供三样东西：跨进程共享的计数、原子的读改写（`INCR`、Lua）、按 key 过期自动清理。

代价也随之而来：所有计数都压在一个 key 上，这个 key 所在的分片就是限流的吞吐上限。所以限流方案的真正难点是**在"计数必须共享"和"计数不能热点"之间做取舍**，算法本身反而是简单的。

本页讲四类算法的实现与边界、原子性的三种实现方式、集群下配额怎么摊、以及 Redis 不可用时该怎么办。分布式锁见 [Lock](/docs/CS/DB/Redis/Lock.md)，脚本的执行模型见 [Lua](/docs/CS/DB/Redis/Lua.md)。

## Algorithms

四种算法覆盖了绝大多数需求，差别在"内存随请求量怎么增长"和"允不允许突发"。

| 算法 | 数据结构 | 内存 | 精度 | 突发 | 典型实现 |
| :-- | :-- | :-- | :-- | :-- | :-- |
| 固定窗口 | 单个计数器 | O(1) | 交界处最多放行 2 倍 | 允许 | `INCR` + `PEXPIRE` |
| 滑动窗口日志 | 有序集合 | O(窗口内请求数) | 精确 | 不允许 | `ZADD` + `ZREMRANGEBYSCORE` + `ZCARD` |
| 滑动窗口计数 | 两个计数器 | O(1) | 误差约 1/窗口数 | 平滑 | 当前窗口 + 上一窗口加权 |
| 令牌桶 | 两个字段 | O(1) | 精确 | 允许，上限为桶容量 | Hash 存 tokens 与时间戳 |
| GCRA | 单个时间戳 | O(1) | 精确 | 允许，上限为容忍度 | 单 key 存 TAT |

### Fixed Window

最简单：每个窗口一个 key，`INCR` 计数，超过阈值就拒绝。

```text
INCR  rl:{uid}:202612242101
PEXPIRE rl:{uid}:202612242101 70000
```

两个坑都要在脚本里解决，写在业务代码里迟早出错：

- **TTL 每次都被重置**：如果无条件 `PEXPIRE`，一个持续访问的 key 永远不过期，计数只增不减，等于永久封禁。必须"只在 `INCR` 返回 1 时设过期"
- **两条命令不原子**：`INCR` 成功、`PEXPIRE` 因连接断开而失败，key 就永久留下。虽然概率低，但限流 key 是全局共享的，一次失败会影响这个用户的全部请求

边界问题无法用实现修补：窗口 60 秒、配额 100，客户端在第 59 秒打满 100 个、第 61 秒再打满 100 个，两个窗口交界处的 2 秒内实际放行了 200 个。要平滑就换算法，不要试图调窗口大小。

### Sliding Window

按"最近 N 秒"而不是"当前这一分钟"计数，两实现：

**日志式**用有序集合存每个请求的时间戳：

```text
ZREMRANGEBYSCORE rl:log:{uid} 0 (now-60000)   -- 清掉窗口外的
ZCARD rl:log:{uid}                            -- 数窗口内的
ZADD rl:log:{uid} now now                     -- 记下这次
PEXPIRE rl:log:{uid} 70000
```

结果精确，但内存与请求量成正比：10 万 QPS、60 秒窗口就是 600 万个成员，单个 key 能吃掉几百 MB。只适合低 QPS 且要求严格的接口（登录、支付）。

**计数式**只存两个窗口的计数，用上一窗口的残留量乘以剩余比例做加权：

```text
当前窗口计数 = INCR cur_key
估算值 = floor(prev_count * (1 - 窗口已过比例) + cur_count)
```

内存 O(1)，误差在 1/窗口数 量级（60 秒窗口按秒切分，误差约 1.7%）。绝大多数业务用这个就够。

两个 key 要放在同一个槽里（`rl:{uid}:w:cur` 与 `rl:{uid}:w:prev` 用相同 hashtag），否则 Lua 里访问两个 key 会在集群下报 `CROSSSLOT`。

### Token Bucket

桶按固定速率补充令牌，请求消耗令牌。它和固定窗口的根本区别是**允许突发**：桶里有存量就能连续通过，只要长期平均速率不超。适合"平时很低、偶尔一批"的接口。

```lua
-- KEYS[1] = rl:tb:{uid}
-- ARGV[1] = rate（每秒补充数），ARGV[2] = burst（桶容量），ARGV[3] = cost
local rate, burst, cost = tonumber(ARGV[1]), tonumber(ARGV[2]), tonumber(ARGV[3])
local t = redis.call('TIME')
local now = tonumber(t[1]) * 1000 + math.floor(tonumber(t[2]) / 1000)

local v = redis.call('HMGET', KEYS[1], 'tokens', 'ts')
local tokens = tonumber(v[1]) or burst
local ts = tonumber(v[2]) or now

tokens = math.min(burst, tokens + (now - ts) / 1000 * rate)
local allowed = 0
if tokens >= cost then
  tokens = tokens - cost
  allowed = 1
end
redis.call('HSET', KEYS[1], 'tokens', tokens, 'ts', now)
redis.call('PEXPIRE', KEYS[1], math.ceil(burst / rate * 1000) * 2)
return allowed
```

三个细节决定它能不能上生产：

- **时间必须取服务端**：`redis.call('TIME')` 而不是客户端传参。客户端时钟漂移会让补充速率算错，而且客户端可以把自己的时间往前调来刷配额
- **必须设过期**：空闲用户的桶要能自动消失，否则 key 数量随用户数无限增长。过期时间取"桶从空到满所需时间的 2 倍"
- **`cost` 让权重可变**：一次请求消耗多个令牌，就能实现"重接口扣 5 个、轻接口扣 1 个"

### GCRA

GCRA（Generic Cell Rate Algorithm）是令牌桶的等价变形，但只存一个时间戳——理论上限流算法里最省内存的形态。它维护"理论到达时间"TAT：每次放行就把 TAT 往后推一个间隔，请求到来时看 TAT 是否已经超过"现在 + 容忍度"。

```lua
-- KEYS[1] = rl:gcra:{uid}
-- ARGV[1] = 间隔 T（毫秒），ARGV[2] = burst（允许的突发个数）
local T = tonumber(ARGV[1])
local tau = (tonumber(ARGV[2]) - 1) * T   -- 容忍度，burst=1 时退化为严格匀速
local t = redis.call('TIME')
local now = tonumber(t[1]) * 1000 + math.floor(tonumber(t[2]) / 1000)

local tat = tonumber(redis.call('GET', KEYS[1])) or now
if tat < now then tat = now end
if tat - now > tau then
  return 0
end
redis.call('SET', KEYS[1], tat + T, 'PX', math.ceil(tat - now + T + tau))
return 1
```

一个 key、一个整数、一条 `SET`，QPS 再高也只是一次 GET 加一次 SET。腾讯、Cloudflare 这类高并发入口的限流基本都落在 GCRA 或它的变体上。Redis 官方没有内置 GCRA 命令，需要额外模块（`redis-cell` 提供 `CL.THROTTLE`），8.12 随包分发的模块里不含它。

### Comparison

选型只看三个问题：

- 配额要求精确吗？要精确就不能用固定窗口，也不要用滑动窗口计数的估算值做安全边界
- 内存能随请求量涨吗？不能就排除滑动窗口日志
- 需要允许突发吗？需要就选令牌桶或 GCRA，固定窗口的"突发"是缺陷而不是特性

高 QPS + 严格配额 + 低内存，这三个条件同时成立时只剩 GCRA。固定窗口只适合粗粒度保护（比如"单 IP 每分钟 1000 次"这种防爬场景），它的双倍突发放行通常可以接受。

## Atomicity

限流的每一步都是"读—算—写"，而 Redis 的单命令原子性只覆盖单条命令。

| 方式 | 能读到中间结果做判断 | 集群约束 | 适用 |
| :-- | :-- | :-- | :-- |
| 单条 `INCR` | 能（返回值就是计数） | 无 | 固定窗口这种"只加不减"的 |
| `MULTI`/`EXEC` | **不能**，命令排队后一起执行 | 多 key 需同槽 | 几乎不适用限流 |
| `WATCH` + 重试 | 能 | 多 key 需同槽 | 低频场景，重试成本高 |
| Lua 脚本 | 能 | 所有 `KEYS` 必须同槽 | 默认选择 |

`MULTI`/`EXEC` 不能用于限流的根本原因是：事务里的命令看不到彼此的结果，无法根据"当前计数是多少"决定"要不要放行"。它只能保证"一起成功或一起失败"，而限流要的是"根据中间状态做分支"。

`WATCH` 能做分支，但每次冲突都要重试整个读改写，高并发下限流器自己先被打爆。

Lua 是唯一同时满足"能分支"和"一次 RTT"的方式。要守住三条：所有 key 走 `KEYS` 传（不要在脚本里拼 key 名，集群下无法路由）、脚本要短（执行期间阻塞整个实例）、必须可重入地设过期（脚本重复执行不会留下永久 key）。

## Cluster Quota

单实例的限流很直接，集群下"配额放哪"才是设计核心。

![集群下限流配额的三种放法](img/rate-limit-shards.svg)

图读法：三列是三种配额分布方式。左列把所有限流 key 塞进同一个槽，配额精确但吞吐锁死在单核；中列按用户哈希散开，吞吐线性扩展但总量会漂；右列把限流独立成一套实例，精度与扩展都拿到，代价是多一个故障域。底下三行是两个无论选哪种都要提前定的问题。

**同槽单点。** 所有限流 key 用同一个 hashtag（`rl:{global}:{uid}`），保证落在同一个槽。全局配额精确，但全部写入压在一个分片上，吞吐上限就是单核处理 `EVAL` 的能力，几千 QPS 就会看到延迟。

**分片配额。** key 按用户哈希自然散开，每个槽只负责自己那部分用户的配额。舍入误差按片累积：10 个分片、每片 100，实际放行可能在 900 到 1100 之间。分片越多偏差越大，但吞吐线性扩展——这是高 QPS 场景的常见选择，偏差用"每片少配 10%"来吸收。

**独立实例。** 限流用单独的 Redis 部署，业务 Redis 不承担计数。精度和扩展性都能拿到，代价是跨一次网络 RTT、多一套部署与监控。网关层的全局限流通常这么做。

没有第四种。想"既精确又无限扩展"是不可能的：精度要求所有计数可见，可见就意味着一个决策点，决策点就是瓶颈。

## Local and Global

生产环境的限流通常是两级的：本地计数器做粗筛，Redis 做精算。

- 本地层：进程内的令牌桶或固定窗口，配额设为全局配额的 1/N（N 为实例数），只处理"明显超量"的请求，不占网络
- 全局层：Redis 计数，处理跨实例的精确配额

本地层的好处是挡住绝大部分恶意流量，Redis 只处理"看似正常"的请求；坏处是实例数一变，本地配额就要跟着调，而且实例间负载不均时会出现"某个实例先耗尽"。用"本地配额 = 全局 / 实例数 × 1.2"这类带余量的算法缓解。

反过来，只在本地做限流就是前面说的"实际放行 = 配额 × 实例数"，扩容即失效。Kubernetes 环境下实例数随时变，这种错误特别容易发生。

## Failure Mode

限流器本身是一个依赖，它挂了怎么办必须提前定，不能等出事再想。

| 场景 | 建议 | 理由 |
| :-- | :-- | :-- |
| 业务保护型（防雪崩、防刷） | fail-open + 本地兜底 | 限流是为了保护后端，限流器挂了还拒绝全部请求，等于自己制造故障 |
| 安全防护型（防撞库、防短信轰炸） | fail-closed | 放行的代价（真实资金、真实短信）高于拒绝的代价 |
| 计费/配额型（按量付费） | fail-closed + 异步补记 | 宁可少服务，不能超卖 |

fail-open 必须有本地兜底，否则"Redis 挂了"会直接变成"全部流量打到数据库"——正好是限流要防的那件事。本地兜底可以是一个进程内的固定窗口，阈值放大几倍，只求别让后端被打穿。

返回给客户端的应该是明确的 `429` 加 `Retry-After`，不要返回空数据伪装成功：调用方会把"成功但没数据"当成业务问题去重试，反而放大流量。

## Observability

限流器出问题时的表现往往是"悄悄失效"或"悄悄全拒"，两种都要有信号：

- **被拒比例**：按接口、按维度统计拒绝数。拒绝数突然归零通常是限流器失效（key 写错、脚本异常被吞），突然接近 100% 通常是配额配错或时钟异常
- **key 数量与内存**：`INFO keyspace` 看 db 里 key 总数，`SCAN` 抽样看前缀。空闲用户没设过期会让 key 数只涨不跌
- **脚本耗时**：`INFO commandstats` 里 `cmdstat_eval` 的 `usec_per_call`。Lua 阻塞主线程，单次超过 1 毫秒就要查是不是脚本里做了范围操作
- **脚本被杀**：`lua-time-limit` 默认 5 秒，超时后实例会开始对其他客户端返回 BUSY，只能用 `SCRIPT KILL`（脚本还没写）或 `SHUTDOWN NOSAVE` 收拾

限流脚本要按"最多几十微秒"设计：只做 `GET`/`INCR`/`SET`/`HSET` 这类单 key 操作，绝不在里面遍历集合或做 `KEYS`。

## Pitfalls

- **`EXPIRE` 每次重置**：计数只增不减，用户被永久封禁
- **`INCR` 与 `EXPIRE` 分开写**：中间断开就留下永久 key
- **用客户端时间算补充速率**：时钟漂移导致配额算错，且可被客户端篡改
- **限流 key 不设过期**：key 数量随用户数线性增长，内存慢慢被吃光
- **用 `MULTI` 做分支判断**：事务里看不到中间结果，逻辑必然写错
- **集群下 Lua 传多个不同槽的 key**：直接 `CROSSSLOT` 报错
- **只在本地限流**：扩容即失效，实际放行量是配额的 N 倍
- **fail-open 没有本地兜底**：Redis 挂掉时全部流量打到后端
- **把 `Retry-After` 省掉**：客户端立刻重试，限流反而放大流量

## Links

- [Lua](/docs/CS/DB/Redis/Lua.md)
- [Transaction](/docs/CS/DB/Redis/Transaction.md)
- [cluster](/docs/CS/DB/Redis/cluster.md)
- [Lock](/docs/CS/DB/Redis/Lock.md)
- [Cache](/docs/CS/DB/Redis/Cache.md)
- [monitoring](/docs/CS/DB/Redis/monitoring.md)

## References

1. [Redis 脚本编程](https://redis.io/docs/latest/develop/programmability/eval-intro/)
2. [Redis 事务](https://redis.io/docs/latest/develop/interact/transactions/)
3. [Redis Cluster 规范（槽与 CROSSSLOT）](https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/)
4. [redis-cell：GCRA 实现](https://github.com/brandur/redis-cell)
5. [Scaling your API with rate limiters](https://stripe.com/blog/rate-limiters)
