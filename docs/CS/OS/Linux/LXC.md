## Introduction

LXC 是**用户态**的容器运行时：它本身不在内核里，而是把内核已有原语拼成一个可管理的"系统容器"——里面跑完整的 init、服务、用户态环境，而不是只跑一个应用进程。现代容器生态里，Docker/containerd 走 OCI 规范、由 runc 创建容器；LXC 也采用同一套内核机制，只是定位更偏"轻量虚拟机"式的系统容器。

LXC 使用的内核能力可以归成六类：

- **namespace**：`ipc`、`uts`、`mount`、`pid`、`network`、`user`，以及可选的 `cgroup`、`time`；
- **rootfs**：用 `pivot_root` 切换到容器根，配合 mount namespace 隐藏宿主文件系统；
- **cgroup v2**：给容器目录挂资源控制器，限制 CPU、内存、PIDs、I/O 等；
- **capability**：清空宿主机特权，只保留容器内部需要的 capability；
- **seccomp**：限制容器内可见的 syscall；
- **LSM**：AppArmor 或 SELinux profile 约束文件、网络与信号访问。

这些原语的内部实现分别在 [namespace](/docs/CS/OS/Linux/namespace.md)、[cgroup](/docs/CS/OS/Linux/cgroup/README.md)、[capabilities-seccomp](/docs/CS/OS/Linux/Security/capabilities-seccomp.md)、[LSM](/docs/CS/OS/Linux/Security/LSM.md)；本页只讲 LXC/runc 这一层如何按顺序使用它们。

## Minimal Container Sequence

下面是一段"最小容器"伪代码，按 Linux 7.2.7 的接口把顺序写清楚。关键点是 **user namespace 的 uid_map 必须先由父进程写好，子进程才能以"容器内 root"做挂载**：

```c
/* 父进程：准备 namespace、pidfd 与同步管道 */
struct clone_args args = {
    .flags = CLONE_NEWUSER | CLONE_NEWPID | CLONE_NEWNS |
             CLONE_NEWNET  | CLONE_NEWIPC | CLONE_NEWUTS |
             CLONE_PIDFD,
    .pidfd = (uintptr_t)&pidfd,
    .exit_signal = SIGCHLD,
};
pid_t pid = syscall(SYS_clone3, &args, sizeof(args));
/* 也可加 CLONE_NNP 原子设置 no_new_privs，或加 CLONE_INTO_CGROUP
   并填 .cgroup = cgroup_fd；7.2.7 的 AUTOKILL/AUTOREAP/空 mntns 见正文 */

/* 父进程：写映射，再通过管道放行子进程 */
write_proc(pid, "uid_map", "0 1000 1");
write_proc(pid, "gid_map", "0 1000 1");
write_file("/proc/" + pid + "/setgroups", "deny");
write_file("/sys/fs/cgroup/container/cgroup.procs", pid); /* 或 CLONE_INTO_CGROUP */
close(sync_pipe[1]);

/* 子进程：等父进程写完映射后，建立自己的挂载树 */
read(sync_pipe[0], &c, 1);
mount(NULL, "/", NULL, MS_REC | MS_PRIVATE, NULL);      /* 先断开传播 */
mount("proc", "/proc", "proc", 0, NULL);                  /* 看到自己的 pid 视图 */
pivot_root("/rootfs", "/rootfs/.oldroot");
chdir("/");
umount2("/.oldroot", MNT_DETACH);
execve("/sbin/init", argv, envp);                         /* 成为容器 PID 1 */
```

几个容易写错的顺序：

1. **先 `MS_PRIVATE` 再挂载**：如果宿主机根挂载是 shared，容器里的挂载会沿 peer group 传播到宿主；
2. **`mount("proc")` 要在 pivot_root 前或后都可以，但必须在 PID namespace 生效之后**：`clone(CLONE_NEWPID)` 的直接子进程一出生就在新 PID namespace 里，通常是容器内 PID 1；如果走 `unshare(CLONE_NEWPID)`，当前进程仍留在旧 namespace，必须再 `fork()` 一次，子进程才会看到"容器内 PID 是 1"；
3. **`pivot_root` 要求 `new_root` 是挂载点**：容器 rootfs 必须先 `mount`（overlayfs 或 bind mount）成挂载点，不能只是普通目录；
4. **`chdir("/")` 与卸载旧根**：pivot_root 之后 `/` 已指向新根，但旧根仍挂在 `put_old`，不卸载就可能一直持有；`chdir` 避免 cwd 指向旧根造成卸载失败；
5. **`execve` 之后成为容器 PID 1**：它必须 `waitpid(-1, ...)` 回收孤儿，否则僵尸堆积；如果 PID 1 退出，内核会杀掉该 PID namespace 内所有进程。

## Rootfs and Mount Propagation

LXC 的 rootfs 通常是：

- **overlayfs**：`lowerdir` 指向只读镜像层，`upperdir` 是可写层，`workdir` 是 overlay 工作目录；第一次写文件触发 copy-up，删除文件生成 whiteout；
- **bind mount + 只读挂载**：把宿主目录挂进容器，按需要设 `MS_RDONLY`、`nosuid`、`noexec`、`nodev`；
- **pivot_root 到容器根**：`pivot_root(new_root, put_old)` 将旧根移到 `put_old`，随后 `chdir("/")` + `umount2(put_old, MNT_DETACH)`。

`chroot()` 不是安全边界：它只改 `fs->root`，拥有 `CAP_SYS_CHROOT` 的进程可以用 `chdir("..")` 或已打开的旧目录 fd 逃逸；容器必须用 mount namespace + `pivot_root`。挂载传播的四种模式（shared / slave / private / unbindable）与 7.2.7 的 `change_mnt_propagation()` 见 [namespace](/docs/CS/OS/Linux/namespace.md)。

实践建议：

- 容器内默认不要挂载 `/sys` 全量，按需挂 `sysfs` 子集或只读；
- `/proc` 要配合 PID namespace 使用，否则 `ps` 看到的是宿主进程；
- `/dev` 用最小设备集，避免把宿主块设备直接绑进容器；
- 对容器 rootfs 设 `MS_NOSUID | MS_NODEV | MS_NOEXEC`（workdir 与可执行目录按需放宽）。

## Resource Control with cgroup v2

旧 LXC 示例里的 `/sys/fs/cgroup/cpu/tasks`、`memory.limit_in_bytes` 是 **cgroup v1** 语法；在 cgroup v2 下应改成单层级树与统一文件名：

```bash
# 宿主机：创建容器 cgroup，打开需要委派的控制器
mkdir -p /sys/fs/cgroup/container
echo "+cpu +memory +pids +io" > /sys/fs/cgroup/container/cgroup.subtree_control

# 创建子目录并设限额
mkdir -p /sys/fs/cgroup/container/demo
echo "50000 100000" > /sys/fs/cgroup/container/demo/cpu.max        # 50ms / 100ms
echo "1G"          > /sys/fs/cgroup/container/demo/memory.max
echo "64"          > /sys/fs/cgroup/container/demo/pids.max
echo "8:0 rbps=104857600" > /sys/fs/cgroup/container/demo/io.max

# 把进程放进叶子 cgroup
echo $$ > /sys/fs/cgroup/container/demo/cgroup.procs
```

要点：

- **控制器开关在父目录的 `cgroup.subtree_control`**：只打开 `+cpu` 后，子目录才会出现 `cpu.max`；子目录自己的 `cgroup.controllers` 显示"可用"而不是"已启用"；
- **no-internal-process**：v2 默认不允许"非根 cgroup 同时有子目录和进程"；容器目录通常作为叶子，把进程放进去，若要再分子容器，则父目录不能直接放进程；
- **叶子目录的进程迁移**：写 `cgroup.procs` 迁移整个线程组，写 `cgroup.threads` 迁移单线程；7.2.7 支持 `clone3(CLONE_INTO_CGROUP)` 在 fork 时直接进入目标 cgroup，避免"先在父组出生再迁移"的竞态；
- **委派**：把目录 chown 给容器内 root（映射后的宿主 uid），允许容器自己管理子 cgroup；父目录需要打开 `cgroup.subtree_control` 并设置 `cgroup.procs` 权限；
- **统计**：`cpu.stat`、`memory.current`、`memory.events`、`io.stat`、`pids.current` 是排障入口；内存告急先看 `memory.events` 的 `high`/`max`/`oom_kill` 计数。

## Security Baseline

LXC 的安全靠"内核原语 + 配置"共同完成，容器启动前至少处理四件事：

1. **capability**：从 bounding set 移除不需要的能力，只给容器内真正需要的（如 `CHOWN`、`SETUID`、`NET_BIND_SERVICE`）；容器内 uid 0 不等于宿主 root，user namespace 把这一层隔开；
2. **seccomp**：安装默认拒绝（或黑名单）filter，拒绝 `mount`、`umount`、`reboot`、`kexec_load`、`bpf`、`perf_event_open` 等；用 `SECCOMP_RET_ERRNO` 比直接杀进程更兼容；
3. **no_new_privs**：在安装 seccomp 前设置，防止 setuid 程序绕过过滤器获得新权限；7.2.7 可用 `clone3(CLONE_NNP)` 原子设置；
4. **LSM profile**：AppArmor 的 `lxc-container-default` 或 SELinux 的 `container_t` 约束容器对宿主文件、网络、信号的访问；profile 要在容器启动前通过 `setexeccon` / `aa_change_profile` 或运行时加载；
5. **设备访问**：不要用 `--privileged` 把宿主 `/dev` 全量暴露；需要 GPU、FUSE、KVM 时只绑定具体设备并设置 cgroup device 规则。

LXC 的配置文件里常见项与内核原语的对应：

| LXC 配置 | 内核机制 |
| :-- | :-- |
| `lxc.namespace.keep` / `lxc.namespace.share.*` | 指定共享或保留哪些 namespace |
| `lxc.mount.entry` / `lxc.rootfs.path` | mount namespace + rootfs 挂载 |
| `lxc.cgroup2.*` | 写 cgroup v2 控制器文件 |
| `lxc.seccomp.profile` | seccomp filter |
| `lxc.apparmor.profile` / `lxc.selinux.context` | LSM profile |
| `lxc.cap.drop` / `lxc.cap.keep` | capability bounding/effective 调整 |

## Lifecycle and Observability

- **启动**：`lxc-start` 创建容器 init 并把它作为 PID 1 运行；容器 init（systemd、busybox init 或自定义程序）负责启动服务与回收孤儿；
- **进入**：`lxc-attach` / `lxc-execute` 或 `nsenter` 都是打开目标进程 `/proc/<pid>/ns/*` 后 `setns()`；7.2.7 支持传 pidfd 一次加入多个 namespace；
- **查看**：`lxc-info -n <name>` 看状态与 PID，`lxc-cgroup -n <name> memory.current` 看 cgroup 统计，`lxc-console -n <name>` 接容器控制台；
- **停止**：默认向容器 PID 1 发 `SIGPWR` 或 `SIGTERM`，超时后 `SIGKILL` 整个 cgroup；PID namespace 的 PID 1 退出会触发内核清理其余任务；
- **故障定位**：`opensnoop`/`bpftrace` 看系统调用，`/proc/<pid>/status` 看 `CapEff`/`NoNewPrivs`/`Seccomp`，`dmesg` 看 LSM 审计与 OOM；容器内 PID 1 不收僵尸时，检查 `/proc/<pid>/task/*/children` 与 init 的 `SIGCHLD` 处理。

## LXC vs Docker

| 对比项 | LXC | Docker / runc |
| :-- | :-- | :-- |
| 定位 | 系统容器：跑完整 init 与服务 | 应用容器：一个入口进程 + 镜像分层 |
| 规范 | LXC 自有配置与 API | OCI Image + Runtime Spec |
| 镜像 | 发行版模板/目录树 | 分层镜像，overlayfs 常用 |
| 运行时 | `lxc-start` / `lxc-attach` | `containerd-shim` + `runc` |
| 内核原语 | namespace + cgroup v2 + LSM + seccomp | 同一套原语 |
| 适合 | 轻量虚拟机、开发环境、系统级隔离 | 微服务、CI/CD、Kubernetes |

二者不是"两套内核机制"，而是同一组内核原语的不同封装；理解 LXC 的启动顺序，也就理解了 runc 在干什么。

## Links

- [Linux](/docs/CS/OS/Linux/Linux.md)
- [Container](/docs/CS/OS/Linux/Container/README.md)
- [namespace](/docs/CS/OS/Linux/namespace.md)
- [cgroup](/docs/CS/OS/Linux/cgroup/README.md)
- [capabilities-seccomp](/docs/CS/OS/Linux/Security/capabilities-seccomp.md)
- [Docker](/docs/CS/Container/Docker/Docker.md)

## References

1. [LXC Documentation](https://linuxcontainers.org/lxc/documentation/)
2. [OCI Runtime Specification](https://github.com/opencontainers/runtime-spec)
3. [cgroup v2](https://docs.kernel.org/admin-guide/cgroup-v2.html)
4. [pivot_root(2)](https://man7.org/linux/man-pages/man2/pivot_root.2.html)
5. [Linux 7.2.7 kernel/fork.c](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/kernel/fork.c?h=v7.2.7)