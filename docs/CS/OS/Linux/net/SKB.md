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


## Page Pool, build_skb and napi_alloc_skb

### Two Allocation Strategies on RX

驱动收包时构造 SKB 有两条常见路线，选择直接决定内存分配器压力与页面复用率：

1. **`build_skb()` / `napi_build_skb()`**：把一块已经存在的页/帧缓冲包装成 SKB，不再单独分配 `skb->head` 数据区；最典型来源是 **page pool**（`net/core/page_pool.c`）或驱动自己维护的环形页池。v7.2.7：

```c
struct sk_buff *build_skb(void *data, unsigned int frag_size)
{
	struct sk_buff *skb = __build_skb(data, frag_size);

	if (likely(skb && frag_size)) {
		skb->head_frag = 1;
		skb_propagate_pfmemalloc(virt_to_head_page(data), skb);
	}
	return skb;
}
EXPORT_SYMBOL(build_skb);

/**
 * build_skb_around - build a network buffer around provided skb
 * @skb: sk_buff provide by caller, must be memset cleared
 * @data: data buffer provided by caller
 * @frag_size: size of data
```

`frag_size` 是数据缓冲大小，`__build_skb()` 在其上构造 `skb_shared_info`（放在末尾对齐处）；`skb->head_frag = 1` 表示 head 本身是 page frag，释放时会走 `put_page()` 而不是 `kfree()`；`skb_propagate_pfmemalloc()` 把页的 `pfmemalloc` 标记传给 `skb->pfmemalloc`，确保内存回收压力下该页被优先回收。page pool 的价值在于**页的 DMA 映射在多次收发之间复用**，避免每包 `dma_map_single/unmap` 的开销；XDP 的 `XDP_REDIRECT` 也依赖 page pool 的页可以在设备间直接传递。

2. **`napi_alloc_skb()`**：驱动自己没有现成页缓存时的 NAPI 分配入口：

```c
struct sk_buff *napi_alloc_skb(struct napi_struct *napi, unsigned int len)
{
	gfp_t gfp_mask = GFP_ATOMIC | __GFP_NOWARN;
	struct napi_alloc_cache *nc;
	struct sk_buff *skb;
	bool pfmemalloc;
	void *data;

	DEBUG_NET_WARN_ON_ONCE(!in_softirq());
	len += NET_SKB_PAD + NET_IP_ALIGN;

	/* If requested length is either too small or too big,
	 * we use kmalloc() for skb->head allocation.
	 */
	if (len <= SKB_WITH_OVERHEAD(SKB_SMALL_HEAD_CACHE_SIZE) ||
	    len > SKB_WITH_OVERHEAD(PAGE_SIZE) ||
	    (gfp_mask & (__GFP_DIRECT_RECLAIM | GFP_DMA))) {
		skb = __alloc_skb(len, gfp_mask, SKB_ALLOC_RX | SKB_ALLOC_NAPI,
				  NUMA_NO_NODE);
		if (!skb)
			goto skb_fail;
		goto skb_success;
	}

	len = SKB_HEAD_ALIGN(len);

	if (sk_memalloc_socks())
		gfp_mask |= __GFP_MEMALLOC;

	local_lock_nested_bh(&napi_alloc_cache.bh_lock);
	nc = this_cpu_ptr(&napi_alloc_cache);

	data = page_frag_alloc(&nc->page, len, gfp_mask);
	pfmemalloc = page_frag_cache_is_pfmemalloc(&nc->page);
	local_unlock_nested_bh(&napi_alloc_cache.bh_lock);

	if (unlikely(!data))
		return NULL;

	skb = __napi_build_skb(data, len);
	if (unlikely(!skb)) {
		skb_free_frag(data);
		return NULL;
```

要点：

- `len += NET_SKB_PAD + NET_IP_ALIGN` 预留头部空间；太小的包会走 `__alloc_skb()` 的 kmalloc 头部，太大的包（超过一页可容纳）退回 kmalloc；中间尺寸走 **per-CPU `page_frag_cache`**（`page_frag_alloc()`），从当前 CPU 的碎片页里切一块，减少 `alloc_pages()` 频率；
- 只能在 softirq 上下文调用（`DEBUG_NET_WARN_ON_ONCE(!in_softirq())`）；`GFP_ATOMIC | __GFP_NOWARN` 表示不会睡眠、失败也不打 OOM 警告；
- 与 `alloc_skb()` 的区别：`napi_alloc_skb` 明确是 RX/NAPI 专用（带 `SKB_ALLOC_RX | SKB_ALLOC_NAPI` 标记，使用 per-CPU NAPI skb cache），进程上下文发送路径不能拿它当通用分配器。

**页池 vs page_frag 的选择**：小包高 PPS + 驱动支持 page pool → page pool + `build_skb`（零分配、DMA 复用）；不支持 page pool 或包大小跨度大 → `napi_alloc_skb` + page_frag；大包（jumbo）常用 `napi_alloc_frag` + `build_skb` 或页池的大 chunk。两者共同的目标都是让 `skb->head` 来自可复用的页，而不是每包一次 `kmalloc-2k/4k`。

## skb_ext: Sidecar Metadata Without Growing sk_buff

`struct sk_buff` 本身已经很紧凑，但现代协议需要挂很多可选扩展：IPsec `sec_path`、MPTCP 元数据、MCTP flow、bridge 信息等。v7.2.7 用 **`skb_ext`** 统一做 sidecar：

```c
struct skb_ext {
	refcount_t refcnt;
	u8 offset[SKB_EXT_NUM]; /* in chunks of 8 bytes */
	u8 chunks;		/* same */
	char data[] __aligned(8);
};
```

- `refcnt`：扩展块本身引用计数，`skb_clone()` 时递增；`skb->active_extensions` 是位图，标识当前启用了哪些扩展；
- `offset[SKB_EXT_NUM]`：每个扩展类型在 `data[]` 里的偏移（按 8 字节 chunk 计）；`chunks` 是总占用 chunk 数；
- `skb_ext_add(skb, id)` 按需分配/扩容，返回该扩展结构指针；`skb_ext_find()` 只查不建；`__skb_ext_put()` 在 `skb_release_data()` 里释放；
- 因为 `skb_ext` 是一整块带头部的内存，**clone 时只增加 `refcnt`，修改时需 copy-on-write**（`skb_ext_set`/`__skb_ext_set` 的调用方要处理 unclone）；不理解这个语义直接改 clone 后的扩展会污染原 skb；
- 排障时 `/proc/slabinfo` 的 `skbuff_ext_cache` 增长可反映扩展分配；若发现某扩展泄漏，追 `skb_ext_add()` 的调用路径而不是 `kfree_skb()`。

## Drop Reasons: Why kfree_skb_reason Matters

`kfree_skb_reason(skb, reason)` 的 `enum skb_drop_reason` 定义在 `include/net/dropreason-core.h`，覆盖从驱动到 socket 的常见丢弃点：

```c
enum skb_drop_reason {
	/**
	 * @SKB_NOT_DROPPED_YET: skb is not dropped yet (used for no-drop case)
	 */
	SKB_NOT_DROPPED_YET = 0,
	/** @SKB_CONSUMED: packet has been consumed */
	SKB_CONSUMED,
	/** @SKB_DROP_REASON_NOT_SPECIFIED: drop reason is not specified */
	SKB_DROP_REASON_NOT_SPECIFIED,
	/**
	 * @SKB_DROP_REASON_NO_SOCKET: no valid socket that can be used.
	 * Reason could be one of three cases:
	 * 1) no established/listening socket found during lookup process
	 * 2) no valid request socket during 3WHS process
	 * 3) no valid child socket during 3WHS process
	 */
	SKB_DROP_REASON_NO_SOCKET,
	/** @SKB_DROP_REASON_SOCKET_CLOSE: socket is close()d */
	SKB_DROP_REASON_SOCKET_CLOSE,
	/** @SKB_DROP_REASON_SOCKET_FILTER: dropped by socket filter */
	SKB_DROP_REASON_SOCKET_FILTER,
	/** @SKB_DROP_REASON_SOCKET_RCVBUFF: socket receive buff is full */
	SKB_DROP_REASON_SOCKET_RCVBUFF,
	/**
	 * @SKB_DROP_REASON_UNIX_DISCONNECT: recv queue is purged when SOCK_DGRAM
	 * or SOCK_SEQPACKET socket re-connect()s to another socket or notices
	 * during send() that the peer has been close()d.
	 */
```

- 每个 drop 点都应带**最具体**的 reason（如 `SKB_DROP_REASON_NO_SOCKET` vs `SKB_DROP_REASON_SOCKET_RCVBUFF`），`skb:kfree_skb` tracepoint 与 `dropwatch`/`perf` 统计按 reason 聚合；
- 上层看到的“丢包”要结合位置区分：驱动 ring 满丢（`ethtool -S`、`rx_dropped`）→ 协议栈丢（`softnet_stat`、`nstat`）→ socket 层丢（`SKB_DROP_REASON_SOCKET_RCVBUFF`/`TCPRcvQDrop`）；
- 新增 drop 点时优先复用已有枚举，避免自定义一个笼统字符串导致观测不可聚合；用户态 `dropwatch`/BPF 程序读取的是 `arg2`（reason 枚举值），需要对照 v7.2.7 的 `dropreason-core.h` 解码。

## SG, GSO and Checksum Control Block

SKB 的 `skb_shared_info` 同时承载两套“卸载控制块”：

- **GSO/分段**：`gso_size`、`gso_segs`、`gso_type`、`gso_partial_features`（`skb_shinfo()->gso_partial_features` 与 features 位图）；发送路径据此决定是否 `skb_gso_segment()`，详见 [Offload](/docs/CS/OS/Linux/net/Offload.md)；
- **校验和**：`ip_summed`（`CHECKSUM_NONE`/`UNNECESSARY`/`COMPLETE`/`PARTIAL`）、`csum_start`/`csum_offset`（`CHECKSUM_PARTIAL` 有效）、`csum_level`（嵌套封装层数）、`csum_not_inet`（CRCs 等非 inet 校验和）；`skb->encapsulation` 表示外层/内层头位置不同，`skb_set_inner_transport_header()` 与 `skb_reset_inner_headers()` 用于 tunnel 场景；
- **frags 与 ubuf**：`skb_shinfo()->frags[]` 是 page frags，`nr_frags` 受 `MAX_SKB_FRAGS` 限制；`skb_copy_ubufs()` 是 zerocopy 发送（MSG_ZEROCOPY）与转发场景的兜底：

```c
int skb_copy_ubufs(struct sk_buff *skb, gfp_t gfp_mask)
{
	int num_frags = skb_shinfo(skb)->nr_frags;
	struct page *page, *head = NULL;
	int i, order, psize, new_frags;
	u32 d_off;

	if (!skb_frags_readable(skb))
		return -EFAULT;

	if (skb_shared(skb) || skb_unclone(skb, gfp_mask))
		return -EINVAL;

	if (!num_frags)
		goto release;

	/* We might have to allocate high order pages, so compute what minimum
	 * page order is needed.
	 */
	order = 0;
	while ((PAGE_SIZE << order) * MAX_SKB_FRAGS < __skb_pagelen(skb))
		order++;
	psize = (PAGE_SIZE << order);

	new_frags = (__skb_pagelen(skb) + psize - 1) >> (PAGE_SHIFT + order);
	for (i = 0; i < new_frags; i++) {
		page = alloc_pages(gfp_mask | __GFP_COMP, order);
		if (!page) {
			while (head) {
				struct page *next = (struct page *)page_private(head);
				put_page(head);
				head = next;
			}
			return -ENOMEM;
		}
		set_page_private(page, (unsigned long)head);
		head = page;
	}

	page = head;
	d_off = 0;
```

`skb_copy_ubufs()` 把用户页（`ubuf_info` 引用的用户内存页）复制成内核普通页 frags，原因是某些路径（如转发到另一个 netns/设备、某些驱动的线性化要求）不能继续引用用户页；函数会拒绝 `skb_shared()` 或 `skb_unclone()` 失败的 skb，并可能分配高阶聚合页（`get_order` 计算 `order`）来容纳所有 frags。看到 `skb_copy_ubufs()` 被频繁调用，通常意味着 zerocopy 发送在某个中间设备/协议层被迫退化成拷贝，需要检查路径上是否经过 veth/tun/不支持 SG 的设备。

## Quick Reference: Where Each Field Matters

| 场景 | 关键字段/函数 | 说明 |
| :-- | :-- | :-- |
| RX 驱动收包 | `build_skb`/`napi_build_skb`/`napi_alloc_skb` | 选择 page pool 或 page_frag，决定 head 是否 `head_frag` |
| 克隆/转发 | `skb_clone`、`skb_shared_info.dataref` | 只增引用；改头部/数据前 `skb_unclone`/`pskb_expand_head` |
| GSO 发送 | `skb_is_gso`、`gso_type`、`gso_size` | 不满足设备能力时 `skb_gso_segment` 软件分段 |
| 校验和 | `ip_summed`、`csum_start`、`checksum_help` | `CHECKSUM_PARTIAL` 出错时软件补齐并 `skb_warn_bad_offload` |
| 协议扩展 | `skb_ext_add`/`skb_ext_find`/`active_extensions` | IPsec/MPTCP/MCTP 等 sidecar，clone 走引用计数 |
| 丢包定位 | `kfree_skb_reason` + `skb_drop_reason` | `skb:kfree_skb` trace 与 dropwatch 聚合 |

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