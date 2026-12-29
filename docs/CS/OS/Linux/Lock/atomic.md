## Introduction

版本基线 **v7.2.7**。

原子操作和内存屏障是一切锁的基石：spinlock 靠 `cmpxchg` 抢锁，RCU 靠 `smp_store_release` 发布指针，seqlock 靠序号与屏障配对，refcount 靠原子增减管理对象生命周期。理解同步机制，必须先理解"编译器与 CPU 都会重排你的代码"。

重排有两个来源：

1. **编译器重排**：把无依赖的语句调序、缓存变量在寄存器里、合并或消除重复读写。`asm volatile` 与 `barrier()` 约束编译器，但 `barrier()` 在 CPU 上不生成任何指令。
2. **CPU 重排**：现代核心用 store buffer、read queue、乱序执行隐藏内存延迟。不同体系结构的内存模型不同：**x86 是 TSO**（load-load、load-store、store-store 有序，只有 store-load 可重排，且 RMW 带 `lock` 前缀时是完整屏障）；**ARM64 是弱序**（需要 `ldar/stlr/dmb`）。所以内核提供的是*可移植的*屏障 API，而不是手写某一种指令。

<div style="text-align: center;">

![原子操作与内存屏障](../img/linux-atomic.svg)

</div>

<p style="text-align: center;">图 1. 原子操作与内存屏障：左卡对照编译器重排与 CPU 重排的来源，中卡说明 `atomic_t` → instrumented → `arch_atomic` 的 API 分层与 x86 的 `lock` 前缀实现、ARM64 的 LSE/ll-sc，右卡是"先初始化→`smp_store_release` 发布指针→读者 `smp_load_acquire`"的发布-订阅模板；下方给出内存序选择速查与 refcount 的饱和防护。</p>

## Two Kinds of Reordering

```c
/* 没有同步时，下面两行可能以任意顺序对其它 CPU 可见 */
data = 42;
ready = 1;

/* 读者可能先看到 ready == 1 再看到旧的 data */
while (!READ_ONCE(ready)) ;
x = data;          /* 可能是旧值 */
```

`READ_ONCE` / `WRITE_ONCE` 的作用常被误解：

- 它们保证**单次访问**不被编译器拆分、合并、消除，并使用单拷贝原子（natural alignment 下 1/2/4/8 字节读写是原子的）；
- **不提供内存序**，两个 `WRITE_ONCE` 之间、或 `READ_ONCE` 之后的访问仍可能重排；要让 `data` 的写入对读者可见，仍需 release/acquire 配对（`smp_store_release(&ready, 1)` / `smp_load_acquire(&ready)`）。

## API Layers and How atomic_t Is Implemented

Linux 的原子 API 分三层：

| 层 | 头文件/接口 | 作用 |
| :-- | :-- | :-- |
| 编译器/体系结构层 | `arch_atomic_*` | 每种架构自己实现，x86 用 `lock` 前缀，ARM64 用 LSE 原子指令或 `ldxr/stxr` 循环 |
| 通用包装层 | `raw_atomic_*` | 做 `instrumentation_begin/end`，供 KASAN/KCSAN 插桩 |
| 带插桩的公共 API | `atomic_*`、`atomic_*_acquire/release/relaxed` | 加 KCSAN 内存序标注后调用 `raw_atomic_*`，驱动和内核模块应使用这一层 |

`arch/x86/include/asm/atomic.h` 中非返回值操作直接内联汇编：

```c
static __always_inline void arch_atomic_add(int i, atomic_t *v)
{
	asm_inline volatile(LOCK_PREFIX "addl %1, %0"
		     : "+m" (v->counter)
		     : "ir" (i) : "memory");
}

static __always_inline int arch_atomic_fetch_add(int i, atomic_t *v)
{
	return xadd(&v->counter, i);
}

static __always_inline bool arch_atomic_dec_and_test(atomic_t *v)
{
	return GEN_UNARY_RMWcc(LOCK_PREFIX "decl", v->counter, e);
}
```

要点：

- **`LOCK_PREFIX` 在 SMP 上是 `lock` 前缀**：它让 RMW 指令在多核间原子执行，并在 x86 上提供**完整内存屏障**语义（依次充当 acquire + release）；
- **`xadd`** 实现 `fetch_add/return` 语义，返回旧值；不需要旧值的 `add/inc/dec` 选更轻的表单；
- **`dec_and_test` / `sub_and_test`** 用 `GEN_UNARY_RMWcc` 把比较"结果是否为零"塞进 `jne` 的条件码，避免再取一次值；这也是引用计数释放的热路径；
- **ARM64** 对带 `LSE`（ARMv8.1 atomics）扩展的 CPU 使用 `ldaddal/cas/swpal` 等一条指令完成，否则回退到 `ldxr/stxr` 的 LL/SC 重试循环；在 LSE 机器上 arm64 的 `atomic_*` 常常是单条 `ldaddal`，比 `ldxr/stxr` 循环在多核争用时更公平、更快。

公共 API 的"full ordering"是默认语义，`include/linux/atomic/atomic-instrumented.h` 对 `atomic_fetch_add()` 的实现（节选）：

```c
static __always_inline int
atomic_fetch_add(int i, atomic_t *v)
{
	kcsan_mb();
	instrument_atomic_read_write(v, sizeof(*v));
	return raw_atomic_fetch_add(i, v);
}
```

`kcsan_mb()` 在开启 KCSAN 时通知数据竞争检测器这里存在完整屏障；`instrument_atomic_read_write()` 告诉 KASAN/KCSAN 这次访问大小与方向（`_read`、`_write`、`_read_write`）。对应还有：

- `atomic_fetch_add_acquire/_release/_relaxed`：分别只带 acquire、release、无屏障，给"已有其它同步手段"的场景节省屏障开销；
- `atomic_set()` / `atomic_read()`：单次访问包装；
- `atomic_try_cmpxchg(v, &old, new)`：成功时直接更新 `old` 并返回 true，失败时 `old` 为当前值，**循环重试时省去一次额外的 load**（x86 上 `cmpxchg` 本来就返回内存旧值，`try` 版本把比较移到条件分支）。

## Barriers and Ordering Cheat Sheet

### SMP Memory Barriers

| 场景 | 应使用的 API | 说明 |
| :-- | :-- | :-- |
| 阻止编译器重排（仅编译期） | `barrier()` | 不发指令，不能替代 CPU 屏障 |
| 完整 SMP 屏障 | `smp_mb()` / `smp_rmb()` / `smp_wmb()` | x86 上 `smp_wmb` 是编译器屏障；ARM64 上发 `dmb ish` |
| 读取得已发布数据后 | `smp_load_acquire()`、`smp_rmb()` | 与对方的 release 配对 |
| 写完数据再发布标志 | `smp_store_release()`、`smp_wmb()` | 保证前面的写先可见 |
| 原子 RMW 之后追加屏障 | `smp_mb__after_atomic()` | 在 RMW 已经自带部分序的架构上通常为空，弱序架构上发屏障 |
| 原子 RMW 之前追加屏障 | `smp_mb__before_atomic()` | 同上，用于"先读数据→再原子减计数决定释放" |
| 设备 DMA 与 CPU 共享内存 | `dma_wmb()` / `dma_rmb()` | 比 `smp_*` 弱，只约束 CPU 与设备间的顺序 |
| 无乱序依赖的紧耦合路径 | `smp_cond_load_acquire()` | 带 acquire 的"自旋直到条件满足"，ARM64 有 `ldar` 循环优化 |

**经典发布-订阅模板**：

```c
/* 发布者 */
obj->field = value;
smp_store_release(&ptr, obj);   /* ptr 赋值之后才轮到前面所有写对外可见 */

/* 订阅者 */
obj = smp_load_acquire(&ptr);
if (obj)
	read(obj->field);           /* 一定看到 value */
```

注意 `smp_store_release` 必须作用在"指针本身"上，而不是被发布的数据上。如果发布的是**计数递减到 0 后释放**，用 `smp_mb__before_atomic(); atomic_dec(&ref);` 或 `refcount_dec_and_test()`（后者内部已带 release 语义）；释放后另一个线程可能在 `free()` 之后立刻 `alloc()` 复用内存，这层顺序由分配器负责。

## Atomic Is Not a Lock: Common Pitfalls

1. **原子计数 + 复合检查不是原子的**：`atomic_read(&n) < LIMIT` 之后再 `atomic_inc(&n)` 是两次操作，两个 CPU 可能同时通过检查导致超限。需要 `atomic_cmpxchg`/`try_cmpxchg` 循环，或直接换成真正锁/信号量。
2. **flag 与 data 不能分别原子**：用 `atomic_t ready` 做标记，但 `data` 是普通变量——除非用 release/acquire，否则读者可能看到 `ready==1` 却看不到 `data`。反之，`atomic_set(&ready,1)` 不带 release，不能发布前面的普通写。
3. **atomic_t 是 32 位，溢出直接回绕**：用来做可能溢出的计数是 bug；引用计数必须用 refcount_t，普通统计计数用 `atomic64_t` 或 `percpu_counter`；
4. **ABA**：CAS 成功只能说明"当前值等于旧值"，不能说明"没有人动过它"。无锁链表/栈需要版本号、RCU 或避免复用节点（等待宽限期过后再释放）。
5. **循环 CAS 在缓存行争用下退化**：高并发下 `atomic_inc` 同一地址会让缓存行在核间来回弹（cacheline bouncing），吞吐随核数下降；热点计数器应改为 per-CPU 计数、分片或批处理（`percpu_counter`、`this_cpu_inc`）。内核里 `smp_processor_id()` 保证单 CPU，`this_cpu_*` 操作还能省去 `lock` 前缀（须关抢占）。

## refcount_t: Saturation Against Use-After-Free

`refcount_t` 是专门用来管理对象生命周期的原子类型，和 `atomic_t` 的最大区别是**溢出/下溢后饱和而不是回绕**。`include/linux/refcount.h` 开头用整段注释解释饱和语义：

- `REFCOUNT_MAX = INT_MAX`，`REFCOUNT_SATURATED = INT_MIN / 2`（`0xc000_0000`，约距 0 与 INT_MAX 等远）；正常计数在 `0..INT_MAX`，一旦超过或从 0 递减就落入负数"坏区间"，由慢路径检测并将计数设为 `REFCOUNT_SATURATED` 后不再变化；
- 这样计数永远不会回绕成"1"而被错误释放，把漏洞利用从"可控的 UAF"变成"稳定可检测的 WARN + 内存泄漏"。

`__refcount_add_not_zero()` 使用 `atomic_try_cmpxchg_relaxed` 做 CAS 循环——只在值为 0 或发生溢出时跳出并调用 `refcount_warn_saturate()`：

```c
static inline __must_check
bool __refcount_add_not_zero(int i, refcount_t *r, int *oldp)
{
	int old = refcount_read(r);

	do {
		if (!old)
			break;
	} while (!atomic_try_cmpxchg_relaxed(&r->refs, &old, old + i));

	if (oldp)
		*oldp = old;

	if (unlikely(old < 0 || old + i < 0))
		refcount_warn_saturate(r, REFCOUNT_ADD_NOT_ZERO_OVF);

	return old;
}
```

对应的枚举 `refcount_saturation_type` 覆盖 `REFCOUNT_ADD_NOT_ZERO_OVF`、`REFCOUNT_ADD_OVF`、`REFCOUNT_ADD_UAF`、`REFCOUNT_SUB_UAF`、`REFCOUNT_DEC_LEAK` 五类，每类都打印具体原因（比如"在计数已经是 0 时仍尝试 `refcount_inc`"就是典型 UAF）。

内存序方面 refcount_t 故意比 `atomic_t` 弱：

- **递增（`refcount_inc`）完全 relaxed**：调用者能安全拿到对象引用，本来是靠锁的 acquire 或 RCU 的依赖读提供的，不需要 refcount 再加一层屏障；
- **`inc_not_zero` 提供控制依赖**：只有成功拿到引用（不会给 0 的对象加计数）之后的写才会被排在它后面；
- **递减（`refcount_dec`/`dec_and_test`）带 release**：保证释放前所有的读写先发出；`dec_and_test` 成功时还带 acquire，使后续释放操作看到所有前序写入；
- 特殊场景（对象可能被 `SLAB_TYPESAFE_BY_RCU` 复用）需要更强的 `refcount_inc_not_zero_acquire()` / `refcount_set_release()`：先拿到引用才能验证对象是否已被复用——见源码中那段 "secondary validation" 注释。

## Observation and Debugging

- **原子操作热点**：`perf top` 或 `perf report` 看 `lock` 前缀指令（x86 上 `lock addl`、`lock cmpxchg`）的采样占比；ARM64 看 `ldaddal`/`casal`。如果热点集中在同一个符号的同一缓存行，就是争用；
- **KCSAN**：`CONFIG_KCSAN=y` 内核能捕获缺少 `READ_ONCE/WRITE_ONCE` 或屏障导致的数据竞争；报错里会指出读/写两侧的地址与上下文；
- **KASAN 与 refcount**：`refcount_t` 警告（`refcount_t: underflow` / `addition on 0` / `saturated`）配合 `CONFIG_REFCOUNT_FULL` 可定位 UAF 根因；`WARN_ONCE` 只报一次，需看 dmesg 最早的一条；
- **`objtool` / `lockdep`**：内核自带的锁验证会检查 RMW 是否在锁内、是否有不可达的屏障；对用户态代码可用 C11 `atomic` + ThreadSanitizer（TSan）检测数据竞争，但 TSan 不能证明无竞争，只能发现观测到的；
- **用户态 benchmark**：`perf stat -e L1-dcache-load-misses,cpu/event=0x51,umask=1/` 可看 `lock` 相关停顿；NUMA 跨节点访问原子变量的延迟可达本地数倍，热路径应把共享计数器尽量放在访问它的 CPU 的 NUMA 节点上（或改 per-CPU）。

一个真实案例：某网络驱动用单个 `atomic_t` 统计每包计数，在 64 核上跑满小包时 `atomic_inc` 成为 top 符号，吞吐比 32 核时还低。改为 `this_cpu_inc(*stats)`（每个 CPU 独立计数，读时汇总）后热点消失，因为每个 CPU 只写自己的 cacheline，既无 `lock` 跨核弹跳也无 false sharing。结论：**原子指令解决的是"正确性"，不解决"扩展性"**；高并发计数要往 per-CPU 或分片走。

## Links

- [Lock 总览](/docs/CS/OS/Linux/Lock/README.md)
- [spinlock](/docs/CS/OS/Linux/Lock/spinlock.md)
- [futex](/docs/CS/OS/Linux/Lock/futex.md)
- [内存屏障与内存模型](/docs/CS/OS/Linux/Architecture.md)

## References

1. [Linux 7.2.7 include/linux/atomic/atomic-instrumented.h](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/include/linux/atomic/atomic-instrumented.h?h=v7.2.7)
2. [Linux 7.2.7 arch/x86/include/asm/atomic.h](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/arch/x86/include/asm/atomic.h?h=v7.2.7)
3. [Linux 7.2.7 include/linux/refcount.h](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/include/linux/refcount.h?h=v7.2.7)
4. [Linux 7.2.7 tools/memory-model/](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/tools/memory-model)
5. [Linux kernel memory barriers](https://www.kernel.org/doc/html/latest/core-api/wrappers/memory-barriers.html)