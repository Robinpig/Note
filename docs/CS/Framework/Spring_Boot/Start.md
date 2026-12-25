## Introduction

`SpringApplication` 是 Spring Boot 的启动入口：它把“创建一个 Spring 容器”拆成**推断应用类型、准备 Environment、创建 ApplicationContext、refresh、回调 Runner** 这几个阶段，并在每个阶段发布事件。理解这条主线，才能定位“配置没加载”“Bean 没创建”“启动卡住”“启动失败但看不到原因”等问题。

> **源码基线：`spring-boot` 4.2.1 官方源码。** 正文片段均取自该版本，不引用源码行号；为便于阅读，代码块省略了 Javadoc 注释，方法体保持原样。Boot 当前生态基线为 4.2.1（基于 Framework 7.1.1），启动流程中的扩展点与服务端行为以本页为准。

本页只讲 **Boot 自己的启动编排**；容器内部的 `refresh()`、Bean 生命周期和自动配置筛选见 [IoC](/docs/CS/Framework/Spring/IoC.md)、[Spring Boot 枢纽页](/docs/CS/Framework/Spring_Boot/Spring_Boot.md)。

## Startup Mental Model

启动过程可以先用一句话概括：**构造 `SpringApplication` 时只收集扩展点和推断环境，调用 `run()` 才创建并刷新容器。** 因此：

- 在 `new SpringApplication(...)` 之后、`run()` 之前，可以通过 setter 改 Web 类型、监听器、Initializer、`ApplicationStartup` 等；一旦进入 `run()`，这些配置会被绑定进 `SpringApplication` 自身的属性。
- `ApplicationContextInitializer` 与 `ApplicationListener` 来自 `spring.factories`；`BootstrapRegistryInitializer` 也走同一套加载机制。自动配置类不在 `spring.factories`，而在 `AutoConfiguration.imports`，见 [SPI](/docs/CS/Framework/Spring/SPI.md)。
- `refreshContext()` 之前发布的事件由 `SpringApplicationRunListener` 自己持有的事件广播器发出；之后才交给 `ApplicationContext` 发布。这个切换点决定了“在哪个事件里能拿到什么”。

<div style="text-align: center;">

![Spring Boot 4.2.1 启动主流程](img/boot-startup-flow.svg)

</div>

<p style="text-align: center;">图 1. Spring Boot 4.2.1 启动主流程：构造阶段收集元数据，run 阶段依次完成环境准备、上下文创建与刷新、Runner 回调与 ready 事件，异常统一进入 handleRunFailure。</p>

## Constructor Phase

最常见的入口是静态方法 `SpringApplication.run(Class, String...)`，它只是 `new SpringApplication(primarySources).run(args)` 的语法糖：

```java
public static ConfigurableApplicationContext run(Class<?> primarySource, String... args) {
    return run(new Class<?>[] { primarySource }, args);
}

public static ConfigurableApplicationContext run(Class<?>[] primarySources, String[] args) {
    return new SpringApplication(primarySources).run(args);
}
```

构造器在 4.2.1 中做了四件事：

```java
public SpringApplication(@Nullable ResourceLoader resourceLoader, Class<?>... primarySources) {
    this.resourceLoader = resourceLoader;
    Assert.notNull(primarySources, "'primarySources' must not be null");
    this.primarySources = new LinkedHashSet<>(Arrays.asList(primarySources));
    this.properties.setWebApplicationType(WebApplicationType.deduce());
    this.bootstrapRegistryInitializers = new ArrayList<>(
            getSpringFactoriesInstances(BootstrapRegistryInitializer.class));
    setInitializers((Collection) getSpringFactoriesInstances(ApplicationContextInitializer.class));
    setListeners((Collection) getSpringFactoriesInstances(ApplicationListener.class));
    this.mainApplicationClass = deduceMainApplicationClass();
}
```

几个容易忽略的变化：

- **Web 类型放在 `ApplicationProperties` 里**：4.x 不再直接写 `this.webApplicationType`，而是写 `this.properties`，所以 `spring.main.web-application-type` 这类配置能与构造器推断结果统一绑定。
- **`WebApplicationType.deduce()` 走 `Deducer` SPI**：4.0.1 起先通过 `SpringFactoriesLoader` 加载 `WebApplicationType.Deducer`（WebFlux 等模块据此声明 REACTIVE），如果没有 Deducer 命中，再检查 Servlet 与 `ConfigurableWebApplicationContext` 是否同时在 classpath，最后才落到 NONE。旧代码里手调 `deduceFromClasspath()` 的写法在 4.x 已不适用。
- **`deduceMainApplicationClass()` 用 `StackWalker`**：从调用栈里找方法名为 `main` 的栈帧，比旧版构造异常取栈更直接；找不到时返回 null，不阻止启动。
- **`primarySources` 用 `LinkedHashSet`**：重复传入同一个配置类会被去重，顺序影响 BeanDefinition 加载顺序。

### ApplicationContextFactory

容器不是 `new` 出来的，而是通过 `ApplicationContextFactory` 创建。`DefaultApplicationContextFactory` 自身负责兜底：NONE 时返回 `AnnotationConfigApplicationContext`（AOT 模式返回 `GenericApplicationContext`），Servlet / Reactive 则由各自模块通过 `spring.factories` 注册的 `ApplicationContextFactory` 提供。调用 `run()` 时还会把 `applicationStartup` 设置到上下文上：

```java
context = createApplicationContext();
context.setApplicationStartup(this.applicationStartup);
```

需要自定义容器时，注册自己的 `ApplicationContextFactory`，而不是在 `main` 里手动 `new` 一个上下文再绕过 `SpringApplication`。

## Run Phase

`run()` 的骨架如下（4.2.1 原文）：

```java
public ConfigurableApplicationContext run(String... args) {
    Startup startup = Startup.create();
    if (this.properties.isRegisterShutdownHook()) {
        SpringApplication.shutdownHook.enableShutdownHookAddition();
    }
    DefaultBootstrapContext bootstrapContext = createBootstrapContext();
    ConfigurableApplicationContext context = null;
    configureHeadlessProperty();
    SpringApplicationRunListeners listeners = getRunListeners(args);
    listeners.starting(bootstrapContext, this.mainApplicationClass);
    try {
        ApplicationArguments applicationArguments = new DefaultApplicationArguments(args);
        ConfigurableEnvironment environment = prepareEnvironment(listeners, bootstrapContext, applicationArguments);
        Banner printedBanner = printBanner(environment);
        context = createApplicationContext();
        context.setApplicationStartup(this.applicationStartup);
        prepareContext(bootstrapContext, context, environment, listeners, applicationArguments, printedBanner);
        refreshContext(context);
        afterRefresh(context, applicationArguments);
        Duration timeTakenToStarted = startup.started();
        if (this.properties.isLogStartupInfo()) {
            new StartupInfoLogger(this.mainApplicationClass, environment).logStarted(getApplicationLog(), startup);
        }
        listeners.started(context, timeTakenToStarted);
        callRunners(context, applicationArguments);
    }
    catch (Throwable ex) {
        throw handleRunFailure(context, ex, listeners);
    }
    try {
        listeners.ready(context, startup.ready());
    }
    catch (Throwable ex) {
        throw handleRunFailure(context, ex, null);
    }
    return context;
}
```

按执行顺序拆开：

1. **启动计时与关闭钩子**：`Startup.create()` 记录各阶段耗时；`registerShutdownHook` 默认 true，先把 `SpringApplicationShutdownHook` 的注册开关打开，等上下文创建后在 `refreshContext()` 里真正注册。`keep-alive` 默认 false，非 Web 应用启动完若没有非守护线程会直接退出；需要常驻时设 `spring.main.keep-alive=true`。
2. **BootstrapContext**：`createBootstrapContext()` 依次调用 `BootstrapRegistryInitializer`。它用于在 Environment 和 ApplicationContext 还没准备好时，让启动期组件（例如配置导入、连接详情）共享临时对象；`prepareContext()` 里的 `bootstrapContext.close(context)` 会在初始化器执行后关闭它。
3. **RunListeners**：`getRunListeners(args)` 通过 `spring.factories` 加载 `SpringApplicationRunListener`，默认实现是 `EventPublishingRunListener`。`listeners.starting(...)` 发出 `ApplicationStartingEvent`，此时还没有 Environment，也还没有 Bean。
4. **prepareEnvironment**：创建 Environment、加载配置、附加 `ConfigurationPropertySources`，然后调用 `listeners.environmentPrepared(...)` 发 `ApplicationEnvironmentPreparedEvent`；之后把 `spring.main.*` 绑定到 `SpringApplication` 属性，并按 Web 类型必要时转换 Environment 实现。
5. **createApplicationContext**：根据 `WebApplicationType` 创建容器，设置 `ApplicationStartup`。
6. **prepareContext**：设置 Environment、执行 `postProcessApplicationContext`、应用 `ApplicationContextInitializer`、发布 `ApplicationContextInitializedEvent`、关闭 BootstrapContext、注册 `springApplicationArguments` 与 `springBootBanner` 单例、按需加入懒加载与 `KeepAlive` 监听器、加载 sources，最后发布 `ApplicationPreparedEvent`。注意 Boot 4 在加载 sources 前会先判断 `AotDetector.useGeneratedArtifacts()`：AOT 模式不再重新加载主配置类，而是要求存在生成的 `__ApplicationContextInitializer`。
7. **refreshContext**：先注册 shutdown hook，再调用 `refresh(context)`。这一步进入 Framework 的 `AbstractApplicationContext.refresh()`，完成 BeanFactoryPostProcessor、BeanPostProcessor、单例实例化、内嵌 Web 服务器启动。Boot 的业务 Bean 绝大多数在这里创建。
8. **afterRefresh 与 started**：`afterRefresh` 默认空实现；随后记录启动耗时，`listeners.started(...)` 发 `ApplicationStartedEvent` 并发布 `LivenessState.CORRECT`。此时容器已刷新，但 `Runner` 还没执行。
9. **callRunners**：查找所有 `Runner`（`ApplicationRunner` 与 `CommandLineRunner` 的共同父接口），按 `OrderComparator` 排序后依次调用；`ApplicationRunner` 收到 `ApplicationArguments`，`CommandLineRunner` 收到原始 `String[]`。Runner 里抛异常会直接让启动失败。
10. **ready**：`listeners.ready(...)` 发 `ApplicationReadyEvent` 并发布 `ReadinessState.ACCEPTING_TRAFFIC`。只有走到这里，应用才算“可以接流量”。

## Event Timeline and Context Ownership

启动事件分两段发布：

<div style="text-align: center;">

![Spring Boot 4.2.1 启动事件时间线](img/boot-startup-events.svg)

</div>

<p style="text-align: center;">图 2. Spring Boot 4.2.1 启动事件时间线：refresh 之前由 EventPublishingRunListener 的内部 multicaster 发布，refresh 之后由 ApplicationContext 发布，并同步更新 Liveness 与 Readiness 状态。</p>

- **refresh 之前**：`ApplicationStartingEvent`、`ApplicationEnvironmentPreparedEvent`、`ApplicationContextInitializedEvent`、`ApplicationPreparedEvent` 都是由 `EventPublishingRunListener` 内部持有的 `SimpleApplicationEventMulticaster` 广播的。此时上下文尚未 refresh，`@Bean` 还没实例化，所以监听器通常从事件里取 `SpringApplication`、`Environment` 或 `ConfigurableApplicationContext` 使用。
- **refresh 之后**：`ApplicationStartedEvent`、`ApplicationReadyEvent` 直接通过 `context.publishEvent(...)` 发布，走的是容器自己的事件机制；`ApplicationFailedEvent` 在上下文活跃时也走容器发布，否则退回内部 multicaster 调用已注册的监听器。
- **事件顺序**：`started` 在 `callRunners` 之前，`ready` 在 `callRunners` 之后。耗时统计、预热、Runner 初始化应放在 `ApplicationReadyEvent` 或 `ApplicationRunner`，不要在 `started` 里做依赖 Runner 结果的逻辑。
- **可用性状态**：`started` 同时发布 `LivenessState.CORRECT`，`ready` 同时发布 `ReadinessState.ACCEPTING_TRAFFIC`。Kubernetes 的 liveness / readiness 探针就读取这两个状态；`ApplicationReadyEvent` 还没发就收到流量，通常是 readiness 配置或探针阈值问题，见 [actuator](/docs/CS/Framework/Spring_Boot/actuator.md)。

## Failure Handling and Exit Codes

`run()` 的两段 `try/catch` 都调用 `handleRunFailure`：

- 发布 `ApplicationFailedEvent`；
- 通过 `SpringBootExceptionReporter`（底层是 `FailureAnalyzer`）生成可读的失败报告，例如端口占用、Bean 冲突、配置绑定失败；
- 收集 `ExitCodeGenerator` 计算退出码；
- 关闭上下文并从 shutdown hook 注销失败上下文。

命令行启动失败时，Spring Boot 会把退出码交给 `SpringApplication.exit(context, ...)` 或进程返回值；如果自定义 `ExitCodeGenerator` 返回非零，脚本和容器编排才能感知失败。启动日志被关闭（`spring.main.log-startup-info=false`）时，失败报告仍由 `reportFailure` 输出，不要用“没日志”判断启动没执行。

## Common Pitfalls

1. **在构造器里写业务初始化**：`new SpringApplication(...)` 时 Environment 和 BeanFactory 都还没准备好，拿不到配置属性或 Bean；放到 `ApplicationRunner` 或 `ApplicationReadyEvent` 监听器里。
2. **在 `ApplicationEnvironmentPreparedEvent` 监听器里注入 Bean**：此时上下文还没创建，监听器通常是通过 `spring.factories` 注册的，不能依赖 `@Autowired`。
3. **Runner 抛异常误以为应用还活着**：Runner 在 `started` 之后、`ready` 之前执行，异常会让启动失败并关闭上下文，但日志里已经出现过 “Started ...” 字样，容易误判。
4. **`@Async` / 线程池任务抢在 Runner 前执行**：`ApplicationStartedEvent` 后容器已刷新，异步任务可能已经开始；依赖 Runner 初始化数据的任务要等 `ApplicationReadyEvent` 或显式顺序控制。
5. **以为 `spring.factories` 还能注册自动配置**：Boot 3 起自动配置走 `AutoConfiguration.imports`，`spring.factories` 只保留扩展点；Boot 4 模块化后自动配置类名和包名也变了。
6. **替换了 `ApplicationContextFactory` 却没提供对应 Environment**：`getEnvironmentType` 返回 null 会回退默认实现，可能导致 Servlet 环境与容器不匹配；自定义工厂要实现完整的三个方法。

## Links

- [Spring Boot 枢纽页](/docs/CS/Framework/Spring_Boot/Spring_Boot.md)
- [Spring Boot Test](/docs/CS/Framework/Spring_Boot/Test.md)
- [Spring Boot Actuator](/docs/CS/Framework/Spring_Boot/actuator.md)
- [Spring IoC](/docs/CS/Framework/Spring/IoC.md)
- [Spring SPI](/docs/CS/Framework/Spring/SPI.md)
- [Spring Boot 外部化配置](/docs/CS/Framework/Spring_Boot/Spring_Boot.md?id=externalized-configuration)

## References

1. [Spring Boot Reference：SpringApplication](https://docs.spring.io/spring-boot/reference/features/spring-application.html)
2. [Spring Boot Reference：Application Events and Listeners](https://docs.spring.io/spring-boot/reference/features/spring-application.html#features.spring-application.application-events-and-listeners)
3. [Spring Boot API：SpringApplication](https://docs.spring.io/spring-boot/api/java/org/springframework/boot/SpringApplication.html)