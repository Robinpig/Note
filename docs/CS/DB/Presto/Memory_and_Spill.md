# Memory and Spill

> [!IMPORTANT]
> 本文以 Presto **0.300** 为基线。

## Three Layers of Quota

Presto 的内存配额是三层嵌套的，任何一层算错，整条链都会失真：

| 层 | 配置 | 默认值 | 作用范围 |
|---|---|---|---|
| Cluster | `query.max-memory` | 20GB | 集群内所有查询 user memory 之和 |
| Cluster（软） | `query.soft-max-memory` | 未设 | 超过后新查询排队，不杀已有查询 |
| Node | `query.max-memory-per-node` | **可用堆 × 10%** | 单节点上所有查询的 user memory |
| Node（headroom） | `memory.heap-headroom-per-node` | **可用堆 × 30%** | 留给未统计分配（JVM 自身、临时对象） |
| Query | `query.max-total-memory` | 未设 | 单查询 user + revocable + system |
| Query（软） | `query.soft-max-total-memory` | 未设 | 触发单个查询的 spill/降速而非失败 |

两处百分比是重点：**node 级配额与 headroom 都是"可用堆"的函数**，可用堆 = 最大堆 − 已用（近似）。这意味着把 `-Xmx` 从 32G 改到 64G，配额会自己翻倍——如果不打算让 Presto 用掉这些内存，就必须同时把百分比调小，否则会一直"看起来有空间"直到 JVM 崩溃。

`memory.heap-headroom-per-node` 不是浪费，它是唯一能兜住"Presto 统计不到的内存"的缓冲：序列化缓冲、JVM 内部结构、GC 前后的浮动。headroom 设得太小，表现为 GC 频繁但内存配额还有余量——这是最容易被误判的一类问题。

## Memory Pools

节点内的内存被切成池（pool），查询在池里记账：

| 池 | 内容 | 何时被使用 |
|---|---|---|
| General pool | 绝大多数算子内存（hash 表、聚合状态、排序缓冲） | 默认 |
| Reserved pool | 只给"唯一一个"查询用的应急池 | general pool 满时，挑一个查询搬进来 |

Reserved pool 的机制值得单独说：它不是"给重要查询预留的空间"，而是**内存耗尽前的最后一段缓冲**。general pool 打满后，coordinator 选一个查询把它的内存记账搬到 reserved pool，于是这个查询能继续跑完，其它查询继续等。0.300 里这条路径由 `experimental.reserved-pool-enabled` 控制。

`MemoryPoolAssignment` 决定一个查询记在哪个池，由 coordinator 下发——也就是说**内存分配是集中决策的**，worker 不能自己决定把查询挪进 reserved pool。

## Four Kinds of Memory

一个查询的内存记账分四类，权限完全不同：

| 类型 | 语义 | 满了怎么办 | 典型占用者 |
|---|---|---|---|
| User memory | 算子真实占用，不可回收 | 立即报错 `Exceeded memory limit` | hash build、聚合、排序 |
| Revocable memory | 算子声明"可以抢走" | 触发 revoke，算子把数据落盘后释放 | spillable 的 hash build / 聚合 / topN |
| System memory | 框架自身占用（缓冲、序列化） | 计入 total，压制 user 额度 | 输出缓冲、page 序列化 |
| Broadcast memory | 广播 join 的 build 侧 | 单独限额，超了报错 | broadcast join |

前三类在 `QueryContext` 里各有独立的检查函数：`enforceUserMemoryLimit`、`enforceTotalMemoryLimit`、`enforceRevocableMemoryLimit`，另外 broadcast 还有 `enforceBroadcastMemoryLimit`。**同一个查询可以 user memory 没超、total memory 超了**——因为 system 与 revocable 都算在 total 里。

`reserveMemory(tag, delta)` 是阻塞式申请（拿不到就返回未完成 future），`tryReserveMemory` 是非阻塞试申请。算子用哪一个，决定了它是"等内存"还是"立刻降级"。

## Revocation

revocable memory 的意义是给系统一个**软着陆**的机会：在杀查询之前，先把能落盘的落盘。

触发链是这样的：

1. 节点内存接近上限；
2. `TaskThresholdMemoryRevokingScheduler` 找出超阈值的 task，找出其中带 revocable 内存的算子；
3. 对这些算子调用 revoke，算子把内存中的状态写成 spill 文件，释放内存；
4. driver 的 `revokingOperators` 集合非空时，该 driver 被标记为"等内存回收"，暂时不让出 CPU 去干活。

这条链解释了为什么"开了 spill 反而更慢"：revoke 是同步的、会阻塞算子，如果内存一直在临界点附近抖动，就会反复 revoke → 落盘 → 读回 → 再 revoke，形成抖动（thrashing）。**spill 是兜底，不是常态**，它的正确用法是让查询在内存配额内跑完，而不是靠它扛住超配。

## Low Memory Killer

内存实在不够时，最后一招是杀查询。0.300 提供三种策略：

| 策略 | 选择逻辑 | 适用 |
|---|---|---|
| `none`（**默认**） | 不主动杀，让超额的查询自己报错 | 小集群、可控负载 |
| `total-reservation` | 杀"总预留内存最大"的查询 | 大查询互相挤压时 |
| `total-reservation-on-blocked-nodes` | 只考虑被阻塞节点上的查询 | 多租户、避免误杀正常查询 |

注意默认是 `none`——**Presto 默认不会帮你杀查询**。低内存时发生的是"新查询排队 / 申请内存的算子一直等"，直到客户端超时。要让它主动腾地方，必须显式配置策略。

`query.low-memory-killer.delay` 默认 **5 分钟**：低内存状态持续 5 分钟才动手。这个默认值很保守，意思是"短暂的内存紧张不该触发杀查询"。

## Spill

spill 的触发者是算子自己：当 `reserveMemory` 拿不到内存、且算子支持 spill 时，它把状态写到本地磁盘。

0.300 的 spiller 有两套实现并存：

| 实现 | 特点 | 用途 |
|---|---|---|
| `FileSingleStreamSpiller` / `GenericSpiller` | 写本地文件，按分区合并读回 | 传统路径，稳定 |
| `TempStorageSingleStreamSpiller` / `TempStorageStandaloneSpiller` | 走 `LocalTempStorage` 抽象 | 0.300 新增的临时存储抽象，给"非本地盘"留口子 |

配置项集中在一个类里，默认值都偏保守：

| 配置 | 默认 | 说明 |
|---|---|---|
| `experimental.max-spill-per-node` | 100GB | 单节点 spill 总量上限 |
| `experimental.query-max-spill-per-node` | 100GB | 单查询在单节点的 spill 上限 |
| `experimental.max-revocable-memory-per-node` | 16GB | 单节点 revocable 内存上限 |
| `experimental.spill-compression-codec` | **NONE** | 默认不压缩，省 CPU 费磁盘 |
| `experimental.spill-encryption-enabled` | false | spill 文件是否加密（用 `AesSpillCipher`） |
| `experimental.temp-storage-buffer-size` | 4KB | 临时存储写缓冲 |

三个必须记住的运维事实：

1. **默认不压缩**。落盘量大时把 codec 改成 ZSTD 是性价比最高的一步——CPU 换磁盘。
2. **spill 目录必须是本地盘**。写网络盘会把内存压力变成网络 IO，通常更糟。
3. **spill 上限是硬的**。超了不会"降级"，而是查询失败。所以 100GB 对一台本地盘只有 200GB 的机器来说并不安全。

![图 5. 内存分层与回收路径：读法——从上往下是"申请 → 回收 → 落盘 → 杀查询"四道闸门，只有前一道失效才会走到下一道](./img/presto-memory.svg)

## Failure Modes

| 现象 | 根因 | 处置 |
|---|---|---|
| `Exceeded memory limit for query` | user memory 超 query 配额 | 缩小 broadcast、加分区、开 spill |
| 查询卡在 `RUNNING` 但 CPU 空闲 | 算子等内存（`reserveMemory` 未完成） | 看节点内存是否打满、是否有查询该杀没杀 |
| spill 目录写满、查询失败 | 落盘量超本地盘或超 `max-spill-per-node` | 加盘、开压缩、减小并发 |
| GC 频繁但内存配额有余量 | headroom 太小，或存在未统计分配 | 调大 `memory.heap-headroom-per-node` |
| 反复 revoke、延迟剧烈抖动 | spill thrashing | 降低并发、缩小单查询内存需求 |

## Summary

- 配额三层嵌套，node 级与 headroom 都是堆的百分比，改堆必须同步改百分比。
- 内存分四类，user 满了直接报错，revocable 满了先落盘，system 与 broadcast 各自有限额。
- revoke 是软着陆，spill 是兜底；两者都在临界点附近会抖动，靠它们救不如靠配额算准。
- 低内存杀手默认关闭、延迟 5 分钟，Presto 默认不会主动腾地方。
- spill 默认不压缩、上限是硬的，落盘目录必须是本地盘。
