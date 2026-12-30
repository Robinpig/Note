## Introduction

版本基线 **v7.2.7**（内核侧接口）+ glibc NPTL（用户态实现）。

进程是资源分配的边界，线程是 CPU 调度的单位。Linux 内核里并没有独立的“线程”结构——**线程就是共享了地址空间、文件表、信号处理等资源的一个 `task_struct`**；所谓 pthread（POSIX threads）是用户态库（glibc NPTL）在 `clone3`、futex、`mmap` 之上包装出来的一套线程 API 与运行时。内核怎么创建和调度 task 见 [process](/docs/CS/OS/Linux/proc/process.md) 与 [sche](/docs/CS/OS/Linux/proc/sche.md)，futex 的内核实现见 [futex](/docs/CS/OS/Linux/Lock/futex.md)。

<div style="text-align: center;">

![POSIX 线程：clone 共享资源，futex 承接慢路径](../img/linux-pthread.svg)

</div>

<p style="text-align: center;">图 1. POSIX 线程：左卡是 pthread_create 经 clone3 共享的标志；中卡是线程栈、guard page、TLS/TCB 与 tid/tgid 身份；右卡是 mutex/cond/join 的 futex 快慢路径；下方是与内核机制对照的要点。</p>

## Thread Creation: From pthread_create to clone3

`pthread_create()` 的原型与参数见下表：

```c
#include <pthread.h>
int pthread_create(pthread_t *thread,
                   const pthread_attr_t *attr,
                   void *(*start_routine)(void *),
                   void *arg);
```

- `thread` 返回线程标识（glibc 里是指向线程控制块的指针，不是内核 tid）；
- `attr` 指定分离状态、调度策略/优先级、栈地址/大小、guard 大小、继承的调度属性等，`NULL` 使用默认值；
- `start_routine` 是新线程的入口，返回值或调用 `pthread_exit()` 的返回值可由 `pthread_join()` 取到；
- `arg` 原样传给入口函数。

glibc 在调用内核前做了大量用户态准备，理解这些步骤就能明白线程为什么要独立栈、为什么能拿到自己的 `errno`：

1. **分配线程栈**：默认 `mmap` 一块 `RLIMIT_STACK`（通常 8 MiB）大小的匿名映射，在线程栈的边界放 `PROT_NONE` 的保护页（guard page）。栈向低地址增长，越界踩到 guard 会立刻 `SIGSEGV`，而不是悄悄覆盖相邻映射。可用 `pthread_attr_setstacksize()` 改小，但底限由 `PTHREAD_STACK_MIN` 与 TLS/对齐要求决定。
2. **分配线程控制块 TCB**：TLS（Thread Local Storage）与 `struct pthread` 控制块放在线程栈/独立映射的固定位置，保存 `self` 指针、`errno`、取消状态、cleanup 链、线程局部变量列表、返回值等。
3. **发起 `clone3`**：核心是下面这组标志（glibc 先尝试 `clone3`，老内核回退 `clone`）：

```c
CLONE_VM | CLONE_FS | CLONE_FILES | CLONE_SIGHAND | CLONE_THREAD
| CLONE_SYSVSEM | CLONE_SETTLS | CLONE_PARENT_SETTID
| CLONE_CHILD_CLEARTID
```

逐个解释：

| 标志 | 含义 | 对“线程”的意义 |
| --- | --- | --- |
| `CLONE_VM` | 共享 `mm_struct` | 线程看同一套地址空间、VMA、页表；`malloc` 出来的内存在线程间直接可见 |
| `CLONE_FS` | 共享 `fs_struct`（根目录、cwd、umask） | `chdir` 影响所有线程 |
| `CLONE_FILES` | 共享 `files_struct`（fd 表） | 一个线程 `close(fd)` 对其他线程立即生效 |
| `CLONE_SIGHAND` | 共享信号处理 dispositions | 安装的信号处理器全线程可见（但每个线程有独立信号屏蔽字和 pending） |
| `CLONE_THREAD` | 加入同一线程组（tgid） | `getpid()` 对同组线程返回同一个 tgid；退出信号按线程组处理 |
| `CLONE_SYSVSEM` | 共享 SysV 信号量的 undo 列表 | 一个线程 `semop` 的调整归整个进程 |
| `CLONE_SETTLS` | 设置用户态 TLS 基址（x86-64 用 `FS` base） | 每个线程的 TLS/TCB 独立，glibc 的 `errno` 宏实际展开为 `*__errno_location()` 读本线程 TCB |
| `CLONE_PARENT_SETTID` | 把新线程 tid 写入父进程提供的地址 | 父线程立刻知道子线程 tid，用于 futex 等待或调试 |
| `CLONE_CHILD_CLEARTID` | 线程退出时清零指定地址并 futex 唤醒 | `pthread_join()` 正是睡在这个 tid futex 上被唤醒 |

注意一点：`CLONE_FS`/`CLONE_FILES`/`CLONE_SIGHAND` 是“共享同一份结构”而不是“拷贝一份”，所以线程间需要通过锁保护 fd 表、信号处理器等共享状态；`execve()` 会替换整个地址空间并销毁同组其他线程。

## Thread Identity, Stack, and TLS

- **pid 与 tgid**：内核每个 task 有自己的 `pid`（`gettid()` 可见），同线程组的 task 共享 `tgid`（`getpid()` 可见，即进程号）。`/proc/<tgid>/task/<tid>/` 为每个线程建一个目录，`/proc/<pid>/status` 的 `Threads:` 是线程数。`pstree`/`ps -T`/`top -H` 都依据这个模型。
- **用户态 `pthread_t` 与内核 tid**：`pthread_equal()`、`pthread_self()` 操作的是 `pthread_t`；要拿到内核 tid 用 `gettid()`/`syscall(SYS_gettid)`。不要把 `pthread_t` 直接当 tid 传给 `kill`。
- **栈布局与溢出**：每个线程的用户栈是 mmap 的固定区域，不是自动增长的（`MAP_GROWSDOWN` 只对主线程/特定映射生效，pthread 栈不依赖它）。递归过深、大数组局部变量、`alloca` 过大都会撞 guard page 导致 SIGSEGV；大量短命线程反复 mmap/munmap 栈会带来 `mmap_lock` 与 VMA 操作开销，glibc 有栈缓存池缓解。`pthread_attr_setguardsize()` 可调 guard 大小，`pthread_attr_setstack()` 可指定自定义栈（此时 guard 由调用者自己保证）。
- **TLS 模型**：`__thread` / `_Thread_local` 变量按 initial-exec 或 local-exec 模型访问，依赖 `CLONE_SETTLS` 设置的线程指针寄存器（x86-64 的 `FS`，arm64 的 `TPIDR_EL0`）。动态库加载（`dlopen`）后新分配 TLS 可能使用 general-dynamic 模型，经 `__tls_get_addr()` 查线程局部存储；TLS 块用尽时 glibc 不能扩容已存在的线程块，只会让新线程分配——这是 dlopen 场景下 TLS 的常见坑。
- **主线程**：进程启动时主线程不是 `pthread_create` 出来的，而是内核创建的第一个 task，glibc 在 `__libc_start_main()` 里把它包装成 TCB 自举；`main()` 返回等价于 `exit()`，会终止整个线程组，而不是只结束主线程。要让主线程退出后其他线程继续跑，应在 `main()` 里 `pthread_exit(NULL)`。

## Lifecycle: Join, Detach, Cancel, Cleanup

线程的生命周期状态可以概括为：**runnable（可运行）→ running → 等待/阻塞 → 终止（joinable 或 detached）**。用户态需要管理的是**谁负责回收线程资源（栈、TCB、内核 task）**：

- **joinable（默认）**：线程退出后不会立刻释放用户态栈/TCB，必须由另一个线程 `pthread_join(t, &ret)` 取返回值并回收；未 join 就退出进程会泄漏线程栈（大量短命线程不 join 会 OOM）。join 的实现：退出路径把返回值存入 TCB，`glibc` 在 `CLONE_CHILD_CLEARTID` 指定的 tid 地址上写 0 并 `futex_wake`，`pthread_join` 用 `futex_wait` 等待该地址变 0。
- **detached**：`pthread_detach(t)` 或创建时设置 `PTHREAD_CREATE_DETACHED`，线程退出时自己回收资源，不能被 join。
- **取消（cancellation）**：`pthread_cancel()` 是**协作式**的，不是强制杀死。目标线程在取消点（`read`/`write`/`nanosleep`/`pthread_cond_wait` 等会阻塞的函数，以及显式 `pthread_testcancel()`）检查 pending 取消请求；取消时先执行 clean-up handler（`pthread_cleanup_push` 注册），再执行 TLS destructor，最后以 `PTHREAD_CANCELED` 作为返回值退出。取消类型分 deferred 和 asynchronous（后者危险，仅限无共享状态的纯计算线程，且只能在允许异步取消的区域使用）。
- **cleanup handlers**：`pthread_cleanup_push(fn, arg)` 在线程异常退出（取消、`pthread_exit`）时逆序执行，适合释放锁/关闭 fd/释放内存；`pthread_cleanup_pop(execute)` 正常路径弹出并按 `execute` 决定是否执行。
- **TLS destructors**：`pthread_key_create(destructor)` 注册的析构函数在线程退出时执行；C++ 的 `thread_local` 析构由 `__cxa_thread_atexit` 机制登记，同样在退出时运行。

一个常见生命周期错误：**在线程 A 里 `pthread_cancel` 用了 `pthread_cleanup_push` 保证释放的锁，但取消被设置为 `PTHREAD_CANCEL_DISABLE`**，导致永远收不到请求；或者**cleanup 函数里调用了取消点函数**，取消尚未处理完又进入取消检查。排障时用 `pthread_cancel` 后 `strace` 看目标线程卡在哪个系统调用，确认它是否处在可取消点。

### fork in a Multithreaded Process

`fork()` 只复制调用线程，其他线程在新进程中全部消失，但它们持有的锁（`pthread_mutex_t` 等）状态被原样复制——如果在 fork 时其他线程正持有某把锁，子进程里这把锁永远解不开。POSIX 只保证 `fork()` 之后、`execve()` 之前调用 async-signal-safe 函数（`pthread_atfork()` 注册的 prepare/parent/child 回调可用来加解锁，但设计上仍要非常小心）。更好的做法是：**多线程程序不要 fork 后继续跑复杂逻辑**，要么 `fork`+`exec`，要么用 `posix_spawn`，子进程进程内只做信号安全操作。

## Synchronization: Mutex, Condvar, RWLock

### pthread_mutex

```c
pthread_mutex_t lock = PTHREAD_MUTEX_INITIALIZER;

int pthread_mutex_lock(pthread_mutex_t *mutex);
int pthread_mutex_trylock(pthread_mutex_t *mutex);
int pthread_mutex_timedlock(pthread_mutex_t *mutex, const struct timespec *abstime);
int pthread_mutex_unlock(pthread_mutex_t *mutex);
```

默认 mutex 是 **NORMAL（非递归、非健壮、非优先级继承）**，其快慢路径是 futex 思维的经典体现：

| 状态字值 | 语义 |
| --- | --- |
| 0 | 未锁 |
| 1 | 已锁，没有等待者 |
| 2 | 已锁，有（可能有）等待者 |

`pthread_mutex_lock()` 先在用户态原子 `cmpxchg` 把 0 改成 1，成功即返回——**无竞争时一条原子指令，不进内核**。失败说明已锁，则把状态置为 2，`futex_wait(&mutex->__lock, 2, NULL)` 睡眠；`pthread_mutex_unlock()` 原子减/置 0，若发现状态是 2（有等待者），调用 `futex_wake()` 唤醒一个等待者，被唤醒者重新竞争。这就是为什么“**大流量 mutex 争用会表现为 futex 系统调用暴涨**”，也是用户态自旋锁/自适应 mutex 存在的原因。

其他 mutex 类型：

| 属性 | 行为 | 代价 |
| --- | --- | --- |
| `PTHREAD_MUTEX_NORMAL` | 默认；同线程重复 lock 死锁 | 最快 |
| `PTHREAD_MUTEX_RECURSIVE` | 同线程重复 lock 计数递增，需同等次数 unlock | 多读一次 owner/计数 |
| `PTHREAD_MUTEX_ERRORCHECK` | 重复 lock/非法 unlock 返回错误码 | 查错方便，慢 |
| `PTHREAD_MUTEX_ADAPTIVE_NP` | 先自旋一会儿再睡眠，glibc 特有 | 适合临界区极短 |
| `PTHREAD_MUTEX_DEFAULT` | Linux 上等同 NORMAL | — |
| robust（`PTHREAD_MUTEX_ROBUST`） | 持有者退出时内核置 `FUTEX_OWNER_DIED`，等待者返回 `EOWNERDEAD` | 多核错误恢复，慢 |
| priority inherit（`PTHREAD_PRIO_INHERIT`） | 优先级继承，避免优先级反转 | 需要 RT 调度与内核 futex PI 支持 |

### pthread_cond

```c
int pthread_cond_wait(pthread_cond_t *cond, pthread_mutex_t *mutex);
int pthread_cond_signal(pthread_cond_t *cond);
int pthread_cond_broadcast(pthread_cond_t *cond);
```

条件变量必须和一把 mutex 配对使用，标准写法是“持锁循环检查条件”：

```c
pthread_mutex_lock(&lock);
while (!ready)
	pthread_cond_wait(&cond, &lock);
/* consume */
pthread_mutex_unlock(&lock);
```

`pthread_cond_wait()` 内部做三件事：**原子地释放 mutex 并进入等待**（glibc 通过 cond 内部序列号计数与 futex 实现，确保释放锁与挂等待之间不丢失 signal）；被唤醒后重新 `pthread_mutex_lock(&lock)` 返回。`while (!ready)` 不能写成 `if`：条件被其他消费者抢走、虚假唤醒、`broadcast` 唤醒多个等待者都会让条件再次为假。

`pthread_cond_signal()` 改 cond 的序列号并 `futex_wake` 一个等待者；`pthread_cond_broadcast()` 用 `FUTEX_WAKE, INT_MAX` 全唤醒。二者**不要求持锁调用**，但通常在持锁修改条件后调用，避免等待者刚被唤醒又因锁竞争睡回去。

### 其他同步原语

- **读写锁**：`pthread_rwlock_t` 允许多读单写；默认**读优先**，写者可能饥饿，可用 `PTHREAD_RWLOCK_PREFER_WRITER_NONRECURSIVE_NP` 改写优先。内核态实现见 rwlock。
- **spin lock**：`pthread_spin_lock()` 纯用户态自旋，适合临界区只有几条指令且线程不会睡眠的场景；持有者在用户态睡眠会把整个 CPU 空转。
- **barrier / once**：`pthread_barrier_wait()` 让 N 个线程互相等待后同时继续；`pthread_once()` 保证初始化函数只执行一次（glibc 用原子状态 + futex 或 futex_wait 保证）。
- **自旋与让出**：`sched_yield()` 只提示调度器，不保证别的线程能跑；在用户态自己写锁时，应先短自旋（pause）再 futex_wait，避免内核态/用户态往返放大争用。

## Signal Handling in Threads

信号在进程和线程两个层次上有不同语义：

- **信号处理器进程级共享**，但每个线程有独立的**信号屏蔽字**（创建时继承创建者，`pthread_sigmask` 修改）。
- 进程收到一个线程定向信号（`tgkill(tgid, tid, sig)`、`pthread_kill`）由指定线程处理；非定向进程信号（`kill(pid, sig)`）内核选择一个**没屏蔽该信号**的任意线程投递。所以多线程服务器通常在 main 里屏蔽 `SIGTERM`/`SIGINT`/`SIGUSR1`，让所有线程继承屏蔽，再起一个专门的 signal 线程 `sigwaitinfo()` 处理它们。
- `SIGSEGV`/`SIGBUS`/`SIGFPE` 等同步信号由触发异常的线程处理；用 `sigaltstack` 给信号处理器准备独立栈，否则栈溢出时信号处理器也跑不起来（Go、JVM 都这么做）。
- `pthread_kill()` 向指定线程发信号；`pthread_sigmask()` 不是“屏蔽整个进程”。`fork()` 后子进程只保留调用线程，pending 信号处理规则不同，是经典坑。

## pthread vs Kernel Task: What Cost You Are Paying

| 维度 | 内核 task（每个线程一个） | 用户态线程（M:N 协程） |
| --- | --- | --- |
| 栈 | 用户栈 mmap + 内核栈（约 8~16 KiB） | 堆上按需分配的协程栈 |
| 创建成本 | clone3 系统调用 + mmap 栈 + TCB | 纯用户态分配/复用 |
| 上下文切换 | 内核调度 + 特权级切换 + TLB/缓存影响（μs 级） | 保存寄存器/栈指针（百 ns 级） |
| 阻塞系统调用 | 整个线程睡眠，仍占一个 task | 运行时把阻塞操作改写成非阻塞 + epoll 或协程挂起 |
| 数量级 | 数百到数万（受 `pids.max`/内存限制） | 百万级协程很常见 |
| 信号/调试 | 原生内核级信号、gdb 可逐线程观察 | 运行时统一接管信号与栈回溯 |

Java 平台线程、C/C++ pthread 属于 1:1；Java 虚拟线程、Go goroutine 属于 M:N。语言运行时如何把这些协程映射到 `clone`/futex/epoll 上，见 [runtime](/docs/CS/OS/Linux/proc/runtime.md)。

## Pitfalls and Practice

| 现象 | 根因 | 正确处理 |
| --- | --- | --- |
| 线程数上万后创建失败 `EAGAIN` | 触发 `pids.max`/`threads-max`/内存（每线程 8 MiB 栈虚拟空间 + 内核栈） | 用线程池；缩小冲突线程的 `pthread_attr_setstacksize()`；调 cgroup `pids.max` |
| 偶发死锁，栈在 `pthread_cond_wait`/`mutex_lock` | 用 `if` 代替 `while` 检查条件；signal 丢失唤醒；锁顺序不一致 | 条件必须循环检查；持锁改条件后再 signal；按固定顺序加锁或用锁分级 |
| 线程退出进程挂起 | joinable 线程未 join，或主线程 `exit()` 杀了整个线程组 | 分离线程、登记 join，或主线程 `pthread_exit()` |
| 取消不生效 | 线程屏蔽了取消或阻塞在非取消点（如磁盘/计算循环） | 在长循环里加 `pthread_testcancel()`，用 `pthread_setcancelstate()` 管好窗口 |
| `errno` 被别的线程“改掉” | `errno` 是 TLS 变量，但信号处理器和线程内共享 | 线程内不要跨函数保存 errno；信号处理器必须保存/恢复 errno |
| TLS 用尽或 dlopen 后访问异常 | 动态 TLS 数量超过 glibc 预留；旧线程 TCB 无法扩容 | 尽量少用 `thread_local` 配合 `dlopen`；改成显式上下文对象 |
| 多线程 fork 后子进程卡死 | fork 只复制调用线程，锁状态被复制 | 用 `posix_spawn` 或 fork+exec；必须 fork 时用 `pthread_atfork` 严管锁 |

## Observability

```bash
ps -T -p PID                 # 列出进程内所有线程
top -H -p PID                # 每线程 CPU 占用
ls /proc/PID/task/           # 每个 tid 一个目录
cat /proc/PID/task/TID/status
cat /proc/PID/task/TID/stack # 内核栈（需要权限）
cat /proc/PID/task/TID/wchan # 阻塞点符号（需要权限）
```

用户态工具：`gdb` 的 `info threads`/`thread apply all bt`、`pstack`/`eu-stack`（glibc 线程栈）、`perf top -t` 按线程采样、`strace -f` 跟随所有线程、`valgrind --tool=helgrind`/`ThreadSanitizer` 检测数据竞争、`perf trace -e futex` 看 futex 争用。

## Summary

| 主题 | 关键点 |
| --- | --- |
| 线程本质 | 共享 `mm`/`files`/`fs`/`sighand` 的 task；`clone3` 标志决定共享范围 |
| 身份 | `pthread_t`（用户态 TCB 指针）≠ tid；`getpid()`=tgid，`gettid()`=内核 pid |
| 栈与 TLS | 用户栈 mmap 固定大小 + guard page；TLS 由 `CLONE_SETTLS` 绑定，`errno` 在 TCB |
| 生命周期 | joinable 需 join、detached 自回收；取消是协作式、经取消点与 cleanup handler |
| 互斥 | mutex 默认 NORMAL；0/1/2 三态 + futex_wait/wake，无竞争纯用户态 |
| 条件变量 | 必须配 mutex，循环检查条件；signal 改序列号唤醒一个，broadcast 唤醒全部 |
| 信号 | 处理器进程共享、屏蔽字线程独立；服务器常用 sigwait 专用线程 |
| 选型 | 1:1 用内核调度、隔离好、成本高；M:N 协程数量大、需运行时接管 IO 与调度 |

## Links

- [processes](/docs/CS/OS/Linux/proc/process.md)
- [Processes 知识地图](/docs/CS/OS/Linux/proc/README.md)
- [语言运行时与内核任务](/docs/CS/OS/Linux/proc/runtime.md) — Java/Go 如何使用 pthread 与 clone
- [futex](/docs/CS/OS/Linux/Lock/futex.md) — pthread mutex/cond 的内核实现基础
- [Lock 总览](/docs/CS/OS/Linux/Lock/README.md) — 内核同步原语对照
- [IPC](/docs/CS/OS/Linux/proc/IPC.md)
- [signal](/docs/CS/OS/Linux/proc/signal.md)

## References

1. [Linux man-pages: pthread_create(3)](https://man7.org/linux/man-pages/man3/pthread_create.3.html)
2. [Linux man-pages: pthread_mutex_lock(3)](https://man7.org/linux/man-pages/man3/pthread_mutex_lock.3.html)
3. [Linux man-pages: clone(2)](https://man7.org/linux/man-pages/man2/clone.2.html)
4. [glibc source: nptl/pthread_create.c](https://sourceware.org/git/?p=glibc.git;a=blob;f=nptl/pthread_create.c)
5. [Linux Kernel Documentation: futex(2)](https://docs.kernel.org/man-pages/man2/futex.2.html)