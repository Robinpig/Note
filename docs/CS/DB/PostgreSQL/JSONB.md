## Introduction

`json` 与 `jsonb` 不是"同一类型的两种精度"，而是两份不同的契约：`json` 保证**原文可原样吐出**（重复键、键序、空白、数字写法全留着），`jsonb` 保证**可被索引、可被路径查询**（解析成树、键排序去重、数字转 `numeric`）。

本文按"两种契约差在哪 → 二进制长什么样 → 一个字节是怎么算出来的 → 键为什么必须有序 → GIN 两种 opclass 各自能服务什么 → jsonpath 的边界 → jsonb 不能做什么"展开。全文检索（`tsvector`/`tsquery`）是另一套类型与另一套索引键，见 [FullText](/docs/CS/DB/PostgreSQL/FullText.md)。

| 项 | 值 |
| :--- | :--- |
| 版本基线 | PostgreSQL 18（实测镜像 18.6） |
| 源码基线 | `REL_18_STABLE` |
| jsonb 引入 | PG 9.4 |
| 核实日期 | 2026-12-23 |

## Two Contracts, One Syntax

两者的输入语法完全相同，落盘形态完全不同：

| 维度 | `json` | `jsonb` |
| :--- | :--- | :--- |
| 落盘 | 原文文本（只做合法性校验） | 解析后的树（varlena + 容器 + JEntry） |
| 重复键 | 全部保留 | 去重，只留最后一个 |
| 键序 / 空白 | 原样保留 | 键按"长度优先"重排，空白丢弃 |
| 数字 | 原文写法 | 转 `numeric`（`1e2` → `100`，`-0` → `0`，`1.0` 仍是 `1.0`） |
| 读一个字段 | 每次访问都要重新解析整个文档 | 直接按偏移取 |
| 索引 | 只能建表达式索引 | GIN 原生支持 `@>`、`?`、`@?`、`@@` |

"读一个字段要重新解析"不是理论担忧。同一个 10 万行、同内容的表，两列分别存 `json` 与 `jsonb`，都做 `->>` 过滤并走顺序扫描：

| 列类型 | 计划 | 执行时间 |
| :--- | :--- | :--- |
| `json` | Seq Scan，`Filter: ((j ->> 'status') = 'PAID')` | **82.061 ms** |
| `jsonb` | Seq Scan，`Filter: ((b ->> 'status') = 'PAID')` | **9.724 ms** |

8.4 倍差在解析上，不在 I/O 上（两边都是同一批块命中）。所以 `json` 只适合"原文归档、整篇取出"的场景；只要会按字段过滤，就该用 `jsonb`。

## The On-Disk Layout

`jsonb` 是 varlena 类型，最外层 4 字节长度头，之后是根容器：

```c
typedef struct
{
	int32		vl_len_;		/* varlena header (do not touch directly!) */
	JsonbContainer root;
} Jsonb;

typedef struct JsonbContainer
{
	uint32		header;			/* number of elements or key/value pairs, and
								 * flags */
	JEntry		children[FLEXIBLE_ARRAY_MEMBER];

	/* the data for each child node follows. */
} JsonbContainer;

#define JB_CMASK				0x0FFFFFFF	/* mask for count field */
#define JB_FSCALAR				0x10000000	/* flag bits */
#define JB_FOBJECT				0x20000000
#define JB_FARRAY				0x40000000
```

四条必须记住的规则：

1. 容器头里 28 位是**孩子个数**，高 4 位是标志：`JB_FOBJECT` / `JB_FARRAY` / `JB_FSCALAR`。
2. **根节点没有 JEntry**——它是对象还是数组由容器头的标志位决定；顶层标量（`'1'::jsonb`）实际存成"带 `JB_FSCALAR|JB_FARRAY` 的单元素数组"。
3. 对象的**孩子数是键值对数的两倍**：键全排在前面（按键序），值跟在后面（顺序与键一致）。这样同一对象的键在内存里连续存放，二分查找命中缓存的概率高。
4. 每个孩子一个 4 字节 `JEntry`，某个容器的全部 JEntry 连成一块，**之后**才是各孩子的内容区——JEntry 与内容不相邻。

`JEntry` 自己是个位域：

```c
typedef uint32 JEntry;

#define JENTRY_OFFLENMASK		0x0FFFFFFF
#define JENTRY_TYPEMASK			0x70000000
#define JENTRY_HAS_OFF			0x80000000

/* values stored in the type bits */
#define JENTRY_ISSTRING			0x00000000
#define JENTRY_ISNUMERIC		0x10000000
#define JENTRY_ISBOOL_FALSE		0x20000000
#define JENTRY_ISBOOL_TRUE		0x30000000
#define JENTRY_ISNULL			0x40000000
#define JENTRY_ISCONTAINER		0x50000000	/* array or object */
```

| 位 | 含义 |
| :--- | :--- |
| bit 0–27 | 长度，**或**"结束位置 + 1"的绝对偏移 |
| bit 28–30 | 类型（string / numeric / false / true / null / container） |
| bit 31 | `HAS_OFF`：低 28 位是偏移还是长度 |

`bool` 与 `null` 干脆没有内容区，长度恒为 0——`true` 的全部信息都在 JEntry 里。

### Counting the Bytes

拿"4 字节 varlena + 4 字节容器头 + 4×孩子数 + 内容（含对齐填充）"对一遍实测，全部精确吻合：

| 值 | 实测字节 | 构成 |
| :--- | :--- | :--- |
| `'[]'` / `'{}'` | 8 | 4 varlena + 4 容器头 |
| `'null'` | 12 | 8 + 1 个 JEntry，无内容 |
| `'true'` | 12 | 同上 |
| `'"ab"'` | 14 | 8 + 4 JEntry + 2 字节 |
| `'1'` | 20 | 8 + 4 JEntry + 8 字节 `numeric` |
| `'{"a":1}'` | 28 | 8 + 2×4 JEntry + 1 字节键 + 3 字节对齐 + 8 字节 numeric |
| `'[1,2,3]'` | 44 | 8 + 3×4 JEntry + 3×8 numeric |
| `'["a","b","c"]'` | 23 | 8 + 3×4 JEntry + 3×1 字节 |
| 40 个 `"x"` 的数组 | 208 | 8 + 4×40 + 40 |
| 40 个 `1` 的数组 | 488 | 8 + 4×40 + 8×40 |

`{"a": 1}` 的 28 字节是个好例子：键只占 1 字节，但为了让后面的 `numeric` 落在 4 字节边界上多了 3 字节填充，而**填充长度算进 numeric 那个 JEntry 的长度**里——这就是"`numeric` 孩子必须 4 字节对齐"在格式里留下的痕迹。

### Why Every 32nd Entry Stores an Offset

如果每个 JEntry 都存偏移，随机访问是 O(1)，但整块 JEntry 变成一串递增的等差数列，TOAST 压缩几乎无效。如果全存长度，压缩率极好，但取第 N 个孩子得从 0 一路累加，O(N)。

真实做法是折中：

```c
#define JB_OFFSET_STRIDE		32
```

每 32 个孩子存一次绝对偏移，其余存长度。取某个孩子的偏移时**往回**最多走 31 个 JEntry，遇到 `HAS_OFF` 就停：

```c
	for (i = index - 1; i >= 0; i--)
	{
		offset += JBE_OFFLENFLD(jc->children[i]);
		if (JBE_HAS_OFF(jc->children[i]))
			break;
	}
```

代价被钉死在 31 步以内（O(1)），收益是 JEntry 块高度可压缩。拿一个 4000 元素的字符串数组验证这个收益：

| 列的存储策略 | 落盘大小 | 解压后大小 | 压缩算法 | 表 + TOAST 总大小 |
| :--- | :--- | :--- | :--- | :--- |
| `EXTENDED`（默认，先压缩） | **13246 B** | 59543 B | pglz | 64 kB |
| `EXTERNAL`（不压缩，直接外存） | 59543 B | 59543 B | 无 | 112 kB |

4.50 倍压缩率。注意 `jsonb` 的二进制在这份数据上**并不比文本小**（59543 vs 59539）——4000 个元素光 JEntry 就 16 KB，而文本形态每个元素只多两个引号和一个逗号。`jsonb` 省的不是空间，是访问路径。

<div style="text-align: center;">

![jsonb-on-disk-layout](./img/jsonb-on-disk-layout.svg)

</div>

<p style="text-align: center;">图 1. jsonb-on-disk-layout：jsonb 的落盘布局。外层 varlena、容器头（28 位孩子数加 4 位标志）、连成一块的 JEntry 目录、之后才是内容区；对象的孩子数是键值对两倍且键在前值在后，所以取键是二分、取值是加偏移。下半部分解释每 32 个 JEntry 存一次绝对偏移的折中，以及一对字节账。</p>

## Scalars Cost Eight Bytes Minimum

`jsonb` 里的数字不是 `float8`，是 `numeric`。这带来两个后果：精度不丢，体积不为 0。

| 值 | `pg_column_size(值::numeric)` | 装进 jsonb 后整个文档 |
| :--- | :--- | :--- |
| `1` | 8 | 20 |
| `1.0` | 8 | 20 |
| `100` | 8 | 20 |
| `1e100` | **8** | **20** |
| `0.1` | 8 | 20 |
| `1234567890123456789` | 16 | 28 |

`1e100` 只占 8 字节，是因为 `numeric` 只存有效数字位，数量级靠 `weight` 表达：`1e100 = 10000^25`，数字位只有一个 `1`，后面的零不落盘。19 位整数超出短格式，涨到 16 字节。

所以小数组并不便宜：

| 值 | 字节 |
| :--- | :--- |
| `'{1,2,3}'::int4[]` | 36 |
| `'[1,2,3]'::jsonb` | 44 |

三个整数，`jsonb` 比原生数组贵 8 字节——每个元素一个 4 字节 JEntry，加上最小 8 字节的 `numeric`。把 `jsonb` 当"万能数组"存几十万个数字，体积会是 `int4[]` 的两倍以上。

## Keys Are Sorted, Duplicates Collapse

键的排序规则不是字典序，而是**先比长度、再比字节**：

```c
lengthCompareJsonbString(const char *val1, int len1, const char *val2, int len2)
{
	if (len1 == len2)
		return memcmp(val1, val2, len1);
	else
		return len1 > len2 ? 1 : -1;
}
```

实测 `'{"bb":1,"a":2,"ccc":3,"a2":4}'::jsonb` 落成 `{"a": 2, "a2": 4, "bb": 1, "ccc": 3}`：`a`(1) → `a2`(2) → `bb`(2) → `ccc`(3)，同长度的 `a2`/`bb` 才按字节序。所以 `{"b":1,"aa":2}` 的顺序会是 `b` 在前、`aa` 在后，与字典序相反。

排序不是为了好看，是为了**能二分**：

```c
	/*
	 * Binary search the container. Since we know this is an object, account
	 * for *Pairs* of Jentrys
	 */
	baseAddr = (char *) (children + count * 2);
	stopLow = 0;
	stopHigh = count;
	while (stopLow < stopHigh)
```

循环里用 `lengthCompareJsonbString` 比较候选键，命中后取 `index = stopMiddle + count` 拿到对应值。**对象取键是二分（O(log N)），数组取元素是线性扫描**——这是同一个 `->` 在两种容器上代价不对称的根源。

去重发生在解析阶段：`'{"a":1,"a":2}'::jsonb` 得到 `{"a": 2}`，后者覆盖前者，且**不报错**。想让它报错只能自己校验（先用 `json` 保原文查重，或写入前在应用层判重）。

## Containment Is Structural, Not String

`@>`（包含）是 `jsonb` 的主力操作符，也是 GIN 的主力服务对象。语义按类型分三档：

| 左 | 右 | 判据 |
| :--- | :--- | :--- |
| 对象 | 对象 | 右边每个键在左边存在，且值递归包含 |
| 数组 | 数组 | 右边每个元素在左边**某个位置**被包含（与顺序无关） |
| 标量 | 标量 | 相等（数字按 `numeric` 值比，`1` 等于 `1.0`） |

实测六条，覆盖容易踩错的边界：

| 表达式 | 结果 | 说明 |
| :--- | :--- | :--- |
| `'{"a":1,"b":2}' @> '{"a":1}'` | `t` | 子集即可，不必全等 |
| `'{"a":{"b":1,"c":2}}' @> '{"a":{"b":1}}'` | `t` | 递归，逐层包含 |
| `'[1,2,3]' @> '[3,1]'` | `t` | 数组无序 |
| `'[{"a":1},{"b":2}]' @> '[{"a":1}]'` | `t` | 元素级包含 |
| `'{"a":1}' @> '{"a":1.0}'` | `t` | `numeric` 值相等 |
| `'{"a":[1,2]}' @> '{"a":1}'` | `f` | 标量不会"钻进"数组，必须写 `{"a":[1]}` |

最后一条是最常见的误判：`@>` 不做"路径穿透"，只在同层级比。要穿透得用 `jsonpath`。

## GIN: Two Opclasses, Two Contracts

`jsonb` 的 GIN 有两个 opclass，索引键的构造方式完全不同。

**`jsonb_ops`（默认）**：键和值都进索引，存成文本，首字节是类型标记：

| 常量 | 值 | 含义 |
| :--- | :--- | :--- |
| `JGINFLAG_KEY` | `0x01` | 键（或数组里的字符串元素） |
| `JGINFLAG_NULL` | `0x02` | null 值 |
| `JGINFLAG_BOOL` | `0x03` | 布尔值 |
| `JGINFLAG_NUM` | `0x04` | 数字的规范化文本 |
| `JGINFLAG_STR` | `0x05` | 字符串值（非数组元素时） |
| `JGINFLAG_HASHED` | `0x10` | 或进标记位，表示后面是 8 位十六进制哈希 |
| `JGIN_MAXLENGTH` | `125` | 超过这个长度的文本改成哈希 |

源码注释里有一处刻意的不精确：**数组里的字符串元素被标成"键"**，因为 `?` 操作符要求"数组元素也算存在"。

**`jsonb_path_ops`**：每层键/值/元素合成一个 32 位哈希，逐层滚进去：

```c
	/*
	 * Combine hash values of successive keys, values and elements by rotating
	 * the previous value left 1 bit, then XOR'ing in the new
	 * key/value/element's hash value.
	 */
	*hash = pg_rotate_left32(*hash, 1);
	*hash ^= tmp;
```

即"上一层的哈希循环左移 1 位，再 XOR 上本层标量的哈希"。数字用 `hash_numeric`（保证 `1` 与 `1.0` 同哈希），字符串用 `hash_any`，布尔用常量 `0x02`/`0x04`，null 用 `0x01`。

10 万行、五个字段的文档，两种索引的体积与支持面：

| 项 | `jsonb_ops` | `jsonb_path_ops` |
| :--- | :--- | :--- |
| 索引大小 | 8736 kB | **7912 kB**（90.5%） |
| `@>` | 支持 | 支持 |
| `?` / `?\|` / `?&` | 支持 | **不支持**（退化为 Seq Scan） |
| `@?` / `@@`（jsonpath） | 支持 | **支持** |
| 数组下标 | 忽略 | 忽略 |
| 通配符 `.*`、`like_regex` | 不支持（Seq Scan） | 不支持（Seq Scan） |

"`jsonb_path_ops` 只服务 `@>`"是过时说法：从 PG 12 起它同样服务 `@?` 与 `@@`，前提是 jsonpath 里是**字面路径**。实测 `doc @? '$.tags[*] ? (@ == "t5")'` 在只剩 `jsonb_path_ops` 时仍走 `Bitmap Index Scan on ev_path`，2000 行命中、2.140 ms；把 `jsonb_ops` 留下、去掉 `jsonb_path_ops`，同一条查询一样走索引扫描。

### What the Hash Chain Forgets

哈希链只记住"某条路径上出现过某个值"，**不记住位置**。源码里数组下标是显式跳过的：

```c
		case jpiIndexArray:
		case jpiAnyArray:
			return true;		/* path hash is unchanged */
```

于是 `$.tags[0]` 与 `$.tags[1]` 生成**同一批索引条目**。同一个 10 万行表上：

| 查询 | 索引返回 | 真匹配 | `Rows Removed by Index Recheck` |
| :--- | :--- | :--- | :--- |
| `$.tags[0] ? (@ == "x3")` | 14286 | **0** | 14286 |
| `$.tags[1] ? (@ == "x3")` | 14286 | 14286 | 0 |

两条查询走的是同一批条目，只是 recheck 结论相反。这就是 GIN 的"假阳性是设计的一部分"：索引只负责**别漏**，正确性交给 recheck。写 jsonpath 时把下标或通配符放在外层条件里，索引照样能用，但别指望它帮你缩小扫描量。

更彻底的退化出现在通配符与项目方法上——`$.user.* ? (@ == "gold")` 与 `$.user.name ? (@ like_regex "^u1")` 在两个 opclass 下**都是 Seq Scan**：`jsonb_ops` 的路径项遇到 `jpiAny`/`jpiAnyKey` 只能放弃，`jsonb_path_ops` 直接 `default: return false`。

### Selectivity Decides Whether the Index Is Used

索引存在不等于会被用。同一张 10 万行表：

| 查询 | 命中 | 计划 | 关键读数 |
| :--- | :--- | :--- | :--- |
| `@? '$.tags[*] ? (@ == "t5")'` | 2000 / 100000 | Bitmap Index Scan | 2.140 ms、共享块 2005 |
| `? 'tier'` | 100000 / 100000 | Bitmap Index Scan | 共享块 2408（几乎等于全表） |

第二个查询是最坏情形：每个文档都有 `tier` 键，GIN 把 10 万个 TID 全返回一遍，再逐行 recheck，"用索引"反而比顺序扫描更贵。给"每行都有"的字段建 GIN 索引，除了拖慢写入没有别的收益——这是选择率与索引维护成本的双向浪费。

<div style="text-align: center;">

![jsonb-gin-two-opclasses](./img/jsonb-gin-two-opclasses.svg)

</div>

<p style="text-align: center;">图 2. jsonb-gin-two-opclasses：两个 GIN opclass 记的不是同一种东西。左卡片是 jsonb_ops 的类型标记与数组元素被标成键的近似；右卡片是 jsonb_path_ops 的逐层位移异或与“不记位置”；中间两行是支持面差异，底部是 tags 下标那组 14286 返回、0 真匹配、14286 recheck 的实测。</p>

## jsonpath Is a Second Language

SQL 操作符只能表达"包含"和"存在"，复杂条件要交给 `jsonpath`（SQL/JSON 标准路径语言）。四种用法：

| 写法 | 语义 | 返回 |
| :--- | :--- | :--- |
| `jsonb_path_exists(doc, path)` / `doc @? path` | 路径**能选出至少一个**元素 | `boolean` |
| `jsonb_path_match(doc, path)` / `doc @@ path` | 路径结果当**谓词**求值 | `boolean` |
| `jsonb_path_query(doc, path)` | 求值并逐行返回 | `setof jsonb` |
| `jsonb_path_query_first` / `_array` | 只要第一个 / 收成数组 | `jsonb` |

`jsonb_path_query` 是多行函数，路径里的 `[*]` 直接展开成多行：

```sql
SELECT jsonb_path_query('{"a":[1,2,3]}', '$.a[*] ? (@ > 1)');
```

返回 `2`、`3` 两行。

写进 `WHERE` 的 jsonpath 有两个硬约束，都与索引相关：

- **只能用字面路径**。路径里出现变量（`$var`、`vars => '{"v":...}'`）时，GIN 无法在解析期算出哈希键，索引直接失效。
- **`strict` 模式遇错即报，`lax`（默认）静默跳过**。`lax` 下"字段不存在"不抛错而是返回空集，这也是"字段可能缺"的场景更适合用 `jsonb_path_exists` 而不是 `->` 的原因。

## What jsonb Does Not Do

| 做不到 | 原因 | 替代 |
| :--- | :--- | :--- |
| 字段级原地更新 | 树是整体落盘的，`jsonb_set` 返回**新文档**，整行重写 | 拆列，或把常改字段提成独立列 |
| 统计信息 | 规划器看不到文档内部的键分布，只能按默认选择率估 | 表达式索引 + `ANALYZE` 该表达式；或拆列 |
| schema 约束 | 类型只保证"是合法 JSON" | `CHECK (jsonb_typeof(x) = 'object')`、`CHECK (x @? '$.k')` |
| 大文档的高频小改 | 改一个键要重写整棵容器，并触发 TOAST 重写 | 热字段拆出去，冷字段留 `jsonb` |
| 按下标定位 | 数组取第 N 个元素要按 JEntry 往回走 | 无（格式决定的） |

`jsonb_set` 的写放大值得单独提醒：文档 100 KB 时改一个字段，产生的新 tuple 也是 100 KB（外加 TOAST 分块差异），WAL 里记的是整行镜像。频繁改小字段的表，`jsonb` 是最贵的存法。

## Counterintuitive Points

- `jsonb` 不一定比文本小：4000 个字符串的数组，二进制 59543 字节，文本 59539 字节。
- 数字不是浮点：`1e100` 在 `jsonb` 里只占 8 字节（`numeric` 的 `weight` 扛数量级），却不丢精度。
- 键序是"长度优先 + 字节序"，不是字典序：`{"b":1,"aa":2}` 里 `b` 排在 `aa` 前面。
- 对象取键是二分、数组取元素是线性——同一个 `->`，两种容器复杂度不同。
- `jsonb_path_ops` 支持 `@?`/`@@`，只是不支持 `?`；"只能做 `@>`"是 PG 12 之前的结论。
- GIN 索引忽略数组下标，`$.a[0]` 与 `$.a[99]` 命中同一批条目，正确性靠 recheck 兜底。
- 通配符与项目方法（`.*`、`like_regex`）会让 GIN 完全失效，退化成顺序扫描。
- `@>` 不穿透标量：`{"a":[1,2]} @> {"a":1}` 是 `false`，要写 `{"a":[1]}`。

## Links

- [PostgreSQL](/docs/CS/DB/PostgreSQL/PostgreSQL.md)
- [Index](/docs/CS/DB/PostgreSQL/Index.md)
- [FullText](/docs/CS/DB/PostgreSQL/FullText.md)
- [Extensions](/docs/CS/DB/PostgreSQL/Extensions.md)
- [Storage](/docs/CS/DB/PostgreSQL/Storage.md)
- [pgvector 与向量检索](/docs/CS/DB/Concept/vector.md)

## References

1. [PostgreSQL 18 Docs: JSON Types](https://www.postgresql.org/docs/18/datatype-json.html)
2. [PostgreSQL 18 Docs: JSON Functions and Operators](https://www.postgresql.org/docs/18/functions-json.html)
3. [PostgreSQL 18 Docs: GIN Indexes](https://www.postgresql.org/docs/18/gin.html)
4. [源码: src/include/utils/jsonb.h (REL_18_STABLE)](https://gitee.com/mirrors/PostgreSQL/blob/REL_18_STABLE/src/include/utils/jsonb.h)
5. [源码: src/backend/utils/adt/jsonb_util.c (REL_18_STABLE)](https://gitee.com/mirrors/PostgreSQL/blob/REL_18_STABLE/src/backend/utils/adt/jsonb_util.c)
6. [源码: src/backend/utils/adt/jsonb_gin.c (REL_18_STABLE)](https://gitee.com/mirrors/PostgreSQL/blob/REL_18_STABLE/src/backend/utils/adt/jsonb_gin.c)
