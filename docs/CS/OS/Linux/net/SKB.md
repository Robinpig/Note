## Introduction

Linux 网络栈里几乎所有函数都在传一个指针：`struct sk_buff *skb`。它不是“数据包缓冲区”，而是**一个包的描述符 + 一块可扩展的头部缓冲区 + 若干指向页片段的引用**。协议栈每经过一层，通常只移动几个指针、写几个偏移量，不搬运载荷；真正的大块数据一直留在页里，直到交给应用或网卡。

版本基线：**Linux v7.2.7**。理解了 `sk_buff` 的三层内存和共享规则，再看 IP 分片、TCP 重传、UDP 收队列、GSO/GRO、零拷贝，都会变成同一套模型的不同用法。

![sk_buff 的三层内存模型](../img/linux-net-skb-layout.svg)

图 1. `sk_buff` 的三层内存：元数据描述包；`head/data/tail/end` 维护线性头与头尾空间；`skb_shared_info` 记录页片段、frag_list、GSO 与 `dataref`，clone 只复制元数据。

## Data Model

### Metadata: One sk_buff per Reference

`struct sk_buff` 很大，但按用途可以分成五组：

```c
// include/linux/skbuff.h（Linux v7.2.7，按字段分组摘录，省略无关字段）
	/* These elements must be at the end, see alloc_skb() for details.  */
	sk_buff_data_t		tail;
	sk_buff_data_t		end;
	unsigned char		*head,
				*data;
	unsigned int		truesize;
	refcount_t		users;

	/* ... next/prev 队列指针、sk/dev 归属、dst/nfct 关联等省略 ... */
	struct sk_buff		*next, *prev;
	struct sock		*sk;
	struct net_device	*dev;

	/* ... 路由缓存、conntrack、mark 等字段省略 ... */
	unsigned int		len,
				data_len;
	__u16			mac_len,
				hdr_len;
	char			cb[48] __aligned(8);
	__u8			ip_summed:2;
	__u8			cloned:1,
				nohdr:1,
				fclone:2,
				head_frag:1,
				pfmemalloc:1,
				pp_recycle:1;
	__u16			transport_header;
	__u16			network_header;
	__u16			mac_header;
```

| 组 | 字段 | 作用 |
| --- | --- | --- |
| 指针与长度 | `head`、`data`、`tail`、`end`、`len`、`data_len` | 定位线性区与页片段，区分“总长”和“页里长度” |
| 归属与队列 | `next/prev`、`sk`、`dev`、`users` | 挂到 qdisc/socket 队列，记录 socket、设备与引用计数 |
| 路由与安全 | `_skb_refdst`、`_nfct`、`mark`、`priority` | 关联路由缓存、conntrack、fwmark、qdisc 优先级 |
| 各层私有 | `cb[48]`、`mac_len`、`hdr_len`、`mac/network/transport_header` | 每层临时数据；`cb` 随层变化，不能跨层假设内容 |
| 校验与卸载 | `ip_summed`、`csum`/`csum_start`、`gso_*`（在 shared_info） | 校验和状态、GSO 分段描述 |
| 分配与缓存 | `truesize`、`alloc_cpu`、`head_frag`、`pfmemalloc`、`pp_recycle` | 内存记账与回收路径（page_frag、page_pool、pfmemalloc 预留） |

几个字段经常被混：

- **`len`**：整个包长度（线性区 + 页片段 + `frag_list`）。
- **`data_len`**：非线性部分长度，即页片段与 `frag_list` 之和；`skb_headlen(skb) = skb->len - skb->data_len`。
- **`truesize`**：这个 skb 实际占用的内存（含元数据、head 缓冲区、页片段引用等），socket 的 `sk_rmem_alloc` / `sk_wmem_alloc` 都在记它，而不是 `len`。
- **`users`**：同一个 `sk_buff` 描述符被引用的次数；`skb_get()` 增加它，最后一个引用释放时才回收描述符。
- **`cloned` / `nohdr`**：`cloned=1` 表示数据区可能被共享；`nohdr=1` 是 TCP 标记“这个 skb 的载荷与头部分离，允许下层追加头”，配合 `hdr_len` 使用（见 `skb_shared_info` 下的注释）。

### Linear Buffer and skb_shared_info

每个 `sk_buff` 的 `head` 指向一块连续内存，`data` 是当前协议层看到的第一个字节，`tail` 是已用数据的末尾，`end` 是缓冲区末尾（`tail/end` 在常见 64 位配置下是相对 `head` 的偏移）。**`end` 处放着 `skb_shared_info`**，它随 head 缓冲区一起分配，不单独占一次分配：

```c
// include/linux/skbuff.h（Linux v7.2.7，节选）
struct skb_shared_info {
	__u8		flags;
	__u8		meta_len;
	__u8		nr_frags;
	__u8		tx_flags;
	unsigned short	gso_size;
	unsigned short	gso_segs;
	struct sk_buff	*frag_list;
	union {
		struct skb_shared_hwtstamps hwtstamps;
		struct xsk_tx_metadata_compl xsk_meta;
	};
	unsigned int	gso_type;
	u32		tskey;

	/* all fields before dataref are cleared in __alloc_skb() */
	atomic_t	dataref;

	union {
		struct {
			u32		xdp_frags_size;
			u32		xdp_frags_truesize;
		};
		void		*destructor_arg;
	};

	/* must be last field, see pskb_expand_head() */
	skb_frag_t	frags[MAX_SKB_FRAGS];
};
```

`skb_shared_info` 是**所有 clone 共享的账本**：`dataref` 表示有多少个 skb 引用这块 head 与 frags；`nr_frags`、`frags[]` 描述页片段；`frag_list` 指向一个 skb 链表；`gso_size/gso_segs/gso_type` 描述 GSO 分段。注意 `dataref` 之前的字段在 `__alloc_skb()` 里会被清零，但 `frags[]` 不在此列——分配时不需要清页片段数组，只要把 `nr_frags` 置 0。

一个包的真实内存布局：

```
head ──► [ headroom | linear data | tailroom | skb_shared_info + frags[] ]
           ▲          ▲             ▲          ▲
         data       data+headlen   tail       end
```

- **`headroom`**：给下层协议加头预留的空间。网卡收包时预留 `NET_SKB_PAD` 或 `XDP_PACKET_HEADROOM`，发送时 `skb_push()` 把 IP/TCP 头塞进去，不需要移动载荷。
- **`tailroom`**：给尾部追加数据或补齐预留的空间；`skb_put()` 向后扩，要求有足够 `skb_tailroom()`。
- **`skb_shared_info` 必须位于 `end` 处且是最后一个字段**，因为 `pskb_expand_head()` 会根据 `end` 重新分配并复制它；`frags[]` 必须最后，方便按 `nr_frags` 动态计算实际大小。

### Fragments, frag_list and Nonlinear skbs

当载荷很大或来自页缓存/零拷贝时，内核不把它复制进线性区，而是让 `data_len > 0`：

- **页片段（`frags[]`）**：`skb_frag_t` 记录一个页（或复合页）的引用、页内偏移与长度。`skb_fill_page_desc()` / `skb_frag_fill_page_desc()` 把页挂到 `skb_shared_info.frags[]`。接收侧的 page_pool、发送侧的 `MSG_ZEROCOPY` / `sendfile` 都会产生页片段。
- **`frag_list`**：一串独立的 `sk_buff`，用于把多个已有 skb 串成一个逻辑包；隧道封装、GSO 分段、`skb_segment()` 的 fraglist 路径可能用到。
- **`head_frag`**：表示 `head` 本身不是 kmalloc 的独立缓冲区，而是来自页片段（例如网卡 page_frag 分配），释放时走 `skb_free_frag()` 而不是 `kfree()`；`pp_recycle` 则标记来自 page_pool，可以回收给驱动重用。

非线性带来的约束：

- 想读/改协议头，必须保证它在 `data` 起的线性区。`pskb_may_pull(skb, len)` 检查前 `len` 字节是否连续；不够时 `__pskb_pull_tail()` 会把页片段开头的数据搬进线性区。
- **不要直接把 `skb->data` 当完整 payload 用**；正确做法是 `skb_header_pointer()` 或 `skb_copy_bits()`，前者在头在线性区时返回指针，否则复制到临时 buffer。
- `skb_linearize()` 会把所有页片段收进线性区，代价是一次分配 + 拷贝；高吞吐路径应尽量避免，只在协议头解析或错误处理时才用。
- `skb_trim()` 只能裁线性区尾部；要裁掉页片段必须走 `___pskb_trim()` / `pskb_trim_rcsum()`。

## Pointer Operations

`sk_buff` 的很多“修改”只是移动 `data/tail` 指针，不涉及数据拷贝：

```c
// include/linux/skbuff.h（Linux v7.2.7，节选）
static inline void skb_reserve(struct sk_buff *skb, int len)
{
	skb->data += len;
	skb->tail += len;
}

static inline void *__skb_put(struct sk_buff *skb, unsigned int len)
{
	void *tmp = skb_tail_pointer(skb);
	SKB_LINEAR_ASSERT(skb);
	skb->tail += len;
	skb->len  += len;
	return tmp;
}

static inline void *__skb_push(struct sk_buff *skb, unsigned int len)
{
	skb->data -= len;
	skb->len  += len;
	return skb->data;
}

static inline void *pskb_pull(struct sk_buff *skb, unsigned int len)
{
	if (!pskb_may_pull(skb, len))
		return NULL;

	skb->len -= len;
	return skb->data += len;
}
```

| 操作 | 改变 | 长度变化 | 约束 |
| --- | --- | --- | --- |
| `skb_reserve(skb, n)` | `data += n`、`tail += n` | `len` 不变（通常为空包） | 必须在放入数据前、且 `n <= tailroom` |
| `skb_put(skb, n)` | `tail += n` | `len += n` | 仅线性区，必须有 `tailroom` |
| `skb_push(skb, n)` | `data -= n` | `len += n` | 必须有 `headroom`；常用来加协议头 |
| `skb_pull(skb, n)` | `data += n` | `len -= n` | 只能摘掉线性区前 `n` 字节；要摘页片段用 `pskb_pull()` |
| `skb_trim(skb, n)` | `tail` 回退 | `len = n` | 只能裁线性区；非线性用 `pskb_trim()` |
| `pskb_may_pull(skb, n)` | 必要时搬页片段进线性区 | `len` 不变 | 返回 false 表示包太短或分配失败 |

几个工程习惯：

- 加头前先用 `skb_headroom()` 确认空间，不够就 `skb_cow_head()` / `skb_expand_head()`；隧道封装层最常在这里出错。
- 每层入口先 `pskb_may_pull()` 再做 `skb_header_pointer()` / 直接读头，尤其是 IP 选项、TCP 选项、UDP 头可能跨越页片段边界时。
- `skb_reset_network_header()` / `skb_reset_transport_header()` 把层偏移重置为当前 `data - head`；`skb_pull()` 后要同步更新 header 偏移，否则 `ip_hdr(skb)` 仍指向旧位置。
- **不要保存指向 `skb->data`/`skb->head` 的裸指针跨函数调用**：`pskb_expand_head()`、`skb_unclone()`、`skb_linearize()` 都可能重新分配 head。

## Clone, Share and Copy

### skb_clone: Copy Metadata Only

`skb_clone()` 复制的是 `struct sk_buff` 描述符，不复制数据。它优先复用 `fclone` 缓存里的伴生 skb（`skb1` 与 `skb2` 一起分配），减少一次 kmem_cache 分配；否则从 `skbuff_cache` 新分配描述符，然后调用 `__skb_clone()`：

```c
// net/core/skbuff.c（Linux v7.2.7，__skb_clone 节选）
	n->next = n->prev = NULL;
	n->sk = NULL;
	__copy_skb_header(n, skb);

	C(len);
	C(data_len);
	C(mac_len);
	n->hdr_len = skb->nohdr ? skb_headroom(skb) : skb->hdr_len;
	n->cloned = 1;
	n->nohdr = 0;
	n->peeked = 0;
	C(pfmemalloc);
	C(pp_recycle);
	n->destructor = NULL;
	C(tail);
	C(end);
	C(head);
	C(head_frag);
	C(data);
	C(truesize);
	refcount_set(&n->users, 1);

	atomic_inc(&(skb_shinfo(skb)->dataref));
	skb->cloned = 1;
```

要点：

- `n` 与 `skb` 的 `head`、`data`、`tail` 指向同一块内存，`skb_shared_info.dataref` 加一；两个 skb 都设置 `cloned = 1`。
- 新 clone 的 `sk = NULL`、`destructor = NULL`：socket 归属与析构回调不复制；`skb_get()` 只增加描述符引用，不增加 `dataref`。
- **`skb_orphan_frags()`** 在 clone 前被调用：如果页片段来自用户空间（`MSG_ZEROCOPY`、AF_PACKET 等）且需要独立引用，会先复制/固定页，避免 clone 后生命周期无法管理；失败直接返回 `NULL`。
- 什么时候用 clone：
  - **TCP 重传**：发送队列保存原 skb，发送路径拿 clone；对端 ACK 后释放 clone，原 skb 等重传队列确认后才删。
  - **多播/广播**：`__udp4_lib_mcast_deliver()`、组播转发给多个监听者时，每个目标一个 clone，共享同一份数据。
  - **netfilter/隧道**：需要同时保留原包给多个消费者或做镜像时，clone 比整包复制便宜。
- **clone 的写时复制**：clone 后任一方要改 `head` 区域（加头、改 IP 头、改校验和），必须先 `skb_unclone()` / `skb_cow()` / `pskb_expand_head()`。`skb_header_cloned()` 会看 `dataref` 的高 16 位（payload-only 引用）决定是否允许直接改头。

### pskb_expand_head, copy and copy_bits

| 函数 | 复制什么 | 何时用 | 代价 |
| --- | --- | --- | --- |
| `pskb_expand_head(skb, nhead, ntail, gfp)` | 重新分配 head，复制线性头与 `skb_shared_info`，页片段仍共享 | 头空间不够、要改共享头 | 一次分配 + 线性区拷贝 |
| `skb_unclone(skb, gfp)` | 若 `dataref > 1` 则调用 `pskb_expand_head`，否则无操作 | 修改 skb 前的通用“去共享” | 共享时才复制 |
| `__pskb_copy_fclone()` / `pskb_copy()` | 复制元数据与线性头，页片段共享 | 只改头，不改载荷 | 头长度级别的拷贝 |
| `skb_copy(skb, gfp)` | 复制元数据 + 全部数据，并线性化 | 需要完全私有的包 | 整包拷贝，高成本 |
| `skb_copy_bits(skb, offset, to, len)` | 从线性区 + 页片段拼接拷贝指定区间 | 读任意偏移的字节 | 只拷贝目标长度 |
| `skb_linearize(skb)` | 把全部页片段搬进线性区 | 旧驱动/特殊协议要求线性包 | 大包昂贵，慎用 |

`skb_copy_bits()` 是非线性场景的安全读法：它按 `skb_headlen()` 与 `skb->data_len` 分段处理，不会因为跨页片段而越界；`skb_header_pointer()` 则在数据位于线性区时直接返回 `skb->data + offset`，否则复制到调用者提供的 `buffer` 并返回其地址。

### skb_shared_info 的 dataref 与 headerless skb

v7.2.7 注释把 `dataref` 分成两半：

- **低 16 位**：总引用数；
- **高 16 位**：其中“只引用 payload”的 skb 数量。

TCP 在发送队列里保存原 skb 时，会调用 `__skb_header_release()` 标记 `nohdr = 1`；之后 `skb_clone()` 产生的 clone 拿到 `hdr_len = skb_headroom(skb)`，可以放心在下层追加头部，因为上层承诺不再改头。这样的设计让 TCP 重传队列只需保存载荷与原头信息，发送路径的 clone 可以独立扩展 headroom，而不必把整个包复制一份。注释里也强调：这个约定不通用，依赖传输层严格按照 `alloc -> reserve -> __skb_header_release -> clone -> send` 的顺序使用。

## Allocation and Free

### Allocation Path

`__alloc_skb(size, gfp_mask, flags, node)` 的职责：分配 `struct sk_buff`（从 `skbuff_head_cache` 或 `fclone` 缓存），分配 head 缓冲区，并初始化 `skb_shared_info`：

- `size` 是线性区与尾部的总预算；实际分配会加上 `SKB_DATA_ALIGN(sizeof(struct skb_shared_info))`，使 `skb_shared_info` 落在 `end` 处。
- **接收路径**常用 `napi_alloc_skb()` / `netdev_alloc_skb()`：从 per-CPU page_frag 或 page_pool 分配 `head`，设置 `head_frag=1`，减少 slab 压力并便于 DMA 映射。
- **发送路径**常用 `sock_alloc_send_skb()` / `alloc_skb_with_frags()`：从 socket 内存记账中扣 `sk_wmem_alloc`，失败返回 `-ENOBUFS` 或 `-EPIPE`。
- `flags` 中的 `SKB_ALLOC_RX` 表示允许使用 `GFP_ATOMIC` 的预留内存（`pfmemalloc`），`SKB_ALLOC_NAPI` 表示 NAPI 上下文，`SKB_ALLOC_FCLONE` 表示从 fclone 缓存分配一对描述符。
- `__alloc_skb()` 会把 `skb_shared_info` 中 `dataref` 之前的字段清零，并把 `dataref` 设为 1；`frags[]` 内容不初始化，靠 `nr_frags=0` 保证不会被读到。

### Free Path and truesize Accounting

释放一个 skb 分两步：**先释放它指向的外部资源，再释放描述符本身**。

```c
// net/core/skbuff.c（Linux v7.2.7，节选）
static void skb_release_data(struct sk_buff *skb, enum skb_drop_reason reason)
{
	struct skb_shared_info *shinfo = skb_shinfo(skb);
	int i;

	if (!skb_data_unref(skb, shinfo))
		goto exit;

	if (skb_zcopy(skb)) {
		bool skip_unref = shinfo->flags & SKBFL_MANAGED_FRAG_REFS;

		skb_zcopy_clear(skb, true);
		if (skip_unref)
			goto free_head;
	}

	for (i = 0; i < shinfo->nr_frags; i++)
		__skb_frag_unref(&shinfo->frags[i], skb->pp_recycle);

free_head:
	if (shinfo->frag_list)
		kfree_skb_list_reason(shinfo->frag_list, reason);

	skb_free_head(skb);
exit:
	skb->pp_recycle = 0;
}
```

- **`skb_data_unref()`**：递减 `dataref`；如果不是最后一个引用，直接返回 false，不释放页片段也不释放 head。clone 共享数据时，只有最后一个引用负责释放。
- **零拷贝（zerocopy）**：`skb_zcopy()` 非空时先 `skb_zcopy_clear()` 通知 ubuf_info（例如释放用户页的 pinned 引用）；`SKBFL_MANAGED_FRAG_REFS` 表示 frags 的引用由外部统一管理，此时跳过逐个 `__skb_frag_unref()`。
- **`frag_list`**：递归 `kfree_skb_list_reason()` 释放整条链。
- **head 释放**：`head_frag=1` 走 `skb_free_frag()`（回到 page_frag 缓存或 page_pool），否则 `skb_kfree_head()`（kfree 或 kvfree）；`pp_recycle` 允许 page_pool 回收页给驱动。
- **描述符释放**：`kfree_skbmem()` 根据 `fclone` 类型还回 `skbuff_cache` 或成对归还 `skbuff_fclone_cache`。

`skb_release_head_state()` 释放“外部状态”：`dst` 引用（`skb_dst_drop`）、socket 析构回调、conntrack、扩展扩展区（`skb_ext_reset`）；`skb_release_all()` 依次调用它和 `skb_release_data()`。`kfree_skb()` 最终调用 `__kfree_skb()`。**`consume_skb()` 与 `kfree_skb()` 的区别主要是 drop 原因与 tracepoint**：正常消费用 `consume_skb()`，异常丢弃用 `kfree_skb_reason(skb, reason)`，后者会把 `SKB_DROP_REASON_*` 传给 tracepoint 和 drop monitor。

### Reference Counting Rules

- **`users`**：同一个描述符的引用计数。`skb_get(skb)` 增加；`kfree_skb()`/`consume_skb()` 减少；只有降到 0 才真正释放描述符与数据引用。不要把 `users` 与 `dataref` 混：前者管 skb 结构本身，后者管 head/页片段。
- **`skb_clone()`**：新描述符 `users=1`，共享数据 `dataref++`。
- **`skb_orphan()`**：断开 `sk` 与 `destructor`，但不释放 skb；常用于转发前去掉发送 socket 的记账归属，让目的 socket 接管。
- **`skb_orphan_frags()`**：把用户页片段转成内核可独立引用的形式，clone 前必须调用；失败通常意味着内存不足或页不可固定。
- **`pktgen`/AF_PACKET 等 `skb_shared()`**：共享的 skb 不能直接改头，必须 `skb_unclone()`；`skb_header_cloned()` 检查的是头是否可写，比 `skb_cloned()` 更细。

## Lifecycle Across the Stack

一条报文从网卡到应用，再反向发出，`sk_buff` 经历的典型变化如下：

| 阶段 | 谁分配/修改 | `skb` 状态变化 | 关键原则 |
| --- | --- | --- | --- |
| 网卡接收 | 驱动 NAPI：`napi_alloc_skb()` / page_pool，填 RX descriptor | `head` 来自 page_frag/page_pool；`data` 指向 MAC 头；`len` 为帧长 | 尽量让载荷留在页里，只线性化头部 |
| NAPI/GRO | `napi_gro_receive()`、`skb_gro_receive()` | 多个小包合并成一个 GSO skb，`gso_*` 写入 `skb_shared_info` | 合并的是描述符与页引用，不是整包拷贝 |
| 协议栈收包 | `eth_type_trans()`、`ip_rcv()`、`udp_rcv()` 等 | 每层 `skb_pull()` 摘头，更新 `network_header/transport_header`；必要时 `pskb_may_pull()` | 剥头只移动 `data`，不改载荷 |
| socket 入队 | `__udp_enqueue_schedule_skb()`、`tcp_v4_rcv()` | 可能 `skb_clone()` 给多个 listener；`skb_set_owner_r()` 记 socket 读内存 | `sk_rmem_alloc` 按 `truesize` 计；队列满要丢 |
| 应用读取 | `recvmsg()` / `tcp_recvmsg()` | `skb_copy_datagram_msg()` 把线性区与页片段拼给用户；读完后释放 skb | 拷贝不可避免时，按需只拷应用要的区间 |
| 发送准备 | TCP/UDP `sock_alloc_send_skb()`、`ip_append_data()` | `skb_reserve()` 留头空间，`skb_put()` 写数据；大包用页片段/`frag_list` | 发送队列在 `sk_wmem_alloc` 记账 |
| 协议栈发包 | `ip_queue_xmit()`、`udp_send_skb()`、`dev_queue_xmit()` | `skb_push()` 加 IP/TCP/UDP 头；原 skb 留在 TCP 重传队列，发送路径拿 clone | 头在 headroom 里拼，载荷不搬 |
| 驱动发送 | `ndo_start_xmit()` / XDP TX | DMA 映射 `skb` 的线性区与 frags，交给网卡 | 支持 SG/TSO 时不需要线性化；否则 `skb_linearize()` |
| 完成回收 | TX completion / NAPI poll | `dev_kfree_skb_any()`、`napi_consume_skb()`，page_pool 回收页 | 释放必须配对；最后一引用才解 `dataref` |

几个常见的生命周期陷阱：

- **在 `pskb_may_pull()` 之后继续用旧的头指针**：head 可能被重新分配，旧 `iph`/`uh` 指针悬空。
- **clone 后直接改头**：两个 skb 共享 `head`，必须 `skb_unclone()` 或 `pskb_expand_head()`。
- **把 `skb->data` 直接传给用户或硬件**：非线性 skb 的 `data_len > 0`，真正载荷还散在页片段里；要用 `skb_copy_bits()` 或 scatter-gather 接口。
- **忘记 `skb_orphan()` / `skb_set_owner_w()`**：发送路径会沿用上层 socket 的 `sk_wmem_alloc`，可能造成内存记账错误或释放在错误的上下文。
- **在中断上下文调用可能睡眠的分配**：收包路径用 `GFP_ATOMIC` / `napi_alloc_skb()`；进程上下文才可用 `GFP_KERNEL`。

## Observability

- **`/proc/slabinfo` 的 `skbuff_head_cache`、`skbuff_fclone_cache`**：活跃对象数与分配量；异常增长常见于 skb 泄漏或大量 clone 未释放。
- **`/proc/net/sockstat` 的 `sockets`、`TCP/TCP: mem`、`UDP: mem`**：socket 内核内存总量；和 `sk_rmem_alloc`/`sk_wmem_alloc` 对照。
- **`/proc/net/softnet_stat`**：每 CPU 的 `processed/dropped/time_squeezed`，判断 NAPI budget 或 backlog 是否打满。
- **tracepoint `skb:kfree_skb` / `skb:consume_skb`**：带 `reason`、`skbaddr`、location；配合 `dropwatch` 或 `perf trace` 定位丢弃点。`SKB_DROP_REASON_*` 是理解丢包的第一手枚举（`include/net/dropreason-core.h`）。
- **`ethtool -S`**：`rx_alloc_failed`、`tx_busy`、`rx_dropped` 等驱动计数，区分“协议栈丢”和“驱动/ring 丢”。
- **`bpftrace` 示例**：`kprobe:__alloc_skb { @[comm] = count(); }` 可看谁在疯狂分配 skb；`kprobe:kfree_skb_reason { @[arg2] = count(); }` 看丢弃原因分布（实际参数以 v7.2.7 原型为准，先 `bpftool btf dump` 确认）。

## Links

- [网络知识地图](/docs/CS/OS/Linux/net/README.md)
- [network 收发主线](/docs/CS/OS/Linux/net/network.md)
- [IP 层与分片](/docs/CS/OS/Linux/net/IP.md)
- [UDP 与队列内存](/docs/CS/OS/Linux/net/UDP.md)
- [NAPI 与 GRO](/docs/CS/OS/Linux/net/NAPI.md)
- [socket 队列与唤醒](/docs/CS/OS/Linux/net/socket.md)
- [modern：XDP、AF_XDP 与零拷贝](/docs/CS/OS/Linux/net/modern.md)

## References

1. [Linux v7.2.7 source — kernel.org](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tag/?h=v7.2.7)
2. [Linux kernel documentation — sk_buff](https://docs.kernel.org/networking/skbuff.html)
3. [Linux kernel documentation — Networking](https://docs.kernel.org/networking/index.html)
4. [Linux kernel documentation — Page Pool API](https://docs.kernel.org/networking/page_pool.html)