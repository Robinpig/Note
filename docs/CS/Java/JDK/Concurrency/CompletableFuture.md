## Introduction

`CompletableFuture` 同时实现 [Future](/docs/CS/Java/JDK/Concurrency/Future.md) 与 `CompletionStage`：它既能像 FutureTask 那样承载一个异步结果，又支持**显式完成**（`complete` / `completeExceptionally`）与**依赖编排**（`thenApply` / `thenCompose` / `combine` / `allOf` 等）。JDK 8（[JEP 155](https://openjdk.org/jeps/155)）引入，JDK 9（[JEP 266](https://openjdk.org/jeps/266)）补齐扩展点、`completeAsync` 与超时方法，JDK 12 增加异常恢复的异步/组合变体，JDK 19 增加非阻塞终态读取，是今天 Java 异步组合的事实标准。

它与 FutureTask 的根本差异在于：**CompletableFuture 不控制产生结果的那个计算**。它不知道谁会在什么时候、用哪个线程完成自己，于是把「结果」和「下游动作」拆成两个可原子发布的字段：`volatile Object result` 存结果或异常，`volatile Completion stack` 存一摞等待触发的依赖节点。读懂这两个字段的协作，就理解了大部分行为：

- **完成 = 一次 CAS**：`result` 从 `null` 变成非 `null`，多个线程竞争完成时只有一方成功；`null` 结果用 `NIL` 表示，异常用 `AltResult(Throwable)` 表示。
- **依赖 = 压栈的 Completion 节点**：每个 `thenApply` 之类的调用会把一个小对象压进源的 `stack`；源完成时调用 `postComplete()` 把节点逐个弹出，交给 `tryFire` 执行。
- **同步链 = 迭代，不是递归**：`postComplete()` 用 `NESTED` 模式沿着依赖链把「下一个已完成且有下游的 future」当作接力棒继续循环；遇到 `*Async` 阶段就 `claim()` 提交到 executor 并在此分叉。
- **唤醒 = Signaller 节点**：`get()` / `join()` 把一个 `Signaller` 压进栈，由源的完成路径 `unpark`，因此等待和依赖动作走的是同一套 `postComplete` 机制。

> [!NOTE]
>
> 本篇以 `jdk-25.0.5-ga` 为基线：主文件在 `src/java.base/share/classes/java/util/concurrent/CompletableFuture.java`，协作者有同包的 `ForkJoinPool.java`、`DelayScheduler.java`、`Future.java`、`CompletionStage.java`；引文只标类名与方法名，不引行号。需要特别提醒：JDK 25 的默认异步池字段是 `ForkJoinPool.asyncCommonPool()`（并行度 0 会被拉到 2），**不是**旧文档里按 JDK 8 源码写的 `ThreadPerTaskExecutor`；超时与 `delayedExecutor` 也已改由 `ForkJoinPool` 内置的 `DelayScheduler` 线程调度，而不是外部 `ScheduledThreadPoolExecutor`。

<div style="text-align: center;">

![CompletableFuture 的 result 编码与 Completion 栈](./img/completablefuture-data-structure-sketch.svg)

<p style="text-align: center;">图 1. CompletableFuture 骨架：result 一个字段编码未完成 / 正常值 / null / 异常四种状态，stack 一摞 Completion 节点承接单输入、双输入、多路与等待者，Completion 基类复用 ForkJoinTask 的 tag 位做 claim</p>

</div>

## Data Model: One Result and One Stack

### Result Encoding: Four Outcomes in One Field

`CompletableFuture` 只有两个状态字段，把「是否完成」和「完成成什么样」压进一个 `Object`：

| `result` 的值 | 含义 | 典型写入点 |
| --- | --- | --- |
| `null` | 未完成 | 构造器 `CompletableFuture()` |
| 非 `null` 的 `T` | 正常完成，返回该值 | `complete(value)` / 回调结果 |
| `NIL`（`AltResult` 且 `ex == null`） | 正常完成，返回 `null` | `complete(null)` / `completeNull()` / `completeValue(null)` |
| `AltResult(ex != null)` | 异常完成 | `completeExceptionally(ex)` / `cancel()` / 回调抛异常 |

```java
volatile Object result;       // Either the result or boxed AltResult
volatile Completion stack;    // Top of Treiber stack of dependent actions

final boolean internalComplete(Object r) { // CAS from null to r
    return RESULT.compareAndSet(this, null, r);
}

/** Returns true if successfully pushed c onto stack. */
final boolean tryPushStack(Completion c) {
    Completion h = stack;
    NEXT.set(c, h);         // CAS piggyback
    return STACK.compareAndSet(this, h, c);
}

static final class AltResult { // See above
    final Throwable ex;        // null only for NIL
    AltResult(Throwable x) { this.ex = x; }
}

/** The encoding of the null value. */
static final AltResult NIL = new AltResult(null);
```

```java
static final VarHandle RESULT;
static final VarHandle STACK;
static final VarHandle NEXT;
static {
    MethodHandles.Lookup l = MethodHandles.lookup();
    RESULT = MhUtil.findVarHandle(l, "result", Object.class);
    STACK = MhUtil.findVarHandle(l, "stack", Completion.class);
    NEXT = MhUtil.findVarHandle(l, Completion.class, "next", Completion.class);

    // Reduce the risk of rare disastrous classloading in first call to
    // LockSupport.park: https://bugs.openjdk.org/browse/JDK-8074773
    Class<?> ensureLoaded = LockSupport.class;
}
```

三个 `VarHandle` 是整类无锁并发的基础：`RESULT` 管完成竞争，`STACK` 管依赖入栈/出栈，`NEXT` 管节点间的栈链接。常规完成都走 `RESULT.compareAndSet(this, null, r)`：`null` 是唯一的「未完成」标志，因此 CAS 成功即意味着**本次调用赢得了完成权**，`complete` 返回 `true`，之后任何 `complete` / `completeExceptionally` / `cancel` 都会返回 `false` 或被忽略。唯一的例外是只构造时就已完成的内部路径：`CompletableFuture(Object r)` 用 `RESULT.setRelease(this, r)` 发布结果（线程封闭时不需要 CAS）；`obtrudeValue` / `obtrudeException` 则直接给 volatile 字段赋值，故意绕过竞争语义。

```java
CompletableFuture(Object r) { // 内部已完成构造器
    RESULT.setRelease(this, r);
}

public static <U> CompletableFuture<U> completedFuture(U value) {
    return new CompletableFuture<U>((value == null) ? NIL : value);
}

final Object encodeValue(T t) {
    return (t == null) ? NIL : t;
}
```

> [!NOTE]
>
> `completeValue(t)` 会把 `null` 转成 `NIL`；所有「结果参数」可以为 `null`（`complete(null)`、`supplyAsync(() -> null)`、`thenApply` 返回 `null`），但方法参数中的 `Function` / `Executor` / `Throwable` 等不允许为 `null`，否则立即 `NullPointerException`。`NIL` 是唯一 `ex == null` 的 `AltResult`，这让很多地方不必显式区分「正常 null」与「异常」。

### Dependency Stack: A Treiber Stack of Completion

`stack` 是一个无锁 Treiber 栈的栈顶，`Completion.next` 是链接。`tryPushStack` 先把新节点的 `next` 指向当前栈顶 `h`，再用 CAS 把 `STACK` 从 `h` 换成新节点；因为 `NEXT.set` 发生在入栈之前，它在逻辑上随 CAS 一起发布，不需要单独同步。栈是 **LIFO**，所以同一源 future 上的多个依赖节点被触发的先后顺序没有 FIFO 保证，也不应依赖这个顺序。

```java
/** Unconditionally pushes c onto stack, retrying if necessary. */
final void pushStack(Completion c) {
    do {} while (!tryPushStack(c));
}

final void unipush(Completion c) {
    if (c != null) {
        while (!tryPushStack(c)) {
            if (result != null) {
                NEXT.set(c, null);
                break;
            }
        }
        if (result != null)
            c.tryFire(SYNC);
    }
}
```

`unipush` 是「压栈 + 复查」的组合，专门处理源完成方与注册方的竞态：

1. 压栈失败时重新读 `result`；只要还不是 `null`，说明源已经完成，立刻把 `c.next` 清空（防止残留指针），退出循环；
2. 退出后如果 `result != null`，直接在当前线程调用 `c.tryFire(SYNC)`，把「源刚好在我压栈失败 / 压栈前完成」的窗口补上；
3. 如果压栈成功且复查 `result == null`，节点留在栈上，等源完成时的 `postComplete()` 来弹。

`complete()` 的路径恰好相反：先 `completeValue` CAS `result`，再调用 `postComplete()` 弹栈。两条路径在 `STACK` 上通过 CAS 相遇，最终每个节点只会在「压栈方复查触发」或「完成方弹栈触发」中的一边被处理，而 `claim()` 的 tag 位再保证真正的动作最多执行一次。

### Completion Family: Every Dependent Is a Task Node

`Completion` 是抽象基类，按输入的来源数量与触发方式分成五族；所有具体节点都保存 `dep`（要完成的下游 future）与 `isLive()`（是否还可能触发，`cleanStack` 用它判断能否摘除）。基类同时继承 `ForkJoinTask<Void>` 并实现 `Runnable`、`AsynchronousCompletionTask`：继承 `ForkJoinTask` 是为了复用其 `tag` 字段（`short` 位）来维护 claim，额外空间开销为 0；实现 `Runnable` 是为了能提交给任意 `Executor`；实现标记接口 `AsynchronousCompletionTask` 是为了监控与 `helpAsyncBlocker` 的识别。

```java
abstract static class Completion extends ForkJoinTask<Void>
    implements Runnable, AsynchronousCompletionTask {
    volatile Completion next;      // Treiber stack link

    abstract CompletableFuture<?> tryFire(int mode);
    abstract boolean isLive();

    public final void run()                { tryFire(ASYNC); }
    public final boolean exec()            { tryFire(ASYNC); return false; }
    public final Void getRawResult()       { return null; }
    public final void setRawResult(Void v) {}
}
```

`UniCompletion` 是所有「一个源」节点的公共父类，新增 `executor`、`dep`、`src` 三个字段；`claim()` 是「谁有权执行动作」的闸门：

```java
abstract static class UniCompletion<T,V> extends Completion {
    Executor executor;                 // executor to use (null if none)
    CompletableFuture<V> dep;          // the dependent to complete
    CompletableFuture<T> src;          // source for action

    final boolean claim() {
        Executor e = executor;
        if (compareAndSetForkJoinTaskTag((short)0, (short)1)) {
            if (e == null)
                return true;
            executor = null; // disable
            e.execute(this);
        }
        return false;
    }

    final boolean isLive() { return dep != null; }
}
```

| 族 | 代表类 | 输入 | 触发条件与用途 |
| --- | --- | --- | --- |
| 单输入 `Uni*` | `UniApply` / `UniAccept` / `UniRun` / `UniCompose` / `UniWhenComplete` / `UniHandle` / `UniExceptionally` / `UniComposeExceptionally` / `UniRelay` | 1 个源 | 源完成即 `tryFire`，按各自函数形态完成 `dep` |
| 双输入 `Bi*` | `BiApply` / `BiAccept` / `BiRun` / `BiRelay` | 2 个源，都完成才触发 | 用于 `thenCombine` / `thenAcceptBoth` / `runAfterBoth` / `allOf` 树 |
| 投影双输入 `Or*` | `OrApply` / `OrAccept` / `OrRun` | 2 个源，任一完成即触发 | 用于 `applyToEither` / `acceptEither` / `runAfterEither` |
| 共享壳 `CoCompletion` | 指向某个 `BiCompletion` 的 `base` | 无自己的源 | 双输入节点的「第二份注册」，委托 `base.tryFire`，不直接持有动作字段 |
| 零输入任务 | `AsyncSupply` / `AsyncRun` | 无源，自身就是任务 | `supplyAsync` / `runAsync` / `completeAsync` |
| 多路 `AnyOf` | `AnyOf(dep, src, srcs)` | 共享数组 `srcs` | `anyOf` 的每个源各挂一个，先完成者写 `dep` 并清理其余 |
| 等待 `Signaller` | `Signaller` | 无源 | `get` / `join` / `get(timeout)`；同时实现 `ForkJoinPool.ManagedBlocker` |

## Completion Lifecycle: From thenApply to Fired Dependent

### Fast Path vs Slow Path: uniApplyStage

以 `thenApply(fn)` 为例，它最终调用 `uniApplyStage(null, fn)`（`thenApplyAsync` 传 `defaultExecutor()` 或显式 executor）。公共入口只做两件事：判空、判断源是否已完成，然后决定「立即算」还是「挂上去等」。

```java
private <V> CompletableFuture<V> uniApplyStage(
    Executor e, Function<? super T,? extends V> f) {
    Object r;
    Objects.requireNonNull(f);
    if ((r = result) != null)
        return uniApplyNow(r, e, f);
    CompletableFuture<V> d = newIncompleteFuture();
    unipush(new UniApply<T,V>(e, d, this, f));
    return d;
}

private <V> CompletableFuture<V> uniApplyNow(
    Object r, Executor e, Function<? super T,? extends V> f) {
    Throwable x;
    CompletableFuture<V> d = newIncompleteFuture();
    if (r instanceof AltResult) {
        if ((x = ((AltResult)r).ex) != null) {
            d.result = encodeThrowable(x, r);
            return d;
        }
        r = null;
    }
    try {
        if (e != null) {
            e.execute(new UniApply<T,V>(null, d, this, f));
        } else {
            @SuppressWarnings("unchecked") T t = (T) r;
            d.result = d.encodeValue(f.apply(t));
        }
    } catch (Throwable ex) {
        d.result = encodeThrowable(ex);
    }
    return d;
}
```

两条路径的语义差异要看清：

- **源已完成**（`uniApplyNow`）：先 `newIncompleteFuture()` 建下游 `d`；源异常时直接 `d.result = encodeThrowable(x, r)`，不调用 `fn`；源正常且 `e == null` 时在当前线程算 `f.apply(t)`，把结果编码进 `d.result`；即使源已完成，**只要传了 executor**，仍会把一个 `executor=null` 的 `UniApply` 提交到 executor 上执行（`tryFire(ASYNC)` 时不再 claim，见下节）。
- **源未完成**（慢路径）：建 `d`，把 `executor=e` 的 `UniApply(e, d, this, f)` 通过 `unipush` 压到源的栈上，然后立刻返回 `d`（此时 `d` 未完成）。

所有 `thenXxx` 的 stage 辅助方法都是这个模式：`uniAcceptStage` / `uniRunStage` / `uniHandleStage` / `uniComposeStage` / `biApplyStage` / `orApplyStage` 等等，区别只在 Completion 子类与「源已完成时怎么算」。子类若覆盖 `newIncompleteFuture()`，这些路径里所有 `newIncompleteFuture()` 都会返回子类类型。

### tryFire: Three Modes and claim

节点真正执行动作的入口是 `tryFire(int mode)`。`Completion` 里定义了三个常量：

```java
// Modes for Completion.tryFire. Signedness matters.
static final int SYNC   =  0;
static final int ASYNC  =  1;
static final int NESTED = -1;
```

| mode | 来源 | `mode <= 0` 时是否先 `claim()` | 用途 |
| --- | --- | --- | --- |
| `SYNC = 0` | `unipush` 复查触发 / 快路径重试 | 是 | 立即尝试；若节点带 executor，`claim()` 提交任务并返回 `false`，当前调用方退出 |
| `ASYNC = 1` | `Completion` 的 `run()` / `exec()`（节点自己就是任务） | 否 | 任务已经在 executor 线程里跑，无需再次 claim；直接算动作 |
| `NESTED = -1` | `postComplete()` 弹栈 | 是 | 链式传播：无 executor 时立即算并返回已完成的下游 `d`；有 executor 时提交并停下 |

`UniApply.tryFire` 是最标准的模板，其余 `Uni*` 只是把 `f.apply` 换成对应的函数式调用：

```java
final CompletableFuture<V> tryFire(int mode) {
    CompletableFuture<V> d; CompletableFuture<T> a;
    Object r; Throwable x; Function<? super T,? extends V> f;
    if ((a = src) == null || (r = a.result) == null
        || (d = dep) == null || (f = fn) == null)
        return null;
    tryComplete: if (d.result == null) {
        if (r instanceof AltResult) {
            if ((x = ((AltResult)r).ex) != null) {
                d.completeThrowable(x, r);
                break tryComplete;
            }
            r = null;
        }
        try {
            if (mode <= 0 && !claim())
                return null;
            else {
                @SuppressWarnings("unchecked") T t = (T) r;
                d.completeValue(f.apply(t));
            }
        } catch (Throwable ex) {
            d.completeThrowable(ex);
        }
    }
    src = null; dep = null; fn = null;
    return d.postFire(a, mode);
}
```

把这几行拆开看：

1. **五重判空是设计的一部分**：源被别的线程先完成、节点字段被收尾线程清空、下游 `d` 已被另一条路径完成，都会让本次 `tryFire` 安全返回 `null`；源码的注释说字段无需 `volatile`，是因为它们只会在安全发布之后被其他线程看到。
2. **异常短路**：如果源结果是 `AltResult(ex != null)`，直接 `d.completeThrowable(x, r)`，**不执行 `fn`**，异常沿链传播；`x` 若是已存在的 `CompletionException` 且 `r` 就是保存它的那个 `AltResult`，`encodeThrowable(x, r)` 会复用 `r`，避免重复包装与分配。
3. **`claim` 是唯一执行权闸门**：非 async 阶段在 `mode <= 0` 时先 CAS `ForkJoinTask` tag 0→1；无 executor 返回 `true` 后当前线程执行 `f.apply(t)`；有 executor 则 `e.execute(this)` 并返回 `false`，于是当前 `tryFire` 立刻返回 `null`，动作转由 executor 线程的 `run()` → `tryFire(ASYNC)` 完成（此时 `mode > 0`，跳过 `claim`）。
4. **`tryComplete` 块中的 `d.result == null` 检查**：多个路径（两源完成、快慢路径、异常竞争）都可能尝试完成 `d`，真正写 `d.result` 的是 `completeValue` / `completeThrowable` 内部的 `RESULT.compareAndSet(d, null, r)`，`claim` 与 `d.result == null` 一起保证副作用至多发生一次。
5. **结尾清字段**：`src = null; dep = null; fn = null;` 尽早释放对源、下游和用户函数的引用，这是 CompletableFuture 不批量泄漏内存的关键之一（详见 `cleanStack`）。
6. **`d.postFire(a, mode)`**：把「清理源的残留节点」和「继续传播到下游」收拢到一处。

`UniWhenComplete` / `UniHandle` / `UniExceptionally` 等节点把动作委托给 `CompletableFuture` 上的实例方法（如 `uniWhenComplete` / `uniHandle`），这样「动作逻辑」可以同时服务 `tryFire` 与快路径 `uniXxxNow`，也解释了为什么源码注释强调各个 public 方法是独立实现的，子类重写某个 public 方法不会影响内部编排。

### postComplete and postFire: Iterative Propagation

源一旦完成，`postComplete()` 把栈上所有节点逐个弹出并触发。它不是简单的 `while` + `tryFire`：为了在长依赖链上避免递归爆栈、又不在中途把未处理节点丢掉，它让 `f` 沿着「刚完成的下游 future」前进：

```java
final void postComplete() {
    /*
     * On each step, variable f holds current dependents to pop
     * and run.  It is extended along only one path at a time,
     * pushing others to avoid unbounded recursion.
     */
    CompletableFuture<?> f = this; Completion h;
    while ((h = f.stack) != null ||
           (f != this && (h = (f = this).stack) != null)) {
        CompletableFuture<?> d; Completion t;
        if (STACK.compareAndSet(f, h, t = h.next)) {
            if (t != null) {
                if (f != this) {
                    pushStack(h);
                    continue;
                }
                NEXT.compareAndSet(h, t, null); // try to detach
            }
            f = (d = h.tryFire(NESTED)) == null ? this : d;
        }
    }
}
```

逐段解释：

- `f` 的初始值是 `this`（刚完成的源）。第一个条件 `(h = f.stack) != null` 尝试从当前 future 的栈顶弹一个节点；若当前链走完了（`f != this` 且 `f.stack == null`），第二个条件把 `f` 复位到 `this`，继续处理源上剩余的依赖。
- 弹出用 `STACK.compareAndSet(f, h, t = h.next)`：只有抢到栈顶 CAS 的线程能处理这个节点，多个线程同时调 `postComplete` 不会重复触发。
- 如果弹出来的节点后面还有 `t != null`，且当前不在原始源上（`f != this`，即我们在沿着下游链前进），则调用 `pushStack(h)` 把这个节点**移回原始源的栈顶**，`continue` 去先处理当前 `f` 剩下的节点；这一步既避免了深层递归，也避免把 `f` 的其余依赖忘掉。若 `f == this`，则顺手用 `NEXT.compareAndSet(h, t, null)` 断开已弹出节点与下一个节点的链接（尽力解链，失败也不影响正确性）。
- 核心一行：`f = (d = h.tryFire(NESTED)) == null ? this : d;`。`tryFire(NESTED)` 若在同步路径上完成了下游 `d`，且 `d` 还有等待触发的依赖，`d.postFire` 会把 `d` 返回出来，循环随即以 `f = d` 继续迭代；如果本节点是异步节点（claim 后提交到 executor），`tryFire` 返回 `null`，循环回到原始源继续弹别的节点。**同步链**在同一个 `postComplete` 调用里跑完，**异步边界**在此分叉。

`postFire` 是每次 `tryFire` 收尾的统一入口：

```java
final CompletableFuture<T> postFire(CompletableFuture<?> a, int mode) {
    if (a != null && a.stack != null) {
        Object r;
        if ((r = a.result) == null)
            a.cleanStack();
        if (mode >= 0 && (r != null || a.result != null))
            a.postComplete();
    }
    if (result != null && stack != null) {
        if (mode < 0)
            return this;
        else
            postComplete();
    }
    return null;
}
```

理解它的三个分支：

1. **清理源 `a` 的栈**：如果 `a.stack` 仍非空且 `a` 还没完成，调用 `a.cleanStack()` 把已触发/已取消的死节点摘掉；如果 `mode >= 0`（ASYNC 或 SYNC）且 `a` 已完成，直接调用 `a.postComplete()` 把源上剩余的依赖也带走。
2. **继续传播下游**：如果当前 future（即刚完成动作的 `d`）已有结果且 `d.stack != null`：`mode < 0`（NESTED）时**返回 `this`**，把接力棒交回 `postComplete` 的循环；`mode >= 0` 时直接调用 `postComplete()`，在调用线程里把下游栈倒干净。
3. 其他情况返回 `null`，表示没有需要继续传播的链。

`postFire(a, b, mode)` 的双输入重载只是先对第二个源 `b` 做一遍同样的清理/补 `postComplete`，再委托给 `postFire(a, mode)`。

### cleanStack and Field Nulling

`cleanStack()` 只在链头与「链头之后的第一个死节点」上做清理：它用 `STACK.weakCompareAndSet` 跳过链头连续的非 `isLive` 节点，再用 `NEXT.weakCompareAndSet` 摘掉链头后面遇到的第一个死节点；若 CAS 竞争失败就重新读链头，直到没有可摘的节点或在成功摘除一个后返回。这样把「清理」的均摊成本压到每次完成一次，而不是每次加节点都全表扫描。

`isLive()` 的语义由各族自己定义：`UniCompletion.isLive()` 是 `dep != null`，`AnyOf.isLive()` 是 `dep != null && dep.result == null`；`tryFire` 收尾把 `dep` / `src` / `fn` 置空后，节点自然变成非 live。源码注释解释得很直白：CompletableFuture 若不这样清字段，会在长链上积累一串互相指向源与下游的 `Completion`，造成垃圾累积；`cleanStack` 负责把「已经触发或已被取消但还挂在栈上」的节点从能到达的位置摘掉。注：`getNumberOfDependents()` 与 `toString()` 只是遍历 `stack` 计数，没有同步，规格明确说不要用于同步控制。

<div style="text-align: center;">

![CompletableFuture 依赖动作的触发路径](./img/completablefuture-completion-flow-sketch.svg)

<p style="text-align: center;">图 2. 依赖动作的触发路径：快路径直接算或提交；慢路径 unipush 挂栈并复查；源完成时 postComplete 弹出节点，tryFire 用 claim 决定当前线程执行还是提交 executor，postFire 负责清源栈与迭代传播</p>

</div>

## Two Sources and Many Sources

### BiCompletion, bipush, and CoCompletion

双输入操作（`thenCombine` / `thenAcceptBoth` / `runAfterBoth`）需要等两个源都完成，但动作只能执行一次。JSR-166 的实现是：**一个真实的 `BiCompletion` 挂在第一个源上，另一个源上挂一个指向它的 `CoCompletion` 壳**。两个源谁后完成，谁就在自己的栈上触发 `CoCompletion` 或 `BiCompletion`，最终都转到同一个 `base.tryFire(mode)`。

```java
final void bipush(CompletableFuture<?> b, BiCompletion<?,?,?> c) {
    if (c != null) {
        while (result == null) {
            if (tryPushStack(c)) {
                if (b.result == null)
                    b.unipush(new CoCompletion(c));
                else if (result != null)
                    c.tryFire(SYNC);
                return;
            }
        }
        b.unipush(c);
    }
}

static final class CoCompletion extends Completion {
    BiCompletion<?,?,?> base;

    CoCompletion(BiCompletion<?,?,?> base) { this.base = base; }
    final CompletableFuture<?> tryFire(int mode) {
        BiCompletion<?,?,?> c; CompletableFuture<?> d;
        if ((c = base) == null || (d = c.tryFire(mode)) == null)
            return null;
        base = null; // detach
        return d;
    }
    final boolean isLive() {
        BiCompletion<?,?,?> c;
        return (c = base) != null
            // && c.isLive()
            && c.dep != null;
    }
}
```

`bipush` 的竞态处理值得对照 `unipush` 读：

- 先在 `this` 上循环尝试压入真正的 `BiCompletion`；若压栈失败且 `this.result` 已非空，跳出循环执行末尾的 `b.unipush(c)`（等价于把完整节点当单输入节点直接挂到另一个源 `b` 上——如果 `b` 也已完成，`b.unipush` 内部会立即 `c.tryFire(SYNC)`）。
- 压栈成功后检查 `b.result`：如果 `b` 还没完成，给 `b` 压一个 `CoCompletion(c)`；如果 `b` 也刚好完成，复查 `this.result` 是否也非空，若两者都完成则用 `c.tryFire(SYNC)` 立即算。
- 两个源最终可能同时尝试 `c.tryFire`：`BiCompletion` 的 `tryFire` 里仍然走 `d.biApply(..., mode > 0 ? null : this)`，`claim()` 的 tag 位保证只有一个线程通过；`CoCompletion` 自己不持有 `executor` / `fn`，只是委托。
- `CoCompletion.isLive()` 不直接调用 `c.isLive()`，而是看 `base != null && base.dep != null`；当 `BiCompletion` 完成后 `base.dep` 置空，`CoCompletion` 随之变为非 live，可被 `cleanStack` 摘除。

`andTree` 里的 `BiRelay` 就是「没有用户函数、只等待两路」的 `BiCompletion`；`thenCombine` 使用 `BiApply`，`OrApply` / `OrAccept` / `OrRun` 使用另一套 `orpush`：只有**任一**源完成即可触发，同样在 `this` 和 `b` 上各挂一份，前者的 `Or*` 节点在 `tryFire` 里以 `(r = a.result) == null && (r = b.result) == null` 判断两边都未完成；如果 `this` 先完成就用 `this.result`，否则用 `b.result`。

### Flattening: thenCompose and UniRelay

`thenCompose` 与 `thenApply` 的差别是：用户函数返回的不是值，而是另一个 `CompletionStage`，需要把它「拍平」成下游 `d`。实现没有把内层 future 当普通值塞进 `d`，而是用一个 `UniRelay` 节点把内层 future 的结果转发给 `d`：

```java
// UniCompose.tryFire 中的核心分支
CompletableFuture<V> g = f.apply(t).toCompletableFuture();
if ((r = g.result) != null)
    d.completeRelay(r);
else {
    g.unipush(new UniRelay<V,V>(d, g));
    if (d.result == null)
        return null;
}
```

这里有三个细节：

1. `toCompletableFuture()` 是接口 `CompletionStage` 到 `CompletableFuture` 的桥：标准实现里 `CompletableFuture` 返回 `this`；如果是自定义 `CompletionStage`，它可能返回一个新的 future，所以 `thenCompose` 必须调用它而不能直接强转。
2. 内层 `g` 已完成时，`d.completeRelay(r)` 复制 `g` 的结果；`encodeRelay` 会把 `g` 中以原始 Throwable 存储的异常补包成 `CompletionException`（`CancellationException` 也会补包，因此下游 `isCancelled()` 为 `false`，这与直接取消 `d` 不同）。
3. 内层 `g` 未完成时，`UniRelay(d, g)` 被压到 `g` 的栈上，`UniCompose.tryFire` 返回 `null`——**不要误以为这是失败**：当前源上的 `UniCompose` 节点此时已经弹栈、完成使命（这个 early return 不走 `postFire` 也不清字段，节点在失去引用后由 GC 回收），真正负责完成 `d` 的是挂在 `g` 上的 `UniRelay`。这样无论内层 future 何时、在哪个线程完成，都走统一的 `postComplete` 链。

`copy()` 与 `minimalCompletionStage()` 也复用 `UniRelay`：`uniCopyStage` 在源已完成时 `d.result = encodeRelay(r)`，否则压 `UniRelay<U,T>(d, src)`；`uniAsMinimalStage` 则把 `MinimalStage` 作为 `d` 压进去，从而得到「只能编排、不能直接读写/完成」的最小视图（见后文子类一节）。

### allOf: A Balanced BiRelay Tree

`allOf(c1, c2, ..., cn)` 返回一个在**所有**输入完成时才完成、携带 `Void` 的 future；空数组返回已完成的 null，任一输入异常则返回异常完成的 future，且异常是 `CompletionException` 包装（原始 `CancellationException` 也会被包装）。实现不是给每个输入挂一个监听器，而是递归二分建一棵 `BiRelay` 树：

```java
public static CompletableFuture<Void> allOf(CompletableFuture<?>... cfs) {
    return andTree(cfs, 0, cfs.length - 1);
}

/** Recursively constructs a tree of completions. */
static CompletableFuture<Void> andTree(CompletableFuture<?>[] cfs,
                                       int lo, int hi) {
    CompletableFuture<Void> d = new CompletableFuture<Void>();
    if (lo > hi) // empty
        d.result = NIL;
    else {
        CompletableFuture<?> a, b; Object r, s, z; Throwable x;
        int mid = (lo + hi) >>> 1;
        if ((a = (lo == mid ? cfs[lo] :
                  andTree(cfs, lo, mid))) == null ||
            (b = (lo == hi ? a : (hi == mid+1) ? cfs[hi] :
                  andTree(cfs, mid+1, hi))) == null)
            throw new NullPointerException();
        if ((r = a.result) == null || (s = b.result) == null)
            a.bipush(b, new BiRelay<>(d, a, b));
        else if ((r instanceof AltResult
                  && (x = ((AltResult)(z = r)).ex) != null) ||
                 (s instanceof AltResult
                  && (x = ((AltResult)(z = s)).ex) != null))
            d.result = encodeThrowable(x, z);
        else
            d.result = NIL;
    }
    return d;
}
```

- **为什么要建树而不是平铺**：如果给每个输入都挂一个指向同一个 `d` 的节点，会引入对同一 `d` 与同一 `stack` 的更高竞争；二分树把每个 `BiRelay` 的等待对象限制为两个子节点，递归深度 `O(log n)`，总节点数与内部 future 数都是 `O(n)`，且每个 `BiRelay` 只在左右都完成后才 `tryFire`。
- **失败也不 fail-fast**：`BiRelay.tryFire` 首先要求 `a.result != null` 且 `b.result != null`，两个都完成才检查异常并 `d.completeThrowable(x, z)`；因此即使某个叶子早已异常完成，它所在的子树仍会等待同组另一叶子，根也会等待左右子树都完成。`allOf(...).join()` 因此是「等全部完成，再报告异常」，不是「第一个失败就立即返回」。
- **异常保留**：`encodeThrowable(x, z)` 在 `x` 已经是 `CompletionException` 且等于 `z.ex` 时直接复用 `z`，否则包装成新的 `AltResult`；失败分支 `r` 先于 `s` 被检查，所以两边都异常时优先保留左子树看到的异常。
- **空与单元素**：`lo > hi` 得到 `d.result = NIL`；单元素时 `a` 与 `b` 都指向同一个 `cfs[lo]`，`a.bipush(b, ...)` 会在这同一个源上同时挂 `BiRelay` 与 `CoCompletion`，仍只触发一次。静态方法 `allOf` 直接 `new CompletableFuture<Void>()`，**不经过子类的 `newIncompleteFuture()`**，所以自定义子类调用 `allOf` 得到的是基类 future。

### anyOf: Shared Array and Stack Cleanup

`anyOf` 只要**任意**一个输入完成就完成，并携带该输入的结果（异常则包装为 `CompletionException`）；空参数返回一个未完成的 future，单元素用 `uniCopyStage(cfs[0])` 做防御性拷贝。核心实现给每个输入向量（同一个数组引用）挂一个 `AnyOf` 节点：

```java
public static CompletableFuture<Object> anyOf(CompletableFuture<?>... cfs) {
    int n; Object r;
    if ((n = cfs.length) <= 1)
        return (n == 0)
            ? new CompletableFuture<Object>()
            : uniCopyStage(cfs[0]);
    for (CompletableFuture<?> cf : cfs)
        if ((r = cf.result) != null)
            return new CompletableFuture<Object>(encodeRelay(r));
    cfs = cfs.clone();
    CompletableFuture<Object> d = new CompletableFuture<>();
    for (CompletableFuture<?> cf : cfs)
        cf.unipush(new AnyOf(d, cf, cfs));
    // If d was completed while we were adding completions, we should
    // clean the stack of any sources that may have had completions
    // pushed on their stack after d was completed.
    if (d.result != null)
        for (int i = 0, len = cfs.length; i < len; i++)
            if (cfs[i].result != null)
                for (i++; i < len; i++)
                    if (cfs[i].result == null)
                        cfs[i].cleanStack();
    return d;
}
```

`AnyOf.tryFire` 的实现很精简：

```java
final CompletableFuture<Object> tryFire(int mode) {
    // assert mode != ASYNC;
    CompletableFuture<Object> d; CompletableFuture<?> a;
    CompletableFuture<?>[] as;
    Object r;
    if ((a = src) == null || (r = a.result) == null
        || (d = dep) == null || (as = srcs) == null)
        return null;
    src = null; dep = null; srcs = null;
    if (d.completeRelay(r)) {
        for (CompletableFuture<?> b : as)
            if (b != a)
                b.cleanStack();
        if (mode < 0)
            return d;
        else
            d.postComplete();
    }
    return null;
}

final boolean isLive() {
    CompletableFuture<Object> d;
    return (d = dep) != null && d.result == null;
}
```

- 第一个完成的源调用 `d.completeRelay(r)`；`encodeRelay` 会复制结果，若源是异常完成（且不是 `CompletionException`）则补包成 `CompletionException`。`completeRelay` 底层仍是 `RESULT` CAS，所以只有一个源能赢。
- 赢家遍历共享数组，对其余源调用 `cleanStack()` 把它自己的 `AnyOf` 节点摘掉；这些节点的 `isLive()` 在 `d.result != null` 后全都变成 `false`，所以 `cleanStack` 会把它们从栈头/链中清理掉。
- **输家不会被取消，也不会被中断**：它们只是失去等待者；如果它们自己还有别的下游，继续正常跑。这也是「anyOf 不负责取消其他任务」的源码依据。
- 构造过程中的竞态：若在给各源压 `AnyOf` 期间 `d` 已被某个先完成的源完成，循环结束后会再扫一遍数组：对已完成源之后的未完成源补一次 `cleanStack()`，清掉在 `d` 完成后才压进去的 `AnyOf` 节点。`AnyOf.tryFire` 注释里的 `assert mode != ASYNC` 是因为它只在栈弹出（NESTED/SYNC）路径上触发，不作为异步任务提交。

## Waiting and Result Access

### Signaller and managedBlock

阻塞的 `get()` / `join()` 也复用同一套栈机制：`waitingGet(interruptible)` 构造一个 `Signaller`（同时是 `Completion` 和 `ForkJoinPool.ManagedBlocker`），把它压进源 future 的栈，然后调用 `ForkJoinPool.managedBlock(q)` 挂起当前线程；源完成时 `postComplete` 弹出 `Signaller` 并 `tryFire`，它只做一件事——`LockSupport.unpark(thread)`。因为节点已经挂在栈上，不需要额外的条件队列或锁。

```java
static final class Signaller extends Completion
    implements ForkJoinPool.ManagedBlocker {
    long nanos;                    // remaining wait time if timed
    final long deadline;           // non-zero if timed
    final boolean interruptible;
    boolean interrupted;
    volatile Thread thread;

    Signaller(boolean interruptible, long nanos, long deadline) {
        this.thread = Thread.currentThread();
        this.interruptible = interruptible;
        this.nanos = nanos;
        this.deadline = deadline;
    }
    final CompletableFuture<?> tryFire(int ignore) {
        Thread w; // no need to atomically claim
        if ((w = thread) != null) {
            thread = null;
            LockSupport.unpark(w);
        }
        return null;
    }
    public boolean isReleasable() {
        if (Thread.interrupted())
            interrupted = true;
        return ((interrupted && interruptible) ||
                (deadline != 0L &&
                 (nanos <= 0L ||
                  (nanos = deadline - System.nanoTime()) <= 0L)) ||
                thread == null);
    }
    public boolean block() {
        while (!isReleasable()) {
            if (deadline == 0L)
                LockSupport.park(this);
            else
                LockSupport.parkNanos(this, nanos);
        }
        return true;
    }
    final boolean isLive() { return thread != null; }
}
```

`waitingGet(boolean interruptible)` 的主循环分四步：先处理入口中断（`interruptible && Thread.interrupted()` 直接返回 `null`，由 `get()` 转成 `InterruptedException`）；`result` 非空就结束；否则在第一次迭代创建 `Signaller`，如果当前线程是 `ForkJoinWorkerThread`，会在阻塞前调用 `ForkJoinPool.helpAsyncBlocker(wt.pool, q)`，**从该池队列里先偷执行 `AsynchronousCompletionTask`**（最多执行到 `q.isReleasable()` 或队列没有该类任务为止）——这一步是为了避免一个 FJ worker 阻塞了那些本来能完成它等待结果的异步阶段；之后 `tryPushStack(q)` 入栈，再进入 `ForkJoinPool.managedBlock(q)`，FJ 工作线程会在此做「阻塞补偿」（必要时激活/扩充其他 worker），普通线程则直接 park。醒来后把 `q.thread = null`，若 `q.interrupted` 为真则恢复当前线程的中断标志，最后调用 `postComplete()` 再返回 `result`——等待者也会顺手帮忙清栈和触发剩余依赖。

`join()` 传 `interruptible = false`：它不是「吞掉中断」，而是不因为中断退出等待，`Signaller.isReleasable()` 仍执行 `Thread.interrupted()` 并记录 `interrupted = true`，但只有 `interruptible && interrupted` 才释放；等待完成后再把中断标志 `Thread.currentThread().interrupt()` 还回去。超时版本 `timedGet(nanos)` 用带 `deadline` 的 `Signaller` 与 `parkNanos`，循环中检查顺序固定为**中断 → result → timeout**：先被中断就抛 `InterruptedException`，已有结果就返回，最后才抛 `TimeoutException`；超时或中断退出时要 `cleanStack()` 摘掉自己，避免把已无主的 `Signaller` 留在栈上。

### get, join, getNow, resultNow, state

| 方法 | 是否阻塞 | 正常无值（`NIL`） | 异常完成 | 取消 | 备注 |
| --- | --- | --- | --- | --- | --- |
| `get()` | 是 | `null` | 抛 `ExecutionException(cause)` | 抛 `CancellationException` | 响应中断；`InterruptedException` 优先 |
| `get(timeout, unit)` | 是，带超时 | `null` | 抛 `ExecutionException(cause)` | 抛 `CancellationException` | 超时抛 `TimeoutException`；检查顺序中断→结果→超时 |
| `join()` | 是 | `null` | 抛 `CompletionException`（原样，必要时在读取时补包） | 抛 `CancellationException` | 不因中断退出；完成后恢复中断标志 |
| `getNow(valueIfAbsent)` | 否 | 若已完成返回 `null`，否则返回 `valueIfAbsent` | 按 `join` 的规则抛 | 按 `join` 的规则抛 | 只做一次 `result` 读取 |
| `resultNow()` | 否 | 返回 `null` | 抛 `IllegalStateException` | 抛 `IllegalStateException` | JDK 19；只看成功结果 |
| `exceptionNow()` | 否 | 抛 `IllegalStateException` | 返回异常（剥掉一层 `CompletionException`） | 抛 `IllegalStateException` | JDK 19；取消不算可返回异常 |
| `state()` | 否 | `SUCCESS` | `FAILED` | `CANCELLED` | JDK 19；`CancellationException` 即 `CANCELLED` |

其中 `get` / `join` 的解码逻辑集中在 `reportGet` / `reportJoin`：

```java
private static Object reportGet(Object r, String details)
    throws InterruptedException, ExecutionException {
    if (r == null) // by convention below, null means interrupted
        throw new InterruptedException();
    if (r instanceof AltResult) {
        Throwable x, cause;
        if ((x = ((AltResult)r).ex) == null)
            return null;
        if (x instanceof CancellationException)
            throw new CancellationException(details, (CancellationException)x);
        if ((x instanceof CompletionException) &&
            (cause = x.getCause()) != null)
            x = cause;
        throw wrapInExecutionException(x);
    }
    return r;
}

private static Object reportJoin(Object r, String details) {
    if (r instanceof AltResult) {
        Throwable x;
        if ((x = ((AltResult)r).ex) == null)
            return null;
        if (x instanceof CancellationException)
            throw new CancellationException(details, (CancellationException)x);
        if (x instanceof CompletionException)
            throw (CompletionException)x;
        throw wrapInCompletionException(x);
    }
    return r;
}
```

注意 `reportGet` 在遇到 `CancellationException` 时会 `new CancellationException(details, 原异常)` 并把它作为 cause 保留；遇到 `CompletionException` 且 `cause != null` 时脱一层壳，把 cause 交给 `wrapInExecutionException`——所以 `get()` 的 `ExecutionException.getCause()` 是用户真正抛出的异常，而不是 `CompletionException` 本身。`join()` 则保留 `CompletionException` 直接抛。

JDK 19 新增的三个非阻塞读取方法直接对 `result` 做模式匹配：

```java
public T resultNow() {
    Object r = result;
    if (r != null) {
        if (r instanceof AltResult alt) {
            if (alt.ex == null) return null;
        } else {
            @SuppressWarnings("unchecked")
            T t = (T) r;
            return t;
        }
    }
    throw new IllegalStateException();
}

public Throwable exceptionNow() {
    Object r = result;
    Throwable x;
    if (r instanceof AltResult alt
            && ((x = alt.ex) != null)
            && !(x instanceof CancellationException)) {
        if (x instanceof CompletionException) {
            Throwable cause = x.getCause();
            if (cause != null)
                x = cause;
        }
        return x;
    }
    throw new IllegalStateException();
}

@Override
public State state() {
    Object r = result;
    if (r == null)
        return State.RUNNING;
    if (r != NIL && r instanceof AltResult alt) {
        if (alt.ex instanceof CancellationException)
            return State.CANCELLED;
        else
            return State.FAILED;
    }
    return State.SUCCESS;
}
```

几个容易踩的边界都在这里体现：

- `resultNow()` 只对**正常完成**返回（`NIL` 返回 `null`）；只要存了任何 `AltResult` 异常的 `ex != null` 就抛 `IllegalStateException`，未完成也抛。
- `exceptionNow()` 把取消归为 `IllegalStateException`，**不会**返回 `CancellationException`；同时对 `CompletionException` 剥一层，返回其 `getCause()`（若为 `null` 则返回 `CompletionException` 本身）。
- `state()` 判定取消的依据是 `AltResult.ex instanceof CancellationException`，所以 `completeExceptionally(new CancellationException())` 与 `cancel(...)` 在 `state()` / `isCancelled()` 看来都是取消；`isCompletedExceptionally()` 则只要求 `result instanceof AltResult && result != NIL`，把取消和普通异常都算作「异常完成」。
- `resultNow` / `exceptionNow` / `state` 都是 `Future` 的默认方法被 `CompletableFuture` 覆盖为 O(1) 的字段读取，避免了默认实现里的 `get()` 阻塞和异常变换。

### cancel, completeExceptionally, and obtrude

```java
public boolean complete(T value) {
    boolean triggered = completeValue(value);
    postComplete();
    return triggered;
}

public boolean completeExceptionally(Throwable ex) {
    Objects.requireNonNull(ex);
    boolean triggered = internalComplete(new AltResult(ex));
    postComplete();
    return triggered;
}

public boolean cancel(boolean mayInterruptIfRunning) {
    boolean cancelled = (result == null) &&
        internalComplete(new AltResult(new CancellationException()));
    postComplete();
    return cancelled || isCancelled();
}

public void obtrudeValue(T value) {
    result = (value == null) ? NIL : value;
    postComplete();
}

public void obtrudeException(Throwable ex) {
    result = new AltResult(Objects.requireNonNull(ex));
    postComplete();
}
```

- `complete` / `completeExceptionally` / `cancel` 都先尝试 `RESULT` CAS，再 `postComplete()`；即使这次 CAS 失败（已经被别人完成），`postComplete()` 仍会被调用——它可能是在帮忙清空源上残留的依赖。`cancel` 的返回值是 `cancelled || isCancelled()`，所以对一个**已完成取消**的 future 再 `cancel` 也返回 `true`；对一个正常完成的 future 返回 `false`。`mayInterruptIfRunning` 参数完全不起作用：`CompletableFuture` 不控制产生结果的计算，不能用中断去撤掉它。
- `completeExceptionally` 存入的是 `new AltResult(ex)`，**不把 `ex` 包成 `CompletionException`**；`cancel` 同理存原始 `CancellationException`；`failedFuture` / `failedStage` 也直接构造 `AltResult(Objects.requireNonNull(ex))`。而 `completeThrowable`（回调抛异常、下游传播）会先 `encodeThrowable`，必要时包成 `CompletionException`。这个差别决定了直接读源与读下游看到的是什么异常类型。
- `obtrudeValue` / `obtrudeException` 直接写 `volatile result`，**不做 CAS，可覆盖已经完成的结果**；已经触发的下游不会回滚，可能看到旧值完成，因此 javadoc 限定只用于错误恢复。`obtrudeException(new CancellationException())` 也会让 `isCancelled()` / `state()` 认为它是取消。

<div style="text-align: center;">

![CompletableFuture 的多路组合与阻塞等待](./img/completablefuture-fanout-wait-sketch.svg)

<p style="text-align: center;">图 3. 多路组合与阻塞等待：allOf 把输入二分建成 BiRelay 树，每个 BiRelay 左右都完成才触发；anyOf 给每个源挂 AnyOf 并共享同一数组，赢家 completeRelay 后清理其余栈；get/join 通过 Signaller 挂栈，由源完成路径 unpark</p>

</div>

## Async Execution and Timeouts

### ASYNC_POOL and defaultExecutor

默认异步执行器在 JDK 25 里不是「commonPool 不够并行就每个任务新建线程」的旧写法，而是直接取 `ForkJoinPool.asyncCommonPool()`：

```java
/**
 * Default Executor
 */
private static final ForkJoinPool ASYNC_POOL =
    ForkJoinPool.asyncCommonPool(); // ensures minimal parallelism

public Executor defaultExecutor() {
    return ASYNC_POOL;
}
```

`ForkJoinPool.asyncCommonPool()` 是同包的包私有静态方法，它返回 `common` 单例，并在其并行度为 0 时把并行度 CAS 成 2：

```java
/**
 * Package-private access to commonPool overriding zero parallelism
 */
static ForkJoinPool asyncCommonPool() {
    ForkJoinPool cp; int p;
    if ((p = (cp = common).parallelism) == 0)
        U.compareAndSetInt(cp, PARALLELISM, 0, 2);
    return cp;
}
```

这带来几个必须记准的结论：

- **静态入口** `supplyAsync` / `runAsync` 用 `ASYNC_POOL` 直接提交；**实例 Async 方法**（`thenApplyAsync(fn)` 等不给 executor 的重载）调用 `defaultExecutor()`，子类可以覆盖它。
- **超时方法不吃 `defaultExecutor()` 覆盖**：`orTimeout` / `completeOnTimeout` 内部的 `arrangeTimeout` 固定使用 `ASYNC_POOL`。
- **`delayedExecutor(delay, unit)`** 的基准执行器是 `ASYNC_POOL`；即使调用 `delayedExecutor(delay, unit, customExecutor)` 指定了自定义基准 executor，定时调度仍走 `ASYNC_POOL` 的 `DelayScheduler`，延迟到期后由它调用 `customExecutor.execute(action)`。
- `defaultExecutor()` 的 javadoc 仍保留「并行度不足 2 时用每个任务一个线程的 Executor」这一旧描述，但 JDK 25 的源码实现已经统一走 `asyncCommonPool()`（把 0 拉到 2），类里没有 `ThreadPerTaskExecutor` 这个字段；读源码时应以字段声明与 `asyncCommonPool()` 为准，不要照抄旧博客的 JDK 8 代码片段。

### AsyncSupply and AsyncRun

零输入异步任务直接作为一个 `ForkJoinTask<Void>` 提交给 executor；它们同时实现 `Runnable`，所以在任意 `Executor`（包括普通线程池、虚拟线程执行器）上都能跑：

```java
static final class AsyncSupply<T> extends ForkJoinTask<Void>
        implements Runnable, AsynchronousCompletionTask {
    CompletableFuture<T> dep; Supplier<? extends T> fn;

    public final Void getRawResult() { return null; }
    public final void setRawResult(Void v) {}
    public final boolean exec() { run(); return false; }

    public void run() {
        CompletableFuture<T> d; Supplier<? extends T> f;
        if ((d = dep) != null && (f = fn) != null) {
            dep = null; fn = null;
            if (d.result == null) {
                try {
                    d.completeValue(f.get());
                } catch (Throwable ex) {
                    d.completeThrowable(ex);
                }
            }
            d.postComplete();
        }
    }
}

static <U> CompletableFuture<U> asyncSupplyStage(Executor e,
                                                 Supplier<U> f) {
    Objects.requireNonNull(f);
    CompletableFuture<U> d = new CompletableFuture<U>();
    e.execute(new AsyncSupply<U>(d, f));
    return d;
}
```

`AsyncRun` 结构完全相同，只是执行 `f.run(); d.completeNull()`。注意：

- `exec()` 调用 `run()` 后返回 `false`：`ForkJoinTask` 的 `exec` 通常返回是否异常完成，这里始终 `false` 表示正常结束；在 ForkJoinPool 里由工作线程调 `exec()`，在其他 executor 里由线程调 `run()`，两条路最终都执行同一段逻辑。
- 如果提交后、任务真正运行前 future 已经被别人完成，`if (d.result == null)` 为 `false`，`Supplier` / `Runnable` 被**跳过**，但 `d.postComplete()` 仍调用，用于清残余节点。`completeAsync(supplier, executor)` 复用 `AsyncSupply` 并返回 `this`，也是同一规则：已完成的 future 不会再调 supplier。
- `asyncSupplyStage` 直接 `new CompletableFuture<U>()` 而不用 `newIncompleteFuture()`，因为它是静态方法，没有子类上下文。

### Timeouts and delayedExecutor: DelayScheduler

`orTimeout` 与 `completeOnTimeout` 都委托给 `arrangeTimeout`；`delayedExecutor` 返回的 `DelayedExecutor` 同样依赖 `ForkJoinPool.scheduleDelayedTask(ScheduledForkJoinTask)`：

```java
public CompletableFuture<T> orTimeout(long timeout, TimeUnit unit) {
    arrangeTimeout(unit.toNanos(timeout), // Implicit null-check of unit
                   new Timeout<T>(this, null, true));
    return this;
}

public CompletableFuture<T> completeOnTimeout(T value, long timeout,
                                              TimeUnit unit) {
    arrangeTimeout(unit.toNanos(timeout),
                   new Timeout<T>(this, value, false));
    return this;
}

static final class Timeout<U> implements Runnable {
    final CompletableFuture<U> f;
    final U value;
    final boolean exceptional;
    Timeout(CompletableFuture<U> f, U value, boolean exceptional) {
        this.f = f; this.value = value; this.exceptional = exceptional;
    }
    public void run() {
        if (f != null && !f.isDone()) {
            if (exceptional)
                f.completeExceptionally(new TimeoutException());
            else
                f.complete(value);
        }
    }
}

private <U> void arrangeTimeout(long nanoDelay, Timeout<U> onTimeout) {
    ForkJoinPool e = ASYNC_POOL;
    if (result == null) {
        ScheduledForkJoinTask<Void> t = new ScheduledForkJoinTask<Void>(
            nanoDelay, 0L, true, onTimeout, null, e);
        whenComplete(new Canceller(t));
        e.scheduleDelayedTask(t);
    }
}
```

```java
// ForkJoinPool 上的包私有调度入口（JDK 25 中供 CompletableFuture 等使用）
final <T> ScheduledForkJoinTask<T> scheduleDelayedTask(ScheduledForkJoinTask<T> task) {
    DelayScheduler ds;
    if (((ds = delayScheduler) == null &&
         (ds = startDelayScheduler()) == null) ||
        (runState & SHUTDOWN) != 0L)
        throw new RejectedExecutionException();
    ds.pend(task);
    return task;
}
```

JDK 25 的定时任务不在 `CompletableFuture` 里自己维护单线程池，而在每个 `ForkJoinPool` 上按需启动一个名为 `<pool>-delayScheduler` 的**守护线程** `DelayScheduler`（`extends Thread`）。它的内部结构：

- **4 叉堆（4-ary heap）**按 `ScheduledForkJoinTask.when`（触发时刻）组织到期任务；用 `nanoTimeOffset` 做偏移避免 `System.nanoTime()` 的整数回绕比较问题。注释说明 4 叉堆在大量取消（典型 IO 超时）场景下局部性更好、下滤时可直接抹掉取消任务。
- **待处理队列**是用 Treiber 栈式 `nextPending` 串起来的批量请求：调度线程每轮把整条 pending 链摘走批量处理，减少入队竞争。
- **immediate 模式**：`ScheduledForkJoinTask` 的 `isImmediate == true` 表示到期后由调度线程**直接** `f.doExec()`，而不是提交回池的工作队列。`orTimeout` / `completeOnTimeout` 的 `Timeout`、取消器的 `TaskSubmitter` 都用 immediate 模式（`new ScheduledForkJoinTask<Void>(nanoDelay, 0L, true, ...)`）。因此：

  1. `orTimeout` 的 `Timeout.run()` 在 `DelayScheduler` 线程上调用 `completeExceptionally` / `complete`，进而它的 `postComplete` 也在该调度线程上执行；挂在被超时 future 上的**非 async** 下游动作，可能就在这个单线程调度器上运行，而不是在业务线程或 commonPool worker 上。实践含义是不要在非 async 的超时链回调里做长时间阻塞，否则会拖住同一 JVM 内所有使用 `DelayScheduler` 的超时/延迟任务。
  2. `delayedExecutor` 的 `TaskSubmitter.run()` 也只是调度线程上的一个短动作：`executor.execute(action)`，把用户任务交给基准 executor；真正执行用户任务的是基准 executor 的线程。
  3. `whenComplete(new Canceller(t))` 在 future 被正常完成时取消定时任务：`Canceller.accept` 调 `f.cancel(false)`，`ScheduledForkJoinTask.cancel` 用 `trySetCancelled()` 改状态并在适当情况下把任务重新挂到 pending 队列让调度线程从堆里清掉；就算 `whenComplete` 与 `scheduleDelayedTask` 竞争，`Timeout.run()` 开头的 `if (!f.isDone())` 和任务已取消状态也保证不会覆盖已有结果（`complete` / `completeExceptionally` 的 CAS 是最后一道保险）。注意 `arrangeTimeout` 入口处已有 `if (result == null)` 检查：已完成的 future 根本不会创建定时任务。
- `ScheduledForkJoinTask` 本身是 `ForkJoinTask.InterruptibleTask<T>` 且实现 `ScheduledFuture<T>`；`ForkJoinPool` 在 JDK 25 也顺带暴露了 `schedule` / `scheduleAtFixedRate` / `scheduleWithFixedDelay`（`@since 25`），但本页关心的是它们作为 `CompletableFuture` 超时与延迟执行器的内部底座。

#### Timeout and Delay Boundaries

- `orTimeout(0, unit)` / `completeOnTimeout(v, 0, unit)` 的延迟为 0 或负数：`ScheduledForkJoinTask` 构造时 `when = now() + Math.max(delay, 0L)`，立即到期；`Timeout.run()` 仍先检查 `!f.isDone()`，所以若 future 在调度前已完成不会被覆盖。
- `orTimeout` 的超时结果是异常完成的 `AltResult(new TimeoutException())`（`completeExceptionally` 存原始异常），下游节点传播时会包成 `CompletionException(TimeoutException)`；`completeOnTimeout` 的 fallback 为 `null` 时存 `NIL`，正常返回 `null`。
- 两者都返回 `this`（原地安排超时），不是返回新 stage；所以 `future.orTimeout(...).thenApply(...)` 的 `thenApply` 挂在同一个 future 上。
- 由于超时调度只使用 `ASYNC_POOL`（即 common pool 的 `DelayScheduler`），即使子类覆盖了 `defaultExecutor()`，超时动作也不会跑到子类执行器上；若子类希望所有异步动作都受控，应避免依赖 `orTimeout` 的线程，或把超时结果作为输入交给自己的执行器。

## Exception Semantics

### Three Stages: Store, Relay, Report

CompletableFuture 的异常处理最容易出错的地方，是把「存入时的对象」「下游转发时的对象」「读取 API 抛出的异常」当成同一件事。源码里实际分成三层：

| 阶段 | 代表方法 / 字段 | 行为 |
| --- | --- | --- |
| 存入（显式完成） | `completeExceptionally(ex)` / `cancel()` / `obtrudeException(ex)` / `failedFuture(ex)` / `failedStage(ex)` / `Timeout.run()` | 直接 `new AltResult(ex)`，**不包** `CompletionException`；`ex` 为 `null` 时 NPE |
| 存入（动作/回调失败） | `UniApply` 的 `catch` / `uniWhenComplete` / `uniHandle` / `uniExceptionally` / `uniCompose` 等 | 调 `completeThrowable(ex)`，内部 `encodeThrowable(ex)`：若 `ex` 不是 `CompletionException`，用 `wrapInCompletionException(ex)` 包装成 `AltResult(CompletionException(message, ex))` |
| 转发（复制给下游） | `completeThrowable(x, r)` / `encodeThrowable(x, r)` / `encodeRelay(r)` / `completeRelay(r)` | 源异常 `x` 非 `CompletionException` 时包一层；若 `x` 已经是 `CompletionException` 且 `r` 就是保存 `x` 的 `AltResult`，直接复用 `r`；`encodeRelay` 对原始异常补包，导致下游看到 `CompletionException` |
| 读取 | `reportGet` / `reportJoin` / `resultNow` / `exceptionNow` / `state` | `get()` 解一层 `CompletionException` 后抛 `ExecutionException(cause)`；`join()` 直接抛 `CompletionException`；`CancellationException` 直接抛 `CancellationException`；`resultNow` / `exceptionNow` 按各自契约返回或抛 ISE |

`wrapInCompletionException` 与 `wrapInExecutionException` 在 JDK 25 里还处理了「异常对象的 `toString()` 本身抛异常」这一极端情况：它们先 `try { message = t.toString(); } catch (Throwable unknown) { message = ""; suppressed = unknown; }`，构造包装异常后再把 `suppressed` 作为 suppressed 异常挂上去（message 取空串），保证 `get()` / `join()` 不会因为一个坏掉的 `toString` 实现而直接炸出未预期异常。

### Cancellation Propagation: Raw at the Source, Wrapped Downstream

取消是一个特别容易误解的案例。看源码的两条路径：

- 对源 future 调 `cancel(true)`：`result` 里存的是 `AltResult(new CancellationException())`（原始异常）。直接对源 `join()` 时，`reportJoin` 见到 `ex instanceof CancellationException`，抛出一个新的 `CancellationException("join", x)`；`get()` 同理抛 `CancellationException`；`isCancelled()` / `state()` 都识别为取消。
- 对挂了 `thenApply` 的源取消：`UniApply.tryFire` 见到源 `AltResult(ex != null)`，调用 `d.completeThrowable(x, r)`；而 `completeThrowable(x, r)` 的 `encodeThrowable(x, r)` 见到 `CancellationException` **不是** `CompletionException`，于是包成 `CompletionException(message, CancellationException)` 存入下游 `d`。因此 `cancel` 的 javadoc 明确说：“Dependent CompletableFutures that have not already completed will also complete exceptionally, with a CompletionException caused by this CancellationException”。

这带来三个实际后果：

1. 下游 `d.join()` 抛的是 `CompletionException`（cause 是 `CancellationException`），不是直接的 `CancellationException`；`d.isCancelled()` 为 `false`，`d.state()` 是 `FAILED` 而不是 `CANCELLED`，`d.exceptionNow()` 返回包在 `CompletionException` 里的 `CancellationException`（因为它只排除顶层是 `CancellationException` 的情况，脱一层后就可见了）。
2. `exceptionally` / `handle` 能捕获取消：`UniExceptionally.uniExceptionally` 只判断 `r instanceof AltResult && (x=((AltResult)r).ex) != null`，取消也是异常完成，所以 `fn.apply(CancellationException)` 会执行，返回正常值即可恢复下游；`uniHandle` 同样把 `(null, CancellationException)` 交给用户函数。`whenComplete` 的回调也会收到 `(null, CancellationException)`，但回调完成后若没有恢复，仍用原 `x` 走 `completeThrowable(x, r)`，下游继续异常。
3. `CompletionException` 不会因为接力层数多而重复包：`encodeThrowable(x, r)` 的 `x instanceof CompletionException` 检查与同对象复用避免了每层新增包装；`reportJoin` 也不拆 `CompletionException` 的 cause，保持原始异常链。

### whenComplete, handle, exceptionally

三者的区别直接对应源码里的完成方式：

- **`whenComplete`**：无论正常/异常都执行 `BiConsumer`，完成 downstream 时通常透传源结果；回调自己抛异常时的处理很特别：

  ```java
  final boolean uniWhenComplete(Object r,
                                BiConsumer<? super T,? super Throwable> f,
                                UniWhenComplete<T> c) {
      T t; Throwable x = null;
      if (result == null) {
          try {
              if (c != null && !c.claim())
                  return false;
              if (r instanceof AltResult) {
                  x = ((AltResult)r).ex;
                  t = null;
              } else {
                  @SuppressWarnings("unchecked") T tr = (T) r;
                  t = tr;
              }
              f.accept(t, x);
              if (x == null) {
                  internalComplete(r);
                  return true;
              }
          } catch (Throwable ex) {
              if (x == null)
                  x = ex;
              else if (x != ex)
                  x.addSuppressed(ex);
          }
          completeThrowable(x, r);
      }
      return true;
  }
  ```

  如果源正常（`x == null`）而回调抛出 `ex`，则新异常成为下游异常；如果源本来就异常（`x != null`）且回调又抛 `ex`，**保留源异常**并把回调异常 `addSuppressed` 到源异常上（不是替换），随后 `completeThrowable(x, r)` 透传源异常。所以 `whenComplete` 的错误处理动作里抛异常，不会覆盖原始失败原因。

- **`handle`**：`BiFunction(T, Throwable)`，源无论正常还是异常都调用；返回值成为下游结果（`completeValue(f.apply(s, x))`），自身抛异常则下游异常。这是「既可以消费异常也可以把它变成正常结果」的恢复入口；`x` 为 `null` 表示源正常，`s` 为 `null` 表示源异常。
- **`exceptionally`**：仅在 `AltResult` 且 `ex != null` 时调用 `fn.apply(x)`；源正常或 `NIL` 时直接 `internalComplete(r)` 原样透传。它只处理异常分支，不能观察正常值。`exceptionallyAsync` / `exceptionallyCompose*`（JDK 12）只是把动作放到 executor、或允许返回 `CompletionStage` 并拍平（`UniComposeExceptionally` 内部同样用 `UniRelay` 把内层 future 接到下游）。

## Subclassing and Defensive Views

### newIncompleteFuture and defaultExecutor

实例 stage 方法里的下游 future 统一通过 `newIncompleteFuture()` 创建，这让子类可以给整条链换返回类型；默认异步执行器通过 `defaultExecutor()` 获取。一个典型子类同时覆盖这两个钩子（并禁用 `obtrude*`）即可让 `thenApply` / `thenCompose` 等返回自己的类型、默认异步跑自己的执行器：

```java
public <U> CompletableFuture<U> newIncompleteFuture() {
    return new CompletableFuture<U>();
}

public Executor defaultExecutor() {
    return ASYNC_POOL;
}
```

需要区别「实例方法」与「静态入口」：

- `thenApply` / `thenCompose` / `thenCombine` / `exceptionally` / `whenComplete` / `handle` 等实例方法：`newIncompleteFuture()` 生效；无 executor 的 `*Async` 变体走 `defaultExecutor()`。
- `supplyAsync` / `runAsync` / `allOf` / `anyOf` / `completedStage` / `failedStage` / `completedFuture` / `failedFuture` 是静态方法，内部 `new CompletableFuture<>()` 或 `new MinimalStage<>()`，**不受子类 `newIncompleteFuture()` 影响**；`anyOf` 单参数分支反而调用 `uniCopyStage(cfs[0])`，结果类型取自入参自己的 `newIncompleteFuture()`。
- `copy()` 通过 `uniCopyStage(this)` 使用源的 `newIncompleteFuture()`，因此子类调用 `copy()` 得到子类实例；`minimalCompletionStage()` 固定返回内部 `MinimalStage`。
- `orTimeout` / `completeOnTimeout` 固定使用 `ASYNC_POOL` 的 `DelayScheduler`，不经过子类的 `defaultExecutor()`。

### copy, minimalCompletionStage, and MinimalStage

- **`copy()`**：生成一个「同结果、独立完成权」的新 future。源已完成时 `d.result = encodeRelay(r)`；未完成时给源压一个 `UniRelay`，源完成后转发给 `d`。因为 `d` 是独立对象，客户端完成 `d` 不会影响源 future；反过来源 future 之后完成时 `UniRelay` 看到 `d.result != null` 会跳过。
- **`minimalCompletionStage()`**：返回一个 `MinimalStage<T>` 实例（`CompletableFuture` 的私有静态子类），它覆盖了几乎所有直接操作和阻塞读取方法并抛 `UnsupportedOperationException`：`get` / `join` / `getNow` / `resultNow` / `exceptionNow` / `complete` / `completeExceptionally` / `cancel` / `obtrude*` / `isDone` / `isCancelled` / `isCompletedExceptionally` / `state` / `orTimeout` / `completeOnTimeout` / `completeAsync` 全部不可直接用；只保留 `CompletionStage` 的组合方法（返回的仍是 `MinimalStage`）。要读结果时，`toCompletableFuture()` 会生成一个新的普通 `CompletableFuture`：源已完成时 `new CompletableFuture<T>(encodeRelay(r))`，否则压 `UniRelay` 过去，返回的 future 可以正常 `join`。
- `completedStage(v)` / `failedStage(ex)` 返回的也是 `MinimalStage`（分别用 `NIL`/值 与 `AltResult(ex)` 预完成），适合只暴露组合接口；`minimalCompletionStage()` 里 `failedStage` 的异常同样是未经 `encodeThrowable` 的原始 `ex`。

## Pitfalls Checklist

1. **在非 async 回调里假设线程身份或读写 `ThreadLocal`**：`thenApply` 里的动作可能运行在完成源的线程上（也可能运行在任意随后调用完成方法的线程），不是「当前调用 `thenApply` 的线程」。需要每任务上下文时用显式参数、[ScopedValue](/docs/CS/Java/JDK/Concurrency/ScopedValues.md)，或在 `*Async` 变体传入明确执行器；[ThreadLocal](/docs/CS/Java/JDK/Concurrency/ThreadLocal.md) 在复用线程池上还叠加清理问题。
2. **把阻塞 I/O 丢给无 executor 的 `supplyAsync`**：默认走 `ASYNC_POOL`（commonPool 单例），会占用公共池工作线程并影响同 JVM 内所有并行流 / 其他异步任务；阻塞任务应显式传自己的 [ThreadPoolExecutor](/docs/CS/Java/JDK/Concurrency/ThreadPoolExecutor.md)、虚拟线程执行器或专用池。
3. **链路末端不读也不接异常**：`thenApply` 抛出的异常沿链传播到被遗忘的末端 future，不 `join()` / `handle()` / `exceptionally()` 就永远看不到；且 `whenComplete` 只观察不吞异常，真正恢复要用 `handle` / `exceptionally` / `exceptionallyCompose`（或在 `whenComplete` 内自行处理）。
4. **以为取消下游也是 `CancellationException` / `isCancelled()==true`**：只有直接对源 `cancel` 的 future 保持顶层取消语义；它的下游收到的是 `CompletionException` 包着 `CancellationException`，下游 `isCancelled()` 为 `false`、`state()` 为 `FAILED`。
5. **用 `allOf(...).join()` 期望 fail-fast**：`BiRelay` 需要左右子树都完成才触发，`allOf` 会等所有输入完成后再报告异常；要第一个失败就停，需要自己监听或改用 `anyOf` + 显式取消其余任务。
6. **以为 `anyOf` 会取消输家**：它只在赢家完成后 `cleanStack` 去掉等待节点，不取消其他 future，也不中断其计算；需要取消时自己调用 `cancel` 或使用 `StructuredTaskScope` 的作用域取消（见 [StructuredTaskScope](/docs/CS/Java/JDK/Concurrency/StructuredTaskScope.md)）。
7. **用 `obtrude*` 做常规状态更新；以为 `completeAsync` 一定会执行 supplier**：`obtrude*` 直接覆盖结果且不回滚已触发的下游；`completeAsync` 的 `AsyncSupply.run()` 在 `d.result != null` 时跳过 supplier（但仍会 `postComplete()`）。`completeExceptionally(new CancellationException())` 与 `cancel` 在 `state()` 看来都是取消。
8. **在超时链的非 async 回调里做长阻塞**：`orTimeout` / `completeOnTimeout` 的 `Timeout` 以 immediate 模式由 `DelayScheduler` 线程直接执行，后续非 async 回调也可能落在这条单线程调度器上；自定义 `delayedExecutor` 的 `execute` 调用也发生在调度器线程，阻塞它会拖住该 JVM 内所有基于同一池的超时调度。
9. **依赖 `getNumberOfDependents()` / `toString()` 做同步判断**：它们无同步地遍历 `stack`，只适合监控与排障，不能作为状态协议。
10. **以为 `newIncompleteFuture` 会影响静态方法或超时调度**：`allOf` / `anyOf` / `supplyAsync` / `runAsync` / `completedStage` 等静态入口创建基类实例；`orTimeout` / `completeOnTimeout` 固定使用 `ASYNC_POOL` 的 `DelayScheduler`。

## LTS Differences

| LTS | CompletableFuture 变化 |
| :-- | :-- |
| 8 | 随 [JEP 155](https://openjdk.org/jeps/155) 首次引入：实现 `Future` + `CompletionStage`，提供 `thenApply` / `thenCompose` / `thenCombine` / `allOf` / `anyOf` / `handle` / `exceptionally` 等组合算子与 `complete` / `completeExceptionally` 显式完成。注意 JDK 8 源码里默认异步执行器用 `USE_COMMON_POOL` 判断 `ForkJoinPool.getCommonPoolParallelism() > 1`，否则退回 `ThreadPerTaskExecutor`（每个任务新建线程）；**不要把这个旧实现套到 JDK 25 上** |
| 11 | 9（[JEP 266](https://openjdk.org/jeps/266)）补齐扩展点与超时：`newIncompleteFuture` / `defaultExecutor` / `copy` / `minimalCompletionStage` / `completeAsync` / `orTimeout` / `completeOnTimeout` / `delayedExecutor` / `completedStage` / `failedFuture` / `failedStage`（均 `@since 9`）；10、11 本身无新增 API |
| 17 | 12 新增 `exceptionallyAsync` / `exceptionallyCompose` / `exceptionallyComposeAsync`（`@since 12`），异常恢复也可异步化或返回 stage；13–17 无其他新增 |
| 21 | 19 新增非阻塞终态读取：`resultNow()` / `exceptionNow()` / `state()`（`@since 19`，`state()` 返回 `Future.State`：`RUNNING` / `SUCCESS` / `FAILED` / `CANCELLED`）；21 本身无新 API，虚拟线程只影响传入的执行器选择 |
| 25 | 22–25 无新增公共 API（`CompletableFuture.java` 最新 `@since` 停在 19）；默认异步执行器字段为 `ForkJoinPool.asyncCommonPool()`（并行度 0 拉到 2），超时与 `delayedExecutor` 使用 `ForkJoinPool` 内部 `DelayScheduler` 守护线程（4 叉堆 + pending Treiber 队列 + immediate 模式）；`ForkJoinPool` 在 25 新增 `schedule` / `scheduleAtFixedRate` / `scheduleWithFixedDelay`（`@since 25`），但不是 `CompletableFuture` 的新方法；需要虚拟线程时仍在 `*Async` 显式传 `Executors.newVirtualThreadPerTaskExecutor()` |

## Links

- [Future](/docs/CS/Java/JDK/Concurrency/Future.md)
- [Concurrency](/docs/CS/Java/JDK/Concurrency/Concurrency.md)
- [ThreadPoolExecutor](/docs/CS/Java/JDK/Concurrency/ThreadPoolExecutor.md)
- [ForkJoinPool](/docs/CS/Java/JDK/Concurrency/ForkJoinPool.md)
- [VirtualThread](/docs/CS/Java/JDK/Concurrency/VirtualThread.md)
- [StructuredTaskScope](/docs/CS/Java/JDK/Concurrency/StructuredTaskScope.md)

## References

1. [CompletableFuture (Java SE 25 & JDK 25)](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/CompletableFuture.html)
2. [JEP 155: Concurrency Updates](https://openjdk.org/jeps/155)
3. [JEP 266: More Concurrency Updates](https://openjdk.org/jeps/266)
4. [OpenJDK jdk25u CompletableFuture.java (jdk-25.0.5-ga)](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/java.base/share/classes/java/util/concurrent/CompletableFuture.java)
5. [OpenJDK jdk25u DelayScheduler.java (jdk-25.0.5-ga)](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/java.base/share/classes/java/util/concurrent/DelayScheduler.java)
6. [Concurrency JSR-166 Interest Site](http://gee.cs.oswego.edu/dl/concurrency-interest/index.html)