## Introduction

版本基线 **v7.2.7**。

mutex 只能"一个持锁者"，也要求解锁者必须是加锁者。内核还需要两类更通用的睡眠同步原语：

- **信号量（semaphore）**：计数型资源信号量，允许 N 个持有者；**没有 owner 概念**，所以 `up()` 可以在另一个线程甚至中断上下文调用，`down_trylock()` 也可以在中断里用；
- **完成量（completion）**：不是"锁"，而是一个**事件通知计数器**——一方 `complete()` 表示"某件事做完了"，另一方 `wait_for_completion*()` 等这个计数变为非零（或 `complete_all()` 永久置位）。

二者都基于**睡眠等待**，不能用 `spinlock`，也不能在原子上下文（中断、软中断、持 spinlock）里调用 `down()` 或 `wait_for_completion()`。源码在 `kernel/locking/semaphore.c`、`kernel/sched/completion.c`，头文件 `include/linux/semaphore.h`、`include/linux/completion.h`。本页把二者放在一起讲，是因为它们共享同一个设计套路：**一把短临界区自旋锁 + 一条等待链表 + "检查条件 → 解锁 → 睡眠 → 重锁复查"循环**；读懂它们，就理解了 [mutex](/docs/CS/OS/Linux/Lock/mutex.md) 和 [等待队列](/docs/CS/OS/Linux/Lock/waitqueue.md) 之外的两个变体。

<div style="text-align: center;">

![信号量与完成量](../img/linux-semaphore.svg)

</div>

<p style="text-align: center;">图 1. 信号量与完成量：左卡是 `down()`/`up()` 主路径——拿 sem->lock，count>0 直接递减，否则在 first_waiter 链上挂信号量等待项后睡；中卡是 completion 的 `done`/`complete()`/`wait_for_completion()` 与 swait 队列；右卡对照二者与 mutex 的适用边界，下方列出快速判断。</p>

## Data Model: Count, Raw Spinlock and Custom Waiter List

`include/linux/semaphore.h` 中的结构体：

```c
struct semaphore {
	raw_spinlock_t		lock;
	unsigned int		count;
	struct semaphore_waiter *first_waiter;

#ifdef CONFIG_DETECT_HUNG_TASK_BLOCKER
	unsigned long		last_holder;
#endif
};
```

- **`lock` 是 `raw_spinlock_t`**：信号量常用于调度器、RCU、电源管理等核心子系统，这些路径不能被普通 spinlock 的 lockdep/debug 逻辑插桩干扰，因此用 raw 版本；
- **`count` 是无符号计数**：`count > 0` 表示还有可用资源，`down()` 执行 `count--`；`count == 0` 时再有 `down()` 就必须睡。`up()` 时若有等待者就直接把资源"移交给"第一个等待者（不增加 count），否则 `count++`；
- **`first_waiter` 不是 `wait_queue_head_t`**：每个等待任务在栈上有一个 `struct semaphore_waiter { struct list_head list; struct task_struct *task; bool up; }`，`first_waiter` 指向队首，其 `list` 作为链表头串起其余等待项。`up()` 精确地摘掉队首、把 `waiter->up = true` 并唤醒其任务——**FIFO、只唤醒一个、没有惊群**，比通用等待队列更轻；
- **`CONFIG_DETECT_HUNG_TASK_BLOCKER` 下的 `last_holder`**：记录最后一次成功 `down()` 的 CPU 编号（`hung_task_sem_set_holder`），当任务长期 D 状态时，hung task 检测器可以打印"该信号量由哪个 CPU 持有过"，辅助定位哪个代码路径忘了 `up()`。这只在调试用内核里增加字段。

`DEFINE_SEMAPHORE(name, n)` 静态初始化计数为 `n`；动态用 `sema_init(sem, val)`。初始值就是"同时允许的最大持有者数"：`1` 是互斥（binary semaphore），`N` 是 N 个资源槽位（如设备队列深度、限制并发 I/O 数量）。注意信号量计数**没有上限**，错误的多次 `up()` 不会立刻报错，可能把并发限制悄悄放宽——这也是优先用 mutex 做互斥的原因之一。

## Down Path: down, down_interruptible, down_killable, down_timeout, down_trylock

`down()` 系列入口都在 `sem->lock` 下检查 `count`，有资源就 `__sem_acquire()`（`count--` 并记录 holder），没有则进入 `__down_common()`。源码中 `down_trylock()` 的注释特别提醒返回值方向容易记反：

```c
int __sched down_trylock(struct semaphore *sem)
{
	unsigned long flags;
	int count;

	raw_spin_lock_irqsave(&sem->lock, flags);
	count = sem->count - 1;
	if (likely(count >= 0))
		__sem_acquire(sem);
	raw_spin_unlock_irqrestore(&sem->lock, flags);

	return (count < 0);
}
EXPORT_SYMBOL(down_trylock);
```

**`down_trylock()` 成功返回 0，失败返回 1**——与 `spin_trylock()`（成功非 0）和 `mutex_trylock()`（成功返回 1）相反，从 mutex/spinlock 改写代码时最容易踩这个坑。

各变体的区别只在等待状态与超时：

| 函数 | 可中断 | 超时 | 失败返回 | 适用场景 |
| :-- | :-- | :-- | :-- | :-- |
| `down()` | 不可中断（D 状态） | 无 | 不返回 | 内核关键路径，必须拿到；已不推荐在驱动新代码中使用 |
| `down_interruptible()` | `TASK_INTERRUPTIBLE` | 无 | 被信号打断返回 `-EINTR` | 用户态系统调用路径，允许 Ctrl-C 退出 |
| `down_killable()` | 仅 `fatal_signal_pending` 唤醒 | 无 | 被 kill 返回 `-EINTR` | 不响应普通信号但可被 SIGKILL 终止 |
| `down_timeout()` | 不可中断 | `timeout` jiffies | 超时返回 `-ETIME` | 定时等待；返回值与 `wait_for_completion_timeout`（返回剩余时间）不同 |
| `down_trylock()` | 不睡眠 | — | 失败返回 `1` | 中断上下文、原子上下文或"有就拿，没有就换路径" |

用 `down_interruptible()` 成功返回 0，失败返回 `-EINTR`，调用者要么重试要么释放已持有的资源退出；**拿到信号量后**如果拿到返回值非 0，绝对不能执行 `up()`，否则计数错乱。等待循环里任务状态的设置、信号检查、超时检查顺序见下节。

## The Wait Loop: ___down_common and up

`___down_common()` 是 `down_interruptible/killable/timeout` 共用的慢路径核心：

```c
static inline int __sched ___down_common(struct semaphore *sem, long state,
								long timeout)
{
	struct semaphore_waiter waiter, *first;

	first = sem->first_waiter;
	if (first) {
		list_add_tail(&waiter.list, &first->list);
	} else {
		INIT_LIST_HEAD(&waiter.list);
		sem->first_waiter = &waiter;
	}
	waiter.task = current;
	waiter.up = false;

	for (;;) {
		if (signal_pending_state(state, current))
			goto interrupted;
		if (unlikely(timeout <= 0))
			goto timed_out;
		__set_current_state(state);
		raw_spin_unlock_irq(&sem->lock);
		timeout = schedule_timeout(timeout);
		raw_spin_lock_irq(&sem->lock);
		if (waiter.up) {
			hung_task_sem_set_holder(sem);
			return 0;
		}
	}

 timed_out:
	sem_del_waiter(sem, &waiter);
	return -ETIME;

 interrupted:
	sem_del_waiter(sem, &waiter);
	return -EINTR;
}
```

要点：

- **先入队，再解锁睡眠**，并且睡眠前后都持有 `sem->lock`——检查 `count` 与入队在同一个临界区里完成，所以不会丢唤醒；
- 被唤醒后重新拿锁，看到 `waiter.up == true` 才返回 0；这个 `up` 是唤醒者（`__up()`）在持锁时置的，表示"资源已经直接移交给你"，**不需要再 `count--`**；
- 如果提前有信号或超时，走 `sem_del_waiter()` 从链表摘掉自身；若此时 `up()` 已经把自己摘走并置 `up=true`，`schedule_timeout` 返回后会重新拿锁再检查 `waiter.up`，**拿到资源就成功，不会因为"正好超时/有信号"而丢掉一次 `up()` 的移交**（退出前检查 `waiter.up` 的惯例）；
- **不能把等待项留到栈外**：`waiter` 是栈变量，返回前必须保证它不在任何链表上；`sem_del_waiter` 与 `up()` 里的摘除都在锁内完成，确保没有其它 CPU 还会碰它。

唤醒侧 `up()` 的最后一步用 `wake_q` 延迟唤醒：

```
up()
  raw_spin_lock_irqsave(&sem->lock)
  hung_task_sem_clear_if_holder(sem)
  if (!sem->first_waiter) sem->count++
  else __up(sem, &wake_q)          // 摘队首 → waiter->up = true → wake_q_add
  raw_spin_unlock_irqrestore
  wake_up_q(&wake_q)               // 锁外调用调度器
```

**为什么不在持 `sem->lock` 时直接 `wake_up_process()`**：唤醒会碰调度器的 runqueue 锁，若在持信号量锁时调用，会形成"sem->lock → rq->lock"的锁嵌套；而另一条路径可能持有 rq 锁再等 `sem->lock`，导致无关的锁dep 依赖甚至死锁。`wake_q` 先攒任务、解锁后统一唤醒，是内核里（信号量、futex、waitqueue）通用的延迟唤醒模式。

**为什么 `up()` 可以在中断上下文**：它只做 `raw_spin_lock_irqsave`（关本地中断）和 `wake_q_add`，不睡眠、不申请内存；`__up` 摘链表的操作也在锁内完成。但 `down()` 的所有睡眠变体都不能在中断上下文调用——中断里只能用 `down_trylock()`。

## Completion: done, complete, complete_all and swait

`struct completion` 只有两个字段：

```c
struct completion {
	unsigned int done;
	struct swait_queue_head wait;
};
```

- **`done`** 是完成计数，`0` 表示尚未完成；
- **`wait` 是 `swait_queue_head`（简单等待队列）**，不是普通 `wait_queue_head_t`：completion 的等待者只关心"被唤醒并从队列摘除"，没有唤醒回调、没有排他标记，因此用更轻的 swait（spinlock 保护的简单链表）而不是通用 waitqueue，节省结构体与唤醒路径开销。

`complete()` → `complete_with_flags(x, 0)`：

```c
static void complete_with_flags(struct completion *x, int wake_flags)
{
	unsigned long flags;

	raw_spin_lock_irqsave(&x->wait.lock, flags);

	if (x->done != UINT_MAX)
		x->done++;
	swake_up_locked(&x->wait, wake_flags);
	raw_spin_unlock_irqrestore(&x->wait.lock, flags);
}
```

- **每次 `complete()` 让 `done` 加 1 并唤醒一个等待者**；因此连续两次 `complete()` 可以在没有等待者时"存下"两次完成事件，之后两个等待者依次被唤醒且不等（`done` 递减到 0 之前都能立即通过）；
- **`complete_all()` 把 `done` 设为 `UINT_MAX` 并唤醒全部等待者**：之后每个 `wait_for_completion*()` 都立即看到 `done != 0` 通过，达到"永久完成"的效果。源码注释明确要求：**若要复用该 completion，必须调用 `reinit_completion()`（只把 `done` 置 0）**，并且要确保所有被唤醒的等待者已经退出后再重置，否则会丢唤醒或重复递减；
- `complete_on_current_cpu()` 传 `WF_CURRENT_CPU` 提示唤醒者在当前 CPU 上运行等待者（减少跨核迁移，常用于 CPU 热插拔/亲和性相关路径），是 7.2.7 提供的变体。

等待侧 `do_wait_for_common()`（节选）：

```c
	...
		timeout = action(timeout);
		raw_spin_lock_irq(&x->wait.lock);
	} while (!x->done && timeout);
	__finish_swait(&x->wait, &wait);
	if (!x->done)
		return timeout;
	...
	if (x->done != UINT_MAX)
		x->done--;
	return timeout ?: 1;
```

- 持有 `x->wait.lock` 调用 `do_wait_for_common()`，**`done != 0` 时直接跳过等待**并递减 `done`（`UINT_MAX` 除外），返回剩余时间（若无超时则为 1 表示成功；有超时时返回剩余 jiffies，0 表示超时）；
- 只有 `done == 0` 且没有超时才挂入 swait 并 `schedule_timeout`；
- 返回值约定：`wait_for_completion()` 无返回值；`wait_for_completion_timeout()` 返回剩余 jiffies，**0 表示超时**；`wait_for_completion_interruptible()` 返回 `-ERESTARTSYS` 或 0。

**使用模式**：

```c
/* 初始化 */
DECLARE_COMPLETION(comp);            /* 静态 */
init_completion(&comp);               /* 动态；栈上用 DECLARE_COMPLETION_ONSTACK */

/* 等待方（可多个） */
wait_for_completion(&comp);           /* 等一次 complete() */
wait_for_completion_interruptible(&comp);

/* 完成方（通常只做一次的初始化代码） */
do_init();
complete(&comp);                      /* 或 complete_all(&comp)，最后一道工序用 */
```

- **一个 completion 适合"一次性事件"**：驱动 probe 等硬件 ready、线程创建后等 init 完成、电源管理等待所有子设备 suspend；
- **不要用 completion 实现生产者-消费者循环**：`complete()`/`wait` 配对一次后就结束，循环场景用信号量或 kfifo/waitqueue；
- **`complete_all()` 之后不清零**：后续 wait 立即返回，若这是一次性的广播（所有等待者都该开始干活），这正是所需；若需要下一轮，再 `reinit_completion()`。

## Completion vs Semaphore vs Mutex vs waitqueue

| 维度 | mutex | semaphore | completion | waitqueue |
| :-- | :-- | :-- | :-- | :-- |
| 本质 | 互斥所有权 | 计数资源 | 一次/多次事件完成计数 | 条件等待回调 |
| 所有者 | 有，谁锁谁解 | 无，任何人可 `up()` | 无 | 无 |
| 等待者数量 | 1 | N（由初始 count 决定） | 1（complete）或全部（complete_all） | 任意，条件由调用者定义 |
| 中断上下文 | 不能 `lock`/`unlock` | `up()`/`down_trylock()` 可以 | `complete()` 可以 | `wake_up()` 可以 |
| 优先级继承 | rt_mutex 支持 | 不支持，有优先级反转风险 | 不适用 | 不适用 |
| 典型用途 | 短临界区互斥 | 资源池、并发限流、跨上下文通知 | probe/初始化/一次事件同步 | 等缓冲区非空、等状态变化 |

一个容易混淆的点：**`struct completion` 内部用 `swait`，但信号量不用 waitqueue**。原因是信号量需要在 `up()` 时"直接移交资源给队首"——`waiter.up` 必须在 `sem->lock` 下与摘队首原子完成；通用 waitqueue 的唤醒回调机制在这里既要额外判重又要处理惊群，改造成专用链表更简单也更快。而 waitqueue 胜在支持"条件 + 回调"，适合不知何时、因何条件唤醒的复杂场景（见 [waitqueue](/docs/CS/OS/Linux/Lock/waitqueue.md)）。

## Observation and Debugging

- **sleep 卡死（D 状态）**：`cat /proc/<pid>/stack` 或 `echo t > /proc/sysrq-trigger` 看内核栈是否停在 `down`/`___down_common`/`schedule_timeout`；配合 `CONFIG_DETECT_HUNG_TASK_BLOCKER` 的 `last_holder` 确认最后一次持有该信号量的 CPU；
- **信号量泄漏**：多次 `down()` 正常但任务永不返回，先看是否漏 `up()` 或错误分支提前返回；`down_interruptible()` 返回 `-EINTR` 时若误以为自己持有而调用 `up()`，会让 count 偏差一——检查每个 `goto err` 路径；
- **`down_trylock()` 返回值接反**：代码里把 `if (!down_trylock(&sem))` 当作"失败"处理，是最常见的笔误，对照源码注释确认 `0 = 成功`；
- **lockdep**：`down()` 与 `up()` 必须成对且不能从错误上下文（如已持某锁）调用；信号量之间的锁顺序依赖由 lockdep 在 `down` 时记录并在环路时报 `possible circular locking dependency`；
- **completion 复用**：`complete_all()` 之后直接拿同一个 completion 进入下一轮而不 `reinit_completion()`，等待者会立刻返回，表现为"同步失效"；同时注释警告 `completion_done()` 在 `complete_all()` 之后恒为真，不能用来判断"是否还有等待者"；
- **`complete()` 与 `complete_all()` 选择**：只有一个等待者用 `complete()`；多个等待者且只需唤醒一次全部（例如广播设备上线），用 `complete_all()`，否则 N 个等待者里只有一个能继续，其余会永远睡下去；
- **语义 vs 性能**：需要保护临界区用 mutex（可睡眠且带调试）；需要限制并发数（`max_active`、信号量初值 N）用信号量；需要"通知事件发生"用 completion，不要用信号量模拟（虽然 `up/down` 初值语义上能工作，但没有 `complete_all()` 的单次广播，且计数可被误增）。

## Links

- [Lock 总览](/docs/CS/OS/Linux/Lock/README.md)
- [mutex 与 rt_mutex](/docs/CS/OS/Linux/Lock/mutex.md)
- [等待队列](/docs/CS/OS/Linux/Lock/waitqueue.md)
- [原子操作](/docs/CS/OS/Linux/Lock/atomic.md)
- [调度器](/docs/CS/OS/Linux/proc/fair.md)

## References

1. [Linux 7.2.7 kernel/locking/semaphore.c](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/kernel/locking/semaphore.c?h=v7.2.7)
2. [Linux 7.2.7 include/linux/semaphore.h](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/include/linux/semaphore.h?h=v7.2.7)
3. [Linux 7.2.7 kernel/sched/completion.c](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/kernel/sched/completion.c?h=v7.2.7)
4. [Linux 7.2.7 include/linux/completion.h](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/include/linux/completion.h?h=v7.2.7)
5. [Completion kernel docs](https://www.kernel.org/doc/html/latest/scheduler/completion.html)