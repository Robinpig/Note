# Connections

> [!IMPORTANT]
> 参数名取自 **MyCAT 1.6-RELEASE** 出厂 `server.xml` / `schema.xml`（官方文档与本仓 [Configuration](/docs/CS/DB/MyCat/Configuration.md) 同源）。线程与连接池的内部实现细节若未在官方文档中出现，标注「实现层，未逐一核实」。

## Introduction

MyCAT 是个「两头都长着连接」的进程：左边成百上千个客户端连接（前端），右边是一组到后端 MySQL 实例的长连接（后端）。两侧的连接模型完全不同，排障时搞混就会得出错误结论——前端连接数是客户端的事，后端连接数是 dataHost 的 `maxCon/minCon` 的事，两者不相等，也不该相等。

这一页讲清四件事：前端为什么用 NIO + 分片 buffer、会话（session）与连接的关系、后端连接池怎么建和怎么借、心跳与空闲检测这两个后台线程在替谁判活。

![图 1. 两侧连接与两个后台线程：读法——左侧每个客户端连接独占一份前端 buffer，经 processor 线程池交给 session；session 才持有事务与字符集状态；右侧按 dataHost 分池，池内 maxCon/minCon 控制到主/从实例的长连接；底部两个后台线程分别做心跳探活与空闲连接回收，它们的周期参数直接决定「主库挂了多久才被发现」](./img/mycat-connections.svg)

## Frontend: NIO and Buffer Pool

前端监听 8066（管理口 9066），采用 Reactor 形态的 NIO：连接注册到 processor，由 processor 线程池负责读事件与命令解析，命令执行本身不阻塞 IO 线程。

buffer 的管理有一组系统参数，它们直接决定高并发下的内存与吞吐：

| 参数 | 作用 | 调错的后果 |
| :--- | :--- | :--- |
| `processorBufferChunk` | 单个 buffer chunk 的字节数 | 太小则大报文频繁拼装，太大则空闲连接也占内存 |
| `processorBufferPool` | buffer 池的初始大小（可理解为 chunk 总量） | 与连接数不匹配时频繁扩容，出现周期性延迟尖刺 |
| `processorBufferLocalPercent` | 线程本地 buffer 占池的比例 | 本地比例过高时全局池饿死，表现为某些连接突然变慢 |
| `maxPacketSize` | 单报文上限 | 小于业务大字段时直接报错断开 |
| `frontWriteQueueSize` | 前端写队列长度 | 队列满说明客户端读得慢（典型的「慢消费者」） |

`frontWriteQueueSize` 打满是排查「后端正常、客户端超时」的第一现场：MyCAT 已经把结果推到了写队列，但客户端不读，队列顶住之后只能丢弃或阻塞该连接。

## Session vs Connection

连接是传输层对象，session 是语义层对象。MyCAT 的 session 承载：当前库（`use db`）、字符集与 `SET NAMES`、事务状态（是否在事务中、是否已 XA）、以及本次查询的执行上下文。

三条由此推出的结论：

- **`use db` 是连接级状态**：连接池复用同一物理连接时，库上下文会被后来的客户端继承，这也是连接池必须做「状态重置」的原因。
- **事务必须绑定 session**：跨分片事务的回滚信息挂在发起它的 session 上，session 断了事务就成了孤儿。
- **`SET NAMES` / `character_set_results` 影响归并与回包编码**：前后端编码不一致时中文乱码的根因常在 session 而不是表。

## Backend: PhysicalDatasource and Pools

后端连接由 `dataHost` 描述：一个 dataHost 对应一组物理实例（主 + 从），池参数是 `maxCon` / `minCon`，另有 `connectionTimeout` / `readTimeout` / `writeTimeout` 三档超时。

- **`maxCon` 是每个 dataHost 的上限，不是全局上限**：dataHost 越多，MyCAT 向后端开的总连接数越大，必须对着后端 `max_connections` 做预算。
- **`minCon` 是预热下限**：低于它会在空闲检测后补建，建连抖动通常来自这里配得太小。
- **`usingAIO`** 决定后端 IO 走 NIO 还是 AIO（Linux 上 epoll 更常见），它与业务吞吐的关系没有想象中大，主要影响高并发下的线程占用。

连接借用按「路由算出的 dataNode → dataHost → 池内取连接」三步走。池打满时的表现是请求在池上排队（等待 `connectionTimeout`），而不是 CPU 打满——这条判据能把「后端池不够」和「后端库慢」区分开。

## Heartbeat and Idle Detection

两个后台周期参数决定故障被发现的速度，也决定故障时误杀的概率：

| 参数 | 默认语义 | 影响 |
| :--- | :--- | :--- |
| `dataNodeHeartbeatPeriod` | 对 dataNode 发心跳 SQL 的周期 | 太短会把慢库误判为宕机；太长则切换慢 |
| `dataNodeIdleCheckPeriod` | 回收空闲后端连接的周期 | 与 `minCon` 配合，回收过激会导致频繁建连 |
| `processorCheckPeriod` | 前端连接空闲检查周期 | 与 `idleTimeout` 一起决定长空闲连接何时被断开 |
| `idleTimeout` | 前端连接空闲上限 | 小于客户端连接池的 idle 时间时，会出现「客户端拿到已被关闭的连接」 |

心跳 SQL 由 schema.xml 的 `heartbeat` 指定（常见是 `select user()` 或 `select 1`），它同时被读写分离的存活判断使用——**心跳失败不等价于库挂了**，慢查询把连接池占满时心跳同样会超时，这是 MyCAT 最经典的一类误切主。

## Who Owns Failover

连接层只负责「发现与摘除」，不负责数据一致性。主库挂了，MyCAT 依据 `switchType` 摘除并尝试切换（详见 [Read_Write_Split](/docs/CS/DB/MyCat/Read_Write_Split.md)），但切换点上「已经写进主库、还没同步到从库」的数据由后端复制决定，MyCAT 无法补偿。

## Sizing: A Worked Example

一个常见配置：8 个 dataHost、每个 `maxCon=100`，则 MyCAT 向后端最多开 800 条连接；后端若是 1 主 2 从、每实例 `max_connections=500`，单实例要承接约 267 条来自 MyCAT 的连接——这还没算其他应用直连。于是「加 dataHost 扩分片」和「后端连接上限」是一对隐性冲突：分片数上去，连接预算先爆。

## Failure Signatures

| 表象 | 更可能的层 | 先看什么 |
| :--- | :--- | :--- |
| 请求排队、后端 CPU 很低 | 后端池打满 | `maxCon`、池等待时长、`show processlist` 里 MyCAT 的连接数 |
| 客户端偶发「连接已关闭」 | 前端空闲回收与客户端池不匹配 | `idleTimeout` 与 `processorCheckPeriod` |
| 周期性延迟尖刺 | buffer 池扩容或建连抖动 | `processorBufferPool`、`minCon` |
| 误切主 / 频繁切换 | 心跳超时被当成宕机 | 心跳周期、心跳 SQL 耗时、后端慢查询 |
| 中文乱码 | session 编码与回包编码 | `SET NAMES`、`charset`、`character_set_results` |

## Links

- [MyCat](/docs/CS/DB/MyCat/MyCat.md)
- [Configuration](/docs/CS/DB/MyCat/Configuration.md)
- [Read_Write_Split](/docs/CS/DB/MyCat/Read_Write_Split.md)
- [Result_Merge](/docs/CS/DB/MyCat/Result_Merge.md)

## References

1. [MyCATApache/Mycat-Server](https://github.com/MyCATApache/Mycat-Server)
2. [MyCAT 官方网站](https://www.mycat.org.cn)
