## Introduction

> [!NOTE]
> 版本基线：**JDK 25 LTS**（`jdk-25.0.5-ga`）。Parallel GC 在 **JDK 8 及更早版本是默认收集器**；自 JDK 9（[JEP 248](https://openjdk.org/jeps/248)）起默认收集器改为 G1。JDK 25 源码里 `UseParallelGC` 默认仍是 `false`，需要显式 `-XX:+UseParallelGC` 启用。

Parallel GC（吞吐量收集器，throughput collector）是**分代 + 全程 Stop-The-World + 多线程并行**的收集器：年轻代用 **Parallel Scavenge**（复制算法），老年代用 **Parallel Old**（标记-汇总-压缩）。它的设计目标只有一个——把 GC 总耗时压到最低、把应用吞吐推到最高；代价是每次收集都要停住所有应用线程，暂停时间随堆增大而增长。

在 JDK 25 中，Parallel GC 由 `ParallelScavengeHeap`（`CollectedHeap` 的实现）统一持有：

- 年轻代 `PSYoungGen`：Eden + 两个 `MutableSpace` 类型的 Survivor（from / to）；
- 老年代 `PSOldGen`：一个 `MutableSpace` + `ObjectStartArray` 起始数组；
- 工作线程池 `_workers("GC Thread", ParallelGCThreads)`；
- 两个 `GCMemoryManager`（young / old）与三个 `MemoryPool`（eden / survivor / old）。

## Mental Model

可以把 Parallel GC 理解成一条“**在安全点里把活对象搬走，然后让所有线程一起继续跑**”的流水线，它回答五个连续的问题：

| 层次 | 要回答的问题 | 关键机制 | 对应图 |
| :-- | :-- | :-- | :-- |
| 堆布局 | 老年代与年轻代怎么切一块连续地址，内存往哪长 | `Universe::reserve_heap` + `first_part/last_part` + `PSVirtualSpace` | 图 1 |
| Young GC | 一次 Minor GC 按什么顺序跑、根从哪里来 | `PSScavenge::invoke` + `ScavengeRootsTask` + 卡片表扫描 | 图 2 |
| 复制与晋升 | 对象怎么决定留在 Survivor 还是晋升、并发复制如何不重复 | `age < tenuring_threshold` + Young/Old PLAB + CAS forward | 图 3 |
| Full GC | 老年代放不下时怎么标记、算目标、搬移并改引用 | `PSParallelCompact` 五相位 + Region 汇总 + dense prefix | 图 4 |
| 线程与自适应 | GC 线程怎么定额、活跃 worker 怎么变、代大小怎么调 | `WorkerPolicy` + `PSAdaptiveSizePolicy` | 图 5 |

贯穿这五问的主线是：**Parallel GC 用“暂停”换“并行吞吐”**。所有优化都围绕“缩短 STW 内的总工作量”和“减少不必要的搬运”，而不是让应用线程和 GC 并发。

## Version Baseline

本页全部结论以 **JDK 25 LTS（`jdk-25.0.5-ga`）** 源码为准。读旧资料时最容易踩的坑：

- **`HeapFirstMaximumCompactionCount`、`ParallelOldDeadWoodLimiterMean`、`ParallelOldDeadWoodLimiterStdDev` 在 JDK 25 全树已不存在**，不要再从旧参数表抄。JDK 25 实际保留的是 `HeapMaximumCompactionInterval`、`UseMaximumCompactionOnSystemGC`、`PSChunkLargeArrays`（`gc/parallel/parallel_globals.hpp`），以及共用的 `MarkSweepDeadRatio`（`gc/shared/gc_globals.hpp`）。
- `ScavengeBeforeFullGC` 在 JDK 25 也已不存在；`ParallelScavengeHeap::do_full_collection` 直接调用 `PSParallelCompact::invoke`。
- `PSScavenge::invoke` 现在返回 `bool`（成功/失败），不再是 `invoke_no_policy` 那条老签名；`collect_at_safepoint(false)` 会根据返回值决定是否自动升级 Full GC。
- 年轻代三块空间不再是独立的 `PSVirtualSpace` 子类，而是 `PSYoungGen` 内部的三个 `MutableSpace*`。

详见 [JVM 版本基线](/docs/CS/Java/JDK/JVM/JVM.md?id=version-baseline)。

## Heap Layout

`ParallelScavengeHeap` 在初始化时**一次性预留一整块连续地址**，再切成低地址的老年代和高地址的年轻代；两代之间的边界在启动后固定不变，代内各自向上提交内存：

```cpp
jint ParallelScavengeHeap::initialize() {
  const size_t reserved_heap_size = ParallelArguments::heap_reserved_size_bytes();
  ReservedHeapSpace heap_rs = Universe::reserve_heap(reserved_heap_size, HeapAlignment);

  initialize_reserved_region(heap_rs);
  ReservedSpace old_rs   = heap_rs.first_part(MaxOldSize, GenAlignment);
  ReservedSpace young_rs = heap_rs.last_part(MaxOldSize, GenAlignment);
  assert(young_rs.size() == MaxNewSize, "Didn't reserve all of the heap");

  PSCardTable* card_table = new PSCardTable(_reserved);
  card_table->initialize(old_rs.base(), young_rs.base());

  CardTableBarrierSet* const barrier_set = new CardTableBarrierSet(card_table);
  barrier_set->initialize();
  BarrierSet::set_barrier_set(barrier_set);

  _young_gen = new PSYoungGen(young_rs, NewSize, MinNewSize, MaxNewSize);
  _old_gen   = new PSOldGen(old_rs, OldSize, MinOldSize, MaxOldSize);
  ...
}
```

![Parallel 堆布局](./img/ps-heap-layout-sketch.svg)

<p style="text-align: center;">图 1. Parallel GC 的堆布局：读上半部分看一块连续预留地址如何切成老年代（低地址）与年轻代（高地址）以及年轻代 Eden | to | from 的初始排布，读下半部分看固定分界、对象起始数组与 PSCardTable 带来的三条直接后果。</p>

几个直接影响后续理解的细节：

- **年轻代初始顺序是 Eden | to | from**：`set_space_boundaries` 先按 `Eden → to → from` 排布；一次成功的 scavenge 后 `swap_spaces()` 只交换 `_from_space` / `_to_space` 两个指针，空出来的旧 from 成为下一次的 to。
- **老年代需要 `ObjectStartArray`**：它以 512 字节块记录对象起点，供并行遍历、引用调整与卡片扫描定位对象边界；年轻代没有这个数组，因为存活对象永远从 `to-space` 头部连续排布。
- **卡片表跨越两代**：`PSCardTable` 记录 `old_rs.base()` 与 `young_rs.base()`，写屏障只标记 old → young 的引用字段；年轻代内部的引用不需要卡片表，复制遍历时会顺带处理。
- **容量口径**：`-Xms` / `-Xmx` 决定总堆；`-Xmn`、`NewRatio`、`SurvivorRatio` 等决定两代与 Eden/Survivor 的划分；启动后两代边界固定，年轻代 resize 只在 `young_rs` 内挪，老年代 resize 只在 `old_rs` 内扩缩。

## Young Collection

### Trigger and Entry

年轻代分配失败（Eden 放不下，或 TLAB refill 失败）时进入 `ParallelScavengeHeap::mem_allocate_work` 的慢路径：先在 `Heap_lock` 下重试 `young_gen()->allocate(size)`；仍失败且不是 TLAB 分配时尝试直接进老年代；再失败就提交 `VM_ParallelCollectForAllocation`，由 VM 线程在安全点决定跑哪一类收集：

```cpp
void ParallelScavengeHeap::collect_at_safepoint(bool full) {
  bool clear_soft_refs = must_clear_all_soft_refs();

  if (!full) {
    bool success = PSScavenge::invoke(clear_soft_refs);
    if (success) {
      return;
    }
    // 年轻代收集失败（或 promotion failure）→ 升级为 Full GC
  }
  PSParallelCompact::invoke(clear_soft_refs);
}
```

`satisfy_failed_allocation` 用 `bool should_run_young_gc = is_tlab || should_alloc_in_eden(size)` 判断：**普通小对象或 TLAB refill 先试 Young GC**；大对象若直接请求老年代，则可能直接走 Full GC。若 Young GC 期间发生 promotion failure、或 `should_attempt_scavenge` 拒绝执行（例如 to-space 不空、GCLocker 活跃），`PSScavenge::invoke` 返回 `false`，同一安全点内立刻升级 `PSParallelCompact::invoke`。

### Phase Walkthrough

`PSScavenge::invoke` 的全部相位都在一次 STW 内完成，VM 线程负责调度，多个 `GC Thread` 并行执行任务：

![Young GC 相位与根](./img/ps-young-scavenge-sketch.svg)

<p style="text-align: center;">图 2. Parallel Young GC 的相位与根来源：读上半部分看从安全点准入、退役 TLAB、并行 Scavenge、引用处理到 post_scavenge 的成功/失败分流，读下半部分看 old→young 卡片扫描、VM/线程根、OopStorage 与 work stealing 如何把根喂给各个 worker。</p>

按源码顺序拆开看：

1. **准入与准备**：`should_attempt_scavenge()` 检查 `to-space` 必须为空；`ensure_parsability(true)` 让所有线程退役 TLAB、把未用尾部补成 filler；`reference_processor()->start_discovery(clear_soft_refs)` 开启引用发现；`PSPromotionManager::pre_scavenge()` 清空每个 worker 的晋升栈与 LAB 状态。
2. **并行复制对象图**：`ScavengeRootsTask` 作为 `WorkerTask` 跑在 worker 池上，每个 worker 处理四类工作：old → young 卡片表扫描、`ParallelRootType` 根、Java 线程根、OopStorage 强根；处理过程中不停把新发现的引用字段压入自己的 LIFO 栈，栈空后 `steal_work` 从其他 worker 偷任务。
3. **引用与弱引用**：`ReferenceProcessor` 处理软/弱/虚引用发现的对象（期间仍可能触发复制）；`WeakProcessor::weak_oops_do` 清理弱引用。
4. **post_scavenge 分流**：flush 所有 PromotionLAB，返回 `promotion_failure_occurred`。**成功**：清空 Eden 与旧 from，`swap_spaces()` 交换 from/to，统计 survived / promoted，按 `UseAdaptiveSizePolicy` 调整 Survivor、晋升阈值与 Eden，最后 `resize_all_tlabs()`。**失败**：`clean_up_failed_promotion()` 恢复 `preserved_marks`，`invoke` 返回 `false`，由 `collect_at_safepoint` 升级 Full GC。

> [!NOTE]
> 年轻代的根扫描与并行遍历有一个关键优化：卡片扫描只扫到 **GC 开始前** 的老年代 top（`_gen_top`），而不是实时 top。原因是 GC 期间晋升会不断推高老年代 top，新晋升对象里的引用已经由 `push_contents` 加入扫描栈，不需要再被卡片表扫一遍，也避免把 PromotionLAB 里未写完整的对象当成老对象。

### Copy, Age and Promotion

每个 worker 持有独立的 `PSPromotionManager`，里面有：

- `_claimed_stack_depth`：线程本地 LIFO 扫描栈（`OverflowTaskQueue`），决定单线程内是深度优先扫描；
- `_young_lab`：指向 `to-space` 的 PromotionLAB，默认向年轻代批量申请 `YoungPLABSize`（4096 HeapWords，64 位下 32 KB）；
- `_old_lab`：指向老年代的 PromotionLAB，默认批量申请 `OldPLABSize`（1024 HeapWords，64 位下 8 KB）。

一次引用复制走 `copy_to_survivor_space`：

![复制与晋升路径](./img/ps-promotion-path-sketch.svg)

<p style="text-align: center;">图 3. 并行复制与晋升路径：读左侧分支看对象头已转发时直接返回 forwardee、未转发时按年龄先走年轻代 LAB 再走老年代 LAB，读右侧看复制后 CAS 写 forward 指针如何分出赢家与输家，以及 promotion failure 时原地 self-forward 并保留 mark 的处理。</p>

关键顺序与判断：

1. **先看对象头**：`mark.is_forwarded()` 为真说明别的线程已搬运或已标 self-forward，直接返回 `o->forwardee(mark)`；否则进入 `copy_unmarked_to_survivor_space`。
2. **年龄决定第一站**：`!promote_immediately && age < tenuring_threshold` 时先尝试 `_young_lab.allocate(new_obj_size)`。LAB 内 bump 失败且年轻代未满时：对象大于 `YoungPLABSize / 2` 直接从 `to-space` `cas_allocate` 一个大对象；否则 flush 当前 LAB，再 `cas_allocate(YoungPLABSize)` 装满一个 LAB 后重试。
3. **年轻代放不下就尝试老年代**：无论年龄是否达到阈值，只要上一步没拿到空间就尝试 `_old_lab.allocate(new_obj_size)`；老年代 LAB 同样按 `OldPLABSize / 2` 判断是否直接分配大对象，否则 flush + refill。
4. **CAS 定归属**：复制完对象体后调用 `o->forward_to_atomic(new_obj, test_mark, memory_order_relaxed)`——返回 `nullptr` 的是赢家，负责写 forward 指针、给留在年轻代的对象 `incr_age()`、对 `Continuation` 栈块做 `transform_stack_chunk`、再决定 `push_objArray`（大数组分块）还是 `push_contents`（普通对象压入引用字段）以及字符串去重登记；返回非空的输家回滚自己 LAB 上的 `unallocate_object(new_obj)`，返回赢家的 `forwardee`。
5. **promotion failure**：老年代 LAB 与直接分配都失败时 `_old_gen_is_full = true`，调用 `oop_promotion_failed`：用 `forward_to_self_atomic` 把原对象标成“转发到自己”，把原 `markWord` 存入 `_preserved_marks` 并继续扫描原对象。`post_scavenge` 返回失败后 `restore_preserved_marks` 把对象头恢复干净，再交给 Full GC 重标。

> [!TIP]
> 大对象不经过 LAB 直接分配，跨线程争用 `to-space`/老年代的 top CAS，但只发生少数大对象上；大 `objArray` 还会在 `size > 3 * ParGCArrayScanChunk / 2`（默认 75 HeapWords）且 `PSChunkLargeArrays=true` 时交给 `PartialArraySplitter` 切成若干 chunk，由多个 worker 并行扫描数组元素，避免单个大数组卡住一个 worker。

## Full Collection

### Entry and Phases

Full GC 由 `ParallelScavengeHeap::do_full_collection` / 分配失败重试 / `System.gc()` / promotion failure 升级等路径触发，最终进入 `PSParallelCompact::invoke(clear_all_soft_refs)`，并在安全点内由 `invoke_no_policy` 执行。整个老年代（以及存活年轻代）都是 STOP-THE-WORLD 的：

![Full GC 压缩流程](./img/ps-full-compaction-sketch.svg)

<p style="text-align: center;">图 4. Parallel Full GC 的五个相位与 dense prefix：读上方五张卡片看 Marking → Summary → Forward → Adjust Pointers → Compact 各自做什么，读中间区域条看全活前缀、允许死木的 dense prefix 与后面待压缩区域如何分段，读下方看 maximum compaction 的触发条件与 SplitInfo 的作用。</p>

JDK 25 中的相位顺序与职责：

| 相位 | 入口 | 做的事 |
| :-- | :-- | :-- |
| Marking Phase | `marking_phase` | 多个 worker 从根并行标记活对象，写入 `ParMarkBitMap`；处理引用对象与类卸载（`ClassUnloadingContext`） |
| Summary Phase | `summary_phase` | 按 Region 统计 live words，计算 `full_region_prefix_end`；决定是否 maximum compaction，否则算 `dense_prefix`；给每个源区计算目标地址，必要时记录 `SplitInfo` |
| Forward | `forward_to_new_addr` | 遍历已标记对象，把要移动的对象旧 `markWord` 存入 `preserved_marks`，写入新地址转发指针 |
| Adjust Pointers | `adjust_pointers` | `PSAdjustTask` 并行改写根、线程栈、代码缓存与堆内所有引用字段，使其指向新地址 |
| Compact | `compact` | worker 按 Region 领取并 drain 任务，搬移活对象、修复跨区引用与内部引用，填充 dense prefix 的空洞；最后 `post_compact` 清理 mark bitmap / 摘要并更新空间元数据 |

### Regions and Dense Prefix

`PSParallelCompact` 把整个堆按固定大小的 **Region** 管理：`RegionSize = 64K HeapWords`，在 64 位下即 **512 KB**。Summary 阶段以 Region 为粒度统计存活字数，因此能并行算目标地址；`SplitInfo` 只用于“某个年轻代 Region 的活数据装不进老年代目标 Region 时，在某个 partial object 边界切一刀”，每个空间最多一个 split region，避免把跨区对象切碎。

老年代并不总是全量压实，而是先找最前面的 **dense prefix（密集前缀）**：

- `live_words_in_space` 先找出所有**整区全活**的前缀，得到 `full_region_prefix_end`；
- 如果没触发 maximum compaction，`compute_dense_prefix_for_old_space` 会继续向后吞并“有一点死空间”的 Region，只要累计浪费 ≤ `MarkSweepDeadRatio`（默认 5）% × 老年代容量；这段前缀里的对象**原地不动**，死对象在 `fill_dead_objs_in_dense_prefix` 中用 filler 填洞；
- `dense_prefix_end` 之后的 Region 才按 Summary 算出的目标地址向 `dense_prefix_end` 处紧凑搬运。

`check_maximum_compaction` 在以下任一条件成立时返回 `true`，令 `dense_prefix_end = full_region_prefix_end`（不再容忍死木，带死空间的 Region 全部重排）：

1. `UseMaximumCompactionOnSystemGC=true` 且当前是用户主动请求的 GC（`System.gc()`）；
2. 全部存活字数超过老年代容量；
3. 距上一次 maximum compaction 已经超过 `HeapMaximumCompactionInterval`（默认 20 次 full GC）；
4. `full_region_prefix_end` 已到达 `top` 所在（对齐后）的 Region，说明老年代前缀已经全满。

`post_compact` 的收尾同样重要：重置 mark bitmap 与 summary 数据，更新各空间 top 与老年代起始数组；若年轻代已空则清空老年代卡片表，否则把老年代卡片全部标脏；之后按 `UseAdaptiveSizePolicy` 调整老年代/年轻代大小，调用 `MetaspaceGC::compute_new_size()` 收缩元空间，最后 `resize_all_tlabs()`。

## Workers and Adaptive Policy

### GC Threads

Parallel GC 的线程数分两层：**上限 `ParallelGCThreads`** 在启动时根据 CPU 数计算，**每次 GC 的活跃 worker 数**在每次收集前根据 Java 线程数与当前堆容量动态选择。

![线程与自适应策略](./img/ps-workers-ergonomics-sketch.svg)

<p style="text-align: center;">图 5. Parallel GC 的线程与自适应：读上半部分看 ParallelGCThreads 默认公式与每次 GC 的 active_workers 动态伸缩规则，读下半部分看 PSAdaptiveSizePolicy 如何从 Eden/存活/晋升/耗时反馈到代大小与晋升阈值。</p>

- `ParallelArguments::initialize` 在 `ParallelGCThreads == 0`（默认）时调用 `WorkerPolicy::parallel_worker_threads()`，后者用 `nof_parallel_worker_threads(5, 8, 8)`：设 CPU 数为 N，N ≤ 8 时取 N；N > 8 时取 `8 + (N - 8) × 5 / 8`（整数除法）。72 核机器得到 `8 + 64×5/8 = 48` 个 GC 线程。
- 每次 GC 前 `WorkerPolicy::calc_active_workers` 计算活跃数：`active_workers_by_JT = max(GCWorkersPerJavaThread(2) × 非守护 Java 线程数, min_workers)`，`active_workers_by_heap_size = max(2, heap.capacity() / HeapSizePerGCThread)`，取两者较大再与 `ParallelGCThreads` 取小。`UseDynamicNumberOfGCThreads` 默认 `true`；需要增加时立刻加满，需要减少时每次只收敛到 `max(min_workers, (prev + new) / 2)`，避免线程数剧烈抖动。

### PSAdaptiveSizePolicy

`PSAdaptiveSizePolicy` 默认随 `UseAdaptiveSizePolicy=true` 开启，目标是**吞吐优先**：默认 `GCTimeRatio=99` 意味着 GC 时间目标约为总时间的 `1/(1+99)=1%`；`MaxGCPauseMillis` 默认 `max_uintx-1`，等于没有设置停顿上限。

每次 Young GC 成功后，它用 `survived`、`promoted`、Eden 占用、`survivor_overflow`、GC 耗时等反馈：

- `compute_survivor_space_size_and_threshold` 调整 Survivor 目标大小与 `_tenuring_threshold`（范围 0..`MaxTenuringThreshold`，默认上限 15；初始 `InitialTenuringThreshold=7`；目标 Survivor 占用 `TargetSurvivorRatio=50`）；
- `compute_eden_space_size` 调整 Eden 目标容量，每次 minor 后都可能 `resize_young_gen`；
- 老年代大小只在 Full GC 后通过 `compute_generations_free_space` + `resize_old_gen` 调整，避免在 Young GC 频繁改老年代导致策略反馈失真；
- `UseAdaptiveSizePolicyWithSystemGC` 默认 `false`，`System.gc()` 的统计不纳入自适应；promotion failure 这一次只记耗时，随后直接升级 Full GC，不在失败现场重算尺寸。

## Tuning

### Flag Reference

以下默认值均来自 JDK 25 的 `gc/shared/gc_globals.hpp`、`gc/shared/tlab_globals.hpp`、`gc/parallel/parallel_globals.hpp`：

| Flag | 默认值 | 说明 |
| :-- | :-- | :-- |
| `UseParallelGC` | `false` | 显式启用 Parallel GC（JDK 25 默认 G1） |
| `ParallelGCThreads` | `0` | 0 表示按 CPU 数计算；显式设置后覆盖自动公式 |
| `UseDynamicNumberOfGCThreads` | `true` | 每次 GC 动态选活跃 worker 数（上限仍为 `ParallelGCThreads`） |
| `HeapSizePerGCThread` | `ScaleForWordSize(32M)` | 按当前堆容量估算活跃 worker 数的粒度 |
| `UseAdaptiveSizePolicy` | `true` | 总开关：自适应调整 Eden/Survivor/Old 与晋升阈值 |
| `GCTimeRatio` | `99` | 应用时间 / GC 时间比目标；默认 GC 时间约 1% |
| `MaxGCPauseMillis` | `max_uintx - 1` | 默认基本不设停顿目标；设了会进入策略权衡 |
| `SurvivorRatio` | `8` | Eden : 单个 Survivor 容量比 |
| `InitialSurvivorRatio` / `MinSurvivorRatio` | `8` / `3` | 年轻代 : Survivor 的初始/最小比例 |
| `NewRatio` | `2` | 老年代 : 年轻代容量比 |
| `MaxTenuringThreshold` / `InitialTenuringThreshold` | `15` / `7` | 晋升年龄上限与初始值 |
| `TargetSurvivorRatio` | `50` | 期望 Survivor 使用率（%） |
| `YoungPLABSize` / `OldPLABSize` | `4096` / `1024`（HeapWords） | 年轻代/老年代 PromotionLAB 批量大小 |
| `ParGCArrayScanChunk` | `50` | 并行扫描数组时的分块单位参考值 |
| `PSChunkLargeArrays` | `true` | 大对象数组切成 chunk 并行扫描 |
| `HeapMaximumCompactionInterval` | `20` | 两次 maximum compaction 之间的最小 full GC 次数间隔 |
| `UseMaximumCompactionOnSystemGC` | `true` | 用户主动 `System.gc()` 时做最大压缩 |
| `MarkSweepDeadRatio` | `5` | Parallel Full GC 允许的 dense prefix 死木比例上限（%） |

### Practical Notes

- **吞吐优先只设 `-Xmx` 与可选的 `-XX:GCTimeRatio`**，把 Eden/Survivor/Old 的比例交给 `PSAdaptiveSizePolicy`；显式设 `-Xmn` 或很小的 `MaxGCPauseMillis` 会压缩策略空间，可能造成更频繁的 Full GC。
- **晋升缓冲区碎片**：每个 worker 的 Old PromotionLAB 是向老年代一次申请一块再切给对象，LAB 尾部可能留下不足一个对象的空洞。`ParallelGCThreads` 越多、老年代预留越紧，碎片越明显；减少线程或增大老年代可缓解。
- **`System.gc()` 的代价**：默认 `UseMaximumCompactionOnSystemGC=true`，一次 `System.gc()` 很可能触发 maximum compaction + 全堆 STW；生产环境通常配合 `-XX:+DisableExplicitGC` 或改为仅并发类收集器处理。
- **观察手段**：`-Xlog:gc` 看 Young/Full 停顿与各代前后容量；`-Xlog:gc+ergo=debug` 看自适应尺寸决策；`-Xlog:gc+promotion=debug` 看晋升与失败信息。Parallel GC 没有并发阶段，日志里所有 `Pause Young` / `Pause Full` 都是完整 STW。
- **何时不该用**：延迟敏感的在线服务（Web/交互式）不适合；单核或 1~2 核机器上并行同步开销可能抵消收益，此时 Serial 反而更稳。Parallel GC 的最佳位置是批处理、科学计算、离线导入等**对总吞吐敏感、对单次停顿不敏感**的后台任务。

## Links

- [Garbage Collection](/docs/CS/Java/JDK/JVM/GC/GC.md)
- [Serial GC](/docs/CS/Java/JDK/JVM/GC/Serial.md)
- [G1 GC](/docs/CS/Java/JDK/JVM/GC/G1.md)
- [Safepoint](/docs/CS/Java/JDK/JVM/Safepoint.md)
- [Card Table](/docs/CS/Java/JDK/JVM/GC/CardTable.md)
- [TLAB](/docs/CS/Java/JDK/JVM/TLAB.md)

## References

- [JEP 248: Make G1 the Default Garbage Collector](https://openjdk.org/jeps/248)
- [parallelScavengeHeap.hpp (JDK 25)](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/hotspot/share/gc/parallel/parallelScavengeHeap.hpp)
- [parallelScavengeHeap.cpp (JDK 25)](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/hotspot/share/gc/parallel/parallelScavengeHeap.cpp)
- [psYoungGen.cpp (JDK 25)](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/hotspot/share/gc/parallel/psYoungGen.cpp)
- [psScavenge.cpp (JDK 25)](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/hotspot/share/gc/parallel/psScavenge.cpp)
- [psPromotionManager.hpp (JDK 25)](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/hotspot/share/gc/parallel/psPromotionManager.hpp)
- [psPromotionManager.inline.hpp (JDK 25)](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/hotspot/share/gc/parallel/psPromotionManager.inline.hpp)
- [psParallelCompact.hpp (JDK 25)](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/hotspot/share/gc/parallel/psParallelCompact.hpp)
- [psParallelCompact.cpp (JDK 25)](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/hotspot/share/gc/parallel/psParallelCompact.cpp)
- [workerPolicy.cpp (JDK 25)](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/hotspot/share/gc/shared/workerPolicy.cpp)
- [parallelArguments.cpp (JDK 25)](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/hotspot/share/gc/parallel/parallelArguments.cpp)
- [gc_globals.hpp (JDK 25)](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/hotspot/share/gc/shared/gc_globals.hpp)
- [parallel_globals.hpp (JDK 25)](https://github.com/openjdk/jdk25u/blob/jdk-25.0.5-ga/src/hotspot/share/gc/parallel/parallel_globals.hpp)
- [Optimizing best-of-2 work stealing queue selection](https://bugs.openjdk.org/browse/JDK-8205921)
- [Characterizing and Optimizing Hotspot Parallel Garbage Collection on Multicore Systems](https://ranger.uta.edu/~jrao/papers/EuroSys18.pdf)