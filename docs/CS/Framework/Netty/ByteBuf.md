## Introduction

`ByteBuf` 是 Netty 里唯一的字节容器。收到数据先落进它、编解码在它身上改、发送前从它读出，一条报文从 Socket 到业务 handler 全程不换容器。它替掉了 JDK 的 [ByteBuffer](/docs/CS/Java/JDK/IO/NIO.md?id=buffers)，因为 ByteBuffer 有五个绕不开的麻烦：

- **只有一个 position，读写要 `flip()`**。写满之后忘了 flip、或者 flip 早了，都是线上常见的"数据莫名丢失"。
- **容量固定**。不够就得自己 new 一个更大的再拷贝。
- **没有引用计数**。一块内存谁负责释放，全靠约定和注释。
- **没有池化**。每次分配都直落 GC 或 `malloc`。
- **没有"多段拼一段"的能力**。HTTP 分块、TLS 记录这类天然分段的场景只能自己拷。

`ByteBuf` 把这五件事逐个对应成了五个机制，本页就按这五个机制的依赖顺序往下走：

1. 索引模型（`readerIndex` / `writerIndex`）与读写语义——知道"一段内存怎么被当成流来用"；
2. 容量增长与压缩（`ensureWritable` / `discardReadBytes`）——知道"写满了会怎样、读走的空间怎么还"；
3. 实现家族（池化 × 内存位置 × 是否 Unsafe）——知道"手上这个对象到底是什么"；
4. 引用计数（`RefCnt` 与 touch）——知道"谁该 release、release 之后还能不能碰"；
5. 复合 buffer（`CompositeByteBuf` 与累积器）——知道"多段拼一段的零拷贝怎么做到、什么时候反而更慢"。

泄漏检测（`ResourceLeakDetector`）放在文末单独一节：它不改变任何语义，只在前五步都成立的前提下回答"漏了怎么查"，先读它反而容易把机制和排障手段混在一起。

一句话记法：**`ByteBuf` = 一段（或几段）内存 + 一对游标 + 一个引用计数**。索引决定"逻辑视图"，计数决定"物理寿命"，两者互不相干——这正是很多线上事故的裂缝。

## Source Baseline

本页所有默认值与代码以本地源码树 `netty-4.2.22.Final` 为准。先把要背的数字集中放一张表：

| 项 | 4.2.22 的值 | 系统属性 / 出处 |
| :--- | :--- | :--- |
| 默认分配器 | `AdaptiveByteBufAllocator` | `io.netty.allocator.type`（默认 `adaptive`） |
| 默认初始容量 | 256 | `AbstractByteBufAllocator.DEFAULT_INITIAL_CAPACITY` |
| 默认最大容量 | `Integer.MAX_VALUE` | `DEFAULT_MAX_CAPACITY` |
| 复合 buffer 默认组件上限 | 16 | `DEFAULT_MAX_COMPONENTS` |
| 扩容分段阈值 | 4 MiB | `CALCULATE_THRESHOLD`（`1048576 * 4`） |
| 扩容向下取整下限 | 64 B | `calculateNewCapacity` 里 `Math.max(minNewCapacity, 64)` |
| 泄漏检测等级 | `SIMPLE` | `io.netty.leakDetection.level` |
| 泄漏采样间隔 | 128（每 128 次分配抽查 1 次） | `io.netty.leakDetection.samplingInterval` |
| 泄漏栈记录条数 | 4 | `io.netty.leakDetection.targetRecords` |
| 关闭后是否仍记录一次栈 | true | `io.netty.leakDetection.trackClose` |
| 写缓冲高水位 | 64 KiB | `WriteBufferWaterMark.DEFAULT` |
| 写缓冲低水位 | 32 KiB | 同上 |

"默认容量 256" 只影响第一次分配，之后按需长；"默认分配器是 adaptive" 决定了你手上多半是池化 buffer——它的 `deallocate()` 是把内存还给池、把对象还给 `Recycler`，而不是交给 GC。分配侧细节见 [Allocator](/docs/CS/Framework/Netty/memory.md?id=allocator)，本页只讲 buffer 自身的语义。

## Buffer Anatomy

### Indices

`AbstractByteBuf` 只持五个 `int` 字段，其余状态全在子类的内存里：

```java
    int readerIndex;
    int writerIndex;
    private int markedReaderIndex;
    private int markedWriterIndex;
    private int maxCapacity;
```

<div style="text-align: center;">

![ByteBuf 的四个游标与派生视图](./img/bytebuf-indices.svg)

</div>

<p style="text-align: center;">图 1. ByteBuf 的游标与三段区域：同一段内存被 readerIndex / writerIndex 切成已读、可读、可写三块，派生视图（slice / duplicate）借的是同一段内存，只是各自带一套游标。</p>

一个 buffer 的状态就是这条不变式：

\[
0 \le readerIndex \le writerIndex \le capacity \le maxCapacity
\]

- 读方法（`readXxx`）只看 `readerIndex`，读不了就抛 `IndexOutOfBoundsException`；
- 写方法（`writeXxx`）只看 `writerIndex`，写不下就先调 `ensureWritable`；
- `getXxx(index)` / `setXxx(index, value)` 是**绝对**寻址，不碰任何游标——这一点决定了它们既能读"已读区"，也能预写"可写区"。

容量变更前的唯一闸门是 `checkNewCapacity`：

```java
    protected final void checkNewCapacity(int newCapacity) {
        ensureAccessible();
        if (checkBounds && (newCapacity < 0 || newCapacity > maxCapacity())) {
            throw new IllegalArgumentException("newCapacity: " + newCapacity +
                    " (expected: 0-" + maxCapacity() + ')');
        }
    }
```

`markReaderIndex()` / `resetReaderIndex()` 只是把当前值抄进 `markedReaderIndex` / `markedWriterIndex`，不产生任何拷贝。真正的坑在"标记之后又压缩过"：`discardReadBytes()` 与缩容都会走 `adjustMarkers(decrement)`——标记位置落在被丢弃区间里就归零，落在后面就整体前移，所以 `reset` 拿回来的索引永远落在当前有效区间内。

派生出来的三个量常被混淆，区别只在"要不要扩容 / 要不要拷贝"：

| 方法 | 含义 | 典型值 |
| :--- | :--- | :--- |
| `writableBytes()` | 当前容量内还能写多少 | `capacity - writerIndex` |
| `maxWritableBytes()` | 扩容到 `maxCapacity` 后理论上还能写多少 | `maxCapacity - writerIndex` |
| `maxFastWritableBytes()` | **不扩容、不拷贝**就能写的上限 | 默认同 `writableBytes()`；池化实现见下文 |

### Read and Write

读写方法的命名是严格的两套：`readXxx` / `writeXxx` 动游标，`getXxx` / `setXxx` 只寻址。最常用的写路径长这样：

```java
    public ByteBuf writeBytes(byte[] src, int srcIndex, int length) {
        ensureWritable(length);
        setBytes(writerIndex, src, srcIndex, length);
        writerIndex += length;
        return this;
    }
```

三步固定剧本：**先确保有地方写 → 再按当前 `writerIndex` 落字节 → 最后推进游标**。所有 `writeXxx` 都是这个形状，所以看到"数据写进去了但 `writerIndex` 没动"的诡异现象，基本可以断定有人直接调了 `setBytes`。

读侧有一个容易忽略的选择：同样是"取走 n 字节"，三个方法的成本完全不同。

```java
    public ByteBuf readSlice(int length) {
        checkReadableBytes(length);
        ByteBuf slice = slice(readerIndex, length);
        readerIndex += length;
        return slice;
    }

    @Override
    public ByteBuf readRetainedSlice(int length) {
        checkReadableBytes(length);
        ByteBuf slice = retainedSlice(readerIndex, length);
        readerIndex += length;
        return slice;
    }
```

`readSlice` 不拷贝、不增计数，返回的视图和父 buffer 同生共死；`readRetainedSlice` 不拷贝但把父 buffer 的引用计数 +1，等于把"这段内存的所有权"正式交出去。而 `readBytes(int)` 是第三种：真分配、真拷贝、返回的新 buffer 自带 `refCnt = 1`。

```java
    public ByteBuf readBytes(int length) {
        checkReadableBytes(length);
        if (length == 0) {
            return Unpooled.EMPTY_BUFFER;
        }

        ByteBuf buf = alloc().buffer(length, maxCapacity);
        buf.writeBytes(this, readerIndex, length);
        readerIndex += length;
        return buf;
    }
```

注意 `length == 0` 的特例直接返回 `Unpooled.EMPTY_BUFFER`（一个容量 0、`release` 无副作用的共享单例），省掉一次零长度分配。这条短路也解释了为什么"读 0 字节却要 release"在 Netty 里是合法且无害的。

### Capacity Growth

写之前统一走 `ensureWritable0`，它是整页最值得逐行读的一段：

```java
    final void ensureWritable0(int minWritableBytes) {
        final int writerIndex = writerIndex();
        final int targetCapacity = writerIndex + minWritableBytes;
        // using non-short-circuit & to reduce branching - this is a hot path and targetCapacity should rarely overflow
        if (targetCapacity >= 0 & targetCapacity <= capacity()) {
            ensureAccessible();
            return;
        }
        if (checkBounds && (targetCapacity < 0 || targetCapacity > maxCapacity)) {
            ensureAccessible();
            throw new IndexOutOfBoundsException(String.format(
                    "writerIndex(%d) + minWritableBytes(%d) exceeds maxCapacity(%d): %s",
                    writerIndex, minWritableBytes, maxCapacity, this));
        }

        // Normalize the target capacity to the power of 2.
        final int fastWritable = maxFastWritableBytes();
        int newCapacity = fastWritable >= minWritableBytes ? writerIndex + fastWritable
                : alloc().calculateNewCapacity(targetCapacity, maxCapacity);

        // Adjust to the new capacity.
        capacity(newCapacity);
    }
```

三个细节：

1. `targetCapacity >= 0 & targetCapacity <= capacity()` 用的是**非短路 `&`**，注释直说了原因——热路径上少一次分支，而 `targetCapacity` 溢出在实践中几乎不发生。副作用是 `targetCapacity` 为负时**两个条件都会被求值**，第二个条件仍然安全（负数自然不大于容量）。
2. 够写就直接返回，连 `ensureAccessible()` 也在返回前补齐——"快路径不等于跳过存活检查"。
3. 扩容决策**先问 `maxFastWritableBytes()`**：够用就用 `writerIndex + fastWritable`，一次 `calculateNewCapacity` 都不调；不够才回落到分配器的策略。顺序颠倒（先算 2 的幂再拿 fast 修正）是很多旧笔记的写法，4.2 是前一种。

`maxFastWritableBytes` 的默认实现就是 `writableBytes()`，但池化实现把它放大到了"这一片内存真正能延伸到的地方"：

```java
    public int maxFastWritableBytes() {
        return Math.min(maxLength, maxCapacity()) - writerIndex;
    }
```

`PooledByteBuf` 的 `length` 是本次分配到的可用长度，`maxLength` 是同一片 chunk 内存能扩到的上限。只要请求没越过 `maxLength`，扩容只需改 `length` 字段，**不重新向池申请、也不拷字节**——这就是"fast"的含义，也是池化 buffer 在高频小写入下比非池化省的地方。

缩容反过来有个滞回条件：只有"缩得不狠"（`newCapacity > maxLength >>> 1`，且 `maxLength > 512` 或缩得极轻）才就地改长度，否则走 `chunk.arena.reallocate(...)` 重新申请——把多出来的内存真正还给池，而不是攥在一个用不上的大 handle 上。这也是"容量只减一点就别指望立刻省内存"的原因。

真的需要重新定容时，策略在分配器里，只有两段：

```java
    public int calculateNewCapacity(int minNewCapacity, int maxCapacity) {
        checkPositiveOrZero(minNewCapacity, "minNewCapacity");
        if (minNewCapacity > maxCapacity) {
            throw new IllegalArgumentException(String.format(
                    "minNewCapacity: %d (expected: not greater than maxCapacity(%d)",
                    minNewCapacity, maxCapacity));
        }
        final int threshold = CALCULATE_THRESHOLD; // 4 MiB page

        if (minNewCapacity == threshold) {
            return threshold;
        }

        // If over threshold, do not double but just increase by threshold.
        if (minNewCapacity > threshold) {
            int newCapacity = minNewCapacity / threshold * threshold;
            if (newCapacity > maxCapacity - threshold) {
                newCapacity = maxCapacity;
            } else {
                newCapacity += threshold;
            }
            return newCapacity;
        }

        // 64 <= newCapacity is a power of 2 <= threshold
        final int newCapacity = MathUtil.findNextPositivePowerOfTwo(Math.max(minNewCapacity, 64));
        return Math.min(newCapacity, maxCapacity);
    }
```

- **小于 4 MiB**：向上取到 2 的幂（下限 64 B），也就是"翻倍长"。小 buffer 翻倍只浪费一点，而 `PoolArena` 的 size class 本身就是 2 的幂，取整能让分配命中缓存。
- **大于 4 MiB**：不再翻倍，按 4 MiB 步进；快撞到 `maxCapacity` 时直接取 `maxCapacity` 收口。理由是 16 MiB 翻倍到 32 MiB 会白白多占 16 MiB 地址空间，而大 buffer 的写入往往是一次性大块，线性步进更划算。

迁移动作由具体实现执行。堆内非池化版本最典型：

```java
    public ByteBuf capacity(int newCapacity) {
        checkNewCapacity(newCapacity);
        byte[] oldArray = array;
        int oldCapacity = oldArray.length;
        if (newCapacity == oldCapacity) {
            return this;
        }

        int bytesToCopy;
        if (newCapacity > oldCapacity) {
            bytesToCopy = oldCapacity;
        } else {
            trimIndicesToCapacity(newCapacity);
            bytesToCopy = newCapacity;
        }
        byte[] newArray = allocateArray(newCapacity);
        System.arraycopy(oldArray, 0, newArray, 0, bytesToCopy);
        setArray(newArray);
        freeArray(oldArray);
        return this;
    }
```

两个要点：**缩容不是"只改长度"**，先 `trimIndicesToCapacity(newCapacity)` 把 `writerIndex`（必要时连 `readerIndex`）压进新容量，否则搬完就会出现 `writerIndex > capacity` 的非法状态；**扩容一次性 `arraycopy` 全部旧容量**，包括已读区——所以"先 `discardReadBytes` 再扩容"能显著减少要搬的字节。

三种实现的搬家代价差别很大：

| 实现 | 扩容动作 | 代价 |
| :--- | :--- | :--- |
| `UnpooledHeapByteBuf` | 新建 `byte[]` + `arraycopy` | 一次全量拷贝，旧数组交 GC |
| `UnpooledDirectByteBuf` | 新建 `ByteBuffer`（`allocateDirect`）+ 拷贝 | 拷贝 + 一次直接内存分配，可能触发 `OutOfMemoryError: Direct buffer memory` |
| `PooledByteBuf` | 在 `maxLength` 内改长度；越过就重新向 `PoolArena` 申请并 `copy` | 命中 `maxLength` 时零拷贝，否则一次池内拷贝 + 归还旧 handle |

### Discard and Compact

`readerIndex` 之前的字节逻辑上已经没用了，但物理上还占着容量。两个方法负责回收：

```java
    public ByteBuf discardReadBytes() {
        if (readerIndex == 0) {
            ensureAccessible();
            return this;
        }

        if (readerIndex != writerIndex) {
            setBytes(0, this, readerIndex, writerIndex - readerIndex);
            writerIndex -= readerIndex;
            adjustMarkers(readerIndex);
            readerIndex = 0;
        } else {
            ensureAccessible();
            adjustMarkers(readerIndex);
            writerIndex = readerIndex = 0;
        }
        return this;
    }

    @Override
    public ByteBuf discardSomeReadBytes() {
        if (readerIndex > 0) {
            if (readerIndex == writerIndex) {
                ensureAccessible();
                adjustMarkers(readerIndex);
                writerIndex = readerIndex = 0;
                return this;
            }

            if (readerIndex >= capacity() >>> 1) {
                setBytes(0, this, readerIndex, writerIndex - readerIndex);
                writerIndex -= readerIndex;
                adjustMarkers(readerIndex);
                readerIndex = 0;
                return this;
            }
        }
        ensureAccessible();
        return this;
    }
```

- `discardReadBytes()` 无条件搬：把 `[readerIndex, writerIndex)` 平移到 0，`writerIndex` 相应减少。搬完 `capacity` 不变，腾出的可写空间就是 `readerIndex` 那段。
- `discardSomeReadBytes()` 加了门槛：只有"读走的量 ≥ 容量一半"才搬。这条门槛是为 `ByteToMessageDecoder` 这类"每来一段就读一点"的循环准备的——每次都搬会变成 O(n²)，攒到一半再搬均摊下来才便宜。

两个方法都调 `adjustMarkers`，所以"discard 之后 `resetReaderIndex()` 还能回到原位"是不成立的：标记落在被丢弃区间里的会归零。要保住标记，就在 discard 之前重新 `markReaderIndex()`。

压缩不是自动的。`ByteBuf` 自己不会在写满时偷偷搬字节，谁攒数据谁负责调——`ByteToMessageDecoder` 的做法是每轮 `decode` 结束后调一次 `discardSomeReadBytes()`，源码里那句注释就是"free up memory"。

## Implementations

### Class Skeleton

继承关系决定了"哪些行为是共享的、哪些由子类兜底"：

```
ByteBuf                       ← 契约：索引、读写、派生、引用计数
├── AbstractByteBuf           ← 索引维护、边界检查、ensureWritable、派生视图
│   ├── AbstractReferenceCountedByteBuf   ← 把计数外派给 RefCnt，deallocate 抽象
│   │   ├── PooledByteBuf<T>             ← 池化的真实载体（chunk / handle / offset）
│   │   ├── CompositeByteBuf             ← 组件数组，逻辑上连续
│   │   ├── AbstractPooledDerivedByteBuf ← 池化派生视图（自有 refCnt）
│   │   └── UnpooledHeapByteBuf / UnpooledDirectByteBuf  ← 非池化的真实载体
│   └── AbstractDerivedByteBuf           ← 非池化派生视图（refCnt 委派 unwrap()）
├── WrappedByteBuf            ← 装饰基类（泄漏包装、Unreleasable 都挂在它上面）
└── EmptyByteBuf              ← 容量 0 的共享单例
```

按"是否池化 × 内存位置"交叉，真实载体只有四族，每族再分出 Unsafe 变体：

| | Heap | Direct |
| :--- | :--- | :--- |
| Unpooled | `UnpooledHeapByteBuf` → `UnpooledUnsafeHeapByteBuf` | `UnpooledDirectByteBuf` → `UnpooledUnsafeDirectByteBuf`（另有 NoCleaner 变体） |
| Pooled | `PooledHeapByteBuf` → `PooledUnsafeHeapByteBuf` | `PooledDirectByteBuf` / `PooledUnsafeDirectByteBuf` |

"Unsafe" 后缀的含义是用 `sun.misc.Unsafe`（或 `VarHandle`）直接按地址读写，省掉 `ByteBuffer` 的边界检查与数组下标检查；可用性由 `PlatformDependent.hasUnsafe()` 决定，底层原语集中在 `UnsafeByteBufUtil` / `HeapByteBufUtil`。

两处容易记错的继承关系：

- `PooledUnsafeDirectByteBuf extends PooledByteBuf<ByteBuffer>`——它**不是** `PooledDirectByteBuf` 的子类，两者是兄弟。堆内那边相反：`PooledUnsafeHeapByteBuf extends PooledHeapByteBuf`。
- 池化 buffer 的对象壳子由 `Recycler` 复用（`PooledByteBuf` 持有一个 `EnhancedHandle`）。一次"分配"可能是"从池里拿字节 + 从 `Recycler` 拿对象"，两个池各管一半，细节见 [Recycler](/docs/CS/Framework/Netty/memory.md?id=recycler)。

另外三个特例值得知道名字：`EmptyByteBuf`（`Unpooled.EMPTY_BUFFER`，`capacity() == 0`，`release()` 永远返回 `false`——没有资源可还，所以"release 一个空 buffer"是合法且无副作用的）、`ReadOnlyByteBuf`（派生视图，所有写方法抛 `ReadOnlyBufferException`）、`FixedCompositeByteBuf`（组件在构造时固定、只读的复合 buffer，由 `Unpooled.wrappedUnmodifiableBuffer(...)` 在多段只读拼装时使用）。

### Derived Buffers

`duplicate()` / `slice()` 返回的视图**不复制内存**，只复制游标。这类视图分两族，引用计数的处理完全相反。

非池化派生视图（`AbstractDerivedByteBuf`）**没有自己的计数**，全部委派给 `unwrap()`：

```java
    ByteBuf retain0() {
        unwrap().retain();
        return this;
    }
```

所以 `slice().release()` 实际减的是父 buffer 的计数。这也意味着：**把派生视图传给别的组件之前必须 `retain()`**，否则对方 release 一次就把父 buffer 弄死了，而你手上还拿着一个 view。

```java
    @Override
    public ByteBuf duplicate() {
        ensureAccessible();
        return new UnpooledDuplicatedByteBuf(this);
    }

    @Override
    public ByteBuf retainedDuplicate() {
        return duplicate().retain();
    }

    @Override
    public ByteBuf slice() {
        return slice(readerIndex, readableBytes());
    }

    @Override
    public ByteBuf retainedSlice() {
        return slice().retain();
    }

    @Override
    public ByteBuf slice(int index, int length) {
        ensureAccessible();
        return new UnpooledSlicedByteBuf(this, index, length);
    }

    @Override
    public ByteBuf retainedSlice(int index, int length) {
        return slice(index, length).retain();
    }
```

`retainedXxx()` 就是"派生 + retain"的语法糖，一行换来"父 buffer 计数 +1"，语义上等价于把所有权正式移交。`slice()` 不带参数时取的是 `[readerIndex, writerIndex)`——即"当前可读的那一段"，这也是解码器里最常用的写法。

池化派生视图（`AbstractPooledDerivedByteBuf`）是另一套设计：**它自己带一份引用计数**，构造时先把父 buffer `retain()` 一次。

```java
    /**
     * Deallocations of a pooled derived buffer should always propagate through the entire chain of derived buffers.
     * This is because each pooled derived buffer maintains its own reference count and we should respect each one.
     * If deallocations cause a release of the "root parent" then we may prematurely release the underlying
     * content before all the derived buffers have been released.
     */
```

注释把理由写透了：如果派生视图直接共享根 buffer 的计数，"释放一个 slice"就可能把整块内存还给池，而别的 slice 还在用。所以链式传递：`slice.release()` 减自己的计数，减到 0 时 `deallocate()` 再减 parent 的，一跳一跳往上走。`init(...)` 里那句 `wrapped.retain()` 就是预先"占住"父 buffer。

完整的所有权对照：

| 方法 | 拷贝内存 | 父 buffer 计数 | 谁负责 release |
| :--- | :--- | :--- | :--- |
| `duplicate()` / `slice()` / `readSlice()` | 否 | 不变 | 父 buffer（视图只是别名） |
| `retainedDuplicate()` / `retainedSlice()` / `readRetainedSlice()` | 否 | **+1** | 拿到视图的人 |
| `copy()` / `copy(int, int)` / `readBytes(int)` | **是** | 新 buffer 计数 1 | 拿到新 buffer 的人 |
| `order(ByteOrder)` | 否 | 不变 | 父 buffer |

`order()` 是一条单独的路径，它连 `AbstractDerivedByteBuf` 都不继承：

```java
    public ByteBuf order(ByteOrder endianness) {
        if (endianness == order()) {
            return this;
        }
        ObjectUtil.checkNotNull(endianness, "endianness");
        return newSwappedByteBuf();
    }

    /**
     * Creates a new {@link SwappedByteBuf} for this {@link ByteBuf} instance.
     */
    protected SwappedByteBuf newSwappedByteBuf() {
        return new SwappedByteBuf(this);
    }
```

`SwappedByteBuf extends ByteBuf`，自己逐条把 `refCnt` / `retain` / `release` / `touch` 转给被包装的 `buf`，读写时把多字节值翻个字节序。字节序相同就直接 `return this`——所以"小端平台读大端报文"这种场景，**每次 `order()` 都可能多包一层对象**，热路径上应该缓存下来。

还有一个常被当成派生视图的类型：`ByteBufHolder`（`DatagramPacket`、`HttpContent`、`WebSocketFrame` 都实现它）。holder **共享**内部 buffer 的计数：`holder.release()` 减的是内部 buffer 的计数，`holder.retain()` 加的也是它。所以"取出 content 的 buffer 存起来"和"把 slice 存起来"一样，都得先 `retain()`。

### ByteBufUtil

`ByteBufUtil` 是静态工具箱，也是 `ByteBufAllocator.DEFAULT` 的落地处（`DEFAULT_ALLOCATOR` 由静态块按 `io.netty.allocator.type` 选出来，逻辑见 [Allocator](/docs/CS/Framework/Netty/memory.md?id=allocator)）。常用的几组：

| 方法 | 用途 |
| :--- | :--- |
| `hexDump(...)` / `decodeHexDump(...)` | 十六进制转储与反解，排查协议报文第一顺位 |
| `equals(ByteBuf, ByteBuf)` / `compare(ByteBuf, ByteBuf)` | 内容比较与字典序比较，支撑 `Comparable<ByteBuf>` |
| `indexOf(ByteBuf needle, ByteBuf haystack)` | 子串搜索：单字节 needle 退化成 `indexOf(value)`，多字节走 two-way 匹配（先算 needle 的首尾重复度，再按跳跃量滑窗比对） |
| `writeUtf8(...)` / `utf8Bytes(...)` / `writeAscii(...)` | 字符串编码写入；`reserveAndWriteUtf8` 可预留长度前缀 |
| `readBytes(ByteBufAllocator, ByteBuf, int)` | 与实例方法同名但**换分配器**：从指定分配器取新 buffer |
| `threadLocalDirectBuffer()` | 线程本地复用的 direct buffer，受 `io.netty.threadLocalDirectBufferSize` 控制（默认 0，关闭） |
| `isAccessible(ByteBuf)` / `ensureAccessible(ByteBuf)` | 存活检查；读已释放 buffer 时给出带堆栈的明确异常 |
| `swapShort` / `swapMedium` / `swapInt` / `swapLong` | 字节序翻转原语，`SwappedByteBuf` 的实现基础 |

## Reference Counting

引用计数的规则只有一条：**最后一个访问这块内存的人负责释放它**。落到工程上变成四条：

- 发送方把对象交给接收方时，**不要**顺手释放——要不要释放由接收方决定；
- 接收方消费完且确定没人再用，才 release；
- 把对象存进字段、放进集合、丢进队列（即"延后使用"），等于又多了一个持有者，**必须先 `retain()`**；
- 不确定时用 `ReferenceCountUtil.release(msg)`，它对非引用计数对象是空操作。

<div style="text-align: center;">

![RefCnt 的编码与状态迁移](./img/refcnt-state.svg)

</div>

<p style="text-align: center;">图 2. RefCnt 的编码与状态迁移：一个 volatile int 同时承载"计数"和"是否已释放"，retain 加 2、release 减 2，最后一次释放把值写成奇数哨兵 1。</p>

两个最常崩的用法：

1. **在 handler 里把 `msg` 存起来却没 retain**。上游 handler（尤其 `ByteToMessageDecoder`）在本轮 `channelRead` 返回后就会释放入参，你手里的引用下一轮就是野指针，表现为"偶发 `IllegalReferenceCountException`"或"读到别的报文的内容"。
2. **一个对象 release 两次**。第二次会抛 `IllegalReferenceCountException`，而且抛的位置往往离真正的错误点很远。

省事的做法是继承 `SimpleChannelInboundHandler`：它在 `channelRead0` 返回后按 `autoRelease` 自动 `ReferenceCountUtil.release(msg)`，你只要不把 `msg` 往外传就不用管计数。要往外传，就得显式 `retain()` 一次。

### RefCnt

4.2 把 ByteBuf 的引用计数实现整体换成了 `io.netty.util.internal.RefCnt`。类注释写明动机：

> Monomorphic reference counter implementation that always use the most efficient available atomic updater.
> This implementation is easier for the JIT compiler to optimize, compared to when `ReferenceCountUpdater` is used.

"单态"是关键字：`AbstractReferenceCountedByteBuf` 里只有一个 `private final RefCnt refCnt = new RefCnt();`，`retain()` / `release()` 的调用点对 JIT 而言只有一种类型、一条实现，可以被稳定内联。旧的 `ReferenceCountUpdater` 是泛型抽象类 + 匿名子类，内联目标不稳定。

后端在类加载期三选一，之后固化进 `static final int`：

```java
    static {
        if (PlatformDependent.hasUnsafe()) {
            REF_CNT_IMPL = UNSAFE;
        } else if (PlatformDependent.hasVarHandle()) {
            REF_CNT_IMPL = VAR_HANDLE;
        } else {
            REF_CNT_IMPL = ATOMIC_UPDATER;
        }
    }
```

| 后端 | 触发条件 | 底层原语 |
| :--- | :--- | :--- |
| `UnsafeRefCnt` | `PlatformDependent.hasUnsafe()` | `getVolatileInt` / `getAndAddInt` / `compareAndSwapInt` / `putOrderedInt` |
| `VarHandleRefCnt` | 否则 `hasVarHandle()` | `getAcquire` / `getAndAdd` / `compareAndSet` / `setRelease` |
| `AtomicRefCnt` | 兜底 | `AtomicIntegerFieldUpdater` 的 `get` / `getAndAdd` / `compareAndSet` / `lazySet` |

编码规则与 4.1 一致，是理解后面所有代码的前提：

- **偶数** → 真实计数是 `value >>> 1`；
- **奇数** → 计数为 0，即"已释放"。

所以"1"既表示归零，又被顺手当成墓碑；这样"是否已释放"和"还剩几次"压在一个 `int` 里，`isAccessible()` 才能用一次普通读答出来。

`RefCnt` 对外全是静态方法，实例只是被操作的那块内存：

| 方法 | 语义 |
| :--- | :--- |
| `refCnt(RefCnt)` | acquire 语义读，返回 `raw >>> 1` |
| `retain(RefCnt)` / `retain(RefCnt, int)` | 计数 +1 / +n（内部左移一位成增量） |
| `release(RefCnt)` / `release(RefCnt, int)` | 计数 -1 / -n；返回 `true` 表示减到 0、调用方该 `deallocate()` |
| `isLiveNonVolatile(RefCnt)` | 非 volatile 的"尽力而为"存活判断 |
| `setRefCnt(RefCnt, int)` | 直接写入，`refCnt > 0 ? refCnt << 1 : 1` |
| `resetRefCnt(RefCnt)` | 置回 1（`raw = 2`），给对象复用用 |

```java
        static boolean isLiveNonVolatile(RefCnt instance) {
            final int rawCnt = PlatformDependent.getInt(instance, VALUE_OFFSET);
            if (rawCnt == 2) {
                return true;
            }
            return (rawCnt & 1) == 0;
        }
```

先短路最普遍的 `raw == 2`（计数为 1 的新建 buffer），再退回奇偶判断。它被 `AbstractReferenceCountedByteBuf.isAccessible()` 用来做"读之前粗查一下"，注释里自称 best-effort guard——因为它不是 volatile 读，跨线程的可见性不保证。真正的边界检查（`checkIndex` / `checkReadableBytes`）会调用 `ensureAccessible()` 走 volatile 路径。

### Retain and Release

`retain` 的加一操作只发一条原子加法，异常处理在事后回滚：

```java
        private static void retain0(RefCnt instance, int increment) {
            // oldRef & 0x80000001 stands for oldRef < 0 || oldRef is odd
            // NOTE: we're optimizing for inlined and constant folded increment here -> which will make
            // Integer.MAX_VALUE - increment to be computed at compile time
            int oldRef = PlatformDependent.getAndAddInt(instance, VALUE_OFFSET, increment);
            if ((oldRef & 0x80000001) != 0 || oldRef > Integer.MAX_VALUE - increment) {
                PlatformDependent.getAndAddInt(instance, VALUE_OFFSET, -increment);
                throw new IllegalReferenceCountException(0, increment >>> 1);
            }
        }
```

三件事值得记：

- 掩码 `0x80000001` 一次性覆盖"最高位为 1（已溢出成负数）"和"最低位为 1（已释放）"两种情况，省掉两次判断。
- `Integer.MAX_VALUE - increment` 在 `increment` 是常量时（绝大多数调用点都是 `retain()` / `retain(1)`）会被 JIT 常量折叠，运行时这行几乎免费。
- 失败路径先 `getAndAdd(-increment)` 回滚再抛，异常参数用的是"真实计数 0、增量 n"——所以看到的报错是 `IllegalReferenceCountException: refCnt: 0, increment: 1`，而不是难懂的 raw 值。

`release` 不能只用一条加法，因为"减到 0"要改写成一个固定的奇数哨兵：

```java
        private static boolean release0(RefCnt instance, int decrement) {
            int curr, next;
            do {
                curr = PlatformDependent.getInt(instance, VALUE_OFFSET);
                if (curr == decrement) {
                    next = 1;
                } else {
                    if (curr < decrement || (curr & 1) == 1) {
                        throwIllegalRefCountOnRelease(decrement, curr);
                    }
                    next = curr - decrement;
                }
            } while (!PlatformDependent.compareAndSwapInt(instance, VALUE_OFFSET, curr, next));
            return (next & 1) == 1;
        }
```

读—判—CAS，失败重来。两种情况各对应一条规则：

- `curr == decrement` → 这是最后一次释放，`next = 1`（任意奇数都表示已释放，用固定值省去计数）；
- `curr < decrement` → 释放过头；`(curr & 1) == 1` → 本来就已经释放。两者都说明"调用方多 release 了"，直接抛异常。

异常参数也做了"解码"，让报错贴合真实语义：

```java
    static void throwIllegalRefCountOnRelease(int decrement, int curr) {
        throw new IllegalReferenceCountException(curr >>> 1, -(decrement >>> 1));
    }
```

`refCnt()` 报的是真实剩余计数，`increment` 位置给负数——一眼能看出"这次 release 把计数减穿了"。

`AbstractReferenceCountedByteBuf` 这一层只做转发和"减到 0 之后干什么"：

```java
    public boolean release() {
        return handleRelease(RefCnt.release(refCnt));
    }

    @Override
    public boolean release(int decrement) {
        return handleRelease(RefCnt.release(refCnt, decrement));
    }

    private boolean handleRelease(boolean result) {
        if (result) {
            deallocate();
        }
        return result;
    }
```

`deallocate()` 是抽象方法，由子类决定"释放"到底意味着什么：非池化是 `freeArray` / 释放 direct `ByteBuffer`，池化是 `chunk.arena.free(...)` 再 `recyclerHandle.unguardedRecycle(this)`。**同一句 `release()`，池化与池化的成本差三个数量级**，这也是"默认走池化"的实际收益所在。

### Touch and Leak

`touch()` 名字像计数操作，其实跟 `RefCnt` 完全无关。`AbstractReferenceCountedByteBuf` 里两个重载都是空实现：

```java
    public ByteBuf touch() {
        return this;
    }

    @Override
    public ByteBuf touch(Object hint) {
        return this;
    }
```

真正记录访问点的是泄漏包装层。只有 buffer 被 `toLeakAwareBuffer` 包成 `AdvancedLeakAwareByteBuf` 之后，`touch` 才落到 tracker 上：

```java
    public ByteBuf touch() {
        leak.record();
        return this;
    }

    @Override
    public ByteBuf touch(Object hint) {
        leak.record(hint);
        return this;
    }
```

这解释了两件事：

- 想在泄漏报告里看到"谁碰过这块 buffer"，必须开 `ADVANCED` 及以上等级，`SIMPLE` 下包装类根本不是 `AdvancedLeakAwareByteBuf`；
- 业务代码里的 `buf.touch("decode-loop")` 在生产环境默认是**零成本**的（空方法，JIT 直接消掉），可以放心留。

### Ownership Checklist

把上面的规则压成一张"谁 retain、谁 release"的表，出问题时按行对照：

| 场景 | 需要 retain 吗 | 谁 release |
| :--- | :--- | :--- |
| handler 里同步读完就丢 | 否 | `SimpleChannelInboundHandler` 或自己 release |
| 存进字段 / 集合 / 队列，稍后再用 | **是** | 最终消费者 |
| 把 `slice()` / `duplicate()` 传出去 | **是**（用 `retainedXxx()`） | 接收方 |
| `readRetainedSlice()` 之后自己释放 | 不需要额外 retain | 自己 |
| 跨 pipeline（`ctx.pipeline().fireChannelRead`） | 否 | 下游最后一个人 |
| `Channel.write(msg)` | 否 | 交给 `ChannelOutboundBuffer`：写成功在 `remove()` 里释放，写失败或取消在失败路径里释放 |
| `ByteBufHolder` 整体转移 | 否 | holder 的接收方（release holder = release 内部 buffer） |

## CompositeByteBuf

`CompositeByteBuf` 是"零拷贝拼装"的载体：把若干 buffer 按顺序挂上去，对外表现为一个连续的 buffer，内部没有任何字节移动。它的 `capacity()` 就是所有组件长度之和；新组件只能挂在尾部，所以"追加组件"这条路径隐含要求 `writerIndex == capacity()`（不等就先裁掉尾巴）。

<div style="text-align: center;">

![CompositeByteBuf 的组件视图](./img/composite-components.svg)

</div>

<p style="text-align: center;">图 3. CompositeByteBuf 的组件视图：逻辑上连续的一段区间被切成 N 个组件，每个组件只记 offset / endOffset / adjustment，字节留在各自被加进来的 buffer 里。</p>

### Components

组件结构在 4.2 有个容易漏看的改动：它**同时记两份起点**。

```java
        final ByteBuf srcBuf; // the originally added buffer
        final ByteBuf buf; // srcBuf unwrapped zero or more times

        int srcAdjustment; // index of the start of this CompositeByteBuf relative to srcBuf
        int adjustment; // index of the start of this CompositeByteBuf relative to buf

        int offset; // offset of this component within this CompositeByteBuf
        int endOffset; // end offset of this component within this CompositeByteBuf
```

`srcBuf` 是"当初加进来的那个 buffer"，`buf` 是"`unwrap()` 之后真正干活的那个"。加进来的是泄漏包装层或派生视图时，两者不同——`free()` 要对 `srcBuf` 做（那才是加进来、被 retain 的那一个），读写要走 `buf`。

挂载一个新组件走这条路径：

```java
    private int addComponent0(boolean increaseWriterIndex, int cIndex, ByteBuf buffer) {
        assert buffer != null;
        boolean wasAdded = false;
        try {
            checkComponentIndex(cIndex);

            // No need to consolidate - just add a component to the list.
            Component c = newComponent(ensureAccessible(buffer), 0);
            int readableBytes = c.length();

            // Check if we would overflow.
            // See https://github.com/netty/netty/issues/10194
            checkForOverflow(capacity(), readableBytes);

            addComp(cIndex, c);
            wasAdded = true;
            if (readableBytes > 0 && cIndex < componentCount - 1) {
                updateComponentOffsets(cIndex);
            } else if (cIndex > 0) {
                c.reposition(components[cIndex - 1].endOffset);
            }
            if (increaseWriterIndex) {
                writerIndex += readableBytes;
            }
            return cIndex;
        } finally {
            if (!wasAdded) {
                buffer.release();
            }
        }
    }
```

四个细节：

- **所有权转移**：挂成功就由 composite 负责 release；挂失败（`checkComponentIndex` 抛）在 `finally` 里把 `buffer` 还回去。这就是"谁持有谁释放"在容器上的实现。
- **溢出检查**：`capacity()` 是 `int`，组件越加越多会溢出成负数，`checkForOverflow` 直接拦住（这条是 issue 10194 补的）。
- **插在中间要重排偏移**：`cIndex < componentCount - 1` 时走 `updateComponentOffsets(cIndex)` 把后面所有组件的 `offset` / `endOffset` 顺序推后；追加在尾部则只需 `c.reposition(前一个组件的 endOffset)`。
- **`writerIndex` 只有 `increaseWriterIndex` 为真时才涨**。`capacity(int)` 内部补 padding 组件用的就是 `addComponent0(false, ...)`，容量涨了但可读长度不该变。

`capacity` 的伸缩也依赖组件：扩容**优先补一个 padding 组件**（`addComponent0(false, size, padding)`，不拷贝）；但组件数已经到 `maxNumComponents`（默认 16）时，再加一个必然触发合并，索性直接新建一块、把内容 `transferTo` 过去。缩容则从尾部往前丢组件。所以"复合 buffer 扩容"有两种截然不同的成本，取决于组件数是否撞上限。

### Flatten and Consolidate

两个动作用词很像，语义相反：

- `addFlattenedComponents(increaseWriterIndex, buf)`：把 `buf` 的组件**登记**进来，不拷字节。`buf` 是普通 buffer 就直接挂成新组件；`buf` 是 `CompositeByteBuf` 就逐组件搬（每段对 `component.srcBuf.retain()` 一次），最后释放 `buf` 这一个引用——这就是"拍平"。所以它不要求 `buf` 独占，只要没有别人同时在改它。
- `consolidate()`：**真拷贝**，把所有组件合成一块连续内存，组件数归 1。之后读写不再有"折偏移"的那一跳，但代价是一次全量 copy。

```java
    private void consolidate0(int cIndex, int numComponents) {
        if (numComponents <= 1) {
            return;
        }

        final int endCIndex = cIndex + numComponents;
        final int startOffset = cIndex != 0 ? components[cIndex].offset : 0;
        final int capacity = components[endCIndex - 1].endOffset - startOffset;
        final ByteBuf consolidated = allocBuffer(capacity);

        for (int i = cIndex; i < endCIndex; i ++) {
            components[i].transferTo(consolidated);
        }
        lastAccessed = null;
        removeCompRange(cIndex + 1, endCIndex);
        components[cIndex] = newComponent(consolidated, 0);
        if (cIndex != 0 || numComponents != componentCount) {
            updateComponentOffsets(cIndex);
        }
    }
```

一个常被问的问题：**为什么组件多了会自动合并？** 因为 `maxNumComponents`（默认 16）是硬上限，`addComponent` 越过它时先 `consolidate()` 再挂——否则每次读写都要在几十个组件里折偏移，不如一次性拷平。

### Cumulators

"什么时候该用 composite"的答案在 `ByteToMessageDecoder` 的两个累积器里。默认是 `MERGE_CUMULATOR`：能原地追加就追加，不行才换一块大的。

```java
    public static final Cumulator MERGE_CUMULATOR = new Cumulator() {
        @Override
        public ByteBuf cumulate(ByteBufAllocator alloc, ByteBuf cumulation, ByteBuf in) {
            if (cumulation == in) {
                // when the in buffer is the same as the cumulation it is doubly retained, release it once
                in.release();
                return cumulation;
            }
            if (!cumulation.isReadable() && in.isContiguous()) {
                // If cumulation is empty and input buffer is contiguous, use it directly
                cumulation.release();
                return in;
            }
            try {
                final int required = in.readableBytes();
                if (required > cumulation.maxWritableBytes() ||
                    required > cumulation.maxFastWritableBytes() && cumulation.refCnt() > 1 ||
                    cumulation.isReadOnly()) {
                    // Expand cumulation (by replacing it) under the following conditions:
                    // - cumulation cannot be resized to accommodate the additional data
                    // - cumulation can be expanded with a reallocation operation to accommodate but the buffer is
                    //   assumed to be shared (e.g. refCnt() > 1) and the reallocation may not be safe.
                    return expandCumulation(alloc, cumulation, in);
                }
                cumulation.writeBytes(in, in.readerIndex(), required);
                in.readerIndex(in.writerIndex());
                return cumulation;
            } finally {
                // We must release in all cases as otherwise it may produce a leak if writeBytes(...) throw
                // for whatever release (for example because of OutOfMemoryError)
                in.release();
            }
        }
    };
```

三条判据依次是"写不下"、"写得下但 buffer 被别人共享（扩容会让别人看到新内存，不安全）"、"只读"。第三条容易被忽略：只读 buffer 无论如何都得换一块可写的。

`COMPOSITE_CUMULATOR` 则完全不拷贝，代价是读的时候多一跳：

```java
    public static final Cumulator COMPOSITE_CUMULATOR = new Cumulator() {
        @Override
        public ByteBuf cumulate(ByteBufAllocator alloc, ByteBuf cumulation, ByteBuf in) {
            if (cumulation == in) {
                // when the in buffer is the same as the cumulation it is doubly retained, release it once
                in.release();
                return cumulation;
            }
            if (!cumulation.isReadable()) {
                cumulation.release();
                return in;
            }
            CompositeByteBuf composite = null;
            try {
                if (cumulation instanceof CompositeByteBuf && cumulation.refCnt() == 1) {
                    composite = (CompositeByteBuf) cumulation;
                    // Writer index must equal capacity if we are going to "write"
                    // new components to the end
                    if (composite.writerIndex() != composite.capacity()) {
                        composite.capacity(composite.writerIndex());
                    }
                } else {
                    composite = alloc.compositeBuffer(Integer.MAX_VALUE).addFlattenedComponents(true, cumulation);
                }
                composite.addFlattenedComponents(true, in);
                in = null;
                return composite;
            } finally {
                if (in != null) {
                    // We must release if the ownership was not transferred as otherwise it may produce a leak
                    in.release();
                    // Also release any new buffer allocated if we're not returning it
                    if (composite != null && composite != cumulation) {
                        composite.release();
                    }
                }
            }
        }
    };
```

三个分支都值得看清：

- `cumulation == in`：同一块被 retain 了两次，先 release 一次把重复的那份抵掉；
- `!cumulation.isReadable()`：累积区是空的，直接把 `in` 当新的累积区，**零拷贝且零分配**；
- 已有累积区是 `CompositeByteBuf` 且独占（`refCnt() == 1`）：就地追加组件；但要求 `writerIndex == capacity()`，不等就先 `capacity(writerIndex)` 把尾巴裁掉——`capacity(int)` 在缩容时会丢掉尾部组件，正好腾出"可以追加"的状态。

默认仍是 `MERGE_CUMULATOR`，原因是可预测：一段解码器要顺序读多字节整数、翻多个字段时，`CompositeByteBuf` 的每次跨组件寻址都比连续内存慢，只有在"分段极大、拷贝成本远高于多一跳"时才值得换（比如 TLS 记录、大文件分块）。

### DiscardReadComponents

复合 buffer 的"压缩"不搬字节，而是把整段已读的组件摘掉：

```java
    public CompositeByteBuf discardReadComponents() {
        ensureAccessible();
        final int readerIndex = readerIndex();
        if (readerIndex == 0) {
            return this;
        }

        // Discard everything if (readerIndex = writerIndex = capacity).
        int writerIndex = writerIndex();
        if (readerIndex == writerIndex && writerIndex == capacity()) {
            for (int i = 0, size = componentCount; i < size; i++) {
                components[i].free();
            }
            lastAccessed = null;
            clearComps();
            setIndex(0, 0);
            adjustMarkers(readerIndex);
            return this;
        }

        // Remove read components.
        int firstComponentId = 0;
        Component c = null;
        for (int size = componentCount; firstComponentId < size; firstComponentId++) {
            c = components[firstComponentId];
            if (c.endOffset > readerIndex) {
                break;
            }
            c.free();
        }
        if (firstComponentId == 0) {
            return this; // Nothing to discard
        }
        Component la = lastAccessed;
        if (la != null && la.endOffset <= readerIndex) {
            lastAccessed = null;
        }
        removeCompRange(0, firstComponentId);

        // Update indexes and markers.
        int offset = c.offset;
        updateComponentOffsets(0);
        setIndex(readerIndex - offset, writerIndex - offset);
        adjustMarkers(offset);
        return this;
    }
```

三种情形：

1. 已读量为 0 → 什么都不做；
2. **读完了**（`readerIndex == writerIndex == capacity()`）→ 所有组件 `free()`、清空组件数组、索引归零；
3. 部分读完 → 从头开始 `free()`，直到遇到第一个"`endOffset > readerIndex`"的组件（也就是 `readerIndex` 落在它内部），然后把这个组件之前的全部摘掉，`updateComponentOffsets(0)` 重算偏移，索引整体左移 `offset`。

注意第 3 种情形里 `readerIndex` 所在的那个组件**不会被裁剪**——它内部的已读部分仍然占着位置，要等下次读穿整个组件才会被摘掉。所以 `discardReadComponents()` 的回收粒度是"整组件"，不是"字节"。

## PooledByteBuf

池化 buffer 的"字节从哪来"属于内存池主题（`PoolArena` → `PoolChunk` → run / `PoolSubpage`），统一记在 [Memory Pool](/docs/CS/Framework/Netty/memory.md)；这里只讲"buffer 对象自身"这一层，因为它经常被误解成"字节也被复用了"。

`PooledByteBuf` 的对象壳子由 `Recycler` 复用，复用时必须把状态归零：

```java
    final void reuse(int maxCapacity) {
        maxCapacity(maxCapacity);
        resetRefCnt();
        setIndex0(0, 0);
        discardMarks();
    }
```

`resetRefCnt()` 就是把 `raw` 写回 2——这是"复用对象"和"引用计数"唯一的耦合点，也是为什么 `RefCnt` 要单独提供这个 API。

释放路径则是"字节还池、对象还栈"：

```java
    protected final void deallocate() {
        if (handle >= 0) {
            PooledByteBufAllocator.onDeallocateBuffer(this);
            final long handle = this.handle;
            this.handle = -1;
            memory = null;
            chunk.arena.free(chunk, tmpNioBuf, handle, maxLength, cache);
            tmpNioBuf = null;
            chunk = null;
            cache = null;
            this.recyclerHandle.unguardedRecycle(this);
        }
    }
```

`handle = -1` 是"已归还"的墓碑，防止重复 `free`；`unguardedRecycle` 表示这次回收不再做所有权校验（对象马上会被重初始化）。回收池的构造参数与运行期指标见 [Constructor](/docs/CS/Framework/Netty/memory.md?id=constructor) 与 [metrics](/docs/CS/Framework/Netty/memory.md?id=metrics)。

## Outbound Buffer

`ChannelOutboundBuffer` 严格说不属于 `ByteBuf` 家族，但它是"谁持有、谁释放"这条规则最集中的地方，也和写侧水位直接相关。

`addMessage` 里有两个 4.2 细节：先 `touch` 再入链表、先入链表再累加待写字节。

```java
    public void addMessage(Object msg, int size, ChannelPromise promise) {
        Entry entry = Entry.newInstance(msg, size, total(msg), promise);
        if (tailEntry == null) {
            flushedEntry = null;
        } else {
            Entry tail = tailEntry;
            tail.next = entry;
        }
        tailEntry = entry;
        if (unflushedEntry == null) {
            unflushedEntry = entry;
        }

        // Touch the message to make it easier to debug buffer leaks.

        // this save both checking against the ReferenceCounted interface
        // and makes better use of virtual calls vs interface ones
        if (msg instanceof AbstractReferenceCountedByteBuf) {
            ((AbstractReferenceCountedByteBuf) msg).touch();
        } else {
            ReferenceCountUtil.touch(msg);
        }

        // increment pending bytes after adding message to the unflushed arrays.
        // See https://github.com/netty/netty/issues/1619
        incrementPendingOutboundBytes(entry.pendingSize, false);
    }
```

- **`touch()` 在入队时就打一次**：泄漏报告里因此能看到"这条消息曾经被排队等待写出"，比只在分配点记录有用得多。`instanceof` 分支是为了绕开接口调用——热路径上一律走虚方法会明显更慢。
- **顺序不能反**（issue 1619）：`incrementPendingOutboundBytes` 可能触发 `fireChannelWritabilityChanged`，用户 handler 在这个回调里再 `write` 一条消息。如果先加计数，第二条消息就可能插到第一条前面，乱序。

水位判断就两句：超过高水位（默认 64 KiB）标不可写，降回低水位（默认 32 KiB）以下才恢复。

```java
    private void incrementPendingOutboundBytes(long size, boolean invokeLater) {
        if (size == 0) {
            return;
        }

        long newWriteBufferSize = TOTAL_PENDING_SIZE_UPDATER.addAndGet(this, size);
        if (newWriteBufferSize > channel.config().getWriteBufferHighWaterMark()) {
            setUnwritable(invokeLater);
        }
    }
```

用"高 64 / 低 32"这组双阈值而不是单阈值，是为了避免在临界值附近反复抖动 `channelWritabilityChanged`——一次抖动可能引发上层限流、暂停读、甚至掐连接。

`remove()` 是"写出即释放"的落点：

```java
    public boolean remove() {
        Entry e = flushedEntry;
        if (e == null) {
            clearNioBuffers();
            return false;
        }
        Object msg = e.msg;

        ChannelPromise promise = e.promise;
        int size = e.pendingSize;

        removeEntry(e);

        // only release message, notify and decrement if it was not canceled before.
        if (!e.cancelled) {
            // this save both checking against the ReferenceCounted interface
            // and makes better use of virtual calls vs interface ones
            if (msg instanceof AbstractReferenceCountedByteBuf) {
                try {
                    // release now as it is flushed.
                    ((AbstractReferenceCountedByteBuf) msg).release();
                } catch (Throwable t) {
                    logger.warn("Failed to release a ByteBuf: {}", msg, t);
                }
            } else {
                ReferenceCountUtil.safeRelease(msg);
            }
            safeSuccess(promise);
            decrementPendingOutboundBytes(size, false, true);
        }

        // recycle the entry
        e.unguardedRecycle();

        return true;
    }
```

要点：

- **取消的消息不 release 在这里**——它在 `cancel` 时已经释放过了，再减一次就是"双重释放"；
- `Entry` 由 `Recycler` 池化，`unguardedRecycle()` 把壳子还回去，`msg` 的释放与 `promise` 的成功通知都发生在同一个方法里，所以"写出后还持有 msg"必须先 `retain()`；
- `pendingSize` 用的是"消息写入时估算的字节数"（`total(msg)`），不是最终的 socket 发送量——水位是"排队压力"的近似指标，不是精确的流量统计。

## Memory Leak

`ByteBuf` 是 Netty 泄漏报告里最常见的对象，因为它的生命周期跨越线程、跨越 handler，而 GC 看不见"引用计数没减到 0"这件事。

### Levels

四个等级，默认 `SIMPLE`：

| 等级 | 行为 | 采样 |
| :--- | :--- | :--- |
| `DISABLED` | 完全关闭。不建议，只在极端压测下用 | — |
| `SIMPLE` | 只报"有泄漏"，不带访问栈 | 默认每 128 次分配抽查 1 次 |
| `ADVANCED` | 报泄漏 + 记录访问栈 | 同上 |
| `PARANOID` | 同上，但每个 buffer 都跟踪 | 100% |

属性名是 `io.netty.leakDetection.level`（旧的 `io.netty.leakDetectionLevel` 已废弃）。采样间隔与栈深度另有两个属性：`samplingInterval` 默认 128、`targetRecords` 默认 4。采样是**按分配次数**抽，不是按字节，所以大 buffer 与小 buffer 被抽中的概率一样。

条数与间隔改大改小都有代价：`targetRecords` 越大，每条栈越深、报告越有用，但每次 `record` 的 CAS 链越长；`samplingInterval` 越小，抽中率越高、开销越大。生产环境用 `SIMPLE` + 默认采样，预发/压测用 `PARANOID`。

### Tracking Pipeline

包装发生在分配返回的最后一刻：

```java
    protected static ByteBuf toLeakAwareBuffer(ByteBuf buf) {
        ResourceLeakTracker<ByteBuf> leak = AbstractByteBuf.leakDetector.track(buf);
        if (leak != null) {
            if (AbstractByteBuf.leakDetector.isRecordEnabled()) {
                buf = new AdvancedLeakAwareByteBuf(buf, leak);
            } else {
                buf = new SimpleLeakAwareByteBuf(buf, leak);
            }
        }
        return buf;
    }
```

两个容易记混的点：

- **不 `switch` 等级**。这里先无条件 `track()`，采样与"是否跟踪"的判断都在 `track0()` 内部；`DISABLED` 时 `track()` 返回 `null`，自然不包装。少一次 `getLevel()` 的 volatile 读。
- **`isRecordEnabled()` 决定包哪种**：`(level == ADVANCED || level == PARANOID) && TARGET_RECORDS > 0`。所以 `SIMPLE` 与 `ADVANCED` 的差别只在包装类，泄漏的"发现机制"完全一样。

`AdvancedLeakAwareByteBuf extends SimpleLeakAwareByteBuf`——不是两个平级的包装类，`Advanced` 只在 `Simple` 之上重写 `touch` / 记录相关方法。派生视图还会被重新包装一次，保证 `slice()` 出去的视图也带着 tracker：

```java
    private SimpleLeakAwareByteBuf newSharedLeakAwareByteBuf(
            ByteBuf wrapped) {
        return newLeakAwareByteBuf(wrapped, trackedByteBuf, leak);
    }
```

注意第二个参数 `trackedByteBuf`：新包装的"被跟踪对象"仍是**原始 buffer**，而 `wrapped` 是派生的视图。所以 `slice.release()` 减到 0 时，关掉的是原始 buffer 的 leak tracker——这也是"派生视图共享父计数"在泄漏侧的体现。

### DefaultResourceLeak

`DefaultResourceLeak` 是一个 `WeakReference` 子类，本身不持有被跟踪对象（否则永远回收不掉）。它靠"还在 `allLeaks` 里"表示"还没被正常释放"。

```java
        DefaultResourceLeak(
                Object referent,
                ReferenceQueue<Object> refQueue,
                Set<DefaultResourceLeak<?>> allLeaks,
                Object initialHint) {
            super(referent, refQueue);

            assert referent != null;

            this.allLeaks = allLeaks;

            // Store the hash of the tracked object to later assert it in the close(...) method.
            // It's important that we not store a reference to the referent as this would disallow it from
            // be collected via the WeakReference.
            trackedHash = System.identityHashCode(referent);
            allLeaks.add(this);
            // Create a new Record so we always have the creation stacktrace included.
            headUpdater.set(this, initialHint == null ?
                    new TraceRecord(TraceRecord.BOTTOM) : new TraceRecord(TraceRecord.BOTTOM, initialHint));
        }
```

两个字段值得记：`trackedHash` 只存 `identityHashCode`，为了在 `close` 时校验"关的是不是同一个对象"而不持有引用；`initialHint` 让 tracker 在**创建时**就记一条（例如"由哪个 allocator 分配"），配合后续 `touch` 形成完整链路。

正常释放与 GC 走的两个信号：

```java
        boolean dispose() {
            clear();
            return allLeaks.remove(this);
        }

        @Override
        public boolean close() {
            if (allLeaks.remove(this)) {
                // Call clear so the reference is not even enqueued.
                clear();
                headUpdater.set(this, TRACK_CLOSE ? new TraceRecord(true) : null);
                return true;
            }
            return false;
        }
```

两者都在抢 `allLeaks.remove(this)`，谁先成功谁定性：`close()` 成功 → 正常释放，`clear()` 后连引用队列都不会进；`dispose()` 成功 → 说明对象被 GC 掉时还在集合里，**这就是泄漏**。`TRACK_CLOSE` 默认 true，于是 close 之后 head 会被换成一个"关闭标记"，`record0` 因此能识别"已关闭"而不再往里写。

触发 `close()` 的是包装类的 `release`，减到 0 那一刻：

```java
    public boolean release() {
        try {
            if (super.release()) {
                closeLeak();
                return true;
            }
            return false;
        } catch (IllegalReferenceCountException irce) {
            ThrowableUtil.addSuppressed(irce, leak.getCloseStackTraceIfAny());
            throw irce;
        }
    }
```

`catch` 分支是 4.2 的加分项：如果计数异常恰好发生在"已经 close 过"的对象上，就把 close 时的栈作为 suppressed 挂上去——否则你只看到"release 过头"，看不到第一次释放发生在哪。

### Report

报告时机是"下次分配"——`track0` 命中采样时先 `reportLeak()` 再建新 tracker，这就是"泄漏不是实时发现，而是下一次分配时翻旧账"的原因。

```java
    private void reportLeak() {
        boolean report = needReport();
        if (!report && leakListener == null) {
            clearRefQueue();
            return;
        }

        // Detect and report previous leaks.
        for (;;) {
            DefaultResourceLeak<?> ref = (DefaultResourceLeak<?>) refQueue.poll();
            if (ref == null) {
                break;
            }

            if (!ref.dispose()) {
                continue;
            }

            String records = ref.getReportAndClearRecords();
            if (report && reportedLeaks.add(records)) {
                if (records.isEmpty()) {
                    reportUntracedLeak(resourceType);
                } else {
                    reportTracedLeak(resourceType, records);
                }
            }

            LeakListener listener = leakListener;
            if (listener != null) {
                listener.onLeak(resourceType, records);
            }
        }
    }
```

三点：

- **从 `refQueue` 捞**：被回收的 tracker 会进 `ReferenceQueue`，能捞到就说明"对象被 GC 了但 tracker 还在 `allLeaks`"；
- **`dispose()` 返回 `false` 就跳过**：说明这个对象其实被 `close()` 过，只是 tracker 还没来得及清；
- **去重靠 `Set<String> reportedLeaks`**（`ConcurrentHashMap.newKeySet()`）：同一个栈重复泄漏只报一次，否则一条循环里的泄漏能刷满日志。
- **`LeakListener` 是 4.2 的新口子**：注册一个监听器，就能在不解析日志的情况下把泄漏接进监控——这解释了为什么 `!report && leakListener == null` 才走 `clearRefQueue()`：只要有人听，就必须解析，不能清空丢弃。

报告文本由 `getReportAndClearRecords()` 生成（取值即清空，避免同一条栈被重复收集），这也是它与"直接 `toString()`"的区别。

### Record

访问栈不是链表无限增长，而是一个固定深度的概率栈：

```java
        private void record0(Object hint) {
            // Check TARGET_RECORDS > 0 here to avoid similar check before remove from and add to lastRecords
            if (TARGET_RECORDS > 0) {
                TraceRecord oldHead;
                TraceRecord prevHead;
                TraceRecord newHead;
                boolean dropped;
                do {
                    if ((prevHead = oldHead = headUpdater.get(this)) == null ||
                            oldHead.pos == TraceRecord.CLOSE_MARK_POS) {
                        // already closed.
                        return;
                    }
                    final int numElements = oldHead.pos + 1;
                    if (numElements >= TARGET_RECORDS) {
                        final int backOffFactor = Math.min(numElements - TARGET_RECORDS, 30);
                        dropped = ThreadLocalRandom.current().nextInt(1 << backOffFactor) != 0;
                        if (dropped) {
                            prevHead = oldHead.next;
                        }
                    } else {
                        dropped = false;
                    }
                    newHead = hint != null ? new TraceRecord(prevHead, hint) : new TraceRecord(prevHead);
                } while (!headUpdater.compareAndSet(this, oldHead, newHead));
                if (dropped) {
                    droppedRecordsUpdater.incrementAndGet(this);
                }
            }
        }
```

规则：

- 栈没满（`numElements < TARGET_RECORDS`）时，每条访问都记；
- 满了之后，第 n 条记录有 `1 / 2^(n - TARGET_RECORDS)` 的概率被丢弃，越新的记录越容易被保留——所以**最后一次访问几乎一定在报告里**；
- 用 `ThreadLocalRandom` 而不是"确定性地丢弃最旧的"，是为了让固定访问模式也能抽样出"别的访问点"，而不是永远只看到循环里的那一条；
- `droppedRecords` 单独累计，报告里会写"丢了多少条"，方便判断栈是否被稀释。

`TraceRecord` 是 4.2 的类名（不是 `Record`），它靠两个哨兵位置区分链表状态：

```java
    private static class TraceRecord extends Throwable {
        private static final long serialVersionUID = 6065153674892850720L;
        public static final int BOTTOM_POS = -1;
        public static final int CLOSE_MARK_POS = -2;
```

`BOTTOM_POS` 是链尾（创建栈），`CLOSE_MARK_POS` 是"已 close"的标记。有了后者，`record0` 才能用一次 `pos` 比较就拒绝"往已关闭的 tracker 上继续写"——这是 `TRACK_CLOSE` 打开后必须有的配套判断。

### Best Practices

- **单测 / 集成测试跑 `PARANOID`**，同时保留一轮 `SIMPLE`：前者抓全部，后者抓"在生产配置下也能抓到"的那部分。
- **灰度期用 `SIMPLE` 跑够长时间**，别指望压测几分钟就暴露——泄漏往往是低频分支。
- **确认有泄漏后升 `ADVANCED`** 复现，拿访问栈定位；再不行就 `PARANOID` 圈定具体 buffer。
- **不要带着已知泄漏上全量**；`-Dio.netty.leakDetection.level` 是排障工具，不是长期配置。
- 测试代码里可以用 `ReferenceCountUtil.releaseLater(msg)` 代替手写 `try-finally`：它把释放登记到 `ThreadDeathWatcher`，**调用线程结束时**才 release。这个方法是 `@Deprecated` 的——它会推迟释放、放大内存占用，只适合单测里的一次性对象。

## Links

- [Netty](/docs/CS/Framework/Netty/Netty.md)
- [Memory Pool](/docs/CS/Framework/Netty/memory.md)
- [Channel](/docs/CS/Framework/Netty/Channel.md)
- [ChannelHandler](/docs/CS/Framework/Netty/ChannelHandler.md)
- [Codec](/docs/CS/Framework/Netty/Codec.md)
- [Transport](/docs/CS/Framework/Netty/Transport.md)

## References

1. [Reference counted objects](https://netty.io/wiki/reference-counted-objects.html)
2. [ByteBuf (Netty API Reference)](https://netty.io/4.2/api/io/netty/buffer/ByteBuf.html)
3. [RefCnt (Netty API Reference)](https://netty.io/4.2/api/io/netty/util/internal/RefCnt.html)
4. [ResourceLeakDetector (Netty API Reference)](https://netty.io/4.2/api/io/netty/util/ResourceLeakDetector.html)
