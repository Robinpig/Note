## Introduction

`Exchanger<V>` 是一个**两两配对**的交换点：每个调用 `exchange` 的线程提交一个对象，与另一个同样调用 `exchange` 的线程配对，返回时拿到对方的对象。它和 `CyclicBarrier`、`Phaser` 的区别在于目的不是“等所有人到齐”，而是**与恰好一个伙伴交换数据**；和 `SynchronousQueue` 的区别在于 `SynchronousQueue` 是单向的 `put` / `take`，而 `Exchanger` 是双向的“你拿我的、我拿你的”，可以视为 `SynchronousQueue` 的双向形式。

`Exchanger` 的 API 极小，从 JDK 5（`@since 1.5`）起就没有增加过公开方法：

```java
public Exchanger();
public V exchange(V x) throws InterruptedException;
public V exchange(V x, long timeout, TimeUnit unit)
    throws InterruptedException, TimeoutException;
```

但它的实现并不简单。JDK 25 的 `Exchanger.java` 把几乎所有逻辑都压进一个 `private final V xchg(V x, long deadline)` 方法，核心组成是：

- **每个线程一个可复用的 `Node`**：放在静态 `ThreadLocal<Participant>` 里，保存 `item`、`match`、`parked`、arena 下标 `index`、XorShift 随机种子 `seed`；因为槽位只在“指向 Node”与 `null` 之间交替，天然没有 ABA 问题，所以 Node 可以跨调用、甚至跨不同 `Exchanger` 实例复用。
- **带 `@Contended` 填充的 `Slot`**：`arena` 是 `Slot[]`，每个槽位只包含一个 `Node entry`；填充避免相邻槽位共享 cache line，否则 elimination arena 几乎没有收益。
- **版本化的 `bound`**：低 8 位是当前有效 arena 的最大下标，高位是每次扩缩容都递增的版本号 `SEQ`；线程随机选择下标，在释放冲突和自旋放弃（spinout）之间自适应地扩容或缩容。
- **等待协议**：只有槽位 0 会阻塞；其他槽位在 `SPINS = 1024` 次自旋后放弃当前槽位并重新采样。槽位 0 通过 `parked` / `match` 与释放者握手，在 `ncpu > 1` 且不是“有已知排队任务的 ForkJoinWorkerThread 载体”时先自旋再 `park`；虚拟线程在 `LockSupport.park` 时可以让载体切换去执行可能正是释放者的排队任务。
- **四个 VarHandle**：`BOUND`（`bound`）、`MATCH`（`Node.match`）、`ENTRY`（`Slot.entry`）、`AA`（`Slot[]` 数组元素），由 `MethodHandles.lookup()`、`MhUtil.findVarHandle` 和 `MethodHandles.arrayElementVarHandle` 获得，不使用 `Unsafe`。

本篇以 `jdk-25.0.5-ga` 为基线：实现全部在 `src/java.base/share/classes/java/util/concurrent/Exchanger.java`，等待依赖 `LockSupport.park` / `parkNanos` / `unpark`，自旋用 `Thread.onSpinWait()`，虚拟线程特判用 `ForkJoinWorkerThread.hasKnownQueuedWork()`。引文只标类名与方法名，不引行号。

一个典型的双缓冲流水线用法（来自 `Exchanger` javadoc）：填充线程填满一个 `DataBuffer` 后调用 `exchange(currentBuffer)`，拿到清空线程刚处理完的空 buffer；清空线程取空一个 buffer 后再调用 `exchange(currentBuffer)`，把空 buffer 交给填充线程。两条 `exchange` 调用配对成功时，两个线程同时完成交换并继续执行：

```java
class FillAndEmpty {
    Exchanger<DataBuffer> exchanger = new Exchanger<>();
    DataBuffer initialEmptyBuffer = ...; // a made-up type
    DataBuffer initialFullBuffer = ...;

    class FillingLoop implements Runnable {
        public void run() {
            DataBuffer currentBuffer = initialEmptyBuffer;
            try {
                while (currentBuffer != null) {
                    addToBuffer(currentBuffer);
                    if (currentBuffer.isFull())
                        currentBuffer = exchanger.exchange(currentBuffer);
                }
            } catch (InterruptedException ex) { ... handle ... }
        }
    }

    class EmptyingLoop implements Runnable {
        public void run() {
            DataBuffer currentBuffer = initialFullBuffer;
            try {
                while (currentBuffer != null) {
                    takeFromBuffer(currentBuffer);
                    if (currentBuffer.isEmpty())
                        currentBuffer = exchanger.exchange(currentBuffer);
                }
            } catch (InterruptedException ex) { ... handle ... }
        }
    }

    void start() {
        new Thread(new FillingLoop()).start();
        new Thread(new EmptyingLoop()).start();
    }
}
```

| 对比项 | `SynchronousQueue` | `CyclicBarrier` | `Exchanger` |
| :-- | :-- | :-- | :-- |
| 配对/等待方式 | 一个 `put` 配一个 `take`，单向传递 | 固定数量线程全部 `await` 后一起继续 | 两个线程在同一个 `exchange` 点双向互换对象 |
| 数据流向 | `put` 方交出对象，`take` 方取走 | 无数据交换（可挂屏障动作） | 双方各交出并各收回一个对象 |
| 参与方数量 | 可变的一对 | 构造时固定 | 每次交换恰好两个调用方配对 |
| 复用 | 可反复 put/take | 自动下一代，可 reset | 每次 `exchange` 重新配对，可无限复用 |
| 底层结构 | 公平/非公平队列或栈 | `ReentrantLock` + `Condition` | 线程本地 `Node` + 填充 `Slot` + 随机化 elimination arena + `bound` 自适应 |

**内存一致性效应**（javadoc）：对于每一对通过 `Exchanger` 成功交换对象的线程，每个线程在 `exchange()` 之前的动作 happens-before 另一个线程从对应 `exchange()` 返回之后的动作。实现上这由 `ENTRY` 的 CAS、`match` 的 volatile 写、`MATCH.set` 与 `park` / `unpark` 共同保证。

## Data Model: ThreadLocal Node, Padded Slot, Elimination Arena

### Node and Participant: Per-Thread Reusable State

`Exchanger` 不在每次调用时创建新的交换节点，而是把节点保存在一个静态 `ThreadLocal` 中：

```java
static final class Node {
    long seed;              // Random seed
    int index;              // Arena index
    Object item;            // This thread's current item
    volatile Object match;  // Item provided by releasing thread
    volatile Thread parked; // Set to this thread when parked, else null
    Node() {
        index = -1;         // initialize on first use
        seed = Thread.currentThread().threadId();
    }
}
/** The corresponding thread local class */
static final class Participant extends ThreadLocal<Node> {
    public Node initialValue() { return new Node(); }
}
/**
 * The participant thread-locals. Because it is impossible to
 * exchange, we also use this reference for dealing with null user
 * arguments that are translated in and out of this value
 * surrounding use.
 */
private static final Participant participant = new Participant();
```

逐字段看：

- **`seed`**：XorShift 随机源，初始值是构造 `Node` 时当前线程的 `Thread.threadId()`（JDK 19 起可用；早期源码用 `getId()`）。每次选中无效下标时更新 `seed` 并取 `seed % (m + 1)`，不依赖 `ThreadLocalRandom`，避免额外开销。
- **`index`**：该线程上一次使用的 arena 下标，初始 `-1`。类注释说明它被保存在静态 `ThreadLocal` 里，一个 `Exchanger` 学到的下标对其他 `Exchanger` 通常也有参考价值（类似 `Striped64` 的 index 复用），因此不属于某个 `Exchanger` 实例。
- **`item`**：当前线程本次要交换出去的对象，使用普通写；因为 offer 在线程写完之后才用 `ENTRY` CAS 把 Node 发布到槽位，release 方通过 CAS 的 acquire 语义读到 `q.item`，不需要额外 volatile。
- **`match`**：释放者写入的对方对象，必须 `volatile`，offer 线程在自旋或阻塞醒来后靠 `p.match != null` 发现交换完成。
- **`parked`**：线程准备 `park` 前写入自己，释放者 CAS 拿走 Node 后若看到它非空就 `unpark`；`volatile` 保证双边检查不会丢唤醒。
- **`participant`**：静态 `Participant` 是所有 `Exchanger` 实例共享的 `ThreadLocal`，同时充当 **null 的哨兵对象**。用户传 `null` 时 `xchg` 把要交换的值翻译成 `participant`，返回时再把 `participant` 翻译回 `null`。为什么不能用 `null` 直接参与交换？槽位占用看的是 `Slot.entry != null`，而 offer 线程判断“有人给我东西了吗”看的是 `Node.match != null`；如果对方写入的 `match` 是 `null`，offer 线程就无法把“已经收到 null”与“尚未收到”区分开，会一直等下去。用私有 `participant` 作非空占位后，`match != null` 依然成立。

Node 之所以可以复用而不必担心 ABA：槽位 `Slot.entry` 只在 `null` 和某个 Node 引用之间交替，释放者用 `ENTRY.compareAndSet(s, q, null)` 把 q 摘下；同一个 q 只有在其 `match` 被取走、`item` 清空之后才会被本线程再次放入槽位。节点回收的关键清理动作：

- 成功通过自旋或阻塞拿到 `match` 时，调用 `MATCH.set(p, null)` 把 `match` 清空，为下一次交换做准备；
- 成功结束或取消后，若本次调用曾经把 `item` 放上去过（`offered != null`），在方法末尾执行 `p.item = null`；取消路径则立即把 `p.item` 和 `offered` 一起清空。

### Slot, Arena, and Bound

arena 的槽位不是直接把 Node 放进数组，而是多了一层 `Slot` 间接层：

```java
private static final int MMASK = 0xff;
private static final int SEQ = MMASK + 1;
private static final int SPINS = 1 << 10;
/**
 * Padded arena cells to avoid false-sharing memory contention
 */
@jdk.internal.vm.annotation.Contended
static final class Slot {
    Node entry;
}
private final Slot[] arena;
private final int ncpu;
private volatile int bound;
```

构造函数决定 arena 的容量并把线程数存下来：

```java
public Exchanger() {
    int h = (ncpu = Runtime.getRuntime().availableProcessors()) >>> 1;
    int size = (h == 0) ? 1 : (h > MMASK) ? MMASK + 1 : h;
    (arena = new Slot[size])[0] = new Slot();
}
```

几个容易忽略的细节：

1. **数组容量 = CPU 数的一半，夹在 `[1, 256]`**：`h = ncpu >>> 1`；`ncpu == 1` 时 `h == 0` 取 1，`h > 255`（CPU 数超过 510）封顶 `MMASK + 1 = 256`。数组只在构造时分配，之后不再扩容，`bound` 只决定当前能使用哪些下标。
2. **初始只创建槽位 0**：`(arena = new Slot[size])[0] = new Slot()`，其余位置留 `null`，等 `bound` 涨到对应下标时再由线程用 `AA.compareAndSet(a, nb, null, new Slot())` 懒创建。
3. **`bound` 初始为 0**：低 8 位 `m = bound & MMASK` 是当前有效最大下标，初始 `m = 0` 意味着所有线程一开始都抢槽位 0；`bound` 的高位是版本号，每次扩容或缩容增加 `SEQ = 256`。
4. **`Slot` 带 `@Contended`**：防止相邻 Slot 的 `entry` 落在同一个 cache line。类注释解释说，arena 的全部意义在于把竞争分散到不同内存位置，如果槽位共享 cache line，伪共享会把收益吃掉；而 `Node` 更分散、数量多，没有填充，偶尔的伪共享被认为可接受。
5. **`Slot.entry` 声明为普通字段**：它通过 `ENTRY` VarHandle 访问，所有读写/CAS 都走 `ENTRY` 的 volatile 语义，所以字段本身不需要写 `volatile`。

为什么要有 arena 而不是一个槽位？类注释先给出单槽位的 **dual data structure** 算法（Scott & Scherer, DISC 04）：

```java
for (;;) {
  if (slot is empty) {                       // offer
    place item in a Node;
    if (can CAS slot from empty to node) {
      wait for release;
      return matching item in node;
    }
  }
  else if (can CAS slot from node to empty) { // release
    get the item in node;
    set matching item in node;
    release waiting thread;
  }
  // else retry on CAS failure
}
```

单槽位逻辑上很简单，但和大多数围绕单一原子位置的算法一样，参与者一多就严重扩展性下降。所以 `Exchanger` 使用 **elimination arena**：给线程分配随竞争增长、随空闲收缩的随机下标，让多数线程在不同槽位上配对；同时不能“硬划分”线程，否则可能两个想交换的线程永远碰不到，只能让下标在竞争下平均变大、不竞争时变小，并始终保留最终碰面的概率。`arena` 的长度上限 256，`bound` 的版本号防止线程拿过期的扩缩容决策去改新 bound。

### VarHandle Layout

JDK 25 中 `Exchanger` 的并发原语全部通过四个 `VarHandle` 完成：

```java
private static final VarHandle BOUND;
private static final VarHandle MATCH;
private static final VarHandle ENTRY;
private static final VarHandle AA;
static {
    MethodHandles.Lookup l = MethodHandles.lookup();
    BOUND = MhUtil.findVarHandle(l, "bound", int.class);
    MATCH = MhUtil.findVarHandle(l, Node.class, "match", Object.class);
    ENTRY = MhUtil.findVarHandle(l, Slot.class, "entry", Node.class);
    AA = MethodHandles.arrayElementVarHandle(Slot[].class);
}
```

四者的分工一定要分清（旧文档只写“三个 VarHandle”漏了数组元素句柄 `AA`）：

| VarHandle | 目标 | 用途 |
| :-- | :-- | :-- |
| `BOUND` | `Exchanger.bound`（int） | arena 边界 CAS：扩容 `b + 1 + SEQ`、缩容 `b - 1 + SEQ`，以及每轮循环的 volatile 读取 |
| `MATCH` | `Node.match`（Object） | offer 成功取走 `match` 后 `MATCH.set(p, null)` 清空复用 |
| `ENTRY` | `Slot.entry`（Node） | 槽位的核心状态机：`null → p`（offer）、`q → null`（release）、`p → null`（cancel）；读 `s.entry` 也是 volatile 读语义 |
| `AA` | `Slot[]` 数组元素 | 在 `nb` 位置懒创建 `Slot`：`AA.compareAndSet(a, nb, null, new Slot())` |

类注释特别强调 `xchg` 主循环开头对 `bound` 的那次 volatile 读：它不是只为了拿 `m`，还让后续对普通字段（例如 `a[i]` 元素的内容）的读取在需要时刷新；实现没有使用 `compareAndExchange`，因为在 CAS 失败后还需要重新检查 index 与 bound，`compareAndExchange` 省下的重读反而碍事。

<div style="text-align: center;">

![Exchanger 的 Node、Slot 与 arena 数据模型](./img/exchanger-arena-structure-sketch.svg)

<p style="text-align: center;">图 1. Exchanger 的数据模型：静态 Participant ThreadLocal 为每个线程保存可复用的 Node（seed / index / item / match / parked），null 用户值翻译为 participant 哨兵；arena 是 Slot[]，Slot 带 @Contended 填充且 entry 通过 ENTRY VarHandle 在 null 与 Node 间 CAS；bound 低 8 位是有效最大下标，高位是扩缩容版本号 SEQ</p>

</div>

## The xchg Loop: Offer, Release, Cancel

### Entry and Index Selection

公开方法最终都调用 `xchg(V x, long deadline)`：

```java
public V exchange(V x) throws InterruptedException {
    try {
        return xchg(x, 0L);
    } catch (TimeoutException cannotHappen) {
        return null; // not reached
    }
}
public V exchange(V x, long timeout, TimeUnit unit)
    throws InterruptedException, TimeoutException {
    long d = unit.toNanos(timeout) + System.nanoTime();
    return xchg(x, (d == 0L) ? 1L : d); // avoid zero deadline
}
```

`deadline == 0L` 是“不带超时”的哨兵值，所以无超时重载永远不可能抛 `TimeoutException`；带超时重载把绝对截止时间 `System.nanoTime() + timeoutNanos` 传进来，如果计算结果恰好为 0，则改写成 1，避免与“无超时”混淆。这也意味着 `System.nanoTime()` 的零点/溢出边界不需要调用方关心，全部在 `xchg` 的 `deadline == 0L` 判断里统一处理。

`xchg` 的入口设置与主循环头部如下：

```java
private final V xchg(V x, long deadline)
    throws InterruptedException, TimeoutException {
    Slot[] a = arena;
    int alen = a.length;
    Participant ps = participant;
    Object item = (x == null) ? ps : x;      // translate nulls
    Node p = ps.get();
    int i = p.index;                         // if < 0, move
    int misses = 0;                          // ++ on collide, -- on spinout
    Object offered = null;                   // for cleanup
    Object v = null;
    outer: for (;;) {
        int b, m; Slot s; Node q;
        if ((m = (b = bound) & MMASK) == 0)  // volatile read
            i = 0;
        if (i < 0 || i > m || i >= alen || (s = a[i]) == null) {
            long r = p.seed;                 // randomly move
            r ^= r << 13; r ^= r >>> 7; r ^= r << 17; // xorShift
            i = p.index = (int)((p.seed = r) % (m + 1));
        }
        else if ((q = s.entry) != null) {    // try release
            ...
        }
        else {                               // try offer
            ...
        }
    }
    ...
}
```

逐行解释：

- `a = arena`、`alen = a.length` 每次调用取一次；`a` 在构造后不变，长度也不会再变。
- `item` 已经过 null 翻译；`p = ps.get()` 从静态 `ThreadLocal` 取当前线程的 `Node`。
- `i = p.index` 初始可能是 `-1`（首次使用）或上次使用留下的下标；本轮调用的 `misses` 从 0 开始，不跨调用保存。
- 每个外层循环开头读 `bound` 得到 `b`，再取低 8 位 `m = b & MMASK`。如果 `m == 0`（arena 只有槽位 0 有效），强制 `i = 0`。这个 `if` 很关键：即使线程上次的 `p.index` 是更大的值，只要当前 arena 缩到只剩 0 号槽位，就必须回到槽位 0。
- **下标校验**：`i < 0 || i > m || i >= alen || a[i] == null` 任一成立，就重新随机选下标。`i > m` 表示旧下标超出当前 bound；`i >= alen` 防越界（通常不会出现，因为 `m < alen`）；`a[i] == null` 表示槽位尚未分配（`bound` 已经涨上去但创建 Slot 的线程还没完成 CAS）。随机选择更新 `p.seed` 并令 `i = p.index = (int)(r % (m + 1))`，范围是 `0..m`。
- 选出槽位后只做两种操作：如果 `s.entry != null`，说明槽位上已经有一个等待释放的 Node，当前线程走 **release**；否则槽位为空，当前线程走 **offer**。`s.entry == null` 时 `s` 一定非空（上面的校验保证了 `a[i] != null`）。

### Release Path: Take q.item, Write q.match, Unpark

release 分支的完整代码（包括冲突处理）：

```java
        else if ((q = s.entry) != null) {    // try release
            if (ENTRY.compareAndSet(s, q, null)) {
                Thread w;
                v = q.item;
                q.match = item;
                if (i == 0 && (w = q.parked) != null)
                    LockSupport.unpark(w);
                break;
            }
            else {                           // collision
                int nb;
                i = -1;                      // move index
                if (b != bound)              // stale
                    misses = 0;
                else if (misses <= 2)        // continue sampling
                    ++misses;
                else if ((nb = (b + 1) & MMASK) < alen) {
                    misses = 0;              // try to grow
                    if (BOUND.compareAndSet(this, b, b + 1 + SEQ) &&
                        a[i = p.index = nb] == null)
                        AA.compareAndSet(a, nb, null, new Slot());
                }
            }
        }
```

先看成功的 release 路径：

1. `ENTRY.compareAndSet(s, q, null)` 把槽位从 `q` 抢占为 `null`。这是整个交换的**提交点**：一旦成功，offer 线程就失去了取消资格（它的 cancel CAS `s: p → null` 会失败），必须等 `q.match` 被写入并返回；release 线程也会立即返回 `v = q.item`。
2. `v = q.item` 读取对方放在 Node 里的对象。因为 offer 线程先把 `p.item = item` 写在普通字段，然后用 `ENTRY` CAS 把 `p` 发布到 `s.entry`，release 线程的 CAS 读到了这个发布，所以 `q.item` 的读是安全的（VarHandle CAS 的 acquire 语义）。
3. `q.match = item` 是 volatile 写，把当前线程的对象交给等待中的 offer 线程。offer 线程在自旋或 `park` 醒来后读 `p.match`，一旦非空就通过 `MATCH.set(p, null)` 取走并清空。
4. `if (i == 0 && (w = q.parked) != null) LockSupport.unpark(w);`：只有槽位 0 的 offer 线程会 `park`（见下文），所以这里只对 `i == 0` 检查 `parked` 并唤醒。注意 `w = q.parked` 的读发生在 `q.match = item` 之后，offer 线程则是先写 `p.parked = t` 再检查 `p.match`，两边形成双重检查，避免丢唤醒。
5. `break;` 跳出 `outer` 循环，进入方法末尾的清理与返回。release 线程不等待：它抢到 q、拿走 `q.item`、写入 `q.match`，整个交换对它就结束了。

再看 release 冲突（`ENTRY.compareAndSet(s, q, null)` 失败）：可能有另一个 release 线程也看到 `q` 并先抢走了，或者有 cancel 线程把 `q` 从槽位移除了。失败后线程把 `i = -1` 强制下一轮重新随机选下标，并按 `misses` 与 `bound` 的版本执行采样/扩容逻辑（详见下一节）。注意这里只有 **release 冲突**会推进 `misses` 并向扩容方向走；类注释解释说，两个 release 的碰撞才可靠地说明槽位存在竞争，单个 offer CAS 失败可能只是恰好有别的线程在使用空槽。

### Offer Path and Spin Budget

当 `s.entry == null` 时走 offer 分支：

```java
        else {                               // try offer
            if (offered == null)
                offered = p.item = item;
            if (ENTRY.compareAndSet(s, null, p)) {
                boolean tryCancel;           // true if interrupted
                Thread t = Thread.currentThread();
                if (!(tryCancel = t.isInterrupted()) && ncpu > 1 &&
                    (i != 0 ||               // check for busy VTs
                     (!ForkJoinWorkerThread.hasKnownQueuedWork()))) {
                    for (int j = SPINS; j > 0; --j) {
                        if ((v = p.match) != null) {
                            MATCH.set(p, null);
                            break outer;     // spin wait
                        }
                        Thread.onSpinWait();
                    }
                }
                for (long ns = 1L;;) {       // block or cancel offer
                    ...
                }
            }
        }
```

逐条看 offer 前半段：

- `if (offered == null) offered = p.item = item;`：本次调用可能先尝试过一个槽位、取消后换槽位重试，所以只在第一次 offer 时把 `item` 写进 Node 的 `p.item`；`offered` 记录“本次调用是否成功把 item 放到过 Node 上”，供退出时清理。
- `ENTRY.compareAndSet(s, null, p)`：尝试把空槽位从 `null` 抢占为当前线程的 Node `p`。如果 CAS 失败（别人抢先 offer 了，或者刚被 release/其他线程改变了），外层循环继续重试，不重置 `misses`（只有 release 冲突才更新 misses）。
- CAS 成功后，offer 线程成为该槽位的等待者，开始尝试拿到 `p.match`：
  - **自旋条件** `!(tryCancel = t.isInterrupted()) && ncpu > 1 && (i != 0 || !ForkJoinWorkerThread.hasKnownQueuedWork())`：
    - 如果进入时线程已经被中断（`isInterrupted()` 不清除中断位），跳过自旋，直接进入阻塞/取消循环；后续取消成功后才用 `Thread.interrupted()` 清中断并抛 `InterruptedException`。
    - `ncpu == 1` 时不自旋，单核自旋只会白白占着 CPU。
    - `i != 0`（非零槽位）时总是允许自旋：非零槽位本来就不阻塞，只给它一次有限时间的自旋机会，等不到就去取消并重新采样。
    - `i == 0` 时还要看 `ForkJoinWorkerThread.hasKnownQueuedWork()`：如果当前虚拟线程的载体是一个 ForkJoinWorkerThread，且其本地/来源队列已有排队任务，就跳过自旋直接进入阻塞/让出路径。这样载体线程可以去执行排队任务——其中可能正有要释放当前线程的伙伴——而不是把 1024 次自旋浪费在载体上。该方法通过 `JLA.currentCarrierThread()` 判断载体，对普通平台线程返回 `false`。
  - **自旋循环**最多执行 `SPINS = 1 << 10 = 1024` 次；每次先读 `p.match`，非空就 `MATCH.set(p, null)` 清空并直接 `break outer` 完成交换；否则执行 `Thread.onSpinWait()`（JDK 9 的 CPU spin-wait hint）。类注释说这个常量的选择标准是：`SPINS * onSpinWait` 的时间至少覆盖一次 `park/unpark` 上下文切换的期望成本，又要小于两次失败 CAS 的成本，同时不能大到让 arena 收缩时延迟过久。
  - 自旋预算耗尽（或本来就被跳过/被中断）后进入 `for (long ns = 1L;;)` 的阻塞或取消循环。

### Block, Cancel, and Cleanup

阻塞与取消循环是 `xchg` 最复杂的一段：

```java
                for (long ns = 1L;;) {       // block or cancel offer
                    if ((v = p.match) != null) {
                        MATCH.set(p, null);
                        break outer;
                    }
                    if (i == 0 && !tryCancel &&
                        (deadline == 0L ||
                         ((ns = deadline - System.nanoTime()) > 0L))) {
                        p.parked = t;        // emable unpark and recheck
                        if (p.match == null) {
                            if (deadline == 0L)
                                LockSupport.park(this);
                            else
                                LockSupport.parkNanos(this, ns);
                            tryCancel = t.isInterrupted();
                        }
                        p.parked = null;
                    }
                    else if (ENTRY.compareAndSet(s, p, null)) { // cancel
                        offered = p.item = null;
                        if (Thread.interrupted())
                            throw new InterruptedException();
                        if (deadline != 0L && ns <= 0L)
                            throw new TimeoutException();
                        i = -1;              // move and restart
                        if (bound != b)
                            misses = 0;      // stale
                        else if (misses >= 0)
                            --misses;        // continue sampling
                        else if ((b & MMASK) != 0) {
                            misses = 0;      // try to shrink
                            BOUND.compareAndSet(this, b, b - 1 + SEQ);
                        }
                        continue outer;
                    }
                }
```

按优先级拆解这个循环：

1. **先看匹配是否已经到达**：每轮开头读 `p.match`。如果非空，`MATCH.set(p, null)` 清空并 `break outer`；即使线程已被中断或超时已经过期，只要释放者先完成了 `ENTRY` CAS 并把 `match` 写了出来，交换就以成功返回收场——**匹配优先于取消**。
2. **只有 `i == 0` 且没有待取消状态时才阻塞**：
   - `i == 0` 是硬条件。非零槽位不会 `park`，直接跳到 `else if (ENTRY.compareAndSet(s, p, null))` 取消 offer 并重新选下标；这就是“非零槽位只自旋一次，槽位 0 才长期等待”的设计。
   - `!tryCancel` 表示尚未发现中断；`deadline == 0L || (ns = deadline - System.nanoTime()) > 0L` 表示无超时或还没到截止时间。注意这里是**唯一**计算 `ns = deadline - System.nanoTime()` 的地方，超时检查只发生在槽位 0 的阻塞判断里。
   - 阻塞握手：先写 `p.parked = t`，然后**再检查一次** `p.match == null`。如果此时 `match` 已经非空，就不调用 `park`，直接跳过；否则根据是否带超时调用 `LockSupport.park(this)` 或 `LockSupport.parkNanos(this, ns)`。被唤醒后 `tryCancel = t.isInterrupted()`（`isInterrupted()` 不清中断位），最后把 `p.parked = null`。
   - 为什么先写 `parked` 再复查 `match`：释放者是在 `ENTRY` CAS 拿走 q 之后写 `q.match`，再读 `q.parked` 并 `unpark`；offer 线程先公开 `parked` 再检查 `match`，保证要么看到 `match` 非空不睡，要么让释放者看到非空 `parked` 把自己叫醒，两个 volatile 检查交错时不会漏掉唤醒。
3. **取消路径 `ENTRY.compareAndSet(s, p, null)`**：发生在以下任一情况：
   - 非零槽位跳过 `park` 后直接走到这里（spinout）；
   - 槽位 0 上线程被中断（`tryCancel == true`）或超时到期（`ns <= 0L`）；
   - 槽位 0 的阻塞条件不成立（例如 `deadline` 已过）而走到这里。
   - 取消 CAS 成功后，offer 线程把 `offered = p.item = null` 清空，确保 Node 不残留旧 item；然后先 `if (Thread.interrupted()) throw new InterruptedException();` 再 `if (deadline != 0L && ns <= 0L) throw new TimeoutException();`。顺序决定**中断优先于超时**：如果两者同时发生，抛 `InterruptedException`；`Thread.interrupted()` 同时清除中断位。若没有中断且带超时且 `ns <= 0L`，抛 `TimeoutException`。
   - 正常情况下抛出异常前，槽位已被置空，Node 已清理，`p.parked` 也已在上一步置 `null`（若曾阻塞）。
   - 如果取消 CAS **失败**（释放者已经抢先 `ENTRY.CAS(s, q, null)` 拿走了 p），控制流回到 `for (long ns...)` 顶部继续等 `p.match` 出现；这时交换已提交给释放者，线程最终成功返回，不会抛超时/中断（中断位可能留着）。
4. **取消后的 arena 反馈**：`i = -1` 强制重新随机选下标；若 `bound != b`（期间 bound 已被别的线程改过）就 `misses = 0` 丢弃过期统计；否则按 `misses` 正负决定递减或尝试缩容。这个反馈逻辑下一节展开。
5. 方法末尾的清理：

```java
    if (offered != null)                     // cleanup
        p.item = null;
    @SuppressWarnings("unchecked") V ret = (v == participant) ? null : (V)v;
    return ret;
}
```

- `offered != null` 只有“成功 offer 并以 match 完成交换”的路径会保持非空；此时清掉 `p.item`，Node 可用于下一次 `exchange`。取消路径已经提前把 `offered` 设为 `null` 并清空 `p.item`；release 成功路径 `offered` 本来就为 `null`（当前线程没有 offer 过），无需清理。
- `v` 可能是 `participant` 哨兵，表示对方传来的是 `null`；返回前翻译回 `null`。`@SuppressWarnings("unchecked")` 是因为哨兵 `Participant` 与 `V` 无类型关系，只有真正返回给调用方时才会被强转。

<div style="text-align: center;">

![Exchanger 的 xchg 主循环与 offer/release/cancel 流程](./img/exchanger-xchg-flow-sketch.svg)

<p style="text-align: center;">图 2. Exchanger 的 xchg 流程：每轮先读 bound 选下标；槽位非空走 release（CAS q→null、取 q.item、写 q.match、槽位 0 才 unpark），槽位空走 offer（CAS null→p、在槽位 0 自旋/阻塞，其他槽位自旋后 spinout 换槽）；只有取消 CAS 成功才真正抛出 InterruptedException / TimeoutException，若释放者已抢先拿走节点则匹配优先、成功返回</p>

</div>

## Arena Adaptation: Grow, Shrink, and Random Sampling

### Bound Encoding and Versioning

`bound` 是一个 `volatile int`，被同时当作两个字段使用：

- **低 8 位**：`b & MMASK`（`MMASK = 0xff`）是当前 arena 有效最大下标 `m`；线程只在 `0..m` 范围里选下标。
- **高位**：序列/版本号，每成功扩容或缩容一次就增加 `SEQ = MMASK + 1 = 256`。

扩容写入 `b + 1 + SEQ`，缩容写入 `b - 1 + SEQ`：低位 `m` 各自加一/减一，高位版本同时加一。为什么要版本号？因为线程在 `xchg` 开头把 `b = bound` 缓存在局部变量里，之后做碰撞/放弃决策时可能已经过了很久；只有 `bound == b` 时基于旧 `b` 的 `misses` 统计才有效。版本号让每次修改 bound 都改变整个 `int`，`b != bound` 就能可靠识别过期决策并令 `misses = 0`。`BOUND.compareAndSet` 失败也意味着别的线程已经改过 bound。

初始 `bound == 0`（低 8 位 m=0、版本 0），所以所有线程第一次都会尝试槽位 0；随着冲突积累 `m` 逐步增长，直到数组容量 `alen - 1` 封顶（`nb < alen` 才允许扩容）。缩容时 `m` 降到 0 后不再继续（`(b & MMASK) != 0` 才尝试减）。

### Grow on Release Collisions

release 冲突的代码就在 release CAS 的 `else` 分支：

```java
            else {                           // collision
                int nb;
                i = -1;                      // move index
                if (b != bound)              // stale
                    misses = 0;
                else if (misses <= 2)        // continue sampling
                    ++misses;
                else if ((nb = (b + 1) & MMASK) < alen) {
                    misses = 0;              // try to grow
                    if (BOUND.compareAndSet(this, b, b + 1 + SEQ) &&
                        a[i = p.index = nb] == null)
                        AA.compareAndSet(a, nb, null, new Slot());
                }
            }
```

精确的计数规则：

1. 每次 release CAS 失败都会先把 `i = -1`，保证下一轮一定重新随机选下标，而不是继续死磕同一个槽位。
2. 如果 `b != bound`（当前轮缓存的 `b` 已经过期），把 `misses = 0`，不基于旧统计扩容。
3. 否则如果 `misses <= 2`，执行 `++misses`，**还不扩容**。也就是同一 bound 下前三次 release 冲突只是积累计数（0→1、1→2、2→3）。
4. 当 `misses` 已经大于 2（即下一轮冲突进入 `else if`，按初始 0 算就是**第 4 次**同 bound 的 release 冲突），尝试计算下一个下标 `nb = (b + 1) & MMASK`；只有 `nb < alen` 时才继续：
   - 先把 `misses = 0`；
   - `BOUND.compareAndSet(this, b, b + 1 + SEQ)` 成功才表示扩容生效；
   - 成功后用 `a[i = p.index = nb] == null` 检查新槽位是否已创建：若为 `null`，赋值表达式已经把 `i` 和 `p.index` 设为 `nb`，再用 `AA.compareAndSet(a, nb, null, new Slot())` 懒创建。如果另一个线程已经创建了该槽位，则 `a[nb] == null` 为假，跳过创建；但 `i = p.index = nb` 已经执行，下一轮会直接尝试使用新槽位附近。
   - 若 `BOUND.CAS` 失败（其他线程同时扩容/缩容），`i` 保持 `-1`，下一轮重新随机采样。
5. 这段代码没有单独处理 `m == 255` 的回绕；`nb = (b + 1) & MMASK` 在 m 到上限时按位掩码回绕，实际使用中 arena 很少需要触及 256 个槽位上限，类注释也认为 255 的 cap “more than suffices for the expected scaling limits”。

类注释强调**只有 release-release 碰撞才可靠指示竞争**：两个 offer 只有一个能成功 CAS，失败不代表有人在和它争同一槽；因此 `misses` 只在这个 release 冲突分支递增，offer 的 ENTRY CAS 失败不会进入扩容统计。

### Shrink on Spinouts

缩容发生在 offer 取消路径（线程放弃槽位，即 spinout）里：

```java
                        i = -1;              // move and restart
                        if (bound != b)
                            misses = 0;      // stale
                        else if (misses >= 0)
                            --misses;        // continue sampling
                        else if ((b & MMASK) != 0) {
                            misses = 0;      // try to shrink
                            BOUND.compareAndSet(this, b, b - 1 + SEQ);
                        }
```

`misses` 是一个带符号的整数，正方向累计 release 冲突，负方向累计 spinout：

- 每次 spinout 先看 `bound` 是否变化；变了就 `misses = 0`。
- 否则如果 `misses >= 0`，执行 `--misses`，还不缩容。从初始 0 开始，第一次 spinout 变成 `-1`；第二次 spinout 时 `misses = -1 < 0`，才进入缩容尝试（正好对应类注释 “upon the second spinout, it tries to shrink”）。如果之前 release 冲突把 `misses` 推到了正数，则需要更多次 spinout 先抵消正计数，再变负，才会缩容。
- 缩容前要求 `(b & MMASK) != 0`，即有效最大下标 `m > 0`，不会把 m 减成负数。
- `BOUND.compareAndSet(this, b, b - 1 + SEQ)`：成功后新的 `bound` 低 8 位减一、版本加一；失败不重试，交给下一轮循环。缩容不回收已经创建的 Slot，只是缩小后续随机采样的范围 `0..m`，以后若再扩容可以复用现有 Slot。

扩容门槛是“4 次 release 冲突”，缩容门槛是“2 次净 spinout”，两者不对称是有意设计：类注释说这反映了扩缩容的相对成本，并减少来回抖动（flailing）。另外，spinout 不仅来自超时/中断，也来自非零槽位自旋预算耗尽后的主动取消——这正是 arena 在竞争降低时收缩的信号。

### XorShift Index Selection

每次需要移动下标（初始 `p.index < 0`、下标越界、槽位为空、release 冲突、spinout 取消）时，`xchg` 用线程本地 XorShift 随机数在 `0..m` 中选新位置：

```java
long r = p.seed;                 // randomly move
r ^= r << 13; r ^= r >>> 7; r ^= r << 17; // xorShift
i = p.index = (int)((p.seed = r) % (m + 1));
```

- `r` 是 64 位 `long`，进行 13 左移、7 无符号右移、17 左移的 xorshift 更新后写回 `p.seed`；
- `% (m + 1)` 得到 `0..m` 的下标；`m` 最大 255，模数是 1..256。类注释引用 Knuth TAoCP vol 2 说明：对这里使用的至多 256 的模数，XorShift 足够多比特带来的取模偏差可以忽略，不需要拒绝采样；
- 种子初始化为 `Thread.threadId()`，之后随每次移动更新；因为 `Participant` 是静态 ThreadLocal，`seed` 和 `index` 都跨 `Exchanger` 实例保留；
- 当 `m == 0` 时根本不会进入随机分支（顶部的 `if ((m = ...) == 0) i = 0;` 已强制选择槽位 0）；当 `m > 0` 且旧下标无效时才随机。

<div style="text-align: center;">

![Exchanger 的 arena 自适应扩缩容与 XorShift 采样](./img/exchanger-arena-adaptation-sketch.svg)

<p style="text-align: center;">图 3. Exchanger 的 arena 自适应：bound 低 8 位是有效最大下标 m、高位是每次变更递增的版本号 SEQ；release 冲突累计 misses（前 3 次 ++misses，第 4 次起 CAS b+1+SEQ 扩容并懒建 Slot），spinout 在 misses≥0 时 --misses、负值且 m>0 时 CAS b-1+SEQ 缩容；下标由线程本地 XorShift(seed) % (m+1) 采样</p>

</div>

## Timeout, Interrupt, and Memory Effects

### Deadline and Timeout Rules

带超时的 `exchange(V x, long timeout, TimeUnit unit)` 把相对超时换算成绝对截止时间：

```java
long d = unit.toNanos(timeout) + System.nanoTime();
return xchg(x, (d == 0L) ? 1L : d); // avoid zero deadline
```

- **零 deadline 保留给无超时**：`exchange(x)` 传 `0L`，timed 版本保证传入非零（`d == 0L` 时改成 `1L`）。因此 `xchg` 里的 `deadline == 0L` 判断不需要额外的 `timed` 参数。
- **超时只在槽位 0 计算与检查**：`ns = deadline - System.nanoTime()` 只在 `if (i == 0 && ...)` 的阻塞条件里执行；非零槽位自旋后走 cancel CAS，不会检查 `ns`，而是把这次 offer 当作 spinout 取消并换槽位。这带来两个后果：
  - 即使 `timeout <= 0`，在槽位 0 且 `ncpu > 1` 时仍可能先执行最多 `SPINS` 次自旋，再在 cancel 路径检查 `deadline != 0L && ns <= 0L` 抛 `TimeoutException`；如果期间正好有人释放，`p.match` 命中，方法会成功返回而不是超时。javadoc 说的 “will not wait at all” 是指不会 `park` 等待，不是字面上的零 CPU 开销。
  - 在非零槽位上，超时线程可能因为自旋与换槽的 spinout 延迟到达 `TimeoutException`；类注释明确承认 “time bounds must be ignored during spinouts, which may delay TimeoutExceptions”，理由是这比否则可能发生的过度上下文切换要好。
- **已经有伙伴在等时，`timeout <= 0` 也可能成功**：如果进入循环时选中的槽位 `s.entry != null`，会直接走 release 分支拿走对方的 item 并写入自己的 item，返回对方对象；超时只在 offer 侧等待不到伙伴时才有意义。因此“超时时间为 0”不等于“必然抛 `TimeoutException`”。
- **`InterruptedException` 的提交时机**：进入 offer 时 `boolean tryCancel = t.isInterrupted()` 只是记录中断状态（`isInterrupted()` 不清除标志）。如果被中断，会跳过自旋；在槽位 0 上 `!tryCancel` 不成立，不 `park`，直接尝试 cancel CAS。取消成功后执行 `Thread.interrupted()`：它返回 true 并清除中断位，然后抛 `InterruptedException`。如果取消 CAS 失败（释放者已抢走节点），循环会等 `p.match` 到达并成功返回，这时中断位可能仍然是置位状态；同样，如果 `match` 已经先到达，也直接成功返回。更特殊的是 **release 快速路径完全不检查中断**：线程即使带着已置位的中断状态进入 `exchange`，只要它直接抢占到已有 offer 并完成 release，就会立刻返回对方对象，不抛 `InterruptedException`、也不清除中断位。也就是说，**“中断一定抛异常”只在 offer 侧成功取消时成立**，快速路径或释放者抢先完成的竞态下交换会成功完成。
- **中断与超时的优先级**：取消路径先检查 `Thread.interrupted()`，再检查 `deadline != 0L && ns <= 0L`；所以两者同时成立时抛 `InterruptedException`，不是 `TimeoutException`。

### Memory Consistency: Who Publishes What

`Exchanger` 的 javadoc 保证每对成功交换的线程之间：各自在 `exchange()` 之前的动作 happens-before 对方从对应 `exchange()` 返回之后的动作。把这个保证拆到代码里的两次交接：

| 方向 | 写方（发布） | 读方（获取） | 关键机制 |
| :-- | :-- | :-- | :-- |
| offer 线程的 `item` → release 线程返回的 `v` | offer 线程 `p.item = item` 后执行 `ENTRY.compareAndSet(s, null, p)` | release 线程 `ENTRY.compareAndSet(s, q, null)` 后读 `v = q.item` | `ENTRY` 对 `Slot.entry` 的 CAS 具有 volatile 读写的同步效果，release CAS 看到 q 时也看到 q.item 的写入 |
| release 线程的 `item` → offer 线程返回的 `v` | release 线程执行 `q.match = item` | offer 线程读 `p.match`（或 `MATCH.set(p, null)` 前先读） | `match` 是 `volatile Object`；release 写 `match` 后 offer 读 `match` 或经 `parked` / `unpark` 唤醒后读 |
| offer 线程挂起 → release 线程唤醒 | offer 线程写入 `p.parked = t` 并复查 `p.match` | release 线程在 `q.match = item` 后读 `q.parked` 并 `LockSupport.unpark(w)` | `parked`、`match` 都是 volatile；两边各自“写后读”的双重检查消除丢唤醒 |

另外两个细节：

- **`MATCH.set(p, null)`**：offer 线程读到 `p.match` 非空后，用 `VarHandle` 把 `match` 置空，保证 Node 下次复用时看到的 `match` 是 `null`；这也是为什么 `Node` 不需要在每次 `exchange` 重新分配。
- **`p.item` 是普通字段**：它的可见性不是靠自身 volatile，而是靠 `ENTRY` CAS 的发布-获取；取消时只在 `ENTRY` CAS(s,p,null) 成功后清空 `p.item`；成功结束时 `p.item = null` 发生在本次交换已经完成、Node 已不在槽位中之后。`seed` / `index` 是线程本地字段，只被拥有它的线程读写，不需要同步。

### Null Sentinel

`xchg` 用 `participant` 静态引用作为 `null` 的占位：

```java
Object item = (x == null) ? ps : x;      // translate nulls
...
if (offered != null)
    p.item = null;
@SuppressWarnings("unchecked") V ret = (v == participant) ? null : (V)v;
return ret;
```

为什么必须这样做？因为通信协议里有两处用 `null` 表示“没有值”：

1. 槽位占用状态：`Slot.entry == null` 表示槽位为空；
2. 释放通知：offer 线程用 `p.match != null` 判断对方是否写了东西；如果对方传的是 `null` 且直接把 `null` 写入 `q.match`，offer 线程会永远认为对方还没给值，卡在自旋或 `park` 里。

把用户 `null` 翻译成非空私有对象 `participant` 后，`match` 永远是非空的“已送达”信号；返回前再判断 `v == participant` 翻译回 `null`。因为 `participant` 是 `private static final`，外部代码不可能拿到它，所以不会与用户对象混淆。还需注意：`Participant` 同时承担“每个线程的 Node 工厂”和“null 哨兵”两个角色，但哨兵本身只是一个对象引用，不会被当作 `ThreadLocal` 的 value 使用。

### Virtual Threads and ForkJoinPool

`xchg` 与虚拟线程相关的代码只有一处自旋条件：

```java
if (!(tryCancel = t.isInterrupted()) && ncpu > 1 &&
    (i != 0 ||               // check for busy VTs
     (!ForkJoinWorkerThread.hasKnownQueuedWork()))) {
    for (int j = SPINS; j > 0; --j) {
        if ((v = p.match) != null) {
            MATCH.set(p, null);
            break outer;     // spin wait
        }
        Thread.onSpinWait();
    }
}
```

- JDK 25 的 `ForkJoinWorkerThread.hasKnownQueuedWork()` 是包内静态方法，内部通过 `JLA.currentCarrierThread()` 取当前**载体线程**：如果载体是 `ForkJoinWorkerThread`，其 `workQueue` 或来源队列里已有排队任务，返回 `true`；普通平台线程或没有排队任务的载体返回 `false`（`hasKnownQueuedWork` 是近似启发式）。
- 只有在 `i == 0` 时这个判断才会影响行为：非零槽位总是允许自旋（`i != 0` 短路为真），因为非零槽位不阻塞，自旋有限；槽位 0 若发现有已知排队任务就跳过自旋，直接进入阻塞/取消循环。对虚拟线程而言，`LockSupport.park` 会让虚拟线程从载体上卸载，载体可以去执行队列里的任务——其中可能就有释放当前虚拟线程的伙伴——从而避免“载体忙着给一个等伙伴的虚拟线程自旋，而伙伴在同一个载体的队列里排不上”的活锁/饥饿。
- `ncpu > 1` 同时挡住单核机器：单核上自旋没有意义，直接进入阻塞/取消；如果 `i != 0` 则在单核上会直接 cancel（spinout），不会 `park`。
- 这里的 `park` / `parkNanos` / `unpark` 都针对当前线程；JDK 25 的虚拟线程在 `LockSupport.park` 阻塞时可卸载，`unpark` 会让它重新调度。`Exchanger` 没有使用 `ForkJoinPool.ManagedBlocker`，也没有 `synchronized` 块，等待路径本身不会锁住载体线程。

## LTS Differences

`Exchanger` 的公共 API 自 JDK 5（`@since 1.5`）起保持稳定：一个无参构造器和两个 `exchange` 重载，没有在后续 LTS 增加任何公开方法或字段。JDK 25 类注释列出了当前实现相对早期版本的几项设计差异，因此不要拿旧版源码的字段细节套到 JDK 25 上：

| LTS | Exchanger 相关情况 |
| :-- | :-- |
| 5 | `@since 1.5` 引入 `Exchanger<V>`，公开 API 为 `Exchanger()`、`exchange(V)`、`exchange(V, long, TimeUnit)`；提供配对交换与 `InterruptedException` / `TimeoutException` 语义、内存一致性效应 |
| 8 | 公共 API 无变化；行为契约相同。JDK 25 类注释说明当前实现相对早期版本改成了 `Slot` + arena 下标、随机采样扩缩容、静态 ThreadLocal 复用等设计，因此不要用旧版博客里的字段/算法细节解释 JDK 25 |
| 11 | 公共 API 无变化；没有虚拟线程，等待仍依赖 `LockSupport`；本页的 `Bound` / `Slot` / 随机采样实现以 JDK 25 源码为准 |
| 17 | 公共 API 无变化；没有虚拟线程；`Exchanger` 没有迁移到 AQS 或 `ForkJoinPool.ManagedBlocker` 的阻塞协议 |
| 21 | 公共 API 无变化；21 起虚拟线程转正，等待链路的 `LockSupport.park` / `parkNanos` 可以让虚拟线程卸载；JDK 25 源码中与虚拟线程相关的 `hasKnownQueuedWork` 自旋判定和 `Thread.threadId()`（19 引入）以此版本为基线 |
| 25 | 本篇基线 `jdk-25.0.5-ga`：`MMASK = 0xff`、`SEQ = 256`、`SPINS = 1 << 10`；`arena` 长度 `clamp(ncpu/2, 1, 256)` 且仅初始化槽位 0；`Slot` 使用 `@jdk.internal.vm.annotation.Contended`；`BOUND` / `MATCH` / `ENTRY` / `AA` 四个 VarHandle 通过 `MhUtil.findVarHandle` 与 `MethodHandles.arrayElementVarHandle` 获取；`Node.seed` 用 `Thread.threadId()` 初始化；null 翻译为 `participant`；`deadline == 0L` 代表无超时 |

## Pitfalls Checklist

1. **一次 `exchange` 只配对两个线程**：三个线程同时调用时，两个成功互换、第三个继续等待；它不像 `CyclicBarrier` / `Phaser` 那样等所有人到齐。循环交换数据要保证两边调用次数/顺序匹配，否则一方可能永久等不到伙伴。
2. **`exchange` 可交换 `null`**：API 允许 `null`，内部通过 `participant` 哨兵处理；因此不要用“返回 `null`”判断“超时/没换成”，超时会抛 `TimeoutException`，中断会抛 `InterruptedException`。
3. **超时时间为 0 不代表立即失败**：若已有伙伴等待，`exchange(x, 0, unit)` 会直接成功返回对方对象；即使没有伙伴，槽位 0 上也可能先自旋最多 `SPINS` 次再取消抛超时，且非零槽位的 spinout 可能进一步推迟 `TimeoutException`。不要把超时当硬实时上界。
4. **中断不一定抛 `InterruptedException`**：只有 offer 侧 cancel CAS 成功后才用 `Thread.interrupted()` 清中断并抛异常；若释放者已经拿走节点或 `match` 已先到达，交换会成功返回，中断状态可能残留为 true。更直接地，release 快速路径从不检查中断——带中断进入的线程若直接抢到已有 offer，会立即返回而不抛异常。调用方应在成功/失败后都检查中断状态（或按业务约定处理）。
5. **中断优先于超时**：取消路径先 `Thread.interrupted()` 再 `deadline != 0L && ns <= 0L`，同时满足时抛 `InterruptedException`；`ns` 只在槽位 0 的阻塞判断里计算，不要误以为每个自旋阶段都会检查截止时间。
6. **只有槽位 0 会 `park`，其他槽位会 spinout**：非零槽位在自旋预算耗尽后直接取消 offer、换随机下标；因此大量线程在非零槽位会不停地“自旋—取消—换槽”，这是 arena 扩张/收缩的采样成本，不要把 `SPINS` 理解成“所有槽位都自旋 1024 次再睡”。
7. **`bound` 不是“arena 数组长度”**：数组长度构造时固定为 `[1, 256]`；`bound` 只是当前有效最大下标 `m`（低 8 位）+ 版本号（高位）。扩容/缩容只改 `bound` 与懒创建 Slot，不改变数组长度。
8. **`misses` 是带符号计数器**：release 冲突递增（0→1→2→3，之后下一次冲突触发扩容），spinout 递减（0→-1，下一次 spinout 触发缩容）；`bound` 版本变化会把 `misses` 清零。不要按固定“3 次冲突就扩容”记忆，源码实际是在 `misses > 2` 后再遇到 release 冲突才进入 grow 分支。
9. **`Slot.entry` 的读写必须走 `ENTRY`**：字段本身不是 `volatile`，直接写 `s.entry` 会绕过 volatile/CAS 语义；`Node.match` 也通过 `MATCH` 的 `set` 清空。`AA` 只用于 `arena[nb]` 的懒创建 CAS。
10. **`Node` 是跨 `Exchanger` 复用的静态 ThreadLocal**：`seed` / `index` / `item` / `match` / `parked` 的生命周期长于单个 `Exchanger` 实例；不要在外部假设每次 `exchange` 都拿到新的 Node，也不要把 Node 暴露出去。
11. **不要依赖 arena 下标/公平性/具体配对顺序**：随机采样和扩缩容都是性能启发式，哪个线程和哪个线程配对、谁先返回、在哪个槽位配对都没有公平性保证；只能依赖“成功时恰好两两交换”。
12. **虚拟线程下不要忙等伙伴**：在 ForkJoinWorkerThread 载体上，`hasKnownQueuedWork()` 为 true 时槽位 0 会跳过自旋直接阻塞，让载体去执行排队任务；如果自己写的包装逻辑在外层忙等，会抵消这一优化。使用 `exchange` 等待伙伴时让虚拟线程进入 `park` 才能卸载载体。

## Links

- [Concurrency](/docs/CS/Java/JDK/Concurrency/Concurrency.md)
- [VarHandle](/docs/CS/Java/JDK/Concurrency/VarHandle.md)
- [ForkJoinPool](/docs/CS/Java/JDK/Concurrency/ForkJoinPool.md)
- [Phaser](/docs/CS/Java/JDK/Concurrency/Phaser.md)
- [CyclicBarrier](/docs/CS/Java/JDK/Concurrency/CyclicBarrier.md)
- [ThreadLocal](/docs/CS/Java/JDK/Concurrency/ThreadLocal.md)

## References

- [OpenJDK jdk25u: Exchanger.java (jdk-25.0.5-ga)](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/java.base/share/classes/java/util/concurrent/Exchanger.java)
- [Java SE 25 API: java.util.concurrent.Exchanger](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/Exchanger.html)
- [Java SE 25 API: java.util.concurrent.SynchronousQueue](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/SynchronousQueue.html)
- [Dual Data Structures pseudocode (Scott & Scherer)](https://www.cs.rochester.edu/research/synchronization/pseudocode/duals.html)
- [JEP 285: Spin-Wait Hints](https://openjdk.org/jeps/285)
- [JEP 444: Virtual Threads](https://openjdk.org/jeps/444)