# Replication

> [!IMPORTANT]
> 本文以 SSDB **1.9.9** 为基线。

## One Stream, Two Phases

SSDB 的复制只有一条通道，但从库在生命周期里必须经历两个阶段，缺一不可：

1. **copy 段**——从库还没有历史数据，主库按 key 顺序把存量全发一遍；
2. **sync 段**——存量追平后，按 binlog 序号一条条追增量。

两段的交界是 `copy_end`。理解了这一段边界在哪儿，就理解了全部复制行为：为什么断流后常常只能重建、为什么复制期间的新写入不会重复、为什么"主库删了日志"比"主库挂了"更麻烦。

## Binlog Record

每条 binlog 是一条 key-value，key 是序号，value 是记录本体：

```text
value = seq(8B) | type(1B) | cmd(1B) | 业务key
```

- `seq`：全局自增，主库上唯一；
- `type`：`SYNC`（普通复制）、`MIRROR`（双主镜像）、`COPY`（全量阶段）、`NOOP`（心跳）、`CTRL`（控制，携带 `OUT_OF_SYNC` 之类指令）；
- `cmd`：`KSET` / `KDEL` / `HSET` / `HDEL` / `ZSET` / `ZDEL` / `QPUSH_BACK` / `QPUSH_FRONT` / `QPOP_BACK` / `QPOP_FRONT` / `QSET`，外加 `BEGIN` / `END` 两个边界标记。

写路径上，业务变更与这条记录在同一个 `WriteBatch` 里提交（`BinlogQueue::Put` / `Delete` 与 `add_log` 一起进 batch），所以序号与数据永远同代。序号空间由 `Transaction` 统一分配：进入事务时取当前 `last_seq` 作为 `tran_seq`，提交时推进。

## Copy Phase

从库连上来第一句是 `sync140 <last_seq> <last_key> <type>`。三个参数决定走哪条路：

| 从库状态 | 主库动作 |
| :-- | :-- |
| `last_seq = 0` 且 `last_key` 为空 | 全新从库，从头开始 copy：回 `copy_begin` |
| `last_seq` 非 0 但 `last_key` 为空 | 上次已追平，直接回 `copy_end` 进入 sync |
| 两者都非空 | 断点续拷：从 `last_key` 之后继续 |

copy 段的实现很直接：开一个迭代器从 `h` 前缀（`MIN_PREFIX`）起步，扫到 `s` 前缀（`MAX_PREFIX`）为止。每扫到一行原始键值，就按首字节映射成一条逻辑命令发出去：

| 原始键首字节 | 发出的命令 | 说明 |
| :-- | :-- | :-- |
| `k` | `KSET` | 原样搬运 |
| `h` | `HSET` | 原样搬运 |
| `s` | `ZSET` | 发的是成员索引行，分数在值里 |
| `q` | `QPUSH_BACK` | 按序号顺序追加 |

长度计数（`H` / `Q` / `Z`）和分数索引（`z`）**都不发**。这是全量复制最关键的一处设计：从库收到的是逻辑命令，走的是正常写路径，于是索引与计数会在从库上重新算出来。如果直接搬原始键值，从库拿到的会是一堆"有成员没索引"的残骸。

copy 段一次最多发 1000 条、或输出缓冲超过 2 MB、或持续超过 3 秒就中断一轮，让出线程——`copy` 期间主库仍要服务前台流量。

## Ordering Rule During Copy

copy 段与并发写的关系，靠一条"丢弃规则"解决：

```text
sync 段读到一条 binlog：
  若 log.key > 当前 copy 游标 last_key  → 丢弃这条，只推进 last_seq
  否则                                  → 正常发
```

道理是：key 大于游标的记录，迭代器还没扫到它对应的数据，等扫到时自然带上，现在发就会和将来的 copy 重复。丢掉不吃亏，重复才吃亏。

源码在这条规则旁边留了一句提醒，值得原样记住：**迭代器只能看到创建之前的写入**。LevelDB 迭代器持有的是一份隐式快照，新建的 key 不会出现在已有迭代器里。所以一旦因为丢弃规则推进过日志，必须把迭代器销毁重建，否则游标之后的新数据永远扫不到。

## Sync Phase

sync 段的循环非常短：

1. `expect_seq = last_seq + 1`，`find_next(expect_seq)`；
2. 找不到就返回，等下一轮；找到但序号不等于期望值 → 报 `OUT_OF_SYNC`；
3. 按命令类型决定发什么：
   - `KSET` / `HSET` / `ZSET`：先 `raw_get` 取出当前值再发，取不到就跳过（说明已被后续写入覆盖）；
   - `QPUSH_*` / `QSET`：即使 `raw_get` 返回 0 也要发一个空值——元素可能已经被弹出，从库要按"先 push 后 pop"的顺序重放才能对齐；
   - `KDEL` / `HDEL` / `ZDEL` / `QPOP_*`：只发记录，不带值。

"取当前值再发"是这套复制的核心近似：**复制的是最终状态，不是历史操作**。好处是同一 key 被连改多次时，从库不必逐版本重放；代价是复制流不保证能还原中间态——所以它不能当变更日志（CDC）用。

![图 5. 复制的一条流两个阶段：读法——左侧是主库的日志带，右侧是从库的状态机，中间两条箭头分别是全量与增量](./img/ssdb-replication.svg)

## Mirror Mode

`type: mirror` 时，从库把收到的变更以 `MIRROR` 类型写进自己的 binlog，而不是 `SYNC`。主库侧再看到 `MIRROR` 类型的记录时，会跳过并周期插一个 `NOOP`：

```text
if 记录类型 == MIRROR:
  每 1000 条插一个 noop（把 last_seq 推进给对面，避免对方误判落后）
  其余情况直接跳过
```

这套机制支撑**双主**：A、B 互相当对方的从库，各自接收对方的变更，自己的写入不会被对方再回灌。代价是冲突无人裁决——两边同时改同一个 key，最终值取决于到达顺序，没有版本向量、没有 last-write-wins 时间戳。

单主场景请老老实实用 `sync`。双主只在"两地都要写、能容忍偶发覆盖"时成立。

## Slave Side

从库是一个独立线程（`Slave`），状态机只有五态：

```text
DISCONNECTED → INIT → COPY → SYNC
                    ↘ OUT_OF_SYNC（需要人工重置）
```

它做的事：连主库（失败按 `connect_retry` 退避）→ 发 `sync140` → 按收到的流分派 `proc_copy` / `proc_sync` / `proc_noop` → 用 `log_type = SYNC 或 MIRROR` 落到自己的库。

两个运维要点：

- **`OUT_OF_SYNC` 不会自愈**。源码里的日志写得很直白："你必须手工重置这个节点"。重置意味着清空数据重做全量。
- **`replication.sync_speed`** 限制复制带宽（MB/s，`-1` 不限）。它保护的是主库磁盘与网络，不是从库——主库被复制流打满时，前台写会一起变慢。

## Runtime Control

1.9.7 起 `slaveof` 是运行期命令，1.9.8 又补了 `add_slave` / `del_slave`，所以改复制拓扑不必重启：

```text
slaveof <id> <host> <port> [auth] [last_seq] [last_key]
add_slave <id> <host> <port> [auth]
del_slave <id>
```

`id` 的设计意图是"主库搬家时从库不用改配置"——从库认 id 不认 ip:port。`last_seq` / `last_key` 可以手工指定起点，用于把某个已有实例"接"进复制链路。

## Failure Playbook

| 现象 | 原因 | 处置 |
| :-- | :-- | :-- |
| `OUT_OF_SYNC` | 落后超过 binlog 容量，或日志中间有缺口 | 清数据重做全量，之后加大 `binlog.capacity` |
| 复制一直 COPY 不前进 | 主库写入速度 > `sync_speed`，或 key 分布让迭代器频繁重建 | 放开限速；检查是否有大量"游标之后"的写入 |
| 从库 `dbsize` 比主库小 | copy 段中途断过，且续拷起点错位 | 用 `last_key` 续拷，或直接重做 |
| 从库计数不准 | 历史版本复制 bug（1.9.7 修过队列丢数据） | 升级后跑 `hfix` / `zfix` / `qfix` |
| 双主反复覆盖 | 两边同时写同一 key | 改回单主，或业务侧保证 key 不重叠 |

## Summary

- 一条流两段：copy 按 key 扫存量并翻译成逻辑命令，sync 按序号追增量。
- 存量不搬索引与计数，靠从库重放命令重建——这是全量复制最关键的取舍。
- copy 期间"游标之后的日志丢弃"，且丢弃后必须重建迭代器（LevelDB 迭代器看不到新写入）。
- sync 发的是"当前值"而非历史操作，所以它是复制通道，不是 CDC。
- mirror 支撑双主但无冲突裁决；`OUT_OF_SYNC` 只能人工重置。
