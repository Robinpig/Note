> [!IMPORTANT]
> 本篇常数与默认值取 LevelDB **1.23**（tag `1.23`，commit `99b3c03`）。

## Introduction

WAL 是 LevelDB 唯一承诺「已确认的写不会丢」的地方，恢复是把这份日志重新翻译成 memtable 与 SST 的过程。它要回答三个问题：**写到一半崩溃怎么办**、**日志里坏了几个字节怎么办**、**MANIFEST 与日志不一致怎么办**。

三者的答案都是「跳过并记录」，而不是「回滚」——因为日志是追加流，跳过一条坏记录等价于「这次写没发生过」，而这恰好与「没提交就崩溃」的语义一致。

![图 1. 从 WAL 到可用库：读法——先读 CURRENT/MANIFEST 定版本，再从最小日志号起按序回放，回放中过大的 memtable 直接落成 L0 文件；修复模式则跳过 MANIFEST，靠扫目录重建](./img/leveldb-recovery.svg)

## Physical Layout

日志文件被切成 32 KiB（`kBlockSize`）的块，每条物理记录带 7 字节头：

| 字段 | 宽度 | 说明 |
| :--- | :--- | :--- |
| CRC32C | 4 | 落盘前 mask，校验范围 = 类型字节 + 本片数据 |
| 长度 | 2 | 小端 16 位，仅本片数据 |
| 类型 | 1 | Full / First / Middle / Last，另有 Zero 表示预分配空洞 |

分片规则只有一条：**放不下就切**。剩余空间不足 7 字节时直接补零跳到下一块，宁可浪费几个字节也不写跨块的头。

CRC 只覆盖「类型 + 数据」而不覆盖长度，是个有意为之的取舍：长度字段本身损坏时校验依然可能通过，所以读侧必须独立判「长度是否越过缓冲区」——这就是下一节的第一条防线。

## Reader and Corruption

`log::Reader` 的处理顺序，决定了各种损坏的最终表现：

| 现象 | 处理 | 结果 |
| :--- | :--- | :--- |
| 剩余不足 7 字节且未到 EOF | 丢弃尾部、读下一块 | 静默继续 |
| 剩余不足 7 字节且已到 EOF | 视为写者死在头中间 | 静默 EOF，不报损坏 |
| `7 + 长度 > 缓冲区` 且未到 EOF | 丢弃整块剩余 | 报「bad record length」，返回坏记录 |
| `7 + 长度 > 缓冲区` 且已到 EOF | 视为写者死在载荷中间 | 静默 EOF |
| 类型 Zero 且长度为 0 | 直接跳过 | 不报损坏（预分配空洞） |
| CRC 不匹配 | **丢弃整块剩余** | 报「checksum mismatch」 |

最后一行的处理值得单独说：CRC 不匹配时不能只跳这一条，因为「长度」可能才是坏的那个——如果相信它，后面可能正好落在某段真实数据的中间，把它误当成一条合法记录。所以 LevelDB 选择把整块剩下的字节全扔了，从下一块重新对齐。

逻辑记录层面还有一层拼装状态机：

| 读到的类型 | 状态 | 处理 |
| :--- | :--- | :--- |
| Full | 任何 | 直接返回，若正在拼装则报「partial record without end」 |
| First | 任何 | 开始拼装，清空 scratch |
| Middle | 未在拼装 | 报「missing start of fragmented record」 |
| Last | 未在拼装 | 报同上；在拼装则拼接后返回 |
| 坏记录 | 正在拼装 | 报「error in middle of record」，丢弃已拼接部分 |
| EOF | 正在拼装 | 静默丢弃整条逻辑记录（写者死于记录中间） |

这套规则保证的是一件事：**半条记录永远不会被当成完整记录写进 memtable**。

## Recovery Order

正常打开（非修复）的恢复顺序固定：

1. `LockFile` 拿 `LOCK`，并发打开立刻失败；
2. 无 `CURRENT` 时按 `create_if_missing` 决定新建还是报错；
3. `VersionSet::Recover` 读 `CURRENT` → 读 `MANIFEST` → 重放出当前版本（文件集合、日志号、最后序号）；
4. 扫目录，把 `number >= LogNumber`（或等于 `PrevLogNumber`）的 `.log` 收集起来并**排序**；
5. 校验「版本里引用的文件都在」——缺一个就 `Corruption` 拒绝打开；
6. 按日志号从小到大逐个 `RecoverLogFile`；
7. `LastSequence < max_sequence` 时把后者写回版本集。

第 5 步是最容易被忽略的一道闸：MANIFEST 说存在的 SST 必须真的存在，否则打开直接失败而不是「少几个文件继续跑」——因为缺失就意味着数据静默丢失。

## Replaying a Log

`RecoverLogFile` 的逻辑比想象中简单，几个细节决定了它的行为边界：

| 细节 | 行为 |
| :--- | :--- |
| 校验和 | 即使 `paranoid_checks = false` 也强制开启，理由是坏记录会导致「整批提交被跳过」，而不是把错数据（如异常大的序号）带进库 |
| 损坏上报 | `paranoid_checks = true` 时把状态置为损坏并中止；否则只在 `LOG` 里记一行「dropping N bytes」 |
| 记录太短 | 小于 12 字节（`WriteBatch` 头都放不下）直接丢弃并继续 |
| 回放目标 | 新建一个 `MemTable`，逐条 `InsertInto`，序号取批头 + 条数推最大值 |
| 中途落盘 | memtable 超过 `write_buffer_size` 就**不切换 memtable**，而是直接 `WriteLevel0Table` 落成 L0 文件，然后新建一个继续读 |
| 日志复用 | `reuse_logs` 且是最后一个日志且一次都没落盘时，以追加模式重新打开该日志继续写，省掉一次「新建日志 + 立即 flush」 |

「回放中途落盘」这条区分了恢复与正常运行：正常写入靠「冻结 memtable + 后台 flush」，恢复时没有后台线程可用，于是同步落盘、然后换一个空 memtable 继续。

## Repair

`RepairDB` 走的是完全不同的哲学：**不相信 MANIFEST，只相信目录里能打开的文件**。

| 步骤 | 动作 |
| :--- | :--- |
| 1 | 扫目录：`MANIFEST-*` 收进清单，其余按编号判断 `.log` / `.ldb`，并更新「下一个可用文件号」 |
| 2 | 逐个把 `.log` 转成 `.ldb`（`ConvertLogToTable`），失败的日志只记日志、不中止 |
| 3 | 逐个打开 `.ldb` 并**从头遍历一遍**：读不出 footer 的文件整体丢弃，能打开则逐键解析，重建 `smallest`/`largest`/`max_sequence`；不可解析的键跳过 |
| 4 | 所有存活文件**一律放进 L0**（源码里的 `TODO(opt): separate out into multiple levels` 至今未做），写 `LogNumber = 0`、`NextFile`、`LastSequence = max` 后生成新的 MANIFEST |
| 5 | 打印「recovered N files; M bytes. Some data may have been lost.」 |

关键取舍在第 3 步：`.ldb` 的元数据（索引块、过滤块）来自 footer，而 footer 在文件末尾——一个被截断的表连 footer 都没有，只能整文件丢弃。所以修复的代价通常是**丢掉最后写入的那部分数据**，而不是「恢复全部」。第 4 步也不做分层：修好的库一开始是「一堆 L0 文件」，需要后续压实才能恢复形状。

被丢弃的东西不会被删除，而是移到 `lost/` 子目录：修复是「另建一份能用的账本」，原件保留给人取证。

## Write vs Recovery Asymmetry

同一个字节流，写侧与读侧的假设并不对称：

| 维度 | 写侧 | 恢复侧 |
| :--- | :--- | :--- |
| 记录完整性 | 由 `sync` 决定是否等 fsync | 由 CRC + 状态机保证「不吞半条」 |
| 出错处理 | 无（写失败即报错给调用方） | 跳过、记账、继续 |
| 顺序依赖 | 追加即有序 | 依赖「日志号排序」重建顺序 |
| 一致性锚点 | `LogAndApply` 的原子提交 | `CURRENT` 指向的 MANIFEST |

这也解释了为什么 `paranoid_checks` 只影响「是否把损坏升级为拒绝打开」：数据正确性由「跳过坏记录」保证，而「要不要因为坏记录而拒绝服务」是运维策略。

## Pitfalls

- **以为 `paranoid_checks = false` 就不校验了**：恢复时始终校验 CRC，只是不把它变成致命错误。
- **把 `LOG` 当成 WAL 去分析**：`LOG` 是给人看的文本日志，WAL 是 `NNNNNN.log`；前者与恢复无关。
- **崩溃后手动删 `.log` 想「清干净」**：日志里是已确认但尚未落盘的写，删了就是丢数据；要清就让它自然回放或走修复。
- **恢复慢时怀疑压实**：恢复期不跑后台压实，慢的原因是「回放 + 同步落盘」以及启动时的 `RemoveObsoleteFiles` 扫目录。
- **以为 `RepairDB` 能恢复全部数据**：它只保留「能完整打开」的表，被截断的文件整体进 `lost/`。

## Links

- [LevelDB](/docs/CS/DB/LevelDB/LevelDB.md)
- [Write_Path](/docs/CS/DB/LevelDB/Write_Path.md)
- [Read_Path](/docs/CS/DB/LevelDB/Read_Path.md)
- [Versions_and_Compaction](/docs/CS/DB/LevelDB/Versions_and_Compaction.md)
- [Cache_And_TableCache](/docs/CS/DB/LevelDB/Cache_And_TableCache.md)

## References

- 源码：`db/log_format.h`、`db/log_writer.cc`、`db/log_reader.cc`、`db/db_impl.cc`（`Recover` / `RecoverLogFile`）、`db/repair.cc`、`db/version_set.cc`（`Recover`）（v1.23）
- 设计文档：`doc/impl.md`（「Recovery」一节）
- Wiki: LevelDB Wiki → https://github.com/google/leveldb/wiki
