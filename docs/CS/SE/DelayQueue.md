## Introduction

延迟队列解决的是“**现在不做、到点再做**”：下单 15 分钟未支付自动关单、支付回调失败后按 10s / 1min / 5min 退避重试、优惠券到期前提醒。它与普通消息队列只差一点，但这一点决定了全部设计：消费时间不是“越快越好”，而是“**不早于**到期时刻”。

读这一页前先校准三处直觉：

- **轮询数据库看起来最笨，却常是起点**。`due_time` 索引 + 分批扫描就能跑出几千 TPS，真要解决的只是精度、扫描压力与多实例抢单。
- **时间轮是单机内存结构**。JDK `DelayQueue`、Netty `HashedWheelTimer` 只解决单进程内“高效等到点”；持久化、多副本、多天延迟都要自己补。
- **“一定投递”不等于“只投一次”**。到点触发与业务执行之间必有失败窗口，至少一次投递 + 消费端幂等才是完整承诺。

## Requirement Checklist

| 需求项 | 要问的问题 | 本案例取值（假设） |
| :-- | :-- | :-- |
| 业务对象 | 哪些任务需要延迟触发，负载是什么 | 订单关单、重试退避、券到期提醒、定时通知；消息体 ≤ 1 KB |
| 请求量 | 每秒写入多少条、日累计多少 | 日新增 2 亿条，峰值 1 万 TPS（节假日营销翻倍） |
| 延迟范围与精度 | 最短、最长多久，误差容忍多少 | 10 秒到 7 天；秒级精度，允许 ±1 秒抖动 |
| 可靠性 | 能不能丢、能不能重 | 不能丢；至少一次投递，业务按唯一键幂等 |
| 取消与改期 | 是否支持撤回、延迟修改 | 支持取消、改期；取消后不得再被消费 |
| 隔离与积压 | 慢任务会不会拖垮快任务 | 按业务 topic 隔离；积压时按到期时间顺序追赶 |

## Capacity Estimate

按假设值用 [Capacity](/docs/CS/SE/Capacity.md) 的骨架算一遍：

| 指标 | 计算 | 结果 |
| :-- | :-- | :-- |
| 平均写 QPS | 2 亿 ÷ 86,400 | 约 2,300 |
| 峰值写 QPS | 给定 | 约 1 万 |
| 平均到期投递 QPS | 与写入同量级（大部分最终被消费） | 约 2,300，峰值 1 万 |
| 7 天滞留消息数 | 2 亿 × 7 | 14 亿条 |
| 滞留存储 | 14 亿 × 约 200 B（msgId + 到期时间 + 状态 + 载荷） | 约 280 GB（压缩后更小） |
| 到期扫描批大小 | 每次搬运 500 条、每秒 20 批 | 单实例 1 万条/秒，按分区水平扩展 |

两个数字决定架构：**写与到期同量级**（不存在读写放大），**滞留量大**（7 天窗口意味着不能全放内存），所以核心是把「按时间排序的持久化存储」与「到点批量搬运」拆开，各自水平扩展。

## API Shape

| 接口 | 语义 | 说明 |
| :-- | :-- | :-- |
| `send(topic, payload, delayMs, dedupKey)` | 写入一条延迟消息 | 返回 `msgId`；`dedupKey` 窗口内去重 |
| `cancel(msgId)` | 取消尚未消费的消息 | 状态置 `CANCELLED`，搬运与消费前都要检查 |
| `modify(msgId, delayMs)` | 改期 | 写入新到期时间并递增版本号，旧桶条目失效 |
| `subscribe(topic, handler)` | 消费到期消息 | 至少一次；处理返回成功后才 ACK |
| `query(msgId)` | 查状态 | `PENDING / READY / PROCESSING / DONE / DEAD` |

## Architecture

![延迟队列的写入与到期投递路径](/docs/CS/SE/img/delayqueue-flow.svg)

<p>图 1. 延迟队列的写入与到期投递路径：写路径按 msgId 分区、带到期时间落入多级时间桶；搬运器扫到点桶批量投递到就绪队列；消费执行后经幂等与状态机落终态，取消与改期只改状态与版本。</p>

**写路径**：业务事务内写本地消息表或直接调用延迟队列服务 → 校验、去重、生成 `msgId` → 按 `msgId` 哈希分区（同一消息的写、取消、改期落在同一分区）→ 以到期时间写入存储与时间桶 → 返回。业务与消息的一致性用本地消息表 / 事务消息保证：订单落库成功才发延迟消息。

**到点搬运**：搬运器只做一件事——找到 `due_time <= now` 的消息，原子抢占（状态 `PENDING → READY` 或分段租约），批量投递到就绪队列（业务 MQ 或内部队列）。投递成功才标记已入队；失败留在桶里下一轮重试。多实例按桶或时间片分摊，避免重复搬运。

**消费执行**：消费者拉取就绪消息 → 先查状态（已取消则直接 ACK 跳过）→ 用业务唯一键做幂等 → 执行 → ACK 并落 `DONE`；失败按退避重试，超过次数进死信并告警。

## Data and Consistency

**实现方案对比**：

| 方案 | 做法 | 适用 | 代价 / 注意 |
| :-- | :-- | :-- | :-- |
| JDK `DelayQueue` | 内存优先队列，按到期时间排序 | 单进程、小规模、可丢 | 不持久，重启丢失；无跨实例协调 |
| Netty `HashedWheelTimer` | 时间轮，一格代表一个 tick | 单机高频短延迟（秒级） | 内存结构，任务多时槽内链表变长；不持久 |
| Redis ZSet | `score` 存到期时间戳，`ZPOPMIN` 或 Lua 原子弹出 | 跨进程、秒级延迟、中小规模 | 依赖 Redis 持久化与高可用；大成员数要分片；需处理取走的原子性 |
| MQ 延迟消息 | RocketMQ 延时级别 / RabbitMQ 延时插件 | 标准化、有重试与死信 | 延迟级别与上限受产品约束；精确到秒或自定义 |
| 数据库索引 | `due_time` 索引 + 状态 CAS 分批扫 | 长延迟（小时到天）、低频、要能查 | 扫描有压力；多实例抢占要 `SKIP LOCKED` 或 CAS |
| 多级时间桶 + 队列 | 秒桶 → 分桶 → 小时桶，溢出进上层桶 | 亿级滞留、长短混合延迟 | 实现复杂；桶要持久化；推进器要处理撮合与追帧 |

**多级时间桶**的思路：越近的时间分得越细。秒级桶放最近几分钟，分钟桶放最近几小时，小时桶放几天后的消息；一个推进器每秒把到点桶里的消息搬运到就绪队列，桶空了就把上一层桶拆到下一层。桶本身落 DB 或对象存储，搬运进度用游标记录。

**状态机与取消、改期**：消息状态从 `PENDING` 出发，可到 `READY → PROCESSING → DONE / RETRY / DEAD`，任意未终态可到 `CANCELLED`。取消只改状态，不物理删桶内条目，搬运与消费前各查一次；改期写新到期时间并递增 `version`，旧桶条目到期时版本不匹配直接丢弃。

**幂等**：消费端以业务键（订单号、`dedupKey`）做唯一索引或去重表，重复投递只生效一次。延迟消息携带 `attempt` 次数用于退避计算；重试次数上限与死信队列按业务配置，死信必须可查询、可重放。

## Timing Wheel Mechanics

以“秒级精度、最长 7 天”为例，单级时间轮无法同时满足精度与跨度：60 格 × 1 秒只覆盖 1 分钟，要覆盖 7 天就得 60 万格。多级时间轮把时间按“越近越细”分层：

| 层级 | 每格跨度 | 格数 | 覆盖范围 | 存放的消息 |
| :-- | :-- | :-- | :-- | :-- |
| L0 | 1 秒 | 60 | 1 分钟 | 1 分钟内到期 |
| L1 | 1 分钟 | 60 | 1 小时 | 1 分钟到 1 小时 |
| L2 | 1 小时 | 24 | 1 天 | 1 小时到 1 天 |
| L3 | 1 天 | 7 | 7 天 | 1 天到 7 天 |

落桶与推进规则：

- **落桶**：新消息按到期时间找到它能落入的最细层级。`delay = 15 分钟` → L1 第 15 格；`delay = 3 天` → L3 第 3 格。落点向上取整到格边界，保证最早触发时刻不早于到期时间（宁可晚一秒，不可提前消费）。
- **推进**：推进器每秒推进 L0 一格，把当前格里的消息批量交给投递器；L0 转满一圈（60 秒）推进 L1 一格，把该格的消息按分钟拆到 L0 的对应格；L2、L3 依次类推。
- **降级**：消息只有被逐级降到 L0 才真正触发；降级只改索引位置，不改到期时间。桶目录需要持久化（按 `bucket_time` 分区或存桶键列表），推进器只扫当前桶键并记录游标，重启后从游标继续。
- **复杂度**：写入 O(1) 定位桶；每条消息在生命周期内最多逐级降级 3 次，均摊 O(1)；内存只存格与 `msgId` 索引，载荷留在持久化存储里。

**桶粒度怎么选**：先定最短延迟精度（秒级 → tick = 1 秒），再让每层格数约 60 左右（小时层 24、天层 7 按自然周期），层数 = ⌈log(最大延迟)⌉。如果最长延迟只有 1 小时，两级（秒 + 分）就够，不要机械堆四层。

## Storage Schema and State Transitions

消息表的关键字段与索引：

| 字段 | 类型 | 说明 |
| :-- | :-- | :-- |
| `msg_id` | bigint / varchar | 主键；雪花或分区内有序 ID |
| `topic` | varchar | 业务主题，用于隔离与路由 |
| `payload` | blob / json | 消息体，大载荷放对象存储只存引用 |
| `dedup_key` | varchar | 幂等去重键；与 `topic` 组合唯一 |
| `due_time` | bigint(ms) | 到期时间；查询主条件 |
| `status` | tinyint | `PENDING / READY / PROCESSING / DONE / RETRY / DEAD / CANCELLED` |
| `version` | int | 改期或状态变更时递增，用于 CAS 与旧桶失效 |
| `attempt` / `max_attempt` | int | 已尝试次数与上限 |
| `created_at` / `updated_at` | bigint(ms) | 写入与最后变更时间 |

索引：`uk (topic, dedup_key)`、`idx_due (status, due_time)`、`idx_topic_status (topic, status, updated_at)`。`idx_due` 让扫描只覆盖“未到终态且到点”的小集合，避免全表扫。

**状态流转**：

| 事件 | 起点 → 终点 | 幂等 / 并发控制 |
| :-- | :-- | :-- |
| 写入 | ∅ → `PENDING` | `msg_id` 主键；重复 `dedup_key` 直接返回已有 `msg_id` |
| 搬运抢占 | `PENDING` → `READY` | `WHERE msg_id = ? AND status = 'PENDING' AND version = ?` |
| 投递入队 | `READY` → `PROCESSING`（可选） | 入队成功才推进；失败留在 `READY` 等重扫 |
| 消费成功 | `PROCESSING` → `DONE` | CAS；已 `CANCELLED` 则直接 `DONE` 跳过 |
| 消费失败 | `PROCESSING` → `RETRY` | `attempt + 1`，写新的 `due_time`，`version + 1` |
| 重试耗尽 | `RETRY` → `DEAD` | `attempt >= max_attempt`；发告警，可人工重放 |
| 取消 | `PENDING / READY` → `CANCELLED` | CAS；不改桶，搬运与消费前各查一次 |
| 改期 | `PENDING` → `PENDING`（新 `due_time`） | `version + 1`；旧桶条目到期时版本不匹配直接丢弃 |

搬运器抢占到点消息的典型写法：

```sql
-- 在一个事务内连取带改时可用 SKIP LOCKED；跨事务则必须靠 CAS
SELECT msg_id, version FROM delay_message
WHERE status = 'PENDING' AND due_time <= NOW(3)
ORDER BY due_time LIMIT 500;

UPDATE delay_message
SET status = 'READY', updated_at = NOW(3)
WHERE msg_id = ? AND status = 'PENDING' AND version = ?;
```

跨事务“先查后改”靠 CAS 兜底：CAS 影响行数为 0 说明被其他实例抢走，跳过即可，不会重复搬运。

## Delivery Guarantees and Retry

端到端链路有三个“必须落盘确认”的点：**写入成功**（`PENDING` 已持久化）、**搬运成功**（已进入就绪队列）、**消费成功**（ACK 且落 `DONE`）。任一环节失败，消息都要留在能被重扫的状态里：

- 写入后业务事务未提交？用本地消息表 / 事务消息，业务落库成功才投递。
- 搬运后进程崩溃，未落 `READY`？消息仍是 `PENDING`，下一轮重扫再搬运（重复投递由消费端幂等接住）。
- 消费后 ACK 丢失？队列重投，消费端幂等键挡住重复执行。

**退避重试**：`attempt` 从 0 开始，按 10 秒 → 1 分钟 → 5 分钟 → 30 分钟递增，加 ±20% 随机抖动避免同一批失败任务同时重试；达到 `max_attempt`（如 8）进入 `DEAD`，死信按 topic 告警并支持按 `msg_id` 重放。每次 `RETRY` 都通过改期写回时间桶，而不是在消费者里 `sleep`。

**重复与顺序**：至少一次语义下重复不可避免，消费端以业务唯一键做幂等（唯一索引 / 去重表，TTL 覆盖最长重试窗口）。同一订单、同一用户的多个延迟任务需要有序时，按业务键分区保证局部有序；不要追求全局有序。

**消费端检查清单**：① 读最新状态，已 `CANCELLED` 直接 ACK 跳过；② 幂等键检查与业务执行放在同一事务边界内（或先占位再执行）；③ 成功才 ACK，失败让消息重投或走退避；④ 不在消费线程里长时间阻塞，慢任务另开线程池并设超时。

## Walkthrough: 一个 15 分钟订单超时关单

| 时刻 | 事件 | 状态与动作 |
| :-- | :-- | :-- |
| T0 | 用户下单成功，订单落库 | 本地消息表 / 事务消息触发 `send("order-close", {orderId}, 15min, dedupKey=orderId)`；消息写 `PENDING`，`due_time = T0 + 15min`，按 `msgId` 分区落桶 |
| T0+3min | 用户支付成功 | 支付回调先 `cancel(msgId)` 置 `CANCELLED`；消息仍在桶里，到点被搬运时检查状态直接丢弃 |
| T0+15min | L1 该分钟格降级到 L0 对应秒格 | 推进器触发降级，消息只换了索引位置，`due_time` 不变 |
| T0+15min+1s | 推进器扫到该秒桶 | 批量取出，CAS 置 `READY`，投递到就绪队列 |
| T0+15min+2s | 消费者收到 | 查状态 `READY` → 校验业务幂等键 → 执行关单（订单状态：待支付 → 已关闭）→ 落 `DONE` |
| 失败路径 | 消费时下游超时 | `attempt=1`，`RETRY` 改期到 10 秒后（`version+1`）；连续失败到上限进 `DEAD` 并告警 |
| 边界 | 节点重启 / 时钟回拨 | 推进器从持久化游标继续扫，消息不丢但可能延迟几秒；对外的承诺是“不早于到期 + 秒级延迟”，不是毫秒级精确 |

## Tuning and Trade-offs

| 参数 / 选择 | 建议 | 影响 |
| :-- | :-- | :-- |
| tick 粒度 | 1 秒；毫秒级延迟另开细分轮 | 粒度越细，推进越频繁、内存越大 |
| 批大小 | 200–500 条 / 批 | 太大会瞬时打爆下游，太小搬运吞吐不够 |
| 分区数 | 峰值写 QPS ÷ 单分区 500–1000 条/秒 | 分区间独立扩展；同一 `msgId` 固定分区 |
| 去重窗口 | 覆盖最长重试窗口（如 24 小时） | 太短会造成重复写入 |
| 最大延迟 | 超过 7 天用“日级定时任务触发 + 再入队” | 减少时间轮层级与滞留存储 |
| 存储选择 | 云上托管延时消息 / 自建 DB + 多级桶 | 托管省运维但受产品延迟级别与上限约束 |

**什么时候不要引入延迟队列**：低频（每天几条）、延迟很长（数天）、允许分钟级误差的任务，直接在业务表加 `due_time` 索引 + 定时任务分批扫更简单；多一个组件就多一份运维与故障面。

## Failure Modes

| 症状 | 根因 | 防线 |
| :-- | :-- | :-- |
| 到点消息丢了没消费 | 搬运成功但未落态，或存储丢数据 | 搬运与入队两阶段 + 状态追踪 + 兜底重扫；存储多副本持久化 |
| 同一消息被消费多次 | 至少一次语义 + 重试 | 消费端业务键幂等，去重表带过期时间 |
| 取消后仍被执行 | 消费前没查状态，或状态缓存过期 | 消费前读主状态；取消与消费用同一分区串行化 |
| 改期后旧时间仍触发 | 旧桶条目未失效 | `version` 比较，不匹配丢弃；新时间写新桶 |
| 大量消息同时到期打垮下游 | 同一时刻批量任务 / 整点活动 | 批量搬运限速、到期时间加随机抖动、下游限流与队列缓冲 |
| 扫描表拖慢数据库 | 高频 `due_time` 扫描无索引或锁表 | 覆盖索引分批扫、状态 CAS、`SKIP LOCKED`、读写分离 |
| 死信堆积无人看 | 业务持续失败，重试耗尽后静默 | 死信可查、积压与失败率告警、按 topic 隔离配额 |

## Links

- [SystemDesign](/docs/CS/SE/SystemDesign.md)
- [Capacity](/docs/CS/SE/Capacity.md)
- [Scheduled Task](/docs/CS/SE/Scheduled_Task.md)
- [MQ](/docs/CS/MQ/MQ.md)
- [Reliability](/docs/CS/SE/Reliability.md)
- [RateLimiter](/docs/CS/SE/RateLimiter.md)

## References

1. [Netty HashedWheelTimer](https://netty.io/4.1/api/io/netty/util/HashedWheelTimer.html)
2. [Redis Sorted Sets](https://redis.io/docs/latest/data-types/sorted-sets/)
3. [Apache RocketMQ](https://github.com/apache/rocketmq)
4. [RabbitMQ Delayed Message Plugin](https://github.com/rabbitmq/rabbitmq-delayed-message-exchange)
5. [Amazon SQS Delay Queues](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-delay-queues.html)