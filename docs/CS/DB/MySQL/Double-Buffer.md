## Introduction

| 项 | 值 |
| :--- | :--- |
| 正文默认版本 | MySQL 9.7.x LTS（最新 9.7.3） |
| 源码锚点 | tag `mysql-9.7.2`，实现位于 `storage/innobase/buf/buf0dblwr.cc`，声明在 `include/buf0dblwr.h` |
| 次要兼容目标 | 8.4.x LTS |
| 旧版本结论 | 8.0.20 之前双写区在系统表空间内，相关结论标为"旧" |

双写缓冲（doublewrite buffer）常被误解成"把数据写两遍防丢"。它真正防的只有一件事：**16KB 的页只写了一部分就断电**——页被撕裂（torn page）。丢了已提交事务由 redo 负责，而撕裂的页连 redo 都用不了，因为重放要求页处在一个一致的基线上。

一句话概括它的做法：刷脏之前，先把整页抄一份到一块**顺序写、成批落盘**的区域；抄本落稳了，才去写它在表空间里的真实位置。出问题时，用抄本把页修回一致状态，再让 redo 接着重放。

## Mental Model

<div style="text-align: center;">

![图 1. 双写缓冲的落盘路径与两条恢复分支：读法是从 buffer pool 的脏页出发，先落到 doublewrite buffer 再写回原位；崩溃后先扫 doublewrite 判断哪些页是完整副本，再决定重放还是丢弃](img/mysql-doublewrite.svg)

</div>

<p style="text-align: center;">图 1. 上排是刷脏的三步：脏页 → 双写副本（批量、一次 fsync）→ 表空间原位；下排是断电后的两条分支，决定这份副本是被用来修页，还是被丢弃。</p>

三条推论决定了它的全部行为：

1. **它保护的是"页的完整性"，不是"事务的持久性"**。两者由不同机制负责：完整性靠双写，持久性靠 redo + binlog。所以"我开了双写，怎么还丢数据"和"我关了双写，事务怎么没丢"都是问错了对象。
2. **代价不是两倍 IO**。副本是攒够一批顺序写的，一次 `fsync` 覆盖整批；真正多出来的是"一次额外的顺序写 + 一次等待"。
3. **它是页级机制，与表、与事务无关**。所以它无法代替备份，也无法只在某张表上开启。

## Why Torn Pages Happen

一次页写入并不原子。磁盘能保证的原子单位是**扇区**（传统 512 字节，现代 4K 盘为 4096 字节），而 InnoDB 的页默认 16KB——正好是 4 个 4K 扇区：

| 时刻 | 页在磁盘上的状态 |
| :-- | :-- |
| 写入前 | 4 个扇区都是旧内容，checksum 与 LSN 自洽 |
| 写到一半断电 | 前 2 个扇区是新内容、后 2 个是旧内容 |
| 重启后读这个页 | checksum 失败，或 LSN 与 redo 期望的不一致——**这页既不是旧版本也不是新版本** |

此时 redo 帮不上忙：InnoDB 的 redo 是"页内物理"日志，它记的是"某页某偏移处改成了什么"，前提是这个页处于该条日志所对应的状态。半新半旧的页不满足这个前提，重放只会把错误固化。传统文件系统与块设备都不保证整页原子写，双写就是补这一层。

## Write Path

刷脏的完整顺序（与图 1 上排对应）：

| 步骤 | 做什么 | 关键点 |
| :-- | :-- | :-- |
| ① 选页 | page cleaner 从 flush list 或 LRU list 挑出待刷的脏页 | 两条链各自对应一个双写文件 |
| ② 成批 | 脏页攒进批缓冲，凑够一批再发 | `innodb_doublewrite_pages`、`innodb_doublewrite_batch_size` 控制 |
| ③ 写副本 | 整批**顺序**写入双写文件，随后一次 `fsync` | 顺序写 + 单次 fsync 是其开销可控的原因 |
| ④ 写原位 | 副本落稳后，才把每页写到表空间的真实位置 | 这一步可以是离散写，也可以走 `O_DIRECT` |
| ⑤ 释放槽位 | 原位写完，双写区里的槽位可被后续页复用 | 双写区是环形使用的，不是无限增长 |

第 ③ 步的顺序性很关键：它把"随机写 N 个页"变成"顺序写 N 个页 + 随机写 N 个页"，最坏情况下多出的只是一段连续写。

## Recovery

崩溃发生在 ③ 与 ④ 之间，恢复就要判断"副本可不可用"。整个恢复的顺序是**先修页、再重放 redo**，不能颠倒：

| 情形 | 判断 | 动作 |
| :-- | :-- | :-- |
| 副本页校验通过、页号与 LSN 对得上 | 副本是完整的 | 用它覆盖表空间里的目标页，页回到一致状态 |
| 副本页校验失败 | 副本自己也只写了一半 | 丢弃这份副本；目标页若本身完好就继续，否则只能靠备份 |
| 副本有效但目标页已更新（LSN 不落后） | 原位写已经完成 | 副本无用，直接跳过 |

这也解释了一句常见的经验：**双写能救的是"页写了一半"，救不了"页写完了但数据错了"**。后者属于逻辑错误或硬件静默损坏，要靠 checksum 校验与备份发现。

## Configuration

| 参数 | 9.7 默认 | 作用 |
| :-- | :-- | :-- |
| `innodb_doublewrite` | `ON` | 总开关；另有 `DETECT_ONLY` / `DETECT_AND_RECOVER`（8.0.30 起） |
| `innodb_doublewrite_dir` | 空（数据目录） | 双写文件存放目录，8.0.20 起可独立指定 |
| `innodb_doublewrite_files` | 2 | 每个 buffer pool 实例的文件数（范围 1–256）：一条给 flush list，一条给 LRU list |
| `innodb_doublewrite_pages` | 128 | 每个线程一批最多多少页（范围 1–512） |
| `innodb_doublewrite_batch_size` | 0 | 一批写入多少页；0 表示由 InnoDB 自动决定（范围 0–256） |

两个新取值值得记住：

- **`DETECT_ONLY`**：副本照写，但崩溃恢复时**不拿它修页**，只用来统计"有多少页会被撕裂"。用途是评估"在特定硬件上关掉双写到底有多危险"，不适合生产长期运行。
- **`DETECT_AND_RECOVER`**：显式的"正常模式"，与 `ON` 行为一致。

文件命名里带着页大小（例如 `#ib_16384_0.dblwr`），这与 `innodb_page_size` 在实例初始化时定死是同一件事：页大小变了，双写文件必须重建。8.0.20 之前这些页躺在系统表空间 `ibdata1` 里，所以那之前的"ibdata1 为什么这么大"往往能追到双写区。

## Cost and When to Turn It Off

开销由两部分构成：一次额外的顺序写（带宽）与一次 `fsync`（延迟）。批量越大，摊到每页的固定成本越低；`innodb_flush_method=O_DIRECT_NO_FSYNC` 时不再额外调用 `fsync`，代价主要落在带宽上。

只在两类场景考虑关闭：

| 场景 | 做法 |
| :-- | :-- |
| 大批量导入、可重跑 | 导入期间 `innodb_doublewrite=OFF` 提升吞吐，导入完成后立刻打开，并主动做一次 checkpoint 让数据落到新基线 |
| 评估硬件 | 用 `DETECT_ONLY` 采集撕裂页计数，而不是真的关掉 |

`innodb_doublewrite=OFF` 的风险不是"性能换可靠"这么笼统：一旦在刷脏过程中断电，受损的页无法用 redo 修复，只能从备份恢复——**用整库恢复时间换导入时间**，多数生产环境并不划算。

## Source Notes

9.7 的实现集中在 `storage/innobase/buf/buf0dblwr.cc`，整体在 `namespace dblwr` 里，对外只暴露几个入口：

| 名字 | 职责 |
| :-- | :-- |
| `dblwr::open()` | 启动时按配置创建/打开双写文件，按 buffer pool 实例分配 |
| `dblwr::write()` | 刷脏路径调用：把页放进批缓冲，凑批后顺序写出 |
| `dblwr::flush()` | 等待当前批次落盘，返回后才允许写原位 |
| `dblwr::recv::init()` | 恢复阶段初始化，读取双写文件元信息 |
| `dblwr::recv::load()` | 把双写文件里的页读进内存，逐页校验 |
| `dblwr::recv::find_deferred_pages()` | 与数据文件比对，挑出"副本有效且目标页落后"的页 |
| `dblwr::recv::recover()` | 用这些页覆盖目标页，之后才进入 redo 重放 |

每个双写页自带四项元数据：表空间 id、页号、LSN、checksum。恢复时正是靠这四项判断"这份副本是不是这一页、是不是比目标页新、有没有写完整"——三项里任一不成立，副本就被丢弃。

## Links

- [InnoDB 存储引擎](/docs/CS/DB/MySQL/InnoDB.md)
- [Buffer Pool](/docs/CS/DB/MySQL/memory.md)
- [Redo Log](/docs/CS/DB/MySQL/redolog.md)
- [Tablespace](/docs/CS/DB/MySQL/tablespace.md)
- [Binlog](/docs/CS/DB/MySQL/binlog.md)
- [MySQL](/docs/CS/DB/MySQL/MySQL.md)

## References

1. [MySQL 9.7 Reference Manual: The InnoDB Doublewrite Buffer](https://dev.mysql.com/doc/refman/9.7/en/innodb-doublewrite-buffer.html)
2. [MySQL 8.4 Reference Manual: The InnoDB Doublewrite Buffer](https://dev.mysql.com/doc/refman/8.4/en/innodb-doublewrite-buffer.html)
3. [MySQL 9.7 Reference Manual: InnoDB Parameters](https://dev.mysql.com/doc/refman/9.7/en/innodb-parameters.html)
