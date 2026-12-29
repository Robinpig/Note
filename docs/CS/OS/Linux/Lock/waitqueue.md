## Introduction

版本基线 **v7.2.7**。

**等待队列（wait queue）解决的是"条件暂时不满足时，让任务睡眠；条件满足后，把任务叫醒"**。它和自旋锁/mutex 解决的不是同一个问题：锁回答"现在能不能进临界区"，等待队列回答"进不去/没数据时，我该在哪里睡、谁来叫我"。

几乎所有会阻塞的内核路径最后都会落到等待队列上：`read()` 等 socket 数据、`epoll_wait()` 等就绪事件、`futex` 竞争、块层等 I/O 完成、NAPI 收包、`wait_for_completion()`、`msleep()`、驱动等硬件状态位。把这些场景抽象掉，内核面对的只有三件事：

- **等待者**：把 `wait_queue_entry` 挂到队列，设置自己的任务状态，然后调用 `schedule()` 让出 CPU；
- **队列头（`wait_queue_head`）**：一把自旋锁加一条双向链表，用来保护挂链/摘链以及"检查条件"的临界区；
- **唤醒者**：条件变化后遍历队列，调用每个 entry 的回调函数（通常是 `default_wake_function` → `try_to_wake_up()`），把目标任务重新放回运行队列。

<div style="text-align: center;">

![等待队列机制](../img/linux-waitqueue.svg)

</div>

<p style="text-align: center;">图 1. 等待队列机制：左边等待者入队后检查条件并睡眠，中间是 head 与 entry 的数据结构，右边唤醒者遍历链表按普通/独占规则回调；底部是三条最常踩的边界。</p>

## Data Structures and Flags

等待队列的全部状态都在两个结构里（`include/linux/wait.h`）：

```c
struct wait_queue_entry {
	unsigned int		flags;
	void			*private;
	wait_queue_func_t	func;
	struct list_head	entry;
};

struct wait_queue_head {
	spinlock_t		lock;
	struct list_head	head;
};
typedef struct wait_queue_head wait_queue_head_t;
```

`wait_queue_head` 只是一把自旋锁加链表头；真正的行为在那条链表上的每个 **entry** 里：

- `private`：通常指向等待的 `task_struct`，也可以放任意自定义对象；
- `func`：唤醒时被调用的回调，标准等待者用 `default_wake_function`，自定义等待者用 `init_waitqueue_func_entry()` 替换；
- `flags`：控制唤醒语义。`WQ_FLAG_EXCLUSIVE` 表示独占等待，`WQ_FLAG_WOKEN` 记录已被唤醒过，`WQ_FLAG_DONE`、`WQ_FLAG_PRIORITY`、`WQ_FLAG_CUSTOM` 供特殊队列使用。

默认初始化宏 `DECLARE_WAITQUEUE(name, tsk)` 会把 `private` 设为该任务、`func` 设为 `default_wake_function`、`flags` 置零。`init_wait_entry()` 则把 `func` 换成 `autoremove_wake_function`——它在成功唤醒后会把 entry 自己从链表摘掉，适合"只等一次"的写法。

## Waiter Path: Add, Check, Sleep, Finish

一个标准等待者不是"挂上去就睡"，而是"入队 → 再检查条件 → 必要时睡 → 醒来清理"。以最常用的睡眠等待为例：

```c
void
prepare_to_wait(struct wait_queue_head *wq_head, struct wait_queue_entry *wq_entry, int state)
{
	unsigned long flags;

	wq_entry->flags &= ~WQ_FLAG_EXCLUSIVE;
	spin_lock_irqsave(&wq_head->lock, flags);
	if (list_empty(&wq_entry->entry))
		__add_wait_queue(wq_head, wq_entry);
	set_current_state(state);
	spin_unlock_irqrestore(&wq_head->lock, flags);
}
```

注意顺序：**先加锁入队，再 `set_current_state(state)`，最后才解锁**。注释里专门解释了为什么不能用相反顺序——自旋锁释放只有半透膜般的屏障语义，若先设状态再入队，唤醒者可能已看到条件是旧的/队列是空的，而等待者还没睡下，造成丢失唤醒（lost wakeup）。`spin_unlock` 加上 `set_current_state()` 内部的内存屏障，保证"入队"和"随后检查条件"两件事不会被编译器/CPU 重排到对方身后。

典型调用模板是：

```c
for (;;) {
	prepare_to_wait(&wq, &wait, TASK_INTERRUPTIBLE);
	if (condition)
		break;
	if (signal_pending(current)) {
		ret = -ERESTARTSYS;
		break;
	}
	schedule();
}
finish_wait(&wq, &wait);
```

`finish_wait()` 负责把当前任务状态改回 `TASK_RUNNING`，并用 `list_empty_careful()` 判断 entry 是否还在链表上；还在就持锁摘除。**即使等待者从未真正睡下、或醒来后发现条件仍不满足，也必须调用 `finish_wait()`**，否则栈上的 `wait_queue_entry` 会留下悬空节点。

### Exclusive Waiter and prepare_to_wait_event

`prepare_to_wait_exclusive()` 与普通版的区别只有两点：置上 `WQ_FLAG_EXCLUSIVE` 标志，并且用 `__add_wait_queue_entry_tail()` **插到队尾**（普通版插队头）。插到队尾是为了让等待更久的任务先被唤醒，避免饥饿。

`prepare_to_wait_event()` 进一步处理信号：它在持锁时检查 `signal_pending_state(state, current)`，若已有待处理信号就把自己从链表摘掉并返回 `-ERESTARTSYS`。源码注释点出一个细微但重要的点：**若一个独占等待者已经被唤醒选中，就不能因为信号而返回失败**，否则它会"消费"掉那个唤醒却没有去拿条件，导致其他等待者错失事件。这里所有操作都在 `wq_head->lock` 下，唤醒者也拿同一把锁，所以"置条件 + 唤醒"与"信号检查 + 摘链"有明确的先后顺序。

## Waker Path: Walk the List and Call Back

唤醒入口从 `wake_up()`、`wake_up_interruptible()`、`wake_up_all()` 这类宏展开到 `__wake_up_common_lock()`：持 `wq_head->lock` 后调用 `__wake_up_common()`，释放锁后返回实际唤醒的独占等待者数量。核心循环（`kernel/sched/wait.c`）：

```c
static int __wake_up_common(struct wait_queue_head *wq_head, unsigned int mode,
			int nr_exclusive, int wake_flags, void *key)
{
	wait_queue_entry_t *curr, *next;

	lockdep_assert_held(&wq_head->lock);

	curr = list_first_entry(&wq_head->head, wait_queue_entry_t, entry);

	if (&curr->entry == &wq_head->head)
		return nr_exclusive;

	list_for_each_entry_safe_from(curr, next, &wq_head->head, entry) {
		unsigned flags = curr->flags;
		int ret;

		ret = curr->func(curr, mode, wake_flags, key);
		if (ret < 0)
			break;
		if (ret && (flags & WQ_FLAG_EXCLUSIVE) && !--nr_exclusive)
			break;
	}

	return nr_exclusive;
}
```

这段短循环包含了三条规则：

1. **普通等待者不会被计数**。`flags & WQ_FLAG_EXCLUSIVE` 为假时，`--nr_exclusive` 不会执行，所以 `wake_up_all()`（`nr_exclusive=0`）会遍历完整条链表；
2. **独占等待者每成功唤醒一个，配额减一**。`wake_up()` 默认 `nr_exclusive=1`：叫醒第一个成功返回的独占等待者后就停，后面的继续睡——这就是"只叫一个消费者"的惊群抑制；
3. **回调返回负数立即停止**。`default_wake_function()` 失败（例如目标任务已经不在等待状态或正在运行）返回负数，避免继续做无用功。

`__wake_up_common_lock()` 的返回值是 `nr_exclusive - remaining`，调用者据此知道"这次叫醒了几个"。唤醒时回调会把目标任务状态改回可运行，并在访问任务状态前执行完整内存屏障；所以等待者一旦从 `schedule()` 返回，看到条件变化是有保证的。

### Sync Wakeup and Special Wakeups

- **`__wake_up_sync_key()` 带 `WF_SYNC`**：唤醒者告诉调度器"我马上就要睡眠/让出 CPU"，希望被唤醒者在当前 CPU 上继续跑，不跨核迁移，避免缓存来回颠簸。典型场景是生产者唤醒消费者后自己立刻去等下一个事件。
- **`__wake_up_locked()` / `__wake_up_locked_key()`**：调用者已经持有 `wq_head->lock` 时使用，避免重复加锁；驱动在持锁修改条件后可直接唤醒。
- **`__wake_up_pollfree()`**：用 `POLLFREE` 唤醒等待者并断言链表已清空，专门处理 `epoll` 注册对象（如被关闭的 socket）与被唤醒者（`epoll` 实例）之间生命周期交叉的问题。
- **`wake_up_process()`**：不经等待队列，直接把某个任务放入运行队列（`try_to_wake_up()`），唤醒队列回调最终也会走到它。

## Where Wait Queues Appear

等待队列不是一个"独立子系统"，而是并发原语的地基。沿着不同子系统看，可以看到同一套模式反复出现：

| 场景 | 队列头在哪 | 等待什么 | 谁唤醒 |
| :-- | :-- | :-- | :-- |
| socket 接收 | `socket->wq.sk_wq` | 接收缓冲区有数据/可写/出错 | 协议栈收包、发送完成 |
| epoll | `eventpoll->wq` | 被监听的 fd 就绪 | 协议栈/文件系统的就绪回调 |
| futex | `futex_hash_bucket` 上的队列 | futex 值变化 | `futex_wake()` |
| 块层 I/O | `request_queue`/`bio` 完成相关队列 | 请求完成 | 中断/软中断/完成队列 |
| NAPI | `napi_struct->wait` | 收包预算耗尽后需要再轮询 | 网卡中断、软中断 |
| 完成量 completion | `struct completion` 内嵌的 swait 队列 | 某个一次性事件发生 | `complete()` / `complete_all()` |
| 驱动状态位 | 驱动自建的 `wait_queue_head_t` | 硬件寄存器状态变化 | 中断处理程序 |

其中完成量与等待队列思路相同但更轻量：`include/linux/swait.h` 里的 **swait（simple wait queue）** 只支持一个唤醒者语义、没有 exclusivity 计数，适合"一次性事件"如 `complete()`，可减少链表遍历与锁竞争。

## Variants and API Selection

按需求选 API，不要所有场景都手写 `prepare_to_wait` 循环：

| 需求 | 推荐 API | 特点 |
| :-- | :-- | :-- |
| 等待某个条件，可被信号打断 | `wait_event_interruptible(wq, cond)` | 最常见的用户态可感知等待 |
| 不可被信号打断的内核等待 | `wait_event(wq, cond)` | 仅 `TASK_UNINTERRUPTIBLE` |
| 设备关闭/卸载时要能被杀死 | `wait_event_killable(wq, cond)` | 只响应致命信号 |
| 只叫一个等待者（互斥/消费者） | `wait_event_interruptible_exclusive` | 标记 `WQ_FLAG_EXCLUSIVE` |
| 等一次性事件 | `wait_for_completion()` | 基于 swait，不可打断/可打断变体齐全 |
| 只等一小段时间 | `wait_event_timeout()` / `wait_event_interruptible_timeout()` | 返回剩余 jiffies，0 表示超时 |
| 自己控制睡眠 | `prepare_to_wait_event()` + `schedule()` | 复杂多条件、循环重查时用 |

## Memory Ordering and Locking Rules

等待队列的 bug 十有八九出在**顺序**上，而不是 API 用错。几条硬规则：

1. **改条件与 `wake_up` 必须在同一把锁下（通常是队列头的锁或在 `wq_head->lock` 保护下）**。若条件在锁外改、唤醒在锁内做，等待者可能在"检查条件为假"与"进入 `schedule()`"之间错过唤醒。
2. **`waitqueue_active()` 是无锁检查**，只能在持有 `wq_head->lock` 时用，或按注释在 `set_current_state()` 之后补 `smp_mb()` 再用，否则可能看到空链表而等待者还没看到条件。
3. **entry 通常放在栈上**：函数返回前必须用 `finish_wait()` 摘除；不要用 `kfree` 释放仍在队列上的 `entry`，也不要跨函数长期保存栈变量地址。
4. **不要重复入队**：`list_empty(&wq_entry->entry)` 的判断就是防止同一个 entry 被插入两次，自己封装时同样需要先检查。
5. **`schedule()` 前任务状态必须是 `TASK_INTERRUPTIBLE`/`TASK_UNINTERRUPTIBLE` 之一**；若已经是 `TASK_RUNNING`，`schedule()` 不会睡眠，循环会空转。
6. **唤醒不是条件成立的证明**：多核上可能被其他任务先拿走了条件、可能被信号唤醒、也可能发生虚假唤醒。所有等待模板都写成 `while (!cond)` 或 `for (;;)` 循环，而不是 `if`。

## Observability and Debugging

排查"某个线程为什么一直睡"或"为什么唤醒后没跑"，可以从这几处入手：

- **`/proc/<pid>/task/<tid>/wchan`** 或 `cat /proc/<pid>/stack`：看任务当前阻塞在哪个内核栈/等待点；
- **`echo 1 > /proc/sys/kernel/sched_schedstats`** 后看 `/proc/sched_debug`、`/proc/<pid>/sched`：看任务睡眠次数、等待时间、运行队列延迟；
- **`crash` / `drgn`**：直接读 `task_struct->state`、`wq_head->head` 链表、`wait_queue_entry->private`，确认挂的是谁；
- **lockdep**：若加锁顺序不对（例如持 `wq_head->lock` 时又拿别的锁，而另一路径反序），会报可能的循环锁序；
- **`/sys/kernel/debug/sched/debug`**：看 CPU 运行队列上的任务分布，判断唤醒后是否发生了跨核迁移或饥饿。

一个典型案例：某服务 CPU 不满但延迟飙高，`wchan` 显示大量线程停在 `ep_poll`，进一步看 `sched_debug` 发现线程"睡眠次数很少、等待时间很短"，说明不是没被唤醒，而是被唤醒后排在长运行队列后面——这时该查的是调度与 CPU 配额，而不是等待队列本身。

## Links

- [锁与同步总览](/docs/CS/OS/Linux/Lock/README.md)
- [spinlock](/docs/CS/OS/Linux/Lock/spinlock.md)
- [mutex](/docs/CS/OS/Linux/Lock/mutex.md)
- [semaphore / completion](/docs/CS/OS/Linux/Lock/semaphore.md)
- [futex](/docs/CS/OS/Linux/Lock/futex.md)
- [epoll](/docs/CS/OS/Linux/IO/epoll.md)

## References

1. [Linux 7.2.7 include/linux/wait.h](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/include/linux/wait.h?h=v7.2.7)
2. [Linux 7.2.7 kernel/sched/wait.c](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/kernel/sched/wait.c?h=v7.2.7)
3. [Linux 7.2.7 include/linux/swait.h](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/include/linux/swait.h?h=v7.2.7)
4. [Linux 7.2.7 kernel/sched/swait.c](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/kernel/sched/swait.c?h=v7.2.7)
