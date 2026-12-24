## Introduction

`java.util.regex` 是 JDK 标准库自带的正则实现（`java.base` 模块），由 `Pattern`（编译后的模式）与 `Matcher`（一次匹配的状态机）两个核心类组成。Java 正则的引擎是**递归回溯式 NFA**：`Pattern.compile` 把正则字符串解析成一棵 `Node` 对象树，`Matcher` 从输入串的候选起点开始按节点递归尝试，失败就回溯换下一条路径。这种实现支持反向引用、环视与捕获组等完整特性，代价是最坏情况下存在指数级回溯（ReDoS）与深递归栈溢出的风险。

本页覆盖 API 模型、常用语法与 flag、引擎内部结构、替换/分割 API，以及面向不可信输入的安全边界；基线为 **JDK 25 LTS**。

<div style="text-align: center;">

![Java 正则引擎：Pattern 编译与 Matcher 回溯](./img/regex-engine-sketch.svg)

</div>

<p style="text-align: center;">
图 1. Java 正则引擎：左侧是 Pattern 编译出的 Node 树与 Matcher 的回溯匹配，右侧是回溯放大与线性匹配的取舍。
</p>

## Core API

### Pattern and Matcher

`Pattern` 是**线程安全且不可变**的编译结果，可被多个线程共享；`Matcher` 保存一次匹配的可变状态（当前输入、捕获组边界、上次匹配位置），**不是线程安全的**，不要跨线程复用。

```java
Pattern p = Pattern.compile("(?<user>[a-z0-9_]+)@(?<host>[a-z0-9.]+)");
Matcher m = p.matcher("rob@example.com");
if (m.matches()) {
    System.out.println(m.group("user") + " @ " + m.group("host"));
}
```

典型 API 分工：

| 类/接口 | 角色 | 关键方法 |
| :-- | :-- | :-- |
| `Pattern` | 编译后的正则 | `compile`、`matcher`、`split`、`splitAsStream`、`asPredicate`、`quote` |
| `Matcher` | 匹配器（有状态） | `matches`、`find`、`lookingAt`、`group`、`start` / `end`、`replaceAll`、`appendReplacement`、`results` |
| `MatchResult` | 匹配结果只读视图 | `group`、`start` / `end`、`namedGroups`（20+）、`hasMatch`（20+） |
| `PatternSyntaxException` | 非法正则 | 编译或解析时抛出 |

`String.matches` / `replaceAll` / `replaceFirst` 每次调用都会**重新编译**正则（`String.matches` 内部就是 `Pattern.matches`）；`String.split` 只有对「单字符字面量分隔符」（如 `split("-")`、`split("\\.")`）才走不编译的快速路径，其余情况同样每次 `Pattern.compile`。循环或高频路径上先 `Pattern.compile` 一次再反复 `matcher(input)`。

### Match Modes

三种入口语义不同，不要混用：

| 方法 | 匹配范围 | 典型用途 |
| :-- | :-- | :-- |
| `matches()` | 整个输入都必须匹配 | 格式校验（整个串是合法日期） |
| `lookingAt()` | 从输入开头开始，匹配成功即返回，不要求到结尾 | 前缀匹配 |
| `find()` | 从当前位置起找**任意位置**的下一次匹配，推进 `start` 到匹配之后 | 提取、扫描文本 |

```java
Matcher m = Pattern.compile("\\d+").matcher("a12b345");
while (m.find()) {
    System.out.println(m.group());  // 12, 345
}
```

`find(int start)` 可重置起点；`reset()` 把输入位置重置到 0；`usePattern(p)` 可复用同一个 `Matcher` 换模式，但这意味着捕获组状态也会被重置，复用前确认调用方语义。

## Pattern Syntax and Flags

### Syntax Overview

Java 正则语法与 PCRE 大体相似，常用构件：

| 构件 | 示例 | 说明 |
| :-- | :-- | :-- |
| 字符类 | `[abc]`、`[^0-9]`、`[a-z&&[^aeiou]]` | 范围与交集（Java 的 `&&` 是特色写法） |
| 预定义类 | `\d`、`\w`、`\s`、`\D`、`\W`、`\S` | 默认只按 US-ASCII 匹配；开 `UNICODE_CHARACTER_CLASS` 后按 Unicode 属性 |
| 量词 | `?`、`*`、`+`、`{n,m}` | 默认**贪婪**；后缀 `?` 变**勉强**（lazy）；后缀 `+` 变**占有**（possessive，不回溯） |
| 捕获组 | `(x)`、`(?<name>x)` | 编号从 1 开始；命名组通过 `group("name")` 访问（JDK 7+） |
| 非捕获组 | `(?:x)` | 只分组不捕获，减少 `groups` 数组开销 |
| 分支 | `a|b` | 从左到右尝试，左分支成功后有失败时回溯到右分支 |
| 边界 | `^`、`$`、`\b`、`\B`、`\A`、`\z` | 受 `MULTILINE` / `UNIX_LINES` 影响 |
| 环视 | `(?=x)`、`(?!x)`、`(?<=x)`、`(?<!x)` | 零宽断言；后顾长度必须是有限或可确定上界 |
| 反向引用 | `\1`、`\k<name>` | 引用之前捕获组的内容，会把引擎锁在回溯路径上 |
| 嵌入标志 | `(?i)`、`(?i:...)`、`(?u)`、`(?m)`、`(?s)`、`(?x)`、`(?U)` | 可作用于全局或部分表达式 |

### Flags

`Pattern.compile(regex, flags)` 的 flag 常量（也是内联 `(?i)` 等语法对应的位）：

| Flag | 常量 | 作用 |
| :-- | :-- | :-- |
| `CASE_INSENSITIVE` | `0x02` | 默认仅对 US-ASCII 忽略大小写 |
| `UNICODE_CASE` | `0x40` | 配合前者做 Unicode 大小写折叠 |
| `UNICODE_CHARACTER_CLASS` | `0x100` | 让 `\d` / `\w` / `\s` / POSIX 类按 Unicode 定义（隐含 `UNICODE_CASE`，有性能代价） |
| `MULTILINE` | `0x08` | `^` / `$` 匹配行首/行尾而非整个输入 |
| `UNIX_LINES` | `0x01` | 只把 `\n` 当行终止符 |
| `DOTALL` | `0x20` | `.` 匹配换行符 |
| `COMMENTS` | `0x04` | 允许空白与 `#` 注释（ verbose 模式） |
| `LITERAL` | `0x10` | 按字面量匹配，不做元字符解释（`Pattern.quote` 不是它） |
| `CANON_EQ` | `0x80` | Unicode 规范等价比较（例如 `a\u030A` 匹配 `å`），内存代价高 |

## Engine Internals

`Pattern.compile` 走 `new Pattern(regex, flags)`，再把正则解析为内部 `Node` 树（`Slice` / `CharProperty` / `Loop` / `Branch` / `GroupHead` / `BackRef` 等节点类都在 `Pattern.java` 中）。真正执行匹配的是 `Matcher.match(int from, int anchor)`：

```java
boolean match(int from, int anchor) {
    this.hitEnd = false;
    this.requireEnd = false;
    from        = from < 0 ? 0 : from;
    this.first  = from;
    this.oldLast = oldLast < 0 ? from : oldLast;
    for (int i = 0; i < groups.length; i++)
        groups[i] = -1;
    for (int i = 0; i < localsPos.length; i++) {
        if (localsPos[i] != null)
            localsPos[i].clear();
    }
    acceptMode = anchor;
    boolean result = parentPattern.matchRoot.match(this, from, text);
    if (!result)
        this.first = -1;
    this.oldLast = this.last;
    this.modCount++;
    return result;
}
```

这段代码说明了三个实现事实：

1. **状态在 `Matcher` 上**：每次匹配前清空 `groups`（捕获组边界）与 `localsPos`（循环失败起点等局部状态槽）；`matchRoot.match(this, from, text)` 递归执行节点树。
2. **回溯是递归**：`Node` 的 `match` 返回 `boolean`，失败时由父节点改试其它位置/分支；匹配深度随输入长度与嵌套量词增长，所以超长输入或深层嵌套可能触发 `StackOverflowError`（编译期同样可能因为正则太长而栈溢出，`Pattern` 构造器会捕获 `StackOverflowError` 并翻译成 `PatternSyntaxException`）。
3. **优化与陷阱并存**：源码对顶层贪婪 `Loop` / `Curly` 在「模式里没有反向引用」时做 `stop-exponential-backtracking` 优化——用 `localsPos[posIndex]` 的 `IntHashSet` 记住已失败的起点，同一位置不再重复回溯；但它只覆盖特定形态，嵌套量词 `(a+)+`、歧义分支 `(a|aa)+` 等结构仍然会指数级爆炸。

`Matcher` 的 `hitEnd()` / `requireEnd()` 用于流式或增量匹配：当前输入若继续追加字符，匹配结果可能变化。这是唯一能判断「读够没有」的提示，不是超时机制。

## Matcher Operations and Replacement

### Groups and Positions

```java
Matcher m = Pattern.compile("(?<key>\\w+)=(?<val>\\w+)").matcher("a=1 b=2");
while (m.find()) {
    String key = m.group("key");
    int start = m.start("val");
    int end = m.end("val");
}
```

- `group()` = `group(0)`（整个匹配）；未参与匹配的捕获组返回 `null`；
- `group(name)` 找不到名字抛 `IllegalArgumentException`；未调用 `find`/`matches` 前调用 `group` 抛 `IllegalStateException`；
- `toMatchResult()` 快照可用于延迟处理（`MatchResult` 自 JDK 20 起提供 `namedGroups()` 与 `hasMatch()` 默认方法）；
- `Matcher.results()`（JDK 9）把 `find` 循环变成 `Stream<MatchResult>`，适合 `flatMap` 一类管道。

### Replacement

```java
String replaced = m.replaceAll("${key} -> $0"); // $0 整段，${name} 命名组
Matcher.quoteReplacement("$1\\$");               // 把字面量变成替换安全串

StringBuilder sb = new StringBuilder();
Matcher m2 = Pattern.compile("(\\w+)").matcher("hello world");
while (m2.find()) {
    m2.appendReplacement(sb, "[" + m2.group(1).toUpperCase() + "]");
}
m2.appendTail(sb);                               // [HELLO] [WORLD]
```

- 替换串里的 `$n` / `${name}` 是组引用，`\\` 是转义；**把用户输入当替换串时必须**先过 `Matcher.quoteReplacement`，否则 `$` 会被当成组引用甚至抛 `IllegalArgumentException`；
- `replaceAll(Function<MatchResult, String>)`（JDK 9）允许按匹配动态生成替换文本；函数返回值仍按替换模板解析 `$` / `\`，返回字面量含 `$` 时先过 `Matcher.quoteReplacement`，返回 `null` 会抛 `NullPointerException`；
- `appendReplacement` / `appendTail` 是流式写法，适合大文本或匹配时还要查库里数据的场景；
- `split` 的 `limit` 参数：`limit > 0` 限制分割份数，`0` 丢弃尾部空串，负数保留全部；`Pattern.splitWithDelimiters`（JDK 21）把分隔符本身也留在结果数组里，解析需要保留分隔符的表达式时比手写 `find` 循环方便。

## Security and ReDoS

### Catastrophic Backtracking

回溯引擎的正确性不是问题，**最坏时间复杂度**才是：正则 `(a+)+$` 匹配 `"aaaaaaaaaaaaaaaaaaaaaaaaaaaaaa!"` 时，每个 `a` 都有「归到外层还是内层」两种选择，失败后回溯遍历约 2^n 条路径；`(a|aa)+`、`(.*a){20}`、嵌套量词 + 重叠分支都能构造同类问题。线上表现是单条线程 CPU 100%、请求堆积，且没有任何异常日志。

不可信输入（用户名、URL、日志字段、HTTP header）进入正则前，至少做一层防护：

1. **限制输入长度**：对校验类输入设上限（如 ≤ 256 字符），这是最便宜且最有效的措施；
2. **避免嵌套量词与歧义分支**：把 `(a+)+` 改成 `a+`；把 `(.*)*` 改成 `.*`；对「只取最后一次」的重复用占有量词 `*+` / `++` 或原子组 `(?>...)`，直接放弃回溯点；
3. **固定字符类与锚点**：能用 `matches()` 全串锚定就不要用未锚定的 `find()`；用 `^` / `$` / `\A` / `\z` 约束起点；
4. **替换为线性时间方案**：Java 标准库没有 RE2 风格的线性引擎；高风险入口可改用 RE2/J、Hyperscan（native）、或干脆写一个状态机/解析器（例如校验 URL、邮箱、JSON 用专门解析器）；
5. **隔离**：无法避免复杂正则时，把匹配放到独立线程池并加超时/熔断（`Future.get(timeout)` 只能放弃结果，不能可靠杀死仍在回溯的线程，最好配合独立进程或队列限流）。

### Other Security Notes

- **`Pattern.quote`** 用于把用户提供的**字面量**拼进正则（如关键字搜索），转义所有元字符；不要手写 `replace` 转义；
- **`CANON_EQ` 的内存风险**：JDK 文档标注它有「moderate risk of memory exhaustion」，不要对不可信输入开启；
- **异常信息**：`PatternSyntaxException` 会把正则片段带回给调用方，接口返回错误时不要原样回显内部正则或输入；
- **日志注入**：用正则从日志提取内容再拼输出时，注意控制字符与换行转义（日志系统侧也要做）。

## Performance Notes

- 预编译 `Pattern`；`String.matches` / `replaceAll` / `replaceFirst` 每次都会编译，`split` 也只对单字符字面量分隔符走快速路径，热路径不要依赖这些便捷方法；
- 优先**非捕获组** `(?:...)`，只有需要 `group(n)` 时才捕获；
- 简单子串查找（`indexOf` / `contains`）比正则快一个量级；只有模式规则需要才用正则；
- `Matcher` 不适合缓存复用：每个线程/每次匹配新建一个，或在同一线程内显式 `reset` / `usePattern`；
- `Matcher.find()` 在匹配失败时会扫描整个输入；已知前缀时先 `indexOf` 粗筛或用前缀字面量 `Pattern.compile("literal.*")` 触发引擎的前缀 `Slice` 优化；
- 大批量文本优先 `splitAsStream` / `Matcher.results()` 惰性处理，避免一次性生成巨大的中间数组；
- `Pattern` 是 `Serializable`，但序列化只保存模式串与 flags，反序列化后延迟到首次 `matcher()` 才编译——反序列化路径不要假设模式已校验过。

## Version Baseline

| 版本 | 变化 |
| :-- | :-- |
| JDK 7 | 命名捕获组、`UNICODE_CHARACTER_CLASS` |
| JDK 8 | `Pattern.splitAsStream`、`asPredicate`、`asMatchPredicate` |
| JDK 9 | `Matcher.results()`、`replaceAll(Function)`、`appendReplacement(StringBuilder, ...)` 重载 |
| JDK 20 | `MatchResult.namedGroups()`、`MatchResult.hasMatch()` 默认方法 |
| JDK 21 | `Pattern.splitWithDelimiters` |
| JDK 25 | 正则 API 无破坏性变化，以本页所述行为为准 |

（`String.split` / `String.replaceAll` 的便捷方法自 JDK 1.4/1.5 就有，新代码优先直接持 `Pattern`。）

## Common Pitfalls

- **`split(".")` 得到空数组**：`.` 是元字符，按字面量切分要写 `"\\."` 或 `Pattern.quote(".")`；`split("|")` 同理（`|` 是分支运算符）；
- **`matches()` 与 `find()` 混用**：`matches()` 永远全串匹配，`Matcher` 未调用 `find()` 时 `group()` 抛 `IllegalStateException`；
- **`\d` 只认 ASCII 数字**：默认 `\d` = `[0-9]`，要匹配全角数字或阿拉伯-印度数字必须 `UNICODE_CHARACTER_CLASS`（`(?U)` 或 flag）；
- **`$` 不等于「字符串结尾」**：默认 `$` 在最后一个行终止符之前也成立；要严格结尾用 `\z`（`\Z` 在末尾可选换行前匹配），多行模式用 `MULTILINE` 的 `^` / `$` 语义；
- **`Matcher` 当静态共享**：`Matcher` 有可变状态，跨线程共享会得到错乱捕获组；共享的只能是 `Pattern`；
- **替换串带 `$`**：`replaceAll("$1")` 是组引用，插入用户字面量必须 `Matcher.quoteReplacement`；
- **性能只盯「正则写法」不看输入规模**：回溯风险与输入长度正相关，先限制输入再谈正则优化；
- **环视写可变长度后顾**：Java 的后顾断言需要可确定最大长度（有限量词可以，`*` / `+` 不行）；不满足时编译期报 `PatternSyntaxException`。

## Links

- [JDK basics](/docs/CS/Java/JDK/Basic/Basic.md)
- [String](/docs/CS/Java/JDK/Basic/String.md) — `matches` / `split` / `replaceAll` 的便捷方法
- [JDK](/docs/CS/Java/JDK/JDK.md)
- [JVM](/docs/CS/Java/JDK/JVM/JVM.md) — 线程栈与 `StackOverflowError` 的背景

## References

1. [Java SE 25 API: java.util.regex.Pattern](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/regex/Pattern.html)
2. [Java SE 25 API: java.util.regex.Matcher](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/regex/Matcher.html)
3. [Java SE 25 API: java.util.regex.Package Summary](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/regex/package-summary.html)
4. [OWASP: Regular Expression Denial of Service](https://owasp.org/www-community/attacks/Regular_expression_Denial_of_Service_-_ReDoS)
5. [Unicode Technical Standard #18: Unicode Regular Expressions](https://www.unicode.org/reports/tr18/)