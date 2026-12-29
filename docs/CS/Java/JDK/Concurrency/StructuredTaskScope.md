## Introduction

虚拟线程让「一个请求一个线程」重新变得可行，但也放大了非结构化并发的老问题：`ExecutorService` 提交出去的任务与创建它的方法之间没有生命周期约束，子任务可能在父方法早已返回后继续运行，没人能引用它，也没人能取消它。这类问题在线程数量少时是偶发 bug，在虚拟线程下会变成高频的线上泄漏。

Structured Concurrency 把一组并发子任务当作**单个工作单元**：fork 出去的子任务要么在作用域退出前完成，要么被取消，不会逃出父任务的生命周期。它与虚拟线程、ScopedValue 同属 Project Loom 的配套设计，但三者的职责不同：

| 机制 | 解决的问题 | 本文位置 |
| --- | --- | --- |
| 虚拟线程 | 阻塞成本、线程数量级 | [VirtualThread](/docs/CS/Java/JDK/Concurrency/VirtualThread.md) |
| StructuredTaskScope | 子任务生命周期、取消与结果汇合 | 本篇 |
| ScopedValue | 海量线程下的只读上下文传递 | [ScopedValues](/docs/CS/Java/JDK/Concurrency/ScopedValues.md) |

**截至 JDK 25，Structured Concurrency 仍是预览特性**，对应 JEP 505（第五次预览）。它在 JDK 21 首次预览后经历了多轮 API 调整，JDK 25 的公开形态已经变成：

- `StructuredTaskScope<T, R>` 是 `sealed interface extends AutoCloseable`，实现类包级私有 `StructuredTaskScopeImpl`；
- 不再有公开构造器和 `ShutdownOnFailure` / `ShutdownOnSuccess` 子类，改用静态工厂 `StructuredTaskScope.open(...)` 加 `Joiner<T, R>` 组合；
- `fork(...)` 返回 `Subtask<U>` 而不是 `Future`，结果访问有严格的状态与线程约束；
- `Configuration` 以不可变 `withThreadFactory` / `withName` / `withTimeout` 配置线程工厂、名称和整域超时。

`StructuredTaskScope`、`Subtask`、`Joiner`、`Configuration` 都标注 `@PreviewFeature(feature = STRUCTURED_CONCURRENCY)`，编译和运行都需要 `--enable-preview`，且编译期与运行期版本/flags 必须一致。本篇以 **JDK 25（`jdk-25.0.5-ga`）** 的 `StructuredTaskScope.java`、`StructuredTaskScopeImpl.java`、`Joiners.java`、`ThreadFlock.java`、`Thread.java` 源码为基线；旧版页面引用的 `jdk-25+36` 不再作为核对基线。

先看非结构化并发的四个失效点：

```java
Response handle() throws ExecutionException, InterruptedException {
    Future<User> user = executor.submit(() -> findUser());
    Future<List<Order>> orders = executor.submit(() -> fetchOrder());

    String theUser = user.get();      // 若这里抛异常……
    int count = orders.get().size();  // fetchOrder 仍在运行
    return new Response(theUser, count);
}
```

1. **线程泄漏**：`findUser()` 抛异常后 `handle()` 退出，`fetchOrder()` 没有人取消，可能继续写库或发消息。
2. **中断不传播**：执行 `handle()` 的线程被中断时，两个子任务线程都不会自动取消。
3. **无谓等待**：`orders` 先失败时，`handle()` 仍阻塞在慢的 `user.get()` 上。
4. **可观测性缺失**：父方法返回后，排障工具只看到两个“还活着”的线程，无法判断它们属于哪个请求。

Structured Concurrency 把并发子任务关进一个**词法作用域**：由 try-with-resources 保证 `close()` 一定执行，作用域负责取消、中断和等待全部子任务结束。JDK 25 的默认用法：

```java
Response handle() throws InterruptedException {
    try (var scope = StructuredTaskScope.<Object>open()) {
        var user = scope.fork(() -> findUser());    // 立即返回 Subtask，不阻塞
        var order = scope.fork(() -> fetchOrder()); // Runnable 重载也可用

        scope.join();                               // 等全部成功，或任一失败触发取消

        // 到这里所有子任务都成功完成
        return new Response((User) user.get(), (List<Order>) order.get());
    }
    // 离开 try 块时 close()：异常路径下也会取消并等全部子任务线程结束
}
```

> `open()` 默认使用 `Joiner.awaitAllSuccessfulOrThrow()`，只能承载同一个子任务结果类型 `T`；若 `findUser()` 与 `fetchOrder()` 返回不同类型，应使用 `StructuredTaskScope.<Object>open()` 或直接用 `fork` 的 `Subtask` 协变返回类型配合 `awaitAllSuccessfulOrThrow`。下文会解释 `T` 与 `R` 的来源。

![StructuredTaskScope 四层结构](./img/structuredtaskscope-architecture-sketch.svg)
<p style="text-align: center;">图 1. StructuredTaskScope 的四层结构：scope 只保存配置与 owner-only 状态，ThreadFlock 维护线程集合与作用域栈，SubtaskImpl 承载 volatile 结果，Joiner 只决定取消策略与 join 返回值。</p>

## Architecture

### Owner and Ownership Checks

作用域有明确的**所有者线程（owner）**：`open()` 的调用线程。`StructuredTaskScopeImpl` 不持有 `owner` 字段，owner 来自 `flock.owner()`（即 `ThreadFlock.ThreadContainerImpl` 所属线程）。公开方法在入口做线程身份检查：

```java
// StructuredTaskScopeImpl（节选）
private void ensureOwner() {
    if (Thread.currentThread() != flock.owner()) {
        throw new WrongThreadException("Current thread not owner");
    }
}

private void ensureNotJoined() {
    assert Thread.currentThread() == flock.owner();
    if (state > ST_FORKED) {
        throw new IllegalStateException("Already joined or scope is closed");
    }
}
```

三种异常分别覆盖不同层面的越界：

| 异常 | 触发点 | 含义 |
| --- | --- | --- |
| `WrongThreadException` | `fork` / `join` / `close` 等 scope 方法不是 owner 调用 | 跨线程操控作用域 |
| `IllegalStateException` | `join` 后再 `fork`、重复 `join`、`close` 已关闭/未 join 就关闭 | 作用域状态机不允许 |
| `StructureViolationException` | 当前 `ScopedValue` 绑定与 `open()` 时快照不一致，或关闭外层时嵌套作用域未关 | 结构化约束被破坏 |

`ensureNotJoined()` 的 `state > ST_FORKED` 覆盖 `ST_JOIN_STARTED` / `ST_JOIN_COMPLETED` / `ST_CLOSED`，所以“已经进入 join”之后不能再 fork，无论 join 是成功返回还是抛出了 `InterruptedException` / `TimeoutException`。

### Scope Fields and ThreadFlock

`StructuredTaskScopeImpl<T, R>` 的字段与职责分工：

```java
final class StructuredTaskScopeImpl<T, R> implements StructuredTaskScope<T, R> {
    private static final VarHandle CANCELLED =
            MhUtil.findVarHandle(MethodHandles.lookup(), "cancelled", boolean.class);

    private final Joiner<? super T, ? extends R> joiner;
    private final ThreadFactory threadFactory;
    private final ThreadFlock flock;

    // state, only accessed by owner thread
    private static final int ST_NEW            = 0,
                             ST_FORKED         = 1, // 有子任务，等待 join
                             ST_JOIN_STARTED   = 2, // join 已开始，不能再 fork
                             ST_JOIN_COMPLETED = 3,
                             ST_CLOSED         = 4;
    private int state;
    private Future<?> timerTask;                   // 仅 owner 访问

    private volatile boolean cancelled;            // 任意线程可读；只有 CAS 成功者取消
    private volatile boolean timeoutExpired;       // 定时线程写，owner 在 join 中读
}
```

`ThreadFlock` 是 `jdk.internal.misc` 里的线程分组，不是 Java 层的 `ThreadGroup`：

```java
public class ThreadFlock implements AutoCloseable {
    private final Set<Thread> threads = ConcurrentHashMap.newKeySet();
    private volatile int threadCount;
    private final String name;
    private final ScopedValueContainer.BindingsSnapshot scopedValueBindings;
    private final ThreadContainerImpl container;
    private volatile boolean shutdown;
    private volatile boolean closed;
    private volatile boolean permit;                // wakeup 许可
}
```

它承担的机制：

- **线程计数**：`onStart` 增加 `threadCount` 并把线程加入 `threads` 集合；若 `shutdown` 已置位，则回滚并抛出 `IllegalStateException("Shutdown")`。`onExit` 移除线程并 `threadCount--`；计数降到 0 时 `LockSupport.unpark(owner())` 唤醒等待中的 owner。
- **线程启动**：`start(Thread)` 校验调用者是 owner 或 flock 内线程，然后 `JLA.start(thread, container)`；线程启动时由 `Thread.start(ThreadContainer)` 调用 `container.add(this)` 进入 `ThreadFlock.onStart`。
- **wakeup 许可**：`wakeup()` 把 `permit` 置 true；若此前为 false 且当前线程不是 owner，则 `unpark(owner())`。用锁存避免 owner 尚未进入 `awaitAll()` 时丢失唤醒；`awaitAll()` 返回前消费并清除 `permit`。
- **关闭等待**：`close()` 置 `shutdown = true`，循环 `while (threadCount > 0) LockSupport.park()`；即使被中断也继续等到计数归零，退出时恢复中断位。
- **结构化作用域栈**：构造时 `ThreadFlock.open()` 调用 `container.push()`，把本 flock 压入当前线程的 `StackableScope` 栈；`close()` 时 `container.close()` 调 `popForcefully()` 弹出；若上面还有未关闭的嵌套 flock，会由 `popForcefully()` 逆序关闭，最后由 `!atTop` 抛 `StructureViolationException`。
- **ScopedValue 捕获**：构造器 `ScopedValueContainer.captureBindings()` 记录 `open()` 时的绑定快照，子线程启动时校验当前线程绑定是否仍是同一快照。

`ThreadFlock.containsThread(Thread)` 不只看当前 `flock` 的 `threads` 集合，还会沿 `ThreadContainer.parent()` 向上检查：同一线程内嵌套打开的子 flock 中的线程也被视为包含。这让 `ThreadFlock.start` 允许“flock 内线程启动后代”，也让嵌套作用域的 `close` 能通过容器树清理。

### Subtask and Result Representation

`SubtaskImpl<T>` 既是 `Subtask<T>` 又是 `Runnable`，每个 fork 出来的子任务对应一个实例：

```java
static final class SubtaskImpl<T> implements Subtask<T>, Runnable {
    private static final AltResult RESULT_NULL = new AltResult(Subtask.State.SUCCESS);

    private record AltResult(Subtask.State state, Throwable exception) {
        AltResult(Subtask.State state) { this(state, null); }
    }

    private final StructuredTaskScopeImpl<? super T, ?> scope;
    private final Callable<? extends T> task;
    private volatile Object result;               // null / 普通值 / RESULT_NULL / AltResult(FAILED, ex)
}
```

`result` 一个 `volatile Object` 用三种编码覆盖全部状态：

| 状态 | `result` 形态 | 含义 |
| --- | --- | --- |
| `UNAVAILABLE` | `null` | 尚未完成、取消后才完成、或 fork 时作用域已取消（线程未创建） |
| `SUCCESS` | 普通返回值，或 `RESULT_NULL`（`AltResult(SUCCESS)`） | 正常完成；`RESULT_NULL` 用于 `Callable` 返回 `null` 或 `fork(Runnable)` |
| `FAILED` | `AltResult(FAILED, ex)` | `task.call()` / `run()` 抛出 `Throwable` |

`SubtaskImpl.state()` 就是这三个分支；`get()` / `exception()` 读取 `volatile result` 后再检查状态，因此结果发布后对任意线程可见。

## Lifecycle and State Machine

### Scope State

`state` 只在 owner 线程读写，5 个常量定义在 `StructuredTaskScopeImpl`：

| 常量 | 值 | 进入条件 | 说明 |
| --- | --- | --- | --- |
| `ST_NEW` | 0 | `open()` | 尚未 fork |
| `ST_FORKED` | 1 | 任意一次 `fork()` 后 | 可以继续 fork，必须 `join()` 后才能 `close()` |
| `ST_JOIN_STARTED` | 2 | `join()` 开始 | `fork()` 禁止；`awaitAll()` 可能阻塞 |
| `ST_JOIN_COMPLETED` | 3 | `awaitAll()` 正常返回后 | 即将/正在调用 `joiner.result()` |
| `ST_CLOSED` | 4 | `close()` 完成 | 终态，重复 `close()` 无效 |

状态迁移不能只看正常路径：`join()` 抛 `InterruptedException` 或超时抛 `StructuredTaskScope.TimeoutException` 时，`state` 会**停在 `ST_JOIN_STARTED`（2）**；之后 `fork()` 因 `state > ST_FORKED` 抛 `IllegalStateException`，但 `close()` 不会因“未完成 join”再抛 ISE，因为 `close()` 只在 `s == ST_FORKED` 时抛“Owner did not join after forking”。

另一个容易忽略的分支是 `close()` 在 `ST_FORKED` 上的行为顺序：源码先 `cancel()`，再 `flock.close()` 等完，`state = ST_CLOSED`，**最后**才抛 `IllegalStateException`。也就是说异常并不阻止清理，清理完成后才把“忘了 join”报告出来。

![Scope 与 Subtask 状态机](./img/structuredtaskscope-state-machine-sketch.svg)
<p style="text-align: center;">图 2. Scope 与 Subtask 状态机：scope 的 owner-only 状态从 open 走到 closed；SubtaskImpl 的 volatile result 用 null、普通值、AltResult 三种编码表示 UNAVAILABLE、SUCCESS、FAILED。</p>

### Subtask State and Guard Conditions

`Subtask.State` 三个枚举值来自源码注释和 `SubtaskImpl.state()`：

- `UNAVAILABLE`：未完成、取消后才完成、或 fork 时已取消。
- `SUCCESS`：`task.call()` 正常返回（含返回 `null` 的 `RESULT_NULL`），终态。
- `FAILED`：`task.call()` 抛出 `Throwable`，终态。

`get()` / `exception()` 的校验逻辑需要精确理解，因为旧版页面把它简化为“必须 owner 且 join 后”，实际源码是：

```java
private void ensureJoinedIfOwner() {
    if (Thread.currentThread() == flock.owner() && state <= ST_JOIN_STARTED) {
        throw new IllegalStateException("join not called");
    }
}

@Override
public T get() {
    scope.ensureJoinedIfOwner();
    Object result = this.result;
    if (result instanceof AltResult) {
        if (result == RESULT_NULL) return null;      // SUCCESS + null
    } else if (result != null) {
        return (T) result;                           // SUCCESS + 普通值
    }
    throw new IllegalStateException(
            "Result is unavailable or subtask did not complete successfully");
}
```

- **owner 在 join 前调用**：`state <= ST_JOIN_STARTED` 触发 ISE；在 `join()` 之后（`ST_JOIN_COMPLETED` 或已关闭）不再触发该守卫。
- **非 owner 调用**：`ensureJoinedIfOwner()` 不检查线程，调用方绕过该守卫；若 `result` 已发布且状态为 `SUCCESS`/`FAILED`，可以读到值。这正是 `Joiner.onComplete(subtask)` 能在子任务线程中先判断 `state()` 再调用 `get()`/`exception()` 的实现基础；官方 `@apiNote` 仍要求调用代码只在 joiner 回调里按状态读取，不要在任意线程滥用。
- **状态不匹配**：`result == null`（UNAVAILABLE）、`RESULT_NULL` 上调用 `exception()`、`FAILED` 上调用 `get()`，都会从结果检查分支落到 `IllegalStateException`。

`Subtask.get()` 继承自 `Supplier<T>`，但 `fork(Runnable)` 成功时返回 `null`；若任务返回类型 `T` 本身可为空，需要用 `Subtask.state()` 区分“成功且结果为 null”与“不可用”。

## Opening and Configuration

### Default Configuration

`StructuredTaskScopeImpl.open(joiner, configFunction)` 的流程直接从源码可读：

```java
static <T, R> StructuredTaskScope<T, R> open(
        Joiner<? super T, ? extends R> joiner,
        Function<Configuration, Configuration> configFunction) {
    Objects.requireNonNull(joiner);

    var config = (ConfigImpl) configFunction.apply(ConfigImpl.defaultConfig());
    var scope = new StructuredTaskScopeImpl<T, R>(
            joiner, config.threadFactory(), config.name());

    Duration timeout = config.timeout();
    if (timeout != null) {
        boolean scheduled = false;
        try {
            scope.scheduleTimeout(timeout);
            scheduled = true;
        } finally {
            if (!scheduled) {
                scope.close();  // pop if scheduling timeout failed
            }
        }
    }
    return scope;
}
```

`ConfigImpl` 是 record，三个字段都不可变：

```java
record ConfigImpl(ThreadFactory threadFactory, String name, Duration timeout)
        implements Configuration {
    static Configuration defaultConfig() {
        return new ConfigImpl(Thread.ofVirtual().factory(), null, null);
    }
    public Configuration withThreadFactory(ThreadFactory tf) {
        return new ConfigImpl(Objects.requireNonNull(tf), name, timeout);
    }
    public Configuration withName(String name) {
        return new ConfigImpl(threadFactory, Objects.requireNonNull(name), timeout);
    }
    public Configuration withTimeout(Duration timeout) {
        return new ConfigImpl(threadFactory, name, Objects.requireNonNull(timeout));
    }
}
```

据此可以确认几个旧文章常见的错误口径：

- **默认线程工厂是 `Thread.ofVirtual().factory()`**，每个子任务一个**未命名虚拟线程**；`withThreadFactory(Thread.ofPlatform().factory())` 可以改用平台线程，但此时数量级与阻塞成本回到平台线程模型。
- **`withThreadFactory` 只负责 `newThread(Runnable)`**；`fork()` 里线程返回 `null` 或 `threadFactory.newThread` 抛异常时，分别变为 `RejectedExecutionException` 或原异常，本次 `fork()` 不会执行到 `state = ST_FORKED`（若此前从未 fork，状态仍为 `ST_NEW`）。
- **`defaultConfig` 的 name、timeout 都是 `null`**；未命名作用域在 `ThreadFlock.open((name != null) ? name : Objects.toIdentityString(this))` 中自动获得类名@身份哈希格式的调试名，`toString()` 返回 flock 名。
- **`configFunction` 只对默认配置应用一次**，返回值强制转换为 `ConfigImpl`；返回 `null` 会在访问 `config.threadFactory()` 时抛 NPE，异常会从 `open()` 直接传播，不会创建作用域。
- **`withTimeout` 只做非空校验**，源码没有拒绝负数或零时长；`Duration.ZERO`/负值会被转换成纳秒交给调度器（通常立即到期），业务上应传正值。计时起点是 `open()` 调用 `scheduleTimeout()`，不是 `join()`。

### Timeout Scheduling

```java
private void scheduleTimeout(Duration timeout) {
    assert Thread.currentThread() == flock.owner() && timerTask == null;
    long nanos = TimeUnit.NANOSECONDS.convert(timeout);
    timerTask = ForkJoinPool.commonPool().schedule(() -> {
        if (!cancelled) {
            timeoutExpired = true;
            cancel();
        }
    }, nanos, TimeUnit.NANOSECONDS);
}
```

源码事实：

- 超时任务提交到 **`ForkJoinPool.commonPool()`**（JDK 25 的 FJP 实现了 `ScheduledExecutorService`），不是每个 scope 单独建一个 `ScheduledThreadPoolExecutor`。自定义调度器/隔离 commonPool 时需要注意这一点。
- 定时任务先写 `timeoutExpired = true`，再调用 `cancel()`；`cancel()` 幂等地设置 `cancelled`、`flock.shutdown()`、中断未完成子线程并 `flock.wakeup()` 唤醒 `awaitAll()`。
- `join()` 在 `flock.awaitAll()` 返回后**先检查 `timeoutExpired`**，再 `cancelTimeout()`；因此如果超时任务与最后一个子任务完成竞速，`timeoutExpired` 已被置位时，即使 `threadCount` 已经归零，`join()` 仍会抛 `StructuredTaskScope.TimeoutException`。
- `withTimeout` 是整域预算，不是单子任务预算；要限制单个子任务，需在每个子任务内部处理超时/中断或嵌套一个独立的 scope。
- 定时任务在 `join()` 正常返回前由 `cancelTimeout()` 取消；若 `join()` 抛超时或中断，`try-with-resources` 的 `close()` 会调用 `cancelTimeout()` 取消定时任务，避免泄漏调度任务。

## Fork Path

### Code Path and Short-Circuits

`fork(Callable)` 的主干如下，顺序很关键：

```java
@Override
public <U extends T> Subtask<U> fork(Callable<? extends U> task) {
    Objects.requireNonNull(task);
    ensureOwner();
    ensureNotJoined();

    var subtask = new SubtaskImpl<U>(this, task);   // result == null

    // notify joiner, even if cancelled
    if (joiner.onFork(subtask)) {
        cancel();
    }

    if (!cancelled) {
        Thread thread = threadFactory.newThread(subtask);
        if (thread == null) {
            throw new RejectedExecutionException("Rejected by thread factory");
        }
        try {
            flock.start(thread);
        } catch (IllegalStateException e) {
            // shutdown by another thread, or underlying flock is shutdown due
            // to unstructured use
        }
    }

    // force owner to join
    state = ST_FORKED;
    return subtask;
}
```

逐行要点：

1. **先校验 owner 与未 join**：`ensureNotJoined()` 抛 `IllegalStateException` 时还没有创建 `SubtaskImpl`；`Objects.requireNonNull(task)` 在越界检查之前抛 NPE。
2. **创建 `SubtaskImpl` 时 `result == null`**，即 `UNAVAILABLE`；此时 `get()` / `exception()` 即使由非 owner 调用也会因 `result == null` 抛 ISE。
3. **即使作用域已取消，也会调用 `joiner.onFork(subtask)`**：这保证策略能观察到每一次 fork；若 `onFork` 抛异常，异常从 `fork()` 传播，且不会创建线程，`state` 也不会推进（若这是第一次 fork 则仍为 `ST_NEW`）。若 `onFork` 返回 `true`，会调用 `cancel()`；随后的 `!cancelled` 为 false，线程不会创建。
4. **`!cancelled` 但并发取消**：另一个线程（超时任务或已完成的子任务）可能在检查之后把 `cancelled`/`shutdown` 置位；`flock.start(thread)` 里的 `onStart` 会因 `shutdown` 抛 `IllegalStateException`，`fork` 捕获并忽略它，不向调用者报错。这种竞态下返回的 `Subtask` 是 `UNAVAILABLE`，线程未启动或启动后被中断。
5. **`threadFactory.newThread(subtask)` 返回 null** 抛 `RejectedExecutionException("Rejected by thread factory")`；若工厂本身抛异常，原异常直接传播，`state` 不更新。
6. **线程创建成功后调用 `flock.start(thread)`**，`ThreadFlock.start` 再 `JLA.start(thread, container)`：
   - 对虚拟线程：`VirtualThread.start(ThreadContainer)` 把线程加入容器、继承 ScopedValue 绑定、提交 `runContinuation`；`SubtaskImpl` 作为 `Runnable` 被虚拟线程执行。
   - 对平台线程（自定义工厂）：`Thread.start(ThreadContainer)` 调用 `container.add(this)` → `ThreadFlock.onStart`，然后 `inheritScopedValueBindings(container)`，最后 `start0()`。
7. **最后无论是否真的启动线程，只要没在 `onFork`/`newThread` 抛异常，都会置 `state = ST_FORKED`**；因此 fork 返回的 `Subtask` 需要由 owner 通过 `join()` 汇总，哪怕它根本没起线程（保持 `UNAVAILABLE`）。

`fork(Runnable task)` 只是薄包装：

```java
@Override
public <U extends T> Subtask<U> fork(Runnable task) {
    Objects.requireNonNull(task);
    return fork(() -> { task.run(); return null; });
}
```

所以 `Runnable` 抛出的异常同样进入 `AltResult(FAILED, ex)`，正常完成则写 `RESULT_NULL`，`Subtask.get()` 返回 `null`。

### ScopedValue Binding Check on Start

`ThreadFlock` 在构造时保存绑定快照，启动线程时通过 `Thread.inheritScopedValueBindings(ThreadContainer)` 校验：

```java
void inheritScopedValueBindings(ThreadContainer container) {
    ScopedValueContainer.BindingsSnapshot snapshot;
    if (container.owner() != null
            && (snapshot = container.scopedValueBindings()) != null) {
        Object bindings = snapshot.scopedValueBindings();
        if (currentThread().scopedValueBindings != bindings) {
            throw new StructureViolationException("Scoped value bindings have changed");
        }
        this.scopedValueBindings = bindings;
    }
}
```

含义：

- `open()` 必须与 `fork()` 在同一个 ScopedValue 绑定上下文中；如果 `open()` 之后、`fork()` 之前 owner 通过 `ScopedValue.where(...).run(...)` 改变了绑定栈，`fork()` 启动线程时会抛 `StructureViolationException`（而不是静默让子任务继承新绑定）。
- 子任务线程得到的是 `open()` 时的**同一快照**，不会看到 `open()` 之后 owner 新绑定的值。这是“作用域内的结构化上下文”设计，避免父作用域返回后子任务看到半更新的上下文。
- 该检查发生在 `Thread.start(container)` 中 `container.add(this)` 之后；启动失败时 `Thread.start` 的 `finally` 会 `container.remove(this)`，`ThreadFlock.onExit` 执行计数回退，因此不会留下幽灵线程记录。

## Joiner Strategies

### Built-in Joiners

`Joiner<T, R>` 是函数式接口（`@FunctionalInterface`），核心只有：

```java
interface Joiner<T, R> {
    default boolean onFork(Subtask<? extends T> subtask) { ...; return false; }
    default boolean onComplete(Subtask<? extends T> subtask) { ...; return false; }
    R result() throws Throwable;
}
```

`onFork` / `onComplete` 的返回值是“是否请求取消作用域”；`result()` 在 `join()` 等待结束后于 owner 线程调用，用来产出结果或抛出异常。内置实现都在 `Joiners.java`，工厂方法在 `Joiner` 静态方法上：

| 工厂方法 | `join()` 返回类型 `R` | 取消/抛异常时机 | `Joiners` 实现 |
| --- | --- | --- | --- |
| `awaitAllSuccessfulOrThrow()` | `Void`（`null`） | 任一子任务 `FAILED` 时取消，`result()` 抛第一个失败的异常 | `AwaitSuccessful`，`volatile firstException` + VarHandle CAS |
| `allSuccessfulOrThrow()` | `Stream<Subtask<T>>` | 同上；成功后按 fork 顺序返回全部 `Subtask` | `AllSuccessful`，owner-only `ArrayList` + `volatile firstException` CAS |
| `anySuccessfulResultOrThrow()` | `T` | 任一子任务 `SUCCESS` 即取消；全部失败时 `result()` 抛某个失败异常；没有 fork 时抛 `NoSuchElementException` | `AnySuccessful`，`volatile Subtask<T> subtask` + 状态优先级 CAS |
| `awaitAll()` | `Void`（`null`） | **不取消、不抛**；忽略子任务失败，`result()` 直接返回 `null` | 匿名 `Joiner`，仅实现 `result()` |
| `allUntil(Predicate<Subtask<? extends T>>)` | `Stream<Subtask<T>>` | 谓词在每个子任务完成时求值，返回 `true` 则取消；成功后返回全部（含 `UNAVAILABLE`） | `AllSubtasks`，owner-only `ArrayList` + 谓词 |

`open()` 的默认 joiner 正是 `awaitAllSuccessfulOrThrow()`：

```java
static <T> StructuredTaskScope<T, Void> open() {
    return open(Joiner.awaitAllSuccessfulOrThrow(), Function.identity());
}
```

各实现的源码细节：

**`AwaitSuccessful`**：只记录第一个失败异常，不收集子任务列表；`onComplete` 只在 `FAILED` 且 `firstException == null` 时通过 `FIRST_EXCEPTION.compareAndSet(this, null, subtask.exception())` 抢占第一次失败并返回 `true`（触发取消）；后续并发失败 CAS 失败返回 `false`。`result()` 有异常则抛出，否则返回 `null`。它适合不同返回类型的子任务，通过各自 `Subtask` 取值。

**`AllSuccessful`**：在 `onFork` 里把 `Subtask` 加入 owner-only `ArrayList`（返回 `false`）；`onComplete` 同样 CAS 记录第一个失败并请求取消；`result()` 有失败则抛出，否则 `return subtasks.stream()`。注意列表只在 owner 线程的 `fork()` 里写，所以不是并发容器；`join()` 成功后 owner 在 `joiner.result()` 中返回 stream，stream 的遍历仍在 owner 线程。

**`AnySuccessful`**：用一个 volatile `Subtask<T> subtask` 保存“目前最好的子任务”，状态优先级 `UNAVAILABLE(0) < FAILED(1) < SUCCESS(2)`：

```java
public boolean onComplete(Subtask<? extends T> subtask) {
    Subtask.State state = ensureCompleted(subtask);
    Subtask<T> s;
    while (((s = this.subtask) == null)
            || SUBTASK_STATE_COMPARATOR.compare(s.state(), state) < 0) {
        if (SUBTASK.compareAndSet(this, s, subtask)) {
            return (state == Subtask.State.SUCCESS);
        }
    }
    return false;
}
```

- 先失败的后完成不会取消作用域，因为它只把 `FAILED` 记作候选，让其它子任务仍有机会成功；
- 一旦某个子任务 `SUCCESS`，CAS 把它替换为最佳候选并返回 `true` 触发取消；其他并发成功者看到已有 `SUCCESS` 不比它低，返回 `false`；
- `result()` 若 `subtask == null` 抛 `NoSuchElementException("No subtasks completed")`，这是“没有 fork 任何子任务”的场景；若候选为 `FAILED` 则抛其异常；`SUCCESS` 则返回 `subtask.get()`。
- 注意 `join()` 会把 `result()` 抛出的 `NoSuchElementException` / 失败异常包装成 `FailedException`，并不是 `join()` 直接抛 `NoSuchElementException`。

**`AllSubtasks`（`allUntil`）**：`onFork` 在 owner 线程收集 `Subtask` 到 `ArrayList`；`onComplete` 只调用 `isDone.test(subtask)`，返回 `true` 触发取消；`result()` 返回 `subtasks.stream()`（`Stream` 按 fork 顺序，可能含取消前未完成的 `UNAVAILABLE`）。谓词可能在多个子任务线程中并发执行，必须线程安全；若谓词抛异常，异常从 `onComplete` 冒泡到 `SubtaskImpl.run`，由该子任务线程的 `UncaughtExceptionHandler` 处理，不会转成 `join()` 的 `FailedException`。官方示例 `allUntil(_ -> false)` 等价于等待全部完成且拿回所有 `Subtask`，与 `awaitAll()` 的区别是能检查每个子任务结果。

**`awaitAll`**：没有收集列表，`onComplete` 使用接口默认实现（只校验状态并返回 false），所以永远不取消；`result()` 返回 `null`。它的官方用例是 `acceptLoop` 这类持续 fork 的扇入场景：主线程在 `while` 中不停 `scope.fork(() -> handle(socket))`，每个子任务独立处理连接，某个连接失败不会中断整个循环；作用域只在 owner 线程被中断、关闭或 `close()` 时结束。由于 `join()` 不暴露失败，`awaitAll` 只适合“子任务自行处理失败/副作用”的场景。

### Custom Joiner Contract

需要自定义策略时，实现 `Joiner` 的三点约束：

1. **每个作用域必须新建一个 `Joiner` 实例**，不能跨 scope 共享，也不能在 `close()` 后复用；内置 `awaitAll()` 特意每次 `new Joiner` 也是为了防止状态串用。
2. **`onComplete` 可能被多个子任务线程并发调用**，实现必须线程安全；`onFork` 只由 owner 线程在 `fork()` 中调用，可以安全地读写普通 `ArrayList`，但不要把 `onFork` 的列表读写和 `onComplete` 的并发写混用。
3. **`onFork` / `onComplete` 返回 `true` 表示取消作用域**；`onComplete` 抛出异常会被子任务线程的 uncaught handler 接收，`onFork` 抛出异常则从 `fork()` 传播。`result()` 抛出任何 `Throwable` 都会被 `join()` 捕获并包装为 `StructuredTaskScope.FailedException`（cause 为原异常）。

## Subtask Execution and Result Publication

`SubtaskImpl.run()` 的完整主干：

```java
@Override
public void run() {
    T result = null;
    Throwable ex = null;
    try {
        result = task.call();
    } catch (Throwable e) {
        ex = e;
    }

    // nothing to do if scope is cancelled
    if (scope.isCancelled())
        return;

    if (ex == null) {
        this.result = (result != null) ? result : RESULT_NULL;
    } else {
        this.result = new AltResult(State.FAILED, ex);
    }
    scope.onComplete(this);
}
```

执行顺序的后果：

- **任务异常不会直接杀死子任务线程**：`Throwable`（包括 `Error`）被捕获后写入 `AltResult(FAILED, ex)`，线程正常退出；`scope.onComplete(this)` 才会决定是否取消整个 scope。
- **取消检查在 `task.call()` 之后**：如果 scope 已取消，子任务即使已经计算完结果也直接 `return`，`result` 保持 `null`，`Subtask` 状态永久停在 `UNAVAILABLE`；这对应 javadoc 的“completed after scope was cancelled”。
- **`scope.onComplete(this)` 由子任务线程调用**：`StructuredTaskScopeImpl.onComplete` 先断言 `subtask.state() != UNAVAILABLE`，然后 `if (joiner.onComplete(subtask)) cancel();`。所以 `Joiner.onComplete` 在**子任务线程**执行，而不是 owner 线程；它看到的 `Subtask` 已经写入了 `volatile result`，满足可见性。
- **`onComplete` 抛异常**：异常从 `SubtaskImpl.run()` 传播出线程，触发该线程的 `UncaughtExceptionHandler`；`Subtask` 的 `result` 已写入，但 `Joiner` 可能未完成收集，`join()` 之后 `joiner.result()` 的结果取决于自定义策略是否已记录。
- **`cancel()` 不等待线程结束**：`cancel()` 只做 `shutdown`、`interruptAll()`、`wakeup()` 就返回；被中断的子任务如果响应中断并抛出 `InterruptedException`，由于 `scope.isCancelled()` 为 true，结果被丢弃、`Subtask` 为 `UNAVAILABLE`。真正等待线程退出的是 `close()` 的 `flock.close()`。

## Join, Cancellation, and Timeout

### join() Implementation

```java
@Override
public R join() throws InterruptedException {
    ensureOwner();
    ensureNotJoined();

    state = ST_JOIN_STARTED;
    flock.awaitAll();

    if (timeoutExpired) {
        throw new TimeoutException();          // StructuredTaskScope.TimeoutException
    }
    cancelTimeout();
    state = ST_JOIN_COMPLETED;

    try {
        return joiner.result();
    } catch (Throwable e) {
        throw new FailedException(e);
    }
}
```

`ThreadFlock.awaitAll()` 是 join 的等待底座：

```java
public boolean awaitAll() throws InterruptedException {
    ensureOwner();

    if (getAndSetPermit(false))
        return (threadCount == 0);

    while (threadCount > 0 && !permit) {
        LockSupport.park();
        if (Thread.interrupted())
            throw new InterruptedException();
    }
    clearPermit();
    return (threadCount == 0);
}
```

精确语义：

- `awaitAll()` 返回有两个条件：**`threadCount == 0`**（所有子任务线程已退出），或者 **`permit == true`**（`wakeup()` 被调用，通常来自 `cancel()`）。返回值 `false` 表示因 wakeup 返回且仍有未退出线程；`StructuredTaskScopeImpl.join()` 没有检查这个返回值。
- **`join()` 在取消时提前返回**：任一子任务失败触发 `cancel()` → `wakeup()` 后，`awaitAll()` 即使还有子线程在运行也会返回；`join()` 随后调用 `joiner.result()` 抛 `FailedException`（或返回部分结果）。未退出的子线程由 `close()` 负责等待。
- **`join()` 被中断**：`awaitAll()` 在 park 后检查 `Thread.interrupted()` 并抛出 `InterruptedException`；此时 `state` 停在 `ST_JOIN_STARTED`，`cancelTimeout()` 尚未调用（由后续 `close()` 清理）。
- **超时**：`timeoutExpired` 为 true 时抛 `StructuredTaskScope.TimeoutException`；该类型是 `StructuredTaskScope` 的嵌套类，**extends RuntimeException**，不是 `java.util.concurrent.TimeoutException`，**不需要** `catch (java.util.concurrent.TimeoutException)`。抛超时后 `state` 同样停在 `ST_JOIN_STARTED`，后续 `close()` 会取消定时任务并等待线程。
- **`joiner.result()` 抛任何 `Throwable`**（含 `Error`、`InterruptedException`、`FailedException`）都被 `catch (Throwable e)` 包装为 `new FailedException(e)`；`FailedException` 也是 `RuntimeException`，原始失败异常在 `getCause()`。因此调用者通常写 `catch (StructuredTaskScope.FailedException e)` 并检查 cause，而不是直接 catch 业务异常。
- 成功返回时 `state = ST_JOIN_COMPLETED`；此后 `Subtask.get()` / `Subtask.exception()` 在 owner 线程上被允许（`ensureJoinedIfOwner()` 的 `state <= ST_JOIN_STARTED` 不再成立）。

`join()` 与 `awaitAll()` 的等待责任划分可以汇总为：

| 场景 | `join()` 是否返回 | `close()` 是否继续等待 |
| --- | --- | --- |
| 所有子任务正常完成 | 是，`threadCount == 0` | 否（无存活线程） |
| 任一子任务失败触发取消 | 是，`wakeup()` 唤醒；可能仍有线程 | 是，`flock.close()` 等 `threadCount` 归零 |
| owner 被中断 | 否，抛 `InterruptedException` | 是，`close()` 取消并等完 |
| 超时到期 | 否，抛 `StructuredTaskScope.TimeoutException` | 是，`close()` 取消并等完 |
| `fork` 后未 `join` 就退出 try 块 | 否（未调用） | 是，先取消并等完，最后抛 ISE |

### cancel()

```java
private void cancel() {
    if (!cancelled && CANCELLED.compareAndSet(this, false, true)) {
        flock.shutdown();          // 阻止新线程 onStart 成功
        interruptAll();            // 中断除当前线程外的所有 flock 线程
        flock.wakeup();            // 置 permit 并 unpark owner
    }
}
```

- **幂等**：只有第一次 `CANCELLED.compareAndSet(false, true)` 成功者执行后续动作；`isCancelled()` 直接返回 `volatile cancelled` 或取消过程中的快照，所以返回 `true` 时未完成子线程可能仍在运行。
- **`flock.shutdown()` 先于中断**：`shutdown = true` 后，新线程的 `onStart` 会抛 ISE 并回滚；`fork()` 中因并发 shutdown 产生的 ISE 被吞掉，从而保证取消后的 fork 不会启动新线程。
- **`interruptAll()`**：遍历 `flock.threads()`，过滤 `t != Thread.currentThread()` 后逐个 `interrupt()`，并吞掉每个线程 interrupt 抛出的 `Throwable`。如果 `cancel()` 是在子任务线程的 `onComplete` 里触发，当前子任务线程不中断自己（它即将从 `run()` 返回）；如果是在超时线程里触发，则中断全部子任务线程。
- **`flock.wakeup()`**：如果 owner 已经在 `awaitAll()` park，会被 `unpark`；如果还没进入 `awaitAll()`，`permit` 先被置 true，下一次 `awaitAll()` 入口看到 `getAndSetPermit(false)` 为 true 就立即返回。这也避免了“取消发生在 fork 与 join 之间”时丢失唤醒。若当前调用者就是 owner（例如 owner 在 `close()` 里触发 `cancel()`），`wakeup()` 只置 `permit`，不会 `unpark` 自己。
- **取消 ≠ 终止**：取消通过 `Thread.interrupt()` 协作完成；不检查中断的 CPU 计算、忽略中断的阻塞调用会继续执行，直到自行返回或到达检查点。此时 `Subtask` 可能已经被写成 `FAILED`（如果异常在取消前发生）或保持 `UNAVAILABLE`，由 `close()` 等待线程真正退出后作用域才能离开 try 块。

### Timeout Race and Scope Close

- `scheduleTimeout` 在 `open()` 里调用；若 `open()` 返回前配置函数或定时任务调度异常，`finally` 中的 `scope.close()` 会弹出 `ThreadFlock` 的容器，避免作用域栈留下未配对的节点。
- `join()` 里 `timeoutExpired` 检查在 `cancelTimeout()` 之前：如果超时到期置位，`join()` 抛 `StructuredTaskScope.TimeoutException` 时不会先取消 timerTask；后续 `close()` 走 `s < ST_JOIN_COMPLETED` 分支会 `cancel()` + `cancelTimeout()` 补齐。
- `close()` 里 `cancelTimeout()` 只在 `s < ST_JOIN_COMPLETED` 时调用；如果 `join()` 成功进入 `ST_JOIN_COMPLETED`，`timerTask` 已经在 `join()` 中取消；如果 `join()` 从未调用（`ST_FORKED`），`close()` 会取消它。

## Close and Structural Guarantees

`StructuredTaskScopeImpl.close()`：

```java
@Override
public void close() {
    ensureOwner();
    int s = state;
    if (s == ST_CLOSED) {
        return;
    }

    // cancel the scope if join did not complete
    if (s < ST_JOIN_COMPLETED) {
        cancel();
        cancelTimeout();
    }

    // wait for stragglers
    try {
        flock.close();
    } finally {
        state = ST_CLOSED;
    }

    // throw ISE if the owner didn't join after forking
    if (s == ST_FORKED) {
        throw new IllegalStateException("Owner did not join after forking");
    }
}
```

逐条对应源码：

- **owner-only、幂等**：非 owner 调用 `ensureOwner()` 抛 `WrongThreadException`；`ST_CLOSED` 直接返回，重复 `close()` 不会重复抛异常。
- **`s < ST_JOIN_COMPLETED`（`NEW` / `FORKED` / `JOIN_STARTED`）**：`cancel()` 幂等取消作用域并中断未完成子线程，`cancelTimeout()` 取消定时任务。这意味着 `join()` 因为 `InterruptedException` 或超时提前退出后，`close()` 仍会取消并等待。
- **`flock.close()` 等待所有线程**：`ThreadFlock.close()` 先置 `shutdown = true`，然后循环 `while (threadCount > 0) LockSupport.park()`；期间若 owner 被中断只记录 `interrupted` 标志并继续等，最后在 `finally` 中恢复中断位。因此 `close()` 不会因为二次中断而提前放弃等待。
- **`container.close()` 与结构化违规**：`flock.close()` 在最后的 `finally` 中调用 `container.close()`，即 `popForcefully()` + 注销容器；若 owner 的作用域栈顶不是本容器（例如嵌套的子 scope 未关闭），`popForcefully()` 会尝试按逆序关闭上面的嵌套 flock，最后 `atTop == false` 时抛 `StructureViolationException`。
- **`ST_FORKED` 的未 join 异常**：先完成取消、等待和 `state = ST_CLOSED`，然后才抛 `IllegalStateException("Owner did not join after forking")`；因此异常不会留下未清理线程。
- **作用域嵌套的生命周期**：`ThreadFlock` 的 `ThreadContainerImpl.tryClose()` 供外层 `popForcefully()` 调用：若嵌套 flock 尚未 `closing`，设置 `closing = true` 后调用 `flock.close()` 并注销容器；之后再关闭外层。嵌套作用域里 fork 的线程属于子 flock，外层 flock 的 `containsThread` 也把它们视为包含，保证外层关闭时能够级联关闭。
- **线程终止时的兜底**：如果 owner 线程没有关闭自己打开的作用域就终止，线程终止流程会触发其拥有的作用域按创建逆序关闭；这可能延迟线程终止（因为要等待子任务线程退出）。因此仍然要求在方法内部用 try-with-resources 显式关闭作用域，不要依赖线程退出兜底。
- **`ScopedValue` 绑定违规**：如果 `open()` 之后 owner 绑定了新的 ScopedValue，`close()` 时容器栈可能不在顶部，或 `inheritScopedValueBindings` 在启动时检查到快照不一致，都会抛出 `StructureViolationException`。这是结构化约束的强制执行，不是可忽略的警告。

![Fork、取消与 join/close 主流程](./img/structuredtaskscope-fork-cancel-join-sketch.svg)
<p style="text-align: center;">图 3. fork / run / cancel / join / close 主流程：cancel 只负责置标志、阻止新线程、中断并唤醒 join；close 才等待 threadCount 归零并负责弹出作用域栈与报告结构违规。</p>

## LTS Differences and Preview Status

| 版本 | JEP | 状态与关键差异 |
| --- | --- | --- |
| 19 | 428 | Incubator：`StructuredTaskScope` 首次出现在 `jdk.incubator.concurrent` |
| 20 | 437 | 第二轮孵化：仍在孵育模块 |
| 21 | 453 | 首次预览：移入 `java.util.concurrent`；`fork` 返回 `Subtask`，不再是 `Future` |
| 22 / 23 / 24 | 462 / 480 / 499 | 第二～四次预览：`ShutdownOnFailure` / `ShutdownOnSuccess` 等旧策略类仍在历史上出现 |
| 25 | **505** | 第五次预览（本文基线）：公开 API 改为 `open(Joiner, configFunction)` 静态工厂；新增 `Joiner`、`Configuration`；旧策略类移除；超时通过 `Configuration.withTimeout` 配置，并改由 `ForkJoinPool.commonPool().schedule` 驱动 |
| 26 / 27 | 525 / 533 | 后续预览轮次（非本文基线，细节以对应 JDK 源码为准） |
| 未来 | 543 | 计划转正的版本（JDK 28 目标；届时 `--enable-preview` 要求可能变化） |

预览期的实际影响：

- 编译和运行都要加 `--enable-preview`；`javac --release 25 --enable-preview` 生成的 class 文件带 preview 标记，运行时必须用同版本 JDK 加 `--enable-preview` 才能加载。
- 预览 API **不保证后续版本二进制兼容**：JDK 25 源码中 `ShutdownOnFailure.java` 等旧类已经不存在；依赖 JDK 21～24 代码的示例在 JDK 25 上无法编译，需要迁移到 `Joiner` 工厂。
- 预览 API 不应作为公开库签名暴露，内部使用也应集中在适配层，方便升级时替换 API。

## Summary

- **结构**：`StructuredTaskScope<T,R>` 是 sealed preview interface，实现为 `StructuredTaskScopeImpl`；核心状态是 owner-only `state`（`ST_NEW..ST_CLOSED`）、volatile `cancelled` / `timeoutExpired`，线程管理委托给 `ThreadFlock`，结果由 `SubtaskImpl` 的 `volatile Object result` 承载。
- **状态机**：`open` → `fork` 到 `ST_FORKED` → `join` 到 `ST_JOIN_STARTED` → `awaitAll` 返回并调用 `joiner.result()` 到 `ST_JOIN_COMPLETED` → `close` 到 `ST_CLOSED`；join 抛中断/超时时 state 停在 `ST_JOIN_STARTED`，close 仍会清理；fork 后不 join 直接 close 会在清理完成后抛 `IllegalStateException`。
- **Subtask**：`UNAVAILABLE`（`result == null`）、`SUCCESS`（值或 `RESULT_NULL`）、`FAILED`（`AltResult(FAILED, ex)`）；`SubtaskImpl.run()` 捕获所有 `Throwable`，但先检查 `scope.isCancelled()`，取消后完成会丢弃结果并保持 `UNAVAILABLE`。
- **Joiner**：默认 `awaitAllSuccessfulOrThrow`；`allSuccessfulOrThrow` 返回 `Stream<Subtask<T>>`，`anySuccessfulResultOrThrow` 只取首个成功（全部失败抛某个失败异常、无 fork 抛 `NoSuchElementException`，均被 `join()` 包成 `FailedException`），`awaitAll` 不取消不抛，`allUntil` 用谓词决定取消。
- **取消与等待**：`cancel()` = CAS `cancelled` + `flock.shutdown()` + `interruptAll()` + `flock.wakeup()`；`join()` 在取消/超时/中断时可能先返回或抛异常，`close()` 才通过 `ThreadFlock.close()` 等 `threadCount == 0` 并恢复中断位。
- **超时**：`withTimeout` 从 `open()` 起算，由 `ForkJoinPool.commonPool().schedule` 驱动；超时抛 `StructuredTaskScope.TimeoutException`（嵌套 RuntimeException），不是 `java.util.concurrent.TimeoutException`；`FailedException` 包装 `joiner.result()` 抛出的任何 `Throwable`。
- **结构化保证**：`ThreadFlock` 把作用域压入 owner 的 `StackableScope` 栈，启动线程前校验 ScopedValue 快照；嵌套作用域未关闭时外层 close 会逆序关闭嵌套并抛 `StructureViolationException`；owner 线程终止时的兜底关闭可能延迟线程终止。

## Pitfalls Checklist

- **一定要 try-with-resources 包裹 scope**：只调用 `join()` 不 `close()`，或者异常路径绕过 close，会让子任务线程继续运行并可能泄漏；JDK 25 的 `StructuredTaskScope` 是 `AutoCloseable`，`close()` 才是等待全部线程退出的保证。注意 `close()` 会等待子任务结束，长时间不响应中断的任务会阻塞调用者。
- **fork 后必须 join，即使不需要结果**：`fork` 之后没有尝试 `join()` 就 `close()`，`close()` 会先取消并等待，然后在完成清理后抛 `IllegalStateException`。不要用 `scope.fork(...)` 写“发射后不管”的后台任务；这种语义应该使用 `awaitAll()` 的扇入模式或独立 executor。
- **join() 返回/抛异常不代表所有子线程已退出**：失败触发取消时 `cancel()` 的 `wakeup()` 会提前唤醒 `awaitAll()`，`join()` 抛 `FailedException`（`awaitAll`/`allUntil` 等不抛异常的策略可能正常返回）；未完成任务由接下来的 `close()` 等待。不要在没有 close 的情况下捕获 `FailedException` 后继续假设后台没有运行中的任务。
- **超时异常是 `StructuredTaskScope.TimeoutException`**：它是嵌套的 unchecked 异常，`catch (java.util.concurrent.TimeoutException)` 捕获不到；超时后 `state` 仍为 `ST_JOIN_STARTED`，不要再次 `join()`，直接离开 try 块让 `close()` 清理。
- **业务异常在 `FailedException.getCause()` 里**：`join()` 会把 `joiner.result()` 抛出的任何 `Throwable` 包成 `FailedException`；`awaitAllSuccessfulOrThrow` / `allSuccessfulOrThrow` 的失败原因、`anySuccessfulResultOrThrow` 全部失败的异常、`allUntil` 谓词外的业务异常都要看 cause。`InterruptedException` 是唯一直接以 checked 异常从 `join()` 抛出的等待中断。
- **`Subtask.get()` 的调用时机与线程**：owner 在 `join()` 之前调用会抛 ISE；`Joiner.onComplete` 在子任务线程里运行，应先检查 `subtask.state() == SUCCESS/FAILED` 再调用 `get()`/`exception()`；`UNAVAILABLE` 上调用两者都会抛 ISE，不要用 `get()` 的返回值 `null` 判断失败。
- **取消是协作式中断，不是强制终止**：`cancel()` / 超时 / owner 中断只调用 `Thread.interrupt()`；死循环、忽略中断的 I/O 或不可中断 native 调用会让 `close()` 一直等待。子任务应响应中断、在阻塞调用处传播 `InterruptedException`，必要时使用可中断的 I/O。
- **下游资源仍需显式限流**：`newVirtualThreadPerTaskExecutor` 和 scope 默认每个子任务一个虚拟线程，`fork` 无界；数据库连接、HTTP 连接、文件描述符需要 `Semaphore` 或有界资源池兜底，不能期望“子任务数量有限”来自动限流；虚拟线程不会加速 CPU 计算。
- **`withTimeout` 是整域预算，不是单任务超时**：它从 `open()` 开始计时，作用于整个 scope 的 join；`Duration` 未校验正负，不要传零或负值；需要每任务超时应在任务内部处理或用独立嵌套 scope。
- **`ThreadFactory` 与 ScopedValue 的约束**：默认是未命名虚拟线程；自定义工厂返回 `null` 会在 `fork` 抛 `RejectedExecutionException`，工厂抛异常会直接传播且不更新 `state`。`open()` 之后改变 ScopedValue 绑定再 `fork()` 会抛 `StructureViolationException`；`fork` 的线程继承 `open()` 时快照。
- **自定义 Joiner 不能复用，且必须线程安全**：`onComplete` 会被多个子任务线程并发调用；一个 `Joiner` 只能绑定一个 scope，不能缓存成静态常量或跨 scope 复用。`onFork` / `onComplete` 返回 `true` 会触发取消；谓词/回调抛异常走子任务线程的 uncaught handler，而不是 `join()` 的 `FailedException`。
- **不要在非 owner 线程调用 scope 方法**：`fork` / `join` / `close` 只能 owner 调用，否则 `WrongThreadException`；子任务线程只应通过传入的 `Subtask` 或外部并发结构交互，不要试图从子任务里关闭 scope。

## Links

- [VirtualThread](/docs/CS/Java/JDK/Concurrency/VirtualThread.md) — 子任务默认承载：虚拟线程的 mount/unmount 与调度
- [ScopedValues](/docs/CS/Java/JDK/Concurrency/ScopedValues.md) — 作用域开启时捕获快照并在子任务中传播只读绑定
- [CompletableFuture](/docs/CS/Java/JDK/Concurrency/Future.md) — 非结构化异步编排与取消语义对照
- [Concurrency](/docs/CS/Java/JDK/Concurrency/Concurrency.md) — 并发总览与并发工具选择
- [Thread](/docs/CS/Java/JDK/Concurrency/Thread.md) — 平台线程的中断、join 与容器机制
- [Loom](/docs/CS/Java/JDK/Loom.md) — Project Loom 三件套总览

## References

1. [JEP 505: Structured Concurrency (Fifth Preview)](https://openjdk.org/jeps/505)
2. [JEP 453: Structured Concurrency (Preview)](https://openjdk.org/jeps/453)
3. [JEP 543: Structured Concurrency](https://openjdk.org/jeps/543)
4. [StructuredTaskScope (Java 25 API)](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/StructuredTaskScope.html)
5. [JDK 25 StructuredTaskScope.java 源码（jdk-25.0.5-ga）](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/java.base/share/classes/java/util/concurrent/StructuredTaskScope.java)
6. [JDK 25 StructuredTaskScopeImpl.java 源码（jdk-25.0.5-ga）](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/java.base/share/classes/java/util/concurrent/StructuredTaskScopeImpl.java)
7. [JDK 25 Joiners.java 源码（jdk-25.0.5-ga）](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/java.base/share/classes/java/util/concurrent/Joiners.java)
8. [JDK 25 ThreadFlock.java 源码（jdk-25.0.5-ga）](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/java.base/share/classes/jdk/internal/misc/ThreadFlock.java)
