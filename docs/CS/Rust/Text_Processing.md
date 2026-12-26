## Introduction

Rust 的 `regex` crate 不是 PCRE。它有三个决定行为的设计选择，读任何一段正则代码前都要先记住：**搜索是线性时间的**（不存在回溯爆炸）、**Unicode 默认打开**（`\w`、`.`、边界都以字符而不是字节为单位）、**lookaround 与反向引用根本不支持**（写了就是编译错误，不是运行期慢）。

三条合起来带来一个反直觉的后果：这个 crate 慢的地方不在"某个模式写坏了"，而在**你拿它干错了活**——把结构化数据当正则处理、每次调用都重新编译、或者在 `find_iter` 上撞到它唯一不保证的二次复杂度。本篇按"保证 → 编译成本 → Unicode → 偏移 → 被拒绝的语法 → 迭代与捕获 → 选型"的顺序走，基线 `regex 1.13.2`。

> [!NOTE]
> 实测环境：`rustc 1.98.1`，宿主 `aarch64-apple-darwin`，`regex 1.13.2`（`regex-automata 0.4.19`、`regex-syntax 0.8.12`）。

## The Guarantee: O(m·n), and Where It Stops

crate 文档把保证写得很明确：搜索的时间与空间上界是 `O(m * n)`，其中 `m` 与正则本身的规模成正比（**包含计次重复展开后的规模**），`n` 是 haystack 的字节长度。换句话说，模式固定时，搜索对文本长度是线性的。

这条保证最直接的体现是"别人会挂的模式，这里不会挂"：

| 模式 | haystack | 回溯引擎 | 实测 |
| :--- | :--- | :--- | :--- |
| `^(a+)+b$` | 10 万个 `a` + `c` | 指数级回溯，实际不可完成 | `270 µs` 返回 `false` |
| `^(a\|a)*b$` | 同上 | 同上（经典 ReDoS 样例） | `213 µs` 返回 `false` |

两个模式在 PCRE / Python `re` / Java 里都是教科书级的 ReDoS 样本，在这里只是"扫一遍没匹配"。原因在引擎结构：它把模式编译成有限自动机（NFA 打底、懒 DFA 加速），状态集合同时推进，**不保留回溯栈**——没有栈，就没有"同一条前缀被反复重试"这回事。

但这条保证有一个必须知道的**例外**：`O(m * n)` 只覆盖 `is_match` / `find` / `captures` 这类"找第一个匹配"的调用，**不覆盖 `find_iter` / `captures_iter`**。文档给的界是 `O(m * n^2)`：每次迭代都可能从头扫到尾，迭代次数又与 `n` 成正比。实测这个模式：

```rust
let re = Regex::new(r".*[^A-Z]|[A-Z]").unwrap();
for n in [2_000, 4_000, 8_000, 16_000] { re.find_iter(&"A".repeat(n)).count(); }
```

| haystack 长度 | 匹配数 | `find_iter` 耗时 |
| :--- | :--- | :--- |
| 2 000 | 2 000 | `4.47 ms` |
| 4 000 | 4 000 | `15.56 ms` |
| 8 000 | 8 000 | `60.94 ms` |
| 16 000 | 16 000 | `259.20 ms` |

长度翻倍、时间约四倍——这就是 `n^2` 的形状。同一个 16 000 字节的 haystack 上，单次 `is_match` 只要约 `10.6 ns`（首字符就命中，引擎立刻收手）。差别不在模式好坏，而在"要不要把每个匹配都枚举出来"：贪婪语义要求每次搜索都先扫到尽头确认"没有更长的匹配"，再回退报告。

需要绕开时，正解是降一层用 `regex-automata` 的 `meta::Regex`，并打开 `Input::new(haystack).earliest(true)`：一找到就停，恢复线性界，代价是放弃"最长 / 最左贪婪"的语义。绝大多数场景根本不需要——只要注意**别在不可信的长文本上对"每行都能匹配很多次"的模式做 `find_iter`**。

<div style="text-align: center;">

![图 1. 两种引擎的形状](./img/regex-engine.svg)

</div>

<p style="text-align: center;">图 1. 两种引擎的形状：左边回溯引擎靠栈记住分叉，最坏情况是指数；右边自动机同时推进状态集合，界是 O(m·n)；底部那条是唯一的例外——find_iter 的 O(m·n²)，实测长度翻倍时间约四倍。</p>

## Compile Once, Match Many

`Regex::new` 干的是完整的一条流水线：解析模式字符串 → 转成 HIR → 建 NFA → 预热一层懒 DFA。这条流水线不便宜，也不该重复付：

| 操作 | 实测 |
| :--- | :--- |
| `Regex::new`（一个邮件模式），100 次平均 | `31.5 µs` |
| 复用同一实例做 `is_match`，100 万次 | `70.4 ms`（约 `70 ns/次`） |
| 每次都 `Regex::new` 再匹配，100 万次 | `33.3 s` |

第三次是第一次的 470 倍左右，而这个差别完全来自"没存下来"。所以规则只有一条：**编译一次，存在 `static` 或结构体里**。

```rust
use std::sync::LazyLock;
use regex::Regex;

static EMAIL: LazyLock<Regex> = LazyLock::new(|| {
    Regex::new(r"\b(?P<user>[A-Za-z0-9_.+-]+)@(?P<domain>[A-Za-z0-9.-]+\.[A-Za-z]{2,})\b").unwrap()
});
```

`LazyLock`（1.80 起稳定）适合"全局常量式"的模式；`OnceLock` 适合需要运行期构造（从配置读模式）的场景；结构体字段则适合"每个实例一套模式"的服务。三者都要求**初始化只发生一次**，`LazyLock` 的首次访问会付出那 31.5 µs，之后是 `Deref`。

`unwrap()` 在这里是可接受的：模式是字面量，编不过就是代码写错了，属于"启动即失败"的编程错误，而不是运行期输入问题。真正的输入问题在下一节——**不可信的模式**要走 `RegexBuilder` 的限额，而不是 `Regex::new`。

## Unicode by Default

默认打开 Unicode 意味着三处日常语义与"字节直觉"不同，实测（haystack 为 `"中文 café 123"`）：

| 模式 | 匹配结果 | 说明 |
| :--- | :--- | :--- |
| `\w+` | `["中文", "café", "123"]` | `\w` 是"Unicode 词字符"，汉字与 `é` 都算 |
| `(?-u:\w+)` | `["caf", "123"]` | 关掉 Unicode 后退化成 ASCII 词字符，`é` 被切断 |
| `\p{Han}+` | `["中文"]` | 按 Unicode 脚本属性精确取汉字 |
| `\b` | 6 个**空匹配** | 边界是零宽断言，匹配的是"位置"不是"字符" |

三条推论：

- **`. ` 不等于一个字节**：实测 `regex::Regex` 的 `.` 在 `"é中"` 上是 2 个匹配（两个字符），因为 `é` 占 2 个字节但只有一个字符。要按字节扫，用 `regex::bytes::Regex`。
- **`\b` 的边界跟着 `\w` 走**：默认配置下 `"中文"` 内部没有词边界，而 `(?-u:\b)` 会在 UTF-8 多字节序列中间"找到"边界——那通常不是你要的。处理中日韩文本时，分词级边界本身就不该用 `\b`。
- **大小写无关是 Unicode 的**：`(?i)` 展开成 Unicode case folding，`ß` 与 `ss` 这类特例由引擎处理；只有在明确要 ASCII 语义时才加 `(?-u)`。

代价也在这一侧：Unicode 模式的自动机状态数远多于 ASCII 模式，编译更慢、内存更大。可选的 `regex::bytes` + `(?-u)` 组合换来的是速度，但对非 ASCII 文本必须自己保证边界安全。

## Offsets Are Bytes

`find` / `captures` 返回的 `start()` / `end()` 是**字节偏移**，不是字符下标。实测 `"名字: Robin"` 上匹配 `Robin`：

```
start=8 end=13，而整串 chars().count() = 9
```

`Robin` 从第 5 个字符开始（0 起算），但字节位置是 8——前面 `名字` 各占 3 字节、空格 1 字节。用 `&s[start..end]` 切片是对的（匹配边界一定落在 UTF-8 字符边界上），但把 `start()` 当日志里的"列号"、当 `chars().nth()` 的参数、或拿去切另一份字符串，都会错。

三条实践规则：

- 切片直接用 `m.as_str()`，不要自己 `&hay[m.start()..m.end()]`——前者免费且不会越界。
- 要换算成字符下标给编辑器/前端用，走 `hay[..m.start()].chars().count()`，注意这是 O(n)，别放进热循环。
- 跨行定位要自己算：正则只知道偏移，行号列号得靠 `hay[..offset].matches('\n').count()` 或维护行索引。

### Why Byte Offsets Are the Fast Path

"偏移是字节"不只是 API 形状问题，它直接决定吞吐量。同一份 8 MiB 文本，两种遍历方式的实测（rustc 1.98.1，aarch64-apple-darwin，release，2026-12-25）：

| 遍历方式 | 耗时 | 吞吐 |
| :--- | ---: | ---: |
| 纯 ASCII：`bytes()` 求和 | 0.61 ms | 13.8 GB/s |
| 纯 ASCII：`as_bytes().iter()` 求和 | 0.23 ms | 36.2 GB/s |
| 纯 ASCII：`chars()` 求和 | 9.33 ms | 0.90 GB/s |
| 汉字文本：`bytes()` 求和 | 0.19 ms | 43.8 GB/s |
| 汉字文本：`chars()` 求和 | 3.78 ms | 2.22 GB/s |
| 汉字文本：`char_indices().count()` | 0.35 ms | 24.2 GB/s |
| 汉字文本：`contains('没')` | 0.32 ms | 25.9 GB/s |
| 汉字文本：`to_lowercase()` | 40.99 ms | 0.20 GB/s |

三条读法：

1. **`chars()` 比 `bytes()` 慢 15–20 倍**（ASCII 9.33 / 0.61，汉字 3.78 / 0.19）。原因不是"解码贵"，而是 `bytes()` 可以被向量化成一次内存带宽扫描，`chars()` 必须逐位判断 UTF-8 前导字节、再组装成 `char`——一条数据依赖链，SIMD 用不上。这就是 `regex` 默认在字节上跑的物理原因。
2. **`char_indices().count()` 只比 `bytes()` 慢一点**（0.35 vs 0.19）：它只需跳过续接字节（`10xxxxxx`），不需要真的解码出码点。推论：**只需要"第几个字符"这类位置信息时，别解 `char`**。
3. **`to_lowercase()` 是另一个量级**（40.99 ms，慢 200 倍）：它要分配一个新 `String`，并按 Unicode 大小写映射逐字符展开（一个字符可能变成多个字符，比如 `ß` → `ss`）。凡是在循环里调 `to_lowercase()` 做比较的代码，都该换成 `eq_ignore_ascii_case` 或预先折叠。

字节偏移之所以必须落在字符边界上，也能用一个四字符的串看清楚：`"a汉b"` 的 `len()` 是 5，字符边界是 `[0, 1, 4, 5]`——`汉` 独占 `1..4`。所以 `&s[0..1]` 合法，而 `&s[0..2]` 直接 panic，诊断原文是：

```text
end byte index 2 is not a char boundary; it is inside '汉' (bytes 1..4 of string)
```

这段诊断比任何文档都精确：它既给出越界位置，也给出被切开的那一个字符及其字节区间。正则的 `start()`/`end()` 之所以能安全切片，正是因为它永远落在这样的边界上。

## What the Engine Refuses

三类 Perl 语法不是"慢"，而是**编译期直接拒绝**，错误信息里写得很清楚：

| 写法 | 错误 |
| :--- | :--- |
| `foo(?=bar)`、`(?<=foo)bar` | `look-around, including look-ahead and look-behind, is not supported` |
| `(a)\1` | `backreferences are not supported` |

拒绝的理由与上文的保证同源：自动机没有"记住某个组匹配了什么"的能力，也没法在零宽位置回头验证。硬要支持就必须引入回溯，线性保证随之失效。替代方案按推荐顺序：

- **改成两遍扫描**：先 `find` 拿到候选，再用普通代码检查前后文。绝大多数"我要 lookahead"的真实需求是"匹配后判断下一个字符"，第二遍判断比正则更清楚。
- **用捕获组 + 手工判定**：`(\w+)@(\w+)` 比 `(?<=\s)\w+(?=@)` 好读得多。
- **换引擎**：`fancy-regex` 提供有界回溯（backtrack limit 到了就报错），`pcre2` 绑定走 C 库。两者的代价是**不可信输入上的 ReDoS 风险回到你身上**，只能用在模式与文本都受控的场景。
- **降层用 `regex-automata`**：它支持 `earliest` 等模式，但同样不支持 lookaround——不支持的原因是引擎结构，不是 API 缺省。

## Greedy, Lazy, and Overlapping

三个日常最容易写错的地方，全部实测：

| 写法 | haystack | 结果 |
| :--- | :--- | :--- |
| `<.*>` | `<a><b>` | `["<a><b>"]`（贪婪，一次吃到末尾） |
| `<.*?>` | `<a><b>` | `["<a>", "<b>"]`（惰性，每次吃到最近的 `>`） |
| `aa`（`find_iter`） | `aaa` | 1 个匹配（**不重叠**） |
| `a*`（`find_iter`） | `bab` | `[(0,0), (1,2), (3,3)]`（含两个空匹配） |

两条推论。第一，**`find_iter` 不会重叠**：要找 `aaa` 里两个 `aa`，必须手工推进——`find_at(hay, last_start + 1)` 循环，并自己防零宽匹配的死循环。第二，`a*` 这类可以匹配空串的模式在 `find_iter` 里会产出零宽匹配（位置 0 和 3 处的 `(i,i)`），把"匹配数"当"出现次数"统计会多算；要只看非空匹配就加 `filter(|m| !m.is_empty())`，或者把模式写成 `a+`。

贪婪与惰性的选择还有性能含义：`<.*>` 在长文本上是"扫到末尾再回退"，`<.*?>` 是"边扫边试最近的收尾"，后者通常更快但语义是"最短匹配"。要"整块 HTML 标签配对"这种情况，两者都不对——那需要解析器，不是正则。

## Captures Cost More Than Match

同一个 haystack（2 万行日期）、同一个模式 `(\d{4})-(\d{2})-(\d{2})`，实测：

| 调用 | 耗时 | 差距 |
| :--- | :--- | :--- |
| `find_iter`（只取整体范围） | `0.93 ms` | 基线 |
| `captures_iter`（取三个组） | `3.70 ms` | 约 4 倍 |

倍数来自"每个组都要在自动机里开槽并回填"：捕获组把 `O(m*n)` 的状态推进变成带槽位的推进，组越多、槽位越多。所以只关心"有没有 / 在哪"时，别用 `captures`：

- 只想判断存在 → `is_match`（最早命中即返回，最便宜）。
- 只想要整体位置 → `find` / `find_at`。
- 需要组 → 优先命名组 `(?P<year>...)`，用 `caps.name("year")` 取值，比下标可读；只在确定模式不改时才用 `caps[1]`（下标越界是 panic）。
- 同一 haystack 上要多次取组 → 用 `captures_read_at` 复用一个 `Captures` 对象，避免每次分配。

## Sets, Replacement, and Split

`RegexSet` 解决的是"一次扫描，判断命中哪些模式"，而不是"哪个先命中"。实测 200 个 `\bkeywordN\b` 模式、一段只提到两个关键词的文本：

| 做法 | 耗时 | 结果 |
| :--- | :--- | :--- |
| `RegexSet::matches` | `90.5 µs` | `[7, 150]` |
| 200 个 `Regex` 逐个 `is_match` | `520.8 µs` | `[7, 150]` |

差距来自"一次扫完 vs 扫 200 次"。`RegexSet` 不给匹配位置、也不给捕获组——它的定位是**第一道过滤器**：先用集合判定"这段文本涉及哪些规则"，再对命中的那几条做完整匹配。

替换的三个易错点，实测（模式 `(\w+)@(\w+)`，输入 `me@host`）：

| 写法 | 结果 | 说明 |
| :--- | :--- | :--- |
| `replace_all(s, "$2 at $1")` | `host at me` | `$N` 展开，是默认行为 |
| `replace_all(s, "literal $1")` | `literal me` | 字面量里的 `$1` 也会被展开 |
| `replace_all(s, NoExpand("literal $1"))` | `literal $1` | 要字面 `$` 必须 `NoExpand` |

`split` 则是"分隔符被吃掉"的语义：`re.split("a@b c@d")` 得到 `["", " ", ""]`——两个匹配各自被拿掉，剩下的三段分别是空串、空格、空串。文本以匹配开头或结尾时必然出现空串，统计分段数时要 `filter(|s| !s.is_empty())`。

## Building Patterns Safely

模式来自配置、用户输入或规则库时，`Regex::new` 的默认限额不够用——`O(m*n)` 里的 `m` 会跟着模式膨胀，而计次重复（`a{1,1000}`）在编译期会被真正展开。要显式设限：

```rust
use regex::RegexBuilder;

let re = RegexBuilder::new(&user_pattern)
    .size_limit(1 << 20)   // 编译产物上限，挡住"模式本身就很大"
    .dfa_size_limit(1 << 20)
    .build()?;             // 错误类型仍是 regex::Error，含大小超限
```

配合三条外围约束：模式长度先截断（文档建议"先给小的长度上限，需要再放"）、编译放到请求路径之外（31.5 µs × 每秒上千次也不便宜）、以及把"编译失败"当成配置错误返回给使用者（而不是 panic）。

## Choosing the Right Tool

正则不是文本处理的默认答案。同一条需求往往有更便宜的形状：

| 需求 | 首选 | 为什么不是正则 |
| :--- | :--- | :--- |
| 判断是否包含某段字面量 | `str::contains`，或 `memchr` / `aho-corasick` 做多模式 | 正则能编出等价自动机，但多了编译步骤；多模式用 `aho-corasick` 与 `RegexSet` 同量级、语义更明确 |
| 按固定分隔符切分 | `str::split` / `splitn` | 固定分隔符不需要自动机 |
| 取第 n 个字段 | `str::split_whitespace().nth(n)` | 更可读，也没有编译成本 |
| 解析 JSON / HTML / 配置文件 | `serde_json` / `scraper` / `toml` | 嵌套结构需要栈，正则没有栈；用正则解析嵌套是"在错误的抽象层工作" |
| 词法分析（标识符、数字、注释） | 手写扫描器或 `logos` | 正则在"最长匹配 + 回退"上没问题，但状态迁移与错误位置要自己补 |
| 非 UTF-8 / 二进制协议 | `regex::bytes::Regex` 或手写 | 字符类语义在字节上不成立，且边界检查得自己做 |
| 需要 lookaround 且输入受控 | `fancy-regex` / `pcre2`，并设回溯上限 | 线性保证换功能，风险自担 |

一条横向对照值得记住：`aho-corasick` 对纯字面量多模式搜索比 `RegexSet` 更快，因为它不需要自动机上的字符类处理；而 `RegexSet` 的优势是模式里能有 `\b`、`\d` 这类结构。选型时先问"我的模式里有没有真正的类与断言"，没有就用字面量搜索。

## Common Pitfalls

1. **每次调用都 `Regex::new`**：实测 31.5 µs/次 vs 复用 70 ns/次，差 470 倍；用 `LazyLock` / `OnceLock` / 结构体字段。
2. **在不可信的长文本上 `find_iter` 一个"处处能匹配"的模式**：`O(m*n²)`，实测 16 000 字节就要 259 ms；要么换 `earliest` 模式，要么改成"先 `is_match` 再定位"。
3. **把 `start()` 当字符下标**：它是字节偏移，`"名字: Robin"` 里 `Robin` 的起点是 8，不是 5。
4. **以为 `\w` 只匹配 `[A-Za-z0-9_]`**：默认是 Unicode 词字符，汉字与 `é` 都算；要 ASCII 语义加 `(?-u:`。
5. **写 lookahead 期待它能编译**：直接报错；改用两遍扫描或捕获组 + 手工判断。
6. **`a*` 的匹配数当出现次数**：零宽匹配会被计入，实测 `"bab"` 上有 3 个匹配但只有 1 个非空。
7. **用 `captures` 只为了判断"有没有"**：`captures_iter` 比 `find_iter` 贵约 4 倍。
8. **`replace_all` 的字面量里带 `$`**：会被当展开语法；要字面量用 `NoExpand`。
9. **`split` 结果没滤空串**：起止位置是匹配时必然有空串，实测 `["", " ", ""]`。
10. **模式来自用户却不设 `size_limit`**：`{1,1000}` 这类计次重复在编译期真展开，`m` 会失控；这是"不可信模式"比"不可信文本"更危险的地方。
11. **拿正则解析嵌套结构**：没有栈就没有嵌套；JSON/HTML 用解析器，正则只做行级提取。

## Links

- [Std_IO](/docs/CS/Rust/Std_IO.md)
- [CLI](/docs/CS/Rust/CLI.md)
- [Performance](/docs/CS/Rust/Performance.md)
- [Error_Handling](/docs/CS/Rust/Error_Handling.md)
- [Ecosystem](/docs/CS/Rust/Ecosystem.md)
- [Serde](/docs/CS/Rust/Serde.md)

## References

1. [regex — crates.io 文档（含保证与限额章节）](https://docs.rs/regex/latest/regex/)
2. [regex 语法参考](https://docs.rs/regex/latest/regex/#syntax)
3. [regex-automata — 更低层的自动机 API](https://docs.rs/regex-automata/latest/regex_automata/)
4. [aho-corasick](https://docs.rs/aho-corasick/latest/aho_corasick/)
5. [fancy-regex — 支持 lookaround 与反向引用](https://docs.rs/fancy-regex/latest/fancy_regex/)
6. [Regular Expression Denial of Service（ReDoS）](https://owasp.org/www-community/attacks/Regular_expression_Denial_of_Service_-_ReDoS)
