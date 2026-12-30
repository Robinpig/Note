## Introduction

系统设计与架构设计是同一件事的两面：**在约束下决定系统长成什么形状，并让这个形状在流量与故障下站得住**。系统设计偏「从需求到可运行方案」的过程与取舍，架构设计偏「长期最难变更的决策」的结构与特征（[Architecture](/docs/CS/SE/Architecture.md)）。

这一页只管「约束 → 形状 → 取舍 → 评审」这条决策链；全生命周期里的过程、测试、发布、运维与组织见 [Engineering](/docs/CS/SE/Engineering.md) 枢纽页。读这一组页面前，先校准四处直觉：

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
| ① 需求与约束 | QPS、数据量、延迟 SLO、可用性、预算分别是多少 | 需求清单、容量估算 | 设计做完才发现过不了容量关 | [Capacity](/docs/CS/SE/Capacity.md)、[Requirements](/docs/CS/SE/Requirements.md) |
| ② 架构风格与边界 | 系统切成几块、边界在哪、模块怎么交互 | 架构风格、DDD、C4 / 4+1 视图 | 边界画错，改一处动全身 | [Architecture](/docs/CS/SE/Architecture.md)、[DDD](/docs/CS/SE/DDD.md) |
| ③ 数据与一致性 | 数据放哪、怎么保持一致、缓存怎么用 | 事务、缓存、锁、一致性模型 | 数据不一致、缓存击穿、死锁 | [Transaction](/docs/CS/SE/Transaction.md)、[Cache](/docs/CS/SE/Cache.md) |
| ④ 流量与韧性 | 峰值怎么扛、故障怎么撑过去 | 限流、熔断、降级、冗余、多活 | 雪崩、重试风暴、单点故障 | [Reliability](/docs/CS/SE/Reliability.md) |
| ⑤ 场景演练 | 把上面所有手段合起来，解一个具体系统 | Feed、秒杀、直播、IM、计数服务 | 名词都会，设计不成体系 | [Feed](/docs/CS/SE/Feed.md)、[Counting](/docs/CS/SE/Counting.md) |

这张表是**空间上的依赖关系**；阶梯之外还有两条横向主线贯穿每一层——**交付**（怎么安全上线：发布、灰度、回滚）与**度量**（怎么知道是否健康：指标、SLO、复盘）。后文另有一条**时间轴**（[Scaling Path](#scaling-path-从-0-到-1-亿)）回答"规模变了，阶梯上的答案怎么变"。

反向自查更快：手上已有症状时，先判断它该去哪一层，而不是从缓存开始一路试：

| 手上的症状 | 该去的那一层 |
| :-- | :-- |
| "流量还没上来，机器先满了" | 需求与约束没算清，回第 ① 层做容量估算 |
| "改一个功能动了半个系统" | 边界问题，回第 ② 层看架构风格与 DDD |
| "数据对不上、库存超卖" | 一致性问题，去第 ③ 层看事务与锁 |
| "一次促销整个站雪崩" | 韧性问题，去第 ④ 层看限流、熔断与降级 |
| "会背八股但一画系统就散" | 缺场景演练，去第 ⑤ 层做案例 |

## Numbers and Latency Intuition

估算不是把数字算到小数点后两位，而是**在几分钟里判断一个方案是否离谱**：延迟多一个量级就是另一类问题，存储多一个数量级就是另一套架构。这一节给三套直觉工具——常见操作的耗时数量级、从需求到资源的换算口径、可用性与停机时间——精确推导与压测校准交给 [Capacity](/docs/CS/SE/Capacity.md)、[Performance](/docs/CS/SE/Performance.md) 与 [APM](/docs/CS/SE/APM.md)。

![延迟数量级阶梯](./img/latency-ladder.svg)

<p>图 2. 延迟数量级阶梯：从 L1 到秒级超时，每级约差一到两个数量级；给 RPC、缓存、重试做估算时只取最近的一级。</p>

| 操作 | 数量级 | 直觉 |
| :-- | :-- | :-- |
| L1 缓存访问 | ~1 ns | CPU 几个周期，寄存器与 L1 命中 |
| 内存随机访问 | ~100 ns | 一次主存引用，比 L1 慢约 100 倍 |
| SSD 随机读（4K） | ~100 µs | NVMe 更快，但仍在百微秒级 |
| 同机房 RPC 往返 | ~0.5 ms | 一次 RPC 的起步价，串行十次就是 5 ms |
| 机械盘寻道 | ~10 ms | 随机 IO 的代价；顺序读写另算 |
| 跨地域 RTT | ~30–150 ms | 同地域几 ms，跨洋 150 ms 以上 |
| 一次超时窗口 | ~1 s | 重试预算按它算：1 s 超时 + 2 次重试可能拖到 3 s |

把需求换算成资源时，记住四个口径与各自的陷阱：

| 要算什么 | 口径 | 常见倍数与陷阱 |
| :-- | :-- | :-- |
| 峰值 QPS | DAU × 人均请求数 ÷ 86400 × 峰值倍数 | 峰值倍数按业务取 2–5，大促另算；别拿峰值推全年机器数 |
| 存储 | 日增条数 × 单条大小 × 保留天数 | 副本 2–3 份、索引膨胀 1.5–3 倍、压缩按 0.2–0.5 估 |
| 带宽 | 峰值 QPS × 平均响应体 × 8 | 按 bit 算再除 0.7 的有效利用率；图片与视频要走 CDN，别算进应用出口 |
| 连接数 | QPS × 平均处理时长 | 平均延迟掩盖长尾，连接池按 P99 与并发峰值留余量 |

可用性讨论前先换算成停机时间，否则"四个 9 和五个 9"只是口号：

| 可用性 | 年停机 | 月停机 | 典型形态 |
| :-- | :-- | :-- | :-- |
| 99% | 3.65 天 | 7.3 小时 | 内部工具、非核心后台 |
| 99.9% | 8.76 小时 | 43.8 分钟 | 大多数在线业务的基线 |
| 99.95% | 4.38 小时 | 21.9 分钟 | 有 SLA 的商业服务 |
| 99.99% | 52.6 分钟 | 4.4 分钟 | 支付、核心交易 |
| 99.999% | 5.3 分钟 | 26 秒 | 电信级与基础设施，成本陡增 |

以上全是**量级参照**，不是承诺值：同机房 RTT、SSD 延迟与单机 QPS 因硬件、虚拟化与内核参数变化很大，定方案前用压测对齐（[Stress testing](/docs/CS/SE/Stress_testing.md)）。

## Scaling Path: 从 0 到 1 亿

五层阶梯回答"系统由什么决定"，规模时间轴回答"什么时候该换答案"。最常见的过度设计不是技术选错，而是**提前把下一阶段的架构搬进当前阶段**：用户只有几千，却先为多活、分库、服务网格付了三年复杂度。每个阶段都有明确的触发信号；信号没出现时，升级只带来账单与债，不带来收益。

![规模演进路径](./img/scaling-path.svg)

<p>图 3. 规模演进路径：四个阶段的触发信号、典型动作、新瓶颈与新债；升级只解决触发信号指出的那一环。</p>

| 阶段 | 触发信号 | 典型动作 | 新瓶颈与新债 |
| :-- | :-- | :-- | :-- |
| ① 单机 MVP（0–1 万 DAU） | 用户量小，单机加单库扛得住；开发与验证速度是瓶颈 | 单体应用 · 主备数据库 · 本地缓存 · 基础监控与备份 | 单点靠备份兜；开始积累测试与文档债，架构债还少 |
| ② 读写分离 + 缓存（1 万–100 万） | 读 QPS 升高、库 CPU 打满、首屏延迟越线 | 主从读写分离 · 缓存与 CDN · 异步入队削峰 · 入口限流 | 数据写与热点 key；新债是缓存一致性、主从延迟、对账 |
| ③ 服务化 + 分片（100 万–5000 万） | 团队人数让一个仓库互相阻塞；单表过亿；发布频率被牵制 | 按边界拆服务 · 分库分表 · 网关与注册中心 · 链路追踪 | 跨服务事务、数据迁移、联调与发布协调；分布式复杂度与契约兼容债 |
| ④ 多活 + 单元化 + 平台化（5000 万以上） | 单地域故障不可接受、合规要求数据驻留、异地用户延迟高 | 多活与单元化 · 流量调度 · 混沌演练 · 平台工程与自助交付 | 一致性与成本指数上升；组织协作与全局容量规划成为瓶颈 |

按阶段推进时守住三条：**先让触发信号说话**（监控数据、压测结果、团队阻塞事实，而不是"听说微服务先进"）；**一次只跨一级**（单机直接跳单元化，等于同时欠下分布式与多活两笔债）；**升级前先还债**（测试网、契约、监控与回滚不到位时，拆分只会把问题放大到更多服务上）。各阶段的具体设计与案例见 [Architecture](/docs/CS/SE/Architecture.md)、[Capacity](/docs/CS/SE/Capacity.md)、[Reliability](/docs/CS/SE/Reliability.md)，遗留系统的平滑迁移见 [Evolution](/docs/CS/SE/Evolution.md)。

## The Four Highs

中文技术圈习惯用「四高」概括系统设计的目标：高并发、高性能、高可用、高安全。先把三个容易混的词分开：**高并发**是同一时刻扛得住多少请求，**高性能**是单个请求多快、单位资源产出多少，**可扩展性**是加机器能否线性换来容量——三者相关但不是一回事。它们也不是四套互不相干的技术，而是同一个系统在四个方向上的拉扯：

| 维度 | 关心什么 | 关键指标 | 主要手段 | 去哪读 |
| :-- | :-- | :-- | :-- | :-- |
| 高并发 | 同一时刻大量请求压上来时，系统仍能平稳处理 | QPS / TPS、并发连接数、排队时长 | 水平扩展、无状态化、分片、异步削峰、缓存扇出、限流 | [Capacity](/docs/CS/SE/Capacity.md)、[RateLimiter](/docs/CS/SE/RateLimiter.md)、[Counting](/docs/CS/SE/Counting.md) |
| 高性能 | 单个请求足够快，单位资源产出足够多 | 延迟 P99、吞吐、CPU / 内存利用率 | 缓存、减少 IO 次数、批处理、异步并发、算法与机器级优化 | [Performance](/docs/CS/SE/Performance.md)、[Cache](/docs/CS/SE/Cache.md)、[Optimize](/docs/CS/SE/Optimize.md) |
| 高可用 | 部分组件故障时服务仍可用、数据不丢 | 可用性 N 个 9、MTTR、恢复时间目标 | 冗余、多活、超时重试幂等、熔断降级、隔离、演练 | [Reliability](/docs/CS/SE/Reliability.md) |
| 高安全 | 系统只被授权的人以授权的方式使用 | 漏洞与事件数量、越权拦截情况 | 认证鉴权、最小权限、加密脱敏、审计、WAF / RASP | [Reliability](/docs/CS/SE/Reliability.md)、[Security Engineering](/docs/CS/SE/Security_Engineering.md)、[Distributed Architecture](/docs/CS/Distributed/Architecture.md) |

![系统设计的取舍](./img/system-design-tradeoffs.svg)

<p>图 4. 系统设计的取舍：四对典型拉扯——左右两端不能同时拉满，裁判是第 ① 层的 SLO、预算与合规要求。</p>

**四高互相打架**。CAP 说明网络分区时一致性与可用性只能取一边；强一致复制会拉高写延迟（性能）；TLS、加解密、脱敏与鉴权要吃掉性能预算；多副本、多活与预留容量则直接变成账单——**成本是隐藏的第五条战线**。所以取舍的裁判不在技术偏好里，而在第 ① 层问出来的 SLO、预算与合规要求：

- 支付与账务：宁可慢一点、复杂一点，也要数据正确、不丢单（[Transaction](/docs/CS/SE/Transaction.md)、[掉单机制](/docs/CS/SE/掉单机制.md)）；
- Feed 与计数：读多写多，用秒级不一致换低延迟（[Feed](/docs/CS/SE/Feed.md)、[Counting](/docs/CS/SE/Counting.md)）；
- 秒杀：峰值下保核心（不超卖、快失败），非核心功能可以降级（[秒杀](/docs/CS/SE/秒杀.md)）。

### Beyond the Four Highs

四高之外，还有四条战线同样决定方案能不能落地。它们不总是挂在嘴边的目标，但每一条都会在评审里变成否决票：

| 战线 | 关心什么 | 关键指标 | 主要手段 | 去哪读 |
| :-- | :-- | :-- | :-- | :-- |
| 可扩展性 | 加机器或加节点能否接近线性地换来容量 | 扩容线性度、分片均衡度、单点上限 | 无状态化、分片、读写分离、单元化 | [Capacity](/docs/CS/SE/Capacity.md)、[Architecture](/docs/CS/SE/Architecture.md) |
| 可运维性 | 能不能频繁、安全地改，出问题多久能恢复 | 部署频率、变更失败率、MTTR、告警可执行率 | CI/CD、灰度与回滚、可观测性、runbook | [Release](/docs/CS/SE/Release.md)、[APM](/docs/CS/SE/APM.md)、[Incident](/docs/CS/SE/Incident.md) |
| 可演进性 | 半年后接手的人改不改得动 | 变更成本、耦合度、契约兼容性、技术债 | 模块化与边界、契约先行、重构与绞杀者迁移 | [Evolution](/docs/CS/SE/Evolution.md)、[DDD](/docs/CS/SE/DDD.md) |
| 成本与合规 | 这套设计花多少钱、数据能不能这么放 | 单请求成本、资源利用率、预算、数据驻留与租户隔离 | 容量规划、冷热分层、弹性伸缩、脱敏与审计 | [Estimation](/docs/CS/SE/Estimation.md)、[Security Engineering](/docs/CS/SE/Security_Engineering.md) |

设计评审时把这三张裁判摆上桌：**SLO** 定可用性与延迟底线，**预算**定能花多少复杂度与钱，**合规**定数据能放哪、能留多久。任何取舍都应该能回答"拿哪一项换哪一项"。

## Toolbox

把五层阶梯落到具体系统时，反复出现的零件其实就这些。每引入一件，先写清两句话：**它替我扛了什么，又让我多背了什么**。

| 手段 | 主要作用的层 | 一句话作用 | 引入的新问题 | 去哪读 |
| :-- | :-- | :-- | :-- | :-- |
| 缓存（本地 / 分布式 / CDN） | 性能、并发 | 把读挡在更快的存储或更近的节点上 | 一致性、击穿 / 穿透 / 雪崩、内存成本 | [Cache](/docs/CS/SE/Cache.md) |
| 无状态化与水平扩展 | 并发 | 加机器就能加容量 | 状态外置到 DB / 缓存；数据层仍会成瓶颈 | [Architecture](/docs/CS/SE/Architecture.md) |
| 数据分片（Sharding） | 并发、存储 | 水平拆数据，突破单机容量上限 | 分片键选错、跨片查询与事务、扩容迁移 | [Partition](/docs/CS/Distributed/Partition.md) |
| 读写分离与 CQRS | 数据、并发 | 读走副本或读模型，写走主库 | 主从延迟、写后读不一致、读模型同步 | [Transaction](/docs/CS/SE/Transaction.md)、[Cache](/docs/CS/SE/Cache.md) |
| 对象存储与 CDN | 性能、成本 | 把大文件与静态资源挡在应用和源站之外 | 生命周期费用、私有链接、缓存刷新 | [Capacity](/docs/CS/SE/Capacity.md) |
| 搜索索引 | 性能 | 把复杂查询、分词与排序交给搜索引擎 | 数据同步延迟、索引膨胀、一致性问题 | [Architecture](/docs/CS/SE/Architecture.md) |
| 异步与消息队列 | 并发、韧性 | 削峰、解耦、最终一致 | 重复投递、顺序性、积压、端到端延迟变长 | [MQ](/docs/CS/MQ/MQ.md) |
| 批量与预计算 | 性能 | 把在线计算挪到离线，读时只取结果 | 数据新鲜度、重算成本、回填与回溯 | [Counting](/docs/CS/SE/Counting.md)、[Feed](/docs/CS/SE/Feed.md) |
| 限流 | 韧性 | 把入口流量截到系统能承受的量 | 阈值难定、可能误伤正常用户 | [RateLimiter](/docs/CS/SE/RateLimiter.md) |
| 熔断 | 韧性 | 下游坏了就快速失败，不跟着一起死 | 误判、半开策略与恢复抖动 | [CircuitBreaker](/docs/CS/SE/CircuitBreaker.md) |
| 降级 | 韧性 | 牺牲非核心功能，保住核心链路 | 要预先设计降级点与开关，否则临场没得降 | [Reliability](/docs/CS/SE/Reliability.md) |
| 超时、重试与幂等 | 韧性 | 兜住瞬时故障，保证重复请求结果一致 | 重试风暴、重复写（要靠幂等键与去重挡住） | [Reliability](/docs/CS/SE/Reliability.md)、[掉单机制](/docs/CS/SE/掉单机制.md) |
| 多活与单元化 | 韧性 | 故障只影响一个单元，流量可调度 | 数据同步冲突、全局一致性、成本上升 | [Reliability](/docs/CS/SE/Reliability.md)、[Distributed Architecture](/docs/CS/Distributed/Architecture.md) |
| 事务与一致性模型 | 数据 | 明确允许多大程度的不一致、怎么收敛 | 性能与可用性代价、补偿逻辑复杂 | [Transaction](/docs/CS/SE/Transaction.md) |
| 分布式锁 | 数据 | 跨进程互斥访问共享资源 | 锁超时与续期、死锁、持有者变慢拖住别人 | [Lock](/docs/CS/SE/Lock.md) |
| 数据生命周期 | 成本、合规 | 热温冷分层、TTL、归档与可证明删除 | 归档取回延迟、删除不彻底、审计成本 | [Evolution](/docs/CS/SE/Evolution.md) |
| API 网关与 BFF | 横切 | 统一接入、鉴权、限流与端侧裁剪 | 网关成为单点与瓶颈、BFF 重复逻辑 | [Distributed Architecture](/docs/CS/Distributed/Architecture.md) |
| 配置中心与开关 | 横切 | 不改代码改行为，支持灰度与降级 | 配置错误放量、开关债、变更审计 | [Release](/docs/CS/SE/Release.md) |
| 注册中心与服务发现 | 横切 | 服务实例的注册、健康检查与寻址 | 注册中心单点、推空保护、元数据一致性 | [registry](/docs/CS/SE/registry.md) |
| 可观测性 | 横切 | 让线上状态可测量、可追踪 | 埋点成本、告警噪音 | [APM](/docs/CS/SE/APM.md) |

这张表不是拿来堆组件的清单。一个常见反模式是先把熟悉的箱子（Redis、MQ、分库分表）摆进架构图，再倒过来编需求——正确顺序永远是从第 ① 层往下推。

## Design Method

把上面的阶梯变成一条可执行的流程，每一步都有明确的产出物与自检问题。它可以正着用来做设计，也可以反着用来评审；第 1 步没有数字就不该进第 2 步，最后一步没写清"放弃了什么"也不算完成。

![白板推演八步](./img/system-design-whiteboard.svg)

<p>图 5. 白板推演八步：每步产出都是下一步的输入——从需求与容量出发，经边界、数据、安全、韧性、发布观测，到演练与 ADR 收尾。</p>

1. **澄清需求与约束**：功能用例、请求量、读写比、延迟 SLO、可用性与预算、合规边界。产出 Requirement Checklist 与关键用例；自检："这些数字从哪来、峰值倍数凭什么取这个值"。见 [Requirements](/docs/CS/SE/Requirements.md)、[Capacity](/docs/CS/SE/Capacity.md)、[Estimation](/docs/CS/SE/Estimation.md)。
2. **换算容量**：DAU → 平均 QPS → 峰值 QPS → 计算 / 存储 / 带宽 / 连接数，得出集群量级与余量。产出容量估算表；自检："峰值与余量留了几倍，哪一层先撞墙"。见 [Capacity](/docs/CS/SE/Capacity.md) 与本页 [Numbers and Latency Intuition](#numbers-and-latency-intuition)。
3. **决定架构风格与边界**：单体还是服务化、模块怎么切、依赖方向怎么指。产出风格选择、模块或服务边界图（C4）；自检："边界为什么这么切，团队与发布是否匹配"。见 [Architecture](/docs/CS/SE/Architecture.md)、[DDD](/docs/CS/SE/DDD.md)。
4. **选数据、接口与一致性方案**：库表归属、分片键、索引、缓存、事务与一致性、接口契约与幂等键。产出数据模型与一致性方案；自检："谁是 Source of Truth，失败怎么补偿与对账"。见 [Transaction](/docs/CS/SE/Transaction.md)、[Cache](/docs/CS/SE/Cache.md)、[Lock](/docs/CS/SE/Lock.md) 与本页 [Data and API Design](#data-and-api-design)。
5. **安全与威胁建模**：画数据流与信任边界，按 STRIDE 逐类列威胁，确定鉴权、脱敏、审计与剩余风险。产出威胁清单与缓解措施；自检："谁会攻击我、从哪进来、偷走什么"。见 [Security Engineering](/docs/CS/SE/Security_Engineering.md)。
6. **布置流量与韧性防线**：超时、重试上限、幂等、限流、熔断、隔离、降级、冗余、背压。产出失败模式清单与防线设计；自检："入口过载时先牺牲谁，重试会不会变风暴"。见 [Reliability](/docs/CS/SE/Reliability.md)、[RateLimiter](/docs/CS/SE/RateLimiter.md)、[CircuitBreaker](/docs/CS/SE/CircuitBreaker.md)。
7. **发布、可观测与故障演练**：灰度、开关、回滚与数据 Expand-Contract，SLI/SLO 看板与可执行告警，演练计划（Game Day、混沌实验）。产出发布与回滚方案、看板与告警清单、演练计划；自检："怎么灰、怎么退、出问题先看哪个指标、谁值班"。见 [Release](/docs/CS/SE/Release.md)、[APM](/docs/CS/SE/APM.md)、[Incident](/docs/CS/SE/Incident.md)、[Chaos Engineering](/docs/CS/SE/Chaos_Engineering.md)。
8. **收尾：复盘代价与 ADR**：写下背景、决定、放弃的选项与后果，列出待验证假设与演进路径。产出 ADR 与风险清单；自检："这个方案放弃了什么，为什么恰好匹配当前的规模与团队"。见 [Documentation](/docs/CS/SE/Documentation.md)、[Evolution](/docs/CS/SE/Evolution.md)。

八步走完，再用前面的 [Case Library](#case-library) 挑一道相近的题，遮住方案自己推演一遍对照。

## Data and API Design

数据和接口是设计里最难回头改的部分——服务边界可以挪，数据一旦写错、接口一旦被外部依赖，改起来就是跨团队迁移。它们比服务活得久，所以值得单独用几条经验规则约束：

| 主题 | 经验规则 | 常见坑 |
| :-- | :-- | :-- |
| 数据归属 | 一份数据只有一个写入方（Source of Truth），其他服务通过接口或事件读 | 多服务直连同一张表，改表时全站停摆 |
| 建模与索引 | 写路径决定一致性与范式，读路径决定冗余与索引；只建查询用得到的索引 | 按"表结构整齐"设计而不看查询，或索引堆满拖慢写入 |
| 分页 | 大列表用游标（keyset）分页：`WHERE (sort_key, id) < (?, ?)` | 深分页用 OFFSET，越翻越慢且会漏数据 |
| 幂等 | 写接口带幂等键，服务端用唯一约束 + 去重记录兜底，明确去重窗口 | 只靠客户端"不重试"，网络超时照样重复写 |
| 契约演进 | 字段只增不删，先兼容再清理（Expand-Contract），破坏性变更走版本与新字段 | 直接改字段类型或语义，调用方静默出错 |
| 数据生命周期 | 设计之初就定保留期、TTL、热温冷分层、归档与可证明删除 | 数据只进不出，存储与合规成本失控 |
| 多租户 | 小租户共享表加 tenant_id 并强制隔离校验；大客户独立 schema 或单元 | 漏掉租户条件造成越权；大租户打满共享资源 |

这些规则在具体页面展开：事务与一致性见 [Transaction](/docs/CS/SE/Transaction.md)，分片键与迁移见 [Partition](/docs/CS/Distributed/Partition.md)，缓存的读写策略见 [Cache](/docs/CS/SE/Cache.md)，接口版本与弃用流程见 [Release](/docs/CS/SE/Release.md) 与 [Evolution](/docs/CS/SE/Evolution.md)，越权与租户隔离见 [Security Engineering](/docs/CS/SE/Security_Engineering.md)。

## Design Review Checklist

评审一个系统设计方案时，按六组问题过一遍，基本能覆盖五层阶梯与四条战线上最容易漏的地方：

**需求与约束**

- 需求有数字吗？DAU、QPS、峰值倍数、数据量、P99、可用性、预算分别是多少。
- 峰值是怎么算的？超出 10 倍时哪一层先崩，扩容路径是什么？
- 合规与数据驻留要求是什么？哪些数据不能出地域、多久必须删除？

**数据与一致性**

- 跨服务的一致性边界在哪？失败怎么补偿、怎么对账？
- 缓存与数据库谁是 Source of Truth？脏数据怎么失效、怎么修？
- 数据模型与索引是否按查询设计？有没有热点分区或超大表？怎么归档和删除？
- 写操作幂等吗？幂等键、去重窗口与唯一约束落在哪？

**流量与故障**

- 每个远程调用都有超时、重试上限与降级吗？重试风暴怎么防？
- 入口过载时先限流还是先降级，谁先被牺牲？有没有背压？
- 单点在哪？每个单点的切换方式是什么，演练过吗？
- 加机器能解决哪一层？卡住的是数据层、锁还是热点 key？扩容是线性的吗？

**安全与隐私**

- 谁可以调用这个接口？鉴权、越权与租户隔离怎么保证？
- 敏感数据在传输、存储、日志、缓存里都脱敏或加密了吗？
- 威胁模型做过吗？最大的三类威胁与缓解分别是什么？

**交付与观测**

- 上线怎么灰度、怎么回滚？数据库变更如果代码回退，数据能兼容吗？
- 出问题时先看哪几个指标和告警？告警有 runbook、有明确负责人吗？
- 有没有用故障演练（依赖挂、限流、切流）验证过预案？

**成本与组织**

- 这个方案放弃了什么？为什么它恰好匹配当前的规模与团队？写进 ADR 了吗？
- 单请求成本与账单大头是什么？成本随规模是线性还是超线性？
- 谁运行它、谁值班、出了事找谁？团队边界与系统边界一致吗？

## Sub-guides

三本分册分别对应阶梯的第 ①、②、④ 层，第 ③ 层与第 ⑤ 层复用 SE 目录已有的深页：

| 分册 | 主要问题 |
| :-- | :-- |
| [Architecture](/docs/CS/SE/Architecture.md) | 有哪些架构风格，各自代价是什么？架构要用哪些视图描述？架构特征怎么度量与取舍？单体如何演进到微服务？ |
| [Capacity](/docs/CS/SE/Capacity.md) | 需求该怎么问？DAU 怎么换算成 QPS、存储、带宽与连接数？Little's Law 怎么用？有哪些估算陷阱？ |
| [Reliability](/docs/CS/SE/Reliability.md) | 几个 9 意味着多少停机？冗余与多活怎么设计？超时、重试、幂等、熔断、限流、降级各自管什么？怎么演练？ |

支撑页（按阶梯层与横切主题）——不在三册内重复展开的内容：

| 层 | 页面 |
| :-- | :-- |
| ① 需求与约束 | [Requirements](/docs/CS/SE/Requirements.md)、[Estimation](/docs/CS/SE/Estimation.md) |
| ② 边界 | [DDD](/docs/CS/SE/DDD.md)、[registry](/docs/CS/SE/registry.md)、[中台](/docs/CS/SE/中台.md)、[Serverless](/docs/CS/SE/Serverless.md) |
| ③ 数据与一致性 | [Transaction](/docs/CS/SE/Transaction.md)、[Cache](/docs/CS/SE/Cache.md)、[Lock](/docs/CS/SE/Lock.md)、[Concurrency](/docs/CS/SE/Concurrency.md)、[Workflow](/docs/CS/SE/Workflow.md) |
| ④ 流量与韧性 | [RateLimiter](/docs/CS/SE/RateLimiter.md)、[CircuitBreaker](/docs/CS/SE/CircuitBreaker.md)、[Scheduled Task](/docs/CS/SE/Scheduled_Task.md)、[掉单机制](/docs/CS/SE/掉单机制.md) |
| ⑤ 场景 | [Feed](/docs/CS/SE/Feed.md)、[秒杀](/docs/CS/SE/秒杀.md)、[Live](/docs/CS/SE/Live.md)、[IM](/docs/CS/SE/IM/IM.md)、[Counting](/docs/CS/SE/Counting.md)；其余 15 篇见下方 Case Library |
| 横切：交付与度量 | [Release](/docs/CS/SE/Release.md)、[APM](/docs/CS/SE/APM.md)、[Incident](/docs/CS/SE/Incident.md)、[Chaos Engineering](/docs/CS/SE/Chaos_Engineering.md)、[Performance](/docs/CS/SE/Performance.md)、[Optimize](/docs/CS/SE/Optimize.md)、[Stress testing](/docs/CS/SE/Stress_testing.md) |
| 横切：安全与演进 | [Security Engineering](/docs/CS/SE/Security_Engineering.md)、[Evolution](/docs/CS/SE/Evolution.md) |
| 横切：质量与协作 | [Quality](/docs/CS/SE/Quality.md)、[Test](/docs/CS/SE/Test.md)、[Documentation](/docs/CS/SE/Documentation.md)、[Platform Engineering](/docs/CS/SE/Platform_Engineering.md) |

## Case Library

三册给的是通用方法，案例则把方法用到具体题目上。这些案例按同一骨架写——Requirement Checklist → Capacity Estimate → API Shape → Architecture → Data and Consistency → 深层设计（存储、读写路径、幂等、对账与 Walkthrough）→ Failure Modes——读的时候不妨先遮住方案，自己按 [Capacity](/docs/CS/SE/Capacity.md) 估一遍再对照：

| 案例 | 核心矛盾 | 解题主线 | 页面 |
| :-- | :-- | :-- | :-- |
| 秒杀 | 1 秒 50 万请求打同一批库存，绝不能超卖 | 逐层剪枝：前端 / CDN → 网关限流 → LocalCache → Redis 预扣 → MQ 异步下单 → 兜底 | [秒杀](/docs/CS/SE/秒杀.md) |
| Feed | 读放大：一次刷新要聚合几百人的发件箱；推与拉各有存储代价 | 推拉结合 + 并行拉取（MapReduce 思路）、游标分页、排序与缓存 | [Feed](/docs/CS/SE/Feed.md) |
| Live | 2 Tbps 出口带宽、百万长连接，时延与卡顿要平衡 | CDN 边缘分发、按场景选协议（RTMP / HLS / WebRTC）、房间消息多级扇出 | [Live](/docs/CS/SE/Live.md) |
| Counting | 读 QPS 是写的 150 倍以上；热点 key；原生 KV 的元数据比有效值还大 | Redis 热计数 + 异步批量刷 DB 账本 + 对账；热点拆 key、批量读 + 本地缓存 | [Counting](/docs/CS/SE/Counting.md) |
| IM | 千万级在线长连接，消息要可靠、有序、可回溯 | 接入网关、消息路由、离线消息、序号与去重、多通道拆分 | [IM](/docs/CS/SE/IM/IM.md) |
| 掉单 | 支付结果依赖异步通知，通知可能丢或处理失败 | 中间状态 + 主动查询 + 重试 + 幂等 + 定时对账 | [掉单机制](/docs/CS/SE/掉单机制.md) |
| 短链 | 读远大于写（约 200:1），短码要短、唯一且不可枚举 | 发号器（号段 / 雪花）+ base62、多级缓存与防穿透、302 跳转与风控 | [ShortLink](/docs/CS/SE/ShortLink.md) |
| 排行榜 | 大 key 与单线程瓶颈；全局 Top N 要跨分片归并 | 哈希分片局部 ZSET + 并行取 Top N 再 K 路归并 + 离线周期榜快照 | [Ranking](/docs/CS/SE/Ranking.md) |
| 通知推送 | 该发的都发到、不该发的别打扰；多通道扇出易重复或拖慢主业务 | 接入削峰、偏好 / 去重 / 限频 / 静默期调度、通道适配隔离、回执与对账 | [Notification](/docs/CS/SE/Notification.md) |
| 延迟队列 | 消费时间不是“越快越好”而是“不早于到期”；滞留量达亿级 | 到期时间存储 + 多级时间桶、搬运器批量投递、至少一次 + 消费幂等 + 取消改期改状态 | [DelayQueue](/docs/CS/SE/DelayQueue.md) |
| 库存与优惠券 | 一份库存只能卖一次、一张券只能核销一次；下单与支付之间有时间差 | 预占—确认—释放三态 + DB 条件更新/Redis 预扣兜底不超卖；券模板-批次-券码 + 状态 CAS 核销 | [Inventory](/docs/CS/SE/Inventory.md) |
| 附近的人（LBS） | 二维范围查询难建索引；位置高频更新；城市中心格子热点 | geohash 编格 + 中心格与 8 邻格并行取候选 + Haversine 过滤；更新比较 `ts`，位置带 TTL | [LBS](/docs/CS/SE/LBS.md) |
| 多租户配额与网关 | 共享资源下数据不能串、配额不能被抢、账单不能算错 | 令牌解析租户上下文、租户桶 + 平台池双层限流、执行层隔离、用量事件至少一次 + 三方对账 | [MultiTenant](/docs/CS/SE/MultiTenant.md) |
| 文件存储与图床 | 上传字节量大不能过应用；直传绕过网关；流量与存储成本高 | 预签名直传 + 分片续传 + 内容寻址秒传、审核转码状态机、哈希不可变 CDN 长缓存与分层存储 | [FileStorage](/docs/CS/SE/FileStorage.md) |
| LLM 推理网关 | GPU 稀缺昂贵；流式响应长连接；多租户配额、降级与 token 计量 | 鉴权与配额预扣 → 模型路由与熔断降级 → 推理集群 batching → SSE 流式代理（断线级联 cancel）→ 用量事件结算 | [LLMGateway](/docs/CS/SE/LLMGateway.md) |
| 知识库与向量检索（RAG） | 文档更新/删除/模型升级要可重建；检索质量受切片与权限过滤约束 | 解析→切片→embedding→索引的幂等版本管道；ACL 前置过滤 + 混合召回 + 重排 + 引用溯源 | [KnowledgeBase](/docs/CS/SE/KnowledgeBase.md) |
| AI 会话系统 | 流式增量持久化、断线续传、多端同步、长历史上下文 token 预算 | 消息先落库再调模型；状态机 + 增量 chunk + seq 续传；摘要 + 最近 N 轮上下文组装 | [AIChat](/docs/CS/SE/AIChat.md) |
| Token 配额与计费 | 用量异步且可能重复/丢失；预扣未知实际金额；账本必须可解释可对账 | 预扣—结算—释放租约；requestId 幂等；不可变账本 + 三方对账 + 红冲差错处理 | [TokenBilling](/docs/CS/SE/TokenBilling.md) |
| AIGC 内容审核 | 流式输出无法撤回；同步延迟与审核深度矛盾；误杀漏放与策略热更新 | 输入规则+小模型同步拦截；输出按句/滑窗增量检测、命中断流替换；异步复核、申诉与策略灰度 | [ContentModeration](/docs/CS/SE/ContentModeration.md) |
| AI 安全围栏 | 安全不能写在提示词里；流式输出无法撤回；工具调用可能越权或被间接注入 | 策略独立于模型：输入归一化+注入检测、输出增量检测与脱敏、工具申请→校验→一次性凭证→结果复核 | [AIGuardrail](/docs/CS/SE/AIGuardrail.md) |

还在书单里的进阶题，可以拿来按同一骨架自测；每题标出它主要考哪几层与主线关键词：

| 题目 | 主要考的层 | 主线关键词 |
| :-- | :-- | :-- |
| 搜索引擎与倒排索引 | ③ 数据、④ 韧性 | 倒排索引与分词、分片与副本、相关性排序、索引近实时更新 |
| 配置中心与动态开关 | ④ 韧性、⑤ 场景 | 配置推送与监听、长轮询 / 推送、版本与回滚、灰度与兜底缓存 |
| 支付清结算与对账 | ③ 数据、④ 韧性 | 多方对账、日切与差错处理、幂等、资金安全 |
| 打车派单与调度 | ② 边界、③ 数据、④ 韧性 | 地理围栏、供需匹配、派单与取消、位置流 |
| 未读消息中心 | ③ 数据、④ 韧性 | 收件箱写扩散、未读计数与聚合、已读同步、多端一致 |
| 红包与营销预算 | ③ 数据、④ 韧性 | 预算预扣防超发、拆分与二倍均值、幂等、过期回退 |
| 大模型训练与微调调度 | ③ 数据、④ 韧性 | GPU 队列与配额、gang 调度与抢占、checkpoint 存储与恢复、容错重试 |
| 模型发布与灰度平台 | ② 边界、④ 韧性 | 模型版本与评测门禁、影子流量与 AB 实验、指标对比、一键回滚与小模型兜底 |
| 特征平台 / Feature Store | ③ 数据、④ 韧性 | 流批特征管道、在线点查、特征注册与版本、训练服务一致性校验 |
| AI Agent 执行平台 | ③ 数据、④ 韧性 | 长时任务状态机、工具沙箱、步骤队列与检查点、回放与人工审批 |
| AI 搜索与深度检索 | ③ 数据、④ 韧性 | 查询理解、多源并行检索与超时预算、重排、流式摘要与引用 |
| 数据标注与评测平台 | ③ 数据、④ 韧性 | 任务分发与质检仲裁、多人标注一致性、数据集版本化、评测回归看板 |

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
| 分布式单体 | 拆成几十个服务，却共用一套库、耦合发布、一次改动一起上线 | 边界先于拆分，数据归属清晰，能独立发布 |
| 简历驱动架构 | 为了用上新技术选架构，而不是约束需要 | 先问约束与成本，把放弃的选项写进 ADR |
| 过早通用化 | 一上来就做多租户、多云、插件化平台 | 只为已确认的需求抽象，留演进路径即可 |
| 把多副本当高可用 | 主备从未切换、演练没做过，默认"应该会自动切" | 切换常态化演练与混沌实验（[Chaos Engineering](/docs/CS/SE/Chaos_Engineering.md)） |
| 忽略账单与运维成本 | 只看功能与 QPS，不算单请求成本、值班与维护人力 | 把成本与可运维性当作架构维度（[Estimation](/docs/CS/SE/Estimation.md)、[Platform Engineering](/docs/CS/SE/Platform_Engineering.md)） |
| 假设扩容线性 | 加机器就期望流量翻倍，忽略数据层与锁竞争 | 压测验证扩容曲线，找出真正的瓶颈层 |
| 忽略数据迁移与回滚 | 代码能回滚，数据结构回不去 | Expand-Contract 先兼容后清理（[Release](/docs/CS/SE/Release.md)、[Evolution](/docs/CS/SE/Evolution.md)） |
| 忽略多租户噪声邻居 | 大租户打满共享资源，所有租户一起变慢 | 配额、限流、隔离与压测（[Security Engineering](/docs/CS/SE/Security_Engineering.md)） |

## Interview versus Practice

这一页的案例库常被当作面试练习，但面试题和真实设计的目标、约束与产出并不相同——共用的是同一套推演步骤与评审清单，不要拿面试套路直接套生产系统：

| 维度 | 面试系统设计 | 真实系统设计 |
| :-- | :-- | :-- |
| 起点 | 白纸一张，需求靠追问补全 | 存量系统、历史决策、真实流量与数据 |
| 目标 | 45 分钟内展示广度、取舍与沟通，方案自洽 | 可上线、可回滚、可运维、可演进 |
| 约束 | 常见题型，规模给定或可假设 | 预算、合规、团队结构、排期与旧系统兼容 |
| 产出 | 口头推演与白板草图 | 方案文档、容量表、ADR、评审记录与迁移计划 |
| 怎么复用 | 用[白板推演八步](#design-method)练广度与表达 | 同一套步骤加[评审清单](#design-review-checklist)做真实决策，案例库用来对照题型 |

## Choosing

| 我想…… | 去读 |
| :-- | :-- |
| 估算一个系统的 QPS、存储与机器数 | [Capacity](/docs/CS/SE/Capacity.md)、本页 Numbers and Latency Intuition |
| 判断该用单体、SOA 还是微服务 | [Architecture](/docs/CS/SE/Architecture.md) |
| 弄清「四高」怎么拉扯、有哪些通用零件 | 本页 The Four Highs、Beyond the Four Highs 与 Toolbox |
| 设计高可用、容错与降级方案 | [Reliability](/docs/CS/SE/Reliability.md) |
| 理解跨服务的一致性与事务 | [Transaction](/docs/CS/SE/Transaction.md) |
| 优化一个已经慢了的系统 | [Performance](/docs/CS/SE/Performance.md)、[Optimize](/docs/CS/SE/Optimize.md) |
| 压测验证容量与瓶颈 | [Stress testing](/docs/CS/SE/Stress_testing.md) |
| 需求还没想清、要整理需求与验收标准 | [Requirements](/docs/CS/SE/Requirements.md) |
| 估算项目要多久、留多少缓冲 | [Estimation](/docs/CS/SE/Estimation.md) |
| 确定测试策略与质量标准 | [Test](/docs/CS/SE/Test.md)、[Quality](/docs/CS/SE/Quality.md) |
| 设计发布流程、灰度与回滚 | [Release](/docs/CS/SE/Release.md) |
| 设计可观测性、SLI/SLO 与告警 | [APM](/docs/CS/SE/APM.md) |
| 线上出事故怎么响应与复盘 | [Incident](/docs/CS/SE/Incident.md) |
| 用受控实验验证系统韧性 | [Chaos Engineering](/docs/CS/SE/Chaos_Engineering.md) |
| 做威胁建模与安全评审 | [Security Engineering](/docs/CS/SE/Security_Engineering.md) |
| 改造遗留系统、平滑迁移 | [Evolution](/docs/CS/SE/Evolution.md) |
| 把设计写成 ADR、runbook 或决策文档 | [Documentation](/docs/CS/SE/Documentation.md) |
| 搭建内部平台，让交付默认安全可观测 | [Platform Engineering](/docs/CS/SE/Platform_Engineering.md) |
| 看一个完整系统怎么落地 | [Feed](/docs/CS/SE/Feed.md)、[秒杀](/docs/CS/SE/秒杀.md)、[Counting](/docs/CS/SE/Counting.md)、[Live](/docs/CS/SE/Live.md)、[IM](/docs/CS/SE/IM/IM.md)、[ShortLink](/docs/CS/SE/ShortLink.md)、[Ranking](/docs/CS/SE/Ranking.md)、[Notification](/docs/CS/SE/Notification.md)、[DelayQueue](/docs/CS/SE/DelayQueue.md)、[Inventory](/docs/CS/SE/Inventory.md)、[LBS](/docs/CS/SE/LBS.md)、[MultiTenant](/docs/CS/SE/MultiTenant.md)、[FileStorage](/docs/CS/SE/FileStorage.md)、[LLMGateway](/docs/CS/SE/LLMGateway.md)、[KnowledgeBase](/docs/CS/SE/KnowledgeBase.md)、[AIChat](/docs/CS/SE/AIChat.md)、[TokenBilling](/docs/CS/SE/TokenBilling.md)、[ContentModeration](/docs/CS/SE/ContentModeration.md)、[AIGuardrail](/docs/CS/SE/AIGuardrail.md) |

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
8. [Latency Numbers Every Programmer Should Know](https://gist.github.com/jboner/2841832)
9. [Google SRE Workbook](https://sre.google/workbook/table-of-contents/)
10. [AWS Builders' Library](https://aws.amazon.com/builders-library/)
11. [Interactive Latency Numbers — Colin Scott](https://colin-scott.github.io/personal_website/research/interactive_latency.html)