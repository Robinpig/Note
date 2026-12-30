## Introduction

> [!NOTE]
> 版本基线：**JDK 25 LTS**（`jdk-25.0.5-ga`）。Serial GC 是最古老、也最容易读懂的 HotSpot 收集器：**单线程、全程 Stop-The-World、分代收集**。它由 **DefNewGeneration**（年轻代，复制算法）与 **TenuredGeneration**（老年代，标记—压缩算法）组成；JDK 25 默认 G1，`UseSerialGC` 默认为 `false`，需要显式 `-XX:+UseSerialGC` 才会启用。

Serial 的设计目标不是低延迟，也不是高吞吐，而是**用最简单的数据结构和最小的运行时开销，把一次回收做对**。它没有工作线程池、没有任务窃取、没有并发标记、没有写屏障的复杂路由；堆、根扫描、对象复制、标记压缩都在同一个 VM 线程里按固定顺序跑完。

在 JDK 25 中，这整套机制由 `SerialHeap`（`CollectedHeap` 的实现）统一持有：

- 年轻代 `DefNewGeneration`：`Eden + from + to` 三个 `ContiguousSpace`；
- 老年代 `TenuredGeneration`：一个 `ContiguousSpace` + `SerialBlockOffsetTable`；
- 一份覆盖整个堆的 `CardTableRS` 卡表；
- 两个 `GCMemoryManager`（young / old）与三个 `MemoryPool`（eden / survivor / old）。

## Mental Model

可以把 Serial GC 理解成一台“**在安全点里一个人把活对象搬完**”的机器，它回答五个连续的问题：

| 层次 | 要回答的问题 | 关键机制 | 对应图 |
| :-- | :-- | :-- | :-- |
| 堆布局 | 两代怎么共享一块连续地址，内存往哪长 | `SerialHeap::initialize` + `first_part/last_part` + 固定分界 | 图 1 |
| Young GC | 分配失败后按什么顺序检查、扫描、复制 | `collect_at_safepoint` + `is_young_gc_safe` + `DefNewGeneration::collect` | 图 2 |
| 复制与晋升 | 对象留在 Survivor 还是进老年代，失败怎么办 | `copy_to_survivor_space` + `AgeTable` + `handle_promotion_failure` | 图 3 |
| Full GC | 为什么要先算新地址再搬，怎么少搬一点 | `SerialFullGC` 四相位 + `Compacter` + `DeadSpacer` | 图 4 |
| 自适应与调优 | 代大小何时调整、哪些开关值得动 | `NewRatio/SurvivorRatio` + `Min/MaxHeapFreeRatio` + `ShrinkHeapInSteps` | 图 5 |

贯穿这五问的主线是：**Serial 把“并发”和“并行”全部省掉，只保留最直接的顺序执行**。因此它的正确性最容易验证，停顿也最可预测——一次 Young GC 就是一次单线程复制，一次 Full GC 就是一次单线程全堆压缩。

## Version Baseline

本页全部结论以 **JDK 25 LTS（`jdk-25.0.5-ga`）** 源码为准。读旧资料时最容易踩的坑：

- **`GenCollectedHeap` / `GenMarkSweep` 在 JDK 25 已经不存在**。老文章中 `GenCollectedHeap::heap()`、`GenMarkSweep::invoke_at_safepoint`、`TenuredGeneration::collect` 都是 JDK 8 时代的名字；JDK 25 对应的是 `SerialHeap`、`SerialFullGC::invoke_at_safepoint`，Full GC 由 `SerialHeap::do_full_collection` 直接驱动。
- `DefNewGeneration::collect` 的签名已简化为 `bool collect(bool clear_all_soft_refs)`，返回值表示**本次 Young GC 是否成功**；失败时由 `SerialHeap::collect_at_safepoint` 自动升级 Full GC，而不是在 `DefNewGeneration` 内部递归调用。
- `DefNewGeneration` 不再使用 `FastScanClosure` / `ScanWeakRefClosure` 这套模板闭包，JDK 25 换成了 `YoungGenScanClosure`、`OldGenScanClosure`、`RootScanClosure`、`CLDScanClosure`、`AdjustWeakRootClosure` 等具名闭包。
- 年轻代初始布局是 **Eden | from | to**（`compute_space_boundaries` 依次初始化），不是 Parallel 的 Eden | to | from；一次成功回收后 `swap_spaces()` 交换 `_from_space` / `_to_space` 指针。

详见 [JVM 版本基线](/docs/CS/Java/JDK/JVM/JVM.md?id=version-baseline)。

## Heap Layout

`SerialHeap::initialize` 先一次性预留一整块连续地址，再按 `MaxNewSize` 切成两段：**年轻代在低地址，老年代在高地址**，分界地址启动后固定不变；每一代内部的虚拟空间各自向高地址提交：

```cpp
jint SerialHeap::initialize() {
  ReservedHeapSpace heap_rs = allocate(HeapAlignment);

  initialize_reserved_region(heap_rs);

  ReservedSpace young_rs = heap_rs.first_part(MaxNewSize, GenAlignment);
  ReservedSpace old_rs   = heap_rs.last_part(MaxNewSize, GenAlignment);

  _rem_set = new CardTableRS(_reserved);
  _rem_set->initialize(young_rs.base(), old_rs.base());

  CardTableBarrierSet *bs = new CardTableBarrierSet(_rem_set);
  bs->initialize();
  BarrierSet::set_barrier_set(bs);

  _young_gen = new DefNewGeneration(young_rs, NewSize, MinNewSize, MaxNewSize);
  _old_gen = new TenuredGeneration(old_rs, OldSize, MinOldSize, MaxOldSize, rem_set());
  ...
}
```

![Serial 堆布局](./img/serial-heap-layout-sketch.svg)

<p style="text-align: center;">图 1. Serial GC 的堆布局：读上半部分看一块连续地址如何切成低地址年轻代（Eden | from | to）与高地址老年代，读下半部分看固定分界、CardTableRS 与 SerialBlockOffsetTable 带来的四条直接后果。</p>

几个直接影响后续理解的细节：

- **代边界固定**：年轻代只能在自己的 `MaxNewSize` 预留区内扩缩，老年代只能在 `MaxOldSize` 内扩缩，彼此不能借地址。这解释了为什么 `NewRatio` 的调整只能在启动时大致分配、运行期靠各自的 `compute_new_size()` 在预留区内伸缩。
- **年轻代三块空间都是 `ContiguousSpace`**：分配就是 bump-pointer，回收就是把活对象复制到另一块 Survivor 再整体清空 Eden 和 from。`swap_spaces()` 只交换两个指针，不搬任何对象。
- **CardTableRS 覆盖整个堆**：卡页 512 字节；写屏障只关心老年代字段指向年轻代的引用，命中就把对应卡标脏。Minor GC 扫描老年代时只走脏卡，且只扫到 `saved_top_in_old_gen`（GC 开始前老年代的 top）。
- **老年代有 `SerialBlockOffsetTable`**：它以 512 字节块记录“从块首向前退多少能找到对象起点”。Full GC 压缩后对象地址整体移动，必须同步更新这张表；年轻代对象总是连续复制排布，不需要块偏移表。

## Young Collection

### Trigger and Entry

年轻代分配失败（Eden 放不下、TLAB refill 失败，或对象大小触发 `PretenureSizeThreshold` 规则）时，进入 `SerialHeap::mem_allocate_work` 慢路径：

1. 先在 `Heap_lock` 下重试 `attempt_allocation`；如果 `should_try_older_generation_allocation(size)` 为真（对象大于本次 GC 前的年轻代容量，或堆已接近满），允许直接尝试老年代分配。
2. 仍失败则提交 `VM_SerialCollectForAllocation`，由 VM 线程在安全点执行 `SerialHeap::satisfy_failed_allocation`。
3. `satisfy_failed_allocation` 先算 `should_run_young_gc = _young_gen->should_allocate(size, is_tlab)`，然后调用 `collect_at_safepoint(!should_run_young_gc)`。
4. `collect_at_safepoint(false)` 先尝试 `do_young_collection`；如果它返回 `false`（安全闸门不过或晋升失败），紧接着执行 `do_full_collection`。

```cpp
void SerialHeap::collect_at_safepoint(bool full) {
  assert(!GCLocker::is_active(), "precondition");
  bool clear_soft_refs = must_clear_all_soft_refs();

  if (!full) {
    bool success = do_young_collection(clear_soft_refs);
    if (success) {
      return;
    }
    // Upgrade to Full-GC if young-gc fails
  }
  do_full_collection(clear_soft_refs);
}
```

### Safety Gate

真正开始回收前，`do_young_collection` 会先过 `is_young_gc_safe()` 这道闸门：

```cpp
bool SerialHeap::is_young_gc_safe() const {
  if (!_young_gen->to()->is_empty()) {
    return false;
  }
  return _old_gen->promotion_attempt_is_safe(_young_gen->used());
}
```

`promotion_attempt_is_safe` 的估算很保守：

```cpp
bool TenuredGeneration::promotion_attempt_is_safe(size_t max_promotion_in_bytes) const {
  size_t available = _the_space->free() + _virtual_space.uncommitted_size();
  size_t avg_promoted  = (size_t)_avg_promoted->padded_average();
  size_t promotion_estimate = MIN2(avg_promoted, max_promotion_in_bytes);
  return promotion_estimate <= available;
}
```

它用**历史平均晋升量 `avg_promoted`** 与**本次年轻代已用量 `young->used()`** 的较小值做估计，和**老年代空闲 + 未提交空间之和**比较。任一条件不满足就直接返回 `false`，不尝试做一次注定会失败的 Young GC。

### Root Scan and Card Scan

`DefNewGeneration::collect` 一开始登记 GC 计时与 tracer，构造 `IsAliveClosure`、`YoungGenScanClosure`、`OldGenScanClosure` 与 `FastEvacuateFollowersClosure`，然后在 `StrongRootsScope srs(0)` 下完成根扫描：

- `heap->process_roots(SerialHeap::SO_ScavengeCodeCache, ...)` 依次处理 `ClassLoaderDataGraph::roots_cld_do`、`Threads::oops_do`、`OopStorageSet::strong_oops_do`，并扫描**可 scavenge 的 nmethod**。
- 根扫描闭包是 `RootScanClosure` 与 `CLDScanClosure`：遇到年轻代对象就复制并写回引用；如果 CLD 里还有年轻代引用，会调用 `record_modified_oops()` 留下记录。
- 根扫描之后调用 `_old_gen->scan_old_to_young_refs(saved_top_in_old_gen)`，它转交 `CardTableRS::scan_old_to_young_refs`，只遍历 `old_gen` 已用区域到 `saved_top` 之间的脏卡，用 `OldGenScanClosure` 负责复制。

这里的关键顺序是：**先记录 `saved_top_in_old_gen`，再扫根，再扫老年代脏卡**。GC 期间新晋升到老年代的对象不在脏卡扫描范围内，它们由后续的 `evacuate` 队列遍历负责；否则会重复扫描同一批对象，或者漏掉引用。

### Evacuation and References

`evacuate_followers` 对应 `SerialHeap::scan_evacuated_objs`：交替遍历 to-space 与老年代已用区，直到 to-space 的 top 不再增长：

```cpp
void SerialHeap::scan_evacuated_objs(YoungGenScanClosure* young_cl,
                                     OldGenScanClosure* old_cl) {
  ContiguousSpace* to_space = young_gen()->to();
  do {
    oop_iterate_from(young_cl, to_space, &_young_gen_saved_top);
    oop_iterate_from(old_cl, old_gen()->space(), &_old_gen_saved_top);
  } while (_young_gen_saved_top != to_space->top());
  guarantee(young_gen()->promo_failure_scan_is_complete(), "Failed to finish scan");
}
```

复制队列清空后，按固定顺序处理：

1. `ReferenceProcessor` 通过 `SerialGCRefProcProxyTask` 处理软引用、弱引用、虚引用和 finalizer 引用；
2. `WeakProcessor::weak_oops_do` 用 `AdjustWeakRootClosure` 修正根里的弱引用；
3. `_string_dedup_requests.flush()` 提交字符串去重请求；
4. 成功则清空 Eden 与 from，`swap_spaces()`，再调用 `adjust_desired_tenuring_threshold()`；失败则跳过 swap，保留现场交给 Full GC；
5. `do_young_collection` 返回后，成功才执行 `_old_gen->update_promote_stats()`，最后 `_young_gen->compute_new_size()` 调整年轻代容量。

![Serial Young GC 流水线](./img/serial-young-pipeline-sketch.svg)

<p style="text-align: center;">图 2. Serial Young GC 的完整路径：读上半部分看分配失败到 `collect_at_safepoint` 的入口与 `is_young_gc_safe` 两道闸门，读下半部分看根扫描、复制队列、引用处理、换代与统计的五步顺序。</p>

## Copy and Promotion

### Copy Path

整个复制与晋升由 `DefNewGeneration::copy_to_survivor_space(oop old)` 完成。JDK 25 里它没有任何 PLAB 或 CAS 竞争，只有一条自上而下的顺序路径：

```cpp
oop DefNewGeneration::copy_to_survivor_space(oop old) {
  size_t s = old->size();
  oop obj = nullptr;

  // 年龄未到阈值，先尝试放进 to-space
  if (old->age() < tenuring_threshold()) {
    obj = cast_to_oop(to()->allocate(s));
  }

  bool new_obj_is_tenured = false;
  if (obj == nullptr) {
    obj = _old_gen->allocate_for_promotion(old, s);
    if (obj == nullptr) {
      handle_promotion_failure(old);
      return old;
    }
    new_obj_is_tenured = true;
  }

  Prefetch::write(obj, PrefetchCopyIntervalInBytes);
  Copy::aligned_disjoint_words(cast_from_oop<HeapWord*>(old),
                               cast_from_oop<HeapWord*>(obj), s);
  ContinuationGCSupport::transform_stack_chunk(obj);

  if (!new_obj_is_tenured) {
    obj->incr_age();
    age_table()->add(obj, s);
  }
  old->forward_to(obj);

  if (SerialStringDedup::is_candidate_from_evacuation(obj, new_obj_is_tenured)) {
    _string_dedup_requests.add(old);
  }
  return obj;
}
```

几个要点：

- **先 Survivor，后老年代**：只有年龄达到 `tenuring_threshold`，或者 to-space 放不下（`to()->allocate(s)` 返回 `nullptr`）时才走老年代。老年代 `allocate_for_promotion` 先 `allocate(s)`，失败再 `expand_and_allocate(s)`，扩张受 `OldSize` 与 `MinHeapDeltaBytes` 约束。
- **没有 PLAB**：to-space 只有一个全局 top，`to()->allocate(s)` 是单线程 bump-pointer；对象大小放不进剩余空隙时直接晋升，所以 to-space 尾部最多留一个放不下的空洞。
- **转发指针**：复制完成后 `old->forward_to(obj)`，后续引用再次遇到 `old` 时直接读 forwardee，不重复复制。
- **对象年龄**：留在年轻代才调用 `incr_age()` 并记录到 `age_table()`；直接晋升到老年代的对象不增加年龄。

### Tenuring Threshold

每次成功回收后，`adjust_desired_tenuring_threshold()` 用 `AgeTable` 重新计算下一次的晋升阈值：

```cpp
void DefNewGeneration::adjust_desired_tenuring_threshold() {
  size_t const survivor_capacity = to()->capacity() / HeapWordSize;
  size_t const desired_survivor_size =
      (size_t)((((double)survivor_capacity) * TargetSurvivorRatio) / 100);
  _tenuring_threshold = age_table()->compute_tenuring_threshold(desired_survivor_size);
}
```

`AgeTable::compute_tenuring_threshold` 从年龄 1 开始累加各年龄对象的字节数，首次超过 `desired_survivor_size` 的那个年龄就是新阈值，最后再与 `MaxTenuringThreshold`（默认 15）取小；`AlwaysTenure` / `NeverTenure` 直接使用 `MaxTenuringThreshold`。默认 `TargetSurvivorRatio=50`，也就是希望 Survivor 大约用一半容量来容纳各年龄对象。

### Promotion Failure

老年代真正分配失败时，`handle_promotion_failure(old)` 不会当场抛 OOM，而是保留现场：

- `_promotion_failed = true`，登记失败大小；
- `old->forward_to_self()`，让旧对象继续指向自己；
- 把 `old` 压入 `_promo_failure_scan_stack` 并立刻 `drain_promo_failure_scan_stack()` 扫描它的字段，确保发现的所有年轻代引用都被标记/处理；
- `DefNewGeneration::collect` 结束时若 `_promotion_failed` 为真：清空扫描栈、`remove_forwarding_pointers()`（把对象头 markWord 恢复成未转发状态），不交换 Survivor，返回 `false`；
- `SerialHeap::collect_at_safepoint` 看到 `false` 后执行 `do_full_collection`，由 Full GC 对整堆做一次彻底压缩。

这套机制保证了即使部分对象已经复制到 to-space，也不会出现“半新半旧”的引用断裂；代价是一次 Young GC 失败必然跟着一次 Full GC。

![Serial 复制与晋升](./img/serial-copy-promotion-sketch.svg)

<p style="text-align: center;">图 3. 复制与晋升路径：读上半部分看年龄阈值如何决定去 to-space 还是老年代，读中间看拷贝、转发与字符串去重，读下半部分看晋升失败如何保留现场并升级 Full GC，以及 AgeTable 的阈值推导。</p>

## Full Collection

### Phases

JDK 25 的 Full GC 由 `SerialHeap::do_full_collection(bool clear_all_soft_refs)` 驱动，核心是 `SerialFullGC::invoke_at_safepoint`。整次回收在安全点内由单线程按四个相位顺序完成：

1. **Phase 1 Mark（`phase1_mark`）**：`ref_processor()->start_discovery` 启动引用发现；`process_roots(SerialHeap::SO_None, ...)` 扫线程栈、CLD、OopStorage 和全部 CodeCache nmethod；接着 `ReferenceProcessor`、`WeakProcessor`、`ClassUnloading`（卸载类、清 CodeCache、清 JVMCI 元数据）、对象计数上报。
2. **Phase 2 Compute New Address（`Compacter::phase2_calculate_new_addr`）**：依次遍历 compacter 中的空间，为每个活对象算出压缩后的新地址并写入转发信息。压缩顺序是 **old → eden → from**；如果上一次 Young GC 晋升失败、to-space 里还有活对象，则再加入第四段 **to**。
3. **Phase 3 Adjust Pointers（`phase3_adjust_pointers`）**：再次 `process_roots(SerialHeap::SO_AllCodeCache, ...)` 修正所有根引用，`WeakProcessor::oops_do` 修正弱引用，`adjust_marks()` 修正保存的 markWord 里的引用，`compacter.phase3_adjust_pointers()` 遍历各个空间里的对象字段。
4. **Phase 4 Move Objects（`compacter.phase4_compact`）**：用 `aligned_conjoint_words` 把对象搬到新地址，调用 `init_mark()` 初始化新对象头；之后 `restore_marks()` 恢复 hash、锁记录等原 markWord 信息，`SerialFullGC::_string_dedup_requests->flush()` 处理字符串去重请求。

### Compaction Details

- **压缩方向朝低地址**：`Compacter` 按 `old → eden → from → to` 的顺序分配目标空间，活对象整体往堆头收拢；`_spaces[0]` 是老年代，搬移时顺手更新 `SerialBlockOffsetTable`。
- **DeadSpacer**：老年代底部允许保留最多 `MarkSweepDeadRatio`（默认 5%）的垃圾不搬，用 filler 对象填洞，避免每轮都搬动一大段几乎全是活对象的前缀；如果这是第 `MarkSweepAlwaysCompactCount`（默认 4）的倍数次 Full GC，则禁用 dead space，强制完全压缩。
- **标记保存**：`allocate_stacks()` 向年轻代 `to-space` 借一段空闲空间存放 `PreservedMark`（对象旧 markWord），不够时落到溢出栈；`restore_marks()` 在搬移后逐个恢复。
- **age/对象头**：Full GC 不只是搬对象，也会清掉 forwarding 状态，让对象头回到普通 markWord；后续 Young GC 得以重新开始记录年龄。

### Card Table Invariant

压缩完成后，必须重建“老年代引用了年轻代”的卡表不变式：

```cpp
bool is_young_gen_empty = (gch->young_gen()->used() == 0);
gch->rem_set()->maintain_old_to_young_invariant(gch->old_gen(), is_young_gen_empty);
```

- 如果年轻代已完全清空：`clear_MemRegion(old_gen->prev_used_region())`，老年代对应卡可以直接全清；
- 否则：先清掉老年代收缩后不再使用的尾部区域，再把当前 `old_gen->used_region()` 全部标脏——因为压缩后无法知道哪张卡里还残留 old→young 指针，只能用最保守的方式保证不漏。

之后 `SerialHeap::do_full_collection` 继续执行 `_old_gen->compute_new_size()`、`_young_gen->compute_new_size()`、`ClassLoaderDataGraph::purge()`、`MetaspaceGC::compute_new_size()` 与 `_old_gen->update_promote_stats()`。

![Serial Full GC 相位](./img/serial-fullgc-phases-sketch.svg)

<p style="text-align: center;">图 4. Serial Full GC 的四个相位：读上半部分看标记、算新址、调整引用、搬移对象的顺序与各阶段职责，读中间看压缩方向与 DeadSpacer 规则，读下方看压缩后如何恢复 old→young 卡表不变式。</p>

## Ergonomics and Tuning

Serial 没有 Parallel 那样的 `PSAdaptiveSizePolicy`，也没有 G1 的 region 模型；它的“自适应”只体现在**年轻代尺寸、Tenuring 阈值和老年代扩缩**三件事上，而且老年代只在 Full GC 之后调整：

- **年轻代计算**：`compute_new_size()` 取 `old_gen.capacity() / NewRatio`（默认 `NewRatio=2`），再夹到 `[NewSize, MaxNewSize]`，并叠加线程数带来的 `NewSizeThreadIncrease`；Eden 与单个 Survivor 按 `SurvivorRatio=8` 分配，受 `MinSurvivorRatio=3` 保护。
- **老年代计算**：`TenuredGeneration::compute_new_size()` 以 `OldSize` 为下限，根据 `MinHeapFreeRatio=40` / `MaxHeapFreeRatio=70` 决定扩张或收缩；`MinHeapDeltaBytes=128K` 作为最小调整步长，避免频繁抖动。
- **分步收缩**：JDK 25 的 `ShrinkHeapInSteps` 默认为 `true`，一次 Full GC 只按阶梯缩一部分；设为 `false` 时会在下一次 Full GC 直接缩到目标大小。
- **Tenuring 阈值**：每次成功 Young GC 后用 `AgeTable` 重新计算，默认初始 `InitialTenuringThreshold=7`，上限 `MaxTenuringThreshold=15`，目标占用 `TargetSurvivorRatio=50%`。
- **预晋升**：`PretenureSizeThreshold=0` 表示不按对象大小直接送老年代；设为正值后，年轻代 `should_allocate` 会拒绝超过阈值的普通对象。

![Serial 自适应与调优](./img/serial-ergonomics-tuning-sketch.svg)

<p style="text-align: center;">图 5. Serial 的自适应与调优：读左上部分看年轻代/老年代尺寸公式与调整时机，读右上部分看常用开关的默认值，读下方看观察手段与适用场景。</p>

### Practical Notes

- **小堆优先考虑 Serial**：单核、1~2 核容器、客户端进程、命令行工具或短生命周期批处理，堆只有一两百 MB 时，Serial 单线程复制的暂停通常只有几毫秒，且没有额外的 GC 线程栈和同步开销。
- **不要给 Serial 配大堆**：单线程搬运全部活对象，堆越大 Full GC 的压缩停顿线性增长；多核大堆在线服务应使用 G1、ZGC 或 Parallel。
- **关注晋升失败**：`-Xlog:gc+promotion=debug` 能看到 `Promotion failed` 的对象大小与次数；频繁出现说明老年代预留不足或 `SurvivorRatio` 太小，先看 `TargetSurvivorRatio` / `MaxNewSize` 再考虑增大老年代或换收集器。
- **观察年龄分布**：`-Xlog:gc+age=trace` 会打印 `Desired survivor size` 与新阈值；如果阈值长期在 1 附近，说明 Survivor 太小、对象过早晋升，可以适当增大 Survivor 比例。
- **Full GC 触发条件**：不要只盯 `System.gc()`；Young GC 安全闸门不过、晋升失败、元空间扩容失败都会直接进入 Full GC，用 `-Xlog:gc` 区分 `Pause Young` 与 `Pause Full`。
- **`UseSerialGC` 的连带效果**：开启后年轻代与老年代都使用 Serial；没有单独的 `UseSerialOldGC` 开关，老年代收集器由主收集器选择自动决定。

## Links

- [Garbage Collection](/docs/CS/Java/JDK/JVM/GC/GC.md)
- [Parallel GC](/docs/CS/Java/JDK/JVM/GC/Parallel.md)
- [G1 GC](/docs/CS/Java/JDK/JVM/GC/G1.md)
- [Epsilon GC](/docs/CS/Java/JDK/JVM/GC/Epsilon.md)
- [Card Table](/docs/CS/Java/JDK/JVM/GC/CardTable.md)
- [Safepoint](/docs/CS/Java/JDK/JVM/Safepoint.md)

## References

- [JEP 248: Make G1 the Default Garbage Collector](https://openjdk.org/jeps/248)
- [serialHeap.hpp (JDK 25)](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/hotspot/share/gc/serial/serialHeap.hpp)
- [serialHeap.cpp (JDK 25)](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/hotspot/share/gc/serial/serialHeap.cpp)
- [defNewGeneration.hpp (JDK 25)](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/hotspot/share/gc/serial/defNewGeneration.hpp)
- [defNewGeneration.cpp (JDK 25)](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/hotspot/share/gc/serial/defNewGeneration.cpp)
- [tenuredGeneration.cpp (JDK 25)](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/hotspot/share/gc/serial/tenuredGeneration.cpp)
- [serialFullGC.cpp (JDK 25)](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/hotspot/share/gc/serial/serialFullGC.cpp)
- [cardTableRS.cpp (JDK 25)](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/hotspot/share/gc/serial/cardTableRS.cpp)
- [serialBlockOffsetTable.hpp (JDK 25)](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/hotspot/share/gc/serial/serialBlockOffsetTable.hpp)
- [serialVMOperations.cpp (JDK 25)](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/hotspot/share/gc/serial/serialVMOperations.cpp)
- [ageTable.cpp (JDK 25)](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/hotspot/share/gc/shared/ageTable.cpp)
- [serial_globals.hpp (JDK 25)](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/hotspot/share/gc/serial/serial_globals.hpp)
- [gc_globals.hpp (JDK 25)](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/hotspot/share/gc/shared/gc_globals.hpp)
