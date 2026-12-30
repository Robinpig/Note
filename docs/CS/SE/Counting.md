## Introduction

计数服务（点赞、评论、转发、播放数……）表面只是 `INCR`，实际是系统设计的常客：**写多、读多、热点集中、还要求不能丢**。Feed 流里每条内容都要带一组计数，一次刷新就是几十次读；爆款内容则会把这组计数变成全站最热的 key。

先校准三处直觉：

- **计数的准确性要求通常是「最终准确」而不是「强一致」**：差几毫秒没关系，丢一个赞或重复计就要靠去重与对账补回来。
- **难点不在自增本身**（Redis 一条命令就够），而在**热点 key 打满单分片**与**缓存与持久层之间的一致性**。
- **存储成本往往比 QPS 先爆**：一条计数如果按 Redis 原生 KV 存，元数据就占掉几十字节——这就是微博要自研 CounterService 的原因（见 [Feed](/docs/CS/SE/Feed.md)）。

## Requirement Checklist

| 需求项 | 要问的问题 | 本案例取值（假设） |
| :-- | :-- | :-- |
| 业务对象 | 谁有计数？有哪几种计数？ | 帖子、视频；赞、评论、转发、播放 4 类 |
| 请求量 | 日增对象数、日互动次数、读放大多少？ | 日增 1 亿条内容、日互动 10 亿次；每条内容被曝光时读 4 个计数 |
| 峰值特征 | 有无整点 / 活动峰？ | 峰值取均值的 5 倍 |
| 一致性 | 能接受计数短暂偏差吗？ | 最终一致：秒级到分钟级内准确，不能丢、不能重复 |
| 读取延迟 | 展示计数能等多久？ | P99 < 10 ms（嵌在 Feed 渲染链路里） |
| 数据保留 | 保留多久？删除怎么办？ | 与内容同生命周期 |
| 成本 | 内存与存储预算 | 单条记录尽量贴近有效字节 |
| 安全 | 刷量、重复点击怎么防？ | 同一用户对同一对象同一种类只计一次 |

## Capacity Estimate

按假设值用 [Capacity](/docs/CS/SE/Capacity.md) 的骨架算一遍：

| 指标 | 计算 | 结果 |
| :-- | :-- | :-- |
| 平均写 QPS | 10 亿 ÷ 86,400 | 约 1.2 万 |
| 峰值写 QPS | 1.2 万 × 5 | 约 6 万 |
| 写放大后的存储量 | 1 亿对象 × 4 类计数 = 4 亿条，每条 4 B | 有效值约 1.6 GB |
| 按原生 Redis KV 存的存储量 | 4 亿条 × 每条 65 B（key + value + 元数据） | 约 26 GB |
| 字段级读 QPS | 1 亿 DAU × 20 次刷新 × 20 条 × 4 字段 ÷ 86,400 | 约 185 万 |
| 折算成批量接口 | 1 亿 DAU × 20 次刷新 ÷ 86,400 | 约 2.3 万 QPS（峰值约 12 万），每请求 20 条 × 4 字段 |

两个数字决定架构：**读 QPS 比写大 150 倍以上**（必须批量读 + 本地缓存，不能逐条查），以及**原生 KV 的元数据比有效值大一个数量级**（必须聚合存储或压缩）。

## API Shape

| 接口 | 语义 | 说明 |
| :-- | :-- | :-- |
| `incr(objId, field, delta)` | 给对象某类计数加 delta | delta 通常为 1；是否去重由调用方或服务内保证 |
| `get(objId)` | 读单个对象的全部计数 | 单条查询，仅用于详情页 |
| `batchGet(objIds)` | 批量读多个对象的计数 | Feed 渲染路径用，一次 20 条 × 4 字段 |
| `set / delete` | 初始化 / 删除计数 | 随内容创建与删除 |
| `like(userId, objId)` | 带去重的计次操作 | 用去重集合或唯一索引保证只计一次 |

## Architecture

![计数服务读写路径](/docs/CS/SE/img/counting-write-path.svg)

<p>图 1. 计数服务的读写路径：写走「Redis 热计数 → 异步批量 → DB 账本」，读走「批量接口 → 本地缓存 → Redis → miss 回源」，再用对账任务把两边拉回一致。</p>

**写路径**：业务服务调用计数服务 → Redis 原子更新（`HINCRBY` 或 Lua）→ 经 MQ / 定时批量异步回写 DB 账本 → 对账任务定期修正偏差。实时值在 Redis，最终值在 DB。

**读路径**：Feed 渲染调 `batchGet`，优先本地缓存（几百毫秒到秒级 TTL 即可接受），未命中查 Redis，再未命中回源 DB 并回填。

**热点处理**：爆款内容会让某个 key 的写打满一个分片。把计数拆成多个 key（`key_1` … `key_N`，按用户 ID 或随机取模写入），读时求和；热点对象再用本地微批缓存合并写入，把对单个 key 的并发压下来。

## Data and Consistency

**Redis 数据结构选型**：

| 结构 | 用法 | 注意 |
| :-- | :-- | :-- |
| String | `INCR` / `DECR` / `INCRBY` | 原生不支持上下界，防超卖/防负数要用 Lua |
| Hash | 一个对象一个 key，字段是各类计数，`HINCRBY` | 省 key 元数据，是「按对象聚合」的默认选择 |
| Set | 记录「谁赞过」，去重与存在性判断 | 大对象会成大 key，按用户或 ID 范围分桶 |
| Lua 脚本 | 有上下界、多字段、关联扣减 | 检查与更新放进同一脚本，保证原子性 |

**去重**：同一用户重复点击不能重复计数。轻量做法是 Redis `SADD`（`userId` 入集合，返回 1 才 `INCR`）；精确账本靠 DB 唯一索引 `(userId, objId, type)`，Redis 只做实时近似。

**最终一致的四件套**：

1. **回写**：MQ 顺序消费或定时批量，把 Redis 增量写回 DB；失败重试，积压告警。
2. **对账**：定时全量 / 抽样比较 Redis 与 DB（或日志重算），不一致以账本为准修正缓存。
3. **幂等**：计数事件带唯一键（`userId + objId + type`），重复投递不会重复计。
4. **恢复**：Redis 开 AOF + 主从；丢了也能从 DB 账本 + MQ 日志重建。

**存储演进**（成本压过 QPS 时按这条路走）：原生 Redis KV（约 65 B/条）→ Hash 按对象聚合 → 分 Table / 冷热分离（热数据在内存、冷数据落 SSD，见 [Feed](/docs/CS/SE/Feed.md) 的 CounterService）→ 存在性判断改用 BloomFilter（Phantom）或位图。单个计数超过 `int` 上限（如爆款播放量）时，溢出到独立的溢出字典或 `long` 存储。

## Key Layout and Sharded Counters

| key / 表 | 结构 | 说明 |
| :-- | :-- | :-- |
| `cnt:{objId}`（Redis） | Hash：`like`, `comment`, `share`, `play` | 按对象聚合，摊薄每条记录的 key 元数据（原生 KV 约 65 B/条） |
| `cnt:{objId}:{field}:{shard}`（Redis） | String，自增 | 热点对象拆多 key：`shard = hash(userId) % N`，读时 `MGET` 求和 |
| `like:{objId}:{bucket}`（Redis Set） | `bucket = userId % 256` | 记录谁赞过，用于实时去重；按用户 ID 分桶避免大 key |
| `counter`（DB） | `obj_id`, `field`, `value`, `updated_at` | 最终账本，PK(`obj_id`, `field`) |
| `counter_log` | `id`, `obj_id`, `field`, `delta`, `event_id`, `created_at` | 事件流水，唯一索引(`event_id`) 幂等，可供重算与对账 |

**分片数怎么定**：爆款内容的点赞可能每秒上十万次，单分片 1–2 万 QPS 是安全水位；若热点写峰值 10 万 QPS，则拆 16 片。读侧要 `MGET` 16 个 key，但一次 pipeline 就能拿回，不增加往返次数。分片数不宜过大：分片越多，单对象读到的各片进度差异越大、回补与对账也越复杂。**字段与溢出**：`HINCRBY` 让同一 Hash 的字段共享过期策略；播放数可能超过 int32 上界，Redis 整数会自动升级到 int64，DB 侧用 `BIGINT`，展示端再格式化成「万 / 亿」。

## Write Path, Dedup and Buffering

**点赞、评论这类需要去重的互动**：

1. 风控与鉴权（用户是否被禁言、是否注销）；
2. 去重：Redis `SADD like:{objId}:{bucket} userId`，返回 1 才继续，返回 0 直接告知「已赞」；
3. 计数：`HINCRBY cnt:{objId} like 1`；热点对象走分片 `INCR cnt:{objId}:like:{shard}`；
4. 发事件到 MQ：`{eventId, objId, field, delta, userId}`，消费端写 `counter_log` 与 `counter` 账本，并清缓存；
5. 若 Redis 写成功而发 MQ 失败，用本地消息表（outbox）重试，不能静默丢——丢一个赞用户可能看不出，丢一片就是事故。

**播放数这类「可累计、可丢」的写**：不应每条都打 Redis。客户端按窗口（如 5 秒）聚合或抽样上报，服务端本地累加后批量 `INCRBY`，同对象同一窗口只发一次。**去重的边界**：Set 只保证实时去重窗口内的正确性，最终以 DB 唯一索引或 `counter_log.event_id` 为准，对账时能识别单边记账。

## Read Path and Caching

Feed 渲染路径上的计数读有两条要求：**批量**与**可降级**。

| 层 | 内容 | TTL | 说明 |
| :-- | :-- | :-- | :-- |
| 本地缓存 | `objId → {like, comment, share, play}` | 1–5 秒 | 吸收同屏重复曝光；一屏 20 条对象一次性加载 |
| Redis | 同上，pipeline / `MGET` | — | 本地未命中时批量取；热点对象对各分片值求和 |
| DB 账本 | `counter` | — | Redis 未命中或重建时回源，回填 Redis 并用短 TTL，避免脏值久留 |
| 空值缓存 | 不存在 / 新对象计数全为 0 | 30–60 秒 | 新对象被大量读取时防穿透 |

**读放大**：一屏 20 条 × 4 字段 = 80 个值；逐字段查 Redis 就是 80 次网络往返。用 `HGETALL` 一次取一个对象的 4 个字段，再 pipeline 取 20 个对象，往返压到 1 次；本地缓存命中时接近零开销。**一致性取舍**：点赞后立刻刷新看到旧值 1–2 秒是可接受的——用户自己的操作在客户端先乐观 +1，以请求成功为准，不依赖读路径强一致。

## Reconciliation and Recovery

计数可以最终一致，但必须**能对账、能修、能重建**：

| 机制 | 做法 | 触发 |
| :-- | :-- | :-- |
| 对账 | 定时抽样 / 全量比较 `counter` 与 `counter_log` 聚合值，差异超阈值告警并修正账本 | 每 5–10 分钟抽样热点，每日全量 |
| 修复 | 以 `counter_log` 为唯一事实重算 `counter`，再回写 Redis；修复幂等并记录版本 | 对账发现差异或 Redis 恢复后 |
| 重建 | Redis 全丢时从 DB 账本回填，或从 `counter_log` 重放当日增量 | 实例或机房级故障 |
| 幂等消费 | 每个事件带 `eventId`，`counter_log` 唯一索引挡重复 | MQ 至少一次投递与重试 |
| 缓存清理 | 账本更新后主动 `DEL` 对应 `cnt:*`，或用版本号让旧缓存失效 | 修复 / 回填后 |

**Redis 故障时的账**：Redis 最多丢尚未刷盘的增量；开 AOF（everysec）与主从，最坏丢 1 秒增量，靠 `counter_log` / MQ 重放补回。所以事件要先落 MQ 或本地 outbox，Redis 只是「快」，不是唯一的存储。

## Walkthrough: 一次点赞与刷新一屏 Feed

| 时刻 | 动作 | 结果 |
| :-- | :-- | :-- |
| T0 | 用户 A 给视频 X 点赞 | 风控放行 → `SADD like:X:3 A` 返回 1 → `HINCRBY cnt:X like 1`（热点时分片 `INCR cnt:X:like:k`）→ 发 MQ 事件 `e1` |
| T0+10ms | 用户 A 的客户端 | 乐观置为已赞、计数 +1；超时则提示稍后重试，不重复提交（按钮置灰 + 幂等键） |
| T0+50ms | 同一用户再次点击 | `SADD` 返回 0，直接返回已赞，不产生事件 |
| T0+100ms | 消费者收到 `e1` | `counter_log` 唯一索引插入成功 → `counter` 账本 `like + 1` → 清 Redis 缓存或等短 TTL 过期 |
| T1 | 用户 B 刷新 Feed（20 条 × 4 字段） | 本地缓存命中大部分；未命中的 `HGETALL` + pipeline 一次取回，P99 < 10 ms |
| T1+1s | 本地缓存过期后重读 X | 读到 Redis 中 +1 后的新值；若 Redis 失联则回源 DB 账本并回填 |
| T+10min | 对账任务抽样热点对象 | `counter` 与 `counter_log` 聚合一致；不一致（如 Redis 故障丢增量）则告警并按账本重算 |
| 异常 | 爆款视频点赞瞬时 20 万 QPS | 分片计数把写摊到 16 片；本地批合并把重复写压到每窗口一次；读侧 `MGET` 16 片求和 |
| 异常 | 用户狂刷点赞 | Set 去重 + 风控频控拦截，单用户同一对象只产生一条事件 |

## Tuning and Trade-offs

| 决策点 | 可选项 | 建议 |
| :-- | :-- | :-- |
| 存储结构 | String / Hash / 分片计数 / DB 直接写 | 常规对象 Hash 聚合；热点对象分片计数；DB 只做账本 |
| 分片数 | 1 / 8 / 16 / 32 | 按热点写峰值 ÷ 单分片安全 QPS 估算，一般 16 片起；读侧 pipeline 求和 |
| 读路径 | 逐条读 / 批量读 / 本地缓存 | Feed 必须批量 + 本地短缓存；详情页可直读 Redis |
| 一致性 | 强一致 / 秒级最终一致 / 分钟级 | 秒级最终一致足够；互动先去重再计数，展示允许短暂偏差 |
| 去重方式 | Set / 位图 / DB 唯一索引 | 实时去重用 Redis Set（大对象分桶）；最终去重靠 `event_id` 唯一索引 |
| 弱一致计数 | 逐条上报 / 客户端聚合 / 抽样 | 播放数客户端按窗口聚合或抽样，服务端本地累加后批量写 |
| 回写方式 | 同步写 DB / 定时批量 / MQ 异步 | MQ 异步 + 定时批量；本地 outbox 兜底，保证不丢增量 |
| 大 key 治理 | 限制 Set 大小 / 分桶 / 拆分字段 | 按 `userId % 256` 分桶；单 key 大小监控阈值告警 |

## Failure Modes

| 症状 | 根因 | 防线 |
| :-- | :-- | :-- |
| 爆款内容的计数写不进去，单分片被打满 | 热点 key | 多 key 打散（`key_1…key_N`）+ 本地批合并 + 扩容 |
| 赞数丢了 / 重复计 | Redis 故障丢内存、用户重复点击 | AOF + 主从、幂等去重键、定时对账补偿 |
| 缓存与 DB 长期不一致 | 回写失败没有重试或对账 | 失败重试 + 对账任务 + 偏差告警 |
| 内存持续上涨 | 原生 KV 的元数据浪费 | Hash 聚合、分 Table、冷热分离 |
| 单 key 变大拖慢集群 | 单个 Hash 字段无限增长 | 限制字段数、按对象拆 key、监控大 key |
| 读延迟高 | 读放大 + 逐条查 | 批量接口 + 本地缓存 + 聚合读 |

## Links

- [SystemDesign](/docs/CS/SE/SystemDesign.md)
- [Capacity](/docs/CS/SE/Capacity.md)
- [Cache](/docs/CS/SE/Cache.md)
- [Feed](/docs/CS/SE/Feed.md)
- [Reliability](/docs/CS/SE/Reliability.md)
- [RateLimiter](/docs/CS/SE/RateLimiter.md)

## References

1. [The System Design Primer](https://github.com/donnemartin/system-design-primer)
2. [Redis INCR](https://redis.io/docs/latest/commands/incr/)
3. [Feed 流系统的架构设计方案](https://kixuan.github.io/posts/feed/)
4. [feed流设计：那些谋杀你时间APP](https://www.woshipm.com/pd/773523.html)