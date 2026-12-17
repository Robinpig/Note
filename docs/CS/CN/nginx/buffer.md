## Introduction

`ngx_buf_t` 与 `ngx_chain_t` 是 nginx 所有 I/O 的货币单位：模块之间、filter 链上下游、输出到 socket 或文件，传递的从来不是"响应内容"，而是一条 buf 链。理解它要回答四个问题：**一个 buf 怎么同时描述内存和文件**（双指针 + 标志位）、**chain 节点怎么分配回收**（pool 空闲链复用）、**发送前怎么按需拷贝**（`ngx_output_chain` 的 free/busy 缓冲池）、**发到哪算发完**（`update_sent` 的指针推进）。

> 版本基线：nginx **1.31.6**，片段取自官方 tarball `src/core/ngx_buf.h`、`src/core/ngx_buf.c`、`src/core/ngx_output_chain.c`、`src/os/unix/ngx_linux_sendfile_chain.c`。

## Data Structure

```c
// src/core/ngx_buf.h
struct ngx_buf_s {
    u_char          *pos;
    u_char          *last;
    off_t            file_pos;
    off_t            file_last;

    u_char          *start;         /* start of buffer */
    u_char          *end;           /* end of buffer */
    ngx_buf_tag_t    tag;
    ngx_file_t      *file;
    ngx_buf_t       *shadow;


    /* the buf's content could be changed */
    unsigned         temporary:1;

    /*
     * the buf's content is in a memory cache or in a read only memory
     * and must not be changed
     */
    unsigned         memory:1;

    /* the buf's content is mmap()ed and must not be changed */
    unsigned         mmap:1;

    unsigned         recycled:1;
    unsigned         in_file:1;
    unsigned         flush:1;
    unsigned         sync:1;
    unsigned         last_buf:1;
    unsigned         last_in_chain:1;

    unsigned         last_shadow:1;
    unsigned         temp_file:1;

    /* STUB */ int   num;
};

struct ngx_chain_s {
    ngx_buf_t    *buf;
    ngx_chain_t  *next;
};
```

指针分两组，含义由标志位决定：

| 组 | 指针 | 生效条件 |
| :-- | :-- | :-- |
| 内存 | `pos` / `last` | `temporary`、`memory`、`mmap` 任一为 1 |
| 文件 | `file_pos` / `file_last` | `in_file` 为 1 |

**两组可以同时生效**：`in_file = 1` 且 `temporary = 1` 的 buf 表示"内存里有数据，同时也是文件 [file_pos, file_last) 的视图"——copy filter 拷贝文件时就是先内存可用、文件部分继续留给 sendfile。

长度的计算是第一个要背下来的宏：

```c
// src/core/ngx_buf.h
#define ngx_buf_in_memory(b)       ((b)->temporary || (b)->memory || (b)->mmap)
#define ngx_buf_in_memory_only(b)  (ngx_buf_in_memory(b) && !(b)->in_file)

#define ngx_buf_special(b)                                                   \
    (((b)->flush || (b)->last_buf || (b)->sync)                              \
     && !ngx_buf_in_memory(b) && !(b)->in_file)

#define ngx_buf_size(b)                                                      \
    (ngx_buf_in_memory(b) ? (off_t) ((b)->last - (b)->pos):                  \
                            ((b)->file_last - (b)->file_pos))
```

三个语义极易踩坑：

- `ngx_buf_size` **优先按内存算**，只有完全不在内存里才算文件部分。所以"内存视图 + 文件视图"同时存在时，size 只反映内存那部分。
- `special` buf 是"什么内容都没有、只携带信号"的 buf（`flush` / `last_buf` / `sync`），size 为 0 是正常的。`sync` buf 单独存在时是给下游 filter 的事件通知，发送层会跳过它。
- 标志位**不互斥**的边界情况靠上游模块约定，框架层只提供宏，不强制。

## Chain Reuse

chain 节点本身只有 `buf` + `next` 两个指针，分配走的是 **pool 级单链空闲表**——`ngx_free_chain` 头插归还，`ngx_alloc_chain_link` 先查表：

```c
// src/core/ngx_buf.h
#define ngx_free_chain(pool, cl)                                             \
    (cl)->next = (pool)->chain;                                              \
    (pool)->chain = (cl)

// src/core/ngx_buf.c
ngx_chain_t *
ngx_alloc_chain_link(ngx_pool_t *pool)
{
    ngx_chain_t  *cl;

    cl = pool->chain;

    if (cl) {
        pool->chain = cl->next;
        return cl;
    }

    cl = ngx_palloc(pool, sizeof(ngx_chain_t));
    if (cl == NULL) {
        return NULL;
    }

    return cl;
}
```

注意这个空闲表是 **per-pool** 的：请求级 chain 复用发生在 `r->pool`，请求结束整池销毁。与内存池"只分配不 free"的原则并不矛盾——空闲表复用的只是**节点**，节点指向的数据（`start`/`end` 之间的内存）另有一套复用机制（下文的 free/busy 链）。

批量创建缓冲用 `ngx_create_chain_of_bufs`：一次 `ngx_palloc` 拿到 `num × size` 的整块内存，再切成 num 个临时 buf 串成链（proxy buffering、copy filter 的 `output_buffers` 都用它）。每个临时 buf 的 `temporary = 1`、`tag` 留给调用方设置。

## Output Chain: Copy-or-As-Is

`ngx_output_chain()` 是"把输入链准备好发给下游 filter"的通用引擎，copy filter 与 stream 的输出都跑在这里。它的核心决策函数是 `as_is`——逐 buf 判断"能不能原样下发，还是必须拷贝"：

```c
// src/core/ngx_output_chain.c
static ngx_inline ngx_int_t
ngx_output_chain_as_is(ngx_output_chain_ctx_t *ctx, ngx_buf_t *buf)
{
    ngx_uint_t  sendfile;

    if (ngx_buf_special(buf)) {
        return 1;
    }

#if (NGX_THREADS)
    if (buf->in_file) {
        buf->file->thread_handler = ctx->thread_handler;
        buf->file->thread_ctx = ctx->filter_ctx;
    }
#endif

    sendfile = ctx->sendfile;
    ...
    /*
     * With DIRECTIO, disable sendfile() unless sendfile(SF_NOCACHE)
     * is available.
     */

    if (buf->in_file && buf->file->directio) {
        sendfile = 0;
    }

    if (!sendfile) {

        if (!ngx_buf_in_memory(buf)) {
            return 0;
        }

        buf->in_file = 0;
    }

    if (ctx->need_in_memory && !ngx_buf_in_memory(buf)) {
        return 0;
    }

    if (ctx->need_in_temp && (buf->memory || buf->mmap)) {
        return 0;
    }

    return 1;
}
```

四种"必须拷贝"的来源一目了然：内核/平台不支持 sendfile、`directio on`（sendfile 与 O_DIRECT 互斥）、下游 filter 需要内容在内存（`need_in_memory`，如 subrequest、ssi、gzip）、下游不能复用只读内存（`need_in_temp`）。

主循环把不可原样的 buf 拷进**固定数量的复用缓冲**（`ctx->bufs`，即 `output_buffers 2 32k;` 的默认值），策略是：优先从 `ctx->free` 取空闲缓冲；分配总数到 `bufs.num` 上限且还有待发送内容时**暂停**（`break` 出去先发一发）：

```c
// src/core/ngx_output_chain.c
    for ( ;; ) {
        ...
        while (ctx->in) {
            ...
            if (ngx_output_chain_as_is(ctx, ctx->in->buf)) {

                /* move the chain link to the output chain */

                cl = ctx->in;
                ctx->in = cl->next;

                *last_out = cl;
                last_out = &cl->next;
                cl->next = NULL;

                continue;
            }

            if (ctx->buf == NULL) {

                rc = ngx_output_chain_align_file_buf(ctx, bsize);

                if (rc == NGX_ERROR) {
                    return NGX_ERROR;
                }

                if (rc != NGX_OK) {

                    if (ctx->free) {

                        /* get the free buf */

                        cl = ctx->free;
                        ctx->buf = cl->buf;
                        ctx->free = cl->next;

                        ngx_free_chain(ctx->pool, cl);

                    } else if (out || ctx->allocated == ctx->bufs.num) {

                        break;

                    } else if (ngx_output_chain_get_buf(ctx, bsize) != NGX_OK) {
                        return NGX_ERROR;
                    }
                }
            }

            rc = ngx_output_chain_copy_buf(ctx);
            ...
        }
        ...
        last = ctx->output_filter(ctx->filter_ctx, out);

        if (last == NGX_ERROR || last == NGX_DONE) {
            return last;
        }

        ngx_chain_update_chains(ctx->pool, &ctx->free, &ctx->busy, &out,
                                ctx->tag);
        last_out = &out;
    }
```

`aio` 分支在最外层循环开头：文件读取是异步（aio / threads）时直接返回 `NGX_AGAIN`，整条输出在事件到来后重启。`ctx->aio` 状态是 copy filter 每次用 `r->aio` 刷新的。

拷贝动作 `ngx_output_chain_copy_buf()` 按"源在内存 / 源在文件"分流，文件分支再按能力落到 `ngx_file_aio_read`（原生 aio）、`ngx_thread_read`（aio threads）或同步 `ngx_read_file`：

```c
// src/core/ngx_output_chain.c
static ngx_int_t
ngx_output_chain_copy_buf(ngx_output_chain_ctx_t *ctx)
{
    ...
#if (NGX_THREADS)
        if (ctx->thread_handler) {
            src->file->thread_task = ctx->thread_task;
            src->file->thread_handler = ctx->thread_handler;
            src->file->thread_ctx = ctx->filter_ctx;

            n = ngx_thread_read(src->file, dst->pos, (size_t) size,
                                src->file_pos, ctx->pool);
            if (n == NGX_AGAIN) {
                ctx->thread_task = src->file->thread_task;
                return NGX_AGAIN;
            }

        } else
#endif
        {
            n = ngx_read_file(src->file, dst->pos, (size_t) size,
                              src->file_pos);
        }
    ...
    if (sendfile) {
        dst->in_file = 1;
        dst->file = src->file;
        dst->file_pos = src->file_pos;
        dst->file_last = src->file_pos + n;

    } else {
        dst->in_file = 0;
    }
    ...
}
```

注意拷贝完成后**目标 buf 仍标 `in_file`**（sendfile 可用时）：dst 的内存只是上游文件前 n 字节的副本，真正发送时还可以把文件部分继续交给 sendfile，避免把整个大文件都拷进内存。

## free / busy: Buffer Reuse

输出完成后 buf 归宿由 `ngx_chain_update_chains()` 决定：没发完的挂 **busy**（还占着内核 socket 缓冲或等待下次写事件），发完的重置指针进 **free**（留给下一轮拷贝复用）：

```c
// src/core/ngx_buf.c
void
ngx_chain_update_chains(ngx_pool_t *p, ngx_chain_t **free, ngx_chain_t **busy,
    ngx_chain_t **out, ngx_buf_tag_t tag)
{
    ngx_chain_t  *cl;

    if (*out) {
        if (*busy == NULL) {
            *busy = *out;

        } else {
            for (cl = *busy; cl->next; cl = cl->next) { /* void */ }

            cl->next = *out;
        }

        *out = NULL;
    }

    while (*busy) {
        cl = *busy;

        if (cl->buf->tag != tag) {
            *busy = cl->next;
            ngx_free_chain(p, cl);
            continue;
        }

        if (ngx_buf_size(cl->buf) != 0) {
            break;
        }

        cl->buf->pos = cl->buf->start;
        cl->buf->last = cl->buf->start;

        *busy = cl->next;
        cl->next = *free;
        *free = cl;
    }
}
```

两个细节决定了行为差异：

- **tag 校验**：不属于当前模块的 buf（别的 filter 或别的配置块的临时 buf）不进 free，只释放 chain 节点——防止"借来的缓冲被复用后改写别人还在读的数据"。这也是 `ctx->tag = (ngx_buf_tag_t) &ngx_http_copy_filter_module;` 这类写法的存在理由。
- free 链里的 buf 只重置 `pos/last`，**内存块（start/end）不动**——这就是为什么长期运行的 worker 上拷贝缓冲总量恒等于 `bufs.num × bufs.size`，不会随请求膨胀。

需要新缓冲时 `ngx_output_chain_get_buf()` 还有个优化：链中最后一个 buf 很小（小于 `bufs.size` 的 1/1.25 倍）时按实际大小分配，避免"32KB 缓冲只装 100 字节尾巴"的浪费；`directio` 场景则用 `ngx_pmemalign` 按扇区对齐分配。

## Send Path

真正写到 socket 的是平台 send_chain（Linux 是 `ngx_linux_sendfile_chain`），链上游是 `ngx_chain_writer`——它把输入链**累积**到 `ctx->out`（没发完的下轮接着发），然后一次性调 `c->send_chain`：

```c
// src/core/ngx_output_chain.c
ngx_int_t
ngx_chain_writer(void *data, ngx_chain_t *in)
{
    ...
    chain = c->send_chain(c, ctx->out, ctx->limit);

    if (chain == NGX_CHAIN_ERROR) {
        return NGX_ERROR;
    }

    if (chain && c->write->ready) {
        ngx_post_event(c->write, &ngx_posted_next_events);
    }

    for (cl = ctx->out; cl && cl != chain; /* void */) {
        ln = cl;
        cl = cl->next;
        ngx_free_chain(ctx->pool, ln);
    }

    ctx->out = chain;

    if (ctx->out == NULL) {
        ctx->last = &ctx->out;

        if (!c->buffered) {
            return NGX_OK;
        }
    }

    return NGX_AGAIN;
}
```

`send_chain` 返回**剩余未发送链**，三个约定：返回 `NULL` 表示全部发完；返回非空且 `wev->ready` 仍为 1 说明"本次没写完但内核缓冲又可写"——把它 post 到下一轮事件（`ngx_posted_next_events`）避免空转 epoll；`ctx->out` 保存剩余链，`NGX_AGAIN` 告诉调用方"还有数据在飞，`c->buffered` 不清零"。

Linux 发送端把"header 与文件 buf 合并发"做成了显式协议：内存部分先拼 iovec（相邻 buf 合并），遇到文件 buf 时开 `TCP_CORK` 让头部与文件首块一起发出：

```c
// src/os/unix/ngx_linux_sendfile_chain.c
ngx_chain_t *
ngx_linux_sendfile_chain(ngx_connection_t *c, ngx_chain_t *in, off_t limit)
{
    ...
    for ( ;; ) {
        prev_send = send;

        /* create the iovec and coalesce the neighbouring bufs */

        cl = ngx_output_chain_to_iovec(&header, in, limit - send, c->log);
        ...
        /* set TCP_CORK if there is a header before a file */

        if (c->tcp_nopush == NGX_TCP_NOPUSH_UNSET
            && header.count != 0
            && cl
            && cl->buf->in_file)
        {
            /* the TCP_CORK and TCP_NODELAY are mutually exclusive */
            ...
        }

        /* get the file buf */

        if (header.count == 0 && cl && cl->buf->in_file && send < limit) {
            file = cl->buf;

            /* coalesce the neighbouring file bufs */

            file_size = (size_t) ngx_chain_coalesce_file(&cl, limit - send);
            ...
            n = ngx_linux_sendfile(c, file, file_size);
            ...
        } else {
            n = ngx_writev(c, &header);
            ...
        }

        c->sent += sent;

        in = ngx_chain_update_sent(in, sent);
        ...
    }
}
```

`ngx_chain_coalesce_file()` 把**同一文件、file_pos 连续**的相邻 buf 合并成一次 sendfile 调用，并在 limit 截断时按页对齐（`sendfile_max_chunk` 与页边界配合）；推进指针是 `ngx_chain_update_sent()`——按已发送字节数顺序推进每个 buf 的 `pos` / `file_pos`，全发完的 buf 被跳过：

```c
// src/core/ngx_buf.c
ngx_chain_t *
ngx_chain_update_sent(ngx_chain_t *in, off_t sent)
{
    off_t  size;

    for ( /* void */ ; in; in = in->next) {

        if (ngx_buf_special(in->buf)) {
            continue;
        }

        if (sent == 0) {
            break;
        }

        size = ngx_buf_size(in->buf);

        if (sent >= size) {
            sent -= size;

            if (ngx_buf_in_memory(in->buf)) {
                in->buf->pos = in->buf->last;
            }

            if (in->buf->in_file) {
                in->buf->file_pos = in->buf->file_last;
            }

            continue;
        }

        if (ngx_buf_in_memory(in->buf)) {
            in->buf->pos += (size_t) sent;
        }

        if (in->buf->in_file) {
            in->buf->file_pos += sent;
        }

        break;
    }

    return in;
}
```

## Closed Loop

以静态文件响应为例串起全链路：

1. static handler 构造 header buf（内存）+ file buf（`in_file`），挂成 chain 进入 body filter 链；
2. copy filter（引擎 `ngx_output_chain`）对 file buf 走 `as_is`：sendfile 可用且无 `need_in_memory` → 原样直通；否则拷进 `output_buffers`（free 复用 / 超过 `bufs.num` 先发再拷）；
3. 过滤链逐级加工后到达 `ngx_chain_writer` → `ngx_linux_sendfile_chain`：内存 iovec 先 `writev`（必要时 TCP_CORK），文件部分 `ngx_chain_coalesce_file` 合并后 `sendfile`；
4. EAGAIN 时 `wev->ready = 0`，剩余链返回，`c->buffered` 保持非零；写事件再次就绪后整个流程从 `ngx_chain_writer` 重入，指针由 `update_sent` 接续；
5. 全部发完后 `update_chains` 把发完的 buf 重置指针送进 free，等下一个请求复用——零 malloc、零 memcpy（直通路径上）。

## Pitfalls

- **`output_buffers` 不是越大越好**：它是 copy 路径的内存上限（`bufs.num × bufs.size` per 请求），sendfile 直通路径根本用不到它；只有 `directio` / `need_in_memory` 场景才分配。
- **zero size buf 断言**：`zero size buf in output t:%d r:%d f:%d ...` 出现说明上游模块产出了既无内存也无文件的空 buf 且不带 special 标志——第三方 filter 的典型 bug，框架只打 ALERT + `ngx_debug_point()`。
- **tag 不匹配的 buf 永远不进 free**：filter 自己 `ngx_palloc` 的缓冲若不设置 tag，`update_chains` 只会释放 chain 节点不释放 buf 复用权——长连接高 QPS 下表现为 `r->pool` 内存持续增长。
- `sync` buf 会穿透整个 filter 链（用于 flush 通知），下游模块如果把它当内容 buf 处理（取 `pos/last`）就是越界读——判断入口永远是 `ngx_buf_special()`。
- 相邻 file buf 合并的条件是**同一 fd 且 file_pos 严格连续**（`fprev == cl->buf->file_pos`），中间夹一个内存 buf 就断开，合并失败不会错，但 sendfile 调用次数会翻倍。

## Links

- [threadpool（aio threads）](/docs/CS/CN/nginx/threadpool.md)
- [HTTP](/docs/CS/CN/nginx/HTTP.md)
- [Memory](/docs/CS/CN/nginx/memory.md)
- [nginx](/docs/CS/CN/nginx/nginx.md)

## References

- [ngx_buf.c (1.31.6)](https://github.com/nginx/nginx/blob/branches/stable-1.28/src/core/ngx_buf.c)
- [ngx_output_chain.c (1.31.6)](https://github.com/nginx/nginx/blob/branches/stable-1.28/src/core/ngx_output_chain.c)
- [Inside NGINX: How We Designed for Performance & Scale](https://www.nginx.com/blog/inside-nginx-how-we-designed-for-performance-scale/)
