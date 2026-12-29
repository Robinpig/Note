## Introduction

JVMTI（JVM Tool Interface）是虚拟机对外暴露的一组**本地接口**，用来观察并控制运行中的 Java 程序：读栈帧、挂起线程、设断点、枚举已加载类、拿堆里对象的引用关系、在类加载时改字节码。它不属于 Java 语言规范，也不保证跨实现一致之外的可移植性——HotSpot 的实现就是 `hotspot/share/prims` 那一组 `jvmti*` 文件。

理解 JVMTI 只需要抓住三样东西，其余全是它们的组合：

- **环境（environment）**：一个 `jvmtiEnv*` 句柄，代表「一个客户端」。所有函数都挂在它上面，所有回调也记在它上面。
- **能力（capability）**：一组布尔位，表示这个环境被许可做什么。没拿到能力就调对应函数，一律返回 `JVMTI_ERROR_MUST_POSSESS_CAPABILITY`。
- **事件（event）**：VM 在特定时刻主动回调，但要先由环境「订阅」，且订阅是「每环境 × 每线程」两级开关。

再加一个动词面：`jvmtiEnv` 函数表里有 154 个函数（`jvmtiEnv.cpp` 中 `JvmtiEnv::` 打头的实现数），覆盖查询、栈帧操作、类与字节码、监控、堆、调试六类。

<div style="text-align: center;">

![JVMTI 的四层结构](./img/jvmti-architecture-sketch.svg)

<p style="text-align: center;">图 1. JVMTI 的四层结构：环境实例是名词、能力集是许可、事件控制器是路由、JvmtiExport 的静态位是热路径上的短路开关</p>

</div>

这四层的过滤关系是递进的：阶段决定「能申请什么」，能力决定「能调用什么」，事件开关决定「某次事件会不会真的走到回调」。任何一层不满足，热路径上就什么都不会发生——这是 JVMTI 可以常驻而不明显拖慢 VM 的根本原因。

> [!NOTE]
> 本篇以 `jdk-25.0.5-ga` 的 HotSpot 实现为基线，涉及 `hotspot/share/prims` 下的 `jvmtiEnv`、`jvmtiEnvBase`、`jvmtiExport`、`jvmtiEventController`、`jvmtiManageCapabilities`、`jvmtiThreadState`。规范层面参考 Java SE 25 的 JVMTI 文档。源码引文只标文件名与函数名，不引行号。

## Phase Ladder

VM 的生命周期被切成五段，`JvmtiEnvBase::set_phase` 在启动流程的关键点上推进：

| 阶段 | 何时进入 | 对 agent 的含义 |
| :-- | :-- | :-- |
| `PRIMORDIAL` | VM 刚起，还没有任何 agent | 只有极少数早期事件可投递，`GetEnv` 会失败 |
| `ONLOAD` | `Agent_OnLoad` 执行期间 | 唯一能申请 onload-only 能力的窗口 |
| `START` | `VMStart` 事件之后 | 可看类与线程，但不能再申请 onload 能力 |
| `LIVE` | `VMInit` 之后 | 主战场，绝大多数函数只在此阶段可用 |
| `DEAD` | `VMDeath` 处理完毕 | 事件全部静默，`recompute` 一律归零 |

`GetEnv` 是最能说明阶段价值的函数：它决定一个客户端能否在这一刻接入：

```cpp
  if (JvmtiEnv::get_phase() == JVMTI_PHASE_LIVE) {
    JavaThread* current_thread = JavaThread::current();
    // transition code: native to VM
    MACOS_AARCH64_ONLY(ThreadWXEnable __wx(WXWrite, current_thread));
    ThreadInVMfromNative __tiv(current_thread);
    VM_ENTRY_BASE(jvmtiEnv*, JvmtiExport::get_jvmti_interface, current_thread)
    DEBUG_ONLY(VMNativeEntryWrapper __vew;)

    JvmtiEnv *jvmti_env = JvmtiEnv::create_a_jvmti(version);
    *penv = jvmti_env->jvmti_external();  // actual type is jvmtiEnv* -- not to be confused with JvmtiEnv*

    if (Continuations::enabled()) {
      // Virtual threads support for agents loaded into running VM.
      // There is a performance impact when VTMS transitions are enabled.
      if (!JvmtiVTMSTransitionDisabler::VTMS_notify_jvmti_events()) {
        JvmtiEnvBase::enable_virtual_threads_notify_jvmti();
      }
    }
    return JNI_OK;

  } else if (JvmtiEnv::get_phase() == JVMTI_PHASE_ONLOAD) {
```

三个要点。第一，`LIVE` 阶段必须做 `ThreadInVMfromNative` 状态切换——调用者此刻是本地线程，要进 VM 才能创建环境；`ONLOAD` 阶段不需要，因为那时还没有 Java 线程可言。第二，创建出来的是 `JvmtiEnv`（C++ 对象），返回给调用方的是 `jvmti_external()` 那个指针，即第一个成员 `_jvmti_external` 的地址，二者靠偏移 0 相互转换。第三，虚拟线程支持在这里就被顺手打开：一旦有 agent 在 `LIVE` 阶段接入，VTMS 转换会额外通知 JVMTI，这是**有性能代价**的全局开关，注释写得很明白。

阶段之外，`GetEnv` 还做版本校验，且从 JDK 13 起只看主版本号：

```cpp
    default:
      // Starting from 13 we do not care about minor version anymore
      if (major < 13 || major > VM_Version::vm_major_version()) {
        return JNI_EVERSION;  // unsupported major version number
      }
```

调用方传的版本决定了后续函数指针表按哪套语义解释。JPLIS（`libinstrument`）固定传 `JVMTI_VERSION_1_1`，这是「既要现代行为、又要兼容旧语义」的保守选择，也解释了为什么 instrument 的一些行为看起来停留在 1.1 时代。

## Environment Instances

`JvmtiEnv` 是真正的实现对象，`JvmtiEnvBase` 是它和扩展环境（`JvmtiEnvRecommended` 一类的内部变体）的共同基类。基类里放的都是「每个环境各有一份」的状态：

| 字段 | 作用 |
| :-- | :-- |
| `_jvmti_external` | 必须是第一个成员，`GetEnv` 返回的句柄就是它 |
| `_magic` | 校验句柄是否真是环境（未初始化、已释放各有哨兵值） |
| `_version` | 客户端申请的 JVMTI 版本 |
| `_is_retransformable` | 是否可重转换，第一次启用 `ClassFileLoadHook` 时定死 |
| `_event_callbacks` / `_env_event_enable` | 回调指针表与「本环境订阅了哪些事件」 |
| `_current_capabilities` / `_prohibited_capabilities` | 已拿到的与永久关闭的能力 |
| `_env_local_storage` | 一个 `void*`，客户端自用 |
| `_tag_map` | 对象打标签用的映射，配合 `can_tag_objects` |
| `_native_method_prefixes` | native 方法前缀数组 |

所有环境串成一条单向链：新环境追加到尾部，`JvmtiEnvIterator` 的遍历顺序是「旧 → 新」。这个顺序有实际意义——`post_all_envs` 先投递普通环境、再投递可重转换环境，正依赖它。

`_env_local_storage` 是这套设计里最不起眼但最有用的一格：`libinstrument` 就是把自己的 `JPLISEnvironment` 塞在这里，回调里再用 `JvmtiEnvBase` 反查出 `JPLISAgent`，从而把「C 结构的回调」和「Java 侧的 `InstrumentationImpl`」对上。没有它，每个回调都得自己维护一张全局映射表。

## Capabilities

能力系统由四个集合加两个「剩余量」构成，全部写在 `jvmtiManageCapabilities.cpp` 的静态变量里：

| 集合 | 含义 | 代表能力 |
| :-- | :-- | :-- |
| `always_capabilities` | 任何阶段都能申请，拿到即永久 | `can_redefine_classes`、`can_retransform_classes`、`can_get_bytecodes`、`can_tag_objects`、`can_signal_thread` |
| `onload_capabilities` | 只有 `ONLOAD` 阶段能申请 | `can_pop_frame`、`can_force_early_return`、`can_access_local_variables`、单步与异常事件、`can_generate_method_entry_events` |
| `always_solo_capabilities` | 独占，一个 VM 只能有一个环境持有 | `can_suspend` |
| `onload_solo_capabilities` | 独占且仅 onload 可申请 | `can_generate_sampled_object_alloc_events` |

「潜在能力」的算法是这四者的加减：

```cpp
void JvmtiManageCapabilities::get_potential_capabilities_nolock(const jvmtiCapabilities *current,
                                                         const jvmtiCapabilities *prohibited,
                                                         jvmtiCapabilities *result) {
  // exclude prohibited capabilities, must be before adding current
  exclude(&always_capabilities, prohibited, result);

  // must include current since it may possess solo capabilities and now prohibited
  either(result, current, result);

  // add other remaining
  either(result, &always_solo_remaining_capabilities, result);

  // if this is during OnLoad more capabilities are available
  if (JvmtiEnv::get_phase() == JVMTI_PHASE_ONLOAD) {
    either(result, &onload_capabilities, result);
    either(result, &onload_solo_remaining_capabilities, result);
  }
}
```

顺序很讲究：先减 `prohibited`，再把 `current` 并回来（否则一个已经拿到 solo 能力的环境会在下一次申请时把自己已有的能力算丢），最后按阶段并入 onload 集合。申请时只要有一项越界就整体失败：

```cpp
  // check that the capabilities being added are potential capabilities
  jvmtiCapabilities temp;
  get_potential_capabilities_nolock(current, prohibited, &temp);
  if (has_some(exclude(desired, &temp, &temp))) {
    return JVMTI_ERROR_NOT_AVAILABLE;
  }
```

注意是「有任意一位越界就 `NOT_AVAILABLE`」，不是尽力而为。所以 agent 通常分多次、逐项申请，并且每次都检查返回码——一次性把想要的能力全塞进去，失败时无法知道是哪一项不可用。

onload 阶段拿到的能力会被**永久搬运**到 `always` 集合：

```cpp
  // onload capabilities that got added are now permanent - so, also remove from onload
  both(&onload_capabilities, desired, &temp);
  either(&always_capabilities, &temp, &always_capabilities);
  exclude(&onload_capabilities, &temp, &onload_capabilities);
```

这就是「错过 onload 就永远拿不到」的实现方式：能力从 onload 集合里被摘走，第二个环境再去申请自然拿不到。`prohibited` 则是反向的：`can_retransform_classes` 在第一次启用 `ClassFileLoadHook` 而被判定为不可重转换后，会被写进 `prohibited` 且再也不会被移除。

能力不只是许可，还会改变 VM 的行为。`update()` 把能力集翻译成一组全局静态开关：

```cpp
  if (avail.can_generate_breakpoint_events
       || avail.can_generate_field_access_events
       || avail.can_generate_field_modification_events)
  {
    RewriteFrequentPairs = false;
```

```cpp
  // If can_redefine_classes is enabled in the onload phase then we know that the
  // dependency information recorded by the compiler is complete.
  if ((avail.can_redefine_classes || avail.can_retransform_classes) &&
      JvmtiEnv::get_phase() == JVMTI_PHASE_ONLOAD) {
    JvmtiExport::set_all_dependencies_are_recorded(true);
  }
```

```cpp
  // This controls whether the compilers keep extra locals live to
  // improve the debugging experience so only set them if the selected
  // capabilities look like a debugger.
  JvmtiExport::set_can_access_local_variables(
    avail.can_access_local_variables ||
    avail.can_generate_breakpoint_events ||
    avail.can_generate_frame_pop_events);
```

三条连起来看，能力申请就是一笔**全局账**：想要断点，就得关掉常量池的 `RewriteFrequentPairs` 优化；想要本地变量可见，编译器就得保留更多栈槽；在 onload 就拿到 redefine 能力，编译器从第一次编译起就记录演化依赖，后面改类只需要去优化受影响的方法。反过来说，`-Xrunjdwp` 或者挂一个 profiler 之后应用变慢，往往不是「多了一个线程」，而是这些开关被翻掉了。

## Events

事件系统要解决的是「几十种事件 × 若干环境 × 若干线程」的组合，`jvmtiEventController.cpp` 的答案是**位图**。标准事件 34 位、扩展事件 3 位，共 37 位：

```cpp
static const jlong  SINGLE_STEP_BIT = (((jlong)1) << (JVMTI_EVENT_SINGLE_STEP - TOTAL_MIN_EVENT_TYPE_VAL));
...
static const jlong  VTHREAD_START_BIT = (((jlong)1) << (JVMTI_EVENT_VIRTUAL_THREAD_START - TOTAL_MIN_EVENT_TYPE_VAL));
static const jlong  VTHREAD_END_BIT = (((jlong)1) << (JVMTI_EVENT_VIRTUAL_THREAD_END - TOTAL_MIN_EVENT_TYPE_VAL));

// bits for extension events
static const jlong  CLASS_UNLOAD_BIT = (((jlong)1) << (EXT_EVENT_CLASS_UNLOAD - TOTAL_MIN_EVENT_TYPE_VAL));
static const jlong  VTHREAD_MOUNT_BIT = (((jlong)1) << (EXT_EVENT_VIRTUAL_THREAD_MOUNT - TOTAL_MIN_EVENT_TYPE_VAL));
static const jlong  VTHREAD_UNMOUNT_BIT = (((jlong)1) << (EXT_EVENT_VIRTUAL_THREAD_UNMOUNT - TOTAL_MIN_EVENT_TYPE_VAL));
```

位图之上再做掩码，把「语义相近、代价相近」的事件打包，重算时按掩码批量比较：

```cpp
static const jlong  VTHREAD_FILTERED_EVENT_BITS = VTHREAD_END_BIT | VTHREAD_MOUNT_BIT | VTHREAD_UNMOUNT_BIT;
static const jlong  MONITOR_BITS = MONITOR_CONTENDED_ENTER_BIT | MONITOR_CONTENDED_ENTERED_BIT | ...
static const jlong  INTERP_EVENT_BITS =  SINGLE_STEP_BIT | METHOD_ENTRY_BIT | METHOD_EXIT_BIT | ...
static const jlong  THREAD_FILTERED_EVENT_BITS = INTERP_EVENT_BITS | EXCEPTION_BITS | MONITOR_BITS | VTHREAD_FILTERED_EVENT_BITS | ...
static const jlong  NEED_THREAD_LIFE_EVENTS = THREAD_FILTERED_EVENT_BITS | THREAD_START_BIT | VTHREAD_START_BIT;
```

重算是这套机制的核心：任一环境增减订阅，就重新汇总一遍，把结果写进 `JvmtiExport` 的静态 bool：

```cpp
void JvmtiEventControllerPrivate::recompute_enabled() {
  ...
  // event enabled for any thread in any environment
  julong was_any_env_thread_enabled = JvmtiEventController::_universal_global_event_enabled.get_bits();
  julong any_env_thread_enabled = 0;
  ...
  // Compute non-thread-filtered events.
  // This must be done separately from thread-filtered events, since some
  // events can occur before any threads exist.
  JvmtiEnvIterator it;
  for (JvmtiEnvBase* env = it.first(); env != nullptr; env = it.next(env)) {
    any_env_thread_enabled |= recompute_env_enabled(env);
  }
```

为什么要分成两轮？因为 `VMStart`、`ClassLoad` 这类事件在「还没有任何 Java 线程」时也要能投递，而单步、方法进出这类事件必须绑定线程。混在一起算会得出「没人订阅」的错误结论。

汇总结果落到 `JvmtiExport` 的一串静态开关上，VM 的热路径只读这些开关：

```text
JvmtiExport::set_should_post_class_file_load_hook(...)
JvmtiExport::set_should_post_method_entry(...)
JvmtiExport::set_should_post_single_step(...)
JvmtiExport::set_should_post_class_load(...)
```

对应的派发入口是 44 个 `JvmtiExport::post_*`（`jvmtiExport.cpp` 里以 `void JvmtiExport::post_` 开头的函数数）。调用点遍布 VM：`klassFactory.cpp` 在解析前查 `should_post_class_file_load_hook`，`method.cpp` 在 native 绑定时查 `should_post_native_method_bind`，GC 在标记结束时查 `should_post_object_free`。都没人订阅时，这些判断只是一次静态 bool 读。

### Thread-Filtered Events And Interp-Only Mode

线程级订阅带来一个副作用：解释器事件（单步、方法进出、断点、字段访问）在**编译代码**里没法逐条触发。HotSpot 的处理是「让这个线程只剩解释器」：

```cpp
    state->set_pending_interp_only_mode(false);  // Clear the pending flag.

    // invalidate_cur_stack_depth is called in enter_interp_only_mode
    state->enter_interp_only_mode();

    Continuation::set_cont_fastpath_thread_state(jt);

    if (jt->has_last_Java_frame()) {
      // If running in fullspeed mode, single stepping is implemented
      // as follows: first, the interpreter does not dispatch to
      // compiled code for threads that have single stepping enabled;
      // second, we deoptimize all compiled java frames on the thread's stack when
      // interpreted-only mode is enabled the first time for a given
      // thread (nothing to do if no Java frames yet).
      ResourceMark resMark;
      for (StackFrameStream fst(jt, false /* update */, false /* process_frames */); !fst.is_done(); fst.next()) {
        if (fst.current()->can_be_deoptimized()) {
          Deoptimization::deoptimize(jt, *fst.current());
        }
      }
    }
```

这段是一次 **handshake**（`HandshakeClosure`），会走到目标线程上执行：先把线程标成 interp-only，再把它栈上所有可去优化的编译帧全部退回解释帧。之后解释器不再把该线程分派给编译代码，事件才有地方落。代价也是量级上的：一个被单步/断点盯上的线程，从此按解释执行的速度跑。这也是调试器一 attach 上，应用吞吐就掉一截的直接原因。

## The Function Surface

154 个函数按用途分六类，读源码时按类找比逐个查快：

| 类别 | 代表函数 | 备注 |
| :-- | :-- | :-- |
| 查询与描述 | `GetVersionNumber`、`GetErrorName`、`GetPhase`、`GetCapabilities` | 无副作用，任何阶段可用 |
| 线程与栈 | `SuspendThread`、`GetStackTrace`、`PopFrame`、`ForceEarlyReturn*` | 后两者要 onload 能力 |
| 类与字节码 | `RetransformClasses`、`RedefineClasses`、`GetBytecodes`、`GetConstantPool` | 详见 [Instrumentation](/docs/CS/Java/JDK/Basic/Instrumentation.md) |
| 监控与锁 | `GetOwnedMonitorInfo`、`GetCurrentContendedMonitor`、`GetMonitorInfo` | 死锁诊断的基础 |
| 堆与对象 | `GetObjectsWithTags`、`GetObjectSize`、`FollowReferences`、`IterateThroughHeap` | 要 `can_tag_objects` |
| 调试与控制 | `SetBreakpoint`、`SetFieldAccessWatch`、`NotifyFramePop`、`SetNativeMethodPrefix` | 与 JDWP 的主力 |

这张函数表不是手写的，而是由 `jvmtiEnv.xsl` 从规范生成：每个函数体外面自动包上 `JvmtiEnv::Enter`/`Exit` 之类的作用域对象，负责线程状态转换、`ResourceMark`、错误码归一。文件里那句「Do not change the "prefix" marker below」的注释就是在提醒：生成器只搬运方法体，边上的壳子别动。

错误码是另一条贯穿全局的约定。除了通用的 `JVMTI_ERROR_NONE`、`INVALID_CLASS`、`NULL_POINTER`，有三类值得单独记住：

- `JVMTI_ERROR_MUST_POSSESS_CAPABILITY`：没申请能力就调了。
- `JVMTI_ERROR_NOT_AVAILABLE`：申请能力时越界，或申请一个已经进 `prohibited` 的能力。
- `JVMTI_ERROR_WRONG_PHASE`：在错误的阶段调用（例如 `ONLOAD` 阶段想 `SuspendThread`）。

## Bringing Up A Client

把上面三样东西拼起来，一个最小客户端的骨架只有五步：拿环境、要能力、装回调、开事件、干活。下面这段可以直接编译成 `libxxx.so`，用 `-agentpath` 挂上去：

```c
#include <jvmti.h>
#include <stdio.h>
#include <string.h>

static void JNICALL
on_vm_death(jvmtiEnv *jvmti, JNIEnv *jni) {
    printf("agent: VM death\n");
}

JNIEXPORT jint JNICALL
Agent_OnLoad(JavaVM *vm, char *options, void *reserved) {
    jvmtiEnv *jvmti = NULL;
    jvmtiError err;

    if ((*vm)->GetEnv(vm, (void **)&jvmti, JVMTI_VERSION_1_1) != JNI_OK) {
        return JNI_ERR;
    }

    jvmtiCapabilities caps;
    memset(&caps, 0, sizeof(caps));
    caps.can_tag_objects = 1;
    err = (*jvmti)->AddCapabilities(jvmti, &caps);
    if (err != JVMTI_ERROR_NONE) {
        fprintf(stderr, "AddCapabilities failed: %d\n", err);
        return JNI_ERR;
    }

    jvmtiEventCallbacks callbacks;
    memset(&callbacks, 0, sizeof(callbacks));
    callbacks.VMDeath = &on_vm_death;
    err = (*jvmti)->SetEventCallbacks(jvmti, &callbacks, sizeof(callbacks));
    if (err != JVMTI_ERROR_NONE) {
        return JNI_ERR;
    }

    err = (*jvmti)->SetEventNotificationMode(jvmti, JVMTI_ENABLE,
                                             JVMTI_EVENT_VM_DEATH, NULL);
    if (err != JVMTI_ERROR_NONE) {
        return JNI_ERR;
    }

    return JNI_OK;
}
```

几个容易被跳过的细节：

- `GetEnv` 传 `JVMTI_VERSION_1_1` 是最稳的选择：`1.0` 的语义太旧（许多函数要求以 `1.1` 版本调用才返回现代行为），传更高的主版本又要求运行时的版本足够新。
- `AddCapabilities` 一次只申请一项、逐项检查返回码，出问题时才能定位到具体能力；失败不必让 agent 直接退出，很多能力缺失可以降级。
- `SetEventCallbacks` 只是登记，`SetEventNotificationMode` 才是订阅。两者都成功，事件才会真的到达；只做前者会得到「代码看着对、回调从不触发」的经典现象。
- 回调运行在「VM 已经进入、但仍在事件发生点」的上下文里，不能长时间持锁，不能调用会再次阻塞 JVMTI 的函数（例如在 `ClassFileLoadHook` 里 `SuspendThread` 当前线程），也不要让 C++ 异常越过边界。
- 真实实现还要考虑 `Agent_OnUnload` 与 `DisposeEnvironment`，以及「同一份库被重复 `-agentpath`」时的幂等。

## Virtual Threads

Loom 落地后，JVMTI 面对的第一个问题是「一个平台线程上会跑很多虚拟线程」，第二个是「虚拟线程会挂载/卸载」。HotSpot 的回答是三个事件加一套跳过规则：

| 事件 | 时机 | 归属 |
| :-- | :-- | :-- |
| `JVMTI_EVENT_VIRTUAL_THREAD_START` / `END` | 虚拟线程开始/结束 | 标准事件 |
| `EXT_EVENT_VIRTUAL_THREAD_MOUNT` / `UNMOUNT` | 挂载到载体线程 / 从载体线程卸下 | 扩展事件 |

挂载/卸载是高频事件，所以 `GetEnv` 里的那段代码才那么谨慎：只有在 `Continuations::enabled()` 且已有 agent 时，才把 `VTMS_notify_jvmti_events` 打开；注释直接承认「有性能代价」。这也是「不挂 agent 的 Loom 应用开销更小」的机制层面解释。

读帧时还要处理两类「本不该给用户看的帧」：`Continuation.yield0`/`yield` 这对帧用 `@JvmtiHideEvents` 标注，遇到未挂载的虚拟线程要跳过；`@JvmtiMountTransition` 标注的帧在 VTMS 转换期间也要跳过，必要时跳到 `@ChangesCurrentThread` 那一帧再继续。`JvmtiEnvBase` 里对应的三个函数是 `is_vthread_alive`、`get_JavaThread_or_null`、`skip_yield_frames_for_unmounted_vthread`，加上 `check_and_skip_hidden_frames`。

实践含义很直接：给 Loom 应用写 agent 时，**不要假设「一个 Java 线程 = 一个 JavaThread」**，也不要假设栈轨迹是一条连续的物理栈。挂载中的虚拟线程借载体线程的栈跑，未挂载时它的「栈」在堆上的 `StackChunk` 里；JVMTI 帮你拼好了视图，但代价藏在每次转换的通知里。

## Consumers

同一套接口有四种典型消费方式，彼此的取舍差别很大：

| 消费方 | 用到的能力/事件 | 特点 |
| :-- | :-- | :-- |
| JDWP / JDI | 断点、单步、挂起、读局部变量 | 功能最全、代价最大，直接把线程拖进 interp-only |
| `java.instrument` | 只用 `ClassFileLoadHook` 一个事件 | 固定两个环境，其余全靠函数调用，侵入面最小 |
| JFR | `can_retransform_classes` | 用重转换给事件类插桩，拿不到能力就退化为启动期插桩 |
| profiler（async-profiler 一类） | `compiled_method_load`、`sampled_object_alloc`、`dynamic_code_generated` | 建立 Java 帧到机器码的映射，采样而非逐条回调 |

JFR 这一条最容易被忽略：它并不是「内置 profiler」这么简单，事件类的插桩实际走的是 JVMTI 重转换。

```java
        if (JVM.getAllowedToDoEventRetransforms()) {
            updateRetransform(JVM.getAllEventClasses());
        }
```

```java
    static byte[] onRetransform(long traceId, boolean dummy1, boolean dummy2, Class<?> clazz, byte[] oldBytes) throws Throwable {
        try {
            if (jdk.internal.event.Event.class.isAssignableFrom(clazz) && !Modifier.isAbstract(clazz.getModifiers())) {
                ...
                Logger.log(LogTag.JFR_SYSTEM, LogLevel.INFO, "Adding instrumentation to event class " + clazz.getName() + " using retransform");
```

而 `getAllowedToDoEventRetransforms` 的注释把前置条件写死了：「如果 JVM 支持 JVMTI 且重转换没有被禁用则返回 true，这个标志在 JVM 生命周期内不会变」。所以「关掉 JVMTI 会不会影响 JFR」的答案是「会」——不是功能消失，而是退化成另一个入口，行为和开销都不同。细节见 [JFR](/docs/CS/Java/Tools/JFR.md)。

## Cost Model

JVMTI 的成本可以按「有没有被订阅」分成三个台阶：

| 台阶 | 条件 | 代价 |
| :-- | :-- | :-- |
| 零成本 | 没有任何环境订阅该事件 | 一次静态 bool 读，可内联 |
| 派发成本 | 有订阅，但当前线程不关心 | 位图判断 + 可能一次线程状态查询 |
| 回调成本 | 事件真的投递 | 线程状态转换、参数封送、JNI 往返 |

再往上一层，还有三类「一次投入、长期生效」的成本，都是能力申请带来的副作用：`RewriteFrequentPairs` 被关掉（常量池优化消失）、编译器为调试保留额外局部变量（栈帧变大、寄存器压力上升）、onload 之外拿到 redefine 能力导致的首次全量去优化（见 [Instrumentation](/docs/CS/Java/JDK/Basic/Instrumentation.md) 的去优化一节）。

实践上能落地的几条：

1. **先申请能力、再订阅事件，且逐项检查返回码**。能力失败不致命，事件订阅失败会静默少数据，后者更难查。
2. 需要 onload-only 能力（`PopFrame`、`ForceEarlyReturn`、单步）时，把 agent 放在 `-javaagent` 而不是 attach，否则永远拿不到。
3. 调试类工具优先用「断点集中在少数方法」而不是「全局单步」，因为 interp-only 的代价是按线程、按栈帧累积的。
4. 采样类工具要接受「采样有偏差」：`sampled_object_alloc` 是独占能力，一个 VM 只能有一个环境持有，多个 profiler 同时挂会有一个失败。
5. 处理虚拟线程时，事件量按「虚拟线程数 × 挂载次数」增长，过滤器（按线程订阅）比全局订阅更必要。

## LTS Differences

| 版本 | 与本篇相关的差异 |
| :-- | :-- |
| 8 | 无虚拟线程事件；`GetEnv` 仍校验 minor version；`can_generate_early_vmstart` 尚不存在 |
| 11 | 阶段模型与现代实现基本一致，仍是平台线程模型 |
| 17 | 无变化，Loom 仍在孵化 |
| 21 | 引入 `JVMTI_EVENT_VIRTUAL_THREAD_START/END` 与 `EXT_EVENT_VIRTUAL_THREAD_MOUNT/UNMOUNT`；`can_support_virtual_threads` 成为独立能力；JEP 451 影响动态挂载 |
| 25 | 上述行为延续；`GetEnv` 从 13 起不再看 minor version 的规则已生效多年；JEP 472/498 让使用 JNI 或 `Unsafe` 的 agent 额外收到警告 |

可以看到，JVMTI 的「版本差异」几乎全部落在**能力的增减与语义收紧**上，函数表本身很少删改。读源码时真正需要留意的是 `jvmtiManageCapabilities.cpp` 里那四组集合的变化——新能力加到哪个集合，决定了它是一次性的窗口还是永久许可。

## Links

- [Instrumentation](/docs/CS/Java/JDK/Basic/Instrumentation.md) — JVMTI 之上最常见的封装，含双环境与重定义链路
- [JVM](/docs/CS/Java/JDK/JVM/JVM.md) — 虚拟机总体结构，本篇是它的可观测接口面
- [Serviceability](/docs/CS/Java/JDK/JVM/Serviceability.md) — 统一日志、NMT、dcmd 与 attach 这套底座
- [JFR](/docs/CS/Java/Tools/JFR.md) — 用重转换给事件类插桩的完整案例
- [Thread](/docs/CS/Java/JDK/JVM/Thread.md) — `JavaThread` 与虚拟线程的载体关系
- [Safepoint](/docs/CS/Java/JDK/JVM/Safepoint.md) — 重定义、去优化与挂起操作共同依赖的停顿点

## References

1. [JVM Tool Interface, Java SE 25](https://docs.oracle.com/en/java/javase/25/docs/specs/jvmti.html)
2. [JNI Specification](https://docs.oracle.com/en/java/javase/25/docs/specs/jni/index.html)
3. [JEP 425: Virtual Threads (Preview)](https://openjdk.org/jeps/425)
4. [JEP 451: Prepare to Disallow the Dynamic Loading of Agents](https://openjdk.org/jeps/451)
5. [JDWP Architecture](https://docs.oracle.com/en/java/javase/25/docs/specs/jdwp/jdwp-spec.html)
