## Introduction

PG 的版本号是 `主版本.次版本`。次版本（18.6 → 18.7）只换二进制、原地重启即可；主版本（17 → 18）则**不能**这么做：目录布局、系统表、页格式、WAL 格式都可能变，新二进制启动旧数据目录会被 `pg_control` 直接拒绝。

主版本升级只有三条路，差别全在**停机时间**与**回滚难度**：

| 方案 | 停机时长 | 回滚 | 适用 |
| :--- | :--- | :--- | :--- |
| `pg_upgrade`（物理搬家） | 分钟级到小时级（看数据量与传输模式） | 取决于传输模式：`--copy` 可回滚，`--link`/`--swap` 开始后不可回滚 | 默认选择，TB 级也扛得住 |
| 逻辑复制（蓝绿） | 秒级（只切换写入） | 秒级（切回旧库） | 停机预算极紧、跨多个大版本、可接受逻辑复制限制 |
| `pg_dump` + 恢复 | 小时级 | 保留旧库即可 | 数据量小、需要顺带重整表结构 |

三条路里最容易被低估的是 `pg_upgrade`：它不搬数据行、不重建索引，所以快；但它也**不做一致性判断**——checksum 设置不一致会直接失败，collation 版本漂移却一句 `ok` 就放过去了，扩展统计的定义搬过去、数据不搬，升级后也没有任何提示。

本文按 `pg_upgrade` 的真实阶段讲它在搬什么、哪些东西搬不过去，并用 17 → 18 的完整实验给出每个结论的证据。升级后第一次跑 SQL 为什么可能变慢，见 [Statistics](/docs/CS/DB/PostgreSQL/Statistics.md)。

| 项 | 值 |
| :--- | :--- |
| 版本基线 | PostgreSQL 18.7（`REL_18_STABLE`） |
| 实测环境 | `postgres:18` 容器（18.6，aarch64）内装 17.12 二进制，1.7 GB / 200 万行数据集 |
| 核实日期 | 2026-12-23 |

## What Is Actually Incompatible

跨主版本不能复用数据目录，原因是三类东西同时变了：

- **控制文件与目录布局**：`pg_control` 里有版本标识和 catalog 版本号，不匹配直接拒启。
- **系统表结构**：`pg_class`、`pg_attribute` 的列在各版本间增删过，行格式与 bool 顺序都可能不同。
- **页与 WAL 格式**：堆页头、可见性映射、WAL record 类型都随版本演进；WAL 不跨大版本兼容，所以升级后必须重新做基础备份与备库。

推论三条，实践里最常被忽略：

1. 升级后**旧的基础备份不能用于新集群恢复**，备份策略要在升级完成后立刻重建。
2. 物理流复制备库不能跟着升级，要重建（或按 `--link` 升级后 rsync 数据文件的方式重建）。
3. 升级不改数据物理布局：表和索引的膨胀、`fillfactor`、页内碎片原样带过去，`pg_upgrade` 不是重整机会。

## What pg_upgrade Actually Does

它只做三件事：在新集群里**重建 catalog**、把**关系文件**搬过去（或链过去）、把**优化器统计**导过去。真实输出按阶段排列，读一遍就知道每步在干什么：

```text
Performing Consistency Checks
-----------------------------
Checking cluster versions                                     ok
...
*Clusters are compatible*

Performing Upgrade
------------------
Setting locale and encoding for new cluster                   ok
Analyzing all rows in the new cluster                         ok
Freezing all rows in the new cluster                          ok
Copying old pg_xact to new server                             ok
Setting next transaction ID and epoch for new cluster         ok
Copying old pg_multixact/offsets to new server                ok
Setting next multixact ID and offset for new cluster          ok
Setting frozenxid and minmxid counters in new cluster         ok
Restoring global objects in the new cluster                   ok
Restoring database schemas in the new cluster                 ok
Copying user relation files                                   ok
Setting next OID for new cluster                              ok
Resetting WAL archives                                        ok
Upgrade Complete
```

几个阶段值得单独说：

| 阶段 | 实际动作 | 为什么必须有 |
| :--- | :--- | :--- |
| `Analyzing all rows` + `Freezing all rows` | 对新集群里**已恢复的 catalog 表**做统计与冻结 | 让新系统表立刻有可用统计、并把 xid 冻结，与用户数据无关 |
| `Restoring global objects` / `Restoring database schemas` | `pg_dump --binary-upgrade --schema-only` 出脚本，`pg_restore` 灌进新库 | catalog 内容必须由新版 `pg_dump` 按新版格式生成，不能搬文件 |
| `Copying user relation files` | 只搬**用户关系**的数据文件（堆、索引、TOAST） | 索引不重建、不 `REINDEX`，所以索引文件的物理顺序与膨胀原样带过去 |
| `Setting next transaction ID` / `frozenxid` | 从旧 `pg_controldata` 抄 xid、multixact、frozenxid | 否则新库的 xid 从头开始，与已冻结的数据冲突 |
| `Resetting WAL archives` | 清空新集群 `pg_wal` | 新旧 WAL 格式不兼容，旧 WAL 一律不能进新集群 |

catalog 与统计的搬运靠 `pg_dump` 的两个开关，源码里看得很直接：

```c
/* src/bin/pg_upgrade/dump.c（节选） */
						   new_cluster.bindir, cluster_conn_opts(&old_cluster),
						   (user_opts.transfer_mode == TRANSFER_MODE_SWAP) ?
						   "" : "--sequence-data",
						   log_opts.verbose ? "--verbose" : "",
						   user_opts.do_statistics ? "--statistics" : "--no-statistics",
						   log_opts.dumpdir,
						   sql_file_name, escaped_connstr.data);
```

两个细节藏在这几行里：`--swap` 模式不 dump 序列（序列文件随数据目录整体移动，不需要 SQL 层重建）；`--statistics` 是 18 才有的开关，默认打开，这就是"升级后不用全库 ANALYZE"的来源。

<div style="text-align: center;">

![upgrade-three-things](./img/upgrade-three-things.svg)

</div>

<p style="text-align: center;">图 1. upgrade-three-things：pg_upgrade 只做三件事。左边旧集群的 catalog、关系文件、统计、controldata 各走一条路：catalog 由新版 pg_dump 重新生成、关系文件原样搬（索引不重建）、统计随 dump 过来，而旧 WAL 一律不进新集群；底部列出真实输出里的阶段顺序。</p>

## The Checksum Gate

17 → 18 有一个几乎人人会踩的门槛：**PG 18 起 `initdb` 默认开启数据校验和，而 17 默认关闭**。`pg_upgrade` 要求新旧集群这项设置一致，检查阶段就退出——它连升级都不开始。

实测（旧库 `initdb` 未加 `--data-checksums`，新库用 18 默认值）：

```text
Checking cluster versions                                     ok

old cluster does not use data checksums but the new one does
Failure, exiting
```

源码把三种组合都钉死了：

```c
/* src/bin/pg_upgrade/controldata.c（节选） */
	/*
	 * We might eventually allow upgrades from checksum to no-checksum
	 * clusters.
	 */
	if (oldctrl->data_checksum_version == 0 &&
		newctrl->data_checksum_version != 0)
		pg_fatal("old cluster does not use data checksums but the new one does");
	else if (oldctrl->data_checksum_version != 0 &&
			 newctrl->data_checksum_version == 0)
		pg_fatal("old cluster uses data checksums but the new one does not");
	else if (oldctrl->data_checksum_version != newctrl->data_checksum_version)
		pg_fatal("old and new cluster pg_controldata checksum versions do not match");
```

处置只有两条路，选哪条取决于你是否愿意在旧集群上花一次全量扫描：

| 做法 | 命令 | 代价 |
| :--- | :--- | :--- |
| 让旧库"有"校验和 | 旧库上 `pg_checksums --enable -D <olddata>` | 全库读一遍，TB 级要按小时算，且必须先停库 |
| 让新库"没有"校验和 | `initdb --no-data-checksums` | 零成本，但新集群永久放弃页级损坏检测 |

第三种做法——"先按 17 的默认值建新库再打开"——不存在：`pg_checksums` 只能离线跑，升级窗口里没有这个时间。

## Transfer Modes, Measured

文件传输方式决定停机与回滚，是 `pg_upgrade` 唯一需要决策的一项：

| 选项 | 机制 | 停机 | 旧集群 |
| :--- | :--- | :--- | :--- |
| `--copy`（默认） | 复制每个关系文件 | 最慢，受磁盘带宽限制 | 完整保留，可回滚 |
| `--link` | 硬链接 | 快，几乎不占额外空间 | 启动时 `pg_control` 被改名，取回原名才可能再启；且文件与新库共享，写新库即毁旧库 |
| `--clone` | reflink（Btrfs/XFS/APFS） | 快且省空间 | 保留，可回滚；要求文件系统支持 reflink |
| `--copy-file-range` | `copy_file_range(2)` | 介于 copy 与 clone 之间 | 保留；Linux/FreeBSD |
| `--swap`（18 新增） | 直接移动数据目录再替换 catalog | 关系很多时最快 | 文件传输一开始就被破坏，不可回滚；要求同一文件系统 |

`--swap` 在 17 的 `pg_upgrade` 里完全不存在（`option.c` 里没有这个长选项，`dump.c` 也没有"swap 不 dump 序列"的分支），是 18 新增的模式；官方同时提示它会遗留垃圾文件，建议配 `--sync-method=fsync` 而不是 `syncfs`。

### One Dataset, Two Modes

同一份数据（1.7 GB 目录、200 万行主表 + 50 万行分区子表、4 个索引、物化视图、枚举、序列、`pg_trgm`）分别用两种模式升级：

| 指标 | `--copy` | `--link` |
| :--- | :--- | :--- |
| 全流程耗时 | **9382 ms** | **3674 ms** |
| 新目录占用 | 665 MB | 40 MB（另共享一个 510 MB 关系文件） |
| 510 MB 关系文件 | 独立 inode | **同一 inode，links=2** |
| 旧目录 | `pg_control` 原样在，可再启动 | `pg_control` 被改名，启动失败 |

`--link` 的"共享"不是比喻，`stat` 直接给出证据：

```text
new2 inode=3561180 links=2 bytes=510492672
old  inode=3561180 links=2 bytes=510492672
```

同一个 inode、链接数 2，两个数据目录指向同一块磁盘。所以 `--link` 之后：

- **省下的是复制时间与磁盘**（2.5 倍加速、几乎不占新空间）；
- **失去的是旧库**——不是被删掉，而是控制文件被改名，源码注释写得很直白：

```c
/* src/bin/pg_upgrade/pg_upgrade.c（节选） */
	/* rename pg_control so old server cannot be accidentally started */
	/* translator: %s is the file path of the control file */
	prep_status("Adding \".old\" suffix to old \"%s\"", XLOG_CONTROL_FILE);
```

想强行启动旧库，得到的是：

```text
postgres: could not find the database system
Expected to find it in the directory "/var/lib/postgresql/old",
but could not open file "/var/lib/postgresql/old/global/pg_control": No such file or directory
```

即便把 `pg_control.old` 改回去，也只是"能启动一个和线上共享文件的副本"——新库写一页，旧库的同一页也变了。`--copy` 模式则完全不碰 `pg_control`，旧库随时可以重新拉起，这是它作为默认值的真正理由。

<div style="text-align: center;">

![upgrade-transfer-modes](./img/upgrade-transfer-modes.svg)

</div>

<p style="text-align: center;">图 2. upgrade-transfer-modes：五种传输方式的真实区别。上排五张卡逐一标出机制、停机与旧库能否回滚；左下是 --link 的 inode 证据（同一 inode、links=2）与 pg_control 被改名；右下是同一份数据 9382 变 3674 毫秒、665 MB 变 40 MB 加共享 510 MB 的实测。</p>

## Statistics Now Travel, Extended Statistics Do Not

18 之前，`pg_upgrade` 不搬优化器统计，升级后必须全库 `ANALYZE` 才能恢复计划质量；18 起默认搬运（`--no-statistics` 关闭）。实测升级完立刻查，一行 `ANALYZE` 都没跑：

```sql
SELECT count(*) FROM pg_statistic;                                  -- 426
SELECT relname, reltuples::bigint FROM pg_class WHERE relname = 't_big';
--  t_big | 2000001
```

`reltuples` 与行数都原样保留，说明 `pg_class` 的统计字段和 `pg_statistic` 行是随 dump 一起过来的。

但**扩展统计只搬定义，不搬数据**。同一套流程里建一个 `CREATE STATISTICS ... (dependencies)` 再升级：

```text
旧库：412 stat / 1 ext
新库：414 stat / 1 ext          -- pg_statistic_ext 的定义在
新库：0 ext_data rows           -- pg_statistic_ext_data 是空的
```

这就是最阴的一类残留：`\d+` 看不到异常、`pg_statistic_ext` 里对象还在、planner 也不会报错，只是悄悄退回"多列独立"的老估算。所以升级后要单独检查这一张表：

```sql
SELECT s.stxname, s.stxrelid::regclass, d.stxdinherit IS NULL AS no_data
FROM pg_statistic_ext s
LEFT JOIN pg_statistic_ext_data d ON d.stxoid = s.oid;
```

`--no-statistics` 或发现扩展统计数据为空时，按官方脚本补：

```bash
vacuumdb --all --analyze-in-stages --missing-stats-only --jobs 8
vacuumdb --all --analyze-only --jobs 8
```

## Collation Is Not Judged, Only Passed Through

`pg_upgrade` 只比较 catalog 版本、页格式、checksum 设置，**没有一项检查 collation 版本**——而 collation 的实现根本不在数据库里，在 libc / ICU 库里。文本 B-Tree 的索引项是"按建索引那天的排序规则"排好的，查找时按"现在的排序规则"二分；两套规则不一致，索引就会丢行、唯一约束就会漏判。

版本信息记在两个地方：

```text
  collname  | collprovider | collversion | actual
------------+--------------+-------------+---------
 C          | c            |             |
 C.utf8     | c            |             |
 en_US.utf8 | c            | 2.41        | 2.41
 und-x-icu  | i            | 153.128     | 153.128
```

- `collprovider`：`c` = libc、`i` = ICU、`b` = builtin、`d` = `"default"` 别名。
- `C` / `C.utf8` 的 `collversion` 为 **NULL**：纯字节序比较，没有"版本"这回事，所以永远不会失配——这是它们最被低估的优点。
- `en_US.utf8` 的 `2.41` 就是 glibc 的版本号；`und-x-icu` 的 `153.128` 是 ICU 的版本。
- 数据库级还有一份 `pg_database.datcollversion`（PG 15+），`template0` 常为 NULL——它是克隆源，版本在克隆时写入。

### What pg_upgrade Does With a Mismatch

把旧库的 `pg_database.datcollversion` 改成 `2.99`（实际 2.41）模拟"换了 glibc"，再跑 `--check`：

```text
WARNING:  database "postgres" has a collation version mismatch
DETAIL:  The database was created using collation version 2.99, but the operating system provides version 2.41.
HINT:  Rebuild all objects in this database that use the default collation and run ALTER DATABASE postgres REFRESH COLLATION VERSION, or build PostgreSQL with the right library version.

*Clusters are compatible*
```

注意三件事：这是**服务器自己**在每次连库时刷的 `WARNING`，不是 `pg_upgrade` 的检查项；检查项后面依然打 `ok`；退出码依然 **0**。整轮检查里这条告警被透传了 **18 次**（每个要连库的检查项一次），但结论仍是 `*Clusters are compatible*`。

升级完成后，这个告警会跟着库走——每次连接都要刷三行：

```text
$ psql -p 55481 -U postgres -d postgres -c "SELECT 1"
WARNING:  database "postgres" has a collation version mismatch
DETAIL:  ...
HINT:  Rebuild all objects ... or build PostgreSQL with the right library version.
```

也就是说：**`pg_upgrade` 不判定 collation 是否安全，它只是把判定权交给运行时的服务器，而服务器只发 WARNING、不拒绝服务**。生产上这意味着"升级成功"和"索引排序前提已失效"可以同时成立。

### Detection and Repair

检测失配：

```sql
SELECT oid::regcollation AS coll, collprovider, collversion,
       pg_collation_actual_version(oid) AS actual
FROM pg_collation
WHERE collprovider IN ('c', 'i')
  AND collversion IS NOT NULL
  AND collversion <> pg_collation_actual_version(oid);
```

必须排除 `collprovider = 'd'` 的 `"default"` 行：它的 `collversion` 恒为 NULL 而 `actual` 非空，不加这个条件会永远报一条假阳性（本机实测就踩到了）。

处置是两步，顺序不能反：

1. `ALTER DATABASE <db> REFRESH COLLATION VERSION;` 或 `ALTER COLLATION "en_US.utf8" REFRESH VERSION;`——只更新版本号，**不重建任何索引**。实测输出 `NOTICE: changing version from 2.99 to 2.41`，之后连接不再告警。它的作用只是"承认现状、停掉告警"。
2. `REINDEX` 所有受影响的文本索引。清单可以生成出来：

```sql
SELECT format('REINDEX INDEX CONCURRENTLY %I.%I;', n.nspname, c.relname) AS stmt
FROM pg_index i
JOIN pg_class c ON c.oid = i.indexrelid
JOIN pg_class t ON t.oid = i.indrelid
JOIN pg_namespace n ON n.oid = c.relnamespace
JOIN pg_attribute a ON a.attrelid = t.oid AND a.attnum = ANY (i.indkey)
JOIN pg_type ty ON ty.oid = a.atttypid
JOIN pg_opclass oc ON oc.oid = i.indclass[0]
WHERE i.indisvalid
  AND ty.typname IN ('text', 'varchar', 'bpchar')
  AND oc.opcmethod = (SELECT oid FROM pg_am WHERE amname = 'btree')
GROUP BY 1 ORDER BY 1;
```

系统索引不必手工处理（`pg_catalog` 的索引在升级时已由 dump/restore 重建），实际要跑的是 `nspname NOT IN ('pg_catalog', 'information_schema')` 那一批。

什么时候一定会遇到：容器基础镜像从 `debian:12` 换成 `debian:13`（glibc 2.36 → 2.41）、OS 大版本升级（RHEL 8 → 9）、ICU 大版本升级、跨平台（Linux → macOS）。这些场景里 `--check` 全部 `ok`、退出码 0，问题在业务查询上才暴露。

预防只有两条路：

| 方案 | 做法 | 代价 |
| :--- | :--- | :--- |
| `builtin` provider | 建库时 `LOCALE_PROVIDER builtin BUILTIN_LOCALE 'C.UTF-8'`，`datlocprovider = b` | 只有 `C` / `C.UTF-8`，没有语言相关排序 |
| ICU + 锁版本 | 固定镜像与 ICU 版本，把 collation 检查与 `REINDEX` 写进升级 checklist | 每次换环境都要跑一遍 |

业务依赖"按语言排序"（`ORDER BY name` 要按字母/拼音）时只能用 ICU，那就必须接受"换环境 = 重建文本索引"这条规则，而不是指望 `pg_upgrade` 提醒你。

## Verifying a Finished Upgrade

`pg_upgrade` 打印 `Upgrade Complete` 只代表"没报错退出"，不代表业务正确。按下面几条核对，成本很低：

```sql
-- 1) 行数、序列、扩展、分区、视图都在
SELECT count(*) FROM t_big;                       -- 2000000
SELECT last_value, is_called FROM s1;             -- 1000, f（序列状态原样）
SELECT string_agg(extname, ',' ORDER BY 1) FROM pg_extension;   -- plpgsql,pg_trgm
SELECT count(*) FROM t_part;                      -- 500000（分区子表随父表一起搬）

-- 2) 统计是否真的过来了（不需要先 ANALYZE）
SELECT count(*) FROM pg_statistic;
SELECT relname, reltuples::bigint FROM pg_class WHERE relname IN ('t_big', 't_big_k_idx');

-- 3) 扩展统计有没有只剩空壳
SELECT count(*) FROM pg_statistic_ext_data;

-- 4) collation 是否失配（有输出就要 REFRESH + REINDEX）
SELECT oid::regcollation, collversion, pg_collation_actual_version(oid)
FROM pg_collation
WHERE collprovider IN ('c', 'i') AND collversion IS NOT NULL
  AND collversion <> pg_collation_actual_version(oid);
```

模块级还要确认两件事：`pg_upgrade` 生成的 `delete_old_cluster.sh` 在你确认备份可用之前**不要执行**；扩展的 `.so` 只装库文件、不要重新 `CREATE EXTENSION`（定义已随 catalog 搬过去），但要检查是否需要 `ALTER EXTENSION ... UPDATE` 到新版本自带的默认版本。

## Upgrading via Logical Replication

数据量大到 `pg_upgrade` 也顶不住停机，或者要跨多个大版本、跨平台迁移时，用逻辑复制做蓝绿：

```text
旧集群（publisher） ──逻辑复制──▶ 新集群（subscriber，先只读校验）
                                      │
                      切换窗口：停写 → 等追平 → 提升新库 → 应用改连接串
```

这套方案能成立的硬性前提：

- 旧逻辑复制集群的**所有成员版本 ≥ 17.0**；低于 17 的集群无法整体迁移。
- `pg_upgrade` 迁移逻辑槽时，旧集群必须 ≥ 17.0，否则**静默忽略**逻辑槽——这是最容易在升级后才发现订阅断了的原因。
- 新集群 `wal_level = logical`，`max_replication_slots` 不小于原集群。
- 升级 publisher 前先 `ALTER SUBSCRIPTION ... DISABLE`，升级后重新启用。

切换动作的顺序不能颠倒：先禁写（或把应用切到只读），等 `pg_stat_subscription` 的延迟归零，记录各表的 LSN，再提升新库、改连接串。DDL 不会被逻辑复制带过去，切换前必须在两边比对 schema（`pg_dump --schema-only` 对比）。

逻辑复制的固有限制（序列、大对象、`TRUNCATE` 的细节语义、DDL）决定了它不能无脑替代 `pg_upgrade`：它解决的是停机时长，不是搬迁本身。

## Version Notes: 18 → 19

PG 19 已于 **2026-11-19** 发布，当前稳定线为 19。从 18 升 19 时，下面几条 18 引入的兼容性变化仍会影响升级路径：

- **数据校验和**：PG 18 起 `initdb` 默认开启 data checksums，19 沿用。17 → 18 必须先对齐（见上文），18 → 19 天然一致。
- **统计搬运成为默认**：18 起 `pg_upgrade` 保留优化器统计，19 沿用；但扩展统计的数据仍需重建。
- **MD5 密码认证已弃用**：`CREATE ROLE`/`ALTER ROLE` 设置 MD5 密码会告警，未来大版本将移除；升级窗口是切换到 SCRAM 的好时机（见 [Connections](/docs/CS/DB/PostgreSQL/Connections.md)）。
- **异步 IO**：18 引入 `io_method` 等参数，19 上默认行为继续演进，升级后要复核这几个 GUC 而不是沿用旧值。
- **`--swap` 仍然可用**：关系数极多的库在 19 上依旧只有它与 `--link` 能把传输时间压到接近零。

## Post-upgrade Checklist

```bash
# 1) 检查阶段：可以在旧库运行时跑（只做只读检查），建议带上将要使用的传输模式
pg_upgrade --check \
  --old-datadir /var/lib/pgsql/18/data --old-bindir /usr/pgsql-18/bin \
  --new-datadir /var/lib/pgsql/19/data --new-bindir /usr/pgsql-19/bin \
  --link

# 2) 真正升级：必须停掉旧集群（否则直接被 postmaster.pid 拦住）
pg_upgrade --old-datadir /var/lib/pgsql/18/data --old-bindir /usr/pgsql-18/bin \
  --new-datadir /var/lib/pgsql/19/data --new-bindir /usr/pgsql-19/bin \
  --link --jobs 8

# 3) 补统计：先补"完全没有统计"的表，再刷累积统计
vacuumdb --all --analyze-in-stages --missing-stats-only --jobs 8
vacuumdb --all --analyze-only --jobs 8
```

`--check` 与真升级对"旧库是否在跑"的要求完全相反，实测两条消息：

```text
# 旧库运行时跑 --check
*Clusters are compatible*

# 旧库运行时跑真升级
There seems to be a postmaster servicing the old cluster.
Please shutdown that postmaster and try again.
Failure, exiting
```

启动新集群前还要过一遍：

1. `pg_upgrade` 生成的 `analyze_new_cluster.sh` / `delete_old_cluster.sh` 按提示执行，别忘删旧目录前先做备份。
2. 复核 `postgresql.conf` 与新版本默认值的差异（尤其 `io_method`、`random_page_cost`、`effective_io_concurrency`、`max_parallel_workers`）。旧配置不会自动迁移，也不会被重置。
3. 重装并检查扩展：`.so` 装好、不要 `CREATE EXTENSION`、按需 `ALTER EXTENSION ... UPDATE`。
4. 重建物理备库与备份策略，确认 PITR 链路在新版本上验证过一次。
5. 跑一遍 collation 失配检测与 `pg_statistic_ext_data` 检查，有输出就先 `REFRESH VERSION` 再 `REINDEX` / `ANALYZE`。
6. 观察期重点看 `pg_stat_statements` 里 plan time 与 shared read 的变化——升级后计划变化比 bug 更常见。

## Counterintuitive Points

1. **`pg_upgrade` 不搬数据行，也不重建索引**：堆与索引文件整体复制（或硬链接），所以膨胀、碎片、`fillfactor` 原样进新版本，升级不是重整机会。
2. **最快的模式最不可回滚**：`--link` 省掉复制时间，代价是旧库控制文件被改名；`--copy` 慢 2.5 倍，换来的是"随时能回退"。
3. **checksum 不一致是硬失败，collation 不一致是软告警**：前者检查阶段就退出，后者退出码 0、只刷 `WARNING`，而后者对数据正确性的破坏更大。
4. **`--check` 可以在旧库运行时跑，真升级不行**：同一份数据目录，一个是只读检查，一个要独占启动。
5. **collation 告警来自服务器，不是 `pg_upgrade`**：整轮检查里它被透传十几次，每一条后面还是 `ok`。
6. **`REFRESH COLLATION VERSION` 不修数据**：它只改一个版本号让告警消失，索引项仍是旧排序前提，真正的修复是 `REINDEX`。
7. **统计搬了，扩展统计的数据没搬**：`pg_statistic_ext` 里对象还在，`pg_statistic_ext_data` 是空的，planner 静默退回独立估算。
8. **序列在 `--swap` 下根本不过 SQL 层**：源码里 `--sequence-data` 在 swap 模式下被置空，因为文件已经随目录搬走了。
9. **`--swap` 是 18 才有的模式**：17 的 `pg_upgrade` 里连选项都不存在，老版本上谈"swap 更快"是无效经验。
10. **升级成功后旧 WAL 一律作废**：`Resetting WAL archives` 是必做步骤，旧的归档与基础备份不能用于新集群恢复。

## Links

- [PostgreSQL](/docs/CS/DB/PostgreSQL/PostgreSQL.md)
- [Backup](/docs/CS/DB/PostgreSQL/Backup.md)
- [Replication](/docs/CS/DB/PostgreSQL/Replication.md)
- [HA](/docs/CS/DB/PostgreSQL/HA.md)
- [Extensions](/docs/CS/DB/PostgreSQL/Extensions.md)
- [Statistics](/docs/CS/DB/PostgreSQL/Statistics.md)

## References

1. [PostgreSQL 官方文档: pg_upgrade](https://www.postgresql.org/docs/18/pgupgrade.html)
2. [PostgreSQL 官方文档: Upgrading a Cluster with Logical Replication](https://www.postgresql.org/docs/18/logical-replication-upgrade.html)
3. [PostgreSQL 官方文档: Migration to Version 18](https://www.postgresql.org/docs/18/release-18.html)
4. [PostgreSQL 19 发布说明](https://www.postgresql.org/docs/19/release-19.html)
5. [PostgreSQL 官方文档: ALTER COLLATION](https://www.postgresql.org/docs/18/sql-altercollation.html)
6. [PostgreSQL 官方文档: Collation Support](https://www.postgresql.org/docs/18/collation.html)
7. [PostgreSQL 官方文档: pg_controldata](https://www.postgresql.org/docs/18/app-pgcontroldata.html)
