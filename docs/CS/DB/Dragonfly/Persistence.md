# Persistence

> [!IMPORTANT]
> 本文以 Dragonfly **v2.2.1** 为基线。

## Two Mechanisms

Dragonfly 只有两种持久化，二者的角色不能互换：

| 机制 | 产物 | 恢复粒度 | 用途 |
|---|---|---|---|
| 快照 | 每 shard 一个 `.dfs`（或兼容 RDB） | 某个时间点的全量状态 | 备份、恢复、全量同步 |
| AOF | 每 shard 一串段文件 + manifest | 到崩溃前最后一条命令 | 崩溃恢复、副本追赶 |

快照是"点"，AOF 是"线"。**只有 AOF 能补上"快照之后的写"**，所以从 2.2 开始，生产环境的标准组合是"周期快照 + 一直开 AOF"。

## Snapshot Without Fork

Redis 用 fork + COW 做快照；Dragonfly 不 fork，而是用 DashTable 的版本机制"就地序列化"：

1. 在 shard 上注册一个全局序列化版本；
2. 该版本注册期间，**禁止段分裂**（段地址必须稳定）；
3. 遍历段与桶，把键值写进输出流；
4. 写到未序列化桶时跳过（`IsBucketSerialized`），保证这些桶不会被并发淘汰；
5. 写完注销版本，恢复分裂。

所以快照期间**写入不会阻塞**，只有"分裂"被短暂抑制。代价是要处理三种并发突变：值在被写时被改、键在被写时被删、段想分裂但被拦。这三件事都在 DashTable 的版本协议里解决。

相关 flag：

| flag | 默认 | 含义 |
|---|---|---|
| `df_snapshot_format` | true | 用 Dragonfly 专有格式（关掉则写 RDB 兼容格式） |
| `dbfilename` | `dump-{timestamp}` | 文件名模板，`{timestamp}` 会被替换 |
| `snapshot_cron` | 空 | cron 表达式，替代已废弃的 `save_schedule` |
| `background_snapshotting` | false | 快照是否在后台 fiber 跑 |
| `snapshot_output_buffer_limit` | 64 MB | 单次快照输出缓冲上限 |
| `snapshot_egress_limit_bytes` | 0（不限） | 快照写盘的总带宽预算 |
| `rdb_ignore_expiry` | false | 从 RDB 载入时忽略过期时间 |

`background_snapshotting=false` 是个需要注意的默认值：快照序列化默认跑在 shard 线程上，大实例做快照会有可感知的延迟尖刺。这也是 `snapshot_egress_limit_bytes` 存在的原因——用限速换平滑。

## AOF: Segmented by Shard

2.x 的 AOF 是**重写过的**，与 1.x 的单文件 + rewrite 完全不同。文件布局在 `src/server/journal/aof*.h`：

| 常量 | 值 | 含义 |
|---|---|---|
| `kAofMagic` | `DFAOF1` | 段文件魔数 |
| `kAofSegmentHeaderSize` | 64 B | 段头 |
| `kAofBlockHeaderSize` | 25 B | 块头 |
| `kAofBlockBytes` | 8192 | 每块负载上限 |
| `kAofManifestName` | `appendonly.manifest` | 清单文件 |
| `aof_max_buffered_bytes` | 64 MB | 单分片缓冲上限 |

段头 64 字节里装的是 `{shard_id, shard_count, seq, segment_uid}` 加 30 字节保留和 4 字节 CRC。为什么段头要记 `shard_count`：**分片数变了，旧段就不能直接重放**——错误码里专门有一个 `kShardCountChanged`。

块头 25 字节里有两个关键标志：

- `kStartsMidRecord` / `kEndsMidRecord`：一条记录可以跨块（8KB 装不下一个大 value 时），这两个位告诉重放器"这块的头尾是不是断在记录中间"。

## Manifest and States

`appendonly.manifest` 是 AOF 的真相来源，它记录：

| 字段 | 作用 |
|---|---|
| `state` | `kBootstrapping` / `kActive` / `kRebasing` |
| `checkpoint_id` | 当前基线快照的编号 |
| `base_owned` / `base_path` | 基线文件归属与路径 |
| `cuts[shard]` | 每 shard 的 `{seq, lsn}`——从哪个段、哪个偏移开始重放 |

三个状态对应三种处境：

- `kBootstrapping`：实例刚起，正在建基线；
- `kActive`：正常追加；
- `kRebasing`：**正在做全量同步/重定基**，旧基线与新基线的交接窗口。

2.2.1 修的一条与状态机直接相关："全量同步中途崩溃的节点，在重定基完成前必须拒绝写入"。否则会出现"基线写了一半、新写入追加到了错误位置"的静默损坏。

写 manifest 的方式是标准的原子替换：**写 tmp → `fdatasync` → `rename` → `fsync(dir)`**。段文件的创建同理：**tmp → 写 header → `fdatasync` → `link` → `fsync(dir)`**。这两条顺序是崩溃安全的全部依据——少一步 `fsync(dir)`，rename 就可能丢失。

## Tolerated Torn Tail

AOF 的错误码是一个完整的清单：

```
kTornTail, kNoSegments, kBadSegmentName, kSegmentNonContiguous,
kShortSegment, kBadSegmentHeader, kShardCountChanged,
kBadManifest, kManifestVersion, kRecordAbandoned
```

其中**只有 `kTornTail` 是"可容忍"的**：崩溃时最后一个块可能只写了一半，重放时丢弃这个尾巴，前面的记录照常生效。其他错误都意味着文件结构已经不可信，必须回退到快照。

这就是"2.2 的 AOF 可以立刻服务"的含义：不需要在启动时先做一次全量 rewrite，边重放边接受读请求（2.2.0 的"可立即服务"）。

## Replay Semantics

重放有两个容易踩的语义点，2.2.0/2.2.1 各修了一个：

1. **过期判定不能用当前时钟**（2.2.1）：重放一条 `SET k v PX 1000` 时，如果按"现在"判断，一个本该在崩溃前还活着的键会被直接丢掉。正确做法是把记录里的相对 TTL 当作"记录时刻起算"，同步过程由外部保证单调性。
2. **副本默认不自行删过期键**（2.2.0）：与 Caching 里那条是同一个原因——副本时钟不可信，删除权归主库。

另有 `AofSegmentWriter` 的线程约束：**非线程安全，必须在所属 shard 的 proactor 线程上写**，且基于 `util/fibers/uring_file`（io_uring 异步写）。`StartPeriodicSync` 负责周期 `fdatasync`——这意味着 `appendfsync always` 的等价物不是默认，默认是周期性落盘。

## Snapshot + AOF Together

恢复顺序是固定的：

1. 读 manifest，取 `checkpoint_id` 与 `base_path`；
2. 载入基线快照（每 shard 一个 `appendonly-base-<ckpt>-NNNN.dfs`）；
3. 对每 shard，从 `cuts[shard]` 指的位置开始重放段；
4. 遇到 `kTornTail` 就停在该 shard 的最后一个完整记录；
5. 全部 shard 重放完，进入 `kActive`。

`<ckpt>-summary.dfs` 是这个过程的元数据：它记录基线里每个 shard 的段与 `lsn` 对应关系，让"基线 + 增量"能对齐。

![图 8. 快照与 AOF 的写读两条路径：读法——上半是写入侧的两个产物，下半是恢复侧的固定顺序](./img/dragonfly-persistence.svg)

## Summary

- 快照不 fork：注册序列化版本、禁段分裂、跳过未序列化桶。
- 快照默认在 shard 线程上跑（`background_snapshotting=false`），大实例有延迟尖刺。
- AOF 是分片段式：64B 段头 + 25B 块头（含跨块标志）+ 8KB 块。
- manifest 三状态 + 原子替换（tmp→fdatasync→rename→fsync(dir)）是崩溃安全的全部依据。
- 只有 `kTornTail` 可容忍；其他错误必须退回快照。
- 重放不按当前时钟判过期，副本不自行删过期键。
