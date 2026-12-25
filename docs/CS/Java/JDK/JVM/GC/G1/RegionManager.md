## Introduction

把 G1 的堆想成一排等大的 Region：`G1HeapRegionSize` 决定一格多大，`-Xmx` 决定最多能划出多少格。`G1HeapRegionManager` 负责的不是“这一轮 GC 该回收谁”，而是更底层的物业账本：**哪些格子的物理页已经提交、哪些格子可以分配、空闲格子排在哪、哪些空闲格子可以还给操作系统**。

它同时管理四样东西：

- **Region 身份表 `_regions`**：地址到 `G1HeapRegion*` 的 O(1) 映射，以及每个 Region 的元数据对象；
- **四套空间映射器**：Java 堆、并发标记位图、Block Offset Table、Card Table 各自按 Region 粒度提交与去提交；
- **三态提交图 `_committed_map`**：记录每个 Region 是 Uncommitted、Active 还是 Inactive；
- **空闲链表 `_free_list`**：一条按 `hrm_index` 有序的双端链表，所有可分配 Region 都从这里取，回收后的 Region 也还到这里。

GC 策略（年轻代多大、CSet 选谁）由 `G1Policy` 决定；`G1HeapRegionManager` 只回答“有没有、给哪个、能不能还”。理解了这条边界，就能解释为什么缩容只是把 Region 标成 Inactive、为什么后台线程会延迟去提交、以及为什么 Humongous 分配需要在这里找连续区间。

<div style="text-align: center;">

![G1HeapRegionManager 结构](./img/g1-region-manager-sketch.svg)

</div>

<p style="text-align: center;">图 1. G1HeapRegionManager 结构：左侧是 1 MB Region 在 4 KB OS 页上的四套映射（堆与标记位图是“Region 大于提交粒度”，BOT 与卡表是“Region 小于提交粒度”）；中间是三态提交图与扩缩容迁移；右侧是扩容量、shrink 只标 Inactive、service thread 分批 uncommit 的异步归还，以及扩容量与后台去提交在共享 OS 页上的竞态处理。</p>

## Address Space and Region Sizing

### G1HeapRegionSize Ergonomics

Region 大小由 `G1HeapRegion::setup_heap_region_size()` 在 VM 初始化时一次性确定。自动模式下（`G1HeapRegionSize=0`），目标是约 2048 个 Region：先用最大堆 `/ 2048` 取候选值，夹在 `[1 MB, 32 MB]` 内，再向上取整为 2 的幂，最后再夹到全局允许范围 `[1 MB, 512 MB]`（64 位平台）。显式指定 `-XX:G1HeapRegionSize` 时跳过自动推导，但仍要满足 2 的幂与全局上下界。

```cpp
// src/hotspot/share/gc/g1/g1HeapRegion.cpp（JDK 25 摘录）
void G1HeapRegion::setup_heap_region_size(size_t max_heap_size) {
  size_t region_size = G1HeapRegionSize;
  // G1HeapRegionSize = 0 means decide ergonomically.
  if (region_size == 0) {
    region_size = clamp(max_heap_size / G1HeapRegionBounds::target_number(),
                        G1HeapRegionBounds::min_size(),
                        G1HeapRegionBounds::max_ergonomics_size());
  }

  // Make sure region size is a power of 2. Rounding up since this
  // is beneficial in most cases.
  region_size = round_up_power_of_2(region_size);

  // Now make sure that we don't go over or under our limits.
  region_size = clamp(region_size, G1HeapRegionBounds::min_size(), G1HeapRegionBounds::max_size());

  // Now, set up the globals.
  guarantee(LogOfHRGrainBytes == 0, "we should only set it once");
  LogOfHRGrainBytes = log2i_exact(region_size);

  guarantee(GrainBytes == 0, "we should only set it once");
  GrainBytes = region_size;
```

常量定义在 `g1HeapRegionBounds.hpp`：`MIN_REGION_SIZE=1 MB`、`MAX_ERGONOMICS_SIZE=32 MB`、`MAX_REGION_SIZE=512 MB`（`LP64`）、`TARGET_REGION_NUMBER=2048`。自动推导的几个典型结果：

| 最大堆 `-Xmx` | `MaxHeapSize / 2048` | 自动 Region 大小 | Region 数量上限（约为） |
| :--- | :--- | :--- | :--- |
| 4 GB | 2 MB | 2 MB | 2048 |
| 16 GB | 8 MB | 8 MB | 2048 |
| 32 GB | 16 MB | 16 MB | 2048 |
| 64 GB | 32 MB | 32 MB | 2048 |
| 128 GB | 64 MB → 夹到 32 MB | 32 MB | 4096 |

因此“自动 Region 大小”并不保证 Region 数永远不超过 2048；超过 64 GB 后受 `MAX_ERGONOMICS_SIZE=32 MB` 限制，Region 数会随之增长。Region 越大，单个 Humongous 的门槛（Region 一半）越高、Region 数越少；但回收粒度和 TLAB 上限也越大，详见 [Allocation](/docs/CS/Java/JDK/JVM/GC/G1/Allocation.md)。

### O(1) Address Lookup and Region Identity

`_regions` 的类型是 `G1HeapRegionTable : public G1BiasedMappedArray<G1HeapRegion*>`。它把整段预留堆地址按 `GrainBytes` 对齐成 2 的幂，因此 `addr_to_region(addr)` 只需减去基址、右移 `LogOfHRGrainBytes` 就能拿到数组下标——没有二分、没有遍历。`hrm_index` 就是 Region 在数组中的下标，相邻 Region 在地址上也必须首尾相接：

```cpp
// src/hotspot/share/gc/g1/g1HeapRegionManager.hpp（JDK 25 摘录，注释）
// G1HeapRegions are kept in the _regions array in address order. A region's
// index in the array corresponds to its index in the heap (i.e. 0 is the
// region at the bottom of the heap, 1 is the one after it, etc.). Two
// regions that are consecutive in the array should also be adjacent in the
// address space (i.e. region(i).end() == region(i+1).bottom().
//
// We create a G1HeapRegion when we commit the region's address space
// for the first time. When we uncommit the address space of a
// region we retain the G1HeapRegion to be able to re-use it in the
// future (in case we recommit it).
```

由此派生三条重要性质：

- **Region 对象延迟创建、去提交后保留**：第一次提交某 Region 时才 `new_heap_region(hrm_index)` 并写入 `_regions`；去提交只释放物理页，不销毁 `G1HeapRegion`，也不清空数组槽位，所以下次复用无需重新分配元数据。`_next_highest_used_hrm_index` 记录“已创建过 `G1HeapRegion` 的最高 `hrm_index + 1`”，用作许多遍历和校验的上界；
- **`is_available(index)` 等价于 `_committed_map.active(index)`**：只有 Active 的 Region 才可能出现在 free list、被 `at(index)` 接受、才能被 GC 或 mutator 分配；Inactive 与 Uncommitted 都不算可用；
- **`at(index)` 有断言、`at_or_null(index)` 返回 null**：很多遍历直接跳过高地址未创建的区域或不可用 Region，避免为了找 Region 去触碰未提交页。

启动时的初始提交（对应 `-Xms`）也走扩容入口：`G1CollectedHeap::initialize()` 在四个映射器就绪后调用 `expand(init_byte_size, _workers)` → `_hrm.expand_by(...)`，把初始 Region 提交并放入 free list。

## Four Mappers and Committed Auxiliary Memory

G1 的辅助结构不是按 `-Xmx` 全量提交，而是和堆 Region 一起按需提交。`G1CollectedHeap::initialize()` 为四个结构分别预留虚拟地址、创建 `G1RegionToSpaceMapper`：

| 结构 | 创建时传入的翻译因子 | 1 MB Region 对应的辅助内存（4 KB OS 页） | 映射器类型 |
| :--- | :--- | :--- | :--- |
| Java 堆 `heap_storage` | `1` | 1 MB | `LargerThanCommitSizeMapper` |
| 并发标记位图 `bitmap_storage` | `G1CMBitMap::heap_map_factor()` = 64 | 16 KB | `LargerThanCommitSizeMapper` |
| Block Offset Table `bot_storage` | `G1BlockOffsetTable::heap_map_factor()` = 512 | 2 KB | `SmallerThanCommitSizeMapper` |
| Card Table `cardtable_storage` | `G1CardTable::heap_map_factor()` = 512 | 2 KB | `SmallerThanCommitSizeMapper` |

翻译因子的含义是“**多少字节堆对应辅助结构 1 字节**”：标记位图 1 bit 标记 8 字节（一个 mark word），所以 1 字节位图覆盖 64 字节堆；BOT 与卡表都是 1 字节覆盖一个 512 字节 card。`G1RegionToSpaceMapper::create_mapper()` 根据 `region_granularity >= page_size * commit_factor` 在两种实现中选择：

```cpp
// src/hotspot/share/gc/g1/g1RegionToSpaceMapper.cpp（JDK 25 摘录）
G1RegionToSpaceMapper* G1RegionToSpaceMapper::create_mapper(ReservedSpace rs,
                                                            size_t actual_size,
                                                            size_t page_size,
                                                            size_t region_granularity,
                                                            size_t commit_factor,
                                                            MemTag mem_tag) {
  if (region_granularity >= (page_size * commit_factor)) {
    return new G1RegionsLargerThanCommitSizeMapper(rs, actual_size, page_size, region_granularity, commit_factor, mem_tag);
  } else {
    return new G1RegionsSmallerThanCommitSizeMapper(rs, actual_size, page_size, region_granularity, commit_factor, mem_tag);
  }
}
```

### Larger-Than-Commit vs Smaller-Than-Commit Mapper

**`G1RegionsLargerThanCommitSizeMapper`（一个 Region 跨多个 OS 页）**：`_pages_per_region = region_granularity / (page_size * commit_factor)`。提交一个 Region 就是提交连续 `_pages_per_region` 个 OS 页；如果堆映射，还会按 Region 粒度请求 NUMA 放置内存；`AlwaysPreTouch` 打开时 worker 会并行预触碰这些页。去提交时一次性 uncommit 这一整段页，并清除 `_region_commit_map`。

**`G1RegionsSmallerThanCommitSizeMapper`（一个 OS 页覆盖多个 Region）**：`_regions_per_page = (page_size * commit_factor) / region_granularity`。它不能按 Region 单独 `mprotect`/`uncommit` 物理页，只能共享整页：

- 维护 `_region_commit_map` 和一把 `_lock`（`Mutex::service-3`，名为 `G1Mapper_lock`），因为 Humongous 分配触发的线程级扩容和 service thread 的异步去提交可能同时操作**共享同一 OS 页的不同 Region**；
- `commit_regions()` 对每个涉及的页先查 `is_page_committed(page)`（查看页内是否已有 Region 位被置位）；只有页从未提交时才真正 `_storage.commit(page, 1)`，并做 NUMA `request_memory_on_node()`；随后在锁内设置本段 Region 的提交位；
- `uncommit_regions()` 先在锁内清除本段 Region 的提交位，再逐页检查：只有当该页内**没有任何 Region 仍处于提交状态**时才真正 `_storage.uncommit(page, 1)`。

这就是为什么“BOT / 卡表的去提交往往滞后于堆 Region”：一个 2 MB 的 BOT 页覆盖两个 1 MB Region，只有当同一页上的两个 Region 都被 shrink 并最终去提交之后，物理页才会真正归还。反过来，如果先提交了 Region A，再提交同一页上的 Region B，第二次提交只会更新位图，不会再调用一次 `mprotect`。

## Three-State Committed Map and Lock Protocol

`G1CommittedRegionMap` 用两张 `CHeapBitMap`（`_active`、`_inactive`）和两个计数器（`_num_active`、`_num_inactive`）描述一个 Region 的三种状态。注意它的“committed”是“**物理页已提交**”的语义：Active 和 Inactive 都算已提交，只有 Uncommitted 没有提交。

```cpp
// src/hotspot/share/gc/g1/g1CommittedRegionMap.hpp（JDK 25 摘录，注释）
// The G1CommittedRegionMap keeps track of which regions are currently committed.
// It tracks both regions ready for use and if there are any regions ready for
// uncommit. We basically have three states. Uncommitted, Active, Inactive. All
// regions that are either Active or Inactive are committed.
//
// State transitions:
//   Uncommitted -> Active      (activate())
//   Active      -> Inactive    (deactivate())
//   Inactive    -> Active      (reactivate())
//   Inactive    -> Uncommitted (uncommit())
```

| 状态 | 物理页已提交？ | `is_available()`？ | 含义与去向 |
| :--- | :--- | :--- | :--- |
| Uncommitted | 否 | 否 | 从未提交或已被后台任务去提交；`_regions` 中可能已有 `G1HeapRegion` 对象，也可能是 null；只能经 `expand()` 提交后变成 Active |
| Active | 是 | 是 | 可用 Region；要么在 free list，要么已被分配为 Eden / Survivor / Old / Humongous；可被 `deactivate()` 标成 Inactive |
| Inactive | 是 | 否 | 已无对象、已从 Region Set 移除，等待去提交；可在被去提交前经 `reactivate()` 零 mmap 成本恢复成 Active，也可经后台任务 `uncommit()` 变成 Uncommitted |

四类操作分别维护不同的锁协议（`G1CommittedRegionMap::guarantee_mt_safety_active()` / `guarantee_mt_safety_inactive()`）：

| 被修改的位图 | safepoint 内允许 | safepoint 外必须持有 |
| :--- | :--- | :--- |
| `_active` | VM thread，或持 `FreeList_lock` 的 GC worker | `Heap_lock` |
| `_inactive` | VM thread，或持 `FreeList_lock` 的 GC worker | `Uncommit_lock` |

之所以把 `_inactive` 单独配一个 `Uncommit_lock`，是因为后台 `G1UncommitRegionTask` 在 safepoint 之外运行；它可能与另一个线程的 Humongous 扩容共享 OS 页，于是需要 `Uncommit_lock` 保护“Inactive → Uncommitted”的状态迁移，再由映射器的 `_lock` 保护真正的页级 `mprotect`。这也意味着调用方必须保持一致的加锁顺序，不能让扩容线程与去提交线程互相等待对方持有的锁。

> [!NOTE]
> `G1HeapRegionManager` 的两个计数接口命名容易混淆：`num_committed_regions()` 实际返回 `_committed_map.num_active()`（可用 Region 数）；`num_inactive_regions()` 返回 `max_num_regions() - num_committed_regions()`，也就是“**所有非 Active**”的 Region 数（包含从未提交的 Uncommitted 和等待去提交的 Inactive）。判断是否“还有待去提交 Region”要看 `has_inactive_regions()`，它用的是 `_committed_map.num_inactive() > 0`，这才是真正处于 Inactive 的个数。

## Expand, Activate and Reactivate

### expand and expand_by

扩容的最小闭环是 `expand(start, num_regions)`：先把四个映射器在同一区间提交，再为缺失的 `G1HeapRegion` 创建对象，最后 `activate_regions()` 更新提交图并初始化 Region、插入 free list。

```cpp
// src/hotspot/share/gc/g1/g1HeapRegionManager.cpp（JDK 25 摘录）
void G1HeapRegionManager::expand(uint start, uint num_regions, WorkerThreads* pretouch_workers) {
  commit_regions(start, num_regions, pretouch_workers);
  for (uint i = start; i < start + num_regions; i++) {
    G1HeapRegion* hr = _regions.get_by_index(i);
    if (hr == nullptr) {
      hr = new_heap_region(i);
      OrderAccess::storestore();
      _regions.set_by_index(i, hr);
      _next_highest_used_hrm_index = MAX2(_next_highest_used_hrm_index, i + 1);
    }
    G1HeapRegionPrinter::commit(hr);
  }
  activate_regions(start, num_regions);
}
```

`commit_regions()` 依次调用 `_heap_mapper`、`_bitmap_mapper`、`_bot_mapper`、`_cardtable_mapper` 的 `commit_regions()`；`activate_regions()` 先 `_committed_map.activate(start, start + num_regions)`，再 `initialize_regions()`：对每个 Region 调 `hr->initialize()`（复位 `_top` 到 `bottom`、清 humongous/pinned 等状态）、按 `G1NUMA::index_for_region(hr)` 设置节点索引、`insert_into_free_list(hr)`，最后打印 `G1HR ACTIVE`。

上层 `expand_by(num_regions)` 的顺序体现了 G1 对“待去提交 Region”的复用意图：

```cpp
// src/hotspot/share/gc/g1/g1HeapRegionManager.cpp（JDK 25 摘录）
uint G1HeapRegionManager::expand_by(uint num_regions, WorkerThreads* pretouch_workers) {
  assert(num_regions > 0, "Must expand at least 1 region");

  // First "undo" any requests to uncommit memory concurrently by
  // reverting such regions to being available.
  uint expanded = expand_inactive(num_regions);

  // Commit more regions if needed.
  if (expanded < num_regions) {
    expanded += expand_any(num_regions - expanded, pretouch_workers);
  }

  verify_optional();
  return expanded;
}
```

- **先 `expand_inactive()`**：按 `next_inactive_range()` 找 Inactive 区间，逐个 `reactivate_regions()`。这相当于撤销后台去提交请求，**不需要重新 mmap**，只清除旧的辅助数据并重新初始化 Region；
- **再 `expand_any()`**：此时已没有 Inactive 区间，`next_committable_range()` 找的是尚未提交的连续区间，逐段 `expand()`；
- 这样，后台去提交任务如果还没来得及把某 Region 退还，而应用突然需要扩容，G1 会优先“反悔”把 Inactive 拿回来用，而不是花系统调用去提交新的物理页。

`reactivate_regions()` 与 `activate_regions()` 的关键区别是它会先调用 `clear_auxiliary_data_structures()`：通知标记位图、BOT 的 listener 对这段 range 做 `signal_mapping_changed()`，相当于把旧的标记/BOT 数据视为脏数据并清理；之后 `_committed_map.reactivate()` + `initialize_regions()`。相反，`deactivate_regions()` 只是把 Region 的 `node_index` 设成 `UnknownNodeIndex`、打印 `G1HR INACTIVE`，并在 `_committed_map` 里从 Active 改成 Inactive，**不触碰任何物理页**。

### expand_exact, Humongous and Preferred NUMA Node

`expand_by()` 适合“任意位置给若干 Region”的常规扩容；但有两类调用方对位置有要求：

1. **Humongous 连续分配**：`G1HeapRegionManager::allocate_humongous_allow_expand()` 先在 `[0, max_num_regions)` 里按 first-fit 找一段长度 `num_regions` 的候选区间（可用 Region 必须空闲，不可用 Region 视为可扩），然后调用 `expand_exact(candidate, num_regions, workers)` 把区间内每个 Region 逐个变成可用并留在 free list，最后 `allocate_free_regions_starting_at()` 整段取走；
2. **NUMA 偏好节点扩容**：`expand_on_preferred_node()` 从可用 Region 中扫描 `is_on_preferred_index(i, preferred_node_index)` 的候选，找到后调用 `expand_exact(i, 1)`，用于 GC 分配区在 `do_expand=true` 路径下尽量在本地节点扩容。

`expand_exact(start, num_regions)` 的核心是逐个 Region 处理，且允许与后台去提交并发：

```cpp
// src/hotspot/share/gc/g1/g1HeapRegionManager.cpp（JDK 25 摘录）
void G1HeapRegionManager::expand_exact(uint start, uint num_regions, WorkerThreads* pretouch_workers) {
  assert(num_regions != 0, "Need to request at least one region");
  uint end = start + num_regions;

  for (uint i = start; i < end; i++) {
    // First check inactive. If the regions is inactive, try to reactivate it
    // before it get uncommitted by the G1SeriveThread.
    if (_committed_map.inactive(i)) {
      // Need to grab the lock since this can be called by a java thread
      // doing humongous allocations.
      MutexLocker uc(Uncommit_lock, Mutex::_no_safepoint_check_flag);
      // State might change while getting the lock.
      if (_committed_map.inactive(i)) {
        reactivate_regions(i, 1);
      }
    }
    // Not else-if to catch the case where the inactive region was uncommitted
    // while waiting to get the lock.
    if (!_committed_map.active(i)) {
      expand(i, 1, pretouch_workers);
    }

    assert(at(i)->is_free(), "Region must be free at this point");
  }

  verify_optional();
}
```

注释里的 “Not else-if” 是并发正确性的关键：拿到 `Uncommit_lock` 后如果该 Region 已经被 service thread 去提交，`_committed_map.active(i)` 仍为 false，于是第二个 `if` 会走 `expand(i, 1)` 重新提交，而不是误以为刚才的 reactivate 已经生效。

## Free List: Single Ordered List with Two-End Allocation

### One List, Head for Old and Tail for Young

JDK 25 的 `G1HeapRegionManager` 只有一条主 `G1FreeRegionList _free_list`。它是按 `hrm_index` 升序维护的双端链表，成员包括 `_head`、`_tail` 和 `_last`（用于加速连续有序插入）。`_free_list` 还带一个可选的 NUMA `NodeInfo`，只在多活动节点时初始化，记录每个节点的空闲 Region 数；它**不是**每个节点一条独立链表。

`allocate_free_region(type, requested_node_index)` 决定从哪一端取、要不要优先满足 NUMA 请求：

```cpp
// src/hotspot/share/gc/g1/g1HeapRegionManager.cpp（JDK 25 摘录）
G1HeapRegion* G1HeapRegionManager::allocate_free_region(G1HeapRegionType type, uint requested_node_index) {
  G1HeapRegion* hr = nullptr;
  bool from_head = !type.is_young();
  G1NUMA* numa = G1NUMA::numa();

  if (requested_node_index != G1NUMA::AnyNodeIndex && numa->is_enabled()) {
    // Try to allocate with requested node index.
    hr = _free_list.remove_region_with_node_index(from_head, requested_node_index);
  }

  if (hr == nullptr) {
    // If there's a single active node or we did not get a region from our requested node,
    // try without requested node index.
    hr = _free_list.remove_region(from_head);
  }

  if (hr != nullptr) {
    assert(hr->next() == nullptr, "Single region should not have next");
    assert(is_available(hr->hrm_index()), "Must be committed");

    if (numa->is_enabled() && hr->node_index() < numa->num_active_nodes()) {
      numa->update_statistics(G1NUMAStats::NewRegionAlloc, requested_node_index, hr->node_index());
    }
  }

  return hr;
}
```

行为要点：

- **Young 从尾部取，非 Young 从头部取**（`from_head = !type.is_young()`）。Eden、Survivor 属于 Young，从链表尾（高地址端）取；Old、单 Region Humongous 从链表头（低地址端）取。这样短命的 Eden 更集中地分布在高地址端，年轻代回收后尾部更容易空出连续段供 `shrink_by()` 回收；长期存活的 Old 与 Humongous 则优先占据低地址端，减少缩容时把存活 Region 隔在中间的情况；
- **NUMA 请求是软约束**：先尝试 `remove_region_with_node_index(from_head, requested_node_index)`；拿不到就退回 `remove_region(from_head)` 从任意节点取，并记录 `G1NUMAStats::NewRegionAlloc` 统计。注意参数 `requested_node_index` 可以是 `G1NUMA::AnyNodeIndex`，此时第一步直接跳过；
- **Region 类型在拿到 Region 之后才由调用方设置**：`allocate_free_region` 只负责从链表中摘出一个可用 Region；变成 Eden、Survivor、Old、Humongous 的元数据更新在 `G1CollectedHeap::new_mutator_alloc_region()`、`new_gc_alloc_region()` 或 `humongous_obj_allocate()` 中完成，见 [Allocation](/docs/CS/Java/JDK/JVM/GC/G1/Allocation.md) 与 [Humongous](/docs/CS/Java/JDK/JVM/GC/G1/Humongous.md)。

### Contiguous Search and Free List Rebuild

Humongous 需要连续 N 个 Region，`G1HeapRegionManager` 提供了两条查找路径：

- `find_contiguous_in_free_list(num_regions)`：只遍历已提交且 Active 的区间（`next_active_range()` 分段），每个区间内调用 `find_contiguous_in_range()` 做 first-fit。要求区间内的 Region **可用且空闲**；如果遇到可用但非空闲的 Region，当前候选窗口就整体右移重试；
- `find_contiguous_allow_expand(num_regions)`：先检查 `num_regions <= num_available_regions()`（可用空闲 + 未 Active 的总数），再用 `find_contiguous_in_range(0, max_num_regions(), num_regions)` 在整个预留空间里找；不可用的 Region 直接视为可扩候选，因此可以在“已提交空闲段 + 尚未提交段”之间拼出连续区间，之后再 `expand_exact()` 补齐。源码注释明确说该策略是 first-fit。

> [!NOTE]
> 旧资料里常见的“三条并行 free list（Young/Old/Humongous）”“Region 退休列表”在 JDK 25 已不成立。现在只有一条主 `_free_list`，GC 并行阶段如果需要临时收集空闲 Region，会使用 worker 本地 `G1FreeRegionList`，最后有序合并回主表。

并行重建主链表的入口是 `G1HeapRegionManager::rebuild_free_list(workers)`，由 `G1CollectedHeap::rebuild_free_region_list()` 在 Young GC 收尾阶段调用。流程是：

1. `_free_list.abandon()` 丢弃旧链表链接（不删除 Region 对象）；
2. 计算 worker 数 `clamp(max_num_regions(), 1, workers->active_workers())`，每个 `G1RebuildFreeListTask` worker 扫描一段 `[start, end)`，把 `region->is_free()` 的 Region `unlink_from_list()` 后 `add_to_tail()` 进自己的本地链表；
3. 主线程按 worker 编号顺序把各本地链表 `append_ordered()` 合并回主 `_free_list`，并记录 `serial_time` 到 `GCPhaseTimes::RebuildFreeList` 相关统计。

注意 `G1CollectedHeap::shrink()` 走的是另一条路径：它先 `remove_all_free_regions()` 清空主链表，再 `shrink_helper()` 把尾部空 Region 标 Inactive，最后 `rebuild_region_sets(true)` 遍历所有堆 Region，把仍为空的 Region 通过 `insert_into_free_list()` 重新插入主链表；此时不需要 worker 并行重建。

### Parallel Iteration and G1HeapRegionClaimer

GC worker 并行遍历 Region 时不能重复处理同一个 Region。`G1HeapRegionClaimer` 是配套的轻量声明器：

- 长度取 `_next_highest_used_hrm_index`，而非 `max_num_regions()`，避免为从未创建过的 Region 分配 claim 位；
- `_claims` 数组用 `Unclaimed=0` / `Claimed=1`；`claim_region(index)` 用 `Atomic::cmpxchg(Unclaimed, Claimed)` 抢归属，抢到的 worker 才执行 closure；
- `offset_for_worker(worker_id) = n_regions * worker_id / n_workers`，让每个 worker 从不同起点开始轮转扫描，降低所有 worker 同时争抢低编号 Region 的概率；
- `par_iterate()` 会跳过 `!is_available(index)` 的 Region，也会跳过已被其他 worker claim 的 Region；如果 closure 返回 true（提前终止），该 worker 直接返回。

## Shrink and Asynchronous Uncommit

### shrink_by Deactivates Only

缩容只在**完整收集或 Remark 之后**触发：`G1CollectedHeap::prepare_for_mutator_after_full_collection()` 和 `G1ConcurrentMark::cleanup()` 都会调用 `resize_heap_if_necessary()`；后者根据 `G1HeapSizingPolicy::full_collection_resize_amount()` 结合 `MinHeapFreeRatio`（默认 40）与 `MaxHeapFreeRatio`（默认 70）决定扩容、缩容或不调整。普通 Young GC 之后只调用 `expand_heap_after_young_collection()` 做可能的扩容，**不缩容**。

`G1CollectedHeap::shrink(shrink_bytes)` 的顺序是：`verify_region_sets_optional()` → `abandon_gc_alloc_regions()` → `_hrm.remove_all_free_regions()` → `shrink_helper()`（调用 `_hrm.shrink_by()`）→ `rebuild_region_sets(true)` → verify。`shrink_by()` 从最高已用 Region 向前扫描，只找**高地址端连续的空闲可用 Region**：

```cpp
// src/hotspot/share/gc/g1/g1HeapRegionManager.cpp（JDK 25 摘录）
uint G1HeapRegionManager::shrink_by(uint num_regions_to_remove) {
  assert(num_committed_regions() > 0, "the region sequence should not be empty");
  assert(num_committed_regions() <= _next_highest_used_hrm_index, "invariant");
  assert(_next_highest_used_hrm_index > 0, "we should have at least one region committed");
  assert(num_regions_to_remove < num_committed_regions(), "We should never remove all regions");

  if (num_regions_to_remove == 0) {
    return 0;
  }

  uint removed = 0;
  uint cur = _next_highest_used_hrm_index;
  uint idx_last_found = 0;
  uint num_last_found = 0;

  while ((removed < num_regions_to_remove) &&
      (num_last_found = find_empty_from_idx_reverse(cur, &idx_last_found)) > 0) {
    uint to_remove = MIN2(num_regions_to_remove - removed, num_last_found);

    shrink_at(idx_last_found + num_last_found - to_remove, to_remove);

    cur = idx_last_found;
    removed += to_remove;
  }

  verify_optional();

  return removed;
}
```

`find_empty_from_idx_reverse()` 从 `cur` 往前找“可用且 `is_empty()`”的连续段，找到后返回段长和起点；`shrink_at()` 在断言每个 Region 都满足 `is_available && is_empty && is_free` 后调用 `deactivate_regions()`，把这一段标为 Inactive。于是：

- **`shrink_by()` 返回的移除数可能小于请求值**：如果尾部有空闲段，但更靠前的位置夹着 Old / Humongous / 正在使用的 Region，扫描就停在那里；`removed` 只累计真正连续的尾部空闲段；
- **不能把所有 Region 都缩掉**：断言 `num_regions_to_remove < num_committed_regions()`，且 shrink 只会在至少保留一个 Active Region 的前提下工作；
- **shrink 并不立即还内存**：`deactivate_regions()` 只改 `_committed_map` 和 `node_index`，物理页仍 committed，因此这个阶段被称为“**标记为可去提交**”；日志里的 `Uncommittable regions after shrink: N` 指的就是 N 个 Inactive Region。

### G1UncommitRegionTask: 128 MB, 100 ms and 10 ms

真正把物理页还给操作系统的是 `G1UncommitRegionTask`，它注册在 `G1ServiceThread` 上。常量与调度都很克制：

| 常量 | 值 | 含义 |
| :--- | :--- | :--- |
| `UncommitSizeLimit` | `128 * M` | 每轮最多去提交 128 MB 堆；换算成 Region 数 `128 MB / G1HeapRegionSize` 后作为本轮 limit |
| `UncommitInitialDelayMs` | 100 ms | GC 触发 `enqueue()` 后首次执行的延迟 |
| `UncommitTaskDelayMs` | 10 ms | 一轮没去提交完时的重调度间隔 |

```cpp
// src/hotspot/share/gc/g1/g1UncommitRegionTask.hpp（JDK 25 摘录）
class G1UncommitRegionTask : public G1ServiceTask {
  // Each execution of the uncommit task is limited to uncommit at most 128M.
  // This limit is small enough to ensure that the duration of each invocation
  // is short, while still making reasonable progress.
  static const uint UncommitSizeLimit = 128 * M;
  // Initial delay in milliseconds after GC before the regions are uncommitted.
  static const uint UncommitInitialDelayMs = 100;
  // The delay between two uncommit task executions.
  static const uint UncommitTaskDelayMs = 10;
```

`enqueue()` 只能在 safepoint 由 VM thread 调用：若任务当前不活跃，就把 `_active` 置 true 并 `schedule_task(task, UncommitInitialDelayMs)`；若已经活跃（正在等延迟或正在跑），直接忽略，避免重复入队。`execute()` 在 `SuspendibleThreadSetJoiner` 中运行——service thread 加入 suspendible thread set 后，GC 进入 safepoint 时它会在安全检查点主动让出，不会和 STW 暂停争抢或阻塞 VM thread：

```cpp
// src/hotspot/share/gc/g1/g1UncommitRegionTask.cpp（JDK 25 摘录）
void G1UncommitRegionTask::execute() {
  assert(_active, "Must be active");

  // Translate the size limit into a number of regions. This cannot be a
  // compile time constant because G1HeapRegionSize is set ergonomically.
  static const uint region_limit = (uint) (UncommitSizeLimit / G1HeapRegionSize);

  // Prevent from running during a GC pause.
  SuspendibleThreadSetJoiner sts;
  G1CollectedHeap* g1h = G1CollectedHeap::heap();

  Ticks start = Ticks::now();
  uint uncommit_count = g1h->uncommit_regions(region_limit);
  Tickspan uncommit_time = (Ticks::now() - start);

  if (uncommit_count > 0) {
    report_execution(uncommit_time, uncommit_count);
  }

  // Reschedule if there are more regions to uncommit, otherwise
  // change state to inactive.
  if (g1h->has_uncommittable_regions()) {
    // Delay to avoid starving application.
    schedule(UncommitTaskDelayMs);
  } else {
    // Nothing more to do, change state and report a summary.
    set_active(false);
    report_summary();
    clear_summary();
  }
}
```

`uncommit_regions(region_limit)` → `G1HeapRegionManager::uncommit_inactive_regions(limit)`：在 `Uncommit_lock` 下循环取 `next_inactive_range(offset)`，把每个连续 Inactive 区间裁剪到不超过剩余 limit，然后调用 `uncommit_regions(start, n)`：对四个映射器执行 uncommit（Small mapper 只在共享页上所有 Region 都清位后才真正 unmap），最后 `_committed_map.uncommit(start, end)`。

当某轮未完成时，任务会以 10 ms 间隔继续；全部完成后置 `_active=false`，打印 `Concurrent Uncommit Summary`。之所以要分出 `UncommitInitialDelayMs=100` 和 `UncommitTaskDelayMs=10`，是因为**刚缩容后应用可能马上又需要扩容**：100 ms 的初始窗口给了扩容线程“反悔”的机会，通过 `expand_inactive()` 直接 reactivate 而不用重新 mmap；而一旦开始去提交，就按 128 MB 小块快速推进，完成一批再让出 CPU。

`uncommit_regions_if_necessary()` 只会在两处被调用：

- `G1CollectedHeap::prepare_for_mutator_after_full_collection()`：Full GC 结束、`resize_heap_if_necessary()` 之后；
- `G1ConcurrentMark::cleanup()`：并发周期 Remark/Cleanup 结束、`resize_heap_if_necessary()` 之后。

也就是说，**缩容/去提交的驱动力是 Full GC 或并发周期结束时的容量决策**；JDK 12 的 [JEP 346](https://openjdk.org/jeps/346) 引入的周期性 GC，也只是在应用空闲时按 `G1PeriodicGCInterval` 触发并发周期，最终仍汇聚到这条 `resize_heap_if_necessary() → shrink → enqueue uncommit` 路径上。若要使空闲服务主动归还内存，需要开启 `-XX:G1PeriodicGCInterval`（默认 0 表示关闭），并视需要配置 `G1PeriodicGCSystemLoadThreshold`（默认 0.0，不检查系统负载）与 `G1PeriodicGCInvokesConcurrent`（默认 true，走并发周期而非 Full GC）。

### Race between Reactivation and Uncommit

扩容与去提交之间有三个并发交叉点：

1. **扩容先看到 Inactive**：`expand_by()` 的 `expand_inactive()` 直接 `reactivate_regions()`，不需要拿 `Uncommit_lock`（它在 safepoint 或持锁上下文运行；具体由 `_committed_map.reactivate()` 的锁协议保证），服务线程还没开始去提交，零成本复用；
2. **`expand_exact()` 与后台去提交竞争**：`expand_exact()` 检查到 Region 为 Inactive 后拿 `Uncommit_lock`，拿到锁后发现仍为 Inactive 就 reactivate；如果等待锁期间 service thread 已把它 uncommit，则 `!active(i)` 成立，第二个 `if` 走 `expand(i, 1)` 重新提交。两次检查之间状态变化不会导致“以为已激活但实际不可用”；
3. **共享 OS 页上的交错**：Small mapper 自己持有 `_lock`；即使一个线程在 reactivate Region A、另一个线程在 uncommit Region B，只要 A 和 B 共享同一 OS 页，mapper 的锁也会串行化“改位图 + mprotect”两步，保证物理页不会在 A 仍处于提交状态时被整个 unmap。

这三层保护解释了 `G1HeapRegionManager::verify()` 里的不变式：`num_committed_regions() <= _next_highest_used_hrm_index <= max_num_regions()`；并且任意两个连续的 Active Region 在地址上必须满足前一个的 `end()` 等于后一个的 `bottom()`。Inactive / Uncommitted 的空洞则允许存在——这正是 Region 化堆能非连续提交的原因。

## Observability and Tuning

### Logs and Verification

```bash
# Region 生命周期事件：COMMIT / ACTIVE / INACTIVE / UNCOMMIT，以及 ALLOC / RETIRE / REUSE / CSET
-Xlog:gc+region=trace

# 堆扩容、缩容与 "Uncommittable regions after shrink" 原因
-Xlog:gc+ergo+heap=debug

# 后台去提交：Concurrent Uncommit / Concurrent Uncommit Summary
-Xlog:gc+heap=debug

# Region 存活率明细（Remark 前后），可对照 liveness 与 shrink 关系
-Xlog:gc+liveness=trace
```

`gc+region=trace` 的每一行格式是 `G1HR %4u ACTION(type) [bottom, top, end]`，例如 `COMMIT` 出现在 `expand()` 提交之后、`ACTIVE` 出现在 `initialize_regions()`、`INACTIVE` 出现在 `deactivate_regions()`、`UNCOMMIT` 出现在四个 mapper 真正去提交前。`gc+heap=debug` 的 `Concurrent Uncommit: 128M, 128 regions, ...ms` 是每轮任务记录，`Concurrent Uncommit Summary: ...` 是整批完成后的汇总。`gc+ergo+heap=debug` 会给出 `Expand the heap` / `Shrink the heap` 的请求量、对齐量、实际扩缩量；若 `actual amount shrunk` 小于请求，说明尾部连续空闲不足。`gc+task=debug` 则能看到 `G1 Rebuild Free List Task` 的 worker 数与并行阶段耗时。

诊断/校验入口：

- `G1HeapRegionManager::verify()` 检查 Active 数量、`_next_highest_used_hrm_index` 上界、高地址槽位必须为 null、Active Region 的边界连续性和 `hrm_index` 一致性，最后 `_free_list.verify()` 校验空闲链表；
- `G1CollectedHeap::verify_region_sets_optional()` / `_verifier->verify_region_sets_optional()` 检查 Eden / Survivor / Old / Humongous 集合与 Region 状态是否一致，常在扩容、缩容和 GC 边界调用；
- `-Xlog:gc+heap=info` 中的 Region 容量变化 `used->used(committed)` 可以看出 shrink 与 uncommit 是否真的减少了 committed，而不是只看 `-Xms/-Xmx` 配置。

### Knobs

| 参数 | JDK 25 默认 | 与 RegionManager 的关系 |
| :--- | :--- | :--- |
| `G1HeapRegionSize` | 0（自动） | 自动按约 2048 个 Region 推导并夹在 1–32 MB；显式可到 512 MB（LP64）。调大减少 Region 数、提高 Humongous 门槛，但放大回收粒度与辅助结构页内共享粒度 |
| `G1PeriodicGCInterval` | 0 | 0 关闭周期性 GC；正数毫秒表示应用空闲超过该间隔且无并发周期时触发一次周期性 GC，驱动后续 resize / uncommit |
| `G1PeriodicGCSystemLoadThreshold` | 0.0 | 0 表示不检查系统负载；非 0 时要求最近 1 分钟平均负载低于该值才触发周期性 GC |
| `G1PeriodicGCInvokesConcurrent` | true | true 走并发周期（Remark/Cleanup 后触发 resize + uncommit），false 直接 Full GC |
| `MinHeapFreeRatio` / `MaxHeapFreeRatio` | 40 / 70 | Full GC / Remark 后 `full_collection_resize_amount()` 的容量边界；低于最小空闲比例扩容，高于最大空闲比例缩容。JDK 27 的 JDK-8238686 拟改为 0 / 100，使默认不再主动缩容 |
| `AlwaysPreTouch` | false | 打开后 `expand()` 通过 worker 并行预触碰新提交的页；会让扩容停顿更可预测，但把缺页成本前移，启动和扩容更慢 |
| `UseNUMA` | false（仅 Linux 生效） | 影响 `expand_on_preferred_node()`、`allocate_free_region()` 的节点选择与 `NewRegionAlloc` 统计，细节见 [NUMA](/docs/CS/Java/JDK/JVM/GC/G1/NUMA.md) |
| `G1ReservePercent` | 10 | 不直接改变 RegionManager，但影响 Policy 允许 `expand_by()` 提交到的上限与 Evacuation 失败概率 |

调优时按顺序检查：

1. **日志里是不是 Inactive 堆着没去提交**：`gc+heap=debug` 没有 `Concurrent Uncommit`，但 `gc+region=trace` 已有 `INACTIVE`，先确认是否 Full GC / Remark 后 `resize_heap_if_necessary()` 返回了 0（`MinHeapFreeRatio` / `MaxHeapFreeRatio` 或 `-Xms` 已到下限），而不是怀疑 RegionManager 没缩容；
2. **shrink 请求量与实际移除量差距大**：看 `gc+ergo+heap=debug` 的 `Shrink the heap. requested shrinking amount ... actual amount shrunk ...`；如果 actual 明显小，说明高地址端被存活 Old / Humongous 占住，`shrink_by()` 只能回收尾部连续空闲段，需要从对象生命周期或 Mixed GC 候选角度处理；
3. **去提交造成延迟抖动**：`Concurrent Uncommit` 在 service thread 上运行，且每轮 128 MB、轮间 10 ms；如果观察到大量去提交期间应用出现缺页或 `G1Mapper_lock` 争用，可适当降低周期性 GC 频率、提高 `-Xms` 避免反复 shrink/expand，或在容器场景接受这部分后台成本；
4. **Region 大小不是越大越好**：`G1HeapRegionSize` 影响四套映射的共享粒度与 Humongous 判定。在 4 KB 页、BOT 与卡表 `commit_factor=512` 的前提下，`page_size * commit_factor = 2 MB`：1 MB Region 走 Small mapper（一个 OS 页覆盖 2 个 Region），2 MB Region 恰好走 Larger mapper（一个 Region 对应 1 个 OS 页，`_pages_per_region=1`），4 MB Region 则对应 2 个 OS 页。调整前先用 `-Xlog:gc+region=trace,gc+heap=debug` 验证实际提交/去提交行为与 `PrintFlagsFinal` 的最终取值。

## Links

- [G1 枢纽页](/docs/CS/Java/JDK/JVM/GC/G1.md)
- [Allocation](/docs/CS/Java/JDK/JVM/GC/G1/Allocation.md)
- [NUMA](/docs/CS/Java/JDK/JVM/GC/G1/NUMA.md)
- [Humongous](/docs/CS/Java/JDK/JVM/GC/G1/Humongous.md)
- [Full GC](/docs/CS/Java/JDK/JVM/GC/G1/FullGC.md)
- [Diagnostics](/docs/CS/Java/JDK/JVM/GC/G1/Diagnostics.md)

## References

1. [OpenJDK g1HeapRegionManager.cpp（JDK 25）](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/hotspot/share/gc/g1/g1HeapRegionManager.cpp)
2. [OpenJDK g1CommittedRegionMap.hpp（JDK 25）](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/hotspot/share/gc/g1/g1CommittedRegionMap.hpp)
3. [OpenJDK g1RegionToSpaceMapper.cpp（JDK 25）](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/hotspot/share/gc/g1/g1RegionToSpaceMapper.cpp)
4. [OpenJDK g1UncommitRegionTask.cpp（JDK 25）](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/hotspot/share/gc/g1/g1UncommitRegionTask.cpp)
5. [JEP 346: Promptly Return Unused Committed Memory from G1](https://openjdk.org/jeps/346)
6. [OpenJDK G1 源码（JDK 25）](https://github.com/openjdk/jdk/tree/jdk-25-ga/src/hotspot/share/gc/g1)