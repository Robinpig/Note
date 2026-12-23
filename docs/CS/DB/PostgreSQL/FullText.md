## Introduction

PG 的全文检索（FTS）是三块拼起来的：**类型**（`tsvector` 存分词结果、`tsquery` 存查询表达式）、**索引**（GIN/GiST 对 `tsvector` 建倒排）、**排名**（`ts_rank`/`ts_rank_cd` 打分）。它不负责分词本身——分词由 `text search configuration` 指定的 parser 与 dictionary 完成，所以"中文搜不了"不是索引问题，是配置里没有能切中文的词典。

本文按"`tsvector` 里到底存了什么 → `tsquery` 的四种构造器 → 位置与短语为什么要花空间、以及三个硬上限 → GIN 在这类键上做了什么（含 fastupdate 待处理列表）→ 排名怎么算 → 中文为什么卡住"展开。`jsonb` 的路径查询是另一套（`jsonpath` + 两个 opclass），见 [JSONB](/docs/CS/DB/PostgreSQL/JSONB.md)。

| 项 | 值 |
| :--- | :--- |
| 版本基线 | PostgreSQL 18（实测镜像 `postgres:18`，18.6） |
| 源码基线 | `REL_18_STABLE` |
| 实测数据 | 4 万行英文语料（`tsv` 为生成列，GIN 默认 `fastupdate`）+ 2 万行中文语料（`GIN gin_trgm_ops`） |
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

### The Dictionary Chain Behind the english Config

"分词"在 PG 里是 parser 与 dictionary 两段，`ts_debug()` 把每一段的中间结果摊开：

```sql
SELECT alias, token, dictionaries, dictionary, lexemes
  FROM ts_debug('english', 'The Cats are running quickly, cats ran.');
```

```text
   alias   |  token  |  dictionaries  |  dictionary  | lexemes
-----------+---------+----------------+--------------+---------
 asciiword | The     | {english_stem} | english_stem | {}
 blank     |         | {}             |              |
 asciiword | Cats    | {english_stem} | english_stem | {cat}
 blank     |         | {}             |              |
 asciiword | are     | {english_stem} | english_stem | {}
 blank     |         | {}             |              |
 asciiword | running | {english_stem} | english_stem | {run}
 blank     |         | {}             |              |
 asciiword | quickly | {english_stem} | english_stem | {quick}
 blank     |     ,   | {}             |              |
 asciiword | cats    | {english_stem} | english_stem | {cat}
 blank     |         | {}             |              |
 asciiword | ran     | {english_stem} | english_stem | {ran}
 blank     |     .   | {}             |              |
```

两个容易想错的地方：

- **`english` 只有一条词典链，不是"先删停用词再词干化"的两级链**。`pg_ts_dict` 里查得到真相：`english_stem` 的 `dictinitoption` 是 `language = 'english', stopwords = 'english'`——Snowball 词干器和停用词表装在**同一个** dictionary 里，`The`/`are` 返回空 lexeme 是这个词典自己判的，不是链上另一个词典做的。
- **`blank` 类型（空格、标点）不经过任何词典**，`dictionaries` 为空但位置号照样递增——这就是上一节"位置留空洞"的实现位置。`simple` 配置更直接，整条链只有 `{simple}`（只做小写化），所以 `Cats` 出来是 `cats` 而不是 `cat`。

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

注意 `to_tsvector` 的第一个参数**必须显式写配置名**。省掉配置的 `to_tsvector(body)` 依赖 `default_text_search_config`，被标成 `stable` 而不是 `immutable`，放进生成列或索引表达式会直接失败：

```text
ERROR:  generation expression is not immutable
```

同一个原因也让"先建索引再改 `default_text_search_config`"不会悄悄改变已有索引的语义——它根本建不出来，必须先写死配置。

<div style="text-align: center;">

![fulltext-lexeme-pipeline](./img/fulltext-lexeme-pipeline.svg)

</div>

<p style="text-align: center;">图 1. fulltext-lexeme-pipeline：原文到 tsvector 的整条链。上面一排除 token 与序号，中间是 parser 切出七个 token、dictionary 逐段归约（停用词删、Cats 与 cats 都成 cat、running 成 run），下面四段是收纳后的结果；底下三张卡把三个容易看错的地方挑出来：位置记的是原始序号所以留洞、同词合并在收纳阶段完成、词干器是规则集所以 ran 归不动。</p>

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

### Limits: 255 Positions, 16383 Index, 2047 Bytes

三个上限都写死在 `src/include/tsearch/ts_type.h`：

```c
#define MAXSTRLEN ( (1<<11) - 1)	/* maximum value of WordEntry.len */
#define MAXSTRPOS ( (1<<20) - 1)	/* maximum value of WordEntry.pos */

#define MAXNUMPOS	(256)		/* semi-arbitrary limit on npos */
...
#define MAXENTRYPOS (1<<14)		/* max value of WordEntryPos pos field, +1 */
#define LIMITPOS(x) ( ( (x) >= MAXENTRYPOS ) ? (MAXENTRYPOS-1) : (x) )
```

对应三个可复现的现象：

| 上限 | 常量 | 实测 |
| :--- | :--- | :--- |
| 同一 lexeme 的位置列表有固定上限 | `MAXNUMPOS = 256` | `repeat('w ', 300)` 的 `tsvector` 只到 `'w':1,...,255`，之后的位置直接丢 |
| 位置号最大 16383 | `MAXENTRYPOS = 1<<14` + `LIMITPOS` | 16400 个词后再跟一个 `needle`，它的位置被钉成 `'needle':16383`（真实位置是 16401） |
| 单个词元最长 2047 字节 | `MAXSTRLEN` | `to_tsvector('simple', repeat('a',3000))` 报 `NOTICE: word is too long to be indexed`，结果为空 `tsvector` |

对检索的实际影响：超长文档里 16383 之后的词**能被搜到但位置全错**（全挤在 16383），所以 `ts_rank_cd` 的覆盖密度、`<->` 的邻近判断在长文后半段不可信；高频词只在前 255 处有位置，用邻近算分也会漏。精确匹配长文档的做法是把正文切成有界长度的块、每块一行 `tsvector`，而不是一行塞整篇。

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

### Inside GIN: fastupdate and the Pending List

GIN 的写入默认是"先记账、后合并"（`fastupdate = on`）：新条目先追加到一条**待处理列表**（pending list），超过 `gin_pending_list_limit`（默认 4MB）才由后续插入或 `VACUUM` 合并进主索引，也可以手动 `gin_clean_pending_list()` 立刻合并。

为什么值得单独讲：待处理列表只能**线性扫**，而且 GIN 的成本估算会把它计入起始代价。源码 `selfuncs.c` 的 `gincostestimate`：

```c
	/*
	 * Compute cost to begin scan, first of all, pay attention to pending
	 * list.
	 */
	entryPagesFetched = numPendingPages;
```

`numPendingPages` 来自索引 metapage（`ginutil.c` 的 `ginGetStats()` 读 `metadata->nPendingPages`）。也就是说：待处理列表越大，"用这个索引"估出来的代价值越高。

实测（4 万行语料，索引建好之后再灌 2 万行）：

| 阶段 | 索引大小 | `tsv @@ 'doc & 39999'` 的计划与耗时 |
| :--- | :--- | :--- |
| 待处理列表积压 | 4056 kB | **Seq Scan**，4.910 ms，976 buffers |
| `gin_clean_pending_list('docs_tsv')` 返回 345 页 | 5216 kB | **Bitmap Index Scan**，0.381 ms，10 buffers |

三处细节：

1. **积压时规划器会主动弃用索引**：不是不能走，是估出来的起始代价比全表扫还贵。批量导入后"索引突然不生效"多半是这个原因，别急着 `REINDEX`，先 `VACUUM ANALYZE` 再刷新待处理列表。
2. **刷新之后索引反而变大**（4056 → 5216 kB）：合并是把条目插进主树、新页先分配，旧页只标记为可复用，`pg_relation_size` 不会立刻缩回去。
3. **批量写入的代价被这套机制摊掉了**：`fastupdate` 让插入保持"追加一条记录"的量级，代价转移到查询与后续合并。写入极重、查询极轻的场景可以用 `WITH (fastupdate = off)` 换更稳定的查询延迟。

### How a tsquery Reaches the Index

一条 `tsv @@ query` 在 GIN 里被拆成三步，步骤本身就决定了哪些查询用不上索引：

| 步骤 | 做什么 | 结论 |
| :--- | :--- | :--- |
| 提取键 | 从 tsquery 取出可索引的 lexeme（`doc & 39999` → 两个键） | `!` 取反取不出键 |
| 扫条目 + 待处理列表 | 按键查 TID 列表，再并上待处理列表 | 待处理列表越长，这一步越贵 |
| recheck | 回堆对每行重新求值 `tsv @@ query` | 位置类条件（`<->`、`<N>`）全靠这里 |

三种查询的实测计划差异（待处理列表已刷新）：

```text
tsv @@ 'doc & 39999'    → Bitmap Index Scan + Bitmap Heap Scan（recheck 1 行）
tsv @@ 'doc <-> 39999'  → Bitmap Index Scan + Bitmap Heap Scan（Recheck Cond 里带着短语）
tsv @@ '!doc'           → Seq Scan，22.415 ms，976 buffers，Rows Removed by Filter 40000
```

`!doc` 这个例子最值得记住：**取反无法用 GIN**，因为索引回答不了"哪些行不含某词"，只能全表扫一遍再逐行过滤——4 万行 22.415 ms，是同一张表上索引查询（0.381 ms）的近 60 倍。`websearch_to_tsquery` 把 `-mysql` 翻成 `!'mysql'`，如果整个查询只剩这个否定项，索引就废了；混在 `&` 里还能靠其余键先把候选缩小。

<div style="text-align: center;">

![fulltext-gin-three-steps](./img/fulltext-gin-three-steps.svg)

</div>

<p style="text-align: center;">图 2. fulltext-gin-three-steps：一条 tsquery 进 GIN 的三步。提取键、扫条目并上待处理列表、回堆 recheck，每步的代价来源都不同；中间两态是待处理列表积压与刷新后的实测（4056 kB 时 Seq Scan 4.910 ms，合并 345 页后 5216 kB 走 Bitmap 0.381 ms）；底部是只剩否定项时索引彻底失效的那条。</p>

## Ranking: Weights Multiply, Normalization Divides

`ts_rank` 的算法很短：把命中的 lexeme 按权重系数加起来，再按需归一化。权重就是**乘数**，同一份 `tsvector`、两个不同权重段的实测：

```sql
WITH d AS (
  SELECT setweight(to_tsvector('english','postgres replication'),'A')
      || setweight(to_tsvector('english','body about latency'),'B') AS tsv
)
SELECT ts_rank(tsv, to_tsquery('english','postgres')) AS rank_A,
       ts_rank(tsv, to_tsquery('english','latency'))  AS rank_B
  FROM d;
```

```text
   rank_a   |   rank_b
------------+------------
 0.6079271 | 0.24317084
```

`0.24317084 / 0.6079271 = 0.4`，正好是 `B` 的默认系数。**排名不是"相关度"，是权重乘出来的分数**，跨查询、跨表都不可比，只能在同一查询内排序。

自定义权重有两个必踩的坑：

- **数组顺序是 `{D, C, B, A}`**，不是 `{A, B, C, D}`。把 A 的槽填 0：`ts_rank('{0.05,0.1,0.5,0}', ...)` 直接返回 `0`——不是"接近 0"，是命中项的系数为 0。
- **权重值必须在 `[0,1]`**，填 `2.0` 报 `ERROR: weight out of range`。

归一化参数按位组合（1 = 除以 `1+log(文档长度)`、2 = 除以文档长度、4 = 除以命中词的平均调和距离、8 = 除以唯一词数、16 = 除以 `1+log(唯一词数)`、32 = 除以自身分数加一）：

```text
ts_rank(tsv, q, 1)  = 0.6079271   文档只有 1 个词，log(1)=0，等于没归一化
ts_rank(tsv, q, 32) = 0.37808126  0.6079271 / (1 + 0.6079271)
```

`ts_rank_cd` 是另一套算法（cover density：命中词在文中是否成片出现），同一输入给出未归一的整数式分数——同一文档 `ts_rank = 0.6079271`、`ts_rank_cd = 2`。它更贴合短语型查询，但对位置精度的依赖也更强（见上文 16383 上限）。

<div style="text-align: center;">

![fulltext-rank-weights](./img/fulltext-rank-weights.svg)

</div>

<p style="text-align: center;">图 3. fulltext-rank-weights：ts_rank 的两个动作。左边是权重当乘数：A 段与 B 段的分数比正好是 0.4；中间是槽位数组的真实顺序 D C B A，把 A 的槽填 0 就直接返回 0、填 2.0 报 weight out of range；右边是归一化位掩码的六个值，flag 1 在单词文档上等于没归一化、flag 32 把 0.6079271 压成 0.37808126。</p>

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

中文场景实测（同一份 2 万行中文语料，`GIN (body gin_trgm_ops)` 占 912 kB）：

| 查询 | 计划 | 耗时 |
| :--- | :--- | :--- |
| `body LIKE '%第19999次%'` | Bitmap Index Scan（候选 2 行，recheck 丢 1 行） | 2.384 ms |
| `body LIKE '%连接池%'` | **Seq Scan** | 3.529 ms |

第二行不是 trigram 失效，而是**每行都命中**：候选集等于全表时规划器照旧回退顺序扫描，和前面"FTS 全命中退化成 Seq Scan"是同一个判断，与用哪种索引无关。

## The Chinese Problem

PG 自带的 parser 按**空白与标点**切词，中文没有这些分隔符，于是整句变成一个 lexeme：

| 配置 | 输出 |
| :--- | :--- |
| `simple` | `'数据库连接池满了':1` |
| `english` | `'数据库连接池满了':1` |

两句配置结果完全相同，`default_text_search_config` 在实测环境里是 `pg_catalog.english`。这意味着 `@@ to_tsquery('连接池')` 永远不命中——除非查询串恰好等于整句。

同一份 2 万行语料上把这件事量出来：

```text
to_tsvector('english', body) @@ to_tsquery('english','连接池')  → 0 行
body LIKE '%连接池%'                                            → 20000 行
```

整句成了一个 lexeme，"包含某词"的语义彻底丢失；`LIKE` 反而是对的，只是默认没有索引可走（加 trigram 才有，见上一节）。

三条出路，取舍不同：

| 方案 | 做法 | 代价 |
| :--- | :--- | :--- |
| 词典分词扩展 | `zhparser`（SCWS）或 `pg_jieba` 注册成 text search parser | 需要装扩展、维护词典；分词结果变化要 `REINDEX` |
| trigram | `pg_trgm` + GIN，用 `LIKE '%关键词%'` | 不解词、召回高，但索引大、false positive 多 |
| 应用侧分词 | 应用切好词再拼 `to_tsvector('simple', ...)` | 分词逻辑与库解耦，但写入路径多一步，且要保证查询侧同一套分词 |

注意第三条的隐含要求：**写入侧与查询侧必须用同一套分词规则**，否则 `tsv @@ tsquery` 的 lexeme 对不上，表现为"明明有这个词却搜不到"。

## Counterintuitive Points

- 停用词删除留下位置空洞：`quick` 的位置是 5 不是 2，位置号是原始 token 序号。
- `english` 不是"停用词词典 → 词干词典"的两级链，`english_stem` 一个词典同时带 `stopwords = 'english'`。
- `ran` 不会归到 `run`：词干器是规则集，不是词典。
- 同一 lexeme 只记 255 个位置（`MAXNUMPOS = 256`），位置号上限 16383（`LIMITPOS` 钳位），单个词元上限 2047 字节（超了报 `NOTICE: word is too long to be indexed` 并被丢弃）。
- 100% 命中的 FTS 查询会退化成顺序扫描，规划器是故意的；trigram 索引同样如此。
- 规划 `websearch_to_tsquery` 可能比执行贵一个数量级（5.961 ms vs 0.811 ms）。
- `strip()` 去掉位置能显著缩小 `tsvector`，但从此短语与 `<->` 全部失效且不可逆。
- GIN 的待处理列表积压会让规划器**弃用索引**（实测 4.910 ms Seq Scan → 刷新后 0.381 ms 索引扫描），代价被算进了 `gincostestimate` 的起始成本。
- `!` 取反用不了 GIN：同一张表 `!doc` 全表扫 22.415 ms，比索引查询慢近 60 倍。
- `ts_rank` 的权重数组顺序是 `{D, C, B, A}`，A 槽填 0 就真的得 0；权重必须在 `[0,1]`。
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
6. [PostgreSQL 18 Docs: Dictionaries（`english_stem` 的 snowball 与 stopwords）](https://www.postgresql.org/docs/18/textsearch-dictionaries.html)
7. [PostgreSQL 18 Docs: Controlling Text Search（`ts_rank` 与归一化）](https://www.postgresql.org/docs/18/textsearch-controls.html#TEXTSEARCH-RANKING)
8. [PostgreSQL 18 Docs: GIN Fast Update Technique](https://www.postgresql.org/docs/18/gin.html#GIN-FAST-UPDATE)
