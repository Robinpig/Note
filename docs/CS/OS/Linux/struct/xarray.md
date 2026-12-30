## Introduction

版本基线 **v7.2.7**。

**XArray 是内核里“无符号长整数 → 指针/值”的稀疏映射**，从 4.20 引入，用来合并两套老实现：**radix tree**（基数树，页缓存按文件偏移索引页）与 **IDR**（整数 ID 分配器）。它保留了两者的优点——多级结构省内存、按索引快速定位、锁粒度小——并统一成一套 API：`xa_load()` 查、`xa_store()` 存、`xa_erase()` 删，值还可以挂 3 种 mark 供范围查找。

直观类比：它像一本**多级目录的活页账本**。账本的第 0 页放 64 个格子，每个格子要么直接放一张卡片（指针或整数），要么指向下一页更细的目录；只有某个区间真的放了东西，下层的目录页才分配。因此“只存了下标 10 亿的一个页”也只需要寥寥几个节点，而不是 10 亿个槽。

<div style="text-align: center;">

![XArray 的条目编码、多级索引与并发读写](../img/linux-xarray.svg)

</div>

<p style="text-align: center;">图 1. XArray 的条目编码、多级索引与并发读写：左卡是 xarray 与 xa_node 的字段；中卡是条目最低两位的编码规则与按索引逐层取槽；右卡是 xa_load 的 RCU 重试与 xa_store 的加锁/释放锁重试流程；下方汇总使用要点与常见坑。</p>

## Data Model and Entry Encoding

顶层结构与节点结构都在 `include/linux/xarray.h`：

```c
struct xarray {
	spinlock_t	xa_lock;
/* private: The rest of the data structure is not to be used directly. */
	gfp_t		xa_flags;
	void __rcu *	xa_head;
};
```

`xa_head` 有三种形态：NULL 表示空数组；**如果数组里只有下标 0 有非空条目，`xa_head` 就直接指向该条目**（不分配节点）；其余任何非空情况，`xa_head` 都指向一个 `xa_node`。也就是说，“只有一个元素且下标为 0”走的是无节点的捷径。

节点按 64 槽对齐：

```c
struct xa_node {
	unsigned char	shift;		/* Bits remaining in each slot */
	unsigned char	offset;		/* Slot offset in parent */
	unsigned char	count;		/* Total entry count */
	unsigned char	nr_values;	/* Value entry count */
	struct xa_node __rcu *parent;	/* NULL at top of tree */
	struct xarray	*array;		/* The array we belong to */
	union {
		struct list_head private_list;	/* For tree user */
		struct rcu_head	rcu_head;	/* Used when freeing node */
	};
	void __rcu	*slots[XA_CHUNK_SIZE];
	union {
		unsigned long	tags[XA_MAX_MARKS][XA_MARK_LONGS];
		unsigned long	marks[XA_MAX_MARKS][XA_MARK_LONGS];
	};
};
```

几个字段各司其职：

- **`shift`**：这个节点覆盖的索引范围中，每个槽以下还剩多少位。叶节点的 `shift == 0`（每个槽对应一个具体索引）；它上一级是 6，再上 12，以此类推。根节点的 `shift` 等于 `6 * (层数 - 1)`。
- **`offset`**：该节点在父节点 `slots[]` 中的下标，用于向上回溯更新 marks/计数。
- **`count` / `nr_values`**：分别统计所有非空槽（含普通指针、值条目、重试条目、sibling、节点指针）与“值条目 + 其 sibling”的数量，决定节点何时能回收、marks 是否要保留。
- **`slots[]`**：真正的条目数组，默认 64 个（`CONFIG_BASE_SMALL` 时为 16 个）；槽数由 `XA_CHUNK_SHIFT` 决定：
- **`tags`/`marks`**：三个 mark 位图，每个标记在每级节点上各有一份，作为“子树里是否含有带此标记的条目”的摘要。
- **`rcu_head` 与 `private_list` 共址**：节点正常在树中时，`private_list` 可供使用者挂私有链表；一旦开始 RCU 释放，同一块内存改作 `rcu_head`。

```c
#define XA_CHUNK_SHIFT		(IS_ENABLED(CONFIG_BASE_SMALL) ? 4 : 6)
#define XA_CHUNK_SIZE		(1UL << XA_CHUNK_SHIFT)
#define XA_CHUNK_MASK		(XA_CHUNK_SIZE - 1)
#define XA_MAX_MARKS		3
```

**每个条目本身也带编码信息**，因为对象指针按字对齐，最低位总是 0，空出来两位可用来区分类型（`xarray.h` 顶部注释）：

```c
/*
 * 00: Pointer entry
 * 10: Internal entry
 * x1: Value entry or tagged pointer
 *
 * Attempting to store internal entries in the XArray is a bug.
 *
 * Most internal entries are pointers to the next node in the tree.
 * The following internal entries have a special meaning:
 *
 * 0-62: Sibling entries
 * 256: Retry entry
 * 257: Zero entry
 *
 * Errors are also represented as internal entries, but use the negative
 * space (-4094 to -2).  They're never stored in the slots array; only
 * returned by the normal API.
 */
```

四类条目逐一展开：

| 最低两位 | 类型 | 构造 / 识别 | 说明 |
| --- | --- | --- | --- |
| `00` | 普通指针 | 直接存指针 | 对齐后的对象地址 |
| `10` | internal | `xa_mk_internal(v) = (v << 2) \| 2` | 节点指针也这样标记；0–62 是 sibling，256 retry，257 zero，负数是 errno |
| `x1` | 值条目 | `xa_mk_value(v) = (v << 1) \| 1` | 存非负整数，最多 `BITS_PER_LONG - 1` 位 |
| `x1` | 带标签指针 | `xa_tag_pointer(p, tag)` | 只给指针低两位打 0/1/3 标签，不向上传播 |

`xa_mk_value()` 开头有 `WARN_ON((long)v < 0)`：值条目表达不了负数；要存错误码用 `XA_ERROR(-errno)` 或返回 `xa_err()` 可解码的内部条目。`xa_is_err()` 的判断依据是“internal 且大于等于 `xa_mk_internal(-MAX_ERRNO)`”；`xa_err()` 把它右移两位还原成负 errno。

正常 API 用 `xa_is_advanced(entry)` 拒绝 advanced 条目：

```c
static inline bool xa_is_advanced(const void *entry)
{
	return xa_is_internal(entry) && (entry <= XA_RETRY_ENTRY);
}
```

`__xa_store()` 看到它直接返回 `XA_ERROR(-EINVAL)`，防止调用者把节点指针或 retry 标记当作普通数据塞进槽里。

## Multi-level Index Walk

索引到槽位的计算很简单：在节点 `node` 上取

```text
offset = (index >> node->shift) & XA_CHUNK_MASK
```

默认每层 6 位，64 位索引最多需要 **11 层节点**（根节点 `shift = 60`，往下依次是 54、48、…、0）；`CONFIG_BASE_SMALL` 下每层 4 位，需要 16 层。只有访问到的分支才会分配节点，所以稀疏索引下内存开销与“实际非空条目数 × 层数”同阶，而非与最大下标同阶。

查表主循环是 `xas_start()` → `xas_load()` → `xas_descend()`：

```c
void *xas_load(struct xa_state *xas)
{
	void *entry = xas_start(xas);

	while (xa_is_node(entry)) {
		struct xa_node *node = xa_to_node(entry);

		if (xas->xa_shift > node->shift)
			break;
		entry = xas_descend(xas, node);
		if (node->shift == 0)
			break;
	}
	return entry;
}
```

`xas_start()` 处理三种开头：`xa_head` 不是节点时，若索引不为 0 直接标记越界（因为单条目只能在 0 号位）；`xa_head` 是节点时，检查 `(index >> node->shift) > XA_CHUNK_MASK`，超出根节点覆盖范围就判越界，不去建树。`xas_descend()` 负责进入下一层：

```c
static __always_inline void *xas_descend(struct xa_state *xas,
					struct xa_node *node)
{
	unsigned int offset = get_offset(xas->xa_index, node);
	void *entry = xa_entry(xas->xa, node, offset);

	xas->xa_node = node;
	while (xa_is_sibling(entry)) {
		offset = xa_to_sibling(entry);
		entry = xa_entry(xas->xa, node, offset);
		if (node->shift && xa_is_node(entry))
			entry = XA_RETRY_ENTRY;
	}
	xas->xa_offset = offset;
	return entry;
}
```

`while (xa_is_sibling(entry))` 是**多索引条目**的读路径：一个值覆盖 `2^order` 个连续槽时，只有首槽存真值，其余槽存 sibling（内容为指向首槽偏移的 internal 条目）。查到任意一个被覆盖的索引时，`xas_descend()` 顺着 sibling 跳回首槽取真值。如果 `node->shift > 0` 却在该槽解出节点指针，说明与并发修改撞上了，返回 `XA_RETRY_ENTRY` 让外层重走；`xas_load()` 的第一层循环也能看到 `xas->xa_shift > node->shift` 时直接停住。

## Reading Under RCU

普通读接口是 `xa_load()`：

```c
void *xa_load(struct xarray *xa, unsigned long index)
{
	XA_STATE(xas, xa, index);
	void *entry;

	rcu_read_lock();
	do {
		entry = xa_zero_to_null(xas_load(&xas));
	} while (xas_retry(&xas, entry));
	rcu_read_unlock();

	return entry;
}
```

这里有三层保护：

1. **RCU 读锁**：读者可以无锁与写者并发；写者删除节点后不能立刻释放，`xa_node_free()` 会把 `node->array = XA_RCU_FREE`，再用 `call_rcu(&node->rcu_head, radix_tree_node_rcu_free)` 等宽限期结束再回收。
2. **重试循环**：`xas_retry()` 判断 `xa_is_zero(entry)` 或 `xa_is_retry(entry)`；为零条目时返回 true 但**不重置**（`xa_zero_to_null()` 会把它当 NULL 返回给上层），为 `XA_RETRY_ENTRY` 时 `xas_reset()` 重置遍历状态，下一轮从 `xa_head` 重新走。
3. **zero 条目归一**：开了 `XA_FLAGS_TRACK_FREE` 的 XArray 用 `XA_ZERO_ENTRY` 记录“这段范围是空闲的”，普通 API 的读必须把它当成 NULL，调用者看不到这个内部状态。

`xas_load()` 在 `__xa_store()` 的循环里也会被递归调用（例如处理冲突时），但它本身**不会扩展树**，只读、不做分配。

## Writing, Locking and Retrying

写入口是 `xa_store()`，它先取 `xa_lock`，再交给 `__xa_store()`：

```c
void *xa_store(struct xarray *xa, unsigned long index, void *entry, gfp_t gfp)
{
	void *curr;

	xa_lock(xa);
	curr = __xa_store(xa, index, entry, gfp);
	xa_unlock(xa);

	return curr;
}
```

```c
void *__xa_store(struct xarray *xa, unsigned long index, void *entry, gfp_t gfp)
{
	XA_STATE(xas, xa, index);
	void *curr;

	if (WARN_ON_ONCE(xa_is_advanced(entry)))
		return XA_ERROR(-EINVAL);
	if (xa_track_free(xa) && !entry)
		entry = XA_ZERO_ENTRY;

	do {
		curr = xas_store(&xas, entry);
		if (xa_track_free(xa))
			xas_clear_mark(&xas, XA_FREE_MARK);
	} while (__xas_nomem(&xas, gfp));

	return xas_result(&xas, xa_zero_to_null(curr));
}
```

几个值得注意的设计：

- **返回旧值**：成功时返回该下标原来的条目（可能是 error pointer），失败返回 `XA_ERROR(-ENOMEM)` 等；`xa_erase()` 就是 `xa_store(xa, index, NULL, gfp)` 的薄封装。`xa_store()` 返回时，后续 `xa_load()` 一定读到新值（对持锁者而言）。
- **锁可能中途释放**：若 `gfp` 允许睡眠，`__xas_nomem()` 会先 `xas_unlock_type()` 释放 `xa_lock`，用 `kmem_cache_alloc_lru(radix_tree_node_cachep, ...)` 分配一个备用节点，再重新拿锁，并把 `xa_node` 设为 `XAS_RESTART`；随后 `do...while` 重试 `xas_store()`，直到不再缺内存。因此 `__xa_store()` 的注释明确写着 “May release and reacquire xa_lock if @gfp flags permit”。代价是重试期间其他写者可能已改树，必须按新树重走；收益是分配节点时不必长时间持锁。
- **写者串行化**：所有写路径都经 `xa_lock`；高级 API 的 `__xa_*` 系列要求调用者已持锁。初始化时可用 `XA_FLAGS_LOCK_IRQ` / `XA_FLAGS_LOCK_BH` 让 `xa_lock()` 自动关中断或禁下半部。
- **高级接口**：`xa_store_bh()`/`xa_store_irq()` 是带保存中断状态的包装；`xa_cmpxchg()` 做条件替换；`xa_insert()` 仅在槽为空时插入；`xa_alloc()` 系列在带 `XA_FLAGS_ALLOC`/`XA_FLAGS_ALLOC1` 的数组上找空闲下标分配 ID。

`XA_FLAGS_ALLOC` 与 `xa_alloc()` 的关系：前者把 `XA_FREE_MARK` 当作空闲标记，`__xa_store()` 存 NULL 时会先写成 `XA_ZERO_ENTRY` 保留“已预留”语义，再清 `XA_FREE_MARK`；`xa_alloc()` 在 marks 的辅助下以接近 O(1) 的均摊代价找到指定范围内的空闲 ID。基于它的 `IDR`/`IDA` 接口（`idr_alloc()`、`ida_alloc()`）内部就是一个 `struct xarray`，旧驱动不必直接操作 XArray 也能享受同一套实现。

## Marks, Multi-index and Iteration

**marks** 是“给条目打的布尔标签”，最多 3 个（`XA_MARK_0`、`XA_MARK_1`、`XA_MARK_2`）。它与 tagged pointer 的区别在于：

- marks 由 `xa_set_mark(xa, index, mark)` / `xa_clear_mark()` / `xa_get_mark()` 维护，**会沿父节点向上聚合**：每个 `xa_node` 的 `marks[mark]` 位图记录该节点哪些 `slots[]` 子树里含有带此 mark 的条目。因此 `xa_find(xa, &index, max, mark)` 能跳过整片不含标记的子树。
- 只有存“真实条目”才能设 mark；空槽、NULL、internal 条目都不是有效目标。存储新值会清掉该位置的 mark（除非条目仍是原值）。
- tagged pointer 的标签是直接编码在指针低两位的私有标记，最多 3 个（0、1、3），**不复制到父节点、不能用于范围查找**，只适合“同一指针带少量状态位”的场合。

**多索引条目**（`CONFIG_XARRAY_MULTI`）允许一次覆盖对齐的 `2^order` 个连续索引，例如页缓存里的一个大 folio 可以占连续多个页槽。存储时首槽放真值，其余槽放 sibling 条目指回首槽；查找、删除、替换都按整个范围处理。`xa_get_order()` 可查某索引所属条目的阶数。若要把一个多索引条目拆小、或部分覆盖其中一部分索引，内核会用 `xas_split()`/`xas_try_split()` 在原有节点内建出子节点与 sibling 链；这套逻辑只在 `CONFIG_XARRAY_MULTI=y` 时编译进来。

**遍历**有两套：

- `xa_for_each(xa, index, entry)`：简单但每次查下一个都要从根重走，头文件注释估算为 `O(n.log(n))`；适合少量条目或代码体积敏感的场合。
- `xas_for_each(&xas, entry, max)`：用 `struct xa_state` 缓存当前路径，下一个索引可以就地推进，复杂度 O(n)。若循环中可能**释放并重取锁**，要配 `xas_pause(&xas)` 后再继续；若循环中删除当前条目，用 `xas_store(&xas, NULL)` 的入口则天然接住。

`xas_for_each()` 与 RCU 读写配合时，遍历期间读者不能拿锁、写者可能并发修改，所以每次迭代应允许遇到 `XA_RETRY_ENTRY` 并按 `xas_retry()` 的约定重走；`xa_for_each_marked()` 则只在带指定 mark 的条目上停下。

## Typical Users and Pitfalls

**典型用户**：

| 用户 | 用法 |
| --- | --- |
| 页缓存（`mm/filemap.c`） | `mapping->i_pages` 是 XArray，索引是文件页偏移，存 `struct folio *`，支持多索引大 folio |
| IDR / IDA（`lib/idr.c`） | 内部是 XArray，`idr_alloc()`/`ida_alloc()` 分配整数 ID，`xa_alloc()` 是底层 |
| 文件描述符表（`fs/file.c`） | fdtable 的 `fd` 是 XArray，索引是 fd 号，值是 `struct file *` |
| KVM 内存槽等 | 槽位号 → 内存槽对象的稀疏映射 |

**常见坑**：

- **值条目与指针混用**：`xa_store(xa, i, xa_mk_value(5), gfp)` 存的是整数 5，读回要 `xa_is_value(entry)` 判断后 `xa_to_value()`；直接把整数 5 当地址传进去会把未对齐指针写入，且普通 API 对未对齐指针没有 rescue。负数用 `XA_ERROR(-EINVAL)`，不要用 `xa_mk_value()`（会 WARN）。
- **advanced 条目不能存**：`xa_is_advanced()` 为真的 internal 条目（节点指针、sibling、retry、zero）传进 `xa_store()` 会得到 `-EINVAL`；要操作树结构必须用 `xas_store()` 等高级接口并自己维护不变量。
- **不持锁只能用 RCU 读**：`xa_load()` 内部会自己 `rcu_read_lock()`，可以裸调；但 `xas_load()` 要求调用者已持 `xa_lock` 或 RCU 读锁。遍历中若既要 `xa_load()` 又要在同一个 `rcu_read_lock()` 临界区里保持一致性，用 `xas_load()` 更合适。
- **读到的指针不能活过 RCU 宽限期**：`xa_load()` 返回后若解除了 RCU 读锁，写者随后可能把该条目删掉并释放对象；要长期持有对象需在锁内 `kref_get()`/引用计数或自行加锁。
- **marks 不是自动清理的**：删条目会清该位置的 mark，但写者仍需知道“哪些 mark 已设”；`xa_set_mark()`/`xa_clear_mark()` 不返回状态变化，批量操作需自己循环，或在 `xas_for_each` 遍历中用 `xas_set_mark()`/`xas_clear_mark()`。
- **内存不会立即归还**：删除最后一项只会把节点变成空节点，节点回收走 `call_rcu()` 延迟机制；高频增删大范围键值时要注意 RCU 宽限期内的内存占用。
- **下标范围与对齐**：`xa_head` 的单条目捷径只服务下标 0；多索引条目的起始下标必须按 `2^order` 对齐，`xa_store` 不会替你拆分已有条目，需先用 `xas_split()` 等处理冲突。

## Summary

| 维度 | 结论 |
| --- | --- |
| 定位 | 稀疏无符号长整数索引 → 指针/值/标记的多级树，4.20 起取代 radix tree 与 IDR |
| 节点 | `xa_node` 64 槽（BASE_SMALL 为 16），按 `shift` 每层取 6 位，64 位索引最多 11 层 |
| 条目编码 | `00` 指针、`10` internal、`x1` 值或 tagged pointer；值最多 `BITS_PER_LONG-1` 位且非负 |
| 读 | `xa_load()` 内部 RCU + `xas_retry()` 重走；节点经 `call_rcu()` 延迟释放 |
| 写 | `xa_store()` 持 `xa_lock`；缺内存时释放锁、分配、重取并重走；返回旧条目 |
| 冲突 | 多索引条目用 sibling 槽指回首槽，`CONFIG_XARRAY_MULTI`；marks 向上聚合辅助范围查找 |

## Links

- [Linux struct](/docs/CS/OS/Linux/struct/README.md)
- [list](/docs/CS/OS/Linux/struct/list.md)
- [hlist](/docs/CS/OS/Linux/struct/hlist.md)
- [页缓存](/docs/CS/OS/Linux/mm/PageCache.md)
- [RCU](/docs/CS/OS/Linux/Lock/RCU.md)
- [Linux](/docs/CS/OS/Linux/Linux.md)