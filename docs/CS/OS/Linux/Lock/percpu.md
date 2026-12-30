## Introduction

版本基线 **v7.2.7**。

前面所有笔记都在讨论“怎么正确地竞争同一份数据”，per-CPU 变量换个思路：**把数据按 CPU 切分，让竞争根本不发生**。每个 CPU 只读写自己的副本，因此不需要锁、不需要原子操作、也不产生 cache line 在核间来回弹跳（false sharing 的主要来源）——这是内核里“以空间换同步”的标准手段。

代价同样明显：内存占用 ×CPU 数，且**读取全局视图需要聚合所有副本**（聚合值只是近似，除非另加保护）。内核把这份“每核一份”的地址换算做到了几乎零成本：静态变量用 `__per_cpu_offset[cpu]` 加上链接期段内偏移，本核访问在 x86-64 上常常只是一条 `%gs:` 寻址指令；动态对象则走 `pcpu_alloc()` 的 chunk/slot 分配器。

<div style="text-align: center;">

![per-CPU 变量：把数据切成每核一份，让竞争消失](../img/linux-percpu.svg)

</div>

<p style="text-align: center;">图 1. per-CPU 变量：左卡是静态定义、启动期 setup_per_cpu_areas 与 __per_cpu_offset 换算；中卡是 pcpu_alloc 的 chunk/slot 管理与后台 balance；右卡是正确性规则和典型用例；下方是常见易错点。</p>

## Static Per-CPU Variables and Address Translation

### 定义与链接布局

静态 per-CPU 变量在编译期进入独立的 `.data..percpu` 段：

```c
DEFINE_PER_CPU(int, counter);                 /* 每 CPU 一份 int */
DEFINE_PER_CPU(struct stat, net_stat);        /* 静态结构体也一样 */

DECLARE_PER_CPU(struct stat, net_stat);       /* 头文件里只声明 */
```

链接器把内核中所有 `DEFINE_PER_CPU` 的变量排进 `.data..percpu` 段（在 ARM64 还可能有 `percpu` 的只读/初始化变体），并生成 `__per_cpu_start`、`__per_cpu_end` 等边界符号。**链接期它只有“一份模板”**，真正的 N 份副本是启动时分配的。

启动早期 `setup_per_cpu_areas()`（ARM64 在 `setup_arch()` 后、x86 在 `setup_arch()` 中）完成两件事：

1. 为每个可能的 CPU 分配一份 `.data..percpu` 大小的副本（嵌入首个 chunk，见下节），并把内核模板段拷贝进去、执行重定位（模板里若有指针初始化，按 per-cpu 偏移修正）；
2. 填写全局数组 `__per_cpu_offset[cpu]`，它表示“CPU `cpu` 的副本基址 − 链接期模板地址（`__per_cpu_start` 附近）的偏移”。访问时：

```c
#define per_cpu_ptr(ptr, cpu)						\
({									\
	__verify_pcpu_ptr(ptr);						\
	SHIFT_PERCPU_PTR((ptr), per_cpu_offset(cpu));			\
})
```

`SHIFT_PERCPU_PTR` 把指针加上 `__per_cpu_offset[cpu]`，并用 `RELOC_HIDE()` 包一层内联汇编，**阻止编译器把它当成普通地址做常量折叠、优化或越界分析误判**。`per_cpu_offset(cpu)` 在 SMP 下读 `__per_cpu_offset[cpu]`，在 `!SMP` 下恒为 0。

### 访问 API 与抢占约束

| API | 含义 | 是否隐式禁抢占 |
| --- | --- | --- |
| `this_cpu_read(var)` / `this_cpu_write(var, v)` | 读/写当前 CPU 副本 | 是（保证读和写落在同一个 CPU 上） |
| `this_cpu_inc/dec/add/sub/or/and/...` | 当前 CPU 上的单次读改写 | 是 |
| `get_cpu_var(var)` / `put_cpu_var(var)` | 禁抢占取左值 / 恢复抢占 | `get` 禁，`put` 恢复 |
| `per_cpu(var, cpu)` | 访问指定 CPU 的副本 | 否，调用者自己保证安全 |
| `per_cpu_ptr(ptr, cpu)` | 动态 per-CPU 指针的指定 CPU 地址 | 否 |

为什么“访问本 CPU 变量”必须防迁移？看这段错误代码：

```c
int cpu = raw_smp_processor_id();   /* 假设在核 A 上得到 0 */
foo = per_cpu(var, cpu);            /* 执行前一刻被抢占/迁移到核 B */
```

如果直接写 `per_cpu(var, smp_processor_id())++` 这种多步语句，读 CPU 号、取地址、写回之间如果发生迁移，就会把核 A 的副本读出来加到核 B 上，或者两次访问落在不同 CPU；更严重的是并发场景下数据被写进别的 CPU 的缓存行，产生竞争。正确写法是：

```c
/* 写法一：this_cpu_* 自带保护语义 */
this_cpu_inc(counter);

/* 写法二：取左值并显式禁抢占 */
int *p = this_cpu_ptr(&counter);
*this_cpu_ptr(&counter) += 1;

/* 写法三：get_cpu_var / put_cpu_var 成对使用 */
get_cpu_var(counter)++;
put_cpu_var(counter);
```

在 x86-64 上，`this_cpu_inc`/`this_cpu_read` 的常见展开是 `incq %gs:counter(%rip)` 一类单指令，使用 `%gs` 段基址指向当前 CPU 的 per-cpu 区域起始；单指令的好处是**不需要显式 `preempt_disable()` 也能保证整条读写原子于本 CPU 上的中断切换**，并且不会被编译器拆成 load/store。但不同架构、不同宽度/对齐的 `this_cpu_*` 实现不同：ARM64 使用 `mrs tpidr_el1` 取 per-cpu 基址、再走普通 load/store + 显式 `preempt_disable/enable` 或针对 IRQ 安全的方式。**跨架构代码不要假定它一定是一条指令**。

### 单次 RMW 不等于复合原子

`this_cpu_inc(counter)` 保证的是“对当前 CPU 副本的一次读改写”相对于本 CPU 上的迁移安全；如果逻辑是：

```c
if (this_cpu_read(counter) == 0)   /* 读 */
    this_cpu_inc(counter);         /* 写 */
```

两步之间可能被本核中断/抢占、或另一个核通过 `per_cpu(counter, 该核)` 修改，结果就不是原子的。复合不变量要用 `preempt_disable()` 包起来、用锁，或者设计成 per-CPU 的单写者模型（只有本 CPU 写自己的副本）。同样，**其他 CPU 读我的副本**时没有同步保证：能读到撕裂的中间值，聚合统计一般容忍这种近似；需要精确一致时用 `percpu_counter_sum()` 或 seqcount。

## Dynamic Per-CPU Allocation

运行时才知道大小或对象数量时用动态接口：

```c
void __percpu *ptr = alloc_percpu(struct stat);           /* 零初始化 */
void __percpu *p2  = alloc_percpu_gfp(struct stat, GFP_ATOMIC);
if (!ptr)
        return -ENOMEM;
struct stat *mine = this_cpu_ptr(ptr);
free_percpu(ptr);
```

`alloc_percpu()` 的底层是 `__alloc_percpu_gfp()` → `pcpu_alloc()`，它管理的是**分配器内部以 chunk 为单位的多份 per-CPU 区域**：

- **`pcpu_chunk`**：一段用于 per-CPU 分配的虚拟/物理区域。chunk 里有 `pcpu_block_md`/`alloc_map` 等位图元数据，记录每个 per-CPU 偏移槽是否已占用。chunk 分两类：第一块（`embed`/static chunk）在启动时建立、通常容纳所有静态 `.data..percpu` 变量及小动态分配；普通 chunk 在需要时从伙伴系统/execmem 申请连续页并建立每 CPU 的映射。
- **`pcpu_slot[pcpu_nr_slots]`**：按 chunk 空闲空间大小分桶（slot）的链表，`pcpu_alloc()` 先找大小合适的 slot 里的 chunk；找不到就创建新 chunk。分桶避免了每次线性扫描所有 chunk。
- **分配对齐与副作用**：`pcpu_alloc()` 把请求大小对齐到 `PCPU_MIN_ALLOC_SIZE`（通常 4 字节或更大），在 bitmap 里找连续空闲区；`PCPU_EMPTY_AUTOMATIC`/原子预留用于中断上下文可安全调用的分配（`GFP_ATOMIC` 路径从预留池取，不会睡眠）。
- **释放**：`free_percpu()` → `pcpu_free_area()` 清位图、更新 chunk 空闲大小并重新挂入合适 slot；空 chunk 不立即释放，由后台 `pcpu_balance_workfn()`（由 `pcpu_schedule_balance_work()` 触发）在内存不足时回收空 chunk、给原子分配补预留，避免碎片与内存占用膨胀。
- **地址结构**：每个 chunk 为每个 CPU 建立等距的第一单位映射（`pcpu_chunk->base_addr` 是 CPU0 基址，CPU i 的地址 = `base_addr + i * unit_size + 偏移`）。因此对一个动态 per-CPU 指针做 `this_cpu_ptr(ptr)`，本质是 `ptr + __per_cpu_offset[cpu]` 的同类运算；`free_percpu()` 能由任意 CPU 调用正是因为同一偏移在所有副本里等价。

一个常见问题是“动态 per-CPU 对象很大”：大小 × NR_CPUS，在 256 核机器上分配 100 KB 的结构就是 25 MB 虚拟地址与对应内存。这种场景应改用普通 `kzalloc` + 显式 per-CPU 锁，或拆成按需分配的数组。

## percpu_counter and Aggregation

内核里最常用的 per-CPU 聚合模式是 `percpu_counter`（`lib/percpu_counter.c`）：

```c
struct percpu_counter {
	raw_spinlock_t lock;
	s64 count;               /* 全局基准值 */
	struct percpu_counter *counters;  /* 每 CPU 的增量，指针数组/连续数组 */
	int count;
	int batch;               /* 每核累积多少才合并 */
};
```

- `percpu_counter_add_batch()`：本 CPU 的增量累积超过 `batch` 时才取全局 `lock` 把本 CPU 的增量加到 `count` 并清零，避免每次更新都抢全局 cache line；
- `percpu_counter_read()`：读全局 `count` 加上各 CPU 的“未合并增量”的近似值（不取锁，可能少算正在提交的 CPU）；
- `percpu_counter_sum()`：取锁并遍历所有 CPU 把 `count + Σ counter[i]` 精确求和，适合错误统计、限额判定等需要准确值的低频路径；`percpu_counter_sum_positive()` 会夹到 0。

这就是典型的 **“写侧 per-CPU 无锁累积、读侧低频聚合”**：热点是 `inc`，冷点是 `sum`。类似思路还有 vmstat 的 `vm_event_states`、网络统计 `snmp`/`dev->stats`、块层 `disk_stats`、SLUB 的 per-CPU slabs 等。

## Per-CPU in Modules and Other Subsystems

- **内核模块**：模块里 `DEFINE_PER_CPU` 或 `alloc_percpu()` 的段在加载时由 `percpu_modalloc()` 为各 CPU 分配副本，`percpu_modcopy()` 拷贝初始化内容（见 [LKM](/docs/CS/OS/Linux/module/LKM.md) 的内存布局），卸载时释放。模块里的 `this_cpu_ptr` 同样依赖 `__per_cpu_offset`，不需要模块自己维护基址。
- **SLUB**：`kmem_cache` 的 per-CPU `kmem_cache_cpu` 存放本地 freelist 与当前 slab，分配/释放绝大多数只碰本 CPU 缓存，无锁无原子；批量 `bulkfree`/slab 满时再回全局 node 列表。这是高并发分配的关键，也解释了为什么 per-CPU 缓存失效时性能明显下降。
- **网络与块层**：per-CPU softnet_data（收包 backlog、NAPI 链表）、RPS/RFS 队列、块层每个 CPU 的 plug 队列，都是为了避免多核抢同一把锁/同一块缓存行而按 CPU 分片。
- **RCU**：每个 CPU 的 `rcu_data` 记录本 CPU 的 grace period 状态与回调列表；[RCU](/docs/CS/OS/Linux/Lock/RCU.md) 的“静止状态”检测本质上是让每个 CPU 提交自己的报告。
- **preempt_count / current**：`current` 也依赖 per-CPU 变量（`current_task` 存在 per-CPU 区域），所以禁抢占搞错会直接读错 `current`——这是内核里 per-CPU 约束最底层的理由。

## Relations to Locks and User Space

| | 锁 / 原子操作 | per-CPU 变量 |
| :-- | :-- | :-- |
| 保护范围 | 任意多个变量的复合不变量 | 单个 CPU 副本的独立更新 |
| 内存 | 一份 | N 份（×CPU 数） |
| 全局读 | 直接读 | 需要聚合，且是近似值（或加锁 sum） |
| 竞争开销 | cache line 争用、等待 | 零（各写各的 line） |
| 适用频率 | 中低频、复杂不变量 | 高频简单累加/缓存 |

经验法则：**计数器、缓存、队列这类“高频单变量写”先想想能不能 per-CPU 化，不行再上锁**；反之复合不变量只能用锁。

用户态里同一个思想也反复出现：Java 的 `LongAdder`（Striped64 按 cell 分散计数，sum 聚合）、Go 的 per-P mcache/本地 runq（见 [GMP](/docs/CS/Go/Concurrency/Goroutine.md?id=gmp)）、C/C++ 的 `thread_local`。共同规律是**把共享拆成按执行单元隔离，再在低频路径聚合**；区别是用户态线程会被内核调度迁移，`thread_local` 的访问由语言运行时/TLS 机制保障，而内核 per-CPU 必须显式禁抢占或保证单核上下文。

## Observability and Debugging

- **地址查看**：`/proc/kallsyms` 里可查 `__per_cpu_offset` 以及静态 per-CPU 符号（形如 `d counter` 的标识）；在 gdb/kgdb 中 `p __per_cpu_offset[cpu]` 可验证偏移。
- **配置检查**：`CONFIG_SMP`、`CONFIG_NR_CPUS` 决定最大副本数；`!SMP` 内核里 `per_cpu_offset` 恒为 0，但 `this_cpu_*`/`get_cpu_var` 仍可用（也就退化为全局变量，不能靠它免锁）。
- **常见崩溃**：`BUG: using smp_processor_id() in preemptible code`、`this_cpu read from wrong CPU` 一类告警说明在可抢占上下文裸用了 `smp_processor_id()`/per-CPU 指针；打开 `CONFIG_DEBUG_PREEMPT` 能抓到。`CONFIG_DEBUG_PER_CPU_MAPS` 会额外检查动态 per-CPU 指针的边界。
- **性能观察**：`perf stat -e cache-misses,cache-references` 对比共享计数与 per-CPU 计数版本；`bpftrace` 挂 `pcpu_alloc` 统计分配大小/频率，排查动态 per-CPU 分配泄漏（`free_percpu` 遗漏会导致 chunk 常驻）。

## Summary

| 主题 | 关键点 |
| --- | --- |
| 静态变量 | `DEFINE_PER_CPU` 放 `.data..percpu`；启动时每 CPU 分配副本，`__per_cpu_offset[cpu]` 完成换算 |
| 本 CPU 访问 | `this_cpu_*`/`get_cpu_var` 隐含禁抢占；裸 `per_cpu(var, smp_processor_id())` 必须自己禁抢占 |
| 动态分配 | `alloc_percpu` → `pcpu_alloc` 的 chunk/slot 分配器，后台 balance 回收；释放 `free_percpu` |
| 原子性边界 | 单次 RMW 仅对本 CPU 中断/迁移安全；复合不变量仍需锁/seqcount |
| 聚合 | `percpu_counter` 用 batch 延迟合并；`read` 近似、`sum` 精确但慢 |
| 模块与子系统 | 模块加载经 `percpu_modalloc/copy`；SLUB freelist、网络队列、RCU 都靠 per-CPU |

## Links

- [Linux Lock](/docs/CS/OS/Linux/Lock/README.md)
- [原子操作与内存屏障](/docs/CS/OS/Linux/Lock/atomic.md) — `this_cpu_*` 的单指令原子性基础
- [spinlock](/docs/CS/OS/Linux/Lock/spinlock.md) — qspinlock 的 per-CPU 节点同样是这一思想
- [RCU](/docs/CS/OS/Linux/Lock/RCU.md)
- [SLUB](/docs/CS/OS/Linux/mm/slab.md)
- [GMP（Go 并发）](/docs/CS/Go/Concurrency/Goroutine.md)
- [LKM 模块内存布局](/docs/CS/OS/Linux/module/LKM.md)

## References

1. [Linux Kernel Documentation — Per-CPU Subsystem](https://docs.kernel.org/smp/per_cpu_subsystem.html)
2. [Kernel source: include/linux/percpu.h (v7.2.7)](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/include/linux/percpu.h?h=v7.2.7)
3. [Kernel source: mm/percpu.c (v7.2.7)](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/mm/percpu.c?h=v7.2.7)
4. [Kernel source: arch/x86/include/asm/percpu.h (v7.2.7)](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/arch/x86/include/asm/percpu.h?h=v7.2.7)