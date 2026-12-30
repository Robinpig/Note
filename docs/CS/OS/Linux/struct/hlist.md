## Introduction

版本基线 **v7.2.7**。

`hlist`（hash list）是 `list_head` 的**哈希桶专用变体**：哈希表通常有成千上万个桶，每个桶却只挂一两个元素，为每个桶维护双向循环的两个指针太浪费，所以 `hlist_head` 只保留一个 `first` 指针。代价是**不能 O(1) 取尾**、也不支持反向遍历；换来的是桶数组内存减半，以及删除时不需要区分“首节点还是中间节点”。

它的设计巧思全在 `hlist_node.pprev`：它存的不是“前一个节点”，而是“**前一个节点的 `next` 字段（或桶头 `first` 字段）的地址**”。因为拿的是字段地址，删除任何位置都只需一句 `*pprev = next`，首节点和中间节点走同一条代码路径。可以把 `pprev` 理解成“**指向前驱链指针的指针**”：顺着 `*pprev` 能找到前驱的 `next`，改它也就改了前驱对后继的指向。

<div style="text-align: center;">

![hlist 的桶头布局、pprev 删除与 nulls 变体](../img/linux-hlist.svg)

</div>

<p style="text-align: center;">图 1. hlist 的桶头布局、pprev 删除与 nulls 变体：左卡是 hlist_head 与 hlist_node 的字段关系；中卡是 hlist_add_head/__hlist_del 的改指针顺序；右卡是 hlist_nulls 用最低位标记链尾的无锁读协议；下方汇总哈希表场景的使用要点。</p>

## Layout and Pointer-to-Pointer

结构定义在 `include/linux/types.h`，注释与初始化宏在 `include/linux/list.h`：

```c
/*
 * Double linked lists with a single pointer list head.
 * Mostly useful for hash tables where the two pointer list head is
 * too wasteful.
 * You lose the ability to access the tail in O(1).
 */

#define HLIST_HEAD_INIT { .first = NULL }
#define HLIST_HEAD(name) struct hlist_head name = {  .first = NULL }
#define INIT_HLIST_HEAD(ptr) ((ptr)->first = NULL)
static inline void INIT_HLIST_NODE(struct hlist_node *h)
{
	h->next = NULL;
	h->pprev = NULL;
}
```

```c
struct hlist_head {
	struct hlist_node *first;
};

struct hlist_node {
	struct hlist_node *next, **pprev;
};
```

对一个非空桶，指针关系可以画成：

```text
buckets[3].first ──► node A ──► node B ──► NULL
                    ◄── A.pprev = &buckets[3].first
      B.pprev = &A.next
```

`pprev` 的三种状态直接对应调用方式：

| 节点位置 | `node->pprev` 指向 | 改为 NULL 的含义 |
| --- | --- | --- |
| 桶中首节点 | `&bucket->first` | 尚未插入或被 `INIT_HLIST_NODE()` 清过 |
| 桶中中间节点 | `&prev->next` | 同上 |
| 已 `hlist_del()` | `LIST_POISON2` | 毒地址，不能再用 |

`hlist_unhashed(h)` 就是 `!h->pprev`，用于判断节点是否处于“未挂接”状态；无锁上下文里必须用 `hlist_unhashed_lockless()`，它用 `READ_ONCE()` 避免读到撕裂的 `pprev`（与初始化/删除中的 `WRITE_ONCE()` 配对）。空桶判断用 `hlist_empty()`，它读的是 `h->first`。

## Insert and Delete

`hlist_add_head()` 把新节点插到桶首，顺序很重要：

```c
static inline void hlist_add_head(struct hlist_node *n, struct hlist_head *h)
{
	struct hlist_node *first = h->first;
	WRITE_ONCE(n->next, first);
	if (first)
		WRITE_ONCE(first->pprev, &n->next);
	WRITE_ONCE(h->first, n);
	WRITE_ONCE(n->pprev, &h->first);
}
```

先把 `n->next` 指向旧首节点，让旧首节点的 `pprev` 改指 `&n->next`，**再把桶头 `h->first` 发布为 `n`**，最后补上 `n->pprev = &h->first`。注意最后一步在发布之后：无锁读者若已经看到链上的 `n`，不会依赖 `n->pprev`（遍历只用 `next`）；而写者之间由桶锁串行化，不需要在发布前看到 `n->pprev`。

在已有节点前/后插入分别用 `hlist_add_before()` 和 `hlist_add_behind()`：

```c
static inline void hlist_add_behind(struct hlist_node *n,
				    struct hlist_node *prev)
{
	WRITE_ONCE(n->next, prev->next);
	WRITE_ONCE(prev->next, n);
	WRITE_ONCE(n->pprev, &prev->next);

	if (n->next)
		WRITE_ONCE(n->next->pprev, &n->next);
}
```

删除的核心只有几行：

```c
static inline void __hlist_del(struct hlist_node *n)
{
	struct hlist_node *next = n->next;
	struct hlist_node **pprev = n->pprev;

	WRITE_ONCE(*pprev, next);
	if (next)
		WRITE_ONCE(next->pprev, pprev);
}
```

`*pprev = next` 一句话同时覆盖两种情况：

- `n` 是中间节点：`pprev` 指向 `prev->next`，这句等价于 `prev->next = next`；
- `n` 是首节点：`pprev` 指向 `bucket->first`，这句等价于 `bucket->first = next`。

随后若还有后继，把后继的 `pprev` 指向前驱的 `next` 字段地址（它已经从 `&n->next` 变成 `pprev`）。这就是 `pprev` 相对“普通 `prev` 节点指针”省掉首节点特判的原因。

对外两个删除函数的区别是删除后的状态：

```c
static inline void hlist_del(struct hlist_node *n)
{
	__hlist_del(n);
	n->next = LIST_POISON1;
	n->pprev = LIST_POISON2;
}

static inline void hlist_del_init(struct hlist_node *n)
{
	if (!hlist_unhashed(n)) {
		__hlist_del(n);
		INIT_HLIST_NODE(n);
	}
}
```

- `hlist_del()` 后节点处于 **hashed 但已摘除** 的 undefined 状态（`pprev` 为 poison），不能再 `hlist_del()`；
- `hlist_del_init()` 删除后把 `next/pprev` 都置 NULL，节点回到 unhashed，可复用、可再用 `hlist_unhashed()` 判断。它也自带 `hlist_unhashed()` 检查，因此对已经 init 的节点调用是安全的空操作。

## Traversal

哈希桶通常只向前遍历。不带宿主的版本与直接取宿主的版本：

```c
#define hlist_for_each_entry(pos, head, member)				\
	for (pos = hlist_entry_safe((head)->first, typeof(*(pos)), member);\
	     pos;							\
	     pos = hlist_entry_safe((pos)->member.next, typeof(*(pos)), member))
```

`hlist_entry_safe()` 会在指针为 NULL 时直接返回 NULL，因此循环条件只需写 `pos`。**边遍历边删除**同样要用 `_safe` 变体：

```c
#define hlist_for_each_entry_safe(pos, n, head, member) 		\
	for (pos = hlist_entry_safe((head)->first, typeof(*pos), member);\
	     pos && ({ n = pos->member.next; 1; });			\
	     pos = hlist_entry_safe(n, typeof(*pos), member))
```

它在进入每轮循环前把 `pos->member.next` 存进 `n`，所以循环体里删除 `pos` 不会影响下一轮。`hlist_for_each_entry_safe` 的 `n` 是 `struct hlist_node *`，不是宿主指针，这一点与 `list_for_each_entry_safe` 不同。

## hlist_nulls: Marker Terms for Lockless Readers

`include/linux/list_nulls.h` 是 hlist 的一个特殊变体，专为**无锁读、并发 resize 的哈希表**设计。头文件开头交代了它的出发点：

```c
/*
 * Special version of lists, where end of list is not a NULL pointer,
 * but a 'nulls' marker, which can have many different values.
 * (up to 2^31 different values guaranteed on all platforms)
 *
 * In the standard hlist, termination of a list is the NULL pointer.
 * In this special 'nulls' variant, we use the fact that objects stored in
 * a list are aligned on a word (4 or 8 bytes alignment).
 * We therefore use the last significant bit of 'ptr' :
 * Set to 1 : This is a 'nulls' end-of-list marker (ptr >> 1)
 * Set to 0 : This is a pointer to some object (ptr)
 */

struct hlist_nulls_head {
	struct hlist_nulls_node *first;
};

struct hlist_nulls_node {
	struct hlist_nulls_node *next, **pprev;
};
#define NULLS_MARKER(value) (1UL | (((long)value) << 1))
```

普通 hlist 用 NULL 表示链尾；`hlist_nulls` 用 `NULLS_MARKER(value)` 表示链尾，最低位固定为 1，节点指针对齐后最低位为 0，因此一个位就能区分“对象指针”和“结束标记”。判断与解码：

```c
static inline int is_a_nulls(const struct hlist_nulls_node *ptr)
{
	return ((unsigned long)ptr & 1);
}

static inline unsigned long get_nulls_value(const struct hlist_nulls_node *ptr)
{
	return ((unsigned long)ptr) >> 1;
}
```

**为什么要给链尾带上一个可变的 value？** 哈希表 resize 时，桶里的节点会被重新分配到新桶。无锁读者拿着旧桶头遍历时，无法区分“这是同一条链正常走完”还是“中途桶头已被替换、链被改写”。做法是：读者开始遍历时**记住当前链尾 marker 的 value**；遍历结束后再比对一次标记是否变化，或者通过 `get_nulls_value()` 判断桶是否已切换，若变化就重新查表。`hlist_nulls_del()` 只把 `pprev` 写成 poison、**不改 `next`**，让正在遍历的读者仍能沿 `next` 走到带标记的链尾：

```c
static inline void hlist_nulls_del(struct hlist_nulls_node *n)
{
	__hlist_nulls_del(n);
	WRITE_ONCE(n->pprev, LIST_POISON2);
}
```

与之配套的 `hlist_nulls_add_head()` 与普通 `hlist_add_head()` 类似，只是判断后继是否为空时改为 `!is_a_nulls(first)`。注意头文件注释反复强调：`hlist_nulls_del()` 不会把节点留在 unhashed 状态，不能靠 `hlist_nulls_unhashed()` 判断它被删过；需要这种语义时用 `hlist_nulls_del_init_rcu()` 等专用版本。

## Typical Users and Pitfalls

hlist 的典型用户都是“**桶多、每桶短**”的哈希表：

- **dentry 哈希表**：dcache 用 `hlist_bl`（带每桶位锁的变体）组织 dentry；
- **网络协议栈**：`ehash`（established 连接）、UDP/TCP 的 hash 查找，部分无锁查找用 `hlist_nulls`；
- **netfilter conntrack**：连接跟踪表按哈希桶用 hlist 挂连接；
- **PID 哈希表**：进程查找的 `pid_hash`。

使用要点：

- **不要拿 hlist 当队列**：只有 `first`，取尾要 O(n)，也没有 `list_add_tail()`；需要 O(1) 取尾就用 `list_head`。
- **`hlist_del()` 后不能 `hlist_unhashed()`**：`pprev` 被写成 `LIST_POISON2` 非 NULL，判断为“仍 hashed”。要么用 `hlist_del_init()`，要么删前删后自己保证不重复判断。
- **`hlist_del_init()` 只在 `pprev != NULL` 时执行**：它对已 init 节点是安全的，但不会对 `LIST_POISON2` 状态做修复；重复删除未 init 的节点仍会写坏内存。
- **RCU 读用 `hlist_*_rcu` 变体**：写者加锁、读者用 `hlist_for_each_entry_rcu()` 且持 `rcu_read_lock()`；删除用 `hlist_del_rcu()`/`hlist_del_init_rcu()`，节点释放前等宽限期。
- **hlist_nulls 的读者必须校验 marker**：只比较节点字段而不校验 `get_nulls_value()`，resize 时可能把旧桶的链尾误当成正常结束，或陷入错误的重查逻辑。
- **桶锁保护的是整桶链**：`hlist_add_head()` 自身不取锁，多写者并发操作同一桶时必须由调用者持锁（或按 rcuhlist 约定只允许一个写者）。

## Links

- [Linux struct](/docs/CS/OS/Linux/struct/README.md)
- [list](/docs/CS/OS/Linux/struct/list.md)
- [xarray](/docs/CS/OS/Linux/struct/xarray.md)
- [RCU](/docs/CS/OS/Linux/Lock/RCU.md)
- [Linux](/docs/CS/OS/Linux/Linux.md)