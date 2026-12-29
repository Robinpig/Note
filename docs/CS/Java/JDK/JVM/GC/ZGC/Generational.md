## Introduction

JDK 25 的 ZGC 只有**分代模式**：JDK 21 以 `-XX:+ZGenerational` 引入（[JEP 439](https://openjdk.org/jeps/439)），JDK 23 起成为默认（[JEP 474](https://openjdk.org/jeps/474)），JDK 25 移除非分代模式（[JEP 490](https://openjdk.org/jeps/490)）。源码中不再有 `ZGenerational` 参数，`-XX:+UseZGC` 就是分代 ZGC。

分代的动机很直接：非分代 ZGC 每次回收都要遍历整个堆，堆里大量「朝生夕死」的对象会带来两项固定成本——**并发标记的 CPU 开销**和**回收跟不上分配速率时的 allocation stall 风险**。把新对象放进 young generation、让 young 更频繁地单独回收，可以显著降低每次回收需要扫描的对象数。

但分代 ZGC 不是照搬 G1 的「young / old 两个隔离区」，而是做了三项属于自己的改造：

1. **年龄是一条 17 级的阶梯**（`eden`、`survivor1..15`、`old`），页在 young 内逐级晋升，而不是非生即老
2. **负载都在并发阶段**：young / old 的标记与重定位仍然是并发的，暂停只做根集与阶段切换
3. **屏障按位段分工**：load barrier 只管 remap / relocate，标记交给 store barrier 与 mark barrier

## Enabling and Flags

```shell
# JDK 25：直接启用分代 ZGC（没有 -XX:+ZGenerational 了）
java -XX:+UseZGC ...

# 常用可调参数
java -XX:+UseZGC -XX:ZCollectionIntervalMinor=5 -XX:ZCollectionIntervalMajor=60 ...
```

JDK 25 中与分代相关的产品参数（来自 `z_globals.hpp`）：

| 参数 | 默认 | 含义 |
| --- | --- | --- |
| `ZCollectionIntervalMinor` | -1 | minor GC 的固定时间间隔（秒），≤0 表示关闭 timer 规则 |
| `ZCollectionIntervalMajor` | -1 | major GC 的固定时间间隔（秒） |
| `ZCollectionInterval` | 0 | 兼容旧参数的别名，非默认时映射到 `ZCollectionIntervalMajor` |
| `ZCollectionIntervalOnly` | false | 只用 timer 规则，不走分配速率/高水位启发式 |
| `ZTenuringThreshold` | -1 | 固定晋升阈值（0..`ZPageAgeMax`），-1 表示动态计算 |
| `ZYoungCompactionLimit` | 25.0 | young 重定位集的碎片率阈值（百分比），区别于 old 的 `ZFragmentationLimit` |

## Design Overview

### Two Drivers

分代 ZGC 有两个驱动线程：

- **`ZDriverMinor`**：只回收 young generation
- **`ZDriverMajor`**：先回收 young（preclean 或 partial roots），再并发回收 old generation

`ZDriverMajor::collect_young` 会按 GC cause 选择 young 收集类型：

```cpp
void ZDriverMajor::collect_young(const ZDriverRequest& request) {
  ZGCIdMajor major_id(gc_id(), 'Y');
  if (should_preclean_young(request.cause())) {
    // Collect young generation and promote everything to old generation
    ZGeneration::young()->collect(ZYoungType::major_full_preclean, &_gc_timer);

    abortpoint();

    // Collect young generation and gather roots pointing into old generation
    ZGeneration::young()->collect(ZYoungType::major_full_roots, &_gc_timer);
  } else {
    // Collect young generation and gather roots pointing into old generation
    ZGeneration::young()->collect(ZYoungType::major_partial_roots, &_gc_timer);
  }

  abortpoint();

  // Handle allocations waiting for a young collection
  handle_alloc_stalling_for_young();
}
```

`should_preclean_young` 在 `System.gc()`、heap dump、JVMTI force GC、allocation stall 等 cause 下返回 true——这时先把 young 全部晋升到 old，再完整回收 old。普通的定时/分配速率触发的 major GC 走 `major_partial_roots`，不需要把 young 清空。

### Age Ladder

`ZPageAge` 定义了一条从 eden 到 old 的年龄链：

```cpp
enum class ZPageAge : uint8_t {
  eden,
  survivor1,
  survivor2,
  survivor3,
  survivor4,
  survivor5,
  survivor6,
  survivor7,
  survivor8,
  survivor9,
  survivor10,
  survivor11,
  survivor12,
  survivor13,
  survivor14,
  survivor15,
  old
};

constexpr uint ZPageAgeMax = static_cast<uint>(ZPageAge::old);
```

逻辑上仍然只有 **young / old 两代**：`ZPage::reset(age)` 里只有 `age == ZPageAge::old` 才把 `_generation_id` 设为 `ZGenerationId::old`，其余年龄都属于 young。

```cpp
ZPage* ZPage::reset(ZPageAge age) {
  _age = age;

  _generation_id = age == ZPageAge::old
      ? ZGenerationId::old
      : ZGenerationId::young;

  reset_seqnum();

  return this;
}
```

年龄的推进发生在重定位选择阶段。`ZRelocate::compute_to_age` 决定一个从 `from_age` 搬出的对象要落到哪个年龄：

```cpp
ZPageAge ZRelocate::compute_to_age(ZPageAge from_age) {
  if (from_age == ZPageAge::old) {
    return ZPageAge::old;
  }

  const uint age = static_cast<uint>(from_age);
  if (age >= ZGeneration::young()->tenuring_threshold()) {
    return ZPageAge::old;
  }

  return static_cast<ZPageAge>(age + 1);
}
```

超过 tenuring 阈值的页会被「晋升」：`ZPage::clone_for_promotion()` 创建一个 `ZPageAge::old` 的新页，重定位时把存活对象拷进去；未超过阈值的页则 `reset(to_age)` 继续留在 young，年龄 +1。这解释了为什么 young 的回收成本随年龄增长而下降：**越老的页里存活对象占比越高，越接近进入 old；而回收时主要淘汰的是最年轻的 eden 页**。

### Tenuring Threshold

`ZGenerationYoung::select_tenuring_threshold` 有三种来源：

```cpp
void ZGenerationYoung::select_tenuring_threshold(ZRelocationSetSelectorStats stats, bool promote_all) {
  const char* reason = "";
  if (promote_all) {
    _tenuring_threshold = 0;
    reason = "Promote All";
  } else if (ZTenuringThreshold != -1) {
    _tenuring_threshold = static_cast<uint>(ZTenuringThreshold);
    reason = "ZTenuringThreshold";
  } else {
    _tenuring_threshold = compute_tenuring_threshold(stats);
    reason = "Computed";
  }
  log_info(gc, reloc)("Using tenuring threshold: %d (%s)", _tenuring_threshold, reason);
}
```

动态计算（`compute_tenuring_threshold`）不是拍脑袋，而是从上一轮 `ZRelocationSetSelectorStats` 的年龄分布里读四个信号：

- **young 的存活率 / 驻留比例**：young 驻留内存越大、越不「短命」，阈值越低，越倾向把对象晋升到 old
- **年龄表的衰减程度**：存活对象年龄分布越分散，说明对象确实有多次复用的参考价值，阈值可以更高
- **young 分配量 / 垃圾量之比**：GC 越跟不上分配速率，越会降低阈值、增加晋升，让 young 回收更快跑起来
- **old 驻留规模**：old 本身很小的时候，把对象晋升过去并不能减少多少 young 工作，阈值会相应抬高

最终阈值会被 clamp 到 `[lower_bound, upper_bound]`（不超过 `ZPageAgeMax`），日志中以 `Using tenuring threshold: N (Computed)` 打印，可以直接观察。

### Fragmentation Limit per Generation

重定位集的选择在 `ZGeneration::select_relocation_set` 中完成，它按代使用不同的碎片率阈值：

```cpp
static double fragmentation_limit(ZGenerationId generation) {
  if (generation == ZGenerationId::old) {
    return ZFragmentationLimit;
  } else {
    return ZYoungCompactionLimit;
  }
}

void ZGeneration::select_relocation_set(bool promote_all) {
  // Register relocatable pages with selector
  ZRelocationSetSelector selector(fragmentation_limit(_id));
  ...
}
```

old 用 `ZFragmentationLimit`（默认 5%），young 用 `ZYoungCompactionLimit`（默认 25%）。young 允许更高的碎片率，是因为 young 页大多很空，激进压缩的收益有限；old 则要求更低的碎片率，避免长期堆碎片推高内存占用。

## Barrier Division of Labor

分代 ZGC 的屏障职责已经拆成三段，详见 [LoadBarrier](/docs/CS/Java/JDK/JVM/GC/ZGC/LoadBarrier.md)：

| 屏障 | 负责的位段 | 主要工作 |
| --- | --- | --- |
| load | `RRRR`（remapped） | remap / relocate 旧指针，CAS self-heal，不标记 |
| store | `RRRR + mm/MM/FF + rr` | 标记新写入的对象；old 页字段登记 remembered set |
| mark | `RRRR + mm/MM/FF` | GC 线程沿对象图标记；处理 finalizable 引用 |
| remset | `RRRR + mm` | young GC 扫描 old→young 字段时把年轻对象加入标记队列 |

这样分工后，load barrier 的快路径只需检查一个「是否 load-good」的掩码，且 good 位图在任一阶段都只有一个 1（`zBarrier.hpp` 注释中的「moving non-relocation work to store barriers」）。

## Double-Buffered Remembered Set

old→young 引用由 remembered set 记录。`ZRemembered::FoundOld` 用**两张位图交替**的方式支持并发读写：

```cpp
ZRemembered::FoundOld::FoundOld()
    // Array initialization requires copy constructors, which CHeapBitMap
    // doesn't provide. Instantiate two instances, and populate an array
    // with pointers to the two instances.
  : _allocated_bitmap_0{ZAddressOffsetMax >> ZGranuleSizeShift, mtGC, true /* clear */},
    _allocated_bitmap_1{ZAddressOffsetMax >> ZGranuleSizeShift, mtGC, true /* clear */},
    _bitmaps{&_allocated_bitmap_0, &_allocated_bitmap_1},
    _current{0} {}

BitMap* ZRemembered::FoundOld::current_bitmap() {
  return _bitmaps[_current];
}

BitMap* ZRemembered::FoundOld::previous_bitmap() {
  return _bitmaps[_current ^ 1];
}

void ZRemembered::FoundOld::flip() {
  _current ^= 1;
}

void ZRemembered::FoundOld::clear_previous() {
  previous_bitmap()->clear_large();
}
```

位图以 **2 MB granule** 为粒度索引 old 页所在地址。一轮 young 收集消费 `previous_bitmap()` 的同时，新的标记/扫描可以往 `current_bitmap()` 写；`flip()` 翻转后清空旧的那一张即可继续下一轮，不需要停止整个回收过程。

字段级登记由 `ZBarrier::remember` 完成：

```cpp
inline void ZBarrier::remember(volatile zpointer* p) {
  if (ZHeap::heap()->is_old(p)) {
    ZGeneration::young()->remember(p);
  }
}
```

`ZRemembered::remember(volatile zpointer* p)` 再通过 `_page_table->get(p)` 找到字段所属的 old 页，调用 `page->remember(p)` 把字段地址登记进该页的 remset。相比 G1 的 card table（512 字节粗粒度），这是**字段级精确记录**；扫描时只处理真正写过的 old 字段，不会把整张卡上的 young 引用都扫一遍。

## Relocation Without Extra Heap Reservation

传统分代收集器常需要预留一块 to-space（G1 的 survivor/old 预留区），ZGC 不需要专门预留：重定位目标页来自 `ZAllocator::relocation(to_age)`，它最终向 `ZPageAllocator` 申请普通页，走的是**与 mutator 分配相同的页分配器**。

```cpp
static zaddress relocate_object_inner(ZForwarding* forwarding, zaddress from_addr, ZForwardingCursor* cursor) {
  assert(ZHeap::heap()->is_object_live(from_addr), "Should be live");

  // Allocate object
  const size_t size = ZUtils::object_size(from_addr);

  ZAllocatorForRelocation* allocator = ZAllocator::relocation(forwarding->to_age());

  const zaddress to_addr = allocator->alloc_object(size);

  if (is_null(to_addr)) {
    // Allocation failed
    return zaddress::null;
  }

  // Copy object
  ZUtils::object_copy_disjoint(from_addr, to_addr, size);
  ...
```

几个约束保证它不膨胀：

- 目标页的年龄由 `forwarding->to_age()` 决定，young 页搬到下一级年龄或 old，old 页仍搬到 old
- `ZAllocatorForRelocation::alloc_object` 带 `non_blocking` 标志，申请不到就返回 null，由重定位代码回退、本轮先不搬
- 原页在重定位完成后归还 page allocator，释放内存比申请更早发生，净堆占用不会因为「多了 to-space」而持续增长

## Large Objects

Large 对象（超过 Medium 上限）使用独占的 `ZPageType::large` 页，页大小按 2 MB 对齐。它仍然有 `ZPageAge`，也参与重定位选择，但由于一个页只有一个对象，重定位选择的粒度就是整个对象。Large 页释放时会走 `ZPageAllocator::prepare_memory_for_free` 的 `remap_and_defragment` 分支，把大块虚拟地址重新对齐整理，避免大对象反复分配导致虚拟地址碎片化。

## Full GC Semantics

JDK 25 的分代 ZGC **没有独立的 STW mark-compact Full GC**。应用调用 `System.gc()`、`-XX:+ExplicitGCInvokesConcurrent` 或触发 heap dump 时，`ZCollectedHeap::collect` 把 cause 路由给 `ZDriverMajor`，按 urgent major GC 处理：

- `should_clear_all_soft_references(cause)` 对 `_java_lang_system_gc` / `_wb_full_gc` / `_z_allocation_stall` 等 cause 返回 true，**清除所有软引用**
- `should_preclean_young(cause)` 返回 true，先做 `major_full_preclean`（young 全部晋升）再做 `major_full_roots`，最后执行 old 的并发回收
- 整个过程仍然是并发的，暂停点与普通 major GC 相同；区别只在于 young 被完整清空、old 做一次完整标记与重定位

所以排查日志时不要把 `System.gc()` 期待成 G1 那种 `Pause Full`：ZGC 看到的是 major GC 的并发阶段和 `_java_lang_system_gc` cause；如果要确认 soft reference 被清，关注 `SoftReference` 的清除与相应 GC cause 日志即可。

## Links

- [ZGC 枢纽页与知识地图](/docs/CS/Java/JDK/JVM/GC/ZGC.md)
- [ZGC Colored Pointers](/docs/CS/Java/JDK/JVM/GC/ZGC/ColoredPointers.md)
- [ZGC Load Barrier](/docs/CS/Java/JDK/JVM/GC/ZGC/LoadBarrier.md)
- [ZGC Object Allocation](/docs/CS/Java/JDK/JVM/GC/ZGC/ObjectAllocation.md)
- [ZGC Collection Cycle](/docs/CS/Java/JDK/JVM/GC/ZGC/CollectionCycle.md)
- [G1 Garbage Collector](/docs/CS/Java/JDK/JVM/GC/G1.md)

## References

1. [JEP 439: Generational ZGC](https://openjdk.org/jeps/439)
2. [JEP 474: ZGC: Generational Mode by Default](https://openjdk.org/jeps/474)
3. [JEP 490: ZGC: Remove the Non-Generational Mode](https://openjdk.org/jeps/490)
4. [ZGC source: zGeneration.cpp](https://github.com/openjdk/jdk/blob/jdk-25.0.5-ga/src/hotspot/share/gc/z/zGeneration.cpp)
5. [ZGC source: zRelocate.cpp](https://github.com/openjdk/jdk/blob/jdk-25.0.5-ga/src/hotspot/share/gc/z/zRelocate.cpp)
6. [ZGC source: zRemembered.cpp](https://github.com/openjdk/jdk/blob/jdk-25.0.5-ga/src/hotspot/share/gc/z/zRemembered.cpp)
7. [ZGC source: zPageAge.hpp](https://github.com/openjdk/jdk/blob/jdk-25.0.5-ga/src/hotspot/share/gc/z/zPageAge.hpp)