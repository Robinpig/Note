## Introduction

JDK 25 的 Shenandoah 只有两类运行期读/写屏障，外加一个用于分代模式的卡表后屏障：

1. **LRB（Load Reference Barrier）**：每次从堆字段/数组读到引用时，解析 forwarded 对象，必要时让 mutator 参与疏散
2. **SATB pre-barrier**：并发标记期间写字段前，把被覆盖的旧引用入队，保证 SATB 快照语义
3. **Card post-barrier（分代模式）**：old 页字段写入 young 引用时把 card 标脏，供 remembered set 扫描

旧资料里的「Shenandoah 疏散写屏障（evacuation write barrier）」在 JDK 25 的 `shenandoahBarrierSet.inline.hpp` 和 x86 汇编实现中已经不存在：store 路径只做 SATB pre-barrier、真正写入、card post-barrier。并发疏散期间「不允许从 from-region 对象字段读/写旧值」靠的是 **LRB 把每次读到的引用都解析到 to-region**，以及暂停阶段对根集的更新，而不是写屏障。

## Mental Model

Shenandoah 屏障按五层来记：

| 层 | 关键函数 / 标志 | 要回答的问题 | 对应章节 |
| :-- | :-- | :-- | :-- |
| 路径层 | `oop_load`、`oop_store`、`oop_cmpxchg` | 读、写、原子操作分别经过哪些屏障？ | Barrier Map |
| 读层 | LRB、`gc_state`、`in_cset_fast_test`、`load_addr` | 读引用时如何解析 forwarded、何时触发疏散、何时自愈回写？ | Load Reference Barrier |
| 写前层 | `satb_barrier`、`ShenandoahSATBBarrier`、`is_concurrent_mark_in_progress` | 写字段前如何保存被覆盖的旧值？哪些装饰器要排除？ | SATB Pre-Barrier |
| 写后层 | `write_ref_field_post`、`ShenandoahCardBarrier` | 分代模式如何记录 old→young 引用？三道过滤顺序是什么？ | Card Post-Barrier |
| 原子层 | `oop_cmpxchg`、`oop_xchg`、`satb_enqueue` | 原子写如何比较 forwarded 对象并保留旧值？ | CAS / Atomic Write Barriers |

一句话：**读路径靠 LRB 解转发并自愈，写路径靠 SATB 保快照、分代再靠 card 记跨代引用，原子路径把旧值先解析再入 SATB 队列**。

![Shenandoah 屏障地图](./img/shenandoah-barriers-map-sketch.svg)

<p style="text-align: center;">图 1. Shenandoah 屏障地图：读法为看上方读、写、原子三条路径各经过哪些屏障，再看下方为什么 JDK 25 不再需要单独的疏散写屏障。</p>

## Load Reference Barrier

x86 的 LRB 汇编入口先检查线程本地的 `gc_state`，绝大多数时间 GC 没有转发对象，直接跳过：

```cpp
void ShenandoahBarrierSetAssembler::load_reference_barrier(MacroAssembler* masm,
                                                           Register dst, Address src,
                                                           DecoratorSet decorators) {
  assert(ShenandoahLoadRefBarrier, "Should be enabled");
  ...
  Label heap_stable, not_cset;

  __ block_comment("load_reference_barrier { ");

  // Check if GC is active
  Register thread = r15_thread;

  Address gc_state(thread, in_bytes(ShenandoahThreadLocalData::gc_state_offset()));
  int flags = ShenandoahHeap::HAS_FORWARDED;
  if (!is_strong) {
    flags |= ShenandoahHeap::WEAK_ROOTS;
  }
  __ testb(gc_state, flags);
  __ jcc(Assembler::zero, heap_stable);
  ...
  __ super_call_VM_leaf(target, c_rarg0, c_rarg1);
  ...
  __ bind(heap_stable);
}
```

快路径先是一条 `testb` + 条件跳转：`HAS_FORWARDED` 没置位就直接使用加载值。strong 引用还有第二道短路检查——`in_cset_fast_test` 判断对象是否落在 CSet，不在 CSet 就跳到 `not_cset` 同样直接返回。只有 flags 命中且对象在 CSet 时才进入慢路径，按引用强度调用 `ShenandoahRuntime::load_reference_barrier_strong/weak/phantom`；C++ 逻辑对应 `ShenandoahBarrierSet::load_reference_barrier`（见 [BrooksPointer](/docs/CS/Java/JDK/JVM/GC/Shenandoah/BrooksPointer.md)）。

`oop_load` 在 LRB 之后还调用 `keep_alive_if_weak`：对弱引用/软引用在并发标记期间把对象加入 SATB 队列，防止它在标记还没完成时被提前回收：

```cpp
template <typename T>
inline oop ShenandoahBarrierSet::oop_load(DecoratorSet decorators, T* addr) {
  oop value = RawAccess<>::oop_load(addr);
  value = load_reference_barrier(decorators, value, addr);
  keep_alive_if_weak(decorators, value);
  return value;
}
```

带 `load_addr` 的重载还有一个副作用：当发现 `fwd != obj` 时，会原子地把根字段/对象字段从旧对象更新为 forwardee。因此「读」既是解析也是自愈，下一次读同一字段就能直接得到新地址。

![LRB 快慢路径与自愈回写](./img/shenandoah-barriers-lrb-sketch.svg)

<p style="text-align: center;">图 2. LRB 快慢路径与自愈回写：读法为上方看 `gc_state` 标志与 CSet 快速测试两道短路检查，再看下方 C++ 慢路径如何解析 forwarded、触发疏散并回写字段。</p>

## SATB Pre-Barrier

并发标记开始时，SATB（Snapshot-At-The-Beginning）要求「标记开始那一刻还活着的对象都保持可达」。如果 mutator 在标记期间把某个字段从旧值 A 改成 B，A 可能从对象图中消失，但它在快照里是活的。pre-barrier 的做法是在写之前把旧值 A 入队：

```cpp
template <DecoratorSet decorators, typename T>
inline void ShenandoahBarrierSet::satb_barrier(T *field) {
  // Uninitialized and no-keepalive stores do not need barrier.
  if (HasDecorator<decorators, IS_DEST_UNINITIALIZED>::value ||
      HasDecorator<decorators, AS_NO_KEEPALIVE>::value) {
    return;
  }

  // Stores to weak/phantom require no barrier. The original references would
  // have been enqueued in the SATB buffer by the load barrier if they were needed.
  if (HasDecorator<decorators, ON_WEAK_OOP_REF>::value ||
      HasDecorator<decorators, ON_PHANTOM_OOP_REF>::value) {
    return;
  }

  if (ShenandoahSATBBarrier && _heap->is_concurrent_mark_in_progress()) {
    T heap_oop = RawAccess<>::oop_load(field);
    if (!CompressedOops::is_null(heap_oop)) {
      enqueue(CompressedOops::decode(heap_oop));
    }
  }
}
```

`enqueue` 先做一次 `requires_marking` 过滤再进线程本地 SATB 队列：

```cpp
inline void ShenandoahBarrierSet::enqueue(oop obj) {
  assert(obj != nullptr, "checked by caller");
  assert(_satb_mark_queue_set.is_active(), "only get here when SATB active");

  if (!_heap->requires_marking(obj)) return;

  SATBMarkQueue& queue = ShenandoahThreadLocalData::satb_mark_queue(Thread::current());
  _satb_mark_queue_set.enqueue_known_active(queue, obj);
}
```

几个边界情况在设计上被刻意排除：

- `IS_DEST_UNINITIALIZED`（刚分配对象的字段初始化）与 `AS_NO_KEEPALIVE` 不需要保留旧值
- 写弱引用/虚引用字段不需要 SATB pre-barrier：旧值如果本就不可达，不能因为写屏障让它复活
- 只有 `is_concurrent_mark_in_progress()` 为真时才真正读取旧值并入队；其他阶段 `ShenandoahSATBBarrier` 的标志位可被动态关闭，快路径直接绕过

![SATB pre-barrier 的判定链](./img/shenandoah-barriers-satb-sketch.svg)

<p style="text-align: center;">图 3. SATB pre-barrier 的判定链：读法为沿上方三个判定看装饰器过滤、并发标记阶段判断与旧值读取，再看 `enqueue` 如何用 `requires_marking` 过滤后进入线程本地队列。</p>

## Card Post-Barrier (Generational)

分代模式（`ShenandoahGCMode=generational`）下，old 对象指向 young 对象的引用必须记录到卡表，这样 young GC 能扫描 old 指向 young 的引用。`ShenandoahBarrierSet::write_ref_field_post` 实现了这个后屏障：

```cpp
template <DecoratorSet decorators, typename T>
inline void ShenandoahBarrierSet::write_ref_field_post(T* field) {
  assert(ShenandoahCardBarrier, "Should have been checked by caller");
  if (_heap->is_in_young(field)) {
    // Young field stores do not require card mark.
    return;
  }
  T heap_oop = RawAccess<>::oop_load(field);
  if (CompressedOops::is_null(heap_oop)) {
    // Null reference store do not require card mark.
    return;
  }
  oop obj = CompressedOops::decode_not_null(heap_oop);
  if (!_heap->is_in_young(obj)) {
    // Not an old->young reference store.
    return;
  }
  volatile CardTable::CardValue* byte = card_table()->byte_for(field);
  *byte = CardTable::dirty_card_val();
}
```

过滤顺序是：字段在 young 页 → 不用记；新值是 null → 不用记；新值不在 young → 不是 old→young 引用，不用记；三者都通过才把对应 card 置为 dirty。

真正写入路径由 `oop_store_in_heap` 串起来：`oop_store_common` 先调 `satb_barrier` 再 `Raw::oop_store`，之后才是 `ShenandoahCardBarrier` 的 `write_ref_field_post`：

```cpp
template <DecoratorSet decorators, typename BarrierSetT>
template <typename T>
inline void ShenandoahBarrierSet::AccessBarrier<decorators, BarrierSetT>::oop_store_in_heap(T* addr, oop value) {
  shenandoah_assert_not_in_cset_loc_except(addr, ShenandoahHeap::heap()->cancelled_gc());
  shenandoah_assert_not_forwarded_except(addr, value, value == nullptr || ShenandoahHeap::heap()->cancelled_gc() || !ShenandoahHeap::heap()->is_concurrent_mark_in_progress());

  oop_store_common(addr, value);
  if (ShenandoahCardBarrier) {
    ShenandoahBarrierSet* bs = ShenandoahBarrierSet::barrier_set();
    bs->write_ref_field_post<decorators>(addr);
  }
}
```

对应到 x86 汇编，`store_at` 的注释把三段顺序写得很清楚：

```cpp
// 2: pre-barrier: SATB needs the previous value
if (ShenandoahBarrierSet::need_satb_barrier(decorators, type)) {
  satb_barrier(masm, tmp1 /* obj */, tmp2 /* pre_val */, tmp3 /* tmp */);
}

// Store!
BarrierSetAssembler::store_at(masm, decorators, type, Address(tmp1, 0), val, noreg, noreg, noreg);

// 3: post-barrier: card barrier needs store address
bool storing_non_null = (val != noreg);
if (ShenandoahBarrierSet::need_card_barrier(decorators, type) && storing_non_null) {
  card_barrier(masm, tmp1);
}
```

![写路径三段顺序与 Card 后屏障过滤](./img/shenandoah-barriers-store-card-sketch.svg)

<p style="text-align: center;">图 4. 写路径三段顺序与 Card 后屏障过滤：读法为上方看 SATB pre-barrier、Raw store、card post-barrier 的先后顺序，再看下方四道过滤如何只让 old→young 写入把 card 标脏。</p>

## CAS / Atomic Write Barriers

原子写（CAS、xchg）在 JDK 25 里的处理原则是「先解析旧值、再 SATB 入队」：

```cpp
template <DecoratorSet decorators, typename T>
inline oop ShenandoahBarrierSet::oop_cmpxchg(DecoratorSet decorators, T* addr, oop compare_value, oop new_value) {
  oop res;
  oop expected = compare_value;
  do {
    compare_value = expected;
    res = RawAccess<>::oop_atomic_cmpxchg(addr, compare_value, new_value);
    expected = res;
  } while ((compare_value != expected) && (resolve_forwarded(compare_value) == resolve_forwarded(expected)));

  res = load_reference_barrier(decorators, res, static_cast<T*>(nullptr));
  satb_enqueue(res);
  return res;
}
```

CAS 循环在比较时用 `resolve_forwarded` 处理「compare_value 是旧对象、字段里已经是 forwardee」的假失败；返回前把结果经 LRB 解析、`satb_enqueue` 保留旧值。这也是并发疏散期间 CAS 不会误判的关键。

`oop_xchg` 的处理同构，但没有比较循环：`RawAccess<>::oop_atomic_xchg(addr, new_value)` 返回 previous，随后 `load_reference_barrier` 解析、`satb_enqueue(previous)` 入队。堆内的 `oop_atomic_cmpxchg_in_heap` / `oop_atomic_xchg_in_heap` 在操作成功且结果非 null 时，还会调用 `write_ref_field_post` 补上分代卡表后屏障。

![原子写屏障与屏障总结](./img/shenandoah-barriers-atomic-summary-sketch.svg)

<p style="text-align: center;">图 5. 原子写屏障与屏障总结：读法为沿上方四步看 CAS 如何用 resolve_forwarded 比较、LRB 解析旧值并 satb_enqueue，再看下方四类屏障的快路径与慢路径对照。</p>

## Barrier Summary

| 屏障 | 触发时机 | 快路径 | 慢路径/动作 |
| --- | --- | --- | --- |
| LRB | 堆引用读取 | `testb(gc_state, HAS_FORWARDED)` 为 0 | 解析 forwarded；CSet 内未转发且正在疏散 → `evacuate_object`；回写字段 |
| SATB | 引用写入之前 | `is_concurrent_mark_in_progress` / 标志位为假 | 读旧值 → `requires_marking` 过滤 → 入 SATB 队列 |
| Card | 引用写入之后（分代模式） | 字段 young / 新值 null / 新值 old | old→young 时把卡表字节置 dirty |
| CAS/xchg | 原子写引用 | 同上 | 重试比较 + LRB 解析 + `satb_enqueue` |

## Comparison with ZGC Barrier System

| 能力 | Shenandoah（JDK 25） | ZGC（JDK 25） |
| --- | --- | --- |
| 读屏障 | LRB 检查 `gc_state` + forwarded | load-good 掩码 + remap/relocate + self-heal |
| 标记 | SATB 标记 + 写前屏障 | load barrier + 染色指针辅助标记（分代另有 store barrier 记跨代） |
| 转发 | 对象 mark word 存 forwardee | 染色指针 + 转发表/自愈 |
| 分代 RSet | card table + 并发 RSet 扫描 | store barrier 字段级 remember + 位图式 remembered set |
| 疏散写屏障 | 无（靠 LRB 按需解析/疏散） | 无（靠 load barrier + 转发机制） |

## Links

- [Shenandoah 枢纽页与知识地图](/docs/CS/Java/JDK/JVM/GC/Shenandoah.md)
- [Shenandoah Brooks Pointer](/docs/CS/Java/JDK/JVM/GC/Shenandoah/BrooksPointer.md)
- [Shenandoah Concurrent Marking](/docs/CS/Java/JDK/JVM/GC/Shenandoah/ConcurrentMarking.md)
- [Shenandoah Evacuation](/docs/CS/Java/JDK/JVM/GC/Shenandoah/Evacuation.md)
- [Card Table](/docs/CS/Java/JDK/JVM/GC/CardTable.md)

## References

1. [Shenandoah source: shenandoahBarrierSet.inline.hpp](https://github.com/openjdk/jdk/blob/jdk-25.0.5-ga/src/hotspot/share/gc/shenandoah/shenandoahBarrierSet.inline.hpp)
2. [Shenandoah source: shenandoahBarrierSetAssembler_x86.cpp](https://github.com/openjdk/jdk/blob/jdk-25.0.5-ga/src/hotspot/cpu/x86/gc/shenandoah/shenandoahBarrierSetAssembler_x86.cpp)
3. [Shenandoah source: shenandoahForwarding.inline.hpp](https://github.com/openjdk/jdk/blob/jdk-25.0.5-ga/src/hotspot/share/gc/shenandoah/shenandoahForwarding.inline.hpp)
4. [JEP 521: Generational Shenandoah](https://openjdk.org/jeps/521)
5. [Shenandoah GC in JDK 13, Part I: Load Reference Barriers](https://rkennke.wordpress.com/2019/05/15/shenandoah-gc-in-jdk13-part-i-load-reference-barriers/)