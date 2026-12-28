## Introduction

`ThreadLocal` 提供线程局部变量（thread-local variable）：每个通过 `get` / `set` 访问它的线程都拥有独立初始化的副本。它通常作为类中的 `private static final` 字段，把用户 ID、事务 ID、TraceId 等状态与当前 [Thread](/docs/CS/Java/JDK/Concurrency/Thread.md) 关联起来；这些值不是“全局变量”，也不是线程之间共享的缓存。

只要线程存活且 `ThreadLocal` 实例可达，线程就隐式持有它在线程局部表中的副本引用；线程结束后，除非还有其他地方引用这些副本，否则副本可被垃圾回收。源码级看，`ThreadLocal` 本身只负责生成 key（`threadLocalHashCode`）与提供 API，真正的值存放在每个 `Thread` 对象持有的 `ThreadLocal.ThreadLocalMap` 里：key 是弱引用的 `ThreadLocal` 实例，value 是强引用的业务对象，冲突用线性探测解决，过期条目（stale entry）在 map 操作时被启发式清理。

![ThreadLocal 架构：Thread 持有的 map 与弱引用 Entry](./img/threadlocal-architecture-sketch.svg)

<p style="text-align: center;">图 1. ThreadLocal 架构：每个 Thread 上有 threadLocals（普通 ThreadLocal）、inheritableThreadLocals（InheritableThreadLocal）两张用户 map，以及 JDK 25 内部 TerminatingThreadLocal 使用的 terminatingThreadLocals 槽位；ThreadLocalMap 的 Entry 继承 WeakReference&lt;ThreadLocal&lt;?&gt;&gt; 作为 key，value 为强引用；ThreadLocal.get/set/remove 按当前线程找到对应 map，首次 get/set 懒创建；JDK 25 通过访问器而非直接字段读写，并在虚拟线程使用 ThreadLocal 时支持 jdk.traceVirtualThreadLocals 栈追踪</p>

> 不要把昂贵且可复用的对象长期缓存在 `ThreadLocal` 里：线程池线程不会随任务结束而销毁，值会一直留在该线程的 map 中。业务请求/任务结束必须在 `finally` 中 `remove()`，或改用有界生命周期的 [ScopedValue](/docs/CS/Java/JDK/Concurrency/ScopedValues.md)。

## Thread and ThreadLocalMap Attachment

### Thread Fields and Accessors

JDK 25 中 `Thread` 持有两张普通线程局部表字段（均为包级访问器封装，字段本身 `private`）：

```java
// java.lang.Thread
private ThreadLocal.ThreadLocalMap threadLocals;
ThreadLocal.ThreadLocalMap threadLocals() { return threadLocals; }
void setThreadLocals(ThreadLocal.ThreadLocalMap map) { threadLocals = map; }

private ThreadLocal.ThreadLocalMap inheritableThreadLocals;
ThreadLocal.ThreadLocalMap inheritableThreadLocals() { return inheritableThreadLocals; }
void setInheritableThreadLocals(ThreadLocal.ThreadLocalMap map) {
    inheritableThreadLocals = map;
}
```

`ThreadLocal` 与 `InheritableThreadLocal` 通过不同 map 槽位隔离：

- 普通 `ThreadLocal.get()` / `set()` 操作 `t.threadLocals()`；
- `InheritableThreadLocal` 覆写 `getMap` / `createMap`，操作 `t.inheritableThreadLocals()`；
- JDK 25 的 `Thread` 内部还有 `terminatingThreadLocals`（`Thread.FieldHolder` 中），供 `jdk.internal.misc.TerminatingThreadLocal` 使用，不是公共 API。

线程终止收尾时，`Thread` 会把 `threadLocals` 与 `inheritableThreadLocals` 置为 `null`，使线程对象与值之间断开强引用；但**线程池线程**不会终止，因此不会触发这一步，只能靠显式 `remove()` 或后续 map 清理。

### JDK 25 getMap / createMap Branches

`ThreadLocal` 的 map 选择逻辑在 JDK 25 增加了 `TerminatingThreadLocal` 分支，其余仍按当前线程取 map：

```java
// java.lang.ThreadLocal
ThreadLocalMap getMap(Thread t) {
    if (this instanceof TerminatingThreadLocal<T>) {
        return t.terminatingThreadLocals();
    } else {
        return t.threadLocals();
    }
}

void createMap(Thread t, T firstValue) {
    var map = new ThreadLocalMap(this, firstValue);
    if (this instanceof TerminatingThreadLocal<T>) {
        t.setTerminatingThreadLocals(map);
    } else {
        t.setThreadLocals(map);
    }
}
```

`TerminatingThreadLocal` 继承 `CarrierThreadLocal`（内部类，绑定当前线程的 carrier thread），在线程终止时回调 `threadTerminated(value)`，用于释放 native 资源等；它属于 `jdk.internal.misc` 内部机制，业务代码不应直接使用。`ThreadLocal.getMap/createMap` 用 `instanceof` 把这类内部 key 路由到 `terminatingThreadLocals`，于是同一套 `get/set/remove` API 能覆盖三种 map 槽位。

### Lazy Creation and Value Lifecycle

`ThreadLocalMap` 不在创建 `ThreadLocal` 时创建，而是在当前线程第一次 `set` 或第一次 `get` 触发初始化时才创建：

```java
// java.lang.ThreadLocal
public T get() {
    return get(Thread.currentThread());
}

private T get(Thread t) {
    ThreadLocalMap map = getMap(t);
    if (map != null) {
        ThreadLocalMap.Entry e = map.getEntry(this);
        if (e != null) {
            @SuppressWarnings("unchecked")
            T result = (T) e.value;
            return result;
        }
    }
    return setInitialValue(t);
}

private T setInitialValue(Thread t) {
    T value = initialValue();
    ThreadLocalMap map = getMap(t);
    if (map != null) {
        map.set(this, value);
    } else {
        createMap(t, value);
    }
    if (this instanceof TerminatingThreadLocal<?> ttl) {
        TerminatingThreadLocal.register(ttl);
    }
    if (TRACE_VTHREAD_LOCALS && t == Thread.currentThread() && t.isVirtual()) {
        printStackTrace();
    }
    return value;
}

public void set(T value) {
    set(Thread.currentThread(), value);
    if (TRACE_VTHREAD_LOCALS && Thread.currentThread().isVirtual()) {
        printStackTrace();
    }
}

private void set(Thread t, T value) {
    ThreadLocalMap map = getMap(t);
    if (map != null) {
        map.set(this, value);
    } else {
        createMap(t, value);
    }
}

public void remove() {
    remove(Thread.currentThread());
}

private void remove(Thread t) {
    ThreadLocalMap m = getMap(t);
    if (m != null) {
        m.remove(this);
    }
}
```

几个直接来自源码的结论：

1. **`initialValue()` 默认返回 `null`**；用 `withInitial(Supplier)` 创建的 `SuppliedThreadLocal` 覆写 `initialValue()` 为 `supplier.get()`，构造时用 `Objects.requireNonNull(supplier)` 拒绝 `null`。
2. `get()` 先走命中快路径；只有未命中时才调用 `setInitialValue(t)`，因此初始值对每个线程首次 `get` 时各计算一次，`Supplier` 本身被多线程共享，其返回对象不能是可变的全局单例。
3. `set()` 不调用 `initialValue()`，直接把给定值写入当前线程的 map；若 map 尚未创建则 `createMap`。
4. `remove()` 不把值置为 `null` 后保留槽位，而是调用 `map.remove(this)`：`e.clear()` 清 key 并 `expungeStaleEntry(i)` 清槽；之后再次 `get()` 会重新执行 `initialValue()`，所以 `initialValue` 可能被同一线程调用多次。
5. `getMap/createMap` 在 `ThreadLocal.get/set/remove` 的底层完成“当前线程 → 对应 map”的路由；`ThreadLocal` 对象本身不保存任何线程的 value，同一 `ThreadLocal` 可以被任意多个线程当作 key 使用。

## ThreadLocalMap Data Structure

### Entry and Structure

`ThreadLocalMap` 是包私有的定制哈希表，只服务于 `ThreadLocal`，不对外暴露 map 操作。它的核心字段和 entry 结构：

```java
static class ThreadLocalMap {
    static class Entry extends WeakReference<ThreadLocal<?>> {
        /** The value associated with this ThreadLocal. */
        Object value;

        Entry(ThreadLocal<?> k, Object v) {
            super(k);
            value = v;
        }
    }

    private static final int INITIAL_CAPACITY = 16; // 必须是 2 的幂
    private Entry[] table;                          // 长度始终为 2 的幂
    private int size = 0;
    private int threshold;                          // 默认 0；setThreshold(len) = len * 2 / 3

    private void setThreshold(int len) {
        threshold = len * 2 / 3;
    }
}
```

- **key 是弱引用**：`Entry` 的主引用字段（`WeakReference.referent`）指向 `ThreadLocal<?>`，因此当业务代码不再持有该 `ThreadLocal` 实例（例如它不是静态字段且局部变量已失效）时，GC 可以回收 key；JDK 25 中 map 多处用 `e.refersTo(key)` / `e.refersTo(null)` 代替 `e.get() == key` / `== null` 判断。
- **value 是强引用**：`Object value` 是普通字段，`Entry` 本身被 `Thread` 的 map 强引用，因此只要槽位还在，value 就不会因为 key 被回收而自动释放。key 已被回收的条目称为 **stale entry**（`e.get() == null` / `e.refersTo(null)`）。
- **没有 ReferenceQueue**：`ThreadLocalMap` 不使用 `ReferenceQueue` 或后台清理线程，stale entry 只在实际发生 map 操作（`set`、`get` miss、`remove`、`rehash` 等）时被清理；对长时间空闲的长生命周期线程，某个 stale value 可能在下一次操作前一直保留。
- **线程独占访问**：map 只被所属线程访问（或在线程终止时由回收逻辑处理），因此 `ThreadLocalMap` 自身不加锁；但 `ThreadLocal` 实例作为 key 是跨线程共享的，不同线程的 value 存在各自 map 中，互不干扰。

### hash

`ThreadLocal` 的 hash 是**每个 `ThreadLocal` 实例一个 final int**，由全局原子计数器按固定步长分配；它不是线程的 identity hash，也不是每次调用重新计算：

```java
private final int threadLocalHashCode = nextHashCode();
private static final AtomicInteger nextHashCode = new AtomicInteger();
private static final int HASH_INCREMENT = 0x61c88647;

private static int nextHashCode() {
    return nextHashCode.getAndAdd(HASH_INCREMENT);
}
```

`0x61c88647` 等于 `(int) ((1L << 31) * (Math.sqrt(5) - 1))`，即约 2^32 / 黄金比例的小数部分。连续构造的 `ThreadLocal` 得到 `0, HASH_INCREMENT, 2*HASH_INCREMENT, ...` 的 hash；map 槽位下标为：

```java
int i = key.threadLocalHashCode & (table.length - 1);
```

因为 table 长度是 2 的幂，按 `0x61c88647` 递增相当于用黄金比例做乘法散列：在常见场景（同一批线程使用连续构造的若干 `ThreadLocal`）下可以把隐式顺序 ID 均匀散布到槽位上，减少碰撞；在较少见的大量、跨类构造的 `ThreadLocal` 场景下仍能保持可用分布。

### Linear Probing and Lookup

冲突解决采用开放寻址中的**线性探测**：从 `home = hash & (len - 1)` 开始，每次冲突移到下一个槽位（到尾部回绕）：

```java
private static int nextIndex(int i, int len) {
    return ((i + 1 < len) ? i + 1 : 0);
}
```

`getEntry` 只实现直接命中快路径，未命中交给 `getEntryAfterMiss`：

```java
private Entry getEntry(ThreadLocal<?> key) {
    int i = key.threadLocalHashCode & (table.length - 1);
    Entry e = table[i];
    if (e != null && e.refersTo(key))
        return e;
    else
        return getEntryAfterMiss(key, i, e);
}

private Entry getEntryAfterMiss(ThreadLocal<?> key, int i, Entry e) {
    Entry[] tab = table;
    int len = tab.length;
    while (e != null) {
        if (e.refersTo(key))
            return e;
        if (e.refersTo(null))
            expungeStaleEntry(i);
        else
            i = nextIndex(i, len);
        e = tab[i];
    }
    return null;
}
```

读法：

- `getEntry` 保持很短的快路径，便于 JIT 内联；直接命中时 O(1) 返回。
- `getEntryAfterMiss` 沿探测链向后走：key 匹配返回；遇到 stale 槽位先 `expungeStaleEntry(i)` 清掉（顺带重排后面受影响的条目），再继续；遇到 `null` 说明 key 不存在，返回 `null`。
- 因为删除/过期清理会重排，查找不能在中途遇到 stale 就停止，必须一路走到 `null`；线性探测链上的 key 都从各自 `home` 连续探测而来，`expungeStaleEntry` 的重散列保持了这一不变量。

### Set and Replace

`set` 的注释明确说明没有像 `get` 那样做“只试第一个槽位”的快路径：`set` 新建条目与替换已有条目同样常见，如果只看第一个槽，替换已有 key 的成功率不高。源码：

```java
private void set(ThreadLocal<?> key, Object value) {
    Entry[] tab = table;
    int len = tab.length;
    int i = key.threadLocalHashCode & (len - 1);

    for (Entry e = tab[i];
         e != null;
         e = tab[i = nextIndex(i, len)]) {
        if (e.refersTo(key)) {
            e.value = value; // 同 key 直接替换 value
            return;
        }
        if (e.refersTo(null)) {
            replaceStaleEntry(key, value, i); // 利用 stale 槽位插入/清理
            return;
        }
    }

    tab[i] = new Entry(key, value);
    int sz = ++size;
    if (!cleanSomeSlots(i, sz) && sz >= threshold)
        rehash();
}
```

行为要点：

- 探测路径上找到同一个 key：仅覆盖 `e.value`，不改变槽位。
- 遇到第一个 stale 槽位：调用 `replaceStaleEntry(key, value, i)`，它会把当前 stale 槽位当作插入点，并顺带清理同一 run 中其它 stale 条目。
- 走到 `null` 槽位：创建新 `Entry` 放入，`size++`，然后调用 `cleanSomeSlots(i, sz)` 做启发式清理；若没有清理到条目且 `sz >= threshold` 才触发 `rehash()`。

## Stale Entry Cleanup

### What Is run

**run** 是指两个 `null` 槽位之间连续非空的一段槽位（环形数组的首尾也按回绕连接）。由于线性探测的 key 都以各自 home 为起点连续分布，一个删除或 stale 清理可能影响同一个 run 内后续多个条目的查找；因此清理不是只删一个槽，而是按 run 批量处理。

![ThreadLocalMap 线性探测与过期条目清理](./img/threadlocal-map-cleanup-sketch.svg)

<p style="text-align: center;">图 2. ThreadLocalMap 的探测与清理：replaceStaleEntry 在 staleSlot 所在 run 中先向前回扫再向后扫描，找到同 key 时交换到 staleSlot 以保持探测链，否则清旧 value 后写入新 Entry，并通过 cleanSomeSlots(expungeStaleEntry(...)) 清掉 run 内其它 stale；expungeStaleEntry 清槽并回溯重散列后面的 live key；cleanSomeSlots 用对数级扫描在性能与垃圾滞留之间折中；rehash 先全表清 stale，再在 size 达到 threshold - threshold/4 时 resize 翻倍并重建探测表</p>

### replaceStaleEntry

`replaceStaleEntry` 处理“在 `set` 探测中撞到 stale 槽位”的情况，无论 key 是否已经存在，传入的 `value` 都会写入结果条目，并尽可能清空整个 run 的 stale 条目：

```java
private void replaceStaleEntry(ThreadLocal<?> key, Object value,
                               int staleSlot) {
    Entry[] tab = table;
    int len = tab.length;
    Entry e;

    // 1. 向前扫描到 null，记录当前 run 中最靠前的 stale 槽
    int slotToExpunge = staleSlot;
    for (int i = prevIndex(staleSlot, len);
         (e = tab[i]) != null;
         i = prevIndex(i, len))
        if (e.refersTo(null))
            slotToExpunge = i;

    // 2. 从 staleSlot 向后扫描到 null：找 key 或记录第一个 stale
    for (int i = nextIndex(staleSlot, len);
         (e = tab[i]) != null;
         i = nextIndex(i, len)) {
        if (e.refersTo(key)) {
            e.value = value;
            tab[i] = tab[staleSlot]; // 交换：把已有 key 放到 staleSlot
            tab[staleSlot] = e;

            if (slotToExpunge == staleSlot)
                slotToExpunge = i;
            cleanSomeSlots(expungeStaleEntry(slotToExpunge), len);
            return;
        }

        if (e.refersTo(null) && slotToExpunge == staleSlot)
            slotToExpunge = i;
    }

    // 3. 未找到 key：清除旧 value 后把新 Entry 放入 staleSlot
    tab[staleSlot].value = null;
    tab[staleSlot] = new Entry(key, value);

    // 4. run 内还有其它 stale 时一并清理
    if (slotToExpunge != staleSlot)
        cleanSomeSlots(expungeStaleEntry(slotToExpunge), len);
}
```

逐步解释：

1. **向前回扫**：从 `staleSlot` 的前一个槽位一直走到 `null`；每遇到 stale 就更新 `slotToExpunge`，最终得到当前 run 中“最靠前的 stale 槽位”。这样一次清理可以从最前面开始，顺带覆盖整个 run。
2. **向后扫描**：从 `nextIndex(staleSlot)` 开始走到 `null`。如果找到相同 key，先把 `value` 更新到该条目，再与 `staleSlot` 交换位置——把原本位于后面的 live 条目移到前面的 stale 槽位，保证它从 home 到当前位置的探测链不断裂；原 stale 条目被移到后面并立即作为 stale 清理（`slotToExpunge` 更新为 `i`）。
3. **未找到 key**：把 `tab[staleSlot]` 的旧 `value` 显式置 `null`（切断强引用，帮助 GC），再用 `new Entry(key, value)` 占用该槽位。
4. **批量清理**：只要 `slotToExpunge != staleSlot`，说明 run 内还有 stale，就调用 `cleanSomeSlots(expungeStaleEntry(slotToExpunge), len)`；`expungeStaleEntry` 负责从最靠前的 stale 开始清槽并重散列后续条目。

源码注释说明了这种“按 run 清理”的动机：GC 往往一次性回收一批 key，如果 `set` 每次只清一个 stale，后续会不断触发增量 rehashing；一次 set 顺手清掉整个 run 可以摊薄成本。

### expungeStaleEntry

`expungeStaleEntry` 是清理的核心：清除指定 stale 槽位，并对 stale 槽位到下一个 `null` 之间可能受影响的 live 条目重新散列：

```java
private int expungeStaleEntry(int staleSlot) {
    Entry[] tab = table;
    int len = tab.length;

    // 1. 清除 staleSlot
    tab[staleSlot].value = null;
    tab[staleSlot] = null;
    size--;

    // 2. 从下一个槽位开始遍历直到 null
    Entry e;
    int i;
    for (i = nextIndex(staleSlot, len);
         (e = tab[i]) != null;
         i = nextIndex(i, len)) {
        ThreadLocal<?> k = e.get();
        if (k == null) {
            // 顺带清除遇到的其它 stale
            e.value = null;
            tab[i] = null;
            size--;
        } else {
            // live 条目：若已不在 home 起始的探测链位置，搬回去
            int h = k.threadLocalHashCode & (len - 1);
            if (h != i) {
                tab[i] = null;
                // 必须扫描到 null，因为中间可能有多个 stale
                while (tab[h] != null)
                    h = nextIndex(h, len);
                tab[h] = e;
            }
        }
    }
    return i; // 返回遍历停下的 null 槽位
}
```

为什么需要重散列：假设 key 原本在 `h`，因为冲突被放到 `i`；如果 `h` 之前的 stale 被删除，直接在 `i` 原处保留 key 也能查到，但后续从 `h` 开始探测会先遇到 `null`（即被删的 staleSlot）而提前停止，找不到 `i` 处的 key。因此 `expungeStaleEntry` 把 `h != i` 的条目从原位置摘出，重新从 `h` 开始找空槽插入，恢复“home 到条目之间没有空洞”的探测链。

源码注释提到这与 Knuth 6.4 Algorithm R 类似，但**必须扫描到 null 而不能在首个空位停止**：同一个 run 内可能有多个 stale 条目被清除，只有走到 null 才能覆盖全部可能受影响的后续条目。返回值是遍历停下的 null 槽位下标，供 `cleanSomeSlots` 继续扫描。

### cleanSomeSlots

`cleanSomeSlots(i, n)` 是启发式清理：在“完全不扫描（快但保留垃圾）”与“扫描全部槽位（能找到全部垃圾，但插入可能退化为 O(n)）”之间取对数折中：

```java
private boolean cleanSomeSlots(int i, int n) {
    boolean removed = false;
    Entry[] tab = table;
    int len = tab.length;
    do {
        i = nextIndex(i, len);
        Entry e = tab[i];
        if (e != null && e.refersTo(null)) {
            n = len;              // 发现 stale 后把预算扩大到 len
            removed = true;
            i = expungeStaleEntry(i);
        }
    } while ((n >>>= 1) != 0);   // 每轮右移，循环约 log2(n) 次
    return removed;
}
```

- 参数 `i` 是已知不是 stale 的槽位，从它的下一个槽位开始扫描；参数 `n` 是扫描预算：从新建条目调用时传 `size`，从 `replaceStaleEntry` 调用时传 `len`。
- 正常情况下循环 `log2(n)` 次；一旦发现 stale，`n = len` 并执行 `expungeStaleEntry`，之后还会额外扫描约 `log2(len) - 1` 个槽位，避免只清一个就停。
- 返回 `removed` 告诉调用方是否清理过条目：`set` 末尾用它决定是否还需要 `rehash()`——若已经清过，本次插入就不必立刻再全表扫描。

### rehash and resize

`rehash` 先做一次全表 stale 清理，再按更低的阈值决定是否扩容，避免“刚清完 stale 又因为阈值判断扩容”的抖动：

```java
private void rehash() {
    expungeStaleEntries(); // 遍历所有槽位，遇到 stale 调 expungeStaleEntry
    // 使用更低的扩容阈值，避免抖动
    if (size >= threshold - threshold / 4)
        resize();
}

private void expungeStaleEntries() {
    Entry[] tab = table;
    int len = tab.length;
    for (int j = 0; j < len; j++) {
        Entry e = tab[j];
        if (e != null && e.refersTo(null))
            expungeStaleEntry(j);
    }
}
```

`resize` 容量翻倍并重建整个探测表：

```java
private void resize() {
    Entry[] oldTab = table;
    int oldLen = oldTab.length;
    int newLen = oldLen * 2;
    Entry[] newTab = new Entry[newLen];
    int count = 0;

    for (Entry e : oldTab) {
        if (e != null) {
            ThreadLocal<?> k = e.get();
            if (k == null) {
                e.value = null; // 帮助 GC
            } else {
                int h = k.threadLocalHashCode & (newLen - 1);
                while (newTab[h] != null)
                    h = nextIndex(h, newLen);
                newTab[h] = e;
                count++;
            }
        }
    }

    setThreshold(newLen);
    size = count;
    table = newTab;
}
```

阈值与扩容规则：

- `threshold = len * 2 / 3`，初始容量 16，默认阈值 10；
- `set` 新建条目后若 `cleanSomeSlots` 返回 `false` 且 `size >= threshold`，触发 `rehash()`；
- `rehash()` 先全表 `expungeStaleEntries()`，清理后若 `size >= threshold - threshold / 4`（即约阈值的 3/4），调用 `resize()` 把容量翻倍；
- `resize()` 丢弃 stale 槽位（置 `value = null`），其余 live 条目按新长度重算下标并线性探测插入，`size` 重算为 `count`，最后更新 `threshold` 与 `table`。

## remove and Get/Set Call Chains

### remove

`ThreadLocal.remove()` 清理当前线程的条目：

```java
private void remove(ThreadLocal<?> key) {
    Entry[] tab = table;
    int len = tab.length;
    int i = key.threadLocalHashCode & (len - 1);
    for (Entry e = tab[i];
         e != null;
         e = tab[i = nextIndex(i, len)]) {
        if (e.refersTo(key)) {
            e.clear();              // 清主引用 key
            expungeStaleEntry(i);   // 清槽并重散列后续探测链
            return;
        }
    }
}
```

与 `set` 撞到 stale 时的 `replaceStaleEntry` 不同，`remove` 是调用方明确知道要删除的 key：找到后用 `e.clear()` 使 `Entry` 变成 stale，再以同一槽位调用 `expungeStaleEntry(i)`，清掉 value 并修复后面的探测链。如果当前线程没有该 key，或 map 为 `null`，`remove` 静默返回，不抛异常。

### Full Path of a get / set

| 调用 | 当前线程 map 为 null | 当前线程 map 非 null |
| :-- | :-- | :-- |
| `get()` | `createMap(t, initialValue())`，返回值 | `map.getEntry(this)` 命中直接返回；miss 则 `map.set(this, initialValue())` |
| `set(v)` | `createMap(t, v)` | `map.set(this, v)`：同 key 覆盖、遇 stale 调 `replaceStaleEntry`、遇 null 新建 |
| `remove()` | 无操作 | `map.remove(this)`：找 key → `clear()` → `expungeStaleEntry` |

注意 `get()` 未命中后的 `setInitialValue` 与 `set()` 的差别：`get()` 会先调用 `initialValue()` 或 `Supplier.get()` 生成值，再放入 map；`set()` 直接用参数值，不触发 `initialValue()`。`ThreadLocal` 不保证 `initialValue()` 只调用一次：如果线程 `remove()` 后再次 `get()`，会再次初始化。

## InheritableThreadLocal

`InheritableThreadLocal<T>` 是 `ThreadLocal<T>` 的子类，在**子线程创建的那一刻**把父线程的 `inheritableThreadLocals` 复制一份给子线程；普通 `ThreadLocal` 不会自动继承。

![InheritableThreadLocal：线程创建时的复制与失败模式](./img/threadlocal-inheritance-sketch.svg)

<p style="text-align: center;">图 3. InheritableThreadLocal 的创建时复制：Thread 构造或 Thread.Builder 创建子线程时检查 NO_INHERIT_THREAD_LOCALS，若允许继承且父线程 inheritableThreadLocals 非空，则 createInheritedMap 新建同长度 Entry[]，遍历父表跳过 stale，对 live key 调用 childValue 生成子值并重算 hash 插入；默认 childValue 返回同一引用（浅拷贝），可覆写为深拷贝；线程池复用不会触发建线程复制，虚拟线程高频复制会放大内存，ScopedValue 是 JDK 25 的不可变有界替代</p>

### Map Routing and childValue

```java
public class InheritableThreadLocal<T> extends ThreadLocal<T> {
    public InheritableThreadLocal() {}

    protected T childValue(T parentValue) {
        return parentValue; // 默认浅拷贝：原样返回同一个引用
    }

    @Override
    ThreadLocalMap getMap(Thread t) {
        return t.inheritableThreadLocals();
    }

    @Override
    void createMap(Thread t, T firstValue) {
        t.setInheritableThreadLocals(new ThreadLocalMap(this, firstValue));
    }
}
```

- `InheritableThreadLocal` 覆写了 `getMap` / `createMap`，所以对它的 `get/set/remove` 操作的是 `t.inheritableThreadLocals`，与普通 `ThreadLocal` 的 `t.threadLocals` 是两张独立的表。
- `childValue(T parentValue)` 默认原样返回父值：父子线程指向同一个对象引用。若值是可变对象（`List`、`Map`、业务上下文对象），子线程和父线程的修改会相互可见，这违背“每个线程一份独立副本”的直觉；需要隔离时覆写 `childValue` 做深拷贝，或让值不可变。
- `ThreadLocal` 自身也声明了一个包级 `T childValue(T parentValue) { throw new UnsupportedOperationException(); }`：它不是业务 API，而是为了让 `createInheritedMap` 的私有构造器无需 `instanceof` 判断就能对 key 调用 `childValue`（源码注释明确说明这种“在 ThreadLocal 上定义、在子类可见覆写”的技术优于嵌入 instanceof 测试）。

### Copying When Creating a Thread

复制发生在 `Thread` 的创建路径（父线程构造子线程时、`child.start()` 之前），而不是子线程第一次访问 `ThreadLocal` 时：

```java
// java.lang.Thread 构造逻辑（节选）
if ((characteristics & NO_INHERIT_THREAD_LOCALS) == 0) {
    ThreadLocal.ThreadLocalMap parentMap = parent.inheritableThreadLocals;
    if (parentMap != null && parentMap.size() > 0) {
        this.inheritableThreadLocals =
            ThreadLocal.createInheritedMap(parentMap);
    }
}
```

`createInheritedMap` 调用 `ThreadLocalMap` 的私有拷贝构造器：

```java
private ThreadLocalMap(ThreadLocalMap parentMap) {
    Entry[] parentTable = parentMap.table;
    int len = parentTable.length;
    setThreshold(len);
    table = new Entry[len];
    for (Entry e : parentTable) {
        if (e != null) {
            @SuppressWarnings("unchecked")
            ThreadLocal<Object> key = (ThreadLocal<Object>) e.get();
            if (key != null) {
                Object value = key.childValue(e.value);
                Entry c = new Entry(key, value);
                int h = key.threadLocalHashCode & (len - 1);
                while (table[h] != null)
                    h = nextIndex(h, len);
                table[h] = c;
                size++;
            }
        }
    }
}
```

关键点：

1. **同长度新表，逐条插入**：不是 clone 父数组；新建 `Entry[len]` 后按 `key.threadLocalHashCode & (len - 1)` 重算槽位并线性探测，跳过 `key == null` 的 stale 条目，同时对每个 live key 调用 `childValue(e.value)` 生成子值。
2. **为什么重算而不是直接复制槽位**：hash 来自 `ThreadLocal` 实例的 `threadLocalHashCode`（同一 key 在所有线程中相同），不是线程 identity hash；重算的主要目的不是换 hash，而是**跳过 stale 条目、调用 `childValue` 生成新值、消除父表空洞并保持新表探测链连续**。旧文档若写成“线程 identity hash 因线程而异导致必须重算”，是误读。
3. **关闭继承的两种方式**：
   - 5 参构造器 `new Thread(group, task, name, stackSize, false)`：把 `inheritInheritableThreadLocals` 映射为 `NO_INHERIT_THREAD_LOCALS` 标志；
   - `Thread.Builder.inheritInheritableThreadLocals(false)`（平台线程 `Thread.ofPlatform()` 与虚拟线程 `Thread.ofVirtual()` 的 Builder 都提供；`Thread.ofVirtual().inheritInheritableThreadLocals(false)` 可避免虚拟线程复制 inheritable map）。
   - 默认继承，关闭后子线程的 `inheritableThreadLocals` 为 `null`，同时上下文类加载器（CCL）回退为系统类加载器（源码中 `else if (VM.isBooted())` 分支）。
4. **继承只覆盖 InheritableThreadLocal**：普通 `ThreadLocal` 即使在父线程有值，也不会出现在子线程的 `inheritableThreadLocals` 中；子线程里从父线程复制来的 key 在 `childValue` 之后成为子线程独立的 entry，但仍是同一个 `ThreadLocal` key 对象。

### Two Failure Modes

在实践中 `InheritableThreadLocal` 大多被 [ScopedValue](/docs/CS/Java/JDK/Concurrency/ScopedValues.md) 取代，原因不是它不可靠，而是继承模型与线程复用、共享可变对象天然冲突：

| 失败模式 | 原因 | 表现 | 应对 |
| :-- | :-- | :-- | :-- |
| **线程池复用** | 继承只在线程创建时发生；提交任务到 [ThreadPoolExecutor](/docs/CS/Java/JDK/Concurrency/ThreadPoolExecutor.md) 不会新建线程 | 池线程带的是上一次任务留下的旧值；新任务既拿不到父线程新值，又可能读到不相关上下文 → 数据串号 | 显式传参、请求作用域、任务提交/执行边界 push/pop；或使用 TTL 在提交时 capture、执行前 replay、结束后 restore |
| **浅拷贝共享可变对象** | 默认 `childValue` 返回父值同一引用 | 父线程、子线程修改同一对象，互相可见；并发修改数据竞争 | 值不可变（`String`、不可变 record/快照）；或覆写 `childValue` 深拷贝，并注意复制成本 |
| **虚拟线程内存放大** | 每个虚拟线程创建时都可能复制一张 inheritable map；百万级虚拟线程放大内存与复制开销 | 每个线程各自 map 与 entry，栈外堆内存上升；虚拟线程关闭继承可缓解 | 用 `Thread.ofVirtual().inheritInheritableThreadLocals(false)` 关闭；更推荐 [ScopedValue](/docs/CS/Java/JDK/Concurrency/ScopedValues.md)：不可变、作用域自动失效、在 `StructuredTaskScope.fork` 处只读继承 |

社区的过渡方案阿里 [TransmittableThreadLocal](https://github.com/alibaba/transmittable-thread-local) 把“继承”从线程创建时刻搬到任务提交时刻：提交时捕获父线程上下文、执行前回放、执行完毕还原。它绕开了线程池复用问题，但仍保留 `ThreadLocal` 可变、需清理的老问题，不能替代 `ScopedValue` 的不可变与有界生命周期语义。

## JDK 25 Changes and Virtual Threads

### Accessors and Internal Map Lane

JDK 25 中 `Thread` 的 `threadLocals` / `inheritableThreadLocals` 仍为私有字段，但 `ThreadLocal` 通过 `t.threadLocals()` / `t.setThreadLocals(map)` 等包级访问器读写，便于维护字段封装；`TerminatingThreadLocal` 使用 `Thread.FieldHolder` 中独立的 `terminatingThreadLocals`，并在 `ThreadLocal.getMap/createMap/setInitialValue` 中通过 `instanceof TerminatingThreadLocal` 分支接入：

- `TerminatingThreadLocal<T> extends CarrierThreadLocal<T>`：值绑定到当前线程的 **carrier thread**，而不是虚拟线程；
- `set` / `remove` 维护 `REGISTRY`（每平台线程的 identity set），`setInitialValue` 在内部 key 初始化时 `register`；
- 平台线程终止时，`TerminatingThreadLocal.threadTerminated()` 对 registry 中每个 key 调用 `threadTerminated(value)`，用于释放 native 资源；这是 JDK 内部机制，不是公共 API，普通业务不应继承或反射调用；
- `CarrierThreadLocal` 覆写 `get/set/remove`，通过 `JavaLangAccess` 的 carrier-local 访问器操作载体线程上的值；虚拟线程中普通 `ThreadLocal` 仍然跟随虚拟线程本身，`CarrierThreadLocal` 则显式绑定到承载它的平台线程。

### Virtual Thread Tracing Flags

JDK 25 的 `ThreadLocal` 增加了一个用于诊断虚拟线程滥用 ThreadLocal 的系统属性：

```java
private static final boolean TRACE_VTHREAD_LOCALS = traceVirtualThreadLocals();

private static boolean traceVirtualThreadLocals() {
    String propValue = System.getProperty("jdk.traceVirtualThreadLocals");
    return (propValue != null)
            && (propValue.isEmpty() || Boolean.parseBoolean(propValue));
}
```

- 当 JVM 启动时传入 `-Djdk.traceVirtualThreadLocals` 或 `-Djdk.traceVirtualThreadLocals=true`（注意：`TRACE_VTHREAD_LOCALS` 是 `static final`，必须在 `ThreadLocal` 类初始化前设置，运行期再 `System.setProperty` 不生效），虚拟线程调用 `set` 或首次 `get` 触发 `setInitialValue` 时，会调用 `printStackTrace()` 打印当前虚拟线程和调用栈。
- `printStackTrace()` 用私有 `DUMPING_STACK` ThreadLocal 做重入保护：打印本身可能触发 ThreadLocal 操作，若当前线程正在打印则跳过嵌套打印，避免递归；打印结束在 `finally` 中 `map.remove(DUMPING_STACK)`。
- 这是诊断工具，不改变 `ThreadLocal` 语义；不要把它当业务开关常开，否则每次虚拟线程首次使用 ThreadLocal 都构造栈轨迹，开销很高。

### ThreadLocal vs ScopedValue Responsibilities

- **普通 `ThreadLocal`**：虽然虚拟线程也能使用，但每个虚拟线程拥有独立的堆上 map 和 entry；每个虚拟线程首次 `set/get` 都会分配/维护 map，百万级虚拟线程下内存与清理成本可观；且值可变、需要手动 `remove()`。适合与线程生命周期绑定且数量有限的平台线程状态（如线程本地缓冲区），不适合“请求上下文”这种有明确边界的短生命周期场景。
- **`InheritableThreadLocal`**：虚拟线程 Builder 默认继承 `inheritableThreadLocals`，每个虚拟线程创建时可能复制一张表；可用 `inheritInheritableThreadLocals(false)` 关闭，但根本问题是继承只发生在线程创建而非任务提交。
- **`ScopedValue`**（JDK 25 正式转正）：不可变、作用域绑定、自动恢复、支持结构化并发只读继承；不需要写 `remove()`；在虚拟线程和结构化任务中取代 ThreadLocal 承载请求上下文，见 [ScopedValue](/docs/CS/Java/JDK/Concurrency/ScopedValues.md)。
- **性能优化替代**：需要避免 `ThreadLocalMap` 的哈希探测与清理开销时，可参考 Netty 的 [FastThreadLocal](/docs/CS/Framework/Netty/FastThreadLocal.md)（用线程内数组 + 下标寻址替代哈希表）以及 JDK 的 [ThreadLocalRandom](/docs/CS/Java/JDK/Concurrency/ThreadLocalRandom.md)（直接利用 `Thread` 上的 seed/probe 字段，不走 `ThreadLocalMap`）。

## Practice

1. **请求上下文 / TraceId**：在入口过滤器中 `set`，在 `finally` 中 `remove()`；异步提交到线程池时显式传递或使用 TTL capture/replay/restore，不能假设线程池线程自动继承。
2. **用户会话 / token / 事务 ID**：只放不可变值或安全快照；不要把数据库连接、大缓存、可变上下文对象放进 ThreadLocal 当对象池，线程池复用会造成内存泄漏与串号。
3. **`withInitial` 的 Supplier**：返回新对象/不可变值；不要返回静态可变单例，否则不同线程拿到同一个实例。
4. **虚拟线程排查**：可用 `-Djdk.traceVirtualThreadLocals=true` 找到虚拟线程中意外设置 ThreadLocal 的调用栈，再迁移到显式参数或 `ScopedValue`。
5. **只读且请求级数据**：优先 `ScopedValue`；必须 `ThreadLocal` 时保证值不可变、清理路径确定。

## Summary

`ThreadLocal` 的实现可以概括为“每个线程一张线性探测哈希表”：`Thread` 持有 `threadLocals`（普通）与 `inheritableThreadLocals`（可继承），JDK 25 另有内部 `terminatingThreadLocals` lane；`ThreadLocalMap.Entry` 以弱引用持有 `ThreadLocal` key、强引用持有 value；hash 由全局 `AtomicInteger` 按 `0x61c88647` 步长分配给每个 `ThreadLocal`，冲突用线性探测处理。过期条目不靠后台线程或引用队列，而是在 `set` / `get` miss / `remove` / `rehash` 时通过 `replaceStaleEntry`、`expungeStaleEntry`、`cleanSomeSlots` 机会式清理；因此长生命周期线程或线程池中的业务必须主动 `remove()`。`InheritableThreadLocal` 在线程创建瞬间用 `createInheritedMap` 复制另一张表并调用 `childValue`，默认浅拷贝；它不适合线程池复用与大规模虚拟线程，JDK 25 仍保留它并新增虚拟线程 ThreadLocal 追踪属性，但新代码的请求上下文应优先 `ScopedValue`。

## Pitfalls Checklist

1. **用完必须 `remove()`**：`ThreadLocal` 的 value 会被线程 map 强引用；线程池线程不终止，值会随线程存活，既泄漏内存，也可能让下一个请求读到上一个请求的用户信息。在 `finally` 中 `remove()`。
2. **`ThreadLocal` 应作为 `private static final` 字段**：如果每次调用创建局部 `ThreadLocal` 实例，线程 map 里的旧 entry 的 key 很快成为弱引用垃圾，value 却仍强引用；等清理前不仅浪费，而且同逻辑的 key 散落在多个实例上。静态字段也避免每次构造新 key 导致表膨胀。
3. **`remove()` 后 `get()` 会重新初始化**：`initialValue()` / `Supplier.get()` 可能被同一线程多次调用；不要假设它全局只执行一次，清理后重新获取要重新建立值。
4. **`withInitial` 的 `Supplier` 不能返回共享可变单例**：`Supplier` 本身跨线程共享，但每次调用应返回独立/不可变值；`withInitial(null)` 在构造时抛 `NullPointerException`。
5. **不要把 `ThreadLocal` 当并发容器**：它只是当前线程查表的 key，每个线程的 value 独立；不同线程同名 ThreadLocal 指向不同值，跨线程共享同一个 `ThreadLocalMap` 或把某线程的 map 暴露给另一线程都会破坏语义。
6. **弱 key 不等于自动释放 value**：`Entry` 弱引用 key、强引用 value，且没有 `ReferenceQueue`；key 被 GC 后 stale entry 必须等 map 操作或线程终止清理，长期空闲线程可能一直持有 value。不要用“key 是 WeakReference”作为不调用 `remove()` 的理由。
7. **hash 不是线程 identity hash**：`threadLocalHashCode` 是 `ThreadLocal` 实例的 final 字段，由 `AtomicInteger` 按 `0x61c88647` 递增；`createInheritedMap` 重算插入是为了跳过 stale、调用 `childValue` 和保持探测链，不是因为不同线程 hash 不同。
8. **`ThreadLocalMap` 不是线程安全的**：它只由所属线程访问，不加锁；`ThreadLocal` 对象作为 key 可以共享，但 map 本身绝不能被多个线程并发读写。
9. **`InheritableThreadLocal` 只在线程创建时复制**：提交任务到线程池不会触发复制，池线程可能带着旧任务的 inheritable 值；需要任务级上下文时使用显式传递或 TTL 的提交时捕获/执行时回放/结束后还原。
10. **`InheritableThreadLocal` 默认浅拷贝**：`childValue` 返回父值同一引用，可变对象会在父子线程间共享；要隔离必须让值不可变或覆写 `childValue` 做深拷贝，并接受复制成本。
11. **关闭继承要显式设置**：`new Thread(group, task, name, stackSize, false)` 或 `Thread.Builder.inheritInheritableThreadLocals(false)` 才会关闭；关闭后 `inheritableThreadLocals` 为 `null`，上下文类加载器回退系统类加载器，依赖 CCL 的代码需重新检查。
12. **普通 `ThreadLocal` 与 `InheritableThreadLocal` 是两张表**：前者不继承到子线程；后者覆写了 `getMap/createMap`，不要把两者混在一个 map 里，也不要认为 `ThreadLocal` 的静态字段会自动继承。
13. **stale 清理是机会式的，不是实时的**：`set` 撞到 stale 会调用 `replaceStaleEntry`，否则用 `cleanSomeSlots` 做对数级扫描，满阈值才 `rehash/resize`；不要依赖清理时机做资源释放，释放资源应直接用 `remove()` / `try/finally` 或内部 `TerminatingThreadLocal`（非公共 API）。
14. **虚拟线程下不要滥用 ThreadLocal**：虚拟线程同样持有 map，但每个虚拟线程的 map 在堆上，百万级虚拟线程会放大内存与清理开销；可用 `-Djdk.traceVirtualThreadLocals` 诊断（必须是 JVM 启动参数或类加载前设置），并用 `Thread.ofVirtual().inheritInheritableThreadLocals(false)` 关闭无用的 inheritable 继承。
15. **`TerminatingThreadLocal` 不是业务工具**：它是 `jdk.internal.misc` 内部机制，`ThreadLocal.getMap` 中 `instanceof` 分支和 `Thread.FieldHolder.terminatingThreadLocals` 只服务于 JDK 内部资源终止回调；业务不要继承、反射或依赖该槽位，使用普通 `ThreadLocal` + `remove()` 或 `ScopedValue`。

## Links

- [Thread](/docs/CS/Java/JDK/Concurrency/Thread.md)
- [ScopedValue](/docs/CS/Java/JDK/Concurrency/ScopedValues.md)
- [ThreadLocalRandom](/docs/CS/Java/JDK/Concurrency/ThreadLocalRandom.md)
- [ThreadPoolExecutor](/docs/CS/Java/JDK/Concurrency/ThreadPoolExecutor.md)
- [Concurrency](/docs/CS/Java/JDK/Concurrency/Concurrency.md)
- [FastThreadLocal](/docs/CS/Framework/Netty/FastThreadLocal.md)

## References

1. [OpenJDK jdk25u: ThreadLocal.java (jdk-25.0.5-ga)](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/java.base/share/classes/java/lang/ThreadLocal.java)
2. [OpenJDK jdk25u: InheritableThreadLocal.java (jdk-25.0.5-ga)](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/java.base/share/classes/java/lang/InheritableThreadLocal.java)
3. [OpenJDK jdk25u: Thread.java (jdk-25.0.5-ga)](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/java.base/share/classes/java/lang/Thread.java)
4. [OpenJDK jdk25u: ThreadBuilders.java (jdk-25.0.5-ga)](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/java.base/share/classes/java/lang/ThreadBuilders.java)
5. [Java SE 25 API: java.lang.ThreadLocal](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/ThreadLocal.html)
6. [Java SE 25 API: java.lang.InheritableThreadLocal](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/InheritableThreadLocal.html)