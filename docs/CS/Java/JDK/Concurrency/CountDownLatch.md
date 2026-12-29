## Introduction

`CountDownLatch` 是一种**一次性、倒计数门闩**同步辅助类：它用一个整数计数初始化，`await` 阻塞调用线程直到计数被 `countDown` 减到 0；计数归零后所有当前与后续的 `await` 都会立即返回，计数本身无法重置。常见用法是“开闸（gate）”和“汇聚（join）”：前者用 `new CountDownLatch(1)` 让一组线程在起点等待，驱动线程 `countDown()` 后同时放行；后者用 `new CountDownLatch(N)` 让协调线程等待 N 个 worker 各完成一次动作。

`countDown()` **不会阻塞调用者**：它只负责递减计数，并在把计数从 1 减到 0 的那一次唤醒所有等待线程。因此“所有 worker 完成”与“协调线程继续”之间只有一个单向的完成信号，不要求 `countDown` 的线程等待别人。

![CountDownLatch 架构：AQS state 倒计数与共享等待队列](./img/countdownlatch-architecture-sketch.svg)

<p style="text-align: center;">图 1. CountDownLatch 架构：CountDownLatch 只持有 final Sync（AQS 子类），剩余次数存储在 AQS 的 volatile int state 中；tryAcquireShared 在 state==0 时返回 1、否则返回 -1；tryReleaseShared 通过 CAS 将 state 减 1，仅当 nextc==0 时返回 true；所有 await 未命中时作为 SharedNode 进入 FIFO 队列并 park；state 归零时 releaseShared 调 signalNext(head)，再由新 head 的 signalNextIfShared 级联唤醒；内存可见性来自 volatile state 的写读与 CAS 的 happens-before 传递</p>

类声明与核心 API 都围绕 `Sync` 转发，JDK 25 源码：

```java
public class CountDownLatch {
    private static final class Sync extends AbstractQueuedSynchronizer {
        private static final long serialVersionUID = 4982264981922014374L;

        Sync(int count) {
            setState(count);
        }

        int getCount() {
            return getState();
        }

        protected int tryAcquireShared(int acquires) {
            return (getState() == 0) ? 1 : -1;
        }

        protected boolean tryReleaseShared(int releases) {
            // Decrement count; signal when transition to zero
            for (;;) {
                int c = getState();
                if (c == 0)
                    return false;
                int nextc = c - 1;
                if (compareAndSetState(c, nextc))
                    return nextc == 0;
            }
        }
    }

    private final Sync sync;

    public CountDownLatch(int count) {
        if (count < 0) throw new IllegalArgumentException("count < 0");
        this.sync = new Sync(count);
    }

    public void await() throws InterruptedException {
        sync.acquireSharedInterruptibly(1);
    }

    public boolean await(long timeout, TimeUnit unit)
        throws InterruptedException {
        return sync.tryAcquireSharedNanos(1, unit.toNanos(timeout));
    }

    public void countDown() {
        sync.releaseShared(1);
    }

    public long getCount() {
        return sync.getCount();
    }

    public String toString() {
        return super.toString() + "[Count = " + sync.getCount() + "]";
    }
}
```

几个直接来自源码的事实：

- `CountDownLatch` 自身没有 `lock`、`Condition` 或额外同步块，所有同步动作全部委托给 `Sync`；
- 计数存在 AQS 的 `state` 中，`Sync(int count)` 通过 `setState(count)` 初始化，`getCount()` 返回 `getState()`；
- `tryAcquireShared` 只读 `getState()`，**不会修改 state**：返回 `1` 表示已归零且后继共享获取也可能成功，返回 `-1` 表示计数未到 0；
- `tryReleaseShared` 用 CAS 循环把 state 减 1，返回 `nextc == 0`：只有把计数减到 0 的那次 `countDown()` 返回 `true`，其余情况返回 `false`；
- `countDown()` 到 `state == 0` 后返回 `false` 的路径是静默 no-op，不加锁、不抛异常、不会让 state 变成负数；
- `CountDownLatch` 不实现 `Serializable`（`Sync` 继承 AQS 自带 `serialVersionUID` 只是序列化相关遗留字段）。

## await

`await()` 的实际路径：

```java
public void await() throws InterruptedException {
    sync.acquireSharedInterruptibly(1);
}
```

`await()` 的语义由 AQS 的 `acquireSharedInterruptibly(1)` 完成，JDK 25 中的实现非常短：

```java
// AbstractQueuedSynchronizer
public final void acquireSharedInterruptibly(int arg)
    throws InterruptedException {
    if (Thread.interrupted() ||
        (tryAcquireShared(arg) < 0 &&
         acquire(null, arg, true, true, false, 0L) < 0))
        throw new InterruptedException();
}
```

把它拆成三种情况：

1. **入口中断检查最先执行**：`Thread.interrupted()` 读取并清除当前线程中断标志；如果进入 `await()` 时中断位已经置位，无论计数是否已经归零，都直接抛出 `InterruptedException`。
2. **计数已归零**：`tryAcquireShared(1)` 读取 `state == 0` 返回 `1`，不是负值，`await()` 直接返回，不入队、不 park。
3. **计数大于 0**：`tryAcquireShared` 返回 `-1`，进入 AQS 统一入口 `acquire(null, 1, true, true, false, 0L)`（共享、可中断、非定时、deadline 0）；如果返回负值（被中断取消）则抛出 `InterruptedException`，否则表示成功获取，正常返回（`await()` 是 `void`，内部 `acquire` 返回 `1` 被忽略）。

### Timed await

带超时版本：

```java
public boolean await(long timeout, TimeUnit unit)
    throws InterruptedException {
    return sync.tryAcquireSharedNanos(1, unit.toNanos(timeout));
}
```

AQS 的 JDK 25 实现：

```java
public final boolean tryAcquireSharedNanos(int arg, long nanosTimeout)
    throws InterruptedException {
    if (!Thread.interrupted()) {
        if (tryAcquireShared(arg) >= 0)
            return true;
        if (nanosTimeout <= 0L)
            return false;
        int stat = acquire(null, arg, true, true, true,
                           System.nanoTime() + nanosTimeout);
        if (stat > 0)
            return true;
        if (stat == 0)
            return false;
    }
    throw new InterruptedException();
}
```

检查顺序与边界：

1. `Thread.interrupted()` 先读并清标志；已中断直接跳过整个 `if`，抛出 `InterruptedException`（即使 `state == 0`）；
2. 未中断时先 `tryAcquireShared(arg) >= 0`：`state == 0` 立即返回 `true`，不关心 `nanosTimeout` 是否已经 `<= 0`；
3. 计数非 0 且 `nanosTimeout <= 0L`：立即返回 `false`，不等待；
4. 否则调用 `acquire(null, arg, true, true, true, System.nanoTime() + nanosTimeout)`，把 `timed = true`、`time = deadline` 传入统一 `acquire`：
   - `stat > 0` → 返回 `true`；
   - `stat == 0` → 超时取消，返回 `false`；
   - `stat < 0` → 抛出 `InterruptedException`。

注意一个容易忽略的细节：`await(timeout, unit)` 返回 `false` 的准确含义是**在超时前没有获取到（没有观察到 state 归零并成功取得）**，严格说并不保证方法返回的那一刻 state 仍大于 0——如果 `countDown` 恰好在 deadline 附近完成，`acquire` 的定时分支可能已经因 `time - System.nanoTime() <= 0L` 退出，不会再检查一次 state。需要确认最终状态时应在超时后调用 `getCount()` 或重新 `await()`。

### Full AQS acquire Loop in await

JDK 25 中共享/独占、可中断/不可中断、定时/非定时 acquire 共用同一个 `acquire(node, arg, shared, interruptible, timed, time)`。这是本仓库 [AQS Shared](/docs/CS/Java/JDK/Concurrency/AQS.md?id=shared) 与旧教程差异最大的地方。`CountDownLatch.await()` 路径上调用参数是：

```text
acquire(null, 1, shared=true, interruptible=true, timed=false, time=0L)
```

核心循环（节选，省略异常转抛细节）：

```java
final int acquire(Node node, int arg, boolean shared,
                  boolean interruptible, boolean timed, long time) {
    Thread current = Thread.currentThread();
    byte spins = 0, postSpins = 0;   // retries upon unpark of first thread
    boolean interrupted = false, first = false;
    Node pred = null;

    for (;;) {
        if (!first && (pred = (node == null) ? null : node.prev) != null &&
            !(first = (head == pred))) {
            if (pred.status < 0) {
                cleanQueue();           // predecessor cancelled
                continue;
            } else if (pred.prev == null) {
                Thread.onSpinWait();    // ensure serialization
                continue;
            }
        }
        if (first || pred == null) {
            boolean acquired;
            try {
                if (shared)
                    acquired = (tryAcquireShared(arg) >= 0);
                else
                    acquired = tryAcquire(arg);
            } catch (Throwable ex) {
                cancelAcquire(node, interrupted, false);
                throw ex;
            }
            if (acquired) {
                if (first) {
                    node.prev = null;
                    head = node;
                    pred.next = null;
                    node.waiter = null;
                    if (shared)
                        signalNextIfShared(node);
                    if (interrupted)
                        current.interrupt();
                }
                return 1;
            }
        }

        Node t;
        if ((t = tail) == null) {                // initialize queue
            if (tryInitializeHead() == null)
                return acquireOnOOME(shared, arg);
        } else if (node == null) {               // allocate; retry before enqueue
            try {
                node = (shared) ? new SharedNode() : new ExclusiveNode();
            } catch (OutOfMemoryError oome) {
                return acquireOnOOME(shared, arg);
            }
        } else if (pred == null) {               // try to enqueue
            node.waiter = current;
            node.setPrevRelaxed(t);              // avoid unnecessary fence
            if (!casTail(t, node))
                node.setPrevRelaxed(null);       // back out
            else
                t.next = node;
        } else if (first && spins != 0) {
            --spins;
            Thread.onSpinWait();
        } else if (node.status == 0) {
            node.status = WAITING;               // enable signal and recheck
        } else {
            spins = postSpins = (byte)((postSpins << 1) | 1);
            try {
                long nanos;
                if (!timed)
                    LockSupport.park(this);
                else if ((nanos = time - System.nanoTime()) > 0L)
                    LockSupport.parkNanos(this, nanos);
                else
                    break;
            } catch (Error | RuntimeException ex) {
                cancelAcquire(node, interrupted, interruptible);
                throw ex;
            }
            node.clearStatus();
            if ((interrupted |= Thread.interrupted()) && interruptible)
                break;
        }
    }
    return cancelAcquire(node, interrupted, interruptible);
}
```

读法：

- **先尝试，再入队**：`first || pred == null` 成立时调用 `tryAcquireShared(arg)`（共享模式取 `>= 0` 为成功）。如果计数已是 0，本线程直接返回 `1`，无须分配节点；如果已经排队且成为 `head == pred` 的队首，也在这里重试，归零时就能成功退出。
- **成为新 head 时传播**：成功且 `first` 为 true 时，把自己设为新 `head`，断开旧头指针，清空 `waiter`，共享模式下调用 `signalNextIfShared(node)`，然后返回 `1`。
- **队列未初始化**：`tail == null` 时先 `tryInitializeHead()` 创建一个 dummy head；OOM 时退回 `acquireOnOOME` 自旋退避，不直接抛 OOM。
- **延迟分配与入队**：只有确定要等待后才 `new SharedNode()`（CountDownLatch 走 `shared == true` 分支）；第一次 CAS 失败会 `setPrevRelaxed(null)` 回退，下轮重试。
- **唤醒后的自旋**：`spins` / `postSpins` 让小自旋若干次，减少刚被 unpark 的队首重新 park 的抖动；之后 `node.status == 0` 时设为 `WAITING` 再重试，确保 signal 不会在 park 之前丢失；最后才 `LockSupport.park(this)` 或 `parkNanos(this, nanos)`。
- **中断**：每次 park 返回后清 `status`，并执行 `interrupted |= Thread.interrupted()`（读取并清除中断位）；如果 `interruptible == true`，跳出循环，由 `cancelAcquire(node, interrupted, interruptible)` 取消节点并返回负值 `CANCELLED`（`0x80000000`），最终使 `acquireSharedInterruptibly` / `tryAcquireSharedNanos` 抛出 `InterruptedException`。
- **定时**：`timed == true` 时计算 `time - System.nanoTime()`，大于 0 才 `parkNanos`；否则 `break`，由 `cancelAcquire` 返回 `0`，使 `tryAcquireSharedNanos` 返回 `false`。
- `node.clearStatus()` 在 park 返回后清除等待状态；`cancelAcquire` 摘链时会把 `status` 设成 `CANCELLED` 并调用 `cleanQueue()`，必要的话唤醒后继节点，避免取消者造成唤醒链断裂。

### cancelAcquire

```java
private int cancelAcquire(Node node, boolean interrupted,
                          boolean interruptible) {
    if (node != null) {
        node.waiter = null;
        node.status = CANCELLED;
        if (node.prev != null)
            cleanQueue();
    }
    if (interrupted) {
        if (interruptible)
            return CANCELLED;
        else
            Thread.currentThread().interrupt();
    }
    return 0;
}
```

对 `CountDownLatch.await()` 而言 `interruptible == true`：被中断时返回 `CANCELLED`（negative），`await()` 抛出 `InterruptedException`，且中断状态已经被 `Thread.interrupted()` 清除（与 Javadoc 一致）。未中断的超时返回 `0`，`await(timeout)` 返回 `false`。`node.prev == null` 表示节点尚未入队或本来就是 head 之外的状态，不需要执行 `cleanQueue()`。

## countDown

`countDown()` 只有一行委托：

```java
public void countDown() {
    sync.releaseShared(1);
}
```

AQS 的 `releaseShared` 在 JDK 25 中极其精简：

```java
public final boolean releaseShared(int arg) {
    if (tryReleaseShared(arg)) {
        signalNext(head);
        return true;
    }
    return false;
}
```

与 `CountDownLatch` 的 `tryReleaseShared` 合起来看：

```java
protected boolean tryReleaseShared(int releases) {
    for (;;) {
        int c = getState();
        if (c == 0)
            return false;
        int nextc = c - 1;
        if (compareAndSetState(c, nextc))
            return nextc == 0;
    }
}
```

四种状态变化：

| 调用时 `state` | CAS 结果 | `tryReleaseShared` 返回 | `releaseShared` 行为 |
| :-- | :-- | :-- | :-- |
| `c > 1` | `c → c-1` 成功 | `false` | 不做唤醒，直接返回 `false` |
| `c == 1` | `1 → 0` 成功 | `true` | 调 `signalNext(head)`，返回 `true` |
| `c == 0` | 不 CAS，直接返回 | `false` | 不做任何事，返回 `false` |
| CAS 竞争失败 | 重读 `c` 继续循环 | 取决于最新值 | 只有把 `1` 变 `0` 的调用者会触发唤醒 |

注意 `countDown()` 的 `void` 签名忽略了 `releaseShared` 的返回值；即使返回 `false`（计数仍大于 0，或已经为 0）也不影响调用者。`countDown()` 不阻塞、不等待其他等待者、不检查是否还有线程在等待；它只做一次 CAS 递减。

### Shared Propagation: signalNext and signalNextIfShared

AQS 队列唤醒依赖两个静态方法：

```java
private static void signalNext(Node h) {
    Node s;
    if (h != null && (s = h.next) != null && s.status != 0) {
        s.getAndUnsetStatus(WAITING);
        LockSupport.unpark(s.waiter);
    }
}

private static void signalNextIfShared(Node h) {
    Node s;
    if (h != null && (s = h.next) != null &&
        (s instanceof SharedNode) && s.status != 0) {
        s.getAndUnsetStatus(WAITING);
        LockSupport.unpark(s.waiter);
    }
}
```

`releaseShared` 只调用一次 `signalNext(head)` 唤醒队首等待者；**后续全部等待者靠被唤醒线程自己在 `acquire` 成功成为新 head 时调用 `signalNextIfShared(node)` 接力唤醒**。对 `CountDownLatch` 来说：

- 所有通过 `await` 入队的节点都是 `SharedNode`（`acquire` 中 `shared == true` 时 `new SharedNode()`）；
- 第一个等待者被 `releaseShared` 的 `signalNext(head)` 唤醒后，在 `acquire` 循环里重新执行 `tryAcquireShared`，此时 `state == 0` 返回 `1`，成功成为新 head；
- 成为新 head 时调用 `signalNextIfShared(node)` 唤醒下一个 `SharedNode`；下一个醒来后同理，直到队尾；因此所有等待者在同一次归零后被依次放行。

这也解释了 `tryAcquireShared` 返回值约定的意义：返回 `1`（正数）而不是 `0`，明确告诉 AQS “本次成功后，后面等待的共享获取者也应检查并传播唤醒”；`-1` 表示失败需排队。`CountDownLatch` 的 state 一旦为 0 永远为 0，因此队首成功后每个后继都能成功，形成完整的放行链。

![CountDownLatch 归零唤醒与共享节点级联传播](./img/countdownlatch-release-propagation-sketch.svg)

<p style="text-align: center;">图 2. 归零唤醒与传播：state 从 3 递减到 2、1 时 tryReleaseShared 均返回 false，不调用 signalNext；只有最后一次 1→0 的 CAS 返回 true，releaseShared 调 signalNext(head) 唤醒队首 A；A 重新进入 acquire 循环，发现 state==0 并尝试成功成为新 head，随后调用 signalNextIfShared(A) 唤醒 B；B→C 依次接替 head，直到后继为 null；若等待者被中断或超时，cancelAcquire 把节点标为 CANCELLED、cleanQueue 摘链并在必要时 signalNext(p)，避免唤醒链断裂</p>

### Interruption, Timeout, and Cancellation Paths

- **入队前中断**：`acquireSharedInterruptibly` / `tryAcquireSharedNanos` 一进入就调用 `Thread.interrupted()`，为 true 直接抛 `InterruptedException`，不入队；中断标志被清除。
- **等待中被中断**：`acquire` 在 park 返回后执行 `interrupted |= Thread.interrupted()`；`interruptible == true` 时 break，调用 `cancelAcquire(node, interrupted=true, interruptible=true)`，节点标记 `CANCELLED`，`cleanQueue()` 解除链并尽量减少对后续节点的影响，返回值 `CANCELLED` 是负数，外层抛 `InterruptedException`。
- **超时**：`timed == true` 且 `time - System.nanoTime()` 不再为正时 break，`cancelAcquire` 在未中断时返回 `0`，`tryAcquireSharedNanos` 返回 `false`。
- **取消不影响其他等待者**：`cleanQueue()` 会摘除被取消节点，并在必要时 `signalNext(p)` 唤醒下一个合法等待者；因此即使队首等待者因中断/超时退出，后面的等待者仍能被归零事件或前驱唤醒。

## JDK 25 AQS Path

JDK 8 时代流传最广的 AQS 共享模式实现包含 `doAcquireShared`、`doAcquireSharedInterruptibly`、`doAcquireSharedNanos`、`setHeadAndPropagate`、`doReleaseShared` 与 `PROPAGATE = -3` 状态位；JDK 25 源码中这些方法和状态位已经不存在：

| 旧教程（JDK 8 风格） | JDK 25 当前源码 |
| :-- | :-- |
| `doAcquireShared` / `doAcquireSharedInterruptibly` / `doAcquireSharedNanos` | 统一为 `acquire(node, arg, shared, interruptible, timed, time)`，共享获取通过 `shared == true` 区分 |
| `setHeadAndPropagate` | `acquire` 成功且 `first` 时设置 `head = node`，共享模式下调用 `signalNextIfShared(node)` |
| `doReleaseShared` 循环传播 | `releaseShared` 只调用一次 `signalNext(head)`；后续由被唤醒者成为新 head 时继续 `signalNextIfShared` |
| `Node.waitStatus` 与 `SIGNAL(-1)`、`PROPAGATE(-3)`、`CONDITION(-2)` | `Node.status` 与 `WAITING = 1`、`CANCELLED = 0x80000000`、`COND = 2`；`PROPAGATE` 已删除 |
| 共享/独占节点都靠状态位表达 | 显式 `SharedNode` / `ExclusiveNode` 子类，`signalNextIfShared` 直接用 `instanceof SharedNode` 判断后继类型 |

`tryAcquireSharedNanos` 的旧写法（`return tryAcquireShared(arg) >= 0 || doAcquireSharedNanos(...)`）也不再成立：JDK 25 返回 `int stat = acquire(...)`，再按 `stat > 0`、`stat == 0`、`stat < 0` 分别映射为成功、超时、中断。阅读 `CountDownLatch.md` 时，`CountDownLatch.java` 自身几乎保持 JDK 5 的简洁实现不变，变化主要在 AQS 底座；遇到旧文章里的方法名应以当前 [AQS](/docs/CS/Java/JDK/Concurrency/AQS.md) 源码为准。

## Memory Consistency

`AQS` 的同步状态 `state` 是 `volatile int`（`getState()` 是 volatile 读，`compareAndSetState()` 通过 `VarHandle` CAS，具备 volatile 写语义；AQS 注释也说明 `head`、`tail`、`state` 使用 full volatile 访问和 CAS）。`CountDownLatch` 的内存可见性保证是：

> 在计数归零之前，某线程调用 `countDown()` 之前的操作 happen-before 另一线程从对应 `await()` 成功返回之后的操作。

拆开看这条 happens-before 链：

1. 每个 worker 线程在自己的 `countDown()` 之前完成业务写操作（例如填充结果数组、写共享变量）；
2. 该线程执行 `tryReleaseShared` 的 `compareAndSetState(c, nextc)` 成功，对 volatile `state` 形成一次写（CAS 的读-改-写包含 volatile 写语义）；
3. 多个线程对同一个 volatile 变量 `state` 的 CAS 按修改顺序排序，最后一次把 `state` 写成 `0` 的 CAS 之前，所有更早的 CAS 在同步顺序上先于它；
4. `await()` 内部的 `tryAcquireShared` 调用 `getState()` 读到 `0`，这是一次 volatile 读，看到最后一次写；
5. 由 volatile 写 happens-before 后续读，以及程序次序传递性：各 worker 在 `countDown()` 前的操作 → 各自 CAS 写 → 归零写 → 主线程 `getState()` 读 → `await()` 返回后的操作，构成完整的 happens-before。

实践含义：

- **正向保证**：worker 在 `countDown()` 之前写入的结果，协调线程在 `await()` 返回后一定能看到；这是 CountDownLatch 能作为“发布结果”同步点的根本原因。
- **反向不保证**：协调线程在 `await()` 返回之后写的数据，如果没有其他同步，不保证被已经结束或还在运行的 worker 看到；不要假设 `await()` 返回能反向影响 worker 的可见性。
- **计数归零之后才加入的等待者**：其 `tryAcquireShared` 读取到 `state == 0`，同样与最后一次写形成 synchronizes-with，因此也能看到所有 `countDown()` 前的写操作。
- **只是同步点，不是锁**：`CountDownLatch` 不保护临界区，多个 worker 并发写同一个非线程安全结构仍需互斥/并发容器/结果队列；`await()` 只负责在“全部完成”与“主线程继续”之间建立顺序。

## Example

### Two-Phase Opening + Rendezvous

下面示例用一个 `startSignal(1)` 作为开闸信号、一个 `doneSignal(N)` 作为完成信号；每个 worker 无论正常结束还是异常退出都在 `finally` 中 `countDown()`，避免协调线程永久等待：

```java
class Driver {
    void run(int n) throws InterruptedException {
        CountDownLatch startSignal = new CountDownLatch(1);
        CountDownLatch doneSignal = new CountDownLatch(n);
        ExecutorService pool = Executors.newFixedThreadPool(n);
        try {
            for (int i = 0; i < n; i++) {
                final int id = i;
                pool.execute(() -> {
                    try {
                        startSignal.await();
                        doWork(id);
                    } catch (InterruptedException e) {
                        Thread.currentThread().interrupt();
                    } catch (RuntimeException e) {
                        log(id, e); // 捕获异常，避免静默丢失
                    } finally {
                        doneSignal.countDown();
                    }
                });
            }

            // 可选：等所有 worker 都进入 await(startSignal)，减少启动偏差
            // readySignal.await();
            startSignal.countDown();   // 开闸：一次放行所有等待者
            doneSignal.await();        // 等 N 个 worker 全部完成
            collectResults();
        } finally {
            pool.shutdownNow();
        }
    }
}
```

要点：

- `startSignal.countDown()` 只调用一次（计数为 1）；如果写成循环调用 N 次，第一次之后就是 no-op，仍然只放行一次；
- `doneSignal` 的计数必须与 worker 数量严格匹配：少一次 `countDown` 会永久阻塞，多一次 `countDown` 在到 0 后被忽略，不会出错但说明计数设计可能有误；
- worker 内必须 `finally { doneSignal.countDown(); }`，否则 `doWork` 抛出的异常会跳过递减，导致 `await()` 卡死；
- 异常/结果不会通过 `CountDownLatch` 传递——它只发信号。需要拿到结果或异常时，用 `Future`、`CompletableFuture`、`ExecutorService.invokeAll` 或 `StructuredTaskScope` 汇聚；
- 需要超时保护时用 `if (!doneSignal.await(3, TimeUnit.SECONDS)) { ... }`；注意超时后仍需取消任务并处理共享状态，不能假设 worker 已停止。

### Typical Misuse of a One-Shot Barrier

```java
// 错误：想用同一个 latch 做两轮同步
CountDownLatch latch = new CountDownLatch(2);
for (int round = 0; round < 2; round++) {
    workerA.countDown();
    workerB.countDown();
    latch.await(); // 第一轮后 count 已为 0；第二轮 await 直接返回，失去同步语义
}
```

`state` 不会重置，第二轮 `await()` 因为 state 已经是 0 而立即返回。需要重复使用的栅栏换成 [CyclicBarrier](/docs/CS/Java/JDK/Concurrency/CyclicBarrier.md)（固定 parties、可 reset、自动进入下一代）或 [Phaser](/docs/CS/Java/JDK/Concurrency/Phaser.md)（多阶段、可动态注册/注销参与者）。

## Comparison and Alternatives

| 工具 | 参与模型 | 计数/许可是否可复用 | `await`/等待方是否互相等待 | 典型场景 |
| :-- | :-- | :-- | :-- | :-- |
| **CountDownLatch** | 计数 N，事件驱动；`countDown` 方不等待，`await` 方等待 | **不可复用**，到 0 永久打开 | 否，等待方只等计数归零 | 启动闸门、N 个任务全部完成、一次性事件汇合 |
| **CyclicBarrier** | 固定 N 方互相等待 | 可复用（自动/手动 reset） | 是，最后到达者触发屏障动作后所有人继续 | 多线程分批计算，每批结束后同步再进下一批 |
| **Phaser** | 多个 phase，可动态 register/deregister | 可复用，多代 | 类似栅栏但支持多阶段与分层 | 多阶段任务、变长阶段、树形合并 |
| **Semaphore** | 许可池，acquire/release | 可复用，许可数可增可减 | 否，只有许可不足才等待 | 限流、对象池、并发度控制 |
| **CompletableFuture.allOf** | N 个异步阶段 | 一次性 returned future，但组合子可继续链式编排 | 由 `allOf` 返回的新阶段等待全部完成 | 需要结果/异常汇聚、异步流水线 |
| **StructuredTaskScope** | 结构化任务组 | 作用域内 fork/join，异常可取消兄弟任务 | `join` 等待子任务 | 虚拟线程结构化并发、可取消的并行子任务 |

选择建议：

- 只是“等 N 件事各发生一次，之后不再重置” → `CountDownLatch` 最直接；
- N 个线程要互相等齐再一起继续，并且会重复多轮 → `CyclicBarrier`，不要用两个 latch 硬拼；
- 需要动态增减参与者、多阶段推进 → `Phaser`；
- 需要资源配额反复获取/释放 → `Semaphore`；
- 需要获得子任务返回值、异常传播、自动取消、结果组合 → `CompletableFuture` 或 `StructuredTaskScope`，`CountDownLatch` 只提供计数信号，不负责结果与取消语义。

## Summary

- `CountDownLatch` 是基于 AQS 共享模式的**一次性倒计数门闩**；`Sync` 将计数存于 AQS 的 volatile `state`，`tryAcquireShared` 在 `state == 0` 时返回 `1`，否则返回 `-1`；`tryReleaseShared` 用 CAS 将 state 减 1，且仅当 `nextc == 0` 时返回 `true`。
- `await()` 委托 `acquireSharedInterruptibly(1)`，`await(timeout)` 委托 `tryAcquireSharedNanos(1, nanos)`；JDK 25 中二者共享统一的 `acquire(node, arg, shared, interruptible, timed, time)` 状态机；入口先 `Thread.interrupted()` 再判断 state，入口中断优先于已归零。
- 等待者入队为 `SharedNode`，在 `LockSupport.park` / `parkNanos` 挂起；归零时 `releaseShared` 调 `signalNext(head)` 唤醒队首，被唤醒者成为新 head 时调用 `signalNextIfShared` 依次传播，放行全部共享等待者。
- 被中断/超时的等待者通过 `cancelAcquire` 标为 `CANCELLED` 并由 `cleanQueue` 摘链，不阻断其他等待者的唤醒链；中断抛出 `InterruptedException` 且清标志，超时返回 `false`。
- 内存语义由 AQS volatile `state` 的 CAS 写与 `getState()` 读保证：所有 `countDown()` 之前的操作 happen-before 所有成功返回的 `await()` 之后的操作；反向与其他共享状态仍需显式同步。
- `state` 只减不增、无 `reset()`；计数 0 合法且所有等待立即通过；`getCount()`/`toString()` 仅用于调试观测。需要循环使用选 `CyclicBarrier`/`Phaser`，需要结果与异常编排选 `CompletableFuture`/`StructuredTaskScope`。

## Pitfalls Checklist

1. **`countDown()` 必须放在 `finally`**：worker 在 `countDown()` 之前抛异常会跳过递减，`await()` 永久阻塞；尤其不要把 `countDown()` 写在 `try` 尾部而没有 `finally` 保护。
2. **计数必须与事件数严格一致**：少调用一次永久等待；多调用在 state 到 0 后是 no-op，不报错但可能掩盖逻辑错误。构造参数 `count < 0` 抛 `IllegalArgumentException`，`count == 0` 合法且所有 `await` 立即成功。
3. **once-shot 不可重置**：`state` 只减不增；归零后复用同一个 latch 做多轮同步不会阻塞，第二轮 `await` 立即返回。需要重复栅栏用 [CyclicBarrier](/docs/CS/Java/JDK/Concurrency/CyclicBarrier.md) 或 [Phaser](/docs/CS/Java/JDK/Concurrency/Phaser.md)。
4. **`countDown()` 不阻塞**：调用者不会等待其他线程；需要“各方互相等齐”时应使用 Barrier，不要误用 CountDownLatch 做多线程会合。
5. **`countDown()` 可以先于 `await()`**：同步不要求 await 先到；只要最终 state 到 0，后到的 `await()` 直接成功。不要用“先 await 再 countDown”的顺序假设来设计协议。
6. **不要用 `getCount()` 轮询代替 `await()`**：`getCount()` 只是调试/测试用的瞬时快照，自旋轮询浪费 CPU 且不建立内存可见性；用 `await` / `await(timeout)`。
7. **中断状态处理**：`await()` 入口中断优先于“计数已归零”，即使 latch 已打开，进入时中断位已置位也会抛 `InterruptedException` 并清标志；catch 后若当前层不继续向上传播中断，应恢复 `Thread.currentThread().interrupt()`。
8. **超时返回 `false` 不等于 state 一定非 0**：`tryAcquireSharedNanos` 在 deadline 附近可能先退出等待而不再检查状态；超时后应根据业务用 `getCount()` 或再次 `await()` 确认，并取消/清理任务。
9. **`await(timeout)` 的 `timeout <= 0` 行为**：若 state 已为 0 返回 `true`，否则返回 `false` 且不等待；不是参数错误，也不会抛异常。
10. **必须处理等待者中断/取消**：中断或超时的节点会 `cancelAcquire` 标 `CANCELLED` 并摘链；其他等待者不会因此失联，但业务要处理退出后的共享状态和任务取消，不能假设 `await` 返回都代表计数已归零。
11. **内存可见性只覆盖 countDown 之前**：worker 在 `countDown()` 前的写对 `await()` 成功返回后的读可见；`await()` 返回后的写不会自动让 worker 可见，共享可变数据仍要锁或并发容器，结果发布需要额外同步/并发安全结构。
12. **不要在虚拟线程场景滥用大量等待线程**：CountDownLatch 的阻塞点是 `LockSupport.park`，虚拟线程可以正常使用；但如果目标是任务汇聚/取消/异常传播，优先 `CompletableFuture`、`ExecutorService.invokeAll` 或 `StructuredTaskScope`，而不是手工创建大量虚拟线程再 `await`。
13. **异常/结果不会被 latch 传播**：CountDownLatch 只统计次数，不保存结果和异常；worker 异常必须单独捕获记录，否则 `await()` 正常返回但业务结果可能缺失。
14. **不要把 `CountDownLatch` 当锁或信号量**：它没有所有权的概念，任何线程都可以 `countDown()`；不能释放后重新获取，不保护临界区；需要互斥用 [ReentrantLock](/docs/CS/Java/JDK/Concurrency/ReentrantLock.md)，需要许可池用 [Semaphore](/docs/CS/Java/JDK/Concurrency/Semaphore.md)。
15. **JDK 25 AQS 源码形态不同**：不要按 JDK 8 的 `doAcquireShared*`、`setHeadAndPropagate`、`doReleaseShared`、`PROPAGATE` 去理解或搜索当前实现；它们已统一到 `acquire(...)` + `signalNext` / `signalNextIfShared` + `SharedNode` 模型。

## Links

- [Concurrency](/docs/CS/Java/JDK/Concurrency/Concurrency.md)
- [AQS](/docs/CS/Java/JDK/Concurrency/AQS.md?id=shared)
- [CyclicBarrier](/docs/CS/Java/JDK/Concurrency/CyclicBarrier.md)
- [Phaser](/docs/CS/Java/JDK/Concurrency/Phaser.md)
- [Semaphore](/docs/CS/Java/JDK/Concurrency/Semaphore.md)
- [CompletableFuture](/docs/CS/Java/JDK/Concurrency/CompletableFuture.md)

## References

1. [OpenJDK jdk25u: CountDownLatch.java (jdk-25.0.5-ga)](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/java.base/share/classes/java/util/concurrent/CountDownLatch.java)
2. [OpenJDK jdk25u: AbstractQueuedSynchronizer.java (jdk-25.0.5-ga)](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/java.base/share/classes/java/util/concurrent/locks/AbstractQueuedSynchronizer.java)
3. [Java SE 25 API: java.util.concurrent.CountDownLatch](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/CountDownLatch.html)
4. [Java SE 25 API: java.util.concurrent.locks.AbstractQueuedSynchronizer](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/locks/AbstractQueuedSynchronizer.html)
5. [Java SE 25 API: java.util.concurrent Package Memory Visibility](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/package-summary.html#MemoryVisibility)
6. [Doug Lea: The java.util.concurrent Synchronizer Framework](https://gee.cs.oswego.edu/dl/papers/aqs.pdf)