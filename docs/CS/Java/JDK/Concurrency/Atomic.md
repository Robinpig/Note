## Introduction

`java.util.concurrent.atomic` 是一组**以单个变量为粒度提供无锁原子更新**的类。它们把 `volatile` 的可见性语义扩展为原子条件更新：读取当前值、与期望值比较、相等才写入新值，这一整套“检查 + 更新”对外表现为一个不可分割的操作。

最常用的形式是 CAS：

```java
boolean compareAndSet(V expectedValue, V updateValue);
```

若变量当前持有 `expectedValue`，就以原子方式设置为 `updateValue` 并返回 `true`；否则不修改并返回 `false`。原子类同时提供无条件读写、读取并设置、读取并累加、函数式更新等 API。

几个先要校准的事实：

- **原子类只保证“单个变量”的原子性**，不是把多个操作组合成事务。两个 `AtomicInteger` 分别自增，中间仍可能被其他线程观察到不一致；跨变量不变式要用锁、不可变快照发布或 `VarHandle` 的版本化引用。
- **实现不全是同一种底座**。JDK 25 中 `AtomicInteger`/`AtomicLong` 仍使用 `jdk.internal.misc.Unsafe`，`AtomicBoolean`/`AtomicReference`、数组原子类、`AtomicStampedReference`/`AtomicMarkableReference`、`Striped64` 家族已经使用 `VarHandle`；不能沿用旧资料“原子类全部 VarHandle 化”或“全部还是 Unsafe”的笼统说法。
- **CAS 比较的是值或引用身份，不是 `equals`**。`AtomicInteger`/`AtomicLong` 比较 `int`/`long` 数值；`AtomicReference` 比较对象引用是否同一（`==`）。两个内容相等但不同实例的对象，在 `AtomicReference.compareAndSet` 眼里并不相等。
- **原子类不是 `Integer`/`Long` 的替代品**：它们继承 `Number` 以便统一数值访问，但不定义 `equals`、`hashCode`、`compareTo`，因为值预期会被修改，不适合作为哈希表键。
- **高竞争计数不要默认用 `AtomicLong`**：`LongAdder`/`LongAccumulator` 通过 `base + Cell[]` 把热点分散到多个槽位，换取高并发更新吞吐，代价是 `sum()` 不是原子快照、占用更多空间。

![Atomic 家族：实现底座与内存访问模式](./img/atomic-architecture-sketch.svg)

<p style="text-align: center;">图 1. Atomic 家族：实现底座与内存访问模式：左侧按单值、数组、带标签引用、高竞争累加器与字段更新器列出代表类及 JDK 25 的实现底座（AtomicInteger/AtomicLong 与 FieldUpdater 仍用 Unsafe，AtomicBoolean/AtomicReference/数组/Stamped/Markable/Striped64 已用 VarHandle）；右侧列出 get/set、lazySet/setRelease、acquire/release、opaque、plain 与 CAS/weak CAS 的语义档位；底部对比 AtomicLong 单点强一致、LongAdder 分片弱快照和 Array/Updater/VarHandle 三种选型</p>

### Family Overview

可以把原子类按“状态形状”分成五组：

| 分组 | 代表类 | 状态放在哪 | 典型用途 |
| :-- | :-- | :-- | :-- |
| 单值标量 | `AtomicInteger`、`AtomicLong`、`AtomicBoolean` | 实例内一个 `volatile` 字段 | 计数器、状态位、序列号 |
| 单值引用 | `AtomicReference<V>` | 实例内一个 `volatile V` | 无锁栈/链表头、不可变快照发布 |
| 数组元素 | `AtomicIntegerArray`、`AtomicLongArray`、`AtomicReferenceArray<E>` | 内部 `final` 数组 + 元素 `VarHandle` | 分段计数、按槽位更新 |
| 带标签引用 | `AtomicStampedReference<V>`、`AtomicMarkableReference<V>` | 一个 `volatile Pair`（ref + stamp/mark） | 解决 ABA、逻辑删除标记 |
| 高竞争累加 | `LongAdder`、`LongAccumulator`、`DoubleAdder`、`DoubleAccumulator` | 父类 `Striped64` 的 `base` + `Cell[]` | 统计计数、直方图、可合并聚合 |

此外还有三组“辅助工具”：

- **Field Updater**：`AtomicIntegerFieldUpdater`、`AtomicLongFieldUpdater`、`AtomicReferenceFieldUpdater`，对已有类的 `volatile` 字段做反射式原子更新，省去包装对象。
- **`VarHandle`**：JDK 9 起公开的底层变量访问 API，原子类的许多语义直接以 `VarHandle` 的访问模式定义；新版原子类内部也改用 `VarHandle` 实现。
- **`LongAccumulator` / `DoubleAccumulator`**：把 `LongAdder`/`DoubleAdder` 的“加法”推广为任意二元累积函数。

## Memory Effects

原子类的 Javadoc 在 JDK 9 之后统一改用 `VarHandle` 的访问模式来描述内存效果，而不是只说“和 volatile 一样”。理解这几档语义，才能判断什么时候该用 `lazySet`、什么时候必须 `compareAndSet`。

### Access Modes

| API / 方法族 | 对应访问模式 | 可见性与重排语义 | 何时使用 |
| :-- | :-- | :-- | :-- |
| `get()` / `set()` | `getVolatile` / `setVolatile` | 完全 volatile 语义：保证可见性并禁止相应重排 | 默认读写 |
| `lazySet(v)` | `setRelease` | release 写：之前的读写不能排到它之后；后续读写可以排到它之前 | 发布后不再立即读取、只需最终可见 |
| `getAcquire()` | `getAcquire` | acquire 读：之后的读写不能排到它之前 | 与 release 写配对发布数据 |
| `setRelease(v)` | `setRelease` | 同上，release 写 | 与 acquire 读配对 |
| `getOpaque()` / `setOpaque(v)` | opaque | 保证对该变量的原子访问与一致性，但不建立线程间 happens-before 顺序 | 只需要“不会撕裂/不会看到旧缓存”的统计或提示 |
| `getPlain()` / `setPlain(v)` | plain | 普通非 volatile 语义，没有同步排序保证 | 仅在单线程或外部已同步时使用 |
| `compareAndSet`、`getAndSet`、`getAndAdd`、`getAndIncrement`、`compareAndExchange` | volatile 读 + volatile 写（原子读改写） | 原子读-比较-写/读-改写的完整内存效果 | 需要原子性与可见性的主路径 |
| `weakCompareAndSetPlain/Acquire/Release/Volatile` | weak CAS 对应档位 | 与对应普通访问类似的内存序，但允许虚假失败 | 重试循环、性能敏感路径 |

几个容易混淆的点：

- **`lazySet` 不是“延迟执行 set”**。它在 JDK 25 的原子类中就是 `setRelease`：例如 `AtomicInteger.lazySet` 调用 `U.putIntRelease(this, VALUE, newValue)`，`AtomicReference.lazySet` 调用 `VALUE.setRelease(this, newValue)`。它不保证调用后立刻对另一个线程可见，但保证本次写之前的普通写/读不会被重排到它之后；如果后续读方没有 acquire 配对，不能把 `lazySet` 当成“更便宜的 volatile 写”用于同步发布。
- **`getAcquire`/`setRelease` 可以组成发布-获取对**：写方设置数据后 `setRelease(flag, true)`，读方看到 `getAcquire(flag) == true` 后再读数据，数据写对读方可见。这比完整 volatile 序弱，但足够标准的“先写数据、再发布标志”模式。
- **`getOpaque`/`setOpaque` 不建立 happens-before**：不同变量之间的读写仍可重排；它只对“这个变量自身”提供原子性和一致性，适合不用于控制其他变量访问的统计值。
- **`weakCompareAndSet` 的旧重载在 JDK 25 已退化为 Plain 语义并被标记 `@Deprecated(since="9")`**：`AtomicInteger.weakCompareAndSet` 的源码直接调用 `U.weakCompareAndSetIntPlain(...)`；`AtomicReference.weakCompareAndSet` 调用 `VALUE.weakCompareAndSetPlain(...)`。要带 volatile 语义的弱 CAS，必须显式写 `weakCompareAndSetVolatile`。这是旧资料最容易讲错的一处。
- **虚假失败**：弱 CAS 即使当前值仍等于 `expected` 也可能返回 `false`；因此它只适合本来就在循环里重试的更新函数，不能用来实现“只执行一次”的初始化栅栏（除非你能接受它成功时建立的内存序并正确处理失败）。

### CAS and Read-Modify-Write

一次 `compareAndSet(expected, update)` 的逻辑可以理解为：

1. 读变量当前值 `v`；
2. 比较 `v` 与 `expected`；
3. 若相等，把变量写成 `update`，返回成功；若不等，不修改，返回失败。

第 2、3 步必须是**原子的**：其他线程只能观察到更新前或更新后的值，不能插入到“比较成功”和“写入完成”之间。CAS 的成功瞬间就是这次更新的线性化点；`getAndSet`、`getAndAdd`、`getAndIncrement` 也一样，都是单变量的原子读改写。

硬件与运行时层面：

- `Unsafe.compareAndSetInt/Long/Object` 和 `getAndAddInt/Long` 等在 HotSpot 中是 intrinsic（内建实现），编译后落到处理器原子指令。x86 上常见的 CAS 形态是带 `lock` 前缀的 `cmpxchg`，原子加是 `lock xadd`；ARM 等平台使用 `ldxr/stxr` 或 `cas` 一类原子序列。
- `getAndIncrement()` 等自增方法并不是 Java 层面“读、加一、CAS”三步循环，而是直接调用 `U.getAndAddInt(this, VALUE, 1)`；失败重试由硬件/运行时原子指令完成，方法返回旧值。
- CAS 失败时不会阻塞线程，但会带来重试成本；高并发下大量线程在同一地址上空转会导致缓存行失效风暴（cache line ping-pong），这正是 `LongAdder` 要解决的问题。
- 原子类在无法用硬件原子指令的平台上可能使用内部锁实现；因此 Javadoc 只说“通常无锁/无阻塞”，不绝对承诺所有平台 lock-free。

## AtomicInteger

`AtomicInteger` 继承 `Number`、实现 `Serializable`，内部只有一个 `volatile int value` 和一个静态的 `Unsafe` 偏移量。

### Fields and Unsafe Implementation

JDK 25 源码：

```java
public class AtomicInteger extends Number implements java.io.Serializable {
    private static final long serialVersionUID = 6214790243416807050L;

    /*
     * This class intended to be implemented using VarHandles, but there
     * are unresolved cyclic startup dependencies.
     */
    private static final Unsafe U = Unsafe.getUnsafe();
    private static final long VALUE
        = U.objectFieldOffset(AtomicInteger.class, "value");

    /** @serial */
    private volatile int value;

    public AtomicInteger(int initialValue) {
        value = initialValue;
    }

    public AtomicInteger() {
    }
}
```

要点：

- **类注释解释了为什么仍用 Unsafe**：本来计划用 `VarHandle` 实现，但 `java.util.concurrent.atomic` 与 `java.lang.invoke` 之间有启动期循环依赖未解决。因此不能仅凭 API 表面或“JDK 9 引入 VarHandle”就推断 `AtomicInteger` 已改用 `VarHandle`。
- **`value` 是 `volatile`**：`get()` 直接 `return value`，`set(int)` 直接 `value = newValue`，编译器会按 volatile 读/写语义生成访问；而 CAS/getAndAdd 则通过 `U` 和偏移量 `VALUE` 直接操作字段。
- **字段偏移量只求一次**：静态初始化时 `U.objectFieldOffset(AtomicInteger.class, "value")`，后续每次原子操作只传偏移量，不反射查找，也不使用 `Field.set/get`。
- **没有 `equals`/`hashCode`/`compareTo`**：和 `Integer` 不同，`AtomicInteger` 是可变的；`toString()` 只是当前值的 `Integer.toString(get())`。

核心读写 API：

```java
public final int get() {
    return value;
}

public final void set(int newValue) {
    value = newValue;
}

public final void lazySet(int newValue) {
    U.putIntRelease(this, VALUE, newValue);
}

public final int getAndSet(int newValue) {
    return U.getAndSetInt(this, VALUE, newValue);
}

public final boolean compareAndSet(int expectedValue, int newValue) {
    return U.compareAndSetInt(this, VALUE, expectedValue, newValue);
}

public final int getAndIncrement() {
    return U.getAndAddInt(this, VALUE, 1);
}

public final int incrementAndGet() {
    return U.getAndAddInt(this, VALUE, 1) + 1;
}
```

方法返回值的区别：

| 方法 | 返回什么 | 说明 |
| :-- | :-- | :-- |
| `getAndSet(x)` | 修改前的旧值 | 原子地把值设为 `x` |
| `compareAndSet(e, x)` | 是否成功 | 失败时不知道当前值，需要重新 `get()` |
| `compareAndExchange(e, x)` | witness 值 | 成功时等于 `e`；失败时是失败瞬间读到的值 |
| `getAndAdd(d)` / `getAndIncrement()` | 修改前的旧值 | 直接由 `U.getAndAddInt` 实现 |
| `addAndGet(d)` / `incrementAndGet()` | 修改后的新值 | 在 `getAndAdd` 结果上加 `d` |
| `getAndDecrement()` / `decrementAndGet()` | 旧值 / 新值 | 同上，`d` 为 -1 |

注意 `incrementAndGet()` 的实现是 `U.getAndAddInt(this, VALUE, 1) + 1`：如果旧值是 `Integer.MAX_VALUE`，加一会按 int 补码溢出回绕，和 `++` 的行为一致；原子类不会做溢出检查。

### CAS Loop and Functional Updates

JDK 8 起 `AtomicInteger` 提供 `getAndUpdate`、`updateAndGet`、`getAndAccumulate`、`accumulateAndGet`。它们不是硬件单指令，而是**CAS 重试循环**：

```java
public final int getAndUpdate(IntUnaryOperator updateFunction) {
    int prev = get(), next = 0;
    for (boolean haveNext = false;;) {
        if (!haveNext)
            next = updateFunction.applyAsInt(prev);
        if (weakCompareAndSetVolatile(prev, next))
            return prev;
        haveNext = (prev == (prev = get()));
    }
}

public final int updateAndGet(IntUnaryOperator updateFunction) {
    int prev = get(), next = 0;
    for (boolean haveNext = false;;) {
        if (!haveNext)
            next = updateFunction.applyAsInt(prev);
        if (weakCompareAndSetVolatile(prev, next))
            return next;
        haveNext = (prev == (prev = get()));
    }
}
```

循环逻辑拆解：

1. 先 `prev = get()` 读当前值；
2. 若 `haveNext` 为 false，调用 `updateFunction.applyAsInt(prev)` 算出 `next`；
3. 用 `weakCompareAndSetVolatile(prev, next)` 尝试把 `prev` 改成 `next`：
   - 成功：`getAndUpdate` 返回旧值 `prev`，`updateAndGet` 返回新值 `next`；
   - 失败：可能是别的线程改了值，也可能是 weak CAS 的虚假失败；
4. 失败后执行 `haveNext = (prev == (prev = get()))`：
   - 先把 `prev` 更新为重新读到的当前值；
   - 如果新读到的值和上一次的 `prev` 相同（期间没有其他线程改变它），说明上次算好的 `next` 仍然有效，`haveNext = true`，下一轮直接复用 `next` 再试一次 CAS；
   - 如果值变了，`haveNext = false`，下一轮重新计算 `updateFunction(prev)`。

这个 `haveNext` 优化减少了在“虚假失败或瞬时竞争但没有改变值”时的函数重复计算，但**函数仍可能被多次调用**（值改变后需要基于新值重算），所以 Javadoc 要求 `updateFunction` 必须是无副作用的；如果函数里有 `count++`、日志、RPC 等副作用，重试时会重复执行，产生错误或放大开销。

`getAndAccumulate`/`accumulateAndGet` 只是把一元函数换成二元函数：

```java
public final int getAndAccumulate(int x, IntBinaryOperator accumulatorFunction) {
    int prev = get(), next = 0;
    for (boolean haveNext = false;;) {
        if (!haveNext)
            next = accumulatorFunction.applyAsInt(prev, x);
        if (weakCompareAndSetVolatile(prev, next))
            return prev;
        haveNext = (prev == (prev = get()));
    }
}
```

这里形参顺序固定为“当前值 `prev` 在前，更新值 `x` 在后”；如果函数不满足交换律（如减法），顺序很重要。

![Atomic CAS 循环、witness 与 ABA](./img/atomic-cas-loop-sketch.svg)

<p style="text-align: center;">图 2. Atomic CAS 循环、witness 与 ABA：顶部展示 compareAndSet 的三步原子路径，以及 compareAndExchange 返回 witness、getAndSet/getAndAdd 返回旧值、addAndGet 返回新值的差别；左中给出 JDK 25 AtomicInteger.getAndUpdate 源码与 haveNext 优化；右中区分竞争失败、weak CAS 虚假失败和 weakCompareAndSetPlain 的内存序问题；底部展示 A→B→A 的 ABA 场景及 AtomicStampedReference/AtomicMarkableReference 用 Pair 附加版本/标记的解决思路</p>

### compareAndExchange and weakCompareAndSet

**`compareAndExchange` 为什么存在**：`compareAndSet` 只返回 `true/false`，失败时调用者不知道当前值是多少，只能再 `get()` 一次；但再读一次时值可能又变了。`compareAndExchange(expected, newValue)` 返回 witness（见证值）：

```java
public final int compareAndExchange(int expectedValue, int newValue) {
    return U.compareAndExchangeInt(this, VALUE, expectedValue, newValue);
}
```

- 返回的 witness 与 `expectedValue` 相等（标量按数值，引用按 `==`）：说明 CAS 成功，变量已经变成 `newValue`；
- 返回其他值 `actual`：说明失败，且 `actual` 是这次原子操作观察到的当前值（一个相对新鲜的读数，可用于下一次重试或诊断）。

所以可以不用先 `get()` 再 CAS，而是直接用 witness 作为下一次循环的 `expected`：

```java
int witness = atomic.compareAndExchange(expected, update);
if (witness == expected) {
    // 成功
} else {
    // witness 就是失败时的当前值，可直接作为下一轮 expected
}
```

**弱 CAS 家族**（JDK 9+）：

| 方法 | 内存效果 | JDK 25 `AtomicInteger` 实现 | 说明 |
| :-- | :-- | :-- | :-- |
| `compareAndSet` | volatile | `U.compareAndSetInt` | 强 CAS，不会虚假失败 |
| `weakCompareAndSetVolatile` | volatile | `U.weakCompareAndSetInt` | 可能虚假失败；更新循环使用 |
| `weakCompareAndSetAcquire` | acquire | `U.weakCompareAndSetIntAcquire` | acquire 弱 CAS |
| `weakCompareAndSetRelease` | release | `U.weakCompareAndSetIntRelease` | release 弱 CAS |
| `weakCompareAndSetPlain` | plain | `U.weakCompareAndSetIntPlain` | 无同步排序，仅原子保护 |
| `weakCompareAndSet`（旧） | plain（已废弃） | 委托 `weakCompareAndSetIntPlain` | 名称像 volatile，实际是 Plain，JDK 25 仍标 `@Deprecated(since="9")` |

为什么更新循环偏爱 `weakCompareAndSetVolatile` 而不是 `compareAndSet`？在允许虚假失败的架构上，弱 CAS 可能比强 CAS 更便宜；而循环已经处理失败重试，所以虚假失败不会改变正确性。代价是：函数可能因虚假失败被多调用一次（或多次），且绝不能把弱 CAS 用在循环以外作为一次性同步点。

## AtomicLong

`AtomicLong` 与 `AtomicInteger` 结构几乎对称：继承 `Number`、实现 `Serializable`，内部 `volatile long value`，静态 `Unsafe U` 和 `VALUE` 偏移。JDK 25 源码中有一点值得注意：

```java
public class AtomicLong extends Number implements java.io.Serializable {
    private static final Unsafe U = Unsafe.getUnsafe();
    private static final long VALUE
        = U.objectFieldOffset(AtomicLong.class, "value");
    /** @serial */
    private volatile long value;

    public final long get() {
        return value;
    }

    public final void set(long newValue) {
        // See JDK-8180620: Clarify VarHandle mixed-access subtleties
        U.putLongVolatile(this, VALUE, newValue);
    }

    public final void lazySet(long newValue) {
        U.putLongRelease(this, VALUE, newValue);
    }

    public final long getAndSet(long newValue) {
        return U.getAndSetLong(this, VALUE, newValue);
    }

    public final boolean compareAndSet(long expectedValue, long newValue) {
        return U.compareAndSetLong(this, VALUE, expectedValue, newValue);
    }

    public final long getAndIncrement() {
        return U.getAndAddLong(this, VALUE, 1L);
    }

    public final long incrementAndGet() {
        return U.getAndAddLong(this, VALUE, 1L) + 1L;
    }
}
```

差异点：

- **`set` 用 `U.putLongVolatile` 而不是普通赋值 `value = newValue`**，源码注释指向 JDK-8180620（Clarify VarHandle mixed-access subtleties）。两者都是 volatile 写语义，但显式 `putLongVolatile` 避免混合访问模式（混用 volatile 与 plain 访问同一字段）时的细微歧义。
- `AtomicLong` 的 `getAndAddLong`、`compareAndSetLong`、`compareAndExchangeLong`、`weakCompareAndSetLong*` 与 `AtomicInteger` 同构，只把 `int` 换成 `long`，返回值和循环结构一致。
- `getAndUpdate`/`updateAndGet` 使用 `LongUnaryOperator`，`getAndAccumulate`/`accumulateAndGet` 使用 `LongBinaryOperator`，内部同样用 `weakCompareAndSetVolatile` + `haveNext` 优化。
- **32 位平台上的 64 位原子性**：`AtomicLong` 的原子性由运行时通过 Unsafe 原子指令/内部锁保证，不依赖 `volatile long` 的字段访问；但普通 `volatile long` 在旧 JLS 允许非原子读写的讨论只针对非 volatile 字段，这里原子操作走的是 `Unsafe` 的 64 位原子接口，不要与字段读写混淆。

`AtomicLong` 的典型用途是序列号生成器：

```java
class Sequencer {
    private final AtomicLong sequence = new AtomicLong(0);

    public long next() {
        return sequence.getAndIncrement();
    }
}
```

这里 `getAndIncrement()` 一次原子硬件加，返回旧值，决定了每个调用者得到的序列号唯一且顺序严格递增；这正是 `LongAdder` 做不到的——`LongAdder` 适合最终统计，不适合发唯一号。

## AtomicBoolean

`AtomicBoolean` 的内部状态不是 `boolean`，而是 `volatile int value`（0/1）：

```java
public class AtomicBoolean implements java.io.Serializable {
    private static final long serialVersionUID = 4654671469794556979L;
    private static final VarHandle VALUE = MhUtil.findVarHandle(
            MethodHandles.lookup(), "value", int.class);
    /** @serial */
    private volatile int value;

    public AtomicBoolean(boolean initialValue) {
        if (initialValue)
            value = 1;
    }

    public final boolean get() {
        return value != 0;
    }

    public final boolean compareAndSet(boolean expectedValue, boolean newValue) {
        return VALUE.compareAndSet(this,
                                   (expectedValue ? 1 : 0),
                                   (newValue ? 1 : 0));
    }

    public final void set(boolean newValue) {
        value = newValue ? 1 : 0;
    }

    public final void lazySet(boolean newValue) {
        VALUE.setRelease(this, (newValue ? 1 : 0));
    }

    public final boolean getAndSet(boolean newValue) {
        return (int)VALUE.getAndSet(this, (newValue ? 1 : 0)) != 0;
    }
}
```

为什么用 `int` 而不是 `boolean`？因为底层 `Unsafe`/`VarHandle` 的原子操作面向 `int`/`long`/`Object` 等类型更直接，JDK 历史上 `AtomicBoolean` 就用 `int` 表示 0/1，并用 `get() { return value != 0; }` 对外转换。

要点：

- **实现底座是 `VarHandle`**：`VALUE = MhUtil.findVarHandle(MethodHandles.lookup(), "value", int.class)`，CAS/getAndSet/lazySet 等通过 `VALUE` 操作 `int` 字段；`set` 用普通 `volatile int` 写，`get` 用 volatile 读。
- **布尔值只有两个状态**，CAS 比较 `expected` 转 0/1 后的 int，不需要担心 ABA 值差异（A→B→A 的值状态只有 true/false，若业务要求“只能成功一次”，用 `compareAndSet(false, true)` 作为一次性开关是充分的）。
- **常见用途**：一次性初始化标志、`AtomicBoolean` 控制的可取消标志、状态“开/关”切换。不要用它做多状态机（只有 1 bit）；多状态用 `AtomicInteger` 或 `AtomicReference` 的状态对象。
- `weakCompareAndSet` 旧重载同样 `@Deprecated(since="9")` 并落到 `weakCompareAndSetPlain`；要 volatile 语义用 `weakCompareAndSetVolatile`。

## AtomicReference

`AtomicReference<V>` 的状态是一个 `volatile V value`，JDK 25 中通过 `VarHandle` 操作：

```java
public class AtomicReference<V> implements java.io.Serializable {
    private static final long serialVersionUID = -1848883965231344442L;
    private static final VarHandle VALUE = MhUtil.findVarHandle(
            MethodHandles.lookup(), "value", Object.class);
    /** @serial */
    private volatile V value;

    public AtomicReference(V initialValue) {
        value = initialValue;
    }

    public AtomicReference() {
    }

    public final V get() {
        return value;
    }

    public final void set(V newValue) {
        value = newValue;
    }

    public final void lazySet(V newValue) {
        VALUE.setRelease(this, newValue);
    }

    public final boolean compareAndSet(V expectedValue, V newValue) {
        return VALUE.compareAndSet(this, expectedValue, newValue);
    }

    @SuppressWarnings("unchecked")
    public final V getAndSet(V newValue) {
        return (V)VALUE.getAndSet(this, newValue);
    }
}
```

关键语义：

- **引用 CAS 是身份比较**：`compareAndSet(expected, newValue)` 判断当前引用是否就是 `expected` 这个对象（`==`），不是 `expected.equals(current)`。如果需要按内容匹配，先把内容转成不可变值（如 `record`/包装对象）再作为原子引用状态。
- **允许 `null`**：`get()` 可以返回 `null`，`compareAndSet(null, obj)` 可以用于惰性初始化；注意后续读方可能看到 `null` 或新对象，必须配合 volatile/acquire 语义。
- **`getAndSet` 返回旧引用**：可用于“取走并清空”槽位、交换头节点、回收队列等。
- **函数式更新**：

```java
public final V getAndUpdate(UnaryOperator<V> updateFunction) {
    V prev = get(), next = null;
    for (boolean haveNext = false;;) {
        if (!haveNext)
            next = updateFunction.apply(prev);
        if (weakCompareAndSetVolatile(prev, next))
            return prev;
        haveNext = (prev == (prev = get()));
    }
}
```

  这里 `haveNext = (prev == (prev = get()))` 比较的是引用身份：如果别人把值换成另一个内容相同但不同实例的对象，`prev == prev` 为 false，会重新计算。这也是为什么更新函数必须无副作用、并且通常应返回新对象而不是原地修改 `prev`：原地修改共享对象会让其他线程直接看到未发布完成的中间状态。

- **对象内部可变字段不受保护**：`AtomicReference` 只保证“引用读写/替换”原子，不保证对象里的字段原子；多字段状态应保存为不可变对象整体替换（copy-on-write），或用 `AtomicReference` 指向带版本号的不可变快照。

## Array

`AtomicIntegerArray`、`AtomicLongArray`、`AtomicReferenceArray` 把原子操作扩展到数组元素上。JDK 25 实现统一使用 `VarHandle`：

```java
public class AtomicIntegerArray implements java.io.Serializable {
    private static final long serialVersionUID = 2862133569453604235L;
    private static final VarHandle AA
        = MethodHandles.arrayElementVarHandle(int[].class);
    /** @serial */
    private final int[] array;

    public AtomicIntegerArray(int length) {
        array = new int[length];
    }

    public AtomicIntegerArray(int[] array) {
        // Visibility guaranteed by final field guarantees
        this.array = array.clone();
    }

    public final int length() {
        return array.length;
    }

    public final int get(int i) {
        return (int)AA.getVolatile(array, i);
    }

    public final void set(int i, int newValue) {
        AA.setVolatile(array, i, newValue);
    }

    public final void lazySet(int i, int newValue) {
        AA.setRelease(array, i, newValue);
    }

    public final boolean compareAndSet(int i, int expectedValue, int newValue) {
        return AA.compareAndSet(array, i, expectedValue, newValue);
    }

    public final int getAndIncrement(int i) {
        return (int)AA.getAndAdd(array, i, 1);
    }
}
```

`AtomicLongArray` 与 `AtomicReferenceArray` 结构相同：分别使用 `MethodHandles.arrayElementVarHandle(long[].class)` 与 `MethodHandles.arrayElementVarHandle(Object[].class)`（访问时把 `Object[]` 元素强转回 `E`；`AtomicReferenceArray` 的内部数组必须精确为 `Object[]`，构造器用 `Arrays.copyOf(array, array.length, Object[].class)` 复制）。

要点：

- **构造器防御性复制**：`AtomicIntegerArray(int[] array)`/`AtomicLongArray(long[] array)` 用 `clone()`，`AtomicReferenceArray(E[] array)` 用 `Arrays.copyOf(..., Object[].class)` 复制到内部 `Object[]`；之后外部修改原数组不会影响原子数组，原子数组也不会反向影响外部数组。内部数组字段是 `final`，但元素可变，靠 `VarHandle` 的 volatile 访问保证元素读写语义。
- **只保证单个元素的原子性**：`compareAndSet(i, ...)` 只针对第 `i` 个元素；不存在“一次原子更新多个数组元素”或“整数组快照”的 API。多元素不变式要么一把锁，要么把整个数组状态做成不可变对象再 `AtomicReference` 替换。
- **`VarHandle` 会检查数组边界**：`i` 越界抛 `IndexOutOfBoundsException`（具体为数组访问异常），不需要手写范围检查；`null` 数组引用抛 `NullPointerException`。
- **数组元素可能伪共享**：`AtomicIntegerArray`/`AtomicLongArray` 的相邻元素在内存中连续存放，多个线程高频 CAS 相邻两个元素时可能落在同一缓存行，产生与 `LongAdder` 类似的争用（Striped64 的 `Cell` 通过 `@Contended` 填充就是为了解决这种数组/连续布局问题）。高竞争计数可以按缓存行间隔/分片或改用 `LongAdder`。
- **没有 plain/opaque/acquire 全家族方法**：数组原子类提供 `get/set/lazySet/getAndSet/compareAndSet/weakCompareAndSet*/getAndAdd/getAndIncrement/...` 和函数式更新；不要假设每个访问模式都在 `Atomic*Array` 上有同名方法。
- **数组类型没有 `getAndUpdate` 的额外原子性**：`getAndUpdate(i, fn)` 也是循环 CAS，函数可能被多次调用，必须无副作用。

## Stamped and Markable References

`AtomicReference` 的 CAS 只看当前引用是不是 `expected`。如果一个引用经历 `A → B → A` 的变化，CAS 会误以为“从未变化”而成功，这就是 ABA 问题。JDK 提供两个带附加信息的引用包装：

- **`AtomicStampedReference<V>`**：引用 + `int stamp`（版本号/时间戳）；
- **`AtomicMarkableReference<V>`**：引用 + `boolean mark`（标记位，例如逻辑删除标志）。

JDK 25 两者都用“不可变 `Pair` 对象 + volatile Pair + VarHandle CAS”实现，`AtomicStampedReference` 的关键源码：

```java
public class AtomicStampedReference<V> {
    private static class Pair<T> {
        final T reference;
        final int stamp;
        private Pair(T reference, int stamp) {
            this.reference = reference;
            this.stamp = stamp;
        }
        static <T> Pair<T> of(T reference, int stamp) {
            return new Pair<T>(reference, stamp);
        }
    }

    private volatile Pair<V> pair;

    public AtomicStampedReference(V initialRef, int initialStamp) {
        pair = Pair.of(initialRef, initialStamp);
    }

    public V getReference() {
        return pair.reference;
    }

    public int getStamp() {
        return pair.stamp;
    }

    public V get(int[] stampHolder) {
        Pair<V> pair = this.pair;
        stampHolder[0] = pair.stamp;
        return pair.reference;
    }

    public boolean compareAndSet(V expectedReference,
                                 V newReference,
                                 int expectedStamp,
                                 int newStamp) {
        Pair<V> current = pair;
        return
            expectedReference == current.reference &&
            expectedStamp == current.stamp &&
            ((newReference == current.reference &&
              newStamp == current.stamp) ||
             casPair(current, Pair.of(newReference, newStamp)));
    }

    private boolean casPair(Pair<V> cmp, Pair<V> val) {
        return PAIR.compareAndSet(this, cmp, val);
    }

    private static final VarHandle PAIR = MhUtil.findVarHandle(
            MethodHandles.lookup(), "pair", Pair.class);
}
```

`AtomicMarkableReference` 完全同构，只把 `int stamp` 换成 `boolean mark`，方法名变为 `isMarked()`、`compareAndSet(ref, newRef, expectedMark, newMark)`、`attemptMark(ref, newMark)`。

几个实现细节：

- **为什么用 `Pair` 包装**：底层只有一个 `volatile` 引用，`reference` 和 `stamp` 必须一起原子更新。把两者放进不可变 `Pair`，对 `volatile Pair` 做一次 CAS 就等价于同时更新两者；读取 `get(stampHolder)` 时先读一次 `this.pair` 到局部变量，再从同一个 `Pair` 取引用和 stamp，保证二者来自同一版本快照。
- **`getReference()`/`getStamp()` 不是一致性快照**：两次独立读取可能跨越其他线程的更新，读到旧引用配新 stamp；要成对读取必须用 `get(int[] stampHolder)`（或 `AtomicMarkableReference.get(boolean[] markHolder)`）。
- **`compareAndSet` 的相等判断**：引用用 `==`，stamp 用整数值相等，mark 用布尔相等；成功要求两者同时匹配。
- **无变化快速返回 true**：如果 `newReference == current.reference && newStamp == current.stamp`，直接返回 `true`，不执行 CAS。这符合 CAS 语义（更新到相同值可视为成功），但注意它不推进版本号。
- **`weakCompareAndSet` 实际委托 `compareAndSet`**：JDK 25 源码里 `weakCompareAndSet` 直接 `return compareAndSet(...)`；虽然 Javadoc 保留“可能虚假失败且不提供序保证”的弱契约，当前实现并不虚假失败。调用方仍应按弱契约处理（不要依赖它建立顺序，除非改用 `compareAndSet`）。
- **`attemptStamp(expectedReference, newStamp)` / `attemptMark(expectedReference, newMark)`**：只要求当前引用等于期望引用，不要求旧 stamp/mark 等于某个值；适合“只要还是这个节点，就给它打上新版本/标记”。注意如果引用经历 ABA 回到同一对象，`attemptStamp` 仍会成功，它不解决引用本身的 ABA，只解决“同时比较引用和版本”的 `compareAndSet`。
- **两者都没有实现 `Serializable`**：`AtomicStampedReference` / `AtomicMarkableReference` 类声明没有 `implements Serializable`，不要依赖 Java 序列化传递它们。

### ABA Problem

ABA 的典型场景：

```text
T1: 读到栈顶 A，准备 CAS(head, A, C)，然后被挂起
T2: pop A  → head = B
T2: push A 回栈 → head = A（但 A 的 next 已被改成其他值）
T1: 恢复，CAS(head, A, C) 成功 —— 但栈结构已经不是它读到的那个样子
```

在无锁栈/队列中，如果 `AtomicReference` 只比较头节点引用，`A → B → A` 的中间变化被抹掉，T1 会把 C 接到已被 T2 改过的 A 上，导致丢节点/环/重复释放；用 `AtomicStampedReference` 时，每次成功修改都推进 stamp，T1 的 `expectedStamp` 就匹配不上，CAS 失败，必须重读。

选择：

- 只需要值语义（`AtomicInteger` 计数、状态枚举值），ABA 通常无害：值回到 A 就等价于当前是 A，除非“成功次数/中间事件”本身有业务意义。
- 引用节点可能被回收后复用、或可能出现“弹出再压回”时，用 `AtomicStampedReference`。
- 只需“是否被逻辑删除/是否被访问过”一个 bit 时用 `AtomicMarkableReference`，成本更低但信息量只有 1 bit，且 mark 翻转两次也会回到原状态（A,true）→（A,false）→（A,true）。
- `int stamp` 在 2^32 次成功后回绕；对极端高频更新且要求严格版本隔离的结构，需评估回绕窗口或使用更宽的版本策略。

## LongAdder

`LongAdder` 是 `Striped64` 的子类，用来维护一个“初始为 0 的 long 累加和”。它的目标不是“比 `AtomicLong` 更精确”，而是**在高并发更新同一总和时，通过多个 Cell 分摊热点，换取更高吞吐**；读取时把 base 和所有 Cell 加起来。

类声明很简单：

```java
public class LongAdder extends Striped64 implements Serializable {
    private static final long serialVersionUID = 7249069246863182397L;
    // 状态全部在父类 Striped64：base / cells / cellsBusy
}
```

选择建议：

- **低竞争**：`AtomicLong` 和 `LongAdder` 性能接近；`AtomicLong` 返回精确旧值/新值，且更新是单点线性化的。
- **高竞争、只做统计**：`LongAdder` 显著更快，但 `sum()` 只是近似快照，并发更新时可能不包含全部已发生的更新，也可能读到“跨时刻拼接”的和；空间占用更高（Cell 对象、数组、`@Contended` 填充）。
- **需要强一致控制**：不要用 `LongAdder` 做信号量、序列号、库存判断等需要精确原子值的逻辑；这些场景用 `AtomicLong` 或锁。

### Striped64 Data Structure

JDK 25 的 `Striped64` 已改用 `VarHandle` 和 `SharedSecrets`（而不是旧文里常见的 `sun.misc.Unsafe` 版本）。核心字段与 `Cell` 如下：

```java
abstract class Striped64 extends Number {
    @jdk.internal.vm.annotation.Contended static final class Cell {
        volatile long value;
        Cell(long x) { value = x; }

        final boolean cas(long cmp, long val) {
            return VALUE.weakCompareAndSetRelease(this, cmp, val);
        }

        final void reset() {
            VALUE.setVolatile(this, 0L);
        }

        final void reset(long identity) {
            VALUE.setVolatile(this, identity);
        }

        final long getAndSet(long val) {
            return (long)VALUE.getAndSet(this, val);
        }

        private static final VarHandle VALUE = MhUtil.findVarHandle(
                MethodHandles.lookup(), "value", long.class);
    }

    static final int NCPU = Runtime.getRuntime().availableProcessors();

    transient volatile Cell[] cells;
    transient volatile long base;
    transient volatile int cellsBusy;

    final boolean casBase(long cmp, long val) {
        return BASE.weakCompareAndSetRelease(this, cmp, val);
    }

    final boolean casCellsBusy() {
        return CELLSBUSY.compareAndSet(this, 0, 1);
    }

    static final int getProbe() {
        return TLR.getThreadLocalRandomProbe();
    }

    static final int advanceProbe(int probe) {
        return TLR.advanceThreadLocalRandomProbe(probe);
    }

    private static final VarHandle BASE;
    private static final VarHandle CELLSBUSY;
    private static final JavaUtilConcurrentTLRAccess TLR =
        SharedSecrets.getJavaUtilConcurrentTLRAccess();

    static {
        MethodHandles.Lookup l1 = MethodHandles.lookup();
        BASE = MhUtil.findVarHandle(l1, "base", long.class);
        CELLSBUSY = MhUtil.findVarHandle(l1, "cellsBusy", int.class);
    }
}
```

结构解释：

- **`base`**：无竞争时所有线程直接 CAS 这个字段；一旦 CAS 失败/有竞争，才进入 Cell 路径。
- **`cells`**：`Cell[]`，长度为 2 的幂；未初始化时为 `null`，第一次竞争时创建长度为 2 的表；按需扩容，直到长度达到或超过 `NCPU`（`n >= NCPU` 时不再扩容）。槽位 lazily 创建，`cells[i]` 可能为 `null`。
- **`Cell`**：桶里的计数值，`volatile long value`；`cas` 使用 `weakCompareAndSetRelease` 而不是强 CAS——因为在 `LongAdder.add`/`longAccumulate` 的重试循环里，Release 语义足够（计数只需要最终合并，发布依赖 `sum()` 的 volatile 读），且可能生成更轻量的 CAS 指令。
- **`@Contended`**：JDK 内部注解 `jdk.internal.vm.annotation.Contended`，让 Cell 按缓存行对齐/填充，避免不同线程更新相邻 Cell 时共享缓存行。旧资料里的 `sun.misc.Contended` 是旧包名，JDK 25 源码已不是它。
- **`cellsBusy`**：0/1 自旋锁，只用于**初始化 cells、扩容、给空槽安装新 Cell** 这些控制面操作；不保护 `add` 热路径的 Cell CAS。抢不到锁的线程不会阻塞，而是重试、换槽或退回 `casBase`。
- **`probe` 来自 `ThreadLocalRandom`**：`Striped64.getProbe()` 通过 `SharedSecrets` 取得当前载体线程的 TLR probe，`advanceProbe` 用 xorshift 推进它。这也是为什么 `Striped64` 不需要自己维护每线程哈希字段——复用 Thread 上的 `threadLocalRandomProbe`。

### add and longAccumulate

`LongAdder.add` 是主入口，JDK 25 源码：

```java
public void add(long x) {
    Cell[] cs; long b, v; int m; Cell c;
    if ((cs = cells) != null || !casBase(b = base, b + x)) {
        int index = getProbe();
        boolean uncontended = true;
        if (cs == null || (m = cs.length - 1) < 0 ||
            (c = cs[index & m]) == null ||
            !(uncontended = c.cas(v = c.value, v + x)))
            longAccumulate(x, null, uncontended, index);
    }
}
```

执行路径：

1. **优先 base**：先把 `cells` 读到局部 `cs`。若 `cs == null`（还没发生过竞争），尝试 `casBase(b = base, b + x)`；成功就结束，不创建任何 Cell。
2. **base 失败或 cells 已存在**：进入 Cell 路径，取 `index = getProbe()`。
3. **找到槽位并 CAS**：`c = cs[index & m]`（`m = cs.length - 1`）。
   - 若 `cs == null`、数组为空、槽位 `c == null`，或 `c.cas(v, v + x)` 失败，则设置 `uncontended`（仅当 Cell CAS 失败时它为 false）并调用 `longAccumulate(x, null, uncontended, index)`。
   - 若 Cell CAS 成功，方法直接返回——这是高并发下的快路径：线程各自命中不同槽位，互不争用同一地址。
4. `longAccumulate` 负责慢路径：初始化表、在空槽安装新 Cell、扩容、换 probe 重试、在锁忙时退回 base CAS。

`longAccumulate` 的 JDK 25 签名与关键逻辑：

```java
final void longAccumulate(long x, LongBinaryOperator fn,
                          boolean wasUncontended, int index) {
    if (index == 0) {
        ThreadLocalRandom.current(); // force initialization
        index = getProbe();
        wasUncontended = true;
    }
    for (boolean collide = false;;) {
        Cell[] cs; Cell c; int n; long v;
        if ((cs = cells) != null && (n = cs.length) > 0) {
            if ((c = cs[(n - 1) & index]) == null) {
                if (cellsBusy == 0) {
                    Cell r = new Cell(x);
                    if (cellsBusy == 0 && casCellsBusy()) {
                        try {
                            Cell[] rs; int m, j;
                            if ((rs = cells) != null &&
                                (m = rs.length) > 0 &&
                                rs[j = (m - 1) & index] == null) {
                                rs[j] = r;
                                break;
                            }
                        } finally {
                            cellsBusy = 0;
                        }
                        continue;
                    }
                }
                collide = false;
            }
            else if (!wasUncontended)
                wasUncontended = true;
            else if (c.cas(v = c.value,
                           (fn == null) ? v + x : fn.applyAsLong(v, x)))
                break;
            else if (n >= NCPU || cells != cs)
                collide = false;
            else if (!collide)
                collide = true;
            else if (cellsBusy == 0 && casCellsBusy()) {
                try {
                    if (cells == cs)
                        cells = Arrays.copyOf(cs, n << 1);
                } finally {
                    cellsBusy = 0;
                }
                collide = false;
                continue;
            }
            index = advanceProbe(index);
        }
        else if (cellsBusy == 0 && cells == cs && casCellsBusy()) {
            try {
                if (cells == cs) {
                    Cell[] rs = new Cell[2];
                    rs[index & 1] = new Cell(x);
                    cells = rs;
                    break;
                }
            } finally {
                cellsBusy = 0;
            }
        }
        else if (casBase(v = base,
                         (fn == null) ? v + x : fn.applyAsLong(v, x)))
            break;
    }
}
```

按状态分支读：

- **`index == 0`**：线程的 TLR probe 尚未初始化。调用 `ThreadLocalRandom.current()` 强制初始化，再取非 0 probe，并把 `wasUncontended` 重置为 true。
- **`cells` 为空**：尝试用 `cellsBusy` 自旋锁初始化长度为 2 的数组；`rs[index & 1] = new Cell(x)` 直接把本次更新放进槽里，`cells = rs` 发布，结束。
- **目标槽为空**：先在锁外乐观创建 `Cell r = new Cell(x)`，然后抢 `cellsBusy` 锁；获得锁后**再次检查** `cells` 引用和槽位仍为空，才把 `r` 放进 `rs[j]`（双重检查防止其他线程已初始化/扩容/填槽）。锁被其他线程占用时 `collide=false`，进入下一轮再试。
- **槽非空且 `wasUncontended == false`**：上一次 CAS 已知失败/竞争，这轮先只把 `wasUncontended` 置 true，不立刻再 CAS，给重哈希一次机会。
- **槽非空且可尝试**：执行 `c.cas(v, v + x)`（`fn == null` 即加法）；成功则结束。
- **Cell CAS 失败**：
  - 若表已达 `NCPU` 或 `cells` 已被其他线程替换（stale 引用），`collide=false`，不扩容；
  - 否则第一次失败只置 `collide=true`，不立即扩容；
  - 连续第二次失败（`collide` 已为 true）才在抢到 `cellsBusy` 且 `cells == cs` 时用 `Arrays.copyOf(cs, n << 1)` 复制扩容，然后 `collide=false` 重试；
  - 每次循环末尾 `index = advanceProbe(index)`，用 xorshift 换一个哈希槽，避免总撞同一个槽。
- **没有可用锁且 cells 尚未初始化/被替换**：退回 `casBase` 尝试更新 base；成功结束，失败继续循环。

`collide` 是一个“扩容抑制器”：避免一次 CAS 冲突就立即把表翻倍；需要连续冲突且锁可用才扩容，降低表抖动。

### sum, reset and sumThenReset

`sum()` 的 JDK 25 实现：

```java
public long sum() {
    Cell[] cs = cells;
    long sum = base;
    if (cs != null) {
        for (Cell c : cs)
            if (c != null)
                sum += c.value;
    }
    return sum;
}
```

实现特点：

- **不加锁、不暂停更新、不读取版本号**：先读 `base`，再按数组顺序读每个非空 `Cell.value` 并相加。
- 因此 `sum()` **不是原子快照**：如果 `base` 被读取之后有线程又通过 `casBase` 加了数，或者在遍历 Cell 时有线程更新了已经读过的 Cell，这个更新可能不会体现在本次 `sum` 中；如果读到不同时刻的部分值，结果也不对应任何一个全局瞬间的和。
- Javadoc 明确：无并发更新时返回准确结果；有并发更新时，计算过程中发生的更新可能不被计入。这对统计（QPS 计数、指标采集）通常可接受，但不能用于需要精确判断的控制逻辑。
- `longValue()` 等价于 `sum()`；`intValue()`/`floatValue()`/`doubleValue()` 都是对 `sum()` 做窄化/转换；`toString()` 返回 `Long.toString(sum())`。

`reset()`：

```java
public void reset() {
    Cell[] cs = cells;
    base = 0L;
    if (cs != null) {
        for (Cell c : cs)
            if (c != null)
                c.reset();
    }
}
```

- 把 `base` 置 0，再把所有非空 Cell 的 `value` volatile 置 0；
- 同样没有全局锁/快照，只能在没有并发更新时安全使用（例如两批任务之间、`join` 后）。并发调用期间可能有更新落在 reset 前后，导致计数丢失或残留。

`sumThenReset()`：

```java
public long sumThenReset() {
    Cell[] cs = cells;
    long sum = getAndSetBase(0L);
    if (cs != null) {
        for (Cell c : cs) {
            if (c != null)
                sum += c.getAndSet(0L);
        }
    }
    return sum;
}
```

- base 和每个 Cell 用 `getAndSet(0L)` 先取值再清零，比 `reset()` 更原子（单槽级），但跨槽之间仍不是同一个线性化点；并发更新与 `sumThenReset` 交错时，返回值和 reset 后的状态都不是严格的“之前全部、之后全部”。
- 适用场景与 Javadoc 一致：只在**静止点**（quiescent point）使用；不要在持续写入的热路径上做 `sumThenReset` 当作精确计量。

序列化：`LongAdder` 用 `SerializationProxy` 包装，`writeReplace` 时只把 `sum()` 写入 `value` 字段，`readResolve` 新建一个 `LongAdder` 并把 `base = value`。这意味着：

- 序列化不保存 `cells` 分布，只保存当时（非原子快照）的和；
- 反序列化得到一个新的单 base 实例，之前的高竞争分片状态丢失；
- 不要依赖序列化传递“带分片布局的计数器状态”。

### LongAccumulator

`LongAccumulator` 把“加法”推广为任意二元累积函数，也继承 `Striped64`：

```java
public class LongAccumulator extends Striped64 implements Serializable {
    private static final long serialVersionUID = 7249069246863182397L;
    /** @serial */
    @SuppressWarnings("serial")
    private final LongBinaryOperator function;
    /** @serial */
    private final long identity;

    public LongAccumulator(LongBinaryOperator accumulatorFunction,
                           long identity) {
        this.function = accumulatorFunction;
        base = this.identity = identity;
    }
}
```

`accumulate(long x)` 与 `LongAdder.add` 类似，只是把 `v + x` 换成 `function.applyAsLong(v, x)`：

```java
public void accumulate(long x) {
    Cell[] cs; long b, v, r; int m; Cell c;
    if ((cs = cells) != null
        || ((r = function.applyAsLong(b = base, x)) != b
            && !casBase(b, r))) {
        int index = getProbe();
        boolean uncontended = true;
        if (cs == null
            || (m = cs.length - 1) < 0
            || (c = cs[index & m]) == null
            || !(uncontended =
                 (r = function.applyAsLong(v = c.value, x)) == v
                 || c.cas(v, r)))
            longAccumulate(x, function, uncontended, index);
    }
}
```

和 `LongAdder` 的细节差别：

- **函数返回原值则短路**：在 base 路径，如果 `function.applyAsLong(base, x) == base`（例如求最大值时 `x <= 当前最大值`），条件里的 `!= b` 为 false，直接跳过 CAS 返回；Cell 路径同样，如果 `r == v` 则 `uncontended = true`，不会去调用 `longAccumulate` 或做无谓 CAS。
- **`get()` 用函数折叠**：

```java
public long get() {
    Cell[] cs = cells;
    long result = base;
    if (cs != null) {
        for (Cell c : cs)
            if (c != null)
                result = function.applyAsLong(result, c.value);
    }
    return result;
}
```

  读取顺序是 `base` 然后数组下标顺序，和 `LongAdder.sum()` 的“直接相加”不同；但并发下依然不是原子快照，而且如果函数不满足结合律/交换律，结果会依赖实际上锁定的遍历顺序/分片状态，不能用于需要固定顺序的运算。
- **函数约束**：Javadoc 要求 `accumulatorFunction` 无副作用，并且为可预测结果应当可结合、可交换（associative and commutative）。因为更新失败会重试、可能多次应用函数；分片之后各 Cell 的值最终通过 `function` 折叠，顺序不可依赖。例如 `Long::max` 以 `Long.MIN_VALUE` 为 identity 是合法用法；`(a, b) -> a - b` 既不满足结合律也不满足交换律，不适合。
- **`reset()`**：把 `base = identity`，并对每个 Cell 调 `c.reset(identity)`（volatile 写 identity）；同样只适合静止点。
- **`getThenReset()`**：等价于 `get()` + `reset` 的“先取再重置”，JDK 25 用 `getAndSetBase(identity)` 和每个 Cell 的 `getAndSet(identity)` 取值并重置，仍然不是跨槽原子；并发更新下返回值不保证是 reset 前最终值。
- **等价关系**：`new LongAdder()` 等价于 `new LongAccumulator((x, y) -> x + y, 0L)`；`LongAdder.add(x)` 对应 `LongAccumulator.accumulate(x)`，`sum()` 对应 `get()`。

### DoubleAdder and DoubleAccumulator

`DoubleAdder`/`DoubleAccumulator` 与 `LongAdder`/`LongAccumulator` 同构，但有两个浮点特有的实现点：

1. **用 `long` 保存 double 位模式**：`Striped64.Cell` 是 `volatile long value`，没有针对 double 的 CAS（Javadoc 注释说明：位级相等与浮点 `==` 不同，但这里 CAS 只用于检测/缓解竞争，位级比较反而最合适）。`DoubleAdder.add` 把当前 long 位模式还原为 double，加上 `x` 后再用 `Double.doubleToRawLongBits` 转回 long 做 CAS：

```java
public void add(double x) {
    Cell[] cs; long b, v; int m; Cell c;
    if ((cs = cells) != null ||
        !casBase(b = base,
                 Double.doubleToRawLongBits
                 (Double.longBitsToDouble(b) + x))) {
        int index = getProbe();
        boolean uncontended = true;
        if (cs == null || (m = cs.length - 1) < 0 ||
            (c = cs[index & m]) == null ||
            !(uncontended = c.cas(v = c.value,
                                  Double.doubleToRawLongBits
                                  (Double.longBitsToDouble(v) + x))))
            doubleAccumulate(x, null, uncontended, index);
    }
}
```

2. **浮点不满足结合律**：`DoubleAdder.sum()` 把 base 和每个 Cell 转回 double 再相加；由于分片方式/线程调度不同，相加顺序不保证，结果与“单线程逐次累加”可能差最后几个 ulp。因此 Javadoc 明确它不适用于要求数值稳定性的场景，尤其是合并数量级相差很大的数。`DoubleAccumulator` 同理，且要求函数在所需浮点容差内可结合/可交换。

`DoubleAdder.sum()` / `reset()` / `sumThenReset()` 的并发语义与 `LongAdder` 一致（非原子快照、reset 只在静止点安全）；`DoubleAdder` 的 `longValue()`/`intValue()` 会先 `sum()` 再窄化；`toString()` 返回 `Double.toString(sum())`；`new DoubleAdder()` 等价于 `new DoubleAccumulator((x, y) -> x + y, 0.0)`。

## Implementation Status (JDK 25)

旧版页面有一张“实现状态”表，但结论已经过时。按 JDK 25 源码核对，实际情况是**分裂的**：

| 类 / 组 | JDK 25 实现方式 | 源码依据 / 说明 |
| :-- | :-- | :-- |
| `AtomicInteger` / `AtomicLong` | `jdk.internal.misc.Unsafe` | 类注释：原计划使用 VarHandle，但存在未解决的循环启动依赖；字段偏移 + `compareAndSetInt/Long`、`getAndAddInt/Long` |
| `AtomicBoolean` | `VarHandle` | `VALUE = MhUtil.findVarHandle(MethodHandles.lookup(), "value", int.class)` |
| `AtomicReference` | `VarHandle` | `VALUE = MhUtil.findVarHandle(MethodHandles.lookup(), "value", Object.class)` |
| `AtomicIntegerArray` / `AtomicLongArray` / `AtomicReferenceArray` | `VarHandle` | `MethodHandles.arrayElementVarHandle(int[].class / long[].class / Object[].class)` |
| `AtomicStampedReference` / `AtomicMarkableReference` | `VarHandle` | `PAIR = MhUtil.findVarHandle(..., "pair", Pair.class)` |
| `Striped64` 及 `LongAdder`/`LongAccumulator`/`DoubleAdder`/`DoubleAccumulator` | `VarHandle` + `SharedSecrets` | `Cell`/`base`/`cellsBusy` 用 `MhUtil.findVarHandle`；probe 通过 `JavaUtilConcurrentTLRAccess` 取得 |
| `AtomicIntegerFieldUpdater` / `AtomicLongFieldUpdater` / `AtomicReferenceFieldUpdater` | `Unsafe` | 内部类 `AtomicIntegerFieldUpdaterImpl` 仍持有 `Unsafe U` 和 `offset`，用 `U.compareAndSetInt`/`putIntVolatile` 等 |
| `ThreadLocalRandom`（对照） | `Unsafe` | 通过 `Unsafe` 直接读写 `Thread` 上的 seed/probe 字段，见 ThreadLocalRandom 分册 |

结论：

- **不能再说“单值原子类全是 Unsafe”**：`AtomicReference`、`AtomicBoolean` 已是 `VarHandle`；真正仍保留 `Unsafe` 的典型是 `AtomicInteger`/`AtomicLong`（启动循环依赖）以及 FieldUpdater。
- **也不能说“并发包已经全部 VarHandle 化”**：`AtomicInteger`/`AtomicLong`、FieldUpdater、`ThreadLocalRandom` 仍走 `Unsafe`；`Striped64` 则已经完成 VarHandle 化。
- **`MhUtil.findVarHandle`** 是 JDK 内部（`jdk.internal.invoke.MhUtil`）用于查找 `VarHandle` 的辅助方法，效果类似在 `MethodHandles.lookup()` 上找字段句柄；读源码时看到它不必误以为还是 `Unsafe`。
- 判断某类实际用什么实现，**要读字段声明和静态初始化块**（`Unsafe.getUnsafe()` 还是 `VarHandle` 字段），不能只看类名或 API 表面。

### Field Updaters

`AtomicIntegerFieldUpdater` / `AtomicLongFieldUpdater` / `AtomicReferenceFieldUpdater` 基于反射提供对**已有类的 `volatile` 字段**的原子更新：

```java
class Node {
    volatile int next;
    private static final AtomicIntegerFieldUpdater<Node> UPDATER =
        AtomicIntegerFieldUpdater.newUpdater(Node.class, "next");
}

UPDATER.compareAndSet(node, expect, update);
```

JDK 25 的关键实现：

- `newUpdater(Class<U> tclass, String fieldName)` 是 `@CallerSensitive` 的；内部 `AtomicIntegerFieldUpdaterImpl` 构造器通过 `tclass.getDeclaredField(fieldName)` 取字段，并调用 `ReflectUtil.ensureMemberAccess(caller, tclass, null, modifiers)` 检查调用方访问权限。
- **字段类型和修饰符检查**：字段类型必须精确匹配（`int.class` / `long.class` / 引用类型），且必须 `Modifier.isVolatile(modifiers)`，否则抛 `IllegalArgumentException`；字段不存在、访问权限不足等抛出包装的反射异常。
- **基于 `Unsafe` 偏移**：`offset = U.objectFieldOffset(field)`；`get` 用 `U.getIntVolatile`，`set` 用 `U.putIntVolatile`，`lazySet` 用 `U.putIntRelease`，`compareAndSet` 用 `U.compareAndSetInt`，`getAndSet`/`getAndAdd` 直接走 Unsafe 原子读改写。
- **保护级别访问**：如果字段是 `protected` 且 updater 调用方与声明类不在同包、但调用方是声明类子类，则 `cclass` 设为调用方类，访问时用 `cclass.isInstance(obj)` 限制接收者必须是调用方实例，防止通过父类引用越权访问其他实例的 protected 字段。
- **默认的增量方法**：抽象基类中的 `getAndIncrement`/`getAndAdd` 等默认实现是 `read + CAS` 循环，子类 `AtomicIntegerFieldUpdaterImpl` 覆写了为直接 `U.getAndAddInt`；`getAndUpdate`/`updateAndGet` 等默认循环则调用 `compareAndSet`，函数可能多次应用，须无副作用。
- **弱 CAS 的实现**：`AtomicIntegerFieldUpdaterImpl.weakCompareAndSet` 在 JDK 25 直接 `return compareAndSet(...)`（源码可见），但 Javadoc 仍声明它可能虚假失败且不提供序保证；写成弱契约、按弱语义使用。
- **它只约束经该 updater 的操作**：Javadoc 明确保证弱于普通原子类，因为无法阻止类内/其他代码直接写这个字段；`compareAndSet` 只保证与“同一 updater 上的其他 `compareAndSet`/`set`”互斥原子，不保证与直接字段写或别的 updater 实例的原子性。
- **适用场景**：已有节点类（树节点左右链接、并发容器节点状态）多个 `volatile` 字段各自独立更新，希望避免给每个字段包一层 `AtomicInteger` 的额外对象开销；若不需要省对象，直接包 `AtomicInteger` 或使用 `VarHandle` 更直观。FieldUpdater 的代价是反射式建立（启动时一次）和更弱的封装/保证。

## Summary

- `java.util.concurrent.atomic` 的核心是**单变量原子读改写**：`compareAndSet`/`getAndSet`/`getAndAdd` 等把 volatile 可见性与原子性结合；`get`/`set` 是 volatile 读写，`lazySet`/`setRelease` 是 release 写，`getAcquire` 是 acquire 读，`getOpaque`/`setOpaque` 只保证原子一致性，`getPlain`/`setPlain` 无同步约束。
- `AtomicInteger`/`AtomicLong` 在 JDK 25 仍使用 `Unsafe`（类注释解释 VarHandle 存在循环启动依赖）；`AtomicInteger.set` 直接写 volatile `value`，`AtomicLong.set` 用 `U.putLongVolatile`（JDK-8180620 注释）。
- `AtomicInteger`/`AtomicLong` 的 `getAndIncrement`/`decrementAndGet` 等走 `U.getAndAddInt/Long`；`getAndSet` 返回旧值；`incrementAndGet` 返回新值；`compareAndExchange` 返回 witness 值（成功等于 expected，失败等于当前值）；`getAndUpdate`/`updateAndGet`/`getAndAccumulate`/`accumulateAndGet` 是 `weakCompareAndSetVolatile` + `haveNext` 优化的 CAS 循环，函数必须无副作用。
- 弱 CAS 在 JDK 9+ 拆成 Plain/Acquire/Release/Volatile 四个档位；旧 `weakCompareAndSet` 在 JDK 25 已 `@Deprecated(since="9")` 且落到 Plain 实现；不要把它当 volatile 同步。弱 CAS 允许虚假失败，只适合循环重试。
- `AtomicBoolean` 内部是 `volatile int value`（0/1），通过 `VarHandle` 操作；`AtomicReference` 通过 `VarHandle` 操作 `volatile V value`，CAS 按引用身份 `==` 比较、允许 `null`；`AtomicReference` 只保证引用替换原子，不保证对象内部字段。
- `AtomicIntegerArray`/`AtomicLongArray`/`AtomicReferenceArray` 使用 `MethodHandles.arrayElementVarHandle`，构造器 clone 传入数组，提供元素级原子操作；不保证整数组原子，相邻元素可能伪共享。
- `AtomicStampedReference`（ref + int stamp）与 `AtomicMarkableReference`（ref + boolean mark）把不可变 `Pair` 放在 `volatile` 字段，通过 `VarHandle` CAS 整个 Pair；`get(stampHolder)`/`get(markHolder)` 读同一 Pair 快照；`compareAndSet` 同时匹配 ref 身份与 stamp/mark；`attemptStamp`/`attemptMark` 只匹配 ref 身份；用于解决 `A → B → A` 的 ABA。
- `LongAdder`/`LongAccumulator`/`DoubleAdder`/`DoubleAccumulator` 继承 `Striped64`：`base` + `Cell[] cells` + `cellsBusy` 自旋锁；`Cell` 带 `@jdk.internal.vm.annotation.Contended`，`cas` 用 `weakCompareAndSetRelease`；`add` 先 CAS base，失败后按 `ThreadLocalRandom` 的 probe 散列到 Cell，冲突时 `longAccumulate` 初始化/安装/扩容（每次翻倍、上限 NCPU）并 `advanceProbe`；控制面 `cellsBusy` 不是阻塞锁。
- `LongAdder.sum()` 依次读 base 和每个 Cell 相加，无锁无版本，**不是原子快照**；`reset()`/`sumThenReset()` 同样只适合静止点；`LongAdder` 序列化通过 `SerializationProxy` 只保存 `sum()` 结果。
- `LongAccumulator` 用 `LongBinaryOperator` 折叠 base 与 Cell，更新顺序不保证，函数应无副作用、可结合、可交换；`DoubleAdder` 用 long 位模式存 double，浮点非结合性导致结果可能按 ulp 级别偏差，不适合数值稳定求和。
- JDK 25 实现状态：`AtomicInteger`/`AtomicLong`/FieldUpdater/`ThreadLocalRandom` 仍用 `Unsafe`；`AtomicBoolean`/`AtomicReference`/数组/Stamped/Markable/`Striped64` 已用 `VarHandle`（`MhUtil.findVarHandle` 或 `arrayElementVarHandle`）与 `SharedSecrets`。

## Pitfalls Checklist

1. **把 `AtomicReference.compareAndSet` 当 `equals` 比较**：它比较引用身份 `==`；内容相等的新对象不会匹配 expected，必须用同一个引用或自己写内容比较循环（注意循环中对象可能被并发替换）。
2. **以为原子类能保证多变量事务**：两个 `AtomicInteger` 的更新之间没有原子性；涉及多个变量的不变式要用锁、不可变快照整体发布，或设计成单个 `AtomicReference` 指向的状态对象。
3. **把 `lazySet` 当普通 `set` 或以为它延迟执行**：它是 `setRelease`；后续读方若没有 acquire 配对，不保证立即看到新值，也不能用于需要强可见性的关键标志。
4. **继续使用已废弃的 `weakCompareAndSet` 并期待 volatile 语义**：JDK 25 中该旧重载已 `@Deprecated(since="9")` 并调用 `...Plain`；要 volatile 语义用 `weakCompareAndSetVolatile`，要发布-获取用 `weakCompareAndSetAcquire`/`Release`。
5. **把弱 CAS 用于一次性初始化/锁**：弱 CAS 即使值未变也可能虚假失败；它只适合本来就会重试的循环。一次性初始化用 `compareAndSet` 或 `VarHandle` 强 CAS。
6. **在 `getAndUpdate`/`updateAndGet` 函数中放副作用**：函数可能因竞争失败/虚假失败被多次调用；日志、计数、修改外部集合、随机数消费都会重复执行。函数也必须返回新值，不能原地修改旧对象。
7. **把 `AtomicReference` 指向可变对象后原地修改字段**：引用没换、CAS 可能不感知；其他线程可能看到部分初始化的字段。多字段状态应整体替换不可变对象，或用 `volatile`/锁保护字段。
8. **用 `AtomicLong` 做高竞争统计计数**：所有线程争同一个 CAS 地址；统计场景优先 `LongAdder`/`LongAccumulator`，但注意 `sum()` 不是原子快照、`reset()` 不能在并发写时调用。
9. **把 `LongAdder.sum()` 当精确全局值用于控制逻辑**：并发更新时 `sum()` 可能漏掉正在发生的更新，或读到不同时刻的部分和；库存、信号量、唯一 ID 等必须用 `AtomicLong` 或锁。
10. **误以为 `LongAdder` 的 Cell 是固定数组或可删除**：`cells` 惰性创建、按需翻倍，达到 NCPU 后不再扩容；空槽不会删除，线程退出后 Cell 可能保留，面向长生命周期实例可接受，但大量短命实例会放大内存占用。
11. **误把 `Striped64.Cell` 当普通 `AtomicLong` 使用**：`Cell` 是包私有、带 `@Contended` 的内部实现细节，只支持 raw/CAS/reset/getAndSet；外部代码不能引用，也不应假设 cells 布局、数量或索引算法固定。
12. **在并发更新时调用 `LongAdder.reset()`/`sumThenReset()`**：这两个方法本质上是 racy 的，会丢失并发更新或返回不完整值；只在确认静止点（所有写线程 join/暂停后）调用。
13. **把 `DoubleAdder.sum()` 用于要求数值稳定的浮点求和**：浮点加法不满足结合律，分片相加顺序不可控，与顺序累加可能有 ulp 级差异；金额等精度敏感场景用整数分或外部归约。
14. **给 `LongAccumulator` 传不满足结合律/交换律或有副作用的函数**：`accumulate` 可能重试多次，分片合并顺序不确定；`(a,b)->a-b`、带状态闭包等不可用；用 `Long::max` 时 identity 传 `Long.MIN_VALUE`。
15. **对 `AtomicStampedReference` 分别调用 `getReference()` 和 `getStamp()`**：两次读之间可能被其他线程更新，读到不一致组合；要一起读用 `get(int[] stampHolder)` 或 `AtomicMarkableReference.get(boolean[] markHolder)`。
16. **把 `AtomicStampedReference` 的 `weakCompareAndSet` 当独立同步原语**：JDK 25 实现虽委托强 `compareAndSet`，Javadoc 仍按弱语义声明（可能虚假失败、无顺序保证）；同步发布请直接用 `compareAndSet`。
17. **以为 `AtomicStampedReference` 永远不会 ABA**：stamp 是 32 位 int，2^32 次成功后回绕；`AtomicMarkableReference` 只有 1 bit，翻转两次回到原 mark；极高更新频率或只需“是否改过”之外的语义时，要评估回绕窗口。
18. **认为 `AtomicStampedReference`/`AtomicMarkableReference` 可序列化**：两者类声明未实现 `Serializable`；需要持久化时自行保存 `(reference, stamp/mark)` 数据并在恢复时重建。
19. **数组原子类误用相邻元素做热点计数**：`AtomicIntegerArray` 相邻元素可能共享缓存行，多个线程 CAS 相邻槽位会伪共享；分片计数用 `LongAdder` 或按缓存行间隔分散，避免用紧邻下标做 per-thread 计数。
20. **构造 `Atomic*Array` 后以为修改原数组会反映到原子数组**：构造器 `array.clone()` 防御性复制，之后两份数组互不影响；需要共享数组就别用原子数组的拷贝构造器，或自行控制发布同步。
21. **FieldUpdater 更新非 volatile 字段或跨访问权限调用**：`newUpdater` 会抛异常（字段类型不匹配、非 volatile、不可访问）；并且 FieldUpdater 只保证经同一 updater 的 `compareAndSet`/`set` 原子，外部直接写该字段仍可能破坏原子性；能直接包 `AtomicInteger` 时别过度使用 FieldUpdater。
22. **默认所有原子类内部都是 Unsafe 或都已 VarHandle 化**：JDK 25 实际是混合状态：`AtomicInteger`/`AtomicLong`/FieldUpdater/`ThreadLocalRandom` 仍用 Unsafe；`AtomicBoolean`/`AtomicReference`/数组/Stamped/Markable/`Striped64` 用 VarHandle；写源码结论前看字段声明和静态初始化块。
23. **把 `AtomicInteger`/`AtomicLong` 当 `Integer`/`Long` 使用**：它们不定义 `equals`/`hashCode`/`compareTo`，不能作为哈希键或排序值集合；需要不可变值请用 `Integer`/`Long`，需要原子更新再用原子类。
24. **在 `compareAndSet` 失败后立刻再读并假设值没变**：失败可能因为其他线程改了值，也可能只是弱 CAS 虚假失败；用 `compareAndExchange` 拿 witness 或重新 `get()` 后再判断，循环中必须处理值被多次改变的情况。

## Links

- [Concurrency](/docs/CS/Java/JDK/Concurrency/Concurrency.md)
- [VarHandle](/docs/CS/Java/JDK/Concurrency/VarHandle.md)
- [volatile](/docs/CS/Java/JDK/Concurrency/volatile.md)
- [JMM](/docs/CS/Java/JDK/Concurrency/JMM.md)
- [AQS](/docs/CS/Java/JDK/Concurrency/AQS.md)
- [ThreadLocalRandom](/docs/CS/Java/JDK/Concurrency/ThreadLocalRandom.md)

## References

1. [OpenJDK jdk25u: AtomicInteger.java (jdk-25.0.5-ga)](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/java.base/share/classes/java/util/concurrent/atomic/AtomicInteger.java)
2. [OpenJDK jdk25u: AtomicLong.java (jdk-25.0.5-ga)](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/java.base/share/classes/java/util/concurrent/atomic/AtomicLong.java)
3. [OpenJDK jdk25u: AtomicReference.java (jdk-25.0.5-ga)](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/java.base/share/classes/java/util/concurrent/atomic/AtomicReference.java)
4. [OpenJDK jdk25u: AtomicStampedReference.java (jdk-25.0.5-ga)](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/java.base/share/classes/java/util/concurrent/atomic/AtomicStampedReference.java)
5. [OpenJDK jdk25u: Striped64.java (jdk-25.0.5-ga)](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/java.base/share/classes/java/util/concurrent/atomic/Striped64.java)
6. [OpenJDK jdk25u: LongAdder.java (jdk-25.0.5-ga)](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/java.base/share/classes/java/util/concurrent/atomic/LongAdder.java)