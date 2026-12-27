> [!IMPORTANT]
> 本篇符号、默认值取 RocksDB v11.14.0（2026-12-02 发布）。

## Introduction

[Recovery](/docs/CS/DB/RocksDB/Recovery.md) 讲的是「崩溃后怎么把数据复原」；本篇只讲**另半个问题：从 `DB::Open` 返回到「真正可服务」之间发生了什么**，以及那些不恢复数据却决定开库快慢、成败的步骤。

两者分工很明确：

| 关注点 | 归属 |
| :--- | :--- |
| 怎么用 MANIFEST 重建文件账、怎么按 `wal_recovery_mode` 重放 WAL、`best_efforts_recovery` 的取舍 | [Recovery](/docs/CS/DB/RocksDB/Recovery.md) |
| 参数校验、目录与锁、新库还是旧库、文件号与 OPTIONS 号修正、收尾顺序、成本构成 | 本篇 |

之所以要拆开，是因为开库的故障点分布很不均匀：**恢复逻辑出问题表现为「读不到数据」，收尾顺序出问题表现为「开得慢」「开完就卡」「后台一直在删文件」**——后者往往被误判成存储故障。

![图 1. 开库的五个阶段与收尾顺序：读法——上排是「校验 → 准备 → 定身份 → 定账本 → 定未落盘」，下排是收尾七步，箭头标出「谁必须先于谁」](./img/rocksdb-open.svg)

## Phase 0: Validate

进入任何 IO 之前先做三轮检查，顺序有讲究：

1. `ValidateCompactionFilterOptions(cf.options)`：否掉不可能的压实过滤器组合（如 `kMergeBeforeFilter` 与用户定义时间戳、两阶段提交、stacked BlobDB 互斥）。
2. `ValidateOptionsByTable(db_options, column_families)`：跨列族的一致性约束。
3. `ValidateOptions(db_options, column_families)`：单个选项的取值范围与相互依赖。

三轮都只读内存，所以配置错误在毫秒级暴露。判据上有个实用推论：**同一个目录在 A 机器能开、B 机器报 `Invalid argument`，先怀疑配置而不是磁盘**——磁盘问题几乎不会走到 Phase 0 之后才报参数错误。

## Phase 1: Prepare

建 `DBImpl`、开 info log、创建目录，然后拿锁：

| 目录 / 文件 | 何时创建 | 用途 |
| :--- | :--- | :--- |
| `wal_dir` | 无条件 | WAL 落点，可与库目录分盘 |
| `db_paths[*].path`、`cf_paths[*].path` | 无条件 | 多盘部署时 SST 的落点 |
| `archive/` | 无条件 | 归档 WAL（`WAL_ttl_seconds` 场景） |
| `SessionTmpDir` | 仅 `use_session_tmp_dir_for_remote_compaction` | 远端压实的会话级临时目录，必须早于任何压实作业 |
| `LOCK` | 无条件 | 单写者保证 |

两个容易忽略的语义：

- **自动恢复只在单路径部署时启用**。多路径时「空间不足」无法判断该清哪块盘，自动恢复容易变成乱删，因此只在 `paths.size() <= 1` 时 `EnableAutoRecovery()`。
- `LOCK` 冲突报的是 `IO error: lock hold by current process` 一类，**不是**「库被占用」这种业务错误；同进程重复 `Open` 也会撞上。

## Phase 2: Identity

判定只用两个信号：`CURRENT` 是否存在；`best_efforts_recovery` 为真时改为「目录里有没有非空 MANIFEST」。三种结局：

| 状态 | 动作 |
| :--- | :--- |
| 无 `CURRENT` / 无非空 MANIFEST | `create_if_missing ? NewDB() : InvalidArgument` |
| 存在且 `error_if_exists = true` | `InvalidArgument` |
| 存在 | 进入账本重建 |

`NewDB()` 只造极小的几个文件：空 MANIFEST、`CURRENT`、`IDENTITY`。随后 `SetupDBId` 让 IDENTITY 与 MANIFEST 里的 `db_id` 一致——**不一致通常意味着目录被整体复制过**（`cp -r`、快照克隆、容器镜像打包），这是「两个实例互相覆盖」这类事故的源头。`write_identity_file = false` 时，开库成功后会主动删掉 IDENTITY 以免留下误导性的旧 ID。

## Phase 3: Ledger Repairs

账本重建本身由 [Recovery](/docs/CS/DB/RocksDB/Recovery.md) 覆盖，本篇只补三个**紧接着发生、却常被当成「恢复失败」的修正动作**：

| 动作 | 为什么必须有 |
| :--- | :--- |
| `MaybeUpdateNextFileNumber` | 崩溃可能留下「号已分配、但没记进 MANIFEST」的文件，不复用它们才能避免覆盖 |
| `ResolveOptionsFileNumber` | 11.13 起 MANIFEST 显式记录 `OPTIONS-<n>` 号；恢复时据此确定「当前配置是哪一份」，并删掉更老的 OPTIONS |
| `AddDirectories` | 每层目录的 `FSDirectory` 句柄要先建立，否则后续 `fsync` 目录没有对象可用 |

还有一处内存侧的准备：恢复开始前会先把各列族的 `max_total_in_memory_state_` 算出来，因为 WAL 重放过程要用它判断「是否该提前 flush 以免恢复期 OOM」。

## Phase 4: WAL 的两件小事

重放规则看 [Recovery](/docs/CS/DB/RocksDB/Recovery.md)。这里只记两个开库特有的细节。

### 那条 dummy 记录

恢复完成后，新 WAL 的第一条记录是一条**空 `WriteBatch`**，序号等于 `recovered_seq`，写完立刻 fsync。原因是 `kPointInTimeRecovery` 依赖「损坏日志之后的第一条记录序号 = 上一条 + 1」来区分「文件中间损坏」与「损坏后残留」；而两阶段提交下序号本身有空洞。这条 dummy 记录把连续性线索显式钉住，让下一次崩溃时的判定仍然成立。

### `async_wal_precreate`

11.3 起的实验选项：把「下一个 WAL 文件的创建」提前到后台线程，降低前台 WAL 轮转的延迟。它与 WAL 回收（recycle）语义冲突——回收要复用旧文件，预创建要新文件——所以**开启回收时该选项被 sanitize 成 false**。

## Phase 5: Become Serviceable

恢复成功后，收尾顺序如下（顺序本身是语义的一部分）：

| 步骤 | 关键点 |
| :--- | :--- |
| `LogAndApplyForRecovery` | 一条 VersionEdit 固化本次恢复结论：db_id、文件号、OPTIONS 号 |
| 缺失列族 | 仅 `create_missing_column_families` 为真才建；返回的 handle **按调用方 descriptor 顺序**排列 |
| 每列族 `InstallSuperVersionForConfigChange` | 建第一版 `SuperVersion`；此后读路径才可用 |
| `WriteOptionsFile` | 写一份 `OPTIONS-<n>`；失败按 `fail_if_options_file_error`（默认 **true**）决定是否让开库失败 |
| `TrackExistingDataFiles` | 把已有文件登记进 `SstFileManager`；**必须早于任何删除**，否则 `max_trash_db_ratio` 失效、删除不受限速 |
| `ReserveDiskBuffer(max_write_buffer_size)` | 预留磁盘余量；空间紧张时先停写，避免产生一堆小 L0 |
| 清理 `.trash` → `DeleteObsoleteFiles()`（全扫） | 上一次崩溃可能留下垃圾；全扫是「开库慢」的第二大来源 |
| `MaybeScheduleFlushOrCompaction` | 恢复期攒下的 L0 才开始排队 |
| `ScheduleAsyncFileOpening` | 仅 `open_files_async`（11.1）：SST 校验挪后台，失败以 `kAsyncFileOpen` 背景错误暴露 |
| `StartPeriodicTaskScheduler` / `RegisterRecordSeqnoTimeWorker` | 周期统计与序号-时间映射的维护 |

最后还有一次 WAL 刷写与 fsync：**「可服务」的时刻等于「日志已落盘」的时刻**，不是「函数返回」的时刻。若 `persist_options_status` 失败而 `fail_if_options_file_error` 为真，开库整体失败——这条保护防止「跑起来了但配置没落地」。

## Cost Model

```text
T ≈ MANIFEST 回放（∝ 账本大小）
  + WAL 重放（∝ 未落盘数据量）
  + 全量废弃文件扫描（∝ 目录内文件数）
```

各项对策完全不同：

| 想缩短 | 手段 | 副作用 |
| :--- | :--- | :--- |
| 账本项 | `optimize_manifest_for_recovery`；避免频繁小 `SetOptions` | 优化后 MANIFEST 可读性下降 |
| WAL 项 | 定期 flush、控制 `max_total_wal_size`、`avoid_flush_during_shutdown` 之外尽量 flush 再停 | 恢复后仍有一批 WAL 撑内存（若反过来设 `avoid_flush_during_recovery`） |
| 扫描项 | 减少目录内文件数（合并小文件、控制 L0 文件数） | 与写入模式绑定，难短期改善 |
| 感知延迟 | `open_files_async`（11.1） | 首批读可能撞上 `kAsyncFileOpen` 错误 |

一条经验阈值：**开库超过 30 秒且日志停在 `Recovering`，先看 WAL 总量；若是 `DeleteObsoleteFiles` 之后才慢，先看目录文件数**。两类问题的观测量完全不同——前者是字节，后者是 inode。

## Error Surfaces

| 报错 | 阶段 | 常见根因 |
| :--- | :--- | :--- |
| `Invalid argument` 类（选项） | Phase 0 | 组合非法、设备相关的选项不一致 |
| `IO error: lock hold ...` | Phase 1 | 同进程重复打开；上一个实例未释放 |
| `Corruption: CURRENT file does not end with newline` | Phase 2 | 目录被复制/截断、盘故障 |
| `Corruption: no meta-nextfile entry` | Phase 3 | MANIFEST 损坏；需 repair 或 best-efforts |
| `DB::Open() failed --- Unable to persist Options file` | Phase 5 | 目录只读、配额耗尽、inode 用尽 |

`NotSupported on read-only DBs` 也属于这一类：只读实例（Secondary、FOLLOWER、`OpenForReadOnly`）不支持 live tuning 一类会改状态的操作——这条限制在 Phase 0 之外、由能力检查给出。

## Version Notes

| 版本 | 变化 |
| :--- | :--- |
| 11.13 | MANIFEST 跟踪 OPTIONS 文件号；旧 OPTIONS 清理与配置一致性在此收敛 |
| 11.6 | 修 `ReadAsync` 空指针，异步读在恢复期也可用 |
| 11.3 | 新增 `async_wal_precreate`（与 WAL 回收互斥）；只读开库容忍空 WAL |
| 11.1 | 新增 `open_files_async`；`enforce_write_buffer_manager_during_recovery` 默认 **true**（恢复期 MemTable 也计入共享预算） |

## References

1. [Source: `db/db_impl/db_impl_open.cc`](https://github.com/facebook/rocksdb/blob/v11.14.0/db/db_impl/db_impl_open.cc)
2. [Source: `db/db_impl/db_impl_files.cc`](https://github.com/facebook/rocksdb/blob/v11.14.0/db/db_impl/db_impl_files.cc)
3. [Source: `include/rocksdb/options.h`](https://github.com/facebook/rocksdb/blob/v11.14.0/include/rocksdb/options.h)
4. [Source: `db/version_set.cc`](https://github.com/facebook/rocksdb/blob/v11.14.0/db/version_set.cc)
5. [Wiki: RocksDB Wiki](https://github.com/facebook/rocksdb/wiki)
