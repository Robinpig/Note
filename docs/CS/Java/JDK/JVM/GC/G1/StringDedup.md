## Introduction

Java 应用中大量 String 内容相同却是不同对象：日志拼接、JSON 字段名、订单号、用户 ID、配置值在堆里经常存在成百上千份拷贝。**String Deduplication（字符串去重）** 的目标不是消除 String 对象本身，而是让内容相同的多个 String **共享同一个后备 `byte[] value`**：String 对象头、长度、hash 等仍各自独立，只把 `value` 字段指向表中已存在的一份字节数组，原来重复的字节数组失去引用后由 GC 回收。

G1 的支持方式是“**GC 负责发现候选，后台线程负责去重**”：

- GC 在 **Young/Mixed Evacuation** 或 **Full GC 标记** 阶段识别符合条件的 String，把它的弱引用登记到请求缓冲；暂停内不做哈希表查找。
- `StringDedupThread` 是隐藏的 daemon JavaThread，并发消费请求，在 `StringDedup::Table` 中按内容查找/插入共享 `byte[]`，命中就替换 String 的 `value` 指针。

功能默认关闭，使用 `-XX:+UseStringDeduplication` 显式开启（product 参数，需要重启 JVM）。JDK 25 中该开关由 G1、Parallel、Serial、Shenandoah、ZGC 共享支持；本文只讨论 G1 的候选策略与共享框架，实现在 `gc/shared/stringdedup/` 与 `gc/g1/g1StringDedup.*`。

<div style="text-align: center;">

![G1 String Deduplication](./img/g1-string-dedup-sketch.svg)

</div>

<p style="text-align: center;">图 1. G1 String Deduplication：上方左侧是 G1 的候选筛选规则与 worker 请求缓冲，右侧是共享框架的双 OopStorage 请求队列与弱引用 Table；中间是候选入队、查表替换、旧数组回收与表维护四步；下方是默认参数与日志观测口径。</p>

## Candidate Selection in G1

### Young / Mixed GC: Filter During Evacuation

G1 在对象复制时判断它是否值得去重，核心函数是 `G1StringDedup::is_candidate_from_evacuation()`：

```cpp
// src/hotspot/share/gc/g1/g1StringDedup.hpp（JDK 25 摘录）
static bool is_candidate_from_evacuation(const Klass* klass,
                                         G1HeapRegionAttr from,
                                         G1HeapRegionAttr to,
                                         uint age) {
  return StringDedup::is_enabled_string(klass) &&
         from.is_young() &&
         (to.is_young() ?
          StringDedup::is_threshold_age(age) :
          StringDedup::is_below_threshold_age(age));
}
```

逐条翻译：

1. 对象必须是 `java.lang.String` 实例（`is_enabled_string` 同时隐含 `StringDedup::is_enabled()` 检查，关闭时是单次比较直接返回 false）。
2. 对象必须来自 young Region（`from.is_young()`）；已经是 Old 的字符串不会再次入选。
3. 目标是 young/survivor Region 时，**新的 age 恰好等于** `StringDeduplicationAgeThreshold`（默认 3）；目标是 Old Region（本次晋升）时，**原 age 小于** threshold。

这个规则的目标是让一个 String 在生命周期中**至多成为一次候选**：晋升到 Old 时登记一次；如果继续留在 Survivor，年龄到阈值时登记一次；超过阈值或进入 Old 后永不再入选，避免反复处理同一对象。

判定发生在 `G1ParScanThreadState::do_copy_to_survivor_space()` 复制完对象、扫描其引用之前：

```cpp
// src/hotspot/share/gc/g1/g1ParScanThreadState.cpp（JDK 25 摘录，节选）
ContinuationGCSupport::transform_stack_chunk(obj);

// Check for deduplicating young Strings.
if (G1StringDedup::is_candidate_from_evacuation(klass, region_attr, dest_attr, age)) {
  // Record old; request adds a new weak reference, which reference
  // processing expects to refer to a from-space object.
  _string_dedup_requests.add(old);
}
```

注意登记的是 **`old`（from-space 对象）** 而不是复制后的 `obj`：去重请求通过弱引用跟踪 String 存活，而 HotSpot 的引用处理约定该弱引用应指向 from-space 对象，GC 会在转移后按转发指针修正/清理。

### Full GC: Filter During Mark

Full GC 不经过 Evacuation 复制路径，改在标记对象时筛选：

```cpp
// src/hotspot/share/gc/g1/g1FullGCMarker.inline.hpp（JDK 25 摘录，节选）
if (StringDedup::is_enabled() &&
    java_lang_String::is_instance(obj) &&
    G1StringDedup::is_candidate_from_mark(obj)) {
  _string_dedup_requests.add(obj);
}
```

其中 `G1StringDedup::is_candidate_from_mark()` 只检查“对象位于 young Region 且 `age < threshold`”。Full GC 的每个 `G1FullGCMarker` 线程各自持有 `StringDedup::Requests _string_dedup_requests`，标记完成后析构 flush。

### Requests Buffering

每个参与复制/标记的 worker 都有一个 `StringDedup::Requests` 对象，它是惰性分配的批量缓冲：

- 内部从当前请求 OopStorage 批量预分配 `OopStorage::bulk_allocate_limit` 个条目（`StringDedup::Requests::refill_buffer()`），`add(oop)` 把 String 写入弱引用条目（`NativeAccess<ON_PHANTOM_OOP_REF>::oop_store(ref, java_string)`）。
- 析构时 `~Requests()` 调用 `flush()`：释放未使用的预留条目并归还 storage 使用计数。
- OopStorage 条目耗尽或内存不足时不抛异常，设置 `_refill_failed` 说明该 worker 放弃后续请求；因此去重不是“必须成功”的 GC 行为，不会阻塞回收。
- 请求缓冲在读屏障/根扫描阶段之前写完，符合 `stringDedup.hpp` 的约定：“liveness 完成之后、弱引用处理之前必须 flush/delete 所有 Requests”。

## Deduplication Pipeline

### Dual OopStorage, StorageUse, and Background Threads

GC 暂停期间绝不能做哈希表查找或数组比较，否则会把不确定的耗时带进 safepoint。G1 与共享框架的分工因此很硬：**GC 只负责把候选 String 写成弱引用请求，去重线程在安全点之外慢慢处理**。请求存储用两套弱 `OopStorage` 轮流承担“写入”和“处理”，外层各包一层 `StorageUse`：

- `_storage_for_requests`：当前 GC 线程填充的请求桶；
- `_storage_for_processing`：去重线程正在消费的请求桶；
- `StorageUse::_use_count`：标记当前请求桶还有多少个 GC worker 正在使用。`Requests` 懒分配时通过 `StorageUse::obtain()` 在 `GlobalCounter::CriticalSection` 内把计数加一；`flush()` 结束时 `relinquish()` 把计数减一。这样去重线程只凭一个原子计数，就能判断“换下来的旧桶是否还有 GC 用户在使用”。

后台线程名是 `"StringDedupThread"`，由 `StringDedupThread::initialize()` 以普通优先级 daemon JavaThread 启动，入口直接调用 `StringDedup::_processor->run(thread)`。它的等待与换桶逻辑集中在 `Processor::wait_for_requests()`：

```cpp
// src/hotspot/share/gc/shared/stringdedup/stringDedupProcessor.cpp（JDK 25 摘录）
void StringDedup::Processor::wait_for_requests() const {
  assert(Thread::current() == _thread, "precondition");
  // Wait for the current request storage object to be non-empty, or for the
  // table to need cleanup.  The num-dead notification from the Table notifies
  // the monitor.
  {
    ThreadBlockInVM tbivm(_thread);
    MonitorLocker ml(StringDedup_lock, Mutex::_no_safepoint_check_flag);
    OopStorage* storage = Atomic::load(&_storage_for_requests)->storage();
    while ((storage->allocation_count() == 0) &&
           !Table::is_dead_entry_removal_needed()) {
      ml.wait();
    }
  }
  // Swap the request and processing storage objects.
  log_trace(stringdedup)("swapping request storages");
  _storage_for_processing = Atomic::xchg(&_storage_for_requests, _storage_for_processing);
  GlobalCounter::write_synchronize();
  // Wait for the now current processing storage object to no longer be used
  // by an in-progress GC.  Again here, the num-dead notification from the
  // Table notifies the monitor.
  {
    log_trace(stringdedup)("waiting for storage to process");
    ThreadBlockInVM tbivm(_thread);
    MonitorLocker ml(StringDedup_lock, Mutex::_no_safepoint_check_flag);
    while (_storage_for_processing->is_used_acquire()) {
      ml.wait();
    }
  }
}
```

这里有三个容易读错的地方：

1. **等待条件不只看请求数**：`allocation_count() == 0` 还要与 `!Table::is_dead_entry_removal_needed()` 一起判断。即使没有新请求，只要表里死项多到需要清理，`num_dead_callback` 也会唤醒线程。
2. **交换发生在上锁循环之外，但计数已经保护了并发**：`Atomic::xchg` 把请求桶与处理桶对调；此后新进入的 GC 会 `obtain()` 到新的请求桶，而旧请求桶的 `use_count` 在换桶前已经可能大于 0，因此线程随后用 `is_used_acquire()` 等旧桶的 GC 用户全部 `relinquish()`。`GlobalCounter::write_synchronize()` 则保证 xchg 之前离开临界区的写者对所有线程可见。
3. **线程在 `ThreadBlockInVM` 中等待**：`wait_for_requests()` 的两次 wait 都包在 `ThreadBlockInVM` 里，线程处于可安全点状态，不会因为去重线程阻塞而拖住整个 VM 的 safepoint。

`Processor::run()` 的主循环很薄：等待 → `process_requests()` → `cleanup_table(false, StringDeduplicationResizeALot)` → `log_statistics()`。真正的复杂度在请求处理和表维护里。

### Processing a Single Request

`process_requests()` 用 `OopStorage::ParState<true, false>` 遍历 `_storage_for_processing` 中的弱引用，每遇到一个条目就调用 `ProcessRequest::do_oop(oop* ref)`。模板参数里 `true` 表示允许并发迭代（这里只有去重线程自己），`false` 表示非 const 访问——迭代时要往条目槽写 `nullptr` 并批量释放条目。

```cpp
// src/hotspot/share/gc/shared/stringdedup/stringDedupProcessor.cpp（JDK 25 摘录）
virtual void do_oop(oop* ref) {
  _processor->yield();
  oop java_string = NativeAccess<ON_PHANTOM_OOP_REF>::oop_load(ref);
  release_ref(ref);
  // Dedup java_string, after checking for various reasons to skip it.
  if (java_string == nullptr) {
    // String became unreachable before we got a chance to process it.
    _cur_stat.inc_skipped_dead();
  } else if (java_lang_String::value(java_string) == nullptr) {
    // Request during String construction, before its value array has
    // been initialized.
    _cur_stat.inc_skipped_incomplete();
  } else {
    Table::deduplicate(java_string);
    if (Table::is_grow_needed()) {
      _cur_stat.report_process_pause();
      _processor->cleanup_table(true /* grow_only */, false /* force */);
      _cur_stat.report_process_resume();
    }
  }
}
```

逐行解释：

- **`yield()` 先于一切**：每个请求进来先 `ThreadBlockInVM` 让出一个安全点窗口。一个 String 的内容可能很长，`deduplicate()` 里的哈希与 `memcmp` 都可能是大块内存操作；在每条请求边界主动让出，保证去重线程不会长时间挡住进入 safepoint 的 mutator 线程。
- **读取后立刻释放条目**：`release_ref(ref)` 先 `NativeAccess<ON_PHANTOM_OOP_REF>::oop_store(ref, nullptr)`，再把 `ref` 指针放进批量数组 `_bulk_release`；凑满 `OopStorage::bulk_allocate_limit` 就一次性 `_storage->release(...)`，析构时释放剩余。条目在真正处理前被释放，但 `java_string` 这个局部 oop 在本次 `do_oop` 返回前不会再遇到 safepoint（下一次让出在下一个请求的 `yield()`），所以后续读写安全；同时 OopStorage 条目能尽快回到可分配状态。
- **两种跳过**：`java_string == nullptr` 表示弱引用在 GC 后已经空了，记 `skipped_dead`；`value == nullptr` 表示请求来自尚未完成构造的 String（`value` 字段还没写入），记 `skipped_incomplete`。这解释了为什么候选筛选处要强调“value 可能为空，coder 可能还没设”。
- **边处理边扩容**：每处理完一个 String 就检查 `Table::is_grow_needed()`。若表负载已经超过增长阈值，立即在请求处理循环里 `cleanup_table(grow_only=true, force=false)`，然后继续；因此不会等整批请求处理完、表已经严重过载才扩容。
- **`release_ref` 为什么存 nullptr**：OopStorage 的条目释放需要条目槽里是一个合法的 oop 或 null；先写 null 再批量 release，避免把已经处理过的 String 误留成弱引用。

回到 GC 一侧，`Requests` 的缓冲与释放细节见上文 [Requests 缓冲](#requests-缓冲)；去重线程这一侧只需要保证 `flush()` 最终把 `StorageUse` 的 `use_count` 减回去，交换与等待才能继续推进。

### Table Deduplication Logic

`StringDedup::Table` 的手感更像一个“带弱引用值的分段哈希表”，而不是 `HashMap`：

- **桶是数组，不是链表**：`Bucket` 内部是并排的两个 `GrowableArrayCHeap`：`_hashes`（`uint`）与 `_values`（`TableValue`，即 `WeakHandle`）。第 `i` 个哈希码与第 `i` 个值组成一个表项。源码注释算了账：64 位平台链表节点每项约 24 字节（next + value + padded hash），双数组结构每项只需 12 字节；缺点是有多余容量，但扩容摊还后仍划算。桶的容量按“2 的幂或相邻 2 的幂的中点”增长（`Bucket::needed_capacity`），并在删除后允许 `shrink_to_fit()`。
- **哈希码与值一起存**：`find()` 先比较 `uint` 哈希码，只有相等才去 `peek()` 弱引用并做 `value_equals`；哈希码在 resize 搬桶时也不必重算。哈希函数是 `AltHashing::halfsiphash_32(Config::hash_seed(), data, length)`，注释明确说明选它是为了抵抗哈希表 flooding（恶意构造大量碰撞键），种子默认随机生成，也可用 `StringDeduplicationHashSeed` 固定复现。
- **桶索引直接取模**：`hash_to_index(hash_code) = hash_code % _number_of_buckets`。桶数取自 `good_sizes` 质数表（503、751、1009…最大约 1.57G），因此取模分布足够均匀。

`Bucket::find()` 只做“同哈希 + 同字节序列”的判定：

```cpp
// src/hotspot/share/gc/shared/stringdedup/stringDedupTable.cpp（JDK 25 摘录）
StringDedup::Table::TableValue
StringDedup::Table::Bucket::find(typeArrayOop obj, uint hash_code) const {
  int index = 0;
  for (uint cur_hash : _hashes) {
    if (cur_hash == hash_code) {
      typeArrayOop value = cast_from_oop<typeArrayOop>(_values.at(index).peek());
      if ((value != nullptr) &&
          java_lang_String::value_equals(obj, value)) {
        return _values.at(index);
      }
    }
    ++index;
  }
  return TableValue();
}
```

`value_equals` 的实现就是先比长度再 `memcmp` 字节数组，完全不看 String 的 coder——这正是源码注释说的“dedup 只关心两个数组是否是同一串字节；coder 相同与否不影响能否共享”。`peek()` 得到 `nullptr` 说明该弱引用已经被 GC 清空，这条死项会在扫描时跳过，等 Cleaner 统一删除。

真正入口是 `Table::deduplicate(oop java_string)`：

```cpp
// src/hotspot/share/gc/shared/stringdedup/stringDedupTable.cpp（JDK 25 摘录）
void StringDedup::Table::deduplicate(oop java_string) {
  assert(java_lang_String::is_instance(java_string), "precondition");
  _cur_stat.inc_inspected();
  if ((StringTable::shared_entry_count() > 0) &&
      try_deduplicate_shared(java_string)) {
    return;                     // Done if deduplicated against shared StringTable.
  }
  typeArrayOop value = java_lang_String::value(java_string);
  uint hash_code = compute_hash(value);
  TableValue tv = find(value, hash_code);
  if (tv.is_empty()) {
    // Not in table.  Create a new table entry.
    install(value, hash_code);
  } else {
    _cur_stat.inc_known();
    typeArrayOop found = cast_from_oop<typeArrayOop>(tv.resolve());
    assert(found != nullptr, "invariant");
    // Deduplicate if value array differs from what's in the table.
    if (found != value) {
      if (deduplicate_if_permitted(java_string, found)) {
        _cur_stat.inc_deduped(found->size() * HeapWordSize);
      } else {
        // If string marked deduplication_forbidden then we can't update its
        // value.  Instead, replace the array in the table with the new one,
        // as java_string is probably in the StringTable.  That makes it a
        // good target for future deduplications as it is probably intended
        // to live for some time.
        tv.replace(value);
        _cur_stat.inc_replaced();
      }
    }
  }
}
```

按分支读：

1. **先查 CDS 共享字符串表**：若 `StringTable::shared_entry_count() > 0`，先尝试 `try_deduplicate_shared()`；成功直接返回，不向本表插入条目。这条路径只在 `INCLUDE_CDS_JAVA_HEAP` 编译进来且运行时存在共享表项时启用，用 `StringTable::lookup_shared(chars, len)` 查共享字符串，找到后把它的 `value` 数组共享给当前 String。实现上还要处理“当前 String 的 coder 不可信”的问题：如果数组长度为偶数，先按 UTF-16 `jchar*` 查一次，要求命中项必须是非 Latin-1；若不行且 `CompactStrings` 打开，再把每个字节扩充成 `jchar` 按 Latin-1 查一次。两路都只是在确认字节序列一致，避免因为 coder 未设好而误判。
2. **本表未命中**：`install(value, hash_code)` 创建 `TableValue(_table_storage, obj)`（在该表专用弱 OopStorage 里占一个条目），`add()` 到对应桶并把 `_number_of_entries` 加一；统计里记 `New unknown` 与数组字节数。
3. **本表命中但数组相同**：`found == value`，什么都不做——这个 String 已经共享了表里的数组。
4. **本表命中且数组不同**：进入 `deduplicate_if_permitted()`。它在 `StringDedupIntern_lock` 保护下检查 `deduplication_forbidden`，没有标记就 `set_value(java_string, found)`，真正把 String 指向表里的数组（统计 `Deduplicated` 与节省字节数）。如果被禁止替换（例如已 intern 进入 StringTable，C2 假设其 value 稳定），则反过来 `tv.replace(value)` 把当前 String 的数组换进表里成为新的规范值（统计 `Replaced`），让后续 String 共享它——源码注释的理由是：被 intern 的 String 大概率长期存活，适合当共享目标。

锁的粒度也值得注意：`deduplicate_if_permitted()` 只锁“检查 `deduplication_forbidden` + 写入 `value` 字段”这一小段，哈希计算、桶内查找与 `memcmp` 都在锁外；`StringDedupIntern_lock` 是专门为“去重替换 value”和“intern 设置 forbidden”之间的竞争设置的互斥量。`forbid_deduplication()` 用一次 acquire 读做 double-check：若标志已置位只需 acquire 保证后续读取 value 不会先于检查；未置位则在 `StringDedupIntern_lock` 下设置。`StringDedup::notify_intern()` 除了调用 `forbid_deduplication()`，还会直接 `Processor::storage_for_requests()` 取一个请求条目写入这个 String，再 `relinquish()`——因此被 intern 的 String 虽然自己不能换 `value`，仍会把它的数组送进去重表，成为其他 String 的共享目标。

### Table Maintenance: Dead Entry Count and Incremental Cleanup

表里的值全是弱引用，String 的数组一旦不再被任何 String 引用，对应条目就会变成死项（`peek() == nullptr`）。死项不是由去重线程主动发现的，而是 GC 的弱引用处理结束后通过 `_table_storage->register_num_dead_callback(num_dead_callback)` 上报。麻烦在于 **并发引用处理下上报的 dead 计数可能不准**：某次 GC 上报时，清理线程可能已经删掉了一部分它统计到的条目；紧接着下一次上报又可能包含重复统计。G1 的选择不是加锁精确维护，而是引入 `DeadState` 四态，只在“死项计数可信”时决定扩容或清理：

| 状态 | 含义 | 收到 `num_dead_callback` 后 |
| :--- | :--- | :--- |
| `good` | 当前 `_dead_count` 可信 | 直接更新 `_dead_count` |
| `wait1` | 清理后已收到第一次上报，但计数可能包含清理前启动的引用处理，暂不采信 | 存储新计数并转 `good`（release store） |
| `wait2` | 刚清理完，还没收到清理后的任何上报 | 转 `wait1`，不采用这次计数 |
| `cleaning` | 正在 resize/clean | 忽略上报，只唤醒等待者 |

`is_grow_needed()` 与 `is_dead_entry_removal_needed()` 都先检查 `is_dead_count_good_acquire()`，不满足就返回 false；扩容只看“活条目数”（总条目减死项）是否超过 `grow_threshold`，清理看 `dead > CleanupDeadMinimum(100)` 且 `dead > entries × 5%`。这样即使 dead 计数有滞后，最坏也只是晚一点扩容，不会因为错误计数把表缩坏。

Cleanup 由 `CleanupState` 的三个方法驱动：`step()` 做一小步、`find()` 在清理期间兼顾旧表查询、`report_end()` 收尾。`Processor::cleanup_table()` 每次 `cleanup_step()` 前调用 `yield()`（进入 `ThreadBlockInVM`），所以即便表有几百万条目，resize/clean 也被切成可安全点的小步：

- **`Resizer`**：先按 `desired_table_size(entries)` 算新桶数并新建桶数组，`_cleanup_state` 指向旧表。每个 `step()` 从旧桶尾部弹出一个条目：仍存活就 `Table::add(tv, hash_code)` 放进新表，已死就释放并记 deleted；旧桶清空后 `shrink()` 释放多余容量；所有桶搬完后，再逐桶 `shrink()` 新表。搬迁期间 `Table::find()` 必须先查 `_cleanup_state->find()` 再查新表——旧表里还有没搬完的条目，如果只查新表，会把一个已经存在的老数组重复插入。
- **`Cleaner`**：不换桶数组，逐桶扫描条目；遇到 `values.at(_entry_index).peek() == nullptr` 就 `delete_at()` 并递减 `_number_of_entries`，桶扫完后 `bucket.shrink()` 释放空洞容量。

`Cleaner::step()` 能看清“增量一步”的粒度：

```cpp
// src/hotspot/share/gc/shared/stringdedup/stringDedupTable.cpp（JDK 25 摘录）
bool StringDedup::Table::Cleaner::step() {
  if (_bucket_index == Table::_number_of_buckets) {
    return false;               // All buckets processed, so done.
  }
  Bucket& bucket = Table::_buckets[_bucket_index];
  const GrowableArrayView<TableValue>& values = bucket.values();
  assert(_entry_index <= values.length(), "invariant");
  if (_entry_index == values.length()) {
    // End of current bucket.  Shrink the bucket if oversized for current
    // usage, and continue at the start of the next bucket.
    bucket.shrink();
    ++_bucket_index;
    _entry_index = 0;
  } else if (values.at(_entry_index).peek() == nullptr) {
    // Current entry is dead.  Remove and continue at same index.
    bucket.delete_at(_entry_index);
    --Table::_number_of_entries;
    _cur_stat.inc_deleted();
  } else {
    // Current entry is live.  Continue with the next entry.
    ++_entry_index;
  }
  return true;
}
```

清理结束 `cleanup_end()` 把 `_dead_state` 置为 `wait2`；在下一次 GC 上报 dead 计数前，`is_dead_count_good_acquire()` 为 false，去重线程不会连续触发第二轮清理。`Resizer`/`Cleaner` 析构时还要确保旧桶里的 `TableValue` 都被 `release(_table_storage)`，否则弱 OopStorage 条目会泄漏；`Bucket::~Bucket()` 与 `delete_at()`、`Resizer::step()` 的 dead 分支分别承担这件事。

## Configuration and Observability

### Parameters and Defaults

| 参数 | 默认值 | 说明 |
| :--- | :--- | :--- |
| `UseStringDeduplication` | `false` | product 开关，开启后启动 StringDedupThread 并初始化 Table；不支持去重的 GC 组合下会被强制关闭并告警 |
| `StringDeduplicationAgeThreshold` | `3` | 年轻代 String 的候选年龄阈值：晋升 Old 时 age < 3，留 Survivor 时 age == 3 入选 |
| `StringDeduplicationInitialTableSize` | `500` | EXPERIMENTAL；Table 初始尺寸（向上取到 good_sizes 中的质数） |
| `StringDeduplicationGrowTableLoad` | `14.0` | EXPERIMENTAL；桶数超过该负载触发扩容 |
| `StringDeduplicationShrinkTableLoad` | `1.0` | EXPERIMENTAL；负载低于该值触发缩容 |
| `StringDeduplicationTargetTableLoad` | `7.0` | EXPERIMENTAL；resize 后期望负载 |
| `StringDeduplicationCleanupDeadMinimum` | `100` | EXPERIMENTAL；清理死项的最小 dead 条目数 |
| `StringDeduplicationCleanupDeadPercent` | `5` | EXPERIMENTAL；dead 占总条目百分比阈值 |
| `StringDeduplicationResizeALot` | `false` | DIAGNOSTIC；每处理完一批请求强制 resize，仅用于测试/调试 |
| `StringDeduplicationHashSeed` | `0` | DIAGNOSTIC；0 表示用 `AltHashing::compute_seed()` 随机种子，非 0 便于复现 |

### Logs and Metrics

```bash
# 开启去重并输出每轮摘要
-XX:+UseStringDeduplication -Xlog:stringdedup=info

# 查看每次处理的阶段耗时、表尺寸、清理/扩容细节（数据量较大）
-XX:+UseStringDeduplication -Xlog:stringdedup=debug,stringdedup+phases=debug

# 查看 GC 阶段里 StringDedup 请求登记是否参与（Evacuation 时由 worker 的 Requests 完成）
-Xlog:gc+phases=debug

# 在线查看当前堆中的 String / byte[] 占比（先去重前后各做一次 heap histogram）
jcmd <pid> GC.class_histogram
```

日志摘要字段的含义：

- `Inspected`：处理的请求数；
- `Known` / `Shared`：内容在表中已有 / 与共享 StringTable 去重成功；
- `New unknown`：首次插入表的新 value；
- `Replaced`：命中的 String 禁止改 value，表项被当前 value 替换；
- `Deduplicated`：真正把 `String.value` 指向已有数组的数量与节省字节数；
- `Skipped`：`dead`（String 已不可达）、`incomplete`（value 未初始化）、`shared`（共享字符串路径）。

### When It Is Worth Enabling

- **收益**：长字符串重复率高（重复长度通常 ≥ 32 字节才有可见收益）：日志字段、JSON/XML 模板、订单/用户/商品 ID 拼接、大批量导入的配置文本等。`Deduplicated` 字节数接近重复字符串总量时，堆 live set 会明显下降，并可能减少晋升/Full GC 压力。
- **代价**：`StringDedupThread` 的并发 CPU、Table 的桶数组与弱 OopStorage 内存、对象图扫描时每个候选的判定开销；去重后 String 与数组可能跨 Region/跨代引用（String 在 Old 指向共享数组），增加少量 Card/RSet 维护成本。
- **不适用**：短字符串（`byte[]` 头开销占比高）、重复率低的场景（例如每条请求唯一的内容），或对 CPU 非常敏感且堆压力不大的进程。不要默认打开，应按“压测 + 堆直方图/GC 日志对比”决策。

## Links

- [G1 枢纽页](/docs/CS/Java/JDK/JVM/GC/G1.md)
- [G1 Evacuation](/docs/CS/Java/JDK/JVM/GC/G1/Evacuation.md)
- [G1 Full GC](/docs/CS/Java/JDK/JVM/GC/G1/FullGC.md)
- [G1 Concurrent Marking](/docs/CS/Java/JDK/JVM/GC/G1/ConcurrentMarking.md)

## References

1. [OpenJDK G1 源码（JDK 25）](https://github.com/openjdk/jdk/tree/jdk-25-ga/src/hotspot/share/gc/g1)
2. [OpenJDK 共享 StringDedup 源码（JDK 25）](https://github.com/openjdk/jdk/tree/jdk-25-ga/src/hotspot/share/gc/shared/stringdedup)
3. [JEP 192: String Deduplication in G1](https://openjdk.org/jeps/192)