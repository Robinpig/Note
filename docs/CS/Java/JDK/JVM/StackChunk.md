## Introduction

`StackChunk` 是虚拟线程的「栈住址」：当 `Continuation` 被冻结（freeze）时，原本长在载体线程栈上的那一段帧被按原样抄进一个 Java 堆上的对象，这个对象就是 `jdk.internal.vm.StackChunk`。从 HotSpot 的视角看，它是一种**变长的 `InstanceOop`**，由专门的 `InstanceStackChunkKlass`（继承 `InstanceKlass`）描述，头部是一组元数据字段，后面跟一大段原始栈字，尾部再跟一块供 GC 使用的位图。

它解决的是「栈不能自己搬家」这个硬约束：OS 线程栈是连续的、地址固定的，而虚拟线程的栈要能随对象一起被 GC 移动、被压缩、被扫描。于是 HotSpot 把「活的调用栈」切成两半——**正在跑的帧留在栈上，暂停的帧躺在堆里的 chunk 中**，并且定义了一套帧级的编码规则，让 `StackChunkFrameStream` 能从 chunk 的任意位置解出一帧，也让 GC 能按位图只扫描真正是 oop 的那个槽。

<div style="text-align: center;">

![StackChunk 的布局、标志位与 GC 协议](./img/stackchunk-layout-sketch.svg)

<p style="text-align: center;">图 1. StackChunk 的三段式布局（头部元数据、栈区、GC 位图）与标志位：gc_mode 是一位单调的终点位，一旦置起，这个 chunk 就永远走慢路径</p>

</div>

> [!NOTE]
> 本篇以 `jdk-25.0.5-ga` 为基线，源码集中在 `oops/stackChunkOop.{hpp,cpp,inline.hpp}`、`oops/instanceStackChunkKlass.{hpp,cpp,inline.hpp}`、`runtime/stackChunkFrameStream.*`、`runtime/continuationFreezeThaw.cpp` 与 `gc/shared/continuationGCSupport.inline.hpp`。冰冻与解冻的调用链见 [Continuation](/docs/CS/Java/JDK/JVM/Continuation.md)。源码引文只标文件名与函数名，不引行号。
>
> - 头部字段的偏移量由 `continuationJavaClasses.cpp` 里的 `STACKCHUNK_FIELDS_DO` 与 `STACKCHUNK_INJECTED_FIELDS` 两组宏统一计算；`cont`、`flags`、`pc`、`maxThawingSize`、`lockStackSize` 是 VM 注入的字段，Java 源码里看不到声明。
> - 所有尺寸（`size`、`sp`、`bottom`、`maxThawingSize`）的单位都是 **word**（`intptr_t`），不是字节。
> - 一个 chunk 的全部方法都只在 `stackChunkOopDesc` 上（`oops/stackChunkOop.hpp`），Java 侧只留了 `parent()` 与 `isEmpty()` 两个便利方法。

## Object Layout

Java 侧能看到的 `StackChunk` 类只有四个字段和一句注释：

```java
public final class StackChunk {
    public static void init() {}

    private StackChunk parent;
    private int size;    // in words
    private int sp;      // in words
    private int bottom;  // in words

    // The stack itself is appended here by the VM, as well as some injected fields

    public StackChunk parent() { return parent; }
    public boolean isEmpty()   { return sp == bottom; }
}
```

VM 侧另有五个注入字段：

```cpp
#define STACKCHUNK_INJECTED_FIELDS(macro)                                          \
  macro(jdk_internal_vm_StackChunk, cont,            continuation_signature, false) \
  macro(jdk_internal_vm_StackChunk, flags,           byte_signature,         false) \
  macro(jdk_internal_vm_StackChunk, pc,              intptr_signature,       false) \
  macro(jdk_internal_vm_StackChunk, maxThawingSize,  int_signature,          false) \
  macro(jdk_internal_vm_StackChunk, lockStackSize,   byte_signature,         false) \
```

于是对象在堆里的物理布局（地址从低到高）是：

| 区域 | 内容 | 怎么定位 |
| :-- | :-- | :-- |
| 对象头 + 字段区 | mark、klass，加上 `parent`、`size`、`sp`、`bottom`、`cont`、`flags`、`pc`、`maxThawingSize`、`lockStackSize` | 字段偏移由 `STACKCHUNK_FIELDS_DO` / `STACKCHUNK_INJECTED_FIELDS` 决定 |
| 栈区（stack blob） | `size` 个 word：锁栈（可选）+ 帧 + 栈参数，从高地址向低地址生长 | `start_address() = oop + InstanceStackChunkKlass::offset_of_stack()`，`end_address() = start_address() + size` |
| GC 数据区 | oop 位图，为栈区里「每个可能的 oop 槽」留一位 | `gc_data() = start_of_stack() + size`；`bitmap()` 把这块内存当成 `BitMapView` 用 |

`offset_of_stack` 就是实例字段区的末尾：

```cpp
void InstanceStackChunkKlass::init_offset_of_stack() {
  // Cache the offset of the static fields in the Class instance
  assert(_offset_of_stack == 0, "once");
  _offset_of_stack = cast(vmClasses::StackChunk_klass())->size_helper() << LogHeapWordSize;
}
```

整个对象的字数由 `instance_size` 算出，GC 数据区的大小按「栈区里每 `HeapOopSize` 字节一位」来算：

```cpp
inline size_t InstanceStackChunkKlass::instance_size(size_t stack_size_in_words) const {
  return align_object_size(size_helper() + stack_size_in_words + gc_data_size(stack_size_in_words));
}

inline size_t InstanceStackChunkKlass::bitmap_size_in_bits(size_t stack_size_in_words) {
  // Need one bit per potential narrowOop* or oop* address.
  size_t size_in_bits = stack_size_in_words << (LogBitsPerWord - LogBitsPerHeapOop);

  return align_up(size_in_bits, BitsPerWord);
}

inline size_t InstanceStackChunkKlass::gc_data_size(size_t stack_size_in_words) {
  // At the moment all GCs are okay with GC data big enough to fit a bit map
  return bitmap_size(stack_size_in_words);
}
```

按这个公式，开了压缩指针（`LogBitsPerHeapOop == 5`）的 64 位平台上，每个栈字对应 2 个 bit：位图大约是栈区的 3.1%；不开压缩指针则是每字 1 bit（约 1.6%）。这就是「StackChunk 的额外内存开销」的准确答案，而不是拍一个百分比。

### Size, SP, Bottom

三个整数字段定义了一个「栈区里的窗口」：

- `size`：栈区的总词数（分配时的 `stack_size`），从此不再改变；
- `bottom`：最底帧的下界（高地址端往下数），分配空 chunk 时 `bottom = size - argsize_md`，其中 `argsize_md` 是「最底帧的栈参数 + 顶部元数据」；
- `sp`：当前最顶帧的位置；`is_empty()` 就是 `sp == bottom`。

`argsize()` 是个派生量，只能对非空 chunk 问：

```cpp
inline int stackChunkOopDesc::argsize() const {
  assert(!is_empty(), "should not ask for argsize in empty chunk");
  return stack_size() - bottom() - frame::metadata_words_at_top;
}
```

`is_usable_in_chunk` 说明了一帧的数据可以落在哪一段：

```cpp
bool stackChunkOopDesc::is_usable_in_chunk(void* p) const {
  HeapWord* start = (HeapWord*)start_address() + sp() - frame::metadata_words_at_bottom;
  HeapWord* end = start + stack_size();
  return (HeapWord*)p >= start && (HeapWord*)p < end;
}
```

注意下界是 `start_address() + sp() - metadata_words_at_bottom` 而不是 `+ sp()`：最顶帧的 metadata（pc/fp）压在 `sp` 之下，栈 walker 读它时要合法。

### LockStack and Stack Arguments

栈区的**最开头**（低地址端）留给 LockStack：`freeze_lockstack` 把线程的 LockStack 拷到 `chunk->start_address()`，并断言 `chunk->sp_address() - chunk->start_address() >= _monitors_in_lockstack`；`thaw_lockstack` 再搬回去并清 `lockStackSize` 与 `FLAG_HAS_LOCKSTACK`。这也就是「轻量锁的 monitor 记录随虚拟线程一起睡在堆里」的落点。

另一个容易忽略的事实是**栈参数会重复存储**：新分配 chunk 冻结时，最底帧的栈参数既存在于 chunk 里（满足 chunk 自身可被 walk 的需要），也存在于父 chunk 的最顶帧里（它作为调用者的参数区）。`finalize_freeze` 里那个 `overlap` 变量就是用来扣掉两份之间的重叠量，避免体积重复计算。

## Reading Frames From A Chunk

`StackChunkFrameStream<frame_kind>` 是 chunk 的「帧读取器」：给定一个 chunk，它从 `start_address() + sp` 一路走到 `bottom_address()`，每一步解出一帧。两个模板实例分别面向不同前提：

| 模板参数 | 前提 | 用途 |
| :-- | :-- | :-- |
| `ChunkFrames::CompiledOnly` | chunk 里全是编译帧（`!has_mixed_frames()`） | 快路径单帧解冻、快路径验证 |
| `ChunkFrames::Mixed` | 可能含解释器帧、stub 帧 | 慢路径、栈遍历、GC 扫描 |

构造时先做一次 `get_cb()`：用 chunk 里存的 `pc` 去 `CodeCache` 找 blob，由此决定这帧是 nmethod（编译帧）、解释器（`Interpreter::contains(pc())`）、还是 runtime stub。对 stub 帧要立刻 `get_oopmap(pc(), 0)` 取 OopMap——stub 帧的 oop 位置不随方法变化，只能从 nmethod 的 constant OopMap 里查。

几个关键查询都有对应的实现细节：

- `is_done()`：`_sp >= _end`（`_end = chunk->bottom_address()`）；
- `pc()`：不是从栈字里读，而是从 chunk 头部读 `chunk->pc()`——**chunk 头部保存的是最顶帧的返回地址**，其余帧的返回地址在帧自己的 metadata 里；
- `frame_size()`：编译帧取 `cb()->frame_size() + stack_argsize()`（注意还要加 `metadata_words_at_top`，由调用方算），解释器帧取 `interpreter_frame_size()`（按 `Method::max_stack` 与 locals 推算，不依赖实际栈指针）；
- `next(map)`：先 `update_reg_map(map)` 更新寄存器映射（callee-saved 与 oop 位置），再前进到调用者帧；解释器帧单独走 `next_for_interpreter_frame()`，因为它的 `unextended_sp` 要按表达式栈动态算；
- `to_frame()`：把当前位置做成一个 `frame`，`frame::is_heap_frame()` 为真——它只是 `(sp, fp, pc)` 三个值加上「在堆里」的标志，不再有物理连续性保证。

解释器帧在 chunk 里是「相对化」过的：`interpreter_frame_method`、`interpreter_frame_bcp`、`interpreter_frame_local_at` 这些访问器都把相对偏移加回 `start_address()` 才得到地址。所以同一个解释器帧在栈上和 chunk 里的字节内容**不同**——这也是为什么快路径只能处理编译帧，而慢路径的 thaw 必须对解释器帧做 `derelativize_interpreted_frame_metadata`。

## Flags

`flags` 是一个 8 位字段，7 位有名字：

```cpp
  static const uint8_t FLAG_HAS_INTERPRETED_FRAMES = 1 << 0;
  static const uint8_t FLAG_CLAIM_RELATIVIZE = 1 << 1; // Only one thread claims relativization of derived pointers
  static const uint8_t FLAG_NOTIFY_RELATIVIZE = 1 << 2; // Someone is waiting for relativization to complete
  static const uint8_t FLAG_GC_MODE = 1 << 3; // Once true it and FLAG_HAS_INTERPRETED_FRAMES can't change
  static const uint8_t FLAG_HAS_BITMAP = 1 << 4; // Can only be true if FLAG_GC_MODE is true
  static const uint8_t FLAG_HAS_LOCKSTACK = 1 << 5; // LockStack was copied into stackChunk
  static const uint8_t FLAG_PREEMPTED = 1 << 6; // Continuation was unmounted from inside VM
```

| 位 | 谁置它 | 对路径的影响 |
| :-- | :-- | :-- |
| `HAS_INTERPRETED_FRAMES` | 慢路径 `finalize_freeze` 里 `set_has_mixed_frames(true)` | 快路径 freeze 拒绝（`has_mixed_frames()`）；thaw 本来就会因为别的位走慢路径 |
| `CLAIM_RELATIVIZE` / `NOTIFY_RELATIVIZE` | 并发相对化的抢占与等待协议 | 只是并发控制位，不影响 freeze/thaw 路径 |
| `GC_MODE` | `transform()` 或 `relativize_derived_pointers_concurrently` 的 `release_relativization` | **终点位**：之后 `is_gc_mode()` 恒真，快路径永久拒绝这个 chunk |
| `HAS_BITMAP` | `transform()` | 表示 `gc_data()` 那块位图有效；快路径断言 `!has_bitmap()` |
| `HAS_LOCKSTACK` | `freeze_lockstack` | thaw 需要先 `thaw_lockstack` 才能快；thaw_slow 摘掉后会重试快路径 |
| `PREEMPTED` | `preempt_epilog` | thaw 走 `handle_preempted_continuation`（恢复 monitor 操作）；清掉后可重试快路径 |

有两个组合判断值得记住：

```cpp
inline bool stackChunkOopDesc::has_thaw_slowpath_condition() const { return flags() != 0; }
```

`can_thaw_fast` 要求 `flags() == 0`：**any flag** 都意味着「先走慢路径处理它，处理完清掉位、再看能不能快」。这就是 `thaw_slow` 里 `retry_fast_path` 的逻辑基础。

`has_mixed_frames()` / `set_has_mixed_frames()` 只允许在「没有其它位」时翻转：

```cpp
inline void stackChunkOopDesc::set_has_mixed_frames(bool value) {
  assert((flags() & ~(FLAG_HAS_INTERPRETED_FRAMES | FLAG_PREEMPTED)) == 0, "other flags should not be set");
  set_flag(FLAG_HAS_INTERPRETED_FRAMES, value);
}
```

用注释里的原话解释 GC_MODE 的单调性：「Once true it and FLAG_HAS_INTERPRETED_FRAMES can't change」——一旦 chunk 进入 GC 模式，它里面的帧类型与相对化状态就冻结了，不能再被 freeze 复用、也不能改回混合帧。

## GC Protocol

一个 StackChunk 在 GC 眼里有两种身份：**年轻 chunk**（TLAB 里刚切出来、还没被任何 safepoint 看见）和**老 chunk**（被 GC 看见过、可能被晋升或并发标记）。两种身份的协议完全不同。

### Young Chunk: Oops Are Plain Oops

刚冻结出来的 chunk 位于年轻代，帧里的 oop 就是普通 oop，位图不存在（`HAS_BITMAP` 为假）。这时 GC 扫描它走 `InstanceStackChunkKlass::oop_oop_iterate`：对每一帧用 `StackChunkFrameStream` 迭代 oop（解释器帧按解释器 OopMap，编译帧按 nmethod 的 OopMap），再加上 lockstack 与头部字段：

```cpp
template <typename T, class OopClosureType>
inline void InstanceStackChunkKlass::oop_oop_iterate(oop obj, OopClosureType* closure) {
  stackChunkOop chunk = stackChunkOopDesc::cast(obj);
  if (Devirtualizer::do_metadata(closure)) {
    Devirtualizer::do_klass(closure, this);
  }
  oop_oop_iterate_stack<T>(chunk, closure);
  oop_oop_iterate_header<T>(chunk, closure);
  oop_oop_iterate_lockstack<T>(chunk, closure, chunk->range());
}
```

这条路很贵（要逐帧解码），所以 HotSpot 希望它只走一次：一旦 chunk 被 GC 扫过并可能晋升到老年代，就把它**转成 GC 模式**。

### Old Chunk: Transform Into GC Mode

什么时候转？`requires_barriers()` 是堆的一句话回答：

```cpp
inline bool stackChunkOopDesc::requires_barriers() {
  return Universe::heap()->requires_barriers(this);
}
```

G1 里 chunk 若不在年轻代（或被晋升）就需要屏障；`FreezeBase` 在分配时检查一次（`_barriers = chunk->requires_barriers()`），在 `finish_freeze` 里对「本次往老 chunk 写」做收尾：

```cpp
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

`transform_stack_chunk` 是 `transform()` 的薄包装，后者依次做四件事：

```cpp
void stackChunkOopDesc::transform() {
  assert(!is_gc_mode(), "Should only be called once per chunk");
  set_gc_mode(true);

  assert(!has_bitmap(), "Should only be set once");
  set_has_bitmap(true);
  bitmap().clear();

  TransformStackChunkClosure closure(this);
  iterate_stack(&closure);
  closure.do_lockstack();
}
```

`TransformStackChunkClosure::do_frame` 对每一帧做两件事：

1. `f.iterate_derived_pointers(&derived_cl, map)` —— 把派生指针（`base + offset` 里的派生值）**相对化**：`offset = derived - base`，原地存 offset。这样 GC 移动 base 对象时，派生指针不需要单独修正（注释强调 base 可能已过期，所以按 `uintptr_t` 读，绕过 oop 校验）。
2. `bs_chunk->encode_gc_mode(_chunk, &iterator)` —— 让屏障集（G1 / ZGC / Shenandoah）按自己的方式把这一帧的 oop 记进位图或自己的数据结构。

位图的一一对应关系在 `bit_index_for` 里：下标就是字节地址相对 `start_address()` 的槽号：

```cpp
template <typename OopT>
inline BitMap::idx_t stackChunkOopDesc::bit_index_for(OopT* p) const {
  assert(is_aligned(p, alignof(OopT)), "should be aligned: " PTR_FORMAT, p2i(p));
  assert(p >= (OopT*)start_address(), "Address not in chunk");
  return p - (OopT*)start_address();
}
```

开了压缩指针时 `OopT = narrowOop`（下标按 4 字节一格），否则 `OopT = oop`（8 字节一格）。`do_barriers<BarrierType::Load/Store>` 则是在对 chunk 里 oop 做 load/store 时按位图逐个走 `HeapAccess<>::oop_load` / `oop_store`（触发卡表或 SATB 屏障）——注释说明了原因：「invoke the write barriers so as not to miss oops in old chunks that haven't yet been concurrently scanned」。

### Concurrent Relativization

`transform()` 是在 STW 或持有 VM 锁的路径上做的；但 G1 的并发标记、ZGC/Shenandoah 的并发阶段也需要能安全地读一个 chunk 的派生指针，于是有 `relativize_derived_pointers_concurrently()`，它用两个标志位做一次性协议：

```cpp
bool stackChunkOopDesc::try_acquire_relativization() {
  for (;;) {
    uint8_t flags_before = flags_acquire();
    if ((flags_before & FLAG_GC_MODE) != 0) {
      // Terminal state - relativization is ensured
      return false;
    }

    if ((flags_before & FLAG_CLAIM_RELATIVIZE) != 0) {
      // Someone else has claimed relativization - wait for completion
      MonitorLocker ml(ContinuationRelativize_lock, Mutex::_no_safepoint_check_flag);
      ...
      continue;
    }

    if (try_set_flags(flags_before, flags_before | FLAG_CLAIM_RELATIVIZE)) {
      // Claimed relativization - let's do it
      return true;
    }
  }
}
```

抢到的人逐帧相对化并在最后 `release_relativization` 里置 `FLAG_GC_MODE`（terminal state），没抢到的人等 `ContinuationRelativize_lock` 上被 notify；全过程用 acquire/release 语义读写 flags，保证「看到 GC_MODE 就一定看到相对化之后的派生指针」。`thaw_slow` 里每次解冻前也会调一次 `relativize_chunk_concurrently(chunk)`（只在 ZGC/Shenandoah 开启时真正做事），并注释「Call this first to avoid racing with GC threads later when modifying the chunk flags」。

这段协议解释了注释里的那句话为什么成立：`FLAG_GC_MODE` 一旦置位，「派生指针已相对化」这件事对任何线程都可见，之后 chunk 只能被只读地扫描、不能再被原地改写。

## Writing And Clearing A Chunk

chunk 的写入口只有 freeze 的两种形态（快路径 `freeze_fast_copy`、慢路径 `finish_freeze`），它们的收尾都是一组字段赋值：

| 动作 | 快路径 | 慢路径 |
| :-- | :-- | :-- |
| 定位写入点 | `chunk_new_sp = chunk_start_sp - cont_size()` | `chunk->set_sp(chunk->to_offset(top.sp()))` |
| 搬数据 | `copy_to_chunk(from, to, cont_size())` 一次 memcpy | `copy_to_chunk` 每帧一次 + `relativize_interpreted_frame_metadata` |
| 修最底帧返回地址 | `patch_return_address_at(chunk_bottom_retaddr_slot, chunk->pc())` | `patch(f, hf, caller, is_bottom_frame)` |
| 记最顶帧返回地址 | `chunk->set_pc(return_address_at(_cont_stack_top - ret_addr_slot))` | `chunk->set_pc(top.pc())` |
| 记最大解冻尺寸 | `set_max_thawing_size(cont_size() 或累加)` | `max_thawing_size + _total_align_size` |
| 发布 | `_cont.write()` | `_cont.write()` |

`max_thawing_size` 是给 `prepare_thaw` 用的预算：它比帧实际占的栈字略大（加上对齐余量），thaw 时按它预留栈空间，所以它宁可多算不能少算。快路径里 `max_thawing_size` 记的是「本次冻结的 `cont_size()`」；往已有 chunk 里叠时，还要扣掉与旧 chunk 重叠的 argsize。

清空（thaw 之后）只有两种方式：

- `clear_chunk(chunk)`：`set_sp(bottom)`、`set_max_thawing_size(0)`，chunk 变成「空但可复用」；
- `finish_thaw` 里的摘链：只有 `seen_by_gc()`（有屏障或已进 GC 模式）时才真正 `_cont.set_tail(chunk->parent())` 丢掉它；否则保留空 chunk 并清 `has_mixed_frames`，等下一次 freeze 直接复用（`size_if_fast_freeze_available` 里空 chunk 是从 `stack_size` 起算的）。

## Printing And Verifying

`stackChunkOopDesc::print_on(verbose, st)` 与 `InstanceStackChunkKlass::print_chunk` 是调试输出，`verify()` 做一致性自检：逐帧遍历、核对 `size`/`sp`/`bottom`/`max_thawing_size` 的关系、核对 oop 位图与帧的 OopMap 是否一致。`VerifyContinuations` 打开时，`Continuation::debug_verify_continuation` 会把整条 chunk 链都 `verify` 一遍，并要求 `chunk->is_empty() == (max_thawing_size == 0)` 这类不变量成立。

一个可以用日志直接观察的例子（`-Xlog:continuations=trace`）：每次 chunk 的分配、冻结、解冻都会打出 `FREEZE CHUNK #...`、`chunk available: yes/no size: ... argsize: ...`、`thaw_fast partial: ...` 这类行；`thaw_fast` 里还会按 `Trace` 级别 `chunk->print_on(true, &ls)`。

## Cost Model

| 因素 | 量级来源 | 含义 |
| :-- | :-- | :-- |
| 栈区大小 | `size` 词 × wordSize | 一个 100 帧的编译栈大约几 KB；`max_thawing_size` 与之相当 |
| 位图 | `size << (6 - LogBitsPerHeapOop)` 位 | 压缩指针 4/128 ≈ 3.1%，否则 1.6% |
| 头部字段 | 9 个字段 + 对象头 | 固定开销，与栈深无关 |
| 年轻代 chunk | `gc_data` 不为位图、不做屏障 | 每次 freeze 只 memcpy（快路径） |
| 老年代 chunk | 需要 `transform()` + 每次 store 走 `do_barriers` | 一旦 GC 看见过就退不回去；GC 扫描从「逐帧解码」变成「按位图扫」 |
| 单 chunk 上限 | `CollectedHeap::stack_chunk_max_size()` | 超过就 `StackOverflowError("Humongous stack chunk")` |

三条可执行的推论：

- **chunk 的回收看 GC**：`tail = null`（body 结束）后整条链变成普通垃圾对象；空 chunk 会被保留用于复用，`seen_by_gc()` 为真的空 chunk 则被摘链丢弃——这就是为什么「反复 yield 但不增长」的虚拟线程不会无限长胖，而「被 GC 扫过的老 chunk」则会在下次 freeze 时换成新对象。
- **`FLAG_HAS_INTERPRETED_FRAMES` 一旦置位就锁死**：哪怕 chunk 里其实只有一个解释器帧，快路径也会永久拒绝它；想要快，就让 yield 点落在全编译的栈上。
- **位图只在 GC 模式后存在**：`has_bitmap()` 与 `gc_mode()` 是绑定的一对，读 chunk 的代码若看到 `has_bitmap` 为真，就可以假设 `gc_data()` 那块内存是合法的位图（且 `bitmap().size() == 2 * size` 或 `size`，取决于是否压缩指针）。

## LTS Differences

| LTS | StackChunk 状态 |
| :-- | :-- |
| 8 / 11 / 17 | 不存在；虚拟线程的栈就是 OS 线程栈 |
| 21 | JEP 444 转正后随 `java.base` 交付：`jdk.internal.vm.StackChunk` 字段为 `parent`/`size`/`sp`/`bottom`，VM 注入 `cont`/`flags`/`pc`/`maxThawingSize`；标志位 0–4（`HAS_INTERPRETED_FRAMES`、`CLAIM_RELATIVIZE`、`NOTIFY_RELATIVIZE`、`GC_MODE`、`HAS_BITMAP`） |
| 25 | 24 的 JEP 491 附带两处结构性变化：新增 `lockStackSize` 字段与 `FLAG_HAS_LOCKSTACK`（轻量锁的 LockStack 随 chunk 往返）、新增 `FLAG_PREEMPTED`（被抢占的 chunk 需要 `handle_preempted_continuation` 恢复 monitor 操作）；`Object.wait` / `monitorenter` 的抢占解冻也落在 chunk 上 |

## Links

- [Continuation](/docs/CS/Java/JDK/JVM/Continuation.md) — 冻结/解冻的调用链、ContinuationEntry 与抢占
- [Loom](/docs/CS/Java/JDK/Loom.md) — 项目层总览
- [VirtualThread](/docs/CS/Java/JDK/Concurrency/VirtualThread.md) — 调度器与 API 层
- [frame](/docs/CS/Java/JDK/JVM/frame.md) — 栈帧抽象与堆帧
- [Stack](/docs/CS/Java/JDK/JVM/Stack.md) — 线程栈内存布局
- [GC](/docs/CS/Java/JDK/JVM/GC/GC.md) — 屏障、并发标记与对象晋升

## References

1. [JEP 444: Virtual Threads](https://openjdk.org/jeps/444)
2. [JEP 491: Synchronize Virtual Threads without Pinning](https://openjdk.org/jeps/491)
3. [OpenJDK: Continuations — design and implementation notes](https://wiki.openjdk.org/display/loom/Continuations)
4. [JVM internals: HotSpot Glossary of Terms](https://openjdk.org/groups/hotspot/docs/HotSpotGlossary.html)
5. [Project Loom](https://openjdk.org/projects/loom/)