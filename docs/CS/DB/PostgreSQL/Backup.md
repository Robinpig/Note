## Introduction

备份不是"复制一份数据"，而是"留下一条能走回去的路"：**基础备份**给出某个时刻的整库镜像，**WAL 归档**给出这个时刻之后的每一步变更，两者合起来才支撑 PITR（Point-in-Time Recovery）。只做前者，只能回到备份结束那一刻；只做后者，没有起点可回放。

所以本篇以恢复为主线：先说清一致性从哪来，再讲全量、增量与归档各自的责任，最后用一次真实恢复把"恢复到指定点"跑通。判断备份是否有效只有一条标准——**能不能恢复出来**，其余都是准备工作。

| 项 | 值 |
| :--- | :--- |
| 版本基线 | PostgreSQL 18（实测镜像 `postgres:18`，18.6） |
| 实测环境 | Docker 容器，`$PGDATA` 默认 `/var/lib/postgresql/18/docker`，归档与备份目录用 bind mount |
| 核实日期 | 2026-12-21 |

## Backup Matrix

| 方式 | 工具 | 一致性来源 | 能回到 | 主要代价 |
| :--- | :--- | :--- | :--- | :--- |
| 逻辑备份 | `pg_dump` / `pg_dumpall` | 单个事务快照 | 备份开始时刻，库级或表级 | 慢，恢复要重放 SQL、重建索引 |
| 物理全量 | `pg_basebackup` | backup mode + checkpoint + WAL 起止点 | 备份结束时刻 | 整实例体积，不可选表 |
| 物理增量 | `pg_basebackup -i`（PG 17+） | 同上，只传改动块 | 同全量，但需合并 | 依赖链要自己记账 |
| 全量 + 归档 WAL | `pg_basebackup` + `archive_command` | 物理一致 + 连续 WAL | 备份之后的任意一秒 | 归档链路必须无缺口 |
| 工业级 | pgBackRest / barman / wal-g | 同上，额外管保留策略与校验 | 同上 | 多一层工具要维护 |

## What Makes a Backup Consistent

逻辑备份的一致性来自快照：`pg_dump` 在一个事务里读，全程看到同一份数据，不阻塞读写；并行导出时它靠**同步快照**让多个连接看到同一份数据（`-j` 只能配 `-Fd` 目录格式，且会开 `njobs + 1` 个连接）。

物理备份的一致性来自另一套机制：进入 backup mode → 触发 checkpoint → 记录起始 LSN → 复制文件 → 记录结束 LSN。`pg_basebackup` 会自动完成这一进一出，不需要手工调函数：

> pg_basebackup makes sure the server is put into and out of backup mode automatically.

低层 API 是 `pg_backup_start()` / `pg_backup_stop()`（PG 15 起改名，老资料里的 `pg_start_backup` / `pg_stop_backup` 是旧名）。停止备份后，数据目录里会留下 `backup_label`（起止 WAL 位置与检查点信息）和 `backup_manifest`（逐文件清单，供校验）。

由此得到一条硬约束：**恢复目标必须晚于基础备份的结束点**，不能回到备份进行中的某个时刻——那时文件还在被复制，副本本身不是一致状态。要回到更早，只能退回上一个基础备份再往前滚。

## Logical Backup

```bash
# 单库，目录格式 + 4 路并行
pg_dump -Fd -j 4 -d appdb -f appdb.dumpdir
pg_restore -d appdb -j 4 appdb.dumpdir

# 全局对象（角色、表空间）单独导
pg_dumpall -g -f globals.sql
```

几个容易踩的点：

- `-Fc` 自定义格式**不能**配 `-j` 并行（只有目录格式能让多进程同时写文件）；单文件格式想快，只能靠压缩和调 `-Z`。
- `pg_dump` 不导角色与表空间，`pg_dumpall -g` 才导；恢复到新实例时先灌 globals 再灌库。
- 恢复到已有库不会自动清理多余对象，`--clean` 或先建空库更可控。
- 备份里不含统计信息，恢复后跑一次 `ANALYZE`，否则第一天的计划可能全错（见 [Statistics](/docs/CS/DB/PostgreSQL/Statistics.md)）。

逻辑备份的不可替代之处是**粒度**：单表回滚、跨版本迁移、跨平台搬迁都靠它。整库灾难恢复不该用它——恢复时间是"重建索引 + 重放全部 SQL"，大库按小时计。

## Physical Backup

```bash
# 最常用：流式带 WAL、快速 checkpoint、自动写 standby 配置
pg_basebackup -h primary -U repl -D /backup/base -Fp -Xs -c fast -R -P
```

| 选项 | 作用 | 取舍 |
| :--- | :--- | :--- |
| `-Fp` / `-Ft` | 原样目录 / tar 包 | tar 便于传对象存储，恢复要先解包 |
| `-Xs` | 备份期间并行流式接收 WAL（默认） | 多一条复制连接，不依赖源库保留 WAL |
| `-Xf` | 备份结束后一次性取 WAL | 依赖 `wal_keep_size` 够大，否则备份直接作废 |
| `-c fast` | 立即 checkpoint | 源库 I/O 抖动一次；`spread`（默认）摊平 |
| `-R` | 写 `standby.signal` 与 `primary_conninfo` | 只适合"建备库"，做 PITR 时要去掉 |
| `-T old=new` | 表空间重映射 | 只对 `-Fp` 有效 |
| `--target=server:/path` | 备份落在服务器本地 | 需要超级用户或 `pg_write_server_files` |

`backup_manifest` 默认生成，配合 `pg_verifybackup` 可以在恢复前先确认副本没坏：

```bash
pg_verifybackup /backup/base
# backup successfully verified
```

`pg_basebackup` 走复制协议（与流复制同一条通道，见 [Replication](/docs/CS/DB/PostgreSQL/Replication.md)），账号需要 `REPLICATION` 权限；它备份的是**整个实例**，不能选库选表——要选就用 `pg_dump`。

### Incremental Backup

PG 17 起支持增量基础备份：只传自参考备份以来改动过的块。前提是源库开启 WAL summarizer（`summarize_wal = on`，需重启），由它记录"哪些块被改过"，服务端据此算出增量。

```bash
# 1) 先有全量，拿到它的 manifest
pg_basebackup -h primary -U repl -D /backup/full1 -Fp -Xs -c fast

# 2) 增量：把上一次的 manifest 交给服务端
pg_basebackup -h primary -U repl -D /backup/inc1 -Fp -Xs -c fast \
  -i /backup/full1/backup_manifest

# 3) 增量不能直接启动，必须先合并成完整目录
pg_combinebackup -o /backup/combined /backup/full1 /backup/inc1
```

实测（空实例 + 一张 3000 行的表）：

| 指标 | 全量 `full1` | 增量 `inc1` | 合并后 `combined` |
| :--- | :--- | :--- | :--- |
| 总目录 | 39 MB | 22 MB | 39 MB |
| 其中 `base/` | 22 MB | 5.2 MB | 22 MB |
| 内容形态 | 全部库目录 | 只含改动过的库（`1`/`4`/`5`），改动块写成 `INCREMENTAL.<relfilenode>` | 与全量等价的完整目录 |

读法：总目录差距不大，是因为 `-Xs` 会把备份期间的 WAL 一并带走（16 MB 一段），真正的"增量"体现在 `base/`；增量备份**不能单独恢复**，`pg_combinebackup` 按顺序叠加整条链才能得到可启动目录。

这条链的记账责任在运维侧：PG 本身不记录"哪些备份是谁的基础"，删掉中间某个增量，后面的链就全废。生产上这一步交给 pgBackRest 之类的工具，而不是自己管目录。

## WAL Archiving

归档的本质是"把 `pg_wal/` 里写满的段搬走"，段什么时候切、`fsync` 与 `synchronous_commit` 怎么配合，见 [WAL](/docs/CS/DB/PostgreSQL/WAL.md)。这里只关心搬得对不对。

```ini
wal_level = replica                    # logical 亦可，但没必要为归档抬高
archive_mode = on                      # 备库上必须 always
archive_command = 'test ! -f /archive/%f && cp %p /archive/%f'
# 或者用归档库：archive_library = 'my_archive_lib'
```

三条规则：

1. **命令必须幂等**。`test ! -f ... && cp` 的意义是：同名文件已存在就返回成功，避免重试报错导致归档卡住。
2. **备库要 `archive_mode = always`**。否则在备库上做基础备份时，`pg_backup_stop` 不会等最后那个 WAL 段归档完成，备份可能缺尾。
3. **`.backup` 与 `.history` 也要归档**。归档目录里除了 `000000010000000000000003` 这样的段文件，还会有 `000000010000000000000003.00000028.backup`（备份标签）和 `00000002.history`（时间线历史）——少了它们，恢复会找不到该走哪条时间线。

归档健康度看 `pg_stat_archiver`：

```sql
SELECT last_archived_wal, archived_count, failed_count FROM pg_stat_archiver;
```

实测跑完 12 次段切换后是 `archived_count = 12, failed_count = 0`。`failed_count` 一旦持续增长，说明命令在报错，此时 `pg_wal/` 会开始堆积——这是"备份拖垮主库"的最常见形态。

## Point-in-Time Recovery

恢复的骨架固定为六步，顺序错了就不会进入恢复模式：

```bash
# 1) 还原基础备份到新的数据目录
cp -a /backup/base/. /restore/

# 2) 写恢复配置（postgresql.conf 或 conf.d 里的文件）
cat >> /restore/postgresql.conf <<'EOF'
restore_command = 'cp /archive/%f %p'
recovery_target_name = 'pitr_target'
recovery_target_action = 'promote'
EOF

# 3) 放恢复信号文件
touch /restore/recovery.signal

# 4) 启动
pg_ctl -D /restore start

# 5) 看日志确认真到了目标点（redo done / recovery stopping before commit / consistent recovery state reached）
# 6) 确认数据后放流量
```

### Recovery Signals

两个信号文件长得像，语义完全不同：

| 文件 | 含义 | 结束行为 |
| :--- | :--- | :--- |
| `standby.signal` | 我是备库，持续跟随上游 | 永不结束，一直回放 |
| `recovery.signal` | 我在做一次性恢复 | 到达目标点后停止回放并 promote |

用 `pg_basebackup -R` 建备库会生成 `standby.signal`；做 PITR 时必须换成 `recovery.signal`，否则实例会一直等着上游，永远不 promote。恢复成功后 PG 会自己删掉 `recovery.signal`，避免下次误进恢复模式。

`restore_command` 是唯一必填项：它负责把归档里的 WAL 段"取"到 `pg_wal/`。回放走到归档尽头时，日志里出现"找不到文件"是**正常终止**，不是错误——说明能回放的都回放完了。

### Recovery Targets

| 目标 | 写法 | 典型用途 |
| :--- | :--- | :--- |
| 时间 | `recovery_target_time = '2026-12-21 10:30:00+08'` | 误删/误更新，按事发时间回 |
| LSN | `recovery_target_lsn = '0/403E0B0'` | 有精确位置（如监控记录了 LSN） |
| 命名点 | `recovery_target_name = 'before_migration'` | 变更前主动打点，最稳 |
| 事务 ID | `recovery_target_xid = '1234567'` | 理论可用，实际难定位 |
| 立即 | `recovery_target = 'immediate'` | 只要一致快照，不做任何回放 |

配套两个参数：`recovery_target_inclusive`（默认 on，包含目标那条记录）与 `recovery_target_action`（`pause` 停在目标点等人确认 / `promote` 直接转主 / `shutdown` 关库）。演练时用 `pause` 最安全：先查数据，确认无误再 `pg_wal_replay_resume()`；线上抢修要快，用 `promote`。

### Timelines

每次归档恢复完成，PG 都会开一条**新时间线**：`00000001` 是原始历史，恢复到某点后 promote 得到 `00000002`，此后写的 WAL 都带 timeline 2。这样做的好处是"回到过去"不会覆盖原来的 WAL——同一次事故可以反复恢复到不同时间点，每条分支各占一条时间线，靠 `.history` 文件记录分叉点。

默认 `recovery_target_timeline = 'latest'`，即沿着归档里最新的时间线走。只有想回到某条旧分支时才需要显式指定编号。

## Walkthrough: Restore to a Named Point

一次完整演练，脚本级可复现（容器内归档到 `/archive`，备份到 `/backup`）：

```bash
# 主库：开归档
docker run -d --name pgpitr -e POSTGRES_PASSWORD=pg -p 55433:5432 \
  -v /tmp/pgpitr/archive:/archive -v /tmp/pgpitr/backup:/backup postgres:18 \
  -c wal_level=replica -c archive_mode=on \
  -c archive_command='test ! -f /archive/%f && cp %p /archive/%f'

# 基础备份（在容器内以 postgres 用户执行，走本地 socket）
docker exec -u postgres pgpitr \
  pg_basebackup -h /var/run/postgresql -D /backup/base -Fp -Xs -c fast
```

在 `psql` 里造数据、打命名恢复点，再写一段"应丢失"的数据：

```sql
CREATE TABLE t(id int, note text);
INSERT INTO t SELECT g,'before' FROM generate_series(1,1000) g;
SELECT pg_create_restore_point('pitr_target');   -- 返回 0/403E0B0
INSERT INTO t SELECT g,'after'  FROM generate_series(1001,2000) g;
SELECT pg_switch_wal();                          -- 切段，把 WAL 推进归档
```

停库、还原备份、放 `recovery.signal`、写好 `restore_command` 与 `recovery_target_name` 后启动，逐条查到的结果：

```text
0/403E0B0                       -- pg_create_restore_point() 返回值：命名点在 WAL 里的位置
2000                            -- 停库前 count(*)，其中 1000 行是 after

# 恢复实例启动后：
f                               -- pg_is_in_recovery()，已按 recovery_target_action 完成 promote
1000                            -- count(*)，after 那 1000 行没有回来
before                          -- SELECT DISTINCT note
t|0/403E0B0                     -- pg_last_wal_replay_lsn() = 目标 LSN
2                               -- pg_control_checkpoint().timeline_id
```

三个可以直接观察到的结论：

- 回放**恰好停在**命名点：`pg_last_wal_replay_lsn()` 与 `pg_create_restore_point()` 返回的 LSN 完全相等，多一条记录都没回放。
- promote 之后时间线从 1 变成 2，`pg_wal/` 里出现 `00000002.history` 与新的 `00000002...` 段文件——旧时间线的 WAL 一段没被覆盖。
- 归档目录里除了段文件，还有 `.00000028.backup` 标签文件；恢复时 PG 靠它确认"这个基础备份的 WAL 是完整的一套"。

## Verification and Drills

| 手段 | 命令 | 能发现什么 |
| :--- | :--- | :--- |
| 备份完整性 | `pg_verifybackup /backup/base` | 文件缺失、大小不符、校验和不匹配 |
| 归档连续性 | 比对 `pg_stat_archiver` 与 `pg_wal` 段号 | 归档断链（缺口会在恢复时才暴露） |
| 恢复演练 | 还原到临时实例 + `recovery_target_action=pause` | 恢复步骤、权限、目录、信号文件是否都对 |
| 数据核对 | 恢复后跑业务校验 SQL / 行数比对 | "恢复成功"但数据不对（恢复到错误的点） |

RPO / RTO 的粗口径：

| 方案 | RPO | 恢复粒度 | 典型 RTO |
| :--- | :--- | :--- | :--- |
| 每日逻辑备份 | 24 h | 库/表 | 小时级（重建索引占大头） |
| 每日基础备份 | 24 h | 整实例 | 分钟级（拷贝体积决定） |
| 基础备份 + 归档 WAL | 秒级（受归档延迟影响） | 任意时间点 | 分钟级 + WAL 回放时间 |
| 增量链 + 归档 | 秒级 | 任意时间点 | 多一步 `pg_combinebackup` |

演练频率比工具选型更重要：备份每周全量、演练每季度一次，比"每天备份、从没恢复过"可靠得多。

## Common Pitfalls

| 现象 | 原因 | 处理 |
| :--- | :--- | :--- |
| 恢复卡在 `restore_command` 反复失败 | 归档缺段或路径不对 | 核对段号连续性；先用 `pg_waldump` 看能否读到目标记录 |
| 报"目标时间早于备份结束" | 目标点落在基础备份进行中 | 换更早的基础备份，或改目标点 |
| 启动后直接进只读、永远不 promote | 放的是 `standby.signal` | 换成 `recovery.signal` |
| 备库上做基础备份卡住不返回 | 备库 `archive_mode` 不是 `always` | 改 `always` 后重做 |
| 跨时间线恢复失败 | 归档里缺 `.history` | 把历史文件一并归档，且不要手工清理 |
| 恢复后计划全错、慢查询暴增 | 没有统计信息 | 恢复后 `ANALYZE`，必要时先 `VACUUM ANALYZE` |
| 备份能跑但恢复出来是旧数据 | 只备份了数据目录，没归档 WAL | 补归档链路，或接受"只能回到备份时刻" |

## Links

- [PostgreSQL](/docs/CS/DB/PostgreSQL/PostgreSQL.md)
- [HA](/docs/CS/DB/PostgreSQL/HA.md)
- [Upgrade](/docs/CS/DB/PostgreSQL/Upgrade.md)
- [MySQL binlog](/docs/CS/DB/MySQL/binlog.md)

## References

1. [PostgreSQL 官方文档: Continuous Archiving and Point-in-Time Recovery](https://www.postgresql.org/docs/18/continuous-archiving.html)
2. [PostgreSQL 官方文档: pg_basebackup](https://www.postgresql.org/docs/18/app-pgbasebackup.html)
3. [PostgreSQL 官方文档: pg_combinebackup](https://www.postgresql.org/docs/18/app-pgcombinebackup.html)
4. [PostgreSQL 官方文档: pg_verifybackup](https://www.postgresql.org/docs/18/app-pgverifybackup.html)
5. [pgBackRest](https://pgbackrest.org/)
