## Introduction

`Semaphore` 是一种**计数信号量（counting semaphore）**：概念上它维护一组“许可（permit）”，每次 `acquire` 在需要时阻塞，直到有许可可用并取走；每次 `release` 归还许可，并可能唤醒正在等待的获取者。实现上并没有真正的许可对象，只有一个 `volatile int state` 记录可用许可数量，所有加减都通过 CAS 完成。

它最常见的用途是**限制同时访问某类物理或逻辑资源的线程数量**：线程先 `acquire()`，拿到“门票”后再使用资源；用完归还资源并 `release()`。对象池是典型组合——信号量负责“还有没有可用份额”，池自身的 `used[]` 一致性由池内部的锁维护，两者相互独立。注意调用 `acquire()` 时不能持有保护池一致性的那把锁，否则拿到许可的线程可能因为锁被占而无法真正取到资源，归途也被卡住。

初始化为 1、且最多只保留一个可用许可的信号量称为**二元信号量（binary semaphore）**，可以充当互斥锁。它和 `Lock` / `ReentrantLock` 最大的区别是：**信号量没有所有权（ownership）概念**，因此“锁”可以由非持有者线程 `release`——这适合跨线程交接、死锁恢复等特殊场景，但也意味着它不可重入，且不能阻止调用者误释放。

另一个重要参数是公平性（fairness）：

- `new Semaphore(permits)` 默认非公平：允许**插队（barging）**，新调用 `acquire` 的线程可能抢在早已排队的线程之前拿到刚释放的许可；吞吐通常更高，但可能让等待者长期饥饿。
- `new Semaphore(permits, true)` 公平：调用 `acquire` 系列方法的线程按它们到达内部排序点的顺序（FIFO）获得许可；代价是吞吐下降，且大请求可能造成队头阻塞。
- **不带超时的 `tryAcquire` 不遵守公平设置**：它直接尝试 CAS 取走可用许可；若想尊重公平又希望立即返回，Javadoc 推荐 `tryAcquire(0, TimeUnit.SECONDS)`（它还额外检测入口中断）。

内存语义：线程中调用 `release` 方法之前的操作 **happen-before** 另一线程成功 `acquire` 方法之后的操作，底座是 AQS 的 `volatile state` 与 CAS。

![Semaphore 架构：Sync 双实现与 AQS state 许可计数](./img/semaphore-architecture-sketch.svg)

<p style="text-align: center;">图 1. Semaphore 架构：Semaphore 只持有 final Sync（继承 AbstractQueuedSynchronizer），状态 state 是 volatile int 的可用许可数，初始值可以为负；NonfairSync.tryAcquireShared 直接走 nonfairTryAcquireShared 的 CAS 扣减，FairSync.tryAcquireShared 先检查 hasQueuedPredecessors 再 CAS；acquire 系列落到 AQS 的 acquireSharedInterruptibly / acquireShared / tryAcquireSharedNanos 共享获取路径，失败者作为 SharedNode 入队 park；release 通过 tryReleaseShared 对 state 做带溢出检查的 CAS 加法，成功即返回 true 并触发 releaseShared 的 signalNext(head)；内存可见性由 volatile state 的 CAS 与等待唤醒链建立</p>

JDK 25 的类骨架与两个构造器：

```java
public class Semaphore implements java.io.Serializable {
    private static final long serialVersionUID = -3222578661600680210L;
    /** All mechanics via AbstractQueuedSynchronizer subclass */
    private final Sync sync;

    public Semaphore(int permits) {
        sync = new NonfairSync(permits);
    }

    public Semaphore(int permits, boolean fair) {
        sync = fair ? new FairSync(permits) : new NonfairSync(permits);
    }
}
```

几个容易忽略的构造细节：

- `permits` **可以为负数**：Javadoc 明确说“初始许可数可以为负，此时必须先发生 release，之后任何 acquire 才会被授予”。构造器不做非负校验，`Sync(int permits)` 直接 `setState(permits)`。
- `permits == 0` 也合法：一种常见用法是“启动闸门”，先用 `release(n)` 一次性放行 n 个等待者。
- `fair` 只在选择 `FairSync` 还是 `NonfairSync` 时起作用；`isFair()` 通过 `sync instanceof FairSync` 判断。
- `Semaphore` 本身与 `Sync`、两个子类都声明了各自的 `serialVersionUID`；`sync` 是 `final` 字段，反序列化时由 `Sync` 的 AQS 状态恢复。

### Sync

`Sync` 是 `AbstractQueuedSynchronizer` 的抽象子类，用 AQS 的 `state` 表示许可数，再派生出公平/非公平两个版本。JDK 25 源码：

```java
abstract static class Sync extends AbstractQueuedSynchronizer {
    private static final long serialVersionUID = 1192457210091910933L;

    Sync(int permits) {
        setState(permits);
    }

    final int getPermits() {
        return getState();
    }

    final int nonfairTryAcquireShared(int acquires) {
        for (;;) {
            int available = getState();
            int remaining = available - acquires;
            if (remaining < 0 ||
                compareAndSetState(available, remaining))
                return remaining;
        }
    }

    protected final boolean tryReleaseShared(int releases) {
        for (;;) {
            int current = getState();
            int next = current + releases;
            if (next < current) // overflow
                throw new Error("Maximum permit count exceeded");
            if (compareAndSetState(current, next))
                return true;
        }
    }

    final void reducePermits(int reductions) {
        for (;;) {
            int current = getState();
            int next = current - reductions;
            if (next > current) // underflow
                throw new Error("Permit count underflow");
            if (compareAndSetState(current, next))
                return;
        }
    }

    final int drainPermits() {
        for (;;) {
            int current = getState();
            if (current == 0 || compareAndSetState(current, 0))
                return current;
        }
    }
}

static final class NonfairSync extends Sync {
    private static final long serialVersionUID = -2694183684443567898L;
    NonfairSync(int permits) {
        super(permits);
    }
    protected int tryAcquireShared(int acquires) {
        return nonfairTryAcquireShared(acquires);
    }
}

static final class FairSync extends Sync {
    private static final long serialVersionUID = 2014338818796000944L;
    FairSync(int permits) {
        super(permits);
    }
    protected int tryAcquireShared(int acquires) {
        for (;;) {
            if (hasQueuedPredecessors())
                return -1;
            int available = getState();
            int remaining = available - acquires;
            if (remaining < 0 ||
                compareAndSetState(available, remaining))
                return remaining;
        }
    }
}
```

逐段看这五个方法：

1. **`nonfairTryAcquireShared(acquires)`：原子“够才扣”**
   - 读 `available = getState()`，算 `remaining = available - acquires`。
   - 如果 `remaining < 0`，说明剩余许可不够本次请求，**直接返回负值**，不修改 `state`，也不做 CAS。
   - 否则尝试 `compareAndSetState(available, remaining)`；CAS 成功返回新的可用许可数 `remaining`（`>= 0`），CAS 失败则循环重读。
   - 因为整个请求只在 `remaining >= 0` 时一次性 CAS 扣减，所以 `acquire(n)` **不会只扣一部分**：等待到至少 n 个许可可用才原子地扣 n，避免了“先占 1 个再等其余 n-1 个”的 hold-and-wait 死锁。
   - 返回值含义同时服务两类调用者：`tryAcquire()` 用 `>= 0` 判断是否成功；AQS 的 `acquire(...)` 在 JDK 25 中也只判断 `tryAcquireShared(arg) >= 0`，并不使用返回值大小决定唤醒几个等待者（见后文）。

2. **`tryReleaseShared(releases)`：带溢出检查的 CAS 加法**
   - 计算 `next = current + releases`；若 `next < current`，说明 int 正向加法回绕溢出，抛 `Error("Maximum permit count exceeded")`。
   - CAS 成功即 `return true`。注意它**不检查释放者是否持有许可，也不限制释放总数不超过初始许可数**；`release` 可以凭空把许可数抬高。
   - 对 `Semaphore` 而言，每次成功的 `release` 都会返回 `true`，所以 AQS 的 `releaseShared` 每次都会触发 `signalNext(head)`；这与 `CountDownLatch` 只有把计数减到 0 才返回 `true` 完全不同。

3. **`reducePermits(reductions)`：收缩许可（protected 入口，仅子类/内部使用）**
   - 做 `current - reductions` 的 CAS；若 `next > current`，说明减法回绕下溢，抛 `Error("Permit count underflow")`。
   - 注意它**不要求 `current >= reductions`**：例如 `state=2` 时缩减 5，`next=-3` 并不大于 `current`，CAS 会成功，许可数变成负数。这个检查只防 int 回绕，不是“许可不足”的业务校验；公开的 `protected void reducePermits(int reduction)` 只负责负参数抛 `IllegalArgumentException`，然后委托 `sync.reducePermits`。
   - 它不阻塞，适用于子类跟踪“资源永久减少”的场景；常规业务代码无法直接调用（protected）。

4. **`drainPermits()`：原子清空并返回旧值**
   - 若 `current == 0`，直接返回 0；否则 CAS 把 `state` 置为 0，并返回 `current`。
   - 当 `current` 为负数时，同样把 `state` 置 0 并返回这个负值；Javadoc 描述为：取得所有立即可用许可；如果存在负许可，则“释放它们”，返回负值表示释放的数量。返回后 `availablePermits()` 一定为 0，且该调用不阻塞。
   - 典型用途是重置/排空信号量；在还有许可被持有（未 `release`）时调用 `drainPermits()`，之后这些持有者归还的许可会让计数重新涨起来，使用时要想清楚生命周期。

5. **`FairSync.tryAcquireShared`：循环开头先检查前驱**
   - `hasQueuedPredecessors()` 为 true 表示队列中已有比当前线程更早的等待者，直接 `return -1`，**连 CAS 都不尝试**。
   - 没有前驱时才走与 `nonfairTryAcquireShared` 相同的读 `state`、算 `remaining`、CAS 扣减逻辑。
   - `NonfairSync` 则完全不做前驱检查，直接把 `tryAcquireShared` 委托给 `nonfairTryAcquireShared`。

许可数 `state` 的几个边界值都可合法存在：负数表示“初始欠账”或 `reducePermits` 的结果；0 表示无许可可用；正数表示当前可用许可。`availablePermits()` 返回 `sync.getPermits()`，即瞬时 `state`，它只是调试/测试快照，可能为负。

## acquire

`Semaphore` 的所有获取方法都经 `sync` 映射到 AQS 的共享获取模板方法，或直接调用 `Sync.nonfairTryAcquireShared`：

| Semaphore 方法 | 实现路径 | 公平性 | 中断语义 |
| :-- | :-- | :-- | :-- |
| `acquire()` | `sync.acquireSharedInterruptibly(1)` | 遵守 `fair` | 入口中断或等待中断 → `InterruptedException`，清除中断标志 |
| `acquire(int permits)` | 先检查 `permits < 0` 抛 IAE；`sync.acquireSharedInterruptibly(permits)` | 遵守 `fair` | 同上 |
| `acquireUninterruptibly()` | `sync.acquireShared(1)` | 遵守 `fair` | 等待中中断不取消、不改变队列位置；成功返回前恢复中断标志 |
| `acquireUninterruptibly(int permits)` | 负值 IAE；`sync.acquireShared(permits)` | 遵守 `fair` | 同上 |
| `tryAcquire()` | `sync.nonfairTryAcquireShared(1) >= 0` | **无视 `fair`，直接争抢** | 不阻塞、不抛中断 |
| `tryAcquire(int permits)` | 负值 IAE；`sync.nonfairTryAcquireShared(permits) >= 0` | **无视 `fair`，直接争抢** | 不阻塞、不抛中断 |
| `tryAcquire(long timeout, TimeUnit unit)` | `sync.tryAcquireSharedNanos(1, unit.toNanos(timeout))` | 遵守 `fair`（内部调 `tryAcquireShared`） | 入口/等待中断抛 IE；超时返回 false |
| `tryAcquire(int permits, long timeout, TimeUnit unit)` | 负值 IAE；`sync.tryAcquireSharedNanos(permits, unit.toNanos(timeout))` | 遵守 `fair` | 同上 |

对应的 JDK 25 源码：

```java
public void acquire() throws InterruptedException {
    sync.acquireSharedInterruptibly(1);
}

public void acquire(int permits) throws InterruptedException {
    if (permits < 0) throw new IllegalArgumentException();
    sync.acquireSharedInterruptibly(permits);
}

public void acquireUninterruptibly() {
    sync.acquireShared(1);
}

public void acquireUninterruptibly(int permits) {
    if (permits < 0) throw new IllegalArgumentException();
    sync.acquireShared(permits);
}

public boolean tryAcquire() {
    return sync.nonfairTryAcquireShared(1) >= 0;
}

public boolean tryAcquire(int permits) {
    if (permits < 0) throw new IllegalArgumentException();
    return sync.nonfairTryAcquireShared(permits) >= 0;
}

public boolean tryAcquire(long timeout, TimeUnit unit)
    throws InterruptedException {
    return sync.tryAcquireSharedNanos(1, unit.toNanos(timeout));
}

public boolean tryAcquire(int permits, long timeout, TimeUnit unit)
    throws InterruptedException {
    if (permits < 0) throw new IllegalArgumentException();
    return sync.tryAcquireSharedNanos(permits, unit.toNanos(timeout));
}
```

### Interruptible Acquisition: acquire and acquire(int)

JDK 25 的 `AbstractQueuedSynchronizer.acquireSharedInterruptibly` 非常短：

```java
public final void acquireSharedInterruptibly(int arg)
    throws InterruptedException {
    if (Thread.interrupted() ||
        (tryAcquireShared(arg) < 0 &&
         acquire(null, arg, true, true, false, 0L) < 0))
        throw new InterruptedException();
}
```

拆成三种情况：

1. **入口中断优先**：一进入就调用 `Thread.interrupted()`，读取并清除当前线程的中断标志；若为 true，**无论当前是否有足够许可**都直接抛 `InterruptedException`，不入队、不扣许可。
2. **快速路径成功**：`tryAcquireShared(arg)` 返回非负值（`NonfairSync` 直接 CAS；`FairSync` 先过 `hasQueuedPredecessors`），方法立即返回，不创建节点、不 park。
3. **快速路径失败**：调用 `tryAcquireShared` 返回负值后，进入 AQS 统一入口 `acquire(null, arg, true, true, false, 0L)`：
   - 参数含义：`shared=true`（共享模式，节点类型 `SharedNode`）、`interruptible=true`（等待中可被中断取消）、`timed=false`（无超时）、`time=0L`。
   - 在 `acquire` 循环中，先尝试 `tryAcquireShared(arg) >= 0`；成功就返回 `1`（`Semaphore` 不关心这个 1，只当成功），失败则把 `SharedNode` 入队并 `LockSupport.park`。
   - 被唤醒后重试，仍然调用 `tryAcquireShared`：许可不足就继续 park；足够则 CAS 扣减成功。
   - 等待期间每次 park 返回会读取并清除中断位；`interruptible=true` 时若检测到中断，就会跳出循环，由 `cancelAcquire` 把节点标为 `CANCELLED` 并返回负值，最终 `acquireSharedInterruptibly` 抛出 `InterruptedException`，同时入队位置被取消（不会留下“半扣减”，因为从未成功过 CAS）。
   - 若在入队/handle 中断前后被取消，其他线程不需要“归还”任何许可：`state` 从未因这次失败请求而减少；Javadoc 所说“本来要分配给该线程的许可转而分配给其他线程”，在当前实现里就是取消节点后下一个等待者继续按 `state` 竞争。

### Uninterruptible Acquisition: acquireUninterruptibly

`acquireShared(arg)` 的差别仅在于传入统一 `acquire` 的 `interruptible=false`（共享、不可中断、非定时）。它仍然遵守公平性：`FairSync.tryAcquireShared` 的 `hasQueuedPredecessors()` 检查照做，所以公平信号量上的 `acquireUninterruptibly` 也不能插队。

等待中被中断时的行为：

- 中断不会让当前获取取消，也不会把节点从队列摘掉；线程继续等，**队列位置不受影响**。
- AQS 在 park 返回后通过 `Thread.interrupted()` 消费中断位并记录到局部布尔量 `interrupted`，继续循环重试。
- 最终成功获取（`acquire` 返回前）时，如果之前记录过中断，调用 `current.interrupt()` 把中断状态恢复置位；因此“返回时中断状态会被置位”，调用者可以随后看到中断标志或自行处理。
- 如果线程一进入方法时中断位就已经置位且立即成功获取：它没有经过 park 消费中断位，直接返回，此时中断位保持原样，同样满足“返回时置位”。
- 如果一直拿不到许可，线程可能一直阻塞；由于中断被消费且不取消等待，调用方不能用中断把它叫醒取消，这是选择 `acquireUninterruptibly` 必须接受的代价。

### Timed Acquisition: tryAcquire(timeout, unit)

`tryAcquire(timeout, unit)` 和 `tryAcquire(permits, timeout, unit)` 委托 `sync.tryAcquireSharedNanos(arg, nanosTimeout)`，JDK 25 AQS 源码：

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

按执行顺序：

1. **入口中断检查**：`Thread.interrupted()` 为 true 时直接抛 `InterruptedException`，即使此时有足够许可可用；中断标志被清除。
2. **快速路径**：先调用多态的 `tryAcquireShared(arg)`。非公平直接 CAS；公平先检查队列前驱。所以带超时的 `tryAcquire` **遵守公平性**，这点和 `tryAcquire()` 不同。
3. **`nanosTimeout <= 0`**：快速路径已失败（许可不足或被公平性挡住）时不等待，直接返回 `false`；如果快速路径成功则返回 `true`。注意超时值通过 `unit.toNanos(timeout)` 转换，`timeout` 很长的负数可能溢出转换，仍按 `nanosTimeout <= 0` 处理。
4. **进入统一 acquire**：`acquire(null, arg, true, true, true, System.nanoTime() + nanosTimeout)`，`timed=true`，`time` 是绝对 deadline。循环中当 `time - System.nanoTime() <= 0` 时退出等待，`cancelAcquire` 返回 `0`，方法返回 `false`。
5. **返回值映射**：`stat > 0` → 成功 `true`；`stat == 0` → 超时 `false`；`stat < 0` → 被中断，抛 `InterruptedException`。

和 `CountDownLatch.await(timeout)` 一样，`tryAcquire(timeout)` 返回 `false` 的准确含义是“在超时前没有成功获取到”，并不保证返回那一刻许可仍然不足：`release` 可能恰好在 deadline 附近完成，而定时分支因 `time - System.nanoTime() <= 0` 已决定退出。需要确认结果时可以在超时返回后调用 `tryAcquire(0, TimeUnit.SECONDS)` 或 `availablePermits()` 做一次复核。

### Immediate Attempt: tryAcquire Barging Semantics

不带超时的两个方法完全绕过公平调度：

```java
public boolean tryAcquire() {
    return sync.nonfairTryAcquireShared(1) >= 0;
}

public boolean tryAcquire(int permits) {
    if (permits < 0) throw new IllegalArgumentException();
    return sync.nonfairTryAcquireShared(permits) >= 0;
}
```

- 不管构造时 `fair` 是 true 还是 false，`tryAcquire()` 都直接 CAS 扣减可用许可；只要当前 `state >= 1` 就返回 `true`，哪怕队列里已经排着更早的 `acquire()` 等待者。
- `tryAcquire(n)` 则要求 `state >= n` 才能一次性 CAS 成功；不够就直接返回 `false`，不修改 `state`，不入队。
- 失败没有副作用，成功则扣减许可（和 `acquire` 成功等价），因此成功之后仍需配对 `release`。
- 如果既想“立即判断、不想等”，又想尊重公平设置并检测入口中断，用 `tryAcquire(0, TimeUnit.SECONDS)` 或 `tryAcquire(1, 0, TimeUnit.SECONDS)`：它走 `tryAcquireSharedNanos`，先 `Thread.interrupted()`，再走 `tryAcquireShared`（公平模式会检查前驱），超时 `<= 0` 时不够就返回 `false`。Javadoc 说它“almost equivalent”于 `tryAcquire()`，差异就是遵守公平与检测中断。
- 注意 `acquire(0)` 与 `tryAcquire(0)` 也不是一回事：`tryAcquire(0)` 直接 `nonfairTryAcquireShared(0) >= 0`，相当于仅当 `state >= 0` 时成功且不扣许可；`acquire(0)` 走正常获取路径，非公平且 `state >= 0` 时立即成功、不扣许可，但 `state < 0` 时会排队等待计数回正，公平模式若有前驱（`hasQueuedPredecessors()` 为 true）还会先排队。

### Fairness and Multi-Permit Requests

`FairSync` 的公平性只体现在 `tryAcquireShared` 开头的 `hasQueuedPredecessors()`：有前驱就返回 `-1`，不尝试 CAS。这个检查发生在无锁循环内部，所以 Javadoc 强调 FIFO 只作用于“方法内部的特定执行点”：

- 两个线程谁先调用 `acquire()` 并不能保证谁先到达排序点；线程可能在调用方法后被调度挂起，另一个线程先到达并完成 CAS。
- 谁先从 `acquire()` 返回也不能用来推断真实到达时间顺序；返回快慢受调度、唤醒重试、竞争影响。
- 公平模式也**不保证等待中的大请求一定能先于后来者凑齐**：公平只保证“新来者在有前驱时不能插队”，但队首请求需要 `n` 个许可时，即使当前有少于 `n` 的许可空闲，后面的小请求也一律排在它后面，这就是**队头阻塞（head-of-line blocking）**；反过来非公平模式允许后面较小的请求直接 CAS 抢走部分可用许可，队首大请求可能被无限期推迟。
- 多许可方法比循环调用 `acquire()` 更高效且原子，但 Javadoc 明确说它们不建立优先级：例如线程 A 调用 `acquire(3)`、线程 B 调用 `acquire(2)`，当只有 2 个许可可用时，不保证 B 能拿到这 2 个——除非 B 的调用先到且信号量是公平模式（此时 B 排在 A 前，B 在前、A 的大请求在后；反过来 A 在前则 B 被队头阻塞）。

JDK 25 中 AQS 共享获取不再是 JDK 8 的 `doAcquireShared` / `doAcquireSharedInterruptibly` / `doAcquireSharedNanos` 三套方法，而是统一到 `acquire(node, arg, shared, interruptible, timed, time)`。`Semaphore` 在其中的关键行为：

- **快速路径**：`tryAcquireShared(arg) >= 0` 直接成功，返回 `1`；对 `Semaphore` 而言返回的剩余许可数只用于判定 `>= 0`，不再按“剩余数 > 0 才继续传播”处理。
- **入队与挂起**：失败后 `node = new SharedNode()`，CAS 设置前驱/后继挂到队列；在第一节点或前驱有效时重试 `tryAcquireShared`，否则设 `WAITING` 并 `LockSupport.park`。
- **成为新 head**：成功且节点是第一等待者（`first` 为 true）时，把 `head` 指向自己、清空旧头连接，并调用 `signalNextIfShared(node)` 继续唤醒后继共享节点。注意 JDK 25 的 `acquire` 在共享成功成为新 head 时**无条件**调用 `signalNextIfShared`，不根据 `tryAcquireShared` 返回的是 0 还是正数决定是否传播；后继被唤醒后自己重试，许可不够就重新 park。
- **取消**：`interruptible=true` 且等待中被中断，或 `timed=true` 且超时，走 `cancelAcquire` 把节点标为 `CANCELLED` 并在需要时 `signalNext` 接力唤醒后继；超时返回 `0`，中断返回负值。

## release

`release()` 与 `release(int permits)` 是信号量最自由也最容易误用的部分：

```java
public void release() {
    sync.releaseShared(1);
}

public void release(int permits) {
    if (permits < 0) throw new IllegalArgumentException();
    sync.releaseShared(permits);
}
```

`release` 的完整路径：

1. **参数校验**：`release(n)` 要求 `n >= 0`，负数抛 `IllegalArgumentException`；`release(0)` 合法。
2. **AQS `releaseShared(arg)`**：调用子类的 `tryReleaseShared(arg)`；若返回 `true`，调用 `signalNext(head)` 唤醒队首等待者并返回 `true`；若返回 `false`，不唤醒，返回 `false`。
3. **`Sync.tryReleaseShared`**：对 `state` 做 CAS 加法；若 `next < current` 抛 `Error("Maximum permit count exceeded")`；CAS 成功返回 `true`。
4. **唤醒与重试**：与 `CountDownLatch` 相反，`Semaphore.tryReleaseShared` 只要 CAS 成功就返回 `true`，所以**每次成功 `release` 都会 `signalNext(head)`**，即使 `state` 仍然不足（例如队首请求 5 个、这次只释放 1 个，或者初始许可为负还没补到 0）。被唤醒的队首只是获得一次重新检查的机会：`tryAcquireShared` 发现不够就再次 park。
5. **传播**：被唤醒者如果成功拿到许可并成为新 `head`，会调用 `signalNextIfShared(node)` 唤醒下一个 `SharedNode`；下一个同样重试。若许可只够一个，后继醒来发现不够会继续等；若许可一次放行了多个（例如 `release(3)` 或初始有余额），就能连续接力唤醒多个等待者。非公平模式下，被唤醒者返回重试前，新来的 `acquire` 线程可能已用 CAS 把许可抢走，于是被唤醒者重新 park，等待下一次 `release`。

几个必须理解清楚的语义：

- **没有所有权，也不检查释放者**：任何线程都可以调用 `release()`，不管它是否调用过 `acquire()`；甚至可以在没有线程持有许可时直接 `release()`，把 `availablePermits()` 抬高。Javadoc 说“正确使用由应用层的编程约定保证”。
- **不限制最大许可数**：初始许可 1 的信号量，连续 `release()` 两次后可用许可变成 2；它不会报错（直到 int 溢出抛 `Error`）。这使“重复 release”成为典型 bug：一个线程误释放会让信号量容量悄悄变大，限流/互斥失效。
- **二元信号量可被非持有者释放**：`new Semaphore(1)` 的互斥用法允许线程 A 持有、线程 B 释放，适合事件交接、死锁恢复等；但因为没有 owner，它不可重入（同一线程再次 `acquire()` 会阻塞自己），也不提供 `Lock` 的 `lockInterruptibly` / 条件队列等语义；需要所有权、可重入、Condition 时用 `ReentrantLock`。
- **`release(0)` 的特殊路径**：`permits == 0` 不违规，`tryReleaseShared(0)` 计算 `next == current`，`next < current` 不成立，CAS(current, current) 成功并返回 `true`；`releaseShared(0)` 因此仍会调用 `signalNext(head)`。它不改变许可数，但可能制造一次无意义唤醒（被唤醒者发现不够又 park）；不要把 `release(0)` 当成绝对无副作用的空操作。
- **溢出的错误类型是 `Error` 而非 `Exception`**：`release` 导致 int 回绕时抛 `Error("Maximum permit count exceeded")`，这是不可恢复的计数损坏信号；同样 `reducePermits` 下溢抛 `Error("Permit count underflow")`。

![Semaphore：acquire 原子扣减与 release 唤醒链](./img/semaphore-acquire-release-flow-sketch.svg)

<p style="text-align: center;">图 2. acquire 与 release 的完整路径：tryAcquireShared 在 NonfairSync 直接 CAS、在 FairSync 先查 hasQueuedPredecessors；许可不足时返回负值，进入 AQS JDK 25 统一 acquire，SharedNode 入队 park，被 signalNext 唤醒后重试；成功成为新 head 时 signalNextIfShared 接力唤醒后继；release 通过 tryReleaseShared 做带溢出检查的 CAS 加法，成功一律返回 true 并触发 releaseShared 的 signalNext(head)，被唤醒者只获得重试机会，不够会重新 park；底部列出负许可、drain、reduce、release(0)、acquire(0)、acquireUninterruptibly 等边界</p>

## Example

### Official Object Pool Example: Semaphore for Quota, Lock for Pool Consistency

JDK Javadoc 中的 `Pool` 是理解“信号量与池一致性分离”的经典例子：

```java
class Pool {
    private static final int MAX_AVAILABLE = 100;
    private final Semaphore available = new Semaphore(MAX_AVAILABLE, true);

    public Object getItem() throws InterruptedException {
        available.acquire();
        return getNextAvailableItem();
    }

    public void putItem(Object x) {
        if (markAsUnused(x))
            available.release();
    }

    // Not a particularly efficient data structure; just for demo
    protected Object[] items = ...; // whatever kinds of items being managed
    protected boolean[] used = new boolean[MAX_AVAILABLE];

    protected synchronized Object getNextAvailableItem() {
        for (int i = 0; i < MAX_AVAILABLE; ++i) {
            if (!used[i]) {
                used[i] = true;
                return items[i];
            }
        }
        return null; // not reached
    }

    protected synchronized boolean markAsUnused(Object item) {
        for (int i = 0; i < MAX_AVAILABLE; ++i) {
            if (item == items[i]) {
                if (used[i]) {
                    used[i] = false;
                    return true;
                } else
                    return false;
            }
        }
        return false;
    }
}
```

要点：

- `available` 初始化为公平模式，保护资源访问时减少线程长期拿不到资源的风险；但用公平换取吞吐要看场景。
- `getItem()` 先 `acquire()` 再调用 `synchronized getNextAvailableItem()`。**`acquire()` 时没有持有对象池内部的锁**，否则已持有池锁的线程若在 `acquire` 阻塞，就没有线程能完成归还并释放许可。
- `getNextAvailableItem()` 和 `markAsUnused()` 用 `synchronized` 保护 `used[]`，与 `Semaphore` 的许可计数是两层同步：信号量只保证“最多 100 个调用同时进入”，池一致性靠锁保证。
- `putItem()` 只有在 `markAsUnused(x)` 返回 true（确实从“已使用”翻转为“未使用”）时才 `release()`；如果重复归还同一个对象或归还未知对象，`markAsUnused` 返回 false，不释放许可，避免重复 `release` 抬高许可数。
- 若 `getItem()` 在 `acquire()` 成功之后、返回资源之前抛异常（当前简单实现不会，但生产代码可能），必须确保对应许可最终被归还，否则容量泄漏。

### Rate Limiting and Concurrency Gates

固定并发上限的最短写法：

```java
Semaphore permits = new Semaphore(10); // 最多 10 个并发

void handle() throws InterruptedException {
    permits.acquire();
    try {
        doWork();
    } finally {
        permits.release();
    }
}
```

- `acquire()` 必须放在 `try` **外面**（或明确记录“已成功获取”）：如果 `acquire()` 抛 `InterruptedException`，当前线程没有拿到许可，此时进入 `finally` 调 `release()` 会凭空增加许可。若把 `acquire()` 放 `try` 内、`finally` 无条件 `release()`，就会产生这个 bug。
- 若业务允许放弃等待，用超时版本：

```java
if (permits.tryAcquire(200, TimeUnit.MILLISECONDS)) {
    try {
        doWork();
    } finally {
        permits.release();
    }
} else {
    // 超时或未抢到：此时没有持有许可，不要 release
}
```

- 用 `tryAcquire()` 做非阻塞快速失败时，成功后才需要 `release()`；失败分支不要释放。
- 多许可一次性申请，例如批量任务一次要 3 个槽位：

```java
permits.acquire(3);
try {
    runBatchOfThree();
} finally {
    permits.release(3);
}
```

不要写成循环 `for (int i = 0; i < 3; i++) permits.acquire();`：循环版会逐个占有许可，持有 1、2 个时若阻塞，会与其他批量线程互相等待造成死锁；`acquire(3)` 在 `state >= 3` 时一次性 CAS 扣减，不会半拿。

### Binary Semaphore and Cross-Thread Handoff

```java
Semaphore signal = new Semaphore(0);

// 等待方
void awaitReady() throws InterruptedException {
    signal.acquire(); // state 0 → 阻塞，直到有人 release
    // 进入就绪状态
}

// 通知方（可以是任意线程）
void onReady() {
    signal.release(); // state 0 → 1，唤醒等待方
}
```

- `new Semaphore(0)` 表示初始无许可，适合“事件/就绪信号”式交接；如果通知发生在等待之前，`release()` 把 `state` 加到 1，等待方后来的 `acquire()` 会立即成功，相当于一次性事件被记住。
- 若要多次通知，用 `Semaphore` 计数要小心每次通知都对应一次消费；重复通知会累积许可。
- 二元互斥（`new Semaphore(1)`）可用于“任意线程释放”场景，例如超时监控主动释放许可让阻塞线程继续走清理流程（死锁恢复），但必须确保业务状态机允许这种非持有者释放；不要用它替代 `ReentrantLock` 处理需要 owner/重入的临界区。
- `new Semaphore(0)` 的等待者同样遵守公平参数：公平模式按队列顺序放行，非公平模式被唤醒者可能被后来 `tryAcquire` 抢走事件。

### Boundaries and Anti-Patterns Quick Reference

![Semaphore 公平性边界与使用边界](./img/semaphore-fairness-boundaries-sketch.svg)

<p style="text-align: center;">图 3. Semaphore 的公平性与使用边界：上方时序对比公平模式（hasQueuedPredecessors 让 T3 排在已等待的 T2 后）与非公平模式（T3 直接 CAS 抢走 state=1 的许可，T2 被唤醒后发现许可已无并重新 park）；左中给出多许可队头阻塞（state=4、队首 T1 请求 5 时公平模式拒绝 T2 拿 1，非公平模式 T2 可插队拿走 1）以及 acquire(n) 原子全拿如何避免 hold-and-wait；右中列出 API 的公平/中断对照；底部列使用边界：二元信号量无所有权不可重入、permits>1 不保护共享变量、对象池先 acquire 后取资源、acquire 抛异常时不 release、release 超量/负许可等</p>

| 对比项 | Semaphore | ReentrantLock | CountDownLatch | CyclicBarrier | Phaser |
| :-- | :-- | :-- | :-- | :-- | :-- |
| 内部状态 | AQS 共享模式，`state` 为许可数，可增可减可为负 | AQS 独占模式，`state` 为持锁重入次数 | AQS 共享模式，`state` 为剩余计数，只减到 0 | `ReentrantLock` + `Condition` + `Generation` | AQS 共享模式，`state` 编码 phase/parties/arrivals |
| 所有权 | **无**，任意线程可 `release` | 有 owner，只能持有者 `unlock` | 无所有权，任意线程可 `countDown` | 无所有权，参与线程 `await` | 无所有权，可注册/注销 party |
| 复用 | 可反复 acquire/release | 可反复 lock/unlock，可重入 | 一次性，归零后不能重装 | 每轮自动换代，可循环 | 多 phase 循环推进 |
| 获取失败行为 | 许可不足排队 park；多许可全拿才扣 | 竞争失败排队 park；可重入 | `await` 等待计数归零 | 参与方到达前 `await` 阻塞 | 等待 phase 推进/到达数满足 |
| 典型用途 | 限流、资源池配额、二元信号量、事件计数 | 临界区互斥、条件等待 | 启动闸门、等待 N 个任务结束 | 固定方多轮同步 | 动态参与方多阶段同步 |

选择建议：

- 限制“同时做某事的线程数”、管理资源池配额或跨线程 `release` → `Semaphore`；
- 需要互斥且持有者才能释放、可重入、支持 `Condition` → `ReentrantLock`；
- 等 N 个一次性事件全部完成 → `CountDownLatch`；
- 固定 N 方互相等待并循环复用 → `CyclicBarrier`；
- 参与方动态变化、多阶段推进 → `Phaser`。

## Summary

- `Semaphore` 组合 `private final Sync sync`（`Sync extends AbstractQueuedSynchronizer`），用 AQS 的 `volatile int state` 表示可用许可数；构造器允许初始 `permits` 为负（欠账），0 和正数也合法。
- `Sync` 提供 `nonfairTryAcquireShared`（`remaining < 0` 直接返回负值，不足不扣；`remaining >= 0` 时 CAS 一次性扣减并返回剩余数）、`tryReleaseShared`（带 `next < current` 溢出检查的 CAS 加法，成功一律返回 true）、`reducePermits`（带 `next > current` 下溢检查的 CAS 减法，不检查是否足够、结果可为负）与 `drainPermits`（CAS 置 0 并返回旧值，旧值可为负）。
- `NonfairSync.tryAcquireShared` 直接调 `nonfairTryAcquireShared`；`FairSync.tryAcquireShared` 在 CAS 循环开头检查 `hasQueuedPredecessors()`，有前驱就返回 `-1` 不插队；`isFair()` 用 `instanceof FairSync` 判断。
- `acquire()` / `acquire(n)` 走 `acquireSharedInterruptibly`：入口 `Thread.interrupted()` 优先抛 IE；快速路径失败后进入 JDK 25 统一的 `acquire(null, arg, true, true, false, 0L)`，以 `SharedNode` 入队、park、唤醒重试，中断时 `cancelAcquire` 取消并抛 IE。
- `acquireUninterruptibly()` / `acquireUninterruptibly(n)` 走 `acquireShared`（`interruptible=false`）：等待中被中断不取消、队列位置不变，成功返回前恢复中断标志。
- `tryAcquire()` / `tryAcquire(n)` 直接 `nonfairTryAcquireShared`，无视 `fair` 且可插队；`tryAcquire(timeout, unit)` 走 `tryAcquireSharedNanos`，遵守公平并检测中断，超时 `<=0` 不等待。
- `release()` / `release(n)` 走 `releaseShared`，无所有权检查和上限检查；`tryReleaseShared` 每次 CAS 成功都返回 true，因此每次成功 `release` 都会 `signalNext(head)` 唤醒队首重试；被唤醒者不够许可则再次 park；成为新 head 的成功者通过 `signalNextIfShared` 接力唤醒下一个共享节点。
- JDK 25 AQS 的共享获取统一到 `acquire(...)` 与 `SharedNode`，不再有旧版按 `tryAcquireShared` 返回值大小决定传播的 `setHeadAndPropagate`/`doReleaseShared`；`Semaphore` 返回的 `remaining` 仍用于 `tryAcquire` 的 `>= 0` 判断，但 AQS 成功成为新 head 时无条件 `signalNextIfShared`。
- 内存可见性：`release` 之前的操作 happen-before 另一线程成功 `acquire` 之后的操作，来源是 `state` 的 volatile 写读/CAS 与 AQS 队列唤醒链；许可数 > 1 时多个持有者可并发执行，共享可变状态仍需额外锁或并发容器。

## Pitfalls Checklist

1. **`acquire()` 放在 `try` 之前，或显式记录是否成功**：`acquire()` 抛 `InterruptedException` 时没有持有许可，若在 `finally` 中无条件 `release()` 会凭空增加许可，导致限流失效。
2. **`acquire(n)` 不要拆成 n 次 `acquire()`**：循环获取会逐个占有许可，持有一部分时阻塞会把其他批量请求互相卡死；`acquire(n)` 在 `state >= n` 时一次性 CAS 扣减，失败不占任何许可。
3. **重复 `release` 不会报错，会悄悄抬高许可数**：没有所有权检查，也没有“不得超过初始值”的限制；对象池等封装必须在内部确认资源确实已归还（如 `markAsUnused` 返回 true）才 `release()`，否则容量永久变大。
4. **`release()` 可由非持有者调用，但这是双刃剑**：二元信号量可跨线程交接/死锁恢复；若不按约定调用，任何线程都能释放。它不可重入，也不能提供 `Lock` 的 owner/条件语义。
5. **公平模式下的 `tryAcquire()` 仍会插队**：无超时 `tryAcquire()` / `tryAcquire(n)` 无视 `fair`，直接 CAS 抢许可；需要尊重公平又立即返回时用 `tryAcquire(0, TimeUnit.SECONDS)`（它还检测入口中断）。
6. **公平不等于按调用时间严格排队**：FIFO 只作用于方法内部的排序点，到达顺序受调度影响；公平也不承诺实时性，只防止新来者在有前驱时插队（`hasQueuedPredecessors`）。
7. **公平模式可能队头阻塞，非公平模式可能饿死大请求**：队首 `acquire(5)` 等许可时，公平模式会拦住后面 `acquire(1)`；非公平模式则让小请求不断抢走部分许可。按业务拆分信号量，给大请求配超时/中断。
8. **`acquire(n)` 超时/中断不会扣一半许可**：失败时 `state` 未被修改，不需要补偿 `release`；取消的 `SharedNode` 由 `cancelAcquire` 标记，唤醒链跳过它。
9. **初始 `permits` 可以为负，`availablePermits()` 也可为负**：`new Semaphore(-2)` 后必须先 `release` 补到可用，`acquire` 才能成功；监控和断言不要假设许可数永远 `>= 0`。
10. **`drainPermits()` 把 `state` 置 0 并返回旧值**：负值时返回负值并把计数“抹平”到 0；如果有许可仍被其他线程持有，drain 之后它们归还的 `release` 会让许可重新增长，重置语义要配合业务生命周期。
11. **`reducePermits` 只防 int 回绕，不防“许可不够”**：protected 方法，子类调用时 `current - reduction` 可以为负；下溢回绕才抛 `Error("Permit count underflow")`。普通业务不要依赖它做校验。
12. **`release(n)` 溢出抛 `Error`，不是 `Exception`**：`Maximum permit count exceeded` 表示 int 计数已回绕，通常意味着巨大 bug（例如死循环 release）；不要用 `catch (Exception)` 试图恢复，应在编码和测试阶段避免。
13. **`acquireUninterruptibly()` 被中断不会取消**：它消费中断位后继续等待，直到成功返回前才 `interrupt()` 恢复；若线程永远拿不到许可，就无法用中断让它退出。需要可取消等待时使用 `acquire()` 或带超时 `tryAcquire`。
14. **超时 `false` 不等于此刻一定没有许可**：`tryAcquire(timeout)` 的定时分支在 deadline 判断超时后可能不再检查 `state`；需要确认可再调用 `tryAcquire(0, TimeUnit.SECONDS)` 或重新设计重试，别把“返回 false”当作“永远没抢到”的证明。
15. **不要在 `Lock` 保护池状态时调用 `acquire()`**：持有池锁再 `acquire` 会让“归还资源并 release”的线程也拿不到锁，造成死锁；池内部锁只包住 `getNextAvailableItem` / `markAsUnused` 这类短临界区，`acquire` 在锁外。
16. **`permits > 1` 不是互斥锁**：它只限制同时进入的线程总数，多个持有者可以同时读写共享变量；共享状态仍需 `synchronized`、`ReentrantLock` 或并发容器保护。
17. **JDK 25 AQS 源码形态已变**：不要按 JDK 8 的 `doAcquireSharedInterruptibly`、`doAcquireSharedNanos`、`setHeadAndPropagate`、`doReleaseShared`、`PROPAGATE` 去理解 `Semaphore`；当前是统一 `acquire(...)` + `SharedNode` + `signalNext` / `signalNextIfShared`，`tryReleaseShared` 每次成功都会触发 `signalNext(head)`。
18. **`availablePermits()` / `getQueueLength()` / `hasQueuedThreads()` 只用于观测**：它们是瞬时估算或快照，不能替代 `acquire` 做同步控制；用轮询 `availablePermits()` 自旋获取许可既浪费 CPU，又会绕过公平队列。

## Links

- [Concurrency](/docs/CS/Java/JDK/Concurrency/Concurrency.md)
- [AQS](/docs/CS/Java/JDK/Concurrency/AQS.md)
- [Lock](/docs/CS/Java/JDK/Concurrency/Lock.md)
- [ReentrantLock](/docs/CS/Java/JDK/Concurrency/ReentrantLock.md)
- [CountDownLatch](/docs/CS/Java/JDK/Concurrency/CountDownLatch.md)
- [CyclicBarrier](/docs/CS/Java/JDK/Concurrency/CyclicBarrier.md)

## References

1. [OpenJDK jdk25u: Semaphore.java (jdk-25.0.5-ga)](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/java.base/share/classes/java/util/concurrent/Semaphore.java)
2. [OpenJDK jdk25u: AbstractQueuedSynchronizer.java (jdk-25.0.5-ga)](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/java.base/share/classes/java/util/concurrent/locks/AbstractQueuedSynchronizer.java)
3. [Java SE 25 API: java.util.concurrent.Semaphore](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/Semaphore.html)
4. [Java SE 25 API: java.util.concurrent.locks.AbstractQueuedSynchronizer](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/locks/AbstractQueuedSynchronizer.html)
5. [Java SE 25 API: java.util.concurrent.locks.Lock](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/locks/Lock.html)
6. [Java SE 25 API: java.util.concurrent Package Memory Visibility](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/package-summary.html#MemoryVisibility)