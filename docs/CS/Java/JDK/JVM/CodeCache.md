## Introduction

[JVM 枢纽页](/docs/CS/Java/JDK/JVM/JVM.md) 把 CodeCache 放在「进程共享的 native 内存」一栏；[Runtime Data Area](/docs/CS/Java/JDK/JVM/Runtime_Data_Area.md) 也只在边界表里点了它的位置。本篇往下钻一层，回答 HotSpot 把一段**可执行的 native 内存**交给谁分配、里面每个字节属于什么、编译代码失效后怎样回收、以及 CodeCache 满时 JVM 到底会退化成什么状态。

先把四个容易混淆的概念分开：

- **CodeCache 是内存区域的名字**，由 `CodeCache` 类统一管理多条 `CodeHeap`，位于 native memory，不属于 JVMS 定义的堆/栈/方法区；
- **`CodeBlob` 是 CodeCache 里的分配单元**，所有编译方法、解释器、Adapter、RuntimeStub 都以它的子类形式存在；
- **`nmethod` 是 Java 方法编译产物的 `CodeBlob` 子类**，C1/C2 生成的机器码主要装在这里；
- **CodeCache 的「满」不是 Java 堆 OOM**：堆可能很空，但编译线程拿不到新的代码空间，JVM 会停掉 JIT 编译并退回解释器执行，表现为吞吐下降而不是 `OutOfMemoryError: Java heap space`。

编译入口与分层策略见 [JIT](/docs/CS/Java/JDK/JVM/JIT.md)，编译产物安装见 [ExecutionEngine](/docs/CS/Java/JDK/JVM/ExecutionEngine.md)，失效后把编译帧还原成解释帧的过程见 [Deoptimization](/docs/CS/Java/JDK/JVM/Deoptimization.md)，启动期代码缓存与归档见 [Startup Acceleration](/docs/CS/Java/JDK/JVM/Startup_Acceleration.md)。

## Version Baseline

> [!NOTE]
>
> 本篇以 **JDK 25 LTS**（源码基线 `jdk-25.0.5-ga`）的 HotSpot 为准。JDK 8 还是单一 Code Cache；JDK 9 的 **JEP 197** 引入三段式 Code Cache，后续版本继续把更多元数据从 CodeCache 内挪到外部 `mtCode` 分配。旧博客里常见的「CodeCache 像 ArrayList 一样复制扩容」「NMethodSweeper 后台线程按 2% 阈值清扫」等说法，不能直接套到 JDK 25 上。

读 JDK 25 源码时，至少有三处口径变化值得先标出来：

1. **分段默认是条件启用的**：`SegmentedCodeCache` 的静态默认值是 `false`，但 tiered 编译且 `ReservedCodeCacheSize` 未被显式设置时，`CompilerConfig::set_compilation_policy_flags()` 会把 48M 放大为 240M，并在 `ReservedCodeCacheSize >= 240M` 且至少 8 页时用 ergo 把 `SegmentedCodeCache` 置为 `true`。因此「典型 x86-64 Server 默认有分段」来自一组默认值的联动，不是 flag 自身写死了 `true`。
2. **`CodeBlob` 的 relocation 不再连续放在 CodeCache 里**：JDK 25 的 `CodeBlob` 构造函数在 `_mutable_data_size > 0` 时单独调用 `os::malloc(_mutable_data_size, mtCode)`，`relocation_begin()` 指向 `_mutable_data`；`nmethod` 的只读 scopes/dependencies 等 `_immutable_data` 也单独 malloc。CodeCache 里剩下的是 header、content（指令与紧随其后的常量/桩）和 oop 引用构成的 data 区。
3. **回收模型是 GC 驱动的**：JDK 25 的 `src/hotspot/share/code/` 与 `compiler/` 下已经没有 `NMethodSweeper` / `CodeCacheSweeperThread` 这类独立清扫线程源码；`NmethodSweepActivity`（默认 4）现在参与的是 `CodeCache::update_cold_gc_count()` 里对冷方法超时时间的换算。失效判定、冷方法老化和卸载都挂在 GC 的标记周期与卸载阶段。

## CodeCache Address Space and Code Heaps

![CodeCache 地址空间与分段 CodeHeap](./img/codecache-heaps-sketch.svg)

<p style="text-align: center;">图 1. CodeCache 地址空间与分段 CodeHeap：读法是左半部分低地址到高地址依次为 profiled、non-nmethods、non-profiled 三个堆，右半部分说明预留虚存、按页提交与按段分配是三层不同状态；底部列出 x86-64 典型默认值与显式设置时的约束</p>

### Reserve, Commit and Allocation

CodeCache 在初始化阶段一次性向 OS **预留一整段连续的虚拟地址区间**，之后每个 `CodeHeap` 只是从这段区间里切出的一段 `VirtualSpace`。这带来三个直接结论：

- **reserved（预留）不等于 committed（提交）**：`ReservedCodeCacheSize` 是上限，启动时只按 `InitialCodeCacheSize` 提交一部分；RSS 是否增长取决于实际 commit 的页，不是看 `-XX:ReservedCodeCacheSize=512M` 就认为立刻多了 512M。
- **扩容是追加 commit，不是拷贝搬迁**：某次分配拿不到空间时，`CodeCache::allocate()` 调用 `heap->expand_by(CodeCacheExpansionSize)`，把更多页提交进来再试；已经安装的 `nmethod` 地址不变，不需要改写返回地址或内嵌指针。
- **分段 heap 大小运行期固定**：JEP 197 的收益是缩小 footprint、降低碎片、改善 iTLB 与指令缓存局部性；代价是三个堆不能互相挪用。某个堆先满时，不会自动从另一个空堆切空间过来，只会走受限的回退链。

`CodeHeap` 本身不是普通的 malloc 列表，而是一个按固定 `segment` 划分的分配器：一块 `VirtualSpace _memory` 存代码块，另一块 `VirtualSpace _segmap` 记录每个 segment 属于哪个块；空闲块挂在 `FreeBlock* _freelist` 上。分配时先 `search_freelist()` 找能放下的空闲块，找不到再从 `_next_segment` 尾部按段切一块；释放时 `deallocate()` 把块插回 freelist 并尝试与相邻块合并（`merge_right()` / `add_to_freelist()`）。这也解释了为什么 GC 释放一批 `nmethod` 后，有时 free 总量够了但连续大块不够——空闲块需要合并，或者受分段边界限制。

### Default Sizes and Segmentation Conditions

默认值不是 JDK 级的统一常量，而是 `product_pd`（平台相关）与 ergo 联动出来的。以 **x86-64、存在 C2 的典型 Server 构建**为例：

| 参数 / 行为 | 典型值或条件 | 说明 |
| :-- | :-- | :-- |
| `InitialCodeCacheSize` | 2496K | 来自 `cpu/x86/c2_globals_x86.hpp`；不同 CPU/C1-only 构建不同 |
| `CodeCacheExpansionSize` | 64K | 每次 commit 扩张的对齐后增量，最终按 `os::vm_page_size()` 对齐 |
| `ReservedCodeCacheSize`（C2 默认） | 48M | `cpu/x86/c2_globals_x86.hpp` 的平台默认 |
| `ReservedCodeCacheSize`（tiered ergo） | 240M | `ReservedCodeCacheSize` 未被显式设置时乘 5，上限 `CODE_CACHE_SIZE_LIMIT`（2G） |
| `SegmentedCodeCache` 静态默认 | `false` | tiered + `Reserved >= 240M` + 至少 8 页时，自动 ergo 为 `true` |
| `NonNMethodCodeHeapSize` | 默认 5M + 编译器 CodeBuffer 预留 | 编译器线程数 × 各自初始 CodeBuffer 大小会加在这段 |
| `ProfiledCodeHeapSize` / `NonProfiledCodeHeapSize` | 默认 0 → 自动计算 | 未显式设置时，把 `Reserved - NonNMethod` 对半切 |
| 显式分段参数 | 必须满足 `三段之和 == ReservedCodeCacheSize` | JDK 25 将对不齐的显式设置报 `Invalid code heap sizes` 并退出，不要凭旧版本经验假设会自动吸收差值 |

`CodeCache::initialize_heaps()` 最后按下面的顺序切分那次预留：**低地址先放 profiled，再放 non-nmethods，最后放 non-profiled**：

```cpp
  ReservedSpace rs = reserve_heap_memory(cache_size, ps);

  // Register CodeHeaps with LSan as we sometimes embed pointers to malloc memory.
  LSAN_REGISTER_ROOT_REGION(rs.base(), rs.size());

  size_t offset = 0;
  if (profiled.enabled) {
    ReservedSpace profiled_space = rs.partition(offset, profiled.size);
    offset += profiled.size;
    // Tier 2 and tier 3 (profiled) methods
    add_heap(profiled_space, "CodeHeap 'profiled nmethods'", CodeBlobType::MethodProfiled);
  }

  ReservedSpace non_method_space = rs.partition(offset, non_nmethod.size);
  offset += non_nmethod.size;
  // Non-nmethods (stubs, adapters, ...)
  add_heap(non_method_space, "CodeHeap 'non-nmethods'", CodeBlobType::NonNMethod);

  if (non_profiled.enabled) {
    ReservedSpace non_profiled_space  = rs.partition(offset, non_profiled.size);
    offset += non_profiled.size;
    // Tier 1 and tier 4 (non-profiled) methods and native methods
    add_heap(non_profiled_space, "CodeHeap 'non-profiled nmethods'", CodeBlobType::MethodNonProfiled);
  }
```

`non-nmethods` 放在中间不是随手排的。源码里 `CodeCache::max_distance_to_non_nmethod()` 的注释明确说，这种排布让非方法代码到两端方法堆的最大距离最小：stub、adapter 调回编译方法时的相对地址跨度更可控。非分段模式下则只创建一个 `CodeHeap 'CodeCache'`，类型为 `CodeBlobType::All`，并把三个细分尺寸 flag ergo 成「一个页大小 / 0 / 0」。

### CodeBlobType and Routing

`CodeBlobType` 在 JDK 25 中是 `enum class`，取值为 `MethodNonProfiled`、`MethodProfiled`、`NonNMethod`、`All` 四种。不同编译层级与运行时代码落到哪个堆，是排查「为什么明明总量还有空，某个堆却满了」的关键：

| 类型 / 堆 | 放入什么 | 生命周期特征 |
| :-- | :-- | :-- |
| `MethodProfiled`（`profiled nmethods`） | Tier 2 / Tier 3 的 C1 编译结果，带 profiling 计数与采集代码 | 较短到中等；方法被 C2 升级替换后，旧版本变 `not_entrant` |
| `MethodNonProfiled`（`non-profiled nmethods`） | Tier 1 简单 C1、Tier 4 C2、native method 的 wrapper | 较长；容量消耗主力，最容易被冷方法堆积占满 |
| `NonNMethod`（`non-nmethods`） | `BufferBlob`（模板解释器等）、`AdapterBlob`（i2c / c2i）、`VtableBlob`、`MethodHandlesAdapterBlob`、`UpcallStub`、`RuntimeStub`、`SingletonBlob`（`DeoptimizationBlob` / `SafepointBlob` / `ExceptionBlob` / `UncommonTrapBlob`） | 多为启动期生成或全局唯一；用完通常不卸载 |
| `MethodNonProfiled`（回退） | 分段模式下 `NonNMethod` → `MethodNonProfiled` → `MethodProfiled` →（若未试过）`MethodNonProfiled` | 只是分配失败时的降级存储，不改变逻辑类型 |

分段模式下，某次分配先在目标堆里找；目标堆扩不出来时，才按上面的回退链把 blob 塞进别的堆。这能缓解「某个堆暂时满」，但如果 `NonNMethod` 已经用掉大量空间、或者整个 `ReservedCodeCacheSize` 接近耗尽，回退也无济于事。因此线上看到 `CodeHeap 'non-nmethods' is full` 这样的告警时，要针对那个堆的 flag 调整，不能只把总 Reserved 调大而让三个段继续按旧比例分。

## CodeBlob Layout in JDK 25

![JDK 25 CodeBlob 布局与外部辅助数据](./img/codecache-blob-layout-sketch.svg)

<p style="text-align: center;">图 2. JDK 25 CodeBlob 布局：读法是上排为 CodeCache 内连续分配的 header、content、data，下排左侧为独立的 mutable_data（relocation 与 Metadata 数组），右侧为 nmethod 专属 immutable_data（依赖、PcDesc、scope 数据）；容量统计必须区分 CodeCache 内 blob 与外部 malloc 的 mtCode</p>

`CodeBlob` 是 CodeCache 所有条目的基类，JDK 25 用 `CodeBlobKind` 区分 `Nmethod`、`Buffer`、`Adapter`、`Vtable`、`MHAdapter`、`RuntimeStub`、`Deoptimization`、`Safepoint`、`Exception`、`UncommonTrap`、`Upcall` 等子类。子类在 header 里追加自己的字段，例如 `nmethod` 存编译层级、方法指针、依赖状态与状态机，`DeoptimizationBlob` 存 unpack 入口偏移。所有子类共享同一套分配算法：

```cpp
unsigned int CodeBlob::allocation_size(CodeBuffer* cb, int header_size) {
  // align the size to CodeEntryAlignment
  unsigned int size = align_code_offset(header_size);
  size += align_up(cb->total_content_size(), oopSize);
  size += align_up(cb->total_oop_size(), oopSize);
  return size;
}

CodeBlob::CodeBlob(const char* name, CodeBlobKind kind, CodeBuffer* cb, int size, uint16_t header_size,
                   int16_t frame_complete_offset, int frame_size, OopMapSet* oop_maps, bool caller_must_gc_arguments,
                   int mutable_data_size) :
  _oop_maps(nullptr), // will be set by set_oop_maps() call
  _name(name),
  _mutable_data(header_begin() + size), // default value is blob_end()
  _size(size),
  _relocation_size(align_up(cb->total_relocation_size(), oopSize)),
  _content_offset(CodeBlob::align_code_offset(header_size)),
  _code_offset(_content_offset + cb->total_offset_of(cb->insts())),
  _data_offset(_content_offset + align_up(cb->total_content_size(), oopSize)),
  _frame_size(frame_size),
  _mutable_data_size(mutable_data_size),
  S390_ONLY(_ctable_offset(0) COMMA)
  _header_size(header_size),
  _frame_complete_offset(frame_complete_offset),
  _kind(kind),
  _caller_must_gc_arguments(caller_must_gc_arguments)
{
  assert(is_aligned(_size,            oopSize), "unaligned size");
  assert(is_aligned(header_size, oopSize), "unaligned size");
  assert(is_aligned(_relocation_size, oopSize), "unaligned size");
  assert(_data_offset <= _size, "codeBlob is too small: %d > %d", _data_offset, _size);
  assert(is_nmethod() || (cb->total_oop_size() + cb->total_metadata_size() == 0), "must be nmethod");
  assert(code_end() == content_end(), "must be the same - see code_end()");
  // probably wrong for tiered
  assert(_frame_size >= -1, "must use frame size or -1 for runtime stubs");
  if (_mutable_data_size > 0) {
    _mutable_data = (address)os::malloc(_mutable_data_size, mtCode);
    if (_mutable_data == nullptr) {
      vm_exit_out_of_memory(_mutable_data_size, OOM_MALLOC_ERROR, "codebuffer: no space for mutable data");
    }
  } else {
    // We need unique and valid not null address
    assert(_mutable_data == blob_end(), "sanity");
  }

  set_oop_maps(oop_maps);
}
```

把偏移公式翻译成地址区间，就能得到 JDK 25 的真实布局：

- **header**：`[header_begin(), header_begin() + _header_size)`，`header_begin()` 就是 `this`；`_content_offset` 会把 header 对齐到 `CodeEntryAlignment`，中间可能有少量对齐空洞。
- **content space**：`[content_begin(), content_end())`，`content_end() == header_begin() + _data_offset`。指令不一定从 `content_begin()` 开始，`_code_offset = _content_offset + cb->total_offset_of(cb->insts())`，所以 `code_begin()` 可能晚于 `content_begin()`；`code_end() == content_end()` 对所有 blob 恒成立。
- **data space**：`[data_begin(), blob_end())`，从 `_data_offset` 到 `_size`，在 `nmethod` 里存内嵌的 oop 引用数组（`oops_begin() == data_begin()`、`oops_end() == data_end()`），GC 用 OopMap 找到栈上对应槽位后据此更新引用。
- **mutable_data（CodeCache 外）**：`relocation_begin()` 直接指向 `_mutable_data`，里面先是 `relocInfo` 重定位表，再是 `Metadata*` 数组（nmethod 还可能追加 JVMCI data）。GC 与反优化依赖这张表把机器码里的调用点、内嵌 oop、常量池/元数据引用反向解释出来。
- **immutable_data（nmethod 专属，CodeCache 外）**：nmethod 构造时一次性 `os::malloc(immutable_data_size, mtCode)`，按偏移排布 dependencies、nul_chk_table、handler_table、`PcDesc` 数组（scopes_pcs）、scopes_data、speculations 等只读数据；它把「某个 PC」映射成「栈回溯 / 反优化需要的局部变量与监视器状态」。
- **`_oop_maps`**：`OopMapSet` 通过 `ImmutableOopMapSet::build_from()` 另外分配，`CodeBlob::purge()` 负责 delete；它也不计入 CodeCache 的 blob size。

这意味着两本容量账要分开看：`jcmd <pid> Compiler.codecache` 打印的 `size/used/free` 统计的是 CodeCache 内 `CodeBlob` 的 `_size`；`mutable_data`、`immutable_data`、`OopMapSet` 以及 `ExceptionCache` / `CompiledICData` 等走 `os::malloc(..., mtCode)` 或独立对象分配，计入 NMT 的 `Code` 类（以实际 NMT 分项为准）。线上遇到「CodeCache 报告只用了 60%，但 native 内存持续上涨」的情况，要先确认是编译辅助数据、还是别的 `mtCode` 消费者，而不是直接认定 CodeCache 泄漏。

另外，`CodeBlob::purge()` 的释放动作与布局一一对应：`_mutable_data != blob_end()` 时 `os::free(_mutable_data)` 并把 `_relocation_size` 清 0，然后 delete `_oop_maps`；`nmethod::purge()` 还会释放 `_immutable_data`、`ExceptionCache`、PcDesc 容器与 `CompiledICData`。如果只把 CodeCache 里那段空间还回去而漏掉这些外部分配，就会留下 native 泄漏。

## Allocation and Full CodeCache

![CodeCache 分配链路、GC 触发与满载处理](./img/codecache-allocation-gc-sketch.svg)

<p style="text-align: center;">图 3. CodeCache 分配、GC 触发与满载处理：读法是按①②③④⑤看单次分配失败如何从当前堆扩页、到分段回退、最后停编译；下方左右分别给出 gc_on_allocation 的两条阈值与 UseCodeCacheFlushing 开关下的两种后果</p>

### The Allocation Path

所有 `CodeBlob` 子类最终都通过 `CodeCache::allocate()` 拿空间。简化后的核心循环如下（`handle_alloc_failure` 为 true 时，全部尝试失败会通知编译 broker）：

```cpp
CodeBlob* CodeCache::allocate(uint size, CodeBlobType code_blob_type, bool handle_alloc_failure, CodeBlobType orig_code_blob_type) {
  assert_locked_or_safepoint(CodeCache_lock);
  assert(size > 0, "Code cache allocation request must be > 0");
  if (size == 0) {
    return nullptr;
  }
  CodeBlob* cb = nullptr;

  // Get CodeHeap for the given CodeBlobType
  CodeHeap* heap = get_code_heap(code_blob_type);
  assert(heap != nullptr, "heap is null");

  while (true) {
    cb = (CodeBlob*)heap->allocate(size);
    if (cb != nullptr) break;
    if (!heap->expand_by(CodeCacheExpansionSize)) {
      // Save original type for error reporting
      if (orig_code_blob_type == CodeBlobType::All) {
        orig_code_blob_type = code_blob_type;
      }
      // Expansion failed
      if (SegmentedCodeCache) {
        // Fallback solution: Try to store code in another code heap.
        // NonNMethod -> MethodNonProfiled -> MethodProfiled (-> MethodNonProfiled)
        CodeBlobType type = code_blob_type;
        switch (type) {
        case CodeBlobType::NonNMethod:
          type = CodeBlobType::MethodNonProfiled;
          break;
        case CodeBlobType::MethodNonProfiled:
          type = CodeBlobType::MethodProfiled;
          break;
        case CodeBlobType::MethodProfiled:
          // Avoid loop if we already tried that code heap
          if (type == orig_code_blob_type) {
            type = CodeBlobType::MethodNonProfiled;
          }
          break;
        default:
          break;
        }
        if (type != code_blob_type && type != orig_code_blob_type && heap_available(type)) {
          if (PrintCodeCacheExtension) {
            tty->print_cr("Extension of %s failed. Trying to allocate in %s.",
                          heap->name(), get_code_heap(type)->name());
          }
          return allocate(size, type, handle_alloc_failure, orig_code_blob_type);
        }
      }
      if (handle_alloc_failure) {
        MutexUnlocker mu(CodeCache_lock, Mutex::_no_safepoint_check_flag);
        CompileBroker::handle_full_code_cache(orig_code_blob_type);
      }
      return nullptr;
    } else {
      OrderAccess::release(); // ensure heap expansion is visible to an asynchronous observer (e.g. CodeHeapPool::get_memory_usage())
    }
    if (PrintCodeCacheExtension) {
      ResourceMark rm;
      if (_nmethod_heaps->length() >= 1) {
        tty->print("%s", heap->name());
      } else {
        tty->print("CodeCache");
      }
      tty->print_cr(" extended to [" INTPTR_FORMAT ", " INTPTR_FORMAT "] (%zd bytes)",
                    (intptr_t)heap->low_boundary(), (intptr_t)heap->high(),
                    (address)heap->high() - (address)heap->low_boundary());
    }
  }
  print_trace("allocation", cb, size);
  return cb;
}
```

注意两点：

- **`heap->allocate(size)` 是两段式**：先找 freelist，找不到才从 `_next_segment` 尾部切；它不是每次都向 OS 要内存。`expand_by()` 只负责把更多页 commit 进来，这两个动作合起来才是「在 CodeCache 里分到一块」。
- **回退链会递归重入 `allocate()`**：`orig_code_blob_type` 用来防止在两个堆之间来回弹；`handle_alloc_failure=false` 的调用（例如 `VtableBlob` 为了避免持锁冲突）失败时只返回 null，由调用方稍后处理。

### GC Pressure Before Full

`gc_on_allocation()` 在不少 `CodeBlob` 创建入口分配前调用，把「距离上次卸载新增了多少已用空间」和「剩余比例」转成一次 GC 请求，而不是等到 `expand_by()` 失败：

```cpp
void CodeCache::gc_on_allocation() {
  if (!is_init_completed()) {
    // Let's not heuristically trigger GCs before the JVM is ready for GCs, no matter what
    return;
  }

  size_t free = unallocated_capacity();
  size_t max = max_capacity();
  size_t used = max - free;
  double free_ratio = double(free) / double(max);
  if (free_ratio <= StartAggressiveSweepingAt / 100.0)  {
    // In case the GC is concurrent, we make sure only one thread requests the GC.
    if (Atomic::cmpxchg(&_unloading_threshold_gc_requested, false, true) == false) {
      log_info(codecache)("Triggering aggressive GC due to having only %.3f%% free memory", free_ratio * 100.0);
      Universe::heap()->collect(GCCause::_codecache_GC_aggressive);
    }
    return;
  }

  size_t last_used = _last_unloading_used;
  if (last_used >= used) {
    // No increase since last GC; no need to sweep yet
    return;
  }
  size_t allocated_since_last = used - last_used;
  double allocated_since_last_ratio = double(allocated_since_last) / double(max);
  double threshold = SweeperThreshold / 100.0;
  double used_ratio = double(used) / double(max);
  double last_used_ratio = double(last_used) / double(max);
  if (used_ratio > threshold) {
    // After threshold is reached, scale it by free_ratio so that more aggressive
    // GC is triggered as we approach code cache exhaustion
    threshold *= free_ratio;
  }
  // If code cache has been allocated without any GC at all, let's make sure
  // it is eventually invoked to avoid trouble.
  if (allocated_since_last_ratio > threshold) {
    // In case the GC is concurrent, we make sure only one thread requests the GC.
    if (Atomic::cmpxchg(&_unloading_threshold_gc_requested, false, true) == false) {
      log_info(codecache)("Triggering threshold (%.3f%%) GC due to allocating %.3f%% since last unloading (%.3f%% used -> %.3f%% used)",
                          threshold * 100.0, allocated_since_last_ratio * 100.0, last_used_ratio * 100.0, used_ratio * 100.0);
      Universe::heap()->collect(GCCause::_codecache_GC_threshold);
    }
  }
}
```

这段代码有三个值得注意的细节：

- **启动完成前不触发**：`!is_init_completed()` 直接返回，避免 JVM 初始化阶段因为大量 stub/解释器代码生成而递归进入尚未就绪的 GC。
- **两个阈值不是「告警百分比」**：`StartAggressiveSweepingAt` 默认 10，表示空闲比例低于 10% 时请求 `_codecache_GC_aggressive`；`SweeperThreshold` 默认 15%，表示自上次卸载后的新增分配超过阈值（当 `used_ratio` 已超过阈值时，阈值再乘 `free_ratio` 收紧）请求 `_codecache_GC_threshold`。旧资料里的「监控 > 2% 告警」在 JDK 25 没有对应的直接实现，不能当作默认阈值使用。
- **CAS 只是并发去重**：`_unloading_threshold_gc_requested` 保证同时有多个编译线程请求时只发一次 GC；GC 完成后 `update_cold_gc_count()` 把它清回 `false`，并用最近 10 次 GC 的间隔和分配速率更新下一轮的 `_cold_gc_count`。

还有一个源码口径差异：`StartAggressiveSweepingAt` 的 flag 帮助文本写「Segmented code cache: X[%] of the non-profiled heap」，但 `gc_on_allocation()` 里实际用的是 `unallocated_capacity()` / `max_capacity()` 对全部可分配堆求和。读实现或计算阈值时，以代码行为为准。

### When the Code Cache Is Full

所有 heap 分配与扩张都失败后，进入 `CompileBroker::handle_full_code_cache()`：

```cpp
void CompileBroker::handle_full_code_cache(CodeBlobType code_blob_type) {
  UseInterpreter = true;
  if (UseCompiler || AlwaysCompileLoopMethods ) {
    if (xtty != nullptr) {
      stringStream s;
      // Dump code cache state into a buffer before locking the tty,
      // because log_state() will use locks causing lock conflicts.
      CodeCache::log_state(&s);
      // Lock to prevent tearing
      ttyLocker ttyl;
      xtty->begin_elem("code_cache_full");
      xtty->print("%s", s.freeze());
      xtty->stamp();
      xtty->end_elem();
    }

#ifndef PRODUCT
    if (ExitOnFullCodeCache) {
      codecache_print(/* detailed= */ true);
      before_exit(JavaThread::current());
      exit_globals(); // will delete tty
      vm_direct_exit(1);
    }
#endif
    if (UseCodeCacheFlushing) {
      // Since code cache is full, immediately stop new compiles
      if (CompileBroker::set_should_compile_new_jobs(CompileBroker::stop_compilation)) {
        log_info(codecache)("Code cache is full - disabling compilation");
      }
    } else {
      disable_compilation_forever();
    }

    CodeCache::report_codemem_full(code_blob_type, should_print_compiler_warning());
  }
}
```

随后 `CodeCache::report_codemem_full()` 会打印摘要与建议，文案明确区分两种情况：

- 分段模式：`CodeHeap '...' is full. Compiler has been disabled.`，并提示用对应堆的 flag 调大（例如 `-XX:NonNMethodCodeHeapSize=`、`-XX:ProfiledCodeHeapSize=`、`-XX:NonProfiledCodeHeapSize=`）；
- 非分段模式：`CodeCache is full. Compiler has been disabled.`，提示 `-XX:ReservedCodeCacheSize=`。

`UseCodeCacheFlushing` 默认是 `true`。开启时，满缓存不会让 JVM 永久失去 JIT：它先把 `UseInterpreter` 置 true、把 `CompileBroker::should_compile_new_jobs` 设成停止，让新方法先走解释器；等后续 GC 卸载掉冷/失效 nmethod 后，`ClassUnloadingContext::purge_nmethods()` 统计 `freed_memory` 并调用 `CodeCache::maybe_restart_compiler(freed_memory)`，只要释放了内存就重新打开编译开关、记录 `Restarting compiler` 并发出 `EventJITRestart`。关闭时则调用 `disable_compilation_forever()`，只能靠调大容量或重启恢复，生产环境不建议随手关掉。

## nmethod Lifecycle and GC-driven Reclamation

![nmethod 生命周期与 GC 驱动回收](./img/codecache-lifecycle-sketch.svg)

<p style="text-align: center;">图 4. nmethod 生命周期与 GC 驱动回收：读法是上方从左到右看 not_installed、in_use、not_entrant、unloading、purged/freed 五个阶段；中间两栏分别给出 cold 判定公式与 GC 卸载阶段的释放动作；底部汇总定位 CodeCache 问题的命令入口</p>

### States and Invalidation

JDK 25 的 `nmethod` 状态只有三个值：`not_installed = -1`（构造中，尚未发布）、`in_use = 0`（入口可用）、`not_entrant = 1`（不再从入口进入，但栈上可能还有活跃帧）。安装时由 `CodeCache::commit()` 更新 nmethod 计数与带依赖方法的计数；失效时走 `nmethod::make_not_entrant()`，关键动作是改入口而不是立即释放：

```cpp
    if (is_osr_method()) {
      // This logic is equivalent to the logic below for patching the
      // verified entry point of regular methods.
      // this effectively makes the osr nmethod not entrant
      invalidate_osr_method();
    } else {
      // The caller can be calling the method statically or through an inline cache call.
      NativeJump::patch_verified_entry(entry_point(), verified_entry_point(),
                                       SharedRuntime::get_handle_wrong_method_stub());
    }

    if (update_recompile_counts()) {
      // Mark the method as decompiled.
      inc_decompile_count();
    }

    BarrierSetNMethod* bs_nm = BarrierSet::barrier_set()->barrier_set_nmethod();
    if (bs_nm == nullptr || !bs_nm->supports_entry_barrier(this)) {
      // If nmethod entry barriers are not supported, we won't mark
      // nmethods as on-stack when they become on-stack. So we
      // degrade to a less accurate flushing strategy, for now.
      mark_as_maybe_on_stack();
    }

    // Change state
    bool success = try_transition(not_entrant);
    assert(success, "Transition can't fail");

    // Log the transition once
    log_state_change(invalidation_reason);

    // Remove nmethod from method.
    unlink_from_method();
```

入口被打到 `handle_wrong_method_stub` 后，新的调用会重新查找该方法当前可用的版本（解释器或新版 nmethod）；已经在该方法帧里的线程继续执行完旧版本，这与 [Deoptimization](/docs/CS/Java/JDK/JVM/Deoptimization.md) 讲的编译帧展开是两件事：前者是「别再进来」，后者是「把已经进来的帧还原成解释帧」。触发失效的原因包括依赖假设破产（类加载、接口实现变化、常量修改）、JIT 编译版本替换、JVMTI `redefineClasses` 以及主动反优化等。

### Cold Heuristic and Unloading Cycle

GC 卸载时，对每个 nmethod 调用 `nmethod::do_unloading(unloading_occurred)`：如果 `is_unloading()` 为真就 `unlink()`，否则清理缓存的 IC 数据并处理 entry barrier。`is_unloading()` 的判定有两个来源：**引用对象/类已不可达**，或者 `is_cold()` 启发式认为它已经没有保留价值。后者在源码里长这样：

```cpp
// Heuristic for nuking nmethods even though their oops are live.
// Main purpose is to reduce code cache pressure and get rid of
// nmethods that don't seem to be all that relevant any longer.
bool nmethod::is_cold() {
  if (!MethodFlushing || is_native_method() || is_not_installed()) {
    // No heuristic unloading at all
    return false;
  }

  if (!is_maybe_on_stack() && is_not_entrant()) {
    // Not entrant nmethods that are not on any stack can just
    // be removed
    return true;
  }

  BarrierSetNMethod* bs_nm = BarrierSet::barrier_set()->barrier_set_nmethod();
  if (bs_nm == nullptr || !bs_nm->supports_entry_barrier(this)) {
    // On platforms that don't support nmethod entry barriers, we can't
    // trust the temporal aspect of the gc epochs. So we can't detect
    // cold nmethods on such platforms.
    return false;
  }

  if (!UseCodeCacheFlushing) {
    // Bail out if we don't heuristically remove nmethods
    return false;
  }

  // Other code can be phased out more gradually after N GCs
  return CodeCache::previous_completed_gc_marking_cycle() > _gc_epoch + 2 * CodeCache::cold_gc_count();
}
```

读这段可以拆出三层机制：

1. **已 not_entrant 且不在栈上，直接回收**。entry barrier 会维护 nmethod 是否可能在栈上的状态；不支持 entry barrier 的平台会退化为 `mark_as_maybe_on_stack()`，更保守，减少误回收。
2. **仍可能在栈上但长期不用，按 GC 周期老化**。每个 nmethod 记录自己最近一次被 entry barrier 标记时的 `_gc_epoch`；`CodeCache::previous_completed_gc_marking_cycle()` 是上一轮完成的标记周期号（`_gc_epoch` 奇偶分别表示标记进行中/结束）。当前周期比 `_gc_epoch + 2 * cold_gc_count` 还大，说明它跨过了足够多的 GC 周期都没被碰到，判为冷。
3. **`cold_gc_count` 由压力动态算出**。`update_cold_gc_count()` 在标记周期结束时运行：如果空闲低于 `StartAggressiveSweepingAt` 红线，直接取 `2`；否则用最近 10 次 GC 的平均间隔与平均分配速率估算「按当前速度多久到红线」（`time_to_aggressive`），除以 `NmethodSweepActivity`（默认 4）得到 `cold_timeout`，再换算成 GC 次数，夹在 `[2, INT_MAX]` 之间。高分配速率下老化更快，空闲充足时则几乎不靠启发式驱逐。

这里也解释了为什么 JDK 25 不需要一个独立线程定时把所有 nmethod 扫一遍：入口 barrier + GC epoch 提供「最近有没有被执行」的低成本证据，GC 周期提供天然的清扫节拍，`gc_on_allocation()` 在压力上来时主动请求一次带 `_codecache_GC_threshold` / `_codecache_GC_aggressive` 原因的 GC。GC 不是 CodeCache 的负担，而是它回收链条的一部分。

### Unlink, Purge and Free

判定卸载后，真正的释放分两步，不能一边扫描一边把代码空间还给分配器：

1. **`unlink()` 摘链**：`flush_dependencies()` 清依赖、`unlink_from_method()` 从 `Method` 上摘掉编译器代码、`post_compiled_method_unload()` 通知外部（JVMTI/调试器等，此时 jmethodID 还可用），最后 `ClassUnloadingContext::register_unlinked_nmethod(this)` 挂到待清理列表。
2. **GC 卸载阶段统一 purge 与 free**：`purge_nmethods()` 对每个 nmethod 调 `nm->purge()`，释放 `ExceptionCache`、`_pc_desc_container`、`_compiled_ic_data`、`_immutable_data`，再 `CodeBlob::purge()` 释放 `_mutable_data` 与 `_oop_maps`；随后 `free_nmethods()` 先按地址升序排序，再逐个 `CodeCache::free()` 把 CodeCache 内那段 blob 还给 `CodeHeap`。按地址排序是为了让相邻块更可能合并成更大的空闲块，降低碎片。

`CodeCache::do_unloading()` 的公共循环本身很短，负责遍历所有 nmethod 并调用各自判定：

```cpp
void CodeCache::do_unloading(bool unloading_occurred) {
  assert_locked_or_safepoint(CodeCache_lock);
  NMethodIterator iter(NMethodIterator::all);
  while(iter.next()) {
    iter.method()->do_unloading(unloading_occurred);
  }
}
```

每个 nmethod 在同一个卸载阶段只做二选一——卸载摘链，或者清掉旧的 IC 缓存并解除入口 barrier：

```cpp
void nmethod::do_unloading(bool unloading_occurred) {
  // Make sure the oop's ready to receive visitors
  if (is_unloading()) {
    unlink();
  } else {
    unload_nmethod_caches(unloading_occurred);
    BarrierSetNMethod* bs_nm = BarrierSet::barrier_set()->barrier_set_nmethod();
    if (bs_nm != nullptr) {
      bs_nm->disarm(this);
    }
  }
}
```

不同收集器接入卸载阶段的调用点不完全一样：Serial / Parallel 在 Full GC 中直接调用 `CodeCache::do_unloading()`；G1 通过 `CodeCache::UnlinkingScope` 配合 `SystemDictionary::do_unloading()` 与 `ClassUnloadingContext` 推进；ZGC / Shenandoah 也有各自的 nmethod 表与卸载钩子。但终点一致：`nmethod::do_unloading()` → `unlink()` → `ClassUnloadingContext` 批量 purge/free，并最终可能触发 `maybe_restart_compiler()`。

## Observability and Tuning

### Diagnostic Entries

| 症状 / 目标 | 命令或参数 | 看什么 |
| :-- | :-- | :-- |
| 哪个 CodeHeap 快满了、编译是否被停 | `jcmd <pid> Compiler.codecache` | 每个堆的 `size / used / max_used / free`、`total_blobs` / `nmethods` / `adapters`、`full_count`、`Compilation: enabled/disabled`、停止与重启计数 |
| 看活着的编译方法明细 | `jcmd <pid> Compiler.codelist` | compile id、编译层级、nmethod 状态、方法名、代码地址范围 |
| 看碎片、冷方法年龄与方法占用 | `jcmd <pid> Compiler.CodeHeap_Analytics aggregate`（或 `UsedSpace` / `FreeSpace` / `MethodAge` / `MethodNames` 等） | 各 CodeHeap 的碎片率、块分布、冷方法年龄；参数会持 `CodeCache_lock` 做聚合，生产上避免高频调用 |
| 看堆初始化、阈值 GC 与 Flushing 过程 | `-Xlog:codecache=debug`（或 `info`） | 分段尺寸、`Triggering threshold ... GC`、`Triggering aggressive GC ...`、`Flushing nmethod ...`、`Restarting compiler` |
| 退出时汇总 | `-XX:+PrintCodeCache` | VM 退出打印各堆 size/used/max_used/free |
| 每次编译后打印 | `-XX:+PrintCodeCacheOnCompilation` | 每次安装新代码后的占用变化，适合定位「哪个阶段突然涨起来」 |
| 满时打印分析 | `-XX:+PrintCodeHeapAnalytics` | 堆首次变满时的详细分析（会打印大量信息，慎用于大堆） |
| 核对最终生效参数 | `-XX:+PrintFlagsFinal -version` | `ReservedCodeCacheSize`、三个分段 size、`SegmentedCodeCache`、`SweeperThreshold`、`StartAggressiveSweepingAt` 等 |

### Tuning Playbook

- **先确认是否分段，再看是哪一个堆满**：日志里出现 `CodeHeap 'non-nmethods' is full` 时，先调 `-XX:NonNMethodCodeHeapSize`（很多时候是解释器、Adapter、编译线程临时 CodeBuffer 把默认 5M 撑满）；出现 `non-profiled nmethods` 满，多半是长期运行的 C2 代码太多或冷方法没被回收，再评估 `-XX:NonProfiledCodeHeapSize` 或整体 `ReservedCodeCacheSize`。不要只盯着总 Reserved。
- **显式设置多个参数时保证加总一致**：JDK 25 把 `ReservedCodeCacheSize` 当作硬上限；如果显式设置了它，又显式设置三个分段尺寸，三者对齐后之和必须等于它，否则启动直接报 `Invalid code heap sizes`。只设其中一部分时，未设置的堆会按差值自动计算，但最终仍需满足对齐和最小值检查。
- **先看回收是否被关掉**：`UseCodeCacheFlushing` 必须是 `true`、`MethodFlushing` / `NmethodSweepActivity` 不能为 0，否则 `is_cold()` 不会按启发式淘汰，CodeCache 一旦被长生命周期方法与动态类撑满，只能靠调大或重启。
- **区分启动期 CPU 高与 CodeCache 故障**：发布重启后短时间 CPU 打满、编译线程忙，常见原因是 tiered 编译在启动期大量编译热点方法，不是 CodeCache 泄漏。若业务能接受较低峰值性能，可评估 `-XX:TieredStopAtLevel=1`（C1 only）或 CDS/AOT 等启动加速手段，见 [Startup Acceleration](/docs/CS/Java/JDK/JVM/Startup_Acceleration.md) 与 [JIT](/docs/CS/Java/JDK/JVM/JIT.md)，不要用关闭 `UseCodeCacheFlushing` 来「优化」启动。
- **容器内存预算要算 native 总账**：`ReservedCodeCacheSize` 是虚拟预留，不代表立即占满 RSS；实际占用包括已 commit 的 CodeCache 页、已分配的 CodeBlob、外部 `mtCode` 辅助数据与线程栈、Metaspace 等。给 JVM 设 `-Xmx` 时要给 CodeCache 与元空间留余量，否则进程可能被 cgroup OOMKiller 杀死而不是抛 Java 堆 OOM。
- **不要沿用「2% 告警」口径**：JDK 25 的 `StartAggressiveSweepingAt=10` 是触发激进 GC 的空闲百分比，`SweeperThreshold=15` 是触发阈值 GC 的已用比例基准，`NmethodSweepActivity=4` 是冷方法超时的除数。监控应直接看 `Compiler.codecache` 的 `used / size` 趋势、`full_count`、`Compilation` 状态和 `-Xlog:codecache` 的阈值日志。

## Key Takeaways

- CodeCache 是 HotSpot 管理的 **native 可执行内存**，不在 JVMS 五区里，也不属于 Java 堆；它满了是编译被停、解释器兜底，不是堆 OOM。
- CodeCache 的生命周期是 **reserve 连续虚存 → 按 `CodeCacheExpansionSize` commit → CodeHeap 按 segment 从 freelist 或尾部切块**，没有 ArrayList 式整块复制；释放时相邻空闲块在 freelist 中合并。
- 分段模式下低地址到高地址是 **profiled → non-nmethods → non-profiled**；三个堆运行期不重设大小，单个堆满时会走受限的跨堆回退，但最终仍受总 Reserved 约束。
- JDK 25 的 **CodeBlob 在 CodeCache 内只保留 header、content 与 oop 引用 data**；relocation/metadata 放在外部 `mutable_data`，nmethod 的只读 scopes/依赖放在外部 `immutable_data`，排查内存时要和 `jcmd Compiler.codecache` 分开记账。
- 分配前由 `gc_on_allocation()` 根据空闲比例与自上次卸载后的新增量请求阈值/激进 GC；全部分配失败后 `handle_full_code_cache()` 停新编译，释放后由 `maybe_restart_compiler()` 恢复。
- JDK 25 的 nmethod 回收是 **GC 驱动的**：`is_unloading()` 综合死引用与 `is_cold()` 启发式，`unlink()` 摘链后由 `ClassUnloadingContext` 统一 purge 与按地址排序的 free；排查时用 `Compiler.codecache`、`Compiler.codelist`、`Compiler.CodeHeap_Analytics` 与 `-Xlog:codecache` 组合定位，而不是套用旧版「后台 Sweeper 线程 + 2% 告警」的经验。

## Links

- [JVM](/docs/CS/Java/JDK/JVM/JVM.md)
- [JIT](/docs/CS/Java/JDK/JVM/JIT.md)
- [Execution Engine](/docs/CS/Java/JDK/JVM/ExecutionEngine.md)
- [Deoptimization](/docs/CS/Java/JDK/JVM/Deoptimization.md)
- [Startup Acceleration](/docs/CS/Java/JDK/JVM/Startup_Acceleration.md)
- [Runtime Data Area](/docs/CS/Java/JDK/JVM/Runtime_Data_Area.md)

## References

1. [OpenJDK 25 codeBlob.hpp](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/hotspot/share/code/codeBlob.hpp)
2. [OpenJDK 25 codeBlob.cpp](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/hotspot/share/code/codeBlob.cpp)
3. [OpenJDK 25 codeCache.hpp](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/hotspot/share/code/codeCache.hpp)
4. [OpenJDK 25 codeCache.cpp](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/hotspot/share/code/codeCache.cpp)
5. [OpenJDK 25 nmethod.cpp](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/hotspot/share/code/nmethod.cpp)
6. [JEP 197: Segmented Code Cache](https://openjdk.org/jeps/197)