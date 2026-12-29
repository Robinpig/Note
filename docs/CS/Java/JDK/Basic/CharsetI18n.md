## Introduction

Java 的文本处理有两条互相独立、经常被混在一起的轴：

- **字符集（Charset）**：字节流 ↔ Unicode 字符的编解码规则，属于 `java.nio.charset`；决定「文件/网络/数据库里的字节怎样变成 `String`，以及反过来」。
- **国际化（Internationalization / i18n）**：面向特定 `Locale` 的格式化、解析、排序、消息模板与资源加载，属于 `java.text`、`java.util`（`Locale` / `ResourceBundle` / `Currency`）与 `java.time.format`。

Java 的 `char` 与 `String` 内部是 **UTF-16 code unit**（JDK 9 起 Compact Strings 用 `byte[] + coder`：能放进 Latin-1 时用单字节，否则用 UTF-16）；所以 `String.length()` 数的是 UTF-16 单元而不是 Unicode code point，更不是用户感知的「字符」（grapheme）。大多数线上乱码/截断问题都来自「默认字符集假设」；大多数日期、金额、排序差异来自「默认 Locale 假设」。

<div style="text-align: center;">

![字符与本地化两层模型：字节 ↔ Charset ↔ Unicode ↔ Locale 格式化/排序/资源包](./img/charset-i18n-map-sketch.svg)

</div>

<p style="text-align: center;">图 1. 字符与本地化两层模型：字节 ↔ Charset ↔ Unicode ↔ Locale 格式化/排序/资源包：下半是 JDK 18 起的 UTF-8 默认与 native/console 编码边界，上半是 Locale 资源与格式化器。</p>

## Charset Model

### Core Types

- `Charset`：不可变、线程安全的字符集实例；获取方式 `StandardCharsets.UTF_8`、`Charset.forName("GBK")`、`Charset.isSupported(name)`、`Charset.availableCharsets()`、`Charset.defaultCharset()`。
- `StandardCharsets`：保证所有 JVM 都有的六种：`US_ASCII`、`ISO_8859_1`、`UTF_8`、`UTF_16BE`、`UTF_16LE`、`UTF_16`（`UTF_16` 带 BOM，解码时按 BOM 决定字节序）。
- `CharsetDecoder` / `CharsetEncoder`：**有状态、非线程安全**，一个实例只能串行 decode/encode 一段流；需要并发就每次 `newDecoder()` / `newEncoder()`。
- `CodingErrorAction`：`REPORT`（抛 `MalformedInputException` / `UnmappableCharacterException`）、`REPLACE`（替换为 replacement）、`IGNORE`（丢弃，通常不要用）。

### REPORT vs REPLACE

这是一个高频陷阱：**`Charset.newDecoder()` / `newEncoder()` 默认动作是 `REPORT`**；而 `new String(bytes, charset)`、`Charset.decode(ByteBuffer)` 这类便利方法、`InputStreamReader` / `OutputStreamWriter` 在内部把 action 设成了 `REPLACE`。结果是：

- 用 `new String(raw, UTF_8)` 读坏字节不会报错，只会悄悄变成 `U+FFFD`（``）；
- 用 `Files.readString` / `Files.writeString` 默认 UTF-8，遇到非法字节会抛 `IOException`（`MalformedInputException`）而不是替换；
- 要严格校验入参，显式构造 decoder 并保持 `REPORT`：

```java
CharsetDecoder dec = StandardCharsets.UTF_8.newDecoder()
        .onMalformedInput(CodingErrorAction.REPORT)
        .onUnmappableCharacter(CodingErrorAction.REPORT);
try (Reader r = new BufferedReader(new InputStreamReader(in, dec))) {
    // Reader 读取期间遇到非法字节会抛 MalformedInputException（IOException 子类）
}
```

编码侧的默认替换字节通常是 `?`（ASCII 0x3F），且 `replaceWith(byte[])` 只能设为本字符集可编码的字节；对严格协议/文件名，用 `REPORT` 捕获不可映射字符而不是输出 `?`。

### Extended Charsets

`java.base` 内置常用字符集（UTF-8 / UTF-16 / UTF-32、US-ASCII、ISO-8859-1、GB18030、CESU-8 等）；**ISO-8859 其他子集、Big5、Shift_JIS、EUC-JP、IBM 双字节等扩展字符集在 `jdk.charsets` 模块**（`sun.nio.cs.ext.ExtendedCharsets` 提供 `CharsetProvider`）。完整 JDK 默认包含该模块；用 `jlink` 裁运行时若业务要读 Big5/Shift_JIS/EUC-JP/ISO-8859-2 等，必须显式加：

```shell
jlink --add-modules java.base,jdk.charsets --output runtime-min
```

`CharsetProvider` 是 SPI：自定义字符集实现 `java.nio.charset.spi.CharsetProvider` 并注册到 `META-INF/services/java.nio.charset.spi.CharsetProvider`/模块 `provides`。

## UTF-8 Defaults Since JDK 18

[JEP 400](https://openjdk.org/jeps/400) 从 JDK 18 起把 **`file.encoding` 默认值改为 UTF-8**，但仍保留平台相关编码的读取入口。JDK 25 启动时由 `jdk.internal.util.SystemProps` 计算：

| 属性 | 含义 | 默认值 | 能否命令行覆盖 |
| :-- | :-- | :-- | :-- |
| `file.encoding` | 默认字符集（`Charset.defaultCharset()` 的来源） | `UTF-8` | 可以；`-Dfile.encoding=COMPAT` 表示回退到 `native.encoding` |
| `native.encoding` | 操作系统本地编码（Windows 中文版可能是 GBK） | 由平台决定 | 平台决定，不可覆盖 |
| `stdin.encoding` / `stdout.encoding` / `stderr.encoding` | 标准流/控制台编码 | 通常继承 `native.encoding`，可被终端/启动器覆盖 | 可以（如 `-Dstdout.encoding=UTF-8`） |
| `sun.jnu.encoding` | 文件名/路径与本地系统交互的编码 | 平台决定 | 不可覆盖 |

因此：

- `new String(bytes)`、`String.getBytes()`、`new FileReader(file)` / `new FileWriter(file)`、`new InputStreamReader(in)`、`new OutputStreamWriter(out)`、`Files.readString(path)` / `Files.writeString(path, s)`、`PrintStream(File)` 等**不带 Charset 的构造**，在 JDK 18+ 默认都是 UTF-8；但为了可读性与确定性，**跨边界代码应始终显式传 `StandardCharsets.UTF_8`**，不要依赖默认值。
- 控制台/管道仍可能是 `native.encoding`：`System.out.println("中文")` 重定向到文件时，字节编码由 `stdout.encoding` 决定，不一定是 UTF-8；CI/容器里显式设 `-Dstdout.encoding=UTF-8 -Dstderr.encoding=UTF-8` 或用 `file.encoding=UTF-8` 明确口径。
- `Charset.defaultCharset()` 在 JDK 18+ 默认返回 `UTF-8`（除非显式 `-Dfile.encoding=...`）；`Charset.forName("UTF-8")` 不依赖默认值。
- **BOM**：UTF-8 的 BOM（`EF BB BF`）不会被 `UTF_8` 解码器自动剥离，会变成首字符 `U+FEFF`；读 Windows 生成的 CSV/XML 时要么在解析器层处理，要么自己检查并跳过前 3 字节。`UTF_16` 解码器会识别 BOM。

## Charset Pitfalls

- **`String.length()` 与 code point**：emoji、生僻字在 UTF-16 中是代理对（surrogate pair），`length()` 为 2；用 `codePointCount(0, s.length())` 统计 code point，用 `s.codePoints()` 遍历，用 `BreakIterator.getCharacterInstance()` 处理用户感知字符（grapheme，可能由多个 code point 组成，如国旗/肤色/组合音标）。
- **按字节截断字符串**：`String.substring` 按 UTF-16 索引，可能把代理对切成两半；按字节截断 UTF-8 也可能切在多字节序列中间导致非法输入，应先按字符/码点边界切，再编码。
- **乱码定位**：先确认「写入时的字节」与「读取时声明的字符集」是否一致，再看是否经过默认编码的 `Reader/Writer`；数据库/HTTP 要分别核对连接字符集与 `Content-Type` 的 charset。
- **`URLEncoder` / `URLDecoder`**：它们是 `application/x-www-form-urlencoded` 语义，把空格编码为 `+`、把 `+` 解码为空格；拼 URL **path** 时不能直接用它（字面 `+` 会被误解码），应使用 URI 组件编码或 `URLEncoder.encode(s, UTF_8).replace("+", "%20")`。且必须传 `StandardCharsets.UTF_8`。
- **`Charset.forName` 异常**：不支持 charset 抛 `UnsupportedCharsetException`，名字非法抛 `IllegalCharsetNameException`，两者都是 `IllegalArgumentException` 子类；先 `isSupported` 或捕获处理，而不是让配置错误在启动后随机爆。
- **默认编码写进网络/文件协议**：JDK 18 默认 UTF-8 不代表对端也是；跨系统协议显式声明 charset，并在协议头写 `charset=utf-8`。

## Locale and Internationalization

### Locale Basics

- `Locale` 表示语言 + 国家/地区 + 变体（`Locale.forLanguageTag("zh-CN")`、`Locale.US`、`Locale.ROOT`）；`Locale.getDefault()` 由 `user.language` / `user.country` / `user.variant` 系统属性初始化。
- **默认 Locale 是 JVM 全局可变状态**：`Locale.setDefault(...)` 影响所有线程的格式化/解析/大小写转换。服务端不要按请求改全局默认；在格式化方法里**显式传 `Locale`**，或按请求传参。
- `Locale.Category.DISPLAY` 与 `Locale.Category.FORMAT` 可以分别设置；`getDefault(Category)` 读取，`Locale.getDefault()` 返回 `DISPLAY`。做金额/日期格式化时通常应使用 `FORMAT` 或显式传入业务 Locale。
- **`Locale.ROOT`**：与语言无关的中性 Locale，用于协议、日志、文件名、大小写归一（`toUpperCase(Locale.ROOT)`、`String.format(Locale.ROOT, ...)`、`DecimalFormat` 的 `Locale.ROOT`），避免土耳其语 `i`/`I` 与阿拉伯数字等地化差异污染技术标识。

### Locale Data and ResourceBundle

- **Locale provider**：JDK 25 默认只按 **CLDR** 解析 locale 数据（末尾追加 `FALLBACK` 兜底）；旧的 `COMPAT` / `JRE` provider 已在 JDK 25 移除，设置 `-Djava.locale.providers=COMPAT` 只会告警并被忽略。`SPI`/`HOST` 仍可显式指定（如使用宿主操作系统的 locale 数据或自定义 SPI），但应验证跨平台一致性。
- **`jdk.localedata` 模块**：提供 US 以外 locale 的资源数据；完整 JDK 默认包含，`jlink` 自定义镜像若需要多语言，必须 `--add-modules jdk.localedata`，否则非英语 locale 会退化为根资源。
- **`ResourceBundle`**：`ResourceBundle.getBundle("messages", locale)` 按 `messages_zh_CN` → `messages_zh` → `messages` 查找，支持 `.properties` 与 `ListResourceBundle` / 类资源包；找不到 bundle 抛 `MissingResourceException`。
- **属性文件编码**：JDK 9 起 `PropertyResourceBundle` 默认按 **UTF-8** 读取 `.properties`（不再必须 `\uXXXX` 转义）；兼容旧文件可设 `-Djava.util.PropertyResourceBundle.encoding=ISO-8859-1`，新项目统一 UTF-8。
- **`MessageFormat`**：`new MessageFormat("共 {0} 项，金额 {1,number,currency}", locale).format(new Object[]{count, amount})` 按 Locale 处理数字/日期/货币；`MessageFormat` 非线程安全，单例复用会串状态；单引号是转义符（字面单引号写 `''`），用户数据里的 `{}` 不会二次解析但拼接模板时仍要小心。
- **`ResourceBundle.Control`**：可自定义加载策略（缓存、父链、编码），但会绕过模块化资源封装，模块化项目优先用 `ResourceBundleProvider` 服务提供者。

### Formatting, Parsing and Collation

| 需求 | 推荐 API | 注意 |
| :-- | :-- | :-- |
| 数字/货币/百分比 | `NumberFormat.getNumberInstance(locale)`、`CompactNumberFormat`、`DecimalFormat` | `NumberFormat` / `DecimalFormat` **非线程安全**；解析金额用 `setParseBigDecimal(true)` 避免 `double` 精度丢失 |
| 日期时间 | `DateTimeFormatter.ofPattern(pattern, locale)` | `DateTimeFormatter` 不可变且线程安全（见 [DateTime](/docs/CS/Java/JDK/Basic/DateTime.md)）；`SimpleDateFormat`/`DateFormat` 非线程安全 |
| 格式化输出 | `String.format(locale, fmt, args)` | 日志/协议用 `Locale.ROOT`，面向用户用请求 Locale |
| 字符串排序 | `Collator.getInstance(locale)` / `CollationKey` | `String.compareTo` 按 UTF-16 码元排序，不是语言字典序；`Collator` 非线程安全，强度用 `setStrength(PRIMARY/SECONDARY/TERTIARY/IDENTICAL)` |
| Unicode 归一化 | `Normalizer.normalize(s, Form.NFC/NFD/NFKC/NFKD)` | é 可能由 `U+00E9` 或 `e + U+0301` 表示；比较/搜索/入库前统一 NFC，兼容等价用 NFKC（会改变全角/合字，慎用） |
| 分词/断行 | `BreakIterator.getWordInstance/LineInstance/CharacterInstance(locale)` | 不同语言断词规则不同，不要用空格 split 处理 CJK/泰语 |
| 双向文本 | `java.text.Bidi` | 混排阿拉伯语/希伯来语与拉丁字符时决定显示顺序 |
| 货币 | `Currency.getInstance(locale)` | 币种与 Locale 不是一回事；汇率/小数位以 `Currency` 为准 |
| 域名国际化 | `java.net.IDN.toASCII(unicodeDomain)` | DNS 只接受 ACE 前缀 `xn--`；路径/查询用 URI 编码 |

示例：

```java
Locale locale = Locale.forLanguageTag("zh-CN");
NumberFormat nf = NumberFormat.getCurrencyInstance(locale);
String price = nf.format(new BigDecimal("1234.50"));       // ￥1,234.50（JDK/CLDR 口径）

NumberFormat rootNumbers = NumberFormat.getNumberInstance(Locale.ROOT);
rootNumbers.setParseBigDecimal(true);
BigDecimal amount = (BigDecimal) rootNumbers.parse("1234.50"); // 精确解析，不要先转 double

Collator collator = Collator.getInstance(Locale.GERMAN);
collator.setStrength(Collator.PRIMARY);                    // a/ä 视为同等，仅按字母序
int cmp = collator.compare("äpfel", "apfel");

String normalized = Normalizer.normalize("e\u0301", Normalizer.Form.NFC); // -> "é"
```

## Common Pitfalls

- **默认字符集/默认 Locale 到处隐式使用**：`new String(bytes)`、`String.format(fmt)`、`toUpperCase()`、`SimpleDateFormat` 无参构造都吃默认值；库代码隐式依赖全局状态会在不同机器/容器里表现不一致。边界处显式 `StandardCharsets.UTF_8` 与显式 `Locale`。
- **共享非线程安全格式化器**：`SimpleDateFormat`、`DecimalFormat`、`NumberFormat`、`MessageFormat`、`Collator` 都不是线程安全的；作为 `static` 字段会被并发破坏（`DecimalFormat` 甚至可能抛 `NumberFormatException` 或输出错乱）。用 `DateTimeFormatter` 或每次创建/ThreadLocal。
- **`String.length()` 当字符数**：emoji、代理对、组合字符会算错；需要用户感知字符数用 `codePointCount`/`BreakIterator`，截断用码点边界。
- **用 `String.compareTo` 做本地化排序**：中文拼音序、德文变音符、大小写/重音规则都不对；使用 `Collator`，排序键多时用 `CollationKey`。
- **Unicode 规范化不一致**：用户输入的 `é` 与数据库里的 `é` 字节不同导致 `equals` 失败；统一 NFC 后再比较/存储（NFKC 只用于搜索兼容匹配，不要无脑入库）。
- **`ResourceBundle` 缺失与缓存**：`getBundle` 走父链，缺 key 抛 `MissingResourceException`；默认有缓存，动态热更新需要清缓存/自定义 `ResourceBundle.Control`，模块化项目优先 `ResourceBundleProvider`。`.properties` 默认 UTF-8，但不要忘了 `jlink` 镜像的 `jdk.localedata`。
- **`MessageFormat` 单引号与线程安全**：单引号是转义符，字符串里的 `{0}` 由模板决定；`MessageFormat` 实例非线程安全，别复用。用户可控的模板文本可能引发 DoS/解析异常，模板应来自受信资源。
- **`NumberFormat.parse` 默认返回 `Long`/`Double`**：金额/精度敏感场景用 `setParseBigDecimal(true)`；`parse` 默认不消费全串，用 `ParsePosition` 检查是否到末尾。
- **`URLEncoder` 用在 path 或 query**：空格变 `+` 只适用于 form 编码；path 用 URI 组件编码。`URLDecoder` 会把字面 `+` 解成空格。
- **`Locale.setDefault` 污染全局**：Web 服务里按请求设置默认 Locale 会导致并发请求互相影响；把 Locale 作为参数传入。

## Version Baseline

| 版本 | 变化 |
| :-- | :-- |
| JDK 8 | `java.time`（JSR 310）进入 JDK，替代 `SimpleDateFormat`/`Calendar` 成为新日期时间 API |
| JDK 9 | Compact Strings（`String` 内部 `byte[] + coder`）；`jdk.charsets` / `jdk.localedata` 模块化；`PropertyResourceBundle` 默认 UTF-8；`ResourceBundle` 模块 SPI |
| JDK 11 | `Files.readString` / `Files.writeString` 默认 UTF-8，并提供 `Charset` 重载 |
| JDK 18 | **JEP 400**：`file.encoding` 默认 UTF-8；新增/明确 `native.encoding`、`stdin/stdout/stderr.encoding`；`Charset.defaultCharset()` 默认 UTF-8 |
| JDK 25 | 默认 Locale provider 为 CLDR + FALLBACK，`COMPAT` / `JRE` provider 已移除；`Locale`、`Charset`、`java.text` 线程安全约定不变 |

## Links

- [DateTime](/docs/CS/Java/JDK/Basic/DateTime.md) — `DateTimeFormatter`、时区与 Locale 相关时间 API
- [String](/docs/CS/Java/JDK/Basic/String.md) — 不可变字符串、Compact Strings 与编码
- [Regex](/docs/CS/Java/JDK/Basic/Regex.md) — 字符类、Unicode 属性与匹配
- [JAXP](/docs/CS/Java/JDK/Basic/JAXP.md) — XML 声明/解析器的字符编码处理
- [Security](/docs/CS/Java/JDK/Basic/Security.md) — 规范化/编码边界与输入校验
- [JDK](/docs/CS/Java/JDK/JDK.md) — 模块总览与版本基线

## References

1. [JEP 400: UTF-8 by Default](https://openjdk.org/jeps/400)
2. [Java SE 25 API: java.nio.charset](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/nio/charset/package-summary.html)
3. [Java SE 25 API: java.text](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/text/package-summary.html)
4. [Java SE 25 API: java.util.Locale](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Locale.html)
5. [Unicode Standard Annex #15: Unicode Normalization Forms](https://www.unicode.org/reports/tr15/)
6. [CLDR Project](https://cldr.unicode.org/)