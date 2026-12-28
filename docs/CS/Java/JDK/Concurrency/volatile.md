## Introduction

`volatile` 是 Java 语言提供的一种**字段级同步手段**。它的核心作用可以用一句话概括：

> 对一个 `volatile` 字段的写，**synchronizes-with** 后续对同一字段的读；由此建立 happens-before，保证写线程在写之前的动作对读线程在读之后的动作可见。

这条规则来自 JLS SE 25 第 17 章，并由 Java 编译器、JVMS、HotSpot 解释器与 JIT 共同实现。理解 `volatile` 需要同时看清三个层次：

1. **语言与 JMM 层**：`volatile` 字段的读写在同步顺序 `so` 中如何排列，建立哪些 `sw` 与 `hb` 边；
2. **字节码与 JVM 入口层**：`volatile` 不是什么特殊字节码，而是字段访问标志 `ACC_VOLATILE`；JVM 在解析字段、执行 `getfield`/`putfield` 时根据该标志选择访问语义；
3. **HotSpot 实现层**：C1/C2 把 volatile 字段访问映射为 `MO_SEQ_CST`，再经 `RawAccessBarrier`、`Atomic`、`OrderAccess` 落到不同架构的带序指令与内存屏障。

旧页面中有几处需要纠正或更新：

- 旧页说「`volatile long` 在 64 位 JVM 上也保证原子」，并把 32 位作为天然原子基线。准确说法是 **JLS §17.7 保证 `volatile` 的 `long`/`double` 写读始终原子**；非 volatile 的 `long`/`double` 在语言层面可能被拆成两个 32 位写，与 JVM 是否 64 位无关。
- 旧页说 HotSpot「统一收敛为 volatile 写后插 StoreLoad」。JDK 25 的实际路径是 C1/C2 把 volatile 字段访问装饰为 `MO_SEQ_CST`，load 走 `Atomic::load_acquire`（部分平台先补 `fence`），store 走 `Atomic::release_store_fence`；具体指令由架构端口决定，不是「只在写后放一个 StoreLoad」这么简单。
- 旧页称 volatile 只有「可见性与有序性、没有原子性」。更准确的说法是：**单次 volatile 读/写本身是原子的（包括 `long`/`double`/引用），但不提供复合操作原子性、互斥性和多变量不变式保护**。
- 旧页 DCL 分析中「JMM 允许 ① 和 ② 之间重排」表述含糊。真正的问题是：普通引用写可以与对象构造期间的字段写重排，导致另一个线程看到非空引用但字段尚未初始化；`volatile` 的 release/acquire 语义阻止这种发布提前。

本文以 **JLS SE 25、JVMS SE 25、JDK 25（`jdk-25.0.5-ga`）HotSpot 源码**为基线。JMM 的整体执行模型、因果性和 `final` 语义见 [JMM](/docs/CS/Java/JDK/Concurrency/JMM.md)，本文只展开 `volatile` 这一条线。

## Mental Model

### The Single Rule

JLS §17.4.4 与 §17.4.5 给出 `volatile` 的两条核心语义：

- **同步动作**：volatile 读和 volatile 写都是同步动作（synchronization action），进入所有同步动作的全序 `so`；
- **synchronizes-with**：对 volatile 变量 `v` 的写，synchronizes-with 其后任意线程对 `v` 的每次读；由此写 happens-before 读。

把它放到消息传递里看最直观：

```java
class Publisher {
    int data;                    // 普通字段
    volatile boolean ready;      // volatile 发布标志

    void publish() {
        data = 42;               // A
        ready = true;            // B：volatile 写
    }

    void consume() {
        if (ready) {             // C：volatile 读
            int x = data;        // D
        }
    }
}
```

如果线程 T2 在 `C` 读到 `true`，则：

- `A po B`，`C po D`；
- `B sw C`（volatile 写 synchronizes-with 后续读）；
- 传递得到 `hb(A, D)`。

所以 `D` 一定能看到 `A` 对 `data` 的写入。注意：**volatile 保护的是 `ready` 这一次写与读之间的发布关系，之所以连 `data` 也受保护，是因为 `hb` 的传递性把 `A` 和 `D` 串了起来**，不是因为 `data` 自己变成了 volatile。

反过来，volatile 读 `C` 看到 `true` 之前的普通读，不能把读的结果「拉回」到 `C` 之前影响写线程；`C` 之后的普通读也不能被重排到 `C` 之前。这是 `volatile` 读的 acquire 侧约束。类似地，`B` 之前的普通写不能下沉到 `B` 之后，这是 `volatile` 写的 release 侧约束。

![volatile 的同步契约](./img/volatile-contract-sketch.svg)
<p style="text-align: center;">图 1. volatile 的同步契约：写线程在 volatile 写之前的普通动作，经 po、sw、po 的传递闭包与读线程在 volatile 读之后的动作建立 hb；volatile 自身只占一个字段，但发布的是它前面的整段写。</p>

### Guarantees and Non-Guarantees

把 `volatile` 容易混淆的性质拆开：

| 性质 | 是否提供 | 说明 |
| --- | --- | --- |
| 单次 volatile 读/写的原子性 | 是 | 包括 `boolean`/`byte`/`char`/`short`/`int`/`long`/`float`/`double` 与引用；`volatile long`/`double` 保证 64 位原子（JLS §17.7） |
| 可见性 | 是 | 写之前的动作 happens-before 后续读之后的动作 |
| 有序性 | 是 | volatile 写之前的动作不越过写下沉；volatile 读之后的动作不越过读上浮；volatile 读写进入 `so` 全序 |
| 复合操作原子性 | 否 | `count++`、`check-then-act` 仍会被交错 |
| 互斥性 | 否 | 不阻塞、不形成临界区，两个线程可以同时读写同一个变量 |
| 多变量不变式保护 | 否 | `a`、`b` 各自是 volatile 不代表读到的 `(a, b)` 是某个一致快照 |
| 对象图的深度不可变 | 否 | `volatile` 引用只发布引用，不冻结对象内部字段；后续无同步修改仍是数据竞争 |
| 线程调度与公平性 | 否 | 不保证谁先执行、不保证等待线程获得锁 |

其中两个层级最容易混淆：

1. **volatile 读写是同步动作，但不是一整个操作的互斥区**。`count++` 由「volatile 读 → 局部加一 → volatile 写」组成；每一步读/写各自原子，但两个线程的读和写可以交错，所以最终结果仍可能丢更新。
2. **volatile 读看到最新值，是相对于同步顺序 `so` 的最近前驱写**。JLS §17.4.7 的同步顺序一致性要求：volatile 读 `r` 必须看到 `so` 中位于它之前的最近一次对同一变量的写，不能看到更早的写，也不能看到它之后的写。但 `so` 是所有同步动作的抽象全序，不是墙上时钟；不能据此推断程序的真实执行时间。

### Volatile vs Lock vs Atomic vs Final

| 机制 | 提供的核心保证 | 典型成本 | 适用场景 |
| --- | --- | --- | --- |
| `volatile` | 单变量读写的可见性、有序性、单次原子性 | 无锁、无上下文切换，但有内存屏障/带序指令成本 | 状态标志、安全发布、单写多读的配置快照 |
| `synchronized` / `Lock` | 互斥 + 临界区整体可见性 + 复合操作原子性 | 可能阻塞、上下文切换、锁竞争 | 多字段不变式、读-改-写、条件等待 |
| `AtomicInteger` 等 | 单变量原子读-改-写（CAS/原子指令） | 无锁但可能 CAS 自旋；高竞争时成本上升 | 计数器、状态机、单一原子变量 |
| `final` | 构造完成后对象的 final 字段安全发布（freeze） | 构造期有冻结屏障，读无额外同步 | 不可变对象、安全发布 |
| `VarHandle` 访问模式 | 按模式提供 plain/opaque/acquire/release/volatile 语义 | 由访问模式决定，通常与 Unsafe 对齐 | 库代码需要精细控制内存序时 |

几条边界：

- `volatile` 不是「轻量锁」：它不互斥，不能替代 `synchronized` 保护复合操作；
- `volatile` 也不是「`final` 的替代」：`final` 解决的是构造完成后的冻结，`volatile` 解决的是运行期单变量的发布/读取；JLS §8.3.1.4 明确禁止 `final` 与 `volatile` 同时修饰一个字段；
- `volatile` 不是 `VarHandle` 的「低级版本」：`volatile` 字段的翻译可以看作字段访问模式中的 volatile 档，而 `VarHandle.get`/`set` 默认是 plain 档，详见 [VarHandle](/docs/CS/Java/JDK/Concurrency/VarHandle.md)。

## Language and JLS Semantics

### volatile Fields

JLS §8.3.1.4 规定：字段可以声明为 `volatile`，Java 内存模型保证所有线程看到该变量的一致值；如果字段同时声明为 `final` 和 `volatile`，则产生编译期错误。JLS 还给出一个经典例子：

```java
class Test {
    static volatile int i = 0, j = 0;

    static void one() {
        i++;
        j++;
    }

    static void two() {
        System.out.println("i=" + i + " j=" + j);
    }
}
```

在 `one` 和 `two` 并发执行时，声明 `i`、`j` 为 `volatile` 能保证：

- `one` 中对 `i` 的访问与对 `j` 的访问，在所有线程观察下保持程序文本中的顺序：不会出现 `j` 的更新先于 `i` 的更新被看到；
- 因此 `two` 不会看到 `j > i` 这种由重排导致的逆序；
- 但 `two` 仍可能看到 `i=1, j=5`：在它读取 `i` 和读取 `j` 之间，`one` 可能已经执行了多次。也就是说，**volatile 保证单个字段间的访问顺序，不保证多个字段的一次读取构成原子快照**。

同时要注意：`i++` 不是原子操作。JLS 这个例子只保证 `i`、`j` 的每次 volatile 读写在所有线程看来顺序一致，并不保证 `i++` 在并发下不丢更新。

### Synchronization Order and Synchronizes-With

在 JMM 的执行模型中（详见 [JMM](/docs/CS/Java/JDK/Concurrency/JMM.md)）：

- 每个 volatile 读、volatile 写都属于同步动作；
- 所有同步动作在 `so` 中形成一个全序，且每个线程的 `so` 顺序与它的 `po` 一致；
- 对 volatile 字段 `v` 的写 `w` synchronizes-with `so` 中位于 `w` 之后的、对 `v` 的每个读 `r`；
- volatile 读 `r` 看到的写 `W(r)` 必须是 `so` 中位于 `r` 之前的最近一次对 `v` 的写（JLS §17.4.7 第 5 条）；
- 若 `W(r)` 是某个 volatile 写，则由 `sw` 和 `po` 的传递闭包，`hb(W(r), r)` 以及写线程之前的动作、读线程之后的动作之间建立 happens-before。

举几个容易误判的边界：

- **volatile 写与 volatile 读之间**：有 `sw` 边，前提是读在 `so` 中位于写之后；
- **volatile 读与之前的 volatile 写之间**：如果是读在写之后，则 `hb(写, 读)`；反过来不成立；
- **两个线程各自写同一个 volatile 变量**：两次写都是同步动作，在 `so` 中有先后，但写与写之间不因 volatile 产生 `sw`；不会有一个「合并写」；
- **volatile 读与普通写之间**：普通写不属于同步动作，不进入 `so`；只能通过同线程 `po` 或其他同步边与 volatile 访问建立 `hb`。

### Data Races and Correct Synchronization

JLS §17.4.5 把数据竞争定义为：程序包含两个冲突访问，且二者之间没有 happens-before 定序。`volatile` 对数据竞争的影响要分两层看：

- 对同一个 volatile 变量的单次读/写，因为读能按 `so` 看到最近前驱写、且 volatile 访问自带顺序约束，通常不会出现普通字段那种「读到任意旧值」的重排行为；
- 但 `volatile` 不把整个代码块变成临界区。`count++` 的读与写是两次独立动作，两个线程的操作可以交错；`if (flag) doSomething()` 的判断与后续动作之间也可以被其他线程插入。

更实际地说：

- 单写多读的 volatile 标志是安全的；
- 多线程同时 `count++` 即使 `count` 是 volatile 也会丢更新；
- 一个线程写 volatile 标志、另一个线程读标志后访问多份相关数据时，必须保证这些数据的写都发生在 volatile 写之前（发布模式），并且发布之后不再无同步地修改它们。

### long, double, and References

JLS §17.7 对 64 位类型的规定需要准确记住：

- **volatile `long` / `volatile double`**：写和读始终是原子的；
- **引用**：写和读始终是原子的，无论实现是 32 位还是 64 位；
- **非 volatile `long` / `double`**：单次写可被看作两个 32 位半写，一个线程可能看到「高 32 位来自一次写、低 32 位来自另一次写」的混合值；JVM 可以选择原子实现，也可以拆分；
- **普通 `int`、`short` 等**：JLS 没有单独给出类似 §17.7 的例外，但 HotSpot 的访问层通常按平台原子宽度实现；写文档和并发代码时，不应依赖「小于 64 位就一定原子」这类未在语言规范中逐条承诺的推论。

因此：

```java
class LongBox {
    volatile long sequence;   // 64 位 volatile：读写原子 + 发布/获取语义
    long plainCounter;        // 非 volatile：在语言层面可能被拆分
}
```

如果需要在多个线程间共享 64 位值：

- 用 `volatile long`（需要发布/获取语义时）；
- 用 `AtomicLong` / `LongAdder`（需要原子更新时）；
- 用 `VarHandle` 的 `getOpaque` / `getAcquire` / `getVolatile` 等原子模式（需要精细控制时）；
- 用锁保护一组字段（需要复合不变式时）。

## The Safe Patterns

### Status Flag

`volatile` 最经典的用法是单写多读的状态标志：

```java
private volatile boolean running = true;

public void shutdown() {
    running = false;       // 写方发布状态
}

public boolean isRunning() {
    return running;        // 读方获取状态
}
```

适用条件：

1. **写入不依赖当前值**，或者只有一个线程负责写；
2. 变量不和其他状态变量构成必须同时成立的不变式；
3. 读方只根据该变量的值决定是否继续，不需要「读到标志后还能原子地修改另一个状态」。

如果状态由多个字段共同构成，例如：

```java
private volatile boolean connected;
private volatile int retryCount;   // 两个 volatile 也不构成原子快照
```

另一个线程可能读到 `connected=false` 与新 `retryCount` 的组合；需要原子读取整个状态时，应把状态封装进不可变对象并用 volatile 发布，或者用锁/原子引用。

### Safe Publication

volatile 写可以用来发布一个已经初始化完成的对象：

```java
class Config {
    final String host;
    final int port;
    final boolean tls;

    Config(String host, int port, boolean tls) {
        this.host = host;
        this.port = port;
        this.tls = tls;
    }
}

private volatile Config current;

void reload(Config next) {
    current = next;        // volatile 写，发布 next 的构造结果
}

Config snapshot() {
    return current;        // volatile 读，获取某个完整发布的 Config
}
```

这里能成立的关键是：

- `Config` 的字段在构造函数结束前写入，属于 volatile 写之前的动作；
- 读线程通过 volatile 读获取 `current`，`hb` 保证看到 `current` 指向对象的构造结果；
- 之后不再修改 `Config` 的字段（`final` 也提供额外冻结保护），所以不存在发布后的数据竞争。

如果 `Config` 的字段在发布后还会被修改：

```java
class MutableConfig {
    int timeout;           // 非 volatile
    boolean enabled;       // 非 volatile
}

private volatile MutableConfig config;

void updateTimeout(int t) {
    config.timeout = t;    // 发布后无同步修改：数据竞争
}
```

volatile 只保证读线程看到 `config` 引用指向哪个对象，以及发布之前已经完成的写入；它**不保护对象发布后的字段修改**。这种场景需要：

- 把 `MutableConfig` 做成真正不可变对象，每次修改创建新对象并 volatile 替换；
- 或者给字段加同步/原子类/`VarHandle`；
- 或者用锁保护整个读-改-写过程。

### Guarded Object and Read-Modify-Write

如果 volatile 变量用于「检查标志后做某件事」：

```java
if (ready) {
    consume(payload);      // payload 的写入必须发生在 ready = true 之前
}
```

要成立的前提是 `payload` 的所有写在 `ready = true`（volatile 写）之前完成，且 `ready` 变为 true 后不再无同步修改 `payload`。如果多个线程都执行：

```java
if (!initialized) {
    initialized = true;    // volatile 写，多个线程可能同时进入
    initialize();
}
```

这里「检查 — 写 — 初始化」不是原子的，两个线程可能都看到 `false` 并都进入；应使用 `AtomicBoolean.compareAndSet`、锁或只允许单线程初始化的机制（如类初始化、`VarHandle` CAS）。

## Double-Checked Locking

### Why Plain DCL Is Broken

双检锁的目标是：首次获取时加锁初始化，之后无锁快速返回。错误写法：

```java
class BrokenSingleton {
    private static BrokenSingleton instance;   // 缺少 volatile

    static BrokenSingleton getInstance() {
        if (instance == null) {
            synchronized (BrokenSingleton.class) {
                if (instance == null) {
                    instance = new BrokenSingleton();
                }
            }
        }
        return instance;
    }
}
```

`new BrokenSingleton()` 在概念上包含三步：

1. 分配对象内存；
2. 执行构造函数，写入实例字段；
3. 把对象引用写入 `instance`。

如果没有同步，编译器和处理器可以让另一个线程观察到「步骤 3 先于步骤 2 的效果可见」：线程 B 在第一次检查时看到 `instance != null`，于是跳过锁，返回一个构造函数尚未完成、字段仍是默认值的对象。这就是经典的「部分构造对象」问题。早期 JSR-133 之前的 JMM 也允许更多重排，导致 DCL 即使加 `volatile` 也不可靠；Java 5 之后 JMM 修复了 volatile 语义，**volatile DCL 才成为标准正确写法**。

### Correct Volatile DCL

```java
class Singleton {
    private static volatile Singleton instance;

    static Singleton getInstance() {
        Singleton local = instance;          // 第一次读，缓存到局部变量
        if (local == null) {
            synchronized (Singleton.class) {
                local = instance;
                if (local == null) {
                    local = new Singleton();
                    instance = local;        // volatile 写，发布构造完成的实例
                }
            }
        }
        return local;
    }
}
```

为什么正确：

- `instance = local` 是 volatile 写，之前构造函数中的所有字段写 happens-before 这次写；
- 另一个线程第一次读 `instance` 是 volatile 读，若读到非空引用，则由 `sw` 和传递性保证看到构造函数中的写入；
- 若读到 `null`，走加锁路径并在锁内再次检查；
- 使用局部变量 `local` 避免对 volatile 字段重复读取，也避免第一次读和返回之间的值变化导致返回不一致的值。

注意：这里 `instance` 不能省 `volatile`。即使某些平台/x86 在特定实现下可能看起来能工作，JMM 不保证非 volatile 发布不会重排；正确性必须按规范而不是按某个 JDK/CPU 的偶然表现判断。

### Holder Idiom

如果单例可以延迟到内部类加载时创建，更简单的写法是静态 holder：

```java
class HolderSingleton {
    private static class Holder {
        static final HolderSingleton INSTANCE = new HolderSingleton();
    }

    static HolderSingleton getInstance() {
        return Holder.INSTANCE;
    }
}
```

它依赖 JVM 的类初始化保证：

- 类的 `<clinit>` 执行时加初始化锁，JVM 保证类初始化只执行一次；
- 类初始化完成 happens-before 其他线程使用该类；
- `INSTANCE` 是 `static final`，构造完成后的引用安全发布。

与 volatile DCL 的区别：

- holder 只适用于 `static` 单例，不适用于实例字段；
- holder 的初始化发生在首次主动使用 `Holder` 时，粒度是整个类初始化；
- volatile DCL 更灵活，可用于实例字段、缓存槽位、可重置的延迟初始化等。

![volatile 双检锁与安全发布](./img/volatile-dcl-sketch.svg)
<p style="text-align: center;">图 2. 双检锁与安全发布：普通引用写允许发布先于构造字段可见，导致部分构造；volatile 写把构造写入与发布写通过 release/acquire 连接起来；静态 holder 则借助类初始化锁完成一次性安全发布。</p>

## From Source to Bytecode

### ACC_VOLATILE Field Flag

`volatile` 在 Java 源码和字节码中都不是一种独立的访问指令。JVMS §4.5 规定字段的 `access_flags` 可以带 `ACC_VOLATILE`（`0x0040`）；`final` 与 `volatile` 不能同时出现：

```text
private volatile boolean flag;
  descriptor: Z
  flags: (0x0042) ACC_PRIVATE, ACC_VOLATILE
```

字节码仍然是普通的 `getfield` / `putfield`（静态字段为 `getstatic` / `putstatic`）：

```java
class Flag {
    volatile boolean flag;

    void toggle() {
        flag = !flag;      // getfield + putfield，字段带 ACC_VOLATILE
    }

    boolean read() {
        return flag;       // getfield，字段带 ACC_VOLATILE
    }
}
```

`javac` 只负责把 `ACC_VOLATILE` 写进 `field_info`；解释器和 JIT 在执行字段访问时读取这个标志，再决定是否使用带序访问。

HotSpot 在类文件解析阶段校验字段修饰符（`classFileParser.cpp`）：

```cpp
const bool is_volatile = (flags & JVM_ACC_VOLATILE) != 0;
...
if (is_interface) {
    if (... || is_volatile || ...) {
        is_illegal = true;
    }
} else {
    if (has_illegal_visibility(flags) || (is_final && is_volatile)) {
        is_illegal = true;
    }
}
```

也就是说：

- 接口字段不能是 `volatile`（接口字段隐含 `public static final`）；
- 类字段不能同时是 `final` 和 `volatile`；
- 即使手工构造字节码带上冲突标志，HotSpot 也会在类解析时拒绝。

### Resolved Field Entry

解释器第一次解析字段引用时，会调用 `InterpreterRuntime::resolve_get_put`（`interpreterRuntime.cpp`）。解析结果写入常量池的 `ResolvedFieldEntry`，其中保存了字段是否 `volatile`：

```cpp
ResolvedFieldEntry* entry = pool->resolved_field_entry_at(field_index);
entry->set_flags(info.access_flags().is_final(), info.access_flags().is_volatile());
entry->fill_in(info.field_holder(), info.offset(),
               checked_cast<u2>(info.index()), checked_cast<u1>(state),
               static_cast<u1>(get_code), static_cast<u1>(put_code));
```

`ResolvedFieldEntry` 的注释直接标明标志位布局：

```cpp
u1 _flags;  // Flags: [0000|00|is_final|is_volatile]
```

这样后续执行 `getfield`/`putfield` 时，解释器不需要重新查找 `field_info`，直接根据 `entry->is_volatile()` 分支。

### Interpreter

以 JDK 25 的 Zero 解释器（`bytecodeInterpreter.cpp`）为例，读字段的字节码执行路径先检查 `entry->is_volatile()`：

- 非 volatile 且开启字节码重写时，可以改写为 `_fast_Xgetfield`；
- volatile 时不能改写为 fast 版本，而是走带 acquire 语义的字段访问：

```cpp
if (entry->is_volatile()) {
    if (support_IRIW_for_not_multiple_copy_atomic_cpu) {
        OrderAccess::fence();
    }
    switch (tos_type) {
        case itos:
            SET_STACK_INT(obj->int_field_acquire(field_offset), -1);
            break;
        case ltos:
            SET_STACK_LONG(obj->long_field_acquire(field_offset), 0);
            break;
        // ...
    }
}
```

写字段路径则使用 release 语义的 `*_field_put`：

```cpp
if (entry->is_volatile()) {
    obj->release_int_field_put(field_offset, STACK_INT(-1));
    ...
    OrderAccess::storeload();
}
```

这里能看到解释器实现的两个关键点：

1. volatile 读使用带 acquire 的字段访问，在支持 IRIW 问题的平台先补 `OrderAccess::fence()`；
2. volatile 写使用 release 字段写，并在其后补 `OrderAccess::storeload()`，使 volatile 写对后续 volatile 读满足顺序一致要求——等价于 `release_store_fence` 的语义。

模板解释器在 `TemplateTable` 的 x86 端口也有对应的 `is_volatile` 分支，但具体指令属于 CPU 端口实现；理解机制时抓住「解析阶段记录标志 → 执行阶段选择带序 load/store」即可。

### C1 Compiler

C1 在 `c1_LIRGenerator.cpp` 中处理字段访问。`do_LoadField` 和 `do_StoreField` 读取 `ciField::is_volatile()`，并构造 `DecoratorSet`：

```cpp
DecoratorSet decorators = IN_HEAP;
if (is_volatile) {
    decorators |= MO_SEQ_CST;
}
access_load_at(decorators, field_type, object, offset, result, info);
```

写路径对应：

```cpp
DecoratorSet decorators = IN_HEAP;
if (is_volatile) {
    decorators |= MO_SEQ_CST;
}
access_store_at(decorators, field_type, object, offset, value, info);
```

C1 源码中还保留了一段来自 `templateTable_i486.cpp` 的注释，解释为什么 volatile 周围需要屏障：

> All volatiles are serialized wrt to each other.
> A read cannot let unrelated NON-volatile memory refs that happen after the read float up to before the read.
> A volatile write cannot let unrelated NON-volatile memory refs that happen BEFORE the write float down to after the write.
> ... This final case is placed after volatile-stores although it could just as well go before volatile-loads.

实际实现上，C1 不手动在每条字节码前后插屏障，而是把 `MO_SEQ_CST` 交给后端的 `access_load_at`/`access_store_at`，由访问层统一生成。C1 的 `do_UnsafeGet`/`do_UnsafePut` 也在 `Unsafe` intrinsic 为 volatile 时加 `MO_SEQ_CST`；`GraphBuilder` 在写 volatile 字段时调用 `scope()->set_wrote_volatile()`，供构造器等特殊场景判断是否需要额外屏障。

### C2 Compiler

C2 的字段读写入口在 `opto/parse3.cpp`。`Parse::do_get_xxx` 和 `Parse::do_put_xxx` 对 volatile 字段同样映射到 `MO_SEQ_CST`：

```cpp
bool is_vol = field->is_volatile();
DecoratorSet decorators = IN_HEAP;
decorators |= is_vol ? MO_SEQ_CST : MO_UNORDERED;
Node* ld = access_load_at(obj, adr, adr_type, type, bt, decorators);
```

写路径：

```cpp
decorators |= is_vol ? MO_SEQ_CST : MO_UNORDERED;
access_store_at(obj, adr, adr_type, val, field_type, bt, decorators);
```

写 volatile 字段后，C2 记录 `set_wrote_volatile(true)`。这个标记用于 `parse1.cpp` 的构造函数退出逻辑：在 `support_IRIW_for_not_multiple_copy_atomic_cpu`（例如不保证多副本原子写的平台）上，若构造函数写过 volatile，则在对象初始化退出时插入 `MemBarStoreStore`（`UseStoreStoreForCtor` 控制是 StoreStore 还是 Release），防止构造期间的 volatile 写被重排到对象发布之后。主流 x86/aarch64 上，volatile 写本身的 `release_store_fence`/`MO_SEQ_CST` 已经提供所需顺序，因此通常不需要额外的构造函数屏障。

对于 `Unsafe` 与 `VarHandle` 的 intrinsic，C2 在 `opto/library_call.cpp` 中统一映射：

```cpp
DecoratorSet LibraryCallKit::mo_decorator_for_access_kind(AccessKind kind) {
  switch (kind) {
      case Relaxed:  return MO_UNORDERED;
      case Opaque:   return MO_RELAXED;
      case Acquire:  return MO_ACQUIRE;
      case Release:  return MO_RELEASE;
      case Volatile: return MO_SEQ_CST;
      default:       ShouldNotReachHere();
  }
}
```

所以 `Unsafe.getIntVolatile`、`VarHandle.getVolatile` 与 Java 字段 `getfield`/`putfield` 在 C2 中最终都汇合到同一个 `MO_SEQ_CST` 语义档位。

## HotSpot Access and Barriers

### MO_SEQ_CST in RawAccessBarrier

HotSpot 的访问装饰器在 `oops/accessDecorators.hpp` 中定义，并明确给出与 JMM 的对应关系：

```text
MO_UNORDERED is equivalent to JMM plain.
MO_RELAXED   is equivalent to JMM opaque.
MO_ACQUIRE   is equivalent to JMM acquire.
MO_RELEASE   is equivalent to JMM release.
MO_SEQ_CST   is equivalent to JMM volatile.
```

`MO_SEQ_CST` 的 load/store 在 `oops/accessBackend.inline.hpp` 中分派到 `Atomic` 原语：

```cpp
template <DecoratorSet decorators>
template <DecoratorSet ds, typename T>
inline T RawAccessBarrier<decorators>::load_internal(void* addr) {
  if (support_IRIW_for_not_multiple_copy_atomic_cpu) {
    OrderAccess::fence();
  }
  return Atomic::load_acquire(reinterpret_cast<const volatile T*>(addr));
}

template <DecoratorSet decorators>
template <DecoratorSet ds, typename T>
inline void RawAccessBarrier<decorators>::store_internal(void* addr, T value) {
  Atomic::release_store_fence(reinterpret_cast<volatile T*>(addr), value);
}
```

对照其它档位：

| 装饰器 | load 实现 | store 实现 |
| --- | --- | --- |
| `MO_UNORDERED` | 普通访问 | 普通访问 |
| `MO_RELAXED` | `Atomic::load` | `Atomic::store` |
| `MO_ACQUIRE` | `Atomic::load_acquire` | 不适用 |
| `MO_RELEASE` | 不适用 | `Atomic::release_store` |
| `MO_SEQ_CST` | 必要时 `OrderAccess::fence()` + `Atomic::load_acquire` | `Atomic::release_store_fence` |

两点容易忽略：

1. `MO_SEQ_CST` 读并不是在所有平台都无条件 `fence()`；只有当 `support_IRIW_for_not_multiple_copy_atomic_cpu` 为真（典型是某些不完全支持多副本原子写的平台）时，才在读前补完整 `fence()`；
2. `MO_SEQ_CST` 写使用 `release_store_fence`，而 `MO_RELEASE` 使用更轻的 `release_store`；volatile 的「顺序一致」要求体现在 `_fence` 后缀上。

`support_IRIW_for_not_multiple_copy_atomic_cpu` 对应的是 IRIW（Independent Reads of Independent Writes）模式：两个线程分别写两个独立变量，两个读线程以相反顺序观察这两个写。对没有多副本原子性的平台，需要在 volatile 读前额外加 `fence()`，避免两个读者看到相互矛盾的写顺序。它也是为什么 volatile 的读在某些架构上比 acquire 读更贵。

### Atomic、OrderAccess 与架构差异

`Atomic::load_acquire` 和 `Atomic::release_store_fence` 的具体实现由平台端口完成；`runtime/orderAccess.hpp` 给出了屏障抽象和典型架构对照：

```text
                       Constraint     x86          sparc TSO          ppc
---------------------------------------------------------------------------
fence                 LoadStore  |   lock         membar #StoreLoad  sync
                      StoreStore |   addl 0,(sp)
                      LoadLoad   |
                      StoreLoad
release               LoadStore  |                                   lwsync
                      StoreStore
acquire               LoadLoad   |                                   lwsync
                      LoadStore
release_store                        <store>      <store>            lwsync
                                                                      <store>
release_store_fence                  xchg         <store>            lwsync
                                                   membar #StoreLoad  <store>
                                                               sync
load_acquire                         <load>       <load>             <load>
                                                                      lwsync
```

这张表把 `MO_SEQ_CST` 的两条路径解释得很清楚：

- **volatile 读（load_acquire）**：在 x86/sparc 上是普通 `<load>`；在 ppc 上需要额外的 `lwsync`；
- **volatile 写（release_store_fence）**：在 x86 上是 `xchg`（带隐式 lock 的原子交换，同时起到 StoreLoad 屏障作用）；sparc 上是 `<store>` + `membar #StoreLoad`；ppc 上是 `lwsync` + `<store>` + `sync`；
- **完整 `fence`**：x86 使用 `lock; addl $0,0(%rsp)`（`OrderAccess` 的 bsd_x86 实现注释说明 `mfence` 有时更贵），sparc 使用 `membar #StoreLoad`，ppc 使用 `sync`。

JDK 25 的 `bsd_x86` 实现中：

```cpp
inline void OrderAccess::loadload()   { compiler_barrier(); }
inline void OrderAccess::storestore() { compiler_barrier(); }
inline void OrderAccess::loadstore()  { compiler_barrier(); }
inline void OrderAccess::acquire()    { compiler_barrier(); }
inline void OrderAccess::release()    { compiler_barrier(); }

inline void OrderAccess::fence() {
  // always use locked addl since mfence is sometimes expensive
  __asm__ volatile("lock; addl $0,0(%%rsp)" : : : "cc", "memory");
  compiler_barrier();
}
```

x86 是 TSO（Total Store Order）模型：load-load、load-store、store-store 由硬件保证顺序，只有 store-load 可能因写缓冲而发生重排，因此前三种和 acquire/release 只需要编译器屏障；真正需要硬件屏障的 `fence` 和 `release_store_fence`（`xchg`）才支付较重的代价。

aarch64 是弱内存模型，不能依赖 TSO。JDK 25 的 `bsd_aarch64` 端口把 `OrderAccess::acquire()` 实现为 `__atomic_thread_fence(__ATOMIC_ACQUIRE)`，`release()` 实现为 `__atomic_thread_fence(__ATOMIC_RELEASE)`，`fence()` 实现为 `__sync_synchronize()`，`loadload`/`loadstore` 走 acquire，`storestore` 走 release；`Atomic::load_acquire` / `release_store_fence` 再由 aarch64 专用原子头文件提供。因此同一条 Java volatile 语句在 x86 和 aarch64 上对应的指令数量与成本可能明显不同，但可观察的 JMM 语义必须一致。

还要区分「缓存一致性」与「内存序」：

- 现代 CPU 的缓存一致协议（MESI 等）保证同一地址的多个副本最终一致；
- `OrderAccess` 头文件明确说 `cache coherency and memory ordering are orthogonal concepts`；
- x86 TSO 允许 store-load 重排，不是因为缓存不一致，而是因为写缓冲延迟提交；
- volatile 不是「把对象从缓存刷到主存」；它约束的是编译器/处理器的访问顺序，并由具体平台的 `load_acquire`/`release_store_fence`/`fence` 指令实现。

![volatile 从字节码到屏障的降级链](./img/volatile-lowering-sketch.svg)
<p style="text-align: center;">图 3. volatile 从源码到屏障的降级链：字段标志 ACC_VOLATILE 经 ResolvedFieldEntry 进入解释器、C1、C2；C1/C2 统一映射为 MO_SEQ_CST，再经 RawAccessBarrier 落到 Atomic 与 OrderAccess 的架构实现。</p>

![volatile 在 x86 与 aarch64 上的屏障差异](./img/volatile-architectures-sketch.svg)
<p style="text-align: center;">图 4. volatile 在不同架构上的实现差异：x86 的 TSO 让 load_acquire 只需普通 load，release_store_fence 使用 xchg；aarch64 弱内存模型则需要独立的 acquire/release/full fence；OrderAccess 的四种屏障和 fence 为各端口提供统一抽象。</p>

### C++ volatile Is Not Java volatile

HotSpot 本身是 C++ 代码，需要避免把 C++ 的 `volatile` 与 Java 的 `volatile` 混为一谈。`runtime/orderAccess.hpp` 专门说明：

- C++ `volatile` 只防止**编译器**重排 volatile 访问，对非 volatile 访问与 volatile 访问之间的重排没有完整定义，也不能阻止硬件重排；
- Java volatile 需要顺序一致语义，因此 HotSpot 内部不用普通 C++ `volatile` 实现 Java volatile，而是用 `MO_SEQ_CST` + `Atomic`/`OrderAccess`；
- `accessBackend.hpp` 中，如果传入的 C++ 指针类型本身是 `volatile T*` 且没有显式内存序装饰器，`RawAccess` 会默认选择 `MO_RELAXED`（C++ volatile 访问被视为原子、但不提供 acquire/release）；这只是对 C++ volatile 指针的默认处理，不等于 Java volatile 语义。

`Unsafe` 的实现中能看到这个区别：`MemoryAccess::addr()` 返回 `volatile T*`，用于防止编译器把普通 `Unsafe.get`/`put` 的访问与 `doing_unsafe_access` 检查重排；而 `get_volatile`/`put_volatile` 显式使用 `RawAccess<MO_SEQ_CST>`：

```cpp
T get_volatile() {
    GuardUnsafeAccess guard(_thread);
    volatile T ret = RawAccess<MO_SEQ_CST>::load(addr());
    return normalize_for_read(ret);
}

void put_volatile(T x) {
    GuardUnsafeAccess guard(_thread);
    RawAccess<MO_SEQ_CST>::store(addr(), normalize_for_write(x));
}
```

### Unsafe and VarHandle

`Unsafe.getIntVolatile`/`putIntVolatile` 等原生方法最终由 `unsafe.cpp` 的 `MemoryAccess` 实现，读走 `RawAccess<MO_SEQ_CST>::load`，写走 `RawAccess<MO_SEQ_CST>::store`。对应地，`VarHandle` 的字段访问模板 `X-VarHandle.java.template` 中：

```java
static $type$ getVolatile(VarHandle ob, Object holder) {
    FieldInstanceReadOnly handle = (FieldInstanceReadOnly)ob;
    return UNSAFE.get$Type$Volatile(Objects.requireNonNull(handle.receiverType.cast(holder)),
                                    handle.fieldOffset);
}
```

`setVolatile` 同样转调 `UNSAFE.put$Type$Volatile`。因此 `VarHandle.getVolatile`/`setVolatile` 的内存语义与 `volatile` 字段访问一致；`getOpaque`/`setOpaque` 对应 `MO_RELAXED`，`getAcquire`/`setRelease` 对应 `MO_ACQUIRE`/`MO_RELEASE`。这也带来一个容易踩的坑：

> `VarHandle` 的访问模式会**覆盖字段声明处的内存语义**。即使字段声明为 `volatile`，通过 `VarHandle.get`/`set` 访问时按 plain 语义执行；反之，普通字段也可以通过 `VarHandle.getVolatile`/`setVolatile` 获得 volatile 语义。`VarHandle.java` 的文档明确写道：access modes override any memory ordering effects specified at the declaration site。

## JDK 25 Case Studies

### Thread Interrupt Flag

JDK 25 的 `Thread.java` 中中断状态是一个 volatile 字段：

```java
volatile boolean interrupted;
```

`interrupt()` 先写标志，再通知 VM/阻塞器：

```java
public void interrupt() {
    // Setting the interrupt status must be done before reading nioBlocker.
    interrupted = true;
    interrupt0();  // inform VM of interrupt
    ...
}
```

`isInterrupted()` 直接返回该字段：

```java
public boolean isInterrupted() {
    return interrupted;
}
```

`getAndClearInterrupt()` 先读标志，再在需要时清除：

```java
boolean getAndClearInterrupt() {
    boolean oldValue = interrupted;
    // We may have been interrupted the moment after we read the field,
    // so only clear the field if we saw that it was set and will return
    // true; otherwise we could lose an interrupt.
    if (oldValue) {
        interrupted = false;
        clearInterruptEvent();
    }
    return oldValue;
}
```

这里 volatile 的作用有两层：

- 中断状态本身由 `interrupt()` 写、`isInterrupted()`/中断检测路径读，是典型的单写/多读状态标志；
- `interrupted = true` 放在 `interrupt0()` 之前，保证 VM 或阻塞器观察到中断请求时，Java 层的中断状态已经可见，符合 `interrupt()` 与中断检测之间的 happens-before 规则。

代码注释也说明，读取 `interrupted` 之后再清除时必须小心：如果读时为 `false`，不能写回 `false`，否则可能把「读之后、写回之前」发生的新中断抹掉；volatile 保证状态的可见性，但**不自动让「读-判断-写」变成原子操作**，所以实现需要按状态值分支，避免覆盖新中断。

### FutureTask State

`FutureTask` 是另一个值得看的例子。JDK 25 中它不再使用 AQS，而是用 `volatile int state` 加 `VarHandle` 原子更新与 Treiber stack：

```java
private volatile int state;
private Object outcome; // non-volatile, protected by state reads/writes

protected void set(V v) {
    if (STATE.compareAndSet(this, NEW, COMPLETING)) {
        outcome = v;
        STATE.setRelease(this, NORMAL); // final state
        finishCompletion();
    }
}

public V get() throws InterruptedException, ExecutionException {
    int s = state;
    if (s <= COMPLETING)
        s = awaitDone(false, 0L);
    return report(s);
}
```

这里的发布链是：

- `outcome` 是普通字段，写入前先以 CAS 抢占 `COMPLETING` 状态；
- 写入 `outcome` 之后用 `STATE.setRelease(this, NORMAL)` 做 release 发布；
- 读线程先读 `volatile` 的 `state`，确认完成后再普通读 `outcome`。

注意它没有把 `outcome` 声明为 `volatile`：结果数据由状态字段的发布/读取保护，属于搭便车（piggybacking）。同时它也说明现代 JDK 库并不总是用最重的 `setVolatile`；在只需要 release 发布、读侧已经有 acquire 语义时，可以用 `VarHandle.setRelease` 获得更轻的发布路径。JMM 中相关的公开语义与 `FutureTask` 的完整分析见 [JMM](/docs/CS/Java/JDK/Concurrency/JMM.md)。

## Examples

### Correct Message Passing

```java
class Message {
    int payload;               // 普通字段
    volatile boolean ready;    // 发布标志

    void publish(int value) {
        payload = value;       // 必须在 ready = true 之前
        ready = true;          // volatile 写
    }

    int consume() {
        if (!ready) {
            return -1;
        }
        return payload;        // 保证看到 publish 写入的 payload
    }
}
```

成立条件：

- 只有一个线程调用 `publish`，且 `ready` 从 false 变成 true 后不再改回 false；
- `payload` 在 `ready = true` 之后不再被修改；
- 如果多个线程同时发布不同 `payload`，需要锁或把状态封装进不可变对象。

### Broken Counter

```java
class Counter {
    volatile int count = 0;

    void increment() {
        count++;               // 读、加、写不是原子的
    }
}
```

两个线程各执行一次 `increment`，可能交错为：

1. T1 读 `count = 0`；
2. T2 读 `count = 0`；
3. T1 写 `count = 1`；
4. T2 写 `count = 1`。

尽管每次读/写都是 volatile 且可见，最终结果仍是 `1`。修复方式：

```java
private final AtomicInteger count = new AtomicInteger();

void increment() {
    count.incrementAndGet();
}
```

或者用 `VarHandle` 的 `getAndAdd`，或者用 `synchronized` 包住整个方法。

### Broken DCL

```java
class BrokenDcl {
    private static BrokenDcl instance;   // 没有 volatile

    static BrokenDcl get() {
        if (instance == null) {
            synchronized (BrokenDcl.class) {
                if (instance == null) {
                    instance = new BrokenDcl();
                }
            }
        }
        return instance;
    }
}
```

修复：把 `instance` 声明为 `volatile`，并把第一次读缓存到局部变量；或者使用静态 holder（若允许 `static` 单例）。

### Volatile Reference to Mutable Object

```java
class Snapshot {
    int timeout;
    boolean enabled;
}

class Service {
    private volatile Snapshot snapshot = new Snapshot();

    Snapshot get() {
        return snapshot;
    }

    void update(int timeout, boolean enabled) {
        Snapshot s = snapshot;
        s.timeout = timeout;       // 修改已发布对象：与读线程数据竞争
        s.enabled = enabled;
        snapshot = s;
    }
}
```

即使 `snapshot` 是 volatile，读线程拿到引用后读取 `timeout`/`enabled` 时，`update` 可能正在写同一个对象；volatile 不保护对象内部字段。正确方式是每次构造新的不可变 `Snapshot` 并整体替换：

```java
final class Snapshot {
    final int timeout;
    final boolean enabled;

    Snapshot(int timeout, boolean enabled) {
        this.timeout = timeout;
        this.enabled = enabled;
    }
}

volatile Snapshot snapshot = new Snapshot(0, false);

void update(int timeout, boolean enabled) {
    snapshot = new Snapshot(timeout, enabled);   // 整体发布新快照
}
```

注意：`final` 字段在 `Snapshot` 构造完成后也提供 freeze 保证；即使不通过 `volatile` 引用发布，只要对象构造完成后才发布且无 `this` 逃逸，`final` 字段也有安全保证；但 `volatile` 引用还能保证读线程及时看到新快照引用。

### Volatile Array Trap

```java
volatile int[] values = new int[10];

void update(int index, int value) {
    values[index] = value;     // 元素写入不是 volatile
}
```

`volatile` 修饰的是数组引用 `values`，不是数组元素。`values[index]` 是普通读写，多个线程并发修改同一元素会产生数据竞争。需要 volatile 元素语义时：

- 使用 `AtomicIntegerArray` / `AtomicLongArray`；
- 用 `VarHandle` 的数组视图并提供 volatile 模式；
- 或者用锁保护数组访问。

## Pitfalls

1. **把 `volatile` 当锁用**。它不互斥，不建立临界区；`check-then-act`、读-改-写、多个变量组合都必须用锁、CAS 或不可变快照。
2. **以为 `volatile` 保证 `count++` 原子**。`count++` 是读、加、写三次动作；volatile 只保证单次读和单次写各自原子且可见。
3. **以为多个 volatile 字段能形成原子快照**。`a`、`b` 都是 volatile，读线程仍可能看到 `a` 的新值和 `b` 的旧值；需要把状态封装进不可变对象一次发布，或者加锁。
4. **以为 volatile 引用让对象深度不可变**。volatile 引用只发布引用；发布后对对象内部字段的无同步修改仍然是数据竞争。
5. **以为 volatile 数组让元素也 volatile**。数组引用是 volatile，元素访问是普通访问；并发更新元素需原子数组或 `VarHandle`。
6. **忽略 `final` 与 `volatile` 互斥**。JLS 禁止二者同时修饰字段；`final` 的安全发布靠 freeze，`volatile` 靠同步边，不能混用修饰同一个字段。
7. **用旧版 HotSpot 的「只在校验写后插 StoreLoad」理解 JDK 25**。JDK 25 通过 `MO_SEQ_CST` 同时约束读/写，load 走 `load_acquire`（必要时加 `fence`），store 走 `release_store_fence`；具体指令由架构决定。
8. **把缓存一致性当成 volatile 的语义**。MESI 保证同一地址缓存副本一致；volatile 约束的是跨地址访问顺序与 happens-before；`OrderAccess` 注释明确说二者正交。
9. **把 C++ `volatile` 和 Java `volatile` 混为一谈**。C++ `volatile` 不是线程同步原语；HotSpot 中 C++ volatile 指针在 Access 层默认只映射到 `MO_RELAXED`，Java volatile 显式走 `MO_SEQ_CST`。
10. **以为 `VarHandle` 会继承字段声明的 volatile 语义**。`VarHandle.get`/`set` 是 plain，字段本身声明为 volatile 也会被访问模式覆盖；必须显式使用 `getVolatile`/`setVolatile` 或对应的 acquire/release 模式。
11. **用 volatile 做「只初始化一次」而忽略并发检查**。`if (!initialized) { initialized = true; initialize(); }` 会多线程同时进入；应使用 `AtomicBoolean.compareAndSet`、类初始化或锁。
12. **对非 volatile 的 64 位 long/double 掉以轻心**。JLS §17.7 允许非 volatile long/double 写被拆成两个 32 位写；共享时用 volatile、`AtomicLong` 或锁。

## Summary

- `volatile` 的核心是 JLS §17.4 的一条同步边：volatile 写 synchronizes-with 后续对同一变量的 volatile 读；由此经 `po`、`sw` 与传递闭包建立 `hb`。
- volatile 读写是同步动作，进入 `so` 全序；volatile 读看到 `so` 中最近前驱写。它保证单次读写原子性（包括 `long`/`double`/引用）与前后动作顺序，但不提供互斥、复合操作原子性、多变量不变式或对象深度不可变。
- JLS §8.3.1.4 的 `i/j` 例子说明 volatile 能防止跨字段更新被观察到逆序，但不保证一次读取多个 volatile 变量的原子快照；`i++` 仍不是原子操作。
- 字节码层面没有特殊的 volatile 指令：字段带 `ACC_VOLATILE`（`0x0040`），`getfield`/`putfield` 仍是普通访问。HotSpot 在类解析时校验 `final`/`volatile` 冲突，并把标志写入 `ResolvedFieldEntry`，供解释器/C1/C2 分支。
- JDK 25 的 C1/C2 把 volatile 字段访问映射为 `MO_SEQ_CST`；`RawAccessBarrier` 的 `MO_SEQ_CST` load 使用 `Atomic::load_acquire`（IRIW 平台先补 `fence`），store 使用 `Atomic::release_store_fence`；`Unsafe.getXVolatile`/`VarHandle.getVolatile` 同样落到 `MO_SEQ_CST`。
- 架构实现上，x86 TSO 下 `load_acquire` 是普通 load，`release_store_fence` 是 `xchg`，`fence` 是 `lock; addl`；aarch64 使用显式 acquire/release/full fence。具体指令由 CPU 端口决定，JMM 语义跨架构一致。
- 双检锁必须给 `instance` 加 `volatile`（或改用静态 holder/类初始化）；volatile 引用发布可变对象不会自动保护对象内部字段；`Thread.interrupted` 与 JDK 25 `FutureTask` 展示了 JDK 内部如何把 volatile 与 `VarHandle` release/acquire 结合使用。

## Links

- [JMM](/docs/CS/Java/JDK/Concurrency/JMM.md)
- [VarHandle](/docs/CS/Java/JDK/Concurrency/VarHandle.md)
- [Atomic](/docs/CS/Java/JDK/Concurrency/Atomic.md)
- [synchronized](/docs/CS/Java/JDK/Concurrency/synchronized.md)
- [Concurrency](/docs/CS/Java/JDK/Concurrency/Concurrency.md)
- [Thread](/docs/CS/Java/JDK/Concurrency/Thread.md)
- [Future](/docs/CS/Java/JDK/Concurrency/Future.md)

## References

1. [JLS SE 25, Chapter 17: Threads and Locks](https://docs.oracle.com/javase/specs/jls/se25/html/jls-17.html)
2. [JLS SE 25 §8.3.1.4: volatile Fields](https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.3.1.4)
3. [JLS SE 25 §17.4: Memory Model](https://docs.oracle.com/javase/specs/jls/se25/html/jls-17.html#jls-17.4)
4. [JLS SE 25 §17.7: Non-Atomic Treatment of double and long](https://docs.oracle.com/javase/specs/jls/se25/html/jls-17.html#jls-17.7)
5. [JVMS SE 25 §4.5: Fields](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-4.html#jvms-4.5)
6. [JSR 133: Java Memory Model and Thread Specification Revision](https://jcp.org/en/jsr/detail?id=133)
7. [The "Double-Checked Locking is Broken" Declaration](https://www.cs.umd.edu/~pugh/java/memoryModel/DoubleCheckedLocking.html)
8. [JEP 193: Variable Handles](https://openjdk.org/jeps/193)