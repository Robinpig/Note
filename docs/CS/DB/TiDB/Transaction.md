> [!IMPORTANT]
> 本篇的锁、超时与提交判定取 **TiDB v26.9.0 + client-go v2.0.7** 源码，行为对照官方文档 **v8.5 LTS**。

## Introduction

TiDB 的分布式事务建立在 Google BigTable 的 **Percolator** 模型上：集中式授时（PD 的 TSO）+ 乐观并发控制 + 两阶段提交 + MVCC 版本校验。它要解决的问题只有一个——**一次写入可能横跨多个 Region、多个 TiKV 节点，怎么保证原子性与线性一致**。

代价同样只有一句话：**事务的正确性依赖 TSO 的单调性，吞吐与延迟依赖 2PC 的轮次**。前者决定了 PD 不能长时间失联，后者决定了单事务的网络往返下限。至于「2PC 一定慢」并不成立：单 Region 事务可以走 1PC 一阶段落地，多 Region 小事务可以走异步提交省掉第二次同步往返。

本页按提交链路的顺序展开：先看清 Percolator 的锁与版本结构（[MVCC_And_GC](/docs/CS/DB/TiDB/MVCC_And_GC.md) 讲版本落地），再逐步走完 prewrite/commit，然后讲清两个加速路径（1PC、异步提交）的真实条件，最后是悲观模式、隔离级别与硬上限。

## Percolator in One Picture

Percolator 用三类数据支撑一个事务：

| 结构 | 存什么 | 语义 |
| :--- | :--- | :--- |
| Lock | 主键信息、`start_ts`、锁类型、TTL | 「这个 key 正在被某个未提交事务改」，别人读到要等或清 |
| Write | `commit_ts` → 值指向（或值本身） | 「这个 key 在 commit_ts 时刻被写成了什么」 |
| Default | 真正的值 | 大 value 拆分存放，支持跨行原子更新 |

一次提交分两阶段：**prewrite** 把所有 key 写成 Lock（并在 TiKV 侧做写冲突检测），**commit** 把 Primary 的 Lock 换成 Write 记录。**Primary 的 Write 记录一旦落盘，事务就算提交成功**——这是整个模型唯一的「提交点」，其他 Secondary 的锁即使残留，也只是「待清理」而不会改变事实。

![图 1. Percolator 两阶段提交与锁的生命周期：读法——上方是 Primary 与两个 Secondary 的 prewrite（写 Lock），下方是 commit 阶段把 Primary 的 Lock 换成 Write 记录，右侧虚线箭头是异步清 Secondary 锁与「沿指针回溯判定提交」的路径](./img/tidb-2pc.svg)

## Prewrite and Commit, Step by Step

一次显式事务的完整时序（源码路径 `client-go/txnkv/transaction/2pc.go`）：

1. `BEGIN`（或第一条语句）向 PD 取 `start_ts`，作为本次读的 MVCC 快照版本；
2. 读写过程中，写集暂存在 TiDB 内存里（**这是事务内存压力的唯一来源**），读按 `start_ts` 过滤版本；
3. `COMMIT` 进入 2PC：按 key 排序后**按 Region 分组**，选第一组里的第一个 key 当 Primary；
4. 并发向各组发 **prewrite**：TiKV 检查「目标 key 上已有 `commit_ts > start_ts` 的版本」或「已有其他事务的锁」，冲突即失败；通过则写 Lock（Secondary 的 Lock 里带 Primary 的位置）；
5. 全部成功后取 `commit_ts`（必须 > `start_ts`，且要保证线性一致时还要大于已存在读的快照版本）；
6. 提交 Primary：写 Write 记录、删 Lock，**此刻事务语义上已提交**；
7. 异步清理 Secondary 的锁；清理失败也不影响正确性，后续读遇到残留锁会沿指针找到 Primary 判定。

失败路径同样重要：任一 prewrite 失败就 **cleanup**（把已写的 Lock 回滚掉），并按 `isOnePC` / `isAsyncCommit` / 普通 2PC 分流记录不同 metric——三种提交模式在监控上是分开的，别只看总数。

## Lock TTL: Why 3 s and 20 s

锁必须带 TTL，否则一个崩溃的客户端会永久锁住一行。但 TTL 又不能太短，否则「事务还活着、锁已经过期」会导致别人把它的写清掉——这是正确性事故，不只是性能问题。源码里的答案是一条分段函数（`txnkv/transaction/2pc.go`）：

| 常量 | 取值 | 含义 |
| :--- | :--- | :--- |
| `defaultLockTTL` | **3000** ms | 写集小于 `TxnCommitBatchSize` 时的固定 TTL |
| `ttlFactor` | **6000** | 大事务的系数：`ttl = 6000 × sqrt(sizeMiB)` |
| `ManagedLockTTL` | **20000** ms | 上限，任何情况下锁不会活过 20 s |
| 额外补偿 | `+ elapsed` | 加上从 `start_ts` 到 prewrite 的毫秒数 |

那笔 `+ elapsed` 是这段代码里最值得琢磨的一行：**TTL 是从「prewrite 发生的时刻」往后算的，而不是从事务开始算的**。长事务在 prewrite 之前可能已经跑了几十秒，如果 TTL 不带这段已消耗的时间，一个刚写完锁的长事务会在几秒后被别人判成死锁清掉。补偿让「锁的有效期」覆盖「事务已存在的时间 + 3~20 秒」，语义上更接近「事务超时后才允许被清」。

大事务用 `sqrt` 而不是线性：写集翻 100 倍（1 MiB → 100 MiB），TTL 只从 6 s 涨到 20 s 附近就撞上限了，因为超过这个量级的事务本来就该被 GC 与超时机制管住，而不是靠更长的锁活着。落到运维上：**看到大量 lock 存活接近 20 s、或 `lock` CF 体积持续增长，第一反应应该是查长事务与悬挂事务**，而不是调 TTL。

## 1PC and Async Commit

两条加速路径都把「两次同步往返」砍成一次，但适用条件完全不同。

**1PC（一阶段提交）**：写集只落在一个 Region（一次 prewrite 批量就能发完）时，跳过「写 Lock 再换 Write」的两步，直接把数据与 Write 记录一并落盘。源码里的判定与回退：

- `checkOnePC()` 条件：全局事务（非 local scope）、没有 `commitTSUpperBoundCheck`（缓存表场景）、未开 binlog、`enable1PC`；
- 但真正的收敛在 `checkOnePCFallBack()`：prewrite 分成**多于一批**时把它降回 2PC。也就是说「单 Region」不是配置出来的，是分组结果说了算；
- 变量层面 `tidb_enable_1pc` 在 v26.9.0 的 `vardef` 里默认 **false**，是否开启以集群初始化模板与 `SHOW VARIABLES` 实际值为准，不能按版本号推断。

**异步提交（Async Commit）**：prewrite 完成后**不等 commit_ts 落盘**就向客户端返回成功，commit_ts 由 prewrite 阶段协商出来的 `min_commit_ts` 推导。前提是「所有 key 的锁都在，且能从锁推导出唯一 commit_ts」，因此它对事务规模有限制：

- `checkAsyncCommit()` 条件：全局事务、非缓存表、未开 binlog、`enableAsyncCommit`、key 数 ≤ `TiKVClient.AsyncCommit.KeysLimit`、key 总长 ≤ `TotalKeySizeLimit`；
- 风险点是**提交时间戳的可见性窗口**：读请求必须先确认「该事务的 commit_ts 已确定」才能看到它的写，这个确认依赖 TiKV 的 `min_commit_ts` 与 resolved-ts 推进（见 [TiKV](/docs/CS/DB/TiDB/TiKV.md)）；
- 与 binlog 不兼容的原因写在注释里：commit_ts 可能不唯一，binlog 需要严格单调的提交序。

一句话取舍：**1PC 省的是单 Region 事务的第二次往返，异步提交省的是小事务的第二次往返**；两者都默认不保证开启，遇到「事务提交慢」先分清是哪一类事务，再决定要不要开。

## Pessimistic Mode

v26.9.0 的默认事务模式是**悲观**（`DefTiDBTxnMode = PessimisticTxnMode`），这与 v3.0.8 之后新集群的默认一致。悲观模式与乐观模式的差别不在 2PC 本身，而在**什么时候拿锁**：

| 维度 | 乐观事务 | 悲观事务 |
| :--- | :--- | :--- |
| 加锁时机 | 提交时（prewrite） | 执行 DML 时（`SELECT ... FOR UPDATE` 亦然） |
| 冲突暴露 | 提交时才失败，前面白干 | 语句执行时就等锁或失败 |
| 冲突重试 | 依赖应用重试 | 内部等锁 + 语句级重试 |
| 隔离级别 | 仅 SI（对外称 RR） | SI 或 RC |

悲观模式的关键机制：

- **`for_update_ts`**：加锁时取的时间戳，之后的读要用它做可见性判断；`pessimistic` 且 `for_update_ts = 0` 时，如果存在需要在 prewrite 做约束检查的 key，源码会把 `forUpdateTS` 置成 `startTS` 以强制走 `PrewritePessimistic` 路径——这条分支存在的理由就是「懒唯一性校验」（`constraint_check_in_place_pessimistic = 0`）下不能丢约束检查；
- **pipelined 加锁**：满足条件的加锁请求发出后不必等 TiKV 回包就继续，等锁的延迟被摊到后续语句里；
- **等锁上限** `innodb_lock_wait_timeout` 默认 **50 s**，超时报 1205；
- **死锁检测**在 TiKV 侧做（等待图），命中后随机终止一个事务，返回 MySQL 兼容的 1213，事件写进 `INFORMATION_SCHEMA.DEADLOCKS`。

与 InnoDB 的三处硬差异需要记住：**没有 gap lock**（所以范围锁不完整，幻读靠 SI 语义而非锁解决）、**不支持 `LOCK IN SHARE MODE` 的共享锁语义**（v8.3.0 起可用变量让它加排他锁）、**DDL 不阻塞事务但会让悲观事务提交报 `Information schema is changed`**。

## Isolation Levels

TiDB 内置的默认级别是 **Snapshot Isolation**，官方为兼容 MySQL 报成 `REPEATABLE READ`，但它与 ANSI RR、MySQL RR 都不是同一个东西：

- **不出现狭义幻读（A3）**：同一事务内同一范围两次读结果一致；
- **不阻止广义幻读（P3）**：事务 T1 读到满足条件的行集合后，T2 插入新的满足条件的行并提交，T1 再写「满足条件的全部行」时不会覆盖新行；
- **存在写偏斜（write skew）**：两个事务各读一部分再各写一部分，SI 不检测这类交叉冲突，需要 `SELECT ... FOR UPDATE` 或串行化语义自行兜底。

`READ COMMITTED` **只在悲观模式下生效**；乐观模式设 RC 无效，仍是 SI。跨节点事务的先后顺序由 TSO 决定，而不是由客户端提交顺序决定——这是「两个事务谁先提交」这个问题在 TiDB 里唯一的正确答案。

## Limits Worth Knowing

| 限制 | 默认值 | 变量/配置 | 说明 |
| :--- | :--- | :--- | :--- |
| 单行大小 | 6 MiB | `txn-entry-size-limit` | 最大可调到 120 MiB |
| 单事务总大小 | 100 MiB | `txn-total-size-limit` | 最大 1 TB，实际受内存约束 |
| 单事务语句数 | 5000 | `stmt-count-limit` | 仅对可重试的乐观事务生效 |
| 事务最长存活 | **24 h** | `MaxTxnTimeUse`（源码常量） | 超时后事务被强制失败 |
| 大事务预分裂 | 10 万 key 或 32 MiB | `preSplitDetectThreshold` / `preSplitSizeThreshold` | 提交前先切 Region，避免 prewrite 成为单点 |
| 单条 Raft 日志 | 8 MiB | `raft-entry-max-size` | TiKV 侧硬限制，超了直接拒 |
| 写队列积压 | 100 MiB | `scheduler-pending-write-threshold` | 超限返回 `Server Is Busy` |

两条流传很广的错误说法在这里纠正一次：

- 「单事务最多 30 万 key」是 **v4.0 之前**的旧限制，现已取消；
- 「prewrite 有单 Region 大小上限配置项」**不存在**，二手文章常把 `txn-total-size-limit` 误传成它。

**大事务预分裂**值得单独说一句：写集超过 10 万 key 或 32 MiB 时，TiDB 会在提交前先按目标 key 把 Region 切开，让 prewrite 能并行落到多个 Region 上。这是「大事务不是不能做，而是要先付切分开销」的工程化表达——它也是批量导入、`DELETE` 大范围数据时延迟尖刺的常见来源。

## Failure and Recovery

| 现象 | 含义 | 处理方向 |
| :--- | :--- | :--- |
| 提交报 `Region is unavailable` | 目标 Region 无 leader（TiKV 重启、网络分区） | 等 PD 选主，退避重试；持续则查 TiKV 存活 |
| 提交报 `TxnLockNotFound` / `LockNotExist` | 锁已被清理（超 TTL 或 GC） | 事务需重试，检查是否有超长事务 |
| `Tso request failed` | PD leader 切换或不可用 | PD 3 节点、检查 etcd 健康 |
| `Write conflict` 高频 | 热点行并发写 | 改悲观模式分散写热点，或改业务模型 |
| 提交长时间不返回 | 大事务 prewrite 分组过多、或 Region 在迁移 | 看 `prewrite`/`commit` 阶段 metric 与 `CopNextMaxBackoff` 退避 |

一个常被忽略的正确性点：**残留锁不是数据不一致**。任何读到锁的事务都会先做「resolve lock」——沿 Secondary 的指针找 Primary，Primary 有 Write 记录则该事务已提交、清锁继续；没有则视为回滚、清锁继续。这套回溯是 Percolator 在没有中心协调者的情况下仍能保证原子性的关键，也是它把「锁」当作「提交意图的记录」而不是「互斥量」的原因。

## Links

- [TiDB](/docs/CS/DB/TiDB/TiDB.md)
- [MVCC_And_GC](/docs/CS/DB/TiDB/MVCC_And_GC.md)
- [TiKV](/docs/CS/DB/TiDB/TiKV.md)
- [PD](/docs/CS/DB/TiDB/PD.md)
- [Memory_And_Resource_Control](/docs/CS/DB/TiDB/Memory_And_Resource_Control.md)
- [MySQL Transaction](/docs/CS/DB/MySQL/Transaction.md)

## References

- [Percolator: Large-scale Incremental Processing Using Distributed Transactions (OSDI 2010)](https://www.usenix.org/legacy/event/osdi10/tech/full_papers/Peng.pdf)
- [乐观事务模型](https://docs.pingcap.com/zh/tidb/v8.5/optimistic-transaction/)
- [悲观事务模式](https://docs.pingcap.com/zh/tidb/v8.5/pessimistic-transaction/)
- [事务隔离级别](https://docs.pingcap.com/zh/tidb/v8.5/transaction-isolation-levels/)
- [事务概览与限制](https://docs.pingcap.com/zh/tidb/v8.5/transaction-overview/)
- https://github.com/tikv/client-go/blob/v2.0.7/txnkv/transaction/2pc.go
