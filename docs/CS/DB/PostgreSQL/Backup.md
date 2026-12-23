## Introduction

备份不是"复制一份数据"，而是"留下一条能走回去的路"：**基础备份**给出某个时刻的整库镜像，**WAL 归档**给出这个时刻之后的每一步变更，两者合起来才支撑 PITR（Point-in-Time Recovery）。只做前者，只能回到备份结束那一刻；只做后者，没有起点可回放。

本篇以恢复为主线：先说清一致性从哪来、`backup_label` 与 `backup_manifest` 里到底记了什么，再讲全量、增量与归档各自的责任，然后把"恢复到指定点"的每个可观察量（停在哪条 LSN、`inclusive` 差哪一条、时间线怎么分叉）逐条量出来。判断备份是否有效只有一条标准——**能不能恢复出来**，其余都是准备工作。

| 项 | 值 |
| :--- | :--- |
| 版本基线 | PostgreSQL 18（实测镜像 `postgres:18`，18.6） |
| 实测环境 | Docker 容器，`$PGDATA` 默认 `/var/lib/postgresql/18/docker`，归档与备份目录用 bind mount；恢复实例用 `pg_ctl` 起在独立目录与端口 |
| 测试数据 | 4001 行表 + 一次基础备份 + 7 个归档段（含 2 个 `.backup` 标签）+ 5 次不同目标的恢复尝试 |
| 核实日期 | 2026-12-23 |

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

这条约束违反时的报错不会提"备份"，只会说目标没到（实测：先打了恢复点、再去做基础备份，恢复日志里是这几行）：

```text
LOG:  starting backup recovery with redo LSN 0/3000028, checkpoint LSN 0/3000080, on timeline ID 1
LOG:  starting point-in-time recovery to "pitr_target"
LOG:  consistent recovery state reached at 0/3000120
LOG:  redo done at 0/401C8A8
FATAL:  recovery ended before configured recovery target was reached
```

恢复点建在 `0/203E150`、而备份的重放起点是 `0/3000028`——目标落在起点之前，WAL 里根本没有那一段，只能一路回放到归档尽头再报 `FATAL`。**看到这个 FATAL，先核对"目标点 vs `backup_label` 里的 START WAL LOCATION"，而不是怀疑归档缺段。**

### Inside backup_label and backup_manifest

基础备份目录里有两个元数据文件，恢复的全部依据都在里面。`backup_label` 实测内容：

```text
START WAL LOCATION: 0/3000028 (file 000000010000000000000003)
CHECKPOINT LOCATION: 0/3000080
BACKUP METHOD: streamed
BACKUP FROM: primary
START TIME: 2026-12-23 07:53:18 UTC
LABEL: pg_basebackup base backup
START TIMELINE: 1
```

它只记**起点**（START WAL LOCATION 是 `pg_backup_start` 的 LSN，CHECKPOINT LOCATION 是这次备份所依赖的 checkpoint 位置）。终点在归档里的 `.backup` 文件里，同名段文件带 `.00000028.backup` 后缀：

```text
START WAL LOCATION: 0/6000028 (file 000000010000000000000006)
STOP WAL LOCATION: 0/6000120 (file 000000010000000000000006)
CHECKPOINT LOCATION: 0/6000080
BACKUP METHOD: streamed
BACKUP FROM: primary
START TIME: 2026-12-23 07:57:38 UTC
START TIMELINE: 1
STOP TIME: 2026-12-23 07:57:38 UTC
STOP TIMELINE: 1
```

恢复日志里那句 `completed backup recovery with redo LSN 0/6000028 and end LSN 0/6000120` 就是拿这两个文件对出来的：起点来自 `backup_label`，终点来自 `.backup`。所以**这两个文件缺一个，恢复就不知道"备份到哪算完整"**——这也是"`.backup` 必须一起归档"的真正原因。

`backup_manifest` 是 JSON，头尾各截一段：

```json
{ "PostgreSQL-Backup-Manifest-Version": 2,
"System-Identifier": 7722404396670308394,
"Files": [
{ "Path": "backup_label", "Size": 225, "Last-Modified": "2026-12-23 07:53:18 GMT", "Checksum-Algorithm": "CRC32C", "Checksum": "6f416121" },
...
],
"WAL-Ranges": [
{ "Timeline": 1, "Start-LSN": "0/3000028", "End-LSN": "0/3000120" }
],
"Manifest-Checksum": "4dec85e50e3f08822fe85c4eabcc9636ebe82c3a1403600f9a5b0de31e87d006"}
```

两个细节值得记住：

- **`WAL-Ranges` 才是"这份备份需要哪些 WAL"的权威答案**。上例只有 `0/3000028 → 0/3000120`（3 个块、24 字节），因为 `-c fast` 在备份开始时就把脏页刷完了、备份期间没有写入。备份期间有写入时，这个区间会长得多——`-Xs` 就是在补这段，`-Xf` 则要求源库把这段 WAL 留住。
- **每个文件都有独立的 CRC32C**，`Manifest-Checksum` 覆盖整份清单。`pg_verifybackup` 正是按它逐个比对：完好的副本输出 `backup successfully verified`；把 `global/1262` 里改 4 个字节，得到的是 `pg_verifybackup: error: checksum mismatch for file "global/1262"`——**能定位到具体文件**，而不是笼统说"备份坏了"。

<div style="text-align: center;">

![备份区间与时间线分叉](./img/backup-pitr-timeline.svg)

</div>

<p style="text-align: center;">图 1. 备份区间与时间线分叉：基础备份只保证“终点那一秒”是一致的，能回到哪一秒取决于之后归档 WAL 有没有缺口，恢复成功则从目标点岔出一条新时间线，旧线不被覆盖。</p>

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

<div style="text-align: center;">

![增量备份链](./img/backup-incremental-chain.svg)

</div>

<p style="text-align: center;">图 2. 增量备份链：全量交出 manifest，增量只带相对上一环的改动块，最后由 pg_combinebackup 叠成可启动目录；链上少一环，后面的全部作废。</p>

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

一次成功恢复的日志是有固定次序的，按它逐行核对比看最终结果可靠：

```text
cp: cannot stat '/archive/00000002.history': No such file or directory
LOG:  starting backup recovery with redo LSN 0/6000028, checkpoint LSN 0/6000080, on timeline ID 1
LOG:  starting point-in-time recovery to "pitr_target2"
LOG:  restored log file "000000010000000000000006" from archive
LOG:  completed backup recovery with redo LSN 0/6000028 and end LSN 0/6000120
LOG:  consistent recovery state reached at 0/6000120
LOG:  recovery stopping at restore point "pitr_target2", time 2026-12-23 07:57:38.721402+00
```

四行各管一件事：

| 日志行 | 说明什么 |
| :--- | :--- |
| `cannot stat ... 00000002.history` | 首次恢复时找不到更高时间线的历史文件，**无害**；它只是尝试继承上游分支 |
| `starting backup recovery with redo LSN ... checkpoint LSN ...` | `backup_label` 被读到，起点定了 |
| `consistent recovery state reached at ...` | 到达第一个一致性点，此后可以对外提供只读查询 |
| `recovery stopping at restore point ...` | 目标命中；`at` 包含目标记录，`before` 不包含（见下节边界实测） |

`recovery_target_action = 'pause'` 时，此时实例状态是"仍在恢复中但已停在目标点"：`pg_is_in_recovery() = t`、`pg_last_wal_replay_lsn()` 等于目标 LSN、可以连上去查数据但不能写。确认无误再 `SELECT pg_wal_replay_resume()` 让它 promote；实测 resume 之后 `pg_is_in_recovery()` 才变 `f`、`pg_control_checkpoint().timeline_id` 变 `2`。**别把"能查询"当成"已经恢复完"**——pause 状态下它一直在恢复模式里等着。

### Recovery Targets

| 目标 | 写法 | 典型用途 |
| :--- | :--- | :--- |
| 时间 | `recovery_target_time = '2026-12-21 10:30:00+08'` | 误删/误更新，按事发时间回 |
| LSN | `recovery_target_lsn = '0/403E0B0'` | 有精确位置（如监控记录了 LSN） |
| 命名点 | `recovery_target_name = 'before_migration'` | 变更前主动打点，最稳 |
| 事务 ID | `recovery_target_xid = '1234567'` | 理论可用，实际难定位 |
| 立即 | `recovery_target = 'immediate'` | 只要一致快照，不做任何回放 |

配套两个参数：`recovery_target_inclusive`（默认 on，包含目标那条记录）与 `recovery_target_action`（`pause` 停在目标点等人确认 / `promote` 直接转主 / `shutdown` 关库）。演练时用 `pause` 最安全：先查数据，确认无误再 `pg_wal_replay_resume()`；线上抢修要快，用 `promote`。

`inclusive` 到底差哪一条记录，可以精确量出来。先用 `pg_waldump` 找到某次提交的记录位置：

```text
rmgr: Transaction len (rec/tot):     34/    34, tx:        770, lsn: 0/0702EFF8, prev 0/0702EFB0, desc: COMMIT 2026-12-23 07:57:38.725095 UTC
```

然后把目标 LSN 设成这条 COMMIT 的起点 `0/0702EFF8`，只改 `inclusive`：

| 配置 | 日志 | 恢复出的行数 |
| :--- | :--- | :--- |
| `recovery_target_inclusive = 'off'` | `recovery stopping before WAL location (LSN) "0/702EFF8"` | 4000 |
| `recovery_target_inclusive = 'on'` | `recovery stopping after WAL location (LSN) "0/702EFF8"` | **4001** |

差的正是那条 COMMIT 对应的一行（`id = 5000`）。反过来，如果目标 LSN 给的是**提交之后**的位置（`0/0702F020`），`off` 也会把这条提交回放进来——**`inclusive` 判的是"记录是否跨过目标 LSN"，不是"事务时间是否早于目标"**，这是最容易设错的一处。

### Timelines

每次归档恢复完成，PG 都会开一条**新时间线**：`00000001` 是原始历史，恢复到某点后 promote 得到 `00000002`，此后写的 WAL 都带 timeline 2。这样做的好处是"回到过去"不会覆盖原来的 WAL——同一次事故可以反复恢复到不同时间点，每条分支各占一条时间线，靠 `.history` 文件记录分叉点。

默认 `recovery_target_timeline = 'latest'`，即沿着归档里最新的时间线走。只有想回到某条旧分支时才需要显式指定编号。

promote 之后 `pg_wal/` 里实测多出两样东西：

```text
00000002.history        内容：1	0/701D570	at restore point "pitr_target2"
000000020000000000000008
```

`.history` 的格式是"源时间线 → 分叉 LSN → 原因"，原因字符串直接取自恢复目标（`at restore point "..."`、`at recovery target time ...`）。一条记录就能告诉后来的恢复：想走时间线 1 的历史，必须从 `0/701D570` 之前分叉。

**这里有个容易被忽略的坑**：恢复实例通常会把 `archive_mode` 关掉（避免恢复过程往归档里写东西），于是新建的 `00000002.history` 只落在**本地 `pg_wal`**，不会进归档目录——实测恢复完成后 `ls /archive | grep history` 为空。如果之后要拿这条时间线继续做备份/恢复，必须手动把它拷进归档，或者在恢复实例上重新开归档。归档里缺 `.history`，下次跨时间线恢复就会报"找不到该走哪条分支"。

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

**顺序很关键：先做备份，再造数据、打点**。反过来做就会撞上上一节的 FATAL。

```bash
# 1) 基础备份（此刻表里已有前 1000 行）
docker exec -u postgres pgpitr \
  pg_basebackup -h /var/run/postgresql -D /backup/base2 -Fp -Xs -c fast
```

```sql
-- 2) 备份之后：造数据 → 打命名点 → 再写一批"应丢失"的数据
INSERT INTO t SELECT g,'second_before' FROM generate_series(2001,3000) g;
SELECT pg_create_restore_point('pitr_target2');   -- 返回 0/701D570
INSERT INTO t SELECT g,'after'  FROM generate_series(3001,4000) g;
INSERT INTO t VALUES (5000,'boundary');
SELECT pg_current_wal_lsn();                      -- 0/702F020
SELECT pg_switch_wal();                           -- 切段，把 WAL 推进归档
```

还原备份、放 `recovery.signal`、写好 `restore_command` 与 `recovery_target_name`（`recovery_target_action = 'pause'`）后启动，逐条查到的结果：

```text
0/701D570                       -- pg_create_restore_point() 返回值：命名点在 WAL 里的位置
4001                            -- 停库前 count(*)：2000 行 second_before + 1000 行 after + 1 行 boundary

# 恢复实例启动后（pause 状态）：
t                               -- pg_is_in_recovery()：还在恢复模式，能查不能写
0/701D570                       -- pg_last_wal_replay_lsn()，与命名点完全相等
3000                            -- count(*)：after 与 boundary 都没回来
second_before                   -- SELECT DISTINCT note

# SELECT pg_wal_replay_resume() 之后：
f                               -- pg_is_in_recovery()
2                               -- pg_control_checkpoint().timeline_id
```

三个可以直接观察到的结论：

- 回放**恰好停在**命名点：`pg_last_wal_replay_lsn()` 与 `pg_create_restore_point()` 返回的 LSN 完全相等，多一条记录都没回放；日志对应 `recovery stopping at restore point "pitr_target2"`。
- `pause` 与 `promote` 的差别不在"能不能查"，而在"要不要人确认"：pause 下实例仍是 `in_recovery = t`、可查询不可写，`pg_wal_replay_resume()` 之后才变主、时间线才从 1 变成 2。
- 归档目录里除了段文件，还有 `.00000028.backup` 标签文件；恢复时 PG 靠它确认"这个基础备份的 WAL 是完整的一套"（日志里的 `end LSN` 就取自它）。

## Verification and Drills

| 手段 | 命令 | 能发现什么 |
| :--- | :--- | :--- |
| 备份完整性 | `pg_verifybackup /backup/base` | 文件缺失、大小不符、CRC32C 不匹配（报具体路径） |
| 只验文件不验 WAL | `pg_verifybackup -n /backup/base` | 跳过 WAL 解析；默认它会去解析 `WAL-Ranges` 对应的段 |
| 归档连续性 | 比对 `pg_stat_archiver` 与 `pg_wal` 段号 | 归档断链（缺口会在恢复时才暴露） |
| 恢复演练 | 还原到临时实例 + `recovery_target_action=pause` | 恢复步骤、权限、目录、信号文件是否都对 |
| 数据核对 | 恢复后跑业务校验 SQL / 行数比对 | "恢复成功"但数据不对（恢复到错误的点） |

`pg_verifybackup` 的三个开关值得记清，它并不是"只看文件"：默认会按 manifest 的 `WAL-Ranges` 去解析对应 WAL 段（`-n` / `--no-parse-wal` 才跳过），`-s` / `--skip-checksums` 跳过逐文件校验和，`-w` / `--wal-directory` 指定 WAL 所在目录（WAL 不在备份目录时要给）。给错目录、缺段，它会在"文件都对"之后单独报 WAL 的问题——这两类失败要分开看。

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
| 报 `FATAL: recovery ended before configured recovery target was reached` | 目标点早于 `backup_label` 的 START WAL LOCATION（恢复点建在备份之前） | 换更早的基础备份，或把恢复点建在备份之后 |
| 报"目标时间早于备份结束" | 目标点落在基础备份进行中 | 同上 |
| 启动后直接进只读、永远不 promote | 放的是 `standby.signal`，或 `recovery_target_action = 'pause'` 没人 resume | 换成 `recovery.signal`；或 `SELECT pg_wal_replay_resume()` |
| 备库上做基础备份卡住不返回 | 备库 `archive_mode` 不是 `always` | 改 `always` 后重做 |
| 跨时间线恢复失败 | 归档里缺 `.history`（恢复实例常关着 `archive_mode`，历史文件只落在本地 `pg_wal`） | 把历史文件拷进归档，且不要手工清理 |
| 恢复后计划全错、慢查询暴增 | 没有统计信息 | 恢复后 `ANALYZE`，必要时先 `VACUUM ANALYZE` |
| 备份能跑但恢复出来是旧数据 | 只备份了数据目录，没归档 WAL | 补归档链路，或接受"只能回到备份时刻" |
| `inclusive=off` 却没排除掉那笔事务 | 目标 LSN 给到了提交记录**之后**；`inclusive` 判的是记录是否跨过 LSN | 用 `pg_waldump` 取 COMMIT 记录的起始 LSN 再设目标 |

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
5. [PostgreSQL 官方文档: Recovery Target 参数族](https://www.postgresql.org/docs/18/runtime-config-wal.html#RUNTIME-CONFIG-WAL-RECOVERY-TARGET)
6. [PostgreSQL 官方文档: pg_waldump（按 LSN 定位提交记录）](https://www.postgresql.org/docs/18/pgwaldump.html)
7. [pgBackRest](https://pgbackrest.org/)
