# C_API

> [!IMPORTANT]
> 本文以 **SQLite 3.55.0** 的 C 接口为基线。

## Introduction

SQLite 的 C 接口只有两个必须记住的事实：**对象只有连接与语句两种**，**错误码挂在连接上而不是语句上**。绝大多数「莫名失败」都能用这两条定位——先问哪个连接报的错，再问语句走到了哪一步。

![图 9. 句柄与语句的生命周期：读法——先看错误码挂在哪个句柄，再看语句走到哪一步](./img/sqlite-c-api.svg)

## Object Model

| 对象 | 生命周期 | 要点 |
| :-- | :-- | :-- |
| `sqlite3`（连接） | `sqlite3_open_v2` → `sqlite3_close_v2` | 持有页缓存、锁、schema、错误码；关闭前必须 finalize 所有语句 |
| `sqlite3_stmt`（语句） | `prepare_v2` → `finalize` | 一条编译后的 VDBE 程序 + 绑定值 + 游标位置 |
| `sqlite3_blob` | `blob_open` → `blob_close` | 增量读写大对象，持有读事务 |
| `sqlite3_backup` | `backup_init` → `backup_finish` | 在线备份 |

打开标志值得逐条过一遍，选错会带来「看起来能跑但很慢」的问题：

| 标志 | 作用 |
| :-- | :-- |
| `SQLITE_OPEN_READONLY` / `READWRITE` / `CREATE` | 访问模式，三者按需组合 |
| `SQLITE_OPEN_URI` | 启用 URI 文件名，可用 `?mode=ro`、`?cache=shared`、`?immutable=1` |
| `SQLITE_OPEN_FULLMUTEX` / `NOMUTEX` | 单连接串行化或不做内部互斥（线程模型见 [Configuration](/docs/CS/DB/SQLite/Configuration.md)） |
| `SQLITE_OPEN_MEMORY` | 纯内存库，不落盘 |

`immutable=1` 是常被忽略的一条：它告诉 SQLite「这个文件不会变」，于是跳过锁与变更检测，适合只读的发行版数据文件；用错在会被改的文件上，读到脏数据是自己的责任。

## Statement Lifecycle

五步是固定的，顺序错了就会得到「绑定没生效」或「读事务不释放」：

```c
sqlite3_stmt *st;
sqlite3_prepare_v2(db, "SELECT id, name FROM t WHERE id > ?", -1, &st, NULL);
sqlite3_bind_int(st, 1, 100);              // 参数序号从 1 开始
while (sqlite3_step(st) == SQLITE_ROW) {   // ROW 才有数据，DONE 表示结束
    int id = sqlite3_column_int(st, 0);
    const unsigned char *name = sqlite3_column_text(st, 1);
}
sqlite3_reset(st);                          // 回到起点，保留绑定
sqlite3_finalize(st);                       // 释放
```

细节清单：

1. **`prepare` 用 `_v2` 版本**：老接口在 schema 变化时不会自动重编译，会直接报 `SQLITE_SCHEMA`。
2. **参数序号从 1 开始**，列序号从 0 开始——这是最经典的一个偏一错误。
3. `sqlite3_column_text` 返回的指针**在下一次 step/reset 后失效**，需要保留就自己拷。
4. `step` 返回 `SQLITE_ROW`、`SQLITE_DONE`，以及错误码；只判 `!= DONE` 会把错误当数据行处理。
5. 循环里**只 reset 不 finalize** 是标准写法；`clear_bindings` 用于复用语句但换参数。
6. 拿 `last_insert_rowid` / `changes` 要在同一连接上、紧跟着执行完读取。

## Error Handling

| 接口 | 给什么 |
| :-- | :-- |
| `sqlite3_errcode` / `extended_errcode` | 主错误码与扩展码 |
| `sqlite3_errmsg` | 面向人的描述（当前连接最近一次错误） |
| `sqlite3_errstr` | 主错误码的通用描述（不依赖连接状态） |
| `sqlite3_get_autocommit` / `sqlite3_txn_state` | 事务是否还活着 |

扩展码是排查 `SQLITE_CONSTRAINT` 的关键：主码只告诉你「约束失败」，扩展码才说是 `UNIQUE`、`FOREIGNKEY`、`CHECK` 还是 `NOTNULL`。事务状态的差别见 [Transactions_and_Locking](/docs/CS/DB/SQLite/Transactions_and_Locking.md)：`COMMIT` 失败时事务可能还活着，也可能已被自动回滚，必须用 `txn_state` 判断而不是猜。

## Custom Functions

```c
sqlite3_create_function_v2(db, "shard_of", 1, SQLITE_UTF8 | SQLITE_DETERMINISTIC,
                           0, shard_of_impl, 0, 0, 0);
```

三个标志的语义直接决定性能与正确性：

- `SQLITE_DETERMINISTIC`：同参数同结果，允许规划器做常量折叠与表达式索引匹配。**不确定的函数标了它，会得到错的索引结果**。
- `SQLITE_INNOCUOUS`：不产生副作用，可在受限 schema 与触发器里使用。
- `SQLITE_DIRECTONLY`：只允许从顶层 SQL 调用，禁止在触发器/视图中使用——写文件的函数应当标它。

聚合函数走 `xStep` / `xFinal`（`xValue` 用于窗口），`sqlite3_result_*` 系列负责回填。3.54.0 起提供了 `sqlite3_result_str`；3.55.0 起 `authorizer` 也会被 `CREATE TABLE` 的 `DEFAULT` 子句中的函数触发——用授权回调做白名单时要考虑这条。

## Hooks

| 钩子 | 触发点 | 典型用途 |
| :-- | :-- | :-- |
| `commit_hook` / `rollback_hook` | 事务提交/回滚 | 失效缓存、发通知 |
| `update_hook` | 行级变更（含 rowid） | 增量同步、审计 |
| `preupdate_hook` | 变更前，带旧值 | 生成 changeset、冲突检测 |
| `authorizer` | 每条语句的准备期 | 权限控制、SQL 白名单 |
| `progress_handler` | 每 N 条 VDBE 指令 | 超时中断 |
| `trace_v2` | 每条 SQL 执行 | 慢日志、SQL 采样 |

`update_hook` 拿不到旧值，需要旧值就用 `preupdate_hook`；两者都只在**本连接**的写入上触发，别的连接写的变更不会通知你——这是「钩子做不了跨进程审计」的原因。

## Limits and Interrupt

```c
sqlite3_limit(db, SQLITE_LIMIT_LENGTH, 1 << 20);   // 单值/单行上限
sqlite3_progress_handler(db, 1000, on_progress, ctx);  // 每 1000 条指令回调
sqlite3_interrupt(db);                             // 从别的线程打断长查询
```

3.55.0 新增 `SQLITE_LIMIT_CTES`，并把 `SQLITE_LIMIT_EXPR_DEPTH` 扩到计入嵌套子查询与生成列链——两条都是给「不可信 SQL」上的闸。`sqlite3_interrupt` 是唯一可以从其它线程安全调用的接口之一，长查询必须配它。

## Threading and VFS

三档线程模型（single-thread / multi-thread / serialized）由编译期、`sqlite3_config`、打开标志逐级覆盖，**同一个连接与其派生对象不能被两个线程同时使用**（serialized 模式下由内部互斥兜住，但代价是串行）。

VFS 是文件层的可替换实现：注册一个 `sqlite3_vfs` 就能让 SQLite 跑在内存、加密文件、自定义介质上。实现 VFS 的最小面是 open/read/write/truncate/sync/close 加锁，改这一层比改上层便宜得多——这也是「SQLite 能进嵌入式设备」的工程基础。

## Common Mistakes

| 现象 | 原因是 |
| :-- | :-- |
| VACUUM 报「database is locked」 | 有语句没 reset/finalize，或 blob 句柄没关 |
| 绑定值不生效 | 参数序号从 0 开始写 |
| 约束错误看不出哪条 | 只读了主错误码，没读扩展码 |
| 自定义函数在索引里算错 | 不确定的函数标了 `DETERMINISTIC` |
| 钩子漏事件 | 变更来自别的连接，钩子只覆盖本连接 |
| 长查询卡死无法取消 | 没设 `progress_handler`，也没保存连接句柄去 interrupt |

## Links

- [SQLite](/docs/CS/DB/SQLite/SQLite.md)
- [DataBases](/docs/CS/DB/DB.md)
- [Extensions](/docs/CS/DB/SQLite/Extensions.md)
- [Transactions_and_Locking](/docs/CS/DB/SQLite/Transactions_and_Locking.md)
- [Configuration](/docs/CS/DB/SQLite/Configuration.md)

## References

1. [An Introduction To The SQLite C/C++ Interface](https://sqlite.org/cintro.html)
2. [C/C++ Interface Spec](https://sqlite.org/c3ref/intro.html)
3. [Application-Defined SQL Functions](https://sqlite.org/appfunc.html)
4. [The Virtual File System](https://sqlite.org/vfs.html)
5. [Run-Time Limit Categories](https://sqlite.org/c3ref/limit.html)
