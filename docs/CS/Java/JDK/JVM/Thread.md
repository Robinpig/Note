## Introduction

**HotSpot 里的“线程”不是单一对象，而是三层表示的组合**：操作系统里的 pthread、HotSpot 堆外分配的 C++ `Thread/JavaThread` 对象、以及 Java 堆上 `java.lang.Thread` 实例。三者生命周期不同、可见范围不同，却必须时刻保持对应关系——GC 要能找到线程栈和句柄区，安全点要能判断线程是否停稳，`Thread.currentThread()` 要能拿到 Java 对象，`jstack` 与 JVMTI 要能枚举并暂停线程。

理解这条主线，可以避免几类常见混淆：

- **`java.lang.Thread` 只是门面**：它保存名字、优先级、daemon、`threadStatus` 和 `eetop`；真正决定线程怎么跑、怎么阻塞、怎么退出的，是 C++ 侧 `JavaThread` 的状态机和入口函数。
- **`OSThread` 不是 Java 线程状态机**：JDK 25 的 `OSThread::_state` 只剩平台侧提示用途，源码注释直言它是 legacy code；安全点判断看的是 `JavaThreadState` 与栈锚点，不是 `INITIALIZED/RUNNABLE/SLEEPING`。
- **系统线程不都是 C++ 私有线程**：`ServiceThread`、`CompilerThread`、`NotificationThread` 都是 `JavaThread` 子类，有 `java.lang.Thread` 对象；而 `VMThread`、`WatcherThread`、GC worker 走 `NonJavaThread` 分支，根本不持有 Java 栈。
- **虚拟线程不新增 `Thread` 子类**：JDK 25 中虚拟线程是堆上的 `VirtualThread` 对象加 continuation，挂载到既有 `JavaThread`（carrier）上运行；carrier 用 `_vthread` 指向当前挂载者。

整篇按“对象长什么样 → 线程怎么生、怎么跑、怎么死 → 状态怎么切 → 家族里有哪些线程 → 并发枚举如何不踩空”的顺序推进。安全点与 handshake 的协议细节放在 [Safepoint](/docs/CS/Java/JDK/JVM/Safepoint.md)；句柄区与 JNI 引用块放在 [Handles](/docs/CS/Java/JDK/JVM/Handles.md)；栈帧与栈遍历放在 [Stack](/docs/CS/Java/JDK/JVM/Stack.md) 和 [frame](/docs/CS/Java/JDK/JVM/frame.md)。

## Version Baseline

> [!NOTE]
> 本篇锚定 **jdk-25.0.5-ga**，以下结论都在该 tag 源码中核对过：
> - **两条直接分支**：`class Thread : public ThreadShadow`，只允许 `JavaThread` 与 `NonJavaThread` 两条直接继承线；`NamedThread`、`WatcherThread` 属于 `NonJavaThread` 分支。
> - **`OSThread::_state` 降级为提示**：平台线程状态枚举仍存在，但注释标明 legacy；`park`/`sleep` 事件不在 `OSThread` 上，而是 `Thread::_ParkEvent`、`JavaThread::_parker`、`JavaThread::_SleepEvent`。
> - **Java 线程引用统一用 `OopHandle`**：`_threadObj`、`_vthread`、`_jvmti_vthread`、`_scopedValueCache` 都放进 `JavaThread::_thread_oop_storage`；线程析构时调用 `add_oop_handles_for_release()`，由 `ServiceThread` 延后释放。
> - **线程表采用 SMR**：`ThreadsList` 是不可变快照，`ThreadsSMRSupport` 维护 `_java_thread_list` 与延迟删除；`ThreadsListHandle` 通过线程私有 hazard pointer 保护目标线程对象不被提前释放。
> - **服务线程职责重排**：空闲 monitor 回收由 `MonitorDeflationThread` 负责；表清理、OopStorage 清理、待释放 OopHandle 与 JVMTI 延迟事件由 `ServiceThread` 循环处理；低内存检测、GC/DCmd 通知由 `NotificationThread` 负责。
> - **周期安全点默认关闭**：`GuaranteedSafepointInterval` 默认 `0`；`WatcherThread` 只负责注册的 `PeriodicTask`，不再承担旧式“周期 safepoint 清理”的主叙事。
> - **Suspend 走 handshake**：`JavaThread::suspend()` 通过 `HandshakeState::suspend()` / `SuspendThreadHandshake` 或 `ThreadSelfSuspensionHandshake` 完成，不再为挂起单个线程发起全局 safepoint。
>
> 详见 [JVM 版本基线](/docs/CS/Java/JDK/JVM/JVM.md?id=version-baseline)。

## Mental Model: One Thread, Three Faces

把一个平台线程想成“同一个执行流的三张登记照”：

| 层 | C++/Java 表示 | 谁创建/释放 | 主要职责 |
| :-- | :-- | :-- | :-- |
| 内核执行流 | Linux pthread（其他平台为对应 OS 线程） | `pthread_create` / 线程返回退出 | 调度、内核态阻塞、信号投递 |
| 平台句柄 | `OSThread`（Linux 有 `_thread_id`、`_pthread_id`、`startThread_lock`、`caller_sigmask`、`sr` 等） | `os::create_thread` 分配，`os::free_thread` 释放 | 保存 OS 标识与平台同步原语；`osthread()` 从 `Thread` 指向它 |
| HotSpot 对象 | `Thread` / `JavaThread` / `NonJavaThread` | `new` 分配在 C heap；JavaThread 由 `smr_delete` 延迟删除 | 线程状态机、安全点轮询、栈锚点、句柄区、TLB/TLAB、JFR 等 |
| Java 门面 | `java.lang.Thread`（或 `VirtualThread`）oop | Java 构造；与 C++ 对象通过 `eetop` 双向绑定 | 用户可见的名字、优先级、daemon、状态、监视器与 `join` 等待队列 |

![一个线程的三张面孔](./img/thread-three-faces-sketch.svg)

<p style="text-align: center;">图 1. 一个线程的三张面孔：读法是上排看内核线程、OSThread、C++ Thread/JavaThread 与 Java Thread 对象的指针关系，下排看 TLS、全局可见性与 JavaThread 字段分组。</p>

**双向绑定关系**由两处指针完成：

- `java.lang.Thread` 的 `eetop` 字段指向 `JavaThread*`；`JavaThread::_threadObj` 是 `OopHandle`，指向 Java 层线程对象。
- `TLS` 保存当前线程的 `Thread*`：`Thread::_thr_current` 与 `ThreadLocalStorage::set_thread(this)` 在 `initialize_thread_current()` 里一起设置；`Thread::current()` 走 `_thr_current`，`current_or_null_safe()` 在 TLS 已初始化时走 `ThreadLocalStorage::thread()`。
- 全局可见的 JavaThread 列表由 `ThreadsSMRSupport::_java_thread_list` 维护；只有调用过 `Threads::add` 的 JavaThread 才会被 GC、JVMTI 与安全点当作活跃线程。`_on_thread_list` 布尔值记录它是否已进入该列表。

`Thread` 对象必须在所有地方都“足够自描述”，因为很多代码只拿得到一个 `Thread*`：

```cpp
// runtime/thread.hpp（字段按职责归并，非原顺序）
class Thread : public ThreadShadow {
  // 当前线程 TLS（平台以 static THREAD_LOCAL / 线程局部存储实现）
  static THREAD_LOCAL Thread* _thr_current;
  // 安全点轮询值 + 栈水位合并位
  SafepointMechanism::ThreadData _poll_data;
  // GC 每线程数据
  GCThreadLocalData _gc_data;
  // ThreadsList 保护的 hazard pointer（普通 / 嵌套列表 / 嵌套计数）
  ThreadsList* volatile _threads_hazard_ptr;
  ThreadsList* volatile _threads_list_ptr;
  intx _nested_threads_hazard_ptr_cnt;
  // 句柄与元数据
  Arena* _resource_area;
  HandleArea* _handle_area;
  GrowableArray<Metadata*>* _metadata_handles;
  HandleMark* _last_handle_mark;
  // 栈与分配
  address _stack_base;
  size_t _stack_size;
  ThreadLocalAllocBuffer _tlab;
  // 阻塞事件：对象监视器 / JVMTI raw monitor 等用
  ParkEvent* volatile _ParkEvent;
  // ...
};
```

`ThreadShadow` 只放“线程内待处理异常”三元组：`_pending_exception`、`_exception_file`、`_exception_line`，并故意声明一个空虚函数 `unused_initial_virtual()`，保证即使 release 构建没有别的虚函数，基类也有 vtable，编译器不会把 `ThreadShadow` 挪到 `Thread` vtable 之后的偏移。这个看似古怪的虚函数，是为了让汇编与 `VMStructs` 依赖的对象布局稳定。

`JavaThread` 在此基础上增加 Java 世界需要的字段：

- **身份与根**：`_threadObj`、`_vthread`、`_jvmti_vthread`、`_scopedValueCache`（统一 `Thread OopStorage` 强句柄）；`_jni_attach_state`；`_on_thread_list`；`_terminated`。
- **执行与栈**：`_anchor`（`JavaFrameAnchor`，标记最后一个 Java 帧）；`_entry_point`；`JNIEnv _jni_environment`；`_stack_overflow_state`；continuation 相关 `_cont_entry`、`_cont_fastpath`、`_held_monitor_count`、`_jni_monitor_count`。
- **安全点与同步**：`_thread_state`（`JavaThreadState`）；`ThreadSafepointState* _safepoint_state`；`HandshakeState _handshake`；`StackWatermarks _stack_watermarks`；`volatile uint32_t _suspend_flags`。
- **句柄与监视器**：`JNIHandleBlock* _active_handles`、`_free_handle_block`；`_current_pending_monitor`、`_current_waiting_monitor`；`_monitor_owner_id`（膨胀监视器的 owner 标识，通常等于当前 `java.lang.Thread.tid`）。
- **阻塞原语**：`Parker _parker`（`LockSupport.park` 的底层 Parker）；`ParkEvent* _SleepEvent`（`Thread.sleep` 专用，构造时 `ParkEvent::Allocate(this)`）。
- **去优化/JVMTI/JVMCI**：`_deopt_mark`、`_deopt_nmethod`、`_vframe_array_head`、`_jvmti_thread_state`、JVMCI 预留字段等。

> [!TIP]
> `_ParkEvent` 在 `Thread::~Thread()` 中先 `ParkEvent::Release(_ParkEvent)`，再 `Atomic::store(&_ParkEvent, nullptr)`。注释说明：这样信号处理器可以在线程对象已进入析构、无法安全读取 termination 状态时，只检查这个字段是否为空来判断线程已终止。因此它被声明为 `volatile`，且不能被提前释放或忽略置空。

### Virtual Threads Have No Dedicated Thread Subclass

JDK 25 的虚拟线程在 HotSpot 里不表现为 `VirtualJavaThread : public JavaThread`。占主导的载体仍是普通 `JavaThread`（通常来自 ForkJoinPool 的 carrier 线程），区别只是它可能同时携带一个已挂载的虚拟线程：

- `JavaThread::_vthread` 的注释写得很直接：它是 `Thread.currentThread()` 应返回的对象——若挂载了虚拟线程就是虚拟线程，否则就是 `_threadObj`。
- `set_threadOopHandles()` 初始化时让 `_vthread` 与 `_threadObj` 指向同一个平台线程对象；虚拟线程挂载时调 `set_vthread()` 改成堆上的 `VirtualThread`（JDK 25 源码中的 `BoundVirtualThread` 类）。
- `vthread_or_thread()` 先读 `_vthread`，若为空则回退到 `_threadObj`。`_jvmti_vthread` 单独保存 JVMTI 视角的虚拟线程引用，避免与当前挂载对象混淆。

所以读 `jstack` 时看见的 “CarrierThread” 是 `JavaThread`，而大量虚拟线程栈是堆上的 continuation 栈块，不在这个 carrier 的本地栈里。详见 [Loom](/docs/CS/Java/JDK/Loom.md) 与 [VirtualThread](/docs/CS/Java/JDK/Concurrency/VirtualThread.md)。

## Thread Lifecycle: From pthread to Java run()

HotSpot 线程的创建有一个反直觉的顺序：**`os::create_thread()` 返回时线程已经“存在”，但还没开始运行**。子线程跑完平台初始化后会停在 `INITIALIZED` 状态等待父线程；父线程完成对象绑定与全局发布后，才调用 `os::start_thread()` 把它放行。

![从一个 JavaThread 对象到 Java 代码跑起来](./img/thread-lifecycle-flow-sketch.svg)

<p style="text-align: center;">图 2. 线程生命周期：读法是从左到右看创建与 INITIALIZED 握手、发布、call_run/run、thread_main_inner，再看下方 exit/ensure_join/remove/post_run 的退出顺序与三条特殊路径。</p>

### Construction and the INITIALIZED Handshake

以 Linux 为例，`JavaThread` 构造函数先完成 C++ 对象自己的初始化：`_on_thread_list=false`、`_thread_state=_thread_new`、`_terminated=_not_terminated`、`_active_handles=nullptr`、`_free_handle_block=nullptr`、`_suspend_flags=0`、`_handshake(this)`、`_parker()`、`_SleepEvent(ParkEvent::Allocate(this))`；随后 `ThreadSafepointState::create(this)`、`SafepointMechanism::initialize_header(this)`。带入口点的构造函数调用 `os::create_thread(this, thr_type, stack_sz)`；如果入口点是 `CompilerThread::thread_entry`，类型是 `os::compiler_thread`，否则是 `os::java_thread`。

`os::create_thread()` 的 Linux 实现做了两次握手：

1. 创建 `OSThread`，设置栈大小、分离状态、守护属性等，`pthread_create(&tid, &attr, thread_native_entry, thread)`。
2. 父线程在 `startThread_lock` 上等待，直到 `osthread->get_state()` 不再是 `ALLOCATED`。
3. 子线程进入 `thread_native_entry(Thread* thread)` 后先 `record_stack_base_and_size()`（此时还不能假设 `Thread::current()` 已可用），再 `initialize_thread_current()` 把 `_thr_current` 与 TLS 设好；接着设内核 tid、NUMA `lgrp_id`、信号掩码、浮点控制状态，然后在 `startThread_lock` 上把状态置为 `INITIALIZED` 并 `notify_all()`，随后 `while (get_state() == INITIALIZED) wait_without_safepoint_check()`。
4. 父线程从等待中醒来，断言状态为 `INITIALIZED`，返回给 `JavaThread` 构造函数；此时子线程仍停在 `thread_native_entry` 里，不会访问还没发布完的对象。

这解释了两个容易踩坑的点：

- **构造期间线程不能被 GC 看到**：对象还在初始化，未调用 `Threads::add`，`_on_thread_list=false`，GC 根遍历与 safepoint 线程表都不会碰它。
- **线程创建失败要清理**：若 `osthread()` 为空（资源不足），`JavaThread` 仍可能构造完成，但调用方必须 `smr_delete()` 并抛出 `OutOfMemoryError`；`start_internal_daemon` 这类关键系统线程则由 `vm_exit_on_osthread_failure()` 直接终止 VM。

### Publication: Add First, Then Make It Alive

父线程何时把子线程放进全局线程表，取决于线程从哪来。

**普通 Java 线程（`Thread.start0` → `JVM_StartThread`）**：

```cpp
// prims/jvm.cpp（语义整理）
JVM_ENTRY(void, JVM_StartThread(JNIEnv* env, jobject jthread))
{
  // Threads_lock 下检查尚未启动，分配 JavaThread 与 native 线程
  native_thread = new JavaThread(&thread_entry, sz);
  if (native_thread->osthread() != nullptr) {
    native_thread->prepare(jthread);   // 绑定对象 + Threads::add + release_set_thread
  }
  // 锁外启动，避免启动 JVMTI 事件时死锁
  Thread::start(native_thread);
}
```

`prepare(jthread)` 在 `Threads_lock` 下完成三件事：`set_threadOopHandles(thread_oop)` 建立 C++↔Java 双向引用；`set_monitor_owner_id(java_lang_Thread::thread_id(thread_oop))` 给监视器 owner 赋值；`Threads::add(this)` 把 JavaThread 挂入线程表，随后 `java_lang_Thread::release_set_thread(thread_oop, this)` 才把 `isAlive()` 可见的指针发布出去。注释特意强调顺序：**必须先 `Threads::add` 再发布 `eetop`**，否则别的线程看到 `isAlive` 后去枚举线程表会找不到它，GC 也不会扫描它的句柄。

**VM 内部系统线程（`start_internal_daemon`）**：先用 `JavaThread::create_system_thread_object(name, THREAD)` 在 `system` ThreadGroup 里构造 `java.lang.Thread` 对象；再 `new ServiceThread(...)` 等具体子类并 `vm_exit_on_osthread_failure`；然后在 `Threads_lock` 下设优先级、设 daemon、绑定 `thread_oop`、`Threads::add(target)`、`release_set_thread(thread_oop, target)`；最后 `Thread::start(target)`。由于系统线程天然是 daemon，退出时不会阻止 VM 关闭。

**主线程（primordial thread）**是最特殊的路径。`Threads::create_vm()` 不创建 pthread，而是把当前进程主线程包装成 `new JavaThread()`：

- 手动置 `_thread_state = _thread_in_vm`，调用 `initialize_thread_current()`，`record_stack_base_and_size()`，分配首个 JNI 句柄块，登记 NMT 栈，`Thread::set_as_starting_thread(main_thread)` 绑定原生线程。
- 随后 `Threads::add(main_thread)`，在 Java 初始化阶段由 `create_initial_thread()` 分配 `thread_oop`、调用 `Thread(ThreadGroup, "main")` 构造函数并设置状态 `RUNNABLE`；它从不经过 `os::start_thread`。

**JNI 附着线程（`AttachCurrentThread` / `AttachCurrentThreadAsDaemon`）**：`attach_current_thread()` 先用 `create_attaching_thread()` 创建 JavaThread 并标记 `_attaching_via_jni`，当前原生线程把状态设为 `_thread_in_vm`、初始化 TLS 与栈、创建 platform OSThread，然后 `Threads::add(thread, daemon)`；再 `allocate_threadObj()` 构造 Java `Thread` 对象、设置优先级与 daemon，标记 `set_done_attaching_via_jni()`，把线程状态切回 `_thread_in_native` 返回 `JNIEnv*`。`_attaching_via_jni` 期间的线程会被 `ThreadsListEnumerator` 跳过，避免在 Java 对象还没构造好时暴露。

### call_run(): One Entry for All Thread Types

`Thread::call_run()` 是所有线程共用的模板流程，`thread_native_entry()` 最后调用它：

```cpp
// runtime/thread.cpp（语义整理）
void Thread::call_run() {
  // 此时 Thread::current() 与 TLS 必须已正确指向 this
  register_thread_stack_with_NMT();
  JFR_ONLY(Jfr::on_thread_start(this);)
  // 子类初始化
  this->pre_run();
  // 子类主逻辑
  this->run();
  // 子类清理
  this->post_run();
  // 此后 this 可能已经自删，不能再解引用
}
```

各分支只有 `pre_run/run/post_run` 不同：

| 分支 | `pre_run()` | `run()` | `post_run()` |
| :-- | :-- | :-- | :-- |
| `JavaThread` | 空实现；真正的初始化在 `JavaThread::run()` | `run()` 做 TLAB、guard page、全局变量缓存、状态 `_thread_new → _thread_in_vm`，再 `thread_main_inner()` | `exit(false)` → NMT 注销栈 → `smr_delete()` |
| `NonJavaThread` | `add_to_the_list()`：先 `BarrierSet::on_thread_attach`，再头插 `_the_list`，并设原生线程名 | 具体子类实现 | 移出 `_the_list`（含 `SingleWriterSynchronizer` 同步）、NMT 注销栈、清 TLS、`osthread->set_state(ZOMBIE)` |

`JavaThread::run()` 的关键步骤按顺序是：

```cpp
// runtime/javaThread.cpp（语义整理）
void JavaThread::run() {
  initialize_tlab();
  _stack_overflow_state.create_stack_guard_pages();
  cache_global_variables();

  // 离开 _thread_new，从此可被安全点代码当作 VM 内线程处理
  set_thread_state(_thread_in_vm);
  OrderAccess::cross_modify_fence();   // 防止跳入刚被改写过的代码

  JFR_ONLY(Jfr::on_thread_start(this);)
  DTRACE_THREAD_PROBE(start, this);
  set_active_handles(JNIHandleBlock::allocate_block());
  if (JvmtiExport::should_post_thread_life()) {
    JvmtiExport::post_thread_start(this);
  }
  if (AlwaysPreTouchStacks) pretouch_stack();

  thread_main_inner();   // 单独一层调用，确保新栈帧低于刚计算的栈基址
}
```

`thread_main_inner()` 在无挂起异常时设置原生线程名，建立 `ResourceMark` 与 `HandleMark`，然后调用 `this->entry_point()(this, this)`。普通 Java 线程的入口是 `prims/jvm.cpp` 里的 `thread_entry()`：

```cpp
static void thread_entry(JavaThread* thread, TRAPS) {
  HandleMark hm(THREAD);
  Handle obj(THREAD, thread->threadObj());
  JavaValue result(T_VOID);
  JavaCalls::call_virtual(&result, obj,
                          vmClasses::Thread_klass(),
                          vmSymbols::run_method_name(),
                          vmSymbols::void_method_signature(),
                          THREAD);
}
```

这就是 `Thread.start()` 最终执行到 `java.lang.Thread.run()` 的调用链。系统线程则把 `_entry_point` 指向各自的 C++ 函数，例如 `ServiceThread` 的 `service_thread_entry`、`CompilerThread` 的 `CompilerThread::thread_entry`、`AttachListenerThread` 的 `thread_entry`、`JvmtiAgentThread` 的 `start_function_wrapper`。

### Thread::start() and os::start_thread()

`Thread::start(Thread* thread)` 只做两件事：

```cpp
// runtime/thread.cpp（语义整理）
void Thread::start(Thread* thread) {
  if (thread->is_Java_thread()) {
    // 必须在子线程真正跑起来之前设置，否则不知道它当时会处于什么状态
    java_lang_Thread::set_thread_status(
        JavaThread::cast(thread)->threadObj(), JavaThreadStatus::RUNNABLE);
  }
  os::start_thread(thread);
}
```

`os::start_thread()` 把 `OSThread` 状态置为 `RUNNABLE`，再调平台的 `pd_start_thread()`（Linux 上是在 `startThread_lock` 上 `notify()`）。子线程从 `INITIALIZED` 等待中被唤醒，打印 `Thread is alive` 日志，然后调用 `call_run()`。注意 `Thread::start` 调用点在 `Threads_lock` 之外，因为设置线程状态与触发 JVMTI 事件可能再次进入 VM。

### Exit and Post-Run: Java View First, Resource Teardown Later

`JavaThread::exit(bool destroy_vm, ExitType exit_type)` 的清理顺序是“先让 Java 程序观察到线程已结束，再拆内部资源”，避免 `join()` 返回后仍有 `exit()` 没做完的竞态：

1. **异常与回调**：`om_clear_monitor_cache()` 清空每线程监视器缓存；把 pending exception 取到 Handle，`clear_pending_exception()`；若不是正在销毁 VM，且存在未捕获异常，调用 `Thread.dispatchUncaughtException()`；非编译器线程还要调用 Java 层 `Thread.exit()`（在 `NoAsyncExceptionDeliveryMark` 下进行，防止异步异常打断清理）；JVMTI 发 `thread-end` 事件。
2. **标记退出中**：`set_terminated(_thread_exiting)`；`ThreadService::current_thread_exiting(this, is_daemon)`；取出 daemon 状态。
3. **让 `join` 返回**：`ensure_join(this)` 在 Java 线程对象监视器上锁，把 `threadStatus` 置 `TERMINATED`，`release_set_thread(threadObj(), nullptr)`，`notify_all()` 唤醒等待者，并清掉 pending exception。`isAlive()` 从此返回 false。
4. **释放线程私有资源**：若是 `jni_detach`，还要 `ObjectSynchronizer::release_monitors_owned_by_thread(this)` 释放 JNI 持有的监视器；随后 `Jfr::on_thread_exit`、释放 `_active_handles` 与 `_free_handle_block` 句柄块、删除栈 guard page、`retire_tlab()`、`JvmtiExport::cleanup_thread`。
5. **移出活跃表**：`Threads::remove(this, daemon)`。它持 `Threads_lock`，先按需从 `ThreadIdTable` 移除 tid，再 `BarrierSet::on_thread_detach(this)`（此后绝不能再碰 oop）；如果是 `exit()` 进来的，记 `_thread_gc_barrier_detached`；然后 `ThreadsSMRSupport::remove_thread(p)` 换入不含 p 的新线程表，递减计数，若最后非 daemon 线程退出（`number_of_non_daemon_threads() <= 1`）则 `Threads_lock->notify_all()` 唤醒等待 VM 结束的线程；`ThreadService::remove_thread`；最后 `set_terminated(_thread_terminated)`。锁释放后再递减 ObjectMonitor 上限并记事件日志。
6. **post_run 延迟销毁**：`post_run()` 调用 `exit(false)` 后 `unregister_thread_stack_with_NMT()`，再 `smr_delete()`。为什么不在 `exit()` 里直接 `delete this`？因为 `exit()` 返回后线程还在 `call_run → run → post_run` 的栈上，且别的线程可能持有 `ThreadsListHandle` 正在读这个对象；必须等所有 hazard pointer 清空才能释放内存（见下一节）。
7. **析构的尾账**：`~JavaThread()` 一开始把 `_threadObj/_vthread/_jvmti_vthread/_scopedValueCache` 四个 OopHandle 通过 `add_oop_handles_for_release()` 排给 `ServiceThread`，因为释放强句柄需要进 VM 并可能触发 GC，不能在线程析构栈上做；再释放 `_SleepEvent`、残余 `vframeArray`、`ThreadSafepointState`、统计对象。`~Thread()` 依次删除 `resource_area`、根 `HandleMark`、释放 `_ParkEvent` 并置空、删除 `handle_area` 与 `metadata_handles`、`os::free_thread(osthread())`，必要时清 TLS。

一个常见疑问是“最后非 daemon 线程退出时谁关 VM”。`Threads::remove` 的 `notify_all()` 唤醒的是在 `Threads::destroy_vm()` 里等待 `_number_of_non_daemon_threads` 降到期望值的线程：

```cpp
// runtime/threads.cpp（语义整理）
void Threads::destroy_vm() {
  JavaThread* thread = JavaThread::current();
  bool daemon = java_lang_Thread::is_daemon(thread->threadObj());
  int expected = daemon ? 0 : 1;
  {
    MonitorLocker nu(Threads_lock);
    while (Threads::number_of_non_daemon_threads() > expected) {
      nu.wait(0);
    }
  }
  thread->invoke_shutdown_hooks();
  before_exit(thread);
  thread->exit(true);
  ThreadsSMRSupport::wait_until_not_protected(thread);
  // 持 Heap_lock 阻止新 GC 操作入队，等 VMThread 在终止 safepoint 退出
  VMThread::wait_for_vm_thread_exit();
  VMThread::destroy();
  // ...
}
```

而 `DestroyJavaVM` 并不是一个 HotSpot 事先创建的线程：`jni_DestroyJavaVM_inner()` 通过 `AttachCurrentThread` 把调用它的原生线程以 `"DestroyJavaVM"` 名字附着，再手动切到 `_thread_in_vm` 调用 `Threads::destroy_vm()`。Java 启动器在主类 `main` 返回后调用它；如果这是普通非 daemon 线程，此时活跃非 daemon 计数为 1，条件立即满足；如果它是 daemon 附着线程，就等最后非 daemon 退出后被唤醒。

## Thread State Machine: JavaThreadState and Transitions

`JavaThreadState` 定义在 `share/utilities/globalDefinitions.hpp`，共 12 个枚举值。核心是 4 个主状态加 `_thread_blocked`，每个主状态旁还有一个 `+1` 的 `*_trans` 过渡态：

```cpp
enum JavaThreadState {
  _thread_uninitialized     = 0,
  _thread_new               = 2,
  _thread_new_trans         = 3,
  _thread_in_native         = 4,
  _thread_in_native_trans   = 5,
  _thread_in_vm             = 6,
  _thread_in_vm_trans       = 7,
  _thread_in_Java           = 8,
  _thread_in_Java_trans     = 9,
  _thread_blocked           = 10,
  _thread_blocked_trans     = 11,
  _thread_max_state         = 12
};
```

注释说明，4 个核心状态是 `new / native / vm / Java`，外加 `blocked`；过渡态是为了减少线程停在“边界中间”时被迫走安全点的开销，同时把无法一次性原子完成的状态切换拆成可被并发线程识别的两步。

![JavaThreadState 状态机与安全判定](./img/thread-state-machine-sketch.svg)

<p style="text-align: center;">图 3. JavaThreadState 状态机：读法是从 _thread_new 进入 _thread_in_vm，再沿四条边看 vm↔Java、vm↔native、vm↔blocked 的边界动作，以及右侧过渡态与下方 safe 判定表。</p>

### Core Transitions

- **`_thread_new → _thread_in_vm`**：`JavaThread::run()` 初始化 TLAB、guard page、缓存全局变量后切换，并执行 `OrderAccess::cross_modify_fence()`。在进入线程表之前它本来就被安全点视为安全，但离开 `_thread_new` 后必须保证不会执行到刚被改写的代码。
- **`_thread_in_vm ↔ _thread_in_Java`**：`ThreadStateTransition::transition_from_java()` 从 Java 进 VM 时直接置 `_thread_in_vm`；从 VM 返回 Java 时（`transition_from_vm` 且 `to == _thread_in_Java`）必须先 `SafepointMechanism::process_if_requested_with_exit_check(thread, check_asyncs)`，再写 `_thread_in_Java`。这就是 `JRT_ENTRY`、`JVM_ENTRY` 等宏在退出时“顺手处理挂起 safepoint/handshake/异步异常”的地方。
- **`_thread_in_vm ↔ _thread_in_native`**：`transition_from_vm(thread, _thread_in_native)` 先 `check_possible_safepoint()`，再 `frame_anchor()->make_walkable()`，`OrderAccess::storestore()`，最后置状态；`transition_from_native` 回来时先用 `set_thread_state_fence(_thread_in_vm)` 或 `UseSystemMemoryBarrier` 的方式发布，再 `process_if_requested_with_exit_check`，最后置目标状态。这样 VMThread 看到 `_thread_in_native` 时，栈锚点已经可遍历。
- **`_thread_in_vm ↔ _thread_blocked`**：`ThreadBlockInVM` 在构造时调用 `transition_from_vm(thread, _thread_blocked)`，把线程标成阻塞并释放给安全点；析构时 `set_thread_state_fence(_thread_in_vm)`，再按 `should_process` 调 `process_if_requested`。`JavaThread::sleep_nanos()`、`ServiceThread` 的等待循环、`MonitorDeflationThread` 等都套着 `ThreadBlockInVM` 再阻塞，因此 VMThread 无需等它们自己跑到轮询点。
- **`_thread_in_Java → _thread_in_native`**：JNI 本地方法由调用桩直接经 `transition_from_java` 切到 native；返回时需要走 `JavaThread::check_special_condition_for_native_trans` 或 `ThreadInVMfromNative` 处理挂起请求。

`set_thread_state_fence` 这类发布顺序不是形式主义：若 VMThread 看到状态已变为 native/blocked，却读到旧的 `JavaFrameAnchor` 还没 walkable，栈遍历就会崩溃；`storestore` + release store 保证“锚点先改、状态后发”。

### Why OSThread::_state Is Not the State Machine

`OSThreadBase::_state` 的类型是 `ThreadState`，值有 `ALLOCATED`、`INITIALIZED`、`RUNNABLE`、`MONITOR_WAIT`、`CONDVAR_WAIT`、`OBJECT_WAIT`、`SLEEPING`、`ZOMBIE` 等。源码注释明确写着：这些值平台相关且只能近似描述，`ThreadState` 是 legacy code，多数用法应改看 `JavaThread` 的状态。

它在 JDK 25 中仍被使用的地方主要是：

- 创建握手：`ALLOCATED → INITIALIZED → RUNNABLE`；
- `WatcherThread::sleep()` 用 `OSThreadWaitState` 把状态设为 `CONDVAR_WAIT`；
- `JavaThread::sleep_nanos()` 用 `OSThreadWaitState` 标记 `CONDVAR_WAIT`；
- 非 Java 线程 `post_run()` 置 `ZOMBIE`。

但 safepoint-safe 判定只看 `JavaThreadState`、`JavaFrameAnchor` 与 `ThreadSafepointState`，不看 `OSThread::_state`。同样，`Thread.getState()` 的 `WAITING/TIMED_WAITING/BLOCKED` 是 Java 对象 `threadStatus` 字段的视图，由 `ThreadService` 中 `JavaThreadInObjectWaitState`、`JavaThreadParkedState`、`JavaThreadBlockedOnMonitorEnterState`、`JavaThreadSleepState` 等状态修改器按进入/离开阻塞点维护，也不能拿 `OSThread::_state` 直接对应。

### Blocking Primitives and Interrupt

一个 JavaThread 有三套“可被唤醒的等待点”，都挂在 `JavaThread` 自己身上：

| 等待点 | 字段 | 用途 | 中断方式 |
| :-- | :-- | :-- | :-- |
| sleep 事件 | `_SleepEvent`（`ParkEvent`） | `JavaThread::sleep_nanos()`，`Thread.sleep` | `JavaThread::interrupt()` 调 `_SleepEvent->unpark()` |
| Parker | `_parker`（`Parker`） | `LockSupport.park` / `unpark`，JSR-166 同步器 | `parker()->unpark()` |
| 监视器 ParkEvent | `_ParkEvent`（继承自 `Thread`） | ObjectMonitor 竞争/等待、JVMTI raw monitor、`read_stable_mark` 等 | `_ParkEvent->unpark()` |

```cpp
// runtime/javaThread.cpp（语义整理）
void JavaThread::interrupt() {
  WINDOWS_ONLY(osthread()->set_interrupted(true);)
  _SleepEvent->unpark();       // 唤醒 Thread.sleep
  parker()->unpark();          // 唤醒 LockSupport.park
  _ParkEvent->unpark();        // 唤醒 ObjectMonitor / JvmtiRawMonitor
}
```

中断标志本身在 `java.lang.Thread` 的 `interrupted` 字段上（外加 Windows 平台事件）；`JavaThread::is_interrupted(clear)` 会按需清掉 Java 标志。注释说明中断标志与底层事件之间刻意不加锁：极少数情况下事件已 signaled 但标志还是 false，表现为一次允许的虚假唤醒，调用方重新检查条件即可。

`JavaThread::sleep_nanos(nanos)` 的循环也值得一读：先 `slp->reset()` 重置 `_SleepEvent`（防止之前残留的 unpark 让本次 sleep 立即返回），再执行 `OrderAccess::fence()` 与 Java 内存模型的中断 happens-before 对齐；每轮先 `is_interrupted(true)` 检查中断（中断优先于超时返回 false），若剩余时间大于 0 则进入 `ThreadBlockInVM` + `OSThreadWaitState`，`slp->park_nanos(nanos_remaining)`；醒来用 `os::javaTimeNanos()` 重算剩余时间。这样即使被虚假唤醒，也能准确补睡剩余时长。

## Thread Hierarchy and Internal Threads

`Thread` 的继承树只有两棵：

```text
ThreadShadow
└── Thread
    ├── JavaThread                     // 能执行 Java，持有 _threadObj / JNIEnv / Java 栈
    │   ├── ServiceThread             // "Service Thread"，隐藏
    │   ├── MonitorDeflationThread    // "Monitor Deflation Thread"，隐藏
    │   ├── NotificationThread        // "Notification Thread"
    │   ├── CompilerThread            // "CompilerThread0..N"，C1/C2 默认隐藏
    │   ├── AttachListenerThread      // "Attach Listener"
    │   ├── JvmtiAgentThread          // JVMTI RunAgentThread 包装
    │   ├── StringDedupThread         // G1 字符串去重
    │   ├── JfrRecorderThread         // JFR 录制
    │   └── ...（DeoptimizeObjectsALotThread、TrainingReplayThread 等）
    └── NonJavaThread                  // 纯 VM 线程，无 Java 栈
        ├── NamedThread
        │   ├── VMThread              // "VM Thread"，单例
        │   ├── ConcurrentGCThread    // G1 Main Marker / G1 Refine#N / G1 Service / ZThread ...
        │   ├── WorkerThread          // "GC Thread#N" / "G1 Conc#N" 等
        │   └── ArchiveWorkerThread   // CDS 归档并行 worker
        ├── WatcherThread             // "VM Periodic Task Thread"，单例
        └── AsyncLogWriter            // "AsyncLog Thread"（-Xlog:async）
        └── Jfr sampler（JfrSamplerThread / JfrCPUSamplerThread）
```

![HotSpot 线程家族与运行时线程地图](./img/thread-family-landscape-sketch.svg)

<p style="text-align: center;">图 4. 线程家族：读法是上半沿类层次看 JavaThread 与 NonJavaThread 两条分支的具体子类，下半按“Java 类库系统线程 / VM 基础设施 / VMThread / GC / 编译与 JFR”归类看真实线程名与职责。</p>

### Java 类库创建的系统线程

这些线程由 Java 标准库通过 `new Thread(...)` 启动，因此是正经的 `JavaThread`，有 `java.lang.Thread` 对象，也会出现在 `ThreadsList` 与 `jstack` 输出里：

- **Reference Handler**：`Reference.startThreads()` 创建，名字 `"Reference Handler"`，优先级 `MAX_PRIORITY`，daemon。处理已入队的 `jdk.internal.ref.Cleaner` 与引用对象清理；`Finalizer` 线程（优先级 `MAX_PRIORITY - 2`）负责旧式 `finalize()` 队列，仍取决于 `--finalization` 配置。
- **Common-Cleaner**：`CleanerFactory` 用 `InnocuousThread.newSystemThread("Common-Cleaner", ...)` 创建，提前初始化 `java.lang.ref.Cleaner` 的公共清理线程。
- **process reaper**：`ProcessHandleImpl` 的 daemon 线程池 `process reaper`，用 `InnocuousThread.newSystemThread` 加 `Thread.MAX_PRIORITY`，等待并回收已退出子进程。
- 用户自定义的 `Thread`、Timer 线程等也是 JavaThread；它们是否 daemon 决定 VM 能否在主线程结束后继续存活。

### VM 基础设施线程

- **Signal Dispatcher**：`os::initialize_jdk_signal_support()` 创建，名字 `"Signal Dispatcher"`，`NearMaxPriority`。它在 `os::signal_wait()` 上循环：收到平台退出信号时返回；在 Linux 上 `SIGBREAK` 被定义为 `SIGQUIT`——若可用，先尝试把 `.attach_pid` 文件作为 attach 触发来启动 `Attach Listener`；否则执行 `VM_PrintThreads`、`VM_FindDeadlocks` 等 VM 操作打印线程栈与死锁，必要时打印堆信息；其他信号转发给 Java 层 `jdk.internal.misc.Signal.dispatch(int)`。
- **Attach Listener**：`AttachListener::init()` 用 `new AttachListenerThread()` 加 `start_internal_daemon(..., NoPriority)` 启动，名字 `"Attach Listener"`。它从平台 attach 监听队列 `AttachListener::dequeue()` 取 `AttachOperation`，分发 `jcmd`/`jstack` 等命令并写回结果；通常按需懒启动，`-XX:+StartAttachListener` 可在启动时拉起。注意 `jcmd` 的实际命令走 Unix domain socket 等 attach 通道，Signal Dispatcher 处理的是触发信号，不是每条命令的中转站。
- **Service Thread**：`ServiceThread::initialize()` 创建并绑定 `system` ThreadGroup 中的 Java 对象，隐藏于外部视图。主循环用 `ThreadBlockInVM` 包着 `Service_lock` 上的等待，醒来后依次处理：JVMTI 延迟事件队列、`StringTable`、`SymbolTable`、`FinalizerService`、`ResolvedMethodTable`、`ThreadIdTable`、`OopStorage` 空块清理、`JavaThread::release_oop_handles()`（释放已终止 JavaThread 的 `_threadObj` 等强句柄）、类加载器元空间清理、JVMTI tag map、`OopMapCache`、`LightweightSynchronizer` 扩容。等待带 `ServiceThreadCleanupInterval` 超时，因为有些清理请求不显式 notify。
- **Monitor Deflation Thread**：`MonitorDeflationThread::initialize()` 创建，名字 `"Monitor Deflation Thread"`。循环等待 `ObjectSynchronizer::is_async_deflation_needed()`，超时取 `AsyncDeflationInterval` 与 `GuaranteedAsyncDeflationInterval` 的较小值，然后 `deflate_idle_monitors()` 回收空闲膨胀监视器；当需要清每线程的 monitor cache 时发线程本地 handshake。若两个间隔都为 0 则打印警告后直接退出。
- **Notification Thread**：`NotificationThread::initialize()` 创建，名字 `"Notification Thread"`，`NearMaxPriority`。它**不隐藏**，因为调试器允许在 MXBean 通知监听器里下断点。循环处理：低内存检测 `LowMemoryDetector` 的 sensor 状态变化、`GCNotifier` 的 GC 通知事件、`DCmdFactory` 的 JMX 通知。
- **VMThread**：单例 `"VM Thread"`，继承 `NamedThread`，由 `Threads::create_vm()` 在 VM 初始化时创建并等待 `_is_running=true`。它独占 `VMThread::loop()`，从单个 `_next_vm_operation` 槽位串行取出 `VM_Operation` 并 `inner_execute()`；`evaluate_at_safepoint()` 为真的操作由它包在 `SafepointSynchronize::begin()` 与 `end()` 之间执行。完整入队/请求/重启顺序见 [Safepoint](/docs/CS/Java/JDK/JVM/Safepoint.md)。
- **WatcherThread**：单例 `"VM Periodic Task Thread"`，`MaxPriority`，不参与 safepoint 协议（`PeriodicTask_lock` 用 `_no_safepoint_check_flag`）。`sleep()` 计算下一个 `PeriodicTask` 的到期时间，等待时用 `OSThreadWaitState`；醒来在 `VMError::is_error_reported()` 时还负责定时检查错误报告是否卡死并 `os::die()`。`_run_all_tasks` 置位前只做错误上报检查；`stop()` 置 `_should_terminate` 并 unpark，等 `Terminator_lock` 上 watcher 置空。

### Compiler, JFR, GC and Auxiliary

- **CompilerThread**：继承 `JavaThread`，构造时 `JavaThread(&CompilerThread::thread_entry, 0, mtCompiler)`，入口指向 `CompileBroker::compiler_thread_loop()`。循环用 `ResourceMark`/`HandleMark` 包住，`queue->get(thread)` 在 `MethodCompileQueue_lock` 上取任务（空队列时 `wait(5s)`，给 `UseDynamicNumberOfCompilerThreads` 的缩容检查留机会）；取到任务后 `CompileTaskWrapper` 标记活跃，交给 C1/C2/JVMCI 编译。C1/C2 线程默认 `is_hidden_from_external_view()` 为真；JVMCI 编译器线程是否隐藏取决于编译器实现。
- **JFR 线程**：`JfrRecorderThread` 是 `JavaThread`，负责 JFR 录制生命周期与 chunk 写出；采样线程 `JfrSamplerThread` / `JfrCPUSamplerThread` 继承 `NonJavaThread`，通过暂停目标任务读取栈，不需要进入 Java。
- **GC 线程**：分两类。`ConcurrentGCThread`（`NamedThread` 子类）用于并发周期/服务控制，如 `G1ConcurrentMarkThread`（`"G1 Main Marker"`）、`G1ConcurrentRefineThread`（`"G1 Refine#N"`）、`G1ServiceThread`（`"G1 Service"`）、`ZThread`、Shenandoah 的 regulator/uncommit 线程。`WorkerThread`（也是 `NamedThread`）用于多线程任务分发，`WorkerThreads` 池按名称和编号生成 `"GC Thread#0"`、`"G1 Conc#0"` 等；每个 worker 通过 `WorkerTaskDispatcher` 的 `_start_semaphore/_end_semaphore` 领取任务，最后一个完成者通知 coordinator。`UseDynamicNumberOfGCThreads` 打开时 worker 按需懒创建。
- **其它**：`StringDedupThread` 处理 G1 字符串去重队列；`JvmtiAgentThread` 包装 `RunAgentThread` 的本机入口并把状态切到 native 再调 `jvmtiStartFunction`；`AsyncLogWriter` 在异步日志模式下消费队列，线程名 `"AsyncLog Thread"`；`ArchiveWorkerThread` 用于 CDS/归档阶段的并行任务。

### Thread Service and Thread Names Are Not Identity

`ThreadService` 维护 Java 层可见的线程状态与堆栈快照支持：`add_thread`/`remove_thread` 更新内部计数与 `ThreadFrame` 跟踪，`JavaThreadStatusChanger` 子类在 `Object.wait`、`LockSupport.park`、monitor enter、`Thread.sleep` 时分别修改 Java 状态。它依赖的是 `JavaThread` 的字段和显式状态通知，不负责调度，也不决定 safepoint-safe。

排查时不要把线程名当作类型判据：用户可以给自己的线程起名 `CompilerThread0`，系统线程也可能被隐藏于 JVMTI/JFR 外部视图。判断依据应是：

- `Thread::is_Java_thread()` / `is_VM_thread()` / `is_Compiler_thread()` 等虚函数；
- 是否在 `ThreadsList` 中、是否有 `_threadObj` 与 `JavaFrameAnchor`；
- `is_hidden_from_external_view()` 返回什么（`ServiceThread`、`MonitorDeflationThread`、C1/C2 `CompilerThread` 为真）。

## Safe Iteration: ThreadsList and SMR

GC、JVMTI、JFR、`jstack`、`Thread.getAllStackTraces()` 都要枚举所有 JavaThread，但线程可能在任何时刻创建或退出。JDK 25 不再要求所有枚举都拿 `Threads_lock`，而是用 **Thread-SMR（Safe Memory Reclamation）**：

- **写侧复制快照**：`Threads::add/remove` 持有 `Threads_lock`，把当前 `ThreadsList` 拷贝成一个新对象（长度 ±1），把新 `JavaThread*` 填入只读数组，再原子发布 `_java_thread_list`。旧列表不原地改，通过 `_next_list` 串起来。
- **读侧声明保护**：`ThreadsListHandle tlh;` 内部构造 `SafeThreadsListPtr`，获取当前稳定列表并把列表地址/引用计数登记到当前线程的 `_threads_hazard_ptr`（嵌套时增加 `_nested_threads_hazard_ptr_cnt`）。此后在 `tlh` 作用域内，`tlh.list()->includes(p)` 或迭代得到的 JavaThread 指针都保证对象内存仍然有效——即便它已经逻辑退出，也不会被 `delete`。
- **删侧延迟等待**：`JavaThread::smr_delete()` 不直接 delete；若 `_on_thread_list` 仍为真，会先等待脱离列表，再由 `ThreadsSMRSupport::wait_until_not_protected()` 确认没有线程的 hazard pointer 指向它、没有仍被持有的旧列表包含它，之后才真正释放。若当前线程有保护引用，`delete` 会转交给最后一个释放引用的线程完成（`ThreadSMRDelete_lock` 上配合 `_delete_notify` 双检，减少争用）。

![ThreadsList 快照与 SMR 延迟删除](./img/thread-smr-threadslist-sketch.svg)

<p style="text-align: center;">图 5. 线程表的无锁遍历：读法是上排看写侧复制新列表并串旧快照，中排看 ThreadsListHandle 的获取、使用与释放，下排看 smr_delete 如何等待保护清空后再释放及诊断开关。</p>

`ThreadsListHandle` 的典型用法与 JVMTI/JNI 路径一致：先构造保护句柄，再用 `cv_internal_thread_to_JavaThread()` / `cv_external_thread_to_JavaThread()` 把 `jthread` 转成 `JavaThread*`，在句柄作用域内操作；如果目标已退出，转换会失败而不是返回悬空指针。源码注释列出的三种引用来源（JNI `jobject`、JVMTI `jthread`、裸 `oop`）都要求 `ThreadsListHandle` 与转换函数配合使用。

有几个容易混淆的细节：

- **`is_JavaThread_protected` 的快路径**：处于 safepoint；目标尚未启动（`osthread == nullptr` 或状态 `<= INITIALIZED`）；当前线程就是目标或持有 `Threads_lock`；当前线程的 `ThreadsListHandle` 包含目标；或者目标对当前线程 handshake-safe（例如已终止/正在退出且状态安全）。这些情况下不必再拿额外引用。注意 `_threads_hazard_ptr` 保护的是“对象内存不被释放”，不等于“目标不会改变状态或退出 Java 逻辑”。
- **嵌套 TLH**：`SafeThreadsListPtr` 支持在同一线程里多次获取 `ThreadsListHandle`；外层 hazard ptr 指向最外层列表，内层通过 `_threads_list_ptr` 链与 `_nested_handle_cnt` 维持，释放时按引用计数递推。`EnableThreadSMRStatistics` 打开后会记录 `_tlh_cnt`、`_tlh_time_max`、`_nested_thread_list_max` 等统计，供 `-Xlog:thread+smr=debug` 与 `print_info_on` 使用。
- **NonJavaThread 走另一套**：`NonJavaThread::_the_list` 是头插单链表，配 `SingleWriterSynchronizer`；`NonJavaThread::Iterator` 构造时 `enter()`、析构时 `exit()`，`remove_from_the_list()` 在 `NonJavaThreadsListSync_lock` 下 `synchronize()` 等待正在进行的迭代器退出。因此它不需要 hazard pointer，也不能在遍历作用域内做 safepoint 检查。
- **GC 并行遍历的 claim token**：`Threads::possibly_parallel_threads_do(is_par, closure)` 在并行阶段让多个 GC 线程分工遍历同一个 `ThreadsList`；每个 `Thread` 有 `_threads_do_token`，全局 `_thread_claim_token` 在每轮并行前递增（溢出时归零并重置所有线程 token），worker 通过 CAS 把某个线程的 token 改为本轮 token 来认领它，避免重复处理。
- **对象根遍历顺序**：`Threads::oops_do` 遍历所有 JavaThread 的 `oops_do`，再单独处理 `VMThread::vm_thread()->oops_do`。每个 JavaThread 的根包括：`_threadObj/_vthread` 等 OopHandle（通过 `Thread OopStorage` 强根）、活动 JNI 句柄块、`_vm_result_oop`、`_exception_oop`、JVMCI 预留 oop、JVMTI 状态里的 oop，以及 continuation 栈块里扫描出的 oop；栈帧里的 oop 则由 `frame_anchor` 与栈帧遍历发现。

## LTS Reading Notes: 8 / 11 / 17 / 21 / 25

同一套源码级机制在 LTS 之间演进明显，阅读旧文章时先对齐版本口径：

| 版本 | 线程模型要点 | 与 JDK 25 的差异提醒 |
| :-- | :-- | :-- |
| JDK 8 | 平台线程一一对应原生线程；`Thread` 对象含 `target`、`priority`、`daemon`、`tid`、`eetop`；无虚拟线程 | 旧代码里 `Thread.stop/suspend/resume` 仍存在但已废弃；偏向锁、老式 safepoint 统计、`Periodic Task Thread` 驱动的周期清理是旧叙事 |
| JDK 11 | 模块化后 Java 线程模型不变；`Thread.onSpinWait()` 等 API 增加；JFR 开源 | 仍有 `Thread.stop` 等弃用 API；`Thread` 字段 `tid` 非 volatile 旧实现与当前 `threadId()` 访问方式不同，不要混用 |
| JDK 17 | 仍只有平台线程；`Thread` 构造/优先级/daemon 语义稳定 | 没有虚拟线程；不能把 JDK 21 的 `Thread.ofVirtual()`/`Thread.ofPlatform()` 当作 JDK 17 API |
| JDK 21 | **JEP 444 虚拟线程正式落地**：`VirtualThread` 是堆对象，挂载到 carrier 平台线程；`Thread.ofVirtual()` / `Thread.ofPlatform()` 构建器随 JEP 444 提供 | 虚拟线程不是 `JavaThread` 子类；固定线程池 + 虚拟线程易 pin，应使用 `newVirtualThreadPerTaskExecutor` 或 Semaphore 限流 |
| JDK 25 | 本页基线：`OopHandle` 统一线程引用、`ThreadsList` SMR、`_trans` 状态、handshake 挂起、`MonitorDeflationThread`/`NotificationThread`/`ServiceThread` 分工、虚拟线程稳定 | `Thread.sleep`/`park`/monitor 阻塞点都要经过 `ThreadBlockInVM`；`OSThread::_state` 只是提示；`-Xlog:safepoint`/JFR 事件替代旧 `PrintSafepointStatistics` |

跨版本稳定的是心智模型：**Java 可见的线程状态是门面，HotSpot 用 `JavaThreadState + 栈锚点 + handshake` 管安全协作，用一个不可变线程表 + 延迟删除管并发枚举**。变化的是工具链与实现细节：周期 safepoint 退出历史舞台、服务线程重新分工、虚拟线程把“执行载体”和“Java 线程对象”解耦。

## Summary

- **对象模型**：`ThreadShadow → Thread → JavaThread / NonJavaThread`；`JavaThread` 通过 `eetop` 与 `_threadObj` 双绑 Java `Thread`，并通过 `_threadOopStorage` 的 OopHandle 充当强根；`OSThread::_state` 只是平台提示。
- **创建**：`pthread_create` 后子线程在 `INITIALIZED` 等父线程；父线程先 `Threads::add` 发布到 `ThreadsList`，再 `release_set_thread` 暴露 `eetop`，最后 `Thread::start → os::start_thread` 放行；主线程和 JNI attach 各有专门路径。
- **执行与退出**：`Thread::call_run → pre_run → run → post_run`；`JavaThread::run` 完成 TLAB/guard page/状态切换后经 `thread_main_inner → entry_point` 进入 Java；`exit` 先 `ensure_join` 让 `join` 返回，再释放资源并 `Threads::remove`，最后由 `post_run → smr_delete` 延迟删除，OopHandle 交给 `ServiceThread` 释放。
- **状态机**：`_thread_new / _thread_in_vm / _thread_in_Java / _thread_in_native` 加 `_thread_blocked` 与 `*_trans`；跨边界用 fence/make_walkable 保证可见顺序；`_thread_in_native` 与 `_thread_blocked` 是 safepoint-safe 的主候选，但要求栈可遍历。
- **线程家族**：Java 系统线程（Reference Handler、Finalizer、Common-Cleaner、process reaper）与 VM 的隐藏 `JavaThread`（Service/MonitorDeflation/Compiler/AttachListener）都在 `ThreadsList` 里；`NonJavaThread` 承担 VMThread、并发 GC、WatcherThread、AsyncLogWriter 与 JFR 采样。
- **SMR**：不可变 `ThreadsList` 快照 + 线程私有 hazard pointer + `smr_delete` 延迟等待，替代长时间持 `Threads_lock` 的枚举方式；NonJavaThread 另有 `SingleWriterSynchronizer` 链表。
- **诊断抓手**：`-Xlog:os+thread=debug`（创建/退出与栈尺寸）、`-Xlog:thread+smr=debug`、`-XX:+EnableThreadSMRStatistics`、`jcmd <pid> Thread.print` / `jstack`；若怀疑线程表泄漏，先看 `Threads::number_of_threads()` 与 `Number of threads` 日志，再对照线程名与栈顶分类。

## Links

- [JVM](/docs/CS/Java/JDK/JVM/JVM.md)
- [Safepoint](/docs/CS/Java/JDK/JVM/Safepoint.md)
- [Handles](/docs/CS/Java/JDK/JVM/Handles.md)
- [Stack](/docs/CS/Java/JDK/JVM/Stack.md)
- [frame](/docs/CS/Java/JDK/JVM/frame.md)
- [Loom](/docs/CS/Java/JDK/Loom.md)

## References

1. [JEP 444: Virtual Threads](https://openjdk.org/jeps/444)
2. [OpenJDK HotSpot Runtime Overview](https://openjdk.org/groups/hotspot/docs/RuntimeOverview.html)
3. [JVM 内部运行线程介绍](https://ifeve.com/jvm-thread/)