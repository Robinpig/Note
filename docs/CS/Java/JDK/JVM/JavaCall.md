## Introduction

在 HotSpot 里，**C++ 想调用 Java 方法，不能直接写一次 C++ 函数调用**。解释器和 C2 生成的调用序列按 Java 调用约定取参、压帧、建立 `last_Java_frame`、维护 GC 根与栈水位；C++ 的 System V / Win64 ABI 完全不知道这些规则。`JavaCalls` 就是这条边界的唯一收口点：

> All calls to Java have to go via JavaCalls. Sets up the stack frame and makes sure that the last_Java_frame pointers are chained correctly.

读这一页前，先把四个方向的跨界通道分开，否则很容易把“动态链接调用”和“VM 主动唤起 Java”混在一起：

| 方向 | 典型入口 | 是否经过 `JavaCalls` | 线程状态 | 关键栈结构 |
| :-- | :-- | :-- | :-- | :-- |
| Java → VM（运行时调用） | `JRT_ENTRY` / `JVM_ENTRY` / 解释器 runtime stub | 否 | `_thread_in_Java → _thread_in_vm` | 当前 Java 帧 + `last_Java_frame` 锚点 |
| Java → Native（JNI 下行） | native wrapper → `JNIEnv` 函数 | 否 | `_thread_in_Java → _thread_in_native → _thread_in_vm` | native wrapper + C/C++ native 栈 |
| Native → Java（JNI 反射式调用） | `Call*Method` / `NewObject` | 是，经 `jni_invoke_*` | 先由 `JNI_ENTRY` 进入 `_thread_in_vm`，再交给 `JavaCalls` | 与 VM → Java 相同 |
| VM → Java（主动调 Java） | `JavaCalls::call*` / `construct_new_instance` | 是 | `_thread_in_vm → _thread_in_Java` | `JavaCallWrapper` + call_stub entry frame |

`JavaCalls` 只负责第三、第四种“最终进入 Java”的统一流程。它要同时解决五件事：

1. **方法解析与参数适配**：虚调用、特殊调用、静态调用如何解析到具体 `Method*`，`Handle` / `jobject` / 原始值如何变成 Java 参数槽。
2. **线程状态切换**：从 `_thread_in_vm` 切到 `_thread_in_Java`，返回时检查 safepoint / handshake / 异步异常。
3. **栈帧契约**：用生成的汇编 `call_stub` 搭出解释器风格的 entry frame，把参数传入 `entry_point`，并处理 i2i / i2c 入口差异。
4. **GC 根与句柄区**：`JavaCallWrapper` 保存旧句柄块与旧锚点，给被调 Java 安装新句柄块，保证调用期间栈上的 oop 都能被扫描。
5. **返回值与异常**：按类型把结果写回 `JavaValue`；Java 异常展开到 entry frame 后转成 `Thread::_pending_exception`，由 C++ 的 `CHECK` 向上传播。

![四条跨边界通道](./img/javacall-four-crossings-sketch.svg)

<p style="text-align: center;">图 1. 四条跨边界通道：读法是从上到下区分 Java→VM 运行时调用、Java→Native 下行、VM→Java 的 JavaCalls 上行与 Native→Java 的 JNI 调用；只有后两者最终汇入 JavaCalls。</p>

相关页面：线程状态机与 `JavaCallWrapper` 所在的 `JavaThread` 字段见 [Thread](/docs/CS/Java/JDK/JVM/Thread.md)；帧结构与栈遍历见 [frame](/docs/CS/Java/JDK/JVM/frame.md) 和 [Stack](/docs/CS/Java/JDK/JVM/Stack.md)；JNI 引用块与句柄区见 [Handles](/docs/CS/Java/JDK/JVM/Handles.md)。

## Version Baseline

> [!NOTE]
> 本篇锚定 **jdk-25.0.5-ga**，关键口径都按这个 tag 核对：
> - **两套入口**：`JavaCalls::call()` 只做 `os::os_exception_wrapper(call_helper, ...)`；所有语义 API（`call_virtual`、`call_special`、`call_static`、`construct_new_instance`）最终都落到 `call_helper()`。
> - **CallStub 签名**：`StubRoutines::CallStub` 的第三个参数是 `int result_type`（不是 `BasicType`），`CallStub` 从 `_call_stub_entry` 经 `reinterpret_cast` 得到；`JavaCalls::call_helper()` 传入的 `result_type` 由 `runtime_type_from()` 映射。
> - **入口选择**：JVMTI 的 interpreter-only 模式用 `method->interpreter_entry()`；普通路径用 `method->from_interpreted_entry()`——未编译时等于 `_i2i_entry`，编译后 `Method::set_code()` 把它改成 `get_i2c_entry()`。
> - **`_from_interpreted_entry` 的更新顺序**：`set_code()` 先写 `_code`，`storestore` 后写 `_from_compiled_entry = code->verified_entry_point()`，再 `storestore` 后把 `_from_interpreted_entry` 设为 i2c 入口；这样解释器直接跳到 `from_interpreted_entry` 时不会执行半初始化代码。
> - **参数容器**：`JavaCallArguments` 默认 8 个 `intptr_t` 槽 + 1 个预留 receiver 槽；`_value_state` 区分 `primitive / oop / handle / jobject`；`parameters()` 会把 `Handle` / `jobject` 解析成 raw oop 并原地改写。
> - **`JavaCallWrapper` 的成员**：`_thread`、`_handles`（旧句柄块）、`_callee_method`、`_receiver`、`_anchor`、`_result`；它只在构造时分配新句柄块、切换状态，析构时先切回 VM 再释放新句柄块。
> - **`call_stub` 生成时机**：JVM 启动的 `initial_stubs_init()`（`initial_stubs_init → universe_init → ...`）里由 `StubGenerator::generate_initial_stubs()` 生成 `_call_stub_entry`、`_call_stub_return_address`、`_catch_exception_entry` 与 `_forward_exception_entry`。
> - **`CallStaticVoidMethod` 不是直接调用 Java**：`jni_CallStaticVoidMethod` 经 `JNI_ArgumentPusherVaArg` → `jni_invoke_static` → `JavaCalls::call`；返回 oop 时再用 `JNIHandles::make_local` 包成局部引用。
> - **栈溢出检查在状态切换前**：`call_helper()` 先 `reguard_stack_if_needed()`、`stack_shadow_pages_available()`，失败则 `throw_stack_overflow_exception()`，不进入 Java。
>
> 版本基线统一说明见 [JVM](/docs/CS/Java/JDK/JVM/JVM.md?id=version-baseline)。

## JavaCalls API Surface

### Semantic Calls vs Low-Level Call

`JavaCalls` 的所有方法都是 `AllStatic`。上层代码通常调用“带符号名”的语义 API，由 `LinkResolver` 完成 JVM 规范里的方法解析，再交给底层 `call()`：

```cpp
// runtime/javaCalls.hpp（节选）
class JavaCalls: AllStatic {
  static void call_helper(JavaValue* result, const methodHandle& method,
                          JavaCallArguments* args, TRAPS);
 public:
  static void call_special(JavaValue* result, Klass* klass, Symbol* name,
                           Symbol* signature, JavaCallArguments* args, TRAPS);
  static void call_virtual(JavaValue* result, Klass* spec_klass, Symbol* name,
                           Symbol* signature, JavaCallArguments* args, TRAPS);
  static void call_static(JavaValue* result, Klass* klass, Symbol* name,
                          Symbol* signature, JavaCallArguments* args, TRAPS);
  static Handle construct_new_instance(InstanceKlass* klass,
                                       Symbol* constructor_signature,
                                       JavaCallArguments* args, TRAPS);
  static void call(JavaValue* result, const methodHandle& method,
                   JavaCallArguments* args, TRAPS);
};
```

它们与字节码指令的对应关系如下：

| API | 解析逻辑 | 典型用途 |
| :-- | :-- | :-- |
| `call_virtual` | `LinkResolver::resolve_virtual_call`，按 receiver 实际类型选 vtable / itable 方法 | `Thread.run()` 这类虚方法调用；反射 invoke |
| `call_special` | `LinkResolver::resolve_special_call` | 构造函数 `<init>`、私有方法、`super` 调用 |
| `call_static` | `LinkResolver::resolve_static_call` | `<clinit>`、静态工厂方法 |
| `construct_new_instance` | `klass->initialize()` → `allocate_instance_handle()` → `set_receiver(obj)` → `call_special(<init>)` | HotSpot 内部 `new Klass(args)` 等价语义 |
| `call` | 不做解析，直接使用传入的 `methodHandle` | `call_class_initializer` 已经找到 `<clinit>` 时的调用；底层复用 |

`call_virtual` / `call_special` / `call_static` 的解析阶段可能初始化类（按解析器的 `check_access` / `initialize` 参数）或抛链接错误；解析成功得到 `callinfo.selected_method()` 后，再交给 `JavaCalls::call()`。**解析抛异常时 `methodHandle` 为空，`CHECK` 直接返回**，不会进入 `call_helper`。

两个源码中的例子：

```cpp
// oops/instanceKlass.cpp：类初始化调用 <clinit>
ThreadInClassInitializer ticl(THREAD, this);  // 记录当前正在初始化的类
JavaCallArguments args;                        // 无参数
JavaValue result(T_VOID);
JavaCalls::call(&result, h_method, &args, CHECK);  // <clinit> 是静态无参

// prims/jvm.cpp：新线程入口调用 Thread.run()
JavaCalls::call_virtual(&result, obj,
                        vmClasses::Thread_klass(),
                        vmSymbols::run_method_name(),
                        vmSymbols::void_method_signature(),
                        THREAD);
```

### JNI Reflection Calls Funnel Into JavaCalls

JNI 的 `CallStaticVoidMethod` / `CallIntMethod` / `NewObject` 是 Native → Java 的入口。以 `jni_CallStaticVoidMethod` 为例：

```cpp
JNI_ENTRY(void, jni_CallStaticVoidMethod(JNIEnv *env, jclass cls, jmethodID methodID, ...))
  JavaValue jvalue(T_VOID);
  va_list args; va_start(args, methodID);
  JNI_ArgumentPusherVaArg ap(methodID, args);
  jni_invoke_static(env, &jvalue, nullptr, JNI_STATIC, methodID, &ap, CHECK);
  va_end(args);
JNI_END
```

`jni_invoke_static` 和 `jni_invoke_nonstatic` 的分工：

1. `Method::resolve_jmethod_id(method_id)` 拿到 `Method*`；非静态调用还要按 `JNI_VIRTUAL` / `JNI_NONVIRTUAL` 选 vtable 或 itable 槽，抽象方法抛 `AbstractMethodError`。
2. `JavaCallArguments java_args(number_of_parameters)` 按方法参数个数分配足够槽位；`JNI_ArgumentPusherVaArg`（`...` 变参）或 `JNI_ArgumentPusherArray`（`jvalue*`）遍历方法签名，把 C 可变参数或 `jvalue` 数组逐个 push 进 `JavaCallArguments`。
3. `result->set_type(args->return_type())`，然后 `JavaCalls::call(result, method, &java_args, CHECK)`。
4. 若返回类型是引用，`result->set_jobject(JNIHandles::make_local(THREAD, result->get_oop()))` 把 oop 包装成局部引用，返回给 C 代码。

注意 `JNI_ENTRY` 已经把线程从 native 切进 vm 并建立了 `last_Java_frame`，所以这里 `call_helper()` 看到的是 `_thread_in_vm`；JNI 路径与普通 VM 调用共享同一套 `JavaCalls` 入口帧和安全点协议。

## Packing Arguments: JavaCallArguments and JavaValue

### JavaCallArguments: Handles Stay Handles Until the Last Moment

`JavaCallArguments` 是一个栈上轻量容器，核心设计目标是兼容三种输入：HotSpot 内部的 `Handle`、JNI 的 `jobject`、以及 C++ 原始标量。

```cpp
class JavaCallArguments : public StackObj {
  intptr_t _value_buffer[_default_size + 1];   // _default_size = 8
  u_char   _value_state_buffer[_default_size + 1];
  intptr_t* _value;       // 指向 buffer[1]，为 receiver 预留 buffer[0]
  u_char*  _value_state;
  int _size;
  int _max_size;
  bool _start_at_zero;    // set_receiver 是否已调用
};

enum {
  value_state_primitive,  // 原始 int/float/long/double
  value_state_oop,        // 已经解析成 raw oop
  value_state_handle,     // HotSpot Handle 的地址
  value_state_jobject,    // JNI jobject（局部/全局引用地址）
  value_state_limit
};
```

几个容易混淆的细节：

- **缓冲区为什么多一格**：`_value` 从 `&_value_buffer[1]` 开始。`set_receiver(Handle h)` 把 `_value` 与 `_value_state` 各退一格、`_size++`，再把 receiver 写到下标 0。这样构造 `JavaCallArguments args; args.push_oop(arg1);` 之后还能补 receiver，不必在知道调用是否静态之前就决定布局。
- **动态扩容**：构造时若 `max_size > 8`，在 `ResourceMark` 区域里分配 `max_size + 1` 个槽并让指针后移一格；否则用内联 buffer，避免小调用堆分配。
- **Handle 存的是地址**：`push_oop(Handle h)` 调 `JNITypes::put_obj(h, _value, _size)`，在 x86 上写入 `h.raw_value()`（即 `oop*` 槽地址），状态标 `value_state_handle`；因此 `receiver()` 可以直接 `Handle((oop*)_value[0], false)` 还原，而不需要先解析。
- **jobject 不能直接当 oop 用**：`push_jobject(jobject h)` 保存 JNI 引用地址，状态 `value_state_jobject`；要等到 `parameters()` 时用 `JNIHandles::resolve` 解引用。
- **长参数占两个槽**：`push_long` / `push_double` 同时标记两个 `value_state_primitive` 槽；平台相关的 `JNITypes` 负责字节序与槽顺序（x86_64 上 `put_long` 写到 `to + 1` 是因为 call_stub 会逆序 push 参数列表）。`size_of_parameters()` 统计的是槽数而非 Java 形参个数。
- **`parameters()` 会原地改写**：遍历 `_size` 个槽，凡是间接引用（`handle` / `jobject`），解析成 raw oop 后写回 `_value[i]` 并把状态改成 `value_state_oop`；返回 `_value` 指针给 call_stub 逐个 push。
- **校验**：`verify(method, return_type)` 用 `SignatureChekker` 对照方法签名与返回类型，确认每个引用参数确实是间接引用且解析后是合法 oop 或 null；开启 `CheckJNICalls` 或 debug 模式下强制执行，帮助捕捉 JNI 调用参数错位。

### JavaValue: Result Type Is Not Stub Type

`JavaValue` 是结果的 C++ 载体：保存一个 `jvalue` 联合体与一个 `BasicType` 逻辑类型。`call_helper()` 会把它映射成 `CallStub` 需要的机器类型：

```cpp
static BasicType runtime_type_from(JavaValue* result) {
  switch (result->get_type()) {
    case T_BOOLEAN: case T_CHAR: case T_SHORT: case T_INT:
    case T_BYTE: case T_VOID:
      return T_INT;                 // 窄整型统一按 int 槽回传
    case T_LONG: return T_LONG;
    case T_FLOAT: return T_FLOAT;
    case T_DOUBLE: return T_DOUBLE;
#ifdef _LP64
    case T_ARRAY:
    case T_OBJECT: return T_OBJECT;
#endif
    default: ShouldNotReachHere(); return T_ILLEGAL;
  }
}
```

同时 `oop_result_flag = is_reference_type(result->get_type())` 会在 `call_stub` 返回后把结果先存进 `JavaThread::_vm_result_oop`，因为接下来退出 `JavaCallWrapper` 的析构可能释放句柄块、触发 safepoint/GC；如果返回值只留在 C++ 局部或尚未发布的 `JavaValue` 里，GC 可能把它当垃圾回收。

## call_helper: The Choke Point

![JavaCalls 调用链与入口选择](./img/javacall-callchain-entry-sketch.svg)

<p style="text-align: center;">图 2. JavaCalls 调用链：读法是上半看语义 API 如何汇入 `JavaCalls::call → call_helper`，中间看六个固定动作的顺序，下方看 `entry_point` 在 JVMTI / 普通 / JVMCI 三种情况下的选择。</p>

`JavaCalls::call` 只有一行实质逻辑：

```cpp
void JavaCalls::call(JavaValue* result, const methodHandle& method,
                     JavaCallArguments* args, TRAPS) {
  os::os_exception_wrapper(call_helper, result, method, args, THREAD);
}
```

`os::os_exception_wrapper` 在 Windows 上包一层结构化异常处理，Linux 等平台直接转调；注释说必须每次调用都包，因为栈上更深处的 native 代码可能装过自己的异常处理器，返回时外层包装必须重新建立。真正的流程在 `call_helper`：

```cpp
void JavaCalls::call_helper(JavaValue* result, const methodHandle& method,
                            JavaCallArguments* args, TRAPS) {
  JavaThread* thread = THREAD;
  assert(method.not_null(), "must have a method to call");
  assert(!SafepointSynchronize::is_at_safepoint(), "call to Java code during VM operation");
  assert(!thread->handle_area()->no_handle_mark_active(), "cannot call out to Java here");

  // 参数校验（CheckJNICalls / debug）
  // 空方法直接返回
  // method holder 必须已 linked

  CompilationPolicy::compile_if_required(method, CHECK);

  BasicType result_type = runtime_type_from(result);
  bool oop_result_flag = is_reference_type(result->get_type());
  Handle receiver = (!method->is_static()) ? args->receiver() : Handle();

  thread->stack_overflow_state()->reguard_stack_if_needed();

  address sp = os::current_stack_pointer();
  if (!os::stack_shadow_pages_available(THREAD, method, sp)) {
    Exceptions::throw_stack_overflow_exception(THREAD, __FILE__, __LINE__, method);
    return;
  }
  os::map_stack_shadow_pages(sp);

  { JavaCallWrapper link(method, receiver, result, CHECK);
    { HandleMark hm(thread);

      intptr_t* result_val_address = (intptr_t*)(result->get_value_addr());
      intptr_t* parameter_address = args->parameters();

      address entry_point;
      {
        NoSafepointVerifier nsv;
        if (JvmtiExport::can_post_interpreter_events() && thread->is_interp_only_mode()) {
          entry_point = method->interpreter_entry();
        } else {
          entry_point = method->from_interpreted_entry();
          // JVMCI alternative target：改走 adapter()->get_i2c_entry()
        }
      }
      StubRoutines::call_stub()(
        (address)&link, result_val_address, result_type,
        method(), entry_point, parameter_address,
        args->size_of_parameters(), CHECK);
      result = link.result();
      if (oop_result_flag) {
        thread->set_vm_result_oop(result->get_oop());
      }
    }
  }

  if (oop_result_flag) {
    result->set_oop(thread->vm_result_oop());
    thread->set_vm_result_oop(nullptr);
  }
}
```

按源码执行顺序拆开看，每一段都有明确的约束：

### Preconditions and Short Circuits

- **不能处于 safepoint**：`call_helper` 自身 assert 不在 safepoint。VMThread 在全局安全点期间不能调用 Java，否则线程自己停在 safepoint 阻塞协议里又去等 Java 代码，必然死锁。
- **不能处于 `NoHandleMark` 作用域**：`no_handle_mark_active()` 为真表示嵌套的 `NoHandleMark` 正在生效；进入 Java 前必须允许在出口边界构造 `HandleMark`，清理本次调用的临时句柄。
- **空方法直接返回**：`method->is_empty_method()` 只在字节码仅为 `return` 时判定；要求 `result->get_type() == T_VOID`，直接跳进 Java 又立刻返回没有意义。JVMCI 有 `alternative_target` 时例外，因为它要运行目标 nmethod 而不只是原方法字节码。
- **类不必已初始化但必须已 linked**：assert 要求 `holder->is_linked()`，因为方法重写/入口地址已确定；但不要求 `is_initialized()`，否则 `Thread.start` 在类初始化期间调用 `Thread.run` 就会自锁。类初始化由调用方按 JVM 规范显式触发。
- **`compile_if_required`**：检查 `must_be_compiled(method)`（主要是 `-Xcomp` 压力模式），满足则同步请求 `CompileBroker::compile_method`；如果已处于编译器线程或类未初始化则直接跳过。普通分层的调用不会等编译完成，未编译就走解释执行。
- **栈溢出预检**：`reguard_stack_if_needed()` 重新启用 VM 入口可能屏蔽的 yellow/reserved 保护区；`stack_shadow_pages_available()` 用当前 sp 检查目标方法声明的最大栈深度是否会撞上保护区，若不足就在 C++ 侧构造预初始化 `StackOverflowError` 并抛出，`map_stack_shadow_pages()` 负责触页以让内核完成栈映射（例如 macOS 等需要显式触页的平台）。

### Entry Point Selection and JVMCI

`NoSafepointVerifier` 保护 entry_point 计算与 `interp_only` 状态之间不被插入 safepoint。这里的判断顺序非常关键：

```cpp
if (JvmtiExport::can_post_interpreter_events() && thread->is_interp_only_mode()) {
  entry_point = method->interpreter_entry();       // 强制 i2i
} else {
  entry_point = method->from_interpreted_entry();  // i2i 或 i2c
}
```

- **JVMTI 强制解释模式**：`set_interp_only_mode()` 通过 handshake 切换到 interp-only；只有这种模式下才走 `_i2i_entry`，即使方法已有 nmethod 也强制解释执行，让 JVMTI 的 SingleStep、Breakpoint、MethodEntry 等事件在解释器里触发。
- **普通模式走 `from_interpreted_entry()`**：源码注释解释得很清楚——call_stub 自身按解释器风格搭栈，因此直接调用从解释器进入方法的入口；如果方法已有编译代码（`_from_interpreted_entry` 已被 `Method::set_code()` 改成 `get_i2c_entry()`），这个入口就是 i2c 适配器，它把 call_stub 搭出的“解释器式参数布局”转成编译器期望的寄存器/栈布局，再跳 `verified_entry_point()`。这样同一个入口既支持解释执行，也自动升级到编译执行。
- **JVMCI 备用目标**：如果 `args->alternative_target()` 非空，`call_helper` 在 `JavaCallWrapper` 构造、线程已切到 `_thread_in_Java` 之后才从 `HotSpotNmethod` 取 `entryPoint`；如果非空，`thread->set_jvmci_alternate_call_target(verified_entry_point)` 并强制 `entry_point = method->adapter()->get_i2c_entry()`。延后解引用是为了防止 nmethod 并发 sweep 导致悬空。

### Calling the Generated Stub

`StubRoutines::call_stub()` 返回 `CallStub` 函数指针；`call_helper` 传入的八个实参一一对应：

| 参数 | 实际值 | 用途 |
| :-- | :-- | :-- |
| `link` | `(address)&link` | 指向 C++ 栈上的 `JavaCallWrapper`，存进 entry frame 供 GC/JVMTI/回溯找到包装对象 |
| `result` | `result->get_value_addr()` | `JavaValue` 内部联合体地址，stub 返回值写到这里 |
| `result_type` | `runtime_type_from(result)` | 机器回传类别：`T_INT/T_LONG/T_FLOAT/T_DOUBLE/T_OBJECT` |
| `method` | `method()` | `Method*`，stub 存入线程寄存器 rbx 等，供入口与栈回溯使用 |
| `entry_point` | i2i / i2c 入口 | stub 直接 `call` 的目标 |
| `parameters` | `args->parameters()` | 已解析成 raw oop 的 `intptr_t*` 参数向量 |
| `size_of_parameters` | `args->size_of_parameters()` | 参数槽数量，stub 据此决定 push 多少次 |
| `THREAD` | 当前 `JavaThread*` | 存入线程寄存器，校验与异常处理用 |

`result_val_address` 特意在 `call_stub` 调用前提升为局部变量，源码注释说如果放进 call_stub 的实参表达式里，C2 优化器会生成错误代码——这是 HotSpot 遗留的编译器/ABI 级坑，别在重构时“顺手简化”。

## call_stub: Generated Assembly Contract

### Generation and Initialization

`call_stub` 不是 C++ 函数，而是启动早期生成并放进 CodeCache `BufferBlob` 的机器码。JVM 初始化顺序中：

```text
Threads::create_vm
  └─ init_globals()
       ├─ initial_stubs_init()       // StubRoutines::initialize_initial_stubs()
       │    └─ StubGenerator::generate_initial_stubs()
       │         ├─ _forward_exception_entry = generate_forward_exception()
       │         ├─ _call_stub_entry = generate_call_stub(_call_stub_return_address)
       │         └─ _catch_exception_entry = generate_catch_exception()
       ├─ universe_init()
       ├─ ...
       └─ final_stubs_init()
```

x86_64 的 `generate_initial_stubs()` 先调用 `generate_call_stub(StubRoutines::_call_stub_return_address)`，后生成 `generate_catch_exception()`。后者代码里 assert `_call_stub_return_address != nullptr`，并直接 `jmp` 到该返回地址。也就是说 **call_stub 的“调用 Java 后第一条指令”地址被单独暴露给异常路径**，这是正常返回与异常返回共享尾声的桥梁。

`StubRoutines` 声明：

```cpp
typedef void (*CallStub)(
  address   link,
  intptr_t* result,
  int       result_type,   // BasicType on 4 bytes
  Method*   method,
  address   entry_point,
  intptr_t* parameters,
  int       size_of_parameters,
  TRAPS
);

static CallStub call_stub() {
  return CAST_TO_FN_PTR(CallStub, _call_stub_entry);
}
```

`CAST_TO_FN_PTR` 简化为 `reinterpret_cast<CallStub>(value)`：把生成代码的首地址转成 C++ 函数指针类型，从而让 `call_helper` 能像普通函数一样调用 `_call_stub_entry`。

### What the Stub Does on x86_64

不同 CPU 架构各有 `generate_call_stub`（x86、aarch64、riscv 等），但契约相同。x86_64 版本按顺序做：

```text
enter()                                      // push rbp; mov rbp, rsp
sub rsp, (-rsp_after_call_off * wordSize)    // 分配 entry frame 固定槽
保存 C 参数到 rbp 负偏移槽：call_wrapper/result/result_type/method/entry_point/...
保存调用者寄存器：rbx, r12, r13, r14, r15（Win64 另存 rdi/rsi/xmm，Linux 另存 mxcsr）
mov r15_thread, thread; reinit_heapbase()    // 装载当前 JavaThread 与堆基址
DEBUG assert 线程无 pending exception
循环 size_of_parameters 次：
    rax = *parameters++; push rax            // 逐个把 JavaCallArguments 向量压栈
mov rbx, method
mov c_rarg1, entry_point
mov r13, rsp                                 // sender_sp：Java 被调帧看参数用
call c_rarg1                                 // 调用 i2i / i2c 入口
_call_stub_return_address:
按 result_type 写 result：
    T_OBJECT/T_LONG -> movq [result], rax
    T_FLOAT         -> movflt [result], xmm0
    T_DOUBLE        -> movdbl [result], xmm0
    其它            -> movl [result], eax
lea rsp, rsp_after_call                      // 一次性弹出所有实参
pop_cont_fastpath()
恢复 rbx/r12-r15/xmm/mxcsr/rbp
vzeroupper; ret
```

两个容易漏掉的平台细节：

- **Linux vs Win64 偏移不同**：`stubGenerator_x86_64.cpp` 里用 `#ifdef _WIN64` 定义两套 `call_wrapper_off`、`result_off`、`method_off`、`entry_point_off`、`parameters_off`、`parameter_size_off`、`thread_off`、`rsp_after_call_off` 等常量，并与 `frame::entry_frame_after_call_words`、`frame::entry_frame_call_wrapper_offset` 做编译期 assert。Windows 的 C 调用约定把前四个参数放寄存器、其余在栈上，还要求额外保存 xmm6–xmm15 与 rdi/rsi；SysV 全用寄存器传前六个参数，只保存 callee-saved 整数与 mxcsr（仅在非默认舍入时）。
- **`pop_cont_fastpath()`**：`JavaThread::_cont_fastpath` 记录最老的已知解释器/call_stub/upcall_stub/native_wrapper 帧的 sp；call_stub 返回时执行 `pop_cont_fastpath()`，当 `rsp >= _cont_fastpath`（已越过记录边界）就把该字段清零，维护 continuation 栈边界不变量，避免返回 VM 后残留过期的 fastpath 记录。

![JavaCalls 栈布局](./img/javacall-stack-layout-sketch.svg)

<p style="text-align: center;">图 3. JavaCalls 栈布局：读法是从上到下看 C++ 调用者栈、call_stub 保存区、CallStub 参数槽、Java 实参区、entry frame 边界与 Java 被调帧，再对照右侧四个提示理解 GC 扫描、结果回填与参数约定的来源。</p>

### Why the Stack Layout Matters

`call_stub` 建出的不是普通 Java 帧，而是一个 **entry frame**：

- 它的 `rbp` 上保存着 `call_wrapper` 指针（传给 stub 的 `link`），位置与 `frame::entry_frame_call_wrapper_offset()` 一致；`frame::entry_frame_call_wrapper()` 会从帧指针加上这个偏移取回 `JavaCallWrapper*`。
- 真正的 Java 被调帧从 pushed parameters 之后开始；`sender_sp` 指向实参区起点（`r13` 保存），所以被调方法、i2c 适配器和栈遍历器能从正确位置找到第一个参数。
- 返回时不能用普通调用者清理的 `ret` 姿势：SysV 下调用者按寄存器传参，而 Java 调用把实参放在栈上，所以 `call_stub` 先用 `lea rsp, rsp_after_call` 撤销整个实参区与参数槽，再恢复 callee-saved 寄存器。被调方法若从编译代码退回解释器/适配器，则按 Java 约定由 callee/适配器维护参数弹出。
- entry frame 不参与 Java 异常处理表的 `handler` 查找，但它提供 `JavaCallWrapper*` 与 `_call_stub_return_address`，使异常可以跨着边界回到 C++。

## JavaCallWrapper: Handles, Anchor, and GC Safety

![JavaCallWrapper 与线程状态/GC 安全](./img/javacall-wrapper-anchor-sketch.svg)

<p style="text-align: center;">图 4. JavaCallWrapper 生命周期：读法是从左到右看构造前的 VM 状态、包装期间的句柄块 H0→H1 与锚点 A0→clear→恢复、Java 执行时的 GC 根归属，以及底部五条顺序约束的因果。</p>

`JavaCallWrapper` 的完整代码不算长，但每行注释都是设计理由。构造与析构如下：

```cpp
JavaCallWrapper::JavaCallWrapper(const methodHandle& callee_method,
                                 Handle receiver, JavaValue* result, TRAPS) {
  JavaThread* thread = THREAD;
  guarantee(thread->is_Java_thread(), "crucial check - the VM thread cannot and must not escape to Java code");
  assert(!thread->owns_locks(), "must release all locks when leaving VM");
  guarantee(thread->can_call_java(), "cannot make java calls from the native compiler");
  _result = result;

  // 1. 新句柄块必须在切状态前分配：allocate_block 可能阻塞/触发 safepoint
  JNIHandleBlock* new_handles = JNIHandleBlock::allocate_block(thread);
  // 2. native 调用进入时不应带异常
  thread->clear_pending_exception();
  // 3. 正式进入 Java
  ThreadStateTransition::transition_from_vm(thread, _thread_in_Java, true /* check_asyncs */);

  // 4. 切换后才能安全写 wrapper 的 oop 字段
  _callee_method = callee_method();
  _receiver = receiver();
  _thread = thread;
  _handles = _thread->active_handles();  // 保存旧句柄块 H0
  _anchor.copy(_thread->frame_anchor()); // 保存旧锚点 A0
  _thread->frame_anchor()->clear();      // Java 执行期间 anchor 置空
  _thread->set_active_handles(new_handles); // 安装新句柄块 H1
}
```

析构严格按镜像顺序恢复：

```cpp
JavaCallWrapper::~JavaCallWrapper() {
  assert(_thread == JavaThread::current(), "must still be the same thread");
  JNIHandleBlock* _old_handles = _thread->active_handles(); // H1（Java 调用期间用过的）
  _thread->set_active_handles(_handles);                    // 恢复 H0
  _thread->frame_anchor()->zap();                           // 清掉 Java 期间的 anchor
  ThreadStateTransition::transition_from_java(_thread, _thread_in_vm);
  _thread->frame_anchor()->copy(&_anchor);                  // 恢复旧锚点 A0
  JNIHandleBlock::release_block(_old_handles, _thread);     // 此时已在 VM 内，才允许阻塞
  if (_thread->has_pending_exception() && _thread->has_last_Java_frame()) {
    StackWatermarkSet::after_unwind(_thread);
  }
}
```

逐条解释为什么顺序不能换：

1. **为什么 `is_Java_thread` 与 `!owns_locks` 是硬约束**：`NonJavaThread`（包括 `VMThread`）没有 Java 栈与 `_threadObj`，不能执行 Java；持有 VM 内部 `Mutex` 进 Java 后，Java 线程可能因 safepoint、monitor 竞争或异常路径反过来等该锁，形成死锁。`can_call_java()` 还排除了不能调用 Java 的 native 编译器线程。
2. **为什么先分配 H1 再切状态**：`JNIHandleBlock::allocate_block(thread)` 需要从空闲块池或堆分配，可能进 safepoint 被暂停。此时线程仍在 `_thread_in_vm`，VMThread 知道它在 VM 内；若先切到 `_thread_in_Java` 再分配，安全点会把它当作“正在执行 Java”，试图遍历尚未建立的 Java 栈和尚未安装的句柄区。
3. **为什么旧句柄块 H0 仍要被扫描**：H1 是留给被调 Java 的新局部引用块，安装到 `JavaThread::_active_handles`；H0 被存进 `JavaCallWrapper::_handles`，不再挂在 thread 上，但其中可能仍有外层调用创建的局部引用（例如 JNI 回调前压入的对象）。所以 `JavaCallWrapper::oops_do` 必须扫描 `_receiver` 与 `handles()`（即 H0），否则这些引用会在 GC 中被漏掉。
4. **为什么 `_receiver` 在 transition 之后才赋值**：构造函数前面已经 `transition_from_vm`，而 `transition_from_vm` 里可能因 `process_if_requested` 阻塞；在切状态之前 wrapper 还没有 entry frame 保护，GC 也扫不到它；切完再保存 `_callee_method/_receiver/_anchor` 才能保证写入时机与栈扫描视图一致。
5. **为什么析构先 `transition_from_java` 再 `release_block`**：`release_block` 会把 H1 归还空闲链或释放，可能阻塞并触发 safepoint；如果此时线程还是 `_thread_in_Java`，VMThread 会看到 `active_handles` 仍指向已归还/半归还的 H1，而线程已声称回到 VM，状态与根集合不一致。因此先恢复 H0、切回 `_thread_in_vm`、恢复 A0，最后在 VM 内释放 H1。
6. **为什么 anchor 要保存/清空/恢复**：`JavaFrameAnchor` 记录“线程离开 Java 进入 VM/native 时最后一个 Java 帧的 sp/fp/pc”。VM → Java 调用期间线程正在 Java 里执行，此时 anchor 必须为空（`clear()`），由 entry frame 标记这次调用边界；从 Java 返回后，恢复旧的 A0，给 profiler/GC 一个合法的 `last_Java_sp`。`JavaFrameAnchor` 的注释写得很硬：只要 `_last_Java_sp != nullptr`，其余字段必须有效；`zap()` 只把 `_last_Java_sp` 置空，用于明确标记“没有任何锚点”。
7. **为什么析构要查 `StackWatermarkSet::after_unwind`**：如果 Java 异常一路展开穿过 call_stub 回到 C++，栈水位屏障可能还挂着延迟的展开请求；在恢复 anchor 之后、释放句柄前把 `after_unwind` 跑掉，才能保证栈上 watermark 状态与已展开的帧一致。

`JavaCallWrapper::is_first_frame()` 判断 `_anchor.last_Java_sp() == nullptr`：这表示本次 VM→Java 调用之前没有更早的 Java 帧（比如启动时调用 `main`），profile/栈遍历在 entry frame 之后应当直接回到 native C++ 帧，而不是继续找不存在的 Java sender。

## Entry Points: i2i, i2c, c2i, and Method Transitions

理解 `call_helper` 的入口选择，需要把 Method 上的四个入口地址摆在一起：

| 入口 | 字段/来源 | 从哪来、到哪去 | 何时被谁调用 |
| :-- | :-- | :-- | :-- |
| `_i2i_entry` | `Method::interpreter_entry()` | 解释器 → 解释器；模板解释器 normal entry 建解释器帧 | 未编译方法、JVMTI interp-only、被解释器 call 时 |
| `i2c_entry` | `_adapter->get_i2c_entry()` | 解释器式入参 → 编译代码；移动/重排参数到 C2 约定后跳 verified entry | 已编译方法由解释器或 `call_stub` 进入时 |
| `c2i_entry` | `_adapter->get_c2i_entry()` | 编译代码 → 解释器；把编译帧的寄存器参数转成解释器入口布局 | 编译代码调用未编译/被反优化方法时 |
| `_from_interpreted_entry` | `Method` 缓存字段 | 解释器风格调用方应当跳的“下一跳” | 解释器 `jump_from_interpreted`、`call_stub` 普通路径 |
| `_from_compiled_entry` | `Method` 缓存字段 | 编译代码调用方的目标（通常是 verified entry 或 c2i） | 编译代码 `call` 指令通过 inline cache 调用 |
| `from_interpreted_entry()` | 原子读取 `_from_interpreted_entry` | 等于 `_i2i_entry` 或 i2c 入口 | `call_helper` 普通路径读取 |

`Method::set_code()` 在安装 nmethod 时更新这两个缓存入口，顺序是关键：

```cpp
void Method::set_code(const methodHandle& mh, nmethod *code) {
  mh->_code = code;                                // 1. 先让方法拥有代码
  if (comp_level > mh->highest_comp_level()) {
    mh->set_highest_comp_level(comp_level);
  }
  OrderAccess::storestore();
  mh->_from_compiled_entry = code->verified_entry_point();  // 2. 编译入口可见
  OrderAccess::storestore();
  if (!mh->is_method_handle_intrinsic()) {
    // 普通方法：解释器现在可以跳到 i2c adapter -> _from_compiled_entry
    mh->_from_interpreted_entry = mh->get_i2c_entry();
  }
}
```

注释说得直白：“These writes must happen in this order, because the interpreter will directly jump to from_interpreted_entry which jumps to an i2c adapter which jumps to _from_compiled_entry.” 如果先发布 `_from_interpreted_entry = i2c_entry`，再写 `_from_compiled_entry`，并发线程可能先通过 i2c 到达一个还没指向 verified entry 的旧目标，甚至调用到半初始化代码。

两个方向解释：

- **i2c（interpreter → compiled）**：输入方按解释器约定准备参数（参数在栈上、`sender_sp` 指向首参），i2c 适配器负责把参数搬进 C1/C2 编译代码要求的寄存器与栈槽，然后跳到 `verified_entry_point`。`call_stub` 正是按解释器式入口搭栈，所以调用已编译方法时复用 i2c 适配器，不需要另写一套“从 C++ 到 C2”的专用 stub。
- **c2i（compiled → interpreter）**：编译代码调用一个尚未编译（或已被 `make_not_used` 去优化）的方法时，inline cache 被改写为 c2i 入口；它把当前编译帧里的实参转成解释器期望的布局，再跳到 `_i2i_entry`，所以解释器栈上能看到完整参数。c2i 反向适配器与 i2c 共享 `Method::adapter()` 生成的 `AdapterBlob`。

另外两类特殊情况：

- **method handle intrinsic**：签名多态方法由 JVM 特殊处理，`set_code()` 不把 `_from_interpreted_entry` 改成普通 i2c，避免破坏 `invokeExact`/`invoke` 的 intrinsic 路径。
- **continuation native intrinsic**：`Continuation.enterSpecial` / `doYield` 的 `_i2i_entry` 被设成 `ContinuationEntry::interpreted_entry()`（enter）或 i2c 入口（yield），且只在解释执行路径下用；`from_interpreted_entry` 最后用 `Atomic::release_store` 改到 i2c 入口，避免被其他线程提前看到。

## Return Values and Pending Exceptions

![JavaCalls 返回与异常路径](./img/javacall-return-exception-sketch.svg)

<p style="text-align: center;">图 5. JavaCalls 返回与异常：读法是从上到下看正常返回时 call_stub 如何按 result_type 写结果、异常时栈展开如何落到 catch_exception_entry 并转成 pending exception，再看 forward_exception 的差异与各层看到的信号。</p>

### Normal Return

调用 Java 后 `call_stub` 从 `call entry_point` 返回到 `_call_stub_return_address`，此时结果在硬件返回寄存器里：

- `rax`：`T_INT`、`T_LONG`、`T_OBJECT`（以及未显式区分的引用）；
- `xmm0`：`T_FLOAT`、`T_DOUBLE`。

stub 用 `result_type` 分支写入 `result` 指针：

```text
T_OBJECT/T_LONG -> movq [result], rax
T_FLOAT         -> movflt [result], xmm0
T_DOUBLE        -> movdbl [result], xmm0
其它(T_INT)     -> movl [result], eax
```

然后撤销实参区、恢复寄存器并 `ret`。回到 C++ 后 `call_helper` 先 `result = link.result()`，再对引用结果做 `thread->set_vm_result_oop(result->get_oop())`；退出 `JavaCallWrapper` 作用域析构后，再把 `vm_result_oop` 回填到 `result` 并置空。这样 GC 在析构期间也能把即将返回的 oop 当作强根。

### Exception Return: catch_exception_entry

Java 方法抛出的异常先在被调 Java 帧内查异常表。若没有任何 handler，异常展开到 call_stub 的 entry frame：

1. 展开/返回路径调用 `SharedRuntime::exception_handler_for_return_address` 查询当前返回地址对应的 handler；entry frame 不是 Java 方法帧，没有 Java handler，于是返回 `StubRoutines::_catch_exception_entry`。
2. `catch_exception_entry` 约定 `rax = exception oop`，执行：
   - `Thread::_pending_exception = rax`；
   - 写入 `Thread::_exception_file` 与 `Thread::_exception_line`（源码里填的是 `catch_exception` 生成代码所在文件/行，供调试断言错误信息使用）；
   - `jmp StubRoutines::_call_stub_return_address`。
3. 程序回到 call_stub 的返回点，按原 `result_type` 写回的内容此时无意义（`rax` 是异常 oop，却可能被当 T_INT 写入 result 低 32 位），但立刻恢复栈并返回 `call_helper`；调用方 `CHECK` 宏检查到 pending exception，忽略 result 并向上传播。
4. `call_helper` 退出 `JavaCallWrapper` 作用域时，析构按前面顺序恢复句柄/状态/anchor；若检测到 `has_pending_exception() && has_last_Java_frame()`，调 `StackWatermarkSet::after_unwind(thread)` 补偿异常展开期间未处理的栈水位屏障。
5. 最终 C++ 调用者看到 `Thread::_pending_exception != nullptr`；`CHECK` / `CHECK_NH` 会在宏展开处提前 return 并传递异常。

### Another Path: forward_exception_entry

`forward_exception_entry` 与 `catch_exception_entry` 常被混为一谈，但触发场景不同：

- **`catch_exception_entry`**：Java 异常**穿出 VM→Java 调用边界**（或被 call_stub 捕获），把异常变成 C++ 侧 `pending_exception`，让 JavaCalls 返回。
- **`forward_exception_entry`**：Java 代码调用**运行时/native 桩**（例如 `JRT_ENTRY` 的 C++ 函数）返回时，`Thread::_pending_exception` 已有异常；这类桩不返回 C++ 调用者，而是要把异常重新抛回 Java 调用者的异常表。它调用 `SharedRuntime::exception_handler_for_return_address(thread, pc)` 找到 handler，弹出返回地址作为 `rdx`（throwing pc），清空 `_pending_exception`，置 `rax = exception oop`、`rbx = handler`，`jmp rbx` 进入 Java handler。

这也是为什么 [JNI](/docs/CS/Java/JDK/Basic/JNI.md) 下 `Call*Method` 抛异常时，JNI 调用本身能正常返回一个默认值，而 C 代码必须紧接着用 `ExceptionCheck` / `ExceptionOccurred` 才能看到异常：从 JNI_ENTRY 到 JavaCalls 的边界在 `call_helper` 里已经被 `CHECK` 截成 pending exception，只是没有 C++ `return` 给 Java 调用方。

## Common Call Sites and Patterns

| 场景 | 源码入口 | 走的 JavaCalls API | 说明 |
| :-- | :-- | :-- | :-- |
| 启动 `main` | java launcher → `JNIEnv->CallStaticVoidMethod` | `jni_invoke_static → JavaCalls::call` | launcher 自己也是 native 程序，走 JNI 反射调用 `main(String[])` |
| 新线程执行 `Thread.run` | `JVM_StartThread` 的 `thread_entry` | `JavaCalls::call_virtual` | 通过 `Thread_klass` 解析 run，receiver 是 `threadObj()`；见 [Thread](/docs/CS/Java/JDK/JVM/Thread.md) |
| 类初始化 `<clinit>` | `InstanceKlass::call_class_initializer` | `JavaCalls::call`（`methodHandle` 直调） | 旁路记录 `ThreadInClassInitializer`，`result` 为 `T_VOID` |
| 构造新对象 | `JavaCalls::construct_new_instance` | `call_special(<init>)` | 先 `klass->initialize()`、`allocate_instance_handle()`，再 `set_receiver(obj)` 后调用 `<init>` |
| JNI `NewObject` | `jni_NewObject*` | `jni_invoke_nonstatic → JavaCalls::call` | JNI 自己先 `InstanceKlass::allocate_instance`，再以 `JNI_NONVIRTUAL` 调 `<init>`，不经过 `construct_new_instance` |
| 反射 / MethodHandle | `MethodHandles` / `MethodAccessor` 的 native 部分（JVM 内部） | `JavaCalls` 或直接链接调用 | 框架按实际解析的 `Method*` 选择入口；代理生成后多走 `invoke` intrinsic/编译路径 |
| JVMTI 回调 | JVMTI 调用 Java 回调 | 按回调签名走 `JavaCalls` | JVMTI 事件回调需要进入 Java 时同样需要 entry frame 和句柄块 |

注意 `InstanceKlass::call_class_initializer` 调用的 `h_method` 可能为空（没有 `<clinit>` 或初始化器标志非法）；只有非空才调用。`ThreadInClassInitializer` 负责在 `JavaThread` 上标记正在初始化的类，热循环里递归触发同一类会直接使用进行中状态而不是再次调用 JavaCalls。

## Observability and Troubleshooting

`JavaCalls` 本身没有专门的 `TraceJavaCalls` 产品 flag，排查时更常用的抓手是：

- **`-XX:+CheckJNICalls`**：打开 `JavaCallArguments::verify` 的参数/签名一致性检查，能提前把“Handle 没解析成 oop”“参数个数不对”“返回类型不匹配”等 JNI/JavaCalls 误用变成明确的 guarantee 错误。
- **`-Xlog:stubs=info`**：启动时打印 `StubRoutines (initial stubs)` 等 BufferBlob 的地址范围与使用大小；确认 call_stub/catch_exception/forward_exception 已生成。
- **`-XX:+PrintStubCode`（debug 构建）**：打印生成 stub 的反汇编，用于核对 call_stub 的偏移、寄存器保存和返回地址。
- **`jstack` / `jcmd Thread.print`**：不会把 call_stub entry frame 显示成普通 Java 帧；Java 栈顶部会停在真实 Java 方法，下面由 VM 帧继续到 native 调用者。若看到 Java 帧下面直接消失一片调用者，往往是 VM→Java 入口边界，不是栈损坏。
- **`-Xlog:os+thread=debug`**：结合线程创建退出日志定位是哪个线程在发起 VM→Java 调用。

常见断言与处理方式：

| 现象 | 源码约束 | 原因与处理 |
| :-- | :-- | :-- |
| `call to Java code during VM operation` | `assert(!SafepointSynchronize::is_at_safepoint())` | VM_Operation 正在全局 safepoint 中执行，不能再调 Java；把 Java 调用移到 safepoint 外，或拆成请求由 Java 线程执行 |
| `must release all locks when leaving VM` | `assert(!thread->owns_locks())` | 调用 Java 前没释放 VM 内部 `Mutex`；在 `JavaCalls::call*` 前用 `MutexUnlocker`/缩小锁作用域，否则 Java 阻塞或 safepoint 会死锁 |
| `cannot call out to Java here` | `assert(!handle_area()->no_handle_mark_active())` | 当前处在禁止 `HandleMark` 的区间；`NoHandleMark` 作用域内不能调 Java |
| `StackOverflowError` 直接在调用点抛出 | `stack_shadow_pages_available` 失败 | 不是 Java 栈溢出，而是 VM 预留 shadow zone 不足；检查 `-Xss`、深递归或 VM 线程栈大小 |
| 参数/返回值离谱或 VM crash | `JavaCallArguments::parameters()` 未解析 oop / `result_type` 错 | 检查是否绕过 `JavaCalls` 的语义 API 手写参数向量，或把 `BasicType` 直接当 `CallStub` 的 `result_type`；打开 `CheckJNICalls` 复现 |

## Summary

- **方向先厘清**：Java→VM 运行时调用走 JRT/JVM_ENTRY；Java→Native 走 native wrapper；VM→Java 与 JNI `Call*Method` 都汇入 `JavaCalls`。
- **参数与结果**：`JavaCallArguments` 先保存 Handle/jobject 间接引用与类型状态，`parameters()` 统一解析成 raw oop 向量；`JavaValue` 保留逻辑类型，`runtime_type_from` 映射成 `CallStub` 的机器回传类别。
- **统一收口 `call_helper`**：检查 safepoint / `HandleMark` / 空方法 / linked，按需强制编译，预备栈 shadow page，构造 `JavaCallWrapper`，在 `NoSafepointVerifier` 下选 i2i 或 i2c 入口，调用 `StubRoutines::call_stub()`。
- **`call_stub` 是生成代码**：启动 `initial_stubs_init()` 生成，搭 entry frame、保存 callee-saved 寄存器、push Java 参数、`call entry_point`，按 `result_type` 写回结果并恢复寄存器；`call_wrapper` 槽指向 `JavaCallWrapper`，是 GC/JVMTI 找回包装对象的入口。
- **`JavaCallWrapper` 管四件事**：状态 `vm ↔ Java`、句柄块 `H0 ↔ H1`、锚点 `A0 ↔ clear`、以及 pending exception 与 `StackWatermarkSet::after_unwind`；分配 H1 放在切状态前，释放 H1 放在切回 VM 后。
- **异常的两条路**：`catch_exception_entry` 把穿出 call_stub 的 Java 异常变成 `Thread::_pending_exception`；`forward_exception_entry` 把运行时桩返回时的 pending exception 转发回 Java 异常表。
- **保护返回值与栈**：引用型结果必须经 `vm_result_oop` 跨过 wrapper 析构；entry frame 的 `call_wrapper` 偏移与 `frame` 常量由编译期 assert 保证一致。

## Links

- [JVM](/docs/CS/Java/JDK/JVM/JVM.md)
- [Thread](/docs/CS/Java/JDK/JVM/Thread.md)
- [frame](/docs/CS/Java/JDK/JVM/frame.md)
- [Stack](/docs/CS/Java/JDK/JVM/Stack.md)
- [Handles](/docs/CS/Java/JDK/JVM/Handles.md)
- [start](/docs/CS/Java/JDK/JVM/start.md)

## References

1. [OpenJDK HotSpot Runtime Overview](https://openjdk.org/groups/hotspot/docs/RuntimeOverview.html)
2. [JNI Specification](https://docs.oracle.com/en/java/javase/25/docs/specs/jni/index.html)
3. [JVM 内部运行线程介绍](https://ifeve.com/jvm-thread/)