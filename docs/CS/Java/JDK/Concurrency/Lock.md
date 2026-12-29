## Introduction

`Lock` 是 `java.util.concurrent.locks` 包的顶层接口：它把内置锁（[synchronized](/docs/CS/Java/JDK/Concurrency/synchronized.md)）隐式的加锁/解锁动作拆成显式方法，并在同一份契约里提供三组能力——**不同语义的获取**（无条件、轮询、定时、可中断）、**显式释放**，以及**绑定在锁上的条件队列**（`Condition`）。与内置锁一样，`Lock` 的实现必须提供相同的内存可见性语义，但可以在调度顺序、公平性、可重入性和监控能力上做不同取舍。

![Lock 接口、Condition 与 LockSupport 三层契约](./img/lock-api-composition-sketch.svg)

<p style="text-align: center;">图 1. Lock 体系三层契约：顶层 Lock 接口定义 6 个方法并约束内存语义；标准库 ReentrantLock 通过 Sync 子类在 AQS 上实现它，ReentrantReadWriteLock 的 ReadLock/WriteLock 也实现 Lock，StampedLock 本身不实现 Lock 而是通过视图暴露；Condition 由 Lock.newCondition() 创建并绑定到具体锁；底层阻塞与唤醒统一落到 LockSupport，平台线程走 Unsafe.park/unpark 进入 HotSpot Parker，虚拟线程走 JavaLangAccess 的 parkVirtualThread/unparkVirtualThread</p>

理解这一页需要把三个层次分开：

- **接口层 `Lock` / `Condition`**：规定“能做什么、失败/中断/超时如何表现、内存语义是什么”，不规定队列结构与公平算法。
- **实现层 `AQS` + `ConditionObject` / `Sync`**：JDK 25 标准库的显式锁实现（[ReentrantLock](/docs/CS/Java/JDK/Concurrency/ReentrantLock.md)、[ReentrantReadWriteLock](/docs/CS/Java/JDK/Concurrency/ReadWriteLock.md)）把状态和队列管理委托给 [AQS](/docs/CS/Java/JDK/Concurrency/AQS.md)，`newCondition()` 返回绑定该同步器的 `ConditionObject`。
- **原语层 `LockSupport` / HotSpot `Parker`**：所有 Java 层的队列等待最终都通过 `LockSupport.park` 挂起当前线程，通过 `LockSupport.unpark` 唤醒；见 [Parker](/docs/CS/Java/JDK/Concurrency/Parker.md)。

## Interface Contract

### Method Signatures

`Lock.java` 在 JDK 25 中定义的接口保持 6 个方法：

```java
public interface Lock {
    void lock();
    void lockInterruptibly() throws InterruptedException;
    boolean tryLock();
    boolean tryLock(long time, TimeUnit unit) throws InterruptedException;
    void unlock();
    Condition newCondition();
}
```

| 方法 | 何时返回 | 中断行为 | 超时/轮询 | 失败表现 |
| :-- | :-- | :-- | :-- | :-- |
| `lock()` | 拿到锁才返回；锁不可用时阻塞等待 | 不响应中断；若等待中被中断，成功获取后恢复中断标志（实现约定） | 无 | 不返回失败；可能抛出实现定义的未检查异常（如死锁检测） |
| `lockInterruptibly()` | 拿到锁，或抛出 `InterruptedException` | 入口已中断或等待中被中断则抛异常并清除中断标志（若实现支持中断获取） | 无 | 抛 `InterruptedException` |
| `tryLock()` | 立即返回；锁空闲且可获取为 `true`，否则 `false` | 不检查中断，不清除中断标志 | 无等待 | `false` |
| `tryLock(time, unit)` | 在等待时间内拿到锁返回 `true`；超时返回 `false` | 入口已中断或等待中被中断则抛 `InterruptedException` 并清除标志 | 等待时间 `<= 0` 时不等待；实现可让中断优先于超时返回 | `false` 或 `InterruptedException` |
| `unlock()` | 释放锁 | 不涉及中断 | 无 | 无返回值；违反实现约束（如非持有者释放）可能抛未检查异常 |
| `newCondition()` | 返回绑定到本锁的新 `Condition` | 不涉及中断 | 无 | 实现不支持条件时抛 `UnsupportedOperationException` |

接口 Javadoc 还规定两个容易忽略的边界：

- 除特别说明外，向任何方法传入 `null` 参数都抛 `NullPointerException`（例如 `time`/`unit` 为 `null`，或向条件监控方法传入 `null`）。
- 实现**不要求**三种获取语义在所有实现上完全一致：可中断获取可能不支持“等待中途中断”，也可能比普通获取更昂贵；实现必须在文档中明确声明自己的语义，并在支持中断时遵守接口的中断规则。实现可以优先响应中断而不是正常返回或超时上报，但必须把这一选择写清楚。

### Memory Synchronization

`Lock.java` 的 Javadoc 把内存语义写成了硬约束：

- 一次**成功的 `lock` 操作**，内存同步效果等同于一次成功的 *Lock* 动作（与进入 `synchronized` 块相同）。
- 一次**成功的 `unlock` 操作**，内存同步效果等同于一次成功的 *Unlock* 动作（与退出 `synchronized` 块相同）。
- **不成功的加锁/解锁操作，以及可重入的加锁/解锁操作**，规范不要求额外的内存同步效果。

最后一条常被误读：它不是说“重入时看不到前面线程的写”，而是说重入那一层本身不需要再建立新的同步边——外层获取/释放在第一次成功时已经建立了 happens-before。具体实现（如 `ReentrantLock`）在每次重入时仍会执行 `state` 的 volatile 读写，但契约并不要求重入层单独提供新的可见性保证。JLS 17.4 的锁语义与 `Lock` 文档是同一套规范来源，因此把临界区从 `synchronized` 迁移到正确的 `Lock` 用法，不会改变可见性，只会改变获取语义和释放责任。

### Implementation Considerations

接口层把“实现自由度”和“必须遵守的底线”分开：

- **中断能力**：实现可以选择完全支持可中断获取，或仅在进入方法时检查中断标志；支持时必须做到“抛 `InterruptedException` 时清除当前线程中断状态”，且可以优先响应中断。
- **错误检测**：实现可以检测错误使用（如必然死锁、释放未持有的锁）并抛出未检查异常，但必须在文档中说明触发器与异常类型。
- **非块结构**：`Lock` 显式释放意味着获取与释放可以出现在不同作用域、不同方法、不同顺序中；这带来灵活性，也把 `try/finally` 责任交给调用方。
- **普通对象身份**：`Lock` 实例本身是普通 Java 对象，可以对它使用 `synchronized (lock)`，但获取该对象的 monitor 与调用 `lock.lock()` **没有任何规定的关系**。除非实现内部需要，否则不要把二者混用。
- **条件支持是可选的**：`newCondition()` 可以抛 `UnsupportedOperationException`；并非所有 `Lock` 实现都支持 `Condition`。

## Lock Methods and Usage Patterns

### Block-Structured vs Non-Block-Structured

`synchronized` 强制块结构：多个锁必须按相反顺序释放，并且都在获取它们的同一词法作用域内释放。`Lock` 允许更灵活的加锁顺序，典型场景是并发数据结构遍历中的 **hand-over-hand locking**（逐节点加锁，也称 lock coupling）：

```java
// 串行链表定位的锁耦合：始终最多持有相邻两个节点锁
Node prev = head;
prev.lock.lock();
try {
    Node curr = prev.next;
    while (curr != null) {
        curr.lock.lock();
        try {
            if (matches(curr)) {
                return curr;
            }
        } finally {
            prev.lock.unlock(); // 交出前驱锁，保留 curr 锁继续前进
        }
        prev = curr;
        curr = curr.next;
    }
    return null;
} finally {
    prev.lock.unlock(); // 最后一个持有的节点锁
}
```

这种写法不能用单个 `synchronized` 块表达；代价是每一条退出路径都必须自己保证释放，漏掉一个 `finally` 就可能留下锁泄漏或死锁。对绝大多数普通临界区，优先使用 `synchronized`；只有确实需要条件拆分、超时/轮询、可中断获取或非块结构时才选 `Lock`。

### Standard Acquisition Idioms

1. **无条件加锁**：`lock()` 必须是 `try` 前的最后一条语句，`unlock()` 必须是 `finally` 的第一条语句。

```java
Lock l = ...;
l.lock(); // 必须在 try 块之前
try {
    // 访问受保护资源
} finally {
    l.unlock(); // 必须在 finally 块的第一条语句
}
```

2. **可中断加锁**：`lockInterruptibly()` 可能抛 `InterruptedException`，所以需要两层 `try`：外层 `try/catch` 处理中断，内层 `try/finally` 保证拿到锁后的释放。

```java
Lock l = ...;
try {
    l.lockInterruptibly();
} catch (InterruptedException ie) {
    // 中断发生在拿到锁之前（或入口已中断）：此时尚未持锁，不能 unlock
    Thread.currentThread().interrupt(); // 按上层协议决定是否恢复/重新抛出
    return;
}
try {
    // 已持锁
} finally {
    l.unlock();
}
```

3. **轮询加锁**：`tryLock()` 返回 `false` 时**不能**执行 `unlock()`。

```java
if (l.tryLock()) {
    try {
        // 操作受保护状态
    } finally {
        l.unlock();
    }
} else {
    // 执行替代路径
}
```

4. **定时加锁**：`tryLock(time, unit)` 把等待上限交给实现；超时返回 `false`。等待时间小于等于 0 时不等待，但仍可能先检查中断并抛 `InterruptedException`。在持有多把锁的场景中，超时返回 `false` 后应回滚已持有的锁再退出，避免半完成状态。

5. **`newCondition()`**：每次返回一个新的 `Condition`，调用前必须持有该锁；见下一节。

## Condition Contract

`Condition` 把 `Object` 的 `wait` / `notify` / `notifyAll` 拆成独立对象，用来在同一个 `Lock` 上维护多个等待集合（wait-set）。每个 `Condition` **内在地绑定到一把锁**，必须通过 `Lock.newCondition()` 创建；`Condition` 本身不持有锁，调用等待/唤醒方法前当前线程必须持有这把锁。

### Waiting Methods

接口一共 7 个等待/唤醒方法：5 个等待 + 2 个唤醒。

| 等待方法 | 返回值 | 中断语义 | 超时/截止语义 | 关键规则 |
| :-- | :-- | :-- | :-- | :-- |
| `await()` | `void` | 入口已中断或等待中被中断：抛 `InterruptedException`，清除中断标志（若中断先于 signal 赢得竞争） | 无 | 返回时**必然已重新持有锁**；可能被 signal、signalAll、中断或伪唤醒唤醒 |
| `awaitUninterruptibly()` | `void` | 不抛异常；等待中若被中断则记住，最终返回时**仍然恢复中断标志**（Javadoc：status will still be set） | 无 | 常用于必须等到 signal 的清理/协议路径，不能拿它掩盖取消 |
| `awaitNanos(nanosTimeout)` | 估计剩余纳秒数；`<= 0` 表示超时 | 被中断抛 `InterruptedException` | 相对超时；返回值可用于在循环中继续等待剩余时间 | `nanosTimeout <= 0` 时不等待（实现会钳为 0 再计算 deadline） |
| `await(time, unit)` | `boolean`；`false` 表示检测到超时 | 被中断抛 `InterruptedException` | 相对超时；Javadoc 定义等价于 `awaitNanos(unit.toNanos(time)) > 0` | 循环等待时用 `while (!cond) if (!await(...))` 控制总时长 |
| `awaitUntil(deadline)` | `boolean`；`false` 表示到达截止时间 | 被中断抛 `InterruptedException` | 绝对时间 `Date` 截止 | 返回 `true` 表示在截止前被 signal（仍需复检谓词）；`null` 参数抛 NPE |

唤醒侧：

- `signal()`：随机/按实现策略选择一个等待者（AQS 的 `ConditionObject` 选**等待最久的第一个节点**），把它转移到同步队列；若此时没有等待者，signal 不会留下任何“许可记忆”，后续 `await` 不会因此直接返回。
- `signalAll()`：把所有等待者转移到同步队列；它们仍要重新竞争锁，并不保证同时或立刻运行。

`Condition` Javadoc 对实现的要求同样明确：

- **伪唤醒（spurious wakeup）**允许发生，应用必须始终在 `while` 循环中检查条件谓词；实现可以选择消除伪唤醒，但调用方不能假设没有。
- **中断优先**：实现可以让中断优先于正常返回/超时；如果中断先赢得竞争而 signal 已选中该线程，实现必须把 signal 重定向给另一个等待者。
- **锁归属**：调用 `await*` / `signal*` 时线程应持有绑定锁；AQS 实现若不持有会抛 `IllegalMonitorStateException`。
- **普通对象身份**：`Condition` 实例也能作为 `synchronized` 的目标、调用其 monitor 的 `wait/notify`，但这与绑定 `Lock` 的 `await/signal` 没有任何规定关系，文档明确建议不要这样混用。

### Signal Semantics and Two-Queue Handoff

`Condition` 的原子性契约是：**在 `await` 中，释放锁与挂起当前线程是一个原子动作；在返回前，当前线程必须重新获取锁**。在 AQS 的实现中，这个契约由两张独立的队列完成：

1. **同步队列（sync queue）**：等待获取锁的线程队列，AQS 的 `head` / `tail` 与 `ExclusiveNode` 维护。
2. **条件队列（condition queue）**：等待某个条件成立的线程队列，`ConditionObject` 的 `firstWaiter` / `lastWaiter` 与 `ConditionNode.nextWaiter` 维护，单向非并发链表（因为只在持锁时访问）。

JDK 25 的 `ConditionObject` 使用专门的 `ConditionNode`（与普通同步节点分开，并实现 `ForkJoinPool.ManagedBlocker`）。核心流程如下：

![ConditionObject 条件队列与同步队列的两段式交接](./img/lock-condition-two-queue-sketch.svg)

<p style="text-align: center;">图 2. ConditionObject 两段式交接：await 先检查中断并创建 ConditionNode，enableWait 把节点挂入条件队列并保存 state，再用 release(savedState) 完全释放锁；等待循环用 canReacquire 判断节点是否已被 signal 转移到同步队列，未转移则在条件队列上 park；signal/signalAll 在持锁下用 doSignal 把节点的 COND 位原子清除并 enqueue 到 AQS 同步队列；await 在重新获得锁（恢复 savedState）后，根据 COND 位是否在中断竞争中已被清除，决定抛 InterruptedException 还是恢复中断标志</p>

**`await()` 的入口与准备**：JDK 25 的 `ConditionObject.await()` 首先执行 `if (Thread.interrupted()) throw new InterruptedException();`——在创建节点、释放锁之前就检查中断。随后 `newConditionNode()` 创建 `ConditionNode`，再调用 `enableWait(node)`：

```java
private int enableWait(ConditionNode node) {
    if (isHeldExclusively()) {
        node.waiter = Thread.currentThread();
        node.setStatusRelaxed(COND | WAITING);
        ConditionNode last = lastWaiter;
        if (last == null)
            firstWaiter = node;
        else
            last.nextWaiter = node;
        lastWaiter = node;
        int savedState = getState();
        if (release(savedState))
            return savedState;
    }
    node.status = CANCELLED;
    throw new IllegalMonitorStateException();
}
```

`enableWait` 做了四件事：校验当前线程独占持有同步器；给节点设置 `COND | WAITING` 状态；把节点追加到条件队列尾部；保存 `getState()` 并用 `release(savedState)` **一次性释放全部重入计数**。如果 `release` 返回 `false`（状态不一致），节点标记为 `CANCELLED` 并抛 `IllegalMonitorStateException`。

**等待循环与中断竞争**：节点挂起后，`await()` 在 `while (!canReacquire(node))` 中等待。`canReacquire` 检查的是节点在同步队列中的链指针（`node.prev` 与 `prev.next` 或 `isEnqueued`），而不是只看状态位，以避免入队竞态。循环中：

- 如果检测到中断，尝试 `node.getAndUnsetStatus(COND)`：
  - 返回的旧状态仍带 `COND` 位，说明 signal 尚未把节点搬走，当前线程赢得竞争：节点标记为 cancelled 并 `break`，随后仍会先 `reacquire` 重新持有锁，再摘链、抛 `InterruptedException`。
  - 返回的旧状态已无 `COND` 位，说明 signal 已把节点转移到同步队列：当前线程不取消，继续完成重新获取锁，最后只恢复中断标志，不抛异常。
- 如果节点仍在条件队列，未被中断，则阻塞：无超时的 `await` / `awaitUninterruptibly` 优先用 `ForkJoinPool.managedBlock(node)`，若在 ForkJoinPool 中收到 `RejectedExecutionException` 则退回 `node.block()`（即循环 `LockSupport.park()`）；定时版本用 `LockSupport.parkNanos(this, nanos)` 或 `LockSupport.parkUntil(this, abstime)`。`await` 在阻塞期间把 blocker 设置为 `this`（`LockSupport.setCurrentBlocker(this)`），循环结束后清为 `null`。
- `reacquire(node, savedState)` 以保存的 `savedState` 重新获取锁，恢复调用 `await` 前的重入层数。返回时锁一定已重新持有；若中断发生在 signal 之后，`await` 完成重新获取后才恢复中断标志。

**`signal()` / `signalAll()` 的转移**：

```java
private void doSignal(ConditionNode first, boolean all) {
    while (first != null) {
        ConditionNode next = first.nextWaiter;
        if ((firstWaiter = next) == null)
            lastWaiter = null;
        else
            first.nextWaiter = null;
        if ((first.getAndUnsetStatus(COND) & COND) != 0) {
            enqueue(first);
            if (!all)
                break;
        }
        first = next;
    }
}

public final void signal() {
    ConditionNode first = firstWaiter;
    if (!isHeldExclusively())
        throw new IllegalMonitorStateException();
    else if (first != null)
        doSignal(first, false);
}
```

`doSignal` 从条件队列头部摘节点，并原子清除 `COND` 位：只有成功清除 `COND` 的节点才会被 `enqueue` 到同步队列。这一步同时处理了“中断取消”与“signal 竞争”：

- 如果等待线程已因中断取消并清掉 `COND`，signal 会跳过它继续选下一个等待者，实现 Javadoc 要求的 **signal 重定向**；
- 如果 signal 先清掉 `COND` 并完成入队，等待线程的中断分支会看到旧状态不含 `COND`，于是保留节点、完成重新获取锁并在返回后恢复中断标志；
- `signalAll` 只是把 `all` 设为 `true`，遍历条件队列把每个仍带 `COND` 的节点搬入同步队列；它不会让所有线程同时持锁，它们仍要在同步队列中逐一竞争。

**定时等待的实现细节**：`awaitNanos` 与 `await(time, unit)` 先把负超时钳为 0，计算 `deadline = System.nanoTime() + nanos`，循环中若 `deadline - System.nanoTime() <= 0` 则尝试取消/退出，否则 `LockSupport.parkNanos(this, nanos)`。返回剩余时间时，JDK 25 用 `(remaining <= nanosTimeout) ? remaining : Long.MIN_VALUE` 防御时间戳回绕造成的虚假大剩余值。`awaitUntil(Date)` 用 `System.currentTimeMillis() >= abstime` 判断截止并调用 `LockSupport.parkUntil(this, abstime)`。

**OutOfMemoryError 退化路径**：`newConditionNode()` 先在同步器 head 已初始化时尝试 `new ConditionNode()`；若分配节点触发 `OutOfMemoryError`，它会释放已持有的 `savedState`，直接 `Unsafe.park` 10ms（`OOME_COND_WAIT_DELAY`），再通过 `acquireOnOOME` 重新获取并返回 `null`，让等待方法提前返回而不是让内存不足放大成锁状态破坏。这是 JDK 25 AQS 对极端错误的防御，不是业务代码可依赖的正常返回路径。

### Object Monitor vs Condition

| 维度 | `Object` monitor | `Condition` |
| :-- | :-- | :-- |
| 获取方式 | `synchronized (obj)` / 实例方法 / 静态方法 | `Lock.lock()` 及其变体 |
| 等待/唤醒方法 | `wait` / `notify` / `notifyAll` | `await` / `signal` / `signalAll` 及定时变体 |
| 等待集合数量 | 每个对象一个等待集 | 每把 `Lock` 可创建多个 `Condition` |
| 释放与重入获取 | `wait` 原子释放 monitor，返回前重新获取 | `await` 原子释放锁（一次性释放全部重入层），返回前 `reacquire` 恢复 |
| 超时控制 | `wait(long)` / `wait(long, int)`，无剩余时间返回 | `awaitNanos` 返回剩余纳秒；`await(time, unit)` / `awaitUntil` 返回是否未超时 |
| 中断处理 | 等待可中断，但无法选择不可中断等待 | 同时提供可中断与 `awaitUninterruptibly` |
| 选择唤醒 | `notify` 由 JVM 选择等待集中的线程，无法指定条件队列 | 多个条件队列分离不同谓词；`signal` 每个队列只唤醒最久等待者 |
| 公平/顺序 | 不保证 | 接口不强制；AQS `ConditionObject` 条件队列按 FIFO 转移 |
| 队列关系 | 等待集与入口集由 JVM monitor 管理 | 条件队列与 AQS 同步队列分离，signal 显式完成两队列交接 |
| 语言/实现 | JVM 内置，HotSpot 中由 C++ `ObjectMonitor` 实现 | Java 接口，标准库由 AQS `ConditionObject` 实现 |

需要注意，`Object.wait` 也有超时重载，不能说“不支持超时”；真正区别在于 `Condition` 的条件队列可以与锁解耦成多个、等待方法有明确的剩余时间/是否超时返回值，并且可中断与不可中断等待并存。

### Multiple Conditions

有界缓冲区是 `Condition` 多条件拆分的标准示例：满/空两个条件各自维护等待队列，生产者和消费者互不唤醒对方的无关线程。

```java
class BoundedBuffer<E> {
    final Lock lock = new ReentrantLock();
    final Condition notFull  = lock.newCondition();
    final Condition notEmpty = lock.newCondition();

    final Object[] items = new Object[100];
    int putptr, takeptr, count;

    public void put(E x) throws InterruptedException {
        lock.lock();
        try {
            while (count == items.length)
                notFull.await();
            items[putptr] = x;
            if (++putptr == items.length) putptr = 0;
            ++count;
            notEmpty.signal(); // 只唤醒一个消费者
        } finally {
            lock.unlock();
        }
    }

    public E take() throws InterruptedException {
        lock.lock();
        try {
            while (count == 0)
                notEmpty.await();
            @SuppressWarnings("unchecked")
            E x = (E) items[takeptr];
            if (++takeptr == items.length) takeptr = 0;
            --count;
            notFull.signal(); // 只唤醒一个生产者
            return x;
        } finally {
            lock.unlock();
        }
    }
}
```

读法：`count` 是受 `lock` 保护的共享谓词；`notFull.await()` 返回时只能说明“可能有机会”，所以必须放在 `while (count == items.length)` 中；`signal()` 只唤醒一个等待者，避免 `signalAll` 的惊群；两种角色使用不同的 `Condition`，因此生产者不会把消费者从 `notEmpty` 队列里叫醒来发现条件不成立。

## LockSupport

`LockSupport` 是创建锁和其他同步类的基础阻塞原语，不是给普通业务做互斥的工具类。它把“每个线程至多一个许可（permit）”映射成 `park` / `unpark`：`park` 在许可可用时消费许可并立即返回，否则可能阻塞；`unpark` 让目标线程的许可变为可用；如果目标已阻塞在 `park`，则解除阻塞。与 `Semaphore` 不同，**许可不累积，至多一个**。

![LockSupport 许可语义、blocker 诊断与 JDK 25 虚拟线程分派](./img/locksupport-permit-sketch.svg)

<p style="text-align: center;">图 3. LockSupport 原语：每个线程一个布尔许可，park 消费许可或阻塞，unpark 置许可并唤醒；JDK 25 在 park/unpark 前检查 Thread.isVirtual()，平台线程走 Unsafe.park/unpark 进入 HotSpot Parker，虚拟线程走 JavaLangAccess.parkVirtualThread/unparkVirtualThread；带 blocker 的重载用 try/finally 在等待期间设置并清理 Thread.parkBlocker（Unsafe opaque 访问），仅用于诊断；FIFOMutex 示例用静态初始化预加载 LockSupport.class 降低类加载中间 park 导致的 lost unpark 风险</p>

### Permit Semantics

JDK 25 的 `LockSupport` Javadoc 把语义限定得很窄：

- `park` 返回可能来自三种原因：其他线程 `unpark` 当前线程、其他线程中断当前线程、调用“无原因地”伪唤醒返回；`park` **不会报告哪一种原因**，调用方必须重新检查最初导致 park 的条件，并可查询中断状态。
- 调用 `park` 的线程在发布 unpark 请求之前，不应执行任何会导致加锁/阻塞的动作；由于每线程只有一个许可，中间任何隐式的 `park`（包括类加载过程触发的 `park`）都可能消费掉许可，造成 **lost unpark**。
- 可靠的用法要求用 `volatile`（或原子）变量控制 `park` / `unpark` 的时机：`park` / `unpark` 的调用顺序相对于 volatile 访问有保证，但不一定相对于普通字段访问有保证。因此标准模式是“发布者先写 volatile 标志，再 `unpark`；等待者在循环中读 volatile 标志并 `park`”。
- 带超时的 `parkNanos` / `parkUntil` 多一个返回原因（超时/截止到达），但同样不报告具体原因，也不保证超时后条件成立。

### Blocker Diagnostics

带 `blocker` 参数的重载会在阻塞期间把该对象记录到 `Thread.parkBlocker` 字段，监控/诊断工具（如线程 dump）可以读取它来定位线程阻塞在哪个同步对象上。JDK 25 的实现细节：

```java
private static void setBlocker(Thread t, Object arg) {
    U.putReferenceOpaque(t, PARKBLOCKER, arg);
}

public static void park(Object blocker) {
    Thread t = Thread.currentThread();
    setBlocker(t, blocker);
    try {
        if (t.isVirtual()) {
            JLA.parkVirtualThread();
        } else {
            U.park(false, 0L);
        }
    } finally {
        setBlocker(t, null);
    }
}

public static Object getBlocker(Thread t) {
    if (t == null)
        throw new NullPointerException();
    return U.getReferenceOpaque(t, PARKBLOCKER);
}
```

几个容易写错的点：

- **blocker 不是同步变量**：JDK 25 用 `putReferenceOpaque` / `getReferenceOpaque` 做 opaque 访问，不承担发布业务状态的语义；`getBlocker` 返回的只是瞬时快照，线程可能已经解除阻塞或换了 blocker。
- **park 结束会清空 blocker**：`park(Object)` 在 `finally` 中把 blocker 置 `null`，而不是恢复旧值；需要保留旧值应使用 `setCurrentBlocker` 手动管理。
- **`parkNanos(blocker, nanos)` 在 `nanos <= 0` 时什么都不做**：既不设置 blocker 也不调用 park；`parkUntil(blocker, deadline)` 即使 deadline 已过仍会先设置 blocker，再走 `parkUntil` 并在 finally 清空。
- **`setCurrentBlocker(Object)`**（自 JDK 14）：给无参 `park()` 预设 blocker，便于非公开对象保留兼容性；它不会自动恢复之前的值，等价于 `park(b)` 的手动写法是 `setCurrentBlocker(b); park(); setCurrentBlocker(null);`。
- **`getBlocker(null)`** 抛 `NullPointerException`；而 `unpark(null)` 是静默无操作，便于队列为空时直接调用。

### JDK 25 Virtual Thread Dispatch

JDK 25 的 `LockSupport` 在每次 park/unpark 前都按当前线程类型分流，这是虚拟线程（Loom）能直接用同一套 `Lock` 代码挂起/恢复的关键：

| 操作 | 平台线程（`isVirtual() == false`） | 虚拟线程（`isVirtual() == true`） |
| :-- | :-- | :-- |
| `park()` / `park(blocker)` | `U.park(false, 0L)` | `JLA.parkVirtualThread()` |
| `parkNanos(nanos)` / `parkNanos(blocker, nanos)` | `nanos > 0` 时 `U.park(false, nanos)` | `JLA.parkVirtualThread(nanos)` |
| `parkUntil(deadline)` / `parkUntil(blocker, deadline)` | `U.park(true, deadline)` | `millis = deadline - System.currentTimeMillis()`，再 `JLA.parkVirtualThread(MILLISECONDS.toNanos(millis))` |
| `unpark(thread)` | `U.unpark(thread)` | `JLA.unparkVirtualThread(thread)` |

其中 `JLA` 是通过 `SharedSecrets.getJavaLangAccess()` 取得的 JDK 内部访问对象，不是公共 API；平台线程的 `U.park` / `U.unpark` 最终进入 HotSpot 的 `Parker`（`JavaThread::_parker`）与 `ParkEvent`/OS 条件变量，具体状态机和 `PlatformEvent` 三态见 [Parker](/docs/CS/Java/JDK/Concurrency/Parker.md)。对使用 `Lock` 的业务代码而言，线程类型分派被封装在 `LockSupport` 内，不需要也不应该自己按线程类型写两套等待逻辑。

### FIFOMutex Pattern and Lost Unpark

`LockSupport` Javadoc 给出的 `FIFOMutex` 示例同时展示了 `park` 循环、忽略中断并恢复中断标志，以及用静态初始化预加载 `LockSupport.class` 的防御：

```java
class FIFOMutex {
    private final AtomicBoolean locked = new AtomicBoolean(false);
    private final Queue<Thread> waiters = new ConcurrentLinkedQueue<>();

    public void lock() {
        boolean wasInterrupted = false;
        // 先发布当前线程，再检查队列与锁
        waiters.add(Thread.currentThread());

        // Block while not first in queue or cannot acquire lock
        while (waiters.peek() != Thread.currentThread() ||
               !locked.compareAndSet(false, true)) {
            LockSupport.park(this);
            // ignore interrupts while waiting
            if (Thread.interrupted())
                wasInterrupted = true;
        }

        waiters.remove();
        // ensure correct interrupt status on return
        if (wasInterrupted)
            Thread.currentThread().interrupt();
    }

    public void unlock() {
        locked.set(false);
        LockSupport.unpark(waiters.peek());
    }

    static {
        // Reduce the risk of "lost unpark" due to classloading
        Class<?> ensureLoaded = LockSupport.class;
    }
}
```

读法：

1. `waiters.add(current)` 先把当前线程发布到队列，再判断自己是否队首、能否用 `compareAndSet(false, true)` 抢到 `locked`；顺序反了会让前驱的 `unpark(peek)` 看不到自己。
2. `while` 条件不满足时 `park(this)`；被中断时 `park` 返回，但代码用 `Thread.interrupted()` 清除并记录 `wasInterrupted`，继续等待而不是提前退出，实现“等待期间忽略中断”。
3. 真正拿到锁并 `waiters.remove()` 后，再按协议恢复中断标志；调用方仍能知道自己曾被中断。
4. `unlock()` 先 `locked.set(false)`（volatile 写）再 `unpark(waiters.peek())`；如果队列为空，`unpark(null)` 静默返回，没有空指针问题。
5. `static` 块提前加载 `LockSupport.class`，降低在排队发布与 `park` 之间因类加载触发中间 park 而消费掉 unpark 许可的风险；这不是万能药，真正的业务同步仍应靠 volatile 状态与循环条件保证活性。

## Implementation Landscape in JDK 25

`Lock` 接口是契约，JDK 25 中不同实现覆盖不同场景；选型优先级仍是默认 `synchronized`，需要高级获取语义才选 `ReentrantLock`，读多写少再考虑读写锁。

| 类型 | 是否实现 `Lock` 接口 | 模式与共享 | 公平性 | 中断/超时 | `Condition` 支持 | 说明 |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- |
| [synchronized](/docs/CS/Java/JDK/Concurrency/synchronized.md) | 否（语言内置） | 独占 monitor | 无（非公平） | 不可中断、无超时 | 无独立条件对象，只有 `Object.wait/notify` | 简单临界区默认首选 |
| [ReentrantLock](/docs/CS/Java/JDK/Concurrency/ReentrantLock.md) | 是 | 独占、可重入 | 构造可选 `fair` | `lockInterruptibly`、`tryLock(time, unit)` | 支持，多个 `Condition` | 需要中断/超时/多条件/监控时使用 |
| [ReentrantReadWriteLock](/docs/CS/Java/JDK/Concurrency/ReadWriteLock.md) 的 `ReadLock` / `WriteLock` | 是（两个内部视图类都实现 `Lock`） | 读共享/写独占、可重入 | 构造函数可选 `fair` | 支持可中断与超时获取 | `WriteLock` 支持；`ReadLock.newCondition()` 抛 `UnsupportedOperationException` | 读多写少；读写锁视图共享同一同步器状态 |
| [StampedLock](/docs/CS/Java/JDK/Concurrency/StampedLock.md) | **本身不实现 `Lock`**；`asReadLock()` / `asWriteLock()` 返回的视图实现 `Lock` | 读写 + 乐观读；非重入 | 无公平模式 | 提供带时间戳的 try/可中断获取 API；视图委托 | 不支持，`newCondition()` 抛 `UnsupportedOperationException` | 读极多、写极少时追求吞吐；注意不可重入与乐观读校验 |

补充：

- **AQS 不是 `Lock`**：它只是同步器框架，`ReentrantLock` 等通过内部 `Sync` 继承 AQS 实现 `Lock`；AQS 的 `ConditionObject` 也只有在子类正确实现 `isHeldExclusively()`、`release(savedState)` 及按 `savedState` 重新获取时才满足 `Condition` 契约（[AQS](/docs/CS/Java/JDK/Concurrency/AQS.md)）。
- **`ReadLock` 与 `WriteLock` 的 `newCondition()` 不对称**：只有写锁视图能创建 `Condition`，因为 AQS 的 `ConditionObject` 依赖独占模式下的 `isHeldExclusively()` 与完整释放 `release(savedState)`；读锁是共享模式，不支持这种 `Condition`。
- **`StampedLock` 视图的陷阱**：`asReadLock()` / `asWriteLock()` 让旧代码可以把它当 `Lock` 用，但视图不支持 `Condition`，且 `StampedLock` 本身不可重入、没有公平模式；不要把视图当成完整的 `ReentrantLock` 替代。
- **底层队列锁**：`SpinQueueLocks` 中的 Ticket/CLH/MCS 自旋队列说明了 AQS 阻塞队列从何演化而来；`LockSupport.park` 的阻塞语义位于 [Parker](/docs/CS/Java/JDK/Concurrency/Parker.md) 中的 HotSpot 实现。

## Summary

`Lock` 接口只定义 6 个方法，却把显式锁的核心契约全部固定下来：`lock` / `lockInterruptibly` / `tryLock` / 定时 `tryLock` 给出四种获取语义，`unlock` 把释放责任交给调用方，`newCondition` 提供绑定锁的多个条件队列；成功的加锁/解锁必须提供与 `synchronized` 相同的内存语义，不成功或重入操作不要求额外同步效果。`Condition` 的原子契约是“释放锁并挂起”与“重新获取锁再返回”，JDK 25 的 AQS `ConditionObject` 用条件队列和同步队列两段式完成交接，并用 `COND` 状态位处理 signal 与中断的竞争。`LockSupport` 是这一切的阻塞底座：每个线程一个不累积的许可，`park` 消费许可或因 unpark/中断/伪唤醒返回，`unpark` 设置许可并唤醒；JDK 25 在平台线程与虚拟线程之间分派到 `Unsafe.park` / `JavaLangAccess.parkVirtualThread`，blocker 仅用于诊断。应用代码应优先使用 `synchronized`，需要高级获取语义或多条件时使用 `ReentrantLock` 等实现，并且始终用 `while` 循环检查条件、用 `finally` 保证释放。

## Pitfalls Checklist

1. **`unlock()` 必须写在 `finally` 第一条语句**：`lock()` 返回后立刻进入 `try`；临界区抛异常、提前 `return`、`break` 都不能绕过 `unlock()`。`Lock` 没有 `synchronized` 的自动释放机制，漏掉一次释放就可能让所有后继线程永久阻塞。
2. **`lock()` 与 `tryLock()` 的 `finally` 结构不同**：`lock()` 返回时一定是成功持锁；`tryLock()` 返回 `false` 时没有持锁，不能对它执行 `unlock()`；只有 `tryLock()` 返回 `true` 才进入 `try/finally`。
3. **`lockInterruptibly()` 要两层 `try`**：外层捕获 `InterruptedException`（发生在拿到锁之前，此时不能 `unlock`），内层 `try/finally` 只包裹已经持锁的临界区；不要把 `lockInterruptibly()` 放在内层 `try` 里面。
4. **`lock()` 不响应中断但会恢复中断标志**：入口已中断仍会尝试拿锁，等待中被中断则在成功获取后重新设置中断标志；需要可取消等待时用 `lockInterruptibly()` 或 `tryLock(time, unit)`，不要用 `lock()` 冒充可中断。
5. **`tryLock()` 不检查公平性也不检查中断**：即使公平锁，无超时 `tryLock()` 在锁空闲时也会立即抢占；它也不会因线程已中断而失败或清中断标志。需要“公平 + 检查中断”的轮询用 `tryLock(0, TimeUnit.SECONDS)`。
6. **定时获取的中断优先语义**：`tryLock(time, unit)` / `lockInterruptibly()` 可能在线程已中断时直接抛 `InterruptedException`，即使锁空闲或当前线程可重入；入参 `time <= 0` 的 `tryLock` 不等待，但仍可能抛中断异常。`TimeUnit` 为 `null` 抛 NPE。
7. **`newCondition()` 可能抛 `UnsupportedOperationException`**：`ReentrantReadWriteLock.ReadLock`、`StampedLock` 的锁视图都不支持 `Condition`；拿到 `Lock` 接口引用时不要假设一定能 `newCondition()`，也不要把 `StampedLock` 当成 `Lock` 实现。
8. **`Condition.await()` 必须持锁并放在 `while` 循环中**：`await` 返回只代表被 signal、signalAll、中断或伪唤醒之一唤醒，不代表条件成立；检查条件要用 `while` 不是 `if`；未持锁调用 `await` / `signal` / `signalAll` 抛 `IllegalMonitorStateException`。
9. **`awaitUninterruptibly()` 不是“抹掉中断”**：它不抛 `InterruptedException`，但等待期间检测到的中断会在重新获取锁后恢复中断标志；不是所有场景都适合无条件吞掉取消，清理路径结束时应把中断状态交回给上层。
10. **`signal()` 没有“许可记忆”**：没有等待者时调用 `signal()` 不会保存信号，之后才进入 `await()` 的线程仍然会等待；条件谓词必须由受锁保护的共享状态保存，不能依赖“先 signal 后 await”的顺序。`signal()` 只唤醒条件队列第一个等待者，可能唤醒到条件不成立的线程，必须循环复检。
11. **信号与中断竞争靠 `COND` 位裁决**：等待线程被 signal 搬到同步队列后，若在重新拿锁前被中断，JDK 25 会先完成 `reacquire`、返回时恢复中断标志而不是抛异常；若中断先清除 `COND` 位，signal 会跳过并重定向给下一个等待者。业务代码不要自己实现这套位协议，使用 `Condition` 即可。
12. **`awaitNanos` / `await` / `awaitUntil` 的返回值必须参与循环**：`awaitNanos` 返回剩余纳秒，`<= 0` 表示超时；`await(time, unit)` 的 `boolean` 等价判断 `awaitNanos(unit.toNanos(time)) > 0`；`awaitUntil(Date)` 的 `false` 表示已过截止时间；`Date` 为 `null` 抛 NPE。不要拿到一次返回就当作条件成立。
13. **`LockSupport` 许可至多一个，不累积**：连续多次 `unpark(t)` 不会让线程可以连续多次 park 直接通过；`unpark(null)` 静默无操作，`getBlocker(null)` 抛 NPE；`parkNanos` 传入 `<= 0` 直接无动作（也不设置 blocker）。
14. **`park` 返回不代表条件成立**：`park` 可能在 unpark、中断、超时、截止到达或伪唤醒时返回，不报告原因；必须放在 `while (!canProceed())` 循环中，并用 volatile/原子变量发布和读取条件，不能依靠普通字段或一个 `if`。
15. **防止 lost unpark 与阻塞点误用**：发布 unpark 请求前不应执行可能 park 的动作，包括类加载；像 `FIFOMutex` 一样在静态初始化预加载 `LockSupport.class` 只是降低风险，真正的活性仍依赖 volatile 状态与循环。`blocker` 只是诊断用 opaque 快照，不能拿它当同步变量；`LockSupport` 也不是应用层互斥锁，业务互斥应使用 `Lock` / `synchronized`。

## Links

- [AQS](/docs/CS/Java/JDK/Concurrency/AQS.md)
- [ReentrantLock](/docs/CS/Java/JDK/Concurrency/ReentrantLock.md)
- [Parker](/docs/CS/Java/JDK/Concurrency/Parker.md)
- [ReadWriteLock](/docs/CS/Java/JDK/Concurrency/ReadWriteLock.md)
- [StampedLock](/docs/CS/Java/JDK/Concurrency/StampedLock.md)
- [synchronized](/docs/CS/Java/JDK/Concurrency/synchronized.md)

## References

1. [OpenJDK jdk25u: Lock.java (jdk-25.0.5-ga)](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/java.base/share/classes/java/util/concurrent/locks/Lock.java)
2. [OpenJDK jdk25u: Condition.java (jdk-25.0.5-ga)](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/java.base/share/classes/java/util/concurrent/locks/Condition.java)
3. [OpenJDK jdk25u: LockSupport.java (jdk-25.0.5-ga)](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/java.base/share/classes/java/util/concurrent/locks/LockSupport.java)
4. [OpenJDK jdk25u: AbstractQueuedSynchronizer.java (jdk-25.0.5-ga)](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/java.base/share/classes/java/util/concurrent/locks/AbstractQueuedSynchronizer.java)
5. [Java SE 25 API: java.util.concurrent.locks.LockSupport](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/locks/LockSupport.html)
6. [Java SE 25 API: java.util.concurrent.locks.Condition](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/locks/Condition.html)