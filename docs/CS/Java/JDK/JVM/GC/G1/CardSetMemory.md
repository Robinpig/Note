## Introduction

[RSet](/docs/CS/Java/JDK/JVM/GC/G1/RSet.md) 解决的是“谁指向我”的查询问题；真正把这些引用记录落到内存里的，是候选组共享的 `G1CardSet`。一个 Region 可能只被几十张卡片指向，也可能在热点场景里累积到数十万张；如果每个容器都直接调用 `malloc/free`，G1 会同时承担三份成本：分配器元数据、跨线程释放时的同步，以及大量小对象造成的碎片。

JDK 25 的 `G1CardSetMemoryManager` 把这三份成本拆开处理：

- **按类型分池**：哈希节点（Node）、卡片数组（Array）、位图（Bitmap）、Howl 四种容器各有独立分配器与空闲段池，槽位尺寸固定，释放后可以原地复用。
- **单调 Arena 分配**：Segment 内的槽位只向前 bump，不在 Arena 内做单槽回收；单槽释放先进入 `FreeListAllocator`，只有整张 CardSet 被清空时才把整条 Segment 链还给全局池。
- **后台归还**：GC 结束后把本轮 CardSet 统计交给 service thread；`G1MonotonicArenaFreeMemoryTask` 在 VM 内保留一小部分空闲段，其余段在 `GlobalCounter` 同步后释放回操作系统。

<div style="text-align: center;">

![G1 CardSet 内存管理](./img/g1-cardset-memory-sketch.svg)

</div>

<p style="text-align: center;">图 1. G1 CardSet 内存管理：左侧是每个候选组的 `G1CardSetMemoryManager` 下四类 `G1CardSetAllocator`（Node / Array / Bitmap / Howl），每类由 `G1MonotonicArena` 分配 Segment、由 `FreeListAllocator` 复用已释放槽位；右侧是全局 `G1CardSetFreePool` 的四条空闲段链，以及 service thread 的 `G1MonotonicArenaFreeMemoryTask` 把多余 Segment 还给 OS 的四步状态机。</p>

先给出一张全景关系图：

```text
G1CollectedHeap
  └─ G1CardSetFreePool _card_set_freelist_pool      // 4 条全局 SegmentFreeList
        ▲ new_segment() / drop_all()
        │
G1CSetCandidateGroup
  ├─ G1CardSetMemoryManager _card_set_mm            // 持有 4 个 G1CardSetAllocator
  │     ├─ Allocator(Node)    → Arena + FreeListAllocator
  │     ├─ Allocator(Array)   → Arena + FreeListAllocator
  │     ├─ Allocator(Bitmap)  → Arena + FreeListAllocator
  │     └─ Allocator(Howl)    → Arena + FreeListAllocator
  └─ G1CardSet _card_set                            // 哈希表 + ContainerPtr
```

候选组是内存归属的基本单位：年轻代 Region 共用一个候选组，Old 候选按 `G1OldCSetGroupSize` 成组共享 CardSet，Humongous 的首 Region 单独建一个单 Region 组。因此，**这里说的“CardSet 内存”不是每个 Region 一份，而是每个候选组一份索引、再由组内 Region 共享容器**；候选组划分见 [RSet](/docs/CS/Java/JDK/JVM/GC/G1/RSet.md)。

## Allocation Model

### Four Slot Types

`G1CardSetConfiguration` 定义了四类内存对象，`G1CardSetMemoryManager` 按索引构造四个 `G1CardSetAllocator`：

```cpp
// src/hotspot/share/gc/g1/g1CardSet.cpp（JDK 25 摘录）
void G1CardSetConfiguration::init_card_set_alloc_options() {
  _card_set_alloc_options = NEW_C_HEAP_ARRAY(G1CardSetAllocOptions, num_mem_object_types(), mtGC);
  new (&_card_set_alloc_options[0]) G1CardSetAllocOptions((uint)CardSetHash::get_node_size());
  new (&_card_set_alloc_options[1]) G1CardSetAllocOptions((uint)G1CardSetArray::size_in_bytes(_max_cards_in_array), 2, 256);
  new (&_card_set_alloc_options[2]) G1CardSetAllocOptions((uint)G1CardSetBitMap::size_in_bytes(_max_cards_in_howl_bitmap), 2, 256);
  new (&_card_set_alloc_options[3]) G1CardSetAllocOptions((uint)G1CardSetHowl::size_in_bytes(_num_buckets_in_howl), 2, 256);
}
```

| 索引 | 名称 | 对应容器 | 初始槽数 | 最大槽数 | 说明 |
| :-- | :-- | :-- | --: | --: | :-- |
| 0 | `Node` | `G1CardSetHashTable` 的哈希节点 | 8 | `UINT_MAX / 2` | 容器数量增长时按需扩容 |
| 1 | `Array` | `G1CardSetArray`（`ContainerArrayOfCards`） | 2 | 256 | 同时容纳 `_max_cards_in_array` 张 card |
| 2 | `Bitmap` | `G1CardSetBitMap`（Howl 内的 `ContainerBitMap`） | 2 | 256 | 位图大小由 `_max_cards_in_howl_bitmap` 决定 |
| 3 | `Howl` | `G1CardSetHowl`（`ContainerHowl`） | 2 | 256 | 内部是子容器指针数组 |

`G1CardSetAllocOptions` 把槽位大小按 8 字节对齐（`SlotAlignment = 8`），并把每次 Segment 的槽数增长定义为：

```cpp
// src/hotspot/share/gc/g1/g1CardSetMemory.hpp（JDK 25 摘录）
uint exponential_expand(uint prev_num_slots) const {
  return clamp(prev_num_slots * 2, _initial_num_slots, _max_num_slots);
}
```

也就是说，全局池为空、Arena 需要新建 Segment 时，槽数从初始值开始翻倍，直到该类型上限；槽位大小本身不变。Node 的最大容量很大，是因为哈希表桶链长度没有固定上限；Array/Bitmap/Howl 的容器尺寸本身就由配置决定，所以最大槽数封顶在 256。池里已有同类型 Segment 时直接复用，段内槽数沿用该段创建时的值。

> [!NOTE]
> 四类对象分开分配，重点不是“类型安全”，而是**槽位大小一致**。同一 Segment 内所有槽位等长，bump 分配只需一次原子自增，`free` 出来的槽位也能直接挂回链表被同类型对象复用；如果把不同尺寸的对象混在一个 Arena 里，单槽释放就无法用统一的空闲链表串起来。

### Allocator and Free Pool

每个 `G1CardSetAllocator` 只做两件事：向上从 Segment 切槽，向下把槽释放到空闲链表。它的成员只有三块：

```cpp
// src/hotspot/share/gc/g1/g1CardSetMemory.hpp（JDK 25 摘录）
class G1CardSetAllocator {
  using Segment = G1MonotonicArena::Segment;
  using SegmentFreeList = G1MonotonicArena::SegmentFreeList;
  G1MonotonicArena _arena;
  FreeListAllocator _free_slots_list;
};
```

`G1CardSetFreePool` 是 `G1MonotonicArenaFreePool` 的别名，每个 JVM 一份，内部按类型维护 4 条 `G1MonotonicArena::SegmentFreeList`。`SegmentFreeList` 的底层是 `LockFreeStack<Segment>`，并维护近似的 `_num_segments` 与 `_mem_size`：

- **`get()`**：在 `GlobalCounter::CriticalSection` 内弹出栈顶空闲 Segment，避免与正在批量回插的线程产生 ABA；若全局池为空，`new_segment()` 转而用 `Segment::create_segment()` 向系统申请。
- **`get_all()`**：后台归还任务在同样的临界区内一次性 `pop_all()` 摘走整条链，并读出 `_num_segments` / `_mem_size` 做扣减。
- **`bulk_add()`**：把一段已经串好的 Segment 链整体 `prepend` 回无锁栈并累加计数。后台归还任务调用它之前会先执行 `GlobalCounter::write_synchronize()`，等此前在临界区里弹栈的读者全部退出后再改栈；注释写明的目的就是“avoid ABA for them”。

```cpp
// src/hotspot/share/gc/g1/g1MonotonicArena.inline.hpp（JDK 25 摘录）
inline G1MonotonicArena::Segment* G1MonotonicArena::SegmentFreeList::get() {
  GlobalCounter::CriticalSection cs(Thread::current());
  Segment* result = _list.pop();
  if (result != nullptr) {
    Atomic::dec(&_num_segments, memory_order_relaxed);
    Atomic::sub(&_mem_size, result->mem_size(), memory_order_relaxed);
  }
  return result;
}
```

`G1MonotonicArena` 内部是一条单向 Segment 链：`_first` 指向当前分配段，`_last` 指向链尾；`new_segment(prev)` 先从全局池取段（池空才新建），再用 `Atomic::cmpxchg(&_first, prev, next)` 把它装到 `_first`。CAS 失败说明别的线程已经抢先把 `prev` 换成了新段：此时刚拿到的 `next` 尚未暴露给任何人，直接 `Segment::delete_segment(next)` 回收，并把胜者的 `old` 作为当前段返回，后续分配继续在 `old` 上进行。`drop_all()` 则把从 `_first` 到 `_last` 的整条链 `bulk_add` 回全局池并清零计数。

## Allocation and Free Path

### `allocate()`: Free Slots First, Then Arena

`G1CardSetAllocator::allocate()` 只调用 `_free_slots_list.allocate()`。`FreeListAllocator` 的含义是“有空闲槽就弹出一个，没有就回调 `_config->allocate()`”，这里的 `_config` 正是 `G1MonotonicArena`：

```cpp
// src/hotspot/share/gc/shared/freeListAllocator.cpp（JDK 25 摘录）
void* FreeListAllocator::allocate() {
  FreeNode* node = nullptr;
  if (free_count() > 0) {
    GlobalCounter::CriticalSection cs(Thread::current());
    node = _free_list.pop();
  }
  if (node != nullptr) {
    node->~FreeNode();
    Atomic::sub(&_free_count, 1u);
    return node;
  } else {
    return _config->allocate();
  }
}
```

Arena 的 `allocate()` 没有空闲链表，它从当前 Segment 的 `_next_allocate` 原子自增取槽；取完后发现越过 `_num_slots` 就说明本段满了，转而申请新 Segment。源码里 `G1MonotonicArena::Segment::deallocate()` 直接 `ShouldNotReachHere()`，因为**单槽回收不经过 Arena**：`G1CardSetAllocator::free()` 只调用 `_free_slots_list.release(slot)`。

### `release()`: Bulk Transfer to FreeList

`FreeListAllocator` 的释放路径做了两件事来摊薄同步成本：

1. 把释放槽当作 `FreeNode` 写到新对象的 `_next` 上，放进当前活跃的 **pending list**；这一步只做原子入栈，不立即碰主 `_free_list`。
2. 当 pending 计数超过 `transfer_threshold`（`FreeListConfig` 默认 10）时，尝试用 `_transfer_lock` CAS 取得转移权，把 pending 批量搬进主 `_free_list`；转移前执行 `GlobalCounter::write_synchronize()`，等待正在 `pop` 的读者离开临界区，避免 ABA。

```cpp
// src/hotspot/share/gc/shared/freeListAllocator.cpp（JDK 25 摘录，节选）
void FreeListAllocator::release(void* free_node) {
  FreeNode* node = ::new (free_node) FreeNode();
  {
    GlobalCounter::CriticalSection cs(Thread::current());
    uint index = Atomic::load_acquire(&_active_pending_list);
    size_t count = _pending_lists[index].add(node);
    if (count <= _config->transfer_threshold()) return;
  }
  try_transfer_pending();
}
```

pending list 是双缓冲的：取得 `_transfer_lock` 的线程先把 `_active_pending_list` 切到另一条，再等临界区读者退出并 `take_all()` 取走旧的那条；切换之后其他线程的释放自动落到新 active 链表上，因此“一边追加、一边转移”互不阻塞。注意 pending 中的槽位**暂时不可分配**，`free_count()` 也不统计它们，这是用瞬时可用性换取批量转移的吞吐；对 CardSet 这种“突发分配、批量释放”的场景，代价很小。

### `drop_all()`: Reclaiming an Entire CardSet

单槽释放只回到本地 `_free_slots_list`，Segment 本身不会因此还给系统；真正回收整张 CardSet 内存的入口是 `flush()`：

```cpp
// src/hotspot/share/gc/g1/g1CardSetMemory.cpp（JDK 25 摘录）
void G1CardSetAllocator::drop_all() {
  _free_slots_list.reset();
  _arena.drop_all();
}

void G1CardSetMemoryManager::flush() {
  for (uint i = 0; i < num_mem_object_types(); i++) {
    _allocators[i].drop_all();
  }
}
```

顺序很关键：

1. `_free_slots_list.reset()` 先丢弃 pending list 与主空闲链（槽位内存本来就属于 Arena，不需要逐个析构），避免 reset 后再访问已归还的 Segment；
2. `_arena.drop_all()` 把整条 Segment 链 `bulk_add` 回全局 `G1CardSetFreePool`，并把 `_first/_last/_num_segments/_mem_size/_num_total_slots/_num_allocated_slots` 清零。

`G1CardSet::clear()` 会 `_table->reset()` 并调用 `_mm->flush()`；`~G1CardSet()` 也会 `flush()`。因此在候选组被销毁、CardSet 被清空、或者 `G1HeapRegion::clear_humongous()` 删除单 Region 候选组时，内存都会整批回到全局池，而不是逐槽 `free` 回系统。

> [!WARNING]
> **“清空 CardSet”不等于“内存立刻还给操作系统”**。`flush()` 只把 Segment 还给 JVM 内的 `G1CardSetFreePool`，后续新候选组可以立刻复用；是否真正 `free` 给 OS，由后台 `G1MonotonicArenaFreeMemoryTask` 决定。

## Returning Excess Memory

### Trigger and Accounting

GC 结束收尾阶段，`G1CollectedHeap` 把本轮 CardSet 统计交给后台任务：

```cpp
// src/hotspot/share/gc/g1/g1CollectedHeap.cpp（JDK 25 摘录）
_free_arena_memory_task->notify_new_stats(&_young_gen_card_set_stats,
                                          &_collection_set_candidates_card_set_stats);
```

`notify_new_stats()` 把 young 与 candidate 两份 `G1MonotonicArenaMemoryStats` 相加，存成 `_total_used`；如果任务当前不在活跃状态，就切到 `State::CalculateUsed` 并立即调度到 service thread。这里的“used”统计的是**当前仍挂在各 CardSet 分配器上的 Segment 总大小**，不是已分配槽位的字节数；它与全局池里的空闲 Segment 大小分开记账，才能判断“池里压了多少闲段”。

`G1MonotonicArenaMemoryStats` 每类保存 `_num_mem_sizes[i]` 与 `_num_segments[i]`。`G1CardSetAllocator::mem_size()` 返回的是 `sizeof(*this) + num_segments() * sizeof(Segment) + num_total_slots() * slot_size()`，也就是分配器对象本身、每段段头与全部槽位的总和；`unused_mem_size()` 则算两部分的空槽：

```cpp
// src/hotspot/share/gc/g1/g1CardSetMemory.cpp（JDK 25 摘录）
size_t G1CardSetAllocator::unused_mem_size() const {
  uint num_unused_slots = (_arena.num_total_slots() - _arena.num_allocated_slots()) +
                          (uint)_free_slots_list.free_count();
  return num_unused_slots * _arena.slot_size();
}
```

`free_count()` 不含 pending list 中尚未转移的槽位，所以这是近似的“可复用空间”下界；精确统计不是这条路径的目标，它只用于决策和日志。

### Four-State Task

`G1MonotonicArenaFreeMemoryTask` 是一个 `G1ServiceTask`，状态机只有四步：

```text
CalculateUsed ──► ReturnToVM ──► ReturnToOS ──► Cleanup ──► Inactive
     ▲              (回插保留段)   (删除多余段)
     └──────────────── 下一轮 GC 后 notify_new_stats() 再调度
```

`execute()` 先进入 `SuspendibleThreadSetJoiner`，让这个 service thread 任务参与 VM 的停点协作（与并发标记线程共用 `SuspendibleThreadSet` 机制）。任务主体 `free_excess_arena_memory()` 用 `os::elapsed_frequency() / 1000 * G1RemSetFreeMemoryStepDurationMillis` 算出本轮截止时间，每处理一步就检查是否到点；到点就停留在当前状态并返回 `true`，`execute()` 随即通过 `schedule(G1RemSetFreeMemoryRescheduleDelayMillis)` 安排下一轮，避免长时间占用 service thread。

**第 1 步：CalculateUsed（计算保留预算）**

```cpp
// src/hotspot/share/gc/g1/g1MonotonicArenaFreeMemoryTask.cpp（JDK 25 摘录）
static size_t keep_size(size_t free, size_t used, double percent) {
  size_t to_keep = used * percent;
  return MIN2(free, to_keep);
}

size_t return_to_vm_size = keep_size(free._num_mem_sizes[i],
                                     used._num_mem_sizes[i],
                                     G1RemSetFreeMemoryKeepExcessRatio);
```

每类内存池计算 `keep = min(全局池空闲字节, 当前在用字节 × G1RemSetFreeMemoryKeepExcessRatio)`。`G1RemSetFreeMemoryKeepExcessRatio` 默认 0.1，含义是“最多保留当前用量 10% 的空闲段作为热备”。一个容易误解的细节是：源码把 `return_to_vm_size` 命名为“还给 VM 的预算”，但它的值就是上面的 `keep`，实际用途是**回插到 VM 全局池保留**，剩下的部分才进入 `ReturnToOS` 删除。读日志 `Returned to VM ...` 时不要把它当成“释放给 OS”。

**第 2 步：ReturnToVM（回插保留段）**

`G1MonotonicArenaFreePool::update_unlink_processors()` 对每类池调用 `visit_free_list()`：只有 `source->mem_size() > keep` 才用 `get_all()` 把整条空闲链摘下来，否则不动。`return_to_vm()` 从摘下的链头开始按段累加，直到累计字节数达到 `keep`，把这一段切下来执行：

```cpp
// src/hotspot/share/gc/g1/g1MonotonicArenaFreePool.cpp（JDK 25 摘录）
GlobalCounter::write_synchronize();
_source->bulk_add(*_first, *last, keep_num, keep_size);
_first = cur;
```

`write_synchronize()` 是必须的：此时可能有线程正在 `get()` 里遍历这条链的节点，等它们全部退出 `CriticalSection` 后再把节点 `bulk_add` 回无锁栈，才能保证 ABA 安全。若 `keep` 为 0，`visit_free_list()` 也会把整条链摘下但不回插，直接进入下一步。

**第 3 步：ReturnToOS（删除多余段）**

`return_to_os()` 遍历 `_first` 剩余链，逐段调用 `Segment::delete_segment()`：

```cpp
// src/hotspot/share/gc/g1/g1MonotonicArena.cpp（JDK 25 摘录）
void G1MonotonicArena::Segment::delete_segment(Segment* segment) {
  // Wait for concurrent readers of the segment to exit before freeing; but only if the VM isn't exiting.
  if (!VM_Exit::vm_exited()) {
    GlobalCounter::write_synchronize();
  }
  segment->~Segment();
  FREE_C_HEAP_ARRAY(_mem_tag, segment);
}
```

这里同样要 `write_synchronize()`，因为可能还有线程在旧 Segment 里读槽位；等读者离开临界区后，才能 `FREE_C_HEAP_ARRAY` 把物理内存交回 C heap。

**第 4 步：Cleanup（清理临时对象）**

释放 `G1ReturnMemoryProcessorSet` 与其中每个 `G1ReturnMemoryProcessor`，把 `_return_info` 置空，状态切到 `Inactive`。注意 Cleanup 只有在 `ReturnToOS` 把所有剩余段删完（`finished_return_to_os()`，即 `_first == nullptr`）后才会到达；如果本轮 deadline 在 `ReturnToVM` 或 `ReturnToOS` 中途到期，状态保持不变并返回 `true`，由 `execute()` 延时重调度，下一轮从原状态继续。另外，任务构造时 `_state` 初始就是 `CalculateUsed`，注册到 service thread 后即可启动；`notify_new_stats()` 只在 `Inactive` 时才从头调度，若任务正活跃则只更新 `_total_used`，不会打断当前流程。

### What It Means in Practice

- **热备比例的含义**：`G1RemSetFreeMemoryKeepExcessRatio=0.1` 意味着 RSet 内存回落时，JVM 不会把空闲池清空，而是保留约 10% 的当前用量供下一轮卡片精炼直接复用，避免“刚还 OS、马上又 `mmap`”的抖动。
- **释放节奏**：每轮最多工作 `G1RemSetFreeMemoryStepDurationMillis`（默认 1 ms），然后等 `G1RemSetFreeMemoryRescheduleDelayMillis`（默认 10 ms）再继续，因此一次大归还可能跨多个 service thread tick。它不会与 GC 抢同一段 CPU。
- **统计入口**：`-XX:+UnlockDiagnosticVMOptions -XX:G1SummarizeRSetStatsPeriod=5` 会在 `G1RemSetSummary` 末尾打印全局池统计；全局池 `print_on()` 输出的就是 `Free Pool: size ...`，配合 `gc+remset=trace` 可以看到每类池的段数与字节数。
- **什么时候需要关心**：如果 RSet 占用在堆外持续上涨、Full GC 后也降不下来，先看 `Free Pool` 是否堆积（说明 `drop_all` 后没有任务及时归还，或者 `KeepExcessRatio` 过大）；再看 `gc+remset+tracking` 中每个候选组的 CardSet 占用，判断是容器粗化失控还是候选分组过散。把 CardSet 容器粗化本身调优，属于 [RSet](/docs/CS/Java/JDK/JVM/GC/G1/RSet.md) 的范畴；参数是否生效以 `java -XX:+PrintFlagsFinal -version` 为准。

## Observability and Tuning

```bash
# 查看 RSet 汇总与全局空闲池（需解锁诊断选项）
-XX:+UnlockDiagnosticVMOptions -XX:G1SummarizeRSetStatsPeriod=5 -Xlog:gc+remset=trace

# 查看 service thread 的归还步骤（每步进入/退出与段数）
-Xlog:gc+task=trace

# 查看并确认实验参数最终值
java -XX:+PrintFlagsFinal -version | grep -E 'G1RemSetFreeMemory|G1SummarizeRSetStats|G1EagerReclaimRemSet'
```

| 参数 | JDK 25 默认 | 作用 | 使用提醒 |
| :-- | :-- | :-- | :-- |
| `G1RemSetFreeMemoryKeepExcessRatio` | 0.1（EXPERIMENTAL） | 全局空闲池最多保留当前用量的比例 | 调大能减少重分配抖动，但会多占堆外内存 |
| `G1RemSetFreeMemoryStepDurationMillis` | 1（EXPERIMENTAL） | 每次 service thread tick 的工作时间预算 | 调大可以更快归还，但可能拉长 service thread 单次占用 |
| `G1RemSetFreeMemoryRescheduleDelayMillis` | 10（EXPERIMENTAL） | 未完成时的重调度间隔 | 与 step 共同决定大归还的总时长 |
| `G1SummarizeRSetStatsPeriod` | 0（DIAGNOSTIC） | 每 N 次 GC 打印一次 RSet 汇总 | 只在诊断时开启，打印本身有成本 |

调优顺序建议：

1. **先确认是否真的是 CardSet 内存问题**：看 `G1RemSetSummary` 中每个 Region 的 CardSet 大小与全局 `Free Pool`；若在用部分不大、Free Pool 很大，问题在归还节奏，不在容器本身。
2. **再看 `KeepExcessRatio`**：如果后台任务频繁在两个状态之间来回调度、或者每轮 GC 后都出现大量段分配，可以酌情提高保留比例；如果堆外内存紧张，则降低到 0.05 甚至 0 并观察 `gc+task=trace`。
3. **不要把它当成堆内存调优**：CardSet 内存属于 `mtGCCardSet` 的 C heap，不受 `-Xmx` 直接约束；`-Xmx` 调大只会让堆内空间更宽裕，对已经发生的 CardSet 段归还比例没有直接影响。
4. **容器布局问题回到 RSet**：如果单个候选组的 CardSet 从 Array 一路粗化到 Howl/Full，先看跨 Region 引用密度和候选分组，而不是只调归还比例。

## Links

- [G1 枢纽页](/docs/CS/Java/JDK/JVM/GC/G1.md)
- [G1 RSet](/docs/CS/Java/JDK/JVM/GC/G1/RSet.md)
- [G1 Mixed GC](/docs/CS/Java/JDK/JVM/GC/G1/MixedGC.md)
- [G1 Evacuation](/docs/CS/Java/JDK/JVM/GC/G1/Evacuation.md)
- [G1 Diagnostics](/docs/CS/Java/JDK/JVM/GC/G1/Diagnostics.md)

## References

1. [OpenJDK G1 源码（JDK 25）](https://github.com/openjdk/jdk/tree/jdk-25-ga/src/hotspot/share/gc/g1)
2. [OpenJDK gc/shared 源码（JDK 25）](https://github.com/openjdk/jdk/tree/jdk-25-ga/src/hotspot/share/gc/shared)
3. [JDK-8343782: G1: Group regions in the Collection Set Candidates](https://bugs.openjdk.org/browse/JDK-8343782)
