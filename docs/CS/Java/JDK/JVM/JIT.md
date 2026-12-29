## Introduction

HotSpot 不会在启动时把全部字节码一次性编译成机器码，也不会永远解释执行。它采用 **解释器 + 两个 JIT 编译器 + 分层编译**：方法先由解释器执行，热度上来后用 C1 快速编译，profile 足够后再交给 C2 做深度优化。这样在启动速度与峰值性能之间取得平衡。

理解这条链路要抓住三个问题：

- **什么时候编译**：计数器事件如何触发 `CompilationPolicy`，阈值如何被编译队列负载缩放
- **编译成什么**：C1 与 C2 各自产出什么级别的代码，`nmethod` 如何安装回 `Method`
- **什么时候失效**：乐观假设被打破后如何反优化（deoptimization），旧代码如何回收

图 1 给出五个执行级别与主要迁移路径；后文按「策略 → 请求 → 编译 → 安装 → 失效」展开。

![jit-tiered-flow](./img/jit-tiered-flow-sketch.svg)

图 1. 分层编译级别与迁移路径：读法是从 L0 沿热度阈值向右上走，被队列反馈或反优化打断时走旁路。

## Version Baseline

本节源码口径为 **JDK 25 LTS**（`jdk-25.0.5-ga`）：

- 分层编译在 64 位服务端配置下默认开启；`-XX:-TieredCompilation` 关闭后退回单层 C1 或 C2
- 编译级别枚举 `CompLevel` 仍为 0–4；`TieredStopAtLevel` 可用于限制最高级别（常用于测试或强制纯 C1）
- **JDK 25 的 `CompilationPolicy` 已把原 `SimpleThresholdPolicy` / `TieredThresholdPolicy` 的逻辑合并进同一个类**，源码中不再有独立的 `tieredThresholdPolicy.cpp`；注释与阈值语义仍沿用分层策略
- 第 2 级（limited profile）的阈值只保留用于参数兼容，不参与实际迁移
- JDK 25 还新增了训练数据驱动的编译迁移路径（`MethodTrainingData` / `trained_transition`），属于可选增强，不改变常规分层策略
- Graal 经 JVMCI 接入后占据 L4（`CompLevel_full_optimization`）的位置，详见 [Graal](/docs/CS/Java/JDK/JVM/Graal.md)

## Five Execution Levels

`compilerDefinitions.hpp` 中的 `CompLevel` 定义了五个级别：

```cpp
enum CompLevel : s1 {
  CompLevel_any               = -1,        // Used for querying the state
  CompLevel_all               = -1,        // Used for changing the state
  CompLevel_none              = 0,         // Interpreter
  CompLevel_simple            = 1,         // C1
  CompLevel_limited_profile   = 2,         // C1, invocation & backedge counters
  CompLevel_full_profile      = 3,         // C1, invocation & backedge counters + mdo
  CompLevel_full_optimization = 4,         // C2 or JVMCI
  CompLevel_count             = 5
};
```

各层职责：

| 级别 | 实现 | 是否写 MDO | 典型用途 |
| --- | --- | --- | --- |
| L0 | 模板解释器 | 可在解释器里 profiling | 启动与冷方法 |
| L1 | C1 simple | 否 | 极小/平凡方法，无需 profile |
| L2 | C1 limited profile | 仅 invocation/backedge 计数 | C2 队列拥堵时让方法先跑快一点 |
| L3 | C1 full profile | 是（类型、分支、调用等） | 为 C2 收集投机依据 |
| L4 | C2 或 JVMCI 编译器 | 使用 MDO | 长期热点，深度优化 |

常规路径是 **0 → 3 → 4**：解释器先收集 profile 再决定是否值得进 C2。两条旁路值得注意：

- **3 → 1**：方法太小或根本没什么可 profiling 的，C1 直接产出无 profile 的 simple 代码，到此为止
- **0 → 2 → 3**：C2 队列拥堵时先给方法一份 L2 代码（比 L3 快约 30%），等队列缓解后再转 L3

## Compilation Policy

`CompilationPolicy` 是「是否编译、编译到哪一级」的决策层。初始化时它确定编译线程数量与 C1/C2 配比：

```cpp
void CompilationPolicy::initialize() {
  if (!CompilerConfig::is_interpreter_only()) {
    int count = CICompilerCount;
    bool c1_only = CompilerConfig::is_c1_only();
    bool c2_only = CompilerConfig::is_c2_or_jvmci_compiler_only();

#ifdef _LP64
    // Turn on ergonomic compiler count selection
    if (FLAG_IS_DEFAULT(CICompilerCountPerCPU) && FLAG_IS_DEFAULT(CICompilerCount)) {
      FLAG_SET_DEFAULT(CICompilerCountPerCPU, true);
    }
    if (CICompilerCountPerCPU) {
      // Simple log n seems to grow too slowly for tiered, try something faster: log n * log log n
      int log_cpu = log2i(os::active_processor_count());
      int loglog_cpu = log2i(MAX2(log_cpu, 1));
      count = MAX2(log_cpu * loglog_cpu * 3 / 2, 2);
      // Make sure there is enough space in the code cache to hold all the compiler buffers
      size_t c1_size = 0;
#ifdef COMPILER1
      c1_size = Compiler::code_buffer_size();
#endif
      size_t c2_size = 0;
#ifdef COMPILER2
      c2_size = C2Compiler::initial_code_buffer_size();
#endif
      size_t buffer_size = c1_only ? c1_size : (c1_size/3 + 2*c2_size/3);
      int max_count = (ReservedCodeCacheSize - (CodeCacheMinimumUseSpace DEBUG_ONLY(* 3))) / (int)buffer_size;
      if (count > max_count) {
        // Lower the compiler count such that all buffers fit into the code cache
        count = MAX2(max_count, c1_only ? 1 : 2);
      }
      FLAG_SET_ERGO(CICompilerCount, count);
    }
#endif

    if (c1_only) {
      // No C2 compiler thread required
      set_c1_count(count);
    } else if (c2_only) {
      set_c2_count(count);
    } else {
        set_c1_count(MAX2(count / 3, 1));
        set_c2_count(MAX2(count - c1_count(), 1));
    }
    assert(count == c1_count() + c2_count(), "inconsistent compiler thread count");
    set_increase_threshold_at_ratio();
  } else {
    // Interpreter mode creates no compilers
    FLAG_SET_ERGO(CICompilerCount, 0);
  }
  set_start_time(nanos_to_millis(os::javaTimeNanos()));
}
```

几个易错点：

- `CICompilerCountPerCPU=true` 时线程数按 `log n · log log n · 3/2` 计算，4 核得 3 个线程
- 混合模式下按 **C1:C2 ≈ 1:2** 分配（各至少 1 个）：上述 4 核就是 1 个 C1、2 个 C2
- 线程数还受代码缓存容量约束，避免每个线程的编译缓冲区放不下
- 可以用 `-XX:CICompilerCount=N` 固定总数，或用 `-XX:-CICompilerCountPerCPU` 关闭按核数自适应

### Threshold Predicate

是否需要迁移到下一级，由调用次数 `i`、回边次数 `b` 与缩放系数 `s` 共同决定（`compilationPolicy.hpp` 注释）：

```text
进入 L3 / L4 的条件：
  i > TierXInvocationThreshold * s
  或
  i > TierXMinInvocationThreshold * s && i + b > TierXCompileThreshold * s

OSR 编译的条件：
  b > TierXBackEdgeThreshold * s
```

其中 `s` 随编译队列长度增长：

```text
s = queue_size_X / (TierXLoadFeedback * compiler_count_X) + 1
```

也就是说队列越堵、阈值越高，避免在编译能力不足时继续把方法推入队列。JDK 25 默认值：

| 参数 | Tier3 | Tier4 |
| --- | --- | --- |
| InvocationThreshold | 200 | 5000 |
| MinInvocationThreshold | 100 | 600 |
| CompileThreshold | 2000 | 15000 |
| BackEdgeThreshold（OSR） | 60000 | 40000 |

注意 0→3 的 `i/b` 来自 `Method` 自身的计数器，而 3→4 的计数来自 MDO 中记录的 profile 调用次数。`CompileThresholdScaling` 可以整体缩放阈值，`-Xcomp` 则把阈值压到 0 以强制编译。

### Queue Feedback and Tier3Delay

C2 队列拥堵时，`CompilationPolicy` 会把 0→3 改成 0→2，避免方法长时间停在较慢的 L3 上等 C2：

- `Tier3DelayOn`（默认 5）：每个 C2 编译线程平均排队超过 5 个方法时，新方法先走 0→2
- `Tier3DelayOff`（默认 2）：队列回落到 2 以下再恢复 0→3
- 两者构成滞回（hysteresis），防止在边界来回抖动
- `Tier0ProfilingStartPercentage`（默认 200）：L3 版本还没产出、但阈值已超过一定百分比时，允许解释器提前开始 profiling；甚至可能直接 0→4

### OSR

普通编译从方法入口进入，但一个已经跑了很久的大循环不可能等方法返回再换代码。**On-Stack Replacement（OSR）** 在回边达到 `TierXBackEdgeThreshold` 时触发编译，产出带 `entry_bci` 的 nmethod，通过 OSR 入口直接替换当前栈帧中的执行位置。

`CompilationPolicy` 的 `call_event` 处理普通调用迁移，`loop_event` 处理回边触发的 OSR；OSR 编译结果安装到 `method_holder()->add_osr_nmethod(nm)`，而不是替换方法的主入口。

## Compile Request

方法入口与回边每执行若干次会触发一次 runtime 通知（`Tier?InvokeNotifyFreqLog` / `Tier?BackedgeNotifyFreqLog` 控制通知频率）。计数器溢出处理进入 `CompilationPolicy::event`，决定 `comp_level` 与 `osr_bci` 后调用 `CompileBroker::compile_method`。

`CompileBroker` 为 C1 和 C2 各维护一个独立的 `CompileQueue`，任务按 **event rate（单位时间内计数增量）** 从高到低排队：

- 热点更急的方法先编译
- 如果方法入队后很快又冷了（rate 长时间为 0，超过 `TieredCompileTaskTimeout`），任务会被判为 stale 并丢弃
- 同一个方法重复请求编译时，队列会合并或提升已有任务，避免重复编译

编译线程数量与队列结构在 `CompilationPolicy::initialize` 和 `CompileBroker::compilation_init_phase1` 之后确定；每个 C1/C2 编译线程绑定到对应队列，任务执行 `invoke_compiler_on_method`。

图 2 展示从计数事件到 nmethod 安装的完整路径。

![jit-compile-pipeline](./img/jit-compile-pipeline-sketch.svg)

图 2. 一次 JIT 编译的旅程：读法是从左上热度事件出发，沿 CompileBroker 投递到对应队列，最终由 `ciEnv::register_method` 安装。

## Code Cache

编译产物放在 **CodeCache**（不在 Java 堆里）。JDK 9 起支持分段代码缓存：

| 段 | 存放内容 | 说明 |
| --- | --- | --- |
| non-method | VM 内部 stub、adapter、deopt blob 等 | 生命周期长，不走普通方法回收 |
| profiled | C1 的 L2/L3 代码 | 可能被后续 C2 版本替换，生命周期较短 |
| non-profiled | C1 L1 与 C2 L4 代码 | 长期热点代码 |

分段在 x86-64 默认配置下的行为（`compilerDefinitions.cpp` 与 `codeCache.cpp`）：

- `ReservedCodeCacheSize` 平台默认 48MB；开启分层编译且未显式指定时，ergonomic 放大为 `MIN2(上限, 48MB * 5)`，即约 240MB
- 当 `ReservedCodeCacheSize >= 240MB` 且页面数足够时，默认开启 `SegmentedCodeCache`
- non-method 段除默认 5MB 外还要加上各编译线程的 `CodeBuffer` 缓冲；剩余空间在 profiled 与 non-profiled 两段之间近似均分（按代码缓存初始化逻辑计算）
- 显式把 `ReservedCodeCacheSize` 调到 240MB 以下时，分段不会自动开启，只剩一个统一代码堆

代码缓存满时新编译会失败（`ciEnv::register_method` 中 `nm == nullptr` 记录 "code cache is full"），已有代码仍可继续运行；可通过 `-XX:+PrintCodeCache`、`jcmd <pid> Compiler.codecache` 观察各段使用情况。

## Install an nmethod

编译完成后进入 `ciEnv::register_method`。它先检查依赖、JVMTI 状态等是否仍然有效，再创建 `nmethod`：

```cpp
    nm =  nmethod::new_nmethod(method,
                               compile_id(),
                               entry_bci,
                               offsets,
                               orig_pc_offset,
                               debug_info(), dependencies(), code_buffer,
                               frame_words, oop_map_set,
                               handler_table, inc_table,
                               compiler, CompLevel(task()->comp_level()));

    // Free codeBlobs
    code_buffer->free_blob();
```

之后按是否为 OSR 分派：

```cpp
      if (entry_bci == InvocationEntryBci) {
        if (TieredCompilation) {
          // If there is an old version we're done with it
          nmethod* old = method->code();
          if (TraceMethodReplacement && old != nullptr) {
            ResourceMark rm;
            char *method_name = method->name_and_sig_as_C_string();
            tty->print_cr("Replacing method %s", method_name);
          }
          if (old != nullptr) {
            old->make_not_used();
          }
        }
        ...
        // Allow the code to be executed
        MutexLocker ml(NMethodState_lock, Mutex::_no_safepoint_check_flag);
        if (nm->make_in_use()) {
          method->set_code(method, nm);
        }
      } else {
        ...
        MutexLocker ml(NMethodState_lock, Mutex::_no_safepoint_check_flag);
        if (nm->make_in_use()) {
          method->method_holder()->add_osr_nmethod(nm);
        }
      }
```

`Method::set_code` 的写入顺序经过刻意设计，保证解释器不会在入口未就绪时跳进半成品：

```cpp
void Method::set_code(const methodHandle& mh, nmethod *code) {
  assert_lock_strong(NMethodState_lock);
  assert( code, "use clear_code to remove code" );
  assert( mh->check_code(), "" );

  guarantee(mh->adapter() != nullptr, "Adapter blob must already exist!");

  // These writes must happen in this order, because the interpreter will
  // directly jump to from_interpreted_entry which jumps to an i2c adapter
  // which jumps to _from_compiled_entry.
  mh->_code = code;             // Assign before allowing compiled code to exec

  int comp_level = code->comp_level();
  if (comp_level > mh->highest_comp_level()) {
    mh->set_highest_comp_level(comp_level);
  }

  OrderAccess::storestore();
  mh->_from_compiled_entry = code->verified_entry_point();
  OrderAccess::storestore();
  ...
}
```

顺序的含义：先挂上 `_code`，再用 storestore 保证可见性后写 `_from_compiled_entry`，最后解释器入口 `_from_interpreted_entry` 指向 i2c adapter。解释器跳来时经 adapter 转到 `_from_compiled_entry`，自然读到新代码。

如果已有旧版本且开启了分层编译，旧 nmethod 会被 `make_not_used()`，随后在安全点或 GC 清理时回收；这也是 `-XX:+PrintCompilation` 里 `made not entrant` / `made zombie` 的来源。

## Adapters and Entry Points

解释器与编译代码的参数约定不同：

- 解释器用**操作数栈**传递参数
- 编译代码按平台调用约定把参数放进**寄存器与栈槽**

因此需要两段跳床（trampoline）代码做转换：

| Adapter | 方向 | 作用 |
| --- | --- | --- |
| i2c | 解释器 → 编译代码 | 把栈参数搬到寄存器/栈槽后跳入编译入口 |
| c2i | 编译代码 → 解释器 | 把编译调用约定转成解释器栈布局；即使目标已有编译版本，第一次进入 c2i 也会先按解释执行，由调用点回填后再走编译入口 |

两者都由 `SharedRuntime::generate_i2c2i_adapters` 生成，存放在 non-method 代码段。与调用分派的关系见 [ExecutionEngine](/docs/CS/Java/JDK/JVM/ExecutionEngine.md)。

## Deoptimization

C2 的许多优化依赖投机假设，例如「这个调用点只见过 `A` 类型」「这个分支只会走左边」。编译代码在运行时用 guard 检查假设；一旦失败触发 **uncommon trap**：

1. 从当前 nmethod 的 PC 找到对应的 `ScopeDesc` 与调试信息
2. 通过 `DeoptimizationBlob` 重建解释器栈帧，把标量替换的对象重新物化到堆上
3. 把入口改回解释器（c2i），方法重新计数、重新收集 profile

反优化不是「退回解释器就完事」：重新计数期间方法可能再次被 C1/C2 编译，但会基于更新后的 profile 做出不同假设。完整的栈帧重建见 [Deoptimization](/docs/CS/Java/JDK/JVM/Deoptimization.md)。

## Compilation Logs and Tools

`-XX:+PrintCompilation` 输出每次编译与失效事件，字段含义：

```text
时间戳  编译ID  属性  级别  方法名  字节码大小  附加状态
```

常用属性：

| 标记 | 含义 |
| --- | --- |
| `%` | 这次是 OSR 编译 |
| `s` | 方法是 synchronized |
| `!` | 方法含异常处理器 |
| `b` | 编译以阻塞方式完成（调用方等待结果） |
| `n` | 把 wrapper 替换为 native 方法 |

状态变化：

- `made not entrant`：旧版本被替换，或依赖假设失效后不再允许新调用进入
- `made zombie`：已无栈帧使用，等待 GC 从代码缓存回收

相关参数与工具：

```shell
# 查看编译事件与队列
java -XX:+PrintCompilation -XX:+PrintTieredEvents ...

# 限制最高编译级别（例如只到 C1）
java -XX:TieredStopAtLevel=3 ...

# 关闭分层编译
java -XX:-TieredCompilation ...

# 查看代码缓存
jcmd <pid> Compiler.codecache
jcmd <pid> Compiler.directives_print
```

离线分析工具：`-XX:+PrintIdealGraphFile` + IdealGraphVisualizer 看 C2 Ideal 图，`-XX:+PrintCFGToFile` + C1 Visualizer 看 C1 HIR/LIR，JITWatch 综合查看 bytecode 与编译日志。

## Optimization Overview

C1 与 C2 的优势来源不同：C1 编译快、代码质量尚可；C2 基于 MDO 做激进优化。C2 的主要优化方向（细节见 [c2](/docs/CS/Java/JDK/JVM/c2.md)）：

- **方法内联**：把热点小方法并入调用者，消除调用开销并打开后续优化
- **逃逸分析**：`ConnectionGraph::do_analysis` 判断对象是否逃逸；不逃逸对象的分配可被消除，字段可用标量替换（scalar replacement），锁可被消除。HotSpot 不做「栈上分配对象」，实际落地是标量替换
- **循环优化**：循环展开、剥离、范围检查消除（Range Check Elimination）、向量化（SuperWord）
- **公共子表达式消除**：GVN 复用重复计算
- **条件常量传播**：CCP 在分支上传播常量并折叠死路径
- **自动装箱消除**、**反射膨胀（dereflection）**、**同步消除与锁粗化**
- **安全点消除**：在确认无副作用的循环中去掉不必要的 poll

C1 侧重结构化 HIR、局部优化与线性扫描寄存器分配，编译延迟低；它的完整管线见 [c1](/docs/CS/Java/JDK/JVM/c1.md)。C2 的 Ideal 图、Parse、GVN、指令选择与 Chaitin-Briggs 寄存器分配见 [c2](/docs/CS/Java/JDK/JVM/c2.md)。

## Links

- [JVM](/docs/CS/Java/JDK/JVM/JVM.md)
- [ExecutionEngine](/docs/CS/Java/JDK/JVM/ExecutionEngine.md)
- [c1](/docs/CS/Java/JDK/JVM/c1.md)
- [c2](/docs/CS/Java/JDK/JVM/c2.md)
- [Deoptimization](/docs/CS/Java/JDK/JVM/Deoptimization.md)
- [Graal](/docs/CS/Java/JDK/JVM/Graal.md)

## References

1. [OpenJDK source: compilationPolicy.cpp](https://github.com/openjdk/jdk/blob/jdk-25.0.5-ga/src/hotspot/share/compiler/compilationPolicy.cpp)
2. [OpenJDK source: compileBroker.cpp](https://github.com/openjdk/jdk/blob/jdk-25.0.5-ga/src/hotspot/share/compiler/compileBroker.cpp)
3. [OpenJDK source: codeCache.cpp](https://github.com/openjdk/jdk/blob/jdk-25.0.5-ga/src/hotspot/share/code/codeCache.cpp)
4. [OpenJDK source: ciEnv.cpp](https://github.com/openjdk/jdk/blob/jdk-25.0.5-ga/src/hotspot/share/ci/ciEnv.cpp)
5. [Tiered Compilation in HotSpot (OpenJDK wiki)](https://wiki.openjdk.org/display/HotSpot/Tiered+Compilation)
6. [JEP 243: Java-Level JVM Compiler Interface](https://openjdk.org/jeps/243)