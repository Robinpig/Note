# Transactions

> [!IMPORTANT]
> 本文以 Dragonfly **v2.2.1** 为基线。

## Two Paths

Dragonfly 的事务只有两条路，先分清走的是哪一条，后面才不会看错：

| 路径 | 触发条件 | 机制 | 代价 |
|---|---|---|---|
| 单跳（single hop） | 命令只碰一个 shard | 把回调投进目标 shard 队列，执行完就地返回 | 一次跨线程投递 |
| 多跳（multi hop） | 命令碰多个 shard | `Transaction` 先定位 shard 集合，按模式锁 key 或逐跳执行 | 多次投递 + 锁等待 |

单跳是绝大多数命令的路径（`GET`、`SET`、单 key 的 `HGET`），所以它是一个纯优化路径：**没有事务对象、没有锁表、没有跳数计数**。

## Hops and Modes

多跳事务的状态由三个枚举描述，源码里写得很直白：

```cpp
enum MultiMode : uint8_t {
  NOT_DETERMINED = 0,
  GLOBAL = 1,        // 全局事务
  LOCK_AHEAD = 2,    // 调度阶段就锁住所有 key
  NON_ATOMIC = 3,    // 每条命令独立执行，等价 pipeline
};
```

| 模式 | 语义 | 典型来源 |
|---|---|---|
| `LOCK_AHEAD` | 先把所有 key 在各自 shard 上加锁，再逐跳执行，最后统一释放 | `MULTI/EXEC`（原子）、跨 key 的 `RENAME`/`SMOVE` |
| `NON_ATOMIC` | 不给整体语义，每条命令各自原子 | 普通多 key 批量、`MSET` 的退化路径 |
| `GLOBAL` | 不按 key 定位 shard，要在所有 shard 上执行 | `FLUSHALL`、`KEYS`、`DBSIZE` |

判断"是不是真的原子"只有一个函数：

```cpp
bool IsAtomicMulti() const {
  return multi_ && (multi_->mode == LOCK_AHEAD || multi_->mode == GLOBAL);
}
```

注意注释里那句"transaction can be non-global even if multi_->mode == GLOBAL"——一个全局事务被压扁成多个单 shard 命令执行时，它仍然是全局语义，但物理上分散了。这类边界正是排障时最容易看错的地方。

## Locks

锁不是全局表，而是**每个 db 一张锁表**（`DbTable::trans_locks`）：

- 加锁的粒度是 key（`LockTag(key)`）；
- `LOCK_AHEAD` 事务按 shard 顺序加锁，全部成功后才开始执行；
- 锁表也被淘汰路径读取：**正在被锁定的 key 不能被淘汰**（`db_slice.cc` 里 `lt.Find(LockTag(key)).has_value()` 就直接返回）；
- 锁表在 `FLUSHDB` 时随整个 `DbTable` 一起换掉，所以 flush 不会留下悬挂锁。

"按 shard 顺序加锁"是避免死锁的关键：所有事务用同一个顺序拿锁，就不存在循环等待，也就不需要超时重试。代价是**大范围多 key 事务会长时间持有锁**，把同 shard 的其他事务挡在队列里。

## Squashing

`MULTI/EXEC` 与 Lua 里连续的单 shard 命令会被压扁，避免 N 次调度：

| 角色 | 谁 | 干什么 |
|---|---|---|
| `SQUASHER` | 父事务 | 收集命令、按 shard 分组、发一次调度 |
| `SQUASHED_STUB` | 每 shard 一个桩事务 | 不做调度、不加锁，直接内联执行 hop 回调 |
| `SHARD_LOCAL` | 非原子压扁 | 每条命令投到目标 shard，用真实事务但终生固定在该 shard |

区别在语义：**原子压扁用桩事务**（因为 key 已被父事务锁住，桩不需要再锁），**非原子压扁用真实事务**（每条命令自己要保证原子）。

相关参数：

| 参数 | 默认 | 含义 |
|---|---|---|
| `multi_exec_squash` | true | `EXEC` 是否压扁单 shard 命令 |
| `multi_eval_squash_buffer` | 8096 | 每个脚本允许压扁的缓冲字节数 |
| `max_squashed_cmd_num` | 100 | 单批命令上限 |
| `max_busy_squash_usec` | 1000 μs | 压扁占用线程的时间片上限 |

最后一条是公平性兜底：压扁一批命令最多占 1ms，超了就让出，避免一个大 `MULTI` 把分片卡住。

## Suspension and Out-of-Order

阻塞命令不能占着线程等，所以事务会被**挂起**：

| 标记 | 含义 |
|---|---|
| `WAS_SUSPENDED` | 曾被挂起（粘性，一旦置位不再清除） |
| `AWAKED_Q` | 被唤醒，等待重新调度 |
| `OUT_OF_ORDER` | 允许乱序执行（前提是 key 锁已拿到） |

三者组成 `kDirectPollMask`：**只有带这三个标记之一的事务才能跳过 TxQueue 的顺序**。原因是它们等的不是前序命令，而是外部事件（新数据到达、`WATCH` 的 key 被改、`WAIT` 的副本 ACK）。

`tx_queue_warning_len`（默认 96）是这条队列的告警线：队列超过 96 且持续 10 秒，就会打印一条包含 `cont_tx`（当前占着队列的事务）的警告。**看到这条日志，说明某个事务长期不 conclude**，通常是它卡在了某个 hop 上。

## Scripting

Lua 脚本走同一套事务设施，外层是一个 `LOCK_AHEAD` 事务，脚本里的命令被压扁成 hop：

- `lua_max_stall_ms`（默认 0，即关闭）：脚本连续占用线程超过阈值且尚未写入时被中断——这是防止"死循环脚本拖死分片"的兜底，默认不开是因为它会破坏脚本的原子性假设；
- `lua_resp2_legacy_float`：RESP2 下把浮点结果向下取整，兼容老客户端的整数期望；
- 脚本内的 `redis.call` 与 `redis.pcall` 差异、以及脚本不能跨 db 等限制，与 Redis 一致。

## Journal Interaction

事务执行完要写 journal（复制与 AOF 的数据源），这里有一个容易忽略的顺序问题：

- journal 是**分片级**的，每个 shard 各自追加；
- 一个 `LOCK_AHEAD` 事务在各 shard 上的写，会按 shard 的执行顺序分别进各自的 journal；
- 所以副本重放时，**跨 shard 的中间状态可能出现**——但因为它按 shard 顺序重放且每条命令本身原子，最终状态与主库一致。

2.2.1 修的一个 bug 正好在这条链上："transaction-queue ordering"——队列顺序错了会导致 journal 顺序错，进而副本状态漂移。

![图 6. 单跳 / 多跳 / 压扁三条路径：读法——先看命令碰几个 shard，再看是否需要提前加锁](./img/dragonfly-transactions.svg)

## Summary

- 单 shard 命令走单跳：无事务对象、无锁，只有一次投递。
- 多 shard 命令按 `LOCK_AHEAD` / `NON_ATOMIC` / `GLOBAL` 三种模式执行，`IsAtomicMulti()` 是唯一判据。
- 锁是每 db 一张 key 级锁表，按 shard 顺序加锁以避免死锁；被锁的 key 不可淘汰。
- 压扁用桩事务（原子）或固定 shard 的真实事务（非原子），单批最多 1ms。
- 挂起事务靠 `WAS_SUSPENDED`/`AWAKED_Q`/`OUT_OF_ORDER` 才能跳过队列。
- journal 是分片级的，跨 shard 中间状态可能被副本看到，但最终一致。
