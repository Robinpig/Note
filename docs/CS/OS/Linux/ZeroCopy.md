## Introduction

版本基线 **v7.2.7**。

“零拷贝”（Zero-copy）指的是**避免 CPU 在内存缓冲区之间搬运数据**，不是字面上“一次拷贝都没有”。磁盘/网卡与内存之间的 DMA 仍然必须发生；零拷贝要消除的是用户态缓冲区与内核缓冲区之间那一两次 `copy_to_user`/`copy_from_user`，以及围绕它们的系统调用与上下文切换。文件服务器、消息队列、代理、抓包/转发这些 CPU 被 `memcpy` 吃满的场景，靠的正是这一层优化。

先用一次“读文件再发网络”的路径把代价算清楚：

| 方式 | DMA 拷贝 | CPU 拷贝 | 系统调用切换（单次发送） | 核心机制 |
| --- | --- | --- | --- | --- |
| `read()` + `write()` | 2（磁盘→页缓存、socket→网卡） | 2（页缓存→用户、用户→socket） | 4（read 进出各 1 + write 进出各 1） | 最通用，需用户态处理数据 |
| `mmap()` + `write()` | 2 | 1（映射页→socket） | 2 | 省一次 CPU 拷贝；有缺页/TLB/`SIGBUS` 成本 |
| `sendfile()` | 2 | 0（页缓存页引用进 skb） | 2 | 内核内转发，文件→socket |
| `splice()` 文件→pipe→socket | 2 | 0 | 每个 splice 2 | 以 `pipe_buffer` 为引用的通用拼接 |
| `MSG_ZEROCOPY` 用户缓冲发送 | 2 | 0（用户页经 GUP pin 给 NIC） | 2 + 完成通知 | 用户态自定义缓冲直接交给协议栈 |

<div style="text-align: center;">

![零拷贝数据路径：让 CPU 不再搬数据](../img/linux-zerocopy.svg)

</div>

<p style="text-align: center;">图 1. 零拷贝数据路径：左卡是传统 read+write 的 4 次拷贝与 4 次切换；中卡是 mmap、sendfile、splice/tee/vmsplice 三板斧；右卡是 MSG_ZEROCOPY、AF_XDP、PACKET_MMAP 与 io_uring；下方是页引用、pin 页与选型要点。</p>

## sendfile: Page Cache into Socket

`sendfile()` 把文件数据直接从输入 fd 送到输出 fd，最常见的组合是“`in_fd` 是普通文件、`out_fd` 是 socket”：

```c
ssize_t sendfile(int out_fd, int in_fd, off_t *offset, size_t count);
```

内核路径可以简化成：

1. `in_fd` 的文件页从 page cache 找（不在就触发 readahead/write_begin 后填充到 page cache）；
2. 内核通过 `splice`/`do_splice_direct` 把页引用挂到 `out_fd` 的 `pipe` 中转或直接构造 socket 的 `skb`（视输出类型）；
3. socket 发送路径把 `struct page` 放进 `skb_frag_t`（`skb_fill_page_desc`），TCP 分段复制的是**页描述符与偏移**，不是页里的数据；
4. 网卡 DMA 引擎按 `skb` 里的页地址去读数据发送（若网卡不支持 SG，则再经过线性化拷贝——这会偷偷把零拷贝打回原形，查 `ethtool -k` 的 `scatter-gather`/`tx-scatter-gather`）。

因此 `sendfile` 的“零”指的是**没有 CPU 把文件内容拷贝到用户态或从用户态拷回来**。它的限制同样明确：

- 输入 fd 必须能按页缓存访问（普通文件、tmpfs、部分块设备映射），不能是任意 fd；`sendfile` 不能用于两个普通文件之间的拷贝（要那样做用 `copy_file_range()`）；
- 输出 fd 若是 socket，发送完成后页缓存页仍被 `skb` 引用，**页在传输结束前不能释放**；如果此时文件被截断/改写，内核必须等页引用释放或触发 COW/等待，可能导致 `sendfile` 阻塞或返回部分字节；
- 页缓存里的页是**只读引用**到发送队列，而不是把页“送给”网卡永久占用；发送完引用计数归还，文件页继续待在页缓存里。

Java 的 `FileChannel.transferTo()` 在 Linux 上会优先走 `sendfile`，所以 Kafka、Tomcat 静态文件、Netty `DefaultFileRegion` 这类场景能吃到零拷贝红利：数据从 page cache 直接上网络，不经过 JVM 堆。

## splice, tee, vmsplice: Pipe as a Reference Conveyor

`splice()` 解决的是 `sendfile()` 覆盖不了的任意“两个 fd 之间搬数据”，但它有一个硬性条件：**源和目的至少有一个是 pipe**：

```c
ssize_t splice(int fd_in, loff_t *off_in, int fd_out, loff_t *off_out, size_t len, unsigned int flags);
ssize_t tee(int fd_in, int fd_out, size_t len, unsigned int flags);
ssize_t vmsplice(int fd, const struct iovec *iov, size_t nr_segs, unsigned int flags);
```

机制在 [IPC·管道](/docs/CS/OS/Linux/proc/IPC.md?id=pipe-ring-buffer-and-page-buffers) 里已经出现过：pipe 的每个 `pipe_buffer` 持有 `struct page *page` 和 `offset/len`，再加一个 `ops` 描述页的所有权：

- `splice(file_fd, ..., pipe_fd, ...)`：从 page cache 取页，把页引用放进 pipe buffer（`page_cache_pipe_buf_ops`），**不拷贝页内容**；
- `splice(pipe_fd, ..., socket_fd, ...)`：把 pipe buffer 交给 socket 发送队列，`splice` 消费 pipe 槽位，socket 侧用 `skb` 引用该页；
- `tee()`：把 pipe 的每个 buffer **复制一份引用**给另一个 pipe，不消费源 pipe，适合多消费者/广播；`tee` 两边都必须是 pipe；
- `vmsplice()`：把用户态的 `iovec` 映射成 pipe buffer（`user_page_pipe_buf_ops`）。默认情况下内核只是**引用**用户页而不复制（pin 住），因此调用者必须保证在消费完成前不能修改/释放这块用户内存，否则会损坏数据（或由 `SPLICE_F_GIFT` 显式把页“送”给内核）；`vmsplice` 的页不能是任意映射的 `VM_IO`/特殊页，否则返回 `-EFAULT`；
- **splice 的页确认**：`pipe_buf_confirm()` 在消费前确认页缓存页仍有效（没被截断、没被写坏），失败则回退到复制或报错。这是“零拷贝页引用”必须处理的一致性代价。

管道容量在这里直接决定吞吐：pipe 满时 `splice` 会阻塞或返回 `-EAGAIN`；大文件接力时循环 `splice` 直到 EOF，或调大 `F_SETPIPE_SZ`（受 `pipe-max-size` 限制）。另外 `splice` 从 socket 读到 pipe 也常用在代理场景，但并不是所有协议/驱动都支持零拷贝接收，失败时内核会退回复制。

## copy_file_range and Reflink

`copy_file_range(old_fd, old_off, new_fd, new_off, len, flags)` 是**同一文件系统内**复制文件区间的系统调用，和 `sendfile` 的区别是两端都可以是普通文件：

- 支持的文件系统（btrfs、xfs、ext4 部分场景、overlayfs 等）可以走 **reflink**：只复制 extent 元数据，两个文件共享同一批块，写时复制，数据零拷贝；
- 不支持 reflink 时退化为内核态复制（仍比 `read`+`write` 少两次用户态切换）；跨文件系统/网络文件系统可能返回 `EXDEV`/`EOPNOTSUPP`，需要回退到 `read/write`；
- 对数据库、备份、快照类应用，通过 `cp --reflink=auto` 或直接调用 `copy_file_range`/`ioctl(FICLONE)` 获得即时复制。

`FICLONE`/`FICLONERANGE` 是更明确的“只做 reflink，不支持就失败”的接口；`FIDEDUPERANGE` 是文件内去重。它们都依赖文件系统 extent 布局与 CoW 语义，和 [PageCache](/docs/CS/OS/Linux/mm/PageCache.md) 的脏页/回写协同工作。

## process_vm_readv/writev: Cross-Process Without Kernel Buffers

`process_vm_readv(pid, local_iov, liovcnt, remote_iov, riovcnt, flags)` 与 `process_vm_writev()` 让进程直接读写另一个进程的地址空间：

- 内核沿目标进程的 VMA 与页表找到页面，把数据直接拷进/拷出调用者的用户缓冲区；**没有“先拷进内核缓冲区再拷出”的中间态**；
- 权限受 `ptrace_may_access()` 约束（同 uid、dumpable 等），不是任意读别人内存；
- 适合 profiler/调试器/进程监控、跨进程大块共享数据的读写；对端地址变化（munmap/mremap）会导致 `-EFAULT`，跨进程同步仍需自己保证；
- 注意它仍是 CPU 拷贝（只是少了一次内核中转），真正跨进程零拷贝应使用 [共享内存](/docs/CS/OS/Linux/proc/IPC.md?id=shared-memory-shmem-and-hugetlb) 或 `memfd_create` + `SCM_RIGHTS` 传 fd 后 mmap。

## MSG_ZEROCOPY, AF_XDP, and PACKET_MMAP

前面几种都是“内核里的页（page cache/pipe）被引用”，如果数据原本就在**用户态缓冲区**（比如序列化好的消息、加密后的 TLS 记录），就需要把用户页直接交给协议栈/网卡：

### MSG_ZEROCOPY（TCP/UDP）

```c
int one = 1;
setsockopt(sock, SOL_SOCKET, SO_ZEROCOPY, &one, sizeof(one));
sendmsg(sock, &msg, MSG_ZEROCOPY);
```

内核在 `sendmsg` 时对用户缓冲做 `get_user_pages()`（GUP）**pin 住页**，把页引用挂到 skb 上交给 TCP/UDP；网卡 DMA 完成后释放引用，并通过 socket 的 error queue（`recvmsg(..., MSG_ERRQUEUE)` 的 `SO_EE_ORIGIN_ZEROCOPY` 完成通知）告诉应用“这段缓冲可以复用了”。要点：

- **发送返回不等于缓冲可复用**：应用必须等 completion 通知，否则提前改写缓冲会发送脏数据；
- 只有大块数据（通常 ≥ 数 KiB）摊销 GUP、pin、通知成本后才划算；小包反而更慢；
- 协议栈支持有限：TCP/UDP 有支持，某些封装/隧道/不支持 SG 的网卡会退化为复制；
- 长期/大量 pin 页会阻止页面回收、迁移、THP 合并，内存压力大时谨慎使用；
- `ethtool -k <dev> tx-scatter-gather` 必须是 on，否则网卡只能收线性 skb，零拷贝失效。

### AF_XDP 与 PACKET_MMAP

- **PACKET_MMAP**（`setsockopt(PACKET_RX_RING/PACKET_TX_RING)`）：抓包/发包时内核与用户态共享一块 `mmap` 出来的 `tpacket` 环形帧缓冲，包数据按帧放进环里，用户态直接读/写环，减少 `recvmsg` 拷贝。`tcpdump` 就是这类接口的使用者（libpcap 在 Linux 上默认走 TPACKET_V3）。
- **AF_XDP**：把用户态内存注册为 UMEM（由一组物理页组成），NIC 驱动通过 XDP 路径把收包直接 DMA 到 UMEM 的帧里，用户态通过 fill/completion/RX/TX 四个环形队列与内核协作。这是目前 Linux 用户态包处理（DPDK 之外的“内核协同”路线）的零拷贝路径，需要驱动支持 XDP_ZEROCOPY（否则自动回退 copy 模式）。
- **XDP generic/driver**：纯内核态 XDP 程序在驱动收包早期处理报文，`XDP_REDIRECT`/`bpf_redirect_map` 可把页直接转给另一网卡（devmap/cpumap），配合 [eBPF](/docs/CS/OS/Linux/Tools/eBPF.md) 的 `xdp_buff` 避免 skb 构造。

## DMA, IOMMU and the Hardware Boundary

零拷贝最终要落到“外设自己读写内存”：

- **DMA 引擎**：磁盘控制器、网卡按 descriptors（scatter-gather list）里的物理地址/IOVA 直接读写页，CPU 不参与每个字节的搬动。所谓“DMA copy”是设备做的，但仍占内存带宽。
- **IOMMU**：设备看到的地址是 IOVA，IOMMU 把它翻译成物理地址，既提供隔离（设备只能访问映射过的页），也让不连续物理页对设备呈现为连续 IOVA（SG 仍要求设备支持多段）。细节见 [IOMMU](/docs/CS/OS/Linux/dev/IOMMU.md) 与 [DMA](/docs/CS/OS/Linux/dev/DMA.md)。
- **页 pin 的代价**：`get_user_pages()`（见 [gup](/docs/CS/OS/Linux/mm/gup.md)）让页在 DMA 期间不能被回收/迁移；`FOLL_LONGTERM`/长期 pin 还会影响 [CMA](/docs/CS/OS/Linux/mm/CMA.md)、[THP](/docs/CS/OS/Linux/mm/THP.md)、内存热插拔与 [NUMA 平衡](/docs/CS/OS/Linux/mm/Numa.md)。这是所有用户态零拷贝（MSG_ZEROCOPY、vmsplice、AF_XDP、io_uring 固定缓冲）共同的底层约束。
- **非一致性 DMA 与 cache 维护**：设备与 CPU cache 不一致的平台上，流式 DMA 还要 `dma_map_*`/`dma_sync_*` 做 cache 刷新；DMA 结束后才能 CPU 读数据，否则读到旧缓存。

## io_uring and Fixed Buffers

[io_uring](/docs/CS/OS/Linux/IO/io_uring.md) 本身不是数据零拷贝，但它通过 **SQ/CQ 共享内存环**把系统调用开销降到接近零，并支持：

- `IORING_REGISTER_BUFFERS`（fixed buffers）：预先 pin 并注册用户缓冲，后续 `read`/`write`/`send`/`recv` 无需每次查页表/pin；
- `IOSQE_FIXED_FILE` / `IORING_OP_SEND_ZC`：组合提供“异步 + zero-copy 发送（基于 MSG_ZEROCOPY 语义）”，发送完成通过 CQE 通知；
- `IORING_OP_SPLICE`/`IORING_OP_SEND`：把零拷贝与异步提交模型结合起来。

在数据库、存储引擎、高性能代理中常见组合是“registered buffer + io_uring send_zc”，代价是固定缓冲的内存长期 pin，必须按进程/容器预算规划。

## When Zero-Copy Is Worth It

| 场景 | 推荐方案 | 理由与注意 |
| --- | --- | --- |
| 静态文件/对象存储下载 | `sendfile`（或 Java `transferTo`） | 最成熟；确认发送 socket 与网卡 SG 支持；大文件分片循环 sendfile |
| 代理转发（socket→socket） | `splice` 经 pipe 中转，或 `MSG_ZEROCOPY` | 内核转发用 splice；用户态协议处理用 ZC send 需管理完成通知 |
| 同机文件复制/备份 | `copy_file_range`/`FICLONE` | 支持 reflink 时秒级复制；跨文件系统要回退 |
| 跨进程共享大块数据 | `shm`/`memfd` + mmap | 映射后 0 拷贝，必须自建同步与生命周期管理 |
| 抓包/发包/网络转发 | PACKET_MMAP、AF_XDP、XDP | 需要驱动能力与用户态实现，调试复杂但吞吐最高 |
| 小消息/需要加工的数据 | 普通 `read`/`write` 或 `recv`/`send` | 零拷贝摊销不开，拷贝反而更便宜、更安全 |

## Pitfalls and Troubleshooting

- **以为用了 sendfile 就完全不拷贝**：`strace -e sendfile` 看返回字节数，若 socket 不支持/GSO 关闭/走 TLS 用户态加密，数据仍会经过用户态缓冲；`perf top` 看 `copy_user_generic`、`memcpy` 是否仍高。
- **MSG_ZEROCOPY 提前复用 buffer**：必须等 `MSG_ERRQUEUE` 的 completion；丢失通知或缓冲生命周期管理错误会发送错乱数据。
- **vmsplice 修改用户页**：内核引用用户页期间修改内容，接收方可能看到撕裂数据；要么复制、要么等消费完（`SPLICE_F_GIFT` 表示把页所有权送出，之后不能再访问）。
- **page cache 被截断导致 sendfile 阻塞/部分完成**：并发截断大文件时 sendfile 可能返回少于请求的字节数或 `EAGAIN`，调用方要循环并处理错误。
- **GUP pin 泄漏导致内存无法回收/CMA 分配失败**：检查 `/proc/<pid>/smaps`、`/proc/meminfo` 的 `Unevictable`/`Mlocked`、`/sys/kernel/debug/gup_test` 等；AF_XDP/io_uring fixed buffer 忘记 unregister 是常见根因。
- **观察工具**：`perf stat -e cycles,instructions` 对比路径；`perf trace -e sendfile,splice,sendmsg`；`ss -tin` 看 `zerocopy` 统计；`ethtool -S` 看 TX SG/linearize 计数；`bpftrace` 挂 `kprobe:__zerocopy_sg_from_iter` 等。

## Summary

| 机制 | 消除的拷贝 | 适用边界 |
| --- | --- | --- |
| `mmap` + `write` | 页缓存→用户 | 文件映射场景，需处理缺页/`SIGBUS` |
| `sendfile` | 页缓存↔用户两次 CPU 拷贝 | 文件→socket，依赖 page cache 与 SG |
| `splice`/`tee`/`vmsplice` | 以 `pipe_buffer` 表示页引用的中转 | 至少一端是 pipe；`vmsplice` 要管用户页生命周期 |
| `copy_file_range`/`FICLONE` | 复制数据本身 | 同文件系统，reflink 支持程度决定是否零拷贝 |
| `process_vm_readv/writev` | 内核中间缓冲 | 调试/监控；仍需 CPU 拷一次，权限受 ptrace 约束 |
| `MSG_ZEROCOPY` | 用户缓冲→内核 socket 拷贝 | 大块发送；必须等 completion、管好 pin 页 |
| AF_XDP/PACKET_MMAP | 内核与用户环形缓冲间的拷贝 | 包处理；驱动支持与 pin/UMEM 管理是门槛 |

## Links

- [Linux](/docs/CS/OS/Linux/Linux.md)
- [IO 子系统](/docs/CS/OS/Linux/IO/README.md)
- [pipe IPC](/docs/CS/OS/Linux/proc/IPC.md)
- [PageCache](/docs/CS/OS/Linux/mm/PageCache.md)
- [gup 与 pinned pages](/docs/CS/OS/Linux/mm/gup.md)
- [DMA](/docs/CS/OS/Linux/dev/DMA.md)
- [IOMMU](/docs/CS/OS/Linux/dev/IOMMU.md)
- [现代网络特性](/docs/CS/OS/Linux/net/modern.md)
- [eBPF](/docs/CS/OS/Linux/Tools/eBPF.md)

## References

1. [Linux man-pages: sendfile(2)](https://man7.org/linux/man-pages/man2/sendfile.2.html)
2. [Linux man-pages: splice(2)](https://man7.org/linux/man-pages/man2/splice.2.html)
3. [Linux kernel documentation: MSG_ZEROCOPY](https://docs.kernel.org/networking/msg_zerocopy.html)
4. [Linux kernel documentation: AF_XDP](https://docs.kernel.org/networking/af_xdp.html)
5. [LWN: A push for zero-copy](https://lwn.net/Articles/857842/)