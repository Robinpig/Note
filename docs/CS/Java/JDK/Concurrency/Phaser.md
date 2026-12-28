## Introduction

`Phaser` 是 JDK 7 引入的可复用**分阶段屏障**（phaser），可以把它理解成“把 `CyclicBarrier` 的可重复等待、`CountDownLatch` 的一次性门闩，以及一组可以动态增减的参与方”合到同一个同步器里。它与两者的关键差别不只是 API 更多，而是控制粒度更细：

- **注册可动态变化**：任务可以随时 `register` / `bulkRegister`，也可以在到达时 `arriveAndDeregister` 永久退出；`parties` 不再要求构造时写死。
- **到达与等待解耦**：`arrive` 只记录“我到了”，立刻返回到达阶段号；之后可以稍后调用 `awaitAdvance(phase)` 等待这一阶段推进。`arriveAndAwaitAdvance()` 只是二者的合并快捷方式。
- **阶段可无限复用**：阶段号从 0 开始，每次所有参与方到齐加 1，到 `Integer.MAX_VALUE` 后回绕到 0；`onAdvance(phase, registeredParties)` 每个阶段只由最后到达者调用一次，可做屏障动作，也可决定是否终止。
- **可以分层（tiering）**：把参与者分组挂到子 `Phaser`，子 `Phaser` 再挂到父 `Phaser`；父 phaser 看到的每个子 phaser 只算 **1 个参与方**，从而把一个大竞争面拆成多级小竞争面。
- **实现独立于 AQS**：它不用 `AbstractQueuedSynchronizer`，而是把全部计数、阶段与终止位压进一个 `volatile long state`，通过 `VarHandle STATE` 做 CAS，等待线程挂在根 phaser 共享的两个 Treiber 栈 `evenQ` / `oddQ` 上，等待节点 `QNode` 实现 `ForkJoinPool.ManagedBlocker`。

本篇以 `jdk-25.0.5-ga` 为基线：实现全部在 `src/java.base/share/classes/java/util/concurrent/Phaser.java`，只依赖同包的 `ForkJoinPool.managedBlock`、`LockSupport.park` / `unpark`、`AtomicReference` 与 `VarHandle`。引文只标类名与方法名，不引行号。

| 对比项 | `CountDownLatch` | `CyclicBarrier` | `Phaser` |
| :-- | :-- | :-- | :-- |
| 参与方数量 | 构造时固定 | 构造时固定 | 可随时注册/注销 |
| 复用 | 一次性，计数到 0 不能重置 | 自动开始下一代 | 阶段号持续递增，自动进入下一阶段 |
| 到达与等待 | `countDown` 与 `await` 分开 | `await` 合并到达和等待 | `arrive` / `awaitAdvance` 可分开，也有合并方法 |
| 屏障动作 | 无 | 构造时传入 `Runnable`，每轮执行 | 重写 `onAdvance(phase, parties)`，每阶段由最后到达者执行 |
| 终止条件 | 计数归零即释放 | 破环（`BrokenBarrierException`）后不可复用，reset 可恢复 | `onAdvance` 返回 `true` 或 `forceTermination()`；一旦已终止，后续同步方法立即返回负数 |
| 分层降竞争 | 不支持 | 不支持 | 支持父子 phaser 树 |
| 底层结构 | AQS `state` + 同步队列 | `ReentrantLock` + `Condition` | 打包 `long state` + `VarHandle` + 根共享的 `evenQ` / `oddQ` Treiber 栈 + `QNode` |

## Data Model: One Long, Two Queues, One Tree

`Phaser` 的字段非常少，但每个字段都承担了实现上的取舍：

```java
private volatile long state;
private static final int  MAX_PARTIES     = 0xffff;
private static final int  MAX_PHASE       = Integer.MAX_VALUE;
private static final int  PARTIES_SHIFT   = 16;
private static final int  PHASE_SHIFT     = 32;
private static final int  UNARRIVED_MASK  = 0xffff;      // to mask ints
private static final long PARTIES_MASK    = 0xffff0000L; // to mask longs
private static final long COUNTS_MASK     = 0xffffffffL;
private static final long TERMINATION_BIT = 1L << 63;
```

### State Packing: Four Fields in One Long

`state` 的 64 位被切成四段，所有高频路径只靠一次 CAS 就能原子地同时修改参与方数、未到达数、阶段号和终止位：

| 位范围 | 字段 | 说明 |
| :-- | :-- | :-- |
| bit 63 | `terminated` | 为 1 表示已终止；因为最高位是符号位，读取成 `int` 后阶段号变负 |
| bit 32–62 | `phase` | 当前阶段号，有效范围 0..`Integer.MAX_VALUE`（31 位），推进时 `(phase + 1) & MAX_PHASE` 回绕 |
| bit 16–31 | `parties` | 已注册参与方数量，最大 `0xffff`（65535） |
| bit 0–15 | `unarrived` | 当前阶段尚未到达的参与方数量 |

四个解包方法都极短，而且大多会被调用方手工内联：

```java
private static int unarrivedOf(long s) {
    int counts = (int)s;
    return (counts == EMPTY) ? 0 : (counts & UNARRIVED_MASK);
}
private static int partiesOf(long s) {
    return (int)s >>> PARTIES_SHIFT;
}
private static int phaseOf(long s) {
    return (int)(s >>> PHASE_SHIFT);
}
private static int arrivedOf(long s) {
    int counts = (int)s;
    return (counts == EMPTY) ? 0 :
        (counts >>> PARTIES_SHIFT) - (counts & UNARRIVED_MASK);
}
```

这里最需要记住的是特殊编码 `EMPTY = 1`：低 32 位为 `0x00000001` 时，表示“**没有注册任何参与方**”。正常情况下 `parties == 0` 时 `unarrived` 也应为 0，但 `parties == 0 && unarrived == 1` 这个组合被保留为哨兵，用来区分：

- **真正的空 phaser**（`EMPTY`）：`getRegisteredParties() == 0`，`arrive()` 会抛 `IllegalStateException`；
- **阶段推进中的瞬态**（`parties > 0 && unarrived == 0`）：最后一位参与方已经到达，但 `onAdvance` / 阶段写回尚未完成。此时再 `register` 必须等这次推进完成，不能直接把新参与方加进一个已经到齐的旧阶段。

阶段号到达 `Integer.MAX_VALUE` 后下一次推进变成 0；这与终止位没有冲突，因为终止位在 bit 63，不占用阶段号的 31 位。`getPhase()` 直接读 `root.state` 的高 32 位并强转成 `int`，所以终止后得到一个负数；官方的恢复公式是 `getPhase() + Integer.MIN_VALUE`，它还原的是写在低 31 位中的那个阶段号：

- 通过 `forceTermination()` 终止时，阶段号位不变，恢复出来就是终止前的当前阶段；
- 通过 `onAdvance` 返回 `true` 推进式终止时，同一次 CAS 里已经写入了 `nextPhase`，恢复出来是这次推进后的阶段号。

### Phaser Tree and Shared Queues

`Phaser` 除了 `state` 还有三个引用：`parent`、`root` 以及两个等待栈头 `evenQ` / `oddQ`：

```java
private final Phaser parent;
private final Phaser root;
private final AtomicReference<QNode> evenQ;
private final AtomicReference<QNode> oddQ;
```

构造方法是理解分层结构的最佳入口：

```java
public Phaser() {
    this(null, 0);
}
public Phaser(int parties) {
    this(null, parties);
}
public Phaser(Phaser parent) {
    this(parent, 0);
}
public Phaser(Phaser parent, int parties) {
    if (parties >>> PARTIES_SHIFT != 0)
        throw new IllegalArgumentException("Illegal number of parties");
    int phase = 0;
    this.parent = parent;
    if (parent != null) {
        final Phaser root = parent.root;
        this.root = root;
        this.evenQ = root.evenQ;
        this.oddQ = root.oddQ;
        if (parties != 0)
            phase = parent.doRegister(1);
    }
    else {
        this.root = this;
        this.evenQ = new AtomicReference<QNode>();
        this.oddQ = new AtomicReference<QNode>();
    }
    this.state = (parties == 0) ? (long)EMPTY :
        ((long)phase << PHASE_SHIFT) |
        ((long)parties << PARTIES_SHIFT) |
        ((long)parties);
}
```

这里有几处容易读漏的细节：

1. `parties >>> PARTIES_SHIFT != 0` 同时挡掉两类非法值：负数右移后是很大的正数，也会非零；大于 `65535` 的值右移 16 位同样非零。所以合法范围是 `0..65535`。
2. 非根 phaser 的 `root` 和 `evenQ` / `oddQ` **直接指向根对象**，所有层的等待线程最终都挂在同一对 Treiber 栈上；`root` 用于读全局阶段号，也集中了终止位。
3. 带父节点且 `parties != 0` 时，构造过程中会调用 `parent.doRegister(1)`：**子 phaser 在父 phaser 的账本里只算 1 个参与方**，而不是把子 phaser 的 `parties` 个参与者全部登记到父上。父阶段推进只要求每个活跃子 phaser 报一次“我这一层全到了”。这正是树形结构能把根上的竞争从 N 个参与者降到“若干子 phaser + 直接参与者”的原因。
4. 带父节点但 `parties == 0` 时不会登记到父，状态直接是 `EMPTY`；之后第一次 `register` 才会走首次子注册逻辑把子 phaser 挂到父上。
5. 子 phaser 的 `state` 里保存自己的 `parties` 和 `unarrived`，但阶段号允许**落后于根**，访问时通过 `reconcileState()` 追平；所有等待者却只认根 phaser 的当前阶段，因为 `QNode.isReleasable()` 调用的是 `phaser.getPhase()`，最终读的是 `root.state`。

### Registration: doRegister

`register()` / `bulkRegister(int)` 最终都落到 `doRegister(int)`，它要同时处理根和无父节点、根和有父节点、子 phaser 首次挂到父上、以及“最后一个人刚到达但阶段还没写完”的并发窗口：

```java
private int doRegister(int registrations) {
    // adjustment to state
    long adjust = ((long)registrations << PARTIES_SHIFT) | registrations;
    final Phaser parent = this.parent;
    int phase;
    for (;;) {
        long s = (parent == null) ? state : reconcileState();
        int counts = (int)s;
        int parties = counts >>> PARTIES_SHIFT;
        int unarrived = counts & UNARRIVED_MASK;
        if (registrations > MAX_PARTIES - parties)
            throw new IllegalStateException(badRegister(s));
        phase = (int)(s >>> PHASE_SHIFT);
        if (phase < 0)
            break;
        if (counts != EMPTY) {                  // not 1st registration
            if (parent == null || reconcileState() == s) {
                if (unarrived == 0)             // wait out advance
                    root.internalAwaitAdvance(phase, null);
                else if (STATE.compareAndSet(this, s, s + adjust))
                    break;
            }
        }
        else if (parent == null) {              // 1st root registration
            long next = ((long)phase << PHASE_SHIFT) | adjust;
            if (STATE.compareAndSet(this, s, next))
                break;
        }
        else {
            synchronized (this) {               // 1st sub registration
                if (state == s) {               // recheck under lock
                    phase = parent.doRegister(1);
                    if (phase < 0)
                        break;
                    // finish registration whenever parent registration
                    // succeeded, even when racing with termination,
                    // since these are part of the same "transaction".
                    while (!STATE.weakCompareAndSet
                           (this, s,
                            ((long)phase << PHASE_SHIFT) | adjust)) {
                        s = state;
                        phase = (int)(root.state >>> PHASE_SHIFT);
                        // assert (int)s == EMPTY;
                    }
                    break;
                }
            }
        }
    }
    return phase;
}
```

逐条拆开：

- **`adjust` 同时改两个计数**：`registrations << 16` 增加 `parties`，低位 `| registrations` 增加 `unarrived`。一次 CAS 后，新注册的参与方立刻成为当前阶段“尚未到达”的一部分。
- **上限检查在 CAS 前**：`registrations > MAX_PARTIES - parties` 抛 `IllegalStateException`；检查放在循环内是因为并发注册时 `parties` 会变，必须每轮重读。
- **已终止直接返回负数**：`phase < 0` 时 `break`，`state` 不动；调用方看到的返回值是负的阶段号。`bulkRegister(0)` 是特例：直接 `return getPhase()`，不进入 `doRegister`；`bulkRegister` 负数抛 `IllegalArgumentException`。
- **非空 phaser 的普通注册**：根直接 CAS `s + adjust`；子 phaser 在 CAS 前多一次 `reconcileState() == s` 复查，避免拿着落后的本地阶段去注册。
- **`unarrived == 0` 时要等推进完成**：这说明当前阶段已经到齐、最后到达者正在 `onAdvance` 或准备写回下一阶段。通过 `root.internalAwaitAdvance(phase, null)` 等根阶段真正推进后再重试循环；因此 `register()` 并非永远无阻塞，javadoc 也明确它 “may await its completion”。
- **根的首次注册**：`counts == EMPTY` 时直接把 `phase`（通常为 0）与 `adjust` 拼进新状态；不需要先清除 `EMPTY`，因为 `adjust` 会覆盖低 32 位。
- **子的首次注册是一个事务**：进入 `synchronized (this)` 后先确认 `state == s`，再向父 `parent.doRegister(1)` 登记 1 个参与方；父成功返回 `phase` 后，用 `weakCompareAndSet` 把本地状态从 `EMPTY` 改成包含父阶段号与注册计数的状态。如果父已经终止（`phase < 0`），直接跳出且本地保持 `EMPTY`；如果本地 CAS 失败，则重读 `state` 与 `root.state` 的 phase 重试。注释特别说明：父注册一旦成功，即使与终止竞争也要继续把本地事务收尾。

### Reconciliation: Lazy Phase Propagation

子 phaser 的阶段号不会在父推进时被逐个唤醒更新，而是等下一次被访问时由 `reconcileState()` 追上根：

```java
private long reconcileState() {
    final Phaser root = this.root;
    long s = state;
    if (root != this) {
        int phase, p;
        // CAS to root phase with current parties, tripping unarrived
        while ((phase = (int)(root.state >>> PHASE_SHIFT)) !=
               (int)(s >>> PHASE_SHIFT) &&
               !STATE.weakCompareAndSet
               (this, s,
                s = (((long)phase << PHASE_SHIFT) |
                     ((phase < 0) ? (s & COUNTS_MASK) :
                      (((p = (int)s >>> PARTIES_SHIFT) == 0) ? EMPTY :
                       ((s & PARTIES_MASK) | p))))))
            s = state;
    }
    return s;
}
```

这段代码的结构值得逐层读：

1. 根 phaser 的 `reconcileState()` 直接返回 `state`，没有任何开销。
2. 只有 `root.state` 的阶段号和本地 `state` 的阶段号不一致时才尝试 CAS；如果一致，循环条件马上退出。
3. 新状态的构造分三种情况：
   - **根已经终止**（`phase < 0`）：把新阶段号写入高位，低 32 位保持原来的 `s & COUNTS_MASK`（`parties` 和 `unarrived` 原样保留）；
   - **未终止且本地 `parties == 0`**：新状态为 `EMPTY`，即“本阶段无参与方”；
   - **未终止且本地有参与方**：保留 `PARTIES_MASK` 中的 `parties`，把 `unarrived` 重置为 `parties`。这表示当前子 phaser 的参与方在新阶段里**还没有任何人到达**——子阶段号和计数就这样“懒追平”到根阶段。
4. `weakCompareAndSet` 失败时把 `s` 抛回读取 `state` 重试；参数求值时先计算新状态并赋给局部变量 `s`，因此 CAS 失败会执行循环体 `s = state` 重新读取真实状态，再进入下一轮判断，不会拿旧值调用 CAS。
5. 懒追平之所以可行，是因为当子 phaser 还有参与方时，它每个阶段必须等自己的最后一位参与方到达并向父报一次 arrival，根阶段不可能在它前面无限推进；没有参与方的空子 phaser 不参与同步，追平只影响它自己的本地阶段显示。

<div style="text-align: center;">

![Phaser 的状态编码、分层结构与注册路径](./img/phaser-state-tree-sketch.svg)

<p style="text-align: center;">图 1. Phaser 的数据模型：一个 64 位 state 打包阶段号、参与方、未到达数与终止位，EMPTY 作为空哨兵；子 phaser 共享根的 evenQ / oddQ 等待栈，首次子注册通过 synchronized 与 parent.doRegister(1) 组成事务；doRegister 的四条路径最终都落回 CAS 或终止返回</p>

</div>

## Arrival and Phase Advance

到达路径的核心约定是：**最后一位到达者负责所有收尾工作**——执行 `onAdvance`、写回下一阶段号、决定是否终止、释放等待者。其他到达者只负责把自己的“未到达计数”减掉，然后返回它们所到达的那个阶段号。

### doArrive: Last Arriver Owns the Transition

`arrive()` 调 `doArrive(ONE_ARRIVAL)`，`arriveAndDeregister()` 调 `doArrive(ONE_DEREGISTER)`，两个常量分别是：

```java
private static final int  ONE_ARRIVAL     = 1;
private static final int  ONE_PARTY       = 1 << PARTIES_SHIFT;
private static final int  ONE_DEREGISTER  = ONE_ARRIVAL|ONE_PARTY;
private static final int  EMPTY           = 1;
```

完整实现如下：

```java
private int doArrive(int adjust) {
    final Phaser root = this.root;
    for (;;) {
        long s = (root == this) ? state : reconcileState();
        int phase = (int)(s >>> PHASE_SHIFT);
        if (phase < 0)
            return phase;
        int counts = (int)s;
        int unarrived = (counts == EMPTY) ? 0 : (counts & UNARRIVED_MASK);
        if (unarrived <= 0)
            throw new IllegalStateException(badArrive(s));
        if (STATE.compareAndSet(this, s, s-=adjust)) {
            if (unarrived == 1) {
                long n = s & PARTIES_MASK;  // base of next state
                int nextUnarrived = (int)n >>> PARTIES_SHIFT;
                if (root == this) {
                    if (onAdvance(phase, nextUnarrived))
                        n |= TERMINATION_BIT;
                    else if (nextUnarrived == 0)
                        n |= EMPTY;
                    else
                        n |= nextUnarrived;
                    int nextPhase = (phase + 1) & MAX_PHASE;
                    n |= (long)nextPhase << PHASE_SHIFT;
                    STATE.compareAndSet(this, s, n);
                    releaseWaiters(phase);
                }
                else if (nextUnarrived == 0) { // propagate deregistration
                    phase = parent.doArrive(ONE_DEREGISTER);
                    STATE.compareAndSet(this, s, s | EMPTY);
                }
                else
                    phase = parent.doArrive(ONE_ARRIVAL);
            }
            return phase;
        }
    }
}
```

按执行顺序拆解：

1. **先 reconcile 再检查终止**：子 phaser 先把自己的阶段追平到根；`phase < 0` 说明整棵树已终止，直接返回这个负的阶段号。
2. **到达前必须有未到达计数**：`counts == EMPTY` 被当作 0，`unarrived <= 0` 时抛 `IllegalStateException("Attempted arrival of unregistered party...")`。这既挡住“没注册却 arrive”，也挡住“对当前阶段已经全部到齐的 phaser 再次 arrive”。注意 `arrive` 出错并不一定在第一次误用时立刻暴露，javadoc 允许把异常推迟到后续某个操作。
3. **先 CAS 扣减计数**：`s -= adjust` 对 `arrive` 只减低 16 位，对 `arriveAndDeregister` 同时减 `parties` 与 `unarrived`。如果 `unarrived != 1`，说明自己不是最后一个，方法直接返回 `phase`，**不触碰阶段号，也不调 `onAdvance`**。
4. **最后到达者构造下一状态**：此时 `s` 是扣减后的状态。`n = s & PARTIES_MASK` 取出更新后的 `parties` 位的值；`nextUnarrived = (int)n >>> PARTIES_SHIFT` 得到的就是本阶段结束后的注册参与方数：
   - `arrive()` 没有减 `parties`，所以 `nextUnarrived == parties`，即“所有人仍留在下一阶段”；
   - `arriveAndDeregister()` 把 `parties` 也减了 1，所以 `nextUnarrived == parties - 1`，即“主动退出的这个人不再进入下一阶段”。
5. **根 phaser 的分支**：
   - 调用 `onAdvance(phase, nextUnarrived)`。返回 `true` 就给 `n` 打上 `TERMINATION_BIT`；
   - 否则如果 `nextUnarrived == 0`，写入 `EMPTY`；
   - 否则把 `nextUnarrived` 写回低 16 位；
   - 计算下一阶段 `(phase + 1) & MAX_PHASE` 并写进高 31 位；
   - 用 CAS 把 `s` 换成 `n`，然后 `releaseWaiters(phase)` 唤醒等待旧阶段结束的线程。即使 `onAdvance` 返回 `true` 使这次推进顺带终止，方法结尾仍返回本次到达的旧 `phase`（正数）。
   - 这里的最终 CAS 可能失败：最典型的是并发的 `forceTermination()` 已经给根状态打上了终止位。`doArrive` 不重试，仍然调用 `releaseWaiters(phase)` 并返回本次到达的旧 `phase`；所以“`arrive` 与 `forceTermination` 恰好相撞”时，调用方可能看到正的到达阶段号，但 phaser 已经终止。
6. **子 phaser 的分支**：子 phaser 自己不写下一阶段号，而是把这次到达向上传播：
   - 如果这次 `arriveAndDeregister` 使子 phaser 注册数变成 0（`nextUnarrived == 0`），就调用 `parent.doArrive(ONE_DEREGISTER)`，同时把子 phaser 自己的本地状态设为 `s | EMPTY`（保留阶段位，低位改成空哨兵）。这样父 phaser 也把这个子 phaser 从账本里注销；
   - 否则调用 `parent.doArrive(ONE_ARRIVAL)`，父 phaser 只减一个未到达计数，子 phaser 作为父账本里的一个参与方仍然保留。
   - 注意 `phase = parent.doArrive(...)` 覆盖了局部变量 `phase`：方法返回的是**父 phaser 视角的到达阶段号**（或终止后的负数），而子 phaser 自己的 `state` 阶段位仍是旧的，等下一次 `reconcileState()` 追平。

这也解释了一个常见疑问：为什么子 phaser 的参与方多次到达，父 phaser 却只在“子 phaser 的最后一位参与方到达”时看到一次 arrival？因为子 phaser 把所有本地参与方合并成一个父级参与方，只有本层 `unarrived == 1` 的最后一位到达者才负责向父报告。

### arriveAndAwaitAdvance: One-Pass Specialization

`arriveAndAwaitAdvance()` 的效果等价于 `awaitAdvance(arrive())`，但源码把它写成一个合并循环，少一次读取、少一次方法调用，也让“最后到达者不等就推进”更直接：

```java
public int arriveAndAwaitAdvance() {
    // Specialization of doArrive+awaitAdvance eliminating some reads/paths
    final Phaser root = this.root;
    for (;;) {
        long s = (root == this) ? state : reconcileState();
        int phase = (int)(s >>> PHASE_SHIFT);
        if (phase < 0)
            return phase;
        int counts = (int)s;
        int unarrived = (counts == EMPTY) ? 0 : (counts & UNARRIVED_MASK);
        if (unarrived <= 0)
            throw new IllegalStateException(badArrive(s));
        if (STATE.compareAndSet(this, s, s -= ONE_ARRIVAL)) {
            if (unarrived > 1)
                return root.internalAwaitAdvance(phase, null);
            if (root != this)
                return parent.arriveAndAwaitAdvance();
            long n = s & PARTIES_MASK;  // base of next state
            int nextUnarrived = (int)n >>> PARTIES_SHIFT;
            if (onAdvance(phase, nextUnarrived))
                n |= TERMINATION_BIT;
            else if (nextUnarrived == 0)
                n |= EMPTY;
            else
                n |= nextUnarrived;
            int nextPhase = (phase + 1) & MAX_PHASE;
            n |= (long)nextPhase << PHASE_SHIFT;
            if (!STATE.compareAndSet(this, s, n))
                return (int)(state >>> PHASE_SHIFT); // terminated
            releaseWaiters(phase);
            return nextPhase;
        }
    }
}
```

几个关键分支：

- **不是最后到达者**（`unarrived > 1`）：CAS 扣减后直接调用 `root.internalAwaitAdvance(phase, null)`。等待节点会挂在**根 phaser 的等待栈**上，而不是当前子 phaser 的某个本地队列——所有层共享 `evenQ` / `oddQ`。
- **子 phaser 的最后到达者**：本地已经扣减了 `unarrived`，但子 phaser 不负责写下一阶段，于是直接递归调用 `parent.arriveAndAwaitAdvance()`，由父层继续合并、必要时向更上层传播；最后由根 phaser 推进阶段。子 phaser 的本地阶段仍由后续 `reconcileState()` 追平。
- **根 phaser 的最后到达者**：就地调用 `onAdvance`、构造下一状态、CAS 写回，成功后 `releaseWaiters(phase)` 并返回 `nextPhase`；即使 `onAdvance` 返回 `true` 让本次推进同时终止，调用者拿到的仍是这个正的 `nextPhase`，终止状态体现在 `state` 的最高位与随后调用者/等待者看到的负数上。如果最终 CAS 失败，按源码注释只可能是已终止，于是返回 `(int)(state >>> PHASE_SHIFT)`——一个负数。
- **返回值不要和 `arrive()` 混淆**：`arrive()` 返回的是本次到达所应用的**旧阶段号**；`arriveAndAwaitAdvance()` 在正常推进后返回的是**下一阶段号**。两者在“进入时已终止”的情况下才返回负数；如果是**本次调用触发 `onAdvance` 返回 `true`**，调用者仍会拿到本次的正常返回值（旧阶段号或 `nextPhase`），只是推进 CAS 已同时置上终止位，随后 `isTerminated()` 为 true。被唤醒的等待线程则会看到负阶段号。写循环时不能只看 `arriveAndAwaitAdvance()` 返回值的符号判断终止，而应检查 `isTerminated()`；也不要把 `arrive()` 的返回值直接当作“可以进入下一阶段”的信号，否则会少等一轮。

### onAdvance Contract and Failure Mode

`onAdvance` 是 `Phaser` 唯一留给子类改写的钩子：

```java
protected boolean onAdvance(int phase, int registeredParties) {
    return registeredParties == 0;
}
```

它的调用时机与约束在源码里写得很明确：

- **只会由根 phaser 调用**：源码注释写明 “If this phaser is a member of a tiered set of phasers, then `onAdvance` is invoked only for its root phaser on each advance.” 如果在一棵 phaser 树里给子 phaser 子类化并重写 `onAdvance`，子 phaser 的版本不会被调用；要定制阶段动作，必须重写根 phaser 所在的那个对象。
- **由最后到达者的线程同步执行**：此时其他等待者都在休眠（“when all other waiting parties are dormant”），但最后到达者还没释放他们。屏障动作因此应该短小，不能阻塞太久，也不要在里面调用同一个 phaser 的到达、注册或等待方法——javadoc 说明这类调用的效果是未定义的。
- **两个参数**：`phase` 是进入本方法时的当前阶段号；`registeredParties` 是**过渡完成后的注册参与方数**。对 `arrive` 而言就是原 `parties`；对 `arriveAndDeregister` 而言是已减 1 后的 `parties - 1`。默认实现 `registeredParties == 0` 意味着“最后一个人注销时终止”，所以默认 phaser 在最后一位参与方 `arriveAndDeregister` 后会把阶段推进一次并进入终止状态；若有后续注册需求，要么保留至少一位常驻参与方，要么重写 `onAdvance` 恒返回 `false`。
- **返回 `true` 触发终止**：终止位和下一阶段号在同一个 CAS 里写入；后续再进入的 `arrive` / `awaitAdvance` / `arriveAndAwaitAdvance` 返回负数（`awaitAdvanceInterruptibly` 若传入负的 `phase` 也会原样返回那个负数）。注意触发本次终止的最后到达者本身仍返回本次到达/推进的阶段号（正数），不要只看返回值判断终止。
- **抛异常会让 phaser 卡住**：javadoc 明确“Any (unchecked) Exception or Error thrown by an invocation of this method is propagated to the party attempting to advance this phaser, in which case no advance occurs.” 关键在于：调用 `onAdvance` 之前，最后到达者已经把 `unarrived` CAS 成了 0；异常发生后阶段号没有写回，状态停在 `parties > 0, unarrived == 0` 的“推进中”瞬态。之后其他线程再 `arrive` 会因 `unarrived <= 0` 抛 `IllegalStateException`，再 `register` 会卡在 `unarrived == 0` 等待阶段推进。能做的补救只有捕获异常后调用 `forceTermination()` 让整棵树终止，或者把 `onAdvance` 写成不抛异常的形态。
- **无锁约束**：`onAdvance` 在 CAS 推进之前运行，内部可以读共享状态，但这些状态的一致性保证依赖于调用者；不要在 `onAdvance` 中假设当前 phaser 已经进入下一阶段。

### Phase Wrap and Phase Comparison

阶段号是 31 位非负整数，每次推进 `(phase + 1) & Integer.MAX_VALUE`。当阶段号达到 `Integer.MAX_VALUE` 后，下一次推进回到 0，这是一个环而不是单向递增。因此：

- 等待某个“未来阶段”时，用 `p < target` 作为循环条件只在确定阶段号不会回绕时成立；通用写法应该是比较 `p != target` 并单独记录经过的轮数，或者直接用 `isTerminated()` 判断终止。
- `awaitAdvance(phase)` 的语义是“当前阶段等于 `phase` 就等，否则立刻返回当前阶段号”，它并不理解“更晚”或“更早”。如果传入一个已经被绕过的旧阶段号，恰好当前阶段号又等于它，就会意外再次等待一整个周期。
- 终止后所有阶段号都是负数，判断终止应该用 `isTerminated()` 或检查返回值 `< 0`，不要拿负数去和正常阶段号做大小比较。

<div style="text-align: center;">

![Phaser 的到达、推进与分层传播流程](./img/phaser-arrival-flow-sketch.svg)

<p style="text-align: center;">图 2. Phaser 的到达与推进路径：doArrive 先 CAS 扣减 unarrived，只有最后到达者（unarrived == 1）负责 onAdvance、写入下一阶段或 EMPTY/TERMINATION_BIT；子 phaser 不直接推进本地阶段，而是把 ONE_ARRIVAL / ONE_DEREGISTER 传给父，本地阶段由 reconcileState 懒追平；arriveAndAwaitAdvance 把扣减、等待与推进合并成一条路径</p>

</div>

## Waiting Mechanics

`Phaser` 的等待路径完全围绕两个共享的 Treiber 栈和 `QNode` 展开。等待者不睡眠在 AQS 的 `Condition` 队列里，也不维护每个 phaser 自己的队列，而是把所有层的等待节点压到根 phaser 的 `evenQ` / `oddQ` 上；阶段推进时由推进线程统一弹出并 `unpark`。

### Queue Design: evenQ and oddQ

字段声明里的注释直接说明了双栈的动机：

```java
/**
 * Heads of Treiber stacks for waiting threads. To eliminate
 * contention when releasing some threads while adding others, we
 * use two of them, alternating across even and odd phases.
 * Subphasers share queues with root to speed up releases.
 */
private final AtomicReference<QNode> evenQ;
private final AtomicReference<QNode> oddQ;
```

选择哪一个队列只看阶段号的奇偶：

```java
AtomicReference<QNode> head = (phase & 1) == 0 ? evenQ : oddQ;
```

为什么要两个而不是一个？一次阶段推进时，推进线程要依次弹出等待旧阶段的节点（`releaseWaiters(phase)`）；与此同时，已经看到新阶段或即将等待新阶段的线程会往队列里压入节点。如果只有一个栈，`pop` 与 `push` 都会争用同一个栈头的 CAS；交替奇偶栈后：

- 等待阶段 P 的节点全部压入 parity(P) 对应的栈；
- 推进到 P+1 时，旧栈属于 parity(P)，新阶段的等待者进入 parity(P+1)，两个方向基本不碰同一个 `AtomicReference`；
- 即使有超时/中断取消的节点滞留在旧栈里，也不会混入新阶段栈的头部。

释放队列的实现是 `releaseWaiters`：

```java
private void releaseWaiters(int phase) {
    QNode q;   // first element of queue
    Thread t;  // its thread
    AtomicReference<QNode> head = (phase & 1) == 0 ? evenQ : oddQ;
    while ((q = head.get()) != null &&
           q.phase != (int)(root.state >>> PHASE_SHIFT)) {
        if (head.compareAndSet(q, q.next) &&
            (t = q.thread) != null) {
            q.thread = null;
            LockSupport.unpark(t);
        }
    }
}
```

注意循环条件：`head` 只有在“栈顶节点的 `q.phase` 已经不等于根 phaser 当前阶段”时才会弹出。正常情况下根阶段已经推进到新值，旧栈里所有节点的 `q.phase` 都是旧值，于是整条旧栈会被逐个弹出；如果某个节点的 `phase` 恰好等于当前根阶段，说明它属于当前这一届等待，必须留下。弹出 CAS 成功后先把 `q.thread` 置 `null` 再 `unpark`，这样即使等待线程还没被调度，后续的 `isReleasable()` 也会因为 `thread == null` 直接返回可释放，不会重复处理。

超时或中断取消的节点不会立刻从栈中间摘除，因此需要另一个清理入口 `abortWait`：

```java
private int abortWait(int phase) {
    AtomicReference<QNode> head = (phase & 1) == 0 ? evenQ : oddQ;
    for (;;) {
        Thread t;
        QNode q = head.get();
        int p = (int)(root.state >>> PHASE_SHIFT);
        if (q == null || ((t = q.thread) != null && q.phase == p))
            return p;
        if (head.compareAndSet(q, q.next) && t != null) {
            q.thread = null;
            LockSupport.unpark(t);
        }
    }
}
```

`abortWait` 只在有等待者因中断或超时提前返回时调用：当它发现栈顶节点已经取消（`q.thread == null`）或属于过期阶段（`q.phase != p`），会循环把栈顶清掉；若 `t != null` 说明这个节点理论上仍在等，顺手 `unpark` 让对应线程醒来重查。因为只在栈顶清理，被压在其他节点下面的取消节点会继续留在栈里，等它逐步升到栈顶或阶段推进时由 `releaseWaiters` 统一清掉——这是以“减少 CAS 竞争和复杂度”换来的延迟内存回收。

### QNode: ManagedBlocker with Interrupt and Timeout State

等待节点是一个很轻量的内部类：

```java
static final class QNode implements ForkJoinPool.ManagedBlocker {
    final Phaser phaser;
    final int phase;
    final boolean interruptible;
    final boolean timed;
    boolean wasInterrupted;
    long nanos;
    final long deadline;
    volatile Thread thread; // nulled to cancel wait
    QNode next;
    QNode(Phaser phaser, int phase, boolean interruptible,
          boolean timed, long nanos) {
        this.phaser = phaser;
        this.phase = phase;
        this.interruptible = interruptible;
        this.nanos = nanos;
        this.timed = timed;
        this.deadline = timed ? System.nanoTime() + nanos : 0L;
        thread = Thread.currentThread();
    }
    public boolean isReleasable() {
        if (thread == null)
            return true;
        if (phaser.getPhase() != phase) {
            thread = null;
            return true;
        }
        if (Thread.interrupted())
            wasInterrupted = true;
        if (wasInterrupted && interruptible) {
            thread = null;
            return true;
        }
        if (timed &&
            (nanos <= 0L || (nanos = deadline - System.nanoTime()) <= 0L)) {
            thread = null;
            return true;
        }
        return false;
    }
    public boolean block() {
        while (!isReleasable()) {
            if (timed)
                LockSupport.parkNanos(this, nanos);
            else
                LockSupport.park(this);
        }
        return true;
    }
}
```

`QNode` 的字段和判断顺序承载了大量等待语义：

- **`phaser` 可以指向子 phaser，也可以是根**：`isReleasable()` 不读 `phaser.state`，而是调用 `phaser.getPhase()`，后者始终读 `root.state` 的阶段位。所以即使节点是为子 phaser 创建的，根阶段一推进，条件立即满足。
- **`thread` 同时充当“身份”和“取消标记”**：构造时记录当前线程；`isReleasable()` 中任何“已经可释放”的路径都会把 `thread` 置 `null`；`releaseWaiters` 弹出节点时也先置 `null` 再 `unpark`；`internalAwaitAdvance` 清理阶段还会把仍在栈上的取消节点 `thread` 置 `null`，避免后续 `releaseWaiters` 做无谓的 `unpark`。
- **检查顺序决定竞争优先级**：`isReleasable()` 先看 `thread == null`，再看根阶段是否已经变化，然后才检查中断和超时。也就是说，若阶段推进与中断/超时同时发生，只要先观察到阶段变化，就按“阶段推进成功”返回；`awaitAdvanceInterruptibly` 随后看到 `p != phase`，就不会抛 `InterruptedException` 或 `TimeoutException`。
- **中断检查会清除线程中断位**：`Thread.interrupted()` 在读取的同时清除当前线程的中断状态，并设置 `wasInterrupted`。非中断等待（`interruptible == false`）不会因此释放节点，`internalAwaitAdvance` 结束时会替它恢复中断位；可中断等待（`interruptible == true`）则把 `thread` 置 `null` 返回，由调用方抛出 `InterruptedException`，中断位保持清除——这是 `InterruptedException` 方法的标准约定。
- **超时用绝对 deadline**：构造时算一次 `deadline = System.nanoTime() + nanos`；每次 `isReleasable()` 用 `nanos = deadline - System.nanoTime()` 更新剩余时间，`block()` 再用新的 `nanos` 调 `parkNanos`。这样即使 `parkNanos` 提前返回（虚假唤醒或中断），也不会把已经过去的时间重新算进下一轮等待。
- **`block()` 自己就是循环**：`while (!isReleasable()) park / parkNanos`，直到真正可释放才返回 `true`；`ManagedBlocker` 的调用方还会在外部检查 `isReleasable()`，两层循环保证虚假唤醒不会让等待提前结束。

### internalAwaitAdvance: Spin, Enqueue, Block, Cleanup

所有等待最终进入 `internalAwaitAdvance(int phase, QNode node)`，它只能在根 phaser 上调用：

```java
private int internalAwaitAdvance(int phase, QNode node) {
    // assert root == this;
    releaseWaiters(phase-1);          // ensure old queue clean
    boolean queued = false;           // true when node is enqueued
    int lastUnarrived = 0;            // to increase spins upon change
    int spins = SPINS_PER_ARRIVAL;
    long s;
    int p;
    while ((p = (int)((s = state) >>> PHASE_SHIFT)) == phase) {
        if (node == null) {           // spinning in noninterruptible mode
            int unarrived = (int)s & UNARRIVED_MASK;
            if (unarrived != lastUnarrived &&
                (lastUnarrived = unarrived) < NCPU)
                spins += SPINS_PER_ARRIVAL;
            boolean interrupted = Thread.interrupted();
            if (interrupted || --spins < 0) { // need node to record intr
                node = new QNode(this, phase, false, false, 0L);
                node.wasInterrupted = interrupted;
            }
            else
                Thread.onSpinWait();
        }
        else if (node.isReleasable()) // done or aborted
            break;
        else if (!queued) {           // push onto queue
            AtomicReference<QNode> head = (phase & 1) == 0 ? evenQ : oddQ;
            QNode q = node.next = head.get();
            if ((q == null || q.phase == phase) &&
                (int)(state >>> PHASE_SHIFT) == phase) // avoid stale enq
                queued = head.compareAndSet(q, node);
        }
        else {
            try {
                ForkJoinPool.managedBlock(node);
            } catch (InterruptedException cantHappen) {
                node.wasInterrupted = true;
            }
        }
    }
    if (node != null) {
        if (node.thread != null)
            node.thread = null;       // avoid need for unpark()
        if (node.wasInterrupted && !node.interruptible)
            Thread.currentThread().interrupt();
        if (p == phase && (p = (int)(state >>> PHASE_SHIFT)) == phase)
            return abortWait(phase); // possibly clean up on abort
    }
    releaseWaiters(phase);
    return p;
}
```

可以把一次等待拆成五步：

1. **清上一阶段的残队列**：进入时先 `releaseWaiters(phase - 1)`。由于等待队列按阶段奇偶交替，`phase - 1` 正好对应上一阶段所用的那条栈；如果上一阶段还有超时/中断残留的取消节点，先顺手清掉，避免它们拖延下一轮释放。
2. **短暂自旋**：`SPINS_PER_ARRIVAL` 在只有 1 个 CPU 时为 1，多核时是 256。循环里如果 `node == null`（不可中断等待的初始阶段），先检查低位的 `unarrived`：只要它发生变化且新的 `unarrived < NCPU`，就再“充值”一次 `SPINS_PER_ARRIVAL` 次自旋。源码注释解释得很直白：多核上把所有线程唤醒再全部阻塞通常很慢，所以如果等待期间观察到别的参与方不断到达，就多给一点自旋预算，让线程有机会在用户态直接看到阶段推进，避免立刻睡下后被 `unpark` 叫醒。自旋指令用 `Thread.onSpinWait()`（JDK 9 引入的 CPU 提示）。如果发现线程被中断，或者自旋预算用完，就创建一个不可中断的 `QNode` 记录 `wasInterrupted`，进入真正的排队/阻塞阶段。
3. **可释放检查**：`node != null` 后每轮先看 `node.isReleasable()`；根阶段已推进、线程被中断且可中断、超时到期，或 `thread` 已被释放方置空，都会让等待退出循环。
4. **压栈只压一次**：`!queued` 时取当前阶段奇偶对应的栈头作为 `head`，先写 `node.next = head.get()`，然后只有同时满足“栈头为空或栈头节点的 `phase` 等于当前等待阶段”（避免挂到过期节点后面）以及“此刻 `state` 的阶段仍未变化”（避免阶段已经推进还往旧栈里压）才 CAS 栈头。CAS 失败不会把 `queued` 置 `true`，下一轮会重新读取栈头继续尝试；CAS 成功后 `queued = true`，以后不再重复入栈。
5. **阻塞与清理**：已入栈后调用 `ForkJoinPool.managedBlock(node)`。`managedBlock` 在 `ForkJoinWorkerThread` 中走池的补偿逻辑（`compensatedBlock`，必要时激活备用线程避免工作线程全部阻塞），普通线程则循环调用 `node.block()`。`block()` 内部用 `park` / `parkNanos` 等待，返回后回到主循环继续检查根阶段。`catch (InterruptedException cantHappen)` 捕获的是 `managedBlock` 在池 STOP 等情况下抛出的异常，源码把它记录为 `node.wasInterrupted = true`，而不是继续向外抛。

循环结束后的清理块同样重要：

- 无论正常推进、超时还是中断，只要 `node != null` 且 `node.thread != null`，就把它置 `null`；这是一种“主动取消”标记，避免后面的 `releaseWaiters` 对这个已经不需要唤醒的线程做 `unpark`。
- 如果是不可中断等待且 `wasInterrupted == true`，调用 `Thread.currentThread().interrupt()` 恢复中断位，让调用方知道等待期间发生过中断。
- 如果退出时 `p == phase`（典型是中断或超时放弃等待，而不是阶段真正推进），再读一次 `state` 确认阶段真的还没变；如果确实没变，就调用 `abortWait(phase)` 清理栈顶已取消的节点并返回当前阶段；如果这一瞬间阶段恰好推进了，就继续走正常收尾。
- 最后调用 `releaseWaiters(phase)` 清理/释放旧阶段对应队列，并返回 `p`（新阶段号，或终止后的负数）。

这里 `NCPU` 和 `SPINS_PER_ARRIVAL` 是类级别的常量：

```java
private static final int NCPU = Runtime.getRuntime().availableProcessors();
static final int SPINS_PER_ARRIVAL = (NCPU < 2) ? 1 : 1 << 8;
```

### awaitAdvance Variants and Interrupt Semantics

公开的等待方法可以分成“不可中断”和“可中断/带超时”两组，它们最终都落到 `internalAwaitAdvance`，差别只在传入的 `QNode` 以及返回后的异常判断：

| 方法 | 传入 `internalAwaitAdvance` 的节点 | 中断行为 | 超时行为 | 返回值 |
| :-- | :-- | :-- | :-- | :-- |
| `awaitAdvance(int phase)` | `null`（不可中断） | 不提前返回，等待结束后恢复中断位 | 无 | 新阶段号，或终止后的负数；若进入时当前阶段已不同则立即返回当前阶段号 |
| `awaitAdvanceInterruptibly(int phase)` | `new QNode(this, phase, true, false, 0L)` | 等待中被中断时抛 `InterruptedException`（中断位被 `Thread.interrupted()` 清除）；若进入时阶段已不同则直接返回，不碰中断位 | 无 | 新阶段号或负数 |
| `awaitAdvanceInterruptibly(int phase, long timeout, TimeUnit unit)` | `new QNode(this, phase, true, true, nanos)` | 优先抛 `InterruptedException` | 若阶段仍为 `phase` 抛 `TimeoutException` | 新阶段号或负数 |
| `arriveAndAwaitAdvance()` | 非最后到达者走 `internalAwaitAdvance(phase, null)`；最后到达者直接推进 | 非中断语义，同 `awaitAdvance` | 无 | 正常推进后的下一阶段号（即使本次推进触发终止也返回该 `nextPhase`）；进入时已终止返回负数 |

补充几个容易踩坑的点：

- **传入负数阶段**：三个带 `phase` 的 `awaitAdvance*` 都会在 `if (phase < 0) return phase;` 处原样返回该负数、不再等待；这符合“前一次到达返回负数表示已终止，拿它去等也立即返回负数”的链式用法。注意 `awaitAdvance` 在这句判断之前已经做过 `reconcileState()`，所以即使返回的是参数本身，子 phaser 的本地状态也被顺便追平了；带超时的重载更靠前就执行了 `long nanos = unit.toNanos(timeout);`，因此即使 `phase < 0`，传入 `null` 的 `unit` 仍会先抛 `NullPointerException`，不会直接走到负阶段返回。
- **异常不改变 phaser 状态**：中断或超时只会修改 `QNode` 的 `thread` 字段并让等待线程退出，不会扣减 `unarrived`，也不会推进阶段。如果等待在阶段 P 时超时了，但我的 `arrive` 早已在之前完成，那么其他参与方仍可能已经把阶段推进；如果中途退出需要让别人能继续，通常要调用 `arriveAndDeregister()` 或 `forceTermination()`。javadoc 特别提醒“exceptions encountered while tasks wait interruptibly or with timeout do not change the state of the phaser”，恢复动作要放在异常处理里自己做。
- **超时与阶段推进的竞争**：`QNode.isReleasable()` 先检查 `phaser.getPhase() != phase` 再检查中断和超时，因此若超时到达与阶段推进几乎同时发生，先读到新阶段就返回新阶段号，不抛 `TimeoutException`；先读到中断则优先抛 `InterruptedException`。这是“尽力而为”的竞态语义，调用方应当同时处理“返回了新阶段”和“抛出超时”两种结果。
- **中断状态恢复的差异**：不可中断的 `awaitAdvance` 会把中断位恢复后再返回，调用方看到 `Thread.currentThread().isInterrupted() == true`；可中断方法抛出 `InterruptedException` 时中断位已经被清除，这是 Java 阻塞方法的标准约定。`arriveAndAwaitAdvance` 不声明 `InterruptedException`，走的是不可中断路径，所以中断它不会使它提前返回，只会让中断标志在返回后仍然置位。
- **负返回值**：终止后 `getPhase()` 为负，等待方法返回负阶段号；调用方应该检查 `p < 0` 或 `isTerminated()`，不要把它当普通阶段号继续推进。

### ForkJoinPool and Virtual Threads

`Phaser` 的等待节点实现 `ForkJoinPool.ManagedBlocker`，并且在 `internalAwaitAdvance` 里调用的是 `ForkJoinPool.managedBlock(node)` 而不是直接 `LockSupport.park`。JDK 25 的 `ForkJoinPool.managedBlock` 分两条路径：

```java
public static void managedBlock(ManagedBlocker blocker)
    throws InterruptedException {
    Thread t; ForkJoinPool p;
    if ((t = Thread.currentThread()) instanceof ForkJoinWorkerThread &&
        (p = ((ForkJoinWorkerThread)t).pool) != null)
        p.compensatedBlock(blocker);
    else
        unmanagedBlock(blocker);
}
```

- **ForkJoinWorkerThread**：走 `compensatedBlock`。只要 `blocker.isReleasable()` 为假且池未 STOP，就调用 `tryCompensate` 尝试激活或创建备用线程来顶替当前阻塞的工作线程，然后执行 `blocker.block()`。这样即使一组 ForkJoin 任务都在某个 Phaser 阶段上等待，池里仍可能有工作线程去执行其他任务；但补偿不是无限的，受池的 `maxPoolSize` 等限制，所以 javadoc 的说法仍然是“pool 并行度能容纳同时阻塞的参与方最大数时保证进展”。
- **普通平台线程与虚拟线程**：走 `unmanagedBlock`，循环调用 `blocker.isReleasable()` 与 `blocker.block()`；`QNode.block()` 用 `LockSupport.park` / `parkNanos`。虚拟线程在 `LockSupport.park` 阻塞时可以卸载载体线程，因此 `Phaser` 等待不会像旧式 `synchronized` 阻塞那样卡住载体线程；JDK 25 中 `synchronized` 的 pinning 也已经由 JEP 491 消除，注册路径里唯一的 `synchronized (this)` 只是首次子注册时保护父注册事务的短临界区，不构成等待路径上的长期阻塞。

<div style="text-align: center;">

![Phaser 的双等待栈、QNode 与 internalAwaitAdvance 流程](./img/phaser-wait-queues-sketch.svg)

<p style="text-align: center;">图 3. Phaser 的等待机制：等待节点 QNode 按阶段奇偶压入根 phaser 共享的 evenQ / oddQ；internalAwaitAdvance 依次做旧队列清理、自旋、压栈、managedBlock 阻塞与退出清理；QNode.isReleasable 按 thread、根阶段、中断、超时的顺序判断，releaseWaiters / abortWait 负责弹出并 unpark 等待线程</p>

</div>

## Termination, Monitoring, and LTS

### forceTermination and Terminal State

`forceTermination()` 是除 `onAdvance` 返回 `true` 之外唯一能让整棵 phaser 树立刻终止的入口：

```java
public void forceTermination() {
    // Only need to change root state
    final Phaser root = this.root;
    long s;
    while ((s = root.state) >= 0) {
        if (STATE.compareAndSet(root, s, s | TERMINATION_BIT)) {
            // signal all threads
            releaseWaiters(0); // Waiters on evenQ
            releaseWaiters(1); // Waiters on oddQ
            return;
        }
    }
}
```

要点：

- **只改根状态**：所有子 phaser 的 `root` 指向同一对象，所以一次 CAS 就能让整棵树终止；子 phaser 自己的 `state` 保持原样，下一次 `reconcileState()` 或 `getPhase()` 才能看到终止位。
- **不动计数**：`s | TERMINATION_BIT` 只把最高位置 1，`parties` / `unarrived` 原封不动；所以终止后 `getRegisteredParties()` 仍返回终止时的 `parties` 计数（`forceTermination` 不改它；若默认 `onAdvance` 因最后一人注销而终止，此时计数本来已经变成 0），但 `getArrivedParties()` / `getUnarrivedParties()` 的结果已经没有同步意义（源码 javadoc 直接说 meaningless and arbitrary）。
- **等待者立刻醒来**：`releaseWaiters(0)` 处理偶队列、`releaseWaiters(1)` 处理奇队列；此时 `root.state` 的 phase 是负数，所有等待节点的 `q.phase` 都是非负数，所以两个栈都会被清空并逐个 `unpark`；等待者醒来后看到 `getPhase()` 与自己的 `phase` 不同，返回负值。
- **幂等**：若根已经终止（`root.state < 0`），while 条件不成立直接返回，不重复释放。
- **注册和到达的后续行为**：`doRegister` 读到 `phase < 0` 后直接返回负阶段号且不改状态；`arrive` / `arriveAndAwaitAdvance` / `doArrive` 同样直接返回负阶段号；`bulkRegister(0)` 返回 `getPhase()`（负值）。
- **终止阶段号的恢复**：`isTerminated()` 的实现是 `return root.state < 0L;`；`getPhase()` 是 `(int)(root.state >>> PHASE_SHIFT)`。如果希望还原终止前/终止时的非负阶段号，可按 javadoc 用 `getPhase() + Integer.MIN_VALUE`，但要注意：经由 `onAdvance` 返回 `true` 的终止会把下一阶段号一并写入，而 `forceTermination` 保留原阶段号，所以两种终止方式恢复出来的数字语义略有不同。

### Monitoring: Getters and toString

监控方法看起来简单，但读取路径和是否有副作用值得分清：

```java
public final int getPhase() {
    return (int)(root.state >>> PHASE_SHIFT);
}
public int getRegisteredParties() {
    return partiesOf(state);
}
public int getArrivedParties() {
    return arrivedOf(reconcileState());
}
public int getUnarrivedParties() {
    return unarrivedOf(reconcileState());
}
public Phaser getParent() {
    return parent;
}
public Phaser getRoot() {
    return root;
}
public boolean isTerminated() {
    return root.state < 0L;
}
```

- `getPhase()`、`isTerminated()` 直接读根状态，不触发子 phaser 的本地追平；它们反映的是全局根阶段。
- `getRegisteredParties()` 读的是当前对象的 `state`（不 `reconcileState()`）：`parties` 计数在每个 phaser 自己身上维护，不受阶段懒追平影响；但要注意终止后它仍显示终止时留在 `state` 里的 `parties` 值。
- `getArrivedParties()` 与 `getUnarrivedParties()` 会先 `reconcileState()` 再解码。`arrivedOf` 的计算是 `parties - unarrived`（`EMPTY` 时两者都返回 0），所以这四个计数在并发修改的瞬间可能来自不同时间点，只能用于监控/调试，不能拿来做同步判断。
- `toString()` 返回 `super.toString() + "[phase = ... parties = ... arrived = ...]"`，内部调用 `stateToString(reconcileState())`；因为基于瞬时读取，一般只用于日志和调试。

### LTS Differences

`Phaser` 的公共 API 从 JDK 7 引入后非常稳定：类上只标注 `@since 1.7`，所有公开方法也都是在 JDK 7 就存在的形态，没有在后续 LTS 中新增公共方法。差异主要在实现细节和运行环境：

| LTS | Phaser 相关情况 |
| :-- | :-- |
| 7 | JSR-166 引入 `Phaser`（`@since 1.7`）；提供动态注册、`arrive` / `awaitAdvance` 解耦、`onAdvance` 可重写、分层 phaser、`forceTermination` 与全部监控方法；本页描述的 `state` 打包思路、`evenQ` / `oddQ` 双 Treiber 栈与 `QNode` 等待模型从此时起就是核心设计 |
| 8 | 公共 API 无变化；仍沿用同一套 `long state` 打包与双 Treiber 等待栈实现，没有新增默认终止或等待语义 |
| 11 | 公共 API 无变化；此时还没有虚拟线程，等待路径仍是 `LockSupport` / `ForkJoinPool.ManagedBlocker`；JDK 9 引入的 `VarHandle` 与 `Thread.onSpinWait()` 在这个 LTS 体系里已经可用（JDK 25 源码直接使用两者） |
| 17 | 公共 API 无变化；仍是打包 `long state` + 根共享等待栈的实现，没有迁移到 AQS，也没有新增超时/取消语义 |
| 21 | 公共 API 无变化；虚拟线程转正后，`QNode.block()` 的 `LockSupport.park` / `parkNanos` 等待可以让虚拟线程卸载；`ForkJoinPool.managedBlock` 对 `ForkJoinWorkerThread` 的补偿逻辑仍与平台线程池相关 |
| 25 | 本篇基线 `jdk-25.0.5-ga`：`Phaser` 的公开 API 与 JDK 7 一致；`STATE` 通过 `MhUtil.findVarHandle(MethodHandles.lookup(), "state", long.class)` 获得，静态块显式加载 `LockSupport.class` 规避首次 `park` 的类加载死锁风险（JDK-8074773）；`internalAwaitAdvance` 用 `Thread.onSpinWait()` 自旋，`forceTermination` 仍同时释放 `evenQ` / `oddQ` |

## Pitfalls Checklist

1. **`arrive()` 的返回值是旧阶段号**：它代表“本次到达应用的阶段”，不是“下一阶段号”；只有 `arriveAndAwaitAdvance()` 正常推进后返回下一阶段号。把 `arrive()` 的返回值当成“可以进入下一阶段”会少等一轮。
2. **等待要传到达时拿到的阶段号**：标准写法是 `int phase = phaser.arrive(); ...; phaser.awaitAdvance(phase);`；如果进入时 `arrive` 返回负数，说明已经终止，后续任何等待都会立即返回负数，不要继续传正数期待推进。但若是本次 `arrive` / `arriveAndDeregister` 自己触发了终止，它返回的仍是旧阶段号正数，此时要继续操作应先查 `isTerminated()`。
3. **中断/超时不改变 phaser 状态**：`awaitAdvanceInterruptibly` 抛 `InterruptedException` 或 `TimeoutException` 只是当前线程不再等，`unarrived` 不会因此减少，阶段也不会推进；必要时在异常处理里 `arriveAndDeregister()` 或 `forceTermination()`。
4. **不可中断等待会保留中断状态**：`awaitAdvance` / `arriveAndAwaitAdvance` 被中断时不会提前返回，而是等阶段推进或终止后把中断位重新置上；调用方需要在返回后检查 `Thread.currentThread().isInterrupted()`，否则中断信号可能被后续逻辑忽略。
5. **`onAdvance` 抛异常会让阶段卡死**：异常发生前最后到达者已经把 `unarrived` CAS 成 0，阶段号还没写回；后续 `arrive` 抛 `IllegalStateException`，`register` 可能卡在等待推进。`onAdvance` 里不要抛未检查异常，也不要在其中调用同一 phaser 的同步方法。
6. **分层时只有根 phaser 的 `onAdvance` 会被调用**：在子 phaser 子类里重写 `onAdvance` 不会生效；定制屏障动作/终止条件必须放在无父节点的根 phaser 上。
7. **默认终止条件会把最后一个注销者送走**：默认 `onAdvance` 返回 `registeredParties == 0`，所以最后一位参与方 `arriveAndDeregister()` 后阶段推进一次并终止；若希望之后还能重新 `register`，要保留常驻参与方，或重写 `onAdvance` 恒返回 `false`。
8. **`register` 并非永远不阻塞**：当 `unarrived == 0`（最后一位刚到、`onAdvance` 或阶段写回尚未结束）时，`register` 会在根上等这次推进完成；所以不要在 `onAdvance` 内调用 `register`（javadoc 称这类调用效果未定义），也不要把 `register` 放在不能被阻塞的关键路径上。
9. **`EMPTY` 不是普通的 0 参与方状态**：空 phaser 的低 32 位是 `1`，`arrive()` 会抛 `IllegalStateException`；首次注册靠 `counts == EMPTY` 分支重建状态。如果从 `state` 中随便把低 16 位清零，会破坏空哨兵或“推进中”的区分。
10. **阶段号会回绕**：不要用 `while (phase < target)` 等一个跨越 `Integer.MAX_VALUE` 回绕的特定阶段；循环终止条件要基于每次返回的阶段号是否等于目标，并同时检查 `isTerminated()`，或者用固定迭代次数配合 `arriveAndAwaitAdvance()`。
11. **等待队列清理是懒的**：超时/中断的 `QNode` 只把 `thread` 置空，只有到达栈顶时才会被 `releaseWaiters` / `abortWait` 真正弹出；高频率中断/超时场景下栈里可能短暂保留已取消节点，这是实现的有意取舍，不要把 `getArrivedParties()` 之类的瞬时读数当成精确同步条件。
12. **不要混淆 `forceTermination` 与“正常结束”**：`forceTermination` 不改变 `parties` / `unarrived`，不会调用 `onAdvance`，等待者会在下次检查 `getPhase()` 时看到负数并立即返回；恢复阶段号用 `getPhase() + Integer.MIN_VALUE` 时，经由 `onAdvance` 终止和 `forceTermination` 终止得到的结果语义不同。

## Links

- [Concurrency](/docs/CS/Java/JDK/Concurrency/Concurrency.md)
- [CountDownLatch](/docs/CS/Java/JDK/Concurrency/CountDownLatch.md)
- [CyclicBarrier](/docs/CS/Java/JDK/Concurrency/CyclicBarrier.md)
- [Exchanger](/docs/CS/Java/JDK/Concurrency/Exchanger.md)
- [ForkJoinPool](/docs/CS/Java/JDK/Concurrency/ForkJoinPool.md)
- [AQS](/docs/CS/Java/JDK/Concurrency/AQS.md)

## References

- [OpenJDK jdk25u: Phaser.java (jdk-25.0.5-ga)](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/java.base/share/classes/java/util/concurrent/Phaser.java)
- [Java SE 25 API: java.util.concurrent.Phaser](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/Phaser.html)
- [Java SE 25 API: ForkJoinPool.ManagedBlocker](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/ForkJoinPool.ManagedBlocker.html)
- [JEP 444: Virtual Threads](https://openjdk.org/jeps/444)
- [JEP 285: Spin-Wait Hints](https://openjdk.org/jeps/285)
- [JDK-8074773: LockSupport class-loading deadlock risk](https://bugs.openjdk.org/browse/JDK-8074773)