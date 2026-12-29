## Introduction

平台工程（Platform Engineering）研究的是**把组织内部的交付能力做成可自助使用的内部产品，降低研发团队的认知负荷，让「从代码到生产」有默认正确的路径**。它是 DevOps "谁构建谁运行"在规模扩大后的必然补位：微服务、Kubernetes、多云把基础设施复杂度推给了每个业务团队，平台团队负责把复杂度吸收掉。

读这一页前先校准四处直觉：

- **平台是产品，不是工具清单**。平台有用户（内部开发者）、有价值主张（少踩坑、更快交付）、有采纳率与反馈循环；没人愿意用的"平台"只是额外负担。
- **黄金路径不是唯一路径**。平台提供"默认正确、开箱即用"的路径，同时允许有能力的团队按边界扩展或绕行，而不是变成审批卡点。
- **自助服务与护栏并行**。目标不是靠工单审批控制风险，而是把安全、可观测、可回滚做成默认能力（paved road），让正确的事成为最省事的事。
- **平台团队也是产品团队**。需要产品经理/用户研究/开发者关系，度量采纳、上手时间与满意度，而不是只考核"上架了多少能力"。

![平台工程的黄金路径](./img/platform-golden-path.svg)

<p>图 1. 平台工程的黄金路径与核心能力：开发者经门户与模板走标准流水线到生产，安全、可观测与成本默认开启。</p>

## Why Platform Engineering

- **认知负荷超载**：云原生时代一个服务要关心的东西（容器、编排、网络、证书、监控、发布、密钥、配额、成本）远超业务团队的合理负担（见 [Container](/docs/CS/Container/Container.md)）；
- **重复建设与不一致**：每个团队各写一套 CI 模板、监控方案、发布脚本，安全与可靠性基线参差不齐；
- **规模化交付**：组织变大后，跨团队依赖与等待成为瓶颈，自助服务是缩短前置时间的关键（DORA 指标）；
- **与团队拓扑同源**：Team Topologies 里的 platform team 为 stream-aligned 团队提供内部平台，减少不必要的协作成本（见 [Engineering](/docs/CS/SE/Engineering.md) 的 Organization and People）。

## Platform as a Product

- **明确用户与场景**：业务开发、测试、SRE、数据团队；先解决最高频、最痛的路径（新建服务、部署、回滚、看监控）；
- **价值主张**：开发者从一个想法到生产需要多久、踩多少坑、要开多少工单；
- **内部营销与文档**：黄金路径的示例、模板、最佳实践、FAQ 与自助入口（见 [Documentation](/docs/CS/SE/Documentation.md)）；
- **采纳与反馈**：采纳率、活跃使用团队数、上手时间（time to first production）、支持工单量、开发者满意度；定期做用户访谈；
- **演进**：小步迭代平台能力，宁可先让一条路径做到端到端可用，也不要同时铺开十条半成品路径。

## Core Capabilities

| 能力 | 解决什么 | 常见形态 |
| :-- | :-- | :-- |
| 开发者门户与软件目录（IDP） | 不知道有哪些服务、谁负责、文档在哪 | Backstage 一类门户与 Catalog |
| 脚手架与模板 | 新服务初始化困难、规范不一致 | 代码模板、项目生成器、黄金路径骨架 |
| CI/CD 模板 | 每团队重复写流水线与门禁 | 集中维护的流水线模板、可复用工作流（见 [Release](/docs/CS/SE/Release.md)） |
| 环境即服务 | 环境申请排队、开发环境不稳定 | 按 PR 创建临时环境、命名空间与配额自助发放 |
| 可观测性默认开启 | 服务上线后没有指标、日志、链路 | 默认接入指标、日志、追踪与告警模板（见 [APM](/docs/CS/SE/APM.md)） |
| 安全默认开启 | 密钥硬编码、依赖漏洞、权限过大 | Secret 托管、SCA/SAST 默认门禁、最小权限模板（见 [Security Engineering](/docs/CS/SE/Security_Engineering.md)） |
| 成本可见性 | 资源浪费、账单不可归因 | 按服务/团队的成本分摊与预算告警 |
| 运行支持 | 值班、告警、事故处理缺乏统一支撑 | 告警路由、runbook 模板、事故流程集成（见 [Incident](/docs/CS/SE/Incident.md)） |

## Golden Path

**黄金路径（Golden Path / Paved Road）**是一条经过验证、默认可用、维护者对结果负责的端到端交付路径：

1. 从模板创建服务（自带目录、构建、测试、指标、日志、健康检查、部署清单）；
2. 提交即触发标准流水线（构建、单测、安全扫描、制品签名）；
3. 一键部署到环境（带灰度、回滚、配额）；
4. 默认接入监控、告警与值班路由；
5. 文档、示例与支持渠道开箱可查。

设计要点：

- **端到端打通比单点炫技重要**：模板 + 流水线 + 可观测性 + 回滚必须能走通一次真实上线；
- **可组合、可覆盖**：允许团队在边界内替换组件（例如换测试框架），而不是锁死一切；
- **渐进式强制**：新服务默认走黄金路径；存量服务允许迁移，安全与合规红线才强制拦截，其余靠体验与信任吸引采纳；
- **版本化与弃用**：模板与平台能力也遵循演进与弃用流程（见 [Evolution](/docs/CS/SE/Evolution.md)）。

## Building and Operating the Platform

- **技术底座**：GitOps 持续同步（见 [GitOps](/docs/CS/Container/k8s/GitOps.md)）、基础设施即代码、声明式配置、Kubernetes 或内部 Serverless 运行时（见 [Serverless](/docs/CS/SE/Serverless.md)）；具体选型服从组织现状，不为新而新；
- **多租户与隔离**：命名空间、配额、网络策略、RBAC，避免平台自身成为单点与攻破目标；
- **平台本身的可靠性**：平台挂了全公司都不能发布；要有 SLO、降级路径（手工应急流程）与变更发布节奏；
- **内建度量**：平台使用率、流水线成功率、环境创建耗时、工单量、成本、开发者满意度；避免只统计"部署次数"这类虚荣指标。

## Common Pitfalls

| 坑 | 表现 | 正确做法 |
| :-- | :-- | :-- |
| 平台变成审批中心 | 所有资源变更都要提工单等平台团队审批 | 自助服务 + 自动化护栏，审批只留高风险变更 |
| 工具堆砌没有产品 | 接了一堆工具，开发者仍不知道从哪开始 | 先做一条端到端黄金路径，以采纳率与上手时间验收 |
| 强推统一 | 强制所有团队使用，忽略差异场景 | 渐进式强制 + 可扩展边界，尊重合理例外 |
| 只建不运营 | 上线后没有文档、示例与支持渠道 | 平台团队配产品/文档/支持角色，建立反馈闭环 |
| 平台自身无 SLO | 平台故障导致全公司无法发布，却没有告警与预案 | 平台当核心服务来运维，定义 SLO 与降级手册 |
| 度量虚荣化 | 只报"发布了多少插件" | 看交付前置时间、变更失败率、上手时间与满意度 |

## Links

- [Engineering](/docs/CS/SE/Engineering.md)
- [Release](/docs/CS/SE/Release.md)
- [APM](/docs/CS/SE/APM.md)
- [Security Engineering](/docs/CS/SE/Security_Engineering.md)
- [Documentation](/docs/CS/SE/Documentation.md)
- [Container](/docs/CS/Container/Container.md)

## References

1. [CNCF Platforms White Paper](https://tag-app-delivery.cncf.io/whitepapers/platforms/)
2. [Backstage](https://backstage.io/)
3. [Internal Developer Platform](https://internaldeveloperplatform.org/)
4. [Team Topologies](https://teamtopologies.com/)