## Introduction

版本基线 **v7.2.7**。

前面几篇解决的是“怎么诊断、延迟从哪来、现场长什么样”；这一篇反过来，**从业务形态出发**，把五级杠杆（L0 去掉工作 → L1 重叠等待 → L2 贴合硬件 → L3 调内核机制 → L4 加资源）和 Linux 各子系统串成可直接照做的顺序。

用法不是把六节从头读到尾，而是：

1. 先按业务对号入座，读“先看什么”拿证据；
2. 再用“按杠杆排序”决定先改哪一层，避免一上来就调 sysctl；
3. 最后按“对应现场”跳到 [Cases](/docs/CS/OS/Linux/Performance/Cases.md) 的相似案例与子系统机制页；
4. 任何改动都回到 [Tuning](/docs/CS/OS/Linux/Performance/Tuning.md) 的单变量实验与复测口径。

> 这是一份**排查与优化顺序手册**，不是参数大全。具体默认值、接口语义以 [Tuning](/docs/CS/OS/Linux/Performance/Tuning.md) 与各子系统分册为准；场景里的“先看指标”是入口，不是唯一答案。

## Scenario Map: 先选对主战场

| 业务形态 | 最容易被误判的地方 | 第一优先维度 | 常见主杠杆 | 入口 |
| --- | --- | --- | --- | --- |
| API 网关 / 在线微服务 | CPU 不高却 P99 抖、尾延迟被扇出放大 | 调度/锁 + 网络 | L0 合并请求、L1 连接池与异步、L3 cgroup/中断 | [Playbook 1](#playbook-1-api-网关与在线微服务) |
| 数据库 / 持久化存储 | 磁盘 `%util` 不高但提交慢、checkpoint 尖刺 | 块 I/O + 内存回写 | L0 减少同步提交、L1 组提交、L2 设备/NUMA、L3 脏页/调度 | [Playbook 2](#playbook-2-数据库与持久化存储) |
| 缓存 / 内存型服务 | 内存“还有”却反复 miss、swap 抖动 | 内存 + 网络 | L0 工作集/淘汰策略、L2 大页/NUMA、L3 回收与 zswap | [Playbook 3](#playbook-3-缓存与内存型服务) |
| 消息队列 / 日志采集 | 吞吐被单分区/单队列限制、page cache 抖动 | 网络 + 块 I/O | L0 批量与分片、L1 异步刷盘、L2 网卡队列、L3 socket/脏页 | [Playbook 4](#playbook-4-消息队列与日志采集) |
| 批处理 / ETL / 离线任务 | 资源看似跑满但吞吐不涨、任务互相踩 | CPU + 块 I/O | L0 数据倾斜/格式、L1 流水线、L2 绑核/NUMA、L4 配额 | [Playbook 5](#playbook-5-批处理-etl-与离线任务) |
| K8s 多租户 / 容器平台 | 节点有余量、Pod 仍被限流或 OOM | 调度 = cgroup 作用域 | L0 QoS/工作集、L1 并发、L3 cgroup v2、L4 扩容/隔离 | [Playbook 6](#playbook-6-k8s-多租户与容器平台) |

## Playbook 1: API 网关与在线微服务

### 场景画像

请求短、并发高、依赖多，P99 比均值重要；CPU 往往不是唯一瓶颈，锁竞争、连接池、上游等待、GC/内存分配和中断都可能把尾延迟拉长。一次请求扇出到多个下游时，单个慢依赖会被放大成大面积超时。

### 先看什么

```shell
# 系统层：先确认是否某一维在排队
vmstat 1 5
cat /proc/pressure/{cpu,memory,io}
ss -s
ss -lnt | grep <port>            # accept 队列是否溢出

# 进程/线程层
pidstat -wt -p <pid> 1           # 上下文切换、阻塞
top -H -p <pid>

# 机制层：按证据再选
perf sched latency               # off-CPU 等待
perf top -g -p <pid>             # on-CPU 热点
cat /proc/net/softnet_stat       # 软中断/backlog
```

判读顺序：先看 P99 的形状（周期尖刺、随机长尾、还是随流量线性上涨）。**周期 100ms 尖刺**优先查 cgroup quota 与调度；**随机长尾**优先查锁、连接池、同步 I/O 与 GC；**流量上来才慢**优先查接收队列、线程池与下游窗口。

### 按杠杆排序

1. **L0 去掉工作**：合并小请求/批量 RPC、减少序列化与拷贝、缓存热点、连接池复用（避免每请求握手）、把非关键路径移出请求链。
2. **L1 重叠等待**：异步 I/O、并行下游调用（注意扇出与尾延迟）、合理预取、按 Little 定律配并发；不要用“无限线程池”掩盖上游慢。
3. **L2 贴合硬件**：NUMA 亲和的线程/连接队列、避免热点 cache line 伪共享、合适的大页策略（见 [CPU](/docs/CS/OS/Linux/Performance/CPU.md) Case 4/12）。
4. **L3 调内核机制**：cgroup v2 的 `cpu.weight`/`cpu.max`/`cpu.max.burst`、网络 `somaxconn`/接收队列/NAPI、文件描述符与 `epoll`；只在证据指向时改，并遵守 7.2.7 默认值（见 [Tuning](/docs/CS/OS/Linux/Performance/Tuning.md)）。
5. **L4 加资源**：确认 CPU/内存/网卡/下游连接数真的饱和后再扩；扩下游也可能只是把排队移到下一层。

### 常见误判

- 看到 CPU 40% 就认为“不是 CPU 问题”：先看 cgroup throttling 与 off-CPU 等待（[Case 15](/docs/CS/OS/Linux/Performance/Cases.md)、[Case 16](/docs/CS/OS/Linux/Performance/Cases.md)）。
- 看到 on-CPU 火焰图不热就认为代码没问题：P99 可能全睡在锁、I/O 或回收上。
- 只加线程池：上游慢时线程只是增加排队与上下文切换。
- 把网卡多队列当成“自动均衡”：IRQ/RSS 的 CPU 分布不查就调大 backlog（[Case 18](/docs/CS/OS/Linux/Performance/Cases.md)）。

### 对应分册与现场

[CPU](/docs/CS/OS/Linux/Performance/CPU.md)、[Network](/docs/CS/OS/Linux/Performance/Network.md)、[并发与锁](/docs/CS/OS/Linux/Lock/SmallPrimitives.md)、[futex](/docs/CS/OS/Linux/Lock/futex.md)、[sched 与 EEVDF](/docs/CS/OS/Linux/proc/sche.md)、[TCP](/docs/CS/OS/Linux/net/TCP/README.md)；案例看 [Case 1](/docs/CS/OS/Linux/Performance/Cases.md)、[Case 4](/docs/CS/OS/Linux/Performance/Cases.md)、[Case 7](/docs/CS/OS/Linux/Performance/Cases.md)、[Case 15](/docs/CS/OS/Linux/Performance/Cases.md)、[Case 16](/docs/CS/OS/Linux/Performance/Cases.md)。

## Playbook 2: 数据库与持久化存储

### 场景画像

随机读写、事务日志、checkpoint/compaction 与缓冲池并存；对 `fsync` 延迟、写放大、脏页回写和块层排队敏感。数据库进程往往自己管内存和缓存，操作系统 page cache、RAID 卡/云盘、文件系统日志与 cgroup 一起决定尾延迟。

### 先看什么

```shell
# 块层与文件系统
iostat -x 1 5
cat /proc/meminfo | grep -E 'Dirty|Writeback|MemAvailable'
grep -E 'workingset_refault|pgscan_direct|pgpgout' /proc/vmstat
cat /proc/pressure/io /proc/pressure/memory

# 进程级
pidstat -d -p <pid> 1
strace -fT -e trace=fsync,fdatasync,pread64,pwrite64 <pid>   # 采样短时使用
perf top -g -p <pid>

# 存储拓扑与队列
lsblk -o NAME,ROTA,SCHED,RQ-SIZE,MOUNTPOINT
findmnt -T <data-dir>
```

先区分：**设备慢**（高 `await`、低吞吐、单请求慢）还是**排队/回写模式造成尖刺**（周期 `fsync`、checkpoint 集中刷脏页、内存回收触发 direct reclaim）。NVMe 上不要只看 `%util`，要看 `await`、`aqu-sz`、队列深度与设备实际带宽/IOPS。

### 按杠杆排序

1. **L0 去掉工作**：减少随机写与写放大、合并事务/组提交、合理索引与缓存命中、日志与数据盘隔离、避免在容器 overlayfs rootfs 上跑数据目录。
2. **L1 重叠等待**：异步 I/O（`io_uring`/AIO 按实现评估）、批量提交、双写缓冲与后台 checkpoint；注意 `io_uring` 的 SQPOLL 自身会吃 CPU（[Case 11](/docs/CS/OS/Linux/Performance/Cases.md)），不是所有场景都更快。
3. **L2 贴合硬件**：块设备/挂载点对齐、数据盘与日志盘分离、NUMA 亲和、合理大页与内存绑定；避免把数据库工作集切成碎页。
4. **L3 调内核机制**：`vm.dirty_*` 比例与回写窗口、块层调度器与队列深度（以 7.2.7 实际可用接口为准）、`io.max`/`memory.high` 做租户隔离；先看 `iostat`/`strace` 证据，不要照搬旧内核的脏页比例。
5. **L4 加资源**：加 IOPS/吞吐/容量或分离冷热数据；如果 `await` 高是因为设备本身单请求慢，加 CPU 不会解决。

### 常见误判

- 本地盘空闲就认为没 I/O 问题：容器 overlayfs copy-up、FUSE、NFS 都在其它层等待（[Case 17](/docs/CS/OS/Linux/Performance/Cases.md)）。
- 看到 `%util` 100% 就认定磁盘饱和：NVMe 并行队列下 `%util` 语义会失真，要结合 `await`/`aqu-sz`。
- 只调大 dirty 比例：会拉长回写尖刺与丢失窗口，崩溃恢复/尾延迟可能更差。
- 把数据库缓冲池和 OS page cache 都开到很大：双缓存挤占内存，反而触发回收/swap（[Memory](/docs/CS/OS/Linux/Performance/Memory.md)）。

### 对应分册与现场

[IO](/docs/CS/OS/Linux/Performance/IO.md)、[Memory](/docs/CS/OS/Linux/Performance/Memory.md)、[块层](/docs/CS/OS/Linux/dev/block.md)、[ext4](/docs/CS/OS/Linux/fs/ext4.md)、[jbd2](/docs/CS/OS/Linux/fs/jbd2.md)、[页缓存](/docs/CS/OS/Linux/mm/PageCache.md)、[overlayfs](/docs/CS/OS/Linux/fs/overlayfs.md)、[FUSE](/docs/CS/OS/Linux/fs/FUSE.md)；案例看 [Case 5](/docs/CS/OS/Linux/Performance/Cases.md)、[Case 11](/docs/CS/OS/Linux/Performance/Cases.md)、[Case 17](/docs/CS/OS/Linux/Performance/Cases.md)。

## Playbook 3: 缓存与内存型服务

### 场景画像

工作集大、命中率决定尾部延迟，常跑在容器或大内存主机上；瓶颈可能是内存容量/回收、分配器慢路径、NUMA 跨节点、网络连接数，而不是 CPU 算力。容器里还要区分**宿主机内存**和 **memcg 限额**。

### 先看什么

```shell
cat /proc/meminfo | grep -E 'MemAvailable|SwapCached|Dirty'
grep -E 'pgscan_direct|pgsteal|workingset_refault|pswpin|pswpout|compact_stall' /proc/vmstat
cat /proc/pressure/memory

# 容器场景
cat /sys/fs/cgroup/<path>/memory.current
cat /sys/fs/cgroup/<path>/memory.stat
cat /sys/fs/cgroup/<path>/memory.events
cat /sys/fs/cgroup/<path>/memory.pressure

# 进程/线程
smaps_rollup /proc/<pid>/smaps_rollup
numactl --hardware
numastat -p <pid>
```

先看两个比值：**命中率/工作集**与**回收压力**。`MemAvailable` 还多但 `workingset_refault_*` 持续上涨，说明缓存反复被回收后再读回；`memory.events` 里 `high`/`max` 增长，说明容器碰到了自己的限额而不是宿主机没内存。

### 按杠杆排序

1. **L0 去掉工作/缩小工作集**：优化 key 设计、TTL/淘汰策略、压缩大 value、避免缓存污染；把热点与冷数据分层，减少“为了缓存而缓存”。
2. **L1 重叠等待**：异步预取/批量取回、连接池与 pipeline；避免 miss 路径串行放大。
3. **L2 贴合硬件**：NUMA 绑核/绑内存（[Case 12](/docs/CS/OS/Linux/Performance/Cases.md)）、控制大页策略（THP 不是越激进越好，见 [Case 9](/docs/CS/OS/Linux/Performance/Cases.md)）、避免假共享。
4. **L3 调内核机制**：`memory.high`/`memory.max`、`memory.zswap.*`、MGLRU/回收相关开关（以 7.2.7 与发行版配置为准）；zswap/主动回收是“用 CPU 与内存换 I/O”，必须 A/B 看 P99 与 refault（[Case 19](/docs/CS/OS/Linux/Performance/Cases.md)）。
5. **L4 加资源**：加内存、拆实例、扩容副本；如果工作集根本放不下，调回收参数只是延迟抖动。

### 常见误判

- 看 `free` 就判断内存够不够：应该看 `MemAvailable`、PSI 与 `workingset_refault`。
- 容器 OOM 就加节点内存：先看 `memory.max` 与 `memory.events`，可能是容器限额到了（[Case 6](/docs/CS/OS/Linux/Performance/Cases.md)）。
- 开了 zswap 就认为 swap 不慢：压缩/解压吃 CPU，池满仍回写真实 swap（[Case 19](/docs/CS/OS/Linux/Performance/Cases.md)）。
- 把 THP 全开或全关：先看 `compact_stall` 与延迟分布，按工作负载选（[THP](/docs/CS/OS/Linux/mm/THP.md)）。

### 对应分册与现场

[Memory](/docs/CS/OS/Linux/Performance/Memory.md)、[mm 知识地图](/docs/CS/OS/Linux/mm/README.md)、[memcg](/docs/CS/OS/Linux/mm/memcg.md)、[Reclaim](/docs/CS/OS/Linux/mm/Reclaim.md)、[MGLRU](/docs/CS/OS/Linux/mm/MGLRU.md)、[THP](/docs/CS/OS/Linux/mm/THP.md)、[zswap](/docs/CS/OS/Linux/mm/zswap.md)、[DAMON](/docs/CS/OS/Linux/mm/DAMON.md)、[NUMA](/docs/CS/OS/Linux/mm/Numa.md)；案例看 [Case 2](/docs/CS/OS/Linux/Performance/Cases.md)、[Case 6](/docs/CS/OS/Linux/Performance/Cases.md)、[Case 9](/docs/CS/OS/Linux/Performance/Cases.md)、[Case 10](/docs/CS/OS/Linux/Performance/Cases.md)、[Case 12](/docs/CS/OS/Linux/Performance/Cases.md)、[Case 19](/docs/CS/OS/Linux/Performance/Cases.md)。

## Playbook 4: 消息队列与日志采集

### 场景画像

顺序读写与大批量网络收发为主，常见“高吞吐但延迟也高”或“磁盘没满、消费端反复重试”。瓶颈常在网卡多队列/软中断、socket 缓冲、page cache 回写、分区/单分片串行以及消费端处理速度。

### 先看什么

```shell
# 网络面
ss -s
ss -tin | grep -E 'ESTAB|rb|wb' | head
cat /proc/net/softnet_stat
cat /proc/softirqs | grep -E 'NET_RX|NET_TX'
ethtool -S <ifname> | grep -iE 'drop|miss|err'
cat /proc/pressure/io /proc/pressure/cpu

# 存储与页缓存
iostat -x 1 5
cat /proc/meminfo | grep -E 'Dirty|Writeback'
grep -E 'pgpgout|workingset_refault' /proc/vmstat

# 队列/分片自身指标
# 分区数、副本同步延迟、消费 lag、批量大小、刷盘策略
```

判断优先级：**全链路吞吐卡在单核软中断**（看 `%soft` 与 `softnet time_squeeze`，转 [Case 18](/docs/CS/OS/Linux/Performance/Cases.md)）；**接收队列满但 CPU 不高**（看 socket 缓冲与消费速度，转 [Case 7](/docs/CS/OS/Linux/Performance/Cases.md)）；**写盘尖刺**（看脏页/`fsync` 批量与磁盘 `await`，转 [Case 5](/docs/CS/OS/Linux/Performance/Cases.md)）。

### 按杠杆排序

1. **L0 去掉工作**：增大批次、压缩消息/日志、减少副本/重复序列化、按 key 合理分片避免热点分区；日志采集侧过滤无用字段比加机器更有效。
2. **L1 重叠等待**：异步发送/批量刷盘、生产者-消费者解耦、消费端并行与背压；注意“异步”不等于无限堆积，队列深度要有上限。
3. **L2 贴合硬件**：网卡队列与 IRQ 分散（RSS/RPS/RFS、XPS）、NUMA 亲和、顺序大 I/O 对齐；必要时评估 XDP/DPDK，但先修配置错配。
4. **L3 调内核机制**：socket 缓冲上限、`netdev_max_backlog`、`dev_weight`、脏页回写窗口、块层队列深度；每项都要看 `softnet_stat`/`iostat` 前后对照。
5. **L4 加资源**：更多分区/节点、独立磁盘/网卡、横向扩容消费端；注意副本同步与网络带宽可能成为新瓶颈。

### 常见误判

- 带宽没满就排除网络：高 PPS 下包处理 CPU/单核软中断可能先饱和（[Case 18](/docs/CS/OS/Linux/Performance/Cases.md)）。
- 磁盘没满就排除 I/O：page cache 回写、`fsync` 与远端存储/FUSE 可能让延迟尖刺先出现（[Case 5](/docs/CS/OS/Linux/Performance/Cases.md)、[Case 17](/docs/CS/OS/Linux/Performance/Cases.md)）。
- 盲目加大 socket 缓冲：消费端慢时只是把内存占用和排队延迟做大，最终 OOM 或超时。
- 只加消费者不看分区数：分区/单队列本身就是串行上限。

### 对应分册与现场

[Network](/docs/CS/OS/Linux/Performance/Network.md)、[IO](/docs/CS/OS/Linux/Performance/IO.md)、[NAPI](/docs/CS/OS/Linux/net/NAPI.md)、[socket](/docs/CS/OS/Linux/net/socket.md)、[Qdisc](/docs/CS/OS/Linux/net/Qdisc.md)、[TCP](/docs/CS/OS/Linux/net/TCP/README.md)、[块层](/docs/CS/OS/Linux/dev/block.md)、[页缓存](/docs/CS/OS/Linux/mm/PageCache.md)；案例看 [Case 3](/docs/CS/OS/Linux/Performance/Cases.md)、[Case 5](/docs/CS/OS/Linux/Performance/Cases.md)、[Case 7](/docs/CS/OS/Linux/Performance/Cases.md)、[Case 14](/docs/CS/OS/Linux/Performance/Cases.md)、[Case 18](/docs/CS/OS/Linux/Performance/Cases.md)。

## Playbook 5: 批处理、ETL 与离线任务

### 场景画像

长时运行、吞吐优先、可容忍一定延迟，但常出现“CPU 打满却吞吐不涨”“任务之间互抢”“磁盘顺序带宽够、随机元数据慢”或“内存回收拖慢整批”。多任务同机时，cgroup/CPU 配额与 NUMA、cache 污染会互相影响。

### 先看什么

```shell
# 整体与任务级
vmstat 1 5
pidstat -u -d -w 1
cat /proc/pressure/{cpu,memory,io}
cat /proc/loadavg

# CPU 利用与任务分布
top -H -p <pid>
cat /sys/fs/cgroup/<path>/cpu.stat
cat /sys/fs/cgroup/<path>/cpu.pressure

# I/O 与内存
iostat -x 1 5
numastat -p <pid>
grep -E 'pgscan_direct|workingset_refault' /proc/vmstat
```

批处理先看**扩展效率**：加并发后吞吐是否线性增长？如果核数翻倍吞吐不涨，优先查串行段、锁、单磁盘/单分区与内存带宽（[Case 4](/docs/CS/OS/Linux/Performance/Cases.md)、[Case 12](/docs/CS/OS/Linux/Performance/Cases.md)），而不是继续加线程。

### 按杠杆排序

1. **L0 去掉工作**：消除数据倾斜/重复计算、用列式/压缩格式减少 I/O、谓词下推、分区裁剪；把“读全表再过滤”改成按分区/索引读。
2. **L1 重叠等待**：流水线（读→算→写重叠）、异步预取、批量提交；控制并发度避免磁盘随机化。
3. **L2 贴合硬件**：CPU 绑核与 NUMA 本地内存、避免跨 NUMA 取数；大顺序 I/O 合并、避免小文件随机元数据操作；GPU/加速卡场景注意 PCIe/NUMA 亲和。
4. **L3 调内核机制**：cgroup `cpu.max`/`cpu.weight` 隔离多任务、`io.max`/`io.weight` 限制租户、脏页回写与调度器参数；不要为了让单批任务跑满而饿死同机其它服务。
5. **L4 加资源**：加核/内存/磁盘带宽，或按数据分片横向扩展；如果瓶颈是单分区/单文件，加机器无效。

### 常见误判

- 看到 CPU 100% 就认为算力不够：可能是自旋锁、伪共享或跨 NUMA 访存，实际有效吞吐很低（[Case 4](/docs/CS/OS/Linux/Performance/Cases.md)、[Case 12](/docs/CS/OS/Linux/Performance/Cases.md)）。
- 把并发调得越高越好：并发超过磁盘/内存带宽后只会增加排队、上下文切换与回收压力。
- 忽略 cgroup 配额：节点很闲但任务被 throttle，或同机邻居把 cache/L3 挤爆（[Case 15](/docs/CS/OS/Linux/Performance/Cases.md)）。
- 用 `drop_caches` 或频繁 `sync` 当调优：会制造新的回写尖刺与缓存失效（[Memory](/docs/CS/OS/Linux/Performance/Memory.md)）。

### 对应分册与现场

[CPU](/docs/CS/OS/Linux/Performance/CPU.md)、[Memory](/docs/CS/OS/Linux/Performance/Memory.md)、[IO](/docs/CS/OS/Linux/Performance/IO.md)、[调度器](/docs/CS/OS/Linux/proc/sche.md)、[NUMA](/docs/CS/OS/Linux/mm/Numa.md)、[块层](/docs/CS/OS/Linux/dev/block.md)、[cgroup 控制器](/docs/CS/OS/Linux/cgroup/controllers.md)；案例看 [Case 4](/docs/CS/OS/Linux/Performance/Cases.md)、[Case 11](/docs/CS/OS/Linux/Performance/Cases.md)、[Case 12](/docs/CS/OS/Linux/Performance/Cases.md)、[Case 15](/docs/CS/OS/Linux/Performance/Cases.md)。

## Playbook 6: K8s 多租户与容器平台

### 场景画像

多个团队共享节点，性能问题往往不是“机器不行”，而是**作用域错位**：节点有余量但 Pod 被 `cpu.max` 限流；宿主机内存充足但容器被 `memory.max` OOM；容器 rootfs 写入触发 overlayfs copy-up；sidecar 和主容器抢同一份 CPU/exchange。平台侧还要处理邻居干扰、QoS 与调度。

### 先看什么

```shell
# 找到容器 cgroup（v2 路径因运行时/驱动而异）
cat /proc/<pid>/cgroup

cd /sys/fs/cgroup/<container-path>
cat cpu.max cpu.stat cpu.pressure
cat memory.current memory.max memory.high memory.events memory.pressure
cat io.max io.stat io.pressure

# 节点侧
cat /proc/pressure/{cpu,memory,io}
cat /proc/loadavg
dmesg | grep -iE 'oom|throttl|hung'
```

平台排查顺序：**先确认限流/OOM 发生在哪个 cgroup**（容器、Pod、QoS、节点），再看节点是否有邻居争用/steal/中断不均；不要用节点平均利用率直接判断 Pod 健康。常见证据组合：`nr_throttled`/`throttled_usec` 涨（CPU 限流）、`memory.events` 的 `high`/`max`/`oom_kill` 涨（内存限额或回收）、`memory.pressure` 高但节点 PSI 不高（容器内局部压力）、`io.stat`/`io.pressure` 高（租户 I/O 争用）。

### 按杠杆排序

1. **L0 去掉工作**：减少 sidecar 重复采集、合并日志/指标、避免在 rootfs 写大文件（数据放 volume/tmpfs）、优化镜像层与启动期初始化。
2. **L1 重叠等待**：应用异步化、连接池、合理并发；不要在容器里用“线程数=宿主机核数”的默认值。
3. **L2 贴合硬件**：绑核/cpuset 仅给延迟敏感服务（Guaranteed + 独占核），注意 CPU 管理器与 NUMA 拓扑；避免滥用导致碎片与调度受限。
4. **L3 调内核机制**：用 cgroup v2 接口做正确作用域的限制：`cpu.weight` 做份额、`cpu.max` 做硬上限（按 P99 留余量）、`cpu.max.burst` 处理短突发、`memory.high` 做软限、`memory.max` 做硬限、`io.max` 隔离租户、每 cgroup PSI 做告警；了解 `memory.events` 字段与 K8s requests/limits 的映射（见 [Tuning](/docs/CS/OS/Linux/Performance/Tuning.md)）。
5. **L4 加资源/隔离**：加节点、拆分节点池（在线/离线混部隔离）、专用节点给数据库/缓存；如果邻居干扰严重，优先调度隔离而不是继续调 sysctl。

### 常见误判

- 节点 CPU 空闲就认为 Pod 没被限流：`cpu.max` 是 per-cgroup per-period（[Case 15](/docs/CS/OS/Linux/Performance/Cases.md)）。
- 节点内存充足就认为容器不会 OOM：memcg 限额独立计算（[Case 6](/docs/CS/OS/Linux/Performance/Cases.md)）。
- 只调大 K8s limit 不看 requests/权重：节点争用时份额与上限都会影响结果。
- 容器里跑数据库/日志写 rootfs：overlayfs copy-up 把写放大成整文件复制（[Case 17](/docs/CS/OS/Linux/Performance/Cases.md)）。
- 把 `memory.high` 当硬限：它通过节流和回收施压，极端情况仍可能突破，不触发 OOM killer；硬限是 `memory.max`。

### 对应分册与现场

[cgroup 控制器](/docs/CS/OS/Linux/cgroup/controllers.md)、[memcg](/docs/CS/OS/Linux/mm/memcg.md)、[PSI](/docs/CS/OS/Linux/mm/PSI.md)、[Docker 性能](/docs/CS/Container/Docker/performance.md)、[容器定位](/docs/CS/Container/locate.md)、[Linux 容器内核面](/docs/CS/OS/Linux/Container/README.md)、[overlayfs](/docs/CS/OS/Linux/fs/overlayfs.md)、[sched 与 EEVDF](/docs/CS/OS/Linux/proc/sche.md)；案例看 [Case 1](/docs/CS/OS/Linux/Performance/Cases.md)、[Case 6](/docs/CS/OS/Linux/Performance/Cases.md)、[Case 15](/docs/CS/OS/Linux/Performance/Cases.md)、[Case 17](/docs/CS/OS/Linux/Performance/Cases.md)、[Case 18](/docs/CS/OS/Linux/Performance/Cases.md)。

## Closing Checklist: 每个 Playbook 都要过的六问

1. **症状对齐了吗**：是均值问题还是尾延迟？是周期性还是随流量线性变差？
2. **作用域对吗**：宿主机、cgroup、进程、线程、连接/分区，读数是否同一作用域、同一时间窗？
3. **证据在上游吗**：是不是拿结果指标当原因（`iowait`、load、`%util` 都可能跨维伪装）？
4. **改的是 L0–L2 还是直接跳 L3**：先检查能否去掉工作、重叠等待、贴合硬件，再谈 sysctl。
5. **单变量了吗**：一次只改一处，写明基线、假设、回滚条件与复测指标（见 [Tuning](/docs/CS/OS/Linux/Performance/Tuning.md) 的 How to Measure）。
6. **代价算了吗**：观测探针、压缩、主动回收、轮询、绑核都有 CPU/内存/复杂度成本；确认收益大于代价再保留。

## Links

- [性能排查总纲](/docs/CS/OS/Linux/Performance/README.md)
- [性能原理：延迟在内核哪一步产生](/docs/CS/OS/Linux/Performance/Principles.md)
- [性能案例集：19 个现场与跨子系统链](/docs/CS/OS/Linux/Performance/Cases.md)
- [性能优化：杠杆、默认值与实验闭环](/docs/CS/OS/Linux/Performance/Tuning.md)
- [CPU 排查](/docs/CS/OS/Linux/Performance/CPU.md)
- [内存排查](/docs/CS/OS/Linux/Performance/Memory.md)
- [I/O 排查](/docs/CS/OS/Linux/Performance/IO.md)
- [网络排查](/docs/CS/OS/Linux/Performance/Network.md)
- [PSI 压力失速](/docs/CS/OS/Linux/mm/PSI.md)
- [cgroup 控制器](/docs/CS/OS/Linux/cgroup/controllers.md)
- [Linux 性能机制总览](/docs/CS/OS/Linux/Performance/README.md)

## References

1. [Linux v7.2.7 source — kernel.org](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tag/?h=v7.2.7)
2. [Control Group v2 — kernel.org documentation](https://docs.kernel.org/admin-guide/cgroup-v2.html)
3. [Pressure Stall Information — kernel.org documentation](https://docs.kernel.org/accounting/psi.html)
4. [Systems Performance — Brendan Gregg](https://www.brendangregg.com/books/systems_performance/)
5. [Linux kernel documentation — admin-guide/mm](https://docs.kernel.org/admin-guide/mm/index.html)