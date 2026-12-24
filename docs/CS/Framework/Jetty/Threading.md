## Introduction

Jetty 的线程模型要回答的问题不是「池子开多大」，而是**一个 IO 事件到来之后，这段代码应该在哪个线程上跑**。

传统 servlet 容器的假设是「一个请求占一个线程，线程可以随便阻塞」，于是线程数就等于并发数，调优等价于调 `maxThreads`。Jetty 的假设不同：事件驱动骨架里的很多任务**阻塞属性未知**——一个 handler 可能只写一个响应头就返回，也可能在业务代码里等下游。如果所有任务都排队等线程，selector 线程会被拖死；如果所有任务都在 selector 线程上直接跑，一个慢 handler 就会独占这颗核上的全部连接。Jetty 12 的答案是让**执行策略（ExecutionStrategy）**按任务类型与线程可用性动态选择，而不是让线程池数值承担全部语义。

| 设计 | 直接后果 |
| :-- | :-- |
| 任务携带 `InvocationType` | 执行策略按 `BLOCKING` / `NON_BLOCKING` / `EITHER` 与生产者线程状态决定是否原地跑 |
| 每个 `ManagedSelector` 持有一个 `AdaptiveExecutionStrategy` | selector 数量在效果上等于并行生产者实例数，而不只是 fd 分片单位 |
| 生产者优先消费，EPC 需要另一个线程接管生产 | 引入 `TryExecutor` 与 `ReservedThreadExecutor`，`tryExecute()` 必须立刻成功或失败 |
| 网络线程与业务线程共用同一个 `QueuedThreadPool` | 通过 `ThreadPoolBudget` 租借额度；`maxThreads` 不够时**启动期**直接失败 |
| 虚拟线程通过 `VirtualThreads.Configurable` 注入 executor | 不是布尔开关；保留线程自动归 0，`VirtualThreadPool` 也不是真的池 |
| `SerializedInvoker` 包装的任务永远申报 `BLOCKING` | 回调串行链永远不会被 PC 就地跑掉 |
| HTTP/2 协议推进任务可以绕过队列 | `executeImmediately()` 用于不能被排队的控制帧任务，业务代码不该用 |

读之前先校准几处直觉：

- **`Handler.Abstract` 默认申报 `BLOCKING`**，`Handler.NonBlocking` 才是 `NON_BLOCKING`；`Server` 启动时把整棵 handler 树的类型聚合后缓存
- **`new Server(8080)` 用的默认线程池是 `QueuedThreadPool(maxThreads=200)`**，`minThreads = min(8, maxThreads)`，不是固定 8
- **队列默认名义容量很大但实际无界**（`Integer.MAX_VALUE`），传有界队列只会打 WARN，而且违背 Jetty 的任务模型；背压靠连接数与超时，不靠队列长度
- **selector 数是唯一按 CPU 推导的量**：`max(1, min(cpus/2, threads/16))`，与请求并发度没有直接关系
- **租约是启动期预算**：acceptor、selector、`ReservedThreadExecutor` 都从同一个 `maxThreads` 里租，租约之和必须小于 `maxThreads`
- **没有 `VirtualThreadExecutor`**，那是 Tomcat 的类名；Jetty 用 `VirtualThreadPool` 或给 `QueuedThreadPool` 挂虚拟线程 executor
- **`ScheduledExecutorScheduler` 默认单线程**，只承担超时与周期调度，业务定时任务塞进去会拖住所有超时

## Quick Reference

| 问题 | 结论 |
| :-- | :-- |
| 默认线程池与线程数 | `QueuedThreadPool`，`maxThreads = 200`，`minThreads = min(8, maxThreads)` |
| 队列 | `BlockingArrayQueue`，实际无界；有界队列会 WARN |
| idleTimeout / stopTimeout | 60000 ms / 5000 ms |
| reservedThreads | `-1` 走启发式；虚拟线程下为 `0` |
| acceptor 与 selector | acceptor 默认恒 1；selector 为 `max(1, min(cpus/2, maxThreads/16))` |
| 任务选择策略 | `AdaptiveExecutionStrategy`；原 `EatWhatYouKill` |
| `dispatch()` 与 `produce()` | `dispatch()` 保证任务不由调用线程执行；`produce()` 允许调用线程自己消费 |
| handler 默认调用类型 | `Handler.Abstract` 默认 `BLOCKING`；`Handler.NonBlocking` 为 `NON_BLOCKING` |
| 虚拟线程入口 | 实现 `VirtualThreads.Configurable` 的池（`QueuedThreadPool` / `VirtualThreadPool`） |
| 回调串行化 | `SerializedInvoker` 包装出的任务恒为 `BLOCKING` |

## Server Triad and Defaults

`Server` 构造器接受三个可空参数：线程池、调度器、缓冲区池。传 `null` 就自己建并注册成托管 bean：

```java
_threadPool = threadPool != null ? threadPool : new QueuedThreadPool();
installBean(_threadPool);
_scheduler = scheduler != null ? scheduler : new ScheduledExecutorScheduler();
installBean(_scheduler);
_bufferPool = bufferPool != null ? bufferPool : new ArrayByteBufferPool();
installBean(_bufferPool);
```

三个默认值都是「保守但够用」：`QueuedThreadPool` 走无参构造即 `maxThreads=200`，`ScheduledExecutorScheduler` 默认只有一颗线程的 `ScheduledExecutorService`，`ArrayByteBufferPool` 按缓冲区分桶缓存。

| 组件 | 默认实现 | 关键默认值 |
| :-- | :-- | :-- |
| ThreadPool | `QueuedThreadPool` | `maxThreads = 200`，`minThreads = min(8, maxThreads)` |
| 队列 | `BlockingArrayQueue` | 名义容量 `max(minThreads, 8) * 1024`，实际无界 |
| idleTimeout | — | 60000 ms |
| stopTimeout | — | 5000 ms |
| reservedThreads | — | `-1`（按启发式推导） |
| lowThreadsThreshold | — | 1（低于此值才告警） |
| tryExecutor | `TryExecutor.NO_TRY` | `doStart()` 时按保留线程容量替换为 `ReservedThreadExecutor` |
| Scheduler | `ScheduledExecutorScheduler` | 单线程 |
| ByteBufferPool | `ArrayByteBufferPool` | 分桶缓存 |

`QueuedThreadPool` 的类声明本身就说明了它在模型里的四个角色：

```java
public class QueuedThreadPool extends ContainerLifeCycle implements ThreadFactory, SizedThreadPool, Dumpable, TryExecutor, VirtualThreads.Configurable
```

- `SizedThreadPool`：能被 `ThreadPoolBudget` **租线程**
- `TryExecutor`：能回答「你现在能不能立刻跑这个任务」
- `VirtualThreads.Configurable`：能挂上一个虚拟线程执行器
- `ContainerLifeCycle`：线程池本身作为生命周期组件注册在 `Server` 上

## QueuedThreadPool Defaults

### Unbounded Queue

```java
if (queue == null)
{
    int capacity = Math.max(_minThreads, 8) * 1024;
    queue = BlockingArrayQueue.newInstance(capacity, Integer.MAX_VALUE);
}
if (queue.remainingCapacity() != Integer.MAX_VALUE)
{
    LOG.warn("Detected thread pool queue {} bounded at {} entries, which can lead to unexpected behavior. Use an unbounded queue instead.", queue.getClass(), queue.remainingCapacity());
    _capacity = queue.remainingCapacity();
}
else
{
    _capacity = -1;
}
```

默认队列名义上有 `capacity`，但 `Integer.MAX_VALUE` 才是真正的上界，所以默认路径不进 WARN 分支。原因在类注释里写得很直白：**同一 HTTP 请求可能被拆成多个 job**（请求头一个、每批数据一个、完成一个），如果因为队列满拒绝后续 job，等于半途丢弃一个已经在处理的请求；Jetty 宁可拒绝一条新连接，也不让一个正在处理的请求卡在队列门口。

因此 Jetty 的背压手段是**连接数上限**、**accept 速率**与**超时**，不是队列长度。把 `ArrayBlockingQueue(500)` 塞进来的人，通常是把 Tomcat 的 `acceptCount` 经验迁移错了；连接数、accept 限速、低资源收缩与请求级限流的完整工具箱见 [Limiting](/docs/CS/Framework/Jetty/Limiting.md)。

### minThreads and idleTimeout

```java
public QueuedThreadPool()
{
    this(200);
}

public QueuedThreadPool(@Name("maxThreads") int maxThreads)
{
    this(maxThreads, Math.min(8, maxThreads));
}
```

也就是说 `new QueuedThreadPool(2)` 的 `minThreads` 是 2 而不是 8，`idleTimeout` 只在 `maxThreads > 8` 时才真正有意义；`maxThreads < minThreads` 会直接抛 `IllegalArgumentException`。`stopTimeout` 默认 5000 ms，`lowThreadsThreshold` 默认 1，这两个值都很低，别指望日志能及时提示线程饥饿。

`doStart()` 里还有一处容易忽略的联动：`reservedThreads == 0` 时 `_tryExecutor = NO_TRY`；否则先用静态启发式计算一次，算出 0 仍然是 `NO_TRY`，算出正数才创建 `ReservedThreadExecutor` 并把池自身的 `idleTimeout` 传下去。调度器是共享单线程，清理、批量刷盘、外部探活这类工作不要放进 `Scheduler`。

## ExecutionStrategy

### Why EatWhatYouKill Exists

假设只有「selector 线程收事件 + 池线程跑任务」这一个模型，就会遇到两个对立问题：

- **每个任务都 `execute()` 进池**：任务切换开销、线程唤醒延迟、队头排队，小任务（读一个 TCP 分片、写一个响应头）的成本被放大数倍。
- **每个任务都在 selector 线程原地跑**：一个阻塞的 handler 就让这颗核上所有连接停摆。

Jetty 的解法是让**生产者线程自己消费**（producer 也就是 consumer），但只在能安全地这么做时。这就是 `EatWhatYouKill`（EWYK）的原始动机。Jetty 12 已把它改名为 `AdaptiveExecutionStrategy`，因为新实现实际是在四种消费方式之间按任务属性选择，而不只是「生产者吃掉自己产的东西」。

### Four Sub-strategies

<div style="text-align: center;">

![AdaptiveExecutionStrategy 怎么选执行方式](./img/jetty-thread-strategy-sketch.svg)

</div>

<p style="text-align: center;">
图 1. AdaptiveExecutionStrategy 怎么选执行方式：三条泳道对应任务类型；EPC 依赖待用生产者，取不到就退到 PIC 或 PEC。
</p>

| 子策略 | 缩写 | 生产者线程做什么 | 任务在哪里跑 |
| :-- | :-- | :-- | :-- |
| `PRODUCE_CONSUME` | PC | 继续生产 | 原地直接 `run()` |
| `PRODUCE_INVOKE_CONSUME` | PIC | 继续生产 | 原地，但经 `Invocable.invokeNonBlocking` 包装 |
| `PRODUCE_EXECUTE_CONSUME` | PEC | 继续生产 | 交给线程池 `execute()` |
| `EXECUTE_PRODUCE_CONSUME` | EPC | 先把「后续生产」派给别的线程，自己消费，再与对方抢生产权 | 原地 |

`selectSubStrategy(task, nonBlocking)` 的选择规则：

1. 任务是 `NON_BLOCKING` → **PC**（既然不阻塞，就地跑完最省）。
2. 任务是 `EITHER`：
   - 生产者线程本身已是 `NON_BLOCKING` → **PC**；
   - 否则先尝试 `tryExecuteProduceConsume()`：成功 → **EPC**；
   - 拿不到待用生产者 → **PIC**（原地跑，但必须按非阻塞方式跑）。
3. 任务是 `BLOCKING`：
   - 生产者线程本身已是 `NON_BLOCKING` → **PEC**（不能冒险原地跑）；
   - 否则尝试 `tryExecuteProduceConsume()`：成功 → **EPC**；
   - 拿不到待用生产者 → **PEC**。

规则里的 **EPC 是 `ReservedThreadExecutor` 存在的唯一理由**：EPC 需要一个**立刻可得**的线程来接管生产，而排队 50 ms 才拿到的线程不如直接 PEC，所以 `tryExecute()` 不允许阻塞等待。类注释还提醒：因为偏好 PC，在核多且任务多为 `NON_BLOCKING` 的机器上，**可能需要多个策略实例才能把 CPU 喂满**——单个策略实例同一时刻只有一个生产者线程。

### dispatch versus produce

`ExecutionStrategy` 的两条接口契约决定了调用方式：

- `dispatch()`：保证任务**绝不**由调用这个方法的线程执行。
- `produce()`：允许由调用线程自己执行。

`AdaptiveExecutionStrategy.dispatch()` 的实现把差异收敛到一处：

```java
if (execute)
{
    // Try to avoid queuing a producer if we can run it directly.
    if (!_tryExecutor.tryExecute(this))
        _executor.execute(this);
}
```

状态机只有 `IDLE`、`PRODUCING`、`REPRODUCING` 三个状态。`dispatch()` 在 `IDLE` 时把 `execute` 置真，最终把自己作为生产者交给 `_tryExecutor` 或 `_executor`；在 `PRODUCING` 时只把状态 CAS 成 `REPRODUCING`，由现任生产者回头再取一次任务。`produce()` 则直接调用 `tryProduce()`：能抢到生产权就自己消费，抢不到就至少把状态标成 `REPRODUCING`。

### Strategy Ownership and Nesting

`ManagedSelector` 每个实例持有一个执行策略：

```java
SelectorProducer producer = new SelectorProducer();
Executor executor = selectorManager.getExecutor();
_strategy = new AdaptiveExecutionStrategy(producer, executor);
```

因此 selector 数量在效果上等于「并行生产者实例数」，而不只是连接分组。链式执行也是刻意设计的：一个策略产出的任务本身可以是另一个策略的生产者（`ManagedSelector` 一个策略、其上的每个 `Connection` 又一个策略、HTTP/2 每个 stream 再一个）。**嵌套时任务应申报为 `EITHER`**，这样上层在没有待用生产者时可以以 `invokeNonBlocking` 方式直接调下层，避免下层饿死，又不至于阻塞上层最后一个生产者。

## Thread Leasing and Budget

Jetty 里「网络线程」和「业务线程」通常是**同一个池**，靠租约（lease）在预算上区分。需要线程的组件（acceptor、selector、`ReservedThreadExecutor`）用 `ThreadPoolBudget` 从池里租额度；这些线程从池的角度算 active，但不能拿来跑未租用的业务 job。

<div style="text-align: center;">

![同一个 QueuedThreadPool 的线程预算](./img/jetty-thread-budget-sketch.svg)

</div>

<p style="text-align: center;">
图 2. 同一个 QueuedThreadPool 的线程预算：acceptor、selector、保留线程与请求处理共用 maxThreads，租约之和不足会在启动期失败。
</p>

`ThreadPoolBudget.check()` 的判定是启动期硬失败，不是运行期抖动：

```java
int required = getLeasedThreads();
int left = maxThreads - required;
if (left <= 0)
{
    printInfoOnLeases();
    throw new IllegalStateException(String.format("Insufficient configured threads: required=%d < max=%d for %s", required, maxThreads, pool));
}
```

剩余线程低于告警阈值时，`check()` 会打 `Low configured threads` 日志并返回 `false`，但不会抛异常；真正致命的是 `left <= 0`。所以「`maxThreads` 配成 4 但 selector 租掉 4」这类配置是**起不来**的，而不是慢慢劣化。接受一条连接之前先确认预算：acceptor 数 + selector 数 + 保留线程数，再加上至少一条给请求处理的余量。

### ReservedThreadExecutor

保留线程容量由静态启发式决定：

```java
public static int reservedThreads(Executor executor, int capacity)
{
    if (capacity >= 0)
        return capacity;
    if (VirtualThreads.isUseVirtualThreads(executor))
        return 0;
    int cpus = ProcessorUtils.availableProcessors();
    if (executor instanceof ThreadPool.SizedThreadPool)
    {
        int threads = ((ThreadPool.SizedThreadPool)executor).getMaxThreads();
        return Math.max(1, MathUtils.ceilToNextPowerOfTwo(Math.min(cpus, threads / 8)));
    }
    return cpus;
}
```

| 场景 | 计算 | 结果 |
| :-- | :-- | :-- |
| 8 核 / `maxThreads = 200` | `min(8, 25) = 8` | 8 个保留线程 |
| 16 核 / `maxThreads = 16` | `min(16, 2) = 2` | 2 个保留线程 |
| 4 核 / `maxThreads = 8` | `min(4, 1) = 1` | 1 个保留线程 |
| 显式 `capacity >= 0` | 直接采用 | 指定值 |
| 挂了虚拟线程执行器 | 直接返回 | 0 |

`ReservedThreadExecutor` 在 `doStart()` 里通过 `ThreadPoolBudget.leaseFrom(...)` 把 `getCapacity()` 记为租约，所以它既消耗预算，也受启动期校验约束。`tryExecute()` 的语义是「有就立刻给，没有就失败」：从空闲保留线程池里 `take()` 到一个就唤醒并返回 `true`；取不到则顺手启动补货线程并返回 **false**，不会阻塞等待。调用方 `AdaptiveExecutionStrategy` 收到 false 后马上退化为 `_executor.execute(this)`（PEC）。

保留线程用尽时，症状通常不是抛异常，而是**策略退化**：当池同时被慢 handler 打满时，客户端会看到连接已在 TCP 层被 accept、迟迟不读或超时，而 `getBusyThreads()` 已满。用 `ReservedThreadExecutor.getAvailable()` 与策略的 `_pcMode` / `_pecMode` 计数器区分「策略在退化」还是「池不够」。

## InvocationType and Thread Affinity

执行策略的选择规则全部依赖任务的 `InvocationType`（`BLOCKING` / `NON_BLOCKING` / `EITHER`），所以它其实是一个**线程模型声明**，不只是性能提示。

`Handler.Abstract` 默认就是保守的 `BLOCKING`：

```java
public Abstract()
{
    this(InvocationType.BLOCKING);
}
```

`Handler.NonBlocking` 继承它并改成 `NON_BLOCKING`；`Handler.AbstractContainer` 在 `_dynamic` 为真时 `getInvocationType()` 恒返回 `BLOCKING`，因为动态增删子 handler 意味着聚合结果会变，缓存不可信。

`Server.getInvocationType()` 的聚合逻辑：

```java
@Override
public InvocationType getInvocationType()
{
    if (isDynamic())
        return InvocationType.BLOCKING;

    // Return cached type to avoid a full handler tree walk.
    if (isStarted())
        return _invocationType;

    InvocationType type = InvocationType.NON_BLOCKING;
    Handler handler = getHandler();
    if (handler != null)
        type = Invocable.combine(type, handler.getInvocationType());
    handler = getDefaultHandler();
    if (handler != null)
        type = Invocable.combine(type, handler.getInvocationType());

    return type;
}
```

字段初值是 `NON_BLOCKING`，但 `Server.doStart()` 在 handler 树启动后、连接器启动前把聚合值写进缓存。由此有两个实际影响：

- **默认 handler 是 `Handler.Abstract` 时，Server 声明 `BLOCKING`**：连接上的任务走 PEC 或 EPC，selector 线程被强制解放，代价是多一次线程切换。只有显式用 `Handler.NonBlocking` 才可能全程 PC。
- **运行期通过 `setHandler()` 换整棵树不会重算缓存**：`isStarted()` 分支直接返回旧值；需要动态结构就 `setDynamic(true)`，但这会让整个 Server 退回 `BLOCKING`。这也是「动态上下文」的真实代价。

请求侧如何把任务交给 HandlerInvoker 并返回 `Runnable`，见 [RequestFlow](/docs/CS/Framework/Jetty/RequestFlow.md)。

## Virtual Threads

### Detection and Configuration

`VirtualThreads` 在类加载时用**纯反射**探测运行时是否支持虚拟线程（`Thread.ofVirtual()`、`Thread.Builder.factory()`、`Executors.newThreadPerTaskExecutor()`）；探测失败时 `areSupported()` 为假。这样 `jetty-util` 可以编译在 Java 17 上，运行在 Java 21+ 时再启用。探测发生在任何组件构造之前，`VirtualThreadPool` 构造时就会校验，不支持直接抛 `IllegalStateException("Virtual Threads not supported")`。

配置入口只有一个接口：`VirtualThreads.Configurable`，提供 `getVirtualThreadsExecutor()` / `setVirtualThreadsExecutor(Executor)`。`isUseVirtualThreads(Executor)` 的判断是「实现了 `Configurable` **且**已配置 executor」；运行时不支持时 setter 抛 `UnsupportedOperationException`。旧的无参布尔开关已标记为废弃，**12.1 的口径是配了 executor 才叫启用**。

`QueuedThreadPool` 实现了 `Configurable`，`AdaptiveExecutionStrategy` 在构造时做 executor 替换：

```java
public AdaptiveExecutionStrategy(Producer producer, Executor executor)
{
    _producer = producer;
    _executor = VirtualThreads.getExecutor(executor);
    _tryExecutor = TryExecutor.asTryExecutor(executor);
    _isUseVirtualThreads = VirtualThreads.isUseVirtualThreads(executor);
    installBean(_producer);
    installBean(_executor);
    installBean(_tryExecutor);
    if (LOG.isDebugEnabled())
        LOG.debug("created {}", this);
}
```

也就是说策略持有的 `_executor` 可能已经被换成虚拟线程 executor；`Server` 自身的任务提交也通过 `VirtualThreads.execute(getThreadPool(), runnable)` 走同一条机制。排查线程名与实际执行位置时要注意这层间接。

### VirtualThreadPool is Not a Pool

类注释写得很清楚：「an implementation of `ThreadPool` interface that **does not pool**, but instead uses `VirtualThreads`」，`@ManagedObject("A thread non-pool for virtual threads")`。它同样是 `ContainerLifeCycle`，并实现 `ThreadPool`、`Dumpable`、`TryExecutor`、`VirtualThreads.Configurable`。

- **thread-per-task + `Semaphore`**：`VirtualThreadPool()` 默认 `maxTasks = 200`；每个任务起一条虚拟线程，用信号量限制并发 task 数。
- **12.1.6 起改名**：`getMaxThreads()` / `setMaxThreads()` 已标记 `@Deprecated(forRemoval = true)`，改用 `getMaxConcurrentTasks()` / `setMaxConcurrentTasks()`——名字变化本身就是要抹掉「线程数」的错觉。
- **对执行策略的连锁反应**：保留线程容量归 0，`_tryExecutor` 退化为 `NO_TRY`，EPC 基本不再被选中，策略倾向 PC / PIC——虚拟线程上阻塞便宜，就地跑即可。
- **监控语义改变**：`getBusyThreads()` / `getIdleThreads()` / `getQueueSize()` 这类平台池指标不再适用；超限时表现为「拿不到 permit」而不是排队，要换成 task 维度与 GC / 内存指标。

### Differences from Tomcat

Jetty 侧**不存在** `VirtualThreadExecutor` / `VirtualThreadsScopedScheduler` / `ScopedScheduler` 这些类名；`VirtualThreadExecutor` 是 Tomcat 的实现类。把「Jetty 12 有 `VirtualThreadExecutor`」写进文章就是错的。

| 对照点 | Jetty 12.1 | Tomcat 11 |
| :-- | :-- | :-- |
| 入口类 | `VirtualThreadPool` | `VirtualThreadExecutor` |
| 接入方式 | 换成 `ThreadPool` bean，或给 `QueuedThreadPool` 挂 `setVirtualThreadsExecutor` | connector 上 `useVirtualThreads="true"` |
| 是否仍有池语义 | 无池，thread-per-task + `Semaphore` 限并发 | 无池，每任务一虚拟线程 |
| 与平台池共存 | 可共存，选择权在 `ExecutionStrategy` | 通常整条 connector 切换 |
| 保留线程 | 自动归 0 | 无此概念 |
| 支持性探测 | 全反射，失败 `areSupported() == false` | 直接编译在支持版本上 |

Tomcat 侧细节见 [Tomcat 线程模型](/docs/CS/Framework/Tomcat/threads.md)。

## SerializedInvoker

异步 servlet / 响应式流有两条回调链（`onDataAvailable`、`onAllDataRead`、`onError` 与写出侧的 `isReady` / `onWritePossible`），语义要求**顺序执行、不能并发**。如果每个回调都独立 `execute()` 进池，两个回调可能被两个线程同时取到，应用侧就得自己加锁。

`SerializedInvoker` 用一条内部链表把提交串成单执行者。类注释里有两条关键约束：

> Ensures serial invocation of submitted tasks.
> The `InvocationType` of the `Runnable` returned from this class is always `InvocationType.BLOCKING` since a blocking task may be added to the queue at any time.

所以**任何经 `SerializedInvoker` 包装的任务在执行策略眼里都是 `BLOCKING`**，永远不会被 PC 就地跑掉。同族的 `SerializedExecutor` 用于「按序但可并发执行」的场景：一次只向 executor 提交一个 task，前一个被取走后立刻提交下一个，适合 `ReadLineListener` 之类。

`HttpChannelState` 用的是子类化的 `HttpChannelSerializedInvoker`，它防的是「callbacks calling methods calling callbacks」的无限递归——比如 `onError` 回调里调 `complete()`，`complete()` 又触发 `onComplete`，再触发错误处理。串行化把这类重入收敛为「当前线程正在跑，新任务只入队」。回调链整体见 [RequestFlow](/docs/CS/Framework/Jetty/RequestFlow.md)。

## executeImmediately

`ThreadPool` 上的 `executeImmediately(Runnable)` 语义是：这类任务**不能被排队**，因为队列里可能根本没有线程能跑它，而它承载的是协议状态推进。`HTTP2ServerConnection` 的注释说得很清楚：收到 `SETTINGS` / `PING` / `WINDOW_UPDATE` 后必须向前推进一步，否则对端流控可能死锁。

这与 HTTP/2 的多路复用直接相关：一条连接上多个 stream 共享同一个连接级策略实例，如果控制帧处理排在几百个 stream 数据帧任务之后，就会出现「窗口不更新 → 对端停滞 → 我方线程都在等」的循环。HTTP/2 的连接与流线程分工见 [Http2](/docs/CS/Framework/Jetty/Http2.md)。

判断某个任务该不该走 `executeImmediately`，源码里能站得住的依据只有两条：**该任务是协议前进的必要条件**，并且**它保证不阻塞**（否则就地跑会拖垮整个连接）。业务逻辑永远不该用它。

## Tuning and Pitfalls

1. **acceptor 也在租线程**。每个 acceptor 从池里租 1 个线程，selector 各租 1 个，`ReservedThreadExecutor` 再租 `capacity` 个。`maxThreads` 必须显著大于这些租约之和，否则 `ThreadPoolBudget.check()` 在启动期直接 `IllegalStateException("Insufficient configured threads")`；调到刚好等于租用线程数会导致没有线程跑请求。
2. **保留线程用尽表现为策略退化**。`tryExecute()` 失败不阻塞、不抛异常，策略退化成 PEC（任务进池排队）。当池被慢 handler 打满时，症状是连接已 accept 却迟迟不读、客户端超时，而 `getBusyThreads()` 已满。看 `getAvailable()` 与策略的 `_pcMode` / `_pecMode` 计数器区分「策略在退化」还是「池不够」。
3. **别把队列换成有界的**。默认队列必须允许新任务继续插入；要限制并发用 `maxConnections` 或应用侧信号量，不要用队列长度做背压。
4. **minThreads 太小会让突发变慢**。默认 `min(8, max)` 意味着低峰期只有最多 8 条线程存活，突发时要现场创建线程；对延迟敏感的服务显式把 `minThreads` 提到接近稳态并发。
5. **`lowThreadsThreshold = 1`**：可用线程低于 1 才告警，阈值很低，别指望日志能及时提示线程饥饿。
6. **把阻塞代码写进 `NON_BLOCKING` handler**。`Handler.Abstract` 默认是 `BLOCKING`，但继承 `Handler.NonBlocking` 或显式申报 `NON_BLOCKING` 后，任务可能被 PC 就地跑在 selector 线程；只有确定不阻塞的 handler 才能这样声明。动态容器会强制 Server 退回 `BLOCKING`，这是全局优化的代价。
7. **`Server` 启动后改 handler 树不会重算 InvocationType**。缓存值在 `doStart()` 写入，运行期 `setHandler()` 不会刷新；热更新 handler 树要配合 `setDynamic(true)`。
8. **Scheduler 是共享单线程**。`ScheduledExecutorScheduler` 默认只有一颗线程，任何耗时任务都会延后所有超时任务，包括连接空闲超时与请求超时。这类工作放自己的线程池，或给 scheduler 配独立的 `ScheduledExecutorService`。
9. **VirtualThreadPool 下 `maxThreads` 语义变化**。`getMaxThreads()` 在 12.1.6 后已废弃，等价于 `getMaxConcurrentTasks()`，不再对应任何 OS 线程数；平台池的 `getQueueSize()` / `getBusyThreads()` 指标也不适用，监控要换成 task 维度与 GC / 内存指标。
10. **`getExecutor()` 返回的可能是虚拟线程执行器**。`AdaptiveExecutionStrategy` 构造时对 `_executor` 做了 `VirtualThreads.getExecutor(executor)` 替换，排查线程名与实际执行位置时要考虑这一层。

## Links

- [Jetty](/docs/CS/Framework/Jetty/Jetty.md)
- [Undertow](/docs/CS/Framework/Undertow/Undertow.md)
- [Netty 线程模型](/docs/CS/Framework/Netty/Netty.md)

## References

1. [Jetty 12 Programming Guide — Thread Pool](https://jetty.org/docs/jetty/12/programming-guide/arch/threads.html)
2. [Jetty 文档首页](https://jetty.org/docs/)
3. [jetty/jetty.project 源码（12.1.16 tag）](https://github.com/jetty/jetty.project/tree/jetty-12.1.16)