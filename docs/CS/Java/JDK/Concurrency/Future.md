## Introduction



### Future Hierarchy

![Future 家族：接口分层与常见实现](./img/future-hierarchy-sketch.svg)

<p style="text-align: center;">图 1. Future 家族：接口分层与常见实现：顶层 Future 定义 get/cancel/isDone；RunnableFuture 合并 Runnable 与 Future，由 FutureTask 实现；CompletableFuture 直接实现 Future 与 CompletionStage；ForkJoinTask 经 ForkJoinPool 调度，是另一条并行任务分支</p>

我们可以通过 [Thread](/docs/CS/Java/JDK/Concurrency/Thread.md) 对象以 **Runnable** 作为任务目标来创建线程，也可以使用 **FutureTask** 来获取 **Future**。

### Runnable

任何希望其实例被**线程执行**的类都应实现 Runnable 接口，并且必须定义一个无参方法 **run**。
该接口旨在为那些希望在自身活跃期间执行代码的对象提供统一的协议。**Thread 类本身即实现了 Runnable 接口。**

实现了 Runnable 接口的类无需继承 Thread 即可运行——只需创建 Thread 实例并将自身作为任务目标传入即可。这一点很重要：除非开发者确实打算修改或增强类的基础行为，否则不应通过继承 Thread 来实现。

```java
@FunctionalInterface
public interface Runnable {

    public abstract void run();
}
```



### Callable

Callable 表示一个**有返回值且可能抛出异常**的任务，实现类需定义一个无参方法 **call**。

**Runnable 不返回结果，也不能抛出受检异常。**

**Callable 接口与 Runnable 类似**，二者都是为那些实例可能被其他线程执行的类而设计的。 

**Executors** 类中提供了一些工具方法，可将其他常见形式转换为 Callable 类。

```java
@FunctionalInterface
public interface Callable<V> {
    /**
     * Computes a result, or throws an exception if unable to do so.
     */
    V call() throws Exception;
}
```





AccessController 类用于执行访问控制操作与决策。
更具体地说，AccessController 类用于以下三个目的：

1. 依据当前生效的安全策略，决定是否允许对关键系统资源的访问；
2. 将代码标记为"特权（privileged）"状态，从而影响后续的访问判定；
3. 获取当前调用上下文的"快照（snapshot）"，以便基于所保存的上下文在不同的上下文中做出访问控制决策。



### PrivilegedCallable

```java
/**
 * A callable that runs under established access control settings
 */
static final class PrivilegedCallable<T> implements Callable<T> {
    private final Callable<T> task;
    private final AccessControlContext acc;

    PrivilegedCallable(Callable<T> task) {
        this.task = task;
        this.acc = AccessController.getContext();
    }

    public T call() throws Exception {
        try {
            return AccessController.doPrivileged(
                new PrivilegedExceptionAction<T>() {
                    public T run() throws Exception {
                        return task.call();
                    }
                }, acc);
        } catch (PrivilegedActionException e) {
            throw e.getException();
        }
    }
}
```



```java
/**
 * A callable that runs under established access control settings and
 * current ClassLoader
 */
static final class PrivilegedCallableUsingCurrentClassLoader<T> implements Callable<T> {
    private final Callable<T> task;
    private final AccessControlContext acc;
    private final ClassLoader ccl;

    PrivilegedCallableUsingCurrentClassLoader(Callable<T> task) {
        SecurityManager sm = System.getSecurityManager();
        if (sm != null) {
            // Calls to getContextClassLoader from this class
            // never trigger a security check, but we check
            // whether our callers have this permission anyways.
            sm.checkPermission(SecurityConstants.GET_CLASSLOADER_PERMISSION);

            // Whether setContextClassLoader turns out to be necessary
            // or not, we fail fast if permission is not available.
            sm.checkPermission(new RuntimePermission("setContextClassLoader"));
        }
        this.task = task;
        this.acc = AccessController.getContext();
        this.ccl = Thread.currentThread().getContextClassLoader();
    }

    public T call() throws Exception {
        try {
            return AccessController.doPrivileged(
                new PrivilegedExceptionAction<T>() {
                    public T run() throws Exception {
                        Thread t = Thread.currentThread();
                        ClassLoader cl = t.getContextClassLoader();
                        if (ccl == cl) {
                            return task.call();
                        } else {
                            t.setContextClassLoader(ccl);
                            try {
                                return task.call();
                            } finally {
                                t.setContextClassLoader(cl);
                            }
                        }
                    }
                }, acc);
        } catch (PrivilegedActionException e) {
            throw e.getException();
        }
    }
}
```



### AccessControlContext

```java
/**
 * This method takes a "snapshot" of the current calling context, which
 * includes the current Thread's inherited AccessControlContext and any
 * limited privilege scope, and places it in an AccessControlContext object.
 * This context may then be checked at a later point, possibly in another thread.
 */
public static AccessControlContext getContext()
{
    AccessControlContext acc = getStackAccessControlContext();
    if (acc == null) {
        // all we had was privileged system code. We don't want
        // to return null though, so we construct a real ACC.
        return new AccessControlContext(null, true);
    } else {
        return acc.optimize();
    }
}

/**
 * Returns the AccessControl context. i.e., it gets
 * the protection domains of all the callers on the stack,
 * starting at the first class with a non-null
 * ProtectionDomain.
 */
private static native AccessControlContext getStackAccessControlContext();
```







## Future 



#### Example:

```java
interface ArchiveSearcher { String search(String target); }
 class App {
   ExecutorService executor = ...
   ArchiveSearcher searcher = ...
   void showSearch(String target) throws InterruptedException {
     Callable<String> task = () -> searcher.search(target);
     Future<String> future = executor.submit(task);
     displayOtherThings(); // do other things while searching
     try {
       displayText(future.get()); // use future
     } catch (ExecutionException ex) { cleanup(); return; }
   }
 }
```



**内存一致性效应（memory consistency effects）**：异步计算所执行的操作，happen-before 另一线程中在相应 Future.get() 调用之后的操作。

```java
/**
 * A {@code Future} represents the result of an asynchronous
 * computation.  Methods are provided to check if the computation is
 * complete, to wait for its completion, and to retrieve the result of
 * the computation.  The result can only be retrieved using method
 * {@code get} when the computation has completed, blocking if
 * necessary until it is ready.  Cancellation is performed by the
 * {@code cancel} method.  Additional methods are provided to
 * determine if the task completed normally or was cancelled. Once a
 * computation has completed, the computation cannot be cancelled.
 * If you would like to use a {@code Future} for the sake
 * of cancellability but not provide a usable result, you can
 * declare types of the form {@code Future<?>} and
 * return {@code null} as a result of the underlying task.
 */
public interface Future<V> {

    /**
     * Attempts to cancel execution of this task.  This attempt will
     * fail if the task has already completed, has already been cancelled,
     * or could not be cancelled for some other reason. If successful,
     * and this task has not started when {@code cancel} is called,
     * this task should never run.  If the task has already started,
     * then the {@code mayInterruptIfRunning} parameter determines
     * whether the thread executing this task should be interrupted in
     * an attempt to stop the task.
     *
     * <p>After this method returns, subsequent calls to {@link #isDone} will
     * always return {@code true}.  Subsequent calls to {@link #isCancelled}
     * will always return {@code true} if this method returned {@code true}.
     */
    boolean cancel(boolean mayInterruptIfRunning);

    // Returns {@code true} if this task was cancelled before it completed normally.
    boolean isCancelled();

    // Returns {@code true} if this task completed.
    boolean isDone();

    // Waits if necessary for the computation to complete, and then retrieves its result.
    V get() throws InterruptedException, ExecutionException;

    // Waits if necessary for at most the given time for the computation to complete, and then retrieves its result, if available
    V get(long timeout, TimeUnit unit)
        throws InterruptedException, ExecutionException, TimeoutException;
}
```



### RunnableFuture

既是 Future 又是 Runnable 的接口。run 方法成功执行会导致 Future 完成，并**允许获取其结果**。

```java
public interface RunnableFuture<V> extends Runnable, Future<V> {
    // Sets this Future to the result of its computation unless it has been cancelled.
    void run();
}
```



## FutureTask

**可取消的异步计算**。
该类为 *Future* 提供了基础实现，包含启动与取消计算、查询计算是否完成以及获取计算结果的方法。

只有在计算完成后才能获取结果；若计算尚未完成，**get 方法将阻塞**。
一旦计算完成，就**无法重新启动或取消（除非通过 runAndReset 调用计算）**。

FutureTask 可用于包装一个 *Callable* 或 *Runnable* 对象。
由于 FutureTask 实现了 Runnable，它可以被提交给一个 **Executor** 执行。
例如，上面用 submit 的写法可以替换为：

```
FutureTask future = new FutureTask<>(task);
executor.execute(future);
```

除了作为独立类使用外，该类还提供了一些 protected 方法，在创建自定义任务类时可能会有用。



参见 [Piggybacking Case Study: FutureTask in JDK 25 - JMM](/docs/CS/Java/JDK/Concurrency/JMM.md?id=piggybacking-case-study-futuretask-in-jdk-25)

```java
public class FutureTask<V> implements RunnableFuture<V> {

    /** The underlying callable; nulled out after running */
    private Callable<V> callable;
    /** The result to return or exception to throw from get() */
    private Object outcome; // non-volatile, protected by state reads/writes
    /** The thread running the callable; CASed during run() */
    private volatile Thread runner;
    /** Treiber stack of waiting threads */
    private volatile WaitNode waiters;
}
```



### state

**修订说明**：
这与该类早期依赖 AbstractQueuedSynchronizer 的版本不同，主要目的是避免在取消竞争期间保留中断状态时给用户带来意外行为。
当前设计的同步控制依赖于通过 CAS 更新的 "state" 字段来跟踪完成情况，同时使用一个简单的 Treiber 栈来保存等待线程。



任务的运行状态，初始为 NEW。

运行状态只有在 set、setException 和 cancel 方法中才会转换到终态。

在完成过程中，state 可能会短暂地取 COMPLETING（正在设置 outcome 期间）或 INTERRUPTING（仅为满足 cancel(true) 而中断 runner 期间）这样的中间值。从中间状态到终态的转换使用代价更低的 ordered/lazy 写，因为这些值是唯一的、无法再被修改。

可能的状态转换：

![FutureTask 的状态机：NEW 出发，只能落在一个终态](./img/futuretask-state-sketch.svg)

<p style="text-align: center;">图 2. FutureTask 的状态机：NEW 出发，只能落在一个终态：正常完成从 NEW 经 COMPLETING 到 NORMAL，异常经 COMPLETING 到 EXCEPTIONAL；cancel(false) 直接到 CANCELLED，cancel(true) 经 INTERRUPTING 到 INTERRUPTED；终态一旦写入不再改变</p>




```java
private volatile int state;
private static final int NEW          = 0;
private static final int COMPLETING   = 1;
private static final int NORMAL       = 2;
private static final int EXCEPTIONAL  = 3;
private static final int CANCELLED    = 4;
private static final int INTERRUPTING = 5;
private static final int INTERRUPTED  = 6;
```





构造方法

```java
public class FutureTask<V> implements RunnableFuture<V> {
    public FutureTask(Callable<V> callable) {
        if (callable == null)
            throw new NullPointerException();
        this.callable = callable;
        this.state = NEW;       // ensure visibility of callable
    }

    public FutureTask(Runnable runnable, V result) {
        this.callable = Executors.callable(runnable, result); // Adapater pattern
        this.state = NEW;       // ensure visibility of callable
    }

    // Executors#callable()
    public static <T> Callable<T> callable(Runnable task, T result) {
        if (task == null)
            throw new NullPointerException();
        return new RunnableAdapter<T>(task, result);
    }
}

static final class RunnableAdapter<T> implements Callable<T> {
    final Runnable task;
    final T result;
    RunnableAdapter(Runnable task, T result) {
        this.task = task;
        this.result = result;
    }
    public T call() {
        task.run();
        return result;
    }
}
```





### run



```java
public class FutureTask<V> implements RunnableFuture<V> {
    public void run() {
        if (state != NEW ||
                !RUNNER.compareAndSet(this, null, Thread.currentThread())) // CAS set runner
            return;
        try {
            Callable<V> c = callable;
            if (c != null && state == NEW) {
                V result;
                boolean ran;
                try {
                    result = c.call();
                    ran = true;
                } catch (Throwable ex) {
                    result = null;
                    ran = false;
                    setException(ex);
                }
                if (ran)
                    set(result);
            }
        } finally {
            // runner must be non-null until state is settled to
            // prevent concurrent calls to run()
            runner = null;
            // state must be re-read after nulling runner to prevent leaked interrupts
            int s = state;
            if (s >= INTERRUPTING)
                handlePossibleCancellationInterrupt(s);
        }
    }

    protected void set(V v) {
        if (STATE.compareAndSet(this, NEW, COMPLETING)) {
            outcome = v;
            STATE.setRelease(this, NORMAL); // final state
            finishCompletion();
        }
    }

    protected void setException(Throwable t) {
        if (STATE.compareAndSet(this, NEW, COMPLETING)) {
            outcome = t;
            STATE.setRelease(this, EXCEPTIONAL); // final state
            finishCompletion();
        }
    }
}
```



### handlePossibleCancellationInterrupt

确保可能由 cancel(true) 引发的中断，只会在任务处于 run 或 runAndReset 期间被投递给该任务。

源码注释里的 `Thread.interrupted()` 已被注释掉，这不是遗漏：任务可能把中断当作与调用方通信的独立机制，而 `cancel(true)` 只负责在 `INTERRUPTING` 阶段中断 runner。FutureTask 无法区分“取消造成的中断”和任务自己的中断，主动清空会把后者一并吞掉，因此这里只等待 `state` 离开 `INTERRUPTING`，把中断状态留给任务和上层处理。

```java
private void handlePossibleCancellationInterrupt(int s) {
    // It is possible for our interrupter to stall before getting a
    // chance to interrupt us.  Let's spin-wait patiently.
    if (s == INTERRUPTING)
        while (state == INTERRUPTING)
            Thread.yield(); // wait out pending interrupt

    // assert state == INTERRUPTED;

    // We want to clear any interrupt we may have received from
    // cancel(true).  However, it is permissible to use interrupts
    // as an independent mechanism for a task to communicate with
    // its caller, and there is no way to clear only the
    // cancellation interrupt.
    //
    // Thread.interrupted();
}
```



### finishCompletion

```java
/**
 * Removes and signals all waiting threads, invokes done(), and
 * nulls out callable.
 */
private void finishCompletion() {
    // assert state > COMPLETING;
    for (WaitNode q; (q = waiters) != null;) {
        if (WAITERS.weakCompareAndSet(this, q, null)) {
            for (;;) {
                Thread t = q.thread;
                if (t != null) {
                    q.thread = null;
                    LockSupport.unpark(t);
                }
                WaitNode next = q.next;
                if (next == null)
                    break;
                q.next = null; // unlink to help gc
                q = next;
            }
            break;
        }
    }

    done();

    callable = null;        // to reduce footprint
}
```

```java
public class FutureTask<V> implements RunnableFuture<V> {
    

    /**
     * Returns result or throws exception for completed task.
     *
     * @param s completed state value
     */
    @SuppressWarnings("unchecked")
    private V report(int s) throws ExecutionException {
        Object x = outcome;
        if (s == NORMAL)
            return (V)x;
        if (s >= CANCELLED)
            throw new CancellationException();
        throw new ExecutionException((Throwable)x);
    }

    

    public boolean isCancelled() {
        return state >= CANCELLED;
    }

    public boolean isDone() {
        return state != NEW;
    }

    public boolean cancel(boolean mayInterruptIfRunning) {
        if (!(state == NEW &&
              UNSAFE.compareAndSwapInt(this, stateOffset, NEW,
                  mayInterruptIfRunning ? INTERRUPTING : CANCELLED)))
            return false;
        try {    // in case call to interrupt throws exception
            if (mayInterruptIfRunning) {
                try {
                    Thread t = runner;
                    if (t != null)
                        t.interrupt();
                } finally { // final state
                    UNSAFE.putOrderedInt(this, stateOffset, INTERRUPTED);
                }
            }
        } finally {
            finishCompletion();
        }
        return true;
    }

    /**
     * @throws CancellationException {@inheritDoc}
     */
    public V get() throws InterruptedException, ExecutionException {
        int s = state;
        if (s <= COMPLETING)
            s = awaitDone(false, 0L);
        return report(s);
    }

    /**
     * @throws CancellationException {@inheritDoc}
     */
    public V get(long timeout, TimeUnit unit)
        throws InterruptedException, ExecutionException, TimeoutException {
        if (unit == null)
            throw new NullPointerException();
        int s = state;
        if (s <= COMPLETING &&
            (s = awaitDone(true, unit.toNanos(timeout))) <= COMPLETING)
            throw new TimeoutException();
        return report(s);
    }

    /**
     * Protected method invoked when this task transitions to state
     * {@code isDone} (whether normally or via cancellation). The
     * default implementation does nothing.  Subclasses may override
     * this method to invoke completion callbacks or perform
     * bookkeeping. Note that you can query status inside the
     * implementation of this method to determine whether this task
     * has been cancelled.
     */
    protected void done() { }

    /**
     * Sets the result of this future to the given value unless
     * this future has already been set or has been cancelled.
     *
     * <p>This method is invoked internally by the {@link #run} method
     * upon successful completion of the computation.
     *
     * @param v the value
     */
    protected void set(V v) {
        if (UNSAFE.compareAndSwapInt(this, stateOffset, NEW, COMPLETING)) {
            outcome = v;
            UNSAFE.putOrderedInt(this, stateOffset, NORMAL); // final state
            finishCompletion();
        }
    }

    /**
     * Causes this future to report an {@link ExecutionException}
     * with the given throwable as its cause, unless this future has
     * already been set or has been cancelled.
     *
     * <p>This method is invoked internally by the {@link #run} method
     * upon failure of the computation.
     *
     * @param t the cause of failure
     */
    protected void setException(Throwable t) {
        if (UNSAFE.compareAndSwapInt(this, stateOffset, NEW, COMPLETING)) {
            outcome = t;
            UNSAFE.putOrderedInt(this, stateOffset, EXCEPTIONAL); // final state
            finishCompletion();
        }
    }

    public void run() {
        if (state != NEW ||
            !UNSAFE.compareAndSwapObject(this, runnerOffset,
                                         null, Thread.currentThread()))
            return;
        try {
            Callable<V> c = callable;
            if (c != null && state == NEW) {
                V result;
                boolean ran;
                try {
                    result = c.call();
                    ran = true;
                } catch (Throwable ex) {
                    result = null;
                    ran = false;
                    setException(ex);
                }
                if (ran)
                    set(result);
            }
        } finally {
            // runner must be non-null until state is settled to
            // prevent concurrent calls to run()
            runner = null;
            // state must be re-read after nulling runner to prevent
            // leaked interrupts
            int s = state;
            if (s >= INTERRUPTING)
                handlePossibleCancellationInterrupt(s);
        }
    }

    /**
     * Executes the computation without setting its result, and then
     * resets this future to initial state, failing to do so if the
     * computation encounters an exception or is cancelled.  This is
     * designed for use with tasks that intrinsically execute more
     * than once.
     *
     * @return {@code true} if successfully run and reset
     */
    protected boolean runAndReset() {
        if (state != NEW ||
            !UNSAFE.compareAndSwapObject(this, runnerOffset,
                                         null, Thread.currentThread()))
            return false;
        boolean ran = false;
        int s = state;
        try {
            Callable<V> c = callable;
            if (c != null && s == NEW) {
                try {
                    c.call(); // don't set result
                    ran = true;
                } catch (Throwable ex) {
                    setException(ex);
                }
            }
        } finally {
            // runner must be non-null until state is settled to
            // prevent concurrent calls to run()
            runner = null;
            // state must be re-read after nulling runner to prevent
            // leaked interrupts
            s = state;
            if (s >= INTERRUPTING)
                handlePossibleCancellationInterrupt(s);
        }
        return ran && s == NEW;
    }

    /**
     * Ensures that any interrupt from a possible cancel(true) is only
     * delivered to a task while in run or runAndReset.
     */
    private void handlePossibleCancellationInterrupt(int s) {
        // It is possible for our interrupter to stall before getting a
        // chance to interrupt us.  Let's spin-wait patiently.
        if (s == INTERRUPTING)
            while (state == INTERRUPTING)
                Thread.yield(); // wait out pending interrupt

        // assert state == INTERRUPTED;

        // We want to clear any interrupt we may have received from
        // cancel(true).  However, it is permissible to use interrupts
        // as an independent mechanism for a task to communicate with
        // its caller, and there is no way to clear only the
        // cancellation interrupt.
        //
        // Thread.interrupted();
    }

    /**
     * Removes and signals all waiting threads, invokes done(), and
     * nulls out callable.
     */
    private void finishCompletion() {
        // assert state > COMPLETING;
        for (WaitNode q; (q = waiters) != null;) {
            if (UNSAFE.compareAndSwapObject(this, waitersOffset, q, null)) {
                for (;;) {
                    Thread t = q.thread;
                    if (t != null) {
                        q.thread = null;
                        LockSupport.unpark(t);
                    }
                    WaitNode next = q.next;
                    if (next == null)
                        break;
                    q.next = null; // unlink to help gc
                    q = next;
                }
                break;
            }
        }

        done();

        callable = null;        // to reduce footprint
    }

    /**
     * Awaits completion or aborts on interrupt or timeout.
     *
     * @param timed true if use timed waits
     * @param nanos time to wait, if timed
     * @return state upon completion
     */
    private int awaitDone(boolean timed, long nanos)
        throws InterruptedException {
        final long deadline = timed ? System.nanoTime() + nanos : 0L;
        WaitNode q = null;
        boolean queued = false;
        for (;;) {
            if (Thread.interrupted()) {
                removeWaiter(q);
                throw new InterruptedException();
            }

            int s = state;
            if (s > COMPLETING) {
                if (q != null)
                    q.thread = null;
                return s;
            }
            else if (s == COMPLETING) // cannot time out yet
                Thread.yield();
            else if (q == null)
                q = new WaitNode();
            else if (!queued)
                queued = UNSAFE.compareAndSwapObject(this, waitersOffset,
                                                     q.next = waiters, q);
            else if (timed) {
                nanos = deadline - System.nanoTime();
                if (nanos <= 0L) {
                    removeWaiter(q);
                    return state;
                }
                LockSupport.parkNanos(this, nanos);
            }
            else
                LockSupport.park(this);
        }
    }

   
}
```



### WaitNode



```java
 /**
     * Simple linked list nodes to record waiting threads in a Treiber
     * stack.  See other classes such as Phaser and SynchronousQueue
     * for more detailed explanation.
     */
    static final class WaitNode {
        volatile Thread thread;
        volatile WaitNode next;
        WaitNode() { thread = Thread.currentThread(); }
    }
```





### get

若 state 为 NEW，则会在 `Future.get()` 上阻塞。

在使用 `DiscardPolicy` 或 `DiscardOldestPolicy` 时，建议改用 `Future.get(long timeout, TimeUnit unit)`。

```java
public V get() throws InterruptedException, ExecutionException {
    int s = state;
    if (s <= COMPLETING)
        s = awaitDone(false, 0L);
    return report(s);
}

public V get(long timeout, TimeUnit unit)
    throws InterruptedException, ExecutionException, TimeoutException {
    if (unit == null)
        throw new NullPointerException();
    int s = state;
    if (s <= COMPLETING &&
        (s = awaitDone(true, unit.toNanos(timeout))) <= COMPLETING)
        throw new TimeoutException();
    return report(s);
}


// Returns result or throws exception for completed task.
@SuppressWarnings("unchecked")
private V report(int s) throws ExecutionException {
  Object x = outcome;
  if (s == NORMAL)
    return (V)x;
  if (s >= CANCELLED)
    throw new CancellationException();
  throw new ExecutionException((Throwable)x);
}
```



#### awaitDone

等待完成，或在被中断或超时时中止。

下面的代码非常精妙，旨在实现以下目标：
- 每次调用 park 时恰好调用一次 nanoTime
- 若 nanos <= 0L，则立即返回，不分配对象也不调用 nanoTime
- 若 nanos == Long.MIN_VALUE，避免下溢
- 若 nanos == Long.MAX_VALUE，且 nanoTime 非单调并发生虚假唤醒，最坏情况也只是 park 自旋一段时间

```java
private int awaitDone(boolean timed, long nanos)
    throws InterruptedException {
    long startTime = 0L;    // Special value 0L means not yet parked
    WaitNode q = null;
    boolean queued = false;
    for (;;) {
        int s = state;
        if (s > COMPLETING) {
            if (q != null)
                q.thread = null;
            return s;
        }
        else if (s == COMPLETING)
            // We may have already promised (via isDone) that we are done
            // so never return empty-handed or throw InterruptedException
            Thread.yield();
        else if (Thread.interrupted()) {
            removeWaiter(q);
            throw new InterruptedException();
        }
        else if (q == null) {
            if (timed && nanos <= 0L)
                return s;
            q = new WaitNode();
        }
        else if (!queued)
            queued = WAITERS.weakCompareAndSet(this, q.next = waiters, q);
        else if (timed) {
            final long parkNanos;
            if (startTime == 0L) { // first time
                startTime = System.nanoTime();
                if (startTime == 0L)
                    startTime = 1L;
                parkNanos = nanos;
            } else {
                long elapsed = System.nanoTime() - startTime;
                if (elapsed >= nanos) {
                    removeWaiter(q);
                    return state;
                }
                parkNanos = nanos - elapsed;
            }
            // nanoTime may be slow; recheck before parking
            if (state < COMPLETING)
                LockSupport.parkNanos(this, parkNanos);
        }
        else
            LockSupport.park(this);
    }
}
```



#### removeWaiter

尝试断开（unlink）超时或中断的等待节点，以避免垃圾堆积。内部节点直接摘除而无需使用 *CAS*，因为即便被释放方（releaser）遍历到也无妨。为避免对已移除节点进行摘除带来的副作用，在出现明显竞争时会重新遍历链表。当节点数量很多时这会比较慢，但预计链表不会长到足以抵消更高开销方案的程度。

```java
 private void removeWaiter(WaitNode node) {
        if (node != null) {
            node.thread = null;
            retry:
            for (;;) {          // restart on removeWaiter race
                for (WaitNode pred = null, q = waiters, s; q != null; q = s) {
                    s = q.next;
                    if (q.thread != null)
                        pred = q;
                    else if (pred != null) {
                        pred.next = s;
                        if (pred.thread == null) // check for race
                            continue retry;
                    }
                    else if (!UNSAFE.compareAndSwapObject(this, waitersOffset,
                                                          q, s))
                        continue retry;
                }
                break;
            }
        }
    }
```



### cancel

```java
public boolean cancel(boolean mayInterruptIfRunning) {
    if (!(state == NEW && STATE.compareAndSet
          (this, NEW, mayInterruptIfRunning ? INTERRUPTING : CANCELLED)))
        return false;
    try {    // in case call to interrupt throws exception
        if (mayInterruptIfRunning) {
            try {
                Thread t = runner;
                if (t != null)
                    t.interrupt();
            } finally { // final state
                STATE.setRelease(this, INTERRUPTED);
            }
        }
    } finally {
        finishCompletion();
    }
    return true;
}
```





## CompletableFuture

> [!TIP]
>
> 本节只保留它在这条谱系里的位置；源码级机制见专篇 [CompletableFuture](/docs/CS/Java/JDK/Concurrency/CompletableFuture.md)：`result` 的四种编码与 `AltResult`、Completion Treiber 栈与 `postComplete`、`tryFire` 的 SYNC/ASYNC/NESTED 三模式、`allOf` 的 BiRelay 树与 `anyOf` 的共享数组、Signaller 阻塞等待、`DelayScheduler` 超时调度，以及异常存入/转发/读取三层的包装规则，都在那里展开。

`CompletableFuture` 同时实现 `Future` 与 `CompletionStage`：它不控制产生结果的计算，取消只是异常完成的一种形式（`cancel(true)` 与 `completeExceptionally(new CancellationException())` 等价，`mayInterruptIfRunning` 无作用）；所有 CompletionStage 方法返回新的 CompletableFuture（子类经 `newIncompleteFuture()` 定制类型），显式完成用 `complete` / `completeExceptionally`，依赖编排用 `thenApply` / `thenCompose` / `thenCombine` / `allOf` / `anyOf` 等。

与 FutureTask 的关键差异是：非 async 方法的依赖动作可能由完成源的线程执行，也可能由任何随后调用完成方法的线程执行；无 executor 的 `*Async` 方法在 JDK 25 使用 `ForkJoinPool.asyncCommonPool()`（即 commonPool 单例，并行度 0 会被拉到 2），子类可覆盖 `defaultExecutor()` 换默认执行器。源码与协作者字段均已按 `jdk-25.0.5-ga` 核对，不要再沿用旧版基于 `USE_COMMON_POOL` / `ThreadPerTaskExecutor` 的代码片段。

## LTS Differences

| LTS | Future / FutureTask / CompletableFuture 差异 |
| :-- | :-- |
| 8 | `Future` 自 5 起只有 `cancel` / `isCancelled` / `isDone` / `get` / `get(timeout, unit)` 五个方法；`FutureTask` 提供 `run` / `runAndReset`；8 新增 `CompletableFuture`（JEP 155）作为可组合的 `Future` + `CompletionStage` 实现；`Executors.callable` / `submit` 仍是最常用的桥接 |
| 11 | 9（JEP 266）给 `CompletableFuture` 补上 `orTimeout` / `completeOnTimeout` / `delayedExecutor` / `newIncompleteFuture` / `completeAsync` / `copy` / `minimalCompletionStage` 等；9–11 `Future` 接口本身没有新增方法，`FutureTask` 未变 |
| 17 | 12 `CompletableFuture` 新增 `exceptionallyAsync` / `exceptionallyCompose` / `exceptionallyComposeAsync`（`@since 12`）；12–17 `Future` 接口与 `FutureTask` 未变 |
| 21 | 19 `Future` 接口新增三个默认方法：`state()`（返回 `Future.State`）、`resultNow()`、`exceptionNow()`（均 `@since 19`），只用轮询或阻塞 `get()` 的时代结束；19 `ExecutorService` 实现 `AutoCloseable` 并提供默认 `close()`；21 虚拟线程执行器（`Executors.newVirtualThreadPerTaskExecutor()`）同样是 `ExecutorService`，提交返回 `Future` |
| 25 | 22–25 `Future` 接口、`FutureTask`、`CompletableFuture` 均无新增 API（`CompletableFuture` 最新 API 停在 19）；结构化并发仍在预览：25 JEP 505 的 `StructuredTaskScope` 以 `Subtask` 而非 `Future` 表示子任务（见 [StructuredTaskScope](/docs/CS/Java/JDK/Concurrency/StructuredTaskScope.md)） |

## Links

- [Concurrency](/docs/CS/Java/JDK/Concurrency/Concurrency.md)
- [CompletableFuture](/docs/CS/Java/JDK/Concurrency/CompletableFuture.md)
- [ThreadPool](/docs/CS/Java/JDK/Concurrency/ThreadPoolExecutor.md)
- [RxJava](/docs/CS/Framework/RxJava/RxJava.md)
- [Reactor](/docs/CS/Framework/reactor/Reactor.md)

## References
1. [FutureTask.isDone returns true when task has not yet completed](https://bugs.openjdk.java.net/browse/JDK-8073704)
