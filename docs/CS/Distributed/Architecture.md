## Introduction

架构风格的整体谱系——单体、SOA、微服务、Service Mesh、Serverless 各自的组织方式与代价，以及从单体演进到微服务的判断标准——已并入 [Architecture](/docs/CS/SE/Architecture.md)。本页只承接微服务落地之后的两件事：**服务治理**（拆成多个服务后靠什么管起来）与**安全**（服务之间的访问边界怎么守）。

## Service Governance

服务拆分之后，原来单体里一次函数调用能完成的事，都变成了需要治理的分布式问题。治理能力分为三组：

| 能力组 | 具体能力 | 本库展开 |
| :-- | :-- | :-- |
| 服务协作 | 服务注册发现、配置中心、负载均衡、API 网关、服务路由与鉴权 | [registry](/docs/CS/SE/registry.md)、[Middleware](/docs/CS/Distributed/Middleware.md) |
| 稳定性 | 限流降级、服务容错、无损下线、超时重试、隔离 | [RateLimiter](/docs/CS/SE/RateLimiter.md)、[CircuitBreaker](/docs/CS/SE/CircuitBreaker.md)、[Reliability](/docs/CS/SE/Reliability.md) |
| 一致性与可观测 | 分布式事务、应用监控、链路追踪、日志管理、应用诊断 | [Transaction](/docs/CS/SE/Transaction.md)、[APM](/docs/CS/SE/APM.md)、[Tracing](/docs/CS/Distributed/Tracing/README.md) |

微服务治理通常包含服务注册发现、服务配置、负载均衡、API 网关、分布式事务、调度、API 管理、服务压测等基本能力，其中服务治理本身包括无损下线、服务容错、服务路由、服务鉴权、限流降级；可观测性包括应用监控、链路追踪、日志管理、应用诊断。SOA 有更明确精细的规范，而微服务对服务的实现约束更少——工程师可以自行选择治理框架，但同时对团队素养提出了更高要求。

## Security

微服务对数据库拥有完全的访问权限：即使数据库层面做了严格的权限控制，一旦微服务层被突破，攻击者仍可能拖库。因此微服务之间的调用同样需要严格、可控、可信的访问控制。

### WAF and Its Limits

我们通常在入口处通过 WAF 提供入口层防护：SQL 注入、XSS、代码执行、文件包含、WebShell 等通用 Web 漏洞防御，以及 CC 攻击 / 爬虫 / 扫描、流量访问控制、数据泄露检测等场景。

入口层防护有局限：它完全基于流量特征检测，容易产生大量无效报警，或因担心误报而不敢把规则做严。更关键的是，基于流量特征的防护只能看到用户的原始请求，并不感知应用最终会怎样执行这条请求——一些隐蔽攻击可以通过变形的请求绕过流量特征检测。

### RASP

应用层推荐使用 RASP（Runtime Application Self Protection）：一种在运行时检测应用程序攻击并进行自我保护的安全产品。RASP 通过 Java Agent 方式挂载到微服务系统中，无需修改业务代码，对业务侵入性低。

RASP 能看到应用的上下文，理解应用最终执行了什么动作和命令：无论原始请求怎样变形，最终应用执行的动作不变（例如要执行 `cat /etc/passwd`，变形流量最后仍落到这个动作上）。RASP 还能理解"是什么应用做了什么动作"（身份 + 行为），只要身份与行为不匹配就能检测到异常；对加密马这类靠变形输入绕过特征检测的手段同样能抵抗。

### Access Policy

配置访问策略有两个维度：

- **访问方式**：通过黑白名单进行配置；
- **访问粒度**：Spring Cloud 类微服务可控制到访问某个具体 URL，Dubbo 类接口维度的微服务框架可控制到访问某个具体接口。

## Links

- [Architecture](/docs/CS/SE/Architecture.md)
- [Distributed](/docs/CS/Distributed/Distributed.md)
- [registry](/docs/CS/SE/registry.md)
- [CircuitBreaker](/docs/CS/SE/CircuitBreaker.md)
- [Transaction](/docs/CS/SE/Transaction.md)
- [APM](/docs/CS/SE/APM.md)

## References

1. [凤凰架构：构建可靠的大型分布式系统](https://icyfenix.cn/)
2. [Best Architecture for an MVP: Monolith, SOA, Microservices, or Serverless?](https://rubygarage.org/blog/monolith-soa-microservices-serverless)