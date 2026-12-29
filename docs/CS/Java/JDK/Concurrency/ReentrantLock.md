## Introduction

`ReentrantLock` 实现了 [Lock](/docs/CS/Java/JDK/Concurrency/Lock.md)，提供与 [synchronized](/docs/CS/Java/JDK/Concurrency/synchronized.md) 相同的互斥与内存可见性（memory visibility）保证：获取它的内存语义等同于进入 `synchronized` 块，释放它的内存语义等同于退出 `synchronized` 块。与内置锁一样，它是**可重入**的：已经持有该锁的线程可以再次获取，每次嵌套获取使重入计数加一，每次释放使其减一。

**为什么需要一个看起来如此接近内置锁的新锁？**

内置锁在多数场景下都能工作，但存在功能层面的限制：无法中断一个阻塞在等锁上的线程，无法在不愿意无限等待的前提下尝试加锁，也无法在与获取锁不同的词法作用域中释放锁。`ReentrantLock` 提供了带超时、可轮询、可中断的获取方式以及多个可绑定的 `Condition` 对象，代价是必须在 `finally` 中显式调用 `unlock()`。标准写法：

```java
class X {
  private final ReentrantLock lock = new ReentrantLock();
  public void m() {
    lock.lock();                 // acquire, block until available
    try {
      // ... method body
    } finally {
      lock.unlock();             // always first statement in finally
    }
  }
}
```

`ReentrantLock` 允许同一线程最多递归持有 `Integer.MAX_VALUE`（2147483647）次；超过该上限时，锁方法会抛出 `Error`（不是 `Exception`）。反序列化得到的锁始终处于未加锁状态。

在 JDK 25 中，`ReentrantLock` 的核心结构是：外层类只持有一个 `private final Sync sync`；`Sync` 继承 `AbstractQueuedSynchronizer`（AQS），把 AQS 的 `state` 解释为**重入计数**，并借助 `AbstractOwnableSynchronizer` 的 `exclusiveOwnerThread` 记录当前持有者。具体获取策略由两个子类 `NonfairSync`（默认）和 `FairSync` 提供。AQS 负责排队、阻塞、唤醒、取消和条件队列，`ReentrantLock` / `Sync` 负责“是否允许立即获得锁”的判定以及重入计数维护。

<div style="text-align: center;">

![ReentrantLock 类结构、Sync 钩子与 AQS 协作](./img/reentrantlock-architecture-sketch.svg)

<p style="text-align: center;">图 1. ReentrantLock 类结构：外层 ReentrantLock 持有 final Sync sync；Sync 继承 AQS，state 表示重入计数，exclusiveOwnerThread 记录持有者；NonfairSync 与 FairSync 分别实现 initialTryLock 与 tryAcquire；Sync 提供 tryLock（永远非公平）、tryRelease、isHeldExclusively、newCondition、readObject 等方法，锁获取/释放通过 AQS 的 acquire/acquireInterruptibly/tryAcquireNanos/release 落到等待队列与 LockSupport.park</p>

</div>

## Class Structure and Fields

按 `jdk-25.0.5-ga` 的 `java.util.concurrent.locks.ReentrantLock` 源码：

```java
public class ReentrantLock implements Lock, java.io.Serializable {
    private static final long serialVersionUID = 7373984872572414699L;
    /** @serial Synchronizer providing all implementation mechanics */
    private final Sync sync;

    abstract static class Sync extends AbstractQueuedSynchronizer {
        private static final long serialVersionUID = -5179523762034025860L;
        // ...
    }

    static final class NonfairSync extends Sync {
        private static final long serialVersionUID = 7316153563782823691L;
        // ...
    }

    static final class FairSync extends Sync {
        private static final long serialVersionUID = -3000897897090466540L;
        // ...
    }
}
```

关键字段与语义：

- **`private final Sync sync`**：所有公开操作都转发给这个同步器；构造后不可替换。`sync` 本身是 `Serializable`，它的 `readObject` 会把反序列化后的 `state` 清 0。
- **AQS `state`（`int`）**：在 `ReentrantLock` 中不是简单的 0/1 布尔值，而是**当前持有线程的嵌套持有次数**。无锁时 `state == 0` 且 `getExclusiveOwnerThread() == null`；持有时 `state >= 1` 且持有者就是当前线程（或某个线程）。
- **`exclusiveOwnerThread`**：继承自 `AbstractOwnableSynchronizer`，通过 `setExclusiveOwnerThread` / `getExclusiveOwnerThread` 读写；AQS 的 `isHeldExclusively()` 被 `ReentrantLock.Sync` 实现为 `getExclusiveOwnerThread() == Thread.currentThread()`。
- **`@ReservedStackAccess`**：`Sync.tryLock`、`Sync.lock`、`Sync.lockInterruptibly`、`Sync.tryLockNanos` 与 `Sync.tryRelease` 上标注了 `jdk.internal.vm.annotation.ReservedStackAccess`（由 HotSpot 识别）。它允许这些锁关键方法在 `StackOverflowError` 触发时使用 JVM 预留的少量栈空间完成加解锁/释放路径，降低栈溢出时锁无法释放的风险；这是 JVM 层优化，不改变 Java 语义，也不能替代 `finally` 中显式 `unlock()`。
- **`serialVersionUID`**：`ReentrantLock`、`Sync`、`NonfairSync`、`FairSync` 各有自己的 `serialVersionUID`；序列化的是外层对象及其 `sync` 字段，AQS 内部队列字段是 `transient`，`Sync.readObject` 再把 `state` 置 0。

## Constructors and Fairness

```java
public ReentrantLock() {
    sync = new NonfairSync();
}

public ReentrantLock(boolean fair) {
    sync = fair ? new FairSync() : new NonfairSync();
}
```

- **默认非公平**：`new ReentrantLock()` 等价于 `new ReentrantLock(false)`，使用 `NonfairSync`。
- **公平模式**：`fair == true` 使用 `FairSync`，在发生争用时倾向让等待最久的线程先获得锁；Javadoc 明确说明公平锁在多线程高争用下吞吐量通常**低于**非公平锁，并且公平性不保证线程调度公平——操作系统仍可抢占持锁线程，某个公平锁线程也可能连续多次重入，而其他线程尚未调度到。
- **公平性只影响部分方法**：`lock()`、`lockInterruptibly()`、`tryLock(timeout, unit)` 走 `initialTryLock()`（`FairSync` 会检查队列），但**无超时 `tryLock()` 不遵守公平性**；它由 `Sync.tryLock()` 实现，只要锁空闲就立即抢占。Javadoc 建议若需要“遵守公平性的非阻塞式尝试”，使用 `tryLock(0, TimeUnit.SECONDS)`（它几乎等价，额外会检测中断）。

## API Delegation to Sync

| `ReentrantLock` 公开方法 | 实际调用 | 说明 |
| :-- | :-- | :-- |
| `lock()` | `sync.lock()` | `initialTryLock()` 失败后 `acquire(1)`；不响应中断 |
| `lockInterruptibly()` | `sync.lockInterruptibly()` | 先检查中断，再 `initialTryLock()`，失败后 `acquireInterruptibly(1)` |
| `tryLock()` | `sync.tryLock()` | 基类 `Sync.tryLock()` 的快路径：空闲 CAS 或重入递增；不检查公平性、不检查中断、不入队 |
| `tryLock(timeout, unit)` | `sync.tryLockNanos(unit.toNanos(timeout))` | 先检查中断，再 `initialTryLock()`，失败后 `tryAcquireNanos(1, nanos)`；超时返回 `false`，中断抛异常 |
| `unlock()` | `sync.release(1)` | `tryRelease(1)` 递减重入计数；归零时才唤醒后继 |
| `newCondition()` | `sync.newCondition()` | 每次创建新的 `AbstractQueuedSynchronizer.ConditionObject` |
| `getHoldCount()` | `sync.getHoldCount()` | 当前线程持有则返回 `state`，否则 0 |
| `isHeldByCurrentThread()` | `sync.isHeldExclusively()` | `getExclusiveOwnerThread() == Thread.currentThread()` |
| `isLocked()` | `sync.isLocked()` | `getState() != 0` |
| `isFair()` | `sync instanceof FairSync` | 构造时的公平性标志 |
| `getOwner()`（protected） | `sync.getOwner()` | `getState() == 0 ? null : getExclusiveOwnerThread()` |
| `hasQueuedThreads()` | `sync.hasQueuedThreads()` | AQS 同步队列非空估计 |
| `hasQueuedThread(Thread)` | `sync.isQueued(thread)` | 给定线程是否在同步队列 |
| `getQueueLength()` | `sync.getQueueLength()` | 同步队列长度估计 |
| `getQueuedThreads()`（protected） | `sync.getQueuedThreads()` | 同步队列线程集合快照 |
| `hasWaiters(Condition)` | `sync.hasWaiters((ConditionObject) condition)` | 校验参数与条件归属后查询条件队列 |
| `getWaitQueueLength(Condition)` | `sync.getWaitQueueLength((ConditionObject) condition)` | 条件队列长度估计 |
| `getWaitingThreads(Condition)`（protected） | `sync.getWaitingThreads((ConditionObject) condition)` | 条件队列线程集合快照 |
| `toString()` | `super.toString()` + `getOwner()` | `[Unlocked]` 或 `[Locked by thread <name>]` |

## lock

### Sync.lock

`lock()` 的入口由 `Sync.lock()` 统一实现：

```java
@ReservedStackAccess
final void lock() {
    if (!initialTryLock())
        acquire(1);
}
```

`initialTryLock()` 是 `Sync` 的抽象方法，由 `NonfairSync` / `FairSync` 各自实现：

- 它必须处理**空闲时首次获取**和**当前线程可重入**两种情况；
- 若返回 `false`，`lock()` 调用 AQS 的 `acquire(1)`。`acquire(1)` 会先调用 `tryAcquire(1)`，失败才把当前线程排入 AQS CLH 变体队列并可能的 `LockSupport.park(this)`；排队期间被中断时，`acquire` 会记录中断状态，成功拿到锁后再用 `Thread.currentThread().interrupt()` 恢复中断标志（`lock()` 不抛 `InterruptedException`）。

```java
// AQS
public final void acquire(int arg) {
    if (!tryAcquire(arg))
        acquire(null, arg, false, false, false, 0L);
}
```

### NonfairSync.initialTryLock

```java
static final class NonfairSync extends Sync {
    final boolean initialTryLock() {
        Thread current = Thread.currentThread();
        if (compareAndSetState(0, 1)) { // first attempt is unguarded
            setExclusiveOwnerThread(current);
            return true;
        } else if (getExclusiveOwnerThread() == current) {
            int c = getState() + 1;
            if (c < 0) // overflow
                throw new Error("Maximum lock count exceeded");
            setState(c);
            return true;
        } else
            return false;
    }
}
```

读法：

1. **无条件 CAS 抢锁**：`compareAndSetState(0, 1)` 不先检查 AQS 队列是否有等待者，因此即使有线程已经在队列中，新来的线程仍可能直接插队成功。这是非公平锁的第一个插队点。
2. **重入**：CAS 失败后若 `getExclusiveOwnerThread() == current`，说明当前线程已经持锁，把 `getState()` 加 1；若 `int` 溢出（`c < 0`，即 `Integer.MAX_VALUE + 1`），抛出 `Error("Maximum lock count exceeded")`，而不是 `ArithmeticException`。
3. **失败返回 false**：交给 `acquire(1)` → `tryAcquire(1)` 再次尝试或入队。

### NonfairSync.tryAcquire

```java
protected final boolean tryAcquire(int acquires) {
    if (getState() == 0 && compareAndSetState(0, acquires)) {
        setExclusiveOwnerThread(Thread.currentThread());
        return true;
    }
    return false;
}
```

`tryAcquire` 的源码注释写明 `Acquire for non-reentrant cases after initialTryLock prescreen`：**它不需要再处理重入**，因为所有会重入的场景在进入 `acquire`/`tryAcquire` 之前已经被 `initialTryLock()` 拦截并成功返回；走到这里的线程是“非当前持有者”。它在 `getState() == 0` 时 CAS 抢锁，因此是非公平锁的第二个插队点（AQS 队列中被唤醒的线程和其他新来线程都可以在 `tryAcquire` 里竞争）。

### FairSync.initialTryLock and tryAcquire

```java
static final class FairSync extends Sync {
    final boolean initialTryLock() {
        Thread current = Thread.currentThread();
        int c = getState();
        if (c == 0) {
            if (!hasQueuedThreads() && compareAndSetState(0, 1)) {
                setExclusiveOwnerThread(current);
                return true;
            }
        } else if (getExclusiveOwnerThread() == current) {
            if (++c < 0) // overflow
                throw new Error("Maximum lock count exceeded");
            setState(c);
            return true;
        }
        return false;
    }

    protected final boolean tryAcquire(int acquires) {
        if (getState() == 0 && !hasQueuedPredecessors() &&
            compareAndSetState(0, acquires)) {
            setExclusiveOwnerThread(Thread.currentThread());
            return true;
        }
        return false;
    }
}
```

差异与细节：

- **锁空闲时的预检查**：公平版本先读 `c = getState()`，当 `c == 0` 时要求 `!hasQueuedThreads()` 才 CAS。`hasQueuedThreads()` 在 JDK 25 AQS 中从 `tail` 向 `head` 遍历并检查节点 `status >= 0`（排除已取消节点），不是旧版简单的 `head != tail`；它表示“当前是否还有活动等待者”。
- **重入不受队列影响**：`else if (getExclusiveOwnerThread() == current)` 分支先于任何队列判断，持有锁的线程再次 `lock()` 总是直接增加重入计数，公平性不会阻止重入。
- **排队路径的精确公平判断**：`tryAcquire` 用 `!hasQueuedPredecessors()` 判断“当前线程是否为队首或无前驱等待者”。AQS 的 `hasQueuedPredecessors()` 在必要时回退调用 `getFirstQueuedThread()` 处理读到的 `next` 为空/不一致的快照，避免在并发 enqueue 期间误判。
- **为什么有两个不同的队列检查**：`initialTryLock()` 在“尚未入队”的快速路径上调 `hasQueuedThreads()`，只关心队列里有没有活动等待者；此时若队列非空，当前线程放弃抢占，交给 `acquire(1)` 入队。`tryAcquire()` 是已经被 AQS 队列管理或重试调用的路径，需要判断有没有“排在自己前面的等待者”，若自己是队首则可以获取；因此用 `hasQueuedPredecessors()`。两者语义相近但调用场景不同，不要把源码中的调用互换。
- **无重入分支**：与 `NonfairSync.tryAcquire` 一样，`FairSync.tryAcquire` 也不再处理重入，重入已在 `initialTryLock()` 解决。

参见 [hasQueuedPredecessors](/docs/CS/Java/JDK/Concurrency/AQS.md?id=hasqueuedpredecessors) 与 [AQS](/docs/CS/Java/JDK/Concurrency/AQS.md)。

### Interrupt Semantics of lock

`lock()` 不响应中断：

- 如果当前线程在调用 `lock()` 前已设置中断标志，`lock()` 不会抛异常，仍会尝试获取锁；拿到后中断标志保持设置。
- 如果线程在 AQS 队列中 `park` 等待时被中断，`LockSupport.park` 返回；AQS `acquire` 用 `Thread.interrupted()` 检测并清除标志，随后在成功获取锁时通过 `current.interrupt()` 把中断标志恢复，因此调用方从 `lock()` 返回后仍能观察到中断状态。
- 与之相对，`lockInterruptibly()` 和带超时的 `tryLock` 将中断作为终止条件并抛出 `InterruptedException`（同时清除中断状态）。需要可取消的等待时不要用 `lock()`。

<div style="text-align: center;">

![ReentrantLock 获取路径与 tryLock 变体对比](./img/reentrantlock-acquire-flow-sketch.svg)

<p style="text-align: center;">图 2. ReentrantLock 获取路径：lock/lockInterruptibly/tryLock(timeout) 都先走 initialTryLock；失败后分别落入 AQS acquire(1)、acquireInterruptibly(1) 或 tryAcquireNanos(1, nanos)。NonfairSync.initialTryLock 用无保护 CAS(0,1) 抢先并处理重入；FairSync 在 c==0 时要求 !hasQueuedThreads()，tryAcquire 要求 !hasQueuedPredecessors()。无超时 tryLock() 走 Sync.tryLock()，只用状态 CAS/重入、不检查公平性也不检查中断；lockInterruptibly 与 tryLock(timeout) 在入口先检查 Thread.interrupted()，中断优先于重入获取和超时</p>

</div>

## tryLock

### Untimed tryLock: Sync.tryLock

**容易混淆的一点**：JDK 25 的 `ReentrantLock.tryLock()` **不是**直接调用 `initialTryLock()`，而是调用基类 `Sync.tryLock()`。`Sync.tryLock()` 与 `initialTryLock()` 是不同方法：

```java
@ReservedStackAccess
final boolean tryLock() {
    Thread current = Thread.currentThread();
    int c = getState();
    if (c == 0) {
        if (compareAndSetState(0, 1)) {
            setExclusiveOwnerThread(current);
            return true;
        }
    } else if (getExclusiveOwnerThread() == current) {
        if (++c < 0) // overflow
            throw new Error("Maximum lock count exceeded");
        setState(c);
        return true;
    }
    return false;
}
```

- **只尝试一次、绝不入队/阻塞**：`c == 0` 时 CAS(0,1)；`c != 0` 且当前线程是持有者时递增重入计数；否则立即返回 `false`。不会调用 AQS `acquire`，也不会占用 `LockSupport.park`。
- **不检查公平性**：`FairSync` 没有覆盖 `tryLock()`，因此公平锁的 `tryLock()` 仍继承 `Sync.tryLock()`，不检查 `hasQueuedThreads()` / `hasQueuedPredecessors()`，有空闲锁就插队；Javadoc 明确说明即使 `fair == true`，`tryLock()` 也会在锁可用时立即成功，不管是否有其他线程正在等待。
- **不检查中断**：`tryLock()` 不调用 `Thread.interrupted()`；如果线程已中断，它仍可成功或失败返回，不会抛 `InterruptedException`，也不会清除中断标志。
- **公平替代写法**：Javadoc 建议使用 `tryLock(0, TimeUnit.SECONDS)` 获得“遵守公平性且检查中断”的行为——它走 `tryLockNanos(0)`，会先检查中断，再走公平 `initialTryLock()` 与 `tryAcquireNanos(1, 0)`；锁不可用时 `nanos <= 0` 不再等待，返回 `false`。

### Timed tryLock: Sync.tryLockNanos

```java
@ReservedStackAccess
final boolean tryLockNanos(long nanos) throws InterruptedException {
    if (Thread.interrupted())
        throw new InterruptedException();
    return initialTryLock() || tryAcquireNanos(1, nanos);
}
```

- **中断优先**：方法入口先 `Thread.interrupted()`；如果进入时就已中断，**即使锁空闲或当前线程已经持有锁（可重入）**，也直接抛出 `InterruptedException` 并清除中断标志。Javadoc 明确说明 interrupt 优先于正常/重入获取，也优先于超时报告。
- **快路径**：`initialTryLock()` 对公平锁遵守队列顺序，对非公平锁可直接 CAS 插队；重入线程在此直接递增计数并返回 `true`。
- **慢路径**：`tryAcquireNanos(1, nanos)` 由 AQS 实现：
  - 先再次检查 `!Thread.interrupted()`（处理进入 AQS 前新到的中断），然后调用 `tryAcquire(1)`；
  - 若 `nanos <= 0` 返回 `false`（不入队等待）；
  - 否则以 `System.nanoTime() + nanos` 作为截止时间进入 AQS `acquire(..., timed=true)`，超时返回 `false`，被中断返回负值并抛 `InterruptedException`。
- **“概率性死锁规避”**：定时获取让线程不必无限期阻塞；持有其他锁时应在超时返回 `false` 后回卷（release 自己已拿到的锁）再退出，避免部分获取造成新的死锁。

## lockInterruptibly

```java
@ReservedStackAccess
final void lockInterruptibly() throws InterruptedException {
    if (Thread.interrupted())
        throw new InterruptedException();
    if (!initialTryLock())
        acquireInterruptibly(1);
}
```

与 `lock()` 的差异：

1. **入口中断优先**：进入方法时若中断标志已设置，直接抛出 `InterruptedException` 并清除标志，不会尝试获取锁，即使锁当前空闲或可重入。
2. **快路径相同**：`initialTryLock()` 仍按非公平/公平规则执行，重入仍立即成功。
3. **排队可中止**：失败后调 `acquireInterruptibly(1)`。AQS 在排队/阻塞期间检测中断，若中断则取消节点（`cancelAcquire`）并抛出 `InterruptedException`；若在成功获取锁之前中断，不会带着锁返回。
4. **中断后状态**：抛出异常时中断状态已被清除；调用方若需要保留中断语义，通常在正确清理后重新 `Thread.currentThread().interrupt()`（或在更高层决定是否继续抛出）。

## unlock and tryRelease

`unlock()` 就是 `sync.release(1)`；AQS `release(1)` 调用 `tryRelease(1)`，只有 `tryRelease` 返回 `true`（完全释放）时才唤醒后继：

```java
protected final boolean tryRelease(int releases) {
    int c = getState() - releases;
    if (getExclusiveOwnerThread() != Thread.currentThread())
        throw new IllegalMonitorStateException();
    boolean free = (c == 0);
    if (free)
        setExclusiveOwnerThread(null);
    setState(c);
    return free;
}
```

读法：

- **持有者校验**：`getExclusiveOwnerThread() != Thread.currentThread()` 时抛 `IllegalMonitorStateException`，与释放一个不属于自己的 monitor 一致；释放未加锁的 `ReentrantLock` 也同样抛该异常。
- **重入计数递减**：`c = getState() - 1`。`c > 0` 表示还有外层持有，`free == false`：只做 `setState(c)`，**不唤醒**等待线程，锁仍归当前线程所有。
- **最终释放**：`c == 0` 时先 `setExclusiveOwnerThread(null)`，再 `setState(0)`（volatile 写），返回 `true`；随后 AQS `release` 调用 `signalNext(head)`：如果头节点的后继存在且 `status != 0`，清除其后继的 `WAITING` 状态并 `LockSupport.unpark(s.waiter)`。
- **释放顺序的意义**：先清 owner 再写 `state = 0`，最后返回 `true` 唤醒后继；后继被 unpark 后在自己的 `tryAcquire` 中通过 `compareAndSetState(0, 1)` 获取锁并设置 owner。发布语义由 `state` 的 volatile 写 + CAS 的 volatile 读/写承担。
- **可重入配平**：每一层 `lock()` 必须对应一层 `unlock()`；`finally` 中只写一次 `unlock()` 时，如果临界区内部又调用了会重入加锁的方法（例如递归或回调），需要保证相应层数都解锁，否则 `state` 不回 0，其他线程永远等不到唤醒。

## Condition Bridge

### newCondition

```java
public Condition newCondition() {
    return sync.newCondition();
}

// Sync
final ConditionObject newCondition() {
    return new ConditionObject();
}
```

- `ConditionObject` 是 AQS 的**非静态内部类**（每个 `Sync` 实例就是其 AQS 外部实例），所以每个 `newCondition()` 返回的条件对象隐式绑定到这把 `ReentrantLock` 的 `sync`。每次调用都会创建**新的独立条件队列**，一个锁可以有任意多个 `Condition`。
- `Condition` 本身不持有锁；它的 `await()` 要求调用时 `isHeldExclusively()` 为 true（即当前线程持有这把锁），否则抛 `IllegalMonitorStateException`；`signal()` / `signalAll()` 也要求持锁，否则抛 `IllegalMonitorStateException`。
- 与 AQS 的关系详见 [AQS 的 ConditionObject](/docs/CS/Java/JDK/Concurrency/AQS.md)；ReentrantLock 侧只负责通过 `Sync` 提供 `isHeldExclusively()`、`release(savedState)` 与 `acquire` 能力。

### await / signal and Hold Count Restore

`ConditionObject` 在 JDK 25 使用类型化的 `ConditionNode`（与普通同步队列节点分离）维护条件队列；从 `ReentrantLock` 视角，关键流程是：

1. **`await` 前保存重入次数**：`enableWait(node)` 先检查 `isHeldExclusively()`，把节点挂到条件队列，然后 `int savedState = getState()`；接着调用 `release(savedState)` **一次性完全释放锁**（即使当前 `state` 是 3，也传 3 给 `release`，所以 `tryRelease` 直接减到 0 并唤醒 AQS 同步队列后继），而不是只释放当前层。
2. **等待**：节点在条件队列上等待；超时、中断或 `signal` 后从条件队列转移到 AQS 同步队列（`ConditionObject.doSignal` → `enqueue` 到 sync queue）。
3. **重新获取并恢复计数**：被唤醒后通过 `reacquire(node, savedState)` 以 `savedState` 重新走 AQS 获取（相当于重入到原来的层数），返回前锁一定已重新持有且持有计数恢复为调用 `await` 时的值。`awaitUninterruptibly()` 也恢复计数，但不清中断标志。
4. **`signal` 的 FIFO 与规则**：`signal()` 只把条件队列中第一个等待节点移到同步队列；`signalAll()` 转移全部；转移只是“获得重新竞争锁的资格”，被唤醒线程仍要在 AQS 同步队列中与其他人竞争，不保证立刻返回。`await` 必须放在 `while` 循环中检查条件，不能用 `if`。

### Condition Monitoring Validation

`ReentrantLock.hasWaiters(Condition)` / `getWaitQueueLength(Condition)` / `getWaitingThreads(Condition)` 先做参数与类型校验：

```java
public boolean hasWaiters(Condition condition) {
    if (condition == null)
        throw new NullPointerException();
    if (!(condition instanceof AbstractQueuedSynchronizer.ConditionObject))
        throw new IllegalArgumentException("not owner");
    return sync.hasWaiters((AbstractQueuedSynchronizer.ConditionObject)condition);
}
```

- `null` → `NullPointerException`；
- 不是 AQS `ConditionObject`（例如自定义 `Condition` 实现）→ `IllegalArgumentException("not owner")`；
- 是 `ConditionObject` 但属于**另一把锁**的 `Sync` → 进入 `sync.hasWaiters` 后由 AQS 的 `owns(condition)` 检查失败，抛出 `IllegalArgumentException("Not owner")`（注意大小写来自不同检查点）；
- 未持有该锁 → AQS 查询方法按契约抛 `IllegalMonitorStateException`（条件队列只能在持锁时检查）。

## Monitoring API

除 `Lock` 接口之外，`ReentrantLock` 还提供一批观测方法；它们**只用于测试/调试/监控，不能用于同步控制流**（返回值是瞬时快照或估计值，随时可能变化）：

| 方法 | 实现/含义 |
| :-- | :-- |
| `int getHoldCount()` | `isHeldExclusively() ? getState() : 0`：当前线程持有则返回重入次数，否则 0 |
| `boolean isHeldByCurrentThread()` | `getExclusiveOwnerThread() == Thread.currentThread()`；类似 `Thread.holdsLock` |
| `boolean isLocked()` | `getState() != 0`：任意线程是否持有（不判断持有者） |
| `boolean isFair()` | `sync instanceof FairSync`，构造时固定 |
| `Thread getOwner()`（protected） | `getState() == 0 ? null : getExclusiveOwnerThread()`；其他线程读取是 best-effort，可能短暂看到 null 或旧值 |
| `boolean hasQueuedThreads()` | AQS `hasQueuedThreads()`：同步队列是否有活动等待者 |
| `boolean hasQueuedThread(Thread)` | AQS `isQueued(thread)`：给定线程是否在同步队列；`null` 抛 NPE |
| `int getQueueLength()` | AQS `getQueueLength()`：同步队列线程数量估计 |
| `Collection<Thread> getQueuedThreads()`（protected） | AQS `getQueuedThreads()`：同步队列线程快照，无顺序保证 |
| `boolean hasWaiters(Condition)` | 条件队列是否有等待者；要求持锁且条件属于本锁 |
| `int getWaitQueueLength(Condition)` | 条件队列等待者数量估计；要求同上 |
| `Collection<Thread> getWaitingThreads(Condition)`（protected） | 条件队列线程快照；要求同上 |
| `String toString()` | `super.toString()` + `[Unlocked]` 或 `[Locked by thread <name>]` |

注意：

- `getHoldCount()` 对**非持有线程返回 0**，所以看到 0 不代表锁未锁定（可能被另一个线程持有）；判断“是否有人持有”用 `isLocked()`，判断自己是否持有用 `isHeldByCurrentThread()`。
- `getQueueLength()` / `hasQueuedThreads()` 等来自 AQS 的遍历是**估计值**：遍历期间线程可能入队、取消、超时或被唤醒；`hasQueuedThreads()` 返回 `true` 不保证该线程一定能获得锁。
- `getOwner()` 被设计为给子类扩展监控能力用；Javadoc 特别提示非持有线程调用时返回值是 best-effort，可能在有线程竞争但尚未完成获取时短暂返回 `null`。
- `toString()` 读取 `sync.getOwner()`，不获取锁，因此只是诊断快照，不可用于并发决策。

## Serialization and ReadObject

`ReentrantLock implements java.io.Serializable`，外层 `serialVersionUID = 7373984872572414699L`，唯一的实例字段 `sync` 也是可序列化的。`Sync` 提供私有 `readObject`：

```java
private void readObject(java.io.ObjectInputStream s)
    throws java.io.IOException, ClassNotFoundException {
    s.defaultReadObject();
    setState(0); // reset to unlocked state
}
```

- **反序列化后一定未加锁**：无论序列化时锁是否被持有、重入几次，`readObject` 都把 `state` 置 0；AQS 的 `head` / `tail` 是 `transient`，反序列化后队列为空。`exclusiveOwnerThread` 在 `AbstractOwnableSynchronizer` 中也是 `transient`，反序列化为 `null`。这与内置锁反序列化语义一致。
- **Condition 不保留等待者**：AQS `ConditionObject` 的 `firstWaiter` / `lastWaiter` 是 `transient`，反序列化得到的是无等待者的条件对象（实际上 `ReentrantLock` 的 `newCondition()` 通常也不跨序列化使用）。
- **不要依赖序列化传递锁状态**：锁用于运行时协调，序列化只保存对象状态（这里被重置为未锁定）；跨进程/重启后需要重新建立锁关系。

<div style="text-align: center;">

![ReentrantLock 释放、Condition 桥接与监控/序列化](./img/reentrantlock-release-condition-sketch.svg)

<p style="text-align: center;">图 3. ReentrantLock 释放、Condition 与监控/序列化：unlock → release(1) → tryRelease(1) 递减重入计数，c==0 时先清 owner 再写 state=0，返回 true 后 AQS signalNext(head) 唤醒后继，c&gt;0 时只递减不唤醒；newCondition() 返回绑定当前 Sync 的独立 ConditionObject，await 保存 state 并一次释放全部重入层，signal 将节点移入同步队列，reacquire 恢复原重入层数；监控方法均为快照/估计，getHoldCount、isHeldByCurrentThread、isLocked、getOwner、队列查询分别映射到 AQS/owner 字段；Sync.readObject 将 state 清 0，反序列化后未加锁且无等待者</p>

</div>

## Memory Semantics

`ReentrantLock` 的 Javadoc 给出的内存语义契约与 `synchronized` 一致：

- **成功获取锁**（`lock()`、`lockInterruptibly()`、成功的 `tryLock*()`）具有与读取 `volatile` 变量相同的内存语义：成功获取之前，另一个线程对锁执行 `unlock()` 之前的所有写操作都对当前线程可见（happens-before）。
- **释放锁**（`unlock()`）具有与写 `volatile` 变量相同的内存语义：`unlock()` 之前在临界区内的所有写操作，对随后成功获取这把锁的线程可见。

落到 JDK 25 实现上：

- AQS `state` 是 `private volatile int state`；`getState()` 是 volatile 读，`setState(int)` 是 volatile 写，`compareAndSetState` 通过 `jdk.internal.misc.Unsafe.compareAndSetInt` 对 `state` 做 volatile CAS（读-改-写）。
- `NonfairSync.initialTryLock` / `FairSync.initialTryLock` 在成功路径上用 CAS 把 `state` 从 0 改为 1 或 `setState(c)` 递增；`tryRelease` 用 `setState(c)` 递减/归零；AQS `acquire` / `release` 的排队与唤醒依赖 `state` 的 volatile 语义和 `head`/`tail`/节点状态的 volatile 访问。
- `exclusiveOwnerThread` 本身是普通字段，其可见性由前后的 `state` volatile 写/读和 CAS 的同步顺序建立；这也是为什么 `tryRelease` 要在 `setState(c)` 之前清 owner、而 `tryAcquire` 在 CAS 之后设置 owner。
- 因为内存语义与 `synchronized` 相同，把临界区从 `synchronized` 迁移到 `ReentrantLock` 不会改变可见性，只会改变获取方式（超时、可中断、多条件、公平性等）和代码责任（显式 `unlock()`）。

## FairSync vs NonFairSync

| 场景 | `NonfairSync` | `FairSync` |
| :-- | :-- | :-- |
| `initialTryLock` 锁空闲 | 无条件 `compareAndSetState(0, 1)`，可越过队列 | 仅 `!hasQueuedThreads()` 时 CAS，否则失败进入 `acquire(1)` |
| `initialTryLock` 重入 | `owner == current` 时 `state + 1` | 同样直接 `state + 1`，不受队列影响 |
| `tryAcquire`（AQS 排队重试） | `state == 0` 直接 CAS | `state == 0 && !hasQueuedPredecessors()` 才 CAS |
| `tryLock()` | `Sync.tryLock()`：空闲 CAS / 重入 / 否则 false | **继承同一个 `Sync.tryLock()`，同样插队**，不检查队列 |
| `lockInterruptibly()` / `tryLock(timeout)` | 快路径可插队；慢路径 AQS 队列 | 快路径受 `initialTryLock` 队列检查；慢路径 `tryAcquire` 受前驱检查 |
| 公平性代价 | 默认、吞吐量高、可能延迟/starvation | 降低延迟抖动、减少饥饿，高争用下通常更慢 |

非公平模式有两个插队点：`initialTryLock()` 的无条件 CAS，以及 `tryAcquire()` 在 `state == 0` 时的 CAS；此外，被唤醒的队首线程在 `tryAcquire()` 中也要与其他新来者竞争 CAS。公平模式则要求锁空闲且队列为空/无前驱等待者，但仍不能防止可重入获取和 `tryLock()` 插队。`FairSync` 减少了插队，而不是把锁变成绝对 FIFO 调度器。

## ReentrantLock vs synchronized

| | `ReentrantLock` | `synchronized` |
| :-- | :-- | :-- |
| 可重入 | 是（`state` 计数，上限 `Integer.MAX_VALUE`） | 是（monitor 重入计数） |
| 公平顺序 | 可选（`fair=true`） | 否（非公平） |
| 可中断获取 | `lockInterruptibly`、带超时 `tryLock` | 否（等待中断只返回/不响应） |
| 超时 / 轮询获取 | `tryLock(timeout)` / `tryLock()` | 否 |
| 多条件 | 多个 `newCondition()` | 单组等待/通知机制 |
| 内省能力 | 重入次数、队列长度、持有者、等待者 | 无（仅 `Thread.holdsLock`） |
| 释放方式 | 在 `finally` 中显式 `unlock()` | 退出作用域或抛异常时自动释放 |
| 实现 | Java（`Sync` + AQS + `ConditionObject`） | JVM（`ObjectMonitor`，C++） |
| 中断响应 | `lock()` 不抛但恢复中断标志；可中断方法抛异常并清标志 | `monitor enter` 不响应中断 |
| 内存语义 | 与 `synchronized` 相同 | 进入/退出 monitor 的 happens-before |

`ReentrantLock` 是一种*互斥*（exclusive）锁——它**没有共享/读模式**；读模式属于 [ReadWriteLock](/docs/CS/Java/JDK/Concurrency/ReadWriteLock.md) 和 [StampedLock](/docs/CS/Java/JDK/Concurrency/StampedLock.md)。默认优先选 `synchronized`；只有在需要上述某项高级特性时才改用 `ReentrantLock`。

## Summary

`ReentrantLock` 是显式锁的主力工具：与 `synchronized` 具有相同的互斥语义和内存语义，同时扩展出带超时、可轮询、可中断的获取方式以及多条件。在 JDK 25 中，它的快速路径是叠加在 AQS 队列之上的 `initialTryLock()` 预判（快速 CAS + 可重入）；`lock()`、`lockInterruptibly()`、`tryLock(timeout)` 三条带公平性要求的路径先调用 `initialTryLock()`，而 `tryLock()` 使用基类 `Sync.tryLock()`，即使公平锁也会插队。`unlock()` 则通过 `tryRelease(1)` 递减重入计数，只有归零时才清除持有者并唤醒 AQS 后继；`newCondition()` 每次返回一个绑定到该锁 `Sync` 的独立 `ConditionObject`，`await` 会完全释放当前重入次数并在返回前恢复。仅当需要高级获取选项、多条件或监控 API 时，才选择它而非 `synchronized`。

## Pitfalls Checklist

1. **`tryLock()` 不是 `initialTryLock()`**：JDK 25 中 `ReentrantLock.tryLock()` 调用基类 `Sync.tryLock()`（读 `state`，空闲 CAS，否则若 owner 是当前线程则递增，否则 false）；`initialTryLock()` 是抽象钩子，只由 `lock` / `lockInterruptibly` / `tryLockNanos` 使用。不要写成 `tryLock() == initialTryLock()`，否则会误判公平锁下的 `tryLock()` 行为。
2. **公平锁的 `tryLock()` 仍会插队**：`FairSync` 不覆盖 `Sync.tryLock()`，无超时 `tryLock()` 不检查 `hasQueuedThreads()` / `hasQueuedPredecessors()`，也不检查中断。需要遵守公平性且检测中断时，使用 `tryLock(0, TimeUnit.SECONDS)`（或普通 `tryLock(timeout, unit)`）。
3. **`lockInterruptibly()` 与 `tryLock(timeout)` 中断优先**：入口先 `Thread.interrupted()`，若已中断立即抛 `InterruptedException` 并清标志，优先于锁空闲、可重入获取和超时判断；相反 `lock()` 不响应中断，等待中被中断会在成功获取后恢复中断标志。
4. **`unlock()` 必须放在 `finally` 第一行**：`lock()` 返回后立刻进入 `try/finally`，`finally` 中首先 `unlock()`；临界区内抛异常或提前 `return` 都不能绕过释放。`ReentrantLock` 不会像 `synchronized` 那样由 JVM 自动释放。
5. **重入必须配平**：`state` 是重入次数，不是布尔值；每多一层 `lock()` 就多一层 `unlock()`。内部调用可重入方法或回调再次加锁时，少解锁一层会导致 `state` 永远不回 0，后继线程永久阻塞；超过 `Integer.MAX_VALUE` 重入会抛 `Error` 而不是 `Exception`。
6. **错误线程 `unlock()` 抛 `IllegalMonitorStateException`**：`tryRelease` 严格检查 `getExclusiveOwnerThread() == Thread.currentThread()`；释放未持有的锁或由非持有线程释放都会抛该异常，且不会修改 `state`。`isHeldByCurrentThread()` / `getHoldCount()` 只应作为调试断言，不适合作为并发控制逻辑。
7. **`lock()` 的中断状态不会消失**：`lock()` 不抛 `InterruptedException`，但中断等待后会在成功获取锁时重新设置中断标志；调用链若需要响应中断，应在拿到锁后检查 `Thread.currentThread().isInterrupted()` 并决定是否退出/继续中断协议，不能依赖 `lock()` 替你做决定。
8. **`Condition.await` 必须用 `while` 循环并持锁调用**：`await()` 可能因 `signal`、中断、超时或伪唤醒返回，返回时虽已重新持锁且重入次数恢复，但不保证条件成立；必须 `while (!condition) condition.await();`。未持锁调用 `await/signal/signalAll` 抛 `IllegalMonitorStateException`。
9. **`await` 释放的是全部重入次数**：`enableWait` 保存 `getState()` 并调用 `release(savedState)`，所以嵌套 3 层持有时进入 `await` 会完全释放 3 层，返回前通过 `reacquire` 恢复 3 层；不要在 `await` 返回后假设锁计数是 1。
10. **`Condition` 与锁归属校验**：每个 `newCondition()` 返回新的 `AQS.ConditionObject`，绑定到当前 `ReentrantLock` 的 `Sync`。把 `Condition` 传给另一把锁的 `hasWaiters` / `getWaitQueueLength` / `getWaitingThreads` 会抛 `IllegalArgumentException`（参数不是 `ConditionObject` 时为 `"not owner"`，来自另一把锁时 AQS 报 `"Not owner"`）；`null` 抛 `NullPointerException`；未持锁查询按契约抛 `IllegalMonitorStateException`。
11. **监控 API 只用于诊断**：`getQueueLength()`、`hasQueuedThreads()`、`hasWaiters()`、`getOwner()`、`toString()` 都是瞬时估计或 best-effort 快照，读取期间队列可变；不要用它们实现锁协议、自旋等待或业务分支。`getHoldCount()` 在非持有线程上总是返回 0，不代表锁空闲；判断锁是否被任意线程持有用 `isLocked()`。
12. **`getOwner()` 可能短暂为 null**：Javadoc 明确非持有线程调用是近似值；`initialTryLock` 是先 CAS `state` 再 `setExclusiveOwnerThread`，因此在极小窗口内 `isLocked()` 已为 true 而 `getOwner()` 可能仍读到 null。监控代码要容忍这种瞬时不一致，不能据此判定锁状态损坏。
13. **反序列化后锁一定未锁定**：`Sync.readObject` 调用 `defaultReadObject()` 后 `setState(0)`；AQS 队列与条件队列都是 `transient`，反序列化后无等待者、无 owner。不要依赖序列化保留锁持有状态或 Condition 等待线程。
14. **`@ReservedStackAccess` 不是业务代码的栈溢出保护**：JDK 25 在 `Sync.tryLock`、`lock`、`lockInterruptibly`、`tryLockNanos`、`tryRelease` 上加了该注解，使锁关键路径可在 `StackOverflowError` 时利用预留栈区完成；它不保证业务临界区代码安全，也不免除 `finally` 中 `unlock()` 的责任。
15. **不要与 `synchronized` / 读写锁混用语义**：`ReentrantLock` 只互斥、不提供读共享；不要拿它做 `Object.wait/notify`，条件等待必须用 `Condition`；同一把锁要统一获取/释放方式，不要一部分线程用 `synchronized(lock)`、另一部分用 `lock.lock()`。

## Links

- [AQS](/docs/CS/Java/JDK/Concurrency/AQS.md)
- [Lock](/docs/CS/Java/JDK/Concurrency/Lock.md)
- [Parker](/docs/CS/Java/JDK/Concurrency/Parker.md)
- [StampedLock](/docs/CS/Java/JDK/Concurrency/StampedLock.md)
- [synchronized](/docs/CS/Java/JDK/Concurrency/synchronized.md)
- [Concurrency](/docs/CS/Java/JDK/Concurrency/Concurrency.md)

## References

1. [OpenJDK jdk25u: ReentrantLock.java (jdk-25.0.5-ga)](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/java.base/share/classes/java/util/concurrent/locks/ReentrantLock.java)
2. [OpenJDK jdk25u: AbstractQueuedSynchronizer.java (jdk-25.0.5-ga)](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/java.base/share/classes/java/util/concurrent/locks/AbstractQueuedSynchronizer.java)
3. [OpenJDK jdk25u: Lock.java (jdk-25.0.5-ga)](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/java.base/share/classes/java/util/concurrent/locks/Lock.java)
4. [Java SE 25 API: java.util.concurrent.locks.ReentrantLock](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/locks/ReentrantLock.html)
5. [Java SE 25 API: java.util.concurrent.locks.Condition](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/locks/Condition.html)
6. [Java SE 25 API: java.util.concurrent.locks.Lock](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/locks/Lock.html)