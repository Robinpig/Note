## Introduction

Java 的四类特殊引用——`SoftReference`、`WeakReference`、`FinalReference`、`PhantomReference`——都不是“普通强引用”。GC 必须先把引用对象本身当作普通对象标记到，才能知道“有一个引用关系存在”；但引用的**目标（referent）**是否还能存活，取决于它是否还有别的强引用链到达。于是回收器必须把“看到引用对象”和“决定引用目标死活”拆成两件事：

- **发现（discovery）**：扫描对象图时遇到一个引用对象，此时还不能确定 referent 的最终可达性，先把引用对象登记到 discovered list，暂不把 referent 当作强引用继续标记；
- **处理（processing）**：等强引用图标记完成、存活集合稳定后，再按引用强度决定保留 referent、清除引用并放入 `ReferenceQueue`，还是交给 Finalizer 复活链。

不同 GC 的差异通常只在这两步发生在什么时候、由哪些线程执行。G1 的特殊之处在于它**同时存在并发标记与增量式 STW 疏散**两条主线，因此它没有一套全局唯一的引用处理时机，而是维护**两个 `ReferenceProcessor` 实例**，并把“发现—处理”拆分到三条路径上：

1. **Young / Mixed 疏散暂停**：在 STW 中复制 CSet，同时在暂停中处理在本次暂停里发现的引用；
2. **并发标记周期的 Preclean 与 Remark**：并发阶段发现，Remark 暂停中处理；
3. **Full GC**：中止并发周期，改用“整个堆都是一个发现域”的 STW 处理器，在并行标记之后、压缩之前处理。

<div style="text-align: center;">

![G1 双引用处理器与发现域](./img/g1-refproc-dual-processor-sketch.svg)

</div>

<p style="text-align: center;">图 1. G1 双引用处理器与发现域：上方是 Region 化堆上的两个互补发现域——STW 处理器负责 CSet 与 Survivor，CM 处理器负责 Old 与 Humongous；下方是三条执行路径——Young/Mixed、Remark、Full GC——以及它们在生命周期中何时启用、处理、终止或丢弃各自的 discovered list。</p>

理解本页可以沿一条主线：**先看两个处理器如何划分发现域，再看共享的 `ReferenceProcessor` 如何处理 discovered list，最后分别看三条路径为它提供了哪四个闭包、如何排空标记或复制队列。** 寄存器与线程模型上的很多细节（为什么 G1 有两个处理器、为什么 CM 引用处理溢出后直接 fatal、为什么 Young GC 的 enqueue 要绕过全局 DCQ）都能由这条主线推出。

## Why G1 Needs Two ReferenceProcessors

### Construction and Thread Degrees

`G1CollectedHeap::ref_processing_init()` 在初始化时创建两个 `ReferenceProcessor`，并分别绑定自己的“是否属于发现域”闭包与 `is_alive_non_header` 闭包。两个处理器都跨越整个堆的地址空间——因为 G1 的 Region 可以让 CSet 分散在任意位置，处理器不能用连续地址区间表示自己的范围。

```cpp
// src/hotspot/share/gc/g1/g1CollectedHeap.cpp（JDK 25 摘录，节选）
_ref_processor_cm =
  new ReferenceProcessor(&_is_subject_to_discovery_cm,
                         ParallelGCThreads,                      // degree of mt processing
                         // We discover with the gc worker threads during Remark, so both
                         // thread counts must be considered for discovery.
                         MAX2(ParallelGCThreads, ConcGCThreads), // degree of mt discovery
                         true,                                   // Reference discovery is concurrent
                         &_is_alive_closure_cm);                 // is alive closure

_ref_processor_stw =
  new ReferenceProcessor(&_is_subject_to_discovery_stw,
                         ParallelGCThreads,                      // degree of mt processing
                         ParallelGCThreads,                      // degree of mt discovery
                         false,                                  // Reference discovery is not concurrent
                         &_is_alive_closure_stw);                // is alive closure
```

两者的差别可以先用一张表固定下来：

| 维度 | `_ref_processor_cm` | `_ref_processor_stw` |
| :--- | :--- | :--- |
| 服务对象 | 并发标记周期（并发发现 + Remark 处理） | Young / Mixed 疏散暂停与 Full GC |
| 发现是否并发 | `concurrent_discovery = true` | `concurrent_discovery = false`，发现只在 STW 中原子完成 |
| 发现线程度数 | `max(ParallelGCThreads, ConcGCThreads)`；Remark 时由 GC worker 一起参与发现 | `ParallelGCThreads` |
| 处理线程度数 | `ParallelGCThreads`，受 `ParallelRefProcEnabled` 约束 | 同左 |
| 发现域 | Old 或 Humongous Region 中的引用对象 | 当前 CSet 或 Survivor Region 中的引用对象 |
| 发现启用点 | `G1ConcurrentMark::post_concurrent_mark_start()` | `G1YoungCollector::pre_evacuate_collection_set()`；Full GC 在 `prepare_collection()` |
| 处理发生点 | Remark 的 `weak_refs_work()` | Young / Mixed 的 `process_discovered_references()`；Full GC 的 `phase1_mark_live_objects()` |
| 结束时如何收尾 | `process_discovered_references()` 一进来先 `disable_discovery()`；Full GC 会禁用并丢弃其列表 | `process_discovered_references()` 同样先关闭发现；Full GC 后不再重新启用，直到下一次并发周期 |

这里有一个容易忽略的线程细节：CM 处理器的**处理线程数**只取 `ParallelGCThreads`，因为 Remark 是一个 STW 暂停，能参与处理的是 STW 的 GC worker；但它的**发现线程数**还要把 `ConcGCThreads` 算进去，因为并发标记阶段的发现主要由并发标记线程完成，而 Remark 中又会由 GC worker 再次扫描并发现引用，所以两个线程数都要覆盖。

### Discovery Domains: Two Disjoint Spans

G1 对 `ReferenceProcessor` 采用一种保守但局部的策略：**只有引用对象本身位于该处理器负责的“源范围（originating span）”里，才把这个引用当作特殊引用去发现；否则就把它当作普通强引用扫描。** 共享代码里的注释把这种策略称为 `ReferenceBasedDiscovery`：实现简单、局部、保守，代价是弱引用可能不会最早被入队。

G1 把这条策略落成了两个闭包：

```cpp
// src/hotspot/share/gc/g1/g1CollectedHeap.cpp（JDK 25 摘录，节选）
bool G1STWSubjectToDiscoveryClosure::do_object_b(oop obj) {
  // The areas the CM and STW ref processor manage must be disjoint. ...
  return _g1h->is_in_cset(obj) || _g1h->heap_region_containing(obj)->is_survivor();
}
```

```cpp
// src/hotspot/share/gc/g1/g1ConcurrentMark.inline.hpp（JDK 25 摘录，节选）
inline bool G1CMSubjectToDiscoveryClosure::do_object_b(oop obj) {
  return _g1h->heap_region_containing(obj)->is_old_or_humongous();
}
```

这两个范围在语义上必须互不重叠：

- **STW 处理器**：只发现“位于当前 CSet 或 Survivor Region 中”的引用对象。Eden 与 Survivor 是 Young GC 的常规 CSet；Mixed GC 时被选中的 Old Region 也会进入 CSet，但它们加入时并发周期已经结束，CM 处理器不再发现，因此不会冲突。
- **CM 处理器**：只发现 Old 与 Humongous Region 中的引用对象。并发标记期间发生 Young GC 时，CSet 里只会是年轻代 Region，STW 和 CM 仍然各管一段；而且此时所有并发标记线程都在 safepoint 暂停，CM 发现不需要像某些收集器那样临时关闭。
- **Full GC**：它会中止并发周期并调用 `abort_concurrent_cycle()`，对 CM 处理器执行 `disable_discovery()` 与 `abandon_partial_discovery()`，丢弃 CM 已经发现的列表；随后把 STW 处理器的 `is_alive_non_header` 暂时换成 `G1IsAliveClosure`、把 subject-to-discovery 暂时换成“恒为 true”的闭包，让 STW 处理器覆盖整个堆，Full GC 结束后再由 RAII mutator 恢复原闭包。

这种“按引用对象所在地划分势力范围”的做法带来一个直接后果：**如果引用对象位于 Old 而 referent 位于 Young，Young GC 不会发现这个引用，referent 在本轮暂停会被当作强引用保住**；反过来，Old 中的引用要等并发周期发现、在 Remark 才处理。好处是两个处理器永远不必争抢同一批引用对象，各自的 discovered list 不会互相污染，缺点是弱引用的清除可能比“随时扫描整个堆”的收集器更晚。

### The Fast Filter: is_alive_non_header and Soft Policy

即使引用对象落在发现域内，`ReferenceProcessor::discover_reference()` 也会做几层过滤，避免把“其实已经强可达”的引用塞进 discovered list：

1. **发现未启用或 `RegisterReferences` 关闭**：直接返回 false，把引用当普通对象扫描；
2. **非活跃 FinalReference**：`reference.next != null` 说明该 `FinalReference` 已经入队或正在被 Finalizer 处理，不重复发现；
3. **不在发现域**：返回 false，按普通强引用处理；
4. **`is_alive_non_header` 判定 referent 已存活**：返回 false，不做特殊处理，referent 继续按强引用扫描；
5. **SoftReference 策略判定当前不该清除**：返回 false，referent 现在就按强引用标记，从而直接免去后续引用处理的负担。

这三个 `is_alive` 闭包的口径不同，是阅读源码时最容易混淆的地方：

| 使用场景 | 闭包 | 判定“存活”的条件 |
| :--- | :--- | :--- |
| Young / Mixed 发现与处理 | `G1STWIsAliveClosure` | referent 不在 CSet 中，或已经在 CSet 中但被转发（forwarded） |
| 并发标记发现与 Remark | `G1CMIsAliveClosure` | 非空、并发标记开始后新分配，或已在 mark bitmap 中置位 |
| Full GC 标记与处理 | `G1IsAliveClosure` | 全堆 mark bitmap 中已置位 |

```cpp
// src/hotspot/share/gc/g1/g1CollectedHeap.inline.hpp（JDK 25 摘录，节选）
inline bool G1STWIsAliveClosure::do_object_b(oop p) {
  // An object is reachable if it is outside the collection set,
  // or is inside and copied.
  return !_g1h->is_in_cset(p) || p->is_forwarded();
}
```

在发现阶段使用这个闭包是**快过滤**：如果 referent 已经能确认存活，就没必要拆开引用关系。SoftReference 的过滤更激进——`discover_reference()` 会直接问当前 soft reference policy：如果“现在不该清除”，那这个 referent 在本次 GC 里就等价于强可达，于是当场按强引用扫描。这解释了为什么大堆里没被清除的软引用不会全部堆到 Remark 的引用处理阶段。

还有一个边界值得注意：G1 的并发标记可能因为全局标记栈溢出而在 Remark 后重启。重启时扫描会再次遇到已经进入 discovered list 的引用对象。`discover_reference()` 对 `discovered != nullptr` 的情况会直接返回 true，注释明确说这是 “Encountering an already-discovered non-strong ref because G1 can restart concurrent marking on marking-stack overflow”，从而避免把已经发现的引用误当成普通对象、把 referent 重新保活。

## The Shared Processing Contract

共享的 `ReferenceProcessor` 只负责“如何遍历 discovered list、如何判定、如何入队”，它把与收集器相关的部分抽象成四个闭包，交给 G1 的 `RefProcProxyTask` 提供：

| 闭包 | 作用 | `rp_work()` 中的语义 |
| :--- | :--- | :--- |
| `is_alive` | 查询 referent 是否已经确定存活 | 处理阶段判断“保留还是清除” |
| `keep_alive` | 把必须保活的 referent 交回给本路径的标记 / 复制机制 | Young 复制、Remark 标记、Full GC 标记 |
| `enqueue` | 写回引用对象的 `discovered` 字段，把它挂到待入队链上 | G1 的 STW 路径需要额外标脏卡 |
| `complete_gc` | 排空 `keep_alive` 产生的标记 / 复制副产品 | 每处理完一个阶段才能进入下一阶段，形成“阶段屏障” |

这四个闭包的组合决定了每条路径的“引用处理长什么样”。共享代码按固定顺序执行三个阶段：

1. **Soft / Weak / Final**：`process_soft_weak_final_refs()`——referent 为 null 或已存活的直接丢弃；已死亡的 Soft / Weak 引用清除并交给 `enqueue`；Final 引用推迟到下一阶段；
2. **Final keep-alive**：`process_final_keep_alive()`——对 FinalReference 的 referent 及其可达子图执行 `keep_alive`（因为 finalizer 还需要访问这个对象），然后把 FinalReference 入队；
3. **Phantom**：`process_phantom_refs()`——活的 Phantom 引用保留并保活其 referent；死的清除并入队。

```cpp
// src/hotspot/share/gc/shared/referenceProcessor.cpp（JDK 25 摘录，节选）
ReferenceProcessorStats ReferenceProcessor::process_discovered_references(...) {
  disable_discovery();
  ...
  update_soft_ref_master_clock();
  ...
  process_soft_weak_final_refs(proxy_task, phase_times);
  process_final_keep_alive(proxy_task, phase_times);
  process_phantom_refs(proxy_task, phase_times);
  ...
}
```

一进入 `process_discovered_references()` 就关闭 discovery，这是一个硬边界：从这一刻开始，discovered list 是封闭集合，处理期间不会再加入新引用；需要继续发现的只有下一次暂停或下一轮并发周期重新调用 `start_discovery()`。三个阶段的顺序也不能交换：Final 的 referent 必须先由第二阶段保活，Phantom 又必须在 Final 的保活完成后再判断死活。

### Enqueue: G1 Local Queue vs Raw Store

G1 在 Young / Mixed 暂停中对 `enqueue` 做了专门实现，这是它和 CM、Full GC 路径最不一样的地方：

```cpp
// src/hotspot/share/gc/g1/g1YoungCollector.cpp（JDK 25 摘录，节选）
class G1EnqueueDiscoveredFieldClosure : public EnqueueDiscoveredFieldClosure {
  G1CollectedHeap* _g1h;
  G1ParScanThreadState* _pss;
public:
  void enqueue(HeapWord* discovered_field_addr, oop value) override {
    RawAccess<>::oop_store(discovered_field_addr, value);
    if (value == nullptr) {
      return;
    }
    _pss->write_ref_field_post(discovered_field_addr, value);
  }
};
```

注释给出了原因：此时卡表未必处于能承受普通写屏障的状态——转移失败（Evacuation Failure）的 Region 中卡的状态可能不一致，卡表扫描也可能正在写临时值；而且常规写后屏障会把脏卡放入全局 DCQS，但 GC 期间需要把待精炼项先放进 **GC 本地队列**。等暂停后半段的清卡完成、进入 `Redirty Cards` 阶段，这些卡才会被重新标脏并交给 refinement。`write_ref_field_post()` 写入的正是 `G1ParScanThreadState` 自己的脏卡队列，而不是全局 DCQS。

CM 与 Full GC 则使用共享的 `BarrierEnqueueDiscoveredFieldClosure`，只做一次 `HeapAccess<AS_NO_KEEPALIVE>::oop_store()`。这两条路径不需要卡表记账：CM 处理发生在 Remark，之后会重建 RSet；Full GC 处理之后会整体压缩并重建堆结构。

### Parallelism and Queue Balancing

`ReferenceProcessor` 内部按队列维护 discovered list：`_discoveredSoftRefs` / `_discoveredWeakRefs` / `_discoveredFinalRefs` / `_discoveredPhantomRefs` 各自是一个数组，每个元素对应一个队列。`max_num_queues` 取处理线程度数与发现线程度数的较大值，发现线程可以比处理线程多，只要处理前 `balance_queues()` 把各队列拉平即可。

- **处理是否并行**：`processing_is_mt()` 就是 `ParallelRefProcEnabled && num_queues > 1`。G1 在 `g1Arguments.cpp` 中有一条推导：若用户没有显式设置 `ParallelRefProcEnabled` 且 `ParallelGCThreads > 1`，则把它默认设为 true；单 GC 线程时仍为 false。
- **按引用数量动态收缩 worker**：`RefProcMTDegreeAdjuster` 使用 `ReferencesPerThread`（默认 1000，EXPERIMENTAL）计算某阶段所需线程数 `1 + ref_count / ReferencesPerThread`，结果受 `max_threads` 与 CPU 数夹住；`KeepAliveFinalRefsPhase` 例外，始终使用最大线程数，因为少量 FinalReference 也可能拖出很大的可达子图。
- **线程数还会被各路径的上限钳制**：例如 CM 的 `weak_refs_work()` 在并行模式下取 `active_workers` 并 clamp 到 `[1, _max_num_tasks]`，保证每个参与引用处理的线程都能拿到一个 `G1CMTask`。

并行化只分摊“遍历 discovered list、调用闭包”的工作，不会自动生成更多标记 / 复制线程：`keep_alive` 触发的对象图仍需靠 `complete_gc` 在本线程或共享的终止协议里处理，这也是每个代理任务都要专门实现 `complete_gc` 的原因。

<div style="text-align: center;">

![G1 引用处理三阶段协议与状态流](./img/g1-refproc-three-phase-protocol-sketch.svg)

</div>

<p style="text-align: center;">图 2. G1 引用处理三阶段协议与状态流：左侧是一个 Reference 对象从被扫描、进入 discovered list 到“移除 / clear + enqueue”的状态流；右侧是 Soft/Weak/Final、Final keep-alive、Phantom 三个阶段的判定差异；底部是 G1 三条路径插入的阶段屏障——Young/Mixed 靠复制队列排空，Remark 靠分段标记栈排空，Full GC 靠 per-worker 标记栈排空。</p>

## Path 1: Young and Mixed Evacuation Pauses

### Discovery During Evacuation

Young / Mixed 暂停的 STW 引用处理是一条“**先发现，再复制，最后处理**”的流水线：

1. `pre_evacuate_collection_set()` 在确定 CSet 后调用 `ref_processor_stw()->start_discovery(false /* always_clear */)`；
2. `G1EvacuateRegionsBaseTask::work()` 为每个 worker 的 `G1ParScanThreadState` 设置 `set_ref_discoverer(ref_processor_stw())`；
3. 根扫描和 RSet 扫描沿着对象图复制存活对象；扫描某个 `Reference` 子类对象时，`InstanceRefKlass::oop_oop_iterate_discovery()` 会尝试 `try_discover()`：如果 referent 尚未标记且发现器非空，就调用 `ReferenceProcessor::discover_reference()`；
4. 发现成功时，引用对象被挂入 discovered list，本轮**不**沿着 referent 继续复制；发现失败时，referent 与 `discovered` 字段仍按普通字段扫描；
5. `post_evacuate_collection_set()` 在回收 GC 分配区之前调用 `process_discovered_references()`，对 discovered list 做真正的清除 / 入队，并把仍需存活的 referent 复制到 to-space；
6. 随后处理非 `Reference` 子类的弱根（`WeakProcessor::weak_oops_do`），再释放 GC 分配区、进入两次 cleanup。

`start_discovery(false)` 中的 `false` 表示本次暂停不强制清除软引用（`always_clear = false`）：是否清除 SoftReference 仍由当前 soft reference policy 根据时间戳和内存压力决定。

### The STW Proxy Task

```cpp
// src/hotspot/share/gc/g1/g1YoungCollector.cpp（JDK 25 摘录，节选）
void G1YoungCollector::process_discovered_references(G1ParScanThreadStateSet* per_thread_states) {
  ReferenceProcessor* rp = ref_processor_stw();
  assert(rp->discovery_enabled(), "should have been enabled");

  uint no_of_gc_workers = workers()->active_workers();
  rp->set_active_mt_degree(no_of_gc_workers);

  G1STWRefProcProxyTask task(rp->max_num_queues(), *_g1h, *per_thread_states, *task_queues());
  ReferenceProcessorPhaseTimes& pt = *phase_times()->ref_phase_times();
  ReferenceProcessorStats stats = rp->process_discovered_references(task, pt);
  ...
  _g1h->make_pending_list_reachable();
}
```

`G1STWRefProcProxyTask::work()` 的装配非常直白：

- 单线程模型（`RefProcThreadModel::Single`）下把 `index` 折成 0，保证串行处理使用 worker 0 的 `G1ParScanThreadState`；
- 进入 `rp_work()` 前把该 `pss` 的 `ref_discoverer` 设为 `nullptr`，避免处理引用时又把它们重新发现一遍；
- `is_alive` = `G1STWIsAliveClosure`；
- `keep_alive` = `G1CopyingKeepAliveClosure`；
- `enqueue` = `G1EnqueueDiscoveredFieldClosure`；
- `complete_gc` = `G1ParEvacuateFollowersClosure`，复用暂停的扫描任务队列与 `TaskTerminator`；
- `rp_work()` 返回后断言 `pss->queue_is_empty()`，确保本 worker 的本地队列和溢出栈都已排空。

### G1CopyingKeepAliveClosure and Queue Drain

Young / Mixed 的 `keep_alive` 不是直接“标记”，而是“把需要保活的引用槽交给复制扫描队列”：

```cpp
// src/hotspot/share/gc/g1/g1YoungCollector.cpp（JDK 25 摘录，节选）
template <class T> void do_oop_work(T* p) {
  oop obj = RawAccess<>::oop_load(p);

  if (_g1h->is_in_cset_or_humongous_candidate(obj)) {
    // If the referent object has been forwarded ... update the reference
    // field and, if both reference and referent are in the G1 heap, update the RSet.
    // If the referent has not been forwarded then we have to keep it alive by policy.
    _par_scan_state->push_on_queue(ScannerTask(p));
  }
}
```

这段代码把“引用处理”和“对象复制”接起来的方式是**压入字段地址，而不是压入对象**：

- 如果 referent 已被转发：队列排空时会沿着引用槽把字段更新到新地址，并按需要更新 RSet；
- 如果 referent 还没被转发：`ScannerTask(p)` 会触发 `G1ParCopyClosure` 把 referent 复制到 to-space，再把槽改成新地址，然后继续复制它的可达子图；
- `is_in_cset_or_humongous_candidate()` 同时覆盖两类对象：CSet 中需要复制的普通对象，以及可能是 Humongous、需要置 live 标记的对象。Humongous 对象不参与复制，但若它所在的 Region 正被 Eager Reclaim 判定为候选，就必须通过保活把它留下。

`complete_gc`（`G1ParEvacuateFollowersClosure`）在每个阶段结束后把这些 `ScannerTask` 从本地队列和共享队列中消费掉；并行模式下它使用 `TaskTerminator` 等待所有 worker 排空，串行模式下传 `nullptr` 直接自己处理。这样，第二阶段 Final keep-alive 刚刚复制出来的 finalizer 可达子图，在进入 Phantom 阶段之前就已经完全稳定。

### WeakProcessor and Pending List

引用处理之后、释放 GC 分配区之前，暂停还要做两件与“弱根”有关的事：

- **`WeakProcessor::weak_oops_do()`**：处理不是 `java.lang.ref.Reference` 子类、但同样按弱语义处理的 oop 位置（例如 VM 内部数据结构里的弱引用）。G1 传给它的 `G1KeepAliveClosure` 是非复制版本：CSet 中已转发的对象直接改写成 `forwardee()`，Humongous 候选对象调用 `set_humongous_is_live()`，其余情况保持不动。因为真正的 Referent 保活已经由 `G1CopyingKeepAliveClosure` 完成，这里只需要“修正指针 / 打 live 标记”。
- **`make_pending_list_reachable()`**：只在本次暂停是 Concurrent Start 时执行。`Universe::reference_pending_list()` 是 Reference Handler 线程待处理队列的链头，不属于普通 GC Roots，但其中可能挂着尚未入队的引用。并发标记一开始就要从快照标记，若链头对象没被标到，可能被误判为垃圾。因此 G1 在 `process_discovered_references()` 收尾时把链头交给 `_cm->mark_in_bitmap(0, pll_head)`，提前钉住整条 pending list；`worker_id = 0` 只是单线程 VMThread 下的一个合法占位。

还有一个顺序约束值得单独强调：`process_discovered_references()` 必须发生在 `allocator()->release_gc_alloc_regions()` **之前**。因为 Final / Phantom 的保活可能复制一批之前没复制过的对象，它们需要仍然有效的 GC 分配区（PLAB / Old GC 分配区）来落位；如果先释放分配区，后续复制就会落到错误的地方。

## Path 2: Concurrent Marking Preclean and Remark

### CM Discovery and Preclean

并发标记开始后，`G1ConcurrentMark::post_concurrent_mark_start()` 对 CM 处理器调用 `start_discovery(false)`，并开启 SATB 入队。并发标记线程沿对象图扫描时，只会对 **Old / Humongous** Region 里的引用对象执行发现；年轻代里的引用对象继续由每次 Young GC 的 STW 处理器负责。这是两个处理器发现域不重叠的直接体现。

标记主干（`mark_from_roots()`）完成后、Remark 之前，G1 可选地执行 **并发 Preclean**（`G1UseReferencePrecleaning` 默认 true）。它的执行位置在 `G1ConcurrentMarkThread::phase_mark_loop()`：

1. `subphase_mark_from_roots()`；
2. `subphase_preclean()`；
3. `subphase_delay_to_keep_mmu_before_remark()`；
4. `subphase_remark()`。

`G1ConcurrentMark::preclean()` 是单线程的，并加入 `SuspendibleThreadSetJoiner` 保持可被并发周期的中止操作打断；它临时用 `ReferenceProcessorMTDiscoveryMutator` 关闭多线程发现，然后调用 `rp->preclean_discovered_references()`。Preclean 并不清除“看起来已死”的引用——并发标记尚未结束，referent 可能随后才被标活——它只做两件安全的事：

- **referent 已经被清除（null）**：把引用对象从 discovered list 中移除；
- **referent 已经被标记为存活**：说明这个引用不再需要特殊处理，同样从 discovered list 中移除，referent 已经由标记阶段保活。

剩余“referent 仍未标记”的引用留给 Remark 做最终判定。Preclean 的价值是把大量已经可见结果的条目提前清掉，缩小 Remark 中 `Ref Proc` 的暂停时间；它通过 `G1PrecleanYieldClosure` 检查 `_cm->has_aborted()`，一旦并发周期被中止就让出，不会拖住 safepoint。

### Remark: weak_refs_work()

`G1ConcurrentMark::remark()` 在 `finalize_marking()` 排空剩余标记工作之后，如果 `!has_overflown()`，就调用 `weak_refs_work()`。它的执行顺序是：

1. 断言全局标记栈为空，调用 `set_should_grow()` 允许处理阶段扩容；
2. 计算实际处理线程数并 `rp->set_active_mt_degree(active_workers)`；
3. 构造 `G1CMRefProcProxyTask` 与 `ReferenceProcessorPhaseTimes`，调用 `rp->process_discovered_references(task, pt)`；
4. 统计并打印引用数量；
5. 如果在处理期间标记栈溢出，直接 `fatal`；否则检查全局栈为空；
6. 用 `WeakProcessor::weak_oops_do()` 处理非 `Reference` 的弱引用，然后才继续类卸载、关闭 SATB 队列、flush task cache、重建 RSet 与回收空 Region 等后续步骤。

这里引用处理排在类卸载之前并非偶然：类卸载要判断 ClassLoader、nmethod 等对象是否存活，而引用处理刚刚通过 `keep_alive` 决定了一批“被 Final / Phantom 保活”的对象，必须在类卸载之前把它们的可达图完整标出来。

### G1CMKeepAliveAndDrainClosure

并发标记路径的 `keep_alive` 面对的是一张已经建好的 mark bitmap 和一组 per-worker 的 `G1CMTask`。它没有直接调用 `mark_and_push`，而是使用带“排空节流”的实现：

```cpp
// src/hotspot/share/gc/g1/g1ConcurrentMark.cpp（JDK 25 摘录，节选）
template <class T> void do_oop_work(T* p) {
  if (_cm->has_overflown()) {
    return;
  }
  if (!_task->deal_with_reference(p)) {
    // We did not add anything to the mark bitmap (or mark stack), so there is
    // no point trying to drain it.
    return;
  }
  _ref_counter--;

  if (_ref_counter == 0) {
    do {
      _task->do_marking_step(G1ConcMarkStepDurationMillis,
                             false      /* do_termination */,
                             _is_serial);
    } while (_task->has_aborted() && !_cm->has_overflown());
    _ref_counter = _ref_counter_limit;
  }
}
```

这段实现回答了三个问题：

- **能不能全塞到全局栈？** 不能。`deal_with_reference()` 把 referent 标活并压入当前 worker 的本地标记栈（必要时才进全局栈）。如果每个引用都立刻排空，标记开销会被打散进 `Ref Proc` 的微小步骤里；如果一直不排空，所有 worker 都往全局栈里压，可能把并发阶段后期本就紧张的全局栈压爆，还会让 worker 之间互相抢栈内的对象。所以这里用 **per-worker 的本地 `G1CMTask` 队列 + 每 `G1RefProcDrainInterval` 个引用排空一次** 的折中。
- **为什么 `do_marking_step` 要用循环？** `G1CMTask::do_marking_step()` 可能在达到时间片目标或遇到终止协议时设置 `has_aborted()`，此时标记工作没有完成；循环会一直推进，直到不再 abort 或发生溢出。默认 `G1ConcMarkStepDurationMillis` 是 10.0 ms，所以一次“排空”实际由多个 10 ms 左右的步进组成，期间仍然允许 safepoint。
- **为什么 `G1RefProcDrainInterval` 默认是 1000？** 它描述的是“处理多少个已发现引用后排空一次并发标记工作队列”。值大，引用处理更快但标记栈 / 延迟更差；值小，栈更平稳但 `do_marking_step` 调用更频繁。它是 product 参数，范围 `1..INT_MAX`。

第三阶段结束时，`complete_gc`（`G1CMDrainMarkingStackClosure`）用“极大超时 + `do_termination = true`”循环调用 `do_marking_step()`，把每个 worker 本地栈和全局栈彻底排空；这也是进入类卸载之前的最后一个标记屏障。`G1CMRefProcProxyTask::prepare_run_task_hook()` 会在每个阶段开始前调用 `_cm.set_concurrency(_queue_count)`，让 `G1CMTask::do_marking_step()` 内部的终止协议和溢出判断知道本轮到底有多少个参与者。

### Overflow Is Fatal at This Point

Young / Mixed 和 Full GC 路径在 `keep_alive` 时如果碰到标记 / 复制队列溢出，通常会走 evacuation failure 或 Full GC 的降级；Remark 的引用处理则不同：**一旦并发标记栈在引用处理阶段溢出，G1 直接 fatal**。源码在 `weak_refs_work()` 中写道：

```cpp
// src/hotspot/share/gc/g1/g1ConcurrentMark.cpp（JDK 25 摘录，节选）
if (has_overflown()) {
  // We can not trust g1_is_alive and the contents of the heap if the marking stack
  // overflowed while processing references. Exit the VM.
  fatal("Overflow during reference processing, can not continue. Current mark stack depth: "
        "%zu, MarkStackSize: %zu, MarkStackSizeMax: %zu. "
        "Please increase MarkStackSize and/or MarkStackSizeMax and restart.",
        _global_mark_stack.size(), MarkStackSize, MarkStackSizeMax);
}
```

原因是此时已经处于 Remark 的 safepoint 中，SATB 队列已无法再按正常并发标记的方式回退重来；如果标记栈溢出，`is_alive` 看到的存活集合不再可信，继续类卸载或重建 RSet 会错删对象。因此 G1 选择 fail-fast，并提示增大 `MarkStackSize` / `MarkStackSizeMax`。Preclean 阶段发生的溢出则只是让 `preclean()` 中止，真正的溢出处理仍要等到 Remark 或后续重启。

## Path 3: Full GC

### Abort the CM Cycle and Swap STW Closures

Full GC 是“整堆收集”，但它并没有再新建第三个 `ReferenceProcessor`，而是**重新配置 STW 处理器并“征用”整个堆作为发现域**。`G1FullCollector` 的构造链里有两个 RAII mutator：

```cpp
// src/hotspot/share/gc/g1/g1FullCollector.cpp（JDK 25 摘录，节选）
G1FullCollector::G1FullCollector(G1CollectedHeap* heap,
                                 bool clear_soft_refs,
                                 bool do_maximal_compaction,
                                 G1FullGCTracer* tracer) :
    ...
    _is_alive(heap->concurrent_mark()->mark_bitmap()),
    _is_alive_mutator(heap->ref_processor_stw(), &_is_alive),
    _always_subject_to_discovery(),
    _is_subject_mutator(heap->ref_processor_stw(), &_always_subject_to_discovery),
    ...
```

- `_is_alive_mutator` 把 STW 处理器的 `is_alive_non_header` 临时换成 `G1IsAliveClosure`——只看刚标记完的 mark bitmap；
- `_is_subject_mutator` 把 subject-to-discovery 临时换成恒为 true 的闭包——不再区分 CSet / Survivor / Old，整个堆都是发现域；
- 构造函数结束后，`prepare_collection()` 先调用 `abort_concurrent_cycle()`：禁用并清空 CM 处理器的 discovered list，然后启动 STW 处理器：`reference_processor()->start_discovery(scope()->should_clear_soft_refs())`。

`should_clear_soft_refs()` 由 Full GC 的 scope 决定：普通 Full GC 可以带 `clear_all_soft_refs`（例如分配失败的 maximal 路径）来强制清除软引用；两个 mutator 在 `G1FullCollector` 析构时把闭包恢复，因此 Full GC 结束后 STW 处理器又回到只发现 CSet / Survivor 的日常口径，而 CM 处理器要等到下一次并发周期才会重新启用。

### G1FullGCRefProcProxyTask

Full GC 的标记是并行标记，每个 worker 有自己的 `G1FullGCMarker`；引用处理复用这批 marker：

```cpp
// src/hotspot/share/gc/g1/g1FullCollector.cpp（JDK 25 摘录，节选）
class G1FullGCRefProcProxyTask : public RefProcProxyTask {
  G1FullCollector& _collector;
public:
  void work(uint worker_id) override {
    uint index = (_tm == RefProcThreadModel::Single) ? 0 : worker_id;
    G1IsAliveClosure is_alive(&_collector);
    G1FullKeepAliveClosure keep_alive(_collector.marker(index));
    BarrierEnqueueDiscoveredFieldClosure enqueue;
    G1FollowStackClosure* complete_gc = _collector.marker(index)->stack_closure();
    _rp_task->rp_work(worker_id, &is_alive, &keep_alive, &enqueue, complete_gc);
  }
};
```

`G1FullKeepAliveClosure` 的 `do_oop_work()` 只做一件事：`_marker->mark_and_push(p)`。`G1FollowStackClosure` 则是该 marker 的 `stack_closure()`，负责把 `mark_and_push()` 压入的 oop 与对象数组分片从本地标记栈里弹出、继续扫描。也就是说，Full GC 路径的“保活”和“排空”都落在**同一批 per-worker marker 的标记栈**上，没有额外的复制队列。

### Phase Ordering Around References

`G1FullCollector::phase1_mark_live_objects()` 把引用处理嵌在标记和弱处理、类卸载之间：

1. **并行强标记**：`G1FullGCMarkTask` 从根开始标记；遇到引用对象时，只把引用对象本身标到，不沿 referent 强走；发现的引用进入 STW 处理器的 discovered list；
2. **引用处理**：临时把 STW 处理器的 `active_mt_degree` 设为 `workers()`，用 `G1FullGCRefProcProxyTask` 执行三阶段；`G1IsAliveClosure` 用当前 mark bitmap 判断 referent 是否已被强标记；
3. **断言 oop 栈为空**：`marker(0)->oop_stack()->is_empty()`，确保引用处理产生的保活对象全部标记完毕；然后恢复旧的 active degree；
4. **flush mark stats cache**：每个 marker 把本地 `G1RegionMarkStats` 缓存刷到全局统计，供后续压缩 / Region 存活率使用；
5. **WeakProcessor**：对非 `Reference` 的弱根执行 `weak_oops_do`，keep-alive 闭包为 `do_nothing`，因为 Full GC 已经按整堆标记重新计算存活；
6. **类卸载**：仅在 `ClassUnloading` 开启时调用 `unload_classes_and_code()`；
7. **压缩阶段**：`phase2_prepare_compaction()` 根据各 Region 的存活统计建立 compaction point，后续 `adjust_pointers` 与 `do_compaction` 才真正移动对象。

这样安排的关键是：引用处理必须发生在“强标记完成、压缩开始之前”。如果放在强标记之前，`is_alive` 看不到完整的强引用图；如果放在压缩之后，引用对象的 `discovered` 链表字段和 `ReferenceQueue` 入队指针都可能已被移动，处理成本更高。

## Cross-Path Comparison

| 维度 | Young / Mixed 暂停 | Concurrent Marking Remark | Full GC |
| :--- | :--- | :--- | :--- |
| 使用处理器 | `_ref_processor_stw` | `_ref_processor_cm` | `_ref_processor_stw`（临时托管整堆） |
| 发现方式 | STW 扫描中 `set_ref_discoverer()`，由扫描线程发现 | 并发标记线程发现；Preclean 预先缩小列表 | Full 标记中 `G1MarkAndPushClosure` 携带 discoverer 发现 |
| 发现域 | CSet ∪ Survivor | Old ∪ Humongous | 整个堆（`always_subject_to_discovery`） |
| 代理任务 | `G1STWRefProcProxyTask` | `G1CMRefProcProxyTask` | `G1FullGCRefProcProxyTask` |
| `is_alive` | `G1STWIsAliveClosure` | `G1CMIsAliveClosure` | `G1IsAliveClosure`（mark bitmap） |
| `keep_alive` | `G1CopyingKeepAliveClosure`（压入字段地址，复制对象） | `G1CMKeepAliveAndDrainClosure`（`deal_with_reference()` 标记） | `G1FullKeepAliveClosure`（`mark_and_push()`） |
| `complete_gc` | `G1ParEvacuateFollowersClosure`（复制队列 + 终止协议） | `G1CMDrainMarkingStackClosure`（标记栈 + `do_termination`） | `G1FollowStackClosure`（per-worker 标记栈） |
| `enqueue` | `G1EnqueueDiscoveredFieldClosure`（raw store + 本地脏卡队列） | `BarrierEnqueueDiscoveredFieldClosure`（raw store） | 同左 |
| 排空节流 | 每阶段末尾排空复制队列 | 每 `G1RefProcDrainInterval`（默认 1000）个引用排空；步进目标 10 ms | 每阶段末尾由 `stack_closure` 排空 |
| 溢出行为 | 对象复制失败进入 evacuation failure；引用处理仍完成 | 引用处理阶段标记栈溢出直接 fatal | 并行标记栈可增长，处理完成后才能进入压缩 |
| 顺序约束 | 必须在释放 GC 分配区之前 | 必须在类卸载、关闭 SATB 与重建 RSet 之前 | 必须在强标记之后、压缩之前 |

## Defaults and Knobs

下面这些参数按 JDK 25 的 `g1Arguments.cpp`、`g1_globals.hpp` 与 `gc_globals.hpp` 核对：

| 参数 | 默认值 | 作用与边界 |
| :--- | :--- | :--- |
| `-XX:+ParallelRefProcEnabled` | 未显式设置时，`ParallelGCThreads > 1` 则 G1 置为 true；单线程为 false | 控制 `processing_is_mt()`；关闭后 Remark 的引用处理退化为单 worker，但允许并发发现仍可多线程 |
| `-XX:G1RefProcDrainInterval` | 1000 | CM 路径每处理多少个已发现引用就调用一次 `do_marking_step()` 排空本地 / 全局标记栈；增大可减少排空次数，但会增加栈压力 |
| `-XX:+G1UseReferencePrecleaning` | true（EXPERIMENTAL） | 在 `mark_from_roots()` 之后、Remark 之前单线程预清洁 discovered list；关闭可减少并发阶段的额外工作，但 Remark 的 `Ref Proc` 可能变长 |
| `-XX:G1ConcMarkStepDurationMillis` | 10.0 | `G1CMTask::do_marking_step()` 的单次目标时长，也决定引用处理排空时一次步进的时间片 |
| `-XX:ReferencesPerThread` | 1000（EXPERIMENTAL） | `RefProcMTDegreeAdjuster` 与 `WeakProcessor` 按引用数量估算 worker 数的粒度；设为 0 表示总是使用最大线程数 |
| `-XX:ParallelGCThreads` | 按 CPU / 容器配额推导 | 同时决定 STW 处理器的发现 / 处理度数，以及 CM 处理器的处理线程度数 |
| `-XX:ConcGCThreads` | 按 `ParallelGCThreads` 推导 | 与 `ParallelGCThreads` 一起决定 CM 处理器的并发发现线程度数 |

调参时要注意这些参数不是独立的：降低 `G1RefProcDrainInterval` 会让每次排空更频繁，若同时把 `ParallelGCThreads` 调小，`ParallelRefProcEnabled` 可能被推导为 false，此时引用处理退化为单线程，排空也更集中，需要结合 `gc+phases` 的 `Ref Proc` 与 `Ref Enq` 分项观察。

## Diagnostics and Reading Logs

- **`gc+phases=debug`**：Young / Mixed 暂停的阶段树中，`Ref Proc` 对应 `G1YoungCollector::process_discovered_references()` 的墙钟时间，`Ref Enq` 是引用入队相关的分项；CM 的 `weak_refs_work()` 对应并发周期的 `Reference Processing` 调试日志；Full GC 的 `Phase 1: Reference Processing` 也是独立的 debug 阶段。
- **`ReferenceProcessorPhaseTimes`**：挂在 `G1GCPhaseTimes::_ref_phase_times` 上，记录 `SoftWeakFinalRefsPhase`、`KeepAliveFinalRefsPhase`、`PhantomRefsPhase` 三个阶段的耗时、各类型 discovered 数量、每个 worker 的队列条目数与线程数；`print_all_references()` 会在 debug 日志里逐阶段输出引用数量。
- **`gc+ref=debug`**：Preclean 会为每条被移除的引用打印 “cleared” 或 “reachable”，并给出每个 discovered list 的移除统计；CM 发现阶段还有 develop 级别的 “Already discovered reference” 追踪。
- **`gc+tracer=debug` 与 JFR**：`report_gc_reference_stats()` 把 Soft / Weak / Final / Phantom 四类处理数量上报给 GC tracer；分析长时间 `Ref Proc` 时应先看是哪一个阶段占主导，再判断是引用数量多、Final keep-alive 子图太大，还是 `ParallelRefProcEnabled` 没有生效。
- **与 `Metaspace` / 类卸载的联动**：如果 Remark 中 `Ref Proc` 不长但类卸载时间很长，通常不是引用处理本身的问题；但若大量对象仅由 `FinalReference` / `PhantomReference` 保活，第二阶段 `KeepAliveFinalRefsPhase` 会把它们的可达子图全部标出来，这会同时抬高 `Ref Proc` 和后续类卸载的代价。

## Links

- [G1 总览](/docs/CS/Java/JDK/JVM/GC/G1.md)
- [GC 总览：Reference Processing](/docs/CS/Java/JDK/JVM/GC/GC.md?id=reference-processing)
- [Concurrent Marking](/docs/CS/Java/JDK/JVM/GC/G1/ConcurrentMarking.md)
- [Evacuation](/docs/CS/Java/JDK/JVM/GC/G1/Evacuation.md)
- [Full GC](/docs/CS/Java/JDK/JVM/GC/G1/FullGC.md)
- [Reference Types](/docs/CS/Java/JDK/Basic/Ref.md)

## References

1. [OpenJDK G1 源码（JDK 25）](https://github.com/openjdk/jdk/tree/jdk-25-ga/src/hotspot/share/gc/g1)
2. [OpenJDK ReferenceProcessor（JDK 25）](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/hotspot/share/gc/shared/referenceProcessor.cpp)
3. [OpenJDK `java.lang.ref.Reference`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/ref/Reference.html)
4. [JEP 421: Deprecate Finalization for Removal](https://openjdk.org/jeps/421)
5. [JEP 423: Region Pinning for G1](https://openjdk.org/jeps/423)