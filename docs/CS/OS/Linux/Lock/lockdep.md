## Introduction

版本基线 **v7.2.7**。

`lockdep` 是内核里**运行时**的死锁检测器，不是静态分析。它不靠人去读代码，而是在每次加锁/解锁时，动态维护一张**锁之间的依赖关系图**，并在图上做可达性检查，提前把潜在死锁报成一条 "splat"。它只存在于 `CONFIG_PROVE_LOCKING` 开启的调试内核里，对运行时有可观开销（每个锁类、每次加锁都要查图），所以生产内核默认关掉。

要理解 lockdep，先记住它检验的是**锁类（lock class）之间的顺序约束**，而不是某一把具体锁实例。两把代码里不同位置申请、但从未同时持有的锁属于同一个类，lockdep 认为"它们可能被同时持有"并据此建立依赖；如果存在"锁 A 内再拿 B，锁 B 内再拿 A"这样的可能，即使两条路径从未在同一次运行里真的交错，也会被报出来。这种**保守近似**正是它能提前发现罕见死锁的原因，也是它产生误报的来源。

lockdep 能报告的几类问题：

- **AB-BA 循环依赖**（`possible circular locking dependency detected`）：图里出现环；
- **递归死锁**（`possible recursive locking detected`）：同一锁类在同一任务里被嵌套获取；
- **中断上下文死锁**（`inconsistent lock state` / `possible interrupt unsafe locking scenario`）：irq-safe 锁与 irq-unsafe 锁之间建立了反向依赖；
- **持锁睡眠/错误上下文**：`sleeping function called from invalid context`、`might_sleep()` 等（严格说属于 `CONFIG_DEBUG_ATOMIC_SLEEP`，但常与 lockdep 一起打开）。

<div style="text-align: center;">

![lockdep 依赖图与检查](../img/linux-lockdep.svg)

</div>

<p style="text-align: center;">图 1. lockdep 依赖图与检查：左卡展示 `lock_class` 与 `held_lock`——锁类保存所有实例共享的类元数据，held_lock 是当前任务持锁栈上的一项；中卡是 `__lock_acquire()` 的快速路径（`prev_chain_key` 命中缓存直接跳过）与慢路径（先查递归，再做 `check_noncircular()` BFS 与 `check_irq_usage()`）；右卡对照一次典型 splat 的读法；下方是四个常见误报与注解手段。</p>

## Data Model: lock_class, lockdep_map and held_lock

lockdep 把"锁"拆成三个层次：

| 概念 | 结构 | 说明 |
| :-- | :-- | :-- |
| 锁实例 | `struct lockdep_map` | 嵌在 spinlock/mutex/rwsem 等结构体里，记录静态 key、类指针缓存、name；是每个具体锁的"身份证" |
| 锁类 | `struct lock_class` | 同一代码位置、同一类型的所有锁实例共享的类：`locks_after` / `locks_before` 邻接表构成依赖图，`usage_mask` 记录中断使用位，`name` 是 `&lock->name` |
| 当前持锁记录 | `struct held_lock` | 每个任务 `current->held_locks[]` 栈里的一项，记录本次获取的类、acquire_ip、trylock/read 标志 |

`struct lock_class` 的关键字段（`kernel/locking/lockdep.c`）：

```c
struct lock_class {
	struct hlist_node		hash_entry;
	struct list_head		lock_entry;
	struct list_head		locks_after, locks_before;
	const struct lockdep_subclass_key	*key;
	lock_cmp_fn			cmp_fn;
	lock_print_fn			print_fn;
	unsigned int			subclass;
	unsigned int			dep_gen_id;
	unsigned long			usage_mask;
	const struct lock_trace		*usage_traces[LOCK_TRACE_STATES];
	const char			*name;
	unsigned int			name_version;
	short				wait_type_inner;
	short				wait_type_outer;
	u8				lock_type;
	...
};
```

- **`locks_after` / `locks_before`**：邻接表。若任务持有 A 时成功 acquire 了 B，就在图中添加有向边 `A -> B`（A 在 B 之前，或说 B 依赖 A），表示"允许的持有顺序"。`lock_list` 是边节点，所以同一对类之间可能有多条来自不同调用路径的边（不同 `lock_trace`），用于报错时展示现场；
- **`subclass`**：同一个锁初始化点可能在不同嵌套层级被获取（例如同一把锁按数组索引分 0..7 个 subclass），用 `lockdep_set_subclass()` 区分，避免把"同类锁顺序获取"误判递归；`LOCKDEP_MAX_SUBCLASSES` 限制子类数量；
- **`usage_mask` / `usage_traces[]`**：记录这把锁是否在 hardirq/softirq 上下文被使用（`USED_IN_IRQ`）、是否在开中断状态下被使用（`ENABLED_IRQ`）以及对应调用栈。v7.2.7 的 `lockdep_states.h` 只有 2 条状态（hardirq 与 softirq），每条展开为 USED / ENABLED / USED_READ / ENABLED_READ 四个位，所以 `LOCK_TRACE_STATES = 2*4 + 2`；read 位用于 rwlock 读写兼容性判断（读锁与读锁不互斥）；
- **`key`**：锁类的身份来自初始化处的静态 `struct lockdep_subclass_key`（由 `lockdep_init_map()` 传入）加上 `subclass`；同一位置初始化的所有实例共享类。

`held_lock` 最关键的是 `prev_chain_key`（`include/linux/lockdep_types.h`）：

```c
struct held_lock {
	/*
	 * One-way hash of the dependency chain up to this point. We
	 * hash the hashes step by step as the dependency chain grows.
	 *
	 * We use it for dependency-caching and we skip detection
	 * passes and dependency-updates if there is a cache-hit, so
	 * it is absolutely critical for 100% coverage of the validator
	 * to have a unique key value for every unique dependency path
	 * that can occur in the system, to make a unique hash value
	 * as likely as possible - hence the 64-bit width.
	 *
	 * The task struct holds the current hash value (initialized
	 * with zero), here we store the previous hash value:
	 */
	u64				prev_chain_key;
	unsigned long			acquire_ip;
	struct lockdep_map		*instance;
	struct lockdep_map		*nest_lock;
	...
	int				class_idx;
	...
};
```

**依赖缓存**是 lockdep 能在运行时跑得动的关键：每次成功获取锁后，`current->curr_chain_key` 与 `prev_chain_key` 一起滚动成新的 64 位哈希，代表"从任务启动到现在这条持锁序列"。如果同一任务（或另一个任务）之后以完全相同的持锁顺序再次走到同样的哈希，`lookup_chain_cache_add()` 命中，直接认为"这条依赖链之前检查过、边也加过了"，**跳过 O(N²) 的可达性检查与加边**。首次出现的新路径才走完整校验。哈希碰撞概率通过 64 位宽度压低，代价是必须保证同一调用路径产生同一哈希（`lockdep` 会在启动时自检 chain key 计算是否正确）。

## Fast Path and Slow Path: __lock_acquire and validate_chain

`__lock_acquire()` 是所有锁获取的统一入口，拆成几个保护：

1. **`if (unlikely(!debug_locks)) return 0;`**：一旦报出过 bug 或内部表满，`debug_locks` 被置 0，后续获取直接放过，避免递归报错刷屏；`/proc/sys/kernel/lock_stat` 或启动参数 `lockdep=0` 可关闭；
2. **不跟踪的锁**：`lock->key == &__lockdep_no_track__` 或 `prove_locking == 0` 的锁跳过（`prove_locking` 是 `CONFIG_PROVE_LOCKING` 下的模块参数，默认 1，`/proc/sys/kernel/prove_locking` 可在运行时关掉验证）；
3. **查类与注册**：第一次见到某个静态 key 时创建 `lock_class`，溢出（`MAX_LOCKDEP_KEYS`）会 `debug_locks_off()` 并提示调大表；
4. **校验**：`validate_chain()` 做真正的检查；
5. **加入持锁栈**：把本次 `held_lock` 压入 `current->held_locks`，更新 `curr_chain_key`；即使 `trylock` 不建依赖，也必须记录在持锁栈里以便释放配对。

`validate_chain()` 的源码把策略写得很直白：

```c
static int validate_chain(struct task_struct *curr,
			  struct held_lock *hlock,
			  int chain_head, u64 chain_key)
{
	/*
	 * Trylock needs to maintain the stack of held locks, but it
	 * does not add new dependencies, because trylock can be done
	 * in any order.
	 *
	 * We look up the chain_key and do the O(N^2) check and update of
	 * the dependencies only if this is a new dependency chain.
	 */
	if (!hlock->trylock && hlock->check &&
	    lookup_chain_cache_add(curr, hlock, chain_key)) {
		/*
		 * Check whether last held lock:
		 * - is irq-safe, if this lock is irq-unsafe
		 * - is softirq-safe, if this lock is hardirq-unsafe
		 * And check whether the new lock's dependency graph
		 * could lead back to the previous lock
		 */
		int ret = check_deadlock(curr, hlock);

		if (!ret)
			return 0;

		if (!chain_head && ret != 2) {
			if (!check_prevs_add(curr, hlock))
				return 0;
		}

		graph_unlock();
	} else {
		...
	}
	return 1;
}
```

三条正事：

- **递归/重复获取检查 `check_deadlock()`**：当前任务已经持有的类里出现同类且不是 read-read 兼容，就打 `print_deadlock_bug()`；返回 2 表示这次获取被 `nest_lock` 等机制合法化、不需再建边；
- **环检查 `check_prevs_add()` → `check_noncircular()`**：以新锁为起点，对图中已有的反向路径做 BFS（`check_path()` 内部用 `BFS_RMATCH`/`BFS_RNOMATCH` 三态结果）；如果新锁 `target` 在"新锁之后"可达的集合里已经能走回某个已持锁 `src`，说明形成环。`check_noncircular()` 区分了两种打印：

```c
	if (unlikely(ret == BFS_RMATCH)) {
		...
		if (src->class_idx == target->class_idx)
			print_deadlock_bug(current, src, target);
		else
			print_circular_bug(&src_entry, target_entry, src, target);
	}
```

  `print_deadlock_bug()` 是自环（同类的递归获取），`print_circular_bug()` 是跨锁类的环；BFS 除判断可达外，还保留最短路径（`lock_list` 的 parent 指针），报错时打印"A 之前被谁持有、A 与 B 之间的依赖怎么来的"；

- **中断安全 `check_irq_usage()`**：单独检查新边 `prev -> next` 是否把 irq-safe 锁与 irq-unsafe 锁连成了死锁场景。源码注释描述得很清楚：若存在强依赖路径 `A -> ... -> B`，B 有 `ENABLED_IRQ` 用法（即持 B 时可能被中断打断），A 有 `USED_IN_IRQ` 用法（中断处理里会拿 A），那么中断可以在持有 B 的时刻抢占并去等 A，从而在同 CPU 上形成"B 等 A，而 A 被中断打断持有 B"的自死锁。`check_irq_usage()` 从 `prev` 向前搜、从 `next` 向后搜，找出不可兼容的 usage 位并报 `inconsistent lock state`。

**为什么能检测出从未真正发生过的死锁**：图里的依赖来自"这些代码在任何可能的交错中允许的锁顺序"。只要编码时一次加锁顺序写错（A 路径里先锁 A 再锁 B，B 路径里先锁 B 再锁 A），两条边就都存在，图里有环，lockdep 在第二次路径执行时即可报警——不需要等两线程恰好同时抢到。

## Reading a lockdep Report

一次典型的 splat（不同内核版本措辞略有差异）大致分五段：

1. **标题**：`WARNING: possible circular locking dependency detected` 或 `possible recursive locking detected`、`inconsistent lock state`；后面显示当前任务（comm/pid）与 `is trying to acquire lock:`；
2. **锁类签名**：`&dev->lock` 这类名字来自初始化时 `lockdep_init_map(map, "&dev->lock", key, subclass)` 传入的字符串；同一类的所有实例共用，所以不会看到具体地址；
3. **已持有锁与依赖链**：`which lock already depends on the new lock` 后打印反方向的依赖链，`the existing dependency chain (in reverse order) is:` 列出每一跳的锁、获得位置（`symbol+offset` 或 `ip`），这就是报错时 A→B 边的来源；
4. **两条冲突的调用路径**：`other info that might help us debug this:` 与 `Possible unsafe locking scenario:` 给出用户理解的抽象顺序：

```
       CPU0                    CPU1
       ----                    ----
  lock(A);
                           lock(B);
                           lock(A);
  lock(B);
```

5. **真实调用栈**：`stack backtrace:` 或 `Chain exists of:` 下方的 `dump_stack()`，给出本次 acquire 的实际内核栈；配合 `CONFIG_KALLSYMS` 与 `CONFIG_DEBUG_INFO` 可解到源码行。

读法：

- 先看**两类锁**是哪个具体结构的锁（`name` 字符串通常直接写明 `&port->lock`）；
- 再看**现有依赖链**里每一跳是在哪条代码路径加的（`ip` 对应函数）；链会给出第一次建立错误顺序的历史调用，不一定是当前栈；
- 最后对照本次调用栈，判断是真 bug 还是锁dep 的近似过于保守；
- 如果 splat 里出现 `__lock_acquire` 递归、`MAX_LOCKDEP_ENTRIES too low`、`held locks` 栈溢出，说明是**表容量/自检测试**问题而非业务死锁，需要调 `CONFIG_LOCKDEP_BITS`/`CONFIG_LOCKDEP_CHAINS_BITS`。

## Interrupt Usage: irq-safe vs irq-unsafe

中断上下文死锁与普通 AB-BA 的区别在于"同一 CPU 自己等自己"：

- 任务上下文拿到锁 B（开中断状态），此时外设中断到来，硬中断处理程序也要拿 B —— 如果 B 在任务上下文被拿时没有关中断，中断里就会自旋等 B，而 B 的持有者就是被中断打断的这个任务，永远无法释放，**单核即可死锁**；
- lockdep 不追踪具体中断是否真的在那个窗口到来，而是给每个锁类打**使用标签**：
  - `USED_IN_IRQ`：在 hardirq 上下文里获取过（含 `_irqsave` 系列隐含的关中断不影响标签含义）；
  - `ENABLED_IRQ`：在开硬中断状态下获取过（即普通 `spin_lock`）；
  - softirq 同理有一对；
  - `_READ` 后缀用于 `read_lock` 与 rwlock 的兼容性；
- 规则：**对同一把锁，如果既有 `USED_IN_IRQ` 又有 `ENABLED_IRQ`，本身就是 inconsistent lock state**（因为任务里开中断持锁时会被中断里同一把锁打断）；更一般地，若依赖图里存在 `A -> ... -> B` 且 A 是 `USED_IN_IRQ`、B 是 `ENABLED_IRQ`，中断里拿 A 时等待 B 的持有者，而 B 的持有者开中断被中断打断——同样报错。`check_irq_usage()` 就是做这个正反向搜索并打印 `Possible interrupt unsafe locking scenario`。

实践含义：

- 所有可能在硬中断上下文调用的锁路径，必须在**获取时关中断**（`spin_lock_irqsave`）；lockdep 会把该锁标为 `USED_IN_IRQ`；
- 一旦某把锁被硬中断使用，所有 CPU 上的任务上下文获取它时也必须关中断/关软中断，否则报 `inconsistent lock state`；
- 读锁（`read_lock`）之间不互斥，lockdep 用 `*_READ` 位区分"irq 里拿读锁"与"任务里拿写锁"是否真的冲突，避免误报；普通 spinlock 没有读写之分。

## Annotations, False Positives and Limitations

lockdep 是保守近似，面对动态初始化、回调、别名等场景会报出"理论可能但实际不可能"的环。内核提供了若干注解：

| 注解/API | 用途 |
| :-- | :-- |
| `lockdep_set_class(lock, key)` | 把一个实例重新归类到新的静态 key，用于同一结构体里"角色不同"的锁（例如每个 CPU 的 rq->lock 运行时同构但需要分开？通常反过来，把动态初始化但同构的锁归并/区分） |
| `lockdep_set_subclass(lock, subclass)` | 区分同一初始化位置的嵌套层次，避免递归误报 |
| `lockdep_set_novalidate_class(lock)` | 标记该锁不参与依赖验证，仅记录持锁栈（慎用，会失去保护） |
| `lockdep_off()` / `lockdep_on()` | 关闭/恢复当前任务的 lockdep 跟踪；用于已知会破坏图模型的极早期启动或特殊嵌套（必须成对，且期间不能睡眠/调度到别的任务） |
| `mutex_lock_nested(lock, subclass)` | 获取时指定子类，等价于即时切 subclass，用于同一函数递归式地锁多个同类实例（如目录锁） |
| `local_lock` / `raw_spin_lock` | lockdep 对 `local_lock` 按 CPU 局部锁建模；`raw_spinlock_t` 有自己的类，允许在 raw 上下文使用 |

常见误报来源与处理：

- **同一把锁因容器复用在不同生命周期承担不同顺序角色**：运行时动态分配的锁每次 init 用同一个静态 key，lockdep 把它们当同一个类；如果某个实例在 A 路径先于 B，另一个实例在 B 路径先于 A 但两者从不同时存在，理论上会误报。解决要么用 `lockdep_set_class` 按角色分 key，要么确认实际不可能同时存在后用 `lockdep_set_novalidate_class` 或调整设计；
- **回调导致实际顺序受限但图上看不出来**：例如回调约定"调用时不得持锁"，但图上无法表达，需要 `lockdep_assert_not_held()` 或文档/代码结构约束；
- **`complete()`/`wait_for_completion()` 一类隐式同步**：lockdep 通过专门的 `lock_acquire(..., &complete->wait.lock.dep_map, ...)` 记录 completion 上的获取，从而把"complete 先于 wait 返回"建模成依赖；不展开会误以为缺少边；
- **误报消解原则**：先确认是真死锁，再考虑注解。给锁dep 加 `lockdep_off()` 前必须问："如果运行时真的按堆栈交错两条路径，会不会死锁？" 如果会，注解只是掩盖 bug；`lockdep_off()` 区段内如果睡眠调度到别的任务，lockdep 的状态会错乱，所以只允许在极短、不睡眠的代码段用。

## Overhead and Debugging Workflow

- **开销**：`CONFIG_PROVE_LOCKING` 让每次 `spin_lock`/`mutex_lock` 都进 `__lock_acquire()`；首次新链要查 BFS 和加边（O(N²) 概念上是图规模上的搜索，实际受缓存哈希和 `LOCKDEP_CHAINS` 限制）；`CONFIG_LOCK_STAT` 还会记录每个锁类的等待时间与持有时间（`/proc/lockdep_stats`、`/proc/lock_stat`）。生产环境用 `prove_locking=0` 可只保留持锁栈记录但关闭检查；压测排障内核建议打开 `PROVE_LOCKING + DEBUG_LOCK_ALLOC + LOCK_STAT`；
- **sysfs/proc**：`/proc/lockdep` 列出所有锁类及其 `usage_mask`、`name`；`/proc/lockdep_chains` 列出依赖链缓存；`/proc/lockdep_stats` 给出 `lock-classes`、`direct dependencies`、`dependency chains`、`MAX_LOCKDEP_*` 使用率，如果 `chain lookup misses` 持续增长说明缓存命中差，会变慢；
- **触发检测的工作流**：
  1. 打开 `CONFIG_PROVE_LOCKING`、`CONFIG_DEBUG_LOCK_ALLOC`、`CONFIG_DEBUG_ATOMIC_SLEEP`、`CONFIG_DEBUG_SPINLOCK` 做压力测试或 syzkaller；
  2. 收集 dmesg 中第一条 splat（第一条通常最干净，后续可能因 `debug_locks=0` 被静默，也可能由第一处 bug 连锁引发）；
  3. 按锁名找到结构体和初始化点，按依赖链的 `ip` 找历史路径，按本次栈找当前路径；
  4. 用 `addr2line -e vmlinux <ip>` 或 `scripts/decode_stacktrace.sh` 把 `symbol+offset` 还原为源码行；
  5. 修复锁顺序，或对确认误报的场景使用最小注解并写清注释原因；
  6. 回归时检查是否引入新的 `inconsistent lock state`（如把 spinlock 改成 `_irqsave` 后忘记同步修改所有获取点）。

- **用户态对照**：lockdep 只在内核。用户态可用 ThreadSanitizer（TSan）检测锁顺序反转/数据竞争，或 `helgrind`（Valgrind）建模 pthread 锁顺序；它们同样不保证完备，结论要结合代码审查。
- **最小化压力**：把 `DEBUG_LOCKDEP=y` 打开可在启动时跑自检（检测 lockdep 自身哈希/链表一致性），对怀疑 lockdep 误报的情况有用；`lockdep_selftest` 参数在部分配置下可做运行时自检。

## Links

- [Lock 总览](/docs/CS/OS/Linux/Lock/README.md)
- [spinlock](/docs/CS/OS/Linux/Lock/spinlock.md)
- [mutex 与 rt_mutex](/docs/CS/OS/Linux/Lock/mutex.md)
- [原子操作](/docs/CS/OS/Linux/Lock/atomic.md)
- [调试与追踪](/docs/CS/OS/Linux/Tools/Debug.md)

## References

1. [Linux 7.2.7 kernel/locking/lockdep.c](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/kernel/locking/lockdep.c?h=v7.2.7)
2. [Linux 7.2.7 include/linux/lockdep.h](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/include/linux/lockdep.h?h=v7.2.7)
3. [Linux 7.2.7 include/linux/lockdep_types.h](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/include/linux/lockdep_types.h?h=v7.2.7)
4. [Linux 7.2.7 kernel/locking/lockdep_states.h](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/kernel/locking/lockdep_states.h?h=v7.2.7)
5. [Lock validation kernel docs](https://www.kernel.org/doc/html/latest/locking/lockdep-design.html)