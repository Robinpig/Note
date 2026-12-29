## Introduction

ZGC 的屏障不是一个「读屏障」，而是一组按位段分工的屏障：**load barrier 负责把指针恢复到可安全解引用状态（remap / relocate + self-heal），store barrier 负责标记新值与登记 remembered set，mark barrier 负责沿对象图推进标记**。所有屏障都建立在 `ZBarrier::barrier` 这个统一模板上：先走 fast path，失败后计算 good 地址、执行 slow path、最后用 CAS 自愈字段。

对 JDK 25 的分代 ZGC 来说，最关键的一点是：**load barrier 不再承担标记职责**。它只检查 `RRRR`（remapped 位），把指向上一轮或已搬迁页的指针修成当前地址；标记职责被移到了 store barrier 和 mark barrier。

## The Unified Barrier Template

所有屏障最终都落到同一个内联模板 `ZBarrier::barrier`：

```cpp
template <typename ZBarrierSlowPath>
inline zaddress ZBarrier::barrier(ZBarrierFastPath fast_path, ZBarrierSlowPath slow_path, ZBarrierColor color, volatile zpointer* p, zpointer o, bool allow_null) {
  z_verify_safepoints_are_blocked();

  // Fast path
  if (fast_path(o)) {
    return ZPointer::uncolor(o);
  }

  // Make load good
  const zaddress load_good_addr = make_load_good(o);

  // Slow path
  const zaddress good_addr = slow_path(load_good_addr);

  // Self heal
  if (p != nullptr) {
    // Color
    const zpointer good_ptr = color(good_addr, o);

    assert(!is_null(good_ptr), "Always block raw null");

    self_heal(fast_path, p, o, good_ptr, allow_null);
  }

  return good_addr;
}
```

它把一次屏障操作拆成四步：

1. **fast_path 检查**：例如 load barrier 用 `is_load_good_or_null_fast_path`，只测 bad mask 是否为零
2. **`make_load_good`**：把坏颜色指针解析成安全地址，load 场景下会进入 `relocate_or_remap`
3. **slow_path**：不同屏障注入不同动作（load barrier 是空操作，mark/store 才真正做标记或登记）
4. **`self_heal`**：当字段位置 `p` 非空时，把好指针用 CAS 写回字段，下一次访问直接走 fast path

## Load Barrier

JDK 25 的普通 load barrier 入口非常短：

```cpp
inline zaddress ZBarrier::load_barrier_on_oop_field_preloaded(volatile zpointer* p, zpointer o) {
  auto slow_path = [](zaddress addr) -> zaddress {
    return addr;
  };

  return barrier(is_load_good_or_null_fast_path, slow_path, color_load_good, p, o);
}
```

slow_path 是恒等函数，真正的修复发生在 `make_load_good`：

```cpp
inline zaddress ZBarrier::make_load_good(zpointer o) {
  if (is_null_any(o)) {
    return zaddress::null;
  }

  if (ZPointer::is_load_good_or_null(o)) {
    return ZPointer::uncolor(o);
  }

  return relocate_or_remap(ZPointer::uncolor_unsafe(o), remap_generation(o));
}
```

这三行体现了两件事：

- **load-good 的指针直接 `uncolor`**：剥掉低位元数据得到裸地址，不做任何对象图工作
- **load-bad 的指针交给 `relocate_or_remap`**：它先由 `remap_generation(o)` 判断这个旧指针属于 young 还是 old，再在对应代的 forwarding 表里找新地址；找不到就按 remap 处理

`remap_generation` 之所以复杂，是因为一个坏指针可能同时不满足 young-good 和 old-good（「double remap bad」）。源码注释把这个判断过程比作要系好安全带：

```cpp
inline ZGeneration* ZBarrier::remap_generation(zpointer ptr) {
  assert(!ZPointer::is_load_good(ptr), "no need to remap load-good pointer");

  if (ZPointer::is_old_load_good(ptr)) {
    return ZGeneration::young();
  }

  if (ZPointer::is_young_load_good(ptr)) {
    return ZGeneration::old();
  }

  // Double remap bad - the pointer is neither old load good nor
  // young load good.
  ...
  const uintptr_t remembered_bits = untype(ptr) & ZPointerRememberedMask;
  const bool old_to_old_ptr = remembered_bits == ZPointerRememberedMask;

  if (old_to_old_ptr) {
    return ZGeneration::old();
  }

  const zaddress_unsafe addr = ZPointer::uncolor_unsafe(ptr);
  if (ZGeneration::young()->forwarding(addr) != nullptr) {
    assert(ZGeneration::old()->forwarding(addr) == nullptr, "Mutually exclusive");
    return ZGeneration::young();
  } else {
    return ZGeneration::old();
  }
}
```

注意前两个分支的「反向」结果：**old-load-good 说明它没跟上 young 的 remap，需要 young 来修；young-load-good 同理需要 old**。两个都不满足时，先看 remembered 位（old→old 指针直接归 old），否则查 young 的 forwarding 表，命中就归 young，不命中就归 old。

## Self-Healing

`self_heal` 的源码比概念图更直接：它不断 CAS，把一个「不满足 fast_path」的旧彩色指针替换为 `heal_ptr`，直到成功或发现别的线程已经修好：

```cpp
inline void ZBarrier::self_heal(ZBarrierFastPath fast_path, volatile zpointer* p, zpointer ptr, zpointer heal_ptr, bool allow_null) {
  if (!allow_null && is_null_assert_load_good(heal_ptr) && !is_null_any(ptr)) {
    // Never heal with null since it interacts badly with reference processing.
    // A mutator clearing an oop would be similar to calling Reference.clear(),
    // which would make the reference non-discoverable or silently dropped
    // by the reference processor.
    return;
  }

  assert_is_valid(ptr);
  assert_is_valid(heal_ptr);
  assert(!fast_path(ptr), "Invalid self heal");
  assert(fast_path(heal_ptr), "Invalid self heal");

  assert(ZPointer::is_remapped(heal_ptr), "invariant");

  for (;;) {
    if (ptr == zpointer::null) {
      assert(!ZVerifyOops || !ZHeap::heap()->is_in(uintptr_t(p)) || !ZHeap::heap()->is_old(p), "No raw null in old");
    }

    assert_transition_monotonicity(ptr, heal_ptr);

    // Heal
    const zpointer prev_ptr = Atomic::cmpxchg(p, ptr, heal_ptr, memory_order_relaxed);
    if (prev_ptr == ptr) {
      // Success
      return;
    }

    if (fast_path(prev_ptr)) {
      // Must not self heal
      return;
    }

    // The oop location was healed by another barrier, but still needs upgrading.
    // Re-apply healing to make sure the oop is not left with weaker (remapped or
    // finalizable) metadata bits than what this barrier tried to apply.
    ptr = prev_ptr;
  }
}
```

几个实现细节：

- CAS 失败后不是简单重试同一个 `heal_ptr`，而是把 `ptr` 更新为 `prev_ptr`，再让循环重新判断；如果别人已经把指针修成 load-good，直接返回
- 不允许用 null 自愈普通字段：`Reference.clear()` 这类操作涉及引用处理器语义，不能让屏障偷偷把字段清空
- `assert_transition_monotonicity` 在断言构建下检查 good 位只能从坏变好、不能降级，这是并发下自愈正确性的核心不变量

## Why the Fast Path Uses One Shift

`zBarrier.hpp` 注释里特意解释了 nmethod 快路径的设计：

```cpp
// A pointer is safe to expose if it does not have any load-bad bits set in its
// metadata bits. In the C++ code and non-nmethod generated code, that is checked
// by testing the pointer value against a load-bad mask, checking that no bad bit
// is set, followed by a shift, removing the metadata bits if they were good.
// However, for nmethod code, the test + shift sequence is optimized in such
// a way that the shift both tests if the pointer is exposable or not, and removes
// the metadata bits, with the same instruction.
```

它假设「绝大多数被加载的引用都是 load-good 或 null」，于是用一次右移同时完成「剥元数据」和「检测是否坏」：右移后为 0 置零标志（ZF），否则看被移出的最后一位是否为 1（CF），只有二者都不满足才进慢路径。代价是：

1. 全 GC 阶段最多只能有 **4 种** good pattern（shift 值只能相差 3 以内，否则会移掉坏指针的有效低 0 位）
2. 每种 good pattern **只能有一个位为 1**

这正是「为什么非重定位工作要挪到 store barrier」的底层原因：如果 load barrier 还要负责标记，就会产生更多「部分好」位组合，破坏单移位的判定。

## Store Barrier and Mark Barrier

store barrier 的结构与 load barrier 对称，但 fast path 检查的是 `is_store_good_fast_path`，slow path 是 `heap_store_slow_path`：

```cpp
inline void ZBarrier::store_barrier_on_heap_oop_field(volatile zpointer* p, bool heal) {
  const zpointer prev = load_atomic(p);

  auto slow_path = [=](zaddress addr) -> zaddress {
    return ZBarrier::heap_store_slow_path(p, addr, prev, heal);
  };

  if (heal) {
    barrier(is_store_good_fast_path, slow_path, color_store_good, p, prev);
  } else {
    barrier(is_store_good_or_null_fast_path, slow_path, color_store_good, nullptr, prev);
  }
}
```

`heap_store_slow_path` 把工作交给 store barrier buffer 或直接执行 `mark_and_remember`：

```cpp
zaddress ZBarrier::heap_store_slow_path(volatile zpointer* p, zaddress addr, zpointer prev, bool heal) {
  ZStoreBarrierBuffer* buffer = ZStoreBarrierBuffer::buffer_for_store(heal);

  if (buffer != nullptr) {
    // Buffer store barriers whenever possible
    buffer->add(p, prev);
  } else {
    mark_and_remember(p, addr);
  }

  return addr;
}
```

而 `mark_and_remember` 做两件事：

```cpp
inline void ZBarrier::mark_and_remember(volatile zpointer* p, zaddress addr) {
  if (!is_null(addr)) {
    mark<ZMark::DontResurrect, ZMark::AnyThread, ZMark::Follow, ZMark::Strong>(addr);
  }
  remember(p);
}

inline void ZBarrier::remember(volatile zpointer* p) {
  if (ZHeap::heap()->is_old(p)) {
    ZGeneration::young()->remember(p);
  }
}
```

`remember` 里的 `is_old(p)` 判断的是**字段所在的页**是不是 old：只有 old→young 的引用才需要写入 remembered set；young 内的引用交给 young GC 自己扫描。

mark barrier 则服务 GC 线程自己的对象图遍历，例如：

```cpp
inline void ZBarrier::mark_barrier_on_old_oop_field(volatile zpointer* p, bool finalizable) {
  assert(ZHeap::heap()->is_old(p), "Should be from old");
  const zpointer o = load_atomic(p);

  if (finalizable) {
    barrier(is_finalizable_good_fast_path, mark_finalizable_from_old_slow_path, color_finalizable_good, p, o);
  } else {
    barrier(is_mark_good_fast_path, mark_from_old_slow_path, color_mark_good, p, o);
  }
}
```

## Barrier Responsibilities

| Barrier | 触发位置 | Fast path 检查 | Slow path / 失败后做什么 |
| --- | --- | --- | --- |
| **Load** | 从堆字段/数组「读」引用 | `RRRR` 是否 load-good | `relocate_or_remap` + CAS self-heal |
| **Store** | 向堆字段/数组「写」引用 | `store-good`（load + mark + remembered） | 标记新值 + 若字段在 old 页则 `remember(p)` |
| **Mark** | GC/标记线程遍历对象字段 | `mark-good` / `finalizable-good` | 沿引用继续标记（带 follow） |
| **RemSet** | young GC 扫描 old→young 字段 | `mark-young-good` | 把 young 对象加入标记队列 |

![ZGC load barrier 与 store barrier 的快慢路径](./img/zgc-barrier-flow-sketch.svg)

<p style="text-align: center;">图 1. ZGC load barrier 与 store barrier 的快慢路径：读路径检查 load-good，坏指针经 relocate_or_remap 修复后 CAS 自愈；写路径检查 store-good，慢路径把新值标记并登记 remembered set</p>

## Slow Path Frequency

慢路径触发频率决定了 ZGC 的实际开销：

- **load barrier**：在两次回收之间，绝大多数指针 load-good，快路径就是一次移位 + 一次条件跳转；重定位/remap 开始后，被移动页里的指针首次被读时会触发自愈，之后同一字段不会再触发
- **store barrier**：写屏障慢路径遵循 act-once 语义——同一字段同一轮 young 标记周期内登记一次后，`rr` 位让它后续走快路径；老对象大量写入新对象时是主要开销来源
- **标记/重定位结束**：当指针都已 remap 且已标记，屏障快路径几乎 100% 通过；不会像 SATB 写屏障那样在整个并发标记期间持续缓冲旧值

## Links

- [ZGC 枢纽页与知识地图](/docs/CS/Java/JDK/JVM/GC/ZGC.md)
- [ZGC Colored Pointers](/docs/CS/Java/JDK/JVM/GC/ZGC/ColoredPointers.md)
- [ZGC Generational](/docs/CS/Java/JDK/JVM/GC/ZGC/Generational.md)
- [Shenandoah Barriers](/docs/CS/Java/JDK/JVM/GC/Shenandoah/Barriers.md)
- [Shenandoah Brooks Pointer](/docs/CS/Java/JDK/JVM/GC/Shenandoah/BrooksPointer.md)

## References

1. [ZGC source: zBarrier.hpp](https://github.com/openjdk/jdk/blob/jdk-25.0.5-ga/src/hotspot/share/gc/z/zBarrier.hpp)
2. [ZGC source: zBarrier.inline.hpp](https://github.com/openjdk/jdk/blob/jdk-25.0.5-ga/src/hotspot/share/gc/z/zBarrier.inline.hpp)
3. [ZGC source: zBarrier.cpp](https://github.com/openjdk/jdk/blob/jdk-25.0.5-ga/src/hotspot/share/gc/z/zBarrier.cpp)
4. [JEP 439: Generational ZGC](https://openjdk.org/jeps/439)
5. [Deep Dive into ZGC](https://dl.acm.org/doi/pdf/10.1145/3538532)
6. [Baker: List Processing in Real Time on a Serial Computer](https://dl.acm.org/doi/10.1145/360625.360631)