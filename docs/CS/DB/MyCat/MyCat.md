## Introduction

MyCAT 是一个**服务器端数据库代理中间件**：前端讲 MySQL 原生协议，对应用表现为一台普通的 MySQL 服务器；后端用 JDBC 连接真实的数据库集群，在中间完成分库分表路由、读写分离、结果归并。业务代码零侵入——应用连的是 MyCAT，不是 MySQL，这是它与 [ShardingSphere](/docs/CS/DB/Middleware/ShardingSphere.md) 这类客户端中间件的根本分野。

它有两条需要分开叙述的血脉：

- **MyCAT 1.x**：2013 年从阿里巴巴开源的 [Cobar](https://github.com/alibaba/cobar) 改良而来，发起人重构了网络模块（NIO）与 Buffer 内核，1.4 以后完全脱离 Cobar 内核独立演进。源码在 [MyCATApache/Mycat-Server](https://github.com/MyCATApache/Mycat-Server)，发行线基线 **1.6-RELEASE**（1.6.5 起支持 XA、1.6 起支持 ZooKeeper 协调与 PostgreSQL native 协议），仓库至今仍有零星修复（最后一次提交在 2025-10）。
- **MyCAT 2.x**：社区另起的重写版，源码在 [MyCATApache/Mycat2](https://github.com/MyCATApache/Mycat2)，当前发布线 **v1.22-release**。它换了一颗心脏——查询引擎基于 **Apache Calcite**（规则优化 + 代价优化），带独立的物理执行层、BKAJOIN、全局二级索引，配置从 XML 迁到 JSON。注意 README 明示**只支持 Java 8**，且自 2023.8 起改用 Apache License。

「同一个名字、两套代码」是理解 MyCAT 生态的第一道门槛：网上绝大多数教程（含官方站 mycat.org.cn 的入门文档）讲的是 1.6；看到 Calcite、datasource.json、8066 端口，说的是 MyCAT2。

本页是枢纽页：只放定位、架构总览、选型与最要紧的版本事实；配置细节、分片算法、SQL 路由、读写分离、事务、运维七个方向各有分册展开。分片本身的通用机制（为什么分、怎么分）见 [Shard](/docs/CS/DB/Concept/Shard.md)，本页不重述。

## Architecture

一次查询在 MyCAT 内部的旅程可以概括成五段，全程对客户端透明：

![图 1. MyCAT 的五段流水线：读法——自左上到右下是「前端协议 → SQL 解析 → Router → 并发下发到各 dataNode → 进程内归并」；Router 这一段决定分片命中（等值单分片、范围多分片、无条件广播）；归并全部发生在中间件内存里，因此中间件内存就是分布式查询的上限；右下角是 MyCAT1 与 MyCAT2 两套内核的分野](./img/mycat-pipeline.svg)

三个结构性事实：

- **后端不挑数据库**：前端协议只有一种，后端只要是 JDBC 可达即可——MySQL、Oracle、DB2、SQL Server、PostgreSQL（1.6 起有 native 协议）、MongoDB 都可作为存储节点。MyCAT2 进一步内置了 ClickHouse 后端数据源（仅 select/insert，无自增值返回）。
- **中间件不持有数据**：元数据、事务、持久化全部在后端 MySQL 集群，MyCAT 挂掉不丢数据，重启即恢复——这是它与 [TiDB](/docs/CS/DB/TiDB/TiDB.md)、[OceanBase](/docs/CS/DB/OceanBase/OceanBase.md) 这类 NewSQL 的本质区别，也是它扩容/缩容时数据要搬家的原因。
- **MyCAT1 与 MyCAT2 的执行内核不同**：1.x 的路由与归并逻辑内建于 `io.mycat.route` 与 `io.mycat.server`；2.x 把这部分交给 Calcite 的 rule+cost 优化器和自研物理执行引擎，还支持用自研 DSL 直接改写物理执行计划。跨库 join 的能力上限因此完全不同。

### From Cobar to MyCAT

2013 年，阿里开源的 Cobar 在社区使用中暴露出若干严重问题与使用限制，MyCAT 发起人做了第一代改良，MyCAT 由此诞生。它与 Cobar 的关系不是 fork 后打补丁，而是**彻底重构**：

- **网络层用 NIO 重写**，替换 Cobar 的阻塞式线程模型，Buffer 内核一并优化——这是「解决高并发」的根基。
- **增强了聚合、Join 等基本特性**：跨库两表 join、caltlet 多表 join、跨库分页都是这一层的产物。
- **兼容绝大多数数据库**：从 MySQL 专用代理扩展为通用数据库中间件（前端 MySQL 协议不变，后端 JDBC 通用）。
- **1.4 版本以后完全脱离 Cobar 内核**，此后叠加集群管理、自动扩容、智能优化等自有方向。

2015 年 5 月《Mycat 权威指南》电子版发布（社区编写，开源项目中少有的成体系文档），同年项目已有 16 位 Committer、超过 300 个采用项目——这是 MyCAT 影响力的顶点，此后重心逐渐转向 MyCAT2。

### The Five-Stage Pipeline

#### 1. Frontend Protocol

MyCAT 监听 8066 端口（管理口 9066），与客户端完成 MySQL 握手、认证（server.xml 里配置的逻辑用户）、命令解析。对客户端而言它只是一台 MySQL：`mysql -h mycat -P8066 -uroot` 直接可用，客户端不需要任何特殊驱动。1.6 起前端还支持 prepare 预编译指令（`COM_STMT_*`）、PostgreSQL native 协议（不只是 JDBC 后端）、IP 白名单 / SQL 黑名单 / 密码加密。

这一层有一个必须记住的限制：**1.6 不支持一个连接内多条语句**（multi-statement）。

#### 2. SQL Parsing

路由之前先解析。默认解析器是 **druidparser**（server.xml 的 `defaultSqlParser` 指定，基于 Druid 的 SQL 解析器），输出的是「这条 SQL 碰了哪些逻辑表、WHERE 里有哪些分片列、条件是什么形态」。解析结果直接决定路由的可能性：

- 分片列上出现**等值条件** → 精确路由，只打一个分片
- 分片列上出现**范围条件** → 可能路由到多个分片
- 分片列缺失或条件不可解析 → **全分片广播**

#### 3. Routing

Router 拿解析结果去查两样东西：schema.xml 里的逻辑表配置（dataNode、rule）和 rule.xml 里的分片算法。产出两部分决策——**节点集合**（哪些 dataNode 参与）与 **SQL 改写**（逻辑表名换物理表名、跨库 join 拆成多次单库查询、`LIMIT` 改写成各分片可执行的形式）。

改写逻辑按表类型分流：全局表（`type="global"`）在每个节点都有全量，直接下发任一节点；ER 子表跟着父表的分片列走；普通分片表按 rule 计算。

#### 4. Execution

每个参与节点对应一个后端 JDBC 连接（dataHost 的 maxCon/minCon 控制连接池）。多分片查询是**并发下发**的，不是串行；连接池按 dataHost 隔离，读写分离的调度见 [Read_Write_Split](/docs/CS/DB/MyCat/Read_Write_Split.md)。

#### 5. Result Merge

归并是 MyCAT 最容易被低估的一层：聚合函数在分片本地算完再合并（1.6 起用 Direct Memory 做聚合，缓解大结果集的内存压力）、跨分片 `ORDER BY` 走多路归并、跨库分页是「各分片取窗口 → 归并排序 → 截断」而不是全量拉回、`UNION` 与去重按集合语义归并。归并全部发生在 MyCAT 进程内——**中间件的内存就是分布式查询的内存上限**，这是分片数不能无限扩大的隐性约束。

### MyCAT1 与 MyCAT2：两套内核

「MyCAT」这个名字下有两套完全不同的执行内核，选型前必须分清：

| 维度 | MyCAT 1.x（Mycat-Server） | MyCAT 2.x（Mycat2） |
| :--- | :--- | :--- |
| 源码仓库 | MyCATApache/Mycat-Server | MyCATApache/Mycat2 |
| 查询引擎 | 自研路由 + 内建归并逻辑 | **Apache Calcite**（规则优化 + 代价优化） |
| 执行层 | 内建于 server 模块 | 独立物理执行引擎，支持自研 DSL 改写物理计划 |
| 配置形态 | XML（server / schema / rule 三件套） | JSON（datasource.json / user.json 等） |
| 运行环境 | Java（1.6-RELEASE 发行线） | **仅 Java 8**（README 明示） |
| License | Apache-2.0 | 2023.8 前 GPL，此后 Apache-2.0 |
| 跨库 join | 单库任意 join、跨库两表 join、caltlet 多表 | Calcite 优化器 + BKAJOIN、全局二级索引 |
| 后端 | JDBC 通用 + PostgreSQL native | JDBC 通用 + 内置 ClickHouse 数据源 |
| 集群能力 | ZooKeeper 协调主从切换（1.6） | 会话粘滞、Prometheus exporter、PHP-Admin |

两行代码级的提醒：MyCAT2 的仓库模块名直接暴露了架构——`calcite`、`router`、`executor`、`replica`、`datasource`、`migrate`、`seata`，分别对应查询引擎、路由、执行、副本管理、数据源、迁移与事务集成；看到 `seata` 模块就知道它把外部事务协调者当一等公民。MyCAT2 还声称「查询引擎可以脱离网络框架运行」，即引擎与协议层解耦，这是 1.x 没有的设计。

### 三条边界：MyCAT 不是什么

- **不是高可用组件自身**：故障切换依赖后端 MySQL 主从复制状态或 Galera 集群，MyCAT 只做检测与摘除（见 [Read_Write_Split](/docs/CS/DB/MyCat/Read_Write_Split.md)）。多实例部署时彼此不共享状态，前面通常还要 LVS / HAProxy 层。
- **不缓存数据**：1.x 有 ehcache 配置项，但默认不改变「每次查询都打后端」的形态；MyCAT2 显式提供了结果集缓存开关。
- **不做共识**：元数据、binlog、事务持久化全在后端。中间件重启的代价是连接重建，不是数据风险。

## Map of This Section

十个分册对应使用 MyCAT 时十类不同的问题（「它到底是什么形状」已并入上方 Architecture）：

- **[Configuration](/docs/CS/DB/MyCat/Configuration.md)**——「怎么把它配起来」。server.xml / schema.xml / rule.xml 三件套 + sequence + zkconf，含 rule.xml 出厂函数的完整清单与属性。几乎所有「为什么没分上片」的问题都收敛到这页。
- **[Sharding_Rules](/docs/CS/DB/MyCat/Sharding_Rules.md)**——「数据按什么散开」。18 个分片算法的语义与选型、1.675 之后 `PartitionByLong` 分布不兼容这条暗礁、ER 分片与全局表两种「让 join 不跨库」的手段。
- **[SQL_Routing](/docs/CS/DB/MyCat/SQL_Routing.md)**——「一条 SQL 会被拆成什么样」。单节点路由 vs 广播、跨库 join 的三档支持（单库任意 join / 跨库两表 / caltlet 多表）、聚合与跨库分页的归并语义、1.6 的能力禁区。
- **[Read_Write_Split](/docs/CS/DB/MyCat/Read_Write_Split.md)**——「读请求去了哪、主库挂了怎么办」。balance / writeType / switchType 三组枚举值、心跳检测原理、Galera 集群支持，以及 MyCAT2 的连接回收与会话粘滞。
- **[Result_Merge](/docs/CS/DB/MyCat/Result_Merge.md)**——「结果怎么合成一条」。流式与物化两条归并路径、跨分片 k 路归并的成本、`avg` 与 `count(distinct)` 为什么必须拆开重算、跨库 `LIMIT` 的 N 倍放大与游标翻页对策。
- **[Connections](/docs/CS/DB/MyCat/Connections.md)**——「两头连接各自怎么管」。前端 NIO 与 buffer 池参数、session 与连接的区别、dataHost 的 `maxCon/minCon` 预算、心跳与空闲检测两个后台线程、误切主的成因。
- **[Cross_Shard_Join](/docs/CS/DB/MyCat/Cross_Shard_Join.md)**——「join 会不会跨库」。ER 分片、全局表、同分片 join、ShareJoin hint、自定义 Catlet 五条路径的代价排序与排查顺序，以及「join 慢多数是路由问题」这条判据。
- **[Global_Sequence](/docs/CS/DB/MyCat/Global_Sequence.md)**——「主键从哪来」。本地文件 / 数据库 / 时间戳 / ZooKeeper / 雪花五族的状态位置与撞号边界，序列压在写路径上就成瓶颈的判断。
- **[Transactions](/docs/CS/DB/MyCat/Transactions.md)**——「一致性到什么程度」。弱 XA 与 XA（1.6.5 起）的语义边界、`next value for MYCATSEQ_GLOBAL` 全局序列、与 Seata 类外部事务协调者的分工。
- **[Operations](/docs/CS/DB/MyCat/Operations.md)**——「怎么部署、怎么排障、怎么撤」。1.6 与 2.0 两条安装路径、命令行与 Web 监控、1.6 已知要避开的功能清单、1.x 到 2.x 的迁移与「换掉 MyCAT」的路径。

## Applicable Scenarios

MyCAT 的甜点区可以一句话概括：**存储是现成的 MySQL 主从集群，业务已经撞上单库容量/写入上限，且接入方语言庞杂（Java 之外的客户端也要连）**。

适合：

- **多语言接入的分库分表**：PHP、C#、Go 客户端不可能装一个 JDBC jar，代理层是唯一对业务零侵入的方案。MyCAT2 甚至显式支持了 C# 客户端。
- **DBA 视角的统一入口**：对运维表现为一台 MySQL，权限、SQL 黑名单、慢查询、连接池都收在中间件一层管。
- **渐进式改造**：先用读写分离扛读流量，再逐步切分库表；schema.xml 里同一张表可以先只挂一个 dataNode。
- **异构后端聚合**：后端混布 MySQL + Oracle/DB2 的老系统，用一层 MySQL 协议面具统一 SQL 入口。

不适合：

- **追求极限延迟的 OLTP**：多一跳网络 + 一次结果归并，事务语义还降级，换来的是架构上的便利而不是性能。
- **强一致分布式事务是硬需求**：弱 XA 是尽力而为，XA 只是两阶段提交的最低保障；真需要 Serializable 跨分片事务，应该看 NewSQL。
- **SQL 极其灵活多变的场景**：路由依赖分片键，不带分片键的即席查询会退化成全分片广播，中间件只会放大这个问题。
- **Java 单体且愿意引 jar**：同代数下 [ShardingSphere](/docs/CS/DB/Middleware/ShardingSphere.md)-JDBC 少一跳，能力还更全。

| 条件 | 选择 |
| :--- | :--- |
| 多语言客户端、要求零侵入 | MyCAT 代理层 |
| Java 技术栈、要极致性能与更全特性 | ShardingSphere-JDBC |
| 跨分片复杂 join、要 Calcite 级优化 | MyCAT2 / ShardingSphere-Proxy |
| 数据量大但查询模式固定、能改 SQL | 应用层分片 + Shard 机制 |

## Facts Worth Pinning Down

最容易被版本与默认值坑到的几条，完整清单散布在各分册：

1. **`PartitionByLong` 在 1.675 之后数据分布与之前不兼容**：2020-01-01 合入的 PR 优化了该算法的均衡性，同一个分片列在 1.675 前后会落到不同分片。升级跨越这个点时，等于一次数据重分布。
2. **1.6 不支持一个连接里多条语句**（multi-statement），且官方 README 明确点名三个要避开的功能：批处理插入、多语句、堆外合并。
3. **XA 事务 1.6.5 才有**；更早的版本只有「弱 XA」——一阶段提交 + 异常时人工/应用补偿。看到「MyCAT 支持分布式事务」的旧文，先问版本。
4. **ZooKeeper 协调（主从切换、zk 序列、配置 zk 化）是 1.6 的特性**，不是 1.5 及更早的默认能力。
5. **MyCAT2 只支持 Java 8**（README 原文 "Currently, only mycat2 is supported on java8"），且 License 在 2023.8 从 GPL 换成了 Apache。
6. **全局序列号的 SQL 写法是 `next value for MYCATSEQ_GLOBAL`**，不是 MySQL 8 的 `AUTO_INCREMENT` 语义，ORM 默认主键策略直接接不上。
7. **默认 SQL 解析器是 `druidparser`**（server.xml `defaultSqlParser`），基于 Druid；解析失败的行为与 MySQL 原生解析器并不总是一致。
8. **MyCAT 是中间件不是数据库**：它不解决共识、不复制数据、故障切换依赖后端 MySQL 主从（或 Galera）自身，MyCAT 集群自身不共享状态。

## Links

- [Shard](/docs/CS/DB/Concept/Shard.md)
- [ShardingSphere](/docs/CS/DB/Middleware/ShardingSphere.md)
- [TDDL](/docs/CS/DB/Middleware/TDDL.md)
- [DB](/docs/CS/DB/DB.md)
- [MySQL](/docs/CS/DB/MySQL/MySQL.md)

## References

1. [MyCAT 官方网站](https://www.mycat.org.cn)
2. [MyCATApache/Mycat-Server（MyCAT1 源码）](https://github.com/MyCATApache/Mycat-Server)
3. [MyCATApache/Mycat2（MyCAT2 源码）](https://github.com/MyCATApache/Mycat2)
4. [Mycat-Server: src/main/resources/rule.xml（出厂分片规则）](https://github.com/MyCATApache/Mycat-Server/blob/master/src/main/resources/rule.xml)
5. [MyCAT 教程与案例](https://mycat.org.cn/docs/tutorial)
