## Introduction

版本基线 **v7.2.7**。

**userfaultfd 允许把页错误（page fault）的决定权交给用户态进程**。传统缺页由内核自己解决：匿名页分配零页、文件页读盘、COW 复制。userfaultfd 把某个 VMA 登记给一个"管理者"后，缺页线程暂停并睡眠，管理者通过一个 fd 收到事件，检查地址、准备数据、调用 `UFFDIO_*` 把页装好，再唤醒缺页线程重试。它提供了**用户态可控的缺页拦截点**。

它主要服务三类场景：

- **虚拟机热迁移（post-copy）**：目标端先恢复 CPU 运行、只迁少量页；客户机访问未迁移的页触发 userfault，由迁移线程从源端拉取后填回，省掉"先拷完整个内存再启动"的停机时间；
- **CRIU（Checkpoint/Restore In Userspace）**：恢复进程时只恢复 VMA 占位，页内容按需从镜像文件恢复，减少恢复时间与内存峰值；
- **用户态内存管理 / 运行时**：按页追踪对象（GC 脏页追踪）、惰性提交（lazy commit）、写前检查等。**不要把 userfaultfd 当安全边界**：被拦截的进程在等待期间仍能改自己内存，管理者的检查存在 TOCTOU（和 seccomp user notification 类似）。

7.2.7 的核心实现全部在 `mm/userfaultfd.c`（早期 `fs/userfaultfd.c` 已不再使用），用户态接口在 `include/uapi/linux/userfaultfd.h`。

<div style="text-align: center;">

![userfaultfd 工作流](../img/linux-userfaultfd.svg)

</div>

<p style="text-align: center;">图 1. userfaultfd 工作流：左列是登记与缺页触发、挂入等待队列并睡眠，中列是管理者 read/ioctl 响应与 UFFDIO 操作，右列是 MISSING/MINOR/WP 三种模式；底部是热迁移、CRIU、GC 三个场景。</p>

## API Surface and Initialization

获取 uffd 有两种方式：

1. `userfaultfd(O_CLOEXEC | O_NONBLOCK)` 系统调用：返回一个 fd；
2. `open("/dev/userfaultfd", O_RDWR | O_CLOEXEC)` 后 `ioctl(fd, USERFAULTFD_IOC_NEW, flags)`：容器场景更常用，因为设备节点可以由管理员用权限控制，而 `userfaultfd()` 系统调用在 `vm.unprivileged_userfaultfd=0` 时只允许 `CAP_SYS_PTRACE` 的进程使用。

拿到 fd 后先握手：

```c
struct uffdio_api {
	__u64 api;        /* 用户请求 UFFD_API (0xAA) */
	__u64 features;   /* 用户请求启用的特性；内核返回支持的特性与 ioctls 位图 */
	__u64 ioctls;
};
```

`UFFDIO_API` ioctl 成功后，内核把 `UFFD_API_FEATURES`（如 `UFFD_FEATURE_MISSING_HUGETLBFS`、`UFFD_FEATURE_MINOR_SHMEM`、`UFFD_FEATURE_WP_ASYNC`、`UFFD_FEATURE_EVENT_FORK`、`UFFD_FEATURE_THREAD_ID`、`UFFD_FEATURE_SIGBUS`、`UFFD_FEATURE_MOVE` 等）与 `UFFD_API_RANGE_IOCTLS` 写回，用户态据此知道自己能用哪些能力。注意：

- 请求 `UFFD_FEATURE_EVENT_FORK` 需要 `CAP_SYS_PTRACE`（fork 事件会暴露新进程的 fd）；
- `UFFD_FEATURE_WP_ASYNC` 会强制同时打开 `UFFD_FEATURE_WP_UNPOPULATED`；
- 内核对特性做能力裁剪：没有 `CONFIG_HAVE_ARCH_USERFAULTFD_MINOR` 会去掉 MINOR，页表不支持 uffd-wp 会去掉 WP 相关位。

接下来用 `UFFDIO_REGISTER` 把目标区间交给 uffd：

```c
struct uffdio_register {
	struct uffdio_range range; /* start, len（页对齐） */
	__u64 mode;                /* UFFDIO_REGISTER_MODE_MISSING/MINOR/WP */
	__u64 ioctls;
};
```

`userfaultfd_register()` 遍历区间内的 VMA，要求每个 VMA 都是可 userfault 的（匿名、shmem、hugetlbfs 等，不能是文件映射、COW 特殊映射等），持 `mmap_lock` 写锁调用 `userfaultfd_register_range()`：为 VMA 设置 `__VMA_UFFD_FLAGS`（MISSING/WP/MINOR）并把 `vm_userfaultfd_ctx.ctx` 指向该 uffd 的 `struct userfaultfd_ctx`；若 VMA 是 hugetlb 且需要禁止 huge PMD 共享，会调 `hugetlb_unshare_all_pmds()`。一个 VMA 同一时刻只能注册给一个 uffd，重复注册或区间不合法返回 `-EINVAL`。

## Three Modes: MISSING, MINOR, WP

| 模式 | 触发条件 | 事件标志 | 管理者通常做什么 |
| :-- | :-- | :-- | :-- |
| `UFFDIO_REGISTER_MODE_MISSING` | PTE 为空（页从未装入/被 `madvise(DONTNEED)`） | `UFFD_PAGEFAULT_FLAG_*` 无特殊位，`vmf` reason 为 `VM_UFFD_MISSING` | `UFFDIO_COPY` 拷入数据或 `UFFDIO_ZEROPAGE` 给零页 |
| `UFFDIO_REGISTER_MODE_MINOR` | 页已在 page cache（shmem/hugetlbfs 文件页），但 PTE 没映射 | `UFFD_PAGEFAULT_FLAG_MINOR` | `UFFDIO_CONTINUE` 把已有页装进 PTE，不分配/不拷贝 |
| `UFFDIO_REGISTER_MODE_WP` | PTE 存在但被写保护，或未映射页在 WP 模式下的首次写 | `UFFD_PAGEFAULT_FLAG_WP`（写错误还会带 `WRITE`） | `UFFDIO_WRITEPROTECT` 解除/恢复保护；或 `UFFDIO_COPY` 装入新页 |

MISSING 是最常见的模式。MINOR 的引入是为了减少 shmem/大页文件映射的拷贝：页已经在页缓存里（另一个进程读过或 `UFFDIO_COPY` 装过），只是当前进程 PTE 还没有，管理员只需 `UFFDIO_CONTINUE` 让它建 PTE。WP 模式让"第一次写"可被拦截：管理者先把整段 `UFFDIO_WRITEPROTECT(mode=1)` 设为只读，进程写时触发 wp fault，管理者记录脏页后解除保护（`mode=0`）。

另外还有 `UFFD_FEATURE_WP_ASYNC`：不需要为每个写错误通知用户态，页表项的脏位由硬件/软件异步置位，适合脏页追踪，性能远高于同步 WP fault。

## Fault Path: handle_userfault

缺页路径到达具体 fault 处理器时，先检查 VMA 是否注册了 uffd，例如 `hugetlb_no_page()` 中：

```c
		if (userfaultfd_missing(vma)) {
			...
			return hugetlb_handle_userfault(vmf, mapping,
							VM_UFFD_MISSING);
		}
```

匿名页在 `do_anonymous_page()`、shmem 在 `shmem_fault()`、WP 在 `do_wp_page()`/`wp_page_copy()` 等路径都会调用 `handle_userfault(vmf, reason)`。核心流程（`mm/userfaultfd.c`）：

```c
	init_waitqueue_func_entry(&uwq.wq, userfaultfd_wake_function);
	uwq.wq.private = current;
	uwq.msg = userfault_msg(vmf->address, vmf->real_address, vmf->flags,
				reason, ctx->features);
	uwq.ctx = ctx;
	uwq.waken = false;

	blocking_state = userfaultfd_get_blocking_state(vmf->flags);
	...
	spin_lock_irq(&ctx->fault_pending_wqh.lock);
	/*
	 * After the __add_wait_queue the uwq is visible to userland
	 * through poll/read().
	 */
	__add_wait_queue(&ctx->fault_pending_wqh, &uwq.wq);
	/*
	 * The smp_mb() after __set_current_state prevents the reads
	 * following the spin_unlock to happen before the list_add in
	 * __add_wait_queue.
	 */
	set_current_state(blocking_state);
	spin_unlock_irq(&ctx->fault_pending_wqh.lock);
	...
	if (likely(must_wait && !READ_ONCE(ctx->released))) {
		wake_up_poll(&ctx->fd_wqh, EPOLLIN);
		schedule();
	}
```

几个关键设计：

- **唤醒回调是 `userfaultfd_wake_function`**，不是标准 `default_wake_function`。因为管理者可能只处理了区间的一部分（`UFFDIO_COPY` 一次填多个页），需要唤醒队列中**所有落在已解决地址范围内的等待者**，由唤醒函数遍历链表按地址范围设置 `waken` 并 `wake_up_process()`；
- **等待状态由 fault 类型决定**：`FAULT_FLAG_INTERRUPTIBLE` → `TASK_INTERRUPTIBLE`，`FAULT_FLAG_KILLABLE` → `TASK_KILLABLE`，否则 `TASK_UNINTERRUPTIBLE`。这影响信号能否打断等待（例如 GUP 的 fault 是不可打断的）；
- **先发 `wake_up_poll(&ctx->fd_wqh, EPOLLIN)`** 通知管理者的 `poll()`/`read()` 有事件，再 `schedule()` 睡眠；
- **`must_wait` 二次检查**：在真正睡眠前调用 `userfaultfd_must_wait()` 无锁重查页表，若页在此期间已被另一个线程/管理者装好，就不睡了直接返回重试；这避免了"事件已处理但等待者没看见"的丢失唤醒；
- 返回 `VM_FAULT_RETRY` 并释放 `mmap_lock`。恢复执行后缺页指令重试，此时 PTE 已存在，走正常快速路径。

`userfaultfd_ctx` 里有四条等待队列（`include/linux/userfaultfd_k.h`）：

```c
struct userfaultfd_ctx {
	/* waitqueue head for the pending (i.e. not read) userfaults */
	wait_queue_head_t fault_pending_wqh;
	/* waitqueue head for the userfaults */
	wait_queue_head_t fault_wqh;
	/* waitqueue head for the pseudo fd to wakeup poll/read */
	wait_queue_head_t fd_wqh;
	/* waitqueue head for events */
	wait_queue_head_t event_wqh;
	...
	struct rw_semaphore map_changing_lock;
	atomic_t mmap_changing;
	struct mm_struct *mm;
};
```

`fault_pending_wqh` 放"还没被用户态读走"的 fault：它同时是 `read()` 的队列和缺页线程等待的队列；用户态 `read()` 时会把条目从 pending 移到 `fault_wqh`，`wake_up_poll(&ctx->fd_wqh)` 通知管理者，随后管理者响应时按区间唤醒等待者。`map_changing` 保护 unmap/remap/fork 等非协作事件期间不发生并发的 uffd 操作。

## Manager-Side Operations

管理者主循环通常是：

```text
poll(uffd, POLLIN) → read(uffd, &msg, sizeof(msg))
  → msg.arg.pagefault.address / flags
  → 选择 UFFDIO_COPY / ZEROPAGE / CONTINUE / WRITEPROTECT
  → 失败处理（页已被别人填好 → -EEXIST；地址已解除注册 → -ENOENT / -EINVAL）
```

主要 ioctl：

| ioctl | 作用 | 关键点 |
| :-- | :-- | :-- |
| `UFFDIO_COPY` | 从 `src` 拷一页（或多页）到目标地址并装 PTE | 源/目标按页对齐；目标 PTE 已存在返回 `-EEXIST`；hugetlb 路径走 `mfill_atomic_hugetlb()` |
| `UFFDIO_ZEROPAGE` | 装一个零页，不拷贝 | 常用于 BSS/新分配页 |
| `UFFDIO_CONTINUE` | 用于 MINOR：把已存在的 page cache 页装入 PTE | 页必须已在页缓存；不分配新页 |
| `UFFDIO_WRITEPROTECT` | `mode=1` 设写保护，`mode=0` 解除 | 用于 WP 模式；`UFFD_FEATURE_WP_ASYNC` 下可不通知 |
| `UFFDIO_POISON` | 在该页安装 hwpoison 标记 | 让访问该地址的进程收到 `SIGBUS`/机器检查，用于内存故障模拟/隔离 |
| `UFFDIO_WAKE` | 只唤醒指定区间的等待者 | 适用于"处理完成但没有装新页"（如 WP 解除）的场景 |
| `UFFDIO_MOVE` | 把源范围内容移到目标范围 | 用于虚拟机内存回收/压缩（需要 `UFFD_FEATURE_MOVE`） |

`mfill_atomic()` 是 COPY/ZEROPAGE/CONTINUE/POISON 的共同实现：按页遍历，遇到 hugetlb VMA 交给 `mfill_atomic_hugetlb()`；普通 VMA 调 `mfill_establish_pmd()` 处理页表层级，再 `mfill_atomic_pte()` 按模式分派到 `mfill_atomic_pte_copy()`/`zeropage`/`continue`/`poison`；每页 `cond_resched()`，有致命信号返回 `-EINTR`。返回的是拷贝字节数，部分成功时调用者要按返回值推进地址并重试剩余部分。

## Synchronization and Edge Cases

**1. 事件与缺页的效率**：管理者可能一次处理多页，但每个缺页线程都独立发一条 `uffd_msg`。如果大量线程同时缺页，`read()` 会串行拿到一堆同地址的 fault；`UFFDIO_COPY` 第二个到达的线程会得到 `-EEXIST`，管理者应把它视作"已解决"跳过而不是当作错误退出。

**2. fork/remap/remove/unmap 事件**：开启 `UFFD_FEATURE_EVENT_FORK` 后，目标进程 fork 时监听者会收到 `UFFD_EVENT_FORK`（携带新 uffd fd）——因为子进程继承了 VMA 与 uffd 注册，管理者必须决定是否接管子进程；`UFFD_EVENT_REMAP` 在 `mremap()` 时报告新地址，`UFFD_EVENT_REMOVE` 在 `madvise(MADV_REMOVE)` 时报告，`UFFD_EVENT_UNMAP` 在 unmap 时报告。这些事件带有 `mmap_changing` 语义：在事件处理期间不允许对目标 mm 做 uffd 填充操作（返回 `-EAGAIN` 或阻塞），防止地址空间在脚下变化。

**3. 关闭 uffd**：`userfaultfd_release()` 会把 `ctx->released` 置真并唤醒所有等待者，之后缺页线程检查到 `released` 会返回重试而不是无限睡眠；已注册 VMA 的 `userfaultfd_ctx` 被清除（`userfaultfd_reset_ctx()`）。正在等待的线程被唤醒后会重试缺页，此时 VMA 不再归 uffd 管，按普通缺页处理。

**4. SIGBUS 语义**：默认情况下管理者不响应，缺页线程会一直睡；开启 `UFFD_FEATURE_SIGBUS` 后，没有管理者处理的缺页（或 uffd 已关闭）直接以 `SIGBUS` 结束，适合"只需要监控不希望阻塞"的场景。反之，如果没有这个特性且有 `VM_UFFD_MISSING` 但管理者退出了，线程会卡在 `handle_userfault()` 里，表现为 `wchan=handle_userfault`——这是线上最常见的事故形态。

**5. 并发 unmap 与 mmap_lock**：`handle_userfault()` 在睡眠前必须释放 `mmap_lock`（否则 unmap 会被卡住），所以返回 `VM_FAULT_RETRY`。同时 `ctx->released` 与 `ctx->mm` 引用计数保证睡眠期间 uffd 关闭/进程退出不会 UAF。

## Post-Copy Live Migration: How It Uses UFFD

post-copy 迁移的步骤（QEMU 的 `postcopy-ram`）：

1. 目标端启动虚拟机，但内存尚未迁移；QEMU 为每块客户机内存注册 `UFFDIO_REGISTER_MODE_MISSING`；
2. 目标端 CPU 开始运行客户机 vCPU；访问未迁页时 vCPU 线程陷入 `handle_userfault()` 睡眠；
3. QEMU 的迁移线程从源端请求该页（按页号），收到后 `UFFDIO_COPY` 装入并唤醒 vCPU；若页已在别处被填过，`-EEXIST` 忽略；
4. 全部页迁完后取消注册。若迁移失败，目标端可以把已迁页回传给源端"rollback"。

关键难点与对策：

- **页故障串行化**：多个 vCPU 同时访问同一未迁页会产生多个 fault，QEMU 用地址去重表合并请求，避免向源端发多次请求；
- **脏页/写保护**：post-copy 期间源端可能继续写页，QEMU 通过源端页表写保护或 WP 模式追踪脏页并同步；
- **balloon/THP**：迁移大页需要按大页粒度注册 `UFFD_FEATURE_MISSING_HUGETLBFS`，`UFFDIO_COPY` 一次填整张大页；
- **迁移线程优先级**：fault 处理线程必须高优先级且不能被内存分配阻塞，否则 vCPU 长时间挂起导致客户机 watchdog 超时。

## CRIU and Lazy Restore

CRIU 恢复进程时：

1. 读取镜像里的 VMA 列表，用 `mmap`/`mmap(MAP_FIXED)` 建立占位映射（`MAP_NORESERVE` 或 `PROT_NONE`）；
2. 对需要按需恢复的 VMA 注册 `UFFDIO_REGISTER_MODE_MISSING`；
3. 进程继续运行，首次触碰某页时 CRIU 收到 fault，从镜像文件 `pread()` 页内容后 `UFFDIO_COPY`（或 `UFFDIO_ZEROPAGE`）填入；
4. 恢复完成后取消注册。

对 shmem/hugetlbfs 映射，CRIU 可用 MINOR + `UFFDIO_CONTINUE` 减少拷贝：页已在页缓存时只补 PTE。CRIU 还会用 `UFFD_FEATURE_EVENT_FORK` 接管恢复过程中 fork 出的子进程。注意 CRIU 恢复的进程若在 uffd 管理者退出后继续运行，缺页会直接 SIGBUS 或永久睡眠，因此 CRIU 必须保证 daemon 生命周期覆盖整个恢复进程。

## User-Space Runtime and Testing

- **惰性内存提交**：运行时用 `mmap` 大块 PROT_NONE/未映射区并注册 MISSING，首次访问时由运行时决定是分配物理页、映射文件还是返回错误（类似 Windows 的 `MEM_COMMIT` 语义）；`UFFDIO_ZEROPAGE` 比 `mmap(MAP_ANONYMOUS)` 更可控，因为可以按页限制并发；
- **对象追踪/GC**：WP 模式把对象页设为只读，首次写触发 fault 记录脏对象；异步 WP（`WP_ASYNC`）把脏位留给硬件，适合高吞吐场景；注意 WP 不改变内存内容，只是页表权限；
- **测试与调试**：`/tools/testing/selftests/mm/uffd-*` 是官方回归测试；`userfaultfd` 的 fault 注入还能模拟"慢页/缺页延迟"，压测应用对缺页的容错；
- **限制**：`vm.unprivileged_userfaultfd=0` 时非特权进程调用 `userfaultfd()` 返回 `EPERM`（需 `CAP_SYS_PTRACE` 或使用 `/dev/userfaultfd`）；容器 runtime 默认 seccomp profile 往往会拦截 `userfaultfd()` 系统调用，需要显式放行或使用设备节点。

## Troubleshooting

| 现象 | 原因 | 排查 |
| :-- | :-- | :-- |
| 进程卡住，`wchan` 为 `handle_userfault` | 管理者没读/没响应 fault，或已退出但未关闭 uffd | `ls -l /proc/<pid>/fd` 看 uffd fd；`cat /proc/<pid>/stack`；检查管理者日志 |
| `read(uffd)` 返回 `-EAGAIN` | uffd 设为非阻塞且当前没有待处理 fault | 用 `poll()` 等 `POLLIN` 再读，或改用阻塞 fd |
| `UFFDIO_COPY` 返回 `-EEXIST` | 目标页已被其他线程/管理者填好 | 当作成功跳过，继续处理下一地址 |
| `UFFDIO_COPY` 返回 `-ENOENT`/`-EINVAL` | 地址未注册、VMA 已 unmap、区间越界或未按页对齐 | 检查 `UFFDIO_REGISTER` 的 range 与 mode；看是否有 `UFFD_EVENT_UNMAP/REMOVE` |
| `userfaultfd()` 返回 `-EPERM` | `vm.unprivileged_userfaultfd=0` 且无 `CAP_SYS_PTRACE`，或 seccomp 拦截 | `sysctl vm.unprivileged_userfaultfd`；`grep Seccomp /proc/<pid>/status`；改用 `/dev/userfaultfd` |
| 管理者 `poll` 不到事件 | 缺页不是 MISSING（比如页已在 page cache，需要 MINOR）或 VMA 未真正注册 | 检查注册 mode 与 fault 类型；用 `UFFD_FEATURE_THREAD_ID` 看触发线程 |
| 迁移后客户机卡死 | 页请求丢失/源端连接断；vCPU 永久睡眠 | 迁移线程日志、QEMU tracepoint `kvm_uffd_*`；确认所有 page fault 都有响应或走 SIGBUS 回退 |

**内核观测**：`tracepoints/syscalls/sys_enter_userfaultfd`、`userfaultfd` 相关 tracepoint（内核配置允许时）；`/proc/<pid>/fdinfo/<uffd>` 显示注册范围与待处理 fault 数（不同版本字段略有差异）；崩溃分析用 `crash` 查 `userfaultfd_ctx` 的 `fault_pending_wqh` 链表。

## Links

- [内存管理总览](/docs/CS/OS/Linux/mm/README.md)
- [HugeTLB](/docs/CS/OS/Linux/mm/HugeTLB.md)
- [vm 与缺页](/docs/CS/OS/Linux/mm/vm.md)
- [mmap](/docs/CS/OS/Linux/mm/mmap.md)
- [Page Cache](/docs/CS/OS/Linux/mm/PageCache.md)
- [等待队列](/docs/CS/OS/Linux/Lock/waitqueue.md)

## References

1. [Linux 7.2.7 mm/userfaultfd.c](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/mm/userfaultfd.c?h=v7.2.7)
2. [Linux 7.2.7 include/uapi/linux/userfaultfd.h](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/include/uapi/linux/userfaultfd.h?h=v7.2.7)
3. [Linux 7.2.7 include/linux/userfaultfd_k.h](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/include/linux/userfaultfd_k.h?h=v7.2.7)
4. [userfaultfd(2) man page](https://man7.org/linux/man-pages/man2/userfaultfd.2.html)
5. [Userfaultfd Documentation](https://docs.kernel.org/admin-guide/mm/userfaultfd.html)
6. [Postcopy Migration](https://www.qemu.org/docs/master/devel/migration/postcopy.html)
