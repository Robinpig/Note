## Introduction

`CyclicBarrier` 是一种**可循环复用的固定参与方栅栏**：一组固定数量（`parties`）的线程各自完成本阶段工作后调用 `await()` 互相等待，直到所有方都到达屏障点；随后栅栏“翻越（trip）”，所有线程继续执行下一阶段，并自动进入下一代（generation），因此可以重复使用。它和一次性倒计数的 [CountDownLatch](/docs/CS/Java/JDK/Concurrency/CountDownLatch.md) 不同：`CountDownLatch` 是外部事件递减计数、`countDown()` 不阻塞；`CyclicBarrier` 是参与线程之间互相等待、每个参与方都必须到达。

`CyclicBarrier` 还支持一个可选的 `Runnable barrierCommand`（屏障动作）：它在**最后到达的线程**进入屏障后、任何等待线程被释放之前执行一次，适合做阶段汇总（如合并上一阶段结果、更新共享状态）。如果屏障动作不依赖其他方处于挂起状态，也可以在释放后由某个参与者执行额外逻辑——`await()` 返回当前线程的**到达序号**（arrival index）：第一个到达的线程得到 `parties - 1`，最后一个到达的线程得到 `0`。

它采用**全有或全无（all-or-none）的破坏模型**：只要有一个线程因中断、超时、屏障动作异常或 `reset()` 提前离开屏障点，同一代的所有其他等待者都会以 `BrokenBarrierException` 异常离开（若同时被中断则可能得到 `InterruptedException`）；当前 `Generation` 被标记为 `broken`，在 `reset()` 或换新对象之前不能继续正常使用。

![CyclicBarrier 架构：ReentrantLock + Condition + Generation](./img/cyclicbarrier-architecture-sketch.svg)

<p style="text-align: center;">图 1. CyclicBarrier 架构：CyclicBarrier 通过组合持有默认非公平 ReentrantLock、由该锁派生的 Condition trip、final int parties、int count、final Runnable barrierCommand 与 Generation generation；count/generation/Generation.broken 全部只在持有 lock 时读写；每次 await 在锁内执行 int index = --count，非最后到达者在 trip 上 await/awaitNanos；最后到达者（index == 0）执行 barrierCommand，成功后 nextGeneration() 调 trip.signalAll()、count=parties、generation=new Generation() 并返回 0；到达序号由锁内 --count 决定（首个到达 parties-1，最后到达 0）；内存可见性由 ReentrantLock 的 unlock/lock 与 Condition 等待建立</p>

JDK 25 的核心字段、构造器与两个代际辅助方法：

```java
public class CyclicBarrier {
    private static class Generation {
        Generation() {}                 // prevent access constructor creation
        boolean broken;                 // initially false
    }

    /** The lock for guarding barrier entry */
    private final ReentrantLock lock = new ReentrantLock();
    /** Condition to wait on until tripped */
    private final Condition trip = lock.newCondition();
    /** The number of parties */
    private final int parties;
    /** The command to run when tripped */
    private final Runnable barrierCommand;
    /** The current generation */
    private Generation generation = new Generation();
    /** Number of parties still waiting. Counts down from parties to 0
     * on each generation. It is reset to parties on each new
     * generation or when broken. */
    private int count;

    public CyclicBarrier(int parties, Runnable barrierAction) {
        if (parties <= 0) throw new IllegalArgumentException();
        this.parties = parties;
        this.count = parties;
        this.barrierCommand = barrierAction;
    }

    public CyclicBarrier(int parties) {
        this(parties, null);
    }

    public int getParties() {
        return parties;
    }

    private void nextGeneration() {
        // signal completion of last generation
        trip.signalAll();
        // set up next generation
        count = parties;
        generation = new Generation();
    }

    private void breakBarrier() {
        generation.broken = true;
        count = parties;
        trip.signalAll();
    }
}
```

理解实现的几个入口点：

- `CyclicBarrier` **不是** AQS 的子类，而是组合了一个 `ReentrantLock` 与一个 `Condition`；互斥与等待都由这把锁和条件队列完成。
- `lock` 默认是**非公平**锁；多个线程同时到达 `await()` 时，谁先成功 `lock()` 取决于调度，因此“到达序号”表示锁内递减顺序，不等同于墙上时钟到达顺序或线程 ID 顺序。
- `parties <= 0` 抛 `IllegalArgumentException`（不是只拒绝负数）；`parties == 1` 合法，每次 `await()` 都立即成为最后到达者并触发命令。
- `barrierCommand` 可以为 `null`；`CyclicBarrier(int parties)` 等价于 `this(parties, null)`。
- `count` 与 `generation.broken` 都是普通字段，没有 `volatile`/`AtomicInteger`，因为所有访问路径（`dowait`、`reset`、`isBroken`、`getNumberWaiting`）都先获取 `lock`；锁的 release/acquire 保证可见性。
- `parties` 是 `final`，`getParties()` 直接返回，无需加锁。

## Generation

`Generation` 是理解“循环”和“损坏”的关键：每次屏障被翻越或重置，都会创建一个新的 `Generation` 实例；等待线程在进入 `dowait` 时把当前 `generation` 保存到局部变量 `g`，醒来后用 `g != generation` 判断自己经历的那一代是否已经正常翻越，用 `g.broken` 判断那一代是否已被破坏。

```java
private static class Generation {
    Generation() {}                 // prevent access constructor creation
    boolean broken;                 // initially false
}
```

- 任一时刻只有一个 **active generation**（`generation` 字段指向的当前代），`count` 只对它有意义；
- 旧代可能仍被正在等待的线程通过栈上的局部变量 `g` 引用；旧代对象可能已被翻越（`broken == false` 且已被替换）或已损坏（`broken == true`），但不再接收新的 `await`；
- 翻越后 `generation = new Generation()`：旧等待者检查 `g != generation` 且 `g.broken == false`，正常返回旧 `index`；
- `breakBarrier()` 不创建新代，只把当前代标为 `broken = true`；后续新来的 `await` 捕获这个已 broken 的 `g`，直接抛 `BrokenBarrierException`；
- `reset()` 先 `breakBarrier()` 把旧代标坏（唤醒旧等待者），再 `nextGeneration()` 建立新代（新 `Generation`、`count = parties`）。

## await

`await()` / `await(timeout, unit)` 都调用同一个 `dowait`：

```java
public int await() throws InterruptedException, BrokenBarrierException {
    try {
        return dowait(false, 0L);
    } catch (TimeoutException toe) {
        throw new Error(toe); // cannot happen
    }
}

public int await(long timeout, TimeUnit unit)
    throws InterruptedException,
           BrokenBarrierException,
           TimeoutException {
    return dowait(true, unit.toNanos(timeout));
}
```

`await()` 声明中不包含 `TimeoutException`，内部以 `catch (TimeoutException toe) { throw new Error(toe); }` 兜底；因为 `timed == false` 时 `dowait` 不会走超时抛出分支，所以正常不会触发。`await(timeout, unit)` 把超时换算成纳秒传给 `dowait(true, nanos)`。

### dowait Main Flow

JDK 25 的完整实现：

```java
private int dowait(boolean timed, long nanos)
    throws InterruptedException, BrokenBarrierException,
           TimeoutException {
    final ReentrantLock lock = this.lock;
    lock.lock();
    try {
        final Generation g = generation;

        if (g.broken)
            throw new BrokenBarrierException();

        if (Thread.interrupted()) {
            breakBarrier();
            throw new InterruptedException();
        }

        int index = --count;
        if (index == 0) {  // tripped
            Runnable command = barrierCommand;
            if (command != null) {
                try {
                    command.run();
                } catch (Throwable ex) {
                    breakBarrier();
                    throw ex;
                }
            }
            nextGeneration();
            return 0;
        }

        // loop until tripped, broken, interrupted, or timed out
        for (;;) {
            try {
                if (!timed)
                    trip.await();
                else if (nanos > 0L)
                    nanos = trip.awaitNanos(nanos);
            } catch (InterruptedException ie) {
                if (g == generation && ! g.broken) {
                    breakBarrier();
                    throw ie;
                } else {
                    // We're about to finish waiting even if we had not
                    // been interrupted, so this interrupt is deemed to
                    // "belong" to subsequent execution.
                    Thread.currentThread().interrupt();
                }
            }

            if (g.broken)
                throw new BrokenBarrierException();

            if (g != generation)
                return index;

            if (timed && nanos <= 0L) {
                breakBarrier();
                throw new TimeoutException();
            }
        }
    } finally {
        lock.unlock();
    }
}
```

可以按锁内的顺序拆成五步：

1. **获取锁与检查当前代**：`lock.lock()` 后把 `generation` 存入局部 `g`。如果 `g.broken` 已经为 true，直接抛 `BrokenBarrierException`，不修改 `count`。
2. **检查入口中断**：`Thread.interrupted()` 读取并清除中断标志；若入口已中断，先 `breakBarrier()` 把当前代标坏并唤醒所有等待者，再抛 `InterruptedException`。因此入口中断的线程不会执行 `--count`，也不会“顺手把这一轮凑齐”。
3. **占位并决定角色**：`int index = --count;` 在锁内递减计数。`index == 0` 表示自己是最后到达者；`index` 取值范围是 `parties - 1, parties - 2, ..., 0`，这也是非最后到达者 `await()` 正常返回时得到的值。
4. **最后到达者路径**：执行可选的 `barrierCommand`，成功后 `nextGeneration()` 唤醒所有等待者、重置 `count`、换新 `Generation`，返回 `0`。如果命令抛出任何 `Throwable`（含 `Error`），先 `breakBarrier()` 再原样抛出；此时命令抛出的异常只在最后到达线程中传播，其他等待者醒来看到 `g.broken` 抛 `BrokenBarrierException`。
5. **非最后到达者路径**：进入 `for (;;)` 等待循环，直到以下三种退出之一：
   - 醒来发现 `g.broken == true` → 抛 `BrokenBarrierException`（注意先检查 broken，再检查换代：`reset()` 会同时标坏旧代并建新代，旧等待者必须走 broken 分支而不是按正常换代返回）；
   - 醒来发现 `g != generation` → 说明自己的那一代已正常翻越，返回 `index`；
   - 定时等待且 `nanos <= 0L` → `breakBarrier()` 把整代标坏后抛 `TimeoutException`。

### Waiting Details for Non-Last Arrivals

- **不定时 `await()`**：`timed == false`，每轮循环调用 `trip.await()`；`ReentrantLock` 的 `ConditionObject.await` 会释放锁并挂起，被 `signalAll()` 唤醒或中断后重新获取锁再返回。`await` 本身允许虚假唤醒，所以外面必须包 `for (;;)`，醒来后重新检查 broken / 换代 / 超时。
- **定时 `await(timeout, unit)`**：`timed == true`，只有 `nanos > 0L` 才调用 `trip.awaitNanos(nanos)` 并更新剩余纳秒；如果进入等待时 `nanos <= 0L`（超时为 0 或负数），直接跳过 condition 等待，随后检查完 broken/换代后落到 `if (timed && nanos <= 0L) { breakBarrier(); throw new TimeoutException(); }`——**立即超时并破坏整代**。
- **最后到达者与 `timeout <= 0`**：如果调用者恰好是最后到达者（`index == 0`），即使 `timeout <= 0` 也不会进入等待循环，而是照常执行命令、`nextGeneration()` 并返回 `0`；超时参数只影响“非最后到达者是否睡眠等待”。
- **`awaitNanos` 的剩余时间**：`nanos = trip.awaitNanos(nanos)` 返回值继续作为下一轮的剩余纳秒；只有剩余时间耗尽（`<= 0L`）且该代未换代/未 broken 时才触发超时破坏。
- **`await()` 抛出的 `TimeoutException`**：只在 `dowait(true, ...)` 中出现；`await(timeout, unit)` 的调用者需要捕获。

### Interruption Semantics: Break Current Generation or Leave for Later

`dowait` 的 `catch (InterruptedException ie)` 分两种：

```java
if (g == generation && ! g.broken) {
    breakBarrier();
    throw ie;
} else {
    // We're about to finish waiting even if we had not
    // been interrupted, so this interrupt is deemed to
    // "belong" to subsequent execution.
    Thread.currentThread().interrupt();
}
```

- **`g == generation && !g.broken`**：自己仍在等待的这一代还没翻越也未被破坏，中断属于本轮等待。此时必须 `breakBarrier()` 把整代标坏（其他等待者会收到 `BrokenBarrierException`），再抛出 `InterruptedException`；中断标志已由 `Condition.await` 清除，符合 Javadoc“抛出 `InterruptedException` 且清除中断状态”。
- **`g != generation` 或 `g.broken`**：自己等待的那一代已经正常翻越，或者已经被别人破坏/重置；这次中断来得太晚，不应再影响新代。于是 `Thread.currentThread().interrupt()` 恢复中断标志，然后继续执行后续判断：
  - 若 `g.broken` → 抛 `BrokenBarrierException`（中断标志保留）；
  - 否则 `g != generation` → 正常 `return index`（中断标志保留，调用方稍后可观察到）。
- **入口中断**：`Thread.interrupted()` 在 `--count` 之前；无论当前代是否已经快要 trip，入口中断都会 `breakBarrier()` 并抛 `InterruptedException`。

![CyclicBarrier：dowait 的锁内分支与等待循环](./img/cyclicbarrier-await-flow-sketch.svg)

<p style="text-align: center;">图 2. dowait 的锁内分支：入口 lock.lock() 后保存 generation 快照 g，先查 g.broken 再查 Thread.interrupted()；--count 得 index，index==0 的最后到达者执行 barrierCommand（抛 Throwable 则 breakBarrier 并重抛），成功后 nextGeneration 并返回 0；其余线程在 trip 上 await/awaitNanos，醒来按 catch InterruptedException（当前代未 broken 则破坏并抛 IE，否则恢复中断位）、g.broken、g != generation、timed && nanos <=0 的顺序判定；最后 finally lock.unlock() 保证异常路径也释放锁</p>

## breakBarrier

```java
/**
 * Sets current barrier generation as broken and wakes up everyone.
 * Called only while holding lock.
 */
private void breakBarrier() {
    generation.broken = true;
    count = parties;
    trip.signalAll();
}
```

行为与影响：

- 把当前 `generation.broken` 置为 `true`；**不会创建新 `Generation`**，当前 `generation` 字段仍指向这个已 broken 的对象；
- 把 `count` 重置为 `parties`，这样 `getNumberWaiting()`（`parties - count`）在 broken 后返回 `0`；
- `trip.signalAll()` 唤醒所有在 `trip` 上等待的线程；由于调用者通常正持有 `lock`，等待者要等锁释放后才能逐个重新获取锁，并在 `dowait` 中看到 `g.broken` 抛 `BrokenBarrierException`；
- 之后任何新的 `await` 进入 `dowait` 时捕获的 `g` 就是这个 broken 的 `generation`，第一行 `if (g.broken) throw new BrokenBarrierException()` 直接失败，直到 `reset()` 才换新代；
- 调用点：入口中断、等待中断（当前代未 broken）、超时、`barrierAction` 抛异常、`reset()` 的第一步。

## nextGeneration

```java
/**
 * Updates state on barrier trip and wakes up everyone.
 * Called only while holding lock.
 */
private void nextGeneration() {
    // signal completion of last generation
    trip.signalAll();
    // set up next generation
    count = parties;
    generation = new Generation();
}
```

行为与顺序：

1. 先 `trip.signalAll()` 唤醒旧代的所有等待者；
2. `count = parties` 为新一代重置计数；
3. `generation = new Generation()` 建立全新的、`broken == false` 的当前代；
4. 调用者仍持有 `lock`，所以等待者即使被 `signalAll` 唤醒，也必须等 `dowait` 的 `finally { lock.unlock(); }` 后才能重新获取锁并检查 `g.broken` / `g != generation`；此时看到的是 `g.broken == false`（正常翻越未调用 `breakBarrier`）以及 `g != generation`，于是返回各自的旧 `index`；
5. 调用点：`dowait` 中最后到达者执行 `barrierCommand` 成功之后；`reset()` 中 `breakBarrier()` 之后。

注意 `nextGeneration()` 自身**不会**把旧代标 broken；正常 trip 的旧代 `g.broken` 仍为 false，因此旧等待者能区分“正常换代（`g != generation` 且未 broken）”和“被破坏（`g.broken == true`）”。

### reset

```java
/**
 * Resets the barrier to its initial state.  If any parties are
 * currently waiting at the barrier, they will return with a
 * BrokenBarrierException. Note that resets after
 * a breakage has occurred for other reasons can be complicated to
 * carry out; threads need to re-synchronize in some other way,
 * and choose one to perform the reset.  It may be preferable to
 * instead create a new barrier for subsequent use.
 */
public void reset() {
    final ReentrantLock lock = this.lock;
    lock.lock();
    try {
        breakBarrier();   // break the current generation
        nextGeneration(); // start a new generation
    } finally {
        lock.unlock();
    }
}
```

`reset()` 的两步让语义出现一个容易混淆的组合：

1. `breakBarrier()`：把旧代 `g.broken = true`，`count = parties`，`trip.signalAll()`；
2. `nextGeneration()`：`trip.signalAll()`，`count = parties`，`generation = new Generation()`（`broken == false`）。

因此：

- 正在等待的旧线程醒来时持有的局部 `g` 指向旧代，`g.broken == true`，在 `dowait` 的退出判断中先命中 `if (g.broken) throw new BrokenBarrierException()`，所以它们收到 `BrokenBarrierException`，**不会**按正常换代 `return index`；
- `reset()` 调用者本身不抛异常；`reset()` 返回后，新来的 `await` 捕获的是新 `Generation`，可以重新从 `count = parties` 开始正常等待；
- `isBroken()` 在 `reset()` 后返回 `false`；
- `reset()` 是强行打断当前代，不管其他线程是否已经进行到下一步。Javadoc 提醒：在已经因其他原因 break 之后做 reset 可能很复杂——线程需要通过其他方式重新同步并选出一个线程执行 reset，更可取的是直接创建一个新的 `CyclicBarrier`；
- 不要在 `barrierCommand` 内调用同一对象的 `reset()`：此时 `dowait` 的外层调用栈仍在 `index == 0` 分支中，锁可重入，`reset()` 会把旧代标坏并换新代，随后 `barrierCommand` 返回后 `dowait` 还会再调用一次 `nextGeneration()`，导致旧等待者因旧代 broken 收到 `BrokenBarrierException`，新代计数也被多翻一次，语义被打乱。

## Failure Model

![CyclicBarrier：Generation 换代、破坏与 reset 的 all-or-none 语义](./img/cyclicbarrier-generation-breakage-sketch.svg)

<p style="text-align: center;">图 3. 失败模型：正常 trip 通过 nextGeneration 新建 Generation，旧代保持 broken=false，等待者靠 g != generation return index；breakBarrier 只把当前代 broken 置 true、count 恢复 parties 并 signalAll，不创建新代，后续 await 与同代等待者都抛 BrokenBarrierException；reset 先 breakBarrier 标坏旧代再 nextGeneration 建新代，旧等待者先命中 g.broken 抛 BBE，新 await 可用；失败矩阵列出入口中断/等待中断/超时/屏障动作异常/其他线程 reset 等路径下触发者、其他等待者与代际状态；中断在已换代或已 broken 时恢复中断位并留给后续执行，不破坏新代</p>

| 触发源 | 触发者收到 | 同代其他等待者收到 | 当前代状态 |
| :-- | :-- | :-- | :-- |
| 入口中断位已置位 | `InterruptedException`（先 `breakBarrier`） | `BrokenBarrierException` | `broken = true` |
| 等待中被中断且当前代未 broken | `InterruptedException`（先 `breakBarrier`） | `BrokenBarrierException` | `broken = true` |
| 等待超时 | `TimeoutException`（先 `breakBarrier`） | `BrokenBarrierException` | `broken = true` |
| 最后到达者执行 `barrierCommand` 抛 `Throwable` | 原始异常 `ex`（先 `breakBarrier`） | `BrokenBarrierException` | `broken = true` |
| 其他线程调用 `reset()` | `reset()` 正常返回 | `BrokenBarrierException`（旧代被标坏） | 旧代 broken，当前已是新代 |
| 屏障已 broken 后再次 `await` | `BrokenBarrierException` | `BrokenBarrierException` | 保持 `broken = true` |
| 自己/别人同时被中断 | 可能是 `InterruptedException` | 可能是 `InterruptedException` 或 `BrokenBarrierException` | `broken = true`（若尚未恢复） |

观测接口：

```java
public boolean isBroken() {
    final ReentrantLock lock = this.lock;
    lock.lock();
    try {
        return generation.broken;
    } finally {
        lock.unlock();
    }
}

public int getNumberWaiting() {
    final ReentrantLock lock = this.lock;
    lock.lock();
    try {
        return parties - count;
    } finally {
        lock.unlock();
    }
}
```

- `isBroken()` 在锁内读取 `generation.broken`：自构造或上次 `reset()` 以来，只要发生过中断、超时、屏障动作异常，就为 `true`，直到 `reset()` 建立新代；
- `getNumberWaiting()` 返回 `parties - count`，主要供调试和断言；它不是可靠的控制信号：在最后到达者执行 `barrierCommand` 期间锁被持有，外部调用会阻塞到锁释放；正常 trip 后和 broken 后 `count == parties`，返回 `0`；
- 这两个方法都先 `lock.lock()`，不能把它们当作无锁的监控指标高频轮询。

## Memory Consistency

`CyclicBarrier` 的 Javadoc 明确保证：

> 某线程在调用 `await()` 之前的操作 happen-before 屏障动作（`barrierCommand`）中的操作；屏障动作中的操作又 happen-before 其他线程中对应 `await()` 成功返回之后的操作。

这条链完全来自 `ReentrantLock` 与 `Condition`：

1. **非最后到达线程**：在 `await()` 之前完成业务写，随后在 `dowait` 中 `lock.lock()` 获取锁，再 `--count`，随后 `trip.await()` 释放锁并等待；其释放锁 happens-before 后续成功获取同一把锁的线程（包括最后到达者）。
2. **最后到达线程**：通过 `lock.lock()` 获取锁（与之前各等待者释放锁/最终释放形成的释放获取链），因此能看到所有其他方在 `await()` 之前的写操作；随后在仍持锁状态下执行 `barrierCommand`，命令中的读/写与前面所有阶段的写形成 happens-before。
3. **放行所有等待者**：最后到达线程执行 `trip.signalAll()` 后继续持有锁，直到 `dowait` 的 `finally { lock.unlock(); }`；等待线程被唤醒后必须重新 `lock.lock()`，该获取与最后到达线程的解锁形成 happens-before，因此屏障动作的结果以及对之前各阶段写操作的可见性传递给每个等待者，`await()` 成功返回后即可安全读取。
4. **锁保护屏障自身状态**：`count`、`generation`、`Generation.broken` 都是普通字段，但所有读写都在 `lock` 保护下（`dowait` / `reset` / `isBroken` / `getNumberWaiting` 一致），因此不存在数据竞争；`lock` 是 `final`，构造安全发布。

边界：

- 栅栏只在**阶段切换点**建立 happens-before；同一阶段内多个线程并发读写共享对象仍然需要自己的互斥或并发容器，不能因为有 `CyclicBarrier` 就忽略数据竞争；
- 屏障动作在最后到达线程中执行且持有 `lock`，它通常用于合并/汇总上一阶段的只读结果或写只供下一阶段读取的共享数据；不要在动作里做长时间阻塞或依赖其他线程同时运行的操作，否则所有参与者被拖住；
- `await()` 返回后，所有方都能看到彼此在各自 `await()` 之前的写操作（通过上述传递链），这种“阶段同步点”正是并行分解（fork-join 手工版、行列迭代计算）反复使用同一个 `CyclicBarrier` 的原因。

## Example

### Reusable Parallel Decomposition Loop

并行分解中每个 worker 处理一行，处理完后在屏障处会合；屏障动作由最后到达的线程合并结果或检查收敛条件，所有线程醒来后进入下一轮，直到 `done()` 为真：

```java
class Solver {
    final int N;
    final float[][] data;
    final CyclicBarrier barrier;

    class Worker implements Runnable {
        int myRow;

        Worker(int row) { myRow = row; }

        public void run() {
            while (!done()) {
                processRow(myRow);
                try {
                    int index = barrier.await(1, TimeUnit.SECONDS);
                    if (index == 0) {
                        // 可选：最后到达者（也负责执行 barrierCommand）
                        // 这里可以记录本轮完成；注意不要依赖固定线程总是 index 0
                    }
                } catch (InterruptedException ex) {
                    Thread.currentThread().interrupt();
                    return;
                } catch (BrokenBarrierException ex) {
                    return; // 其他线程中断/超时/reset，或屏障动作抛异常
                } catch (TimeoutException ex) {
                    return; // 本线程超时，且已把屏障标坏
                }
            }
        }
    }

    public Solver(float[][] matrix) {
        data = matrix;
        N = matrix.length;
        barrier = new CyclicBarrier(N, () -> mergeRows());
        List<Thread> threads = new ArrayList<>(N);
        for (int i = 0; i < N; i++) {
            Thread thread = new Thread(new Worker(i));
            threads.add(thread);
            thread.start();
        }
        for (Thread thread : threads) {
            try {
                thread.join();
            } catch (InterruptedException ex) {
                Thread.currentThread().interrupt();
                return;
            }
        }
    }
}
```

实践要点：

- **固定 parties 等于 worker 数**：每个 worker 每轮恰好调用一次 `await()`；多一个线程调用、少一个线程到达，都会导致计数永远不归零，其他线程永久等待；若必须用定时保护，用 `await(timeout, unit)`，任一参与者超时会破坏整代并唤醒其他人。
- **超时即破坏**：某个 worker 超时抛 `TimeoutException` 时，其他等待者收到 `BrokenBarrierException`；如果任务还需要继续，所有线程必须都退出本轮，在外层统一决定重建新的 `CyclicBarrier` 还是终止计算，不能只让超时线程自己重试。
- **异常统一收口**：`InterruptedException`、`BrokenBarrierException`、`TimeoutException` 都要处理；若不让线程退出，至少恢复中断状态并确保所有参与者对齐到同一轮次，避免某一方在下一代提前 `await` 造成错位 trip。
- **`index == 0` 的身份**：`index == 0` 是最后到达者也是执行 `barrierCommand` 的线程；想在某轮结束后记日志/触发回调可以使用它，但不能假设总是某个固定的线程 ID——非公平锁的调度会改变到达顺序。
- **屏障动作保持短小**：`barrierCommand` 内适合合并结果、交换引用、校验不变量；不要做阻塞 I/O、远程调用、长时间自旋、等待其他锁/屏障，尤其不要再次调用同一个 `barrier.await()` 或 `barrier.reset()`。
- **多轮复用自动换代**：一轮正常返回后，`generation` 已经是新对象、`count` 回到 `parties`；下一轮直接再次 `await()` 即可，不需要重新构造对象，也不需要显式 `reset()`。`reset()` 只用于主动放弃当前轮（例如外部取消）。

### Choosing Between CyclicBarrier and CountDownLatch

| 对比项 | CyclicBarrier | CountDownLatch |
| :-- | :-- | :-- |
| 内部实现 | 组合 `ReentrantLock` + `Condition` + `Generation` | 内部 `Sync extends AbstractQueuedSynchronizer`，共享模式 |
| 是否可复用 | **可循环**，每轮 trip 自动 new Generation | **一次性**，`state` 到 0 永久打开，无 `reset` |
| 参与方模型 | 固定 `parties` 个线程必须**互相等待**到齐 | 任意数量事件调用 `countDown`，等待者 `await`；`countDown` 方不等待 |
| 触发方式 | 最后到达者自己 `--count` 到 0 触发，且执行屏障动作 | 第 N 次 `countDown` 把 `state` 减到 0 触发，所有等待者放行 |
| 异常模型 | 全有或全无：一人失败整代 `broken`，其他人 `BrokenBarrierException` | 无“破坏”概念；中断/超时只影响当前 `await` 的线程，其他等待者继续等待归零 |
| 返回值 | `await()` 返回到达序号（首个 `parties-1`，最后 `0`） | `await()` 返回 `void`；定时 `await(timeout)` 返回 boolean |
| 屏障动作 | 支持 `Runnable barrierCommand`，由最后到达线程执行 | 不支持；可另行在 `await` 返回后执行 |
| 典型场景 | 并行分解、多轮迭代同步、分阶段检查点 | 启动闸门、N 个任务全部完成、一次性事件汇合 |

选择建议：

- 固定 N 方互相等待并会重复多轮 → `CyclicBarrier`；
- 等 N 个一次性事件各完成一次 → `CountDownLatch`；
- 参与方数量动态变化、多阶段推进、支持注册/注销 → [Phaser](/docs/CS/Java/JDK/Concurrency/Phaser.md)；
- 需要许可池/限流 → [Semaphore](/docs/CS/Java/JDK/Concurrency/Semaphore.md)；
- 需要结果与异常汇聚的异步任务编排 → `CompletableFuture.allOf` 或 `StructuredTaskScope`。

## Summary

- `CyclicBarrier` 是固定 `parties` 个线程互相等待、可循环复用的栅栏；内部组合一个默认非公平 `ReentrantLock`、一个 `Condition trip`、`count`、`Generation` 和可选 `Runnable barrierCommand`。
- 每次 `await()` 进入 `dowait` 先 `lock.lock()`，检查 `g.broken` 与入口中断，然后 `int index = --count`；`index == 0` 的最后到达者执行屏障动作，成功后 `nextGeneration()`（`trip.signalAll()`、`count = parties`、`generation = new Generation()`）并返回 `0`；其他线程在 `trip` 上 `await`/`awaitNanos`，醒来靠 `g.broken`、`g != generation`、超时三个条件退出循环，最终正常返回各自到达序号。
- 任一方入口中断、等待中断、超时或屏障动作抛 `Throwable`，都会 `breakBarrier()`：把当前代 `broken = true`、`count = parties`、`trip.signalAll()`；同代其他等待者抛 `BrokenBarrierException`，直到 `reset()` 建立新代或换新对象。
- `reset()` 先 `breakBarrier()` 把旧代标坏唤醒旧等待者，再 `nextGeneration()` 创建新代；旧等待者优先看到 `g.broken` 抛 `BrokenBarrierException`，不会按正常换代返回。
- 内存可见性由 `ReentrantLock` 的 unlock/lock 与 `Condition` 等待建立：各线程 `await()` 之前操作 happen-before 屏障动作，屏障动作 happen-before 各线程 `await()` 成功返回之后的操作；同一阶段内并发写仍需额外同步。
- `count`、`generation`、`Generation.broken` 均为普通字段，靠 `lock` 全量保护；`isBroken()`、`getNumberWaiting()` 只在调试断言中使用；一次性外部事件等待用 `CountDownLatch`，动态多阶段用 `Phaser`。

## Pitfalls Checklist

1. **参与线程数必须等于 `parties` 且每轮每线程恰好 `await` 一次**：少一个线程永远等不到 trip；多一个线程会让计数跨代错位（某轮提前 trip 或下轮少计数），是 CyclicBarrier 最难排查的并发 bug。
2. **`parties <= 0` 抛 `IllegalArgumentException`**：构造参数必须是正整数；`parties == 1` 合法，每次 `await` 都立即 trip 并执行命令。
3. **超时是“破坏整代”而不是“只让当前线程退出”**：`await(timeout, unit)` 超时时调用 `breakBarrier()`，其他等待者抛 `BrokenBarrierException`；超时后要整体决定终止或重建新屏障，不能让单个线程悄悄重试。
4. **任一方中断同样破坏整代**：等待中被中断且仍在当前代时会 `breakBarrier()` 后抛 `InterruptedException`；其他等待者以 `BrokenBarrierException` 退出；入口中断则在 `--count` 之前破坏，不会把本轮误凑齐。
5. **屏障动作异常只在最后到达线程传播原始异常**：`barrierCommand` 抛出的 `Throwable` 会先 `breakBarrier()` 再在该线程原样抛出；其他等待者只能看到 `BrokenBarrierException`，排查时要同时记录最后到达线程的原始异常。
6. **屏障动作要短且无阻塞**：它在持有 `lock` 的最后到达线程中执行，所有其他 party 都在等 `signalAll`；在命令中做远程调用、阻塞 I/O、长计算或等待别的锁会拖垮整组。
7. **不要在屏障动作里再次调用同一个 barrier 的 `await()` 或 `reset()`**：前者会让同线程在已 `--count` 到 0 的锁内再入等待，破坏换代协议；后者会打乱 `dowait` 下方的 `nextGeneration()`，旧等待者收到意外 `BrokenBarrierException`。
8. **`reset()` 会让当前所有等待者抛 `BrokenBarrierException`**：它先 `breakBarrier()` 标坏旧代再 `nextGeneration()`；调用者自己正常返回，旧等待者优先命中 `g.broken`，不会正常返回序号。
9. **broken 之后不要直接继续 await**：`breakBarrier()` 不创建新代；后续 `await` 看到 `g.broken` 直接抛 `BrokenBarrierException`，必须 `reset()` 或创建新 `CyclicBarrier`。
10. **`reset()` 后线程需重新对齐**：Javadoc 明确说 break 之后的 reset 场景复杂，线程需要以其他方式重新同步并选一个线程重置；工程上优先在失败后丢弃旧屏障、创建新对象。
11. **到达序号不是线程 ID 或真实时间顺序**：`lock` 默认非公平，`index` 只反映锁内 `--count` 的顺序；首个到达得到 `parties - 1`，最后到达得到 `0`，不要依赖固定线程总拿某个 index。
12. **`await()` 的 `TimeoutException` 包装**：无参 `await()` 内部 `catch (TimeoutException)` 转抛 `Error`（“cannot happen”），调用者不需要捕获 `TimeoutException`；带超时的 `await(timeout, unit)` 才声明 `TimeoutException`。
13. **`timeout <= 0` 的语义**：非最后到达者会跳过 condition 等待并立即 `breakBarrier()` + 抛 `TimeoutException`；但最后到达者仍会执行命令、换代并返回 `0`。不要把它等同于 CountDownLatch“先检查计数是否归零再判断超时”的顺序。
14. **`getNumberWaiting()` / `isBroken()` 只适合调试和断言**：两者都要获取 `lock`，可能阻塞；`getNumberWaiting` 返回的是瞬间快照，不应作为业务流程的控制信号。
15. **`CyclicBarrier` 只提供阶段间 happens-before**：同一阶段内的共享可变状态仍需互斥/并发容器；不要把栅栏当作锁，也不要认为 `await()` 返回就自动保证屏障动作之后的所有并发写都安全。
16. **中断恢复语义要看清**：当等待线程醒来发现已换代或已 broken 时，中断不会破坏新代，而是恢复中断标志后按后续逻辑返回或抛 `BrokenBarrierException`；调用方应在 `await()` 返回后检查/保留中断状态，避免吞掉迟到的中断。

## Links

- [Concurrency](/docs/CS/Java/JDK/Concurrency/Concurrency.md)
- [CountDownLatch](/docs/CS/Java/JDK/Concurrency/CountDownLatch.md)
- [Phaser](/docs/CS/Java/JDK/Concurrency/Phaser.md)
- [ReentrantLock](/docs/CS/Java/JDK/Concurrency/ReentrantLock.md)
- [Lock](/docs/CS/Java/JDK/Concurrency/Lock.md)
- [Semaphore](/docs/CS/Java/JDK/Concurrency/Semaphore.md)

## References

1. [OpenJDK jdk25u: CyclicBarrier.java (jdk-25.0.5-ga)](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/java.base/share/classes/java/util/concurrent/CyclicBarrier.java)
2. [OpenJDK jdk25u: ReentrantLock.java (jdk-25.0.5-ga)](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/java.base/share/classes/java/util/concurrent/locks/ReentrantLock.java)
3. [OpenJDK jdk25u: AbstractQueuedSynchronizer.java (jdk-25.0.5-ga)](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/java.base/share/classes/java/util/concurrent/locks/AbstractQueuedSynchronizer.java)
4. [Java SE 25 API: java.util.concurrent.CyclicBarrier](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/CyclicBarrier.html)
5. [Java SE 25 API: java.util.concurrent.locks.Condition](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/locks/Condition.html)
6. [Java SE 25 API: java.util.concurrent Package Memory Visibility](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/package-summary.html#MemoryVisibility)