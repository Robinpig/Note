## Introduction

`ForkJoinPool` 是 `ForkJoinTask` 的执行容器，核心特征不是“线程池 + 任务队列”，而是**工作窃取（work-stealing）**：每个工作线程有自己的双端队列，自己产生的子任务从一端压入、从同一端弹出；空闲线程从其他队列的另一端“偷”任务。这样递归分治任务（`RecursiveTask`、`RecursiveAction`）在本地以近似深度优先的方式展开，任务之间的依赖链尽量留在同一个线程的栈上；需要并行时，其他线程再从队列尾部接手。

它与 `ThreadPoolExecutor` 的差异主要有四点：

- **队列按线程分散，而不是所有线程争抢一个全局队列。** 池只维护一个 `WorkQueue[]` 注册表，工作线程和外部提交者各自持有或共享队列，绝大多数调度决策发生在队列内部，没有中心锁。
- **调用 `join()` 的线程不会立即睡眠。** 它先尝试把自己队列里的目标任务取出来执行，再扫描“谁偷走了我的任务”，帮对方把任务跑完；仍然无法推进时才通过 `ctl` 补偿或阻塞。
- **任务粒度与阻塞模型不同。** `ForkJoinTask` 适合纯计算、可递归拆分的任务；阻塞 I/O 或外部锁要么避免，要么通过 `ManagedBlocker` 显式告知池需要补偿线程。
- **JDK 25 起还实现了 `ScheduledExecutorService`。** 延迟任务由内部 `DelayScheduler` 线程转到普通提交队列，定时 API 不再是 `ForkJoinPool` 之外的独立组件。

本文以 JDK 25（`jdk-25.0.5-ga`，源码文件 `java.base/share/classes/java/util/concurrent/ForkJoinPool.java` 与 `ForkJoinTask.java`）为唯一基线，按“整体结构 → 队列→控制字段 → 提交 → 偷取与帮助 → 等待与补偿”的顺序展开。先看整体结构，后面每个方法都能在这个图里找到位置。

![ForkJoinPool 的整体结构](./img/forkjoinpool-architecture-sketch.svg)
<p style="text-align: center;">图 1. ForkJoinPool 的整体结构：一个队列数组，两类队列：先看偶数槽和奇数槽的分工，再看 ctl 与 WorkQueue 如何协作。</p>

从调用者视角看，常用入口可以按“在哪里调用”与“要不要结果”划分为下表。这张表来自类注释，也是区分 `fork()`、`execute()`、`invoke()` 与 `submit()` 的最短路径。

| 目标 | 来自非 fork/join 客户端 | 在 fork/join 计算内部 |
| --- | --- | --- |
| 安排异步执行 | `execute(ForkJoinTask)` | `ForkJoinTask.fork()` |
| 等待并获取结果 | `invoke(ForkJoinTask)` | `ForkJoinTask.invoke()` |
| 安排执行并获取 Future | `submit(ForkJoinTask)` | `ForkJoinTask.fork()`（`ForkJoinTask` 本身即 `Future`） |

## Architecture

### End-to-End Task Lifecycle

先记住下面这条路径，它对应源码里的主要方法：

1. **提交**：外部线程调用 `execute`/`submit`/`invoke`，经 `poolSubmit` 选择一个 `WorkQueue`（在池外时通常是偶数下标的共享提交队列），调用 `WorkQueue.push` 写入任务，并视情况触发 `signalWork`。
2. **唤醒或创建 worker**：`signalWork` 通过 `ctl` 唤醒等待栈里的空闲线程，或在总数不足时 `createWorker`。新线程从 `ForkJoinWorkerThread.run` 进入 `pool.registerWorker`，再进入 `runWorker` 的主循环。
3. **执行本地任务**：worker 在 `runWorker` 中先从自己的队列按模式取任务（默认 LIFO，`asyncMode` 为 FIFO），执行 `topLevelExec`，任务体 `compute()` 可以 `fork()` 子任务到本地队列。
4. **偷取**：本地队列没有任务时，worker 以伪随机起点扫描 `queues[]`，对其他队列调用 `poll()`，从 `base` 端 CAS 取走任务；成功后把被窃队列的下标记在 `WorkQueue.source` 中。
5. **帮助与阻塞**：当某个 worker 在 `join()` 中等待子任务时，先尝试本地执行、再沿 `source` 窃取链找回自己的后代任务；耗尽帮助手段后调用 `tryCompensate`，并把等待节点挂到 `ForkJoinTask.aux` 上 `LockSupport.park`。
6. **完成与回收**：任务完成时 `setDone`/`trySetThrown` 唤醒等待者；worker 找不到工作时 `deactivate` 入 `ctl` 栈，`awaitWork` 超时后由 `tryTrim` 收缩池子。

这条路径的三个关键数据结构分别是 `WorkQueue[] queues`（任务在哪里）、`ctl`（谁在运行/等待）和 `ForkJoinTask.status`（任务是否完成）。源码把它们列为：

```java
// ForkJoinPool.java
WorkQueue[] queues;                  // main registry
volatile long runState;              // versioned, lockable
final long keepAlive;                // milliseconds before dropping if idle
final long config;                   // static configuration bits
volatile long stealCount;            // collects worker nsteals

@jdk.internal.vm.annotation.Contended("fjpctl") // segregate
volatile long ctl;                   // main pool control
@jdk.internal.vm.annotation.Contended("fjpctl") // colocate
int parallelism;                     // target number of workers
```

这里有两个容易忽略的设计点：

- `ctl` 和 `parallelism` 被 `@Contended("fjpctl")` 放在同一个隔离区。注释直说性能对内存布局极其敏感：字段伪共享、`WorkQueue.array` 的放置都会显著影响吞吐；worker `WorkQueue` 内部还把 `top`、`phase`、`stackPred`、`source` 等分别 `@Contended("w")`，把 owner 频繁写的字段与窃取者经常读的字段隔开。
- `queues` 中的槽位不是通过 `ctl` 持有强引用的对象，而是记录**下标**。等待、唤醒、补偿都只传递 `poolIndex`，实际队列再从 `queues` 取出。这样即使某个 worker 异常退出并被替换，旧下标最多产生一次多余的查找，不会把已经应该回收的 `WorkQueue` 永久钉在 `ctl` 里。

### Queues Array: Odd Slots and Even Slots

`queues` 是两个类型的队列共用的注册表，长度始终是 2 的幂。源码注释把规则说得很清楚：

- **奇数下标**：`owner != null`，属于某个 `ForkJoinWorkerThread` 的本地工作队列，只能由 owner push/pop，但其他 worker 可以 `poll` 偷取。
- **偶数下标**：`owner == null`，是共享的**提交队列**，供外部线程提交任务；push/pop 前需要先通过 `phase` 中的锁位抢占，锁冲突时提交者会换一个 `ThreadLocalRandom` probe 位置，而不是阻塞在锁上。
- 初始容量：worker 队列为 `INITIAL_QUEUE_CAPACITY = 1 << 6`（64），外部队列为 `INITIAL_EXTERNAL_QUEUE_CAPACITY = 1 << 9`（512）；外部队列更大，因为提交者更容易遇到伪共享和扩容。
- 注册新 worker 时，`registerWorker` 从 `ThreadLocalRandom` 的 probe 派生一个奇数下标，线性探测找空槽；数组扩容时，奇数下标的 worker 原样按位置搬过去，偶数下标的共享队列则根据 `queue.phase` 里保存的 id 重新定位。

一个常见的误解是“每个提交线程固定绑定一个外部队列”。在 JDK 25 中，`submissionQueue` 是尝试性的：先按当前 probe 找已有队列，如果拿不到 `phase` 锁或槽位竞争失败，就 `advanceProbe` 换位置；只有在找不到合适位置时才创建新的共享队列。`externalQueue(pool)` 也只按 probe 查一次，用于 `awaitDone` 里“外部线程帮助自己的提交队列”这条快路径。

### Worker Loop: Scan, Execute, Park

`ForkJoinWorkerThread.run` 只做几件事：`registerWorker` → `runWorker` → 异常时记录 → `onTermination` → `deregisterWorker`。调度核心在 `ForkJoinPool.runWorker`：

```java
// ForkJoinPool.java（runWorker 主循环，省略部分竞态细节注释）
final void runWorker(WorkQueue w) {
    if (w != null) {
        int phase = w.phase, r = w.stackPred;     // seed from registerWorker
        int fifo = w.config & FIFO, nsteals = 0, src = -1;
        for (;;) {
            WorkQueue[] qs;
            r ^= r << 13; r ^= r >>> 17; r ^= r << 5; // xorshift
            if ((runState & STOP) != 0L || (qs = queues) == null)
                break;
            int n = qs.length, i = r, step = (r >>> 16) | 1;
            boolean rescan = false;
            scan: for (int l = n; l > 0; --l, i += step) {  // scan queues
                int j, cap; WorkQueue q; ForkJoinTask<?>[] a;
                if ((q = qs[j = i & (n - 1)]) != null &&
                    (a = q.array) != null && (cap = a.length) > 0) {
                    for (int m = cap - 1, pb = -1, b = q.base;;) {
                        ForkJoinTask<?> t; long k;
                        t = (ForkJoinTask<?>)U.getReferenceAcquire(
                            a, k = slotOffset(m & b));
                        if (b != (b = q.base) || t == null ||
                            !U.compareAndSetReference(a, k, t, null)) {
                            // 处理空槽、下标滞后与重试；必要时重排扫描
                        }
                        else {
                            boolean propagate;
                            int nb = q.base = b + 1, prevSrc = src;
                            w.nsteals = ++nsteals;
                            w.source = src = j;       // volatile
                            rescan = true;
                            int nh = t.noUserHelp();
                            if (propagate =
                                (prevSrc != src || nh != 0) && a[nb & m] != null)
                                signalWork();
                            w.topLevelExec(t, fifo);
                            if ((b = q.base) != nb && !propagate)
                                break scan;          // reduce interference
                        }
                    }
                }
            }
            if (!rescan) {
                if (((phase = deactivate(w, phase)) & IDLE) != 0)
                    break;
                src = -1;                            // re-enable propagation
            }
        }
    }
}
```

这段循环体现了三个调度策略：

1. **扫描顺序随机化**：`r` 用 xorshift 更新，`step = (r >>> 16) | 1` 保证步长是奇数，因而按固定步长走遍长度为 2 的幂的 `queues` 数组时不会重复访问某些槽；每轮从一个新的伪随机起点开始，避免所有空闲 worker 总在同一队列上碰撞。
2. **取到任务后继续本地处理**：`w.source = j` 记录“这个任务来自哪个队列”，然后 `topLevelExec(t, fifo)` 先执行刚取到的任务，再不断从自己本地队列取任务，直到本地队列为空。递归任务因此形成类似栈的局部性。
3. **传播信号**：如果这次偷取改变了 `source`（说明自己刚好“跨过”了一个队列来源），或者取到的任务带 `NO_USER_HELP` 标志，并且队列里还有下一个任务，就调用 `signalWork()`。这是“一个 worker 取任务时顺便唤醒下一个”的链式扩散，避免所有线程同时扫描同一个空队列。

`w.source` 不仅是统计字段，它是后续 `helpJoin` 能够找回任务的依据：当 worker X 从队列 Q 偷走任务 T 时，X 的 `source = Q 的下标`。如果 Q 的 owner 正在 `join` T，它扫描 `queues[]` 时就能通过 `q.source` 反查到 X，再从 X 的队列里偷回 T 或 T 的后续任务并亲自执行。

### Parking and Trimming: deactivate and awaitWork

`runWorker` 扫完一轮仍然 `rescan == false` 时，会调用 `deactivate(w, phase)`。它先做 CAS 把 worker 放进 `ctl` 的等待栈，并减少 `RC`（released 计数），然后执行一小段预检查：如果期间又有任务出现，或者自己的 `phase` 被唤醒者改回了 active，就立即撤销停靠重新扫描，避免“刚睡下就错过任务”。

真正进入 `awaitWork` 后：

- 先把 `w.parking = 1`，让 `signalWork` 知道需要调用 `Unpark`；然后 `LockSupport.park`。
- 空闲线程的第一次超时使用 `keepAlive`（默认 60 秒）；`tryTrim` 把一个等待者从 `ctl` 栈中摘除并设置 `source = DROPPED`，同时尝试唤醒下一个等待者，并把它的 `source` 设为 `INVALID_ID`，于是后续等待者可以在很短的 `TIMEOUT_SLOP` 后级联退出。
- 这段超时逻辑说明：**池子不是线程数固定不变**，而是按需扩张、空闲时逐步收缩；`parallelism` 是目标并行度，不是硬性的常驻线程数。

## WorkQueue

`WorkQueue` 是一个只支持三种端操作的“双端队列”：owner 端的 `push`、owner 端的 `pop`（或 FIFO 模式下的本地 `poll`）、以及窃取者端的 `poll`。它没有使用 `java.util.concurrent` 里的 `BlockingDeque`，因为这里需要的是无锁、低争用、可立即置 null 回收的环形数组。

![WorkQueue 的环形数组与窃取协议](./img/forkjoinpool-workqueue-steal-sketch.svg)
<p style="text-align: center;">图 2. WorkQueue 的环形数组与两端操作：owner 从 top 端进出，窃取者从 base 端 CAS；下标只移动，槽位先置 null 是为了让 GC 尽早回收任务。</p>

### push: Owner Writes the Top End

```java
// WorkQueue.push（省略数组为 null 或 task 为 null 的防御）
int s = top, b = base, m, cap, room; ForkJoinTask<?>[] a;
if ((a = array) != null && (cap = a.length) > 0 &&
    task != null) {
    int pk = task.noUserHelp() + 1;             // prev slot offset
    if ((room = (m = cap - 1) - (s - b)) >= 0) {
        top = s + 1;
        long pos = slotOffset(m & s);
        if (!internal)
            U.putReference(a, pos, task);       // inside lock
        else
            U.getAndSetReference(a, pos, task); // fully fenced
        if (room == 0)                          // resize
            growArray(a, cap, s);
    }
    if (!internal)
        unlockPhase();
    if (room < 0)
        throw new RejectedExecutionException("Queue capacity exceeded");
    if ((room == 0 || U.getReferenceAcquire(a, slotOffset(m & (s - pk))) == null) &&
        pool != null)
        pool.signalWork();   // may have appeared empty
}
```

要点：

- `top` 是下一个写入位置，`base` 是下一个可被 poll 的位置；数组容量为 2 的幂，所以用 `cap - 1` 做掩码。
- 写槽位用 `getAndSetReference`（即使 `internal` 模式也要完整 fence），因为窃取者可能正透过旧数组或新数组读取同一个槽位；`top` 在 `push` 中是 owner 私有普通写，在 `nextLocalTask` 中用 opaque 写，跨线程的发布/获取顺序由槽位操作承担，读方再通过槽位与 `base` 的一致性判断重试。
- `room == 0` 表示写完最后一个槽后需要 `growArray`：它把旧数组从 `top` 往 `base` 方向逐个 `getAndSet(null)` 搬到新数组，避免和正在窃取的线程争抢同一个任务；搬完后用 `updateArray` 发布新数组。
- 只有“让队列从空变为非空”或“前面相邻槽为空”这种可能让等待者错过任务的情况下，才调用 `pool.signalWork()`。这减少了纯本地递归中的无效唤醒。

### nextLocalTask and poll: Two Ends of One Array

```java
// owner 取本地任务：fifo 为 0 时取 top-1，否则取 base
final ForkJoinTask<?> nextLocalTask(int fifo) {
    ForkJoinTask<?> t = null;
    ForkJoinTask<?>[] a = array;
    int b = base, p = top, cap;
    if (p - b > 0 && a != null && (cap = a.length) > 0) {
        for (int m = cap - 1, s, nb;;) {
            if (fifo == 0 || (nb = b + 1) == p) {
                if ((t = (ForkJoinTask<?>)U.getAndSetReference(
                         a, slotOffset(m & (s = p - 1)), null)) != null)
                    updateTop(s);       // else lost race for only task
                break;
            }
            if ((t = (ForkJoinTask<?>)U.getAndSetReference(
                     a, slotOffset(m & b), null)) != null) {
                updateBase(nb);
                break;
            }
            while (b == (b = U.getIntAcquire(this, BASE)))
                Thread.onSpinWait();    // spin to reduce memory traffic
            if (p - b <= 0)
                break;
        }
    }
    return t;
}
```

窃取者的 `poll()` 则更复杂，因为它必须处理“`base` 已经被其他窃取者推进但没有完成写回”“数组正在扩容”“槽位是 owner 刚写入尚未发布 top”等情况：

```java
// WorkQueue.poll：非 owner 调用
final ForkJoinTask<?> poll() {
    for (int pb = -1, b; ; pb = b) {       // track progress
        ForkJoinTask<?> t; int cap, nb; long k; ForkJoinTask<?>[] a;
        if ((a = array) == null || (cap = a.length) <= 0)
            break;
        t = (ForkJoinTask<?>)U.getReferenceAcquire(
            a, k = slotOffset((cap - 1) & (b = base)));
        Object u = U.getReference(         // next slot
            a, slotOffset((cap - 1) & (nb = b + 1)));
        if (base != b)                     // inconsistent
            ;
        else if (t == null) {
            if (u == null && top - b <= 0)
                break;                     // empty
            if (pb == b)
                Thread.onSpinWait();       // stalled
        }
        else if (U.compareAndSetReference(a, k, t, null)) {
            updateBase(nb);
            return t;
        }
    }
    return null;
}
```

对比可见：**owner 和窃取者争的不是 `top`/`base` 下标，而是槽位本身**。CAS 成功后先把槽置 null，再更新下标；因此任务一被取走就从堆里消失，不需要等整个队列清空才释放引用。代价是下标更新可能短暂滞后，读方必须容忍“看到 null 但 `top - base > 0`”的窗口，用 `Thread.onSpinWait()` 等待或改扫其他队列。源码注释明确说这是一种**概率非阻塞**（probabilistic non-blocking）设计：单次 poll 遇到争用会有限次重试后放弃，而不是在一个热点上无限自旋。

### asyncMode, tryUnpush, and tryRemoveAndExec

- **`asyncMode == true`** 在 `config` 中设置 `FIFO` 位，worker 用 `nextLocalTask(FIFO)` 从 `base` 端取本地任务，而不是从 `top` 端取。它适合“任务从不 join、像消息事件一样处理”的场景；窃取端仍然从 `base` 端取，因此 FIFO 模式下 owner 与窃取者会争用同一端。
- **`tryUnpush(task, internal)`** 只在目标任务恰好位于 `top - 1` 时尝试把它从栈顶摘走。`join()` 的常见情形是 `fork()` 后立刻 `join()` 同一个任务，此时任务就在 top，`tryUnpush` 加 `doExec` 可以直接在本地执行，连队列扫描都省掉。
- **`tryRemoveAndExec(task, internal)`** 是“深版 tryUnpush”：从 `top - 1` 向 `base` 扫描，找到目标任务后，如果它在栈顶就按 pop 处理；如果在底部就按 poll 处理；否则把它与 `top - 1` 的槽位交换，再执行。这样 join 一个已经被自己压入但不在栈顶的任务时，仍有机会就地完成。
- **`helpComplete(task, internal, limit)`** 是 `CountedCompleter` 的专用本地帮助版本：它检查队列顶元素是不是 `CountedCompleter`，并沿着 `completer` 链向上找，只取那些在当前任务完成链上的节点执行，因此不会把无关任务错误地纳入此次 join 的完成路径。

## ctl and Worker Coordination

`ctl` 是整池唯一的原子控制字。JDK 25 的源码把它分成 4 个 16 位子域，但布局上可以理解为“两个计数 + 一个低 32 位等待栈”：

![ctl 的 64 位布局与状态转换](./img/forkjoinpool-ctl-sketch.svg)
<p style="text-align: center;">图 3. ctl 的 64 位布局：RC、TC 与等待栈挤在一个 long 里：一次 CAS 同时完成计数变化与栈顶切换。</p>

```java
/*
 * Bits and masks for ctl and bounds are packed with 4 16 bit subfields:
 * RC: Number of released (unqueued) workers
 * TC: Number of total workers
 * SS: version count and status of top waiting thread
 * ID: poolIndex of top of Treiber stack of waiters
 */
static final int  RC_SHIFT = 48;
static final long RC_UNIT  = 0x0001L << RC_SHIFT;
static final long RC_MASK  = 0xffffL << RC_SHIFT;
static final int  TC_SHIFT = 32;
static final long TC_UNIT  = 0x0001L << TC_SHIFT;
static final long TC_MASK  = 0xffffL << TC_SHIFT;
```

- **RC（Released Count）**：已经释放（可以运行或正在扫描）的 worker 数。`signalWork`、`deactivate`、`tryCompensate` 通过增减 `RC_UNIT` 来决定是否还需要唤醒线程。
- **TC（Total Count）**：已经创建并登记的 worker 总数。上限 `MAX_CAP = 0x7fff`（32767），这也是池构造器拒绝 `parallelism > 32767` 的原因。
- **低 32 位 SP**：空闲等待线程的 Treiber 栈顶。它不是 `WorkQueue` 指针，而是 `WorkQueue.phase` 的整数值（低 16 位是 poolIndex，高 16 位是版本/状态位，其中 `IDLE = 1 << 16`）。所以 `(int)ctl` 可以直接判断栈是否为空：`sp == 0` 即无等待者。
- `ctl` 的更新全部通过 `compareAndSetCtl` 或 `compareAndExchangeCtl` 完成；只有 `uncompensate()` 这种“单人加 RC”场景可以直接 `getAndAddCtl(RC_UNIT)`。注释特别指出：`ctl` 的写操作同时充当生产者/消费者同步点，`signalWork` 前通常有一次完整 fence。

### Enqueuing a Waiter: deactivate

```java
// ForkJoinPool.deactivate（主干）
private int deactivate(WorkQueue w, int phase) {
    if (w == null)
        return IDLE;
    int p = phase | IDLE, activePhase = phase + (IDLE << 1);
    long pc = ctl, qc = (activePhase & LMASK) | ((pc - RC_UNIT) & UMASK);
    int sp = w.stackPred = (int)pc;       // set ctl stack link
    w.phase = p;
    if (!compareAndSetCtl(pc, qc))        // try to enqueue
        return w.phase = phase;           // back out on possible signal
    // 入栈后做预检查：若其他线程已经把它重新激活，则撤销停靠
    ...
}
```

这里的关键是 `w.phase` 与 `ctl` 的双写顺序：先设置 `w.phase = phase | IDLE`，再尝试 CAS `ctl`。`phase` 既是等待栈的“节点值”，也是 `tryLockPhase`、`signalWork` 判断 worker 是否已停靠的协议字段。即使 `ctl` CAS 失败，worker 也能通过 `w.phase` 的变化感知到自己被信号唤醒，返回原 `phase` 继续扫描，而不是永久停在 `awaitWork`。

### Wake or Create: signalWork

```java
// ForkJoinPool.signalWork（主干）
final void signalWork() {
    int pc = parallelism;
    for (long c = ctl;;) {
        WorkQueue[] qs = queues;
        long ac = (c + RC_UNIT) & RC_MASK, nc;
        int sp = (int)c, i = sp & SMASK;
        if ((short)(c >>> RC_SHIFT) >= pc)
            break;
        if (qs == null || qs.length <= i)
            break;
        WorkQueue w = qs[i], v = null;
        if (sp == 0) {
            if ((short)(c >>> TC_SHIFT) >= pc)
                break;
            nc = ((c + TC_UNIT) & TC_MASK);
        }
        else if ((v = w) == null)
            break;
        else
            nc = (v.stackPred & LMASK) | (c & TC_MASK);
        if (c == (c = compareAndExchangeCtl(c, nc | ac))) {
            if (v == null)
                createWorker();
            else {
                v.phase = sp;
                if (v.parking != 0)
                    U.unpark(v.owner);
            }
            break;
        }
    }
}
```

这段代码浓缩了池子的“按需扩张”规则：

- 只要 `RC >= parallelism` 就认为已有足够多的释放线程，直接返回；即使有些线程只是短暂扫描而没有真正执行任务，也宁可少建线程。
- 若 `sp != 0`，弹出自旋等待栈顶的 `WorkQueue`，把它的 `phase` 恢复为 `sp`（清掉 `IDLE`），并仅在 `parking != 0` 时 `unpark` 对应线程，避免对一个还没真正 `park` 的线程做无效唤醒。
- 若等待栈为空且 `TC < parallelism`，把 `TC` 加一后 `createWorker()`。新线程启动后会在 `registerWorker` 里登记到 `queues`，因此 `signalWork` 只负责“预约并发名额”，不直接操作新线程的字段。
- 更新 `ctl` 的 CAS 失败时循环重读，不在旧快照上继续计算；这段循环没有锁，但每一步都以 `ctl` 的原子读取为准。

### Compensation Before Blocking: tryCompensate

当 worker 即将 `park` 等待一个尚未完成的任务时，它会先调用 `tryCompensate(c)`。这不是“每个阻塞都立刻补一个线程”，源码中的四个分支依次是：

```java
// ForkJoinPool.tryCompensate（主干，稍作分行）
private int tryCompensate(long c) {
    Predicate<? super ForkJoinPool> sat;
    long b = config;
    int pc        = parallelism,                    // unpack fields
        minActive = (short)(b >>> RC_SHIFT),
        maxTotal  = (short)(b >>> TC_SHIFT) + pc,
        active    = (short)(c >>> RC_SHIFT),
        total     = (short)(c >>> TC_SHIFT),
        sp        = (int)c,
        stat      = -1;                             // default retry return
    if (sp != 0 && active <= pc) {                  // activate idle worker
        // 弹出栈顶 v，v.phase = sp，if (v.parking != 0) unpark
        stat = UNCOMPENSATE;
    }
    else if (active > minActive && total >= pc) {   // reduce active workers
        if (compareAndSetCtl(c, ((c - RC_UNIT) & RC_MASK) | (c & ~RC_MASK)))
            stat = UNCOMPENSATE;
    }
    else if (total < maxTotal && total < MAX_CAP) { // try to expand pool
        long nc = ((c + TC_UNIT) & TC_MASK) | (c & ~TC_MASK);
        if ((runState & STOP) != 0L)
            stat = 0;
        else if (compareAndSetCtl(c, nc))
            stat = createWorker() ? UNCOMPENSATE : 0;
    }
    else if (!compareAndSetCtl(c, c))               // validate
        ;
    else if ((sat = saturate) != null && sat.test(this))
        stat = 0;
    else
        throw new RejectedExecutionException(
            "Thread limit exceeded replacing blocked worker");
    return stat;
}
```

按源码注释，这套策略的要点是：

1. **优先复用空闲线程**：如果等待栈里有人且当前 active 不多，弹栈唤醒比创建新线程便宜，且复用后的线程更可能靠近已有缓存。
2. **让当前线程让出名额**：当解包后的 `active`（即 `RC`）`> minActive` 且总线程数已达到目标并行度时，直接减少一个 `RC`，允许被补偿的工作由已有可用线程承担，而不是马上把池子扩到 `maxTotal`。
3. **必要时扩容**：只有当前总线程数还没达到 `maxTotal`（`config` 中打包的 `maxSpares + parallelism`）且没到 32767 时才 `createWorker`。
4. **到顶后的两种出口**：`saturate` 谓词返回 `true` 时“吞掉”这次阻塞，让池子以少于目标的 runnable 线程继续运行；否则抛 `RejectedExecutionException`。默认 `saturate == null`，所以默认情况下到顶会直接抛异常，而不是让调用者以为任务一定能继续推进。

返回值有三个含义：`-1` 表示重试（并发竞争或计数变化），`0` 表示可以阻塞但不需要事后调整计数，`UNCOMPENSATE` 表示阻塞后要调用 `uncompensate()` 加回一个 `RC`。注意 `UNCOMPENSATE` 与 `WorkQueue` 里的 `IDLE` 共用 `1 << 16` 这个数值，但二者位于不同字段的上下文，不会混淆。

## Submission and Startup

### From External Submission to push

`ForkJoinPool` 的 `execute`/`submit`/`invoke` 最终都落到 `poolSubmit`：

```java
// ForkJoinPool.poolSubmit
private <T> ForkJoinTask<T> poolSubmit(boolean signalIfEmpty, ForkJoinTask<T> task) {
    Thread t; ForkJoinWorkerThread wt; WorkQueue q; boolean internal;
    if (((t = JLA.currentCarrierThread()) instanceof ForkJoinWorkerThread) &&
        (wt = (ForkJoinWorkerThread)t).pool == this) {
        internal = true;
        q = wt.workQueue;
    }
    else {                     // find and lock queue
        internal = false;
        q = submissionQueue(ThreadLocalRandom.getProbe(), true);
    }
    q.push(task, signalIfEmpty ? this : null, internal);
    return task;
}
```

几个分支值得对照：

- **虚拟线程调用时看 carrier 而不是当前 `Thread`**：`JLA.currentCarrierThread()` 返回承载当前虚拟线程的平台线程。如果这个 carrier 恰好是当前池的 `ForkJoinWorkerThread`，那么虚拟线程提交的任务也会进入该 worker 的本地队列并被视为内部提交；否则才走外部提交队列。`ForkJoinWorkerThread` 本身不能是虚拟线程（构造器工厂只接受它），但虚拟线程可以作为池的“任务体”在 carrier 上运行。
- **`poolSubmit(true, task)`** 会传递 `this` 作为池参数，以便 `push` 在队列从空变为非空时调用 `signalWork`；`lazySubmit` 传入 `signalIfEmpty = false`，适合调用者已知后面还有线程会来消费的场景。
- **`externalSubmit`** 与 `submit` 不同：即使当前线程在池内，它也明确走 `externalSubmissionQueue(true)`，即总是进入共享提交队列，模拟一个非 fork/join 客户端。
- **`submissionQueue` 采用线程本地 probe 哈希**：它先尝试当前 probe 对应的偶数槽，若无槽就创建；若 `tryLockPhase` 失败则 `advanceProbe` 继续探测，避免在单个提交队列的 `phase` 锁上自旋。`rejectOnShutdown` 为 true 时，在持有 `phase` 锁后再检查 `runState & SHUTDOWN`，防止向正在关闭的池提交成功。

`invoke` 的实现非常简单：`poolSubmit(true, task)` 后 `task.join()`。所以“外部线程调用 `invoke`”仍然是把任务交给 worker，自己只在 `join()` 的必要帮助路径上参与执行；并不是同步调用 `compute()`。

### fork(): Internal vs External Origin

```java
// ForkJoinTask.fork()
public final ForkJoinTask<V> fork() {
    Thread t; ForkJoinWorkerThread wt;
    ForkJoinPool p; ForkJoinPool.WorkQueue q; boolean internal;
    if (internal =
        (t = Thread.currentThread()) instanceof ForkJoinWorkerThread) {
        q = (wt = (ForkJoinWorkerThread)t).workQueue;
        p = wt.pool;
    }
    else
        q = (p = ForkJoinPool.common).externalSubmissionQueue(false);
    q.push(this, p, internal);
    return this;
}
```

`fork()` 不会立即执行任务：如果当前线程是池内 worker，就把任务压入自己的本地队列（`internal = true`，无需 `phase` 锁）；如果在池外调用，就压入 `commonPool` 的外部提交队列，并且 `rejectOnShutdown` 传 `false`（公共池不能关闭）。因此“在任意线程里 `new MyTask().fork()` 会默认使用 commonPool”是源码层面的行为，而不是 Javadoc 的简化说法。

### Why External Tasks Are Wrapped in InterruptibleTask

`submit(Callable)`、`submit(Runnable)` 在外部调用时分别包装成 `AdaptedInterruptibleCallable` / `AdaptedInterruptibleRunnable`；`execute(Runnable)` 包装成 `RunnableExecuteAction`。它们都继承抽象类 `InterruptibleTask`：

```java
// ForkJoinTask.InterruptibleTask（节选）
abstract static class InterruptibleTask<T> extends ForkJoinTask<T>
    implements RunnableFuture<T> {
    transient volatile Thread runner;
    InterruptibleTask() {
        setNoUserHelp();
    }
    abstract T compute() throws Exception;
    public final boolean exec() {
        Thread.interrupted();
        Thread t = runner = Thread.currentThread();
        try {
            if ((t instanceof ForkJoinWorkerThread) &&
                ForkJoinPool.poolIsStopping(((ForkJoinWorkerThread)t).pool))
                cancel(true);
            else {
                try {
                    if (status >= 0)
                        setRawResult(compute());
                } catch (Exception ex) {
                    trySetException(ex);
                }
            }
        } finally {
            runner = null;
        }
        return postExec();
    }
    ...
}
```

这层包装解决三件事：

1. **满足 `ExecutorService` 的中断语义**：普通 `ForkJoinTask` 的 `cancel` 只改状态，不负责中断正在执行的线程；`InterruptibleTask` 维护 `runner`，`cancel(true)` 可以中断正在跑 `compute()` 的线程。
2. **禁止外部调用者替它执行**：构造器调用 `setNoUserHelp()` 设置 `status` 的 `NO_USER_HELP` 位。`awaitDone` 中外部线程看到这个标志会跳过 `helpJoin`，因为 `ExecutorService.submit` 的外部调用者不应该在 `get()` 时被拿来执行提交的任务，否则会破坏线程绑定/上下文预期。
3. **异常进入 `UncaughtExceptionHandler`**：`execute(Runnable)` 使用 `RunnableExecuteAction`，它在 `onAuxExceptionSet` 中把异常交给当前线程的 `UncaughtExceptionHandler`，这与 `execute` 而非 `submit` 的异常约定对齐。

### Delayed and Periodic Tasks in JDK 25

JDK 25 让 `ForkJoinPool implements ScheduledExecutorService`。相关入口是 `schedule`、`scheduleAtFixedRate`、`scheduleWithFixedDelay`、`submitWithTimeout`、`cancelDelayedTasksOnShutdown` 和 `getDelayedTaskCount`。实现上：

```java
// ForkJoinPool.startDelayScheduler / executeEnabledScheduledTask
private DelayScheduler startDelayScheduler() { ... }

final void executeEnabledScheduledTask(ScheduledForkJoinTask<?> task) {
    externalSubmissionQueue(false).push(task, this, false);
}
```

`DelayScheduler` 是一个独立的调度线程，按延迟将到期的 `ScheduledForkJoinTask` 转入当前池的外部提交队列，之后它们就是普通任务，参与窃取和 `join`。这也带来两个使用边界：

- 监控指标要分开看：`getQueuedTaskCount()` 只遍历奇数下标的 worker 队列，统计已被 worker 持有、尚未执行的任务；尚未被 worker 拿走的外部提交任务由 `getQueuedSubmissionCount()` 统计（偶数槽），**尚未到期（未 enabled）的延迟任务**则要用 `getDelayedTaskCount()` 查看。
- 关闭策略对齐 `ScheduledThreadPoolExecutor` 的默认策略：`shutdown()` 后已有周期任务不再重复执行，池子在静默且现有延迟任务完成后终止；`cancelDelayedTasksOnShutdown()` 可改成关闭时直接取消尚未到期的任务，`shutdownNow()` 则无条件发起终止。

## Fork and Join

`ForkJoinTask` 的状态字段只有两处：`volatile int status` 和 `transient volatile Aux aux`。`status` 的高位是控制位，低 16 位留给用户 tag：

```java
static final int DONE           = 1 << 31; // must be negative
static final int ABNORMAL       = 1 << 16;
static final int THROWN         = 1 << 17;
static final int HAVE_EXCEPTION = DONE | ABNORMAL | THROWN;
static final int NUH_BIT        = 24;      // no external caller helping
static final int NO_USER_HELP   = 1 << NUH_BIT;
static final int SMASK          = 0xffff;  // short bits for tags
```

`DONE` 是符号位，因此 `status < 0` 就能判断“已经结束”；`ABNORMAL` 表示取消或异常，`THROWN` 表示 `aux` 里持有真正抛出的异常。未完成任务的 `status` 从 0 开始，低 16 位可被 `setForkJoinTaskTag`/`compareAndSetForkJoinTaskTag` 使用（框架自身不占这些位）。`aux` 是一个 Treiber 栈：既存放等待此任务的 `Aux` 节点，也在任务异常完成时由 `trySetThrown` 把异常节点放在链头，让后续 `getException` 可以重建更完整的堆栈。

`join()` 的公开实现只有三步：

```java
// ForkJoinTask.join
public final V join() {
    int s;
    if ((((s = status) < 0 ? s : awaitDone(false, 0L)) & ABNORMAL) != 0)
        reportException(false);
    return getRawResult();
}
```

- `status < 0` 时直接返回；
- 否则 `awaitDone(false, 0L)`：`interruptible == false`（`join` 不响应中断），`deadline == 0L`（无超时）；
- 返回状态若带 `ABNORMAL`，由 `reportException(false)` 抛出原异常或 `CancellationException`；注意 `join` 抛的是 `RuntimeException`/`Error`，不是 `ExecutionException`。

`invoke()` 则是 `doExec(); return join();`：它先尝试在当前线程同步执行（如果还没人执行），再进入 join 的等待逻辑。`get()` 与 `invokeAll` 等 Future 风格方法走的是可中断/带 deadline 的 `awaitDone` 重载，异常会被包成 `ExecutionException`。

### awaitDone: Order of Helping

JDK 25 中不再有单独的 `doJoin`/`awaitJoin` 方法，所有等待都统一在 `ForkJoinTask.awaitDone(boolean interruptible, long deadline)` 中。下面截取核心结构：

```java
// ForkJoinTask.awaitDone（核心分支）
private int awaitDone(boolean interruptible, long deadline) {
    ForkJoinWorkerThread wt; ForkJoinPool p; ForkJoinPool.WorkQueue q;
    Thread t; boolean internal; int s, ss;
    if (internal =
        (t = Thread.currentThread()) instanceof ForkJoinWorkerThread) {
        p = (wt = (ForkJoinWorkerThread)t).pool;
        q = wt.workQueue;
    }
    else
        q = ForkJoinPool.externalQueue(p = ForkJoinPool.common);
    return (((s = (p == null) ? 0 :
              ((this instanceof CountedCompleter) ?
               p.helpComplete(this, q, internal) :
               !internal && ((ss = status) & NO_USER_HELP) != 0 ? ss :
               p.helpJoin(this, q, internal))) < 0)) ? s :
        awaitDone(internal ? p : null, s, interruptible, deadline);
}
```

逐条拆开：

1. **工作线程的 join**：`internal == true`，用自己所在的池 `p` 和本地队列 `q` 进入帮助路径。若目标是 `CountedCompleter`，调用 `p.helpComplete(this, q, true)`；否则 `p.helpJoin(this, q, true)`。
2. **外部线程的 join**：`internal == false`，`p` 固定为 `commonPool()`，`q` 只按当前线程的 probe 查 commonPool 的共享队列。如果当前线程从未向 commonPool 提交过（probe 为 0），`externalQueue` 返回 `null`；`helpJoin` 中的 `w != null` 保护会直接跳过帮助。这也说明：**外部线程在自定义池上 `join` 时，不会去帮自定义池的 worker 队列执行任务**。
3. **`NO_USER_HELP` 短路**：当外部线程 join 的是一个 `InterruptibleTask`（例如外部 `submit(Callable)` 的结果），`!internal && NO_USER_HELP != 0` 直接返回当前状态，不进入 `helpJoin`；随后会阻塞等待 worker 完成。
4. **帮助返回负数**：说明任务已经完成（状态为 `DONE|...`），直接返回；否则调用 `awaitDone(pool, compensation, interruptible, deadline)` 进入阻塞或超时等待，`compensation` 就是 `helpJoin` 返回的补偿结果（可能是 `UNCOMPENSATE`、`0` 或负数重试标记）。

### helpJoin: Finding Work Along the source Steal Chain

`helpJoin(task, w, internal)` 处理普通 `ForkJoinTask`。它的策略可以概括为“先把能就地执行的任务做掉，再找人要回属于自己的任务”：

```java
// ForkJoinPool.helpJoin（主干）
final int helpJoin(ForkJoinTask<?> task, WorkQueue w, boolean internal) {
    if (w != null)
        w.tryRemoveAndExec(task, internal);
    int s = 0;
    if (task != null && (s = task.status) >= 0 && internal && w != null) {
        int wid = w.phase & SMASK, r = wid + 2, wsrc = w.source;
        long sctl = 0L;                             // track stability
        outer: for (boolean rescan = true;;) {
            if ((s = task.status) < 0)
                break;
            if (!rescan) {
                if ((runState & STOP) != 0L)
                    break;
                if (sctl == (sctl = ctl) && (s = tryCompensate(sctl)) >= 0)
                    break;
            }
            rescan = false;
            WorkQueue[] qs = queues;
            int n = (qs == null) ? 0 : qs.length;
            scan: for (int l = n >>> 1; l > 0; --l, r += 2) {
                int j; WorkQueue q;
                if ((q = qs[j = r & SMASK & (n - 1)]) != null) {
                    // 只看 queue 的头元素；如果它等于 task，或它所在的
                    // 窃取来源链能回到 wid，则 eligible = true
                    // CAS 取走后 q.base = b + 1，执行 t.doExec()
                }
            }
        }
    }
    return s;
}
```

其中最关键的是“eligible”的判定，源码用一个循环同时限制链长：

```java
// 判断队列 q 的头任务是否与本次 join 相关
if (t == task)
    eligible = true;
else if (t != null) {                       // check steal chain
    for (int v = sq, d = cap;;) {
        WorkQueue p;
        if (v == wid) {
            eligible = true;
            break;
        }
        if ((v & 1) == 0 || // external or none
            --d < 0 ||      // bound depth
            (p = qs[v & (n - 1)]) == null)
            break;
        v = p.source;
    }
}
```

解释如下：

- `sq = q.source` 是这个队列当前被执行任务的直接来源；如果任务本身是 `task`，直接 eligible。
- 否则沿着 `q.source -> p.source -> ...` 反向走，最多走 `cap` 步。只要链上出现 `wid`（当前 joiner 的工作队列下标），就说明这个任务是从 joiner 的队列里被偷出来后继续派生/转移的“后代”，执行它有助于推进 `task` 完成。
- 如果 `q.source` 是偶数，说明这是外部提交队列，不是由 worker 窃取产生的链路，立即停止；`--d < 0` 防止损坏的 `source` 成环或走得太远。

找到 eligible 的任务后，joiner 用同一个槽位 CAS 把它取走，设 `q.base = b + 1`，临时把自己的 `w.source = j`，执行 `t.doExec()`，然后恢复 `w.source = wsrc` 并从头扫描。整个循环在每轮开始检查 `task.status < 0`，所以任务一旦由别人完成就立即退出。扫描结束后如果任务仍未完成，就通过 `sctl == (sctl = ctl)` 检查 `ctl` 是否稳定，再尝试 `tryCompensate`；`tryCompensate` 返回负数表示并发竞争，需要重试。

### helpComplete: Completion Chain of CountedCompleter

`CountedCompleter` 没有显式的“子任务列表”，它通过每个节点的 `completer` 字段连接到父节点。`helpComplete(task, w, internal)` 的 eligible 判定比 `helpJoin` 更直接：

```java
// CountedCompleter 的任务链向上回溯
if (t instanceof CountedCompleter) {
    CountedCompleter<?> f = (CountedCompleter<?>)t;
    for (int steps = cap; steps > 0; --steps) {
        if (f == task) {
            eligible = true;
            break;
        }
        if ((f = f.completer) == null)
            break;
    }
}
```

它不依赖窃取来源链：只要队列头部的 `CountedCompleter` 沿 `completer` 向上能走到正在 `join` 的 `task`，它就是完成该根任务所需的节点，可以直接取走执行。`WorkQueue.helpComplete` 是同一思路的本地队列版本，会连续取走本地队列顶部的链上节点；`helpComplete` 更适合没有“父任务 join 子任务”等待语义的完成式并行（例如示例中的并行 `forEach`、搜索任务），因为它不会在等待时把无关任务误拉进来。

### Installing and Signalling Waiters

帮助手段用尽后，`awaitDone(pool, compensation, interruptible, deadline)` 执行经典 Treiber 栈等待：

```java
// ForkJoinTask.awaitDone(pool, compensation, ...)（节选）
if ((s = status) >= 0) {
    Aux node = null;
    try {                             // spinwait if out of memory
        node = new Aux(Thread.currentThread(), null);
    } catch (OutOfMemoryError ex) {
    }
    boolean queued = false;
    for (Aux a;;) {                   // try to install node
        if ((s = status) < 0)
            break;
        else if (node == null)
            Thread.onSpinWait();
        else if (((a = aux) == null || a.ex == null) &&
                 (queued = casAux(node.next = a, node)))
            break;
    }
    if (queued) {                     // await signal or interrupt
        LockSupport.setCurrentBlocker(this);
        ...
        LockSupport.park();           // 或 parkNanos(deadline)
        node.thread = null;
        // 尝试把 node 从 aux 链中摘掉（取消或超时路径）
        ...
    }
}
if (compensation == UNCOMPENSATE && pool != null)
    pool.uncompensate();
return s;
```

完成方与等待方通过 `aux` 上的 CAS 协作：

- `setDone()`：`getAndBitwiseOrStatus(DONE)` 后调用 `signalWaiters()`；`signalWaiters()` 用 `compareAndExchangeAux(a, null)` 一次性摘下整条等待链，然后逐个 `LockSupport.unpark`。
- `trySetThrown(Throwable ex)`：先用 `casAux(a, h)` 把异常节点 `Aux(currentThread, ex)` 放到链头，再用 CAS 把 `status` 置为 `HAVE_EXCEPTION`；成功后把旧链里的等待者逐个 unpark。因为 `Aux` 节点不能同时表示“等待者”和“异常持有者”，异常覆盖了等待链，之后的等待者会在 `status < 0` 后直接走异常路径。
- 等待线程被中断或超时时，会尝试把自身节点从链中解除；`node.thread = null` 帮助 GC 清掉线程引用，然后按 `compensation` 是否需要 `uncompensate()` 决定是否加回 RC。
- 在 `park` 外层的 `interrupts` 状态机里，`ForkJoinPool.poolIsStopping(pool)` 为 true 时会转而 `cancel(true)`；这是为了让关闭池时的等待者尽快解除，而不是一直吞掉中断。

![join 的三层推进](./img/forkjoinpool-join-help-sketch.svg)
<p style="text-align: center;">图 4. join 的三层推进：本地执行、窃回帮助、补偿等待：帮助阶段按“本地 → 窃取链 → 补偿”逐层推进，最后才通过 Aux 栈挂起。</p>

### ManagedBlocker: Compensation Without Join Helping

`ManagedBlocker` 是给“任务必须做阻塞操作，但阻塞不是 `join`”的显式扩展点。它只有两个方法：`block()` 和 `isReleasable()`。`ForkJoinPool.managedBlock` 对池内线程走 `compensatedBlock`：

```java
// ForkJoinPool.compensatedBlock（主干）
private void compensatedBlock(ManagedBlocker blocker)
    throws InterruptedException {
    Objects.requireNonNull(blocker);
    for (;;) {
        int comp; boolean done;
        long c = ctl;
        if (blocker.isReleasable())
            break;
        if ((runState & STOP) != 0L)
            throw new InterruptedException();
        if ((comp = tryCompensate(c)) >= 0) {
            try {
                done = blocker.block();
            } finally {
                if (comp > 0)
                    getAndAddCtl(RC_UNIT);
            }
            if (done)
                break;
        }
    }
}
```

注意这里**没有帮助路径**：`ManagedBlocker` 面对的是任意外部同步（数据库连接、`BlockingQueue.take`、`ReentrantLock`），池不知道任务之间是否存在依赖，也不知道 `isReleasable` 何时为真，只能通过 `tryCompensate` 补线程或让 `block()` 自己轮询。`blocker.block()` 返回 `false` 时说明“还没结束，但这次阻塞返回了”，循环会再次检查 `isReleasable()` 并继续；`comp > 0` 的 `finally` 保证无论 `block()` 正常返回还是抛 `InterruptedException`，都归还 `RC` 名额。对池外线程，`managedBlock` 退化为 `while (!blocker.isReleasable() && !blocker.block());`，不做任何线程补偿。

### Exception Propagation and Status Boundaries

- `join()` 遇到异常完成时调用 `reportException(false)`：若 `status` 带 `THROWN`，取 `aux.ex` 抛出；若只有 `ABNORMAL` 没有 `THROWN`（取消），抛出 `CancellationException`。
- `get()` 等 Future 风格路径调用 `getException(true)` 时，若原异常不是当前线程抛出的，会尝试用反射创建一个同类型新异常并把原异常作为 `cause`，从源头上保留“异常发生线程”的堆栈；找不到合适构造器就退回原异常。`reportException` 用泛型 sneaky-throw 绕过受检异常声明，所以 `join()` 可以原样抛出 `RuntimeException`/`Error`。
- 取消与异常是竞争关系：`trySetCancelled` 和 `trySetThrown` 都只在 `status >= 0` 时才能抢到完成位；注释指出，若 `trySetThrown` 竞争失败，它可能已经把异常写进 `aux`，但最终不会覆盖已完成任务的报告结果。`setDone()` 只负责翻转 `DONE` 位并唤醒等待者，不会覆盖已有的 `ABNORMAL` 位。

## CommonPool

公共池是静态初始化的单例，默认并行度与普通构造器不同：**commonPool 默认是 `max(1, availableProcessors - 1)`**，允许为 `Runtime.getRuntime().availableProcessors()` 留出一个核给调用者。JDK 25 的构造器逻辑（去掉了旧的 `SecurityManager` 分支，默认工厂在公共池下使用 `InnocuousForkJoinWorkerThread`）：

```java
// ForkJoinPool(byte forCommonPoolOnly)（主干）
private ForkJoinPool(byte forCommonPoolOnly) {
    String name = "ForkJoinPool.commonPool";
    ForkJoinWorkerThreadFactory fac = defaultForkJoinWorkerThreadFactory;
    UncaughtExceptionHandler handler = null;
    int maxSpares = DEFAULT_COMMON_MAX_SPARES; // 256
    int pc = 0, preset = 0;
    try {
        String pp = System.getProperty(
            "java.util.concurrent.ForkJoinPool.common.parallelism");
        if (pp != null) {
            pc = Math.max(0, Integer.parseInt(pp));
            preset = PRESET_SIZE;
        }
        String ms = System.getProperty(
            "java.util.concurrent.ForkJoinPool.common.maximumSpares");
        if (ms != null)
            maxSpares = Math.clamp(Integer.parseInt(ms), 0, MAX_CAP);
        // 读取 common.threadFactory / common.exceptionHandler
    } catch (Exception ignore) {
    }
    if (preset == 0)
        pc = Math.max(1, Runtime.getRuntime().availableProcessors() - 1);
    int p = Math.min(pc, MAX_CAP);
    ...
    this.parallelism = p;
    this.config = ((preset & LMASK) | (((long)maxSpares) << TC_SHIFT) |
                   (1L << RC_SHIFT));
    this.factory = fac;
    this.ueh = handler;
    this.keepAlive = DEFAULT_KEEPALIVE;
    this.saturate = null;
    this.workerNamePrefix = null;
    this.poolName = name;
    this.queues = new WorkQueue[size];
    this.container = SharedThreadContainer.create(name);
}
```

源码中还保留了一个容易被忽略的 `asyncCommonPool()`：

```java
static ForkJoinPool asyncCommonPool() {
    ForkJoinPool cp; int p;
    if ((p = (cp = common).parallelism) == 0)
        U.compareAndSetInt(cp, PARALLELISM, 0, 2);
    return cp;
}
```

- 当用户通过 `java.util.concurrent.ForkJoinPool.common.parallelism=0` 把公共池并行度设为 0 时，树形 `join` 和 `CountedCompleter` 仍可由调用者帮助完成（例如 `parallelStream` 的常见形态）；但需要异步执行能力的路径（例如 `startDelayScheduler`）会通过 `asyncCommonPool` 把 0 覆盖为 2，避免“0 线程又要求异步”的死锁。这是一个向后兼容的兜底，不是建议用户依赖的行为。
- 题外注：`config` 中的 `1L << RC_SHIFT` 对应 `minActive = 1`，即公共池在判断是否减少 active 时至少保留一个可运行名额；`maxSpares` 放在 `TC_SHIFT` 对应字段，`tryCompensate` 用它计算 `maxTotal = maxSpares + parallelism`。
- 公共池的 `runState` 不受 `shutdown()`/`shutdownNow()` 影响，这两个方法在公共池上不会终止池子；依赖异步任务在进程退出前完成的应用，应该调用 `commonPool().awaitQuiescence(...)` 等待静默。`ForkJoinWorkerThread.InnocuousForkJoinWorkerThread` 不属于用户自定义 `ThreadGroup`（使用单独的 `InnocuousForkJoinWorkerThreadGroup`），并在每次重新激活前通过 `CLEAR_TLS` 清理 `ThreadLocal`，所以**不要把状态保存在公共池 worker 的 `ThreadLocal` 里期待跨任务复用**。

## LTS Differences

| LTS | ForkJoinPool 相关差异 |
| :-- | :-- |
| 8 | JDK 7 引入的 `ForkJoinPool`/`ForkJoinTask` 工作窃取框架已定型；`Arrays.parallelSort` 与 `parallelStream` 默认使用 commonPool。公共池并行度默认 `max(1, availableProcessors - 1)`，可用 `java.util.concurrent.ForkJoinPool.common.parallelism` 覆盖，`common.maximumSpares` 默认 256 |
| 11 | 9 新增可显式设置 `maximumPoolSize` / `minimumRunnable` / `saturate` 谓词的 10 参数构造器（`@since 9`；`corePoolSize` 参数保留但已忽略）；其余与 8 相同 |
| 17 | 12–17 无结构性变更，系统属性、默认并行度与 work-stealing 队列协议不变 |
| 21 | 19 新增 `lazySubmit(ForkJoinTask)`、`setParallelism(int)`、`close()`（均 `@since 19`）；21 虚拟线程的默认调度器本身就是一个 `ForkJoinPool`（FIFO、`minimumRunnable = max(parallelism / 2, 1)`、`maxPoolSize = max(parallelism, 256)`），虚拟线程体默认作为 `InterruptibleTask` 运行 |
| 25 | 20 新增 `externalSubmit(ForkJoinTask)`（`@since 20`），22 新增 `invokeAllUninterruptibly`（`@since 22`）；**25 起 `ForkJoinPool implements ScheduledExecutorService`**：新增 `schedule` / `scheduleAtFixedRate` / `scheduleWithFixedDelay` / `submitWithTimeout` / `cancelDelayedTasksOnShutdown` / `getDelayedTaskCount`（均 `@since 25`），延迟任务到期后按普通任务执行，`shutdown` 策略对齐 `ScheduledThreadPoolExecutor` 的默认策略；25 源码中 `ctl` 由 `RC/TC + 低 32 位等待栈` 组成，worker 主循环由 `runWorker` → `deactivate` → `awaitWork` 驱动，`awaitDone` 统一承接 `join`/`get` 的帮助与阻塞逻辑 |

## Summary

- **结构**：`WorkQueue[] queues` 同时登记奇数槽的 worker 私有双端队列和偶数槽的外部共享提交队列；`ctl` 用一个 `long` 管理 `RC`、`TC` 和空闲线程 Treiber 栈；`runState` 负责生命周期状态与版本号；任务状态在 `ForkJoinTask.status`，等待/异常在 `ForkJoinTask.aux`。
- **本地调度**：owner 从 `top` 端 push/pop，默认 LIFO；`asyncMode` 改为从 `base` 端 FIFO；窃取者从 `base` 端 CAS 取槽并立即把槽置 null，下标更新可以滞后，读方用重试和 `onSpinWait` 容忍并发窗口。
- **唤醒与补偿**：任务入队或偷取后还有剩余时触发 `signalWork`；worker 找不到任务时通过 `deactivate` 入栈，`awaitWork` 在 `keepAlive` 后收缩；join 阻塞前用 `tryCompensate` 依次尝试唤醒空闲线程、减少 active 名额、扩容，达到 `maxTotal` 后由 `saturate` 决定继续还是抛 `RejectedExecutionException`。
- **join 的三层推进**：`ForkJoinTask.awaitDone` 先让 worker 在本地和窃取链上帮助执行（`CountedCompleter` 走 `helpComplete`），外部线程只对 commonPool 外部队列做有限帮助且受 `NO_USER_HELP` 限制；最后才安装 `Aux` 等待节点并 `LockSupport.park`。`ManagedBlocker` 不走帮助路径，只走 `compensatedBlock` 的补偿路径。
- **JDK 25 新增的调度面**：`ScheduledExecutorService` 的延迟/周期任务由 `DelayScheduler` 线程转入普通提交队列；观察任务量时，worker 队列看 `getQueuedTaskCount()`，外部提交槽看 `getQueuedSubmissionCount()`，未到期延迟任务看 `getDelayedTaskCount()`。

## Pitfalls Checklist

- **任务应当是可拆分的 CPU 计算**：类注释给出的经验值是每个任务大约 100–10000 个基本计算步骤；过大无法拆分并行，过小则调度与队列维护开销超过收益。不要在任务里做长阻塞 I/O 或等待不受池管理的外部锁，除非确实理解 `ManagedBlocker` 的补偿边界。
- **不要在池内等待另一个池的任务**：池内 worker 的 `join` 只帮助自己所在池和当前任务的窃取链；跨池等待（尤其嵌套 `commonPool().invoke` 或长期阻塞等待）可能把所有 worker 都占住。需要阻塞时优先用 `ManagedBlocker`，并限制嵌套层级。
- **`fork()` 的顺序与 `join()` 的顺序**：`a.fork(); b.fork(); b.join(); a.join();` 通常比先 `a.join()` 更高效，因为后 fork 的任务在本地栈顶，join 可以直接 `tryUnpush` 执行；同时 `join` 应按依赖的后序（最内层先）进行，避免形成环导致活锁或死锁。
- **`join()` 不响应中断，`get()` 才响应**：`join()` 用 `awaitDone(false, 0L)`，被中断不会抛 `InterruptedException`；需要可中断等待或带超时等待时使用 `get()` / `get(timeout, unit)`，它们会走 `awaitDone(true, deadline)` 并在取消/超时后返回约定结果。
- **外部提交的 `Callable`/`Runnable` 带有 `NO_USER_HELP`**：外部线程在 `get()`/`join()` 时不会替 `AdaptedInterruptibleCallable` 等执行任务；不要假设调用者线程会“顺手”执行提交的 lambda，也不要依赖 `ThreadLocal` 在线程间传递上下文。
- **公共池不是随你关闭的池**：`commonPool()` 忽略 `shutdown`/`shutdownNow`；公共池 worker 使用 `InnocuousForkJoinWorkerThread` 并清理 `ThreadLocal`；把 `common.parallelism` 设为 0 只适用于调用者帮助的树形/`CountedCompleter` 场景，需要异步路径时代码会通过 `asyncCommonPool` 把并行度兜底为 2。
- **`asyncMode` 不是“更快”的开关**：它把本地队列从 LIFO 改为 FIFO，适合事件式、不 join 的任务；递归分治任务用默认 LIFO 更有局部性。两种模式下窃取端都在 `base` 端，FIFO 会增加 owner 与窃取者的争用。
- **线程数上限与资源耗尽**：`parallelism` 和总线程数上限 32767；超过 `maximumPoolSize`（或 `maxSpares + parallelism`）且 `saturate` 未返回 true 时，阻塞补偿会抛 `RejectedExecutionException`。队列扩容失败也可能在后续 `push` 时抛 `RejectedExecutionException("Queue capacity exceeded")`，异常可能被 `trySetException` 记录在任务里，而不是立刻在提交线程抛出。
- **`shutdown` 与延迟任务策略**：`shutdown()` 后不再接受外部任务，池在静默且尚有延迟任务完成前不会终止；周期任务在 `shutdown` 后不再重复执行。希望关闭时取消所有未到期任务，调用 `cancelDelayedTasksOnShutdown()`；需要无条件停止则用 `shutdownNow()`。`getQueuedTaskCount()` 只统计 worker 队列且不含未到期延迟任务，监控时要配合 `getQueuedSubmissionCount()` 与 `getDelayedTaskCount()` 一起看。
- **异常与完成竞争**：任务只能完成一次，`setDone`/`trySetCancelled`/`trySetThrown` 竞争同一个 `status`；竞争失败的异常可能留在 `aux` 中但不会被报告。统计和监控应以任务的最终状态为准，不要依赖“曾经抛过的异常一定能在 `getException()` 看到”。

## Links

- [Concurrency](/docs/CS/Java/JDK/Concurrency/Concurrency.md)
- [ThreadPoolExecutor](/docs/CS/Java/JDK/Concurrency/ThreadPoolExecutor.md)
- [Future](/docs/CS/Java/JDK/Concurrency/Future.md)
- [CompletableFuture](/docs/CS/Java/JDK/Concurrency/CompletableFuture.md)
- [VirtualThread](/docs/CS/Java/JDK/Concurrency/VirtualThread.md)
- [StructuredTaskScope](/docs/CS/Java/JDK/Concurrency/StructuredTaskScope.md)
- [Thread](/docs/CS/Java/JDK/Concurrency/Thread.md)
- [AQS](/docs/CS/Java/JDK/Concurrency/AQS.md)

## References

1. [A Java Fork/Join Framework - Doug Lea](http://gee.cs.oswego.edu/dl/papers/fj.pdf)
2. [JDK 25 ForkJoinPool.java 源码（jdk-25.0.5-ga）](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/java.base/share/classes/java/util/concurrent/ForkJoinPool.java)
3. [JDK 25 ForkJoinTask.java 源码（jdk-25.0.5-ga）](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/java.base/share/classes/java/util/concurrent/ForkJoinTask.java)
4. [Chase 与 Lev：Dynamic Circular Work-Stealing Deque](http://research.sun.com/scalable/pubs/index.html)
