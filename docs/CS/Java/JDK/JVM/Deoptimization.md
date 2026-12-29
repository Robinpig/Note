## Introduction

HotSpot 的 JIT 是**乐观编译**：C1/C2 不会把 Java 字节码逐条翻译成机器码，而是先看运行时 profile，再假设“未来一小段时间仍然如此”。于是编译器敢做这些事：

- **类型推测与去虚化（devirtualization）**：profile 里某个调用点总是 `Integer` 接收者，就把它编译成对 `Integer` 的直接调用；
- **空检查消除（null-check elision）**：调用前已经见过非空，就把 `ifnull` 检查删掉；
- **范围检查消除（range-check elimination）**：循环里反复访问同一个数组，就把每次 `arraylength` 比较提出来或删掉；
- **双态内联（bimorphic inlining）**：调用点只出现过两种接收者，就把两条实现都内联进一个类型分派；
- **分支与循环谓词（unstable if / loop predicate）**：某个分支从未走过，就把“永假”写进代码；
- **逃逸分析（escape analysis，EA）**：对象没有逃出方法，就不分配对象，字段拆成标量保存在寄存器或栈槽里；锁也能被合并或消除。

这些优化的共同前提是：**编译器删掉了原本由字节码语义强制要求的检查**。一旦实际运行事实推翻假设——调用点来了第三种类型、那个“永不为 null”的引用真的为 null、空数组走进了已消除边界检查的路径——机器码里已经没有检查可补，也不能继续按错误假设执行。

这时 HotSpot 必须做两件事：

1. **放弃当前这段机器码的执行状态**：让正在运行的编译帧（以及它内联展开出来的多个 Java 激活）停在这里，不再继续用这份 nmethod 执行这条路径；
2. **按 Java 虚拟机规范重建完整状态**：把局部变量、操作数栈、当前字节码下标（bci）、monitor 锁，以及被标量替换掉的对象都恢复出来，变成一串真正的解释器帧，再从正确的字节码位置继续执行。

这个过程就是**反优化（deoptimization，下文简称 deopt）**。它不是编译失败，也不是异常展开：异常展开会丢掉帧，而反优化要把逻辑上存在的每个 Java 调用帧原样保留下来，只是把“编译帧”换成“解释帧”。它更不是简单跳到某个慢路径——编译器在优化时已经丢弃了完整状态，运行时唯一能找回状态的依据，是 nmethod 在编译时为每个可能反优化的位置留下的**调试信息（debug info）**。

因此，理解反优化可以抓住三本账：

| 账本 | 存放位置 | 作用 |
| :-- | :-- | :-- |
| **调试信息** | nmethod 的 `PcDesc` / `ScopeDesc` / `ScopeValue` | 回答“此刻哪些值在哪里、被内联的方法有哪些、哪些对象只存在于标量里” |
| **vframeArray** | C 堆（`mtCompiler`）上的临时数组 | 把每个将要生成的解释帧所需的 method、bci、locals、expressions、monitors 暂存成离栈的数据 |
| **解释器帧** | Java 线程栈 | `unpack_frames` 最终生成的、可直接被模板解释器执行的栈帧 |

反优化本身有成本：要展开内联帧、分配对象、重锁 monitor、重写栈。HotSpot 用 `DeoptReason` 记录“为什么失败”，用 `DeoptAction` 表达“编译器希望怎么处理这份代码”，再用 `MethodData`（MDO）里的 trap 历史把失败反馈给下一次编译，避免反复在同一个 bci 上“编译—失败—再编译”。本篇就按这条链路展开。

相关背景：乐观编译与分层策略见 [JIT](/docs/CS/Java/JDK/JVM/JIT.md)，C1 代码桩见 [c1](/docs/CS/Java/JDK/JVM/c1.md)，解释器帧布局见 [interpreter](/docs/CS/Java/JDK/JVM/interpreter.md) 与 [frame](/docs/CS/Java/JDK/JVM/frame.md)，nmethod 代码与调试信息存放位置见 [CodeCache](/docs/CS/Java/JDK/JVM/CodeCache.md)。

## Version Baseline

> [!NOTE]
> 本篇以 **JDK 25 LTS** 的 HotSpot 源码（tag `jdk-25.0.5-ga`）为唯一基线。旧笔记里以下口径需要先校正，不能直接沿用：
>
> 1. **`DeoptReason` 枚举不是一成不变的全集**。JDK 25 中 `Reason_not_compiled_exception_handler`、`Reason_transfer_to_interpreter`、`Reason_aliasing` 等五项位于 `#if INCLUDE_JVMCI` 内部；旧页把它列为无条件值，且在 `Reason_short_running_long_loop` 已不存在于本树枚举中，却仍列出该行。真正按字节码记账的边界是 `reason > Reason_none && reason <= Reason_RECORDED_LIMIT`，而 `Reason_RECORDED_LIMIT = Reason_profile_predicate`，紧随其后的 `Reason_auto_vectorization_check` **不**按 bci 记录。
> 2. **旧符号已经改名或消失**。`SharedRuntime::install_deopt_blob` 在 JDK 25 不存在，现役入口是 `SharedRuntime::generate_deopt_blob`；旧页的 `vframeArray::ElementFrame` 现名 `vframeArrayElement`；`CodeDebugInfo` 类在 `share/` 全树已无定义，nmethod 的调试信息直接由 `PcDesc`、`ScopeDesc`、`ScopeValue` 系列承载。`DeoptimizationBlob` 也没有 `ENTRY_COUNT = 4` 这种常量：它有 4 个通用入口偏移，另有 JVMCI 专用的 `uncommon_trap` 与 `implicit_exception_uncommon_trap` 两个偏移。
> 3. **统一日志和 JFR 都有反优化生产者，但覆盖面不同**。`LOG_TAG(deoptimization)` 在 `logging/logTag.hpp` 注册，`log_deopt` 以 **Debug** 级别在 `uncommon_trap_inner` 中输出；所以 `-Xlog:deoptimization=debug` 能看到 uncommon trap 事件，而默认 `-Xlog:deoptimization`（info 级别）什么也不打印。JFR 侧存在 `EventDeoptimization`（事件类型 `jdk.Deoptimization`），由 `post_deoptimization_event` 在同一路径提交。旧页“tag 无生产者”“本树无 deopt 事件”的结论与 JDK 25 源码不符，必须废弃。两者都只覆盖 **uncommon trap** 这一入口，不覆盖 `deoptimize_frame`、异常入口或批量打补丁路径。
> 4. **缺失异常 handler 的反优化入口是 JVMCI 专有路径**。`Deoptimization::deoptimize_for_missing_exception_handler` 整体在 `#if INCLUDE_JVMCI` 内；C1/C2 常规代码在 `SharedRuntime::compute_compiled_exc_handler` 中沿 `ScopeDesc` 查异常表，找不到就继续展开调用者，并不会每次都因为“本帧缺 handler”而触发 `Reason_not_compiled_exception_handler`。若异常恰好落在已经 `patch_pc` 的反优化返回地址上，则走 `DeoptimizationBlob` 的异常入口。
> 5. **批量反优化不再是单一 safepoint 模型**。JDK 25 的 `DeoptimizationScope` 用全局代际编号（`_active_deopt_gen` / `_committed_deopt_gen`）协调并发标记与握手，`nmethod::_deoptimization_generation` 记录该 nmethod 属于哪一代；并发路径由一条线程负责提交并逐线程做 handshake，其他线程等待代际追平，只有落在 safepoint 时才直接提交。另外，`unwind_callee_save_values` 在当前实现里是**空占位函数**（源码注释说明 C2 已不再保留 callee-save 寄存器），旧页把它描述成实际负责恢复 callee-save 寄存器并不准确。
> 6. **JEP 编号别写错**。旧页把“协作式类加载与反优化”称作 JEP 483；JEP 483 的实际标题是 *Ahead-of-Time Class Loading & Linking*（JDK 24），协调式反优化握手是类加载/AOT 链路在 HotSpot 内的配套机制，源码证据是 `DeoptimizationScope` 与 `nmethod::_deoptimization_generation`，不要把它误写成另一个 JEP 的标题。

## Speculation, Traps and the Deopt Contract

先看一个最普通的例子：

```java
static int twice(Number n) {
    return n.intValue() * 2;
}
```

如果 `twice` 被调用很多次，profile 里接收者清一色是 `Integer`，C2 会认为 `Number.intValue()` 这个虚调用只有一种实现，于是把它去虚化、内联 `Integer.intValue()`，并在入口处留下一条“接收者类必须是 `Integer`”的守卫。这个守卫在正常情况下不会被触发，因此它不是一条普通分支，而是编译器与运行时约定好的**陷阱点（trap point）**。某天调用方传入一个 `Long`，守卫失败，执行流进入运行时，携带的信息就是：

- **为什么失败**：接收者类不是预期的 `Integer`，即 `Reason_speculate_class_check` 或 `Reason_class_check`；
- **编译器希望怎么处理这份 nmethod**：例如先反优化当前帧、保留 nmethod 观察后续是否恢复，或直接让 nmethod 不再接收新调用；这就是 `DeoptAction`。

同样的契约出现在很多地方：

| 源码中的乐观假设 | 失败时的典型 `DeoptReason` | 运行时需要补回什么 |
| :-- | :-- | :-- |
| `if (x != null) x.length()` 中的空检查被消除 | `speculate_null_check` / `null_check` | 当前 bci 的 locals 与表达式栈，随后在解释器里重新执行 `invokevirtual` 并触发 NPE 语义 |
| `a.length > 0` 后消除 `a[0]` 的边界检查 | `range_check` | 数组引用与下标，回到解释器重新做数组访问 |
| 调用点只见过一两种接收者，做单态/双态内联 | `bimorphic` / `class_check` / `speculate_class_check` | 被内联展开的多个方法激活，逐个还原为解释帧 |
| 某个分支从未执行，按“永假”编译 | `unstable_if` / `unstable_fused_if` | 分支条件与操作数栈，回到解释器走那条例外路径 |
| 循环谓词或自动向量化检查失败 | `profile_predicate` / `auto_vectorization_check` | 回到循环体起点的正确状态 |
| 对象被标量替换，只剩字段在寄存器里 | 通常由 JVMTI 或去优化触发，不一定有具体 reason | 把对象重新分配回堆，回填字段，必要时恢复锁 |
| 锁被锁消除或锁合并 | 同上，由 EA/锁消除路径触发 | 在解释器帧里按嵌套顺序重新持有 monitor |

这里有一个容易忽略的边界：**反优化不仅要恢复“值”，还要恢复这些值的身份与顺序**。两个被标量替换的对象如果在调试信息里指向同一节点，重分配后必须仍是同一个对象；被消除的锁必须按原来的嵌套顺序重新锁上；被内联的三个方法必须按照“最内层在栈顶、最外层在栈底”的顺序变成三张解释帧。后面 `vframeArray` 的所有复杂度，都是围绕这三点展开的。

![反优化闭环总览](./img/deoptimization-mental-model-sketch.svg)

<p style="text-align: center;">图 1. 反优化的闭环：读法是上半部分看编译器的乐观假设如何经 trap_request 进入运行时，中部看 uncommon_trap_inner、fetch_unroll_info_helper 与 unpack_frames 的分工，底部看 MDO 历史如何反向约束下一次编译。</p>

## DeoptReason, DeoptAction and UnpackType

### DeoptReason: 失败原因的分类

`DeoptReason` 定义在 `runtime/deoptimization.hpp`，它既是全局统计的下标，也是每 bci trap 状态的编码来源。枚举开头和结尾可以直接说明它的分层：

```cpp
enum DeoptReason {
  Reason_many = -1,             // 多个原因并存
  Reason_none = 0,              // 没有相关反优化
  // 接下来 8 个按 bci 记录在 DataLayout::trap_bits 中
  Reason_null_check,            // 意外 null，或除零
  Reason_null_assert,           // 意外非 null / 非 0
  Reason_range_check,           // 意外数组下标
  Reason_class_check,           // 意外对象类型
  Reason_array_check,           // aastore 时意外数组类型
  Reason_intrinsic,             // intrinsic 遇到意外操作数
  Reason_bimorphic,             // bimorphic 内联遇到第三个接收者类型
  Reason_profile_predicate,     // 从热分支提升出的谓词失败
  Reason_auto_vectorization_check, // 自动向量化推测检查失败
  ...
  Reason_TRAP_HISTORY_LENGTH,
  Reason_tenured = Reason_TRAP_HISTORY_LENGTH,
  Reason_LIMIT,
  Reason_RECORDED_LIMIT = Reason_profile_predicate,
};
```

按语义可以分成四组，不需要像旧页那样把每个值配一个不可靠的“抛出点行号”：

| 分组 | 取值 | 作用与记账口径 |
| :-- | :-- | :-- |
| **按 bci 记录的 8 个原因** | `null_check`、`null_assert`、`range_check`、`class_check`、`array_check`、`intrinsic`、`bimorphic`、`profile_predicate` | 热路径上的单个检查点失败，会写入 `MethodData` 的每 bci `trap_state`；`Reason_profile_predicate` 是 `Reason_RECORDED_LIMIT` |
| **编译器 / 运行时普通原因** | `auto_vectorization_check`、`unloaded`、`uninitialized`、`initialized`、`unreached`、`unhandled`、`constraint`、`div0_check`、`age`、`predicate`、`loop_limit_check`、`speculate_class_check`、`speculate_null_check`、`speculate_null_assert`、`unstable_if`、`unstable_fused_if`、`receiver_constraint` | 不一定按 bci 记录；一部分会在 `reason_recorded_per_bytecode_if_any` 中折叠到上面的基础原因 |
| **JVMCI 专有原因** | `aliasing`、`transfer_to_interpreter`、`not_compiled_exception_handler`、`unresolved`、`jsr_mismatch`（以及别名 `unreached0 = null_assert`、`type_checked_inlining = intrinsic`、`optimized_type_check = bimorphic`） | 位于 `#if INCLUDE_JVMCI` 内，只在启用 JVMCI 时有意义；`debug_id` 也只在 JVMCI 路径中解码 |
| **边界与哨兵** | `many = -1`、`none = 0`、`TRAP_HISTORY_LENGTH`、`tenured = TRAP_HISTORY_LENGTH`、`LIMIT`、`RECORDED_LIMIT` | `many` 表示同一 bci 出现过多个不同原因；`tenured` 不计入普通 trap 历史，由代码老化相关路径单独处理 |

几个容易混淆的值值得单独点名：

- **`Reason_unloaded` 不是直接打包进负数 `trap_request` 的普通原因**。当 `uncommon_trap` 收到非负的 `trap_request` 时，它被解释为常量池下标：`trap_request_reason` 返回 `Reason_unloaded`，`trap_request_action` 返回 `_unloaded_action`（`Action_reinterpret`），随后 `uncommon_trap_inner` 用 `load_class_by_index` 加载对应类。这样 C2 生成“未加载类/常量池项”的陷阱时，只要把下标交给运行时即可。
- **`Reason_div0_check` 在按 bci 记账时会折叠成 `Reason_null_check`**。源码注释对 `Reason_null_check` 写的是“意外 null 或零除数”，两个检查在机器码里往往共用同一条 null/zero 守卫；因此它们共享每 bci 的计数槽位。
- **`Reason_unstable_if` 折叠成 `Reason_intrinsic`，`Reason_unstable_fused_if` 折叠成 `Reason_range_check`**，`speculate_*` 三个原因分别折叠回 `null_check`、`class_check`、`null_assert`。这张折叠表本身就是 `reason_recorded_per_bytecode_if_any`，见下表。
- **`Reason_receiver_constraint` 在 `uncommon_trap_inner` 中有特殊处理**：仅当诊断开关 `VerifyReceiverTypes` 开启时把它当作“缺少接收者类型检查”的编译错误（会执行 `fatal("missing receiver type check")`）；普通运行路径下它是接收者子类型约束失败的原因。
- **`Reason_age` 与 `Reason_tenured` 不是同一个东西**。前者是枚举中保留的“nmethod 太老/层级阈值触发”原因；后者显式等于 `Reason_TRAP_HISTORY_LENGTH`，位于普通 trap 历史长度之外，在 `uncommon_trap_inner` 中不更新 `trap_state`，而是在 `make_not_entrant` 成功时调用 `trap_mdo->inc_tenure_traps()`。旧页把 `Reason_tenured` 当成 C1 的普通抛出点，并把已不存在的 `Reason_short_running_long_loop` 写进表里，都是过时口径。

折叠规则（`runtime/deoptimization.hpp` 的 `reason_recorded_per_bytecode_if_any`）如下：

| 实际原因 | 按 bci 记录为 |
| :-- | :-- |
| `Reason_div0_check` | `Reason_null_check` |
| `Reason_speculate_class_check` | `Reason_class_check` |
| `Reason_speculate_null_check` | `Reason_null_check` |
| `Reason_speculate_null_assert` | `Reason_null_assert` |
| `Reason_unstable_if` | `Reason_intrinsic` |
| `Reason_unstable_fused_if` | `Reason_range_check` |
| 其余满足 `reason > Reason_none && reason <= Reason_RECORDED_LIMIT` 的原因 | 自身 |
| 其余原因（包括 `Reason_none`、`Reason_many`、`auto_vectorization_check`、`tenured` 等） | `Reason_none` |

折叠不是“信息丢失导致精度变差”的偶然设计，而是有意为之：每 bci 的 `trap_state` 空间有限，编译器只关心“这个位置反复失败是不是同一个大类的检查”；例如 `div0_check` 与 `null_check` 共享运行时守卫，合并计数足够触发保守编译，不需要拆成两个独立槽位。代价是会出现“一个 bci 有多种失败原因，互相把计数抬高”的情况，源码明确接受这种保守性。

### DeoptAction: 对 nmethod 的处置请求

`DeoptAction` 同样在 `runtime/deoptimization.hpp`：

```cpp
enum DeoptAction {
  Action_none,                  // 只解释执行，不使 nmethod 失效
  Action_maybe_recompile,       // 允许重编，但不强制当前 nmethod 失效
  Action_reinterpret,           // 使 nmethod 失效，重置编译策略/计数，可能重编
  Action_make_not_entrant,      // 使 nmethod 不再接收新调用，通常重编
  Action_make_not_compilable,   // 不再接收新调用，并放弃该方法的 C2 编译
  Action_LIMIT
};
```

动作是**编译器在陷阱点给出的请求**，不是最终判决。`uncommon_trap_inner` 会结合 trap 历史、是否已经重编译过、`PerBytecodeTrapLimit` 等条件对动作进行升级或补充：

| 动作 | `uncommon_trap_inner` 中的直接效果 | 关键细节 |
| :-- | :-- | :-- |
| `Action_none` | 不改 `trap_state`，不调用 `make_not_entrant` | 当前这次反优化仍然发生，只是 nmethod 保留；下一轮编译可以继续生成陷阱，所以 C2 在反复重编时会把 `maybe_recompile` / `reinterpret` 改写成它，减少无谓的失效 |
| `Action_maybe_recompile` | 先不失效；若后续 trap 计数超过每 bci / 每方法上限，仍会置 `make_not_entrant` | 名字里的“recompile”不是立刻起一个编译任务，而是允许旧代码继续被调用，等策略判断需要时再重编 |
| `Action_reinterpret` | 置 `make_not_entrant`，并置 `reprofile = true` | 末尾调用 `CompilationPolicy::reprofile` 沿 `trap_scope` 的 sender 链重置内联链上每个方法的 MDO 起始计数，让解释器重新跑一段时间、积累新 profile；避免马上又编译出同样的乐观代码 |
| `Action_make_not_entrant` | 立即调用 `nm->make_not_entrant(InvalidationReason::UNCOMMON_TRAP)` | 只在返回 true（本次确实把状态改为不可进入）时继续递增重编译计数与 `tenure_traps` |
| `Action_make_not_compilable` | `make_not_entrant` + 置 `make_not_compilable` | 最终通过 `Method::set_not_compilable("give up compiling", CompLevel_full_optimization)` 放弃该方法的 C2 编译；这是兜底，不是常规期望 |

另外两个动作相关的运行时细节：

- **`reason == Reason_tenured` 或 injected-profile trap 不更新 trap 历史**。`update_trap_state` 初值为 `(reason != Reason_tenured) && !injected_profile_trap`，其中 injected-profile trap 指 `trap_method->has_injected_profile()` 且原因为 `intrinsic` 或 `unreached`；`Action_none` 还会在此基础上再把 `update_trap_state` 置为 false。
- **JVMCI 编译的方法**在进入上述逻辑前会先把 `current->pending_failed_speculation()` 写入 nmethod 的 speculation 记录，并在 `SynchronizationEntryBCI` 与 `Reason_transfer_to_interpreter` 两个场景设置线程级标志；这是 JVMCI 与 C1/C2 在同一个反优化入口里的少量分叉。

### UnpackType: 回到解释器时从哪里继续

`UnpackType`（`UnrollBlock::_unpack_kind` 的取值）决定解释帧在恢复后从哪个 pc 继续：

| 取值 | 值 | 语义 | 典型路径 |
| :-- | :-: | :-- | :-- |
| `Unpack_deopt` | 0 | 正常反优化，pc 由 `unpack_on_stack` 按 bci 计算 | 延迟打补丁后的 `DeoptimizationBlob::unpack()` |
| `Unpack_exception` | 1 | 有挂起异常待派发 | 异常落在 deopt pc 上，走 `unpack_with_exception` |
| `Unpack_uncommon_trap` | 2 | 重执陷阱点对应的最后一条字节码（C2） | C2 的 `UncommonTrapBlob` |
| `Unpack_reexecute` | 3 | 重执当前字节码（C1） | C1 的 `DeoptimizeStub` / blob reexecute 入口 |
| `Unpack_none` | 4 | 不反优化帧，只为 JVMTI 重新分配对象、恢复锁 | EA/JVMTI 的 `deoptimize_objects_internal` |

`unpack_on_stack` 对**最顶层帧**会专门看 `exec_mode`：

- `Unpack_deopt` 保留前面按 `raw_bci` / `should_reexecute` 算出的 pc；
- `Unpack_exception` 把 pc 换成该返回地址对应的异常 handler 入口；
- `Unpack_uncommon_trap` 和 `Unpack_reexecute` 都改为 `Interpreter::deopt_entry(vtos, 0)`，并把 `use_next_mdp` 置 false，表示重执当前字节码；
- 非顶层帧不使用 `exec_mode` 覆盖，只按各 `ScopeDesc` 的 `should_reexecute` 与自身 bci 恢复。

还有一个特殊 bci：`SynchronizationEntryBCI` 表示陷阱发生在同步方法入口的 monitorenter 之前。`unpack_on_stack` 会把它映射到 `bcp_from(0)` 和 `deopt_entry(vtos, 0)`，不按普通 bci 走 `deopt_continue_after_entry`；否则会把尚未进入的同步块当成已执行过。

### trap_request 与 trap_state：两个整数承载的信息

编译器调用 `uncommon_trap` 时传的第一个整数是 `trap_request`。`runtime/deoptimization.hpp` 把字段切成：

```cpp
enum {
  _action_bits = 3,
  _reason_bits = 5,
  _debug_id_bits = 23,
  _action_shift = 0,
  _reason_shift = _action_bits + _action_shift,
  _debug_id_shift = _reason_shift + _reason_bits,
};

static int make_trap_request(DeoptReason reason, DeoptAction action, int index = -1) {
  if (index != -1) return index;                    // 未加载常量池项：直接存 CP 下标
  return ~(((reason) << _reason_shift) + ((action) << _action_shift));
}
```

- 常见情况下 `trap_request` 为负数：取反后低 3 位是 action，接着 5 位是 reason，高 23 位留给 JVMCI 的 `debug_id`，最高位在取反后恒为 1；
- 当 C2 处理未加载类/常量池项时，传的是非负的 CP 下标；`trap_request_reason` / `trap_request_action` 此时不再解码位域，直接返回 `Reason_unloaded` 与 `_unloaded_action`；
- `trap_request_index` 对负数返回 `-1`，对非负值原样返回下标，`uncommon_trap_inner` 据此决定是否调用 `load_class_by_index`。

另一个整数是 MDO 中每个 bci 保存的 `trap_state`。它由 `DataLayout::trap_bits` 的低位记录 `reason`，另一位作为 `recompile` 标志：

```text
trap_state  = [ recompile 标志位 | recorded reason 位域 ]
                （reason 只允许 Reason_none 或按 bci 可记录的原因）
```

`Deoptimization` 提供四个纯函数维护它：

- `trap_state_reason(state)`：取出原因；若低位等于 `DS_REASON_MASK`，返回 `Reason_many`，表示这里出现过多种原因；
- `trap_state_has_reason(state, reason)`：返回 `-1` 表示“笼统已知发生过”，`1` 表示精确命中，`0` 表示没有；
- `trap_state_add_reason(state, reason)`：没有原因时写入新原因，相同原因保持不变，不同原因则落到 `DS_REASON_MASK`（即 `Reason_many`）；
- `trap_state_is_recompiled` / `trap_state_set_recompiled`：读写独立的 recompile 位，与原因位域互不干扰。

![trap_request 与反馈闸门](./img/deoptimization-trap-request-sketch.svg)

<p style="text-align: center;">图 2. trap_request 与 MDO 反馈闸门：读法是左上区分负数 reason/action 编码与非负 CP 下标编码，右上跟踪每 bci 状态如何折叠为 Reason_many，底部查看 PerBytecodeTrapLimit、PerMethodTrapLimit 与两级重编译上限如何逐级升级。</p>

### 反优化风暴的五道闸门

如果没有反馈，程序可能陷入“C2 乐观编译 → 运行时触发 uncommon trap → nmethod 失效 → 立刻重编 → 再次同一个 trap”的循环。`uncommon_trap_inner`、`MethodData` 与 C2 的 `Compile::too_many_*` 一起构成五道闸门：

1. **每 bci 的 trap 历史**：`ProfileTraps` 打开且当前编译器是 C2/JVMCI 时，`query_update_method_data` 把本次 trap 写入 MDO（同时更新全局 `_trap_hist` 与 bci 级 `trap_state`）。若原因可按 bci 记录且 `maybe_prior_trap && this_trap_count >= PerBytecodeTrapLimit`（默认 `4`），运行时把 `make_not_entrant` 置为 true。
2. **每方法的 trap 上限**：`this_trap_count >= per_method_trap_limit(reason)` 时同样强制 `make_not_entrant`。普通原因用 `PerMethodTrapLimit`（默认 `100`）；`speculate_*` 三项用 `PerMethodSpecTrapLimit`（默认 `5000`，`EXPERIMENTAL` 开关），因为推测类陷阱在启动/预热阶段出现得更频繁，单独放宽。
3. **非 per-bci 原因的强制作废**：若 `reason_recorded_per_bytecode_if_any(reason) == Reason_none`，代码不走 bci 历史判断，直接 `make_not_entrant = true`；它仍然会进入 `query_update_method_data` 做方法级/全局计数。
4. **重编译后的重新 profile**：只要运行时判定 `make_not_entrant`，且该 bci 已有 trap 历史与重编译记录（`maybe_prior_recompile && maybe_prior_trap`），就把 `reprofile` 置 true，调用 `CompilationPolicy::reprofile(trap_scope, nm->is_osr_method())`，沿 `trap_scope` 的 sender 链重置内联链上每个方法的 MDO 起始计数（`reset_start_counters`），让解释器先跑一段时间。对按 bci 记录的原因，同一路径还会递增 `overflow_recompile_count`，超过 `PerBytecodeRecompilationCutoff`（默认 `200`）后，把 `trap_method` 标记为 C2 不可编译；若陷阱点位于内联方法（`trap_method != nm->method()`），只处理 `trap_method`，给外层 `nm->method()` 留 grace，而 `Action_make_not_compilable` 才直接作用于 `nm->method()`。
5. **编译器侧的提前收手**：下一次 C2 编译通过 `ciMethodData` 查询 `too_many_traps(method, bci, reason)`；只要该 bci 有该原因的 trap 记录（源码注释说这里按 `PerBytecodeTrapLimit == 0` 的更保守口径判断）或方法/全局计数超限，编译器就倾向于不再生成同一乐观陷阱。`too_many_recompiles` 则使用 `PerBytecodeRecompilationCutoff / 8` 与 `PerMethodRecompilationCutoff / 2 + 1` 的更小提前量；在 `GraphKit::uncommon_trap` 中，若动作是 `maybe_recompile` / `reinterpret`、不是未加载类路径、且 `too_many_recompiles(reason)` 为真，会直接把动作改写成 `Action_none` 并记入 `observe that='trap_action_change'` 日志。`PerMethodRecompilationCutoff`（默认 `400`）是最后一道方法级重编译上限，具体计数在方法/`nmethod` 的 decompile 计数路径执行。

这套机制解释了两个常见现象：

- **解释器与编译代码会重复计数**：解释器也会给 null / div0 / range / class 检查记账，编译代码再次 trap 时会叠加，所以实际触发阈值比字面略小；源码注释把这称为 harmless，因为它让编译器更早收敛到保守策略。
- **`Action_none` 不是“撤销反优化”**：它只是不按常规升级 nmethod 状态、不更新 `trap_state`；当前这次帧仍然要展开成解释帧。只有到编译器不再生成该陷阱点，或程序本身不再走这条路径时，循环才真正停止。

## Entry Points and Machine Stubs

反优化有四类入口，它们最终都落到同一套“收集 vframe → 生成 `UnrollBlock` / `vframeArray` → `unpack_frames`”逻辑，但进入方式、执行的线程和使用的机器桩不同。

### 入口一：C2 推测失败的立即展开

C2 在生成机器码时，把每个 speculative check 的失败分支指向 `OptoRuntime::uncommon_trap_blob()` 的入口（`UncommonTrapBlob`）。进入后：

1. `UncommonTrapBlob` 保存现场、建立可供运行时遍历的 stub frame，然后调用 `Deoptimization::uncommon_trap(current, trap_request, Unpack_uncommon_trap)`；
2. `uncommon_trap` 先进入 `uncommon_trap_inner`：它是一个 `JRT_ENTRY`，因此允许在加载类、获取 MDO 等步骤中 safepoint；内部完成 reason/action 解码、必要时加载未加载类、写入统计/JFR/日志、按 action 与 trap 历史决定是否 `make_not_entrant` / `reprofile` / `make_not_compilable`；
3. `uncommon_trap_inner` 返回后，`uncommon_trap` 调用 `fetch_unroll_info_helper(current, exec_mode)`，得到 `UnrollBlock` 并返回给汇编桩；
4. `UncommonTrapBlob` 自己按照 `UnrollBlock` 里的 `frame_sizes` 弹出旧编译帧、压入骨架解释帧，再调用 `unpack_frames(current, Unpack_uncommon_trap)`，最后 `ret` 到解释器入口。

注意一条容易写错的细节：**C2 的 uncommon trap 并不走 `DeoptimizationBlob::unpack()`**。`UncommonTrapBlob` 和 `DeoptimizationBlob` 是两个独立的 `SingletonBlob`，前者自己完成了“弹出旧帧、压出骨架帧、调用 `unpack_frames`”的步骤；二者共享的是 `Deoptimization` 里的 C++ 逻辑和 `UnrollBlock` 契约。`UncommonTrapBlob` 在 `code/codeBlob.hpp` 中也明确标注“currently only used by Compiler 2”。

### 入口二：延迟打补丁，返回时展开

更多批量场景不会立刻打断正在运行的编译帧，而是**先给返回地址打补丁**：

1. 触发者标记 nmethod 为 `not_entrant` 或 `marked_for_deoptimization`；这一步可能来自类加载/类卸载引起的依赖失效、JVMTI redefine、`DeoptimizationScope` 批量处理，或 C1 的 `Runtime1::deoptimize`；
2. 对每条 Java 线程的栈，运行时调用 `Deoptimization::deoptimize(thread, frame, reason)` → `deoptimize_single_frame`；后者先记录统计（`gather_statistics(reason, Action_none, Bytecodes::_illegal)`），再调用 `frame::deoptimize(thread)`；
3. `frame::deoptimize` 先通过 `nm->set_original_pc(this, pc())` 保存原始 pc，再把该帧的返回地址补丁到 `nm->deopt_handler_begin()`；如果当前 pc 是 MethodHandle 调用点，则使用 `nm->deopt_mh_handler_begin()`；
4. 被标记的线程继续执行，直到它从当前调用返回到这条被补丁的返回地址——这时控制流才进入 `DeoptimizationBlob::unpack()`，由该线程自己调用 `fetch_unroll_info(Unpack_deopt)` / `unpack_frames`；
5. `deoptimize_frame_internal` 会从线程栈顶按 `id` 找到目标帧；若目标线程不是当前线程且不在 handshake-safe 状态，则通过 `VM_DeoptimizeFrame` 交给 VMThread 在安全点执行。

“先补丁、返回时再展开”是延迟反优化的核心：触发者只修改一个返回地址，不在别人的栈上直接构造解释帧；真正重建仍在该线程自己执行 blob 时完成。`frame::is_deoptimized_frame()` 用来判断某帧是否已经被补丁过，避免重复处理。

C1 的 `DeoptimizeStub` 也属于这一类：C1 运行时的 `Runtime1::deoptimize(current, trap_request)` 只检查 `Action_make_not_entrant`（必要时把 nmethod 标为 not entrant、对 `Reason_tenured` 递增 `tenure_traps`），然后调用 `Deoptimization::deoptimize_frame(current, caller_frame.id())` 并返回到刚刚被补丁的 caller 帧。C1 不跑 C2/JVMCI 在 `uncommon_trap_inner` 里的完整 MDO trap 历史反馈；它把帧交给 blob 后，由 blob 的 `unpack()` 或 `unpack_with_reexecution()` 完成后续步骤。

### 入口三：异常落在反优化 pc 上

当编译帧抛出异常、异常处理路径发现返回地址正落在 `nm->is_deopt_pc(return_address)` 时，不能当作普通异常返回地址处理：

- 异常对象与抛出 pc 需要交给反优化 blob，入口是 `DeoptimizationBlob::unpack_with_exception()`。在 x86-64 上，这个入口约定异常 oop 在 `rax`、异常 pc 在 `rdx`，blob 会把 `rdx` 写回返回地址槽，使栈看起来像没有被补丁过；
- 返回 blob 之前，`SharedRuntime::raw_exception_handler_for_return_address` 还会调用 `StackOverflow::reguard_stack_if_needed()`：如果之前因为栈溢出把栈保护页撤掉，必须先补回 guard page，否则 deopt blob 里的 stack bang 可能再次踩爆栈；
- C1 有另一个入口 `unpack_with_exception_in_tls()`：C1 的异常路径不保证能把异常 oop / pc 一直留在固定寄存器里，所以把二者放在 `JavaThread` 的 `_exception_oop` / `_exception_pc` 字段中，再由 blob 从 TLS 读取；代码注释明确说明这是为 C1 保留的替代入口；
- 异常路径的 `fetch_unroll_info(Unpack_exception)` 在进入 helper 前会调用 `StackWatermarkSet::after_unwind(current)`，补做可能被延迟的栈 watermark 检查；而在 `unpack_on_stack` 中，顶层帧的 pc 会被替换成 `SharedRuntime::raw_exception_handler_for_return_address` 找到的异常 handler；
- JVMCI 编译的方法若找不到编译版异常 handler，则走 `Deoptimization::deoptimize_for_missing_exception_handler(nm)`：把 nmethod 标为 not entrant，在 MDO 的该 bci 数据上记录 `exception_seen`，以 `Reason_not_compiled_exception_handler` 调用 `deoptimize()`，最后返回 `unpack_with_exception_in_tls()`。这条原因在非 JVMCI 构建中不存在，常规 C1/C2 的 handler 查找由 `SharedRuntime::compute_compiled_exc_handler` 完成。

### 入口四：批量标记与 DeoptimizationScope

类加载/初始化、类卸载、JVMTI redefine、MethodHandle 依赖变化等场景，往往需要一次让一批 nmethod 失效。JDK 25 用 `DeoptimizationScope` 作为协调者（`runtime/deoptimization.hpp`）：

- 构造时把 `_required_gen` 设为当前已提交代际 `_committed_deopt_gen`；
- `mark(nm)` 如果 nm 还没被标记，就设置 `nm->_deoptimization_status`（`deoptimize` 或 `deoptimize_noupdate`），把 `nm->_deoptimization_generation` 设为当前 `_active_deopt_gen`，并把自己的 `_required_gen` 提高到该代；
- 若 nm 已被别的作用域标记，`mark` 直接转调 `dependent(nm)`，只取两者更高的代际需求，避免重复处理；
- `deoptimize_marked()` 分两条路：
  - 当前在 safepoint：直接提交 `_active_deopt_gen`，递增 `_active_deopt_gen`，调用 `Deoptimization::deoptimize_all_marked()`；
  - 并发：在 `NMethodState_lock` 下选一条线程成为 committing 线程（记录待提交代际、递增 `_active_deopt_gen`、置 `_committing_in_progress`），由它调用 `deoptimize_all_marked()`；其他线程在 `ThreadBlockInVM` 中 yield 等待，直到 `_committed_deopt_gen >= _required_gen`。若握手过程中又碰上 safepoint 并推进了代际，提交线程只保证 `_committed_deopt_gen` 不回退（`if (_committed_deopt_gen < committing) ...`）；
- `deoptimize_all_marked()` 做两件事：`CodeCache::make_marked_nmethods_deoptimized()` 把标记的 nmethod 置为 not entrant；然后 `Handshake::execute(DeoptimizeMarkedClosure)` 逐条 Java 线程执行 `JavaThread::deoptimize_marked_methods()`，从线程栈顶向下遍历，对 `should_be_deoptimized()` 的帧调用 `Deoptimization::deoptimize()` 打补丁。

代际编号解决的是并发重复提交与安全等待问题：多个线程在同一代标记可以合并为一次握手；提交之后的新标记拿到更大的代，不会被上一轮提交“顺带处理”；等待者用代际比较就能知道自己需要的那批失效是否已经完成，而不必每次全局停顿。

![反优化的入口与机器桩](./img/deoptimization-entry-paths-sketch.svg)

<p style="text-align: center;">图 3. 四条入口与两类机器桩：读法是上半部分对比 C2 UncommonTrapBlob 的立即展开与 DeoptimizationBlob 的延迟打补丁，下半部分看 DeoptimizationScope 如何用代际编号协调多线程握手。</p>

### DeoptimizationBlob 与 UncommonTrapBlob

`DeoptimizationBlob` 是 `SingletonBlob` 的子类，常驻 CodeCache；在 `SharedRuntime::generate_stubs()` 中由 `SharedRuntime::generate_deopt_blob()` 生成（各 CPU 后端分别实现，例如 `cpu/x86/sharedRuntime_x86_64.cpp`、`cpu/aarch64/sharedRuntime_aarch64.cpp`）。JDK 25 的 x86-64 实现还会先尝试从 AOT 代码缓存加载已归档的共享桩，生成后再写回 AOT 缓存；这是启动加速链路的一部分。`DeoptimizationBlob` 的入口偏移如下：

| 入口 | 是否 JVMCI 专有 | 用途 |
| :-- | :-- | :-- |
| `unpack()` | 否 | 正常延迟反优化，`exec_mode = Unpack_deopt` |
| `unpack_with_exception()` | 否 | 异常落在 deopt pc，异常 oop / pc 通过寄存器传入 |
| `unpack_with_reexecution()` | 否 | C1 重执字节码入口，`exec_mode = Unpack_reexecute` |
| `unpack_with_exception_in_tls()` | 否 | C1 异常入口，异常 oop / pc 在 `JavaThread` 字段中 |
| `uncommon_trap()` | 是 | JVMCI 从 blob 直接进入 uncommon trap 的入口偏移 |
| `implicit_exception_uncommon_trap()` | 是 | JVMCI 处理隐式异常（如空指针）时进入 uncommon trap 的入口偏移 |

`DeoptimizationBlob` 的基本执行序列（以 x86-64 为例，其他架构在寄存器与保存区上不同，但 C++ 契约一致）：

1. 保存现场：`RegisterSaver::save_live_registers` 保存活动寄存器和向量寄存器，并生成 oop map，使 `fetch_unroll_info` 中的 GC 能扫描寄存器；
2. 根据入口设置 `exec_mode`（`Unpack_deopt` / `Unpack_reexecute` / `Unpack_exception`），放在 callee-saved 寄存器中跨 C 调用保存；
3. 调用 `Deoptimization::fetch_unroll_info(thread, exec_mode)`，返回 `UnrollBlock*`；若 `UnrollBlock::_unpack_kind == Unpack_exception`，还需要把 TLS 中的异常 oop/pc 放回保存区，以便后续恢复结果寄存器；
4. 弹出旧的编译帧（按 `_size_of_deoptimized_frame` 调整 sp），按 `_caller_adjustment` 调整调用者栈空间（解释器调用者可能需要额外 locals 槽位，或 MethodHandle 调用点的参数个数与形参不同）；
5. 依据 `_frame_sizes` 与 `_frame_pcs` 从最老帧到最年轻帧在栈上压出骨架解释帧；再调用 `unpack_frames(thread, exec_mode)` 填充每张帧的 locals/expressions/monitors，恢复返回寄存器并 `ret` 到解释器；
6. 在 x86-64 的 blob 尾部，`unpack_frames` 完成后会从保存区恢复 `xmm0` 与 `rax`（返回浮点/整型结果），然后 `leave; ret` 交还给解释器入口。

`UnrollBlock` 是 blob 与 C++ 之间的唯一契约对象，关键字段包括：

| 字段 | 含义 |
| :-- | :-- |
| `_size_of_deoptimized_frame` | 当前被替换的编译帧大小，blob 用它把旧帧从栈上弹出 |
| `_caller_adjustment` | 调用者栈需要额外调整的字节数；被反优化帧是最老帧时，解释器需要比编译调用者预留更多的 locals / 参数空间 |
| `_caller_actual_parameters` | 解释器调用点上实际的参数个数；主要供热帧的 bci 计算与 MethodHandle 调用点使用 |
| `_number_of_frames` / `_total_frame_sizes` | 需要展开的解释帧数量与总大小 |
| `_frame_sizes` / `_frame_pcs` | 每张骨架帧的大小与入口 pc；注意顺序是从最老帧到最年轻帧，和 `vframeArrayElement[0]`（最年轻）相反 |
| `_register_block` | 为 callee-saved 寄存器预留的保存区；当前 `unwind_callee_save_values` 已为空占位，主要随 `UnrollBlock` 分配/释放 |
| `_return_type` | 最顶层帧调用点的返回类型；只有 `Unpack_exception` 时被强制改成 `T_OBJECT`，防止 blob 的返回值恢复覆盖异常对象 |
| `_initial_info` | 平台相关的初始帧信息（x86 上涉及 `rbp`） |
| `_unpack_kind` | 即 `UnpackType`，在 `fetch_unroll_info_helper` 期间可能因异常/重分配失败被改写 |

`frame_sizes` 与 `frame_pcs` 的顺序值得单独记：`vframeArrayElement` 下标 0 是最年轻帧，但汇编桩希望从“最老帧”开始逐个压栈，因此 `fetch_unroll_info_helper` 计算 `frame_sizes[number_of_frames - 1 - index]`，把数组倒过来；`frame_pcs[number_of_frames]` 额外放一个 `Interpreter::deopt_entry(vtos, 0)` 作为最终返回地址。`fetch_unroll_info_helper` 还会重新读取“deopt 帧的调用者”的 pc，因为从创建 vframeArray 到真正解包之间，调用者可能也被别的线程/另一轮反优化处理过，不能复用旧快照里的 `array->sender().pc()`。

## From Compiled Frame to Interpreter Frame

这是反优化最核心的部分：编译帧里没有完整 locals、没有表达式栈、没有按 JVMS 排列的 monitor 记录，甚至连“一个物理帧对应几个 Java 激活”都不固定（因为内联）。`fetch_unroll_info_helper` 要先把这些信息从 nmethod 的只读调试信息里解出来，暂存为 `vframeArray`；`unpack_frames` 再把它们铺成解释器帧。

![vframeArray 重建](./img/deoptimization-vframe-reconstruction-sketch.svg)

<p style="text-align: center;">图 4. vframeArray 重建：读法是左侧从 PcDesc 查 ScopeDesc 链与 ScopeValue，中间看 fetch_unroll_info_helper 的六步搬运，右侧看 vframeArrayElement 如何按最年轻到最老的顺序被 unpack_to_stack 铺回解释帧，底部列出重分配失败、同步入口、MethodHandle 与生命周期四个例外。</p>

### 调试信息：编译器留下的“状态账本”

nmethod 里与反优化相关的调试信息由三层组成：

1. **`PcDesc`（`code/pcDesc.hpp`）**：按 pc 排序的记录，保存 `pc_offset`、`scope_decode_offset`、`obj_decode_offset` 和 flags（`PCDESC_reexecute`、`PCDESC_is_method_handle_invoke`、`PCDESC_return_oop`、`PCDESC_rethrow_exception`、`PCDESC_has_ea_local_in_scope`、`PCDESC_arg_escape`）。运行时用 `nmethod::scope_desc_at(pc)` 或 `pc_desc_at(pc)` 从当前 pc 找到对应记录；
2. **`ScopeDesc`（`code/scopeDesc.hpp`）**：描述一个 Java 方法激活，字段包括 `_method`、`_bci`、`_reexecute`、`_rethrow_exception`、`_return_oop`、是否含标量替换对象、`sender_decode_offset` 等，并提供 `locals()`、`expressions()`、`monitors()`、`objects()`、`sender()`。**内联**在调试信息里表现为一条 `ScopeDesc` 链：最年轻的方法在前，`sender()` 指向它在内联关系中的调用者，直到最外层；
3. **`ScopeValue`（`code/debugInfo.hpp`）**：描述一个值此刻在哪里。常见子类包括 `LocationValue`（寄存器或栈槽地址）、`ConstantIntValue` / `ConstantOopReadValue`（常量）、`ObjectValue`（一个对象及其字段的递归描述，字段本身也是 `ScopeValue` 列表），以及用于自动装箱、虚拟对象等特化的值类型。对于被标量替换的对象，`ObjectValue` 描述的就是“本来应该分配在堆上、但现在只存在于寄存器/栈槽/虚拟字段里”的对象图。

`DebugInfo` 的读写流按 `PcDesc` 里给出的偏移解码，因此 nmethod 只需要为**可能 safepoint 或可能 deopt 的 pc** 保存一份 scope 状态，而不是为每条机器指令都保存。编译器的调试信息生成与 `ScopeDesc` 的编码由 C1/C2 的调试信息发射器完成，读取端在 `scopeDesc.cpp` 与 `debugInfo.cpp`；这套格式和数据同时服务于栈遍历、异常处理、JVMTI 与反优化，不是“调试器专用信息”。

### 打包：fetch_unroll_info_helper 的六步

`fetch_unroll_info_helper`（`runtime/deoptimization.cpp`）负责把当前 `deoptee` 编译帧编成 `vframeArray` 与 `UnrollBlock`。它的主干可以拆成六步：

1. **让栈可遍历并建立 deopt 上下文**：普通入口 `fetch_unroll_info` 先递增 `Thread::_in_deopt_handler`（异步栈遍历据此知道栈上有临时 stub 帧，不能按普通 Java 帧处理）；`fetch_unroll_info_helper` 先调用 `StackWatermarkSet::before_unwind(current)`，再创建 `DeoptResourceMark` 并把它挂到线程上；`stub_frame = current->last_frame()`，`deoptee = stub_frame.sender(&map)`，从 `deoptee.cb()` 取 nmethod。
2. **展开 compiledVFrame 链**：`vframe::new_vframe(&deoptee, &map, current)` 从 `PcDesc` → `ScopeDesc` 解码，随后沿 `sender()` 一直走到栈顶，把每个 `compiledVFrame` 填入 `chunk`。这个数组包含内联展开后的全部 Java 激活，0 号是最内层/最年轻的激活；若 nmethod 由 C2/JVMCI 编译且开启 EA/自动装箱消除等，还会按需调用 `rematerialize_objects`。
3. **物化标量替换对象并恢复锁**：`rematerialize_objects` 内部调用 `realloc_objects` 重新分配被标量替换的对象，并用 `reassign_fields`、`reassign_type_array_elements`、`reassign_object_array_elements` 回填字段/数组元素。**先分配全部对象、再统一回填**，才能正确处理对象图中的相互引用；反优化发生在一个返回 oop 的调用之后时，还要先把返回值保存到 `Handle`，因为重分配可能触发 GC。之后执行 `restore_eliminated_locks`，用 `relock_objects` 恢复被锁消除的 monitor；`EscapeBarrier::objs_are_deoptimized` 防止同一物理帧被重复重分配/重锁。
4. **处理异常重抛与 JVMTI 快照**：如果最内层 `ScopeDesc` 的 `rethrow_exception()` 为真，从表达式栈顶取出异常对象交给 `exceptionObject`（JVMCI 会据此把 `exec_mode` 切到 `Unpack_exception`）；`create_vframeArray` 生成数组后，`JvmtiDeferredUpdates::delete_updates_for_frame` 清掉该帧上延迟的调试器本地变量更新，因为此后的状态已经进入新帧。
5. **生成 vframeArray 与 UnrollBlock**：`create_vframeArray` 调用 `vframeArray::allocate`，逐个 `vframeArrayElement::fill_in`：把 `compiledVFrame` 的 method、bci、`should_reexecute`、locals/expressions（转为 `StackValueCollection` 的离栈原始字）、monitors（迁入 `MonitorChunk` 的 `BasicObjectLock`）复制出来；数组分配在 C 堆（`mtCompiler`）上，因为接下来 Java 线程栈本身要被改写。随后计算每张解释帧的 `on_stack_size`、`frame_pcs`、`caller_adjustment`、`return_type` 等，填入 `UnrollBlock`。
6. **锁定“不再 safepoint”的窗口**：步骤 3 的重分配可能 GC 之后，代码用 `NoSafepointVerifier` 保证从对象重分配、vframeArray 打包到 `unpack_frames` 完成之间不会发生 safepoint；原因很直接：`vframeArrayElement` 里的 locals/expressions 以原始 `intptr_t` 形式保存 oop，GC 不会扫描这份 C 堆临时快照，一旦中途 safepoint 并移动对象，快照就会失效。`create_vframeArray` 之后还有 `guarantee(array->unextended_sp() == unpack_sp)`，确保将要 unpack 的 vframeArray 与当前 stub frame 的栈位置严格对应；若反优化点是 MethodHandle 调用点，`unpack_sp` 会改用 `deoptee.unextended_sp()`。

`vframeArray` 的结构在 `runtime/vframeArray.hpp` 中注释得很清楚：

```text
fixed part
  description of the original frame
  _frames - number of vframes in this array
  adapter info
  callee register save area
variable part
  vframeArrayElement   [ 0 ]
  ...
  vframeArrayElement   [_frames - 1]
```

固定部分由 `_owner_thread`、`_original`、`_caller`、`_sender`、`_unroll_block`、`_frame_size`、`_frames`、`_callee_registers[RegisterMap::reg_count]` 组成；可变部分是连续的 `vframeArrayElement`。每个元素只保存重建一张解释帧所需的全部数据：

```cpp
class vframeArrayElement {
  frame _frame;                  // 最终要填入的解释帧
  int _bci;                      // raw bci
  bool _reexecute;               // 是否重执该字节码
  Method* _method;
  MonitorChunk* _monitors;       // 从栈上搬下来的 monitor（BasicObjectLock）
  StackValueCollection* _locals;
  StackValueCollection* _expressions;
};
```

`fill_in` 把 `compiledVFrame::locals()` / `expressions()` 中的 `StackValue` 转成数组槽位：`T_OBJECT` 存原始 oop 指针（`cast_from_oop<intptr_t>`，不创建 Handle），`T_CONFLICT` 表示死槽位并留空，`T_INT` 存原始整数；这也是为什么上一步的 `NoSafepointVerifier` 必须紧跟着它。monitor 侧，`fill_in` 把 `MonitorInfo` 的锁从栈上搬入 `MonitorChunk`，并在 `owner_is_scalar_replaced()` 时把 owner 置空（说明该对象的标量版本未能恢复，后面会走重分配失败路径）；否则要求当前线程确实持有该锁，再用 `lock()->move_to(monitor->owner(), dest->lock())` 迁移。

最后，`fetch_unroll_info_helper` 还要处理两个布局细节：

- **调用者可能是编译帧，也可能是解释帧**：如果 `deopt_sender` 是解释帧，且 `callee_locals > callee_parameters`，调用者栈需要扩展出额外 locals 槽位；如果调用者是编译帧（或 MethodHandle 调用点），则按 `last_frame_adjust(0, callee_locals)` 调整。`_caller_adjustment` 就是把这件事告诉 blob。
- **最顶层帧的返回类型**：通过 `Bytecode_invoke_check(method, bci)` 检查最内层方法在陷阱点是否是一条 invoke；有效时取 `result_type()`，否则为 `T_ILLEGAL`。这个类型写入 `UnrollBlock::_return_type`，供 blob 的返回值恢复逻辑使用；异常模式下会被改成 `T_OBJECT`。

### 解包：unpack_frames 与 unpack_on_stack

`unpack_frames` 是一个 `JRT_LEAF` 函数（不进入完整 VM 状态、期间不能 safepoint），它的职责是把 `vframeArray` 铺成真正的解释器帧，并返回一个 `BasicType` 告诉调用桩如何恢复返回值：

1. 取当前线程的 `vframe_array_head()` 作为 `array`，取 `UnrollBlock* info`；`Continuation::notify_deopt` 通知 continuation 机制；临时清空 `last_Java_sp`，因为此时栈即将被重排、暂时不可遍历，清空可避免 JFR 在这段时间尝试走栈；
2. 调用 `array->unpack_to_stack(stub_frame, exec_mode, caller_actual_parameters)`；
3. 恢复 `last_Java_sp`；若 `exec_mode == Unpack_exception` 把返回类型强制为 `T_OBJECT`；
4. `cleanup_deopt_info(thread, array)`：把 `vframe_array_head` 置空，把当前数组挪到 `vframe_array_last`，释放上一次的 `vframe_array_last` 与 `UnrollBlock`，释放 `DeoptResourceMark`、清理 `deopt_compiled_method`，最后递减 `_in_deopt_handler`。

`unpack_to_stack` 先根据 `stub_frame.sender(&map)` 取得汇编桩已经压好的骨架解释帧，逐个赋给每个 `vframeArrayElement::_frame`；然后**从最老帧（`frames() - 1`）向最年轻帧（`0`）**依次调用 `unpack_on_stack`：

- 计算当前帧的 `callee_parameters` / `callee_locals`：年轻帧的方法就是当前帧调用点的被调者，所以要用当前帧的 bci 去解析 `Bytecode_invoke`，必要时把 `has_member_arg()` 的额外参数算进去；
- `layout_activation` 根据方法 `max_locals`、当前表达式栈深度、monitor 数量、调用者帧类型等信息，把骨架帧空间修正为真正可运行的模板解释器帧；
- 读取 `raw_bci` / `should_reexecute` 计算 `bcp` 与解释器 `pc`：`SynchronizationEntryBCI` 走 `deopt_entry(vtos, 0)`；`should_reexecute` 走 `deopt_reexecute_entry`；普通情况走 `deopt_continue_after_entry` 并把 `use_next_mdp` 置 true；
- 若是顶层帧，按 `exec_mode` 覆盖 pc（见前面 `UnpackType` 一节）；
- 把 `MonitorChunk` 中的 `BasicObjectLock` 按嵌套顺序搬入解释器帧的 monitor 槽位（`previous_monitor_in_interpreter_frame` 从最内层向外走），把 locals 与 expressions 的 `StackValue` 写入帧槽位，并设置 `bcp`、`mdp`（若开启 `ProfileInterpreter`）。

`unpack_to_stack` 中还有一些容易被忽略的边界处理：

- **callee-save 寄存器**：`unwind_callee_save_values` 在当前 JDK 25 实现里是空占位；源码注释明确说明 C2 已不再保留需要跨调用恢复的 callee-save 寄存器，历史上为 C2I adapter 预留的逻辑已不需要。不要把旧页把它当成实际寄存器恢复机制的说法当真；
- **重分配失败**：如果 `realloc_failures` 为真，`fetch_unroll_info_helper` 会先清空当前线程的 ScopedValue 绑定（源码注释：This destroys all ScopedValue bindings），再调用 `pop_frames_failed_reallocs`，记录 `frames_to_pop_failed_realloc` 并将该 vframeArray 中所有 monitor 从内到外释放。后续在 `fetch_unroll_info_helper` 里，如果 `frames_to_pop_failed_realloc() > 0 && exec_mode != Unpack_uncommon_trap`，会把 pending exception 转成 `exception_oop` 并把 `exec_mode` 改成 `Unpack_exception`；解释器在 `exception_handler_for_exception` 中逐帧弹出这些帧，避免带着一个没有恢复完整的标量对象继续执行。C2 的 uncommon trap 模式下则保持在 trap 语义中，由异常处理路径清理；
- **JVMTI PopFrame**：若 `JvmtiExport::can_pop_frame()` 且当前正在为 PopFrame 强制反优化重执行，`fetch_unroll_info_helper` 会把 `popframe_preserved_args_size_in_words()` 记入 `popframe_extra_args`，为被弹出的最顶层激活保留参数；`unpack_on_stack` 在最顶层相应把 pc 改成 `remove_activation_preserving_args_entry()` 或 `deopt_entry(vtos, 0)`；
- **`Unpack_none`**：JVMTI 检查或 `EscapeBarrier` 需要读取一个只存在于标量中的对象或锁时，`deoptimize_objects_internal` 只做 `rematerialize_objects` / `restore_eliminated_locks`，不创建要铺回栈的 vframeArray，也不进入普通 `unpack_on_stack` 流程。

## Observability and Diagnostics

旧页在这一节给出了两个相反的结论：“`deoptimization` tag 没有生产者”“JFR 没有 deopt 事件”。按 JDK 25 源码，这两句都要修正；但同时必须注意它们**只覆盖 uncommon trap 入口**，不是所有反优化路径。

### 统一日志：-Xlog:deoptimization=debug

`runtime/deoptimization.cpp` 的 `log_deopt` 中：

```cpp
LogTarget(Debug, deoptimization) lt;
if (lt.is_enabled()) {
  LogStream ls(lt);
  ...
  ls.print_cr("pc=" INTPTR_FORMAT " relative_pc=" INTPTR_FORMAT, ...);
}
```

它只在 `uncommon_trap_inner` 的 “Log Deoptimization event for JFR, UL and event system” 代码块中调用。因此：

- 使用 `-Xlog:deoptimization=debug` 可以看到每个 uncommon trap 经过该入口时的一行日志，包含编译 id、方法名、`trap_bci` / `osr_bci`、reason、action、pc 和相对 pc；
- 使用默认的 `-Xlog:deoptimization`（`info` 级别）**不会输出**，因为 `log_deopt` 的级别是 `Debug`；
- 延迟打补丁触发的 `deoptimize_frame`、批量 `deoptimize_marked_methods`、异常入口以及 JVMTI `deoptimize_objects_internal` **不经过** `uncommon_trap_inner`，因此不会出现在 `deoptimization` 日志里，需要结合 `TraceDeoptimization` 或 JFR/其他日志观察。

### JFR：jdk.Deoptimization

`jfr/metadata/metadata.xml` 定义了 `Deoptimization` 事件（运行时事件类型 `jdk.Deoptimization`），字段包括：

| 字段 | 含义 |
| :-- | :-- |
| `compileId` | 触发陷阱的 nmethod 编译 id |
| `compiler` | 编译器类型（C1/C2/JVMCI） |
| `method` | 陷阱所在方法（可以是内联链中的一个方法） |
| `lineNumber` / `bci` / `instruction` | 源码行号、字节码下标、当前字节码操作码 |
| `reason` / `action` | 反优化原因与动作 |

事件带线程与栈轨迹（metadata 中 `thread="true" stackTrace="true"`）。`post_deoptimization_event` 在 `EventDeoptimization::is_enabled()` 时注册 `DeoptReasonSerializer` / `DeoptActionSerializer`，填充字段并 `commit()`；它也只从 `uncommon_trap_inner` 调用。可以用：

```bash
java -XX:StartFlightRecording=filename=deopt.jfr,settings=profile MyApp
jfr print --events jdk.Deoptimization deopt.jfr
```

查看记录中的反优化事件。JFR 的好处是能带线程、栈与方法/行号，适合把反优化事件与同期的编译、GC、方法执行记录对齐。

### TraceDeoptimization 与统计输出

`TraceDeoptimization` 是 `product + DIAGNOSTIC` 的 false 默认 flag（`runtime/globals.hpp`），需要先解锁诊断选项：

| Flag / 入口 | 类型与默认值 | 实际能看到什么 |
| :-- | :-- | :-- |
| `TraceDeoptimization` | product + DIAGNOSTIC，false | `uncommon_trap_inner` 打印 `UNCOMMON TRAP ... reason= action= ...`；`create_vframeArray` 打印 `DEOPT PACKING`；`vframeArray::unpack_to_stack` 打印 `DEOPT UNPACKING`；`fetch_unroll_info_helper` / `rematerialize_objects` 打印保存的 oop 结果与重分配对象详情。是排查“哪个方法/哪条路径触发反优化”的首选 |
| `LogCompilation` | product + DIAGNOSTIC，false | 与 TraceDeoptimization 共用 `xtty`（编译日志）通道，输出 `<uncommon_trap>` / `<deoptimized>` 以及 `observe trap` / `trap_action_change` 等元素，适合和 C2 编译日志对照 |
| `PrintMethodData` | product + DIAGNOSTIC，false | 退出时打印带 profile 的方法 MDO，其中能看到每 bci 的 `trap(...)` 状态；适合确认“某个 bci 是否已经被记为反复失败” |
| `LogVMOutput` | product + DIAGNOSTIC，false | 退出时触发 C2 统计块，其中包含 `Deoptimization::print_statistics()` 的 `Deoptimization traps recorded:` 直方图（按 reason / action / bytecode 分类） |
| `DeoptimizeOnAllocationException` | product + DIAGNOSTIC，false | 分配抛异常时改为反优化、不就地走编译异常 handler，用于测试分配失败路径 |
| `DeoptimizeNMethodBarriersALot` | product + DIAGNOSTIC，false | 压力测试用：让 nmethod barrier 频繁触发反优化 |
| `DeoptimizeALot` / `DeoptimizeRandom` / `DeoptimizeOnlyAt` / `DeoptimizeALotInterval` | develop，false / "" / 5 | **只在 fastdebug 构建存在**：每次/随机在 runtime 出口反优化；生产 JVM 设置无效 |
| `DeoptimizeObjectsALot` + 3 个配套参数 | develop，false / 5 / 1 / 1 | **只在 fastdebug 构建存在**：并发线程周期性回退逃逸分析优化，用于测试对象重分配/锁恢复的并发路径 |
| `LoomDeoptAfterThaw` | develop，false | **只在 fastdebug 构建存在**：虚拟线程 thaw 之后强制反优化，测试 Continuation 与 deopt 的交互 |
| `ProfileTraps` | develop_pd，平台相关 | 控制是否按 bci 记录 trap 状态；C2/JVMCI 的每 bci 反馈逻辑以它为开关 |
| `PrintDeoptimizationDetails` / `DebugDeoptimization` | develop，false | 仅在 fastdebug 构建中提供更细的反优化打印/自检 |

`Deoptimization::total_deoptimization_count()`、`deoptimization_count(reason_str, action_str)` 与 `print_statistics()` 也在 WhiteBox（`prims/whitebox.cpp`）中暴露，供 jtreg/WhiteBox 测试断言使用；普通产品 JVM 中可通过 `LogCompilation` / `LogVMOutput` 间接触发统计打印。`PrintOptoStatistics` 是 `develop` flag，不能当作产品 JVM 的可用开关。

### 三个典型观测问题

- **“为什么同一个方法反复反优化？”** 用 `-XX:+UnlockDiagnosticVMOptions -XX:+TraceDeoptimization` 抓 `UNCOMMON TRAP` 行，关注 `reason`、`action`、`bci`、`compile_id`，再看 `DEOPT PACKING` 里 vframeArray 的 scope 链，确认是否是内联加深了同一处失败；随后用 `PrintMethodData` 看该 bci 的 `trap(...)` 是否已进入 `Reason_many`，就能判断运行时是否已经把该点升级为 `make_not_entrant` / `make_not_compilable`。
- **“`-Xlog:deoptimization=debug` 为什么没输出？”** 先确认反优化是否走 uncommon trap 入口；如果是从批量标记、类卸载或 JVMTI 触发，日志不会输出，应该改用 `TraceDeoptimization` 的 `DEOPT PACKING` / `DEOPT UNPACKING` 或 JFR 的 `jdk.Deoptimization`（后者同样只记录 uncommon trap，延迟路径需要看 `jdk.ClassLoad` / `jdk.Compilation` 等外围事件与 `-XX:+TraceDeoptimization` 的长输出）。
- **“为什么 `Action_none` 之后还在反优化？”** `Action_none` 只表示本次不改写 nmethod 状态、不更新 trap 历史；当前执行已经退回解释器，下一次再次调用同一 nmethod 仍可能命中同一陷阱。只有编译器在下一轮 `too_many_traps` / `too_many_recompiles` 判断后不再生成该陷阱，或者 nmethod 被其他机制作废，循环才会停止。

## Key Takeaways

- 反优化的本质是**用 nmethod 的调试信息重建完整 JVMS 状态**，不是简单地“跳到解释器”；对象身份、monitor 嵌套顺序与内联帧顺序都必须精确恢复。
- `DeoptReason` 说明“为什么失败”，`DeoptAction` 是编译器对“怎么处理 nmethod”的请求，`UnpackType` 决定“回到解释器后从哪条字节码继续”，三者共同通过 `trap_request` / `UnrollBlock` 传递。
- 按 bci 记录的原因只有 `Reason_none` 之后到 `Reason_RECORDED_LIMIT`（`Reason_profile_predicate`）的 8 个；其余原因按方法/全局计数，部分在记账前折叠到基础原因，多个不同原因会在同一 bci 折叠成 `Reason_many`。
- C2 的 uncommon trap 走独立的 `UncommonTrapBlob` 并立即展开；延迟路径只是给返回地址打补丁，等目标线程返回时进入 `DeoptimizationBlob::unpack()`；异常路径分别有寄存器入口与 C1 的 TLS 入口。
- JDK 25 的批量反优化由 `DeoptimizationScope` 用代际编号协调：`mark` 只记录代际，`deoptimize_marked` 再通过 safepoint 或 handshake 让各线程处理自己栈上的帧；`deoptimize_all_marked` 是这一步的底层执行函数。
- `vframeArray` 是 C 堆上的短命快照，数组元素 0 是最年轻帧；打包后由 `NoSafepointVerifier` 保护到 `unpack_frames` 完成，`vframe_array_last` 只作调试/校验残留，下一次 cleanup 或线程退出时释放。
- JDK 25 的观测入口是 `-Xlog:deoptimization=debug`、JFR `jdk.Deoptimization`、`TraceDeoptimization`、`LogCompilation` / `PrintMethodData`；它们对 uncommon trap 路径最直接，延迟与批量路径需要组合 `TraceDeoptimization` 和 JFR/编译日志观察。

## Links

- [JIT](/docs/CS/Java/JDK/JVM/JIT.md)
- [c1](/docs/CS/Java/JDK/JVM/c1.md)
- [interpreter](/docs/CS/Java/JDK/JVM/interpreter.md)
- [frame](/docs/CS/Java/JDK/JVM/frame.md)
- [CodeCache](/docs/CS/Java/JDK/JVM/CodeCache.md)
- [Safepoint](/docs/CS/Java/JDK/JVM/Safepoint.md)

## References

- [JEP 483: Ahead-of-Time Class Loading & Linking](https://openjdk.org/jeps/483)
- [JDK 25 release page](https://openjdk.org/projects/jdk/25/)
- [Java SE 25 — Options to Control the Runtime Behavior of the JVM](https://docs.oracle.com/en/java/javase/25/vm/java-options-to-control-runtime-behavior.html)