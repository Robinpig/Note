## Introduction

内核要在**不重启、不重新编译、不可信程序也不能破坏内核**的前提下扩展能力，eBPF 是 Linux 给出的答案：它把一段受限字节码放进内核里的虚拟机执行，用 verifier 在加载前证明安全，再用 JIT 把它变成机器码。对使用者来说它是"内核可编程"；对内核来说，它是**一套带类型检查的虚拟机 + 事件钩子 + 共享数据通道**。

前面 [Tools/eBPF.md](/docs/CS/OS/Linux/Tools/eBPF.md) 与 [Tools/BPF.md](/docs/CS/OS/Linux/Tools/BPF.md) 站在工具视角讲"怎么用 bpftrace、libbpf、bpftool"；本页换到实现视角，按 **7.2.7 源码**回答四个问题：程序怎么被验证、map 与 ringbuf 怎么共享数据、BTF 怎么让程序跨内核版本复用、程序怎么挂到内核钩子上。调度器方向的具体用法见 [sched_ext](/docs/CS/OS/Linux/proc/sched_ext.md)，安全策略方向见 [LSM](/docs/CS/OS/Linux/Security/LSM.md)。

<div style="text-align: center;">

![eBPF 内核实现](./img/linux-ebpf-arch.svg)

</div>

<p style="text-align: center;">图 1. eBPF 内核实现：上排是 bpf() 加载主链，中排拆开 verifier 状态机与 maps/ringbuf，下排是 BTF、trampoline 与 JIT 三块周边机制。</p>

## Program Model

一个 eBPF 程序就是一段 `struct bpf_insn` 数组：11 个通用寄存器（R1–R10，其中 R10 是只读栈帧指针）、最多 512 字节的栈、一个上下文指针放在 R1。程序不能直接调用任意内核函数，只能调用：

- **helper**：由 prog type 的 `bpf_verifier_ops->get_func_proto()` 暴露，参数类型由 `struct bpf_func_proto` 约束；
- **kfunc**：用 BTF 描述签名、由 BTF ID 集合标记的内核函数，比 helper 更易扩展；
- **子程序**：同一程序内的 BPF-to-BPF 调用，verifier 会为每个子程序建独立栈帧与类型状态。

每种 prog type（XDP、kprobe、cgroup、LSM、sched_ext 等）都有一份 `struct bpf_verifier_ops`，verifier 靠它回答三件事：这个上下文偏移能不能读写（`is_valid_access`）、能调哪些 helper（`get_func_proto`）、能否通过 BTF 指针访问某个结构体字段（`btf_struct_access`）。

```c
struct bpf_verifier_ops {
	/* return eBPF function prototype for verification */
	const struct bpf_func_proto *
	(*get_func_proto)(enum bpf_func_id func_id,
			  const struct bpf_prog *prog);

	bool (*is_valid_access)(int off, int size, enum bpf_access_type type,
				const struct bpf_prog *prog,
				struct bpf_insn_access_aux *info);
```

上面是 `include/linux/bpf.h` 里的核心三个回调；同一个结构体后面还有 `gen_prologue`、`gen_epilogue`、`convert_ctx_access` 与 `btf_struct_access`。**prog type 决定"你能看什么、能调什么"，verifier 只是按这张表逐条核对。**

## Load Path

用户态通过 `bpf(BPF_PROG_LOAD, ...)` 进入 `kernel/bpf/syscall.c` 的 `bpf_prog_load()`。7.2.7 里加载权限不再只看进程有没有 `CAP_BPF`，还可以带一个 **bpf_token**（`BPF_F_TOKEN_FD`）：token 是一个受限的授权对象，可限制允许的 command 与 prog type。核心判断片段如下：

```c
	bpf_prog_load_fixup_attach_type(attr);

	if (attr->prog_flags & BPF_F_TOKEN_FD) {
		token = bpf_token_get_from_fd(attr->prog_token_fd);
		if (IS_ERR(token))
			return PTR_ERR(token);
		/* if current token doesn't grant prog loading permissions,
		 * then we can't use that token, so ignore it and rely on
		 * system-wide capabilities checks
		 */
		if (!bpf_token_allow_cmd(token, BPF_PROG_LOAD) ||
		    !bpf_token_allow_prog_type(token, attr->prog_type,
					       attr->expected_attach_type)) {
			bpf_token_put(token);
			token = NULL;
		}
	}

	bpf_cap = bpf_token_capable(token, CAP_BPF);
```

加载成功后，`bpf_prog_select_runtime()` 决定这段程序怎么执行——优先 JIT，失败则回落到解释器（但某些类型强制要求 JIT）：

```c
struct bpf_prog *__bpf_prog_select_runtime(struct bpf_verifier_env *env,
					   struct bpf_prog *fp,
					   int *err)
{
	/* In case of BPF to BPF calls, verifier did all the prep
	 * work with regards to JITing, etc.
	 */
	bool jit_needed = fp->jit_required;

	if (fp->bpf_func)
		goto finalize;

	if (!bpf_prog_select_interpreter(fp))
		jit_needed = true;
```

真正决定"能不能跑"的是下一步的 verifier：`bpf_check()`。

## Verifier

### Main Pipeline

7.2.7 的 verifier 已经不是单个 `verifier.c` 包打天下：`kernel/bpf/cfg.c` 做控制流图检查与强连通分量（SCC），`states.c` 做状态访问与剪枝，`backtrack.c` 做精度回溯，`const_fold.c` 做常量折叠。`bpf_check()` 先准备 `bpf_verifier_env`，再按固定顺序跑预处理，最后才进入逐指令模拟：

1. **BTF 与子程序准备**：解析 BTF、补全 subprog / kfunc、检查子程序边界；
2. **CFG 与数据流预处理**：`bpf_check_cfg()` 标记 `might_sleep`、`changes_pkt_data`、`might_throw` 等子程序属性，`bpf_compute_postorder()`、`bpf_compute_scc()`、`bpf_compute_live_registers()` 给后面的剪枝与精度分析铺路；
3. **主程序与子程序模拟**：`do_check_main()`、`do_check_subprogs()` 逐条模拟指令，维护寄存器与栈状态；
4. **后处理**：删除死代码、移除 fastcall 的 spill/fill、检查最大栈深、把上下文访问改写成目标架构可读的形式。

`struct bpf_verifier_env` 是整个过程的中枢：

```c
struct bpf_verifier_env {
	u32 insn_idx;
	u32 prev_insn_idx;
	struct bpf_prog *prog;		/* eBPF program being verified */
	const struct bpf_verifier_ops *ops;
	struct module *attach_btf_mod;	/* The owner module of prog->aux->attach_btf */
	struct bpf_verifier_stack_elem *head; /* stack of verifier states to be processed */
	int stack_size;			/* number of states to be processed */
	bool strict_alignment;		/* perform strict pointer alignment checks */
	bool test_state_freq;		/* test verifier with different pruning frequency */
	bool test_reg_invariants;	/* fail verification on register invariants violations */
	struct bpf_verifier_state *cur_state; /* current verifier state */
	/* Search pruning optimization, array of list_heads for
	 * lists of struct bpf_verifier_state_list.
	 */
	struct list_head *explored_states;
```

`explored_states` 是按指令下标分桶的哈希表：每条分支走到跳转目标时， verifier 会在对应桶里找是否见过等价状态。见过的直接剪掉，否则继续模拟并记录新状态——这就是**状态修剪**（state pruning）。

### State Pruning and Precision Backtracking

状态等价不是"寄存器值完全相同"，而是"旧状态覆盖新状态"：旧状态里的 scalar 范围更宽或相同、指针类型兼容、活跃位一致，就可以用旧状态代表新状态。7.2.7 的 `bpf_is_state_visited()` 先做启发式判断，再逐个比较：

```c
int bpf_is_state_visited(struct bpf_verifier_env *env, int insn_idx)
{
	struct bpf_verifier_state_list *new_sl;
	struct bpf_verifier_state_list *sl;
	struct bpf_verifier_state *cur = env->cur_state, *new;
	bool force_new_state, add_new_state, loop;
	int n, err, states_cnt = 0;
	struct list_head *pos, *tmp, *head;

	force_new_state = env->test_state_freq || bpf_is_force_checkpoint(env, insn_idx) ||
			  /* Avoid accumulating infinitely long jmp history */
			  cur->jmp_history_cnt > 40;

	/* bpf progs typically have pruning point every 4 instructions
	 * http://vger.kernel.org/bpfconf2019.html#session-1
	 * Do not add new state for future pruning if the verifier hasn't seen
	 * at least 2 jumps and at least 8 instructions.
```

注释里的启发式说明了工程取舍：**不是每个分支点都存状态**，否则状态数会爆炸；至少经过 2 次跳转、8 条指令后才值得建剪枝点。真要比较时，`states_equal()` 会按 `RANGE_WITHIN`、`EXACT`、`NOT_EXACT` 三种精度判定；只有旧状态确实覆盖当前状态才剪枝。

剪枝带来的风险是"误拒"：为了让它精确，verifier 需要知道哪些寄存器位真正被后续指令读取。`bpf_mark_chain_precision()` 从使用点沿 def-use 链往回标记，只让必要的位保持精确，其余位允许放宽——这就是 `backtrack.c` 的职责，也是"同一程序换个写法有时过有时不过"的根源。

### What the Verifier Proves

用通俗的话说，verifier 在加载前证明四件事：

- **内存安全**：每次内存访问都落在合法对象内——栈帧、map value、包数据、上下文或 BTF 指针；
- **初始化安全**：读寄存器或栈槽前一定写过；
- **控制流安全**：没有越界跳转、没有无限循环（有界循环由 SCC/迭代次数检查）；
- **调用安全**：helper/kfunc 的参数类型、睡眠上下文、返回类型都符合 prog type 的声明。

它**不证明**程序逻辑正确，也不替你消除侧信道：`bypass_spec_v1/v4` 这类特权选项只对有权限的调用者开放，普通程序仍要接受 Spectre 缓解。

## Maps and Ringbuf

### The Generic Map Header

map 是内核与用户态、不同 BPF 程序之间共享数据的入口。所有 map 类型共享同一个头部 `struct bpf_map`，再用 `ops` 指向具体实现：

```c
struct bpf_map {
	u8 sha[SHA256_DIGEST_SIZE];
	u32 excl;
	const struct bpf_map_ops *ops;
	struct bpf_map *inner_map_meta;
#ifdef CONFIG_SECURITY
	void *security;
#endif
	enum bpf_map_type map_type;
	u32 key_size;
	u32 value_size;
	u32 max_entries;
	u64 map_extra; /* any per-map-type extra fields */
	u32 map_flags;
	u32 id;
	struct btf_record *record;
```

`array`、`hash`、`per-cpu`、`local storage`、`stack/queue`、`arena`、`insn_array` 等类型各自在 `kernel/bpf/*map*.c` 里实现 `map_lookup_elem`、`map_update_elem`、`map_delete_elem` 等回调。用户态走 `BPF_MAP_LOOKUP_ELEM` / `BPF_MAP_UPDATE_ELEM`，BPF 程序走 helper（如 `bpf_map_lookup_elem()`），但最终都落到同一张 `bpf_map_ops` 表。

### Ringbuf

`BPF_MAP_TYPE_RINGBUF` 是 5.8 之后替代 perf ring buffer 的流式通道，7.2.7 的实现集中在 `kernel/bpf/ringbuf.c`。它的关键设计是**生产者/消费者指针与数据分页映射**：用户态只读 producer（或只写 consumer，取决于生产者是谁），内核用原子计数与记录头的 BUSY/DISCARD 位协调并发。核心提交逻辑：

```c
static void bpf_ringbuf_commit(void *sample, u64 flags, bool discard)
{
	unsigned long rec_pos, cons_pos;
	struct bpf_ringbuf_hdr *hdr;
	struct bpf_ringbuf *rb;
	u32 new_len;

	hdr = sample - BPF_RINGBUF_HDR_SZ;
	rb = bpf_ringbuf_restore_from_rec(hdr);
	new_len = hdr->len ^ BPF_RINGBUF_BUSY_BIT;
	if (discard)
		new_len |= BPF_RINGBUF_DISCARD_BIT;

	/* update record header with correct final size prefix */
	xchg(&hdr->len, new_len);

	/* if consumer caught up and is waiting for our record, notify about
	 * new data availability
	 */
	rec_pos = (void *)hdr - (void *)rb->data;
	cons_pos = smp_load_acquire(&rb->consumer_pos) & rb->mask;

	if (flags & BPF_RB_FORCE_WAKEUP)
		irq_work_queue(&rb->work);
	else if (cons_pos == rec_pos && !(flags & BPF_RB_NO_WAKEUP))
		irq_work_queue(&rb->work);
}
```

一次写入分三步：`bpf_ringbuf_reserve()` 抢到一段连续记录并把头部标 BUSY；程序往里写数据；`bpf_ringbuf_submit()` 调 `bpf_ringbuf_commit()` 用 `xchg` 清 BUSY。只有"消费者正好等在最早那条记录上"或明确要求强制唤醒时才排 `irq_work`，避免每条记录都触发中断。overwrite 模式另有 `overwrite_pos`，按记录边界覆盖最旧数据，适合只关心最新状态的场景。

## BTF and CO-RE

BPF 程序要读内核结构体（例如 `task_struct` 的字段偏移），但不同内核版本的字段位置会变。BTF（BPF Type Format）把类型、函数、枚举编码进可读的 `.BTF` 段，内核在 `/sys/kernel/btf/vmlinux` 暴露 vmlinux 的 BTF，模块用 **split BTF** 挂在 base BTF 上：

```c
struct btf {
	void *data;
	struct btf_type **types;
	u32 *resolved_ids;
	u32 *resolved_sizes;
	const char *strings;
	void *nohdr_data;
	struct btf_header hdr;
	u32 nr_types; /* includes VOID for base BTF */
	u32 named_start_id;
	u32 types_size;
	u32 data_size;
	refcount_t refcnt;
	u32 id;
	struct rcu_head rcu;
	struct btf_kfunc_set_tab *kfunc_set_tab;
	struct btf_id_dtor_kfunc_tab *dtor_kfunc_tab;
	struct btf_struct_metas *struct_meta_tab;
	struct btf_struct_ops_tab *struct_ops_tab;
	struct btf_layout *layout;

	/* split BTF support */
	struct btf *base_btf;
	u32 start_id; /* first type ID in this BTF (0 for base BTF) */
	u32 start_str_off; /* first string offset in this BTF (0 for base BTF) */
```

内核加载时用 `btf_parse_vmlinux()` 解析 vmlinux BTF，`btf_check_all_types()` 检查每个类型引用的 ID、大小、成员是否合法。用户态 libbpf 做的**CO-RE 重定位**则是在 `BPF_PROG_LOAD` 之前：它读目标内核的 BTF，把程序里的"访问 `task_struct->pid`"改写为"按当前内核布局计算的偏移"，再把结果交给内核；内核不替你做重定位，只用 BTF 校验 `attach_btf_id`、kfunc 与 `struct_ops` 的类型签名。

BTF 还支撑三件现代机制：**kfunc** 调用、**BPF_PROG_TYPE_STRUCT_OPS**（把 BPF 实现的回调表注册成内核对象，如 `sched_ext`、TCP congestion control）、**BPF LSM** 的钩子 ID 列表。

## Attach Points and Trampoline

BPF 程序不是挂上就完事：不同挂点有不同生命周期、参数传递与并发规则。最常见三类：

- **直接调用型**：XDP 挂在网卡收包路径、cgroup 挂在 `cgroup_bpf`、socket filter 挂在 socket、kprobe/perf event 挂在 tracepoint；
- **trampoline 型**：fentry / fexit / fmod_ret / LSM 程序通过 `struct bpf_trampoline` 挂到目标函数。`bpf_trampoline` 按目标 IP/key 共享，一个 trampoline 可挂多个程序，更新时重建 image 再原子替换；
- **struct_ops 型**：把一组 BPF 回调注册成内核的 `struct_ops`（例如 `sched_ext_ops`），内核按操作表的函数指针直接调用 BPF 程序。

trampoline 的核心字段把"挂点"与"程序列表"分开：

```c
struct bpf_trampoline {
	/* hlist for trampoline_key_table */
	struct hlist_node hlist_key;
	/* hlist for trampoline_ip_table */
	struct hlist_node hlist_ip;
	struct ftrace_ops *fops;
	refcount_t refcnt;
	u32 flags;
	u64 key;
	unsigned long ip;
	struct {
		struct btf_func_model model;
		void *addr;
		bool ftrace_managed;
	} func;
```

LSM 挂点最能说明"弱符号 + BTF + trampoline"的组合：`kernel/bpf/bpf_lsm.c` 用宏为每个 LSM hook 生成一个 `bpf_lsm_<hook>` 的弱函数，只有 BPF 程序挂上时才执行，否则返回默认值：

```c
#define LSM_HOOK(RET, DEFAULT, NAME, ...)	\
__weak noinline RET bpf_lsm_##NAME(__VA_ARGS__)	\
{						\
	return DEFAULT;				\
}

#include <linux/lsm_hook_defs.h>
#undef LSM_HOOK

#define LSM_HOOK(RET, DEFAULT, NAME, ...) BTF_ID(func, bpf_lsm_##NAME)
BTF_SET_START(bpf_lsm_hooks)
#include <linux/lsm_hook_defs.h>
#undef LSM_HOOK
BTF_SET_END(bpf_lsm_hooks)
```

`bpf_lsm_hooks` 是一个 BTF ID 集合，verifier 与 attach 路径用它确认"这个程序挂的钩子确实支持 BPF LSM"；`bpf_lsm_disabled_hooks`、`bpf_lsm_current_hooks`、`bpf_lsm_locked_sockopt_hooks` 则各自处理不允许挂、跟随 current cgroup、需要持锁的例外钩子。

## JIT and Runtime Safety

在 x86 上，`arch/x86/net/bpf_jit_comp.c` 的 `bpf_int_jit_compile()` 采用**多趟收敛**：先不分配镜像、只估算每条指令长度；等 `proglen` 稳定后再调用 `bpf_jit_binary_pack_alloc()` 分配 RW 缓冲与 RO+X 镜像，最后用 `bpf_jit_binary_pack_finalize()` 把 RW 内容复制到只读镜像。`MAX_PASSES` 是 20，最后几趟预留填充，避免跳转距离在最后一刻变化。

为什么这么绕？因为内核代码段必须 W^X：JIT 写的时候不能可执行，执行的时候不能可写。7.2.7 的 `bpf_prog_pack` 分配器把多个程序打进同一个大页包，减少模块内存碎片；`bpf_arch_text_copy()` 负责从 RW 缓冲区复制到 RO 镜像。JIT 失败时，若 `jit_required` 为假就退回解释器；若为真，加载直接失败。

## Kernel Programmability Beyond Tracing

eBPF 早就不只是"抓包/跟踪"：7.2.7 里它在调度器方向已经形成完整接口。`sched_ext` 的 `struct sched_ext_ops` 把调度策略拆成回调，核心四件是：

- `select_cpu(p, prev_cpu, wake_flags)`：任务唤醒时选一个目标 CPU；
- `enqueue(p, enq_flags)`：把任务放进 BPF 调度器或 DSQ；
- `dequeue(p, deq_flags)`：任务离开队列或优先级变化时摘除；
- `dispatch(cpu, prev)`：CPU 本地队列空时补充任务。

源码在 `kernel/sched/ext/`，其中 `struct sched_ext_ops` 的注释明确了一条约束：`enqueue` 如果既没有直接插入 DSQ、也没有交给 BPF 调度器后续 dispatch，任务就会**停住**——可编程不等于可以不负责任。更完整的调度器生命周期与看门狗回退见 [sched_ext](/docs/CS/OS/Linux/proc/sched_ext.md)。

## Reading Guide

读 7.2.7 eBPF 源码时建议按这条路径：

1. 先看 `kernel/bpf/verifier.c` 的 `bpf_check()` 主流程，知道每个阶段谁调用谁；
2. 再看 `states.c` 的 `bpf_is_state_visited()` 与 `states_equal()`，理解"剪枝为什么快、为什么可能误拒"；
3. 想看数据面就看 `kernel/bpf/syscall.c` 的 `map_create()` / `bpf_prog_load()`，再跳到 `arraymap.c`、`hashtab.c`、`ringbuf.c`；
4. 想看挂接就看 `kernel/bpf/trampoline.c` 与 `kernel/bpf/bpf_lsm.c`；
5. 调度器方向直接读 `kernel/sched/ext/internal.h` 的 `struct sched_ext_ops` 注释。

## Links

- [Linux](/docs/CS/OS/Linux/Linux.md)
- [eBPF 工具视角](/docs/CS/OS/Linux/Tools/eBPF.md)
- [BPF](/docs/CS/OS/Linux/Tools/BPF.md)
- [sched_ext](/docs/CS/OS/Linux/proc/sched_ext.md)
- [LSM](/docs/CS/OS/Linux/Security/LSM.md)
- [Network](/docs/CS/OS/Linux/net/README.md)

## References

1. [BPF Documentation](https://docs.kernel.org/bpf/index.html)
2. [BPF Verifier](https://docs.kernel.org/bpf/verifier.html)
3. [BPF Type Format](https://docs.kernel.org/bpf/btf.html)
4. [BPF Ring Buffer](https://docs.kernel.org/bpf/ringbuf.html)
5. [Linux 7.2.7 verifier.c](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/kernel/bpf/verifier.c?h=v7.2.7)
6. [Linux 7.2.7 states.c](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/kernel/bpf/states.c?h=v7.2.7)