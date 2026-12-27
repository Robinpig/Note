# Operations

> [!IMPORTANT]
> 本文以 PikiwiDB(Pika) **v3.5.7** 为基线。

## What Actually Breaks

Pika 的运维经验可以一句话概括：**它的瓶颈几乎都在磁盘，不在 CPU**。所以"扩容"两个字在 Pika 上通常不是加核，而是加盘、加实例、或者把热点 key 拆开。

![图 4. 运维四件事：读法——先看磁盘，再看内存，最后才看 CPU，这是磁盘型 Redis 的固定顺序](./img/pika-operations.svg)

四个高频问题，各自对应一套判断：

| 问题 | 现象 | 根因 | 手段 |
|---|---|---|---|
| 大 key | 部分请求长尾、单核偏忙 | 单个集合无法拆分，读它是一次长迭代 | BigKey Analyzer 离线发现，业务侧拆键 |
| 空间放大 | 删了大量数据磁盘不降 | 删除只写墓碑，空间等 compaction 释放 | 观察 compaction 进度，必要时手动触发 |
| 磁盘打满 | 写延迟飙升、主从断连 | 全量同步或 compaction 抢占 IO | 限速（读/写/读写），错峰执行 |
| 单实例上限 | 容量与 QPS 同时到顶 | 3.x 一个 DB 一个 RocksDB | 加实例 + 客户端分片，或升级 4.0 的 Floyd |

## Rate Limiting

限速在 Pika 里是必备项而不是优化项，原因很直接：全量同步和 compaction 都是"文件级批量 IO"，不限速就会把在线请求的 IO 配额抢光。

两个旋钮：

- `rate-limiter-mode`：默认 `OnlyWrite`，即只对写限速；磁盘读放大严重或网卡质量差时可切到读限速或读写都限。
- `throttle-bytes-per-second`：限速的总字节速率，全量同步期间最需要盯它。

判据是"磁盘 util 与请求延迟同时抬升"。如果延迟高但磁盘 util 不高，方向通常错——那是 worker 分派或大 key 的问题。

3.5 起限速参数支持动态调整（含 `rsync-timeout-ms`），意味着高峰时段可以临时收紧，而不必重启实例。

## Compaction and Space

Pika 的空间账本要按 LSM 的方式读：

1. 删除与过期只产生墓碑，不立即释放磁盘。
2. 空间释放发生在 compaction 把旧版本文件合并、丢弃已删条目时。
3. compaction 期间磁盘 IO 上升，延迟随之抖动。

所以"删了 500GB 但磁盘没变"是正常现象，不是 bug。真正要关注的是**写入速率与 compaction 能力是否匹配**：写得太快，L0 文件堆积，读放大与写停顿都会恶化。此时要么提 compaction 资源，要么降写入速率。

## Big Keys

3.5.7 的 BigKey Analyzer 提供离线路径：直接分析 RocksDB 数据文件，统计 key 的大小与元素分布，不需要在线全库扫描。这比"跑一遍 `scan` 找大 key"安全得多。

治理思路在业务侧：

- 把大 hash / 大 set 按业务维度分裂，例如按用户分桶、按时间分片。
- 避免对超大集合做 `hgetall`、`smembers`、`lrange 0 -1` 这类全量读。
- 大 key 的删除要评估：一次 `del` 会牵动大量成员，建议拆批或用 `unlink` 语义（若版本支持）。

## Observability

Pika 暴露的指标由 Pika-Exporter 采集进 Prometheus，落到 Grafana。值得预置的四类面板：

1. **延迟分位**：区分读/写、点查/范围读，单看总 P99 会掩盖大 key 的长尾。
2. **连接与命令**：连接数、QPS、失败命令数，用于判断是流量问题还是数据问题。
3. **复制状态**：binlog 偏移差、全量同步是否在跑，这是切换决策的依据。
4. **磁盘与 compaction**：util、剩余空间、L0 文件数、compaction pending bytes。

3.5.7 还升级了 Exporter 的兼容性与日志，回归测试覆盖了缓存配置、认证、TCP 连接与 `spop` 返回格式——这类改动的意义是让"监控指标本身可信"。

## Capacity and Scaling

扩容顺序建议如下：

1. **先拆数据**：大 key 分裂、热点 key 打散，往往比加机器更有效。
2. **再加实例**：3.x 单实例上限明确，扩容靠"多实例 + 客户端分片"，不要在单机上无限堆盘。
3. **最后考虑换引擎结构**：4.0 的 Floyd 用多 RocksDB 实例分摊单实例瓶颈，但跨实例操作（`scan`、多 key 事务）能力更窄，要先确认业务不依赖。

换机器或换盘时看两个数：新盘的写放大承受能力（决定 compaction 是否跟得上）、随机读 IOPS（决定缓存未命中的代价）。Pika 的容量规划本质是磁盘规划，与 Redis 的内存规划是两套方法。
