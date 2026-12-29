## Introduction

软件架构是系统里**最难变更的决策集合**：组件如何切分、它们之间以什么协议与数据形态交互、哪些能力中心化、哪些下沉。架构不等于一张组件图——它是「系统结构 + 架构特征（-ilities）」：在给定约束（团队规模、流量、变更频率、预算）下管理复杂度与权衡。结构可以抄，特征只能从约束里推——这就是为什么同一个"最佳实践"换个团队就失效。

读下面内容前，先校准三处直觉：

- **架构不是选型清单**。微服务、消息队列、Serverless 都是约束的函数；约束变了，同一个选型可能从正确变成错误。
- **微服务解决组织与变更速度问题，不是性能银弹**。它把进程内调用换成网络调用，换来独立部署、独立扩展与独立演进，代价是一整套分布式复杂度。先问自己：团队是否真的被单体发布互相阻塞了？
- **架构不是一次性设计**。大变更必须能拆成可回滚的小步——防腐层、特性开关、expand-migrate-contract——这就是演进式架构。

## Architectural Styles

![架构风格谱系](./img/architecture-style-map.svg)

<p>图 1. 架构风格谱系：上排是「部署单元怎么切」的演化主线，越往右自治性越高、治理成本也越高；下排四种是与部署单元正交的组织方式，可以和上排任意风格组合。</p>

上排回答「部署单元怎么切、演进到哪一步」：分层单体 → 模块化单体 → SOA → 微服务 → Service Mesh → Serverless。下排回答「代码和依赖怎么组织」：六边形、管道-过滤器、事件驱动、插件化——它们是组织方式层面的风格，不改变部署单元的粒度。

| 风格 | 核心组织方式 | 适用 | 主要代价 |
| :-- | :-- | :-- | :-- |
| 分层单体（Layered） | 表现层→业务层→DAO→DB | 简单直接、团队小、需求稳定 | 层间易退化成贫血大泥球 |
| 模块化单体（Modular Monolith） | 单进程内按限界上下文分模块，模块间只走显式接口 | 需求未验证、团队小；微服务的前置形态 | 模块边界靠纪律与架构测试维持 |
| 六边形 / 端口适配器 | 核心领域不依赖外围，经 port/interface 对接 DB、MQ、HTTP | 领域可单测、技术设施可替换 | 接口与适配层样板多，与 [DDD](/docs/CS/SE/DDD.md) 天然搭配 |
| 管道-过滤器 | 数据依次经过一系列处理阶段 | 编译链路、ETL、Netty pipeline | 不适合事务型、强交互请求 |
| SOA | 粗粒度服务 + ESB 编排（ESB/SDO/SCA） | 企业集成、复杂银行系统 | ESB 中心化、治理重、交付慢 |
| 微服务 | 按业务能力切分、独立部署、去中心化数据 | 团队与规模大到需要独立发布节奏 | 分布式复杂度全面上升（见下） |
| 事件驱动 | 组件经消息总线异步解耦 | 削峰填谷、最终一致、派生数据 | 调试与一致性变难，链路可追溯性下降 |
| 插件化 | 内核 + 可装载扩展 | IDE、规则平台、网关 | 内核稳定性与扩展契约要求高 |
| Serverless | 函数粒度按需运行，基础设施由云托管 | 突发型任务、事件触发 | 冷启动、执行时长限制、厂商锁定，见 [Serverless](/docs/CS/SE/Serverless.md) |
| Service Mesh | 把服务治理（mTLS、重试、观测）下沉到 Sidecar | 多语言微服务、统一治理 | Sidecar 资源开销与运维复杂度 |

## From Monolith to Microservices

**单体（Monolithic）** 把客户端 UI、服务端应用、数据访问放在一个代码库、一个部署单元里，共享同一个数据库。优点是开发部署简单、横切关注点（日志、审计、限流）好接入、进程内调用没有网络开销；缺点是难以局部采用新技术——每次小改动都要整体重新部署，多团队并行时发布互相阻塞。

**SOA** 把系统拆成松耦合的粗粒度服务，服务提供者与消费者通过企业服务总线（ESB）通信，由 ESB 完成路由、协议转换与流程编排（BPM 的基础），SDO 表示数据、SCA 定义服务封装。它带来了服务复用与独立维护，也带来了重治理：中心化的 ESB、严格规范与漫长的交付周期。SOA 更适合银行这类极难拆成细粒度微服务的复杂系统。

**微服务** 是 SOA 之后更轻的一种形态——不要求 ESB 和繁重规范，每个服务在自己的进程里运行、通过轻量协议（通常是 HTTP）通信、围绕业务能力构建、可独立部署。James Lewis 与 Martin Fowler 的定义强调三点：**小服务各自独立部署、围绕业务能力、去中心化治理与数据**。

微服务落地分三个阶段，每一阶段解决一类新问题：

| 阶段 | 要解决的问题 | 依赖的能力 |
| :-- | :-- | :-- |
| 一：服务间通信 | 接口定义、通信协议、序列化、服务发布与订阅 | 服务发现（[registry](/docs/CS/SE/registry.md)）、负载均衡、RPC |
| 二：交付与规模化运维 | 独立部署、弹性伸缩、环境一致性 | 容器与编排（[K8s](/docs/CS/Container/k8s/K8s.md)）、CI/CD |
| 三：可观测与诊断 | 分布式调用链难以排查、故障难定位 | 链路追踪、指标、日志、APM |

服务怎么切：**纵向**按业务维度把功能相对独立的业务拆成单独服务；**横向**按公共能力维度拆——标准是该能力被多个服务调用、且依赖的资源独立、不与具体业务耦合。治理能力则包括服务注册发现、配置中心、负载均衡、API 网关、分布式事务、限流降级、服务路由、服务鉴权、无损下线等，以及应用监控、链路追踪、日志管理、应用诊断等可观测能力。

微服务的真实代价必须摊开看：

| 代价 | 具体表现 |
| :-- | :-- |
| 分布式复杂度 | 网络调用会超时、会丢、会重复；服务发现、配置、事务、容错、链路追踪样样都要做 |
| 一致性 | 每个服务独立数据库后，跨服务事务只能靠 Saga / 补偿 / 最终一致（见 [Transaction](/docs/CS/SE/Transaction.md)） |
| 运维成本 | 每个服务都要独立测试、监控、发布、扩缩容 |
| 安全面 | 每个对外 API 都是攻击面，服务间调用同样需要严格鉴权（见 [Distributed/Architecture](/docs/CS/Distributed/Architecture.md) 的安全一节） |
| 多语言 | 不同语言让技术栈更活，也让部署、调试与人员切换更重 |

**选型判断**：团队小、产品未验证、没有分布式经验时，优先模块化单体（modular monolith）；只有当单体发布真的互相阻塞、各模块的扩展节奏确实不同时，微服务才划算。康威定律说明，系统结构会镜像组织的沟通结构——边界不是拍脑袋画的。

## Architectural Views

单一类图说不清一个系统，业界用多视图描述架构：

- **4+1 视图**：逻辑视图（模块 / 领域划分与依赖）、开发视图（代码与工程组织）、进程视图（运行时进程、调用链、同步异步）、物理视图（节点、机房、网络边界、容器编排）；再用场景（用例）把四者串起来。
- **C4 模型**：Context（系统在世界中的位置）→ Container（进程 / 服务 / 数据存储）→ Component（模块）→ Code（类）。沟通时只画到合适的一层，别一上来摊源码。
- 数据视图（库表归属、数据流向、缓存与一致性策略）常单列，因为它决定了一致性边界与故障面。

## Architectural Characteristics

架构特征（-ilities）是需求里不写在功能清单上、却决定结构的那一部分。每条特征都必须**可度量**，否则无法验证也无法取舍：

| 特征 | 回答什么 | 度量方式 | 展开页 |
| :-- | :-- | :-- | :-- |
| 可用性 | 部分失效时还能不能服务 | N 个 9、MTTR、错误预算 | [Reliability](/docs/CS/SE/Reliability.md) |
| 可扩展性 | 加机器能不能线性换吞吐 | 是否无状态、分片键与热点、读写分离 | [Capacity](/docs/CS/SE/Capacity.md) |
| 性能 | 延迟与吞吐够不够 | P99 延迟、QPS、资源利用率 | [Performance](/docs/CS/SE/Performance.md) |
| 可维护性 | 改一处要动几处 | 变更前置时间、代码圈复杂度、依赖方向 | [Complexity](/docs/CS/SE/Complexity.md) |
| 可演进性 | 换模型/换技术要不要推倒 | 依赖倒置、防腐层、发布频率 | [Refactoring](/docs/CS/SE/Refactoring.md) |
| 安全性 | 攻击面与防护边界 | 威胁建模、鉴权覆盖、漏洞修复时长 | [Security](/docs/CS/Security/Security.md) |
| 成本 | 每个请求花多少钱 | 单请求成本、资源利用率 | [Capacity](/docs/CS/SE/Capacity.md) |

关键事实是：这些特征彼此冲突，**不可能同时做到最好**——想要强一致就牺牲可用性与延迟，想要可扩展就接受运维复杂度。架构设计就是挑出最关键的少数几个特征，并显式说明放弃了什么。

## Decision Principles

- **关注点分离 / 高内聚低耦合**：沿变化频率与业务能力切分，而非技术分层切（只有 Controller/Service/DAO 包只是技术切分）。
- **依赖方向指向稳定与抽象**：依赖倒置，核心领域不依赖外围框架；外部系统的模型变化用防腐层隔离。
- **CAP 与一致性取舍**：分区容忍不可放弃，CP（一致性优先，如 etcd/ZooKeeper）还是 AP（可用性优先）按业务选择，见 [CAP](/docs/CS/Distributed/CAP.md)。
- **演进式架构**：用适配层（anti-corruption layer）、特性开关、expand-migrate-contract 的数据库变更，让大变更分阶段安全完成。
- **记录决策**：用 ADR（Architecture Decision Record）写下上下文、选项、结论与代价，否则三个月后没人记得为什么这么选。
- **量化而非感觉**：架构决策用架构特征指标支撑（可用性 SLA、P99 延迟、部署频率 / 变更前置时间 / MTTR 等 DORA 指标）。

## Relationship with Design Patterns

设计模式（[代理](/docs/CS/DesignPatterns/ProxyPattern.md)、策略等）解决组件内部的局部设计问题；架构模式决定组件边界与协作方式。两者同属"可复用决策"，但粒度与变更成本完全不同：一个模式用错可以局部重构，架构选错可能要多年偿还。

## Links

- [SystemDesign](/docs/CS/SE/SystemDesign.md)
- [Capacity](/docs/CS/SE/Capacity.md)
- [Reliability](/docs/CS/SE/Reliability.md)
- [DDD](/docs/CS/SE/DDD.md)
- [Distributed Architecture](/docs/CS/Distributed/Architecture.md)
- [Serverless](/docs/CS/SE/Serverless.md)

## References

1. [Software Architecture Guide - Martin Fowler](https://martinfowler.com/architecture/)
2. [The Twelve-Factor App](https://12factor.net/)
3. [C4 model](https://c4model.com/)
4. [Architecture Decision Records](https://adr.github.io/)
5. [凤凰架构：构建可靠的大型分布式系统](https://icyfenix.cn/)
6. [Best Architecture for an MVP: Monolith, SOA, Microservices, or Serverless?](https://rubygarage.org/blog/monolith-soa-microservices-serverless)
