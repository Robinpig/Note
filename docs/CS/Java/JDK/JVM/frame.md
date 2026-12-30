## Version Baseline

> [!NOTE]
> **版本口径：JDK 25 LTS**（HotSpot 源码 tag `jdk-25.0.5-ga`）。本主题最容易照旧资料抄错的三处先钉死：
>
> 1. **`frame` 没有子类家族**。`interpreterFrame` / `compiledFrame` / `entryFrame` / `nativeFrame` / `sentryFrame` / `runtimeFrame` / `javaFrame` / `optimizedFrame` 等在 JDK 25 全树已无对应类，帧类型改成 `frame` 上的一组**非虚谓词**；只有 Zero 平台还保留自己的 `EntryFrame`。
> 2. **紧凑对象头在 JDK 25 是可选实验特性**（JEP 519，需 `-XX:+UseCompactObjectHeaders`），默认仍是宽头，且不改变栈槽宽度——一个 JVM 栈槽恒等于一个机器字。`BasicLock` 也不是单一 `_monitor` 字段，而是按 `LockingMode` 复用的 `volatile uintptr_t _metadata`。
> 3. **帧不一定在线程栈上**。Loom 之后 `frame` 可以指向 Java 堆里的 `StackChunk`（`_on_heap == true`），此时内部指针全部以相对 fp 的 `int` 偏移存储，`sp()` / `fp()` / `id()` 对这类帧不可直接使用。
>
> 详见 [JVM 版本基线](/docs/CS/Java/JDK/JVM/JVM.md?id=version-baseline)。

## Introduction

HotSpot 里的 `frame` 不是一个对象，而是**对一段栈内存的解读方式**。它只装 `sp / fp / pc / cb / oop_map` 这几个指针与少量状态位，字段全是可拷贝的值，没有基类、没有虚函数、不继承 `ResourceObj`。类注释同时给出了它和 `vframe` 的分工：

```cpp
// A frame represents a physical stack frame (an activation).  Frames
// can be C or Java frames, and the Java frames can be interpreted or
// compiled.  In contrast, vframes represent source-level activations,
// so that one physical frame can correspond to multiple source level
// frames because of inlining.
```

正因为 `frame` 是值类型，栈遍历、GC 根扫描、反优化、JVMTI 才敢在热路径上按值返回、按值拷贝、随手重建帧。需要多态的是**源码级视图** `vframe`：一个物理编译帧内部可能内联了三层方法，`vframe` 负责把它展开成三个源码级激活。

本页是「栈帧」家族的**实现主页**：帧字段、种类判定、sender 链、x86 与 aarch64 差异、堆上帧、解释器帧布局、`vframe` 家族与 `vframeArray`。与 [Stack](/docs/CS/Java/JDK/JVM/Stack.md) 的分工是固定的：**Stack 讲这块内存**（`-Xss`、守卫页、stack banging、`StackOverflowError`），**本页讲如何解读其中一段**。所以栈大小与保护页的数字不在本页重复。

## Mental Model

把一帧的生命周期拆成四步，后面的章节都挂在这四步上：

1. **先有物理帧**：线程栈上按 ABI 压出一段槽位；解释器帧有固定元数据槽，编译帧由 `CodeBlob::frame_size()` 描述大小。
2. **再用 `frame` 句柄指向它**：`{sp, unextended_sp, fp, pc}` 四个地址足以定位一个物理帧；`_cb` 与 `OopMap` 由 `pc` 惰性查得。
3. **用谓词判断种类**：只看 `pc` 落在哪里、`_cb` 是什么类型，就能分出解释器帧、entry 帧、编译帧、native 帧、runtime stub、upcall stub 等，不需要虚表。
4. **用 sender 链向老帧走**：不同帧类型用不同的公式恢复调用方 sp 与 pc；走到 entry 帧时改从 `JavaFrameAnchor` 重建调用方，走到 C 帧时切换到 `os::get_sender_for_C_frame()`。
5. **再往上是源码级视图**：`vframe` 组合一个 `frame` 与 `RegisterMap`，编译帧借助 `ScopeDesc` 链展开成多个 `vframe`；反优化时用 `vframeArray` 把待回放的解释器帧蓝图暂存到 C 堆。

## Frame As Value Type

`frame` 的字段清单（`runtime/frame.hpp` + 平台文件 `cpu/x86/frame_x86.hpp`）是理解一切遍历逻辑的起点：

| 字段 | 位置 | 作用 |
| :-- | :-- | :-- |
| `union { intptr_t* _sp; int _offset_sp; }` | `runtime/frame.hpp` | 栈上存绝对 sp；堆上 chunk 帧存相对偏移 |
| `address _pc` | `runtime/frame.hpp` | 本帧下一条要继续执行的指令，不是硬件返回地址 |
| `mutable CodeBlob* _cb` | `runtime/frame.hpp` | 拥有 `_pc` 的 CodeBlob，帧类型判定的入口 |
| `mutable const ImmutableOopMap* _oop_map` | `runtime/frame.hpp` | 编译帧 / stub 帧的 OopMap，惰性求值 |
| `deopt_state _deopt_state` | `runtime/frame.hpp` | `not_deoptimized` / `is_deoptimized` / `unknown` |
| `bool _on_heap` | `runtime/frame.hpp` | 是否为堆上 continuation 帧 |
| `DEBUG_ONLY(int _frame_index)` | `runtime/frame.hpp` | chunk 内帧序号，栈上帧为 -1 |
| `union { intptr_t* _fp; int _offset_fp; }` | `cpu/x86/frame_x86.hpp` | 帧指针；aarch64 同样存在 |
| `union { intptr_t* _unextended_sp; int _offset_unextended_sp; }` | `cpu/x86/frame_x86.hpp` | 被 callee 扩展前的调用方 sp |
| `bool _sp_is_trusted` | `cpu/aarch64/frame_aarch64.hpp` | **仅 aarch64**：`_sp` 能否用来推 sender_sp |

支撑「纯值」的三条证据：

1. **无虚表、无基类**：`class frame` 后直接 `private:`，全类没有 `virtual`；对侧 `vframe` 才是 `ResourceObj` 子类，类型判定用虚函数。
2. **相等即值相等**：`frame::equal()` 逐项比较 `sp / unextended_sp / fp / pc`；`frame::id()` 返回 `real_fp()`，地址就是身份。默认构造的 `frame()` 是空帧（`is_empty()` 判 `_pc == nullptr`），`frame::next_frame()` 用它表示“走不下去”。
3. **不继承 `AnyObj`**：`AnyObj` 在 ASSERT 构建下要为记录分配位置多付两个字（`_allocation_t[2]`），而帧的拷贝次数以万计，保持纯值才能零开销传递。

最直接的例子是 JFR 的**静态 helper**（`runtime/frame.hpp` 的 `#if INCLUDE_JFR` 区域）：不构造 `frame`，直接从裸 `fp` / `sp` 取值——`interpreter_bcp(fp)` 读 `fp[interpreter_frame_bcp_offset]`、`return_address(sp)` 读 `sp[-1]`、`fp(sp)` 读 `sp[-2]`。调用方是异步采样器 `jfr/periodic/sampling/jfrSampleRequest.cpp`：信号语境里不能分配对象、不能拷寄存器表，只有纯地址运算能活下来。同理，GC 扫 Java 帧不需要完整 `RegisterMap`——Java 帧除 `rbp` 外没有 callee-saved 寄存器，于是有 constexpr 单例 `SmallRegisterMapNoArgs` / `SmallRegisterMapWithArgs`（`runtime/smallRegisterMap.inline.hpp`），`oops_interpreted_do` 被模板化以同时接受两者。

![frame 值类型与帧种类谓词](./img/frame-value-kinds-sketch.svg)

<p style="text-align: center;">图 1. frame 值类型与帧种类谓词：读法是先看左上六行字段，知道每个 `frame` 只带指针、偏移和状态；再看右上三条值语义证据（无虚表、equal/id 即值、默认空帧）；接着看下方六条谓词如何只看 `pc` 与 `_cb` 就分出帧种类；最后看底部 JFR / SmallRegisterMap / 不继承 AnyObj 三个热路径用法。</p>

## Frame Kinds As Predicates

| 谓词 | 判定依据 |
| :-- | :-- |
| `is_interpreted_frame()` | `Interpreter::contains(pc())` |
| `is_compiled_frame()` | `_cb->is_nmethod() && is_java_method()` |
| `is_native_frame()` | nmethod 且 `is_native_method()` |
| `is_runtime_frame()` | `_cb->is_runtime_stub()` |
| `is_safepoint_blob_frame()` | `_cb->is_safepoint_stub()` |
| `is_stub_frame()` | `StubRoutines::is_stub_code(pc)` 或 adapter blob |
| `is_entry_frame()` | `StubRoutines::returns_to_call_stub(pc())` |
| `is_upcall_stub_frame()` | `_cb->is_upcall_stub()` |
| `is_java_frame()` | interpreted 或 compiled |
| `is_ignored_frame()` | 恒 false（注释 `FIXME: some LambdaForm frames should be ignored`） |
| `is_deoptimized_frame()` | `_deopt_state == is_deoptimized` |
| `is_heap_frame()` | `_on_heap` |
| `is_first_frame()` | entry 帧且 `entry_frame_is_first()`，或 upcall stub 到底 |

判定的三个底层来源全部只看 `pc` 与 `_cb`，**不读栈内存**：

- **解释器帧**：`Interpreter::contains(pc)` → `_code != nullptr && _code->contains(pc)`（`interpreter/templateInterpreter.hpp`），`_code` 是启动时生成的 codelet 队列。
- **entry 帧**：一次相等比较 `return_pc == _call_stub_return_address`（`cpu/x86/stubRoutines_x86.hpp`、`cpu/aarch64/stubRoutines_aarch64.hpp`），该地址由 stubGenerator 生成 call_stub 时记录。
- **其余帧**：`_cb = CodeCache::find_blob(pc)`；`get_cb()` 在 `_cb` 为空时顺手把 oop map 槽位一起找出来，这正是 `_cb` 与 `_oop_map` 声明为 `mutable` 的用途。

`frame::print_name()` 给出这些谓词的使用顺序，也就是线程栈 dump 里能出现的名字：`Native` → `Interpreted` → `Deoptimized` / `Compiled` → `Empty` → **`C`**。最后一项才是没有 CodeBlob 的纯 C 帧。

### Removed Subclass Family

| 旧类名 | JDK 25 现状 |
| :-- | :-- |
| `interpreterFrame` | 谓词 + 一族 `interpreter_frame_*()` 直接挂在 `frame` 上 |
| `compiledFrame` | `is_compiled_frame()` + `sender_for_compiled_frame()` |
| `entryFrame` | `is_entry_frame()`；仅 Zero 平台保留 `EntryFrame : public ZeroFrame` |
| `nativeFrame` | `is_native_frame()` 指 native 方法的 nmethod 帧，**不是 C 帧**；C 帧走 `os::get_sender_for_C_frame()` |
| `sentryFrame` | 由 `is_first_frame()` + `JavaCallWrapper::is_first_frame()`（判 `_anchor.last_Java_sp() == nullptr`）承担 |
| `runtimeFrame` | 谓词 + 主动跳过：`real_sender()` 与 `new_vframe()` 都会越过它 |
| `javaFrame` | `is_java_frame()`；`javaVFrame` 还在，但属 vframe 侧 |
| `optimizedFrame` | `_deopt_state` 三态 + `raw_pc()` / `patch_pc()` + `ScopeDesc` 展开 |
| `idtype` | 枚举整体删除；`id()` 实际返回 `real_fp()` |

别把 `sentry` 当线索：`templateInterpreter.hpp` 的 `EntryPoint(..., address sentry, ...)` 是**按返回类型分派的方法入口表**里 `stos` 那一项（reference-to-String），与 `sentryFrame` 无关。

### ContinuationHelper Frame Kinds

Loom 侧另有一套「帧种类家族」，但刻意不是运行时对象：`runtime/continuationHelper.hpp` 里的 `ContinuationHelper::Frame` 及其派生类全部 `: public AllStatic`，用 `static const bool interpreted / compiled / stub / native` 当编译期 trait，再以模板参数 `FKind` 喂给 freeze/thaw。派生关系是 `Frame` → `InterpretedFrame`（`ExtraT` 是 `InterpreterOopMap*`）与 `NonInterpretedFrame` → `NonInterpretedUnknownFrame` / `CompiledFrame` / `NativeFrame`（`stack_argsize()` 恒 0）/ `StubFrame`。分派只有一行：`continuationFreezeThaw.cpp` 按 `f.is_interpreted_frame()` 选 `sender<InterpretedFrame>` 还是 `sender<CompiledFrame>`。这仍是「谓词代替子类」的风格——分类信息来自 `frame`，派生类只提供**编译期**行为。

### No fp Tag Bits

常见说法「HotSpot 靠 fp 低位打标签识别帧类型」「fp 指向一张帧类型常量表」，在 JDK 25 的 `frame_x86.*` 与 `frame_aarch64.*` 里找不到依据。唯一对 fp 做的位运算是**对齐检查**：

```cpp
bool frame::is_interpreted_frame_valid(JavaThread* thread) const {
  assert(is_interpreted_frame(), "Not an interpreted frame");
  if (fp() == nullptr || (intptr_t(fp()) & (wordSize-1)) != 0) {
    return false;
  }
```

低比特打标签在 HotSpot 里只存在于**对象头**：`oops/markWord.hpp` 的 `lock:2`。`_fp` 真正的坑是**含义随帧类型而变**：

- **解释器帧**：`fp()` 就是本帧所有槽位的基址，`fp[0]`（`link_offset`）存的才是 sender 的 fp。
- **编译帧**：`_fp` 只是「调用时保存的那个寄存器值」。x86 注释说它“可能根本不是 FP，只有 sender 是解释器帧时才是”；aarch64 更直白：C2 把 `rfp` 当**可分配的 callee-saved 寄存器**。
- **需要 ABI 意义的帧指针时用 `real_fp()`**：优先 `unextended_sp() + _cb->frame_size()`，拿不到合法 frame_size 才退回 `fp()`。

两平台 `PreserveFramePointer` 默认都是 `false`，所以默认配置下**不要假定 `fp()` 是帧指针**。防御手段因此只剩「先造出 sender 再验证」的 `frame::safe_for_sender()`。

### Classification Drives GC Scanning

`frame::oops_do` 转发到 `oops_do_internal`：

```cpp
  if (is_interpreted_frame()) {
    oops_interpreted_do(f, map, use_interpreter_oop_map_cache);
  } else if (is_entry_frame()) {
    oops_entry_do(f, map);
  } else if (is_upcall_stub_frame()) {
    oops_upcall_do(f, map);
  } else if (CodeCache::contains(pc())) {
    oops_nmethod_do(f, cf, df, derived_mode, map);
  } else {
    ShouldNotReachHere();
  }
```

与旧版本的差异值得记一笔：闭包类型 `CodeBlobClosure` 已换成 `NMethodClosure`；新增 `is_upcall_stub_frame()` 一支（FFM）；`CrashGCForDumpingJavaThread` 从“故意写空指针”改成 `guarantee`。`oops_interpreted_do` 里最容易漏的一条是 **klass mirror 强制作为根**：帧里的 `Method*` 可能是唯一能到达其 klass 的路径，而 GC 不跟 `Method*`；此外停在 invoke 上时由本帧代扫尚未建帧的 callee 实参（靠 `map->include_argument_oops()`）。`frame::metadata_do` 只对解释器帧上报 `Method*`。

## Interpreter Frame Layout

### x86 Layout

`cpu/x86/frame_x86.hpp` 的原图（高地址在上、栈向低地址增长）：

```text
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

`fp[]` 下标由两平台各自的 enum 定义，正向槽两平台一致：`link_offset = 0`、`return_addr_offset = 1`、`sender_sp_offset = 2`、`interpreter_frame_oop_temp_offset = 2`、`interpreter_frame_result_handler_offset = 3`。负向元数据槽的差异如下：

| 槽 | x86 | aarch64 |
| :-- | --: | --: |
| `interpreter_frame_sender_sp` | -1 | -1 |
| `interpreter_frame_last_sp` | -2 | -2 |
| `interpreter_frame_method` | -3 | -3 |
| `interpreter_frame_mdp` | -5 | -4 |
| `interpreter_frame_extended_sp` | — | -5 |
| `interpreter_frame_mirror` | -4 | -6 |
| `interpreter_frame_cache` | -6 | -7 |
| `interpreter_frame_locals` | -7 | -8 |
| `interpreter_frame_bcp` | -8 | -9 |
| `interpreter_frame_initial_sp` | -9 | -10 |

aarch64 因多一个 `extended_sp` 槽而比 x86 宽一个字，其布局注释还标出了机器 sp 对齐用的 `padding`。两平台 `frame_alignment = 16`、`align_wiggle = 1`、`metadata_words = sender_sp_offset = 2`。

![x86 解释器帧布局与槽位偏移对照](./img/frame-interpreter-layout-sketch.svg)

<p style="text-align: center;">图 2. x86 解释器帧布局与槽位偏移对照：读法是左侧从高地址 caller locals 往下看，注意 fp+2 的 sender_sp（raw）、fp+1 的 return pc、fp+0 的 old fp，再看 fp-1 到 fp-9 的元数据槽、monitors 与最底部表达式栈，fp 指在 old fp 槽、sp 指在栈顶；右侧先对照 x86 / aarch64 每个负向槽的偏移，再看底部槽宽与指针计算口径（含 locals 已改为 fp 相对偏移的提醒）。</p>

### Slot Sizing And Pointer Arithmetic

- 一个 JVM 槽 = 一个机器字：`stackElementWords = 1`、`stackElementSize = stackElementWords * wordSize`（`interpreter/abstractInterpreter.hpp`）。
- 表达式栈方向：`interpreter_frame_expression_stack_direction()` 在 x86 / aarch64 都返回 `-1`；但 `expr_offset_in_bytes` 在 PPC / S390 上要额外 `+ wordSize`（“point to one word past TOS”），跨平台抄偏移最容易踩这一处。
- 三个指针：`interpreter_frame_expression_stack()` = `monitor_end - 1`，即表达式栈**底**；`interpreter_frame_tos_address()` 优先用 `last_sp`，为空才用 `sp()`（注释解释 adapter 可能改动 sp）；`interpreter_frame_locals()` = `&fp()[n]`。
- 表达式栈元素个数 `interpreter_frame_expression_stack_size()` = `(expression_stack - tos_address + 1) / stackElementWords`；bci 不存，存 bcp，靠 `Method::bci_from` 反算。

⚠️ **`locals` / `last_sp` / `monitor_block_top` 存的已不是绝对地址，而是相对 fp 的偏移**：读时 `&fp()[n]`，写时 `ptr_at_put(..., value - fp())`，源码注释直接写着 `// set relativized locals`。旧书「locals 指针」的写法在 JDK 25 上会读出天书。

## Sender Chain

### Three Sp Views

`cpu/x86/frame_x86.hpp` 把双 sp 的必要性说清了：

```cpp
  // The interpreter and adapters will extend the frame of the caller.
  // Since oopMaps are based on the sp of the caller before extension
  // we need to know that value. However in order to compute the address
  // of the return address we need the real "raw" sp. By convention we
  // use sp() to mean "raw" sp and unextended_sp() to mean the caller's
  // original sp.
```

因此 `frame_size()` 分两路：解释器帧 = `sender_sp - sp`，编译帧直接 `cb()->frame_size()`。`sender_sp()` 在 x86 上读 `fp[2]`，语义是**调用方的 raw sp**；调用方的 unextended sp 另占一槽 `interpreter_frame_sender_sp()` = `fp[-1]`。`safe_for_sender()` 给出最实用的区别说明：「`fp[2]` 是 sender 的 raw sp，可能不同于 sender 的 unextended sp，因为当前帧的局部变量区会把它撑开」。

### sender Dispatch

```cpp
inline frame frame::sender_raw(RegisterMap* map) const {
  map->set_include_argument_oops(false);

  if (map->in_cont()) { // already in an h-stack
    return map->stack_chunk()->sender(*this, map);
  }

  if (is_entry_frame())       return sender_for_entry_frame(map);
  if (is_upcall_stub_frame()) return sender_for_upcall_stub_frame(map);
  if (is_interpreted_frame()) return sender_for_interpreter_frame(map);

  assert(_cb == CodeCache::find_blob(pc()), "Must be the same");
  if (_cb != nullptr) return sender_for_compiled_frame(map);

  // Must be native-compiled frame, i.e. the marshaling code for native
  // methods that exists in the core system.
  return frame(sender_sp(), link(), sender_pc());
}
```

外层 `frame::sender()` 只多做一件事：`StackWatermarkSet::on_iteration(thread, result)`，把“走到哪一帧”广播给并发栈水位机制；紧随的断言 `result.is_older(this->id())` 特意放过堆上帧——**`id()` 对 heap frame 不可用**。

- `sender_for_interpreter_frame`：三个量分别来自 `sender_sp()`（raw）、`interpreter_frame_sender_sp()`（unextended）、`link()`（saved fp），`sender_pc` 取 `fp[1]`；若 `sender_pc` 是 return barrier 则转进 continuation。
- `sender_for_compiled_frame`：`sender_sp = unextended_sp() + _cb->frame_size()`，返回地址 `*(sender_sp - 1)`，saved fp `*(sender_sp - sender_sp_offset)`；再手工把 `rbp` 的位置写进 RegisterMap——prolog 存了 rbp 却没有对应的 oop map 条目。
- 两者都会调用 `map->set_include_argument_oops(...)`，这正是**整条链必须复用同一个 RegisterMap** 的原因。

![sender 链、entry 帧与 C 帧](./img/frame-sender-chain-sketch.svg)

<p style="text-align: center;">图 3. sender 链、entry 帧与 C 帧：读法是先看左上三组 sp 的分工（raw sp、unextended_sp、sender_sp / interpreter_frame_sender_sp），再看右上 sender_raw 的七级分派顺序；接着看左下 entry 帧如何从 JavaCallWrapper 的 anchor 重建调用方与反方向的 last_frame；右下看混合 C 帧的 next_frame、verify_return_pc 与 RegisterMap 三策略 / 三种遍历器。</p>

### Entry Frame and JavaFrameAnchor

entry 帧没有内存意义上的上一帧，它的 sender 来自 `JavaCallWrapper` 保存的 `JavaFrameAnchor`：

```cpp
frame frame::sender_for_entry_frame(RegisterMap* map) const {
  // Java frame called from C; skip all C frames and return top C
  // frame of that chunk as the sender
  JavaCallWrapper* jfa = entry_frame_call_wrapper()->anchor();
  assert(!entry_frame_is_first(), "next Java fp must be non zero");
  assert(jfa->last_Java_sp() > sp(), "must be above this frame on stack");
  jfa->make_walkable();
  map->clear();
  frame fr(jfa->last_Java_sp(), jfa->last_Java_fp(), jfa->last_Java_pc());
```

`entry_frame_call_wrapper_addr()` 读的槽位随 ABI 而变：ELF x86-64 是 `fp[-6]`、Win64 是 `fp[2]`，aarch64 是 `fp[-8]`，注释明说这些值由 call stub 布局决定。递归终点是 `JavaCallWrapper::is_first_frame()`：`_anchor.last_Java_sp() == nullptr`。

反方向的入口在锚点上：`JavaThread::last_frame()` = `make_walkable()` + `pd_last_frame()`，后者只是把 `_anchor` 三个字段拼成 `frame`。锚点约定「`_last_Java_sp != nullptr` 时其余字段必须有效」；Java→C→Java 的嵌套由此能一层层退回，调用约定见 [JavaCall](/docs/CS/Java/JDK/JVM/JavaCall.md)。

### java_sender and real_sender

`frame::java_sender()` 用带 `UpdateMap::skip` 的 `RegisterMap` 循环调用 `sender()`，直到遇到 `is_java_frame() || is_first_frame()`：它**跳过所有中间 C 帧**，且不需要寄存器故不更新 map。`real_sender()` 方向相反，只跳 runtime / ignored 帧；`is_first_java_frame()` 是同一循环的布尔版。vframe 侧的 `vframe::java_sender()` 会额外在虚拟线程入口与 `Continuation.enter` intrinsic 处停下。

### C Frames and RegisterMap

`frame::next_frame(fr, t)` 用于混合栈：`cb()->frame_size() > 0` 就走 `sender()`，否则走 `os::is_first_C_frame()` / `os::get_sender_for_C_frame()`。它的注释是本节最实用的警告：「x86 上编译代码可能把 EBP 当普通寄存器，看起来像不可走的 C 帧」。`frame::verify_return_pc()` 给出“一个返回地址是否可信”的判据：必须命中 `returns_to_call_stub` / `CodeCache::contains` / `Interpreter::contains` 三者之一。

遍历工具按 `RegisterMap` 的三个策略枚举组合：`UpdateMap`（是否维护 callee-saved 位置）、`ProcessFrames`（是否触发 stack watermark 屏障）、`WalkContinuation`（是否进入 h-stack）。`StackFrameStream` 按物理帧走、`StackChunkFrameStream` 走堆上 chunk、`vframeStream` 走源码级帧。线程侧入口一分为三：`last_frame()`、`carrier_last_frame()`、`vthread_last_frame()`。线程与栈的持有关系见 [Thread](/docs/CS/Java/JDK/JVM/Thread.md)，安全点期间的帧处理见 [Safepoint](/docs/CS/Java/JDK/JVM/Safepoint.md)。

## x86 and aarch64 Differences

| 维度 | x86-64 | aarch64 |
| :-- | :-- | :-- |
| sender_sp 计算 | 恒为 `unextended_sp() + frame_size()` | 先看 `_sp_is_trusted`，不可信时改用 fp 相对的 `sender_sp()` |
| `_sp_is_trusted` | 无此字段 | 每次 `setup()` 置 false，只有从锚点取帧才 `set_sp_is_trusted()` |
| 帧元数据槽 | 9 个负偏移槽 | 多 `interpreter_frame_extended_sp`，`initial_sp` 从 -9 变 -10 |
| 返回地址 | 裸地址 | 可能被 FEAT_PAuth 签名：读要 `pauth_strip_pointer`，写回要 `pauth_sign_return_address` |
| saved oop 结果寄存器 | `rax` | `r0` |
| entry 帧常量 | Win64 `28 / 2` 且 `arg_reg_save_area_bytes = 32`；ELF `13 / -6` | `29 / -8`，无 save area |
| frame pointer 语义 | `rbp`，注释假定解释器总会存 | 注释明示 C2 把 `rfp` 当可分配 callee-saved 寄存器 |
| 无帧数学入口收尾 | `pop(rax); mov(rsp, r13); jmp(rax)` | `mov(sp, r19_sender_sp)` + `ret`，返回地址在 `lr` |

## Heap Frames in Stack Chunks

Loom 把虚拟线程栈**冻结**进 Java 堆上的 `stackChunkOop`，于是 `frame` 有了第二种存在形式。`runtime/frame.hpp` 的注释就是设计说明（保留上游拼写 `adddresses`）：

```cpp
  // Do internal pointers in interpreter frames use absolute adddresses or relative (to fp)?
  // Frames in stack chunks are on the Java heap and use relative addressing; on the stack
  // they use absolute addressing
  bool        _on_heap;  // This frame represents a frame on the heap.
```

配套约束：`_sp` / `_fp` / `_unextended_sp` 全做成 union 以容纳 `int` 偏移；`sp()` / `fp()` / `unextended_sp()` 内有 `assert_absolute()`，偏移版有 `assert_offset()`；读槽位要选对 `at()` / `at_absolute()` / `at_relative()`（`at_relative` 把槽值当偏移再加 fp）；`id()` / `is_older()` 不能用于堆上帧。

走链时 `sender_raw()` 的第一个分支就把控制权交给 chunk（`map->in_cont()`）。实现是「还原 → 走一步 → 再相对化」（`oops/stackChunkOop.cpp`）：

```cpp
frame stackChunkOopDesc::sender(const frame& f, RegisterMap* map) {
  int index = f.frame_index(); // capture index before derelativize, which destroys it
  StackChunkFrameStream<ChunkFrames::Mixed> fs(this, derelativize(f));
  fs.next(map);
  if (!fs.is_done()) {
    frame sender = fs.to_frame();
    relativize_frame(sender);
    sender.set_frame_index(index+1);
    return sender;
  }
  if (parent() != nullptr) { ... return parent()->top_frame(map); }
  return Continuation::continuation_parent_frame(map);
}
```

`_frame_index` 因此成了堆上帧的身份证。`ChunkFrames` 只有 `CompiledOnly` / `Mixed` 两值。oop map 的位置换算也有堆上分支：`reg_map->in_cont()` 时改用 `relativize_usp_offset`。栈另一侧的出入口是 `Continuation::top_frame()` 与 `continuation_bottom_sender()`。chunk 布局、freeze/thaw 与 GC transform 的完整机制见 [Stack](/docs/CS/Java/JDK/JVM/Stack.md) 与 [StackChunk](/docs/CS/Java/JDK/JVM/StackChunk.md)。

## vframe Family

`runtime/vframe.hpp` 的注释给出了源码级视图的职责：

```cpp
// vframes are virtual stack frames representing source level activations.
// A single frame may hold several source level activations in the case of
// optimized code. The debugging stored with the optimized code enables
// us to unfold a frame as a stack of vframes.
// A cVFrame represents an activation of a non-java method.

// The vframe inheritance hierarchy:
// - vframe
//   - javaVFrame
//     - interpretedVFrame
//     - compiledVFrame     ; (used for both compiled Java methods and native stubs)
//   - externalVFrame
//     - entryVFrame        ; special frame created when calling Java from C
```

读这段注释要订正三点：① `compiledVFrame` 定义在 `runtime/vframe_hp.hpp`（实现 `runtime/vframe_hp.cpp`，文件名 HP 是历史残留）；② 头文件末尾遗留的 `// - BasicLock` 只是过期注释，`BasicLock` 既不是 vframe 子类也不继承 vframe；③ `cVFrame` 这个名字只活在注释里，代码对应 `externalVFrame` / `entryVFrame`。

`vframe` 是 `ResourceObj`，四个字段就是一份完整回溯上下文：内嵌的物理帧 `frame _fr`（值语义在此体现）、`RegisterMap _reg_map`、`JavaThread* _thread`、`stackChunkHandle _chunk`（堆上帧）。工厂 `vframe::new_vframe()` 的分派是：解释器帧 → `interpretedVFrame`；nmethod → `compiledVFrame`；**runtime 帧就地跳过**；entry → `entryVFrame`；其余 → `externalVFrame`。

| frame 侧 | vframe 侧 | 差异 |
| :-- | :-- | :-- |
| `is_interpreted_frame()` 非虚、看 pc | `interpretedVFrame::is_interpreted_frame()` 覆写返回 true | 一个判物理地址，一个判源码级激活 |
| `sender(RegisterMap*)` 需要外部 map | `sender()` 无参，内部复用 `_reg_map` | vframe 自带 map 副本 |
| 一个物理帧 | 同一物理帧内可展开成多个 vframe | 见下节 |

`javaVFrame` 抽象出「有 method / bci / locals / expressions / monitors 的激活」；`MonitorInfo` 额外记 `eliminated` 与 `owner_is_scalar_replaced`——被标量替换的对象只能退化成 klass 来报告。

### One Frame Unfolds Into Many vframes

关键机制是 `compiledVFrame::sender()`：只要当前 `ScopeDesc` 不是顶层，就**留在同一个物理帧**里，换一层 scope、`vframe_id` 加一（`runtime/vframe_hp.cpp`）：

```cpp
vframe* compiledVFrame::sender() const {
  const frame f = fr();
  if (scope() == nullptr) {
    // native nmethods have no scope the method/bci is implied
    nmethod* nm = code();
    assert(nm->is_native_method(), "must be native");
    return vframe::sender();
  } else {
    return scope()->is_top()
      ? vframe::sender()
      : new compiledVFrame(&f, register_map(), thread(), scope()->sender(), vframe_id() + 1);
  }
}
```

`compiledVFrame::is_top()` 就是「本 vframe 是否还在同一个物理帧里」的定义；两个私有字段是 `ScopeDesc* _scope` 与 `int _vframe_id`。展开成几个由 debug info 决定，不是运行时猜测：`num_java_frames(nmethod*, pc)` 就是沿 `nm->scope_desc_at(pc)` 的 `sender()` 链计数，解释器帧则恒为 1。

`vframeStreamCommon` / `vframeStream`（`runtime/vframe.hpp`）是「按源码帧遍历」的上层封装，缓存 `_decode_offset` / `_sender_decode_offset` / `_vframe_id` 三件套并保留 `interpreted_mode` / `compiled_mode` / `at_end_mode`——比逐个 new vframe 更省，至今仍是安全栈遍历的实现。

![堆上帧与 vframe 家族](./img/frame-heap-vframe-sketch.svg)

<p style="text-align: center;">图 4. 堆上帧与 vframe 家族：读法是先看左上 `_on_heap` 的偏移寻址与断言，再沿左下四步看 `stackChunkOopDesc::sender` 的「记下标 → derelativize → next → relativize」；右上从 `vframe` 根节点看 javaVFrame / interpretedVFrame / compiledVFrame / externalVFrame / entryVFrame 的分支；右下看一次内联展开：一个 nmethod 物理帧如何对应 C、B、A 三个 compiledVFrame，直到顶层才调用 `vframe::sender()` 换物理帧。</p>

## vframeArray

`vframeArray` **不是** vframe 子类，而是反优化期间把一串 `compiledVFrame` 暂存到栈外的数组。`runtime/vframeArray.hpp` 的原文注释说得很清楚：

```cpp
// A vframeArray is an array used for momentarily storing off stack Java method activations
// during deoptimization. Essentially it is an array of vframes where each vframe
// data is stored off stack. This structure will never exist across a safepoint so
// there is no need to gc any oops that are stored in the structure.
```

- 它是 `CHeapObj<mtCompiler>` 而非 ResourceObj：反优化后线程自己会改栈，它必须活得比 resource 区域久（`runtime/deoptimization.cpp` 的注释解释了这一点）。
- 布局是「固定头 + `_frames` 个 `vframeArrayElement`」：固定头含 `_owner_thread`、`_original` / `_caller` / `_sender` 三个 `frame`、`UnrollBlock*`、`_callee_registers[RegisterMap::reg_count]`。
- 每个元素是一份“将来的解释器帧”：`frame _frame`、`_bci`、`_reexecute`、`_method`、`MonitorChunk*`、locals 与 expressions 两个 `StackValueCollection*`；`on_stack_size()` 算它将来占多少字，`unpack_on_stack()` 负责写回。
- 生产者：`Deoptimization::fetch_unroll_info_helper()` → `create_vframeArray()` → `current->set_vframe_array_head(array)`；Debug 下还有 `array->structural_compare(thread, chunk)` 兜底。
- 消费者：`vframeArray::unpack_to_stack()`（`runtime/vframeArray.cpp`）。

| 维度 | vframe | vframeArray |
| :-- | :-- | :-- |
| 存在时机 | 遍历栈时按需构造 | 仅反优化窗口内 |
| 分配位置 | 线程 resource area | C 堆 `mtCompiler` |
| 是否需 GC 扫描 | 是（持 frame 与 RegisterMap） | 否，注释明说 never exist across a safepoint |
| 语义 | 源码级激活的视图 | 待回放的解释器帧蓝图 |

反优化全流程见 [Deoptimization](/docs/CS/Java/JDK/JVM/Deoptimization.md)。

![vframeArray 反优化窗口](./img/frame-vframearray-sketch.svg)

<p style="text-align: center;">图 5. vframeArray 反优化窗口：读法是先沿上方四步看 Deoptimization → create_vframeArray → set_vframe_array_head → unpack_to_stack 的生产消费链；左下看固定头与 vframeArrayElement 各存什么；右下对照 vframe 与 vframeArray 在存在时机、分配位置、GC 扫描与语义四个维度的分工。</p>

## Compact Object Headers and Frame Slots

结论：**紧凑对象头（JEP 519）不改变栈槽宽度**。逐条给证据：

- 一个 JVM 槽恒为一个机器字（`interpreter/abstractInterpreter.hpp`），槽里放的是 **oop handle**：`oop_addr_in_slot()` 直接把槽地址当 `oop*`，没有 compressed 形式。
- 旧书用来算“表达式栈占多少字”的 `frame::wordsize_ex()` 在 JDK 25 **已不存在**；今天的等价物是 `interpreter_frame_expression_stack_size()`（`runtime/frame.cpp`）与 `compiled_frame_stack_argsize()`（`cpu/x86/frame_x86.inline.hpp`）。
- 第二种“slot”是编译器接口的 `VMReg` 半字槽：`VMRegImpl::stack_slot_size = 4`、`slots_per_word = wordSize / 4`（`code/vmreg.cpp`，注释“VMRegs are 4 bytes wide on all platforms”）。混用两个概念就会得出“槽是 4 字节”的错误结论。
- `heapOopSize` 只描述**对象内部字段与数组元素**的引用宽度（压缩 oops 时为 4，`utilities/globalDefinitions.cpp`），不参与帧布局。
- `runtime/frame.{hpp,cpp,inline.hpp}` 与 `cpu/x86/frame_x86.*`、`cpu/aarch64/frame_aarch64.*` 对 `UseCompactObjectHeaders` / `header_size` 的引用数是 **0**。

JDK 25 中 `UseCompactObjectHeaders` 默认 **false**（`runtime/globals.hpp`，需显式开启；JEP 519 只是把它转为产品特性）。它不影响解释器帧里锁槽的布局，锁槽仍是 `BasicObjectLock { BasicLock _lock; oop _obj; }`（`runtime/basicLock.hpp`），`frame::interpreter_frame_monitor_size()` 就是它的字长数。

JDK 25 的 `BasicLock` 不是单一 `_monitor` 字段，而是按 `LockingMode` 复用的 `_metadata`（`runtime/basicLock.hpp`）：

```cpp
class BasicLock {
 private:
  // * For LM_MONITOR
  // Unused.
  // * For LM_LEGACY
  // This is either the actual displaced header from a locked object, or
  // a sentinel zero value indicating a recursive stack-lock.
  // * For LM_LIGHTWEIGHT
  // Used as a cache of the ObjectMonitor* used when locking. Must either
  // be nullptr or the ObjectMonitor* used when locking.
  volatile uintptr_t _metadata;
```

- 默认 `LockingMode = LM_LIGHTWEIGHT`（`runtime/globals.hpp`），`_metadata` 当 `ObjectMonitor*` cache 用；
- 显式 `-XX:LockingMode=2`（`LM_LEGACY`）时，`displaced_header()` / `set_displaced_header()` 仍映射到 `_metadata`；
- `LM_MONITOR` 下该字段未使用。

JDK 27 的紧凑对象头默认开启（JEP 534）后，`BasicLock` 才简化成单一的 `ObjectMonitor* volatile _monitor`，并要求 `UseObjectMonitorTable`；那是基线之后的变化，不能套到 JDK 25 的帧布局上。锁机制本身见 [synchronized](/docs/CS/Java/JDK/Concurrency/synchronized.md)。

## Method Entries That Build No Frame

先纠正两个词。**“mono 方法”在 JDK 25 的 HotSpot 里不存在**：全树 grep `mono`（排除 monotonic / monomorphic 之类局部变量）没有任何帧相关含义；旧资料里的 mono / C++ 解释器只剩 Zero 移植那一份（`interpreter/zero/bytecodeInterpreter.cpp`，仅 Zero 平台使用）。其次，模板解释器里 `empty` / `getter` / `setter` 这三类 `MethodKind` **不会省掉帧**：`generate_method_entry` 对它们是 `break`，最终复用 `zerolocals` 的正常入口。

真正不建帧的三类：

1. **数学 intrinsic 入口** `generate_math_entry`：直接在调用方的表达式栈上取参数，x86-64 的收尾三行是 `pop(rax); mov(rsp, r13); jmp(rax)`；aarch64 把返回地址留在 `lr`，用 `mov(sp, r19_sender_sp)` 恢复调用方 sp。两份实现同一处注释解释了为什么可以省掉安全点检查：「These don't need a safepoint check because they aren't virtually callable」。另外 `UseFMA` 关闭时 `fmaD` / `fmaF` 会 `return nullptr` 退回普通入口。
2. **abstract 方法入口** `generate_abstract_entry()`：只做 `empty_expression_stack()` + `restore_bcp()` + `restore_locals()` + `call_VM` 抛 `AbstractMethodError`，**不调用 `generate_fixed_frame()`**——后者才是布置解释器帧那一步。
3. **Zero 平台的快速入口**：`empty` / `getter` / `setter` 由 `UseFastEmptyMethods` / `UseFastAccessorMethods`（仅 Zero 有的 flag，默认 true）走快速入口直接返回。JVMTI 一需要方法进出事件，VM 就把两个 flag 关掉——**无帧就没有局部变量，也就无法回调**。

共同点：不产生可回溯的 Java 帧，所以不出现在栈轨迹里，也没有 oop 需要被扫；代价是不能 safepoint、不能读局部变量、不能被反优化。

## Cross-Layer Notes

- **与 Stack 的分工**：Stack 解释“栈内存如何分配、守卫、bang、冻结成 chunk”；本页解释“给定一段栈内存，如何用 `frame` 读出帧边界与内容”。
- **与 GC / 反优化**：GC 靠帧谓词分流到 `oops_interpreted_do` / `oops_nmethod_do` / `oops_entry_do`；反优化靠 `vframeArray` 把内联展开后的多个源码激活写回解释器帧。
- **与 FFM 的接口**：`is_upcall_stub_frame()` 与 `sender_for_upcall_stub_frame()` 是 JDK 25 新增的帧种类支路，对应 `MethodHandle` upcall stub。

## Links

- [Stack](/docs/CS/Java/JDK/JVM/Stack.md)
- [JavaCall](/docs/CS/Java/JDK/JVM/JavaCall.md)
- [Deoptimization](/docs/CS/Java/JDK/JVM/Deoptimization.md)
- [VirtualThread](/docs/CS/Java/JDK/Concurrency/VirtualThread.md)
- [Safepoint](/docs/CS/Java/JDK/JVM/Safepoint.md)
- [Method](/docs/CS/Java/JDK/JVM/Method.md)

## References

- [OpenJDK `jdk-25.0.5-ga`: `runtime/frame.hpp`](https://github.com/openjdk/jdk/blob/jdk-25.0.5-ga/src/hotspot/share/runtime/frame.hpp)
- [OpenJDK `jdk-25.0.5-ga`: `runtime/frame.cpp`](https://github.com/openjdk/jdk/blob/jdk-25.0.5-ga/src/hotspot/share/runtime/frame.cpp)
- [OpenJDK `jdk-25.0.5-ga`: `cpu/x86/frame_x86.hpp`](https://github.com/openjdk/jdk/blob/jdk-25.0.5-ga/src/hotspot/cpu/x86/frame_x86.hpp)
- [OpenJDK `jdk-25.0.5-ga`: `cpu/aarch64/frame_aarch64.hpp`](https://github.com/openjdk/jdk/blob/jdk-25.0.5-ga/src/hotspot/cpu/aarch64/frame_aarch64.hpp)
- [OpenJDK `jdk-25.0.5-ga`: `runtime/vframe.hpp`](https://github.com/openjdk/jdk/blob/jdk-25.0.5-ga/src/hotspot/share/runtime/vframe.hpp)
- [OpenJDK `jdk-25.0.5-ga`: `runtime/vframe_hp.cpp`](https://github.com/openjdk/jdk/blob/jdk-25.0.5-ga/src/hotspot/share/runtime/vframe_hp.cpp)
- [OpenJDK `jdk-25.0.5-ga`: `runtime/vframeArray.hpp`](https://github.com/openjdk/jdk/blob/jdk-25.0.5-ga/src/hotspot/share/runtime/vframeArray.hpp)
- [OpenJDK `jdk-25.0.5-ga`: `oops/stackChunkOop.cpp`](https://github.com/openjdk/jdk/blob/jdk-25.0.5-ga/src/hotspot/share/oops/stackChunkOop.cpp)
- [OpenJDK `jdk-25.0.5-ga`: `runtime/basicLock.hpp`](https://github.com/openjdk/jdk/blob/jdk-25.0.5-ga/src/hotspot/share/runtime/basicLock.hpp)
- [The Java Virtual Machine Specification, Java SE 25: Frames](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-2.html#jvms-2.6)
- [JEP 519: Compact Object Headers (Experimental)](https://openjdk.org/jeps/519)
- [JEP 444: Virtual Threads](https://openjdk.org/jeps/444)