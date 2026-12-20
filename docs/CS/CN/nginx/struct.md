## Introduction

nginx 自带一整套容器，集中在 `src/core/`：`ngx_queue_t`、`ngx_array_t`、`ngx_list_t`、`ngx_rbtree_t`、`ngx_radix_tree_t`、`ngx_hash_t`。它们不是通用库，每一个都只为 nginx 自己的几种用法存在。

共同点有三个：**侵入式（节点嵌在宿主里）、零额外分配、绝大多数在配置期建好后运行期只读**。这三条决定了它们的 API 长什么样，也决定了哪些坑会踩。

## Intrusive by Design

所谓侵入式，是指容器**不拥有元素**，只把指针串起来；节点是宿主结构体的一个字段。

```c
#define ngx_queue_data(q, type, link)                                         \
    (type *) ((u_char *) q - offsetof(type, link))

#define ngx_rbtree_data(node, type, link)                                     \
    (type *) ((u_char *) (node) - offsetof(type, link))
```

拿到节点指针后，减去它在宿主里的偏移，就回到了宿主本身。`ngx_http_file_cache_node_t` 就是个典型：它同时带 `ngx_rbtree_node_t node`（索引树）和 `ngx_queue_t queue`（LRU 队列），**同一个结构体被两套容器同时串着**，靠不同的 `link` 名区分是哪一个。

<p style="text-align: center;">

![独立节点与侵入式节点](./img/struct-intrusive.svg)

</p>

<p style="text-align: center;">
图 1. 两种做法：独立节点要多一次分配和一次跳转；侵入式节点是宿主的一部分，靠 offsetof 反算。
</p>

代价也很明确：

- **一个宿主在同一容器里只能出现一次**——想同时挂两个队列，就得在结构体里放两个 `ngx_queue_t` 字段，用不同的 `link` 名。
- **元素地址不能变**。放进队列/红黑树之后，宿主不能 `realloc`；这也是共享内存里的树节点必须由 slab 固定分配的原因。
- 好处是零 malloc、零额外内存、遍历时不会追两次指针。对 nginx 这种"每个请求几十个结构体、每秒几万次"的形态，这是唯一合理的选择。

## queue: Doubly Linked List

结构体只有两个指针：

```c
struct ngx_queue_s {
    ngx_queue_t  *prev;
    ngx_queue_t  *next;
};

#define ngx_queue_init(q)                                                     \
    (q)->prev = q;                                                            \
    (q)->next = q

#define ngx_queue_insert_head(h, x)                                           \
    (x)->next = (h)->next;                                                    \
    (x)->next->prev = x;                                                      \
    (x)->prev = h;                                                            \
    (h)->next = x

#define ngx_queue_insert_after   ngx_queue_insert_head

#define ngx_queue_insert_tail(h, x)                                           \
    (x)->prev = (h)->prev;                                                    \
    (x)->prev->next = x;                                                      \
    (x)->next = h;                                                            \
    (h)->prev = x

#define ngx_queue_head(h)   (h)->next
#define ngx_queue_last(h)   (h)->prev
#define ngx_queue_sentinel(h) (h)
```

**这里的 `h` 是哨兵，不是第一个元素**。所以 `insert_head` 的真实语义是"插到哨兵之后"（也就是队首），`insert_tail` 是"插到尾部之前"；宏取名按的是"队列的头/尾"，不是"节点的前/后"。第一次用很容易在这里绕进去。

其他几个常用操作：

| 操作 | 语义 | 复杂度 |
| :-- | :-- | :-- |
| `ngx_queue_remove(x)` | 把 `x` 从链上摘下 | O(1) |
| `ngx_queue_split(h, q, n)` | 以 `q` 为界，把 `h` 的后半段拆成 `n` | O(1) |
| `ngx_queue_add(h, n)` | 把队列 `n` 整体接到 `h` 尾部 | O(1) |
| `ngx_queue_sort(q, cmp)` | 归并排序，`cmp` 是回调 | O(n log n)，无额外内存 |
| `ngx_queue_middle(q)` | 快慢指针找中点，供上面的归并使用 | O(n) |

`ngx_queue_remove` 在非 debug 构建里只改邻居的两个指针，**不清理 `x` 自己的 `prev`/`next`**——同一个节点连续 remove 两次会直接把链写坏。debug 构建会额外置 NULL，别依赖这个差异。

nginx 里到处是它：`ngx_posted_events` / `ngx_posted_accept_events`（延后处理的就绪事件）、缓存文件的 LRU 队列、upstream keepalive 的空闲连接池、`ngx_http_cmp_locations` 对 location 的排序、模块数组的遍历。

事件循环里那个用法值得单独说：就绪事件不立刻处理，而是挂到 `ngx_posted_events`，等本轮 `epoll_wait` 的事件全部搬完再统一执行——这样避免在遍历事件数组时释放连接。机制见 [event](/docs/CS/CN/nginx/event.md)。

## array and list: Config-Time Containers

**`ngx_array_t`** 是"配置期往里塞、运行期只读"的动态数组：

```c
typedef struct {
    void        *elts;
    ngx_uint_t   nelts;
    size_t       size;          /* 单个元素大小 */
    ngx_uint_t   nalloc;
    ngx_pool_t  *pool;
} ngx_array_t;
```

`ngx_array_push()` 的扩容有两条路径，都很讲究：

```c
void *
ngx_array_push(ngx_array_t *a)
{
    /* ... */

    if (a->nelts == a->nalloc) {

        /* the array is full */

        size = a->size * a->nalloc;

        p = a->pool;

        if ((u_char *) a->elts + size == p->d.last
            && p->d.last + a->size <= p->d.end)
        {
            /*
             * the array allocation is the last in the pool
             * and there is space for new allocation
             */

            p->d.last += a->size;
            a->nalloc++;

        } else {
            /* allocate a new array */

            new = ngx_palloc(p, 2 * size);
            /* ... */

            ngx_memcpy(new, a->elts, size);
            a->elts = new;
            a->nalloc *= 2;
        }
    }

    elt = (u_char *) a->elts + a->size * a->nelts;
    a->nelts++;

    return elt;
}
```

- **能就地长就地长**：数组正好是池里最后一块、且池里还有空间，就直接把 `p->d.last` 往后挪一个元素，一次分配都不用。
- **否则双倍扩容**：新开 `2 × size` 的块并拷贝。注意旧块**不会**被释放（池分配的语义），所以频繁翻倍的大数组会留下一串废弃物。
- **没有 `pop`、没有单个元素 `free`**，也不能在中间插入。

`ngx_array_destroy()` 只在数组恰是池里最后一块时才把 `p->d.last` 退回去；否则什么也不做。

**`ngx_list_t`** 是"只追加、按块分配"的链表，专为 HTTP 头这类"数量不定、顺序无关"的数据设计：

```c
struct ngx_list_part_s {
    void             *elts;
    ngx_uint_t        nelts;
    ngx_list_part_t  *next;
};

typedef struct {
    ngx_list_part_t  *last;
    ngx_list_part_t   part;       /* 内嵌第一块，省一次分配 */
    size_t            size;
    ngx_uint_t        nalloc;
    ngx_pool_t       *pool;
} ngx_list_t;
```

每块一次分配 `nalloc` 个元素，块满了再开一块挂到 `last->next`。遍历的写法是嵌套的两层：外层走 `part`，内层走 `part->elts`，并且**只有走到 `part->next == NULL` 时才能退出**——否则会漏掉后面几块。`ngx_http_headers_in_t`、`headers_out` 都是这种结构，`add_header` 顺序、重复头合并都建立在它之上。

## rbtree: Ordered, Duplicable

```c
struct ngx_rbtree_node_s {
    ngx_rbtree_key_t       key;       /* uintptr_t */
    ngx_rbtree_node_t     *left;
    ngx_rbtree_node_t     *right;
    ngx_rbtree_node_t     *parent;
    u_char                 color;
    u_char                 data;      /* 留给使用者的一个字节 */
};

typedef struct {
    ngx_rbtree_node_t     *root;
    ngx_rbtree_node_t     *sentinel;
    ngx_rbtree_insert_pt   insert;    /* 插入策略 */
} ngx_rbtree_t;
```

三件事是它和"教科书红黑树"不一样的地方。

**一是哨兵代替 NULL**。`sentinel` 是个真实的节点（黑色），所有叶子都指向它，于是插入/删除的代码里不需要判空：

```c
#define ngx_rbtree_init(tree, s, i)                                           \
    ngx_rbtree_sentinel_init(s);                                              \
    (tree)->root = s;                                                         \
    (tree)->sentinel = s;                                                     \
    (tree)->insert = i
```

**二是插入策略是函数指针**。同样的树，按 key 排序的规则可以换：

```c
void
ngx_rbtree_insert_value(ngx_rbtree_node_t *temp, ngx_rbtree_node_t *node,
    ngx_rbtree_node_t *sentinel)
{
    for ( ;; ) {
        p = (node->key < temp->key) ? &temp->left : &temp->right;
        /* ... */
    }
}
```

`ngx_rbtree_insert_timer_value()` 只改了一行，但改的是关键：

```c
        /*
         * Timer values
         * 1) are spread in small range, usually several minutes,
         * 2) and overflow each 49 days, if milliseconds are stored in 32 bits.
         * The comparison takes into account that overflow.
         */

        p = ((ngx_rbtree_key_int_t) (node->key - temp->key) < 0)
            ? &temp->left : &temp->right;
```

它用**有符号差值**比较，而不是直接比大小——因为毫秒时间戳每 49 天回绕一次，直接比会把"刚回绕的新定时器"排到所有旧节点前面，导致 `ngx_event_find_timer()` 选出错误的超时。这是定时器树专用的策略，别的树不能照抄。

**三是 key 允许重复**。缓存索引里 hash 冲突的多个条目共用一个 key，树里都留着，查找时再逐条比对 key 字符串。相比之下 `std::map` 的语义在这里不适用。

最常用的两个操作是 `ngx_rbtree_min(node, sentinel)`（一路向左，取最小——定时器就是靠它拿到最近的到期时间）和 `ngx_rbtree_next(tree, node)`（中序遍历的下一个），后者让"按顺序扫描整棵树"不需要递归。

使用场景：事件定时器（`ngx_event_timer_rbtree`）、`proxy_cache` 的索引、`limit_req` 的 key 表、resolver 的过期域名、`geo` 之外的区间匹配。

## radix tree: Longest Prefix Match

`geo`、`stream geo`、`map ... hostnames` 这类"给一个 IP 找最长网段"的需求，用的是压缩前缀树：

```c
#define NGX_RADIX_NO_VALUE   (uintptr_t) -1

struct ngx_radix_node_s {
    ngx_radix_node_t  *right;
    ngx_radix_node_t  *left;
    ngx_radix_node_t  *parent;
    uintptr_t          value;
};

typedef struct {
    ngx_radix_node_t  *root;
    ngx_pool_t        *pool;
    ngx_radix_node_t  *free;      /* 回收的节点链表 */
    char              *start;
    size_t             size;
} ngx_radix_tree_t;
```

插入按 bit 下沉，一位一层：

```c
ngx_radix32tree_insert(ngx_radix_tree_t *tree, uint32_t key, uint32_t mask,
    uintptr_t value)
{
    bit = 0x80000000;

    node = tree->root;
    next = tree->root;

    while (bit & mask) {
        if (key & bit) {
            next = node->right;
        } else {
            next = node->left;
        }

        if (next == NULL) {
            break;
        }

        bit >>= 1;
        node = next;
    }

    if (next) {
        if (node->value != NGX_RADIX_NO_VALUE) {
            return NGX_BUSY;          /* 同一前缀已经有人占了 */
        }

        node->value = value;
        return NGX_OK;
    }

    while (bit & mask) {
        next = ngx_radix_alloc(tree);
        /* ... 建节点、挂到 left/right ... */
    }

    node->value = value;
```

`mask` 必须是**连续前缀**（`0xFFFFFF00` 这种），因为它就是"要走多少位"的开关：`while (bit & mask)` 一路右移，掩码里没有的位根本不会被访问。这也意味着 `/24` 的节点在第 24 层就停住，更深的后缀不存在——天然聚合。

查找更有意思，它是**最长前缀匹配**的全部秘密：

```c
uintptr_t
ngx_radix32tree_find(ngx_radix_tree_t *tree, uint32_t key)
{
    bit = 0x80000000;
    value = NGX_RADIX_NO_VALUE;
    node = tree->root;

    while (node) {
        if (node->value != NGX_RADIX_NO_VALUE) {
            value = node->value;      /* 先记住，继续往下走 */
        }

        if (key & bit) {
            node = node->right;
        } else {
            node = node->left;
        }

        bit >>= 1;
    }

    return value;
}
```

一路上**每遇到有 value 的节点就更新一次**，走到头时手里拿的就是最深的那个——这就是"最长前缀优先"。`geo` 里"更具体的网段覆盖更宽的网段"直接由这个循环实现，不需要额外规则。

<p style="text-align: center;">

![radix tree 的位路径](./img/radix-bitpath.svg)

</p>

<p style="text-align: center;">
图 2. radix tree：一位一层的下沉，`find()` 记住路径上最深的 value，就是最长前缀匹配。
</p>

两个工程细节：

- **`preallocate` 是 TLB 优化**。`ngx_radix_tree_create(pool, -1)` 会按页大小预建前 6 位（amd64）或 7 位（i386）节点，源码注释写得很直白："第一次查找的几层落在一页里，提升 TLB 命中，超过一页再预分配就没意义了"。
- **删除不还给池**。`ngx_radix32tree_delete()` 把 value 置回 `NO_VALUE`，并把整条不再需要的边上的节点摘下来挂进 `free` 链表；下次 `ngx_radix_alloc()` 优先从 `free` 取。所以"删了大量网段之后内存没降"是正常的。

IPv6 走 `ngx_radix128tree_*`，按字节取高位，逻辑与 32 位版一致。

## hash: Build Once, Read Forever

`ngx_hash_t` 是**只读**的静态哈希：配置解析完时一次性建好，运行期无锁查找。`server_name`、`map`、`mime.types` 都靠它。

```c
typedef struct {
    void             *value;
    u_short           len;
    u_char            name[1];     /* 变长，实际跟着 len 字节 */
} ngx_hash_elt_t;

typedef struct {
    ngx_hash_elt_t  **buckets;
    ngx_uint_t        size;
} ngx_hash_t;
```

关键在于内存布局：**同一个 bucket 里的所有元素是一段连续内存**，每个元素长度不同（`sizeof(elt) + len`），下一个元素的位置靠指针对齐算出来：

```c
void *
ngx_hash_find(ngx_hash_t *hash, ngx_uint_t key, u_char *name, size_t len)
{
    ngx_hash_elt_t  *elt;

    elt = hash->buckets[key % hash->size];

    if (elt == NULL) {
        return NULL;
    }

    while (elt->value) {
        if (len != (size_t) elt->len) {
            goto next;
        }

        for (i = 0; i < len; i++) {
            if (name[i] != elt->name[i]) {
                goto next;
            }
        }

        return elt->value;

    next:

        elt = (ngx_hash_elt_t *) ngx_align_ptr(&elt->name[0] + elt->len,
                                               sizeof(void *));
        continue;
    }

    return NULL;
}
```

读这段代码能得出三个约束：

- **`value` 为 NULL 是链的终点**——所以这个表里不能存 NULL 值。
- **每个 bucket 末尾要留一个空元素**做哨兵，`ngx_hash_init()` 计算 `bucket_size` 时已经把这部分算进去了；`bucket_size` 配得太小会直接建表失败。
- **比较是逐字节的**，所以 key 的大小写必须在建表时统一。`server_name` 用 `ngx_hash_strlow()` 先把 key 小写化，查找时也走小写版本。

建表入口是 `ngx_hash_init(&hinit, names, nelts)`，`hinit` 里带 `max_size`（bucket 数上限）、`bucket_size`、`pool`、`temp_pool`、`key`（哈希函数，通常是 `ngx_hash_key_lc`）。建表会在 `max_size` 范围内尝试不同桶数，直到所有 key 都塞得下；`temp_pool` 里放临时数组，建完即可销毁。

通配符另有两套：`ngx_hash_wildcard_init()` 处理 `*.example.com` 这类，结果分 `wc_head` / `wc_tail` 两个方向，查找用 `ngx_hash_find_wc_head/tail()`；两者合并成 `ngx_hash_combined_t`，`server_name` 就是"精确 + 前缀通配 + 后缀通配"三路依次查。

运行期**不能插入、不能删除**。改一条 `map` 或一个 `server_name`，只能 reload 重建整张表——这也是为什么配置里放几万个 `server_name` 会让 reload 变慢，但请求路径上的匹配仍然是 O(1)。

## Choosing the Right Structure

| 需求 | 用它 | 原因 |
| :-- | :-- | :-- |
| 顺序遍历、O(1) 插入删除、LRU | `ngx_queue_t` | 两个指针，零额外内存 |
| 配置期收集不定数量的元素 | `ngx_array_t` / `ngx_list_t` | 池内分配，运行期只读；list 适合"块状追加" |
| 按 key 有序、取最小、区间扫描 | `ngx_rbtree_t` | O(log n)，支持同 key 多值，能放进共享内存 |
| IP / 网段最长前缀匹配 | `ngx_radix_tree_t` | 32（或 128）次比较，天然聚合 |
| 静态字符串精确匹配、量很大 | `ngx_hash_t` | 一次探测 + 少量比较，无锁 |
| 请求级小对象 | `ngx_pool_t` | 见 [Memory](/docs/CS/CN/nginx/memory.md) |
| 跨进程共享的计数 / 索引 | `ngx_slab_pool_t` + `ngx_shmtx_t` | 见 [slab](/docs/CS/CN/nginx/slab.md) |
| 数据缓冲与 I/O 链 | `ngx_buf_t` / `ngx_chain_t` | 见 [buffer](/docs/CS/CN/nginx/buffer.md) |

## Pitfalls

1. **`queue` 的 `h` 是哨兵**，`insert_head` 是"插到哨兵之后"。遍历要用 `for (q = ngx_queue_head(h); q != ngx_queue_sentinel(h); q = ngx_queue_next(q))`。
2. **`ngx_queue_remove()` 不清理节点自身指针**，重复 remove 会写坏链；需要"可重复删除"就自己判空。
3. **`ngx_array_push()` 之后旧指针可能失效**：扩容会换 `elts`。要么先 `push_n` 预留，要么只存下标。
4. **每棵红黑树要有自己的 sentinel**，且必须是黑色；共用 sentinel 会让两棵树的判断互相污染。
5. **定时器树用 `ngx_rbtree_insert_timer_value`**，不要用 `insert_value`——毫秒时间戳 49 天回绕，直接比大小会排错序。
6. **radix 的 `mask` 必须是连续前缀**；`0xF0F0F0F0` 这种非连续掩码不会报错，只会得到你不想要的结果。
7. **`ngx_hash_t` 建完即只读**，运行期插入是未定义行为；改配置只能 reload。
8. **共享内存里可以放指针**，前提是所有 worker 映射到同一虚拟地址（nginx 复用 `shm.addr` 来保证）；但绝不要放"进程内堆地址"。

## References

1. [nginx 源码：src/core/ngx_queue.c、ngx_array.c、ngx_list.c、ngx_rbtree.c、ngx_radix_tree.c、ngx_hash.c](https://nginx.org/download/nginx-1.31.11.tar.gz)
2. [NGINX Development Guide — 数据结构与内存管理](https://nginx.org/en/docs/dev/development_guide.html)
3. [Module ngx_http_geo_module — 网段与前缀匹配](https://nginx.org/en/docs/http/ngx_http_geo_module.html)
4. [Module ngx_http_map_module — 静态哈希表的使用者](https://nginx.org/en/docs/http/ngx_http_map_module.html)
5. [Module ngx_http_core_module — server_name 的匹配顺序](https://nginx.org/en/docs/http/server_names.html)
