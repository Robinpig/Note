## Introduction

G1 的写后屏障只做两件事：把引用所在的 **card 标脏**，再把 card 指针放进线程本地队列。真正把这些“可能指向某 Region 的引用”沉淀成可查询结构的是 **RSet（Remembered Set）**：它按目标 Region 记录“堆里哪些 card 可能含有指向我的引用”，并在 GC 暂停时把这些 card 投影到全局卡表，统一扫描。

理解 JDK 25 的 RSet 要抓住三条主线：

1. **物理归属在候选组，不在单个 Region**。每个 Region 的 `G1HeapRegionRemSet` 只保存代码根、所属候选组和 tracking 状态；真正的 `G1CardSet` 由 `G1CSetCandidateGroup` 持有并共享。同一组 Region 会在同一次 Evacuation 中一起回收，组内互相引用不需要记录，所以共享既省内存，也让合并扫描可以按组并行。
2. **RSet 存的是“源 card”，不是目标对象指针**。`add_reference(from, tid)` 把 `from` 换算成堆内绝对 card 下标，写入组 CardSet；CardSet 的哈希表键是 **源 Region 的 card-region 下标**，值是该源 Region 内若干 card 偏移的容器。因此合并时可以先按源 Region 过滤 CSet / free 区，再把 card 标回卡表。
3. **GC 暂停不直接遍历 RSet 扫引用**。`merge_heap_roots()` 先把 RSet、young 共享 CardSet、Humongous eager reclaim 候选以及剩余 DCQS 日志缓冲统一“投影”到卡表（clean → dirty），记录脏 Region 与脏 chunk；随后 `scan_heap_roots()` 用同一套 `ChunkScanner + claimer` 只扫脏 chunk，把引用交给转移队列或写回目标 RSet。

并发精炼侧（DCQS、`pending_cards_target`、线程需求预测、buffer 的 clean / sort / refine 流水线）见 [并发精炼](/docs/CS/Java/JDK/JVM/GC/G1/Refinement.md)；`G1MonotonicArena`、四类 container 的槽位分配与空闲段回收见 [CardSet 内存管理](/docs/CS/Java/JDK/JVM/GC/G1/CardSetMemory.md)。本页聚焦三件容易被略过的事：**归属模型、tracking / rebuild 生命周期、GC 内的 merge → scan → clear 全链路**。

<div style="text-align: center;">

![RSet 的归属模型：Region RSet、候选组共享 CardSet 与四类组](./img/g1-rset-ownership-sketch.svg)

</div>

<p style="text-align: center;">图 1. RSet 的归属模型：左侧每个 Region 持有 G1HeapRegionRemSet（代码根、候选组指针、tracking 状态）；中间候选组持有共享 G1CardSet 与内存管理器；右侧是四类组：young 全局组、old marking 组、retained 单 Region 组与 Humongous 单 Region 组。</p>

## Ownership: Region RSet, Candidate Group and Shared CardSet

### Responsibility Boundaries of the Three Objects

`G1HeapRegionRemSet`（`g1HeapRegionRemSet.hpp`）挂在 `G1HeapRegion` 上，但它本身非常轻：

```cpp
// src/hotspot/share/gc/g1/g1HeapRegionRemSet.hpp（JDK 25 摘录，节选）
class G1HeapRegionRemSet : public CHeapObj<mtGC> {
  G1CodeRootSet _code_roots;
  G1CSetCandidateGroup* _cset_group;
  G1HeapRegion* _hr;

  G1CardSet* card_set() {
    assert(is_added_to_cset_group(), "pre-condition");
    return cset_group()->card_set();
  }

  enum RemSetState { Untracked, Updating, Complete };
  RemSetState _state;
};
```

真正存放 card 的是 `G1CSetCandidateGroup`：

```cpp
// src/hotspot/share/gc/g1/g1CollectionSetCandidates.hpp（JDK 25 摘录，节选）
class G1CSetCandidateGroup : public CHeapObj<mtGCCardSet> {
  GrowableArray<G1CollectionSetCandidateInfo> _candidates;
  G1CardSetMemoryManager _card_set_mm;
  G1CardSet _card_set;
  size_t _reclaimable_bytes;
  double _gc_efficiency;
  const uint _group_id;
};
```

一个候选组同时承担四种角色：

- **CSet 选择单位**：按组预测 `predict_group_total_time_ms()`，以 `reclaimable_bytes / 预测耗时` 计算 GC efficiency，并按组装入 CSet；
- **共享 RSet 单位**：组内所有 Region 的 `rem_set()->card_set()` 都指向同一个 `G1CardSet`；
- **内存管理单位**：组内自带 `G1CardSetMemoryManager`，CardSet 的 container 从该组的 manager 分配，整组释放时一起归还；
- **回收单位**：组内 Region 总被放在同一次 Evacuation 中搬走，因此组内引用无需进入 CardSet。

源码注释把“为什么可以共享”写得很直接：

```cpp
// src/hotspot/share/gc/g1/g1CollectionSetCandidates.hpp（JDK 25 摘录，节选）
// All regions in the group share a G1CardSet instance, which tracks remembered set
// entries for the regions in the group. We do not have track to cross-region
// references for regions that are in the same group saving memory.
```

### Four Group Types: Who Shares with Whom

| 组类型 | `group_id` | 成员 | 如何建立 | 共享 CardSet 的语义 |
| :-- | :--: | :-- | :-- | :-- |
| Young 全局组 | 1 | 所有 Eden 与 Survivor Region | `G1CollectedHeap` 构造时预建；新 young Region 通过 `young_regions_cset_group()->add(hr)` 加入 | 所有 young 一起回收，young 内部引用不记；old → young 的引用统一进入这一张 CardSet |
| Old marking 组 | 2 起递增 | 一轮并发标记选出的 Old 候选 | `set_candidates_from_marking()` 创建 | 首组长度取 `calc_min_old_cset_length(num_infos)`，保证一轮 Mixed 至少能消化；后续每组至多 `G1OldCSetGroupSize=5` 个 Region |
| Retained 组 | 0 | Evacuation Failure 后保留下来的单个 Region | `add_retained_region_unsorted()` 创建单 Region 组 | 独立成组，便于任意一次 Evacuation 单独尝试回收，不与 marking 组混用 |
| Humongous 组 | 2 起递增 | `StartsHumongous` Region | `G1HeapRegion::set_starts_humongous()` 直接 `new G1CSetCandidateGroup()` 并 `add(this)` | 只为一个 Humongous 起始 Region 服务，支持 Eager Reclaim 检查；`clear_humongous()` 时释放 |

Young 组不是“每个 young Region 一张 RSet”，而是全局一张共享 CardSet。这张 CardSet 只在 `merge_heap_roots(true)` 时按 `young_regions_cardset()` 整体合并一次，合并完立刻 `young_regions_cset_group()->clear()`；搬运过程中新产生的 Survivor 会重新 `add` 进 young 组。这个设计把 young 代的 RSet 内存从“随 Region 数增长”压成“一张全局表”。

### Omission and Cost of In-Group References

`G1HeapRegionRemSet::add_reference()` 只检查目标 Region `_hr` 是否已加入候选组、状态不是 `Untracked`，然后把源 card 写入组 CardSet：

```cpp
// src/hotspot/share/gc/g1/g1HeapRegionRemSet.inline.hpp（JDK 25 摘录）
void G1HeapRegionRemSet::add_reference(OopOrNarrowOopStar from, uint tid) {
  assert(is_added_to_cset_group(), "pre-condition");
  assert(_state != Untracked, "must be");

  uint cur_idx = _hr->hrm_index();
  uintptr_t from_card = uintptr_t(from) >> CardTable::card_shift();

  if (G1FromCardCache::contains_or_replace(tid, cur_idx, from_card)) {
    return;
  }
  card_set()->add_card(to_card(from));
}
```

这里的 `cur_idx` 是**目标 Region** 的 `hrm_index()`，`from_card` 是源地址右移 `card_shift` 后的值，`to_card(from)` 再换算成相对堆基址的全局 card 下标：

```cpp
// src/hotspot/share/gc/g1/g1HeapRegionRemSet.inline.hpp（JDK 25 摘录）
uintptr_t G1HeapRegionRemSet::to_card(OopOrNarrowOopStar from) const {
  return pointer_delta(from, _heap_base_address, 1) >> CardTable::card_shift();
}
```

因此 CardSet 里保存的是“**源 card 的绝对下标**”，同一个源 card 如果既指向组内 A、又指向组内 B，只会存一份；扫描时从该 card 找到源对象，再检查对象里的每个引用是否指向当前 CSet。共享带来的两点约束必须记住：

- **不能按 Region 单独清 RSet**。只要 Group 还完整，组内所有 Region 共用一张 CardSet；移除单个 Region 要么拆组，要么在整组释放时一并清。实际路径是候选组从候选列表移除时 `clear(true /* uninstall_group_cardset */)`：遍历组内候选逐个 `uninstall_cset_group()` 并 `rem_set->clear(true /* only_cardset */)`，最后 `_card_set.clear()`。
- **共享 CardSet 不按 Region 重复计数**。`mem_size()` 只返回 `sizeof(G1HeapRegionRemSet) + code_roots_mem_size()`，不把组的 CardSet 摊到某个 Region 头上；`G1RemSetSummary` 单独统计各组 CardSet 的内存、occupied cards 与最大组，只有组长度为 1 时组大小才等价于单 Region 的 RSet 大小。

### From Group Creation to Teardown: A Full Lifecycle

Old marking 组的建立发生在并发周期 Remark 之后的候选构建。`G1CSetCandidateGroup::set_candidates_from_marking()` 的分组规则是：

- 先调用 `reset_next_group_id()`，把组号游标置回 2；
- 第一组的长度上限取 `p->calc_min_old_cset_length(num_infos)`，保证一轮 Mixed 至少能消化掉最小必要数量；
- 第一组装满后切换为固定上限 `G1OldCSetGroupSize`（默认 5），每组新建一个 `G1CSetCandidateGroup`，通过 `add()` 装入候选并写入 `_contains_map` 的 `CandidateOrigin::Marking`；
- 全部装完后把组追加到 `_from_marking_groups`，供后续 `finalize_old_part()` 挑选。

组内每个 Region 通过 `add()` → `hr->install_cset_group(this)` 拿到组指针；从这一刻起，写后屏障精炼线程对它的 `add_reference()` 就写入这张共享 CardSet。

当一组被选入 CSet 时，`G1CollectionSet::add_group_to_collection_set()` 做的是**解绑 Region、保留组对象**：对组内每个候选 Region 执行 `uninstall_cset_group()`（此时断言其 RSet 已经是 `Complete`），调用 `add_region_to_collection_set(r)` 设置 aging / region attr 并加入本轮旧代列表，最后把组追加到 `_collection_set_groups`。

Region 解绑后不再指向 CardSet，但组对象被挂到 `_collection_set_groups`，GC 的 merge 阶段直接按 `collection_set_groups()->at(...)->card_set()` 遍历它。暂停结束 `G1CollectionSet::clear()` 调用 `_collection_set_groups.clear()`，组析构时释放共享 CardSet 的内存；此时 Region 已经解绑，不需要再逐个清。

Young Region 的组指针则在扫描准备阶段被主动摘掉：

```cpp
// src/hotspot/share/gc/g1/g1HeapRegion.cpp（JDK 25 摘录）
void G1HeapRegion::prepare_remset_for_scan() {
  if (is_young()) {
    uninstall_cset_group();
  }
  _rem_set->reset_table_scanner();
}
```

`prepare_remset_for_scan()` 在 GC 准备阶段对每个 Region 调用：young 解绑，随后 `merge_heap_roots(true)` 先合并 `young_regions_cardset()`，再把 young 组清空，新的 Survivor 在转移时重新加入；`reset_table_scanner()` 则复位 CardSet 哈希表扫描器，供本轮合并使用。

## What Is Stored: CardSet Hash Table, FromCardCache and Code Roots

### CardSet Hash Table Key Is the Source Region

`G1CardSet` 的主结构是 `G1CardSetHashTable`，值为 container 指针；哈希键并不是目标 Region，而是 **card 所属堆内存的 `card_region_idx`（源 card 在“每 Region 若干 card-region”里的编号）**。合并时的映射逻辑正好说明这一点：

```cpp
// src/hotspot/share/gc/g1/g1HeapRegionRemSet.inline.hpp（JDK 25 摘录，节选）
void do_containerptr(uint card_region_idx, size_t num_occupied,
                     G1CardSet::ContainerPtr container) override {
  CardOrRanges<Closure> cl(_cl,
                           card_region_idx >> _log_card_regions_per_region,
                           (card_region_idx & _card_regions_per_region_mask) << _log_card_region_size);
  _card_set->iterate_cards_or_ranges_in_container(container, cl);
}
```

- `card_region_idx >> log2_card_regions_per_region` 得到 **源 Region 下标**，作为 `start_iterate(tag, region_idx)` 的参数；
- 低位右移复原成该 Region 内的 card 偏移，再叠加 `region_idx << LogCardsPerRegion` 得到全局 card 下标。

所以合并阶段的过滤可以做得非常早：`G1MergeCardSetClosure::start_iterate()` 首先调用 `remember_if_interesting(region_idx)`，只有“源 Region 是已提交的 Old / Humongous 且不在 CSet 中”才继续遍历容器；源 Region 在 CSet、已释放或未提交的卡直接跳过。这与“CSet 内部引用不需要作为外部根扫描”是同一件事的两面。

容器本身的逐级粗化（`ContainerInlinePtr → ArrayOfCards → Howl → Full`，Howl 内部再用 `BitMap`）和 `G1CardSet` 的原子更新、内存池在 [CardSet 内存管理](/docs/CS/Java/JDK/JVM/GC/G1/CardSetMemory.md) 里展开；从 RSet 视角只需记住两个接口语义：

- `iterate_cards_or_ranges_in_container()` 对细粒度容器逐张回调 `do_card(card_idx)`，对 `BitMap` / `Full` 这类粗容器回调 `do_card_range(start_idx, length)`；
- 粗化只会让“同一组 card”用更省内存的方式表示，不会改变“这些 card 对应的源 Region 有一条指向本组的引用”这一事实。

### G1FromCardCache: The Refinement Side's "Most Recent Card"

`G1FromCardCache` 是静态二维数组：行是保留的堆 Region，列是并发写 RSet 的工作槽位（`num_par_rem_sets()` = `G1DirtyCardQueueSet::num_par_ids() + G1ConcRefinementThreads + MAX2(ConcGCThreads, ParallelGCThreads)`）。`contains_or_replace(worker_id, region_idx, card)`：

- 若该槽位已经是同一张 card，返回 true，跳过 `add_card()`；
- 否则覆盖槽位并返回 false，继续 `add_card()`。

它只做“最近一次”的近似去重，不是完整集合；真正防止重复的还是 `G1CardSet::add_card()` 的容器级幂等（同一 card 在 Inline / Array / BitMap 中重复添加不会重复计数）。

缓存必须跟随 RSet 生命周期失效：

- `clear_fcc()` 在状态切换 `set_state_untracked()` / `set_state_updating()` / `set_state_complete()` 以及 `clear()` 中调用，按 Region 清掉所有 worker 槽位；
- Region 释放、组拆解、Evacuation Failure 后 Region 降级都会经过 `clear()`，避免把“旧 RSet 已有这张卡”的结论带到新身份；
- 精炼线程的 worker_id 通过 `worker_id + num_par_ids()` 平移，避开 mutator 协助与 GC worker 占用的槽位（见 [并发精炼](/docs/CS/Java/JDK/JVM/GC/G1/Refinement.md)）。

```cpp
// src/hotspot/share/gc/g1/g1FromCardCache.cpp（JDK 25 摘录，节选）
uint G1FromCardCache::num_par_rem_sets() {
  return G1DirtyCardQueueSet::num_par_ids() + G1ConcRefinementThreads +
         MAX2(ConcGCThreads, ParallelGCThreads);
}

void G1FromCardCache::clear(uint region_idx) {
  uint num_par_remsets = num_par_rem_sets();
  for (uint i = 0; i < num_par_remsets; i++) {
    set(i, region_idx, InvalidCard);
  }
}
```

### Code Roots: The Only Non-Card Part of RSet

`G1HeapRegionRemSet::_code_roots` 保存“代码缓存里的 nmethod 含有指向本 Region 的 oop”这类根。它不共享、也不进 `G1CardSet`，而是独立的 `G1CodeRootSet`，有自己的锁协议：

- safepoint 内修改需持该 Region RSet 的锁；
- safepoint 外修改由 `CodeCache_lock` 保护；
- `clean_code_roots(hr)` 在 Region 回收或搬迁时清掉不再指向该 Region 的 nmethod；
- `scan_collection_set_code_roots()` 在 GC 中按 CSet 增量遍历每个 Region 的 `code_roots_do()`，把 nmethod 交给弱/强处理闭包。

类卸载与 `G1CodeRootSet` 的过滤细节见 [Code Root 与类卸载](/docs/CS/Java/JDK/JVM/GC/G1/ClassUnloading.md)；从 RSet 角度看，它解释了一个常见疑问：**为什么只盯着 `G1CardSet` 的占用还不够**——代码根内存与数量由 `G1RemSetSummary` 单独统计，也会随 Region 生命周期变化。

## Tracking States and Concurrent Rebuild

### Three States and Invariants

`G1HeapRegionRemSet` 的 `_state` 只有 `Untracked / Updating / Complete`，状态切换集中在内联头里，并且都带断言：

```cpp
// src/hotspot/share/gc/g1/g1HeapRegionRemSet.inline.hpp（JDK 25 摘录，节选）
void G1HeapRegionRemSet::set_state_untracked() {
  guarantee(SafepointSynchronize::is_at_safepoint() || !is_tracked(),
            "Should only set to Untracked during safepoint but is %s.", get_state_str());
  if (_state == Untracked) return;
  clear_fcc();
  _state = Untracked;
}

void G1HeapRegionRemSet::set_state_updating() {
  guarantee(SafepointSynchronize::is_at_safepoint() && !is_tracked(),
            "Should only set to Updating from Untracked during safepoint but is %s", get_state_str());
  clear_fcc();
  _state = Updating;
}

void G1HeapRegionRemSet::set_state_complete() {
  clear_fcc();
  _state = Complete;
}
```

三态的语义分别是：

- **Untracked**：不维护 RSet；并发精炼线程在调用 `add_reference()` 前会由 `G1ConcurrentRefineOopClosure` 过滤 `region_attr.remset_is_tracked()`，debug 构建下 `add_reference()` 内部也有 `assert(_state != Untracked)` 兜底；
- **Updating**：正在并发重建 RSet，此时允许写后屏障继续追加新引用（状态不是 Untracked），但重建尚未完成，不能被当作“完整 RSet”用于 CSet 选择；
- **Complete**：RSet 完整，可参与候选效率预测和合并扫描。

状态由 `G1RemSetTrackingPolicy` 在几个固定节点驱动：

| 节点 | 调用 | 规则 |
| :-- | :-- | :-- |
| Region 分配 | `update_at_allocate(r)` | 新 Old 默认 `Untracked`；Young 与 Humongous 直接 `Complete`（Humongous 需要 Eager Reclaim） |
| Remark 选候选 | `update_old_before_rebuild(r)` | `live_bytes < mixed_gc_live_threshold_bytes()` 且未 tracked 的 Old → `Updating`，返回“需要 rebuild” |
| Remark 选候选 | `update_humongous_before_rebuild(r)` | `StartsHumongous` 的 `typeArray` 且未 tracked → 整段 Humongous Region 都 `Updating` |
| Cleanup 收尾 | `update_after_rebuild(r)` | Old / Humongous 若为 `Updating` → `Complete`；非 Eager Reclaim 候选的 Humongous 丢弃 CardSet |
| Region 释放 / 失败降级 | `clear(only_cardset, keep_tracked)` | 见下一节 |

### Why Updating Is Needed: The Full Concurrent Rebuild Path

新 Old Region 在分配时是 `Untracked`，写屏障不会为它维护 RSet。等到一轮并发标记结束，Remark 算出每个 Old Region 的 `live_bytes`；只有可能进入 Mixed 候选的 Region（低于 `G1MixedGCLiveThresholdPercent`）才被选中做 RSet rebuild。此时把状态置为 `Updating` 并记录该 Region 的 `top_at_rebuild_start`（TARS）：

```cpp
// src/hotspot/share/gc/g1/g1ConcurrentMark.cpp（JDK 25 摘录，节选）
} else if (hr->is_old()) {
  uint region_idx = hr->hrm_index();
  hr->note_end_of_marking(_cm->top_at_mark_start(hr), _cm->live_bytes(region_idx),
                          _cm->incoming_refs(region_idx));

  const bool is_live = hr->live_bytes() != 0 || hr->has_pinned_objects();
  if (is_live) {
    if (tracker->update_old_before_rebuild(hr)) {
      _num_selected_for_rebuild++;
    }
    _cm->update_top_at_rebuild_start(hr);
  } else {
    reclaim_empty_old_region(hr);
  }
}
```

Rebuild 发生在并发周期的 **Remark → Concurrent Rebuild Remembered Sets and Scrub Regions → Cleanup** 之间，由并发标记线程直接执行，不是 STW。扫描每个被选中的 Region 时同时承担两件事：**scrub**（把死对象区间填成 filler，恢复可解析性）与 **rebuild**（遍历活对象，把指向其他 Region 的引用补进目标的 RSet）；边界是 `parsable_bottom`（决定要 scrub 到哪里）和 TARS（决定要扫描到哪里）。扫描过程中用 marking bitmap 区分活对象与死对象：

- **黑对象**（bitmap 标记）：调用 `obj->oop_iterate(&_rebuild_closure)`；对每个跨 Region 引用，若目标 Region 的 RSet 已 tracked，且源 / 目标不在同一个候选组，就调用目标的 `add_reference(p, worker_id)`；同一 Region 的引用直接跳过；
- **白对象**（死对象）：`fill_range_with_dead_objects()` 用 filler 覆盖，帮助后续对象遍历跳过空洞；
- 超大对象按 `G1RebuildRemSetChunkSize` 分块扫描，并在块与块之间调用 `do_yield_check()`，避免长时间占住 safepoint 协作；如果期间 Region 被年轻 GC 回收，TARS 被清空即停止处理该 Region。

对应的 rebuild 闭包非常短：

```cpp
// src/hotspot/share/gc/g1/g1OopClosures.inline.hpp（JDK 25 摘录）
template <class T> void G1RebuildRemSetClosure::do_oop_work(T* p) {
  oop const obj = RawAccess<MO_RELAXED>::oop_load(p);
  if (obj == nullptr) return;
  if (G1HeapRegion::is_in_same_region(p, obj)) return;

  G1HeapRegion* to = _g1h->heap_region_containing(obj);
  G1HeapRegionRemSet* rem_set = to->rem_set();
  if (rem_set->is_tracked()) {
    G1HeapRegion* from = _g1h->heap_region_containing(p);
    if (from->rem_set()->cset_group() != rem_set->cset_group()) {
      rem_set->add_reference(p, _worker_id);
    }
  }
}
```

注意它的方向：**扫描的是源 Region（刚被选为候选的 Old Region）的活对象，写入的是目标 Region 的 RSet**。所以一次 rebuild 同时会：

- 为被选中的 Old Region 补齐“别人指向它”的 RSet（其他人扫描时把引用加进来）；
- 让这个 Old Region 的 RSet 进入 `Complete`，成为可供 Mixed GC 使用的完整候选；
- 跳过同组引用：如果源和目标已经在同一个候选组，它们会一起被搬走，不需记录。

Cleanup 暂停中 `G1UpdateRegionsAfterRebuild` 遍历所有 Region 调用 `update_after_rebuild()`，把 `Updating` 落成 `Complete`；与此同时非 Eager Reclaim 候选的 Humongous 若 CardSet 过大，会被 `clear(true /* only_cardset */)` 清掉，避免长期占内存。

<div style="text-align: center;">

![RSet tracking 状态机与并发 rebuild 的时间位置](./img/g1-rset-tracking-rebuild-sketch.svg)

</div>

<p style="text-align: center;">图 2. RSet tracking 状态机与并发 rebuild：新 Old 从 Untracked 开始；Remark 按 live_bytes 选出 rebuild 候选并置 Updating、记录 TARS；并发 Rebuild and Scrub 扫描活对象，为已 tracked 的目标组追加引用；Cleanup 把 Updating 落成 Complete；释放、失败降级或丢弃时回到 Untracked。</p>

## GC Pause: Merge RSet onto the Card Table

### Why Merge into the Card Table First

如果暂停里直接遍历每张 RSet 扫对象，同一条引用可能被 RSet 与日志缓冲重复扫描，源对象还可能被多次走到。G1 的做法是让**卡表成为统一工作列表**：`G1CardTable` 的源码注释直接说明了这个设计：

```cpp
// src/hotspot/share/gc/g1/g1CardTable.hpp（JDK 25 摘录，节选）
// During evacuation we use the card table to consolidate the cards we need to
// scan for roots onto the card table from the various sources. Further it is
// used to record already completely scanned cards to avoid re-scanning them
// when incrementally evacuating the old gen regions of a collection set.
//
// The merge at the start of each evacuation round simply sets cards to dirty
// that are clean; scanned cards are set to 0x1.
//
// This means that the LSB determines what to do with the card during evacuation
// given the following possible values:
//
// 11111111 - clean, do not scan
// 00000001 - already scanned, do not scan
// 00000000 - dirty, needs to be scanned.
```

JDK 25 的卡值编码如下：

| 卡值 | 十六进制 | 含义 | 扫描判定 |
| :-- | :--: | :-- | :-- |
| `clean_card_val()` | `0xFF` | clean | LSB 为 1，不扫 |
| `dirty_card_val()` | `0x00` | dirty，需要扫描 | LSB 为 0，扫描 |
| `g1_young_card_val()` | `0x02` | young Region 的卡标记 | LSB 为 0，但 young 源 Region 不在扫描集合 |
| `g1_scanned_card_val()` | `0x01` | 本次 GC 已扫过 | LSB 为 1，不扫 |

`mark_clean_as_dirty()` 只把 `clean_card_val()` 改成 dirty，遇到 `0x01`（已扫过）保持不变；`mark_range_dirty()` 对 `BitMap` / `Full` 容器的连续 card 做按字批量修改，并保留已经扫描的卡。合并阶段因此天然幂等：多个来源（RSet、日志缓冲、Humongous 候选）标同一张卡，最终只有 clean→dirty 的第一次生效。

### G1RemSetScanState: Splitting "Dirty" into Region, Chunk, and Processed Bits

合并和扫描的临时状态全部放在 `G1RemSetScanState`：

- `_card_table_scan_state[region]`：每个 Region 已领取到的 card 位置（claim 游标），从 0 到 `CardsPerRegion`；
- `_region_scan_chunks[...]`：每个 Region 按 chunk 划分的“是否含脏卡”布尔数组；`G1CardTableChunkClaimer` 只领取 `chunk_needs_scan()` 为 true 的 chunk；
- `_scan_top[region]`：本轮允许扫描的 `top()` 快照。`prepare_region_for_scan(r)` 只给**不在 CSet 的 Old / Humongous** 设置 `r->top()`；CSet 内 Region 保持 null（不扫），原因是非 CSet 区的对象不会在本轮被搬走，`top()` 在暂停内稳定；而 CSet 内对象会移动 / 失效；
- `_next_dirty_regions`：本轮 merge 标记出的、等待 `scan_heap_roots()` 扫描的源 Region 集合；`_all_dirty_regions`：本轮所有被“弄脏过卡表”的 Region，供暂停末尾统一清回 clean；
- `G1DirtyRegions` 用 `_contains` 数组 + `Atomic::cmpxchg` 做无锁去重，允许多个 merge worker 并发登记同一个源 Region 而不重复加入。

`prepare_for_scan_heap_roots()` → `prepare()` 会清空所有 `_scan_top`；`prepare_for_merge_heap_roots()` 在每个 evacuation phase 开始前重置 claim 游标与 chunk 标记；`complete_evac_phase(merge_dirty_regions)` 在有多次 evacuation 时把 `_next_dirty_regions` 并进 `_all_dirty_regions`，并清空下一阶段要用的集合。

### merge_heap_roots: Four Sources, One Entry

`G1RemSet::merge_heap_roots(bool initial_evacuation)` 是暂停内 RSet 处理的总驱动。它启动一个 `G1MergeHeapRootsTask`，按 worker 并行做三件事：

1. **合并 Eager Reclaim 候选（`MergeER`）**：如果本轮有 `has_humongous_reclaim_candidates()`，任意一个 worker 用 `G1FlushHumongousCandidateRemSets` 遍历 Humongous 候选 Region（要求 RSet `Complete` 且占用不超过 `G1EagerReclaimRemSetThreshold`），把其 RSet 合并进卡表，再以 `clear(only_cardset=true, keep_tracked=true)` 清掉卡片部分并保持跟踪；这是 Humongous 判断“是否能立刻整块回收”的反向引用入口。
2. **合并 CSet 候选组与 young 共享表（`MergeRS`）**：并行调用 `collection_set()->merge_cardsets_for_collection_groups(merge, worker_id, num_workers)`，按 `_selected_groups_inc_part_start` 到 `_selected_groups_cur_length` 的 **CSet 组**切分给 worker，每组只 `iterate_for_merge` 一次；若 `initial_evacuation`，另外合并一次 `g1h->young_regions_cardset()`。
3. **合并剩余 DCQS 日志缓冲（`MergeLB`）**：只在 initial 阶段执行。`G1MergeHeapRootsTask` 构造时已经 `take_all_completed_buffers()` 并按 entry 数均分到每 worker 的 `_dirty_card_buffers` 栈，避免多个 worker 争抢共享队列；worker 用 `G1MergeLogBufferCardsClosure` 逐卡检查“当前仍是 dirty”且“源 Region 可处理”，再登记脏 Region / chunk。

合并核心闭包 `G1MergeCardSetClosure` 对细粒度与粗粒度容器走两条路径：

- `do_card(card_idx)`：把卡表上对应位置的卡交给 `mark_clean_as_dirty()`；只有原本是 clean、这次真正变成 dirty 时才登记该卡所在的 chunk，避免重复标记；
- `do_card_range(start_card_idx, length)`：对应 `BitMap` / `Full` 等范围表示，直接调用 `mark_range_dirty()` 做按字批量标脏，再调用 `set_chunk_range_dirty()` 登记整段 chunk，不需要逐张卡判断。

这种分工让 CardSet 的表示粒度直接决定合并成本：细容器按 card 粒度精确标脏，粗容器按区间批量处理；无论哪种，写入卡表的动作都保持“已扫描的 `0x01` 不会被重新弄脏”。合并处理的卡数（`MergeRSCards`）与容器数记入 `MergeRS` 工作项的子统计，在 `gc+phases` 与 `G1RemSetSummary` 中可对照。

`merge_heap_roots()` 在 worker 结束后还有两个收尾动作：

- `policy()->record_card_rs_length(young_regions_cardset()->occupied())`：记录 young RSet 的 card 占用，作为年轻代长度预测的输入之一；
- `young_regions_cset_group()->clear()`：young 组已合并完，立即清空；转移中新生的 Survivor 再重新加入。

另外，每个 worker 在合并 CSet 之后还会执行 `G1ClearBitmapClosure`：遍历当前 CSet increment，对处于 Concurrent Cleanup for Next Mark 的 Old Region 清 marking bitmap 并重置 TAMS，确保后续 Evacuation Failure 可以使用 bitmap 记录 self-forward 对象（细节见 [Evacuation Failure](/docs/CS/Java/JDK/JVM/GC/G1/EvacuationFailure.md)）。

### scan_heap_roots: Claim by Chunk, Scan by Dirty Block

合并完成后，`G1EvacuateRegionsTask` / `G1EvacuateOptionalRegionsTask` 的根扫描阶段调用 `scan_heap_roots()`。它遍历 `_next_dirty_regions`，对每个源 Region 构造 `G1ScanHRForRegionClosure`：

- 用 `G1CardTableChunkClaimer` 原子领取 chunk（一次 `claim_cards_to_scan()` 前进一个 `_scan_chunks_shift` 对应的大小），只处理 `chunk_needs_scan()` 为 true 的 chunk；
- `ChunkScanner` 以 `size_t` 为单位按字检查卡值：`is_card_dirty(card)` 用 `(*card & 0x1) == 0` 判断，能一次跳过 8 个连续 clean / already_scanned 卡；找到一段连续 dirty 后回调 `do_claimed_block(dirty_l, dirty_r)`；
- `do_claimed_block()` 先把这段 dirty 卡改成 `_scanned_card_value`（initial 阶段是 `clean_card_val()`，optional 阶段是 `g1_scanned_card_val()`），再按 `scan_top` 裁剪扫描范围：`card_start >= top` 直接返回；`scan_end = MIN2(card_start + num_cards * card_size, top)`；
- `_scanned_to` 记录“本 worker 在这个 Region 已走到哪里”，若 `scan_end <= _scanned_to` 就跳过；否则从 `MAX2(card_start, _scanned_to)` 扫到 `scan_end`，这样跨多个 chunk 的超大对象不会被反复从头遍历；
- `scan_memregion()` 调用 `oops_on_memregion_seq_iterate_careful<true>(mr, &card_cl)`，把 `card_region` 内对象交给 `G1ScanCardClosure`。

`G1ScanCardClosure::do_oop_work()` 对每个非空引用做三路分流：

```cpp
// src/hotspot/share/gc/g1/g1OopClosures.inline.hpp（JDK 25 摘录，节选）
const G1HeapRegionAttr region_attr = _g1h->region_attr(obj);
if (region_attr.is_in_cset()) {
  prefetch_and_push(p, obj);
  _heap_roots_found++;
} else if (!G1HeapRegion::is_in_same_region(p, obj)) {
  handle_non_cset_obj_common(region_attr, p, obj);
  _par_scan_state->enqueue_card_if_tracked(region_attr, p, obj);
}
```

- **指向 CSet**：`prefetch_and_push()` 把引用压入当前 worker 的转移队列，由后续 `ObjCopy` 阶段复制对象；这是真正需要搬走的根；
- **同 Region**：直接跳过；
- **指向非 CSet 的其他 Region**：先处理两类特殊目标——Humongous 候选调用 `set_humongous_is_live(obj)`；optional Region 则 `remember_reference_into_optional_region(p)` 记下 oop 位置，供后续 optional 扫描使用；随后 `enqueue_card_if_tracked()` 在目标 Region 仍 tracked 时把源卡重新入 `_rdc_local_qset`，防止“本轮没搬走的目标”丢失后续引用（Evacuation Failure 场景下也靠它给失败 Region 收集额外 card）。

最后，`scan_heap_roots` 把 `cards_scanned`、`blocks_scanned`、`chunks_claimed`、`heap_roots_found` 记录到 `ScanHR` / `OptScanHR` 工作项，`_rem_set_root_scan_time` 记阶段耗时；`_rem_set_trim_partially_time` 计入 `ObjCopy` 的部分时间，表示扫描过程中顺便做的队列裁剪。

### Optional Evacuation: What 0x01 Means

一次暂停可能有多轮 Evacuation：先 initial CSet，然后在剩余暂停预算内不断把 optional 组加入 CSet 再搬。RSet 侧的差别集中体现在三个参数上：

| 阶段 | merge 调用 | 合并来源 | 扫描卡值 | 用途 |
| :-- | :-- | :-- | :-- | :-- |
| Initial | `merge_heap_roots(true)` | young 共享表 + initial CSet 组 + 剩余日志缓冲 | `clean_card_val()` | 本轮扫完即干净，后续可选阶段若再次需要会被重新标脏 |
| Optional | `merge_heap_roots(false)` | 仅新选中的 optional CSet 组 | `g1_scanned_card_val()`（`remember_already_scanned_cards=true`） | 记下“这张卡在本次 GC 已经彻底扫过”，后续 optional 阶段不会重复标脏重扫 |

Optional 阶段的 `merge_heap_roots(false)` 不合并 young 表、也不消费剩余日志缓冲；扫描阶段使用 `OptScanHR` / `OptMergeRS` 阶段统计；每轮 optional 结束调用 `complete_evac_phase(true)`，把新标记的 `_next_dirty_regions` 并入 `_all_dirty_regions`，最终由 `G1ClearCardTableTask` 一并清表。需要额外注意：可选 Region 在 initial 阶段尚未进入 CSet，之前扫到的“指向它的引用”不会在 initial 转移，而是通过 `remember_reference_into_optional_region()` 暂存；随后 `scan_collection_set_optional_roots()` 扫描这些暂存引用，弥补合并时它还没被选中的空档。

### ClearCardTable: Cleaning Up at Pause End

所有 evacuation phase 结束后，Cleanup 阶段执行 `create_cleanup_after_scan_heap_roots_task()` 返回的 `G1ClearCardTableTask`：

- 对 `_all_dirty_regions` 中的每个 Region 调用 `r->clear_cardtable()`，把本轮被 RSet 合并或扫描改写过的卡恢复成 clean；
- 任务析构时调用 `_scan_state->cleanup()` 删除 `_all_dirty_regions` 与 `_next_dirty_regions`；
- CSet 内 Region 在合并阶段由 `G1ClearBitmapClosure` 加入 `_all_dirty_regions`，因为它们的卡表可能残留 `g1_young_card_val()` 或未扫描的脏标记，必须整块清掉。

<div style="text-align: center;">

![GC 暂停内的 RSet 合并、扫描与清表流程](./img/g1-rset-merge-scan-sketch.svg)

</div>

<p style="text-align: center;">图 3. GC 暂停内的 RSet 合并、扫描与清表：prepare 为 CSet 外的 Old / Humongous 记录 scan_top；merge 把 young 共享表、CSet 组、Humongous 候选和日志缓冲投影成卡表脏位并登记脏 Region / chunk；scan 按 chunk 领取脏块，把引用分流到转移队列或写回跟踪；最后 ClearCardTable 统一清表。</p>

## Cleanup and Lifecycle of RSet Entries

### clear(): The RSet Master Switch

`G1HeapRegionRemSet::clear(bool only_cardset, bool keep_tracked)` 是所有清理路径的汇合点：

```cpp
// src/hotspot/share/gc/g1/g1HeapRegionRemSet.cpp（JDK 25 摘录）
void G1HeapRegionRemSet::clear(bool only_cardset, bool keep_tracked) {
  if (!only_cardset) {
    _code_roots.clear();
  }
  clear_fcc();

  if (is_added_to_cset_group()) {
    card_set()->clear();
  }

  if (!keep_tracked) {
    set_state_untracked();
  } else {
    assert(is_tracked(), "must be");
  }
}
```

调用者按目的选择三种组合：

- `clear(false, false)`：整张 RSet 作废（含代码根），状态回 `Untracked`；Region 释放、Full GC 重置元数据、候选组整体移除时使用；
- `clear(true, false)`：只清共享 CardSet 并回到 `Untracked`，用于 Humongous 的 `clear_humongous()`、候选组 `clear(true)` 中的逐 Region 清理；
- `clear(true, true)`：只清共享 CardSet、保留 tracking，用于 Eager Reclaim 候选合并后清卡，以及 Evacuation Failure 中按 `retain_region` 决定保留的 Region（`handle_evacuation_failure(retain)` 传入）。

注意 `card_set()->clear()` 作用于**共享 CardSet**，只在组内 Region 都已解绑（`is_added_to_cset_group()==false`）时跳过。实际代码中组拆解路径是“先逐个 `uninstall_cset_group()` 再 `rem_set->clear(true)`”，此时 `is_added_to_cset_group()` 已为 false，`clear()` 不再清共享 CardSet，最后由 `G1CSetCandidateGroup::clear()` 调 `_card_set.clear()` 统一清空。这正是共享归属下必须成对理解的地方：**Region 解绑与 CardSet 清空是两步，不在同一个 Region 上重复做**。

### Normal GC: From Candidate to Release

```text
候选组产生
  └─ 组 CardSet 接收写屏障精炼进来的 card
       └─ 组被选入 CSet：Region uninstall_cset_group，组挂入 _collection_set_groups
            └─ merge_heap_roots：按组遍历 CardSet → 卡表脏位
                 └─ scan_heap_roots：扫引用、转移对象
                      └─ ClearCardTable：卡表清回 clean
                           └─ G1CollectionSet::clear：删除组，析构释放共享 CardSet 内存
```

如果 Region 在 CSet 中搬运成功，`FreeCollectionSetTask` 把它加入 free list，它的 RSet 组已解绑，等待下一轮分配时由 `G1HeapRegion` 重置；如果只有部分搬出进入 Retained 流程，`handle_failure` 会调用 `clear(true, keep_tracked=retain)`，保留 tracking 的 Region 继续挂在 retained 单 Region 组里参与后续 Evacuation。

### Boundary with Evacuation Failure and Concurrent Marking

三条容易混淆的边界：

1. **Evacuation Failure 的 Retained Region**：失败 Region 的对象留在原 Region，Region 从 CSet 移回 Old，但 `rem_set()->clear(true, keep_tracked=true)` 保留其 tracking 与 CardSet 的空壳；随后如果 JNI pin 释放、下一轮成功搬空，它就沿正常路径释放。若因 pinned 老化被放弃，则清 `region_attr`、卸载 CardSet、从 retained 移除，降级为“无记忆集的普通 Old”。
2. **并发标记期间的 RSet rebuild**：只针对被 Remark 选中且 `live_bytes` 低于阈值的 Old / 类型数组 Humongous；rebuild 在并发标记线程中执行，不是每个 Old Region 都建 RSet。未 selected 的 Old Region 继续 `Untracked`，直到某轮标记认为它值得回收才会被选中。
3. **Full GC**：Full GC 不走 G1 的增量 RSet 合并链路，而是Reset metadata、清空/重建必要结构；Full GC 后 Region 可能被重组，RSet tracking 状态按分配阶段重新开始，旧 CardSet 在 `G1FullGCResetMetadataTask` 中 `uninstall_cset_group()`，后续重建需要再走 Marking → Remark → Rebuild 流程。

## Observability and Tuning

### Which Logs and Metrics to Watch

```bash
# RSet / refine 相关日志（JDK 25 实际 tag：gc+remset、gc+refine）
java -Xlog:gc+remset=trace,gc+refine=trace -jar app.jar

# 周期性打印 RSet 汇总（需要 trace 级 gc+remset 才会输出）
java -Xlog:gc+remset=trace \
     -XX:+UnlockDiagnosticVMOptions -XX:G1SummarizeRSetStatsPeriod=5 -jar app.jar

# 阶段耗时：MergeRS / MergeLB / MergeER / ScanHR / ScanHR / ClearCardTable / Opt*
java -Xlog:gc+phases=debug -jar app.jar

# 查看 RSet / 卡表相关 flag 的最终值
java -XX:+PrintFlagsFinal -version | grep -E 'G1ConcRefinement|G1RSetUpdating|G1UpdateBufferSize|UseCondCardMark|G1SummarizeRSetStats'
```

`gc+remset=trace` 的汇总由 `G1RemSetSummary` 生成，字段包括：

- 全部 RSet 的 `mem_size / unused`、按 Young / Old / Humongous / Free 分组的占用比例；
- `occupied cards represented`：所有组 CardSet 中被占据的 card 总数；
- `Region with largest rem set` 与 `Collectionset Candidate Group with largest cardset`：分别定位最大的单 Region RSet 与最大的组 CardSet；
- `Total heap region code root sets sizes`、`code roots represented`：代码根部分独立统计；
- `Coarsening (recent) / (all)`：最近一次与累计的容器粗化统计（`G1CardSet::print_coarsen_stats()`）。

`gc+phases=debug` / `gc+phases` 工作项里与 RSet 直接相关的阶段：

| 阶段 | 含义 | 正常预期 | 异常信号 |
| :-- | :-- | :-- | :-- |
| `MergeER` | Humongous 候选 RSet 合并 | 只在存在候选时出现，占比小 | 长期偏高说明 Eager Reclaim 候选 RSet 过大 |
| `MergeRS` | CSet 组 + young 共享表合并进卡表 | 与 CSet 大小、CardSet 容器数成正比 | 占比高且 `ScanHR` 同步升高，优先检查 `G1OldCSetGroupSize` 与候选质量 |
| `MergeLB` | 剩余 DCQS 日志缓冲合并 | 并发精炼跟得上时很小 | 与 `gc+ergo+refine` 的 `actual` 一起看，判断是否并发精炼没追上 |
| `ScanHR` | 扫描脏 card 内对象 | 与脏卡数、对象数相关 | 若 `logged_dirty_cards` 低但 `ScanHR` 高，主导是 CSet 自身 RSet 扫描而非精炼积压 |
| `ClearCardTable` | 暂停末尾清卡表 | 很小 | 异常高说明脏 Region 过多或扫描范围被过度放大 |

### Tuning Decision Order

1. **先区分“精炼积压”与“候选扫描”**：看 `gc+ergo+refine=debug` 的 `GC refinement: goal / actual / exceeded goal`，再对照 `gc+phases` 的 `MergeLB` 与 `ScanHR`。如果 `MergeLB` 很小、`ScanHR` 大且 `logged_cards` 占比低，说明暂停成本主要来自 CSet 自身的 RSet 扫描，应该调候选策略（`G1MixedGCLiveThresholdPercent`、`G1HeapWastePercent`、`G1OldCSetRegionThresholdPercent`），而不是加精炼线程。
2. **`G1OldCSetGroupSize` 影响共享粒度**：调大可以让更多 Old Region 共享 CardSet、减少组间重复记录与组对象数，但同组内引用被省略得更多，单组预测与搬运粒度也更大；调小则相反。默认 5 是吞吐与粒度的折中，不要与 `G1MixedGCCountTarget` 混淆（后者决定一轮 Mixed 至少选多少 Region）。
3. **RSet 内存偏高先看容器与分组**：`gc+remset=trace` 的 `Collectionset Candidate Group with largest cardset` 与 `Coarsening` 统计能区分“单组 CardSet 过大”与“容器粗化频繁”；结合 `G1SummarizeRSetStatsPeriod` 观察多次 GC 间增量，再看 `G1HeapWastePercent` / `G1MixedGCLiveThresholdPercent` 是否让低收益 Region 长期留在候选列表。
4. **RSet 更新预算与精炼线程数交给控制回路**：`G1ConcRefinementThreads`、`G1RSetUpdatingPauseTimePercent`、`G1UpdateBufferSize` 的作用与副作用已在 [并发精炼](/docs/CS/Java/JDK/JVM/GC/G1/Refinement.md) 完整分析；RSet 侧只提供统计与阶段耗时，不建议脱离 `pending_cards_target`、`logged_cards_time_ms` 单独调参。
5. **JDK 26 的 JEP 522 属于基线之后**：双卡表、去同步是 JDK 26 的改进，不能把它的吞吐结论套到 JDK 25 的 DCQS + 单卡表行为上。

## Links

- [G1 枢纽页](/docs/CS/Java/JDK/JVM/GC/G1.md)
- [G1 并发精炼](/docs/CS/Java/JDK/JVM/GC/G1/Refinement.md)
- [G1 CardSet 内存管理](/docs/CS/Java/JDK/JVM/GC/G1/CardSetMemory.md)
- [G1 Barrier](/docs/CS/Java/JDK/JVM/GC/G1/Barrier.md)
- [G1 Evacuation](/docs/CS/Java/JDK/JVM/GC/G1/Evacuation.md)
- [G1 Evacuation Failure](/docs/CS/Java/JDK/JVM/GC/G1/EvacuationFailure.md)

## References

1. [JEP 522: G1 GC: Improve Throughput by Reducing Synchronization](https://openjdk.org/jeps/522)
2. [JDK-8343782: G1: Group regions in the Collection Set Candidates](https://bugs.openjdk.org/browse/JDK-8343782)
3. [OpenJDK G1 源码（JDK 25）](https://github.com/openjdk/jdk/tree/jdk-25-ga/src/hotspot/share/gc/g1)
4. [OpenJDK Bug System - G1 RSet / CardSet 相关缺陷列表](https://bugs.openjdk.org/issue?jql=project%3DJDK%20AND%20component%3Dhotspot%20AND%20labels%3Dgc-g1-remset)