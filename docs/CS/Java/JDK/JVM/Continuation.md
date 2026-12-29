## Introduction

Continuation（续延）是 `jdk.internal.vm.Continuation` 这个类所描述的一段**可以从中间暂停、之后再从暂停点继续**的执行：它的调用栈不常驻在 OS 线程栈上，而是冻结成堆上的一个或几个 `StackChunk` 对象。虚拟线程就是「Continuation + 调度器」的组合——`VirtualThread` 的任务跑在一个 `VThreadContinuation extends Continuation` 里，调度器只负责把 `cont.run()` 挂到某个载体线程上。

读这套机制只需要抓住三个对象与两个动词：

| 对象 | 在哪 | 角色 |
| :-- | :-- | :-- |
| `jdk.internal.vm.Continuation`（Java oop） | Java 堆 | 续延的身份：`scope`、`target`、`tail`（栈块链头）、`parent` / `child`、`done`、`mounted` 等 |
| `ContinuationEntry`（C++ struct） | 载体线程栈上，位于 `enterSpecial` 帧内 | 描述「此刻挂在线程上的这一段续延」：`parent` entry、`cont` oop、`chunk`、`argsize`、`pin_count` 等 |
| `StackChunk`（Java oop，`stackChunkOopDesc`） | Java 堆 | 冻结后的栈段：头部元数据 + 一段原始栈字（帧与栈参数），通过 `parent` 串成链 |

> [!NOTE]
> 本篇以 `jdk-25.0.5-ga` 的 HotSpot 实现为基线，源码集中在 `jdk.internal.vm.Continuation`（Java 侧）、`hotspot/share/runtime/continuation*.{hpp,cpp}`、`oops/stackChunkOop.*`、`oops/instanceStackChunkKlass.*` 与 `cpu/x86/sharedRuntime_x86_64.cpp` 的两个桩生成函数。`StackChunk` 的数据布局、标志位与 GC 协议单独成篇，见 [StackChunk](/docs/CS/Java/JDK/JVM/StackChunk.md)。源码引文只标文件名与函数名，不引行号。
>
> - 基线：`jdk-25.0.5-ga`；`VMContinuations` 是 experimental 产品开关（`product_pd(bool, VMContinuations, EXPERIMENTAL, ...)`），`Continuations::enabled()` 直接返回它。
> - `UseContinuationFastPath` 是产品开关，默认 `true`；`LoomDeoptAfterThaw`、`VerifyContinuations` 是 develop 开关，默认 `false`。
> - 源码中的「栈字」一律是 machine word（64 位平台上 4 字节的 narrowOop 占半个 word，按 slot 计）。

动词有两个：

- **freeze**（冻结）：把当前载体线程栈上属于这个 continuation 的帧逐段搬进 `StackChunk`，然后把线程栈指针弹回 `ContinuationEntry` 之上，让载体线程继续干别的。
- **thaw**（解冻）：把 `StackChunk` 里的帧重新放回载体线程栈，并从上次暂停的位置继续执行。

围绕这两个动词还有第三个动作 **preempt**（强制冻结）：JDK 24 的 JEP 491 之后，虚拟线程在 `monitorenter` 与 `Object.wait` 里不再通过 pinning 卡住载体线程，而是由 `Continuation::try_preempt` 主动把栈冻起来、把虚拟线程排进 monitor 的等待队列。

<div style="text-align: center;">

![Continuation 的三个对象与两块内存](./img/continuation-objects-sketch.svg)

<p style="text-align: center;">图 1. 三个对象与两块内存：Continuation 在堆上、ContinuationEntry 在载体线程栈上、StackChunk 是堆上的链式栈段，freeze 与 thaw 在栈和 chunk 之间搬运帧</p>

</div>

三者的关系可以概括成一句话：**线程栈上只有当前挂着的那一段（由 `ContinuationEntry` 标出边界），其余部分全部以 `StackChunk` 链的形式住在堆里**。所以 GC 能扫描一个「活着但没在跑」的虚拟线程，靠的是遍历 chunk 里的帧而不是线程栈；而一个从不 yield 的 continuation 只有一个空 `tail` 和一个栈上的 entry。

## Object Model

### The Java Side: Continuation

Java 侧的核心字段与生命周期都在 `Continuation.java` 里，HotSpot 通过 `continuationJavaClasses.cpp` 里的一组偏移量直接读写它们：

```java
    private final Runnable target;

    private final ContinuationScope scope;
    private Continuation parent; // null for native stack
    private Continuation child; // non-null when we're yielded in a child continuation

    private StackChunk tail;

    private boolean done;
    private volatile boolean mounted;
    private Object yieldInfo;
    private boolean preempted;

    private Object[] scopedValueCache;
```

字段的语义要按生命周期读，而不是按名字读：

- `tail` 指向**最新冻结出来的那个 chunk**（栈顶所在的 chunk），它是 chunk 链的头；一个还没启动过的 continuation 的 `tail == null`，`isStarted()` 就是这个判断。
- `parent` / `child` 不是线程父子关系，而是**续延嵌套关系**：当内层 continuation 向外层 scope yield 时，控制权沿着 `parent` 链逐级上抛，`child` 记录「我是被哪个内层续延唤起的」。
- `mounted` 由 `run()` 用 CAS 置位，一个 continuation 同时只能挂在一个载体线程上；`done` 标记 body 已经执行完；`preempted` 只对虚拟线程意义，标记这次 unmount 是被强制抢占的。
- `yieldInfo` 是跨 scope yield 的中转格：要么是目标 `ContinuationScope`，要么是一个整型的 pin 原因。

`run()` 是唯一的入口，第一次与之后每次走的都是同一个方法，只差 `enterSpecial` 的第二个参数：

```java
    public final void run() {
        while (true) {
            mount();
            JLA.setScopedValueCache(scopedValueCache);

            if (done)
                throw new IllegalStateException("Continuation terminated");

            Thread t = currentCarrierThread();
            if (parent != null) {
                if (parent != JLA.getContinuation(t))
                    throw new IllegalStateException();
            } else
                this.parent = JLA.getContinuation(t);
            JLA.setContinuation(t, this);

            try {
                boolean isVirtualThread = (scope == JLA.virtualThreadContinuationScope());
                if (!isStarted()) { // is this the first run? (at this point we know !done)
                    enterSpecial(this, false, isVirtualThread);
                } else {
                    assert !isEmpty();
                    enterSpecial(this, true, isVirtualThread);
                }
            } finally {
                fence();
                try {
                    assert isEmpty() == done : "empty: " + isEmpty() + " done: " + done + " cont: " + Integer.toHexString(System.identityHashCode(this));
                    JLA.setContinuation(currentCarrierThread(), this.parent);
                    if (parent != null)
                        parent.child = null;

                    postYieldCleanup();

                    unmount();
                    if (PRESERVE_SCOPED_VALUE_CACHE) {
                        scopedValueCache = JLA.scopedValueCache();
                    } else {
                        scopedValueCache = null;
                    }
                    JLA.setScopedValueCache(null);
                } catch (Throwable e) { e.printStackTrace(); System.exit(1); }
            }
            // we're now in the parent continuation

            assert yieldInfo == null || yieldInfo instanceof ContinuationScope;
            if (yieldInfo == null || yieldInfo == scope) {
                this.parent = null;
                this.yieldInfo = null;
                return;
            } else {
                parent.child = this;
                parent.yield0((ContinuationScope)yieldInfo, this);
                parent.child = null;
            }
        }
    }
```

这段代码里有三处值得停下来看：

1. **`enterSpecial` 是被当作普通 Java 方法调用的**，但它的语义其实是一个「不返回的跳板」：第一次进入时它把控制流转给 `Continuation.enter` → `target.run()`；恢复时它直接解冻栈帧、把执行推进到上次暂停的位置。无论哪种情况，能回到 `enterSpecial` 的下一行，都意味着这个 continuation 要么跑完了、要么向本 scope yield 了。
2. **`finally` 里的 `postYieldCleanup()`**：`if (done) this.tail = null`。body 结束后不再保留 chunk，否则一个已经结束的续延仍会占着整条栈链。
3. **跨 scope 的 yield 是逐级传递的**：内层 continuation 冻结后，`yieldInfo` 保存外层的 `ContinuationScope`；`run()` 发现它不是自己的 scope，就把当前对象挂到 `parent.child` 上，然后调用 `parent.yield0(...)` 继续往外抛。外层续延的 `yield0` 看到 `child != null`，就知道自己是被内层唤醒去转发请求的。

`enter` 与 `enter0` 是第一次进入后真正跑 body 的地方，`finally` 保证无论正常结束还是异常退出都会 `finish()`：

```java
    @Hidden
    @DontInline
    @IntrinsicCandidate
    @JvmtiHideEvents
    private static void enter(Continuation c, boolean isContinue) {
        // This method runs in the "entry frame".
        // A yield jumps to this method's caller as if returning from this method.
        try {
            c.enter0();
        } finally {
            c.finish();
        }
    }

    @Hidden
    @JvmtiHideEvents
    private void enter0() {
        target.run();
    }
```

注意注释那句「A yield jumps to this method's caller as if returning from this method」：yield 成功之后，控制流是从 `yield0` 直接跳回 `enterSpecial` 的调用点，而不是逐层返回；`enter` 帧、`enter0` 帧都在冻结时被搬进 chunk，解冻时再原样搬出来。

### Yield And Pinning

yield 的入口从「当前线程正在跑哪个 continuation」开始找，找到 scope 匹配的那一个再调用它的 `yield0`：

```java
    @Hidden
    @JvmtiHideEvents
    public static boolean yield(ContinuationScope scope) {
        Continuation cont = JLA.getContinuation(currentCarrierThread());
        Continuation c;
        for (c = cont; c != null && c.scope != scope; c = c.parent)
            ;
        if (c == null)
            throw new IllegalStateException("Not in scope " + scope);

        return cont.yield0(scope, null);
    }

    @Hidden
    @JvmtiHideEvents
    private boolean yield0(ContinuationScope scope, Continuation child) {
        if (scope != this.scope)
            this.yieldInfo = scope;
        int res = doYield();
        U.storeFence(); // needed to prevent certain transformations by the compiler

        assert ... ;
        if (child != null) { // TODO: ugly
            ...
        } else {
            if (res == 0 && yieldInfo != null) {
                res = (Integer)yieldInfo;
            }
            this.yieldInfo = null;

            if (res == 0)
                onContinue();
            else
                onPinned0(res);
        }
        assert yieldInfo == null;

        return res == 0;
    }
```

`doYield()` 是一个 native intrinsic，真正的实现在后面要讲的桩函数里。它的返回值约定是：

| `doYield()` 返回 | 含义 | Java 侧动作 |
| :-- | :-- | :-- |
| `0` | 冻结成功、已 unmount | `yield()` 返回 `true`；恢复到本续延时 `doYield` 不会返回而是直接从暂停点继续，再由上层 `yield0` 走到 `onContinue()` |
| 非 0 | 没能冻结，调用者仍在载体线程上 | `yield0` 把值映射成 `Pinned` 原因并调用 `onPinned(reason)` |

非 0 的值与 C++ 侧 `enum freeze_result` 一一对应（注释里写明 `// should match Continuation.pinnedReason() in Continuation.java`）：

```cpp
enum freeze_result {
  freeze_ok = 0,
  freeze_ok_bottom = 1,
  freeze_pinned_cs = 2,
  freeze_pinned_native = 3,
  freeze_pinned_monitor = 4,
  freeze_exception = 5,
  freeze_not_mounted = 6,
  freeze_unsupported = 7
};
```

| 返回码 | `Pinned` 枚举 | 触发条件 |
| :-- | :-- | :-- |
| 2 | `CRITICAL_SECTION` | 当前 entry 的 `_pin_count > 0`（调用了 `Continuation.pin()`） |
| 3 | `NATIVE` | 续延的栈上有 native 帧，或解释器帧对应的是 native 方法 |
| 4 | `MONITOR` | 当前线程持有 monitor（JNI monitor 计数不为 0） |
| 5 | `EXCEPTION` | 冻结过程中栈溢出、chunk 分配失败或其它异常 |
| 6 | （`NOT_MOUNTED`） | 线程当前没挂着 continuation |
| 7 | （`UNSUPPORTED`） | 抢占路径遇到 `LockingMode == LM_LEGACY` 等不支持情形 |

默认的 `onPinned` 直接抛 `IllegalStateException("Pinned: " + reason)`；`VirtualThread` 的 `VThreadContinuation` 把这个钩子**空实现**掉，因为它的 `park()` / `parkNanos()` 拿到 `yieldContinuation()` 的 `false` 后会自己处理「在载体线程上 park」的退化路径：

```java
    private static class VThreadContinuation extends Continuation {
        VThreadContinuation(VirtualThread vthread, Runnable task) {
            super(VTHREAD_SCOPE, wrap(vthread, task));
        }
        @Override
        protected void onPinned(Continuation.Pinned reason) {
        }
        ...
    }
```

```java
        boolean yielded = false;
        setState(PARKING);
        try {
            yielded = yieldContinuation();
        } catch (OutOfMemoryError e) {
            // park on carrier
        } finally {
            assert (Thread.currentThread() == this) && (yielded == (state() == RUNNING));
            if (!yielded) {
                assert state() == PARKING;
                setState(RUNNING);
            }
        }

        // park on the carrier thread when pinned
        if (!yielded) {
            parkOnCarrierThread(false, 0);
        }
```

这解释了一个容易误解的现象：在 JDK 25 上 `synchronized` 已经不再 pinning，但**遇到 native 帧（JNI / FFM upcall）或显式 `Continuation.pin()` 时虚拟线程仍会被钉在载体线程上**，此时不会抛异常，只是退回「在载体线程上阻塞」。

`pin()` / `unpin()` 本身是 C2 内建（`inline_native_Continuation_pinning`）：编译代码里直接读 `JavaThread::_cont_entry`，拿不到 entry 就当无操作，拿到 entry 就原地增减 `ContinuationEntry::_pin_count`；只有计数到边界（`UINT32_MAX` 上溢或 0 下溢）才 uncommon trap 退回解释器，由 `CONT_pin` / `CONT_unpin` 抛 `IllegalStateException("pin overflow")` / `"pin underflow"`：

```cpp
JVM_ENTRY(void, CONT_pin(JNIEnv* env, jclass cls)) {
  if (!Continuation::pin(JavaThread::thread_from_jni_environment(env))) {
     THROW_MSG(vmSymbols::java_lang_IllegalStateException(), "pin overflow");
  }
}
JVM_END

bool Continuation::pin(JavaThread* current) {
  ContinuationEntry* ce = current->last_continuation();
  if (ce == nullptr) {
    return true; // no continuation mounted
  }
  return ce->pin();
}
```

### The Entry On The Stack

`ContinuationEntry` 不是堆对象，而是**直接构造在载体线程栈上的一个 C++ 结构体**，夹在 `enterSpecial` 帧的固定部分之后。它的字段决定了「当前这一段挂在线程上的续延」的全部状态：

| 字段 | 含义 |
| :-- | :-- |
| `_parent` | 上一层 `ContinuationEntry`（嵌套续延形成链，`JavaThread::last_continuation()` 是链头） |
| `_cont` | 对应的 `jdk.internal.vm.Continuation` oop |
| `_chunk` | 这一层当前的 chunk（与 `cont.tail` 互相印证） |
| `_flags` | 是否虚拟线程（`is_virtual_thread()` 即 `_flags != 0`） |
| `_argsize` | 栈上最底帧的栈参数词数（编译帧为 0 时的口径见注释） |
| `_parent_cont_fastpath` | 进入本层之前保存的线程 `cont_fastpath` |
| `_parent_held_monitor_count` | 进入本层之前保存的线程 monitor 计数 |
| `_pin_count` | `pin()` / `unpin()` 的临界区计数 |

`entry_sp()` 就是 `this` 指针本身——entry 的地址即「这一层续延在线程栈上的底」。生成它的代码在 x86_64 的 `fill_continuation_entry` 里，读起来就是一张字段清单：

```cpp
static void fill_continuation_entry(MacroAssembler* masm, Register reg_cont_obj, Register reg_flags) {
  ...
  __ movptr(Address(rsp, ContinuationEntry::cont_offset()), reg_cont_obj);
  __ movl  (Address(rsp, ContinuationEntry::flags_offset()), reg_flags);
  __ movptr(Address(rsp, ContinuationEntry::chunk_offset()), 0);
  __ movl(Address(rsp, ContinuationEntry::argsize_offset()), 0);
  __ movl(Address(rsp, ContinuationEntry::pin_count_offset()), 0);

  __ movptr(rax, Address(r15_thread, JavaThread::cont_fastpath_offset()));
  __ movptr(Address(rsp, ContinuationEntry::parent_cont_fastpath_offset()), rax);
  __ movq(rax, Address(r15_thread, JavaThread::held_monitor_count_offset()));
  __ movq(Address(rsp, ContinuationEntry::parent_held_monitor_count_offset()), rax);

  __ movptr(Address(r15_thread, JavaThread::cont_fastpath_offset()), 0);
  __ movq(Address(r15_thread, JavaThread::held_monitor_count_offset()), 0);
}
```

`continuation_enter_setup` 在这一步之前已经做了两件事：把 `parent` 填成旧的 `JavaThread::_cont_entry`，并把线程的 `_cont_entry` 指向新 entry。所以「当前有几层续延嵌套」在线程对象上是一根链表，`Continuation::get_continuation_entry_for_continuation` 就是沿着 `_parent` 找 `cont_oop == continuation` 的那一层。

entry 在退出时会由 `continuation_enter_cleanup` 还原线程的 `cont_fastpath`、`held_monitor_count` 与 `_cont_entry`，并把 `rsp` 加回 `ContinuationEntry::size()`——这一段「拆卸」同时被三条路径共用：第一次进入时 `enter` 返回、解冻后栈帧执行完返回、以及抛出异常走异常路径。

### The Chunk Chain

`Continuation.tail` 与 `ContinuationEntry._chunk` 指向的都是 chunk 链的一端，但方向相反：

- `ContinuationEntry._chunk` 是**栈上这一层正在用的 chunk**（通常是最新冻结出来的那个）。
- `Continuation.tail` 是 chunk 链的头，沿着 `chunk.parent()` 往回走是更早冻结的、位于调用者一侧的栈段。

`ContinuationWrapper` 这个 C++ 工具类把「一个 continuation oop」包装成可操作的视图（`tail()`、`last_nonempty_chunk()`、`set_tail()`、`argsize()`、`entrySP()`、`write()` 等），freeze/thaw 与 stack walking 都通过它访问续延。chunk 内部布局、`sp` / `bottom` / `size` 三个词数标尺的含义与 GC 协议见 [StackChunk](/docs/CS/Java/JDK/JVM/StackChunk.md)。

## Entry And Exit Stubs

`Continuation.enterSpecial` 与 `Continuation.doYield` 都标了 `@IntrinsicCandidate` 并且是 `native`；它们在 VM 里不是 JNI 函数，而是由 `SharedRuntime::generate_native_wrapper` 特别对待的两个 nmethod：

```cpp
  if (method->is_continuation_native_intrinsic()) {
    ...
    if (method->is_continuation_enter_intrinsic()) {
      gen_continuation_enter(masm, ...);
    } else if (method->is_continuation_yield_intrinsic()) {
      gen_continuation_yield(masm, ...);
    } else {
      guarantee(false, "Unknown Continuation native intrinsic");
    }
```

这一节的结论只有一句：**「挂载/卸载」这件事本身不是 C++ 的普通调用，而是两段手写汇编桩**。它们把 ContinuationEntry 的建立与拆除、栈指针的切换都放在寄存器级别完成，因为热路径的预算是 ~100–150ns（`continuationFreezeThaw.cpp` 顶部注释）。

### gen_continuation_enter

`enterSpecial(Continuation c, boolean isContinue, boolean isVirtualThread)` 的桩做四件事：

1. `enter()` 建立栈帧，`continuation_enter_setup` 在栈上切出一块 `ContinuationEntry`，填好 `parent`，并把 `JavaThread::_cont_entry` 指向它；
2. `fill_continuation_entry` 写入 `cont`、`flags`、清零 `chunk`/`argsize`/`pin_count`，并**保存后清零**线程的 `cont_fastpath` 与 `held_monitor_count`；
3. 看 `isContinue`：
   - 假：走 `call(resolve)`，由 `LinkResolver::resolve_continuation_enter` 解析到 `Continuation.enter(c, false)`，即第一次执行 body；
   - 真：走 `L_thaw`，`call(RuntimeAddress(StubRoutines::cont_thaw()))`，即把上一次冻结的栈搬回来继续跑；
4. 两条路最终都汇到 `L_exit`：`continuation_enter_cleanup`、`pop(rbp)`、`ret(0)`——从调用者（`Continuation.run`）的角度看，这就是一次普通的 `enterSpecial` 调用返回。

为了让 `Continuation::is_continuation_enterSpecial` 与 `ContinuationEntry::set_enter_code` 能认出这段代码，桩在生成时把三个偏移量记进 `ContinuationEntry` 的静态字段：`_thaw_call_pc_offset`（`call cont_thaw` 的位置）、`_return_pc_offset`（它之后那条指令，即 entry 的 `entry_pc()`）、`_cleanup_offset`。`entry_pc()` 的作用是：当续延的最后一帧从 chunk 里解冻出来时，它的返回地址会被 patch 成这个 pc，于是「body 跑完」会直接落进 `L_exit` 的清理代码。

### gen_continuation_yield

`doYield()` 的桩短得多，却是整个 freeze 的入口：

```cpp
static void gen_continuation_yield(MacroAssembler* masm, ...) {
  ...
  __ enter();
  address the_pc = __ pc();

  frame_complete = the_pc - start;

  // This nop must be exactly at the PC we push into the frame info.
  // We use this nop for fast CodeBlob lookup, associate the OopMap
  // with it right away.
  __ post_call_nop();
  OopMap* map = new OopMap(framesize, 1);
  oop_maps->add_gc_map(frame_complete, map);

  __ set_last_Java_frame(rsp, rbp, the_pc, rscratch1);
  __ movptr(c_rarg0, r15_thread);
  __ movptr(c_rarg1, rsp);
  __ call_VM_leaf(Continuation::freeze_entry(), 2);
  __ reset_last_Java_frame(true);

  Label L_pinned;

  __ testptr(rax, rax);
  __ jcc(Assembler::notZero, L_pinned);

  __ movptr(rsp, Address(r15_thread, JavaThread::cont_entry_offset()));
  continuation_enter_cleanup(masm);
  __ pop(rbp);
  __ ret(0);

  __ bind(L_pinned);

  // Pinned, return to caller
  ...
  __ leave();
  __ ret(0);
}
```

两条出口对应 Java 侧看到的两种结果：

- **`freeze` 返回 0**：`rsp` 被直接改成 `JavaThread::_cont_entry`（即**跳过整段属于 continuation 的帧**），然后走 `continuation_enter_cleanup` —— 这等价于「从 `enterSpecial` 返回」。这就是为什么 `run()` 里 `enterSpecial(...)` 之后的代码会立刻执行：冻结成功后，载体线程栈上这个续延的所有帧已经不在原位了。
- **`freeze` 返回非 0**：`leave; ret` 回到 `yield0` 的调用点，`doYield()` 返回那个非 0 值，`yield0` 进而调用 `onPinned(reason)`。

`set_last_Java_frame` / `reset_last_Java_frame` 包住这次 C++ 调用，使 freeze 过程中（可能 safepoint）栈可以被正确遍历；`freeze()` 入口还会检查 `cont_fastpath` 是否仍落在 `[sp, entry_sp]` 区间内，不成立就清掉：

```cpp
template<typename ConfigT>
static JRT_BLOCK_ENTRY(int, freeze(JavaThread* current, intptr_t* sp))
  assert(sp == current->frame_anchor()->last_Java_sp(), "");

  if (current->raw_cont_fastpath() > current->last_continuation()->entry_sp() || current->raw_cont_fastpath() < sp) {
    current->set_cont_fastpath(nullptr);
  }

  return checked_cast<int>(ConfigT::freeze(current, sp));
JRT_END
```

## Freeze

<div style="text-align: center;">

![freeze 与 thaw 的四条路径](./img/continuation-freeze-thaw-sketch.svg)

<p style="text-align: center;">图 2. freeze 与 thaw 的快慢路径：快路径整段 memcpy，慢路径逐帧搬运并处理解释器帧与屏障；抢占是 freeze 的一个带 `preempt=true` 的变体</p>

</div>

`freeze_internal` 是所有冻结路径的总闸，它按顺序做三个判断：**是不是被 pin 住了**、**能不能走快路径**、**要不要进 VM 块（允许 safepoint）**。前两个判断的源码如下：

```cpp
  if (entry->is_pinned() || current->held_monitor_count() > 0) {
    ...
    freeze_result res = entry->is_pinned() ? freeze_pinned_cs : freeze_pinned_monitor;
    ...
    return res;
  }

  Freeze<ConfigT> freeze(current, cont, sp, preempt);

  assert(!current->cont_fastpath() || freeze.check_valid_fast_path(), "");
  bool fast = UseContinuationFastPath && current->cont_fastpath();
  if (fast && freeze.size_if_fast_freeze_available() > 0) {
    freeze.freeze_fast_existing_chunk();
    ...
    return !preempt ? freeze_epilog(cont) : preempt_epilog(cont, freeze_ok, freeze.last_frame());
  }
```

`check_valid_fast_path` 只在 debug 构建里存在，它断言「快路径上除了最顶部的桩/native 帧，其余帧全是未去优化的编译帧」：

```cpp
// There are no interpreted frames if we're not called from the interpreter and we haven't ancountered an i2c
// adapter or called Deoptimization::unpack_frames. As for native frames, upcalls from JNI also go through the
// interpreter (see JavaCalls::call_helper), while the UpcallLinker explicitly sets cont_fastpath.
bool FreezeBase::check_valid_fast_path() {
  ...
  for (frame f = freeze_start_frame(); Continuation::is_frame_in_continuation(ce, f); f = f.sender(&map), is_top_frame = false) {
    if (!((f.is_compiled_frame() && !f.is_deoptimized_frame()) || (is_top_frame && (f.is_runtime_frame() || f.is_native_frame())))) {
      return false;
    }
  }
  return true;
}
```

也就是说，`cont_fastpath` 这个线程字段的真实含义是「从当前 sp 到 entry_sp，栈上没有解释器帧、没有 i2c 适配器、没有去过优化的帧」。它由 JIT 的 i2c 入口、`Deoptimization::unpack_frames` 等路径清零，由 `Continuation::notify_deopt` 在去优化时重新推算；`set_cont_fastpath_thread_state` 还会把它和 `is_interp_only_mode()` 绑定，JVMTI 让线程进入 interp-only 模式时快路径自动失效。

### Fast Path: Copy The Stack Verbatim

快路径的准入条件在 `size_if_fast_freeze_available` 里，它同时回答「能不能快」和「要多少空间」：

```cpp
// Returns size needed if the continuation fits, otherwise 0.
int FreezeBase::size_if_fast_freeze_available() {
  stackChunkOop chunk = _cont.tail();
  if (chunk == nullptr || chunk->is_gc_mode() || chunk->requires_barriers() || chunk->has_mixed_frames()) {
    ...
    return 0;
  }

  int total_size_needed = cont_size();
  const int chunk_sp = chunk->sp();

  // argsize can be nonzero if we have a caller, but the caller could be in a non-empty parent chunk,
  // so we subtract it only if we overlap with the caller, i.e. the current chunk isn't empty.
  if (!chunk->is_empty()) {
    total_size_needed -= _cont.argsize() + frame::metadata_words_at_top;
  }

  total_size_needed += _monitors_in_lockstack;

  int chunk_free_room = chunk_sp - frame::metadata_words_at_bottom;
  bool available = chunk_free_room >= total_size_needed;
  ...
  return available ? total_size_needed : 0;
}
```

四个「不行」条件分别对应四类慢速因素：没有可用 chunk、chunk 已进入 GC 模式、chunk 需要写屏障（可能被晋升到老年代）、chunk 里混有解释器帧或桩帧。剩下就只是算术：本次要冻结的 `cont_size()` 词（可减去与调用者重叠的 argsize），加上 lockstack 里的 monitor 数，能不能塞进 `chunk_sp` 之上的空隙。

快路径的搬运本体 `freeze_fast_copy` 只有一条注释最值得抄下来：

```cpp
  // We unwind frames after the last safepoint so that the GC will have found the oops in the frames, but before
  // writing into the chunk. This is so that an asynchronous stack walk (not at a safepoint) that suspends us here
  // will either see no continuation on the stack, or a consistent chunk.
  unwind_frames();
  ...
  intptr_t* from = _cont_stack_top - frame::metadata_words_at_bottom;
  intptr_t* to   = chunk_top - frame::metadata_words_at_bottom;
  copy_to_chunk(from, to, cont_size() + frame::metadata_words_at_bottom);
  // Because we're not patched yet, the chunk is now in a bad state

  // patch return pc of the bottom-most frozen frame (now in the chunk)
  // with the actual caller's return address
  intptr_t* chunk_bottom_retaddr_slot = (chunk_top + cont_size()
                                         - _cont.argsize()
                                         - frame::metadata_words_at_top
                                         - frame::sender_sp_ret_address_offset());
  ...
  ContinuationHelper::patch_return_address_at(chunk_bottom_retaddr_slot,
                                              chunk->pc());

  // We're always writing to a young chunk, so the GC can't see it until the next safepoint.
  chunk->set_sp(chunk_new_sp);

  // set chunk->pc to the return address of the topmost frame in the chunk
  if (_preempt) {
    ...
  } else {
    chunk->set_pc(ContinuationHelper::return_address_at(
                  _cont_stack_top - frame::sender_sp_ret_address_offset()));
  }
```

这段顺序本身就是「为什么异步栈遍历是安全的」的证明：先 `unwind_frames()`（`set_anchor_to_entry`，把线程的 last_Java_frame 锚到 entry 上，于是异步遍历要么看不到续延帧、要么看到一个完整 chunk），再 `memcpy`，再打两个补丁（最底帧的返回地址换回调用者的真 pc、`chunk->pc` 记下最顶帧的返回地址），最后才更新 `sp`。`_cont.write()` 里还有一层 store-release，保证 GC 线程看到 chunk 内容时元数据已经就绪。

快路径有两条分支，差异只在「chunk 里有没有旧帧」：

- **`freeze_fast_existing_chunk`**：旧 chunk 非空时，把新冻结的帧从 `chunk_start_sp` 处往下叠；要先 `patch_stack_pd(bottom_sp, chunk->sp_address())` 把旧帧的 fp 写回栈（注释说它「可能含一个在 thaw 之后已经过期的 oop」），并且 `max_thawing_size` 按「减去重叠部分」累加。
- **`freeze_fast_new_chunk`**：chunk 为空时，直接从 `stack_size` 开始写，`bottom = chunk_start_sp - argsize - metadata_words_at_top`，`sp = bottom`。新 chunk 的 `bottom` 会被设成「新 sp」，空 chunk 的 `is_empty()` 就是 `sp == bottom`。

还有一条容易被忽略的细节：新分配的 chunk 若在 TLAB 之外（慢路径分配，可能触发 safepoint 或直接落在老年代），`_barriers` 会被置位，`freeze_fast_new_chunk` 看到 `_barriers` 就返回 `false` 让调用方回到慢路径——因为「往可能被并发扫描的老 chunk 里写 oop」必须走带屏障的那条路。

### Slow Path: Walk, Relativize, Barrier

慢路径分两趟。第一趟**从栈顶往栈底走**（`recurse_freeze` → `recurse_freeze_interpreted_frame` / `recurse_freeze_compiled_frame`），沿途累加 `_freeze_size`；走到最底帧时 `finalize_freeze` 负责「分配或复用 chunk」：

```cpp
  DEBUG_ONLY(bool empty_chunk = true);
  if (unextended_sp < _freeze_size || chunk->is_gc_mode() || (!allocated_old_in_freeze_fast && chunk->requires_barriers())) {
    // ALLOCATE NEW CHUNK
    ...
    chunk = allocate_chunk_slow(_freeze_size, argsize_md);
    if (chunk == nullptr) {
      return freeze_exception;
    }

    // Install new chunk
    _cont.set_tail(chunk);
    assert(chunk->is_empty(), "");
  } else {
    // REUSE EXISTING CHUNK
    ...
  }
  ...
  chunk->set_has_mixed_frames(true);
```

`set_has_mixed_frames(true)` 是慢路径的标志：只要 chunk 里出现了需要逐帧处理的帧（解释器帧、桩帧、去过优化的帧），它就不再能满足快路径的准入条件。

第二趟是递归回溯时真正写 chunk：每帧 `new_heap_frame` 构造一个指向 chunk 内的「堆帧」视图，`copy_to_chunk` 把原始栈字抄过去，解释器帧还要 `relativize_interpreted_frame_metadata`——把帧内部的引用（如 `fp`、局部变量里的指针）从绝对地址改成相对偏移，因为 chunk 之后会被 GC 移动，绝对地址不能留在数据里。这一步就是「relativize」一词的来历。

最后 `finish_freeze` 收尾：

```cpp
  chunk->set_sp(chunk->to_offset(top.sp()));
  chunk->set_pc(top.pc());

  chunk->set_max_thawing_size(chunk->max_thawing_size() + _total_align_size);
  ...
  if (UNLIKELY(_barriers)) {
    ...
    assert(!UseG1GC, "G1 can not deal with allocating outside of eden");
    assert(!UseZGC, "ZGC can not deal with allocating chunks visible to marking");
    if (UseShenandoahGC) {
      _cont.tail()->relativize_derived_pointers_concurrently();
    } else {
      ContinuationGCSupport::transform_stack_chunk(_cont.tail());
    }
    // For objects in the old generation we must maintain the remembered set
    _cont.tail()->do_barriers<stackChunkOopDesc::BarrierType::Store>();
  }
```

`_total_align_size` 是慢路径为「解释器帧对齐补位」预留的余量（每遇到一次编译帧与解释器帧相接就加一个 `align_wiggle`），thaw 时据此知道要给栈上重建留多少余量。

### Allocation: StackChunk From The TLAB

chunk 的分配走 `StackChunkAllocator : MemAllocator`，它刻意把「快速通道」与「带插桩的慢通道」分开：

```cpp
  stackChunkOop allocate() const {
    // First try to allocate without any slow-paths or instrumentation.
    stackChunkOop obj = allocate_fast();
    if (obj != nullptr) {
      return obj;
    }

    // Now try full-blown allocation with all expensive operations,
    // including potentially safepoint operations.
    _took_slow_path = true;

    // Protect unhandled Loom oops
    ContinuationWrapper::SafepointOp so(_thread, _continuation_wrapper);

    // Can safepoint
    _jvmti_event_collector->start();

    // Can safepoint
    return stackChunkOopDesc::cast(MemAllocator::allocate());
  }
```

`allocate_fast` 只在 TLAB 里切一块，`initialize` 只填 `size` / `bottom` / `sp` 三个字段（不初始化栈体），并把对象头以外的字段清零——注释说「need not be immediately walkable」。原因和 `freeze` 的 `unwind_frames` 一样：chunk 在写入完成、发布出去之前，不能有线程（尤其是 GC）看到它。

`Freeze::allocate_chunk` 还负责两个边界：

- `CollectedHeap::stack_chunk_max_size()` 限制单个 chunk 的大小，超过就抛 `StackOverflowError("Humongous stack chunk")`；抢占路径遇到这种情况直接返回 `nullptr`（抢占失败即回退 pinning）。
- 若走了慢通道（`took_slow_path`），chunk 可能落在老年代，于是 `_barriers = chunk->requires_barriers()`；ZGC 则固定把 chunk 分配在年轻代，`_barriers` 恒为 false。

## Thaw

thaw 的入口是一条固定的两级链：`StubRoutines::cont_thaw()` 桩先调 `Continuation::prepare_thaw`（在栈上预留空间并做溢栈检查），再跳到 `Continuation::thaw_entry()`；`enterSpecial` 的 `L_thaw` 与 `cont_returnBarrier` 走的都是这个桩。`prepare_thaw_internal` 只做一件事：**算清楚要留多少栈空间，检查是否够**。

```cpp
  // The tail can be empty because it might still be available for another freeze.
  // However, here we want to thaw, so we get rid of it (it will be GCed).
  if (UNLIKELY(chunk->is_empty())) {
    chunk = chunk->parent();
    assert(chunk != nullptr, "");
    assert(!chunk->is_empty(), "");
    jdk_internal_vm_Continuation::set_tail(continuation, chunk);
  }
  ...
  // Only make space for the last chunk because we only thaw from the last chunk
  int size = thaw_size(chunk) << LogBytesPerWord;

  const address bottom = (address)thread->last_continuation()->entry_sp();
  // 300 is an estimate for stack size taken for this native code, in addition to StackShadowPages
  // for the Java frames in the check below.
  if (!stack_overflow_check(thread, size + 300, bottom)) {
    return 0;
  }
```

`thaw_size` = `max_thawing_size + metadata_words + 2 * align_wiggle`：`max_thawing_size` 是冻结时记下的「这若干帧在栈上曾占多少词」，多出来的 `metadata_words` 给最顶帧的 pc+fp（`push_return_frame` 用），两个 `align_wiggle` 给首尾对齐的可能变化。空 chunk 在这里被直接摘掉（`set_tail(chunk->parent())`），因为它只是上次 thaw 后留下来准备复用的一块空地。

### Fast Path: Copy Back

`Thaw::thaw` 先看 `_barriers = chunk->requires_barriers()`，再问 `can_thaw_fast`：

```cpp
  inline bool can_thaw_fast(stackChunkOop chunk) {
    return    !_barriers
           &&  _thread->cont_fastpath_thread_state()
           && !chunk->has_thaw_slowpath_condition()
           && !PreserveFramePointer;
  }
```

`has_thaw_slowpath_condition()` 的实现只有一行 `flags() != 0`：只要 chunk 上任何一位标志被置起（有过解释器帧、进过 GC 模式、有 bitmap、带 lockstack、是被抢占的），就走慢路径。这也是为什么慢路径在处理完 lockstack 与 preempted 标志后会**重试快路径**（`retry_fast_path = true`，`if (retry_fast_path && can_thaw_fast(chunk)) thaw_fast<true>(chunk)`）。

`thaw_fast` 不逐帧解码，只有一个启发式阈值：

```cpp
  // Below this heuristic, we thaw the whole chunk, above it we thaw just one frame.
  static const int threshold = 500; // words

  const int full_chunk_size = chunk->stack_size() - chunk->sp(); // this initial size could be reduced if it's a partial thaw
  ...
  if (LIKELY(!TEST_THAW_ONE_CHUNK_FRAME && (full_chunk_size < threshold))) {
    prefetch_chunk_pd(chunk->start_address(), full_chunk_size);
    partial = false;
    argsize = chunk->argsize(); // must be called *before* clearing the chunk
    clear_chunk(chunk);
    thaw_size = full_chunk_size;
    empty = true;
  } else { // thaw a single frame
    partial = true;
    thaw_size = remove_top_compiled_frame_from_chunk<check_stub>(chunk, argsize);
    empty = chunk->is_empty();
  }

  // Are we thawing the last frame(s) in the continuation
  const bool is_last = empty && chunk->parent() == nullptr;
  ...
  ReconstructedStack rs(_cont.entrySP(), thaw_size, argsize);
  copy_from_chunk(chunk_sp - frame::metadata_words_at_bottom, rs.top(), rs.total_size());
  ...
  // install the return barrier if not last frame, or the entry's pc if last
  patch_return(rs.bottom_sp(), is_last);

  // insert the back links from callee to caller frames
  patch_caller_links(rs.top(), rs.top() + rs.total_size());
```

阈值 500 词（约 4KB）的含义是：chunk 剩余不足 500 词就整块 `memcpy` 回来；超过则只解冻最顶一帧（`remove_top_compiled_frame_from_chunk`），剩下的留给下一次 `cont_returnBarrier` 触发。`is_last` 为真时，最底帧的返回地址被 patch 成 `entry_pc()`（回到 `enterSpecial` 的清理代码，意味着 body 结束）；否则 patch 成 `StubRoutines::cont_returnBarrier()`——当栈上这一批帧执行完、最底那帧 `ret` 时，CPU 跳到 return barrier 桩，由它再次调 `prepare_thaw` + `thaw_internal`，把下一个 chunk 的帧接上来。这就是「一个虚拟线程的栈可以分成多个 chunk、却仍然像一条连续调用栈那样执行」的全部秘密。

`cont_returnBarrier` 与 `cont_returnBarrierExc` 是 `stubDeclarations.hpp` 里声明的两个入口，异常路径用后者。

### Slow Path: Frame By Frame

`thaw_slow` 的第一段专门处理「上次是被抢占的」这种情况：

```cpp
  _preempted_case = chunk->preempted();
  if (_preempted_case) {
    ObjectWaiter* waiter = java_lang_VirtualThread::objectWaiter(_thread->vthread());
    if (waiter != nullptr) {
      // Mounted again after preemption. Resume the pending monitor operation,
      // which will be either a monitorenter or Object.wait() call.
      ObjectMonitor* mon = waiter->monitor();
      preempt_kind = waiter->is_wait() ? Continuation::freeze_on_wait : Continuation::freeze_on_monitorenter;

      bool mon_acquired = mon->resume_operation(_thread, waiter, _cont);
      ...
      if (!mon_acquired) {
        // Failed to acquire monitor. Return to enterSpecial to unmount again.
        return push_cleanup_continuation();
      }
      chunk = _cont.tail();  // reload oop in case of safepoint in resume_operation (if posting JVMTI events).
    } else {
      // Preemption cancelled in moniterenter case. We actually acquired the
      // monitor after freezing all frames so nothing to do.
      preempt_kind = Continuation::freeze_on_monitorenter;
    }
    relativize_chunk_concurrently(chunk);
    chunk->set_preempted(false);
    retry_fast_path = true;
  }
```

`resume_operation` 返回 false 时，`push_cleanup_continuation()` 会伪造一个只负责「再次卸载」的返回帧，让控制流回到 `enterSpecial` 重新 unmount——对应的是「被唤醒去抢 monitor，但没抢到，只好回等待队列」这条路径。

正常路径的慢速解冻是逐帧的：

```cpp
  DEBUG_ONLY(_frames = 0;)
  _align_size = 0;
  int num_frames = kind == Continuation::thaw_top ? 2 : 1;

  _stream = StackChunkFrameStream<ChunkFrames::Mixed>(chunk);
  _top_unextended_sp_before_thaw = _stream.unextended_sp();

  frame heap_frame = _stream.to_frame();
  ...
  frame caller; // the thawed caller on the stack
  recurse_thaw(heap_frame, caller, num_frames, _preempted_case);
  finish_thaw(caller); // caller is now the topmost thawed frame
  _cont.write();

  ...
  _thread->set_cont_fastpath(_fastpath);

  intptr_t* sp = caller.sp();

  if (_preempted_case) {
    return handle_preempted_continuation(sp, preempt_kind, false /* fast_case */);
  }
  return sp;
```

`num_frames = kind == thaw_top ? 2 : 1` 的意思要结合调用点看：`thaw_top` 是从 `enterSpecial` 的 `L_thaw` 进来的首次解冻，除了最顶帧还要把它的调用者一并铺好；而从 `cont_returnBarrier`（`thaw_return_barrier`）进来的，每次只解冻一帧。`recurse_thaw` 根据 `StackChunkFrameStream` 读出的帧类型分派到 `recurse_thaw_interpreted_frame` / `recurse_thaw_compiled_frame` / `recurse_thaw_stub_frame` / `recurse_thaw_native_frame`，每一帧都会：

- `new_stack_frame`：在栈上按 `stack_argsize` 与对齐规则算出位置，`copy_from_chunk` 抄回数据；
- 解释器帧还要 `derelativize_interpreted_frame_metadata`（把相对偏移还原成绝对地址）；
- `patch`：把 `sp` / `fp` / 返回地址与调用者接上；
- `maybe_set_fastpath(sp)`：记录本次还原达到的最高栈位置，结束后写回线程 `cont_fastpath`。

收尾的 `finish_thaw` 负责两件事：把 chunk 标成空/摘链（`seen_by_gc()` 即「chunk 有屏障或已进 GC 模式」时只能真扔掉，否则保留以便下次 freeze 复用，只清 `has_mixed_frames`），以及 `push_return_frame` + `chunk->fix_thawed_frame(f, ...)`——注释特别说明 `fix_thawed_frame` **必须在 `push_return_frame` 之后**调用，因为要依赖 pushed 的 pc/fp 修正 callee-saved 寄存器。

## Preemption

JEP 491 之后，虚拟线程在 `synchronized` / `Object.wait()` 里阻塞不再持有载体线程，而是走「强制冻结」这条路。触发点在 `ObjectMonitor` 的两个入口。

`enter_with_contention_mark`（monitor 竞争进入）里：

```cpp
  ContinuationEntry* ce = current->last_continuation();
  bool is_virtual = ce != nullptr && ce->is_virtual_thread();
  if (is_virtual) {
    notify_contended_enter(current);
    result = Continuation::try_preempt(current, ce->cont_oop(current));
    if (result == freeze_ok) {
      bool acquired = vthread_monitor_enter(current);
      if (acquired) {
        // We actually acquired the monitor while trying to add the vthread to the
        // _entry_list so cancel preemption. We will still go through the preempt stub
        // but instead of unmounting we will call thaw to continue execution.
        current->set_preemption_cancelled(true);
        ...
      }
      current->set_current_pending_monitor(nullptr);
      return;
    }
  }
```

`ObjectMonitor::wait` 里同理：`try_preempt` 成功后调 `vthread_wait(current, millis)` 把 `ObjectWaiter` 挂进等待队列并直接返回——此时虚拟线程已经 unmount，载体线程被释放。

`Continuation::try_preempt` 自己是对 `freeze_internal<ConfigT, /*preempt=*/true>` 的一层包装：

```cpp
freeze_result Continuation::try_preempt(JavaThread* current, oop continuation) {
  verify_preempt_preconditions(current, continuation);

  if (LockingMode == LM_LEGACY) {
    return freeze_unsupported;
  }

  if (!is_vthread_safe_to_preempt(current, current->vthread())) {
    return freeze_pinned_native;
  }

  JVMTI_ONLY(JvmtiUnmountBeginMark jubm(current);)
  JVMTI_ONLY(if (jubm.failed()) return freeze_pinned_native;)
  freeze_result res = CAST_TO_FN_PTR(FreezeContFnT, freeze_preempt_entry())(current, current->last_Java_sp());
  ...
}
```

与普通 freeze 的区别有三处：

1. **没有 `doYield` 桩帧**：抢占发生在 `monitorenter` / `wait` 调用的 C++ 代码里，`_cont_stack_top` 不从 `doYield` 桩之上算起，而是从 `_thread->last_frame()`（即那个 runtime/native 帧）开始；这也意味着抢占路径冻结的帧集里**包含一个 native wrapper 或 runtime stub 帧**，所以慢路径里才有 `recurse_freeze_stub_frame` / `recurse_freeze_native_frame`。
2. **返回值被改道**：`preempt_epilog` 做 `patch_return_pc_with_preempt_stub(old_last_frame)` 并 `cont.tail()->set_preempted(true)`。x86 的实现是：如果最顶是 runtime 帧，就把 `sp[-1]` 的返回地址改成 `StubRoutines::cont_preempt_stub()`；否则把线程的 `preempt_alternate_return` 记成这个桩，等目标回到解释器/native wrapper 时自己跳过去。
3. **`LockingMode` 是新前提**：`LM_LEGACY` 下直接 `freeze_unsupported`，因为没有轻量锁（`LM_LIGHTWEIGHT`）就不存在「把 monitor 记录在 LockStack 里随 chunk 一起带走」这套机制。`FreezeBase` 构造时若 `LockingMode == LM_LIGHTWEIGHT` 会记下 `_monitors_in_lockstack = _thread->lock_stack().monitor_count()`，freeze 时 `freeze_lockstack` 把这段 LockStack 拷进 chunk 栈区最开头的若干词并置 `FLAG_HAS_LOCKSTACK`；thaw 时 `thaw_lockstack` 再搬回线程的 LockStack。

解冻侧的 `handle_preempted_continuation` 完成最后两步补丁：monitor wait 被中断时补抛 `InterruptedException`；`monitorenter` 的 runtime 帧里保存的 `JavaThread*` 要改成当前载体线程（注释：「The continuation might now run on a different platform thread than the previous time」）——这是「虚拟线程可以在任意载体线程上恢复」在寄存器级别的体现。

## What Still Pins

把 JDK 25 的 pinning 来源列全（这也是 JEP 491 之后 `-Djdk.tracePinnedThreads` 被删除、改用 JFR `jdk.VirtualThreadPinned` 的原因）：

| 来源 | 在哪判 | 结果 |
| :-- | :-- | :-- |
| 栈上有 native 帧（JNI、FFM downcall、`UpcallLinker` 反调等） | `is_pinned0` 逐帧检查 `f.is_native_frame()` 与 native 方法的解释器帧 | `freeze_pinned_native` |
| `Continuation.pin()` 临界区 | `entry->is_pinned()`（`_pin_count > 0`） | `freeze_pinned_cs` |
| 持有 monitor（`held_monitor_count > 0`，如 JNI `MonitorEnter`） | `freeze_internal` 入口 | `freeze_pinned_monitor` |
| 尚未链接的虚拟线程 / JVMTI 正在做 VTMS 转换 | `is_vthread_safe_to_preempt` | `freeze_pinned_native`（抢占路径） |
| 冻结时 native 递归栈溢出 / chunk 分配 OOM | `stack_overflow()` / `allocate_chunk` | `freeze_exception` |
| `LockingMode == LM_LEGACY` | `try_preempt` | `freeze_unsupported` |

`synchronized` 与 `Object.wait()` **不在表内**：它们走的是 preemption 路径，栈被冻起来、monitor 的所有权从载体线程移交给了虚拟线程。`is_pinned0` 里的监视器检查只剩 `held_monitor_count > 0`（JNI monitor）与 `entry->parent_held_monitor_count()`（嵌套续延外层持有时也算）。

`Continuation.isPinned(scope)` 的公开语义就是这套检查的包装，源码注释直说「This method is slow」：它要逐帧走一遍。

## Stack Walking

一个没挂载（unmounted）的虚拟线程仍然要能被 `Thread.dumpStack`、JFR、JVMTI 与 `StackWalker` 遍历，这条路走的就是 chunk：

- `Continuation.last_frame` / `has_last_Java_frame` 从 `last_nonempty_chunk()` 取 `chunk->top_frame(map)`，再把 `RegisterMap::set_stack_chunk` 设为该 chunk。
- `Continuation::continuation_parent_frame(map)` 处理「走到 chunk 底部」：当前层挂载时，返回的是 entry 帧（`frame sender(cont.entrySP(), cont.entryFP(), cont.entryPC())`）；未挂载时则跳到 `jdk_internal_vm_Continuation::parent(...)` 指向的父续延，取它的 `last_nonempty_chunk()->top_frame(map)` 继续。
- `StackChunkFrameStream<ChunkFrames::Mixed>` 从 `chunk->start_address() + chunk->sp()` 走到 `chunk->bottom_address()`，每一步 `next(map)` 解码一帧：解释器帧靠 `pc` 落在解释器区段判定并读相对化的 `method` / `bcp`，编译帧靠 `CodeCache::find_blob(pc)` 找到 nmethod 并拿它的 `OopMap`；最顶上若有一个 stub 帧（抢占留下的 safepoint stub 或 runtime frame），则通过 `get_oopmap(pc(), 0)` 单独处理。
- `Continuation.wrapWalk` 让 `StackWalker` 临时 `mount()` 嵌套链上的 continuation，以保证 `JLA.setContinuation` 与栈上 entry 的关系一致；`StackWalker` 看到的「同一条栈」其实横跨了栈上帧 + 若干 chunk + 父续延的 chunk。

`JVM/frame.md` 里讲过的 `frame` 抽象在 chunk 里仍然成立：`frame` 只是 `(sp, fp, pc)` 三个指针加一个「这是堆帧」的标记，`StackChunkFrameStream` 产出的就是 `is_heap_frame() == true` 的 `frame`。`Continuation::is_cont_barrier_frame` 用来识别「解冻帧的调用者还在 chunk 里」的那一帧——判据就是它的返回地址等于 `StubRoutines::cont_returnBarrier()`。

## Cost Model

`continuationFreezeThaw.cpp` 顶部的注释给出了官方预算与设计意图：

```
 * This code is very latency-critical and very hot. An ordinary and well-behaved server application
 * would likely call these operations many thousands of times per second second, on every core.
 *
 * Freeze might be called every time the application performs any I/O operation, every time it
 * acquires a j.u.c. lock, every time it takes a message from a queue, and thaw can be called
 * multiple times in each of those cases, as it is called by the return barrier, which may be
 * invoked on method return.
 *
 * The amortized budget for each of those two operations is ~100-150ns. That is why, for
 * example, every effort is made to avoid Java-VM transitions as much as possible.
```

把源码里的代价因素归一下类：

| 层次 | 触发条件 | 代价 |
| :-- | :-- | :-- |
| 快路径 freeze | chunk 可用、无屏障、无混合帧、全是编译帧、放得下 | 一次 `memcpy`（`cont_size()` 词）+ 两个补丁；不 safepoint、不解码帧 |
| 快路径 thaw | `!barriers`、`cont_fastpath_thread_state`、`flags() == 0`、非 `PreserveFramePointer` | 一次 `memcpy`（≤500 词整块；否则一帧），外加 `patch_caller_links` |
| 需要新 chunk | 现有 chunk 放不下、或进了 GC 模式、或需要屏障 | 分配（TLAB 失败则 safepoint）+ 可能写屏障 |
| 慢路径 | 栈上有解释器帧 / i2c 适配器 / 去优化帧 / 被抢占 / 带 lockstack | 逐帧解码 + 解释器帧相对化/去相对化 + 可能 `do_barriers` |
| 去优化插一脚 | 栈帧被去优化 | `notify_deopt` 重算 `cont_fastpath`；下次 freeze 可能降级到慢路径 |

由此得到几条可执行的结论：

- **yield 点的栈越「干净」越快**：栈上没有解释器帧（即调用链上的方法都已被 JIT 编译）、没有 native 帧，就能一直走快路径；刚启动、还跑在解释器里的虚拟线程每次 park 都走慢路径。
- **老的 chunk 是慢的**：chunk 一旦被 GC 看到（`FLAG_GC_MODE` / `requires_barriers`），快路径就永久拒绝它，之后每次 freeze 都只能另开新 chunk；所以「未挂起的时间越长、每次挂起越深」会加速堆栈块的增长。
- **不要依赖 pinning 做同步**：JEP 491 之后 `synchronized` 不再 pin，但 JNI 临界区（`GetPrimitiveArrayCritical`）与 FFM downcall 里的 native 帧仍会 pin；它们应放到专用平台线程池。
- **`preserve` 类调试选项会关掉快路径**：`-XX:+PreserveFramePointer` 让 `can_thaw_fast` 直接为 false，堆栈分析类工具请只在诊断时开。
- **JVMTI 介入有全局代价**：`JvmtiExport::can_*` 的位（如单步、断点、force early return）打开后，解释器会保留额外局部变量、线程可能进 interp-only 模式，`cont_fastpath_thread_state` 随之失效。

## LTS Differences

| LTS | Continuation / 栈块状态 |
| :-- | :-- |
| 8 | 无此机制；`Thread` 与 OS 线程一一对应，没有 `jdk.internal.vm.Continuation` |
| 11 | 无；Loom 仍是孵化项目 |
| 17 | 无；虚拟线程未进 JDK |
| 21 | JEP 444 转正：`Continuation` / `StackChunk` / `ContinuationScope` 随 `java.base` 交付，`VMContinuations` 仍是 experimental 开关；`synchronized` 内阻塞靠「pin 载体线程」处理（`onPinned` 在 21 有真正的处理逻辑，`-Djdk.tracePinnedThreads` 可打印 pin 栈），抢占路径 `try_preempt` 尚不存在；`StackChunk` 的标志位只到 `FLAG_HAS_BITMAP`（0–4 位） |
| 25 | JEP 491（24）落地后的形态：`LockingMode` 默认 `LM_LIGHTWEIGHT`、`ObjectMonitor` 走 preemption（`try_preempt` → `FLAG_PREEMPTED`）、`FLAG_HAS_LOCKSTACK` 让 LockStack 可以随 chunk 往返、`VThreadContinuation.onPinned` 空实现（pinning 退化为「在载体线程上 park」）；`pin` / `unpin` 有了 C2 内建；`-Djdk.tracePinnedThreads` 删除，改用 JFR `jdk.VirtualThreadPinned` |

## Links

- [Loom](/docs/CS/Java/JDK/Loom.md) — 项目层总览与三个支柱的分工
- [VirtualThread](/docs/CS/Java/JDK/Concurrency/VirtualThread.md) — 调度、载体线程与 API 层
- [StackChunk](/docs/CS/Java/JDK/JVM/StackChunk.md) — chunk 布局、标志位与 GC 协议
- [frame](/docs/CS/Java/JDK/JVM/frame.md) — 栈帧抽象，以及 chunk 里的「堆帧」为什么只是三个指针
- [Stack](/docs/CS/Java/JDK/JVM/Stack.md) — 线程栈的内存布局
- [Thread](/docs/CS/Java/JDK/JVM/Thread.md) — `JavaThread` 的 `_cont_entry` 与虚拟线程的载体关系

## References

1. [JEP 444: Virtual Threads](https://openjdk.org/jeps/444)
2. [JEP 491: Synchronize Virtual Threads without Pinning](https://openjdk.org/jeps/491)
3. [JEP 425: Virtual Threads (Preview)](https://openjdk.org/jeps/425)
4. [OpenJDK: Continuations — design and implementation notes](https://wiki.openjdk.org/display/loom/Continuations)
5. [Ron Pressler, Virtual Threads — Inside Java (talk notes)](https://openjdk.org/projects/loom/)
6. [Loom Project Page](https://openjdk.org/projects/loom/)