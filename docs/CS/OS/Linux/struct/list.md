## Introduction

版本基线 **v7.2.7**。

`list_head` 是内核里使用最广的容器：**把两个指针直接嵌进业务结构体，靠 `container_of()` 从节点反推宿主**。它不负责分配内存，也不保存元素类型，只维护一条双向循环链；因此同一个对象能同时挂在多条链上（例如进程既在父进程的 `children` 链、又在兄弟链上），而每个集合只多花两个指针。

把它想成“**串在对象身上的链环**”最容易理解：`struct task_struct` 里嵌一个 `struct list_head sibling`，就像对象侧面焊了一个环；把环挂进哪条链，对象就在哪个集合里。代价是环和对象生命周期绑死，不能像 C++ `std::list` 那样独立分配节点；收益是零额外分配、零拷贝，且摘链时不需要知道宿主类型。

<div style="text-align: center;">

![list_head 的结构、增删与遍历](../img/linux-list.svg)

</div>

<p style="text-align: center;">图 1. list_head 的结构、增删与遍历：左卡是嵌入宿主的结构与 container_of；中卡是 __list_add/__list_del 的改指针顺序与 poison；右卡是遍历宏及 RCU 变体；下方汇总 DEBUG_LIST/LIST_HARDENED 的检查项与使用要点。</p>

## Layout and Initialization

链表节点与头节点是同一个类型（`include/linux/types.h`）：

```c
struct list_head {
	struct list_head *next, *prev;
};
```

**头节点自己也是一个 `list_head`**，空表就是 `next` 与 `prev` 都指回自己。初始化与声明宏都在 `include/linux/list.h`：

```c
#define LIST_HEAD(name) \
	struct list_head name = LIST_HEAD_INIT(name)

static inline void INIT_LIST_HEAD(struct list_head *list)
{
	WRITE_ONCE(list->next, list);
	WRITE_ONCE(list->prev, list);
}
```

用 `LIST_HEAD(my_list);` 声明一个空表头；把已有节点加入链表前必须先 `INIT_LIST_HEAD(&obj->member)`，否则它的 `next/prev` 是野值，插入后会把链写坏。反过来，判断链表是否为空只能对**表头**调用 `list_empty()`，不能对已被删除的节点调用——`list_del()` 之后节点处于 poison 状态，`list_empty()` 不会返回真。

从成员指针取宿主靠 `container_of()`：

```c
#define list_entry(ptr, type, member) \
	container_of(ptr, type, member)
```

它的运算就是把成员地址减去 `offsetof(type, member)`。这里没有类型检查：`member` 写错名字会编译失败，但若同一个结构体嵌了两个 `list_head` 而传错成员，编译期发现不了，运行期会取到错位的对象。

## Adding and Removing Nodes

头插与尾插的差别只在传给 `__list_add()` 的相邻节点：

```c
static __always_inline void list_add(struct list_head *new,
				     struct list_head *head)
{
	__list_add(new, head, head->next);
}

static inline void list_add_tail(struct list_head *new, struct list_head *head)
{
	__list_add(new, head->prev, head);
}
```

注释里写得很直白：`list_add()` 插在 head 之后，适合做**栈**；`list_add_tail()` 插在 head 之前，适合做**队列**。真正改指针的是 `__list_add()`：

```c
static inline void __list_add(struct list_head *new,
			      struct list_head *prev,
			      struct list_head *next)
{
	if (!__list_add_valid(new, prev, next))
		return;

	next->prev = new;
	new->next = next;
	new->prev = prev;
	WRITE_ONCE(prev->next, new);
}
```

先填 `new` 的两个指针，再把邻居的 `next/prev` 接过来，**最后一步才用 `WRITE_ONCE()` 把 `prev->next` 指向新节点**。对无锁读者来说，节点在最后一步发布之前必须已经完整：读者只要看到链上的 `new`，它的 `next/prev` 和宿主内容都已就绪。注意 `WRITE_ONCE()` 只保证这一处不被编译器拆写、不与其他访问混淆，**并不替代锁**；并发写同一条链仍需外部锁。

删除的核心是让前驱和后继互相跳过自己：

```c
static inline void __list_del(struct list_head * prev, struct list_head * next)
{
	next->prev = prev;
	WRITE_ONCE(prev->next, next);
}
```

对外有三个常用入口，区别在删除后节点处于什么状态：

```c
static inline void list_del(struct list_head *entry)
{
	__list_del_entry(entry);
	entry->next = LIST_POISON1;
	entry->prev = LIST_POISON2;
}

static inline void list_del_init(struct list_head *entry)
{
	__list_del_entry(entry);
	INIT_LIST_HEAD(entry);
}
```

- `list_del()` 把 `next/prev` 写成 `LIST_POISON1/2`，是**不可用的毒指针**；之后误用 `entry->next` 会很快缺页或触发 hardening，适合“删完即将释放”的场景。
- `list_del_init()` 删除后把节点重置成自环，可再次 `list_empty()` 判断、也可重新插入；适合节点还要复用或需要知道自己“已摘下”的场景。

还有一个带内存序的变体：

```c
static inline void list_del_init_careful(struct list_head *entry)
{
	__list_del_entry(entry);
	WRITE_ONCE(entry->prev, entry);
	smp_store_release(&entry->next, entry);
}
```

它必须与 `list_empty_careful()` 配对：前者用 release 写 `next`，后者用 acquire 读 `next` 并再确认 `prev` 也指回自己，从而保证「`list_del_init_careful()` 之前的写操作」对看到空表的读者可见。注释也提醒，若链表还可能被其他 CPU 重新 `list_add()`，这种无锁判空并不安全。

另外，v7.2.7 的 `list.h` 提供了 `list_add_tail_release()`：它用 `smp_store_release(&prev->next, new)` 发布新尾节点，专门服务**前向无锁遍历的队列**。

## Traversal Macros

遍历有两种层次：直接走 `list_head` 指针，或让宏内嵌 `container_of` 直接给出宿主：

```c
#define list_for_each(pos, head) \
	for (pos = (head)->next; !list_is_head(pos, (head)); pos = pos->next)

#define list_for_each_entry(pos, head, member)				\
	for (pos = list_first_entry(head, typeof(*pos), member);	\
	     !list_entry_is_head(pos, head, member);			\
	     pos = list_next_entry(pos, member))
```

`list_for_each_entry()` 从首元素开始，每轮用 `list_next_entry()` 取下一个宿主，直到成员指针重新等于 `head`。反向遍历用 `list_for_each_entry_reverse()`；从当前位置继续遍历用 `_continue` 变体。

**边遍历边删除**必须用 `_safe` 宏：

```c
#define list_for_each_entry_safe(pos, n, head, member)			\
	for (pos = list_first_entry(head, typeof(*pos), member),	\
		n = list_next_entry(pos, member);			\
	     !list_entry_is_head(pos, head, member); 			\
	     pos = n, n = list_next_entry(n, member))
```

它每轮提前把下一个节点存进 `n`，因此循环体里 `list_del(&pos->member)` 之后，下一轮仍有合法的 `n`。直接用 `list_for_each_entry()` 删除当前元素，循环更新表达式会去读已被 poison 的 `pos->member.next`。

`safe` 的边界也要说清楚：它只保护**删除当前这一个节点**。若循环体里把 `n` 也删了，下一轮的 `pos = n` 仍是已删节点；若循环体内**释放了外层锁**，则 `n` 可能已被其他人摘走，此时回到锁内可用 `list_safe_reset_next(pos, n, member)` 重新取一次后继，前提是 `pos` 仍被钉在链上。

## RCU Variants

允许读者无锁遍历、写者并发修改时，使用 `include/linux/rculist.h` 的 `_rcu` 变体。`list_del_rcu()` 的注释点出了关键差异：

```c
/**
 * list_del_rcu - deletes entry from list without re-initialization
 *
 * In particular, it means that we can not poison the forward
 * pointers that may still be used for walking the list.
 *
 * Note that the caller is not permitted to immediately free
 * the newly deleted entry.  Instead, either synchronize_rcu()
 * or call_rcu() must be used to defer freeing until an RCU
 * grace period has elapsed.
 */
static inline void list_del_rcu(struct list_head *entry)
{
	__list_del_entry(entry);
	entry->prev = LIST_POISON2;
}
```

因为读者可能刚拿到 `entry` 并且下一步要读 `entry->next`，所以 `list_del_rcu()` **不能 poison `next`**，只把 `prev` 写成 poison，让“仍持有该节点的读者”能走完这一趟；节点本身要等 `synchronize_rcu()` 或 `call_rcu()` 过宽限期后才能释放。插入用 `list_add_rcu()` / `list_add_tail_rcu()`，读者用 `list_for_each_entry_rcu()`。写者之间仍要自己加锁；RCU 只解决“写者与读者并发”。

v7.2.7 还提供 `list_bidir_prev_rcu()` 支持反向无锁遍历，但注释明确警告：它依赖 `prev` 不被破坏，必须配 `list_bidir_del_rcu()`，**绝不能配 `list_del_rcu()`**，否则 `prev` 的 poison 会让反向遍历直接段错误。

## Hardening: DEBUG_LIST and LIST_HARDENED

`CONFIG_DEBUG_LIST` 与 `CONFIG_LIST_HARDENED` 打开后，每个 add/del 前都会走校验函数。`list_debug.c` 的注释说明目的：这些失败意味着内存已被破坏（甚至可能是利用尝试）。`__list_add_valid_or_report()` 检查五件事：

```c
if (CHECK_DATA_CORRUPTION(prev == NULL, NULL,
		"list_add corruption. prev is NULL.\n") ||
    CHECK_DATA_CORRUPTION(next == NULL, NULL,
		"list_add corruption. next is NULL.\n") ||
    CHECK_DATA_CORRUPTION(next->prev != prev, next,
		"list_add corruption. next->prev should be prev ...") ||
    CHECK_DATA_CORRUPTION(prev->next != next, prev,
		"list_add corruption. prev->next should be next ...") ||
    CHECK_DATA_CORRUPTION(new == prev || new == next, NULL,
		"list_add double add: new=%px, prev=%px, next=%px.\n",
		new, prev, next))
	return false;
```

删除侧 `__list_del_entry_valid_or_report()` 同样检查 `entry->next/prev` 为 NULL、`next == LIST_POISON1`、`prev == LIST_POISON2`，以及 `prev->next != entry`、`next->prev != entry`。发现损坏时返回 false，`list_add()`/`list_del()` 直接跳过写操作，并触发 `CHECK_DATA_CORRUPTION` 的告警；这样错误链表不会被继续写坏，而是留下 splat 供排查。

只开 `CONFIG_LIST_HARDENED`（未开 DEBUG_LIST）时，内联快路径只做最少检查（`prev->next == entry && next->prev == entry`），复杂检查放到 slow path；如果 `next`/`prev` 本身就是 NULL 或 poison，后续解引用会自然缺页，反而省掉比较。

## Common Pitfalls and Useful Helpers

- **未初始化就插入**：宿主内存来自 `kmalloc` 时 `list_head` 成员是随机值，必须先 `INIT_LIST_HEAD()`。
- **在遍历中用非 safe 宏删除**：循环更新读 `pos->member.next`，而 `list_del()` 已把它写成 `LIST_POISON1`。
- **`list_del()` 后再次 `list_del()` 或 `list_empty()`**：前者会触发 `prev == LIST_POISON2` 的告警，后者语义不成立；需要判空或复用请用 `list_del_init()`。
- **同一节点同时挂两条链用错成员**：`children` 与 `sibling` 是两个独立 `list_head`，删除/遍历时传错成员名会破坏另一条链。
- **无锁写同一条链**：`WRITE_ONCE()` 与 `list_add_rcu()` 都不串行化写者；要么持外部锁，要么由设计保证只有一个写者。
- **头节点不是元素**：`list_for_each_entry()` 用 `list_entry_is_head()` 停，不要把头节点再 `container_of` 成业务对象。

`list.h` 还提供了大量配套操作：`list_move()`/`list_move_tail()` 把节点移到另一条链，`list_replace()` 原地替换，`list_swap()` 交换位置，`list_rotate_left()` 旋转，`list_splice()`/`list_splice_init()` 拼接两条链，`list_cut_position()` 拆分。这些函数都以 `__list_del_entry()`/`__list_add()` 为基础，并遵循同样的 poisoning 与初始化语义。

## Summary

| 操作 | 关键函数/宏 | 注意事项 |
| --- | --- | --- |
| 初始化 | `INIT_LIST_HEAD()` | 插入前必须调用；空表是自环 |
| 插入 | `list_add()` / `list_add_tail()` | 前者栈、后者队列；最后发布 `prev->next` |
| 删除 | `list_del()` / `list_del_init()` | 前者 poison 不可再用，后者重置可复用 |
| 遍历 | `list_for_each_entry()` | 删除当前元素必须换 `_safe` 版本 |
| 无锁读 | `*_rcu` + `list_del_rcu()` | 不 poison `next`，节点需 RCU 宽限期后释放 |
| 校验 | `CONFIG_DEBUG_LIST` / `LIST_HARDENED` | 坏链触发 splat 并跳过写操作 |

## Links

- [Linux struct](/docs/CS/OS/Linux/struct/README.md)
- [hlist](/docs/CS/OS/Linux/struct/hlist.md)
- [RCU](/docs/CS/OS/Linux/Lock/RCU.md)
- [Linux](/docs/CS/OS/Linux/Linux.md)