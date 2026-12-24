## Introduction

内存池只回答三个问题：**字节从哪里来、怎么切、怎么还**。Netty 在这三个问题上的答案分三层，读这一页时建议按这个顺序往下走：

1. 选哪种分配器（`Adaptive` / `Pooled` / `Unpooled`）——决定"有没有池"。
2. 池里的字节怎么切（`PoolArena` → `PoolChunk` → `run` / `PoolSubpage`）——决定"碎片和命中率"。
3. 用完怎么还、能不能被下一个线程复用（`PoolThreadCache` / `MemoryRegionCache`，以及对象层的 `Recycler`）——决定"锁竞争和 GC 压力"。

4.2 在这一层有三处结构性变化，旧资料最容易踩错的地方都在这里：

| 变化 | 4.1 | 4.2 |
| :--- | :--- | :--- |
| 默认分配器 | `PooledByteBufAllocator.DEFAULT`（Android 上 unpooled） | `new AdaptiveByteBufAllocator()`，无 Android 特判 |
| `PoolChunk` 的空间管理 | `memoryMap` 数组 + 完全二叉树逐级分裂 | `runsAvail` 优先队列 + `runsAvailMap`，按 run 切分/合并 |
| `Recycler` 的跨线程回收 | `Stack` + `WeakOrderQueue` + `DelayedQueue` | 每线程 `LocalPool`：`batch` 数组 + 一条 MPSC 队列 |

本页讲"字节与对象从哪来"。`ByteBuf` 本身的读写语义、引用计数与泄漏检测在 [ByteBuf](/docs/CS/Framework/Netty/ByteBuf.md) 里；每次 read 该申请多大缓冲由 [Recv Allocator](/docs/CS/Framework/Netty/memory.md?id=recv-allocator) 这一节负责，它在传输层的落点在 [Transport](/docs/CS/Framework/Netty/Transport.md)。

## Source Baseline

本页所有默认值以本地源码树 `netty-4.2.22.Final` 为准。先把要背下来的数字集中放一张表，后面各节只解释"为什么是这个值"：

| 项 | 默认值 | 系统属性 |
| :--- | :--- | :--- |
| 分配器类型 | `adaptive` | `io.netty.allocator.type` |
| page 大小 | 8192（下限 4096，必须是 2 的幂） | `io.netty.allocator.pageSize` |
| maxOrder | 9（合法区间 0–14） | `io.netty.allocator.maxOrder` |
| chunk 大小 | 4 MiB（`pageSize << maxOrder`，上限 1 GiB） | 由上面两项推导 |
| arena 个数 | `min(2 × CPU, 内存 / chunk / 2 / 3)` | `io.netty.allocator.numHeapArenas`、`io.netty.allocator.numDirectArenas` |
| 线程缓存条数 | small 256 / normal 64 | `io.netty.allocator.smallCacheSize`、`io.netty.allocator.normalCacheSize` |
| 缓存容量上限 | 32 KiB（只影响 normal 缓存） | `io.netty.allocator.maxCachedBufferCapacity` |
| 缓存清理周期 | 每 8192 次分配 | `io.netty.allocator.cacheTrimInterval` |
| 定时清理 | 0（不调度） | `io.netty.allocator.cacheTrimIntervalMillis` |
| 普通线程是否给缓存 | false | `io.netty.allocator.useCacheForAllThreads` |
| 单 chunk 缓存的 nioBuffer 上限 | 1023 | `io.netty.allocator.maxCachedByteBuffersPerChunk` |
| 直接内存对齐 | 0 | `io.netty.allocator.directMemoryCacheAlignment` |
| 线程本地 direct 缓冲 | 0（关闭） | `io.netty.threadLocalDirectBufferSize` |
| Recycler 单线程容量 | 4096 | `io.netty.recycler.maxCapacityPerThread` |
| Recycler 批大小 | 32 | `io.netty.recycler.chunkSize` |
| Recycler 池化比例 | 8（每 8 次发一个可池化 handle） | `io.netty.recycler.ratio` |
| 读缓冲预测 | min 64 / initial 2048 / max 65536 | 构造 `AdaptiveRecvByteBufAllocator` 时指定 |

## Allocator

`ByteBufAllocator.DEFAULT` 在 4.2 是 `ByteBufUtil.DEFAULT_ALLOCATOR`，它由静态块按系统属性选出来：

```java
    static final ByteBufAllocator DEFAULT_ALLOCATOR;
    private static final boolean SWAR_UNALIGNED = PlatformDependent.canUnalignedAccess();

    static {
        String allocType = SystemPropertyUtil.get(
                "io.netty.allocator.type", "adaptive");

        ByteBufAllocator alloc;
        if ("unpooled".equals(allocType)) {
            alloc = UnpooledByteBufAllocator.DEFAULT;
            logger.debug("-Dio.netty.allocator.type: {}", allocType);
        } else if ("pooled".equals(allocType)) {
            alloc = PooledByteBufAllocator.DEFAULT;
            logger.debug("-Dio.netty.allocator.type: {}", allocType);
        } else if ("adaptive".equals(allocType)) {
            alloc = new AdaptiveByteBufAllocator();
            logger.debug("-Dio.netty.allocator.type: {}", allocType);
        } else {
            alloc = PooledByteBufAllocator.DEFAULT;
            logger.debug("-Dio.netty.allocator.type: pooled (unknown: {})", allocType);
        }

        DEFAULT_ALLOCATOR = alloc;
```

三条分支的差别不只是"有没有池"，而是**三种不同的内存管理哲学**：

| 分配器 | 池化粒度 | 适合什么场景 | 代价 |
| :--- | :--- | :--- | :--- |
| `UnpooledByteBufAllocator` | 不池化，每次直接向 JVM / `ByteBuffer` 要 | 生命周期长的缓冲、调试、启动期 | 频繁分配释放会把压力交给 GC |
| `PooledByteBufAllocator` | jemalloc4 风格：arena → chunk → run / subpage | 追求可预测的延迟与碎片上限 | 结构性内存占用固定（chunk 4 MiB 起） |
| `AdaptiveByteBufAllocator` | anti-generational：按线程分 magazine，chunk 大小自适应 | 分配尺寸分布不稳定、线程模型复杂 | 行为随负载变化，观测方式与 pooled 不同 |

两个常被忽略的细节：

- **未知值静默回落到 pooled**。写错属性名不会报错，只会打一条 debug 日志，然后用 `PooledByteBufAllocator.DEFAULT`。排查"配置没生效"时先看这条日志。
- **`adaptive` 分支自己 new 一个实例，`pooled` / `unpooled` 用的是各自类的单例**。所以 `ByteBufAllocator.DEFAULT == PooledByteBufAllocator.DEFAULT` 在默认配置下是 `false`；判断"当前用哪套"要用 `instanceof` 或看 `metric()`，别拿 `==` 硬比。

## Pooled Allocator

`PooledByteBufAllocator` 回答"jemalloc4 风格的池长什么样"。它的结构是四层：

```
PooledByteBufAllocator
└── PoolArena[]（heap 数组 + direct 数组，各自独立）
    ├── smallSubpagePools[39]   // 每档 small 规格一条 PoolSubpage 环链
    └── PoolChunkList × 6       // qInit → q000 → q025 → q050 → q075 → q100
        └── PoolChunk（4 MiB）
            ├── runsAvail[pageIdx]  // 空闲 run 的优先队列
            └── PoolSubpage         // 一页切成等大槽位
```

### Constructor

默认值来自静态块里的这些字段声明：

```java
    private static final int DEFAULT_NUM_HEAP_ARENA;
    private static final int DEFAULT_NUM_DIRECT_ARENA;

    private static final int DEFAULT_PAGE_SIZE;
    private static final int DEFAULT_MAX_ORDER; // 8192 << 9 = 4 MiB per chunk
    private static final int DEFAULT_SMALL_CACHE_SIZE;
    private static final int DEFAULT_NORMAL_CACHE_SIZE;
    static final int DEFAULT_MAX_CACHED_BUFFER_CAPACITY;
    private static final int DEFAULT_CACHE_TRIM_INTERVAL;
    private static final long DEFAULT_CACHE_TRIM_INTERVAL_MILLIS;
    private static final boolean DEFAULT_USE_CACHE_FOR_ALL_THREADS;
    private static final int DEFAULT_DIRECT_MEMORY_CACHE_ALIGNMENT;
    static final int DEFAULT_MAX_CACHED_BYTEBUFFERS_PER_CHUNK;
    private static final boolean DEFAULT_DISABLE_CACHE_FINALIZERS_FOR_FAST_THREAD_LOCAL_THREADS;

    private static final int MIN_PAGE_SIZE = 4096;
    private static final int MAX_CHUNK_SIZE = (int) (((long) Integer.MAX_VALUE + 1) / 2);
```

几个取值的推导关系值得记住：

- **chunk 大小不是独立参数**，而是 `pageSize << maxOrder`。默认 8192 << 9 = 4 MiB；`maxOrder` 的合法区间是 0–14，并且 `pageSize << maxOrder` 不能超过 1 GiB（`MAX_CHUNK_SIZE`）。所以"把 chunk 调大"实际是在动 `maxOrder`，同时会把碎片的上限一起抬高。
- **pageSize 非法时整组回落**：校验失败会把 pageSize 重置为 8192、`directMemoryCacheAlignment` 重置为 0，而不是只忽略非法项。
- **arena 个数按"每个 arena 3 个 chunk、整体不超过内存一半"估算**，并夹在 `2 × CPU` 以内。它和 EventLoop 线程数用同一个系数 2，目的是让 Reactor 线程尽量一对一摊到 arena 上（见 [EventLoop](/docs/CS/Framework/Netty/EventLoop.md)）。
- **`DEFAULT = new PooledByteBufAllocator(PlatformDependent.directBufferPreferred())`**：单例按"是否偏好直接内存"决定默认走 direct 还是 heap。

### Arena Binding

arena 与线程的绑定不是轮询，而是**取当前线程缓存数最少的那个 arena**：

```java
        protected synchronized PoolThreadCache initialValue() {
            final PoolArena<byte[]> heapArena = leastUsedArena(heapArenas);
            final PoolArena<ByteBuffer> directArena = leastUsedArena(directArenas);

            final Thread current = Thread.currentThread();
            final EventExecutor executor = ThreadExecutorMap.currentExecutor();

            if (useCacheForAllThreads ||
                    // If the current thread is a FastThreadLocalThread we will always use the cache
                    FastThreadLocalThread.currentThreadHasFastThreadLocal() ||
                    // The Thread is used by an EventExecutor, let's use the cache as the chances are good that we
                    // will allocate a lot!
                    executor != null) {
                final PoolThreadCache cache = new PoolThreadCache(
                        heapArena, directArena, smallCacheSize, normalCacheSize,
                        DEFAULT_MAX_CACHED_BUFFER_CAPACITY, DEFAULT_CACHE_TRIM_INTERVAL, useCacheFinalizers());

                if (DEFAULT_CACHE_TRIM_INTERVAL_MILLIS > 0) {
                    if (executor != null) {
                        executor.scheduleAtFixedRate(trimTask, DEFAULT_CACHE_TRIM_INTERVAL_MILLIS,
                                DEFAULT_CACHE_TRIM_INTERVAL_MILLIS, TimeUnit.MILLISECONDS);
                    }
                }
                return cache;
            }
            // No caching so just use 0 as sizes.
            return new PoolThreadCache(heapArena, directArena, 0, 0, 0, 0, false);
        }
```

这里有三层含义：

1. **每个线程只绑一次**（`FastThreadLocal` 首次 `get` 时算），之后申请与释放都只碰这一个 arena，`PoolArena.lock` 的竞争面因此被压到"同 arena 的线程数"。
2. **不满足条件的线程仍然会绑 arena，只是拿到 size=0 的缓存**。也就是说普通线程池里的线程依旧会用池（不走 unpooled），但没有线程本地缓存，每次分配都要进 arena 的锁。给业务线程池加 `-Dio.netty.allocator.useCacheForAllThreads=true` 才会给它缓存——代价是每个线程最多 `39 × 256` 个 small 槽位常驻。
3. **定时清理默认关闭**：`cacheTrimIntervalMillis` 默认 0，只有配了非 0 值且当前线程有 `EventExecutor` 时才会 `scheduleAtFixedRate`。所以默认的清理完全靠"每 8192 次分配触发一次"的计数阈值。

### SizeClasses

`SizeClasses` 把 chunk 切成固定档位，采用的是 jemalloc4 的四分法：**首档 16 字节，每 4 档一组，组内步长随组翻倍**。默认 4 MiB chunk 下：

| 区间 | 档位数 | 判据 | 分配方式 |
| :--- | :--- | :--- | :--- |
| small（subpage） | 39 档（16 B – 28672 B） | `log2Size < pageShifts + 2` | 一页切等大槽位，走 `PoolSubpage` |
| normal（run） | 29 档（32768 B – 4 MiB） | 其余不超过 chunkSize 的档位 | 连续若干页当作一个 run |
| huge | 不建池 | 请求超过 chunkSize | `allocateHuge`，直接向 OS 要 |

三点容易记错的：

- **判据是"页内切"而不是"小于 8 KiB"**：`log2Size < pageShifts + LOG2_SIZE_CLASS_GROUP`（默认 `13 + 2 = 15`），所以小于 32 KiB 的规格都是 subpage。这也是为什么 16 KiB 的请求会去抢一页里的槽，而 32 KiB 才开始按页申请。
- **页级档位只有 32 个**（1、2、3、4 页 / 5–8 页 / 10–16 页 …… 直到 512 页），`runsAvail` 的下标就是这个 pageIdx。跨档申请只能"向上找更大的 run 再切"，不能组合多个小 run。
- **档位表是算出来的，不是硬编码的**：组数 = `log2(chunkSize) - LOG2_QUANTUM - LOG2_SIZE_CLASS_GROUP + 1`，总档位 = 组数 × 4。改 `pageSize` 或 `maxOrder` 会同时改变档位数量与 `smallMaxSizeIdx`，所以任何"按档位下标写死"的监控口径都要跟着算。

### PoolArena

`PoolArena` 有 heap 与 direct 两个实现（`HeapArena` / `DirectArena`），内部结构相同，只是底层内存来源不同。核心是"两条分配路径 + 六条使用率链表"。

按规格分三条路径，判据直接写在 `allocate` 里：

```java
    private void allocate(PoolThreadCache cache, PooledByteBuf<T> buf, final int reqCapacity) {
        final int sizeIdx = sizeClass.size2SizeIdx(reqCapacity);

        if (sizeIdx <= sizeClass.smallMaxSizeIdx) {
            tcacheAllocateSmall(cache, buf, reqCapacity, sizeIdx);
        } else if (sizeIdx < sizeClass.nSizes) {
            tcacheAllocateNormal(cache, buf, reqCapacity, sizeIdx);
        } else {
            int normCapacity = sizeClass.directMemoryCacheAlignment > 0
                    ? sizeClass.normalizeSize(reqCapacity) : reqCapacity;
            // Huge allocations are never served via the cache so just call allocateHuge
            allocateHuge(buf, normCapacity);
        }
    }
```

- **small**：先问线程缓存，再锁住该规格的链表头 `smallSubpagePools[sizeIdx]`，从 `head.next` 取一个 `PoolSubpage` 的槽位。链表头本身是一把锁，所以同规格的分配在 arena 内是串行的。
- **normal**：先问线程缓存，未命中就让六条 chunk 链按阈值依次尝试 `PoolChunk.allocateRun`。
- **huge**：不进缓存、不进 chunk，直接 `allocateHuge`。这就是"超过 4 MiB 的请求不受池约束"的实现位置。

六条链的阈值与串联关系来自构造器，注意**向后一步到位、向前逐级回落**：

```java
        q100 = new PoolChunkList<T>(this, null, 100, Integer.MAX_VALUE, sizeClass.chunkSize);
        q075 = new PoolChunkList<T>(this, q100, 75, 100, sizeClass.chunkSize);
        q050 = new PoolChunkList<T>(this, q100, 50, 100, sizeClass.chunkSize);
        q025 = new PoolChunkList<T>(this, q050, 25, 75, sizeClass.chunkSize);
        q000 = new PoolChunkList<T>(this, q025, 1, 50, sizeClass.chunkSize);
        qInit = new PoolChunkList<T>(this, q000, Integer.MIN_VALUE, 25, sizeClass.chunkSize);

        q100.prevList(q075);
        q075.prevList(q050);
        q050.prevList(q025);
        q025.prevList(q000);
        q000.prevList(null);
        qInit.prevList(qInit);
```

| 链 | 使用率区间 | 向后（变满时） | 向前（变空时） |
| :--- | :--- | :--- | :--- |
| `qInit` | 小于 25% | → `q000` | 自身（刚建好的 chunk 没地方再退） |
| `q000` | 1% – 50% | → `q025` | `null`：整块归还给 OS |
| `q025` | 25% – 75% | → `q050` | → `q000` |
| `q050` | 50% – 100% | → `q100` | → `q025` |
| `q075` | 75% – 100% | → `q100` | → `q050` |
| `q100` | 100% | — | → `q075` |

两处细节：`q050` 与 `q075` 的 `nextList` 都指向 `q100`，即使用率一旦到 100% 就直接跳过去，不逐级走；`qInit.prevList(qInit)` 是自环，等价于"停在原地"，真正会释放 chunk 的只有 `q000` 那条通向 `null` 的边。

### PoolChunk

4.2 的 `PoolChunk` 不再用 `memoryMap` 逐级分裂，而是**把空闲空间按 run 管理，分配结果压进一个 long 叫 handle**。源码头部的注释就是这套编码的规范：

```java
 * a handle is a long number, the bit layout of a run looks like:
 *
 * oooooooo ooooooos ssssssss ssssssue bbbbbbbb bbbbbbbb bbbbbbbb bbbbbbbb
 *
 * o: runOffset (page offset in the chunk), 15bit
 * s: size (number of pages) of this run, 15bit
 * u: isUsed?, 1bit
 * e: isSubpage?, 1bit
 * b: bitmapIdx of subpage, zero if it's not subpage, 32bit
 *
 * runsAvailMap:
 * ------
 * a map which manages all runs (used and not in used).
 * For each run, the first runOffset and last runOffset are stored in runsAvailMap.
 * key: runOffset
 * value: handle
```

配套两个索引：

- `runsAvail`：数组，每个元素是一条 `IntPriorityQueue`，同规格（同页数）的空闲 run 都在同一条队列里，队列内按 `runOffset` 排序——**优先取地址最低的 run**，牺牲一点局部性换更小的碎片。
- `runsAvailMap`：`runOffset → handle` 的映射，每条 run 的首尾两页各存一份，用来在释放时 O(1) 判断"前后邻居是谁、能不能合并"。

分配一个 page 级规格的过程是"向上找、切尾、留头"：

```java
    private long splitLargeRun(long handle, int needPages) {
        assert needPages > 0;

        int totalPages = runPages(handle);
        assert needPages <= totalPages;

        int remPages = totalPages - needPages;

        if (remPages > 0) {
            int runOffset = runOffset(handle);

            // keep track of trailing unused pages for later use
            int availOffset = runOffset + needPages;
            long availRun = toRunHandle(availOffset, remPages, 0);
            insertAvailRun(availOffset, remPages, availRun);

            // not avail
            return toRunHandle(runOffset, needPages, 1);
        }

        //mark it as used
        handle |= 1L << IS_USED_SHIFT;
        return handle;
    }
```

把这条链路连起来看：

1. `allocateRun(runSize)` 先把字节数换算成页数，再用 `pages2pageIdx` 找到所属 pageIdx，然后 `runFirstBestFit` 从该档位向上找第一个非空队列（找不到返回 -1，交给下一条 chunk 链）。
2. 取队首（最低 offset）的 handle，左移 32 位补出 `bitmapIdx` 字段的位置，登记"这条 run 不再空闲"，再交给 `splitLargeRun` 切分。
3. 尾部剩余页重新插回 `runsAvail`，头部按 `needPages` 标记 `isUsed=1` 返回；正好用完则只置 `isUsed` 位。
4. `free` 时先按 `isSubpage` 决定是还槽位还是还 run；还 run 走 `collapseRuns`：向前用 `getAvailRunByOffset(runOffset - 1)` 试探、向后用 `runOffset + pages` 试探，能并就并，最后插回队列并累加 `freeBytes`。

三个附带机制：

- `freeBytes` 与 `usage()` 是六条 chunk 链判断"该往哪条链挪"的唯一依据，所以 `allocateRun` / `free` 里对 `freeBytes` 的加减不能漏。
- `cachedNioBuffers`：`PoolChunk` 会缓存释放回来的 `ByteBuffer`（默认上限 1023 个，`ArrayDeque` 初始容量 8），避免每次分配都重新包装 `ByteBuffer` 对象；这是"对象复用"，不是"字节复用"。
- `pinnedBytes`：仅在 `-Dio.netty.trackPinnedMemory=true`（默认开）时统计，用 `LongAdder` 记"已经分配给 subpage 但还没被用掉的字节"，用于排查"chunk 很空但申请不到"这类现象。

<div style="text-align: center;">

![PoolChunk 的位域与两级索引](./img/poolchunk-layout.svg)

</div>

<p style="text-align: center;">图 1. PoolChunk 的三级单位与 handle 位域：page 是最小分配单位，run 是连续若干 page，chunk 是若干 run；分配结果就是一个 long。</p>

### PoolSubpage

small 规格靠 `PoolSubpage` 把一页（或连续几页）切成等大的槽位。它的核心是一个 `long[] bitmap`：

- `maxNumElems = runSize / elemSize`，`numAvail` 是剩余槽位数，`bitmapLength = (maxNumElems >>> 6) + (有余则 +1)`——一位一个槽，64 位一个字。
- 构造时 `runSize` 由 `calculateRunSize(sizeIdx)` 选出：从 1 页开始逐页累加，直到"页内元素数达到上限（默认 512）"或"`runSize` 恰好是元素大小的整数倍"任一条件满足；若已越过上限，再逐页回退到不超过上限。所以 16 字节规格拿 1 页切 512 槽，28672 字节规格拿 7 页切 2 槽。
- 分配与释放都是位运算，`nextAvail` 缓存"上一次刚归还的槽位"，让回收后的槽优先被下一个申请命中：

```java
    long allocate() {
        if (numAvail == 0 || !doNotDestroy) {
            return -1;
        }

        final int bitmapIdx = getNextAvail();
        if (bitmapIdx < 0) {
            removeFromPool(); // Subpage appear to be in an invalid state. Remove to prevent repeated errors.
            throw new AssertionError("No next available bitmap index found (bitmapIdx = " + bitmapIdx + "), " +
                    "even though there are supposed to be (numAvail = " + numAvail + ") " +
                    "out of (maxNumElems = " + maxNumElems + ") available indexes.");
        }
        int q = bitmapIdx >>> 6;
        int r = bitmapIdx & 63;
        assert (bitmap[q] >>> r & 1) == 0;
        bitmap[q] |= 1L << r;

        if (-- numAvail == 0) {
            removeFromPool();
        }

        return toHandle(bitmapIdx);
    }
```

链表语义（这一段最容易只看半句就误解）：

- **满了离链、空了回链**：`numAvail` 归零时 `removeFromPool()`；释放时 `numAvail++ == 0` 才 `addToPool(head)`，也就是"从 0 变 1"的那一刻挂回链表。
- **全部空闲 ≠ 立即销毁**：当 `numAvail == maxNumElems` 时，如果 `prev == next`（池里只剩自己）就保留，否则 `doNotDestroy = false` 并离链，返回 `false` 让 `PoolChunk` 真正回收这块 run。
- **`maxNumElems == 1` 的特例**：只有一个槽的 subpage 在 `free` 时会先 `addToPool` 再直接返回 `true`，注释解释了原因——否则后面的回收代码永远走不到，这个 subpage 会被永久占住。
- `doNotDestroy` 是"还能不能还回去"的开关：`allocate()` 里一旦发现它为 `false` 就直接返回 -1，避免把已经在销毁路径上的页再分出去。

### PoolThreadCache and MemoryRegionCache

线程缓存解决的是"同尺寸反复申请释放"的锁竞争与 cacheline 抖动。默认一个线程拿到四组缓存数组：**subpage / normal × heap / direct**。

- **subpage 缓存**：按 sizeIdx 每档一个 `MemoryRegionCache`，容量 `smallCacheSize`（默认 256）。注意这是**每档** 256，默认 39 档 subpage 规格，理论上一线程最多可滞留 9984 个对象引用——所以"smallCacheSize 调大"在 multi-tenant 场景里是内存放大器。
- **normal 缓存**：只为 `size ≤ maxCachedBufferCapacity`（默认 32 KiB）的 normal 档建缓存。默认参数下 normal 起始档就是 32768，所以**实际只会建 1 个 normal 缓存**，容量 `normalCacheSize`（默认 64）。想让 64 KiB / 128 KiB 也进线程缓存，要同时调大 `maxCachedBufferCapacity`。
- **每个缓存内部是一条固定容量的 MPSC 队列**，元素是 `Entry(chunk, nioBuffer, handle)` 三元组；命中的分配不走 arena 锁，只在队列上做一次 `relaxedPoll`。

清理有两套机制，互不替代：

| 机制 | 触发条件 | 默认状态 |
| :--- | :--- | :--- |
| 计数清理 | 累计分配次数达到 `cacheTrimInterval`（8192）时 `trim()` 一次 | 开 |
| 定时清理 | `cacheTrimIntervalMillis > 0` 且线程有 `EventExecutor` 时按周期调度 | 关（默认 0） |
| 线程退出 | `FastThreadLocal.onRemoval` / finalizer 调 `free()`，用 CAS 保证只执行一次 | 开 |

`trim()` 会把四组缓存数组里的条目**全部**清空并归还给 arena（不是清一半），所以它的效果是"周期性把线程缓存打回原点"。这也解释了为什么 `cacheTrimInterval` 调小会看到吞吐抖动、调大则内存常驻更高。

### Huge and Unpooled Fallback

超过 chunkSize 的请求（默认 > 4 MiB）走 `allocateHuge`：直接分配一块独立的堆内/堆外内存，释放即归还，不进 chunk、不进线程缓存。它的指标单独记在 `numHugeAllocations` / `numHugeDeallocations`，所以在"池内存稳定但 RSS 还在涨"的场景里，先看 huge 计数。

`UnpooledByteBufAllocator` 则是整条路径都不池化，只保留"复合缓冲拼接"等能力。它常常出现在两个地方：显式 `-Dio.netty.allocator.type=unpooled`，以及某些组件的内部临时缓冲。判断一个 `ByteBuf` 有没有池，看 `buf.alloc()` 的类型，别按"是不是 direct"来猜。

## Adaptive Allocator

`AdaptiveByteBufAllocator` 是 4.2 的默认分配器，也是三个合法取值里唯一"每次 new 实例"的分支。这一节分两层读：外层类管 direct / heap 与指标，内层的 `AdaptivePoolingAllocator` 才是那套自适应池。

### AdaptiveByteBufAllocator

类声明与注释如下。注意 "experimental" 只写在 Javadoc 里，类本身是 `final` 且没有 `@UnstableApi`——带 `@UnstableApi` 的反而是包级私有的 `AdaptivePoolingAllocator`：

```java
/**
 * An auto-tuning pooling {@link ByteBufAllocator}, that follows an anti-generational hypothesis.
 * <p>
 * <strong>Note:</strong> this allocator is <strong>experimental</strong>. It is recommended to roll out usage slowly,
 * and to carefully monitor application performance in the process.
 * <p>
 * See the {@link AdaptivePoolingAllocator} class documentation for implementation details.
 */
public final class AdaptiveByteBufAllocator extends AbstractByteBufAllocator
        implements ByteBufAllocatorMetricProvider, ByteBufAllocatorMetric {
```

它内部持有 direct / heap 两个池，构造器也只有三种形态，没有 initial / min / max 之类的容量参数：

```java
    public AdaptiveByteBufAllocator(boolean preferDirect, boolean useCacheForNonEventLoopThreads) {
        super(preferDirect);
        direct = new AdaptivePoolingAllocator(new DirectChunkAllocator(this), useCacheForNonEventLoopThreads);
        heap = new AdaptivePoolingAllocator(new HeapChunkAllocator(this), useCacheForNonEventLoopThreads);
    }
```

四个要点：

- **`preferDirect` 的判据不同**：无参构造用 `this(!PlatformDependent.isExplicitNoPreferDirect())`，只认显式 `-Dio.netty.noPreferDirect`；而 `PooledByteBufAllocator.DEFAULT` 用的是 `directBufferPreferred()`。同一台机器上两套分配器的默认偏好可能不一致。
- **`ChunkAllocator` 是"chunk 从哪来"的回调**：heap 侧产出 `UnpooledUnsafeHeapByteBuf` / `UnpooledHeapByteBuf`，direct 侧产出 `UnsafeByteBufUtil.newDirectByteBuf`。也就是说**最底层内存仍然是 unpooled 分配的**，池化只发生在 chunk 之上的切分。
- **第三个构造参数**来自 `io.netty.allocator.useCachedMagazinesForNonEventLoopThreads`（默认 false），决定非 EventLoop 线程要不要建线程本地 magazine 组。
- **`metric()` 返回自身**，能给的只有 `usedHeapMemory()` / `usedDirectMemory()` 两个聚合值，没有 arena / chunk 级细分。

### AdaptivePoolingAllocator

Javadoc 把设计动机写得最清楚（摘录前三段）：

```java
 * An auto-tuning pooling allocator, that follows an anti-generational hypothesis.
 * <p>
 * The allocator is organized into a list of Magazines, and each magazine has a chunk-buffer that they allocate buffers
 * from.
 * <p>
 * The magazines hold the mutexes that ensure the thread-safety of the allocator, and each thread picks a magazine
 * based on the id of the thread. This spreads the contention of multi-threaded access across the magazines.
 * If contention is detected above a certain threshold, the number of magazines are increased in response to the
 * contention.
 * <p>
 * The magazines maintain histograms of the sizes of the allocations they do. The histograms are used to compute the
 * preferred chunk size. The preferred chunk size is one that is big enough to service 10 allocations of the
 * 99-percentile size. This way, the chunk size is adapted to the allocation patterns.
```

四个入口门禁写在 `allocate` 里，决定了"这次请求会不会进池、进哪一组 magazine"：

```java
    private AdaptiveByteBuf allocate(int size, int maxCapacity, Thread currentThread, AdaptiveByteBuf buf) {
        AdaptiveByteBuf allocated = null;
        if (size <= MAX_POOLED_BUF_SIZE) {
            final int index = sizeClassIndexOf(size);
            MagazineGroup[] magazineGroups;
            if (!FastThreadLocalThread.currentThreadWillCleanupFastThreadLocals() ||
                    IS_LOW_MEM ||
                    (magazineGroups = threadLocalGroup.get()) == null) {
                magazineGroups = sizeClassedMagazineGroups;
            }
            if (index < magazineGroups.length) {
                allocated = magazineGroups[index].allocate(size, maxCapacity, currentThread, buf);
            } else if (!IS_LOW_MEM) {
                allocated = largeBufferMagazineGroup.allocate(size, maxCapacity, currentThread, buf);
            }
        }
        if (allocated == null) {
            allocated = allocateFallback(size, maxCapacity, currentThread, buf);
        }
        return allocated;
    }
```

读法：

- **超过 `MAX_POOLED_BUF_SIZE` 直接不池化**（走 `allocateFallback`），这条判断在最外层，先于任何 magazine。
- **线程本地 magazine 组有条件**：线程必须"会被清理"的 `FastThreadLocalThread`、非低内存模式、且 `threadLocalGroup.get()` 不为 null；否则回落到共享的 `sizeClassedMagazineGroups`。`threadLocalGroup` 的 `initialValue()` 里还要求 `useCacheForNonEventLoopThreads || ThreadExecutorMap.currentExecutor() != null`，所以默认只有 EventLoop 线程才有自己的组。
- **每组对应一个 size class**：`createMagazineGroupSizeClasses` 按 `SIZE_CLASSES` 逐档建 `MagazineGroup`，每组配一个 `SizeClassChunkManagementStrategy(segmentSize)`；超出档位表的大缓冲走 `largeBufferMagazineGroup`，配 `BuddyChunkManagementStrategy`。
- **`sizeClassIndexOf` 是查表**：先把请求按 32 B 粒度向上取整（`size + 31 >> 5`），再查 `SIZE_INDEXES`；返回 `SIZE_CLASSES_COUNT` 表示"比最大档还大"。

"anti-generational（反代际）"是它与 jemalloc 风格最大的分歧：传统池化假设"刚分配的对象很快死"，按生命周期分代；自适应分配器假设**缓冲区寿命跟分配它的线程/任务绑定**，所以按线程分 magazine 而不是按代回收。它和 `PooledByteBufAllocator` 的对照：

| 维度 | `PooledByteBufAllocator` | `AdaptiveByteBufAllocator` |
| :--- | :--- | :--- |
| 竞争分摊 | 固定 `2 × CPU` 个 arena，线程绑一个 | 每个 size class 一组 magazine，初始 1 个，竞争超阈值扩容，上限 `2 × CPU` |
| 规格 | jemalloc4 的 68 档（16 B – 4 MiB） | 16 档混合档位（32 B – 16896 B），外加按 32 B 粒度查表 |
| chunk 大小 | 固定 `pageSize << maxOrder`（4 MiB） | 按分配直方图自适应：能装下 10 次 p99 分配 |
| 大缓冲 | 走 huge 直连 OS | 超过 `MAX_POOLED_BUF_SIZE`（1 MiB）不池化 |
| 跨线程共享 | 只有 chunk 级的 chunkList | magazine 之间另有 chunk 复用队列 |
| 观测 | 三层 metric（allocator / arena / chunk） | 只暴露 `usedHeapMemory` / `usedDirectMemory` 聚合 |

关键常量（默认值直接决定"多大的请求会被池化"）：

```java
    static final int MIN_CHUNK_SIZE = 128 * 1024;
    private static final int EXPANSION_ATTEMPTS = 3;
    private static final int INITIAL_MAGAZINES = 1;
    private static final int RETIRE_CAPACITY = 256;
    private static final int MAX_STRIPES = IS_LOW_MEM ? 1 : NettyRuntime.availableProcessors() * 2;
    private static final int BUFS_PER_CHUNK = 8; // For large buffers, aim to have about this many buffers per chunk.

    /**
     * The maximum size of a pooled chunk, in bytes. Allocations bigger than this will never be pooled.
     * <p>
     * This number is 8 MiB, and is derived from the limitations of internal histograms.
     */
    private static final int MAX_CHUNK_SIZE = IS_LOW_MEM ?
            2 * 1024 * 1024 : // 2 MiB for systems with small heaps.
            8 * 1024 * 1024; // 8 MiB.
    private static final int MAX_POOLED_BUF_SIZE = MAX_CHUNK_SIZE / BUFS_PER_CHUNK;
```

由此可以推出三条硬边界：

- **下限 128 KiB**：chunk 不会小于这个值，且 chunk 大小按最小 chunk 的整数倍申请，把"chunk 尺寸偏差"造成的碎片从物理内存推到虚拟内存。
- **上限 8 MiB（低内存机器 2 MiB）**：`MAX_POOLED_BUF_SIZE = 8 MiB / 8 = 1 MiB`，所以**超过 1 MiB 的请求直接不池化**——这比 pooled 的 4 MiB 阈值低得多，是两套分配器在"大对象"上的关键差异。
- **低内存判据**：`Runtime.maxMemory() ≤ 512 MiB` 时自动进入 `IS_LOW_MEM`，可用 `-Dio.netty.allocator.lowMemory` 覆盖；此时 magazine 上限降为 1，且默认关闭线程本地 magazine 组（`io.netty.allocator.disableThreadLocalMagazinesOnLowMemory` 默认 true），避免小堆机器上"每线程一套缓存"。

规格表用的是"2 的幂 + 2 的幂加一点"的混合档位，注释给的动机是 framing 协议常在 2^n 载荷上再加头/校验：

```java
    private static final int[] SIZE_CLASSES = {
            32,
            64,
            128,
            256,
            512,
            640, // 512 + 128
            1024,
            1152, // 1024 + 128
            2048,
            2304, // 2048 + 256
            4096,
            4352, // 4096 + 256
            8192,
            8704, // 8192 + 512
            16384,
            16896, // 16384 + 512
    };
```

`SIZE_INDEXES` 是按 32 B 粒度建的反查表（长度 16896/32 + 1），所以"请求多大 → 哪一档"是一次数组读。这带来一个容易误判的现象：**请求 5000 字节实际落在 8192 档**，容器里算"内存放大倍数"时要按档位而不是按请求值算。

三个可调项各有明确用途：

| 属性 | 默认 | 用途 |
| :--- | :--- | :--- |
| `io.netty.allocator.chunkReuseQueueCapacity` | `2 × CPU` | magazine 之间复用 chunk 的队列长度；抖动大的负载可以调大 |
| `io.netty.allocator.threadLocalChunkCacheMaxBytes` | 8 MiB | 每档线程本地 chunk 缓存上限，超过就拒绝入缓存、直接标记回收 |
| `io.netty.allocator.magazineBufferQueueCapacity` | 1024 | 只池化 `ByteBuf` 外壳（不池化内存），用来降 GC |
| `io.netty.allocator.useCachedMagazinesForNonEventLoopThreads` | false | 非 EventLoop 线程是否也建线程本地 magazine 组 |

最后强调一次层次差别：`AdaptiveByteBufAllocator` 是**内存分配器**，`AdaptiveRecvByteBufAllocator` 只**预测每次 read 申请多少字节**。名字像，职责完全不同。

## Recycler

`Recycler` 是对象池，不是字节池：它回收的是"对象壳子"（写路径上的 Entry、各种包装对象），池里存的是引用，真正的字节仍归上面的分配器管。

4.2 把它整体重写了。**4.1 那套 `Stack` + `WeakOrderQueue` + `DelayedQueue`（同线程栈 + 跨线程弱引用队列 + 延迟归还）已经不存在**，现在的模型是"每线程一个 `LocalPool`，池内一条数组快路径 + 一条 MPSC 队列慢路径"。四个默认值先把规模感建立起来：

```java
        DEFAULT_MAX_CAPACITY_PER_THREAD = maxCapacityPerThread;
        DEFAULT_QUEUE_CHUNK_SIZE_PER_THREAD = SystemPropertyUtil.getInt("io.netty.recycler.chunkSize", 32);

        // By default, we allow one push to a Recycler for each 8th try on handles that were never recycled before.
        // This should help to slowly increase the capacity of the recycler while not be too sensitive to allocation
        // bursts.
        RATIO = max(0, SystemPropertyUtil.getInt("io.netty.recycler.ratio", 8));

        BLOCKING_POOL = SystemPropertyUtil.getBoolean("io.netty.recycler.blocking", false);
        BATCH_FAST_TL_ONLY = SystemPropertyUtil.getBoolean("io.netty.recycler.batchFastThreadLocalOnly", true);
```

`maxCapacityPerThread` 的默认值是 4096（`DEFAULT_INITIAL_MAX_CAPACITY_PER_THREAD = 4 * 1024`），可被 `io.netty.recycler.maxCapacityPerThread` 覆盖，也兼容旧的 `io.netty.recycler.maxCapacity`；配成 0 等于"彻底关掉池化"。

### LocalPool

池的本体是一个抽象类，`GuardedLocalPool` 与 `UnguardedLocalPool` 只差 handle 的类型与校验：

```java
    private abstract static class LocalPool<H, T> {
        private final int ratioInterval;
        private final H[] batch;
        private int batchSize;
        private Thread owner;
        private MessagePassingQueue<H> pooledHandles;
        private int ratioCounter;

        LocalPool(int maxCapacity) {
            // if there's no capacity, we need to never allocate pooled objects.
            // if there's capacity, because there is a shared pool, we always pool them, since we cannot trust the
            // thread unsafe ratio counter.
            this.ratioInterval = maxCapacity == 0? -1 : 0;
            this.owner = null;
            batch = null;
            batchSize = 0;
            pooledHandles = createExternalMcPool(maxCapacity);
            ratioCounter = 0;
        }

        @SuppressWarnings("unchecked")
        LocalPool(Thread owner, int maxCapacity, int ratioInterval, int chunkSize) {
            this.ratioInterval = ratioInterval;
            this.owner = owner;
            batch = owner != null? (H[]) new Object[chunkSize] : null;
            batchSize = 0;
            pooledHandles = createExternalScPool(chunkSize, maxCapacity);
            ratioCounter = ratioInterval; // Start at interval so the first one will be recycled.
        }
```

- `batch` 是 **owner 线程独占** 的定长数组，按栈用（`batchSize` 当栈顶）：取对象从栈顶拿，还对象也压栈顶，LIFO 让"刚还的对象立刻被复用"。
- `pooledHandles` 是**跨线程**入口：别的线程回收时只能 `relaxedOffer` 进队列，由 owner 线程在 `acquire` 时 `relaxedPoll` 取走。
- `ratioCounter` 从 `ratioInterval` 起步，保证"第一个被创建的对象一定是可池化的"，之后按比例发。
- 尺寸归一化在构造器里做：容量 `max(4, maxCapacityPerThread)`，批大小 `max(2, min(chunkSize, maxCapacityPerThread >> 1))`。所以 `chunkSize` 配得比容量一半还大会被自动夹住。

取与还的路径：

```java
        protected final H acquire() {
            int size = batchSize;
            if (size == 0) {
                // it's ok to be racy; at worst we reuse something that won't return back to the pool
                final MessagePassingQueue<H> handles = pooledHandles;
                if (handles == null) {
                    return null;
                }
                return handles.relaxedPoll();
            }
            int top = size - 1;
            final H h = batch[top];
            batchSize = top;
            batch[top] = null;
            return h;
        }

        protected final void release(H handle) {
            Thread owner = this.owner;
            if (owner != null && Thread.currentThread() == owner && batchSize < batch.length) {
                batch[batchSize] = handle;
                batchSize++;
            } else if (owner != null && isTerminated(owner)) {
                pooledHandles = null;
                this.owner = null;
            } else {
                MessagePassingQueue<H> handles = pooledHandles;
                if (handles != null) {
                    handles.relaxedOffer(handle);
                }
            }
        }
```

注意 `release` 的三个分支顺序：**owner 线程且 batch 未满 → 进 batch；owner 已终止 → 直接丢弃整个队列并解绑 owner；其余 → 进跨线程队列**。"owner 已终止就丢队列"是为了不让死线程的对象被无限期扣住（J9 上用 `!owner.isAlive()` 代替 `getState()`，见 netty#13347）。

### Ratio and Handle

`Recycler.get()` 和 handle 的发放规则：

```java
    @SuppressWarnings("unchecked")
    public final T get() {
        if (localPool != null) {
            return localPool.getWith(this);
        } else {
            if (!FastThreadLocalThread.currentThreadWillCleanupFastThreadLocals()) {
                return newObject((Handle<T>) NOOP_HANDLE);
            }
            return threadLocalPool.get().getWith(this);
        }
    }
```

两个门禁叠加在一起，决定了"这次分配到底会不会进池"：

1. **线程能不能清缓存**：只有 `FastThreadLocalThread`（且会被清理）才走 `threadLocalPool`；普通线程直接 `newObject(NOOP_HANDLE)`，回收时什么也不做——即不池化。这和 `PoolThreadCache` 的判据不同，不要混着讲。
2. **本次有没有池化额度**：`canAllocatePooled()` 里 `ratioInterval < 0`（容量 0）返回 false，`== 0`（共享池）返回 true，否则每 `ratio` 次申请才发一个 `DefaultHandle`。源码注释的原话是"one push to a Recycler for each 8th try on handles that were never recycled before"。

拿到 `DefaultHandle` 的对象在回收时要过两道校验：

```java
        @Override
        public void recycle(Object object) {
            if (object != value) {
                throw new IllegalArgumentException("object does not belong to handle");
            }
            toAvailable();
            localPool.release(this);
        }
```

`value` 与 `state`（`CLAIMED` / `AVAILABLE`，用 `AtomicIntegerFieldUpdater` 改）保证三件事：**拿错 handle 回收抛 `IllegalArgumentException`；重复回收抛 `IllegalStateException("Object has been recycled already.")`；`claim()` 时断言对象确实处于 `AVAILABLE`**。`UnguardedLocalPool` 用单个 `LocalPoolHandle` 省掉 `value` 与状态，官方注明"USE IT CAREFULLY"，只给内部幂等场景用。

<div style="text-align: center;">

![Recycler 的 LocalPool 结构](./img/recycler-localpool.svg)

</div>

<p style="text-align: center;">图 2. Recycler 的 LocalPool 结构：owner 线程走 batch 数组快路径，跨线程归还落进 MPSC 队列，取的时候先取栈顶再取队列。</p>

### Migration from 4.1

从 4.1 迁过来时，行为差异集中在 API 与线程模型上：

| 4.1 概念 | 4.2 现状 | 迁移动作 |
| :--- | :--- | :--- |
| `Stack`、`WeakOrderQueue`、`DelayedQueue` | 删除 | 不要再看 `linkCapacity`、`maxDelayedQueuesPerThread` 这些参数 |
| `Recycler.recycle(T, Handle)` | `@Deprecated` | 改成 `handle.recycle(obj)` |
| `Recycler(maxCapacity, maxSharedCapacityFactor, ratio, maxDelayedQueuesPerThread, delayedQueueRatio)` | `@Deprecated`，参数保留但内部忽略 | 改用 `(maxCapacityPerThread, interval, chunkSize)` 或无参 |
| `Recycler(boolean)` 决定是否建线程本地池 | 仍保留，但能否池化还取决于线程类型 | 普通线程池里的 `Recycler` 基本拿不到池化对象 |
| 跨线程回收靠弱引用队列 | `newMpscQueue(chunkSize, maxCapacity)` | 队列容量与批大小从此可配 |
| 线程绑定固定 | 新增 `Recycler(Thread owner, ...)` / `unpinOwner(recycler)` | 需要在线程外建池或提前解绑时显式指定 owner |

一个实践层面的提醒：`Recycler` 的收益来自"同一线程反复创建同类对象"。如果对象在 A 线程创建、B 线程回收，实际走的是 MPSC 队列而不是 batch，收益会明显下降；这种跨线程生命周期错配，调 `chunkSize` 也救不回来。

## Recv Allocator

`RecvByteBufAllocator` 管的是"**这次 read 申请多大的缓冲**"，不是"内存怎么池化"。它在读循环里的位置是：`IoHandler` 读到可读事件 → `allocHandle.allocate(allocator)` 拿一块缓冲 → `read` 填入 → 用 `lastBytesRead` 反馈给下一轮。

默认实现是 `AdaptiveRecvByteBufAllocator`，每个 `ChannelConfig` 构造时新建一个（`DefaultChannelConfig` 的构造器里 `this(channel, new AdaptiveRecvByteBufAllocator())`），所以**每个 Channel 都有独立的预测器状态**，互不影响。

```java
    public static final int DEFAULT_MINIMUM = 64;
    // Use an initial value that is bigger than the common MTU of 1500
    public static final int DEFAULT_INITIAL = 2048;
    public static final int DEFAULT_MAXIMUM = 65536;
```

注意 `DEFAULT_INITIAL` 是 **2048**（注释写明"比常见 MTU 1500 大"），不是旧资料里的 1024；类注释里那句"starts from 1024"是没跟着改的过期描述，以常量值为准。

预测算法在 `AdaptiveCalculator` 里，两张表决定一切：

```java
    private static final int INDEX_INCREMENT = 4;
    private static final int INDEX_DECREMENT = 1;

    private static final int[] SIZE_TABLE;

    static {
        List<Integer> sizeTable = new ArrayList<Integer>();
        for (int i = 16; i < 512; i += 16) {
            sizeTable.add(i);
        }

        // Suppress a warning since i becomes negative when an integer overflow happens
        for (int i = 512; i > 0; i <<= 1) {
            sizeTable.add(i);
        }
```

```java
    public void record(int size) {
        if (size <= SIZE_TABLE[max(0, index - INDEX_DECREMENT)]) {
            if (decreaseNow) {
                index = max(index - INDEX_DECREMENT, minIndex);
                nextSize = min(max(SIZE_TABLE[index], minCapacity), maxCapacity);
                decreaseNow = false;
            } else {
                decreaseNow = true;
            }
        } else if (size >= nextSize) {
            index = min(index + INDEX_INCREMENT, maxIndex);
            nextSize = max(min(SIZE_TABLE[index], maxCapacity), minCapacity);
            decreaseNow = false;
        }
    }
```

读出来的四句话：

1. **档位表前段细、后段粗**：16–496 每 16 字节一档，512 之后逐次翻倍，直到溢出为止。所以小缓冲的调节精度是 16 B，大缓冲是成倍跳。
2. **涨得快、跌得慢**：`INDEX_INCREMENT = 4`，一次"读满"就向上跳 4 档（2048 → 32768 是 ×16）；跌需要连续两次"读不满"才降 1 档。
3. **两个反馈入口**：`lastBytesRead == attemptedBytesRead` 时立即 `record`（不等读完整个循环，突发流量能马上放大缓冲）；循环结束再用 `readComplete` 里的 `totalBytesRead` 记一次。
4. **上下限夹住**：`nextSize` 始终被夹在 `[minCapacity, maxCapacity]`，默认即 64 – 65536。

三种实现的选择：

| 实现 | 行为 | 适用 |
| :--- | :--- | :--- |
| `AdaptiveRecvByteBufAllocator` | 默认，按上面的算法升降 | 大多数连接 |
| `FixedRecvByteBufAllocator` | 恒定为构造时给的大小 | 流量特征已知、想省掉预测开销 |
| 自定义实现 | 自己实现 `newHandle()` | 特殊协议（固定帧长、需要按连接画像调） |

两个 API 层面的 4.2 事实：`Handle` 接口已 `@Deprecated`，改用 `ExtendedHandle`；`maxMessagesPerRead()` 相关的构造参数与字段也标注了废弃，注释给出的理由是"state for maxMessagesPerRead which is typically based upon channel type"——也就是说**一次读循环读多少条消息由通道类型决定**，不再由分配器持有。

需要强调的边界：`RecvByteBufAllocator` 只决定"申请多大"，真正的内存仍由 `ByteBufAllocator` 分配；调大 `maximum` 会直接推高每连接的缓冲占用，在万级连接上比调 `chunk` 更容易把直接内存打爆。

## Metrics

三层指标各有分工，排查时按"从粗到细"读：

| 层 | 类型 | 能回答什么 |
| :--- | :--- | :--- |
| 分配器 | `PooledByteBufAllocatorMetric` | heap / direct 各用了多少、几个 arena、几个线程缓存，以及 `chunkSize`、`smallCacheSize`、`normalCacheSize` 的生效值 |
| arena | `PoolArenaMetric` | `numAllocations` / `numDeallocations` / `numActiveBytes`、当前 chunk 数、`numThreadCaches`、各档分配计数 |
| chunk / subpage | `PoolChunkMetric`、`PoolSubpageMetric` | 单块 chunk 的 `usage` / `freeBytes` / `chunkSize`；单页的 `elementSize` / `maxNumElements` / `numAvailable` |

两个读法上的坑：

- **`tiny` 系列指标在 4.2 恒为 0**。`PooledByteBufAllocatorMetric.tinyCacheSize()`、`PoolArenaMetric.numTinySubpages()` / `numTinyAllocations()` 都还在接口里，但实现直接返回 0——4.1 的 tiny 规格已经并入 small，看到 0 不是"没启用"，而是"这个概念没有了"。
- **`AdaptiveByteBufAllocator` 只实现 `ByteBufAllocatorMetric`**，能给的只有 `usedHeapMemory()` / `usedDirectMemory()`。默认配置下想看清"池里到底切了多少 chunk"，要么切回 `pooled` 复现，要么靠 `-Dio.netty.allocator.type` 临时对比。

huge 与普通分配要分开看：`numActiveHugeAllocations` 高说明有大于 chunkSize 的请求在反复创建（默认 4 MiB 以上，adaptive 下 1 MiB 以上），这类内存不受池约束，会直接体现在 RSS 上。

## Tuning

按"先定分配器、再定尺寸、最后调缓存"的顺序改，避免互相抵消：

| 目标 | 动作 | 代价 |
| :--- | :--- | :--- |
| 延迟可预测、碎片可控 | `-Dio.netty.allocator.type=pooled` | 结构性内存固定为 `arena × 3 × chunk` 量级 |
| 让业务线程池也吃到线程缓存 | `-Dio.netty.allocator.useCacheForAllThreads=true` | 每线程最多 39 × 256 个 small 槽位常驻 |
| 减少线程缓存常驻 | 调小 `smallCacheSize`，或调小 `cacheTrimInterval` | 命中率下降、arena 锁竞争上升 |
| 让 64–128 KiB 也进线程缓存 | 调大 `maxCachedBufferCapacity` | 每线程多几个 normal 缓存，收益通常小于 small |
| 降低 chunk 级浪费 | 保持默认 4 MiB；确实要调就同时评估 `maxOrder` 与碎片 | chunk 越大，单块碎片上限越高 |
| 关掉对象池化排查泄漏 | `-Dio.netty.recycler.maxCapacityPerThread=0` | 对象分配压力转给 GC |
| 小堆机器省内存 | 让 `IS_LOW_MEM` 生效（堆 ≤ 512 MiB 自动，或 `-Dio.netty.allocator.lowMemory=true`） | magazine 上限降为 1、线程本地组关闭 |
| 读缓冲别太激进 | 调小 `AdaptiveRecvByteBufAllocator` 的 `maximum` | 大包场景会多轮 read |

三条"别做"的建议：

- **不要为省内存去调大 `pageSize`**。page 是 subpage 的切分单位，page 变大意味着 subpage 的槽位粒度变粗，反而放大内部碎片。
- **不要同时启用两套分配器**。手工 `new PooledByteBufAllocator()` 再塞给 `Bootstrap`，会和 `DEFAULT` 各自持有一套 arena 与缓存，直接内存用量翻倍，指标也分裂成两份。
- **不要用 `cacheTrimIntervalMillis` 当"内存高了就清"的开关**。它只在有 `EventExecutor` 的线程上调度，且清的是该线程自己的缓存，对全局池内存影响有限。

## Common Pitfalls

1. **以为 4.2 默认还是 pooled。** 默认是 `adaptive`，`PooledByteBufAllocator.DEFAULT` 只是"pooled 分支的单例"。看到指标结构对不上、1 MiB 以上请求不进池，先确认分配器类型。
2. **把 "chunk 4 MiB" 当成可随意调的独立参数。** 它等于 `pageSize << maxOrder`，`maxOrder` 合法区间 0–14，且乘积不得超过 1 GiB；配非法值会自动回落到 8192 / 9。
3. **以为普通线程也有线程缓存。** 默认 `useCacheForAllThreads=false`，非 `FastThreadLocalThread`、非 EventLoop 线程拿到的是 `size=0` 的 `PoolThreadCache`——会绑 arena，但没有本地缓存。
4. **以为 small 缓存只有一个。** 是每档一个，默认 39 个 × 256 槽；"内存随线程数线性上涨"多半是这里。
5. **把 subpage 分配想成"搜空闲页"。** 它挂在对应规格的环链上直接取位图槽位；只有"新建 subpage"才会向 chunk 要 run。反过来，`numAvail == maxNumElems` 也不一定立即销毁（池里只剩自己时保留）。
6. **混淆两种"复用"。** `cachedNioBuffers`、`MemoryRegionCache` 复用对象/包装，`Recycler` 复用对象壳子，字节本身只在 chunk/run/subpage 这一层被复用。
7. **把 `Recycler` 当线程安全队列用。** 非 owner 线程只能 `relaxedOffer`；默认的线程本地池下，非清理型线程根本不池化（直接 `newObject(NOOP_HANDLE)`）；重复回收会抛 `IllegalStateException`，把"回收两次"的 bug 暴露成运行时异常而不是内存损坏。
8. **把 `AdaptiveRecvByteBufAllocator` 当内存分配器。** 它只预测容量；`DEFAULT_INITIAL=2048`、`maximum=65536` 调的是"每次 read 申请多大"，不是池的尺寸。
9. **只盯着 `usedDirectMemory` 判断泄漏。** direct 的 OOM 常常没有堆栈，配合 `-Dio.netty.leakDetection.level=paranoid` 与 [ByteBuf 的引用计数](/docs/CS/Framework/Netty/ByteBuf.md?id=reference-counting) 一起看，才能分清"没释放"与"池本身占着"。

## Links

- [Netty](/docs/CS/Framework/Netty/Netty.md)
- [ByteBuf](/docs/CS/Framework/Netty/ByteBuf.md)
- [Transport](/docs/CS/Framework/Netty/Transport.md)
- [EventLoop](/docs/CS/Framework/Netty/EventLoop.md)
- [FastThreadLocal](/docs/CS/Framework/Netty/FastThreadLocal.md)
- [MpscLinkedQueue](/docs/CS/Framework/Netty/MpscLinkedQueue.md)
- [Framework 索引](/docs/CS/Framework/README.md)

## References

1. [PooledByteBufAllocator (Netty 4.2 API)](https://netty.io/4.2/api/io/netty/buffer/PooledByteBufAllocator.html)
2. [AdaptiveByteBufAllocator (Netty 4.2 API)](https://netty.io/4.2/api/io/netty/buffer/AdaptiveByteBufAllocator.html)
3. [Recycler (Netty 4.2 API)](https://netty.io/4.2/api/io/netty/util/Recycler.html)
4. [jemalloc: A Scalable Concurrent malloc(3) Implementation](https://jemalloc.net/jemalloc.pdf)
5. [Netty 4.2.0 release notes](https://netty.io/news/2025/04/30/4-2-0.html)
