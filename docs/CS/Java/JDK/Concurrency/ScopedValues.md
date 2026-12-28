## Introduction

`ScopedValue<T>` 是 JDK 25 正式转正（JEP 506）的**不可变、有界生命周期、按线程绑定**的隐式参数机制。它用来替代 [ThreadLocal](/docs/CS/Java/JDK/Concurrency/ThreadLocal.md) 在“请求上下文”这类场景中的用法：调用方用 `ScopedValue.where(key, value).run(...)` 或 `.call(...)` 打开一个动态作用域，作用域内被调用的任意深度的代码都可以通过 `key.get()` 读取值；`run` / `call` 返回（正常或异常）时绑定自动恢复，不需要手写 `remove()`。

它与 Project Loom 的另外两个组件配套： [VirtualThread](/docs/CS/Java/JDK/Concurrency/VirtualThread.md) 提供海量轻量线程，[StructuredTaskScope](/docs/CS/Java/JDK/Concurrency/StructuredTaskScope.md) 负责把子任务生命周期约束在父作用域内；`ScopedValue` 则让请求上下文沿调用链和结构化子任务传播，同时保持单向、不可变和有界。JEP 506 对前几轮预览的 API 只做了一处显式收紧：`ScopedValue.orElse(null)` 不再接受 `null` 参数。

先看 API 的最小形态：

```java
public final class ScopedValue<T> {
    // 只有一个 final int hash；不保存任何“当前值”
    private final int hash;
    @Override public int hashCode() { return hash; }

    public static <T> ScopedValue<T> newInstance();
    public static <T> Carrier where(ScopedValue<T> key, T value);
    public T get();
    public boolean isBound();
    public T orElse(T other);
    public <X extends Throwable> T orElseThrow(Supplier<? extends X> exceptionSupplier) throws X;
}
```

`ScopedValue` 本身只是一个 key：`newInstance()` 创建一个新 key，`where(...)` 不绑定到线程，而是返回一个不可变的 `Carrier`（一组映射）；真正让绑定生效的是 `Carrier.run(Runnable)` 或 `Carrier.call(CallableOp)`。`Carrier` 还提供 `get(ScopedValue)` 读取这组映射，以及链式 `where(...)` 继续追加映射。整条关系如下：

```java
private static final ScopedValue<String> CURRENT_USER = ScopedValue.newInstance();

ScopedValue.where(CURRENT_USER, "alice")
           .run(() -> handleRequest());  // 这里才真正绑定；返回后恢复

void handleRequest() {
    String user = CURRENT_USER.get();    // 深层方法直接读取
}
```

| 类型 / 方法 | 作用 | 关键点 |
| :-- | :-- | :-- |
| `ScopedValue.newInstance()` | 创建 key | key 通常声明为 `private static final`；key 本身不存值 |
| `ScopedValue.where(key, value)` | 构造单条映射的 `Carrier` | 不绑定线程；`value` 允许为 `null`，`key` 为 `null` 抛 NPE |
| `Carrier.where(key, value)` | 追加/覆盖映射，返回新 `Carrier` | `Carrier` 不可变且线程安全；重复 key 时后加入的在前，读取时遮蔽旧值 |
| `Carrier.run(Runnable)` | 在当前线程绑定整组映射后执行 | 无返回值；异常照常传播；退出恢复原绑定 |
| `Carrier.call(CallableOp)` | 在当前线程绑定整组映射后执行并返回结果 | 可抛受检异常 `X`；退出恢复原绑定 |
| `ScopedValue.get()` | 读当前线程的最内层绑定 | 未绑定抛 `NoSuchElementException("ScopedValue not bound")` |
| `ScopedValue.isBound()` / `orElse` / `orElseThrow` | 读当前线程绑定并提供缺省策略 | 不绑定不抛；JDK 25 起 `orElse(null)` 抛 NPE |
| `Carrier.get(key)` | 只在这份 `Carrier` 映射里查找 | 不读线程当前绑定；找不到抛 `NoSuchElementException("No mapping present")` |
| `CallableOp<T,X>` | `@FunctionalInterface`：`T call() throws X` | 用于 `Carrier.call`，支持泛型受检异常 |

<div style="text-align: center;">

![ScopedValue 的 key、Carrier、Snapshot 与线程绑定模型](./img/scopedvalue-data-model-sketch.svg)

<p style="text-align: center;">图 1. ScopedValue 数据模型：ScopedValue 只是带 hash 的 key；Carrier 是不可变映射链表，where 在表头追加并维护累积 bitmask；Snapshot 是不可变动态作用域链，prev 指向外层快照；Thread.scopedValueBindings 指向当前 Snapshot，Snapshot.find 借助 bitmask 快筛后按 key 身份匹配；Thread.scopedValueCache 是每线程的 key/value 查找缓存</p>

</div>

## Data Model: ScopedValue, Carrier, Snapshot, and Thread State

### The ScopedValue Key

`ScopedValue` 的字段只有一个 `int hash`：

```java
public final class ScopedValue<T> {
    private final int hash;
    @Override
    public int hashCode() { return hash; }
    private ScopedValue() {
        this.hash = generateKey();
    }
    public static <T> ScopedValue<T> newInstance() {
        return new ScopedValue<T>();
    }
    ...
}
```

`generateKey()` 使用一个 32 位 Marsaglia xor-shift 生成器，从 `nextKey = 0xf0f0_f0f0` 出发，保证在 `2**32 - 1` 周期内不重复：

```java
private static int nextKey = 0xf0f0_f0f0;
private static synchronized int generateKey() {
    int x = nextKey;
    do {
        x ^= x >>> 12;
        x ^= x << 9;
        x ^= x >>> 23;
    } while (Cache.primarySlot(x) == Cache.secondarySlot(x));
    return (nextKey = x);
}
```

循环条件 `Cache.primarySlot(x) == Cache.secondarySlot(x)` 是为了让同一个 key 的两个候选缓存位置互不相同：缓存查找会分别尝试 `primarySlot` 与 `secondarySlot` 两个位置，如果二者相等，相当于只有一个候选槽位，get 的命中率与替换策略都会退化。`ScopedValue` 没有重写 `equals`，所有 key 比较都靠引用身份（源码里多处是 `==`），因此 `ScopedValue` 实例本身就是不可混淆的“能力（capability）”对象：

- 谁能访问这个 `ScopedValue` 对象，谁就能 `where` 绑定它、`get` 读取它；
- 通常把它放在 `private static final` 字段里，只让本类（或同一个 nest）的代码持有；
- 不要把它当成普通的可重建标记使用，也不要跨库暴露可写入口。

### Carrier: Immutable Binding Map

`Carrier` 是 `ScopedValue.where` 的返回值，代表“一组待绑定的映射”。它不是可变 Map，而是一条由不可变节点组成的单向链表：

```java
public static final class Carrier {
    final int bitmask;
    final ScopedValue<?> key;
    final Object value;
    final Carrier prev;
    Carrier(ScopedValue<?> key, Object value, Carrier prev) {
        this.key = key;
        this.value = value;
        this.prev = prev;
        int bits = key.bitmask();
        if (prev != null)
            bits |= prev.bitmask;
        this.bitmask = bits;
    }
    private static <T> Carrier where(ScopedValue<T> key, T value, Carrier prev) {
        return new Carrier(key, value, prev);
    }
    public <T> Carrier where(ScopedValue<T> key, T value) {
        return where(key, value, this);
    }
    static <T> Carrier of(ScopedValue<T> key, T value) {
        return where(key, value, null);
    }
}
```

关键语义：

- **`where` 只构造新对象，不改原 Carrier**：`carrier.where(k, v)` 返回一个新的 `Carrier`，`prev` 指向旧的 `this`；因此可以通过 `ScopedValue.where(k1, v1).where(k2, v2)` 一次绑定多个值，比嵌套写多个 `run` 更高效，也更易读（JEP 506 明确推荐这种形式）。
- **重复 key 依次遮蔽**：链表顺序是“后加入的在前”。如果同一份映射里先 `where(K, "a")` 再 `where(K, "b")`，新的 Carrier 节点头插在前面；`Carrier.get(K)` 从末尾向前遍历时先遇到 `"b"`，所以读到的结果是 `"b"`。线程内的嵌套 `run` / `call` 则是另一个维度（新 `Snapshot` 包住旧 `Snapshot`），同样是最内层优先。
- **`Carrier.get(key)` 只读本 Carrier 映射**：

```java
@SuppressWarnings("unchecked")
public <T> T get(ScopedValue<T> key) {
    var bits = key.bitmask();
    for (Carrier carrier = this;
         carrier != null && containsAll(carrier.bitmask, bits);
         carrier = carrier.prev) {
        if (carrier.getKey() == key) {
            Object value = carrier.get();
            return (T) value;
        }
    }
    throw new NoSuchElementException("No mapping present");
}
```

它不读取当前线程的绑定，不要求调用方处在任何 `run` / `call` 中；`Carrier` 对象本身相当于一份“绑定配方”，可以在作用域外持有、传递或复用（`Carrier` 不可变且线程安全）。找不到 key 时抛 `NoSuchElementException("No mapping present")`，与 `ScopedValue.get()` 的 `"ScopedValue not bound"` 是不同消息，排查时要注意区分。
- **`value` 可以为 `null`**：javadoc 明确写了 `value, can be null`；`Carrier` 构造器没有对 value 做检查，所以 `ScopedValue.where(K, null)` 是合法的绑定，绑定期间 `K.isBound()` 为 `true`、`K.get()` 返回 `null`，这与未绑定（`isBound()` 为 `false`、`get()` 抛异常）完全不同。但 `ScopedValue.orElse(null)` 在 JDK 25 已被 `Objects.requireNonNull(other)` 拒绝，这是一个容易踩的边界。
- **`bitmask` 是累积的**：每个 Carrier 节点的 `bitmask` 是自身 key 的位掩码与 `prev.bitmask` 的按位或，所以任何一个节点都携带“从该节点到表尾所有映射可能涉及的缓存槽位”；遍历时 `containsAll(carrier.bitmask, bits)` 失败即可提前停止，说明剩余链表不可能包含目标 key。

### Snapshot: The Dynamic Scope Chain

`ScopedValue` 的包私有内部类 `Snapshot` 才代表线程当前生效的绑定栈：

```java
static final class Snapshot {
    final Snapshot prev;
    final Carrier bindings;
    final int bitmask;
    private static final Object NIL = new Object();
    static final Snapshot EMPTY_SNAPSHOT = new Snapshot();

    Snapshot(Carrier bindings, Snapshot prev) {
        this.prev = prev;
        this.bindings = bindings;
        this.bitmask = bindings.bitmask | prev.bitmask;
    }
    protected Snapshot() {  // EMPTY_SNAPSHOT 专用
        this.prev = null;
        this.bindings = null;
        this.bitmask = 0;
    }
    Object find(ScopedValue<?> key) {
        int bits = key.bitmask();
        for (Snapshot snapshot = this;
             containsAll(snapshot.bitmask, bits);
             snapshot = snapshot.prev) {
            for (Carrier carrier = snapshot.bindings;
                 carrier != null && containsAll(carrier.bitmask, bits);
                 carrier = carrier.prev) {
                if (carrier.getKey() == key) {
                    Object value = carrier.get();
                    return value;
                }
            }
        }
        return NIL;
    }
}
```

读法：

1. **`Snapshot` 是动态作用域的不可变链**：外层 `run` 产生 `S1`；其内部再 `run` 产生 `S2`，`S2.prev == S1`。`S2` 的 `bitmask` 是 `S2.bindings.bitmask | S1.bitmask`，即包含从当前到最外层所有可能涉及的 key 槽位。
2. **`find` 由内向外找**：外层循环按 `Snapshot` 从内向外，内层循环按 `Carrier` 从新到旧；只要某层累积 `bitmask` 不包含目标 key 的两个候选位，就能直接跳过整层甚至停止，因为 `prev` 的位集合已经包含在当前 `bitmask` 中。
3. **key 比较是引用相等**：`carrier.getKey() == key`，不依赖 `equals`。这意味着两个不同 `newInstance()` 出来的 `ScopedValue` 即使泛型类型相同也不是同一个 key；反过来，`ScopedValue` 对象本身就是身份。
4. **`NIL` 是“未绑定”哨兵**：`return NIL` 并不返回 `null`；因此绑定值本身为 `null` 时 `find` 返回 `null`，可以明确区分“bound to null”与“unbound”。`EMPTY_SNAPSHOT` 的 `bindings == null`、`bitmask == 0`，`containsAll(0, bits)` 对非零 `bits` 为 false，所以查找直接失败返回 `NIL`。
5. **`Snapshot` 只读**：没有 setter；一次 `run` / `call` 的进入与退出不是修改旧快照，而是把线程的当前快照指针指向新快照，再在 `finally` 中恢复旧指针。

### Thread Binding State and Per-Thread Cache

`ScopedValue` 把当前快照存在 `Thread` 上，查找时通过 `Thread.scopedValueBindings()` 读取；同时每个线程还有一个懒分配的 `Object[]` 查找缓存，通过 `Thread.scopedValueCache()` / `Thread.setScopedValueCache(...)` 访问。源码把 `Thread.scopedValueBindings` 的取值概括为四种状态：

```java
private static final Object NEW_THREAD_BINDINGS = Thread.class; // must match j.l.Thread
private static Snapshot scopedValueBindings() {
    // Bindings can be in one of four states:
    // 1: class Thread: new Thread, no scoped values ever bound, none inherited
    // 2: EmptySnapshot.SINGLETON: effectively an empty binding
    // 3: A Snapshot instance: contains one or more bindings
    // 4: null: there may be bindings, but we don't know where;
    //           invoke Thread.findScopedValueBindings() to walk the stack
    Object bindings = Thread.scopedValueBindings();
    if (bindings == NEW_THREAD_BINDINGS) {
        return Snapshot.EMPTY_SNAPSHOT;
    }
    if (bindings == null) {
        bindings = Thread.findScopedValueBindings();
        if (bindings == NEW_THREAD_BINDINGS || bindings == null) {
            bindings = Snapshot.EMPTY_SNAPSHOT;
        }
        Thread.setScopedValueBindings(bindings);
    }
    assert (bindings != null);
    return (Snapshot) bindings;
}
```

- **`NEW_THREAD_BINDINGS`（即 `Thread.class` 哨兵）**：新建线程尚未绑定、也没有继承任何绑定。用 `Thread.class` 这个特殊对象作哨兵，比 `null` 多区分了一个状态（`null` 留给“绑定可能存在但位置未知”）；源码注释特意提醒该常量必须与 `java.lang.Thread` 中声明一致。
- **`EMPTY_SNAPSHOT`**：明确为空绑定，但已经进入过统一状态机，与“全新线程”区分开。
- **`Snapshot`**：有绑定时，直接指向当前最内层快照。
- **`null`**：表示当前线程可能有绑定，但 `Thread` 字段暂时不知道具体位置；此时调用 `Thread.findScopedValueBindings()`（native / intrinsic，沿栈查找绑定快照），如果栈里也找不到（返回 `null` 或 `NEW_THREAD_BINDINGS`）则落到 `EMPTY_SNAPSHOT`，否则写回线程字段。源码注释直接把这种状态定义为需要沿栈查找；不要把它当成“未绑定”。

`Thread.setScopedValueBindings`、`Thread.scopedValueCache`、`Thread.setScopedValueCache`、`Thread.findScopedValueBindings` 与 `Thread.ensureMaterializedForStackWalk(Object)` 是 `Thread` 暴露给 `java.lang` 包内和 VM 的支撑方法；`runWith` 在设置新快照后会调用 `Thread.ensureMaterializedForStackWalk(newSnapshot)`，确保需要走栈时能正确看到相关栈帧。

## Binding Lifecycle: where, run, and call

### Building the Carrier Before Binding

`ScopedValue.where` 是一个静态工厂，不绑定任何线程：

```java
public static <T> Carrier where(ScopedValue<T> key, T value) {
    return Carrier.of(key, value);
}
```

所以下面两段代码的时序完全不同：

```java
// 只是构造一份不可变映射，不改变当前线程绑定
ScopedValue.Carrier c = ScopedValue.where(USER, "alice");
// 可以在这里读 Carrier 自身的映射，与线程无关
String v = c.get(USER);              // "alice"

// 进入作用域后才绑定到当前线程
c.run(() -> handleRequest());        // 内部 USER.get() == "alice"
// 这里 USER 恢复为未绑定（或外层值）
```

同一份 `Carrier` 可以重复使用（例如在常量或配置对象里预先构造好），每次 `run` / `call` 都会在当前线程压入一个新 `Snapshot`，退出时恢复原快照；`Carrier` 本身不会被修改。多个值一起绑定时，推荐：

```java
ScopedValue.where(USER, "alice")
           .where(TENANT, "acme")
           .where(TRACE_ID, traceId)
           .run(() -> handleRequest());
```

### Entering a Scope: runWith

`Carrier.run` 与 `Carrier.call` 都做三件事：参数判空、失效缓存、把快照推进一位，然后进入 `runWith`：

```java
public <R, X extends Throwable> R call(CallableOp<? extends R, X> op) throws X {
    Objects.requireNonNull(op);
    Cache.invalidate(bitmask);
    var prevSnapshot = scopedValueBindings();
    var newSnapshot = new Snapshot(this, prevSnapshot);
    return runWith(newSnapshot, op);
}

public void run(Runnable op) {
    Objects.requireNonNull(op);
    Cache.invalidate(bitmask);
    var prevSnapshot = scopedValueBindings();
    var newSnapshot = new Snapshot(this, prevSnapshot);
    runWith(newSnapshot, op);
}

@Hidden
@ForceInline
private <R, X extends Throwable> R runWith(Snapshot newSnapshot, CallableOp<R, X> op) {
    try {
        Thread.setScopedValueBindings(newSnapshot);
        Thread.ensureMaterializedForStackWalk(newSnapshot);
        return ScopedValueContainer.call(op);
    } finally {
        Reference.reachabilityFence(newSnapshot);
        Thread.setScopedValueBindings(newSnapshot.prev);
        Cache.invalidate(bitmask);
    }
}
```

`run` 版本除了返回 `void`、调用 `ScopedValueContainer.run(op)` 之外结构相同。逐步看每个动作的意义：

1. **`Objects.requireNonNull(op)`**：`run(null)` / `call(null)` 立即抛 NPE，不会留下半初始化的绑定状态。
2. **`Cache.invalidate(bitmask)`（进入前）**：即将绑定的这组 key 在每线程缓存里可能保留了旧值（例如外层绑定或更早的作用域），先清掉这些候选槽位，避免进入新作用域后 `get()` 命中过期缓存。
3. **`scopedValueBindings()`**：读取当前线程的 `prevSnapshot`；如果线程字段是 `null` 的不确定状态，会先触发 `Thread.findScopedValueBindings()` 进行栈查找，因此新快照一定挂在正确的旧快照之上。
4. **`new Snapshot(this, prevSnapshot)`**：构造新的最内层快照；它的 `bitmask` 是 `this.bitmask | prevSnapshot.bitmask`，`bindings` 就是本次 Carrier。注意这里**没有复制值**，只是把不可变节点挂到当前线程链的顶部。
5. **`Thread.setScopedValueBindings(newSnapshot)`**：把当前线程字段指向新快照；这是实际“生效”的一步。因为字段在线程对象上，绑定天然是 per-thread 的，其他线程看不到。
6. **`Thread.ensureMaterializedForStackWalk(newSnapshot)`**：确保当栈遍历/物化发生时，这个快照能被找到；它服务于 `Thread.findScopedValueBindings()` 的栈查找路径。
7. **`ScopedValueContainer.call(op)` / `ScopedValueContainer.run(op)`**：执行用户操作，`call` 的结果或异常原样返回/抛出。`runWith` 被标注为 `@Hidden`、`@ForceInline`，源码注释明确说明 VM 把这个方法识别为特殊方法，修改方法名或签名时必须同步更新 `JVM_FindScopedValueBindings()`。
8. **`finally` 中的 `Reference.reachabilityFence(newSnapshot)`**：防止 JIT/GC 把 `newSnapshot` 提前视为不可达而回收或移动失效，确保直到操作结束快照都保持可达（对依赖栈/快照可达性的 VM 机制很重要）。
9. **`Thread.setScopedValueBindings(newSnapshot.prev)`**：恢复外层快照；这就是“作用域退出自动清理”的实现，不依赖用户调用 close。
10. **`Cache.invalidate(bitmask)`（退出后）**：清掉本次作用域可能留在每线程缓存里的内层值，确保退出后 `get()` 回到外层绑定或未绑定，而不会继续读取已失效的缓存结果。

`finally` 覆盖正常返回、受检异常、非受检异常和 `Error`，所以绑定恢复不依赖调用方写 try/finally。JEP 506 还解释了为什么没有采用 `AutoCloseable` / try-with-resources 形式：如果用户忘记 `close()`，或在 `StackOverflowError` 时无法保证调用 close，绑定可能泄漏或破坏一致性；`run` / `call` 把进入与退出绑定在 JVM 可保证的控制流里。

### Rebinding and Shadowing

嵌套 `run` / `call` 天然形成 Snapshot 链。假设外层绑定 `USER = "alice"`，内层想临时以 `"bob"` 运行一段逻辑：

```java
private static final ScopedValue<String> USER = ScopedValue.newInstance();

ScopedValue.where(USER, "alice").run(() -> {
    System.out.println(USER.get());              // alice（快照 S1）
    ScopedValue.where(USER, "bob").run(() -> {
        System.out.println(USER.get());          // bob（快照 S2，S2.prev = S1）
    });
    System.out.println(USER.get());              // alice（S2 退出，恢复 S1）
});
// 这里 USER 未绑定
```

- 内层 `Snapshot.find(USER)` 先看 `S2.bindings`（`USER -> bob`），命中即返回，不会继续向外层查找；
- 内层退出时 `finally` 把线程快照恢复成 `S1`，并失效 `USER` 对应的缓存槽位，所以外层再 `get()` 不会误用 `"bob"`；
- 同一层里用 `where(USER, "alice").where(USER, "bob")` 也遵循“后加入者优先”，因为 `Carrier` 是节点头插的链表；
- 子作用域只改变自己线程的 `Thread.scopedValueBindings` 指针，不影响父作用域的其他线程；`Carrier` 本身仍是不可变的，可安全复用。

### Structure Violations and Structured Inheritance

`ScopedValue` 的 javadoc 明确限定跨线程共享的边界：**绑定是 per-thread 的**，跨线程共享只支持“结构化场景”——子线程必须在父线程的有界执行期间内启动并终止。使用 `StructuredTaskScope` 时，创建 scope 时会**捕获**当前的 scoped value bindings（即当时最内层 `Snapshot`），所有通过 `fork` 启动的任务线程都继承这个绑定：

```java
private static final ScopedValue<String> NAME = ScopedValue.newInstance();

ScopedValue.where(NAME, "duke").run(() -> {
    // 这里 NAME == "duke"（当前线程）
    try (var scope = StructuredTaskScope.open()) {
        scope.fork(() -> { NAME.get(); return "a"; }); // 继承快照，读到 "duke"
        scope.fork(() -> { NAME.get(); return "b"; }); // 继承同一份快照
        scope.join();
    }
});
```

继承的实现语义可以理解为“复制指针”而不是“复制值表”：子线程线程对象拿到父作用域捕获的 `Snapshot` 引用，`Snapshot` / `Carrier` 都是不可变链表，因此不需要像 `InheritableThreadLocal` 那样为每个子线程复制 map。子线程自己再 `where(...).run(...)` 会为子线程自己建立新 `Snapshot`，不会修改父线程绑定，也不会把修改传回父线程。前提是共享的 `value` 必须**不可变**，或者对它所有访问都做了足够同步。

边界情况：

- **普通 `new Thread(...)` / `ExecutorService` / `ForkJoinPool` 不支持继承**：JEP 506 明确说 legacy 线程管理类不保证子线程在父作用域退出前结束，因此不支持 scoped value 继承；这些线程看到的是自己线程上的绑定状态（新线程通常是未绑定）。需要时只能显式捕获不可变上下文并通过参数/字段传递。
- **结构化 scope 必须关闭**：`Carrier.run` / `call` 的 javadoc 规定，如果操作直接或间接创建了 `StructuredTaskScope` 却没有 `close()`，在操作完成（正常或异常）时会被检测为 **structure violation**：底层 scope 会被关闭，然后抛出 `StructureViolationException`。这样保证不会有子任务在父 `run` 退出、绑定失效之后还悬挂着。使用 `try (var scope = StructuredTaskScope.open()) { ... }` 是必须的。
- **JDK 25 的预览边界**：`ScopedValue` 本身在 JDK 25 是正式 API（JEP 506），不需要预览标志；`StructuredTaskScope` 仍是第五次预览（JEP 505），`StructureViolationException` 源码也标注了 `@PreviewFeature(STRUCTURED_CONCURRENCY)`（`@since 21`）。要使用 `StructuredTaskScope`、`Subtask` 或显式 catch `StructureViolationException`，需要按 JDK 25 预览特性启用 `--enable-preview`。
- **父线程在 fork 后重绑定**：scope 捕获的是**创建 scope 时**的绑定快照；之后父线程自己再开新作用域，不会改变已捕获的 scope 快照。结构化并发要求 join / close 完成后再离开外层 `run`，因此子任务期间绑定的生命周期仍在父作用域内。

<div style="text-align: center;">

![ScopedValue 从 where 构造 Carrier 到 run/call 压栈与 finally 恢复的生命周期](./img/scopedvalue-runwith-lifecycle-sketch.svg)

<p style="text-align: center;">图 2. ScopedValue 绑定生命周期：where 先构造不可变 Carrier；run/call 先 invalidate 缓存、读取外层 Snapshot、构造新 Snapshot；runWith 在 try 中设置线程绑定、物化栈、执行用户操作，finally 保证 reachabilityFence、恢复 prev 快照并再次 invalidate；嵌套作用域形成链式重绑定，StructuredTaskScope 捕获创建时快照并在 fork 线程只读继承</p>

</div>

## Lookup Path: get, isBound, and orElse

### Fast Path: Per-Thread Cache

`ScopedValue.get()` 先查每线程缓存，再走慢路径：

```java
@ForceInline
@SuppressWarnings("unchecked")
public T get() {
    Object[] objects;
    if ((objects = scopedValueCache()) != null) {
        int n = (hash & Cache.SLOT_MASK) * 2;
        if (objects[n] == this) {
            return (T)objects[n + 1];
        }
        n = ((hash >>> Cache.INDEX_BITS) & Cache.SLOT_MASK) * 2;
        if (objects[n] == this) {
            return (T)objects[n + 1];
        }
    }
    return slowGet();
}

@SuppressWarnings("unchecked")
private T slowGet() {
    Object value = scopedValueBindings().find(this);
    if (value == Snapshot.NIL) {
        throw new NoSuchElementException("ScopedValue not bound");
    }
    Cache.put(this, value);
    return (T)value;
}
```

缓存结构与会话规则：

- 每线程缓存是一个 `Object[]`，长度 `CACHE_TABLE_SIZE * 2`，偶数下标放 key，奇数下标放 value；
- 对当前 key，先查 `primary` 候选槽位：`(hash & SLOT_MASK) * 2`；再查 `secondary` 候选槽位：`((hash >>> 4) & SLOT_MASK) * 2`；两次都做 `objects[n] == this` 身份比较；
- 命中时直接返回 `objects[n + 1]`，因此**绑定值为 `null` 时也会在缓存中命中并返回 `null`**；缓存中 key 非 null 就代表“已绑定”，这与未绑定（key 槽为 null 或指向别的 key）不同；
- 缓存未命中（或该线程尚无缓存）时进入 `slowGet()`：从当前线程 `scopedValueBindings()` 取 Snapshot，执行 `Snapshot.find(this)`；若得到 `NIL` 抛 `NoSuchElementException`，否则调用 `Cache.put(this, value)` 放进缓存并返回；
- `get()` 本身不检查绑定值是否为 null，也不在未命中时写负缓存；每个线程缓存延迟在第一次 `Cache.put` 时分配，所以从未调用过 `get()` / `isBound()` 的子线程不会额外占用这个数组。

`isBound`、`orElse`、`orElseThrow` 共用 `findBinding()`：

```java
private Object findBinding() {
    Object[] objects = scopedValueCache();
    if (objects != null) {
        int n = (hash & Cache.SLOT_MASK) * 2;
        if (objects[n] == this) return objects[n + 1];
        n = ((hash >>> Cache.INDEX_BITS) & Cache.SLOT_MASK) * 2;
        if (objects[n] == this) return objects[n + 1];
    }
    Object value = scopedValueBindings().find(this);
    boolean found = (value != Snapshot.NIL);
    if (found) Cache.put(this, value);
    return value;
}

public boolean isBound() {
    Object obj = findBinding();
    return obj != Snapshot.NIL;
}

public T orElse(T other) {
    Objects.requireNonNull(other);
    Object obj = findBinding();
    if (obj != Snapshot.NIL) {
        @SuppressWarnings("unchecked")
        T value = (T) obj;
        return value;
    } else {
        return other;
    }
}

public <X extends Throwable> T orElseThrow(Supplier<? extends X> exceptionSupplier) throws X {
    Objects.requireNonNull(exceptionSupplier);
    Object obj = findBinding();
    if (obj != Snapshot.NIL) {
        @SuppressWarnings("unchecked")
        T value = (T) obj;
        return value;
    } else {
        throw exceptionSupplier.get();
    }
}
```

- 三个方法都不用 `get()` 的“未绑定直接抛”策略：`isBound` 只返回布尔值；`orElse` 返回 fallback；`orElseThrow` 由调用方提供异常工厂；
- **JDK 25 的 `orElse(null)` 会抛 `NullPointerException`**：`Objects.requireNonNull(other)` 是 JEP 506 相对之前预览版的变化；如果要表达“缺失时返回 null”，用 `isBound() ? get() : null`，或使用一个非空哨兵对象；
- 绑定值为 `null` 时：`isBound()` 返回 `true`；`orElse(other)` 返回 `null`（因为 `obj != NIL`），而不是 `other`；`orElseThrow(...)` 不会调用异常工厂。这正是源码用 `Snapshot.NIL` 哨兵而不是 `null` 判空的原因；
- 未绑定时 `get()` 抛 `NoSuchElementException("ScopedValue not bound")`；`Carrier.get(key)` 在映射里没有 key 时抛 `NoSuchElementException("No mapping present")`；两者场景不同，捕获时不要混用判断逻辑。

### Cache Internals: put, invalidate, and the Bitmask

缓存大小和两个候选槽位在 `ScopedValue.Cache` 中定义：

```java
private static final class Cache {
    static final int INDEX_BITS = 4;          // must be power of 2
    static final int TABLE_SIZE = 1 << INDEX_BITS; // 16
    static final int TABLE_MASK = TABLE_SIZE - 1;  // 15
    static final int PRIMARY_MASK = (1 << TABLE_SIZE) - 1; // 0xffff
    private static final int CACHE_TABLE_SIZE, SLOT_MASK;
    private static final int MAX_CACHE_SIZE = 16;

    static {
        final String propertyName = "java.lang.ScopedValue.cacheSize";
        var sizeString = System.getProperty(propertyName, "16");
        var cacheSize = Integer.valueOf(sizeString);
        if (cacheSize < 2 || cacheSize > MAX_CACHE_SIZE) {
            cacheSize = MAX_CACHE_SIZE;
            System.err.println(propertyName + " is out of range: is " + sizeString);
        }
        if ((cacheSize & (cacheSize - 1)) != 0) {  // power of 2
            cacheSize = MAX_CACHE_SIZE;
            System.err.println(propertyName + " must be an integer power of 2: is " + sizeString);
        }
        CACHE_TABLE_SIZE = cacheSize;
        SLOT_MASK = cacheSize - 1;
    }
    ...
}
```

`Cache.bitmask` 的布局与 `ScopedValue.bitmask()` 配套：

```java
int bitmask() {
    return (1 << Cache.primaryIndex(this)) |
           (1 << (Cache.secondaryIndex(this) + Cache.TABLE_SIZE));
}
static int primaryIndex(ScopedValue<?> key) {
    return key.hash & Cache.TABLE_MASK;          // 低 4 位：0..15
}
static int secondaryIndex(ScopedValue<?> key) {
    return (key.hash >> Cache.INDEX_BITS) & Cache.TABLE_MASK; // 次低 4 位：0..15
}
```

- `bitmask()` 返回一个 32 位 int：低 16 位是主索引候选槽位（`primaryIndex`），高 16 位是副索引候选槽位（`secondaryIndex + TABLE_SIZE`）；一个 key 恰好占两位。
- `Carrier.bitmask` 是 Carrier 链中所有 key 的 `bitmask()` 按位或；`Snapshot.bitmask` 再与 `prev.bitmask` 按位或。因此 `containsAll(mask, keyBits)`（即 `(mask & keyBits) == keyBits`）可以用来判断“这条链上是否可能存在这个 key 的映射”，不满足即可跳过整条链。
- 即使系统属性把 `CACHE_TABLE_SIZE` 配成 8 或 4，`INDEX_BITS` 和 `TABLE_SIZE` 仍是 4/16，`bitmask` 仍按低 4 位编码；实际 `Cache.put` / `get` 使用 `SLOT_MASK = CACHE_TABLE_SIZE - 1` 压缩到真实槽位，`primarySlot` / `secondarySlot` 也使用 `SLOT_MASK`；`invalidate` 用 `index & SLOT_MASK` 把 bitmask 里的位映射到实际槽位。

`Cache.put` 的替换策略：

```java
static void put(ScopedValue<?> key, Object value) {
    Object[] theCache = scopedValueCache();
    if (theCache == null) {
        theCache = new Object[CACHE_TABLE_SIZE * 2];
        setScopedValueCache(theCache);
    }
    int k1 = primarySlot(key);
    int k2 = secondarySlot(key);
    var usePrimaryIndex = chooseVictim();
    int victim = usePrimaryIndex ? k1 : k2;
    int other = usePrimaryIndex ? k2 : k1;
    setKeyAndObjectAt(victim, key, value);
    if (getKey(theCache, other) == key) {
        setKeyAndObjectAt(other, key, value);
    }
}

private static boolean chooseVictim() {
    int r = THREAD_LOCAL_RANDOM_ACCESS.nextSecondaryThreadLocalRandomSeed();
    return (r & 15) >= 5;
}
```

- 每线程缓存未分配时懒分配 `CACHE_TABLE_SIZE * 2` 个 `Object` 槽位；
- 每个 key 只有两个候选槽位 `k1`（primary）和 `k2`（secondary）；随机选择替换哪一个，`(r & 15) >= 5` 的概率是 11/16 ≈ 68.75% 选 primary，5/16 ≈ 31.25% 选 secondary，源码注释称之为“primary 约为 secondary 的两倍”；
- 如果另一个候选槽位里恰好已经有同一个 key（例如前一次命中后留下），同时更新两个槽位，保持两份副本一致；
- 随机种子来自 `ThreadLocalRandom` 的内部 secondary seed（通过 `SharedSecrets` 的 `JavaUtilConcurrentTLRAccess` 访问），不额外创建 `Random` 对象。

`Cache.invalidate` 在进入和退出作用域时被调用，用来清除相关 key 的所有候选槽位：

```java
static void invalidate(int toClearBits) {
    toClearBits = (toClearBits >>> TABLE_SIZE) | (toClearBits & PRIMARY_MASK);
    Object[] objects;
    if ((objects = scopedValueCache()) != null) {
        for (int bits = toClearBits; bits != 0; ) {
            int index = Integer.numberOfTrailingZeros(bits);
            setKeyAndObjectAt(objects, index & SLOT_MASK, null, null);
            bits &= ~1 << index;
        }
    }
}
```

- 先把高 16 位（secondary 候选位）折叠到低 16 位：`(toClearBits >>> TABLE_SIZE) | (toClearBits & PRIMARY_MASK)`，得到所有可能受影响的槽位索引集合；
- 对每个置位 bit，求 `numberOfTrailingZeros`，再用 `index & SLOT_MASK` 映射到当前 `CACHE_TABLE_SIZE` 的真实槽位，把 key 和 value 都清为 `null`；
- 为什么要双向失效：进入新作用域前清旧值防止读到外层/过期的缓存；退出后清内层值防止 `finally` 恢复旧 `Snapshot` 后仍然命中内层结果。`Cache` 只是查找加速结构，语义真相始终在线程的 `Snapshot` 链上；即使缓存被清空，`get()` 也只是退化为一次 `Snapshot.find` 后重新填充。

<div style="text-align: center;">

![ScopedValue 的每线程缓存、bitmask 快筛与 slowGet 流程](./img/scopedvalue-cache-lookup-sketch.svg)

<p style="text-align: center;">图 3. ScopedValue 查找与缓存：get() 先按 hash 的低 4 位与次低 4 位检查每线程 Object[] 缓存的 primary/secondary 两个候选槽位；未命中走 slowGet，借 Snapshot/Carrier 累积 bitmask 跳过不含目标 key 的链段并用 key 身份匹配；命中后 Cache.put 懒分配并按 11/16 对 5/16 的偏向选择替换槽位；进入/退出作用域时 invalidate 折叠 bitmask 清除主副候选槽位</p>

</div>

## Concurrency, Performance, and Migration

### Virtual Threads and Carrier Threads

`ScopedValue` 的绑定属于 `Thread` 对象而不是 OS 载体线程（carrier thread）。虚拟线程在 carrier 上挂载/卸载时，逻辑线程对象和它的 `scopedValueBindings` 字段、`scopedValueCache` 字段仍然跟着虚拟线程走，因此同一段 `where(...).run(...)` 内的代码即使经历 `LockSupport.park` / 阻塞 IO、被 carrier 调度让出后再恢复，仍能读取同一份绑定；carrier 线程切换执行别的虚拟线程时，那些虚拟线程各自读取各自的 `Thread` 字段，不会互相串上下文。

源码/javadoc 提供的相关细节：

- `Thread.ensureMaterializedForStackWalk(newSnapshot)` 在设置新快照后立即调用，配合虚拟线程的栈物化/栈遍历机制，使 `Thread.findScopedValueBindings()` 在需要走栈时能够找到保存的绑定。
- 系统属性 `jdk.preserveScopedValueCache` 默认 `true`：虚拟线程阻塞时保留其 scoped-value 线程缓存；设为 `false` 可以节省大量阻塞虚拟线程的缓存内存，但恢复后每次 `get()` 需要重新填充缓存（速度换空间）。
- 每线程缓存首次真正 `get()`（或 `isBound` 找到绑定）后才会分配 `Object[]`，不要误以为每个虚拟线程默认都带一个 32 元素的数组；但一旦使用，且 `preserveScopedValueCache=true`，缓存会随虚拟线程阻塞一起保留。
- 共享值不要因为“绑定不可变”就认为对象也线程安全：`ScopedValue` 固定的是引用，子线程和父线程看到的是同一个对象引用；如果值是可变的，读写仍要同步或改为不可变对象。

### Cache Tuning and Many Scoped Values

`ScopedValue` 的 javadoc 的 `@implNote` 明确指出它面向**少量** scoped value 的使用：

> Scoped values are designed to be used in fairly small numbers. `get` 先通过外层作用域搜索找到最内层绑定，然后把结果缓存到小型线程局部缓存中；后续 `get` 通常很快。如果程序循环使用大量不同的 scoped value，缓存命中率会很低，性能会变差。

可调项与建议：

- 属性 `java.lang.ScopedValue.cacheSize`：默认 `16`，允许 `2` 到 `16` 之间的 2 的幂；超出范围或不是 2 的幂会被重置为 `16` 并在 `System.err` 打印提示。例如 `-Djava.lang.ScopedValue.cacheSize=8`。这个缓存大小是每个线程一份（按需分配），太多会浪费内存，太少会频繁扫描。
- 属性 `jdk.preserveScopedValueCache`：默认 `true`；大量虚拟线程长期阻塞且内存紧张时可设为 `false`。
- 多个值一起传时，优先定义一个 `record`（例如 `record RequestContext(String user, String tenant, String traceId) {}`）只绑定一个 `ScopedValue<RequestContext>`；这样热路径只缓存一个 key，也更容易保证整体不可变；不要在请求处理循环里为每个请求大量 `newInstance()` 或循环使用很多 key。
- `ScopedValue` 的 `hash` 在创建时生成，key 是 `static final` 时只生成一次；key 不应动态重建，否则既破坏身份匹配也破坏缓存局部性。

### Comparison and Migration Guidance

| 维度 | ThreadLocal | ScopedValue |
| :-- | :-- | :-- |
| 可变性 | 任意层可 `set` / `remove` | 绑定后不可变；下游只能读，不能 `set` |
| 生命周期 | 显式 `remove`，否则随线程存活（池化线程易串号） | 由 `run` / `call` 的 `finally` 自动恢复，区间有界 |
| 子线程传播 | `InheritableThreadLocal` 在创建子线程时复制 map | 仅结构化 `StructuredTaskScope` 捕获快照并沿 `fork` 只读继承；普通 Thread/Executor/ForkJoinPool 不传播 |
| 海量虚拟线程内存 | 每线程一个 map / 槽位，子线程继承需复制 | 每线程一个 Snapshot 指针 + 懒分配小缓存；子线程共享不可变 Snapshot/Carrier |
| 安全性 | key 泄漏后可被任意 `set`；忘记 `remove` 泄漏 | key 作为 capability；无 `set`；退出自动清理 |
| 适用场景 | 真正需要 per-thread 可变状态、缓存昂贵可变对象（如遗留库） | 请求用户、租户、trace id、权限、嵌套事务/递归标记等单向只读上下文 |

迁移时注意：

- 如果原代码依赖 `ThreadLocal.set` 在深层 callee 回写数据给调用方（双向/非结构化数据流），`ScopedValue` 不适用，继续用 `ThreadLocal` 或改成显式返回值。
- 如果原代码依赖 `InheritableThreadLocal` 在 `new Thread` / 线程池创建时自动复制，不能无脑替换：`ScopedValue` 不会自动继承到普通线程；要么改为 `StructuredTaskScope`（JDK 25 需预览），要么显式传递不可变上下文。
- 如果原代码是 per-thread 昂贵可变对象缓存（如旧 `SimpleDateFormat`），它需要长期持有和可变状态，不属于 ScopedValue 的范围；优先换成不可变/线程安全类型（如 `DateTimeFormatter`），否则保留 `ThreadLocal`。
- `InheritableThreadLocal` 的“创建时全量复制 map”在虚拟线程规模下代价高；`ScopedValue` 的结构化捕获只是共享不可变 Snapshot 引用，这是它在 Loom 场景下的主要空间/时间优势。

## Version History and LTS Differences

| 版本 | JEP | 阶段 | 关键点 |
| :-- | :-- | :-- | :-- |
| 20 | 429 | Incubator（孵化） | 首次引入 Scoped Values，位于 `jdk.incubator.concurrent` |
| 21 | 446 | Preview | 移入 `java.lang`，成为预览 API |
| 22 | 464 | Preview | 第二轮预览，继续调整 API |
| 23 | 481 | Preview | 第三轮预览 |
| 24 | 487 | Preview | 第四轮预览；JDK 25 在其基础上做最终收口 |
| 25 | **506** | **Final** | 正式转正；`orElse` 不再接受 `null` 参数；`StructuredTaskScope` 仍按 JEP 505 第五次预览 |

LTS 视角：

| LTS | 状态 |
| :-- | :-- |
| 8 / 11 / 17 | 不存在 `java.lang.ScopedValue`；请求上下文通常依赖 `ThreadLocal` / `InheritableThreadLocal` 或框架自带上下文 |
| 21 | 预览（JEP 446），需要 `--enable-preview`；API 与 JDK 25 最终版有差异，不能按本篇源码口径直接套用 |
| 25 | 正式 API（JEP 506，`@since 25`）；`ScopedValue` 不要求预览标志；`StructuredTaskScope` / `StructureViolationException` 仍属于结构化并发预览（JEP 505 / `@PreviewFeature`），使用它们需要启用预览 |

本篇的源码基线是 `jdk-25.0.5-ga`：`ScopedValue` 位于 `src/java.base/share/classes/java/lang/ScopedValue.java`，使用 `Thread` 的 scoped-value 字段/缓存、`Snapshot` / `Carrier` 不可变链和 `Cache` 每线程缓存；不要把 JDK 25 的 `orElse(null)` 行为、缓存布局或结构化异常细节反推到 21 预览版。旧 LTS 行只描述公共 API 层面的能力边界，不是逐源码核对结论。

## Pitfalls Checklist

1. **`where` 不绑定线程**：`ScopedValue.where(k, v)` 只返回不可变 `Carrier`；必须再调 `run` / `call` 才生效。`Carrier.get(k)` 读的是 Carrier 自己的映射，即使当前线程未处于该作用域也能读到（找不到抛 `NoSuchElementException("No mapping present")`）。
2. **`orElse(null)` 在 JDK 25 抛 NPE**：`orElse` 通过 `Objects.requireNonNull(other)` 拒绝 null；但 **绑定值本身可以是 null**，此时 `isBound()` 为 true、`get()` 返回 null、`orElse(other)` 返回 null（不会走 fallback）。需要区分“未绑定”和“绑定为 null”时不要用 `null` 作哨兵。
3. **`ScopedValue.get()` 与 `Carrier.get()` 的异常不同**：前者未绑定抛 `NoSuchElementException("ScopedValue not bound")`；后者映射中无 key 抛 `NoSuchElementException("No mapping present")`。捕获和日志排查时不要只看异常类型。
4. **普通线程不会继承**：`new Thread`、`ExecutorService`、`ForkJoinPool` 中的任务看不到父线程的 `ScopedValue` 绑定；只有 `StructuredTaskScope.fork` 会继承创建 scope 时捕获的不可变快照。不要把 `ScopedValue` 当作 `InheritableThreadLocal` 的无脑替代品；需要跨普通线程时显式传上下文。
5. **`StructuredTaskScope` 必须关闭**：在 `run` / `call` 内创建了 scope 但没有 `close()`，退出作用域时会被检测为 structure violation，底层 scope 被关闭并抛 `StructureViolationException`；始终使用 try-with-resources，并注意 `StructuredTaskScope` 在 JDK 25 仍是预览 API（需启用 `--enable-preview`）。
6. **绑定不可变 ≠ 值不可变**：`ScopedValue` 只固定引用；父子线程共享同一个值对象。值若可变，读写仍需同步；优先绑定不可变 `record` 或值对象。
7. **`ScopedValue` key 是能力对象**：任何拿到 key 引用的代码都可以 `where(key, ...)` 或 `get()`；保持 key 为 `private static final`，不要跨不可信边界暴露；不要为了“方便”重复 `newInstance()`，key 身份不等，且会破坏缓存局部性。
8. **大量 key 循环使用会让缓存退化**：每线程缓存有默认 16 个槽位（可调 2..16 的 2 的幂），超过局部性后会频繁 `Snapshot.find`；把多个上下文字段合并到一个 `record` / 单个 `ScopedValue` 中，或增大 `-Djava.lang.ScopedValue.cacheSize`（注意每线程内存）。
9. **缓存不是语义来源**：`Cache` 只是每线程加速结构；进入和退出 `run` / `call` 都会按 Carrier 的 `bitmask` 失效候选槽位，慢路径会回退到 `Snapshot.find`。不要通过反射或读 `Thread.scopedValueCache` 来推断绑定状态；绑定状态以 `Thread.scopedValueBindings` 的 Snapshot 链为准。
10. **`Thread.scopedValueBindings == null` 不代表未绑定**：源码注释把 `null` 定义为“可能有绑定，但需 `Thread.findScopedValueBindings()` 沿栈查找”；`NEW_THREAD_BINDINGS`（`Thread.class`）才是全新线程哨兵，`EMPTY_SNAPSHOT` 是明确空绑定。不要用反射/Unsafe 直接读取该字段判断是否有绑定。
11. **`Cache` 会强引用 key/value 直到失效**：进入/退出作用域通过 `Cache.invalidate` 清除，正常路径不会把作用域内的大对象永久留在缓存；但如果线程一直停留在外层作用域内，外层绑定值当然会一直存活，这与作用域生命周期一致。大量阻塞虚拟线程担心缓存占用时可用 `-Djdk.preserveScopedValueCache=false` 权衡速度与内存。
12. **`run` 与 `call` 的异常模型不同**：`run` 接受 `Runnable`，不能抛受检异常；`call` 接受 `CallableOp<T, X>`，`throws X` 可以传播受检异常；两者都要求 op 非 null（否则 NPE），且异常退出仍会在 `finally` 恢复绑定并失效缓存，不要自己再套一层 ThreadLocal 风格的 try/finally 恢复。
13. **不要将 `ScopedValue` 当作事务/锁的可变状态容器**：它没有 `set`，无法把一个作用域内的“提交/回滚标志”回写给外层；需要双向状态时用显式对象/返回值/同步协作，ScopedValue 只负责单向只读上下文传递。
14. **注意 `where(USER, null)` 与 missing key**：`Carrier.where` 允许 value 为 null，`ScopedValue.get()` 返回 null 而不抛异常；`Snapshot.find` 用 `NIL` 哨兵区分两者。若你的代码把 null 当“未设置”，需要自行用额外标记或改用非空哨兵对象。

## Links

- [ThreadLocal](/docs/CS/Java/JDK/Concurrency/ThreadLocal.md)
- [VirtualThread](/docs/CS/Java/JDK/Concurrency/VirtualThread.md)
- [StructuredTaskScope](/docs/CS/Java/JDK/Concurrency/StructuredTaskScope.md)
- [Thread](/docs/CS/Java/JDK/Concurrency/Thread.md)
- [Concurrency](/docs/CS/Java/JDK/Concurrency/Concurrency.md)

## References

1. [OpenJDK jdk25u: ScopedValue.java (jdk-25.0.5-ga)](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/java.base/share/classes/java/lang/ScopedValue.java)
2. [OpenJDK jdk25u: StructuredTaskScope.java (jdk-25.0.5-ga)](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/java.base/share/classes/java/util/concurrent/StructuredTaskScope.java)
3. [JEP 506: Scoped Values](https://openjdk.org/jeps/506)
4. [JEP 505: Structured Concurrency (Fifth Preview)](https://openjdk.org/jeps/505)
5. [Java SE 25 API: java.lang.ScopedValue](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/ScopedValue.html)
6. [JEP 429: Scoped Values (Incubator)](https://openjdk.org/jeps/429)