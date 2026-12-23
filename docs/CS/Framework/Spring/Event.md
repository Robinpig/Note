## Introduction

Spring 的事件机制是应用内的观察者模式：发布者只依赖 `ApplicationEventPublisher`，监听者实现 `ApplicationListener` 或用 `@EventListener` 声明，二者通过 `ApplicationEventMulticaster` 解耦。它常用于领域事件、缓存失效、审计日志、跨模块通知，以及把“事务提交后”才应该做的动作推迟到提交完成之后。

默认情况下事件是**同步**的：`publishEvent` 在当前线程逐个调用监听器，监听器异常会直接影响发布者（可能回滚事务）。异步化不是默认行为，需要显式配置 multicaster 的 `TaskExecutor` 或给监听器加 `@Async`；而事务事件另有自己的投递时机与边界。

> 源码基线：`spring-context`、`spring-tx` **7.1.1** 官方源码；Boot 事件按 `spring-boot` **4.0.6** 源码核对。正文片段均取自对应版本，不引用源码行号；为便于阅读，代码块省略了 Javadoc 注释，方法体保持原样。

<div style="text-align: center;">

![Spring Event 发布、分发与事务阶段](img/event-multicast-flow.svg)

</div>

<p style="text-align: center;">图 1. Spring Event 发布、分发与事务阶段：上方是 publishEvent 的包装、早事件缓存与父上下文传播；中部是 multicaster 按 supportsAsyncExecution 分派监听器；下方是 @TransactionalEventListener 在事务各阶段的触发条件。</p>

## ApplicationEvent

`ApplicationEvent` 是所有内置事件类型的基类（`ApplicationEventPublisher#publishEvent(Object)` 也允许发布任意 POJO，由容器包装）。7.1.1 的源码如下（`ApplicationEvent.java`）：

```java
public abstract class ApplicationEvent extends EventObject {

	private static final long serialVersionUID = 7099057708183571937L;

	/** System time when the event happened. */
	private final long timestamp;

	public ApplicationEvent(Object source) {
		super(source);
		this.timestamp = System.currentTimeMillis();
	}

	public ApplicationEvent(Object source, Clock clock) {
		super(source);
		this.timestamp = clock.millis();
	}

	public final long getTimestamp() {
		return this.timestamp;
	}
```

- `source` 不能为空，通常传发布事件的组件或容器自身；
- `timestamp` 在构造时一次性确定，`getTimestamp()` 是 `final`；需要可注入时钟测试时使用 `ApplicationEvent(Object, Clock)`（5.3.8+）；
- 现代写法更推荐**普通 POJO 作为事件载荷**（payload），不必为每个事件继承 `ApplicationEvent`。发布 POJO 时，`AbstractApplicationContext.publishEvent(Object)` 会把它包装为 `PayloadApplicationEvent`，监听器可以直接用 `@EventListener` 声明参数类型，或用 `ApplicationListener<PayloadApplicationEvent<MyPayload>>`（较少用）。

## Publishing Events

发布入口是 `ApplicationEventPublisher`。容器（`ApplicationContext`）实现了它，业务组件也可以实现 `ApplicationEventPublisherAware` 或直接注入 `ApplicationEventPublisher`。

`AbstractApplicationContext.publishEvent(Object, ResolvableType)` 是整条发布链的起点（`AbstractApplicationContext.java`）：

```java
	protected void publishEvent(Object event, @Nullable ResolvableType typeHint) {
		Assert.notNull(event, "Event must not be null");
		ResolvableType eventType = typeHint;

		// Decorate event as an ApplicationEvent if necessary
		ApplicationEvent applicationEvent;
		if (event instanceof ApplicationEvent appEvent) {
			applicationEvent = appEvent;
			eventType = ResolvableType.forInstance(appEvent);
		}
		else {
			applicationEvent = new PayloadApplicationEvent<>(this, event);
			if (eventType == null) {
				eventType = ((PayloadApplicationEvent<?>) applicationEvent).getResolvableType();
			}
		}

		if (this.earlyApplicationEvents != null) {
			this.earlyApplicationEvents.add(applicationEvent);
		}
		else {
			getApplicationEventMulticaster().multicastEvent(applicationEvent, eventType);
		}

		// Publish event via parent context as well...
		if (this.parent != null) {
			if (this.parent instanceof AbstractApplicationContext parentContext) {
				parentContext.publishEvent(event, eventType);
			}
			else {
				this.parent.publishEvent(event);
			}
		}
	}
```

几个关键细节：

- **发布 POJO 也会成为 `ApplicationEvent`**：包装为 `PayloadApplicationEvent`，其 `getResolvableType()` 返回 `PayloadApplicationEvent<载荷类型>`，因此泛型监听器能按载荷类型匹配；
- **早事件缓存**：容器刷新早期（multicaster 尚未创建或初始化完成前）发布的事件会暂存到 `earlyApplicationEvents`；`registerListeners()` 阶段先注册静态监听器与容器内监听器 Bean 名称，再逐个 `multicastEvent` 补发，并清空早事件集合——这样早发布的事件不会丢；
- **父上下文传播**：只要 `parent != null`，本地分发完之后**总是继续向父上下文发布同一事件**（不是“本地没有监听器才传播”）；监听器需要自行按事件含义处理重复收到的情况；
- **`ResolvableType` 只解析一次**：事件类型在发布时确定并传给父上下文，避免每个监听器重复解析泛型。

`registerListeners()` 还有一个与 Bean 初始化相关的细节：

```java
	protected void registerListeners() {
		// Register statically specified listeners first.
		for (ApplicationListener<?> listener : getApplicationListeners()) {
			getApplicationEventMulticaster().addApplicationListener(listener);
		}
		// Do not initialize FactoryBeans here: We need to leave all regular beans
		// uninitialized to let post-processors apply to them!
		String[] listenerBeanNames = getBeanNamesForType(ApplicationListener.class, true, false);
		for (String listenerBeanName : listenerBeanNames) {
			getApplicationEventMulticaster().addApplicationListenerBean(listenerBeanName);
		}
		// Publish early application events now that we finally have a multicaster...
		Set<ApplicationEvent> earlyEventsToProcess = this.earlyApplicationEvents;
		this.earlyApplicationEvents = null;
		if (!CollectionUtils.isEmpty(earlyEventsToProcess)) {
			for (ApplicationEvent earlyEvent : earlyEventsToProcess) {
				getApplicationEventMulticaster().multicastEvent(earlyEvent);
			}
		}
	}
```

`getBeanNamesForType(ApplicationListener.class, true, false)` 的第三个参数 `allowEagerInit=false` 表示**不会为了收集监听器而提前初始化 `FactoryBean`**，普通监听器 Bean 也保持未初始化状态，留给后面的 BeanPostProcessor 处理；真正的实例化发生在监听器第一次收到事件时。

## Multicasting

`ApplicationEventMulticaster` 负责向监听器广播事件，默认实现是 `SimpleApplicationEventMulticaster`。容器刷新 `initApplicationEventMulticaster()` 时会检查名为 `applicationEventMulticaster` 的 Bean（`ApplicationEventMulticaster` 类型），没有自定义 Bean 就创建默认的 `SimpleApplicationEventMulticaster`。这是异步化与全局错误处理的入口。

### multicastEvent

7.1.1 的 `multicastEvent` 与 `invokeListener`（`SimpleApplicationEventMulticaster.java`）：

```java
	@Override
	public void multicastEvent(ApplicationEvent event) {
		multicastEvent(event, resolveDefaultEventType(event));
	}

	@Override
	public void multicastEvent(final ApplicationEvent event, @Nullable ResolvableType eventType) {
		ResolvableType type = (eventType != null ? eventType : resolveDefaultEventType(event));
		Executor executor = getTaskExecutor();
		for (ApplicationListener<?> listener : getApplicationListeners(event, type)) {
			if (executor != null && listener.supportsAsyncExecution()) {
				try {
					executor.execute(() -> invokeListener(listener, event));
				}
				catch (RejectedExecutionException ex) {
					// Probably on shutdown -> invoke locally
					invokeListener(listener, event);
				}
			}
			else {
				invokeListener(listener, event);
			}
		}
	}

	protected void invokeListener(ApplicationListener<?> listener, ApplicationEvent event) {
		ErrorHandler errorHandler = getErrorHandler();
		if (errorHandler != null) {
			try {
				doInvokeListener(listener, event);
			}
			catch (Throwable err) {
				errorHandler.handleError(err);
			}
		}
		else {
			doInvokeListener(listener, event);
		}
	}
```

分派规则可以归纳为：

| 场景 | 执行线程 | 异常去向 |
| :-- | :-- | :-- |
| 未配置 `taskExecutor` | 发布者当前线程，顺序执行监听器 | 默认直接向上抛，可能中断后续监听器并回滚发布者事务 |
| 配置了 `taskExecutor`，普通监听器（`supportsAsyncExecution()` 默认 `true`） | 线程池异步执行 | 在任务线程内抛出；没有 `ErrorHandler` 时不会传回发布者线程，只会走线程池的异常处理 |
| 配置了 `taskExecutor`，事务监听器（`supportsAsyncExecution()` 为 `false`） | 发布线程登记事务同步，回调阶段在事务完成线程执行 | 同上，取决于是否配置 `ErrorHandler` 与回调阶段 |
| 线程池拒绝任务（`RejectedExecutionException`） | 回退到发布线程同步执行 | 与同步路径一致 |

两个常用配置：

```java
@Bean(name = "applicationEventMulticaster")
public ApplicationEventMulticaster applicationEventMulticaster(ThreadPoolTaskExecutor eventExecutor) {
    SimpleApplicationEventMulticaster multicaster = new SimpleApplicationEventMulticaster();
    multicaster.setTaskExecutor(eventExecutor);          // 全局异步：所有 supportsAsyncExecution()==true 的监听器
    multicaster.setErrorHandler(t -> log.error("event listener failed", t));
    return multicaster;
}
```

> [!WARNING]
> **异步事件不要依赖异常传播**：同步监听器抛异常会让发布者感知并可能回滚事务；配置全局线程池后，监听器异常发生在工作线程，既不会中断发布者，也不会自动回滚发布者事务。需要可靠失败处理的场景应在监听器内部 `try-catch`，或在 `ErrorHandler` 中记录并进入补偿/重试，而不是假设异常会冒泡。

### Listener Matching and Ordering

`AbstractApplicationEventMulticaster#getApplicationListeners(event, type)` 的匹配规则：

1. 候选包括 `ApplicationListener` 实例、`ApplicationListener` Bean 名（首次用到时实例化）与 `ApplicationListenerMethodAdapter`；
2. 基于 `ResolvableType` 判断监听器声明的泛型事件类型能否接收当前事件，支持父类事件、接口事件以及 `ResolvableTypeProvider` 自定义事件类型；
3. 按 `Ordered` / `@Order` / `@Priority` 排序；没有顺序声明的监听器排在后面；
4. 匹配结果按事件类型缓存；`addApplicationListener*` 会清空缓存，因此运行期动态添加监听器能立即生效。

如果监听器声明的是具体事件类型（如 `OrderCreatedEvent`），`ApplicationListener<OrderCreatedEvent>` 只接收该类型及其子类；声明 `ApplicationListener<ApplicationEvent>` 会接收所有事件。泛型擦除下无法精确匹配的原始类型监听器会收到全部事件，但可能因参数不匹配在 `doInvokeListener` 抛出 `ClassCastException`——7.1.1 对此做了判别，把“监听器原本就不支持该事件”与真正的类型转换错误区分开。

### Generic Events and Payload Types

泛型事件（如 `OrderEvent<PaymentPayload>`）依赖 `ResolvableType` 保留类型参数。普通类继承 `ApplicationEvent` 时，JVM 泛型信息可能丢失；需要精确类型时实现 `ResolvableTypeProvider`：

```java
public class OrderEvent<T extends OrderPayload> extends ApplicationEvent implements ResolvableTypeProvider {

    private final T payload;
    private final ResolvableType payloadType;

    public OrderEvent(Object source, T payload) {
        super(source);
        this.payload = payload;
        this.payloadType = ResolvableType.forInstance(payload);
    }

    @Override
    public ResolvableType getResolvableType() {
        return ResolvableType.forClassWithGenerics(getClass(), this.payloadType);
    }
}
```

发布 POJO 时 `PayloadApplicationEvent` 已经实现了这一接口，不需要自己写。

## EventListener

声明式监听器通过 `EventListenerMethodProcessor` 扫描：它实现 `SmartInitializingSingleton`，在单例实例化完成后遍历容器中的 Bean 名称与方法，查找 `@EventListener` 方法，用 `EventListenerFactory`（默认 `DefaultEventListenerFactory`）创建 `ApplicationListenerMethodAdapter` 并注册到 `ApplicationEventMulticaster`。

```java
@Component
public class OrderEventListener {

    @EventListener(condition = "#event.type == 'PAY'")
    @Order(10)
    public void onOrderCreated(OrderCreatedEvent event) {
        log.info("order created: {}", event.getOrderId());
    }

    @EventListener
    public void onMessage(PayloadApplicationEvent<PaymentPayload> event) {
        // 也可以直接声明参数为载荷类型：public void onPayload(PaymentPayload payload)
    }
}
```

### Conditions and Order

- `condition` 是 SpEL 表达式，可用 `#event` 访问事件对象、用方法参数名/索引访问参数；依赖参数名时需 `-parameters` 编译，见 [SpEL](/docs/CS/Framework/Spring/SpEL.md)；
- 排序使用 `@Order`（或实现 `Ordered`），不是 annotation 的 `order` 属性；
- `value` / `classes` 用于显式指定监听的事件类型；当指定多个事件类型时，监听方法不能再声明参数。

### Return Value and Follow-up Events

`@EventListener` 方法的返回值如果非 `null`，会被 `ApplicationListenerMethodAdapter.handleResult` 自动当作**新事件再次发布**；返回值是数组或集合时逐个发布，返回 `CompletionStage` 时完成后再发布其结果。这适合串联“处理 A 后发出 B”，但也容易误发事件——如果方法只是返回业务对象而不想再发事件，把返回类型改成 `void` 或返回 `null`。

### Async Execution with @Async

给监听器 Bean 的监听方法加上 `@Async`：

```java
@Component
public class AuditEventListener {

    @Async
    @EventListener
    public void onOrderCreated(OrderCreatedEvent event) {
        auditClient.record(event);
    }
}
```

- 这种方式只影响该监听器方法，不动全局 multicaster；`ApplicationListenerMethodAdapter#doInvoke` 通过 `applicationContext.getBean(beanName)` 取得目标 Bean（AOP 代理），因此 `@Async` 拦截器生效；
- `@Async` 的线程池由 `AsyncConfigurer` 或 `@EnableAsync` 配置决定，返回值需要 `Future` / `CompletableFuture` / `void`；
- 与全局 `applicationEventMulticaster` 配置的 `taskExecutor` 同时存在时，普通监听器会先被 multicaster 提交到全局线程池，再触发 `@Async` 代理提交到异步线程池，形成两层线程池；通常只选一种异步方案。

## TransactionalEventListener

`@TransactionalEventListener` 是解决“事务未提交就发 MQ/调远程服务，导致事务回滚后下游数据不一致”的标准工具。它把监听器执行绑定到当前线程的事务同步周期上，属于 `spring-tx`，不是 `spring-context`。

```java
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
@Documented
@EventListener
public @interface TransactionalEventListener {

	TransactionPhase phase() default TransactionPhase.AFTER_COMMIT;

	@AliasFor(annotation = EventListener.class, attribute = "classes")
	Class<?>[] value() default {};

	@AliasFor(annotation = EventListener.class, attribute = "classes")
	Class<?>[] classes() default {};

	@AliasFor(annotation = EventListener.class, attribute = "condition")
	String condition() default "";

	@AliasFor(annotation = EventListener.class, attribute = "defaultExecution")
	boolean fallbackExecution() default false;

	@AliasFor(annotation = EventListener.class, attribute = "id")
	String id() default "";
}
```

### Defaults and Fallback

- `phase` 默认 `AFTER_COMMIT`：只有事务成功提交后接收事件；
- `fallbackExecution` 默认 `false`：**没有活动事务时事件被静默丢弃**，不报错也不执行。只有显式设置为 `true` 才会立即执行；`AFTER_ROLLBACK` 在 fallback 模式下会打印 warn 日志，因为此时并没有回滚发生；
- 事务事件监听器只有在事件发布时处于**活动事务且事务同步已启用**的线程中，才会被登记到 `TransactionSynchronizationManager`；仅存在 `@Transactional` 注解但没有真正开启事务（如自调用、传播级别 `SUPPORTS` 且无外层事务）同样会被判定为无事务；
- `condition`、`classes` / `value`、`id` 都通过 `@AliasFor` 复用 `@EventListener` 的语义，排序同样用 `@Order`。

### TransactionPhase

```java
public enum TransactionPhase {

	BEFORE_COMMIT,

	AFTER_COMMIT,

	AFTER_ROLLBACK,

	AFTER_COMPLETION

}
```

各阶段与 `TransactionSynchronization` 回调的对应关系（`TransactionalApplicationListenerSynchronization.java`）：

| 阶段 | 触发回调 | 触发条件 / 注意点 |
| :-- | :-- | :-- |
| `BEFORE_COMMIT` | `beforeCommit(boolean readOnly)` | 提交前执行；此阶段抛异常会阻止提交并触发回滚 |
| `AFTER_COMMIT`（默认） | `afterCompletion(int status)` | 仅 `status == STATUS_COMMITTED` 时执行；**不是新事务** |
| `AFTER_ROLLBACK` | `afterCompletion(int status)` | 仅 `status == STATUS_ROLLED_BACK` 时执行 |
| `AFTER_COMPLETION` | `afterCompletion(int status)` | 无论提交或回滚都执行；可接收 `status` 参数做分支 |

实现里 `AFTER_COMMIT` 与 `AFTER_ROLLBACK` 是 `AFTER_COMPLETION` 在状态维度的特化：它们不调用 `TransactionSynchronization#afterCommit()`，而是在 `afterCompletion` 中按 `status` 过滤。这样设计的原因是 `afterCommit` 阶段事务资源可能仍处于激活状态（连接尚未 clean up，数据访问仍可能把操作加入原事务而最终并未提交），Spring 选择统一在 `afterCompletion` 触发，确保事务资源状态明确。

### AFTER_COMMIT Is Not a New Transaction

这是最容易踩的坑。`AFTER_COMMIT` 执行时原事务已经提交完毕，但**事务资源可能仍绑定在当前线程**：

```java
@Transactional
public void createOrder(Order order) {
    orderRepository.save(order);
    applicationEventPublisher.publishEvent(new OrderCreatedEvent(order.getId()));
}

@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
@Transactional(propagation = Propagation.REQUIRES_NEW)   // 必须显式开新事务
public void syncToWarehouse(OrderCreatedEvent event) {
    warehouseRepository.insert(event.getOrderId());
}
```

- 在 `AFTER_COMMIT` 监听器里直接调用 `JpaRepository.save()`，默认传播级别 `REQUIRED` 会“加入”仍在当前线程绑定的旧事务资源；旧事务已经提交，这次写入不会真正提交，表现为“代码执行了但数据没落库”或连接已释放异常；
- 需要写库时给监听器方法加 `@Transactional(propagation = Propagation.REQUIRES_NEW)`，通过代理开启新事务；或把消费逻辑交给独立的异步线程/消息队列；
- 跨服务可靠投递优先使用事务表 / outbox 模式，而不是在 `AFTER_COMMIT` 里直接发 MQ 后假设两者原子。

### Reactive Transactions

> [!WARNING]
> **版本纠偏**：旧资料常说“`@TransactionalEventListener` 与响应式事务不兼容”，这是 6.0 及以前的结论。**Spring Framework 6.1+ 已支持 `ReactiveTransactionManager`**：当事件源实现了 `TransactionContext`（或由 `org.springframework.transaction.reactive.TransactionalEventPublisher` 发布事件）时，`TransactionalApplicationListenerSynchronization.register` 会用响应式事务同步注册监听器，在 Reactor 的 `beforeCommit` / `afterCompletion` 阶段触发。注意要求是事件 source 携带事务上下文，不是只加一个注解就自动生效。

### Interaction with @Async

`@TransactionalEventListener` 与 `@Async` 可以组合，但执行顺序需要理解清楚：

1. 发布线程处于事务中，multicaster 调用 `TransactionalApplicationListenerMethodAdapter`，它在发布线程登记事务同步回调（事务监听器的 `supportsAsyncExecution()` 为 `false`，所以不会被全局 `taskExecutor` 整体切走）；
2. 事务提交或回滚触发回调，回调在该阶段执行 `listener.processEvent(event)`；
3. `processEvent` 通过容器取监听器 Bean（代理），此时 `@Async` 拦截器把真正的监听方法提交到异步线程池。

因此正确的组合用法是：**事件同步登记事务回调，监听方法异步执行**。不要在发布线程才启动的异步任务里登记事务事件——那时已经脱离事务同步上下文，事务事件会被跳过或按 fallback 处理。

## SpringApplicationEvent

Boot 的启动事件都继承 `SpringApplicationEvent`（它本身继承 `ApplicationEvent`），携带启动参数 `args` 与 `SpringApplication` 本身：

```java
public abstract class SpringApplicationEvent extends ApplicationEvent {

	private final String[] args;

	public SpringApplicationEvent(SpringApplication application, String[] args) {
		super(application);
		this.args = args;
	}

	public SpringApplication getSpringApplication() {
		return (SpringApplication) getSource();
	}

	public final String[] getArgs() {
		return this.args;
	}

}
```

启动过程中的主要事件（均为 `SpringApplicationEvent` 子类）：

| 顺序 | 事件 | 时机 / 注意点 |
| :-- | :-- | :-- |
| 1 | `ApplicationStartingEvent` | 启动开始，此时 Environment 与 ApplicationContext 尚未创建，监听器需放在 `spring.factories` |
| 2 | `ApplicationEnvironmentPreparedEvent` | Environment 准备完成，ApplicationContext 尚未创建；可用 `EnvironmentPostProcessor` 或监听器修改配置 |
| 3 | `ApplicationContextInitializedEvent` | ApplicationContext 已创建并加载 `ApplicationContextInitializer`，Bean 定义尚未加载 |
| 4 | `ApplicationPreparedEvent` | Bean 定义已加载，refresh 尚未开始；容器内监听器开始能看到事件 |
| 5 | `ApplicationStartedEvent` | refresh 完成之后、调用 runners 之前 |
| 6 | `ContextStartedEvent` | 调用 `context.start()` 之后 |
| 7 | `ApplicationReadyEvent` | 应用可以对外服务，runners 已执行 |
| 8 | `ApplicationFailedEvent` | 启动失败时发出，可用于记录失败原因 |

注意 `ApplicationReadyEvent` 与 `ContextRefreshedEvent` 的区别：前者是 Boot 的应用级事件（含 runners 执行），后者是 Framework 容器刷新完成事件，在 refresh 刚结束时发出，不等待 ApplicationRunner / CommandLineRunner。

## Common Implementations

| 事件 / 实现 | 模块 / 发布者 | 用途 |
| :-- | :-- | :-- |
| `ContextRefreshedEvent` | `spring-context` / 容器 refresh | 容器刷新完成（所有单例已实例化） |
| `ContextStartedEvent` / `ContextStoppedEvent` / `ContextClosedEvent` | `spring-context` | 容器生命周期控制与关闭；关闭后发布 `ContextClosedEvent` |
| `ApplicationListener<E>` | `spring-context` | 编程式监听器；`@FunctionalInterface`，常用 lambda 或 `ApplicationListener.forPayload` |
| `ServletRequestHandledEvent` | `spring-webmvc` | 请求处理完成后的性能/审计事件，携带 request 信息 |
| `SessionDestroyedEvent` / `SessionCreatedEvent` | `spring-session` / `spring-web` | 会话生命周期事件（取决于实现） |
| `SpringApplicationEvent` 族 | `spring-boot` | 启动生命周期钩子 |
| `PayloadApplicationEvent<T>` | `spring-context` | 包装 POJO 事件载荷，支持泛型类型解析 |

## Links

- [Spring](/docs/CS/Framework/Spring/Spring.md)
- [IoC Container](/docs/CS/Framework/Spring/IoC.md)
- [Transaction](/docs/CS/Framework/Spring/Transaction.md)
- [AOP](/docs/CS/Framework/Spring/AOP.md)
- [SpEL](/docs/CS/Framework/Spring/SpEL.md)
- [Spring Boot 启动流程](/docs/CS/Framework/Spring_Boot/Start.md)

## References

1. [Spring Framework Reference - Application Events and Listeners](https://docs.spring.io/spring-framework/reference/core/beans/context-introduction.html#context-functionality-events)
2. [Spring Framework Reference - Transaction-bound Events](https://docs.spring.io/spring-framework/reference/data-access/transaction/event.html)
3. [Spring Framework 7.1 Javadoc - ApplicationEventPublisher](https://docs.spring.io/spring-framework/docs/7.1.x/javadoc-api/org/springframework/context/ApplicationEventPublisher.html)
4. [Spring Framework 7.1 Javadoc - TransactionalEventListener](https://docs.spring.io/spring-framework/docs/7.1.x/javadoc-api/org/springframework/transaction/event/TransactionalEventListener.html)
5. [Spring Boot Reference - SpringApplication Events](https://docs.spring.io/spring-boot/reference/features/spring-application.html#features.spring-application.application-events-and-listeners)
