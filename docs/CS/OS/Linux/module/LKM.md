## Introduction

版本基线 **v7.2.7**。

**LKM（Loadable Kernel Module，可加载内核模块）** 让内核在运行时增删功能：驱动、文件系统、网络协议、加密算法都可以编成 `.ko`，按需装载，不必全塞进 `vmlinux`，也不必为加一个驱动重编译重启。机制的核心在 `kernel/module/`（`main.c`、`internal.h`、`kmod.c`、`sysfs.c`、`procfs.c`）；开发怎么写模块、Kbuild 与参数用法见同目录的 [module](/docs/CS/OS/Linux/module/module.md)。

理解 LKM 先立一个直觉：**`.ko` 不是可执行文件，而是“带符号表、等待内核替它重定位的 ELF 目标文件”**。它没有 `main()`，入口由 `module_init()` 指定；它引用的内核函数靠内核的导出符号表解析；它的代码段、只读段、可写段、init 段被内核按类型分别放进不同权限的内存页。把这套“内核当链接器 + 加载器 + 内存布局器”的流程走通，模块为什么受 `vermagic`/CRC 约束、为什么 `__init` 会消失、为什么卸载要看引用计数，就都有了答案。

需要强调 LKM 的信任级别：它运行在内核态、拥有全部内核权限，**能加载模块基本等同于拿到内核任意执行能力**。这也是签名、lockdown、`modules_disabled` 等闸门存在的原因；作为对比，[eBPF](/docs/CS/OS/Linux/Tools/eBPF.md) 走 verifier 证明安全、能力受 helper/hook 约束，属于另一条低信任扩展路线。

<div style="text-align: center;">

![LKM 加载与卸载流水线](../img/linux-module-lifecycle.svg)

</div>

<p style="text-align: center;">图 1. LKM 加载与卸载流水线：左卡是 load_module() 的校验、布局、符号解析、重定位、成形与 init 顺序；中卡是四个模块状态与 delete_module 的检查；右卡是各阶段失败时的 goto 回滚阶梯；下方汇总 module_mutex、幂等加载与 flags 要点。</p>

## Entry Points: init_module and finit_module

用户态的 `insmod`/`modprobe` 最终落到两个系统调用（`kernel/module/main.c`）：

- **`init_module(umod, len, uargs)`**：用户态把整个 `.ko` 读到内存，内核 `copy_module_from_user()` 拷贝后再进入 `load_module()`。老接口，拷贝多一次。
- **`finit_module(fd, uargs, flags)`**：传已打开 `.ko` 的文件描述符，内核从 fd 读。支持 `MODULE_INIT_COMPRESSED_FILE` 让内核直接解压，也支持 `MODULE_INIT_IGNORE_VERMAGIC` / `MODULE_INIT_IGNORE_MODVERSIONS` 强制跳过版本检查（会污染内核 taint）。

`finit_module()` 在进入 `load_module()` 之前还有一层幂等去重：`idempotent_init_module()` 以文件 inode 作为 cookie，用全局 `idem_hash`（`IDEM_HASH_BITS = 8`）与 `completion` 保证**同一个 `.ko` 并发加载时只有一个线程真正执行**，其余线程等待并复用结果。这样用户态同时触发多个 `modprobe` 不会把同一个模块执行两遍 init。

两个入口都先过 `may_init_module()`：

```c
static int may_init_module(void)
{
	if (!capable(CAP_SYS_MODULE) || modules_disabled)
		return -EPERM;

	return 0;
}
```

没有 `CAP_SYS_MODULE` 或 `/proc/sys/kernel/modules_disabled` 已置 1，直接 `-EPERM`。

## load_module: A Transactional Pipeline

`load_module()` 的顺序本身就是一张设计图：**越危险、越便宜、越应该早拒绝的检查放越前面；所有内存分配集中在中段一次完成；所有对外可见的状态切换放在最后**。它先验签，因为此时只需要 `info->len`，不给损坏 ELF 进入段解析的机会：

```c
err = module_sig_check(info, flags);
if (err)
	goto free_copy;

err = elf_validity_cache_copy(info, flags);
if (err)
	goto free_copy;

err = early_mod_check(info, flags);
if (err)
	goto free_copy;

mod = layout_and_allocate(info, flags);
if (IS_ERR(mod)) {
	err = PTR_ERR(mod);
	goto free_copy;
}
```

### 1. 验签与 ELF 校验

`module_sig_check()` 处理追加在 `.ko` 末尾的签名，验证通过后把签名长度从 `info->len` 中剥掉。`elf_validity_cache_copy()` 依次检查 ELF 头、段表、段名表、符号表、字符串表、`__versions`、`.modinfo` 等索引（`elf_validity_ehdr()` → `elf_validity_cache_sechdrs()` → `elf_validity_cache_index()` 等），把常用段的索引缓存进 `load_info.index`，后续步骤不再反复扫描段表。

### 2. early_mod_check：黑名单、版本与重名

```c
static int early_mod_check(struct load_info *info, int flags)
{
	int err;

	if (blacklisted(info->name)) {
		pr_err("Module %s is blacklisted\n", info->name);
		return -EPERM;
	}

	err = rewrite_section_headers(info, flags);
	if (err)
		return err;

	/* Check module struct version now, before we try to use module. */
	if (!check_modstruct_version(info, info->mod))
		return -ENOEXEC;

	err = check_modinfo(info->mod, info, flags);
	if (err)
		return err;

	mutex_lock(&module_mutex);
	err = module_patient_check_exists(info->mod->name, FAIL_DUP_MOD_BECOMING);
	mutex_unlock(&module_mutex);

	return err;
}
```

这里有四道关：

1. **黑名单**：`module_blacklist=` 内核参数列出的模块名直接 `-EPERM`。
2. **段头规范化**：`rewrite_section_headers()` 把段名、索引和标志整理成内核要用的格式。
3. **结构体版本**：`check_modstruct_version()` 核对模块里内嵌的 `struct module` 大小/布局与当前内核是否一致，防止把旧内核编译的模块结构直接套用。
4. **vermagic 与重名**：`check_modinfo()` 比较 `.modinfo` 里的 `vermagic` 字符串；同名模块在 `modules` 链上已存在（无论 LIVE 还是正在加载）会被 `module_patient_check_exists()` 拒绝或让调用者等待。

`check_modinfo()` 的报错信息很常见：

```c
} else if (!same_magic(modmagic, vermagic, info->index.vers)) {
	pr_err("%s: version magic '%s' should be '%s'\n",
	       info->name, modmagic, vermagic);
	return -ENOEXEC;
}
```

`vermagic` 是编译内核时写入的 `VERMAGIC_STRING`（内核版本、SMP、抢占、模块卸载等配置摘要）；`index.vers` 非零时 `same_magic()` 还会比对 `__versions` 里的符号 CRC（`CONFIG_MODVERSIONS`）。

### 3. layout_and_allocate：分节与分配最终内存

`layout_and_allocate()` 先让架构代码修正段（`module_frob_arch_sections()`）、强制段权限标记（`module_enforce_rwx_sections()`），再把 `.ro_after_init` 段标成 `SHF_RO_AFTER_INIT`，然后调用 `layout_sections()` 计算每类内存的总大小、把“类型 + 偏移”打包写进各段 `sh_entsize`：

```c
static void __layout_sections(struct module *mod, struct load_info *info, bool is_init)
{
	static const unsigned long masks[][2] = {
		{ SHF_EXECINSTR | SHF_ALLOC, ARCH_SHF_SMALL },
		{ SHF_ALLOC, SHF_WRITE | ARCH_SHF_SMALL },
		{ SHF_RO_AFTER_INIT | SHF_ALLOC, ARCH_SHF_SMALL },
		{ SHF_WRITE | SHF_ALLOC, ARCH_SHF_SMALL },
		{ ARCH_SHF_SMALL | SHF_ALLOC, 0 }
	};
	static const int core_m_to_mem_type[] = {
		MOD_TEXT,
		MOD_RODATA,
		MOD_RO_AFTER_INIT,
		MOD_DATA,
		MOD_DATA,
	};
	...
```

这段表驱动代码决定了段落到哪类内存：**可执行 → `MOD_TEXT`；只读 → `MOD_RODATA`；`SHF_RO_AFTER_INIT` → `MOD_RO_AFTER_INIT`；可写与 small data → `MOD_DATA`**；`is_init` 为真时进入 `MOD_INIT_TEXT`/`MOD_INIT_RODATA`/`MOD_INIT_DATA`，其中 init 段的 `.ro_after_init` 映射为 `MOD_INVALID`（init 段马上释放，无需再设只读）。

随后 `move_module()` 为每类非空内存调用 `module_memory_alloc()` 并用 `memcpy` 把各 `SHF_ALLOC` 段搬到最终位置；`SHT_NOBITS` 段只清零不拷贝。`layout_symtab()` 同时把符号表和字符串表排到 `MOD_DATA` 末尾。**这是整个加载流程里唯一大块分配内存的地方**，也解释了为什么前面的失败路径只需要 `free_copy`（释放临时副本）。

### 4. 挂链占位与符号解析

`add_unformed_module()` 在 `module_mutex` 下把新模块挂进全局 `modules` 链（状态还是 `UNFORMED`），防止加载期间另一个线程装入同名模块。此后出错要先把链摘掉（`unlink_mod`）。

接下来 `find_module_sections()` 找出可选段（`.modinfo`、`__versions`、`__param`、`.exit.text`、`.gnu.linkonce.this_module` 等）并填进 `struct module` 的字段；`setup_modinfo()` 建立 `version`/`srcversion` 等 sysfs 属性。真正的“动态链接”是两步：

```c
/* Fix up syms, so that st_value is a pointer to location. */
err = simplify_symbols(mod, info);

err = apply_relocations(mod, info);
```

`simplify_symbols()` 遍历符号表：

- `SHN_UNDEF`（未定义符号）：调 `resolve_symbol_wait()` 在全局导出符号表中查找（`find_symbol()` 同时检查 `__ksymtab`/`__kcrctab`/GPL 许可/符号命名空间），找到就把符号值写入 `st_value`；找不到且不是 weak/豁免符号，报 `Unknown symbol xxx (err -2)` 并失败。
- 已定义在本模块中的符号：把段内偏移加上该段最终基址，变成真实虚拟地址；`SHN_COMMON` 触发 `please compile with -fno-common` 警告。
- `SHN_LIVEPATCH` 留给 livepatch 后续解析。

`resolve_symbol()` 里的检查顺序值得一读：

```c
if (!find_symbol(&fsa))
	goto unlock;

if (fsa.license == GPL_ONLY)
	mod->using_gplonly_symbols = true;

if (!inherit_taint(mod, fsa.owner, name)) { ... }

if (!check_version(info, name, mod, fsa.crc)) {
	fsa.sym = ERR_PTR(-EINVAL);
	goto getname;
}

err = verify_namespace_is_imported(info, fsa.sym, mod);
...
err = ref_module(mod, fsa.owner);
```

它一次完成了：**GPL-only 符号检查、taint 继承、modversions CRC 比对、导出命名空间校验、以及对提供符号的模块的引用计数（`ref_module()` → `strong_try_module_get()`）**。最后这一点很关键：A 模块用了 B 模块导出的符号，A 会持有 B 的引用，`delete_module(B)` 会因 `source_list` 非空返回 `-EWOULDBLOCK`，直到 A 先卸载。

`apply_relocations()` 然后按段处理 `SHT_REL`/`SHT_RELA` 重定位，把代码里的符号引用填成最终地址；架构相关实现由 `apply_relocate()` / `apply_relocate_add()` 提供。

### 5. complete_formation：收紧页权限

重定位完成后 `post_relocation()` 排序异常表、拷贝 per-cpu 模板、建立 kallsyms 视图并调用架构 `module_finalize()`。接着 `complete_formation()` 在 `module_mutex` 下做最后检查并收紧内存权限：

```c
static int complete_formation(struct module *mod, struct load_info *info)
{
	int err;

	mutex_lock(&module_mutex);

	/* Find duplicate symbols (must be called under lock). */
	err = verify_exported_symbols(mod);
	if (err < 0)
		goto out;

	/* These rely on module_mutex for list integrity. */
	module_bug_finalize(info->hdr, info->sechdrs, mod);
	module_cfi_finalize(info->hdr, info->sechdrs, mod);

	err = module_enable_rodata_ro(mod);
	if (err)
		goto out_strict_rwx;
	err = module_enable_data_nx(mod);
	if (err)
		goto out_strict_rwx;
	err = module_enable_text_rox(mod);
	if (err)
		goto out_strict_rwx;

	mod->state = MODULE_STATE_COMING;
	mutex_unlock(&module_mutex);

	return 0;
```

顺序是先只读数据 RO、数据段 NX（不可执行）、文本段 ROX（只读可执行），全部成功后才把状态设为 `COMING`。`COMING` 的语义是“模块已经成形、正在执行 init”：`/proc/modules` 能看到它，`try_module_get()` 在 `module_is_live()` 判断下会拒绝新的引用，卸载也会返回 `-EBUSY`。

### 6. 参数、sysfs 与 do_init_module

状态进入 `COMING` 后，`parse_args()` 解析用户态传入的 `uargs`（`insmod xxx.ko verbose=1` 中 `--` 之后的部分），逐个匹配 `module_param` 登记的 `mod->kp[]`；未知参数交给 `unknown_module_param_cb()`，只对 `async_probe` 与 `dyndbg` 做特殊处理，其余告警忽略。`mod_sysfs_setup()` 随后在 `/sys/module/<name>/` 下建立属性。

最后 `do_init_module()` 执行模块入口：

```c
	do_mod_ctors(mod);
	/* Start the module */
	if (mod->init != NULL)
		ret = do_one_initcall(mod->init);
	if (ret < 0) {
		...
		goto fail_free_freeinit;
	}
	if (ret > 0)
		pr_warn("%s: init suspiciously returned %d, it should follow 0/-E convention\n",
			mod->name, ret);
```

`do_one_initcall()` 会按 initcall 调试/跟踪机制包裹调用；`mod->init` 为空也允许（模块只提供符号或数据）。约定是**成功返回 0，失败返回负 errno**；返回正数只告警，仍按成功处理。成功后：

1. `mod->state = MODULE_STATE_LIVE`，通知 `module_notify_list` 上的监听者（ftrace、livepatch、kprobes 等）；
2. `kobject_uevent(&mod->mkobj.kobj, KOBJ_ADD)` 把模块加载事件发到用户态；
3. 等 `async_synchronize_full()`（除非用户指定了 `async_probe`），避免异步 probe 在模块 init 结束前还引用资源；
4. `module_put(mod)` 丢掉加载器持有的初始引用，`kallsyms` 从 init 视图切到 core 视图；
5. `module_enable_rodata_ro_after_init()` 把 `.data..ro_after_init` 收紧为只读；
6. 清空 `MOD_INIT_*` 的 base/size，挂到 `init_free_list`，由工作队列 `init_free_wq` 延迟执行 `free_init()` 释放 init 段。

<div style="text-align: center;">

![模块内存布局与权限](../img/linux-module-memory.svg)

</div>

<p style="text-align: center;">图 2. 模块内存布局与权限：左卡是七类 mod_mem_type 与 ELF 段标志的对应；中卡是 module_memory_alloc 分配、move_module 拷贝与 complete_formation 收紧 RO/NX/ROX；右卡是 init 段延迟释放、卸载时的 RCU 摘链与 MOD_DATA 最后释放；下方是内存安全排查要点。</p>

## Module Memory: Seven Buckets and Strict RWX

`struct module` 用 `mem[MOD_MEM_NUM_TYPES]` 记录每类内存的基址和大小：

```c
enum mod_mem_type {
	MOD_TEXT = 0,
	MOD_DATA,
	MOD_RODATA,
	MOD_RO_AFTER_INIT,
	MOD_INIT_TEXT,
	MOD_INIT_DATA,
	MOD_INIT_RODATA,

	MOD_MEM_NUM_TYPES,
	MOD_INVALID = -1,
};
```

`module_memory_alloc()` 对每类内存做页对齐后调 `execmem_alloc_rw()`：

```c
static int module_memory_alloc(struct module *mod, enum mod_mem_type type)
{
	unsigned int size = PAGE_ALIGN(mod->mem[type].size);
	enum execmem_type execmem_type;
	void *ptr;

	mod->mem[type].size = size;

	if (mod_mem_type_is_data(type))
		execmem_type = EXECMEM_MODULE_DATA;
	else
		execmem_type = EXECMEM_MODULE_TEXT;

	ptr = execmem_alloc_rw(execmem_type, size);
...
```

这里有两个容易混淆的点：

- **代码段与数据段分开分配**，且都从 `execmem` 拿页；x86 等架构下模块文本不能直接用内核镜像的映射，必须有独立的可执行映射。`strict_module_rwx` 一类配置会在 `complete_formation()` 里把中间态的 RW 映射改为 RO/NX/ROX，避免同时可写可执行。
- **per-cpu 段不参与这套布局**：`layout_and_allocate()` 一开始就把 `info->index.pcpu` 段的 `SHF_ALLOC` 清掉，之后 `percpu_modalloc()` 单独分配，`post_relocation()` 里 `percpu_modcopy()` 把重定位后的模板拷到每个 CPU 的 per-cpu 区域。

init 段是一次性的：`__init` 函数、`.init.data` 等在 `do_init_module()` 成功后释放。`.exit.text`/`.exit.data` 是否算 init 取决于 `CONFIG_MODULE_UNLOAD`：`module_init_layout_section()` 在开启卸载时只把 `.init` 前缀当 init 段，`.exit.*` 留在常驻内存以便卸载时调用；关闭卸载时则连 `.exit.*` 一并归入 init 段，init 后一起释放（此时模块本身也不可卸载）。若把仍会被后续回调触发的函数/数据误标 `__init`/`__initdata`，就会读到已释放内存；反过来，只在 init 期用的临时缓冲区不标 `__init`，则会白白占着内存直到卸载。

`/sys/module/<name>/sections/` 暴露每段的最终地址（受 `kptr_restrict`/权限限制），`/proc/modules` 的 size 字段是 `module_total_size()` 对七类内存求和，可用于观察模块实际占用。

## Module State, Refcounts and Unloading

四个状态定义在 `include/linux/module.h`：

```c
enum module_state {
	MODULE_STATE_LIVE,	/* Normal state. */
	MODULE_STATE_COMING,	/* Full formed, running module_init. */
	MODULE_STATE_GOING,	/* Going away. */
	MODULE_STATE_UNFORMED,	/* Still setting it up. */
};
```

状态转换不是任意的：装载中 `UNFORMED` → `COMING` → `LIVE`；init 失败 `COMING` → `GOING` 后直接释放；卸载 `LIVE` → `GOING` →（`free_module` 里）`UNFORMED` 再摘链。`/proc/modules` 的 `m_show()` 会跳过 `UNFORMED`；状态列显示 `Live`/`Loading`/`Unloading`。

### 引用计数

`struct module` 的 `refcnt` 初始化时带一个 `MODULE_REF_BASE` 偏移：

```c
int module_refcount(struct module *mod)
{
	return atomic_read(&mod->refcnt) - MODULE_REF_BASE;
}
```

`MODULE_REF_BASE` 表示“模块本身还在加载/尚未丢掉的初始引用”。`try_module_get()` 只有在 `module_is_live()` 为真且 `atomic_inc_not_zero()` 成功时才返回 true：

```c
bool try_module_get(struct module *module)
{
	bool ret = true;

	if (module) {
		/* Note: here, we can fail to get a reference */
		if (likely(module_is_live(module) &&
			   atomic_inc_not_zero(&module->refcnt) != 0))
			trace_module_get(module, _RET_IP_);
		else
			ret = false;
	}
	return ret;
}
```

驱动在 `open()` 里 `try_module_get(THIS_MODULE)`，`release()` 里 `module_put()`；这样模块正在被使用（`refcount > 0`）时无法卸载。`do_init_module()` 的最后一步 `module_put(mod)` 就是把初始引用释放掉，使 LIVE 状态且无人使用的模块引用计数回到 0。

### delete_module：卸载的四道检查

```c
SYSCALL_DEFINE2(delete_module, const char __user *, name_user,
		unsigned int, flags)
{
	...
	if (!capable(CAP_SYS_MODULE) || modules_disabled)
		return -EPERM;
	...
	if (!list_empty(&mod->source_list)) {
		/* Other modules depend on us: get rid of them first. */
		ret = -EWOULDBLOCK;
		goto out;
	}

	/* Doing init or already dying? */
	if (mod->state != MODULE_STATE_LIVE) {
		ret = -EBUSY;
		goto out;
	}

	/* If it has an init func, it must have an exit func to unload */
	if (mod->init && !mod->exit) {
		forced = try_force_unload(flags);
		if (!forced) {
			ret = -EBUSY;
			goto out;
		}
	}
```

接着 `try_stop_module()` 做引用计数回收：

```c
static int try_release_module_ref(struct module *mod)
{
	int ret;

	/* Try to decrement refcnt which we set at loading */
	ret = atomic_sub_return(MODULE_REF_BASE, &mod->refcnt);
	BUG_ON(ret < 0);
	if (ret)
		/* Someone can put this right now, recover with checking */
		ret = atomic_add_unless(&mod->refcnt, MODULE_REF_BASE, 0);

	return ret;
}
```

`atomic_sub_return(MODULE_REF_BASE)` 成功返回 0 表示“除了加载器那份没有别人持有”，`try_stop_module()` 随之把状态改 `GOING`；若有使用者，尝试把基础引用加回去（除非期间已归零），返回 `-EWOULDBLOCK`。`MODULE_FORCE_UNLOAD` + `rmmod -f`（`flags & O_TRUNC`）可跳过引用计数检查，但会打上 `TAINT_FORCED_RMMOD` taint，注释直说这是给内核开发者和绝望者的选项。

检查通过后 `delete_module()` **先释放 `module_mutex` 再调用 `mod->exit()`**：

```c
	mutex_unlock(&module_mutex);
	/* Final destruction now no one is using it. */
	if (mod->exit != NULL)
		mod->exit();
	blocking_notifier_call_chain(&module_notify_list,
				     MODULE_STATE_GOING, mod);
	klp_module_going(mod);
	ftrace_release_mod(mod);

	async_synchronize_full();
	...
	free_module(mod);
```

释放锁是因为 `exit()` 里可能睡眠或调用需要 `module_mutex` 的接口；这也是为什么 `try_stop_module()` 必须先占住 `GOING` 状态并确认无人使用。

### free_module：RCU 摘链与分步释放

`free_module()` 是卸载的反向清洁工：

1. `mod_sysfs_teardown()` 拆 `/sys/module/<name>`；
2. 状态改 `UNFORMED`，防止新引用；
3. `module_arch_cleanup()`、`module_unload_free()`（对被依赖模块 `module_put`）、释放参数；
4. `list_del_rcu(&mod->list)` 从全局模块链摘除，同时 `mod_tree_remove()` 从地址树移除；
5. `module_bug_cleanup()` 清理 BUG 表，`synchronize_rcu()` 等宽限期内还在读模块链/kallsyms 的读者退出；
6. 释放 per-cpu 区域与七类内存，`MOD_DATA` 最后释放——因为 `struct module` 自身就位于 `MOD_DATA` 中，其他字段/链表节点在释放前不能再访问。

`free_module()` 结束后，`delete_module()` 会 `wake_up_all(&module_wq)`，唤醒在 `add_unformed_module()` 中等待同名模块消失的并发加载者。

## Exported Symbols, Namespaces and Auto-loading

### 导出符号表

模块只能引用内核**显式导出**的符号。`EXPORT_SYMBOL` 与 `EXPORT_SYMBOL_GPL` 把符号信息放到 `__ksymtab`（启用 `CONFIG_HAVE_ARCH_PREL32_RELOCATIONS` 时 `struct kernel_symbol` 用三个相对偏移 `value_offset`/`name_offset`/`namespace_offset` 压缩体积），CRC 放在 `__kcrctab`，GPL-only 标记放在 `__kflagstab`。内核入口处声明了这些段的边界：

```c
extern const struct kernel_symbol __start___ksymtab[];
extern const struct kernel_symbol __stop___ksymtab[];
extern const u32 __start___kcrctab[];
extern const u8 __start___kflagstab[];
```

`find_symbol()` 用二分查找在这张有序表里定位符号；运行期 `/proc/kallsyms` 展示所有内核与模块符号（受 `kptr_restrict` 影响）。模块自己也可以用 `EXPORT_SYMBOL` 导出符号，`mod->syms`/`crcs`/`flagstab` 指向它的导出段，后面的模块解析符号时会查到它并建立依赖引用。

符号还可以带命名空间（`EXPORT_SYMBOL_NS(sym, NS)`）：使用该符号的模块必须 `MODULE_IMPORT_NS(NS)`，否则 `verify_namespace_is_imported()` 拒绝加载申请；`CONFIG_MODULE_ALLOW_MISSING_NAMESPACE_IMPORTS` 打开时退化为告警并污染 taint。命名空间是为了减少“任意模块都能随手用内部接口”的耦合。

### request_module：内核主动触发用户态 modprobe

需要某功能而内核发现自己没编进去时，会调用 `request_module()`（`kernel/module/kmod.c` 的 `__request_module()`）。它把模块名格式化后交给用户态：

```c
int __request_module(bool wait, const char *fmt, ...)
{
	...
	WARN_ON_ONCE(wait && current_is_async());

	if (!modprobe_path[0])
		return -ENOENT;
	...
	ret = security_kernel_module_request(module_name);
	if (ret)
		return ret;

	ret = down_timeout(&kmod_concurrent_max, MAX_KMOD_ALL_BUSY_TIMEOUT * HZ);
	...
	ret = call_modprobe(module_name, wait ? UMH_WAIT_PROC : UMH_WAIT_EXEC);
```

`call_modprobe()` 用 `call_usermodehelper_setup(modprobe_path, argv, envp, ...)` 启动 `modprobe -q -- <name>`；`modprobe_path` 默认是 `CONFIG_MODPROBE_PATH`（通常 `/sbin/modprobe`），可通过 `/proc/sys/kernel/modprobe` 修改。并发控制有两个数字：

- `MAX_KMOD_CONCURRENT = 50`：`kmod_concurrent_max` 信号量限制同时运行的 modprobe 数量；
- `MAX_KMOD_ALL_BUSY_TIMEOUT = 5` 秒：信号量拿不到超过这个时间就告警并返回失败，避免递归模块依赖（模块 A 加载触发加载 B，B 又触发 A）把内核线程耗光。

`WARN_ON_ONCE(wait && current_is_async())` 则针对死锁：模块 init 中 `async_synchronize_full()` 会等待所有异步任务，而异步任务若又在同步等待模块加载，两边互等。因此异步上下文里不允许同步 `request_module()`。

常见触发路径：

- **设备 modalias**：驱动声明 `MODULE_DEVICE_TABLE(pci/usb/platform, ...)`，设备出现时内核发 uevent，用户态 [udev](/docs/CS/OS/Linux/dev/udev.md) 拿到 `MODALIAS` 调 `modprobe`；模块里的 alias 由 Kbuild 的 `file2alias` 写进 `.modinfo`，存在 `/lib/modules/$(uname -r)/modules.alias`。
- **fs-/char-major-/net-pf- 前缀**：内核请求文件系统类型、设备号、协议族时按这些别名调 `request_module()`。
- **模块依赖**：`modprobe` 读 `modules.dep`（`depmod` 根据各 `.ko` 的 `depends:`/modinfo 生成）按依赖顺序先加载被依赖者。

## Versioning, Signature and Taint

加载器拒绝不兼容模块的层次有三道，各自报错不同：

| 检查 | 配置/机制 | 失败表现 |
| --- | --- | --- |
| `vermagic` | `.modinfo` 的 `vermagic=` 与内核 `VERMAGIC_STRING` 精确匹配 | `version magic '...' should be '...'`，`-ENOEXEC` |
| modversions CRC | `CONFIG_MODVERSIONS`，`__versions` 中每个引用符号的 CRC | `disagrees about version of symbol`、`-EINVAL` |
| 结构体版本 | `check_modstruct_version()` 比较 `struct module` 布局 | `-ENOEXEC` |
| 模块签名 | `CONFIG_MODULE_SIG`，签名追加在 `.ko` 末尾；`MODULE_SIG_FORCE` 强制 | `module verification failed`，强制模式下失败；非强制只污染 taint |

版本不同为什么不能“凑合跑”？模块里的函数体是按编译时的内核头文件生成的：结构体偏移、内联函数展开、锁/计数器布局、配置相关的宏分支都可能变化，ABI 不一致会把错误偏移写进内存。因此 `vermagic` 把版本和关键配置一起编进字符串，`CONFIG_MODVERSIONS` 则给每个导出符号算原型 CRC（返回类型、参数类型、部分结构布局），即使版本号相同但配置/原型变了也能拦住。

模块签名与固件/内核 lockdown 联动：`CONFIG_MODULE_SIG` 只负责验签，强制要求与否由 `MODULE_SIG_FORCE`、`lockdown` 模式或 `CONFIG_SECURITY_LOCKDOWN_LSM` 决定；`kernel/module/Kconfig` 的提示特别警告**签名后不能再 strip**（包括打包工具和 initramfs 压缩流程），否则签名会失效。

`try_to_force_load()` 在 `CONFIG_MODULE_FORCE_LOAD` 下允许 `modprobe --force` 忽略 vermagic（`MODULE_INIT_IGNORE_*`），但会调用 `add_taint(TAINT_FORCED_MODULE, ...)`；`MODULE_LICENSE` 不是 GPL 兼容时用 `EXPORT_SYMBOL_GPL` 会失败/污染 taint；使用 `module_param_unsafe()` 也会 taint。taint 位会出现在 `/proc/modules` 行尾的 `(...)` 标志和 `dmesg` 的 oops 报告里，用于事后判断“这个内核脏了没有”。

## Observing Modules: procfs and sysfs

`kernel/module/procfs.c` 的 `m_show()` 给出 `/proc/modules` 每行的字段：

```c
	seq_printf(m, "%s %u", mod->name, size);
	print_unload_info(m, mod);

	/* Informative for users. */
	seq_printf(m, " %s",
		   mod->state == MODULE_STATE_GOING ? "Unloading" :
		   mod->state == MODULE_STATE_COMING ? "Loading" :
		   "Live");
	/* Used by oprofile and other similar tools. */
	value = m->private ? NULL : mod->mem[MOD_TEXT].base;
	seq_printf(m, " 0x%px", value);
```

格式注释写着 `modulename size refcount deps address`；`size` 是七类内存总和；`refcount` 是 `module_refcount()`（`CONFIG_MODULE_UNLOAD` 关闭时为 `-`）；`deps` 是 `mod->source_list` 中依赖它的模块名逗号列表，若模块有 init 无 exit 会标 `[permanent]`；状态为 Live/Loading/Unloading；地址受 `kallsyms_show_value()` 控制，非特权用户看到 `0x0`。读 `/proc/modules` 时 `m_start()`/`m_stop()` 持 `module_mutex`，因此看到的是列表一致快照。

`sysfs.c` 在 `/sys/module/<name>/` 下提供：

- `refcnt`、`initstate`、`coresize`、`initsize`、`taint`、`uevent` 等 `module_attribute`；
- `parameters/`：每个 `module_param` 一个文件（权限由 `perm` 决定，`0` 不创建）；
- `holders/`：指向依赖此模块的模块符号链接（`module_use` 关系）；
- `sections/`：各 ELF 段最终地址（`add_sections_attrs()`）；
- `notes/`：`SHT_NOTE` 段内容（`add_notes_attrs()`，如 build-id）。

这些属性在 `load_module()` 里 `mod_sysfs_setup()` 建立，在 `do_init_module()` 之后随 `kobject_uevent(KOBJ_ADD)` 通知用户态；卸载时 `mod_sysfs_teardown()` 删除。写参数经过 `param_lock` 与 `param_ops_*->set()` 校验，因此运行时 `echo 1 > /sys/module/xxx/parameters/enable` 与启动参数走同一套类型检查逻辑。

## When to Use LKM vs Built-in vs eBPF

| 维度 | LKM（.ko） | built-in（编入内核） | [eBPF](/docs/CS/OS/Linux/Tools/eBPF.md) |
| --- | --- | --- | --- |
| 装载 | 运行时 insmod/modprobe | 随内核启动 | 运行时 `bpf()` 加载 |
| 权限 | 完整内核态能力 | 完整内核态能力 | verifier + helper + hook 约束 |
| 安全 | 需 root/签名，无沙箱，签名与 lockdown 联动 | 随镜像可信 | 加载期静态证明，运行时受限 |
| 典型用途 | 设备驱动、文件系统、协议、加密 | 启动必需：根文件系统驱动、调度器 | 观测、网络过滤、安全策略、调度扩展 |
| 跨版本 | vermagic/CRC 严格绑定 | 与内核同编译 | CO-RE + BTF 可跨版本 |
| 风险 | 可直接 panic、UAF 整个内核 | 同左 | verifier 拦截大部分错误 |

选择原则很朴素：**要新增硬件驱动、文件系统或深度改内核行为，用 LKM；要立刻启动就可用（根文件系统、早期控制台），必须 built-in；只想观测、过滤、做轻量策略，优先 eBPF**。模块化也有代价：模块需要单独签名、跟随内核升级重编、卸载路径要自己维护引用计数；因此内核核心与启动必需件越来越倾向于编进主线镜像，把“可选硬件/协议”留给模块。

## Debugging Module Loading

模块加载失败时，先看 `dmesg` 的报错类别：

- `Unknown symbol foo (err -2)`：符号未导出或拼写/命名空间不对；用 `grep foo /proc/kallsyms` 或 `nm vmlinux | grep foo` 确认是否 `EXPORT_SYMBOL`。
- `disagrees about version of symbol foo`：CRC 不匹配——头文件与内核不配套，重新在目标 build 目录编译。
- `version magic '...' should be '...'`：vermagic 不符，核对 `uname -r` 与 `/lib/modules/$(uname -r)/build`。
- `module verification failed` / `Key was rejected by service`：签名或 Secure Boot 策略拦截；`modinfo -F signer`、`/proc/keys` 查看。
- `module is blacklisted`：检查 `/proc/cmdline` 里的 `module_blacklist=`。
- `Invalid module format`（`-ENOEXEC`）：ELF 结构/结构体版本/vermagic 任一失败。
- `/proc/modules` 状态停留在 `Loading`：init 函数阻塞或死锁；用 `echo t > /proc/sysrq-trigger` 看栈，`initcall_debug` 观察 initcall 耗时。

常用命令：`modinfo xxx.ko`（license、vermagic、depends、parm、alias、signer）、`lsmod`、`cat /proc/modules`、`dmesg | tail -50`、`cat /sys/module/xxx/parameters/*`、`cat /sys/module/xxx/sections/.text`。`CONFIG_MODULE_DEBUG`/`CONFIG_MODULE_STATS` 打开后还可在 debugfs 查看模块加载统计、失败原因与重复加载尝试。

## Summary

| 阶段 | 关键函数/对象 | 要点 |
| --- | --- | --- |
| 入口 | `init_module` / `finit_module` | `CAP_SYS_MODULE`、`modules_disabled`、同 inode 幂等去重 |
| 校验 | `module_sig_check`、`elf_validity_cache_copy`、`early_mod_check` | 签名→ELF→黑名单/struct 版本/vermagic/重名 |
| 布局 | `layout_sections`、`move_module`、`module_memory_alloc` | 七类内存、execmem、段偏移打包 `sh_entsize` |
| 重定位 | `simplify_symbols`、`apply_relocations` | `__ksymtab` 解析、CRC/GPL/命名空间、`ref_module` |
| 成形 | `complete_formation` | RO/NX/ROX，state→COMING |
| 启动 | `parse_args`、`mod_sysfs_setup`、`do_init_module` | 参数/sysfs、`do_one_initcall`、成功→LIVE、释放 init 段 |
| 卸载 | `delete_module`、`free_module` | 依赖/状态/引用计数检查、`mod->exit()`、RCU 摘链、分步释放 |

## Links

- [module (development)](/docs/CS/OS/Linux/module/module.md)
- [module 目录枢纽](/docs/CS/OS/Linux/module/README.md)
- [Linux](/docs/CS/OS/Linux/Linux.md)
- [eBPF](/docs/CS/OS/Linux/Tools/eBPF.md)
- [udev](/docs/CS/OS/Linux/dev/udev.md)
- [sysfs](/docs/CS/OS/Linux/fs/sysfs.md)
- [RCU](/docs/CS/OS/Linux/Lock/RCU.md)

## References

1. [Kernel source: kernel/module/main.c (v7.2.7)](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/kernel/module/main.c?h=v7.2.7)
2. [Kernel source: kernel/module/kmod.c (v7.2.7)](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/kernel/module/kmod.c?h=v7.2.7)
3. [Kernel source: include/linux/module.h (v7.2.7)](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/include/linux/module.h?h=v7.2.7)
4. [Kernel documentation: Module signing](https://docs.kernel.org/admin-guide/module-signing.html)