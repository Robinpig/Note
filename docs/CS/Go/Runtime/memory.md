## Introduction

Go 运行时自己实现了一套带缓存的分配器（最初参考 tcmalloc，之后持续演进）：向操作系统按 arena/page 批量申请内存，应用侧通过 **mcache（每 P）→ mcentral（按 size class 全局）→ mheap → pageAlloc → OS** 的层级拿对象，常规路径无锁。理解这套层级，才能解释 `HeapAlloc`/`HeapSys`/`RSS` 的差异、为什么小对象多会放大内存、为什么大 map/切片会直接走 mheap，以及 1.27 的 size-specialized malloc 改了什么。

本文以 go1.27.5 的 `runtime/malloc.go`、`mheap.go`、`mcache.go`、`mcentral.go`、`mpagealloc.go`、`mbitmap.go`、`internal/runtime/gc/*` 为基线。

## Mental Model

`runtime/malloc.go` 开头的总注释描述了分配器的数据结构和分配层级（节选）：

```go
// Small allocation sizes (up to and including 32 kB) are
// rounded to one of about 70 size classes, each of which
// has its own free set of objects of exactly that size.
// Any free page of memory can be split into a set of objects
// of one size class, which are then managed using a free bitmap.
//
// The allocator's data structures are:
//
//	fixalloc: a free-list allocator for fixed-size off-heap objects,
//		used to manage storage used by the allocator.
//	mheap: the malloc heap, managed at page (8192-byte) granularity.
//	mspan: a run of in-use pages managed by the mheap.
//	mcentral: collects all spans of a given size class.
//	mcache: a per-P cache of mspans with free space.
//	mstats: allocation statistics.
//
// Allocating a small object proceeds up a hierarchy of caches:
//	1. Round the size up to one of the small size classes ...
//	2. If the mspan has no free slots, obtain a new mspan from the mcentral ...
//	3. If the mcentral's mspan list is empty, obtain a run of pages from the mheap ...
//	4. If the mheap is empty or has no page runs large enough, allocate a new group of pages from the OS ...
```

对应到对象路径：

| 对象类别 | 大小 | 分配路径 | 关键点 |
| :--- | :--- | :--- | :--- |
| tiny 对象（无指针） | `< 16 B` | 当前 P 的 mcache 中 `tiny` 块切分 | 多个小对象合并进同一 16B 块，只有全部不可达才整体回收；最大浪费约 2 倍 |
| 小对象 | `≤ 32 KiB` | mcache → mcentral → mheap | 按 size class 取整，span 内用位图管理空闲槽位 |
| 大对象 | `> 32 KiB` | 直接从 mheap 按页分配 | 不经过 mcache/mcentral；每个大对象独占若干连续页，可跨 arena |
| 栈 | 2KB–16KB 缓存 | mcache 的 `stackcache` 或 mheap 手动管理 span | 与 GC 堆分开统计，属于 `os-stacks` |

基本单位：`pageSize = 8192`（8 KiB）；`heapArenaBytes` 在 64 位为 64 MiB、32 位为 4 MiB；`pagesPerArena = heapArenaBytes / pageSize`。

## Size Classes and Allocation Rounding

`internal/runtime/gc/sizeclasses.go` 固定了全部小对象 size class：

```go
const (
	NumSizeClasses     = 68
	SmallSizeDiv       = 8
	SmallSizeMax       = 1024
	LargeSizeDiv       = 128
	MaxSmallSize       = 32768
	PageShift          = 13
	TinySize           = 16
	TinySizeClass      = 2
)
```

- 共 68 个 class（含 class 0 的空闲标记），大小从 8B 到 32768B；1024B 以下按 8B 粒度插值，1024B 以上按 128B 步长取不浪费超过约 12.5% 的档位。
- 每类对应 `SizeClassToNPages` 个页的 span，例如 8B–128B 大多 1 页，32768B 用 4 页；span 的大小由编译器生成的 `SizeClassToSize`/`SizeClassToNPages` 表直接查得。
- **分配大小取整**：申请 20B 会落到 24B class；申请 33B 落到 48B class。大量略超边界的对象会造成内部碎片，预分配/批量合并时按 class 边界估算更准。
- **malloc header（8 字节）**：指针对象若 `userSize > MinSizeForMallocHeader`（64 位为 64B，32 位为 32B），`heapBitsInSpan` 返回 false，类型指针不再放在 span 尾部的 heap bits 里，而是在对象前加 8 字节 malloc header 记录 `_type` 指针；`msize.go` 在计算 class 时先加 `MallocHeaderSize`，分配后再跳过 header 返回用户地址。这是近年小对象元数据布局的重要变化：**小对象不再总是"同一个 span 内所有对象类型一致"**，而是通过 header 支持更灵活的分配与更省的元数据。

## Tiny Allocator

`mallocgcTiny` 的注释说明了设计取舍：

```go
// Tiny allocator combines several tiny allocation requests
// into a single memory block. The resulting memory block
// is freed when all subobjects are unreachable. The subobjects
// must be noscan (don't have pointers), this ensures that
// the amount of potentially wasted memory is bounded.
//
// Size of the memory block used for combining (maxTinySize) is tunable.
// Current setting is 16 bytes, which relates to 2x worst case memory
// wastage (when all but one subobjects are unreachable). ...
```

- tiny 只服务**无指针**、大小小于 16B 的对象；指针对象必须能单独扫描，不能合并。
- 当前 P 的 `mcache` 保存 `tiny` 指针与 `tinyoffset`；新对象若能在剩余空间内对齐放下，直接切一块，不经过 span 位图；否则新分配一个 16B 块。
- 1.27 的 size-specialized malloc 在启用时走 `mallocgcTinySC2`，与普通路径共享同一 tiny 块语义；`race` 开启时禁用 tiny，保证越界能被 race 检测到。
- 不要把需要单独释放/设置 finalizer/加 malloc header 的对象塞进 tiny；运行时在 `size >= maxTinySize` 或 `needzero` 等条件时绕开 tiny。

## mcache, mcentral, mheap, and Spans

### mcache（每 P）

`runtime/mcache.go` 的 `mcache` 不参与 GC 扫描（在非 GC 内存分配），核心字段：

```go
type mcache struct {
	_ sys.NotInHeap
	nextSample  int64
	memProfRate int
	scanAlloc   uintptr
	tiny       uintptr
	tinyoffset uintptr
	tinyAllocs uintptr
	alloc [numSpanClasses]*mspan
	reusableNoscan [numSpanClasses]gclinkptr
	stackcache [_NumStackOrders]stackfreelist
	flushGen atomic.Uint32
}
```

- `alloc[spanClass]` 指向该 P 当前用于分配的 span；`nextFreeFast` 从 `allocCache` 位图找空闲槽，无需加锁。
- 每次 GC 开始时，`mcache` 的 span 会被 flush 回 `mcentral`（通过 `flushGen` 与 `sweepgen` 比较触发），保证清扫与标记看到一致状态。
- `reusableNoscan` 与 1.27 的回收优化相关（`GOEXPERIMENT=runtimefreegc`），默认实验性；普通代码不应依赖。

### mcentral（按 size class 全局）

`mcentral` 按 `spanClass` 管理两类 span 集合：`partial`（有空闲对象）与 `full`（已满）；每类又按 `sweepgen` 分成已清扫/未清扫两个 `spanSet`，在每轮 GC 后交换角色：

- 分配方 mcache 用完额度时，从 `mcentral` 拿一个有空闲槽的 span；拿不到就向 `mheap` 申请新页。
- `sweepgen` 每轮 GC 增加 2，span 的 `sweepgen` 决定它"需要清扫/正在清扫/已清扫/缓存前旧代"四种状态；这把并发清扫的同步问题变成了代数比较。
- `mcentral` 的锁是 per size class 的，`mheap.central` 用 cache line padding 隔开，降低伪共享。

### mheap 与 pageAlloc

`mheap` 是全局堆：`pages pageAlloc` 管理空闲/已分配页，`allspans` 记录所有 span，`central[numSpanClasses]` 管理小对象 span 集合，`arenas` 是地址空间到 `*heapArena` 的两级映射。`mheap_.lock` 必须在系统栈上获取（避免持锁时栈增长自死锁）。

`heapArena` 保存每个 arena 的元数据：

```go
type heapArena struct {
	_ sys.NotInHeap
	spans [pagesPerArena]*mspan
	pageInUse [pagesPerArena / 8]uint8
	pageMarks [pagesPerArena / 8]uint8
	pageSpecials [pagesPerArena / 8]uint8
	pageUseSpanInlineMarkBits [pagesPerArena / 8]uint8
	checkmarks *checkmarksMap
	zeroedBase uintptr
}
```

- `spans`：页号 → `*mspan`；在位图/清扫时可快速由地址反查 span。
- `pageInUse`/`pageMarks`/`pageSpecials`：按页记录"span 已分配""有标记对象""有 finalizer/弱引用等 special"，清扫与 reclaimer 用它们跳过整块空 span。
- `pageUseSpanInlineMarkBits`：1.26+ Green Tea 的 span 内联标记位使用情况（仅单页 span 可内联）。
- `zeroedBase`：利用地址优先 first-fit 的分配顺序，只对"首次使用、未写过"的页跳过清零。

`pageAlloc`（`runtime/mpagealloc.go`）管理整个地址空间的页：位图按 chunk 分片，chunk 用 radix tree 的 summary 组织，每个 summary 记录区域内"起始连续空闲页数、末尾连续空闲页数、最大连续空闲页数"；分配采用地址有序 first-fit。这样大对象能快速找到足够长的连续页，不必遍历空闲链表；到 OS 的申请按 arena 批量映射，减少 syscall。

## mspan and Bitmaps

`mspan` 是一段连续页，字段体现小对象分配器的核心：

```go
type mspan struct {
	_    sys.NotInHeap
	next *mspan
	prev *mspan
	list *mSpanList
	startAddr uintptr
	npages    uintptr
	manualFreeList gclinkptr
	freeindex uint16
	nelems uint16
	freeIndexForScan uint16
	allocCache uint64
	allocBits  *gcBits
	gcmarkBits *gcBits
	pinnerBits *gcBits
	sweepgen              uint32
	divMul                uint32
	allocCount            uint16
	spanclass             spanClass
	state                 mSpanStateBox
	needzero              uint8
	...
}
```

- `freeindex`：下一次扫描空闲槽的起点；`allocBits` 是分配位图，1 表示已占用；`allocCache` 是 `allocBits` 的反码移位缓存，用 `ctz` 直接找下一个空闲槽。
- `gcmarkBits`：GC 标记位图。每个 GC 周期在 `allocBits`/`gcmarkBits` 之间轮换：标记时写 `gcmarkBits`，清扫时把 `gcmarkBits` 变成新的 `allocBits`，旧 `allocBits` 清空留给下一轮作为 `gcmarkBits`。`pinnerBits` 记录被 `runtime.Pinner` 固定、禁止释放/移动的对象。
- `freeIndexForScan`：供 GC 扫描使用的 `freeindex` 副本，确保 GC 只看见"对象与 heap bits 都已初始化"的已分配对象，避免与刚 malloc 的对象竞态。
- `state`：`mSpanInUse`/`mSpanManual`/`mSpanDead` 原子状态；GC 期间 span 不能从 in-use 转 free，保证并发标记查到地址时不会遇到正在释放的 span。
- `needzero`：span 是否需要在分配每个对象时清零；复用已清零内存可跳过清零，未初始化页必须先清零。

## Go 1.27: Size-Specialized Malloc and Free GC

1.27 默认启用 `SizeSpecializedMalloc`（`internal/buildcfg` 基线 `SizeSpecializedMalloc: true`），在 `runtime/malloc.go` 中改变分配入口：

```go
const sizeSpecializedMallocEnabled = goexperiment.SizeSpecializedMalloc && GOOS != "plan9" && !asanenabled && !raceenabled && !msanenabled && !valgrindenabled

func mallocgc(size uintptr, typ *_type, needzero bool) unsafe.Pointer {
	if size == 0 {
		return unsafe.Pointer(&zerobase)
	}
	if sizeSpecializedMallocEnabled && size < uintptr(len(mallocNoScanTable)) {
		if typ == nil || !typ.Pointers() {
			if size >= maxTinySize {
				return mallocNoScanTable[size](size, typ, needzero)
			}
			return mallocgcTinySC2(size, typ, needzero)
		} else {
			if !needzero {
				throw("objects with pointers must be zeroed")
			}
			return mallocScanTable[size](size, typ, needzero)
		}
	}
	...
```

- `mallocNoScanTable`/`mallocScanTable` 长度 81（覆盖 `< 80 B` 常用的 0–79 字节），按**精确大小**直接分派到生成的专用函数（`malloc_tables_generated.go`），省掉 class 查表与分支；80B 及以上仍走 `mallocgcSmallNoscan`/`mallocgcSmallScan*`/`mallocgcLarge`。
- 0 大小分配统一返回 `&zerobase`；tiny 小于 16B 且无指针的对象走 `mallocgcTinySC2`，仍共享 P 的 16B tiny 块。
- 禁用条件：plan9、ASan/MSan/Valgrind、race（race 下 tiny 与位图路径需要检测越界）都会回退到通用路径；所以"生产开了、race 测试没开"时分配路径并不完全一致，基准测试要标注构建条件。
- 配套的 `RuntimeFreegc` 实验让部分已释放对象留在缓存中复用（`reusableNoscan`），目前实验状态，不建议通过 `GOEXPERIMENT` 在生产依赖。

## Allocation Flow in Detail

以一次 `make([]byte, 40)`（无指针、落在 48B class、需要清零）为例：

1. 编译器把 `make` 转为 `runtime.makeslice` → `mallocgc(size, typ, needzero=true)`；若发生逃逸，对象在堆上；否则栈上分配，不进入此路径。
2. `mallocgc` 检查 `size == 0`；`gcBlackenEnabled != 0` 时先做 `deductAssistCredit(size)`，在 GC 标记期替 GC 还债。
3. 1.27 下 `size < 81` 走 `mallocScanTable`/`mallocNoScanTable` 中对应 40 的函数；内部 `acquirem` 禁止抢占、从 `getMCache` 取当前 P 的 `mcache`。
4. 查 `mcache.alloc[spanClass]`：`nextFreeFast` 用 `allocCache` 找到空闲槽；槽不够则 `c.nextFree(spc)` 从 `mcentral` 取新 span（必要时先清扫、从 `mheap` 申请页）。
5. 若 `needzero && span.needzero`，`memclrNoHeapPointers` 清零 48B；设置 heap bits（或 header），执行 `publicationBarrier`。
6. 若正处于 GC 标记期，调用 `gcmarknewobject` 把对象标黑；否则更新 `span.freeIndexForScan`。
7. 更新 `memstats`/采样（`nextSample` 触发 mem profile），释放 `m`，必要时触发 GC（`gcTriggerHeap`）。

大对象（>32 KiB）走 `mallocgcLarge`：直接 `mheap.alloc` 若干连续页，span 的 `spanclass=0`、`elemsize=npages*pageSize`，对象地址前同样可带 malloc header；因为页数大，可能跨越 arena 边界，`pageAlloc` 保证连续。大对象释放时整个 span 直接还给 heap/清扫，不与小对象共享 span。

## Stacks and Off-heap Allocations

- **goroutine 栈**：初始 2KB（`FixedStack` 在 linux/amd64 等平台为 2048），按 2KB/4KB/8KB/16KB 缓存到 `mcache.stackcache`（每 P 最多缓存 32KB），更大栈直接从 mheap 分配 `mSpanManual` span；栈按需 `copystack` 扩容/缩容（复制到更大的新栈并修正指针），因此 Go 栈地址会变。
- **`fixalloc`**：管理 runtime 自身的固定大小对象（`mspan`、`mcache`、`special*`、`arenaHint` 等），从 off-heap 内存按 chunk 切分，不参与 GC。
- **`persistentalloc`**：启动期分配的永久内存，进入 `other_sys` 统计，不会归还。
- **`runtime.Pinner`**（1.21）：把 Go 对象固定在当前地址，避免 GC 释放/移动（对 cgo 传递 Go 指针有意义），`Unpin` 必须与 `Pin` 配对，未 `Unpin` 的 pinner 在 goroutine 退出时自动解除。

## Metrics: Reading the Heap Correctly

| 指标 | 含义 | 排障用途 |
| :--- | :--- | :--- |
| `HeapAlloc` / `/memory/classes/heap/objects:bytes` | 当前存活对象占用的字节 | 看真实存活集与泄漏；GC 后仍上涨要查引用链/缓存 |
| `HeapInuse` | 已分配 span 的页字节（含 span 内碎片与空闲槽） | 与 `HeapAlloc` 差值反映内部碎片与 mcache 缓存 |
| `HeapReleased` | 已归还 OS 的字节 | 与 `HeapSys` 对比看 scavenger 效果 |
| `HeapSys` | 从 OS 获取的堆地址空间 | 包含未归还的空闲页；不等于 RSS |
| `StackInuse`/`StackSys` | goroutine 栈占用 | goroutine 泄漏时同步上涨 |
| `MSpanInuse`/`MSpanSys` | mspan 结构本身 | span 数量极多（大量碎片/小对象）时上升 |
| `MCacheInuse`/`MCacheSys` | mcache 结构 | 每个 P 一份，P 很多时固定开销 |
| `OtherSys` | 运行时其他 off-heap 分配（fixalloc、arena 元数据等） | 排查"堆不大但 RSS 高" |
| `HeapObjects` | 存活对象个数 | 对象数多、单个小：查 tiny/小对象分配热点 |
| `GCSys` | GC 元数据（mark bits、workbuf、根位图等） | GC 期间上涨、结束后回落 |

`runtime.MemStats` 是一次性快照且会触发 STW 取数（`ReadMemStats`），高频采集应使用 `runtime/metrics`（无 STW，读取原子累计值）。`GODEBUG=allocfreetrace=1`、`memprofilerate`、`gcshrinkstackoff` 等仅用于临时排障。

## Failure Modes and Common Misreads

- **小对象碎片**：大量对象大小略超 size class 档位（如 1025B 落到 1152B）导致 `HeapInuse` 远高于 `HeapAlloc`；用 pprof 的 `alloc_space` 找热点并调整数据结构/预分配。
- **map/slice 扩容瞬时峰值**：`append` 扩容或 map grow 会同时存在新旧两份底层存储，触发 GC 时存活集短暂翻倍；预分配容量或分片可避免。
- **大对象直接进 mheap**：单次分配 64MB 的切片会让 `HeapSys` 突增且该 span 清零成本高；能流式处理就不要整包读入（`io.LimitReader` + 分块）。
- **`sync.Pool` 不是缓存**：Pool 中的对象随时可能被 GC 清掉；不要用它缓存数据库连接、大 buffer 无上限堆积或需要确定性生命周期的对象；需要上限用带容量的 channel/池。
- **goroutine 栈膨胀**：深递归或大局部数组触发 `morestack`/`copystack`，栈占用进 `StackInuse`；栈地址变化会让保存的栈指针失效（cgo 规则见 [CGO](/docs/CS/Go/Toolchain/CGO.md)）。
- **只看 HeapAlloc 判断 OOM**：cgo 的 malloc、线程栈、内存映射文件、内核页缓存都不在 Go 堆统计里；容器 OOM 要结合 `memory.peak`/cgroup 计数与 `other`/`os-stacks` 分类看。
- **误以为 arena 是 64MB 连续大块**：arena 只是元数据/地址映射单位；实际申请按页/span 组织，大对象可跨 arena，地址空间不保证物理连续。

## Version Notes

| 版本 | 分配器相关变化 |
| :--- | :--- |
| Go 1.19 | `GOMEMLIMIT` 与 GC pacer 联动影响分配触发；`sync/atomic` 类型化 API 对齐规则 |
| Go 1.21 | `runtime.Pinner`；`min`/`max`/`clear` 内建；每 P 栈缓存保持 2KB–16KB |
| Go 1.22 | GC 元数据布局调整、size class 边界与对齐变化；循环变量新建减少逃逸误判 |
| Go 1.24 | `weak` 包与 `AddCleanup` 减少 finalizer 依赖；`sync.Map` 换 hash-trie 影响其分配特征 |
| Go 1.25 | `GreenTeaGC` 实验影响 span 标记位（`pageUseSpanInlineMarkBits`）；容器感知 `GOMAXPROCS` 改变 mcache 数量 |
| Go 1.26 | Green Tea GC 默认；堆基址随机化；cgo 调用开销降低 |
| Go 1.27 | `SizeSpecializedMalloc` 默认：`< 80B` 走精确大小分派表与小对象 tiny 专用路径；`RuntimeFreegc` 仍为实验；`<80B` 分配不再走通用 size class 查表 |

## Links

- [Go 语言总览](/docs/CS/Go/Go.md)
- [GC](/docs/CS/Go/Runtime/GC.md)
- [GMM](/docs/CS/Go/Runtime/GMM.md)
- [Pointer](/docs/CS/Go/Language/Pointer.md)
- [CGO](/docs/CS/Go/Toolchain/CGO.md)
- [Production](/docs/CS/Go/Engineering/Production.md)

## References

1. [Go 1.27.5 源码：runtime/malloc.go](https://github.com/golang/go/blob/go1.27.5/src/runtime/malloc.go)
2. [Go 1.27.5 源码：runtime/mheap.go](https://github.com/golang/go/blob/go1.27.5/src/runtime/mheap.go)
3. [Go 1.27.5 源码：runtime/mcache.go](https://github.com/golang/go/blob/go1.27.5/src/runtime/mcache.go)
4. [Go 1.27.5 源码：runtime/mcentral.go](https://github.com/golang/go/blob/go1.27.5/src/runtime/mcentral.go)
5. [Go 1.27.5 源码：runtime/mpagealloc.go](https://github.com/golang/go/blob/go1.27.5/src/runtime/mpagealloc.go)
6. [Go 1.27.5 源码：internal/runtime/gc/sizeclasses.go](https://github.com/golang/go/blob/go1.27.5/src/internal/runtime/gc/sizeclasses.go)
7. [Go 1.24 Release Notes](https://go.dev/doc/go1.24)
8. [Go 1.27 Release Notes](https://go.dev/doc/go1.27)