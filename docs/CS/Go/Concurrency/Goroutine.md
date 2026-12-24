## Introduction

Goroutine是Golang支持高并发的重要保障。Golang可以创建成千上万个Goroutine来处理任务，将这些Goroutine分配、负载、调度到处理器上采用的是G-M-P模型
Goroutine = Golang + Coroutine。Goroutine是golang实现的协程，是用户级线程。Goroutine具有以下特点：

- 相比线程，其启动的代价很小，以很小栈空间启动（2Kb左右）
- 能够动态地伸缩栈的大小，最大可以支持到Gb级别
- 工作在用户态，切换成很小
- 与线程关系是n:m，即可以在n个系统线程上多工调度m个Goroutine

## GMP

> 调度器的整体策略、调度循环、工作窃取与抢占机制详见 [GMP 调度](/docs/CS/Go/Runtime/GMM.md)；本节聚焦 g / m / p 三者结构与状态，以及 goroutine 视角的创建与生命周期。

在GMP模型中，

- G代表的是Go语言中的协程（Goroutine），
- M代表的是执行运算单元, Go会将其与操作系统的线程绑定
- P代表的是Go逻辑处理器（Processor），Go语言为了方便协程调度与缓存，抽象出了逻辑处理器。


在Go中，C语言的运行时库glibc没法再继续用了
Go 语言针对 GMP 模型 分别定义了对应的数据结构


<!-- tabs:start -->


##### **g**

g结构体用于代表一个goroutine，该结构体保存了goroutine的所有信息，包括栈，gobuf结构体和其它的一些状态信息

```go
 
type g struct {
	stack       stack  
	sched     gobuf
	...
		
}
```



##### **m**

m结构体用来代表工作线程，它保存了m自身使用的栈信息，当前正在运行的goroutine以及与m绑定的p等信息

调度程序被封装成协程 g0

```go
type m struct {
   g0      *g     // goroutine with scheduling stack
   mstartfn        func()
   curg            *g       // current running goroutine
   p               puintptr // attached p for executing go code (nil if not executing go code)
   nextp           puintptr
   id              int64
   ...
}
```



##### **p**

p结构体用于保存工作线程执行go代码时所必需的资源，比如goroutine的运行队列，内存分配用到的缓存等等。

```go
type p struct {
	id          int32
	status      uint32 // one of pidle/prunning/...
	m           muintptr   // back-link to associated m (nil if idle)

	// Queue of runnable goroutines. Accessed without lock.
	runqhead uint32
	runqtail uint32
	runq     [256]guintptr
  ...
}
```

<!-- tabs:end -->


- G 的数量： 理论上没有数量上限限制的。查看当前G的数量可以使用runtime. NumGoroutine()
- M 的数量: go 语言本身的限制：go 程序启动时，会设置 M 的最大数量，默认 10000. 但是内核很难支持这么多的线程数，所以这个限制可以忽略。 runtime/debug 中的 SetMaxThreads 函数，设置 M 的最大数量 一个 M 阻塞了，会创建新的 M。M 与 P 的数量没有绝对关系，一个 M 阻塞，P 就会去创建或者切换另一个 M，所以，即使 P 的默认数量是 1，也有可能会创建很多个 M 出来。
- P 的数量：默认情况下P的数量等于CPU逻辑核的数量 可以使用runtime.GOMAXPROCS来修改 每个P都有一个本地goroutine队列

> 一般来讲，程序运行时就将GOMAXPROCS大小设置为CPU核数，可让Go程序充分利用CPU。 在某些IO密集型的应用里，这个值可能并不意味着性能最好 
> 理论上当某个Goroutine进入系统调用时，会有一个新的M被启用或创建，继续占满CPU。 但由于Go调度器检测到M被阻塞是有一定延迟的，
> 也即旧的M被阻塞和新的M得到运行之间是有一定间隔的，所以在IO密集型应用中不妨把GOMAXPROCS设置的大一些，或许会有好的效果。

最早的Go(1.0以下)运行时模型是GM模型

1. 用一个全局的mutex保护着一个全局的runq（就绪队列），所有goroutine的创建、结束，以及 调度等操作都要先获得锁，造成对锁的争用异常严重
2. G的每次执行都会被分发到随机的M上，造成在不同M之间频繁切换，破坏了程序的局部性， 主要原因也是因为只有一个全局的runq。例如在一个chan上互相唤醒的两个goroutine就会面临这种 问题。还有一点就是新创建的G会被创建它的M放入全局runq中，但是会被另一个M调度执行，也会造成不必要的开销
3. 每个M都会关联一个内存分配缓存mcache，造成了大量的内存开销，进一步使数据的局部性变差。实际上只有执行Go代码的M才真地需要mcache，那些阻塞在系统调用中的M根本不需要， 而实际执行Go代码的M可能仅占M总数的1%。
4. 在存在系统调用的情况下，工作线程经常被阻塞和解除阻塞，从而增加了很多开销

在任一时刻，一个P可能在其本地包含多个G，同时，一个P在任一时刻只能绑定一个M。
图14-9中没有涵盖的信息是：一个G并不是固定绑定同一个P的，有很多情况（例如P在运行时被销毁）会导致一个P中的G转移到其他的P中。
同样的，一个P只能对应一个M，但是具体对应的是哪一个M也是不固定的。一个M可能在某些时候转移到其他的P中执行



实际上一共有三种 g：

1. 执行用户代码的 g； 使用 go 关键字启动的 goroutine，也是我们接触最多的一类 g
2. 执行调度器代码的 g，也即是 g0； g0 在底层和其他 g 是一样的数据结构，但是性质上有很大的区别，首先 g0 的栈大小是固定的，
3. 比如在 Linux 或者其他 Unix-like 的系统上一般是固定 8MB，不能动态伸缩，而普通的 g 初始栈大小是 2KB，可按需扩展 
4. 每个线程被创建出来之时都需要操作系统为之分配一个初始固定的线程栈，就是前面说的 8MB 大小的栈，g0 栈就代表了这个线程栈，因此每一个 m 都需要绑定一个 g0 来执行调度器代码，然后跳转到执行用户代码的地方。
5. 执行 runtime.main 初始化工作的 main goroutine；

启动一个新的 goroutine 是通过 go 关键字来完成的，而 go compiler 会在编译期间利用 cmd/compile/internal/gc.state.stmt 和 cmd/compile/internal/gc.state.call 
这两个函数将 go 关键字翻译成 runtime.newproc 函数调用，而 runtime.newproc 接收了函数指针和其大小之后，会获取 goroutine 和调用处的程序计数器，接着再调用 runtime.newproc1





## State Machine

每个 goroutine 在 `runtime.g` 结构里用 `atomicstatus` 字段记录当前状态，运行时借此判断能否调度、是否需要唤醒。Go 核心状态如下：

| 状态 | 含义 |
| --- | --- |
| `_Gidle` | 刚分配、尚未初始化（仅在 g 从 gfree 取出后短暂存在） |
| `_Grunnable` | 处于运行队列中，等待被某个 P 调度执行 |
| `_Grunning` | 正在某个 M 上运行用户代码 |
| `_Gsyscall` | 正在执行系统调用，M 此时被该 G 独占 |
| `_Gwaiting` | 因 channel / 锁 / GC / 网络等阻塞，等待被唤醒；唤醒后转回 `_Grunnable` |
| `_Gdead` | 已退出或尚未启用，挂在 P 的 `gfree` 链表上等待复用 |
| `_Gcopystack` | 栈正在被移动（连续栈的 copystack 期间） |
| `_Gscan*` | 前缀标志位（如 `_Gscanrunnable`），与上面按位或，表示 GC 正在扫描该 G 的栈，期间不能被调度 |

典型生命周期转换：

- 创建：`_Gidle` → `_Grunnable`（进入 P 本地 runq，可被窃取）
- 调度：`_Grunnable` → `_Grunning`（execute 绑定 M/P 后运行）
- 阻塞（channel / 锁 / 网络）：`_Grunning` → `_Gwaiting`（gopark，解绑 M）
- 唤醒：`_Gwaiting` → `_Grunnable`（被对端 goready 后重新入队）
- 系统调用：`_Grunning` → `_Gsyscall`（handoff 把 P 让给其他 M）；返回后 → `_Grunnable`
- 退出：`_Grunning` → `_Gdead`（goexit0 回收，见[生命周期与退出](#生命周期与退出)）

`_Gscan` 位是 GC 安全点的关键：GC 必须先把 G 置为 `_Gscanrunnable` 才能扫描其栈上的指针，扫描完成再恢复。

## Stack Model (Contiguous Stack)

goroutine 能以 2KB 的初始栈支持百万级并发，靠的是**连续栈（contiguous stack）**机制——栈随需要动态增长、也在空闲时收缩，而不像 OS 线程那样固定 8MB。

**历史：从分段栈到连续栈。** Go 1.3 之前使用分段栈（stack segments），栈不够时在堆上分配新段并链式串联；但若函数恰好在栈边界频繁调用，会反复分配/回收段造成"热分裂（hot split）"性能抖动。Go 1.3 起改为连续栈：每次增长直接分配一块更大的**整块**栈，把旧栈内容整体搬过去。

**增长流程：**

- 每个 `g` 用 `stack.lo` / `stack.hi` 记录栈边界，`stackguard0` 作为溢出哨兵（位于栈顶附近）。
- 函数 prologue 会检查 SP 是否越过 `stackguard0`，若剩余空间不足，编译器插入的桩会跳到 `morestack`（汇编），由运行时接管。
- 运行时 `newstack` 调用 `copystack`：分配一块**两倍于当前**的新栈，用 `memmove` 把旧栈内容整体复制到新栈，并**修正所有指向旧栈的指针**（栈上本地变量指针、goroutine 内部指针如 `g.sched` 等），随后更新 `g.stack` 与 `stackguard0`，再回到原执行点继续。
- 栈上限：64 位平台 1GB（`maxstacksize`），32 位 250MB。

**收缩流程：** `shrinkstack` 在 GC 扫描 goroutine 栈、或 goroutine 退出时被调用；若实际用量远低于已分配大小，就把栈缩回接近最小（2KB），把多余内存归还 mcache / heap，避免长生命周期 goroutine 长期占用大栈。

> 连续栈的"复制 + 改指针"是 Go 能做到极小初始栈的根本原因，也是 goroutine 切换比线程轻量的来源之一。源码落点：`runtime/stack.go`（`copystack` / `newstack` / `shrinkstack`）、`runtime/asm_amd64.s`（`morestack`）。

## Creation: newproc and newproc1

`go f(a, b)` 并非直接调用函数，而是被编译器翻译为对 `runtime.newproc` 的调用，再由它转交 `runtime.newproc1` 完成 goroutine 的实体创建。

- 编译器在 `cmd/compile` 的语句处理阶段，把 `go` 语句改写成 `newproc(fn, &args)`，并把调用者的 PC/SP 一并传入，使新 goroutine 拥有独立的执行起点。
- `newproc1` 先从当前 P 的 `gfree` 链表尝试**复用**一个空闲的 `g`（避免每次分配），没有可用 `g` 才通过 `malg` 分配新 `g` 并初始化其 2KB 栈。
- **参数按值拷贝**：`go` 语句的实参会从调用者栈直接复制到新 `g` 的栈上——因为 Go 的传参是值语义，新 goroutine 必须持有自己的副本，否则调用者栈复用后会读到错误数据。
- 初始化 `g.sched`（gobuf）：把返回地址设为 `goexit`（函数体跑完后落回 goexit 做回收），PC 指向目标函数 `f`，SP 指向新栈。状态从 `_Gidle` 转为 `_Grunnable`，加入当前 P 的本地 runq（也可能进全局队列），随后便可被调度或被其他 P 工作窃取。
- `go` 语句本身是**非阻塞**的：调用后立即返回，函数 `f` 何时真正运行完全由调度器决定，不保证先后顺序。

> 调度器侧如何取 G（本地队列 → 全局队列 → netpoll → 工作窃取）详见 [GMP 调度](/docs/CS/Go/Runtime/GMM.md)；创建后的回收见[生命周期与退出](#生命周期与退出)。

## start

首先来看Go程序的启动过程

程序入口函数在 `runtime/rt0_linux_amd64.s` 文件 最终会执行 `CALL runtime·mstart(SB)` 指令 调度 main goroutine 执行 runtime.main 函数

```cpp

#include "textflag.h"

TEXT _rt0_amd64_linux(SB),NOSPLIT,$-8
	JMP	_rt0_amd64(SB)
```

go/src/runtime/asm_amd64.s

_rt0_amd64 is common startup code for most amd64 systems when using internal linking.
This is the entry point for the program from the kernel for an ordinary -buildmode=exe program. 
The stack holds the number of arguments and the C-style argv.

```cpp
TEXT _rt0_amd64(SB),NOSPLIT,$-8
	MOVQ	0(SP), DI	// argc
	LEAQ	8(SP), SI	// argv
	JMP	runtime·rt0_go(SB)
```


M0 是启动程序后的编号为 0 的主线程，这个 M 对应的实例会在全局变量 runtime.m0 中，不需要在 heap 上分配，M0 负责执行初始化操作和启动第一个 G， 在之后 M0 就和其他的 M 一样了
上面生命周期流程说明：

runtime 创建最初的线程 m0 和 goroutine g0，并把两者进行关联（g0.m = m0)
调度器初始化：设置M最大数量，P个数，栈和内存出事，以及创建 GOMAXPROCS个P
示例代码中的 main 函数是 main.main，runtime 中也有 1 个 main 函数 ——runtime.main，代码经过编译后，runtime.main 会调用 main.main，程序启动时会为 runtime.main 创建 goroutine，称它为 main goroutine 吧，然后把 main goroutine 加入到 P 的本地队列。
启动 m0，m0 已经绑定了 P，会从 P 的本地队列获取 G，获取到 main goroutine。
G 拥有栈，M 根据 G 中的栈信息和调度信息设置运行环境
M 运行 G
G 退出，再次回到 M 获取可运行的 G，这样重复下去，直到 main.main 退出，runtime.main 执行 Defer 和 Panic 处理，或调用 runtime.exit 退出程序。



比较重要的操作

- 创建第一个协程 g0
- 调度器初始化
- 创建一个新的协程用于执行 runtime.main 函数 等待调度器调度
- 启动 M 用于调度

```cpp
TEXT runtime·rt0_go(SB),NOSPLIT|NOFRAME|TOPFRAME,$0
	// copy arguments forward on an even stack
	MOVQ	DI, AX		// argc
	MOVQ	SI, BX		// argv
	SUBQ	$(5*8), SP		// 3args 2auto
	ANDQ	$~15, SP
	MOVQ	AX, 24(SP)
	MOVQ	BX, 32(SP)

	// create istack out of the given (operating system) stack.
	// _cgo_init may update stackguard.
	MOVQ	$runtime·g0(SB), DI
	LEAQ	(-64*1024)(SP), BX
	MOVQ	BX, g_stackguard0(DI)
	MOVQ	BX, g_stackguard1(DI)
	MOVQ	BX, (g_stack+stack_lo)(DI)
	MOVQ	SP, (g_stack+stack_hi)(DI)

	// find out information about the processor we're on
	MOVL	$0, AX
	CPUID
	CMPL	AX, $0
	JE	nocpuinfo

	CMPL	BX, $0x756E6547  // "Genu"
	JNE	notintel
	CMPL	DX, $0x49656E69  // "ineI"
	JNE	notintel
	CMPL	CX, $0x6C65746E  // "ntel"
	JNE	notintel
	MOVB	$1, runtime·isIntel(SB)



    LEAQ	runtime·m0+m_tls(SB), DI
	CALL	runtime·settls(SB)

	// store through it, to make sure it works
	get_tls(BX)
	MOVQ	$0x123, g(BX)
	MOVQ	runtime·m0+m_tls(SB), AX
	CMPQ	AX, $0x123
	JEQ 2(PC)
	CALL	runtime·abort(SB)
ok:
	// set the per-goroutine and per-mach "registers"
	get_tls(BX)
	LEAQ	runtime·g0(SB), CX
	MOVQ	CX, g(BX)
	LEAQ	runtime·m0(SB), AX

	// save m->g0 = g0
	MOVQ	CX, m_g0(AX)
	// save m0 to g0->m
	MOVQ	AX, g_m(CX)

	CLD				// convention is D is always left cleared

	// Check GOAMD64 requirements
	// We need to do this after setting up TLS, so that
	// we can report an error if there is a failure. See issue 49586.

    // ...

    
	CALL	runtime·check(SB)

	MOVL	24(SP), AX		// copy argc
	MOVL	AX, 0(SP)
	MOVQ	32(SP), AX		// copy argv
	MOVQ	AX, 8(SP)
	CALL	runtime·args(SB)
	CALL	runtime·osinit(SB)
	CALL	runtime·schedinit(SB)

	// create a new goroutine to start program
	MOVQ	$runtime·mainPC(SB), AX		// entry
	PUSHQ	AX
	CALL	runtime·newproc(SB)
	POPQ	AX

	// start this M
	CALL	runtime·mstart(SB)

	CALL	runtime·abort(SB)	// mstart should never return
	RET
    
    // mainPC is a function value for runtime.main, to be passed to newproc.
    // The reference to runtime.main is made via ABIInternal, since the
    // actual function (not the ABI0 wrapper) is needed by newproc.
    DATA	runtime·mainPC+0(SB)/8,$runtime·main<ABIInternal>(SB)
    GLOBL	runtime·mainPC(SB),RODATA,$8

```



### runtime#main

main goroutine

```go
func main() {
	mp := getg().m

	// Racectx of m0->g0 is used only as the parent of the main goroutine.
	// It must not be used for anything else.
	mp.g0.racectx = 0

	// Max stack size is 1 GB on 64-bit, 250 MB on 32-bit.
	// Using decimal instead of binary GB and MB because
	// they look nicer in the stack overflow failure message.
	if goarch.PtrSize == 8 {
		maxstacksize = 1000000000
	} else {
		maxstacksize = 250000000
	}

	// An upper limit for max stack size. Used to avoid random crashes
	// after calling SetMaxStack and trying to allocate a stack that is too big,
	// since stackalloc works with 32-bit sizes.
	maxstackceiling = 2 * maxstacksize

	// Allow newproc to start new Ms.
	mainStarted = true

	if haveSysmon {
		systemstack(func() {
			newm(sysmon, nil, -1)
		})
	}

	// Lock the main goroutine onto this, the main OS thread,
	// during initialization. Most programs won't care, but a few
	// do require certain calls to be made by the main thread.
	// Those can arrange for main.main to run in the main thread
	// by calling runtime.LockOSThread during initialization
	// to preserve the lock.
	lockOSThread()

	if mp != &m0 {
		throw("runtime.main not on m0")
	}

	// Record when the world started.
	// Must be before doInit for tracing init.
	runtimeInitTime = nanotime()
	if runtimeInitTime == 0 {
		throw("nanotime returning zero")
	}

	if debug.inittrace != 0 {
		inittrace.id = getg().goid
		inittrace.active = true
	}

	doInit(runtime_inittasks) // Must be before defer.

	// Defer unlock so that runtime.Goexit during init does the unlock too.
	needUnlock := true
	defer func() {
		if needUnlock {
			unlockOSThread()
		}
	}()

	gcenable()

	main_init_done = make(chan bool)
	if iscgo {
		if _cgo_pthread_key_created == nil {
			throw("_cgo_pthread_key_created missing")
		}

		if _cgo_thread_start == nil {
			throw("_cgo_thread_start missing")
		}
		if GOOS != "windows" {
			if _cgo_setenv == nil {
				throw("_cgo_setenv missing")
			}
			if _cgo_unsetenv == nil {
				throw("_cgo_unsetenv missing")
			}
		}
		if _cgo_notify_runtime_init_done == nil {
			throw("_cgo_notify_runtime_init_done missing")
		}

		// Set the x_crosscall2_ptr C function pointer variable point to crosscall2.
		if set_crosscall2 == nil {
			throw("set_crosscall2 missing")
		}
		set_crosscall2()

		// Start the template thread in case we enter Go from
		// a C-created thread and need to create a new thread.
		startTemplateThread()
		cgocall(_cgo_notify_runtime_init_done, nil)
	}

	// Run the initializing tasks. Depending on build mode this
	// list can arrive a few different ways, but it will always
	// contain the init tasks computed by the linker for all the
	// packages in the program (excluding those added at runtime
	// by package plugin). Run through the modules in dependency
	// order (the order they are initialized by the dynamic
	// loader, i.e. they are added to the moduledata linked list).
	for m := &firstmoduledata; m != nil; m = m.next {
		doInit(m.inittasks)
	}

	// Disable init tracing after main init done to avoid overhead
	// of collecting statistics in malloc and newproc
	inittrace.active = false

	close(main_init_done)

	needUnlock = false
	unlockOSThread()

	if isarchive || islibrary {
		// A program compiled with -buildmode=c-archive or c-shared
		// has a main, but it is not executed.
		if GOARCH == "wasm" {
			// On Wasm, pause makes it return to the host.
			// Unlike cgo callbacks where Ms are created on demand,
			// on Wasm we have only one M. So we keep this M (and this
			// G) for callbacks.
			// Using the caller's SP unwinds this frame and backs to
			// goexit. The -16 is: 8 for goexit's (fake) return PC,
			// and pause's epilogue pops 8.
			pause(sys.GetCallerSP() - 16) // should not return
			panic("unreachable")
		}
		return
	}
	fn := main_main // make an indirect call, as the linker doesn't know the address of the main package when laying down the runtime
	fn()
	if raceenabled {
		runExitHooks(0) // run hooks now, since racefini does not return
		racefini()
	}

	// Make racy client program work: if panicking on
	// another goroutine at the same time as main returns,
	// let the other goroutine finish printing the panic trace.
	// Once it does, it will exit. See issues 3934 and 20018.
	if runningPanicDefers.Load() != 0 {
		// Running deferred functions should not take long.
		for c := 0; c < 1000; c++ {
			if runningPanicDefers.Load() == 0 {
				break
			}
			Gosched()
		}
	}
	if panicking.Load() != 0 {
		gopark(nil, nil, waitReasonPanicWait, traceBlockForever, 1)
	}
	runExitHooks(0)

	exit(0)
	for {
		var x *int32
		*x = 0
	}
}
```






上下文切换只是PC SP DX的修改 创建最初的m0 创建最初的g0

schedt结构体用来保存调度器的状态信息和goroutine的全局运行队列












运行Go程序时 通过一个Go的runtime函数完成初始化工作(包括schedule和GC) 最开始会创建m0和g0 为main生成一个goroutine由m0执行



m0全局变量 与m0绑定的g0也是全局变量






每个线程都有一个特殊goroutine g0用于调度

```go
type m struct {
   g0      *g     // goroutine with scheduling stack
   mstartfn        func()
   curg            *g       // current running goroutine
   p               puintptr // attached p for executing go code (nil if not executing go code)
   nextp           puintptr
   id              int64
   ...
}
```

协程g0运行在操作系统线程栈上，其作用主要是执行协程调度的一系列运行时代码，而一般的协程无差别地用于执行用户代码。很显然，执行用户代码的任何协程都不适合进行全局调度

在用户协程退出或者被抢占时，意味着需要重新执行协程调度，这时需要从用户协程g切换到协程g0，协程g与协程g0的对应关系如图15-2所示。要注意的是，每个线程的内部都在完成这样的切换与调度循环

协程经历g→g0→g的过程，完成了一次调度循环。
和线程类似，协程切换的过程叫作协程的上下文切换。当某一个协程g执行上下文切换时需要保存当前协程的执行现场，才能够在后续切换回g协程时正常执行。
协程的执行现场存储在g.gobuf结构体中，g.gobuf结构体主要保存CPU中几个重要的寄存器值，分别是rsp、rip、rbp。
rsp寄存器始终指向函数调用栈栈顶，rip寄存器指向程序要执行的下一条指令的地址，rbp存储了函数栈帧的起始位置

 ```go
 
type g struct {
	stack       stack  
	sched     gobuf
	...
		
}
 ```

调度循环指从调度协程g0开始，找到接下来将要运行的协程g、再从协程g切换到协程g0开始新一轮调度的过程。它和上下文切换类似，但是上下文切换关注的是具体切换的状态，而调度循环关注的是调度的流程。
图15-4所示为调度循环的整个流程。从协程g0调度到协程g，经历了从schedule函数到execute函数再到gogo函数的过程。
其中，schedule函数处理具体的调度策略，选择下一个要执行的协程；execute函数执行一些具体的状态转移、协程g与结构体m之间的绑定等操作；gogo函数是与操作系统有关的函数，用于完成栈的切换及CPU寄存器的恢复。

执行完毕后，切换到协程g执行。当协程g主动让渡、被抢占或退出后，又会切换到协程g0进入第二轮调度。在从协程g切换回协程g0时，mcall函数用于保存当前协程的执行现场，并切换到协程g0继续执行，mcall函数仍



work steal

goroutine创建时优先加入本地队列 可被其它P/M窃取

## main

> 主 goroutine 的创建与 `runtime.main` 的完整启动流程（含 `rt0_go` 启动汇编与 `runtime.main` 源码）已在上方 [`## start`](#start) 章节列出，本节只补充 main goroutine 启动之后、运行时如何按需创建新的 OS 线程 M。

runtime.newm 会创建一个存储待执行函数和处理器的新结构体 runtime.m。运行时执行系统监控不需要处理器，系统监控的 Goroutine 会直接在创建的线程上运行

```go
func newm(fn func(), pp *p, id int64) {
    // allocm adds a new M to allm, but they do not start until created by
    // the OS in newm1 or the template thread.
    //
    // doAllThreadsSyscall requires that every M in allm will eventually
    // start and be signal-able, even with a STW.
    //
    // Disable preemption here until we start the thread to ensure that
    // newm is not preempted between allocm and starting the new thread,
    // ensuring that anything added to allm is guaranteed to eventually
    // start.
    acquirem()

    mp := allocm(pp, fn, id)
    mp.nextp.set(pp)
    mp.sigmask = initSigmask
    if gp := getg(); gp != nil && gp.m != nil && (gp.m.lockedExt != 0 || gp.m.incgo) && GOOS != "plan9" {
        // We're on a locked M or a thread that may have been
        // started by C. The kernel state of this thread may
        // be strange (the user may have locked it for that
        // purpose). We don't want to clone that into another
        // thread. Instead, ask a known-good thread to create
        // the thread for us.
        //
        // This is disabled on Plan 9. See golang.org/issue/22227.
        //
        // TODO: This may be unnecessary on Windows, which
        // doesn't model thread creation off fork.
        lock(&newmHandoff.lock)
        if newmHandoff.haveTemplateThread == 0 {
            throw("on a locked thread with no template thread")
        }
        mp.schedlink = newmHandoff.newm
        newmHandoff.newm.set(mp)
        if newmHandoff.waiting {
            newmHandoff.waiting = false
            notewakeup(&newmHandoff.wake)
        }
        unlock(&newmHandoff.lock)
        // The M has not started yet, but the template thread does not
        // participate in STW, so it will always process queued Ms and
        // it is safe to releasem.
        releasem(getg().m)
        return
    }
    newm1(mp)
    releasem(getg().m)
}
```

new

```go
func newm1(mp *m) {
    if iscgo {
        var ts cgothreadstart
        if _cgo_thread_start == nil {
            throw("_cgo_thread_start missing")
        }
        ts.g.set(mp.g0)
        ts.tls = (*uint64)(unsafe.Pointer(&mp.tls[0]))
        ts.fn = unsafe.Pointer(abi.FuncPCABI0(mstart))
        if msanenabled {
            msanwrite(unsafe.Pointer(&ts), unsafe.Sizeof(ts))
        }
        if asanenabled {
            asanwrite(unsafe.Pointer(&ts), unsafe.Sizeof(ts))
        }
        execLock.rlock() // Prevent process clone.
        asmcgocall(_cgo_thread_start, unsafe.Pointer(&ts))
        execLock.runlock()
        return
    }
    execLock.rlock() // Prevent process clone.
    newosproc(mp)
    execLock.runlock()
}
```
runtime.newm1 会调用特定平台的 runtime.newsproc 通过系统调用 clone 创建一个新的线程并在新的线程中执行 runtime.mstart：

```go
//go:nowritebarrierrec
func newosproc(mp *m) {
    stk := unsafe.Pointer(mp.g0.stack.hi)
    if false {
        print("newosproc stk=", stk, " m=", mp, " g=", mp.g0, " id=", mp.id, " ostk=", &mp, "\n")
    }

    // Initialize an attribute object.
    var attr pthreadattr
    var err int32
    err = pthread_attr_init(&attr)
    if err != 0 {
        writeErrStr(failthreadcreate)
        exit(1)
    }

    // Find out OS stack size for our own stack guard.
    var stacksize uintptr
    if pthread_attr_getstacksize(&attr, &stacksize) != 0 {
        writeErrStr(failthreadcreate)
        exit(1)
    }
    mp.g0.stack.hi = stacksize // for mstart

    // Tell the pthread library we won't join with this thread.
    if pthread_attr_setdetachstate(&attr, _PTHREAD_CREATE_DETACHED) != 0 {
        writeErrStr(failthreadcreate)
        exit(1)
    }

    // Finally, create the thread. It starts at mstart_stub, which does some low-level
    // setup and then calls mstart.
    var oset sigset
    sigprocmask(_SIG_SETMASK, &sigset_all, &oset)
    err = retryOnEAGAIN(func() int32 {
        return pthread_create(&attr, abi.FuncPCABI0(mstart_stub), unsafe.Pointer(mp))
    })
    sigprocmask(_SIG_SETMASK, &oset, nil)
    if err != 0 {
        writeErrStr(failthreadcreate)
        exit(1)
    }
}
```

## Scheduling: Delegated to GMM

`schedule` 循环、`findRunnable`、工作窃取、syscall handoff 与抢占属于调度器核心机制，已统一收拢到 [GMM](/docs/CS/Go/Runtime/GMM.md)。本文只保留 goroutine 自身视角：g 的结构、状态机、连续栈、创建/启动/退出与泄漏。

## Lifecycle and Exit

一个 goroutine 从 `_Grunnable` 被调度运行，到彻底回收，经历明确的收尾路径：

- 函数体执行完毕（或显式调用 `runtime.Goexit`）时，控制权落到 `goexit`（汇编）：它把栈切回 g0 的系统栈，并把返回地址重置为 `goexit1`，确保收尾始终在调度栈上进行。
- `goexit1` 通过 `mcall(goexit0)` 切换到 g0 并调用 `goexit0`：把 `g` 的状态置为 `_Gdead`，解绑 `g.m` 与 `g.p`，调用 `gfput` 把 `g` 归还到当前 P 的 `gfree` 链表（供后续 `newproc1` 复用，避免反复分配/释放），最后调用 `schedule()` 继续调度下一个 goroutine。

**主动退出**：`runtime.Goexit()` 会立即终止当前 goroutine，但会先执行已注册的 `defer`；它不会被任何机制"恢复"，类似于 goroutine 级别的 `os.Exit`（不过仍跑 defer）。

**不能从外部强制结束**：Go 刻意不提供"kill 某个 goroutine"的 API。一个 goroutine 只能靠自己 `return`、或通过对 channel / `context` 信号**协作式**退出。这既是避免数据竞争的设计前提，也是 goroutine 泄漏（见下）频发的根源——如果没人发退出信号，它就会永远阻塞。

## goroutine Leak

goroutine 泄漏指：本应退出回收的 goroutine，因某种原因永远阻塞在 `_Gwaiting`、无法回到 `_Gdead`，随着时间累积持续占用内存与调度资源。

**常见成因：**

- **channel 永久阻塞**：向无人接收的 channel 发送、或从永远不会有发送者的 channel 接收；或 `close` 后接收方的 `for range` 循环没被正确终止。
- **`select` 无 `default`**：当所有 `case` 都未就绪且缺少 `ctx.Done()` / `default` 分支时，`select` 会永久阻塞。
- **锁未释放 / 死锁**：goroutine 等待一把永远拿不到的 mutex（如持有锁的 goroutine 先阻塞在别处）。
- **`time.After` 在循环里滥用**：每次迭代都 `time.After(d)`，定时器在触发前不会被 GC，短时间高频循环会堆积大量待触发 timer 与其关联的 goroutine 引用。
- **`context` 未 cancel**：派生的 goroutine 永久 `select { case <-ctx.Done(): }`，而上游忘记调用 `cancel()`。

**诊断：**

- `runtime.NumGoroutine()` 观察数量是否只增不减；
- `net/http/pprof` 暴露 `/debug/pprof/goroutine`，用 `go tool pprof` 查看阻塞栈；
- `runtime/trace` 能可视化每个 goroutine 的创建 / 阻塞 / 退出时间线。

**预防：**

- 用 `context.Context` 传递取消信号，所有长生命周期 goroutine 的 `select` 都监听 `ctx.Done()`；
- 用 `errgroup.Group` 统一派发、等待与取消；
- 用 `done` channel 广播退出；
- `select` 必带 `default` 或 `ctx.Done()` 分支；
- 循环里用 `time.NewTimer` + `Stop()` 替代 `time.After`。

## Links

- [Concurrency](/docs/CS/Go/Concurrency/Concurrency.md)
- [语言运行时与内核任务](/docs/CS/OS/Linux/proc/runtime.md) — M 与内核调度的关系、futex/netpoller 对照

## References
1. [Golang 程序启动流程分析](https://blog.tianfeiyu.com/2021/07/01/golang_bootstrap/#more)
2. [Understanding Real-World Concurrency Bugs in Go](https://songlh.github.io/paper/go-study.pdf)
