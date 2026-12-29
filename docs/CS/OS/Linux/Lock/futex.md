## Introduction

版本基线 **v7.2.7**。

**futex（Fast Userspace muTEX）是"用户态快路径 + 内核慢路径"的同步接口**。锁字（一个 32 位用户内存）在无竞争时由用户态原子指令直接改，**完全不进内核**；只有当任务发现锁被占用、需要睡眠等待时，才调用 `futex(FUTEX_WAIT, uaddr, expected)` 陷入内核，由内核把任务挂到以 `(mm/文件, 地址)` 为键的哈希队列上。解锁方同样先改用户锁字，再视情况调用 `FUTEX_WAKE` 唤醒等待者。

这种分工让 pthread mutex/cond、Java 的 `Parker`/AQS、Go 的 `sync.Mutex` 慢路径、Rust 标准库锁，都能在**无竞争时零系统调用**，在**有竞争时才付出内核切换成本**。7.2.7 的 futex 核心实现在 `kernel/futex/`（`core.c`、`waitwake.c`、`requeue.c`、`pi.c`），用户态常量在 `include/uapi/linux/futex.h`。它与 [等待队列](/docs/CS/OS/Linux/Lock/waitqueue.md) 共享睡眠/唤醒思想，但**不用通用 wait_queue**，而是为每个哈希桶维护一把自旋锁和一条优先级排序的 `plist`。

<div style="text-align: center;">

![futex 快慢路径](../img/linux-futex.svg)

</div>

<p style="text-align: center;">图 1. futex 快慢路径：左列是 glibc mutex 的三态用户态协议，中列是内核按 key 找哈希桶、校验锁字后挂队列睡眠的路径，右列是 bitset、requeue、PI 三个关键变体；下方说明检查顺序如何保证不丢唤醒。</p>

## Data Model: User Word, Key and Hash Bucket

futex 的对象分为用户态与内核态两半：

- **用户态 futex 字**：32 位整数（`uaddr` 指向），语义由用户态协议定义——pthread mutex 用 `0/1/2`，condvar 用序列号，PI mutex 用 `(owner TID | flags)`；内核只做"比较期望值 → 等待/唤醒"，不解释值含义；
- **内核侧键 `union futex_key`**：由 `get_futex_key(uaddr, flags, &key, rw)` 生成。**私有 futex**（`FUTEX_PRIVATE_FLAG`）用当前 `mm` + 虚拟地址标识，只能在本进程（或共享同一 mm 的线程组）内匹配；**共享 futex** 用映射文件的 `inode` + 文件内偏移标识，因此可以跨进程匹配同一块共享内存。`rw` 参数决定遇到 COW 页时是否要求写权限（`FUTEX_WRITE`）。

哈希桶与等待项定义在 `kernel/futex/futex.h`：

```c
struct futex_hash_bucket {
	atomic_t waiters;
	spinlock_t lock;
	struct plist_head chain;
} ____cacheline_aligned_in_smp;

struct futex_q {
	struct plist_node list;
	struct task_struct *task;
	spinlock_t *lock_ptr;
	futex_wake_fn *wake;
	void *wake_data;
	union futex_key key;
	struct futex_pi_state *pi_state;
	struct rt_mutex_waiter *rt_waiter;
	union futex_key *requeue_pi_key;
	u32 bitset;
	atomic_t requeue_state;
	struct futex_private_hash *drop_fph;
	...
} __randomize_layout;
```

要点：

- **桶是共享的，key 区分对象**：一个桶上可能排着多个不同 futex 字的等待者，`futex_wake()` 要逐个比较 `futex_match(&this->key, &key)`；`waiters` 计数让无等待者时可以直接跳过锁桶；
- **`chain` 是 `plist`（priority list）**：按任务优先级排序，PI futex 与普通 FUTEX_WAIT 共用这个队列结构；
- **每个等待任务一个 `futex_q`**：栈上分配，`wake` 回调可以是普通唤醒 `futex_wake_mark()`、PI 唤醒或 requeue 专用回调；`bitset` 支持位掩码等待；`lock_ptr` 指向自己所在桶的锁，requeue 时用来无锁判断并重试；
- **v7.2.7 的私有哈希**：`struct futex_private_hash` 以及 `CONFIG_FUTEX_PRIVATE_HASH` 允许按 `mm` 建立独立哈希桶数组，`__futex_hash_private()` 用 `jhash2` 对地址与偏移求哈希。大量线程各自使用私有 futex 时，可减少跨进程争用全局 `futex_queues`；默认全局仍按 NUMA 节点分片（`futex_queues[node]`）。

系统调用号/操作码在 `include/uapi/linux/futex.h` 中定义，常用如下：

| 操作 | 作用 |
| :-- | :-- |
| `FUTEX_WAIT` / `FUTEX_WAIT_BITSET` | 若 `*uaddr == expected` 则睡眠，否则立刻返回 `-EWOULDBLOCK`；`WAIT_BITSET` 带位掩码，`CLOCK_REALTIME` 可指定实时时钟超时 |
| `FUTEX_WAKE` / `FUTEX_WAKE_BITSET` | 唤醒最多 `nr_wake` 个匹配（且 bitset 有交集）的等待者，返回实际唤醒数 |
| `FUTEX_REQUEUE` / `FUTEX_CMP_REQUEUE` | 唤醒一部分并把剩余等待者"搬迁"到另一个 futex 字 |
| `FUTEX_WAKE_OP` | 原子地对第二个字做运算并唤醒其等待者，再做一次条件唤醒（用于实现条件变量里的"解锁 + 唤醒"复合操作） |
| `FUTEX_LOCK_PI` / `FUTEX_TRYLOCK_PI` / `FUTEX_UNLOCK_PI` / `FUTEX_LOCK_PI2` | 优先级继承 futex 的加锁、尝试、解锁；`PI2` 支持指定超时时钟 |
| `FUTEX_WAIT_REQUEUE_PI` / `FUTEX_CMP_REQUEUE_PI` | 条件变量等待并原子地 requeue 到 PI mutex |

`FUTEX_PRIVATE_FLAG (128)` 与 `FUTEX_CLOCK_REALTIME (256)` 是命令高位修饰，`FUTEX_CMD_MASK` 把它们剥掉得到基础命令。`futex_waitv` 支持一次等最多 `FUTEX_WAITV_MAX = 128` 个 futex（向量等待）；futex2 的 `FUTEX2_SIZE_*` 目前 `futex_flags_valid()` 只允许 32 位宽度，64 位 futex 尚未实现。

## Fast Path: Userspace Lock Protocol

以 glibc 的 pthread mutex 为例，锁字三态协议：

- **无锁**：`0`。加锁用 `cmpxchg(&lock, 0, 1)`，成功直接返回，没有系统调用；
- **已锁无等待者**：`1`。加锁失败时，用 CAS 尝试把 `1` 改成 `2`（表示"有人等着"）；改成功后才调用 `FUTEX_WAIT(&lock, 2)`，失败则说明锁已释放，重新竞争；
- **已锁有等待者**：`2`。解锁者 `xchg(&lock, 0)` 后若看到旧值 `2`，说明有等待者，调用 `FUTEX_WAKE(&lock, 1)`。

顺序是关键：**"置有等待者 (2)"发生在"进入 `FUTEX_WAIT`"之前**。如果解锁方在等待者置 2 之前就把锁释放成 0，等待者的 CAS(1→2) 会失败并重新尝试获锁，不会睡；如果解锁方在置 2 之后释放，它一定会看到 2 并执行 wake。这个协议保证等待者要么拿到锁，要么自己的等待请求一定能被唤醒方观察到。锁字值完全由用户态定义——内核只比较/等待，不强制三态语义。

## Slow Path: futex_wait_setup and futex_wake

`FUTEX_WAIT` 最终进入 `__futex_wait()` → `futex_wait_setup()`。后者的注释把"不丢唤醒、也不吸收不该吸收的唤醒"讲得最清楚：

```c
	/*
	 * Access the page AFTER the hash-bucket is locked.
	 * Order is important:
	 *
	 *   Userspace waiter: val = var; if (cond(val)) futex_wait(&var, val);
	 *   Userspace waker:  if (cond(var)) { var = new; futex_wake(&var); }
	 *
	 * The basic logical guarantee of a futex is that it blocks ONLY
	 * if cond(var) is known to be true at the time of blocking, for
	 * any cond.  If we locked the hash-bucket after testing *uaddr, that
	 * would open a race condition where we could block indefinitely with
	 * cond(var) false, which would violate the guarantee.
	 *
	 * On the other hand, we insert q and release the hash-bucket only
	 * after testing *uaddr.  This guarantees that futex_wait() will NOT
	 * absorb a wakeup if *uaddr does not match the desired values
	 * while the syscall executes.
	 */
retry:
	ret = get_futex_key(uaddr, flags, &q->key, FUTEX_READ);
	...
	futex_q_lock(q, hb);

	ret = futex_get_value_locked(&uval, uaddr);
	...
	if (uval != val) {
		futex_q_unlock(hb);
		__release(q->lock_ptr);
		return -EWOULDBLOCK;
	}
	...
	if (task == current)
		set_current_state(TASK_INTERRUPTIBLE|TASK_FREEZABLE);
	futex_queue(q, hb, task);
```

完整步骤：

1. `get_futex_key()` 把用户地址转成 key（可能触发页表遍历/COW 处理，失败返回 `-EFAULT`；对齐不对返回 `-EINVAL`）；
2. 按 key 找桶，`futex_q_lock()` 上桶锁；
3. **持桶锁后**用 `futex_get_value_locked()` 读 `*uaddr`：不相等立刻解锁返回 `-EWOULDBLOCK`；相等则设置任务状态并把 `futex_q` 挂进 `hb->chain`（`futex_queue`）；
4. 释放桶锁，进入 `futex_do_wait()`：若有超时则挂 `hrtimer_sleeper`，否则直接 `schedule()`；被唤醒/超时/信号后 `futex_unqueue()`：已经在唤醒时被从队列摘除返回 0；超时且未被唤醒返回 `-ETIMEDOUT`；有信号但未被唤醒且无虚假唤醒则返回 `-ERESTARTSYS`；
5. 释放 key 相关的临时引用，返回用户态。

**为什么不会"吸收"唤醒**：如果 `*uaddr` 在系统调用过程中已经变成别的值（比如锁已释放），等待者持桶锁读到不等，直接返回 `-EWOULDBLOCK`，不会挂队列；之后解锁方的 `FUTEX_WAKE` 即便调用也不会误唤醒一个没打算睡的任务。

唤醒侧 `futex_wake()`：

```c
	if (!futex_hb_waiters_pending(hb))
		return ret;

	spin_lock(&hb->lock);

	plist_for_each_entry_safe(this, next, &hb->chain, list) {
		if (futex_match (&this->key, &key)) {
			if (this->pi_state || this->rt_waiter) {
				ret = -EINVAL;
				break;
			}
			/* Check if one of the bits is set in both bitsets */
			if (!(this->bitset & bitset))
				continue;
			this->wake(&wake_q, this);
			if (++ret >= nr_wake)
				break;
		}
	}

	spin_unlock(&hb->lock);
	wake_up_q(&wake_q);
```

注意：

- **`waiters` 为 0 时直接返回**，避免无意义的桶锁竞争（私有 futex 高频唤醒时的关键优化）；
- 遍历的是**整个桶**，用 `futex_match()` 比较 key；所以不同 futex 字共享桶不互相影响；
- 命中 PI 等待项时普通 `FUTEX_WAKE` 返回 `-EINVAL`——PI futex 必须走 `FUTEX_UNLOCK_PI` 等专用路径，不能在用户态直接 wake；
- 唤醒时把任务加入 `wake_q`，**释放桶锁后**统一 `wake_up_q()`，避免在持锁时调用调度器造成锁等待链拉长（与信号量 `up()` 同样的延迟唤醒设计）。

## Requeue: Moving Waiters Without Waking Them

`FUTEX_REQUEUE / FUTEX_CMP_REQUEUE` 是条件变量避免[惊群](/docs/CS/OS/Linux/proc/thundering_herd.md)的核心：`pthread_cond_broadcast()` 若把等待者全部唤醒，它们会同时抢同一个 mutex，只有一个能拿到，其余又睡回去——白唤醒 N-1 次。`FUTEX_CMP_REQUEUE` 的语义是：

1. 在 `uaddr1` 上最多唤醒 `nr_wake` 个；
2. 把剩余最多 `nr_requeue` 个等待者直接从 `uaddr1` 的等待队列**移到 `uaddr2`**（通常是 mutex 的 futex 字所在队列）；
3. 若给了 `cmpval`，在锁 `uaddr1` 桶后先确认 `*uaddr1 == cmpval`，否则返回 `-EAGAIN`。

这样被唤醒的一个等待者拿到锁并释放时，只需在 mutex 的 futex 上 wake；其余等待者已经在正确的队列上，不用先醒再抢再睡。

`kernel/futex/requeue.c` 的 `futex_requeue()` 还要处理 PI requeue 的特殊约束（源码注释）：

- **`requeue_pi` 要求 `uaddr1 != uaddr2`**（且对共享 futex 要比较转换后的 key，不能只比虚拟地址）；
- **`nr_wake` 必须恰好为 1**：PI 情况下唤醒多个会带来复杂的 rt_mutex 所有权处理，`pthread_cond_signal/broadcast` 都遵守这一约束；被 requeue 的等待者由 `uaddr2` 的 PI unlock 负责唤醒；
- requeue 前 `refill_pi_state_cache()` 预分配 `pi_state`，避免持桶锁时分配内存失败；
- 同时锁两个桶时用 `double_lock_hb()` 按地址顺序加锁，避免与另一个反向 requeue 死锁。

## Priority Inheritance: futex_pi_state and rt_mutex

普通 futex 不关心优先级：高优先级任务等低优先级任务持有的锁，低优先级任务又被中优先级任务抢占，就发生**优先级反转**。`FUTEX_LOCK_PI` 让内核维护 `struct futex_pi_state`：

```c
struct futex_pi_state {
	struct list_head list;
	struct rt_mutex_base pi_mutex;
	struct task_struct *owner;
	refcount_t refcount;
	union futex_key key;
} __randomize_layout;
```

- 用户锁字内记录 owner TID（低 30 位）与标志（`FUTEX_WAITERS`、`FUTEX_OWNER_DIED` 等）；`futex_lock_pi_atomic()` 先在用户态 CAS 拿所有权，失败且发现 owner 正在退出等异常时进入内核慢路径；
- 慢路径把 `pi_state->pi_mutex` 当作一个 `rt_mutex` 代理：`rt_mutex_start_proxy_lock()` 把等待者入队，若需要则通过 `task->pi_lock` 调整 owner 的优先级；解锁走 `__rt_mutex_futex_unlock()`，把锁所有权直接交给最高优先级的等待者，再由 `futex_unlock_pi()` 回写用户锁字并唤醒；
- **死锁检测**：`rt_mutex` 的 PI 链与 `task_struct` 的 `pi_lock` 一起处理循环等待（`FUTEX_LOCK_PI` 返回 `-EDEADLK`，用户锁字会被标成 `OWNER_DIED` 以便恢复）；
- **异常退出**：owner 线程在持锁时 `exit()`，内核沿 `pi_state` 链表清理，把锁字置 `FUTEX_OWNER_DIED` 并唤醒下一个等待者；这就是 **robust futex**（`pthread_mutexattr_setrobust`）的底层机制；
- **glibc 的 `PTHREAD_PRIO_INHERIT`**、实时 Java、RT 中间件常用它；普通非实时服务不必为它付出 rt_mutex 的复杂度。

## Userspace Patterns and Language Runtimes

| 语言/库 | 同步对象 | 与 futex 的关系 |
| :-- | :-- | :-- |
| glibc | pthread mutex / cond / sem | 直接基于 futex；mutex 三态协议、cond 用序列号 + requeue |
| Java | `synchronized`、`LockSupport.park` | HotSpot ObjectMonitor / [Parker](/docs/CS/Java/JDK/Concurrency/Parker.md) 经 pthread mutex+cond 落到 futex |
| Go | `sync.Mutex` 慢路径 | runtime 自研 semaphore 直接调 `futex`；channel 的 `gopark` 不走 futex |
| nginx | `ngx_shmtx_t` | 不走 futex：原子 CAS + 指数退避自旋 + POSIX 信号量睡眠 |
| C++ | `std::mutex` / `condition_variable` | libstdc++ 在 Linux 上用 pthread/futex |
| 用户态工具 | `futex(2)`、`futex_waitv` | 多地址向量等待用于多锁/多事件 |

**向量等待 `futex_waitv`**：最多 128 个 `struct futex_waitv { val, uaddr, flags }`，等其中任意一个 futex 被唤醒或超时。实现里 `futex_wait_multiple_setup()` 先对全部 key 做 `get_futex_key()`（可能睡眠，因此不能先设置任务状态），再统一设置 `TASK_INTERRUPTIBLE` 并逐个入队；注释特别强调不能在持桶锁时睡眠，且私有 futex 重试时不必重复计算 key。Wine/Proton 常用它模拟 Windows 的 WaitForMultipleObjects。

## Observation, Debugging and Performance

- **`strace -e futex`**：看 `FUTEX_WAIT_PRIVATE` / `FUTEX_WAKE_PRIVATE` 的调用频率与参数；大量 WAIT 配少量 WAKE 说明锁竞争重；大量 WAKE 返回 0 说明惊群或无谓唤醒；
- **`perf trace -e futex` / `bpftrace`**：统计每次等待时长（从进入 `futex_wait` 到返回），配合 `off-CPU` 火焰图看锁等待；`bpftrace` 可挂 `futex` tracepoint 或 kprobe `futex_wait`/`futex_wake`；
- **`/proc/<pid>/status` 与 `wchan`**：线程卡在 `futex_wait_queue` / `futex_wait` 时 `wchan` 显示 `futex_wait_queue`；PI 锁卡在 `rt_mutex_wait_proxy_lock`；
- **锁竞争定位**：`perf lock` 子命令（基于 `lock:contention_*` tracepoint，需内核事件）能统计 futex 桶地址、等待时间；用户态可用 `LD_PRELOAD` 记录 pthread mutex 的 `owner` 与等待次数；
- **常见故障**：
  - **活锁/自旋**：用户态 CAS 失败后没有及时睡，或状态协议写错（把 2 改回 0 而没 wake），`strace` 看到无 WAIT 但 CPU 100%；
  - **丢唤醒**：用户态协议在置状态前就检查"是否需要睡"，或解锁方没看到等待标志；顺序一定按"先标有等待者 → 入睡；先改锁字 → 再 wake"；
  - **PI 锁返回 `EDEADLK`**：任务环路等待，检查锁顺序或是否是 owner 线程在持锁时 fork/异常退出；
  - **共享 futex 不生效**：映射地址不同但共享同一文件时 key 相同才能互相唤醒；匿名 `MAP_SHARED` 在两个进程里映射到不同虚拟地址仍需要共享 futex（不能用 `PRIVATE`），且偏移一致。

一个性能案例：8 核服务用 glibc mutex 保护全局计数器，QPS 不升反降。`strace -c` 显示 `FUTEX_WAIT_PRIVATE` 每秒数万次，`perf lock` 显示同一桶等待；改成分片计数器（每 CPU/每线程一个 cacheline 对齐的计数器）后，快路径 CAS 都落在不同缓存行，系统调用几乎消失。**futex 快路径再快，也怕 false sharing 和同一锁字的缓存行弹跳**；把锁拆开比调 `FUTEX_WAKE` 更有效。

## Links

- [Lock 总览](/docs/CS/OS/Linux/Lock/README.md)
- [等待队列](/docs/CS/OS/Linux/Lock/waitqueue.md)
- [原子操作与内存屏障](/docs/CS/OS/Linux/Lock/atomic.md)
- [mutex 与 rt_mutex](/docs/CS/OS/Linux/Lock/mutex.md)
- [pthread](/docs/CS/OS/Linux/proc/pthread.md)
- [惊群与等待队列](/docs/CS/OS/Linux/proc/thundering_herd.md)

## References

1. [Linux 7.2.7 kernel/futex/core.c](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/kernel/futex/core.c?h=v7.2.7)
2. [Linux 7.2.7 kernel/futex/waitwake.c](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/kernel/futex/waitwake.c?h=v7.2.7)
3. [Linux 7.2.7 kernel/futex/requeue.c](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/kernel/futex/requeue.c?h=v7.2.7)
4. [Linux 7.2.7 kernel/futex/pi.c](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/kernel/futex/pi.c?h=v7.2.7)
5. [Linux 7.2.7 include/uapi/linux/futex.h](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/include/uapi/linux/futex.h?h=v7.2.7)
6. [futex(2) man page](https://man7.org/linux/man-pages/man2/futex.2.html)