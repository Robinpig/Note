## Introduction

> [!IMPORTANT]
> 基线：**MySQL 9.7.x LTS**（源码锚点 tag `mysql-9.7.2`，最新补丁 9.7.3）。

MySQL 最容易被当成"一个会执行 SQL 的进程"：写 SQL、拿结果，中间是个黑盒。拆开看它是**四层严格分工**——连接与会话、SQL 服务、存储引擎、物理文件——外加一条贯穿全树的契约：**内存里的改动和磁盘上的日志，谁先落盘由 WAL 决定**。四层各管什么、坏了分别长什么样，下一节展开。

读之前先校准三处直觉：

- **引擎可插拔，行为不可插拔**。默认值、锁粒度、崩溃恢复方式、甚至"删了数据会不会变小"都由引擎决定。SQL 语法兼容不代表行为兼容，换引擎等于换一套物理契约。
- **"加了索引还是慢"通常不是索引的问题**。执行计划由优化器按统计信息估代价选出，统计失真、隐式类型转换、函数包列都会让索引形同虚设；再往下还有 buffer pool 命中率与锁等待两关。
- **版本线决定语法与默认值**。9.0 起 `mysql_native_password` 已从服务端移除；9.7 是最后一条顺序版本号，此后是日历版本 `YY.M.P`，且日历号本身不说明它是 LTS 还是 Innovation。

## Mental Model

四层不是并列的四个话题，而是**一条 SQL 真实经过的顺序**：连接层决定"你是谁、带着什么会话状态"，服务层决定"这句话怎么理解、用哪种方式执行"，引擎层决定"数据怎么找、并发怎么排队"，物理层决定"最后落在哪个文件的哪一页"。

关键在于它们的依赖方向：**下层失效会伪装成上层的症状**。漏改了索引却怀疑优化器、undo 撑爆却以为是磁盘坏了、连接数打满却去调 buffer pool——排障时走错方向，几乎都是因为没先定位层。

![图 1. MySQL 的四层抽象：自下而上读，下层失效会伪装成上层的症状，右侧红框是这一层坏掉时的可观测表现](img/mysql-ladder.svg)

一条 SQL 自上而下穿过四层；排障时反过来，自下而上先问三个问题：**这条 SQL 走到引擎了吗？引擎在等锁吗？最后才轮到磁盘**。图给的是形状，下表给的是坐标。

| 层 | 回答的问题 | 代表机制 | 失效症状 | 排障入口 |
| :-- | :-- | :-- | :-- | :-- |
| 连接与会话 | 谁在连、什么身份、什么会话状态 | 连接线程、权限快照、`wait_timeout` | 连接数打满、权限变更不生效、会话变量串味 | [Experiences](/docs/CS/DB/MySQL/Experiences.md)、[Server Logs](/docs/CS/DB/MySQL/serverlog.md) |
| SQL 服务层 | 语句怎么被理解、怎么选执行方式 | 解析器、优化器、执行器 | 执行计划选错、全表扫描、统计信息失真 | [Optimization](/docs/CS/DB/MySQL/Optimization.md)、[Optimizer](/docs/CS/DB/MySQL/Optimizer.md) |
| 引擎层 | 并发、事务、检索在引擎里怎么做 | B+Tree、行锁与 CATS、MVCC | 锁等待与死锁、undo 膨胀、回表过多 | [InnoDB](/docs/CS/DB/MySQL/InnoDB.md)、[Locks](/docs/CS/DB/MySQL/lock.md) |
| 物理层 | 数据以什么形态落在内存与磁盘 | 表空间、页、redo/undo/binlog、双写缓冲 | 恢复慢、磁盘 IO 打满、页半写 | [Memory](/docs/CS/DB/MySQL/memory.md)、[Redo Log](/docs/CS/DB/MySQL/redolog.md) |

反向自查更快：手上已有症状时，先判断它落在哪一层，再翻那一层的页，而不是从"优化 SQL"开始一路试。

| 手上的症状 | 其实该去的层 |
| :-- | :-- |
| `Too many connections`、建连排队 | 连接层，先看连接是否泄漏与池上限 |
| 改了 `GRANT` 却不生效（仍能访问或仍被拒） | 连接层：权限在建立连接时取快照，重连才刷新 |
| 同一条 SQL 昨天快今天慢 | 服务层：统计信息与执行计划，不是"数据库变慢了" |
| 明明有索引还是全表扫 | 服务层：隐式转换、函数包列、选择性太差 |
| 两个事务更新同一行互相卡住 | 引擎层：锁与调度，见 CATS 一节 |
| undo 表空间只涨不降 | 引擎层：长事务挡住了 purge |
| 重启后恢复很久、磁盘打满 | 物理层：redo 重放与刷脏 |

## Architecture

MySQL 是**单进程多线程**架构，与 SQL Server 类似，与 Oracle 的多进程模型不同。逻辑上分两层：

| 层 | 组件 | 是否与引擎无关 |
| :-- | :-- | :-- |
| Server 层 | 连接器、解析器、优化器、执行器、内置函数 | 是；视图、触发器、存储过程也在这里 |
| 引擎层 | 可插拔存储引擎（InnoDB 自 5.5.5 起为默认） | 否，行为差异几乎全在这一层 |

可插拔架构让应用与存储细节隔离，但也带来一个长期误解：**以为换引擎只是换性能**。实际上锁粒度（行锁 vs 表锁）、事务支持、崩溃恢复都随引擎走，同一份建表语句在不同引擎下是两种数据库。

8.0 还移除了查询缓存：一次查询不可能"命中查询缓存"，能省的只剩引擎的 buffer pool 与应用侧缓存。这条变化让"缓存命中率"这个词在 MySQL 语境下专指 buffer pool，不再有歧义。

### One SQL, Four Layers

![图 2. 一条 SQL 的路径与提交时的两阶段：上排是 Server 层到引擎的六段，中间两条道区分读与写，下半是提交那一刻的两阶段与四块落盘结构](img/mysql-sql-path.svg)

查询与更新走的是同一条前半程，从执行器调用 `handler` API 开始分叉：

| 阶段 | 做什么 | 失败时的典型表现 |
| :-- | :-- | :-- |
| 连接器 | 认证、取权限快照、分配会话 | `Access denied`、`Too many connections` |
| 解析器 | 词法与语法分析，产出语法树 | `You have an error in your SQL syntax` |
| 预处理 | 检查表、列是否存在，权限是否足够 | `Unknown column`、`Table doesn't exist` |
| 优化器 | 逻辑改写、按代价选择访问路径 | 计划选错，通常不报错，只变慢 |
| 执行器 | 打开表、按计划调用 `handler` 逐行取 | `Lock wait timeout exceeded` |
| 引擎 | 在 B+Tree 上定位页，读 buffer pool 或读盘 | 页损坏、IO 错误 |

读路径到这里就结束了，只碰 buffer pool。写路径要多走三步：**写 undo 旧版本 → 修改 buffer pool 里的页（页变脏）→ redo 进 log buffer**，然后才返回。刷脏页、写 binlog、purge 回收都是后台或提交阶段的动作。

提交那一刻的顺序，是整棵树里最重要的一条时序：

| 步骤 | 落盘内容 | 为什么必须在这个位置 |
| :-- | :-- | :-- |
| ① redo prepare | 事务状态标成 prepare | 先保证"引擎侧知道有这个事务" |
| ② binlog 落盘 | 完整事务，fsync | 从库与归档的唯一来源 |
| ③ redo commit | 提交标记 | 到此才对用户可见地提交 |

崩溃恢复的判据只有一条：**redo 里已 prepare 但 binlog 不完整 → 回滚；binlog 完整 → 按 binlog 补提交**。这就是"binlog 写完、redo 还没 commit"的窗口里断电不会造成主从不一致的原因。

三条日志各管一段，混起来谈就会得出错误结论：

| 日志 | 属于哪层 | 保证什么 | 丢了会怎样 |
| :-- | :-- | :-- | :-- |
| redo log | 引擎 | 崩溃一致性：先写日志再刷页 | 已提交事务丢失，或页撕裂无法恢复 |
| undo log | 引擎 | 回滚，以及 MVCC 需要的旧版本 | 无法回滚，一致性读失效，purge 无源 |
| binlog | Server | 复制与归档，2PC 的另一半 | 从库缺事务，无法按时间点恢复 |

页级部分写这一风险由[双写缓冲](/docs/CS/DB/MySQL/Double-Buffer.md)兜住——它在 flush 链路上最容易被忽略。逐条细节见 [Transaction Flow](/docs/CS/DB/MySQL/Transaction_Flow.md)、[Redo Log](/docs/CS/DB/MySQL/redolog.md)、[Binlog](/docs/CS/DB/MySQL/binlog.md)。

### Connections and Session State

连接建立后，MySQL 会为它分配一个线程，并把权限信息**复制一份到会话里**（账号匹配、认证插件、角色激活的完整判定见 [ACL](/docs/CS/DB/MySQL/ACL.md)）。所以连接存续期间的权限变更对这条连接无效，必须重连才生效——这与"查询缓存被整体移除"是同一类取舍：用快照换执行期不打锁。

`wait_timeout` 默认 28800 秒（8 小时），空闲超时后连接被服务端断开，客户端再发请求会收到 `Lost connection to MySQL server during query`。这条报错在连接池里通常表现为"偶发一次失败后恢复"，因为池会重建连接。

长连接还有另一个代价：执行期临时内存挂在连接对象上，只有断开才释放。全部用长连接时内存会缓慢爬升，极限情况被系统 OOM 杀掉，表现为 MySQL 异常重启。两种解法：

1. 定期断开长连接，或在跑过一个内存占用大的查询后主动断开重连。
2. 5.7 及以后用 `mysql_reset_connection` 把连接恢复到刚创建时的状态——不必重连，也不必重新鉴权。

### Runtime: Threads and Memory

前两节横着切：一条 SQL 依次穿过哪几层。这里竖着切一刀——进程里到底谁在动，内存被谁占着。因为它决定了三件在监控上最常见的事：**谁在消费 CPU、内存为什么涨、盘为什么一直在写**。

![图 3. MySQL 的运行时：左侧每条连接一个线程，右侧引擎里四条后台线程与四块内存；读法是哪条线程堵住，症状就出在哪一段](img/mysql-runtime.svg)

读这张图的顺序：**先看左中右三列的搬运关系，再看底下四条线程各自守哪一段**。连接线程只负责执行 SQL，真正把页从磁盘搬进内存、把脏页写回去的，是引擎的后台线程；所以"SQL 变慢"与"磁盘变忙"往往不是同一件事。

| 后台线程 | 守哪一段 | 落后时的症状 | 用什么确认 |
| :-- | :-- | :-- | :-- |
| master | 调度后台任务、控制刷脏节奏与 checkpoint | 提交开始排队、checkpoint 追不上 | `SHOW ENGINE INNODB STATUS` 的日志序列号与 checkpoint 段 |
| io | 异步读写数据页、预读 | 物理读延迟抖动，命中率再高也救不回尾延迟 | `Innodb_data_reads` 的增速与 `Innodb_buffer_pool_reads` 的增量 |
| page cleaner | 按脏页水位刷脏 | 脏页贴上限，出现周期性写抖动 | `Innodb_buffer_pool_pages_dirty`、`innodb_max_dirty_pages_pct`（8.0.13 起 90） |
| purge | 回收 undo 旧版本 | undo 表空间只涨不降、history list 变长 | `History list length`、`SHOW ENGINE INNODB STATUS` 的 purge 段 |

线程个数分别由 `innodb_read_io_threads`、`innodb_write_io_threads`、`innodb_purge_threads` 控制，属于"启动时定、运行期别乱调"的那一类参数。

内存侧要分清两种分配口径，这是"内存涨了"最常被误判的地方：

| 内存块 | 分配方式 | 谁在占 | 涨上去的典型原因 |
| :-- | :-- | :-- | :-- |
| Buffer Pool | 启动时按 `innodb_buffer_pool_size` 预留（默认 128MB） | 全实例共享 | 调大了参数，或开了多个实例 |
| Log Buffer | 启动时分配（9.7 默认 64MB） | 全实例共享 | 大事务长时间不提交 |
| 双写缓冲 | 跟 Buffer Pool 同量级的一段内存 + 磁盘上的双写文件 | 全实例共享 | 刷脏量大 |
| 会话缓冲 | **按需分配，挂在连接上，断开才还** | 每条连接各一份 | 连接池开得大，且有排序/大连接查询 |

所以「内存被打满、mysqld 被 OOM 杀掉」几乎都出在最后一行：连接数乘以每连接的临时缓冲，而不是 Buffer Pool。Buffer Pool 是预分配的，涨也是你亲手调上去的。

### Storage Engines

9.7 源码 `storage/` 下有 13 个引擎目录：`archive`、`blackhole`、`csv`、`example`、`federated`、`heap`、`innobase`、`myisam`、`myisammrg`、`ndb`、`perfschema`、`secondary_engine_mock`、`temptable`。

这里有一处必须分清的区分：**表引擎**与**内部临时表载体**是两件事。`internal_tmp_mem_storage_engine` 自 8.0.16 起默认是 `TempTable`，内部临时表早就不靠 MEMORY 引擎；但 MEMORY 作为表引擎依然存在。把两者混为一谈，就会得出"MEMORY 引擎已经废弃"的错误结论。内部临时表的三级水位、落盘路径与观测口径见 [Temp Table](/docs/CS/DB/MySQL/Temp_Table.md)。

各引擎的取舍与选型见 [Storage Engines](/docs/CS/DB/MySQL/plugin.md)；InnoDB 自身的线程模型与磁盘结构见 [InnoDB](/docs/CS/DB/MySQL/InnoDB.md)。`SHOW ENGINES` 的输出随版本变化，不要拿旧快照当现状。

### Files and Logs

配置文件按 `/etc/my.cnf` → `/etc/mysql/my.cnf` → `/usr/local/mysql/etc/my.cnf` → `~/.my.cnf` 的顺序读取，**后读的覆盖先读的**；Windows 下后缀可能是 `ini`。配置项、日志文件、数据目录与表文件的清单见 [File](/docs/CS/DB/MySQL/file.md)，表空间与段/区的物理组织见 [Tablespace](/docs/CS/DB/MySQL/tablespace.md)。

### Character Sets

8.0 起服务端默认已是 **`utf8mb4`**，排序规则走 `utf8mb4_0900_ai_ci`（源码里是 `my_charset_utf8mb4_0900_ai_ci`，默认字符集名由 CMake 的 `MYSQL_DEFAULT_CHARSET_NAME` 注入）。"默认 `latin1` / `latin1_swedish_ci`"是 5.5/5.6 的事实，照抄旧资料会直接写错。传输链路上三处字符集、collation 聚合规则与索引上限的完整拆解见 [Charset](/docs/CS/DB/MySQL/Charset.md)。

| 变量 | 8.0 起的典型值 |
| :-- | :-- |
| `character_set_server` | `utf8mb4` |
| `character_set_database` | `utf8mb4` |
| `character_set_client` / `connection` / `results` | `utf8mb4` |
| `character_set_system` | `utf8`（元数据恒为 utf8，不随配置变） |

字段类型的选择见 [Data Types](/docs/CS/DB/MySQL/Type.md)，团队层面的命名与建表约束见 [Database Standards](/docs/CS/DB/MySQL/Database_Standards.md)。

## What the Engine Promises

散落在各页里的机制，最终是为了兑现四条承诺。把它们收在一处，是为了回答一个很实际的问题：**出了问题，该去质疑哪一层**。

| 承诺 | 由谁兑现 | 兑现不了的证据 |
| :-- | :-- | :-- |
| A 原子性 | undo：按旧版本反向抵消未提交的修改 | 回滚后仍能看到半截修改；长事务把 undo 拖到被回收 |
| C 一致性 | 约束（主键、唯一、外键）+ 应用逻辑 | 缺约束导致的脏数据——数据库只兜"语句级"和"约束级"，不兜业务一致性 |
| I 隔离性 | 写走行锁与 CATS 调度，读走 MVCC 快照；默认 REPEATABLE READ | 锁等待与死锁；同一行两次读到不同值（读已提交下才会） |
| D 持久性 | redo 保崩溃一致，binlog 保归档与复制 | 掉电后丢掉最近若干事务 |

默认隔离级别是 **REPEATABLE READ**，且 InnoDB 在这一级别上用 next-key locking（记录锁 + 间隙锁）压住幻读——这是 MySQL 与多数数据库的默认值不同的一处，代价是间隙锁带来的额外阻塞。机制的展开在 [Transaction](/docs/CS/DB/MySQL/Transaction.md)、[Locks](/docs/CS/DB/MySQL/lock.md) 与 [Mvcc](/docs/CS/DB/MySQL/Mvcc.md)。

"持久"不是一个布尔值，而是一组开关的取值：

| 参数 | 默认 | 管什么 | 调低的代价 |
| :-- | :-- | :-- | :-- |
| `innodb_flush_log_at_trx_commit` | 1（每次提交 fsync） | 引擎侧 redo 何时落盘 | 设 0/2 换取吞吐，掉电可能丢最近约 1 秒的已提交事务 |
| `sync_binlog` | 1（每次提交 fsync） | Server 侧 binlog 何时落盘 | 调大后掉电丢 binlog，主从与按时间点恢复一起出现缺口 |

两者不是冗余：一个保"引擎侧知道这次提交"，一个保"复制与归档拿得到这次提交"，正是 2PC 的两半。都设成 1 时，一次提交至少两次 fsync——这是"提交慢"最常见也最不该随手改的原因。

## Version Lines

![图 4. MySQL 的五条版本线与三处换口径的地方：读法是先认自己站在哪条线上，再判断这次升级要不要改参数口径](img/mysql-version-lines.svg)

| 版本线 | 状态 | 默认认证插件 | 该记的一句话 |
| :-- | :-- | :-- | :-- |
| 5.7 | EOL 2023-10 | `mysql_native_password` | 多数旧笔记的主战场 |
| 8.0 | EOL 2026-04-30 | `caching_sha2_password` | 查询缓存移除、默认 `utf8mb4` |
| 8.4 | LTS，子树次要兼容目标 | `caching_sha2_password`（`mysql_native_password` 需显式加载） | LTS 系列内不移除特性 |
| 9.7 | LTS，**最后一条顺序版本号** | `caching_sha2_password` | 锁调度改 CATS、术语全面换 source/replica |
| 26.7 | 日历版本首版 | `caching_sha2_password` | `YY.M.P`，日历号本身不代表轨道 |

`mysql_native_password` 的命运按版本线分叉，这是升级时最容易踩空的一处：

| 版本线 | 状况 |
| :-- | :-- |
| 5.7 | 就是默认插件 |
| 8.0 | 默认改为 `caching_sha2_password`，旧插件弃用但可用 |
| 8.4 | 必须显式加载插件，否则报 `mysql_native_password is not loaded` |
| 9.0+ | 已从服务端代码移除，上述报错与"改 my.cnf 打开它"的变通**都不再适用** |

升级路径有两条硬规则：**相邻 LTS 才能直接升级**（8.4 → 9.7 可以，8.4 → 后面的 LTS 不行），**两个 Innovation 系列之间必须用一个 LTS 做桥**。Innovation 降级只能逻辑导出导入，不能只换二进制。版本坐标、逐页勘误与升级细节统一记在 [Version Migration](/docs/CS/DB/MySQL/Version_Migration.md)。

## Installation and Build

```shell
# 以 9.7 LTS 为例，镜像标签跟随版本线
docker pull mysql:9.7
docker run --name test-mysql -e MYSQL_ROOT_PASSWORD=yourpassword -p 3306:3306 -d mysql:9.7
```

从源码编译（调试用，Release 参数另配）：

```shell
# Ubuntu
sudo apt install gcc build-essential cmake bison libncurses5-dev libssl-dev pkg-config
cmake -DDOWNLOAD_BOOST=1 -DWITH_BOOST=./extra/boost -DCMAKE_BUILD_TYPE=Debug -DWITH_DEBUG=1
sudo make && make install

# macOS
brew install cmake gcc bison
cmake -DDOWNLOAD_BOOST=1 -DWITH_BOOST=./boost -DCMAKE_BUILD_TYPE=Debug -DWITH_DEBUG=1 \
      -DBISON_EXECUTABLE=/opt/homebrew/opt/bison/bin/bison
sudo make && make install
```

初始化与启动：

```shell
./bin/mysqld --initialize-insecure --datadir=./data
./bin/mysqld --datadir=./data
```

排查"为什么这个参数没生效"时，先确认配置来源：

```shell
mysqld --print-defaults              # 实际生效的缺省参数
mysqld --verbose --help | grep -A 1 "Default options"   # 配置文件的读取顺序
```

## Operations and Troubleshooting

一条原则：**先取证，再改参数**。现场一条能看清事实的命令，胜过三轮猜测；改参数是不可逆的取证（改完现象消失，原因也一起消失）。

| 命令 | 一次能看清什么 |
| :-- | :-- |
| `SHOW PROCESSLIST`（或 `information_schema.processlist`） | 谁在连、多少连接在 `Sleep`、哪条语句卡在等锁 |
| `SHOW ENGINE INNODB STATUS` | 最近一次死锁两侧的语句与锁、当前事务与锁等待、history list length、purge 进度 |
| `SHOW REPLICA STATUS` | `Seconds_Behind_Source`、relay log 回放位置、applier 是否报错 |
| `EXPLAIN` / `EXPLAIN ANALYZE` | 访问路径与估算行数；后者给出真实行数与实际耗时（8.0.18 起） |
| `SHOW STATUS LIKE 'Innodb_buffer_pool_read%'` | 逻辑读与物理读之比：缓存够不够，是不是一直在读盘 |
| `sys` schema / Performance Schema | 按等待事件、语句、用户聚合的画像，用来找"谁在拖整体" |

把症状对到第一条命令，能省掉大部分来回：

| 症状 | 第一条命令 |
| :-- | :-- |
| 应用侧大面积连接超时、`Too many connections` | `SHOW PROCESSLIST`，数 `Sleep` 与来源，先排除连接泄漏 |
| 偶发死锁，业务只看到一次报错 | `SHOW ENGINE INNODB STATUS` 的 `LATEST DETECTED DEADLOCK` 段 |
| 某条 SQL 突然变慢，索引都在 | `EXPLAIN ANALYZE`，比对估算行数与真实行数 |
| 从库数据偏旧 | `SHOW REPLICA STATUS`，先看 applier 是否报错，再看延迟 |
| 写入抖动、磁盘 IO 打满 | `SHOW ENGINE INNODB STATUS` 的 buffer pool 段与脏页比例 |
| 内存持续上涨直至被 OOM | 连接数 × 会话缓冲，再确认 Buffer Pool 是否被调过 |

这套顺序与前面 Mental Model 的自查表是同一件事的两种写法：**先看连接，再看语句，最后看引擎与磁盘**。等待事件与更细的画像见 [Experiences](/docs/CS/DB/MySQL/Experiences.md)，日志本身怎么读见 [Server Logs](/docs/CS/DB/MySQL/serverlog.md)。

## Partitioning and Replication

分区在 8.0 之后由存储引擎实现（InnoDB 与 NDB），不再是 Server 层的通用能力。它只解决两件事——查的时候整段跳过、清的时候整段丢掉；切法、裁剪条件与两条 DDL 硬约束见 [Partition](/docs/CS/DB/MySQL/Partition.md)。

复制是"单点写 + 多副本读"的模型：source 把变更写进 binlog，replica 的 I/O 线程拉取并落 relay log，applier 线程再分发回放，`replica_parallel_workers` 大于 1 时并行应用。术语在 9.7 已全面迁移到 source/replica（`SHOW REPLICA STATUS`、`Seconds_Behind_Source`、`CHANGE REPLICATION SOURCE TO`），旧写法只作为弃用别名存在。复制流程、并行回放与主从延迟的四个成因见 [Replication](/docs/CS/DB/MySQL/replica.md)；复制还有一半在控制面——「从哪个事务接着发」由 [GTID](/docs/CS/DB/MySQL/GTID.md) 的集合关系决定，切换类事故基本都在那一层。

## How to Read This Subtree

架构看到这儿，剩下的按「一条数据的路径」读，不必从本页跳读细节。

**数据放在哪。** 先读 [Storage Engines](/docs/CS/DB/MySQL/plugin.md) 建立插件式架构的全貌，再进 [InnoDB](/docs/CS/DB/MySQL/InnoDB.md) 看默认引擎的线程模型与磁盘结构（压缩的两条路线也在那一页），落到磁盘的具体形态由 [Tablespace](/docs/CS/DB/MySQL/tablespace.md) 与 [File](/docs/CS/DB/MySQL/file.md) 承担。

**怎么找得到。** InnoDB 的一切检索都走 B+Tree：[B-Tree](/docs/CS/DB/MySQL/B-Tree.md) 讲这棵树本身的形态、latch coupling 与 SMO，[Index](/docs/CS/DB/MySQL/Index.md) 讲在它之上怎么建索引、聚簇与二级索引的关系、回表与覆盖索引。这两篇是后续所有性能结论的地基。

**改坏了怎么回去。** ACID 在实现上怎么兑现是 [Transaction](/docs/CS/DB/MySQL/Transaction.md) 的主题；并发冲突由 [Locks](/docs/CS/DB/MySQL/lock.md) 处理（9.7 的调度已换成 CATS，死锁检测迁到 `lock0wait`）；读者不互相阻塞靠 [MVCC](/docs/CS/DB/MySQL/Mvcc.md) 的 ReadView，旧版本存在 [Undo Log](/docs/CS/DB/MySQL/undolog.md)，由 purge 回收。提交本身怎么落盘，见 [Transaction Flow](/docs/CS/DB/MySQL/Transaction_Flow.md) 的 prepare 与 commit 两段。

**崩了怎么恢复。** [Redo Log](/docs/CS/DB/MySQL/redolog.md) 保崩溃一致性，[Binlog](/docs/CS/DB/MySQL/binlog.md) 面向归档与复制，[Server Logs](/docs/CS/DB/MySQL/serverlog.md) 是排障入口，页级半写由 [Double Buffer](/docs/CS/DB/MySQL/Double-Buffer.md) 兜住；「用备份 + binlog 把库推回某个时间点」的完整流程与边界在 [Backup](/docs/CS/DB/MySQL/Backup.md)。

**慢在哪里。** 内存侧先看 [Memory](/docs/CS/DB/MySQL/memory.md)：buffer pool 的 LRU 与 flush、change buffer、自适应哈希索引，这三者是 InnoDB 用内存换 IO 的全部手段——它们的默认值在版本之间反复变动，9.7 的对照表就在那一页。SQL 侧的执行阶段、执行计划与代价见 [Optimization](/docs/CS/DB/MySQL/Optimization.md) 与 [Optimizer](/docs/CS/DB/MySQL/Optimizer.md)，可操作的手段集中在 [Optimization](/docs/CS/DB/MySQL/Optimization.md)。优化器手里的数从哪来，单列在 [Statistics](/docs/CS/DB/MySQL/Stats.md)：采样、落盘、直方图三段，选错索引的根因多半在第一步。

**工程落地。** 字段选择看 [Data Types](/docs/CS/DB/MySQL/Type.md)，命名与建表约定看 [Database Standards](/docs/CS/DB/MySQL/Database_Standards.md)，账号与授权看 [ACL](/docs/CS/DB/MySQL/ACL.md)，参数与运维经验看 [Experiences](/docs/CS/DB/MySQL/Experiences.md)。任何一条结论怀疑它过时，回 [Version Migration](/docs/CS/DB/MySQL/Version_Migration.md) 对照。

| 想知道什么 | 从哪读起 |
| :-- | :-- |
| 一次查询为什么选了这条路径 | [Optimizer](/docs/CS/DB/MySQL/Optimizer.md) |
| 索引明明可用却不走、`ANALYZE` 有没有用 | [Statistics](/docs/CS/DB/MySQL/Stats.md) |
| 缓存到底命中在哪一层 | [Memory](/docs/CS/DB/MySQL/memory.md) |
| 死锁日志该怎么读 | [Locks](/docs/CS/DB/MySQL/lock.md) |
| 事务提交到哪一步才算数 | [Transaction Flow](/docs/CS/DB/MySQL/Transaction_Flow.md) |
| 主从延迟为什么降不下来 | [Replication](/docs/CS/DB/MySQL/replica.md) |
| 从库报 `purged binary logs` 接不上、切换怎么保证不丢 | [GTID](/docs/CS/DB/MySQL/GTID.md) |
| 要不要上组复制、切换时会不会丢数据 | [Replication](/docs/CS/DB/MySQL/replica.md?id=group-replication) |
| 该给业务账号授多少权限、`Access denied` 从哪查 | [ACL](/docs/CS/DB/MySQL/ACL.md) |
| 误删之后怎么回到事故前的那个瞬间 | [Backup](/docs/CS/DB/MySQL/Backup.md) |
| 大表怎么按月归档、删历史数据不锁表 | [Partition](/docs/CS/DB/MySQL/Partition.md) |
| 乱码、排序不对、唯一键莫名冲突 | [Charset](/docs/CS/DB/MySQL/Charset.md) |
| 临时表把磁盘写满、`Using temporary` 要不要治 | [Temp Table](/docs/CS/DB/MySQL/Temp_Table.md) |
| 旧笔记里哪些结论已经不能用了 | [Version Migration](/docs/CS/DB/MySQL/Version_Migration.md) |

## Links

- [DataBases](/docs/CS/DB/DB.md?id=mysql)
- [Version Migration](/docs/CS/DB/MySQL/Version_Migration.md)
- [InnoDB](/docs/CS/DB/MySQL/InnoDB.md)
- [Transaction](/docs/CS/DB/MySQL/Transaction.md)
- [Mvcc](/docs/CS/DB/MySQL/Mvcc.md)
- [PostgreSQL](/docs/CS/DB/PostgreSQL/PostgreSQL.md)

## References

1. [MySQL Source Code Documentation](https://dev.mysql.com/doc/dev/mysql-server/latest/)
2. [MySQL 9.7 Reference Manual](https://dev.mysql.com/doc/refman/9.7/en/)
3. [MySQL Releases: Innovation and LTS](https://dev.mysql.com/doc/refman/26.7/en/mysql-releases.html)
4. [MySQL End of Life Versions Notice](https://www.mysql.com/support/eol-notice.html)
5. [MySQL 源码编译和调试指南(Ubuntu 22.04.4 LTS) by GrokDB](https://grokdb.io/post/first-post/)
