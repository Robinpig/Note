## Introduction

"Linux 安全"经常被缩成 SELinux 或 seccomp 一个词，实际上内核的安全控制是**分层叠加**的：系统调用入口先用 seccomp 过滤，进来后由 capability 判"这个进程有没有这项权限"，再由 LSM 按策略决定"这条访问允不允许"，密钥与完整性机制守凭证和文件，KASLR / kCFI / IMA / 模块签名守内核自身。

这些机制不是互相替代，而是各自站在不同的关卡上。本目录按"从进程到内核"的顺序拆开讲；已有的 [SELinux.md](/docs/CS/OS/Linux/SELinux.md) 继续作为 SELinux 的深入分册，不在这里重复。

<div style="text-align: center;">

![内核安全原语](./img/linux-security-stack.svg)

</div>

<p style="text-align: center;">图 1. 内核安全原语：上排是一次系统调用经过的检查链，中下两排分别是 capability/seccomp 与 LSM/hardening 的展开；它们叠加生效，不是四选一。</p>

## Check Pipeline

一次 `open()` 或 `execve()` 大致按下面的顺序过关：

| 关卡 | 回答的问题 | 失败表现 | 主要源码 |
| :-- | :-- | :-- | :-- |
| seccomp | 这个 syscall 允许调用吗 | 返回 errno、发 SIGSYS 或杀进程 | `kernel/seccomp.c` |
| capability | 当前 cred 在目标 user_ns 有这项能力吗 | `-EPERM` | `security/commoncap.c` |
| LSM hook | 这条策略允许这次访问吗 | LSM 自定义 errno / 审计记录 | `security/security.c` |
| 对象权限 | DAC / 文件模式 / 时间戳等传统检查 | `-EACCES` | VFS、IPC、网络各子系统 |
| hardening | 内核自身是否被篡改或越权 | 启动失败、签名拒绝、lockdown | `arch/x86`、`kernel/`、`security/integrity` |

要点是：**seccomp 看的是"系统调用号与参数"，capability 看的是"当前进程凭证"，LSM 看的是"访问对象与策略"，hardening 保护的是"内核代码与数据本身"。** 四者经常同时生效，所以排障时不要只查一个。

## Map

- [capabilities-seccomp](/docs/CS/OS/Linux/Security/capabilities-seccomp.md) — `struct cred` 的五组能力集、user namespace 下的判权规则；
- [seccomp](/docs/CS/OS/Linux/Security/seccomp.md) — 7.2.7 cBPF 过滤链、返回动作、TSYNC、user notification 与容器 runtime 落点；
- [LSM](/docs/CS/OS/Linux/Security/LSM.md) — 7.2.7 的 LSM 静态调用框架、SELinux / AppArmor / Landlock / BPF LSM 的定位与差异；
- [hardening](/docs/CS/OS/Linux/Security/hardening.md) — KASLR、kCFI、IMA、模块签名、lockdown 与 keyring；
- [SELinux](/docs/CS/OS/Linux/SELinux.md) — 标签、域转换、AVC 与策略语言，单独成册；
- [AppArmor](/docs/CS/OS/Linux/Security/LSM.md?id=apparmor) 与 [Landlock](/docs/CS/OS/Linux/Security/LSM.md?id=landlock) 的入口在 LSM 页内；
- 容器场景的安全组合见 [Container](/docs/CS/OS/Linux/Container/README.md) 与 [LXC](/docs/CS/OS/Linux/LXC.md)。

## Reading Path

1. 先读 [capabilities-seccomp](/docs/CS/OS/Linux/Security/capabilities-seccomp.md) 理解"root 不是万能、capability 才是权限单位"，再读 [seccomp](/docs/CS/OS/Linux/Security/seccomp.md) 深入系统调用过滤链、TSYNC 与 user notification；
2. 再读 [LSM](/docs/CS/OS/Linux/Security/LSM.md)：理解一个 hook 如何被多个 LSM 模块按顺序调用，以及 SELinux、AppArmor、Landlock 分别适合什么场景；
3. 最后读 [hardening](/docs/CS/OS/Linux/Security/hardening.md)：把视角从"约束进程"转到"保护内核自身"；
4. 想深入某一种 MAC 策略，再进 [SELinux](/docs/CS/OS/Linux/SELinux.md)。

## Links

- [Linux](/docs/CS/OS/Linux/Linux.md)
- [SELinux](/docs/CS/OS/Linux/SELinux.md)
- [capabilities-seccomp](/docs/CS/OS/Linux/Security/capabilities-seccomp.md)
- [seccomp](/docs/CS/OS/Linux/Security/seccomp.md)
- [LSM](/docs/CS/OS/Linux/Security/LSM.md)
- [hardening](/docs/CS/OS/Linux/Security/hardening.md)
- [Container](/docs/CS/OS/Linux/Container/README.md)

## References

1. [Linux Security Documentation](https://docs.kernel.org/security/index.html)
2. [Linux capabilities](https://man7.org/linux/man-pages/man7/capabilities.7.html)
3. [seccomp](https://man7.org/linux/man-pages/man2/seccomp.2.html)
4. [Linux Security Modules](https://docs.kernel.org/security/lsm.html)
5. [Linux 7.2.7 security/security.c](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/security/security.c?h=v7.2.7)