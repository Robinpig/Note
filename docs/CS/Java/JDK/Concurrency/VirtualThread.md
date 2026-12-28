## Introduction

虚拟线程（virtual thread）是 `java.lang.Thread` 的轻量级实现：它不绑定某个 OS 线程，而是由 JVM 调度到少量平台线程——**载体线程（carrier thread）**——上运行。代码在虚拟线程中阻塞时，运行时把它的栈从 carrier 上卸载、保存到堆上，carrier 立即去执行其他虚拟线程；等待结束后再从堆上恢复，可能换到另一个 carrier。

它与平台线程的对照：

| 维度 | 平台线程 | 虚拟线程 |
| --- | --- | --- |
| 底层资源 | 一对一绑定 OS 线程，生命周期内独占 | M:N 映射到 carrier；阻塞时卸载，不独占 OS 线程 |
| 栈 | 由 OS 维护，通常较大 | 栈帧可 freeze 到堆上的 `StackChunk`，按需增长 |
| 数量级 | 受 OS 线程数限制 | 可达百万级堆对象（受内存与下游资源约束） |
| 适用场景 | 通用，包括长期 CPU 密集任务 | 大部分时间在等待的任务，如 I/O、锁等待、`sleep` |
| 成本 | 执行速度基准 | **不更快**；用吞吐（scalability）换等待成本，不是降低单请求延迟 |

虚拟线程实现与虚拟内存类似：OS 把大块虚拟地址空间映射到有限物理内存；JVM 把大量虚拟线程映射到少量 carrier。它们仍是 `Thread` 实例，支持 `ThreadLocal`、`join`、`interrupt`、`Thread.Builder` 等接口，但线程栈、调度、阻塞语义和部分 `Thread` 方法的行为与平台线程不同。

本文以 JDK 25（`jdk-25.0.5-ga`）的 `java.lang.VirtualThread`、`java.lang.Thread`、`java.lang.ThreadBuilders`、`java.util.concurrent.ThreadPerTaskExecutor` 与 `jdk.internal.vm.Continuation` 源码为基线，按“对象结构 → 调度器 → 生命周期与状态机 → park/unpark/interrupt → monitor 与 pinning → Executor 与资源约束”的顺序展开。先看一张总图：堆上的虚拟线程、carrier 池和 continuation 的关系。

![虚拟线程的三层结构](./img/virtualthread-mount-unmount-sketch.svg)
<p style="text-align: center;">图 1. 虚拟线程的三层结构：堆上的 VirtualThread 与少数载体线程：虚拟线程保存状态与 Continuation，carrier 负责实际执行，mount/unmount 在两者之间切换执行身份。</p>

## Architecture

### Class Hierarchy and Object Shape

JDK 25 中虚拟线程的继承关系不是直接 `VirtualThread extends Thread`，而是多了一个 sealed 基类：

```java
// BaseVirtualThread.java
abstract sealed class BaseVirtualThread extends Thread
        permits VirtualThread, ThreadBuilders.BoundVirtualThread {
    abstract void park();
    abstract void parkNanos(long nanos);
    abstract void unpark();
}
```

- **`VirtualThread`**：正常的基于 Continuation 的实现；构造器包级可见，由 `ThreadBuilders.newVirtualThread` 创建。
- **`ThreadBuilders.BoundVirtualThread`**：当 `ContinuationSupport.isSupported()` 为 false（VM 不支持 continuation）时的回退实现，内部仍用一个平台线程承载任务，`park`/`unpark` 直接委托 `Unsafe.park`/`Unsafe.unpark`；它保留了“虚拟线程”的 API 语义，但没有 M:N 调度能力。
- `Thread.isVirtual()` 的实现只是 `(this instanceof BaseVirtualThread)`；`Thread.ofVirtual()` 返回 `ThreadBuilders.VirtualThreadBuilder`。

`VirtualThread` 的关键字段：

```java
final class VirtualThread extends BaseVirtualThread {
    private static final ContinuationScope VTHREAD_SCOPE =
        new ContinuationScope("VirtualThreads");
    private static final ForkJoinPool DEFAULT_SCHEDULER = createDefaultScheduler();

    private final Executor scheduler;
    private final Continuation cont;
    private final Runnable runContinuation;

    private volatile int state;                  // 状态机，见下节
    private volatile boolean parkPermit;         // LockSupport 许可
    private volatile boolean blockPermit;        // monitor 解锁许可
    private volatile boolean onWaitingList;      // 在等待解锁的虚拟线程链表中
    private volatile VirtualThread next;         // 等待链表后继
    private volatile boolean notified;           // Object.notify/notifyAll 标记
    private byte timedWaitSeqNo;                 // 定时 wait 的序号，防旧超时误唤醒
    private long timeout;                        // timed park/wait 超时纳秒
    private Future<?> timeoutTask;               // 超时任务
    private volatile Thread carrierThread;       // mounted 时的 carrier
    private volatile CountDownLatch termination; // join 时懒创建的终止信号
}
```

这里要区分三个层次：

1. **`VirtualThread` 对象**：一个 `Thread` 子类实例，保存线程名、`threadId`、状态、park permit、carrier 引用、`termination` 等；它本身可以处于 unmounted 状态而没有任何 carrier。
2. **`Continuation cont`**：`VThreadContinuation extends Continuation`，持有 `VTHREAD_SCOPE` 与包装后的任务；真正能在堆与 carrier 栈之间搬运的是它和它拥有的 `StackChunk` 链。字段 `tail` 在 `Continuation` 中，`StackChunk` 负责保存挂起栈帧及 GC 需要的引用。
3. **`Runnable runContinuation = this::runContinuation`**：提交给 `scheduler`（默认 `DEFAULT_SCHEDULER`）的调度单元。carrier 每次从 FJP 队列拿到它，就执行一次“挂载 → 运行 continuation → 卸载”。

`VThreadContinuation` 与 `runContinuation()` 的源码骨架：

```java
private static class VThreadContinuation extends Continuation {
    VThreadContinuation(VirtualThread vthread, Runnable task) {
        super(VTHREAD_SCOPE, wrap(vthread, task));
    }
    @Override
    protected void onPinned(Continuation.Pinned reason) {
        // 不在这里抛异常；park 调用方通过 yield 返回值走 parkOnCarrierThread
    }
    private static Runnable wrap(VirtualThread vthread, Runnable task) {
        return new Runnable() {
            @Hidden @JvmtiHideEvents
            public void run() {
                vthread.notifyJvmtiStart();
                try {
                    vthread.run(task);
                } finally {
                    vthread.notifyJvmtiEnd();
                }
            }
        };
    }
}

private void runContinuation() {
    if (Thread.currentThread().isVirtual())
        throw new WrongThreadException();        // carrier 必须是平台线程

    int initialState = state();
    if (initialState == STARTED || initialState == UNPARKED
            || initialState == UNBLOCKED || initialState == YIELDED) {
        if (!compareAndSetState(initialState, RUNNING))
            return;
        if (initialState == UNPARKED) {
            cancelTimeoutTask();
            setParkPermit(false);                // 消费 park permit
        } else if (initialState == UNBLOCKED) {
            cancelTimeoutTask();
            blockPermit = false;
        }
    } else {
        return;                                  // 非 runnable 状态，直接退出
    }

    mount();
    try {
        cont.run();
    } finally {
        unmount();
        if (cont.isDone())
            afterDone();                         // 完成：TERMINATED + countDown
        else
            afterYield();                        // 内部 yield：更新状态并可能重新提交
    }
}
```

`runContinuation()` 中的状态集合说明：只有 `STARTED`、`UNPARKED`、`UNBLOCKED`、`YIELDED` 四种状态允许被 carrier 恢复；`PARKED`、`BLOCKED`、`WAIT` 等均处于 unmounted 等待状态，必须等事件把它们 CAS 成可运行状态并重新提交 `runContinuation`。

### Mount and Unmount: Swapping Thread.currentThread()

`Thread.currentThread()` 是 intrinsic native 方法；虚拟线程执行时，它返回 `VirtualThread`，普通代码看不到底层 carrier。切换由 `mount()`/`unmount()` 完成：

```java
// VirtualThread.mount（节选）
private void mount() {
    notifyJvmtiMount(true);
    Thread carrier = Thread.currentCarrierThread();
    setCarrierThread(carrier);

    // 同步虚拟线程与 carrier 的中断状态
    if (interrupted) {
        carrier.setInterrupt();
    } else if (carrier.isInterrupted()) {
        synchronized (interruptLock) {
            if (!interrupted)
                carrier.clearInterrupt();
        }
    }
    carrier.setCurrentThread(this);              // currentThread() 此后返回虚拟线程
}

// VirtualThread.unmount（节选）
private void unmount() {
    Thread carrier = this.carrierThread;
    carrier.setCurrentThread(carrier);           // 恢复为平台线程
    synchronized (interruptLock) {
        setCarrierThread(null);                  // 与 interrupt() 的读取互斥
    }
    carrier.clearInterrupt();
    notifyJvmtiUnmount(false);
}
```

`unmount()` 用 `interruptLock` 保护 `carrierThread = null` 与 `interrupt()` 中对 `carrierThread` 的读取；`mount()` 在进入 continuation 前把虚拟线程自己的 `interrupted` 标志同步到 carrier。JFR/JVMTI 的 start/end/mount/unmount 事件都围绕这对方法成对出现，所以 JVMTI agent 能观测到虚拟线程的挂载切换，而不会把 carrier 的身份误认为业务线程。

## State Machine

`VirtualThread` 用一个 `volatile int state` 表示运行/挂起状态，没有为每个等待条件维护独立锁；状态常量与转换注释直接在源码头部列出。完整常量如下（`TERMINATED = 99`）：

| 分组 | 常量 | 说明 |
| --- | --- | --- |
| 生命周期 | `NEW=0`、`STARTED=1`、`RUNNING=2`、`TERMINATED=99` | `RUNNING` 是唯一 mounted 的可执行状态；`STARTED` 表示已提交调度但尚未首次运行 |
| park | `PARKING=3`、`PARKED=4`、`PINNED=5`、`TIMED_PARKING=6`、`TIMED_PARKED=7`、`TIMED_PINNED=8`、`UNPARKED=9` | `PARKED`/`TIMED_PARKED` 是卸载态；`PINNED`/`TIMED_PINNED` 是 yield 失败后在 carrier 上 `Unsafe.park` 的态 |
| yield | `YIELDING=10`、`YIELDED=11` | `Thread.yield()` 的卸载与重调度 |
| monitor enter | `BLOCKING=12`、`BLOCKED=13`、`UNBLOCKED=14` | 等待进入 `synchronized`/monitor 的卸载态 |
| Object.wait | `WAITING=15`、`WAIT=16`、`TIMED_WAITING=17`、`TIMED_WAIT=18` | wait/notify/超时/中断 |

另外还有 `SUSPENDED = 1 << 8`，它不是独立状态，而是 `getStackTrace()` 在读取卸载栈时临时叠加到 `state` 上的位；`threadState()` 统一用 `s & ~SUSPENDED` 还原。

![VirtualThread 状态机](./img/virtualthread-state-machine-sketch.svg)
<p style="text-align: center;">图 2. VirtualThread 状态机：RUNNING 之外的每一组状态都在描述“怎么卸载”：park、monitor、Object.wait、yield 各有独立的状态对，JEP 491 后 monitor/wait 阻塞也走卸载路径。</p>

常见转换在源码注释与 `afterYield()`/`runContinuation()` 中一一对应：

- `NEW → STARTED`（`Thread.start`），`STARTED → RUNNING`（首次 carrier 执行），`RUNNING → TERMINATED`（`cont.isDone()` 后 `afterDone()`）；`start` 提交失败则 `STARTED → TERMINATED`。
- `RUNNING → PARKING → PARKED → UNPARKED → RUNNING`：`LockSupport.park` 挂起成功；`PARKING` 时 `yield` 失败则回到 `RUNNING`，再进入 `PINNED` 在 carrier 上阻塞。
- `RUNNING → TIMED_PARKING → TIMED_PARKED → UNPARKED → RUNNING`：带超时 park；超时或 `unpark` 都走 `UNPARKED` 重新调度；若 `yield` 失败则 `TIMED_PINNED`。
- `RUNNING → YIELDING → YIELDED → RUNNING`：`Thread.yield()` 成功后 `afterYield` 置 `YIELDED` 并重新入队；失败则回 `RUNNING`。
- `RUNNING → BLOCKING → BLOCKED → UNBLOCKED → RUNNING`：`monitorenter` 等锁的卸载路径。
- `RUNNING → WAITING → WAIT`；`WAIT → BLOCKED`（notify/notifyAll，等待重入 monitor）、`WAIT → UNBLOCKED`（interrupt）；定时版本是 `TIMED_WAITING → TIMED_WAIT → BLOCKED/UNBLOCKED`。

`Thread.getState()` 由 `VirtualThread.threadState()` 映射：mounted 的 `RUNNING` 会进一步读取 `carrierThread.threadState()`（例如 carrier 正在 `Thread.sleep` 时对外表现为 `TIMED_WAITING`）；`PARKED`/`PINNED`/`WAIT` 映射为 `WAITING`，`TIMED_PARKED`/`TIMED_PINNED`/`TIMED_WAIT` 映射为 `TIMED_WAITING`，`BLOCKING`/`BLOCKED` 映射为 `BLOCKED`，过渡态（`PARKING`/`WAITING` 等）映射为 `RUNNABLE`。`getStackTrace()` 在 mounted 时走 `super.asyncGetStackTrace()`；unmounted 时用 `tryGetStackTrace()` 给状态临时加 `SUSPENDED`，对 `cont.getStackTrace()` 取快照后再恢复，若期间有 unpark/notify 到达则重新提交，避免漏掉唤醒。

## Parking, Yielding, and Interrupt

### park / parkNanos

`LockSupport.park` 在虚拟线程上会分派到 `VirtualThread.park()`；它的核心是**先尝试通过 continuation yield 卸载，失败才退化为 carrier park**：

```java
// VirtualThread.park（节选）
@Override
void park() {
    assert Thread.currentThread() == this;

    // 已有 permit 或已中断：直接返回（消费 permit）
    if (getAndSetParkPermit(false) || interrupted)
        return;

    boolean yielded = false;
    setState(PARKING);
    try {
        yielded = yieldContinuation();       // Continuation.yield(VTHREAD_SCOPE)
    } catch (OutOfMemoryError e) {
        // 栈无法 freeze/内存不足时走 carrier park
    } finally {
        if (!yielded) {
            assert state() == PARKING;
            setState(RUNNING);               // yield 失败，回到 RUNNING
        }
    }

    // pinned 或 OOME：只能占住 carrier 阻塞
    if (!yielded)
        parkOnCarrierThread(false, 0);
}
```

`yieldContinuation()` 调用 `Continuation.yield(VTHREAD_SCOPE)`；成功时当前 carrier 从 `cont.run()` 返回，执行路径进入 `runContinuation` 的 `finally`，再调用 `afterYield()`：

```java
// afterYield（park 分支节选）
int s = state();
if (s == PARKING || s == TIMED_PARKING) {
    int newState;
    if (s == PARKING) {
        setState(newState = PARKED);
    } else {
        long timeout = this.timeout;
        timeoutTask = schedule(this::parkTimeoutExpired, timeout, NANOSECONDS);
        setState(newState = TIMED_PARKED);
    }
    // 挂起窗口内可能已经被 unpark
    if (parkPermit && compareAndSetState(newState, UNPARKED)) {
        lazySubmitRunContinuation();
    }
    return;
}
```

这里有几个容易读错的细节：

- `park()` 入口的 `getAndSetParkPermit(false)` 会**消费**已有 permit：如果 `unpark` 先到，`park()` 不阻塞直接返回；如果在 `PARKING → PARKED` 窗口 `unpark` 到达，`parkPermit == true` 会让 `afterYield` 把状态 CAS 成 `UNPARKED` 并重新提交，避免丢唤醒。
- `TIMED_PARKING` 进入 `afterYield` 时才创建 `timeoutTask = schedule(this::parkTimeoutExpired, timeout, NANOSECONDS)`；停在 `TIMED_PARKED` 后，超时任务调用 `unpark(true)`（lazy 提交），正常 `unpark` 则走同一个 `UNPARKED` 分支。`runContinuation` 恢复 `UNPARKED` 时会 `cancelTimeoutTask()` 并 `setParkPermit(false)`。
- `parkNanos` 先检查 permit/中断，`nanos > 0` 时做 timed park；若 `yield` 失败或 OOME，则 `parkOnCarrierThread(true, remainingNanos)` 用剩余纳秒在 carrier 上 `Unsafe.park`。`nanos <= 0` 直接返回，不产生挂起。
- `sleepNanos` 在 `nanos == 0` 时改为 `tryYield()`；正数则循环 `parkNanos(remainingNanos)`，并在 `finally` 里 `setParkPermit(true)`。源码注释解释了这会在下一次 park 产生一次**良性 spurious wakeup**。

`parkOnCarrierThread` 是 pin 路径的统一出口：

```java
private void parkOnCarrierThread(boolean timed, long nanos) {
    assert state() == RUNNING;
    setState(timed ? TIMED_PINNED : PINNED);
    try {
        if (!parkPermit) {
            if (!timed)
                U.park(false, 0);
            else if (nanos > 0)
                U.park(false, nanos);
        }
    } finally {
        setState(RUNNING);
    }
    setParkPermit(false);
    postPinnedEvent("LockSupport.park");      // JFR jdk.VirtualThreadPinned
}
```

### unpark

`VirtualThread.unpark(boolean lazySubmit)` 同样只做一次 permit 状态转换；只有从其他线程执行且此前没有 permit 时才推进状态：

```java
private void unpark(boolean lazySubmit) {
    if (!getAndSetParkPermit(true) && currentThread() != this) {
        int s = state();

        if ((s == PARKED || s == TIMED_PARKED) && compareAndSetState(s, UNPARKED)) {
            if (lazySubmit)
                lazySubmitRunContinuation();
            else
                submitRunContinuation();
            return;
        }

        if (s == PINNED || s == TIMED_PINNED) {
            disableSuspendAndPreempt();
            try {
                synchronized (carrierThreadAccessLock()) {
                    Thread carrier = carrierThread;
                    if (carrier != null && ((s = state()) == PINNED || s == TIMED_PINNED))
                        U.unpark(carrier);
                }
            } finally {
                enableSuspendAndPreempt();
            }
            return;
        }
    }
}
```

- 对 `PARKED`/`TIMED_PARKED`：CAS 为 `UNPARKED` 后提交 `runContinuation`；默认 FJP 调度器在 carrier 本地队列空闲时可用 `lazySubmit`，避免不必要的信号。
- 对 `PINNED`/`TIMED_PINNED`：虚拟线程还挂在 carrier 上，必须 `U.unpark(carrier)`；同时在 `carrierThreadAccessLock()`（实际是 `interruptLock`）内再次确认状态，防止与 `unmount()` 竞争。
- 其他状态（例如还没 park 的 `RUNNING` 或已经在等待列表的 `WAIT`）：只留下 `parkPermit = true`，让下一次 `park()` 立即返回，不再阻塞。

![park / yield / unpark 流程](./img/virtualthread-park-resume-sketch.svg)
<p style="text-align: center;">图 3. park / yield / unpark：一次挂起在源码里经过哪些 CAS：park 先尝试 Continuation.yield，成功由 afterYield 置 PARKED，失败才退到 parkOnCarrierThread；unpark 按 PARKED 或 PINNED 分两条路。</p>

### Thread.yield

`Thread.yield()` 在 `Thread.java` 中直接分派：

```java
public static void yield() {
    if (currentThread() instanceof VirtualThread vthread)
        vthread.tryYield();
    else
        yield0();
}
```

`tryYield()` 设 `state = YIELDING`，调用 `yieldContinuation()`；成功后进入 `afterYield()`，把状态置为 `YIELDED`，并按当前是否在 carrier 上、carrier 本地队列是否为空选择 `externalSubmitRunContinuation(ct.getPool())` 或 `submitRunContinuation()`。因此虚拟线程上的 `Thread.yield()` 不只是“提示调度器”，而是真的卸载并重新入队（默认 FJP FIFO 调度下通常排到后面）。

### interrupt

`VirtualThread.interrupt()` 同时处理记录标志、NIO/阻塞器中断、carrier 中断位与 park/unpark 状态：

```java
@Override
public void interrupt() {
    if (Thread.currentThread() != this) {
        Interruptible blocker;
        disableSuspendAndPreempt();               // 禁止当前虚拟线程在持锁期间被抢占/卸载
        try {
            synchronized (interruptLock) {
                interrupted = true;
                blocker = nioBlocker();
                if (blocker != null)
                    blocker.interrupt(this);
                Thread carrier = carrierThread;
                if (carrier != null)
                    carrier.setInterrupt();           // mounted：同步到 carrier
            }
        } finally {
            enableSuspendAndPreempt();
        }

        if (blocker != null)
            blocker.postInterrupt();

        unpark();                                 // 唤醒 park / 设置 permit

        int s = state();
        if ((s == WAIT || s == TIMED_WAIT) && compareAndSetState(s, UNBLOCKED))
            submitRunContinuation();              // 让 Object.wait 抛出中断异常
    } else {
        interrupted = true;
        carrierThread.setInterrupt();
        setParkPermit(true);
    }
}
```

几个要点：

- 中断**另一个**虚拟线程时，在 `interruptLock` 内更新 `interrupted`，通知已注册的 `nioBlocker`（例如 `InterruptibleChannel` 的阻塞点），并同步设置 carrier 的中断位；`blocker.postInterrupt()` 在释放锁之后调用，避免回调里再次进入锁。
- `unpark()` 覆盖 `LockSupport.park` 的等待；若线程在 `Object.wait` 的 `WAIT`/`TIMED_WAIT`，还要 CAS 到 `UNBLOCKED` 并重新提交，才能在下一次恢复时抛出 `InterruptedException`。
- 虚拟线程中断**自己**时直接置 `interrupted` 和 carrier 中断位；`getAndClearInterrupt()` 在虚拟线程上会同步清除 carrier 的中断状态，避免下一次 mount 时残留。

### Sleep and Join

- `Thread.sleep(long)` 最终走 `sleepNanos0`（平台线程）或 `vthread.sleepNanos(nanos)`（虚拟线程）。`sleepNanos` 在退出时把 `parkPermit` 置 true（见上），并在每次 `parkNanos` 后检查 `getAndClearInterrupt()`，被中断就抛 `InterruptedException`。
- `Thread.join(long)` 在 `this instanceof VirtualThread` 时调用 `vthread.joinNanos(nanos)`；`joinNanos` 先快速判断 `state() == TERMINATED`，然后懒创建 `CountDownLatch termination`，等待它归零。`afterDone()` 里 `termination.countDown()`，因此 **虚拟线程的 join 不依赖平台线程 `Thread.join` 的 `wait/notifyAll`**，而是基于一个惰性创建的 `CountDownLatch`；未 `start` 的 `isAlive()` 为 false，join 立即返回。

## Monitor, Object.wait, and Pinning

### Monitor Blocking and Unblocker Thread

JDK 24 的 JEP 491 让 monitor 的归属从 carrier 线程改为虚拟线程本身；JDK 25 `VirtualThread` 状态机里，monitor enter 与 `Object.wait` 都是可卸载路径：

- **monitor enter 等锁**：`RUNNING → BLOCKING`（尝试 `yieldContinuation`）→ `BLOCKED`（卸载）；锁释放时 VM 把虚拟线程加入等待解锁链表，由静态初始化启动的 `VirtualThread-unblocker` 守护线程处理。其循环核心：

```java
private static void unblockVirtualThreads() {
    while (true) {
        VirtualThread vthread = takeVirtualThreadListToUnblock();
        while (vthread != null) {
            VirtualThread nextThread = vthread.next;
            vthread.next = null;
            vthread.compareAndSetOnWaitingList(true, false);
            vthread.unblock();                   // blockPermit = true; BLOCKED → UNBLOCKED
            vthread = nextThread;
        }
    }
}

private void unblock() {
    assert !Thread.currentThread().isVirtual();
    blockPermit = true;
    if (state() == BLOCKED && compareAndSetState(BLOCKED, UNBLOCKED))
        submitRunContinuation();
}
```

  `blockPermit` 与 `parkPermit` 是两个独立许可：`unblock` 与 `afterYield` 竞争同一状态时，谁先到都不会丢唤醒，只是把结果留给对方在 `runContinuation` 恢复 `UNBLOCKED` 时消费。

- **Object.wait**：`RUNNING → WAITING → WAIT`；`notify/notifyAll` 只把 `WAIT` CAS 成 `BLOCKED`，虚拟线程还需要重新拿到 monitor 才能继续，所以不会直接进入 `RUNNING`；`interrupt()` 则把 `WAIT`/`TIMED_WAIT` CAS 成 `UNBLOCKED` 并提交。定时 `wait` 的 `timeoutTask` 用 `timedWaitSeqNo` 防止上一轮超时误唤醒下一轮 `wait`；`waitTimeoutExpired(seqNo)` 只在序号匹配且状态为 `TIMED_WAIT` 时转为 `UNBLOCKED`。

### Pinning Reasons and JFR

`jdk.internal.vm.Continuation.Pinned` 枚举有四个值：

```java
public enum Pinned {
    /** Native frame on stack */ NATIVE,
    /** Monitor held */          MONITOR,
    /** In critical section */   CRITICAL_SECTION,
    /** Exception (OOME/SOE) */  EXCEPTION
}
```

- `PreemptStatus` 中，`CRITICAL_SECTION`、`NATIVE`、`MONITOR` 对应 `TRANSIENT_FAIL_PINNED_*`；`EXCEPTION` 用于 `OOME`/`SOE` 等栈无法冻结的异常情况。
- `VThreadContinuation` 覆写 `onPinned` 为空实现：`Continuation.yield` 因 pinning 失败时不会抛出 `IllegalStateException`，而是返回 false，由 `park()` 转入 `parkOnCarrierThread` 的 `PINNED` 路径；`parkOnCarrierThread` 最后调用 native `postPinnedEvent("LockSupport.park")` 触发 JFR `jdk.VirtualThreadPinned` 事件。
- **`MONITOR` 不再是虚拟线程 `synchronized` 阻塞的长期 pin 来源**：JDK 24 JEP 491 后虚拟线程在 monitor enter / `Object.wait` 中走上面的 `BLOCKING`/`WAIT` 卸载状态；JDK 21～23 才需要为了避免 pinning 把 `synchronized` 全部换成 `ReentrantLock`。JDK 25 的实践原则是：按语义选锁（超时/可中断/公平/多 `Condition` 才需要 `ReentrantLock`），不要再为规避 pinning 而机械替换。
- 仍然长期存在的是 **`NATIVE` 帧**：JNI 调用、Foreign Function & Memory API 的 downcall/upcall、其他无法在帧内保存 continuation 的 native 边界的代码；出现 pinning 时 carrier 被占住，吞吐下降但不报错。处理方式是把这类调用移到**独立的平台线程池**（与虚拟线程调度器隔离），或用 FFM/绑定层减少长耗时 native 帧。
- `CRITICAL_SECTION` 是短暂的：源码在 `submitRunContinuation` 调用 `scheduler.execute` 前后、`interrupt()`/`getAndClearInterrupt()` 持 `interruptLock`、`blockedOn` 注册 blocker 以及 `unpark` 访问 `carrierThread` 时使用 `Continuation.pin()`/`disableSuspendAndPreempt()`，防止在这些极短窗口内被卸载造成状态竞争。它们不是让你长期占住 carrier 的业务临界区。
- JDK 21～23 的 `-Djdk.tracePinnedThreads` 诊断开关在 JDK 25 源码中已不存在；pin 诊断使用 JFR `jdk.VirtualThreadPinned` 事件（例如 `jcmd JFR.start duration=200s filename=recording.jfr` 后 `jfr print --events jdk.VirtualThreadPinned recording.jfr`）。

### Scheduler Compensation and Carrier Pool

虚拟线程调度器是 `ForkJoinPool` 的特化实例，`createDefaultScheduler()` 的源码如下：

```java
private static ForkJoinPool createDefaultScheduler() {
    ForkJoinWorkerThreadFactory factory = pool -> new CarrierThread(pool);
    int parallelism, maxPoolSize, minRunnable;
    String pv = System.getProperty("jdk.virtualThreadScheduler.parallelism");
    String mv = System.getProperty("jdk.virtualThreadScheduler.maxPoolSize");
    String rv = System.getProperty("jdk.virtualThreadScheduler.minRunnable");
    if (pv != null) parallelism = Integer.parseInt(pv);
    else parallelism = Runtime.getRuntime().availableProcessors();

    if (mv != null) {
        maxPoolSize = Integer.parseInt(mv);
        parallelism = Integer.min(parallelism, maxPoolSize);
    } else {
        maxPoolSize = Integer.max(parallelism, 256);
    }

    if (rv != null) minRunnable = Integer.parseInt(rv);
    else minRunnable = Integer.max(parallelism / 2, 1);

    Thread.UncaughtExceptionHandler handler = (t, e) -> { };
    boolean asyncMode = true; // FIFO
    return new ForkJoinPool(parallelism, factory, handler, asyncMode,
                 0, maxPoolSize, minRunnable, pool -> true, 30, SECONDS);
}
```

| 参数 | 系统属性 | 默认值 | 含义 |
| --- | --- | --- | --- |
| 并行度 | `jdk.virtualThreadScheduler.parallelism` | `Runtime.availableProcessors()` | 正常同时执行 `runContinuation` 的 carrier 数；若显式设了 `maxPoolSize`，源码会把它压到 `min(parallelism, maxPoolSize)` |
| 载体上限 | `jdk.virtualThreadScheduler.maxPoolSize` | `max(parallelism, 256)` | FJP 扩容补偿的上限；**不是同时被调度的虚拟线程数上限** |
| 最少可运行 | `jdk.virtualThreadScheduler.minRunnable` | `max(parallelism / 2, 1)` | 触发补偿的阈值：FJP 保证尽量有这么多 runnable worker；虚拟线程阻塞补偿以它为基准 |
| 其它 | 无 | `asyncMode=true`（FIFO）、`keepAlive=30s`、`saturate=pool -> true` | FIFO 队列、空闲 30 秒收缩、到 `maxTotal` 时不再抛 `RejectedExecutionException` |

`CarrierThread` 是 `ForkJoinWorkerThread` 的子类（`jdk.internal.misc.CarrierThread`），与普通 FJP worker 的差别包括：

- 构造器使用独立的 `CarrierThreads` 线程组、系统类加载器作为 context class loader，并把 `inheritableThreadLocals` 置空；它不继承普通线程组和上下文类加载器。
- 覆写 `setContextClassLoader` 直接抛 `SecurityException`；`setUncaughtExceptionHandler` 为空实现（虚拟线程的异常由 `VirtualThread.run` 捕获后 `dispatchUncaughtException` 处理，不交给 carrier）。
- 维护 `compensating` 状态，提供 `beginBlocking()`/`endBlocking()`：当 VM 进入可能阻塞的同步区时，通过 `ForkJoinPool` 的 `beginCompensatedBlock` 预留补偿名额；`afterYield()` 开头调用 `ct.endBlocking()` 归还，避免一个刚挂起的 carrier 仍被计为阻塞补偿。

**关于“pinning 导致调度器饿死”的准确说法**：

- 正常虚拟线程阻塞（`park`、`wait`、monitor 等）会卸载，carrier 被释放，FJP 不需要为它扩容；虚拟线程数量可以远大于 carrier 数。
- 只有 **carrier 本身被 pin 住**（`NATIVE` 帧、`parkOnCarrierThread` 的 `PINNED`/`TIMED_PINNED`、短暂的 `CRITICAL_SECTION`）或者阻塞在不受支持的同步原语里，carrier 才无法服务其他虚拟线程。FJP 根据 `minRunnable` 在 `maxPoolSize` 内创建/唤醒补偿 carrier；达到 `maxPoolSize` 后 `saturate` 返回 true，不会抛 `RejectedExecutionException`，但若所有 carrier 都卡住，新的虚拟线程只能等待。因此 `maxPoolSize` 是保护带，不是“可以随便 pin 的配额”。

## Executors and Resource Bounding

### ThreadPerTaskExecutor Is Not a Pool

`Executors.newVirtualThreadPerTaskExecutor()` 的实现非常简单：

```java
public static ExecutorService newVirtualThreadPerTaskExecutor() {
    ThreadFactory factory = Thread.ofVirtual().factory();
    return newThreadPerTaskExecutor(factory);
}
public static ExecutorService newThreadPerTaskExecutor(ThreadFactory threadFactory) {
    return ThreadPerTaskExecutor.create(threadFactory);
}
```

`ThreadPerTaskExecutor` 不是线程池：它**没有工作队列，也不复用线程**，而是每个任务新建一个线程并立即 `start`：

```java
class ThreadPerTaskExecutor extends ThreadContainer implements ExecutorService {
    private final ThreadFactory factory;
    private final Set<Thread> threads = ConcurrentHashMap.newKeySet();
    private final CountDownLatch terminationSignal = new CountDownLatch(1);
    private volatile int state; // RUNNING -> SHUTDOWN -> TERMINATED

    private Thread start(Runnable task) {
        Objects.requireNonNull(task);
        ensureNotShutdown();
        Thread thread = newThread(new TaskRunner(this, task)); // factory.newThread
        start(thread);                                         // threads.add(thread) 后 JLA.start(thread, this)
        return thread;
    }
    public void execute(Runnable task) { start(task); }
    public <T> Future<T> submit(Callable<T> task) {
        Objects.requireNonNull(task);
        ensureNotShutdown();
        var future = new ThreadBoundFuture<>(this, task);
        start(future.thread());
        return future;
    }
}
```

- `TaskRunner.run()` 在 `finally` 中调用 `executor.taskComplete(Thread.currentThread())`，从 `ConcurrentHashMap` 集合移除线程；`state == SHUTDOWN` 且集合空时 CAS 到 `TERMINATED` 并 `terminationSignal.countDown()`。
- `submit(Callable)` 返回 `ThreadBoundFuture`（`FutureTask` 子类），它同时是 `Runnable`；`Future.cancel(true)` 会 `interrupt` 绑定的虚拟线程，这是 `newVirtualThreadPerTaskExecutor` 的核心取消语义。
- `shutdown()`：置 `SHUTDOWN`，不再接受新任务，但不打断正在运行的虚拟线程；`shutdownNow()`：置 `SHUTDOWN` 并 `interrupt()` 所有已登记线程，返回空列表（没有待执行任务可返回）。
- `close()`（`ExecutorService` 的 `AutoCloseable` 语义）：`awaitTermination()`——调用 `shutdown()` 后等待所有线程结束；若等待被中断，则改为中断所有线程并在返回前恢复中断位。
- `ThreadPerTaskExecutor` 内部集合 `threads` 只用于生命周期/关闭中断，不是调度结构；任务创建后直接由 FJP 调度。

### ThreadLocal and ScopedValue

- **`ThreadLocal`**：虚拟线程支持 `ThreadLocal`，但每个虚拟线程对象都持有一份 `ThreadLocalMap`；百万级虚拟线程各自放可变状态会放大内存与清理成本。`Thread` 构造器在 `characteristics & NO_INHERIT_THREAD_LOCALS == 0` 时，从当前线程的 `inheritableThreadLocals` 复制继承值；`Thread.Builder.OfVirtual.inheritInheritableThreadLocals(false)` 会设置 `NO_INHERIT_THREAD_LOCALS` 位，使新虚拟线程不复制父线程的 `InheritableThreadLocal`。虚拟线程终止时 `afterDone()` 调用 `clearReferences()` 清理引用。
- **`ScopedValue`**（JDK 25 正式）：绑定后不可变、生命周期随作用域有界；`VirtualThread.start(ThreadContainer)` 中调用 `inheritScopedValueBindings(container)`，`run()` 中先取出 `Thread.scopedValueBindings()`，再 `runWith(bindings, task)`。`StructuredTaskScope` 的 fork 也通过 `ThreadContainer` 传播只读绑定。请求上下文（用户身份、trace id、租户）应优先用 `ScopedValue`，避免在百万虚拟线程上每线程复制可变 map。

### Bounding Downstream Resources

虚拟线程的廉价只针对线程本身；数据库连接、HTTP 连接池、文件描述符、远程 API 配额仍然是有限的。过去平台线程池大小顺带充当“并发上限”，换成虚拟线程后这个天然限流消失，必须显式表达资源容量：

```java
private static final Semaphore DB_CONNECTIONS = new Semaphore(20);

void handleQuery() throws InterruptedException {
    DB_CONNECTIONS.acquire();
    try {
        queryDatabase();
    } finally {
        DB_CONNECTIONS.release();
    }
}
```

- `Semaphore` 的许可数等于受限资源的真实容量（如连接池大小），而不是历史平台线程池的线程数。
- CPU 密集型任务继续留在有界平台线程池或专门的固定并行度执行器；虚拟线程不会增加 CPU 算力，把 CPU 密集任务放进虚拟线程只会争抢 carrier。
- 更多上下文传播与取消传播见 [ScopedValue](/docs/CS/Java/JDK/Concurrency/ScopedValues.md) 与 [StructuredTaskScope](/docs/CS/Java/JDK/Concurrency/StructuredTaskScope.md)。

![调度器与执行器](./img/virtualthread-scheduler-executor-sketch.svg)
<p style="text-align: center;">图 4. 调度器与执行器：默认 ForkJoinPool 参数，以及 ThreadPerTaskExecutor 的真实职责：默认调度器负责载体调度，执行器只负责每任务创建/登记/关闭虚拟线程。</p>

### Thread.start and runContinuation Submission Path

```java
// VirtualThread.start(ThreadContainer)（主干）
void start(ThreadContainer container) {
    if (!compareAndSetState(NEW, STARTED))
        throw new IllegalThreadStateException("Already started");

    setThreadContainer(container);
    boolean addedToContainer = false, started = false;
    try {
        container.add(this);                         // 容器关闭/不可用会抛 IllegalStateException
        addedToContainer = true;
        inheritScopedValueBindings(container);
        externalSubmitRunContinuationOrThrow();
        started = true;
    } finally {
        if (!started)
            afterDone(addedToContainer);             // 置 TERMINATED，必要时 remove + countDown
    }
}
```

`externalSubmitRunContinuationOrThrow()` 的逻辑：

```java
private void externalSubmitRunContinuationOrThrow() {
    if (scheduler == DEFAULT_SCHEDULER && currentCarrierThread() instanceof CarrierThread ct) {
        ct.getPool().externalSubmit(ForkJoinTask.adapt(runContinuation));
    } else {
        submitRunContinuation(scheduler, false);
    }
}
```

- 如果调用 `start()` 的线程正跑在默认调度器的 carrier 上，直接走 `ForkJoinPool.externalSubmit`，把 `runContinuation` 放入共享外部提交队列，而不是当前 carrier 的本地队列；新虚拟线程不抢占调用者所在 carrier 的本地执行顺序。
- 否则（外部线程、自定义 scheduler、或 VM 不支持 continuation 的 BoundVirtualThread）走 `submitRunContinuation`。`submitRunContinuation` 在提交时如果当前也是虚拟线程，会先 `Continuation.pin()` 再 `scheduler.execute(runContinuation)`，`finally` 里 `unpin()`；注释解释这是为了防止提交过程中被卸载，也避免自定义 scheduler 下 carrier 与虚拟线程因锁相互等待。`RejectedExecutionException` 会记录 `VirtualThreadSubmitFailedEvent`（若 JFR 开启）后上抛；`OutOfMemoryError` 在允许重试时以 100ms 间隔重试。

### Builder, API, and Compatibility Semantics

创建虚拟线程的三层 API：

```java
// 1. 直接启动
Thread t = Thread.ofVirtual().start(runnable);

// 2. 每任务一个虚拟线程的执行器
ExecutorService executor = Executors.newVirtualThreadPerTaskExecutor();

// 3. Builder：命名、异常处理器、选择是否继承 InheritableThreadLocal
Thread t = Thread.ofVirtual()
                 .name("worker-", 0)
                 .inheritInheritableThreadLocals(false)
                 .uncaughtExceptionHandler((thread, exc) -> log(exc))
                 .unstarted(() -> { /* task */ });
t.start();
```

且 `Thread.startVirtualThread(Runnable)` 等价于 `Thread.ofVirtual().start(task)`；`Thread.ofPlatform()` 是平台线程的对应入口。`Thread.Builder` 是 sealed interface，`OfVirtual` 的 `VirtualThreadBuilder` 支持 `name(String)`、`name(String prefix, long start)`、`inheritInheritableThreadLocals(boolean)`、`uncaughtExceptionHandler(...)`、`unstarted(Runnable)`、`start(Runnable)`、`factory()`；`factory()` 返回线程安全的 `VirtualThreadFactory`。

需要留意的 `Thread` 语义差异与源码行为：

- **`setPriority(int)`**：只校验 `MIN_PRIORITY..MAX_PRIORITY`，`if (!isVirtual())` 才真正设置；虚拟线程上是静默无操作，`getPriority()` 永远返回 `NORM_PRIORITY`。
- **`setDaemon(boolean on)`**：虚拟线程传 `false` 会抛 `IllegalArgumentException("'false' not legal for virtual threads")`；`isDaemon()` 恒为 `true`，虚拟线程不阻止 JVM 退出。
- **线程组**：虚拟线程默认在 `Thread.virtualThreadGroup()`（`VirtualThreads` 组）中；它不属于调用者所在用户线程组，`getThreadGroup()` 对虚拟线程返回虚拟线程组。
- **`toString()`**：mounted 时显示 `VirtualThread[#id,name]/runnable@CarrierThreadName`；unmounted 时显示 `VirtualThread[#id,name]/parked` 等状态；`hashCode()` 是 `threadId()` 截断，`equals` 为引用相等。
- **`threadId()`**：沿着 `Thread` 的全局 ID 生成器分配，虚拟线程也有稳定且唯一的 thread id；不要把它当作平台线程身份。
- **`start()` 只能一次**：`NEW → STARTED` CAS 失败抛 `IllegalThreadStateException`；虚拟线程的 `run()` 被重写为空操作（`public void run() { // do nothing }`），任务由 continuation 包装执行，直接调用 `run()` 不会执行任务。
- **默认线程名**：`Thread.ofVirtual().factory()` 不设置名字时，`VirtualThread` 构造器允许 `name == null` 并把它存为 `""`，dump 中建议用 `name(String prefix, long start)` 显式命名，便于排查海量虚拟线程。

## LTS Differences

| LTS | 虚拟线程（Loom）状态与源码差异 |
| --- | --- |
| 8 | 没有虚拟线程；并发模型是平台线程（`Thread` 一对一 OS 线程）+ 线程池 |
| 11 | 没有虚拟线程；Loom 仍是 OpenJDK 孵化项目，未进入 JDK |
| 17 | 没有虚拟线程；本 LTS 提供密封类/Record 等语言基础，Loom 仍未进 JDK |
| 21 | JEP 444 转正：`Thread.ofVirtual()` / `ofPlatform()` / `startVirtualThread` / `isVirtual`、`Executors.newVirtualThreadPerTaskExecutor()` / `newThreadPerTaskExecutor(ThreadFactory)`、`Thread.Builder`；21～23 在 `synchronized` 内阻塞会 pin carrier，`-Djdk.tracePinnedThreads` 可打印 pin 栈；默认调度器参数：parallelism=`availableProcessors()`、maxPoolSize=`max(parallelism,256)`、minRunnable=`max(parallelism/2,1)`、FIFO、keepAlive=30s |
| 25 | 24 JEP 491：monitor 归属改为虚拟线程，`synchronized` / `Object.wait()` 阻塞走 `BLOCKING`/`WAIT` 卸载状态，不再因 monitor 持有 pin 住 carrier；25 源码状态常量共 20 个（包含 `YIELDING`/`YIELDED`、`BLOCKING`/`BLOCKED`/`UNBLOCKED`、`WAITING`/`WAIT` 及 timed 变体）；`-Djdk.tracePinnedThreads` 被删除，pin 诊断使用 JFR `jdk.VirtualThreadPinned`；默认调度器仍由 `createDefaultScheduler()` 创建，`maxPoolSize` 默认改为 `max(parallelism,256)`，且 25 起 FJP 实现 `ScheduledExecutorService` 后 timed park 可直接用 `FJP.schedule`；25 `ScopedValue` 转正（JEP 506），`VirtualThread.start` 通过 `inheritScopedValueBindings` 传播绑定；VM 不支持 continuation 时 `ThreadBuilders.newVirtualThread` 回退到 `BoundVirtualThread`（平台线程承载） |

升级要点：8 / 11 / 17 升到 21 时没有虚拟线程 API 可迁移，只能在 21+ 上新建路径；21 升 25 时原先为规避 pinning 改写的 `ReentrantLock` 代码可以按语义评估回退到 `synchronized`，但把 JNI / FFM 调用放到专用平台线程池的建议仍然有效（`NATIVE` 帧 pinning 未变）。容器环境注意 `Runtime.availableProcessors()` 受 CPU 视图/配额影响，`jdk.virtualThreadScheduler.parallelism` 与 `maxPoolSize` 应按实际容器限额评估。

## Summary

- **对象结构**：`VirtualThread extends BaseVirtualThread extends Thread`；每个虚拟线程持有 `Continuation cont`（`VThreadContinuation`）、`Runnable runContinuation` 和 `scheduler`，状态在 `volatile int state`，栈在 `Continuation` 的 `StackChunk` 链上；`mount()`/`unmount()` 切换 `Thread.currentThread()` 与 carrier。
- **默认调度器**：`ForkJoinPool` + `CarrierThread` 工厂；默认 `parallelism=availableProcessors()`、`maxPoolSize=max(parallelism,256)`、`minRunnable=max(parallelism/2,1)`、FIFO、30 秒 keepAlive、`saturate=pool -> true`；`maxPoolSize` 是 pinning/补偿保护上限，不是虚拟线程数量或并发上限。
- **状态机**：`RUNNING` 之外的每组状态都对应一种卸载原因；park（`PARKING/PARKED/PINNED`）、yield（`YIELDING/YIELDED`）、monitor（`BLOCKING/BLOCKED/UNBLOCKED`）、wait（`WAITING/WAIT` 及 timed 变体）；`SUSPENDED` 只是 `getStackTrace` 临时叠加的位。
- **park/unpark**：`park()` 先消费 permit/检查中断，再 `Continuation.yield`；成功由 `afterYield` 置 `PARKED`（timed 则 `TIMED_PARKED` + `timeoutTask`），失败则 `parkOnCarrierThread` → `PINNED` 并用 `Unsafe.park` 占住 carrier；`unpark` 根据 `PARKED` 或 `PINNED` 分别 CAS `UNPARKED`+提交或 `U.unpark(carrier)`。
- **pinning**：JEP 491 后 `synchronized` 阻塞不再 pin carrier；长期 pin 来源是 `NATIVE` 帧；短暂 pin 来自 `Continuation.pin()` 的 `CRITICAL_SECTION`；JDK 25 用 JFR `jdk.VirtualThreadPinned` 诊断。
- **执行器**：`Executors.newVirtualThreadPerTaskExecutor()` 返回 `ThreadPerTaskExecutor`——每个任务新建并登记一个虚拟线程，没有线程池队列；`ThreadBoundFuture.cancel(true)` 绑定中断语义，`shutdown`/`shutdownNow`/`close` 管理生命周期；下游资源必须用 `Semaphore`/有界池显式限流。

## Pitfalls Checklist

- **不要把虚拟线程当作 CPU 加速器**：虚拟线程只降低“等待”的资源成本，不增加核数；纯 CPU 计算应使用固定并行度的平台线程池或有界 FJP，否则大量虚拟线程争抢少量 carrier 只会增加上下文切换。
- **不要把下游资源容量寄托在线程数上**：`newVirtualThreadPerTaskExecutor()` 是无界的，每任务一个虚拟线程；数据库连接、HTTP 连接池、配额需要 `Semaphore` 或连接池自身的并发上限来限制，并设置合理超时。
- **不要假设 `synchronized` 还会 pin**：JDK 24+（含 25）monitor 归属虚拟线程，`synchronized` / `Object.wait()` 走卸载状态；按语义选锁，保留 `ReentrantLock` 仅因为需要超时/可中断/公平/多 `Condition` 等能力。JNI、FFM downcall 等 `NATIVE` 帧仍会 pin 住 carrier，应隔离到专用平台线程池或限制调用时长。
- **`maxPoolSize` 不是并发上限**：默认 `max(parallelism, 256)` 只控制 carrier 补偿上限；把 `maxPoolSize` 设置得很小不会限制虚拟线程数量，反而可能在 carrier 阻塞时更早耗尽可用 carrier；`parallelism` 还受显式 `maxPoolSize` 回压。
- **`park` 要循环检查条件**：`LockSupport.park` 存在许可竞争窗口，`Thread.sleep` 的 `finally setParkPermit(true)` 还会制造一次良性 spurious wakeup；等待条件必须写成 `while (!condition) LockSupport.park();`，不能把一次 `park()` 返回视为“条件一定满足”。
- **`Thread.sleep(0)` 在虚拟线程上是 yield**：`sleepNanos` 在 `nanos == 0` 时调用 `tryYield()`；需要真正让出 CPU 可用 `Thread.yield()`，需要等待请给正数时长。
- **`join` 可中断，`get`/Future 语义区分**：`Thread.join` 在虚拟线程上基于懒创建的 `CountDownLatch`；`join(0)` 无限等待，`join(n)` 超时返回不抛异常；被中断会抛 `InterruptedException`。`ThreadPerTaskExecutor.submit` 返回的 `Future.get()` 会把任务异常包成 `ExecutionException`，而 `cancel(true)` 会中断虚拟线程。
- **不要在 carrier 上保存业务状态**：`CarrierThread` 的 `contextClassLoader` 固定为系统类加载器、不会继承用户线程组，且虚拟线程可能在任意 carrier 上恢复；把状态放在 `ThreadLocal` 中的虚拟线程本身可以，但不要依赖某个具体 carrier 的 `ThreadLocal`，也不要在百万虚拟线程上复制大对象。
- **`ThreadLocal` 的继承与清理**：`Thread.ofVirtual()` 默认构造的 `VirtualThread` 会复制父线程的 `InheritableThreadLocal`（`characteristics` 为 0）；不需要继承时用 `inheritInheritableThreadLocals(false)` 设置 `NO_INHERIT_THREAD_LOCALS`。虚拟线程终止时 `clearReferences()` 才清理，长生命周期且频繁创建的虚拟线程应优先 `ScopedValue` 或显式清理。
- **管理 `ThreadPerTaskExecutor` 的关闭语义**：`shutdown()` 不中断运行中的任务，`shutdownNow()` 才中断并返回空列表，`close()` 会等待所有任务完成；在 try-with-resources 中如果任务长时间阻塞，`close()` 可能阻塞调用者，必要时在外部先做超时/中断管理。
- **诊断使用 JFR 而非旧开关**：`-Djdk.tracePinnedThreads` 在 JDK 25 已移除；需要识别 pinning 时开启 JFR `jdk.VirtualThreadPinned` 事件，并结合 `VirtualThread.toString()` / `Thread.dumpStack` 观察 carrier 占用来源。

## Links

- [ForkJoinPool](/docs/CS/Java/JDK/Concurrency/ForkJoinPool.md) — 默认 carrier 调度器与 `lazySubmit` / `externalSubmit`
- [StructuredTaskScope](/docs/CS/Java/JDK/Concurrency/StructuredTaskScope.md) — 与之配套的结构化并发
- [ScopedValue](/docs/CS/Java/JDK/Concurrency/ScopedValues.md) — 海量虚拟线程下传递只读上下文
- [Java Thread](/docs/CS/Java/JDK/Concurrency/Thread.md) — 平台线程的完整机制
- [Loom](/docs/CS/Java/JDK/Loom.md) — 项目层总览与机制分层
- [Continuation](/docs/CS/Java/JDK/JVM/Continuation.md) — 虚拟线程底下的续延：freeze / thaw 与抢占
- [StackChunk](/docs/CS/Java/JDK/JVM/StackChunk.md) — 暂停的帧住在哪：堆上栈段与 GC 协议
- [语言运行时与内核任务](/docs/CS/OS/Linux/proc/runtime.md) — M:N 模型与 carrier、栈、切换成本对照

## References

1. [JEP 444: Virtual Threads](https://openjdk.org/jeps/444)
2. [JEP 491: Synchronize Virtual Threads without Pinning](https://openjdk.org/jeps/491)
3. [JEP 506: Scoped Values](https://openjdk.org/jeps/506)
4. [Thread (Java 25 API)](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Thread.html)
5. [JDK 25 VirtualThread.java 源码（jdk-25.0.5-ga）](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/java.base/share/classes/java/lang/VirtualThread.java)
6. [JDK 25 ThreadPerTaskExecutor.java 源码（jdk-25.0.5-ga）](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/java.base/share/classes/java/util/concurrent/ThreadPerTaskExecutor.java)
7. [JDK 25 Continuation.java 源码（jdk-25.0.5-ga）](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/java.base/share/classes/jdk/internal/vm/Continuation.java)
