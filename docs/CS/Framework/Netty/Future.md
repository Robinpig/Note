## Introduction

Netty 的 I/O 全是异步的：`bind` / `connect` / `write` 立刻返回一个「结果占位符」，真正的完成状态稍后由 EventLoop 线程写入。这个占位符就是 Future，Netty 在它之上做了两件事——补齐 JDK `Future` 的短板，以及把「读结果」和「写结果」拆成两个接口。

`java.util.concurrent.Future` 只能阻塞在 `get()` 上，既无法区分「完成但失败」与「被取消」，也无法在完成时自动触发回调。Netty 的 `Future` 因此加了 `isSuccess()` / `cause()` 表达三态结果，并用 `addListener` 把「等」变成「注册」，避免业务线程 park 在 EventLoop 上。

可写的另一半交给 `Promise`：只有它提供 `setSuccess` / `setFailure`。所以 transport 内部用 `Promise` 写结果，对外 API 一律声明成只读的 `Future`——用户拿不到写入口，也就伪造不了完成状态。

阅读顺序：先看清接口分工，再看实现类怎么用**一个字段**表达全部状态，然后是监听器通知的两条路径（同步回调与投递），最后是阻塞等待与 `ChannelPromise` 的差异。

## Future and Promise

### Read Side and Write Side

三个接口一层套一层：

| 接口 | 能力 | 谁用 |
| :--- | :--- | :--- |
| `Future<V>` | 只读：状态、原因、监听器、阻塞等待 | 所有调用方 |
| `Promise<V>` | 只读 + `setSuccess` / `setFailure` / `setUncancellable` | transport 内部 |
| `ChannelFuture` / `ChannelPromise` | 上面两者 + `channel()` | channel 相关操作 |

`Promise` 有一个容易被忽略的方法 `setUncancellable()`：它把状态从 `null` 改成 `UNCANCELLABLE`，**从此 `cancel()` 再也换不动它**，但 `isDone()` 仍然是 `false`。用途是「这条操作已经开始执行，取消已经没有意义，但我还没结果」——典型是 `write` 已经交给内核。

### Listeners

`Future` 的监听器全部是 `GenericFutureListener`，`operationComplete(Future)` 是唯一回调。两种常见写法：`future.addListener(ChannelFutureListener.CLOSE)` 直接把常量挂上去，或者 `future.addListener(f -> { if (!f.isSuccess()) log.warn("failed", f.cause()); })` 写成 lambda。

`Future` 接口本身提供 `addListener` / `addListeners` / `removeListener` / `removeListeners`，**注册在完成之后仍然有效**——`addListener` 内部会检查 `isDone()`，已完成就直接触发通知，不会漏。

## DefaultPromise

<div style="text-align: center;">

![promise 的状态编码与两条 CAS 路径](./img/promise-state.svg)

</div>

<p style="text-align: center;">图 1. 状态编码与迁移：上面一行是三种起点，中间一行是两条 CAS 路径，最后一行是完成之后监听器在哪个线程跑。</p>

### One Field

`DefaultPromise` 的全部状态压在一个 `volatile Object result` 上，用**哨兵对象**区分语义：

```java
    private static final int MAX_LISTENER_STACK_DEPTH = Math.min(8,
            SystemPropertyUtil.getInt(PROPERTY_MAX_LISTENER_STACK_DEPTH, 8));
    @SuppressWarnings("rawtypes")
    private static final AtomicReferenceFieldUpdater<DefaultPromise, Object> RESULT_UPDATER =
            AtomicReferenceFieldUpdater.newUpdater(DefaultPromise.class, Object.class, "result");
    private static final Object SUCCESS = new Object();
    private static final Object UNCANCELLABLE = new Object();
    private static final CauseHolder CANCELLATION_CAUSE_HOLDER = new CauseHolder(
            StacklessCancellationException.newInstance(DefaultPromise.class, "cancel(...)"));
    private static final StackTraceElement[] CANCELLATION_STACK = CANCELLATION_CAUSE_HOLDER.cause.getStackTrace();
```

| `result` 的实际值 | 含义 | `isDone()` |
| :--- | :--- | :--- |
| `null` | 未完成、可取消 | `false` |
| `UNCANCELLABLE` | 未完成、不可取消 | `false` |
| `SUCCESS` | 成功，且结果为 `null` | `true` |
| 业务值 `V` | 成功，带着结果 | `true` |
| `CauseHolder` | 失败或被取消 | `true` |

**为什么要 `SUCCESS` 这个哨兵**：`setSuccess(null)` 和「还没完成」在字段上都是 `null`，没有哨兵就没法区分。这是「用一个字段表达多状态」的经典取舍——省一个字段，代价是每次读都要做一次分支判断。

### Completing

三条完成路径收敛到同一个 CAS：

```java
    private boolean setSuccess0(V result) {
        return setValue0(result == null ? SUCCESS : result);
    }

    private boolean setFailure0(Throwable cause) {
        return setValue0(new CauseHolder(checkNotNull(cause, "cause")));
    }

    private boolean setValue0(Object objResult) {
        if (RESULT_UPDATER.compareAndSet(this, null, objResult) ||
            RESULT_UPDATER.compareAndSet(this, UNCANCELLABLE, objResult)) {
            if (checkNotifyWaiters()) {
                notifyListeners();
            }
            return true;
        }
        return false;
    }
```

- **两条 CAS 覆盖了所有合法起点**：从 `null`（尚未定状态）或从 `UNCANCELLABLE`（已承诺不可取消）。终态之间没有任何迁移路径，所以第二次 `setSuccess` 必然失败
- **`setSuccess` 与 `trySuccess` 的唯一差别**：前者在 CAS 失败时抛 `IllegalStateException`，后者返回 `false`。底层完全相同
- **CAS 成功之后才通知**：`checkNotifyWaiters()` 同时做两件事——唤醒阻塞的 waiter、返回「有没有监听器」。返回 `false` 就跳过通知，省掉一次无谓的投递

### Cancellation

`cancel()` 是特例，它不构造异常，而是塞一个**共享的** `CANCELLATION_CAUSE_HOLDER`：

```java
    @Override
    public boolean cancel(boolean mayInterruptIfRunning) {
        if (RESULT_UPDATER.compareAndSet(this, null, CANCELLATION_CAUSE_HOLDER)) {
            if (checkNotifyWaiters()) {
                notifyListeners();
            }
            return true;
        }
        return false;
    }
```

`mayInterruptIfRunning` 参数被完全忽略（javadoc 里明写 `this value has no effect in this implementation`）——Netty 的异步操作没有「中断正在跑的任务」这个概念，取消只是把状态置成已取消。

真正的异常对象是**惰性生成**的，只在有人问 `cause()` 时创建：

```java
    private Throwable cause0(Object result) {
        if (!(result instanceof CauseHolder)) {
            return null;
        }
        if (result == CANCELLATION_CAUSE_HOLDER) {
            CancellationException ce = new LeanCancellationException();
            if (RESULT_UPDATER.compareAndSet(this, CANCELLATION_CAUSE_HOLDER, new CauseHolder(ce))) {
                return ce;
            }
            result = this.result;
        }
        return ((CauseHolder) result).cause;
    }
```

也就是说：

- **取消本身不抓栈**：`StacklessCancellationException` 的 `fillInStackTrace()` 被覆写成空实现，类初始化时只抓一次栈
- **取消本身不建异常对象**：先放共享 holder，被问到才换成每条 promise 自己的 `LeanCancellationException`，而这个异常又把栈替换成共享的 `CANCELLATION_STACK`
- 代价是「取消路径零分配」，收益在大量超时取消的连接上非常明显

### get and getNow

```java
    @SuppressWarnings("unchecked")
    @Override
    public V getNow() {
        Object result = this.result;
        if (result instanceof CauseHolder || result == SUCCESS || result == UNCANCELLABLE) {
            return null;
        }
        return (V) result;
    }
```

`getNow()` **不阻塞、不抛异常**，失败或被取消都返回 `null`——这是「拿快照」的语义。要区分「成功但结果就是 null」与「失败」，必须另查 `isSuccess()` / `cause()`。

`get()` 则按 JDK 契约抛：取消 → `CancellationException`，失败 → `ExecutionException`，`SUCCESS` / `UNCANCELLABLE` → 返回 `null`。

## Listener Notification

### Where

监听器在哪个线程跑，由 `executor()` 决定，规则只有两条：

```java
    private void notifyListeners() {
        EventExecutor executor = executor();
        if (executor.inEventLoop()) {
            final InternalThreadLocalMap threadLocals = InternalThreadLocalMap.get();
            final int stackDepth = threadLocals.futureListenerStackDepth();
            if (stackDepth < MAX_LISTENER_STACK_DEPTH) {
                threadLocals.setFutureListenerStackDepth(stackDepth + 1);
                try {
                    notifyListenersNow();
                } finally {
                    threadLocals.setFutureListenerStackDepth(stackDepth);
                }
                return;
            }
        }

        safeExecute(executor, new Runnable() {
            @Override
            public void run() {
                notifyListenersNow();
            }
        });
    }
```

- **已在 EventLoop 且递归深度 < 8**：当场同步回调，省一次任务投递
- **否则**：`safeExecute` 投递到该 executor，异步跑

递归深度记在 `InternalThreadLocalMap.futureListenerStackDepth()` 上，**不是 ThreadLocal**。原因是监听器里常常再 `addListener`，形成「完成 → 回调 → 又完成」的链；没有上限就是栈溢出。上限默认 8，可读系统属性：

```java
    public static final String PROPERTY_MAX_LISTENER_STACK_DEPTH = "io.netty.defaultPromise.maxListenerStackDepth";
```

注意 `Math.min(8, 属性值)`——**属性只能往下调，不能往上放开**。想彻底避开递归就设成 1，所有回调都变成投递。

### Failure of Delivery

```java
    private static void safeExecute(EventExecutor executor, Runnable task) {
        try {
            executor.execute(task);
        } catch (Throwable t) {
            rejectedExecutionLogger.error("Failed to submit a listener notification task. Event loop shut down?", t);
        }
    }
```

投递失败只记日志、**不抛**。这条兜底的必要性在于：promise 往往在 EventLoop 关闭过程中完成，此时 executor 已经拒收任务，抛出去会让完成方（常常是 `close()` 路径）连带失败。日志用的是独立的 `DefaultPromise.rejectedExecution` logger，便于单独过滤。

### Why `InternalThreadLocalMap`

深度计数在每个回调里都要读写一次，用 JDK `ThreadLocal` 会带哈希探测和 `ThreadLocalMap` 的开销。Netty 把它塞进 `InternalThreadLocalMap`——一个按**下标**寻址的线程本地数组（见 [FastThreadLocal](/docs/CS/Framework/Netty/FastThreadLocal.md)）。这也是为什么 `Future` 的性能讨论经常要扯到线程本地存储。

## Waiting

`sync()` / `await()` 是阻塞等待，两者只差「失败时抛不抛」：

- `await()` 只等，返回 `this`，失败不抛
- `sync()` 等完调 `rethrowIfFailed()`，把 `cause()` 重新抛出来

`rethrowIfFailed` 有一处细节：抛之前会给原因**挂一个 suppressed** ——

```java
        if (!(cause instanceof CancellationException) && cause.getSuppressed().length == 0) {
            cause.addSuppressed(new CompletionException("Rethrowing promise failure cause", null));
        }
```

目的是让日志里能看出「这个异常是从 `sync()` 重新抛出来的」，而不是原始失败点。

### Deadlock Guard

在 EventLoop 线程上阻塞等待自己，是必死的死锁，所以 `DefaultPromise` 直接拒绝：

```java
    protected void checkDeadLock() {
        EventExecutor e = executor();
        if (e != null && e.inEventLoop()) {
            throw new BlockingOperationException(toString());
        }
    }
```

`await` / `sync` 入口都会调到它。**这条检查只判「当前线程是不是这个 promise 的 executor 线程」**，跨 EventLoop 的互相等待它管不了——例如 A 的 loop 线程等 B 的 promise，而 B 的 loop 线程又在等 A，两个 `checkDeadLock` 都不会报。

### Waiters

阻塞等待用的是最朴素的 `synchronized` + `wait/notify`，不是 `Condition`：

```java
    private synchronized boolean checkNotifyWaiters() {
        if (waiters > 0) {
            notifyAll();
        }
        return listener != null || listeners != null;
    }
```

- `waiters` 是个 `int` 计数，`incWaiters` 在超过 `Short.MAX_VALUE` 时直接抛 `IllegalStateException("too many waiters")`——上限来自「一个 promise 不该有几千个线程等」这个假设
- `notifyAll` 而不是 `notify`：wait 的线程各自重新检查 `isDone()`，不存在「唤醒错人」的公平性问题
- 返回值的双重用途是省一次加锁：**同一个 `synchronized` 块里既唤醒 waiter，又告诉调用方要不要发通知**

## DefaultChannelPromise

`DefaultChannelPromise` 是 `DefaultPromise` 在 channel 维度的子类，差异只有两点。

### Executor Fallback

```java
    @Override
    protected EventExecutor executor() {
        EventExecutor e = super.executor();
        if (e == null) {
            return channel().eventLoop();
        } else {
            return e;
        }
    }
```

单参构造器不传 executor，于是**监听器默认跑在 channel 自己的 EventLoop 上**。这个回退把「promise 属于哪个 channel」和「回调在哪个线程」绑在一起，也是 `checkDeadLock` 能生效的前提——在 channel 的 loop 里 `sync()` 会直接抛 `BlockingOperationException`。

### Fluent Return Types

所有方法都覆写一遍，只为把返回类型从 `Promise<Void>` 收窄成 `ChannelPromise`，从而支持链式调用：

```java
    @Override
    public ChannelPromise addListener(GenericFutureListener<? extends Future<? super Void>> listener) {
        super.addListener(listener);
        return this;
    }
```

`ChannelFuture` / `ChannelPromise` 都是 `Void` 结果类型——channel 操作的「结果」是「有没有成功」，不是返回值。

## PromiseCombiner

多个 promise 合成一个，用于「等 N 个操作都完成」：

- `add(Future)` / `addAll(...)`：登记被观察的 future，任一失败就立刻让聚合 promise 失败
- `finish(Promise)`：在**所有**登记项完成后把结果写进聚合 promise
- 必须构造时传 `EventExecutor`（无参构造器已 `@Deprecated`，退化为 `ImmediateEventExecutor.INSTANCE`）
- `finish()` 必须在那个 executor 线程里调用，否则抛 `IllegalStateException("Must be called from EventExecutor thread")`

`ImmediateEventExecutor` 适合「已经在目标线程上」的场景；跨线程聚合时必须显式给出与会话一致的 executor。

## ProgressivePromise

`ProgressivePromise` 多一个 `setProgress(long progress, long total)`，用于大文件传输 / HTTP 分块这类可报告进度的操作。它在 `Promise` 之上叠加 `ProgressiveFuture` 的 `addListener(GenericFutureListener<? extends Future<? super V>>)` 重载，语义与普通监听器相同，只是可能被多次触发（每次进度变化）。

## Pitfalls

- **以为 `getNow()` 能拿失败原因**：失败、取消、`SUCCESS` 三种情况它都返回 `null`，必须配 `isSuccess()` / `cause()`
- **在 EventLoop 里 `sync()`**：`BlockingOperationException` 会立刻抛出；写 handler 时应该用 `addListener` 而不是 `sync`
- **跨 EventLoop 互等**：`checkDeadLock` 只检查自己那个 executor，两个 loop 互相 `sync` 就是真死锁
- **监听器里做重活**：同步回调路径意味着业务代码跑在 EventLoop 线程上，一次慢查询能拖住整条连接
- **监听器里再 `addListener` 形成长链**：深度 8 以内全是同步递归，超过才投递；递归里持有大对象容易把栈压爆
- **`setUncancellable()` 之后还指望 `cancel()` 生效**：`UNCANCELLABLE` 不是终态但 `cancel` 换不动它，返回值是 `false`
- **对已完成 promise 反复 `addListener`**：每次都会立即通知，注册监听器本身成了开销
- **`PromiseCombiner.finish()` 在错误线程调用**：`Must be called from EventExecutor thread` 是硬抛，不是日志

## Version Changes

| 变化 | 说明 |
| :--- | :--- |
| 监听器深度记在 `InternalThreadLocalMap` | 不再为每个回调付 `ThreadLocal` 探测成本 |
| `PROPERTY_MAX_LISTENER_STACK_DEPTH` 成为 public 常量 | 深度上限可配且只能调小 |
| 取消改为共享 holder + 惰性异常 | 取消路径零栈捕获、零对象分配 |
| `PromiseCombiner` 强制构造传 executor | 无参构造器标记 `@Deprecated` |

## Links

- [Netty](/docs/CS/Framework/Netty/Netty.md)
- [Channel](/docs/CS/Framework/Netty/Channel.md)
- [ChannelHandler](/docs/CS/Framework/Netty/ChannelHandler.md)
- [EventLoop](/docs/CS/Framework/Netty/EventLoop.md)
- [FastThreadLocal](/docs/CS/Framework/Netty/FastThreadLocal.md)
- [Framework 总索引](/docs/CS/Framework/README.md)

## References

1. [Netty 4.2 Javadoc - DefaultPromise](https://netty.io/4.2/api/io/netty/util/concurrent/DefaultPromise.html)
2. [Netty 4.2 Javadoc - Promise](https://netty.io/4.2/api/io/netty/util/concurrent/Promise.html)
3. [Netty 4.2 Javadoc - PromiseCombiner](https://netty.io/4.2/api/io/netty/util/concurrent/PromiseCombiner.html)
4. [Netty Source (GitHub)](https://github.com/netty/netty)
