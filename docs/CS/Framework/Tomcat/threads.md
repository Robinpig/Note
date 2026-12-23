## Introduction

> [!NOTE]
> 版本基线：Tomcat **11.0.26**。线程池的实现在 10.1 → 11 之间动过结构（最显著的是 `ThreadPoolExecutor` 不再继承 JDK 同名类，连拒绝策略接口都是自带的一套），读旧资料时请以本页为准，差异汇总见 [Version_Migration](/docs/CS/Framework/Tomcat/Version_Migration.md)。

一个请求从 socket 到业务代码，跨越三类线程，名字都能在 jstack 里直接认出来：

- **`Acceptor`**：负责接收连接。它只做 accept 和注册事件，不读请求体，所以永远不该出现在「请求变慢」的堆栈顶部。
- **`Poller`**：内部是一个 `Selector`，负责侦测 IO 事件。名字形如 `http-nio-8080-Poller`（11 里服务端线程名是 `-Poller`，不是旧资料里的 `-ClientPoller`）。
- **`Catalina-exec-N` / `Catalina-virt-N`**：工作线程，真正执行 Servlet。`-exec-` 是传统线程池，`-virt-` 说明虚拟线程开关已生效。

此外还有一类 `Catalina-utility-N`：工具线程，干杂活——后台检查 Session 过期、检查 webapp 热部署/热加载、异步 Servlet 超时等等，来自 Server 的 `UtilityExecutor`，与处理请求的线程池是两回事。

线程池原理要回答的核心问题只有一个：**任务什么时候入队、什么时候新建线程**。Tomcat 的答案藏在一个改写过 `offer()` 的队列里，它把 JDK 线程池「先入队、队列满了才扩线程」的默认顺序反过来，做成「先扩线程、扩不动再入队」。

本页按四层展开：

1. **线程拓扑**——一个端口上到底有几条线程、谁创建它们、它们是不是 daemon；
2. **任务去处**——一次 `execute()` 走哪条分支，什么情况下会被拒绝，拒绝之后发生什么；
3. **池的自我维护**——扩容、收缩、换线程、停机排空四件事各自的触发点；
4. **容量与观测**——`maxThreads` 该填多少、JMX 上哪几个数字能证明池满了。

## The three thread families at a glance

<div style="text-align: center;">

![一条连接上的四类线程](./img/thread-families.svg)

</div>

<p style="text-align: center;">
图 1. 一条连接上的四类线程：Acceptor 取连接、LimitLatch 卡连接总数、Poller 侦测就绪、池里跑 Servlet；左侧两个虚线框分别是虚拟线程分支与不在这条链上的 <code>Catalina-utility-N</code>。
</p>

图读法：从左到右是一条连接被接起、经由 poller 侦测就绪、最终落到一个工作线程的路径。`LimitLatch` 卡的是「已接受连接数」，线程池卡的是「同时执行的任务数」，两者互相独立——这就是为什么开虚拟线程能消除排队，却消除不了 `maxConnections`。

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

启动顺序在具体 endpoint 里，而且顺序本身就是设计：

```java
// org/apache/tomcat/util/net/NioEndpoint.java
// Create worker collection
if (getExecutor() == null) {
    createExecutor();
}

initializeConnectionLatch();

// Start poller thread
poller = new Poller();
Thread pollerThread = new Thread(poller, getName() + "-Poller");
pollerThread.setPriority(pollerThreadPriority);
pollerThread.setDaemon(true);
pollerThread.start();

startAcceptorThread();
```

池 → 连接闸门 → poller → acceptor，四步定形：**先有工作线程的去处，才允许有连接被接起**。poller 与 acceptor 都是 `daemon=true`（endpoint 的 `daemon` 字段默认 true），最终把 JVM 钉住的是 `Catalina.start()` 里那个 `await()`，不是这些线程。

三条推论：

- **接连接的并行度没有开关**。`accept()` 本身极快（取一个连接、注册进 Selector），真正的瓶颈永远在下游的 latch 与线程池；历史上多 acceptor 也只是为了绕开某些平台的 `accept` 惊群，JDK 早已处理。
- **`acceptCount` 不是线程数**，它是 `ServerSocket` 的 backlog（默认 100）。队列满了以后内核直接丢弃新来的 SYN，客户端表现为连接超时或 refused（`tcp_abort_on_overflow=1` 时才回 RST），不是「排队等线程」。
- 能调的只有 `maxConnections`（`LimitLatch` 上限，默认 8192）、`acceptCount`、`maxThreads`，以及 `acceptorThreadPriority` / `pollerThreadPriority` 两个优先级。

## Two places that build a pool

同一个 `ThreadPoolExecutor` 类，在两个地方被构造，生命周期归属不同：

| | `<Executor>` 声明式 | Endpoint 内置 |
| :-- | :-- | :-- |
| 构造者 | `StandardThreadExecutor.startInternal()` | `AbstractEndpoint.createExecutor()`（由 `NioEndpoint.startInternal()` 调起） |
| 归属 | `org.apache.catalina.Executor`，受容器生命周期与 JMX 管理 | `util`，生命周期归 endpoint |
| 复用范围 | 可被多个 `<Connector executor="...">` 共享 | 只属于本 endpoint |
| 线程名前缀 | `tomcat-exec-`（`namePrefix` 默认值） | `http-nio-<port>-exec-` |
| 核心线程数默认 | `minSpareThreads=25` | `minSpareThreads=10` |
| 最大线程数默认 | `maxThreads=200` | `maxThreads=200` |
| 空闲回收默认 | `maxIdleTime=60000` | `threadsMaxIdleTime=60000` |
| 队列容量默认 | `maxQueueSize=Integer.MAX_VALUE` | `maxQueueSize=Integer.MAX_VALUE` |

注意最后两行是**同一个概念、两个属性名**：`<Executor>` 上叫 `maxIdleTime`，`<Connector>` 上叫 `threadsMaxIdleTime`。写混了不会炸，只会得到一条 `did not find a matching property` 的告警，配置静默不生效——这类「看起来配了其实没配」是容量排查里最常见的假象。

`StandardThreadExecutor` 是一个薄封装，`startInternal()` 把参数交给线程池后就不管了：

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

它对外暴露的能力比线程数多两个：**运行期改池**与**运行期发续线程信号**。前者走 `resizePool()`，后者是给 `ThreadLocalLeakPreventionListener` 用的 `contextStopping()`：

```java
// org/apache/catalina/core/StandardThreadExecutor.java
public boolean resizePool(int corePoolSize, int maximumPoolSize) {
    if (executor == null) {
        return false;
    }
    executor.setCorePoolSize(corePoolSize);
    executor.setMaximumPoolSize(maximumPoolSize);
    return true;
}

@Override
public boolean resizeQueue(int capacity) {
    return false;
}
```

`resizeQueue()` **恒返回 false**——队列容量在 `new TaskQueue(maxQueueSize)` 那一刻就写进了 `LinkedBlockingQueue` 的容量字段，改不了。所以 `maxQueueSize` 是一个「只读启动参数」，想改只能重启；`maxThreads` / `minSpareThreads` / `maxIdleTime` 则可以热改。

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

`prestartAllCoreThreads()` 在构造期就把 `minSpareThreads` 条线程全部拉起并阻塞在队列的 `take()` 上。所以**一个刚启动、一条请求都没有的 Tomcat，jstack 里也有 10 条（或 25 条）`exec` 线程**，它们全是 `WAITING` 在 `TaskQueue.take`。看到这个不要以为泄漏。

这些线程长什么样由 `TaskThreadFactory` 决定，它做的事情比名字暗示的多：

```java
public class TaskThreadFactory implements ThreadFactory {

    private final ThreadGroup group;
    private final AtomicInteger threadNumber = new AtomicInteger(1);
    private final String namePrefix;
    private final boolean daemon;
    private final int threadPriority;

    public TaskThreadFactory(String namePrefix, boolean daemon, int priority) {
        ...
        group = Thread.currentThread().getThreadGroup();
        ...
    }

    @Override
    public Thread newThread(Runnable r) {
        TaskThread t = new TaskThread(group, r, namePrefix + threadNumber.getAndIncrement());
        t.setDaemon(daemon);
        t.setPriority(threadPriority);
        t.setContextClassLoader(getClass().getClassLoader());
        return t;
    }
}
```

三件事值得记：线程名里的序号来自 `AtomicInteger`，所以 `-exec-1` 到 `-exec-200` 不会重名，`jstack` 里可以按序号对齐日志；线程组取的是**创建者所在组**（也就是 Catalina 主线程的组），不是 webapp 的；**TCCL 被显式设成 Tomcat 自己的 classloader**——这一点和续线程是一套设计的两半：线程不会被 webapp 的类加载器绑住，但业务代码若自己 `setContextClassLoader`，就只能靠线程退出时连带丢掉。

Endpoint 的 `createExecutor()` 是另一条路，默认值与声明式不同，并且在这里分出虚拟线程分支：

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

三条与「谁是池主」有关的硬事实：

- **`getMaxThreads()` 在共享模式下返回 `-1`**。`AbstractEndpoint` 里写得很直白：`internalExecutor` 为 false 时返回 -1。JMX 或状态页上看到 `-1`，不是配置缺失，而是「这个数字被外部 `<Executor>` 接管了」。
- **共享池时 Connector 上的线程参数静默失效**。`setMaxThreads` / `setMinSpareThreads` / `setThreadsMaxIdleTime` 都带 `if (internalExecutor && executor instanceof ThreadPoolExecutor)` 的前置判断，外部池一律跳过——不报错，也不生效。
- **两者都是 daemon**。`StandardThreadExecutor.daemon` 默认 true，endpoint 的 `daemon` 也默认 true；把 JVM 钉住的是 `Catalina` 主线程里的 `await()`，不是这些工作线程。

### Sharing a pool across connectors

`<Executor>` 是 Service 级组件，`Connector` 用 `executor="名字"` 引用它：

```xml
<Service name="Catalina">
  <Executor name="sharedPool" namePrefix="catalina-exec-"
            maxThreads="400" minSpareThreads="50" maxIdleTime="60000"/>
  <Connector port="8080" protocol="org.apache.coyote.http11.Http11NioProtocol"
             executor="sharedPool"/>
  <Connector port="8443" protocol="org.apache.coyote.http11.Http11NioProtocol"
             executor="sharedPool" SSLEnabled="true"/>
</Service>
```

共享的语义是**一个池、两个入口**，由此带来四个后果：

| 现象 | 原因 |
| :-- | :-- |
| 两个端口共用一个 `maxThreads` | 池只有一份，`resizePool` 一次改两边 |
| 一个慢端口能饿死另一个 | 队列与线程不分来源，先到先服务 |
| 单端口限流必须靠 `maxConnections` | 共享池下没有按 connector 分配线程的手段 |
| 停 Service 时池最后停 | Connector 生命周期短于 Executor，先断入口再收线程 |

共享池真正的收益是**减少常驻线程**：两个 connector 各自预启动 `minSpareThreads` 条（默认 10 + 10 = 20 条常年 `WAITING`），共享后只有一份；上限也从「各 200」变成一个 200，反而更容易打满。代价是故障隔离变差——一个端口的慢请求会占掉共享池的线程和队列位置，另一个端口跟着变慢。这也是默认配置不共享、让每个 Connector 自带池的原因。

## From socket event to worker thread

`Poller` 侦测到就绪事件后调用 `processSocket()`。关键在最后那个 `dispatch` 参数：**只有 `dispatch=true` 且配置了 executor 时才把任务交给线程池，否则就在当前线程直接 `run()`**。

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

`dispatch=false` 的调用点很少，而且都是有意的：

| 位置 | 事件 | 为什么不让线程池干 |
| :-- | :-- | :-- |
| `NioEndpoint.Poller` | `STOP` | 停机清理，池可能已关 |
| `Nio2Endpoint` 的 read/write 回调 | `OPEN_READ` / `DISCONNECT` / `ERROR` | 已经在线程上（回调线程），再提交就多一次切换 |
| `AbstractProcessor` 的 dispatch 队列 | 异步/升级后的事件 | 由容器线程已经持有 socket 锁，就地处理 |

除此之外，正常读写事件一律 `dispatch=true`。**一旦 `processSocket` 返回 false，`NioEndpoint` 会立刻 `closeSocket = true` 关掉连接**：

```java
} else if (!processSocket(socketWrapper, SocketEvent.OPEN_READ, true)) {
    closeSocket = true;
}
```

这条两行代码是理解「Tomcat 过载时表现是什么」的钥匙，下一节会用到。

`SocketProcessorBase` 从 `SynchronizedStack` 对象池里取，这是另一条复用链（`memory.md` 的 Processor Object Pool 一节），和线程池的 worker 复用是两件事。

### When a task never reaches a worker

`processSocket` 的 `catch` 已经写明了两种「到不了 worker」的情况：`RejectedExecutionException`（池和队列都满）与其它 `Throwable`（建线程失败、OOM）。两条都返回 `false`，调用方随即关连接。

所以 Tomcat 过载的行为是**断连**，不是排队等、也不是回 503：

```text
线程池满 + 队列满
  → RejectPolicy 抛 RejectedExecutionException
  → processSocket 捕获、打 warn（endpoint.executor.fail）
  → 返回 false
  → Poller 关 socket
客户端看到：连接被重置 / 空响应
```

这条链解释了三个常见困惑：

- **为什么日志里出现 `endpoint.executor.fail` 就一定是容量问题**。它不是偶发异常，是池 + 队列同时满了的确凿证据。
- **为什么没有 503**。503 需要容器还能处理请求（`ErrorReportValve` 还在链上），而这里连 processor 都没拿到，连接直接没了。
- **为什么默认配置下几乎看不到这个 warn**。默认 `maxQueueSize=Integer.MAX_VALUE`，队列永远不会满，池满之后只会越排越久——真正的症状是**延迟无限增长直到客户端超时**，不是断连。

## The eager pool: how TaskQueue reverses JDK ordering

先分清两个队列：这里的 `TaskQueue` 装的是**待执行的任务**；[Connector](/docs/CS/Framework/Tomcat/Connector.md?id=synchronizedqueue) 里的 `SynchronizedQueue` 装的是 **Poller 事件**，别把两者当成同一个东西。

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

<div style="text-align: center;">

![一次提交的三条去处](./img/thread-pool-decisions.svg)

</div>

<p style="text-align: center;">
图 2. 一次提交的三条去处：核心线程没满就建核心线程；否则让 <code>TaskQueue.offer</code> 决定「扩线程」还是「入队」；只有池到上限之后才真正排队。
</p>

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

入队成功之后还有两处容易被忽略的分支：

```java
if (isRunning(c) && workQueue.offer(command)) {
    int recheck = ctl.get();
    if (!isRunning(recheck) && remove(command)) {
        reject(command);
    } else if (workerCountOf(recheck) == 0) {
        addWorker(null, false);
    }
}
```

- **`!isRunning(recheck) && remove(command)`**：入队那一刻池还是 RUNNING，取出 `recheck` 时已经被关掉了——任务得从队列里撤回来再走拒绝，否则它会永远躺在没人消费的队列里；
- **`workerCountOf(recheck) == 0`**：队列里有活但一条线程都没有（理论上不该出现，除非前一刻刚好全部因超时退出），补一条非核心 worker 去消费；`addWorker(null, false)` 的 `null` 表示「建线程但不在这个线程上跑任务」，它建好后会自己去 `getTask()` 取队首。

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

紧接着那句 `if (t == null) stopCurrentThreadIfNeeded();` 也有讲究：**只有任务正常结束才检查要不要换线程**。任务抛了异常就跳过这一轮，免得在异常路径上再抛 `StopPooledThreadException` 把原始异常盖掉——这次不换，下一条任务结束时会补上。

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

`force()` 用的是 `super.offer()`，也就是真正意义上的「往队列里塞」——队列有界且已满时它同样返回 `false`，于是 `execute()` 抛出 `queueFull`。**这是整个池里唯一一处会主动报「队列满」的地方**，也是把 Tomcat 从「无限排队」切成「快速失败」的唯一开关（`maxQueueSize`）。

### How a burst fills the pool

`offer()` 只看「当下这一刻」的数字，不预测以后，所以扩容是**跟着任务一条一条发生的**。假设 `minSpareThreads=10` 且这 10 条都在跑：

| 第几个提交 | `submittedCount` | `poolSize` | `offer()` 判定 | 结果 |
| :-- | :-- | :-- | :-- | :-- |
| 11 | 11 | 10 | 11 > 10 且 10 < 200 | 返回 false，建第 11 条 |
| 12 | 12 | 11 | 12 > 11 且 11 < 200 | 返回 false，建第 12 条 |
| … | … | … | … | 每条并发任务各建一条 |
| 第 201 个并发 | 201 | 200 | `poolSize == max` | 入队 |

也就是说：**一轮突发里有多少并发任务压在池上，池就会长到多少条线程（不超过 `maxThreads`），一条任务换一条线程**。这不是浪费，而是把「线程创建」铺在整个突发过程中——单条线程创建在几十微秒量级，30 个并发摊下来比一次建 30 条更平滑，也不会为了尚未到达的流量提前付出成本。

<div style="text-align: center;">

![突发怎么把池撑起来又收回去](./img/thread-pool-burst.svg)

</div>

<p style="text-align: center;">
图 3. 一轮突发里的线程数曲线：上升段是「一条任务一条线程」，平台段就是当时的并发数，下降段是每条线程各自空闲 60s 后退出；虚线是 <code>minSpareThreads</code> 的位置，核心线程永不下线。
</p>

突发过去后开始收缩，判定在 `getTask()` 里：

```java
// Are workers subject to culling?
boolean timed = allowCoreThreadTimeOut || wc > corePoolSize;
if ((wc > maximumPoolSize || (timed && timedOut)) && (wc > 1 || workQueue.isEmpty())) {
    if (compareAndDecrementWorkerCount(c)) {
        return null;
    }
    continue;
}
```

`timed` 的真假决定了这条线程用 `poll(keepAlive)` 还是 `take()`：**超过核心数的线程带超时等待，核心线程永久阻塞**。`allowCoreThreadTimeOut` 在 Tomcat 里从未被打开，所以：

- 峰值 200 条，回落 60s（`threadsMaxIdleTime`）后稳定在 `minSpareThreads`；
- 核心线程数决定了「平时常驻几条」。把它设成 200 等于放弃弹性，设成 1 则每次小突发都要现建线程。

### What happens when the pool is full

池满之后的三种结局，取决于 `maxQueueSize` 与队列是否真的满了：

| 状态 | 队列行为 | 调用方看到 |
| :-- | :-- | :-- |
| `poolSize < maxThreads` | `offer()` 返回 false，不排队 | 任务直接在新建线程上执行 |
| `poolSize == maxThreads`，队列无界（默认） | 全部 `super.offer()` 成功 | **不拒绝**，排队时间线性增长，直到客户端超时 |
| `poolSize == maxThreads`，队列有界且已满 | `force()` 返回 false | `RejectedExecutionException(queueFull)` → `processSocket` 返回 false → 断连 |

第三行是唯一「快速失败」的路径。它要求两个条件同时成立：`maxThreads` 到顶 且 `maxQueueSize` 到顶。只设前者不设后者，等于选择了「无限排队」。

这里有个容易忽略的事实：**`connectionTimeout` 管不到排队**。它只约束 socket 读写的空闲时间，一个已经进了队列的请求在队列里待多久，Tomcat 完全不看——它甚至还没开始读请求行。所以过载时你看到的「客户端 10s 超时」，往往是 `connectionTimeout=20000` 与队列深度共同作用的结果，而不是哪一个参数单独造成。

补充一条边缘路径：`addWorker()` 本身也可能失败（操作系统线程上限、`OutOfMemoryError: unable to create native thread`），此时 `executeInternal` 走到 `reject(command)`，同样落到拒绝链上。

## Thread renewal: the part most articles miss

线程池不只是「复用线程」，还要在特定时机**换掉**线程。原因是 webapp classloader 泄漏：一个跑了很久的 worker 线程持有 webapp 的 `ThreadLocal` 引用，即使应用已停止、classloader 本该回收，线程还活着就意味着 classloader 被钉住，反复热部署后堆里堆积出 `ClassLoader` 泄漏。

Tomcat 的方案是： Context 停止时给线程池打时间戳，此后凡是「创建时间早于该时间戳」的线程，在下一个任务边界主动退休。

<div style="text-align: center;">

![续线程：一次只换一条](./img/thread-pool-renewal.svg)

</div>

<p style="text-align: center;">
图 4. 续线程的闭环：打时间戳 → 唤醒 idle 线程 → 在 <code>take()</code> 里发现该退休 → 超时抛异常退出 → <code>processWorkerExit</code> 补一条新的；<code>threadRenewalDelay</code> 让整池一秒一秒地换血。
</p>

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

`threadRenewalDelay`（`Constants.DEFAULT_THREAD_RENEWAL_DELAY = 1000`，即 1 秒）是两次退休之间的最小间隔——避免 Context 停止瞬间整池线程一起退休、造成瞬时线程抖动。`WrappingRunnable` 在 `TaskThread` 内部吞掉这个异常，所以你不会在日志里看到它，也不会触发调试器的异常断点：

```java
private record WrappingRunnable(Runnable wrappedRunnable) implements Runnable {
    @Override
    public void run() {
        try {
            wrappedRunnable.run();
        } catch (StopPooledThreadException exc) {
            // expected : we just swallow the exception to avoid disturbing debuggers like eclipse's
            if (log.isDebugEnabled()) {
                log.debug(sm.getString("taskThread.exiting"), exc);
            }
        }
    }
}
```

以上就是 [Tomcat.md](/docs/CS/Framework/Tomcat/Tomcat.md) 里 `ThreadLocalLeakPreventionListener` 那条注释「active threads will be renewed one by one when they come back to the pool」的源码全貌。

### Three ways a worker dies

一条 worker 线程只有三种死法，它们的 `completedAbruptly` 取值不同，补位规则也因此不同：

| 死法 | 触发点 | completedAbruptly |
| :-- | :-- | :-- |
| 空闲收缩 | `getTask()` 里 `timed && timedOut`，返回 null | false |
| 续线程 | `take()` 转 `poll()` 超时，或 `afterExecute` 抛 `StopPooledThreadException` | true |
| 池关闭 | `shutdownNow()` 中断，`getTask()` 返回 null | false |

补位逻辑集中在 `processWorkerExit()`：

```java
int c = ctl.get();
if (runStateLessThan(c, STOP)) {
    if (!completedAbruptly) {
        int min = allowCoreThreadTimeOut ? 0 : corePoolSize;
        if (min == 0 && !workQueue.isEmpty()) {
            min = 1;
        }
        // https://bz.apache.org/bugzilla/show_bug.cgi?id=65454
        // If the work queue is not empty, it is likely that a task was
        // added to the work queue between this thread timing out and
        // the worker count being decremented a few lines above this
        // comment. In this case, create a replacement worker so that
        // the task isn't held in the queue waiting for one of the other
        // workers to finish.
        if (workerCountOf(c) >= min && workQueue.isEmpty()) {
            return; // replacement not needed
        }
    }
    addWorker(null, false);
}
```

规则可以概括成两句：

- **`completedAbruptly=true` 一律补位**。续线程走这条路，所以「死一条、建一条」是原子的，池大小不掉；
- **非异常退出只在「低于核心数」或「队列还有活」时补位**。后半句是 bug 65454 的修复：收缩到 `min` 的同时若队列里刚好躺着一个任务，不补位就会让它一直等别的线程空闲。

这条规则也解释了续线程为什么能「一次只换一条」：每换一条都立刻补一条新的 `TaskThread`（`creationTime` 是新的），而 `threadRenewalDelay` 保证两次替换至少隔 1 秒，于是整池是平缓地换血，而不是同一瞬间全灭。

### Who asks for renewal

打时间戳的不是线程池自己，而是 `ThreadLocalLeakPreventionListener`，挂在 `StandardContext` 的生命周期上：

```java
private void stopIdleThreads(Context context) {
    if (serverStopping) {
        return;
    }

    if (!(context instanceof StandardContext) ||
            !((StandardContext) context).getRenewThreadsWhenStoppingContext()) {
        if (log.isTraceEnabled()) {
            log.trace("Not renewing threads when the context is stopping. It is not configured to do it.");
        }
        return;
    }

    Service service = Container.getService(context);
    if (service == null) {
        return;
    }
    Connector[] connectors = service.findConnectors();
    if (connectors != null) {
        for (Connector connector : connectors) {
            ProtocolHandler handler = connector.getProtocolHandler();
            Executor executor = null;
            if (handler != null) {
                executor = handler.getExecutor();
            }

            if (executor instanceof ThreadPoolExecutor threadPoolExecutor) {
                threadPoolExecutor.contextStopping();
            } else if (executor instanceof StandardThreadExecutor stdThreadExecutor) {
                stdThreadExecutor.contextStopping();
            }
        }
    }
}
```

四个细节：

- **开关在 Context 上**：`renewThreadsWhenStoppingContext` 默认 `true`，设成 `false` 就退化成「热部署继续泄漏 classloader」；
- **整机停机不换血**：`serverStopping` 为 true 时直接返回，反正池马上要关；
- **广播到 Service 下所有 Connector**：包括共享池（被多个 connector 引用时会收到多次调用，只是反复刷新同一个时间戳，幂等）；
- **两条类型分支**：endpoint 内置池是 `util.ThreadPoolExecutor`，声明式是 `StandardThreadExecutor`，后者只是转发。

## Shutdown: how the pool drains

前面几节讲的都是池「活着」时的行为。停机是它唯一一次不按常规下班：**不等队列排空，直接中断**。顺序本身就是语义，先看 `StandardService.stopInternal()` 的骨架：

```java
Connector[] connectors = findConnectors();
// Initiate a graceful stop for each connector
// This will only work if the bindOnInit==false which is not the
// default.
for (Connector connector : connectors) {
    connector.getProtocolHandler().closeServerSocketGraceful();
}

// Wait for the graceful shutdown to complete
long waitMillis = gracefulStopAwaitMillis;
if (waitMillis > 0) {
    for (Connector connector : connectors) {
        waitMillis = connector.getProtocolHandler().awaitConnectionsClose(waitMillis);
    }
}

// Pause the connectors
for (Connector connector : connectors) {
    connector.pause();
}

setState(LifecycleState.STOPPING);

// Stop our defined Container once the Connectors are all paused
if (engine != null) {
    engine.stop();
}

// Now stop the connectors
for (Connector connector : connectors) {
    if (!LifecycleState.STARTED.equals(connector.getState())) {
        continue;
    }
    connector.stop();
}

for (Executor executor : findExecutors()) {
    executor.stop();
```

用一句话读这段：**入口先关 → 容器再停 → 池最后关**。`findExecutors()` 排在 `connector.stop()` 之后不是巧合——先断入口再收线程，否则新请求会撞在已关闭的池上，刷出一片拒绝日志。

<div style="text-align: center;">

![停机时池怎么排空](./img/thread-pool-drain.svg)

</div>

<p style="text-align: center;">
图 5. 停机时池怎么排空：前四步只动入口（关监听、等连接、暂停 accept），第五步停容器，第六步才轮到 `shutdownExecutor()` 关池，声明式池在最后单独停；底部那条是默认配置的实际效果——没有排空。
</p>

### The graceful stop is off by default

图 5 的前两步在默认配置下是空转。`closeServerSocketGraceful()` 的全部逻辑包在一个条件里：

```java
public final void closeServerSocketGraceful() {
    if (bindState == BindState.BOUND_ON_START) {
        // Stop accepting new connections
        acceptor.stopMillis(-1);
        // Release locks that may be preventing the acceptor from stopping
        releaseConnectionLatch();
        unlockAccept();
        // Signal to any multiplexed protocols (HTTP/2) that they may wish
        // to stop accepting new streams
        getHandler().pause();
        // Update the bindState. This has the side effect of disabling
        // keep-alive for any in-progress connections
        bindState = BindState.SOCKET_CLOSED_ON_STOP;
        try {
            doCloseServerSocket();
        } catch (IOException ioe) {
            getLog().warn(sm.getString("endpoint.serverSocket.closeFailed", getName()), ioe);
        }
    }
}
```

`bindOnInit` 默认 `true`，`bindState` 是 `BOUND_ON_INIT`，所以停机流程里的「关监听」这一步在默认配置下整段空转——监听要到后面 `connector.stop()` 时才会真正关掉，中间这段时间连接照样进得来。第二步同样：`gracefulStopAwaitMillis` 是 `StandardService` 的字段、默认 0，条件不成立直接跳过。要真排空，两处都得改：

```xml
<Service name="Catalina" gracefulStopAwaitMillis="10000">
  <Connector port="8080" protocol="org.apache.coyote.http11.Http11NioProtocol"
             bindOnInit="false"/>
</Service>
```

改完之后的机制值得知道：`bindState = SOCKET_CLOSED_ON_STOP` 会**顺带关掉在途连接的 keep-alive**，浏览器不再复用连接，活跃请求处理完连接自然消失；`awaitConnectionsClose()` 则每 50ms 轮询一次 `connections.isEmpty()`，等够时间或连接清空就返回。所以「优雅停机」在 Tomcat 里是**协议层的行为**，与线程池无关——池那时候还一条线程没少。

### shutdownNow, not shutdown

池是在连接器停的时候被关的：

```java
public void shutdownExecutor() {
    Executor executor = this.executor;
    if (executor != null && internalExecutor) {
        this.executor = null;
        if (executor instanceof ThreadPoolExecutor tpe) {
            // this is our internal one, so we need to shut it down
            tpe.shutdownNow();
            long timeout = getExecutorTerminationTimeoutMillis();
            if (timeout > 0) {
                try {
                    tpe.awaitTermination(timeout, TimeUnit.MILLISECONDS);
                } catch (InterruptedException e) {
                    // Ignore
                }
                if (tpe.isTerminating()) {
                    getLog().warn(sm.getString("endpoint.warn.executorShutdown", getName()));
                }
            }
            TaskQueue queue = (TaskQueue) tpe.getQueue();
            queue.setParent(null);
        }
    }
}
```

`shutdownNow()` 在 Tomcat 自己的实现里只有三步：

```java
public List<Runnable> shutdownNow() {
    List<Runnable> tasks;
    final ReentrantLock mainLock = this.mainLock;
    mainLock.lock();
    try {
        advanceRunState(STOP);
        interruptWorkers();
        tasks = drainQueue();
    } finally {
        mainLock.unlock();
    }
    tryTerminate();
    return tasks;
}
```

- **`advanceRunState(STOP)`**：此后任何 `execute()` 都会被拒绝，`isShutdown()` 为 true；
- **`interruptWorkers()`**：给每条 worker 发中断，正在跑 Servlet 的线程会收到 `InterruptedException`——**在途请求不是被等完，而是被打断**；
- **`drainQueue()`**：队列里还没开始执行的任务被取出来**直接丢弃**，连一条日志都不留。

之后 `awaitTermination(executorTerminationTimeoutMillis)`，默认 5000ms。5 秒后仍停在终止过程中，只留一句 `endpoint.warn.executorShutdown`，然后 `TaskQueue.setParent(null)` 把队列脱钩——此后 `force()` 抛 `taskQueue.notRunning`，`offer()` 退化成普通入队（但池已是 STOP，照样被拒）。

声明式池连这 5 秒都没有：

```java
@Override
protected void stopInternal() throws LifecycleException {
    setState(LifecycleState.STOPPING);
    if (executor != null) {
        executor.shutdownNow();
    }
    executor = null;
    taskqueue = null;
}
```

所以共享池（`<Executor>`）的停机语义更硬：`shutdownNow()` 一发就返回，没人等它退干净。这也解释了为什么把池共享出去会同时放大故障面——停机时两个端口的在途请求一起被打断。

为什么不干脆用 `shutdown()`：它只让空闲 worker 退出，队列里的任务会继续跑完。默认 `TaskQueue` 无界，这意味着进程还得处理几万条积压请求才退得掉。Tomcat 的取舍很明确：**要「处理完在途请求」就在协议层做（`bindOnInit=false` + `gracefulStopAwaitMillis`），池只负责干脆收摊**；那 5 秒不是给业务的宽限，而是给「中断后线程还能不能退出」兜底。

## How many threads can one connection occupy

前面所有推论都建立在一个朴素模型上：一条连接、一条请求、一条 worker，从头占到尾。这个模型只对 HTTP/1.1 的同步请求成立；一旦用了 async 或 HTTP/2，`maxThreads` 与「并发请求数」之间就不再是等号。

| 形态 | 同一时刻占几条 worker | 等待落在哪 |
| :-- | :-- | :-- |
| HTTP/1.1 同步 | 1（同一连接上串行） | worker 阻塞在 socket 读 |
| async / SSE / 长轮询 | 0 或 1 | poller + `Catalina-utility-N`（1 秒扫描） |
| HTTP/2，默认 `useAsyncIO=true` | 0 常驻 + 每条 stream 各 1 条 | 帧解析在 IO 线程，stream 派到池 |
| HTTP/2，`useAsyncIO=false` | 1 条常驻 + 每条 stream 各 1 条 | 连接线程阻塞在帧循环 |
| WebSocket 等 Upgrade | 升级后由 upgrade handler 接管，不再走普通 dispatch | socket 读回调驱动帧解析 |

<div style="text-align: center;">

![一个请求占 worker 多久](./img/thread-occupancy.svg)

</div>

<p style="text-align: center;">
图 6. 一个请求占 worker 多久：横轴是时间，三条泳道分别是同步、async、HTTP/2 对线程池的实际占用；挂起段是虚线，一条 worker 都不占。
</p>

### Async: the worker leaves, the request stays

`startAsync()` 之后 worker 会把请求交出去、自己回池。超时不是靠某条线程阻塞等待，而是由 utility executor 定时扫：

```java
endpoint.start();
monitorFuture = getUtilityExecutor().scheduleWithFixedDelay(this::startAsyncTimeout, 0, 60, TimeUnit.SECONDS);
...
timeoutFuture = getUtilityExecutor().scheduleAtFixedRate(() -> {
    long now = System.currentTimeMillis();
    for (Processor processor : waitingProcessors) {
        processor.timeoutAsync(now);
    }
}, 1, 1, TimeUnit.SECONDS);
```

外层每 60 秒只做一次「守护」（把内层任务重新排上），内层每秒遍历一遍 `waitingProcessors`，超时就直接把事件派回池：

```java
private void doTimeoutAsync() {
    // Avoid multiple timeouts
    setAsyncTimeout(-1);
    asyncTimeoutGeneration = asyncStateMachine.getCurrentGeneration();
    processSocketEvent(SocketEvent.TIMEOUT, true);
}
```

三个推论：

- **`asyncTimeout` 的精度是 1 秒**。它不是一个精确计时器，写 `asyncTimeout="500"` 得到的是「下一次扫描时已超时」；
- **async 把等待从 worker 挪到了 poller 与 utility 线程**。一条 SSE 连接挂一小时不占 worker，但它仍然占一个 `maxConnections` 额度，socket 也还在 poller 的 `Selector` 上；
- **同一个请求一生会用过好几条 worker**。前半段是 `-exec-7`，dispatch 回来可能是 `-exec-31`，所以 jstack 里数 `-exec-` 条数得不到并发请求数。

### HTTP/2: streams instead of requests

HTTP/2 用哪个 upgrade handler，是连接建立时按 socket 能力定的：

```java
@Override
public InternalHttpUpgradeHandler getInternalUpgradeHandler(SocketWrapperBase<?> socketWrapper, Adapter adapter,
        Request coyoteRequest) {
    return socketWrapper.hasAsyncIO() ? new Http2AsyncUpgradeHandler(this, adapter, coyoteRequest, socketWrapper) :
            new Http2UpgradeHandler(this, adapter, coyoteRequest, socketWrapper);
}
```

`useAsyncIO` 默认 `true`，所以默认走 `Http2AsyncUpgradeHandler`——**连接本身不常驻一条 worker**，帧解析挂在 socket 的异步回调上。每条 stream 单独派发：

```java
void processStreamOnContainerThread(StreamProcessor streamProcessor, SocketEvent event) {
    StreamRunnable streamRunnable = new StreamRunnable(streamProcessor, event);
    if (streamConcurrency == null) {
        socketWrapper.execute(streamRunnable);
    } else {
        if (getStreamConcurrency() < protocol.getMaxConcurrentStreamExecution()) {
            increaseStreamConcurrency();
            socketWrapper.execute(streamRunnable);
        } else {
            queuedRunnable.offer(streamRunnable);
        }
    }
}
```

这里有三层上限，作用完全不同：

| 参数 | 默认 | 约束什么 |
| :-- | --: | :-- |
| `maxConnections` | 8192 | 物理连接数，与协议无关 |
| `maxConcurrentStreams` | 100 | 通告给客户端的「一条连接最多几个并发 stream」 |
| `maxConcurrentStreamExecution` | 20 | 一条连接同时能派出几条 worker，超出的在 `queuedRunnable` 里排队 |
| `maxThreads` | 200 | 所有连接、所有 stream 共用的 worker 上限 |

只有 `useAsyncIO=false`（或 socket 不支持异步 IO）时才退回 `Http2UpgradeHandler`：它自己在一条 worker 上跑 `parser.readConnectionPreface(...)` 与帧循环，连接不断就一直占着——「HTTP/2 一连接一线程」这个说法正是从这条路径来的，默认配置下不成立。

### What this changes for sizing

- **排队点变成两个**：连接内的 stream 队列（`maxConcurrentStreamExecution`）与线程池队列（`maxQueueSize`）。HTTP/2 下 `maxThreads` 比 HTTP/1.1 更容易先到顶——20 × 连接数 远大于 200；
- **`currentThreadsBusy` 低不等于没并发**。async/HTTP2 场景下大量请求挂在 poller 上，池里的线程是闲的，此时调 `maxThreads` 纯属浪费；
- **两个计数器不再一一对应**。`completedTaskCount` 记的是「任务跑完的次数」，async 一次请求会派发多次，所以它通常大于 `GlobalRequestProcessor.requestCount`；反过来如果它明显小于 `requestCount`，说明请求还在路上（挂起或处理中）。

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

虚拟线程模式下有四个「看起来还在、其实没变」的边界，值得逐条确认：

| 项 | 是否仍生效 | 说明 |
| :-- | :-- | :-- |
| `maxThreads` / `minSpareThreads` | 否 | 无池可调，配置静默失效 |
| `maxQueueSize` | 否 | 没有队列，`execute()` 直接起线程 |
| `maxConnections` / `LimitLatch` | 是 | 连接闸门在 endpoint 层，与执行器无关 |
| `connectionTimeout` / `keepAliveTimeout` | 是 | 属于 socket 属性 |

还有一个观测上的副作用：`VirtualThreadExecutor` 只继承 `AbstractExecutorService`，不是 `ResizableExecutor`，所以 endpoint 的 `getCurrentThreadCount()` / `getCurrentThreadsBusy()` 一律返回 `-1`。**虚拟线程模式下 JMX 上没有线程数可看**，只能靠 jstack 里的 `-virt-` 名字或 JFR 的虚拟线程事件。

⚠️ 网上常见的 `protocolHandlerVirtualThreadExecutorDefault` 这个属性名在 11.0.26 的 catalina 与 coyote 源码里**零命中**，不要按它去配。判断属性是否存在，用 `grep -rn "<属性名>" java/org/apache/tomcat/` 或直接查 11.0 的 config 文档，比查博客可靠。

调优上的真实取舍：虚拟线程消除了「工作线程池排队」这一层，但**没有**消除 `maxConnections`，也没有让 `LimitLatch` 失效。用 `-virt-` 线程名去 jstack/JFR 里确认这条路是否真的生效，比读配置更可靠。与 Jetty 的做法差异见 [Jetty Threading](/docs/CS/Framework/Jetty/Threading.md)。

## Sizing: from Little's law to maxThreads

`maxThreads` 不是「配置项」，是一个**由并发度和处理时长反推出来的结果**。基本关系只有一条（Little's law 在服务器上的直接应用）：

> **并发线程数 ≈ QPS × 单请求占用线程的时间**

按 200 条线程反推，能撑多少 QPS 完全取决于单个请求占线程多久：

| 单请求占线程 | 1000 QPS 需要的并发 | 200 线程能撑的 QPS |
| :-- | --: | --: |
| 10ms（纯内存计算） | 10 | 20 000 |
| 50ms（一次本地缓存+小查询） | 50 | 4 000 |
| 200ms（两三次 DB 往返） | 200 | 1 000 |
| 1s（同步调外部接口） | 1 000 | 200 |

读这张表的正确姿势是「先量 T，再定数」，而不是「先把 `maxThreads` 调到 1000 试试」：

- **T 由下游决定，不由 Tomcat 决定**。DB 连接池只有 20 个连接时，把 `maxThreads` 从 200 提到 500，多出来的 300 条线程只会排队等连接，CPU 多出 300 份上下文切换；
- **CPU 密集型的请求加线程是负收益**。`-virt-` 也救不了 CPU 打满，虚拟线程只把「阻塞等待」变便宜；
- **`minSpareThreads` 决定冷启动手感**。设为 10 意味着低峰只有 10 条常驻，第一个小突发要靠现建线程来接；
- **`maxThreads` 的真实上界常常是 `maxConnections` 与下游连接数**。8192 个连接里同时「在处理中」的可能只有几十个——keep-alive 空闲连接不占线程。

### Measuring T before you size

T 不用估，它在 `GlobalRequestProcessor` 这个 MBean 上，数值来自每个请求结束时的 `updateCounters()`：

```java
void updateCounters() {
    bytesReceived += req.getBytesRead();
    bytesSent += req.getResponse().getContentWritten();

    requestCount++;
    if (req.getResponse().getStatus() >= 400) {
        errorCount++;
    }
    long time = TimeUnit.NANOSECONDS.toMillis(System.nanoTime() - req.getStartTimeNanos());
    this.lastRequestProcessingTime = time;
    processingTime += time;
    if (maxTime < time) {
        maxTime = time;
        maxRequestUri = req.requestURI().toString();
    }
}
```

`processingTime / requestCount` 就是平均 T，`maxTime` 是最差一次。但 `processingTime` 是**自重启以来的累计值**，必须取两个采样点求差：

```text
T ≈ (processingTime₂ − processingTime₁) / (requestCount₂ − requestCount₁)
```

一次 60 秒采样的例子：`requestCount` 从 120 000 走到 132 000，`processingTime` 从 3 600 000 走到 3 960 000 → 12 000 个请求吃掉 360 000ms → `T = 30ms`。按 Little's law，200 线程的理论上限是 `200 / 0.03 ≈ 6 600 QPS`；如果实测只有 3 000 QPS 而 `currentThreadsBusy` 并没顶到 200，瓶颈就不在池上。

计时起点决定了这个 T 到底包含什么——时间戳不在 accept 时打，而在**读到请求行第一个字节**时打：

```java
// Set the start time once we start reading data (even if it is
// just skipping blank lines)
if (parsingRequestLinePhase == 0) {
    parsingRequestLinePhase = 1;
    request.markStartTime();
}
```

| 计入 `processingTime` | 不计入 |
| :-- | :-- |
| 读请求行与 body（慢上传的客户端会算进去，worker 确实被占着） | 在 `TaskQueue` 里排队的时间（worker 还没碰这条请求） |
| 业务处理、写响应 | keep-alive 空闲等待（用独立的 `keepAliveTimeout` 计时） |

这正好是 Little's law 需要的「占住 worker 的时间」，但两处偏差必须记住：

- **异步请求会高估**。`updateCounters()` 在请求真正完成、processor 被回收时才调用，async 挂起的那一段也算进去，此时 T 已经不是「worker 占用时间」。页面上大量 async 或长轮询时，用这个数反推线程需求会偏大。
- **平均值掩盖长尾**。`maxTime` 只给一个自重启以来的最差值，长尾要配业务侧 p99 一起看。另外 `RequestGroupInfo` 在 processor 被回收时会把它的计数并入 `dead*` 字段，所以累计值不会因对象池回收而丢。

读取位置：`Catalina:type=GlobalRequestProcessor,name="http-nio-8080"`，`name` 与 `ThreadPool` 那个完全一样；HTTP/2 上多路复用的请求也记在同一个组里。

另一道闸的机制值得单独说清：连接数上限不是线程池的一部分，而是一个共享模式 AQS 信号量：

```java
private class Sync extends AbstractQueuedSynchronizer {
    @Override
    protected int tryAcquireShared(int ignored) {
        long newCount = count.incrementAndGet();
        if (!released && newCount > limit) {
            if (log.isDebugEnabled()) {
                log.debug(sm.getString("limitLatch.exceeded", Long.valueOf(limit)));
            }
            count.decrementAndGet();
            return -1;
        } else {
            return 1;
        }
    }
```

`countUpOrAwait()` 是 **acceptor 线程自己**在等：latch 打满时 acceptor 阻塞在 `acquireSharedInterruptibly`，于是不再 `accept()`，内核 backlog 开始堆积，backlog 也满了才丢 SYN。所以过载的完整链条是三段，而不是一段：

```text
连接数 ≥ maxConnections（8192）
  → acceptor 阻塞在 LimitLatch
  → 内核 backlog（acceptCount=100）堆积
  → 新 SYN 被丢弃，客户端超时
```

`limit` 是 `volatile` 且可运行期 `setLimit()`，所以调 `maxConnections` 不需要重启；这一点与 `maxQueueSize` 恰好相反。

热调的两种方向不对称，源码注释写得很清楚：

```java
/**
 * ... If the new limit is less than the number of acquired shares, no more
 * shares of the latch will be issued until sufficient shares have been
 * returned to reduce the number of acquired shares to below the new limit.
 * If the limit is increased, threads currently in the queue may not be
 * issued one of the newly available shares until the next request is made
 * for a latch.
 */
public void setLimit(long limit) {
    if (limit < 0) {
        throw new IllegalArgumentException(sm.getString("limitLatch.badLimit", String.valueOf(limit)));
    }
    this.limit = limit;
}
```

- **调小**：已经建立的连接不会被踢，只是不再发新额度，直到在途连接关到新上限以下；
- **调大**：`setLimit()` 只写字段，**不唤醒** AQS 上等着的 acceptor——它要等下一次 `countDown()`（某个连接关闭）才有机会重新 `tryAcquireShared`。所以扩 `maxConnections` 之后连接不会立刻恢复，得等已有连接释放一次。

还有一对开关只在停机/暂停时用：`releaseAll()` 把 `released` 置 true，**从此 `limit` 被忽略**，直到 `reset()` 把计数清零并复位标志——`AbstractEndpoint.pause()` 就是靠它把所有阻塞在 `countUpOrAwait` 的 acceptor 一次性放行，然后由后面的 dispatch 逻辑把它们拒掉。

## Watching the pool

先分清两个 MBean，它们暴露的不是同一批数字：

| MBean | ObjectName | 关键属性 |
| :-- | :-- | :-- |
| `ThreadPool` | `Catalina:type=ThreadPool,name="http-nio-8080"` | `currentThreadCount`、`currentThreadsBusy`、`maxThreads`、`connectionCount`、`maxConnections` |
| `Executor` | `Catalina:type=Executor,name="sharedPool"` | `poolSize`、`activeCount`、`largestPoolSize`、`completedTaskCount`、`maxThreads`、`maxQueueSize` |

两个 MBean 的取值来源是同一个池，只是名字不同——`ThreadPool` 上的 `currentThreadCount` / `currentThreadsBusy` 就是把 `poolSize` / `activeCount` 转了一手：

```java
public int getCurrentThreadsBusy() {
    Executor executor = this.executor;
    if (executor != null) {
        if (executor instanceof ThreadPoolExecutor) {
            return ((ThreadPoolExecutor) executor).getActiveCount();
        } else if (executor instanceof java.util.concurrent.ThreadPoolExecutor) {
            return ((java.util.concurrent.ThreadPoolExecutor) executor).getActiveCount();
        } else if (executor instanceof ResizableExecutor) {
            return ((ResizableExecutor) executor).getActiveCount();
        } else {
            return -1;
        }
    } else {
        return -2;
    }
}
```

两个哨兵值要背下来：**`-1` 表示执行器类型认不出来**（虚拟线程模式就落在这），**`-2` 表示根本没有执行器**（endpoint 还没启动）。它们都不是「线程数为负」，别当故障处理。

### Turning the knobs at runtime

前面几张表反复出现「可以热改」，入口其实就在 setter 里——`startInternal()` 之后调同样生效：

```java
public void setMaxThreads(int maxThreads) {
    this.maxThreads = maxThreads;
    if (executor != null) {
        executor.setMaximumPoolSize(maxThreads);
    }
}

public void setMinSpareThreads(int minSpareThreads) {
    this.minSpareThreads = minSpareThreads;
    if (executor != null) {
        executor.setCorePoolSize(minSpareThreads);
    }
}
```

所以 `jconsole` 里写 `Catalina:type=Executor,name=sharedPool` 的 `maxThreads`，效果等同于改 `server.xml` 再重启（只是不落盘）。endpoint 内置池走 `AbstractEndpoint.setMaxThreads`，只在 `internalExecutor` 为 true 时下发，MBean 是 `Catalina:type=ThreadPool,name="http-nio-8080"`。

| 参数 | 能热改 | 下发路径 | 坑 |
| :-- | :-- | :-- | :-- |
| `<Executor maxThreads>` | 是 | `setMaxThreads` → `setMaximumPoolSize` | 新值小于 `minSpareThreads` 时抛 `IllegalArgumentException`，JMX 上表现为设置失败 |
| `<Executor minSpareThreads>` | 是 | `setMinSpareThreads` → `setCorePoolSize` | 调大时按当前队列长度预启动；调小时 `interruptIdleWorkers`，多余核心线程在 `maxIdleTime` 后退出 |
| `<Executor maxIdleTime>` | 是 | `setMaxIdleTime` → `setKeepAliveTime` | 调小会立刻 `interruptIdleWorkers`；阻塞在 `take()` 的核心线程不受影响 |
| `<Connector maxThreads>` | 是（仅内置池） | `AbstractEndpoint.setMaxThreads` | 共享池时静默跳过，连 `getMaxThreads()` 都返回 `-1` |
| `<Connector maxConnections>` | 是 | `setMaxConnections` → `LimitLatch.setLimit` | 调小不踢已建立的连接，只限制新连接；设 `-1` 是 `releaseConnectionLatch` |
| `acceptCount` | 否 | `ServerSocket` 的 backlog，改需重绑监听 | 只能重启 |
| `maxQueueSize` | 否 | `resizeQueue()` 恒返回 false，容量构造期写死 | 只能重启 |
| `useVirtualThreads` | 否 | `createExecutor()` 里的分支启动时已定 | 只能重启 |

两条顺序上的注意：

- **降容量要先降 core 再降 max**。`setMaximumPoolSize` 里写着 `if (maximumPoolSize < corePoolSize) throw new IllegalArgumentException()`，所以想把 200/50 收到 100，先把 `minSpareThreads` 降到 100 以内，否则第一次写就被拒。
- **升 core 不保证立刻加线程**。`setCorePoolSize` 只按 `workQueue.size()` 做启发式预启动，队列空就一条也不加——这与构造期无条件 `prestartAllCoreThreads()` 是两套行为。

三种饱和形态，判据各不相同：

| 形态 | 观测特征 | 结论 |
| :-- | :-- | :-- |
| 线程池打满 | `currentThreadsBusy == maxThreads` 且持续，`currentThreadCount == maxThreads` | 线程不够或 T 太长，先看下游 |
| 队列堆积 | 线程数到顶、`activeCount` 到顶，但**延迟**持续上涨而 JMX 上看不到队列 | 默认无界队列在兜，`maxQueueSize` 未设 |
| 连接闸门打满 | `connectionCount` 接近 `maxConnections`，同时 `acceptCount` 不增长 | 瓶颈在连接数，不在线程 |

第三行容易被误判：连接满了之后线程可能还很闲（长连接空转），此时调 `maxThreads` 毫无作用。

至于队列深度，**默认没有可观测指标**。`TaskQueue` 是 `LinkedBlockingQueue`，`ThreadPoolExecutor` 没有把 `size()` 暴露到 JMX，所以「排了多少」只能间接看：客户端延迟上升、`activeCount` 到顶、`completedTaskCount` 增速下降。想直接看队列，只能设 `maxQueueSize` 把它变成有界队列、并接受拒绝语义，或者挂一个自定义 Valve 打点。

jstack 是最朴素也最可靠的补充手段：按线程名数一遍 `-exec-` 条数与状态。正常工作线程的堆栈底部是 `TaskQueue.take`（空闲）或业务调用链（忙）；如果大量线程卡在 `LimitLatch.countUpOrAwait`，那是 acceptor 在等连接额度，问题不在池。

### Taking a snapshot when the pool is full

现场取证按「先取数、再抓栈、最后才动参数」三步走，顺序反了就会改错东西。

**第一步，五个数字**（两个 MBean 就够）：

| 数字 | 位置 | 读法 |
| :-- | :-- | :-- |
| `currentThreadsBusy` / `maxThreads` | `ThreadPool` | 只有前者顶到后者才算池满；长期 30% 以下说明瓶颈不在这 |
| `largestPoolSize` | `Executor` | 历史峰值。这比当前值有用得多——它记录池真的长到过多少 |
| `completedTaskCount` 增量 | `Executor` | 与 `requestCount` 增量对比，判断「一次请求派发了几次任务」 |
| `connectionCount` / `maxConnections` | `ThreadPool` | 接近 8192 时是闸门先满，加线程无用 |
| `maxTime` | `GlobalRequestProcessor` | 最差的一次请求，配合日志里的 URI 定位长尾 |

一句话判据：`largestPoolSize` 一直贴着 `minSpareThreads`，说明池从来没被撑起来过——那就不是容量问题，要么流量没到，要么你调的是另一个 connector。

**第二步，抓三次栈，间隔 5 秒**：

```text
jcmd <pid> Thread.print > t1.txt   # 等 5 秒
jcmd <pid> Thread.print > t2.txt   # 等 5 秒
jcmd <pid> Thread.print > t3.txt
```

三次是为了区分「一直在做」和「碰巧在」：连续三次落在同一段业务代码才是真忙，只出现一次的多半是路过。

按堆栈把 `-exec-` 线程分四类：

| 堆栈特征 | 含义 | 处置方向 |
| :-- | :-- | :-- |
| `TaskQueue.take` / `poll` | 空闲，池没吃满 | 别动 `maxThreads` |
| `NioSocketImpl.read` 加 Tomcat 帧、无业务帧 | 等客户端发完请求（慢上传） | 收紧 `connectionTimeout`，查客户端 |
| 业务帧下挂着 JDBC / HTTP 客户端的 read | 等下游 | 查下游与它的连接池；加 `maxThreads` 只会把线程堆在连接池上 |
| 纯业务帧、无阻塞点、CPU 高 | 真在算 | 加线程无效，优化代码或加机器 |

**第三步，才轮到改参数**：把 `maxThreads` 与 `maxConnections` 分开评估——池满而连接没满，是线程或 T 的问题；连接满而池闲，是闸门问题；两者都没满但延迟仍高，是队列问题，先把 `maxQueueSize` 设成有界并接受拒绝语义。

## Compared with other servers

把镜头拉远一点，四种服务端的线程模型差别都在「谁等、等在哪」：

| | 线程模型 | 过载时的默认表现 |
| :-- | :-- | :-- |
| Tomcat | 固定 1 acceptor + 1 poller，工作线程走「先扩后排队」的池 | 无界队列兜底，延迟线性上涨，客户端先超时 |
| Jetty | `QueuedThreadPool` 与 connector 解耦、可共享，按需扩到 `maxThreads`，空闲按 `idleTimeout` 回收 | 队列与拒绝策略在池内决定，细节见 [Jetty Threading](/docs/CS/Framework/Jetty/Threading.md) |
| Undertow | XNIO 把 IO 线程（数量级≈CPU 核数）与 worker 线程分开，阻塞式 Servlet 跑在 worker 上 | worker 池默认远大于 Tomcat，容易把压力直接传到下游 |
| Netty | 没有「池」这一层，连接绑在 EventLoop 线程上，业务 handler 默认就在 IO 线程里跑 | 一个阻塞调用会拖住该 EventLoop 上的所有连接 |

差别最大的是 Netty：Tomcat 至少有一层「任务队列」把请求和线程解耦，Netty 的 handler 跑在 EventLoop 上，写阻塞代码的代价是整条 EventLoop 上的连接一起卡住——这也是 Netty 生态里到处强调「别阻塞 EventLoop」的原因。

Spring Boot 只是把这页的属性换了个名字，映射关系固定：

| Spring Boot 属性 | Tomcat 属性 | 默认 |
| :-- | :-- | --: |
| `server.tomcat.threads.max` | `maxThreads` | 200 |
| `server.tomcat.threads.min-spare` | `minSpareThreads` | 10 |
| `server.tomcat.max-connections` | `maxConnections` | 8192 |
| `server.tomcat.accept-count` | `acceptCount` | 100 |

队列容量不在其中——`ServerProperties` 里没有对应字段，要设 `maxQueueSize` 只能自己写 `TomcatConnectorCustomizer`（或回到 `server.xml`）。所以「Spring Boot 默认无限排队」这句话是准确的：四个可配项里没有一个能把过载变成快速失败。

## Why This Shape

- **为什么用无界队列 + 改 `offer()`，而不是 `SynchronousQueue`？** JDK 的 `Executors.newCachedThreadPool()` 用 `SynchronousQueue` 也能做到「来一个任务建一个线程」，但没有队列缓冲，瞬时峰值会无限建线程。Tomcat 要的是有上界（`maxThreads`）的 eager 扩线程：无界队列提供兜底缓冲，`offer()` 返回 false 提供扩线程信号，两者合起来既快又不会突破上限。
- **`getSubmittedCount()` 为什么不用 `getActiveCount()`？** 后者只算真正跑起来的线程，任务在队列里或刚交给 worker 还没开跑时统计不到。用它做「线程够不够」的判据会低估负载、过早入队；`submittedCount` 覆盖全生命周期，才是对的信号。
- **为什么连 `RejectedExecutionHandler` 都自带一套？** 11 的 `ThreadPoolExecutor` 已经不继承 JDK 类，handler 接口自然是自己的（`org.apache.tomcat.util.threads.ThreadPoolExecutor.RejectedExecutionHandler`），默认实现是只抛异常的 `RejectPolicy`。好处是不受 JDK 内部实现变化影响，代价是**你不能把 JDK 的 `CallerRunsPolicy` 直接塞进去**——类型不兼容，要自己实现一个。
- **为什么默认不拒绝，而是无限排队？** 对 Web 服务器来说，「慢」通常比「断」可接受：客户端有自己的超时，能重试；连接被重置则会直接变成错误率。所以默认 `maxQueueSize=Integer.MAX_VALUE`，把拒绝权交给客户端超时。这是一条产品级取舍，不是疏忽——想改成快速失败，就得显式设 `maxQueueSize`。
- **停机为什么用 `shutdownNow()` 而不是 `shutdown()`？** 走到关池这一步，入口已经断了、容器也停了，剩下的任务要么躺在队列里、要么正在跑。`shutdown()` 只让空闲 worker 退出，无界队列里的积压会继续跑完，进程迟迟退不掉。所以「处理完在途请求」被挪到协议层（`bindOnInit=false` + `gracefulStopAwaitMillis`），池的职责只剩干脆收摊；那 5 秒 `executorTerminationTimeoutMillis` 是给「中断不动的线程」兜底，不是给业务的宽限。
- **线程替换为什么绑在任务边界而不是定时强制？** 在任务结束后换线程，天然的静默点，不需要抢锁中断正在处理的请求；`threadRenewalDelay` 再把退休动作铺开到时间轴上，避免整池同时重建。保护的是「热部署不泄漏 classloader」这条不变量。
- **虚拟线程为什么做成 endpoint 的分支而不是新 executor 类？** 它和传统池是互斥的两种工作线程来源，放在 `createExecutor()` 的一个 if 里能让上层 `processSocket()` 完全无感——后者只认 `Executor` 接口。代价是 `maxThreads` 等参数在该模式下静默失效，只能靠线程名区分。

## Common Pitfalls

- **`maxThreads` 只是上限之一**：真正同时在跑的请求数受 `maxConnections`、`acceptCount` 与队列策略共同约束，单看这一个数字会得出错误的容量结论
- **共享 `executor` 时 Connector 上的线程参数被忽略**：一旦指定 `executor`，`maxThreads` / `minSpareThreads` / `threadsMaxIdleTime` 由 Executor 决定，Connector 上写的那份不生效也不报错，连 `getMaxThreads()` 都会返回 `-1`
- **开虚拟线程后 `maxThreads` 失去意义**：每个请求一个虚拟线程，池大小不再限制并发；但 `maxConnections` 仍然有效，瓶颈转移到连接数与下游
- **`TaskQueue` 默认无界**：「先扩线程、扩不动再入队」，队列一旦显式设小，超出的任务会变成拒绝而不是排队——而拒绝的表现是**断连**，不是 503
- **`maxQueueSize` 改不了热**：`TaskQueue` 容量在构造时写死，`resizeQueue()` 恒返回 `false`；想改只能重启。`maxThreads` / `minSpareThreads` / `maxIdleTime` 则可以热改
- **`<Connector>` 与 `<Executor>` 的空闲时间属性名不同**：前者 `threadsMaxIdleTime`，后者 `maxIdleTime`，写错只得到一条 `did not find a matching property` 告警，配置静默不生效
- **`prestartminSpareThreads` 在 11 已不存在**：预启动改为构造期无条件执行，还按老文档配这个属性会得到「未知属性」告警
- **空闲的核心线程永不消亡**：`allowCoreThreadTimeOut` 始终为 false，`minSpareThreads` 条 `exec` 线程会一直 `WAITING` 在 `TaskQueue.take`。jstack 里看到 10 条空闲 `exec` 是正常形态，不是线程泄漏
- **`connectionTimeout` 不覆盖排队时间**：它只管 socket 空闲，请求在队列里等多久它不看；过载时的「20s 超时」往往是队列深度造成的
- **`endpoint.executor.fail` 是容量告警，不是偶发异常**：它意味着池与队列同时满了，随后连接被关闭；出现即应视为过载信号
- **`currentThreadsBusy = -1` 不是 bug**：虚拟线程模式下执行器不是 `ResizableExecutor`，JMX 只能返回哨兵值 `-1`（`-2` 表示执行器尚未创建）
- **默认配置下不存在「优雅停机」**：`bindOnInit` 默认 `true`，`closeServerSocketGraceful()` 整段空转；`Service.gracefulStopAwaitMillis` 默认 0，等待直接跳过。两处都改才有排空语义
- **停池用的是 `shutdownNow()`**：`drainQueue()` 把排队中的请求静默丢弃（没有日志），`interruptWorkers()` 打断正在跑的请求；5 秒没停干净只留一条 `endpoint.warn.executorShutdown`
- **热改 `maxThreads` 不能低于 `minSpareThreads`**：`setMaximumPoolSize` 先校验再赋值，违反直接抛 `IllegalArgumentException`，JMX 上看起来像「点了没反应」
- **`processingTime` 不含排队、却含 async 挂起**：用它算 T 之前先确认业务里没有大量 async 或长轮询，否则 T 被系统性高估
- **HTTP/2 的三个数都不是线程数**：`maxConcurrentStreams`（默认 100）是通告给客户端的并发流上限，`maxConcurrentStreamExecution`（默认 20）是单连接能同时派出几条 worker，真正的池上限仍然只有 `maxThreads`
- **async 不占 worker 但占连接额度**：一条挂一小时的 SSE 连接，`currentThreadsBusy` 上看不见，`connectionCount` 上一直占着；只盯线程数会得出「还能再接一万个」的错误结论
- **`maxConnections` 调大不会立刻放行 acceptor**：`setLimit()` 只写字段，AQS 上等着的 acceptor 要等下一次 `countDown()`（某个连接关闭）才被唤醒；调小则相反——已建连接不踢，只是不再发新额度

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
4. [Apache Tomcat 11.0.26 source: TaskThread / TaskThreadFactory](https://github.com/apache/tomcat/blob/11.0.26/java/org/apache/tomcat/util/threads/TaskThread.java)
5. [Apache Tomcat 11.0.26 source: LimitLatch](https://github.com/apache/tomcat/blob/11.0.26/java/org/apache/tomcat/util/threads/LimitLatch.java)
6. [Apache Tomcat 11.0.26 source: StandardThreadExecutor](https://github.com/apache/tomcat/blob/11.0.26/java/org/apache/catalina/core/StandardThreadExecutor.java)
7. [Apache Tomcat 11.0.26 source: ThreadLocalLeakPreventionListener](https://github.com/apache/tomcat/blob/11.0.26/java/org/apache/catalina/core/ThreadLocalLeakPreventionListener.java)
8. [Apache Tomcat 11.0.26 source: VirtualThreadExecutor](https://github.com/apache/tomcat/blob/11.0.26/java/org/apache/tomcat/util/threads/VirtualThreadExecutor.java)
