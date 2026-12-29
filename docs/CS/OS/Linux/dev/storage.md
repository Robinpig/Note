## Introduction

一次 `write()` 可能只把脏页留在 page cache 就返回；真正落盘时，内存页要经过 **writeback → bio → request → blk-mq → 驱动（NVMe）** 才到达设备。这中间还可能叠一层 **device-mapper / MD** 做映射与 RAID，也可能被 **fscrypt** 加密、被 **fs-verity** 做完整性校验；而 **tmpfs / memfd** 干脆把文件留在内存与 swap 里，永远不碰块层。

本页按 Linux 7.2.7 源码把"从页缓存到设备"的存储栈串起来。上层 VFS 与页缓存见 [文件系统](/docs/CS/OS/Linux/fs/README.md) 与 [Page Cache](/docs/CS/OS/Linux/mm/PageCache.md)，块设备入口见 [block](/docs/CS/OS/Linux/dev/block.md)。

<div style="text-align: center;">

![存储与块层](./img/linux-storage-stack.svg)

</div>

<p style="text-align: center;">图 1. 存储与块层：左列是写回与加密/校验，中间是 bio → request → blk-mq → NVMe 的主链，右列是 dm/MD 堆叠与 tmpfs/memfd 旁路。</p>

## Bio and Request

**bio** 描述"一次块 I/O 要读写哪些内存页、落到哪个设备、起点扇区在哪"；**request** 是块层把多个相邻 bio 合并后交给设备队列的单位。

```c
struct bio {
	struct bio		*bi_next;	/* request queue link */
	struct block_device	*bi_bdev;
	blk_opf_t		bi_opf;		/* bottom bits REQ_OP, top bits
						 * req_flags.
						 */
	unsigned short		bi_flags;	/* BIO_* below */
	unsigned short		bi_ioprio;
	enum rw_hint		bi_write_hint;
	u8			bi_write_stream;
	blk_status_t		bi_status;
```

`bi_bdev` 指向目标块设备，`bi_opf` 同时编码操作（READ/WRITE/FLUSH/DISCARD）与标志（SYNC、META、PREFLUSH），`bi_io_vec` + `bi_iter` 指向分散的内存段。request 多出队列上下文、合并后的 bio 链与完成状态：

```c
struct request {
	struct request_queue *q;
	struct blk_mq_ctx *mq_ctx;
	struct blk_mq_hw_ctx *mq_hctx;

	blk_opf_t cmd_flags;		/* op and common flags */
	req_flags_t rq_flags;

	int tag;
	int internal_tag;

	unsigned int timeout;

	unsigned int __data_len;	/* total data len */
	sector_t __sector;		/* sector cursor */

	struct bio *bio;
	struct bio *biotail;
```

`mq_ctx` 是软件队列上下文（每 CPU），`mq_hctx` 是硬件队列上下文（对应设备队列/中断向量），`tag` 是 blk-mq 标签（同时是驱动私有数据的索引）。`blk_mq_submit_bio()` 是入口：先尝试从 `current->plug` 缓存 request，做合并/拆分，再从 tag 集分配 request 并发给硬件队列。

```c
void blk_mq_submit_bio(struct bio *bio)
{
	struct request_queue *q = bdev_get_queue(bio->bi_bdev);
	struct blk_plug *plug = current->plug;
	const int is_sync = op_is_sync(bio->bi_opf);
	unsigned int integrity_action;
	struct blk_mq_hw_ctx *hctx;
	unsigned int nr_segs;
	struct request *rq;
	blk_status_t ret;

	/*
	 * If the plug has a cached request for this queue, try to use it.
	 */
	rq = blk_mq_get_cached_request(plug, q, bio->bi_opf);
```

**plug** 是写合并的关键：进程在 `blk_start_plug()` 与 `blk_finish_plug()` 之间连续提交的 bio 会暂存在当前任务的链表里，直到 unplug 才真正下发，从而让块层看到相邻的请求合并机会。

## blk-mq

blk-mq 把队列拆成两层：

- **软件队列（`blk_mq_ctx`）**：每 CPU 一个，避免多核同时抢同一把锁；bio 先进入当前 CPU 的软件队列；
- **硬件队列（`blk_mq_hw_ctx`）**：数量由驱动决定（通常等于队列数/CPU 数），对应设备真正能并发处理的通道；每个 hw ctx 有自己的 tags 与 dispatch 链表。

```c
struct blk_mq_hw_ctx {
	struct {
		/** @lock: Protects the dispatch list. */
		spinlock_t		lock;
		/**
		 * @dispatch: Used for requests that are ready to be
		 * dispatched to the hardware but for some reason (e.g. lack of
		 * resources) could not be sent to the hardware. As soon as the
		 * driver can send new requests, requests at this list will
		 * be sent first for a fairer dispatch.
		 */
		struct list_head	dispatch;
		 /**
		  * @state: BLK_MQ_S_* flags. Defines the state of the hw
		  * queue (active, scheduled to restart, stopped).
		  */
		unsigned long		state;
	} ____cacheline_aligned_in_smp;
```

调度器（`none`、`mq-deadline`、`bfq`、`kyber`）挂在 `request_queue->elevator` 上，决定多个 hw 队列间的请求排序与公平；`none` 直接把请求交给驱动。`blk_mq_run_hw_queue()` 在队列有可派发请求时唤醒硬件队列，`blk_mq_sched_insert_request()` 负责按调度器策略插入。

## Writeback

页缓存写满或超过阈值时，内核并不要求应用同步等待，而是由 background flusher 和 `balance_dirty_pages()` 节流。每个 backing device 维护一个 `bdi_writeback`：

```c
struct bdi_writeback {
	struct backing_dev_info *bdi;	/* our parent bdi */

	unsigned long state;		/* Always use atomic bitops on this */
	unsigned long last_old_flush;	/* last old data flush */

	struct list_head b_dirty;	/* dirty inodes */
	struct list_head b_io;		/* parked for writeback */
	struct list_head b_more_io;	/* parked for more writeback */
	struct list_head b_dirty_time;	/* time stamps are dirty */
	spinlock_t list_lock;		/* protects the b_* lists */

	atomic_t writeback_inodes;	/* number of inodes under writeback */
	struct percpu_counter stat[NR_WB_STAT_ITEMS];

	unsigned long bw_time_stamp;	/* last time write bw is updated */
	unsigned long dirtied_stamp;
	unsigned long written_stamp;	/* pages written at bw_time_stamp */
	unsigned long write_bandwidth;	/* the estimated write bandwidth */
	unsigned long avg_write_bandwidth; /* further smoothed write bw, > 0 */
```

三个链表构成流水线：`b_dirty` 里是待回写 inode，`b_io` 是当前批次，`b_more_io` 是回写过程中又有新脏页、留到下一轮处理。`balance_dirty_pages()` 根据 `dirty_ratio`、`dirty_background_ratio` 与带宽估计 `write_bandwidth` 计算每任务限速 `dirty_ratelimit`，让写者在脏页过多时减慢 submit，而不是一次性把内存吃满。`fsync()` 则走 `filemap_write_and_wait_range()` → `writepages` → `submit_bio`，并等待 bio 完成，保证数据与元数据落到设备。

## NVMe

NVMe 是 PCIe 上的队列式块设备：每个 I/O 队列有独立的 **Submission Queue（SQ）** 与 **Completion Queue（CQ）**，主机写 SQ 尾门铃，设备完成时写 CQ，MSI-X 中断或轮询通知主机。`drivers/nvme/host/pci.c` 的 `struct nvme_queue` 保存队列内存与索引：

```c
struct nvme_queue {
	struct nvme_dev *dev;
	struct nvme_descriptor_pools descriptor_pools;
	spinlock_t sq_lock;
	void *sq_cmds;
	 /* only used for poll queues: */
	spinlock_t cq_poll_lock ____cacheline_aligned_in_smp;
	struct nvme_completion *cqes;
	dma_addr_t sq_dma_addr;
	dma_addr_t cq_dma_addr;
	u32 __iomem *q_db;
	u32 q_depth;
	u16 cq_vector;
	u16 sq_tail;
	u16 last_sq_tail;
	u16 cq_head;
	u16 qid;
	u8 cq_phase;
	u8 sqes;
	unsigned long flags;
```

驱动的 `nvme_queue_rq()` 是 blk-mq 的 `.queue_rq` 回调：它把 request 转成 NVMe 命令（PRP/SGL 描述数据地址），在 `sq_lock` 下把命令拷进 SQ、更新 tail 并写 doorbell：

```c
	ret = nvme_prep_rq(req);
	if (unlikely(ret))
		return ret;
	spin_lock(&nvmeq->sq_lock);
	nvme_sq_copy_cmd(nvmeq, &iod->cmd);
	nvme_write_sq_db(nvmeq, bd->last);
	spin_unlock(&nvmeq->sq_lock);
	return BLK_STS_OK;
```

中断处理走 `nvme_irq()` → 读 CQ、完成 request、触发 `blk_mq_complete_request()`；对于低延迟场景，NVMe 还支持轮询队列（`nvme_poll()`），完全绕过中断。admin 队列负责 identify、创建/删除 I/O 队列等控制命令，`struct nvme_ctrl::admin_q` 与 `tagset` 管理它们。

## dm and MD

**device-mapper（dm）** 在块设备上叠虚拟层：`dm-linear` 做地址映射、`dm-crypt` 做全盘加密、`dm-thin` 做精简置备、`dm-snapshot` 做快照。`struct dm_target` 描述一段逻辑区间映射到哪类目标：

```c
struct dm_target {
	struct dm_table *table;
	struct target_type *type;

	/* target limits */
	sector_t begin;
	sector_t len;

	/* If non-zero, maximum size of I/O submitted to a target. */
	uint32_t max_io_len;

	/*
	 * A number of zero-length barrier bios that will be submitted
	 * to the target for the purpose of flushing cache.
	 */
	unsigned int num_flush_bios;
```

`dm_submit_bio()` 从 `bio->bi_bdev->bd_disk->private_data` 取 `mapped_device`，查表找到目标后调用 `target_type->map()`；返回 `DM_MAPIO_SUBMITTED` 表示目标已接管 bio（可能异步），返回 `DM_MAPIO_REMAPPED` 则更新 `bi_bdev`/扇区后重新提交到下层。多层 dm 设备可以嵌套（如 LUKS on LVM on RAID）。

**MD** 是内核软件 RAID：`raid1` 镜像、`raid5/6` 校验、`raid10` 条带镜像，各自在 `drivers/md/raid*.c` 里实现 `struct md_personality`。MD 也通过 `make_request`/bio 入口接收 I/O，再拆分到成员盘；dm-raid 则让 MD 以 dm target 形式工作，方便与 LVM 组合。

## fscrypt and fs-verity

两者都作用在文件系统层，但目标不同：

- **fscrypt（文件内容加密）**：每个 inode 有 `struct fscrypt_inode_info`，持有加密密钥、加密模式、数据单元大小与 nonce 策略；读写时在 `fscrypt_encrypt_pagecache_blocks()` / `fscrypt_decrypt_pagecache_blocks()` 做透明加解密，盘上只存密文。密钥来自 keyring，目录可带加密策略，子文件继承；支持 **inline encryption**（`ci_inlinecrypt`，把加解密下沉到 UFS/eMMC/NVMe 的 blk-crypto 硬件）；
- **fs-verity（只读完整性）**：给文件建一棵 Merkle 树并把树根签名后存进 `security.fsverity` xattr；读取任意数据页时验证到根，防静默篡改。`struct merkle_tree_params` 描述哈希算法、块大小、树层数与每层起始块：

```c
struct merkle_tree_params {
	const struct fsverity_hash_alg *hash_alg; /* the hash algorithm */
	/* initial hash state if salted, NULL if unsalted */
	const union fsverity_hash_ctx *hashstate;
	unsigned int digest_size;	/* same as hash_alg->digest_size */
	unsigned int block_size;	/* size of data and tree blocks */
	unsigned int hashes_per_block;	/* number of hashes per tree block */
	unsigned int blocks_per_page;	/* PAGE_SIZE / block_size */
	u8 log_digestsize;		/* log2(digest_size) */
	u8 log_blocksize;		/* log2(block_size) */
	u8 log_arity;			/* log2(hashes_per_block) */
	u8 log_blocks_per_page;		/* log2(blocks_per_page) */
	unsigned int num_levels;	/* number of levels in Merkle tree */
	u64 tree_size;			/* Merkle tree size in bytes */
	unsigned long tree_pages;	/* Merkle tree size in pages */
```

fs-verity 要求文件启用后只读（`FS_VERITY_FL`），常用于 Android APK、容器镜像与只读系统分区；它不提供保密性，保密性要靠 fscrypt/dm-crypt。

## tmpfs and memfd

tmpfs 不经过块层：文件页直接放在 shmem 的 page cache（XArray）里，内存不足时可换出到 swap，因此"落盘"实际上变成"进 swap"或丢失。`mm/shmem.c` 的 `struct shmem_inode_info` 保存 shmem 扩展属性（如 `seals`、`i_generation`、`i_written`），`memfd_create()` 创建一个无路径的 shmem 文件，并用 **seals** 限制后续操作：

```c
	if ((seals & F_SEAL_WRITE) && !(*file_seals & F_SEAL_WRITE)) {
		error = mapping_deny_writable(file->f_mapping);
		if (error)
			goto unlock;

		error = memfd_wait_for_pins(file->f_mapping);
		if (error)
			goto unlock;
		/* ... */
```

常用 seal：`F_SEAL_SHRINK` / `F_SEAL_GROW` 禁改大小、`F_SEAL_WRITE` 禁写且要求没有可写映射、`F_SEAL_FUTURE_WRITE` 允许已有可写映射但禁止未来写、`F_SEAL_SEAL` 冻结后续加 seal。容器运行时把镜像层解到 memfd、把配置传给 `/proc/self/fd/N`，靠的就是"无路径 + seal"避免落地文件被替换。

## Reading Order

1. 先看 `block/blk-mq.c` 的 `blk_mq_submit_bio()`，理解 bio 怎么被合并成 request；
2. 再看 `include/linux/blk_types.h` 的 `struct bio` 与 `include/linux/blk-mq.h` 的 `struct request`；
3. 写回路径看 `mm/page-writeback.c` 的 `balance_dirty_pages()` 与 `fs/fs-writeback.c`；
4. 设备看 `drivers/nvme/host/pci.c` 的 `nvme_queue_rq()`；虚拟化看 `drivers/md/dm.c` 与 `drivers/md/raid*.c`；
5. 文件系统特性看 `fs/crypto/fscrypt_private.h` 与 `fs/verity/fsverity_private.h`，内存文件看 `mm/memfd.c`。

## Links

- [Linux](/docs/CS/OS/Linux/Linux.md)
- [I/O 总览](/docs/CS/OS/Linux/IO/README.md)
- [Page Cache](/docs/CS/OS/Linux/mm/PageCache.md)
- [block](/docs/CS/OS/Linux/dev/block.md)
- [文件系统](/docs/CS/OS/Linux/fs/README.md)
- [设备驱动](/docs/CS/OS/Linux/dev/README.md)

## References

1. [Block layer documentation](https://docs.kernel.org/block/index.html)
2. [blk-mq documentation](https://docs.kernel.org/block/blk-mq.html)
3. [fscrypt](https://docs.kernel.org/filesystems/fscrypt.html)
4. [fs-verity](https://docs.kernel.org/filesystems/fsverity.html)
5. [NVMe](https://docs.kernel.org/driver-api/nvme/nvme.html)