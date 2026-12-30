## Version Baseline

> [!NOTE]
> **版本口径**：本篇以 **JDK 25 LTS**（HotSpot 源码 tag `jdk-25.0.5-ga`）为唯一基线。最容易写错的三处先钉死：
>
> 1. **线程栈大小只有 `ThreadStackSize`**：`-Xss` 经 `Arguments::parse_xss` 换算为 KB 后写入该 flag，全树没有 `StackSize` 这个独立旧名。
> 2. **紧凑对象头在 JDK 25 是可选实验特性**：`UseCompactObjectHeaders` 默认 `false`，`markWord.hpp` 的紧凑布局把 narrow klass 放进 markWord 高位（`klass_shift = 42`，高 22 位）；它只改堆对象头，不改栈槽宽度，LP64 上一个栈槽仍是 8 字节。
> 3. **守卫与水位都已换代**：JDK 8 往守卫页写 trap 指令的 `os::guard_page` 已不存在，现役是 `os::guard_memory` → `mprotect(PROT_NONE)`；`StackWatermarkKind` 只剩 `gc` 一种，JDK 21–24 的多种 kind 已收口。
>
> 详见 [JVM 版本基线](/docs/CS/Java/JDK/JVM/JVM.md?id=version-baseline)。

## Introduction

JVMS 把虚拟机栈定义为线程私有、后进先出的帧栈：每次 Java 方法调用压入一个 [Stack Frame](/docs/CS/Java/JDK/JVM/Runtime_Data_Area.md)，返回或异常退出时弹出。规范只说"每个线程一个栈、栈里是帧"，没有规定它必须连续、由谁分配、溢出时怎样表现；这些全是 HotSpot 的实现选择，也是本页要拆开的部分。

从源码看，所谓"线程栈"至少要分四层来理解：

- **一段平台栈**：`os::create_thread` 向 pthread 申请的连续虚拟区间，长度由 `-Xss` / `ThreadStackSize` 决定，创建后一般不再增长。
- **一套边界机制**：低地址端的 red / yellow / reserved 守护区、其上方的 shadow 探测区、栈入口的 stack banging，以及 `StackOverflowError` 与进程崩溃之间的分流。
- **一组帧视图**：`frame` 值类只是 `sp / pc / cb / oop_map` 几个指针；真正的帧布局写在栈内存里，GC 靠 OOPMap 与固定槽位识别引用。
- **一种打破连续性的机制**：Loom 把虚拟线程栈搬进堆上的 `StackChunk` 链，freeze / thaw 把"连续栈"变成可拼接的两段。

源码层帧与 vframe 体系见 [frame](/docs/CS/Java/JDK/JVM/frame.md)，字节码执行视角见 [interpreter](/docs/CS/Java/JDK/JVM/interpreter.md)。

## Mental Model

先把整页压成一条因果链，后面的章节都是这条链上的展开：

1. **先有区间**：线程启动时拿到 `[stack_end, stack_base)` 的连续虚拟内存；`stack_base` 是高地址端，栈向低地址增长。
2. **再划边界**：从 `stack_end` 起依次是 red、yellow、reserved 三段守卫区，再往上是 shadow 区；red + yellow + reserved 合称 guard zone，整段不映射可写页。
3. **入口检查**：Java 方法入口用 stack banging 按页"摸"下去，或先用 `shadow_zone_growth_watermark` 判断这段是否已经探过；踩进 `PROT_NONE` 触发 SIGSEGV。
4. **信号裁决**：`os::Posix::handle_stack_overflow` 看故障地址落在 yellow/reserved 还是 red：前者把控制权交给 `SharedRuntime` 构造 `StackOverflowError`，后者解除保护后走常规崩溃路径。
5. **运行时使用**：正常执行时帧按固定布局排在栈上；GC / 栈遍历按 `frame` 链走帧，用 OOPMap 判断每个槽是不是 oop。
6. **增量与搬移**：并发 GC 用栈水位逐帧处理根；虚拟线程挂起时先结清水位，再把连续栈段冻结成堆上 chunk 链。

## Thread Stack Address Space

以 x86_64 Linux 默认配置为例，`StackRedPages = 1`、`StackYellowPages = 2`、`StackReservedPages = 1`、`StackShadowPages = 20`，四个 flag 的单位都是 **4KB 页**，实际系统页更大时由 `StackOverflow::initialize_stack_zone_sizes` 用 `align_up(pages * 4K, os::vm_page_size())` 向上对齐到实际页。从低地址到高地址依次是：

- `stack_end()`：最低地址，页对齐，也是整段线程栈的底。
- **red zone**：最靠近栈底的 1 页，踩进来意味着异常处理自身也把栈用完了，不可恢复。
- **yellow zone**：2 页（Windows 3 页），Java 帧在这里触发可恢复的 `StackOverflowError`。
- **reserved zone**：1 页（Windows 0 页），给 `@ReservedStackAccess` 标注的方法留出的最后一段栈。
- **shadow zone**：20 页（Win64 8 页、debug 构建再加），不被保护，只作为 bang 探测的缓冲深度。
- `stack_base()`：最高地址，初始的 `shadow_zone_growth_watermark` 就指向这里。

几组派生边界都由 `StackOverflow` 计算：

```cpp
stack_reserved_zone_base() = stack_end + red + yellow + reserved;
stack_guard_zone_size()   = red + yellow + reserved;
stack_shadow_zone_size()  = StackShadowPages * 4K 对齐后的值;
// initialize(base, end) 调：
_stack_overflow_limit = stack_end + MAX2(stack_guard_zone_size(), stack_shadow_zone_size());
_shadow_zone_safe_limit = stack_end + stack_guard_zone_size() + stack_shadow_zone_size();
_shadow_zone_growth_watermark = stack_base();
```

`StackOverflow::stack_available(cur_sp)` 在守卫启用时以 `stack_reserved_zone_base()` 为下界，返回 `cur_sp - stack_reserved_zone_base()`（`cur_sp` 更低则返回 0）；也就是说，reserved zone 以下不计入"还能安全使用的栈"。

![线程栈地址空间与各边界](./img/stack-address-space-sketch.svg)

<p style="text-align: center;">图 1. 线程栈地址空间与各边界：读法是从上往下看高地址端的 `stack_base`、growth watermark、`safe_limit` 分界线，再看 `stack_overflow_limit` 落在 guard 与 shadow 谁更大之后，最后到低地址端按 red → yellow → reserved 顺序理解三段守护区，右侧标注是每个边界对应的源码取值公式。</p>

为什么需要 `stack_overflow_limit` 与 `safe_limit` 两个点？前者是较早的历史检查点，等于 guard 与 shadow 两者较大值加上栈底；后者才是"入口检查进入被调方法前至少要剩余多少"的语义边界：`stack_end + guard + shadow`。理解这一点，看后面 `call_helper` 的预检和解释器水位就不会把两者混成一个数。

## Stack Sizing and Guard Lifecycle

### ThreadStackSize 的来源与平台默认值

`os::create_thread` 不会直接用 `-Xss` 的原始字符串：`Arguments::parse_xss` 先把用户值和平台上下限做校验，换算成 KB 写进 `ThreadStackSize`（内部单位 1024 字节，最大值 1 GiB），0 表示沿用系统默认。各平台默认值（KB）如下：

| 平台 | ThreadStackSize | VMThreadStackSize | CompilerThreadStackSize |
| :-- | :-- | :-- | :-- |
| linux-x86_64 | 1024 | 1024 | 1024 |
| linux-aarch64 | 2040 | 2040 | 2040 |
| macos-aarch64 | 2048 | 2048 | 2048 |
| macos-x86_64 | 1024 | 1024 | 1024 |
| windows-x64 | 0，用系统默认 | 0，用系统默认 | 0，debug 构建 1024 |

linux-aarch64 取 2040KB 是有意比 2MB 大页小两页，源码注释写明防止线程栈被透明大页（THP）合并；Linux 上另有 `THPStackMitigation`（默认 `true`）在 `os::create_thread` 里为 Java/Compiler 线程额外留一页 guard，并在 `stack_size` 恰好是 hugepage 整数倍时再加一页 `vm_page_size()`。

启动期还有一道最小栈校验：`os::set_minimum_stack_sizes` 计算 `平台底座 + guard_zone_size + shadow_zone_size` 并向上页对齐；`-Xss` 小于它时打印 `The Java thread stack size specified is too small. Specify at least ...` 并返回 `JNI_ERR`，JVM 直接放弃启动。这是**配置错误**，不会等到运行期才抛异常。

### 初始化：记录边界、打守卫、留两段 guard

线程栈的生命周期围绕四个动作转：

1. **记录**：`Thread::record_stack_base_and_size()` 调 `os::current_stack_base_and_size()` 拿到 `[base, size)`，对 JavaThread 调 `stack_overflow_state()->initialize(base, end)`，写入 `_stack_base`、`_stack_end` 并计算上面那组 limit / watermark。
2. **打守卫**：`JavaThread::run()` 在真正跑 Java 代码前调用 `create_stack_guard_pages()`；主线程（primordial）在 `Threads::create_vm` 里补做一次。范围是 `[stack_end, stack_end + guard_zone_size)`。
3. **平台实现**：Linux 上 `must_commit_stack_guard_pages()` 返回 true，所以不是直接 `mmap(PROT_NONE)` 一块新映射，而是先 `os::pd_create_stack_guard_pages`：primordial 线程先用 `munmap` 截断旧映射，再 `os::commit_memory(addr, size, !ExecMem)` 走 `mmap(MAP_FIXED)` 把这段提交为可读写（可执行内存则含执行权限）；随后 `os::guard_memory` 调 `mprotect(addr, size, PROT_NONE)`。`guard_memory` 失败会 `vm_exit_out_of_memory(len, OOM_MPROTECT_ERROR, "memory to guard stack pages")`；若在 `must_commit` 阶段提交就失败，则只打 warning 并返回，线程暂时没有 JVM guard。
4. **拆除与恢复**：`remove_stack_guard_pages()` 对 primordial 线程 `munmap`，其他线程 `uncommit_memory`；SOE 展开时逐帧 `reguard_stack(cur_sp)`，只有 `cur_sp > stack_reserved_zone_base()` 才恢复 yellow / reserved 的 `PROT_NONE`，否则 `guarantee` 失败。

为什么会有"两层 guard"？`os::Linux::default_guard_size(thr_type)` 在 `THPStackMitigation` 开启时也会为 java / compiler 线程返回一页，这一页交给 `pthread_attr_setguardsize` 由 glibc 保留，HotSpot 的 JVM guard 是紧接着的另一段。两层的目的相同：避免相邻线程栈的 VMA 被 khugepaged 合并成大页，同时保证越界先 SIGSEGV 而不是悄悄覆盖邻居。`os::create_thread` 的 `pthread_create` 遇 `EAGAIN` 还会做最多 4 次指数退避重试（1ms 起步）。

### 哪些栈会扩容，哪些不会

绝大多数 Java 线程栈在 `pthread_create` 之后固定不变，调用太深只能在入口检查处转向 `StackOverflowError`。两个例外都写在 `os/linux/os_linux.cpp` / `os/posix/os_posix.cpp` 里：

- **主线程**：走 `os::Linux::capture_initial_stack`，从 `RLIMIT_STACK` 推算范围，并处理内核给主线程的 `MAP_GROWSDOWN` 映射；此时栈底守卫是通过 `munmap` 截断原映射后重新提交得到的。
- **附着线程**：用户用 `MAP_GROWSDOWN` 自建线程后 attach 给 JVM，HotSpot 收到 guard 之外的栈地址 SIGSEGV 时，会检查 `osthread()->expanding_stack()`，置位后调用 `os::Linux::manually_expand_stack(thread, addr)` 让内核扩栈，成功则清标志返回继续；递归扩栈（标志已置位）直接 fatal `recursive segv. expanding stack.`。普通 Java 线程不会走这条路。

![线程栈生命周期与守卫页](./img/stack-lifecycle-guard-sketch.svg)

<p style="text-align: center;">图 2. 线程栈生命周期与守卫页：读法是先看左侧四步——由 `-Xss` 定大小、记录 base/end 并初始化 limit、创建 guard pages、退出时拆除与异常展开时 reguard；右侧对照三段容易混为一谈的东西：JVM guard zone 才是 `PROT_NONE` 的保护区，glibc guard 是防 THP 合并的第二层，shadow zone 根本不是保护区而是 bang 探测余量；右下角单独说明主线程与 attach 线程的扩栈来源。</p>

## Stack Banging and the SOE Boundary

HotSpot 检测 Java 栈溢出的主手段不是每条字节码都比较 sp，而是 **stack banging**：每个 Java 方法入口（以及某些需要栈的代码路径）沿栈向下按页写探测，保证栈真的增长到某一页时，必定已经先"摸"过这页。摸到 `PROT_NONE` 的 guard 页，硬件抛 SIGSEGV，信号处理器才有机会介入。共享实现 `AbstractAssembler::generate_stack_overflow_check(frame_size_in_bytes)` 的逻辑很直白：

```cpp
int bang_offset = bang_end_safe; // 从 shadow zone 顶端开始
while (bang_offset <= bang_end) {
  // Need at least one stack bang at end of shadow zone.
  bang_stack_with_offset(bang_offset);
  bang_offset += page_size;
}
```

其中 `bang_end` 通常就是 `stack_shadow_zone_size()`；若当前帧本身大于一页，则还要再向下加 `frame_size`。源码注释同时给出边界：**只有 Java 代码通过 bang 抛 SOE，VM 与 native 代码不检测栈溢出**——这也解释了为什么 shadow zone 必须足够容纳最深的一次 VM/native 调用。

### 解释器与 C2 怎样少做 bang

每次都把整个 shadow 区摸一遍太浪费，于是有两层优化：

- **解释器用 growth watermark**：x86 的 `bang_stack_shadow_pages` 先比较 `rsp` 与 `shadow_zone_growth_watermark`，仍高于水位说明这段之前已经 bang 过，直接跳过；只有低于水位才按 `1..n_shadow_pages` 逐页 bang，最后仅当 `rsp > shadow_zone_safe_limit` 才把 watermark 下调为 `rsp`。水位只降不升，刚好描述"已经探测到的最低安全 sp"。
- **C2 按需省略**：`PhaseOutput::need_stack_bang` 在非 stub、无 Java 调用且 `frame_size_in_bytes <= vm_page_size() >> 3` 时可省略 bang（debug 构建恒 bang）；反优化 / uncommon trap 路径要额外 bang 出解释器接手所需的深度，因此源码注释认为 deopt 时不应出现 SOE。

VM 调用 Java 前还有一次 C++ 侧预检：`JavaCalls::call_helper` 先 `reguard_stack_if_needed()`，再用 `os::stack_shadow_pages_available(THREAD, method, sp)` 判断 `sp > shadow_zone_safe_limit + framesize_in_bytes`。不够时**不进入被调方法**，直接 `Exceptions::throw_stack_overflow_exception(THREAD, __FILE__, __LINE__, method)` 设置 pending exception 后返回；足够则 `os::map_stack_shadow_pages(sp)` 继续。

### SIGSEGV 分流：yellow/reserved 与 red

入口 bang 或运行时访问落进守卫区后，POSIX 信号路径进入 `os::Posix::handle_stack_overflow(thread, addr, pc, ucVoid, stub)`。它先判断 `in_stack_yellow_reserved_zone(addr)`，否则判断 `in_stack_red_zone(addr)`；两段之外（Linux attach 线程）才尝试 `manually_expand_stack`。核心分支如下（节选，省略了错误日志与分支外的 `manually_expand_stack`）：

```cpp
if (overflow_state->in_stack_yellow_reserved_zone(addr)) {
  if (thread->thread_state() == _thread_in_Java) {
    if (!thread->is_vthread_mounted() && overflow_state->in_stack_reserved_zone(addr)) {
      // 取 bang point 的帧，找 @ReservedStackAccess 标注方法
      if (SharedRuntime::look_for_reserved_stack_annotated_method(thread, frame)) {
        overflow_state->disable_stack_reserved_zone();
        overflow_state->set_reserved_stack_activation(frame.sp());
        return true; // 放行 reserved zone
      }
    }
    overflow_state->disable_stack_yellow_reserved_zone();
    *stub = SharedRuntime::continuation_for_implicit_exception(
        thread, pc, SharedRuntime::STACK_OVERFLOW);
  } else {
    // 线程在 VM 或 native 代码中：解除保护后继续
    overflow_state->disable_stack_yellow_reserved_zone();
    return true;
  }
} else if (overflow_state->in_stack_red_zone(addr)) {
  overflow_state->disable_stack_red_zone();
  tty->print_raw_cr("An irrecoverable stack overflow has occurred.");
  return false; // 落入常规 SIGSEGV / hs_err
}
```

几个关键细节：

- **mounted 虚拟线程不享受 reserved zone 放行**：条件是 `!thread->is_vthread_mounted() && in_stack_reserved_zone(addr)`，挂载在载体线程上的虚拟线程即使踩到 reserved 也直接走 SOE 分支。
- **只解除 yellow/reserved，不解除 red**：`disable_stack_yellow_reserved_zone` 把 yellow 与 reserved 一起恢复为可写，方便异常处理程序在栈上继续跑；red 一旦踩到就关掉 red 保护并返回 false，让系统按普通致命信号记录 hs_err。
- **native/VM 线程踩 yellow/reserved 只是继续**：VM 与 native 代码没有栈溢出检测语义，解除保护让它把当前工作做完；如果它继续把栈吃进 red，才进入不可恢复路径。
- **`@ReservedStackAccess` 的查找**从 bang point 帧开始走栈，命中后 `set_reserved_stack_activation(frame.sp())` 记下激活 sp，后续 `enable_stack_reserved_zone` / `reguard_stack` 围绕这个 sp 决定是否重新保护。

`StackOverflowError` 本身的构造刻意避开任何可能再申请栈的动作。`SharedRuntime::throw_StackOverflowError_common(current, delayed)` 直接 `InstanceKlass::cast(StackOverflowError_klass)->allocate_instance(CHECK)`，**不走 Java `<init>` 上调用**；若 `delayed` 为真则写入 `Universe::delayed_stack_overflow_error_message()`；按 `StackTraceInThrowable` 决定是否 `fill_in_stack_trace`；随后 `clear_scopedValueBindings()`、`Atomic::inc(&Exceptions::_stack_overflow_errors)`，最后 `throw_and_post_jvmti_exception`。异常展开穿过已解除保护的 yellow/reserved 区时，每一帧返回都尝试 `reguard_stack`，离开溢出区后再把 `PROT_NONE` 打回去。hs_err 里的 `StackOverflowErrors=<n>` 计数就来自这里。Windows 没有这条 POSIX 信号路，而是把 `EXCEPTION_STACK_OVERFLOW` 在 VEH 里汇入同一个 `continuation_for_implicit_exception`。

![stack banging 与 SIGSEGV 分流](./img/stack-banging-soe-sketch.svg)

<p style="text-align: center;">图 3. stack banging 与 SIGSEGV 分流：读法是左侧从 Java 方法入口开始，沿"查 watermark → 判断是否跳过 → 逐页 bang → 检查 safe_limit → 进入方法体"走完快路径，再看底部 `JavaCalls::call_helper` 的 C++ 预检；右侧从 `addr` 落在哪个区出发，yellow/reserved 在 Java 帧走 SharedRuntime 抛 SOE、在 VM/native 帧解除保护继续，red 直接返回 false 落入常规 SIGSEGV，最后看底部的 SOE 构造与 reserved zone 激活。</p>

## Frame Layout and Stack Walking

### frame 只是几个指针

`frame` 是一个值语义的轻量句柄，不是"一块内存"。`share/runtime/frame.hpp` 中它的字段包括：`union { intptr_t* _sp; int _offset_sp; }`、`address _pc`、`mutable CodeBlob* _cb`、`mutable const ImmutableOopMap* _oop_map`、三态 `deopt_state`、`bool _on_heap`，debug 构建再加 `_frame_index`；x86 另外有 `_fp / _offset_fp` 与 `_unextended_sp / _offset_unextended_sp` 两组 union，aarch64 有 `_sp_is_trusted`。没有虚表，拷贝就是拷贝这几个字。

其中最容易混淆的是三个 sp 访问器：

- `sp()`：硬件意义的 raw sp，帧扩展/适配器调整后的当前栈指针，用来定位返回地址和保存区。
- `unextended_sp()`：调用方发起调用时看到的原始 sp。解释器与适配器会扩展 caller 帧，而 OOPMap 的槽编号基于扩展前的位置，所以必须单独保存这个值。
- `sender_sp()`：遍历到上一帧时应使用的 sp。x86 上 `frame::sender_sp()` 直接是 `addr_at(sender_sp_offset)`，但解释器帧的调用方 sp 还另存在 `interpreter_frame_sender_sp_offset` 槽里，两者语义要分清。

`frame::sender()` 按帧类型分两条路：解释器帧读 `fp[return_addr_offset]` 作 sender_pc、`addr_at(sender_sp_offset)` 作 sender_sp、`fp[interpreter_frame_sender_sp_offset]` 作 sender_unextended_sp；编译/运行时帧则用 `sender_sp = _unextended_sp + _cb->frame_size()`，`sender_pc = *(sender_sp - 1)`。如果 `sender_pc` 命中 `Continuation::is_return_barrier_entry`，说明当前帧属于虚拟线程的 continuation，改用 `Continuation::continuation_bottom_sender(thread, frame, sender_sp)` 跳到 entry frame。堆帧（`_on_heap`）上 `sp()` / `fp()` / `id()` 不能直接用，内部指针全部以相对 fp 的偏移保存，走帧时用 `_offset_*` 还原。

### x86 解释器帧的物理布局

x86 的 asm interpreter 帧布局在 `cpu/x86/frame_x86.hpp` 有完整注释，高地址是 caller 的 locals 与参数，低地址是当前帧的 expression stack，`sp` 指向栈顶：

```
//    [expression stack      ] * <- sp
//    [monitors              ]   \
//     ...                        | monitor block size
//    [monitors              ]   /
//    [monitor block size    ]
//    [byte code pointer     ]                   = bcp()        bcp_offset
//    [pointer to locals     ]                   = locals()     locals_offset
//    [constant pool cache   ]                   = cache()      cache_offset
//    [methodData            ]                   = mdp()        mdx_offset
//    [klass of method       ]                   = mirror()     mirror_offset
//    [Method*               ]                   = method()     method_offset
//    [last sp               ]                   = last_sp()    last_sp_offset
//    [old stack pointer     ]                     (sender_sp)   sender_sp_offset
//    [old frame pointer     ]   <- fp           = link()
//    [return pc             ]
//    [oop temp              ]                     (only for native calls)
//    [locals and parameters ]
//                               <- sender sp
```

对应到 x86 源码偏移：`link_offset = 0`（fp 指向 old fp）、`return_addr_offset = 1`（`sender_pc = fp[1]`）、`sender_sp_offset = 2`（fp+2 存调用方 old sp）、`interpreter_frame_sender_sp_offset = -1`（fp-1 存 caller unextended sp）；再往下 fp-2 是 `last_sp`、fp-3 是 `Method*`、fp-4 是 `mirror`（方法所属 klass）、fp-5 `methodData`、fp-6 constant pool cache、fp-7 指向 caller locals 的指针、fp-8 `bcp`、fp-9 monitor block size。直观理解：

- **元数据区**在 fp 下方到 monitors 之间，承载规范里的"动态链接"——方法、常量池缓存、字节码指针、方法数据全在这里。
- **locals 与参数**在 fp 上方，`locals()` 是一个指向 caller 栈槽区的指针，参数传递通过调用方 outgoing args 与被调方 locals 重叠省掉拷贝。
- **操作数栈**在最低端，随表达式计算向低地址伸缩；`interpreter_frame_expression_stack_direction()` 在 x86 上返回 `-1`。

![frame 值对象、解释器帧布局与 OOPMap](./img/stack-frame-oopmap-sketch.svg)

<p style="text-align: center;">图 4. frame 值对象、解释器帧布局与 OOPMap：读法先看左侧从高地址 caller locals 到低地址 expression stack 的 14 个槽，注意 fp 指在 old fp 槽、sp 指在栈顶，元数据槽集中在 fp 下方、fp-1 单独存 caller unextended sp；再看右侧 frame 的字段、`sender()` 的解释器/编译两条公式、两个 sp 的分工与 return barrier；底部对比解释器 `InterpreterOopMap` 的 2 bit 编码与编译帧 `ImmutableOopMap`。</p>

### 解释器 OOPMap：每槽 2 bit 的抽象解释结果

GC 与 JVMTI 在任意安全点都要回答"帧里哪个字是引用"。编译帧有 nmethod 在编译期生成的 `ImmutableOopMap`，按 safepoint pc 索引，`frame::oop_map()` 惰性填充 `_oop_map`；解释器帧没有预编译表，因为字节码本身不记录槽类型。HotSpot 的解法是按 `(method, bci)` 做抽象解释并缓存结果：`OopMapCache` 按 `InstanceKlass` 惰性创建，每个条目对应一个 `InterpreterOopMap`。

`InterpreterOopMap` 的编码常常被误写成"一槽一 bit"。源码里 `bits_per_entry = 2`、`oop_bit_number = 0`、`dead_bit_number = 1`，每个槽用两位：`00` 活值、`01` 活 oop、`10` dead value、`11` unused。`mask_size` 是总 bit 数（`number_of_entries() = mask_size / 2`），不超过 `small_mask_limit = 4 * BitsPerWord`（4×64 = 256 bit）时存进对象内联的 `_bit_mask[4]`，否则在 C 堆分配并跨 GC 持久。GC 扫解释器帧时 `frame::oops_interpreted_do` 按固定顺序处理：

1. 无条件 `do_oop(interpreter_frame_mirror_addr())`：`Method*` 指向的 klass 必须被保活，但 GC 不会沿 `Method*` 反追 klass，所以 mirror 槽永远当根。
2. 若帧正停在 invoke 调用点，用 `oops_interpreted_arguments_do(signature, has_receiver, f)` 补扫调用方形成的参数槽——这些槽位于调用方栈上，不在被调方法的 OOPMap 里。
3. 调 `m->mask_for(m, bci, &mask)`（或 `OopMapCache::compute_one_oop_map`）拿掩码，再 `mask.iterate_oop(&blk)` 只对标记为 live oop 的槽回调。

一个完整示例：解释器执行 `a = new Foo()` 并停在 `astore` 前的 safepoint，`bci` 指向当前字节码；抽象解释知道 expression stack 顶槽保存着尚未赋给局部变量的 Foo 引用，于是该槽编码为 `01`，相邻的 int 槽编码为 `00`。GC 沿 mask 扫到这个槽就标记 Foo，哪怕它还没写回局部变量表。

堆上的 chunk 帧是另一种情况：被 GC `transform` 过的 chunk 可能把槽内 oop 压成 narrowOop + bitmap，这属于堆上帧的表示法，不影响线程栈上 8 字节槽的宽度。`UseCompactObjectHeaders` 在 JDK 25 只改堆对象 markWord，更不会改变 `Interpreter::stackElementWords = 1`。

## Stack Watermarks

`StackWatermark` 是给"正在执行的栈"做惰性、增量、可并发快照处理的机制：标记一个帧为水位后，从该帧继续 unwind 或遍历时会进慢路径做额外处理。为什么需要它？并发的栈根处理者（ZGC、Shenandoah）不能在 safepoint 停住所有线程扫整条栈，只能先记录"从哪一帧开始还没处理"，之后线程每次返回到水位以下时逐帧补齐。

实现细节集中在 `stackWatermark.hpp` / `stackWatermarkSet.hpp`：

- `StackWatermark` 里有 `volatile uint32_t _state`、`volatile uintptr_t _watermark`、`_next`、所属 `JavaThread*`、`Mutex _lock` 和 `StackWatermarkKind _kind`。
- 状态把 31 位 epoch 与最低位 done 压进一个 uint32：`create(epoch, done) = (epoch << 1) | (done ? 1 : 0)`，读快路径无需加锁。
- `StackWatermarkSet` 把多条水位挂在线程本地链表上，提供 `before_unwind` / `after_unwind`、`on_iteration`、`on_safepoint`、`start_processing` / `processing_started` / `finish_processing`、`lowest_watermark` 等入口。
- 慢路径的触发藏在 safepoint polling 里：`SafepointMechanism::compute_poll_word(armed, stack_watermark)` 在未 armed 且 watermark 非 0 时直接把 poll word 设为最低水位值。编译帧每帧本来就要读 poll word，于是"有没有退到水位以下"的判断零额外指令完成。

JDK 25 的 `StackWatermarkKind` 只剩 `gc`。消费者是 ZGC 的 `ZStackWatermark` 与 Shenandoah 的 `ShenandoahStackWatermark`；需要把整条栈钉在"已处理"状态的遍历方（`StackWalker`、JVMTI、逃逸屏障）用 `KeepStackGCProcessedMark` 包住，例如 `share/prims/stackwalk.cpp`。

水位是 Loom 能搬栈的前提：虚拟线程挂起时，线程栈上的帧马上要离开载体线程，必须保证并发 GC 已经把这些帧的根处理完。`ContinuationEntry::flush_stack_processing` 在 freeze 最后一刻把水位以下的所有帧走完；调试构建里 `assert_frames_in_continuation_are_safe` 还会逐帧断言。虚拟线程本身的调度、挂载、pinning 见 [VirtualThread](/docs/CS/Java/JDK/Concurrency/VirtualThread.md)。

## Freeze, Thaw and Stack Chunks

`runtime/continuationFreezeThaw.cpp` 实现虚拟线程的冻结（yield / 挂起）与解冻（run / 继续执行）。开篇注释给出工程约束：freeze 可能发生在每次 I/O、每次获取 j.u.c. 锁、每次从队列取消息，**每次操作的摊销预算约 100–150ns**；快路径上全编译帧整块复制、只 patch 最底帧，慢路径才把解释器帧内部指针相对化并触发屏障。

### 载体栈上的当前段

冻结前，一个已挂载虚拟线程的调用栈分两截：载体线程栈上从栈顶到解冻点的一段，以及其下由若干 `StackChunk` 组成的堆上链表。载体栈上还有 `ContinuationEntry`：它保存 `pc / rbp / argsize / cont / chunk / parent`，`JavaThread::_cont_entry = entry->sp()` 让线程知道当前正在跑哪个 continuation。当前段的最底帧返回地址被换成 **return barrier**（`Continuation::is_return_barrier_entry` 判定），所以从当前段 return 出去不会直接回到 `Continuation.run`，而是进入 thaw 路径把下一段 chunk 接回来。

### 堆上的 StackChunk 链

chunk 的类声明是 `class stackChunkOopDesc : public instanceOopDesc`（`share/oops/stackChunkOop.hpp`），由普通 `MemAllocator::allocate()` 在 Java 堆分配。头部字段包括 `parent`、`sp`、`pc`、`argsize`、`flags`、`max_thawing_size`、`lockstack_size`、`cont`、`bottom`。flags 里几位的含义：

| Flag | 含义 |
| :-- | :-- |
| `FLAG_HAS_INTERPRETED_FRAMES` | 慢速 freeze 标记；含解释器帧、deopt 帧或 stub 帧 |
| `FLAG_GC_MODE` / `FLAG_HAS_BITMAP` | 被 GC transform 后进入，bitmap 记录哪些槽是 oop |
| `FLAG_HAS_LOCKSTACK` | 线程 lock stack 已复制进 chunk 头部 |
| `FLAG_PREEMPTED` | 在 VM 内被抢占卸载，而不是普通 yield |
| `FLAG_CLAIM_RELATIVIZE` / `FLAG_NOTIFY_RELATIVIZE` | 相对化/绝对化协作标志 |

freeze 的流程可以概括成五步：结清水位（`flush_stack_processing`）→ 优先按快路径整块复制当前段到新 chunk，慢路径对解释器帧做内部指针相对化（统一改成相对 fp 的偏移，外部指针如 Method* 保持原样并让 GC 屏障登记）→ 把线程 lock stack 搬进 chunk（`freeze_lockstack`）→ 把 chunk 头部字段与 flags 填好并挂到链上 → 最底帧返回地址替换成 return barrier（若 chunk 不是最后一个）。解冻则反向：从 tail chunk 往 head 逐段把帧拷回载体栈，调用 `fix_thawed_frame` / `decode_gc_mode` 把 narrowOop 与相对指针还原，最后恢复 `ContinuationEntry`。

chunk 有大小上限：`CollectedHeap::stack_chunk_max_size` 默认 0 表示不限，G1 在 `g1CollectedHeap.cpp` 构造时设为 `_humongous_object_threshold_in_words`，避免生成 humongous chunk；`FreezeBase::throw_stack_overflow_on_humongous_chunk` 超限时抛 `StackOverflowError: Humongous stack chunk`。这是独立于线程栈守卫区的另一种 SOE 来源。

GC 与 chunk 的关系还有一面：chunk 是堆对象，`stackChunkOopDesc::transform` 在 GC 处理时进入 gc 模式并建 bitmap，用 `CompressOopsOopClosure::convert_oop_to_narrowOop` 把槽内 oop 压成 narrowOop 写回；解冻前再 `fix_thawed_frame` → `decode_gc_mode` 还原成宽 oop。所以"栈帧在堆里"不只是位置变了，引用表示也会临时变窄。

![Loom 的载体栈与 StackChunk 链](./img/stack-freeze-thaw-sketch.svg)

<p style="text-align: center;">图 5. Loom 的载体栈与 StackChunk 链：读法是左侧从高地址 carrier frames 向下看到 ContinuationEntry、当前 continuation 帧与 return barrier 底部；中间 freeze/thaw 箭头表示连续段与堆 chunk 的搬运方向；右侧看 `stackChunkOopDesc` 头部字段、parent 链表、四个关键 flag 以及 G1 的 chunk 大小上限；底部表格把平台线程栈、解释器帧、堆上 chunk 与 freeze/thaw 四层边界串起来。</p>

这张图也回答了规范与实现的最大差异：JVMS 描述的"线程私有连续栈"在 JDK 25 对平台线程成立，对虚拟线程只对**当前已挂载的一截**成立。

## StackOverflowError vs OutOfMemoryError

结合前面几节，HotSpot 里"栈不够"有三种完全不同的表现，不能混说：

| 场景 | 触发点 | 结果 |
| :-- | :-- | :-- |
| Java 调用太深 | 方法入口 bang 踩进 yellow，或 `JavaCalls::call_helper` 预检不足，或 chunk 触发 humongous 上限 | `StackOverflowError`，可被 catch |
| 异常处理/native 继续吃栈、落进 red | `handle_stack_overflow` 的 red 分支 | 打印 `An irrecoverable stack overflow has occurred.`，返回 false 走常规 SIGSEGV → hs_err |
| 创建线程时分配不到栈 | `pthread_create` 或栈映射失败 | `OutOfMemoryError`，文案 `unable to create native thread: possibly out of memory or process/resource limits reached` |

`-Xss` 小于最小栈是启动期 `JNI_ERR`，既不是 SOE 也不是 OOM。`OutOfMemoryError` 只发生在**线程创建期**——VM 栈创建后不扩容；已经把线程栈耗尽的异常处理自身若再踩进 red，则直接崩溃，连 SOE 都抛不出来。调大 `-Xss` 只延后"正常 Java 递归"触发的 SOE，不会改变 red 区不可恢复的语义。

## Stack Allocation and Escape Analysis

栈帧里的局部变量随方法返回自动销毁，不用 GC 介入。若 C2 通过逃逸分析确认对象不会逃逸出方法或线程（NoEscape），会做标量替换（Scalar Replacement）：对象根本不分配，字段拆成标量放进寄存器或栈槽，比在 [Heap](/docs/CS/Java/JDK/JVM/Runtime_Data_Area.md?id=heap) 分配再回收便宜。需要注意"栈上分配"在 HotSpot 中并不是把完整对象塞进 Java 虚拟机栈的某个槽，它只是标量替换的通俗说法；反优化时虚拟对象要在帧里重新具象化，见 [Deoptimization](/docs/CS/Java/JDK/JVM/Deoptimization.md)。

## Native Method Stack

JVMS 把虚拟机栈（Java 方法）与本地方法栈（JNI native 方法）分开描述，HotSpot 直接把两者合到同一段 pthread 栈上：native 帧就是这一段上的 C 帧，与 Java 帧共享同一套 guard / shadow 区。这也是 shadow zone 默认要留 20 页的原因——要装下最深的一次 VM/native 调用（源码注释举的例子是 `Java_java_net_SocketOutputStream_socketWrite0()` 在 unix 上的 64KB 栈缓冲区）。同步/异步调用与 JNI 边界见 [JavaCall](/docs/CS/Java/JDK/JVM/JavaCall.md)、[JNI](/docs/CS/Java/JDK/Basic/JNI.md)。

## Cross-Layer Notes

- **与 Safepoint 的接口**：`SafepointMechanism::compute_poll_word` 让栈水位复用编译代码里的 poll 检查，属于零额外开销的慢路径入口；safepoint 本身见 [Safepoint](/docs/CS/Java/JDK/JVM/Safepoint.md)。
- **与 GC 的接口**：OOPMap 负责单帧"哪些槽是 oop"，StackWatermark 负责并发 GC 下"哪些帧已经处理过"，StackChunk 的 `transform` 负责堆上帧的窄引用表示；三者配合见 [GC](/docs/CS/Java/JDK/JVM/GC/GC.md)。
- **与线程创建/销毁的接口**：`JavaThread::run()` 进入 Java 前打守卫，线程退出时拆除；`Thread::record_stack_base_and_size` 与平台 `capture_initial_stack` 决定 base/end，见 [Thread](/docs/CS/Java/JDK/JVM/Thread.md) 与 [RuntimeSupport](/docs/CS/Java/JDK/JVM/RuntimeSupport.md)。

## Links

- [JVM](/docs/CS/Java/JDK/JVM/JVM.md)
- [frame](/docs/CS/Java/JDK/JVM/frame.md)
- [Runtime Data Area](/docs/CS/Java/JDK/JVM/Runtime_Data_Area.md)
- [interpreter](/docs/CS/Java/JDK/JVM/interpreter.md)
- [JavaCall](/docs/CS/Java/JDK/JVM/JavaCall.md)
- [VirtualThread](/docs/CS/Java/JDK/Concurrency/VirtualThread.md)

## References

- [The Java Virtual Machine Specification, Java SE 25: Run-Time Data Areas](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-2.html#jvms-2.5)
- [The Java Virtual Machine Specification, Java SE 25: Frames](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-2.html#jvms-2.6)
- [OpenJDK `jdk-25.0.5-ga`: `runtime/stackOverflow.hpp`](https://github.com/openjdk/jdk/blob/jdk-25.0.5-ga/src/hotspot/share/runtime/stackOverflow.hpp)
- [OpenJDK `jdk-25.0.5-ga`: `runtime/stackOverflow.cpp`](https://github.com/openjdk/jdk/blob/jdk-25.0.5-ga/src/hotspot/share/runtime/stackOverflow.cpp)
- [OpenJDK `jdk-25.0.5-ga`: `runtime/frame.hpp`](https://github.com/openjdk/jdk/blob/jdk-25.0.5-ga/src/hotspot/share/runtime/frame.hpp)
- [OpenJDK `jdk-25.0.5-ga`: `cpu/x86/frame_x86.hpp`](https://github.com/openjdk/jdk/blob/jdk-25.0.5-ga/src/hotspot/cpu/x86/frame_x86.hpp)
- [OpenJDK `jdk-25.0.5-ga`: `interpreter/oopMapCache.hpp`](https://github.com/openjdk/jdk/blob/jdk-25.0.5-ga/src/hotspot/share/interpreter/oopMapCache.hpp)
- [OpenJDK `jdk-25.0.5-ga`: `runtime/stackWatermark.hpp`](https://github.com/openjdk/jdk/blob/jdk-25.0.5-ga/src/hotspot/share/runtime/stackWatermark.hpp)
- [OpenJDK `jdk-25.0.5-ga`: `runtime/continuationFreezeThaw.cpp`](https://github.com/openjdk/jdk/blob/jdk-25.0.5-ga/src/hotspot/share/runtime/continuationFreezeThaw.cpp)
- [OpenJDK `jdk-25.0.5-ga`: `oops/stackChunkOop.hpp`](https://github.com/openjdk/jdk/blob/jdk-25.0.5-ga/src/hotspot/share/oops/stackChunkOop.hpp)
- [JEP 519: Compact Object Headers (Experimental)](https://openjdk.org/jeps/519)
- [ReservedStackAccess (Java SE 25 API Specification)](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/annotation/ReservedStackAccess.html)