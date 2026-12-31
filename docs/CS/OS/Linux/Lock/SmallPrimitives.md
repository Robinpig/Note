## Introduction

版本基线 **v7.2.7**。

`Lock/` 目录里那些"大块头"（spinlock / mutex / rwsem / RCU）之外，还有一批**为特定场景量身定做的小原语**：它们要么是为了省内存（把锁塞进一个字的某个 bit）、要么是为了把"关本地中断"这种隐式临界区变成 lockdep 可追踪的对象、要么是为某种极端的读写比做特殊优化。本篇逐个过一遍，重点讲清"它解决了什么、代价是什么、在哪用"。

> seqlock 的源码级细节见 [rwlock / rwsem / seqlock](/docs/CS/OS/Linux/Lock/rwsem.md)；lockdep 死锁检测见 [lockdep](/docs/CS/OS/Linux/Lock/lockdep.md)。

<div style="text-align: center;">

![小原语选型：qrwlock/bit_spin_lock/local_lock/lockref/percpu_rwsem](../img/linux-small-lock.svg)

</div>

<p style="text-align: center;">图 1. 小原语选型：qrwlock/bit_spin_lock/local_lock/lockref/percpu_rwsem：按"是否省空间、能否睡眠、读者/写者代价"给出选型；底部是每种原语的核心代码路径与常见误用。</p>

## qrwlock: Fair Queued Reader-Writer Lock

`rwlock_t` 在现代 x86/arm64 上早已不是经典的自旋读写锁，而是 **qrwlock（queued rwlock）**（`kernel/locking/qrwlock.c` + `include/asm-generic/qrwlock.h` + `include/asm-generic/qrwlock_types.h`）。它把一个 32 位原子字 `cnts` 当作状态机：

- 低位区是**读者计数**（带 `_QR_BIAS` 偏移，使 0 表示未加锁）；
- 高位保留两个特殊位：`_QW_LOCKED`（写者已持有）与 `_QW_WAITING`（有写者在等）。写者加锁就是 `cmpxchg` 把整个字从 `0` 改成 `_QW_LOCKED`；读者快路径则是 `atomic_add_return(_QR_BIAS, &lock->cnts)`——只要结果里没有写者位，说明读者成功叠加上去。

关键不变量（也是纠正"rwlock 必然写饥饿"老说法的地方）：**写者一旦设上 `_QW_WAITING`，新读者就进不了快路径**，必须到等待队列排队（`queued_read_lock_slowpath()`）；写者慢路径 `queued_write_lock_slowpath()` 先把状态置为 `_QW_WAITING`，再等所有当前读者退出，最后拿到 `_QW_LOCKED`。等待者不是简单自旋，而是通过每个 CPU 的 `qrwlock_waiters` 队列挂起并自旋等待，唤醒由锁的持有者沿队列顺序释放——这就是"queued"的含义：避免所有等待者同时抢缓存行，也保证 **FIFO 公平**，读者不能无限挡住写者，写者也不能无限挡住读者。

适用：需要"多个读者或一个写者"语义、且临界区很短、不能睡眠的场景（中断上下文、底半部、per-CPU 或对象内嵌锁）。代价是状态机比 spinlock 复杂、写者要等所有当前读者退出，而且它**不可递归**——读锁里再取读锁没问题，但读者升级写者或写者内再取任何锁都要避免。

## bit_spin_lock: Using a Single Bit as a Lock

`bit_spin_lock(bitnum, addr)`（`include/linux/bit_spinlock.h`）把某个字的某一位当成一把自旋锁：先 `preempt_disable()`，再 `test_and_set_bit_lock()` 抢位，抢不到就 `cpu_relax()` 忙等（带 `cpu_relax()` 的 `while` 循环）。解锁就是 `clear_bit_unlock()` + `preempt_enable()`。它**不持有一把独立的 `spinlock_t`**，所以省内存——代价是没有 ticket/qrwlock 那样的排队结构、竞争激烈时缓存行来回弹，且持锁期间绝不能睡眠（解锁必须由同一 CPU 完成）。

适用：对象多到塞一把完整 spinlock 太浪费、或者对象本身已经是位图的地方，典型是块设备 `buffer_head` 的 `BH_Lock` 位、部分文件系统/内存管理中的位状态。注释自己也提醒："Don't use this unless you really need to: spin_lock() ... are significantly faster." lockdep 通过 `__bitlock(bitnum, addr)` 这个合成 token 给每个 (bit, addr) 一个独立锁类，所以 bit 锁也能被死锁检测覆盖。变体还有 `bit_spin_trylock()`、`bit_spin_is_locked()`。

## local_lock: Turning "Disable Local Interrupts" into a Trackable Lock

`local_lock()` / `local_lock_irq()` / `local_lock_irqsave()`（`include/linux/local_lock.h`）在**非 RT 内核**上基本就是 `preempt_disable()`（或叠加 `local_irq_disable()`），即"标记一段当前 CPU 上的本地临界区"——等价于过去手写 `local_irq_save()`。它的价值在于：

1. **让 lockdep 能追踪**：过去 `local_irq_disable()` 是隐式的、lockdep 看不见；现在用 `local_lock` 包裹后，它有一个 `lockdep_map`，可以参与依赖图，能报出"拿本地锁后又睡眠"之类的错误；
2. **在 `PREEMPT_RT` 下变成真锁**：RT 内核不允许关中断里持锁，于是 `local_lock_t` 在 RT 配置下被实现为 **per-CPU 的 `spinlock_t`**，既保留了"同一 CPU 上互斥"的语义，又不破坏 RT 的抢占性——每个 CPU 的实例互相独立，跨 CPU 不会伪共享。

适用：原本需要 `local_irq_disable()` + `preempt_disable()` 保护的 per-CPU 数据，改成 `local_lock` 既清晰又能被验证。还有 `local_lock_nested_bh()` 变体，对应软中断上下文的本地临界区：在关本地 softirq 的同时获取 per-CPU 锁，防止软中断在自己的临界区里重入。

## lockref: Fusing "Spinlock + Reference Count"

`struct lockref`（`include/linux/lockref.h`）把 `spinlock_t` 和 `int count` 打包（在支持 `CONFIG_ARCH_USE_CMPXCHG_LOCKREF` 且 spinlock ≤ 4 字节时，两者合成一个 64 位的 `lock_count` 用 `cmpxchg` 一次改）。语义是"**引用计数与它的保护锁原子地一起改**"：

- `lockref_get()`：快路径是一个 `CMPXCHG` 循环，读旧值、`count+1`、再写回，**不需要真正拿自旋锁**，避免了在热点上的锁竞争；
- `lockref_put_return()`：计数减一，如果减到 0 或遇到并发修改则走慢路径；
- 慢路径 `lockref_get_not_dead()`/`lockref_put_or_lock()` 才 `spin_lock()` 并自旋重试；
- 还有 `lockref_mark_dead()` 把 "dead" 标志置入计数，防止在对象释放竞态里复活。

适用：引用计数极高、且计数与锁紧密耦合的热点路径，内核里最典型的是 **dcache / 路径查找（namei）**：`dentry->d_lockref` 让路径查找中的 `dget()`/`dput()` 在无竞争时几乎只是几条原子指令。

## percpu_rwsem: Readers Use per-CPU Counters, Writer Touches the Global Lock

`percpu_rw_semaphore`（`kernel/locking/percpu-rwsem.c`）是 `rw_semaphore` 的一个变体，专门优化"**读极多、写极少**"的情形。结构上它含：

- `read_count`：per-CPU 的读者计数数组；
- `block`：写者希望进入排他区时置位，用来阻断读者快路径；
- 内嵌的 `rwsem`（`sem`）和 `rcu_sync`（`rss`）：写者互斥与读者计数同步用。

读者快路径 `__percpu_down_read()` 只是 `preempt_disable()`、对本 CPU 计数器 `__this_cpu_inc()`，再检查 `block` 为 0 就直接 `rcu_read_lock` 返回——**完全无全局锁**。如果 `block` 被置位，读者退到慢路径拿 `sem` 并等待写者完成。写者 `percpu_down_write()` 依次：拿 `rwsem` 排他、置 `block`、用 `synchronize_rcu()` 等所有正在快路径的读者退出、再原子地检查 per-CPU 计数是否全 0；之后才做排他工作；释放时清 `block` 并 `up_write`。因为慢路径读者都挂在 `rwsem` 上，写者的 `synchronize_rcu` 等待也不会漏掉"正在进入快路径的读者"。

适用：读侧频率极高、但又必须能偶尔做排他写的地方，例如 CPU 热插拔（`cpu_hotplug_lock`）、`freeze_super`（文件系统冻结）、cgroup 某些路径。注意它的写者开销比普通 rwsem 还大（要等所有 per-CPU 读者退出并同步 RCU），所以是"用写者代价换读者代价"的取舍，不是 rwsem 的纯升级版。

## Quick Selection Reference

| 原语 | 解决什么 | 能睡眠 | 主要代价 |
| :-- | :-- | :-- | :-- |
| qrwlock (`rwlock_t`) | 短临界区多读/单写，中断上下文可用 | 否 | 比 spinlock 复杂，写者等读者 |
| bit_spin_lock | 省内存的位级自旋锁 | 否 | 无排队、不能睡眠 |
| local_lock | 把"关中断/抢占"变成可追踪的本地临界区 | 否 | RT 下变 per-CPU spinlock |
| lockref | 计数与锁焊死的引用计数热点 | 否 | 语义绑定锁+计数 |
| percpu_rwsem | 读极多写极少的读写信号量 | 读者可睡眠 | 写者代价大（等全部 per-CPU 读者+RCU） |
| seqlock | 读多写少且读者容忍重试 | 读者否/写者否 | 写者独占，读者可能重试 |

## Common Pitfalls

| 场景 | 误用 | 正确做法 |
| :-- | :-- | :-- |
| 用 bit_spin_lock 后调度 | 持锁期间调用可能睡眠的函数，解锁时换了 CPU | 临界区内不做任何睡眠/迁移操作；长临界区改用 spinlock/mutex |
| 以为 rwlock 写者会饿死 | 对 qrwlock 用旧式"读者优先"心智模型 | 新读者见 `_QW_WAITING` 即排队；写者高并发下注意等待读者退出耗时 |
| local_lock 当跨 CPU 锁 | 以为它能保护共享全局数据 | 它只保护 per-CPU 数据；跨 CPU 用 spinlock/mutex |
| lockref 持有后长时间不放 | 拿引用后去做可能睡眠或触发慢路径的操作，热点退化 | 仅做 `dget`/`dput` 这类短操作，避免在热点上长期持有 |
| percpu_rwsem 高频写 | 写多读少时写者要等 RCU grace period，性能反而差 | 写多读少换普通 rwsem；写极稀有才用 |

## Links

- [Lock](/docs/CS/OS/Linux/Lock/README.md)
- [spinlock](/docs/CS/OS/Linux/Lock/spinlock.md)
- [rwlock / rwsem / seqlock](/docs/CS/OS/Linux/Lock/rwsem.md)
- [mutex](/docs/CS/OS/Linux/Lock/mutex.md)
- [RCU](/docs/CS/OS/Linux/Lock/RCU.md)
- [lockdep](/docs/CS/OS/Linux/Lock/lockdep.md)
- [percpu](/docs/CS/OS/Linux/Lock/percpu.md)

## References

- [Queued spinlocks (LWN)](https://lwn.net/Articles/590243/)
- [The realtime patches and lockdep (LWN, 论 local_lock/RT 化)](https://lwn.net/Articles/829332/)
- [Linux Kernel Source: kernel/locking/qrwlock.c](https://elixir.bootlin.com/linux/v7.2.7/source/kernel/locking/qrwlock.c)
- [Linux Kernel Source: include/linux/local_lock.h](https://elixir.bootlin.com/linux/v7.2.7/source/include/linux/local_lock.h)
- [Linux Kernel Source: kernel/locking/percpu-rwsem.c](https://elixir.bootlin.com/linux/v7.2.7/source/kernel/locking/percpu-rwsem.c)
- [Linux Kernel Source: include/linux/lockref.h](https://elixir.bootlin.com/linux/v7.2.7/source/include/linux/lockref.h)
- [Linux Kernel Source: include/linux/bit_spinlock.h](https://elixir.bootlin.com/linux/v7.2.7/source/include/linux/bit_spinlock.h)