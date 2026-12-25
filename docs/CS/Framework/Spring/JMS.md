## Introduction

Spring JMS（`spring-jms` 模块）是 Jakarta Messaging（JMS）的整合层，定位与 `JdbcTemplate` 类似：封装 `Connection` / `Session` / `MessageProducer` / `MessageConsumer` 的创建释放、异常转换、消息转换与事务参与。它在 Spring 体系里补齐了标准 JMS 的「消息驱动 POJO（MDP）」能力——不依赖 EJB 容器，用普通 Bean + `@JmsListener` 就能消费队列 / 主题。

> [!NOTE]
> **版本基线：Spring Framework 7.1.1（`spring-jms` 7.1.1）/ Boot 4.2.1**（2026-12-24 核对）。本页按 7.x 现行 API 与默认值整理。


与 [Spring AMQP](/docs/CS/Framework/Spring/AMQP.md)（RabbitMQ 专用）和 [Spring for Apache Kafka](/docs/CS/Framework/Spring/Kafka.md) 不同，Spring JMS 面向的是 **Jakarta Messaging 标准**：任何实现 `jakarta.jms.ConnectionFactory` 的 broker 都能接入，常见的是 ActiveMQ Artemis（见 [ActiveMQ](/docs/CS/MQ/ActiveMQ.md)）、ActiveMQ Classic、IBM MQ 以及应用服务器内置 JMS 提供者。版本基线：Framework 7.x / Boot 4 使用 `jakarta.jms.*` 命名空间（不再有 `javax.jms`）。

<div style="text-align: center;">

![Spring JMS 发送与监听链路](img/jms-path.svg)

</div>

<p style="text-align: center;">图 1. Spring JMS 的发送与监听链路：JmsClient / JmsTemplate 经 MessageConverter 发到 broker，监听容器驱动 @JmsListener 消费；回复走 @SendTo / JMSReplyTo，底部是本地事务、XA 与确认模式的边界。</p>

## Core Building Blocks

| 组件 | 包 | 职责 |
| :-- | :-- | :-- |
| `JmsTemplate` | `org.springframework.jms.core` | 发送、同步接收、回调式操作；配置完成后线程安全，可作单例共享 |
| `JmsClient` | `org.springframework.jms.core` | **7.0 新增**的流式 API，基于 `JmsTemplate`，面向 `org.springframework.messaging.Message`，推荐用于新代码 |
| `JmsMessagingTemplate` | `org.springframework.jms.core` | 4.1 起基于 `JmsTemplate` 的 Spring Messaging 适配（`MessageConverter` 走 `org.springframework.messaging`） |
| `MessageConverter` | `org.springframework.jms.support.converter` | Java 对象 ↔ `jakarta.jms.Message`；默认 `SimpleMessageConverter` |
| `MessageListener` / `SessionAwareMessageListener` | `jakarta.jms` / `org.springframework.jms.listener` | 异步消息回调；后者额外拿到 `Session` 便于回执或手工确认 |
| `MessageListenerAdapter` | `org.springframework.jms.listener` | 把普通 POJO 方法适配成 `MessageListener` |
| `DefaultMessageListenerContainer` | `org.springframework.jms.listener` | 默认监听容器：支持动态伸缩、外部事务（XA / JTA）、broker 断线恢复 |
| `SimpleMessageListenerContainer` | `org.springframework.jms.listener` | 简单监听容器：启动时创建固定数量 Session / Consumer，不支持动态伸缩与外部事务 |
| `JmsListenerContainerFactory` / `DefaultJmsListenerContainerFactory` | `org.springframework.jms.config` | `@JmsListener` 背后的容器工厂；默认查找名为 `jmsListenerContainerFactory` 的 Bean |
| `JmsListenerEndpointRegistry` | `org.springframework.jms.config` | 管理注解端点的容器生命周期（`start` / `stop` / `isRunning`） |
| `JmsTransactionManager` | `org.springframework.jms.connection` | 单 `ConnectionFactory` 的本地 JMS 事务管理，绑定 Connection / Session 对到线程 |
| `JmsException` 家族 | `org.springframework.jms` | 把受检 `jakarta.jms.JMSException` 翻译为未检查异常；未知提供者异常归入 `UncategorizedJmsException` |

## Connections and Caching

`JmsTemplate`、监听容器、`JmsTransactionManager` 都围绕一个 `jakarta.jms.ConnectionFactory` 工作。直接使用原生 `ConnectionFactory` 时，每次发送都要走 `ConnectionFactory → Connection → Session → MessageProducer` 的创建链，开销很大。Spring 提供两个包装实现：

| 实现 | 行为 | 适用 |
| :-- | :-- | :-- |
| `SingleConnectionFactory` | 所有 `createConnection()` 返回同一个 `Connection`，忽略 `close()` | 测试 / 简单独立应用；配合本地事务时每个事务仍有独立 Session |
| `CachingConnectionFactory` | 在单连接基础上缓存 `Session`、`MessageProducer`、`MessageConsumer`；`sessionCacheSize` 默认 1，但会按确认模式分别缓存，实际 Session 可能多于配置值 | 生产默认选择；消除重复创建中间对象的开销 |

- `CachingConnectionFactory` 的 Producer 按 destination 缓存，Consumer 按 destination + selector + noLocal + 持久化订阅名组合缓存；临时队列 / 临时主题不缓存。
- 高并发下如果连接池由应用服务器或 `pooled-jms` 管理，监听容器应直接使用**原生** `ConnectionFactory`（Boot 默认会解包 `CachingConnectionFactory` 给监听容器，让容器自己负责本地恢复），而不是共用 `JmsTemplate` 的缓存连接。
- Boot 默认用 `CachingConnectionFactory` 包装原生连接（可用 `spring.jms.cache.session-cache-size` 调整）；想用原生池化可引入 `org.messaginghub:pooled-jms` 并配置 `spring.activemq.pool.*` / `spring.artemis.pool.*`。

## JmsTemplate: Sending and Synchronous Receiving

```java
@Service
public class OrderPublisher {

    private final JmsTemplate jmsTemplate;

    public OrderPublisher(JmsTemplate jmsTemplate) {
        this.jmsTemplate = jmsTemplate;
    }

    public void publish(OrderCreatedEvent event) {
        jmsTemplate.convertAndSend("order.created", event);
    }
}
```

常用能力：

| 能力 | 入口 | 要点 |
| :-- | :-- | :-- |
| 发送 | `send(...)`、`convertAndSend(...)` | 可传 `Destination` 或名字；不传时使用模板的 `defaultDestination` |
| 同步接收 | `receive(...)`、`receiveAndConvert(...)`、`sendAndReceive(...)` | 阻塞等待，超时由 `receiveTimeout` 控制；请求-应答会创建临时队列；**不要在请求线程里空等** |
| 回调操作 | `execute(SessionCallback)`、`execute(ProducerCallback)` | 需要一次使用多个 `Session` / `MessageProducer` 操作时用 |
| 消息后处理 | `MessagePostProcessor` | 转换完成后补 header / property，或在发送前修改 `JMSCorrelationID`、`ReplyTo` |
| 默认消息类型 | `setPubSubDomain(...)` | 默认 `false`，按 Queue 解析 destination；Topic 场景要设为 `true` 或使用 Topic 对象 |
| QoS | `setExplicitQosEnabled(true)` + `setDeliveryMode` / `setPriority` / `setTimeToLive` | 不显式开启时，提供者可能使用自己的管理默认值，而不是模板上的配置 |
| 会话属性 | `setSessionTransacted(...)`、`setSessionAcknowledgeMode(...)` | 不接 `PlatformTransactionManager` 时决定 Session 是否事务化及确认模式 |

### MessageConverter

`convertAndSend` / `receiveAndConvert` 把转换委托给 `MessageConverter`：

| 实现 | 行为 |
| :-- | :-- |
| `SimpleMessageConverter`（默认） | `String` ↔ `TextMessage`、`byte[]` ↔ `BytesMessage`、`Map` ↔ `MapMessage` 等基础类型 |
| `JacksonJsonMessageConverter` | Jackson 3 的 JSON 转换器（**7.0 新增**，`MappingJackson2MessageConverter` 自 7.0 弃用，计划移除） |
| 自定义 `MessageConverter` | POJO + JSON / Avro / Protobuf 等；在模板与监听容器上配置同一个转换器，保证收发一致 |

对于新的消息抽象，优先用 `JmsClient`：它基于 `JmsTemplate`，但操作的是 Spring `org.springframework.messaging.Message`，抛 `org.springframework.messaging.MessagingException`，并复用 `org.springframework.messaging.converter.MessageConverter`：

```java
JmsClient jmsClient = JmsClient.create(connectionFactory);
jmsClient.destination("order.created")
        .withTimeToLive(5_000)
        .send(orderCreatedEvent);
```

> [!NOTE]
> `JmsGatewaySupport` 自 7.0 起弃用，直接注入 `JmsTemplate` 或 `JmsClient` 即可，不要再继承它。

## Asynchronous Receiving and Listener Containers

### @JmsListener

```java
@Configuration
@EnableJms
public class JmsConfig {

    @Bean
    JmsListenerContainerFactory<?> jmsListenerContainerFactory(ConnectionFactory connectionFactory) {
        var factory = new DefaultJmsListenerContainerFactory();
        factory.setConnectionFactory(connectionFactory);
        factory.setSessionTransacted(true);
        factory.setConcurrency("3-10");
        return factory;
    }
}

@Component
public class OrderListener {

    @JmsListener(destination = "order.created", concurrency = "2-4")
    public void onOrderCreated(OrderCreatedEvent event) {
        // 幂等 + 业务处理
    }
}
```

- 开启方式：裸 Spring 工程在 `@Configuration` 上加 `@EnableJms`；Boot 在检测到 JMS 基础设施时会自动配置默认的 `JmsListenerContainerFactory` 与注解驱动端点。
- 工厂解析：`@JmsListener` 默认找名为 `jmsListenerContainerFactory` 的 Bean；可用 `containerFactory = "myFactory"` 指定其他工厂。若要修改默认工厂的公共设置，实现 `JmsListenerConfigurer`，或（Boot 中）用 `DefaultJmsListenerContainerFactoryConfigurer` 初始化自定义工厂。
- `@JmsListener` 可重复声明，同一方法可以监听多个 destination；`JmsListenerEndpointRegistry` 可以按 `id` 找容器并做启停。
- 编程式注册端点：实现 `JmsListenerConfigurer`，用 `SimpleJmsListenerEndpoint` 调 `registrar.registerEndpoint(...)`，完全不依赖注解也可。
- 方法签名很灵活：可以注入原始 `jakarta.jms.Message`、`jakarta.jms.Session`、Spring `Message<?>`、`@Header` / `@Headers`；未标注的普通参数视为 payload，可加 `@Payload` 与 `@Valid`（配合 `DefaultMessageHandlerMethodFactory` 配置校验器）。
- 返回值：非 `void` 方法会作为回复发送到原消息的 `JMSReplyTo`，或类/方法上 `@SendTo` 指定的默认目标；需要运行时决定目的地时返回 `JmsResponse`，需要设置回复 QoS 时在容器工厂上配 `QosSettings`。

### DMLC vs SMLC

| 维度 | `DefaultMessageListenerContainer`（DMLC） | `SimpleMessageListenerContainer`（SMLC） |
| :-- | :-- | :-- |
| 默认选择 | 绝大多数场景用它 | 仅简单、非事务、固定并发场景 |
| 动态伸缩 | 支持（`concurrency = "min-max"`） | 不支持：启动时固定 Session / Consumer 数量 |
| 外部事务 | 支持 XA / `JtaTransactionManager` | **不支持**外部管理事务；仅支持原生 JMS 事务（`sessionTransacted = true`） |
| 本地事务 / 确认模式 | 支持 | 支持 |
| broker 恢复 | 可恢复；broker 不可用时默认 `BackOff` 每 5 秒重试，可替换为 `ExponentialBackOff` | 依赖提供者，无同等恢复能力 |
| 缓存级别 | 可配 `cacheLevel`；不缓存时每条消息新建连接与 Session，非持久订阅高负载下可能丢消息 | 固定会话，开销更小 |

> [!WARNING]
> 默认的 `AUTO_ACKNOWLEDGE` **不提供可靠保证**：监听器抛异常或容器关闭时，消息可能已被自动确认而丢失。可靠性要求下使用 `sessionTransacted = true`（或 `CLIENT_ACKNOWLEDGE`，它会重投但不把回复消息纳入同一事务），`AUTO_ACKNOWLEDGE` 只适合可丢消息的监控 / 日志场景。

## Transactions and Acknowledgement

### Local JMS Transaction

- `sessionTransacted = true`：监听器在事务化 JMS Session 中执行，正常返回后提交；抛出异常则回滚并触发 broker 重投。同步 `JmsTemplate.receive` 同理。
- `JmsTransactionManager`：把同一 `ConnectionFactory` 的 Connection / Session 对绑定到线程，`JmsTemplate` 会自动检测线程上的事务资源并复用它。在 `@Transactional` 方法里连续 `convertAndSend` 多条消息，会落在同一 JMS 事务里一起提交或回滚。
- **本地 JMS 事务不覆盖数据库**：数据库操作与 JMS 发送要原子，只有两条路：XA（`JtaTransactionManager` + XA-capable `ConnectionFactory` / `XADataSource`）或业务层 outbox 表 + 重试投递。官方也建议：能接受偶发重复时，优先本地事务 + 业务幂等，而不是为所有消息处理引入 XA。

### XA / JTA

`DefaultMessageListenerContainer` 在配置 `JtaTransactionManager` 时，会把收到的消息纳入 XA 事务，使「接收消息 + 数据库更新 + 发送回复」在同一个全局事务里。代价是依赖 JTA 事务管理器与 XA 资源，且要处理启发式异常；Boot 中只有在容器存在 `JtaTransactionManager` 时才会自动把默认监听工厂接到 JTA 上。

### Acknowledgement Modes

| 模式 | 行为 | 风险 |
| :-- | :-- | :-- |
| `AUTO_ACKNOWLEDGE` | 容器收到消息 / 监听器返回后由提供者确认 | 监听器失败或容器关闭可能丢消息 |
| `CLIENT_ACKNOWLEDGE` | 应用显式 `message.acknowledge()`；异常时可重投 | 不把同一 Session 的其它操作自动纳入事务；忘记确认会重复投递 |
| `DUPS_OK_ACKNOWLEDGE` | 延迟确认，性能优先 | 明确允许重复，消费端必须幂等 |

事务化 Session（`sessionTransacted = true`）下，提交即确认、回滚即重投，确认模式不再起决定作用；这时不要再混用 `CLIENT_ACKNOWLEDGE` 手工确认。

### Redelivery, Poison Messages and Idempotency

- JMS 语义是 **at-least-once**：事务回滚、确认超时、消费者崩溃都会导致重投。重投次数上限与死信队列（DLQ）由 broker 配置决定（ActiveMQ Artemis 的地址策略 / `max-delivery-attempts`、DLQ 路由），Spring 侧能拿到 `JMSRedelivered` 与 JMS 2.0 的 `JMSXDeliveryCount` 做分支。
- 消费端必须幂等：业务唯一键、去重表、状态机 CAS，三者至少一种。不要依赖「消息只会来一次」。
- 瞬时故障重试：在容器工厂上配置 `BackOff`（`org.springframework.util.backoff.ExponentialBackOff`）做 broker 连接恢复；业务异常可结合 `ErrorHandler` 记录 / 转人工，但最终仍要能在重投与 DLQ 间做取舍。
- 序列化安全：`ObjectMessage` 反序列化是已知攻击面，跨信任边界一律用 JSON converter（`JacksonJsonMessageConverter`）并限制可反序列化类型。

## Spring Boot Integration

引入 `spring-boot-starter-artemis` 或 `spring-boot-starter-activemq`（或自行提供 `ConnectionFactory` Bean）后，Boot 自动配置：

- `JmsTemplate`、`JmsClient`、`JmsMessagingTemplate`，容器里的 `MessageConverter` / `DestinationResolver` Bean 会自动装配到它们上；
- 默认的 `JmsListenerContainerFactory`，并自动关联 `MessageConverter`、`DestinationResolver`、`ExceptionListener` Bean；
- 默认监听工厂**默认是事务化的**：容器有 `JtaTransactionManager` 时接入 JTA，否则打开 `sessionTransacted`。监听方法（或委托方法）加 `@Transactional` 时，本地数据源事务与消息确认会在监听器返回后一起完成，同一 JMS Session 上的回复消息也包含在内；
- 常用配置：`spring.jms.template.default-destination`、`spring.jms.listener.acknowledge-mode`、`spring.jms.listener.auto-startup`、`spring.jms.listener.concurrency` / `max-concurrency`、`spring.jms.cache.session-cache-size`、`spring.jms.pub-sub-domain`、`spring.jms.jndi-name`。

需要更多工厂或覆盖默认设置时，注入 `DefaultJmsListenerContainerFactoryConfigurer` 初始化自己的 `DefaultJmsListenerContainerFactory`，并把原生 `ConnectionFactory`（Boot 4 提供 `ConnectionFactoryUnwrapper.unwrapCaching(...)`）传给它，再在 `@JmsListener(containerFactory = "myFactory")` 上引用。

## Version Changes

| 变化 | 版本 | 应对 |
| :-- | :-- | :-- |
| 命名空间统一到 `jakarta.jms.*` | Framework 6 / Boot 3 起 | 旧代码中的 `javax.jms` 全部迁移；Boot 4 不再提供兼容 |
| 新增 `JmsClient` 流式 API | Framework 7.0 | 新代码优先 `JmsClient` / `JmsTemplate` 注入；`JmsMessagingTemplate` 仍可用 |
| `MappingJackson2MessageConverter` 弃用 | Framework 7.0 | 改用 `JacksonJsonMessageConverter`（Jackson 3） |
| `JmsGatewaySupport` 弃用 | Framework 7.0 | 直接注入 `JmsTemplate` 或 `JmsClient` |
| 退避实现统一到 `org.springframework.util.backoff` | Framework 7.0 | 容器恢复、错误处理不再依赖 `spring-retry` 的 `BackOffPolicy`；参见 [Retry](/docs/CS/Framework/Spring/Retry.md) |
| 空安全注解迁移到 JSpecify | Framework 7.0 | 去掉 `org.springframework.lang` 的 JSR-305 注解 |

## Common Pitfalls

| 陷阱 | 现象 | 处理 |
| :-- | :-- | :-- |
| **`@JmsListener` 不消费** | 应用启动正常，消息一直堆在队列 | 检查是否 `@EnableJms`（Boot 通常自动开启）、是否定义了多个 `JmsListenerContainerFactory` 导致默认名缺失、Broker 连接与 `destination` 名称是否正确；通过 `JmsListenerEndpointRegistry` 看容器是否 `isRunning` |
| **`AUTO_ACKNOWLEDGE` 下消息丢失** | 监听器抛异常或发布重启后消息没了 | 用 `sessionTransacted = true` 或 `CLIENT_ACKNOWLEDGE`，并配置重投 / DLQ |
| **本地 JMS 事务与数据库事务混用** | JMS 发送回滚了数据库却提交了，反之亦然 | 本地 JMS 事务只覆盖 JMS；需要跨资源原子性用 XA，或 outbox + 幂等消费 |
| **把 `JmsTemplate.receive()` 放在请求链路** | 接口 RT 抖动、线程被阻塞、超时后消息可能被别的消费者拿走 | 异步化：监听容器 + 回调；必须同步时设置很短 `receiveTimeout` 并明确语义 |
| **`pubSubDomain` 默认按 Queue 解析** | 配了 Topic 名字却当队列用，消费不到广播消息 | 显式 `setPubSubDomain(true)`（Boot 配 `spring.jms.pub-sub-domain=true`），或直接使用 `Topic` 对象；持久订阅还要正确设置订阅名与 client ID |
| **多个监听容器共用 `CachingConnectionFactory`** | broker 连接数触顶、容器本地恢复互相影响 | 监听容器用原生 `ConnectionFactory`，`CachingConnectionFactory` 主要留给 `JmsTemplate` |
| **默认发送 QoS 不生效** | `setDeliveryMode` / `setTimeToLive` 设置后消息仍是提供者默认值 | `JmsTemplate` 显式 `setExplicitQosEnabled(true)`；或逐条用 `MessagePostProcessor` 设置 |
| **监听器方法自调用 / 非 Spring Bean** | `@JmsListener` 没注册或 `@Transactional` 不生效 | 监听器必须是容器管理的 Bean；事务代理通过代理对象调用时生效 |
| **依赖 `ObjectMessage` 传对象** | 升级或跨系统后反序列化失败，且存在反序列化漏洞 | 用 JSON converter + 明确 DTO，禁止受信范围外的类反序列化 |
| **消费端非幂等** | 重投 / 重复消费导致重复扣款、重复发货 | 业务唯一键 + 去重表 + 状态机；重试只针对可重入的处理逻辑 |

## Links

- [Spring](/docs/CS/Framework/Spring/Spring.md)
- [Spring AMQP](/docs/CS/Framework/Spring/AMQP.md)
- [Spring for Apache Kafka](/docs/CS/Framework/Spring/Kafka.md)
- [Spring Integration](/docs/CS/Framework/Spring/Integration.md)
- [Transaction](/docs/CS/Framework/Spring/Transaction.md)
- [Retry](/docs/CS/Framework/Spring/Retry.md)
- [ActiveMQ Artemis（MQ 目录）](/docs/CS/MQ/ActiveMQ.md)
- [Spring Boot](/docs/CS/Framework/Spring_Boot/Spring_Boot.md)

## References

- [Spring Framework Reference - JMS (Java Message Service)](https://docs.spring.io/spring-framework/reference/7.0/integration/jms.html)
- [Spring Framework Reference - Annotation-driven Listener Endpoints](https://docs.spring.io/spring-framework/reference/7.0/integration/jms/annotated.html)
- [Spring Boot Reference - JMS](https://docs.spring.io/spring-boot/reference/messaging/jms.html)
- [Spring Framework 7.0 Javadoc - org.springframework.jms](https://docs.spring.io/spring-framework/docs/7.0.x/javadoc-api/org/springframework/jms/package-summary.html)
- [Jakarta Messaging 3.1 Specification](https://jakarta.ee/specifications/messaging/3.1/)
- [Apache ActiveMQ Artemis Documentation](https://activemq.apache.org/components/artemis/documentation/)
