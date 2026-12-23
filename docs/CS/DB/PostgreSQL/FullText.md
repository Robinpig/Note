## Introduction

PG 的全文检索（FTS）是三块拼起来的：**类型**（`tsvector` 存分词结果、`tsquery` 存查询表达式）、**索引**（GIN/GiST 对 `tsvector` 建倒排）、**排名**（`ts_rank`/`ts_rank_cd` 打分）。它不负责分词本身——分词由 `text search configuration` 指定的 parser 与 dictionary 完成，所以"中文搜不了"不是索引问题，是配置里没有能切中文的词典。

本文按"`tsvector` 里到底存了什么 → `tsquery` 的四种构造器 → 位置与短语为什么要花空间 → GIN 在这类键上做了什么 → 排名怎么算 → 中文为什么卡住"展开。`jsonb` 的路径查询是另一套（`jsonpath` + 两个 opclass），见 [JSONB](/docs/CS/DB/PostgreSQL/JSONB.md)。

| 项 | 值 |
| :--- | :--- |
| 版本基线 | PostgreSQL 18（实测镜像 18.6） |
| 源码基线 | `REL_18_STABLE` |
| 核实日期 | 2026-12-23 |

## tsvector Is Sorted Lexemes With Positions

`tsvector` 不是"原文的另一种存法"，而是"停用词删掉、词干化、按字典序排好、位置合并成列表"之后的结果：

```sql
SELECT to_tsvector('english', 'The Cats are running quickly, cats ran.');
```

```text
'cat':2,6 'quick':5 'ran':7 'run':4
```

四个细节全在这一行输出里：

| 现象 | 输出里的证据 | 机制 |
| :--- | :--- | :--- |
| 停用词被删，位置号不重排 | `quick` 的位置是 **5** 而不是 2 | 位置记录的是**原始 token 序号**，删词留下空洞 |
| 词干化 | `Cats`/`cats` → `cat`；`running` → `run` | dictionary 做的是规则归约 |
| 同词合并 | `cat:2,6` | 一个 lexeme 一条记录，位置列表跟在后面 |
| 按字典序排 | `cat` < `quick` < `ran` < `run` | lexeme 有序，便于合并与比对 |
| `ran` 没归到 `run` | `'ran':7` 独立存在 | 词干器是规则集，不是词典；不规则变形归不了 |

`length(tsvector)` 返回的是 **lexeme 个数**（上一句是 4），不是 token 数；`numnode(tsquery)` 返回查询树的节点数。这两个函数经常被拿来当"分词效果"的探针。

权重是 lexeme 上的附加标记，缺省为 `D`：

```sql
SELECT setweight(to_tsvector('english','postgres replication'), 'A');
```

```text
'postgr':1A 'replic':2A
```

`{D, C, B, A}` 对应 `{0.1, 0.2, 0.4, 1.0}` 这套默认权重，`ts_rank` 直接吃这套系数。常见用法是把标题 `setweight(...,'A')`、正文 `'B'`，再 `tsvector || tsvector` 合并成一列——这也是"预计算 + 生成列"的典型写法：

```sql
ALTER TABLE articles ADD COLUMN tsv tsvector
  GENERATED ALWAYS AS (to_tsvector('english', body)) STORED;
```

生成列由写入时计算，读时零成本；代价是每次更新 `body` 都要重新分词并重写 `tsv`（以及它的索引条目）。

## Four Ways to Build a tsquery

同一个查询意图，四种构造器给出完全不同的字符串，选错就会报错或漏结果：

| 构造器 | 输入 | 输出 | 适用 |
| :--- | :--- | :--- | :--- |
| `to_tsquery` | 手写完整语法 | `'run' & 'cat'` | 程序拼装，语法错误直接报错 |
| `plainto_tsquery` | 自然语言 | 词之间全部 `&` | 简单"全都要" |
| `phraseto_tsquery` | 自然语言 | 词之间 `<->` | 短语匹配 |
| `websearch_to_tsquery` | 搜索框语法 | 双引号成短语、`-` 成 `!`、`or` 成 `|` | 直接接用户输入，不报错 |

`websearch_to_tsquery` 是唯一"永不吃到语法错误"的入口，实测：

```sql
SELECT websearch_to_tsquery('english','"postgres replication" -mysql');
```

```text
'postgr' <-> 'replic' & !'mysql'
```

`numnode` = 6（三个词 + 两个操作符 + 一个短语节点）。注意双引号被翻成 `<->`，而 `<->` 是**依赖位置**的——没有位置信息这个查询无法求值。

距离操作符一共三个层级：

| 操作符 | 含义 |
| :--- | :--- |
| `&` / `\|` / `!` | 布尔与、或、非 |
| `<->` | 紧邻（距离 1） |
| `<N>` | 距离不超过 N |

位置信息决定了它们的真值。实测同一句话 `'The Cats are running quickly, cats ran.'`（`cat:2,6 quick:5 ran:7 run:4`）：

| 查询 | 结果 | 原因 |
| :--- | :--- | :--- |
| `run & cat` | `t` | 两个 lexeme 都存在 |
| `"running quickly"`（短语） | `t` | `run:4`、`quick:5` 相邻 |
| `cat <-> run` | `f` | `cat` 在 2 与 6，`run` 在 4；两个位置都不满足"紧邻其后" |

## What Positions Cost

位置不是免费的：每个 lexeme 后面挂一串位置与权重字节，`tsvector` 的体积随"词在文中的分散程度"增长。这也决定了 GIN 的一条索引条目能有多长。

但它换来了三件只有位置才能做的事：短语匹配、`<N>` 邻近、`ts_rank_cd` 的覆盖密度。如果只需要"包含某词"，用 `strip()` 去掉位置可以显著缩小 `tsvector`：

```sql
SELECT strip(to_tsvector('english','The Cats are running quickly, cats ran.'));
```

```text
'cat' 'quick' 'ran' 'run'
```

代价是此后 `phraseto_tsquery` 与 `<->` 全部失效——`strip` 是单向的决定。

## GIN on tsvector: Posting Lists

`tsvector` 的 GIN 索引键就是 lexeme，值是"包含该 lexeme 的 TID 列表"，和 `jsonb_ops` 的"路径键"不是一回事：前者是**词到行**的倒排，后者是**结构哈希到行**的指纹。

2 万行、每行一句的语料上（`tsv` 为生成列）：

| 对象 | 大小 |
| :--- | :--- |
| 堆表 | 4000 kB |
| `GIN (tsv)` | **1328 kB** |
| `GIN (body gin_trgm_ops)` | 2024 kB |

三种查询路径的代价对比（同一张表）：

| 查询 | 计划 | 执行时间 |
| :--- | :--- | :--- |
| `tsv @@ 'doc & 19999'`（1 行） | Bitmap Index Scan | **0.811 ms** |
| `tsv @@ 'doc & 19999'` 的规划耗时 | — | 5.961 ms |
| `tsv @@ 'postgres & replication'`（20000 行全中） | **Seq Scan** | 2.482 ms |
| `body ILIKE '%replication%'` | Seq Scan | 16.878 ms |
| `body ILIKE '%latency doc 19999%'` + trgm 索引 | Bitmap Index Scan（4 行候选，3 行被 recheck 丢） | 0.546 ms |

三个反直觉读数：

1. **全命中时规划器回退顺序扫描**。2 万行全匹配的 FTS 查询没有走 GIN，因为"取 2 万个 TID 再回堆"必然比顺序读一遍更贵。索引不是越多越好，是选择性越好越该用。
2. **规划比执行贵**。`websearch_to_tsquery` + jsonpath/tsquery 的规划要 5~20 ms，而真正取 1 行只要 0.2~0.8 ms。短查询、高频调用时，规划开销会盖过执行开销——预编译语句与固定 `tsquery` 常量能省下这部分。
3. **预计算 `tsvector` 让顺序扫描也变快**：`ILIKE '%...%'` 要逐行做子串匹配（16.878 ms），而 `tsv @@` 只比对排好序的 lexeme 列表（2.482 ms），6.8 倍差与索引无关。

短语查询（`tsv @@ 'doc <-> 19999'`）照样能走 GIN，但 recheck 更重：GIN 只能判断"这两个 lexeme 都在"，是否相邻必须回堆看位置（实测 Bitmap Heap Scan，1 行，0.205 ms）。

## trgm: The Substring Escape Hatch

`ILIKE '%...%'` 用不了 B-tree，但 `pg_trgm` 把文本切成三字符组，GIN 就能按"这些 trigram 都出现"来筛：

```sql
CREATE EXTENSION pg_trgm;
CREATE INDEX articles_trgm ON articles USING GIN (body gin_trgm_ops);
```

它和 FTS 的分工很清晰：

| 需求 | 工具 | 原因 |
| :--- | :--- | :--- |
| 按词搜、要排序、要短语 | `tsvector` + GIN | 有词干、有位置、有排名 |
| 子串/模糊/拼写容错 | `pg_trgm` + GIN | 不需要分词，字节级切分 |
| 中文（无分词词典时） | `pg_trgm` 兜底 | trigram 不依赖词边界 |

`pg_trgm` 的假阳性比 FTS 多：trigram 集合相同不代表子串存在，所以 recheck 必须逐行验证——实测 4 行候选里 3 行被 recheck 丢掉。

## The Chinese Problem

PG 自带的 parser 按**空白与标点**切词，中文没有这些分隔符，于是整句变成一个 lexeme：

| 配置 | 输出 |
| :--- | :--- |
| `simple` | `'数据库连接池满了':1` |
| `english` | `'数据库连接池满了':1` |

两句配置结果完全相同，`default_text_search_config` 在实测环境里是 `pg_catalog.english`。这意味着 `@@ to_tsquery('连接池')` 永远不命中——除非查询串恰好等于整句。

三条出路，取舍不同：

| 方案 | 做法 | 代价 |
| :--- | :--- | :--- |
| 词典分词扩展 | `zhparser`（SCWS）或 `pg_jieba` 注册成 text search parser | 需要装扩展、维护词典；分词结果变化要 `REINDEX` |
| trigram | `pg_trgm` + GIN，用 `LIKE '%关键词%'` | 不解词、召回高，但索引大、false positive 多 |
| 应用侧分词 | 应用切好词再拼 `to_tsvector('simple', ...)` | 分词逻辑与库解耦，但写入路径多一步，且要保证查询侧同一套分词 |

注意第三条的隐含要求：**写入侧与查询侧必须用同一套分词规则**，否则 `tsv @@ tsquery` 的 lexeme 对不上，表现为"明明有这个词却搜不到"。

## Counterintuitive Points

- 停用词删除留下位置空洞：`quick` 的位置是 5 不是 2，位置号是原始 token 序号。
- `ran` 不会归到 `run`：词干器是规则集，不是词典。
- 100% 命中的 FTS 查询会退化成顺序扫描，规划器是故意的。
- 规划 `websearch_to_tsquery` 可能比执行贵一个数量级（5.961 ms vs 0.811 ms）。
- `strip()` 去掉位置能显著缩小 `tsvector`，但从此短语与 `<->` 全部失效且不可逆。
- 中文在默认配置下整句一个 lexeme，`english` 与 `simple` 输出完全相同。
- `pg_trgm` 的 trigram 集合匹配不等于子串匹配，recheck 是它的常规开销（4 行候选丢 3 行）。

## Links

- [PostgreSQL](/docs/CS/DB/PostgreSQL/PostgreSQL.md)
- [Index](/docs/CS/DB/PostgreSQL/Index.md)
- [JSONB](/docs/CS/DB/PostgreSQL/JSONB.md)
- [Extensions](/docs/CS/DB/PostgreSQL/Extensions.md)
- [Performance](/docs/CS/DB/PostgreSQL/Performance.md)

## References

1. [PostgreSQL 18 Docs: Full Text Search](https://www.postgresql.org/docs/18/textsearch.html)
2. [PostgreSQL 18 Docs: Text Search Types](https://www.postgresql.org/docs/18/datatype-textsearch.html)
3. [PostgreSQL 18 Docs: Text Search Functions and Operators](https://www.postgresql.org/docs/18/functions-textsearch.html)
4. [PostgreSQL 18 Docs: GIN Indexes](https://www.postgresql.org/docs/18/gin.html)
5. [PostgreSQL 18 Docs: pg_trgm](https://www.postgresql.org/docs/18/pgtrgm.html)
