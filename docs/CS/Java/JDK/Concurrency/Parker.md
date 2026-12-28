## Introduction

Java 层的 `LockSupport.park` / `unpark` 最终落到 HotSpot 的 `Parker`；而 `synchronized` / `Object.wait`、JVMTI 原始监视器以及 `Thread.sleep` 则使用另一套非常相似的 `ParkEvent` / `PlatformEvent`。两者都实现了「每线程一个 permit（许可）+ 等待/唤醒」的阻塞原语，但所属层次、生命周期和状态机不同：

- **`Parker`**：JSR166 / `java.util.concurrent.locks.LockSupport` 的底层支持；每个 `JavaThread` 内嵌一个 `Parker`，由平台相关的 `PlatformParker` 基类提供 `pthread_mutex_t` 与两个条件变量。
- **`ParkEvent`**：Java 层 monitor 同步（`ObjectMonitor`、JVMTI raw monitor、`ObjectSynchronizer::read_stable_mark`）与 `Thread.sleep` 的阻塞事件；类型稳定（type-stable）且永生（immortal），线程结束时归还 `EventFreeList` 供新线程复用。
- **`PlatformEvent` / `PlatformParker`**：POSIX 平台的真实实现，位于 JDK 25 的 `src/hotspot/os/posix/park_posix.hpp` 与 `os_posix.cpp`。共享代码 `src/hotspot/share/runtime/park.hpp` 只声明平台无关的 `Parker` 与 `ParkEvent`，并通过 `#include` 选择平台基类。

`park` 类似 `Object.wait` 但没有监视器所有权语义，`unpark` 类似 `notify` 但没有「必须先通知再等待」的丢失唤醒问题：`unpark` 会留下一个许可，下一次 `park` 直接消费返回。和 `wait` 一样，`park` 允许**伪唤醒**，调用方必须循环检查条件。JDK 25 源码注释还保留着长期目标：未来把 `Parker` 合并到 `ParkEvent`，目前两者仍有大量重复。

本篇基线与引文均来自 `jdk-25.0.5-ga` 的 HotSpot 源码：`src/hotspot/share/runtime/park.hpp`、`park.cpp`、`src/hotspot/os/posix/park_posix.hpp`、`os_posix.cpp`、`src/hotspot/share/prims/unsafe.cpp`、`src/hotspot/share/runtime/javaThread.cpp`、`thread.cpp` 与 `javaThread.hpp`。引文只标文件名与方法名，不写行号。

| 组件 | 所属 | 阻塞原语 | 主要使用者 |
| :-- | :-- | :-- | :-- |
| `Parker` + `PlatformParker` | `park.hpp` + `park_posix.hpp` / `os_posix.cpp` | `_counter`（0/1）+ mutex + 两个 condvar | `LockSupport.park/unpark`、`Unsafe.park/unpark`、AQS 等 JUC 同步器 |
| `ParkEvent` + `PlatformEvent` | `park.hpp` + `park_posix.hpp` / `os_posix.cpp` | `_event`（-1/0/1）+ `_nParked` + 一个 condvar | `ObjectMonitor`、JVMTI raw monitor、`Thread.sleep`、虚拟线程 unparker |
| `JavaThread::interrupt()` | `javaThread.cpp` | 依次 unpark 上三者 | Java 线程中断统一唤醒 `_SleepEvent`、`_parker()`、`_ParkEvent` |

<div style="text-align: center;">

![JavaThread 中的 Parker、ParkEvent 与 PlatformEvent 关系](./img/parker-javathread-events-sketch.svg)

<p style="text-align: center;">图 1. JavaThread 上的三类阻塞设施：LockSupport / Unsafe.park 走内嵌的 Parker（PlatformParker：_counter + mutex + 两个 condvar）；Thread.sleep 使用 _SleepEvent，ObjectMonitor / JVMTI raw monitor 使用 Thread::_ParkEvent（两者都是 ParkEvent → PlatformEvent：_event + _nParked + 单 condvar）；JavaThread::interrupt 同时 unpark 三者；ParkEvent 在线程构造时 Allocate、析构时 Release 回 EventFreeList，Parker 随 JavaThread 生命周期构造与析构</p>

</div>

## From Java to HotSpot: Unsafe and JavaThread

### LockSupport → Unsafe.park / unpark

`LockSupport` 是 Java 层门面：`park(Object blocker)` 先把 blocker 写入当前线程的 `parkBlocker` 字段，再调用 `UNSAFE.park(false, 0L)`；`parkNanos` / `parkUntil` 传入相对/绝对时间；`unpark(Thread)` 直接调用 `UNSAFE.unpark(thread)`。JDK 25 的 `Unsafe_Park` 与 `Unsafe_Unpark` 在 HotSpot C++ 侧如下：

```cpp
// share/prims/unsafe.cpp
UNSAFE_ENTRY(void, Unsafe_Park(JNIEnv *env, jobject unsafe,
                               jboolean isAbsolute, jlong time)) {
  HOTSPOT_THREAD_PARK_BEGIN((uintptr_t) thread->parker(), (int) isAbsolute, time);
  EventThreadPark event;

  JavaThreadParkedState jtps(thread, time != 0);
  thread->parker()->park(isAbsolute != 0, time);
  if (event.should_commit()) {
    const oop obj = thread->current_park_blocker();
    if (time == 0) {
      post_thread_park_event(event, obj, min_jlong, min_jlong);
    } else if (isAbsolute != 0) {
      post_thread_park_event(event, obj, min_jlong, time);
    } else {
      post_thread_park_event(event, obj, time, min_jlong);
    }
  }
  HOTSPOT_THREAD_PARK_END((uintptr_t) thread->parker());
} UNSAFE_END
```

- **嵌入式 `Parker`**：`JavaThread::parker()` 直接返回 `&_parker`；`Parker` 是 `JavaThread` 对象的一部分，不需要堆分配。`Unsafe_Park` 只操作当前线程，因此 `thread->parker()` 一定有效。
- **时间参数转换**：Java 层 `Unsafe.park(isAbsolute, time)` 约定 `isAbsolute == true` 时 `time` 是毫秒（epoch 毫秒），否则 `time` 是相对纳秒；`Unsafe_Park` 把 `isAbsolute` 转成 `bool`，原样把 `time` 传给 `Parker::park(isAbsolute, time)`。`time == 0` 表示无限等待。
- **JFR / 诊断**：`HOTSPOT_THREAD_PARK_BEGIN/END`、`JavaThreadParkedState` 与 `EventThreadPark` 记录 park 的 blocker、相对超时或绝对截止时间；`current_park_blocker()` 从 Java 侧 `Thread.parkBlocker` 字段读取，只在 `event.should_commit()` 时提交事件，不改变 Parker 的阻塞语义。
- **`Unsafe_Unpark` 的线程保护**：`jthread` 对应的 `JavaThread*` 可能正在退出，`Unsafe_Unpark` 先构造 `FastThreadsListHandle`，从 Java `Thread` 对象里以 acquire 语义读取仍存活的 `JavaThread*`，受 `ThreadsListHandle` 保护后才取 `thr->parker()` 并调用 `p->unpark()`。这就是 `park.hpp` 注释所说：`Parker` 仅在 `JavaThread` 保证存活时访问（当前线程，或线程受 `ThreadsListHandle` 保护）。

`JavaThread::interrupt()` 的注释直接列出三路唤醒：

```cpp
void JavaThread::interrupt() {
  ...
  // For Thread.sleep
  _SleepEvent->unpark();

  // For JSR166 LockSupport.park
  parker()->unpark();

  // For ObjectMonitor and JvmtiRawMonitor
  _ParkEvent->unpark();
}
```

### Events Owned by Thread / JavaThread

- `Parker _parker`：`JavaThread` 内嵌成员，构造时初始化 `PlatformParker`（mutex、两个 condvar），析构时由 `PlatformParker::~PlatformParker()` 销毁。
- `Thread::_ParkEvent`：`Thread` 构造时通过 `ParkEvent::Allocate(this)` 分配；用于 `ObjectMonitor`、JVMTI raw monitor 和 `ObjectSynchronizer::read_stable_mark`，同时充当 JVM 信号处理器的终止指示位——`Thread::~Thread()` 先 `ParkEvent::Release(_ParkEvent)`，再把 `_ParkEvent` 原子写为 `nullptr`，`has_terminated()` 就是 `Atomic::load(&_ParkEvent) == nullptr`。
- `_SleepEvent`：`JavaThread` 构造时 `ParkEvent::Allocate(this)`，供 `Thread.sleep` 使用；`JavaThread::~JavaThread()` 中 `ParkEvent::Release(_SleepEvent)` 并置 `nullptr`。
- **`ParkEvent` 的一个特殊实例**：虚拟线程 unparker 使用静态 `ObjectMonitor::_vthread_unparker_ParkEvent = ParkEvent::Allocate(nullptr)`，说明 `ParkEvent::Allocate` 接受 `Thread*` 为 `nullptr`（`AssociatedWith == nullptr`），只有「关联线程」才能在该事件上 park，但其他线程可以 unpark 一个可达的 `ParkEvent`。
- **`Thread::_ParkEvent` 的终止指示复用**：`Thread` 析构时先 Release 再置空；信号处理器只读 `has_terminated()` 判断线程是否已经终止，这是把 `_ParkEvent` 复用为终止标志的一个特殊设计，不能把 `_ParkEvent == nullptr` 当成普通未初始化事件。

`Parker` 与 `ParkEvent` 的选择不是偶然：`Parker` 更贴近 JSR166 的 permit 语义，需要 `trylock` 快速路径、两个 condvar（相对时间与绝对时间）以及 `_cur_index` 记录正在等待的条件变量；`ParkEvent` 则要满足 monitor 子系统的类型稳定要求——事件对象永远不能被 delete，线程退出后回收链表供新线程复用，且引用始终有效（即使关联线程已变化）。

## Parker and PlatformParker

### Shared Declaration

JDK 25 的 `park.hpp` 在平台选择处已改为引入 `park_posix.hpp`（Linux / AIX / BSD 走 POSIX 头，其他平台走 `OS_HEADER(park)`）：

```cpp
// share/runtime/park.hpp
#if defined(LINUX) || defined(AIX) || defined(BSD)
# include "park_posix.hpp"
#else
# include OS_HEADER(park)
#endif

class Parker : public PlatformParker {
 private:
  NONCOPYABLE(Parker);
 public:
  Parker() : PlatformParker() {}

  // For simplicity of interface with Java, all forms of park (indefinite,
  // relative, and absolute) are multiplexed into one call.
  void park(bool isAbsolute, jlong time);
  void unpark();
};
```

`Parker` 本身没有数据成员，所有平台状态来自基类 `PlatformParker`；`NONCOPYABLE` 禁止拷贝，因为内部有 `pthread_mutex_t` 和 `pthread_cond_t`。

### PlatformParker Layout and Initialization

```cpp
// os/posix/park_posix.hpp
class PlatformParker {
  NONCOPYABLE(PlatformParker);
 protected:
  enum {
    REL_INDEX = 0,
    ABS_INDEX = 1
  };
  volatile int _counter;
  int _cur_index;  // which cond is in use: -1, 0, 1
  pthread_mutex_t _mutex[1];
  pthread_cond_t  _cond[2]; // one for relative times and one for absolute
 public:
  PlatformParker();
  ~PlatformParker();
};
```

对应 `os_posix.cpp` 的构造与析构：

```cpp
PlatformParker::PlatformParker() : _counter(0), _cur_index(-1) {
  int status = pthread_cond_init(&_cond[REL_INDEX], _condAttr);
  assert_status(status == 0, status, "cond_init rel");
  status = pthread_cond_init(&_cond[ABS_INDEX], nullptr);
  assert_status(status == 0, status, "cond_init abs");
  status = pthread_mutex_init(_mutex, _mutexAttr);
  assert_status(status == 0, status, "mutex_init");
}

PlatformParker::~PlatformParker() {
  int status = pthread_cond_destroy(&_cond[REL_INDEX]);
  assert_status(status == 0, status, "cond_destroy rel");
  status = pthread_cond_destroy(&_cond[ABS_INDEX]);
  assert_status(status == 0, status, "cond_destroy abs");
  status = pthread_mutex_destroy(_mutex);
  assert_status(status == 0, status, "mutex_destroy");
}
```

细节：

- **`_counter`** 是受限的 0/1 许可：`0` 表示中性（无线程可运行/无许可），`1` 表示有许可（已 unpark 但尚未被消费）。
- **`_cur_index`** 是 `-1 / 0 / 1` 的「当前使用哪个条件变量」标记：`-1` 表示当前没有 park 在等待；`REL_INDEX(0)` 表示等待在相对时间条件变量上（也用于无限等待，源码注释 `arbitrary choice when not timed`）；`ABS_INDEX(1)` 表示等待在绝对时间条件变量上。读/写 `_cur_index` 都在 `_mutex` 保护下。
- **`_cond[2]`** 有两个条件变量：相对时钟的 `REL_INDEX` 用共享的 `_condAttr` 初始化（如果平台支持 `pthread_condattr_setclock`，`_condAttr` 被设成 `CLOCK_MONOTONIC`，避免系统时间跳变影响相对超时）；绝对时间的 `ABS_INDEX` 明确传 `nullptr`，使用默认实时时钟。`_mutexAttr` 则显式设为 `PTHREAD_MUTEX_NORMAL`，因为某些系统默认并非 normal mutex。
- **析构**：`PlatformParker::~PlatformParker()` 销毁两个条件变量和互斥量；这要求此时没有线程仍在该 `Parker` 上等待/持有锁，而 `Parker` 属于 `JavaThread`，随线程销毁而销毁，正常不会出现其他线程访问已销毁 `Parker` 的情况（访问方必须受 `ThreadsListHandle` 保护）。

## Parker::park

### Source Path

JDK 25 `os_posix.cpp` 的 `Parker::park` 核心路径：

```cpp
void Parker::park(bool isAbsolute, jlong time) {
  // Fast-path: return if permit available.
  // Atomic::xchg() has full barrier semantics.
  if (Atomic::xchg(&_counter, 0) > 0) return;

  JavaThread *jt = JavaThread::current();

  // Avoid state transitions if interrupted.
  if (jt->is_interrupted(false)) {
    return;
  }

  // Demultiplex time arguments.
  struct timespec absTime;
  if (time < 0 || (isAbsolute && time == 0)) { // don't wait at all
    return;
  }
  if (time > 0) {
    to_abstime(&absTime, time, isAbsolute, false);
  }

  // Enter safepoint region; Parker::mutex is a leaf-lock.
  // Never block on Threads_lock while holding Parker::mutex:
  // ThreadBlockInVM ctor/dtor may grab Threads_lock if safepoints pending.
  ThreadBlockInVM tbivm(jt);

  // Can't check interrupt state once _thread_blocked.
  // If interrupted since above, _counter will be > 0.
  // If can't get lock, interference arises from unparking: don't wait.
  if (pthread_mutex_trylock(_mutex) != 0) {
    return;
  }

  int status;
  if (_counter > 0) { // no wait needed
    _counter = 0;
    status = pthread_mutex_unlock(_mutex);
    assert_status(status == 0, status, "invariant");
    OrderAccess::fence();
    return;
  }

  OSThreadWaitState osts(jt->osthread(), false /* not Object.wait() */);
  assert(_cur_index == -1, "invariant");
  if (time == 0) {
    _cur_index = REL_INDEX; // arbitrary choice when not timed
    status = pthread_cond_wait(&_cond[_cur_index], _mutex);
    assert_status(status == 0 MACOS_ONLY(|| status == ETIMEDOUT),
                  status, "cond_wait");
  } else {
    _cur_index = isAbsolute ? ABS_INDEX : REL_INDEX;
    status = pthread_cond_timedwait(&_cond[_cur_index], _mutex, &absTime);
    assert_status(status == 0 || status == ETIMEDOUT,
                  status, "cond_timedwait");
  }
  _cur_index = -1;
  _counter = 0;
  status = pthread_mutex_unlock(_mutex);
  assert_status(status == 0, status, "invariant");
  OrderAccess::fence();
}
```

### Step-by-Step Reading

1. **无锁快路径先消费许可**：`Atomic::xchg(&_counter, 0) > 0`。xchg 原子读取并写 0，如果旧值是 1 就直接返回。源码注释强调依赖 xchg 的 full barrier 语义，因为这是对 `_counter` 的无锁更新。
2. **中断快速退出**：`jt->is_interrupted(false)`（`false` 表示不清除中断状态）为 true 时直接返回，不进入 `ThreadBlockInVM`，避免状态切换。注意这里返回时 `_counter` 已经被 xchg 成 0；它只是“提前返回”，不是“消费了许可”，但因为此时本来就没有等待许可，且中断条件已经满足，调用方会在检查中断/条件后重试或退出。
3. **时间参数分派**：`time < 0` 或 `isAbsolute && time == 0` 直接返回（“不等待”）；`time > 0` 先调用 `to_abstime(&absTime, time, isAbsolute, false)` 转换成 `timespec`。`time == 0` 且 `isAbsolute == false`（普通无限 park）不转换，走后面的 `pthread_cond_wait`。相对时间的 `time` 单位是纳秒，绝对时间的 `time` 单位是毫秒；绝对时间最终由 `unpack_abs_time` 拆成秒/纳秒。
4. **先进入 safepoint 再拿 parker 锁**：`ThreadBlockInVM tbivm(jt)` 将线程状态切换到 `_thread_blocked` 并处理 safepoint 协议。源码特别警告 `Parker::_mutex` 是经典 leaf-lock：**持有它时绝不能阻塞在 `Threads_lock` 上**，因为 safepoint 挂起时 `ThreadBlockInVM` 的构造和析构都可能获取 `Threads_lock`。所以先 `ThreadBlockInVM`，后 `pthread_mutex_trylock(_mutex)`。
5. **trylock 失败不等待**：如果 `pthread_mutex_trylock(_mutex) != 0`，说明有线程正在 `unpark` 并持有 `_mutex`，这是 unpark 干扰；直接返回即可。`unpark` 会把 `_counter` 置 1，即使当前 park 没等待，调用方重新检查条件/再次 park 时会消费许可。
6. **锁内二次检查 `_counter`**：拿到 `_mutex` 后若 `_counter > 0`，说明在快路径 xchg 到加锁之间发生了 unpark；将 `_counter = 0`、解锁、`OrderAccess::fence()` 后返回，无需阻塞。
7. **无等待时条件变量选择**：`OSThreadWaitState` 标记 OSThread 的等待状态（`false` 表示不是 Object.wait）；`assert(_cur_index == -1)`。`time == 0` 时选 `REL_INDEX`（无超时等待，注释说明“arbitrary choice when not timed”），`pthread_cond_wait`；超时场景按 `isAbsolute` 选 `ABS_INDEX` 或 `REL_INDEX`，调用 `pthread_cond_timedwait(&_cond[_cur_index], _mutex, &absTime)`。`_cond[index]` 的第二个参数与 `_mutex` 一起由 POSIX 条件变量原子释放/重获取。
8. **醒来后的收尾**：`_cur_index = -1`；`_counter = 0`；解锁；`OrderAccess::fence()`（源码称“Paranoia”，确保锁内/锁外路径与 Java 层访问正确交互）。即使是被 spurious wakeup 唤醒，也会清 `_counter = 0` 并返回，调用方必须重新检查条件，必要时重新 park。
9. **为什么每个 Parker 只有一个等待者**：`Parker` 属于单个 `JavaThread`，一个线程同一时刻只能执行一次 park；因此 `_cur_index` 可以是单值，`_cond` 每个索引也最多一个等待者，不需要等待队列或 waiter 节点。`unpark` 可以来自任意线程（甚至多次并发），但都只改 `_counter` / signal。

### Interrupt and Safepoint Notes

- `JavaThread::interrupt()` 会调用 `parker()->unpark()`，所以如果线程在 `ThreadBlockInVM` 之后才被中断，`_counter` 会变成 1，`unpark` 捕获到 `_cur_index` 后对相应条件变量 `signal`，等待中的 `pthread_cond_timedwait/wait` 返回；醒来后 `park()` 返回，调用方 `LockSupport.park` 返回并检查中断状态。`Parker::park` 自身不抛 `InterruptedException`，也不清中断标志；清除中断标志是 Java 层 `Thread.interrupted()` 的事。
- 源码注释提醒：进入 `_thread_blocked` 后不能再读 interrupt 状态（`is_interrupted` 的语义/可见性此时不适用），但如果在进入阻塞态之后才被中断，`JavaThread::interrupt()` 已经通过 `parker()->unpark()` 把 `_counter` 置 1 并 signal，因此阻塞仍会被打破。
- `OrderAccess::fence()` 在快路径之后的锁内消费路径、以及等待退出路径都出现；它保证 `_counter` 的无锁路径与加锁路径之间、以及 Java 层对 blocker/条件的访问之间有一致的内存序。不要把 `Atomic::xchg` 换成普通读写，也不要删掉解锁后的 fence。

## Parker::unpark

```cpp
void Parker::unpark() {
  int status = pthread_mutex_lock(_mutex);
  assert_status(status == 0, status, "invariant");
  const int s = _counter;
  _counter = 1;
  // must capture correct index before unlocking
  int index = _cur_index;
  status = pthread_mutex_unlock(_mutex);
  assert_status(status == 0, status, "invariant");

  // signal() after dropping lock for "immortal" Events:
  // avoids futile wakeups; rare premature return is benign because
  // victim re-tests condition and re-parks.
  if (s < 1 && index != -1) {
    status = pthread_cond_signal(&_cond[index]);
    assert_status(status == 0, status, "invariant");
  }
}
```

- **先在锁内完成状态更新**：读旧 `_counter` 到 `s`，把 `_counter` 置 1（幂等，旧值 1 仍是 1）；读 `_cur_index` 到局部 `index`。必须在解锁前捕获 `index`，因为解锁后 park 线程可能把 `_cur_index` 改成 -1。
- **只在“从无许可变为有许可且有等待者”时 signal**：条件 `s < 1 && index != -1`。`s < 1` 意味着之前没有许可（旧值为 0；正常不会为 -）；`index != -1` 意味着有一个等待者当前正在 `_cond[index]` 上。若旧 `_counter` 已经是 1（已有许可），或者 `index == -1`（等待者还没进入条件变量等待/已醒来），就不必 signal；等待者会在锁内二次检查 `_counter > 0` 或下一轮 park 看到许可。
- **解锁后 signal 的取舍**：源码注释说明对永生事件在释放锁后 signal 是安全的，可避免常见的“无谓唤醒”；极端情况下等待者可能提前从 `cond_wait` 返回（因为解锁到 signal 之间的竞态），但这是良性伪唤醒，等待者会重新检查条件并再次 park。不要在持有 `_mutex` 时 signal，也不要省略 `_cur_index` 快照。
- **无锁路径的竞争**：`unpark` 在 `pthread_mutex_lock(_mutex)` 上会与 park 的 trylock/条件等待互斥；如果 park 的 trylock 失败直接返回，`unpark` 仍会把 `_counter = 1` 留下许可；如果 park 在条件变量上等待，`unpark` 拿到锁后 `_cur_index` 已由 park 设置为 0/1，于是能 signal 到正确条件变量。

<div style="text-align: center;">

![Parker 的 _counter 许可与 _cur_index 条件变量状态机](./img/parker-state-machine-sketch.svg)

<p style="text-align: center;">图 2. Parker 状态机：_counter=0/1 是许可位，_cur_index=-1/0/1 指示当前等待的条件变量；park 先无锁 xchg 消费许可，中断或非法时间直接返回，ThreadBlockInVM 后 trylock 失败（unpark 正在操作）直接返回；锁内二次检查 _counter>0 消费并返回；否则按 time=0 / isAbsolute 选择 cond[REL_INDEX] 或 cond[ABS_INDEX] 等待，醒来清 _cur_index=-1、_counter=0 并 fence；unpark 锁内置 _counter=1、捕获旧 _cur_index，解锁后仅在旧 _counter<1 且有等待者时 signal 对应 cond</p>

</div>

## ParkEvent

本节先描述 `ParkEvent` 的生命周期与永生约束，再展开它继承的 `PlatformEvent` POSIX 状态机。

### ParkEvent: Type-Stable and Immortal

JDK 25 `park.hpp` 中的 `ParkEvent`：

```cpp
class ParkEvent : public PlatformEvent {
  private:
    ParkEvent * FreeNext ;
    Thread * AssociatedWith ;

  private:
    static ParkEvent * volatile FreeList ;
    static volatile int ListLock ;

  protected:        // Ensure dtor is never invoked
    ~ParkEvent() { guarantee (0, "invariant") ; }

    ParkEvent() : PlatformEvent() {
       AssociatedWith = nullptr ;
       FreeNext       = nullptr ;
    }

    void * operator new (size_t sz) throw();
    void operator delete (void * a) ;

  public:
    static ParkEvent * Allocate (Thread * t) ;
    static void Release (ParkEvent * e) ;
} ;
```

与旧版本相比，JDK 25 的 `ParkEvent` 已去掉 `ListNext`、`TState`、`Notified` 等 monitor 链表/通知相关字段，只保留 `FreeNext` 与 `AssociatedWith`；`nullptr` 也已在 JDK 25 源码中统一替代 `NULL`。`ParkEvent` 的核心不变式：

1. **类型稳定、永生**：析构函数 `guarantee(0, "invariant")`，`operator delete` 直接 `ShouldNotReachHere()`；事件对象从不被释放，因此任何 `ParkEvent*` 引用在生命周期内始终有效，即使它已不再关联原来的线程。
2. **一个线程最多关联一个 `ParkEvent`**：`Allocate(t)` 把 `AssociatedWith` 设为 `t`；只有关联线程可以在该事件上 `park()`，任何线程都可以对可达的 `ParkEvent` 调用 `unpark()`。
3. **线程退出归还 FreeList**：`Release(e)` 把 `AssociatedWith` 清为 `nullptr`，再以自旋锁保护压入全局 `FreeList`；新线程 `Allocate` 先尝试从 `FreeList` 弹出旧的 `ParkEvent`，没有才 `new ParkEvent()`。
4. **256 字节对齐**：`operator new` 申请 `sz + 256` 字节后向 256 取整，保证 `ParkEvent` 地址低 8 位为 0；源码注释解释这是为了让地址的最低字节为 0，同时提醒过度对齐可能造成缓存/内存 bank 访问不均衡，所以不能随意改对齐策略。
5. **`ParkEvent` 不单独实现 `park` / `unpark`**：它继承 `PlatformEvent` 的 `park()`、`park(millis)`、`park_nanos(nanos)` 与 `unpark()`；`ParkEvent` 负责生命周期、关联和 freelist，`PlatformEvent` 负责 POSIX 状态机。

`park.cpp` 的 Allocate / Release：

```cpp
ParkEvent * ParkEvent::Allocate (Thread * t) {
  ParkEvent * ev ;
  Thread::SpinAcquire(&ListLock);
  {
    ev = FreeList;
    if (ev != nullptr) {
      FreeList = ev->FreeNext;
    }
  }
  Thread::SpinRelease(&ListLock);

  if (ev != nullptr) {
    guarantee (ev->AssociatedWith == nullptr, "invariant") ;
  } else {
    ev = new ParkEvent () ;
    guarantee ((intptr_t(ev) & 0xFF) == 0, "invariant") ;
  }
  ev->reset() ;                     // courtesy to caller
  ev->AssociatedWith = t ;          // Associate ev with t
  ev->FreeNext       = nullptr ;
  return ev ;
}

void ParkEvent::Release (ParkEvent * ev) {
  if (ev == nullptr) return ;
  guarantee (ev->FreeNext == nullptr      , "invariant") ;
  ev->AssociatedWith = nullptr ;
  Thread::SpinAcquire(&ListLock);
  {
    ev->FreeNext = FreeList;
    FreeList = ev;
  }
  Thread::SpinRelease(&ListLock);
}
```

- 源码注释仍提到早期“CAS-based detach-modify-reattach idiom”设计，但 **JDK 25 实际实现使用 `Thread::SpinAcquire(&ListLock)` / `SpinRelease` 保护 freelist 的 push/pop**；旁边注释还记录了 `8028280`：在无内存管理的并发 freelist 上实现会严重泄漏，这也是改回自旋锁保护的背景。读代码时不要只看旧注释就以为是无锁栈。
- `Allocate` 会对拿到的事件调用 `ev->reset()`，把 `_event` 清 0（`PlatformEvent::reset()`），再设置 `AssociatedWith = t`；`_nParked` 在 `PlatformEvent` 构造器里已初始化为 0，线程正常退出时不会有等待者，所以复用安全。
- `Release` 的 `if (ev == nullptr) return;` 允许安全处理空事件；`FreeNext` 的 guarantee 确保事件不在两条 freelist 上被重复压入。
- `Thread::_ParkEvent` 在 `Thread` 构造时 `ParkEvent::Allocate(this)`，`JavaThread::_SleepEvent` 在 `JavaThread` 构造时 `ParkEvent::Allocate(this)`，线程析构时释放；`JavaThread::interrupt()` 分别 unpark 它们和 `_parker`。

### PlatformEvent State Machine

JDK 25 的 POSIX `PlatformEvent` 头文件（`park_posix.hpp`）：

```cpp
class PlatformEvent : public CHeapObj<mtSynchronizer> {
 private:
  double cachePad[4];        // Increase odds that _mutex is sole occupant of cache line
  volatile int _event;       // Event count/permit: -1, 0 or 1
  volatile int _nParked;     // Indicates if associated thread is blocked: 0 or 1
  pthread_mutex_t _mutex[1]; // Native mutex for locking
  pthread_cond_t  _cond[1];  // Native condition variable for blocking
  double postPad[2];
 protected:       // TODO-FIXME: make dtor private
  ~PlatformEvent() { guarantee(false, "invariant"); } // immortal so can't delete
 public:
  PlatformEvent();
  void park();
  int  park(jlong millis);
  int  park_nanos(jlong nanos);
  void unpark();
  void reset() { _event = 0; }
  int  fired() { return _event; }
};
```

字段与状态：

- **`_event`** 是受限范围信号量：`-1` 表示线程已阻塞（有 waiter）；`0` 表示中性（线程运行/就绪，可能已经被 signal 但尚未消费）；`1` 表示已 signaled（有许可）。三态允许检测部分误用。
- **`_nParked`** 指示关联线程是否正阻塞：0 或 1；只有关联线程可以 `park()`，所以最大为 1。
- **`cachePad[4]` / `postPad[2]`** 用于填充 cache line，降低 `_mutex` 与其他字段或相邻对象伪共享的概率。
- **`_mutex` 与 `_cond` 各一个**：与 Parker 不同，PlatformEvent 只有一个条件变量；`PlatformEvent::PlatformEvent()` 用 `_condAttr` 初始化 `_cond`（相对超时默认走 `_condAttr` 配置的时钟），用 `_mutexAttr` 初始化 `_mutex`。
- **受保护析构 `guarantee(false)`**：与源码注释 `immortal so can't delete` 对应；不能 delete 一个 `PlatformEvent`/`ParkEvent`。

#### Park: Untimed and Timed

`PlatformEvent::park()`（无限等待）：

```cpp
void PlatformEvent::park() {       // AKA "down()"
  // Transitions for _event:
  //   -1 => -1 : illegal
  //    1 =>  0 : pass - return immediately
  //    0 => -1 : block; then set _event to 0 before returning
  assert(_nParked == 0, "invariant");
  int v;
  // atomically decrement _event
  for (;;) {
    v = _event;
    if (Atomic::cmpxchg(&_event, v, v - 1) == v) break;
  }
  guarantee(v >= 0, "invariant");
  if (v == 0) { // hard way by blocking ...
    int status = pthread_mutex_lock(_mutex);
    assert_status(status == 0, status, "mutex_lock");
    guarantee(_nParked == 0, "invariant");
    ++_nParked;
    while (_event < 0) {
      // OS-level "spurious wakeups" are ignored
      status = pthread_cond_wait(_cond, _mutex);
      assert_status(status == 0 MACOS_ONLY(|| status == ETIMEDOUT),
                    status, "cond_wait");
    }
    --_nParked;
    _event = 0;
    status = pthread_mutex_unlock(_mutex);
    assert_status(status == 0, status, "mutex_unlock");
    OrderAccess::fence();
  }
  guarantee(_event >= 0, "invariant");
}
```

- 原子 CAS 循环把 `_event` 减 1，直到成功；`v` 是减之前的值。若 `v == 1`，从 1 变 0，直接返回（消费已有许可）；若 `v == 0`，从 0 变 -1，走阻塞路径；`v == -1` 会触发 `guarantee(v >= 0)`（同一事件上不允许第二个 parker）。
- 阻塞路径持 `_mutex` 后 `++_nParked`，在 `while (_event < 0)` 循环中 `pthread_cond_wait`，忽略 OS 级伪唤醒（醒来时 `_event` 仍为 -1 就继续等）；被 unpark 后 `_event` 变为 1 或 0，循环退出；`--_nParked`，把 `_event = 0`（消费/清除许可），解锁并 `OrderAccess::fence()`。
- **状态转移**：`0 → -1` 阻塞；`1 → 0` 立即返回；`-1` 下 unpark 把 `_event` 改成 1（或 0），醒来后统一置 0。`park` 返回后 `_event` 一定非负（`guarantee(_event >= 0)`）。

`park(long millis)` 与 `park_nanos(long nanos)`：

```cpp
int PlatformEvent::park(jlong millis) {
  return park_nanos(millis_to_nanos_bounded(millis));
}
int PlatformEvent::park_nanos(jlong nanos) {
  assert(nanos > 0, "nanos are positive");
  assert(_nParked == 0, "invariant");
  int v;
  for (;;) {
    v = _event;
    if (Atomic::cmpxchg(&_event, v, v - 1) == v) break;
  }
  guarantee(v >= 0, "invariant");
  if (v == 0) { // hard way by blocking ...
    struct timespec abst;
    to_abstime(&abst, nanos, false, false);
    int ret = OS_TIMEOUT;
    int status = pthread_mutex_lock(_mutex);
    assert_status(status == 0, status, "mutex_lock");
    guarantee(_nParked == 0, "invariant");
    ++_nParked;
    while (_event < 0) {
      status = pthread_cond_timedwait(_cond, _mutex, &abst);
      assert_status(status == 0 || status == ETIMEDOUT,
                    status, "cond_timedwait");
      if (status == ETIMEDOUT) break;
    }
    --_nParked;
    if (_event >= 0) {
      ret = OS_OK;
    }
    _event = 0;
    status = pthread_mutex_unlock(_mutex);
    assert_status(status == 0, status, "mutex_unlock");
    OrderAccess::fence();
    return ret;
  }
  return OS_OK;
}
```

- `park(millis)` 先把毫秒通过 `millis_to_nanos_bounded` 转成纳秒再调 `park_nanos`；`park_nanos` 要求 `nanos > 0`，因此 `PlatformEvent::park(jlong millis)` 的调用约定是 `millis > 0`；无限等待应调用无参 `park()`，不要把 `0` 传进 `park(millis)`。`millis_to_nanos_bounded` 上限 `MAX_SECS = 100000000` 秒（约 3.17 年），超大 timeout 被截断到该上界。
- `to_abstime(&abst, nanos, false, false)` 使用相对时间，`isRealtime=false`，在平台支持时用 `_condAttr` 关联的 `CLOCK_MONOTONIC`；`park_nanos` 的 `ret` 初始为 `OS_TIMEOUT`，如果 `pthread_cond_timedwait` 返回 `ETIMEDOUT` 提前 break，若 `_event >= 0`（超时前发生了 unpark）则把 `ret` 改为 `OS_OK`；否则返回 `OS_TIMEOUT`。无论哪种情况退出前都把 `_event = 0`（消费掉可能的许可）并解锁 + fence。
- `park()` 无超时版本在 `pthread_cond_wait` 返回后也是循环检查 `_event < 0`，所以 OS 级伪唤醒不会导致提前返回；但 `park()` 本身仍被定义为允许伪唤醒，调用方不能依赖 park 返回代表条件已满足。

#### Unpark: -1 → 1

```cpp
void PlatformEvent::unpark() {
  // Transitions for _event:
  //    0 => 1 : just return
  //    1 => 1 : just return
  //   -1 => either 0 or 1; must signal target thread
  //         That is, we can safely transition _event from -1 to either 0 or 1.
  // ...
  // Note: Forcing a transition from "-1" to "1" on an unpark() means
  // that it will take two back-to-back park() calls for the owning
  // thread to block. This has the benefit of forcing a spurious return
  // from the first park() call after an unpark() call ...
  if (Atomic::xchg(&_event, 1) >= 0) return;

  int status = pthread_mutex_lock(_mutex);
  assert_status(status == 0, status, "mutex_lock");
  int anyWaiters = _nParked;
  assert(anyWaiters == 0 || anyWaiters == 1, "invariant");
  status = pthread_mutex_unlock(_mutex);
  assert_status(status == 0, status, "mutex_unlock");

  // signal() after dropping the lock for "immortal" Events ...
  if (anyWaiters != 0) {
    status = pthread_cond_signal(_cond);
    assert_status(status == 0, status, "cond_signal");
  }
}
```

- `Atomic::xchg(&_event, 1)` 无条件把 `_event` 设为 1，返回旧值；旧值 `>= 0`（0 或 1）说明本来没有阻塞等待者，直接返回；旧值 `-1` 说明有线程阻塞，才进入加锁读取 `_nParked`、解锁后 `pthread_cond_signal`。
- 源码注释指出 `-1 → 1` 的强制转换意味着：一次 unpark 之后，关联线程需要连续两次 park 才会真正阻塞——第一次 park 把 1 消费成 0 立即返回（表现为一次 spurious return），第二次 park 才从 0 变 -1 阻塞。这个设计用于**暴露调用方没有在循环中检查条件**的问题：即使多了这一次提前返回，正确写法也会重新检查条件并再次 park；对象监视器、Mutex/Monitor 和 `JavaThread::sleep` 都是循环检查条件。
- `unpark` 同样在释放 `_mutex` 后再 `pthread_cond_signal`，避免无谓唤醒；极端情况下可能让等待者提前返回，但 benign，等待者会重新检查 `_event` 并重新等待。
- **与 Parker::unpark 的对比**：Parker 的 `_counter` 是 0/1，`unpark` 锁内读旧 `_counter`、置 1、捕获 `_cur_index`，解锁后条件 `s < 1 && index != -1` 才 signal；PlatformEvent 用 `xchg(-1→1)` 判断是否需要 signal，`unpark` 无需 lock 就能处理 `0/1 → 1` 的快速路径，只有旧值 -1 才 lock 读 `_nParked`。

<div style="text-align: center;">

![PlatformEvent 的 _event 三态与 ParkEvent 永生/FreeList 生命周期](./img/parker-parkevent-sketch.svg)

<p style="text-align: center;">图 3. PlatformEvent 与 ParkEvent：PlatformEvent._event 在 0/1/-1 三态间转移——park 原子减 1，1→0 直接返回，0→-1 阻塞并通过 _nParked + _cond 等待；unpark 用 xchg 将 _event 置 1，旧值 >=0 直接返回，旧值 -1 才锁内读 _nParked 并在解锁后 signal；超时返回 OS_TIMEOUT、被唤醒返回 OS_OK，退出前统一 _event=0 并 fence；ParkEvent 永生、256 字节对齐，Thread/JavaThread 构造时 Allocate、析构时 Release 到 EventFreeList 复用</p>

</div>

## Comparing Parker and ParkEvent

| 维度 | `Parker` / `PlatformParker` | `ParkEvent` / `PlatformEvent` |
| :-- | :-- | :-- |
| 典型使用者 | `LockSupport.park/unpark`、`Unsafe.park/unpark`、AQS 等 JUC 同步器 | `ObjectMonitor`、`JVMTI raw monitor`、`ObjectSynchronizer::read_stable_mark`、`Thread.sleep`、虚拟线程 unparker |
| 归属与生命周期 | 每个 `JavaThread` 内嵌一个 `_parker`，随 `JavaThread` 构造/析构 | 类型稳定、永生；`Thread::_ParkEvent` 与 `JavaThread::_SleepEvent` 在线程构造时 `Allocate`，析构时 `Release` 到 `EventFreeList`；不 delete |
| POSIX 基类 | `PlatformParker`：`pthread_mutex_t` + 2 个 `pthread_cond_t`（REL_INDEX / ABS_INDEX） | `PlatformEvent`：`pthread_mutex_t` + 1 个 `pthread_cond_t` |
| 状态字段 | `volatile int _counter`（0/1）+ `int _cur_index`（-1/0/1） | `volatile int _event`（-1/0/1）+ `volatile int _nParked`（0/1） |
| 快速路径 | `Atomic::xchg(&_counter, 0) > 0` 直接返回；trylock 失败直接返回 | CAS 循环将 `_event` 减 1；v==1 返回；unpark `Atomic::xchg(&_event, 1) >= 0` 直接返回 |
| 时间支持 | `park(isAbsolute, time)`：同时支持无限、相对纳秒、绝对毫秒，按需选择 REL/ABS cond | 无参 `park()` 无限；`park(millis)` → `park_nanos(nanos)` 单条件变量，超时返回 `OS_TIMEOUT` / `OS_OK` |
| 唤醒路径 | 锁内设置 `_counter=1` 并捕获 `_cur_index`，解锁后按 `s<1 && index!=-1` signal | `xchg` 置 1；旧值 -1 时锁内读 `_nParked`，解锁后 signal；`-1→1` 强制第一次 park spurious return |
| 中断协作 | `JavaThread::interrupt()` 调 `parker()->unpark()`；`park` 提前检查 `is_interrupted(false)`，不抛异常 | `JavaThread::interrupt()` 调 `_ParkEvent->unpark()` / `_SleepEvent->unpark()`；`LockSupport` 层检查中断状态 |
| 线程安全约束 | 仅关联线程 park；unpark 方需用 `ThreadsListHandle` 保护 `JavaThread*`；`_mutex` 是 leaf-lock | 仅关联线程 park；任意线程可 unpark 可达事件；freelist 用 `Thread::SpinAcquire(&ListLock)` 保护 |
| 内存/布局 | 随 `JavaThread` 对象内嵌，无单独对齐策略 | `operator new` 向 256 字节对齐；`FreeNext`/`AssociatedWith`；析构 `guarantee(false)`，`delete` 不可用 |
| 源码注释中的演进方向 | 未来希望移除 Parker 改用 ParkEvent，二者存在大量重复；Parker 快速路径破坏封装，合并仍是 future project | 同左；JDK 25 已移除旧 `ListNext/TState/Notified` 字段，保留 `FreeNext/AssociatedWith` |

两者共同点：都只允许单个关联线程 park；任何线程可 unpark；park 允许伪唤醒，调用方必须在循环中重新检查条件；都在解锁后 signal 以避免无谓唤醒；都用 `OrderAccess::fence()` 让锁内/锁外/Java 层访问的正确内存序成立。

## Platform and Version Notes

| 版本 / 维度 | 说明 |
| :-- | :-- |
| JDK 8 / 11 / 17 | Java 层 `LockSupport` / `Parker` / `ParkEvent` 的基本模型稳定；HotSpot 源码位置和细节随平台头文件拆分演进 |
| JDK 21 | 虚拟线程引入后，`ObjectMonitor` 增加虚拟线程 unparker 的 `ParkEvent`（`_vthread_unparker_ParkEvent`）；本页事实以 JDK 25 源码为准 |
| JDK 25（本页基线 `jdk-25.0.5-ga`） | POSIX 平台头文件为 `src/hotspot/os/posix/park_posix.hpp`（共享 `park.hpp` 在 Linux/AIX/BSD 条件下包含它），实现位于 `os_posix.cpp`；`PlatformEvent` 有 `park()`、`park(long)`、`park_nanos(long)`；`ParkEvent` 只有 `FreeNext` / `AssociatedWith` + `FreeList` / `ListLock`，Allocate/Release 用 `Thread::SpinAcquire/SpinRelease`；`PlatformParker` 用 `_condAttr` 初始化相对时间 cond、`nullptr` 初始化绝对时间 cond；`Unsafe_Park` 包 `JavaThreadParkedState` 与 JFR `EventThreadPark` |

不要把旧博客/旧版本文档中的 `park.hpp` 字段列表（如 `ListNext`、`TState`、`Notified`）、旧路径 `os/posix/os_posix.hpp` 或旧注释里的 CAS freelist 描述直接套到 JDK 25；本页已按本地 `jdk-25.0.5-ga` 源码核对。

## Pitfalls Checklist

1. **park/unpark 是 permit 模型，不是计数信号量**：多个 `unpark` 只要没有消费者就合并成一个许可（`_counter` / `_event` 只有 0/1 或 -1/0/1）；`unpark` 先于 `park` 会留下许可让下一次 `park` 立即返回；`park` 允许伪唤醒，调用方必须写成 `while (!condition) LockSupport.park(...)`，不能假设一次 park 返回就代表条件成立。
2. **`Parker::park` 的时间单位**：`isAbsolute == false` 时 `time` 是**相对纳秒**，`isAbsolute == true` 时 `time` 是**绝对 epoch 毫秒**；`time == 0` 表示无限等待，`time < 0` 或 `isAbsolute && time == 0` 直接返回不等待。不要把毫秒/纳秒或相对/绝对传反。
3. **`PlatformEvent::park(millis)` 只用于正超时**：`park(millis)` 转纳秒后调用 `park_nanos`，后者 `assert(nanos > 0)`；无限等待应调用无参 `park()`，不要传 `0` 给 `park(millis)`。超大毫秒会被 `millis_to_nanos_bounded` 截断到 `MAX_SECS`（约 3.17 年）。
4. **中断不由 park 抛出**：`Parker::park` 不抛 `InterruptedException`；`JavaThread::interrupt()` 通过 `parker()->unpark()` / `_SleepEvent->unpark()` / `_ParkEvent->unpark()` 唤醒等待；`park` 只提前检查 `jt->is_interrupted(false)`（不清除标志）。Java 层线程被中断后应自行检查中断状态，需要清除时调用 `Thread.interrupted()`。
5. **`_mutex` 是 leaf-lock**：持有 `Parker::_mutex` 时不能阻塞在 `Threads_lock` 上；`ThreadBlockInVM` 的构造/析构在 safepoint 挂起时可能获取 `Threads_lock`，所以 `Parker::park` 先进入 `ThreadBlockInVM` 再 trylock；不要在 `_mutex` 内增加可能 safepoint/阻塞的操作。
6. **trylock 失败是正常路径**：`pthread_mutex_trylock(_mutex) != 0` 表示有 unpark 正在操作，Parker 不等待而是直接返回；不要改成 `pthread_mutex_lock`，否则会和 unpark 的锁顺序/leaf-lock 约束冲突，也会增加无谓阻塞。
7. **`Parker::unpark` 的 `index` 快照和锁外 signal**：必须在释放 `_mutex` 前读 `_cur_index`（解锁后 park 线程会改为 -1）；signal 应在解锁后、仅在 `s < 1 && index != -1` 时发出。不要为了让“唤醒更及时”把 signal 移进锁内或删掉条件，注释已说明这会导致无谓唤醒/竞争。
8. **`ParkEvent` 永生，不能 delete**：析构 `guarantee(false)`、`operator delete` 是 `ShouldNotReachHere()`；线程退出只能 `Release` 回 `FreeList`，不能 delete 或栈上创建 `ParkEvent`；引用在事件复用后仍有效，但调用方必须容忍关联线程变化和伪唤醒。
9. **Freelist 不是无锁 CAS 栈**：JDK 25 `Allocate` / `Release` 用 `Thread::SpinAcquire(&ListLock)` 保护；旧注释提到的 CAS detach-modify-reattach 是历史设计，且注释记录了 `8028280` 的泄漏教训。不要按旧注释推断当前实现是无锁的。
10. **`ParkEvent` 的 256 字节对齐有约束**：`operator new` 申请 `sz + 256` 并向下取整到 256 倍数；这影响地址低位编码/缓存行为，不要用普通 `new` 或自定义池绕过对齐要求，也不要修改对齐策略除非理解 Niagara 等平台的内存 bank 影响。
11. **`PlatformEvent` `_event` 三态转移**：park CAS 把 `_event` 减 1，`1→0` 直接返回、`0→-1` 阻塞；unpark 的 xchg 把 `_event` 置 1，旧值 `>=0` 直接返回，只有旧值 `-1` 才锁内检查 `_nParked` 并 signal；`-1→1` 强制第一次 park 提前返回一次，用于暴露没有循环检查条件的 bug，不是实现错误。
12. **`PlatformEvent` 超时与 `_event` 收尾**：`park_nanos` 超时返回 `OS_TIMEOUT`，超时前被 unpark 则返回 `OS_OK`；退出前都把 `_event = 0` 并解锁 + `OrderAccess::fence()`。即使超时，也要消费/清理许可，不能以为超时就没有修改 `_event`。
13. **Parker 与 ParkEvent 不要混用**：`LockSupport`/AQS 用 `JavaThread::_parker`；`ObjectMonitor` / JVMTI raw monitor 用 `Thread::_ParkEvent`；`Thread.sleep` 用 `_SleepEvent`；`ObjectSynchronizer::read_stable_mark` 也依赖 `_ParkEvent`。`Thread::_ParkEvent` 还被用作终止指示位（`has_terminated()` 检查是否为 `nullptr`），不要把它和 `Parker` 或 `_SleepEvent` 的唤醒状态混为一谈。
14. **访问 `JavaThread*` 必须受保护**：`Unsafe_Unpark` 用 `FastThreadsListHandle` 保护 `JavaThread*` 后再 `parker()->unpark()`；`Parker` 只应在当前线程或受 `ThreadsListHandle` 保护的目标线程上访问。`PlatformParker` 析构时销毁 mutex/cond，若仍有其他线程访问就是 use-after-free。
15. **旧源码路径/字段名不要照抄**：JDK 25 POSIX 头文件是 `park_posix.hpp`，旧文档中的 `os_posix.hpp` / `ListNext` / `TState` / `Notified` 已不再对应 JDK 25 `park.hpp` 的 `ParkEvent` 定义；改动 HotSpot 相关代码前先核对 `jdk-25.0.5-ga` 源码。

## Links

- [Lock](/docs/CS/Java/JDK/Concurrency/Lock.md)
- [AQS](/docs/CS/Java/JDK/Concurrency/AQS.md)
- [synchronized](/docs/CS/Java/JDK/Concurrency/synchronized.md)
- [Thread](/docs/CS/Java/JDK/Concurrency/Thread.md)
- [VirtualThread](/docs/CS/Java/JDK/Concurrency/VirtualThread.md)
- [Concurrency](/docs/CS/Java/JDK/Concurrency/Concurrency.md)

## References

1. [OpenJDK jdk25u: park.hpp (jdk-25.0.5-ga)](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/hotspot/share/runtime/park.hpp)
2. [OpenJDK jdk25u: park.cpp (jdk-25.0.5-ga)](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/hotspot/share/runtime/park.cpp)
3. [OpenJDK jdk25u: park_posix.hpp (jdk-25.0.5-ga)](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/hotspot/os/posix/park_posix.hpp)
4. [OpenJDK jdk25u: os_posix.cpp (jdk-25.0.5-ga)](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/hotspot/os/posix/os_posix.cpp)
5. [OpenJDK jdk25u: unsafe.cpp (jdk-25.0.5-ga)](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/hotspot/share/prims/unsafe.cpp)
6. [Java SE 25 API: java.util.concurrent.locks.LockSupport](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/locks/LockSupport.html)