## Introduction

“Reactive”在 Spring 语境里其实有两层容易混淆的含义，需要先分开：

> [!NOTE]
> **版本基线：Spring Framework 7.1.1 / Boot 4.2.1 / Reactor 3.9.1**（2026-12-25 按 `spring-webflux` 7.1.1 POM 与 Reactor Core 3.9.1 源码核对）。本页按 7.x 响应式栈现状整理。


- **响应式系统（Reactive Systems）**：一种架构风格与设计理念，由 [The Reactive Manifesto](https://www.reactivemanifesto.org/) 定义，描述的是**整个分布式系统**应具备的特质。
- **响应式编程（Reactive Programming）**：一种基于**异步数据流 + 非阻塞 + 声明式组合**的编程范式，是构建响应式系统的一种实现手段，Spring 中对应 Reactor + WebFlux。

前者是“系统长什么样”，后者是“代码怎么写”。一个系统可以用阻塞式技术栈实现，却在架构层面满足响应式特质；反之，用了 WebFlux 也不自动等于整个系统就是响应式系统。

<div style="text-align: center;">

![Spring Reactive 端到端链路与选型](img/reactive-stack.svg)

</div>

<p style="text-align: center;">图 1. Spring Reactive 端到端链路与选型：上方是 Reactive Manifesto 四个特质与 Reactive Streams 背压接口，中部是 MVC + 虚拟线程与 WebFlux 的选型对比，下方是 WebFlux → WebClient / R2DBC 的非阻塞链路与 Reactor Context。</p>

## Reactive Manifesto

*Systems built as Reactive Systems are more flexible, loosely-coupled and scalable.
This makes them easier to develop and amenable to change.
They are significantly more tolerant of failure and when failure does occur they meet it with elegance rather than disaster.
Reactive Systems are highly responsive, giving users effective interactive feedback.*

Reactive Systems are:

1. **Responsive（即时响应）**：系统及时响应请求，响应性是可用性与实用性的基石。
2. **Resilient（弹性容错/韧性）**：出现故障仍保持响应，靠复制、隔离、委派和失败 containment 实现，失败被限制在组件内而不拖垮全局。
3. **Elastic（伸缩性/弹性扩展）**：负载变化时通过增删资源保持响应，无竞争点与中心化瓶颈，允许分片与复制。
4. **Message Driven（消息驱动）**：组件间通过异步消息传递交互，从而获得松耦合、隔离、位置透明与背压（back-pressure）。

四个特质的关系：message driven 是手段，它支撑了 resilient 与 elastic，最终共同保证 responsive。

## Reactive Streams

响应式编程落到 JVM 上的底层规范是 [Reactive Streams](https://www.reactive-streams.org/)，它只定义了四个核心接口：`Publisher`、`Subscriber`、`Subscription`、`Processor`。
其最重要的贡献是把**异步非阻塞**与**背压**标准化：`Subscriber` 通过 `subscription.request(n)` 向上游声明自己还能处理多少数据，从而避免快速生产者压垮慢消费者（这正是消息驱动系统里背压的代码级体现）。

JDK 9 把该规范收进 `java.util.concurrent.Flow`。Spring 选择的实现库是 **Project Reactor**，提供两个核心发布者：

- `Mono<T>`：0 或 1 个元素的异步序列（对应“一个结果”，如返回单个对象）。
- `Flux<T>`：0..N 个元素的异步序列（对应“一串结果/流”）。

操作符（`map` / `flatMap` / `filter` / `merge` / `zip` / `onErrorResume` / `retryBackoff` 等）以声明式方式组合数据流水线，只有在订阅（subscribe）时才真正触发执行。Reactor 细节见 [Reactor](/docs/CS/Framework/reactor/Reactor.md)，线程调度见 [Reactor Scheduler](/docs/CS/Framework/reactor/Scheduler.md)。

## Mono, Flux and Subscription

`Mono<T>` 与 `Flux<T>` 都是 **cold publisher（冷发布者）** 的默认形态：组装操作符时只是搭好一条流水线，真正的执行要等到 `subscribe()` 才发生。同一个 `Mono` 被订阅两次，两次都会重新执行源头的逻辑。

```java
Mono<User> lazy = Mono.fromCallable(() -> userRepository.load(id)); // 订阅时才查库
Mono<User> eager = Mono.just(userRepository.load(id));             // 组装时就已求值
Mono<User> perSubscriber = Mono.defer(() -> Mono.just(loadForCurrentRequest()));
```

- `Mono.just(value)` 的 `value` 在**组装阶段**就求值，且响应式序列不允许 `null`；要表示“没有结果”，用 `Mono.empty()` 或 `Mono.justOrEmpty(value)`，而不是把 `null` 塞进去；
- `Mono.fromSupplier(...)` 与 `Mono.defer(...)` 把计算推迟到**每次订阅**，适合需要“每个订阅者拿到自己的一份数据”的场景；`defer` 还能让下游操作符按订阅时的状态选择不同的发布者；
- 区分 cold 与 hot：`Sinks.many().multicast()`、`publish()` / `share()` 会把多个订阅者接到同一条上游上，晚到的订阅者可能错过之前的元素；需要回放时用 `replay()` / `Sinks.many().replay()`，同时要评估缓存上限；
- 订阅会返回 `Disposable`，`dispose()` 会向上游传播取消信号；`doFinally` 无论完成、出错还是取消都会执行，适合释放资源，但不要在里面写依赖正常返回值的业务逻辑。

## Operators

操作符是声明式组合的单元，选型时先看三件事：是否改变元素数量、是否切换线程、是否保持顺序。

| 操作符 | 语义 | 典型用途 |
| :--- | :--- | :--- |
| `map` | 同步 1:1 转换 | 纯计算、字段映射 |
| `flatMap` | 把每个元素映射成新的 `Publisher` 后合并，结果**不保证顺序** | 并行调用下游、并发聚合 |
| `concatMap` | 映射后按**源元素顺序**串行订阅 | 需要严格顺序的写入、分页拉取 |
| `merge` / `zip` | 合并多个流 / 按元素位置配对 | 并行请求后汇总 |
| `switchIfEmpty` / `defaultIfEmpty` | 空序列时切到备用流 / 给默认值 | 缓存未命中回源、兜底值 |
| `onErrorResume` / `onErrorReturn` | 异常时降级到备用流 / 固定值 | 容错与降级 |
| `timeout` / `retryWhen` | 超时或按条件重试 | 下游保护（重试要有上限与退避） |

`flatMap` 的无参重载默认 `concurrency = Queues.SMALL_BUFFER_SIZE`（Reactor 3.9.1 默认 256，可用 `reactor.bufferSize.small` 调整），每个内部流的预取量默认是 `Queues.XS_BUFFER_SIZE`（默认 32，可用 `reactor.bufferSize.x` 调整）；带 `concurrency` 参数的重载仍使用 32 的预取量：

```java
Flux<Result> results = ids.flatMap(id -> client.fetch(id), 16); // concurrency = 16
```

`flatMap` 的并发越大，占用的上游请求与内存越多；需要顺序时用 `concatMap`，但要接受它的串行吞吐。`doOnNext` / `doOnError` / `doFinally` 只做旁路观测（日志、指标），不要用它们替代真正的转换或错误处理。

## Backpressure

背压是响应式区别于普通异步回调的关键。Reactive Streams 的 `Subscriber` 不直接拉取元素，而是通过 `Subscription.request(n)` 向上游声明“我还能处理 n 个”；`Publisher` 只能在需求额度内调用 `onNext`。这意味着背压不是“队列调大一点”，而是**需求驱动的流控协议**。

Reactor 的操作符会在内部向上游传递 `request`，但不同位置的处理方式不同：

| 位置 / 操作符 | 行为 | 注意事项 |
| :--- | :--- | :--- |
| `Flux.create(...)` | 上游是手动发射的 `FluxSink`，用 `OverflowStrategy` 决定下游未请求时怎么办 | 默认 `BUFFER`，无界缓冲有 OOM 风险 |
| `onBackpressureBuffer` / `Drop` / `Latest` / `Error` | 当下游暂时跟不上时，对上游推送来的元素排队 / 丢弃 / 只留最新 / 报错 | `onBackpressureBuffer` 不是“更安全”，要配合容量上限或 `onBackpressureBuffer(maxSize)` |
| `limitRate(n)` | 按批向上游请求，默认把请求拆成 `n` 大小的批次 | 避免一次 `request(Long.MAX_VALUE)` 压垮上游 |
| `flatMap(..., concurrency, prefetch)` / `publishOn(..., prefetch)` | 用有界队列缓冲并控制并发，队列满时向上游施加背压 | 预取量太小会增加往返，太大则占用内存 |

`Flux.create` 的 `OverflowStrategy`（`FluxSink.OverflowStrategy`）是 `IGNORE`、`ERROR`、`DROP`、`LATEST`、`BUFFER` 五种；只有在有真实下游需求时，`request(n)` 才会把需求传回 `FluxSink`。如果生产端无视 `requestedFromDownstream()` 持续 `next()`，再大的缓冲也只是把问题推迟到 OOM。

在非阻塞 Web 场景里，背压能沿“HTTP 响应 → 业务流 → 数据库驱动”整条链路传导，例如 R2DBC 读取速度会被客户端写入速度限制，避免把整个结果集一次性载入内存。需要注意：**只要链路上有一处 `onBackpressureBuffer()` 无界缓冲，端到端背压就在这里断掉了**；跨进程边界（HTTP 请求、消息队列）时，背压也不会自动跨网络传递，要在协议层做流控或限速。

## Schedulers

Reactor 的线程由 `Scheduler` 抽象提供，常见实现及 3.9.1 的默认值：

| Scheduler | 线程模型 | 适用场景 |
| :--- | :--- | :--- |
| `Schedulers.immediate()` | 当前线程直接执行 | 测试或明确不想切换线程 |
| `Schedulers.single()` | 单个可复用线程 | 需要串行的低并发任务 |
| `Schedulers.parallel()` | 固定线程池，默认大小 `DEFAULT_POOL_SIZE = CPU 核数`（可用 `reactor.schedulers.defaultPoolSize` 覆盖） | CPU 密集型计算 |
| `Schedulers.boundedElastic()` | 动态创建但有上限的线程池：最大线程数默认 **10 × CPU 核数**（`reactor.schedulers.defaultBoundedElasticSize`），每个底层线程的待执行队列默认 **100,000**（`reactor.schedulers.defaultBoundedElasticQueueSize`），空闲线程 60 秒回收 | 阻塞 IO、JDBC、文件读写 |
| `Schedulers.fromExecutor(executor)` / `newBoundedElastic(...)` | 使用自定义 `Executor` 或显式指定上限 | 需要与现有线程池整合或隔离不同依赖 |

Reactor 3.9.1 的 `boundedElastic` 在 JDK 21+ 上还有一个可选实现：设置系统属性 `reactor.schedulers.defaultBoundedElasticOnVirtualThreads=true` 后，全局 `boundedElastic` 会用虚拟线程执行提交的任务（默认 `false`）；此时仍需关注上面的线程上限与每线程队列上限。

### publishOn vs subscribeOn

这两个操作符改变的是流水线不同位置的执行线程，语义不能互换：

- **`publishOn(scheduler)`**：影响链上位于它**之后**（下游）的操作符，直到遇到下一个 `publishOn`；上游仍然在原线程上生产。适合“上游产生快、下游处理慢”的场景，并通过预取队列施加背压。
- **`subscribeOn(scheduler)`**：影响**订阅动作**以及从源头开始到下一个 `publishOn` 之前的上游信号执行线程；它通常放在接近源头的位置。对 `Mono.fromCallable(...)` 这类阻塞源，`subscribeOn(boundedElastic())` 才会让阻塞调用真正离开事件循环线程。

```java
Mono<Order> order = Mono.fromCallable(() -> jdbcTemplate.queryForObject(SQL, rowMapper, id))
        .subscribeOn(Schedulers.boundedElastic())   // 阻塞查库离开事件循环
        .map(this::enrich)                          // 仍在上游调度线程
        .publishOn(Schedulers.parallel())           // 之后的 map 切到 parallel
        .map(this::serialize);                      // CPU 计算
```

注意：`subscribeOn` 只改变订阅与上游信号所在的线程，不会把已经切换到 `publishOn` 之后的下游再切回去；在 `flatMap` 里内部流的调度由内部 `Publisher` 自己决定。Reactor 代码在返回发布者之前就应完成调度配置，而不是在回调里临时切换。

### ThreadLocal Bridging

Reactor 的链路可能跨多个线程，`ThreadLocal`（例如 MDC、事务上下文、Security 上下文）不会自动跨线程传播。Reactor 3.9.1 提供 `Hooks.enableAutomaticContextPropagation()`：开启后，在上下文传播库（如 Micrometer Context Propagation）配合下，将 `Context` 中的值自动恢复到操作符执行线程的 `ThreadLocal`，并在离开时清理；它解决的是“已有 ThreadLocal 组件在响应式链上读不到值”的问题，应用代码仍应优先显式使用 `Context`。开启前要确认项目里确实有上下文传播桥接依赖，否则不要把它当成万能的线程本地传递方案。

## Spring WebFlux

Spring 5 引入 [Spring WebFlux](/docs/CS/Framework/Spring/webflux.md)，与基于 Servlet 阻塞模型的 [Spring MVC](/docs/CS/Framework/Spring/MVC.md) 并列（当前基线为 Framework 7 / Boot 4）：

> [!TIP]
> 到 Framework 7 / Boot 4，这个选型多了一个变量：JDK 21+ 的**虚拟线程**让阻塞式 MVC 在高并发下的线程成本大幅下降，`spring.threads.virtual.enabled=true` 即可开启。WebFlux 的价值因此回到它真正擅长的场景——流式响应、背压、大量并发下游调用，而不是"并发高就必须上响应式"。

| 维度 | Spring MVC | Spring WebFlux |
| ---- | ---- | ---- |
| 编程模型 | 同步阻塞，一请求一线程 | 异步非阻塞，少量事件循环线程扛大量连接 |
| 容器 | Servlet 容器（[Tomcat](/docs/CS/Framework/Tomcat/Tomcat.md)） | Netty / Servlet 3.1+ 异步容器 / [Undertow](/docs/CS/Framework/Undertow/Undertow.md) |
| 返回类型 | 对象 / `ResponseEntity` | `Mono` / `Flux` |
| 适配场景 | 传统 CRUD、阻塞 JDBC | 高并发连接、流式、需端到端非阻塞（WebClient + R2DBC） |
| 背压 | 无 | 端到端 |

关键约束：**响应式收益要求整条链路非阻塞**。如果在 WebFlux 的 handler 里调用阻塞的 JDBC 或 `Thread.sleep`，会卡住极少数事件循环线程，反而比 MVC 更差。因此数据访问要配 R2DBC / 响应式 NoSQL 驱动（见 [Spring Data](/docs/CS/Framework/Spring/Data.md)），出站调用用 `WebClient` 而非 `RestTemplate`。

并非所有应用都该上响应式：在典型阻塞型业务（大量同步 ORM 访问）下，MVC + 虚拟线程往往更简单且吞吐足够；WebFlux 的价值集中在超高并发连接数、流式推送与 IO 密集的网关/聚合层。

## Reactive Adoption in Spring

Reactive 在 Spring 全家桶里是一整条技术栈，而非只有 WebFlux：

- **WebClient**：响应式 HTTP 客户端，替代命令式 `RestTemplate`（`RestTemplate` 在 Framework 7.1 已弃用、8.0 移除，新代码统一用 `WebClient` 或同步友好的 `RestClient`）。支持响应式背压、流式请求/响应、过滤器链与 Boot 4 自动配置，完整机制见 [WebClient](/docs/CS/Framework/Spring/WebClient.md)。
- **R2DBC / 响应式 Repository**：见 [Spring Data](/docs/CS/Framework/Spring/Data.md)，返回 `Mono`/`Flux`，与 WebFlux 端到端非阻塞。
- **响应式 Spring Security**：`spring-security-webflux`，基于 `WebFilter` 链而非 Servlet `Filter`，认证信息经 Reactor `Context` 而非 `ThreadLocal` 传递（见下节）。
- **响应式 Cache**：Spring 的缓存抽象**没有**标准响应式实现，`@Cacheable` 在 WebFlux handler 里要么退回同步缓存（阻塞事件循环），要么用各存储自己的响应式客户端（如 `ReactiveRedisTemplate`）手写。
- **响应式 WebSocket / SSE**：`WebSocketHandler`、Server-Sent Events 天然契合流式推送。

> [!NOTE]
> `WebClient` 与 `RestClient` 的取舍：**非流式、调用外部 HTTP 且项目已用虚拟线程时，优先 `RestClient`**——它同步 API、零额外依赖、配合虚拟线程吞吐足够；只有需要流式响应、背压或大量并发出站调用时才上 `WebClient`。`RestTemplate` 已被弃用，但迁移路径要按场景选。

## Virtual Threads vs WebFlux Decision

| 维度 | MVC + 虚拟线程（JDK 21+） | WebFlux（响应式） |
| :--- | :--- | :--- |
| 编程模型 | 同步阻塞，一请求一（虚拟）线程 | 异步非阻塞，`Mono`/`Flux` |
| 学习/调试成本 | 低，栈追踪可读 | 高，需懂 Reactor 操作符与调度 |
| 背压 | 无 | 端到端 |
| 流式/网关聚合 | 不擅长 | 擅长 |
| 数据库 | 阻塞 JDBC 即可（虚拟线程扛并发） | 需 R2DBC / 响应式驱动 |
| 适用 | 典型 CRUD、内部系统 | 高并发连接、流式推送、IO 密集网关 |

结论：典型阻塞型业务下 MVC + 虚拟线程往往更简单且吞吐足够；WebFlux 的价值集中在超高并发连接数、流式推送与 IO 密集的网关/聚合层。

## Reactor Context and Cross-Aspect Parameter Passing

响应式链里没有“当前线程”的概念，`ThreadLocal` 在 `subscribeOn` / `publishOn` 切换线程后失效。Reactor 用不可变的 **`Context` / `ContextView`** 在订阅链上携带数据：判断一个 `Context` 对谁可见，关键是记住方向——**它在订阅时从下游（靠近 `subscribe()` 的一侧）向上游（靠近源 Publisher 的一侧）传递**。

<div style="text-align: center;">

![Reactor Context 方向与 Scheduler 切换](img/reactive-context-scheduler.svg)

</div>

<p style="text-align: center;">图 2. Reactor Context 方向与 Scheduler 切换：上半部说明 contextWrite 写在链尾、上游操作符通过 deferContextual 读取；下半部说明 subscribeOn 影响订阅与上游信号、publishOn 影响其后的下游操作符。</p>

`contextWrite(...)` 的语义是“把新值补充到下游已有的 Context 之上，再让链上位于它上方的操作符看到”；它不会修改已经订阅的上游，也不会影响位于它下方的操作符。典型写法是把 `contextWrite` 放在链尾：

```java
Mono<String> trace() {
    return Mono.deferContextual(ctx -> Mono.just("trace=" + ctx.get("traceId")))
            .contextWrite(Context.of("traceId", "t-001"));
}
```

上面这段里，`contextWrite` 位于 `deferContextual` 的下游，所以 `deferContextual` 在订阅时能读到 `traceId`。反过来，在 `flatMap` 的回调里调用 `contextWrite` 只对“该回调返回的内部流”生效，不能回写给已经在运行的上游；在 `subscribe()` 之后再写也不会重新触发上游。

需要记住的几个约束：

- `Context` 是**不可变**的，`put` / `putAll` 返回新的 `Context`；同一个 key 被多次写入时，最终值取决于各 `contextWrite` 在链上的位置，排查时按链的上下游顺序判断；
- 读取用 `deferContextual(ctx -> ...)` 或 `transformDeferredContextual(...)`，不要在组装阶段直接 `block()` 或读 `ThreadLocal`；
- Spring Security 的 `ReactiveSecurityContextHolder.getContext()` 就是把认证信息放进 Reactor `Context`，所以它必须配合 `contextWrite`（或框架写入）在链尾提供，才能在控制器或业务操作符里读到；
- 若需要把 `Context` 桥接到仍读取 `ThreadLocal` 的旧组件，可以配合 `Hooks.enableAutomaticContextPropagation()` 与 Micrometer Context Propagation 的 `ThreadLocalAccessor`，或显式使用 `contextCapture()`；这属于兼容层，新代码优先直接依赖 `Context`。

```java
Mono<String> currentUser() {
    return Mono.deferContextual(ctx -> Mono.just("user=" + ctx.get("principal")));
}

Mono<String> secured() {
    return currentUser()
            .contextWrite(Context.of("principal", "alice"));
}
```

## Thread Scheduling Trap

Reactor 默认在**事件循环线程**上执行，阻塞调用会卡死整条管道：

- 用 `subscribeOn(Schedulers.boundedElastic())` 把阻塞任务（JDBC、同步 IO）挪到弹性线程池，并接受它有线程上限（默认 10 × CPU 核数）与队列上限（每线程 100,000）；
- 用 `publishOn(Schedulers.parallel())` 切换后续操作符的执行线程（仅影响**其后**的链，不影响上游）；`parallel` 默认大小等于 CPU 核数，只适合 CPU 计算，不要拿它跑阻塞 IO；
- 在 WebFlux handler 里调用阻塞 JDBC 或 `Thread.sleep`，会卡住极少数事件循环线程，反而比 MVC 更差；此时要么改成阻塞调用并切到 `boundedElastic`，要么评估是否根本不该用 WebFlux，而应退回 MVC + 虚拟线程。

## Links

- [Spring](/docs/CS/Framework/Spring/Spring.md)
- [Spring WebFlux](/docs/CS/Framework/Spring/webflux.md)
- [WebClient](/docs/CS/Framework/Spring/WebClient.md)
- [Spring MVC](/docs/CS/Framework/Spring/MVC.md)
- [Reactor](/docs/CS/Framework/reactor/Reactor.md)
- [Spring Data](/docs/CS/Framework/Spring/Data.md)
- [Spring Security](/docs/CS/Framework/Spring/Security.md)
- [RxJava](/docs/CS/Framework/RxJava/RxJava.md)
- [Netty](/docs/CS/Framework/Netty/Netty.md)

## References

1. [The Reactive Manifesto](https://www.reactivemanifesto.org/)
2. [Reactive Streams Specification](https://www.reactive-streams.org/)
3. [Project Reactor Reference](https://projectreactor.io/docs/core/release/reference/)
4. [Spring WebFlux Reference](https://docs.spring.io/spring-framework/reference/web/webflux.html)

