## Introduction

nginx 的 worker 是单线程事件循环，任何一个阻塞系统调用都会卡住这个 worker 上的所有连接。绝大多数阻塞可以靠非阻塞 I/O 解决，只有一类操作躲不掉：**磁盘 I/O**（读文件缓存 miss、大文件 `sendfile` 期间磁盘慢）。`aio threads`（1.7.11 起，Linux 上可用）把这些阻塞调用扔进线程池，worker 主循环继续处理其它连接，线程完成后经 eventfd 把结果"注入"回事件循环。

本文拆解这条链路：任务怎么排队（`ngx_thread_task_post`）→ 线程怎么消费（`ngx_thread_pool_cycle`）→ 结果怎么回到事件循环（done 队列 + `ngx_notify`）→ HTTP 侧怎么用（copy filter 的 `thread_handler` 协议）。

> 版本基线：nginx **1.31.6**，片段取自官方 tarball `src/core/ngx_thread_pool.c`、`src/os/unix/`、`src/http/ngx_http_copy_filter_module.c`。`thread_pool` 指令与 `aio threads` 同为 1.7.11 引入。

## Data Structure

任务和线程池的骨架都很小——一个 FIFO 队列、一个 mutex、一个 cond：

```c
// src/core/ngx_thread_pool.h
struct ngx_thread_task_s {
    ngx_thread_task_t   *next;
    ngx_uint_t           id;
    void                *ctx;
    void               (*handler)(void *data, ngx_log_t *log);
    ngx_event_t          event;
};

// src/core/ngx_thread_pool.c
typedef struct {
    ngx_thread_task_t        *first;
    ngx_thread_task_t       **last;
} ngx_thread_pool_queue_t;

struct ngx_thread_pool_s {
    ngx_thread_mutex_t        mtx;
    ngx_thread_pool_queue_t   queue;
    ngx_int_t                 waiting;
    ngx_thread_cond_t         cond;
    ...
    ngx_str_t                 name;
    ngx_uint_t                threads;
    ngx_int_t                 max_queue;
};
```

两个关键点：

- `task->event` 是一个**内嵌的事件对象**，提交前置 `active = 1` 防止重复提交，完成后 `complete = 1`。同一个文件的多次异步读**复用同一个 task**（挂在 `file->thread_task` 上），没有任何额外分配——这是"事件对象单例原地复用"的典型实现。
- `waiting` 是队列中的等待任务数，投递时 `++`、取出时 `--`，用于对 `max_queue` 做背压。

## Config and Worker Lifecycle

线程池是 **core 模块**，指令只有一条，写在 main 上下文：

```c
// src/core/ngx_thread_pool.c
static ngx_command_t  ngx_thread_pool_commands[] = {

    { ngx_string("thread_pool"),
      NGX_MAIN_CONF|NGX_DIRECT_CONF|NGX_CONF_TAKE23,
      ngx_thread_pool,
      0,
      0,
      NULL },

      ngx_null_command
};
```

`thread_pool default threads=32 max_queue=65536;` 是默认池的隐含默认值，写法在配置一致性检查里：

```c
// src/core/ngx_thread_pool.c
static char *
ngx_thread_pool_init_conf(ngx_cycle_t *cycle, void *conf)
{
    ...
    for (i = 0; i < tcf->pools.nelts; i++) {

        if (tpp[i]->threads) {
            continue;
        }

        if (tpp[i]->name.len == ngx_thread_pool_default.len
            && ngx_strncmp(tpp[i]->name.data, ngx_thread_pool_default.data,
                           ngx_thread_pool_default.len)
               == 0)
        {
            tpp[i]->threads = 32;
            tpp[i]->max_queue = 65536;
            continue;
        }

        ngx_log_error(NGX_LOG_EMERG, cycle->log, 0,
                      "unknown thread pool \"%V\" in %s:%ui",
                      &tpp[i]->name, tpp[i]->file, tpp[i]->line);

        return NGX_CONF_ERROR;
    }

    return NGX_CONF_OK;
}
```

即：**default 池可以不显式声明**（直接用 `aio threads;` 就落到 32 线程 / 65536 队列）；但**自定义池必须写 `threads=`**，否则 EMERG 退出。

线程的创建发生在**每个 worker fork 之后**（`init_process` 回调），master 与 cache manager 进程不创建：

```c
// src/core/ngx_thread_pool.c
static ngx_int_t
ngx_thread_pool_init(ngx_thread_pool_t *tp, ngx_log_t *log, ngx_pool_t *pool)
{
    ...
    if (ngx_notify == NULL) {
        ngx_log_error(NGX_LOG_ALERT, log, 0,
               "the configured event method cannot be used with thread pools");
        return NGX_ERROR;
    }
    ...
    err = pthread_attr_setdetachstate(&attr, PTHREAD_CREATE_DETACHED);
    ...
    for (n = 0; n < tp->threads; n++) {
        err = pthread_create(&tid, &attr, ngx_thread_pool_cycle, tp);
        ...
    }
```

线程是 **detached** 的（退出即回收，不等人 join）；如果当前事件模块不支持 `ngx_notify`（如 select/poll 场景 eventfd 不可用），线程池直接不可用——完成路径依赖它唤醒事件循环（见下文）。

## Post Path

投递任务 = 加锁 + 队尾插入 + `cond_signal`：

```c
// src/core/ngx_thread_pool.c
ngx_int_t
ngx_thread_task_post(ngx_thread_pool_t *tp, ngx_thread_task_t *task)
{
    if (task->event.active) {
        ngx_log_error(NGX_LOG_ALERT, tp->log, 0,
                      "task #%ui already active", task->id);
        return NGX_ERROR;
    }

    if (ngx_thread_mutex_lock(&tp->mtx, tp->log) != NGX_OK) {
        return NGX_ERROR;
    }

    if (tp->waiting >= tp->max_queue) {
        (void) ngx_thread_mutex_unlock(&tp->mtx, tp->log);

        ngx_log_error(NGX_LOG_ERR, tp->log, 0,
                      "thread pool \"%V\" queue overflow: %i tasks waiting",
                      &tp->name, tp->waiting);
        return NGX_ERROR;
    }

    task->event.active = 1;

    task->id = ngx_thread_pool_task_id++;
    task->next = NULL;

    if (ngx_thread_cond_signal(&tp->cond, tp->log) != NGX_OK) {
        (void) ngx_thread_mutex_unlock(&tp->mtx, tp->log);
        return NGX_ERROR;
    }

    *tp->queue.last = task;
    tp->queue.last = &task->next;

    tp->waiting++;

    (void) ngx_thread_mutex_unlock(&tp->mtx, tp->log);

    return NGX_OK;
}
```

队列满时的行为是**投递失败**（返回 `NGX_ERROR`），不是阻塞等待——对上游 HTTP 模块来说这意味着请求报错退出，所以 `max_queue` 是真实的背压上限。

## Thread Cycle

每个线程死循环：加锁 → `cond_wait` 等任务 → 取头 → 解锁 → 执行 handler → 结果入 **done 队列** → `ngx_notify` 唤醒 worker：

```c
// src/core/ngx_thread_pool.c
static void *
ngx_thread_pool_cycle(void *data)
{
    ngx_thread_pool_t *tp = data;
    ...
    sigfillset(&set);

    sigdelset(&set, SIGILL);
    sigdelset(&set, SIGFPE);
    sigdelset(&set, SIGSEGV);
    sigdelset(&set, SIGBUS);

    err = pthread_sigmask(SIG_BLOCK, &set, NULL);
    ...
    for ( ;; ) {
        if (ngx_thread_mutex_lock(&tp->mtx, tp->log) != NGX_OK) {
            return NULL;
        }

        /* the number may become negative */
        tp->waiting--;

        while (tp->queue.first == NULL) {
            if (ngx_thread_cond_wait(&tp->cond, &tp->mtx, tp->log)
                != NGX_OK)
            {
                (void) ngx_thread_mutex_unlock(&tp->mtx, tp->log);
                return NULL;
            }
        }

        task = tp->queue.first;
        tp->queue.first = task->next;

        if (tp->queue.first == NULL) {
            tp->queue.last = &tp->queue.first;
        }

        if (ngx_thread_mutex_unlock(&tp->mtx, tp->log) != NGX_OK) {
            return NULL;
        }

        task->handler(task->ctx, tp->log);

        task->next = NULL;

        ngx_spinlock(&ngx_thread_pool_done_lock, 1, 2048);

        *ngx_thread_pool_done.last = task;
        ngx_thread_pool_done.last = &task->next;

        ngx_memory_barrier();

        ngx_unlock(&ngx_thread_pool_done_lock);

        (void) ngx_notify(ngx_thread_pool_handler);
    }
}
```

三个容易被忽略的细节：

- **信号屏蔽**：线程把除 ILL/FPE/SEGV/BUS 外的所有信号都 block 掉（包括 SIGALRM、SIGIO）。nginx 的信号是发给整个进程的，若被线程收到，事件循环的同步语义就被破坏——所以信号必须只由主线程消费。
- `tp->waiting--` 在加锁后立即执行且允许变负（注释写明），它表示"排队等待执行的任务数"，执行中的任务不计入。
- 完成**不是**直接回调，而是先把任务挂到进程级全局的 done 队列（自旋锁 + 内存屏障保护），再 `ngx_notify`。

## Completion Path

`ngx_notify` 在 Linux 上是 **eventfd**：worker 启动时 `eventfd(0, 0)` 创建一个 fd 并注册进 epoll，notify 就是往它写 1 个 uint64：

```c
// src/event/modules/ngx_epoll_module.c
static ngx_int_t
ngx_epoll_notify_init(ngx_log_t *log)
{
    ...
#if (NGX_HAVE_SYS_EVENTFD_H)
    notify_fd = eventfd(0, 0);
#else
    notify_fd = syscall(SYS_eventfd, 0);
#endif
    ...
    notify_event.handler = ngx_epoll_notify_handler;
    notify_event.log = log;
    notify_event.active = 1;

    notify_conn.fd = notify_fd;
    ...
}
```

于是事件循环被唤醒后进入 `ngx_thread_pool_handler`：摘下整个 done 队列，逐个把 `event->complete` 置 1、`event->active` 置 0，然后调用 `event->handler`——**完成回调永远跑在 worker 主线程的事件循环里**，与其它连接事件串行，因此回调代码不需要加锁：

```c
// src/core/ngx_thread_pool.c
static void
ngx_thread_pool_handler(ngx_event_t *ev)
{
    ...
    ngx_spinlock(&ngx_thread_pool_done_lock, 1, 2048);

    task = ngx_thread_pool_done.first;
    ngx_thread_pool_done.first = NULL;
    ngx_thread_pool_done.last = &ngx_thread_pool_done.first;

    ngx_memory_barrier();

    ngx_unlock(&ngx_thread_pool_done_lock);

    while (task) {
        event = &task->event;
        task = task->next;

        event->complete = 1;
        event->active = 0;

        event->handler(event);
    }
}
```

## File Read via Threads

阻塞读文件的封装是 `ngx_thread_read()`，它体现了一个统一的"两段式"协议——**第一次调用投递任务并返回 `NGX_AGAIN`，worker 暂停该请求；完成后同一个函数再次被调用，直接从 ctx 取结果**：

```c
// src/os/unix/ngx_files.c
typedef struct {
    ngx_fd_t       fd;
    ngx_uint_t     write;   /* unsigned  write:1; */

    u_char        *buf;
    size_t         size;
    ngx_chain_t   *chain;
    off_t          offset;

    size_t         nbytes;
    ngx_err_t      err;
} ngx_thread_file_ctx_t;


ssize_t
ngx_thread_read(ngx_file_t *file, u_char *buf, size_t size, off_t offset,
    ngx_pool_t *pool)
{
    ...
    task = file->thread_task;

    if (task == NULL) {
        task = ngx_thread_task_alloc(pool, sizeof(ngx_thread_file_ctx_t));
        ...
        file->thread_task = task;
    }

    ctx = task->ctx;

    if (task->event.complete) {
        task->event.complete = 0;
        ...
        if (ctx->err) {
            ngx_log_error(NGX_LOG_CRIT, file->log, ctx->err,
                          "pread() \"%s\" failed", file->name.data);
            return NGX_ERROR;
        }

        return ctx->nbytes;
    }

    task->handler = ngx_thread_read_handler;

    ctx->write = 0;

    ctx->fd = file->fd;
    ctx->buf = buf;
    ctx->size = size;
    ctx->offset = offset;

    if (file->thread_handler(task, file) != NGX_OK) {
        return NGX_ERROR;
    }

    return NGX_AGAIN;
}
```

线程里执行的只是裸 `pread`，把错误码与字节数记进 ctx：

```c
// src/os/unix/ngx_files.c
static void
ngx_thread_read_handler(void *data, ngx_log_t *log)
{
    ngx_thread_file_ctx_t *ctx = data;

    ...
    n = pread(ctx->fd, ctx->buf, ctx->size, ctx->offset);

    if (n == -1) {
        ctx->err = ngx_errno;

    } else {
        ctx->nbytes = n;
        ctx->err = 0;
    }
}
```

task 挂在 `file->thread_task` 上原地复用：同一文件的连续异步读不重复分配任务，代价是**同一文件不能并发两个线程任务**。

## HTTP Side: copy filter and sendfile

`aio threads;` 在 HTTP 层的接线点是 copy filter（body filter 链最底端的"复制层"），它给 `ngx_output_chain_ctx_t` 装上 `thread_handler`：

```c
// src/http/ngx_http_copy_filter_module.c
#if (NGX_THREADS)
        if (clcf->aio == NGX_HTTP_AIO_THREADS) {
            ctx->thread_handler = ngx_http_copy_thread_handler;
        }
#endif
```

`thread_handler` 的职责：把 task 关联到请求、投递到配置指定的线程池、挂 60 秒看门狗定时器、并让请求进入 `r->aio = 1` 的暂停状态：

```c
// src/http/ngx_http_copy_filter_module.c
static ngx_int_t
ngx_http_copy_thread_handler(ngx_thread_task_t *task, ngx_file_t *file)
{
    ...
    r = file->thread_ctx;
    ...
    clcf = ngx_http_get_module_loc_conf(r, ngx_http_core_module);
    tp = clcf->thread_pool;

    if (tp == NULL) {
        if (ngx_http_complex_value(r, clcf->thread_pool_value, &name)
            != NGX_OK)
        {
            return NGX_ERROR;
        }

        tp = ngx_thread_pool_get((ngx_cycle_t *) ngx_cycle, &name);
        ...
    }

    task->event.data = r;
    task->event.handler = ngx_http_copy_thread_event_handler;

    if (ngx_thread_task_post(tp, task) != NGX_OK) {
        return NGX_ERROR;
    }

    ngx_add_timer(&task->event, 60000);

    r->main->blocked++;
    r->aio = 1;
    ...
    return NGX_OK;
}
```

注意 `thread_pool` 指令的值是**复杂变量**（`thread_pool $upstream_http_x_pool;` 这类按请求选池是支持的）。

完成回调把请求从暂停态拉起：

```c
// src/http/ngx_http_copy_filter_module.c
static void
ngx_http_copy_thread_event_handler(ngx_event_t *ev)
{
    ...
    if (ev->timedout) {
        ngx_log_error(NGX_LOG_ALERT, c->log, 0,
                      "thread operation took too long");
        ev->timedout = 0;
        return;
    }

    if (ev->timer_set) {
        ngx_del_timer(ev);
    }

    r->main->blocked--;
    r->aio = 0;
    ...
    if (r->done || r->main->terminated) {
        /*
         * trigger connection event handler if the subrequest was
         * already finalized (this can happen if the handler is used
         * for sendfile() in threads), or if the request was terminated
         */

        c->write->handler(c->write);

    } else {
        r->write_event_handler(r);
        ngx_http_run_posted_requests(c);
    }
}
```

`sendfile` 也能进线程池（防"大文件 sendfile 卡 worker"）：`ngx_linux_sendfile_thread()` 第一次投递返回 `NGX_DONE`（表示"任务已发"），线程里跑 `sendfile()`，完成后从 ctx 读回结果。它有一个特殊语义：等待期间若该连接的写事件又触发了（`wev->complete`），即使线程带回 `EAGAIN` 也要**重试发送**而不是放弃——因为事件触发说明 socket 又可写了：

```c
// src/os/unix/ngx_linux_sendfile_chain.c
static ssize_t
ngx_linux_sendfile_thread(ngx_connection_t *c, ngx_buf_t *file, size_t size)
{
    ...
    if (task->event.complete) {
        task->event.complete = 0;

        if (ctx->err == NGX_EAGAIN) {
            /*
             * if wev->complete is set, this means that a write event
             * happened while we were waiting for the thread task, so
             * we have to retry sending even on EAGAIN
             */

            if (wev->complete) {
                return 0;
            }

            return NGX_AGAIN;
        }
        ...
    }

    ctx->file = file;
    ctx->socket = c->fd;
    ctx->size = size;

    wev->complete = 0;

    if (file->file->thread_handler(task, file->file) != NGX_OK) {
        return NGX_ERROR;
    }

    return NGX_DONE;
}
```

## Closed Loop

把整条链路串起来（以 `aio threads` 读静态文件为例）：

1. CONTENT 阶段 static handler 产出 file buf → body filter 链 → **copy filter** 发现文件未在内存、`aio threads` 开启 → `ngx_output_chain()` 走 `ngx_thread_read()`；
2. `ngx_thread_read()` 首次调用：从 `file->thread_task` 取（或分配）task，填 ctx，调 `thread_handler` 投递到线程池，返回 `NGX_AGAIN`，请求挂起（`r->aio = 1`）；
3. 池中某线程 `cond_wait` 被唤醒，取出 task，执行 `ngx_thread_read_handler()` 里的裸 `pread()`；
4. 线程把 task 挂进 done 队列（自旋锁 + 内存屏障），`ngx_notify()` 写 eventfd；
5. worker 的 `epoll_wait` 返回，`ngx_epoll_notify_handler` 调 `ngx_thread_pool_handler()`，摘 done 队列逐个跑 `event->handler`；
6. `ngx_http_copy_thread_event_handler()` 清 `r->aio`，调用 `r->write_event_handler(r)` 重走输出链；第二次 `ngx_thread_read()` 看到 `event->complete` 直接返回 `ctx->nbytes`，拷贝继续，`sendfile/writev` 发给客户端。

## Pitfalls

- **`queue overflow` 日志**：`thread pool "xxx" queue overflow` 出现说明线程池吞吐跟不上磁盘 I/O，调大 `threads=` 或拆多个池（按 location 用 `thread_pool` 变量路由）。
- **"thread operation took too long"**：task 的 60 秒看门狗（`ngx_add_timer(&task->event, 60000)`）到期只打 ALERT 日志并复位 `timedout`，**不会取消线程任务**——线程还在跑，下次完成事件仍会到达。
- 线程数不是越多越好：磁盘 I/O 的并发度受磁盘队列深度约束，`threads=` 大于磁盘能并发处理的能力只会增加上下文切换。
- `aio threads` 与 `sendfile` 组合时 copy filter 仍会走 `sendfile()` 进线程（见 `ngx_linux_sendfile_thread`），但 `directio on` 会禁用 sendfile（`ngx_output_chain_as_is` 里直接把 `sendfile = 0`），转成线程 `pread` 拷贝路径。
- **不支持 `ngx_notify` 的事件模块下线程池不可用**：`the configured event method cannot be used with thread pools`，启动即 ALERT。

## Links

- [Event](/docs/CS/CN/nginx/event.md)
- [buffer/chain I/O 模型](/docs/CS/CN/nginx/buffer.md)
- [HTTP](/docs/CS/CN/nginx/HTTP.md)
- [nginx](/docs/CS/CN/nginx/nginx.md)

## References

- [ngx_thread_pool.c (1.31.6)](https://github.com/nginx/nginx/blob/branches/stable-1.28/src/core/ngx_thread_pool.c)
- [Thread pools in nginx (nginx.com blog)](https://www.nginx.com/blog/thread-pools-boost-nginx-9x-performance/)
- [nginx changelog 1.7.11](https://nginx.org/en/CHANGES-1.7)
