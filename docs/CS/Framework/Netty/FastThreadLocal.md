## Introduction

`FastThreadLocal` 是 Netty 对 `ThreadLocal` 的替代品，**它不继承 `ThreadLocal`**（声明是 `public class FastThreadLocal<V>`），只是 API 看起来像。

JDK 的 `ThreadLocal` 把变量存在线程的 `ThreadLocalMap` 里，那是一张开放寻址的哈希表：每次 `get()` 都要算哈希、探测、可能 rehash。Netty 的做法是把哈希这层彻底去掉——**每个 `FastThreadLocal` 实例在构造时领一个全局唯一的 `int index`，线程上的所有变量放在一个 `Object[]` 里，用 `indexedVariables[index]` 直接寻址**。从「哈希探测」退化成「数组下标」，就是名字里 Fast 的来源。

但它有两个前提，缺一个就退化：

1. 线程必须是 `FastThreadLocalThread`（因为它要在线程对象上多一个字段存 map）
2. 变量数量有限（下标号是全局自增的，上限 `Integer.MAX_VALUE - 8`）

按顺序读：index 从哪来 → map 怎么取和扩 → 批量清理为什么必要 → 线程类型为什么是快路径的门槛。

## The Idea

<div style="text-align: center;">

![FastThreadLocal 的 index 与数组](./img/fastthreadlocal-index.svg)

</div>

<p style="text-align: center;">图 1. 三行分别是「号从哪来」「怎么取」「怎么清」；只有第一行是写时动作，其余都在读时。</p>

一张表把两种实现摆在一起：

| 维度 | `ThreadLocal` | `FastThreadLocal` |
| :--- | :--- | :--- |
| 定位方式 | 哈希码 + 开放寻址探测 | 构造时固定的 `int index` |
| 存取成本 | 算 hash、比较 key、可能 rehash | 一次数组下标 |
| 数据结构 | `ThreadLocalMap`（每个线程一张） | `Object[]`（每个线程一个数组） |
| 批量清理 | 无内置办法 | `removeAll()` 靠 0 号槽的集合 |
| 线程要求 | 任意线程 | 快路径要求 `FastThreadLocalThread` |

注意最后一行：**API 可以在任意线程上调用**，只是非 `FastThreadLocalThread` 会走慢路径（`java.lang.ThreadLocal` 存 map）。所以它不是「不能用」，是「用了不一定快」。

## FastThreadLocal

### Index Assignment

```java
    private final int index;

    public FastThreadLocal() {
        index = InternalThreadLocalMap.nextVariableIndex();
    }
```

三个性质：

- **`final`**：构造即定，终身不变。所以同一个 `FastThreadLocal` 对象在所有线程里的下标都一样，各线程的数组 layout 天然对齐
- **全局自增**：`nextIndex.getAndIncrement()`，与线程无关
- **0 号槽被预留给清理机制**：`VARIABLES_TO_REMOVE_INDEX = nextVariableIndex()` 在类初始化时就抢走了第一个号

### get and initialize

```java
    @SuppressWarnings("unchecked")
    public final V get() {
        InternalThreadLocalMap threadLocalMap = InternalThreadLocalMap.get();
        Object v = threadLocalMap.indexedVariable(index);
        if (v != InternalThreadLocalMap.UNSET) {
            return (V) v;
        }

        return initialize(threadLocalMap);
    }
```

```java
    private V initialize(InternalThreadLocalMap threadLocalMap) {
        V v = null;
        try {
            v = initialValue();
            if (v == InternalThreadLocalMap.UNSET) {
                throw new IllegalArgumentException("InternalThreadLocalMap.UNSET can not be initial value.");
            }
        } catch (Exception e) {
            PlatformDependent.throwException(e);
        }

        threadLocalMap.setIndexedVariable(index, v);
        addToVariablesToRemove(threadLocalMap, this);
        return v;
```

要点：

- **一次读就能判定**：读到 `UNSET` 才算「没设过」，因此 `null` 是合法值，与「未初始化」区分得开
- **初始化顺带登记**：`addToVariablesToRemove` 把 `this` 放进 0 号槽的那个 `Set`，`removeAll()` 才有东西可清
- **`initialValue()` 抛异常不会被吞**：`PlatformDependent.throwException` 是「sneaky throw」，绕过受检异常声明
- **`UNSET` 不能当初始值**：否则 `get()` 会把「已初始化成哨兵」当成「未初始化」，永远重复初始化

### set and getAndSet

`set(value)` 直接委托 `getAndSet(value)`；特殊之处只有一个：**传 `UNSET` 等于删除**。

- `value != UNSET` → `setKnownNotUnset(...)`，写数组并返回旧值
- `value == UNSET` → `removeAndGet(...)`，清槽位并返回旧值

这样「设成哨兵」和「移除」共用一条路径，调用方不用判断。

### remove and removeAll

`remove()` 只清自己那一格，并把自己从 0 号槽的集合里摘掉；`removeAll()` 是批量版：

```java
    public static void removeAll() {
        InternalThreadLocalMap threadLocalMap = InternalThreadLocalMap.getIfSet();
        if (threadLocalMap == null) {
            return;
        }

        try {
            Object v = threadLocalMap.indexedVariable(VARIABLES_TO_REMOVE_INDEX);
            if (v != null && v != InternalThreadLocalMap.UNSET) {
                @SuppressWarnings("unchecked")
                Set<FastThreadLocal<?>> variablesToRemove = (Set<FastThreadLocal<?>>) v;
                FastThreadLocal<?>[] variablesToRemoveArray =
                        variablesToRemove.toArray(new FastThreadLocal[0]);
                for (FastThreadLocal<?> tlv: variablesToRemoveArray) {
                    tlv.remove(threadLocalMap);
                }
            }
        } finally {
            InternalThreadLocalMap.remove();
        }
    }
```

三处设计意图：

- **先 `toArray` 再遍历**：`tlv.remove()` 会回头改这个集合（把自己摘掉），直接遍历原集合就是 `ConcurrentModificationException`
- **`getIfSet()` 而不是 `get()`**：线程上根本没有 map 时直接返回，**不为清理而创建 map**
- **`finally` 里 `InternalThreadLocalMap.remove()`**：清完变量再把整个 map 从线程上摘掉。线程池里线程会被复用，缺这一步上一轮的值会跟着线程留到下一轮任务

`destroy()` 只清慢路径（非 `FastThreadLocalThread`）的那张 JDK `ThreadLocal`，用于容器卸载场景。

## InternalThreadLocalMap

### Fast Path vs Slow Path

```java
    public static InternalThreadLocalMap getIfSet() {
        Thread thread = Thread.currentThread();
        if (thread instanceof FastThreadLocalThread) {
            return ((FastThreadLocalThread) thread).threadLocalMap();
        }
        return slowThreadLocalMap.get();
    }

    public static InternalThreadLocalMap get() {
        Thread thread = Thread.currentThread();
        if (thread instanceof FastThreadLocalThread) {
            return fastGet((FastThreadLocalThread) thread);
        } else {
            return slowGet();
        }
    }

    private static InternalThreadLocalMap fastGet(FastThreadLocalThread thread) {
        InternalThreadLocalMap threadLocalMap = thread.threadLocalMap();
        if (threadLocalMap == null) {
            thread.setThreadLocalMap(threadLocalMap = new InternalThreadLocalMap());
        }
        return threadLocalMap;
    }

    private static InternalThreadLocalMap slowGet() {
        InternalThreadLocalMap ret = slowThreadLocalMap.get();
        if (ret == null) {
            ret = new InternalThreadLocalMap();
            slowThreadLocalMap.set(ret);
        }
        return ret;
    }
```

- **快路径**：一个 `instanceof` + 一个字段读。map 挂在 `FastThreadLocalThread` 对象上，连 `ThreadLocal` 都不碰
- **慢路径**：退回 `private static final ThreadLocal<InternalThreadLocalMap> slowThreadLocalMap`。**慢的是「拿 map」这一步，不是变量存取**——拿到 map 之后还是数组下标。所以非 FTLThread 上的 `FastThreadLocal` 只比 `ThreadLocal` 多一次 `ThreadLocal.get()`

### Constants and Sentinel

```java
    private static final AtomicInteger nextIndex = new AtomicInteger();
    // Internal use only.
    public static final int VARIABLES_TO_REMOVE_INDEX = nextVariableIndex();

    private static final int DEFAULT_ARRAY_LIST_INITIAL_CAPACITY = 8;
    private static final int ARRAY_LIST_CAPACITY_EXPAND_THRESHOLD = 1 << 30;
    // Reference: https://hg.openjdk.java.net/jdk8/jdk8/jdk/file/tip/src/share/classes/java/util/ArrayList.java#l229
    private static final int ARRAY_LIST_CAPACITY_MAX_SIZE = Integer.MAX_VALUE - 8;

    private static final int HANDLER_SHARABLE_CACHE_INITIAL_CAPACITY = 4;
    private static final int INDEXED_VARIABLE_TABLE_INITIAL_SIZE = 32;

    private static final int STRING_BUILDER_INITIAL_SIZE;
    private static final int STRING_BUILDER_MAX_SIZE;

    private static final InternalLogger logger;
    /** Internal use only. */
    public static final Object UNSET = new Object();
```

```java
    public static int nextVariableIndex() {
        int index = nextIndex.getAndIncrement();
        if (index >= ARRAY_LIST_CAPACITY_MAX_SIZE || index < 0) {
            nextIndex.set(ARRAY_LIST_CAPACITY_MAX_SIZE);
            throw new IllegalStateException("too many thread-local indexed variables");
        }
        return index;
    }
```

- `UNSET` 是**唯一的空标记**，一个静态对象，全局共享
- 上限 `Integer.MAX_VALUE - 8` 抄自 `ArrayList` 的 `MAX_ARRAY_SIZE`（防止某些 JVM 在数组头留 8 字节）
- 溢出时把计数器**钉回上限**再抛，避免 `getAndIncrement` 继续滚动到负数；负值直接视为溢出
- `nextVariableIndex()` 也会被用户代码调用吗？不会——它是包内 API，只有 `FastThreadLocal` 构造器和 `VARIABLES_TO_REMOVE_INDEX` 用

### Table and Sentinel

```java
    public Object indexedVariable(int index) {
        Object[] lookup = indexedVariables;
        return index < lookup.length? lookup[index] : UNSET;
    }

    /**
     * @return {@code true} if and only if a new thread-local variable has been created
     */
    public boolean setIndexedVariable(int index, Object value) {
        return getAndSetIndexedVariable(index, value) == UNSET;
    }
```

**读越界不扩容、不抛异常，直接返回 `UNSET`**。这条设计让 `get()` 在读一个「本线程还没设、其他线程已经设到更高下标」的变量时仍是安全的一次分支，不必为了读去扩数组。

写入时才可能扩容，扩容逻辑单独一段：

```java
    private void expandIndexedVariableTableAndSet(int index, Object value) {
        Object[] oldArray = indexedVariables;
        final int oldCapacity = oldArray.length;
        int newCapacity;
        if (index < ARRAY_LIST_CAPACITY_EXPAND_THRESHOLD) {
            newCapacity = index;
            newCapacity |= newCapacity >>>  1;
            newCapacity |= newCapacity >>>  2;
            newCapacity |= newCapacity >>>  4;
            newCapacity |= newCapacity >>>  8;
            newCapacity |= newCapacity >>> 16;
            newCapacity ++;
        } else {
            newCapacity = ARRAY_LIST_CAPACITY_MAX_SIZE;
        }

        Object[] newArray = Arrays.copyOf(oldArray, newCapacity);
        Arrays.fill(newArray, oldCapacity, newArray.length, UNSET);
        newArray[index] = value;
        indexedVariables = newArray;
    }
```

- **按需取 2 的幂**：那五连 `|= >>> n` 是「把最高位以下全填 1」的标准写法，再加 1 得到大于 `index` 的最小 2 的幂
- **只复制不 rehash**：下标就是 index，扩容不改变任何已有元素的位置。这是它与 `HashMap` 扩容最大的区别
- **新段全部填 `UNSET`**：否则新数组里的 `null` 会被 `get()` 当成合法值返回
- 超过 `1 << 30` 直接给 `Integer.MAX_VALUE - 8`，因为再往上取 2 的幂会溢出

### Extra Caches

`InternalThreadLocalMap` 不只有 `indexedVariables` 一个数组，它还挂着几个**高频小缓存**，省掉再开 `FastThreadLocal` 的开销：

- `futureListenerStackDepth`：`DefaultPromise` 的监听器递归深度（见 [Future](/docs/CS/Framework/Netty/Future.md)）
- `localChannelReaderStackDepth`：`LocalChannel` 的读递归深度，防止同线程管道递归过深
- `handlerSharableCache`：`@Sharable` 判断的结果缓存，避免每次加 handler 都反射扫注解
- `stringBuilder` / `arrayList`：可复用的临时容器，带最大容量上限

它们都是**普通字段而不是下标变量**，因为它们是 Netty 内部固定用途、不需要「按实例分配下标」。这也解释了类名 `InternalThreadLocalMap extends UnpaddedInternalThreadLocalMap` 里的 `Unpadded`——父类专门放这些不带缓存行填充的字段。

## FastThreadLocalThread

### Runnable Wrap and Cleanup

```java
    public FastThreadLocalThread(Runnable target, String name) {
        super(FastThreadLocalRunnable.wrap(target), name);
        cleanupFastThreadLocals = true;
    }
```

传 `Runnable` 的构造器都会**包装一层**，无 `Runnable` 的构造器把 `cleanupFastThreadLocals` 置 `false`（线程体由子类覆写 `run()`，包装不进去）。

```java
    @Override
    public void run() {
        try {
            runnable.run();
        } finally {
            FastThreadLocal.removeAll();
        }
    }
```

于是「线程任务结束 → 自动清理本线程所有 `FastThreadLocal`」成为默认行为，线程池复用线程时不会串味。`wrap` 里还有一次幂等判断（`runnable instanceof FastThreadLocalRunnable ? runnable : new ...`），避免重复包装。

### Access From Wrong Thread

```java
    public final InternalThreadLocalMap threadLocalMap() {
        if (this != Thread.currentThread() && logger.isWarnEnabled()) {
            logger.warn(new RuntimeException("It's not thread-safe to get 'threadLocalMap' " +
                    "which doesn't belong to the caller thread"));
        }
        return threadLocalMap;
    }
```

`FastThreadLocalThread` 的 map 访问器**不阻止跨线程访问，只打警告**（警告里带一个 `RuntimeException` 就是为了有栈可查）。真正的隔离靠调用约定：只有 `InternalThreadLocalMap.get()` 这类「拿当前线程」的入口会用它。

### Why the Thread Type Matters

`DefaultThreadFactory` 创建的就是 `FastThreadLocalThread`，所以 EventLoop 线程天然在快路径上。你自己 `new Thread(...)` 起线程再用 `FastThreadLocal`，走的是慢路径——**map 存在 JDK `ThreadLocal` 里，取值仍然是数组下标，只是拿 map 那一步退化**。

## Pitfalls

- **在非 `FastThreadLocalThread` 上跑高频访问**：拿 map 走 `ThreadLocal`，快路径白搭；容器里自定义线程池要确认线程工厂
- **把 `FastThreadLocal` 当 `ThreadLocal` 的 drop-in**：不继承，不能传给需要 `ThreadLocal` 参数的 API
- **忘了线程池里的清理**：线程不是 `FastThreadLocalThread` 时 `FastThreadLocalRunnable` 的自动清理不生效，必须自己在任务 `finally` 里 `removeAll()`
- **`initialValue()` 返回 `UNSET`**：直接抛 `IllegalArgumentException`，而且是在 `get()` 里抛
- **大量 `FastThreadLocal` 实例常驻**：下标是全局自增的，每个线程的数组要涨到「最大下标 + 1」；动态创建（比如每个请求 new 一个）会把数组无限推大
- **`removeAll()` 里遍历集合时改集合**：源码先 `toArray` 就是为了避开这个坑，自己写清理逻辑时也要照做
- **误以为下标为 0 的槽能存业务变量**：0 号是 `VARIABLES_TO_REMOVE_INDEX`，被内部占用

## Version Changes

| 变化 | 说明 |
| :--- | :--- |
| map 挂在 `FastThreadLocalThread` 字段上 | 快路径不经过任何 `ThreadLocal` |
| `getIfSet()` 与 `get()` 分开 | 清理/查询不会为了「看一眼」而创建 map |
| `indexedVariable` 越界返回 `UNSET` | 读不需要扩容，也不会抛 `ArrayIndexOutOfBoundsException` |
| 非 FTLThread 的 map 存在 `slowThreadLocalMap` | 慢路径只慢在拿 map，变量存取仍是下标 |
| `prepareToDestroy` / `destroy()` 提供容器卸载入口 | 只清慢路径，不需要遍历所有线程 |

## Links

- [Netty](/docs/CS/Framework/Netty/Netty.md)
- [EventLoop](/docs/CS/Framework/Netty/EventLoop.md)
- [Future](/docs/CS/Framework/Netty/Future.md)
- [memory](/docs/CS/Framework/Netty/memory.md)
- [ThreadLocal](/docs/CS/Java/JDK/Concurrency/ThreadLocal.md)
- [Framework 总索引](/docs/CS/Framework/README.md)

## References

1. [Netty 4.2 Javadoc - FastThreadLocal](https://netty.io/4.2/api/io/netty/util/concurrent/FastThreadLocal.html)
2. [Netty 4.2 Javadoc - FastThreadLocalThread](https://netty.io/4.2/api/io/netty/util/concurrent/FastThreadLocalThread.html)
3. [JDK ArrayList MAX_ARRAY_SIZE](https://hg.openjdk.java.net/jdk8/jdk8/jdk/file/tip/src/share/classes/java/util/ArrayList.java)
4. [Netty Source (GitHub)](https://github.com/netty/netty)
