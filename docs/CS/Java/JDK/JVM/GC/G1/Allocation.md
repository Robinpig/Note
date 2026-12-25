## Introduction

TLAB 是对象分配最热的路径，G1 真正决定“内存从哪里来、什么时候 GC、失败以后怎么办”的部分，在 TLAB 背后：线程持有或租用若干个 Eden Region 的分配指针，通过 CAS 推进 `_top`；Region 用完或年轻代达到目标规模时，再拿 `Heap_lock`、创建新 Region 或触发一次增量暂停。

理解这条链路，可以抓住三个分工：

- **`MemAllocator` 管线程视角**：先试线程本地 TLAB，TLAB 装不下再 refill，refill 失败才走“堆上直接分配”；TLAB 和普通对象都**不处理 Humongous**。
- **`G1Allocator` 管 Region 租约**：为每个 NUMA 节点维护一个 Mutator 分配区和一个 Survivor GC 分配区，全局一个 Old GC 分配区；`G1AllocRegion` 封装“无锁 CAS 尝试 → 加锁重试 → 换新 Region”的通用流程。
- **`G1CollectedHeap` 管失败升级**：增量暂停仍凑不出空间时，在 safepoint 内先尝试分配、扩容，再走普通 / maximal Full GC，最后才把失败返回给调用方抛出 `OutOfMemoryError`。

<div style="text-align: center;">

![G1 分配路径](./img/g1-allocation-sketch.svg)

</div>

<p style="text-align: center;">图 1. G1 分配路径：上方是 mutator 的 TLAB 快路径 → 无锁 AllocRegion 租约 → `Heap_lock` 下退休换区 → 增量暂停与 safepoint 兜底；左下是 `G1Allocator` 的四类分配区与 `G1AllocRegion` 不变量；右下是 GC 期间的 PLAB 分配与 Humongous 旁路。</p>

## Entry Points: TLAB, Outside-TLAB and Humongous

HotSpot 的对象分配由 `MemAllocator` 统一驱动，它的主流程只有三步：**先在线程自己的 TLAB 里 bump 指针 → TLAB 失败就申请新 TLAB → 新 TLAB 也失败才退到堆上直接分配**。

```cpp
// src/hotspot/share/gc/shared/memAllocator.cpp（JDK 25 摘录）
HeapWord* MemAllocator::mem_allocate(Allocation& allocation) const {
  if (UseTLAB) {
    // Try allocating from an existing TLAB.
    HeapWord* mem = mem_allocate_inside_tlab_fast();
    if (mem != nullptr) {
      return mem;
    }
  }

  // Allocation of an oop can always invoke a safepoint.
  DEBUG_ONLY(allocation._thread->check_for_valid_safepoint_state());

  if (UseTLAB) {
    // Try refilling the TLAB and allocating the object in it.
    HeapWord* mem = mem_allocate_inside_tlab_slow(allocation);
    if (mem != nullptr) {
      return mem;
    }
  }

  return mem_allocate_outside_tlab(allocation);
}
```

对 G1 而言，前两步最终都落到 `G1CollectedHeap::allocate_new_tlab()`，第三步落到 `mem_allocate()`。这两个入口的差别，直接决定了**哪些分配允许触发 GC**：

```cpp
// src/hotspot/share/gc/g1/g1CollectedHeap.cpp（JDK 25 摘录）
HeapWord* G1CollectedHeap::allocate_new_tlab(size_t min_size,
                                             size_t requested_size,
                                             size_t* actual_size) {
  assert_heap_not_locked_and_not_at_safepoint();
  assert(!is_humongous(requested_size), "we do not allow humongous TLABs");

  // Do not allow a GC because we are allocating a new TLAB to avoid an issue
  // with UseGCOverheadLimit: although this GC would return null if the overhead
  // limit would be exceeded, but it would likely free at least some space.
  // So the subsequent outside-TLAB allocation could be successful anyway and
  // the indication that the overhead limit had been exceeded swallowed.
  return attempt_allocation(min_size, requested_size, actual_size, false /* allow_gc */);
}

HeapWord* G1CollectedHeap::mem_allocate(size_t word_size,
                                        bool* gc_overhead_limit_was_exceeded) {
  assert_heap_not_locked_and_not_at_safepoint();

  if (is_humongous(word_size)) {
    return attempt_allocation_humongous(word_size);
  }
  size_t dummy = 0;
  return attempt_allocation(word_size, word_size, &dummy, true /* allow_gc */);
}
```

这里有两个容易忽略的设计点：

| 入口 | 允许 GC | 为什么这么设计 |
| :--- | :--- | :--- |
| `allocate_new_tlab` | 否（`allow_gc=false`） | refill 失败只返回 `null`，让 `MemAllocator` 继续走 outside-TLAB 路径；否则一次 refill 触发的 GC 可能误报或吞掉 `GCOverheadLimit` 的状态，导致后续 OOM 判断不一致 |
| `mem_allocate`（普通对象） | 是（`allow_gc=true`） | 此时 TLAB 已经装不下这个对象，复用 TLAB 没有意义，直接在堆上按 `word_size` 分配，必要时进入完整慢路径 |
| `mem_allocate`（Humongous） | 是（专用循环） | Humongous 不走 TLAB，也不走 `G1AllocRegion`；它需要在 `Heap_lock` 下找连续 Region，并可能在分配前主动启动并发周期 |

因此，TLAB refill 失败不是世界末日：它只是把这次分配“降级”到 outside-TLAB。只有 outside-TLAB 也失败，G1 才会申请一次增量暂停。

## G1Allocator: Per-Node Leases and AllocRegion Invariants

### Four Kinds of Allocation Regions

`G1Allocator` 是 G1 分配区的总账本，它按用途和 NUMA 节点把 Region 分成四类：

| 分配区 | 数量 | 主要使用者 | 获取失败时的处理 |
| :--- | :--- | :--- | :--- |
| `MutatorAllocRegion` | 每 NUMA 节点一个 | mutator 的 TLAB / outside-TLAB 分配 | 持 `Heap_lock` 退休旧 Region，尝试申请新 Eden；仍失败则进入增量暂停 |
| `SurvivorGCAllocRegion` | 每 NUMA 节点一个 | Evacuation 复制到 Survivor | 持 `FreeList_lock` 换区；仍失败置 `_survivor_is_full` |
| `OldGCAllocRegion` | 全局一个 | Evacuation 晋升到 Old | 持 `FreeList_lock` 换区；仍失败置 `_old_is_full` |
| `_retained_old_gc_alloc_region` | 全局最多一个 | 上一次 GC 留下的 Old GC 分配区 | 下次 GC 开始时满足条件就复用，否则放弃 |

`G1AllocRegion` 本身只做“当前 Region 的租约管理”，真正的 `allocate_new_region` / `retire_region` 由子类回调 `G1CollectedHeap`。它有一条很强的不变量：**处于初始化状态的 `G1AllocRegion`，`_alloc_region` 永远非空且非空 Region；不处于初始化状态时，`_alloc_region` 指向一个“已满”的 dummy Region，任何分配都必然失败**。

```cpp
// src/hotspot/share/gc/g1/g1AllocRegion.cpp（JDK 25 摘录）
HeapWord* G1AllocRegion::new_alloc_region_and_allocate(size_t word_size) {
  assert_alloc_region(_alloc_region == _dummy_region, "pre-condition");

  trace("attempting region allocation");
  G1HeapRegion* new_alloc_region = allocate_new_region(word_size);
  if (new_alloc_region != nullptr) {
    new_alloc_region->reset_pre_dummy_top();

    assert(new_alloc_region->is_empty(), "new regions should be empty");
    HeapWord* result = new_alloc_region->allocate(word_size);
    assert_alloc_region(result != nullptr, "the allocation should succeeded");

    OrderAccess::storestore();
    // Note that we first perform the allocation and then we store the
    // region in _alloc_region. This is the reason why an active region
    // can never be empty.
    update_alloc_region(new_alloc_region);
    trace("region allocation successful");
    return result;
  } else {
    trace("region allocation failed");
    return nullptr;
  }
  ShouldNotReachHere();
}
```

注意 `OrderAccess::storestore()` 的位置：**先在新 Region 上完成第一次对象分配，再发布 `_alloc_region`**。这保证了其他线程看到 active Region 时，它一定已经有对象，不会出现“`get() != nullptr` 但 `is_empty()`”的中间状态。

### Lock-Free Attempt, Retained Region and Locked Retry

`attempt_allocation()` 的第一层完全无锁，典型流程是：

1. 先试 **retained Region**（上一个被保留下来、还有 TLAB 空间的旧分配区）；
2. 再试当前 active Region；
3. 两者都失败才进入慢路径。

```cpp
// src/hotspot/share/gc/g1/g1Allocator.inline.hpp（JDK 25 摘录）
inline HeapWord* G1Allocator::attempt_allocation(uint node_index,
                                                 size_t min_word_size,
                                                 size_t desired_word_size,
                                                 size_t* actual_word_size) {
  HeapWord* result = mutator_alloc_region(node_index)->attempt_retained_allocation(min_word_size, desired_word_size, actual_word_size);
  if (result != nullptr) {
    return result;
  }

  return mutator_alloc_region(node_index)->attempt_allocation(min_word_size, desired_word_size, actual_word_size);
}
```

`G1AllocRegion::attempt_allocation()` 的实质是 `alloc_region->par_allocate(min_word_size, desired_word_size, actual_word_size)`：多个 mutator 线程可以同时对同一个 Region 做 CAS 争抢，只有 CAS 成功者推进 `_top`，所以**不需要 `Heap_lock`**。

`G1CollectedHeap::attempt_allocation()` 会在整次分配开始前固定 `node_index`，避免分配过程中线程迁移 NUMA 节点；成功后还会调用 `dirty_young_block(result, actual_word_size)` 把新对象所在卡标脏，供 RSet 后续精炼：

```cpp
// src/hotspot/share/gc/g1/g1CollectedHeap.cpp（JDK 25 摘录）
inline HeapWord* G1CollectedHeap::attempt_allocation(size_t min_word_size,
                                                     size_t desired_word_size,
                                                     size_t* actual_word_size,
                                                     bool allow_gc) {
  assert_heap_not_locked_and_not_at_safepoint();
  assert(!is_humongous(desired_word_size), "attempt_allocation() should not "
         "be called for humongous allocation requests");

  // Fix NUMA node association for the duration of this allocation
  const uint node_index = _allocator->current_node_index();

  HeapWord* result = _allocator->attempt_allocation(node_index, min_word_size, desired_word_size, actual_word_size);

  if (result == nullptr) {
    *actual_word_size = desired_word_size;
    result = attempt_allocation_slow(node_index, desired_word_size, allow_gc);
  }

  assert_heap_not_locked();
  if (result != nullptr) {
    assert(*actual_word_size != 0, "Actual size must have been set here");
    dirty_young_block(result, *actual_word_size);
  } else {
    *actual_word_size = 0;
  }

  return result;
}
```

### Slow Path: Retire, Retry, Pause

慢路径是 `attempt_allocation_slow()` 的循环。每次循环分两段：先在 `Heap_lock` 下重试并尝试换新 Region，失败后释放锁，发一个带分配尺寸的 VM Operation `VM_G1CollectForAllocation`；如果 GC 成功，VM thread 会在 safepoint 里再次尝试分配，返回结果；如果 GC 只是被别的线程抢先做过了（`succeeded == false`），mutator 立即无锁重试，成功就能直接返回。

```cpp
// src/hotspot/share/gc/g1/g1CollectedHeap.cpp（JDK 25 摘录，节选）
for (uint try_count = 1; /* we'll return */; try_count++) {
  uint gc_count_before;

  {
    MutexLocker x(Heap_lock);

    // Now that we have the lock, we first retry the allocation in case another
    // thread changed the region while we were waiting to acquire the lock.
    result = _allocator->attempt_allocation_locked(node_index, word_size);
    if (result != nullptr) {
      return result;
    } else if (!allow_gc) {
      return nullptr;
    }

    // Read the GC count while still holding the Heap_lock.
    gc_count_before = total_collections();
  }

  bool succeeded;
  result = do_collection_pause(word_size, gc_count_before, &succeeded, GCCause::_g1_inc_collection_pause);
  if (succeeded) {
    log_trace(gc, alloc)("%s: Successfully scheduled collection returning " PTR_FORMAT,
                         Thread::current()->name(), p2i(result));
    return result;
  }
```

`attempt_allocation_locked()` 内部先再试一次当前 Region（可能其他线程在排队等锁时已经换了 Region 或释放了一点空间），仍失败就执行 `attempt_allocation_using_new_region()`：调用 `retire(true /* fill_up */)` 处理旧 Region，再调用 `new_alloc_region_and_allocate()` 申请新 Region。对 `MutatorAllocRegion` 而言，`retire(true)` 会走重写版本：当前 Region 若仍够大且优于旧 retained，就把它留作 retained、把旧 retained 填满退休；否则才把当前 Region 填满退休。**这一步不是“扩容”，而是“从 free list 取一个已提交空闲 Region”**：

- `MutatorAllocRegion::allocate_new_region` 调用 `new_mutator_alloc_region()`，后者先检查 `G1Policy::should_allocate_mutator_region()`（`young_regions_count() < young_list_target_length()`），再以 `do_expand=false` 调 `new_region()`；
- 如果年轻代已达到目标长度，或 free list 没有可用 Region，`new_mutator_alloc_region()` 返回 `nullptr`，本次分配失败，慢路径继续走增量暂停；
- 真正的堆扩容发生在 GC 之后：Young GC 后由 `expand_heap_after_young_collection()` 按 `G1HeapSizingPolicy::young_collection_expansion_amount()` 扩容；Full GC / Remark 后由 `resize_heap_if_necessary()` 按 `MinHeapFreeRatio` / `MaxHeapFreeRatio` 扩缩容。扩容时机与 Region 提交细节见 [RegionManager](/docs/CS/Java/JDK/JVM/GC/G1/RegionManager.md)。

> [!NOTE]
> “mutator 分配不直接扩容”是理解 G1 分配失败日志的关键：你在 `gc+alloc=debug` 里看到某次 `Allocation Failure`，很可能不是因为堆已经达到 `-Xmx`，而是因为当前 free list 空了，或者年轻代已经达到 `young_list_target_length`，G1 需要先做一次暂停来重新计算年轻代和已用空间。

### Retire: Fill Dummy and Retain Useful Tail

退休一个 mutator 分配区时，G1 面对的是“其他线程可能仍在无锁 CAS 这个 Region”的并发场景。`fill_up_remaining_space()` 的做法是：**尽量用一次最大的 CAS 把剩余空间全部占掉并填成 dummy 对象**；如果 CAS 失败，说明别人正在分配、Region 快满了，重新读 `free()` 再试，直到剩余空间连最小 filler 都放不下为止。随后把 `pre_dummy_top` 记在 dummy 对象起始处，供 `G1HeapRegion::initialize()` 复位时使用。

`MutatorAllocRegion` 比普通 `G1AllocRegion` 多一个“保留区”优化：若当前 Region 剩余空间 `>= MinTLABSize`，并且不小于已有 retained Region 的剩余空间，就不把它立即放进 collection set，而是记为 `_retained_alloc_region`，让后续 mutator 还能继续使用；如果已有 retained Region，就把旧的填满退休。GC 边界 `release_mutator_alloc_regions()` 时，retained Region 不再填满（`retire_internal(..., false)`），直接退休。

```cpp
// src/hotspot/share/gc/g1/g1AllocRegion.cpp（JDK 25 摘录）
bool MutatorAllocRegion::should_retain(G1HeapRegion* region) {
  size_t free_bytes = region->free();
  if (free_bytes < MinTLABSize) {
    return false;
  }

  if (_retained_alloc_region != nullptr &&
      free_bytes < _retained_alloc_region->free()) {
    return false;
  }

  return true;
}

size_t MutatorAllocRegion::retire(bool fill_up) {
  size_t waste = 0;
  trace("retiring");
  G1HeapRegion* current_region = get();
  if (current_region != nullptr) {
    // Retain the current region if it fits a TLAB and has more
    // free than the currently retained region.
    if (should_retain(current_region)) {
      trace("mutator retained");
      if (_retained_alloc_region != nullptr) {
        waste = retire_internal(_retained_alloc_region, true);
      }
      _retained_alloc_region = current_region;
    } else {
      waste = retire_internal(current_region, fill_up);
    }
    reset_alloc_region();
  }

  _wasted_bytes += waste;
  trace("retired");
  return waste;
}
```

为什么保留的是一个“半空”的 Region，而不是继续用当前 Region？因为换新 Region 往往是并发竞争或年轻代目标变化的结果：当前 Region 剩余空间可能很快会被其他线程抢完，也可能已经不足以支撑下一个 TLAB。保留区相当于给每个 NUMA 节点留一小块“零头”，让 mutator 在 active Region 切换后仍能无锁拿到内存，减少不必要的慢路径；代价是这部分 Region 在下次 GC 前既不算 free，也不能被其他用途拿走。`release()` 时会打印每个节点的 `Mutator Allocation stats, regions: ..., wasted size: ...`（`gc+alloc+region=debug`），这是观察浪费比例的直接入口。

## Eden Regions and GC Allocation Regions

### New Eden Region

mutator 慢路径换上的新 Region 一定是 Eden，创建路径如下：

```cpp
// src/hotspot/share/gc/g1/g1CollectedHeap.cpp（JDK 25 摘录）
G1HeapRegion* G1CollectedHeap::new_mutator_alloc_region(size_t word_size,
                                                      uint node_index) {
  assert_heap_locked_or_at_safepoint(true /* should_be_vm_thread */);
  bool should_allocate = policy()->should_allocate_mutator_region();
  if (should_allocate) {
    G1HeapRegion* new_alloc_region = new_region(word_size,
                                                G1HeapRegionType::Eden,
                                                false /* do_expand */,
                                                node_index);
    if (new_alloc_region != nullptr) {
      set_region_short_lived_locked(new_alloc_region);
      G1HeapRegionPrinter::alloc(new_alloc_region);
      _policy->remset_tracker()->update_at_allocate(new_alloc_region);
      return new_alloc_region;
    }
  }
  return nullptr;
}
```

几个细节决定了 Eden Region 的生命周期：

- `new_region(..., false /* do_expand */, node_index)` 只从 `G1HeapRegionManager` 的 free list 取 Region，**不会在分配线程里直接提交新内存**；
- `set_region_short_lived_locked()` 调用 `_eden.add(hr)`，经 `G1Policy::set_region_eden()` 把 Region 标成 Eden 并安装 Eden 存活率组（`install_surv_rate_group(_eden_surv_rate_group)`），同时加入 `_young_regions_cset_group` 共享其 CardSet；
- `_young_index_in_cset` 此时尚未赋值；等 Region 被退休、`G1CollectionSet::add_eden_region()` 把它加入 CSet 时才设置 `young_index_in_cset()`，供 Evacuation 索引和存活率/年龄计算；
- `remset_tracker()->update_at_allocate()` 初始化该 Region 的 RSet tracking 状态；
- 当分配区被退休（`retire_mutator_alloc_region()`）时，它才通过 `collection_set()->add_eden_region(alloc_region)` 加入 CSet，并累计已用字节；在那之前，它只是“当前正在分配的 Eden”，不在 CSet 中。

### GC Allocation Region

GC 期间的对象复制不再从 mutator 分配区取内存，而是走 `G1Allocator::par_allocate_during_gc(dest, node_index, ...)` 进入 `survivor_attempt_allocation()` 或 `old_attempt_allocation()`。两者结构相同：先无锁 CAS 当前 GC 分配区；失败且对应的 `_survivor_is_full` / `_old_is_full` 尚未置位，就拿 `FreeList_lock` 再检查一次并调用 `attempt_allocation_locked()`；如果这次也拿不到 Region，就把“已满”标记置位，后续复制线程不再重复抢锁。

GC 分配区来自 `new_gc_alloc_region()`，它与 Eden 分配区最大的区别是 **`do_expand=true`**：如果 free list 没有可用 Region，而当前处于 safepoint，它可以提交一个新 Region 来满足本次 Evacuation：

```cpp
// src/hotspot/share/gc/g1/g1CollectedHeap.cpp（JDK 25 摘录）
G1HeapRegion* G1CollectedHeap::new_gc_alloc_region(size_t word_size, G1HeapRegionAttr dest, uint node_index) {
  assert(FreeList_lock->owned_by_self(), "pre-condition");

  if (!has_more_regions(dest)) {
    return nullptr;
  }

  G1HeapRegionType type;
  if (dest.is_young()) {
    type = G1HeapRegionType::Survivor;
  } else {
    type = G1HeapRegionType::Old;
  }

  G1HeapRegion* new_alloc_region = new_region(word_size,
                                              type,
                                              true /* do_expand */,
                                              node_index);

  if (new_alloc_region != nullptr) {
    if (type.is_survivor()) {
      new_alloc_region->set_survivor();
      _survivor.add(new_alloc_region);
      register_new_survivor_region_with_region_attr(new_alloc_region);
      // Install the group cardset.
      young_regions_cset_group()->add(new_alloc_region);
    } else {
      new_alloc_region->set_old();
    }
    _policy->remset_tracker()->update_at_allocate(new_alloc_region);
    register_region_with_region_attr(new_alloc_region);
    G1HeapRegionPrinter::alloc(new_alloc_region);
    return new_alloc_region;
  }
  return nullptr;
}
```

这里有一组“配额上限”约束：

- Survivor 目的：`has_more_regions(dest)` 要求 `survivor_regions_count() < policy()->max_survivor_regions()`，超过上限就不再申请，复制线程会按 `to-space exhausted` / evacuation failure 处理；
- Old 目的：`has_more_regions(dest)` 恒为 `true`，但仍受 free list 和堆上限约束；申请不到时 `_old_is_full` 置位，Evacuation 可能进入失败路径；
- Survivor 新 Region 会加入 `_survivor`、设置 Region 属性，并加入当前年轻代 CSet group 的共享 CardSet；Old 新 Region 只设置 `set_old()`。CardSet 共享见 [RSet](/docs/CS/Java/JDK/JVM/GC/G1/RSet.md)。

GC 结束时，Survivor / Old 分配区通过 `release_gc_alloc_regions()` 退休：Survivor 分配区逐个 release；Old 分配区 release 的返回值会直接写入 `_retained_old_gc_alloc_region`（没有剩余可复用 Region 时 `release()` 返回空，它就变成 null），等待下一次 GC 的 `reuse_retained_old_region()`。复用并非无条件，必须同时满足：**不在当前 CSet、不是满 Region、不是空 Region、不是 Humongous**。复用前还会从 `old_set` 中移除，因为“正在分配的 Region 不允许留在 Region Set 里”，退休时再加回去。

## PLAB Allocation During GC

Evacuation 复制对象时，如果每次复制都去 CAS GC 分配区，锁竞争会随 worker 数迅速放大。`G1PLABAllocator` 的解法是给每个 worker 一条或几条线程本地 PLAB（Promotion Local Allocation Buffer）：worker 先按块从 Survivor / Old GC 分配区切一大块，再在 PLAB 内顺序分配；只有 PLAB 余量不足，才回到 `G1Allocator` 申请新块。

- **按 destination 分桶**：`PLABData` 为 Young 维护每 NUMA 节点一组 `PLAB*`，为 Old 只维护一组（Old 不按节点分开，单全局 `OldGCAllocRegion` 决定）；
- **动态期望大小**：初始 `desired_plab_sz(dest)` 来自该 destination 的 `G1EvacStats::desired_plab_size(active_workers)`（按历史晋升统计与 worker 数计算，并 clamp 到合法 PLAB 范围）；`ResizePLAB`（默认 true）时，构造阶段的容忍 refill 次数为 `max((100 - G1LastPLABAverageOccupancy) / TargetPLABWastePct, 1) * 1.5`；某 destination 的 refill 次数超过容忍值后，下一次申请把 PLAB size 翻倍并 clamp 到合法范围；
- **何时丢弃当前 PLAB**：`allocate_direct_or_new_plab()` 在 PLAB 装不下当前对象时，先算 `size_required_for_allocation(word_sz)`，只有在“新 PLAB 装得下这个对象”且 `may_throw_away_buffer(words_remaining, buffer_size)`（剩余空间占比小于 `ParallelGCBufferWastePct`，默认 10%）成立时才退休当前 PLAB 并申请新的；否则宁可把对象**直接分配到 GC 分配区**，避免浪费大块 PLAB 的尾部。

PLAB refill 失败并不等于整个 GC 失败：`allocate_direct_or_new_plab()` 申请新 PLAB 失败时会把 `*plab_refill_failed` 置为 true，随后仍尝试把当前对象**直接分配到 GC 分配区**；直接分配成功就返回对象，只有直接分配也失败才返回 `nullptr`，由上层 Evacuation 根据目的空间满 / 失败走 `forward-to-self`、CSet 保留或 evacuated failure 处理。这些恢复路径见 [Evacuation](/docs/CS/Java/JDK/JVM/GC/G1/Evacuation.md)。

## Failure Escalation: Incremental Pause to Full GC

当 `attempt_allocation_slow()` 成功发起增量暂停时，VM thread 执行 `VM_G1CollectForAllocation::doit()`：先 `do_collection_pause_at_safepoint()` 做一次 Young / Mixed / Concurrent Start 等当前允许的暂停，再调用 `satisfy_failed_allocation(word_size)` 在 safepoint 内满足失败前的分配请求。

`satisfy_failed_allocation()` 先用 `update_gc_overhead_counter()` 更新开销计数，然后最多尝试三轮 `satisfy_failed_allocation_helper()`：

1. **普通轮**：`do_gc=true`、`maximal_compaction=false`；如果分配仍失败，先做一次普通 Full GC（`GCCause::_g1_compaction_pause`、`clear_all_soft_refs=false`、`do_maximal_compaction=false`）；
2. **最大轮**：`do_gc=true`、`maximal_compaction=true`；允许清掉所有软引用，并要求 maximal compaction（会搬移可搬的 Humongous、把空闲空间压到极致）；
3. **只分配轮**：`do_gc=false`；在前两轮之后不再触发 GC，只做最后一次 safepoint 分配与扩容尝试，仍失败则返回 `nullptr`。

每一轮 helper 内部还有一个与 Parallel 等收集器不同的顺序：**先尝试 safepoint 分配，再尝试扩容 `expand_and_allocate()`，最后才做 Full GC**。源码注释写得很直白：G1 设计上“应该靠增量暂停而不是分配失败”，所以分配失败时至少当前版本**优先扩容，而不是先压缩**；只有 `expand_and_allocate()` 也失败（例如已经达到 `-Xmx`，或没有连续空闲 Region）才升级到 Full GC。

```cpp
// src/hotspot/share/gc/g1/g1CollectedHeap.cpp（JDK 25 摘录，节选）
HeapWord* G1CollectedHeap::satisfy_failed_allocation_helper(size_t word_size,
                                                            bool do_gc,
                                                            bool maximal_compaction,
                                                            bool expect_null_mutator_alloc_region) {
  // Skip allocation if GC overhead limit has been exceeded to let the mutator run
  // into an OOME. It can either exit "gracefully" or try to free up memory asap.
  // For the latter situation, keep running GCs. If the mutator frees up enough
  // memory quickly enough, the overhead(s) will go below the threshold(s) again
  // and the VM may continue running.
  // If we did not continue garbage collections, the (gc overhead) limit may decrease
  // enough by itself to not count as exceeding the limit any more, in the worst
  // case bouncing back-and-forth all the time.
  if (!gc_overhead_limit_exceeded()) {
    // Let's attempt the allocation first.
    HeapWord* result =
      attempt_allocation_at_safepoint(word_size,
                                      expect_null_mutator_alloc_region);
    if (result != nullptr) {
      return result;
    }

    // In a G1 heap, we're supposed to keep allocation from failing by
    // incremental pauses.  Therefore, at least for now, we'll favor
    // expansion over collection.  (This might change in the future if we can
    // do something smarter than full collection to satisfy a failed alloc.)
    result = expand_and_allocate(word_size);
    if (result != nullptr) {
      return result;
    }
  }

  if (do_gc) {
    GCCauseSetter compaction(this, GCCause::_g1_compaction_pause);
    // Expansion didn't work, we'll try to do a Full GC.
    // If maximal_compaction is set we clear all soft references and don't
    // allow any dead wood to be left on the heap.
    if (maximal_compaction) {
      log_info(gc, ergo)("Attempting maximal full compaction clearing soft references");
    } else {
      log_info(gc, ergo)("Attempting full compaction");
    }
    do_full_collection(maximal_compaction /* clear_all_soft_refs */,
                       maximal_compaction /* do_maximal_compaction */,
                       word_size /* allocation_word_size */);
  }

  return nullptr;
}
```

`gc_overhead_limit_exceeded()` 判断的是“近段时间 GC 时间占比 `>= GCTimeLimit`（默认 98%）且空闲堆占比 `< GCHeapFreeLimit`（默认 2%）”连续多次成立（`UseGCOverheadLimit` 默认 true）。一旦超过，`attempt_allocation_slow()` 会直接返回 `nullptr`，helper 也会跳过 safepoint 分配、继续做 Full GC，让 mutator 有机会快速释放内存或收到 OOME，而不是在“GC 完还是不够”的循环里空转。

如果三轮都失败，`satisfy_failed_allocation()` 返回 `nullptr`，VM Operation 的 `gc_succeeded` 可能仍为 true（GC 本身成功执行了），但分配结果为 null；`attempt_allocation_slow()` 的循环在 GC 成功后直接返回这个 null；最终 Java 层的分配路径把它转成 `OutOfMemoryError`（或由引用处理 / 软引用策略按语义重试）。这就是为什么 GC 日志里可能看到连续的 `Pause Full`，但真正决定 OOM 的往往是 `gc+ergo` 里的 overhead limit 与分配尺寸。

## Humongous Bypass

Humongous 分配完全不走 `G1Allocator`，而是 `G1CollectedHeap::attempt_allocation_humongous()`。它的结构与非 Humongous 的 `attempt_allocation_slow()` 类似，但有三个根本区别：

1. **分配前先检查并发周期**：`policy()->need_to_start_conc_mark("concurrent humongous allocation", word_size)` 成立时，先 `collect(GCCause::_g1_humongous_allocation)`。这样做的原因是 Humongous 可能瞬间吃掉大量 Region，必须在它真正占用内存前决定是否启动标记周期；
2. **所有分配都在 `Heap_lock` 下**：没有无锁快速路径，也不存在 `G1AllocRegion` 租赁；`humongous_obj_allocate()` 通过 `G1HeapRegionManager` 找连续空闲 Region，必要时触发 `expand_and_allocate_humongous()`；
3. **失败后走同一条增量暂停**：`do_collection_pause(word_size, gc_count_before, &succeeded, GCCause::_g1_humongous_allocation)`，暂停后同样由 `satisfy_failed_allocation()` 兜底；唯一的差别是如果 GC 没被抢跑（`succeeded=false` 表示别的线程抢先完成了一次收集），Humongous 不立即无锁重试，而是回到下一次循环重新拿 `Heap_lock`。

连续 Region 的查找、扩容与 Humongous Set 维护见 [Humongous](/docs/CS/Java/JDK/JVM/GC/G1/Humongous.md)；`G1HeapRegionManager` 如何判断“连续空闲”以及如何 `expand_exact()` 见 [RegionManager](/docs/CS/Java/JDK/JVM/GC/G1/RegionManager.md)。

## Observability and Tuning

### Logs and Traces

分配路径的日志以 `gc+alloc` 与 `gc+region` 为核心，按目标选择级别即可：

```bash
# 分配慢路径、重试次数、GC 触发（log_trace / log_warning 在 gc+alloc）
-Xlog:gc+alloc=debug

# 每次 AllocRegion 的 alloc / alloc failed / retire / reuse（详细 trace 行只在非 PRODUCT 构建可见）
-Xlog:gc+alloc+region=debug

# Region 级状态迁移：ALLOC / RETIRE / REUSE / CSET / EVAC-FAILURE / MARK-RECLAIM ...
-Xlog:gc+region=trace

# PLAB 分配、其他分配与 PLAB sizing 统计
-Xlog:gc+plab=debug

# 堆扩容与缩容的 ergonomics 决策、去提交进度
-Xlog:gc+ergo+heap=debug,gc+heap=debug
```

几个读日志的抓手：

- `gc+alloc=warning` 里的 `Retried allocation ... times for ... words` 说明某个线程在 `attempt_allocation_slow()` 循环很久（由 `QueuedAllocationWarningCount` 控制告警频率，默认 0 表示关闭），常见于分配速率远高于 GC 回收速率或堆接近上限；
- `gc+alloc=debug` 里 `Attempt heap expansion (allocation request failed). Allocation request: ...B` 来自 `expand_and_allocate()`，表示 safepoint 分配失败后试图扩容；
- `gc+region=trace` 的 `G1HR ALLOC/RETIRE/REUSE` 能把 Region 从 free list 到 Eden、再到 CSet 的路径完整串起来；`EVAC-FAILURE` 则是 Evacuation 侧信号，和分配 Region 耗尽是两回事；
- `gc+alloc+region=debug` 在 mutator 分配区 release 时输出 `Mutator Allocation stats, regions: ..., wasted size: ...`，可用于判断 retained Region 与填 dummy 的浪费是否异常（`G1AllocRegion::trace` 的逐次事件在 PRODUCT 构建中被编译掉，只有 debug 构建才有 `gc+alloc+region=trace`）。

### Knobs

| 参数 | JDK 25 默认 | 与分配路径的关系 |
| :--- | :--- | :--- |
| `G1HeapRegionSize` | 0（自动） | 决定 Region 粒度、TLAB 上限与 Humongous 阈值；默认按约 2048 个 Region 自动推导，自动推导限制在 1–32 MB，显式指定在 64 位平台可更高（上限 512 MB） |
| `MinTLABSize` | 2K | 判断 mutator 分配区是否值得 retained 的下限，也是 TLAB 计算的最小尺寸 |
| `G1NewSizePercent` / `G1MaxNewSizePercent` | 5 / 60（EXPERIMENTAL） | 决定年轻代目标长度的上下界，从而影响 `should_allocate_mutator_region()` 何时拒绝分配新 Eden |
| `G1ReservePercent` | 10 | 预留空间，降低 Evacuation 时 Survivor / Old 分配区拿不到 Region 的概率；详见 [Predictions](/docs/CS/Java/JDK/JVM/GC/G1/Predictions.md) |
| `ResizePLAB` | true | 是否按 refill 次数动态调整 PLAB size；关闭后容忍 refill 次数视为无限，PLAB 大小固定 |
| `TargetPLABWastePct` | 10 | PLAB 目标浪费百分比，参与容忍 refill 次数计算 |
| `ParallelGCBufferWastePct` | 10 | 当前 PLAB 剩余空间低于该比例时才允许丢弃并申请新 PLAB |
| `G1LastPLABAverageOccupancy` | 50.0（EXPERIMENTAL） | PLAB 历史平均占用率，参与容忍 refill 次数计算 |
| `UseGCOverheadLimit` | true | 是否启用 GC 开销上限；超限时慢路径跳过 safepoint 分配并继续 Full GC，让 mutator 尽快面对 OOME |
| `GCTimeLimit` / `GCHeapFreeLimit` | 98 / 2 | 开销上限的判定阈值：长期 GC 时间占比与空闲堆占比同时越过阈值时计数 |

调参建议：

1. **先看是谁在失败**：TLAB refill 失败只说明 TLAB 太小或 Region 尾部碎片多，不代表堆不足；`gc+alloc=debug` 出现 `Successfully scheduled collection` 才是进入增量暂停；再往后出现 `Attempt heap expansion` 或 `Attempting full compaction` 才是真正的兜底。
2. **不要用 `-XX:TLABSize` 硬顶**：G1 会根据 Region 剩余空间与 `unsafe_max_tlab_alloc()` 调整 TLAB；盲目增大 TLAB 会让单线程占满 Region 尾部，增加填 dummy 的浪费。优先观察 `gc+alloc+region=debug` 的 wasted size 与 `gc+plab=debug` 的 PLAB waste。
3. **PLAB 调参优先看统计**：`gc+plab=debug` 会输出每个 destination 的 `PLAB allocation`、`other allocation` 与 `sizing`；如果 refill 次数很高而 PLAB waste 很低，说明想要更大的 PLAB，但也可能意味着晋升量很大，应先确认 Survivor / Old 空间是否充足。
4. **OOM 前先确认是不是 overhead limit**：若日志出现 `GC Overhead Limit exceeded too often` 或 `Attempting maximal full compaction clearing soft references`，优先检查是否堆太小 / 存活对象太多导致 GC 时间占比长期超过 98%；此时加大 `-Xmx` 或减少存活对象比调 `G1ReservePercent` 更直接。
5. **Region 大小与 Humongous 的联动**：把 Region 调大能减少 Humongous 数量，但会让每个 Region 的回收粒度变粗、TLAB 上限变大；调整前先按 [RegionManager](/docs/CS/Java/JDK/JVM/GC/G1/RegionManager.md) 的公式核算目标堆下的 Region 数量与单个 Humongous 的占用。

## Links

- [G1 枢纽页](/docs/CS/Java/JDK/JVM/GC/G1.md)
- [RegionManager](/docs/CS/Java/JDK/JVM/GC/G1/RegionManager.md)
- [Evacuation](/docs/CS/Java/JDK/JVM/GC/G1/Evacuation.md)
- [Humongous](/docs/CS/Java/JDK/JVM/GC/G1/Humongous.md)
- [Predictions](/docs/CS/Java/JDK/JVM/GC/G1/Predictions.md)
- [Full GC](/docs/CS/Java/JDK/JVM/GC/G1/FullGC.md)

## References

1. [OpenJDK g1Allocator.cpp（JDK 25）](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/hotspot/share/gc/g1/g1Allocator.cpp)
2. [OpenJDK g1AllocRegion.cpp（JDK 25）](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/hotspot/share/gc/g1/g1AllocRegion.cpp)
3. [OpenJDK g1CollectedHeap.cpp（JDK 25）](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/hotspot/share/gc/g1/g1CollectedHeap.cpp)
4. [OpenJDK memAllocator.cpp（JDK 25）](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/hotspot/share/gc/shared/memAllocator.cpp)
5. [HotSpot Virtual Machine Garbage Collection Tuning Guide - G1](https://docs.oracle.com/en/java/javase/11/gctuning/garbage-first-garbage-collector.html)