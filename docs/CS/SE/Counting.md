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