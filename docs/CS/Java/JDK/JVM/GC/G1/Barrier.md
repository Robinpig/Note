## Introduction

G1 是分代收集器，也是区域化收集器：它既要知道“老年代 Region 里哪些位置指向年轻代/其他 Region”，也要在并发标记期间知道“哪些引用在快照之后被改过”。这两件事都由**写屏障（Write Barrier）** 完成。G1 不使用读屏障：对象转移（Evacuation）发生在 STW 暂停内，Mutator 不会在对象搬迁过程中读取引用。

因此 G1 的写屏障有两条互补路径：

- **写前（Pre Barrier）——SATB**：在引用字段被覆盖前，把旧引用压入 SATB 队列，维护并发标记开始时的堆快照。
- **写后（Post Barrier）——Card Marking**：在引用写入后，把包含该字段的 card 标为 dirty，并交给并发精炼线程转换为 RSet。

<div style="text-align: center;">

![G1 写屏障的两条路径](./img/g1-barrier-paths-sketch.svg)

</div>

<p style="text-align: center;">图 1. G1 写屏障的两条路径：上方一次引用写入分别触发左侧写前 SATB 入队（保存旧值）与右侧写后 Card Mark（标脏卡 / 入 DCQS，再由 Refine 转成 RSet）；下方依次是 512B 卡表、Region Pinning（线程本地 PinCache → `_pinned_object_count`）与 JDK 26 JEP 522 双卡表的版本边界。</p>

## Write Barrier in G1

### Pre Barrier: SATB Enqueue

JDK 25 的 G1 写前屏障由 `G1BarrierSet::write_ref_field_pre` 实现。实际代码已把“判断队列是否 active、读取旧值、入队”拆开，便于 JIT 展开：

```cpp
// src/hotspot/share/gc/g1/g1BarrierSet.inline.hpp（JDK 25 摘录）
template <class T>
inline void G1BarrierSet::enqueue(T* dst) {
  G1SATBMarkQueueSet& queue_set = G1BarrierSet::satb_mark_queue_set();
  if (!queue_set.is_active()) return;

  T heap_oop = RawAccess<MO_RELAXED>::oop_load(dst);
  if (!CompressedOops::is_null(heap_oop)) {
    SATBMarkQueue& queue = G1ThreadLocalData::satb_mark_queue(Thread::current());
    queue_set.enqueue_known_active(queue, CompressedOops::decode_not_null(heap_oop));
  }
}

template <DecoratorSet decorators, typename T>
inline void G1BarrierSet::write_ref_field_pre(T* field) {
  if (HasDecorator<decorators, IS_DEST_UNINITIALIZED>::value ||
      HasDecorator<decorators, AS_NO_KEEPALIVE>::value) {
    return;
  }
  enqueue(field);
}
```

要点：

- **队列不活跃时零成本返回**：只有并发标记进行中（`satb_mark_queue_set().is_active()` 为 true）才会读取旧值并入队。
- **只记录旧值**：写前屏障读的是字段被覆盖前的值；对象在快照中若可达，即使 mutator 随后删掉引用，标记线程仍会从 SATB 队列把它补标回来。
- **线程本地队列**：每个 Java 线程拥有 `SATBMarkQueue`；队列满或线程退出时提交为 completed buffer，由并发标记线程消费。
- **入队阈值**：`G1SATBBufferEnqueueingThresholdPercent` 默认 60；线程提交前先对本地 buffer 做过滤，若保留比例超过阈值就尽快入队，避免 buffer 堆满。

### SATB Buffer Filtering: Which Old Values Still Matter

SATB 队列里收集的是“写前旧值”，但不是每个旧值都值得送进并发标记的灰色队列：并发标记开始后新分配的对象位于 TAMS 之上，本来就被视为隐式存活；已经被标记过的对象也不需要重复入队。因此 `G1SATBMarkQueueSet::filter()` 在 buffer 提交/处理前做一次过滤，直接把这些项从队列里删掉：

```cpp
// src/hotspot/share/gc/g1/g1SATBMarkQueueSet.cpp（JDK 25 摘录，节选）
static inline bool discard_entry(const void* entry, G1CollectedHeap* g1h) {
  return !requires_marking(entry, g1h) || g1h->is_marked(cast_to_oop(entry));
}

void G1SATBMarkQueueSet::filter(SATBMarkQueue& queue) {
  apply_filter(G1SATBMarkQueueFilterFn(), queue);
}
```

`requires_marking(entry, g1h)` 的核心判断是 `cm->obj_allocated_since_mark_start(entry)`：如果旧值位于其所在 Region 的 TAMS 之上，返回 false，过滤掉。源码注释专门说明，这一条 TAMS 比较还顺带兜住了三类“陈旧引用”：

- 并发标记开始后新分配的对象——按 SATB 语义隐式存活，不需要再经 SATB 标一次；
- 年轻代对象——由 Young GC 单独处理，不归并发标记；
- 已经被年轻代搬走或已回收的 Humongous 对象留下的旧引用——TAMS 之上的地址不再被当作有效待标对象。

**过滤的边界**：过滤器只删“确定不需要标”的项，不会判断对象是否还活着；`entry` 必须在 G1 堆内且非空，否则断言直接失败。因为队列里可能残留指向已搬移年轻对象的陈旧地址，处理 buffer 的代码也不能假设每一项都指向当前有效对象，只能按 TAMS 规则“谨慎判断”。这也解释了为什么 `G1SATBBufferEnqueueingThresholdPercent` 的过滤比例能反映队列质量：保留率低说明大量旧值已经过时，提前过滤能显著减少并发标记的无效入队。

### Post Barrier: Card Marking

写后屏障负责记录“哪个位置产生了新引用”。JDK 25 的 `G1BarrierSet::write_ref_field_post` 如下：

```cpp
// src/hotspot/share/gc/g1/g1BarrierSet.inline.hpp（JDK 25 摘录）
template <DecoratorSet decorators, typename T>
inline void G1BarrierSet::write_ref_field_post(T* field) {
  volatile CardValue* byte = _card_table->byte_for(field);
  if (*byte != G1CardTable::g1_young_card_val()) {
    // Take a slow path for cards in old
    write_ref_field_post_slow(byte);
  }
}
```

```cpp
// src/hotspot/share/gc/g1/g1BarrierSet.cpp（JDK 25 摘录）
void G1BarrierSet::write_ref_field_post_slow(volatile CardValue* byte) {
  // In the slow path, we know a card is not young
  assert(*byte != G1CardTable::g1_young_card_val(), "slow path invoked without filtering");
  OrderAccess::storeload();
  if (*byte != G1CardTable::dirty_card_val()) {
    *byte = G1CardTable::dirty_card_val();
    Thread* thr = Thread::current();
    G1DirtyCardQueue& queue = G1ThreadLocalData::dirty_card_queue(thr);
    G1BarrierSet::dirty_card_queue_set().enqueue(queue, byte);
  }
}
```

要点：

- **Young card 快速过滤**：年轻代 Region 的 card 初始带有特殊值 `g1_young_card_val`；指向年轻代的引用写入通常发生在新生代对象内部，写后屏障只读一次 card byte 即可跳过慢路径。
- **非 young 卡**：先 `storeload`，若 card 尚未 dirty，则置为 dirty，并把 card 地址入队到线程本地 `G1DirtyCardQueue`。线程本地队列满时批量交给 `G1DirtyCardQueueSet`（DCQS）。
- **只找“位置”不马上扫描**：写后屏障不做对象遍历；真正的跨 Region 引用提取由并发精炼线程完成，见 [RSet](/docs/CS/Java/JDK/JVM/GC/G1/RSet.md)。
- **写后屏障必须跟随 store**：`G1BarrierSet::card_mark_must_follow_store()` 返回 true，编译器在生成代码时必须保证 card 更新不会早于引用写入（否则并发标记/精炼可能看到不一致）。
- **Refinement 时间预算**：`G1RSetUpdatingPauseTimePercent` 默认 10，表示停顿内用于 RSet 更新的时间预算占 `MaxGCPauseMillis` 的比例；它反过来影响 DCQS 的 `_pending_cards_target` 与精炼线程数量。

### Card Table Basics

HotSpot 的卡表是一个按堆地址索引的字节数组：

- **Card 大小**：512 字节（`CardTable::card_shift` 为 9），每张卡对应 1 个 `CardValue` 字节；卡表自身占堆大约 1/512 ≈ 0.2% 的内存。
- **Young card 值**：G1 在分配年轻代 Region 时把对应卡初始化为 young card 值；写后屏障据此过滤年轻代内部引用，避免为“新对象写新对象”这种不需要记录的情况入队。
- **Dirty card**：非 young 卡的引用写入才需要记录到 DCQS；如果一个已经 dirty 的卡再次被写，写后屏障直接返回，不重复入队。
- **`UseCondCardMark`**：默认 false。它让共享的 C1/C2 card-table 屏障先读卡值再决定是否写 dirty，减少多线程同时写同一缓存行的伪共享；代价是每次写后屏障多一次读取和分支。JDK 25 的 G1 C2 屏障路径并不读取该选项，G1 的写后慢路径本身已经先检查 `dirty`，所以在 G1 上不要指望它带来明显收益；其他使用共享卡表屏障的收集器/代码路径才会受它影响。

> [!NOTE]
> 旧资料里常把 G1 的 card 写成 128 字节或 32 words（早期论文/原型参数）。HotSpot 当前实现按 512 字节卡工作；读老文章时不要把 128B 当作现代 JVM 默认值。

## BarrierSet Composition in JDK 25

G1 的屏障集合类是 `G1BarrierSet`，它继承 `CardTableBarrierSet`，在 JDK 25 中直接持有两个队列集合：

```cpp
// src/hotspot/share/gc/g1/g1BarrierSet.hpp（JDK 25 摘录）
class G1BarrierSet: public CardTableBarrierSet {
  BufferNode::Allocator _satb_mark_queue_buffer_allocator;
  BufferNode::Allocator _dirty_card_queue_buffer_allocator;
  G1SATBMarkQueueSet _satb_mark_queue_set;
  G1DirtyCardQueueSet _dirty_card_queue_set;
};
```

| 组件 | 作用 | 关键参数 / 入口 |
| :--- | :--- | :--- |
| `G1SATBMarkQueueSet` | 管理线程本地 `SATBMarkQueue` 与已完成 buffer | `G1SATBBufferEnqueueingThresholdPercent=60` |
| `G1DirtyCardQueueSet` | 管理线程本地 `G1DirtyCardQueue` 与已完成 buffer | `G1UpdateBufferSize=256`、`G1RSetUpdatingPauseTimePercent=10` |
| `G1CardTable` | 堆地址到 card byte 的映射，保存 young / dirty 状态 | 512 字节卡；`byte_for(field)` |
| `G1ConcurrentRefine` | 消费 DCQS，并发精炼为 RSet | `G1ConcRefinementThreads`（默认 ergonomics = `ParallelGCThreads`） |

旧类名 `G1SATBCardTableModRefBS` 在 JDK 25 中已经不存在；读 8/11 时代的资料时，把它对应到 `G1BarrierSet` + `G1SATBMarkQueueSet` 即可。

## Compiler Lowering: Interpreter, C1 and C2

同一个 `G1BarrierSet` 语义，在不同执行层由不同机制落地：解释器直接走平台汇编，C1 生成 `G1PreBarrierStub` / `G1PostBarrierStub`，C2 则在解析期只打标记、在输出期再展开。三者共享“写前读旧值、写后读 card”的契约，但省略条件与代码生成时机完全不同。

### Interpreter

解释器的字段写（`putfield` / `putstatic` / `aastore`）走 `do_oop_store()` → `store_heap_oop()`，最终落到 G1 平台的 `G1BarrierSetAssembler::oop_store_at()`。后者把一次引用写拆成严格的三段：

1. **写前**：仅在 `AS_NORMAL` 时需要 pre-barrier；先读线程 `SATBMarkQueue::active` 标志，未激活直接跳过，激活则把旧引用放进线程本地 SATB buffer 快路径，buffer 满或需要辅助时跳慢路径；
2. **写入**：调用 `BarrierSetAssembler::store_at()` 真正写字段；
3. **写后**：需要值非空且位于堆内（`val != noreg && in_heap`）；若 `UseCompressedOops`，先把压缩 oop 解成完整指针用于 Region 交叉检查，再走 `g1_write_barrier_post()`：检查 card 是否为 young，非 young 才置 dirty 并入 DCQS。

解释器不做 C2 那种“基于支配关系删除屏障”的全局优化，因为解释执行没有跨方法的 IR 视图；它只能依赖快速路径（active 标志、young card 过滤）把常见情况压到几条指令。

### C1

C1 在 LIR 生成阶段调用 `G1BarrierSetC1::pre_barrier()`，它先把“标记是否进行中”加载成 LIR 值并与 0 比较，然后条件分支到 `G1PreBarrierStub`；真正读旧值、入 SATB buffer 的逻辑放在 stub 慢路径里。`G1BarrierSetC1::post_barrier()` 则先排除非堆访问与常量 null 写入，再把字段地址算进寄存器；它还会做一次**同 Region 快速判定**：把 `addr ^ new_val` 右移 `LogOfHRGrainBytes`，结果非零（两者不在同一 Region）才分支到 `G1PostBarrierStub`。同一 Region 内的引用写不会制造跨 Region 卡片，因此可以整段跳过。

C1 有一个值得注意的补丁场景：当 `pre_val` 需要运行时打补丁（`C1_NEEDS_PATCHING`）时，打补丁过程可能安全点暂停，使前面读到的 active 标志失效；因此源码注释要求 runtime stub 里**无条件再检查一次** marking active，而不是信任快路径的判断。这也是解释器/C1/C2 共用的慢路径运行时入口（`G1BarrierSetAssembler::generate_c1_pre_barrier_runtime_stub` / `G1BarrierSetRuntime`）存在的原因。

### C2: Parse-Time Barriers and Late Elision

C2 在 `G1BarrierSetC2::store_at_resolved()` 中不直接发指令，而是给访问节点写 `barrier_data` 位：

- `get_store_barrier()` 在解析期计算 `G1C2BarrierPre` / `G1C2BarrierPost` 是否需要；
- 刚分配对象的紧耦合初始化存储（`C2_TIGHTLY_COUPLED_ALLOC`）与 `AS_NO_KEEPALIVE` 访问会去掉写前屏障；`ReduceInitialCardMarks` 打开时，新 Eden 对象的初始化写入还可省去写后屏障；
- 只有真正需要的位留在节点上，后续由 `expand_barriers()` / `PhaseOutput` 展开。

```cpp
// src/hotspot/share/gc/g1/c2/g1BarrierSetC2.cpp（JDK 25 摘录，节选）
  int barriers = 0;
  if (!can_remove_pre_barrier) {
    barriers |= G1C2BarrierPre;
  }
  if (!can_remove_post_barrier) {
    barriers |= G1C2BarrierPost;
  }

  return barriers;
```

两个“can_remove”各有依据：

- **`g1_can_remove_pre_barrier()`**：沿内存依赖链回溯最多 50 个 store（`for (int cnt = 0; cnt < 50; cnt++)`），如果当前地址属于刚分配对象的初始化写入，且此前没有观察到对同一地址的独立旧值，就说明写前旧值不可能是“快照中需要保留的旧引用”，可以省掉 pre-barrier。源码对偏移重叠的判断还专门处理了 `jint / jlong` 一次初始化多个数组元素的情况；
- **`g1_can_remove_post_barrier()`**：`use_ReduceInitialCardMarks()` 为真时，对“刚分配对象”的写入可以不打 dirty card：新对象在 Eden，年轻代内部引用不需要记录；如果分配走慢路径，`CardTableBarrierSet::on_slowpath_allocation_exit()` 会做补偿，源码注释要求这两处保持同步。

JEP 475 之后，C2 又在 `late_barrier_analysis()` 做两件事：

1. **`compute_liveness_at_stubs()`**：在寄存器分配完成后计算 stub 触发点的活跃值，决定需要哪些寄存器保留；
2. **`analyze_dominating_barriers()`**：扫描所有基本块里的 `StoreP/StoreN` 与原子操作，收集带 `barrier_data` 的访问和分配节点，再由 `elide_dominated_barriers()` 删除被支配的屏障——如果某个访问的支配分配已经初始化了对象，且两者之间没有安全点轮询，那么写入的旧值不可能被并发标记观察到，对应屏障可以省略。

最后 `PhaseOutput` 收尾调用 `G1BarrierSetC2::emit_stubs()`，把 `G1PreBarrierStubC2` / `G1PostBarrierStubC2` 交给平台 `G1BarrierSetAssembler::generate_c2_pre_barrier_stub()` / `generate_c2_post_barrier_stub()` 生成机器码。这也说明“屏障省略”不是单一开关：解析期依据分配关系与 `ReduceInitialCardMarks` 删一批，输出期再依据支配关系与安全点位置删一批。

## Region Pinning (JEP 423)

**Release**: JDK 22 | **Status**: Delivered

### Problem Background

JNI 规范定义了 `GetPrimitiveArrayCritical` / `ReleasePrimitiveArrayCritical` 等函数对：`Get...Critical` 返回 Java 数组元素的直接指针，调用方在 `Release...Critical` 之前持有该指针。这期间如果 GC 把数组对象搬走，C 代码持有的指针就会悬空。

JDK 22 之前，G1 的解决方案是**在所有 JNI critical 区域期间禁止 GC**：任何触发 GC 的线程必须等所有 critical 区域结束才能开始暂停。生产中这会导致：

- 触发 GC 的时机不可预测，恰好撞上 critical 区域就要等待；
- 高并发下多个 critical 区域重叠，可能把 GC 暂停拖延很久，极端情况触发 OOM。

### Implementation Approach

JEP 423 为 G1 引入 Region Pinning，使 JNI critical 持有数组时不再禁用整个 GC，而是只保留对应 Region：

1. **计数放在线程本地**：JNI 调用 `Universe::heap()->pin_object(thread, a())`，G1 的实现只是增加当前线程的 `G1RegionPinCache` 中对应 Region 的计数，不立即写全局原子变量。
2. **写回 Region**：GC 前（`G1PreEvacuateCollectionSetBatchTask`）或线程退出时，缓存被 flush 到 `G1HeapRegion::_pinned_object_count`；`has_pinned_objects()` 即 `pinned_count() > 0`。
3. **年轻代 / Mixed GC**：pinned Region 不做整体转移，但允许部分可搬对象迁出；被 pin 的 `typeArray` 或无法搬出的对象走 Evacuation Failure 路径，`forward-to-self` 留在原址，Region 被标记为 evacuation failed / pinned，暂停后把存活对象留给后续 GC 处理（必要时晋升到 Old 或进入 retained 集合）。
4. **Full GC**：pinned Region 不参与压缩（`has_pinned_objects()` 的 Region 被跳过）。

真实字段与 `pin_object` 实现：

```cpp
// src/hotspot/share/gc/g1/g1HeapRegion.hpp（JDK 25 摘录）
class G1HeapRegion : public CHeapObj<mtGC> {
  // Number of objects in this region that are currently pinned.
  volatile size_t _pinned_object_count;
  // ...
  inline void add_pinned_object_count(size_t value);
  size_t pinned_count() const { return Atomic::load(&_pinned_object_count); }
  bool has_pinned_objects() const { return pinned_count() > 0; }
};
```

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

### Trade-offs and Risks

| 维度 | 说明 |
| :--- | :--- |
| GC 不再被禁用 | Mutator 不会因为存在 JNI critical 区域而一直等 GC |
| 粒度是 Region | pinned `typeArray` 不能被复制，失败后留在原 Region；同 Region 其他可搬对象仍可复制。若该 Region 无法清空，则整 Region 进入 retained 候选并推迟回收 |
| 占用成本 | 被 pin 的年轻 Region 无法在 Young GC 释放，可能把对象提前推入 Old 层，增加老年代压力 |
| 极端风险 | 大量 Region 同时被长期 pin 时，可用转移空间急剧减少，可能触发晋升/转移失败甚至 Full GC |
| 语义边界 | JDK 25 只允许 pin `typeArray`（JNI critical 的数组）；普通 Java 对象不能通过该机制固定 |

## Late Barrier Expansion (JEP 475)

**Release**: JDK 24 | **Status**: Delivered | **Component**: hotspot / compiler

### Problem: C2 Expands Barriers Too Early

C2 的旧流程在 IR / 指令选择阶段就把 G1 写屏障展开成具体指令：

```text
bytecode → IR → 指令选择 → 寄存器分配 → 代码生成
               ↑ 旧模型：G1 写屏障在这里就展开成具体指令
```

此时编译器还不知道寄存器分配结果，屏障需要预留额外寄存器，阻碍寄存器分配与指令选择；同时屏障的逻辑被硬编码在 C2 的多个平台代码中，编译时间和维护成本都偏高。

### Solution: Defer Until After Register Allocation

JEP 475 把 G1 写屏障展开拆成“解析期打标记 → 输出阶段做 late barrier analysis → 代码生成期发 stub”：

1. **解析期只打标记**：`G1BarrierSetC2::get_store_barrier()` 给访问节点设置 `G1C2BarrierPre | G1C2BarrierPost` 位，不展开具体指令。
2. **late barrier analysis**：`PhaseOutput` 在调度/分束之后调用 `BarrierSetC2::late_barrier_analysis()`；G1 的 `G1BarrierSetC2::late_barrier_analysis()` 调用 `compute_liveness_at_stubs()` 与 `analyze_dominating_barriers()`，基于此时已经完成的寄存器分配与指令信息决定哪些屏障可以省略。
3. **生成 stub 机器码**：平台的 `.ad` 规则创建 `G1PreBarrierStubC2` / `G1PostBarrierStubC2`，记录触发节点、入口/续点 Label 与保留寄存器；`PhaseOutput` 收尾时调用 `G1BarrierSetC2::emit_stubs(CodeBuffer&)`，由 `G1BarrierSetAssembler::generate_c2_pre_barrier_stub()` / `generate_c2_post_barrier_stub()` 生成机器码。

核心数据结构 `BarrierStubC2`（`gc/shared/c2/barrierSetC2.hpp`）保存触发它的 `MachNode`、`entry` / `continuation` Label 与 `RegMask preserve`。收益包括：

- C2 编译时间下降（官方基准中的改善随引用写密度变化）；
- 屏障可按寄存器分配结果生成更紧凑的指令序列，并基于支配关系省略冗余屏障；
- 把“屏障语义”和“平台代码生成”解耦，便于后续屏障优化。

## JEP 522 and the Path After JDK 25

**JEP 522** 的正式标题是 **“G1 GC: Improve Throughput by Reducing Synchronization”**，已在 **JDK 26** 交付（不是 JDK 27）。它的核心不是改变 SATB，而是给**卡表**引入第二张表：

- **现状（JDK 25 及之前）**：只有一张卡表。写屏障把 card 标脏并 enqueue 到 DCQS，并发精炼线程再从 DCQS 取脏 card；为了避免与 mutator 的并发更新冲突，精炼线程和写屏障之间需要同步，写屏障注入代码也更复杂。
- **JEP 522 后（JDK 26）**：应用线程的写屏障无同步地更新当前卡表；优化线程（refinement）在另一张空卡表上工作。当 G1 判断继续扫描当前卡表会超过停顿目标时，原子交换两张表：应用线程继续写空的表，精炼线程处理已经满的表，无需同步。
- **与 JEP 475 的关系**：JEP 475 改变“屏障在哪里展开”（编译器管道阶段）；JEP 522 改变“屏障更新什么结构”（双卡表 + 去同步）。

在 **JDK 25 基线**上，G1 仍是**单卡表 + DCQS 生产者-消费者模式**，写前 SATB + 写后 card mark；JEP 522 属于基线之后的演进方向，不应把它的行为写进 JDK 25 的源码分析或启动参数。

## Tuning and Observability

```bash
# 观察 RSet 精炼、DCQS 与卡表相关统计（诊断级别）
-Xlog:gc+remset=trace,gc+refine=trace

# 周期性打印 RSet 汇总（需要 UnlockDiagnosticVMOptions）
-XX:+UnlockDiagnosticVMOptions -XX:G1SummarizeRSetStatsPeriod=5

# 查看并发精炼线程数、SATB buffer 与卡表相关 flag 最终值
java -XX:+PrintFlagsFinal -version | grep -E 'G1ConcRefinement|G1RSetUpdating|G1SATBBuffer|UseCondCardMark|G1UpdateBufferSize'

# 排查 JNI critical 导致的 Region pin（日志会打印 pinned 统计）
-Xlog:gc+phases=debug
```

调优建议：

1. **不要为了省 RSet 开销而盲目调低 `G1ConcRefinementThreads`**：精炼跟不上时，脏 card 会积压到 GC 暂停内同步处理，直接拉长停顿。先看 `gc+phases` 中 `MergeRS`、`ScanHR` 与 `gc+refine` 的线程活跃度。
2. **`G1RSetUpdatingPauseTimePercent` 默认 10**：如果日志显示每次暂停在 RSet 更新上花费明显超过预算，且并发精炼线程被 CPU 饿死，可以适度调高该比例或增加精炼线程；但根本解法通常是增加 CPU 配额或降低跨 Region 引用写入速率。
3. **`UseCondCardMark` 不是 G1 调优项**：JDK 25 中它由共享的 `CardTableBarrierSetC1/C2` 读取，而 G1 使用自己的 `G1BarrierSetC2` 路径；G1 的写后慢路径本身已先检查 dirty，因此不要指望该 flag 改变 G1 性能。
4. **JNI critical 区域应尽量短**：JEP 423 让 GC 不必等待 critical 区域，但 pin 住的 Region 仍会推迟回收；长期持有 critical 指针的 native 代码会以另一种形式放大 GC 成本。

## Links

- [G1 枢纽页](/docs/CS/Java/JDK/JVM/GC/G1.md)
- [G1 RSet](/docs/CS/Java/JDK/JVM/GC/G1/RSet.md)
- [G1 Concurrent Marking](/docs/CS/Java/JDK/JVM/GC/G1/ConcurrentMarking.md)
- [G1 Evacuation](/docs/CS/Java/JDK/JVM/GC/G1/Evacuation.md)
- [CardTable](/docs/CS/Java/JDK/JVM/GC/CardTable.md)

## References

1. [JEP 423: Region Pinning for G1](https://openjdk.org/jeps/423)
2. [JEP 475: Late Barrier Expansion for G1](https://openjdk.org/jeps/475)
3. [JEP 522: G1 GC: Improve Throughput by Reducing Synchronization](https://openjdk.org/jeps/522)
4. [OpenJDK G1 源码（JDK 25）](https://github.com/openjdk/jdk/tree/jdk-25-ga/src/hotspot/share/gc/g1)