> [!IMPORTANT]
> 本篇符号与默认值取 RocksDB v11.14.0（2026-12-02 发布）。

## Introduction

RocksDB 不直接调 `open` / `pread`。它把所有系统调用折成两个抽象：

- **`Env`**：时间（`NowMicros`）、线程与调度、限速优先级——「谁来跑、跑多久、算谁的账」；
- **`FileSystem`**：文件与目录的创建、读写、同步、枚举——「怎么落到文件」。

两者之间不是继承关系，而是**参数传递关系**：每一次文件调用都带一个 `IOOptions`，把这次 IO 的意图（超时、活动类型、限速优先级、是否要强校验重读）说清楚。默认实现叫 `DefaultFileSystem`，通过 `FileSystem::kDefaultName()` 暴露；`Env` 的单例入口是 `Env::Default()`。

![图 1. Env 与 FileSystem 的交接面：读法——上半是「谁管什么」，中间是每次调用都要带的意图，下半是四个直连 IO 开关与异步读的位置](./img/rocksdb-env-fs.svg)

## Who Owns What

| 抽象 | 负责 | 不负责 |
| :--- | :--- | :--- |
| `Env` | 时钟、线程池、`IOPriority` 定义、后台作业调度 | 具体文件读写 |
| `FileSystem` | 文件/目录的句柄、读写、`fsync`、`GetChildren`、`ReadAsync` | 线程、限速器实现 |
| `EnvWrapper` | 包裹一个已有 `Env` 做改写 | 新增语义 |

四个文件句柄角色分工明确，混用会直接出错：

| 类 | 用途 |
| :--- | :--- |
| `FSDirectory` | 目录句柄：`Fsync`、`Close`，以及 btrfs 那类「目录 fsync 会被跳过」的补偿 |
| `FSSequentialFile` | 顺序读（WAL 回放、压实输入扫描） |
| `FSRandomAccessFile` | 随机读（数据块、索引块），也是 `ReadAsync` / `MultiRead` 的落点 |
| `FSWritableFile` | 追加写（WAL、SST 输出），带 `Sync` / `Flush` / `RangeSync` |

## IOOptions

`IOOptions` 是一份「这次 IO 想怎样」的说明，全部是提示、实现可以不保证：

| 字段 | 默认 | 含义 |
| :--- | :--- | :--- |
| `timeout` | 0 | 微秒级截止时间；文件系统不支持就退化为尽力而为 |
| `prio` | `kIOLow` | **已废弃**，仅保留兼容 |
| `rate_limiter_priority` | `IO_TOTAL` | 计入**文件系统层**限速器的优先级；RocksDB 内部限速器不看它 |
| `type` | `kUnknown` | 数据类型（数据块 / WAL / MANIFEST 等） |
| `io_activity` | `kUnknown` | 这次 IO 属于哪条业务路径，见下 |
| `force_dir_fsync` | false | 强制目录 fsync（部分文件系统会省掉） |
| `do_not_recurse` | false | `GetChildren` 只列当层、不下钻 |
| `verify_and_reconstruct_read` | false | 上次读判为损坏，要求从冗余副本重建并校验 |
| `property_bag` | 空 | 对 RocksDB 不透明的键值约定，供直接用 FileSystem 的应用传参 |

`Env::IOPriority` 取值是 `IO_LOW = 0`、`IO_MID`、`IO_HIGH`、`IO_USER`、`IO_TOTAL = 4`。高优先级的写入（比如 WAL）用 `IO_USER`，后台压实走低优先级，这是「前台不被后台挤死」的第一层保障。

### IOActivity 为什么重要

`io_activity` 是**归因**用的：同一条 `pread`，是 flush 触发的、压实触发的、还是用户 Get 触发的，决定了它落到哪个统计桶、算谁的限速额度。v11.14.0 的枚举已经有 12 个公开值：

| 值 | 含义 |
| :--- | :--- |
| `kFlush` / `kCompaction` | 后台刷写 / 压实 |
| `kDBOpen` | 打开库（MANIFEST、OPTIONS 回放） |
| `kGet` / `kMultiGet` | 点查 |
| `kDBIterator` | 迭代器读 |
| `kVerifyDBChecksum` / `kVerifyFileChecksums` | 全库 / 单文件校验 |
| `kGetEntity` / `kMultiGetEntity` | 宽列实体读 |
| `kGetFileChecksumsFromCurrentManifest` | 从当前 MANIFEST 取校验和清单 |
| `kLazyResolve` | 延迟解析宽列里的 blob 字节（`GetEntityLazy`） |
| `kCustomIOActivity80…` | 0x80 起留给用户自定义 |

`0x7F` 之前是公开 API 的保留区间，加新值必须同步维护 `IOActivityToString`——这解释了为什么它是枚举而不是自由字符串。

## FileOptions and Contracts

`FileOptions` 继承 `EnvOptions`，再加三样东西：

- `io_options`：一次打开时的默认 IO 意图；
- `open_contract`：调用方对「我以后怎么用这个文件」的**承诺**；
- `handoff_checksum_type`：默认 `kCRC32c`，跨进程/跨服务交接时的校验算法。

`FileOpenContract` 是位标志，目前两个：

| 值 | 承诺 |
| :--- | :--- |
| `kNoReopenForWrite` | 不会用 `ReopenWritableFile` 改写/追加/截断；持久化另走 `SyncFile` |
| `kNoReadersWhileOpenForWrite` | 写句柄打开期间不会同时开读句柄 |

文件系统一旦发现调用方违反了承诺，必须返回非 OK 或保住自己原本的合法语义，**不允许把未定义数据暴露出去**。`HasFileOpenContract()` 就是实现侧做这个检查的工具函数。

目录侧的契约单列成 `DirFsyncOptions`，带 `FsyncReason`：`kNewFileSynced`、`kFileRenamed`、`kDirRenamed`、`kFileDeleted`、`kDefault`；改名场景还会带上 `renamed_new_name`。原因分得这么细，是因为「新建文件后 fsync 目录」和「改名后 fsync 目录」在某些文件系统上的代价差一个数量级。

## Direct IO Matrix

四个开关各管一段，别当成一个：

| 选项 | 默认 | 作用范围 | 关键约束 |
| :--- | :--- | :--- | :--- |
| `use_direct_reads` | false | 用户读 + 压实读，全部 O_DIRECT | 与 mmap 读互斥 |
| `use_direct_io_for_compaction_reads` | false | **只**压实输入 | 用户读仍走缓冲；与 `allow_mmap_reads` 同时开会被 `DB::Open` 拒 |
| `use_direct_io_for_flush_and_compaction` | false | 写侧：flush 与压实输出 | 常与上面那个成对出现 |
| `allow_mmap_reads` | false | 读走 mmap，零拷贝、不进块缓存 | 每次读都校验（若开了 `verify_checksums`）；32 位系统不建议 |
| `allow_mmap_writes` | false | 写走 mmap | **开了之后 `SyncWAL()` 就不可用** |

`use_direct_io_for_compaction_reads`（v11.5.0 引入）值得单独说，因为它解决的是一个很具体的问题：压实的顺序扫会把用户热读的页缓存冲掉。打开后压实输入改开短命的 O_DIRECT 读句柄，用户读仍用缓存。代价是：

- 只对**压实输入**生效；blob 文件读、`paranoid_file_checks` 的输出校验仍走缓冲；
- 这些临时句柄绕过 TableCache、不计入 `max_open_files`；L0 会一次开全部重叠输入，子压实多时要注意 `RLIMIT_NOFILE`；
- 每个输入文件每次压实都重开，`NO_FILE_OPENS` / `TABLE_OPEN_IO_MICROS` 会涨；
- 同一 SST 可能同时被缓冲句柄（用户读）和 O_DIRECT 句柄（压实扫）打开，现代 Linux 没问题。

还有一个**探测行为**必须知道：在不支持 O_DIRECT 的文件系统（例如 tmpfs）上，`DB::Open` 会拿 MANIFEST 试开一次 O_DIRECT 然后失败。而探测只看库目录所在文件系统——如果 SST 通过 `db_paths` / `cf_paths` 放在别的没有 O_DIRECT 的盘上，Open 会成功，直到第一次压实才炸。

## Readahead

`compaction_readahead_size` 默认 2 MB。它不是一个「设了就对所有读生效」的旋钮，而是通过 `FileSystem::OptimizeForCompactionTableRead` 这个钩子转成具体的 `FileOptions`——谁实现 FileSystem，谁就在这个钩子里决定压实读的预读与 `use_direct_reads` 取值。

v11.5.0 修过一次典型一致性 bug：Posix 的覆写忽略了基类实现，把返回的 `use_direct_reads` 和 Linux 读预读上限都按传入的 `FileOptions` 算，而不是按 `DBOptions` 算。结果是在同一套配置下，压实输入读的直连开关可能被静默忽略。

## Async Read

异步读在 RocksDB 里经历了三代接口，理解顺序比记住名字更重要：

| 代际 | 接口 | 谁负责完成 |
| :--- | :--- | :--- |
| 第一代 | `FSRandomAccessFile::ReadAsync(cb)` + `FileSystem::Poll()` | 调用方轮询，完成时回调 |
| 第二代 | `FSRandomAccessFile::SubmitReadAsync()` | 文件系统自己保证最终回调；返回「是否真的走了异步」 |
| 第三代 | `DB::GetAsync()` / `DB::MultiGetAsync()` + 协程 | 读路径挂起，读执行器线程去干别的，完成后回调应用 |

配套的开关与坑：

- `read_io_executor_threads`（v11.9.0）：抬高共享读执行器的线程上限；**打开库只会抬不会降**；
- `FILE_SUBMIT_ASYNC_READ_FALLBACK`：统计「想异步、结果退回同步」的次数，是判断文件系统到底支不支持的第一手指标；
- 异步路径的缓冲区对齐很脆：v11.6.0 修的就是「已对齐 + 调用方自带 buffer」时把空指针交给下层异步读（io_uring 报 `EFAULT`），表现为 direct-IO 库上异步预取的迭代器偶发失败；
- v11.14.0 起，异步读也计入 `rate_limiter`：**文件系统接受请求时**记一次账，不再只算同步路径。`MultiGet` 读 direct-IO 文件的数据块改走 `ReadAsync`，每块单独对齐、不再与相邻读合并。

## 11.x 的变化

- **11.5**：`use_direct_io_for_compaction_reads` 上线；`OptimizeForCompactionTableRead` 的一致性修复。
- **11.6**：`ReadAsync` 空缓冲指针 bug 修复。
- **11.9**：`SubmitReadAsync` 改为返回是否走异步；`read_io_executor_threads` 与 `FILE_SUBMIT_ASYNC_READ_FALLBACK` 出现。
- **11.10**：延迟宽列读带来 `IOActivity::kLazyResolve`，把「调用返回后再发生的读」单独归因。
- **11.12**：外部表读取器拿到协程化的 `SubmitReadAsync` 能力。
- **11.14**：异步读计入限速；`MultiGet` 的 direct-IO 块读异步化；新增 `SetAsyncReadCPUTimeEnabled()`，把异步/协程读的 CPU 时间记进 `PerfContext::get_cpu_nanos`。

## Pitfalls

- 把 `IOOptions::prio` 当有效旋钮：它已废弃，真正生效的是 `rate_limiter_priority` 与 `Env::IOPriority`。
- 以为 `rate_limiter_priority` 会进 RocksDB 内部限速器：它只服务于**文件系统层**的限速器。
- 同时开 `use_direct_io_for_compaction_reads` 与 `allow_mmap_reads`：`DB::Open` 直接拒。
- 在 tmpfs 上开直连：Open 阶段拿 MANIFEST 探测就失败；多路径库要注意探测只覆盖库目录所在盘。
- 开了 `allow_mmap_writes` 还指望 `SyncWAL()`：不可用。
- 只开 `use_direct_io_for_compaction_reads` 却期待 `NO_FILE_OPENS` 不变：它会涨，且句柄不占 `max_open_files`，要盯 `RLIMIT_NOFILE`。
- 自己实现 FileSystem 却不实现 `kVerifyAndReconstructRead`：`verify_and_reconstruct_read` 提示会被静默忽略。
- 认为异步读「不计费」：11.14 起它一样吃限速额度。

## Links

- [RocksDB](/docs/CS/DB/RocksDB/RocksDB.md)
- [Read Path](/docs/CS/DB/RocksDB/Read_Path.md)
- [Write Path](/docs/CS/DB/RocksDB/Write_Path.md)
- [RateLimiter and SstFileManager](/docs/CS/DB/RocksDB/RateLimiter_And_SstFileManager.md)
- [Iterators](/docs/CS/DB/RocksDB/Iterators.md)

## References

1. [Source: include/rocksdb/file_system.h @ v11.14.0](https://github.com/facebook/rocksdb/blob/v11.14.0/include/rocksdb/file_system.h)
2. [Source: include/rocksdb/env.h @ v11.14.0](https://github.com/facebook/rocksdb/blob/v11.14.0/include/rocksdb/env.h)
3. [Source: include/rocksdb/options.h @ v11.14.0](https://github.com/facebook/rocksdb/blob/v11.14.0/include/rocksdb/options.h)
4. [Wiki: RocksDB Env](https://github.com/facebook/rocksdb/wiki/RocksDB-Env)
