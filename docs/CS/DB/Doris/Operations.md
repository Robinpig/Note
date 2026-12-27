# Operations

> [!IMPORTANT]
> 本文以 **Apache Doris 4.1.6** 为基线。

## Four Background Loops

Doris 的稳定性取决于四个后台循环是否跟得上，而不是"参数调得好不好"：

![图 8. 运维四个循环：读法——先看后台任务是否健康，再看查询本身，大多数"突然变慢"是后台先病了](./img/doris-operations.svg)

| 循环 | 管什么 | 停摆后果 |
|---|---|---|
| Compaction | 版本收敛、空间回收 | 查询变慢、磁盘不释放 |
| 副本修复 | tablet 一致性 | 副本不均衡、单盘打满 |
| 内存管理 | BE 内存上限与算子 spill | 查询被取消、OOM |
| 扩缩容迁移 | tablet 搬迁 | 容量不生效、IO 抖动 |

## Three Signals To Watch

| 信号 | 怎么读 | 判定 |
|---|---|---|
| 版本数 / pending compaction | 持续增长说明后台追不上 | 写入太碎或 compaction 资源不足 |
| tablet 数与单表分桶 | 单 tablet 过小说明分桶过度 | 元数据与 compaction 都变贵 |
| 查询 profile | 扫描行数 vs 返回行数 | 差距大说明裁剪失效，不是算力不足 |

这三项覆盖了绝大多数"为什么突然变慢"的问题，且都不需要深入源码。

## Compaction Tuning

正确的顺序是"先减产生，再提处理"：

1. **减产生**：增大导入批量、开 Group Commit、避免高频 `insert into`。
2. **提处理**：调 compaction 线程数与单次处理量，但要留出给查询的 IO。
3. **看磁盘**：compaction 与查询抢同一块盘时，加盘往往比调参更有效。

反过来先把 compaction 调到最激进，会让查询延迟抖动、导入被拖慢——这是最常见的错误顺序。

## Memory

BE 的内存有三块主要去向：查询执行（join/聚合的中间结果）、page cache、compaction 缓冲。

| 现象 | 原因 | 处理 |
|---|---|---|
| 查询被取消、报内存超限 | 大查询并发或单查询吃满 | 限制单查询内存、开 spill、错峰 |
| 内存看起来"没满"但被取消 | 可回收 page cache 占比高 | 调低可回收比例，或加内存 |
| 周期性的延迟抖动 | compaction 缓冲与查询抢内存 | 限制 compaction 并发、错峰 |

4.1 线也调过这类默认行为（例如 profile 默认级别更详细），升级后要重新核对观测口径。

## Scaling

| 形态 | 扩容动作 | 代价 |
|---|---|---|
| 存算一体 | 加 BE、等 tablet 迁移 | 网络与磁盘 IO 上升，与 compaction 抢资源 |
| 存算分离 | 加计算节点 | 只需预热缓存，不搬数据 |

缩容更要小心：正在关闭的节点应先停止接收新任务、把手上的任务做完再退出，否则会看到大量查询失败（4.1 线在这方面做过改进）。

## Upgrade

顺序建议：

1. **FE 先行**：先升 Observer（不参与选举，风险最低），再滚 Follower，最后切 Leader。
2. **BE 滚动升级**：一台一台来，观察副本修复与查询延迟。
3. **格式迁移按表推进**：Segment V3 是建表属性，新旧表可共存，比一次性切换安全。

跨大版本前必须核对的三件事：存储格式与 `storage_format` 属性、默认参数变化（内存/profile/compaction 相关）、以及湖格式 Catalog 的行为差异。

## Failure Modes

| 现象 | 先查 | 处理 |
|---|---|---|
| DDL 卡住 | FE 是否有多数派可用 | 恢复 Follower、检查 BDB JE |
| 查询整体变慢但 CPU 不满 | 版本数与 compaction | 减写入碎片、加 compaction 资源 |
| 单 BE 磁盘打满 | 副本分布是否均衡 | 触发副本均衡、检查大 tablet |
| 外表查询时快时慢 | 缓存命中率与对象存储带宽 | 预热、加缓存盘 |
| 升级后某些查询报错 | 默认参数与语法变化 | 回退小版本或逐项核对 release notes |
