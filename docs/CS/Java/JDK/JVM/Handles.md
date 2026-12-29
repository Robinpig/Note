## Introduction

HotSpot 的 GC 会**移动对象**。压缩式回收之后，对象在堆上的地址换了，而 C++ 代码栈上那个 `oop` 局部变量还停在旧地址——它不在任何 OopMap 或句柄区里，GC 的根遍历扫不到它，自然也无从更新。于是 HotSpot 内部传对象时很少让裸 `oop` 跨过可能触发 GC 的调用边界，而是以 **handle** 为准绳：handle 不存对象地址，存的是"装着地址的槽位（cell）"的地址；GC 更新 cell 里的值，cell 本身的地址不变，于是栈上的 handle 始终有效。

没有 handle 时，问题出在这样一条时间线上：

```cpp
// 伪代码：裸 oop 的悬垂过程
oop obj = create_some_object(THREAD);   // obj 是堆上地址 0xABC0
// ... 调用链深处又发生一次分配，Eden 满，触发带压缩的 GC ...
// ... GC 把对象从 0xABC0 搬到 0x1234，并更新它知道的所有根 ...
obj->print();                           // 错：obj 是栈上的裸指针，GC 不知道要更新它
```

给对象套一层间接就能修正：

```cpp
Handle h(THREAD, create_some_object(THREAD));
// GC 之后依然正确：h 指向的 cell 位于线程句柄区，
// Thread::oops_do 会在 GC 时走到这个 cell 并更新其内容
h->print();
```

`runtime/handles.hpp` 文件头的注释把这条纪律说得很直白："In order to preserve oops during garbage collection, they should be allocated and passed around via Handles within the VM. A handle is simply an extra indirection allocated in a thread local handle area." 并且要求 "oop parameters and return types should be Handles whenever feasible"。同时它也提醒：handle 是**值对象**，可以按值传参、按值返回，但它的安全期完全绑定在分配它的作用域与 mark 上。

本篇讲 HotSpot **内部**这套机制：三层间接、句柄区的数据结构与生命周期管理、每线程的几套存储、JNI 引用表的真实实现，以及代价。与相邻笔记的分工：**程序员可见的 JNI API 规范与调用惯例**在 [JNI](/docs/CS/Java/JDK/Basic/JNI.md)；Java 栈帧与 OOPMap 的根发现机制在 [frame](/docs/CS/Java/JDK/JVM/frame.md) 与 [Stack](/docs/CS/Java/JDK/JVM/Stack.md)；`WeakReference` / `SoftReference` 等 **Java 侧引用语义**在 [Ref](/docs/CS/Java/JDK/Basic/Ref.md)；搬移对象的算法本身在 [GC](/docs/CS/Java/JDK/JVM/GC/GC.md) 子树。

## Version Baseline

> [!NOTE]
> 本篇锚定 **jdk-25.0.5-ga**，符号、字段与默认值均以该 tag 为准。以下几条都在本树源码中核对过：
> - 老材料里 `Handle` 的成员写成 `oopDesc** _handle`。JDK 25 是 `oop* _handle`（`runtime/handles.hpp`）。在 product 构建里二者等价，但 `CHECK_UNHANDLED_OOPS` 构建里 `oop` 是包装类，二者不再等价——统一写 `oop*` 才是对的。
> - 老句柄区是自研的 `AbstractHeader` / `Block` 链表，带有 `_begin` / `_top` / `_size`、`alloc_block`、`handle_size`、`BLOCK_SIZE` 等符号——**这些名字在 JDK 25 树里已不存在**。`HandleArea` 现在是 `Arena` 的子类（`runtime/handles.hpp`），槽位从 Arena 的 Chunk bump 区切出。
> - `OWNING_HANDLE` / `OWNING_COMPILEDHANDLE` / `OverlayHandleArea` / `NO_HANDLE_MARK_FRAME` / `CheckHandleArea` / `SkipHandleAreaClean`：全树检索无命中，属已删除的历史机制。
> - 老材料里 JNI 局部引用编码为 `(block << 5) + index`；JDK 25 的局部 `jobject` **直接就是槽位地址**，用指针低 2 bit 做类型 tag（`runtime/jniHandles.hpp`）。
> - `EnsureLocalCapacity` 的老实现会**预分配**句柄块；JDK 25 的实现只做一次上限校验，不分配任何内存（`prims/jni.cpp`）。
> - JNI 全局 / 弱全局引用已收编进 `OopStorage`（`gc/shared/oopStorage.hpp`），不再是老式的 `oopHandle` 块链表。
> - `_free_handle_block` 的字段注释仍写着 "One-element thread local free list"，但 `release_block` 会把旧 freelist 接到归还链尾、`allocate_block` 从链头弹出，实际可以缓存多块。
>
> 详见 [JVM 版本基线](/docs/CS/Java/JDK/JVM/JVM.md?id=version-baseline)。

## Three-Level Indirection

### Handle Is a Pointer to a Cell

`Handle` 只有一个数据成员：

```cpp
// runtime/handles.hpp 节选
class Handle {
 private:
  oop* _handle;

 protected:
  oop obj() const {
    return _handle == nullptr ? (oop)nullptr : *_handle;
  }
  oop non_null_obj() const {
    assert(_handle != nullptr, "resolving null handle");
    return *_handle;
  }

 public:
  Handle() { _handle = nullptr; }
  inline Handle(Thread* thread, oop obj);

  oop operator () () const { return obj(); }
  oop operator -> () const { return non_null_obj(); }
  bool is_null() const { return _handle == nullptr; }
  bool not_null() const { return _handle != nullptr; }
  inline void replace(oop obj);
};
```

三层间接的完整链条是：**栈上的 `Handle` 对象 → `oop*` 指向句柄区里的一个 cell → cell 里存的 `oop` 指向堆上对象**。GC 更新的是 cell 的内容，不是 `Handle` 里的 `_handle` 指针，因此 `h()`、`h->` 在 GC 前后都不需要重新取。

几个容易踩错的关键行为：

- **比较穿透**：`operator==` 比的是 `obj()`（cell 里的 oop），不是 cell 地址。两个不同 cell 装同一个 oop，比较结果相等；反过来，默认拷贝赋值只是复制 `_handle` 指针，两个 `Handle` 会**共享同一个 cell**，此后 `h3.replace(x)` 会同时改掉 `h1` 看到的值。这是 `handles.hpp` 注释里 "make h3 refer to same indirection as h1" 的真正含义。
- **null 特例**：`Handle(thread, nullptr)` **不分配 cell**，`_handle` 直接置 `nullptr`（`runtime/handles.inline.hpp`）。`is_null()` 判的是 cell 是否存在，而不是"cell 里是不是空对象"；`operator->` 走 `non_null_obj()`，对空 handle 调用会触发断言。
- **`replace` 不走写屏障**：`Handle::replace` 直接写 `*_handle = obj`。句柄区线程私有，只在 safepoint 下由 `Thread::oops_do` 遍历，不存在并发读取者——这与 `OopHandle::replace` 必须走 `NativeAccess` 形成对照（见后文）。
- **raw 接口**：`raw_value()` 暴露 cell 指针，`raw_resolve(oop*)` 直接解引用，`Handle(oop*, bool)` 构造器用于把现成槽位包装成 handle。注释要求 "use very sparingly"，典型用户是 `JavaCalls` 的快速转换与静态数据结构初始化；用 `raw_value()` 复制出的句柄只在原 handle 存活期间有效。

### Derived Handles and Metadata Handles

`DEF_HANDLE` 宏按 oop 类型派生带类型检查的 handle：`InstanceHandle`、`StackChunkHandle`、`ArrayHandle`、`ObjArrayHandle`、`TypeArrayHandle`。构造时断言实际 oop 类型（`handles.inline.hpp`），`operator()` / `operator->` 返回精确的 `xxxOop`，省掉调用方到处 downcast。

另一族是 **Metadata Handle**（`MethodHandle` / `ConstantPoolHandle`，注意这是 C++ 运行时的类，与 `java.lang.invoke.MethodHandle` 无关）。它们**不放在句柄区**，而是栈上 RAII 对象：

- 构造、拷贝构造、赋值时向线程的 `_metadata_handles`（`GrowableArray<Metadata*>`，初始容量 30，内存标签 `mtClass`）push 一个裸元数据指针；析构或重新赋值时 `find_from_end + remove_at` 注销。
- 它**不是 GC 根**：元数据在 Metaspace 中不随 GC 搬移。它防的是 `RedefineClasses` / 类卸载把栈上仍在使用的元数据提前回收。真正触发检查的是 `MetadataOnStackMark` → `Threads::metadata_handles_do(Metadata::mark_on_stack)`，只在类重定义或卸载窗口扫描。
- 注释建议 Metadata Handle 以 const 引用传参，避免拷贝构造与析构带来的登记/注销开销。

### What the Indirection Costs

一次 `h()` 是两次加载：先读 `_handle` 指向的 cell，再读 cell 里的 oop；`h->field` 还要再多一次按 oop 找到对象头的偏移。换来的是"对象可移动"这一前提下的正确性，以及极低的分配成本：分配一个 handle 只是一次 bump 加一次写入，没有引用计数、没有锁、也没有写屏障。真正的约束不在单次访问，而在**生命周期纪律**：handle 必须活在对应的 `HandleMark` 作用域内，不能跨作用域复制后继续使用，也不能跨线程共享。

![三层间接与 GC 前后](./img/handles-three-level-indirection-sketch.svg)

<p style="text-align: center;">图 1. 三层间接与 GC 前后：读法是从左到右看栈上 Handle、线程句柄区 cell 与堆对象三段，再看 GC 只改 cell 内容、不改 cell 地址。</p>

## HandleArea and HandleMark

### The Handle Area Is an Arena

JDK 25 的 `HandleArea` 直接继承通用 Arena 分配器，并保留一个指向更外层句柄区的 `_prev`：

```cpp
// runtime/handles.hpp 节选
class HandleArea: public Arena {
  friend class HandleMark;
  friend class NoHandleMark;
  friend class ResetNoHandleMark;
#ifdef ASSERT
  int _handle_mark_nesting;
  int _no_handle_mark_nesting;
#endif
  HandleArea* _prev;          // link to outer (older) area

 public:
  HandleArea(MemTag mem_tag, HandleArea* prev)
      : Arena(mem_tag, Tag::tag_ha, Chunk::tiny_size) {
    DEBUG_ONLY(_handle_mark_nesting = 0);
    DEBUG_ONLY(_no_handle_mark_nesting = 0);
    _prev = prev;
  }

 private:
  oop* real_allocate_handle(oop obj) {
    oop* handle = (oop*)internal_amalloc(oopSize);
    *handle = obj;
    return handle;
  }

 public:
  void oops_do(OopClosure* f);
};
```

- **cell 大小**：`oopSize = sizeof(char*)`（`utilities/globalDefinitions.hpp`），LP64 下 8 字节，一个 cell 正好一个指针宽。
- **Chunk 布局**：Arena 是 `Chunk` 单链表，活动分配点由 `_chunk` / `_hwm`（high water mark）/ `_max` 三个字段刻画（`memory/arena.hpp`）。`HandleArea` 传给 Arena 的初始块尺寸是 `Chunk::tiny_size`：LP64 下 `slack = 40`，`tiny_size = 256 - 40 = 216` 字节（含 Chunk 头）；默认后续块 `Chunk::size = 32K - 40`。第一次空间不足时，`Arena::grow(x)` 以 `len = MAX2(ARENA_ALIGN(x), Chunk::size)` 分配新块并挂到 `_chunk->next()`，所以句柄区**第一个溢出块就是 32K 级别**，约 4000 个 cell。NMT 归属用专门的 `Tag::tag_ha`。
- **分配快路径**：`real_allocate_handle` 调 `internal_amalloc(oopSize)`。快路径检查 `_max - _hwm >= x`，满足就取 `old = _hwm`、`_hwm += x`、返回 `old`；否则走 `grow(x)`。整个热路径没有锁，也没有空闲链表。
- **GC 遍历**：`HandleArea::oops_do` 先扫当前 chunk 的 `bottom.._hwm`，再扫 `_first` 到 `_chunk` 之间所有已填满的历史 chunk，最后在 `_prev` 非空时递归调用 `_prev->oops_do(f)`。入口在 `Thread::oops_do_no_frames`（`runtime/thread.cpp`）。
- **调试断言**：ASSERT 构建下，`HandleArea::allocate_handle` 要求 `_handle_mark_nesting > 1` 且 `_no_handle_mark_nesting == 0`，否则分别报 `"memory leak: allocating handle outside HandleMark"` 与 `"allocating handle inside NoHandleMark"`。这把"handle 只在 HandleMark 内分配"从口头约定变成了 debug 门禁。

### HandleMark Is a Save-and-Restore RAII

`HandleMark` 析构时把 Arena 回滚到构造时的水位，一次弹掉作用域内分配的所有 handle：

```cpp
// runtime/handles.hpp 节选
class HandleMark {
 private:
  Thread *_thread;                    // thread that owns this mark
  HandleArea *_area;                  // saved handle area
  Chunk *_chunk;                      // saved arena chunk
  char *_hwm, *_max;                  // saved arena info
  size_t _size_in_bytes;              // size of handle area
  HandleMark* _previous_handle_mark;  // 线程上的 mark 链表

  void initialize(Thread* thread);
  void chop_later_chunks();

 public:
  HandleMark(Thread* thread) { initialize(thread); }
  ~HandleMark();

  void push();              // HandleMarkCleaner 用
  void pop_and_restore();   // HandleMarkCleaner 用
  void* operator new(size_t size) throw();
  void operator delete(void* p);
};
```

- **构造 `initialize(thread)`**：抄走 `_area/_chunk/_hwm/_max/_size_in_bytes`，`_handle_mark_nesting++`，把新 mark 挂到 `thread->last_handle_mark()` 前面。
- **析构 `pop_and_restore()`**：如果 `_chunk->next() != nullptr`，先 `chop_later_chunks()`——把 `_area->_size_in_bytes` 恢复成构造时的大小，再 `Chunk::next_chop(_chunk)` 把后续块归还池；随后写回 `_chunk/_hwm/_max`，DEBUG 下 `_handle_mark_nesting--`。**没有逐个 free 的动作**，回滚水位就是"释放"。
- **为什么先写 `_size_in_bytes`**：Arena 的 `size_in_bytes` 要计入所有已挂 Chunk；先减去后续块再归还，NMT 统计不会短暂超过实际 Chunk 总大小。
- **线程根 mark**：每个 `Thread` 在构造函数里就会 `new HandleMark(this)` 压一个终身影子 mark（`runtime/thread.cpp`），它是全线程句柄链的锚点。正因为线程需要把 `HandleMark` 放到堆上，它不能声明成纯 `StackObj`，而要自定义 `operator new/delete`，走 `AllocateHeap(size, mtThread)`。`Thread::~Thread` 先 `delete last_handle_mark()`，再释放 `handle_area()` 与 `metadata_handles()`。
- **ZapVMHandleArea**：develop flag，debug 构建默认 true。`~HandleMark` 在 `pop_and_restore()` 之后把 `_hwm.._max` 之间刚回滚的区间填 `badHandleValue`（0xBC，`utilities/globalDefinitions.hpp`），让"使用已被 mark 回收的句柄"在 debug 下尽早暴露。
- **越界陷阱**：`handles.hpp` 注释给了反面教材——内层 `HandleMark` 作用域结束后，其作用域内分配的 handle 全部作废；外层提前声明的 `Handle h` 若被赋值为该作用域内构造的 handle，就指向了已失效的 cell。需要跨边界存活就转成裸 `oop`（前提是中间保证不触发对象搬移）或转成 JNI 局部引用。

### HandleMarkCleaner, NoHandleMark, ResetNoHandleMark

- **HandleMarkCleaner**：`HandleMark` 的快版。它不保存现场，构造时对 `thread->last_handle_mark()->push()`，析构时对该 mark 调 `pop_and_restore()`；`push()` 在产品构建里是 NOP，只在 DEBUG 下增加嵌套计数。它**依赖调用链下方已经有一个真正的 `HandleMark`**（通常是 `JavaCalls::call_helper` 里的那个），所以必须确认下方确实存在才能用。实际使用面很广：`VM_ENTRY_BASE` / `VM_ENTRY_BASE_FROM_LEAF`、`JRT_ENTRY` / `JRT_BLOCK_ENTRY`、JVMCI 入口、`ci`、`compileBroker`，以及 Zero 解释器的字节码边界。`ThreadInVMfromUnknown` 特意不用它，源码注释说明原因是"会释放调用者间接嵌套的 handle"。
- **NoHandleMark**：ASSERT 构建下把 `_no_handle_mark_nesting` 加一，作用域内禁止分配 handle 区 cell，回收时减一。`VM_LEAF_BASE` / `JNI_LEAF` 会自动安装 `DEBUG_ONLY(NoHandleMark __hm;)`；C1 的 stub 生成等确定不需要句柄的路径也用它把约定固化成断言。
- **ResetNoHandleMark**：临时把 `_no_handle_mark_nesting` 清 0，析构时恢复旧值。动机注释写得很清楚：`_thread_in_native` 状态的线程不得创建 handle，而 `ThreadInVMfromNative` 短暂回到 VM 时需要开一个授权窗口，所以它内含 `ResetNoHandleMark` 成员。`JRT_LEAF` 函数（如 `Deoptimization::unpack_frames`）若确实要创建 handle，会显式同时使用 `ResetNoHandleMark` 与局部 `HandleMark`。
- **两者的关系**：`VM_LEAF_BASE` 禁配、`VM_ENTRY_BASE` 用 cleaner 清边界，`VM_ENTRY_BASE_FROM_LEAF` 则先用 `ResetNoHandleMark` 解除外层 LEAF 的禁令，再装 `HandleMarkCleaner`。理解这组宏就理解了 HotSpot 为什么能在汇编 stub 与 C++ runtime 之间维持"进入 VM 就先套 mark"的不变量。

![HandleArea 与 HandleMark](./img/handles-area-handlemark-sketch.svg)

<p style="text-align: center;">图 2. HandleArea 与 HandleMark：读法是上半看 Arena 的 Chunk 与 bump 分配，下半看 HandleMark 如何保存水位、析构回滚，以及 HandleMarkCleaner 借用深层 mark 的边界。</p>

## The Handle Areas Attached to a Thread

`Thread` 基类构造时为每个线程（包括 VM 内部线程）配齐四件套（`runtime/thread.cpp`）：

| 成员 | 类型 | 谁在用 | 生命周期粒度 |
| :-- | :-- | :-- | :-- |
| `_resource_area` | `ResourceArea*`（Arena） | 非 oop 的临时 C++ 对象 | `ResourceMark` |
| `_handle_area` | `HandleArea*` | VM 内部所有 `Handle` | `HandleMark` |
| `_metadata_handles` | `GrowableArray<Metadata*>*` | `MethodHandle` / `ConstantPoolHandle` 登记表 | handle 构造/析构 |
| `_last_handle_mark` | `HandleMark*` | 线程根 mark 与嵌套 mark 链 | 线程存续 |

构造顺序是：先建 `_resource_area`，再 `_handle_area = new HandleArea(mem_tag, nullptr)`（当前树中 `Thread` 传入的 `prev` 为 `nullptr`），然后 `_metadata_handles = new GrowableArray<Metadata*>(30, mtClass)`，`_last_handle_mark = nullptr`，最后 `new HandleMark(this)` 形成根 mark。GC 时 `Thread::oops_do_no_frames` 只扫 `_pending_exception` 与 `handle_area()->oops_do(f)`；`metadata_handles` 不在常规 GC 扫描路径里。

`JavaThread` 在此之上**另起一套**给 JNI 用（`runtime/javaThread.hpp`）：

```cpp
// Active_handles points to a block of handles
JNIHandleBlock* _active_handles;
// One-element thread local free list
JNIHandleBlock* _free_handle_block;
```

- `JavaThread::run` 开头调用 `set_active_handles(JNIHandleBlock::allocate_block())` 分配首个块；线程退出时以 `release_block(block, nullptr)` 清理——`thread == nullptr` 在 `release_block` 里是"不进线程本地缓存、直接 delete 整链"的信号。
- `_free_handle_block` 的注释与实现有差别：注释说是单元素链表，但 `release_block` 会先清空归还块并用它作为链头，再把线程原来的 freelist 接到归还链的尾部；`allocate_block` 从 `_free_handle_block` 链头 pop 一块。因此它实际是一条可缓存多块的线程本地栈，免锁复用。
- 两个 GC 入口层次不同：`JavaThread::oops_do_no_frames` 先调 `Thread::oops_do_no_frames`，再扫 `active_handles()->oops_do(f)`，随后处理 JVMTI deferred locals、`_vm_result_oop`、`_exception_oop` 等。
- `push_jni_handle_block()` / `pop_jni_handle_block()` 是 JNI 局部帧的底座：push 把旧链头挂到 `_pop_frame_link` 并安装新块；pop 恢复旧链头并通过 `release_block(old_handles, this)` 归还新链。`JNIHandleMark`（`javaThread.hpp`）是它的 RAII 包装，实际用于 `JvmtiEventMark`、`AgentEventMark` 等 JNI 事件回调，保证一次回调内创建的局部引用不泄漏到外层。

**为什么 JNI 帧必须用独立的 `_active_handles` 而不是复用 `_handle_area`**：

1. **失效时机不同**。Arena 句柄被 `HandleMark` 按 C++ 作用域成批作废，而局部引用的生命周期是 **native 方法的一次调用帧**，还允许 native 代码用 `DeleteLocalRef` / `PushLocalFrame` / `PopLocalFrame` 精确操纵——需要一个能支持"按引用删除、按帧整段重置"的独立结构。
2. **所有权暴露给了 VM 之外**。`jobject` 会被 native 代码存进自己的变量、做算术比较；句柄区的 cell 被 `HandleMark` 回滚后地址可能立刻重分配，`jobject` 若指向那里就是不可检测的野指针。`JNIHandleBlock` 的块以整链缓存/释放，配合低 2 bit tag 与 free list 标记才谈得上 `-Xcheck:jni` 的有效性校验。
3. **线程状态约束**。`ResetNoHandleMark` 的注释规定 `_thread_in_native` 不得创建 handle，但 JNI 线程大量活动发生在 native 态与 in-Java 的**包装器**边界上；引用表由 native wrapper 在进入 Java 的窗口里维护，两套机制的触达状态不同。
4. **批量重置的粒度不同**。`JNIHandleMark` 提供的是换一整块引用链表，而不是回滚 Arena 水位，适合"在 VM 线程上临时执行一段 JNI 逻辑"或一次 JVMTI 事件回调的场景。

对象在两套体系里的摆渡接口是 `JNIHandles::make_local` 与 `JNIHandles::resolve`（`runtime/jniHandles.hpp`）。

![线程身上的四套引用存储](./img/handles-thread-storage-map-sketch.svg)

<p style="text-align: center;">图 3. 线程身上的四套引用存储：读法是比较每张卡片的存储位置、GC 根、生命周期与跨线程边界，先把四套结构分开再看底部的扫描入口。</p>

## Internal Implementation of JNI Reference Tables

与 [JNI](/docs/CS/Java/JDK/Basic/JNI.md) 的分工：那篇讲程序员可见的引用语义与 API 用法；本节只回答"`jobject` 在 HotSpot 里**到底是什么位型**、三种引用各存进哪张表"。

### The Two-Bit Tag Packed into jobject

```cpp
// runtime/jniHandles.hpp
enum TypeTag {
  local = 0b00,
  weak_global = 0b01,
  global = 0b10,
};
static const uintptr_t tag_size = 2;
static const uintptr_t tag_mask = ((1u << tag_size) - 1u);
```

注释解释了这个设计的动机："Low tag bits in jobject used to distinguish its type. **Checking the underlying storage type is unsuitable for performance reasons**."——resolve 一个 jobject 时不必反查它属于哪张表，看低两位就够。三种 tag 对应的 `*_ptr` 提取全是加减法（`jniHandles.inline.hpp`）：

- `local_ptr(h) = reinterpret_cast<oop*>(h)`，tag 为 0；
- `global_ptr(h) = h - 2`，槽地址加 `TypeTag::global` 后返回；
- `weak_global_ptr(h) = h - 1`，槽地址加 `TypeTag::weak_global` 后返回。

`resolve_impl` 的顺序是先判 `is_weak_global_tagged`，再判 `is_global_tagged`，否则按 local 解引用；解析前断言线程不在 `_thread_in_native`，弱全局读取用 `ON_PHANTOM_OOP_REF` 装饰器，非 external guard 路径断言结果非 null。`handle_type`（`GetObjectRefType` 的底座）则先看 tag，再查 `OopStorage::allocation_status == ALLOCATED_ENTRY`：被 `DeleteGlobalRef` 删除的全局引用会被判为 invalid，而不是错误地解引用。弱全局 tag 查 `weak_global_handles()->allocation_status`；两者都不命中的情况下才用 `is_local_handle(thread, handle)` 或 `is_frame_handle(thread, handle)` 判 local。注意 `is_local_handle` 只沿 `active_handles` 链和 `pop_frame_link` 调用 `chain_contains`，而 `JNIHandleBlock::contains` 只检查 `&_handles[0] <= handle < &_handles[_top]`——因此已删除但地址仍落在块内的局部引用仍可能被归类为 local。

### Local References and the JNIHandleBlock Chain

`JNIHandleBlock` 就是句柄区思想的定长版（`runtime/jniHandles.hpp`）：

```cpp
enum SomeConstants {
  block_size_in_oops = 32                    // Number of handles per handle block
};
uintptr_t       _handles[block_size_in_oops]; // The handles
int             _top;                         // Index of next unused handle
int             _allocate_before_rebuild;     // Number of blocks to allocate before rebuilding free list
JNIHandleBlock* _next;                        // Link to next block

// 以下字段仅链头块使用：
JNIHandleBlock* _last;                        // Last block in use
JNIHandleBlock* _pop_frame_link;              // Block to restore on PopLocalFrame call
uintptr_t*      _free_list;                   // Handle free list
```

要点逐个对应源码：

- **jobject 就是槽位地址**：`allocate_handle` 返回 `(jobject)handle`，`handle` 是 `&(_last->_handles[_top++])` 或从 free list 摘下来的槽。指针天然按 4/8 字节对齐，低 2 bit 恒为 0，正好充当 `local = 0b00` tag——老书里 `(block << 5) + index` 的编码已不存在。
- **懒重置（`_top == 0`）**：首次分配或刚进入 native 被 zap 后，`allocate_handle` 会把 `_next` 上所有尾随块的 `_top` 清 0（遇到已清空块可提前停）、清空 `_free_list`、把 `_last` 重新指向自己并 zap 当前块。旧局部引用从此不再被当作 GC 根。
- **分配顺序**：先尝试 `_last->_top < 32` 的 bump 槽；再尝试 `_free_list`（摘链时对 next 指针 `untag`）；再切到 `_last->_next` 的下一块（递归重试）；都没有时才看 `_allocate_before_rebuild`：为 0 就 `rebuild_free_list()`，否则 `allocate_block(caller)` 追加新块并递减计数，然后重试。
- **free list 与 oop 区分**：`_handles[i]` 既能装 oop 也能装链表指针，用 bit0 tag 区分（`tag_free_list` / `is_tagged_free_list`），并有 `STATIC_ASSERT(sizeof(oop) == sizeof(uintptr_t))` 兜底。
- **`DeleteLocalRef` 只清槽不还位**：`destroy_local` 仅 `*local_ptr(handle) = nullptr`。空槽只有在链上所有块**填满之后**，由 `rebuild_free_list()` 统一扫描重新串成 free list；该函数断言遍历到的每块 `_top == block_size_in_oops`。启发式是：若空槽超过总数一半则下次继续重扫；否则按 `extra = total - 2*free`、`_allocate_before_rebuild = ceil(extra / 32)` 先追加若干新块再考虑重扫，避免反复 O(链长) 扫描。
- **越界扩容**：`allocate_block` 先查线程本地 `_free_handle_block`，命中则免锁复用；否则 `new JNIHandleBlock` 并 zap。`make_local` 默认 `EXIT_OOM`，`NewLocalRef` 等路径传 `RETURN_NULL`，支持返回 `nullptr` 而不是退出 VM。
- **GC 遍历 `oops_do`**：沿链头块的 `_next` 扫每块 `_handles[0.._top)`，跳过 0 与 `is_tagged_free_list(value)`（`value & 1`）；遇到 `_top < 32` 的块就 `break`（后续块视为过期），然后沿 `pop_frame_link` 继续扫旧帧链。
- **`PushLocalFrame` / `PopLocalFrame`**：push 先做容量校验，然后 `thread->push_jni_handle_block()`——总会压入新块，把旧链头挂进 `_pop_frame_link`。pop 先读 `pop_frame_link`，把返回值 `result` 解析成 `Handle` 保存，恢复旧链头并 `release_block(old_handles, thread)`；源码兼容"没有对应 Push 的 Pop"：只有 `pop_frame_link != nullptr` 才真正弹出。`release_block` 会把归还链和 `pop_frame_link` 继续递归归还，作为调用次数不匹配时的防呆。
- **块释放缓存**：`release_block(block, thread)` 在 `thread != nullptr` 时先 zap 归还块，再把它放到 `thread->free_handle_block()` 链头，并把原 freelist 接到这条归还链尾；`thread == nullptr` 则沿 `_next` 逐块 delete。
- **JNIHandleMark 与 JavaCallWrapper**：`JNIHandleMark` 包一层 `push_jni_handle_block()/pop_jni_handle_block()`，用于一次 JVMTI 事件回调隔离局部引用帧；`JavaCallWrapper` 在进入 Java 调用前保存旧 `active_handles` 并安装新块，析构恢复，隔离一次 Java 调用的局部引用。

![JNI 引用 tag 与 JNIHandleBlock](./img/handles-jni-ref-blocks-sketch.svg)

<p style="text-align: center;">图 4. JNI 引用 tag 与 JNIHandleBlock：读法是先看低两位 tag 如何区分 local、weak、global，再看 32 槽块链的分配、free list、懒重置与 GC 扫描边界。</p>

### Global and Weak Global References in OopStorage

```cpp
// runtime/jniHandles.cpp
void jni_handles_init() {
  JNIHandles::_global_handles = OopStorageSet::create_strong("JNI Global", mtInternal);
  JNIHandles::_weak_global_handles = OopStorageSet::create_weak("JNI Weak", mtInternal);
}
```

`make_global` 先断言当前不在 STW GC 暂停中、线程也不在 `_thread_in_native`；空 handle 直接返回 `nullptr`。否则从 `global_handles()->allocate()` 要一个 `oop*` 槽，`NativeAccess<>::oop_store` 写入（必须走 GC 屏障，因为 OopStorage 可能被并发标记遍历——这正是它与句柄区 `replace` 无屏障的镜像对照），然后把 `reinterpret_cast<char*>(ptr) + TypeTag::global` 当作 jobject 返回。`make_weak_global` 同构，差异全部在访问装饰器：写用 `NativeAccess<ON_PHANTOM_OOP_REF>::oop_store`，即**幽灵引用**语义，配合 `weak_oops_do` 由 GC 在对象不可达时把槽清 0（`is_weak_global_cleared` 用 `ON_PHANTOM_OOP_REF | AS_NO_KEEPALIVE` 直接读槽判断）。`destroy_global` / `destroy_weak_global` 先按对应装饰器把槽写空，再 `release` 归还槽位。

OopStorage 自身的定位见 `gc/shared/oopStorage.hpp` 的注释："OopStorage supports management of **off-heap references** to objects allocated in the Java heap"，内部按 Block 组织，设计目标是分配/释放、GC 并发遍历、非 GC 工具 safepoint 遍历四者共存。JNI 全局表只是它众多用户之一，此外还有 `ClassLoaderData::ChunkedHandleList`、`ModuleEntry::_module_handle` 等。

### OopStorage Blocks and OopHandle

`OopStorage` 的 `Block` 是堆外引用槽位的分配单元（`gc/shared/oopStorage.inline.hpp`）：

- 开头是 `oop _data[BitsPerWord]`（LP64 下 64 个槽），紧跟 `volatile uintx _allocated_bitmask`、`_owner_address`、`_allocation_list_entry`、`_deferred_updates_next`、`_release_refcount` 等字段。
- 块按 `block_alignment = sizeof(oop) * BitsPerByte`（LP64 下 64 字节）对齐；`allocation_status` 返回 `INVALID` / `UNALLOCATED_ENTRY` / `ALLOCATED_ENTRY`，用于判别引用是否仍有效。
- 空块要等 `_release_refcount == 0` 且没有 deferred updates 才安全删除，避免释放路径与 GC 更新并发踩踏。

`OopHandle` 是对 OopStorage 槽的 C++ 包装（`oops/oopHandle.hpp`）：

```cpp
class OopHandle {
  oop* _obj;
 public:
  explicit OopHandle(oop* w) : _obj(w) {}
  OopHandle(OopStorage* storage, oop obj);
  OopHandle(const OopHandle& copy) : _obj(copy._obj) {}

  inline oop resolve() const;    // NativeAccess 加载
  inline oop peek() const;       // AS_NO_KEEPALIVE 加载
  inline void release(OopStorage* storage);
  inline void replace(oop obj);
  inline oop xchg(oop new_value);
  inline oop cmpxchg(oop old_value, oop new_value);
};
```

构造从 `storage->allocate()` 取槽并 `NativeAccess<>::oop_store`；`resolve()` 用普通 `NativeAccess<>::oop_load`，`peek()` 用 `AS_NO_KEEPALIVE` 不延长对象存活；`release(storage)` 先 `NativeAccess<>::oop_store(nullptr)` 再 `storage->release(_obj)` 并清空自身；`replace`、`xchg`、`cmpxchg` 分别走带屏障的写与 `MO_SEQ_CST` 原子操作。拷贝构造只是复制 `_obj` 共享槽位，而拷贝赋值断言 `is_empty() || copy.is_empty()`（允许把空句柄覆盖到已有句柄上，或把句柄贴到刚初始化的原始内存里），另有 `swap` 可交换槽位。

### Why EnsureLocalCapacity and DeleteLocalRef Still Matter

JDK 25 的 `EnsureLocalCapacity` 只有一条实现（`prims/jni.cpp`）：检查 `capacity >= 0 && (MaxJNILocalCapacity <= 0 || capacity <= MaxJNILocalCapacity)` 则 `JNI_OK`，否则 `JNI_ERR`。**不预分配任何块**——`MaxJNILocalCapacity` 是 product 参数，默认 65536（`<=0` 表示无限），`PushLocalFrame` 里也有同样的上限校验，校验通过后总是调用 `push_jni_handle_block()` 压入新块。它仍然存在的原因：

1. **可移植契约**：局部引用数量在别的 JVM 或别的时代可能是**硬上限**，规范语义要求"超出容量时此调用是唯一合法的预报错点"；HotSpot 用一条 flag 校验兑现语义，代码换 JVM 不炸。
2. **显式失败点**：不校验的话，超大的 `PushLocalFrame(N)` 会在后续每次 `NewObject` 时随机爆 native OOM；校验让失败发生在意图表达处。
3. **容量仍是真资源**：自动增长只是"每次一块"，块内存是 `mtInternal` 的 native 堆，且**每块都在 GC roots 里**。`DeleteLocalRef` 在长循环里依然必需——不清零的槽位（a）让对象一直被当局部引用根持有，（b）在整链填满前不进入 free list，表现为句柄链持续变长。HotSpot 无法替你推断"这个引用之后不再用了"，只能靠显式删除。

## What -Xcheck:jni Verifies

flag `CheckJNICalls`（product bool，默认 false，"Verify all arguments to JNI calls"，`runtime/globals.hpp`）由 `-Xcheck:jni` 置位；若构建未编入 `INCLUDE_JNI_CHECK` 则打 warning 后忽略（`runtime/arguments.cpp`）。开启后的实际改动：

- **换函数表**。`jni_functions()` 在 `CheckJNICalls` 时返回 `jni_functions_check()`（`prims/jni.cpp`），即 `prims/jniCheck.cpp` 的 `checked_jni_NativeInterface`——200 多个入口全部换成包了一层校验的 `check_*` 函数。
- **参数有效性校验**：以 `check_pending_exception` 为例，每次调用检查线程上是否有**未检查就发起下一次 JNI 调用**的挂起异常，命中则 `NativeReportJNIWarning` 打 `"JNI call made with exception pending"` 或 "without checking exceptions when required to from ..." 并打印 JNI 栈（`jniCheck.cpp`）。它的注释逐字引用了 JNI 规范中"哪些函数必须由程序员主动查异常"的条款。引用槽位的有效性用上一节的 `is_local_handle` / `is_global_handle` / `is_weak_global_handle` 判定。
- **降级快速路径**：`UseFastJNIAccessors` 生成的快速 GetField 入口**只在未开 check 时**才被打进函数表（`jni.cpp`），保证字段访问也走校验版本。
- **周期性守护**：`JniPeriodicChecker::engage()` 在 `CheckJNICalls` 时挂一个周期任务，用于侦测"JNI 应用引发的环境破坏"——注释点名了信号处理劫持与 `va 0x0` 被 mmap 覆盖之类的场景（`runtime/jniPeriodicChecker.hpp`、`runtime/threads.cpp`）。
- **警告而非崩溃**：校验失败默认 `WARNING in native method: ...` 打到 tty 并尽量继续（`jniCheck.cpp` 的 `NativeReportJNIWarning`），与致命错误区分；`resolve_external_guard` 则把"外部传来的可疑引用"统一解析为 null 处理（`jniHandles.cpp`）：删除句柄会当作 null，但已删除又被重新分配的槽位无法检测。

`VerifyJNIFields`（develop，debug 构建默认 true）是另一条独立的字段 ID 校验开关（`globals.hpp`），与 `-Xcheck:jni` 互补。

## Costs and Workarounds

### Handle Leaks and Area Growth

句柄区没有逐项释放，一切清理都押在 `HandleMark` 的水位回滚上。典型事故形态是**长循环 / 长生命周期 native 帧**里配 handle：`JNI_OnLoad`、agent、或一个大解析函数内每次迭代 `Handle h(THREAD, ...)` 而不套内层 `HandleMark`，Arena 就以 32K 一块的速度持续挂 chunk，且每个 cell 都是活引用根，把本该回收的对象成批钉住。debug 构建的 `"memory leak: allocating handle outside HandleMark"` 断言拦截的是更恶劣的"根本不在任何 HandleMark 里"的场景。标准解法：

```cpp
for (...) {
  HandleMark hm(THREAD);        // 每轮迭代回滚水位
  InstanceHandle h(THREAD, compute(THREAD));
  use(h);
}                               // h 连同本轮 cell 一起作废
```

若只需要一个值跨边界存活，按 `handles.hpp` 的注释转成裸 `oop` 或局部 JNI 引用。

### Steady-State Overhead

一次 handle 分配是 bump 指针加一次写（两条指令级操作）；一次 `HandleMark` 构造/析构是 5 个字段的保存恢复加链表摘挂，析构时若期间开过新 chunk 还要 `Chunk::next_chop` 归还 chunk 池（`handles.cpp`）。对绝大多数 runtime 路径这可以忽略，但：

- **能免则免**：`HandleMarkCleaner` 用"借用深层已有现场"的方式把构造侧开销摊成零，适合 `VM_ENTRY_BASE`、解释器帧边界这种高频点（`handles.hpp`）。
- **C1 式硬约束**：确定不配句柄的路径用 `NoHandleMark` 把约定固化为断言（`c1_Runtime1.cpp`）。
- **空 handle 不分配**：`Handle(THREAD, nullptr)` 不碰 Arena，只把 `_handle` 置空；但在需要频繁判空的热路径里，直接传 `oop` 或 `nullptr` 往往比构造 handle 更直白。

### Cross-Frame and Long-Lived Use of OopHandle

- **native 边界**：交给外部代码的只能是引用表里的 `jobject`，理由见"线程身上的几套存储"一节。
- **OopHandle 解决的是第三个问题**：既不是"当前 C++ 作用域内保命"（Handle 管这个），也不是"给 native 代码用"（引用表管这个），而是**存进堆外长生命周期数据结构**的引用——`OopHandle` 包裹一个指向 `OopStorage` 槽位的 `oop*`，槽位地址自分配至 `release()` 期间稳定，可以嵌在 Metaspace / CHeap 对象里；访问必须走带屏障的 `NativeAccess`，因为槽位**会被并发遍历**。用户包括 `ClassLoaderData` 的 `ChunkedHandleList _handles`——持有常量池数组、Module 等"与 ClassLoader 同生命周期"的对象（`classfile/classLoaderData.hpp`），以及 `ModuleEntry::_module_handle`（`classfile/moduleEntry.hpp`）、JNI 全局表本身。
- **四套机制对照**：

| 维度 | Handle + HandleArea | JNI 局部引用 | MetadataHandle | OopHandle + OopStorage |
| :-- | :-- | :-- | :-- | :-- |
| 存储 | 线程私有 Arena | 线程私有 32 槽块链 | 线程私有 `GrowableArray<Metadata*>` | 全局堆外表，分块位图 |
| GC 角色 | GC 根，safepoint 下扫 | GC 根，线程扫 active_handles | 不是 GC 根，重定义时标记 | GC 根 / weak 根，支持并发遍历 |
| 回收 | HandleMark 水位回滚 | DeleteLocalRef / 帧弹出 / release | 析构时尾部查找并 remove | 显式 `release(storage)` |
| 遍历屏障 | 无（线程私有，safepoint 独占） | 局部无；全局/弱有 | 无（不参与移动） | 有（NativeAccess 原子接口） |
| 暴露给 | VM 内部 C++ 代码 | native 代码（`jobject`） | VM 内部元数据调用 | VM 内长期数据结构 |
| 跨线程 | 禁止（cell 随 mark 作废） | local 禁，global/weak 可 | 禁止 | 可（原子接口齐备） |

### Debug vs Release and the Retired OWNING_HANDLE

老材料里的句柄"所有权"追踪宏 `OWNING_HANDLE` / `OWNING_COMPILEDHANDLE`（debug 下让 handle 赋值检查源 handle 是否 owned，用于抓"跨作用域复制 handle"错误）**在 JDK 25 全树无命中，连同旧句柄区实现一起被删除**。当前的 debug/release 差异由这一组机制承担：

| 开关 / 类 | 生效条件 | 行为 |
| :-- | :-- | :-- |
| `assert_handle_mark_nesting` | ASSERT | 无 HandleMark / 在 NoHandleMark 内分配即断言 |
| `NoHandleMark` / `ResetNoHandleMark` | ASSERT | 禁配句柄区与其豁免窗口（`handles.cpp`） |
| `ZapVMHandleArea` | develop，debug 默认 true | 回滚区填 0xBC，抓 use-after-pop |
| `CHECK_UNHANDLED_OOPS` 构建 | 特殊构建 | `oop` 变包装类，登记/注销每个 oop，抓裸 oop 逃逸（`oopsHierarchy.hpp`） |
| `-Xcheck:jni` | 运行时 flag | 换 checked JNI 函数表并周期校验 |

设计上"谁持有 cell、谁能复制 handle"不再由类型系统记账，而是收敛为两条更简单的纪律：**handle 是廉价的值对象，随 HandleMark 生死**；需要长命就换引用表或 OopHandle。

## Links

- [JNI](/docs/CS/Java/JDK/Basic/JNI.md)
- [Oop 与 Klass](/docs/CS/Java/JDK/JVM/Oop-Klass.md)
- [Thread](/docs/CS/Java/JDK/JVM/Thread.md)
- [frame](/docs/CS/Java/JDK/JVM/frame.md)
- [GC](/docs/CS/Java/JDK/JVM/GC/GC.md)
- [Ref](/docs/CS/Java/JDK/Basic/Ref.md)

## References

- [JNI Specification: Design](https://docs.oracle.com/en/java/javase/25/docs/specs/jni/design.html)
- [JNI Specification: Functions](https://docs.oracle.com/en/java/javase/25/docs/specs/jni/functions.html)
- [java(1) man page — -Xcheck:jni option](https://docs.oracle.com/en/java/javase/25/tools/man-java-1.html)
- [JNI Frequently Asked Questions for the Java Platform](https://docs.oracle.com/en/java/javase/25/vm/jni-frequently-asked-questions.html)