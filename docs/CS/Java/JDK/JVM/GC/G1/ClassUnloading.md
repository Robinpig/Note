## Introduction

G1 的回收对象不止在 Java 堆里。JIT 编译产出的 **nmethod** 位于 CodeCache，其中内嵌了大量指向堆对象的 oop（字符串字面量、内联缓存、静态字段快照、去优化信息等）；这些代码里的引用同样必须被 GC 当作根处理，否则引用的对象会被误回收，或者对象移动后代码仍指向旧地址。另一方面，类元数据（`Klass`、`InstanceKlass`、`ConstantPool` 等）与 nmethod 属于可卸载的元数据，只有当装载它们的类加载器不再可达、且没有任何代码/对象引用它们时，才能在并发周期或 Full GC 中卸载。

这两件事在 G1 里通过同一套索引协作：

- **Code Root Set**：每个 `G1HeapRegionRemSet` 除了卡片集合（CardSet），还有一份 `G1CodeRootSet _code_roots`，记录“哪些 nmethod 含有指向本 Region 的 oop”。GC 扫描时只遍历被回收 Region 对应的 code root 列表，而不用全量遍历 CodeCache。
- **类卸载**：并发周期在 **Remark** 暂停中卸载类（`ClassUnloadingWithConcurrentMark=true` 时），Full GC 在 **Phase 1 标记完成之后**卸载；卸载后批量移除 CodeCache 中的 nmethod 以及各 Region 中对应的 code root 条目。

<div style="text-align: center;">

![G1 Code Root 与类卸载](./img/g1-code-roots-class-unloading-sketch.svg)

</div>

<p style="text-align: center;">图 1. G1 Code Root 与类卸载：上方是 nmethod 到目标 Region RSet 的登记关系；中间是注册/扫描入口、`G1NMethodClosure` 的三种处理模式与清理时机；下方是并发周期 Remark 中类卸载的五步流水线。</p>

## Code Root Set

### Data Structures

`G1HeapRegionRemSet` 中的 code root 集合由 `G1CodeRootSet` 表示，底层是一张 `ConcurrentHashTable<nmethod*>`，在 safepoint 之外由 `CodeCache_lock` 保护，在 safepoint 内由每个 `G1HeapRegionRemSet` 自己的锁保护：

```cpp
// src/hotspot/share/gc/g1/g1CodeRootSet.cpp（JDK 25 摘录）
class G1CodeRootSetHashTable : public CHeapObj<mtGC> {
  using HashTable = ConcurrentHashTable<G1CodeRootSetHashTableConfig, mtGC>;
  using HashTableScanTask = HashTable::ScanTask;

  // Default (log2) number of buckets; small since typically we do not expect many entries.
  static const size_t Log2DefaultNumBuckets = 2;
  static const uint BucketClaimSize = 16;

  HashTable _table;
  HashTableScanTask _table_scanner;

  size_t volatile _num_entries;
};
```

设计要点：

- **为什么不在 Region 上直接存 nmethod 数组**：一个 Region 可能被多个 nmethod 引用，也可能一个都没有；哈希表支持并发增删（编译线程注册、类卸载批量移除、GC 遍历）。
- **遍历只能在 safepoint**：`nmethods_do()` 调用 `ConcurrentHashTable::iterate_at_safepoint()`，所以 `G1HeapRegion::code_roots_do()` 只在 STW 的根扫描/收集集扫描阶段调用。
- **`G1CodeRootSet` 本身不存 Region 指针**：归属关系由容器决定——它挂在某个 `G1HeapRegionRemSet` 上，`clean(G1HeapRegion* owner)` 用 `PointsIntoHRDetectionClosure` 检查 nmethod 是否还指向该 owner Region，不再指向则移除。

### Registration and Cleanup

**登记（mutator/编译线程分配 nmethod 时）**：

```cpp
// src/hotspot/share/gc/g1/g1CollectedHeap.cpp（JDK 25 摘录）
class RegisterNMethodOopClosure: public OopClosure {
  G1CollectedHeap* _g1h;
  nmethod* _nm;
public:
  void do_oop(oop* p) {
    oop heap_oop = RawAccess<>::oop_load(p);
    if (!CompressedOops::is_null(heap_oop)) {
      oop obj = CompressedOops::decode_not_null(heap_oop);
      G1HeapRegion* hr = _g1h->heap_region_containing(obj);
      hr->add_code_root(_nm);
    }
  }
};

void G1CollectedHeap::register_nmethod(nmethod* nm) {
  RegisterNMethodOopClosure reg_cl(this, nm);
  nm->oops_do(&reg_cl);
}
```

`register_nmethod()` 遍历 nmethod 的所有 oop 槽位，把 `nm` 加到每个目标对象所在 Region 的 code root 集合。注意如果对象位于 Humongous 的 `ContinuesHumongous` Region，代码会断言失败——oops 只应登记到 `StartsHumongous` 的首 Region。

**反登记（类卸载时）**：G1 不提供逐条 `unregister_nmethod()`——该方法直接 `ShouldNotReachHere()`。所有移除都发生在类卸载后的批量阶段：`G1CollectedHeap::bulk_unregister_nmethods()` → `G1BulkUnregisterNMethodTask` 并行遍历每个 Region，调用 `hr->rem_set()->bulk_remove_code_roots()`，底层 `G1CodeRootSet::bulk_remove()` 用 `Table::bulk_remove` 清掉所有 nmethod 条目。因为类卸载前已通过 `G1ParallelCleaningTask` 处理完 nmethod，这里直接清空是安全的。

**Region 释放前**：`G1HeapRegion::hr_clear()`（释放 Region 时）调用 `_rem_set->clean_code_roots(this)`，用 `G1CodeRootSet::clean(owner)` 逐条验证存活 nmethod 是否仍指向本 Region，避免 Region 复用后残留旧 nmethod 指针导致后续 GC 扫描到无效 code root。

**Full GC 之后**：`prepare_for_mutator_after_full_collection()` 调用 `rebuild_code_roots()`；`RebuildCodeRootClosure` 用 `CodeCache::nmethods_do()` 遍历全部 nmethod，逐个执行 `register_nmethod()` 重建 code root 索引——Full GC 的标记/压缩过程不维护增量索引，直接全量重建最省心。

## Scanning Code Roots

### Three Modes of G1NMethodClosure

GC 需要遍历 nmethod 内嵌 oop 时，通过 `G1NMethodClosure` 驱动。它是一个 `NMethodClosure`，携带三个操作：

```cpp
// src/hotspot/share/gc/g1/g1NMethodClosure.cpp（JDK 25 摘录，节选）
void G1NMethodClosure::do_evacuation_and_fixup(nmethod* nm) {
  _oc.set_nm(nm);
  nm->oops_do(&_oc);                       // HeapRegionGatheringOopClosure
  if (_strong) {
    nm->mark_as_maybe_on_stack();          // CodeCache unloading support
    BarrierSetNMethod* bs_nm = BarrierSet::barrier_set()->barrier_set_nmethod();
    bs_nm->disarm(nm);
  }
  nm->fix_oop_relocations();
}

void G1NMethodClosure::do_marking(nmethod* nm) {
  nm->oops_do(&_marking_oc);               // 只在并发标记位图打标，不移动对象
  nm->mark_as_maybe_on_stack();
  BarrierSetNMethod* bs_nm = BarrierSet::barrier_set()->barrier_set_nmethod();
  bs_nm->disarm(nm);
}
```

`HeapRegionGatheringOopClosure` 在每个 `do_oop` 里做两件事：先交给真正的 evacuate/arg 处理（`_work->do_oop(p)`），再读取处理后 oop 的新地址，把 nmethod 登记到新目标 Region 的 code root 集合。也就是说 **Evacuation 同时负责迁移 code root 索引**：对象从旧 Region 复制到新 Region 后，nmethod 会自动出现在新 Region 的 code root 列表里。

强/弱两种处理方式的行为差异是类卸载的关键：

| 方式 | 触发入口 | 对 nmethod 内 oop 的处理 | 为什么这样区分 |
| :--- | :--- | :--- | :--- |
| Strong | 线程栈帧上可达的 nmethod（`strong_nmethods()`） | evacuate + fixup + mark（`do_marking` 处理剩余强引用） | 栈上正在执行的代码必须保活其引用的类和对象，否则代码会失效；mark 保证并发周期不卸载这些类 |
| Weak | Region code root 集合中的 nmethod（`weak_nmethods()`） | 仅 evacuate + fixup | 只从 code root 索引可达、栈上不可达的 nmethod，其引用的类可以被卸载；但仍要修正本次 Evacuation 造成的地址变化 |

`G1RootProcessor::process_java_roots()` 的注释明确说明了这一点：并发启动暂停在启用类卸载时把 nmethod 分为 strong 与 weak 两类，且 **不先做完 strong 再做 weak**，而是通过 per-nmethod 的 claim 交错处理（一个 nmethod 可以先被 weak claim，之后若发现栈上可达再被 strong claim 执行 mark），避免慢线程拖累并行扫描。

### Two Scanning Paths

**1. Young GC / Mixed GC：只扫描 CSet 中 Region 的 code root 列表**

`G1RemSet::scan_collection_set_code_roots()` 创建 `G1ScanCodeRootsClosure`，通过 `collection_set_iterate_increment_from()` 分摊给 worker；每个 CSet Region 调用 `r->code_roots_do(&cl)`，closure 是 `pss->closures()->weak_nmethods()`：

```cpp
// src/hotspot/share/gc/g1/g1RemSet.cpp（JDK 25 摘录）
class G1ScanCodeRootsClosure : public G1HeapRegionClosure {
public:
  bool do_heap_region(G1HeapRegion* r) {
    // Scan the code root list attached to the current region
    G1ScanAndCountNMethodClosure cl(_pss->closures()->weak_nmethods());
    r->code_roots_do(&cl);
    _code_roots_scanned += cl.count();
    return false;
  }
};
```

此外，`G1RemSet` 的卡片扫描在扫完某个 CSet Region 的卡片后，也会处理它的 code root 列表，把指向新生代/其他 CSet Region 的引用纳入本轮扫描。

**2. 并发周期根扫描 / Full GC：从栈与 CodeCache 进入**

- 并发启动暂停的 `G1RootProcessor::process_java_roots()` 通过 `Threads::possibly_parallel_oops_do(..., closures->strong_nmethods())` 扫描线程栈上的 nmethod（strong 模式）。
- `ClassUnloadingWithConcurrentMark` 关闭时，没有强/弱区分，`G1RootProcessor::process_code_cache_roots()` 直接 `CodeCache::nmethods_do(nmethod_closure)` 遍历全部 CodeCache。
- Full GC 在 `G1FullGCMarkTask` 中：若 `ClassUnloading=true`，走 `process_strong_roots(..., &MarkingNMethodClosure)`，弱引用单独由 `WeakProcessor` 处理；若 `ClassUnloading=false`，走 `process_all_roots(...)` 扫描全部 code root。

## Class Unloading

### Trigger Conditions and Flags

```bash
-XX:+ClassUnloading                          # 默认 true；关闭后类永远不卸载
-XX:+ClassUnloadingWithConcurrentMark        # 默认 true；并发周期 Remark 中卸载
-XX:+ParallelRefProcEnabled                  # 默认 false；控制弱引用处理是否并行
```

- `ClassUnloadingWithConcurrentMark=true`：并发标记完成后的 **Remark 暂停** 内卸载类；如果并发周期被中止（abort）、标记栈溢出导致重启，都不会执行类卸载。
- `ClassUnloadingWithConcurrentMark=false`：并发周期不卸载类，卸载推迟到 Full GC（如果 `ClassUnloading=true`）。
- `ClassUnloading=false`：不做类卸载；此时 G1 Root 扫描需要把整个 CodeCache 当作强根遍历，`register_nmethod`/`G1CodeRootSet` 仍存在但不再承担可卸载类的弱索引语义。
- G1 **Young GC 不卸载类**。只有带并发标记的暂停（Concurrent Start / Remark）或 Full GC 才可能触发类卸载。

### Class Unloading Pipeline in Concurrent Remark

`G1ConcurrentMark::remark()` 在完成标记、弱引用处理之后调用 `unload_classes_and_code()`，具体步骤如下：

1. **标记收尾**：`finalize_marking()` 排空全局标记栈、SATB completed buffer 和 task 本地队列；如果 `has_overflown()`，直接放弃本次 Remark 并重启并发标记，不执行类卸载。
2. **Java ReferenceProcessor 弱引用处理（`weak_refs_work()`）**：对 `ref_processor_cm()` 已发现的引用执行 `process_discovered_references()`；keep-alive closure 使用 `G1CMTask` 的本地标记队列（`G1CMKeepAliveAndDrainClosure` + `G1CMDrainMarkingStackClosure`），避免在这个阶段溢出全局标记栈。若 `weak_refs_work()` 中检测到标记栈溢出，JVM 直接 `fatal` 退出（提示增大 `MarkStackSize` 和/或 `MarkStackSizeMax`），不会像普通并发标记那样重启本轮 Mark——生产上遇到应增大 `-XX:MarkStackSize` 或降低单次存活数据量。
3. **VM 弱引用清理**：`WeakProcessor::weak_oops_do()` 处理 `OopStorageSet` 中 VM 级弱引用（如 `StringTable`、`SymbolTable`、`ResolvedMethodTable` 等对应的弱根），与 Java 引用的 `ReferenceProcessor` 分开。
4. **`unload_classes_and_code()`**（`G1CollectedHeap`）：真正的类卸载流水线，内部顺序为：
   - `CodeCache::UnlinkingScope scope(is_alive)`：建立 CodeCache 卸载作用域；
   - `SystemDictionary::do_unloading(timer)`：根据 `is_alive` 判定哪些类加载器/类不可达，卸载类元数据，并把对应 nmethod 标记为可清理；
   - `complete_cleaning(unloading_occurred)`：运行 `G1ParallelCleaningTask`（并行）——`CodeCacheUnloadingTask` 清理 CodeCache、`KlassCleaningTask` 清理 `InstanceKlass` 上的 nmethod 链接、`JVMCICleaningTask`（如果有 JVMCI）；
   - `ctx.purge_nmethods()`：从 CodeCache 中移除已 unlinked 的 nmethod；
   - `bulk_unregister_nmethods()` → `G1BulkUnregisterNMethodTask`：并行遍历 Region 清理 code root 集合；
   - `ctx.free_nmethods()`：释放 nmethod 代码内存；
   - `ClassLoaderDataGraph::purge(true)`：清理空的类加载器数据；调试构建下执行 `MetaspaceUtils::verify()`。
5. **之后才是 RSet tracking / liveness**：`G1UpdateRegionLivenessAndSelectForRebuildTask` 等步骤在类卸载之后执行，确保卸载释放的内存与引用不会干扰 Region liveness 判定。

### Class Unloading in Full GC

Full GC 在 `G1FullCollector::run()` 的阶段划分中，把类卸载放在 **Phase 1 标记之后、Phase 2 压缩之前**：

```cpp
// src/hotspot/share/gc/g1/g1FullCollector.cpp（JDK 25 摘录，节选）
  {
    GCTraceTime(Debug, gc, phases) debug("Phase 1: Flush Mark Stats Cache", scope()->timer());
    for (uint i = 0; i < workers(); i++) {
      marker(i)->flush_mark_stats_cache();
    }
  }

  // Weak oops cleanup.
  {
    GCTraceTime(Debug, gc, phases) debug("Phase 1: Weak Processing", scope()->timer());
    WeakProcessor::weak_oops_do(_heap->workers(), &_is_alive, &do_nothing_cl, 1);
  }

  // Class unloading and cleanup.
  if (ClassUnloading) {
    _heap->unload_classes_and_code("Phase 1: Class Unloading and Cleanup", &_is_alive, scope()->timer());
  }
```

与并发周期的差异：

- Full GC 的标记任务是 STW 的，`G1FullGCMarkTask` 在 `ClassUnloading=true` 时只把**强根**交给标记：`process_strong_roots(mark_closure, cld_closure, &MarkingNMethodClosure)`，弱根留给后面的 `WeakProcessor`；`ClassUnloading=false` 时才用 `process_all_roots`。
- 类卸载没有“弱引用处理期间标记栈溢出”的问题，因为所有线程都在 STW 中执行；卸载后仍然调用同一个 `unload_classes_and_code()` 批量清理 nmethod 与 code root。
- Full GC 结束后 `prepare_for_mutator_after_full_collection()` 调用 `rebuild_code_roots()` 全量重建 code root 表，因为 Full GC 的压缩过程没有像 Evacuation 那样逐 oop 维护 `HeapRegionGatheringOopClosure`。

## Observability and Tuning

```bash
# 看 Remark/Full GC 各子阶段耗时（含 Class Unloading、G1 Complete Cleaning 等）
-Xlog:gc+phases=debug

# 看卸载了哪些类
-Xlog:class+unload=info

# 看 RemSet tracking 选择结果与 code root 统计
-Xlog:gc+remset+tracking=trace,gc+remset=info

# 查看 CodeCache 与类数量
jcmd <pid> Compiler.codecache
jcmd <pid> VM.classloader_stats
```

调优与排查建议：

1. **Remark 停顿长，Class Unloading 占大头**：通常是类加载器/类数量大（大量反射代理、Groovy/ScriptEngine、动态生成类），先看 `gc+phases=debug` 与 `class+unload=info`；可评估 `-XX:+ParallelRefProcEnabled`（让弱引用处理并行）与 `-XX:ParallelGCThreads`，不要轻易关闭 `ClassUnloadingWithConcurrentMark`——关掉只会把卸载推迟到 Full GC，Full GC 会更慢。
2. **弱引用处理溢出**：出现 `Overflow during reference processing` 时先扩大 `-XX:MarkStackSize` / `-XX:MarkStackSizeMax`，或检查是否有大量弱引用/大对象图在同一周期被保留；这个阶段溢出是 fatal，不能靠重启并发标记恢复。
3. **`G1CodeRootSet` / RSet 内存**：每个 Region 的 code root 表初始桶数很小（`Log2DefaultNumBuckets=2`），通常不是内存大头；如果 Region 很多且每个 Region 有大量 nmethod 引用，可用 `-Xlog:gc+remset+tracking=trace` 看 `After rebuild region ...` 中的 code root 相关统计。
4. **类卸载不生效的常见原因**：`ClassUnloading=false`；并发周期总被 abort/overflow 打断而没有走到 Remark 的卸载步骤；或者类加载器仍被线程、静态字段、JNI global ref 引用；Full GC 才会兜底卸载。

## Links

- [G1 枢纽页](/docs/CS/Java/JDK/JVM/GC/G1.md)
- [G1 RSet](/docs/CS/Java/JDK/JVM/GC/G1/RSet.md)
- [G1 Concurrent Marking](/docs/CS/Java/JDK/JVM/GC/G1/ConcurrentMarking.md)
- [G1 Evacuation](/docs/CS/Java/JDK/JVM/GC/G1/Evacuation.md)
- [G1 Full GC](/docs/CS/Java/JDK/JVM/GC/G1/FullGC.md)

## References

1. [OpenJDK G1 源码（JDK 25）](https://github.com/openjdk/jdk/tree/jdk-25-ga/src/hotspot/share/gc/g1)
2. [OpenJDK CodeCache / nmethod 源码（JDK 25）](https://github.com/openjdk/jdk/tree/jdk-25-ga/src/hotspot/share/code)
3. [JEP 248: Make G1 the Default Garbage Collector](https://openjdk.org/jeps/248)