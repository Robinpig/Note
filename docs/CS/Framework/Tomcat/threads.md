## Introduction

> [!NOTE]
> 版本基线：Tomcat **11.0.26**（tag `11.0.26`）。本文所有源码片段均取自该 tag 的真实源码，按 `java/` 单树布局核对。线程池的实现在 10.1 → 11 之间动过结构（最显著的是 `ThreadPoolExecutor` 不再继承 JDK 同名类），读旧资料时请以本页为准，差异汇总见 [Version_Migration](/docs/CS/Framework/Tomcat/Version_Migration.md)。

> 源码基准：`E:\Projects\apache-tomcat-11.0.26`（11.0.26 源码树；文中路径相对其 `java/` 根，不标行号）。

一个请求从 socket 到业务代码，跨越三类线程，名字都能在 jstack 里直接认出来：

- **`Acceptor`**：负责接收连接。它只做 accept 和注册事件，不读请求体，所以永远不该出现在「请求变慢」的堆栈顶部。
- **`Poller`**：内部是一个 `Selector`，负责侦测 IO 事件。名字形如 `http-nio-8080-Poller`（11 里服务端线程名是 `-Poller`，不是旧资料里的 `-ClientPoller`）。
- **`Catalina-exec-N` / `Catalina-virt-N`**：工作线程，真正执行 Servlet。`-exec-` 是传统线程池，`-virt-` 说明虚拟线程开关已生效。

此外还有一类 `Catalina-utility-N`：工具线程，干杂活——后台检查 Session 过期、检查 webapp 热部署/热加载、异步 Servlet 超时等等，来自 Server 的 `UtilityExecutor`，与处理请求的线程池是两回事。

线程池原理要回答的核心问题只有一个：**任务什么时候入队、什么时候新建线程**。Tomcat 的答案藏在一个改写过 `offer()` 的队列里，它把 JDK 线程池「先入队、队列满了才扩线程」的默认顺序反过来，做成「先扩线程、扩不动再入队」。

## The three thread families at a glance

```dot
digraph threads {
  rankdir=LR;
  node [shape=box, fontname="Helvetica"];

  client [label="client socket", shape=ellipse];
  acceptor [label="Acceptor\naccept + register"];
  poller [label="Poller\nSelector 就绪事件"];
  latch [label="LimitLatch\nmaxConnections=8192", shape=diamond];
  queue [label="TaskQueue\noffer(): 先扩线程后入队"];
  pool [label="ThreadPoolExecutor\ncore=minSpareThreads\nmax=maxThreads"];
  worker [label="Catalina-exec-N\n或 Catalina-virt-N"];
  virt [label="VirtualThreadExecutor\n每任务一线程", shape=box];

  client -> acceptor -> poller -> latch;
  latch -> pool [label="processSocket(sc, event, dispatch=true)"];
  pool -> queue [label="executeInternal()\nworkQueue.offer()"];
  queue -> worker [label="offer 返回 false\n→ addWorker()"];
  pool -> virt [label="useVirtualThreads=true\n无池、无队列"];
  virt -> worker [label="-virt-N"];
}
```

图读法：横轴是一条连接从被接起到落到一个工作线程的路径。`LimitLatch` 卡的是「已接受连接数」，线程池卡的是「同时执行的任务数」，两者互相独立——这就是为什么开虚拟线程能消除排队，却消除不了 `maxConnections`。

### One acceptor, one poller

11 的 endpoint 里这两个线程都是**恰好一个**，而且没有任何属性能把它们变成多个：

```java
// org/apache/tomcat/util/net/AbstractEndpoint.java
protected void startAcceptorThread() {
    acceptor = new Acceptor<>(this);
    String threadName = getName() + "-Acceptor";
    acceptor.setThreadName(threadName);
    Thread t = new Thread(acceptor, threadName);
    t.setPriority(getAcceptorThreadPriority());
    t.setDaemon(getDaemon());
    t.start();
}
```

`acceptor` 是单个字段而不是数组，线程名也没有序号后缀（`NioEndpoint` 起 poller 的方式一样，只有一个 `Poller` 与 `-Poller` 线程）。所以 `jstack` 里 `http-nio-8080-Acceptor` / `http-nio-8080-Poller` 各只有一条。Tomcat 9 时代存在过的 `acceptorThreadCount` 在 11 源码里零命中——看到有人照老文章去调它，那是无效配置。

三条推论：

- **接连接的并行度没有开关**。`accept()` 本身极快（取一个连接、注册进 Selector），真正的瓶颈永远在下游的 latch 与线程池；历史上多 acceptor 也只是为了绕开某些平台的 `accept` 惊群，JDK 早已处理。
- **`acceptCount` 不是线程数**，它是 `ServerSocket` 的 backlog（默认 100）。队列满了以后新连接直接被拒（客户端看到 RST / `Connection reset`），不是「排队等线程」。
- 能调的只有 `maxConnections`（`LimitLatch` 上限，默认 8192）、`acceptCount`、`maxThreads`，以及 `acceptorThreadPriority` / `pollerThreadPriority` 两个优先级。

## Two places that build a pool

同一个 `ThreadPoolExecutor` 类，在两个地方被构造，生命周期归属不同：

| | `<Executor>` 声明式 | Endpoint 内置 |
| :-- | :-- | :-- |
| 构造者 | `StandardThreadExecutor.startInternal()` | `AbstractEndpoint.createExecutor()` |
| 归属 | `org.apache.catalina.Executor`，受容器生命周期与 JMX 管理 | `util`，生命周期归 endpoint |
| 复用范围 | 可被多个 `<Connector executor="...">` 共享 | 只属于本 endpoint |
| 线程名前缀 | `tomcat-exec-`（`namePrefix` 默认值） | `http-nio-<port>-exec-` |
| 谁用 | 显式配置的共享池 | 未指定 executor 时的默认路径 |

`StandardThreadExecutor` 是一个薄封装：字段默认值 `maxThreads=200`、`minSpareThreads=25`、`maxIdleTime=60000`、`maxQueueSize=Integer.MAX_VALUE`、`daemon=true`、`namePrefix="tomcat-exec-"`，`startInternal()` 把参数交给线程池后就不管了：

```java
@Override
protected void startInternal() throws LifecycleException {
    taskqueue = new TaskQueue(maxQueueSize);
    TaskThreadFactory tf = new TaskThreadFactory(namePrefix, daemon, getThreadPriority());
    executor = new ThreadPoolExecutor(getMinSpareThreads(), getMaxThreads(), maxIdleTime, TimeUnit.MILLISECONDS,
            taskqueue, tf);
    executor.setThreadRenewalDelay(threadRenewalDelay);
    taskqueue.setParent(executor);
    setState(LifecycleState.STARTING);
}
```

注意这里**没有** `prestartminSpareThreads` 开关——它在 11 里已被删除，但核心线程预启动并没有消失，而是下沉到线程池构造函数变成无条件执行：

```java
public ThreadPoolExecutor(int corePoolSize, int maximumPoolSize, long keepAliveTime, TimeUnit unit, BlockingQueue workQueue, ThreadFactory threadFactory, RejectedExecutionHandler handler) {
    if (corePoolSize < 0 || maximumPoolSize <= 0 || maximumPoolSize < corePoolSize || keepAliveTime < 0) {
        throw new IllegalArgumentException();
    }
    if (workQueue == null || threadFactory == null || handler == null) {
        throw new NullPointerException();
    }
    this.corePoolSize = corePoolSize;
    this.maximumPoolSize = maximumPoolSize;
    this.workQueue = workQueue;
    this.keepAliveTime = unit.toNanos(keepAliveTime);
    this.threadFactory = threadFactory;
    this.handler = handler;
    prestartAllCoreThreads();
}
```

Endpoint 的 `createExecutor()` 是另一条路，默认值与声明式不同（`minSpareThreads=10`、`maxThreads=200`），并且在这里分出虚拟线程分支：

```java
public void createExecutor() {
    internalExecutor = true;
    if (getUseVirtualThreads()) {
        executor = new VirtualThreadExecutor(getName() + "-virt-");
    } else {
        TaskQueue taskqueue = new TaskQueue(maxQueueSize);
        TaskThreadFactory tf = new TaskThreadFactory(getName() + "-exec-", daemon, getThreadPriority());
        executor = new ThreadPoolExecutor(getMinSpareThreads(), getMaxThreads(), getThreadsMaxIdleTime(), TimeUnit.MILLISECONDS, taskqueue, tf);
        taskqueue.setParent((ThreadPoolExecutor) executor);
    }
}
```

`AbstractEndpoint` 的字段默认值是判断容量的起点：`maxConnections = 8 * 1024`（8192）、`maxThreads = 200`、`minSpareThreads = 10`、`acceptCount = 100`。旧资料里 `maxConnections` 默认 10000 的说法来自已删除的 APR connector。

## From socket event to worker thread

`Poller` 侦测到就绪事件后调用 `processSocket()`。关键在最后那个 `dispatch` 参数：**只有 `dispatch=true` 且配置了 executor 时才把任务交给线程池，否则就在当前线程直接 `run()`**——Poller 自己在某些路径上会直接干活。

```java
public boolean processSocket(SocketWrapperBase socketWrapper, SocketEvent event, boolean dispatch) {
    try {
        if (socketWrapper == null) {
            return false;
        }
        SocketProcessorBase sc = null;
        if (processorCache != null) {
            sc = processorCache.pop();
        }
        if (sc == null) {
            sc = createSocketProcessor(socketWrapper, event);
        } else {
            sc.reset(socketWrapper, event);
        }
        Executor executor = getExecutor();
        if (dispatch && executor != null) {
            executor.execute(sc);
        } else {
            sc.run();
        }
    } catch (RejectedExecutionException ree) {
        getLog().warn(sm.getString("endpoint.executor.fail", socketWrapper), ree);
        return false;
    } catch (Throwable t) {
        ExceptionUtils.handleThrowable(t);
        // This means we got an OOM or similar creating a thread, or that
        // the pool and its queue are full
        getLog().error(sm.getString("endpoint.process.fail"), t);
        return false;
    }
    return true;
}
```

`SocketProcessorBase` 从 `SynchronizedStack` 对象池里取，这是另一条复用链（`memory.md` 的 Processor Object Pool 一节），和线程池的 worker 复用是两件事。

## The eager pool: how TaskQueue reverses JDK ordering

这是整个线程池原理的核心。JDK `ThreadPoolExecutor` 的默认顺序是：**核心线程满了 → 入队 → 队列满了 → 才建非核心线程**。但 `TaskQueue` 是无界队列（`LinkedBlockingQueue`，容量默认 `Integer.MAX_VALUE`），按默认顺序永远不会建非核心线程——`maxThreads` 形同虚设。

Tomcat 的解法是覆写 `offer()`：当提交任务数大于当前线程数、而线程数又没到 `maxThreads` 时，**返回 `false` 让线程池以为「入队失败」，从而触发 `addWorker()` 新建线程**。

```java
@Override
public boolean offer(Runnable o) {
    // we can't do any checks
    if (parent == null) {
        return super.offer(o);
    }
    // we are maxed out on threads, simply queue the object
    if (parent.getPoolSizeNoLock() == parent.getMaximumPoolSize()) {
        return super.offer(o);
    }
    // we have idle threads, just add it to the queue
    if (parent.getSubmittedCount() <= parent.getPoolSizeNoLock()) {
        return super.offer(o);
    }
    // if we have less threads than maximum force creation of a new thread
    if (parent.getPoolSizeNoLock() < parent.getMaximumPoolSize()) {
        return false;
    }
    // if we reached here, we need to add it to the queue
    return super.offer(o);
}
```

四个分支读下来就是一条完整策略：

1. 没有 parent（队列没挂到池上）：退化成普通无界队列；
2. 线程数已达 `maxThreads`：入队，不能再扩；
3. 已提交任务数 ≤ 当前线程数：说明还有空闲线程，入队即可；
4. 任务数 > 线程数且线程数 < `maxThreads`：**返回 false 逼线程池建新线程**。

这里有两个细节值得记：

- 用的是 `getPoolSizeNoLock()` 而非 JDK 的 `getPoolSize()`——后者要拿 `mainLock`，在 `offer()` 这条高频路径上争锁代价太大。它的实现是 `runStateAtLeast(ctl.get(), TIDYING) ? 0 : workers.size()`，直接读 worker 集合大小。
- 判据是 `getSubmittedCount()` 而不是 JDK 的 `getActiveCount()`。原因见下一节。

### execute and the submittedCount loop

`getSubmittedCount()` 统计的是「已提交但未完成」的任务数——包含队列里的、以及已交给 worker 但还没开始执行的。它恒 ≥ `getActiveCount()`，因为后者只算真正跑起来的。在 `offer()` 里用它作判据，才能真正反映「有多少活压在池子上」。

```java
public void execute(Runnable command) {
    submittedCount.incrementAndGet();
    try {
        executeInternal(command);
    } catch (RejectedExecutionException rx) {
        if (getQueue() instanceof RetryableQueue queue) {
            // If the Executor is close to maximum pool size, concurrent
            // calls to execute() may result (due to Tomcat's use of
            // TaskQueue) in some tasks being rejected rather than queued.
            // If this happens, add them to the queue.
            if (!queue.force(command)) {
                submittedCount.decrementAndGet();
                throw new RejectedExecutionException(sm.getString("threadPoolExecutor.queueFull"));
            }
        } else {
            submittedCount.decrementAndGet();
            throw rx;
        }
    }
}
```

`execute()` 先 `incrementAndGet()`，再调 `executeInternal()`。后者是 JDK `execute()` 的翻版——因为 `ThreadPoolExecutor` 在 11 里 `extends AbstractExecutorService`，整套逻辑是 Tomcat 自己写的：

```java
private void executeInternal(Runnable command) {
    if (command == null) {
        throw new NullPointerException();
    }
    int c = ctl.get();
    if (workerCountOf(c) < corePoolSize) {
        if (addWorker(command, true)) {
            return;
        }
        c = ctl.get();
    }
    if (isRunning(c) && workQueue.offer(command)) {
        int recheck = ctl.get();
        if (!isRunning(recheck) && remove(command)) {
            reject(command);
        } else if (workerCountOf(recheck) == 0) {
            addWorker(null, false);
        }
    } else if (!addWorker(command, false)) {
        reject(command);
    }
}
```

注意 `executeInternal` 里 `workQueue.offer(command)` 返回 false 时，走的是 `addWorker(command, false)`——这正是 `TaskQueue.offer()` 那句 `return false` 能触发建线程的原因。三步逻辑（core 线程→入队→扩线程）和 JDK 一模一样，只是队列的 `offer()` 被掉包了。

计数器的另一半在 `afterExecute()` 里递减，而不是在任务结束时随手记：

```java
@Override
protected void afterExecute(Runnable r, Throwable t) {
    // Throwing StopPooledThreadException is likely to cause this method to
    // be called more than once for a given task based on the typical
    // implementations of the parent class. This test ensures that
    // decrementAndGet() is only called once after each task execution.
    if (!(t instanceof StopPooledThreadException)) {
        submittedCount.decrementAndGet();
    }
    if (t == null) {
        stopCurrentThreadIfNeeded();
    }
}
```

`if (!(t instanceof StopPooledThreadException))` 这个判断不是多余的：线程被主动替换时抛出的异常会走同一个 `afterExecute`，若不排除就会重复递减，把 `submittedCount` 扣成负数。

还有一条兜底路径：并发提交时，多个线程可能同时看到「线程数满了」而都被 `offer()` 拒绝，这时 `execute()` 捕获 `RejectedExecutionException` 后调 `queue.force(command)`。**`force()` 是无条件入队**，绕开 `offer()` 的扩线程判定——这条路径解释了为什么 `TaskQueue` 要实现 `RetryableQueue` 接口，也解释了旧稿里那个不存在的三参数 `force(command, timeout, unit)` 究竟想干什么。

```java
@Override
public boolean force(Runnable o) {
    if (parent == null || parent.isShutdown()) {
        throw new RejectedExecutionException(sm.getString("taskQueue.notRunning"));
    }
    return super.offer(o); // forces the item onto the queue, to be used if the task is rejected
}
```

## Thread renewal: the part most articles miss

线程池不只是「复用线程」，还要在特定时机**换掉**线程。原因是 webapp classloader 泄漏：一个跑了很久的 worker 线程持有 webapp 的 `ThreadLocal` 引用，即使应用已停止、classloader 本该回收，线程还活着就意味着 classloader 被钉住，反复热部署后堆里堆积出 `ClassLoader` 泄漏。

Tomcat 的方案是： Context 停止时给线程池打时间戳，此后凡是「创建时间早于该时间戳」的线程，在下一个任务边界主动退休。

```java
public void contextStopping() {
    this.lastContextStoppedTime.set(System.currentTimeMillis());
    // save the current pool parameters to restore them later
    int savedCorePoolSize = this.getCorePoolSize();
    // setCorePoolSize(0) wakes idle threads
    this.setCorePoolSize(0);
    // TaskQueue.take() takes care of timing out, so that we are sure that
    // all threads of the pool are renewed in a limited time, something like
    // (threadKeepAlive + longest request time)
    this.setCorePoolSize(savedCorePoolSize);
}
```

`setCorePoolSize(0)` 再立刻还原，是为了唤醒所有在 `take()` 上阻塞的空闲线程——它们醒来后会发现自己该退休了。唤醒逻辑在 `TaskQueue.take()` / `poll()` 里：

```java
@Override
public Runnable poll(long timeout, TimeUnit unit) throws InterruptedException {
    Runnable runnable = super.poll(timeout, unit);
    if (runnable == null && parent != null) {
        // the poll timed out, it gives an opportunity to stop the current
        // thread if needed to avoid memory leaks.
        parent.stopCurrentThreadIfNeeded();
    }
    return runnable;
}

@Override
public Runnable take() throws InterruptedException {
    if (parent != null && parent.currentThreadShouldBeStopped()) {
        return poll(parent.getKeepAliveTime(TimeUnit.MILLISECONDS), TimeUnit.MILLISECONDS);
        // yes, this may return null (in case of timeout) which normally
        // does not occur with take()
        // but the ThreadPoolExecutor implementation allows this
    }
    return super.take();
}
```

判断「该退休」靠 `TaskThread` 记录的创建时间：

```java
public class TaskThread extends Thread {
    private final long creationTime;

    public TaskThread(ThreadGroup group, Runnable target, String name) {
        super(group, new WrappingRunnable(target), name);
        this.creationTime = System.currentTimeMillis();
    }

    public final long getCreationTime() {
        return creationTime;
    }
```

`afterExecute()` 在任务正常结束时调 `stopCurrentThreadIfNeeded()`；满足退休条件就抛 `StopPooledThreadException`，worker 退出后 `processWorkerExit()` 补一个新 worker：

```java
protected void stopCurrentThreadIfNeeded() {
    if (currentThreadShouldBeStopped()) {
        long lastTime = lastTimeThreadKilledItself.longValue();
        if (lastTime + threadRenewalDelay < System.currentTimeMillis()) {
            if (lastTimeThreadKilledItself.compareAndSet(lastTime, System.currentTimeMillis() + 1)) {
                // OK, it's really time to dispose of this thread
                final String msg = sm.getString("threadPoolExecutor.threadStoppedToAvoidPotentialLeak", Thread.currentThread().getName());
                throw new StopPooledThreadException(msg);
            }
        }
    }
}

protected boolean currentThreadShouldBeStopped() {
    Thread currentThread = Thread.currentThread();
    if (threadRenewalDelay >= 0 && currentThread instanceof TaskThread currentTaskThread) {
        return currentTaskThread.getCreationTime() < this.lastContextStoppedTime.longValue();
    }
    return false;
}
```

`threadRenewalDelay`（默认来自 `Constants.DEFAULT_THREAD_RENEWAL_DELAY`）是两次退休之间的最小间隔——避免 Context 停止瞬间整池线程一起退休、造成瞬时线程抖动。`WrappingRunnable` 在 `TaskThread` 内部吞掉这个异常，所以你不会在日志里看到它，也不会触发调试器的异常断点。

以上就是 [Tomcat.md](/docs/CS/Framework/Tomcat/Tomcat.md) 里 `ThreadLocalLeakPreventionListener` 那条注释「active threads will be renewed one by one when they come back to the pool」的源码全貌——它正是调用 `contextStopping()` 的入口之一。

## Virtual threads

`useVirtualThreads` 默认 `false`。开启后 `createExecutor()` 走 `VirtualThreadExecutor`，上面整节讲的 `TaskQueue`、`maxThreads`、`minSpareThreads`、`maxQueueSize` **全部失效**——不再有池，也就没有「队列满了再扩线程」这套语义，线程名从 `Catalina-exec-N` 变成 `Catalina-virt-N`。

实现刻意走反射，以便同一份二进制在低于虚拟线程要求的 JRE 上仍可加载：

```java
public class VirtualThreadExecutor extends AbstractExecutorService {

    private final CountDownLatch shutdown = new CountDownLatch(1);

    private final JreCompat jreCompat = JreCompat.getInstance();

    private Object threadBuilder;

    public VirtualThreadExecutor(String namePrefix) {
        threadBuilder = jreCompat.createVirtualThreadBuilder(namePrefix);
    }

    @Override
    public void execute(Runnable command) {
        if (isShutdown()) {
            throw new RejectedExecutionException(
                    sm.getString("virtualThreadExecutor.taskRejected", command.toString(), this.toString()));
        }
        jreCompat.threadBuilderStart(threadBuilder, command);
    }
```

字段类型是 `Object threadBuilder` 而不是 `Thread.Builder`，这是「Tomcat 11 的 Java 基线是 17，而虚拟线程要 21」这个矛盾的解法：基线以下不报错，只是这个开关不可用。

`server.xml` 里还可以显式声明一个虚拟线程执行器（给 `<Connector executor="...">` 用），它走另一个类 `org.apache.catalina.core.StandardVirtualThreadExecutor`，受容器生命周期与 JMX 管理，可以被多个 connector 共享；而 `AbstractEndpoint` 内置的是 `util` 里那个，生命周期归 endpoint。

⚠️ 网上常见的 `protocolHandlerVirtualThreadExecutorDefault` 这个属性名在 11.0.26 的 catalina 与 coyote 源码里**零命中**，不要按它去配。判断属性是否存在，用 `grep -rn "<属性名>" java/org/apache/tomcat/` 或直接查 11.0 的 config 文档，比查博客可靠。

调优上的真实取舍：虚拟线程消除了「工作线程池排队」这一层，但**没有**消除 `maxConnections`，也没有让 `LimitLatch` 失效。用 `-virt-` 线程名去 jstack/JFR 里确认这条路是否真的生效，比读配置更可靠。与 Jetty 的做法差异见 [Jetty Threading](/docs/CS/Framework/Jetty/Threading.md)。

## Why This Shape

- **为什么用无界队列 + 改 `offer()`，而不是 `SynchronousQueue`？** JDK 的 `Executors.newCachedThreadPool()` 用 `SynchronousQueue` 也能做到「来一个任务建一个线程」，但没有队列缓冲，瞬时峰值会无限建线程。Tomcat 要的是有上界（`maxThreads`）的 eager 扩线程：无界队列提供兜底缓冲，`offer()` 返回 false 提供扩线程信号，两者合起来既快又不会突破上限。
- **`getSubmittedCount()` 为什么不用 `getActiveCount()`？** 后者只算真正跑起来的线程，任务在队列里或刚交给 worker 还没开跑时统计不到。用它做「线程够不够」的判据会低估负载、过早入队；`submittedCount` 覆盖全生命周期，才是对的信号。
- **线程替换为什么绑在任务边界而不是定时强制？** 在任务结束后换线程，天然的静默点，不需要抢锁中断正在处理的请求；`threadRenewalDelay` 再把退休动作铺开到时间轴上，避免整池同时重建。保护的是「热部署不泄漏 classloader」这条不变量。
- **虚拟线程为什么做成 endpoint 的分支而不是新 executor 类？** 它和传统池是互斥的两种工作线程来源，放在 `createExecutor()` 的一个 if 里能让上层 `processSocket()` 完全无感——后者只认 `Executor` 接口。代价是 `maxThreads` 等参数在该模式下静默失效，只能靠线程名区分。

## Common Pitfalls

- **`maxThreads` 只是上限之一**：真正同时在跑的请求数受 `maxConnections`、`acceptCount` 与队列策略共同约束，单看这一个数字会得出错误的容量结论
- **共享 `executor` 时 Connector 上的线程参数被忽略**：一旦指定 `executor`，`maxThreads` / `minSpareThreads` 由 Executor 决定，Connector 上写的那份不生效也不报错
- **开虚拟线程后 `maxThreads` 失去意义**：每个请求一个虚拟线程，池大小不再限制并发；但 `maxConnections` 仍然有效，瓶颈转移到连接数与下游
- **`TaskQueue` 默认无界**：「先扩线程、扩不动再入队」，队列一旦显式设小，超出的任务会变成拒绝而不是排队
- **`prestartminSpareThreads` 在 11 已不存在**：预启动改为构造期无条件执行，还按老文档配这个属性会得到「未知属性」告警

## Links

- [Tomcat](/docs/CS/Framework/Tomcat/Tomcat.md)
- [Connector](/docs/CS/Framework/Tomcat/Connector.md)
- [memory](/docs/CS/Framework/Tomcat/memory.md)
- [Jetty Threading](/docs/CS/Framework/Jetty/Threading.md)
- [Version_Migration](/docs/CS/Framework/Tomcat/Version_Migration.md)
- [ThreadPoolExecutor (JDK)](/docs/CS/Java/JDK/Concurrency/ThreadPoolExecutor.md)

## References

1. [Apache Tomcat 11.0.26 source: AbstractEndpoint](https://github.com/apache/tomcat/blob/11.0.26/java/org/apache/tomcat/util/net/AbstractEndpoint.java)
2. [Apache Tomcat 11.0.26 source: ThreadPoolExecutor](https://github.com/apache/tomcat/blob/11.0.26/java/org/apache/tomcat/util/threads/ThreadPoolExecutor.java)
3. [Apache Tomcat 11.0.26 source: TaskQueue](https://github.com/apache/tomcat/blob/11.0.26/java/org/apache/tomcat/util/threads/TaskQueue.java)
4. [Apache Tomcat 11.0.26 source: TaskThread](https://github.com/apache/tomcat/blob/11.0.26/java/org/apache/tomcat/util/threads/TaskThread.java)
5. [Apache Tomcat 11.0.26 source: StandardThreadExecutor](https://github.com/apache/tomcat/blob/11.0.26/java/org/apache/catalina/core/StandardThreadExecutor.java)
6. [Apache Tomcat 11.0.26 source: VirtualThreadExecutor](https://github.com/apache/tomcat/blob/11.0.26/java/org/apache/tomcat/util/threads/VirtualThreadExecutor.java)
