## Introduction

> 版本基线：Redis 8.12.2。本篇只讲「把 Redis 当队列用」的模式与投递语义；Stream 的底层数据结构（rax 索引、listpack 打包、PEL 的内部表示）见 [struct/Stream](/docs/CS/DB/Redis/struct/Stream.md)，两者不重复。

Redis 是通用的内存数据存储，队列能力是社区的用法而不是它的设计目标。历史上先是用 List 的 `LPUSH`/`BRPOP` 拼一个阻塞队列，后来官方给了两种专门的消息模型：**Pub/Sub**（发布订阅）与 **Streams**（流）。

两者的分界线只有一条：消息存不存。Pub/Sub 是纯推送、即发即弃，服务器不保存；Streams 是追加式日志，支持消费者组、ACK 与重投。与 Kafka、RabbitMQ 相比，Redis 做 MQ 胜在零额外组件、延迟极低、与缓存共用一个实例，代价是缺少开箱即用的跨节点副本语义、分区再均衡，以及默认的持久化强度。

![Pub/Sub 与 Streams 投递语义](img/mq-semantics.svg)

图读法：上排箭头全部单向、离线即断；下排 XADD 落日志、XREADGROUP 领任务进 PEL、XACK 才销账，两套投递语义完全不同。

打假：XACK 之后消息不会消失——日志仍在，只是 PEL 清账；没确认的消息重连后仍在 PEL 里等 XAUTOCLAIM。

## Pub/Sub Pattern

Pub/Sub 是经典的发布/订阅：消息由服务器即时推送给当时在线的订阅者，然后丢弃。

- `SUBSCRIBE channel [channel ...]`：订阅频道。进入订阅态后只能执行 `SUBSCRIBE`/`UNSUBSCRIBE`/`PSUBSCRIBE`/`PUNSUBSCRIBE`/`SSUBSCRIBE`/`SUNSUBSCRIBE`/`PING`/`RESET`/`QUIT`，RESP3 下可发任意命令
- `PUBLISH channel message`：推送消息，返回收到消息的订阅者数量。返回 0 不代表出错，就是当时没人在线
- `PSUBSCRIBE pattern`：按 glob 订阅，命中时以 `pmessage` 形式送达，消息里带原始频道名
- `SSUBSCRIBE`/`SPUBLISH`（7.0 起）：分片 Pub/Sub，按频道名哈希到槽位，消息只在所属分片内传播，集群下可水平扩展

四个必须记住的特性：

- **at-most-once**：消息推送后不写入任何存储，没有重发机会
- **离线即丢失**：发布时有谁在线谁收到，断连期间的消息永远收不到
- **无消费者组、无 ACK**：不记录消费位点，也不知道谁处理了、处理成功没有
- **不隔离 db**：频道是全局的，`SELECT` 切库不影响 Pub/Sub，需要隔离只能靠频道名前缀

适用场景是"丢一两条不要紧、只要在线推送"：实时通知、聊天室、行情广播、配置热更新。拿它当任务队列是误用——worker 重启期间投递的任务会直接消失。

命令细节与键空间通知的用法见 [PubSub](/docs/CS/DB/Redis/PubSub.md)。

## Streams Pattern

Streams 是 5.0 引入的追加式日志，把"队列"该有的东西补齐了：持久化条目、单调 ID、消费者组、ACK、重投。

| 命令 | 作用 | 要点 |
| :-- | :-- | :-- |
| `XADD key [MAXLEN ...] * f v` | 追加条目 | ID 形如 `<毫秒>-<序号>`，`*` 自动生成；单条 O(1) |
| `XREAD [COUNT n] [BLOCK ms] STREAMS k id` | 直接读，不进 PEL | 无组语义，多消费者就是各自全量扇出 |
| `XGROUP CREATE key g id [MKSTREAM]` | 建组 | `MKSTREAM` 原子建流与组；`$` 表示只收新消息 |
| `XREADGROUP GROUP g c [BLOCK ms] STREAMS k >` | 领任务 | `>` 是未投递的新消息，投递即写入 PEL |
| `XACK key g id` | 确认 | 从 PEL 移除该 ID，O(1)；条目本身仍在日志里 |
| `XPENDING key g [start end count [c]]` | 查 PEL | 不带范围是汇总，带范围是明细（含 idle 与投递次数） |
| `XCLAIM` / `XAUTOCLAIM` | 认领 | 前者按 ID 精确认领，后者扫描 PEL 按空闲时间批量认领 |
| `XNACK`（8.8 起） | 主动释放 | 把消息推回 PEL 头部立即重投，不必等空闲超时 |
| `XACKDEL`（8.2 起） | 确认并删除 | 原子完成 ack 与删条目，`ACKED` 模式只删所有组都已确认的 |
| `XTRIM` / `MAXLEN` / `MINID` | 裁剪 | 控制内存；**按 ID 裁，不看有没有 ack** |

`XREADGROUP` 用具体 ID（而不是 `>`）读，读的是该组已经投递过的历史——可以用它重放，也可以用来查某个消费者的积压。

## Consumer Group and PEL

PEL（Pending Entries List）是 Streams 的核心抽象：每个消费组维护一张表，记录"哪些条目已经投递给谁、投递了几次"。理解它要抓住一点：**PEL 只存引用与计数，不存消息体**。消息体永远在日志里，所以裁剪和删除会与 PEL 打架。

一条消息从写入到最终消失，只有四段去向：

- 已追加未投递：在日志里，`XINFO GROUPS` 的 `lag` 统计的就是这一段
- 已投递未 ack：在日志里，且在某个消费者的 PEL 里，`pending` 统计的是这一段
- 已 ack：在日志里，PEL 已清账，但条目通常还留着，可被 `XRANGE` 重放
- 已删除：被裁剪或被显式删掉，日志里没有，PEL 里可能还留着悬空引用

![一条流消息在消费组里的去向与四种回收动作](img/stream-pel-recovery.svg)

图读法：上排是正常路径（投递→PEL→ACK），下排是从 PEL 出发的三条回收路径。XAUTOCLAIM 是被动的（等空闲超时），XNACK 是主动的（消费者自己说"我处理不了"），XACKDEL 管的是"什么时候能真删条目"。底部三条是裁剪与 PEL 打架的结果。

**别把 lag 和 pending 混起来看。** `XINFO GROUPS` 返回 `lag` 与 `pending` 两个数：`lag` 是还没投递给任何消费者的条目数（`entries-added` 减 `entries-read`，无法精确计算时为 `nil`），`pending` 是已投递但没 ack 的数量。只有 lag 大，说明消费能力不足；只有 pending 大，说明消费者拿了不 ack——后者往往是死循环重试或消费者已挂。

**消费者是否还活着**看 `XINFO CONSUMERS`：`idle` 是最后一次交互距今的毫秒数，`inactive` 是最后一次成功读取距今的毫秒数。不要用 `pending > 0` 判断死亡，正常在处理的消费者也有 pending。

## Delivery Semantics

- **Pub/Sub：at-most-once。** 即发即弃，订阅者报错、断网、重连都拿不到重发
- **Streams：at-least-once。** 消息在 `XACK` 前始终留在 PEL，消费者崩溃后可被重新投递，所以同一条消息**可能**被处理多次，投递计数器随之递增
- **exactly-once：不提供。** Redis 没有端到端的精确一次，要"不重不漏"只能业务侧配合幂等

重复的三个来源，处理方式不一样：

- 认领导致重复：消费者其实还在处理，但处理时间超过了 `min-idle-time`，消息被别的消费者抢走。根源是超时估小了
- ACK 失败导致重复：处理成功但 `XACK` 因网络或重启丢失，下次仍会被认领
- 主动释放导致重复：`XNACK SILENT` 之后被重投

三种都表现为"同一条消息被执行两次"，所以幂等不是可选项。反过来，**漏消息只有一个来源**：ACK 了但业务没真正完成。这类 bug 在 at-least-once 下不会被自动发现，必须靠业务对账。

## Claim and Release

消息卡在某个消费者手里时，有三种回收方式，代价和精度差别很大：

| 方式 | 触发者 | 判据 | 精度 | 适用 |
| :-- | :-- | :-- | :-- | :-- |
| 等消费者重连 | 无 | 消费者自己继续读 | 最高 | 短暂断连、进程还能恢复 |
| `XAUTOCLAIM` | 其它消费者 | `min-idle-time` 空闲超时 | 中，靠阈值猜 | 进程崩溃、机器下线 |
| `XNACK`（8.8 起） | 消费者自己 | 显式声明 | 高 | 优雅停机、明确的处理失败 |

`XAUTOCLAIM key group consumer min-idle-time start [COUNT n] [JUSTID]` 从 PEL 的 `start` 位置开始扫描，把空闲时间超过阈值的条目转给新消费者，返回下一个游标、被认领的列表、以及"条目已不存在"的悬空 ID。

`min-idle-time` 是整个方案里唯一需要拍的数字，定法很直接：**取单条消息 P99 处理耗时的 2 到 3 倍**。定小了会把正常在跑的消息抢走，造成重复处理（而且是"两个人同时处理"这种最糟的重复）；定大了故障恢复要等很久。所以它必须建立在有 P99 数据的基础上，不能拍脑袋。

`XNACK key group [SILENT|FAIL|FATAL] IDS numids id ...` 把消息从当前消费者手里推回，放到组 PEL 头部的 NACK 区，优先于其它空闲消息被重投——不必等阈值。三档决定投递计数器怎么变：

- `SILENT`：计数器递减，相当于撤销这次投递。用于优雅停机、与消息内容无关的失败
- `FAIL`：计数器不变。用于"我处理不了，但别人可能行"
- `FATAL`：计数器设为最大值，标记为永久失败，交给死信流程

释放后的消息在 `XPENDING` 里显示为空消费者，可被立即认领或重新读取。这套机制的价值在于：**故障恢复时间从"等超时"变成"立即"**，`min-idle-time` 也就可以设得更保守，减少误抢。

## Idempotency

at-least-once 的配套是幂等，落点有三个层次，能往上走就别留在下面：

- 消息 ID 去重表：用 Stream 的条目 ID（全局唯一、单调）作为幂等键，处理前先插入去重表，冲突即跳过。实现最简单，但需要一张有 TTL 的表，且"插入去重表"与"业务成功"之间仍有窗口——崩溃在两者之间会漏处理
- 业务键幂等：把幂等做在业务唯一键上（订单号、流水号），用数据库唯一索引或状态机（只允许 `待支付→已支付` 这类单向迁移）挡重复。这是最可靠的一层，因为它不需要额外表
- 状态快照比对：处理前读当前状态，若已是目标状态就跳过。适合"设置型"操作，不适合"累加型"操作

计数器、库存、余额这类"累加型"操作最容易出事：重复处理会真的多扣。要么改成"写目标值"而不是"加减值"，要么在唯一索引上加一条幂等流水。

## Trimming and Backlog

Stream 是追加式日志，不裁剪就会一直涨，直到撞上 `maxmemory`。

三种裁剪的取舍：

- `XADD key MAXLEN ~ 100000 * ...`：保留最近 N 条，`~` 表示按 listpack 节点整块修剪（可能多留几十条），比精确修剪省大量 CPU。绝大多数场景用这个
- `XADD key MINID ~ <id>`：按 ID 保留"新于某时间点"的条目。适合"我只关心最近一小时"的语义，配合时间计算更直观
- `XTRIM key MAXLEN|MINID ... [LIMIT n]`：手动裁剪，`LIMIT` 限制单次工作量，避免一次裁剪阻塞事件循环。适合定时任务里分批清理

**裁剪不看 ack。** 条目被裁掉后，消费组 PEL 里会留下悬空引用：`XPENDING` 还能看到它，`XACK` 也还能执行，但消息体已经取不到了。如果这个组还没处理完，消息就永久丢失。所以裁剪阈值必须远大于最大积压——`MAXLEN` 至少要覆盖"最坏情况下积压多久"。

8.2 起提供了带组感知的删除方式，用来替代"先 `XACK` 再 `XDEL`"的两步操作：

- `XACKDEL key group [KEEPREF|DELREF|ACKED] IDS n id ...`：原子完成 ack 与删除。`ACKED` 只删"所有组都已确认或从未读取"的条目，返回码区分"已删"与"仍有组需要"
- `XDELEX key [KEEPREF|DELREF|ACKED] IDS n id ...`：只删除，但控制对 PEL 的影响。`KEEPREF` 是默认值，保留引用（也就是主动制造悬空引用）；`DELREF` 强制从所有组 PEL 清除

单组消费的场景，`XACKDEL ... ACKED` 是正确写法；多组广播同一份流时，用它才能避免删掉别人还没读的数据。

积压告警要两个指标一起看：`lag` 持续增长说明消费能力不够（加消费者或加并发），`pending` 持续增长但 `lag` 平稳说明消费者拿了不 ack（查处理逻辑、查死循环、查是否已挂）。阈值按"积压条数 × 单条处理耗时"换算成可容忍的延迟时间，比直接定条数更有意义。

## Consumption Model

Streams 的消费者组在概念上类似 Kafka 的 consumer group：一个流被分摊给组内多个消费者，每个消费者只看到自己那份，实现负载均衡与横向扩展。差别在两个地方：

- **单键而非多分区**：分区只在"组内多个消费者"之间发生，不存在 Kafka 那种跨 broker 的多分区并行。吞吐瓶颈是持有这个 key 的那个节点
- **无再均衡**：换个消费者名就是新消费者，没有 rebalance 协议，也就没有 rebalance 风暴。组内消费者的增减是即时的，代价是需要自己保证消费者名稳定（用 Pod 名会导致每次重启都产生一个僵尸消费者，PEL 里全是它的积压）

集群模式下的约束来自命令层而不是 Streams 实现：多 key 命令要求所有 key 同槽，跨流 `XREAD` 要用 `{hashtag}` 强制同槽。消费者组天然绑定单键，不受多节点分摊。

消费者名不稳定是最常见的隐性故障：每次重启都注册一个新消费者，旧消费者的 PEL 永远没人认领，`XAUTOCLAIM` 却因为"新消费者很活跃"而没人去调。

## Persistence

Streams 的消息是否真持久，完全取决于 Redis 的持久化配置，而不是 Streams 自身：

- **RDB**：周期快照，两次快照之间的消息全丢
- **AOF**：`appendfsync everysec` 最多丢约 1 秒，`always` 基本不丢但吞吐骤降，`no` 交给操作系统
- **不持久化 + 淘汰**：纯内存运行时，`maxmemory` 触发淘汰同样会删掉整个 key，消息一起没

把 Redis 当可靠队列用，最低配置是 `appendonly yes` + `appendfsync everysec`，并且**绝不能**用 `allkeys-*` 淘汰策略——它会连队列 key 一起淘汰。队列与缓存混部时，要么分实例，要么至少用 `volatile-*` 并保证缓存 key 都有 TTL、队列 key 没有。

还要注意 AOF 重写：重写期间的 fsync 阻塞会导致写延迟毛刺，`no-appendfsync-on-rewrite yes` 能缓解但会延长可能丢数据的窗口。

## vs Kafka

| 维度 | Redis Streams | Kafka |
| :-- | :-- | :-- |
| 部署规模 | 单节点/主从；Cluster 下受多 key 槽位限制 | 原生分布式，多 broker 多分区 |
| 分区与再均衡 | 组内消费者分摊，无 rebalance 协议 | 多分区 + 消费者组再均衡 |
| 持久化 | 依赖 AOF/RDB 配置 | 默认落盘，按 retention 保留 |
| 吞吐/伸缩 | 极高吞吐但受单节点上限 | 为海量日志流设计，可到 PB 级 |
| 消息保留 | 内存容量与裁剪策略决定 | 时间/大小 retention，可回放历史 |
| 运维复杂度 | 几乎为零（复用已有 Redis） | 需独立集群、控制器选举 |

结论：Streams 更简单、更轻、延迟更低，但可扩展性与默认持久强度弱一个量级。轻量任务队列、事件缓冲、把 `LPUSH`/`BRPOP` 的临时方案换成带 ACK 的 Streams，是它真正的甜区。

## Use Cases

- **轻量任务队列**：Streams + 消费者组替代 `LPUSH`/`BRPOP`，换来 PEL、重投与可观测性
- **事件缓冲/削峰**：突发写事件先 `XADD` 进流，后端按处理能力消费
- **实时通知广播**：Pub/Sub 做在线推送（行情、聊天、配置热更）
- **延迟队列**：Stream 的 ID 含时间戳，可按时间范围 `XRANGE` 捞到期任务，配合定时触发
- **CQRS/事件溯源原型**：ID 有序、可重放，适合本地原型；生产级事件存储不要用它

## Pitfalls

- **Pub/Sub 丢消息**：即发即弃，需要可靠性换 Streams
- **Stream 无限增长**：不配 `MAXLEN`/`XTRIM` 就一路吃内存，直到撞 `maxmemory`
- **裁剪裁掉未 ack 的消息**：裁剪只按 ID，PEL 里的引用变悬空，消息体永久丢失
- **`min-idle-time` 拍太小**：正常处理中的消息被抢，变成两人同时处理
- **消费者名不稳定**：每次重启一个新消费者，旧 PEL 无人认领
- **把 lag 当积压**：lag 只算未投递，已投递未 ack 的部分要看 pending
- **持久化没开**：Streams 不是天然持久，重启即丢
- **混部 + allkeys 淘汰**：队列 key 被淘汰，等于静默丢消息
- **重复处理没幂等**："至少一次"意味着一定会有第二次，累加型操作要特别小心

## Links

- [Redis](/docs/CS/DB/Redis/Redis.md)
- [PubSub](/docs/CS/DB/Redis/PubSub.md)
- [struct/Stream](/docs/CS/DB/Redis/struct/Stream.md)
- [MQ 总纲](/docs/CS/MQ/MQ.md)
- [Kafka](/docs/CS/MQ/Kafka/Kafka.md)
- [CS 总纲](/docs/CS/CS.md)

## References

1. [Redis Pub/Sub](https://redis.io/docs/latest/develop/interact/pubsub/)
2. [Redis Streams](https://redis.io/docs/latest/develop/data-types/streams/)
3. [XADD](https://redis.io/docs/latest/commands/xadd/)
4. [XREADGROUP](https://redis.io/docs/latest/commands/xreadgroup/)
5. [XNACK](https://redis.io/docs/latest/commands/XNACK/)
6. [Redis 8.2 Streams 与 Bitmap 增强](https://redis.io/blog/redis-82-streams-bitmap/)
7. [Redis 版本生命周期](https://endoflife.date/redis)
