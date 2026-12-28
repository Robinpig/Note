## Introduction

[Project Loom](https://openjdk.org/projects/loom/) is to intended to explore, incubate and deliver Java VM features and APIs built on top of them for the purpose of supporting easy-to-use, high-throughput lightweight concurrency and new programming models on the Java platform.

It is **not a single feature** but a family of three pillars, each shipping on its own JDK timeline:

| 支柱 | 解决什么 | 关键 JEP | JDK 状态 |
| --- | --- | --- | --- |
| **Virtual Threads**（虚拟线程） | 百万级轻量线程，thread-per-task 风格重获可扩展性 | JEP 444 | **JDK 21 定稿（GA）** |
| **Structured Concurrency**（结构化并发） | 把并发子任务的生命周期绑定到代码块，消除「线程泄漏」与取消传播难题 | JEP 505 | **JDK 25 仍为第五次预览**（`--enable-preview`） |
| **Scoped Values**（作用域值） | 在大量虚拟线程下安全、廉价地传递上下文，取代 `ThreadLocal` | JEP 506 | **JDK 25 定稿（final）** |

本页是 Loom 的**枢纽**：只回答「三支柱各自是什么、JDK 25 上机制分别落在哪几层、去哪个页面读细节」。虚拟线程的实现不是一层 API，而是「调度器 → 续延 → 堆上栈块 → JVMTI 支撑」四层，每一层都有自己的源码级分册。

> [!NOTE]
> 基线：`jdk-25.0.5-ga`。虚拟线程的机制层事实（`Continuation`、`StackChunk`、`VirtualThread`、JVMTI 的 `jdk.internal.vm` 钩子）以该 tag 的 HotSpot 与 `java.base` 源码为准；源码引文只标文件名与函数名，不引行号。

## Mechanism Map

从 API 往下，虚拟线程一共四层。读的时候先看表里「这一层回答什么问题」，再点进对应分册：

| 层 | 这一层回答什么 | 核心对象 / 入口 | 分册 |
| --- | --- | --- | --- |
| API 与调度 | 一个虚拟线程如何被创建、排进 `ForkJoinPool`、mount 到载体线程、被 park/unpark、被中断与诊断 | `VirtualThread`（`VTHREAD_SCOPE`、`VThreadContinuation`、`park()`、`submitRunContinuation`） | [VirtualThread](/docs/CS/Java/JDK/Concurrency/VirtualThread.md) |
| 续延 | 一段执行如何停下并让出载体线程、之后如何接着跑；`synchronized` 阻塞时如何被**抢占式**卸下 | `jdk.internal.vm.Continuation`、`ContinuationEntry`、`gen_continuation_enter` / `gen_continuation_yield`、`freeze` / `thaw`、`try_preempt` | [Continuation](/docs/CS/Java/JDK/JVM/Continuation.md) |
| 堆上栈块 | 暂停的帧住在哪、怎么从 chunk 里逐帧读出、GC 如何扫描与移动它 | `jdk.internal.vm.StackChunk`、`InstanceStackChunkKlass`、`stackChunkOopDesc`、`StackChunkFrameStream`、`flags`（`GC_MODE` / `HAS_BITMAP` / `HAS_LOCKSTACK` / `PREEMPTED`） | [StackChunk](/docs/CS/Java/JDK/JVM/StackChunk.md) |
| 工具与观测 | 调试器、JFR、`StackWalker` 如何看见没在跑的虚拟线程的栈 | `JvmtiUnmountBeginMark`、`jvmti_mount_end` / `jvmti_yield_cleanup`、`Continuation.wrapWalk`、`jdk.VirtualThreadPinned` | [JVMTI](/docs/CS/Java/JDK/JVM/JVMTI.md) |

一条最常见的问题链，按表里的顺序读就是完整答案：「`Thread.sleep` 为什么只占 1KB 栈」→ 调度层 park → 续延层 `doYield` 冻结 → 栈块层 `StackChunk` 承载帧 → 观测层 `jdk.VirtualThreadPinned` 事件。帧与栈的基础抽象见 [frame](/docs/CS/Java/JDK/JVM/frame.md) 与 [Stack](/docs/CS/Java/JDK/JVM/Stack.md)。

## JDK Timeline

| 版本 | 关键变化 | 实践含义 |
| --- | --- | --- |
| JDK 19 / 20 | 虚拟线程预览（JEP 425 / 436） | 仅供实验 |
| **JDK 21 (LTS)** | 虚拟线程定稿（JEP 444） | 生产可用；但 `synchronized` 内阻塞会 **pinning** carrier（`-Djdk.tracePinnedThreads` 可打印 pin 栈） |
| JDK 23 | 虚拟线程 dump 改进（含锁归属信息） | 诊断死锁不再依赖堆转储 |
| **JDK 24** | `synchronized` 不再 pinning（JEP 491） | pinning 主因消除，官方建议**停止**用 `ReentrantLock` 替代 `synchronized` 作为 workaround；`StackChunk` 新增 `lockStackSize` 与 `FLAG_HAS_LOCKSTACK` / `FLAG_PREEMPTED`，`-Djdk.tracePinnedThreads` 删除 |
| **JDK 25 (LTS)** | 作用域值定稿（JEP 506）；结构化并发第五次预览（JEP 505） | 首个含 pinning 修复的 LTS，且 `ThreadLocal` 有了稳定替代 |

## Virtual Threads

Currently, the thread construct offered by the Java platform is the [Thread](/docs/CS/Java/JDK/Concurrency/Thread.md) class, which is implemented by a kernel thread; it relies on the OS for the implementation of both the continuation and the scheduler.

Project Loom introduces **fibers** (虚拟线程) as lightweight, efficient threads managed by the JVM, letting developers use the same simple abstraction with better performance and lower footprint. A fiber is made of two components — a **continuation** and a **scheduler**:

- **Continuation（续延）**：一段可挂起/恢复的执行序列，由 JVM 原生支持（不依赖 OS 线程栈）。它是 Loom 的次要目标——作为公共 API 也有价值。实现层分三块：`Continuation` 对象、载体线程栈上的 `ContinuationEntry`、堆上的 `StackChunk` 链；入口是两段手写汇编桩 `enterSpecial` / `doYield`，细节见 [Continuation](/docs/CS/Java/JDK/JVM/Continuation.md)。
- **Scheduler（调度器）**：默认是 `ForkJoinPool`（异步模式），把虚拟线程 mount 到少量平台线程（carrier）上；原 `ForkJoinPool` 本身就擅长调度频繁阻塞的任务。虚拟线程支持可插拔调度器（SPI 可简至 `Executor`）。

> **Never forget that virtual threads aren't faster threads.** Virtual threads don't magically execute more instructions per second than platform threads do. What virtual threads are really good for is **waiting**. Because they don't block an OS thread, potentially millions of virtual threads can wait patiently for I/O (filesystem, databases, web services). By maximizing utilization of external resources, virtual threads provide larger **scale**, not more speed — i.e. they improve **throughput** and code quality.

调度层里三个最常被问到的问题，答案直接落在分册的源码级章节里：

- **`VirtualThread.park()` 怎么让出载体线程**：`yieldContinuation()` 调 `Continuation.yield(VTHREAD_SCOPE)`；返回 `false`（被 pin 住）才退回 `parkOnCarrierThread(false, 0)`——所以 JDK 25 上「pinning」不会抛异常，只是退化成占着载体线程阻塞（[VirtualThread](/docs/CS/Java/JDK/Concurrency/VirtualThread.md)、[Continuation](/docs/CS/Java/JDK/JVM/Continuation.md)）。
- **`synchronized` 里阻塞时虚拟线程去哪了**：`ObjectMonitor::enter_with_contention_mark` / `wait` 先 `Continuation::try_preempt`，成功后虚拟线程挂进 monitor 等待队列、载体线程立刻被释放（JEP 491，见 Continuation 的 Preemption 节）。
- **一个虚拟线程的栈有多大**：不是一块固定栈，而是一条 `StackChunk` 链——冻结多少、长多少，每段由 `size` / `sp` / `bottom` 三个词数描述，末尾附带约 3.1% 的 GC 位图（[StackChunk](/docs/CS/Java/JDK/JVM/StackChunk.md)）。

## Structured Concurrency & Scoped Values

这两者是虚拟线程之上、面向「可维护并发」的 API 层：

- **Structured Concurrency**：用 `StructuredTaskScope` 把任务拆成若干 subtask，要求它们在代码块结束前全部完成（或出错取消）。核心是 `fork` + `join`，owner 线程负责生命周期。详见 [StructuredTaskScope](/docs/CS/Java/JDK/Concurrency/StructuredTaskScope.md)。
- **Scoped Values**：在作用域内一次性写入、供其内所有线程（含虚拟线程）只读读取，无哈希表查找、无继承开销，是 `ThreadLocal` 的轻量替代。详见 [ScopedValues](/docs/CS/Java/JDK/Concurrency/ScopedValues.md)。它与续延有一处直接耦合：`Continuation.run()` 在 mount 时 `JLA.setScopedValueCache(scopedValueCache)`，unmount 时按 `PRESERVE_SCOPED_VALUE_CACHE` 保存或清空，所以跨 yield 的 ScopedValue 绑定不需要逐帧传递。

## Demo

```java
public class ThreadDemo {
    public static void main(String[] args) throws InterruptedException {
        Thread thread = Thread.ofVirtual().start(() -> System.out.println("Hello"));
        thread.join();
    }
}
```

## LTS Differences

| 版本 | 虚拟线程 | Continuation / StackChunk 机制形态 |
| --- | --- | --- |
| 8 / 11 / 17 | 无（`Thread` 即 OS 线程） | 无 `Continuation`、无 `StackChunk` |
| 21 | JEP 444 GA；`synchronized` / `Object.wait` 阻塞时 pin 住载体线程 | `Continuation` + `StackChunk`（flags 0–4）随 `java.base` 交付；没有 `try_preempt`，`VThreadContinuation.onPinned` 有真实处理逻辑，`-Djdk.tracePinnedThreads` 可用 |
| 24 | JEP 491：`synchronized` / `Object.wait` 走抢占式 unmount | 新增 `try_preempt`、`FLAG_PREEMPTED`、`FLAG_HAS_LOCKSTACK`、`lockStackSize`、`vthread_monitor_enter` / `vthread_wait`、`resume_operation`；`-Djdk.tracePinnedThreads` 删除，改看 JFR `jdk.VirtualThreadPinned` |
| 25 | 行为与 24 一致；Scoped Values 定稿、Structured Concurrency 第五次预览 | 同上：`LockingMode` 默认 `LM_LIGHTWEIGHT`，`pin` / `unpin` 有 C2 内建，`onPinned` 为默认抛异常实现 |

## Status & Caveats (as of JDK 25)

- 虚拟线程与作用域值已 **final**，可直接用于生产；结构化并发截至 JDK 25 仍是 **预览**，每个版本 API 形状都可能调整。
- **pinning 已非主要障碍**：JEP 491（JDK 24）让 `synchronized` 与 `Object.wait()` 不再 pin carrier，绝大多数「换 ReentrantLock」的迁移是多余的。仍然会 pin 的只剩三类：栈上有 native 帧（JNI / FFM downcall / upcall）、`Continuation.pin()` 临界区、持有 monitor（`held_monitor_count > 0`）以及抢占路径遇到 `LockingMode == LM_LEGACY`。
- **调试与观测会拖慢快路径**：`-XX:+PreserveFramePointer` 让 `can_thaw_fast` 直接为 false；JVMTI 打开单步 / 断点会清线程的 `cont_fastpath`，冻结从 memcpy 降级为逐帧解码（见 Continuation 的 Cost Model 与 StackChunk 的 flags）。
- 虚拟线程数量可达百万级，**`ThreadLocal` 使用须极度谨慎**（每个 VT 都复制/隔离，内存放大）；优先改用 Scoped Values。

## Links

- [JDK](/docs/CS/Java/JDK/JDK.md)
- [VirtualThread](/docs/CS/Java/JDK/Concurrency/VirtualThread.md)
- [Continuation](/docs/CS/Java/JDK/JVM/Continuation.md)
- [StackChunk](/docs/CS/Java/JDK/JVM/StackChunk.md)
- [StructuredTaskScope](/docs/CS/Java/JDK/Concurrency/StructuredTaskScope.md)
- [ScopedValues](/docs/CS/Java/JDK/Concurrency/ScopedValues.md)

## References

1. [Project Loom](https://openjdk.org/projects/loom/)
2. [JEP 444: Virtual Threads](https://openjdk.org/jeps/444)
3. [JEP 491: Synchronize Virtual Threads without Pinning](https://openjdk.org/jeps/491)
4. [JEP 505: Structured Concurrency (Fifth Preview)](https://openjdk.org/jeps/505)
5. [JEP 506: Scoped Values](https://openjdk.org/jeps/506)
6. [JEP 425: Virtual Threads (Preview)](https://openjdk.org/jeps/425)
7. [Going inside Java's Project Loom and virtual threads](https://blogs.oracle.com/javamagazine/post/going-inside-javas-project-loom-and-virtual-threads)