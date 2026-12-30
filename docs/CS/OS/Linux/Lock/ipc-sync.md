## Introduction

版本基线 **v7.2.7**。

[Lock/](/docs/CS/OS/Linux/Lock/README.md) 里的原语解决的是**同一进程内**（线程/内核上下文）的同步；当共享数据在**多个进程**之间——共享内存（[shmget/mmap](/docs/CS/OS/Linux/proc/IPC.md)）、父子进程映射的匿名内存——就需要进程间同步原语。它们大多构建在 futex 或文件系统之上，但比线程间同步多出两个独有问题：

- **另一端可能崩溃**：持锁的进程死了，锁由谁释放？（robust futex / 文件锁的自动回收就是为此设计）；
- **对方不是你的线程**：没有共享的地址空间，锁字必须放在双方都能看到的内存（共享内存/文件映射）或有内核中介（文件锁、命名信号量）。


<div style="text-align: center;">

![跨进程同步：载体、崩溃语义与选型](../img/linux-ipc-sync.svg)

</div>

<p style="text-align: center;">图 1. 跨进程同步：载体、崩溃语义与选型：三列分别是 POSIX 信号量、System V 信号量与 undo、文件锁/共享 futex（含 robust 与 PI）；底部给出选型口径与排障入口。</p>

## POSIX Semaphores

两种形态，实现都是"futex 字 + 计数"（无竞争时纯用户态，见 [futex](/docs/CS/OS/Linux/Lock/futex.md)）：

```c
/* 命名信号量：由内核命名对象中介，落盘在 /dev/shm（tmpfs） */
sem_t *s = sem_open("/mysem", O_CREAT, 0666, 1);   /* 初值 1 = 二元信号量 */
sem_wait(s); sem_post(s);
sem_unlink("/mysem");                              /* 删除名字（引用仍在则对象存活） */

/* 无名信号量：pshared=1 时放在共享内存里，供多个进程使用 */
sem_t shared_sem;
sem_init(&shared_sem, 1, 1);       /* pshared=0 则退化为线程间用 */
sem_destroy(&shared_sem);
```

- `sem_wait`/`sem_trywait`/`sem_timedwait`/`sem_post`；`post` 可在信号处理函数中调用；
- 命名信号量依附 `/dev/shm`，**不会随进程退出消失**——忘记 `sem_unlink` 就是资源泄漏，`ls /dev/shm` 可查；
- 无名信号量的生命周期完全由使用者管理，配合 `mmap(MAP_SHARED)` 是共享内存互斥的最简方案。

## System V Semaphores

比 POSIX 早三十年的老接口（XSI），至今仍被老代码和数据库使用：

```c
int id = semget(key, 1, IPC_CREAT | 0666);
semctl(id, 0, SETVAL, 1);                    /* 设置初值 */
struct sembuf op = { .sem_num = 0, .sem_op = -1, .sem_flg = SEM_UNDO };
semop(id, &op, 1);                           /* P 操作 */
```

- 一次管理一个**信号量集合**，`semop` 可原子地对集合内多个量操作（POSIX 信号量做不到）；
- `SEM_UNDO`：进程退出时内核自动回滚它的全部操作——**崩溃友好**，是它相对 POSIX 命名信号量的优点；
- 遗留问题：信号量对象本身仍需显式 `IPC_RMID`；`ipcs -s` 查看，全局数量受 `semmns` 等内核参数限制。

## File Locks

把"锁"挂在文件上，由内核中介，天然跨无亲缘关系的进程：

```c
/* flock：整文件锁，挂在 open file description 上 */
int fd = open("/var/run/my.lock", O_RDWR | O_CREAT, 0666);
flock(fd, LOCK_EX);           /* 排斥锁；LOCK_SH 共享；LOCK_NB 非阻塞 */

/* fcntl 记录锁（推荐 OFD 锁） */
struct flock fl = { .l_type = F_WRLCK, .l_whence = SEEK_SET, .l_start = 0, .l_len = 0 };
fcntl(fd, F_OFD_SETLK, &fl);  /* Linux 3.15+：锁挂在 open file description */
```

三套语义的区别很关键：

- **`flock`**：整文件、挂在 fd（更准确地说是 open file description）上，`fork` 后父子共享同一把锁；语义简单，守护进程单实例检查的标准做法；
- **`F_SETLK`（传统 POSIX 记录锁）**：挂在**进程**上——同一进程的新锁会**替换**旧锁、关闭该文件**任意一个** fd 会释放该进程在此文件上的**全部**锁，这两个坑是无数 bug 的来源；
- **`F_OFD_SETLK`（OFD 锁）**：修复了上述语义，锁挂在 open file description 上，行为符合直觉，新代码一律用它。

文件锁最大的优势是**崩溃安全**：进程终止时内核自动释放其全部文件锁（`/proc/locks` 可见），无需 robust 机制。此外 `F_SETLEASE`（租约锁）还能在文件被他人打开时收到信号通知。

补充几个容易混淆的点：

- **锁粒度**：`flock` 只有整文件共享/排他两种；`F_OFD_SETLK` 是**字节范围**锁（`l_start`/`l_len`，长度 0 表示到文件尾），可对同一文件不同区间分别加锁；`F_OFD_GETLK` 只做探测，返回冲突锁信息而不加锁；
- **继承与传递**：OFD 锁与 `flock` 都跟着打开文件描述走，`fork`/`dup` 出来的 fd 共享同一把锁，`exec` 后保持，最后一个引用关闭才释放；传统 `F_SETLK` 跟进程走，`fork` 不继承，`exec` 保留（除非设了 `FD_CLOEXEC`）；
- **与 NFS/集群文件系统**：本地内核维护的锁在 NFS 上要映射为 NLM/锁服务，部分场景 `flock` 可能被模拟成 POSIX 锁或需要回退到 `fcntl` 并受 `nolock`/`local_lock` 选项影响——跨主机互斥不能假设本地锁语义；
- **租约 `F_SETLEASE`**：不是互斥锁，语义是"我缓存了这个文件，别人要 open/truncate 时先通知我"，用于缓存一致性（如 NFS 客户端、用户态文件系统）；
- **`/proc/locks` 解读**：每行给出锁类型（POSIX/FLOCK/OFDLCK）、读写（READ/WRITE）、持有者 pid、设备号:inode 与字节范围，排查"谁占着文件不放"直接查这里。


## Process-Shared pthread Primitives

pthread 的 mutex/cond/rwsem 也能跨进程：放进共享内存，并置 process-shared 属性——底层就是**共享 futex**（内核用 inode+offset 而非匿名地址做键）：

```c
pthread_mutexattr_setpshared(&attr, PTHREAD_PROCESS_SHARED);
pthread_mutex_init(mutex_in_shm, &attr);
```

单独这样用仍有崩溃风险：持锁进程死亡，锁字永远停在"已锁"。补上 **robust mutex**：

```c
pthread_mutexattr_setrobust(&attr, PTHREAD_MUTEX_ROBUST);
```

持锁进程死亡时，内核通过 robust list 把 futex 字标记为 `FUTEX_OWNER_DIED`，下一个加锁者得到 `EOWNERDEAD`，调用 `pthread_mutex_consistent()` 声明数据已恢复一致后继续使用。这是共享内存互斥的**崩溃安全**标准方案（数据库、浏览器多进程架构都在用）。

内核侧机制（`kernel/futex/core.c` 与 `kernel/exit.c`）值得知道，因为它定义了"崩溃后能救回什么、不能救回什么"：

- 每个任务有一个 `robust_list` 头（`set_robust_list()` 设置，通常由 glibc 在 `pthread_create` 时自动完成），链表节点嵌在用户态 futex 字里（`struct robust_list` + `futex_offset` 指向 futex 字）；
- 进程退出走 `do_exit()` → `exit_robust_list()`（`kernel/futex/core.c` 的 `handle_futex_death()`）：遍历链表，对每个仍归该 task 所有的 futex 字做 CAS 写入 `FUTEX_OWNER_DIED` 并唤醒等待者；不会"自动解锁"，只是标记所有者死亡；
- 下一个 `pthread_mutex_lock` 看到 `FUTEX_OWNER_DIED` 后返回 `EOWNERDEAD`（错误码由 pthread 库翻译，内核层面是 futex 返回值携带 `FUTEX_OWNER_DIED` 位）；调用方必须检查**受保护数据是否处于一致状态**——一致调 `pthread_mutex_consistent()` 把锁恢复为正常持有并继续；不一致则 `pthread_mutex_unlock()` 让锁处于永久不一致（后续加锁者得到 `ENOTRECOVERABLE`），由上层选择丢弃数据/重建共享区；
- 只有**仍持有**的锁能被处理；被阻塞在 `FUTEX_WAIT` 的等待者不需要特殊处理，`exit_robust_list` 会唤醒它们重试；如果持锁线程是进程里某条线程死亡，会处理该线程持有的 robust 锁（注意这是线程级退出路径，不是整个进程）。


需要优先级反转保护时，再加 `PTHREAD_PRIO_INHERIT`（落到 `FUTEX_LOCK_PI`，内核侧由 rt_mutex 承接，见 [mutex](/docs/CS/OS/Linux/Lock/mutex.md?id=rt_mutex-and-priority-inheritance)）。

## Choosing

| 场景 | 推荐 |
| :-- | :-- |
| 共享内存上的短临界区 | process-shared + robust mutex |
| 简单计数/单资源（可容忍无 robust） | POSIX 信号量（named 或 pshared） |
| 持锁方可能崩溃、必须自动释放 | **文件锁**（flock / F_OFD_SETLK） |
| 原子操作多个资源 | System V 信号量集合 |
| 需要优先级继承 | PI mutex（`PTHREAD_PRIO_INHERIT`） |

各机制的载体对比与 IPC 全景（pipe/消息队列/共享内存/socket）见 [IPC 总览](/docs/CS/OS/Linux/proc/IPC.md)；理论视角见 [Semaphores](/docs/CS/OS/process.md?id=semaphores)。

## Observation and Debugging

- `ipcs -s`（System V 信号量）、`ls -la /dev/shm`（命名 POSIX 信号量与共享内存）；
- `/proc/locks`：当前全部文件锁（类型、持有进程、范围）；
- `strace -e futex,semget,semop,flock,fcntl`：跨进程同步调用全部现形；`FUTEX_WAIT` 长时间不返回即锁竞争/死锁现场。

## Common Failure Modes

| 症状 | 根因 | 处置 |
| :-- | :-- | :-- |
| 持锁进程被 `kill -9` 后其他进程永久卡住 | 共享内存里的普通 pthread mutex / 裸 futex 没有 robust 处理 | 初始化 robust mutex 并在 `EOWNERDEAD` 时 `consistent()` 或标记不可恢复 |
| 同一进程里某线程关闭了一个 fd，另一个线程持有的记录锁莫名消失 | 传统 POSIX `F_SETLK` 挂进程，关闭任意 fd 释放该文件全部锁 | 改用 `F_OFD_SETLK`（挂 open file description） |
| 重启后行为异常，`/dev/shm` 残留旧对象 | 命名信号量/共享内存未 `sem_unlink`/`shm_unlink` | 启动时清理或改用唯一名字 + 退出清理 |
| `sem_open` 失败 `ENOSPC`/`ENOENT` | `/dev/shm` 空间耗尽或挂载异常（`df -h /dev/shm`） | 清理残留对象、检查 tmpfs 挂载与大小 |
| `semop` 长时间阻塞 | `SEM_UNDO` 回滚或其余信号量计数被占、进程已死但对象残留 | `ipcs -s -i <id>` 看等待/持有情况，必要时 `ipcrm -s` |
| 优先级倒挂（低优先级持锁导致高优任务等待） | 未开优先级继承 | robust/pshared mutex 加 `PTHREAD_PRIO_INHERIT`（走 rt_mutex） |

## Links

- [futex](/docs/CS/OS/Linux/Lock/futex.md) — 所有用户态进程间同步的内核基石
- [Linux Lock](/docs/CS/OS/Linux/Lock/README.md)
- [IPC 总览](/docs/CS/OS/Linux/proc/IPC.md)
- [pthread](/docs/CS/OS/Linux/proc/pthread.md)
- [Semaphores（理论）](/docs/CS/OS/process.md?id=semaphores)
