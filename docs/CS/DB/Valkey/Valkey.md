# Valkey

> [!IMPORTANT]
> 本文以 **Valkey 9.2.2**（2026-12-09）为基线，对照 **Redis 8.12.2**；Valkey 全系许可为 **BSD-3-Clause**。

## Version Baseline

Valkey 与 Redis 同源于 Redis 7.2.4，此后各自演进，**已经不能按「版本号更大就是功能更多」来互相推断**。

| 版本 | 发布日期 | 关键变化 |
| :-- | :-- | :-- |
| 7.2.4-rc1 | 2024-04-09 | 分叉后首个 release（仓库建于 2024-03-22） |
| 8.0.0 | 2024-09-15 | 首个 GA 主版本；I/O 多线程、per-slot 指标、双通道复制 |
| 8.1.0 | 2025-03-31 | `COMMANDLOG` 命令族；`io-threads` 可运行时修改；64 B 缓存行哈希表 |
| 9.0.0 | 2025-10-21 | `CLUSTER MIGRATESLOTS` / `FLUSHSLOT` / `GETSLOTMIGRATIONS`；`DELIFEQ`；`HGETEX` / `HSETEX` |
| 9.1.0 | 2026-05-19 | `CLUSTER SCAN`；`embstr` 阈值 64→128 B |
| **9.2.0** | **2026-11-19** | **GA**：forkless 快照、复制流压缩、B+ 树有序集、Path Hash、ACL roles、内建热 key 检测 |
| **9.2.2** | **2026-12-09** | 当前稳定版；五项安全修复（脚本调试器 UAF、RESTORE 重复过期字段、Sentinel hello 泄露等） |
| 9.1.5 | 2026-12-09 | 9.1 线的安全回移版本 |

支持策略只有一条口径：**当前线**是 9.2.x，**上一条线**（9.1.x）与更早的 8.1.x / 7.2.x 继续接收安全更新。

## Introduction

Valkey 是 Linux 基金会下的开源内存数据结构服务器，2024 年 Redis 变更许可后由社区与多家云厂商基于 Redis 7.2.4 分叉而来。它的定位不是"重做一个 Redis"，而是**在不改变客户端与运维习惯的前提下把这条路继续走下去**，然后逐年补自己的效率与可观测能力。

这决定了它的演进姿态：协议与命令语义尽量守，内存布局与持久化实现大胆改。所以看到"Valkey 9.2 内存又降了"这类说法时，要问的是**降在哪一层**，而不是简单替换版本号。

## License

| 项目 | 许可 |
| :-- | :-- |
| Redis ≤ 7.2.x | BSD-3-Clause |
| Redis 7.4.0 起 | RSALv2 + SSPLv1 双许可 |
| Redis 8.0.0 起 | RSALv2 + SSPLv1 + AGPLv3 三选一 |
| **Valkey 全系** | **始终 BSD-3-Clause** |

> [!WARNING]
> 两个常见错记：「Redis 7.4+ 转向 RSALv2/SSPLv2」错在 Redis 从未采用 SSPLv2；「Redis 8.0 改成 AGPLv3」错在 AGPLv3 是**新增的第三个可选项**，不是唯一许可。

许可差异影响的是**分发与托管**，不影响功能；把许可差异当成功能差异，是迁移评估里最常见的误判。

## Mental Model

Valkey 的所有特性都能落到四层之一，判断某个能力时先定位层，再谈兼容：

| 层 | 承担什么 | 与 7.2.4 的关系 | 主要变化 |
|---|---|---|---|
| 协议层 | RESP2/3、命令语义 | 几乎完全继承 | 少量新命令与命令族 |
| 执行层 | 多线程 I/O + 单线程命令 | 同源、持续加码 | 异步 I/O、批处理、TLS 卸载 |
| 内存层 | dict、对象编码、数据类型 | **分叉最深** | 连续四轮重写 + 新类型 |
| 持久化与复制 | RDB / AOF / 同步 | 语义继承、实现分叉 | 独立 RDB 版本号、forkless、双通道、压缩 |

![图 1. Valkey 的四层账本：读法——把这四层记住，后面每一页都只讲其中一层怎么变](./img/valkey-mental-model.svg)

时间轴上有三个拐点：**7.2.4 分叉**（2024-03）、**8.0 GA**（证明能自己走）、**9.2 GA**（2026-11，开始省硬件）。9.2 的四个主打特性分别落在内存层（B+ 树、Path Hash）、持久化层（forkless）、复制层（压缩）与运维面（ACL roles、热 key 检测）。

## Architecture

Valkey 的并发边界很清楚：**能并行的只有搬运，不能并行的是命令**。网络读、协议解析、写回都能交给 I/O 线程，命令执行仍在主线程串行，因此不需要给每个 key 加锁——这是它与 Dragonfly 那种 shared-nothing 多核执行的根本差异。

8.0 起在 I/O 侧加了异步 I/O、命令批处理与 key 预取，官方在 AWS r7g 上给出 1.2M QPS（旧单线程上限约 380K）；8.1 把 TLS 加解密也移出主线程，新连接接纳不再是瓶颈。`io-threads` 在 Valkey 可运行时修改，经验起点是物理核数的一半。

细节见 [Architecture](/docs/CS/DB/Valkey/Architecture.md)。

## Memory

内存效率的提升来自**连续四轮小改**，而不是一次重写：

- 8.0：key 内联进 `dictEntry`，一次分配替代两次（−8 B/key）。
- 8.1：桶改成正好 64 B（一个缓存行），key 与 value 内嵌，取消 `dictEntry` 结构体（−23.8%，单版最大）。
- 9.1：`embstr` 阈值 64→128 B，复用 `robj->ptr` 内嵌短字符串（均值约 −26%）。
- 9.2：大有序集从跳表改 B+ 树，叶子 512 B 打包，成员元数据最多省 43%。

累计效果（简单 `SET` 负载）：单 key 从 7.2.14 的 102.48 B 降到 9.1.1 的 64.02 B，约 **−37.5%**。

细节见 [Memory](/docs/CS/DB/Valkey/Memory.md)。

## Persistence

沿用 RDB + AOF（多部分 AOF），但两处已经分叉：**RDB 使用 Valkey 自己的版本号空间**（9.1 起写入 80，旧引擎不认识），**9.2 引入 opt-in 的 forkless 快照**——用后台线程写 RDB，避开 fork 的写时复制内存尖峰。

官方实测 1.1 GB 数据集在持续写入下，fork 方式内存上涨 354 MB，forkless 仅 9.9 MB；代价是保存更慢（约 5–6 s vs 3 s）、写入吞吐略降约 15%，但最差 PING 反而更好。

细节见 [Persistence](/docs/CS/DB/Valkey/Persistence.md)。

## Replication

8.0 的**双通道复制**把 RDB 快照与增量命令流拆成两条路并行传输，主节点不再把整段写流缓在客户端输出缓冲里，重同步时间最多缩短 50%；只在主库开启无盘同步时生效。

9.2 又给复制流加了压缩（`repl-compression`，默认关闭）：300 万键、每键约 315 字节的测试里，LZ4 让复制带宽少 52%、吞吐下降不到 1%，全量同步快 36%。

一致性边界没有变化：仍是异步复制，切换会丢未同步的尾部写入。

细节见 [Replication](/docs/CS/DB/Valkey/Replication.md)。

## Cluster

16384 slot、无中心、Gossip 传播拓扑。8.0 给每个 slot 独立字典与 per-slot 指标（`CLUSTER SLOT-STATS`，开销约 0.7% QPS），并让迁移状态在执行前先同步到副本；9.0 把迁移做成服务端原语（`CLUSTER MIGRATESLOTS` 族），9.1 补 `CLUSTER SCAN`。

细节见 [Cluster](/docs/CS/DB/Valkey/Cluster.md)。

## Divergence from Redis

命令集、配置键、默认值三类差异都在扩大：Valkey 有 `COMMANDLOG`、`CLUSTER MIGRATESLOTS` 族、`CLUSTER SCAN`、`DELIFEQ`、`HGETEX`/`HSETEX`；Redis 有 `AR*` 数组族、`BACKUP` 族、`HIMPORT` 族、`HOTKEYS`、`LMOVEM` 等。配置上 `slowlog-*` 已改名为 `commandlog-*`（旧名留作别名），`lazyfree-lazy-expire` 默认为开。

细节见 [Divergence](/docs/CS/DB/Valkey/Divergence.md)。

## Operations

三类问题各有一类证据：慢在哪看 `COMMANDLOG`，热在哪看 `HOTKEYS`（9.2，默认关闭），贵在哪看 `CLUSTER SLOT-STATS`。9.2 还引入 ACL roles（一次定义、多用户共享）与内建热 key 检测。

细节见 [Operations](/docs/CS/DB/Valkey/Operations.md)。

## Comparison

| 维度 | Valkey 9.2.2 | Redis 8.12.2 | Dragonfly |
|---|---|---|---|
| 命令执行 | 单线程串行（I/O 多线程） | 同左（同源思路） | 每核独占分片、多线程并行 |
| 许可 | BSD-3-Clause | RSALv2 / SSPLv1 / AGPLv3 | BSL / 自有许可 |
| 内存优化 | 连续四轮结构重写 + B+ 树 | 自有优化路线 | 段式开放寻址、极致密度 |
| 持久化 | RDB + AOF；9.2 可 forkless | RDB + AOF（fork 快照） | DFS 快照（forkless）、无 AOF |
| 复制 | 双通道 + 复制压缩（9.2） | 单通道 + 自有机制 | 自有复制、backlog 按年龄+预算 |
| 生态移植成本 | 极低（同源 7.2.4） | — | 需适配少部分命令与模块 |

选择问三句：客户端与模块生态是否必须零改动（是则 Valkey 最省事）；是否需要把单节点吞吐压到极限（Dragonfly 走这条路）；是否必须留在 Redis 内建数据结构体系（则 Redis 8.x）。

## Reading Path

| 想解决的问题 | 读哪一页 |
|---|---|
| 它与 Redis 到底差在哪、能否直接换 | 本页 License / Divergence |
| 多线程加到什么程度、为什么还不加锁 | [Architecture](/docs/CS/DB/Valkey/Architecture.md) |
| 内存为什么一版比一版低 | [Memory](/docs/CS/DB/Valkey/Memory.md) |
| forkless 快照值不值得开 | [Persistence](/docs/CS/DB/Valkey/Persistence.md) |
| 大实例同步为什么不再打爆内存 | [Replication](/docs/CS/DB/Valkey/Replication.md) |
| 迁移卡住、slot 热点怎么排查 | [Cluster](/docs/CS/DB/Valkey/Cluster.md) |
| 慢查询、热 key、权限怎么观测与治理 | [Operations](/docs/CS/DB/Valkey/Operations.md) |

## Links

- [Redis](/docs/CS/DB/Redis/Redis.md)
- [Dragonfly](/docs/CS/DB/Dragonfly/Dragonfly.md)
- [Pika](/docs/CS/DB/Pika/Pika.md)
- [DataBases](/docs/CS/DB/DB.md)

## References

1. [Valkey GitHub](https://github.com/valkey-io/valkey)
2. [Valkey 官网（版本与最新 release）](https://valkey.io/)
3. [Valkey 9.2 GA 公告](https://www.prnewswire.com/news-releases/valkey-9-2-lowers-cost-of-ai-workloads-on-existing-infrastructure-alongside-new-distributed-kv-caching-capability-302945903.html)
4. [Valkey 9.2 发布解读：forkless 快照、复制压缩与 ACL 角色](https://www.sysgeek.cn/valkey-9-2/)
5. [Valkey 9.1 内存效率](https://valkey.io/blog/9.1-memory-efficiency)
