## Introduction

ZGC 的对象分配是一套**按代分配、按尺寸选页、按页类型维护共享缓存**的链路：mutator 的普通对象和 TLAB 都从 `ZAllocator::eden()`（`ZPageAge::eden`）分配，重定位线程则用 `ZAllocator::relocation(to_age)` 分配目标页。两者底层都落到 `ZObjectAllocator`，再按对象大小分发到 Small / Medium / Large 三类页，最终由 `ZPageAllocator` 向 page cache 或物理内存申请页面。

本篇按 **JDK 25 LTS** 的源码跟踪这条链路，并说明页分配失败时如何进入 stall、如何从 minor GC 升级到 major GC，以及为什么 ZGC 的 Medium 页不再是「固定 32 MB」。

## Allocation Entry

`ZCollectedHeap::mem_allocate` 与 `allocate_new_tlab` 都直接进入 eden 分配器：

```cpp
HeapWord* ZCollectedHeap::mem_allocate(size_t size, bool* gc_overhead_limit_was_exceeded) {
  const size_t size_in_bytes = ZUtils::words_to_bytes(align_object_size(size));
  return (HeapWord*)ZAllocator::eden()->alloc_object(size_in_bytes);
}

HeapWord* ZCollectedHeap::allocate_new_tlab(size_t min_size, size_t requested_size, size_t* actual_size) {
  const size_t size_in_bytes = ZUtils::words_to_bytes(align_object_size(requested_size));
  const zaddress addr = ZAllocator::eden()->alloc_tlab(size_in_bytes);

  if (!is_null(addr)) {
    *actual_size = requested_size;
  }

  return (HeapWord*)untype(addr);
}
```

`ZAllocator` 在分代 ZGC 里是一个很薄的包装层：它持有一个 `ZObjectAllocator`，并用 `ZPageAge` 区分「mutator 的 eden」和「重定位用的目标年龄」：

```cpp
class ZAllocator {
public:
  static constexpr uint _relocation_allocators = static_cast<uint>(ZPageAge::old);

protected:
  ZObjectAllocator _object_allocator;

  static ZAllocatorEden*          _eden;
  static ZAllocatorForRelocation* _relocation[ZAllocator::_relocation_allocators];

public:
  static ZAllocatorEden* eden();
  static ZAllocatorForRelocation* relocation(ZPageAge page_age);
  static ZAllocatorForRelocation* old();
  ...
};
```

`ZAllocatorEden` 以 `ZPageAge::eden` 构造；`ZAllocatorForRelocation` 会在构造时从 `_relocation[]` 找到一个空槽位并安装进去，其 `install()` 返回 `static_cast<ZPageAge>(i + 1)`，即依次对应 `survivor1..15` 中的目标年龄：

```cpp
ZPageAge ZAllocatorForRelocation::install() {
  for (uint i = 0; i < ZAllocator::_relocation_allocators; ++i) {
    if (_relocation[i] == nullptr) {
      _relocation[i] = this;
      return static_cast<ZPageAge>(i + 1);
    }
  }

  ShouldNotReachHere();
  return ZPageAge::eden;
}

zaddress ZAllocatorForRelocation::alloc_object(size_t size) {
  return _object_allocator.alloc_object_for_relocation(size);
}
```

`ZAllocatorEden::alloc_object` 在分配失败时直接调用 `ZHeap::heap()->out_of_memory()`——走到这里意味着 page allocator 已经经历了完整的 stall/GC 重试，仍然无法满足请求：

```cpp
inline zaddress ZAllocatorEden::alloc_object(size_t size) {
  const zaddress addr = _object_allocator.alloc_object(size);

  if (is_null(addr)) {
    ZHeap::heap()->out_of_memory();
  }

  return addr;
}
```

## Size Dispatch

真正按尺寸分发的是 `ZObjectAllocator::alloc_object`：

```cpp
zaddress ZObjectAllocator::alloc_object(size_t size, ZAllocationFlags flags) {
  if (size <= ZObjectSizeLimitSmall) {
    // Small
    return alloc_small_object(size, flags);
  } else if (size <= ZObjectSizeLimitMedium) {
    // Medium
    return alloc_medium_object(size, flags);
  } else {
    // Large
    return alloc_large_object(size, flags);
  }
}
```

阈值的来源（`zGlobals.hpp` / `zHeuristics.cpp`）：

| 阈值 | 值 | 说明 |
| --- | --- | --- |
| `ZGranuleSize` | 2 MB | 所有页对齐与 large 页粒度的基本单位 |
| `ZPageSizeSmall` | 2 MB | 等于 `ZGranuleSize` |
| `ZObjectSizeLimitSmall` | 256 KB | `ZPageSizeSmall / 8`，即 small page 最多允许 12.5% 的尾部浪费 |
| `ZPageSizeMediumMax` | 动态，最大 32 MB | `clamp(maxHeap × 0.03125, 2 MB, 32 MB)` 向下取 2 的幂 |
| `ZObjectSizeLimitMedium` | `ZPageSizeMediumMax / 8` | 最大 4 MB（32 MB 页时） |

## Small and Medium Allocation

Small 对象共享页分配；Medium 对象也走 shared page，但额外加了一把锁避免多线程同时申请多个 medium 页：

```cpp
zaddress ZObjectAllocator::alloc_small_object(size_t size, ZAllocationFlags flags) {
  return alloc_object_in_shared_page(shared_small_page_addr(), ZPageType::small, ZPageSizeSmall, size, flags);
}

zaddress ZObjectAllocator::alloc_medium_object(size_t size, ZAllocationFlags flags) {
  return alloc_object_in_medium_page(size, flags);
}
```

共享页的安装是一个 CAS 竞争循环：

```cpp
zaddress ZObjectAllocator::alloc_object_in_shared_page(ZPage** shared_page,
                                                       ZPageType page_type,
                                                       size_t page_size,
                                                       size_t size,
                                                       ZAllocationFlags flags) {
  zaddress addr = zaddress::null;
  ZPage* page = Atomic::load_acquire(shared_page);

  if (page != nullptr) {
    addr = page->alloc_object_atomic(size);
  }

  if (is_null(addr)) {
    // Allocate new page
    ZPage* const new_page = alloc_page(page_type, page_size, flags);
    if (new_page != nullptr) {
      // Allocate object before installing the new page
      addr = new_page->alloc_object(size);

    retry:
      // Install new page
      ZPage* const prev_page = Atomic::cmpxchg(shared_page, page, new_page);
      if (prev_page != page) {
        if (prev_page == nullptr) {
          // Previous page was retired, retry installing the new page
          page = prev_page;
          goto retry;
        }

        // Another page already installed, try allocation there first
        const zaddress prev_addr = prev_page->alloc_object_atomic(size);
        if (is_null(prev_addr)) {
          // Allocation failed, retry installing the new page
          page = prev_page;
          goto retry;
        }

        // Allocation succeeded in already installed page
        addr = prev_addr;

        // Undo new page allocation
        undo_alloc_page(new_page);
      }
    }
  }

  return addr;
}
```

这个循环的取舍是：**先在本地拿到对象，再 CAS 安装页**。多个线程同时分配时，只有一个线程的 CAS 成功，其余线程在 `prev_page` 上重试；若重试失败则撤回自己新申请的页（`undo_alloc_page`），避免页泄漏。

Medium 页走 `alloc_object_in_medium_page` 时多了两步优化：

- 先在 `_medium_page_alloc_lock` 保护下用 `non_blocking` 标志尝试非阻塞分配，避免持锁时在 safepoint 上 stall
- `ZPageSizeMediumMin != ZPageSizeMediumMax` 时先尝试 `fast_medium`（直接从 cache 拿较小的页），失败再退到 `ZPageSizeMediumMax`

## Large Allocation

Large 对象独占一个按 2 MB 对齐的 large page：

```cpp
zaddress ZObjectAllocator::alloc_large_object(size_t size, ZAllocationFlags flags) {
  zaddress addr = zaddress::null;

  // Allocate new large page
  const size_t page_size = align_up(size, ZGranuleSize);
  ZPage* const page = alloc_page(ZPageType::large, page_size, flags);
  if (page != nullptr) {
    // Allocate the object
    addr = page->alloc_object(size);
  }

  return addr;
}
```

Large 页的分配和归还都走 `ZPageAllocator` 的独立分支；释放时 `prepare_memory_for_free` 会对 large 页调用 `remap_and_defragment`，把虚拟地址重新排列到较低地址，避免反复分配释放造成虚拟地址碎片。

## Page Allocation Chain

`ZObjectAllocator::alloc_page` 只做转交，真正的设计在 `ZHeap::alloc_page` 和 `ZPageAllocator`：

```cpp
ZPage* ZObjectAllocator::alloc_page(ZPageType type, size_t size, ZAllocationFlags flags) {
  return ZHeap::heap()->alloc_page(type, size, flags, _age);
}

ZPage* ZHeap::alloc_page(ZPageType type, size_t size, ZAllocationFlags flags, ZPageAge age) {
  ZPage* const page = _page_allocator.alloc_page(type, size, flags, age);
  if (page != nullptr) {
    // Insert page table entry
    _page_table.insert(page);

    // Do accounting for the allocated page
    account_alloc_page(page);
  }

  return page;
}
```

JDK 25 的 `ZPageAllocator::alloc_page` 把「申请容量」与「构造虚拟地址映射」拆成两层，核心是 `claim_capacity_or_stall`：

```cpp
ZPage* ZPageAllocator::alloc_page_inner(ZPageAllocation* allocation) {
retry:

  // Claim the capacity needed for this allocation.
  //
  // The claimed capacity comes from memory already mapped in the cache, or
  // from increasing the capacity. The increased capacity allows us to allocate
  // physical memory from the physical memory manager later on.
  //
  // Note that this call might block in a safepoint if the non-blocking flag is
  // not set.
  if (!claim_capacity_or_stall(allocation)) {
    // Out of memory
    return nullptr;
  }

  // If the entire claimed capacity came from claiming a single vmem from the
  // mapped cache then the allocation has been satisfied and we are done.
  const ZVirtualMemory cached_vmem = satisfied_from_cache_vmem(allocation);
  if (!cached_vmem.is_null()) {
    return create_page(allocation, cached_vmem);
  }

  // We couldn't find a satisfying vmem in the cache, so we need to build one.
  const ZVirtualMemory vmem = claim_virtual_memory(allocation);
  if (vmem.is_null()) {
    log_error(gc)("Out of address space");
    free_after_alloc_page_failed(allocation);
    return nullptr;
  }

  // Claim physical memory for the increased capacity.
  claim_physical_for_increased_capacity(allocation, vmem);

  // Commit memory for the increased capacity and map the entire vmem.
  if (!commit_and_map(allocation, vmem)) {
    free_after_alloc_page_failed(allocation);
    goto retry;
  }

  return create_page(allocation, vmem);
}
```

`claim_capacity_or_stall` 是「拿不到就排队 stall」的入口：

```cpp
bool ZPageAllocator::claim_capacity_or_stall(ZPageAllocation* allocation) {
  {
    ZLocker<ZLock> locker(&_lock);

    // Try to claim memory
    if (claim_capacity(allocation)) {
      // Keep track of usage
      increase_used(allocation->size());

      return true;
    }

    // Failed to claim memory
    if (allocation->flags().non_blocking()) {
      // Don't stall
      return false;
    }

    // Enqueue allocation request
    _stalled.insert_last(allocation);
  }

  // Stall
  return alloc_page_stall(allocation);
}
```

`alloc_page_stall` 会先把一个 **minor GC** 请求发给 `ZDriverMinor`，再在信号量上等待分配被满足或失败；注意到 `ZDriverRequest` 的 cause 是 `_z_allocation_stall`，线程数只填了 `ZYoungGCThreads`：

```cpp
bool ZPageAllocator::alloc_page_stall(ZPageAllocation* allocation) {
  ZStatTimer timer(ZCriticalPhaseAllocationStall);
  EventZAllocationStall event;

  // We can only block if the VM is fully initialized
  check_out_of_memory_during_initialization();

  // Start asynchronous minor GC
  const ZDriverRequest request(GCCause::_z_allocation_stall, ZYoungGCThreads, 0);
  ZDriver::minor()->collect(request);

  // Wait for allocation to complete or fail
  const bool result = allocation->wait();
  ...
  return result;
}
```

## Stall Escalation

一次 stall 不会无限等下去，而是按「young 不行就 old」逐级升级。升级逻辑集中在 `ZPageAllocator::restart_gc`：

```cpp
void ZPageAllocator::restart_gc() const {
  const ZPageAllocation* const allocation = _stalled.first();
  if (allocation == nullptr) {
    return;
  }

  if (!has_alloc_seen_young(allocation)) {
    // Start asynchronous minor GC, keep allocation requests enqueued
    const ZDriverRequest request(GCCause::_z_allocation_stall, ZYoungGCThreads, 0);
    ZDriver::minor()->collect(request);
  } else {
    // Start asynchronous major GC, keep allocation requests enqueued
    const ZDriverRequest request(GCCause::_z_allocation_stall, ZYoungGCThreads, ZOldGCThreads);
    ZDriver::major()->collect(request);
  }
}
```

每个 `ZPageAllocation` 会记录自己「已经经历过哪一轮 GC」（`has_alloc_seen_young` / `has_alloc_seen_old`）。流程是：

1. mutator 分配失败 → stall 请求进入 `_stalled`，发起 minor GC
2. minor GC 结束后，`ZDriverMinor::handle_alloc_stalls()` 调用 `handle_alloc_stalling_for_young()` → `restart_gc()`
3. 如果请求还没见过 young，继续排 minor；已经见过 young 但没满足，则升级为 major GC（`ZDriverMajor`）
4. major GC 结束后 `handle_alloc_stalls(clear_soft_refs)`：若本轮已清空所有软引用仍无法满足，`notify_out_of_memory()` 把早于本轮 major 的请求以 `false` 唤醒，线程收到失败后抛 OOM；否则继续 `restart_gc()`

因此日志里看到 `Garbage Collection (Allocation Stall)` 时，不一定是 old 满了——minor 与 major 都可能由同一种 cause 触发，区别在于 `GC(0)`/`GC(1)` 的 young/old 统计以及请求是否已经经历过一轮 young 回收。

## TLAB and Reclamation Notes

- **TLAB**：`allocate_new_tlab` 同样从 `ZAllocator::eden()` 拿，大小上限受 `ZHeap::max_tlab_size()` 约束；TLAB 只是 eden 页里的一块连续区域，ZGC 不在 TLAB 上做额外的 per-thread 元数据管理
- **已退役页**：`ZObjectAllocator::retire_pages()` 在每轮 GC 的 `flip_age_pages` 阶段调用，把本线程缓存的 shared page 退还给 page allocator
- **非阻塞重定位分配**：`ZObjectAllocator::alloc_object_for_relocation` 设置 `non_blocking`，重定位线程申请目标页失败时返回 null 并走 `undo_alloc_object_for_relocation`，不会阻塞在 safepoint 上
- **已移除的参数**：旧文章常提的 `-XX:+ZStallOnOutOfMemory` 在 JDK 25 的 `z_globals.hpp` 中已不存在；OOM 行为由上面的「minor → major → clear soft refs → notify_out_of_memory」链路决定

## Links

- [ZGC 枢纽页与知识地图](/docs/CS/Java/JDK/JVM/GC/ZGC.md)
- [ZGC Generational](/docs/CS/Java/JDK/JVM/GC/ZGC/Generational.md)
- [ZGC Collection Cycle](/docs/CS/Java/JDK/JVM/GC/ZGC/CollectionCycle.md)
- [TLAB](/docs/CS/Java/JDK/JVM/TLAB.md)

## References

1. [ZGC source: zAllocator.hpp](https://github.com/openjdk/jdk/blob/jdk-25.0.5-ga/src/hotspot/share/gc/z/zAllocator.hpp)
2. [ZGC source: zObjectAllocator.cpp](https://github.com/openjdk/jdk/blob/jdk-25.0.5-ga/src/hotspot/share/gc/z/zObjectAllocator.cpp)
3. [ZGC source: zPageAllocator.cpp](https://github.com/openjdk/jdk/blob/jdk-25.0.5-ga/src/hotspot/share/gc/z/zPageAllocator.cpp)
4. [ZGC source: zHeuristics.cpp](https://github.com/openjdk/jdk/blob/jdk-25.0.5-ga/src/hotspot/share/gc/z/zHeuristics.cpp)
5. [JEP 439: Generational ZGC](https://openjdk.org/jeps/439)