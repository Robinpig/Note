## Introduction

版本基线 **v7.2.7**。

进程间通信（IPC）要解决的是：**进程的地址空间彼此隔离，如何交换数据、传递事件、共享资源**。内核给出的不是单一答案，而是一组在“拷贝次数、是否经过内核、有无边界、能否跨机、生命周期由谁管”上各有取舍的机制。理论抽象（竞态、临界区、信号量）见 [InterProcess Communication](/docs/CS/OS/process.md?id=interprocess-communication)，同步原语（锁、futex）见 [Lock](/docs/CS/OS/Linux/Lock/README.md)。

先把选择地图摆出来：

| 机制 | 方向 | 跨主机 | 数据边界 | 每次传输是否经内核 | 典型场景 |
| :-- | :-- | :-- | :-- | :-- | :-- |
| [pipe 匿名管道](#pipe-ring-buffer-and-page-buffers) | 单向 | 否 | 字节流 | 是（用户↔内核页两次拷贝） | 父子进程、shell 管道 |
| FIFO 命名管道 | 单向 | 否 | 字节流 | 是 | 无亲缘关系进程，路径可寻址 |
| 消息队列（POSIX/SysV） | 双向 | 否 | 保留消息边界 | 是 | 结构化小消息、内核缓冲 |
| [共享内存](#shared-memory-shmem-and-hugetlb) | 双向 | 否 | 裸内存 | 否（仅建立映射时） | 最高吞吐，需自建同步 |
| 信号量（SysV/POSIX） | 事件/计数 | 否 | 无数据 | 是（慢路径） | 共享内存的配套互斥与计数 |
| [socket（AF_UNIX）](#af_unix-socket-and-fd-passing) | 双向 | 否/是 | 字节流或数据报 | 是 | 通用、可传 fd、可跨网络 |
| 信号 | 单向事件 | 否 | 无数据（可带少量信息） | 是 | 通知、控制（见 [signal](/docs/CS/OS/Linux/proc/signal.md)） |

选择顺序通常是：**同机高吞吐 → 共享内存 + 信号量/futex；通用与跨机 → socket；简单父子 → pipe**。

## Pipe: Ring Buffer and Page Buffers

管道是最常用的 IPC，也是把“缓冲 + 同步 + 唤醒”打包得最完整的一个：`pipe()` 返回一对 fd，写端写入、读端读出；用户只看见字节流，内核里却是一个**以页为单位的环形缓冲槽队列**。

<div style="text-align: center;">

![管道 IPC：环形槽位与页级缓冲](../img/linux-ipc-pipe.svg)

</div>

<p style="text-align: center;">图 1. 管道 IPC：左卡是 pipe_inode_info 的环形账本（head/tail/max_usage/rd_wait/wr_wait）；中卡是 pipe_buffer 与写入合并、包模式；右卡是满/空阻塞与唤醒；下方是读图要点。</p>

### 数据结构：环形槽位 + 页指针

`pipe_inode_info`（`include/linux/pipe_fs_i.h`）是管道的控制块：

```c
struct pipe_inode_info {
	struct mutex mutex;
	wait_queue_head_t rd_wait, wr_wait;

	union pipe_index;

	unsigned int max_usage;
	unsigned int ring_size;
	unsigned int nr_accounted;
	unsigned int readers;
	unsigned int writers;
	unsigned int files;
	unsigned int r_counter;
	unsigned int w_counter;
	bool poll_usage;
	...
	struct page *tmp_page[2];
	...
	struct pipe_buffer *bufs;
	struct user_struct *user;
	...
};
```

三个关键点：

- **`bufs` 是指针数组**，数组长度 `ring_size`，真正用到的槽数上限是 `max_usage`（默认 `PIPE_DEF_BUFFERS = 16`，即默认容量 16 页 / 64 KiB，可 `fcntl(fd, F_SETPIPE_SZ, size)` 调整，向上取整到页和 2 的幂，上限受 `/proc/sys/fs/pipe-max-size` 和用户页配额限制）。
- **`head` 与 `tail` 是单调递增的索引**，取槽时 `pipe_buf(pipe, i)` 用 `bufs[i & (ring_size - 1)]` 映射到环形数组；空队列 `head == tail`，满队列由 `pipe_full(head, tail, max_usage)` 判断。索引不回绕，避免空/满歧义。
- **`rd_wait` / `wr_wait` 两条等待队列**分别挂读者和写者：队列空时读者睡在 `rd_wait`，队列满时写者睡在 `wr_wait`。读写都用 `pipe->mutex` 串行化（历史上是 spinlock，现在因为可能睡眠/分配页改成 mutex），阻塞前先释放锁、挂等待队列，被唤醒后重新抢锁再检查条件——这是“检查—睡眠—重检”循环的标准写法，防止丢失唤醒。

### pipe_buffer：一个槽装一页

```c
struct pipe_buffer {
	struct page *page;
	unsigned int offset, len;
	const struct pipe_buf_operations *ops;
	unsigned int flags;
	unsigned long private;
};
```

每个槽并不内嵌数据，而是**指向一个 `struct page`**，`offset`/`len` 标出页内有效区间，`ops` 描述这块缓冲的所有权与释放方式。普通匿名写（`pipe_write` 走 `anon_pipe_buf_ops`）时，内核从 `tmp_page[]` 预分配缓存或新分配一页，用 `copy_page_from_iter()` 把用户数据拷进页里，再把这个槽挂到 `head`。

这条路径有两个重要细节：

1. **小写合并（PIPE_BUF_FLAG_CAN_MERGE）**：如果管道非空、最后一块 buffer 允许合并、且页内剩余空间够，`pipe_write()` 直接把新数据追加到前一个页的尾部，而不是新占一个槽：

```c
	if (chars && !was_empty) {
		struct pipe_buffer *buf = pipe_buf(pipe, head - 1);
		int offset = buf->offset + buf->len;

		if ((buf->flags & PIPE_BUF_FLAG_CAN_MERGE) &&
		    offset + chars <= PAGE_SIZE) {
			...
			ret = copy_page_from_iter(buf->page, offset, chars, from);
			...
			buf->len += ret;
```

合并只对匿名可写页开启，`splice` 进来的页缓存页、只读页没有这个标志——这既是性能优化，也是 Dirty Pipe（CVE-2022-0847）之后安全修复的落点：不能把用户写合并到本不该修改的页缓存页里。

2. **包模式（`O_DIRECT` 设置 `pipe2` 时）**：`is_packetized(filp)` 为真时 `buf->flags` 置 `PIPE_BUF_FLAG_PACKET`，不参与合并，每次 `write` 形成独立的一条“消息”，读端一次 `read` 不会跨包拼接；NTP、systemd 的 sd_notify 等依赖这个语义。

### 阻塞、EOF、SIGPIPE

`pipe_write()` 开头检查读者数：

```c
	if (!pipe->readers) {
		if ((iocb->ki_flags & IOCB_NOSIGNAL) == 0)
			send_sig(SIGPIPE, current, 0);
		ret = -EPIPE;
		goto out;
	}
```

- **无读者**：写者收到 `SIGPIPE`，系统调用返回 `-EPIPE`（进程若忽略/捕获 SIGPIPE 就能看到错误码）；shell 里 `yes | head` 就是靠这个机制让 `yes` 退出。
- **无写者 + 队列空**：读者读到 EOF（返回 0）而不是阻塞。
- **满/空阻塞**：非阻塞 fd（`O_NONBLOCK`）返回 `-EAGAIN`；阻塞 fd 挂到对应等待队列；有信号打断返回 `-ERESTARTSYS`。
- **原子性**：POSIX 保证不超过 `PIPE_BUF`（Linux 为 4096）的单次写是原子的，多个写者不会把一条消息交错拆散；超过后写者可能因为缓冲区满被拆成多次写入，不保证原子。

### 零拷贝：splice 与 pipe_buffer 所有权

管道另一个身份是**内核内部的页搬运转发站**：`splice()` / `sendfile()` 把文件页缓存、socket、管道互连时，不需要把数据拷进用户态。做法是让 `pipe_buffer` 直接引用源页（`ops` 指向 `page_cache_pipe_buf_ops` 或 socket 的 `skb_pipe_buf_ops`），并调用 `pipe_buf_operations`：

- `confirm()`：确认页内数据仍有效（例如页缓存页还在、没被回写/截断）；
- `try_steal()`：确认可以“偷走”这个 buffer（不复制），需要 `confirm()` 先通过；
- `release()`：读端消费完后释放页引用（`put_page` 或归还 `tmp_page`）。

`pipe_buf_confirm()` 失败时 `splice` 走复制回退。正因为引用可能来自页缓存，`splice` 后不能假设管道里的是“私有匿名页”，这也是合并标志必须严格受控的原因。

## Shared Memory: shmem and HugeTLB

`mmap(MAP_SHARED)` 或 `shm_open()` + `mmap()` 把同一组物理页映射进多个进程：**建好映射之后传输完全不经过内核**。实现上它落在 `shmem`/`tmpfs` 的 `address_space`：

- **POSIX 共享内存**：`shm_open()` 在 `/dev/shm`（tmpfs 挂载点）创建文件，`ftruncate()` 定大小，`mmap()` 映射；`shm_unlink()` 只删名字，已映射的进程仍能访问，最后一个引用释放才回收页。
- **SysV 共享内存**：`shmget()` 创建段（内部同样是 tmpfs 内核文件），`shmat()` 映射进进程地址空间，`shmdt()` 解除映射，`shmctl(IPC_RMID)` 标记销毁。一个段可以被多个进程在**不同虚拟地址**上映射，所以共享结构体里不能放指针。
- **大页共享内存**：`shmget(..., SHM_HUGETLB, ...)` 或 `memfd_create("name", MFD_HUGETLB)` 使用 [HugeTLB](/docs/CS/OS/Linux/mm/HugeTLB.md) 页；需要预留 `nr_hugepages` 或按 NUMA 节点配置，否则失败。
- **匿名共享**：`memfd_create()` 得到 `/memfd:name (deleted)` 的 fd，可 `SCM_RIGHTS` 传给其他进程再 mmap；容器运行时和 Wayland 常用。`MAP_SHARED | MAP_ANONYMOUS` 的页则可以 fork 后共享，父进程写子进程可见，是 fork COW 的“显式反例”。

**共享内存本身不提供同步**：内核只负责映射同一批页，谁先写谁后写、避免并发破坏，得用 `pthread_mutexattr_setpshared()` 的进程共享 mutex、POSIX 无名/有名信号量，或基于共享内存字的 [futex](/docs/CS/OS/Linux/Lock/futex.md)。常见错误：

1. 把内含指针、`std::string`、虚表的对象放进共享区——不同进程映射基址不同，指针全部失效；
2. 以为 `shm_unlink` 立刻释放内存——它只删目录项，引用计数归零才真正回收；
3. 忘了锁的销毁/健壮性——持有者崩溃后其他进程永久死锁，需要用 robust mutex 或 `PTHREAD_MUTEX_ROBUST`（内核在持有者退出时用 `FUTEX_OWNER_DIED` 唤醒等待者）。

`/proc/sys/kernel/shmmax`、`shmall`、`SHMMNI` 控制 SysV 段大小/总量/数量；`df -h /dev/shm` 看 POSIX 共享内存容量（默认物理内存一半）。

## Message Queues and Semaphores

消息队列适合“**少量结构化消息 + 保留边界**”：

- **POSIX 消息队列**：`mq_open`/`mq_timedsend`/`mq_timedreceive`，每条消息有优先级，靠 `/dev/mqueue`（mqueue 文件系统）暴露，大小由 `RLIMIT_MSGQUEUE` 与 `msg_max`/`msgsize_max` 约束；现在的实现通常建在 tmpfs 上的文件里。
- **SysV 消息队列**：`msgget`/`msgsnd`/`msgrcv` 维护有界链表，按消息类型匹配接收（`msgtyp` 0 表示取第一条、>0 指定类型、<0 取 ≤ 绝对值的最高优先级类型），限制在 `/proc/sys/kernel/msgmax`、`msgmnb`、`msgmni`。新项目一般不用，但很多遗留监控/数据库工具仍依赖它。
- 选型上，现代系统更常用 **socket（AF_UNIX/UDP）+ 用户态队列/中间件** 来做有边界的消息，因为它们可跨机、可协议演进，而 SysV/POSIX mqueue 是单机、内核驻留的。

信号量是“没有数据、只有计数”的 IPC：`sem_open`（POSIX 有名信号量，落在 `/dev/shm/sem.*`）、`sem_init(pshared=1)`（未命名，需放共享内存）、SysV `semget`/`semop`。POSIX 信号量快路径在用户态做原子加减，阻塞时落入 futex；SysV 信号量在内核 syscall 里完成。它的典型用途不是传递数据，而是**给共享内存配一把跨进程的锁/计数闸门**。

## AF_UNIX Socket and FD Passing

`AF_UNIX` 域套接字在同一台机器上提供与网络 socket 一致的读写接口（`socket`/`bind`/`listen`/`accept`、数据报、`O_NONBLOCK`、`epoll`），但数据走内核内存直接复制，不经过 TCP/IP 协议栈，延迟与吞吐都优于手工管道。

它最有价值的能力是**传递文件描述符和凭据**：

- `SCM_RIGHTS`：发送方 `sendmsg()` 把 fd 放进控制消息，内核把文件对象指针从发送进程 fd 表取出来，封装在 `scm_fp_list` 里随消息排队；接收方 `recvmsg()` 时内核在接收进程的 fd 表里**新装一个 fd**（指向同一个 `struct file`，引用计数加一）。这是 systemd、D-Bus、容器运行时（runc/containerd 传递 pty、netns 文件）的标准做法。
- `SCM_CREDENTIALS`：内核在接收端自动填充发送进程的 pid/uid/gid，SO_PASSCRED 打开后可校验对端身份，用于 D-Bus 的权限验证。
- 发送失败/接收方 fd 表满时，内核发送 `MSG_CTRUNC` 或返回 `EMFILE`，`SCM_RIGHTS` 不会“丢一半 fd”。

注意 `SCM_RIGHTS` 传递的是**当前进程内核 fd 表的槽位**，不是文件路径：接收方拿到的 fd 与发送方指向同一 open file description，共享文件偏移与 status flags；套接字本身仍受 `unix(7)` 的 `SO_SNDBUF`/`SO_RCVBUF` 和 `/proc/sys/net/unix/max_dgram_qlen` 限制。`/proc/net/unix` 列出所有 UNIX 域套接字及其 inode、路径、状态，调 socket 泄漏时先看它。

## Comparing IPC Mechanisms in Practice

把几种机制放在一起按工程指标比较：

| 关注点 | pipe | AF_UNIX stream | AF_UNIX dgram | 共享内存 |
| :-- | :-- | :-- | :-- | :-- |
| 拷贝次数 | 写 1 次入内核 + 读 1 次 | 类似，可按消息边界 | 每次一包，有长度上限 | 建立映射后 0 |
| 同步对象 | 1 写者/1 读者 | 多连接、全靠内核缓冲 | 多发送者、保消息边界 | 自建锁 |
| 传 fd | 不能 | 能（SCM_RIGHTS） | 能 | 不能（用 memfd 替代） |
| 背压 | 缓冲满即阻塞写者 | 缓冲满阻塞/`EAGAIN` | 类似 | 无，需自己流控 |
| 生命周期 | 随 fd 引用关闭 | 随 fd/路径 | 随 fd/路径 | 随内核对象引用 |
| 适用 | 父子、流式管道 | RPC、本地服务、传 fd | 通知/控制消息 | 大数据块、低延迟共享 |

工程上常见的组合是：**用 AF_UNIX/Socket 做控制面（传 fd、发命令、鉴权），用共享内存做数据面（大缓冲零拷贝）**，例如 Wayland（socket 传 `SCM_RIGHTS`，共享内存/GBM 传像素缓冲）、显示服务器与数据库连接池。

## Observability and Troubleshooting

- **管道**：`ls -l /proc/<pid>/fd` 看到 `pipe:[inode]`，同一个 inode 出现两次即读写两端；`lsof -p PID | grep pipe`；`strace -e trace=pipe,read,write` 看阻塞与 `EPIPE`；`fcntl(F_GETPIPE_SZ)` 查看当前容量。
- **共享内存**：`ipcs -m`（SysV 段、attach 数、权限、大小）、`ipcs -q`/`-s`、`ls -l /dev/shm`、`/proc/sysvipc/shm`、`df -h /dev/shm`。`ipcs` 看到 `nattch` 不降通常是进程没 `shmdt` 或异常退出。
- **UNIX socket**：`ss -xap`、`cat /proc/net/unix`；大量 `CLOSE-WAIT`/队列满查 `SO_RCVBUF` 与对端是否在读；fd 泄漏看 `/proc/<pid>/fd` 数量与 `fs.file-max`。
- **消息队列**：`/proc/sys/fs/mqueue/*`、`ipcs -q`、`/dev/mqueue`。
- 内核观测：`perf trace -e pipe,pipe2,socketpair,shmget,msgsnd`；`bpftrace` 挂 `kprobe:pipe_write` 统计延迟与阻塞次数。

## Summary

| 机制 | 内核核心对象/路径 | 一句话记住 |
| :-- | :-- | :-- |
| pipe | `pipe_inode_info` + `pipe_buffer[]`（页指针环） | 缓冲和阻塞都封装好；默认 16 页可调，小写合并、包模式不合并 |
| splice | `pipe_buf_operations->confirm/try_steal` | 管道可当零拷贝页搬运管道，页引用所有权靠 ops 管 |
| 共享内存 | tmpfs/shmem `address_space` + `mmap` | 映射后零拷贝，但同步、指针、生命周期全得自己负责 |
| 消息队列 | SysV/POSIX mqueue | 保留消息边界的小消息队列，新系统多用 socket 替代 |
| 信号量 | POSIX sem / SysV semop | 无数据，只做跨进程计数与互斥，常配共享内存 |
| AF_UNIX | `unix_sock` + `scm_fp_list` | 本地 socket 接口 + `SCM_RIGHTS` 传 fd + 凭据校验 |

## Links

- [processes](/docs/CS/OS/Linux/proc/process.md)
- [Processes 知识地图](/docs/CS/OS/Linux/proc/README.md)
- [pthread](/docs/CS/OS/Linux/proc/pthread.md)
- [InterProcess Communication（理论）](/docs/CS/OS/process.md?id=interprocess-communication)
- [Lock（内核同步）](/docs/CS/OS/Linux/Lock/README.md)
- [跨进程同步](/docs/CS/OS/Linux/Lock/ipc-sync.md) — 共享内存配什么锁、崩溃了怎么办
- [futex](/docs/CS/OS/Linux/Lock/futex.md)
- [signal](/docs/CS/OS/Linux/proc/signal.md)
- [socket](/docs/CS/OS/Linux/net/socket.md)
- [HugeTLB](/docs/CS/OS/Linux/mm/HugeTLB.md)

## References

1. [Kernel source: fs/pipe.c (v7.2.7)](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/fs/pipe.c?h=v7.2.7)
2. [Kernel source: include/linux/pipe_fs_i.h (v7.2.7)](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/include/linux/pipe_fs_i.h?h=v7.2.7)
3. [Kernel source: net/core/scm.c (v7.2.7)](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/net/core/scm.c?h=v7.2.7)
4. [Linux man-pages: pipe(7)](https://man7.org/linux/man-pages/man7/pipe.7.html)
5. [Linux man-pages: unix(7)](https://man7.org/linux/man-pages/man7/unix.7.html)