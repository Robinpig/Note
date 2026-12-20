## Introduction

枢纽页的 [Architecture](/docs/CS/CN/nginx/nginx.md?id=architecture) 只回答"你会看到几个进程、各自干什么、什么时候换一批"。这一篇往下钻：这些进程在源码里怎么被创建、彼此怎么说话、怎么死、又怎么被原地补回来。

一句话概括 nginx 的进程体系：**一棵进程树 + 每个子进程一对 `socketpair` + 一组全局标志位**。

<p style="text-align: center;">

![nginx 的整体架构](./img/architecture.png)

</p>

<p style="text-align: center;">
图 1. 进程骨架：master 只做管理与分派，业务全在 worker；cache loader/manager 是各自的特例。
</p>

这个骨架背后有三条硬约束，后面所有细节都是它们的推论：

1. **信号处理函数只置标志位**，绝不干活——异步信号安全。
2. **所有动作都在各自的循环里按顺序执行**：master 在 `sigsuspend()` 之后检查标志，worker 在 `epoll_wait()` 之后检查标志。
3. **master 与子进程之间有一条 channel**，很多控制命令走 channel 而不是 `kill`，因为 channel 能带 fd。

下面引用的代码都摘自 1.31.11 源码，为了可读做了节选：省略的部分会用 `/* ... */` 标出，保留的都是原样。

## Source Tree

源码包结构（`src/`）：

| 目录 | 内容 |
| :-- | :-- |
| `core` | 基础数据结构（`ngx_queue_t` / `ngx_rbtree_t` / `ngx_radix_tree_t` / `ngx_hash_t`）、内存池、buf/chain、配置解析、`ngx_cycle_t` |
| `event` | 事件循环与各平台实现（`modules/ngx_epoll_module.c`、`ngx_kqueue_module.c` …）、`accept`、定时器、线程池。accept 竞争与定时器的实现见 [event](/docs/CS/CN/nginx/event.md) |
| `http` | HTTP 框架（`ngx_http_request.c` / `ngx_http_core_module.c`）、`modules/` 下是所有官方 HTTP 模块、上游与缓存 |
| `stream` | 四层（TCP/UDP）代理框架——与 http **平行**，不共享 location/rewrite 语法，见 [stream](/docs/CS/CN/nginx/stream.md) |
| `mail` | 邮件代理（SMTP/POP3/IMAP），认证只能靠 `auth_http`，见 [mail](/docs/CS/CN/nginx/mail.md) |
| `os` | 平台适配层，`os/unix/` 与 `os/win32/`；进程与信号全在 `os/unix/ngx_process*.c` |
| `misc` | 少量杂项（如 `ngx_cpp_test_module`） |

这一篇主要落在三个文件上：`os/unix/ngx_process_cycle.c`（所有循环）、`os/unix/ngx_process.c`（spawn 与信号）、`core/nginx.c` 与 `core/ngx_cycle.c`（启动顺序、cycle 复用）。

## Process Family

| 进程 | spawn 类型 | 循环函数 | 谁在什么时机拉起 |
| :-- | :-- | :-- | :-- |
| master | — | `ngx_master_process_cycle()` | `main()` 的最后一步 |
| worker | `NGX_PROCESS_RESPAWN`；reload 出的新一代是 `JUST_RESPAWN` | `ngx_worker_process_cycle()` | master 启动时、reload 时、被杀后由 reap 重拉 |
| cache manager | `RESPAWN`（reload 时 `JUST_RESPAWN`） | `ngx_cache_manager_process_cycle()` | 任一 `proxy_cache_path` 配了 `manager` |
| cache loader | `NGX_PROCESS_NORESPAWN`（reload 时 `JUST_SPAWN`） | 同上，走 `ngx_cache_loader_process_handler()` | 缓存目录里有索引里没有的文件时；载完一轮就退出 |

两种缓存进程共用同一个循环函数，靠 `data` 区分角色，`ngx_start_cache_manager_processes()` 里写得很直白：

```c
    path = ngx_cycle->paths.elts;
    for (i = 0; i < ngx_cycle->paths.nelts; i++) {
        if (path[i]->manager) { manager = 1; }
        if (path[i]->loader)  { loader = 1; }
    }

    if (manager == 0) {
        return;                       /* 没有 manager，loader 也不拉 */
    }

    ngx_spawn_process(cycle, ngx_cache_manager_process_cycle,
                      &ngx_cache_manager_ctx, "cache manager process",
                      respawn ? NGX_PROCESS_JUST_RESPAWN : NGX_PROCESS_RESPAWN);

    ngx_pass_open_channel(cycle);

    if (loader == 0) { return; }

    ngx_spawn_process(cycle, ngx_cache_manager_process_cycle,
                      &ngx_cache_loader_ctx, "cache loader process",
                      respawn ? NGX_PROCESS_JUST_SPAWN : NGX_PROCESS_NORESPAWN);
```

三点值得注意：

- **loader 依附于 manager**：`manager == 0` 时直接返回，`loader on` 单独写没用。
- **loader 是一次性的**：它的 handler 扫完所有 path 后直接 `exit(0)`，所以 `NORESPAWN/JUST_SPAWN` 才对；manager 的 handler 结尾是 `ngx_add_timer(ev, next)`，自己给自己续下一次唤醒（`next` 取所有 path 返回值的最小值，默认 1 小时）。
- **`NGX_PROCESS_DETACHED` 是唯一不建 channel 的类型**，只给热升级的 `execve` 用：新映像里 channel fd 没有意义，留着就是泄漏。

槽位上限是宏 `NGX_MAX_PROCESSES`（`os/unix/ngx_process.h`，值 1024）。`ngx_spawn_process()` 从 `ngx_processes[]` 里找第一个 `pid == -1` 的空槽，找不到就报 `no more than 1024 processes can be spawned`。缓存进程与 worker 共用这一个数组。

<p style="text-align: center;">

![进程树与 channel 拓扑](./img/process-tree.svg)

</p>

<p style="text-align: center;">
图 2. 进程树与 channel：master 与每个子进程之间一对 socketpair，worker 只读 channel，kill 只是兜底。
</p>

## Startup Order

`main()` 的顺序值得记，每一步失败都对应一类启动问题：

```c
    if (ngx_add_inherited_sockets(&init_cycle) != NGX_OK) { return 1; }

    if (ngx_preinit_modules() != NGX_OK) { return 1; }

    cycle = ngx_init_cycle(&init_cycle);          /* 解析配置、建共享内存 */
    if (cycle == NULL) { return 1; }

    if (ngx_init_signals(cycle->log) != NGX_OK) { return 1; }

    if (!ngx_inherited && ccf->daemon) {
        if (ngx_daemon(cycle->log) != NGX_OK) { return 1; }
        ngx_daemonized = 1;
    }

    if (ngx_inherited) {
        ngx_daemonized = 1;                       /* 继承模式本来就是守护态 */
    }

    if (ngx_create_pidfile(&ccf->pid, cycle->log) != NGX_OK) { return 1; }

    /* ... 把 stderr 重定向到 error_log ... */

    if (ngx_process == NGX_PROCESS_SINGLE) {
        ngx_single_process_cycle(cycle);
    } else {
        ngx_master_process_cycle(cycle);
    }
```

两个容易忽略的点：

- **`ngx_add_inherited_sockets()` 在解析配置之前**。它把环境变量里的 fd 先塞进 `init_cycle.listening`，等 `ngx_init_cycle()` 解析到 `listen` 指令时，才能用配置里的地址去和这些 fd 对上。顺序反了热升级就不可能成功。
- **端口是在 master 里 bind 的**（`ngx_init_cycle()` 内部的 `ngx_open_listening_sockets()`），worker 只是继承了 fd。所以 `user nginx;` 能让 worker 以非 root 运行、同时还占着 80/443——master 保留 root 只为 bind 和降权。
- **继承模式下不再 `ngx_daemon()`**，但把 `ngx_daemonized` 置 1：新 master 已经是守护态，再 fork 一次会脱离原来的进程组，热升级的 pid 关系就乱了。这个标志后面还被 `SIGWINCH` 的语义用到。

## Master: a loop that only waits

`ngx_master_process_cycle()` 的全部内容是：屏蔽信号 → 拉起子进程 → 死循环等 `sigsuspend()`。

```c
    sigemptyset(&set);
    sigaddset(&set, SIGCHLD);   sigaddset(&set, SIGALRM);   sigaddset(&set, SIGIO);
    /* 再加 SIGHUP / SIGUSR1 / SIGWINCH / SIGTERM / SIGQUIT / SIGUSR2 */
    sigprocmask(SIG_BLOCK, &set, NULL);

    ngx_start_worker_processes(cycle, ccf->worker_processes, NGX_PROCESS_RESPAWN);
    ngx_start_cache_manager_processes(cycle, 0);

    for ( ;; ) {
        if (delay) {
            if (ngx_sigalrm) {
                sigio = 0;
                delay *= 2;
                ngx_sigalrm = 0;
            }
            /* setitimer(ITIMER_REAL, ...)：到期发 SIGALRM */
        }

        sigsuspend(&set);              /* 原子地"解除屏蔽 + 睡眠" */
        ngx_time_update();

        if (ngx_reap) {
            ngx_reap = 0;
            live = ngx_reap_children(cycle);
        }

        if (!live && (ngx_terminate || ngx_quit)) {
            ngx_master_process_exit(cycle);
        }

        if (ngx_terminate) { /* 见下 */ }
        if (ngx_quit)      { /* 转发 QUIT + 关监听 */ }
        if (ngx_reconfigure) { /* ngx_init_cycle() */ }
        if (ngx_reopen)    { /* ngx_reopen_files() */ }
        if (ngx_change_binary) { ngx_new_binary = ngx_exec_new_binary(cycle, ngx_argv); }
        if (ngx_noaccept)  { ngx_noaccepting = 1; /* WINCH：只停 accept */ }
    }
```

**为什么先把信号全部屏蔽？** 因为 master 的处理逻辑是"读标志 → 做一串动作"，而信号可能落在任意两条指令之间。`ngx_reap_children()` 会遍历 `ngx_processes[]` 并 `fork()`；如果这时另一个信号插进来再改一次标志，容易出现半完成状态。nginx 的做法是把信号统一挡在门外，只在 `sigsuspend()` 里放行——这个调用是原子的"解除屏蔽并睡眠"，醒来时信号已经变成标志位了。

没有信号时 master 就停在这一行上，`ps` 里的状态是 `S`（可中断睡眠），CPU 占用为 0。

标志位一览（handler 在 `os/unix/ngx_process.c` 置位，主循环消费）：

| 标志 | 置位者 | 主循环动作 |
| :-- | :-- | :-- |
| `ngx_reap` | `SIGCHLD` | `ngx_reap_children()`：回收、按需重拉 |
| `ngx_terminate` | `SIGTERM` / `SIGINT` | 向 worker 发 TERM，超时后升级为 `SIGKILL` |
| `ngx_quit` | `SIGQUIT` | 向 worker 发 QUIT，并 `close_listening_sockets()` |
| `ngx_reconfigure` | `SIGHUP` | `ngx_init_cycle()`，失败沿用旧 cycle |
| `ngx_reopen` | `SIGUSR1` | `ngx_reopen_files()` 后通知 worker |
| `ngx_change_binary` | `SIGUSR2` | `ngx_exec_new_binary()` |
| `ngx_noaccept` → `ngx_noaccepting` | `SIGWINCH` | 停 accept 但不退出，热升级的中间态 |
| `ngx_sigalrm` | `SIGALRM` | 驱动 TERM 的升级计时 |
| `ngx_sigio` | `SIGIO` | Control API 的事件处理（`NGX_CONTROL_API` 编译时） |

**TERM 的"先礼后兵"是怎么写的**：

```c
        if (ngx_terminate) {
            if (delay == 0) {
                delay = 50;                       /* 首次：50ms */
            }

            if (sigio) {
                sigio--;                          /* 等 channel 写完 */
                continue;
            }

            sigio = ccf->worker_processes + 2 /* cache processes */;

            if (delay > 1000) {
                ngx_signal_worker_processes(cycle, SIGKILL);
            } else {
                ngx_signal_worker_processes(cycle,
                                       ngx_signal_value(NGX_TERMINATE_SIGNAL));
            }

            continue;
        }
```

把它和循环顶部那段 `ngx_sigalrm` 分支连起来看，节奏就清楚了：`delay` 从 50ms 起，每来一个 `SIGALRM` 翻倍（50→100→200…），**一旦超过 1000ms 就改发 `SIGKILL`**；而 `sigio` 计数（worker 数 + 2 个缓存进程）是"发完一轮命令后先歇几轮"，让 channel 里的消息真正写出去，别让 signal 和 channel 两条路互相打架。

这解释了一个常见现象：`kill -TERM` 之后进程"好像没反应"，其实 master 正在按毫秒级节奏重试 TERM，最多一秒后才动刀。反过来，如果 worker 连 TERM 都不响应，那多半是卡在不可中断的内核状态（例如 NFS 挂住的 IO），KILL 也救不回来。

<p style="text-align: center;">

![TERM 的升级时间轴](./img/term-escalation.svg)

</p>

<p style="text-align: center;">
图 3. TERM 的升级时间轴：delay 从 50ms 起逐次翻倍，超过 1s 才改发 SIGKILL。
</p>

## Spawn: the only fork in the codebase

`ngx_spawn_process()` 是唯一的 `fork()` 入口：worker、缓存进程、热升级的 `execve` 全走它。

**创建前**——先建一条 `socketpair`：

```c
    if (socketpair(AF_UNIX, SOCK_STREAM, 0, ngx_processes[s].channel) == -1) {
        /* 打日志并返回 NGX_INVALID_PID */
    }

    ngx_nonblocking(ngx_processes[s].channel[0]);
    ngx_nonblocking(ngx_processes[s].channel[1]);

    on = 1;
    if (ioctl(ngx_processes[s].channel[0], FIOASYNC, &on) == -1) { /* ... */ }

    if (fcntl(ngx_processes[s].channel[0], F_SETOWN, ngx_pid) == -1) { /* ... */ }

    if (fcntl(ngx_processes[s].channel[0], F_SETFD, FD_CLOEXEC) == -1) { /* ... */ }
    if (fcntl(ngx_processes[s].channel[1], F_SETFD, FD_CLOEXEC) == -1) { /* ... */ }
```

`channel[0]` 留在 master（读命令回执、收 `SIGIO`），`channel[1]` 给子进程。四个细节各有用途：

- 两端 `nonblocking`：channel 不能把任何一方卡住；
- `FIOASYNC` + `F_SETOWN`：master 端有数据时内核给它发 `SIGIO`，不必为 channel 单独开线程；
- 两端 `FD_CLOEXEC`：热升级 `execve` 之后这些 fd 不能带到新映像里。

**创建后**——父进程把 `proc` / `data` / `name` 记进 `ngx_processes[s]`，这就是 reap 能"原地重拉"的根：master 不需要知道 worker 内部状态，照原样 `fork` 一遍同一个函数即可。

respawn 参数直接决定 `ngx_reap_children()` 会不会补进程：

| 类型 | `respawn` | `just_spawn` | 用途 |
| :-- | :-: | :-: | :-- |
| `NGX_PROCESS_RESPAWN` | 1 | 0 | 常态 worker、cache manager |
| `NGX_PROCESS_JUST_RESPAWN` | 1 | 1 | reload 拉出的新一代（标记"这批是新来的"） |
| `NGX_PROCESS_JUST_SPAWN` | 0 | 1 | 起一次，死了不补（reload 时的 loader） |
| `NGX_PROCESS_NORESPAWN` | 0 | 0 | 一次性任务（常规启动的 loader） |
| `NGX_PROCESS_DETACHED` | 0 | 0（`detached=1`） | `execve` 换二进制，不建 channel |

## Channel: Why Not Just kill?

master 想让 worker 干活时，**优先走 channel 而不是 `kill`**。`ngx_signal_worker_processes()` 做的第一件事就是把信号翻译成命令：

```c
    switch (signo) {

    case ngx_signal_value(NGX_SHUTDOWN_SIGNAL):
        ch.command = NGX_CMD_QUIT;
        break;

    case ngx_signal_value(NGX_TERMINATE_SIGNAL):
        ch.command = NGX_CMD_TERMINATE;
        break;

    case ngx_signal_value(NGX_REOPEN_SIGNAL):
        ch.command = NGX_CMD_REOPEN;
        break;

    default:
        ch.command = 0;                 /* 例如 SIGKILL：channel 送不了，退回 kill */
    }
```

然后遍历 `ngx_processes[]`，只对**自己 fork 的、还活着、不是 detached** 的进程 `ngx_write_channel()`。命令表：

| 命令 | 语义 | 为什么非它不可 |
| :-- | :-- | :-- |
| `NGX_CMD_QUIT` | worker 置 `ngx_quit` | 只影响自己 fork 的进程，不会误伤同进程组里的其它进程 |
| `NGX_CMD_TERMINATE` | 置 `ngx_terminate` | 同上 |
| `NGX_CMD_REOPEN` | 置 `ngx_reopen` | 同上 |
| `NGX_CMD_OPEN_CHANNEL` | 告诉老 worker："新兄弟的 slot 和 fd 是这个" | 需要**传 fd**，信号做不到 |
| `NGX_CMD_CLOSE_CHANNEL` | 回收一个槽位 | 需要带 `pid` / `slot` 定位 |

`OPEN_CHANNEL` 是关键：新 worker 起来后 master 调 `ngx_pass_open_channel()`，把 `{pid, slot, fd}` 广播给所有已有 worker：

```c
                for (n = 0; n < ngx_last_process; n++) {
                    if (ngx_processes[n].exited
                        || ngx_processes[n].pid == -1
                        || ngx_processes[n].channel[0] == -1)
                    {
                        continue;
                    }

                    ngx_write_channel(ngx_processes[n].channel[0],
                                      &ch, sizeof(ngx_channel_t), cycle->log);
                }
```

worker 在 `ngx_channel_handler()` 里收到后，把这个 fd 挂进自己的事件循环。fd 本身走 `sendmsg()` 的 `SCM_RIGHTS`（`os/unix/ngx_channel.c`）。于是 reload 之后新老 worker 互相知道对方存在——这是多进程共享 accept 的前提，也是新 worker 能立刻接上流量的原因。

少数平台不支持 `SCM_RIGHTS`（宏 `NGX_BROKEN_SCM_RIGHTS`）时就退化：`ch.command = 0`，靠随后的 `kill()` 触发，功能仍可用但拿不到 fd。

`ngx_channel_handler()` 本身是个普通读事件回调，`for(;;)` 里 `ngx_read_channel()` 直到 `NGX_AGAIN`。channel 上跑的**不只是命令，还有进程拓扑变更**。

## Worker Init: After fork, Before accept

`ngx_worker_process_init()` 按顺序做这些事，每一步都在为"安全地接流量"做准备：

| 步骤 | 代码 | 为什么 |
| :-- | :-- | :-- |
| 环境变量 | `ngx_set_environment()` | 重建 `env` 指令指定的环境 |
| 资源限制 | `setpriority()` / `setrlimit(RLIMIT_NOFILE)` / `setrlimit(RLIMIT_CORE)` | `worker_priority`、`worker_rlimit_nofile`、`worker_rlimit_core` |
| 降权 | `setgid()` → `initgroups()` → `setuid()` | master 已 bind 好端口，worker 不需要特权 |
| 保能力 | `prctl(PR_SET_KEEPCAPS)` + `capset(CAP_NET_RAW)` | 只有 `transparent` 才需要 |
| CPU 亲和 | `ngx_setaffinity()` | `worker_cpu_affinity` |
| 可 dump | `prctl(PR_SET_DUMPABLE, 1)` | `setuid()` 后内核默认禁 coredump |
| 工作目录 | `chdir(working_directory)` | 相对路径（日志、缓存）都基于它 |
| 清屏蔽字 | `sigprocmask(SIG_SETMASK, &empty)` | master fork 前屏蔽了那批信号，worker 必须解开 |
| 随机种子 | `srandom(pid << 16 ^ sec ^ msec)` | 避免所有 worker 抽到同一串随机数 |
| 模块初始化 | 遍历 `modules[i]->init_process` | 任一失败 → `exit(2)` |
| 通道清理 | 关掉不属于自己的 channel fd | 否则 `/proc/<pid>/fd` 里一堆无用 socketpair |
| 接通道 | `ngx_add_channel_event(..., ngx_channel_handler)` | 从此能收 master 的命令 |

降权那段最值得看，它解释了"为什么 `transparent` 是个危险配置"：

```c
    if (geteuid() == 0) {
        if (setgid(ccf->group) == -1)      { /* EMERG + exit(2) */ }
        if (initgroups(ccf->username, ccf->group) == -1) {
            /* EPERM 只告警并继续，其余 EMERG + exit(2) */
        }

#if (NGX_HAVE_PR_SET_KEEPCAPS && NGX_HAVE_CAPABILITIES)
        if (ccf->transparent && ccf->user) {
            if (prctl(PR_SET_KEEPCAPS, 1, 0, 0, 0) == -1) { /* EMERG + exit(2) */ }
        }
#endif

        if (setuid(ccf->user) == -1)       { /* EMERG + exit(2) */ }

#if (NGX_HAVE_CAPABILITIES)
        if (ccf->transparent && ccf->user) {
            data.effective = CAP_TO_MASK(CAP_NET_RAW);
            data.permitted = data.effective;

            if (syscall(SYS_capset, &header, &data) == -1) { /* EMERG + exit(2) */ }
        }
#endif
    }
```

`setuid()` 之后进程已经没特权了，`transparent`（源地址透传）却需要 `CAP_NET_RAW`——所以必须先 `PR_SET_KEEPCAPS` 让能力在 `setuid()` 后不被清空，再用 `capset()` 只留这一项。

紧接着还有一段，是所有人排查"为什么没有 coredump"时会撞上的：

```c
#if (NGX_HAVE_PR_SET_DUMPABLE)

    /* allow coredump after setuid() in Linux 2.4.x */

    if (prctl(PR_SET_DUMPABLE, 1, 0, 0, 0) == -1) { /* ALERT */ }

#endif

    if (ccf->working_directory.len) {
        if (chdir((char *) ccf->working_directory.data) == -1) { /* ALERT + exit(2) */ }
    }

    sigemptyset(&set);

    if (sigprocmask(SIG_SETMASK, &set, NULL) == -1) { /* ALERT */ }

    tp = ngx_timeofday();
    srandom(((unsigned) ngx_pid << 16) ^ tp->sec ^ tp->msec);

    for (i = 0; cycle->modules[i]; i++) {
        if (cycle->modules[i]->init_process) {
            if (cycle->modules[i]->init_process(cycle) == NGX_ERROR) {
                /* fatal */
                exit(2);
            }
        }
    }
```

`exit(2)` 这个退出码有语义（见 reap 一节）：模块初始化失败时，重启也只会得到同样结果，所以 master 会**主动放弃重拉**，避免无限重启刷日志。

## Worker Loop

```c
    for ( ;; ) {
        if (ngx_exiting && ngx_event_no_timers_left() == NGX_OK) {
            ngx_worker_process_exit(cycle);              /* 优雅退出的终点 */
        }

        ngx_process_events_and_timers(cycle);            /* epoll_wait + 处理 */

        if (ngx_terminate) { ngx_worker_process_exit(cycle); }   /* 立即退 */

        if (ngx_quit) {
            ngx_quit = 0;
            ngx_setproctitle("worker process is shutting down");
            if (!ngx_exiting) {
                ngx_exiting = 1;
                ngx_set_shutdown_timer(cycle);           /* worker_shutdown_timeout */
                ngx_close_listening_sockets(cycle);
                ngx_close_idle_connections(cycle);
                ngx_event_process_posted(cycle, &ngx_posted_events);
            }
        }
    }
```

`ngx_process_events_and_timers()` 是整台机器的心跳：抢 accept mutex（抢不到就只睡 500ms）、`epoll_wait`、先处理 accept 队列再解锁、跨毫秒才查定时器、最后处理普通事件。逐行拆解在 [event](/docs/CS/CN/nginx/event.md)。

两个细节值得记住：

- 循环最顶上那句判断，说明**优雅退出的判据不是"没有连接"，而是"没有定时器"**（`ngx_event_no_timers_left()`）。连接的读写超时、`proxy_cache_lock` 的等待、`keepalive_timeout` 都算定时器。所以旧 worker 退得慢，未必是慢请求。
- `ngx_set_shutdown_timer()` 挂的是 `worker_shutdown_timeout` 的兜底，到点遍历所有连接强制关闭——这是旧 worker **唯一的硬上限**，默认 0（不限）。

## Reap: Who Died, Who Gets Replaced

`SIGCHLD` 到达后 handler 只置 `ngx_reap`，真正的回收分两步：先 `ngx_process_get_status()` 收尸，再 `ngx_reap_children()` 决定补不补。

收尸用 `waitpid(-1, &status, WNOHANG)` 循环，把状态写回槽位并打日志：

```c
        if (WTERMSIG(status)) {
            ngx_log_error(NGX_LOG_ALERT, ngx_cycle->log, 0,
                          "%s %P exited on signal %d%s",
                          process, pid, WTERMSIG(status),
                          WCOREDUMP(status) ? " (core dumped)" : "");
        } else {
            ngx_log_error(NGX_LOG_NOTICE, ngx_cycle->log, 0,
                          "%s %P exited with code %d",
                          process, pid, WEXITSTATUS(status));
        }

        if (WEXITSTATUS(status) == 2 && ngx_processes[i].respawn) {
            ngx_log_error(NGX_LOG_ALERT, ngx_cycle->log, 0,
                          "%s %P exited with fatal code %d "
                          "and cannot be respawned",
                          process, pid, WEXITSTATUS(status));
            ngx_processes[i].respawn = 0;
        }

        ngx_unlock_mutexes(pid);
```

四行代码概括了三条排障规则：

| 退出状态 | 日志 | 级别 |
| :-- | :-- | :-- |
| 被信号杀死 | `worker process 1234 exited on signal 11 (core dumped)` | `ALERT` |
| 正常退出 | `worker process 1234 exited with code 0` | `NOTICE` |
| 退出码 2 且原本 `respawn` | `exited with fatal code 2 and cannot be respawned`，`respawn` 被清 0 | `ALERT` |

`ngx_reap_children()` 的重拉条件写成一个四连与：

```c
            if (ngx_processes[i].respawn
                && !ngx_processes[i].exiting
                && !ngx_terminate
                && !ngx_quit)
            {
                if (ngx_spawn_process(cycle, ngx_processes[i].proc,
                                      ngx_processes[i].data,
                                      ngx_processes[i].name, i)
                    == NGX_INVALID_PID)
                {
                    /* ALERT "could not respawn %s" */
                    continue;
                }

                ngx_pass_open_channel(cycle);

                live = 1;

                continue;
            }
```

**quit/terminate 过程中死掉的 worker 不会被补**——否则 `quit` 永远退不完。重拉时把 `proc` / `data` / `name` 原样传回去，**槽位 `i` 也不变**，所以"补出来的 worker"和原来那个在 master 眼里完全等价；随后 `ngx_pass_open_channel()` 把新 fd 广播给其余进程。

`ngx_unlock_mutexes()` 是很少被提到的保命动作。worker 可能正好死在持锁状态，master 替它释放两处：

```c
    if (ngx_accept_mutex_ptr) {
        (void) ngx_shmtx_force_unlock(&ngx_accept_mutex, pid);
    }

    part = (ngx_list_part_t *) &ngx_cycle->shared_memory.part;
    shm_zone = part->elts;

    for (i = 0; /* void */ ; i++) {
        /* ... 遍历 shm zone 链表 ... */

        sp = (ngx_slab_pool_t *) shm_zone[i].shm.addr;

        if (ngx_shmtx_force_unlock(&sp->mutex, pid)) {
            ngx_log_error(NGX_LOG_ALERT, ngx_cycle->log, 0,
                          "shared memory zone \"%V\" was locked by %P",
                          &shm_zone[i].shm.name, pid);
        }
    }
```

没有这一步，一个 worker 在 `ngx_slab_alloc()` 里被杀，整个 zone 就永久死锁——限流计数、缓存索引、upstream 状态全都动不了。

<p style="text-align: center;">

![reap 的决策链](./img/reap-decision.svg)

</p>

<p style="text-align: center;">
图 4. reap 的决策链：先收尸（fatal code 2 会取消重拉、并替死进程解锁），再决定补不补。
</p>

## Signal Reference: master vs worker

handler 的骨架是"查表拿名字 → 按进程角色分支 → 只赋值"：

```c
ngx_signal_handler(int signo, siginfo_t *siginfo, void *ucontext)
{
    err = ngx_errno;                                  /* 先存 errno */
    /* ... 在 signals[] 表里找到 signo 对应的条目 ... */

    ngx_time_sigsafe_update();

    switch (ngx_process) {

    case NGX_PROCESS_MASTER:
    case NGX_PROCESS_SINGLE:
        switch (signo) {

        case ngx_signal_value(NGX_SHUTDOWN_SIGNAL):
            ngx_quit = 1;
            action = ", shutting down";
            break;

        case ngx_signal_value(NGX_TERMINATE_SIGNAL):
        case SIGINT:
            ngx_terminate = 1;
            action = ", exiting";
            break;

        case ngx_signal_value(NGX_NOACCEPT_SIGNAL):
            if (ngx_daemonized) {
                ngx_noaccept = 1;
                action = ", stop accepting connections";
                break;
            }
            break;                                    /* 非守护模式忽略 WINCH */
        /* ... */
        }
        break;

    case NGX_PROCESS_WORKER:
    case NGX_PROCESS_HELPER:
        /* HUP / USR2 / SIGIO 一律 ignore；WINCH 在调试模式下当 QUIT */
        break;
    }

    /* ... 打一行 "signal 15 (SIGTERM) received, ..." 并把 errno 恢复 ... */
}
```

语义差异表：

| 信号 | master | worker |
| :-- | :-- | :-- |
| `SIGHUP` | reload（重建 cycle） | **忽略**，日志里写 `ignoring` |
| `SIGUSR1` | 重开日志，再通知 worker | 重开日志 |
| `SIGWINCH` | `ngx_noaccept`；**非 daemon 模式直接忽略** | 调试模式下当成 QUIT（`ngx_debug_quit = 1`） |
| `SIGUSR2` | 热升级；若父 pid 已变或已有新二进制在跑则忽略并打 CRIT | 忽略 |
| `SIGCHLD` | `ngx_reap` + 立刻 `get_status()` | — |
| `SIGTERM` | 转发 TERM，超时升级 KILL | 立即退出 |
| `SIGQUIT` | 转发 QUIT | 优雅退出 |

handler 里的写法有讲究：`SA_SIGINFO` 签名、进来先存 `errno`、正文只赋值、末尾恢复 `errno`——全程不做任何可能阻塞或分配内存的操作。运维视角的 TERM/QUIT 选择与优雅退出流程见 [practice](/docs/CS/CN/nginx/practice.md)，完整信号表见枢纽页 [Signal Table](/docs/CS/CN/nginx/nginx.md?id=signal-table)。

## Reload: What the New Cycle Inherits

`SIGHUP` 之后 master 的动作是"先造新的，再换旧的"：

```c
        if (ngx_reconfigure) {
            ngx_reconfigure = 0;

            if (ngx_new_binary) {
                /* 热升级的新 master 还活着：直接补 worker 接回，不走重建 */
                ngx_start_worker_processes(cycle, ccf->worker_processes,
                                           NGX_PROCESS_RESPAWN);
                ngx_start_cache_manager_processes(cycle, 0);
                ngx_noaccepting = 0;

                continue;
            }

            ngx_log_error(NGX_LOG_NOTICE, cycle->log, 0, "reconfiguring");

            cycle = ngx_init_cycle(cycle);
            if (cycle == NULL) {
                cycle = (ngx_cycle_t *) ngx_cycle;    /* 失败：用回旧 cycle */
                continue;
            }

            ngx_cycle = cycle;

            ngx_start_worker_processes(cycle, ccf->worker_processes,
                                       NGX_PROCESS_JUST_RESPAWN);

            /* allow new processes to start */
            ngx_msleep(100);

            ngx_signal_worker_processes(cycle,
                                        ngx_signal_value(NGX_SHUTDOWN_SIGNAL));
        }
```

`ngx_init_cycle()` 失败直接 `continue`，旧 cycle 原封不动——**reload 失败是安全的**。`ngx_msleep(100)` 是给新 worker 起来的缓冲，之后才让旧 worker 收到 `SHUTDOWN`。

关键在于 `ngx_init_cycle()` 内部继承了什么。

**监听 fd**：新 cycle 的每个 `ngx_listening_t` 去旧 cycle 里按地址+端口比对，命中就把 `fd` 搬过来：

```c
                if (ngx_cmp_sockaddr(nls[n].sockaddr, nls[n].socklen,
                                     ls[i].sockaddr, ls[i].socklen, 1)
                    == NGX_OK)
                {
                    nls[n].fd = ls[i].fd;        /* 不 close、不重新 bind */
                    nls[n].previous = &ls[i];    /* 用于摘掉旧 accept 事件 */
                    ls[i].remain = 1;

                    if (ls[i].backlog != nls[n].backlog) {
                        nls[n].listen = 1;       /* 只有 backlog 变了才重新 listen */
                    }
                }
```

`previous` 这个反向指针是让新 cycle 知道自己"接替了谁"，等下要摘掉旧 socket 上挂的 accept 事件；`remain` 标记旧条目已被接管，遍历结束后没被接管的才会被 `close()`。这就是 reload 期间没有端口空窗、也不丢 SYN 的原因（对比那些先 close 再 bind 的实现）。例外是 `listen ... reuseport` 的 socket：多 worker 各持一份，reload 时新 worker 会重新建 socket，那一瞬间排队的 SYN 仍可能丢。

**共享内存**：按"名字 + `tag` + `size`"匹配旧 zone，命中就把地址直接指过去：

```c
            if (shm_zone[i].tag == oshm_zone[n].tag
                && shm_zone[i].shm.size == oshm_zone[n].shm.size)
            {
                shm_zone[i].shm.addr = oshm_zone[n].shm.addr;   /* 复用，不清零 */

                if (shm_zone[i].init(&shm_zone[i], oshm_zone[n].data)
                    != NGX_OK)
                {
                    goto failed;
                }

                goto shm_zone_found;
            }
```

注意它把旧 zone 的 `data` 作为第二个参数传给了模块的 `init()`。所以 `limit_req` / `limit_conn` 的 `init_zone()` 拿到旧 `data` 后只做赋值就返回：

```c
    if (octx) {
        if (ctx->key.value.len != octx->key.value.len
            || ngx_strncmp(ctx->key.value.data, octx->key.value.data,
                           ctx->key.value.len) != 0)
        {
            ngx_log_error(NGX_LOG_EMERG, shm_zone->shm.log, 0,
                          "limit_conn_zone \"%V\" uses the \"%V\" key "
                          "while previously it used the \"%V\" key",
                          &shm_zone->shm.name, &ctx->key.value,
                          &octx->key.value);
            return NGX_ERROR;
        }

        ctx->sh = octx->sh;
        ctx->shpool = octx->shpool;

        return NGX_OK;
    }
```

两条结论，都和流行说法相反：

- **限流计数、连接计数、缓存索引在 reload 后都是保留的**。想清空只能改 `size`（会真正重建），或者重启进程。
- **改了 key 又保留同名同 size 的 zone，会直接起不来**：上面那段 `EMERG` 就是它，`limit_req` 同理。这是"改了限流维度后 reload 失败"的常见原因。

`proxy_cache_path` 的 keys zone 走同一条路径（`ngx_http_file_cache_init()` 里同样先校验 path 与 levels，再 `cache->sh = ocache->sh`），所以 reload 不会让缓存"失效"——文件还在，索引也还在。

## Hot Upgrade: Passing fds Through exec

热升级的本质是让新二进制**继承**监听 fd，而不是重新 bind。

**老 master 侧**：先把所有监听 fd 拼成一个环境变量 `NGINX="6;7;8;"`：

```c
    n = 3;
    env = ngx_set_environment(cycle, &n);
    /* ... */

    p = ngx_cpymem(var, NGINX_VAR "=", sizeof(NGINX_VAR));

    ls = cycle->listening.elts;
    for (i = 0; i < cycle->listening.nelts; i++) {
        if (ls[i].ignore) {
            continue;
        }
        p = ngx_sprintf(p, "%ud;", ls[i].fd);
    }

    *p = '\0';

    env[n++] = var;
```

`NGINX_VAR` 就是字符串 `"NGINX"`（`core/nginx.h`）。`ignore` 的监听口（比如被 `reuseport` 拆走的那份）不传。接着 `rename(pid, pid.oldbin)` 把 pid 文件名让出来，再以 `NGX_PROCESS_DETACHED` 拉起子进程并 `execve()` 新二进制——detached 意味着不建 channel，因为新映像里它没有意义。

**新 master 侧**：启动最早期就把这些 fd 认回来：

```c
    inherited = (u_char *) getenv(NGINX_VAR);

    if (inherited == NULL) {
        return NGX_OK;
    }

    ngx_log_error(NGX_LOG_NOTICE, cycle->log, 0,
                  "using inherited sockets from \"%s\"", inherited);

    for (p = inherited, v = p; *p; p++) {
        if (*p == ':' || *p == ';') {
            s = ngx_atoi(v, p - v);
            /* ... 非法数字则打 EMERG 并 break ... */

            v = p + 1;

            ls = ngx_array_push(&cycle->listening);
            ngx_memzero(ls, sizeof(ngx_listening_t));

            ls->fd = (ngx_socket_t) s;
            ls->inherited = 1;
        }
    }

    ngx_inherited = 1;

    return ngx_set_inherited_sockets(cycle);
```

环境变量里只有数字，所以 `ngx_set_inherited_sockets()` 还要用 `getsockname()` / `getpeername()` 把地址族、地址、端口补回来。之后 `ngx_open_listening_sockets()` 看到 `ls->inherited` 就跳过 `socket/bind/listen`。

因为这一切发生在 `ngx_init_cycle()` **之前**（`main()` 里先 `ngx_add_inherited_sockets()`），新配置解析时就能直接对上这些 fd；两个 master 同时 listen 同一端口，内核把连接分给谁都行，所以升级期间不丢连接。

```shell
kill -USR2 $(cat /run/nginx.pid)          # 1. fork+exec 新二进制，pid 文件改名 .oldbin
                                          #    此刻新旧两套 master+worker 并存
kill -WINCH $(cat /run/nginx.pid.oldbin)  # 2. 旧 master 让其 worker 优雅退出（自己留着）
kill -QUIT  $(cat /run/nginx.pid.oldbin)  # 3. 观察没问题后，退掉旧 master
# 回滚：kill -HUP 旧 master（重新拉起旧 worker）+ kill -QUIT 新 master
```

回滚还依赖 pid 文件，而且有自动兜底：如果新 master 自己挂了，`ngx_reap_children()` 会发现死掉的是 `ngx_new_binary`，于是把 `.oldbin` 改回 `pid`，并在之前 `WINCH` 过（`ngx_noaccepting`）的情况下置 `ngx_restart` 让老 master 重新拉起 worker：

```c
            if (ngx_processes[i].pid == ngx_new_binary) {
                /* ... ngx_rename_file(ccf->oldpid, ccf->pid) ... */

                ngx_new_binary = 0;
                if (ngx_noaccepting) {
                    ngx_restart = 1;
                    ngx_noaccepting = 0;
                }
            }
```

## Single Process Mode

`master_process off` 走另一条循环：一个进程既当 master 又当 worker，`ngx_init_cycle()` 直接在原地重建 cycle，没有 fork、没有 channel、没有 respawn。

```c
    for ( ;; ) {
        ngx_process_events_and_timers(cycle);

        if (ngx_terminate || ngx_quit) {
            for (i = 0; cycle->modules[i]; i++) {
                if (cycle->modules[i]->exit_process) {
                    cycle->modules[i]->exit_process(cycle);
                }
            }
            ngx_master_process_exit(cycle);
        }

        if (ngx_reconfigure) {
            ngx_reconfigure = 0;
            ngx_log_error(NGX_LOG_NOTICE, cycle->log, 0, "reconfiguring");

            cycle = ngx_init_cycle(cycle);
            if (cycle == NULL) {
                cycle = (ngx_cycle_t *) ngx_cycle;
                continue;
            }

            ngx_cycle = cycle;
        }
    }
```

注意它连 `init_process` 都自己调（循环之前），退出时自己跑 `exit_process`——因为这里没有"父进程替它做"的概念。它只适合调试：`Control API` 在这种模式下不可用（启动打 `control API unavailable in single process mode`），`worker_processes` 被视为 1，信号语义退化成 master 那一套。想用 gdb 单步 `ngx_process_events_and_timers()`，这是唯一可行的模式。

## Tuning: Processes and Shutdown

这里只列**与进程、生命周期相关**的参数。协议层、缓存层、TLS 层的参数在各自专题，别混在一起调。

**并发与调度**

| 指令 | 建议 | 依据（上文机制） |
| :-- | :-- | :-- |
| `worker_processes` | `auto`，容器里按 limit 显式写 | `auto` 取的是 `sysconf(_SC_NPROCESSORS_ONLN)`，**不读 cgroup 的 CPU 配额**；`--cpus=2` 的容器里 `auto` 可能起出十几个 worker，只会多出上下文切换 |
| `worker_cpu_affinity` | `auto` | 把每个 worker 绑到固定核，减少迁移；worker 数超过物理核时别绑 |
| `worker_connections` | 1024–4096 | 反代场景 1 个下游连接要 2 个 connection，实际上限是 `worker_processes × worker_connections ÷ 2` |
| `worker_rlimit_nofile` | ≥ `worker_connections × 2 + 128` | 不够时不是 OOM，而是 `accept4() failed (24: Too many open files)`，nginx 会主动暂停 accept |
| `listen ... reuseport` | 多 worker 高并发时开 | 内核哈希分流，不需要 accept_mutex；代价是 reload 时新 worker 要重建 socket |
| `accept_mutex` | `off`（1.11.3 起默认） | 开着会让 worker 轮流抢锁，`reuseport` 场景下更是纯损耗 |

**生命周期与退出**

| 指令 | 建议 | 依据 |
| :-- | :-- | :-- |
| `worker_shutdown_timeout` | 20s–30s | 旧 worker 唯一的硬上限；**必须小于编排系统的 `terminationGracePeriodSeconds`**，否则 KILL 会正好砍在写响应上 |
| `keepalive_timeout` | 别为了省握手设得过长 | 长连接会拖住旧 worker，让它迟迟过不了 `ngx_event_no_timers_left()` |
| `worker_rlimit_core` + `working_directory` | 按需设，别留默认 | `setuid()` 之后要靠 `PR_SET_DUMPABLE` 才能 dump；路径基于 `working_directory` |
| `worker_priority` | `0` | 这一步发生在 `setuid()` 之前，负值确实能设上，但会跟业务抢 CPU |
| `master_process` | `on` | `off` 只用于 gdb 单步，Control API 在该模式下不可用 |
| `daemon` | 容器里 `off` | 前台运行才能拿到退出码与信号 |
| `pid` | 目录必须可写 | 热升级要在同目录写 `.oldbin`，只读根文件系统会直接失败 |
| `worker_aio_requests` | 32 起，按文件 IO 压力加 | `aio on` + epoll 的原生 AIO 时，单个 worker 的在途 IO 上限；走 `aio threads` 时不看它 |

三条经验：

1. **先算 fd，再谈并发**：`worker_processes × (worker_connections × 2 + 日志/上游/临时文件)` 必须塞进 `RLIMIT_NOFILE`，systemd 的 `LimitNOFILE` 与 nginx 指令要一起改。
2. **发布窗口的稳定性由 `worker_shutdown_timeout` 决定**，不由 `worker_connections` 决定。设 0（不限）等于把决定权交给最慢的那个长连接。
3. 压测前先确认 worker 数与分流方式匹配，不同姿势的数值不能互相引用（方法见 [benchmark](/docs/CS/CN/nginx/benchmark.md)）。

## Reading Process State

| 想知道什么 | 看哪里 |
| :-- | :-- |
| 谁是 master、谁是 worker | `ps -o pid,ppid,stat,cmd -C nginx`，worker 的 ppid 就是 master |
| reload 是否收敛 | `pgrep -c -f "nginx: worker"` 持续大于 `worker_processes`，说明旧 worker 被长连接钉住 |
| 谁在 listen | `ss -ltnp`：**master** 持有监听 fd，worker 只是继承 |
| channel 长什么样 | `ls -l /proc/<worker>/fd`，能见到一对 `socket:[...]` |
| 优雅退出卡在哪 | 日志 `gracefully shutting down` 之后没有 `exit`：还有定时器；必要时配 `worker_shutdown_timeout` |
| 崩过没有 | `exited on signal 11 (core dumped)`，再看 `worker_rlimit_core` 与 `working_directory` |
| 是否陷入重启循环 | `exited with fatal code 2` 表示模块初始化失败、已停止重拉；若在刷 `start worker process` 则是别的原因 |

## Production Incidents

线上的进程类问题有个共同点：**症状都在业务侧（5xx、超时、延迟尖刺），证据都在 master 的日志与进程表里**。下面十条按"现象 → 先看什么 → 机制 → 处置"排，机制都能在上文找到出处。

| 现象 | 先看什么 | 机制 | 处置 |
| :-- | :-- | :-- | :-- |
| reload 后 worker 数不收敛、RSS 近翻倍 | `pgrep -c -f "nginx: worker"`；旧进程的 cmd 是 `worker process is shutting down` | 旧 worker 卡在 `ngx_exiting`，等 `ngx_event_no_timers_left()`；长连接与长定时器都算 | 配 `worker_shutdown_timeout`（小于宽限期）；缩短 `keepalive_timeout`；必要时先摘流再 reload |
| 日志不停刷 `start worker process`，服务时好时坏 | `exited on signal 11 (core dumped)` / `exited with code 139` | reap 在无条件下重拉，崩一次补一个，表现为"一直有新 worker" | 先拿到 coredump（`worker_rlimit_core` + `working_directory`），或上 `--with-debug` 复现；**别用定时重启掩盖** |
| 只剩一部分 worker，日志有 `exited with fatal code 2 and cannot be respawned` | 同一时刻的 `EMERG` 行（谁 `init_process` 失败） | `exit(2)` 是"再拉也是同样结果"的约定，master 故意把 `respawn` 清 0 | 修那条 EMERG 对应的配置/模块；此时服务能力已降级，应立即回滚配置 |
| 发布瞬间 499/502 尖刺，几秒后恢复 | `reconfiguring` 与 `start worker process` 的时间点 | `ngx_msleep(100)` 的交接窗口；`reuseport` 下新 socket 重建，排队的 SYN 可能丢 | 先在下游摘流再 reload；`reuseport` 场景接受这 100–200ms 抖动，别当故障追 |
| `accept4() failed (24: Too many open files)` | `worker_rlimit_nofile` 与 `worker_connections` | fd 预算不够，nginx 主动暂停 accept 一段时间 | 同时改 nginx 指令与 systemd `LimitNOFILE`；检查 `worker_processes` 是否被容器放大了 |
| `kill -TERM` 后 1 秒才退 | 日志里 `signal 15 (SIGTERM) received` 之后的空窗 | `delay` 从 50ms 翻倍到 >1000ms 才改发 SIGKILL | 这是设计行为；若 1 秒后仍不退且 KILL 无效，看 `ps -o stat` 是否 `D` 状态（NFS/磁盘） |
| `kill -USR2` 没反应 | `the changing binary signal is ignored` 这行 CRIT | `getppid() != ngx_parent || ngx_new_binary > 0` 的保护 | 检查 `nginx.pid` 与 `nginx.pid.oldbin`；先 QUIT 掉残留的新 master 再重试 |
| 日志出现 `shared memory zone "xxx" was locked by 1234` | 1234 这个 pid 之前是否崩过 | `ngx_unlock_mutexes()` 替死进程强制解锁，并用 ALERT 留证 | 锁已经被释放，服务会恢复；但这是**崩溃证据**，要顺着 signal/exit 日志查 1234 为什么死 |
| worker 退出时打 `*1234 open socket #17 left in connection 42` | 对应模块的 `exit_process` 实现 | 退出前的泄漏扫描，框架连接（accept/channel/resolver/quic）已排除 | 基本可锁定模块泄漏，第三方模块优先排查；配置问题不会产生这条 |
| reload 后"限流好像不生效"，或 reload 直接失败 | 是否改了 zone 的 `key` 或 `size` | 同名同大小 zone 复用旧内存；key 变了会 `EMERG` 拒绝启动 | 见 [Reload](#reload-what-the-new-cycle-inherits)：计数不会清零，先确认自己改了什么 |

两个最容易被误判的点：

- **"reload 之后内存翻倍"不等于泄漏**：新旧 worker 并存期间内存本来就是两份，RSS 要等旧 worker 退出后才回落。真正该看的是旧 worker 的**存活时间**，不是峰值。
- **ALERT 级日志都值得看一眼，但它们的性质不同**：`fatal code 2` 是"决定"，`locked by` 与 `open socket` 是"事故残留"，`exited on signal 11` 才是"事故本身"。先按这个顺序读，能少走很多弯路。

排查顺序建议固定成三步：**worker 数是否收敛 → 有没有退出/致命日志 → 最后才怀疑业务代码或上游**。绝大多数进程类故障在前两步就能定性。

## References

1. [nginx 源码：src/os/unix/ngx_process_cycle.c、ngx_process.c、ngx_channel.c、src/core/nginx.c、ngx_cycle.c](https://nginx.org/download/nginx-1.31.11.tar.gz)
2. [Module ngx_core_module — master_process / worker_processes / worker_shutdown_timeout / daemon / pid](https://nginx.org/en/docs/ngx_core_module.html#master_process)
3. [Module ngx_http_limit_req_module — 共享内存 zone 的复用与重建条件](https://nginx.org/en/docs/http/ngx_http_limit_req_module.html#limit_req_zone)
4. [Module ngx_http_limit_conn_module](https://nginx.org/en/docs/http/ngx_http_limit_conn_module.html)
5. [NGINX Development Guide — Processes、Cycle](https://nginx.org/en/docs/dev/development_guide.html)
6. [Inside NGINX: How We Designed for Performance & Scale](https://www.nginx.com/blog/inside-nginx-how-we-designed-for-performance-scale/)
7. [Debugging nginx with the debug log — 进程启动/退出的调试日志](https://nginx.org/en/docs/debugging_log.html)
