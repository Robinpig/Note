## Introduction

应用性能管理（Application Performance Management，APM）是监控、诊断并优化应用性能与可用性的实践：把 IT 指标翻译成业务价值，回答"系统现在是否健康、用户是否受影响、如果受影响是哪里出了问题"。

今天这个话题更大的名字是**可观测性（Observability）**——不仅知道系统"坏了"，还要能从外部输出（指标、日志、链路）推断内部状态，定位到一次请求、一个依赖、一次变更。读这一页前先校准四处直觉：

- **监控不是大屏**。大屏回答"现在怎么样"，可观测性回答"为什么会这样"；告警触发之后能不能找到根因，才是一次可观测性建设的考试。
- **指标会聚合掉真相**。平均值掩盖长尾，聚合标签掩盖单请求上下文；指标告诉你"哪里在烧"，日志与链路告诉你"谁点的火"。
- **排障是关联问题**。同一条请求的指标、日志、链路要靠 traceId / exemplar 串起来，否则三套系统各自为战，排障仍靠猜。
- **可观测性有成本**。日志量、指标基数与链路采样都会直接变成存储账单，必须像设计缓存一样设计采样与保留策略。

![可观测性三支柱与关联线](./img/observability-pillars.svg)

<p>图 1. 可观测性三支柱与关联线：指标、日志、链路靠 traceId 串起来，再向上支撑 SLI/SLO 与可执行告警。</p>

## Three Pillars

| 支柱 | 回答的问题 | 数据形态 | 成本特征 | 本库展开 |
| :-- | :-- | :-- | :-- | :-- |
| Metrics（指标） | 整体趋势如何？有没有越过 SLO？ | 带时间戳的聚合数值（计数器、仪表、直方图） | 按时间序列数计费，高基数标签会爆炸 | 本页 SLO 与告警 |
| Logs（日志） | 那一刻发生了什么？ | 离散事件文本 / 结构化 JSON | 按写入量计费，通常最贵 | 本页 Logging |
| Traces（链路） | 一次请求慢在哪一跳？经过了哪些服务？ | 树状 span 及耗时、状态、属性 | 按 span 数与采样率计费 | [Tracing](/docs/CS/Distributed/Tracing/Tracing.md)、[SkyWalking](/docs/CS/SE/SkyWalking/SkyWalking.md) |

三支柱靠**关联标识**连起来：网关生成 traceId 并向后续服务透传，日志打印 traceId，指标通过 exemplar 挂到具体 trace 上；没有关联的三套数据，只能靠时间戳人工猜。

常见 APM 实现按采集方式分为两类：**代码埋点**（如 Cat，侵入业务代码，报表灵活）与 **Java Agent 字节码增强**（如 Pinpoint、SkyWalking、OpenTelemetry Java Agent，低侵入但采集数据量与性能开销需要控制）；Zipkin、Jaeger 最初是链路追踪系统，后来逐步补齐指标与日志能力。链路追踪的起点通常追溯到 Google 2010 年的 Dapper 论文。

## OpenTelemetry

OpenTelemetry（OTel）是目前厂商中立的事实标准，把可观测性的采集层与后端解耦：

- **规范与协议**：定义 trace、metric、log 的数据模型，通过 OTLP 协议上报；`traceparent` 等 W3C 上下文头负责跨进程透传 traceId 与 spanId。
- **API / SDK / Collector 分层**：业务代码只依赖 API，具体实现与导出目的地由 SDK 和 Collector 决定；切换后端存储不需要改业务代码。
- **自动插桩与手动埋点并存**：HTTP 客户端、数据库驱动、消息队列客户端通常有现成插件，业务语义（订单号、租户、业务动作）需要手动补 span 属性或事件。
- **采样**：头部采样（head-based）在入口决定是否记录，成本低但可能漏掉慢请求；尾部采样（tail-based）在 Collector 汇聚整条链路后按错误/延迟决定保留，排障更有效但需要缓冲。

迁移到 OTel 的收益是摆脱供应商锁定；代价是需要治理属性命名与基数（常见约定参考 OpenTelemetry Semantic Conventions）。

## Instrumentation

- **黄金信号**：对每个服务至少采集延迟（优先看 P99 与直方图）、流量、错误率、饱和度；资源侧可用 USE 方法（Utilization 使用率、Saturation 饱和度、Errors 错误数）对照。
- **指标标签治理**：标签的可选值数量决定时间序列数量；用户 ID、订单 ID、原始 URL 这种高基数字段不要放进 metric label，应该放进日志或 trace attributes，否则一条指标就能打爆存储。
- **结构化日志**：字段化输出（时间、级别、服务、traceId、spanId、事件、关键业务字段），不要拼接不可解析的字符串；敏感字段（手机号、身份证、令牌）在输出前脱敏。
- **日志成本**：分级采样（DEBUG 只在排查时开）、冷热分层与保留期、避免大对象整包打印；日志是为了回答问题，不是为了"全量留档"。
- **业务埋点**：把技术指标与业务动作关联（下单成功数、支付转化率、库存告警），否则系统"全都健康"但业务已经在漏水。
- **持续剖析（Continuous Profiling）**：按时间维度采样 CPU / 内存 / 锁的火焰图，补上"哪行代码在烧"的最后一环。

## SLI, SLO and Error Budget

把"系统正常"变成可度量的合同：

1. 定义 **SLI**（服务水平指标）：面向用户的关键路径，例如下单接口可用性、Feed 接口 P99、支付成功率；
2. 设定 **SLO**（服务水平目标）：例如月度可用性 99.95%——30 天约 43,200 分钟，允许不可用约 21.6 分钟；
3. 用 **错误预算（Error Budget）** 管理发布节奏：预算充足可以加快发布，预算耗尽冻结发布、优先还稳定性债；
4. 用**燃尽率（burn rate）** 做多窗口告警：短窗口突增立刻告警，长窗口缓慢燃烧慢告警，避免拍脑袋阈值。

SLI/SLO 的完整可用性换算与错误预算体系见 [Reliability](/docs/CS/SE/Reliability.md)。

## Alerting and Runbooks

- **告警症状而非原因**：优先告警"用户看到什么坏了"（SLO 燃烧、错误率、延迟），而不是"某台机器 CPU 高"——后者是排障时的线索，不是叫醒人的理由。
- **告警要可执行**：每条告警配 runbook（症状、判断步骤、止血动作、升级路径）与负责人；没有动作的告警是噪音，会训练值班人员忽略一切。
- **分级与降噪**：P1 电话叫醒、P2 群消息、P3 看板观察；告警聚合、抑制与静默窗口避免重复轰炸。
- **排障顺序**：先看最近变更（发布、配置、开关）→ 再看依赖（下游延迟/错误）→ 再看流量与容量（峰值、限流、队列积压）→ 最后看资源（CPU、内存、磁盘、连接池）。
- **看板分层**：用户视角（SLO/业务指标）→ 服务视角（RED 黄金信号）→ 实例视角（资源明细），排障时逐层下钻。

## Common Pitfalls

| 坑 | 表现 | 正确做法 |
| :-- | :-- | :-- |
| 只有监控，没有关联 | 指标报警了，日志分散在各机器、链路没开 | traceId 贯通 + 结构化日志 + exemplar 关联 |
| 高基数标签 | 把 userId、订单号打进指标标签，存储暴涨 | 指标只放低基数字段，请求维度放日志/trace |
| 阈值拍脑袋 | 告警要么太吵要么太迟 | 基于 SLO 的燃尽率多窗口告警 |
| 告警无动作 | 全发到大群，没人负责 | 每个告警有 runbook、负责人和升级路径 |
| 只看均值 | 平均 50 ms 但 P99 已经 2 s | 看 P99/直方图与长尾分布 |
| 事后才埋点 | 出故障才发现没有关键指标与日志 | 新功能上线前定义 SLI 与排障路径（见 [Release](/docs/CS/SE/Release.md)） |

## Links

- [Engineering](/docs/CS/SE/Engineering.md)
- [Reliability](/docs/CS/SE/Reliability.md)
- [Incident](/docs/CS/SE/Incident.md)
- [Performance](/docs/CS/SE/Performance.md)
- [Tracing](/docs/CS/Distributed/Tracing/Tracing.md)
- [SkyWalking](/docs/CS/SE/SkyWalking/SkyWalking.md)

## References

1. [OpenTelemetry Documentation](https://opentelemetry.io/docs/)
2. [Dapper: a Large-Scale Distributed Systems Tracing Infrastructure](https://research.google/pubs/dapper-a-large-scale-distributed-systems-tracing-infrastructure/)
3. [Brendan Gregg: The USE Method](https://www.brendangregg.com/usemethod.html)
4. [Google SRE Workbook](https://sre.google/workbook/table-of-contents/)