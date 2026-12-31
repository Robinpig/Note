## Introduction

Shenandoah 的疏散（evacuation）发生在 Final Mark 之后：此时 CSet 已敲定，所有存活对象都已被标记。并发疏散线程把 CSet 中仍存活的对象拷贝到 to-region，并通过 `ShenandoahForwarding::try_update_forwardee` 在原对象 mark word 中安装 forwardee。拷贝与转发完成之后，再进入独立的 **Concurrent Update Refs** 与 **Final Update Refs** 阶段修正引用。

与 G1 的疏散相比，Shenandoah 的疏散没有「STW 拷贝」这一步：mutator 继续运行，读到旧对象时由 LRB 负责解析到新副本；需要时 mutator 线程也可以调用 `evacuate_object` 亲自搬对象。JDK 25 中这套流程在基础 `ShenandoahHeap` 与分代子类 `ShenandoahGenerationalHeap` 中各有一份实现。

## Mental Model

Shenandoah 并发疏散按五层来记：

| 层 | 关键对象 / 参数 | 要回答的问题 | 对应章节 |
| :-- | :-- | :-- | :-- |
| 预算层 | `ShenandoahEvacReserve`、`ShenandoahEvacWaste`、`max_cset` | 这一轮能选多大 CSet？为什么选完还要留出疏散空间？ | CSet Selection |
| 单对象层 | `try_evacuate_object`、`evacuate_object`、`ShenandoahEvacOOMScope` | 一个对象怎么分配副本、拷贝、晋升或回退？失败时怎么处理？ | Evacuation Protocol |
| 发布层 | `ShenandoahForwarding::try_update_forwardee`、mark word、filler / `undo_allocation` | 多个线程同时搬同一个对象，谁赢？输家的副本怎么清理？ | Forwarding CAS Race |
| 引用层 | LRB、`load_reference_barrier_mutator`、Concurrent / Final Update Refs | 旧引用怎么被导向新副本？疏散完成后谁来收口？ | Mutator-Triggered Evacuation、Update References |
| 退化层 | `ShenandoahDegenPoint`、`ShenandoahDegeneratedGC`、Full GC | 并发疏散被取消时，已完成的阶段怎么续跑？何时升级 Full GC？ | Degenerated GC and Full GC |

一句话：**CSet 预算决定搬多少，单对象协议决定怎么搬，forwardee CAS 决定谁算搬成，Update Refs 决定旧地址何时消失，退化点决定中断后从哪里继续**。

## CSet Selection

CSet 选择发生在 Final Mark 结束时，由各代对应的启发式决定：

- **非分代**：`ShenandoahGarbageThreshold`（默认 25，EXPERIMENTAL）作为 Region 入选的垃圾比例参考
- **分代 young**：`shenandoahYoungHeuristics.cpp` 按 `young_generation()->get_evacuation_reserve()` 与 `ShenandoahEvacWaste` 计算 `max_cset`
- **分代 global/old**：`shenandoahGlobalHeuristics.cpp` / `shenandoahOldHeuristics.cpp` 结合 evacuation reserve、old 区域垃圾比例选择

预留空间的公式在代码里很直接：`ShenandoahEvacReserve` 控制保留多少堆用于疏散，`ShenandoahEvacWaste` 放大预留量以应对拷贝后体积膨胀。比如 `shenandoahAdaptiveHeuristics.cpp` 中：

```cpp
size_t max_cset = (size_t)((1.0 * capacity / 100 * ShenandoahEvacReserve) / ShenandoahEvacWaste);
```

CSet 太大会导致并发疏散期间没有空闲 Region 可分配，触发 `handle_alloc_failure_evac` 并退化到 STW；因此选择逻辑要在「多回收」与「留足疏散空间」之间平衡。

![CSet 选择与预留预算](./img/shenandoah-evac-cset-reserve-sketch.svg)

<p style="text-align: center;">图 1. CSet 选择与预留预算：读法为左上三套启发式入口、右上 reserve 与 waste 的公式，再看下方预算不足如何走到疏散失败与退化。</p>

## Evacuation Protocol

单个对象的疏散核心在 `ShenandoahGenerationalHeap::try_evacuate_object`（非分代版的差异只在目标代恒为 young）。它的步骤是：

1. 从 GCLAB 或共享内存分配 `size` 字节的副本空间
2. 若分配失败，按目标代处理失败：晋升失败则回退到 young 再试；彻底失败则走 evacuation OOM 协议
3. `Copy::aligned_disjoint_words` 拷贝对象内容
4. 拷贝时如果目标为 young 且处于 aging 周期，调用 `increase_object_age(copy_val, from_region->age() + 1)`
5. 发布前对 stack chunk 做 `relativize_stack_chunk`（避免转发后 mutator 通过快路径看到未处理的 stack chunk）
6. `ShenandoahForwarding::try_update_forwardee(p, copy_val)` 竞争安装转发指针
7. 成功返回副本；失败则撤销这次分配（LAB 回退指针 / 非 LAB 用 filler 覆盖），返回竞争者的 forwardee

关键源码：

```cpp
oop ShenandoahGenerationalHeap::evacuate_object(oop p, Thread* thread) {
  assert(thread == Thread::current(), "Expected thread parameter to be current thread.");
  if (ShenandoahThreadLocalData::is_oom_during_evac(thread)) {
    // This thread went through the OOM during evac protocol. It is safe to return
    // the forward pointer. It must not attempt to evacuate any other objects.
    return ShenandoahBarrierSet::resolve_forwarded(p);
  }

  assert(ShenandoahThreadLocalData::is_evac_allowed(thread), "must be enclosed in oom-evac scope");

  ShenandoahHeapRegion* r = heap_region_containing(p);
  assert(!r->is_humongous(), "never evacuate humongous objects");

  ShenandoahAffiliation target_gen = r->affiliation();
  // gc_generation() can change asynchronously and should not be used here.
  assert(active_generation() != nullptr, "Error");
  if (active_generation()->is_young() && target_gen == YOUNG_GENERATION) {
    markWord mark = p->mark();
    if (mark.is_marked()) {
      // Already forwarded.
      return ShenandoahBarrierSet::resolve_forwarded(p);
    }

    if (mark.has_displaced_mark_helper()) {
      // We don't want to deal with MT here just to ensure we read the right mark word.
      // Skip the potential promotion attempt for this one.
    } else if (age_census()->is_tenurable(r->age() + mark.age())) {
      oop result = try_evacuate_object(p, thread, r, OLD_GENERATION);
      if (result != nullptr) {
        return result;
      }
      // If we failed to promote this aged object, we'll fall through to code below and evacuate to young-gen.
    }
  }
  return try_evacuate_object(p, thread, target_gen);
}
```

这段代码同时说明了分代疏散的晋升决策：

- **先看对象年龄**：`age_census()->is_tenurable(r->age() + mark.age())` 判断 Region 年龄 + 对象在 mark word 里的年龄是否达到 tenuring 阈值
- **能晋升就尝试写 OLD**：`try_evacuate_object(..., OLD_GENERATION)`；失败则 fall through 到 young，不会因为晋升分配失败而让对象留在原地
- **不在 young 或已转发**：直接返回

`is_oom_during_evac(thread)` 是 evacuation OOM 协议的一部分：一旦线程标记为 evacuation OOM，它之后只能返回 forwardee，不能再申请内存或搬运对象，避免在内存不足时继续加剧失败。

![单对象疏散的七步协议](./img/shenandoah-evac-protocol-sketch.svg)

<p style="text-align: center;">图 2. 单对象疏散的七步协议：读法为沿左侧七步从上往下看分配、拷贝、晋升与转发，再看右侧 OOM 协议与晋升失败回退的兜底分支。</p>

## Forwarding CAS Race

转发安装的竞争用 `try_update_forwardee` 完成（详见 [BrooksPointer](/docs/CS/Java/JDK/JVM/GC/Shenandoah/BrooksPointer.md)）：

```cpp
inline oop ShenandoahForwarding::try_update_forwardee(oop obj, oop update) {
  markWord old_mark = obj->mark();
  if (old_mark.is_marked()) {
    return cast_to_oop(old_mark.clear_lock_bits().to_pointer());
  }

  markWord new_mark = markWord::encode_pointer_as_mark(update);
  markWord prev_mark = obj->cas_set_mark(new_mark, old_mark, memory_order_conservative);
  if (prev_mark == old_mark) {
    return update;
  } else {
    return cast_to_oop(prev_mark.clear_lock_bits().to_pointer());
  }
}
```

竞争失败的线程已经分配了副本，必须处理「孤儿副本」：

```cpp
if (result == copy_val) {
  ...
  return copy_val;
} else {
  // Failed to evacuate. We need to deal with the object that is left behind. Since this
  // new allocation is certainly after TAMS, it will be considered live in the next cycle.
  // But if it happens to contain references to evacuated regions, those references would
  // not get updated for this stale copy during this cycle, and we will crash while scanning
  // it the next cycle.
  if (alloc_from_lab) {
    ShenandoahThreadLocalData::gclab(thread)->undo_allocation(copy, size);
  } else {
    fill_with_object(copy, size);
  }
  ...
  return result;
}
```

注意失败路径的注释：副本分配在 TAMS 之后，下一轮标记会把它视为存活；如果它里面引用的是本轮已搬迁的旧地址，下一轮扫描就会出错。因此非 LAB 分配必须用 filler 覆盖掉它，LAB 分配则回退分配指针，保证孤儿副本不会以「看起来存活的对象」形态留在堆里。

![转发 CAS 竞争与孤儿副本清理](./img/shenandoah-evac-forwarding-race-sketch.svg)

<p style="text-align: center;">图 3. 转发 CAS 竞争与孤儿副本清理：读法为先看上方两个疏散线程同时 CAS 同一个 mark word，再看下方失败者如何按 LAB 与非 LAB 两条路径撤销孤儿副本。</p>

## Mutator-Triggered Evacuation

并发疏散阶段，mutator 从堆字段读到指向 CSet 对象的引用时，`load_reference_barrier_mutator` 会：

1. `resolve_forwarded_not_null_mutator(obj)` 检查是否已转发
2. 如果 `obj == fwd` 且 `is_evacuation_in_progress()`，说明对象还在 from-region 且未被搬走
3. 创建 `ShenandoahEvacOOMScope`，调用 `_heap->evacuate_object(obj, t)`
4. 如果拿到了新地址，再调用 `ShenandoahHeap::atomic_update_oop(fwd, load_addr, obj)` 把字段里的旧引用 CAS 成新地址

因此 mutator 不是被动等 GC 线程来搬：它读到一个还没疏散的对象时，会直接参与这次疏散。这也是为什么 JDK 25 不需要单独的疏散写屏障——**所有对旧对象的访问都必须先经过 LRB，读到引用时就已经被导向新副本**。

![mutator 触发疏散的 LRB 五步](./img/shenandoah-evac-mutator-lrb-sketch.svg)

<p style="text-align: center;">图 4. mutator 触发疏散的 LRB 五步：读法为沿左侧五步看 LRB 如何判断未转发对象、进入 EvacOOMScope 并调用 evacuate_object，再看右侧为什么要由 mutator 亲自参与疏散。</p>

## Update References

疏散完成后，堆里仍存在大量指向 from-region 旧对象的引用（线程栈、静态字段、对象字段、JNI 句柄等）。JDK 25 用两个阶段完成更新：

- **Concurrent Update Refs**：工作线程并发遍历根与对象图，把指向 CSet 的旧引用替换成 forwardee；LRB 也会在普通读路径上顺带做局部更新
- **Concurrent Update Thread Roots**：处理线程栈上的根引用
- **Final Update Refs（STW）**：VM op 暂停收尾，确保没有遗漏的根和对象字段，然后进入 Cleanup 回收 CSet Region

这与旧版「Update References 合在 Concurrent Mark 里」的描述不同：在 JDK 25 的 `ShenandoahConcurrentGC::collect` 里，`entry_evacuate()` 之后才会调用 `entry_update_refs()` 和 `vmop_entry_final_update_refs()`。

## Degenerated GC and Full GC

并发周期随时可能因为分配过快、疏散失败或外部请求而被取消（`check_cancellation_and_abort`）。此时已经完成的阶段不会白做：退化点记录在 `ShenandoahDegenPoint` 中，Degenerated GC 会从该点继续以 STW 方式完成剩余阶段：

| 退化点 | 已经完成的进度 | Degenerated 续跑内容 |
| --- | --- | --- |
| `_degenerated_roots` | Init Mark 完成 | 继续扫根、并发/STW 标记、final mark、疏散 |
| `_degenerated_mark` | 并发标记中 | 继续完成标记，进入 final mark 与疏散 |
| `_degenerated_evac` | Final Mark 完成，疏散中 | STW 完成 CSet 疏散，再做 update refs |
| `_degenerated_update_refs` | 疏散完成，更新引用中 | STW 完成 update refs 与清理 |

如果连 degenerated 方式也无法推进（比如疏散持续失败），会升级为 **Full GC**：STW 下做完整的标记-压缩，复用同一套标记与疏散代码（`upgrade_to_full`）。`ShenandoahDegeneratedGC` 的 `op_degenerated_fail` / `op_degenerated_futile` 负责处理这两种失败路径。

![Update Refs 收口与退化续跑](./img/shenandoah-evac-update-refs-degen-sketch.svg)

<p style="text-align: center;">图 5. Update Refs 收口与退化续跑：读法为沿上方四段看并发更新、线程根更新、Final Update Refs STW 与 Cleanup，再看下方四个退化点分别从哪里续跑、何时升级 Full GC。</p>

## Links

- [Shenandoah 枢纽页与知识地图](/docs/CS/Java/JDK/JVM/GC/Shenandoah.md)
- [Shenandoah Brooks Pointer](/docs/CS/Java/JDK/JVM/GC/Shenandoah/BrooksPointer.md)
- [Shenandoah Barriers](/docs/CS/Java/JDK/JVM/GC/Shenandoah/Barriers.md)
- [Shenandoah Concurrent Marking](/docs/CS/Java/JDK/JVM/GC/Shenandoah/ConcurrentMarking.md)
- [Shenandoah Generational](/docs/CS/Java/JDK/JVM/GC/Shenandoah/Generational.md)

## References

1. [Shenandoah source: shenandoahHeap.cpp](https://github.com/openjdk/jdk/blob/jdk-25.0.5-ga/src/hotspot/share/gc/shenandoah/shenandoahHeap.cpp)
2. [Shenandoah source: shenandoahGenerationalHeap.cpp](https://github.com/openjdk/jdk/blob/jdk-25.0.5-ga/src/hotspot/share/gc/shenandoah/shenandoahGenerationalHeap.cpp)
3. [Shenandoah source: shenandoahForwarding.inline.hpp](https://github.com/openjdk/jdk/blob/jdk-25.0.5-ga/src/hotspot/share/gc/shenandoah/shenandoahForwarding.inline.hpp)
4. [Shenandoah source: shenandoahConcurrentGC.cpp](https://github.com/openjdk/jdk/blob/jdk-25.0.5-ga/src/hotspot/share/gc/shenandoah/shenandoahConcurrentGC.cpp)
5. [JEP 521: Generational Shenandoah](https://openjdk.org/jeps/521)