## Introduction

PG 的版本号是 `主版本.次版本`。次版本（18.6 → 18.7）只换二进制、原地重启即可；主版本（18 → 19）则**不能**这么做：目录布局、系统表、页格式、WAL 格式都可能变，新二进制启动旧数据目录会直接拒绝。

主版本升级只有三条路，差别全在**停机时间**与**回滚难度**：

| 方案 | 停机时长 | 回滚 | 适用 |
| :--- | :--- | :--- | :--- |
| `pg_upgrade`（物理搬家） | 分钟级到小时级（看数据量与文件传输） | 依赖传输模式，`--link`/`--swap` 开始后不可回滚 | 默认选择，TB 级也扛得住 |
| 逻辑复制（蓝绿） | 秒级（只切换写入） | 秒级（切回旧库） | 停机预算极紧、跨大版本、可接受逻辑复制限制 |
| `pg_dump` + 恢复 | 小时级 | 保留旧库即可 | 数据量小、需要顺带重整表结构 |

本文按 `pg_upgrade` 的真实步骤讲它在搬什么、哪些东西搬不过去，再讲逻辑复制升级的前置条件与切换动作。版本基线 **PostgreSQL 18.7**，`pg_upgrade` 选项与官方 18 文档核对。升级后第一次跑 SQL 为什么可能变慢，见 [Statistics](/docs/CS/DB/PostgreSQL/Statistics.md)。

| 项 | 值 |
| :--- | :--- |
| 版本基线 | PostgreSQL 18.7（`REL_18_STABLE`） |
| 核实日期 | 2026-12-20 |

## What Is Actually Incompatible

跨主版本不能复用数据目录，原因是三类东西同时变了：

- **控制文件与目录布局**：`pg_control` 里有版本标识和 catalog 版本号，不匹配直接拒启。
- **系统表结构**：`pg_class`、`pg_attribute` 的列在各版本间增删过，行格式与 bool 顺序都可能不同。
- **页与 WAL 格式**：堆页头、可见性映射、WAL record 类型都随版本演进；WAL 不跨大版本兼容，所以升级后必须重新做基础备份与备库。

推论有三条，实践里最常被忽略：

1. 升级后**旧的基础备份不能用于新集群恢复**，备份策略要在升级完成后立刻重建。
2. 物理流复制备库不能跟着升级，要重建（或按官方 link 模式 + rsync 的路径重建）。
3. 升级不改数据物理布局：表和索引的膨胀、`fillfactor`、页内碎片原样带过去，`pg_upgrade` 不是重整机会。

## How pg_upgrade Works

`pg_upgrade` 不导出数据行，它只做三件事：在新集群里重建**元数据**、把**关系文件**搬过去、把**统计信息**搬过去。官方给出的步骤顺序就是这个含义：

| 步骤 | 动作 | 关键点 |
| :--- | :--- | :--- |
| 1 | 准备新版本二进制与 `initdb` 新集群 | `initdb` 参数要与旧集群兼容，`pg_upgrade` 会用 `pg_controldata` 校验 |
| 2 | 在新集群安装扩展的 `.so` | 只装共享库，**不要** `CREATE EXTENSION`，schema 会从旧库搬过来 |
| 3 | 停两个集群 | 先让备库追平（`pg_controldata` 的 Latest checkpoint location 一致） |
| 4 | 跑 `pg_upgrade` | 必须用**新版本**的 `pg_upgrade`，不是旧的 |
| 5 | 升级备库 / 重建备库 | link 模式下可用 rsync 复制到备库，否则直接重建 |
| 6 | 补统计、删旧集群 | `vacuumdb --all --analyze-in-stages --missing-stats-only`，再 `vacuumdb --all --analyze-only` |

几个容易踩的细节：`pg_upgrade` 默认把两个集群起在 **50432** 端口，避免真实客户端误连；它要求**当前工作目录可写**（会在 cwd 生成分析文件与脚本）；schema 恢复失败时它会退出，此时必须回到旧集群，不能"接着跑"。

### Transfer modes

文件传输方式决定了停机与回滚，这是 `pg_upgrade` 最需要决策的一项：

| 选项 | 机制 | 停机 | 旧集群 |
| :--- | :--- | :--- | :--- |
| `--copy`（默认） | 复制每个关系文件 | 最慢，受磁盘带宽限制 | 完整保留，可回滚 |
| `--link` | 硬链接 | 快，几乎不占额外空间 | 一旦启动新集群就不可用；要求新旧数据目录同一文件系统 |
| `--clone` | reflink（Btrfs/XFS/APFS） | 快且省空间 | 保留，可回滚；要求支持 reflink 的文件系统 |
| `--copy-file-range` | `copy_file_range(2)` | 介于 copy 与 clone 之间 | 保留；Linux/FreeBSD |
| `--swap`（18 新增） | 直接移动数据目录再替换 catalog | 关系很多时最快 | **文件传输一开始就被破坏**，不可回滚；要求同一文件系统 |

`--swap` 的收益在"关系数极多"的库上最明显，官方同时提示它会遗留大量垃圾文件、建议配 `--sync-method=fsync` 而不是 `syncfs`。无论选哪种，**升级前必须有一份可用的物理备份或快照**——`--link` 和 `--swap` 都不给你后悔的机会。

其余常用选项：

| 选项 | 作用 |
| :--- | :--- |
| `-c` / `--check` | 只检查不升级，**旧集群仍在运行时也能跑**；建议带上将要使用的传输模式一起检查 |
| `-j` / `--jobs` | 并行处理多个库与表空间，起点取 CPU 核数 |
| `-N` / `--no-sync` | 不等 fsync 落盘，更快但崩溃会留下损坏的数据目录，只适合演练 |
| `--no-statistics` | 不搬运优化器统计（18 起默认搬运） |
| `--set-char-signedness=` | 跨平台迁移时显式指定 `char` 的符号性 |

## What Does Not Transfer

`pg_upgrade` 搬的是关系文件与大部分优化器统计，但有几类东西搬不过去，必须在升级后重建：

| 对象 | 是否搬运 | 处置 |
| :--- | :--- | :--- |
| 堆表与索引文件 | 是 | 无需操作 |
| 普通列统计（`pg_statistic`） | 是（18 起默认） | `--no-statistics` 时才需要全量 ANALYZE |
| `CREATE STATISTICS` 扩展统计 | **否** | 升级后 `ANALYZE` 重建 |
| 累积统计（`pg_stat_*`） | **否** | 用 `vacuumdb --analyze-only` 触发重建 |
| 扩展的 schema 定义 | 是（随 catalog 搬） | 只需装 `.so`，不要再 `CREATE EXTENSION` |
| 自定义全文检索词典文件 | 否（文件系统对象） | 手工复制到新集群 |
| 逻辑复制槽 | 有条件搬运 | 见下节 |
| `pg_stat_statements` 历史 | **否** | 重建扩展后历史清零 |
| 大版本新增的 GUC 默认值 | — | 旧 `postgresql.conf` 会保留旧值，需逐项复核 |

最后一条最阴：升级不会"重置"配置。旧集群里为了绕开某个 bug 而调过的参数，会在新版本继续生效，可能反而变成瓶颈（典型如 `random_page_cost` 与 `effective_io_concurrency`）。

## Upgrading via Logical Replication

数据量大到 `pg_upgrade` 也顶不住停机，或者要跨多个大版本、跨平台迁移时，用逻辑复制做蓝绿：

```text
旧集群（publisher） ──逻辑复制──▶ 新集群（subscriber，先只读校验）
                                      │
                      切换窗口：停写 → 等追平 → 提升新库 → 应用改连接串
```

这套方案能成立的硬性前提（官方 29.13 节）：

- 旧逻辑复制集群的**所有成员版本 ≥ 17.0**；低于 17 的集群无法整体迁移。
- `pg_upgrade` 迁移逻辑槽时，旧集群必须 ≥ 17.0，否则**静默忽略**逻辑槽——这是最容易在升级后才发现订阅断了的原因。
- 新集群 `wal_level = logical`，`max_replication_slots` 不小于原集群。
- 升级 publisher 前先 `ALTER SUBSCRIPTION ... DISABLE`，升级后重新启用。

切换动作的顺序不能颠倒：先禁写（或把应用切到只读），等 `pg_stat_subscription` 的延迟归零，记录各表的 LSN，再 `ALTER SUBSCRIPTION ... ENABLE`/提升、改连接串。DDL 不会被逻辑复制带过去，切换前必须在两边比对 schema（`pg_dump --schema-only` 对比）。

逻辑复制的固有限制（序列、大对象、`TRUNCATE` 的细节语义、DDL）决定了它不能无脑替代 `pg_upgrade`：它解决的是停机时长，不是搬迁本身。

## Version Notes: 18 → 19

PG 19 已于 **2026-11-19** 发布（`/docs/19/release-19.html`），当前稳定线为 19。从 18 升 19 时，下面几条 18 引入的兼容性变化仍会影响升级路径：

- **数据校验和**：PG 18 起 `initdb` 默认开启 data checksums（可用 `--no-data-checksums` 关闭）。`pg_upgrade` 要求新旧集群的 checksum 设置**一致**，跨 17→18 必须显式对齐，否则检查阶段就失败。
- **统计搬运成为默认**：PG 18 的 `pg_upgrade` 会保留优化器统计，升级后不再需要全库 ANALYZE 才能恢复计划质量；但 `CREATE STATISTICS` 与累积统计仍需重建。
- **MD5 密码认证已弃用**：`CREATE ROLE`/`ALTER ROLE` 设置 MD5 密码会告警，未来大版本将移除；升级窗口是切换到 SCRAM 的好时机（见 [Connections](/docs/CS/DB/PostgreSQL/Connections.md)）。
- **异步 IO**：18 引入 `io_method` 等参数，19 上默认行为继续演进，升级后要复核这几个 GUC 而不是沿用旧值。

## Post-upgrade Checklist

```bash
# 1) 检查阶段：带上传输模式一起检查，旧库可运行
pg_upgrade --check \
  --old-datadir /var/lib/pgsql/18/data --old-bindir /usr/pgsql-18/bin \
  --new-datadir /var/lib/pgsql/19/data --new-bindir /usr/pgsql-19/bin \
  --link

# 2) 真正升级（用新版本的 pg_upgrade）
pg_upgrade --old-datadir /var/lib/pgsql/18/data --old-bindir /usr/pgsql-18/bin \
  --new-datadir /var/lib/pgsql/19/data --new-bindir /usr/pgsql-19/bin \
  --link --jobs 8

# 3) 补统计：先补"完全没有统计"的表，再刷累积统计
vacuumdb --all --analyze-in-stages --missing-stats-only --jobs 8
vacuumdb --all --analyze-only --jobs 8
```

启动新集群前还要过一遍：

1. `pg_upgrade` 生成的 `analyze_new_cluster.sh` / `delete_old_cluster.sh` 按提示执行，别忘删旧目录前先做备份。
2. 复核 `postgresql.conf` 与新版本默认值的差异（尤其 `io_method`、`random_page_cost`、`effective_io_concurrency`、`max_parallel_workers`）。
3. 重装并 `CREATE EXTENSION` 那些不随 catalog 迁移的扩展，检查版本号是否需要 `ALTER EXTENSION ... UPDATE`。
4. 重建物理备库与备份策略，确认 PITR 链路在新版本上验证过一次。
5. 观察期重点看 `pg_stat_statements` 里 plan time 与 shared read 的变化——升级后计划变化比 bug 更常见。

## Links

- [PostgreSQL](/docs/CS/DB/PostgreSQL/PostgreSQL.md)
- [Backup](/docs/CS/DB/PostgreSQL/Backup.md)
- [Replication](/docs/CS/DB/PostgreSQL/Replication.md)
- [HA](/docs/CS/DB/PostgreSQL/HA.md)
- [Extensions](/docs/CS/DB/PostgreSQL/Extensions.md)

## References

1. [PostgreSQL 官方文档: pg_upgrade](https://www.postgresql.org/docs/18/pgupgrade.html)
2. [PostgreSQL 官方文档: Upgrading a Cluster with Logical Replication](https://www.postgresql.org/docs/18/logical-replication-upgrade.html)
3. [PostgreSQL 官方文档: Migration to Version 18](https://www.postgresql.org/docs/18/release-18.html)
4. [PostgreSQL 19 发布说明](https://www.postgresql.org/docs/19/release-19.html)
