## Introduction

在多路服务器上，CPU 访问本地 NUMA 节点的内存延迟和带宽明显优于远端节点。G1 提供 NUMA 感知支持（**默认关闭**，需 `-XX:+UseNUMA`）：它不是把整个堆绑到一个节点，而是按 Region 粒度把内存**均匀分布**到各 active NUMA 节点，并让分配、复制尽量发生在**当前线程所在节点**或**源 Region 所在节点**。

理解 G1 NUMA 要抓住三条线：

1. **内存提交**：Region `i` 的首选节点由 `G1NUMA::preferred_node_index_for_index(i)` 计算，通常按 `region_index % num_active_nodes` 轮转（保证均匀）；提交时通过 `os::numa_make_local()` 请求把该 Region 放在首选节点。
2. **线程分配**：`G1Allocator` 为每个节点维护独立的 Mutator / Survivor GC AllocRegion；线程按 `G1NUMA::index_of_current_thread()`（即 `os::numa_get_group_id()`）选择本节点的分配区，PLAB 也按 `(目标类型, node)` 分开。
3. **对象复制**：Evacuation 复制对象时，目标节点沿用**源 Region 的 `node_index`**（`from_region->node_index()`），而不是复制线程所在节点；这样跨 Region 的引用链尽量落在同一节点，减少远端访问。

平台与启用条件：

- **仅 Linux 支持**：`G1NUMA::create()` 在非 Linux 平台直接 `initialize(false)`；`G1NUMA::initialize(UseNUMA)` 中只有 `UseNUMA` 为 true 才读取 `os::numa_get_leaf_groups()`。
- `G1NUMA::is_enabled()` 等价于 `num_active_nodes() > 1`；关闭或单节点时 `num_active_nodes() == 1`、所有节点相关逻辑退化为节点 0。
- `-XX:+UseNUMAInterleaving` 是 HotSpot 共享的 OS 级内存交错选项，和 G1 的 `G1NUMA` 是两套机制；`NUMAStats`、`UseAdaptiveNUMAChunkSizing` 等参数只被 Parallel GC 等读取，G1 不读取它们。

<div style="text-align: center;">

![G1 NUMA](./img/g1-numa-sketch.svg)

</div>

<p style="text-align: center;">图 1. G1 的 NUMA 感知：上方两个 NUMA 节点的 Region 按索引轮转归属；中间分别是提交时的就近绑定、分配器 per-node AllocRegion 与复制时跟随源 Region 节点；下方是 G1NUMAStats 的两类统计与日志 tag。</p>

## Node Mapping and Region Placement

### Node Indexing and Preferred Nodes

`G1NUMA` 把操作系统返回的不连续 NUMA node id 映射成连续的 `0 .. num_active_nodes-1` 索引，并保存反向数组 `_node_ids`：

```cpp
// src/hotspot/share/gc/g1/g1NUMA.hpp（JDK 25 摘录，节选）
class G1NUMA: public CHeapObj<mtGC> {
  // Mapping of available node ids to 0-based index ...
  uint* _node_id_to_index_map;
  uint _len_node_id_to_index_map;

  // Current active node ids.
  uint* _node_ids;
  uint _num_active_node_ids;

  size_t _region_size;
  size_t _page_size;

  G1NUMAStats* _stats;
};

static const uint UnknownNodeIndex = UINT_MAX;
static const uint AnyNodeIndex = UnknownNodeIndex - 1;
```

Region 的首选节点计算很直接：

```cpp
// src/hotspot/share/gc/g1/g1NUMA.cpp（JDK 25 摘录）
uint G1NUMA::preferred_node_index_for_index(uint region_index) const {
  if (region_size() >= page_size()) {
    // Simple case, pages are smaller than the region so we
    // can just alternate over the nodes.
    return region_index % _num_active_node_ids;
  } else {
    // Multiple regions in one page, so we need to make sure the
    // regions within a page is preferred on the same node.
    size_t regions_per_page = page_size() / region_size();
    return (region_index / regions_per_page) % _num_active_node_ids;
  }
}
```

- **Region ≥ page**（常见，Region 1~32MB，page 4KB）：直接 `region_index % nodes` 轮转。
- **Region < page**（小 Region 配置）：同一物理页里包含多个 Region，不能把同页 Region 拆到不同节点，所以按“每个 page 包含多少个 Region”分组后取模。
- **`index_for_region(hr)`**：如果开启了 `AlwaysPreTouch`，可以用 `index_of_address(hr->bottom())` 查物理地址真实所在节点（`os::numa_get_group_id_for_address`）；地址未知或未 pretouch 时退回 `preferred_node_index_for_index(hr->hrm_index())`。激活 Region 时 `G1HeapRegionManager` 会把结果写进 `hr->set_node_index(...)`；去激活时重置为 `UnknownNodeIndex`。
- **`max_search_depth()`**：`3 × max(page_size / region_size, 1) × num_active_nodes`，用于限制 `G1FreeRegionList::remove_region_with_node_index()` 在链表中寻找目标节点空闲 Region 的扫描步数——避免本节点暂时没有空闲 Region 时扫描过久，超过步数后直接回退为从链表头/尾取任意节点 Region。

### Requesting Local Nodes on Commit

`G1RegionToSpaceMapper` 提交 Region 时，如果映射的内存类型是 `mtJavaHeap`，会对每个被提交的 Region 调用一次 `G1NUMA::request_memory_on_node(address, size_in_bytes, region_index)`：

```cpp
// src/hotspot/share/gc/g1/g1NUMA.cpp（JDK 25 摘录，节选）
void G1NUMA::request_memory_on_node(void* aligned_address, size_t size_in_bytes, uint region_index) {
  if (!is_enabled()) {
    return;
  }
  if (size_in_bytes == 0) {
    return;
  }
  uint node_index = preferred_node_index_for_index(region_index);
  os::numa_make_local((char*)aligned_address, size_in_bytes, checked_cast<int>(_node_ids[node_index]));
}
```

- 这是 **advisory** 请求：Linux 上通常对应 `mbind()`/numa policy 设置，实际物理页在首次 touch 时（或 `AlwaysPreTouch` 的并行 pretouch 阶段）落到目标节点；如果内存不足或策略不允许，OS 仍可能把页分配在别的节点，这正是 `G1NUMAStats` 要度量的“placement match ratio”。
- **扩容优先目标节点**：`G1CollectedHeap::expand_single_region(node_index)` → `G1HeapRegionManager::expand_on_preferred_node(preferred_index)`。当分配需要在 safepoint 中立即扩一个 Region 时，它先在尚未 active 的 Region 里查找 preferred node 匹配的候选；找不到匹配才退到任意 available Region，最后提交并激活它。
- `G1HeapRegionManager` 在提交/初始化 Region 后调用 `index_for_region(hr)` 记录 node_index，后续分配器按这个字段组织 free list。

## Allocation Locality

### Per-node AllocRegion

G1 的分配器把“每个节点一套分配区”作为核心设计：

```cpp
// src/hotspot/share/gc/g1/g1Allocator.cpp（JDK 25 摘录，节选）
G1Allocator::G1Allocator(G1CollectedHeap* heap) :
  _g1h(heap),
  _numa(heap->numa()),
  _survivor_is_full(false),
  _old_is_full(false),
  _num_alloc_regions(_numa->num_active_nodes()),
  _mutator_alloc_regions(nullptr),
  _survivor_gc_alloc_regions(nullptr),
  _old_gc_alloc_region(heap->alloc_buffer_stats(G1HeapRegionAttr::Old)),
  _retained_old_gc_alloc_region(nullptr) {

  _mutator_alloc_regions = NEW_C_HEAP_ARRAY(MutatorAllocRegion, _num_alloc_regions, mtGC);
  _survivor_gc_alloc_regions = NEW_C_HEAP_ARRAY(SurvivorGCAllocRegion, _num_alloc_regions, mtGC);
  G1EvacStats* stat = heap->alloc_buffer_stats(G1HeapRegionAttr::Young);
  for (uint i = 0; i < _num_alloc_regions; i++) {
    ::new(_mutator_alloc_regions + i) MutatorAllocRegion(i);
    ::new(_survivor_gc_alloc_regions + i) SurvivorGCAllocRegion(stat, i);
  }
}
```

- **Mutator 分配**：`G1Allocator::current_node_index()` 返回 `_numa->index_of_current_thread()`；线程的 TLAB 从 `mutator_alloc_region(node_index)` 对应的 Eden 分配区申请，分配新 Region 时通过 `G1CollectedHeap::new_mutator_alloc_region(..., node_index)` 传入请求节点。
- **GC 分配（Survivor）**：`G1Allocator` 为每个节点保存一个 `SurvivorGCAllocRegion`；`par_allocate_during_gc(dest, node_index, ...)` 在 Survivor 分支调用 `survivor_attempt_allocation(node_index, ...)`，从该节点的 survivor GC alloc region 分配。
- **Old GC 分配**：`OldGCAllocRegion` 只有一个（不按节点拆分），用于晋升对象直接分配；其对象来源可能是任意节点，旧 Region 对延迟不敏感，简化为全局分配区。
- **Humongous 分配**：需要连续 Region，不按当前线程节点申请：单 Region Humongous 用 `allocate_free_region(Humongous, AnyNodeIndex)`；多 Region 用 `allocate_humongous` / `expand_and_allocate_humongous` 搜索连续空闲 Region（`find_contiguous_in_free_list` / `find_contiguous_allow_expand`）。Humongous 可能跨节点，这是连续分配约束决定的。

### Free List Removes Regions by Node

`G1FreeRegionList` 在 `_node_info != nullptr`（NUMA 启用）时维护每个节点的 Region 计数，并提供：

```cpp
// src/hotspot/share/gc/g1/g1HeapRegionManager.cpp（JDK 25 摘录，节选）
G1HeapRegion* G1HeapRegionManager::allocate_free_region(G1HeapRegionType type, uint requested_node_index) {
  G1HeapRegion* hr = nullptr;
  bool from_head = !type.is_young();
  G1NUMA* numa = G1NUMA::numa();

  if (requested_node_index != G1NUMA::AnyNodeIndex && numa->is_enabled()) {
    // Try to allocate with requested node index.
    hr = _free_list.remove_region_with_node_index(from_head, requested_node_index);
  }
  if (hr == nullptr) {
    // ... try without requested node index.
    hr = _free_list.remove_region(from_head);
  }
  if (hr != nullptr) {
    if (numa->is_enabled() && hr->node_index() < numa->num_active_nodes()) {
      numa->update_statistics(G1NUMAStats::NewRegionAlloc, requested_node_index, hr->node_index());
    }
  }
  return hr;
}
```

- **优先本节点**：`requested_node_index != AnyNodeIndex` 时调用 `remove_region_with_node_index` 搜索，搜索深度受 `max_search_depth()` 限制；找不到时退回普通 `remove_region(from_head)` 取任意节点 Region。`from_head = !type.is_young()`：年轻代从链表尾取，Old/Humongous 从链表头取，减少热点碰撞。
- **统计命中率**：分配成功后更新 `NewRegionAlloc` 统计（请求节点 vs 实际 Region 节点）；请求 `AnyNodeIndex` 时在矩阵中记录到单独的 `Any` 行。
- **Region 计数**：`G1FreeRegionList::length(node_index)` 可用于按节点查询空闲 Region 数；`G1EdenRegions` / `G1SurvivorRegions` 内部使用 `G1RegionsOnNodes` 维护每节点 Region 数量，供年轻代 Region 选择与管理使用。

## Evacuation Locality

复制路径不像 Mutator 分配那样“按线程节点”，而是**按源 Region 节点**：

```cpp
// src/hotspot/share/gc/g1/g1ParScanThreadState.cpp（JDK 25 摘录，节选）
uint node_index = from_region->node_index();
HeapWord* obj_ptr = _plab_allocator->plab_allocate(dest_attr, word_sz, node_index);
```

对应组件与行为：

- **`G1PLABAllocator` 按 `(目标类型, node_index)` 维护 PLAB**：`alloc_buffer(dest, node_index)` 返回对应节点的缓冲；`allocate_direct_or_new_plab` 在 PLAB 不足时调用 `_allocator->par_allocate_during_gc(dest, node_index, ...)` 从该节点的分配区申请新 PLAB 或直接分配对象。
- **Survivor 分配区按节点分开**：`G1Allocator` 中每个节点有自己的 `SurvivorGCAllocRegion`；`survivor_attempt_allocation(node_index, ...)` 在首选节点分配区分配，找不到可用 Region 时回退到任意节点（`allocate_free_region` 中 `requested_node_index` 找不到则走全局 `remove_region`）。
- **统计局部性**：`G1ParScanThreadState::update_numa_stats(node_index)` 记录复制到各节点的对象数；`flush_numa_stats()` 把结果按当前 worker 所在节点提交到 `G1NUMAStats::LocalObjProcessAtCopyToSurv`。GC 结束时打印的 “Worker task locality match ratio” 即复制线程所在节点与对象目标节点一致的比例。
- **为什么用源 Region 节点**：Promotion/复制通常在读源对象时把目标放在源对象附近，让后续遍历对象图、扫描引用、写屏障标记卡都留在同一 NUMA 节点内，减少远端内存访问。它不是强保证：本节点 Region/PLAB 不足时仍会跨节点分配。

## Statistics and Diagnostics

`G1NUMAStats` 维护两类二维矩阵（行 = requested node / Any，列 = allocated node），并计算命中率：

| 阶段 | 打印名称 | 记录内容 | 命中含义 |
| :--- | :--- | :--- | :--- |
| `NewRegionAlloc` | Placement match ratio | Region 申请节点 vs 实际 Region.node_index | 每次分配新 Region 落在期望节点 |
| `LocalObjProcessAtCopyToSurv` | Worker task locality match ratio | 复制线程所在节点 vs 对象被复制到的目标节点 | 复制局部性 |

- `_stats` 只在 NUMA 真正启用（`UseNUMA` 且 active node > 1）时创建；每次 GC 结束时 `G1HeapPrinterMark::~G1HeapPrinterMark()` 调用 `_g1h->numa()->print_statistics()`。
- 收集与打印都受日志 tag 控制：`print_info()` 使用 `LogTarget(Info, gc, heap, numa)`；`print_mutator_alloc_stat_debug()` 使用 `LogTarget(Debug, gc, heap, numa)` 输出矩阵；而 `G1ParScanThreadState::initialize_numa_stats()` 只在 `gc+heap+numa=info` 打开时才为复制局部性分配 `_obj_alloc_stat` 计数数组（`update_numa_stats()` 里 `_obj_alloc_stat == nullptr` 直接返回）。因此不开启 `gc+heap+numa=info` 时，复制局部性统计根本不会采集，Region 分配命中率仍会在内部记录但不打印。
- `G1NUMAStats` 的读写不是线程安全的：Region 分配统计在 safepoint/分配路径中更新；复制局部性由每个 worker 的 `G1ParScanThreadState` 本地记录，GC 结束 `flush_numa_stats()` 汇总后更新，避免热点原子操作。

### Logs and Troubleshooting

```bash
# 启用 NUMA 并观察命中率与分配矩阵
-XX:+UseNUMA -Xlog:gc+heap+numa=info,debug

# 查看每次 GC 结束时的堆摘要与 Region 分布
-Xlog:gc+heap=info,gc+heap+numa=debug

# 断言构建下验证 Region 首选节点与实际地址的匹配情况（GC Start/End）
-XX:+UnlockDiagnosticVMOptions -XX:+VerifyBeforeGC -XX:+VerifyAfterGC
```

排查要点：

1. **Placement match ratio 很低**：说明提交请求的节点与 OS 实际分配不一致，常见于容器绑定 cpuset/mems、`mbind` 被策略限制、内存不足跨节点分配，或未开启 `AlwaysPreTouch` 时页面在别处首次 touch。先检查 `lscpu`/`numactl --hardware` 与容器 NUMA 拓扑，再决定是否要求 `AlwaysPreTouch`。
2. **Worker task locality match ratio 低**：可能是各节点空闲 Region 不均衡、年轻代 Region 数量少导致本节点分配区经常回退到全局 free list、或复制线程与源 Region 分布错位。看 `gc+heap+numa=debug` 矩阵与 `gc+ergo` 扩容/缩容日志，重点检查各节点 Region 数与 `G1ReservePercent` 留量。
3. **NUMA 并非免费收益**：NUMA 开启后 Region 被均匀打散到各节点，会降低连续 Humongous 分配成功率、增加跨节点引用与 RSet/card 远端访问；单路桌面/容器只有一个可见节点时 `UseNUMA` 自动退化，无效果。典型适用场景是多路大内存、多线程且访问局部性明显的服务，并且需配合 CPU/内存亲和（如 `numactl --cpunodebind --membind`）一起验证。

## Links

- [G1 枢纽页](/docs/CS/Java/JDK/JVM/GC/G1.md)
- [G1 Barrier](/docs/CS/Java/JDK/JVM/GC/G1/Barrier.md)
- [G1 RSet](/docs/CS/Java/JDK/JVM/GC/G1/RSet.md)
- [G1 Evacuation](/docs/CS/Java/JDK/JVM/GC/G1/Evacuation.md)
- [G1 Predictions](/docs/CS/Java/JDK/JVM/GC/G1/Predictions.md)

## References

1. [OpenJDK G1 源码（JDK 25）](https://github.com/openjdk/jdk/tree/jdk-25-ga/src/hotspot/share/gc/g1)
2. [OpenJDK runtime globals（UseNUMA / UseNUMAInterleaving 等）](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/hotspot/share/runtime/globals.hpp)