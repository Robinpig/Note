## Introduction

`StampedLock` 是 `java.util.concurrent.locks` 中一种**基于能力（capability-based）**的读写锁：它把锁的状态压缩进一个 64 位 `state` 字，每次加锁返回一个 **stamp（邮戳）** 作为持有锁和释放锁的凭证。它提供三种访问模式：

- **写模式（Writing）**：`writeLock()` / `tryWriteLock()`，独占访问；
- **读模式（Reading）**：`readLock()` / `tryReadLock()`，共享访问；
- **乐观读（Optimistic Reading）**：`tryOptimisticRead()` 只读取版本号，不真正加锁；随后用 `validate(stamp)` 检查期间是否发生过写。

与传统 `ReentrantReadWriteLock` 相比，`StampedLock` 的设计目标不是「可重入、带 `Condition` 的通用读写锁」，而是**给并发组件内部使用的低开销锁**。它的几个关键特征：

1. **不可重入**：同一线程重复获取写锁会死锁；读锁也不是可重入计数；
2. **乐观读不是锁**：`tryOptimisticRead()` 不修改 `state`、不阻塞写者，只是一个版本快照；
3. **stamp 驱动**：解锁、模式转换都需要传入 stamp，stamp 不匹配会抛 `IllegalMonitorStateException`（或转换返回 `0`）；
4. **状态编码紧凑**：读计数、写标志、版本号共用 64 位，读计数溢出进入 `readerOverflow`；
5. **等待队列是 CLH 变体**：读者可以挂在同一个 `ReaderNode` 的 `cowaiters` 链表上，形成「读者组」；
6. **非公平、best-effort**：`try*` 方法不保证任何公平策略；读写锁获取在队列和插队之间折中；
7. **不直接实现 `Lock` / `ReadWriteLock`**：提供 `asReadLock()`、`asWriteLock()`、`asReadWriteLock()` 视图，但视图不支持 `Condition`，且会丢弃 stamp；
8. **序列化后重置**：`readObject` 把 `state` 重置为 `ORIGIN`，因此不适合远程锁场景。

本文以 **JDK 25（`jdk-25.0.5-ga`）`java.util.concurrent.locks.StampedLock` 源码**为唯一实现基线，并对照 JLS 17.4 内存模型说明乐观读与写锁释放之间的可见性。

## Mental Model

### Three Modes and a Stamp

`StampedLock` 的三种模式并不是三个独立对象，而是同一个 `state` 字上的不同解释：

| 模式 | 获取方法 | 对 `state` 的作用 | 释放 / 校验 |
| --- | --- | --- | --- |
| 写模式 | `writeLock()` / `tryWriteLock()` | CAS 设置 `WBIT`，版本位保持不变 | `unlockWrite(stamp)` 把 `WBIT` 清除并推进版本 |
| 读模式 | `readLock()` / `tryReadLock()` | CAS 增加低 7 位读计数 `RUNIT` | `unlockRead(stamp)` 减一；最后一个读者唤醒后继 |
| 乐观读 | `tryOptimisticRead()` | 只读 `state`，返回版本快照 `state & SBITS` | `validate(stamp)` 用 `loadFence()` + 比较 `SBITS` |

stamp 的模式可以通过 `stamp & ABITS` 判断：

- `m == WBIT`：写模式 stamp；
- `m == 0L`：乐观读 stamp（即使当前实际持有读锁，乐观 stamp 的低位也是 0）；
- `0L < m <= RFULL`：读模式 stamp；
- `m == RBITS`：`state` 的特殊瞬态，表示正在用自旋锁修改 `readerOverflow`，不是合法用户 stamp；
- `stamp == 0L`：获取失败的特殊值，`validate(0)` 永远返回 `false`。

此外，JDK 10 起提供静态判断方法：

```java
public static boolean isWriteLockStamp(long stamp) {
    return (stamp & ABITS) == WBIT;
}

public static boolean isReadLockStamp(long stamp) {
    return (stamp & RBITS) != 0L;
}

public static boolean isLockStamp(long stamp) {
    return (stamp & ABITS) != 0L;
}

public static boolean isOptimisticReadStamp(long stamp) {
    return (stamp & ABITS) == 0L && stamp != 0L;
}
```

这些方法让「不知道 stamp 当前是读、写还是乐观读」的恢复逻辑可以统一释放：

```java
long stamp = lock.tryOptimisticRead();
try {
    // ...
    stamp = lock.tryConvertToWriteLock(stamp);
    // ...
} finally {
    if (StampedLock.isWriteLockStamp(stamp)) {
        lock.unlockWrite(stamp);
    }
}
```

### State Word Layout

`StampedLock` 的 `state` 是一个 `transient volatile long`，所有锁状态和版本信息都在里面：

```java
private static final int LG_READERS = 7; // 127 readers
private static final long RUNIT = 1L;
private static final long WBIT  = 1L << LG_READERS;       // 0x80
private static final long RBITS = WBIT - 1L;              // 0x7F
private static final long RFULL = RBITS - 1L;             // 0x7E
private static final long ABITS = RBITS | WBIT;           // 0xFF
private static final long SBITS = ~RBITS;                 // 清除低 7 位
private static final long RSAFE = ~(3L << (LG_READERS - 1));
private static final long ORIGIN = WBIT << 1;             // 0x100
```

初始 `state = ORIGIN = 0x100`。把它展开成二进制：

```text
高位：写锁版本 / 序列号（每次写锁释放推进 WBIT）
 bit 7：WBIT（写锁标志）
 bit 0-6：读计数（0..127；126 为 RFULL，127 为溢出自旋锁瞬态）
```

几个常量的含义：

- `RUNIT = 1`：一个读锁计数单位；
- `WBIT = 1 << 7 = 0x80`：写锁位；
- `RBITS = 0x7F`：低 7 位掩码，读计数 + 溢出自旋锁标志；
- `RFULL = 0x7E = 126`：读计数安全上限；达到 `RFULL` 后新读者进入 `readerOverflow`；
- `ABITS = 0xFF`：低 8 位访问位（读计数 + 写位）；
- `SBITS = ~RBITS`：保留高 57 位，用于版本比较；
- `RSAFE = ~(3L << 6)`：快速读路径的掩码，清除 bit 6 和 bit 7，避免接近读计数溢出或写锁状态时走快路径；
- `ORIGIN = 0x100`：初始未加锁状态，避免使用 `0` 作为合法版本（`0` 是失败 stamp）。

为什么选择非零初始值？因为 `0` 被用作「获取失败」的返回值；如果初始 `state` 也是 `0`，就会和失败 stamp 混淆。

为什么写锁释放要推进版本号？写锁释放时 `state` 高位的版本加一（`s += WBIT`），这样乐观读的版本比较就能发现「乐观读期间发生过写」。如果版本不递增，`tryOptimisticRead()` 拿到的 stamp 在写锁获取又释放之后仍然可能相等，乐观读就无法识别数据已经被改写。这也是 `state` 同时承担「序列号」角色的原因。

![StampedLock 的 state 位布局](./img/stampedlock-state-word-sketch.svg)
<p style="text-align: center;">图 1. StampedLock 的 state 位布局：低 7 位是读计数，bit 7 是写锁标志 WBIT，高位记录写锁释放次数；ORIGIN=WBIT&lt;&lt;1 避免与失败值 0 冲突；RFULL=126 后读者转入 readerOverflow，RBITS=127 作为溢出更新的自旋锁瞬态值。</p>

### Reader Overflow

低 7 位最多表示 126 个安全读者（`RFULL`），继续增加读者会进入溢出路径。`readerOverflow` 是普通 `int`，不直接 CAS；它受一个「状态字自旋锁」保护：

```java
private transient int readerOverflow;

private long tryIncReaderOverflow(long s) {
    if ((s & ABITS) != RFULL)
        Thread.onSpinWait();
    else if (casState(s, s | RBITS)) {
        ++readerOverflow;
        return state = s;
    }
    return 0L;
}

private long tryDecReaderOverflow(long s) {
    if ((s & ABITS) != RFULL)
        Thread.onSpinWait();
    else if (casState(s, s | RBITS)) {
        int r; long nextState;
        if ((r = readerOverflow) > 0) {
            readerOverflow = r - 1;
            nextState = s;
        } else
            nextState = s - RUNIT;
        return state = nextState;
    }
    return 0L;
}
```

流程是：

1. 当 `s & ABITS == RFULL` 时，CAS 把 `state` 的访问位从 `RFULL` 改成 `RBITS`（低 8 位全 1）；
2. `RBITS` 是一个瞬态标记：其他读者看到 `m == RBITS` 会自旋等待，直到溢出更新完成；
3. 持有溢出锁的线程修改 `readerOverflow`（加一或减一），然后把 `state` 写回 `s`；
4. 释放溢出锁后，`state` 的访问位恢复为 `RFULL`，读者计数由 `RFULL + readerOverflow` 表示。

`getReadLockCount(long s)` 也据此计算：

```java
private int getReadLockCount(long s) {
    long readers;
    if ((readers = s & RBITS) >= RFULL)
        readers = RFULL + readerOverflow;
    return (int) readers;
}
```

因此，状态字中的 `m == RBITS` 不是一个合法的锁状态，而是「溢出自旋锁持有中」的瞬态；这也解释了注释中 `LG_READERS = 7 // 127 readers` 与实际安全上限 `RFULL = 126` 的差异。

### Stamp Semantics

stamp 不是锁句柄，而是一个**版本化凭证**：

- 写锁 stamp = `state` 的快照，其中低 8 位为 `WBIT`，高位是当前版本；
- 读锁 stamp = 加读锁后的 `state` 快照，其中低 7 位包含读计数；
- 乐观读 stamp = `tryOptimisticRead()` 返回的 `state & SBITS`（`SBITS` 清低 7 位；成功前提是 `WBIT == 0`，因此实际低 8 位全为 0，只保留版本高位）；
- `validate(stamp)` 不检查低 7 位读计数，只检查版本位（`stamp & SBITS` 与 `state & SBITS`），因此乐观读期间即使有别的读者增加/减少计数，只要没有写锁发生，验证仍可通过；
- 解锁时用 `state == stamp` 或 `(state & SBITS) == (stamp & SBITS)` 检查 stamp 是否仍对应当前状态，防止使用过期 stamp 释放锁。

`validate` 的实现很关键：

```java
public boolean validate(long stamp) {
    U.loadFence();
    return (stamp & SBITS) == (state & SBITS);
}
```

`U.loadFence()` 在读取 `state` 之前插入 LoadLoad 屏障，确保乐观读区里对字段的读取不会被编译器/处理器重排到 `validate` 之后，也确保 `state` 的读取不会被提前到用户字段读取之前。这个顺序约束比普通的 volatile 读更强，因为乐观读的整个模式依赖于「先读数据，再校验版本」的因果顺序。

### Not a Replacement for Lock

`StampedLock` 与常见锁的定位区别：

| 维度 | StampedLock | ReentrantLock | ReentrantReadWriteLock |
| --- | --- | --- | --- |
| 互斥 / 共享 | 写独占、读共享、乐观读无锁 | 独占 | 读共享、写独占 |
| 可重入 | 否 | 是 | 是 |
| 条件队列 | 否（`as*Lock()` 的 `newCondition()` 抛 UOE） | 是 | 是 |
| 读写转换 | `tryConvertTo*` 原子转换 | 不适用 | 不支持读锁升级；可通过写锁降级 |
| 公平性 | best-effort、近似 phase-fair | 可选公平 | 可选公平 |
| 乐观读 | 支持 | 不支持 | 不支持 |
| 等待队列 | CLH 变体 + 读者 `cowaiters` 组 | AQS CLH | AQS CLH |
| 适用场景 | 组件内部、读多写少、短读路径 | 通用互斥 | 通用读写分离 |

`StampedLock` 的 Javadoc 明确说它是「开发线程安全组件时的内部工具」：使用它需要了解被保护数据的表示和一致性要求，尤其是乐观读的「先读后校验」协议。它不是 `synchronized` 或 `ReentrantLock` 的无条件替代品。

## Optimistic Read

### Protocol

乐观读的基本协议：

```java
double distanceFromOrigin() {
    long stamp = sl.tryOptimisticRead();
    double currentX = x, currentY = y;
    if (!sl.validate(stamp)) {
        stamp = sl.readLock();
        try {
            currentX = x;
            currentY = y;
        } finally {
            sl.unlockRead(stamp);
        }
    }
    return Math.sqrt(currentX * currentX + currentY * currentY);
}
```

步骤拆开看：

1. **取版本快照**：`tryOptimisticRead()` 读取 `state`，若无写锁（`WBIT` 未置位）返回 `state & SBITS`，否则返回 `0`；
2. **读取字段到局部变量**：乐观读期间字段可能被写者修改，不能假设读到的 `x`、`y` 一致；
3. **校验**：`validate(stamp)` 用 `loadFence()` 后比较版本位；如果版本未变，认为读取期间没有写锁完成过，读到的值是某个一致状态的快照；
4. **失败回退**：如果校验失败，升级为悲观 `readLock()`，在持锁状态下重新读取字段，然后 `unlockRead(stamp)`。

为什么必须在 `validate` 之前把字段复制到局部变量？如果校验通过后又重新读取 `x`/`y`，那次读取不在校验保护范围内，可能看到新写入。乐观读 section 只能读取字段并保存到局部变量，留待验证后使用；如果读取的是对象/数组引用，还要检查后续访问的元素/字段是否可能被写者改变，必要时要重新校验或复制所需数据。

### Validation and Memory Ordering

`validate` 的两行实现包含两个要点：

- `U.loadFence()`：阻止后续 load 被重排到校验之前/之前的 load 被重排到校验之后；
- 比较 `stamp & SBITS` 与 `state & SBITS`：只比较版本位，忽略低 8 位的读计数/写位。

为什么 `validate` 需要 fence 而不是普通 `volatile` 读？`state` 字段本身是 `volatile`，一次 volatile 读有 acquire 语义，但乐观读的保护对象是「读者在拿到 stamp 之后读取的普通字段」；需要保证的是：

- 用户字段的读取完成于 `validate` 读 `state` 之前；
- `validate` 读到的 `state` 是最新版本，且这个版本比较要覆盖用户字段读取期间发生的写锁。

`loadFence()` 在 `state` 读取之前建立 LoadLoad 顺序，配合 `state` 的 volatile 语义，使「写锁释放推进版本」与「乐观读校验失败」之间的同步关系成立。Javadoc 还承诺：

> 如果 `validate(stamp)` 返回 true，则最近一次写锁释放之前的所有动作，happen-before 调用 `tryOptimisticRead()` 之后的所有动作。

这里的「最近一次写锁释放之前」是指与 stamp 对应版本之前已经完成的写锁写入；如果验证通过，说明从取 stamp 到验证期间没有发生过完整的写锁获取/释放周期，读者看到的数据没有与写锁临界区并发。

### Failure and Fallback

乐观读失败时有两种处理：

- **重试乐观读**：适合写很少、失败代价低的场景；
- **转悲观读锁**：`readLock()` 会阻塞直到没有写者，然后重新读取并校验一致性。

不能只在失败时继续使用已经读到的局部变量，因为失败意味着读的过程中可能有写者修改了字段；局部变量可能是混合状态。`validate` 返回 false 后必须丢弃不一致快照，转悲观读锁重新读取。

![乐观读的读取、校验与回退](./img/stampedlock-optimistic-read-sketch.svg)
<p style="text-align: center;">图 2. 乐观读的协议：tryOptimisticRead 只取版本快照；字段先读入局部变量；validate 用 loadFence 与版本比较确认期间没有写锁完成；验证失败则回退到 readLock 重新读取，验证成功才使用局部变量。</p>

## Internal Data Structure

### Node Family

等待队列的节点不是单一类型，而是 `Node` 抽象基类加两个子类：

```java
static final int WAITING   = 1;
static final int CANCELLED = 0x80000000; // must be negative

abstract static class Node {
    volatile Node prev;
    volatile Node next;
    Thread waiter;
    volatile int status;

    final boolean casPrev(Node c, Node v) {
        return U.weakCompareAndSetReference(this, PREV, c, v);
    }
    final boolean casNext(Node c, Node v) {
        return U.weakCompareAndSetReference(this, NEXT, c, v);
    }
    final int getAndUnsetStatus(int v) {
        return U.getAndBitwiseAndInt(this, STATUS, ~v);
    }
    final void setPrevRelaxed(Node p) {
        U.putReference(this, PREV, p);
    }
    final void setStatusRelaxed(int s) {
        U.putInt(this, STATUS, s);
    }
    final void clearStatus() {
        U.putIntOpaque(this, STATUS, 0);
    }
    // ...
}

static final class WriterNode extends Node { }

static final class ReaderNode extends Node {
    volatile ReaderNode cowaiters;
    final boolean casCowaiters(ReaderNode c, ReaderNode v) {
        return U.weakCompareAndSetReference(this, COWAITERS, c, v);
    }
}
```

几个字段/状态的设计含义：

- `prev`、`next`、`status` 都是 volatile：队列链的修改需要在 CAS/weak CAS 中可见；
- `waiter` 不是 volatile：它在节点入队/等待前写入，且通过 `status` 的写与 `LockSupport.unpark` 建立发布关系；
- `status` 使用 `WAITING = 1` 和 `CANCELLED = 0x80000000`（负数），负数表示取消节点；
- `clearStatus()` 用 `putIntOpaque`，只需要原子性、不需要 acquire/release 语义；
- `setPrevRelaxed` / `setStatusRelaxed` 用于尚未发布到队列/尚未启用信号前的赋值；
- `WriterNode` 没有额外字段，一个节点代表一个写者；
- `ReaderNode` 额外有 `cowaiters` 指针，把同一批等待的读者挂在 leader 节点下，形成读者组。

为什么读者要分组？如果每个读者都作为独立节点挂入 CLH 队列，读者很多时队列会很长，写者释放锁后需要逐个唤醒；`cowaiters` 让一批读者共享一个 `ReaderNode` 的队列位置，leader 获得锁时一次性 `signalCowaiters` 唤醒组内读者，降低队列管理和唤醒成本。这也让调度策略接近「phase-fair」：读者组和写者按阶段交替，而不是无限制让读者插队。

![StampedLock 的等待队列节点家族](./img/stampedlock-node-family-sketch.svg)
<p style="text-align: center;">图 3. 等待队列节点家族：Node 基类保存 prev/next/waiter/status 与弱 CAS 改链方法；WriterNode 一个节点代表一个写者；ReaderNode 通过 cowaiters 链把同批等待读者组织成组，唤醒时由 leader 批量释放。</p>

### Wait Queue and Cowaiters

锁对象上只有两个指针：

```java
private transient volatile Node head;
private transient volatile Node tail;
```

队列是一个带 dummy head 的 CLH 变体：

- `head` 和 `tail` 都是 volatile `Node`；
- 初始化队列时通过 `tryInitializeHead(Node h)` 用 CAS 把 `head` 从 null 改为 dummy node，并把 `tail = h`；
- 新节点入队时先 `setPrevRelaxed(t)`，再 CAS `tail`，成功后把旧 tail 的 `next` 指向新节点；
- `prev` 在节点入队前稳定，用于判断前驱是否取消或是否轮到自己；
- `next` 只在前驱确认后继存在、可唤醒时可见，所以 `signalNext` 只在前驱 `h.next != null` 且后继 `status > 0` 时唤醒；
- 取消节点通过 `cancelAcquire` 设置 `CANCELLED`、`waiter = null`，调用 `cleanQueue()` 从 tail 向 head 清理，必要时唤醒被重新链接的后继。

读者组的挂载方式：

- 若当前 `tail` 是存活的 `ReaderNode`，新来的读者不必创建新队列节点，而是把自己的 `ReaderNode` 挂到 leader 的 `cowaiters` 链上；
- leader 在获得读锁时调用 `signalCowaiters(node)`，把 cowaiters 链上的节点逐个 CAS 摘除并 `LockSupport.unpark`；
- 如果 leader 失效（取消、前驱为空等），组内读者退出 cowait 循环，重新尝试 `tryAcquireRead()` 或重新入队；
- 非 leader 读者如果中断/超时，`cancelCowaiter(node, leader)` 把自身从 cowaiters 链摘除。

![StampedLock 的等待队列](./img/stampedlock-wait-queue-sketch.svg)
<p style="text-align: center;">图 4. 等待队列：head/tail 维护一条混合节点 CLH 链；WriterNode 与 ReaderNode 按到达顺序入队；同一批读者通过 cowaiters 挂在 tail ReaderNode 下，释放时 signalNext 唤醒后继，leader 唤醒时 signalCowaiters 批量释放组内读者，取消节点由 cleanQueue/cancelAcquire 摘除。</p>

## Acquisition and Release

### Fast Paths

`writeLock()` 先尝试一次无锁 CAS：

```java
public long writeLock() {
    long s = U.getLongOpaque(this, STATE) & ~ABITS, nextState;
    if (casState(s, nextState = s | WBIT)) {
        U.storeStoreFence();
        return nextState;
    }
    return acquireWrite(false, false, 0L);
}
```

`U.getLongOpaque` 是 opaque 读：只需要原子性，不需要 acquire；`& ~ABITS` 清空低 8 位，只保留版本高位作为 CAS 期望值。如果当前 `state` 低 8 位为 0（未加锁），CAS 把 `WBIT` 置位成功；随后 `U.storeStoreFence()` 确保写锁获取之前的访问不会越过获取点（Javadoc/源码注释说明序列校验需要比普通 volatile 读更严格的顺序）。失败则进入 `acquireWrite(false, false, 0L)`。

读锁快路径类似：

```java
public long readLock() {
    long s = U.getLongOpaque(this, STATE) & RSAFE, nextState;
    if (casState(s, nextState = s + RUNIT))
        return nextState;
    else
        return acquireRead(false, false, 0L);
}
```

`& RSAFE` 清除 bit 6 和 bit 7，保证只有当读计数远离溢出且没有写锁时才走快速 CAS；否则进入 `acquireRead`。`tryWriteLock()` 直接调用 `tryAcquireWrite()`，`tryReadLock()` 直接调用 `tryAcquireRead()`；带超时/可中断的变体在进入队列前还会检查 `Thread.interrupted()`。

### acquireWrite

`acquireWrite(boolean interruptible, boolean timed, long time)` 的主循环可以拆成四段：

1. **前驱检查**：如果节点已入队，取 `pred = node.prev`；若 `pred.status < 0` 说明前驱取消，调用 `cleanQueue()` 清理并重试；若 `pred.prev == null` 说明前驱是 dummy head，调用 `Thread.onSpinWait()` 等待前驱完成入队；
2. **尝试获取**：如果当前是队首（`first`）或还没有前驱，且 `(state & ABITS) == 0`，CAS 设置 `WBIT`；成功后插入队列头部（把 `head` 指向自己，摘除旧前驱），必要时恢复中断标记；
3. **入队**：如果没有节点则 new `WriterNode`；如果没有前驱则把节点挂到 tail；若 tail 为空则创建 dummy head；若 CAS tail 失败就清空 `prev` 重试；
4. **自旋与挂起**：若自己是队首，先做少量 `spins` 自旋（`Thread.onSpinWait()`）；`status == 0` 时设置 `waiter` 与 `WAITING`；否则调用 `LockSupport.park` / `parkNanos`；park 返回后 `clearStatus()`，检查中断与超时。

简化流程：

```java
for (;;) {
    // 1. 处理前驱取消 / 前驱未完成
    // 2. 若可获取：CAS state | WBIT，storeStoreFence，入队头，返回
    // 3. 若未入队：new WriterNode，casTail 入队
    // 4. 若队首：spins 自旋；否则 status=WAITING + park
}
cancelAcquire(node);
return (interrupted || Thread.interrupted()) ? INTERRUPTED : 0L;
```

其中 `spins` / `postSpins` 是自适应的短自旋计数：刚被唤醒的线程先做少量自旋，避免马上 park 又马上被 unpark；自旋次数按位增长，减少长期自旋的 CPU 消耗。`@ReservedStackAccess` 标注在 `writeLock`/`readLock`/`tryUnlock*` 等入口上，让这些方法在栈空间紧张时可以使用 JVM 保留栈，避免在 `finally` 解锁路径上因 `StackOverflowError` 掩盖原始异常。

### acquireRead and Cowaiting

`acquireRead(boolean interruptible, boolean timed, long time)` 比 `acquireWrite` 多了一层「读者组」逻辑：

1. **空队列快速获取**：如果 `tail == null` 或 `tail.prev == null`，尝试 `tryAcquireRead()`；成功直接返回；
2. **初始化队头**：如果 `tail == null`，创建 dummy `WriterNode` 作为 head；
3. **作为 leader 入队**：如果当前 tail 不是存活 `ReaderNode`，新建 `ReaderNode` 挂到 tail 后面，进入第二段等待循环（与 `acquireWrite` 基本一致，但成功时调用 `signalCowaiters(node)` 而不是只唤醒一个后继）；
4. **作为 cowaiters 加入**：如果 tail 是存活的 `ReaderNode`，进入 cowait 循环：
   - 把自己的 `ReaderNode` 挂到 `leader.cowaiters`；
   - 有时限则 `parkNanos`，无时限则 `park`；
   - 被唤醒后调用 `Thread.interrupted()` 记录并清除中断；若是 interruptible 或超时，调用 `cancelCowaiter(node, leader)` 并返回；
   - leader 释放/取消或前驱变化时，跳出 cowait 重新尝试 `tryAcquireRead()`；
5. **leader 成功后**：把 `head` 指向 leader，清空旧前驱的 `next`，调用 `signalCowaiters(node)` 唤醒组内所有读者，必要时恢复中断标记；
6. **取消**：`cancelAcquire(node)` 设置 `CANCELLED`、`waiter=null`、调用 `cleanQueue()`；如果节点是 `ReaderNode`，还会 `signalCowaiters` 唤醒其组员。

读者组的加入使用弱 CAS：

```java
ReaderNode c = leader.cowaiters;
node.setCowaitersRelaxed(c);
attached = leader.casCowaiters(c, node);
if (!attached) {
    node.setCowaitersRelaxed(null);
}
```

`signalCowaiters` 逐个摘除并唤醒：

```java
private static void signalCowaiters(ReaderNode node) {
    if (node != null) {
        for (ReaderNode c; (c = node.cowaiters) != null; ) {
            if (node.casCowaiters(c, c.cowaiters))
                LockSupport.unpark(c.waiter);
        }
    }
}
```

注意 `releaseWrite` 只调用 `signalNext(head)`，不会直接遍历所有 cowaiters；cowaiters 的唤醒由获得读锁的 leader 完成，其他 cowaiters 也会在醒来后帮助推进。

### Release Paths

写锁释放：

```java
public void unlockWrite(long stamp) {
    if (state != stamp || (stamp & WBIT) == 0L)
        throw new IllegalMonitorStateException();
    releaseWrite(stamp);
}

private long releaseWrite(long s) {
    long nextState = state = unlockWriteState(s);
    signalNext(head);
    return nextState;
}

private static long unlockWriteState(long s) {
    return ((s += WBIT) == 0L) ? ORIGIN : s;
}
```

`unlockWriteState` 把 `WBIT` 清除并推进版本：`s + WBIT` 会把 bit 7 的 1 变成 0 并进位到更高版本位；如果 64 位长度溢出回 0，则回绕到 `ORIGIN`（避免 0 失败值）。释放后调用 `signalNext(head)` 唤醒 head 的后继（如果后继 `status > 0`）。

读锁释放：

```java
public void unlockRead(long stamp) {
    long s, m;
    if ((stamp & RBITS) != 0L) {
        while (((s = state) & SBITS) == (stamp & SBITS) &&
               ((m = s & RBITS) != 0L)) {
            if (m < RFULL) {
                if (casState(s, s - RUNIT)) {
                    if (m == RUNIT)
                        signalNext(head);
                    return;
                }
            }
            else if (tryDecReaderOverflow(s) != 0L)
                return;
        }
    }
    throw new IllegalMonitorStateException();
}
```

要点：

- 先验证 `stamp & RBITS != 0`，确保是读锁 stamp；
- 用 `(state & SBITS) == (stamp & SBITS)` 检查版本未变；
- `m < RFULL` 时直接 CAS 减 `RUNIT`；
- 如果 `m == RUNIT`，说明它是最后一个读锁，减完后读计数归零，调用 `signalNext(head)` 唤醒等待的写者；
- 如果 `m >= RFULL`，走 `tryDecReaderOverflow` 减少 `readerOverflow`，必要时把 `state` 的读计数减一；
- 失败则抛 `IllegalMonitorStateException`。

`unlock(long stamp)` 根据 `stamp & WBIT` 分流到 `unlockWrite` 或 `unlockRead`。

### Conversion Methods

`StampedLock` 提供三个原子转换方法，避免「解锁再重新加锁」的窗口：

#### tryConvertToWriteLock

```java
public long tryConvertToWriteLock(long stamp) {
    long a = stamp & ABITS, m, s, nextState;
    while (((s = state) & SBITS) == (stamp & SBITS)) {
        if ((m = s & ABITS) == 0L) {
            if (a != 0L)
                break;
            if (casState(s, nextState = s | WBIT)) {
                U.storeStoreFence();
                return nextState;
            }
        } else if (m == WBIT) {
            if (a != m)
                break;
            return stamp;
        } else if (m == RUNIT && a != 0L) {
            if (casState(s, nextState = s - RUNIT + WBIT))
                return nextState;
        } else
            break;
    }
    return 0L;
}
```

三种成功路径：

1. 当前未加锁且传入的是乐观读 stamp（`a == 0`）：CAS 设置 `WBIT`，返回写 stamp；
2. 当前已经持有写锁且传入写 stamp：直接返回原 stamp；
3. 当前只有自己一个读者（`m == RUNIT`）且传入读 stamp：CAS 把 `s - RUNIT + WBIT`，即从「1 个读者」原子变成「写锁持有」；
4. 其它情况（有多个读者、版本已变、stamp 模式不匹配）返回 `0`。

注意：从读锁升级写锁只有在「没有其他读者」时才成功；如果有其他读者，返回 `0`，调用方必须释放读锁再阻塞获取写锁（否则两个读者互相等待对方释放，形成死锁）。

#### tryConvertToReadLock

```java
public long tryConvertToReadLock(long stamp) {
    long a, s, nextState;
    while (((s = state) & SBITS) == (stamp & SBITS)) {
        if ((a = stamp & ABITS) >= WBIT) {
            if (s != stamp) // write stamp
                break;
            nextState = state = unlockWriteState(s) + RUNIT;
            signalNext(head);
            return nextState;
        } else if (a == 0L) { // optimistic read stamp
            if ((s & ABITS) < RFULL) {
                if (casState(s, nextState = s + RUNIT))
                    return nextState;
            } else if ((nextState = tryIncReaderOverflow(s)) != 0L)
                return nextState;
        } else { // already a read stamp
            if ((s & ABITS) == 0L)
                break;
            return stamp;
        }
    }
    return 0L;
}
```

三种成功路径：

1. 写锁降级为读锁：`state = unlockWriteState(s) + RUNIT`，同时推进版本并加一个读计数，然后 `signalNext(head)`；
2. 乐观读转读锁：如果无写锁且读计数未满，CAS 加 `RUNIT`；否则走 `readerOverflow`；
3. 已经是读锁 stamp 且当前仍有读者：返回原 stamp。

#### tryConvertToOptimisticRead

```java
public long tryConvertToOptimisticRead(long stamp) {
    long a, m, s, nextState;
    U.loadFence();
    while (((s = state) & SBITS) == (stamp & SBITS)) {
        if ((a = stamp & ABITS) >= WBIT) {
            if (s != stamp)   // write stamp
                break;
            return releaseWrite(s);
        } else if (a == 0L) { // already an optimistic read stamp
            return stamp;
        } else if ((m = s & ABITS) == 0L) { // invalid read stamp
            break;
        } else if (m < RFULL) {
            if (casState(s, nextState = s - RUNIT)) {
                if (m == RUNIT)
                    signalNext(head);
                return nextState & SBITS;
            }
        } else if ((nextState = tryDecReaderOverflow(s)) != 0L)
            return nextState & SBITS;
    }
    return 0L;
}
```

它相当于「tryUnlock」：如果当前持有写锁，释放并返回版本快照；如果持有读锁，减少读计数并返回去掉低位的版本；如果已经是乐观读 stamp，直接返回；否则返回 `0`。

### Cancellation, Interrupts, and OOME

`acquireWrite` / `acquireRead` 用同一套中断/超时处理框架：

- `Thread.interrupted()` 不仅返回当前中断状态，还会**清除中断标记**；代码用 `interrupted |= Thread.interrupted()` 记录是否曾经中断，避免反复 park 时被中断标记立刻打断；
- `interruptible == true` 的方法（`lockInterruptibly`、带超时的 `tryLock`）在检测到中断或超时后退出循环，调用 `cancelAcquire` / `cancelCowaiter`，返回 `INTERRUPTED` 或 `0`，上层抛出 `InterruptedException` 或返回失败；
- `interruptible == false` 的 `writeLock()` / `readLock()` 不因为中断提前返回，而是记录 `interrupted`，在最终成功获取锁后调用 `Thread.currentThread().interrupt()` 恢复中断标记，保持 `Lock.lock()` 对中断的处理语义；
- `cancelAcquire(node)` 把节点标为 `CANCELLED`、清空 `waiter`、调用 `cleanQueue()` 摘除取消节点并可能唤醒被重新链接的后继；如果是 `ReaderNode`，还会唤醒其 cowaiters；
- `cancelCowaiter(node, leader)` 只从 leader 的 cowaiters 链表摘除当前节点，不直接清理队列其它节点。

OOME 处理：`acquireWrite` / `acquireRead` 在创建节点或 dummy head 时可能遇到 `OutOfMemoryError`。JDK 25 捕获 OOME 后回退到 `spinLockOnOOME`：

```java
private long spinLockOnOOME(boolean write, boolean interruptible,
                            boolean timed, long time) {
    long startTime = (timed) ? System.nanoTime() : 0L;
    for (int spins = 0;;) {
        long s = (write) ? tryAcquireWrite() : tryAcquireRead();
        if (s != 0L)
            return s;
        Thread.onSpinWait();
        if ((++spins & (1 << 8)) == 0) {  // occasionally check
            if (interruptible && Thread.interrupted())
                return INTERRUPTED;
            if (timed && System.nanoTime() - startTime > time)
                return 0L;
        }
    }
}
```

它退化成「自旋尝试获取」，每 256 次检查中断和超时；这是在失去队列节点分配能力时保证活性的一种兜底。

**纠正旧页关于中断导致 CPU 飙升的说法**：现代 JDK 的 `acquireWrite` / `acquireRead` 在 `park` 返回后都会调用 `Thread.interrupted()`，该调用会读取并清除中断标记；因此被中断的线程不会因为中断标记一直置位而让后续 `park` 持续立即返回。对不可中断的 `readLock()`，线程会记录中断并继续等待，成功获取后再恢复中断标记；对可中断的 `readLockInterruptibly()`，线程会取消并抛 `InterruptedException`。真正会持续自旋的路径是 OOME 兜底 `spinLockOnOOME`（以及激活信号前的短自旋/`onSpinWait`），而不是正常的 park 中断处理。

![StampedLock 的获取、唤醒与取消流程](./img/stampedlock-acquire-flow-sketch.svg)
<p style="text-align: center;">图 5. StampedLock 的获取、唤醒与取消流程：快速路径 CAS state 成功即返回；失败后写者入 CLH 队列等待，读者可挂在 tail ReaderNode 的 cowaiters 下；释放时 signalNext 唤醒后继，leader 用 signalCowaiters 批量唤醒读者，中断/超时走 cancelAcquire 或 cancelCowaiter。</p>

## Sample

`Point` 示例覆盖三种模式：

```java
class Point {
    private double x, y;
    private final StampedLock sl = new StampedLock();

    void move(double deltaX, double deltaY) { // write lock
        long stamp = sl.writeLock();
        try {
            x += deltaX;
            y += deltaY;
        } finally {
            sl.unlockWrite(stamp);
        }
    }

    double distanceFromOrigin() { // optimistic read
        long stamp = sl.tryOptimisticRead();
        double currentX = x, currentY = y;
        if (!sl.validate(stamp)) {
            stamp = sl.readLock();
            try {
                currentX = x;
                currentY = y;
            } finally {
                sl.unlockRead(stamp);
            }
        }
        return Math.sqrt(currentX * currentX + currentY * currentY);
    }

    void moveIfAtOrigin(double newX, double newY) { // read -> write conversion
        long stamp = sl.readLock();
        try {
            while (x == 0.0 && y == 0.0) {
                long ws = sl.tryConvertToWriteLock(stamp);
                if (ws != 0L) {
                    stamp = ws;
                    x = newX;
                    y = newY;
                    break;
                } else {
                    sl.unlockRead(stamp);
                    stamp = sl.writeLock();
                }
            }
        } finally {
            sl.unlock(stamp);
        }
    }
}
```

三个方法的要点：

- `move`：写锁独占，`finally` 用 stamp 释放；
- `distanceFromOrigin`：乐观读先读字段到局部变量，校验失败则回退悲观读；
- `moveIfAtOrigin`：读锁尝试升级写锁；如果当前有其他读者导致 `tryConvertToWriteLock` 返回 0，必须先释放读锁再获取写锁，不能两个读者互相等待升级。

## Views, Serialization, and Limits

### Lock Views

`StampedLock` 不直接实现 `Lock` 或 `ReadWriteLock`，但提供适配视图：

- `asReadLock()`：`lock()` → `readLock()`，`unlock()` → `unstampedUnlockRead()`；
- `asWriteLock()`：`lock()` → `writeLock()`，`unlock()` → `unstampedUnlockWrite()`；
- `asReadWriteLock()`：`readLock()` 返回 `asReadLock()`，`writeLock()` 返回 `asWriteLock()`。

视图会让用户丢掉了 stamp，因此内部使用 `unstampedUnlockWrite()` / `unstampedUnlockRead()`：不需要用户传 stamp，直接检查当前状态并释放。代价是：

- 无法使用 `tryConvertTo*` 转换；
- 视图不支持 `Condition`，`newCondition()` 抛 `UnsupportedOperationException`；
- 仍然不可重入；
- 视图对象缓存于 `readLockView` / `writeLockView` / `readWriteLockView` 字段，不是每次新建。

### Serialization and Stamp Limits

- `StampedLock` 可序列化，但 `readObject` 只是调用 `defaultReadObject()` 后把 `state = ORIGIN`，**反序列化后总是未加锁状态**，不保留任何锁持有者/队列，因此不能用于远程锁或跨 JVM 协调；
- stamp 是有限位的（实际只有 57 位版本空间左右），且不是密码学安全随机数；有效 stamp 可能被猜测，不能作为安全令牌；
- 版本位会在不断写锁释放后循环；Javadoc 提到 stamp 值在连续运行至少一年后才会回收（取决于写锁频率），若 stamp 长期搁置超过回收周期，`validate` 可能误判；实际代码依赖高位版本递增与回绕，长期存活的乐观 stamp 不应无限期复用；
- `readLock()` / `writeLock()` 不可重入；同线程重复加写锁会阻塞自己；读锁嵌套多次获取会消耗多个读计数，必须对应释放；
- 乐观读 section 不能调用无法容忍不一致性的未知方法；读对象引用后访问其内部字段/数组元素时尤其要小心。

## Tuning and Performance

### CPU and Spin Behavior

`StampedLock` 的等待策略是「短自旋 + park + 自适应 postSpins」：

- `spins` 初始为 0，在队首且尚未 park 时按 `spins = postSpins = (byte)((postSpins << 1) | 1)` 增长；
- 被 unpark 后先自旋，避免「刚醒来又立刻 park」的抖动；
- 自旋循环使用 `Thread.onSpinWait()` 向处理器提示当前在忙等；
- 真正阻塞使用 `LockSupport.park` / `parkNanos`，不会占用 CPU；
- `tryAcquireRead()`/`tryAcquireWrite()` 失败返回 0，不做任何锁状态推断，调用方可以重试或走队列。

常见性能优化点：

1. **读多写少**：乐观读避免读锁的 CAS 竞争；字段读完后一次 `validate` 成本远低于 `readLock`；
2. **短读临界区**：乐观读 section 只读字段到局部变量，不要做 I/O、阻塞调用或复杂计算；
3. **高竞争写**：写锁竞争时队列化，`spins` 自适应避免过度自旋；
4. **读者很多**：`cowaiters` 把读者组成一组，降低队列长度和唤醒次数；
5. **不要嵌套不可重入调用**：锁保护的方法不要调用可能再次获取同一 `StampedLock` 的外部回调；
6. **CPU 飙升排查**：优先检查是否在 OOME 兜底 `spinLockOnOOME`、或业务自己在乐观读失败后忙循环重试；正常 `park` 路径不应因一次中断永久占满 CPU。

### Comparison with ReentrantReadWriteLock

| 维度 | StampedLock | ReentrantReadWriteLock |
| --- | --- | --- |
| 读/写模式 | 读、写、乐观读 | 读、写 |
| 可重入 | 不支持 | 支持 |
| 条件等待 | 不支持（视图 UOE） | 支持 `Condition` |
| 读锁升级写锁 | `tryConvertToWriteLock` 仅在无其他读者时成功 | 不支持直接升级 |
| 写锁降级读锁 | `tryConvertToReadLock` / `tryConvertToOptimisticRead` | 写锁持有者可再获取读锁后释放写锁 |
| 公平性 | best-effort，近似 phase-fair | 可构造公平锁 |
| 乐观读 | 支持，需 validate 协议 | 不支持 |
| 适用场景 | 组件内部、读多写少、短读路径 | 通用读写锁、需要条件和重入 |

## Pitfalls

1. **把 `tryOptimisticRead()` 当读锁**。它不阻塞写者、不修改锁状态；读字段后必须 `validate`，失败要重读，不能直接用可能不一致的局部变量。
2. **`validate` 前没有把字段保存到局部变量，或验证后重新读字段**。乐观读只保护「取 stamp 后到 validate 前」读入局部变量的数据；validate 后重新读取不在保护范围内。
3. **在乐观读 section 访问未复制的对象/数组内部状态**。拿到引用后对象字段可能被写者修改；要么复制所需字段，要么校验后重新验证/复制。
4. **忘记 `finally` 释放 stamp**。`StampedLock` 不会自动释放；异常路径遗漏 `unlockWrite`/`unlockRead` 会导致后续线程永久阻塞。
5. **重复加锁/重入**。`StampedLock` 不可重入，同线程重复 `writeLock()` 会阻塞；读锁嵌套必须配对释放。
6. **读锁升级写锁时不释放读锁**。`tryConvertToWriteLock` 只有在 `m == RUNIT`（唯一读者）时成功；多个读者都持有读锁并等待升级会死锁，失败时必须先 `unlockRead` 再 `writeLock`。
7. **使用错误 stamp 解锁**。`unlockWrite`/`unlockRead` 校验 `state` 与 stamp；stamp 过期或模式不匹配会抛 `IllegalMonitorStateException`；`validate(0)` 永远 false。
8. **把视图当作条件锁**。`asReadLock()`/`asWriteLock()` 的 `newCondition()` 抛 `UnsupportedOperationException`；视图丢弃 stamp，不能再用 `tryConvertTo*`。
9. **序列化后以为锁状态保留**。反序列化总是重置为 `ORIGIN`，不能用于跨 JVM 远程互斥。
10. **依赖乐观读 stamp 长期有效**。stamp 版本位有限且可能回绕；长期保存 stamp 再验证可能失效或误判。
11. **把 `readLock()` 的中断当成异常退出**。不带 `Interruptibly` 的方法不抛 `InterruptedException`；它记录中断并在成功获取后恢复中断标记；需要中断语义用 `readLockInterruptibly()`/`tryReadLock(timeout)`。
12. **用旧博客的「中断导致无限自旋」结论诊断现代 JDK**。JDK 25 在 park 后调用 `Thread.interrupted()` 会清除标记；正常中断不会无限 park 自旋；CPU 飙升更可能是 OOME 自旋兜底或业务重试逻辑。

## Summary

- `StampedLock` 是基于能力的三模式锁：写锁、读锁、乐观读；所有状态集中在 64 位 `state` 中，stamp 是版本化凭证。
- `state` 低 7 位读计数、bit 7 写标志 `WBIT`、高位版本号；`ORIGIN = WBIT << 1` 避开失败值 0；`RFULL = 126` 以上读者进入由 `RBITS` 瞬态自旋锁保护的 `readerOverflow`。
- 乐观读通过 `tryOptimisticRead()` 取版本快照，读字段到局部变量，再用 `validate(stamp)`（`U.loadFence()` + `SBITS` 比较）判断期间是否发生过写锁；失败回退悲观读锁。
- 等待队列是 CLH 变体：`Node`/`WriterNode`/`ReaderNode`，读者通过 `cowaiters` 挂在 tail ReaderNode 下形成读者组，由 leader `signalCowaiters` 批量唤醒。
- 获取路径：`writeLock`/`readLock` 先无锁 CAS 快路径，失败进入 `acquireWrite`/`acquireRead`；`acquireWrite` 处理前驱取消、入队、自适应自旋和 park；`acquireRead` 额外处理 cowaiting 和读者组取消。
- 释放路径：`unlockWrite` 推进版本、清除 `WBIT`、`signalNext`；`unlockRead` CAS 减读计数，最后一个读者减少时唤醒后继；`unlock(stamp)` 按 `WBIT` 分流。
- 转换方法 `tryConvertToWriteLock`/`tryConvertToReadLock`/`tryConvertToOptimisticRead` 提供原子模式转换；读锁升级只有在唯一读者时成功。
- 中断/超时通过取消节点 `cancelAcquire`/`cancelCowaiter` 处理；OOME 下回退 `spinLockOnOOME` 自旋兜底；JDK 25 的 park 路径不会因为中断标记导致无限自旋。
- `StampedLock` 不可重入、不支持 `Condition`、反序列化重置状态；`as*Lock()` 只是失去 stamp 的适配视图；它适合组件内部读多写少场景，不是通用锁的替代品。

## Links

- [Concurrency](/docs/CS/Java/JDK/Concurrency/Concurrency.md)
- [AQS](/docs/CS/Java/JDK/Concurrency/AQS.md)
- [Lock](/docs/CS/Java/JDK/Concurrency/Lock.md)
- [ReentrantLock](/docs/CS/Java/JDK/Concurrency/ReentrantLock.md)
- [ReadWriteLock](/docs/CS/Java/JDK/Concurrency/ReadWriteLock.md)
- [JMM](/docs/CS/Java/JDK/Concurrency/JMM.md)
- [Unsafe](/docs/CS/Java/JDK/Basic/unsafe.md)

## References

1. [StampedLock JDK 25 Javadoc](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/locks/StampedLock.html)
2. [OpenJDK jdk25u: StampedLock.java (jdk-25.0.5-ga)](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/java.base/share/classes/java/util/concurrent/locks/StampedLock.java)
3. [JLS SE 25 §17.4: Memory Model](https://docs.oracle.com/javase/specs/jls/se25/html/jls-17.html#jls-17.4)
4. [JEP 155: Concurrency Updates (StampedLock)](https://openjdk.org/jeps/155)
5. [Doug Lea: The java.util.concurrent Synchronizer Framework](https://gee.cs.oswego.edu/dl/papers/aqs.pdf)