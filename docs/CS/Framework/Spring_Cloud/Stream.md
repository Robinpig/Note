## Introduction

Spring Cloud Stream 是构建消息驱动微服务的统一框架。它在应用与具体消息中间件之间加了一层抽象，让业务代码只面向"消息通道 / 绑定"编程，而底层到底是 Kafka、RabbitMQ、RocketMQ 还是 Kafka Streams，由可插拔的 **Binder** 决定，切换中间件通常只需换依赖和改配置，不必改业务代码。

它建立在 Spring Messaging（`Message`、`MessageChannel`）之上，从 3.x 起主推**函数式模型**（`java.util.function` 中的 `Supplier` / `Function` / `Consumer`），老的 `@StreamListener`、`@EnableBinding` 注解已被取代。

> **源码基线：Spring Cloud 2026.0.1（Paddington）→ Spring Cloud Stream 5.1.1（`spring-cloud-stream`、`spring-cloud-stream-binder-kafka` 5.1.1）。** 依赖 Spring Boot 4.2.1、Spring Framework 7.1.1、Spring Integration 7.2.1、Jackson 3.1.9；Kafka Binder 走 `spring-kafka` 3.3.x/4.x 体系。本页默认值均按该版本核对。
>
> 版本变化：5.0 起迁移到 **Jackson 3**（`tools.jackson`），并因 Reactor Kafka 停止维护而**移除** `spring-cloud-stream-binder-kafka-reactive`；截至 5.1.1，`spring.cloud.stream.poller.*` 已弃用（改用 `spring.integration.poller.*`），`KafkaConsumerProperties.autoCommitOffset` 已弃用（改用 `ack-mode`），`StreamBridge` 新增严格只认已有绑定的 `sendToBinding(...)`。

## Architecture and Binder SPI

Spring Cloud Stream 把"应用想发/收什么"与"消息系统怎么存"拆成三层：

1. **函数层**：`Supplier` / `Function` / `Consumer` 等函数 Bean，或用 `StreamBridge` 命令式发送。
2. **绑定层**：函数输入输出被映射成 `<name>-in-0` / `<name>-out-0` 绑定名，绑定配置声明 destination、group、content-type、并发与分区等语义。
3. **Binder 层**：Binder SPI 把绑定翻译成具体中间件资源。Binder 负责消费者组、分区、offset、序列化、重试、死信队列等细节，业务层保持中立。

<div style="text-align: center;">

![Spring Cloud Stream 5.1.1 函数到绑定的装配链路](img/cloud-stream-binding-flow.svg)

</div>

<p style="text-align: center;">图 1. Spring Cloud Stream 5.1.1 函数到绑定的装配链路：函数 Bean 与 StreamBridge 如何落到绑定名，再由 Binder SPI 映射到中间件。</p>

Binder 的对应关系：

| Binder | destination 映射 | 消费组与分区 |
| :-- | :-- | :-- |
| Kafka Binder | topic | consumer group / partition / offset |
| RabbitMQ Binder | exchange / queue | queue 绑定到 exchange，并发消费者 |
| RocketMQ Binder（[Spring Cloud Alibaba](/docs/CS/Framework/Spring_Cloud/Alibaba.md)） | topic | consumer group / message queue |
| Kafka Streams Binder | topic（`KStream` / `KTable`） | 由 Kafka Streams 拓扑管理状态与分区 |

需要多个中间件共存时（迁移期、桥接应用），可定义多个 binder 实例并按需指派；`default-binder` 指定未显式选择时的默认 Binder：

```yaml
spring:
  cloud:
    stream:
      default-binder: kafka-binder
      binders:
        kafka-binder:
          type: kafka
          environment:
            spring.cloud.stream.kafka.binder.brokers: kafka:9092
        rabbit-binder:
          type: rabbit
          environment:
            spring.rabbitmq.host: rabbit
      bindings:
        bridge-in-0:
          binder: kafka-binder
          destination: orders
        bridge-out-0:
          binder: rabbit-binder
          destination: orders-exchange
```

Binder 的 `type` 决定加载哪个 Binder 实现（如 `kafka`、`rabbit`）；某个 binder 的 `environment` 里写的是该 Binder 自己的配置，命名空间与主配置一致（上例仍是 `spring.cloud.stream.kafka.binder.*`，只是只作用于这个 binder 实例）。

## Functional Model

框架按函数 Bean 的名字加上输入输出方向自动生成绑定，无需注解即可完成装配。

### Producer

等价于旧的 `MessageChannel#send`，用一个 `Supplier` 周期或按需产出消息：

```java
@Configuration
public class ProducerConfig {

    // 默认每 1s 触发一次 poll，每次最多产出 1 条
    @Bean
    public Supplier<Message<String>> toUppercase() {
        return () -> MessageBuilder.withPayload("hello").build();
    }
}
```

`Supplier` 是**轮询驱动**的，适合定时产出（如心跳、周期快照）。5.1.1 中轮询默认 `fixed-delay=1s`、`max-messages-per-poll=1`；配置项已迁移到 Spring Integration：

```yaml
spring:
  integration:
    poller:
      fixed-delay: 5s
      max-messages-per-poll: 20
      # 旧的 spring.cloud.stream.poller.* 仍兼容但已弃用
```

要在 HTTP 请求、定时任务等命令式代码里显式发送，用 `StreamBridge`：

```java
@Service
public class OrderService {

    private final StreamBridge streamBridge;

    public void placeOrder(Order order) {
        orderRepository.save(order);
        streamBridge.send("orderPlaced-out-0", new OrderPlacedEvent(order.getId()));
    }
}
```

`StreamBridge` 的发送方法在 5.1.1 有两套语义，容易混：

| 方法 | 语义 |
| :-- | :-- |
| `send(bindingOrDestination, payload)` | 先按绑定名找；**找不到就把这个字符串当动态 destination**，现场创建绑定 |
| `send(bindingOrDestination, binderName, payload)` | 指定 Binder 发送；同样在找不到绑定时按动态 destination 创建 |
| `sendToBinding(bindingName, payload)` | **只发给已存在的输出绑定**，不存在直接失败，绝不当作动态 destination |

`send` 返回 `boolean` 表示是否发送成功。动态 destination 会进入 `StreamBridge` 的通道缓存，默认只保留 **10** 个（`spring.cloud.stream.dynamic-destination-cache-size`），超出后按 LRU 驱逐并解绑生产者。这意味着把请求 ID、用户 ID 之类高基数变量拼成绑定名，会把缓存冲垮、反复建绑解绑——生产代码应当只用固定的绑定名；要动态发往任意 topic，直接用底层客户端或显式配置 `destinations` 更可控。

如果用 `StreamBridge` 发往固定输出绑定，又不想写 `Supplier`，用 `spring.cloud.stream.source` 声明输出绑定（例如 `spring.cloud.stream.source=orderPlaced` 会生成 `orderPlaced-out-0`），这样启动时就完成绑定配置，不与动态缓存纠缠。

### Processor and Consumer

用 `Function`（一进一出，可链式组合）或 `Consumer`（只进不出）：

```java
@Bean
public Function<String, String> uppercase() {
    return s -> s.toUpperCase();
}

@Bean
public Consumer<String> logSink() {
    return s -> System.out.println("received: " + s);
}
```

多个函数用分号声明，用管道符串接：

```yaml
spring:
  cloud:
    function:
      definition: toUppercase|uppercase|logSink
```

`|` 表示把前一个函数的输出作为后一个函数的输入（同一 JVM 内组合）；`;` 表示并列装配多个互不连接的函数。注意 `spring.cloud.function.definition` 决定**装配哪些函数**，并不决定 destination——destination 仍在 `spring.cloud.stream.bindings.<bindingName>` 下配置。

### Binding Naming Rules

绑定名遵循 `<函数名>-<in|out>-<下标>`，下标从 0 起，多个输入输出依次递增：

| 函数形态 | 生成的绑定 |
| :-- | :-- |
| `Supplier<T>` | `<name>-out-0` |
| `Consumer<T>` | `<name>-in-0` |
| `Function<T,R>` | `<name>-in-0`、`<name>-out-0` |
| `Function<Tuple2<A,B>, Tuple2<C,D>>` | `<name>-in-0`、`-in-1`、`-out-0`、`-out-1` |

函数名由 Bean 名决定，可用 `@Bean("orderProcessor")` 显式指定；`definition` 中使用的也是这个名字。这是纯约定，**拼错一个字符不会报错，只会静默地绑定到一个新 destination 上**（通常表现为"消息发了但没人收"）。排查时先打印 `/actuator/bindings`（需暴露端点）核对实际绑定名和 destination。

### Binding Configuration

```yaml
spring:
  cloud:
    function:
      definition: uppercase;logSink
    stream:
      bindings:
        uppercase-in-0:
          destination: orders
          group: order-service        # 消费者组
          content-type: application/json
          consumer:
            concurrency: 3            # 默认 1
            max-attempts: 3           # 默认 3
        uppercase-out-0:
          destination: orders-upper
          producer:
            partition-key-expression: headers['partitionKey']
            partition-count: 6        # 默认 1
      kafka:
        binder:
          brokers: localhost:9092
```

`content-type` 默认 `application/json`；`consumer.concurrency` 默认 1，`consumer.max-attempts` 默认 3，退避默认初始 1s、上限 10s、倍数 2.0。

`group` 是生产环境必配项。源码 `BindingUtils.createConsumerConfigs` 的规则是：**匿名消费组** `auto.offset.reset=latest`，**命名消费组**默认 `earliest`（可用 `consumer.start-offset` 覆盖）。不配 group 时框架每次启动创建匿名消费者组，从 `latest` 开始读——**服务停机期间的事件会永久丢失**，且 Kafka binder 下匿名组无法启用 DLQ。显式配了 group 后，新建组默认从 `earliest` 开始。

## Partition and Ordering

Kafka 只保证分区内有序。要让同一订单的事件按序处理，必须让它们落到同一分区——通过消息键实现：

```java
Message<OrderPlacedEvent> msg = MessageBuilder
        .withPayload(event)
        .setHeader(KafkaHeaders.MESSAGE_KEY, event.orderId().getBytes())
        .build();
streamBridge.send("orderPlaced-out-0", msg);
```

生产者侧也可用 `partition-key-expression`（SpEL）从消息中提取分区键，配合 `partition-count` 声明分区数。`partition-count` 是 **topic 创建与校验时的期望值**，不是运行期路由魔法：

- topic 不存在时，按 `max(partition-count, min-partition-count)` 创建（`min-partition-count` 默认 1）。
- topic 已存在但分区数小于期望值：`auto-add-partitions` 默认 `false`，生产者绑定会抛 `ProvisioningException` 导致启动失败；消费者绑定在 `auto-rebalance-enabled=true` 时容忍并告警"会有空闲消费者"，因为 `instanceCount × concurrency` 是它算出的期望分区数。
- 换分区键或增加分区都会破坏"同键同分区"的连续性，历史积压与状态存储要一起评估。

## Reliability

### Retry: What 5.1.1 Actually Does

消费失败后的重试行为在 5.1.1 的 `KafkaMessageChannelBinder` 里是明确的：

```text
if (!batchMode && maxAttempts > 1 && no transaction) {
    adapter.setRetryTemplate(buildRetryTemplate(...));
    adapter.setRecoveryCallback(errorInfrastructure.getRecoverer());
    if (!enableDlq) container.setCommonErrorHandler(new DefaultErrorHandler(new FixedBackOff(0, 0)));
}
```

由此得到两条与旧文档/博客不同的结论：

1. **`max-attempts > 1` 时，重试不依赖是否启用 DLQ。** binder 会给适配器挂上自己构建的 `RetryTemplate`（默认 3 次尝试、指数退避 1s→10s、倍数 2.0）；是否启用 DLQ 只决定重试耗尽后消息去哪。
2. **`max-attempts: 1` 不等于关闭重试。** 条件是 `> 1`，设为 1 时 binder 不装 `RetryTemplate`，容器保持 spring-kafka 的默认 `DefaultErrorHandler`——默认还会重试 9 次（共 10 次尝试）。要真正"不重试"，必须用容器定制器替换 error handler：

```java
@Bean
ListenerContainerCustomizer<AbstractMessageListenerContainer<?, ?>> customizer() {
    return (container, destinationName, group) ->
        container.setCommonErrorHandler(new DefaultErrorHandler(new FixedBackOff(0L, 0L)));
}
```

`max-attempts` 只在非批量、无事务的监听路径生效；批量监听与事务提交由 spring-kafka 自己的错误处理与回滚策略接管，别指望 Stream 的这两个属性。

### Dead Letter Queue

```yaml
spring:
  cloud:
    stream:
      kafka:
        bindings:
          uppercase-in-0:
            consumer:
              enable-dlq: true
              dlq-name: orders-dlq
```

要点：

- `enable-dlq` 默认 **false**，且**必须已配置 `group`**，匿名组无法启用。
- 默认 DLQ 主题名是 `error.<destination>.<group>`，与 spring-kafka 原生的 `{topic}-DLT` 命名**不同**——两者混用时别按错名字找。`dlq-name` 可整体覆盖；`dlq-partitions` 可控制 DLQ 分区数。
- 重试耗尽后才进 DLQ（启用 DLQ 时恢复回调是 `DlqErrorMessageHandler`；未启用时不会进死信主题，走错误通道/丢弃路径）。
- 框架**不提供**任何死信消费机制：原因可能是暂时的（该回灌）也可能是永久的（回灌会造成无限循环）。官方示例的做法是回灌最多三次，之后转入 parking lot 主题。
- 回灌应用最好在主应用停止时运行，否则瞬时错误会很快耗尽重试次数。

<div style="text-align: center;">

![Spring Cloud Stream 5.1.1 Kafka Binder 消费可靠性路径](img/cloud-stream-reliability.svg)

</div>

<p style="text-align: center;">图 2. Spring Cloud Stream 5.1.1 Kafka Binder 消费可靠性路径：正常确认、重试与 DLQ 分叉，以及 max-attempts 与 ack-mode 的两个事实。</p>

### Manual Commit

5.1.1 中 `KafkaConsumerProperties.autoCommitOffset` 已标记弃用，**首选 binding 级 `consumer.ack-mode`**：

```yaml
spring:
  cloud:
    stream:
      kafka:
        bindings:
          manual-in-0:
            consumer:
              ack-mode: MANUAL_IMMEDIATE
```

设为 `MANUAL` / `MANUAL_IMMEDIATE` 后，入站消息里带 `KafkaHeaders.ACKNOWLEDGMENT` 头，业务处理完自行确认：

```java
@Bean
public Consumer<Message<String>> manual() {
    return msg -> {
        service.process(msg.getPayload());
        msg.getHeaders().get(KafkaHeaders.ACKNOWLEDGMENT, Acknowledgment.class).acknowledge();
    };
}
```

`MANUAL` 与 `MANUAL_IMMEDIATE` 的区别是后者立即提交位点、前者只把偏移量写入内存等待下一次 poll 提交；无论哪种，**确认必须发生在业务处理成功之后**，处理失败时不要确认。重试与手动确认同时开启时要清楚：异常抛出会先走 `RetryTemplate`，重试耗尽后才进入错误处理路径。

### Error Handling Principles

**不要用 try-catch 吞掉消费异常**。catch 住并正常返回会让位点前进，事件永久丢失——这比抛异常更糟。让异常传播出去，交给重试与 DLQ 机制处理，同时对 DLQ 深度建监控：那里堆积的未处理事件意味着有 bug 或数据契约不匹配。

启动阶段的绑定失败由 `binding-retry-interval`（默认 30 秒）控制重试，不会因为 broker 暂时不可达就让应用直接退出；但长时间连不上应看 binder 日志与健康端点，而不是只看应用是否存活。

### Idempotency

消息语义是 at-least-once，重试、重平衡、手动提交失败都会导致重复投递。**消费端幂等由业务保证**，框架不提供。参见 [Spring Kafka](/docs/CS/Framework/Spring/Kafka.md)。

## When Not to Use Stream

Stream 的价值在于**中间件可替换**与**配置化装配**。代价是：中间件的特有能力被抽象层挡住，出问题时要同时懂 Stream 和底层客户端两层。

| 场景 | 建议 |
| :-- | :-- |
| 需要在多个中间件间迁移或同时接入 | Stream |
| 只用 Kafka，且要用事务、Share Consumer、精确的位点控制、批量监听 | 直接用 [spring-kafka](/docs/CS/Framework/Spring/Kafka.md) |
| 要精细控制错误处理（`@RetryableTopic`、`ErrorHandlingDeserializer`） | 直接用 spring-kafka，抽象层会把配置项挡掉一层 |
| 需要 Kafka Streams 的有状态计算 | Kafka Streams Binder，或直接写 Kafka Streams |

一个经验判断：**排查问题时如果发现自己在给 binder 的配置项做翻译**（"Stream 的这个属性对应 Kafka 的哪个"），就说明抽象已经不划算了。

## Links

- [Spring Kafka](/docs/CS/Framework/Spring/Kafka.md)
- [Spring Cloud](/docs/CS/Framework/Spring_Cloud/Spring_Cloud.md)
- [Kafka](/docs/CS/MQ/Kafka/Kafka.md)
- [RabbitMQ](/docs/CS/MQ/RabbitMQ.md)
- [RocketMQ](/docs/CS/MQ/RocketMQ/RocketMQ.md)
- [Spring Cloud Alibaba](/docs/CS/Framework/Spring_Cloud/Alibaba.md)

## References

1. [Spring Cloud Stream Reference](https://docs.spring.io/spring-cloud-stream/reference/)
2. [Spring Cloud Stream - Functional Binding Names](https://docs.spring.io/spring-cloud-stream/reference/spring-cloud-stream/functional-binding-names.html)
3. [Apache Kafka Binder - Dead-Letter Topic Processing](https://docs.spring.io/spring-cloud-stream/reference/kafka/kafka-binder/dlq.html)
4. [Apache Kafka Binder Reference](https://docs.spring.io/spring-cloud-stream/reference/kafka/kafka-binder/kafka-binder.html)
5. [Spring Cloud Stream 5.1.1 Javadoc](https://docs.spring.io/spring-cloud-stream/docs/current/api/)
