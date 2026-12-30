## Introduction

版本基线 **v7.2.7**。

内核只认识 [task_struct](/docs/CS/OS/Linux/proc/process.md?id=task-struct) 表示的任务，它并不知道 Java 的 Thread 或 Go 的 goroutine。这些语言级并发实体都是**运行时概念**，最终以某种方式落到 `clone` 出来的内核任务上。按语言实体与内核任务的比例分三种模型：

- **1:1**：每个语言线程对应一个内核任务（Java 平台线程、C/C++ pthread）；
- **N:1**：所有用户线程复用一个内核任务（早期绿色线程，已淘汰）；
- **M:N**：M 个用户协程复用 N 个内核任务（Go goroutine、Java 虚拟线程、Kotlin 协程等）。

理解运行时的关键不是背模型，而是盯住四条缝：**创建**（`clone` 带什么 flags）、**阻塞**（何时进内核、走 futex 还是 epoll）、**调度**（内核 EEVDF 与用户态调度器怎么分工）、**抢占**（用户态跑飞的协程怎么被停住）。这四条缝决定了栈大小、切换成本、可观测性和故障模式。

<div style="text-align: center;">

![用户态运行时与内核任务：1:1 与 M:N 的分界](../img/linux-runtime.svg)

</div>

<p style="text-align: center;">图 1. 用户态运行时与内核任务：1:1 与 M:N 的分界：左列是 clone 与线程组，中列是 futex/epoll 这两座桥，右列是内核层与用户层各自的调度和抢占；底部对比代价与观测手段。</p>

## Model Overview

| 语言实体 | 模型 | 运行载体 | 内核视角 |
| :-- | :-- | :-- | :-- |
| Java 平台线程 | 1:1 | pthread | 每个 Thread 一个 task |
| Java 虚拟线程 | M:N | carrier 线程（ForkJoinPool） | 数百万虚拟线程对少量 task |
| Go goroutine | M:N | M（内核线程）+ P（逻辑处理器） | 内核只调度 M，看不见 G |

为什么内核不直接提供"协程"：内核调度的对象是 `task_struct`，每次切换涉及特权级切换、地址空间/CR3（同进程线程共享 mm，可省去部分）、调度器与缓存/TLB 污染，μs 级别；而协程切换只需保存/恢复寄存器与栈指针、不换页表、不进内核，百 ns 级。两者差两个数量级，百万级并发只能靠用户态调度，把内核任务压缩到与 CPU 核数同阶。

## Thread Creation: clone Rather Than fork

用户态线程通过 glibc 的 `pthread_create` 创建，底层是 `clone3` 系统调用，但 flags 与 [fork](/docs/CS/OS/Linux/proc/process.md?id=fork) 完全不同——不复制而是**共享**：

```c
CLONE_VM | CLONE_FS | CLONE_FILES | CLONE_SIGHAND | CLONE_THREAD
| CLONE_SYSVSEM | CLONE_SETTLS | CLONE_PARENT_SETTID | CLONE_CHILD_CLEARTID
```

逐项含义（也是排查线程行为的地图）：

| flag | 共享什么 | 后果 |
| :-- | :-- | :-- |
| `CLONE_VM` | 整个地址空间（`mm_struct`） | 线程间指针直接可用；一个线程 `execve` 会影响全进程 |
| `CLONE_FS` | `fs_struct`（cwd、root、umask） | 线程 `chdir`/`umask` 进程级生效 |
| `CLONE_FILES` | 打开文件表（fd 数组） | 一个线程关 fd，其他线程跟着失效 |
| `CLONE_SIGHAND` | 信号处理函数表 | 只能配合 VM 用；`sigaction` 影响整个线程组 |
| `CLONE_THREAD` | 同属一个线程组（tgid） | `getpid()` 返回 tgid；退出只杀自己；组内信号投递规则变化 |
| `CLONE_SYSVSEM` | SysV 信号量 undo 列表 | semop 调整跨线程共享 |
| `CLONE_SETTLS` | 由内核设置 TLS 基址（x86 `%fs`、arm64 `tpidr_el0`） | 每线程一份 `errno`、TLS、线程控制块 |
| `CLONE_PARENT_SETTID` / `CHILD_CLEARTID` | 写 tid、退出时清零 futex 字 | 父线程用 futex 等待子线程退出，实现 `pthread_join` |

共享 `mm`/`fs`/`files`/`sighand` 意味着同一进程的线程共用地址空间与打开文件表。这也是 [task_struct](/docs/CS/OS/Linux/proc/process.md?id=pid) 中 `tgid` 与 `pid` 之分的来源：同一线程组内所有任务 `getpid()` 返回同一个 tgid，而 `gettid()` 才是内核里各自的 pid（`/proc/<tgid>/task/<tid>`）。

- **Java**：JVM 通过 `os::create_thread` → `pthread_create` 创建，`JavaThread`/`OSThread` 在内核任务之上包装；JVM 自身的 VMThread、GC 线程等也是同样的内核任务，见 [JVM Thread](/docs/CS/Java/JDK/JVM/Thread.md)。JVM 启动时会固定部分信号的用途（安全点轮询/异常翻译），并对线程栈做 guard page 与黄色保护区（`-Xss` 决定栈大小）。
- **Go**：`runtime.newosproc` 用内嵌汇编直接发起 raw clone（绕过 glibc 信号掩码、栈初始化等习惯），由此得到 M；**GOMAXPROCS 限制的是 P（逻辑处理器）的数量而非 M**——阻塞在 syscall 里的 M 会让 M 的数量远超 P，runtime 通过 `sysmon` 监控发现阻塞过久时新建 M 或借出 P（handoff）。

## Scheduling: On Top of the Kernel Scheduler

- **Java 平台线程**：调度完全交给内核。`Thread.setPriority(1~10)` 经 JVM `os::set_priority` 映射为 nice 值，最终作用于 [EEVDF 的权重](/docs/CS/OS/Linux/proc/fair.md?id=vruntime-and-weight)——与 nice 一样只影响分时比例，不影响绝对优先级。
- **Go**：内核只见 M 并按普通任务调度；G 的调度在用户态由 runtime 完成（[GMP 模型](/docs/CS/Go/Concurrency/Goroutine.md?id=gmp)）：`findRunnable` 选 G ≈ 内核的 `pick_next_task`，`gogo`/`gopark` ≈ 上下文切换。每个 P 有本地 runq（约 256 个 G）、还有全局 runq 与 netpoll 队列，`findRunnable` 的顺序大致是本地队列 → 全局队列 → netpoll → work stealing（每 61 次调度偷一次），保证热 G 留缓存、冷 G 能均衡。1.14+ 的异步抢占用 `SIGURG` 打断运行中的 G，思想上是内核 [TIF_NEED_RESCHED 两阶段抢占](/docs/CS/OS/Linux/proc/sche.md?id=preemption)的应用层翻版。
- **Java 虚拟线程**：carrier 线程由 ForkJoinPool（FIFO 模式）管理；虚拟线程阻塞时 **unmount**（把栈帧从 carrier 栈复制到堆上的 chunkList，再换下一个虚拟线程 mount 上来），carrier 立刻跑别的虚拟线程，全程不进内核，见 [Virtual Thread](/docs/CS/Java/JDK/Concurrency/VirtualThread.md)。只有"不可挂起"的阻塞（如 synchronized 块内阻塞、JNI 临界区、本地文件 IO 未改写时）会 pin 住 carrier，调度器通过并行度补充才不会被卡死。

## Blocking and Wakeup: futex Is the Bridge

[futex](/docs/CS/OS/Linux/Lock/futex.md)（[理论](/docs/CS/OS/process.md?id=futexs)）的设计是"无竞争时纯用户态原子操作，竞争时才陷入内核挂到[等待队列](/docs/CS/OS/Linux/proc/thundering_herd.md?id=wait)"，两个运行时都重度依赖它：

- **Java**：`LockSupport.park` → [Parker](/docs/CS/Java/JDK/Concurrency/Parker.md)（`pthread_mutex`/`pthread_cond`，glibc 内部即 futex 实现）；`synchronized` 的 ObjectMonitor 与 [AQS](/docs/CS/Java/JDK/Concurrency/AQS.md) 队列同样落到 park。
- **Go**：runtime 自带的 semaphore 直接调用 `futex_wait`/`futex_wake`（`sync.Mutex` 慢路径）；而 channel 阻塞走 `gopark`，纯用户态挂起、**不进内核**——这是 Go 与 Java 阻塞语义的本质区别（Go 里的"阻塞"多数只是把 G 从 runq 摘下，M 继续跑别的 G）。只有 syscall/文件 IO/网络等待等内核状态才会让 M 睡眠。

## IO: epoll and netpoller

线程/协程阻塞在 IO 上时的归宿：

- **Java**：BIO 会把整个平台线程（一个内核任务）挂起；NIO 的 [Selector](/docs/CS/Java/JDK/IO/NIO.md) 封装 [epoll](/docs/CS/OS/Linux/IO/epoll.md)，少量线程管理海量连接；虚拟线程的 socket IO 经 `NioSocketImpl` 改写为可挂起路径，读阻塞时 unmount 而非占死 carrier。
- **Go**：netpoller 把 fd 注册进 epoll（Linux 上），G 阻塞读时 `gopark` 挂起并登记到 pollDesc，fd 就绪后由 epoll 事件回调 `goready` 唤醒——"阻塞式 API"的表象下是同样的 epoll 事件循环。文件 IO（普通磁盘文件不可 poll）则会走阻塞 syscall 并占用 M，由 `sysmon` 把 P 交易给其他 M 兜底。

## Signals

- **Go**：runtime 为每个 M 通过 `sigaltstack` 安装专用信号栈；`SIGURG` 用于异步抢占（向目标线程发信号，使其进入调度器）。
- **JVM**：为 `SIGSEGV` 等安装 handler，把硬件异常翻译成 `NullPointerException`（隐式空检查）并支持栈溢出保护；内部用 `SIGUSR1/2`（如 `SIGQUIT` 打线程栈）做线程间通信；`-Xrs` 可关闭大部分信号处理（容器里接管信号处理时用）。
- 应用自己装信号处理要小心：进程级信号（`SIGTERM`）由线程组共享 disposition，处理函数应只做 async-signal-safe 操作，或用 `signalfd`/自管道交给线程消费。

## Stack and Switching Cost

| | Java 平台线程 | Java 虚拟线程 | Go goroutine |
| :-- | :-- | :-- | :-- |
| 栈 | `mmap` 固定大小（`-Xss`，默认约 1MB） | 堆上按需增长 | 2KB 起，`morestack`/`lessstack` 复制扩缩 |
| 切换 | 内核上下文切换（两次特权级切换 + 调度器 + 缓存污染，μs 级） | 用户态 mount/unmount（复制栈帧，百 ns 级） | 用户态 `gogo` 换寄存器与栈指针，无特权级切换（百 ns 级） |
| 创建成本 | 内核 clone + 用户栈映射（~10μs+） | 堆上对象，极小 | 堆上结构体，极小 |
| 调度者 | 内核 EEVDF | JVM ForkJoinPool carrier | Go runtime（P/runq） |

协程的高并发能力正是来自"用户态切换 + 小栈"：百万级 goroutine 的内存与切换开销，用 1:1 线程模型不可想象。代价是**看不到内核视角的负载**：内核只看到 N 个 M 在跑，N 个 M 可能各自对应几十万协程，CPU、栈、阻塞信息都要从运行时自己的接口拿。

## Observation

- 内核侧：`ps -T -p PID`、`top -H`、`/proc/PID/task/`（每个 tid 一个目录，见 [procfs](/docs/CS/OS/Linux/fs/proc.md)）——JVM 或 Go 程序的"线程"都如实出现在这里；线程名可从 `/proc/PID/task/TID/comm` 读到（JVM 会设线程名，Go M 通常是 `go` 或二进制名）。
- Java：`jstack` / `jcmd Thread.print`（虚拟线程也会列出，挂在 carrier 上）；`jcmd Thread.dump_to_file` 可导出数百万虚拟线程；`-Xlog:safepoint` 看安全点停顿。
- Go：`pprof` 的 goroutine profile 与 `GOTRACEBACK`，运行时指标 `GOMAXPROCS`、`GOGC`、`runtime/metrics` 中的 goroutine 数、`/debug/pprof/goroutine?debug=2`；`GODEBUG=schedtrace=1000` 打印调度器状态。见 [pprof](/docs/CS/Go/Engineering/pprof.md)。

## Troubleshooting Quick Reference

| 症状 | 可能根因 | 排查方向 |
| :-- | :-- | :-- |
| Go 进程线程数远超 GOMAXPROCS | 大量 M 阻塞在 syscall/cgo，runtime 新建 M | 看 `ps -T` 的 M 状态与 STW/阻塞剖析，异步化阻塞调用或限制 cgo |
| Go CPU 高但 goroutine 数很少 | 长时间计算不 park，抢占靠协作点 | 看 `GODEBUG=schedtrace` 与 trace，确认是否有长时间 cgo/汇编循环 |
| Java 虚拟线程吞吐上不去 | pinning：synchronized/JNI/未适配的阻塞调用占住 carrier | `jcmd Thread.dump_to_file` 查 carrier 占用，替换为 `ReentrantLock` 或适配 IO |
| 平台线程 OOM/上下文切换高 | 线程数上万、每线程 1MB 栈 | 降线程池规模，改用虚拟线程/协程；检查 `-Xss` 与线程局部缓存 |
| `sigaction` 改了信号但 JVM 行为异常 | JVM 内部占用 SIGUSR/SIGSEGV/SIGQUIT | 用 `-Xrs` 或避免与运行时抢信号；看 `jcmd` 与 hs_err |
| 线程 `chdir`/`umask`/关 fd 影响全进程 | `CLONE_FS`/`CLONE_FILES` 共享 | 这是 POSIX 线程语义，按进程级资源对待 |

## Links

- [Processes 知识地图](/docs/CS/OS/Linux/proc/README.md)
- [process](/docs/CS/OS/Linux/proc/process.md)
- [sche](/docs/CS/OS/Linux/proc/sche.md)
- [pthread](/docs/CS/OS/Linux/proc/pthread.md)
- [Goroutine（GMP）](/docs/CS/Go/Concurrency/Goroutine.md)
- [Java Thread](/docs/CS/Java/JDK/Concurrency/Thread.md)
- [Virtual Thread](/docs/CS/Java/JDK/Concurrency/VirtualThread.md)
- [futex](/docs/CS/OS/Linux/Lock/futex.md)
- [epoll](/docs/CS/OS/Linux/IO/epoll.md)

## References

1. [Linux Kernel Documentation — futex(2)](https://docs.kernel.org/man-pages/man2/futex.2.html)
2. [clone(2) — CLONE_THREAD 等标志](https://man7.org/linux/man-pages/man2/clone.2.html)
3. [OpenJDK — Virtual Threads](https://openjdk.org/jeps/444/)
4. [Go runtime — goroutine 调度](https://go.dev/ref/spec)
5. [Go runtime source: proc.go / runtime2.go](https://github.com/golang/go/tree/master/src/runtime)
6. [Linux Kernel — EEVDF 调度器](https://docs.kernel.org/scheduler/sched-eevdf.html)