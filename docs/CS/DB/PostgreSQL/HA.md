## Introduction

高可用不是"备库在跑"，而是**主库消失时系统还能继续写，并且新旧主之间没有分叉**。PostgreSQL 自己不提供 failover，它提供的是三块可拼装的原料：物理流复制负责数据同步（见 [Replication](/docs/CS/DB/PostgreSQL/Replication.md)），timeline 与 `pg_rewind` 负责切换后的止血与旧主回归，DCS + 管理组件（Patroni/repmgr）负责判死与 promote。

所以本篇不从工具开始，而从**一次 failover 到底改了什么**开始：timeline 往上走一格、WAL 出现分歧点、旧主身份必须翻转。这三件事理解错了，换哪个 HA 工具都会在同一个地方翻车。之后再往前推到同步复制的 RPO 语义、备库读冲突、客户端重连，最后给一条跑通过的切主 + `pg_rewind` 回归路径。

| 项 | 值 |
| :--- | :--- |
| 版本基线 | PostgreSQL 18（实测镜像 `postgres:18`，18.6） |
| 实测环境 | Docker 三容器同 bridge 网络（原主 / 新主 / 回归后的旧主），`PGDATA` 用 bind mount，`postgres` 用户跑一切 PG 命令 |
| 核实日期 | 2026-12-21 |

## Availability Stack

高可用是多层合起来的结果，缺一层就会在某一类故障上失效。按"谁负责什么"分层比按产品分层更有用：

| 层 | 职责 | 代表实现 | 缺这一层的后果 |
| :--- | :--- | :--- | :--- |
| 复制层 | 把 WAL 持续送到别处 | 物理流复制、级联复制 | 备库是旧的，"切过去"等于回滚数据 |
| 仲裁层 | 判断主库死没死、谁有资格当主 | etcd / Consul / ZooKeeper / K8s Lease | 两边都以为自己该当主（脑裂） |
| 管理层 | 执行 promote、重配备库、拉起旧主 | Patroni、repmgr、pg_auto_failover | 每次切换都要人工敲命令，RTO 以小时计 |
| 路由层 | 把写流量指向当前主 | HAProxy、VIP、DNS、pgbouncer | 应用连着一台已经降级的库 |
| 客户端 | 识别主备并重连 | libpq `target_session_attrs`、驱动重试 | 切完了应用还在报错，直到人工重启 |

### Patroni

Patroni 是社区主流方案，用 **DCS** 做领导者选举与配置存储：每个节点跑一个 agent，监控本地 PG 健康、把状态写进 DCS；主库失联后 DCS 的租约过期，抢到锁的节点执行 promote；配合 `watchdog` 在节点假死时强制重启（fencing）；客户端通过 HAProxy 或服务发现拿到当前主端点。

### repmgr

repmgr 更轻：`repmgrd` 守护进程做自动 failover 与节点登记（`repmgr cluster` 命令族），配置比 Patroni 少，但没有 DCS 那一层，脑裂防护要靠外部 VIP、共享存储或手工 fencing 补上。

> [!NOTE]
>
> 工具只解决"谁来决定"，不解决"决定之后数据对不对"。切换后的正确性由 timeline 与 `pg_rewind` 保证，这是本篇后面的主线；工具选型可以换，这两条机制不能绕过。

## What Failover Actually Changes

一次 promote 会留下三样不可逆的痕迹，它们决定了后续每一步操作。

### The Timeline Bumps Once

WAL 不是一条直线，而是一族分叉的线：每个 timeline 是一条连续分支，promote 时从当前分支的末尾**岔开**，新分支编号 +1。所以第 N 次切主之后，集群在 timeline N+1 上。

实测一次 promote（备库 `pgs` 接管）：

```text
LOG:  redo done at 0/3058E38 system usage: CPU: user: 0.00 s, system: 0.02 s, elapsed: 99.10 s
LOG:  selected new timeline ID: 2
LOG:  archive recovery complete
LOG:  database system is ready to accept connections
```

切换点被记进 `pg_wal/00000002.history`，一行三元组——**从哪个 timeline 的哪个 LSN 岔出来**：

```text
1	0/3058E60	no recovery target specified
```

备库（包括后来的旧主）收到 timeline 2 的 WAL 时，必须先读这个 `.history` 才知道"我从哪里接上"。文件丢失或缺失对应 timeline 的 history，表现是恢复直接失败而不是静默出错——这算是 PG 少见的"错得比较明显"的地方。

### WAL After the Fork Is Discarded

promote 那一刻，旧主上还没送出去的 WAL 与新主继续产生的 WAL 属于**不同分支**，即使 LSN 数值可以比较，语义也不再一致。旧主最后一次与新主共享的位置叫分歧点（divergence point）。`pg_rewind` 的输出会直接告诉你它：

```text
pg_rewind: servers diverged at WAL location 0/3058E60 on timeline 1
pg_rewind: rewinding from last common checkpoint at 0/2000080 on timeline 1
pg_rewind: Done!
```

分歧点之前的旧主数据是有效的，之后的是孤儿——这就是为什么旧主不能"接着跑"，只能回退。

### The Old Primary Flips Identity

旧主活着回来时，它仍然带着自己的 `pg_control`（自认为是主、timeline 1）。**它必须先变成一个备库**：`pg_rewind` 或整库重建，然后 `standby.signal` + 指向新主的 `primary_conninfo`。实测旧主回归后的状态：

```text
in_recovery = t
表内备注     = new,old,streamed        -- 旧主自己的 old/streamed 保住了，新主的 new 也追上了
pg_wal        = 00000002.history
LOG:  starting backup recovery with redo LSN 0/2000028, checkpoint LSN 0/2000080, on timeline ID 1
LOG:  consistent recovery state reached at 0/305D920
LOG:  started streaming WAL from primary at 0/3000000 on timeline 2
```

注意最后一行：**起点是 timeline 1 的备份恢复，接上的流是 timeline 2**。这个"跨 timeline 接续"就是 `.history` 的作用。

<div style="text-align: center;">

![时间线分叉与分歧点](./img/ha-timeline-fork.svg)

</div>

<p style="text-align: center;">图 1. 时间线分叉与分歧点：promote 从分歧点岔出 timeline 2，旧主没送出去的 WAL 从此作废，回归只能靠 pg_rewind 回到分歧点重接，跨时间线接续必须读 .history。</p>

## Synchronous Replication and RPO

异步复制下，主库崩了会丢"还没送到备库的那段 WAL"；同步复制用提交阻塞换 RPO=0。代价是**写可用性变成集群可用性**。

### How Many Standbys to Wait For: Quorum and Priority

| 配置 | 语义 | 语义要点 |
| :--- | :--- | :--- |
| `synchronous_standby_names = '1 (s1, s2)'` | 老式写法，等价 `FIRST 1` | 按列表顺序取前 1 个能用的 |
| `synchronous_standby_names = 'FIRST 2 (s1, s2, s3)'` | 优先级 | 列表前 2 个**在线**的备库确认即可；`s1` 挂了就等 `s2`、`s3` |
| `synchronous_standby_names = 'ANY 2 (s1, s2, s3)'` | quorum | 任意 2 个确认即可，不挑身份——3 个里挂 1 个仍能提交 |

实测把新主配成 `ANY 1 (pgp2)` 后，复制视图的 `sync_state` 变成 quorum：

```sql
ALTER SYSTEM SET synchronous_standby_names = 'ANY 1 (pgp2)';
SELECT pg_reload_conf();
SELECT application_name, sync_state, sync_priority FROM pg_stat_replication;
-- pgp2 | quorum | 1
```

`sync_state` 的四个取值直接对应"这个备库现在算不算数"：`async`（异步备）、`potential`（在候选列表里但没轮到）、`sync`（FIRST 语义下正在被等待）、`quorum`（ANY 语义下正在被等待）。

**生产上优先 `ANY`**：`FIRST 1` 配单备库时，备库一抖动主库写入就停；`ANY 2 (s1,s2,s3)` 允许挂一台，才是"高可用"该有的形状。

### How Far to Wait: The Five synchronous_commit Levels

| 取值 | 等到什么 | 崩溃后可能丢 | 典型用途 |
| :--- | :--- | :--- | :--- |
| `off` | 本地不刷盘就返回 | 本地也可能丢最近的提交 | 批量导入、可重放任务 |
| `local` | 本地 WAL 刷盘 | 备库上的数据 | 单机也要持久、备库可落后 |
| `remote_write` | 备库**收到并写入 OS 缓存** | 备库掉电会丢 | 跨机房：省一次远端 fsync |
| `on`（默认） | 备库 **flush** 到盘 | 不丢 | 多数业务的默认 |
| `remote_apply` | 备库**已回放**，读得到 | 不丢，且备库可见 | 读写分离要求"写完立刻能读到" |

### What Sync Replication Feels Like: Writers Stall

把备库回放暂停（`pg_wal_replay_pause()`，只停回放、不停接收）后，在同一台新主上对比两种提交级别：

| 提交级别 | 结果 | 耗时 |
| :--- | :--- | :--- |
| `remote_apply` | INSERT 一直不返回，直到恢复回放才完成 | 188.45 s（`statement_timeout=3s` 无效） |
| `remote_write` | 正常返回 | 0.13 s |

`statement_timeout` 救不了它，因为**提交阶段屏蔽了中断**，源码写得很直白：

```c
	/*
	 * This should be called while holding interrupts during a transaction
	 * commit to prevent the follow-up shared memory queue cleanups to be
	 * influenced by external interruptions.
	 */
	Assert(InterruptHoldoffCount > 0);
```

即使取消信号确实进来了，等待循环的处理方式也只是发一条 WARNING **然后照常提交**——因为事务在本地已经提交了，报错会让客户端误判：

```c
		if (QueryCancelPending)
		{
			QueryCancelPending = false;
			ereport(WARNING,
					(errmsg("canceling wait for synchronous replication due to user request"),
					 errdetail("The transaction has already committed locally, but might not have been replicated to the standby.")));
			SyncRepCancelWait();
			break;
		}
```

这段在 `src/backend/replication/syncrep.c` 的 `SyncRepWaitForLSN()` 里。结论很实际：**同步复制把"可能丢数据"换成了"写操作可能无限期挂住"**。所以要么用 quorum 保证总有一个备库能确认，要么接受异步 + 更小的 RPO。

另一个容易忽略的行为：等待中的提交在主库重启后会被当作已提交（本地已落盘），重启不会"回滚"它。

## Failover Sequence

工具差异都在前三步，后四步是任何方案都必须做的。顺序错了就脑裂。

| # | 步骤 | 动作 | 判据 / 命令 |
| :--- | :--- | :--- | :--- |
| 1 | 检测 | 连续多次健康检查失败 | 连接、`SELECT pg_is_in_recovery()`、WAL 是否在推进 |
| 2 | 隔离 | **先**把旧主弄死或断网 | 关机、防火墙 drop、DCS 租约撤销、watchdog 复位 |
| 3 | 提升 | 备库切主 | `SELECT pg_promote();` 或 `pg_ctl promote` |
| 4 | 重配 | 其余备库改指向新主 | 改 `primary_conninfo`，保留原复制槽名 |
| 5 | 旧主回归 | rewind 或重建 | `pg_rewind` / `pg_basebackup` |
| 6 | 切流 | 客户端连到新主 | `target_session_attrs=read-write`、VIP 漂移 |
| 7 | 校验 | 数据与复制都正常 | 行数、`pg_stat_replication`、序列、逻辑槽 |

第 2 步是唯一不能省的：**promote 之前旧主必须已经不可能再接受写入**。反过来做（先 promote 再关旧主）在"网络分区"这种故障里 100% 脑裂——两边都还在写，最后只能二选一丢数据。

第 3 步实测输出见上一节日志：`selected new timeline ID: 2`。`pg_promote()` 返回布尔值只代表"命令已下达"，真实生效要看 `pg_is_in_recovery()` 变 `f`。

<div style="text-align: center;">

![七步切换顺序](./img/ha-failover-ladder.svg)

</div>

<p style="text-align: center;">图 2. 七步切换顺序：隔离必须排在 promote 之前，这一步是唯一真正防脑裂的动作；后面五步是把“决定”落成“数据与流量都对”。</p>

## pg_rewind

`pg_rewind` 解决一个问题：旧主回来了，但它和分歧点之后的新主已经分叉，**怎么用最小的代价把它变成新主的合法备库**。它不复制整个数据目录，只复制分歧点之后被改动的块——所以对"只差几分钟"的场景，代价远小于重建。

### Prerequisites

| 前提 | 说明 | 不满足时的表现 |
| :--- | :--- | :--- |
| 同源 | 两者曾属同一集群 | 无法定位共同祖先，直接拒绝 |
| 能判断块是否改动 | 目标开启 `wal_log_hints` 或 data checksums | 报错要求开启其中之一 |
| 目标 `pg_wal` 覆盖到分歧点 | 否则需要 `-c` 从 `restore_command` 取 | `could not find previous WAL record at ...` |
| 目标干净关闭 | 否则默认先用单用户模式做崩溃恢复 | 见下方"WAL 被删掉"的坑 |
| 有足够权限 | `--source-server` 需要能连源库的普通角色 | 连接被拒 |

PG 18 的 `initdb` 默认开启 data checksums（`pg_controldata` 显示 `Data page checksum version: 1`），所以新集群上这条前提自动满足；老集群升上来的、或者 `initdb --no-data-checksums` 建的库，需要 `wal_log_hints = on`。

### The Commands and the Pitfall You Will Hit

```bash
# 1) 先把旧主的 WAL 段另存一份
#    pg_rewind 发现目标没干净关闭时，会先用单用户模式做崩溃恢复，
#    随后的 shutdown checkpoint 会回收"分歧点之前"的 WAL 段 —— 而它下一步正要读这些段
cp -a /p1/pg_wal/. /walkeep/

# 2) 让目标自己补 WAL：指向刚才的副本
echo "restore_command = 'cp /walkeep/%f %p'" >> /p1/postgresql.conf
rm -f /p1/postmaster.pid

# 3) 必须以 postgres 用户运行（root 会被拒绝），-c 表示用目标的 restore_command 取 WAL
pg_rewind -D /p1 -c --source-server="host=pgs port=5432 user=postgres password=pg"
```

`-c`（`--restore-target-wal`）是关键开关：没有它，`pg_rewind` 只在目标 `pg_wal` 里找 WAL，找不到就放弃；有了它，会调用目标配置里的 `restore_command` 去别处取。

实测中间那段单用户崩溃恢复的日志，正好展示了 WAL 是被 `restore_command` 从副本补回来的：

```text
LOG:  database system was not properly shut down; automatic recovery in progress
LOG:  redo starts at 0/2000028
LOG:  redo done at 0/3058E38
pg_rewind: servers diverged at WAL location 0/3058E60 on timeline 1
pg_rewind: rewinding from last common checkpoint at 0/2000080 on timeline 1
pg_rewind: Done!
```

两点补充：

- `pg_rewind` 会**整份覆盖目标的数据文件与配置文件**——目标上的 `postgresql.conf` 定制会丢，要先备份或改用 `include` 分文件。
- `--no-ensure-shutdown` 可以跳过自动崩溃恢复，前提是你确定目标已经干净关闭；跳过之后 `-c` 依然需要，因为块级同步完还要追 WAL。

### When to Rewind and When to Rebuild

| 场景 | 选择 | 理由 |
| :--- | :--- | :--- |
| 旧主只落后几分钟，数据目录完好 | `pg_rewind` | 只传改动块，分钟级 |
| 旧主磁盘损坏 / 版本不同 / 从未同源 | `pg_basebackup` 重建 | rewind 的前提不成立 |
| 旧主被误 promote 且写入很多 | 评估后重建 | 分歧点太早，rewind 传的块可能接近全量 |
| 需要换机、换盘、换版本 | 重建 | rewind 只同步数据，不搬机器 |

## Avoiding Split Brain

脑裂的根因永远是"两个实例都认为自己是主，并且都能被客户端写到"。防护手段按可靠性排序：

1. **Fencing（物理隔离）**：DCS 租约拿不到就断电/重启节点，或让 watchdog 硬复位机器。这是唯一真正可靠的——软件层永远无法确认对方是否还在写。
2. **隔离窗口**：promote 前先确认旧主已不可达（iptables drop + 确认连接超时），而不是"ping 不通就算了"。
3. **DCS 租约**：etcd/Consul 的 TTL 让"主"这个身份变成需要持续续租的租约，停止续租即自动失效。
4. **网络层**：写 VIP 只挂在一个节点、切换由同一套仲裁驱动，不要让 VIP 和 promote 各自为政。

> [!WARNING]
>
> 旧主恢复供电后**不要直接 `pg_ctl start`**。它带着旧的 `pg_control`（自认为主），一起来就可能接受写入。正确顺序永远是：先 `pg_rewind`（或重建），再以 `standby.signal` 启动。

## Standby Query Conflicts

备库要回放 WAL，回放可能和正在跑的查询冲突：查询的快照想看某个行版本，主库的 vacuum 已经把它清理掉了。冲突种类和处置方式：

| 冲突类型 | 触发 | 默认处置 |
| :--- | :--- | :--- |
| snapshot | 主库 vacuum 清理了备库快照还需要看的死行 | 等 `max_standby_streaming_delay` 后取消查询 |
| lock | 回放需要 `ACCESS EXCLUSIVE`，备库查询正持有表锁 | 同上 |
| buffer pin | 回放要改的页面被备库查询 pin 住 | 同上 |
| tablespace | 主库 DROP TABLESPACE，备库还有查询在用 | 立即取消 |
| database | 主库 DROP DATABASE | 立即取消 |
| logical slot | 主库需要推进 slot 的 catalog horizon（PG 16+） | 使 slot 失效 |

三个关键参数：

| 参数 | 默认 | 作用 |
| :--- | :--- | :--- |
| `max_standby_streaming_delay` | `30s` | 流式回放时最多为查询等多久，超时即取消 |
| `max_standby_archive_delay` | `30s` | 从归档恢复 WAL 时的等待上限 |
| `hot_standby_feedback` | `off` | 把备库最老快照的 xmin 回传给主库，让主库 vacuum 别清 |

### Measured: No Feedback, Long Query Killed

备库（`max_standby_streaming_delay = 0`）在一个 `REPEATABLE READ` 事务里取快照后等待 10 秒；期间主库 `UPDATE` 全表并 `VACUUM`（输出 `tuples: 202 removed`）：

```text
 snapshot_taken |   202
psql:<stdin>:5: FATAL:  terminating connection due to conflict with recovery
DETAIL:  User query might have needed to see row versions that must be removed.
HINT:  In a moment you should be able to reconnect to the database and repeat your command.
```

注意是 `FATAL` 断连接，不是普通 `ERROR`：回放必须继续，备库只能把整个会话踢掉。

冲突判定发生在回放侧——回放一条清理记录时，拿被清理的 xmin 去查备库上谁还在用更老的快照：

```c
	backends = GetConflictingVirtualXIDs(snapshotConflictHorizon,
										 locator.dbOid);
	ResolveRecoveryConflictWithVirtualXIDs(backends,
										   PROCSIG_RECOVERY_CONFLICT_SNAPSHOT,
										   WAIT_EVENT_RECOVERY_CONFLICT_SNAPSHOT,
										   true);
```

这段在 `src/backend/storage/ipc/standby.c` 的 `ResolveRecoveryConflictWithSnapshot()`。

### Measured: With Feedback, Dead Rows Pinned

同样的流程，备库先 `hot_standby_feedback = on` + `wal_receiver_status_interval = 1s`，再跑一次；这次主库的 vacuum 变成：

```text
tuples: 0 removed, 504 remain, 252 are dead but not yet removable
removable cutoff: 773, which was 1 XIDs old when operation ended
```

备库查询正常返回 252 行，没有冲突。原因在接收侧——walreceiver 只在自己开了 feedback 时才去算最老 xmin 并上报：

```c
	if (hot_standby_feedback)
	{
		GetReplicationHorizons(&xmin, &catalog_xmin);
	}
	else
	{
		xmin = InvalidTransactionId;
		catalog_xmin = InvalidTransactionId;
	}
```

这段在 `src/backend/replication/walreceiver.c` 的 `XLogWalRcvSendHSFeedback()`。

### Choosing Between Them

| 备库用途 | `hot_standby_feedback` | 备注 |
| :--- | :--- | :--- |
| 报表 / 长分析查询 | `on` | 换主库表膨胀，换备库查询稳定；配 `max_standby_streaming_delay` 一起调 |
| 纯 HA 备库（不接读） | `off` | 没有任何查询会冲突，不必给主库留死行 |
| 读写分离 + 秒级一致性要求 | `on` + `remote_apply` | 否则"写完立刻读"读到旧值 |
| 备库延迟很大 | `off` + 监控 | feedback 会让主库 vacuum 无力，延迟越大膨胀越狠 |

> [!NOTE]
>
> feedback 有滞后：`wal_receiver_status_interval`（默认 10s）才发一次。所以它降低冲突概率但不保证零冲突——建库初期或长事务刚开始的那一瞬间仍可能撞上。

## Client Reconnection

切主对客户端只有一个要求：**能发现"这台不是主了"并换一台**。libpq 从 10 起支持多 host 连接串 + `target_session_attrs`，按顺序尝试直到满足条件：

```bash
# 主备都写进连接串，只接受可写的那个
psql "host=pgp2,pgs port=5432 dbname=postgres target_session_attrs=read-write"
```

实测三种取值在同一对主备上的落点：

| 连接串 | 实际连到 | `pg_is_in_recovery()` |
| :--- | :--- | :--- |
| `host=pgp2,pgs`（默认 `any`） | 第一台 `pgp2`（备库） | `t` |
| `+ target_session_attrs=read-write` | 跳过备库，连 `pgs`（主库） | `f` |
| `+ target_session_attrs=read-only` | `pgp2`（备库） | `t` |

PG 17+ 还多了 `prefer-standby`（优先备库、没有备库才连主）与 `standby`（只连备库）。`read-write` 的判定条件是"不在恢复中 **且** `default_transaction_read_only = off`"，所以把备库设成只读也逃不掉被跳过。

应用侧还要注意三件事：

- **错误码分级重试**：`57P01`（admin shutdown）、`57P03`（cannot connect now）、`08006`（连接异常）值得重试；`25006`（read_only_sql_transaction）说明写到了备库，必须先换端点再重试，否则越试越错。
- **长连接不会自己搬家**：连接池里的旧连接在主库降级后仍然"活着"，直到下一次写失败。要么缩短连接寿命，要么靠 pgbouncer/pooler 的重连机制。
- **切主瞬间在途事务**：已提交但未返回的事务，客户端看到的是错误；重试前要确认业务是否幂等。

## Monitoring

复制相关的三张视图分工明确：主库看 `pg_stat_replication`（每个 walsender 一行），备库看 `pg_stat_wal_receiver`（一行），逻辑复制看 `pg_stat_subscription` / `pg_stat_subscription_stats`。

| 列 | 含义 | 排障用法 |
| :--- | :--- | :--- |
| `state` | `startup` / `catchup` / `streaming` / `backup` | 长期 `catchup` = 备库追不上 |
| `sent_lsn` | 主库已发出 | 与 `write_lsn` 差 = 网络/备库处理慢 |
| `write_lsn` | 备库已写入 OS | 与 `flush_lsn` 差 = 备库 fsync 慢 |
| `flush_lsn` | 备库已刷盘 | `synchronous_commit=on` 等的就是它 |
| `replay_lsn` | 备库已回放 | 与 `flush_lsn` 差 = 回放慢（可能被长查询拖住） |
| `replay_lag` | 时间维度的延迟 | 没有新 WAL 时可能为 `NULL`，别拿它当唯一指标 |
| `sync_state` | `async` / `potential` / `sync` / `quorum` | 同步复制是否真的在生效 |

延迟用 LSN 差值比用 `*_lag` 稳：

```sql
SELECT application_name, state, sync_state,
       pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), replay_lsn)) AS replay_behind
FROM pg_stat_replication;
```

备库侧一行就够用：

```sql
SELECT status, receive_start_lsn, written_lsn, flushed_lsn, latest_end_lsn, slot_name
FROM pg_stat_wal_receiver;
```

`status` 停在 `streaming` 但 `latest_end_lsn` 不前进，基本可以断定主库那边没在发（备库被 `max_wal_senders` 挤掉、或 `pg_hba` 没配）。其余运维指标：

| 指标 | 来源 | 告警含义 |
| :--- | :--- | :--- |
| 复制延迟 | `pg_stat_replication.replay_lsn` 差值 | 备库落后主库，RPO 风险 |
| 未消费 WAL | `pg_replication_slots.confirmed_flush_lsn` vs `pg_current_wal_lsn()` | 复制槽堆积撑爆 `pg_wal` |
| 表膨胀 | `pg_stat_user_tables.n_dead_tup` | feedback 开着时尤其要看 |
| 连接数 | `pg_stat_activity` / pgbouncer | 接近 `max_connections` 或 client 等待 |
| 锁等待 | `pg_locks` + `pg_stat_activity` | 长事务阻塞（见 [Lock](/docs/CS/DB/PostgreSQL/Lock.md)） |
| XID 年龄 | `age(relfrozenxid)` | 逼近回绕（见 [MVCC](/docs/CS/DB/PostgreSQL/MVCC.md)） |

## Connection Pooling

PG 是 one-process-per-connection 模型，连接数过高时 backend 私有内存（relcache/syscache/MemoryContext）线性膨胀。`max_connections`、`pool_mode` 三种模式的精确语义与兼容性边界统一在 [Connections](/docs/CS/DB/PostgreSQL/Connections.md) 展开，HA 视角只关心两点：

- 池化把后端连接数从"客户端数"压到"并发事务数"，这是连接风暴期间超级用户仍能登录救火的前提（配合 `superuser_reserved_connections`）。
- `transaction` / `statement` 模式下 session 级状态（临时表、`SET`、`LISTEN`、`WITH HOLD` 游标）不可跨事务复用，应用若依赖这些会出错，务必先在预发验证。切主时这些连接还额外要经历一次"全部作废"。

## Connection Storm

连接风暴（大量客户端瞬间建连）会拖垮 PG：每个 backend 都有私有内存与启动开销。**切主是它最常见的触发场景**——所有连接同时发现旧端点不可用，然后一起重连。

- 前端强制池化（pgbouncer `transaction` 模式）
- 合理设 `max_connections` 并配合 `pool_size` / `max_client_conn`
- 重连加退避与抖动（jitter），别让整批客户端在同一毫秒涌进来

## Walkthrough

一次完整演练的命令序列（Docker、`postgres:18`，三个容器同一网络）。关键点已在上文解释，这里只给可复现的骨架：

```bash
# 0) 主库：必须先把 replication 放行，否则备库连上来就被拒（见 Pitfalls）
docker exec -u postgres pgp bash -c \
  "printf 'host replication all all scram-sha-256\n' >> /p1/pg_hba.conf"
docker exec pgp psql -U postgres -c "SELECT pg_reload_conf();"
docker exec pgp psql -U postgres -c "CREATE ROLE repl WITH REPLICATION LOGIN PASSWORD 'repl';"

# 1) 基础备份：-R 自动写 standby.signal 与 primary_conninfo
docker exec -e PGPASSWORD=repl -u postgres pgp \
  pg_basebackup -h 127.0.0.1 -U repl -D /backup/s1 -Fp -Xs -R -c fast

# 2) 备库启动，确认复制真的在跑（不是"看起来在跑"）
docker exec pgs psql -U postgres -c "SELECT application_name, state FROM pg_stat_replication;"

# 3) 模拟主库崩溃 → 提升备库
docker kill pgp
docker exec pgs psql -U postgres -c "SELECT pg_promote();"
docker exec pgs psql -U postgres -c "SELECT pg_is_in_recovery();"   # 必须为 f

# 4) 旧主保 WAL → pg_rewind → 以备库身份回归
cp -a /p1/pg_wal/. /walkeep/
echo "restore_command = 'cp /walkeep/%f %p'" >> /p1/postgresql.conf
pg_rewind -D /p1 -c --source-server="host=pgs port=5432 user=postgres password=pg"
touch /p1/standby.signal

# 5) 校验：备库在恢复中、数据包含切换前后的写入、复制视图里能看到它
docker exec pgp2 psql -U postgres -c "SELECT pg_is_in_recovery(), count(*) FROM t;"
docker exec pgs  psql -U postgres -c "SELECT application_name, state FROM pg_stat_replication;"
```

实测第 5 步的结果：`in_recovery = t`、行数 200、备注包含 `old`（切主前）、`streamed`（切主前已同步）、`new`（切主后新主写入），新主侧看到 `pgp2 streaming`。

## Common Pitfalls

1. **`pg_hba.conf` 没有 replication 条目**：备库报 `no pg_hba.conf entry for replication connection`，主库 `pg_stat_replication` 一直为空。镜像默认配置里往往没有这一行，做基础备份**之前**加上并 reload，备库会从备份里继承。
2. **备份写进了容器临时层**：`pg_basebackup -D /backup/s1` 而 `/backup` 没挂出来，宿主机目录是空的，备库启动时报 "Database is uninitialized"。
3. **`pg_rewind` 前不保 WAL**：ensure-shutdown 的崩溃恢复 + shutdown checkpoint 会把分歧点之前的段回收掉，紧接着的扫描就报 `could not find previous WAL record`。保住 `pg_wal` 副本 + `-c` 才能补回来。
4. **用 root 跑 `pg_rewind`**：直接 `cannot be executed by "root"`，换成 `postgres` 用户。
5. **rewind 后忘记 `standby.signal`**：旧主起来又是主库，等于二次脑裂。
6. **`FIRST 1` + 单备库**：备库一抖动，主库所有写入挂住，`statement_timeout` 也救不了。
7. **备库长查询莫名被 `FATAL` 断开**：`hot_standby_feedback` 没开、`max_standby_streaming_delay` 又很小。
8. **只监控 `pg_is_in_recovery()`**：备库可以是"在恢复中但 WAL 早就不动了"，要看 `latest_end_lsn` 是否推进。

## Links

- [PostgreSQL](/docs/CS/DB/PostgreSQL/PostgreSQL.md)
- [Upgrade](/docs/CS/DB/PostgreSQL/Upgrade.md)
- [MySQL replica](/docs/CS/DB/MySQL/replica.md)

## References

1. [PostgreSQL 官方文档: Log-Shipping Standby Servers](https://www.postgresql.org/docs/18/warm-standby.html)
2. [PostgreSQL 官方文档: pg_rewind](https://www.postgresql.org/docs/18/app-pgrewind.html)
3. [PostgreSQL 官方文档: Hot Standby](https://www.postgresql.org/docs/18/hot-standby.html)
4. [PostgreSQL 官方文档: pg_stat_replication](https://www.postgresql.org/docs/18/monitoring-stats.html#MONITORING-PG-STAT-REPLICATION-VIEW)
5. [PostgreSQL 18 发布说明（checksums 默认开启）](https://www.postgresql.org/docs/18/release-18.html)
6. [Patroni 文档](https://patroni.readthedocs.io/) · [repmgr 文档](https://www.repmgr.org/) · [pgbouncer 文档](https://www.pgbouncer.org/)
7. [源码: `src/backend/replication/syncrep.c`](https://gitee.com/mirrors/PostgreSQL/blob/REL_18_STABLE/src/backend/replication/syncrep.c)
8. [源码: `src/backend/storage/ipc/standby.c`](https://gitee.com/mirrors/PostgreSQL/blob/REL_18_STABLE/src/backend/storage/ipc/standby.c)
9. [源码: `src/backend/replication/walreceiver.c`](https://gitee.com/mirrors/PostgreSQL/blob/REL_18_STABLE/src/backend/replication/walreceiver.c)
