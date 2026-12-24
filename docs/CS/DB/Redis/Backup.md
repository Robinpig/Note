## Introduction

> [!IMPORTANT]
> 版本基线 **Redis 8.12.2**。本页讲**逻辑备份**这条路：`BACKUP`（8.10 起的一套在线快照目录）、`DUMP` / `RESTORE`（单键序列化）、`MIGRATE`（跨实例搬运）。
> **物理落盘**（RDB 文件、MP-AOF 的 manifest、重写与 fsync）见 [persist.md](/docs/CS/DB/Redis/persist.md)；副本全量与增量同步见 [Replication](/docs/CS/DB/Redis/Replication.md)。

备份要先分清两件事：**谁负责一致性**、**恢复时靠什么**。

| 方式 | 产物 | 一致性来自 | 恢复粒度 | 典型用途 |
| :-- | :-- | :-- | :-- | :-- |
| RDB 文件 | 单个 `.rdb` | fork 那一刻的快照 | 整库 | 冷备、迁移到新机 |
| AOF（MP-AOF） | `.base` + `.incr` + `.manifest` | 快照 + 追加日志 | 整库 | 宕机续跑、少丢数据 |
| `BACKUP` | BASE + INCR + manifest 的**硬链接目录** | 复用 MP-AOF 机制 | 整库，可留在原地等外部工具搬走 | 在线备份窗口、给备份系统"抓取"的时间 |
| `DUMP`/`RESTORE`/`MIGRATE` | 单键 payload | 无（单键原子） | 单键 | 定点搬 key、跨版本迁移 |

关键区分：**RDB / AOF 是"服务器自己在写"，BACKUP 是"服务器把已写好的文件钉住"**。后者不复制数据，只做硬链接。

## BACKUP

`BACKUP` 是容器命令，六个子命令全部 `since 8.10.0`，`ADMIN` 权限：

| 子命令 | 作用 | flags |
| :-- | :-- | :-- |
| `BACKUP START` | 开始一次备份，写入 `backupdirname` | `ADMIN NOSCRIPT` |
| `BACKUP STATUS` | 报当前状态 | `ADMIN STALE` |
| `BACKUP LIST` | 列出已钉住的文件路径 | `ADMIN STALE` |
| `BACKUP SEAL` | 冻结：BASE + INCR + manifest | `ADMIN NOSCRIPT` |
| `BACKUP ABORT` | 取消未冻结的备份 | `ADMIN NOSCRIPT` |
| `BACKUP CLEANUP` | 删掉已冻结的备份文件，回到 idle | `ADMIN NOSCRIPT` |

状态机在 `server.h` 里，注释写得很直白：

```c
#define BACKUP_STATE_IDLE         0 /* No backup in progress */
#define BACKUP_STATE_PENDING      1 /* Waiting until an AOFRW can start */
#define BACKUP_STATE_SNAPSHOTTING 2 /* Waiting for the snapshot (BASE) rewrite */
#define BACKUP_STATE_INCREMENTING 3 /* BASE pinned, accumulating into the live INCR */
#define BACKUP_STATE_SEALED       4 /* BASE + INCR + manifest frozen in the backup dir */
#define BACKUP_STATE_FAILED       5 /* The last backup failed or was aborted */
```

实现在 `aof.c`（没有独立的 `backup.c`），头部注释说明了它的本质：

```c
 * BACKUP produces a consistent, self-contained copy of the dataset by reusing
 * the Multi-Part AOF machinery. A backup is made of one BASE file (a fresh
 * snapshot), one INCR file (the writes accumulated while the backup is open)
 * and a generated manifest in the directory named by the 'backupdirname' config.
 * BASE and INCR are hard-linked to pin the underlying inodes so the files
 * survive AOF rewrites and history GC even after they leave the live
 * appendonlydir.
 *
 * Lifecycle:
 * IDLE -> PENDING -> SNAPSHOTTING -> INCREMENTING -> SEALED.
 * Failures and ABORT move to FAILED; CLEANUP accepts SEALED/FAILED/IDLE.
```

**为什么要硬链接**：AOF 重写会把旧的 BASE/INCR 降级成 HISTORY 并被 GC 删掉。硬链接让文件多一个目录项，inode 引用计数不为零，于是"活目录里被删、备份目录里还在"。所以备份目录里看到的是**同一份 inode**，不占额外空间——真正的开销是那些文件不能被回收。

### Preconditions

```c
    if (backupIsInProgress()) {
        addReplyError(c, "A backup is already in progress, ABORT it first");
        return;
    }
    if (server.backup_state == BACKUP_STATE_SEALED) {
        addReplyError(c, "A sealed backup exists, CLEANUP it first");
        return;
    }
    serverAssert(server.backup_dirname);
    if (dirCreateIfMissing(server.backup_dirname) == -1) {
```

再加上一条：备份目录**必须为空**（`Backup directory %s is not empty, CLEANUP it first`）。也就是说 `backupdirname` 是 Redis 独占的一个扁平目录，不是"往里面丢文件"的地方——里面出现任何遗留文件都会让下一次 START 失败。

### Pending to Snapshotting

`START` 只是把状态推到 `PENDING`，真正的 fork 由 cron 在合适的时机触发。这里有个容易忽略的点——**即使 `appendonly no`，BACKUP 也会临时开启 AOF**：

```c
    if (server.aof_state == AOF_OFF) {
        /* BACKUP owns the temporary AOF stream it is about to start, but it may
         * remove appendonlydir only when no preexisting/scheduled AOF files
         * need to be preserved. */
        server.backup_can_remove_aof_dir = dirIsEmpty(server.aof_dirname) &&
                                           !server.aof_rewrite_scheduled;
        if (startAppendOnly() != C_OK) {
            backupSetFailed("failed to temporarily enable AOF for backup");
            return C_ERR;
        }
    } else {
        if (rewriteAppendOnlyFileBackground() != C_OK) {
```

所以判断"BACKUP 会不会影响我"不能只看 `appendonly`：备份窗口内一定会有一个 AOFRW 子进程、一段临时 AOF 目录，以及随之而来的 fork 与写放大。

另外两个时序细节：

- `START` 在 `EXEC` 内部不会立刻 fork（`if (!server.in_exec && ...)`），注释理由是 fork 会让 BASE 快照抓到事务中间态。
- `PENDING` 期间如果有别的子进程在跑（`hasActiveChildProcess()`），cron 会等到它退出再 fork——这解释了为什么 `BACKUP STATUS` 有时会在 `pending` 停留很久。

### SEAL

```c
    if (server.backup_state != BACKUP_STATE_INCREMENTING) {
        addReplyError(c, "No backup ready to seal (must be in the incrementing state)");
        return;
    }

    /* Sanity check that the successful AOFRW left the live manifest with the
     * expected BASE entry before pinning it for the backup. */
    serverAssert(server.backup_base_filename);
    serverAssert(!sdscmp(server.aof_manifest->base_aof_info->file_name,
                         server.backup_base_filename));

    /* Flush and fsync the current INCR before pinning it. In the appendonly-yes
     * path the later rotation is what stops this INCR from receiving writes. */
    flushAppendOnlyFile(1);
```

`SEAL` 之前备份是**不完整**的：INCR 里还在持续追加。`SEAL` 会先 `fsync` 当前 INCR，再写 manifest，然后把状态推到 `SEALED`——只有这时目录里的三件套才是可用的整体。

`backup-sealed-ttl`（默认 `0`，即禁用）可以让 `SEALED` 的文件在 N 秒后被 cron 自动清掉：

```c
    if (server.backup_state == BACKUP_STATE_SEALED &&
        server.backup_sealed_ttl &&
        server.backup_end_time &&
        now >= server.backup_end_time &&
        now - server.backup_end_time >= server.backup_sealed_ttl)
    {
        serverLog(LL_NOTICE, "BACKUP: auto cleaning sealed backup after %lld seconds",
```

| 配置 | 默认 | 说明 |
| :-- | :-- | :-- |
| `backupdirname` | `backupdir` | **IMMUTABLE**；只能是目录名，不能带路径（`backupdirname can't be a path, just a dirname`） |
| `backup-sealed-ttl` | `0` | MODIFIABLE；`0` 表示不自动清理 |

## Directory Layout

BACKUP 复用了 MP-AOF 的三类文件，命名规则是常量：

```c
/* Naming rules. */
#define BASE_FILE_SUFFIX           ".base"
#define INCR_FILE_SUFFIX           ".incr"
#define RDB_FORMAT_SUFFIX          ".rdb"
#define AOF_FORMAT_SUFFIX          ".aof"
#define MANIFEST_NAME_SUFFIX       ".manifest"
#define TEMP_FILE_NAME_PREFIX      "temp-"
```

manifest 的语义（`aof.c` 头注释）：

```c
 * BASE: Represents a Redis snapshot from the time of last AOF rewrite. The manifest
 * file contains at most a single BASE file, which will always be the first file in the
 * list.
 *
 * INCR: Represents all write commands executed by Redis following the last successful
 * AOF rewrite. In some cases it is possible to have several ordered INCR files. For
 * example:
 *   - During an on-going AOF rewrite
 *   - After an AOF rewrite was aborted/failed, and before the next one succeeded.
 *
 * HISTORY: After a successful rewrite, the previous BASE and INCR become HISTORY files.
 * They will be automatically removed unless garbage collection is disabled.
```

一份真实 manifest 长这样（`type b` = base、`type i` = incr、`type h` = history）：

```
file appendonly.aof.2.base.rdb seq 2 type b
file appendonly.aof.1.incr.aof seq 1 type h
file appendonly.aof.2.incr.aof seq 2 type h
file appendonly.aof.3.incr.aof seq 3 type h
file appendonly.aof.4.incr.aof seq 4 type i
file appendonly.aof.5.incr.aof seq 5 type i
```

备份目录里通常只有**一条 `type b`** 和**一条 `type i`**（SEAL 时点上的那一份），因为历史文件不会被 link 进去。

## DUMP and RESTORE

`DUMP key`（2.6 起）输出的是一个自描述 payload；`RESTORE key ttl serialized-value [REPLACE] [ABSTTL] [IDLETIME s] [FREQ f]`（2.6 起，`REPLACE` 3.0、`ABSTTL`/`IDLETIME`/`FREQ` 5.0）。

payload 的尾部结构决定了它的兼容性边界——最后 10 个字节是 `2 字节 RDB 版本 + 8 字节 CRC64`：

```c
    /* At least 2 bytes of RDB version and 8 of CRC64 should be present. */
    if (len < 10) return C_ERR;
    footer = p+(len-10);

    /* Set and verify RDB version. */
    rdbver = (footer[1] << 8) | footer[0];
    if (rdbver_ptr) {
        *rdbver_ptr = rdbver;
    }
    if (rdbver > RDB_VERSION) return C_ERR;

    if (server.skip_checksum_validation)
        return C_OK;

    uint64_t crc_payload;
    memcpy(&crc_payload, footer+2, 8);
    if (crc_payload == 0) /* No checksum. */
        return C_OK;
```

由此得到三条实用结论：

1. **只能"旧读新不行、新读旧可以"？** 不完全是——`rdbver > RDB_VERSION` 直接判失败，所以**新版本导出的 payload 老版本读不了**；老版本导出的 payload 新版本能读（因为 `rdbver` 更小）。8.12.2 的 `RDB_VERSION` 是 `17`，8.10.2 是 `15`，跨这两个版本从新往老搬会直接报 `DUMP payload version or checksum are wrong`。
2. **CRC 为 0 表示"没校验和"**，会被当作合法 payload 接受。手工造 payload 时这是唯一能通过的路径（也是安全审计要关注的点）。
3. `skip-checksum-validation yes` 会跳过 CRC 校验，只保留版本判断——只建议在导入已知可信数据时临时打开。

`ABSTTL` 的语义容易记反：**不加它是相对毫秒（从 RESTORE 执行时刻算），加了它 TTL 参数被当成绝对 Unix 毫秒时间戳**。所以"把 3 天后过期的 key 精确复制过去"要用 `ABSTTL` + `PEXPIRETIME` 的返回值，否则每次恢复都会把寿命重新拉长。

`RESTORE-ASKING`（3.0 起）参数与 `RESTORE` 完全一致，但它是**独立的命令条目**，不是 `RESTORE` 的一个开关：命令表里 summary 写着 `An internal command for migrating keys in a cluster.`，`doc_flags` 是 `SYSCMD`，`command_flags` 带 `ASKING`。集群的槽校验放行带 `ASKING` 的命令：

```c
        (c->flags & CLIENT_ASKING || cmd_flags & CMD_ASKING))
```

所以它绕过的是"这个槽不归我"的检查——只在**槽迁移**过程中、由迁移工具使用，普通客户端不该调它。

`RESTORE` 自身还有两处硬约束：目标 key 已存在且没给 `REPLACE` 时直接回 `BUSYKEY`（`shared.busykeyerr`）；`IDLETIME` 与 `FREQ` **互斥**——解析时用 `lfu_freq == -1` / `lru_idle == -1` 互相排斥，同时给会落到 `syntax error`。

## MIGRATE

`MIGRATE host port key|"" destination-db timeout [COPY] [REPLACE] [AUTH password | AUTH2 username password] [KEYS key ...]`（2.6 起；`COPY`/`REPLACE` 3.0；`KEYS` 3.0.6；`AUTH2` 6.0）。

它的语义就是命令描述里那句话：**源端 `DUMP` + `DEL`，目标端 `RESTORE`**。三个后果：

| 现象 | 原因 | 对策 |
| :-- | :-- | :-- |
| 迁移期间源端**整条连接被阻塞** | `MIGRATE` 是同步命令，等目标端回 `+OK` | 大 key 用 `KEYS` 分批，或改用副本/导入方式 |
| 目标端也可能被撑住 | 目标端 `RESTORE` 同样在主线程解 payload | 避开高峰；大 key 限速 |
| 部分成功 | `KEYS` 模式下可能前几个成功、后面失败 | 返回里带 `IOERR`/`NOKEY` 时按 key 逐个核对 |

`COPY` 保源端数据、`REPLACE` 允许覆盖目标端同名 key，两者独立：批量复制用 `COPY`，真正"搬走"才用默认（迁完删源）。

## Choosing a Method

| 需求 | 选什么 | 理由 |
| :-- | :-- | :-- |
| 定时冷备到对象存储 | RDB 文件（`BGSAVE` 后取文件） | 单文件、体积小、恢复快 |
| 允许丢秒级数据 | AOF + `everysec` | 见 [persist.md](/docs/CS/DB/Redis/persist.md) |
| 备份系统需要"稳定可见的文件" | `BACKUP START` → 等 → `SEAL` | 硬链接钉住 inode，重写不会把文件抽走 |
| 单键搬到另一实例 | `DUMP` + `RESTORE`，或 `MIGRATE` | 单键原子，不动整库 |
| 跨大版本升级 | 新版本读旧 RDB/AOF，**别用 DUMP 反向搬** | payload 版本单向兼容 |
| 集群槽迁移中的 key 搬移 | `MIGRATE` + `RESTORE-ASKING` | 见 [cluster.md](/docs/CS/DB/Redis/cluster.md) |

![备份的四条路径](img/backup-paths.svg)

图读法：上方是"服务器自己写"的两条（RDB 快照、MP-AOF），中间是 BACKUP 的三件套与硬链接关系（BASE / INCR / manifest 各自指向活目录里的 inode），下方是"单键搬运"（`DUMP` → `RESTORE`，或 `MIGRATE` 包一层）；右侧标注 payload 尾部的版本/CRC 与单向兼容方向。

## Links

- [Redis](/docs/CS/DB/Redis/Redis.md)
- [persist](/docs/CS/DB/Redis/persist.md)
- [Replication](/docs/CS/DB/Redis/Replication.md)
- [cluster](/docs/CS/DB/Redis/cluster.md)
- [monitoring](/docs/CS/DB/Redis/monitoring.md)

## References

1. [BACKUP command](https://redis.io/docs/latest/commands/backup/)
2. [DUMP command](https://redis.io/docs/latest/commands/dump/)
3. [MIGRATE command](https://redis.io/docs/latest/commands/migrate/)
4. [redis/src/aof.c](https://github.com/redis/redis/blob/8.12.2/src/aof.c)
