> [!IMPORTANT]
> 本篇符号、字段与默认值取 RocksDB v11.14.0（2026-12-02 发布）。

## Introduction

开了 BlobDB 之后最常见的两句抱怨是相反的：**「空间不降」** 和 **「后台一直在压实」**。它们来自同一个机制的两端——blob 垃圾回收（GC）。

先把三件事分清，后面所有现象都能归位：

| 事情 | 谁做 | 什么时候 |
| :--- | :--- | :--- |
| 发现垃圾 | 压实过程顺带统计 | 每次压实扫描到 blob 引用时 |
| 决定回收 | 版本层算「哪些 SST 需要被强制压实」 | 每次 `ComputeCompactionScore` |
| 真回收 | 一次普通压实（重写 SST + 搬活 blob） | 后台线程按分数排队 |

关键点：**GC 不是独立的后台任务，它寄生在普通压实上**。没有压实发生，垃圾就一直在。这也解释了为什么空闲库的 blob 空间永远不回收——没有东西触发压实。

![图 1. blob 垃圾的三本账：读法——左边是「写入时记账」，中间是「压实时的流入/流出差分」，右边是「版本层的强制 GC 判定」；垃圾量永远是前两者算出来、第三者消费](./img/rocksdb-blob-gc.svg)

## Three Ledgers

### 写入时：BlobFileMetaData

每个 blob 文件有一份共享元数据（`SharedBlobFileMetaData`）与一份每版本元数据（`BlobFileMetaData`）：

| 字段 | 含义 |
| :--- | :--- |
| `blob_file_number` / `blob_file_size` | 身份与物理大小 |
| `total_blob_count` / `total_blob_bytes` | 写入时的总量 |
| `checksum_method` / `checksum_value` | 整文件校验 |
| `linked_ssts` | **指向本文件的 SST 集合**（反向索引，GC 判定的核心） |
| `garbage_blob_count` / `garbage_blob_bytes` | 已确认的垃圾量 |

`linked_ssts` 是这份元数据里最不显眼、却最关键的一项：要知道「删掉这个 blob 文件会不会影响读」，必须能反查谁还引用它。这个集合随压实结果增量更新——压实输出的 SST 不再引用某文件时，就把它从集合里摘掉。

### 压实中：BlobGarbageMeter

一次压实同时看到**输入**与**输出**，因此能精确算出这次作业新增了多少垃圾：

```text
对每个 blob 文件 f：
  in_flow  += 输入侧引用 f 的 blob 数 / 字节
  out_flow += 输出侧引用 f 的 blob 数 / 字节
  garbage_delta(f) = in_flow - out_flow      （必须 ≥ 0）
```

`BlobInOutFlow` 用 `IsValid()` 断言 `in_flow >= out_flow`——**垃圾量只会增不会减**（除了 GC 搬移）。三个语义细节：

- `AddGarbage(count, bytes)` 等价于「只有流入没有流出」，用于把子压实算出的增量合并进父作业；
- 跨进程压实（compaction service）通过 `ProcessOutFlow(inflow)` 把远端算出的流出量导入本进程；
- `ProcessEntityBlobReferences` 专门处理 wide-column 实体里的 blob 引用——一个实体可以有多个列各指向不同 blob 文件。

算出的增量以 `BlobFileGarbage{blob_file_number, garbage_blob_count, garbage_blob_bytes}` 提交，落进 MANIFEST 的 blob 文件记录里。这是唯一持久化的垃圾信息，所以**重启后 GC 判定不需要重扫数据**。

### 判定时：ComputeFilesMarkedForForcedBlobGC

版本层重算分数时，顺手算出一份「需要强制 GC 的 SST 列表」：

```text
if !(enable_blob_garbage_collection
     && age_cutoff > 0.0 && force_threshold < 1.0)   → 不标记
if blob_files 为空                                     → 不标记
cutoff_count = floor(age_cutoff * blob_files.size())
if cutoff_count == 0                                   → 不标记
sum_garbage / sum_total over 最老 cutoff_count 个文件
if 该比例 < force_threshold                            → 不标记
否则：把「最老那个 blob 文件的 linked_ssts」全部标记，跳过 being_compacted
```

四个判定条件缺一不可，其中两个默认值直接决定「会不会真的回收」：

| 选项 | 默认 | 含义 |
| :--- | :--- | :--- |
| `enable_blob_garbage_collection` | **false** | 总开关，默认关 |
| `blob_garbage_collection_age_cutoff` | **0.25** | 只有最老 25% 的 blob 文件有资格 |
| `blob_garbage_collection_force_threshold` | **1.0** | 合格文件总垃圾率要 ≥ 100% 才强制——即默认几乎不触发 |

所以「开了 `enable_blob_files` 空间仍不降」不是 bug，是**三个默认值的组合结果**。

## Why Only the Oldest

判定只取「最老的那一撮」，而不是「垃圾率最高的那些」，原因在写入模式：blob 文件按写入顺序单调增长文件号，**越老的文件越可能已经被大多数 SST 忘掉**。而 `linked_ssts` 只在还有 SST 引用它时才有内容——最老的文件往往引用最少，删掉它的阻力最小。

注释里给了一个玩具例子（SST 1/2 依赖 blob 10，SST 3 依赖 blob 12）：最老那批是 blob 10、11，于是强制压实 SST 1、2 —— 它们重写后不再引用 blob 10，blob 10 与 11 就能整体删除。

这条策略的代价也很直接：**它不追求最优，只追求可用**。垃圾率 90% 但年轻的文件不会被处理，即使它比老文件更值得回收。

## The Age Cutoff Arithmetic

`cutoff_count = floor(age_cutoff × blob_files.size())` 有两个边界值得记住：

- **文件数太少时 `cutoff_count` 会变成 0**，整个判定直接返回。10 个 blob 文件、默认 0.25 → 2 个；3 个文件 → 0 个，永远不标记。
- 它按**文件个数**而不是字节数切片。`blob_file_size` 不一致时（改过配置），「最老 25% 文件」可能只占很小的字节比例。

因此小库想开 GC，`age_cutoff` 要么调大（如 0.5），要么保证 blob 文件数足够多。

## What GC Actually Does

被标记的 SST 进入普通压实队列，作业开始时带上「本压实要搬 blob」的标记，行为有三点不同：

1. **读 blob**：输入是 SST + 其引用的 blob 内容（`blob_compaction_readahead_size` 默认 0，不预读；顺序扫大 blob 文件时把它调大到 1~2 MB 收益明显）。
2. **搬活 blob**：仍然存活的值写进**新的 blob 文件**，SST 里换成新 `BlobIndex`。于是「回收」其实是「搬家」——旧文件必须等所有引用都消失才可删。
3. **提交垃圾增量**：作业结束把本次产生的 `BlobFileGarbage` 写进 MANIFEST。

搬家的成本常被低估：一个 1 GB 的 blob 文件里如果只有 10% 存活，GC 要读出 1 GB、写出 100 MB。**读放大 = 1/存活率**，这是 GC 比普通压实贵得多的根本原因。

## Tuning

| 目标 | 调什么 | 代价 |
| :--- | :--- | :--- |
| 让 GC 真的跑起来 | `enable_blob_garbage_collection = true`，`force_threshold` 降到 0.3~0.5 | 压实次数上升 |
| 收更年轻的垃圾 | `age_cutoff` 调大到 0.5~0.8 | 单次 GC 的候选变多，与普通压实争抢后台槽位 |
| 降低 GC 读放大 | 提高存活率：减少「大 value 频繁覆盖」，或让 `min_blob_size` 只覆盖真正的大值 | 需要业务侧配合 |
| 加速 GC 读 | `blob_compaction_readahead_size` 调大 | 占用读带宽、影响前台读延迟 |
| 临时强制一次 | `CompactRangeOptions::blob_garbage_collection_policy = kForce` | 只对这次手工压实生效 |
| 临时改年龄线 | `CompactRangeOptions::blob_garbage_collection_age_cutoff ∈ [0,1]` | `< 0` 或 `> 1` 表示沿用列族设置 |

`CompactRangeOptions` 的这两个覆盖项是运维上的实用抓手：`kForce` 绕过 `enable_blob_garbage_collection = false`，可以在不改配置的情况下验证「开了 GC 到底能省多少」。注意 `kDisable` 是反向用法——想排除手工压实对 GC 的干扰时用它。

## Why Space Does Not Drop

按出现频率排序的五个原因：

| 现象 | 判据 |
| :--- | :--- |
| 根本没开 GC | `enable_blob_garbage_collection = false`（默认） |
| 阈值太保守 | `force_threshold = 1.0`，垃圾率必须 100% |
| 没有资格文件 | blob 文件少，`floor(0.25 × N) = 0` |
| 没有压实发生 | 库进入只读/空闲状态，GC 寄生在压实上 |
| 回收了但没删 | 旧 blob 文件仍被别的 SST 引用，`linked_ssts` 不为空 |

最后一条最容易被误判成「GC 不生效」：日志显示 GC 跑过、新 blob 文件写出来了，但旧文件还在——因为还有别的 SST 没被压实过。

## Observability

| 读数 | 用途 |
| :--- | :--- |
| `rocksdb.blob-stats` 属性 | 全部 blob 文件的总量、垃圾量、文件数（最直接的健康度） |
| `rocksdb.live-blob-file-garbage-size` | 当前版本里 blob 垃圾字节总数（专为告警设计的单值属性） |
| `Ticker` 里 blob 相关的读/写计数 | 判断 GC 是否在真的搬数据 |
| 日志中的压实原因 | 强制 GC 会带专门的 reason，可与普通压实区分 |
| `linked_ssts` 大小 | 通过 `BlobFileMetaData` 间接观察：引用集合长期不缩说明上游没压实 |

一条实用判据：**`blob-stats` 的垃圾率持续高于 `force_threshold` 而 GC 不跑**，先查「有没有资格文件」（`cutoff_count` 是否为 0），再查「后台槽位是否被普通压实占满」。

## Version Notes

| 版本 | 变化 |
| :--- | :--- |
| 11.14 | BlobDB 支持远端压实，GC 作业可以带着「本作业禁用 GC」的标记下发；新增 `CompactRangeOptions::skip_missing_blob_files`（离线修复：丢弃引用缺失 blob 文件的值，保留可用的宽列列） |
| 11.11 | `uncompressed_data_size`、`compression_options` 全量落盘到表属性，GC 搬移后仍能核对压缩收益 |
| 11.2 | 修正 blob direct-write 的 flush 记账：flush 期过滤与被覆盖的值现在会正确登记为垃圾 |
| 9.7 | **`force_threshold` 语义定为「合格文件整体的垃圾率」**，不再逐文件判定——换来更好的空间控制与略高的写放大 |
| 较早 | `blob_garbage_collection_policy` / `blob_garbage_collection_age_cutoff` 进 `CompactRangeOptions`，可单次强制或禁用 |

## References

1. [Source: `db/blob/blob_file_garbage.h`](https://github.com/facebook/rocksdb/blob/v11.14.0/db/blob/blob_file_garbage.h)
2. [Source: `db/blob/blob_garbage_meter.h`](https://github.com/facebook/rocksdb/blob/v11.14.0/db/blob/blob_garbage_meter.h)
3. [Source: `db/blob/blob_file_meta.h`](https://github.com/facebook/rocksdb/blob/v11.14.0/db/blob/blob_file_meta.h)
4. [Source: `db/version_set.cc`](https://github.com/facebook/rocksdb/blob/v11.14.0/db/version_set.cc)
5. [Source: `include/rocksdb/advanced_options.h`](https://github.com/facebook/rocksdb/blob/v11.14.0/include/rocksdb/advanced_options.h)
6. [Wiki: RocksDB Wiki](https://github.com/facebook/rocksdb/wiki)
