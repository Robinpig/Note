> [!IMPORTANT]
> 本篇符号与默认值取 RocksDB v11.14.0（2026-12-02 发布）。

## Introduction

RocksDB 有两个「刹车」，经常被混为一谈：

| 刹车 | 管什么 | 触发时的表现 |
| :--- | :--- | :--- |
| `RateLimiter` | 后台 **IO 速度**（B/s） | 请求拿不到 token → 阻塞等待 |
| `SstFileManager` | 磁盘 **总量与删除节奏** | 超配额 → 写被拒绝；删除排队按速率放行 |

前者调「延迟」，后者保「可用性」。写放大高的库先撞有限速，磁盘小的库先撞有配额，排查时要先分清是哪一种。

![图 1. 限速与配额的区别：读法——上一半是 RateLimiter 的令牌桶与作用域，下一半是 SstFileManager 的空间判定与删除节流](./img/rocksdb-rate-sfm.svg)

## RateLimiter: Token Bucket

工厂函数签名就是默认值的清单：

```text
NewGenericRateLimiter(
    int64_t rate_bytes_per_sec,
    int64_t refill_period_us  = 100 * 1000,   // 100 ms
    int32_t fairness          = 10,
    Mode    mode              = Mode::kWritesOnly,
    bool    auto_tuned        = false,
    int64_t single_burst_bytes= 0)
```

四个必须理解的语义：

- **`refill_period_us` 是「补 token 的粒度」**，不是精度。设 10 MB/s + 100 ms，就是每 100 ms 补 1 MB；设得太大，等待会呈「一阵一阵」，设得太小 CPU 开销上来。
- **`single_burst_bytes = 0` 表示「一次补的量」**。给正值则单次 `Request()` 最多授予这么多；调用方必须自己保证 `bytes <= GetSingleBurstBytes()`。
- **`fairness` 是防饿死参数**。flush 走**高优先级**，压实走**低优先级**；低优先级只有 `1/fairness` 的机会在高压下插队。默认 10 意味着「压实不会被 flush 彻底饿死」，但持续 flush 时压实仍会明显变慢。
- **`auto_tuned` 让速率自己动**。实际速率在 `[rate/20, rate]` 区间内按近期需求收敛——空闲时降到 1/20 省 IO，忙时回到上限。开了它，`GetBytesPerSecond()` 拿到的是**当前值**而不是你设的值。

### 作用范围

头文件写得很直白：**只管 flush 与 compaction，不管 WAL 写**。也就是说，用户线程的 `Put` 不受它限速；你能看到的现象是「写变慢但 WAL 很快」，因为瓶颈在后台攒不动。

`Mode` 决定读/写哪一侧计数：

| 模式 | 行为 |
| :--- | :--- |
| `kWritesOnly`（默认） | 只限写（flush/compaction 的输出） |
| `kReadsOnly` | 只限读（例如压实读输入） |
| `kAllIo` | 读写一起算 |

`Request(..., OpType)` 会用 `IsRateLimited(op_type)` 先判断本次操作是否在该模式下受限，再决定要不要真的去抢 token。

### 两个 API 细节

- `Request()` 拿不到 token 是**阻塞**，不是返回错误——所以它不会让写失败，只会让写变慢。
- `RequestToken(bytes, alignment, pri, stats, op_type)` 会按 `alignment` 折算**实际授予的字节数**（direct IO 要求对齐，授多了浪费、授少了不合规），返回值可能小于请求值。自己实现限速器时，这个接口是最容易做错的一个。

`GetTotalPendingRequests()` 只有 `NewGenericRateLimiter` 返回的实例支持，自定义实现返回 `NotSupported`——别把它当成通用能力。

## SstFileManager: Space Quota

`SstFileManager` 跟踪 SST 与 blob 文件的字节总量，并控制删除节奏。它的接口分成三组：

| 组 | 方法 | 语义 |
| :--- | :--- | :--- |
| 配额 | `SetMaxAllowedSpaceUsage(bytes)` | `0` 关闭；超限后**写被阻塞**（不是立刻报错） |
| 配额 | `SetCompactionBufferSize(bytes)` | 给压实预留余量，避免「刚压完又触顶」的抖动 |
| 判定 | `IsMaxAllowedSpaceReached()` / `...IncludingCompactions()` | 后者把「即将产生的压实输出」也算进去 |
| 观测 | `GetTotalSize()` / `GetTrackedFiles()` | 总占用与逐文件明细 |
| 删除 | `Get/SetDeleteRateBytesPerSecond()` | 删除也限速 |
| 删除 | `Get/SetMaxTrashDBRatio()` / `GetTotalTrashSize()` | 垃圾区占比与体积 |

三个容易踩的语义：

- **它不跟踪 WAL 的体积，但会控制 WAL 的删除速率**。所以「WAL 堆积导致磁盘满」时，配额判定可能是健康的，问题在 WAL 生命周期（见 [Recovery](/docs/CS/DB/RocksDB/Recovery.md)）。
- **`max_allowed_space` 是软上限**：达到后写请求被挂起等待删除腾出空间，而不是立刻失败；如果删除也被限速，就会表现为「卡住」。
- **`SetStatisticsPtr` 让它把删除/配额事件也写进 Statistics**，这是排查「谁在删文件」的入口。

## Delete Pacing

删除节流由 `DeleteScheduler` 承担，工厂默认值全在签名里：

```text
NewSstFileManager(env, fs, info_log, trash_dir, rate_bytes_per_sec,
                  delete_existing_trash, status, max_trash_db_ratio = 0.25,
                  bytes_max_delete_chunk = 64 * 1024 * 1024)
```

| 参数 | 默认 | 作用 |
| :--- | :--- | :--- |
| `rate_bytes_per_sec` | 0（不限） | 删除速率；**同时作用于 WAL 文件** |
| `max_trash_db_ratio` | 0.25 | 垃圾区 > DB 总大小 25% 时不再排队，直接删 |
| `bytes_max_delete_chunk` | 64 MB | 大文件分块 `ftruncate` 逐步缩，而不是一次 unlink |
| `trash_dir` / `delete_existing_trash` | 已废弃 | 传了也没效果，只为兼容旧代码 |

**`bytes_max_delete_chunk` 是这页最危险的一个默认值**：分块删除意味着盘上会短暂存在「被截断的半文件」。这对单实例无害（文件已经不在 Version 里），但对**共享同一份文件的二级实例是致命的**——`OpenAsSecondary` 的注释明确警告「二级读不了被截断的共享 SST」（见 [Secondary_Instance](/docs/CS/DB/RocksDB/Secondary_Instance.md)）。

## Choosing Numbers

| 场景 | 建议 |
| :--- | :--- |
| 线上服务，前台延迟敏感 | `rate_bytes_per_sec` 取「磁盘顺序带宽的 30%~50%」，`auto_tuned = true` |
| 批量导入，前台可让路 | 关掉限速或设很高，靠写停顿（`max_background_jobs`）控节奏 |
| 多实例共用一块盘 | **全局一个** `RateLimiter` / `SstFileManager` 共享给所有 DB，否则各自限额等于没限 |
| 磁盘接近满盘 | `max_allowed_space` 设「可用空间的 80%」，`max_trash_db_ratio` 调低到 0.1 |
| 有二级实例读同一份文件 | `bytes_max_delete_chunk = 0`（整文件删）+ 协调 `DisableFileDeletions()` |

最后一条是硬约束：**只要存在二级实例，就不要让主库分块删文件**。

## 11.x 的变化

- **11.9**：`RateLimiter` 的 `Request` 增加 `OpType` 重载，读写分别计数成为正式能力。
- **11.13**：`max_bgerror_resume_count <= 0` 时 IO 错误升级为硬错误，配合限速时要注意「卡住」与「失败」的区别。
- **11.14**：`SstFileManager` 的上限对 `enable_blob_direct_write` 变成**软约束**（直接写 blob 绕过常规统计），这是实验特性带来的边界变化。

## Pitfalls

- 每个 DB 各建一个 `RateLimiter`：限额变成「每实例 × N」，实际 IO 远超预期。
- 以为限速能压住前台写：它只管 flush/compaction，WAL 写不受限。
- `single_burst_bytes` 设得比单次请求还小：调用方断言失败或请求被无限拆小。
- 开 `auto_tuned` 后又按 `GetBytesPerSecond()` 做容量规划：拿到的是浮动值。
- 主库开了 `bytes_max_delete_chunk` 却挂二级实例：`Corruption` 或文件缺失。
- 把 `max_allowed_space` 当硬限制：它是「软」的，超限表现为阻塞等待。

## Links

- [RocksDB](/docs/CS/DB/RocksDB/RocksDB.md)
- [Write Path](/docs/CS/DB/RocksDB/Write_Path.md)
- [Compaction](/docs/CS/DB/RocksDB/Compaction.md)
- [Secondary Instance](/docs/CS/DB/RocksDB/Secondary_Instance.md)
- [Operations](/docs/CS/DB/RocksDB/Operations.md)

## References

1. [Wiki: Rate Limiter](https://github.com/facebook/rocksdb/wiki/Rate-Limiter)
2. [Wiki: SstFileManager](https://github.com/facebook/rocksdb/wiki/SstFileManager)
3. [Source: include/rocksdb/rate_limiter.h @ v11.14.0](https://github.com/facebook/rocksdb/blob/v11.14.0/include/rocksdb/rate_limiter.h)
4. [Source: include/rocksdb/sst_file_manager.h @ v11.14.0](https://github.com/facebook/rocksdb/blob/v11.14.0/include/rocksdb/sst_file_manager.h)
5. [Source: util/rate_limiter.cc @ v11.14.0](https://github.com/facebook/rocksdb/blob/v11.14.0/util/rate_limiter.cc)
