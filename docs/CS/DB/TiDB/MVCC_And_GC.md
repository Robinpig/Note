> [!IMPORTANT]
> 本篇的列族结构、GC 参数与清理顺序取 **TiDB v26.9.0 / TiKV v8.5.8** 源码，行为对照官方文档 **v8.5 LTS**。

## Introduction

上一篇讲的是「事务怎么提交」，这一篇讲的是「提交完的版本怎么摆、旧版本怎么清」。两件事必须分开看：**MVCC 决定读能不能看到正确的快照，GC 决定这套多版本机制会不会把磁盘吃干**。前者是正确性问题，后者是可用性问题，运维事故大多出在后者。

一句话概括 TiDB 的 MVCC：**同一行没有原地更新这回事**。每次修改都写一个新的 key（`key + 时间戳`），旧版本留着不动，读的时候按 `start_ts` 找到「不大于它的最新版本」。于是「更新一万次」在磁盘上就是一万个版本，只有 GC 推进到某个水位之后它们才会被物理删掉。

## Three Column Families

TiKV 的 `kvdb` 实例里与 MVCC 直接相关的是三个列族，它们的职责完全不同：

| 列族 | Key 结构 | Value | 生命周期 |
| :--- | :--- | :--- | :--- |
| `lock` | `userkey`（**不带时间戳**） | 锁类型、`start_ts`、Primary 位置、TTL、`min_commit_ts` | prewrite 写入，commit 或 cleanup 删除 |
| `write` | `userkey + commit_ts` | `start_ts` + 写类型（Put / Delete / Lock / Rollback） | 提交后长期保留，GC 清理 |
| `default` | `userkey + start_ts` | 真正的行值（可拆分多段） | 与 write 记录同寿，GC 一起清 |

三个细节决定了整套机制的形状：

- **`lock` 的 key 不带时间戳**：一个 key 同时只能有一把锁，这是「写冲突检测」能用一个列族的点查完成的原因；
- **`write` 的 key 带 `commit_ts`，且按时间戳**降序**排列**：时间戳编码时按位取反（`!ts`）后大端写入，于是「最新版本」永远在一个 key 前缀的最前面，`Seek(key)` 一次就命中最新版本；
- **`default` 的 key 带 `start_ts`**：写类型为 `Put` 时，`write` 记录的 value 直接指向 `default` 里 `userkey + start_ts` 的那份数据；写类型为 `Delete` 时干脆没有数据，value 只说明「这行被删了」。

![图 1. 三个列族与 GC 水位的关系：读法——中间是被版本化的 key 空间（同一 userkey 的多个 commit_ts 版本按降序排列），左侧 lock 列族只有当前未提交的锁，右侧是 safepoint 把时间轴切成「保留区」与「可回收区」](./img/tidb-mvcc-gc.svg)

## Read Path

一次点查的版本判定，按顺序只有三步：

1. 用 `userkey` 在 `lock` 列族查锁：若存在锁且 `start_ts <= 读的 start_ts`，说明有未提交事务改了这行 → 触发 resolve lock（或等锁）；
2. 在 `write` 列族 `Seek(userkey + !read_ts)` 找到第一个 `commit_ts <= start_ts` 的版本；
3. 若该版本是 `Put`，再去 `default` 读 `userkey + 记录里的 start_ts`；若是 `Delete`，返回「不存在」；若是 `Lock` / `Rollback`，继续往前找下一个版本。

范围扫描则是在 `write` 列族上做迭代，对每个 `userkey` 只取第一个满足可见性的版本——这就是为什么「扫 1000 行」在 write 列族上可能实际读了上万条记录，也是 `mvcc.iterator` 相关指标存在的理由。

`Rollback` 记录的存在容易被忽略：它不存数据，只声明「这个事务在这个 key 上回滚了」，作用是**防止后来者把同一个 key 的同一个 `start_ts` 再次写成功**（相当于给冲突检测留一条墓碑）。GC 会清理过期的 `Rollback`，但只在 safepoint 之后。

## Resolve Lock: The Read-Side Repair

读路径遇到锁时并不能简单等待——锁可能属于一个已经死掉的事务。TiKV 的做法是**就地修复**：

1. 从锁里读出 Primary 的位置；
2. 去 Primary 的 `write` 列族查有没有 `start_ts = 锁里的 start_ts` 的提交记录；
3. 有 → 该事务已提交，按记录里的 `commit_ts` 补写 `write` 记录、删锁，然后继续读；
4. 没有 → 该事务未提交（或已回滚），删锁并把 `Rollback` 记录补上，然后继续读。

这条逻辑与 [Transaction](/docs/CS/DB/TiDB/Transaction.md) 里讲的「Primary 的 Write 记录是唯一提交事实」严格对应：**Secondary 的锁不承载任何提交状态，只是指向 Primary 的指针**。所以锁的清理可以异步、可以延迟、可以由任意一个读者代劳，而不会影响正确性。

代价在延迟上：一次读碰到锁，最多要多走「一次 Primary 查询 + 一次回写」。批量场景下 TiKV 会把同一批里所有锁的 Primary 查询合并去重（源码里对 Primary 的位置做了分批聚合），这也是 `resolve-lock` 有独立并发度的原因。

## Safepoint: Where the Cut Happens

GC 的基本单位不是「时间」而是**一个时间戳水位 safepoint**：`safepoint 之前的所有版本可以清，之后的必须留`。safepoint 的计算有三条约束：

- **时间下界**：`当前时间 − tikv_gc_life_time`（默认 **10 分钟**）。这是给「还没开始但即将开始的长事务」留的窗口；
- **活跃事务上界**：不能超过任何正在执行事务的 `start_ts`，否则会把活事务要读的版本清掉。这正是「长事务会拖住 GC」的机制性原因；
- **强制推进**：`tidb_gc_max_wait_time` 默认 24 小时后强制推进，避免一个卡住的事务把整个集群的旧版本永久留住。

源码里 safepoint 还承担第二个角色：**它是「resolved-ts 的兜底」**。TiKV 的 resolved-ts（见 [TiKV](/docs/CS/DB/TiDB/TiKV.md)）会推进「这个 Region 上所有小于该 ts 的事务都已定论」，而 GC safepoint 是它的下界——两者共同决定「读请求最早能看到哪里」。

## The Three Phases of a GC Round

一个 TiDB 节点被选为 **GC leader**（通过 `mysql.tikv_gc_leader_lease` 一类键做租约），按固定节奏推进。v26.9.0 的节奏常量（`pkg/store/gcworker/gc_worker.go`）：

| 常量 | 取值 | 含义 |
| :--- | :--- | :--- |
| `gcWorkerTickInterval` | **1 min** | 检查是否需要开新一轮的节拍 |
| `gcWorkerLease` | **2 min** | leader 租约，超时后别的节点可接管 |
| `gcDefaultRunInterval`（`tikv_gc_run_interval`） | **10 min** | 两轮 GC 的间隔 |
| `gcDefaultLifeTime`（`tikv_gc_life_time`） | **10 min** | 版本保留窗口 |
| `gcWaitTime` | **1 min** | 每轮开始前的等待，给 safepoint 计算留缓冲 |
| `gcRedoDeleteRangeDelay` | **24 h** | Delete Range 的重试延迟 |
| `unsafeDestroyRangeTimeout` / `gcTimeout` | **5 min** | 单次操作超时 |

每轮固定三步，顺序不能换：

1. **Resolve Locks**：把 safepoint 之前的所有锁清掉。这一步必须先做——否则后面的 Do GC 会删掉「某个未定论事务还需要回溯的版本」。源码里 `KVStore.GC(ctx, safepoint)` 的实现就是 `resolveLocks(ctx, safepoint, 8)`（并发 8）之后再 `UpdateGCSafePoint`；
2. **Delete Ranges**：处理 `mysql.gc_delete_range` 表里登记的区间删除请求（`DROP TABLE` / `DROP INDEX` / `TRUNCATE` 产生的整段数据）。它走的是 TiKV 的 `UnsafeDestroyRange`，**物理删文件级数据**，比逐 key 删快几个数量级；
3. **Do GC**：对 safepoint 之前的每个 key 保留「最后一条 mutation」，其余全删。方向是**自底向上**：先删 `default` 里的值，再删 `write` 里的版本记录，最后清 `lock`。

一个必须纠正的旧口径：**`tikv_gc_mode` 里的 `central` 已废弃**。v26.9.0 的源码把该变量的说明直接标成「Obsolete and no longer effective, the actual GC procedure is always distributed」，所以「CENTRAL 模式自 v5.0 废弃」这句话现在应该升级为「这个开关本身已无意义」。

## GC in Compaction Filter

除了上面这条「独立 GC 轮次」，TiKV 还有一条把 GC 挂在 RocksDB compaction 上的路径：`gc.enable-compaction-filter`（默认**关闭**）。开启后，compaction 在合并 SST 时顺便丢弃 safepoint 之前的版本，好处是省掉一轮额外的全量扫描 I/O，坏处是**GC 进度取决于 compaction 什么时候跑到那些文件**——冷数据可能长期不被压实，旧版本因此长期滞留。

两条路径的取舍很清晰：

| 路径 | 触发 | 优点 | 风险 |
| :--- | :--- | :--- | :--- |
| 独立 GC 轮次（默认） | GC leader 每 10 min | 进度可预期、可观测 | 额外一遍扫描 I/O |
| Compaction Filter GC | 随 compaction | 零额外 I/O | 进度不可控，冷数据积压 |

## Symptom to Cause

| 现象 | 最可能的机制原因 | 排查入口 |
| :--- | :--- | :--- |
| `lock` 列族持续增长 | 长事务或悬挂事务，锁不被清理 | `INFORMATION_SCHEMA.DATA_LOCK_WAITS`、`TIDB_TRX`、GC 面板的 resolve lock 耗时 |
| GC safepoint 长时间不推进 | 有超长事务把活跃 `start_ts` 钉住 | `SELECT * FROM mysql.tidb WHERE variable_name='tikv_gc_safe_point'` |
| `write` 列族远大于 `default` | 大量回滚记录或频繁覆盖写 | 看 `Rollback` 比例与业务更新模式 |
| 点查延迟随数据年龄上升 | 版本链过长，`Seek` 后要跨多个版本 | 缩短 `tikv_gc_life_time`（需评估备份窗口） |
| `DROP TABLE` 后空间不释放 | Delete Ranges 未推进或仍在跑 | `mysql.gc_delete_range` 的 `status`、`UnsafeDestroyRange` 日志 |

最后一条实践结论值得单独强调：**GC 参数不是性能旋钮**。调大 `tikv_gc_life_time` 只会延长版本保留（对 PITR 有意义），代价是空间与扫描量；真正的性能收益来自「不让长事务存在」。

## Links

- [TiDB](/docs/CS/DB/TiDB/TiDB.md)
- [Transaction](/docs/CS/DB/TiDB/Transaction.md)
- [TiKV](/docs/CS/DB/TiDB/TiKV.md)
- [RocksDB Compaction](/docs/CS/DB/RocksDB/Compaction.md)
- [PD](/docs/CS/DB/TiDB/PD.md)

## References

- [GC 机制简介](https://docs.pingcap.com/zh/tidb/v8.5/garbage-collection-overview/)
- [GC 配置](https://docs.pingcap.com/zh/tidb/v8.5/garbage-collection-configuration/)
- [TiDB 数据库的存储（MVCC 编码）](https://docs.pingcap.com/zh/tidb/v8.5/tidb-storage/)
- https://github.com/pingcap/tidb/blob/v26.9.0/pkg/store/gcworker/gc_worker.go
- https://github.com/tikv/tikv/blob/v8.5.8/components/txn_types/src/write.rs
