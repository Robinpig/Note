## Introduction

Spring 的 `spring-context` 模块内置了一套轻量任务执行与调度模型：`@Async` 把方法调用提交到线程池异步执行，`@Scheduled` 把方法注册到调度器按 cron / 固定频率触发；两者都通过 `TaskExecutor` / `TaskScheduler` 抽象与具体线程实现解耦，并可以由 Spring Boot 自动装配默认实例。

Spring 7 / Boot 4 进一步把 Java 21 虚拟线程做成一等公民：`spring.threads.virtual.enabled=true` 会让 Web 请求处理、`@Async` 执行、`@Scheduled` 调度统一切换到虚拟线程实现，业务代码无需改动。

> 源码基线：`spring-aop`、`spring-context`、`spring-core` **7.1.1** 官方源码；Boot 默认值取自 Boot **4.0.6** 的 `TaskExecutionProperties` / `TaskSchedulingProperties`。正文片段均取自该版本，不引用源码行号；为便于阅读，代码块省略了 Javadoc 注释，方法体保持原样。

<div style="text-align: center;">

![Task 异步执行与定时调度的代理模型](img/task-async-scheduling.svg)

</div>

<p style="text-align: center;">图 1. Task 异步执行与定时调度的代理模型：上方是 @Async 经过 AsyncExecutionInterceptor 提交到 TaskExecutor 的链路，中部是 Boot 默认线程池参数与陷阱，下方是 @Scheduled 的调度器默认单线程与选型建议。</p>

## Async

### TaskExecutor

Spring 的 `TaskExecutor` 抽象与 `java.util.concurrent.Executor` 接口一致：

```java
@FunctionalInterface
public interface TaskExecutor extends Executor {
    @Override
    void execute(Runnable task);
}
```

框架内部（事件多播、JMS 监听容器、Quartz 集成等）都面向 `TaskExecutor` 编程，从而屏蔽 JDK 线程池、应用服务器托管线程、虚拟线程的差异。常用实现：

| 实现 | 行为 | 适用场景 |
| :--- | :--- | :--- |
| `SyncTaskExecutor` | 在调用线程同步执行，不异步 | 测试、要求同步的降级 |
| `SimpleAsyncTaskExecutor` | 每次任务新建线程，不复用；支持并发上限 | 不推荐生产使用；虚拟线程模式下作为虚拟线程执行器的一种包装 |
| `ThreadPoolTaskExecutor` | 包装 `ThreadPoolExecutor`，以 Bean 属性暴露池参数 | 生产默认选择 |
| `ConcurrentTaskExecutor` | 适配外部 `java.util.concurrent.Executor` | 需要复用已有 JDK 线程池 |
| `VirtualThreadTaskExecutor` | 每个任务跑在虚拟线程上 | 虚拟线程模式 |

### Default Executor Resolution

`@Async` 方法被拦截时，`AsyncExecutionAspectSupport.determineAsyncExecutor` 按下面的优先级选择执行器：

1. `@Async("name")` 或 `@Async("#{...}")` / `@Async("${...}")` 指定的限定符：按 Bean 名或 `@Qualifier` 在容器里查找 `Executor` / `TaskExecutor`；
2. 未指定限定符时使用 `defaultExecutor`：`AsyncConfigurer#getAsyncExecutor` 提供的执行器（如果有）；
3. 否则调用 `getDefaultExecutor(beanFactory)`：容器中唯一的 `TaskExecutor` Bean，或名为 `taskExecutor` 的 `Executor` Bean；
4. 仍找不到时，`AsyncExecutionInterceptor` 为当前拦截器创建一个本地 `SimpleAsyncTaskExecutor`。

最后一步的源码很直接：

```java
	@Override
	protected @Nullable Executor getDefaultExecutor(@Nullable BeanFactory beanFactory) {
		Executor defaultExecutor = super.getDefaultExecutor(beanFactory);
		return (defaultExecutor != null ? defaultExecutor : new SimpleAsyncTaskExecutor());
	}
```

这意味着：**容器里没有可用线程池时，`@Async` 不会报错，而是每次任务新建线程**——任务量一大就会出现线程数暴涨。生产环境应显式提供 `ThreadPoolTaskExecutor` 或配置 `AsyncConfigurer`。

### EnableAsync and Proxy Mode

`@EnableAsync` 通过 `AsyncConfigurationSelector` 按 `AdviceMode` 导入配置：

- `PROXY`（默认）：导入 `ProxyAsyncConfiguration`，注册 `AsyncAnnotationBeanPostProcessor`，后者为标注 `@Async` 的 Bean 追加 `AsyncAnnotationAdvisor`（内部是 `AsyncExecutionInterceptor`）；
- `ASPECTJ`：导入 AspectJ 模式配置，需要 `spring-aspects` 与编译期 / 加载期织入，不依赖代理，自调用也会被拦截。

`@Async` 注解本身只有 `value` 一个属性，既可用于类（类内所有方法）也可用于方法；方法级限定符优先于类级。`AsyncAnnotationAdvisor` 同时识别 `jakarta.ejb.Asynchronous`（7.x 已从 `javax.ejb` 迁移到 `jakarta.ejb`）。

最常见的失效场景正是代理边界：

- 同类内部 `this.asyncMethod()` 调用：不经过代理；
- `private` / `final` / `static` 方法：CGLIB 无法覆写或代理不生效；
- 调用方拿到的对象不是 Spring 代理（例如自己 `new` 出来的实例）；
- `@Async` 标在 `@EventListener` / `@PostConstruct` 等生命周期方法上语义容易混淆，应拆成独立 Bean 方法或改用监听器异步配置。

### Return Types and Exceptions

`@Async` 方法支持三种返回形态：

```java
@Async
void fireAndForget(Order order) {
    // 调用方立即返回
}

@Async
Future<Order> findOrderAsync(long id) {
    return CompletableFuture.completedFuture(doFind(id));
}

@Async
CompletableFuture<Order> findOrderCompletable(long id) {
    return CompletableFuture.completedFuture(doFind(id));
}
```

- 返回 `void`：异常无法回到调用方；默认由 `SimpleAsyncUncaughtExceptionHandler` 记录日志，可通过 `AsyncConfigurer#getAsyncUncaughtExceptionHandler` 自定义；
- 返回 `Future` / `CompletableFuture`：代理返回的是 Spring 包装后的真实异步 `Future`，业务方法里返回的只是承载结果的“临时句柄”；调用 `Future.get()` 时才会得到结果并重新抛出业务异常（包装在 `ExecutionException` 中）；`AsyncResult` 自 6.0 起已弃用，不再需要用它来包装返回值；
- 不要用 `Future` 接收后立即 `get()`，否则异步退化为同步。

### Async Configurer

推荐通过 `AsyncConfigurer` 统一指定默认执行器与异常处理器：

```java
@Configuration
@EnableAsync
public class AsyncConfig implements AsyncConfigurer {

    @Override
    public Executor getAsyncExecutor() {
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        executor.setCorePoolSize(8);
        executor.setMaxPoolSize(32);
        executor.setQueueCapacity(200);
        executor.setThreadNamePrefix("async-");
        executor.setRejectedExecutionHandler(new ThreadPoolExecutor.CallerRunsPolicy());
        executor.initialize();
        return executor;
    }

    @Override
    public AsyncUncaughtExceptionHandler getAsyncUncaughtExceptionHandler() {
        return (ex, method, params) ->
                log.error("async failed: {}", method, ex);
    }
}
```

`AbstractAsyncConfiguration` 最多允许容器里存在一个 `AsyncConfigurer` Bean，多于一个会在启动时抛 `IllegalStateException`。

### Virtual Threads

Java 21+ 环境下可开启虚拟线程：

```properties
spring.threads.virtual.enabled=true
```

开启后 Boot 会把 `@Async` 执行器、调度器、Web 容器相关执行器切换到虚拟线程实现（如 `SimpleAsyncTaskExecutor` 的虚拟线程模式、`VirtualThreadTaskExecutor`）。虚拟线程让阻塞式 IO 代码在高并发下依然廉价，但要注意：

- `synchronized` 块在部分场景仍可能造成载体线程 pinning，高吞吐临界区优先用 `ReentrantLock` / `Semaphore`；
- 过度使用 `ThreadLocal` 会增加虚拟线程内存占用，可评估 `ScopedValue`；
- 不要用固定大小的平台线程池思维去限流虚拟线程，需要并发上限时用 `@ConcurrencyLimit` 或信号量。

### ConcurrencyLimit

`@ConcurrencyLimit` 位于 `org.springframework.resilience.annotation`，自 7.0 引入，用于限制某个方法的最大并发执行数：默认在达到上限时阻塞后续调用，配置 `policy = REJECT` 时改为拒绝；需要配合 `@EnableResilientMethods` 启用。它与 `@Async` 可以叠加在同一方法上，也可用于同步方法作为信号量式保护，尤其适合在虚拟线程没有池上限的场景做并发约束。相关细节见 [Retry](/docs/CS/Framework/Spring/Retry.md)。

## Schedule

### TaskScheduler

`TaskScheduler` 是 Spring 对定时调度的抽象，核心方法包括 `schedule(Runnable, Trigger)`、`scheduleAtFixedRate`、`scheduleWithFixedDelay` 等，返回 `ScheduledFuture` 以便取消。常用实现：

| 实现 | 说明 |
| :--- | :--- |
| `ThreadPoolTaskScheduler` | 最常用，包装 `ScheduledThreadPoolExecutor`，暴露池大小、线程前缀等属性 |
| `ConcurrentTaskScheduler` | 适配 JDK 的 `ScheduledExecutorService` |
| `SimpleAsyncTaskScheduler` | 每次调度新建线程；启用虚拟线程时 Boot 使用它配合虚拟线程执行器 |

`Trigger` 负责计算下一次执行时间，常见实现有 `CronTrigger`、`PeriodicTrigger`（固定频率 / 固定延迟）、`CompositeTrigger`、`CronExpression` 等。

### Scheduled Semantics

`@Scheduled` 的属性语义：

| 属性 | 含义 |
| :--- | :--- |
| `cron` | 6 段 cron 表达式（秒、分、时、日、月、周），支持宏如 `@daily` |
| `fixedRate` | 按固定频率触发，既可按毫秒数也可按 `Duration` 字符串（如 `PT5S`） |
| `fixedDelay` | 上一次执行**完成后**再等待指定间隔，也可用 `fixedDelayString` 写占位符或时长字符串 |
| `initialDelay` | 首次执行前的延迟 |
| `zone` | cron 表达式使用的时区，默认 JVM 默认时区 |
| `timeUnit` | fixedRate / fixedDelay / initialDelay 的时间单位，默认毫秒 |

```java
@Scheduled(cron = "0 */5 * * * *", zone = "Asia/Shanghai")
public void scanTimeoutOrders() {
    // 每 5 分钟执行一次
}

@Scheduled(fixedDelay = 10_000)
public void pollQueue() {
    // 上一次结束后 10 秒再执行
}
```

语义差异：`fixedRate` 按计划时间触发，上一次执行超时会导致后续触发排队或并发（取决于调度器线程数）；`fixedDelay` 永远在上一次完成之后计时。默认调度执行异常只记录日志，不会自动重试，也不影响下次触发。

### EnableScheduling and Post Processor

`@EnableScheduling` 导入 `SchedulingConfiguration`，注册 `ScheduledAnnotationBeanPostProcessor`。它在 Bean 初始化后扫描 `@Scheduled` / `@Schedules` 方法，解析为 `ScheduledTask` 注册到 `TaskScheduler`；同时实现 `SchedulingConfigurer`、`AsyncConfigurer` 回调与容器生命周期接口，在 `afterPropertiesSet` 时确定调度器、在上下文关闭时取消任务。

自定义调度器有两种方式：

```java
@Configuration
@EnableScheduling
public class SchedulingConfig implements SchedulingConfigurer {

    @Override
    public void configureTasks(ScheduledTaskRegistrar registrar) {
        ThreadPoolTaskScheduler scheduler = new ThreadPoolTaskScheduler();
        scheduler.setPoolSize(4);
        scheduler.setThreadNamePrefix("sched-");
        scheduler.initialize();
        registrar.setTaskScheduler(scheduler);
    }
}
```

或者直接提供唯一的 `TaskScheduler` Bean（`@Bean` 声明），`ScheduledAnnotationBeanPostProcessor` 会自动使用它。注意：如果容器里没有任何 `TaskScheduler`，默认的 `ScheduledExecutorFactoryBean` 使用**单线程**调度器，多个定时任务会串行执行，一个任务阻塞会拖慢全部任务。

### Scheduler Defaults

Boot 4.0.6 的 `TaskSchedulingProperties` 默认值：

- `spring.task.scheduling.pool.size = 1`：调度线程池只有一个线程；启用了虚拟线程时该配置不生效（每个任务跑在虚拟线程上）；
- `spring.task.scheduling.thread-name-prefix = scheduling-`；
- `spring.task.scheduling.simple.concurrency-limit = -1`：使用 `SimpleAsyncTaskScheduler` 时的并发上限。

Boot 的 `TaskSchedulingAutoConfiguration` 会自动配置 `ThreadPoolTaskScheduler`（未启用虚拟线程时）或 `SimpleAsyncTaskScheduler`（启用虚拟线程时），并支持 `spring.task.scheduling.shutdown.*` 控制关闭时的等待与超时。

## Quartz Integration

当需要持久化调度、集群防重、错过触发的补偿（misfire）与失败恢复时，单机 `@Scheduled` 不够用，应使用 Quartz：

- `Job`：业务逻辑实现 `org.quartz.Job`，通过 `JobExecutionContext` 读取参数；
- `JobDetail` + `Trigger`：注册任务与触发规则，`CronTrigger` 支持 cron 与 misfire 策略；
- `JobStore`：内存 `RAMJobStore` 或集群数据库 `JobStoreTX`；集群模式用数据库行锁保证同一任务只被一个节点触发；
- Spring Boot 提供 `spring-boot-starter-quartz` 与 `spring.quartz.*` 配置，自动注入 `SchedulerFactoryBean`、`JobFactory`（支持 Job 依赖注入）并默认使用内存 JobStore；集群与持久化需切换 `spring.quartz.job-store-type=jdbc` 并初始化 Quartz 表。

Quartz 的触发线程来自 Quartz 自己的线程池，但 Job 内调用 `@Async` 方法仍需经过 Spring 代理才会切到异步执行器。

## Tuning

### Thread Pool

- 先明确任务类型：CPU 密集核心线程数接近核数；IO 密集可适当放大并配合队列与超时；
- 给 `ThreadPoolTaskExecutor` 设置有界 `queueCapacity` 与明确的拒绝策略（`AbortPolicy` / `CallerRunsPolicy`），不要依赖默认的无限队列；
- 线程命名加业务前缀（`threadNamePrefix`），便于日志与线程转储排查；
- 配置 `setWaitForTasksToCompleteOnShutdown(true)` 与 `setAwaitTerminationSeconds(...)` 让停机时优雅收尾，避免任务被硬中断；
- 监控活跃线程数、队列长度、拒绝次数与任务耗时，出现堆积时先看队列容量而不是盲调线程数。

### Async Invalidity

| 现象 | 原因 | 处理 |
| :--- | :--- | :--- |
| `@Async` 方法同步执行 | 同类自调用、`private` / `final` / `static` 方法、对象非代理 | 拆到另一 Bean；通过注入的代理调用；用 `aspectj` 模式 |
| 线程数暴涨 / OOM | 容器里没有可用执行器，回退到 `SimpleAsyncTaskExecutor` 每任务新建线程；或默认队列无界 | 显式定义带容量与拒绝策略的 `ThreadPoolTaskExecutor`，检查是否有第三方 `TaskExecutor` 被误用 |
| 异步异常丢失 | 返回 `void`，未配置 `AsyncUncaughtExceptionHandler` | 自定义异常处理器或改返回 `CompletableFuture` |
| 定时任务互相阻塞 | Boot 默认调度池 `pool.size=1` | 调大 `spring.task.scheduling.pool.size` 或自定义 `TaskScheduler` |
| 定时任务重复执行 | 多实例部署，每个实例都触发 `@Scheduled` | 使用 Quartz 集群、ShedLock 或分布式调度平台 |
| `@Transactional` 与 `@Async` 同时标在方法上不生效 | 两者代理顺序导致事务不在异步线程内开启 | 把事务方法拆到独立 Bean，由异步方法调用它 |

## Links

- [Spring](/docs/CS/Framework/Spring/Spring.md)
- [Spring Boot](/docs/CS/Framework/Spring_Boot/Spring_Boot.md)
- [Retry](/docs/CS/Framework/Spring/Retry.md)
- [Transaction](/docs/CS/Framework/Spring/Transaction.md)
- [AOP](/docs/CS/Framework/Spring/AOP.md)

## References

1. [Spring Framework Reference - Task Execution and Scheduling](https://docs.spring.io/spring-framework/reference/integration/scheduling.html)
2. [Spring Framework Javadoc - Async](https://docs.spring.io/spring-framework/docs/7.1.x/javadoc-api/org/springframework/scheduling/annotation/Async.html)
3. [Spring Framework Javadoc - TaskScheduler](https://docs.spring.io/spring-framework/docs/7.1.x/javadoc-api/org/springframework/scheduling/TaskScheduler.html)
4. [Spring Boot Reference - Task Execution and Scheduling](https://docs.spring.io/spring-boot/reference/features/task-execution-and-scheduling.html)
5. [Quartz Scheduler Documentation](https://www.quartz-scheduler.org/documentation/)
