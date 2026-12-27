# Data Encoding

> [!IMPORTANT]
> 本文以 SSDB **1.9.9** 为基线。

## Why Encoding Is the Core

LevelDB 只认两种东西：一串字节的 key，一串字节的 value，全部按字典序排列。SSDB 对外要提供 hash、zset、queue 三种集合，对内只有这一种结构，于是所有集合语义都得靠"把结构摊成多行键值 + 把行拼回结构"来实现。

这层编码不是内部实现细节，它直接决定了三件事：**范围查询能不能只扫一段、计数能不能 O(1) 拿到、单次写要动几行**。Redis 里 `ZADD` 是改一棵跳表，在这里是改三行；`ZRANGEBYSCORE` 在 Redis 里是沿跳表走，在这里是沿一段 key 区间扫。理解这一点，后面所有性能差异都不需要背。

## Type Prefix Map

第一字节是类型标记，选值不是随意的，而是按 ASCII 排好让"同族的索引键"挨在一起：

| 字节 | 常量 | 含义 | 值是什么 |
| :-- | :-- | :-- | :-- |
| `0x01` | `SYNCLOG` | binlog 序号键 | 一条 binlog 记录 |
| `H` | `HSIZE` | hash 长度 | 8 字节整数 |
| `Q` | `QSIZE` | 队列长度 | 8 字节整数 |
| `Z` | `ZSIZE` | zset 长度 | 8 字节整数 |
| `h` | `HASH` | hash 字段 | 字段值 |
| `k` | `KV` | 普通键值 | 值 |
| `q` | `QUEUE` | 队列元素 | 元素内容 |
| `s` | `ZSET` | zset 成员索引 | score（8 字节整数） |
| `z` | `ZSCORE` | zset 分数索引 | 空串 |

大写在前、小写在后，是 ASCII 的必然结果；`h` 到 `s` 这一段恰好覆盖了四类业务数据行，后来被复制模块当成"全量扫描区间"直接用——`MIN_PREFIX` 取 `h`、`MAX_PREFIX` 取 `s`，正好跳过所有长度计数与分数索引。

## Key Layouts

四种结构的行布局，字段宽度是设计的重点：

```text
KV      k | key
HASH    h | len(name) | name | '=' | field          → value
HSIZE   H | name                                    → uint64 长度
ZSET    s | len(name) | name | len(member) | member → uint64 score
ZSCORE  z | len(name) | name | sign | 8B score | '=' | member → ""
ZSIZE   Z | name                                    → uint64 长度
QUEUE   q | len(name) | name | 8B seq               → item
QSIZE   Q | name                                    → uint64 长度
```

![图 3. 四类结构的行布局：读法——每行第一字节是族名，方框宽度大致对应字节数，符号位单独占一格](./img/ssdb-encoding.svg)

三条规则贯穿其中：

- **名字前面带一字节长度**（`len(name)`），不是分隔符。这样名字里出现任何字节都不会歧义，代价是名字最长 255 字节——`SSDB_KEY_LEN_MAX` 就是这个数的来源。
- **`=` 当分隔符**，只在长度已知之后用来切分。
- **凡是写进 key 参与排序的序号与分数都是大端**，因为 LevelDB 按字节比较，大端才能让"字节序 = 数值序"；只作为值存放的计数则按本机字节序 `memcpy`。

## Score Encoding

zset 的分数是这套编码里最讲究的一处。它要同时满足两个条件：数值比较要等价于字节比较，且负数要排在正数前面。

做法是**符号位单独提出来当分隔符**：

```text
负数：'z' | len | name | '-' | BE(uint64(score))
非负：'z' | len | name | '=' | BE(uint64(score))
```

`'-'` 的 ASCII 是 0x2D，`'='` 是 0x3D，所以同一 name 下所有负数行天然排在正数行之前；组内按 8 字节大端比较，等价于按数值比较。这一步做完，`zrangebyscore` 就退化成"算两个边界 key，然后顺序扫"，不需要任何排序结构。

代价只有一条：**分数是 int64，不是 double**。源码里 score 一路走 `Bytes::Int64()`，Redis 里 `ZADD k 1.5 m` 在 SSDB 会变成 `1`。凡是拿小数分数当排序键的业务，迁过来必须先把分数缩放成整数。

## ZSet Dual Index

一个 zset 成员在库里占两行：

- `s|name|member → score`：按成员查分数，`zget` / `zset` 更新走这条；
- `z|name|score|member → ""`：按分数范围扫成员，`zrange` / `zscan` 走这条。

外加 `Z|name → 长度` 一行计数。于是 `ZADD` 的完整动作是：读旧分数、删旧分数索引行、写新成员行、写新分数索引行、必要时改计数——**一次写最多碰四行**。

`SSDBImpl::zset` 把这几步裹进 `Transaction`，最后一次性 `commit` 成单个 LevelDB `WriteBatch`。这个事务不是跨连接隔离，只是"别把半成品留在库里"的打包提交。它的边界很清楚：进程崩溃不会留下半行，但两个并发写 zset 之间没有互斥保护——好在写线程只有一个，这条恰好被挡住了。

## Queue Encoding

队列用"双指针 + 序号键"实现，没有额外的链表结构：

- 元素行：`q|name|8B seq → item`；
- 头指针与尾指针也存在元素空间里，用两个保留序号：`QFRONT_SEQ = 2`、`QBACK_SEQ = 3`，值是一个 8 字节的"下一个可用序号"；
- 长度单独存 `Q|name`。

`qpush_back` 读尾指针、加一、写元素、写新尾指针；`qpush_front` 反向做减法。序号是 uint64 且大端，减到 0 之后回绕成极大值，所以"向前长"的队列在字节序上仍然连续——这是用无符号回绕换掉了符号处理。

`qpop` 只改指针不动元素行，被弹出的元素在 compaction 时才真正消失。这也是为什么 `qsize` 与磁盘占用会对不上：**逻辑长度和物理行数本来就是两件事**。

## Range Scan Semantics

所有范围操作都是"构造起止 key + 顺序迭代"：

| 命令 | 做法 | 复杂度 |
| :-- | :-- | :-- |
| `scan` / `rscan` | `k` 前缀区间 | O(输出) |
| `hgetall` / `hscan` | `h|name|=` 前缀区间 | O(输出) |
| `zrange` / `zscan` | `z|name|` 前缀区间 + score 边界 | O(输出 + 定位) |
| `zrank` | 从区间头迭代到目标成员并计数 | O(成员序号)，可能极慢 |
| `zsum` / `zavg` | 全区间迭代累加 | O(成员数) |
| `hclear` / `zclear` / `qclear` | 扫一段、删一段、循环 | O(元素数)，期间可能有其他写入 |

`zrank` 是最典型的例子：Redis 里它是跳表的 O(log N)，这里只能顺着分数索引数过去。源码在注册命令时专门给它留了注释，说它可能极慢、要放到单独的读线程里跑——这正是"编码决定复杂度"的直接证据。

## Repair Paths

编码把一行拆成多行之后，就存在"行之间不一致"的可能：元素写进去了、计数没加上；分数索引删了、成员行还在。为此有三个专门的修复命令：

- `hfix`：按 `h|name|=` 区间重数一遍，把 `HSIZE` 改成真实值；
- `zfix`：同时校验成员索引与分数索引，双向补齐；
- `qfix`：按头尾指针重建 `Q` 计数。

它们都是"扫全量、重算、写回"，只在怀疑不一致时手动跑。日常不该出现不一致，因为写路径已经用 `Transaction` 把多行变更压在同一个 batch 里；真正会导致漂移的是**绕过命令层直接改库**（比如 `leveldb-import` 导入中断）以及**老版本的复制 bug**。

## Summary

- 第一字节定类型，长度前缀定边界，大端定顺序——三条约定了全部行布局。
- score 用"符号分隔符 + 8 字节大端整数"，换来范围查询零排序，代价是丢失小数精度。
- zset 一次写最多动四行，靠 `Transaction` 打包；队列用双指针 + 保留序号，弹出只改指针。
- 复杂度由编码决定：范围扫是 O(输出)，`zrank`、`zsum` 是 O(成员数)，`*clear` 是"边扫边删"。
