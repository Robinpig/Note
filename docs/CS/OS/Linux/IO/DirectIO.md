## Introduction

版本基线 **v7.2.7**。

默认的 `read()`/`write()` 走 **buffered I/O**：数据先进入页缓存（Page Cache），用户态通过一次 `copy_to_user`/`copy_from_user` 拿到副本。这层缓存带来命中、预读、写合并的好处，但也带来两个成本：**拷贝**与**内存占用**。数据库、分布式存储、虚拟机镜像等自己有缓存、要求严格落盘语义的应用，希望数据直接进出用户缓冲区，不经过页缓存——这就是 **Direct I/O（O_DIRECT）**。

Direct I/O 不是"什么都不经过"，而是"绕过页缓存的数据暂存，但仍要过文件系统的块映射、锁、块层和设备队列"。它有三个核心约束：

1. **对齐**：偏移、长度、用户缓冲区地址必须满足块设备的逻辑块大小或文件系统块大小；
2. **一致性**：写之前要失效页缓存里同一区间的旧页；写与 buffered 写并发要互斥；inode 大小、extent 等元数据仍要更新；
3. **完成语义**：可能在提交阶段就返回字节数（同步完成），也可能返回 `-EIOCBQUEUED`，由异步完成回调收尾。

Linux 里 Direct I/O 有两条实现路径：**iomap**（现代文件系统 ext4/xfs/btrfs/f2fs 等的主干）与旧的 **`fs/direct-io.c`**（仍被部分文件系统使用）。7.2.7 中 iomap 路径的核心在 `fs/iomap/direct-io.c`，块设备的 Direct I/O 在 `block/fops.c`。

<div style="text-align: center;">

![Direct I/O 主链](../img/linux-directio.svg)

</div>

<p style="text-align: center;">图 1. Direct I/O 主链：上方对比 buffered 与 direct 两条路径，下方是 iomap direct I/O 从进入、失效页缓存、对齐检查、发 bio 到同步/异步收尾的五步。</p>

## Buffered vs Direct: Who Owns the Page

| 维度 | Buffered I/O | Direct I/O（O_DIRECT） |
| :-- | :-- | :-- |
| 数据落点 | 页缓存 `struct folio` | 用户缓冲区锁住的页（`bio_iov_iter_get_pages`） |
| 拷贝次数 | 内核↔用户一次拷贝；磁盘↔页缓存一次 DMA | 用户页直接进 bio（无内核中间页；不对齐/特殊文件系统可能 bounce） |
| 一致性 | 读写都看页缓存，天然一致 | 必须 invalidate 旧页缓存并防止并发 buffered 写 |
| 内存占用 | 占用页缓存，可回收 | 不占页缓存，但需要锁住用户页（影响 GUP/换出） |
| 适用 | 通用文件访问、随机小读 | 自带缓存、大块顺序/数据库、避免双重缓存 |
| 最小粒度 | 字节 | 通常 512 B/4 KiB 对齐 |

`O_DIRECT` 是打开文件时的 `file->f_flags` 标志，`read_iter`/`write_iter` 路径里通过 `struct kiocb->ki_flags & IOCB_DIRECT` 判断。**仅仅传 `O_DIRECT` 不够**：文件系统必须在 `address_space_operations`/`iomap_ops` 里实现 direct_IO（iomap 文件系统通过 `->iomap_dio_rw` 或 `iomap_dio_rw()` 接入），块设备通过 `blkdev_direct_IO()` 接入。否则调用会返回 `-EINVAL`。

## Entry: __iomap_dio_rw

文件系统的 `read_iter`/`write_iter` 在检测到 `IOCB_DIRECT` 后调用 `iomap_dio_rw()`，后者包装 `__iomap_dio_rw()`。入口先初始化 `iomap_iter`、`struct iomap_dio` 与标志：

```c
	struct iomap_iter iomi = {
		.inode		= inode,
		.pos		= iocb->ki_pos,
		.len		= iov_iter_count(iter),
		.flags		= IOMAP_DIRECT,
		.private	= private,
	};
	bool wait_for_completion =
		is_sync_kiocb(iocb) || (dio_flags & IOMAP_DIO_FORCE_WAIT);
```

随后按读/写分叉：

- **读**：若 `pos >= i_size` 直接返回 0；用户缓冲区 backed 的 iter 标记 `IOMAP_DIO_USER_BACKED`；先用 `kiocb_write_and_wait()` 等该区间正在进行的 buffered 写回完成，避免读到旧数据；
- **写**：设置 `IOMAP_WRITE`、`IOMAP_DIO_WRITE`；若调用方只允许覆盖（`IOMAP_DIO_OVERWRITE_ONLY`）则要求范围不超过 `i_size`；带 `O_SYNC`/`O_DSYNC` 时置 `IOMAP_DIO_NEED_SYNC`，并在条件允许时尝试 `IOMAP_DIO_WRITE_THROUGH`，走 `REQ_FUA` 而非额外 flush。

**写路径的页缓存失效**是 Direct I/O 一致性的关键一步：

```c
		/*
		 * Try to invalidate cache pages for the range we are writing.
		 * If this invalidation fails, let the caller fall back to
		 * buffered I/O.
		 */
		ret = kiocb_invalidate_pages(iocb, iomi.len);
		if (ret) {
			if (ret != -EAGAIN) {
				trace_iomap_dio_invalidate_fail(inode, iomi.pos,
								iomi.len);
				if (iocb->ki_flags & IOCB_ATOMIC) {
					...
					ret = -EAGAIN;
				} else {
					/* fall back to buffered write */
					ret = -ENOTBLK;
				}
			}
			goto out_free_dio;
		}
```

这段说明了三件事：

1. Direct 写之前要把页缓存里对应范围"请出去"，否则同一个文件的 buffered 读者会看到旧内容，或者回写把 Direct 写的数据覆盖掉；
2. 失效失败（页正被锁住、回写中、被 mmap 钉住）时，普通写返回 `-ENOTBLK`，**调用方可以回退到 buffered 写**；这也是为什么某些文件系统 `O_DIRECT` 写偶尔"变慢"——它悄悄走了 buffered；
3. 原子写（`IOCB_ATOMIC`）不能回退，失败时返回 `-EAGAIN` 让调用方重试（避免破坏原子性要求）。

之后调用 `inode_dio_begin()` 标记该 inode 有 Direct I/O 进行中（block layout 变更/truncate 要等它结束），`blk_start_plug()` 开始合并；`iomap_iter()` 逐个 extent 调文件系统的 `iomap_begin()`，每个 extent 进 `iomap_dio_iter()`。

## Alignment: FS Block or Device Logical Block

`iomap_dio_bio_iter()` 开头先决定对齐粒度：

```c
	if (dio->flags & IOMAP_DIO_FSBLOCK_ALIGNED)
		alignment = fs_block_size;
	else
		alignment = bdev_logical_block_size(iomap->bdev);

	if ((pos | length) & (alignment - 1))
		return -EINVAL;
```

两种来源：

- **`IOMAP_DIO_FSBLOCK_ALIGNED`**：文件系统"写时分配新块（out-of-place）"，每次分配以文件系统块为单位，所以 Direct I/O 的偏移和长度必须按 `i_blocksize(inode)` 对齐（如 4 KiB）；否则文件系统无法保证只写入目标块而不影响共享该块的相邻数据；
- **默认**：按块设备逻辑块大小（`bdev_logical_block_size()`，常见 512 B，4Kn 盘为 4 KiB）对齐。

**注意缓冲区地址的对齐**：`bio_iov_iter_get_pages()` 要求用户缓冲区页内的偏移也要对齐到相应的块大小；否则内核可能走 `IOMAP_DIO_BOUNCE` 路径（`bio_iov_iter_bounce()` 先把数据 bounce 到临时页再发 bio），这也是 Direct I/O 性能下降的隐蔽原因。不同文件系统对未对齐缓冲区的容忍度不同：有的直接 `-EINVAL`，有的弹跳；应用应保证 `mmap`/`posix_memalign` 出来的缓冲区至少 4 KiB 对齐。

## Submitting Bio and Completion

`iomap_dio_bio_iter()` 处理写路径的几种映射类型：

- `IOMAP_MAPPED`：已映射、纯覆盖写，不需要完成时收尾（`need_completion_work = false`）；
- `IOMAP_UNWRITTEN`：已分配但未写过的 extent，需要 `need_zeroout`；
- `IOMAP_F_SHARED`：共享块（reflink/COW 文件系统），置 `IOMAP_DIO_COW`，完成回调里要更新 refcount/元数据；
- `IOMAP_F_NEW`：本次新分配的块，需 `IOMAP_DIO_COMP_WORK` 在进程上下文更新元数据；
- 带 `IOMAP_DIO_WRITE_THROUGH` 且无需元数据更新时，bio 带 `REQ_FUA` 或由设备直接写穿，省掉完成后的 flush。

bio 的组装有两种：

```c
	if (dio->flags & IOMAP_DIO_BOUNCE)
		nr_vecs = bio_iov_bounce_nr_vecs(dio->submit.iter, op);
	else
		nr_vecs = bio_iov_vecs_to_alloc(dio->submit.iter, BIO_MAX_VECS);
```

`bio_iov_iter_get_pages()` 把用户缓冲区对应的页钉住并生成 bio vec；如果走 bounce，则先拷贝到内核临时页，`bio_end_io` 里再拷回（读）或释放（写）。每个 bio 完成后 `iomap_dio_bio_end_io()` 递减 `dio->ref`；最后一个引用释放时决定由谁完成：

- **同步 kiocb（`is_sync_kiocb`）或 `IOMAP_DIO_FORCE_WAIT`**：`wait_for_completion = true`，提交路径自己等待 `dio->submit.waiter` 被清空后返回已传字节数；
- **异步 kiocb（AIO/io_uring）**：引用计数不减到 0 时直接返回 `ERR_PTR(-EIOCBQUEUED)`，由完成路径调用 `iocb->ki_complete()` 收尾。

源码注释说明了为什么异步 Direct I/O 要 `IOMAP_DIO_COMP_WORK`：某些收尾工作（更新 `i_size`、COW 元数据、zeroout 记录）**必须在进程上下文完成**，不能直接在中断/软中断的 bio 完成回调里做；因此内核会把这些工作推到 `s_dio_done_wq` 工作队列。若文件系统没有初始化 `s_dio_done_wq`，`__iomap_dio_rw()` 会调用 `sb_init_dio_done_wq()` 按需创建。

## Block Device Direct I/O

块设备（`/dev/nvme0n1` 等）没有页缓存映射，`blkdev_read_iter()`/`blkdev_write_iter()` 在 `IOCB_DIRECT` 时进入 `blkdev_direct_IO()`：

```c
static ssize_t blkdev_direct_IO(struct kiocb *iocb, struct iov_iter *iter)
{
	struct block_device *bdev = I_BDEV(iocb->ki_filp->f_mapping->host);
	unsigned int nr_pages;

	if (!iov_iter_count(iter))
		return 0;

	if (blkdev_dio_invalid(bdev, iocb, iter))
		return -EINVAL;
	...
	nr_pages = bio_iov_vecs_to_alloc(iter, BIO_MAX_VECS + 1);
	if (likely(nr_pages <= BIO_MAX_VECS &&
		   !(iocb->ki_flags & IOCB_HAS_METADATA))) {
		if (is_sync_kiocb(iocb))
			return __blkdev_direct_IO_simple(iocb, iter, bdev,
							nr_pages);
		return __blkdev_direct_IO_async(iocb, iter, bdev, nr_pages);
	} else if (iocb->ki_flags & IOCB_ATOMIC) {
		return -EINVAL;
	}
	return __blkdev_direct_IO(iocb, iter, bdev, bio_max_segs(nr_pages));
}
```

三条分支对应不同规模：

- **小 I/O + 同步**：`__blkdev_direct_IO_simple()`——栈上构造一个 bio，提交后直接等待，开销最小；
- **小 I/O + 异步**：`__blkdev_direct_IO_async()`——堆上分配 `struct blkdev_dio` 跟踪完成；
- **大 I/O（超过 `BIO_MAX_VECS`）或带 metadata**：`__blkdev_direct_IO()` 分片提交多个 bio，最后一个完成后通知 `kiocb`。

`blkdev_dio_invalid()` 会检查对齐与范围（块设备逻辑块大小、`i_size` 上限、写只读设备等），失败返回 `-EINVAL`。块设备 Direct I/O 常用于数据库裸设备、文件系统镜像、NVMe 直通测试（`fio --direct=1`）。

## Devices, DAX and O_DIRECT on Special Inodes

- **`O_DIRECT` on block device vs file**：文件上的 Direct I/O 还要经过文件系统 extent 映射（`iomap_begin`）；块设备上的直接按逻辑块地址切 bio。数据库如果自己管理 extents，有时会选 raw block device 以避免文件系统开销，但失去文件系统缓存/快照/配额；
- **DAX（Direct Access）**：在持久内存（PMEM）上，文件映射可直接映射物理介质到用户空间，`read()`/`write()` 走 `copy_from_iter`/`memcpy` 而不经过页缓存与 bio。Direct I/O 在 DAX 文件上的语义变成"直接 memcpy"，对齐仍由块映射决定；DAX 与 `O_DIRECT` 的组合在不同文件系统上支持程度不同（ext4/xfs 需 `dax=always` 挂载选项）；
- **`RWF_*` flags**：`pwritev2()`/`preadv2()` 支持 `RWF_NOWAIT`（不阻塞，缓存未命中/需要 I/O 时返回 `-EAGAIN`，与 Direct I/O 搭配常用于用户态缓存轮询）、`RWF_HIPRI`（高优先级队列）、`RWF_APPEND`、`RWF_DSYNC`、`RWF_SYNC`、`RWF_ATOMIC`（原子写，7.2 中逐步支持）；
- **io_uring**：`IORING_OP_READ/WRITE` 带 `IOSQE_FIXED_FILE` 与 `RWF_NOWAIT` 可把 Direct I/O 变成真正的异步提交；注意 Direct I/O 的 `-EIOCBQUEUED` 是内核内部返回码，io_uring 会把它转成 CQE 的完成事件；
- **`RWF_NOWAIT` 与 writable mmap 冲突**：Direct 写若要等待页缓存失效或写回会阻塞，`RWF_NOWAIT` 下返回 `-EAGAIN`，应用应重试或先做 `fsync`/`fallocate`。

## Common Problems and Diagnosis

| 现象 | 原因 | 排查/处理 |
| :-- | :-- | :-- |
| `open()` 成功但 `read()` 返回 `-EINVAL` | 未对齐偏移/长度/缓冲区，或文件系统不支持 Direct | `strace` 看参数；`stat -f`/`mount` 看文件系统；用 4K 对齐缓冲区 |
| 写成功但读到旧数据 | buffered 读者看页缓存，Direct 写没失效/未完成 | 用 `O_DIRECT` 读同一文件；或写后 `fsync` + `posix_fadvise(DONTNEED)` |
| 性能远低于预期 | 未对齐触发 bounce；失效页缓存时等待回写；同步 `wait_for_completion` | `bpftrace` 看 `iomap_dio_invalidate_fail`/`iomap_dio_rw_queued`；确认 I/O 大小与 queue depth；用异步/io_uring |
| `RWF_NOWAIT` 频繁 `-EAGAIN` | 页缓存冲突/需要分配块/设备队列满 | 预热（`fallocate`）、避开与 buffered 混用、增大 iodepth |
| 空间不释放 | Direct 写分配的 extent 未 truncate；或 COW 元数据未回收 | `du`/`filefrag` 对照 `i_size`；查文件系统日志 |
| 系统卡顿/内存回收异常 | Direct I/O 锁住大量用户页（pinned），影响回收/NUMA | 限制单次 I/O 大小（`dd bs`/`fio bs`），用 `vmsplice`/固定 buffer（io_uring registered buffers） |

**观测点**：

- tracepoint：`iomap_dio_rw_begin`、`iomap_dio_rw_queued`、`iomap_dio_invalidate_fail`、`iomap_dio_bio_latency`；`perf trace` 或 bpftrace 直接挂；
- `block:block_bio_queue`/`block:block_rq_issue`：看 Direct I/O 是否真的变成预期大小的 bio，还是被拆成很多小块；
- `/proc/<pid>/stack`：Direct 写卡在 `kiocb_invalidate_pages` 说明在等页回写，卡在 `wait_for_completion` 说明在同步等设备；
- `fio --direct=1 --rw=randread --bs=4k` 与 `--bs=64k` 对比：若小块吞吐远差，先查对齐与设备队列深度，而不是文件系统。

## Design Trade-offs: When Not to Use Direct I/O

- **不解决"一致性"**：Direct I/O 只绕过页缓存，不保证跨设备/跨文件的原子性；数据库仍需 WAL + `fsync`/`RWF_DSYNC` 保证持久化；
- **不总是更快**：随机小 I/O 下 buffered 的预读/合并可能更优；Direct I/O 把每次 I/O 直接变成设备请求，块大小和队列深度必须匹配设备特性；
- **与 `mmap` 混用要小心**：`mmap` 文件走页缓存，Direct 写前失效页缓存可能让已映射的进程看到 stale/切换后的页；数据库一般避免对同一文件同时使用 `mmap` 与 Direct 写；
- **文件系统差异**：ext4 使用 iomap 后对齐规则稳定；XFS 对 `O_DIRECT` 支持历史最悠久；btrfs 的 COW 元数据（`IOMAP_DIO_COW`）会导致 completion work；overlayfs/网络文件系统往往不支持或直接返回 `-EINVAL`；
- **持久内存**：PMEM 上用 DAX 时 `O_DIRECT` 的收益与行为都不同（见 [DAX](/docs/CS/OS/Linux/fs/README.md) 与文件系统文档）。

## Links

- [I/O 与多路复用总览](/docs/CS/OS/Linux/IO/README.md)
- [IO 总览](/docs/CS/OS/Linux/IO/IO.md)
- [io_uring](/docs/CS/OS/Linux/IO/io_uring.md)
- [AIO](/docs/CS/OS/Linux/IO/aio.md)
- [Page Cache](/docs/CS/OS/Linux/mm/PageCache.md)
- [块设备驱动](/docs/CS/OS/Linux/dev/block.md)

## References

1. [Linux 7.2.7 fs/iomap/direct-io.c](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/fs/iomap/direct-io.c?h=v7.2.7)
2. [Linux 7.2.7 block/fops.c](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/block/fops.c?h=v7.2.7)
3. [Linux 7.2.7 fs/direct-io.c](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/fs/direct-io.c?h=v7.2.7)
4. [Direct I/O Documentation](https://docs.kernel.org/filesystems/direct-io.html)
5. [iomap Documentation](https://docs.kernel.org/filesystems/iomap/design.html)
6. [Linux 7.2.7 include/linux/iomap.h](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/include/linux/iomap.h?h=v7.2.7)
