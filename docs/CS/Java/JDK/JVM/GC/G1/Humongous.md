## Introduction

G1 用 Region 做回收单位，但 Java 对象不一定比 Region 小。当一个对象**严格大于 Region 的一半**时，G1 不再把它塞进 Eden 的剩余空间，而是按连续 Region 整组分配，这类对象就是 Humongous（巨型对象）：

```cpp
// src/hotspot/share/gc/g1/g1CollectedHeap.cpp（JDK 25 摘录）
size_t G1CollectedHeap::humongous_obj_size_in_regions(size_t word_size) {
  return align_up(word_size, G1HeapRegion::GrainWords) / G1HeapRegion::GrainWords;
}

bool G1CollectedHeap::is_humongous(size_t word_size) const {
  return word_size > _humongous_object_threshold_in_words;
}
```

阈值不是“大于等于”，而是**严格大于** `region_size / 2`：`humongous_threshold_for(region_size) = region_size / 2`，所以恰好等于半个 Region 的对象仍然按普通对象分配。由于 `word_size` 按 Region 向上对齐，一个 Humongous 对象会占据 `ceil(word_size / GrainWords)` 个连续 Region：

- 第一个 Region 标记为 `StartsHumongous`，对象头位于 `bottom()`；
- 后续 Region 标记为 `ContinuesHumongous`，不包含独立对象，只承载同一个对象的剩余部分；
- 最后一个 Region 的尾部用 filler 补齐；装不下最小 filler 时，把 `top` 设到对象末尾。

Humongous 的分配、回收和移动都遵循特殊规则：**不进入 Young CSet、Young GC 不复制、RSet 状态要求更高、在 Full GC 中默认不搬移**。理解这些规则，才能解释日志里 `Humongous regions: a->b` 为什么会在不同阶段变化，以及为什么“大数组反复创建 / 丢弃”既可能很便宜，也可能把堆拖进 Full GC。

<div style="text-align: center;">

![G1 Humongous 全生命周期](./img/g1-humongous-sketch.svg)

</div>

<p style="text-align: center;">图 1. G1 Humongous 全生命周期：左上按连续 Region 分配（StartsHumongous + ContinuesHumongous、RSet 初始 Complete、进入 Humongous Set）；右上为 Young/Mixed 中的 Eager Reclaim（候选需满足无 pin、typeArray、RSet 完整、占用不超过阈值，并在并发扫描期间被引用就清候选）；左下为并发标记 Remark 的空 Region 回收与重建后 RSet 处理；右下为 Full GC 中的整组释放、选择性搬移（maximal compaction，pinned 不搬）与元数据复位。</p>

## Allocation Path

### Pre-check IHOP Before Allocation

Humongous 对象可能一次吃掉大量老年代空间，因此 `attempt_allocation_humongous()` 在真正申请 Region 之前，先检查是否该启动并发标记：

```cpp
// src/hotspot/share/gc/g1/g1CollectedHeap.cpp（JDK 25 摘录，节选）
if (policy()->need_to_start_conc_mark("concurrent humongous allocation",
                                      word_size)) {
  collect(GCCause::_g1_humongous_allocation);
}
```

这里有两个容易误读的点：

1. **检查在分配前**。源码注释明确说，这是为了避免把“刚刚分配、还没被任何线程看见”的对象纳入 GC 记账；如果分配后才检查，就必须额外跟踪新分配 Humongous 的边界。
2. **`collect(_g1_humongous_allocation)` 走的是并发周期启动路径，不是同步 Full GC**。`G1CollectedHeap::should_do_concurrent_full_gc()` 对 `_g1_humongous_allocation` 返回 true，于是 `try_collect()` 进入 `try_collect_concurrently()`，通过 `VM_G1TryInitiateConcMark` 让本轮暂停成为 Concurrent Start；只有当堆里根本没有可用 Region、分配失败需要回收时，才走 `VM_G1CollectForAllocation` 或 Full GC。源码方法名里的 “concurrent full gc” 指的是“并发整堆标记周期”，不是 STW Full GC。

### Allocate and Initialise Regions

预检查之后，分配进入“先直接试、失败再收集”的循环：

```cpp
// src/hotspot/share/gc/g1/g1CollectedHeap.cpp（JDK 25 摘录，节选）
for (uint try_count = 1; /* we'll return */; try_count++) {
  uint gc_count_before;
  {
    MutexLocker x(Heap_lock);
    size_t size_in_regions = humongous_obj_size_in_regions(word_size);
    result = humongous_obj_allocate(word_size);
    if (result != nullptr) {
      policy()->old_gen_alloc_tracker()->
        add_allocated_humongous_bytes_since_last_gc(size_in_regions * G1HeapRegion::GrainBytes);
      return result;
    }
    gc_count_before = total_collections();
  }

  bool succeeded;
  result = do_collection_pause(word_size, gc_count_before, &succeeded,
                               GCCause::_g1_humongous_allocation);
  if (succeeded) {
    return result;
  }
}
```

几个关键行为：

- **Humongous 分配始终在 `Heap_lock` 下进行**。普通对象有 TLAB、有 per-thread 的 Region 分配缓存；Humongous 需要连续多个 Region，不能走 TLAB，也不能让多个线程各自“先占一个 Region 再看”。`allocate_new_tlab()` 里还有一句断言：`assert(!is_humongous(requested_size), "we do not allow humongous TLABs")`。
- **先尝试不 GC 的分配**。`humongous_obj_allocate()` 先调用 `_hrm.allocate_humongous(obj_regions)` 从空闲 Region 中找连续区间；找不到再 `expand_and_allocate_humongous(obj_regions)` 扩大堆。只有两者都失败才退出锁、发起收集。
- **收集后仍返回 `nullptr` 表示分配失败**。`do_collection_pause()` 返回 `succeeded == true` 时循环直接返回 `result`；如果此时 `result == nullptr`，说明收集已经完成但没能凑出足够多的连续 Region，`mem_allocate()` 会把 null 交回对象分配入口抛 OOM。若 `succeeded == false`（请求被别的线程抢先，或收集未能调度），循环继续重试；若 `gc_overhead_limit_exceeded()` 为真则提前返回 `nullptr`。
- **计入老年代分配速率**。每次成功分配都会给 `old_gen_alloc_tracker` 增加 `size_in_regions * GrainBytes`；这也让 IHOP 预测能感知 Humongous 对老年代吞吐的影响。

真正把 Region 变成 Humongous 的是 `humongous_obj_allocate_initialize_regions()`：

```cpp
// src/hotspot/share/gc/g1/g1CollectedHeap.cpp（JDK 25 摘录，节选）
HeapWord* new_obj = first_hr->bottom();

// 先把对象头清零，避免并发精炼线程在 top 更新后扫到未初始化的 klass
Copy::fill_to_words(new_obj, oopDesc::header_size(), 0);

set_humongous_metadata(first_hr, num_regions, word_size, true);

G1HeapRegion* last_hr = region_at(last);
size_t used = byte_size(first_hr->bottom(), last_hr->top());

increase_used(used);

for (uint i = first; i <= last; ++i) {
  _humongous_set.add(region_at(i));
  G1HeapRegionPrinter::alloc(region_at(i));
}
```

初始化顺序不是随便排的：

1. **先清零对象头**。如果先更新 `top`，并发精炼线程可能已经开始扫描新 Region 的卡片，读到未初始化的 klass 会崩；清零头后，扫描线程遇到零 klass 会跳过。源码特意说明不能先用 `fill_with_object()` 造一个临时 int 数组，因为那会让对象在极短时间内呈现“klass 与 length 不一致”的状态，精炼线程据此计算对象大小会出错。
2. **`set_humongous_metadata(..., update_remsets = true)`** 完成 Region 类型、BOT、filler 与 RSet 初始化：
   - 首 Region 调 `hr_clear(false)` 后 `set_starts_humongous(obj_top, words_fillable)`；
   - 首 Region 的 `set_starts_humongous()` 会 `new G1CSetCandidateGroup()` 并 `add(this)` 把组安装到首 Region 的 RSet 上，**后续 `ContinuesHumongous` 的 `set_continues_humongous()` 不单独建组**；这里的单 Region 组只是 CardSet 的所有者，不代表 Humongous 会被选进老年代候选集合（`G1CSetCandidateGroup` 的类注释明确写着 Humongous 不进候选组）。Java 引用总是指向对象起始地址，`heap_region_containing(obj)` 因此落在首 Region，所有指向该对象的入边（源所在 Region 的卡片号）都记录在首 Region 的 CardSet 上；
   - `update_at_allocate()` 把 Young → `Complete`、Old → `Untracked`、**Humongous → `Complete`**，而且 `set_humongous_metadata()` 的循环会对首 Region 与每个 `ContinuesHumongous` 都调用它；所以整组 Region 的 RSet 状态都从 `Complete` 开始。只有首 Region 持有候选组与 CardSet，`ContinuesHumongous` 没有自己的候选组、RSet 为空；验证器会逐组检查“续 Region 的 RSet 状态字符串必须等于首 Region”，正是这条不变量保证了整组 RSet 状态一致。
3. **把非末尾 Region 的 `top` 设到 `end()`，末尾 Region 的 `top` 设到 `end() - words_not_fillable`**。中间 Region 的 `[bottom, end)` 全被对象占据；末尾 Region 如果剩余空间够放 filler，就填 filler 并设 `top = end()`，否则把 `top` 停在对象末尾，避免堆遍历遇到无法识别的残余空间。
4. **`_humongous_set.add(hr)`** 把整组 Region 登记进 Humongous Set；`G1HeapRegionPrinter::alloc()` 在 `gc+region=trace` 下打印 `ALLOC`。

> [!NOTE]
> Humongous 的 RSet 初始为 `Complete`，并不是因为“它不会有引用”，而是因为**所有指向该对象的引用都必须被精确跟踪**：它可能被 Eager Reclaim，也可能因为占用太大而在 Remark 后被清空卡片表；RSet 的完整性是这两条路径的安全前提。`Complete` 状态的语义与候选组划分见 [RSet](/docs/CS/Java/JDK/JVM/GC/G1/RSet.md)。

## Three Reclaim Paths

Humongous 对象有三条回收路径，触发条件、执行时机与是否需要复制都不同：

| 路径 | 发生时机 | 是否复制 | 判定依据 |
| :-- | :-- | :-- | :-- |
| **Eager Reclaim** | Young / Mixed GC 的 `EagerlyReclaimHumongousObjects` 阶段 | 否，整组释放 | RSet 完整、无 pin、typeArray、RSet 占用不超过阈值、扫描期间未发现引用 |
| **Remark 空 Region 回收** | 并发周期 Remark 的 `G1UpdateRegionLivenessAndSelectForRebuildTask` | 否，整组释放 | 标记期间没有任何存活对象、未在标记开始后分配、未 pin |
| **Full GC** | Phase 2 释放死对象；maximal compaction 时 Phase 4 搬移存活对象 | 死对象不复制；存活对象在 maximal 模式下可能复制 | 标记位图判定存活；pinned 永不复制 |

### Path 1: Eager Reclaim in Young/Mixed GC

Eager Reclaim 的目标是：**一个 Humongous 对象在 Young GC 时已经没有任何 mutator 引用，但并发标记位图还没来得及把它判死**，不必等下一轮并发标记结束再回收。它在 `G1PrepareEvacuationTask` 准备 Evacuation 时选出候选，在 Evacuation 之后由 `EagerlyReclaimHumongousObjectsTask` 整组释放。

#### Candidate Selection

```cpp
// src/hotspot/share/gc/g1/g1YoungCollector.cpp（JDK 25 摘录，节选）
bool humongous_region_is_candidate(G1HeapRegion* region) const {
  oop obj = cast_to_oop(region->bottom());

  if (_g1h->is_obj_dead(obj, region)) {
    return false;
  }
  if (!region->rem_set()->is_complete()) {
    return false;
  }
  if (region->has_pinned_objects()) {
    return false;
  }
  return obj->is_typeArray() &&
         _g1h->is_potential_eager_reclaim_candidate(region);
}
```

五个条件缺一不可：

1. **不是已死亡对象**。`is_obj_dead()` 按并发标记的 TAMS 与位图判断；若对象已经在上一轮标记里被判死，它不该再被“提前回收”，而是走正常的 Remark 空 Humongous 回收路径。
2. **RSet 状态为 `Complete`**。Eager Reclaim 不复制对象，靠的是“扫描所有可能指向它的引用，没发现就说明没人引用”。如果 RSet 还处于 `Untracked` 或 `Updating`，就可能漏掉引用，必须放弃。
3. **没有被 pin 的对象**。`has_pinned_objects()` 为真，说明对象被 JNI critical 区或 `Thread.currentThread().pin()` 固定；固定对象不能释放，也不能搬。
4. **必须是 `typeArray`**。这是一个刻意的保守限制：`objArray` 等带引用字段的 Humongous 对象如果被回收，还要清理从它出发的 RSet 条目；更关键的是，并发标记可能还需要扫描它的引用，不能随便“绕过标记栈”。`typeArray` 没有 oop 字段，其 klass 元数据由 VM 内置保留，标记时只需要标对象本身、不把内容压栈，因此可以安全地绕过“必须扫描后才能回收”的约束。
5. **RSet 占用不超过 `G1EagerReclaimRemSetThreshold`**。`occupancy_less_or_equal_than(threshold)` 用 CardSet 的近似占用做统计；“入边特别多”的对象通常仍被大量引用，选它做 Eager Reclaim 既容易在扫描时失败，也会让扫描本身很贵。默认 flag 值为 0，但 `G1Arguments` 在参数解析后按 `G1RemSetArrayOfCardsEntries` 设置 ergonomics 值——所以运行时看到的默认不是 0，具体值随堆 / Region 配置变化，以 `PrintFlagsFinal` 为准。

源码注释里有一段对 SATB 的解释：在并发标记进行中，如果不是 `typeArray`，候选必须是“标记开始后分配”的对象，因为它还没有被标记扫描过，如果回收前被引用，SATB 写屏障会记录；而现有的“只看标记位图 + RSet”结构无法安全地裁剪标记栈，所以对普通对象不做这种提名。`typeArray` 是唯一被特批的类型，因为标记栈插入逻辑会跳过 `typeArray`，不会出现“对象还在标记栈里却被释放”的窗口。

候选通过后，`register_humongous_candidate_region_with_region_attr()` 在 Region 属性表里置 `humongous_candidate` 位。Region 属性表（`G1RegionAttr`）是每个 Region 一个字节的并发标记状态，Eager Reclaim 借用其中一位记录“当前是候选”，扫描引用时不需要查额外的集合。

#### Candidate RSet Flush and Scan

Eager Reclaim 的确认不靠“直接观察 mutator 是否还引用它”，而是**把候选 Humongous 的 RSet 倒进卡表，再把这些卡当作脏卡扫描一遍**。

`pre_evacuate_collection_set()` 里调用的 `rem_set()->prepare_for_scan_heap_roots()` 只负责初始化扫描状态（`_scan_state->prepare()`），随后才运行 `G1PrepareEvacuationTask` 把候选登记到 Region 属性表。真正把候选 RSet 倒进卡表发生在进入 `evacuate_initial_collection_set()` 时：它先调用 `rem_set()->merge_heap_roots(true /* initial_evacuation */)`，其中 `G1MergeHeapRootsTask` 的 `MergeER` 子阶段由第一个领到任务的 worker 执行 `G1FlushHumongousCandidateRemSets`。它用 `heap_region_iterate()` 遍历所有 Region 索引，对仍是 `humongous_candidate` 的首 Region 执行：

```cpp
// src/hotspot/share/gc/g1/g1RemSet.cpp（JDK 25 摘录，节选）
if (!g1h->region_attr(region_index).is_humongous_candidate()) {
  return false;
}
G1HeapRegion* r = g1h->region_at(region_index);
assert(r->rem_set()->is_complete(), "humongous candidates must have complete remset");
guarantee(r->rem_set()->occupancy_less_or_equal_than(G1EagerReclaimRemSetThreshold),
          "Found a not-small remembered set here. This is inconsistent with previous assumptions.");
if (!r->rem_set()->is_empty()) {
  _cl.merge_card_set_for_region(r);
  r->rem_set()->clear(true /* only_cardset */, true /* keep_tracked */);
}
```

`merge_card_set_for_region()` 把 CardSet 里的源卡片逐张标到卡表上，并加入 `_scan_state` 的脏 Region 列表；随后 Evacuation 扫描这些源卡片，对其中每个引用调用 `G1ScanCardClosure`（继承 `G1ScanClosureBase`）。一旦引用指向仍带 `humongous_candidate` 位的目标，`handle_non_cset_obj_common()` 就清除该位。

这一步解释了两个设计点：

- **为什么候选必须 `Complete` 且占用低**：所有可能的入边要么已经在 RSet 里，要么会在“标脏 → 扫描”的窗口内被写屏障记录下来；扫描完这些卡，才能断言“确实没有引用”。如果 RSet 不完整，这张卡表扫描就漏掉了旧引用；如果 RSet 很大，扫一遍的代价会超过 Eager Reclaim 省下的复制成本。
- **为什么扫描后 CardSet 要用 `keep_tracked=true` 清空**：候选 Region 此时还没被判定是否回收，清空只是把确认工作从 CardSet 转移到卡表，同时保持 `Complete` 状态；如果后来发现有引用不能回收，它仍然保持被跟踪，后续引用会继续积累。只有候选位最终保留下来，才会在 post-evacuation 阶段被整组释放。

#### Reference Discovery Clears Candidates

候选只是“暂时认为可能死”，真正的确认发生在 Evacuation 的并行扫描期间。`G1ScanClosureBase::handle_non_cset_obj_common()` 在扫描到指向非 CSet Region 的引用时，如果发现目标 Region 有 `humongous_candidate` 位，就调用：

```cpp
// src/hotspot/share/gc/g1/g1CollectedHeap.inline.hpp（JDK 25 摘录）
inline void G1CollectedHeap::set_humongous_is_live(oop obj) {
  uint region = addr_to_region(obj);
  if (_region_attr.is_humongous_candidate(region)) {
    _region_attr.clear_humongous_candidate(region);
  }
}
```

这条清理是**单向的**：从“候选”变成“非候选”，不会再从非候选恢复为候选。它可能有并发竞争，但即使两个线程同时清同一位，结果仍然是“清除”——源码注释也明确说这是 benign 的。真正避免竞态的是阶段顺序：所有引用扫描（根、CSet、候选 RSet 倒出的卡片、弱引用处理）都在 Evacuation 推进，`EagerlyReclaimHumongousObjectsTask` 直到 post-evacuation 阶段才读取候选位；此时最后一个清位写入已经发生在更早的阶段，不会出现“扫描还在进行、Region 已被释放”的窗口。除了普通的卡片扫描闭包，根扫描路径（`G1ParCopyClosure`）与弱引用 KeepAlive 路径也会调用 `set_humongous_is_live()`：弱引用在 Reference 处理阶段被证实仍存活时，同样说明该 Humongous 不能回收。

#### Post-evacuation Reclaim

Evacuation 结束后，`post_evacuate_collection_set()` 进入 `EagerlyReclaimHumongousObjectsTask`，用 `G1FreeHumongousRegionClosure` 遍历所有 Region：

- 若 `is_reclaimable(region_index)` 为真（仍保留 `humongous_candidate` 位），则：
  1. `guarantee(obj->is_typeArray())` 再次确认类型；
  2. `cm->humongous_object_eagerly_reclaimed(r)`：清掉该对象在 mark bitmap 中的标记，若当前处于并发标记 / 重建窗口（`mark_or_rebuild_in_progress()`），同步从统计中剔除；
  3. `humongous_obj_regions_iterate(first_hr, ...)` 对整组每个 Region 调 `free_humongous_region(r, nullptr)`：`clear_humongous()` 对首 Region 卸载并删除它的 `G1CSetCandidateGroup`（连带清空组内 CardSet），再 `free_region()` 把 Region 放回空闲链；
  4. 任务析构时调用 `remove_from_old_gen_sets(0, regions_reclaimed)` 与 `decrement_summary_bytes(bytes_freed)`，修正 Humongous Set 与计数字节。

这个过程**没有复制**。因为所有可能指向它的引用都已经在 Evacuation 的根扫描、CSet 扫描与弱引用处理中被发现；只要有一个引用，候选位就会被清掉，整组 Region 不会被释放。

日志上：

- `gc+phases=debug` 的 Evacuation 子阶段会打印 `EagerlyReclaimHumongousObjects` 的耗时与 `Humongous Total / Candidates / Reclaimed` 子项；
- `gc+humongous=debug` 会打印候选判断（RSet 占用是否超阈值）与回收明细；
- `gc+region=trace` 对每个被回收 Region 打印 `EAGER-RECLAIM`。

> [!WARNING]
> Eager Reclaim 不是“看到大数组没人用就立刻回收”。它只发生在 Young/Mixed GC 的暂停里，且要求 RSet 完整、对象是 `typeArray`、RSet 占用低。一个带引用的大型 `Object[]` 即使已经死掉，也不会走 Eager Reclaim；它最多在 Remark 的空白回收或 Full GC 中被处理。

### Path 2: Remark Empty-Humongous Reclaim

并发周期走到 Remark 时，`G1UpdateRegionLivenessAndSelectForRebuildTask` 会逐 Region 更新存活信息。对 `StartsHumongous` Region，判定更简单：

```cpp
// src/hotspot/share/gc/g1/g1ConcurrentMark.cpp（JDK 25 摘录，节选）
const bool is_live = _cm->top_at_mark_start(hr) == hr->bottom()
                  || _cm->contains_live_object(hr->hrm_index())
                  || hr->has_pinned_objects();
if (is_live) {
  const bool selected_for_rebuild = tracker->update_humongous_before_rebuild(hr);
  auto on_humongous_region = [&] (G1HeapRegion* hr) {
    if (selected_for_rebuild) {
      _num_selected_for_rebuild++;
    }
    _cm->update_top_at_rebuild_start(hr);
  };
  _g1h->humongous_obj_regions_iterate(hr, on_humongous_region);
} else {
  reclaim_empty_humongous_region(hr);
}
```

三项存活条件：

- **`top_at_mark_start(hr) == hr->bottom()`**：TAMS 等于 Region 底部，说明标记开始时这个 Region 是空的，对象是在标记开始后分配的。这类对象不满足“标记开始前分配且未被扫描”的死亡条件，不能回收。
- **`contains_live_object(hr->hrm_index())`**：该 Region 在并发标记统计里的 `_live_words != 0`，也就是标记过程至少把这个对象标成了存活。
- **`has_pinned_objects()`**：被 pin 的对象不能回收，即使标记位图看起来没有标记它。

三项都为 false，才调用 `reclaim_empty_humongous_region(hr)`：它用 `humongous_obj_regions_iterate()` 遍历整组，对每个 Region 清卡片表、清统计、把 `containing_set` 置空，再调 `free_humongous_region(hr, _local_cleanup_list)` 释放到本地 cleanup 链，最后由任务析构统一挂回空闲链。

如果对象存活，`G1RemSetTrackingPolicy::update_humongous_before_rebuild()` 决定它在本轮重建中的 RSet 命运：

```cpp
// src/hotspot/share/gc/g1/g1RemSetTrackingPolicy.cpp（JDK 25 摘录，节选）
bool G1RemSetTrackingPolicy::update_humongous_before_rebuild(G1HeapRegion* r) {
  bool selected_for_rebuild = false;
  if (cast_to_oop(r->bottom())->is_typeArray() && !r->rem_set()->is_tracked()) {
    auto on_humongous_region = [] (G1HeapRegion* r) {
      r->rem_set()->set_state_updating();
    };
    G1CollectedHeap::heap()->humongous_obj_regions_iterate(r, on_humongous_region);
    selected_for_rebuild = true;
  }
  return selected_for_rebuild;
}
```

- `typeArray` 且当前 RSet 还没 `tracked`：用 `humongous_obj_regions_iterate()` 把整组 Region 的 RSet 都置为 `Updating`，交给本轮 RSet rebuild 重新扫描入边；重建完成后 `update_after_rebuild()` 会把 `Updating` 改成 `Complete`。
- 非 `typeArray`，或者已经是 `tracked`：不需要重建，返回 false。注意只要返回 true，外层就会对整组的每个 Region 都执行 `update_top_at_rebuild_start()`，不只是首 Region。

重建结束时的 `update_after_rebuild()` 还有一处针对 Humongous 的特别处理：

```cpp
// src/hotspot/share/gc/g1/g1RemSetTrackingPolicy.cpp（JDK 25 摘录，节选）
if (r->is_old_or_humongous()) {
  if (r->rem_set()->is_updating()) {
    r->rem_set()->set_state_complete();
  }
  G1CollectedHeap* g1h = G1CollectedHeap::heap();
  if (r->is_starts_humongous() && !g1h->is_potential_eager_reclaim_candidate(r)) {
    g1h->humongous_obj_regions_iterate(r, [&] (G1HeapRegion* r) {
      r->rem_set()->clear(true /* only_cardset */);
    });
  }
}
```

如果重建后发现该 Humongous 的 RSet 已经超过 Eager Reclaim 阈值（`is_potential_eager_reclaim_candidate()` 返回 false），它就遍历整组 Region 逐个 `clear(true /* only_cardset */)`；`keep_tracked` 取默认的 false，因此首 Region 的 RSet 状态从 `Complete` 退回 `Untracked`。理由是：后续不会再用 Eager Reclaim 处理它，留着这张巨大的 CardSet 只会占内存。代价是它暂时不能做 Eager Reclaim；下一个并发周期 Remark 时，`update_humongous_before_rebuild()` 会再次把 `typeArray` 且未 tracked 的它选入 RSet 重建，按届时的真实占用重新决定是保留 `Complete`，还是再次清空。如果它此时已经死了、不再有新引用，重建出的 RSet 占用会很低，重建结束后就能成为下一轮 Young GC 的 Eager Reclaim 候选；如果它仍然活着，RSet 会再次涨满并被清空，这种周期性的重建 / 清空就是“大对象入边极多”的稳定状态。

### Path 3: Full GC

Full GC 对 Humongous 的处理分三个阶段：**标记、释放死对象、按需搬移活对象**。

#### Mark and Dead Reclaim

- `G1FullCollector::before_marking_update_attribute_table()` 对 Humongous Region 或含 pinned 对象的 Region 设置 `skip_compacting` 属性；
- `G1DetermineCompactionQueueClosure::should_compact()` 对 Humongous 与 pinned Region 一律返回 false；
- `do_heap_region()` 用首 Region 的对象头在 mark bitmap 中是否被标记来判断整组存活；如果死亡，`free_empty_humongous_region(hr)` 调 `free_humongous_region()` + `set_free()`，并把该 Region 加入 compaction queue 作为可用的目标空间；如果存活，置 `set_has_humongous()`。

因此普通 Full GC（非 maximal compaction）**不会移动存活的 Humongous 对象**：它们要么整组被释放，要么原地保留。这也让 Full GC 不必为一个大数组付出复制成本。

#### Maximal Compaction Moves Non-Pinned Humongous

只有在分配失败路径的 `satisfy_failed_allocation()` 里，普通 Full GC 仍无法满足分配、第二次传入 `maximal_compaction = true` 时，存活且非 pinned 的 Humongous 才可能被搬移。调用点 `phase2_prepare_compaction()` 的前置条件是 `scope()->do_maximal_compaction() && has_humongous() && serial_compaction_point()->has_regions()`，三者同时为真才会进入 `phase2d_prepare_humongous_compaction()`：

```cpp
// src/hotspot/share/gc/g1/g1FullCollector.cpp（JDK 25 摘录，节选）
void G1FullCollector::phase2d_prepare_humongous_compaction() {
  G1FullGCCompactionPoint* serial_cp = serial_compaction_point();
  assert(serial_cp->has_regions(), "Sanity!");

  uint last_serial_target = serial_cp->current_region()->hrm_index();
  uint region_index = last_serial_target + 1;
  uint max_num_regions = _heap->max_num_regions();

  G1FullGCCompactionPoint* humongous_cp = humongous_compaction_point();

  while (region_index < max_num_regions) {
    G1HeapRegion* hr = _heap->region_at_or_null(region_index);

    if (hr == nullptr) {
      region_index++;
      continue;
    } else if (hr->is_starts_humongous()) {
      size_t obj_size = cast_to_oop(hr->bottom())->size();
      uint num_regions = (uint)G1CollectedHeap::humongous_obj_size_in_regions(obj_size);
      // Even during last-ditch compaction we should not move pinned humongous objects.
      if (!hr->has_pinned_objects()) {
        humongous_cp->forward_humongous(hr);
      }
      region_index += num_regions; // Advance over all humongous regions.
      continue;
    } else if (is_compaction_target(region_index)) {
      assert(!hr->has_pinned_objects(), "pinned regions should not be compaction targets");
      humongous_cp->add(hr);
    }
    region_index++;
  }
}
```

读这段代码要注意三点：

1. 只扫描串行压缩点当前 Region 之后的区域：前面已经排满的串行目标没有空闲空间，只有后半段剩下的空闲 Region 才可能拼成连续区间。
2. `forward_humongous()` 内部会调用 `find_contiguous_before()` 找 `num_regions` 个连续目标 Region；找不到就**直接返回**，对象原地不动。因此即使是非 pinned 的 Humongous，在碎片化到凑不出连续目标时也不会被搬移。
3. `is_compaction_target(region_index)` 为真的空闲 Region 被 `humongous_cp->add(hr)` 收进 Humongous 专用压缩点，作为后续 Humongous 的落点候选。

在 Phase 4，`G1FullGCCompactTask::humongous_compaction()` 依次处理 `collector()->humongous_compaction_regions()`（里面存的是被转发过的源首 Region）：

1. `compact_humongous_obj(src_hr)` 把源对象复制到目标 Region，并在目标上重新调用 `set_humongous_metadata(dest_hr, num_regions, size, false)`；
2. `free_non_overlapping_regions(src_start, dest_start, num_regions)` 从源区间里挑出未被目标区间覆盖的 Region 逐个释放：若目标在源之前，释放的就是 `dest_end + 1 .. src_end` 这段源尾部；
3. 有 pinned 对象的 Humongous 不进入 `forward_humongous()`，保持原地不动。

Phase 5 的 `G1FullGCResetMetadataTask` 对每个 Region 执行 `reset_region_metadata()`：

```cpp
// src/hotspot/share/gc/g1/g1FullGCResetMetadataTask.cpp（JDK 25 摘录，节选）
void reset_region_metadata(G1HeapRegion* hr) {
  hr->rem_set()->clear();       // 清 code roots、卡片表，并把状态设回 Untracked
  hr->clear_cardtable();
}

bool do_heap_region(G1HeapRegion* hr) {
  if (!hr->is_humongous()) {
    hr->uninstall_cset_group(); // Humongous 的候选组在 clear_humongous 时才卸载
  }
  ...
  reset_region_metadata(hr);
  return false;
}
```

注意 Full GC 结束后，存活的 Humongous 的 RSet 状态会回到 `Untracked`；下一轮并发周期 Remark 时，`update_humongous_before_rebuild()` 会把它重新置为 `Updating` 并重建，重建完成后回到 `Complete`。也就是说，**Full GC 后的一小段时间里，Humongous 不能做 Eager Reclaim**，直到下一轮 RSet 重建完成；这是“Full GC 把所有 RSet 都拆了重建”的正常代价，不是 bug。

## Observability and Tuning

### Logs and JFR

```bash
# 基础：每轮 GC 的 Humongous Region 数量变化
-Xlog:gc+heap=info

# 详细：候选判断、RSet 占用、Eager Reclaim 与 Remark 空回收
-Xlog:gc+humongous=debug,gc+region=trace,gc+phases=debug

# 只看 RSet 重建与 Humongous 跟踪状态
-Xlog:gc+remset+tracking=trace
```

| 日志 / 事件 | 能看到什么 |
| :-- | :-- |
| `gc+heap=info` | `Humongous regions: a->b`；`gc+heap=trace` 追加 Used / Waste |
| `gc+region=trace` | `ALLOC` / `EAGER-RECLAIM` / `MARK-RECLAIM` / `POST-COMPACTION`，能区分三条回收路径 |
| `gc+humongous=debug` | 候选判断（RSet 是否超阈值）、Eager Reclaim 的 `Humongous Total / Candidates / Reclaimed` |
| `gc+phases=debug` | Young/Mixed 的 `EagerlyReclaimHumongousObjects` 子阶段耗时 |
| `gc+remset+tracking=trace` | 重建时 Humongous 的 `Tracking / Updating / Complete / Untracked` 状态迁移 |
| JFR `jdk.G1HeapRegionTypeChange` | 单个 Region 从 `StartsHumongous` / `ContinuesHumongous` 变为 `Free` 的事件与时间点 |
| JFR `jdk.G1EvacuationYoungStatistics` / `OldStatistics` | 与 Eager Reclaim 同轮发生的 Evacuation 统计 |

### Knobs

| 参数 | JDK 25 默认 | 作用 | 备注 |
| :-- | :-- | :-- | :-- |
| `G1HeapRegionSize` | 由堆大小启发式 | 决定 `GrainBytes` 与 Humongous 阈值 | 调大 Region 会提高阈值，但单个 Humongous 占用也更大 |
| `G1EagerReclaimRemSetThreshold` | 0（EXPERIMENTAL），默认经 ergonomics 设为 `G1RemSetArrayOfCardsEntries` | 允许参与 Eager Reclaim 的最大 RSet 占用 | 调大能覆盖更多“入边多但已死”的对象，但候选失败率与扫描成本也上升 |
| `G1HeapWastePercent` | 5 | 重建后候选剪枝的可接受浪费比例 | 越大越倾向多保留候选，Mixed 轮数可能增加 |
| `G1VerifyHeapRegionCodeRoots` | false（DIAGNOSTIC） | 校验 code root 是否登记在目标 Region | 与 Humongous 无直接关系，但验证 Humongous 所在 Region 时也会用到 |

JDK 25 中**没有** `G1EagerReclaimHumongousObjects` 开关：Eager Reclaim 是内建行为，是否提名由上述候选条件与阈值决定，不能用一个布尔 flag 全局关闭。

### Practical Guidance

1. **反复创建大 `byte[]` 是 Eager Reclaim 的最佳场景**：`byte[]` / `int[]` 等都是 `typeArray`，RSet 通常很小；只要没有大量跨 Region 引用，Young GC 就能提前释放整组 Region，不需要等并发周期。
2. **大 `Object[]` 不要期待 Eager Reclaim**：它不是 `typeArray`，只能走 Remark 空回收或 Full GC；如果堆里大量存活 `Object[]`，应优先从对象生命周期或数据结构设计上减少 Humongous 分配。
3. **RSet 占用高时先看阈值而不是关功能**：`G1EagerReclaimRemSetThreshold` 的 ergonomics 默认值由 CardSet 数组容量决定；如果 `gc+humongous=debug` 反复打印 RSet 超阈值，说明这些 Humongous 不是“明显已死”，Eager Reclaim 本来就不该选它们。强行调大阈值只会把成本转成候选扫描。
4. **Full GC 后 Humongous 回收不理想**：先确认 Full GC 是普通模式还是 maximal 模式；普通模式不移动活的 Humongous，也不搬移 pinned 对象。若堆里连续空间不足导致反复 Full GC，优先减少同时存活的大对象，而不是依赖 `G1HeapRegionSize` 硬调。
5. **和 Mixed GC 的关系**：Mixed GC 的 CSet 只包含 Old 候选，Humongous 不在 CSet 候选组中；Mixed 对 Humongous 的影响只发生在 Evacuation 前后的 Eager Reclaim 阶段。不要把 `Humongous regions` 下降误认为 Mixed 直接回收了 Humongous，具体路径看 `gc+region=trace`。

## Links

- [G1 枢纽页](/docs/CS/Java/JDK/JVM/GC/G1.md)
- [G1 RSet](/docs/CS/Java/JDK/JVM/GC/G1/RSet.md)
- [G1 CardSet Memory](/docs/CS/Java/JDK/JVM/GC/G1/CardSetMemory.md)
- [G1 Concurrent Marking](/docs/CS/Java/JDK/JVM/GC/G1/ConcurrentMarking.md)
- [G1 Full GC](/docs/CS/Java/JDK/JVM/GC/G1/FullGC.md)
- [G1 Diagnostics](/docs/CS/Java/JDK/JVM/GC/G1/Diagnostics.md)

## References

1. [OpenJDK G1 源码（JDK 25）](https://github.com/openjdk/jdk/tree/jdk-25-ga/src/hotspot/share/gc/g1)
2. [JEP 423: Region Pinning for G1](https://openjdk.org/jeps/423)
3. [OpenJDK JFR Metadata（JDK 25）](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/hotspot/share/jfr/metadata/metadata.xml)
4. [Oracle HotSpot Virtual Machine Garbage Collection Tuning Guide - G1](https://docs.oracle.com/en/java/javase/11/gctuning/garbage-first-garbage-collector.html)
