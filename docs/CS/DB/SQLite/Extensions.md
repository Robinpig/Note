# Extensions

> [!IMPORTANT]
> 本文以 **SQLite 3.55.0** 为基线；模块的编译开关以 Configuration 一页为准。

## Introduction

SQLite 内核只有 B-tree、Pager、VDBE 三件东西，所有「像是数据库功能」的能力——全文检索、JSON、空间索引、空间统计、把 ZIP 当表读——都是**虚表模块**。理解这一点，就不会再把「SQLite 不支持 X」当成结论：先问模块有没有编进去。

判断顺序只有两步：`PRAGMA compile_options` 或 `SELECT capable('ENABLE_FTS5')` 看有没有；有则按普通表用，没有则改构建。

![图 8. 虚表与可选能力：读法——先确认模块有没有编进去，再谈它能不能用](./img/sqlite-extensions.svg)

## Virtual Table Interface

一个虚表模块实现一组回调，SQLite 在 prepare 与执行阶段分别调用它们：

| 回调 | 何时调用 | 作用 |
| :-- | :-- | :-- |
| `xCreate` / `xConnect` | 建表 / 每次连接打开 | 声明列与 schema |
| `xBestIndex` | 规划期 | 把可用约束翻译成「能用/不能用/代价」 |
| `xFilter` / `xNext` / `xEOF` | 执行期 | 定位起点与遍历 |
| `xColumn` / `xRowid` | 取列 | 按需取值 |
| `xUpdate` | 写语句 | 插入、更新、删除 |
| `xBegin` / `xSync` / `xCommit` / `xRollback` | 事务边界 | 让模块参与事务 |

**索引下推不是模块自己实现的**：`xBestIndex` 收到的是「WHERE 里有哪些列被约束、以什么操作符」，它返回「我能用其中哪几个、代价大概多少」，规划器据此决定全扫还是点查。写模块时最常见的错误是全部声明「不能用」，于是任何查询都退化成全表遍历。

3.55.0 修了一条相关隐患：**DDL 不再允许在 `sqlite3_prepare` 期间重入执行**（例如在虚表的 `xBestIndex` 回调里建表）。以前这种行为会进竞态，现在直接报错。

## Full-Text Search

FTS5 用的是倒排索引，不是 B-tree 上的 LIKE：建表时声明列，插入时切词并写入倒排，查询按 token 求交。

```sql
CREATE VIRTUAL TABLE mail USING fts5(subject, body, tokenize='unicode61');
INSERT INTO mail VALUES ('release', 'sqlite 3.55 released');
SELECT rowid, bm25(mail) AS rank FROM mail WHERE mail MATCH 'sqlite' ORDER BY rank;
```

三种表形态的差别决定了运维方式：

| 形态 | 存什么 | 代价 |
| :-- | :-- | :-- |
| 普通 FTS5 表 | 原文 + 倒排 | 存储翻倍，但能直接取列 |
| external content | 倒排 + 指向源表 rowid | 省空间，须用触发器同步 |
| contentless / contentless-delete | 只存倒排 | 不能取列、不能 UPDATE；3.55 起在其上开 `secure_delete` 直接报错 |

要点：

1. **rowid 是唯一句柄**：FTS5 表靠 rowid 与源表对应，源表没有稳定主键时同步会错位。
2. `bm25()` 越小越相关，排序要 `ORDER BY rank`（rank 是 bm25 的别名列）。
3. 中文默认切词不理想，实际项目多接 `simple` 分词器或自建 tokenizer。
4. 内容表与倒排的一致性要靠触发器或应用双写，SQLite 不代管。

## JSON

JSON 函数自 **3.38.0 起默认内置**，`SQLITE_ENABLE_JSON1` 已成 no-op；要省掉得 `-DSQLITE_OMIT_JSON`。

| 用途 | 函数 |
| :-- | :-- |
| 取值 | `json_extract`、`->`、`->>` |
| 构造 | `json_object`、`json_array`、`json_group_array` |
| 遍历 | `json_each`、`json_tree`（表值函数，可 JOIN） |
| 二进制 | `jsonb`、`jsonb_extract`、`jsonb_group_array` |

两个实践要点：

- **JSONB 是二进制表示**，解析一次即可反复取值，适合存进列后再查询；文本 JSON 每次都要重新解析。选列类型时优先 `BLOB` 存 jsonb。
- 想在 JSON 字段上建索引，只能建**表达式索引**：`CREATE INDEX i ON t(json_extract(doc,'$.id'))`，查询要写成同样的表达式才会命中。

3.55.0 的两处边界变化：超出 64 位有符号范围的整数字面量按最近的浮点值处理，不再报错；JSON5 允许 `Infinity` 这类关键字直接当对象键。

## R-Tree and Spatial

`rtree` / `rtree_i32` 提供多维矩形索引，最多 5 维；`geopoly` 在其上做多边形。用法是范围查询：

```sql
CREATE VIRTUAL TABLE demo_index USING rtree(id, minX, maxX, minY, maxY);
SELECT id FROM demo_index WHERE maxX >= ? AND minX <= ? AND maxY >= ? AND minY <= ?;
```

约束必须写成「列 与 常量」的方向，且四个边界都要给，否则退化成全扫。3.55.0 的 R-Tree 约束求值更精确，个别负载会有很小的性能下降——官方实测被其它优化抵消，但自己压测为准。

## Statistics and Archives

| 模块 | 提供什么 | 典型用法 |
| :-- | :-- | :-- |
| `dbstat` | 每页归属（表/索引/溢出/freelist） | 回答「空间被谁占了」 |
| `diskused` | 表与索引的占用汇总 | 3.54 起 CLI 的 `.diskused` 用它，取代 `sqlite3_analyzer` |
| `zip` / SQLAR | 把 ZIP、JAR、DOCX 当表读 | 排障时直接翻 Office 文档结构 |
| `generate_series` | 序列生成 | 造测试数据、枚举小表 |
| `pragma_*` 表值函数 | `pragma_table_info('t')` 等 | 可直接 WHERE、JOIN，比点命令好用 |

## Incremental BLOB I/O

大对象不该整个读进内存。`sqlite3_blob_open` 拿到句柄后可以按块 `read` / `write`：

```c
sqlite3_blob *b;
sqlite3_blob_open(db, "main", "files", "data", rowid, 0, &b);
sqlite3_blob_read(b, buf, 4096, offset);
sqlite3_blob_write(b, buf, 4096, offset);
sqlite3_blob_close(b);
```

三条约束必须记住：

1. **句柄持有读事务**，不关闭就一直挡着 VACUUM 与 checkpoint。
2. 只能读写**已存在的行**，长度不可变；要先 `zeroblob(N)` 占位再写。
3. `sqlite3_blob_reopen` 可以换 rowid 复用句柄，省去反复 open/close。

## Serialize and Deserialize

`sqlite3_serialize` 把整个库导出成一块内存（内存库与文件库都能导），`sqlite3_deserialize` 反向灌入。用途是「把库当 blob 传」：进程间传快照、把库塞进缓存、做单元测试的内存副本。

3.55.0 修了一个边界：读文件库过程中遇到 I/O 错误时 `sqlite3_serialize` 返回 NULL，而不是给出一块半成品。

## Session Extension

session 记录「本库发生了哪些变更」，产出 changeset / patchset，再 `apply` 到另一个库。它是同步与冲突检测的底座：

| 概念 | 含义 |
| :-- | :-- |
| changeset | 完整的行级变更，含旧值 |
| patchset | 只含新值的紧凑形式 |
| conflict handler | 应用裁决：跳过、替换、或自定义合并 |

比起「传整个文件」，changeset 的粒度是行，适合移动端与边缘设备的双向同步；冲突必须应用自己裁决，SQLite 只负责检出。

## Reading Path

| 想做的事 | 先看 |
| :-- | :-- |
| 写一个自己的虚表 | [C_API](/docs/CS/DB/SQLite/C_API.md) 的扩展点一节 + 本文的接口表 |
| 全文检索怎么同步 | 本文 FTS5 一节 |
| JSON 字段要建索引 | 本文 JSON 一节 + [Query_Planner](/docs/CS/DB/SQLite/Query_Planner.md) |
| 空间被谁占了 | 本文统计模块 + [Operations](/docs/CS/DB/SQLite/Operations.md) |
| 模块没编进去 | [Configuration](/docs/CS/DB/SQLite/Configuration.md) 的编译选项表 |

## Links

- [SQLite](/docs/CS/DB/SQLite/SQLite.md)
- [DataBases](/docs/CS/DB/DB.md)
- [C_API](/docs/CS/DB/SQLite/C_API.md)
- [Configuration](/docs/CS/DB/SQLite/Configuration.md)
- [Query_Planner](/docs/CS/DB/SQLite/Query_Planner.md)

## References

1. [Virtual Tables](https://sqlite.org/vtab.html)
2. [SQLite FTS5 Extension](https://sqlite.org/fts5.html)
3. [JSON Functions And Operators](https://sqlite.org/json1.html)
4. [The R-Tree Extension](https://sqlite.org/rtree.html)
5. [Incremental Blob I/O](https://sqlite.org/c3ref/blob_open.html)
6. [The Session Extension](https://sqlite.org/sessionintro.html)
