## Introduction

Evacuation 是 G1 暂停的核心赌注：把 CSet 里的存活对象复制到空闲 Region，只要复制成功，原 Region 整块释放。这个赌注可能输在两种情况上：一是目标空间不够，PLAB 或直接分配拿不到内存；二是 JEP 423 引入的 JNI Critical 固定（pin）导致 `typeArray` 根本不能搬。此时 G1 不会把整轮暂停作废，也不会简单地把失败 Region 原样放回——它采用 **region-level evacuation failure**：失败对象用 `forward-to-self` 留在原址，暂停后按 Region 修复引用、清除自转发标记、清死区，再决定这个 Region 是进入 retained 候选，还是降级为普通 Old。

JDK 25 的实现要点和早期版本有一个关键差别：**没有一个全局的 `_evacuation_failed` 布尔量**，而是每个 `G1YoungCollector` 持有一个 `G1EvacFailureRegions`，用位图记录哪些 Region 发生了哪种失败。一个 Region 里可能只有部分对象失败（其余对象已经搬走），也可能同一 Region 同时出现“分配失败”和“pinned”两种原因；后面的恢复以 Region 为单位，而不是“整区所有对象都没动”。

先把三句话记住：

1. **失败不是自动 Full GC**。G1 在当前暂停内就地恢复失败对象；后续是否 Full GC，取决于堆空间是否还能满足分配或并发周期是否无法推进，而不是“只要出现 Evacuation Failure 就升级 Full GC”。JDK 25 甚至没有名为 evacuation failure 的 GC cause。
2. **失败 Region 是部分搬出的**。成功复制的对象已经在 Survivor / Old，留在原 Region 的只是 `forward-to-self` 的对象与被 zap 的死区；所以“pinned Region 全部对象留在原地”是不准确的说法。
3. **retained 不是永久保留**。失败 Region 的剩余活对象字节低于 Region 容量的一定比例时，才会进入 retained 候选，让下一次 Evacuation 再尝试；pinned Region 连续几次仍无法回收后会被降级为普通 Old。

<div style="text-align: center;">

![Evacuation Failure 全流程](./img/g1-evac-failure-flow-sketch.svg)

</div>

<p style="text-align: center;">图 1. Evacuation Failure 全流程：上方是 Pre-Evacuate、转移与失败、Cleanup 1、Cleanup 2 的时间线；下方是一个失败 Region 从“部分搬出 + 自转发”到“去自转发 + 填死区”的对象形态变化。</p>

本文聚焦失败路径与 Region 级恢复。Evacuation 的正常复制、PLAB 与转发基础见 [Evacuation](/docs/CS/Java/JDK/JVM/GC/G1/Evacuation.md)；JNI pin 的屏障侧语义见 [Barrier](/docs/CS/Java/JDK/JVM/GC/G1/Barrier.md)。

## Two Causes and Region-Level Bookkeeping

### G1EvacFailureRegions

`G1EvacFailureRegions` 的生命周期绑定一次 young/mixed collection：`G1YoungCollector` 构造时创建，`pre_collection()` 初始化，`post_collection()` 释放。它只保存 Region 索引，不保存对象：

```cpp
// src/hotspot/share/gc/g1/g1EvacFailureRegions.hpp（JDK 25 摘录，节选）
class G1EvacFailureRegions {
  CHeapBitMap _regions_evac_failed;
  CHeapBitMap _regions_pinned;
  CHeapBitMap _regions_alloc_failed;
  uint* _evac_failed_regions;
  volatile uint _num_regions_evac_failed;

public:
  void pre_collection(uint max_regions);
  void post_collection();
  bool contains(uint region_idx) const;
  void par_iterate(G1HeapRegionClosure* closure,
                   G1HeapRegionClaimer* hrclaimer,
                   uint worker_id) const;
  inline uint num_regions_evac_failed() const;
  inline bool record(uint worker_id, uint region_idx, bool cause_pinned);
};
```

三张位图分别表示：

- `_regions_evac_failed`：这个 Region 至少有一个对象走失败路径；
- `_regions_pinned`：失败原因包含 pinned（由转移任务开头的预登记，或某个 pinned `typeArray` 在复制时触发）；
- `_regions_alloc_failed`：失败原因包含分配失败（PLAB / old 直接分配都拿不到空间）。

源码注释给出的不变式是 `num_pinned + num_alloc_failed >= num_evac_failed`：一个 Region 可能因为多个对象分别遇到不同原因，同时出现在 pinned 与 alloc_failed 两张位图里；也可能先由预登记标成 pinned，后来又在搬其他对象时发生分配失败。**pinned Region 集合与 failed Region 集合是子集关系**：`record()` 只有 `_regions_evac_failed` 置位成功才会把 Region 加入失败数组，因此所有被标记 pinned 的 Region 一定也在 failed 数组里。阅读日志时要把“失败 Region 总数”与“pinned Region 数 / 分配失败 Region 数”分开看，不能直接把两个原因数相加当作失败 Region 数。

### Recording Is Idempotent per Region

`record()` 是唯一写入失败位图的入口，它要保证“同一 Region 多个对象失败只记账一次”：

```cpp
// src/hotspot/share/gc/g1/g1EvacFailureRegions.inline.hpp（JDK 25 摘录）
bool G1EvacFailureRegions::record(uint worker_id, uint region_idx, bool cause_pinned) {
  bool success = _regions_evac_failed.par_set_bit(region_idx,
                                                  memory_order_relaxed);
  if (success) {
    size_t offset = Atomic::fetch_then_add(&_num_regions_evac_failed, 1u);
    _evac_failed_regions[offset] = region_idx;

    G1CollectedHeap* g1h = G1CollectedHeap::heap();
    G1HeapRegion* hr = g1h->region_at(region_idx);
    hr->note_evacuation_failure();
  }

  if (cause_pinned) {
    if (_regions_pinned.par_set_bit(region_idx, memory_order_relaxed)) {
      G1GCPhaseTimes* p = G1CollectedHeap::heap()->phase_times();
      p->record_or_add_thread_work_item(G1GCPhaseTimes::RestoreEvacuationFailedRegions,
                                        worker_id,
                                        1,
                                        G1GCPhaseTimes::RestoreEvacFailureRegionsPinnedNum);
    }
  } else {
    if (_regions_alloc_failed.par_set_bit(region_idx, memory_order_relaxed)) {
      G1GCPhaseTimes* p = G1CollectedHeap::heap()->phase_times();
      p->record_or_add_thread_work_item(G1GCPhaseTimes::RestoreEvacuationFailedRegions,
                                        worker_id,
                                        1,
                                        G1GCPhaseTimes::RestoreEvacFailureRegionsAllocFailedNum);
    }
  }
  return success;
}
```

注意它按“Region”和“原因”分别做幂等：

- `success`（对应 `_regions_evac_failed` 的 bit）控制失败 Region 记账：第一次把该 Region 放进 `_evac_failed_regions` 数组，并调用 `note_evacuation_failure()` 清空该 Region 的 `_garbage_bytes` 与 `_incoming_refs`，为后续 cleanup 的再统计做准备。同一个 Region 之后不管是 pinned 还是 alloc 失败，都不会再进数组一次，也不会再次调用 `note_evacuation_failure()`。
- `cause_pinned` / 非 pinned 分支控制原因计数：同一个 Region 有 10 个对象因 pinned 失败，只在第一次 `_regions_pinned.par_set_bit()` 成功时把 pinned 计数加 1；第二个对象再记录 pinned 时 bit 已置位，不再重复计数。
- 两个原因位图互相独立：同一 Region 可以先以 pinned 记一次，再以 alloc 记一次；此时 `success` 第二次为 false（不再进数组），但 alloc 的 `par_set_bit()` 成功，分配失败计数加 1。
- `has_regions_evac_pinned()` / `has_regions_alloc_failed()` 并不去扫描这两张原因位图，而是读取 `RestoreEvacuationFailedRegions` 阶段里对应工作项的计数；`num_regions_evac_failed()` 才是读取 `_num_regions_evac_failed`。这也说明：日志里的 `Pinned Regions` 数统计的是“首次出现 pinned 原因的 Region 数”，不是 pinned 对象数。

`par_iterate()` 只遍历 `_evac_failed_regions` 数组，而不是扫描整张位图，所以 cleanup 任务的并行粒度是“失败 Region 数”，不是 Region 总数。`post_collection()` 会把三张位图 `resize(0)` 并释放数组，提醒我们它不能跨 GC 使用；下一轮 young GC 的 `G1YoungCollector` 会有一份全新的失败记录。

### Pinned Regions Are Registered Eagerly

pinned 失败有一个与“等到复制时才失败”不同的入口：**在转移开始前，把所有带 pinned 对象的 CSet Region 预先登记为失败 Region**。这样做的原因是：pinned 对象由 native 代码持有引用（JNI Critical），可能没有任何 Java 引用路径能遍历到它；如果只等 `G1ParCopyClosure` 在处理 Java 引用时才发现 `typeArray` 被 pin，可能永远发现不了。只要 Region 里存在 pinned 对象，整个 Region 就必须按失败 Region 处理，否则 cleanup 会把它当普通 Region 释放掉。

先看 pin 的来源。JNI Critical 的入口在 `prims/jni.cpp`：

- `GetPrimitiveArrayCritical()` 直接对 `typeArray` 调用 `Universe::heap()->pin_object(thread, a())`；
- `GetStringCritical()` 在非 latin1 字符串上 pin 底层 `byte[]` / `char[]` 的 value 数组；latin1 字符串会复制成 UTF16 缓冲区，不 pin；
- `ReleasePrimitiveArrayCritical()` 与 `ReleaseStringCritical()` 对应调用 `unpin_object()`。

G1 的 `pin_object()` / `unpin_object()` 并不立刻原子修改 Region 的计数，而是先记到当前 Java 线程的 `G1RegionPinCache`：

```cpp
// src/hotspot/share/gc/g1/g1CollectedHeap.inline.hpp（JDK 25 摘录）
inline void G1CollectedHeap::pin_object(JavaThread* thread, oop obj) {
  assert(obj != nullptr, "obj must not be null");
  assert(!is_stw_gc_active(), "must not pin objects during a GC pause");
  assert(obj->is_typeArray(), "must be typeArray");

  uint obj_region_idx = heap_region_containing(obj)->hrm_index();
  G1ThreadLocalData::pin_count_cache(thread).inc_count(obj_region_idx);
}
```

`G1RegionPinCache` 缓存“当前 Region + 计数”，`inc_count()` 在同一 Region 上只递增本地计数，切到不同 Region 时通过 `flush_and_set()` 把旧计数加到 `region_at(_region_idx)->add_pinned_object_count(_count)` 上，再重置到新 Region；`unpin_object()` 对称调用 `dec_count()`。这样同一线程连续 pin / unpin 同一 Region 时不需要每次原子改 Region 计数，只有当 Region 切换或 flush 时才写回。

真正的“把线程缓存汇总成 Region 计数”发生在 Pre-Evacuate 阶段：`G1PreEvacuateCollectionSetBatchTask::JavaThreadRetireTLABAndFlushLogs` 对每个 JavaThread 调用 `G1ThreadLocalData::pin_count_cache(thread).flush()`；`NonJavaThreadFlushLogs` 则断言非 Java 线程的 pin cache count 为 0（非 Java 线程不能持有 JNI Critical 引用）。此后 Region 的 `has_pinned_objects()` 就等价于“这个 Region 至少有一个未释放的 JNI Critical 对象”。另外，`G1CollectedHeap::flush_region_pin_cache()` 也会遍历所有 JavaThread 做同样的事，并在 Full GC 开始前调用。

接着，`G1PrepareEvacuationTask` 的 `G1PrepareRegionsClosure` 遍历所有 Region，调用 `register_region_with_region_attr()` / `register_old_region_with_region_attr()` 重建 region attribute table；后者写入如下：

```cpp
// src/hotspot/share/gc/g1/g1CollectedHeap.inline.hpp（JDK 25 摘录）
void G1CollectedHeap::register_region_with_region_attr(G1HeapRegion* r) {
  _region_attr.set_remset_is_tracked(r->hrm_index(), r->rem_set()->is_tracked());
  _region_attr.set_is_pinned(r->hrm_index(), r->has_pinned_objects());
}
```

```cpp
// src/hotspot/share/gc/g1/g1YoungCollector.cpp（JDK 25 摘录，节选）
class G1PrepareRegionsClosure : public G1HeapRegionClosure {
public:
  virtual bool do_heap_region(G1HeapRegion* hr) {
    // First prepare the region for scanning
    _g1h->rem_set()->prepare_region_for_scan(hr);

    sample_card_set_size(hr);

    // Now check if region is a humongous candidate
    if (!hr->is_starts_humongous()) {
      _g1h->register_region_with_region_attr(hr);
      return false;
    }
    // ... Humongous 候选判断与注册
  }
};
```

于是后续 worker 在 `do_copy_to_survivor_space()` 里可以直接用 `region_attr.is_pinned()` 判断“这个源 Region 被 pin 了”。

最后，转移任务启动时，`G1EvacuateRegionsBaseTask::work()` 用一次 CAS 保证每个转移任务只有一个 worker 去遍历 CSet 增量并登记 pinned Region：

```cpp
// src/hotspot/share/gc/g1/g1YoungCollector.cpp（JDK 25 摘录，节选）
void G1EvacuateRegionsBaseTask::work(uint worker_id) {
  start_work(worker_id);

  {
    ResourceMark rm;

    G1ParScanThreadState* pss = _per_thread_states->state_for_worker(worker_id);
    pss->set_ref_discoverer(_g1h->ref_processor_stw());

    if (!Atomic::cmpxchg(&_pinned_regions_recorded, false, true)) {
      record_pinned_regions(pss, worker_id);
    }
    scan_roots(pss, worker_id);
    evacuate_live_objects(pss, worker_id);
  }

  end_work(worker_id);
}

void G1EvacuateRegionsBaseTask::record_pinned_regions(G1ParScanThreadState* pss,
                                                      uint worker_id) {
  class RecordPinnedRegionClosure : public G1HeapRegionClosure {
    G1ParScanThreadState* _pss;
    uint _worker_id;

  public:
    RecordPinnedRegionClosure(G1ParScanThreadState* pss, uint worker_id) :
      _pss(pss), _worker_id(worker_id) { }

    bool do_heap_region(G1HeapRegion* r) {
      if (r->has_pinned_objects()) {
        _pss->record_evacuation_failed_region(r, _worker_id, true /* cause_pinned */);
      }
      return false;
    }
  } cl(pss, worker_id);

  _g1h->collection_set_iterate_increment_from(&cl, worker_id);
}
```

也就是说，**pinned 失败记录先于根扫描和对象复制发生**。即使本轮没有任何 Java 引用走到那个 pinned `typeArray`，该 Region 也会出现在 `_evac_failure_regions` 里；这也是为什么 `has_pinned_objects()` 的 Region 在 `Evacuation Failure: Pinned` 日志里可能出现，而你用 Java 引用遍历却找不到原因——native 代码手里的 JNI Critical 引用才是保活来源。

## Entering the Failure Path

### Allocation Failure

正常复制路径在 `G1ParScanThreadState::do_copy_to_survivor_space()` 中最先检查“pinned + typeArray”，然后才尝试 PLAB 快速分配与慢路径：

```cpp
// src/hotspot/share/gc/g1/g1ParScanThreadState.cpp（JDK 25 摘录，节选）
oop G1ParScanThreadState::do_copy_to_survivor_space(G1HeapRegionAttr const region_attr,
                                                    oop const old,
                                                    markWord const old_mark) {
  assert(!old_mark.is_forwarded(), "precondition");
  Klass* klass = UseCompactObjectHeaders
      ? old_mark.klass()
      : old->klass();

  const size_t word_sz = old->size_given_klass(klass);

  // JNI only allows pinning of typeArrays, so we only need to keep those in place.
  if (region_attr.is_pinned() && klass->is_typeArray_klass()) {
    return handle_evacuation_failure_par(old, old_mark, klass, region_attr,
                                         word_sz, true /* cause_pinned */);
  }

  uint age = 0;
  G1HeapRegionAttr dest_attr = next_region_attr(region_attr, old_mark, age);
  G1HeapRegion* const from_region = _g1h->heap_region_containing(old);
  uint node_index = from_region->node_index();

  HeapWord* obj_ptr = _plab_allocator->plab_allocate(dest_attr, word_sz, node_index);
  if (obj_ptr == nullptr) {
    obj_ptr = allocate_copy_slow(&dest_attr, klass, word_sz, age, node_index);
    if (obj_ptr == nullptr) {
      // This will either forward-to-self, or detect that someone else has
      // installed a forwarding pointer.
      return handle_evacuation_failure_par(old, old_mark, klass, region_attr,
                                           word_sz, false /* cause_pinned */);
    }
  }

  // 测试构建中的分配失败注入：在分配成功后 undo_allocation 再走失败路径
  if (inject_allocation_failure(from_region->hrm_index())) {
    undo_allocation(dest_attr, obj_ptr, word_sz, node_index);
    return handle_evacuation_failure_par(old, old_mark, klass, region_attr,
                                         word_sz, false /* cause_pinned */);
  }
  // ... 复制对象、写转发指针、返回新地址
}
```

三条分支的语义不同：

- **pinned typeArray 在分配之前就失败**：只要源 Region 是 pinned 且对象是 `typeArray`，根本不尝试 PLAB 或 old 分配，直接按 `cause_pinned` 失败。因为 JNI Critical 要求返回给 native 代码的数组地址在整个 critical section 内不变，复制到任何目标 Region 都违反 JEP 423 的语义。注意这里只对 `klass->is_typeArray_klass()` 生效；同一个 pinned Region 里的普通对象仍会照常尝试 PLAB 与慢分配，能搬走就搬走。
- **非 pinned 对象分配失败**：走 `allocate_copy_slow()`，它先尝试直接分配或新 PLAB；如果年轻代目标满了，再尝试晋升到 old 区（`allocate_in_next_plab()`）；如果年轻代 PLAB refill 失败，会把 `_tenuring_threshold` 置 0，避免后续对象继续挤年轻代；如果 old 也失败，置 `_old_gen_is_full` 并返回 null，随后按 `cause_alloc_failed` 进入失败路径。
- **测试注入**：`#if ALLOCATION_FAILURE_INJECTOR` 下的 `inject_allocation_failure(region_idx)` 只在测试构建里生效；它故意在分配成功后调用 `undo_allocation()` 再走失败路径，顺便覆盖回滚逻辑，不是产品默认行为。不要把它当作可调优参数。

`allocate_copy_slow()` 的失败只代表“这一次复制没有目标空间”，不代表 G1 立即触发 Full GC。这个失败会被记入 `G1EvacFailureRegions`，然后当前暂停继续把能搬的对象搬完；失败对象本身用 `forward-to-self` 留在原 Region。

### Pinned TypeArray

pinned 分支的判定条件是 `region_attr.is_pinned() && klass->is_typeArray_klass()`。为什么不是“这个对象被 pin”而是“Region 被 pin”？因为 `G1HeapRegionAttr` 的 pinned 位是 Region 粒度的：一个 Region 只要有一个 pinned 对象，整个 Region 就被标为 pinned；但实际不能搬的只是其中的 `typeArray`。对于同 Region 的普通对象，`region_attr.is_pinned()` 为真并不妨碍它们复制——它们不是 `typeArray`，不会走 pinned 失败分支，可以正常 PLAB 分配。这也是“pinned Region 只被部分搬空”的来源：直到 Region 里只剩 pinned 的 `typeArray` 和其他没来得及搬的对象，Region 才会以失败 Region 的身份进入 retained 流程。

还有一个容易误读的点：`record_pinned_regions()` 会把所有 pinned Region 预先记成失败 Region，但并不是说这个 Region 的所有对象都会走 `handle_evacuation_failure_par()`。预登记的作用是“保证 Region 不会被当普通 CSet Region 释放”；真正有多少对象自转发，取决于复制时有多少 `typeArray` 走到 pinned 分支、以及有多少对象遇到分配失败。

### Self-Forward: Winner and Losers

失败对象不是“不处理”，而是通过 mark word 上的 **self-forward** 把自己标成“已转发到自己”。`handle_evacuation_failure_par()` 是竞争与记账的核心：

```cpp
// src/hotspot/share/gc/g1/g1ParScanThreadState.cpp（JDK 25 摘录）
oop G1ParScanThreadState::handle_evacuation_failure_par(oop old, markWord m, Klass* klass,
                                                        G1HeapRegionAttr attr, size_t word_sz,
                                                        bool cause_pinned) {
  assert(_g1h->is_in_cset(old), "Object " PTR_FORMAT " should be in the CSet", p2i(old));

  oop forward_ptr = old->forward_to_self_atomic(m, memory_order_relaxed);
  if (forward_ptr == nullptr) {
    // Forward-to-self succeeded. We are the "owner" of the object.
    G1HeapRegion* r = _g1h->heap_region_containing(old);

    record_evacuation_failed_region(r, _worker_id, cause_pinned);

    // Mark the failing object in the marking bitmap and later use the bitmap to handle
    // evacuation failure recovery.
    _g1h->mark_evac_failure_object(_worker_id, old, word_sz);

    _evacuation_failed_info.register_copy_failure(word_sz);

    {
      // For iterating objects that failed evacuation currently we can reuse the
      // existing closure to scan evacuated objects; since we are iterating from a
      // collection set region (i.e. never a Survivor region), we always need to
      // gather cards for this case.
      G1SkipCardEnqueueSetter x(&_scanner, false /* skip_card_enqueue */);
      do_iterate_object(old, old, klass, attr, attr, m.age());
    }

    return old;
  } else {
    // Forward-to-self failed. Either someone else managed to allocate
    // space for this object (old != forward_ptr) or they beat us in
    // self-forwarding it (old == forward_ptr).
    assert(old == forward_ptr || !_g1h->is_in_cset(forward_ptr),
           "Object " PTR_FORMAT " forwarded to: " PTR_FORMAT " "
           "should not be in the CSet",
           p2i(old), p2i(forward_ptr));
    return forward_ptr;
  }
}
```

这里有几个要点：

- **`forward_to_self_atomic()` 是 CAS 竞争点**。多个 worker 可能同时看到同一个未转发对象（比如根引用和对象字段同时指向它）；只有赢得 CAS 的线程负责 `record()`、在 mark bitmap 上打标记、登记 `_evacuation_failed_info`、扫描对象。输掉的线程直接沿着 `forward_ptr` 返回；如果 `forward_ptr` 指向别的 Region，说明另一个线程已经成功复制，它拿到的是新地址；如果 `forward_ptr` 就是 `old` 本身，说明赢家把它留在原地，它拿到的是旧地址。
- **self-forward 与普通 forwarding 的区别**：普通 forwarding 把 mark word 改成“新地址 + forwarding 位”，self-forward 把 mark word 改成“自己 + forwarding 位”。对 mutator 和其他 worker 来说，看到一个 self-forward 的对象不需要再尝试复制；对 cleanup 来说，`is_self_forwarded()` 是识别“失败对象”的标记，需要先调用 `unset_self_forwarded()` 恢复对象头，再把对象当作旧 Region 里的普通活对象处理。
- **`mark_evac_failure_object()` 把对象记进 mark bitmap**：这里的 bitmap 就是并发标记使用的 `G1CMBitMap`（本轮 CSet 中 Old Region 的旧标记已先清掉），失败对象在 bitmap 中有一个 bit，后续 cleanup 通过“`get_next_marked_addr()` 找下一个 marked 地址，再读对象自身 `obj->size()` 跳到下一个对象”来遍历失败 Region。bitmap 负责快速定位对象起点，mark word 的 self-forward 位负责告诉并发线程“不要搬”；两套信息在 `RestoreEvacFailureRegionsTask` 里汇合：先由 bitmap 找到对象，再断言 `is_self_forwarded()` 并清除。
- **扫描失败对象**：赢家调用 `do_iterate_object(old, old, klass, attr, attr, m.age())`，并用 `G1SkipCardEnqueueSetter x(&_scanner, false)` 强制不跳过卡片入队。这些引用如果指向 CSet 里的对象，会像普通扫描一样被 push 到队列；如果指向 CSet 外，会走 `G1ScanEvacuatedObjClosure` / `G1ParScanThreadState::write_ref_field_post()`，把“源对象所在 Card 到目标对象”的关系用 `_rdc_local_qset` 记录起来。源码把这个额外入队的卡计入 `evac_failure_enqueued_cards`，在 `MergePSS` 里显示为 `Evac Fail Extra Cards`。

为什么需要 `raw mark` 和额外卡表记录？因为失败 Region 不会立即释放，它可能被保留为 retained 候选，也可能降级为普通 Old。如果它进入 Old，外部对象指向它的引用必须能在后续被 RSet 跟踪；在 GC 暂停中，普通写后屏障会认为“GC 正在进行”而不入队，所以需要 `_rdc_local_qset` 与 `write_ref_field_post` 显式登记，等 cleanup 2 再决定哪些卡要重新标脏。

## Post-Evacuation Recovery

失败路径不是“记一笔就完了”。G1 在 evacuation 之后还要经过 `post_evacuate_cleanup_1()`、`post_evacuate_cleanup_2()` 和 `_evac_failure_regions.post_collection()` 三个阶段，把失败 Region 恢复成 mutator 可以正常访问、并发标记可以正常处理的形态。

### Cleanup 1: Unset Self-Forward and Zap Gaps

Cleanup 1 里有几个与失败相关的任务：

- `MergePssTask` 调用 `G1ParScanThreadStateSet::flush_stats()`：逐个 worker 调用 `flush_stats()`，把 `_rdc_local_qset` flush 成 `_rdc_buffers[worker]`，记录 `Evac Fail Extra Cards`（即 `evac_failure_enqueued_cards()`），最后把 `rdcqs()` 里的缓冲合并进 DCQS。`_rdc_buffers` 供 cleanup 2 的 `RedirtyLoggedCardsTask` 重新标脏。
- `RecalculateUsedTask` 在 `evacuation_failed()` 为真时调用 `G1CollectedHeap::update_used_after_gc(true)`；后者不依赖增量累加的 `_bytes_used_during_gc`，而是重新遍历 Region 计算已用字节。因为失败 Region 里“成功复制的对象已经不在原 Region，但原地址还留着转发指针 / 死对象”，增量记账会偏大或偏小。
- `G1ClearCardTableTask`（阶段名 `ClearCardTable`）清空本轮处理的卡表区域，为后续 re-dirty 做准备。
- `RestoreEvacFailureRegionsTask`（阶段日志名为 `RemoveSelfForwards`）是失败 Region 修复的主体。

`RestoreEvacFailureRegionsTask` 对每个失败 Region 分 chunk 处理，每个 chunk 从 mark bitmap 读“下一个被标记的对象地址”，而不是从 Region bottom 线性扫描所有对象：

```cpp
// src/hotspot/share/gc/g1/g1YoungGCPostEvacuateTasks.cpp（JDK 25 摘录，节选）
void RestoreEvacFailureRegionsTask::process_chunk(uint worker_id, uint chunk_idx) {
  PhaseTimesStat stat(_g1h->phase_times(), worker_id);

  G1CMBitMap* bitmap = _cm->mark_bitmap();
  const uint region_idx = _evac_failure_regions->get_region_idx(chunk_idx / _num_chunks_per_region);
  G1HeapRegion* hr = _g1h->region_at(region_idx);

  HeapWord* hr_bottom = hr->bottom();
  HeapWord* hr_top = hr->top();
  HeapWord* chunk_start = hr_bottom + (chunk_idx % _num_chunks_per_region) * _chunk_size;

  if (chunk_start >= hr_top) {
    return;
  }

  HeapWord* chunk_end = MIN2(chunk_start + _chunk_size, hr_top);
  HeapWord* first_marked_addr = bitmap->get_next_marked_addr(chunk_start, hr_top);

  size_t garbage_words = 0;

  if (chunk_start == hr_bottom) {
    // This is the bottom-most chunk in this region; zap [bottom, first_marked_addr).
    garbage_words += zap_dead_objects(hr, hr_bottom, first_marked_addr);
  }

  if (first_marked_addr >= chunk_end) {
    stat.register_empty_chunk();
    update_garbage_words_in_hr(hr, garbage_words);
    return;
  }

  HeapWord* obj_addr = first_marked_addr;
  do {
    assert(bitmap->is_marked(obj_addr), "inv");
    prefetch_obj(obj_addr);

    oop obj = cast_to_oop(obj_addr);
    const size_t obj_size = obj->size();
    HeapWord* const obj_end_addr = obj_addr + obj_size;

    {
      // Process marked object.
      assert(obj->is_self_forwarded(), "must be self-forwarded");
      obj->unset_self_forwarded();
      hr->update_bot_for_block(obj_addr, obj_end_addr);

      // Statistics
      num_marked_objs++;
      marked_words += obj_size;
    }

    // Use hr_top as the limit so that we zap dead ranges up to the next
    // marked obj or hr_top.
    HeapWord* next_marked_obj_addr = bitmap->get_next_marked_addr(obj_end_addr, hr_top);
    garbage_words += zap_dead_objects(hr, obj_end_addr, next_marked_obj_addr);
    obj_addr = next_marked_obj_addr;
  } while (obj_addr < chunk_end);

  stat.register_objects_count_and_size(num_marked_objs, marked_words);

  update_garbage_words_in_hr(hr, garbage_words);
}
```

（摘录省略了 `PhaseTimesStat` 统计类内部细节和若干断言；`num_marked_objs`、`marked_words` 的声明也略去。）

这段逻辑做了四件事：

1. **去掉 self-forward 标记**：`obj->unset_self_forwarded()` 把 mark word 恢复成普通对象头；不恢复的话，后续 mutator / GC 看到 mark word 还会以为对象处于转发状态。
2. **恢复 BOT**：`hr->update_bot_for_block(obj_addr, obj_end_addr)` 为每个活对象重建 block offset table，保证 Region 重新变得可解析。
3. **填死区**：对象之间、`[bottom, first_marked)`、最后一个对象到 `top` 的空白都用死对象（dead filler）填满。这样 Region 的 `[bottom, top)` 变成“活对象 + 死 filler”的连续对象序列；后续 `object_iterate()`、并发标记、Full GC 都能安全遍历。`zap_dead_objects()` 返回填掉的字数，由 `update_garbage_words_in_hr()` 累加到 Region 的 `garbage_bytes`，所以 `live_bytes()` 就是 `used() - garbage_bytes()`。
4. **跨 chunk 的边界处理**：`zap_dead_objects()` 使用 `hr_top` 作为上限，可能跨越 chunk 边界（例如最后一个活对象在 chunk A，下一个 marked 在 chunk B）；但每个 marked 对象只由第一个看到它的 chunk 处理，本 chunk 只累加自己负责的死区字数，最后通过 `update_garbage_words_in_hr()` 确定性汇入 Region。全部 chunk 完成后，Region 的 `garbage_bytes` 是完整值，而不是只算某个 chunk。

这一步之后，失败 Region 已经是一个语法上正常的 Old Region：对象头正常、BOT 正常、空白是死对象。但它还没有完成“账目”和“RSet 归属”的收尾。

### Process Failed Regions Before Freeing

Cleanup 2 的 `ProcessEvacuationFailedRegionsTask` 决定失败 Region 的 mark bitmap 怎么处理，这一步与并发标记的衔接最紧：

```cpp
// src/hotspot/share/gc/g1/g1YoungGCPostEvacuateTasks.cpp（JDK 25 摘录，节选）
class ProcessEvacuationFailedRegionsClosure : public G1HeapRegionClosure {
public:
  bool do_heap_region(G1HeapRegion* r) override {
    G1CollectedHeap* g1h = G1CollectedHeap::heap();
    G1ConcurrentMark* cm = g1h->concurrent_mark();

    HeapWord* top_at_mark_start = cm->top_at_mark_start(r);
    assert(top_at_mark_start == r->bottom(), "TAMS must not have been set for region %u", r->hrm_index());
    assert(cm->live_bytes(r->hrm_index()) == 0, "Marking live bytes must not be set for region %u", r->hrm_index());

    // Concurrent mark does not mark through regions that we retain (they are root
    // regions wrt to marking), so we must clear their mark data (tams, bitmap, ...)
    // set eagerly or during evacuation failure.
    bool clear_mark_data = !g1h->collector_state()->in_concurrent_start_gc() ||
                           g1h->policy()->should_retain_evac_failed_region(r);

    if (clear_mark_data) {
      g1h->clear_bitmap_for_region(r);
    } else {
      // This evacuation failed region is going to be marked through. Update mark data.
      cm->update_top_at_mark_start(r);
      cm->set_live_bytes(r->hrm_index(), r->live_bytes());
      assert(cm->mark_bitmap()->get_next_marked_addr(r->bottom(), cm->top_at_mark_start(r)) != cm->top_at_mark_start(r),
             "Marks must be on bitmap for region %u", r->hrm_index());
    }
    return false;
  }
};
```

分三种情况理解：

- **本轮不是 concurrent start（最普通的情况）**：没有正在进行的并发标记周期，失败 Region 的 mark bitmap 没有跨 GC 的语义，直接清掉即可。
- **本轮是 concurrent start，且 Region 要 retain**：retained Region 会作为并发标记的 root region，标记线程不会“穿过”它去重标记内部对象；既然不穿过，里面残留的 mark bit 就没有意义，反而会干扰下一次标记，所以也必须清掉。
- **本轮是 concurrent start，且 Region 不 retain**：该 Region 会作为普通 Old 留在老年代，并被纳入当前并发标记；保留失败对象的 mark bit，并把 TAMS 推到 `top`、live bytes 设为恢复后的值，标记线程从剩余的未标记对象继续，等价于“失败对象已经被标记过”。

这个分支也解释了为什么 `RestoreEvacFailureRegionsTask` 要在 `ProcessEvacuationFailedRegionsTask` 之前跑：后者要用的 `r->live_bytes()` 是 cleanup 1 去掉 self-forward 并 zap 死区之后才得到的准确值（至少是上界）；如果顺序反了，live bytes 会把转发指针 / 未填死区也算进去。

### Redirty Logged Cards

失败 Region 从 CSet 变成 Old 后，指向它的引用需要被 RSet 重新跟踪。但 GC 期间所有写后屏障都被抑制或特殊处理，不能假设“引用已经在 RSet 里”。Cleanup 2 的 `RedirtyLoggedCardsTask` 遍历 `MergePssTask` 留下的 `_rdc_buffers`，把其中属于存活 Region 的卡重新标脏：

```cpp
// src/hotspot/share/gc/g1/g1YoungGCPostEvacuateTasks.cpp（JDK 25 摘录，节选）
class RedirtyLoggedCardTableEntryClosure : public G1CardTableEntryClosure {
  size_t _num_dirtied;
  G1CollectedHeap* _g1h;
  G1CardTable* _g1_ct;
  G1EvacFailureRegions* _evac_failure_regions;

  G1HeapRegion* region_for_card(CardValue* card_ptr) const {
    return _g1h->heap_region_containing(_g1_ct->addr_for(card_ptr));
  }

  bool will_become_free(G1HeapRegion* hr) const {
    return _g1h->is_in_cset(hr) && !_evac_failure_regions->contains(hr->hrm_index());
  }

public:
  void do_card_ptr(CardValue* card_ptr) override {
    G1HeapRegion* hr = region_for_card(card_ptr);

    // Should only dirty cards in regions that won't be freed.
    if (!will_become_free(hr)) {
      *card_ptr = G1CardTable::dirty_card_val();
      _num_dirtied++;
    }
  }
};
```

`will_become_free()` 的判断是“在 CSet 中且不是失败 Region”：这类 Region 本轮会变成 Free，指向它们的卡随 Region 一起失效，不需要再标脏；失败 Region（会变 Old 或 retained）以及所有非 CSet Region（Survivor / Old / Humongous）上的卡必须重新标脏。重新标脏后，后续 mutator 写屏障或并发精炼会把这些卡重新入队，最终补全 RSet。注意这里不直接调用 `add_reference()`：因为这批卡可能在 GC 期间被 mutator 改写、目标对象也可能已经移动；重新走“脏卡 → 精炼”的标准路径才能看到最新引用。

### FreeCollectionSetTask and Retain Decision

Cleanup 2 最后的 `FreeCollectionSetTask` 遍历 CSet，对每个 Region 分成两条路：

```cpp
// src/hotspot/share/gc/g1/g1YoungGCPostEvacuateTasks.cpp（JDK 25 摘录，节选）
void FreeCSetClosure::handle_failed_region(G1HeapRegion* r) {
  // Do some allocation statistics accounting. Regions that failed evacuation
  // are always made old, so there is no need to update anything in the young
  // gen statistics, but we need to update old gen statistics.
  stats()->account_failed_region(r);

  G1GCPhaseTimes* p = _g1h->phase_times();
  assert(r->in_collection_set(), "Failed evacuation of region %u not in collection set", r->hrm_index());

  p->record_or_add_thread_work_item(G1GCPhaseTimes::RestoreEvacuationFailedRegions,
                                    _worker_id,
                                    1,
                                    G1GCPhaseTimes::RestoreEvacFailureRegionsEvacFailedNum);

  bool retain_region = _g1h->policy()->should_retain_evac_failed_region(r);
  // Update the region state due to the failed evacuation.
  r->handle_evacuation_failure(retain_region);
  assert(r->is_old(), "must already be relabelled as old");

  if (retain_region) {
    _g1h->retain_region(r);
    _num_retained_regions++;
  }
  assert(retain_region == r->rem_set()->is_tracked(),
         "When retaining a region, remembered set should be kept.");

  // Add region to old set, need to hold lock.
  MutexLocker x(OldSets_lock, Mutex::_no_safepoint_check_flag);
  _g1h->old_set_add(r);
}

virtual bool do_heap_region(G1HeapRegion* r) {
  if (_evac_failure_regions->contains(r->hrm_index())) {
    handle_failed_region(r);
  } else {
    handle_evacuated_region(r);
  }
  return false;
}
```

`handle_failed_region()` 的四步很重要：

1. **`should_retain_evac_failed_region(r)`**：这个决策不是“失败就保留”，而是看失败后的剩余活对象字节是否低于阈值（下一节展开）。`G1Policy` 同时提供了 `G1HeapRegion*` 内联重载和 `uint index` 实现，前者只做 `r->hrm_index()` 转发。
2. **`r->handle_evacuation_failure(retain_region)`**：把 Region 从 CSet 形态转成 Old 形态。真实实现依次做：`uninstall_surv_rate_group()`、`clear_young_index_in_cset()`、`clear_index_in_opt_cset()`、`move_to_old()`、`_rem_set->clean_code_roots(this)`、`_rem_set->clear(true /* only_cardset */, retain /* keep_tracked */)`。也就是说：清掉生存率分组与 CSet 索引、切换到 Old 类型、清 code root、保留或丢弃 CardSet 与 tracking 标记。这里没有单独的 `reset_evacuation_failure()` 调用；失败状态由 `G1EvacFailureRegions` 位图在 `post_collection()` 统一释放。
3. **如果 retain**：`G1CollectedHeap::retain_region(r)` 在 `G1RareEvent_lock` 下调用 `collection_set_candidates()->add_retained_region_unsorted(r)`，把该 Region 作为单 Region 候选组加入 retained 列表。源码注释特意说明：一个失败 Region 里可能有多个 self-forward 对象，把它们拆成多个候选组收益不大，所以一个失败 Region 只对应一个单 Region 组；这里用 unsorted 插入，是因为 `FreeCollectionSetTask` 的析构阶段会对 candidates 按效率统一排序。
4. **无论是否 retain，都会 `old_set_add(r)`**：失败 Region 都进入老年代，只是 retain 时保留 RSet tracking 与 retained 候选组，不 retain 时 RSet 不 tracking、也不在候选列表里。它不会被 `free_region()` 释放，而是成为普通 Old Region。

最后，`G1YoungCollector::collect()` 在 cleanup 2 之后调用 `_evac_failure_regions.post_collection()` 释放失败位图和数组；这一步必须在 cleanup 2 之后，因为 `ProcessEvacuationFailedRegionsTask`、`FreeCollectionSetTask` 和 `RedirtyLoggedCardsTask` 都还在读取失败 Region 列表。

## Retain or Demote

### The Live-Byte Threshold

失败 Region 的去向由一个阈值函数决定，而不是“所有失败 Region 都进 retained”：

```cpp
// src/hotspot/share/gc/g1/g1Policy.hpp / g1Policy.cpp（JDK 25 摘录）
bool G1Policy::should_retain_evac_failed_region(G1HeapRegion* r) const {
  return should_retain_evac_failed_region(r->hrm_index());
}

bool G1Policy::should_retain_evac_failed_region(uint index) const {
  size_t live_bytes = _g1h->region_at(index)->live_bytes();
  size_t threshold = G1RetainRegionLiveThresholdPercent * G1HeapRegion::GrainBytes / 100;
  return live_bytes < threshold;
}
```

这里的 `live_bytes` 是 cleanup 1 之后的值：`used() - garbage_bytes()`，即失败 Region 中仍然存活的对象与死 filler 之外的字节。注意**阈值分母是 `GrainBytes`（Region 总容量），不是 `used()`**。`G1RetainRegionLiveThresholdPercent` 的参数说明是：“Threshold for evacuation failed regions to be considered for inclusion in the collection set candidates. Regions with live bytes exceeding this will not be retained.” 结合实现理解：失败 Region 里成功复制的对象已经不在原 Region，dead filler 又占掉了一部分；如果剩余活对象已经接近满 Region，下一次 Evacuation 很可能还是要搬一大半，且会占用 RSet tracking 与候选管理的成本，不如直接作为普通 Old 留在老年代。

默认 `G1RetainRegionLiveThresholdPercent=85`（EXPERIMENTAL），也就是“失败后剩余活对象低于 Region 容量的 85% 才保留”。这个值听起来很高，但要结合部分搬出的事实看：失败 Region 里成功复制的对象已经不在原 Region，dead filler 又占掉了一部分；只要失败 Region 不是几乎全满，剩余活对象通常远低于 85%。如果 Region 几乎全是活对象、只有少量对象搬走，那么它不值得立即重试——这也符合“retained 是加速恢复，不是无脑保留”的设计。

### Retained Candidates Are Processed in Any Evacuation Pause

被 retained 的 Region 会进入 `G1CollectionSetCandidates::retained_groups()`。在每次 Evacuation 暂停的 `finalize_initial_collection_set()` 中，`finalize_old_part()` 都会处理 retained 候选：

```cpp
// src/hotspot/share/gc/g1/g1CollectionSet.cpp（JDK 25 摘录，节选）
void G1CollectionSet::finalize_old_part(double time_remaining_ms) {
  _selected_groups_cur_length = 0;
  _selected_groups_inc_part_start = 0;
  if (!candidates()->is_empty()) {
    if (collector_state()->in_mixed_phase()) {
      time_remaining_ms = select_candidates_from_marking(time_remaining_ms);
    } else {
      log_debug(gc, ergo, cset)("Do not add marking candidates to collection set due to pause type.");
    }
    if (candidates()->retained_groups().num_regions() > 0) {
      select_candidates_from_retained(time_remaining_ms);
    }
  }
  // ...
}
```

这里有两个容易误读的细节：

- **retained 候选不只在 Mixed GC 中处理**。`select_candidates_from_marking()` 只有在 `in_mixed_phase()` 时才执行；`select_candidates_from_retained()` 不管本轮是 Young-only 还是 Mixed，只要 retained 列表非空就会执行。也就是说，一个失败 Region 可能在紧接着的下一次 Young GC 就被再次选入 Old CSet 尝试回收，而不是一定要等到下一轮并发标记结束。[Mixed GC](/docs/CS/Java/JDK/JVM/GC/G1/MixedGC.md) 里说的“retained 参与 Mixed GC”只是其中一种常见场景。
- **retained 候选是单 Region 组**，不共享 CardSet；因此 `select_candidates_from_retained()` 逐个 Region 计算预测暂停时间，能放得下就加入；时间不够时至少选 `min_retained_old_cset_length()` 个，保证有进展。这与 marking 候选的“候选组共享 CardSet、按效率排序”不同。

### Pinned Retained Regions Age Out

如果失败 Region 进入 retained 后仍然带着 pinned 对象，G1 不会无限期把它留在候选列表里。`select_candidates_from_retained()` 会对 pinned Region 做“老化”：

```cpp
// src/hotspot/share/gc/g1/g1CollectionSet.cpp（JDK 25 摘录，节选）
void G1CollectionSet::select_candidates_from_retained(double time_remaining_ms) {
  uint num_initial_regions = 0;
  uint prev_num_optional_regions = _optional_groups.num_regions();
  uint num_optional_regions = prev_num_optional_regions;
  uint num_expensive_regions = 0;
  uint num_pinned_regions = 0;

  double predicted_initial_time_ms = 0.0;
  double predicted_optional_time_ms = 0.0;

  uint const min_regions = _policy->min_retained_old_cset_length();
  double optional_time_remaining_ms = _policy->max_time_for_retaining();
  time_remaining_ms = MIN2(time_remaining_ms, optional_time_remaining_ms);

  G1CSetCandidateGroupList* retained_groups = &candidates()->retained_groups();
  G1CSetCandidateGroupList remove_from_retained;
  G1CSetCandidateGroupList groups_to_abandon;

  for (G1CSetCandidateGroup* group : *retained_groups) {
    assert(group->length() == 1, "Retained groups should have only 1 region");

    double predicted_time_ms = group->predict_group_total_time_ms();
    bool fits_in_remaining_time = predicted_time_ms <= time_remaining_ms;

    G1CollectionSetCandidateInfo* ci = group->at(0); // We only have one region in the group.
    G1HeapRegion* r = ci->_r;

    // If we can't reclaim that region ignore it for now.
    if (r->has_pinned_objects()) {
      num_pinned_regions++;
      if (ci->update_num_unreclaimed()) {
        log_trace(gc, ergo, cset)("Retained candidate %u can not be reclaimed currently. Skipping.", r->hrm_index());
      } else {
        log_trace(gc, ergo, cset)("Retained candidate %u can not be reclaimed currently. Dropping.", r->hrm_index());
        // Drop pinned retained regions to make progress with retained regions. Regions
        // in that list must have been pinned for at least G1NumCollectionsKeepPinned
        // GCs and hence are considered "long lived".
        _g1h->clear_region_attr(r);
        groups_to_abandon.append(group);
        remove_from_retained.append(group);
      }
      continue;
    }

    if (fits_in_remaining_time || (num_expensive_regions < min_regions)) {
      predicted_initial_time_ms += predicted_time_ms;
      if (!fits_in_remaining_time) {
        num_expensive_regions++;
      }
      add_group_to_collection_set(group);
      remove_from_retained.append(group);
      num_initial_regions += group->length();
    } else if (predicted_time_ms <= optional_time_remaining_ms) {
      _optional_groups.append(group);
      prepare_optional_group(group, num_optional_regions);
      num_optional_regions += group->length();
      predicted_optional_time_ms += predicted_time_ms;
    } else {
      break;
    }
    time_remaining_ms = MAX2(0.0, time_remaining_ms - predicted_time_ms);
    optional_time_remaining_ms = MAX2(0.0, optional_time_remaining_ms - predicted_time_ms);
  }
  // ...
}
```

`G1CollectionSetCandidateInfo::update_num_unreclaimed()` 的行为可以概括为“每次被 retained 选择逻辑遇到并跳过时递增 `_num_unreclaimed`，当 `_num_unreclaimed < G1NumCollectionsKeepPinned` 时返回 true，继续保留；达到或超过时返回 false，触发放弃”。默认 `G1NumCollectionsKeepPinned=8`（DIAGNOSTIC，需要 `-XX:+UnlockDiagnosticVMOptions` 才能修改）。达到上限后：

- `clear_region_attr(r)` 清除 Region 的 CSet 属性；
- 对应的候选组被加入 `groups_to_abandon`，随后 `clear(true)` 卸载共享 CardSet；
- Region 从 retained 列表移除；源码注释的说法是它变成“a regular old region without remembered sets”，即降级为普通 Old，不再享受 retained 优先重试。

注意这个老化是**按“被 retained 选择逻辑遇到并跳过”的次数**累计，不是严格按 GC 次数；如果某次 GC 因为时间不够根本没走到这个 Region，它不会递增。因此“8 次 GC 后必然放弃”是不准确的，更准确的说法是“连续 8 次被选择逻辑判定为仍 pinned 后放弃”。

如果中途 JNI Critical 释放了（`has_pinned_objects()` 变为 false），下一次 retained 选择就不会跳过它，而是按普通候选参与预测；只要 CSet 时间预算允许，它会被选入并尝试完整搬空。释放 pin 后的 Region 不再有不能搬的对象，Evacuation 成功就能整块释放，`retained` 候选随之清空。

### Interaction with Optional Evacuation and Concurrent Marking

可选区（optional collection set）的 Evacuation 也会产生失败 Region，但它的主循环有一个额外的停止条件：

```cpp
// src/hotspot/share/gc/g1/g1YoungCollector.cpp（JDK 25 摘录，节选）
void G1YoungCollector::evacuate_optional_collection_set(G1ParScanThreadStateSet* per_thread_states) {
  const double collection_start_time_ms = phase_times()->cur_collection_start_sec() * 1000.0;

  while (!evacuation_alloc_failed() && collection_set()->num_optional_regions() > 0) {

    double time_used_ms = os::elapsedTime() * 1000.0 - collection_start_time_ms;
    double time_left_ms = MaxGCPauseMillis - time_used_ms;

    if (time_left_ms < 0 ||
        !collection_set()->finalize_optional_for_evacuation(time_left_ms * policy()->optional_evacuation_fraction())) {
      log_trace(gc, ergo, cset)("Skipping evacuation of %u optional regions, no more regions can be evacuated in %.3fms",
                                collection_set()->num_optional_regions(), time_left_ms);
      break;
    }

    rem_set()->merge_heap_roots(false /* initial_evacuation */);

    evacuate_next_optional_regions(per_thread_states);

    rem_set()->complete_evac_phase(true /* has_more_than_one_evacuation_phase */);
  }

  collection_set()->abandon_optional_collection_set(per_thread_states);
}
```

只要出现 `alloc_failed`，可选区 Evacuation 立即停止，不再选新的可选 Region；但如果只有 pinned 失败、没有分配失败，`evacuation_alloc_failed()` 仍为 false，可选区会继续尝试（pinned 失败 Region 会进入 retained 流程，不会阻止其他可选 Region 被回收）。这个区别说明：G1 把“目标空间不够”视为需要立即收手的信号，而把“JNI pin 导致个别对象搬不走”视为局部可恢复的失败。

与并发标记的交互集中在 mark bitmap 的“保留还是清除”上，前面已经讲过 `ProcessEvacuationFailedRegionsTask` 的分支。需要补充的是验证器 `G1HeapVerifier::verify_marking_state()` 对 concurrent start 阶段的状态要求：如果某 Region 是“本轮 concurrent start 的一部分”，它要么是“只 mark 了一部分、TAMS != bottom、liveness == 0、bitmap 清空”，要么是“evacuation failed 且属于标记的一部分、TAMS != bottom、liveness != 0、bitmap 至少有一个 bit 与 liveness 对应”。失败 Region 在 cleanup 2 的两种处理正好对应这两类状态，`VerifyDuringGC` / `VerifyAfterGC` 会据此检查。

把前面的决策链合起来，失败 Region 在 Cleanup 2 之后的去向可以概括为下面这张图：先按 `live_bytes` 决定是否进入 retained；retained 在每次 Evacuation 的 `finalize_old_part()` 中都会被重新审视；仍 pinned 的 Region 按“被选择逻辑跳过”的次数老化，解除 pin 后则回到普通候选流程。

<div style="text-align: center;">

![失败 Region 的去向：retain 阈值、pinned 老化与后续回收](./img/g1-evac-failure-outcome-sketch.svg)

</div>

<p style="text-align: center;">图 2. 失败 Region 的去向：顶部按 live_bytes 与 85% 阈值决定是否 retain；左支降级为无记忆集的普通 Old，右支进入 retained 并在每轮 Evacuation 中被选择；仍 pinned 的候选按跳过次数老化，达到 G1NumCollectionsKeepPinned 后放弃，解除 pin 后按普通候选尝试搬空。</p>

## Logging, Verification and Tuning

### Where to See It

JDK 25 的 G1 已经没有 `to-space exhausted` 这条暂停后缀（那是 Serial / Parallel 或更早版本通用日志里的输出）。在 G1 里，失败信息主要出现在三处：

```cpp
// src/hotspot/share/gc/g1/g1YoungCollector.cpp（JDK 25 摘录，节选）
const char* update_young_gc_name() {
  char evacuation_failed_string[48];
  evacuation_failed_string[0] = '\0';

  if (_collector->evacuation_failed()) {
    snprintf(evacuation_failed_string,
             ARRAY_SIZE(evacuation_failed_string),
             " (Evacuation Failure: %s%s%s)",
             _collector->evacuation_alloc_failed() ? "Allocation" : "",
             _collector->evacuation_alloc_failed() && _collector->evacuation_pinned() ? " / " : "",
             _collector->evacuation_pinned() ? "Pinned" : "");
  }
  snprintf(_young_gc_name_data,
           MaxYoungGCNameLength,
           "Pause Young (%s) (%s)%s",
           G1GCPauseTypeHelper::to_string(_pause_type),
           GCCause::to_string(_pause_cause),
           evacuation_failed_string);
  return _young_gc_name_data;
}
```

对应的观测入口：

- **GC 暂停日志**：`-Xlog:gc` 的暂停标题会出现 `(Evacuation Failure: Allocation)`、`(Evacuation Failure: Pinned)` 或 `(Evacuation Failure: Allocation / Pinned)`。如果只看到 `Pinned`，说明失败 Region 全部由 `record_pinned_regions()` 或 pinned `typeArray` 触发；如果同时看到 `Allocation`，说明还有对象在 PLAB / old 分配上失败。
- **Region 事件日志**：`-Xlog:gc+region=trace` 会打印 `G1HR <idx> EVAC-FAILURE(<type>) [bottom, top, end]`（`<type>` 是 Region 当时的类型，如 `O`），可用于定位具体 Region；成功回收的 CSet Region 会打印 `EVAC-RECLAIM`，而失败 Region 不会走 `free_region()`，所以不会出现 `EVAC-RECLAIM`（retained 或降级 Old 都是如此）。
- **阶段耗时**：`-Xlog:gc+phases=debug` 在 `Post Evacuate Collection Set` 下会出现 `RestoreEvacuationFailedRegions`（`Restore Evacuation Failed Regions`）和 `RemoveSelfForwards`（`Remove Self Forwards`）；工作项包含 `Evacuation Failed Regions`、`Pinned Regions`、`Allocation Failed Regions`、`Forward Chunks`、`Forward Objects`、`Forward Bytes`。如果 `RemoveSelfForwards` 耗时高，说明失败 Region 多或自转发对象多，暂停会被拉长。
- **JFR / GC tracer**：`G1EvacuationFailedInfo` 在 `G1ParScanThreadState::flush()` 时如果 `has_failed()` 就通过 `G1NewTracer::report_evacuation_failed()` 上报；具体字段见 JFR 的 `G1EvacuationYoungStatistics` / `G1EvacuationOldStatistics`。源码中不存在 `report_promotion_failed()` 这类方法，失败对象只通过 `_evacuation_failed_info.register_copy_failure(word_sz)` 累计拷贝失败字节数。
- **验证**：`-XX:+VerifyDuringGC`、`-XX:+VerifyBeforeGC`、`-XX:+VerifyAfterGC` 会调用 `G1HeapVerifier`；`-XX:G1VerifyYoungEvacFail` 可用于让下一轮 young GC 进入 `young-evac-fail` 验证类型（见 [Diagnostics](/docs/CS/Java/JDK/JVM/GC/G1/Diagnostics.md)）。

### Flags and Tuning Order

| 参数 | JDK 25 默认 | 作用与边界 |
| :--- | :--- | :--- |
| `G1ReservePercent` | 10 | 预留空 Region 比例，降低分配失败概率；预留来自堆的空闲 Region，不是“保留给某个线程” |
| `G1RetainRegionLiveThresholdPercent` | 85（EXPERIMENTAL） | 失败 Region 剩余活对象低于 `85% * GrainBytes` 才进入 retained；调低意味着“更少保留、更多直接降级 Old” |
| `G1NumCollectionsKeepPinned` | 8（DIAGNOSTIC） | pinned retained Region 连续被跳过多少次后放弃；需要 `-XX:+UnlockDiagnosticVMOptions` 才能修改 |
| `G1HeapRegionSize` | 0（ergonomics） | 决定 `GrainBytes`，也决定 retained 阈值绝对值；不要为调失败处理而随意改 Region 大小，它影响整个 G1 分配与 RSet |
| `G1EvacFailureRegions` | 无产品参数 | 测试注入使用 `ALLOCATION_FAILURE_INJECTOR` 构建；不要把测试参数写进生产启动脚本 |

出现 `(Evacuation Failure: ...)` 时按下面顺序排查：

1. **先区分 Allocation 还是 Pinned**：如果只有 `Pinned`，查 JNI Critical section 是否持有时间过长（`GetPrimitiveArrayCritical` / `GetStringCritical` 的配对、是否跨阻塞调用、是否在 native 代码里 sleep）；如果是 `Allocation`，查堆余量、`G1ReservePercent`、Humongous 分配、并发周期是否及时启动、CSet 是否选得过大。
2. **看失败 Region 的最终去向**：`gc+region=trace` 里如果同一 Region 反复出现 `EVAC-FAILURE(PINNED)`，说明 JNI pin 一直没释放；如果出现 `EVAC-FAILURE(ALLOC)` 后紧跟着 Full GC 或后续分配失败，说明堆空间真的不够，而不是“失败本身触发 Full GC”。
3. **看 `RemoveSelfForwards` 与 `ProcessEvacuationFailedRegions` 的耗时**：如果失败 Region 数量不多但 `RemoveSelfForwards` 很慢，可能是 Region 内自转发对象密集、chunk 划分下长对象跨 chunk 导致负载不均；如果 `Forward Bytes` 很大，说明失败 Region 里保留了大量活对象，应优先从分配失败 / 长时间 pin 的根因入手。
4. **不要用调大 `G1NumCollectionsKeepPinned` 来“解决” pinned 泄漏**：它只是延长 retained 的跟踪时间，让 pinned Region 在候选列表里待得更久；如果 JNI Critical 长期不释放，调大它只会让更多 CPU 花在反复挑选、跳过这些 Region 上。正确做法是修复 native 侧的 pin 生命周期，或者把大数组的临界区拆短。
5. **`G1RetainRegionLiveThresholdPercent` 通常不需要动**：默认 85% 的含义是“失败后剩余活对象不太满才值得立即重试”；调高会让更多高存活 Region 进入 retained（重试成本高），调低会让更多失败 Region 直接降级 Old（可能延迟回收）。只有在确认 retained 列表长期膨胀、且失败 Region 的 live_bytes 分布明显偏离默认假设时，才结合日志做小步调整。

## Links

- [G1 枢纽页](/docs/CS/Java/JDK/JVM/GC/G1.md)
- [Barrier](/docs/CS/Java/JDK/JVM/GC/G1/Barrier.md)
- [Evacuation](/docs/CS/Java/JDK/JVM/GC/G1/Evacuation.md)
- [Mixed GC](/docs/CS/Java/JDK/JVM/GC/G1/MixedGC.md)
- [Full GC](/docs/CS/Java/JDK/JVM/GC/G1/FullGC.md)
- [Diagnostics](/docs/CS/Java/JDK/JVM/GC/G1/Diagnostics.md)

## References

1. [OpenJDK g1EvacFailureRegions.hpp（JDK 25）](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/hotspot/share/gc/g1/g1EvacFailureRegions.hpp)
2. [OpenJDK g1EvacFailureRegions.cpp（JDK 25）](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/hotspot/share/gc/g1/g1EvacFailureRegions.cpp)
3. [OpenJDK g1ParScanThreadState.cpp（JDK 25）](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/hotspot/share/gc/g1/g1ParScanThreadState.cpp)
4. [OpenJDK g1YoungGCPostEvacuateTasks.cpp（JDK 25）](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/hotspot/share/gc/g1/g1YoungGCPostEvacuateTasks.cpp)
5. [JEP 423: Region Pinning for G1](https://openjdk.org/jeps/423)
6. [OpenJDK G1 源码（JDK 25）](https://github.com/openjdk/jdk/tree/jdk-25-ga/src/hotspot/share/gc/g1)