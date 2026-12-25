## Introduction

本目录是 **Spring Cloud** 的专题索引。Spring Cloud 把分布式系统常见的「网关 / 声明式调用 / 负载均衡 / 容错 / 配置 / 消息」做成一套组件，配合注册中心（[Nacos](/docs/CS/Framework/nacos/README.md) / [Consul](/docs/CS/Framework/consul/README.md) / Eureka）与分布式事务（[Seata](/docs/CS/Framework/Seata/Seata.md)）组装成微服务栈。

> [!NOTE]
> 版本基线以 [Spring Cloud 总览](/docs/CS/Framework/Spring_Cloud/Spring_Cloud.md) 顶部的版本表为准（2026-12-23 核对）：Cloud **2026.0.1（Paddington，子项目 5.1.x）** 对应 Boot 4.2.x；上一代 2025.1.6（Oakwood，子项目 5.0.x）对应 Boot 4.0.x。旧版 Zuul / Ribbon / Hystrix / Sleuth 属 Netflix 遗留栈，新栈推荐 Gateway 5.x / LoadBalancer / Resilience4j / Micrometer Tracing。

<div style="text-align: center;">

![Spring Cloud 的组件地图](img/cloud-component-map.svg)

</div>

<p style="text-align: center;">图 1. Spring Cloud 的组件地图：网关、声明式调用与负载均衡、容错追踪、配置、消息与注册中心的协作关系。</p>

## Shared Foundation

- [Commons](/docs/CS/Framework/Spring_Cloud/Commons.md)：共享抽象（`DiscoveryClient` / `ServiceRegistry` / 自动注册 / `NamedContextFactory` / `RefreshScope` / `CircuitBreakerFactory`）。
- [Function](/docs/CS/Framework/Spring_Cloud/Function.md)：函数式模型（`FunctionCatalog`、组合、`RoutingFunction` 与 Web / Stream 适配）。

## Gateway

- [gateway](/docs/CS/Framework/Spring_Cloud/gateway.md)：Spring Cloud Gateway（响应式，配置根 `spring.cloud.gateway.server.webflux.routes`）。
- [Zuul](/docs/CS/Framework/Spring_Cloud/Zuul.md)：Netflix 遗留网关，新项目不建议。

## Declarative Invocation and Load Balancing

- [Feign](/docs/CS/Framework/Spring_Cloud/Feign.md)：声明式 HTTP 客户端（源码级深挖按四册展开）。
  - [Contract](/docs/CS/Framework/Spring_Cloud/Feign/Contract.md)：注解到 `MethodMetadata` 的契约解析。
  - [Proxy](/docs/CS/Framework/Spring_Cloud/Feign/Proxy.md)：`ReflectiveFeign` 动态代理生成。
  - [Invocation](/docs/CS/Framework/Spring_Cloud/Feign/Invocation.md)：一次调用的责任链、重试与解码。
  - [SpringCloudIntegration](/docs/CS/Framework/Spring_Cloud/Feign/SpringCloudIntegration.md)：扫描注册、子上下文、负载均衡与熔断。
- [LoadBalancer](/docs/CS/Framework/Spring_Cloud/LoadBalancer.md)：客户端负载均衡（替代 Ribbon）。
- [Ribbon](/docs/CS/Framework/Spring_Cloud/Ribbon.md)：Netflix 遗留负载均衡，已被 LoadBalancer 取代。

## Fault Tolerance and Tracing

- [Resilience4j](/docs/CS/Framework/Spring_Cloud/Resilience4j.md)：熔断、限流、重试、舱壁（Spring AOP 下 order 越小越外层）。
- [Hystrix](/docs/CS/Framework/Spring_Cloud/Hystrix.md)：Netflix 遗留熔断器。
- [Sleuth](/docs/CS/Framework/Spring_Cloud/Sleuth.md)：遗留链路追踪（Boot 2.x，已被 Micrometer Tracing 取代；现代做法见 [Spring Boot 链路追踪](/docs/CS/Framework/Spring_Boot/tracing.md)）。

## Configuration

- [Config](/docs/CS/Framework/Spring_Cloud/Config.md)：配置中心（Config Server / Client）。
- [Alibaba](/docs/CS/Framework/Spring_Cloud/Alibaba.md)：Spring Cloud Alibaba（Nacos 集成、Sentinel、Seata）。
- [Consul](/docs/CS/Framework/Spring_Cloud/Consul.md)：与 Consul 集成（服务发现 / 配置）。

## Platform Integration

- [Kubernetes](/docs/CS/Framework/Spring_Cloud/Kubernetes.md)：用 Service / Endpoints 做发现、ConfigMap / Secret 做配置与刷新、ConfigMap 选主，以及 Pod / Service 两种负载均衡模式。

## Messages

- [Stream](/docs/CS/Framework/Spring_Cloud/Stream.md)：声明式消息抽象（Binder）。
- [Function](/docs/CS/Framework/Spring_Cloud/Function.md)：Stream 的函数式编程模型与 `FunctionCatalog`。

## Links

- [Spring Cloud（总览与版本基线）](/docs/CS/Framework/Spring_Cloud/Spring_Cloud.md)
- [Nacos（常用注册与配置中心）](/docs/CS/Framework/nacos/README.md)
- [Sentinel（流量治理）](/docs/CS/Framework/Sentinel/Sentinel.md)
- [Seata（分布式事务）](/docs/CS/Framework/Seata/Seata.md)
- [Framework 总索引](/docs/CS/Framework/README.md)

## References

1. [Spring Cloud Reference](https://docs.spring.io/spring-cloud/reference/)
2. [Spring Cloud Alibaba](https://sca.aliyun.com/docs/)
3. [Spring Cloud Gateway](https://docs.spring.io/spring-cloud-gateway/reference/)

