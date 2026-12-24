## Introduction

redis-benchmark 是官方自带的压测工具，随 Redis 源码一起编译（`src/redis-benchmark.c`）。它只做一件事：**用 N 个并发连接，把固定的命令集打 M 次，统计吞吐与延迟分布**。

它擅长度量"这台机器、这个版本、这套配置下的一条命令能有多快"，不擅长回答"我的业务能扛多少 QPS"。这两件事之间隔着 key 分布、value 大小、数据结构形态、持久化配置与网络路径。本页的重点就是这条鸿沟——**默认跑出来的数字几乎一定不能用**。

> [!NOTE]
> 版本基线 Redis 8.12.2。默认值取自 `src/redis-benchmark.c`，网上多数资料不写这些，直接列几个容易踩的：

| 选项 | 默认值 | 说明 |
| :-- | :-- | :-- |
| `-c` | **50** | 并发连接数 |
| `-n` | **100000** | 每测试的请求总数 |
| `-d` | **3** | value 字节数（被夹在 1 ~ 1GB 之间） |
| `-P` | **1** | pipeline 深度 |
| `-r` | **0（不随机）** | key 空间大小；0 表示所有客户端打**同一个 key** |
| `-t` | 全部 | 只跑指定测试（如 `-t set,get`） |
| `--threads` | **0**（单线程模式） | 多线程压测；上限 `MAX_THREADS = 500` |
| `-k` | 1 | keepalive |
| `--dbnum` | 0 | 目标 db |
| `-q` | 关 | 只打印摘要行 |
| `--csv` | 关 | 输出 CSV，便于脚本对比 |
| 连接 | `127.0.0.1:6379` | `-h` / `-p` / `-s` / `-u` / `--tls` |

两个已失效的旧选项：**`-e` 现在无效**（源码明确打印「-e option has no effect，出错即退出以避免假结果」）；`-l` 是 loop 模式而非别的意思。

另有两个压测相关的旗标容易漏：`--enable-tracking`（测客户端缓存，见父页 Client side caching 段）与 `--cluster`（集群模式；此模式下 `--threads` 为 0 时会自动取节点数）。

## What It Actually Measures

一次 `redis-benchmark -t set` 的执行过程是：

1. 建立 `-c` 条连接，可选 pipeline 打包；
2. 每条连接循环发送 `SET key:__rand_int__ <d 字节>`，计数完成时间；
3. 输出吞吐（requests per second）+ 延迟百分位（p50/p95/p99）+ 完整分布。

这里有两个隐藏前提，决定了结果的含义：

- **默认 `-r 0`，key 不随机**。`key:__rand_int__` 里的 `__rand_int__` 是占位符，只有在给了 `-r <keyspacelen>` 后才会被替换成随机数。默认情况下 50 条连接写的是**同一个 key**——于是命中同一个 dict 项、同一段 CPU cache、同一条 SDS，且不产生任何 dict 扩容/缩容。这比真实场景快得多。
- **默认 loopback + 无持久化**。`127.0.0.1` 没有真实 RTT；如果 Redis 没开 AOF/RDB，写命令只改内存。线上只要有 AOF `everysec` 或 RDB 落盘，写路径的成本结构就变了。

所以 `-t set -q` 得到的 10 万级 QPS 是"这台机器在这个极简负载下的上限"，不是"这套 Redis 的生产容量"。

![三个虚高来源与用拐点找容量的做法](img/benchmark-method.svg)

图读法：上面三格是结果虚高的三个来源——负载不真实（默认 `-r 0` 打同一个 key）、路径不真实（loopback、无持久化）、客户端先打满；中间一行是可复现的四步与每步的理由；底部单独说清 `-P` 只提升吞吐、不改善单命令延迟。

## Pipeline

pipeline 深度是吞吐提升最明显的单一选项——它把 RTT 摊薄到多个命令上：

```shell
> redis-benchmark -t set -q
SET: 106382.98 requests per second

> redis-benchmark -t set -q -P 2
SET: 206247.42 requests per second

> redis-benchmark -t set -q -P 3
SET: 305871.56 requests per second
```

> [!WARNING]
> 这组数字**不能当作性能指标引用**：机器、`value` 大小、是否开持久化、是否开 IO 线程、是否 TLS 都会显著影响结果。它只说明一个定性规律 —— pipeline 深度增加接近线性地提升吞吐（2→约 2 倍，3→约 3 倍），因为同样的并发数下减少了网络往返次数。
>
> 真要评估容量，请固定上述变量后用 `--csv` 导出，并在同机同配置下与被测版本对比。

规律成立的原因是：在 loopback 上单命令耗时的瓶颈是**每次往返的固定开销**（系统调用、事件循环唤醒），而不是 Redis 执行 `SET` 的 CPU 时间。`-P n` 把这部分开销摊到 n 条命令上，于是吞吐接近线性。**但线上延迟不会因为 pipeline 变好**——单条命令的 p99 不变，变的是单位时间内塞进去的命令数。

这也解释了为什么 `-P` 越高压测数字越好看却越没有参考价值：真实业务里客户端几乎不会攒批，除非用的是批量接口。

## Latency vs Throughput

两个工具分工不同，经常被混用：

| 目标 | 工具 | 说明 |
|---|---|---|
| 吞吐上限 | `redis-benchmark -n ... -c ...` | 单位时间能处理多少命令 |
| 端到端延迟分布 | `redis-benchmark` 默认输出的百分位段 | 但它测的是"压满时"的延迟，不是空载延迟 |
| 空载基线延迟 | `redis-cli --latency` | 持续 PING，报告 min/max/avg |
| 延迟随时间变化 | `redis-cli --latency-history` | 按时间窗口分段 |
| 机器本身的抖动 | `redis-cli --intrinsic-latency <秒>` | 不连 Redis，纯测内核调度延迟 |
| 延迟热图 | `redis-cli --latency-dist` | 按分位画分布图 |

`--intrinsic-latency` 是排查延迟问题最容易被跳过的一步：**先确认这台机器的内核调度本身稳不稳，再怀疑 Redis**。在一台有 CPU 争抢、THP 未关、或虚拟化 steal time 高的机器上，无论怎么调 Redis 都得不到稳定的 p99。THP 的影响见本页父级 [Redis](/docs/CS/DB/Redis/Redis.md) 的 THP 段。

`redis-benchmark` 输出的百分位段（"Latency by percentile distribution"）也有一个陷阱：它统计的是**所有请求**在压满状态下的延迟，包含了排队时间。所以它天然比空载 `--latency` 高，两个数字不能互相印证，只能各自纵向对比。

## A Repeatable Method

要让压测结果能用来做决策，至少要固定这些变量：

| 变量 | 固定方式 | 不固定的后果 |
|---|---|---|
| 客户端机器 | 与被测 Redis **不同机**，或用 `--threads` 排除客户端瓶颈 | 客户端先打满，测出的是客户端上限 |
| key 空间 | `-r 1000000`（接近线上 key 数） | 单 key 命中 cache，结果虚高 |
| value 大小 | `-d`（按线上 P50/P99 分别测） | 3 字节的 SET 与 1KB 的 SET 差一个量级 |
| 数据结构 | 用 `-t` 只测目标命令，自定义负载用 `redis-cli` 脚本 | 混测的平均值没有意义 |
| 持久化 | 与线上一致（`appendonly yes` / `save` 策略） | 漏掉 fsync 与 fork 成本 |
| 网络路径 | 同机房、同 TLS 开关 | 跨机房 RTT 会主导结果 |
| 运行时长 | 至少跑过一轮 RDB fork 与 AOF 重写 | 稳态数字掩盖周期性抖动 |

执行顺序建议：

1. `redis-cli --intrinsic-latency 10` 确认机器基线；
2. 空载 `redis-cli --latency` 拿最小延迟；
3. `redis-benchmark` 从低并发往高并发逐步加压（`-c 10 / 50 / 100 / 200`），每档看**吞吐是否还在涨**——拐点就是这套配置的实际容量；
4. 每档重复三次取中位数，`--csv` 存档；
5. 同时抓服务端 `INFO`（`instantaneous_ops_per_sec`、`used_cpu_sys`、`used_cpu_user`）与 `SLOWLOG`，确认瓶颈在 Redis 还是别处。

第 3 步的"拐点法"比任何单点数字都有用：吞吐随并发上升而持平、延迟开始陡增的位置，就是这台实例的真实工作点。

## Common Misreadings

| 误读 | 实际 |
|---|---|
| 压测 10 万 QPS，线上就能扛 10 万 | 压测是无状态单 key、无持久化、无业务逻辑；线上要打折 |
| pipeline 让延迟变低 | pipeline 只提升吞吐，单命令延迟不变 |
| 平均延迟 0.5ms 说明很稳 | 要看 p99/p999；平均会被大量快请求稀释 |
| `redis-benchmark` 打满说明 Redis 到顶了 | 可能先打满的是客户端 CPU、网卡或 loopback 软中断 |
| 加了从节点就能提升读吞吐 | 只有读命令能分摊，且复制本身消耗主节点 CPU 与带宽 |
| `--threads` 越多越准 | 线程数超过物理核数会互相抢核，结果反而更差 |

## From Benchmark to Capacity

把压测数字变成容量规划，中间还需要三个修正：

- **命令混合**。线上是读写混合、大小 value 混合。按业务真实比例构造负载（多个 `redis-benchmark` 实例并行，或写 Lua/客户端脚本），比单命令压测更接近现实。
- **数据规模**。key 数量影响 dict 扩容、过期字典扫描、RDB 大小与 fork 耗时。用 `-r` 模拟 key 数只是近似，真正的大 key 与大量 key 要在预发环境复现。
- **保护机制的成本**。`maxmemory` + 淘汰策略、`appendfsync everysec`、`io-threads`、TLS 都会改变成本结构。压测时漏掉的开关，线上会以延迟尖刺的形式出现。

容量结论的写法应该是"在 X 配置、Y 数据形态、Z 命令混合下，p99 延迟 ≤ A 时的最大吞吐为 B"，而不是一个孤立的 QPS 数字。

## Links

- [Cache](/docs/CS/DB/Redis/Cache.md)
- [Redis](/docs/CS/DB/Redis/Redis.md)
- [monitoring（INFO/SLOWLOG/LATENCY 的现场诊断）](/docs/CS/DB/Redis/monitoring.md)
- [memory（淘汰与 maxmemory 的成本）](/docs/CS/DB/Redis/memory.md)
- [persist（fsync 与 fork 对延迟的影响）](/docs/CS/DB/Redis/persist.md)
- [io（IO 线程与 bio 后台线程）](/docs/CS/DB/Redis/io.md)

## References

1. [Redis benchmark 文档](https://redis.io/docs/latest/operate/oss_and_stack/management/optimization/benchmarks/)
2. [Diagnosing latency issues](https://redis.io/docs/latest/operate/oss_and_stack/management/optimization/latency/)
