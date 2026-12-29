## Introduction

前面两页讲的 capability、seccomp、LSM 都是在"进程请求内核服务"时做检查；但如果攻击者已经拿到内核任意写、能加载未签名模块、能改内核代码或读内核内存，这些检查就会被绕过。**内核加固（kernel hardening）** 保护的是内核自身：让代码地址不可预测、让控制流跳转可验证、让执行的文件与加载的模块有签名或度量记录、让高风险接口在 lockdown 下直接关闭。

本页按 7.2.7 源码把五条主线串起来：KASLR、控制流完整性（kCFI）、IMA、模块签名、lockdown 与 keyring。它们不是运行时策略引擎，而是**编译期选项 + 启动期随机化 + 运行期校验**的组合。

## Address Space Layout Randomization

KASLR 分两段：

1. **压缩内核启动阶段**：`arch/x86/boot/compressed/kaslr.c` 的 `choose_random_location()` 为解压后的内核选择物理加载地址与虚拟基址。它先检查命令行 `nokaslr`，再避开已知不可用内存区间，最后按 `CONFIG_PHYSICAL_ALIGN` 对齐随机选槽位；
2. **MM 初始化阶段**：`arch/x86/mm/kaslr.c` 的 `kernel_randomize_memory()` 进一步随机化 direct map、vmalloc、vmemmap 等虚拟区域的位置，压缩攻击者"知道某个符号地址就能推断其他区域"的优势。

```c
void choose_random_location(unsigned long input,
			    unsigned long input_size,
			    unsigned long *output,
			    unsigned long output_size,
			    unsigned long *virt_addr)
{
	unsigned long random_addr, min_addr;

	if (cmdline_find_option_bool("nokaslr")) {
		warn("KASLR disabled: 'nokaslr' on cmdline.");
		return;
	}

	boot_params_ptr->hdr.loadflags |= KASLR_FLAG;

	if (IS_ENABLED(CONFIG_X86_32))
		mem_limit = KERNEL_IMAGE_SIZE;
	else
		mem_limit = MAXMEM;
```

要点：KASLR 依赖启动早期熵源（RDRAND、RDTSC、bootloader 提供的 seed 等），不是密码学随机；它提高利用门槛，但不阻止信息泄露后的地址推导。`nokaslr` 会关闭它，调试崩溃时常用，生产环境不应默认打开。

## Control Flow Integrity

间接调用（函数指针、回调表、BPF JIT 入口）是内核控制流劫持的常见目标。Clang 的 **kCFI** 在编译期为每个函数生成类型哈希，在间接调用点检查目标函数入口的 4 字节类型 ID 是否匹配；不匹配就进入 `kernel/cfi.c` 的错误处理：

```c
bool cfi_warn __ro_after_init = IS_ENABLED(CONFIG_CFI_PERMISSIVE);

enum bug_trap_type report_cfi_failure(struct pt_regs *regs, unsigned long addr,
				      unsigned long *target, u32 type)
{
	if (target)
		pr_err("CFI failure at %pS (target: %pS; expected type: 0x%08x)\n",
		       (void *)addr, (void *)*target, type);
	else
		pr_err("CFI failure at %pS (no target information)\n",
		       (void *)addr);

	if (cfi_warn) {
		__warn(NULL, 0, (void *)addr, 0, regs, NULL);
		return BUG_TRAP_TYPE_WARN;
	}

	return BUG_TRAP_TYPE_BUG;
}
```

`CONFIG_CFI_PERMISSIVE=y` 时只告警不崩溃（`cfi_warn` 为真），用于先观测再切换强制模式。`CONFIG_ARCH_USES_CFI_TRAPS` 的架构把类型不匹配的跳转地址收进 `__kcfi_traps`，模块也有自己的 `kcfi_traps`；`is_cfi_trap()` 用来区分"正常 CFI 失败"与"其他 bug"。x86 的 `CONFIG_CFI_CLANG` 与 IBT（`CONFIG_X86_KERNEL_IBT`）可以并存：前者检查类型哈希，后者检查间接跳转目标是否以 `endbr64` 开头。BPF JIT 也通过 `cfi_bpf_hash` / `cfi_bpf_subprog_hash` 给生成代码打上匹配的 CFI 类型。

## Integrity Measurement and Appraisal

IMA（Integrity Measurement Architecture）挂在 LSM 钩子上，在文件被打开、执行、mmap 时按策略做**度量**（把文件哈希追加到测量日志）和/或**评估**（把哈希与签名/白名单比对，失败返回 `-EACCES`）。执行入口是 `ima_bprm_check()`：

```c
static int ima_bprm_check(struct linux_binprm *bprm)
{
	struct lsm_prop prop;

	security_current_getlsmprop_subj(&prop);
	return process_measurement(bprm->file, current_cred(),
				   &prop, NULL, 0, MAY_EXEC, BPRM_CHECK, 0,
				   bprm->is_check);
}
```

`process_measurement()` 查策略（`ima_policy`）、取 `ima_iint_cache` 缓存、计算哈希（默认 SHA-256）、把记录写入 `ima_measurements` 列表；如果启用 appraisal，还会验证 `security.ima` xattr 中的签名或哈希。关键点：

- **度量不等于阻止**：只度量时文件照常执行，记录供远程证明或审计使用；
- **appraisal 才拦截**：策略匹配且处于 enforce 模式时，校验失败返回 `-EACCES`；
- **缓存以 inode 为粒度**：`ima_iint_cache` 挂在 inode 的 LSM blob 上，避免每次 open 都重新算哈希；
- 还有 `ima_file_check()`（mmap/read）、`ima_creds_check()`（最终二进制凭证计算后）等入口，分别覆盖不同访问语义。

与 IMA 互补的是文件系统级校验：`fs-verity` 给只读文件做 Merkle 树，`dm-verity` 给块设备做哈希树，二者能在读取时发现篡改，但不负责"是否允许执行"的策略判断。

## Module Signing and Keyring

内核模块拥有完整内核权限，所以"能不能加载"必须有一条信任链。7.2.7 的模块签名校验在 `kernel/module/signing.c`：

```c
int mod_verify_sig(const void *mod, struct load_info *info)
{
	struct module_signature ms;
	size_t sig_len, modlen = info->len;
	int ret;

	pr_devel("==>%s(,%zu)\n", __func__, modlen);

	if (modlen <= sizeof(ms))
		return -EBADMSG;

	memcpy(&ms, mod + (modlen - sizeof(ms)), sizeof(ms));

	ret = mod_check_sig(&ms, modlen, "module");
	if (ret)
		return ret;

	sig_len = be32_to_cpu(ms.sig_len);
	modlen -= sig_len + sizeof(ms);
	info->len = modlen;

	return verify_pkcs7_signature(mod, modlen, mod + modlen, sig_len,
				      VERIFY_USE_SECONDARY_KEYRING,
				      VERIFYING_MODULE_SIGNATURE,
				      NULL, NULL);
}
```

签名附在模块 ELF 末尾，密钥从**第二 keyring**（`secondary_trusted_keys`，通常由平台密钥/MOK 派生）验证。`module_sig_check()` 先检查末尾的 `MODULE_SIGNATURE_MARKER`，再调用 `mod_verify_sig()`；若模块被 `MODULE_INIT_IGNORE_VERMAGIC` 之类选项"阉割"过，`mangled_module` 为真，内核不剥离签名末尾标记去校验，而是按未签名模块处理。是否强制由 `CONFIG_MODULE_SIG_FORCE` 或启动参数 `module.sig_enforce=1` 决定；未强制时，未签名模块可能仍能加载但内核会被标记为 tainted。

这依赖内核的 keyring 基础设施：`struct key` 保存类型、描述、权限、过期时间与 payload，`struct keyring_index_key` 用哈希 + 描述 + 类型做索引；每个 `cred` 持有 `session_keyring`、`process_keyring`、`thread_keyring` 与 `request_key_auth`。`add_key()` 把密钥挂到指定 keyring，`request_key()` 在缺失时触发用户态 upcall 或从 cache 查找；密钥的权限位（possessor/user/group/other 的 search/view/read/write）决定谁能找到、读取、更新或撤销它。

## Lockdown

Lockdown 是"系统完整性已受保护，限制用户态直接改内核"的 LSM。它不按对象做细粒度策略，而是提供三个级别：`none`、`integrity`、`confidentiality`，由 `security_locked_down(enum lockdown_reason what)` 在具体功能入口检查。常见阻断点：

| 原因 | 典型被阻断能力 |
| :-- | :-- |
| `LOCKDOWN_MODULE_SIGNATURE` | 加载未签名模块、忽略模块签名 |
| `LOCKDOWN_KEXEC` | 加载未签名内核镜像 |
| `LOCKDOWN_DEV_MEM` | 访问 `/dev/mem`、`/dev/kmem`、`/dev/port` |
| `LOCKDOWN_DEBUGFS` | 挂载 debugfs |
| `LOCKDOWN_KPROBES` | 使用 kprobe（confidentiality） |
| `LOCKDOWN_BPF_READ_KERNEL` | 未授权 BPF 程序读取内核内存 |
| `LOCKDOWN_BPF_WRITE_USER` | 对用户态内存的内核写路径 |

启用 Secure Boot 时，内核通常会按 Secure Boot 状态自动开启 lockdown；也可以在启动参数中手动设 `lockdown=integrity` 或 `lockdown=confidentiality`。它和 LSM 的关系是：lockdown 自身就是一个 LSM 模块（`security/lockdown/lockdown.c`），其他子系统在敏感操作处调用 `security_locked_down()` 查询。

## Keys and Chain of Trust

把上面几件事连起来：

```text
Secure Boot 验固件/引导器
   └─> 内核镜像签名（IMA / kexec 校验）
         └─> 模块 PKCS#7 签名（secondary_trusted_keys）
               └─> IMA appraisal 验用户态可执行文件
                     └─> keyring 保存并限制密钥访问
```

- **root of trust 在上电时**：Secure Boot 验证 bootloader 与内核镜像；
- **内核内信任链靠 keyring**：模块签名密钥、IMA 密钥、用户 keyring 都由 `struct key` 管理，权限与撤销靠 keyring 语义；
- **lockdown 是最后一道闸**：即使某条路径没有策略检查，高风险接口也会在 lockdown 级别下被拒绝。

## Hardening Checklist

| 机制 | 编译/启动开关 | 主要源码 | 防什么 |
| :-- | :-- | :-- | :-- |
| KASLR | `CONFIG_RANDOMIZE_BASE`，`nokaslr` 关闭 | `arch/x86/boot/compressed/kaslr.c`、`arch/x86/mm/kaslr.c` | 固定地址推断与定向 ROP |
| kCFI | `CONFIG_CFI_CLANG`，可选 `CONFIG_CFI_PERMISSIVE` | `kernel/cfi.c`、编译器插桩 | 间接调用劫持 |
| IBT | `CONFIG_X86_KERNEL_IBT` | x86 间接分支追踪 | JOP/ROP 跳转到非 `endbr64` |
| IMA | `CONFIG_IMA`，策略写 `ima-policy` | `security/integrity/ima/` | 文件篡改、未知程序执行 |
| 模块签名 | `CONFIG_MODULE_SIG_FORCE`，`module.sig_enforce=` | `kernel/module/signing.c` | 未签名/被修改模块 |
| Lockdown | `lockdown=integrity\|confidentiality` | `security/lockdown/`、`include/linux/security.h` | 调试接口直接改内核 |
| Stack protector / 只读数据 | `CONFIG_STACKPROTECTOR_STRONG`、`__ro_after_init` | 编译器 + 内核段权限 | 栈溢出、数据段被改写 |

排障建议：先看 `/sys/kernel/security/lockdown` 确认级别，再看 `dmesg` 是否有 CFI/IMA/模块签名告警，最后查 `/proc/keys` 与 keyring 权限；不要把所有加固选项一次性全开后再定位问题。

## Links

- [Security](/docs/CS/OS/Linux/Security/README.md)
- [capabilities-seccomp](/docs/CS/OS/Linux/Security/capabilities-seccomp.md)
- [LSM](/docs/CS/OS/Linux/Security/LSM.md)
- [SELinux](/docs/CS/OS/Linux/SELinux.md)
- [eBPF](/docs/CS/OS/Linux/eBPF.md)
- [Linux](/docs/CS/OS/Linux/Linux.md)

## References

1. [Kernel Self-Protection](https://docs.kernel.org/security/self-protection.html)
2. [IMA](https://docs.kernel.org/security/ima.html)
3. [Module signing](https://docs.kernel.org/admin-guide/module-signing.html)
4. [Lockdown](https://docs.kernel.org/security/lockdown.html)
5. [Linux 7.2.7 kernel/cfi.c](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/kernel/cfi.c?h=v7.2.7)