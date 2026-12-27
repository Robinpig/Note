# Redis Index

## Introduction

[Redis](https://redis.io)（Remote Dictionary Server）是**内存数据结构服务器**：通过 TCP 上的 RESP 协议对外暴露命令，让多个进程共享地读写同一批可变数据结构；内置复制、Lua 脚本、LRU 淘汰、事务与不同级别的落盘持久化，并用 Sentinel 提供高可用、Cluster 提供自动分片。

> 版本基线：Redis 8.12.2（2026-12-08）。本目录所有默认值、命令可用性与源码片段均以此为准；遇到冲突的旧口径，一律以枢纽 [Redis](/docs/CS/DB/Redis/Redis.md) 的 `## Version Baseline` 章为准。

建议按「问题层次」顺序阅读：**执行模型**（为什么快、事件循环与线程边界）→ **编码与持久化**（数据怎么放、怎么落盘）→ **检索与扩展**（怎么查内容、怎么改行为）→ **原子性与一致性**（成组命令与缓存对齐）→ **复制与分片**（扩得开、挂不掉）→ **安全与运维**（谁能做什么、怎么备份、怎么排障）→ **客户端与替代**（怎么接、什么时候不用它）。想按源码推进顺序读，可直接走 [start](/docs/CS/DB/Redis/start.md) → [server](/docs/CS/DB/Redis/server.md) → [ae](/docs/CS/DB/Redis/ae.md) → [struct 总纲](/docs/CS/DB/Redis/struct/struct.md) → [persist](/docs/CS/DB/Redis/persist.md) → [cluster](/docs/CS/DB/Redis/cluster.md)。

![Redis 知识地图](img/readme-map.svg)

图读法：请求自上而下穿过接入、执行两层，在执行层分岔出数据、持久化、高可用三个去向；下面各章就按这三条岔路展开。

打假：「单线程」只指命令执行；fsync、异步释放、关闭文件都由后台线程（bio / lazyfree）代劳。

## Hub

- [Redis](/docs/CS/DB/Redis/Redis.md)：枢纽总览——8.12.2 版本基线（支持矩阵、许可时间线、8.x 能力节点、8.12 差异面、编码枚举、易错默认值）、架构分层源码图、`## Knowledge Map` 六组导航，以及调优、慢日志、客户端缓存等运维面。

## Core Mechanisms

- [start](/docs/CS/DB/Redis/start.md)：启动链路 `initServerConfig` → `initServer` → `aeMain` → 命令执行 → 关闭，含随机数播种与 OOM handler 安装。
- [server](/docs/CS/DB/Redis/server.md)：`redisServer` 全局结构拆解——客户端、进程、缓存与监控子系统。
- [ae](/docs/CS/DB/Redis/ae.md)：事件循环本体——文件事件、时间事件、`epoll` 边缘触发与 beforeSleep / afterSleep 钩子。
- [io](/docs/CS/DB/Redis/io.md)：`bio.c` 后台线程与 `lazyfree.c` 异步释放（UNLINK / FLUSH ASYNC），脏活外移的落点。
- [memory](/docs/CS/DB/Redis/memory.md)：内存上限与 10 种淘汰策略；LRU 读写都更新时间戳、LFU 拆频次与时间、LRM 只在写时更新。
- [Expire](/docs/CS/DB/Redis/Expire.md)：过期时间存两处（对象头 + `db->expires`）、被动/主动/成员级三条删除路径，以及删除如何传播到 AOF 与副本。
- [KeyspaceNotify](/docs/CS/DB/Redis/KeyspaceNotify.md)：24 位事件位图、主通道与四类子键通道的投影规则，以及「模块回调先于位图闸门」的顺序。
- [persist](/docs/CS/DB/Redis/persist.md)：RDB 快照、AOF 日志与混合持久化（multi-part AOF）的取舍及触发条件。
- [redisDb](/docs/CS/DB/Redis/redisDb.md)：key/value 容器抽象与 get/set/delete 三条路径，含 `redisObject` / `kvobj` 与 `slotToKey*`。
- [command](/docs/CS/DB/Redis/command.md)：命令定义方式、`addReply` 回复约定，以及作为 cluster 路由前提的 key 声明。
- [config](/docs/CS/DB/Redis/config.md)：配置系统的本体——`standardConfig` 表、`IMMUTABLE`/`PROTECTED` 等 flag 闸门、`CONFIG SET` 的两阶段与整批回滚、`REWRITE` 的临时文件写回，以及模块配置的前缀与入队规则。
- [protocol](/docs/CS/DB/Redis/protocol.md)：RESP2 / RESP3 类型对照与「降级」写法、`HELLO` 与 `RESET`，以及客户端缓存（tracking）的三条失效出口。
- [acl](/docs/CS/DB/Redis/acl.md)：user 与 selector 两层模型、`ACLSetUser` 的每个分支，以及权限收窄时为什么会被踢下线。
- [Concurrency](/docs/CS/DB/Redis/Concurrency.md)：子进程 + 主线程 + bio 线程 + IO 线程的全景辨析，纠正 `BIO_WORKER_NUM` 与 `BIO_NUM_OPS` 的混淆。
- [Transaction](/docs/CS/DB/Redis/Transaction.md)：`MULTI` / `EXEC` / `DISCARD` / `WATCH`，以及「伪事务、没有回滚」的坑。
- [Lua](/docs/CS/DB/Redis/Lua.md)：服务端内编程、`EVAL` 的 CPU 与内存代价，以及自带 debugger。
- [function](/docs/CS/DB/Redis/function.md)：`FUNCTION LOAD` 的库/函数两级注册、flag 表与 `FCALL_RO` 的边界，以及与 `EVAL` 的分工。

## Replication and Clustering

- [Replication](/docs/CS/DB/Redis/Replication.md)：PSYNC、部分重同步（backlog / runid / offset）与过期键在主从间的传递，以及 8.12 的压缩复制（`repl-compression` 的协商、级别必须一致、攒批延迟）。
- [sentinel](/docs/CS/DB/Redis/sentinel.md)：监控、主观与客观下线、选主与 failover 流程。
- [cluster](/docs/CS/DB/Redis/cluster.md)：Gossip、16384 slot 表语义、全有全无覆盖约束、failover 与 cron 任务，以及 `CLUSTER SLOT-STATS` 的按 slot 观测（指标开关、只报本分片、`cpu-usec` 跳过嵌套命令）。
- [MQ](/docs/CS/DB/Redis/MQ.md)：把 Redis 当队列用的语义边界（消费组、ack、重投）；本库口径是 Redis 归 DB，MQ 侧只做对照。
- [PubSub](/docs/CS/DB/Redis/PubSub.md)：两张通道表（普通 / 分片）与一张模式表、`PUBLISH` 投递次数的真实含义、RESP2 数组与 RESP3 push 的帧差异、output buffer 超限断连，以及 `acl-pubsub-default` 默认全禁的频道权限。
- [Lock](/docs/CS/DB/Redis/Lock.md)：跨进程分布式锁的实现方案、看门狗续期与失效、误删场景。

## Data Structures

- [struct 总纲](/docs/CS/DB/Redis/struct/struct.md)：key/object 编码体系与各类型编码选择和转换规则的总入口。
- [SDS](/docs/CS/DB/Redis/struct/SDS.md)：动态字符串，二进制安全的字符串与整数对象底层表示。
- [list](/docs/CS/DB/Redis/struct/list.md)：列表类型的对外语义；小对象是单个 listpack，超阈值才转 quicklist。
- [quicklist](/docs/CS/DB/Redis/struct/quicklist.md)：双向链表加 listpack 分段的混合结构，list 的实际编码。
- [hash](/docs/CS/DB/Redis/struct/hash.md)：哈希类型，8.10 compact hash（共享 schema）后的编码选择。
- [intset](/docs/CS/DB/Redis/struct/intset.md)：整数集合，set 在小整数场景的紧凑编码。
- [set](/docs/CS/DB/Redis/struct/set.md)：集合类型的四种编码（listpack / listpackex / intset / hashtable）与成员级 TTL。
- [zset](/docs/CS/DB/Redis/struct/zset.md)：有序集合，listpack / btree / skiplist 三种编码；大集合是 btree 双索引。
- [skiplist](/docs/CS/DB/Redis/struct/skiplist.md)：跳表——大 zset 已改用 B+ 树，跳表只剩聚合中间态等少数落点。
- [ziplist](/docs/CS/DB/Redis/struct/ziplist.md)：已退役的紧凑连续内存结构，枚举项标注 *No longer used*。
- [listpack](/docs/CS/DB/Redis/struct/listpack.md)：ziplist 的替代者；hash（含模板编码）、小 zset、小 set、list 与 quicklist 节点都靠它。
- [Stream](/docs/CS/DB/Redis/struct/Stream.md)：消息型结构，消费组、消息 ID 与 XREAD 家族命令。
- [bitmap](/docs/CS/DB/Redis/struct/bitmap.md)：位级结构；8.12 起是独立类型 `OBJ_BITMAP`，可选 roaring 编码。
- [array](/docs/CS/DB/Redis/struct/array.md)：稀疏数组类型——两级目录 + 可稀疏/稠密的分片，按 `slice_size` / `kmax` / `kmin` 取舍。
- [HyperLogLog](/docs/CS/DB/Redis/struct/HyperLogLog.md)：概率基数估计，固定内存换近似去重计数。
- [BloomFilter](/docs/CS/DB/Redis/struct/BloomFilter.md)：概率集合，8.0 起随 Query Engine 内建，用于存在性判断与缓存穿透防护。
- [VectorSet](/docs/CS/DB/Redis/struct/VectorSet.md)：向量集合，一个 key 一张 HNSW 图；`Q8`/`BIN` 量化、`REDUCE` 投影、`FILTER` 标量过滤，读写线程边界与 RediSearch 的分工都在这里。
- [geo](/docs/CS/DB/Redis/struct/geo.md)：地理位置，直接用 zset（score 编码经纬度）实现。
- [stack](/docs/CS/DB/Redis/stack.md)：RedisJSON 与 RedisTimeSeries——模块类型的身份（9 字符类型名、`ENCODING` 却是 `raw`）、8.12 的 JSONPath 方言与三处静默失效、TS 的 chunk 布局（4096 字节/块）与「保留期只在读取时过滤」。

## Ecosystem and Operations

- [monitoring](/docs/CS/DB/Redis/monitoring.md)：`INFO` 各段怎么读、`SLOWLOG` 与 `LATENCY` 的分工、`MEMORY` / `CLIENT` 现场诊断，以及 8.12 的三个新开关。
- [Backup](/docs/CS/DB/Redis/Backup.md)：`BACKUP` 的硬链接窗口与状态机、`DUMP`/`RESTORE` payload 的单向兼容，以及 `MIGRATE` 的阻塞代价。
- [Cache](/docs/CS/DB/Redis/Cache.md)：雪崩、穿透、击穿的成因与对策，四种更新模式的读写路径，三种写序各自的脏窗口，以及 TTL 与淘汰策略的配合。
- [RateLimit](/docs/CS/DB/Redis/RateLimit.md)：固定窗口、滑动窗口、令牌桶、GCRA 四种算法的实现与边界，Lua 原子性、集群下配额的三种放法，以及限流器失效时 fail-open 与 fail-closed 的取舍。
- [Jedis](/docs/CS/DB/Redis/Jedis.md)：枢纽页——7.5.2 的三处结构性变化（门面换代、命令元数据代码生成、协议可切）、一条命令一次往返的模型，以及四册索引。
- [jedis/Connection](/docs/CS/DB/Redis/jedis/Connection.md)：建连时那串固定命令（`HELLO`/`AUTH`/`SETNAME`/`SETINFO`/`SELECT`，后三条只写不等回执）、`soTimeout` 2000 与 `blockingSocketTimeout` 0 的切换、`broken` 为何是一扇单向门，以及 AuthX 与 `SslOptions`。
- [jedis/Pool](/docs/CS/DB/Redis/jedis/Pool.md)：池就是 commons-pool2——11 个默认值、借还时五个工厂回调各自做什么（`passivateObject` 是空实现）、"池耗尽"的五类原因与区分证据、JMX 与预热。
- [jedis/Cluster](/docs/CS/DB/Redis/jedis/Cluster.md)：16384 个槽位就是数组下标、两 map 三数组与两把锁的分工、`MOVED`/`ASK`/连接异常/成功四类结局、`millisLeft / attemptsLeft²` 的古怪退避、副本只读的三个前提与跨槽边界。
- [jedis/Commands](/docs/CS/DB/Redis/jedis/Commands.md)：代码生成的命令元数据——`BLOCKING` flag 如何取代人工超时名单、`READONLY` 如何决定副本路由、key 位置如何算槽，以及模块命令（search/timeseries/json）的覆盖与协议重建。
- [Lettuce](/docs/CS/DB/Redis/Lettuce.md)：枢纽页——6.8.2 与 Jedis 相反的三组默认值（RESP3 / 60s / 定时器超时）、回包按序配对这一命门，以及四册索引。
- [lettuce/Channel](/docs/CS/DB/Redis/lettuce/Channel.md)：命令怎么写进 Channel、`HashIndexedQueue` 与命令队列、push 帧为何单独分流、`requestQueueSize` 是唯一闸门，以及 `DecodeBufferPolicies.ratio(3)`。
- [lettuce/Timeout](/docs/CS/DB/Redis/lettuce/Timeout.md)：60s 命令超时的真实来源、超时为何只完成 Future 而不关连接、断连期积压与 `replayFilter` 的 at-most-once、`SO_KEEPALIVE` 默认关的后果。
- [lettuce/Cluster](/docs/CS/DB/Redis/lettuce/Cluster.md)：三条拓扑刷新路径的默认状态（周期关、触发器空集、失败触发开）、五个自适应触发器与 30s 节流窗口、`MOVED` 之后五步、哨兵与集群的责任边界。
- [lettuce/Observability](/docs/CS/DB/Redis/lettuce/Observability.md)：事件总线五类事件、命令级延迟指标（内置 vs Micrometer）、`RedisObservation` 追踪、`CLIENT SETINFO` 标识，以及池与客户端缓存的边界。
- [Clients](/docs/CS/DB/Redis/Clients.md)：三客户端选型对照——连接模型、四组会咬人的默认值（协议/超时/队列/拓扑刷新）、失败语义与投递保证、连接数估算公式，以及同一应用混用两个客户端的纪律。
- [Redisson](/docs/CS/DB/Redis/Redisson.md)：源码级拆解 4.6.1——锁的 key 布局、加锁/解锁 Lua 原文、先试后订阅的等待路径、解锁幂等闩锁、看门狗的批量续期重构，以及 MultiLock / RedLock / FasterMultiLock 三种多锁模型。
- [redisson/Connection](/docs/CS/DB/Redis/redisson/Connection.md)：命令怎么出去又怎么回来——四类连接池的分工、集群 5 秒拓扑扫描、`timeout 3000` × `retryAttempts 4` 与默认抖动退避、Codec 家族，以及批量四档里只有后三档才插 `MULTI`/`EXEC`。
- [redisson/Objects](/docs/CS/DB/Redis/redisson/Objects.md)：对象与 key 的对应关系、`HSETNX` 与"读-比-删"脚本的原子边界、`RMapCache` 两张 zset 的后台搬运、`RSetCache` 的临时 key 方案，以及本地缓存三种同步策略的一致性窗口。
- [redisson/Coordination](/docs/CS/DB/Redis/redisson/Coordination.md)：信号量的"先试再等"、延迟队列三张 key 与搬运任务、限流器的作用域、执行器把类字节码一起传到 Redis 的代价，以及可靠主题与 `RTopic` 的投递语义差别。
- [RediSearch](/docs/CS/DB/Redis/RediSearch.md)：查询与索引引擎——8.0 起作为 Query Engine 内建，提供全文搜索、二级索引与向量检索；独立 module 的编译加载步骤仅适用于 7.x 等场景。
- [benchmark](/docs/CS/DB/Redis/benchmark.md)：`redis-benchmark` 默认值与易踩选项辨析，pipeline 深度对吞吐的定性影响（数字不可当性能指标）。
- [module](/docs/CS/DB/Redis/module.md)：动态加载机制——`moduleInitModulesSystem` 初始化、fail-fast 的加载队列，以及 `RedisModule_OnLoad` 符号契约与注册流程。
- [security](/docs/CS/DB/Redis/security.md)：暴露面四层收口——`bind` 的两套默认值、`protected-mode` 的实际判定、`tls-auth-clients` 默认 mTLS、集群 bus 默认拒绝未认证、三个 `enable-*` 闸门与 `rename-command` 的取舍。

## Links

- [DataBases](/docs/CS/DB/DB.md?id=redis)
- [Valkey](/docs/CS/DB/Valkey/Valkey.md)
- [Pika](/docs/CS/DB/Pika/Pika.md)
- [Dragonfly](/docs/CS/DB/Dragonfly/Dragonfly.md)

## References

- <https://redis.io/>
- <https://github.com/redis/redis/tree/8.12.2>
