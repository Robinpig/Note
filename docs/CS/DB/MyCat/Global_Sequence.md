# Global Sequence

> [!IMPORTANT]
> 本页以 **MyCAT 1.6-RELEASE** 为基线。`sequnceHandlerType` 的取值编号在不同 1.6 发行版与官方文档之间存在差异，本页只按**语义**区分实现族，编号以本机 `server.xml` 与 `sequence_conf.properties` 注释为准。

## Introduction

分片之后，自增主键立刻失去意义：每个分片各自 `auto_increment` 会撞号。MyCAT 的解法是在中间件层生成全局唯一 ID，用 `next value for MYCATSEQ_XXX` 或建表时的 `autoIncrement="true"` 触发。这一页回答三件事：五种生成方式各自把状态存在哪里、为什么它们在高并发下的表现差两三个数量级、以及序列为什么会成为「分片后第一个瓶颈」。

![图 1. 五种全局序列的状态与代价：读法——左侧四条是「取号要去问别人」（文件、数据库、ZooKeeper、中心服务），右侧是「本地算」（时间戳、雪花）；越靠左越容易成为串行点，越靠右越依赖时钟或机器号不冲突](./img/mycat-sequence.svg)

## Why It Matters More Than It Looks

序列与分片算法的冲突点很具体：**分片键若用全局序列**，那么每条 insert 都要先取号再算路由——取号成了所有写请求的共同前置步骤，它的 QPS 上限就是整个集群的写上限。反之若分片键用业务键（用户 ID、订单归属），序列只服务主键唯一性，压力会小一个量级。

所以第一个设计判断不是「选哪种序列」，而是「序列要不要压在写路径上」。

## The Five Families

### 本地文件

状态落在 `sequence_conf.properties`（分表名配置 `CURRENT_VALUE` 与 `STEP`），启动时读入内存，按段（step）递增，到段尾回写文件。

- 优点：零外部依赖，取号纯内存，最快。
- 致命边界：**多实例部署时各算各的段**，必然撞号。只能用于单实例 MyCAT，或每个实例配置互不相交的初始值。

### 数据库

状态落在 MyCAT 自己库里的 `MYCAT_SEQUENCE` 表（列形如 `name / current_value / increment`），配套存储过程 `mycat_seq_nextval` / `mycat_seq_setval` / `mycat_seq_currval`。

- 工作机制：一次取一批（步长为 `increment`）进内存，用完再取，因此**取号不落到每条 insert 上**，只落到每 `increment` 条一次。
- 优点：多实例天然协调（同一张表就是协调者），可以人工 `setval` 修正。
- 边界：这个库本身成了单点与串行点；`increment` 配小会在高并发下频繁回源，配大则重启后浪费大量号段（主键出现稀疏跳号是正常现象，不是 bug）。

### 时间戳

用一条 `64` 位的紧凑结构把时间、实例与自增拼起来，取号在本地完成，不访问任何外部状态。

- 优点：无中心、无网络往返；同一毫秒内的自增位保证不撞号。
- 边界：时间的两个病变——**时钟回拨**会撞号，**实例位重复**也会撞号。部署时必须保证每实例的机器号唯一，且机器时间用 NTP 只做平滑校正。

### ZooKeeper

把号段协调交给 ZooKeeper（顺序节点或持久节点持有当前值），各实例向 ZK 申请一段。

- 优点：多实例协调且比数据库轻，ZK 本身有 quorum。
- 边界：把 ZK 拉进了写路径的关键链路，ZK 抖动直接变成写失败；段取小则频繁访问 ZK。

### 雪花（Snowflake）

本地生成 `64` 位 ID：高位时间戳 + 机器号 + 序列号。与「时间戳」族同源，区别在位的分配与配置方式（机器号通常由配置或 IP 推导，而非服务端分配）。

- 优点：纯本地、单机每毫秒可产数千个。
- 边界：与时间戳族相同——依赖时钟单调与机器号唯一；容器化部署下「IP 推导机器号」极易重复，这是上 K8s 后最常见的一类撞号。

## Choosing: A Decision Table

| 部署形态 | 推荐 | 不要用 |
| :--- | :--- | :--- |
| 单实例 MyCAT | 本地文件（最快）或数据库 | — |
| 多实例、无额外中间件 | 数据库方式，`increment` 取 500~1000 | 本地文件 |
| 多实例、已有稳定 ZK | ZK 方式，段取大 | 每实例手配初始值 |
| 写入极高、可接受单调时钟约束 | 时间戳 / 雪花，务必固定机器号 | 依赖 IP 推导 |
| 序列压在分片键上 | 重新设计分片键 | 任何中心化序列 |

## Operational Signatures

| 表象 | 序列侧根因 | 先看什么 |
| :--- | :--- | :--- |
| 主键跳号、号段稀疏 | 段取大 + 重启 | `increment` 与重启次数，这是正常代价 |
| 多实例偶发主键冲突 | 本地文件方式或机器号重复 | 各实例配置文件、机器号来源 |
| 写 QPS 上不去、`MYCAT_SEQUENCE` 上锁等待 | 数据库方式段太小 | `increment`、回源频率 |
| 突发写失败并伴随 ZK 告警 | ZK 方式链路抖动 | ZK 会话、节点写入耗时 |
| 时间戳方式偶发撞号 | 时钟回拨或机器号重复 | NTP 状态、机器号配置 |

## Links

- [MyCat](/docs/CS/DB/MyCat/MyCat.md)
- [Configuration](/docs/CS/DB/MyCat/Configuration.md)
- [Sharding_Rules](/docs/CS/DB/MyCat/Sharding_Rules.md)
- [Transactions](/docs/CS/DB/MyCat/Transactions.md)

## References

1. [MyCATApache/Mycat-Server](https://github.com/MyCATApache/Mycat-Server)
2. [MyCAT 官方网站](https://www.mycat.org.cn)
