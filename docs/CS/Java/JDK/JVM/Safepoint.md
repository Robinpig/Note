## Introduction

**Safepoint（安全点）是 HotSpot 里一个全局约定**：当 VM 要把世界停在一个"所有 Java 线程状态已知、对象引用可枚举、堆结构暂时不变"的时刻时，它会要求所有 Java 线程尽快跑到一个双方认可的检查点并停下来——只有满足这个条件，VMThread 才有资格做 GC、类重定义、去优化、线程栈快照这些"不能在别人跑着的时候干"的操作。与之相对，**线程本地 handshake** 只让一个目标线程停一下或执行一段闭包，不必把整个 VM 拖下水；两者共用同一套轮询基础设施。

需要先纠正一个常见误解：**safepoint 不等于 GC**。GC 是最重要的消费者，但去优化、`jstack`、`Thread.print`、死锁检测、打印元数据、VM 退出等 VM 操作同样会请求 safepoint；而 GC 本身也不一定全程让 Java 线程站着不动——在 GC 的安全点同步结束、线程恢复后，并发标记仍然是并发执行的。

这套机制要同时满足三个互相拉扯的目标：

- **正确**：GC 移动对象前，所有线程的引用根必须处于可更新的稳定状态；类元数据遍历时，不能有线程正在安装或卸载类。
- **及时**：已经在跑 Java 代码的线程不能无限期跳过请求，所以编译代码、解释器在固定位置插了轮询点。
- **低开销**：轮询不能给每条机器指令加负担，线程处于 native 或阻塞状态时也不应该被强行叫醒。

整篇按"一次停顿的生命周期"推进：请求怎么进入 VMThread 队列、状态机怎么把所有线程收拢、轮询点怎么被命中、哪些状态算安全、哪些场景改用 handshake。与相邻笔记的分工：线程状态机与 `JavaThreadState` 的完整定义在 [Thread](/docs/CS/Java/JDK/JVM/Thread.md)；GC 根遍历与堆同步的算法在 [GC](/docs/CS/Java/JDK/JVM/GC/GC.md)；栈帧与 OopMap 的发现机制在 [frame](/docs/CS/Java/JDK/JVM/frame.md)；JNI 句柄与引用表在 [Handles](/docs/CS/Java/JDK/JVM/Handles.md)。

## Version Baseline

> [!NOTE]
> 本篇锚定 **jdk-25.0.5-ga**，符号、字段与默认值均以该 tag 为准。以下几条都在本树源码中核对过：
> - **周期安全点默认关闭**：`GuaranteedSafepointInterval` 默认 `0`（"0 means none"），且是诊断 flag；以前靠它驱动的许多周期任务，如今改由 `ServiceThread`、`MonitorDeflationThread` 或线程本地 handshake 完成。
> - **轮询模型混合**：JDK 25 的 `JavaThread::_poll_data` 同时有 `_polling_word` 与 `_polling_page`。x86 上 C1 仍通过读 `polling_page` 触发缺页（`handle_polling_page_exception`），而 C2 与模板解释器直接测试 `polling_word` 的 bit0；方法返回处把栈指针与 `polling_word` 比较，顺带承接 StackWatermark 屏障。把整个机制说成"每条轮询指令都读保护页"已不准确。
> - **日志接口换代**：`PrintSafepointStatistics` / `PrintSafepointStatisticsCount` 在 JDK 25 已无定义；使用 `-Xlog:safepoint=info`、`-Xlog:safepoint+stats=info`、`-Xlog:vmthread=debug`、`-Xlog:handshake=info`，以及 JFR 的 `jdk.SafepointBegin` / `jdk.SafepointStateSynchronization` / `jdk.SafepointEnd` / `jdk.ExecuteVMOperation`。
> - **日志时长字段**：`SafepointTracing` 输出 `Reaching safepoint`、`At safepoint`、`Leaving safepoint`、`Total`，`Total = begin → end`；不再有单独的 "cleanup" 阶段与 TTSP/TPSS 这套旧命名。
> - **WaitBarrier 承担阻塞与放行**：`SafepointSynchronize::_wait_barrier` 是 `WaitBarrier` 实例；`begin()` 调用 `arm_safepoint()` 装载新 tag，被挡住的线程在 `wait_barrier()->wait(counter)` 上休眠，`end()` 统一 `disarm()`，而不是靠自旋锁或 `Threads_lock` 等待。
> - **挂起走 handshake**：`JavaThread::suspend()` 不再发起全局 safepoint，而是通过 `HandshakeState::suspend()` / `SuspendThreadHandshake` 或 `ThreadSelfSuspensionHandshake` 在目标线程上生效。
>
> 详见 [JVM 版本基线](/docs/CS/Java/JDK/JVM/JVM.md?id=version-baseline)。

## Mental Model: Four Actors and Two Gates

把 safepoint 想成一次"全楼消防演练"，四个角色分工明确：

- **请求者**：任何需要 VM 原子操作的线程（分配触发 GC 的 JavaThread、编译器线程、JVMTI agent 线程等）。它构造一个 `VM_Operation`，交给 `VMThread::execute()`。
- **执行者 `VMThread`**：单例线程，独占 `SafepointSynchronize::begin()` 与 `end()` 的调用权；`begin()` 开头直接 `assert(Thread::current() == VMThread::vm_thread())`。它从 `_next_vm_operation` 取出操作，决定是按 safepoint 评估还是非 safepoint 评估。
- **被同步的 Java 线程**：在解释器/编译代码的轮询点检测到请求，或在自己进入/离开 VM、从 native 返回时调用 `process_if_requested`；如果线程已经是 `_thread_in_native`（栈可遍历）或 `_thread_blocked`，VMThread 直接把它记为安全，不必等它亲自到场。
- **`WaitBarrier`**：已进入阻塞流程的线程在这里排队；VMThread 在 `arm_safepoint()` 时用一个新 tag 武装屏障，所有 `wait(tag)` 的线程都停住，直到 `end()` 中 `disarm()` 才统一放行。它同时解决了"迟到线程不要错过这一轮停顿"的竞态。

两个大门把状态变化限制在明确顺序上：

1. **全局门 `_state`**：`_not_synchronized(0)` → `_synchronizing(1)` → `_synchronized(2)`。只有 `_synchronized` 阶段才能执行要求 safepoint 的 VM 操作。
2. **每线程门 `poll_data`**：全局门打开后，`arm_safepoint()` 逐个 `arm_local_poll` 所有 JavaThread，把 `_polling_word` 的 bit0 置 1、`_polling_page` 指向不可读的坏页，再执行全局内存栅栏。

配合 `_safepoint_counter` 的奇偶与 `safepoint_id` 可以避免 ABA：偶数表示 VM 未处于同步中；奇数表示正在进行一次同步；每次到达 `_synchronized` 后 `++_safepoint_id`。线程在阻塞时把当前 `safepoint_id` 写入 `ThreadSafepointState`，VMThread 只认本次这一号码，旧轮次残留的 id 不会冒充"已到位"。

## Anatomy of a Pause

一次完整停顿在 `-Xlog:safepoint=info` 里大致长这样（字段名以本树 `SafepointTracing::end` 的输出为准）：

```text
[123.456s][info][safepoint] Safepoint "G1CollectForAllocation", Time since last: 1234567 ns,
  Reaching safepoint: 45678 ns, At safepoint: 3456789 ns,
  Leaving safepoint: 23456 ns, Total: 3525923 ns, Threads: 12 runnable, 32 total
```

四段时间分别对应：

| 字段 | 起点 → 终点 | 包含什么 |
| :-- | :-- | :-- |
| `Time since last` | 上一次 `end` → 本次 `begin` | 两次安全点之间的运行窗口，不是停顿 |
| `Reaching safepoint` | `begin()` → 到达 `_synchronized` | `Threads_lock`、`arm_safepoint`、等待并扫描所有线程、`block()` 会合、JFR 同步事件 |
| `At safepoint` | `_synchronized` → `leave()` | 真正的 VM 操作执行（GC、去优化、线程快照等），以及同步完成后的少量收尾 |
| `Leaving safepoint` | `leave()` → `end()` | `disarm_safepoint`、`restart` TSS、解锁 `Threads_lock`、`wait_barrier->disarm()`、堆同步结束 |
| `Total` | `begin()` → `end()` | `Reaching + At + Leaving`；不含请求者排队等 VMThread 的时间 |

一个容易忽略的点：`VMThread::execute()` 里请求线程的排队等待不在 `Total` 里，而是落在 `Time since last` 的归因之外——所以"应用线程观察到的一次长停顿"可能是"排队久 + 停顿长"的组合，排查时要分开看。

![一次安全点停顿的完整时间轴](./img/safepoint-pause-time-sketch.svg)

<p style="text-align: center;">图 1. 安全点停顿时间轴：读法是从请求与排队进入 begin/end 窗口，再对应日志里的 Reaching、At、Leaving、Total 四段字段。</p>

**JDK 25 不再有独立的 safepoint cleanup 阶段**。早期 HotSpot 会在 safepoint 里附带清理失效的 IC、清理类加载器元数据空间、rehash 字符串表、deflate 空闲 monitor 等工作；现在这些职责被拆散：空闲 monitor 由 `MonitorDeflationThread` 异步回收并在需要时发 `HandshakeForDeflation` 清每个线程的 monitor cache，ServiceThread 与各种 handshake 承担周期任务。理解新的日志分段时，不要再套用 "TTSP + cleanup + VM op" 的旧三段模型。

## VMThread and the Request Queue

`VMThread::execute(VM_Operation* op)` 是所有全局 VM 操作的统一入口，行为分两种：

```cpp
// runtime/vmThread.cpp 节选（语义整理）
void VMThread::execute(VM_Operation* op) {
  Thread* t = Thread::current();
  if (!t->is_VM_thread()) {
    op->doit_prologue();                 // 调用方上下文里做前置准备
    wait_until_executed(op);             // 发布到 _next_vm_operation 并等待完成
    op->doit_epilogue();
  } else {
    assert(Thread::current()->is_VM_thread(), "invalid");
    inner_execute(op);                   // 已经在 VMThread 上，直接执行
  }
}
```

请求线程把操作挂到 `_next_vm_operation`（同一时刻只有一个待执行全局操作），在 `VMOperation_lock` 上 `notify_all()` 唤醒 VMThread，然后在两个 `while (_next_vm_operation != nullptr)` 之间等待：第一个 `while` 等 VMThread 接手，第二个 `while` 等 `notify_all()` 宣布操作完成。VMThread 主循环在 `VMThread::run()` 中：

```cpp
// runtime/vmThread.cpp 节选
while (!should_terminate()) {
  wait_for_operation();                  // VMOperation_lock 上等待；可被 GuaranteedSafepointInterval 唤醒
  if (is_exit_operation()) { ... }
  // 诊断用 SafepointALot / HandshakeALot 在这里生成测试操作
  { VMOperation* op = _next_vm_operation; ... inner_execute(op); }
}
```

`wait_for_operation()` 在 `VMOperation_lock` 上等待通知，醒来后由 `inner_execute()` 取出当前 `_next_vm_operation`，并依据 `op->evaluate_at_safepoint()` 分流：

- **默认 `evaluate_at_safepoint() == true`**：GC、去优化、`VM_ThreadDump`、`VM_PrintThreads`、`VM_FindDeadlocks`、`VM_Exit`、`VM_ClearICs`、`VM_RehashStringTable` 等绝大多数 VM 操作。`VMThread` 若当前不在 safepoint，就先 `SafepointSynchronize::begin()`，再 `evaluate()`，最后 `end()`。
- **覆写返回 `false`**：操作不要求所有 Java 线程停稳，例如 `VM_HandshakeAllThreads`（逐个发线程本地 handshake）、`VM_RendezvousGCThreads`（只让 GC 线程集合）、ZGC 的 `VM_ZMarkFlushOperation` 与 `ZRendezvousGCThreads`（`evaluate_at_safepoint() == false`，明确"Leave the Java threads running"）。它们仍由 VMThread 串行执行，但不打开全局 safepoint。

因此"VMThread 在跑一个 VM 操作"不等于"Java 线程都被停住了"——先看 `op->evaluate_at_safepoint()`。

### begin(): Arming the World

`SafepointSynchronize::begin()` 的骨架（`runtime/safepoint.cpp`）：

```cpp
// runtime/safepoint.cpp 节选（省略断言/日志/计时细节）
void SafepointSynchronize::begin() {
  assert(Thread::current()->is_VM_thread(), "Only VM thread may execute a safepoint");

  EventSafepointBegin begin_event;
  SafepointTracing::begin(VMThread::vm_op_type());

  Universe::heap()->safepoint_synchronize_begin();
  Threads_lock->lock();                   // 冻结线程列表：禁止新建/退出与本轮竞争

  int nof_threads = Threads::number_of_threads();
  _nof_threads_hit_polling_page = 0;
  _current_jni_active_count = 0;
  _waiting_to_block = nof_threads;

  EventSafepointStateSynchronization sync_event;
  int initial_running = 0;
  arm_safepoint();                        // WaitBarrier + counter + state + local poll + fence
  int iterations = synchronize_threads(safepoint_limit_time, nof_threads, &initial_running);

  _state = _synchronized;
  OrderAccess::fence();
  ++_safepoint_id;
  // 发布 JFR 同步事件与 begin 事件
}
```

读源码时以 `begin()` → `arm_safepoint()` → `synchronize_threads()` → `disarm_safepoint()` 为锚点即可。

`arm_safepoint()` 的四步顺序不能乱：

1. `wait_barrier->arm(static_cast<int>(_safepoint_counter + 1))`——让所有随后调用 `wait(tag)` 的线程阻塞在新 tag 上；
2. `_safepoint_counter` 以 release 语义递增成奇数——发布"本轮已开始"；
3. `_state` 置 `_synchronizing`，并 `arm_local_poll()` 给每个 JavaThread 写 `polling_word`/`polling_page`；
4. 执行全局 `fence()`（或平台上的 `SystemMemoryBarrier`）——确保任何线程看到 poll 被 arm 时也能看到全局状态。

没有这把全局栅栏，x86 上可能出线程先观察到自己的 `polling_word` 已 arm，却仍读到旧的 `_state = _not_synchronized` 和旧奇偶，从而错误地不阻塞。

### synchronize_threads(): Who Is Already Safe

`begin()` 的同步主循环在 `synchronize_threads()`。初始时 `Threads::number_of_threads()` 里的所有 Java 线程都计入 `_waiting_to_block`；第一轮用 `JavaThreadIteratorWithHandle` 遍历线程列表，对每个线程调 `ThreadSafepointState::examine_state_of_thread`，再循环检查 `still_running` 链表：

- 线程状态是 `_thread_in_native` 且 `last_Java_frame() == nullptr` 或 `frame_anchor()->walkable() == true`：**直接记为 safepoint-safe**，递减 `_waiting_to_block`，不等它。
- 线程状态是 `_thread_blocked`：**直接记为 safe**（block 路径已经在阻塞前把栈标成 walkable）。
- 其他状态（`_thread_in_Java`、`_thread_in_vm`、`_thread_in_native_trans`、`_thread_blocked` 的竞态窗口等）：留在链表里，VMThread 每轮调用 `examine_state_of_thread` 重新读取；循环里用 `os::naked_short_nanosleep(10 * NANOSECS_PER_MICROSEC)` 起步、随后放大到 1ms 级别退避，直到 `_waiting_to_block == 0` 或所有线程都转入链表为空。

判定单个线程依赖 `try_stable_load_state()` 的双重读取：

```cpp
// runtime/safepoint.cpp 节选（语义整理）
bool SafepointSynchronize::try_stable_load_state(JavaThreadState* state,
                                                  JavaThread* thread,
                                                  uint64_t safepoint_count) {
  *state = thread->thread_state();
  OrderAccess::loadload();
  uint64_t sid = thread->safepoint_state()->get_safepoint_id();  // acquire
  if (sid != InactiveSafepointCounter && sid != safepoint_count) {
    return false;                    // 读到旧 safepoint 的残留 id，状态不可信
  }
  return *state == thread->thread_state();   // 首尾两次 state 一致才接受
}
```

读完 `state` 与 `safepoint_id` 后，按状态判断：

- 若 `safepoint_id` 是 `Inactive(0)` 或等于本次 `_safepoint_counter`/`_safepoint_id`，才信任对应的安全结论，避免把上一轮 safepoint 残留的 id 当成本轮到达；
- 若读到 `_thread_blocked`，还要应对"上一轮 `WaitBarrier` 返回之后、线程改 state 之前"的窗口：重新读 state 与 id，只有两次都稳定为 blocked 且 id 为 0 才认作真正阻塞。这个细节在源码注释里有专门说明，误判会让 VMThread 永远等一个其实没在阻塞的线程。

线程自己到达安全点时走 `SafepointSynchronize::block(JavaThread* thread)`：

1. `_waiting_to_block` 或 `_state` 已满足条件时直接返回（例如线程本来就在 safe 状态）；
2. `thread->frame_anchor()->make_walkable()`；读当前 `_safepoint_counter` 作为 `safepoint_id`，`thread->safepoint_state()->set_safepoint_id(safepoint_id)`（release store）；
3. `OrderAccess::storestore()`，然后 `thread->set_thread_state_fence(_thread_blocked)`；
4. `_wait_barrier->wait(static_cast<int>(safepoint_id))` 睡眠，直到 `end()` 的 disarm 放行；
5. 醒来后 `OrderAccess::loadstore()`，恢复进入 block 前的原 state，`reset_safepoint_id()`，再执行一次 fence。

到这里 `_waiting_to_block == 0`，VMThread 把 `_state` 从 `_synchronizing` 切到 `_synchronized`，递增 `_safepoint_id`，发布 JFR 同步事件，`begin()` 返回。

**如果线程一直不到场**：`SafepointTimeout` 打开后，超时 `SafepointTimeoutDelay` 毫秒的同步循环会调用 `print_safepoint_timeout()` 输出仍未停下的线程栈，便于定位卡在长 native 临界区、长时间未到轮询点的 `_thread_in_vm` 代码或死锁；`AbortVMOnSafepointTimeout` 让超时直接 fatal，便于 core dump。生产环境不建议常开 `SafepointTimeout`（它会影响同步循环的判定频率）。

### end(): Disarm and Wake

`SafepointSynchronize::end()` 同样只允许 VMThread 调用，前提是当前处于 `_synchronized` 且已持有 `Threads_lock`。顺序如下：

1. `SafepointTracing::leave()`——记下 `At safepoint` 结束；
2. 构造 `EventSafepointEnd`，准备发布；
3. `disarm_safepoint()`：先 `OrderAccess::fence()`，把 `_state` 置 `_not_synchronized`，`_safepoint_counter` 以 release 语义递增成偶数，再对所有 `ThreadSafepointState::restart()`（唤醒可能停在 poll 上的线程状态机）；
4. 释放 `Threads_lock`——允许线程创建/退出继续；
5. `wait_barrier->disarm()`——放行所有停在 `WaitBarrier` 上的线程；
6. `Universe::heap()->safepoint_synchronize_end()`；
7. `SafepointTracing::end()`、`EventSafepointEnd` 提交、通知等待 VM 操作的调用方。

`end()` 里没有“逐个通知 Java 线程继续跑”的动作：线程在 `WaitBarrier::wait` 里被唤醒后各自恢复；编译代码里停在 poll slow path 的线程从 `SafepointMechanism::process` 返回，解释器从 `_safept_table` 回到正常分派表，一切由状态与轮询值自然收敛。

![VMThread 安全点周期](./img/safepoint-vmthread-cycle-sketch.svg)

<p style="text-align: center;">图 2. VMThread 安全点周期：读法是从调用方入队、VMThread 的 begin/arm/synchronize/evaluate/end 顺序，以及各 JavaThread 在 WaitBarrier 上的会合点。</p>

## Polling: How a Running Thread Notices

### The Per-Thread Poll Data

`SafepointMechanism` 在 `runtime/safepointMechanism.hpp` 定义两个模式：传统的全局保护页轮询，以及仅测试字的轮询位。每个 `JavaThread` 通过 `_poll_data` 持有 `SafepointMechanism::ThreadData`，其中两个字段布局相邻（`JavaThread::polling_page_offset()` / `polling_word_offset()` 把两字段相对线程寄存器的偏移交给 JIT 生成指令（x86_64 上编码成 `disp8`））：

- `_polling_word`（`volatile uintptr_t`）：bit0 是 `_poll_bit`。arm 时写入 `1`（armed value）；disarm 后写入 `~1`，或者当 StackWatermark 需要时写入合并后的水位值——高位的"水位标记"与 bit0 无关，因此 `local_poll_armed()` 只看 `(load_acquire(word) & 1) != 0`。
- `_polling_page`（`volatile uintptr_t`）：arm 时指向 `bad_page`（`PROT_NONE`），disarm 时指向 `good_page`（`PROT_READ`）。

`SafepointMechanism::default_initialize()` 在 VM 初始化时按页对齐预留两页（`reserved_address` 到 `reserved_address + page_size`），再分别 `protect`：bad page 无任何权限，good page 可读；因此 armed 时只要指令读取 bad page 就必然触发访问异常，而 disarm 时同一指令读 good page 得到任意可读值且不会改变程序状态。`poll_bit_only()`（某些平台或构建配置通过 `USE_POLL_BIT_ONLY` 选择）则连页面都不需要，字测试的汇编会不同。

`arm_local_poll(thread)` 的写顺序同样是"先 word 后 page"或由具体平台 `barrier_data` 决定，关键在最后的 `fence`；`arm_local_poll_release(thread)` 用 release store 给 handshake 的发起者一个更轻的武装方式。`disarm_local_poll(thread)` 注释明确：**只有线程自己能把自己的 poll 值从 armed 改成 disarmed**（任何让它更宽松的修改都由线程本人完成）——VMThread 和 handshaker 只能让它更严格（arm）。这是避免"别线程刚 disarm 又被新的 safepoint 请求追上来"竞态的核心权限约定，解决手段是下一节的二次检查。

### process(): The Slow Path

所有轮询入口命中后最终汇到 `SafepointMechanism::process()`（`safepointMechanism.cpp`）：

```cpp
// runtime/safepointMechanism.cpp 节选（语义整理）
void SafepointMechanism::process(JavaThread* thread, bool allow_suspend,
                                 bool check_async_exception) {
  OrderAccess::loadload();                      // 先读本地 poll，再读全局/handshake
  bool need_rechecking;
  do {
    assert(thread->thread_state() == _thread_in_vm, "illegal state");
    if (global_poll()) {
      OrderAccess::loadload();                  // block() 内的读不能越过 global_poll
      SafepointSynchronize::block(thread);      // 在 WaitBarrier 上等 end() 放行
    }
    StackWatermarkSet::on_safepoint(thread);    // 修复栈上与最前几帧的 oop
    need_rechecking = thread->handshake_state()->has_operation() &&
                      thread->handshake_state()->process_by_self(allow_suspend,
                                                                 check_async_exception);
  } while (need_rechecking);
  JFR_ONLY(Jfr::check_and_process_sample_request(thread);)
  update_poll_values(thread);                   // 重新确认是否 arm，必要时循环
}
```

要点：

- **循环处理**：处理完一个 handshake 或解除阻塞后，`global_poll()` 可能再次变真（例如 `end()` 与下一轮 `begin()` 挨得很近）；`continue` 保证线程不会带着已 arm 的 poll 直接返回 Java。
- **栈水位先处理**：`StackWatermarkSet::on_safepoint` 在 GC 真正扫栈之前修复仍在栈上的未处理 oop（Loom 虚拟线程的 chunk、C2 延迟着色的栈槽都靠这一步）。`process_by_self` 的返回值为真时只对应异步 handshake（例如挂起/异步异常），因为该操作可能把线程置为 `_thread_blocked`，所以需要回到循环顶部重新检查全局 safepoint。
- **C1 无 inline word 测试**：C1 的 `LIR_Assembler::safepoint_poll` 生成 `movptr poll_addr, [thread + polling_page]` 再 `testl rax, [poll_addr]`。disarmed 时读 good page 返回 0，指令正常后继续；armed 时 bad page 触发 SEGV，信号处理器调用 `SharedRuntime::handle_polling_page_exception()`，再转入 `JavaThread::handle_polling_page_exception()`。
- **缺页异常的返回地址**：处理器从 `Thread::current()` 的 `_anchor` 找到 `last_Java_pc` 所属的 `nmethod`，用 `nmethod::is_at_poll_or_poll_return(return_address)` 先确认位置，再用 `nm->is_at_poll_return(return_address)` 区分是普通轮询还是方法返回处的轮询。`poll_return` 路径先把 Java 返回值放进 `Handle`（防止后续处理触发 GC 让 oop 移动），再 `StackWatermarkSet::after_unwind` 与 `process_if_requested_with_exit_check`；普通 `poll` 会设置 `_at_poll_safepoint = true`，以 `check_asyncs = false` 处理同步请求，随后如果 `has_async_exception_condition()` 为真再决定是否解优化当前帧返回。

### Where Polls Are Placed

| 执行形态 | 轮询点 | 机制 |
| :-- | :-- | :-- |
| 模板解释器 | 字节码分派时（`dispatch_base` 的 `generate_poll` 路径）；命中后经 `_safept_table` 跳转到 `InterpreterRuntime::at_safepoint` | 测 `polling_word` bit0 |
| C2 / Graal 编译代码 | 循环回边（counted / non-counted loop）与方法返回处 | `MacroAssembler::safepoint_poll` 测 `polling_word` bit0；`safepoint_poll` 的 at-return 变体比较 `rsp` 与 `polling_word` |
| C1 编译代码 | 循环回边、方法返回、调用点（由 LIR assembler 决定） | 读取 `polling_page` 指向的字触发缺页，由信号处理器接住 |
| 线程状态转换 | `native → java`、`vm → java` 前 | `process_if_requested_with_exit_check` 直接测全局与 handshake 值 |
| 线程进入 native / 阻塞后返回 | `ThreadInVMfromNative`、`ThreadBlockInVM` 的 `should_process` | 状态栅栏 + `process_if_requested` |

为什么不在每条字节码或每条机器指令后轮询：轮询需要读线程本地内存、分支、维护 slow path 与 PC 表；若每条指令都插，代码膨胀与 IPC 退化得不偿失。方法返回与循环回边已能保证有界延迟（任何非有限循环都会经过回边，任何方法最终会返回），而 native 线程则通过状态转换点被覆盖。需要注意：C2 的循环轮询对**非计数循环**同样插入；`-XX:+UseCountedLoopSafepoints` 让计数循环在回边上的轮询更高效（默认值见 `globals.hpp`），但它只是放置策略的微调，不会改变"循环里必须有轮询"的语义。

### update_poll_values(): Disarm Safely

线程从 `process()` 返回前调用 `update_poll_values(thread)` 重新计算自己是否还需要保持 armed：

```cpp
// runtime/safepointMechanism.cpp 节选（语义整理）
void SafepointMechanism::update_poll_values(JavaThread* thread) {
  for (;;) {
    bool armed = has_pending_safepoint();
    intptr_t stack_watermark = StackWatermarkSet::lowest_watermark(thread);
    address bad_page = ...; address good_page = ...;
    if (prev_word == armed_value) {
      // was armed; now disarmed
      store_release(&thread->poll_data()->_polling_page, good_page);
      OrderAccess::fence();
      store_release(&thread->poll_data()->_polling_word, stack_watermark ...);
      OrderAccess::fence();
    } else {
      // was disarmed; arm now
      store_release(&thread->poll_data()->_polling_page, bad_page);
      OrderAccess::fence();
      store_release(&thread->poll_data()->_polling_word, armed_value);
      OrderAccess::fence();
    }
    if (!armed && has_pending_safepoint()) {
      continue;            // 刚 disarm，别的线程又 arm 了；不能直接返回 Java
    }
    break;
  }
}
```

`update_poll_values` 在写入前后还要按需执行 `OrderAccess::cross_modify_fence()`：线程可能在栈展开期间进入刚被 GC 并发线程处理/改写过入口的 nmethod，这个栅栏保证指令缓存/修改代码的可见性。这里的关键不是具体的 store 方向，而是 **disarm 之后的二次检查**：其他线程可能在当前线程写回 disarmed 值的瞬间 `arm_local_poll` 成功，如果直接返回就会漏掉新请求；循环重新计算 `has_pending_safepoint()`（`global_poll() || handshake_state()->has_operation() || Jfr::has_sample_request(thread)`），确保"最终返回 Java 时的 poll 状态"与"发出返回决定时的请求集合"一致。这也是注释里"only thread itself can disarm"得以成立的原因：别的线程无法在它检查之后把它降级，它只需对自己的降级负责。

![线程轮询机制](./img/safepoint-polling-mechanism-sketch.svg)

<p style="text-align: center;">图 3. 轮询机制：读法是上半看 polling_word 与 polling_page 两种模式，中部看解释器、C2、C1 三类轮询点如何汇入 process()，下半看 update_poll_values 如何安全 disarm。</p>

## Thread States and Safety Classification

VMThread 如何判断"这个线程不用等"？核心函数是 `safepoint_safe_with(JavaThreadState state, frame_anchor* anchor)`：

| 线程状态 | 运行中含义 | 对全局 safepoint 是否安全 | 原因 / 后续动作 |
| :-- | :-- | :-- | :-- |
| `_thread_in_Java` | 正在执行字节码或编译代码 | **不安全** | 必须跑到 poll/返回或状态切换点，进入 `block()` |
| `_thread_in_vm` | 已进入 VM，正在运行 C++ runtime 代码 | **不安全** | 在 VM 入口/出口或显式 `TransitionVMToJava` 前后检查；若长时间停留在 VM 内且不去 poll，会拖长 Reaching |
| `_thread_in_native` | 正在跑 native/JNI 代码 | **条件安全**：`last_Java_frame() == nullptr` 或 `frame_anchor()->walkable()` | 不强行暂停 native 线程；它返回 Java 时经 `transition_from_native` / `process_if_requested_with_exit_check` 再决定是否阻塞 |
| `_thread_in_native_trans` | native 返回 Java 的短转换窗口 | **不安全**（通常极短） | 进 `_thread_in_vm` 后 `process_if_requested`，要么立即阻塞，要么恢复 Java |
| `_thread_blocked` | 阻塞在 Mutex/条件/WaitBarrier | **安全** | 阻塞前已 `make_walkable`；若它是在 `SafepointSynchronize::block` 里阻塞，则算已到达 |
| `_thread_new` | 新建尚未进入 Java | 不在线程列表或很快转 `_thread_in_vm` | `Threads_lock` 冻结线程列表后不会出现新线程 |

需要强调：`_thread_in_native` 的线程虽然被判 safe，但**没有被物理暂停**——它可以继续执行 native 代码；只是若它通过 JNI 函数回调进 VM，第一步状态转换就会检查 `process_if_requested`，此时 safepoint 会让它停在 `block()` 里。JNI critical section 中的线程也同样是 safe 状态，只是 `ThreadSafepointState::account_safe_thread()` 在 `thread->in_critical()` 时会额外递增 `_current_jni_active_count`，该值会出现在 `jdk.SafepointBegin` 事件的 `jniCriticalThreadCount` 字段中；真正阻止 GC 搬移或需要与关键区协调的是 `GC_locker` 这套独立机制，而不是把它从 safepoint 等待名单里剔除。

### ThreadSafepointState

每个 `JavaThread` 自带一个 `ThreadSafepointState`（`runtime/safepoint.hpp`），字段大致含义：

- `_at_poll_safepoint`：本次停稳是否发生在编译代码的普通 poll（而不是 `poll_return`）；用于决定后续能否直接解优化/继续执行；
- `_safepoint_safe`：VMThread 在最近一次同步判定中是否已将其记为安全；
- `_safepoint_id`：线程自己阻塞时登记的 safepoint 编号，用于抵御旧轮次残留；
- `_next`：`synchronize_threads()` 中 `still_running` 待检查链表的链接。

`account_safe_thread()` 做三件事：递减 `_waiting_to_block`、按需累计 `_current_jni_active_count`、`thread->om_clear_monitor_cache()`（清 ObjectMonitor 的快速路径缓存，因为 safepoint 期间锁状态可能变化，旧的快速判断失效）。源码在 `SafepointSynchronize` 一侧还维护 `_safepoint_id` 与 `_safepoint_counter`，前者是"第几次同步完成"的递增编号，后者是"是否处于同步中"的奇偶锁存；`SafepointStateTracker` 监听状态变化用于 JFR/观测。

### Why Stack Walkability Matters

GC 扫栈依赖 `frame_anchor` 描述当前线程的 `last_Java_sp` / `last_Java_fp` / `last_Java_pc`。线程处于 `_thread_in_Java` 时这些信息由 compiled frame 的栈锚点提供；进入 native 时栈帧布局可能变化，所以代码必须在进入 native 前保存可遍历的锚点（`frame::set_sp`、`JavaFrameAnchor::set_last_Java_frame` 等）。`make_walkable()` 把这个锚点显式标成可遍历；如果某条 native 路径没有正确设置锚点，`last_Java_frame() == nullptr` 会让 VMThread 误以为它安全——GC 扫不到它的 Java 栈根，就会漏掉活对象。这也是为什么 `safepoint_safe_with` 对 `_thread_in_native` 的安全判定必须搭配 `frame_anchor()->walkable()` 而不是只看状态。

![线程状态与安全点判定](./img/safepoint-thread-states-sketch.svg)

<p style="text-align: center;">图 4. 线程状态与安全判定：读法是沿上排状态机看哪些状态直接记安全、哪些必须跑到 poll，再看 block() 的会合细节与 try_stable_load_state 的双重读取。</p>

## Thread-Local Handshakes

并非所有"需要某个线程配合"的事情都值得打开一次全局 safepoint。JDK 25 的线程本地 handshake 框架（`runtime/handshake.hpp`、`runtime/handshake.cpp`）提供更轻的选择：

```cpp
// runtime/handshake.hpp 节选（语义整理）
class HandshakeState {
 public:
  bool suspend(bool register_vthread_SR);
  bool resume(bool register_vthread_SR);
  bool has_operation() const;
  void add_operation(HandshakeOperation* op);   // 无锁 push 到 FilterQueue 并 arm poll
  bool process_by_self(bool allow_suspend, bool check_async_exception);
  bool try_process(HandshakeOperation* op);     // 发起方/VMThread 代执行入口
};
```

### Execution Paths

`Handshake::execute(HandshakeClosure* hs_cl, JavaThread* target)` 的流程：

1. 构造栈上的 `HandshakeOperation op(hs_cl, target, Thread::current())`，调 `target->handshake_state()->add_operation(&op)`；`add_operation()` 内部无锁 push 队列后顺带 `SafepointMechanism::arm_local_poll_release(target)`，让目标尽快看到；
2. 若当前线程**不是**目标线程，进入 `while (!op->is_completed())` 的 `try_process(op)` 循环：在 `HandshakeState::_lock` 保护下检查目标是否处于 `handshake_safe()`（condition 为终止、`_thread_in_native` 且栈可遍历、或 `_thread_blocked`）；若安全，则**发起方直接替目标执行** `do_thread()`；若不安全，等待目标自己跑到 poll；
3. 若当前线程**就是**目标线程，直接 `process_by_self()`：弹出队首操作，构造 `HandleMark`、`PreserveExceptionMark`（同步操作还带 `AsyncExceptionMark`），执行 `do_thread()` 后移除操作，再检查是否还有新操作；`process_by_self` 返回 true 表示"刚才执行了可能阻塞或影响状态的异步操作，应回外层 `process()` 继续处理";
4. 若要对**所有** Java 线程发 handshake（如 JVMCI/部分 runtime 工具），用 `Handshake::execute(HandshakeClosure*)`，它构造 `VM_HandshakeAllThreads` 交给 `VMThread::execute`；该 VM 操的 `evaluate_at_safepoint()` 返回 false，所以**不会触发全局 safepoint**，`VMThread` 只充当代执行/协调者，逐个 `attempt_process_handshake`。

### Safe, Unsafe, and Race Tightening

- **handshake-safe 不等于 safepoint-safe 的完整定义**：`handshake_safe(JavaThread*)` 固定用 `Inactive` 作为 `try_stable_load_state` 的期望编号，因为 handshake 的发起者不依赖全局 `_safepoint_counter`；一旦稳定读取到 `_thread_in_native`（栈可遍历）或 `_thread_blocked`，发起者就能安全代执行。
- **为什么发起方可以代执行**：目标在 native/blocked 时，它的 Java 栈不会移动、也不会碰自己的 handshake 队列；代执行线程持有 `HandshakeState::_lock`，目标线程的 `process_by_self` 同样要先获得 `_lock`，两者互斥。若目标已处理掉队列里的操作，`try_process` 发现 operation 已完成就退出。
- **挂起与恢复**：`JavaThread::java_suspend()` 调 `HandshakeState::suspend()`。若挂起的是当前线程，直接 `ThreadBlockInVM` 后 `do_self_suspend()`；否则发 `SuspendThreadHandshake`，其 `do_thread()` 调 `suspend_with_handshake()`：先 `set_suspended(true)` 并置 `_async_suspend_handshake`，再追加 `ThreadSelfSuspensionHandshake`，让目标在 `_thread_blocked` 状态下进入 `do_self_suspend()` 的 `_lock.wait_without_safepoint_check()` 循环。`resume()` 清 `_suspended` 并 `notify()` 唤醒目标，不需要 VMThread 参与，也不要求其他线程停住。因此 Java 层 `Thread.suspend()` / JVMTI `SuspendThread` 在现代 HotSpot 中**不产生 global safepoint**，`-Xlog:safepoint` 里不会出现它的记录。
- **monitor 清理**：`HandshakeForDeflation` 是一个只做 `om_clear_monitor_cache()` 的 `HandshakeClosure`，由 monitor deflation 流程按需发给线程，避免为清缓存而停整个世界。
- **手写 handshake 的常见坑**：`do_thread()` 内不得分配普通 Handle 而无局部 `HandleMark`（进入 handshake 已带 `HandleMark`，但深层调用仍要遵守 [Handles](/docs/CS/Java/JDK/JVM/Handles.md) 作用域）；不能在 handshake 里长时间阻塞，否则发起方的 `while` 会被拖住；异步异常操作会在 `HandshakeState::process_by_self` 后触发挂起/异常分发，调用方要允许 `process()` 的 `continue` 循环。

![全局 safepoint 与线程本地 handshake 对比](./img/safepoint-handshake-sketch.svg)

<p style="text-align: center;">图 5. 全局 safepoint 与线程本地 handshake 对比：读法是从左右两侧分别看屏障范围、发起者/代执行路径与典型用户，最后用底部口诀选择机制。</p>

## Diagnostics and Tuning

### Logs and JFR

| 工具 | 关键输出 / 用法 | 什么时候用 |
| :-- | :-- | :-- |
| `-Xlog:safepoint=info` | 每次停顿一行汇总：`Safepoint "name", Time since last, Reaching, At, Leaving, Total, Threads` | 看停顿频率与四段分解 |
| `-Xlog:safepoint=debug` | 增加同步启动细节（如 `wait barrier` 类型与线程数）；线程级细节用 `trace` 级别 | 看屏障与线程规模，定位同步卡点 |
| `-Xlog:safepoint+stats=info` | 表格：`VM Operation`、`[ threads: total initial_running ]`、`[ time: sync vmop total ]`、`page_trap_count` | 需要汇总/对比多轮停顿的抖动 |
| `-Xlog:vmthread=debug` | `Adding VM operation: ...`、操作完成信息 | 确认是谁在频繁请求 safepoint |
| `-Xlog:handshake=info` | `Handshake "name", Targeted threads: N, Executed by requesting thread: M, Total completion time: ...` | 排查挂起、JVMTI、deflation 等单线程停顿 |
| JFR | `jdk.SafepointBegin`（`safepointId`, `totalThreadCount`, `jniCriticalThreadCount`）、`jdk.SafepointStateSynchronization`（`initialThreadCount`, `runningThreadCount`, `iterations`）、`jdk.SafepointEnd`、`jdk.ExecuteVMOperation`、`jdk.SafepointLatency` | 录制并关联 GC/JVM 操作与线程状态事件 |
| `jcmd <pid> Thread.print` / `jstack` | 触发线程快照（内部是带 safepoint 的 `VM_ThreadDump` 或独立机制，视参数而定） | 现场栈，同时会制造一次可观测的 safepoint 请求 |

`-Xlog:safepoint+stats=info` 的表头每隔固定条数重复打印（本树是每 30 条），周期性长时间运行可用 `-Xlog:safepoint+stats:[outputfile]:none` 关掉 uptime 前缀并把输出落到文件，避免装饰符影响日志对齐。JFR 事件里的 `jdk.SafepointLatency` 不是同步阶段的分解，而是记录"线程采样后被要求到下次 safepoint 的延迟"，用来找"迟迟不到安全点"的线程。

### Tuning Knobs and Failure Modes

- **`-XX:+SafepointTimeout -XX:SafepointTimeoutDelay=<ms>`**：在 `Reaching safepoint` 超过阈值时输出仍然 running 的线程与 VM 栈。它不改变行为，只放大观测；定位卡住的线程后应修代码而不是长期打开。
- **`-XX:+AbortVMOnSafepointTimeout`**：需要立即 core dump 时使用，触发 fatal error。**不要在生产长期打开**，会造成主动崩溃。
- **`-XX:GuaranteedSafepointInterval=<ms>`**：JDK 25 默认 `0`，不产生周期 safepoint；设置正整数只用于测试/诊断，会强制 VMThread 周期性地插入 `SafepointALot` 或 handshake 测试操作，和真实的 GC/去优化 Safepoint 混在一起，不能用来"调优延迟"。
- **`-XX:+SafepointALot` / `-XX:+HandshakeALot`**：诊断开关，在 VMThread 空闲循环里按间隔制造测试 safepoint / handshake；`-XX:AbortVMOnSafepointTimeout` 常配合它们做回归测试。
- **`-XX:HandshakeTimeout=<ms>`**：诊断用，非零时对 handshake 完成时间设超时并进行诊断输出；排查挂起卡住时可临时配合 `-Xlog:handshake=debug`。

### Symptom to Cause

- **`Reaching safepoint` 很长，`At safepoint` 很短**：通常是某个或某几个 Java 线程迟迟不到 poll/状态切换点。查 `SafepointTimeout` 打印的线程栈与 `-Xlog:safepoint=debug` 的同步信息；常见原因是 `_thread_in_vm` 里跑了长循环、native 回调频繁进出但缺少状态转换、或某条编译代码在超长循环里没有正确回边轮询（检查 `UseCountedLoopSafepoints` 与生成的 nmethod）。
- **`At safepoint` 很长**：不是线程同步问题，而是 VM 操作本身慢——GC 停顿、去优化风暴、`VM_ThreadDump` 的栈遍历、`VM_PrintMetadata` 等。需要看对应的 GC 日志/JFR 事件（`ExecuteVMOperation` 的 operation name）。
- **`Leaving safepoint` 很长**：较少见，可能是 `disarm` 时大量线程在等待队列上被同时唤醒造成调度抖动，或 `Universe::heap()->safepoint_synchronize_end()` 在 GC 侧做了额外工作；看线程数与日志时间戳。
- **`Time since last` 很短、safepoint 极频繁**：看 `-Xlog:vmthread=debug` 的 `Adding VM operation` 名称；常见是 JFR 递归录制（JFR 自身会发 safepoint）、JIT 去优化、偏向锁撤销/类重定义；JDK 25 已无偏向锁机制，不应再归因于偏向锁撤销。
- **`{safepoint} ...` 日志里出现 `Application time: ...` 和 `Total time for which application threads were stopped: ...`**：G1/Parallel GC 的停顿日志格式与 `-Xlog:safepoint` 是两层不同来源（GC 自己的 pause 测点），不要和 `SafepointTracing` 的四段字段混在一起核对。

### A Minimal Experiment

用一个最简单的 `System.gc()` 验证四段日志与 JFR 对应关系：

```cpp
public class SafepointProbe {
    public static void main(String[] args) throws Exception {
        for (int i = 0; i < 3; i++) {
            System.gc();              // 触发带 safepoint 的 GC 操作
            Thread.sleep(200);
        }
        Thread t = new Thread(() -> {
            long acc = 0;
            for (int i = 0; i < 1_000_000_000; i++) acc += i;   // 有回边的热循环
            System.out.println(acc);
        });
        t.start();
        t.join();
    }
}
```

```bash
java -Xlog:safepoint=info -Xlog:safepoint+stats=info SafepointProbe 2>&1 | head -40
```

在 macOS/Linux 上会看到每轮 `Safepoint "G1CollectForAllocation"` 或 `Safepoint "G1PauseRemark"` 的 `Reaching/At/Leaving/Total` 分解；把 `-Xlog:safepoint` 换成 `-XX:StartFlightRecording` 并打开 JFR 事件表，可在 `jdk.SafepointBegin` 里用 `safepointId` 与 `jdk.SafepointEnd` 配对。注意：不同 GC 组合下，同一次 `System.gc()` 可能包含多个 VM 操作（如 `G1CollectForAllocation`、`G1PauseRemark`、`G1PauseCleanup`），每个都可能有自己的 safepoint 条目，别只看一行就下结论。

## LTS Differences at a Glance

| 版本区间 | 与本篇相关的差异 |
| :-- | :-- |
| JDK 8 | 观测主要靠 `-XX:+PrintSafepointStatistics`、`-XX:+PrintGCApplicationStoppedTime`、`-XX:+PrintGCTimeStamps`；无统一日志框架，也没有 handshake 框架（挂起仍走 safepoint/stop-the-world 协作）；x86 编译代码以保护页轮询为主 |
| JDK 11 | 统一日志落地，`-Xlog:safepoint=info`、`-Xlog:safepoint+stats` 取代旧 Print 开关；JDK 10+ 引入 thread-local handshake 的基础设施（JDK-8140620 等）开始承担挂起等单线程操作 |
| JDK 17 / 21 LTS | handshake 框架稳定用于挂起、JVMTI 与异步异常；StackWatermark 与轮询 word 结合，虚拟线程（JDK 21）的栈 chunk 进入 `on_safepoint` 修复路径；`-Xlog:handshake` 成为常用观测点 |
| JDK 25 | `GuaranteedSafepointInterval` 默认 0；`SafepointTracing` 输出 `Reaching/At/Leaving/Total`；C2/解释器用 `polling_word` 测试、C1 保留 page fault 路径；JFR 拆分 `SafepointBegin` / `SafepointStateSynchronization` / `SafepointEnd` |

> [!NOTE]
> 表格中的版本分界用于写文档/排查时快速定位"某个 flag 是否还存在"；精确源码口径以当前页锚定的 JDK 25 为准，查 8/11/17/21 时请重新对照对应 tag，不要假设 `polling_word`、`SafepointTracing` 四段字段或 handshake 结构在旧版本同样存在。

## Links

- [JVM](/docs/CS/Java/JDK/JVM/JVM.md)
- [Thread](/docs/CS/Java/JDK/JVM/Thread.md)
- [Handles](/docs/CS/Java/JDK/JVM/Handles.md)
- [frame](/docs/CS/Java/JDK/JVM/frame.md)
- [Deoptimization](/docs/CS/Java/JDK/JVM/Deoptimization.md)
- [GC](/docs/CS/Java/JDK/JVM/GC/GC.md)

## References

- [OpenJDK 25: runtime/safepoint.cpp](https://github.com/openjdk/jdk/blob/jdk-25.0.5-ga/src/hotspot/share/runtime/safepoint.cpp)
- [OpenJDK 25: runtime/safepointMechanism.cpp](https://github.com/openjdk/jdk/blob/jdk-25.0.5-ga/src/hotspot/share/runtime/safepointMechanism.cpp)
- [OpenJDK 25: runtime/vmThread.cpp](https://github.com/openjdk/jdk/blob/jdk-25.0.5-ga/src/hotspot/share/runtime/vmThread.cpp)
- [OpenJDK 25: runtime/handshake.cpp](https://github.com/openjdk/jdk/blob/jdk-25.0.5-ga/src/hotspot/share/runtime/handshake.cpp)
- [HotSpot Runtime Overview: Safepoints (OpenJDK Wiki)](https://wiki.openjdk.org/display/HotSpot/Safepoints)