> [!IMPORTANT]
> 基线：Oracle AI Database 26ai（文档 Release 26，2026-10 更新）。

## Instance = SGA + Background Processes

Oracle 里的「实例」和「数据库」是两个东西，这条边界是理解后面一切的前提：

- **实例**（instance）＝ 一块共享内存（SGA）+ 一组后台进程。它只活在内存里，重启即消失。
- **数据库**（database）＝ 磁盘上的三类文件：数据文件（datafile）、控制文件（control file）、在线重做日志（online redo log）。
- 实例挂载数据库，才能对外提供服务。RAC 下**多个实例同时挂载同一个数据库**，这是它和 MySQL「一实例一数据目录」最根本的差别。

启动分三步，每一步读的东西不同，这也是排查「启不来」的第一分界线：

| 阶段 | 读什么 | 读不到时的典型报错 |
|------|--------|--------------------|
| `startup nomount` | 参数文件（spfile / pfile） | ORA-01078、LRM-00109 |
| `startup mount` | 控制文件 | ORA-00205 |
| `startup`（open） | 数据文件 + 在线 redo | ORA-01113、ORA-00313 |

所以「nomount 能起、mount 起不来」＝控制文件问题；「mount 能起、open 起不来」＝数据文件或 redo 问题。这条判断不需要看任何日志就能先把范围砍一半。

## SGA：六块必需的 + 两块可选的

SGA 在实例启动时一次性分配、关闭时整块归还，所有服务进程与后台进程共享。除 redo log buffer 外，各组件以 **granule** 为单位分配（大小由平台和 SGA 总量决定，常见 4MB / 16MB 两档）——这解释了一个常见现象：改 `sga_target` 时实际生效值总被「凑整」到 granule 的整数倍。

| 组件 | 装什么 | 出问题时的表象 |
|------|--------|----------------|
| Database Buffer Cache | 数据块的副本（行格式） | 物理读高、`db file sequential/scattered read` 等待 |
| Shared Pool | 解析后的 SQL / PL/SQL、数据字典缓存、结果缓存 | 硬解析高、ORA-04031、latch/mutex 争用 |
| Redo Log Buffer | redo 条目（环形缓冲） | `log buffer space` 等待、log file sync 变长 |
| Large Pool | RMAN 备份缓冲、共享服务器会话内存、并行执行消息缓冲 | 配小了备份变慢、并行查询报错 |
| Java Pool | JVM 中会话相关的 Java 代码与数据 | 用 Java 存储过程时才需要关注 |
| Fixed SGA | 内部管理区（进程间通信、锁信息） | 大小由 Oracle 决定，不可手调 |
| In-Memory Area（可选） | IM 列存（列格式副本） | 需 In-Memory 选件；没开就没有这块 |
| Memoptimize Pool（可选） | `MEMOPTIMIZE FOR READ` 表的高速缓冲 | 面向主键点查的旁路通道 |

两块可选的组件很能说明 Oracle 的路线：它不是「换一种存储引擎」，而是**在行存旁边再挂一份列存副本**，让优化器按需选择走哪条路。这与 ClickHouse 那种「只有列存」的模型不是一回事。

![图 4. SGA 剖面与各池的分配单位：读法——必需的六块（buffer cache、shared pool、redo buffer、large、java、fixed）加两块可选区，除 redo buffer 外都按 granule 分配](./img/oracle-sga.svg)

## Buffer Cache：不是一块，是一组池

默认只有一个 default 池，但可以按对象冷热切开：

- **default / keep / recycle** 三个池用同一套淘汰算法（带 touch count 的 LRU），区别只是「放在哪个池里」——keep 和 recycle 是命名约定，不是特殊算法。把热表钉在 keep 池、把一次性大表丢进 recycle 池，才不会互相冲刷。
- **非默认块大小的表空间各自独占一个池**（2K/4K/16K），彼此不能复用 buffer。
- **big table cache** 是 default 池里的一个可选分区，按对象级温度淘汰，服务并行全扫（`DB_BIG_TABLE_CACHE_PERCENT_TARGET` 非 0 且 `PARALLEL_DEGREE_POLICY=auto/adaptive` 时生效）。它的目的很直接：别让一次大扫描把整个缓存冲干净。

关于全表扫描有个容易误解的点：大表的并行全扫通常走**直接路径读**（direct path read），绕过 buffer cache 直接进 PGA——所以「扫了大表但缓存没被污染」是正常的，不是统计错了。

## Shared Pool：硬解析发生的地方

shared pool 里最要紧的是 **library cache**：

- **shared SQL area**：一条 SQL 的解析树与执行计划，按 SQL 文本 + 解析环境哈希。命中即软解析，未命中即硬解析。
- **private SQL area**：绑定变量值、执行时的运行态。专用服务器模式下它在 PGA，共享服务器模式下在 shared pool。
- **row cache（数据字典缓存）**：字典表的内容，硬解析时反复读，配小了会看到 `row cache lock` 与大量递归调用。
- **result cache**：函数返回值与查询结果集的缓存，靠依赖对象失效，不是靠 TTL。
- **reserved pool**：为超大连续分配预留的小块区域，缓解 ORA-04031。

硬解析的代价不在 CPU 一项，而在于它要在 library cache 里拿 latch/mutex、读字典、生成执行计划——高并发下的 `library cache: mutex X` 基本都从这里来。**绑定变量**是唯一的根治手段，`cursor_sharing=force` 只是把字面量改写成系统绑定，代价是可能产生「一个计划服务所有取值」的偏差。

## PGA 与内存自动管理

PGA 是每进程私有内存，主要由 **SQL 工作区**（排序区、哈希连接区）构成。`workarea_size_policy=auto` 时由 `pga_aggregate_target` 统一分配，单个操作能拿到多少取决于并发度——这就是「单条 SQL 手工跑很快、并发跑就落盘」的原因：不是计划变了，是工作区被摊薄了。

内存管理有三档，选错比配小更糟：

| 档位 | 关键参数 | 代价 |
|------|----------|------|
| 手工 | `sga_target=0`、`pga_aggregate_target=0` | 每个组件手调，容易配错 |
| ASMM（自动共享内存管理） | `sga_target`（`memory_target=0`） | SGA 内部自动伸缩，PGA 仍需单独设 |
| AMM（自动内存管理） | `memory_target` + `memory_max_target` | 依赖 `/dev/shm`，容器里常不可用，且与 HugePages 冲突 |

生产上通常选 ASMM + HugePages：AMM 省心但把 SGA 与 PGA 放进同一池子互相抢占，且 HugePages 在 AMM 下用不上——大 SGA 实例靠 4K 页会多出大量页表开销。

## 后台进程：谁在什么时候写盘

| 进程 | 职责 | 关键点 |
|------|------|--------|
| DBWn | 把脏块写回数据文件 | 懒写、批量写，与提交无关 |
| LGWR | 把 redo log buffer 写到在线 redo | **提交时同步等它返回**，这是 commit 延迟的来源 |
| CKPT | 推进控制文件与数据文件头中的检查点 | 减少恢复时要扫的 redo 量 |
| ARCn | 归档写满的在线 redo | 归档断了 → redo 无法复用 → 库挂起 |
| SMON | 实例恢复、清理临时段 | 异常宕机后由它前滚 + 回滚 |
| PMON | 清理异常终止的进程与会话 | 释放锁、回滚未提交事务 |
| RECO | 分布式事务的自动恢复 | 两阶段提交的「裁判」 |
| MMON / MMNL | 自动负载仓库（AWR）采样、度量 | AWR 快照就由它们落盘 |

三条写路径要分清，混淆会得出错误的调优结论：

1. **改数据** → 在 buffer cache 里改块 + 生成 undo + 生成 redo。此刻数据文件还没动。
2. **提交** → LGWR 把 redo 落盘即返回。脏块仍可能在内存里，靠 redo 保证可恢复。
3. **写满 redo** → 切日志、CKPT 推进、DBWn 加速写，才能复用这段 redo。

所以「提交了但断电丢数据」在 Oracle 里不会发生，除非 redo 所在存储本身丢了写缓存保护；而「提交后马上查磁盘文件看不到新值」是正常现象。

## 与 MySQL 的进程模型对照

MySQL 是**单进程多线程**：连接、IO、purge、刷脏都是线程，共享一个地址空间。Oracle 是**多进程**：每个专用服务器连接对应一个影子进程，后台进程独立存在。RAC 时代这个选择才显出价值——多实例共享磁盘、跨实例的一致性靠一套专门的全局缓存协议（见 [Cache Fusion](/docs/CS/DB/Oracle/RAC_and_Cache_Fusion.md)），单进程模型无法承载。
