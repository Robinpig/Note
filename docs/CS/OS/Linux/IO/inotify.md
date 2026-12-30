## Introduction

版本基线 **v7.2.7**。

`inotify` 是 Linux 2.6.13 引入的文件系统事件通知子系统，让用户态以 `read(2)` 从 fd 拉取"某目录/文件发生了什么"的结构化事件。它是 `WatchService` 在 Linux 上的**真实后端**——JDK 25 的 `LinuxWatchService` 正是 `inotify_init1` + `inotify_add_watch` + 一个 `Poller` 线程 `read` 事件队列（见 [WatchService (inotify)](/docs/CS/Java/JDK/IO/WatchService.md)）。

内核侧 inotify 本身不是一个独立子系统，而是 **fsnotify 框架**的一个用户态后端：`inotify_user.c` 顶部注释明确写着 "inotify was largely rewritten to make use of the fsnotify infrastructure"。理解 inotify 必须同时看两层：

- **用户态接口层** `fs/notify/inotify/inotify_user.c`：系统调用、watch 生命周期、事件队列与交付；
- **事件注入层** `fs/notify/inotify/inotify_fsnotify.c`：把 VFS 各处的 fsnotify 钩子翻译成 inotify 事件并入队（含合并逻辑）；
- **公共底座** `fs/notify/fsnotify.c`、`mark.c`、`group.c`、`notification.c`：钩子分发、mark 挂载与组队列，inotify 与 fanotify 共用。

一句话主线：**VFS 在关键路径上调 fsnotify 钩子 → 挂在 inode 上的 mark 回调把操作翻译成事件 → 事件进入该 group 的链表队列（相邻同事件合并，满了转成一个 overflow 事件）→ 队列非空让 fd 可读 → 用户 `read` 把事件一个个拷出去。**

<div style="text-align: center;">

![inotify：fsnotify 钩子、事件队列与 read 交付](../img/linux-inotify.svg)

</div>

<p style="text-align: center;">图 1. inotify：fsnotify 钩子、事件队列与 read 交付：左侧是 group/mark/wd 的注册结构，中间是 VFS 钩子到事件对象的触发链，右侧是队列合并、溢出与 read 语义；底部是使用与排障要点。</p>

## Syscall Surface

四个系统调用都在 `inotify_user.c`：

| 系统调用 | 作用 |
| :-- | :-- |
| `inotify_init1(flags)` | 建一个 `fsnotify_group` + 返回匿名 fd；`IN_CLOEXEC`/`IN_NONBLOCK` 在此设 |
| `inotify_init` | `inotify_init1(0)` 的薄包装 |
| `inotify_add_watch(fd, path, mask)` | 在目标 inode 上挂一个 `inotify_inode_mark`，返回 wd；同一 inode 重复调用等于更新 mask |
| `inotify_rm_watch(fd, wd)` | 通过 wd 找回 mark 并摘除，会触发 `IN_IGNORED` |

内核结构的三层对应关系：

- `struct fsnotify_group`：一次 `inotify_init1` 的全部状态。inotify 私有数据 `inotify_data` 里有 `idr`（wd → mark 的映射）、`idr_lock`、`ucounts`（记账）；`group->memcg` 在建组时记录**创建进程的 memcg**，之后事件分配都记到它头上，而不是记到触发事件的那个进程身上。这样"被监控目标跑了什么"不会让监控者的内存账跑偏，也避免目标 memcg 被事件分配拖到 OOM。
- `struct inotify_inode_mark`：内嵌 `struct fsnotify_mark fsn_mark` + 整型 `wd`。它把"用户视角的 wd"和"内核视角的 inode 关注点"绑在一起，从 `kmem_cache`（`inotify_inode_mark_cachep`）分配。
- `wd` 由 **`idr_alloc_cyclic`** 在 group 私有 idr 里循环分配（从 1 开始，跳过正在使用的），所以 wd 在单个 fd 的生命周期内唯一，但**不同 fd 之间或摘除复用后可能相同**——应用不能跨 fd 拿 wd 当 inode 标识。

```c
// fs/notify/inotify/inotify_user.c（节选）
SYSCALL_DEFINE3(inotify_add_watch, int, fd, const char __user *, pathname,
                u32, arg)
{
    struct fsnotify_group *group;
    struct inode *inode;
    struct path path;
    // ... 解析 pathname 得到 inode，检查权限 ...
    ret = inotify_update_watch(group, inode, inotify_arg_to_mask(inode, arg));
    // 返回 wd（idr 分配的整型句柄）
}
```

`inotify_update_watch()` 先在 `fsnotify_group_lock` 下尝试更新该 inode 上已有 mark 的 mask（`inotify_update_existing_watch`），找不到才走 `inotify_new_watch()` 新建：分配 mark → 进 idr → `inc_inotify_watches()` 检查用户配额 → `fsnotify_add_inode_mark_locked()` 挂到 inode 的 mark connector。任何一步失败都会回滚 idr 与计数，并返回 `-ENOMEM`/`-ENOSPC`/`-EMFILE`。

mask 并非原样使用：`inotify_arg_to_mask()` 会按 inode 类型补位（目录自动带上 `IN_ONLYDIR` 语义检查等）、并拒绝 `IN_DONT_FOLLOW` 等标志的组合；请求了 `IN_ONESHOT` 时会在 mark flags 里置 `FSNOTIFY_MARK_FLAG_IN_ONESHOT`，事件报告后由 `inotify_handle_inode_event()` 自动 `fsnotify_destroy_mark()` 摘除。

## fsnotify Framework

inotify 的"事件来自哪里"完全依赖 VFS 在关键路径上埋的 fsnotify 钩子（`fsnotify_create` / `fsnotify_unlink` / `fsnotify_modify` / `fsnotify_move` 等，散落在 `fs/namei.c`、`fs/open.c`、`mm/filemap.c`）。当 VFS 完成一个会触发通知的操作时，它把事件交给 `fsnotify()` 分发：按 inode 找到挂在上面的 `fsnotify_mark_connector`，遍历其中每个 `fsnotify_mark`，调用其所属 group 的 `ops->handle_inode_event`（对 inotify 即 `inotify_handle_inode_event`）。

inotify 后端注册的回调在 `inotify_fsnotify.c`：

- `inotify_handle_inode_event(...)`：把 fsnotify 事件（`FS_MODIFY` / `FS_ATTRIB` / `FS_CREATE` / `FS_DELETE` / `FS_MOVE` …）翻译成 inotify 的 `IN_*` 语义，构造 `inotify_event_info`，再 `fsnotify_add_event(group, fsn_event, inotify_merge)` 入队；
- mask 数值 **1:1 对齐**，源码用 `BUILD_BUG_ON` 强约束：`IN_MODIFY != FS_MODIFY`、`IN_Q_OVERFLOW != FS_Q_OVERFLOW` 都会编译失败——这就是为什么用户态 `struct inotify_event.mask` 可以直接和 `IN_*` 常量按位与；
- 事件对象里保存 `event->mask`（原始 fsnotify mask）、`wd`、`sync_cookie`、`name_len` 与变长尾部 `name`（目录项变更时是被改文件名，只含**基名**不含目录）。事件分配失败时并不会悄悄丢：`inotify_handle_inode_event()` 调 `fsnotify_queue_overflow(group)` 让用户态知道"丢事件了"。

> 在 `IN_MOVE_SELF` / `IN_DELETE_SELF` 上，v7.2 的 inotify 路径会显式清掉 `IN_ISDIR` 位（注释说 fanotify 报、inotify 历史上没报，为兼容保留），所以别指望在这两个事件上靠 `IN_ISDIR` 判断目标类型。

## Event Queue and Delivery

group 持有一条**内核侧事件队列**（`notification_list` + `notification_lock`，元素是 `fsnotify_event` 的链表节点）。入队走 `fsnotify_insert_event()`，逻辑顺序是：

1. **加锁后看是否溢出**：若 `group->q_len >= group->max_events`（inotify 建组时取 `fs.inotify.max_queued_events`，默认 16384），本次事件不进队，改为尝试排入 `group->overflow_event`；
2. **合并**：队列非空且提供了 merge 回调时，调 `inotify_merge()`，返回非 0 表示新事件被合并掉、不入队；
3. **入队**：`list_add_tail(&event->list, &group->notification_list)`，`q_len++`，然后 `wake_up(&group->notification_waitq)` 并 `kill_fasync(...SIGIO...)`（若用户设了 `FASYNC`）。

`inotify_read()` 的交付语义（读源码前很容易想当然）：

- 用 `DEFINE_WAIT_FUNC` 挂到 `notification_waitq` 上，循环里每次在锁内 `get_one_event(group, count)` 取**一个**完整事件（不够容纳该事件则返回 `-EINVAL`，因为一次 `read` 不能把事件拆两半）；
- 拷到用户缓冲（`copy_event_to_user`：先拷固定 `struct inotify_event`，再拷 name 并**用 0 补齐到 `sizeof(struct inotify_event)` 的整数倍**，`event->len` 给的是补齐后的长度）；拷完 `fsnotify_destroy_event()` 释放；
- **拿到第一个事件后不会等更多**：只要本轮已经拷出了至少一个事件，下次 `get_one_event` 为空就 `break` 返回已拷字节数；只有一开始队列为空时才会睡眠（阻塞 fd）或返回 `-EAGAIN`（`O_NONBLOCK`）；
- 因此一次 `read` 可能返回 1 个也可能返回很多个事件，应用必须按 `struct inotify_event` 逐条解析（`sizeof + event->len` 前进）。Java/Go 库通常配一个足够大的缓冲（JDK 用 8 KB 堆外缓冲）来摊薄系统调用。

`inotify_poll` 在队列非空时返回 `EPOLLIN | EPOLLRDNORM`——**inotify 的"异步"完全建立在"fd 可读"上，与 epoll 同构**；JDK 后台 `Poller` 的 `poll(ifd, ...)` 就是等这个可读信号（见 [epoll](/docs/CS/OS/Linux/IO/epoll.md)）。注意 `fsnotify_insert_event()` 的唤醒发生在入队后，与 `read` 消费之间由 `notification_lock` 串行；`fsnotify_insert_event` 返回 2 表示"没入队（溢出或 group 关闭）"，inotify 侧会释放事件对象。

### Overflow and Coalescing Details

- **溢出不是丢消息后一声不响**：`inotify_new_group()` 预先分配好一个 `mask = FS_Q_OVERFLOW`、`wd = -1` 的 `overflow_event`。`fsnotify_insert_event()` 在溢出时如果发现该事件**已经在队列里**（`!list_empty(&overflow_event->list)`），就不再重复入队——所以用户最多同时看到一条 `IN_Q_OVERFLOW`，它只表示"从这个点起可能丢了事件"，**不能**据此推断丢了多少或丢了哪些。
- **合并只比较队尾**：`inotify_merge` 取出 `list->prev`（最后入队的那个事件），由 `event_compare()` 判断 `wd`、`mask`、`name_len` 都相同且名字一致才合并。所以只有**相邻入队的同事件**被去重；`IN_MODIFY` 后面夹了一个 `IN_ATTRIB` 再来 `IN_MODIFY`，两条 `IN_MODIFY` 都会保留。这正是"连续 `write` 只有一条 `IN_MODIFY`"的根因，也解释了为什么应用不能把事件数当操作数。
- **同一 fd 多 watch 共享一个队列**：合并看的是整个 group 队列的队尾，所以两个不同 wd 的事件不会互相合并（wd 不同）；但同一 inode 的多个目录不同文件的事件都进同一条队列，队尾语义依旧成立。
- **inode 消失**：被监视的 inode 被删除、或其所在文件系统被卸载时，`fsnotify` 触发 `IN_IGNORED` 并回收 mark、从 idr 摘掉 wd，后续对该 wd 的 `rm_watch` 返回 `-EINVAL`；挂载点卸载时，inotify 不会给出每个文件的单独删除，只有 `IN_UNMOUNT` + `IN_IGNORED`。
- **不递归**：watch 挂在**单个 inode** 上，目录的 watch 只报告该目录自身的目录项变更（子文件创建/删除/重命名），不会自动覆盖新建的子目录内容；要监视整棵树，必须自己为每个子目录 `add_watch`，在 `IN_CREATE|IN_ISDIR` 时补挂——并且要接受"补挂完成之前新目录里已经发生的写入可能漏掉"的竞态，完整方案通常是先 `add_watch` 再扫描目录，或依赖上层周期全量对账。

## Comparing fsnotify Backends

fsnotify 框架下有三个面向用户态的后端，定位不同：

| 后端 | 关注对象 | 能力 | 典型用途 |
| :-- | :-- | :-- | :-- |
| dnotify | 目录 fd（`fcntl` 信号） | 老接口，事件粗、用信号通知 | 历史遗留，几乎不用 |
| inotify | 单个 inode | 细粒度 `IN_*` 事件、只读通知 | 文件同步、构建工具、JDK `WatchService` |
| fanotify | 挂载/inode，支持目录树 | 文件句柄（FID）报告、**权限事件**（可阻塞拦截）、可配忽略 mask | 杀毒/EDR、审计、容器镜像扫描 |

fanotify 需要 `CAP_SYS_ADMIN` 才能打开权限类事件（`FAN_OPEN_PERM` 等），支持 `FAN_MARK_MOUNT` / `FAN_MARK_FILESYSTEM` 做挂载级或整文件系统级监控，并且有 `FID` 模式：事件里带 `fsid` + inode 号 + 生成号而**不带路径**，避免大目录树被重命名/挂载穿透时路径不可靠，代价是用户态要用 `open_by_handle_at()` 还原文件（需要相应权限）。选择口径：**应用级、单目录/单文件、只想知道变了什么 → inotify；需要拦在访问发生前、或要监控整个挂载 → fanotify。**

## Limits, Tuning and Failure Modes

三个 sysctl 都在 `/proc/sys/fs/inotify/`：

| 参数 | 限制什么 | 超限表现 |
| :-- | :-- | :-- |
| `max_user_instances` | 每个用户（按 user namespace 的 ucount 记账）能同时打开的 inotify 实例（group/fd）数 | `inotify_init1` 返回 `-EMFILE` |
| `max_user_watches` | 每个用户所有实例的 watch 总数，每个 watch 还要按 inode 数量折算（内核用 `ucount` 按 inode 表规模估算成本） | `inotify_add_watch` 返回 `-ENOSPC` |
| `max_queued_events` | **每个 group** 的事件队列长度 | 旧事件保留，新事件被丢弃并转成一条 `IN_Q_OVERFLOW` |

容易踩的坑：

- **容器里撞限**：ucount 记账归属到进程所在 user namespace 的创建者，但 `max_user_watches` 默认值（按物理内存比例）是按整机算的；大量容器共享宿主机用户/namespace 时会互相挤占，K8s 里常见 "too many open files in system" 的假象其实是 `ENOSPC` from inotify。对应调大 `fs.inotify.max_user_watches` 或在应用侧合并 watch（只盯父目录 + 按事件过滤）。
- **事件队列在慢消费者下堆积**：`read` 不及时或业务事件风暴（如临时文件反复创建删除）会先撞 `max_queued_events`，之后只来一条 `IN_Q_OVERFLOW`。处理策略是收到 overflow 就做全量扫描重建状态，而不是重试 `read`。
- **`IN_ONESHOT` 后 wd 失效**：一次性 watch 触发后内核会摘掉 mark，旧 wd 收到 `IN_IGNORED`，需要重新 `add_watch`。
- **`close(fd)` 销毁整个 group**：所有 watch 与队列里的事件一起释放；多模块共存时不要共用 fd 后随意 close。
- **`IN_NONBLOCK` 与 `EAGAIN`**：非阻塞 fd 没事件时返回 `-EAGAIN`，用 epoll 时应注册 `EPOLLIN` 并在可读时循环 `read` 到 `EAGAIN`。

## JDK Mapping

inotify 的 `IN_*` 到 JDK `StandardWatchEventKinds` 的映射（由 `LinuxWatchService` 解码，注意**合并语义**与 `IN_ISDIR` 修饰位）：

| inotify mask（内核） | JDK `WatchEvent.Kind` | 说明 |
| :-- | :-- | :-- |
| `IN_MODIFY` \| `IN_ATTRIB` | `ENTRY_MODIFY` | 二者都映射到"修改"，且会被合并 |
| `IN_CREATE` | `ENTRY_CREATE` | 新建文件/子目录 |
| `IN_DELETE` | `ENTRY_DELETE` | 删除文件/子目录 |
| `IN_MOVED_FROM` | `ENTRY_DELETE` | 移出（与 `IN_MOVED_TO` 共享 cookie 可识别同源移动） |
| `IN_MOVED_TO` | `ENTRY_CREATE` | 移入 |
| `IN_IGNORED` | key 失效 | watch 被 rm 或底层 inode 销毁 |
| `IN_Q_OVERFLOW` | `OVERFLOW` | 队列溢出，需全量重扫 |
| `IN_ISDIR` | — | 修饰位，标记事件目标是目录 |

Java 侧的额外限制：`WatchService` 同样**不递归**、只报告事件不保证顺序与不丢；注册多个目录靠多个 `WatchKey`；JDK 的 `Poller` 线程阻塞在原生 `read` 上，大量 `WatchService` 实例（每个一个 fd + 一个线程）会同时消耗线程与 `max_user_instances`，服务端应共享实例或改用更底层的 fanotify/轮询方案。

## Observability and Troubleshooting

```shell
# 当前限制与使用量
cat /proc/sys/fs/inotify/{max_user_instances,max_user_watches,max_queued_events}
cat /proc/sys/fs/inotify/max_queued_events

# 某个 inotify fd 的排队信息（queue 深度、事件 mask、ignored mask）
ls -l /proc/<pid>/fd | grep anon_inode:inotify
cat /proc/<pid>/fdinfo/<ifd>

# 看内核实际触发了哪些 fsnotify 钩子 / 追踪 inotify 系统调用
strace -f -e trace=inotify_init1,inotify_add_watch,inotify_rm_watch -p <pid>
```

`/proc/<pid>/fdinfo/<ifd>` 里的 `inotify wd:... ino:... sdev:... mask:... ignored_mask:... fhandle-bytes:...` 是排查"到底挂在哪、mask 对不对、为什么没有事件"的最直接证据：`ino` 是监视的 inode 号、`mask` 是 hex 的监听 mask、`ignored_mask` 是忽略的事件掩码；`fhandle-*` 出现说明该 watch 带文件句柄信息（`IN_EXCL_UNLINK` 等场景相关）。若这里没有对应 wd，应用以为挂了其实没挂成功；若 `max_queued_events` 打满，fdinfo 里也能看到排队积压。

| 症状 | 常见原因 | 处置 |
| :-- | :-- | :-- |
| `inotify_add_watch` 返回 `ENOSPC` | 用户 watch 配额耗尽（含容器其他进程/其他 namespace 记账） | 查 `max_user_watches` 与 `/proc/*/fdinfo/*`，合并 watch 或调大上限 |
| `inotify_init1` 返回 `EMFILE` | 实例数达到 `max_user_instances` | 复用单个 fd，避免每模块一个 WatchService |
| 写入 100 次只收到 1 次 `IN_MODIFY` | 正常合并：队尾同 wd/mask/name 事件被 `inotify_merge` 吞掉 | 按"状态变了"处理而不是按次数计数，或读取内容自己判重 |
| 收到 `IN_Q_OVERFLOW` | 事件产生速度超过消费速度 | 全量重扫目录，增大 `max_queued_events` 或提高消费吞吐 |
| 新建子目录里的文件没事件 | watch 不递归 | 监听 `IN_CREATE|IN_ISDIR` 动态补挂（或改用 fanotify 挂载级） |
| 重命名目录后路径全错 | 事件里的 `name` 只是基名；目录自身 `IN_MOVE_SELF` | 维护目录 inode/路径映射，或采用 fanotify FID 模式 |
| 容器内 inotify 失效、宿主机正常 | 共享 user namespace 的 ucount 记账与上限 | 调宿主机 sysctl 或给容器独立 user namespace |

## Links

- [WatchService (inotify)](/docs/CS/Java/JDK/IO/WatchService.md)
- [epoll](/docs/CS/OS/Linux/IO/epoll.md)
- [io_uring](/docs/CS/OS/Linux/IO/io_uring.md)
- [File System (VFS)](/docs/CS/OS/Linux/fs/fs.md)
- [aio (libaio)](/docs/CS/OS/Linux/IO/aio.md)
- [fanotify 与 fsnotify 源码](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/fs/notify)

## References

- Linux 7.2.7 source: `fs/notify/inotify/inotify_user.c`、`inotify_fsnotify.c`、`fs/notify/notification.c`、`mark.c`、`group.c`
- Linux man-pages: `inotify(7)`, `inotify_init(2)`, `inotify_add_watch(2)`
- `inotify(7)` 手册：[man7.org](https://man7.org/linux/man-pages/man7/inotify.7.html)