## Introduction

G1 的“诊断”经常被混成一个问题：日志里 Region 数量不对、Remark 后 Old 没变少、或者周期 GC 明明触发了却没跑。其实这是四类不同问题，JDK 25 也给了四套互不替代的入口：

- **正确性**：堆、根、RSet、TAMS 与位图之间有没有不一致？由 `G1HeapVerifier` 回答，失败直接 `fatal`。
- **账本**：这次 GC 前后 Eden / Survivor / Old / Humongous 的 Region 数量和 Metaspace 怎么变？由 `G1HeapTransition` 回答，只打印快照，不做校验。
- **一致性**：请求 GC 时做的判断，到 VMThread 真正执行时是否仍然成立？由 `G1GCCounters` 回答，它是控制面的防重入凭据。
- **运行时可观测**：线上到底发生了什么？由 GC 日志、JFR 事件与 `jcmd` 回答，强调低开销与可回溯。

<div style="text-align: center;">

![G1 诊断与验证](./img/g1-diagnostics-sketch.svg)

</div>

<p style="text-align: center;">图 1. G1 诊断与验证：左上 `G1HeapVerifier` 负责正确性验证（开关、`VerifyGCType` 过滤器、检查项与 fatal 行为）；右上 `G1HeapTransition` 负责 Region 与 Metaspace 账本；左下 `G1GCCounters` 为 VM Operation 提供一致性凭据；右下是日志、JFR 与 jcmd 组成的可观测面。</p>

记忆口诀：**Verify 抓“错”，HeapTransition 看“变”，GCCounters 防“重”，日志 / JFR 查“因”**。四条路径的数据源和代价完全不同，排查时不要指望一条日志同时回答四个问题。

## Correctness: G1HeapVerifier

### Enabling Verification

`G1HeapVerifier` 的开关全部是 `DIAGNOSTIC`，必须先用 `-XX:+UnlockDiagnosticVMOptions` 解锁：

```bash
-XX:+UnlockDiagnosticVMOptions -XX:+VerifyBeforeGC -XX:+VerifyAfterGC
-XX:+UnlockDiagnosticVMOptions -XX:+VerifyDuringGC
```

- `VerifyBeforeGC` / `VerifyAfterGC`：在 Young / Mixed / Full GC 暂停的前后调用 `verify()`。
- `VerifyDuringGC`：在并发周期的阶段之间（如 Remark 前后、Cleanup 前后）以及 Full GC 标记完成后调用；它仍然受 `VerifyGCType` 过滤。
- `VerifyGCType`：逗号、空格或换行分隔的列表，用来只验证指定暂停，避免每个 Young GC 都跑一遍全堆校验。

JDK 25 支持的 `VerifyGCType` 取值与 `G1HeapVerifier::G1VerifyType` 一一对应：

| 取值 | 枚举位 | 对应场景 |
| :-- | :-- | :-- |
| `young-normal` | `G1VerifyYoungNormal` | 普通 Young GC（Young-only 阶段） |
| `concurrent-start` | `G1VerifyConcurrentStart` | Concurrent Start 暂停 |
| `mixed` | `G1VerifyMixed` | Mixed GC |
| `young-evac-fail` | `G1VerifyYoungEvacFail` | 本轮发生 Evacuation Failure；会与当轮类型按位或 |
| `remark` | `G1VerifyRemark` | 并发周期 Remark |
| `cleanup` | `G1VerifyCleanup` | 并发周期 Cleanup |
| `full` | `G1VerifyFull` | Full GC |

解析代码在 `G1Arguments::initialize_verification_types()`，分隔符是 `" ,\n"`；未知值不会让 JVM 退出，而是打一条 `gc+verify` 警告并跳过。`VerifyGCType` 留空（默认）时，内部 `_enabled_verification_types` 为 `G1VerifyAll`，表示所有类型都验证。`verify()` 还受 `VerifyGCStartAt`（默认 0）约束：前 N 次 GC 不验证，方便启动阶段跳过尚未稳定的布局。

### Entry Points and Scope

Young GC 的验证由 `G1YoungGCVerifierMark` 这个 RAII 对象包住整轮 Evacuation：构造时按当时的状态决定验证类型并调用 `verify_before_young_collection(type)`，析构时若发现 `evacuation_failed()` 就把 `G1VerifyYoungEvacFail` 按位或进去，再调用 `verify_after_young_collection(type)`。

```cpp
// src/hotspot/share/gc/g1/g1CollectedHeap.cpp（JDK 25 摘录）
void G1CollectedHeap::verify_before_young_collection(G1HeapVerifier::G1VerifyType type) {
  if (!VerifyBeforeGC) {
    return;
  }
  if (!G1HeapVerifier::should_verify(type)) {
    return;
  }
  Ticks start = Ticks::now();
  _verifier->prepare_for_verify();
  _verifier->verify_region_sets_optional();
  _verifier->verify_dirty_young_regions();
  _verifier->verify_before_gc();
  verify_numa_regions("GC Start");
  phase_times()->record_verify_before_time_ms((Ticks::now() - start).seconds() * MILLIUNITS);
}
```

Full GC 的入口更严格：`verify_before_full_collection()` 与 `verify_after_full_collection()` 只有在 `VerifyBeforeGC` / `VerifyAfterGC` 为真且 `should_verify(G1VerifyFull)` 为真时才执行。前者在 `prepare_collection()` 里 `abort_concurrent_cycle()` 之后、Phase 1 之前运行：先 `verify_region_sets_optional()`，再 `verify_before_gc()`，最后检查 TAMS 以上是否还有未清标记；正是 `abort_concurrent_cycle()` 的注释“Verification needs the bitmap”解释了为什么中止并发周期后不立刻清位图，而要等这一步做完。Full GC 的 before 验证依赖并发标记留下的位图。后者在 `complete_collection()` 中运行：此时 Phase 5 已经完成、`concurrent_mark()->clear_bitmap()` 已清位图、`record_full_collection_end()` 也把状态复位，于是依次检查 `_hrm`、Region Set 账目与整个堆的位图是否干净（`verify_bitmap_clear(false)`）。另外 Full GC 开始时 Region Set 会被拆掉，因此 `G1HeapVerifier::verify()` 在 `in_full_gc()` 为真时会跳过 Region Set 验证，避免误报。

`verify()` 的本体分三层：

1. **根**：`VerifyRootsClosure` 遍历系统字典、类加载器数据图（CLD）、StringTable 与 CodeCache 中的 nmethod；`VerifyCLDClosure` 还检查“CLD 中有年轻代引用就必须 `has_modified_oops()`”，防止遗漏写屏障。
2. **Region 集合**：`verify_region_sets()` 检查 `_old_set`、`_humongous_set` 与 `_hrm.num_free_regions()` 的计数是否和堆里实际 Region 类型一致；还会验证候选集合的记账。
3. **Region 与对象**：`G1VerifyTask` 并行让每个 worker 领取 Region，执行 `VerifyRegionClosure`。

`VerifyRegionClosure` 的检查项很具体，基本覆盖了 G1 元数据最容易出错的地方：

- 正在使用的 Region 不能还挂着 `opt_cset_index`（optional CSet 索引）；
- Young Region 的 RSet 必须处于 `Complete`；
- Free Region 的 RSet 必须是 `Untracked`；
- `ContinuesHumongous` 的 RSet 状态必须和它所属的 `StartsHumongous` 一致；
- 对其余 Region 先调用 `r->verify(_vo)` 做 Region 内部结构检查；
- 对非 Humongous 的 Region 再逐个遍历对象：用 `is_obj_dead_cond(o, _vo)` 按当前 `VerifyOption` 判断死活，活对象的每个引用都不得指向死对象（`VerifyLivenessOopClosure`）——这就是基于标记位图的反向可达性检查；
- 仅统计不在 parsable area 里的活对象字节，最后要求 Region 缓存的 `live_bytes` 不能小于实际扫描累加值（缓存只允许偏大，不允许漏记）；
- `VerifyOption` 决定用哪套标记判定死活：普通暂停与并发周期用 `G1UseConcMarking`（并发标记位图 + TAMS），Full GC 期间用 `G1UseFullMarking`（Full GC 位图）。在 `G1UseFullMarking` 下还有一条单向对照：凡是 Full GC 判定为存活的对象，必须也被并发标记判为存活（`guarantee(!is_obj_dead(o), "Full GC marking and concurrent mark mismatch")`）；反过来，Full GC 判死的对象不要求并发标记也判死，所以这是单向检查，不是两套标记的全量互验。

### Specialised Checks

- **标记状态**：`verify_after_young_collection()` 在 `collector_state()->in_concurrent_start_gc()` 为真时额外调用 `verify_marking_state()`。它会先 `flush_all_task_caches()`，再逐 Region 检查：属于本轮标记的 Old/Humongous Region（`is_old_or_humongous() && !is_collection_set_candidate()`）必须 `TAMS != bottom`，并且按 mark bitmap 重新累加出来的 marked bytes 要等于并发标记缓存的 `live_bytes`；其余非空 Region 必须 `TAMS == bottom`、`live_bytes == 0`、位图里没有标记，而且是 root region。这条检查专门用来抓并发启动暂停后 TAMS、位图与存活字节账目不一致。
- **Code Root 索引**：`G1VerifyHeapRegionCodeRoots`（`DIAGNOSTIC`，默认 false）从两个方向交叉验证。① `G1HeapRegion::verify_code_roots(vo)`（由 `r->verify(_vo)` 调用）从 Region 出发：空 Region 与 `ContinuesHumongous` 的 code root 列表必须为空；其他 Region 的每个 nmethod 至少要有一个 oop 落在本 Region 内，且该 oop 低于 Region 的 `top`。② `VerifyRootsClosure` 遍历 CodeCache 中的 nmethod 时，`G1VerifyCodeRootOopClosure` 从 nmethod 出发：每个指向堆内对象的 oop，其目标 Region 的 `code_roots_list_contains(nm)` 必须为真，否则说明 nmethod 引用了该 Region 却没登记到它的强 code roots 列表。两处都对 `G1UseFullMarking` 直接跳过：源码注释说明 Full GC 的标记验证发生在类卸载、CodeCache 卸载之后，Region 的 code roots 要到 GC 结束后 `rebuild_code_roots()` 重建才会一致（`verify_code_roots` 里还有 `assert(VerifyDuringGC)` 表明它只会在 `VerifyDuringGC` 这条路径出现）。
- **位图清空**：`G1VerifyBitmaps`（`develop`，默认 false）在 `verify_bitmap_clear()` 中检查 TAMS 以上或整个 Region 没有任何残留 mark；它主要给开发阶段抓“位图未清干净就进入下一轮”的问题。
- **Code Root 旧口径**：`G1VerifyHeapRegionCodeRoots` 只验证 code root 索引的登记关系，不负责 `G1CodeRootSet` 的锁与并发遍历；那部分机制见 [Code Root 与类卸载](/docs/CS/Java/JDK/JVM/GC/G1/ClassUnloading.md)。

### Failure Behaviour

`G1HeapVerifier::verify()` 发现任何 `failures` 后会做两件事：

1. 用 `log_error(gc, verify)` 打印 `Heap after failed verification (kind ...)`，并调用 `_g1h->print_extended_on(&ls)`：先打印堆汇总，再输出**逐 Region 的详细信息**（索引、容量、bottom/end、使用率、Region 类型、是否在 CSet / 候选组、TAMS、parsable bottom、RSet 状态、NUMA 节点与 pinned 对象计数），比常规 `print_on()` 更细；
2. 调用 `fatal("there should not have been any failures")` 立即终止 VM。

这也是为什么 Verify 只能用于本地复现、压测或灰度短时开启：它不是“记录一条告警继续跑”，而是把 JVM 停在现场。生产上要用它抓偶发不一致，最好同时打开 `-XX:ErrorFile` 与 `-Xlog:gc+verify=debug:file=verify.log`，让 fatal 前的扩展转储落到文件。

## Bookkeeping: G1HeapTransition

`G1HeapTransition` 回答的是“**这次 GC 改变了什么**”，而不是“有没有错”。它在构造时抓一份 GC 前快照，在 GC 后 `print()` 时再抓一份：

```cpp
// src/hotspot/share/gc/g1/g1HeapTransition.cpp（JDK 25 摘录）
G1HeapTransition::Data::Data(G1CollectedHeap* g1_heap) :
  _eden_length(g1_heap->eden_regions_count()),
  _survivor_length(g1_heap->survivor_regions_count()),
  _old_length(g1_heap->old_regions_count()),
  _humongous_length(g1_heap->humongous_regions_count()),
  _meta_sizes(MetaspaceUtils::get_combined_statistics()),
  _eden_length_per_node(nullptr),
  _survivor_length_per_node(nullptr) { }
```

`Data` 保存的是 Eden / Survivor / Old / Humongous 四类 Region 的数量、Metaspace 合并统计，以及（仅在多 NUMA 节点且 `gc+heap+numa=debug` 打开时）每个节点的 Eden / Survivor 数量。`print()` 时重新构造一份 `Data after`，然后逐类打印：

```text
Eden regions: 12->0(24)
Survivor regions: 8->8(10)
Old regions: 40->41
Humongous regions: 3->2
Metaspace: 21504K(22144K)->21504K(22144K)
```

每一行的读法：

- **`a->b`**：GC 前数量到 GC 后数量；
- **Eden 的 `(cap)`**：GC 后 Eden 的目标容量，计算方式是 `young_list_target_length() - after._survivor_length`，反映的是“下一轮计划给 Eden 多少 Region”，不是当前已提交 Region 数；
- **Survivor 的 `(cap)`**：`max_survivor_regions()`，表示本轮允许的 Survivor 上限；
- **Old / Humongous**：只打印数量变化，不带容量；
- **`Metaspace: aK(bK)->cK(dK)`**：`print()` 末尾由 `MetaspaceUtils::print_metaspace_change()` 以 `gc+metaspace=info` 输出，括号外是 used、括号内是 committed；开启压缩类空间时还会拆出 `NonClass` 与 `Class` 两行。

默认 `gc+heap=info` 就能看到这些行；把级别提到 `gc+heap=trace` 后，每一类下面会追加一行 `Used / Waste`，其中 Waste 是该类 Region 总容量减去已用字节（Survivor / Old / Humongous 用 GC 后 Region 数计算，Eden 固定打印 `Used: 0K, Waste: 0K`，因为此时 Eden 已清空）。NUMA 多节点时，`gc+heap+numa=debug` 会把 `(cap)` 后面再接一段 `(0: a->b, 1: a->b)`，用来判断本地分配是否按预期工作。

几个常见误读：

1. **`Old regions` 增加不一定是泄漏**：Young GC 晋升一批对象、Mixed GC 本轮只搬走一部分 Old Region 而把其余留给下一轮，都会让 Old 计数增加；要看连续多轮的趋势与 `Used` 才判断。
2. **Humongous 数量下降可能来自 Eager Reclaim，也可能来自 Remark 或 Full GC**：`gc+heap` 只给总数，不区分路径；要区分得看 `gc+region=trace` 的 `EAGER-RECLAIM` / `MARK-RECLAIM` / `POST-COMPACTION`，或 `gc+humongous=debug`。
3. **Eden `cap` 与 `b` 不是一回事**：`b` 是 GC 后仍存在的 Eden Region 数，代码里断言它一定为 0；`cap` 是下一轮目标长度。把两者混起来，会误以为“Eden 没清干净”或“Eden 没有回收”。

`G1HeapTransition` 不校验对象正确性，也不检查 RSet 状态；它只是账本。账本对不上时，再让 `G1HeapVerifier` 或 JFR 深入。

## Consistency: G1GCCounters

`G1GCCounters` 很小，但它是 G1 控制面防重入的关键。它只抓三个计数器：

```cpp
// src/hotspot/share/gc/g1/g1GCCounters.hpp（JDK 25 摘录）
class G1GCCounters {
  uint _total_collections;
  uint _total_full_collections;
  uint _old_marking_cycles_started;
public:
  explicit G1GCCounters(G1CollectedHeap* g1h);
  uint total_collections() const { return _total_collections; }
  uint total_full_collections() const { return _total_full_collections; }
  uint old_marking_cycles_started() const { return _old_marking_cycles_started; }
};
```

它要解决的是**检查与执行之间的时间窗**：

```text
线程 A：判断“需要周期 GC” ──► 释放 safepoint ──► 提交 VM_G1TryInitiateConcMark
线程 B：                    └── 期间发生了一次 GC ──► 堆状态 / 周期状态已变
VMThread：真正执行 A 的请求时，手里的 gc_count_before 已经过期
```

如果还照旧执行，后果可能是把一次正在进行的并发周期打断、在刚刚做过 Full GC 后又触发一次，或者把同一轮周期 GC 重复排队。G1 的做法是在**状态检查的临界区里拍快照**，再让 VM Operation 带着这份快照进入 prologue：

- **周期 GC**：`G1PeriodicGCTask::should_start_periodic_gc()` 在 `SuspendibleThreadSetJoiner` 中检查并发周期是否进行中、距上次 GC 的时间、系统负载，然后执行 `*counters = G1GCCounters(g1h)`。STS joiner 在这里的作用是阻塞 GC safepoint，让“检查条件 + 拍计数器快照”保持原子（源码注释：`Record counters with GC safepoints blocked, to get a consistent snapshot`）；joiner 析构、允许 safepoint 之后到 VM Operation 真正执行之间仍可能有 GC 插入，所以才需要把这份快照带过去做二次校验。
- **提交**：`G1PeriodicGCTask::check_for_periodic_gc()` 把快照传给 `G1CollectedHeap::try_collect(cause, counters)`。
- **VM Operation 的 prologue**：`VM_GC_Operation::doit_prologue()` 调用 `skip_operation()`。默认实现先看 `_gc_count_before != total_collections()`：如果期间发生过任意一次 GC，普通暂停请求就作废并释放 `Heap_lock`；但 Full GC 请求（`_full == true`）会反过来只要求“期间没有新的 Full GC”，因为刚发生过一次 Young GC 并不使 Full GC 请求过期。`VM_G1CollectFull::skip_operation()` 对周期 GC（`GCCause::_g1_periodic_collection`）又收紧了条件：只要 `total_collections() != _gc_count_before`，不管期间是 Young 还是 Full 都直接取消，交给下一轮周期再判断。
- **重试**：`VM_G1TryInitiateConcMark` 在 prologue 失败时把 `_transient_failure` 置真，由 `try_collect_concurrently()` 根据本次快照里的 `total_collections()` 与 `old_marking_cycles_started` 在 VM 操作前后的变化决定：如果是别的线程已经推进了标记或完成了一次 Full GC，就直接算请求完成，不再重复启动；如果是自动 GC 在 `cycle_already_in_progress()` 时也直接返回。

所以 `G1GCCounters` 不是监控指标，也不是日志组件；它是“**请求时的快照，执行时的凭据**”。它只在 VM 内部传递，不会出现在 JFR 的 GC 事件里；线上要观察“周期 GC 为什么被跳过”，应该看 `-Xlog:gc+periodic=debug` 与 `-Xlog:gc+ergo=debug`，而不是找 `G1GCCounters` 的日志。

## Runtime Observability

### Logs

G1 的日志按 tag 分层，诊断时最常用的是：

| Tag | 级别 | 能看到什么 |
| :-- | :-- | :-- |
| `gc+heap` | info / trace | `G1HeapTransition` 的 Region 数量；trace 额外给 Used / Waste |
| `gc+phases` | debug / trace | 一轮暂停里的子阶段耗时（`ObjCopy`、`ScanHR`、`MergeRS`、`EagerlyReclaimHumongousObjects` 等） |
| `gc+verify` | debug / error | Verify 的检查进度，以及失败时的 `print_extended_on()` 转储 |
| `gc+region` | trace | 单个 Region 的类型变化与 `ALLOC / EAGER-RECLAIM / MARK-RECLAIM / POST-COMPACTION` 动作 |
| `gc+humongous` | debug | Humongous 候选判断、RSet 占用、回收明细 |
| `gc+remset` / `gc+remset+tracking` | trace | CardSet 汇总、RSet rebuild 选择与内存 |
| `gc+periodic` / `gc+ergo+heap` | debug | 周期 GC 的跳过原因、堆扩容 / 缩容决策 |

### JFR

JDK 25 中与 G1 直接相关的 JFR 事件包括：

- `jdk.G1HeapSummary`：每次 GC 的 Eden / Survivor / Old 使用量、Region 总数；
- `jdk.G1EvacuationYoungStatistics` 与 `jdk.G1EvacuationOldStatistics`：两者都携带 `G1EvacuationStatistics` 结构体，包含 PLAB 分配、浪费、refill、直接分配、失败区使用量等；
- `jdk.G1HeapRegionTypeChange`：单个 Region 的类型变化（from / to / start / used），由 `g1HeapRegionTracer.cpp` 的 `EventG1HeapRegionTypeChange` 发出；
- `jdk.G1HeapRegionInformation`：周期性（`everyChunk`）输出每个 Region 的类型、起始地址与已用量；
- 配套的 `jdk.GCHeapSummary`、`jdk.GCPhasePause`、`jdk.GarbageCollection`：给 G1 事件提供 GC id 与阶段上下文。

注意 `G1EvacuationStatistics` 本身是 **struct 类型**，不是事件名；在 JFR 文件里应按 `G1EvacuationYoungStatistics` / `G1EvacuationOldStatistics` 查询。

### jcmd and Offline Triangulation

`jcmd` 适合拿“当前状态”和“离线证据”：

```bash
jcmd <pid> GC.heap_info          # 当前各代/Region 概况
jcmd <pid> GC.heap_dump <file>   # 堆转储，配合 MAT/Histogram 看对象
jcmd <pid> GC.class_histogram    # 类直方图，快速看大对象与 Humongous 嫌疑
jcmd <pid> VM.flags              # 当前生效的 GC 相关 flag
```

线上排查推荐三件套交叉核对：

1. **gc log**：确定暂停类型、触发原因、阶段耗时与 Region 数量变化；
2. **JFR 文件**：把 `G1HeapRegionTypeChange` 与 `G1HeapSummary` 对齐到同一个 gcId，看是哪个 Region 在何时变成 Humongous / Old / Free；
3. **heap dump**：用 `GC.class_histogram` 或 MAT 确认大对象是谁分配的、是否还可达。

顺序上先看 `gc+heap` / `gc+phases` 定位阶段，再用 JFR 看事件序列，最后用 heap dump 验证对象图；不要一上来就 dump 整堆。

## Observability and Tuning

```bash
# 最轻的常规组合：默认信息 + 阶段耗时
-Xlog:gc+heap=info,gc+phases=debug

# 本地复现：打开 Verify，只验证指定暂停，避免每个 Young GC 都全量校验
-XX:+UnlockDiagnosticVMOptions -XX:+VerifyBeforeGC -XX:+VerifyAfterGC \
-XX:VerifyGCType=concurrent-start,remark,cleanup,full -Xlog:gc+verify=debug

# 追查周期 GC 为什么没启动 / 为什么被跳过
-Xlog:gc+periodic=debug,gc+ergo+ihop=debug,gc+ergo=debug

# 追查 Region 级变化与 Humongous
-Xlog:gc+region=trace,gc+humongous=debug,gc+heap=trace
```

使用建议：

1. **生产默认**：只保留 `gc+heap=info`、`gc+phases=debug` 与 JFR 默认配置；Verify 与 `gc*=trace` 只在压测、灰度或本地复现时短时开启，它们会显著放大停顿与日志体积。
2. **看到 `Verify` fatal**：先保存 `gc+verify` 日志与 `print_extended_on()` 输出，再用同一个 JDK 版本与相同参数复现；不要在未确认根因前通过关闭 Verify 来“解决”。
3. **Region 数量突变**：先看 `gc+heap` 的 `a->b`，再看 `gc+region=trace` 找具体 Region；如果 Old 数量连续上升但 `Used` 稳定，通常只是 Region 碎片化，不是泄漏。
4. **周期 GC 不触发**：先确认 `G1PeriodicGCInterval` 非 0、`G1PeriodicGCSystemLoadThreshold` 没有被负载超限、并发周期没有进行中；这些跳过原因都在 `gc+periodic=debug` 里。
5. **与 Full GC 页配合**：`Pause Full` 的详细阶段与触发原因见 [Full GC](/docs/CS/Java/JDK/JVM/GC/G1/FullGC.md)；`gc+phases` 各阶段含义与调优见 [G1 枢纽页](/docs/CS/Java/JDK/JVM/GC/G1.md)。

## Links

- [G1 枢纽页](/docs/CS/Java/JDK/JVM/GC/G1.md)
- [G1 Full GC](/docs/CS/Java/JDK/JVM/GC/G1/FullGC.md)
- [G1 Concurrent Marking](/docs/CS/Java/JDK/JVM/GC/G1/ConcurrentMarking.md)
- [G1 CardSet Memory](/docs/CS/Java/JDK/JVM/GC/G1/CardSetMemory.md)
- [G1 Pause State Machine](/docs/CS/Java/JDK/JVM/GC/G1/PauseStateMachine.md)

## References

1. [OpenJDK G1 源码（JDK 25）](https://github.com/openjdk/jdk/tree/jdk-25-ga/src/hotspot/share/gc/g1)
2. [OpenJDK gc/shared 源码（JDK 25）](https://github.com/openjdk/jdk/tree/jdk-25-ga/src/hotspot/share/gc/shared)
3. [OpenJDK JFR Metadata（JDK 25）](https://github.com/openjdk/jdk/blob/jdk-25-ga/src/hotspot/share/jfr/metadata/metadata.xml)
4. [Oracle HotSpot Virtual Machine Garbage Collection Tuning Guide - G1](https://docs.oracle.com/en/java/javase/11/gctuning/garbage-first-garbage-collector.html)
