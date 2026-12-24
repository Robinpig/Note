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

### Young / Mixed GC：Evacuation 时筛选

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

### Full GC：Mark 时筛选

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

### Requests 缓冲

每个参与复制/标记的 worker 都有一个 `StringDedup::Requests` 对象，它是惰性分配的批量缓冲：

- 内部从当前请求 OopStorage 批量预分配 `OopStorage::bulk_allocate_limit` 个条目（`StringDedup::Requests::refill_buffer()`），`add(oop)` 把 String 写入弱引用条目（`NativeAccess<ON_PHANTOM_OOP_REF>::oop_store(ref, java_string)`）。
- 析构时 `~Requests()` 调用 `flush()`：释放未使用的预留条目并归还 storage 使用计数。
- OopStorage 条目耗尽或内存不足时不抛异常，设置 `_refill_failed` 说明该 worker 放弃后续请求；因此去重不是“必须成功”的 GC 行为，不会阻塞回收。
- 请求缓冲在读屏障/根扫描阶段之前写完，符合 `stringDedup.hpp` 的约定：“liveness 完成之后、弱引用处理之前必须 flush/delete 所有 Requests”。

## Deduplication Pipeline

### 双 OopStorage 与后台线程

共享框架把请求存储拆成两套弱 `OopStorage`：

- `_storage_for_requests`：GC 线程正在填充的请求条目；
- `_storage_for_processing`：去重线程正在处理的条目。

`StringDedupThread`（线程名 `"StringDedupThread"`，`is_hidden_from_external_view() == true`）循环执行：

1. **等待**：在 `StringDedup_lock` 上等待当前请求 storage 非空，或 Table 通知需要清理死项。
2. **交换**：`Atomic::xchg(&_storage_for_requests, _storage_for_processing)`，再 `GlobalCounter::write_synchronize()`；随后等待“旧的请求 storage 不再被正在进行的 GC 使用”（`is_used_acquire()`），避免和并发进入的 GC 冲突。
3. **处理请求**：`process_requests()` 并发扫描 `_storage_for_processing` 中的弱引用（`OopStorage::ParState`）；每个弱引用对应一个待去重 String。
4. **表维护**：`cleanup_table()` 根据需要扩容、缩容或清理死项。
5. **输出统计**：记录 inspected / known / shared / replaced / deduplicated 等计数到日志，随后回到等待。

### 单个请求的处理

`Processor::ProcessRequest::do_oop()` 对每个请求的步骤：

1. 读取弱引用 `NativeAccess<ON_PHANTOM_OOP_REF>::oop_load(ref)`，并立刻释放该 OopStorage 条目（批量归还）。
2. 如果 String 已经不可达（弱引用被清空），记 `skipped_dead`。
3. 如果 `java_lang_String::value(java_string) == nullptr`（对象还在构造/初始化过程中），记 `skipped_incomplete`。
4. 否则调用 `StringDedup::Table::deduplicate(java_string)`。
5. 当 `Table::is_grow_needed()` 时，暂停请求处理并执行 `cleanup_table(grow_only=true)` 扩容，再继续。

### Table 的去重逻辑

`StringDedup::Table::deduplicate(oop java_string)` 的高层逻辑如下（对应 `stringDedupTable.cpp`）：

```cpp
// src/hotspot/share/gc/shared/stringdedup/stringDedupTable.cpp（JDK 25 结构归纳）
void StringDedup::Table::deduplicate(oop java_string) {
  if (StringTable::shared_entry_count() > 0 && try_deduplicate_shared(java_string)) {
    return;                               // 与 CDS 共享字符串表去重成功
  }
  typeArrayOop value = java_lang_String::value(java_string);
  uint hash_code = compute_hash(value);
  TableValue tv = find(value, hash_code);
  if (tv.is_empty()) {
    install(value, hash_code);            // 表中无相同内容：插入本 value
  } else {
    typeArrayOop found = cast_from_oop<typeArrayOop>(tv.resolve());
    if (found != value) {                 // 内容相同但数组对象不同
      if (deduplicate_if_permitted(java_string, found)) {
        // java_string.value = found，旧数组等待 GC 回收
      } else {
        tv.replace(value);                // 禁止修改该 String，改用当前 value 作为表项
      }
    }
  }
}
```

关键点：

- **表保存的是 `byte[] value` 的弱引用**，不是 String 本身；String 被回收后，其数组若不再被任何 String 共享，会从表中清掉。表使用单独的弱 OopStorage，以便维护 dead 计数、决定扩容/清理。
- **按内容相等去重，不关心 String 的编码/coder**：比较的是 `byte[]` 的字节序列与长度；即使一个 Latin-1、一个 UTF-16 的字节恰好完全一样，也满足共享条件（共享后语义仍由原 String 自己维护的 coder 解释——实现上只共享内容完全相同的 byte[]）。
- **intern 过的 String 受保护**：`StringTable::intern()` 会调用 `StringDedup::notify_intern()`，在 String 上设置 `deduplication_forbidden` 标志；此后它可把自己的 value 加入表，但**不能替换**自己的 value，否则会破坏 C2 对字符串字面量的优化假设（literal 的 value 必须稳定）。
- **构造中的 String 不处理**：`value` 尚未写入时跳过；`shared` 字符串比较时记 `skipped_shared`。
- **表扩容/缩容/清理**：`StringDedup::Config` 维护一组“好尺寸”质数（503, 751, …, 最大约 1.5G 桶），目标负载因子默认 `7.0`，超过 `GrowTableLoad=14.0` 扩容，低于 `ShrinkTableLoad=1.0` 缩容；死项清理阈值为 `dead > CleanupDeadMinimum(100)` 且 `dead > entry_count × CleanupDeadPercent(5%)`。扩容/缩容/清理都是分步的 `Resizer` / `Cleaner` 任务，每次处理一小批后 `yield()`，避免去重线程长时间独占锁或让 GC 线程等待过久。

## Configuration and Observability

### 参数与默认值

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

### 日志与度量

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

### 什么时候值得开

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