## Introduction

字符集（charset）管「这些字节怎么解释成一个字符」，排序规则（collation）管「两个字符串算不算相等、谁在前」。两件事在不同层：字符集是存储与传输的编码，排序规则是比较与索引的语义。

线上两类顽症几乎都出在这两层：**乱码**是编码环断了，**索引失效 + 唯一键莫名冲突**是排序规则错配。

| 项 | 值 |
| :--- | :--- |
| 正文默认版本 | MySQL 9.7.x LTS（最新 9.7.3，2026-08-18） |
| 源码核实基线 | tag `mysql-9.7.2`（`strings/ctype-utf8.cc`、`sql/item.cc` 的 collation 聚合规则） |
| 次要兼容目标 | 8.4.x LTS |
| 已停止支持 | 8.0（EOL 2026-04-30）、5.7（EOL 2023-10）；5.7 的默认 `latin1` / `utf8mb4_general_ci` 属历史事实 |
| 核实日期 | 2026-10-08 |

## Mental Model

![图 1. 上半是字符从应用到磁盘经过的四处字符集（client、connection、results、列本身），中间列 collation 决定的四件事（比较、唯一性、排序、索引可用性），下半是三档常用排序规则的差别与两条读法。](img/mysql-charset-layer.svg)

读法：**字符集看链路是否一致，排序规则看两侧是否相同**。这两句分别对应乱码与索引失效两个症状，排查时先分清是哪一类，不要混着调。

8.0 起服务端的默认值已经是 `utf8mb4` / `utf8mb4_0900_ai_ci`（源码里字符集名由 CMake 的 `MYSQL_DEFAULT_CHARSET_NAME` 注入）。「默认 `latin1`」是 5.5/5.6 的事实，照抄旧资料会直接写错。

## Charset Versus Collation

| 层 | 变量 / 属性 | 作用 |
| :--- | :-- | :-- |
| 传输 | `character_set_client` | 服务端按这个编码解释客户端发来的字节 |
| 传输 | `character_set_connection` | 语句在服务端内部以这个编码参与运算 |
| 传输 | `character_set_results` | 结果集回给客户端时按这个编码 |
| 存储 | 列 / 表 / 库的 `CHARACTER SET` | 落盘时的实际编码，在建表时定下 |
| 比较 | 列 / 表达式 / 连接的 `COLLATION` | 是否区分大小写、重音，以及前后空格的语义 |

`SET NAMES utf8mb4` 一次改前三行，**不动存储**。所以「执行了 `SET NAMES` 仍然乱码」只有两种可能：要么列本身存的不是 utf8mb4（历史数据转换错了），要么客户端驱动自己又覆写了一次连接编码（JDBC 的 `characterEncoding`、Go 驱动的 `charset` 参数都会）。

## Collations in Practice

| 排序规则 | 大小写 | 重音 | 空格语义 | 用途 |
| :--- | :-- | :-- | :-- | :-- |
| `utf8mb4_0900_ai_ci` | 不敏感 | 不敏感 | NO PAD | 8.0 起的服务端默认，绝大多数业务表用它 |
| `utf8mb4_0900_as_cs` | 敏感 | 敏感 | NO PAD | 需要区分 `a`/`A`、`e`/`é` 时 |
| `utf8mb4_0900_bin` | 按码点 | 按码点 | NO PAD | 只想要稳定码点序，不要语言学排序 |
| `utf8mb4_bin` | 按码点 | 按码点 | PAD SPACE | 8.0 之前建的表里常见 |
| `utf8mb4_general_ci` | 不敏感 | 不敏感 | PAD SPACE | 5.7 时代的默认，旧库存量 |
| `utf8mb4_unicode_ci` | 不敏感 | 不敏感 | PAD SPACE | 基于更早的 UCA 版本，结果与 0900 有差异 |

`0900` 指的是基于 Unicode 9.0.0 的 UCA 实现；它是**唯一一档 NO PAD** 的主力。PAD SPACE 与 NO PAD 的差别会改变查询结果——在 PAD SPACE 下 `'a' = 'a '`，在 NO PAD 下不相等；这条在 [Data Types](/docs/CS/DB/MySQL/Type.md) 里从 `CHAR` 尾部空格的角度也讲过。

`_ci` / `_cs` / `_ai` / `_as` / `_bin` 是后缀语义：`ci`=case insensitive、`cs`=case sensitive、`ai`=accent insensitive、`as`=accent sensitive、`bin`=逐码点比较。选错后缀的直接后果是 **唯一索引放过本来重复的值**（`_ci` 下 `'A'` 与 `'a'` 撞车），或者反过来把应该并存的记录判成重复。

## How Comparison Works

排序规则不是「比较时的开关」，它是一层**换算**：先把值转成权重串（weight string），再逐字节比较权重。

![图 2. 上半是比较链（原值 → 按 collation 展开的权重串 → 逐字节 memcmp → 相等或大小），中间列出唯一键、区间查找、前缀 LIKE、排序四个都建立在权重之上的行为，下半说明改 collation 为什么等于重建索引。](img/mysql-collation-weight.svg)

读法：**collation 是索引的一部分，不是查询时的选项**。它决定了索引能回答哪些问题，也决定了改它的代价。

| 行为 | 权重如何参与 |
| :--- | :-- |
| 相等 | 权重相等即相等；`_ci` 下 `'A'` 与 `'a'` 权重相同 |
| 唯一键 | 唯一性判断用权重，所以 `_ci` 会把 `'A'`/`'a'` 判成重复 |
| 区间查找 | 边界值先转权重，再在索引里按权重序走范围 |
| 前缀 `LIKE 'A%'` | 可走范围；`_ci` 下 `'abc'` 也会被命中 |
| `ORDER BY` | 权重序，既不是拼音序，也不是码点序 |

两个常被混淆的点：

- **`_bin` 也走权重**，只是权重恰好等于码点；真正逐字节 `memcmp` 的是 `binary` 字符集，不是 `utf8mb4_bin`。
- **权重可能比原串更长**：一个字符可以展开成多个权重单元（expansion）。所以索引长度限制按「字符数 × 该字符集最大字节数」算，而不是按权重长度算。

## Collation Coercion

一个比较表达式里出现多个 collation 时，服务端按固定优先级聚合出一个：

1. 显式 `COLLATE` 子句优先级最高；
2. 两个列取各自 collation，相同则沿用，**不同则报 `Illegal mix of collations`**；
3. 列与字面量比较，取列的 collation；
4. 列与系统函数结果比较，取函数结果的 collation；
5. 都没线索时回落到连接的 `collation_connection`。

实际影响最大的是第 1 条与第 3 条：

| 写法 | 结果 |
| :--- | :-- |
| `WHERE c = 'abc'` | `'abc'` 取列的 collation，索引可用 |
| `WHERE c = 'abc' COLLATE utf8mb4_bin` | 比较发生在常量侧的新 collation 上，**索引失效** |
| `WHERE CONVERT(c USING utf8mb4) = 'abc'` | 列被函数包裹，索引失效 |
| `t1 JOIN t2 ON t1.c = t2.c`（两表 collation 不同） | 一侧隐式转换，索引失效；小表侧还有救，大表侧等于全扫 |
| `t1 JOIN t2 ON t1.c = t2.c COLLATE utf8mb4_0900_ai_ci` | 显式对齐，转换退化为无操作 |

判断标准只有一句：**转换落在索引列一侧就失效，落在常量侧通常无害**。这条在 [Optimization](/docs/CS/DB/MySQL/Optimization.md) 的索引失效一节里是同一件事的查询视角。

## Storage Consequences

字符集是**变长字节**的，这带来三处硬限制：

| 限制 | 数值 | 后果 |
| :--- | :-- | :-- |
| 单字符最大字节数 | `latin1` 1、`utf8mb3` 3、`gbk` 2、`utf8mb4`/`utf16`/`utf32` 4 | 决定了 `VARCHAR(M)` 的字节预算 |
| 单行上限 | 65535 字节（所有列共享） | `utf8mb4` 下 `VARCHAR(16383)` 就是理论上限，实际还要扣其它列 |
| InnoDB 单列索引上限 | 3072 字节（16K page、DYNAMIC 行格式） | `utf8mb4` 下最长索引前缀 **768 字符** |

第三行解释了一个历史遗留写法：`KEY idx(name(191))` 是 utf8mb4 在 767 字节上限时代的产物（191×4≈764）。8.0 起默认行格式是 DYNAMIC、上限提到 3072 字节，191 已经没有技术必要；仍在用它，多是为了兼容旧版本或控制索引体积。

另外两处容易忽略的连带影响：

- **`utf8` 是 `utf8mb3` 的别名**，每字符最多 3 字节，装不下 emoji 与部分生僻字。建表写 `CHARSET=utf8` 在 9.x 仍然能用，但语义是「阉割版 utf8」。
- **改 collation 等于重建索引**：权重序变了，索引里的键序必须重排，所以 `ALTER TABLE ... MODIFY col ... COLLATE ...` 不能只改元数据。
- **迁移前后 `ORDER BY` 结果会变**：`utf8mb4_general_ci` 与 `utf8mb4_0900_ai_ci` 基于不同版本的 UCA，部分字符的相对顺序不同；迁移后要复核分页、去重与排行榜一类依赖排序的查询。
- **`ALTER TABLE ... CONVERT TO CHARACTER SET utf8mb4` 会重写整张表**，并把未显式指定 collation 的列一并换成新字符集的默认 collation。它同时可能放大列宽（latin1 的 `VARCHAR(255)` 换算成 utf8mb4 后每字符 4 字节），大表要按 Online DDL 的窗口规划，见 [Optimization](/docs/CS/DB/MySQL/Optimization.md)。

## Diagnosing

| pragma | 看什么 |
| :--- | :-- |
| `SHOW VARIABLES LIKE 'character\_set\_%'` | 四个 session 级字符集变量 |
| `SHOW VARIABLES LIKE 'collation\_%'` | 连接与服务的默认 collation |
| `SHOW CREATE TABLE t` | 列的真实 charset / collation（唯一可信来源） |
| `SHOW COLLATION WHERE Charset = 'utf8mb4'` | 该字符集下所有 collation |
| `SELECT COLLATION(c), CHARSET(c)` | 某个表达式实际按什么比较 |

乱码的排查顺序固定为：**列的实际编码 → 三个 session 变量 → 驱动是否覆写**。反过来先调服务端默认值，通常只是把问题挪到了另一个连接上。

## Links

- [MySQL](/docs/CS/DB/MySQL/MySQL.md)
- [Data Types](/docs/CS/DB/MySQL/Type.md)
- [Index](/docs/CS/DB/MySQL/Index.md)
- [Optimization](/docs/CS/DB/MySQL/Optimization.md)
- [Database Standards](/docs/CS/DB/MySQL/Database_Standards.md)
- [Version Migration](/docs/CS/DB/MySQL/Version_Migration.md)

## References

1. [MySQL 9.7 Reference Manual: Character Sets and Collations](https://dev.mysql.com/doc/refman/9.7/en/charset.html)
2. [MySQL 9.7 Reference Manual: Specifying Character Sets and Collations](https://dev.mysql.com/doc/refman/9.7/en/charset-syntax.html)
3. [MySQL 9.7 Reference Manual: Collation Coercibility in Expressions](https://dev.mysql.com/doc/refman/9.7/en/charset-collation-coercibility.html)
4. [MySQL 9.7 Reference Manual: Limits on InnoDB Tables](https://dev.mysql.com/doc/refman/9.7/en/innodb-limits.html)
5. [MySQL 9.7 Reference Manual: Unicode Character Sets](https://dev.mysql.com/doc/refman/9.7/en/charset-unicode.html)
