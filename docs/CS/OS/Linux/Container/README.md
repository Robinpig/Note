## Introduction

内核里没有名为"container"的结构体。所谓容器，是用户态运行时（runc、LXC、CRI-O 等）把 Linux 已有原语组合起来的结果：

```text
容器 = namespace（看得见什么）
     + mount namespace / rootfs（从哪里启动）
     + cgroup v2（能用多少）
     + capability / seccomp / LSM（允许做什么）
     + 网络命名空间与 veth（怎么联网）
```

本页是容器内核面的总览，回答"这些原语在 7.2.7 里怎么配合"；每个原语的内部实现分别展开在 [namespace](/docs/CS/OS/Linux/namespace.md) 与 [LXC](/docs/CS/OS/Linux/LXC.md)，资源账本在 [cgroup](/docs/CS/OS/Linux/cgroup/README.md)，权限控制在 [Security](/docs/CS/OS/Linux/Security/README.md)。

<div style="text-align: center;">

![容器内核面](./img/linux-container-kernel.svg)

</div>

<p style="text-align: center;">图 1. 容器内核面：左列是 struct nsproxy 里的视图隔离，中列是 rootfs 与挂载传播，右列是 cgroup v2 账本；下方七步把三列串成一次 OCI 启动。</p>

## Kernel Surface

| 关注点 | 内核原语 | 关键对象/文件 | 对应分册 |
| :-- | :-- | :-- | :-- |
| 视图隔离 | clone/unshare/setns，`struct nsproxy` | `kernel/nsproxy.c` | [namespace](/docs/CS/OS/Linux/namespace.md) |
| 用户与权限 | user namespace、uid/gid 映射、capability | `kernel/user_namespace.c`、`security/commoncap.c` | [namespace](/docs/CS/OS/Linux/namespace.md)、[capabilities](/docs/CS/OS/Linux/Security/capabilities-seccomp.md) |
| 进程视图 | pid namespace、pidfd、PID 1 回收 | `kernel/pid_namespace.c`、`kernel/pid.c` | [namespace](/docs/CS/OS/Linux/namespace.md) |
| 文件系统 | mount namespace、pivot_root、overlayfs | `fs/namespace.c`、`fs/pnode.c` | [LXC](/docs/CS/OS/Linux/LXC.md) |
| 网络 | net namespace、veth、bridge | `net/core/net_namespace.c`、`drivers/net/veth.c` | [namespace](/docs/CS/OS/Linux/namespace.md)、[网络](/docs/CS/OS/Linux/net/README.md) |
| 资源账本 | cgroup v2 单层级树 | `kernel/cgroup/cgroup.c` | [cgroup](/docs/CS/OS/Linux/cgroup/README.md) |
| 系统调用过滤 | seccomp、no_new_privs | `kernel/seccomp.c` | [seccomp](/docs/CS/OS/Linux/Security/seccomp.md) |
| 强制访问控制 | LSM + AppArmor/SELinux profile | `security/security.c` | [LSM](/docs/CS/OS/Linux/Security/LSM.md) |
| 运行时 | OCI runtime spec、runc/LXC | 用户态 | [LXC](/docs/CS/OS/Linux/LXC.md) |

一句话记忆：**namespace 决定"看得到哪些资源"，cgroup 决定"能用多少"，mount 决定"根在哪"，安全机制决定"能不能做"，veth 决定"怎么连出去"。**

## Startup Sequence

把一次 `runc` 启动容器拆成内核视角的七步：

1. **clone3 创建主进程**：`CLONE_NEWUSER | CLONE_NEWPID | CLONE_NEWNS | CLONE_NEWNET | CLONE_NEWIPC | CLONE_NEWUTS` 等 flags 一次给全；子进程一出生就属于新的 `nsproxy`，父进程拿到 `pidfd`；
2. **写 uid_map / gid_map**：父进程在子进程的 `/proc/<pid>/uid_map` 里把容器内 uid 映射到宿主 uid；未映射的 uid 在容器内显示为 `overflowuid`；
3. **准备 rootfs**：挂 overlayfs（或切换 rootfs），把旧挂载树设为 private，容器内用 `mount --make-rslave` 防止挂载事件传回宿主；`pivot_root()` 之后 `chdir("/")` 并卸载旧根；
4. **入 cgroup**：把 PID 写到 `cgroup.procs`，或 `clone3` 时带 `CLONE_INTO_CGROUP` 和 cgroup fd 原子加入；设置 `cpu.max`、`memory.max`、`pids.max`、`io.max`；
5. **收紧权限**：清空不需要的 capability，设置 `no_new_privs`，安装 seccomp 过滤器，附上 AppArmor/SELinux profile；
6. **挂载必要文件系统**：`/proc`（配合 PID ns 看容器自己的进程）、`/dev`、`/sys`、`/tmp`，完成设备节点与只读挂载；
7. **exec 入口程序**：`execve()` 后成为容器内 PID 1；它必须负责回收孤儿进程，父进程通过 pidfd 或 cgroup 事件感知退出。

每一步在 [LXC](/docs/CS/OS/Linux/LXC.md) 里有可执行的伪代码与失败点说明；namespace 本身的数据结构在 [namespace](/docs/CS/OS/Linux/namespace.md) 展开。

## 7.2.7 Additions Worth Knowing

7.2.7 的 `include/uapi/linux/sched.h` 为容器运行时补了几件很实用的原语：

| 原语 | 作用 |
| :-- | :-- |
| `CLONE_INTO_CGROUP` + `clone_args.cgroup` | fork 时原子把子进程放进指定 cgroup，消除"先出生在父组、再迁移"的竞态窗口 |
| `CLONE_NNP` | 创建时直接设置 `no_new_privs`，配合 seccomp 更安全 |
| `CLONE_AUTOREAP` | 子进程退出自动回收，不必等父进程 `wait()`；不能和 `CLONE_THREAD`/`CLONE_PARENT` 一起用 |
| `CLONE_PIDFD_AUTOKILL` | 要求同时给 `CLONE_PIDFD` 与 `CLONE_AUTOREAP`；关闭 pidfd 即杀掉子进程；没有 `CLONE_NNP` 时需要 `CAP_SYS_ADMIN` |
| `CLONE_EMPTY_MNTNS` / `UNSHARE_EMPTY_MNTNS` | 创建空的 mount namespace（不继承旧挂载树），容器 init 可以自己从零搭 rootfs |
| `setns()` 接受 pidfd | 以前一次 `setns` 只能加入一个 namespace；7.2.7 可用 pidfd 一次加入目标进程的多个 namespace |

这些不是"新容器方案"，而是把 runc/CRI-O 以前在用户态反复 `pidfd_open` + `setns` + 写 cgroup 的固定套路下沉成原子内核接口。源码位置与语义在 [namespace](/docs/CS/OS/Linux/namespace.md) 的 `clone3` 与 `setns` 小节。

## Debugging Map

遇到容器问题，先判断属于哪一层：

- **进程看不见**：查 `/proc/<pid>/ns/pid` 的 inode 与 `lsns -p <pid>`；容器内 PID 1 是否在回收僵尸？
- **文件系统不对**：查 `/proc/<pid>/mountinfo` 与 `findmnt -N <pid>`；确认挂载传播是 private/rslave；
- **资源不生效**：查 `/proc/<pid>/cgroup` 与对应 `cgroup.controllers`、`cgroup.subtree_control`；
- **权限被拒**：查 `CapEff/CapBnd/NoNewPrivs/Seccomp` 与 LSM 审计日志；
- **进不去容器**：`nsenter -t <pid> -m -p -n ...` 或直接 `setns`；注意加入 pid namespace 只影响之后 fork 的子进程。

## Links

- [Linux](/docs/CS/OS/Linux/Linux.md)
- [namespace](/docs/CS/OS/Linux/namespace.md)
- [LXC](/docs/CS/OS/Linux/LXC.md)
- [cgroup](/docs/CS/OS/Linux/cgroup/README.md)
- [capabilities-seccomp](/docs/CS/OS/Linux/Security/capabilities-seccomp.md)
- [seccomp](/docs/CS/OS/Linux/Security/seccomp.md)
- [LSM](/docs/CS/OS/Linux/Security/LSM.md)

## References

1. [namespaces(7)](https://man7.org/linux/man-pages/man7/namespaces.7.html)
2. [PID namespaces](https://man7.org/linux/man-pages/man7/pid_namespaces.7.html)
3. [User namespaces](https://man7.org/linux/man-pages/man7/user_namespaces.7.html)
4. [cgroup v2](https://docs.kernel.org/admin-guide/cgroup-v2.html)
5. [OCI Runtime Specification](https://github.com/opencontainers/runtime-spec)
6. [Linux 7.2.7 include/uapi/linux/sched.h](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/include/uapi/linux/sched.h?h=v7.2.7)