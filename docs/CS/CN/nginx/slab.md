## Introduction

多 worker 之间共享状态的唯一合法通道是**共享内存**（cache 索引、limit_req/conn 计数、upstream 状态、SSL session cache），共享内存里的分配走 **slab 分配器**，互斥走 **`ngx_shmtx_t`**。三者构成一组咬合的机制：zone（共享内存块）+ slab pool（分区分配）+ shmtx（自旋 + 信号量互斥）。

> 版本基线：nginx **1.31.6**，片段取自官方 tarball `src/core/ngx_slab.h`、`src/core/ngx_slab.c`、`src/core/ngx_shmtx.c`、`src/core/ngx_cycle.c`。关于锁实现的一般性结论（不用 futex）与本文一致。

## Layout

slab pool 的头部结构自身就住在共享内存的最前面（zone 创建时 `ngx_init_zone_pool` 把 `min_shift` 固定为 3）：

```c
// src/core/ngx_slab.h
typedef struct ngx_slab_page_s  ngx_slab_page_t;

struct ngx_slab_page_s {
    uintptr_t         slab;
    ngx_slab_page_t  *next;
    uintptr_t         prev;
};

typedef struct {
    ngx_shmtx_sh_t    lock;

    size_t            min_size;
    size_t            min_shift;

    ngx_slab_page_t  *pages;
    ngx_slab_page_t  *last;
    ngx_slab_page_t   free;

    ngx_slab_stat_t  *stats;
    ngx_uint_t        pfree;

    u_char           *start;
    u_char           *end;

    ngx_shmtx_t       mutex;
    ...
} ngx_slab_pool_t;
```

内存布局在 `ngx_slab_init()` 里一次排定：**slots（小 chunk 空闲页链表头）→ stats → pages（页描述符数组）→ 数据区（按页对齐）**。slots 的个数是 `pagesize_shift - min_shift`（4KB 页下 9 个槽，覆盖 8B~2KB 的 2 的幂档位）：

```c
// src/core/ngx_cycle.c
    sp->end = zn->shm.addr + zn->shm.size;
    sp->min_shift = 3;
    sp->addr = zn->shm.addr;
    ...
    if (ngx_shmtx_create(&sp->mutex, &sp->lock, file) != NGX_OK) {
        return NGX_ERROR;
    }

    ngx_slab_init(sp);
```

```c
// src/core/ngx_slab.c
void
ngx_slab_init(ngx_slab_pool_t *pool)
{
    ...
    pool->min_size = (size_t) 1 << pool->min_shift;

    slots = ngx_slab_slots(pool);
    ...
    n = ngx_pagesize_shift - pool->min_shift;

    for (i = 0; i < n; i++) {
        /* only "next" is used in list head */
        slots[i].slab = 0;
        slots[i].next = &slots[i];
        slots[i].prev = 0;
    }

    p += n * sizeof(ngx_slab_page_t);

    pool->stats = (ngx_slab_stat_t *) p;
    ngx_memzero(pool->stats, n * sizeof(ngx_slab_stat_t));

    p += n * sizeof(ngx_slab_stat_t);

    size -= n * (sizeof(ngx_slab_page_t) + sizeof(ngx_slab_stat_t));

    pages = (ngx_uint_t) (size / (ngx_pagesize + sizeof(ngx_slab_page_t)));

    pool->pages = (ngx_slab_page_t *) p;
    ngx_memzero(pool->pages, pages * sizeof(ngx_slab_page_t));

    page = pool->pages;

    /* only "next" is used in list head */
    pool->free.slab = 0;
    pool->free.next = page;
    pool->free.prev = 0;

    page->slab = pages;
    page->next = &pool->free;
    page->prev = (uintptr_t) &pool->free;

    pool->start = ngx_align_ptr(p + pages * sizeof(ngx_slab_page_t),
                                ngx_pagesize);
    ...
}
```

页描述符数组与数据区一一对应：第 n 个 `ngx_slab_page_t` 描述数据区里第 n 页。描述符本身是**元数据共存区**——`slab`/`next`/`prev` 三个字段在不同页状态下装的是完全不同的东西（见下文编码）。

## Page Descriptor Encoding

所有状态编码都压在这 3 个字段里，这是读 slab 代码必须先背下来的一张表：

| 页状态 | slab | next | prev 低 2 位 |
| :-- | :-- | :-- | :-- |
| 空闲页（在 free 链） | 页数 | free 链下一个 | 链前驱指针 |
| 整页/多页占用（PAGE） | 页数 \| PAGE_START | NULL | `NGX_SLAB_PAGE` |
| 大 chunk 页（BIG） | shift + 高位占用位图 | slot 链 | `NGX_SLAB_BIG` |
| exact chunk 页（EXACT） | 64 位占用位图 | slot 链 | `NGX_SLAB_EXACT` |
| 小 chunk 页（SMALL） | shift | slot 链 | `NGX_SLAB_SMALL` |

```c
// src/core/ngx_slab.c
#define NGX_SLAB_PAGE_MASK   3
#define NGX_SLAB_PAGE        0
#define NGX_SLAB_BIG         1
#define NGX_SLAB_EXACT       2
#define NGX_SLAB_SMALL       3
...
#define ngx_slab_page_type(page)   ((page)->prev & NGX_SLAB_PAGE_MASK)

#define ngx_slab_page_prev(page)                                              \
    (ngx_slab_page_t *) ((page)->prev & ~NGX_SLAB_PAGE_MASK)

#define ngx_slab_page_addr(pool, page)                                        \
    ((((page) - (pool)->pages) << ngx_pagesize_shift)                         \
     + (uintptr_t) (pool)->start)
```

`prev` 同时承担"链表前驱指针"与"页类型编码"——低 2 位是类型，高位是指针。这是侵入式链表里少见的复用设计，读代码时凡是 `page->prev` 都要先过一遍 `ngx_slab_page_prev()` 剥掉类型位。

## Alloc: Three Chunk Shapes

入口的加锁版本只是 `_locked` 版本包一层 shmtx（持有锁的调用方走 `_locked` 避免双重加锁）：

```c
// src/core/ngx_slab.c
void *
ngx_slab_alloc(ngx_slab_pool_t *pool, size_t size)
{
    void  *p;

    ngx_shmtx_lock(&pool->mutex);

    p = ngx_slab_alloc_locked(pool, size);

    ngx_shmtx_unlock(&pool->mutex);

    return p;
}
```

`alloc_locked` 的分档逻辑：

- `size > pagesize/2`：整页分配（走 `ngx_slab_alloc_pages`），不做切分；
- 否则按对数归入 slot（`shift = ⌈log2(size)⌉`，`slot = shift - min_shift`）。

slot 命中空闲页后，按 shift 与 `ngx_slab_exact_shift` 的关系走三种位图形态。**exact**（chunk 恰好 64 字节 = 8 × 8）最优雅——`slab` 字段本身就是 64 位占用位图，一个页刚好 64 个 chunk：

```c
// src/core/ngx_slab.c
        } else if (shift == ngx_slab_exact_shift) {

            for (m = 1, i = 0; m; m <<= 1, i++) {
                if (page->slab & m) {
                    continue;
                }

                page->slab |= m;

                if (page->slab == NGX_SLAB_BUSY) {
                    prev = ngx_slab_page_prev(page);
                    prev->next = page->next;
                    page->next->prev = page->prev;

                    page->next = NULL;
                    page->prev = NGX_SLAB_EXACT;
                }

                p = ngx_slab_page_addr(pool, page) + (i << shift);

                pool->stats[slot].used++;

                goto done;
            }
```

位图满时把页从 slot 链摘下（`next = NULL`，prev 只剩类型位）——下次 `slots[slot].next` 就不会再扫到它。**SMALL**（chunk 小于 64B）时一页装得下远超 64 个 chunk，`slab` 装不下位图，位图改放**数据区页首**（页首几个 chunk 永久让给位图）；**BIG**（chunk 大于 64B）时一页 chunk 数少于 64，位图压缩进 `slab` 的高 32 位。

slot 链上没有可分配页时，从 free 链取一页并按形态初始化：

```c
// src/core/ngx_slab.c
    page = ngx_slab_alloc_pages(pool, 1);

    if (page) {
        if (shift < ngx_slab_exact_shift) {
            bitmap = (uintptr_t *) ngx_slab_page_addr(pool, page);

            n = (ngx_pagesize >> shift) / ((1 << shift) * 8);

            if (n == 0) {
                n = 1;
            }

            /* "n" elements for bitmap, plus one requested */

            for (i = 0; i < (n + 1) / (8 * sizeof(uintptr_t)); i++) {
                bitmap[i] = NGX_SLAB_BUSY;
            }
            ...
            page->slab = shift;
            page->next = &slots[slot];
            page->prev = (uintptr_t) &slots[slot] | NGX_SLAB_SMALL;

            slots[slot].next = page;
            ...
```

## Alloc Pages: First-fit with Split

页级分配是最简单的 first-fit：遍历 free 链找 `slab >= pages` 的页，多余部分**原地拆分**成新空闲页挂回链表：

```c
// src/core/ngx_slab.c
static ngx_slab_page_t *
ngx_slab_alloc_pages(ngx_slab_pool_t *pool, ngx_uint_t pages)
{
    ...
    for (page = pool->free.next; page != &pool->free; page = page->next) {

        if (page->slab >= pages) {

            if (page->slab > pages) {
                page[page->slab - 1].prev = (uintptr_t) &page[pages];

                page[pages].slab = page->slab - pages;
                page[pages].next = page->next;
                page[pages].prev = page->prev;

                p = (ngx_slab_page_t *) page->prev;
                p->next = &page[pages];
                page->next->prev = (uintptr_t) &page[pages];

            } else {
                p = (ngx_slab_page_t *) page->prev;
                p->next = page->next;
                page->next->prev = page->prev;
            }

            page->slab = pages | NGX_SLAB_PAGE_START;
            page->next = NULL;
            page->prev = NGX_SLAB_PAGE;

            pool->pfree -= pages;
            ...
```

细节：拆分出来的新页描述符 `page[pages]` 直接在描述符数组里"就地"生成；占用页标记 `NGX_SLAB_PAGE_START`（最高位）+ 页数，其后跟着的每一页描述符标 `NGX_SLAB_PAGE_BUSY`——多页分配只有**首页**在 free 链视角下可识别，中间页持有 BUSY 防"从中间 free"。

## Free: Bitmap and Merge

`ngx_slab_free_locked()` 先由地址反查页描述符（`n = (p - start) >> pagesize_shift`），再按页类型走四个分支。SMALL 分支的典型路径：清位图位 → 若页从满变非满则**重新挂回 slot 链** → 若整页位图清空则把页归还 free：

```c
// src/core/ngx_slab.c
    case NGX_SLAB_SMALL:

        shift = slab & NGX_SLAB_SHIFT_MASK;
        size = (size_t) 1 << shift;

        if ((uintptr_t) p & (size - 1)) {
            goto wrong_chunk;
        }

        n = ((uintptr_t) p & (ngx_pagesize - 1)) >> shift;
        m = (uintptr_t) 1 << (n % (8 * sizeof(uintptr_t)));
        n /= 8 * sizeof(uintptr_t);
        bitmap = (uintptr_t *)
                             ((uintptr_t) p & ~((uintptr_t) ngx_pagesize - 1));

        if (bitmap[n] & m) {
            slot = shift - pool->min_shift;

            if (page->next == NULL) {
                slots = ngx_slab_slots(pool);

                page->next = slots[slot].next;
                slots[slot].next = page;

                page->prev = (uintptr_t) &slots[slot] | NGX_SLAB_SMALL;
                page->next->prev = (uintptr_t) page | NGX_SLAB_SMALL;
            }

            bitmap[n] &= ~m;
            ...
            ngx_slab_free_pages(pool, page, 1);
            ...
        }

        goto chunk_already_free;
```

整页归还后 `ngx_slab_free_pages()` 做**相邻合并**——先看后邻（`join = page + page->slab`）是否是空闲整页，再看前邻，能合则合并链表节点：

```c
// src/core/ngx_slab.c
static void
ngx_slab_free_pages(ngx_slab_pool_t *pool, ngx_slab_page_t *page,
    ngx_uint_t pages)
{
    ...
    join = page + page->slab;

    if (join < pool->last) {

        if (ngx_slab_page_type(join) == NGX_SLAB_PAGE) {

            if (join->next != NULL) {
                pages += join->slab;
                page->slab += join->slab;

                prev = ngx_slab_page_prev(join);
                prev->next = join->next;
                join->next->prev = join->prev;
                ...
            }
        }
    }

    if (page > pool->pages) {
        join = page - 1;

        if (ngx_slab_page_type(join) == NGX_SLAB_PAGE) {

            if (join->slab == NGX_SLAB_PAGE_FREE) {
                join = ngx_slab_page_prev(join);
            }
            ...
        }
    }
    ...
    page->prev = (uintptr_t) &pool->free;
    page->next = pool->free.next;

    page->next->prev = (uintptr_t) page;

    pool->free.next = page;
}
```

归并用**头插**进 free 链，配合 alloc 的 first-fit，意味着刚归还的页最先被复用（对 cache 友好），也意味着 free 链不保证按地址有序——合并是唯一的碎片整理手段。

## shmtx: Spin then Semaphore

slab 的每一次 alloc/free 都过 `pool->mutex`。锁的值域设计决定了它的自修复能力：**lock 变量存的是持锁者的 pid**：

```c
// src/core/ngx_shmtx.c
ngx_uint_t
ngx_shmtx_trylock(ngx_shmtx_t *mtx)
{
    return (*mtx->lock == 0 && ngx_atomic_cmp_set(mtx->lock, 0, ngx_pid));
}
```

抢锁 = CAS 0 → pid；因此 master 在发现 worker 崩溃后可以用已知 pid 强制解锁：

```c
// src/core/ngx_shmtx.c
ngx_uint_t
ngx_shmtx_force_unlock(ngx_shmtx_t *mtx, ngx_pid_t pid)
{
    ...
    if (ngx_atomic_cmp_set(mtx->lock, pid, 0)) {
        ngx_shmtx_wakeup(mtx);
        return 1;
    }

    return 0;
}
```

完整 `lock` 是"指数退避自旋 + 信号量睡眠"的两级结构：自旋 2048 次（每次翻倍插入 `ngx_cpu_pause()`）仍抢不到，且平台支持 POSIX 信号量（`sem_init(&mtx->sem, 1, 0)`，`pshared=1` 进程间共享），就登记等待数并 `sem_wait` 睡眠：

```c
// src/core/ngx_shmtx.c
void
ngx_shmtx_lock(ngx_shmtx_t *mtx)
{
    ...
    for ( ;; ) {

        if (*mtx->lock == 0 && ngx_atomic_cmp_set(mtx->lock, 0, ngx_pid)) {
            return;
        }

        if (ngx_ncpu > 1) {

            for (n = 1; n < mtx->spin; n <<= 1) {

                for (i = 0; i < n; i++) {
                    ngx_cpu_pause();
                }

                if (*mtx->lock == 0
                    && ngx_atomic_cmp_set(mtx->lock, 0, ngx_pid))
                {
                    return;
                }
            }
        }

#if (NGX_HAVE_POSIX_SEM)

        if (mtx->semaphore) {
            (void) ngx_atomic_fetch_add(mtx->wait, 1);

            if (*mtx->lock == 0 && ngx_atomic_cmp_set(mtx->lock, 0, ngx_pid)) {
                (void) ngx_atomic_fetch_add(mtx->wait, -1);
                return;
            }

            ngx_log_debug1(NGX_LOG_DEBUG_CORE, ngx_cycle->log, 0,
                           "shmtx wait %uA", *mtx->wait);

            while (sem_wait(&mtx->sem) == -1) {
                ...
            }

            ngx_log_debug0(NGX_LOG_DEBUG_CORE, ngx_cycle->log, 0,
                           "shmtx awoke");

            continue;
        }

#endif

        ngx_sched_yield();
    }
}
```

解锁侧只唤醒**一个**等待者，且唤醒数由 `wait` 计数严格约束（防止多余的 `sem_post` 积累出惊群效应）：

```c
// src/core/ngx_shmtx.c
static void
ngx_shmtx_wakeup(ngx_shmtx_t *mtx)
{
#if (NGX_HAVE_POSIX_SEM)
    ngx_atomic_uint_t  wait;

    if (!mtx->semaphore) {
        return;
    }

    for ( ;; ) {

        wait = *mtx->wait;

        if ((ngx_atomic_int_t) wait <= 0) {
            return;
        }

        if (ngx_atomic_cmp_set(mtx->wait, wait, wait - 1)) {
            break;
        }
    }
    ...
    if (sem_post(&mtx->sem) == -1) {
        ...
    }

#endif
}
```

注意 `sem_init` 失败时 `semaphore = 0`，锁自动退化为"纯自旋 + sched_yield"——功能不缺失，只是 CPU 消耗变高。这就是 `ngx_shmtx` **不用 futex** 的实现路径：一版原子 CAS + 自旋，可选 POSIX 信号量降级，Linux 上没有走任何 futex 系统调用。

## Usage Map

谁在用这套设施（都在各自专题页展开）：

| 场景 | zone 类型 | 挂在 slab 里的东西 |
| :-- | :-- | :-- |
| proxy cache 索引 | `keys_zone` | cache node 红黑树 + LRU 队列 |
| limit_req / limit_conn | `limit_req_zone` / `limit_conn_zone` | 按计费 key 的红黑树节点 |
| upstream 状态 | `zone` | peers 数组、conns、fail 计时 |
| SSL session 复用 | `ssl_session_cache shared:` | session 哈希桶 |
| stream / 其它第三方模块 | `ngx_shared_memory_add` | 各自数据 |

所有这些访问模式一致：**短临界区**（算一个 hash、改一个节点）+ **锁内绝不做系统调用**。slab 分配本身就在锁内，所以 zone 里的对象分配必须轻——大块数据（响应体）从不进 slab，slab 只放索引和计数。

## Closed Loop

以 `limit_req` 的一次限流判定为例：

1. `http` 块里 `limit_req_zone $binary_remote_addr zone=req:10m rate=10r/s;` 在共享内存里划出 10MB zone，`ngx_init_zone_pool` 设 `min_shift = 3` 后 `ngx_slab_init` 排好 slots/stats/pages/free 布局；
2. 请求进入 PREACCESS，`ngx_http_limit_req_module` 用 `ngx_shmtx_lock(&ctx->shpool->mutex)` 拿锁（先自旋 2048，竞争激烈才睡信号量）；
3. 锁内红黑树查找 key（查找本身在 slab 分配的节点上），miss 时 `ngx_slab_alloc_locked(pool, node_size)`：size ≤ 2KB → 归 slot → slot 链取页 → 位图占位 → 返回 chunk；slot 无页 → `alloc_pages(1)` 从 free 摘页初始化位图；
4. 判定 `excess`、更新节点、锁外记账；满了则 `ngx_slab_free_locked` + LRU 摘除；
5. `ngx_shmtx_unlock`：CAS pid → 0，`wakeup` 按 `wait` 计数 `sem_post` 唤醒一个睡眠的 worker。

## Pitfalls

- **`ngx_slab_alloc() failed: no memory`**：free 链上找不到足够页。cache 场景是 `keys_zone` 太小（1MB ≈ 8000 个 key），limit 场景是 key 基数（如未用 `$binary_remote_addr` 导致按字符串分配）远超估算。
- **slab 是按 2 的幂分档的**：请求 9 字节会拿 16 字节 chunk，`used` 统计的是档位而非实际请求大小——用 `stats` 数组判断 zone 偏斜时注意这一点。
- **碎片**：slab 有相邻页合并，但**slot 页内的 chunk 没有紧凑机制**——长期运行 + 大小混布的 zone 会驻留大量半满页，表现为 free 页充足但 `no memory` 仍偶发。
- **锁内别做慢事**：所有官方模块都遵循"锁内只有内存操作"。第三方代码在持锁时读文件、发 syslog，等于把所有 worker 的 slab 操作串行到最慢的那一个。
- `ngx_slab_free` 的 `wrong_chunk` / `chunk_already_free` / `outside of pool` ALERT 都是**双重 free 或野指针**的信号，出现即说明有模块在 slab 上违反了单所有权约定。

## Links

- [Memory](/docs/CS/CN/nginx/memory.md)
- [Cache](/docs/CS/CN/nginx/cache.md)
- [Upstream](/docs/CS/CN/nginx/upstream.md)
- [nginx](/docs/CS/CN/nginx/nginx.md)

## References

- [ngx_slab.c (1.31.6)](https://github.com/nginx/nginx/blob/branches/stable-1.28/src/core/ngx_slab.c)
- [ngx_shmtx.c (1.31.6)](https://github.com/nginx/nginx/blob/branches/stable-1.28/src/core/ngx_shmtx.c)
- [nginx shmtx 不用 futex（本库 nginx.md 实测笔记）](/docs/CS/CN/nginx/nginx.md?id=common-pitfalls)
