## Introduction

系统设计与架构设计是同一件事的两面：**在约束下决定系统长成什么形状，并让这个形状在流量与故障下站得住**。系统设计偏「从需求到可运行方案」的过程与取舍，架构设计偏「长期最难变更的决策」的结构与特征（[Architecture](/docs/CS/SE/Architecture.md)）。

读这一组页面前，先校准四处直觉：

- **先问约束，再谈方案**。脱离流量、数据量、团队与预算谈"微服务还是单体""要不要上缓存"都是空谈；约束变了，正确答案跟着变。
- **没有免费的高可用**。冗余、多活、重试、缓存每一件都要用复杂度或成本换，能不能兜住故障取决于有没有被演练过。
- **会背名词不等于会设计**。缓存、限流、熔断是零件；系统设计考的是把它们沿一条链路装成一套能扛住峰值的整体。
- **设计即取舍**。每件武器都有代价——缓存换来一致性窗口，冗余换来成本，拆分换来分布式复杂度；能说清"放弃了什么、为什么"，比背出组件名更像设计。

## Mental Model

![系统设计的五层阶梯](./img/system-design-ladder.svg)

<p>图 1. 系统设计的五层阶梯：自下而上是五层依赖——下层不成立时，上层的技巧都只是在放大问题。</p>

读这张图的顺序是**自下而上**：需求与约束没问清，架构风格就无从选；边界画错了，后面加再多缓存与限流也只是把错误放大。每一层回答什么、代表工具是什么、坏了长什么样，看这张表：

| 层 | 回答的问题 | 代表工具 | 失效症状 | 去哪读 |
| :-- | :-- | :-- | :-- | :-- |
| ① 需求与约束 | QPS、数据量、延迟 SLO、可用性、预算分别是多少 | 需求清单、容量估算 | 设计做完才发现过不了容量关 | [Capacity](/docs/CS/SE/Capacity.md) |
| ② 架构风格与边界 | 系统切成几块、边界在哪、模块怎么交互 | 架构风格、DDD、C4 / 4+1 视图 | 边界画错，改一处动全身 | [Architecture](/docs/CS/SE/Architecture.md) |
| ③ 数据与一致性 | 数据放哪、怎么保持一致、缓存怎么用 | 事务、缓存、锁、一致性模型 | 数据不一致、缓存击穿、死锁 | [Transaction](/docs/CS/SE/Transaction.md) |
| ④ 流量与韧性 | 峰值怎么扛、故障怎么撑过去 | 限流、熔断、降级、冗余、多活 | 雪崩、重试风暴、单点故障 | [Reliability](/docs/CS/SE/Reliability.md) |
| ⑤ 场景演练 | 把上面所有手段合起来，解一个具体系统 | Feed、秒杀、直播、IM、计数服务 | 名词都会，设计不成体系 | [Feed](/docs/CS/SE/Feed.md)、[Counting](/docs/CS/SE/Counting.md) |

反向自查更快：手上已有症状时，先判断它该去哪一层，而不是从缓存开始一路试：

| 手上的症状 | 该去的那一层 |
| :-- | :-- |
| "流量还没上来，机器先满了" | 需求与约束没算清，回第 ① 层做容量估算 |
| "改一个功能动了半个系统" | 边界问题，回第 ② 层看架构风格与 DDD |
| "数据对不上、库存超卖" | 一致性问题，去第 ③ 层看事务与锁 |
| "一次促销整个站雪崩" | 韧性问题，去第 ④ 层看限流、熔断与降级 |
| "会背八股但一画系统就散" | 缺场景演练，去第 ⑤ 层做案例 |

## The Four Highs

中文技术圈习惯用「四高」概括系统设计的目标：高并发、高性能、高可用、高安全。它们不是四套互不相干的技术，而是同一个系统在四个方向上的拉扯：

| 维度 | 关心什么 | 关键指标 | 主要手段 | 去哪读 |
| :-- | :-- | :-- | :-- | :-- |
| 高并发 | 同一时刻大量请求压上来时，系统仍能平稳处理 | QPS / TPS、并发连接数、排队时长 | 水平扩展、无状态化、分片、异步削峰、缓存扇出、限流 | [Capacity](/docs/CS/SE/Capacity.md)、[RateLimiter](/docs/CS/SE/RateLimiter.md)、[Counting](/docs/CS/SE/Counting.md) |
| 高性能 | 单个请求足够快，单位资源产出足够多 | 延迟 P99、吞吐、CPU / 内存利用率 | 缓存、减少 IO 次数、批处理、异步并发、算法与机器级优化 | [Performance](/docs/CS/SE/Performance.md)、[Cache](/docs/CS/SE/Cache.md)、[Optimize](/docs/CS/SE/Optimize.md) |
| 高可用 | 部分组件故障时服务仍可用、数据不丢 | 可用性 N 个 9、MTTR、恢复时间目标 | 冗余、多活、超时重试幂等、熔断降级、隔离、演练 | [Reliability](/docs/CS/SE/Reliability.md) |
| 高安全 | 系统只被授权的人以授权的方式使用 | 漏洞与事件数量、越权拦截情况 | 认证鉴权、最小权限、加密脱敏、审计、WAF / RASP | [Reliability](/docs/CS/SE/Reliability.md)、[Security Engineering](/docs/CS/SE/Security_Engineering.md)、[Distributed Architecture](/docs/CS/Distributed/Architecture.md) |

![系统设计的取舍](./img/system-design-tradeoffs.svg)

<p>图 2. 系统设计的取舍：四对典型拉扯——左右两端不能同时拉满，裁判是第 ① 层的 SLO 与预算。</p>

**四高互相打架**。CAP 说明网络分区时一致性与可用性只能取一边；强一致复制会拉高写延迟（性能）；TLS、加解密、脱敏与鉴权要吃掉性能预算；多副本、多活与预留容量则直接变成账单——**成本是隐藏的第五条战线**。所以取舍的裁判不在技术偏好里，而在第 ① 层问出来的 SLO 与预算：

- 支付与账务：宁可慢一点、复杂一点，也要数据正确、不丢单（[Transaction](/docs/CS/SE/Transaction.md)、[掉单机制](/docs/CS/SE/掉单机制.md)）；
- Feed 与计数：读多写多，用秒级不一致换低延迟（[Feed](/docs/CS/SE/Feed.md)、[Counting](/docs/CS/SE/Counting.md)）；
- 秒杀：峰值下保核心（不超卖、快失败），非核心功能可以降级（[秒杀](/docs/CS/SE/秒杀.md)）。

## Toolbox

把五层阶梯落到具体系统时，反复出现的零件其实就这些。每引入一件，先写清两句话：**它替我扛了什么，又让我多背了什么**。

| 手段 | 主要作用的层 | 一句话作用 | 引入的新问题 | 去哪读 |
| :-- | :-- | :-- | :-- | :-- |
| 缓存（本地 / 分布式 / CDN） | 性能、并发 | 把读挡在更快的存储或更近的节点上 | 一致性、击穿 / 穿透 / 雪崩、内存成本 | [Cache](/docs/CS/SE/Cache.md) |
| 无状态化与水平扩展 | 并发 | 加机器就能加容量 | 状态外置到 DB / 缓存；数据层仍会成瓶颈 | [Architecture](/docs/CS/SE/Architecture.md) |
| 数据分片（Sharding） | 并发、存储 | 水平拆数据，突破单机容量上限 | 分片键选错、跨片查询与事务、扩容迁移 | [Partition](/docs/CS/Distributed/Partition.md) |
| 异步与消息队列 | 并发、韧性 | 削峰、解耦、最终一致 | 重复投递、顺序性、积压、端到端延迟变长 | [MQ](/docs/CS/MQ/MQ.md) |
| 限流 | 韧性 | 把入口流量截到系统能承受的量 | 阈值难定、可能误伤正常用户 | [RateLimiter](/docs/CS/SE/RateLimiter.md) |
| 熔断 | 韧性 | 下游坏了就快速失败，不跟着一起死 | 误判、半开策略与恢复抖动 | [CircuitBreaker](/docs/CS/SE/CircuitBreaker.md) |
| 降级 | 韧性 | 牺牲非核心功能，保住核心链路 | 要预先设计降级点与开关，否则临场没得降 | [Reliability](/docs/CS/SE/Reliability.md) |
| 超时、重试与幂等 | 韧性 | 兜住瞬时故障，保证重复请求结果一致 | 重试风暴、重复写（要靠幂等键与去重挡住） | [Reliability](/docs/CS/SE/Reliability.md)、[掉单机制](/docs/CS/SE/掉单机制.md) |
| 事务与一致性模型 | 数据 | 明确允许多大程度的不一致、怎么收敛 | 性能与可用性代价、补偿逻辑复杂 | [Transaction](/docs/CS/SE/Transaction.md) |
| 分布式锁 | 数据 | 跨进程互斥访问共享资源 | 锁超时与续期、死锁、持有者变慢拖住别人 | [Lock](/docs/CS/SE/Lock.md) |
| 可观测性 | 反馈 | 让线上状态可测量、可追踪 | 埋点成本、告警噪音 | [APM](/docs/CS/SE/APM.md) |

这张表不是拿来堆组件的清单。一个常见反模式是先把熟悉的箱子（Redis、MQ、分库分表）摆进架构图，再倒过来编需求——正确顺序永远是从第 ① 层往下推。

## Design Method

把上面的阶梯变成一条可执行的流程，每一步都有对应的分册与检查点。它可以正着用来做设计，也可以反着用来做评审：

1. **澄清需求与约束**：功能用例、请求量、读写比、延迟 SLO、一致性与预算，填 [Capacity](/docs/CS/SE/Capacity.md) 的 Requirement Checklist。
2. **换算容量**：DAU → 平均 QPS → 峰值 QPS → 计算 / 存储 / 带宽 / 连接数，得出集群量级与余量（[Capacity](/docs/CS/SE/Capacity.md)）。
3. **决定架构风格与边界**：单体还是服务化、模块怎么切、依赖方向怎么指，见 [Architecture](/docs/CS/SE/Architecture.md) 与 [DDD](/docs/CS/SE/DDD.md)。
4. **选数据与一致性方案**：库表归属、分片键、缓存与一致性、事务方案，见 [Transaction](/docs/CS/SE/Transaction.md)、[Cache](/docs/CS/SE/Cache.md)、[Lock](/docs/CS/SE/Lock.md)。
5. **布置流量与韧性防线**：超时、重试、幂等、限流、熔断、隔离、降级、冗余，见 [Reliability](/docs/CS/SE/Reliability.md)。
6. **落到场景**：用 Feed、秒杀、Live、IM、计数服务等具体系统把以上手段串一遍，见 [Feed](/docs/CS/SE/Feed.md)、[秒杀](/docs/CS/SE/秒杀.md)、[Live](/docs/CS/SE/Live.md)、[IM](/docs/CS/SE/IM/IM.md)、[Counting](/docs/CS/SE/Counting.md)。
7. **度量与演进**：用指标验证假设、用压测校准估算、用监控发现漂移，见 [Performance](/docs/CS/SE/Performance.md)、[Stress testing](/docs/CS/SE/Stress_testing.md)、[APM](/docs/CS/SE/APM.md)。

## Design Review Checklist

评审一个系统设计方案时，按这组问题过一遍，基本能覆盖五层阶梯上最容易漏的地方：

- 需求有数字吗？DAU、QPS、峰值倍数、数据量、P99、可用性、预算分别是多少。
- 单点在哪？每个单点的切换方式是什么，演练过吗？
- 每个远程调用都有超时、重试上限与降级吗？写操作幂等吗？
- 入口过载时先限流还是先降级，谁先被牺牲？
- 跨服务的一致性边界在哪？失败怎么补偿、怎么对账？
- 缓存与数据库谁是 Source of Truth？脏数据怎么失效、怎么修？
- 加机器能解决哪一层？卡住的是数据层、锁还是热点 key？
- 上线怎么灰度、怎么回滚？出问题时先看哪几个指标和告警？
- 这个方案放弃了什么？为什么它恰好匹配当前的规模与团队？

## Sub-guides

三本分册分别对应阶梯的第 ①、②、④ 层，第 ③ 层与第 ⑤ 层复用 SE 目录已有的深页：

| 分册 | 主要问题 |
| :-- | :-- |
| [Architecture](/docs/CS/SE/Architecture.md) | 有哪些架构风格，各自代价是什么？架构要用哪些视图描述？架构特征怎么度量与取舍？单体如何演进到微服务？ |
| [Capacity](/docs/CS/SE/Capacity.md) | 需求该怎么问？DAU 怎么换算成 QPS、存储、带宽与连接数？Little's Law 怎么用？有哪些估算陷阱？ |
| [Reliability](/docs/CS/SE/Reliability.md) | 几个 9 意味着多少停机？冗余与多活怎么设计？超时、重试、幂等、熔断、限流、降级各自管什么？怎么演练？ |

支撑页（按阶梯层）——不在三册内重复展开的横切主题：

| 层 | 页面 |
| :-- | :-- |
| ② 边界 | [DDD](/docs/CS/SE/DDD.md)、[registry](/docs/CS/SE/registry.md)、[中台](/docs/CS/SE/中台.md)、[Serverless](/docs/CS/SE/Serverless.md) |
| ③ 数据与一致性 | [Transaction](/docs/CS/SE/Transaction.md)、[Cache](/docs/CS/SE/Cache.md)、[Lock](/docs/CS/SE/Lock.md)、[Concurrency](/docs/CS/SE/Concurrency.md)、[Workflow](/docs/CS/SE/Workflow.md) |
| ④ 流量与韧性 | [RateLimiter](/docs/CS/SE/RateLimiter.md)、[CircuitBreaker](/docs/CS/SE/CircuitBreaker.md)、[Scheduled Task](/docs/CS/SE/Scheduled_Task.md)、[掉单机制](/docs/CS/SE/掉单机制.md) |
| ⑦ 度量 | [Performance](/docs/CS/SE/Performance.md)、[Optimize](/docs/CS/SE/Optimize.md)、[Stress testing](/docs/CS/SE/Stress_testing.md)、[APM](/docs/CS/SE/APM.md) |
| 横切 | [Requirements](/docs/CS/SE/Requirements.md)、[Release](/docs/CS/SE/Release.md)、[Incident](/docs/CS/SE/Incident.md)、[Chaos Engineering](/docs/CS/SE/Chaos_Engineering.md)、[Security Engineering](/docs/CS/SE/Security_Engineering.md)、[Evolution](/docs/CS/SE/Evolution.md) |
| ⑤ 场景 | [Feed](/docs/CS/SE/Feed.md)、[秒杀](/docs/CS/SE/秒杀.md)、[Live](/docs/CS/SE/Live.md)、[IM](/docs/CS/SE/IM/IM.md)、[Counting](/docs/CS/SE/Counting.md) |

## Case Library

三册给的是通用方法，案例则把方法用到具体题目上。这些案例都按同一骨架写——Requirement Checklist → Capacity Estimate → Architecture → Data and Consistency → Failure Modes——读的时候不妨先遮住方案，自己按 [Capacity](/docs/CS/SE/Capacity.md) 估一遍再对照：

| 案例 | 核心矛盾 | 解题主线 | 页面 |
| :-- | :-- | :-- | :-- |
| 秒杀 | 1 秒 50 万请求打同一批库存，绝不能超卖 | 逐层剪枝：前端 / CDN → 网关限流 → LocalCache → Redis 预扣 → MQ 异步下单 → 兜底 | [秒杀](/docs/CS/SE/秒杀.md) |
| Feed | 读放大：一次刷新要聚合几百人的发件箱；推与拉各有存储代价 | 推拉结合 + 并行拉取（MapReduce 思路）、游标分页、排序与缓存 | [Feed](/docs/CS/SE/Feed.md) |
| Live | 2 Tbps 出口带宽、百万长连接，时延与卡顿要平衡 | CDN 边缘分发、按场景选协议（RTMP / HLS / WebRTC）、房间消息多级扇出 | [Live](/docs/CS/SE/Live.md) |
| Counting | 读 QPS 是写的 150 倍以上；热点 key；原生 KV 的元数据比有效值还大 | Redis 热计数 + 异步批量刷 DB 账本 + 对账；热点拆 key、批量读 + 本地缓存 | [Counting](/docs/CS/SE/Counting.md) |
| IM | 千万级在线长连接，消息要可靠、有序、可回溯 | 接入网关、消息路由、离线消息、序号与去重、多通道拆分 | [IM](/docs/CS/SE/IM/IM.md) |
| 掉单 | 支付结果依赖异步通知，通知可能丢或处理失败 | 中间状态 + 主动查询 + 重试 + 幂等 + 定时对账 | [掉单机制](/docs/CS/SE/掉单机制.md) |

## Common Pitfalls

这些误区在评审与面试里高频出现，共同点是**跳过某一层直接给答案**：

| 误区 | 为什么错 | 正确思路 |
| :-- | :-- | :-- |
| 上来就摆组件 | 没问约束，方案与规模错配（十个用户也上微服务多活） | 先填 Requirement Checklist，再按层选组件 |
| 把 CAP 当"三选二" | 只有发生网络分区时才在 C 与 A 之间取舍，P 是分布式既定前提 | 问"分区时保一致还是保可用"，平时按 SLO 取舍 |
| 只看平均延迟 | 平均值掩盖长尾，用户感知的是 P99 | 用分位数与直方图度量（[Performance](/docs/CS/SE/Performance.md)） |
| 假设网络可靠、调用零延迟 | 分布式第一定律：网络不可靠、延迟不为零、带宽有限 | 超时、重试、幂等、背压与隔离（[Reliability](/docs/CS/SE/Reliability.md)） |
| 缓存当数据库 | 失效、穿透与一致性没设计，故障时全量回源打垮数据库 | 明确 Source of Truth，设计失效 / 回源 / 降级 |
| 限流阈值拍脑袋 | 定高了没保护，定低了浪费容量 | 压测 + 容量模型校准，再用演练验证 |
| 没有降级与开关 | 峰值来了现场改代码、临时砍接口 | 提前把开关、预案与切流做成配置并演练 |
| 分片键随手选 | 热点集中到一片，跨片查询与事务代价高 | 选高基数、分布均匀、贴合主要查询路径的键 |
| 过度设计 | 为想象的规模提前支付复杂度 | 演进式设计：满足当前约束，同时保留扩容路径 |

## Choosing

| 我想…… | 去读 |
| :-- | :-- |
| 估算一个系统的 QPS、存储与机器数 | [Capacity](/docs/CS/SE/Capacity.md) |
| 判断该用单体、SOA 还是微服务 | [Architecture](/docs/CS/SE/Architecture.md) |
| 弄清「四高」怎么拉扯、有哪些通用零件 | 本页 The Four Highs 与 Toolbox |
| 设计高可用、容错与降级方案 | [Reliability](/docs/CS/SE/Reliability.md) |
| 理解跨服务的一致性与事务 | [Transaction](/docs/CS/SE/Transaction.md) |
| 优化一个已经慢了的系统 | [Performance](/docs/CS/SE/Performance.md)、[Optimize](/docs/CS/SE/Optimize.md) |
| 压测验证容量与瓶颈 | [Stress testing](/docs/CS/SE/Stress_testing.md) |
| 设计发布流程、灰度与回滚 | [Release](/docs/CS/SE/Release.md) |
| 设计可观测性、SLI/SLO 与告警 | [APM](/docs/CS/SE/APM.md) |
| 线上出事故怎么响应与复盘 | [Incident](/docs/CS/SE/Incident.md) |
| 用受控实验验证系统韧性 | [Chaos Engineering](/docs/CS/SE/Chaos_Engineering.md) |
| 做威胁建模与安全评审 | [Security Engineering](/docs/CS/SE/Security_Engineering.md) |
| 改造遗留系统、平滑迁移 | [Evolution](/docs/CS/SE/Evolution.md) |
| 看一个完整系统怎么落地 | [Feed](/docs/CS/SE/Feed.md)、[秒杀](/docs/CS/SE/秒杀.md)、[Counting](/docs/CS/SE/Counting.md)、[Live](/docs/CS/SE/Live.md)、[IM](/docs/CS/SE/IM/IM.md) |

## Links

- [Architecture](/docs/CS/SE/Architecture.md)
- [Capacity](/docs/CS/SE/Capacity.md)
- [Reliability](/docs/CS/SE/Reliability.md)
- [DDD](/docs/CS/SE/DDD.md)
- [Transaction](/docs/CS/SE/Transaction.md)
- [Performance](/docs/CS/SE/Performance.md)

## References

1. [The System Design Primer](https://github.com/donnemartin/system-design-primer)
2. [凤凰架构：构建可靠的大型分布式系统](https://icyfenix.cn/)
3. [Software Architecture Guide - Martin Fowler](https://martinfowler.com/architecture/)
4. [Google SRE Book](https://sre.google/sre-book/table-of-contents/)
5. [Designing Data-Intensive Applications](https://dataintensive.net/)
6. [Microsoft Azure Architecture Center](https://learn.microsoft.com/en-us/azure/architecture/)
7. [AWS Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/)