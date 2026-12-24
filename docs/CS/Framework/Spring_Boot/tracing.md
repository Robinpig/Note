## Introduction

从 **Spring Boot 3.0（Spring Cloud 2022.0）** 起，Spring 生态的分布式链路追踪统一到 **Micrometer Tracing** + **Observation API**，底层桥接 **Brave**（对接 [Zipkin](/docs/CS/Distributed/Tracing/Zipkin.md)）或 **OpenTelemetry**（对接 OTLP 后端）。[Spring Cloud Sleuth](/docs/CS/Framework/Spring_Cloud/Sleuth.md)（Boot 2.x 的追踪组件）在这一代被移除，能力由 Micrometer Tracing 承接。

> **源码基线：`spring-boot-micrometer-tracing`、`spring-boot-micrometer-tracing-brave`、`spring-boot-micrometer-tracing-opentelemetry`、`spring-boot-zipkin` 4.2.1；Micrometer Tracing 1.8.1。** 默认值、配置前缀与自动配置条件均按该版本核对，不引用源码行号；Boot 当前生态基线为 4.2.1。

本篇只讲现行做法（Boot 4.x）。trace / span / baggage 的概念对照见 [Tracing](/docs/CS/Distributed/Tracing/Tracing.md)；遗留 Sleuth 的配置见其 [专属页](/docs/CS/Framework/Spring_Cloud/Sleuth.md)。

## Core Concepts

- **Trace**：一次完整分布式请求链路，由唯一 **Trace ID** 贯穿所有参与服务。
- **Span**：链路中的一个工作单元（一次调用、一次 DB 查询、一次消息消费），有自己的 **Span ID**、起止时间、标签与事件；span 之间靠 parent span id 构成树形因果。
- **Tag / Event**：tag 是键值属性（`http.method`、`http.status_code`、`error`）；event 是带时间戳的点事件。旧 Zipkin 资料里的 `cs`/`sr`/`ss`/`cr` annotation 在现代实现里归入 client/server span 的边界划分。
- **Baggage**：随调用链跨进程透传的业务键值（`tenant-id`、`user-tier`）。与 tag 的区别：baggage 跨进程传播，tag 只留在当前 span。

## Auto-Configuration Pipeline

Boot 4.2.1 的追踪自动配置分三层：Observation 统一埋点 → `TracingObservationHandler` 把 Observation 转成 span → `Tracer` 桥接 Brave 或 OpenTelemetry。`MicrometerTracingAutoConfiguration` 的条件是容器里存在 `Tracer` Bean，并注册三种 handler：

- `DefaultTracingObservationHandler`：普通 Observation 创建 / 结束 span，order 为 `LOWEST_PRECEDENCE - 1000`；
- `PropagatingSenderTracingObservationHandler`：发送侧把当前上下文注入 carrier，order 2000；
- `PropagatingReceiverTracingObservationHandler`：接收侧从 carrier 提取上下文，order 1000。

```java
@AutoConfiguration(after = ObservationAutoConfiguration.class)
@ConditionalOnBean(Tracer.class)
public final class MicrometerTracingAutoConfiguration {

    public static final int DEFAULT_TRACING_OBSERVATION_HANDLER_ORDER = Ordered.LOWEST_PRECEDENCE - 1000;
    public static final int RECEIVER_TRACING_OBSERVATION_HANDLER_ORDER = 1000;
    public static final int SENDER_TRACING_OBSERVATION_HANDLER_ORDER = 2000;

    @Bean
    ObservationHandlerGroup tracingObservationHandlerGroup(Tracer tracer) {
        return ClassUtils.isPresent("io.micrometer.core.instrument.MeterRegistry", null)
                ? new TracingAndMeterObservationHandlerGroup(tracer)
                : ObservationHandlerGroup.of(TracingObservationHandler.class);
    }
}
```

<div style="text-align: center;">

![Spring Boot 4.2.1 Micrometer Tracing 与 Observation 链路](img/boot-tracing-pipeline.svg)

</div>

<p style="text-align: center;">图 1. Spring Boot 4.2.1 Micrometer Tracing 与 Observation 链路：HTTP、消息、调度统一进入 ObservationRegistry，经 TracingObservationHandler 落到 Tracer/Span，再由 Brave+Zipkin 或 OpenTelemetry+OTLP 导出。</p>

业务代码只依赖 `ObservationRegistry` 或 `@Observed` / `@NewSpan`；不用直接操作 Brave 或 OTel SDK。

## Tracer Implementations and Starters

Boot 为两类 tracer 提供依赖管理与自动装配，选型基本等于选“后端是 Zipkin 还是通用 OTLP”。

### Brave + Zipkin

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-zipkin</artifactId>
</dependency>
```

```yaml
management:
  tracing:
    sampling:
      probability: 1.0
    export:
      zipkin:
        endpoint: http://zipkin:9411/api/v2/spans
```

`ZipkinProperties` 的配置前缀是 **`management.tracing.export.zipkin`**，不是 `management.zipkin.tracing`。默认 endpoint 为 `http://localhost:9411/api/v2/spans`，`encoding` 默认 `json`，连接超时 1s、读超时 10s。

### OpenTelemetry + OTLP

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-opentelemetry</artifactId>
</dependency>
```

```yaml
management:
  opentelemetry:
    otlp:
      endpoint: http://collector:4317
    tracing:
      export:
        otlp:
          transport: http
          endpoint: http://collector:4318
```

OTLP 导出配置前缀是 **`management.opentelemetry.tracing.export.otlp`**（也支持公共的 `management.opentelemetry.otlp.endpoint`）：`endpoint` 无默认值，**只有设置了 tracing 专属 endpoint 或公共 OTLP endpoint，导出自动配置才生效**；`transport` 默认 `http`，可切 `grpc`；`timeout` 与 `connect-timeout` 默认均为 10s。需要深度定制 exporter 时注册 `OtlpHttpSpanExporterBuilderCustomizer` 或 `OtlpGrpcSpanExporterBuilderCustomizer`。

> [!WARNING]
> **Boot 4.2 不再提供 OpenTelemetry 的 Zipkin exporter 自动配置**。4.0.4 起标记弃用的 `ZipkinWithOpenTelemetryTracingAutoConfiguration` 在 4.2 已移除，`spring-boot-micrometer-tracing-opentelemetry` 中不再有 Zipkin 相关类。既要 OTel SDK 又要写 Zipkin 时，让 Zipkin 通过 OTLP 接收（`zipkin-otel` 模块）或经 OpenTelemetry Collector 转发，不要在应用里再引 `opentelemetry-exporter-zipkin`。

## Sampling

默认**只采样 10%** 的请求（`management.tracing.sampling.probability` 默认 `0.1`），调试期常调到 `1.0`。未被采样的 span **仍有 ID**（日志可关联），只是不导出到后端。日志有 traceId、后端查不到这条链，先确认采样与导出，不要当成故障。

使用 OpenTelemetry 时还能通过 `management.opentelemetry.tracing.sampler` 选采样器：

| 值 | 行为 |
| :-- | :-- |
| `always-on` | 全采 |
| `always-off` | 全丢 |
| `trace-id-ratio` | 按 `probability` 比例采 |
| `parent-based-always-on` / `-off` | 父 span 说了算，无父时按名字走 always-on/off |
| `parent-based-trace-id-ratio`（默认） | 父 span 说了算，无父时按 `probability` 采 |

> [!TIP]
> 默认的 parent-based 语义意味着**采样决策在链路入口做出并传播下去**，避免“一条链只采到半截”。各服务若各自配不同采样率又不传播决策，后端看到的是一条条断链。

## Context Propagation

追踪成立的关键是上下文能跨进程传播。常见入口 / 出口（Servlet Filter、`WebClient`、`RestClient`、消息通道、调度任务）由框架埋点自动注入与提取请求头。

4.2.1 的默认传播配置：

- `management.tracing.propagation.produce` 默认 `w3c`，只发 W3C `traceparent` / `tracestate`；
- `management.tracing.propagation.consume` 默认 `w3c,b3,b3-multi`，三种都收；
- `management.tracing.propagation.type` 一旦设置，会覆盖 `produce` 与 `consume`；
- 需要对外发 B3 时显式配 `produce: [w3c, b3]` 或 `type: [w3c, b3]`。

| 格式 | Header | 出自 |
| :-- | :-- | :-- |
| **W3C TraceContext**（默认发出） | `traceparent`、`tracestate` | W3C 标准，OTel 与多数新系统使用 |
| **B3 single** | `b3` | Zipkin 体系 |
| **B3 multi** | `X-B3-TraceId`、`X-B3-SpanId` 等 | Zipkin 体系，Sleuth 时代常用 |

> [!WARNING]
> **必须**使用框架自动装配的 Builder 构造 HTTP 客户端——`RestClient.Builder`、`WebClient.Builder`、`RestTemplateBuilder`（4.2 已弃用）。自己 `new` 出来的客户端不带传播逻辑，trace 到这一跳就断，且毫无报错。

## Log Correlation

Boot 默认把 `traceId` / `spanId` 写入 SLF4J 的 **MDC**，键名可用 `management.tracing.mdc.trace-id-key` 与 `management.tracing.mdc.span-id-key` 修改（默认即 `traceId` / `spanId`）。日志输出格式由 `logging.pattern.correlation` 控制，默认包含这两个 MDC 键。

想还原成 Sleuth 时代的 `[应用名,traceId,spanId]` 格式：

```properties
logging.pattern.correlation=[${spring.application.name:},%X{traceId:-},%X{spanId:-}] 
logging.include-application-name=false
```

注意第一行末尾的空格用于和后面的 logger 名分隔；第二行避免应用名重复。`management.tracing.baggage.enabled` 控制的是** baggage 传播**，不要拿它来关闭日志关联；日志关联依赖 MDC 与 tracing 上下文，禁用 tracing 才会失去关联 ID。

## Observation API

一次埋点同时产出 metrics 与 traces：

```java
@Component
class OrderObservation {

    private final ObservationRegistry registry;

    void place(Order order) {
        Observation observation = Observation.createNotStarted("order.place", registry);
        observation.lowCardinalityKeyValue("channel", order.channel());
        observation.observe(() -> {
            // 业务逻辑
        });
    }
}
```

- `lowCardinalityKeyValue` 适合枚举、channel 这类有限取值，可同时进 metrics 标签；
- `highCardinalityKeyValue` 只进 trace，适合订单号、用户标识；
- 需要注解式埋点时，`@Observed` 由 Observation 自动配置处理；`@NewSpan` / `@SpanTag` 的 Span 切面要求 `management.observations.annotations.enabled=true`（同时需要 AOP）。

## Baggage and Span Limits

```properties
management.tracing.baggage.enabled=true
management.tracing.baggage.remote-fields=tenant-id,user-tier
management.tracing.baggage.correlation.fields=tenant-id
management.tracing.baggage.tag-fields=tenant-id
```

- `remote-fields`：会跨进程透传的字段；
- `correlation.fields`：写入日志 MDC 的字段；
- `tag-fields`：自动成为 span tag 的字段，谨慎使用高基数值。

OpenTelemetry 侧的 span 上限在 `management.opentelemetry.tracing.limits.*`：`max-attributes`、`max-events`、`max-links` 默认均为 128，`max-attribute-value-length` 默认 `Integer.MAX_VALUE`（不限长）。属性或事件过多会被截断，排查“tag 丢失”时先看这里。

<div style="text-align: center;">

![Spring Boot 4.2.1 Tracing 关键配置与默认值](img/boot-tracing-config.svg)

</div>

<p style="text-align: center;">图 2. Spring Boot 4.2.1 Tracing 关键配置与默认值：采样、传播、Baggage、MDC 与两个导出器的配置前缀和缺省行为。</p>

## Testing Tracing

测试里要断言 span 时，引入 `spring-boot-micrometer-tracing-test` 并加 `@AutoConfigureTracing`，它会注册测试用的 `Tracer` / `SpanHandler` 支持；配合 `spring-boot-starter-zipkin-test` 或 `spring-boot-starter-opentelemetry-test` 可选择桥接实现。断言 `Observation` 本身可继续用 `ObservationRegistry` 的测试实现，不必起真实 collector。

## Common Pitfalls

1. **用 `management.zipkin.tracing.endpoint`**：4.2.1 的前缀是 `management.tracing.export.zipkin.endpoint`，写错不会报绑定错误，只是继续使用默认 localhost。
2. **OTLP 配了 endpoint 却没导出**：检查是否设了 `management.opentelemetry.tracing.export.otlp.endpoint` 或公共 `management.opentelemetry.otlp.endpoint`；不设 endpoint 时导出自动配置不生效。
3. **仍想用 OpenTelemetry + Zipkin exporter**：4.2 已移除该自动配置，走 OTLP 或 Collector 转发。
4. **自建 HTTP 客户端丢上下文**：用自动装配的 Builder，不要 `new RestTemplate()`。
5. **baggage 与 MDC 混淆**：MDC 的 traceId/spanId 默认开启；baggage 字段要显式配 `remote-fields` / `correlation.fields` 才会传播或进日志。
6. **采样率各服务不一致**：入口采样决策要随 W3C/B3 头传播；服务端另配 `always-on` 可能造成半截链。
7. **liveness 里塞链路检查**：追踪导出失败不应让应用被 K8s 重启；导出是旁路，失败只应告警。

## Links

- [Spring Boot 枢纽页](/docs/CS/Framework/Spring_Boot/Spring_Boot.md)
- [Spring Boot Actuator](/docs/CS/Framework/Spring_Boot/actuator.md)
- [Spring Boot 启动流程](/docs/CS/Framework/Spring_Boot/Start.md)
- [Spring Boot Test](/docs/CS/Framework/Spring_Boot/Test.md)
- [Tracing](/docs/CS/Distributed/Tracing/Tracing.md)
- [Zipkin](/docs/CS/Distributed/Tracing/Zipkin.md)

## References

1. [Spring Boot Reference：Tracing](https://docs.spring.io/spring-boot/reference/actuator/tracing.html)
2. [Spring Boot Reference：Observability](https://docs.spring.io/spring-boot/reference/actuator/observability.html)
3. [Micrometer Tracing Documentation](https://docs.micrometer.io/tracing/reference/)
4. [Micrometer Observation Documentation](https://docs.micrometer.io/micrometer/reference/observation.html)