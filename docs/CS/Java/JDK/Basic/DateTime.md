## Introduction

`java.time`（JSR 310，JDK 8 引入）是 Java 的现代日期时间 API，用来替换线程不安全的 `SimpleDateFormat` 与设计混乱的 `java.util.Date` / `Calendar`。它把两类时间明确分开：

- **机器时间线**：`Instant`（UTC 时刻）、`Duration`（精确时长）、`Clock` / `InstantSource`（时间源）；
- **人类日历时间**：`LocalDate` / `LocalTime` / `LocalDateTime`（无时区）、`ZonedDateTime` / `OffsetDateTime`（带时区或偏移）、`Period`（年月日跨度）、`ZoneId` / `ZoneRules`（时区规则）。

所有核心值对象**不可变且线程安全**，所有运算返回新实例；`DateTimeFormatter` 同样不可变，可被多线程共享——这一条直接解决了 `SimpleDateFormat` 作为静态字段时的并发解析错乱。本页以 **JDK 25 LTS** 为准。

<div style="text-align: center;">

![java.time 类型地图](./img/datetime-api-sketch.svg)

</div>

<p style="text-align: center;">
图 1. java.time 类型地图：左侧是机器时间线（Instant / Duration / Clock），右侧是日历时间（LocalDate / ZonedDateTime），底部是时区规则与格式化器。
</p>

## Core Type Map

| 类型 | 表示什么 | 内部/要点 | 常见用途 |
| :-- | :-- | :-- | :-- |
| `Instant` | UTC 时间线上的时刻 | `long seconds` + `int nanos`（自 1970-01-01T00:00:00Z） | 日志、事件时间戳、跨系统传输 |
| `Duration` | 精确时长 | `long seconds` + `int nanos`（nanos 归一化到 0..999,999,999） | 超时、耗时、`between` 两个时刻 |
| `Period` | 日历跨度 | 年 / 月 / 日三个 `int` | 生日、账单周期等按日历推算 |
| `LocalDate` | 无时区的日期 | `int year` + `short month` + `short day` | 业务日期、账期 |
| `LocalTime` | 无时区的时刻 | 时 / 分 / 秒 / 纳秒 | 营业时间、定时点 |
| `LocalDateTime` | 无时区的日期时间 | `LocalDate` + `LocalTime` | 尚未绑定时区的「墙钟时间」 |
| `ZonedDateTime` | 带区域时区的日期时间 | `LocalDateTime` + `ZoneId` + 解析出的 `ZoneOffset` | 跨时区业务、DST 处理 |
| `OffsetDateTime` | 带固定偏移的日期时间 | `LocalDateTime` + `ZoneOffset` | API/协议中的 ISO-8601 时间 |
| `ZoneId` / `ZoneOffset` | 时区标识 / 固定偏移 | 区域 ID（`Asia/Shanghai`）或 `+08:00` | 时区转换 |
| `Clock` / `InstantSource` | 时间源 | 可注入、可固定、可偏移 | 测试与依赖注入 |

它们的公共抽象是 `TemporalAccessor` / `Temporal`（读写时间字段）、`TemporalAmount`（`Period` / `Duration`）、`TemporalUnit`（`ChronoUnit`）、`TemporalField`（`ChronoField`）、`TemporalAdjuster` 与 `TemporalQuery`。日常用法不必从接口出发，但写通用时间工具（如自定义 `DateTimeFormatter` / 适配层）时，这几个接口是扩展点。

## Instant, Duration and Clocks

### Instant

`Instant` 表示 UTC 时间线上的一个点，等价于 Unix 时间戳的秒 + 纳秒：

```java
Instant now = Instant.now();                       // 当前时刻（UTC）
Instant later = now.plus(Duration.ofMinutes(5));    // 不可变：返回新对象
long epochSecond = now.getEpochSecond();
int nano = now.getNano();                           // 0..999,999,999
```

取值范围约为公元前 10 亿年到公元 10 亿年（`Instant.MIN` / `Instant.MAX`）。它**忽略闰秒**，按 POSIX 式的时间刻度计算；需要「单调递增、不受系统校时影响」的耗时测量时，用 `System.nanoTime()`，不要用 `Instant` 做时间差。

`Instant.now()` 的实现走 `Clock.currentInstant()`：JDK 25 里 `Clock.SystemClock` 会调用 `VM.getNanoTimeAdjustment` 估算当前时刻，取得比 `System.currentTimeMillis()` 更细的纳秒级精度；这意味着 `Instant` 的纳秒值不是「硬件真实纳秒」，只用于排序与时间戳，不应当作高精度计时器。

### Duration

`Duration` 表示两个时刻之间的**精确时间量**，内部归一化为「秒 + 0..999,999,999 纳秒」，可正可负：

```java
Duration d = Duration.between(start, end);
Duration timeout = Duration.ofSeconds(3, 500_000_000); // PT3.5S
Duration d2 = d.plusNanos(1).minusMillis(20);
long ms = d.toMillis();  // 溢出时抛 ArithmeticException，不会静默截断
```

注意 `Duration` 的 `toMillis()` / `toNanos()` 在超出 `long` 范围时抛 `ArithmeticException`；`Duration` 的文本形式是 ISO-8601 的 `PT...`（例如 `PT1H30M`；负值形如 `PT-1H-30M`，各字段各带负号）。

### Clock and InstantSource

`Clock` 是带时区的时间源，便于测试时「冻结时间」或注入固定时钟：

| 工厂方法 | 行为 |
| :-- | :-- |
| `Clock.systemUTC()` | 系统时钟，UTC 时区 |
| `Clock.systemDefaultZone()` | 系统时钟，`TimeZone.getDefault().toZoneId()` |
| `Clock.fixed(instant, zone)` | 固定时刻，始终返回同一 `Instant` |
| `Clock.offset(base, duration)` | 在基准时钟上加固定偏移 |
| `Clock.tick(base, duration)` | 截断到指定粒度（如整秒、整分钟） |

```java
Clock fixed = Clock.fixed(Instant.parse("2026-01-01T00:00:00Z"), ZoneId.of("UTC"));
LocalDate today = LocalDate.now(fixed);   // 测试可复现
```

`InstantSource`（JDK 17 引入）是只有 `instant()` 的时间源接口，`Clock` 继承它（`public abstract class Clock implements InstantSource`）；不需要时区时面向 `InstantSource` 编程更窄。JDK 17 起两个接口都提供 `system()` / `fixed()` / `offset()` / `tick()` 静态工厂，`Clock` 另外保留 `systemUTC()` / `systemDefaultZone()` / `system(ZoneId)` 等带时区的入口。

## Calendar Types and Time Zones

### LocalDate / LocalTime / LocalDateTime

`LocalDate` 只保存年、月、日三个字段（`int year` + `short month` + `short day`），不携带时区，也没有「一天中的时刻」；`LocalTime` 只保存时分秒纳秒；`LocalDateTime` 是二者组合。`now()` 系列方法要么使用系统默认时区的系统时钟，要么显式传 `ZoneId` / `Clock`：

```java
LocalDate d = LocalDate.of(2026, 12, 24);
LocalDate d2 = LocalDate.parse("2026-12-24");      // ISO_LOCAL_DATE
LocalDateTime ldt = LocalDateTime.now();            // 系统默认区 + 系统时钟
int daysInMonth = d.lengthOfMonth();                // 闰年由 LocalDate 处理
LocalDate nextWeek = d.plusWeeks(1);
```

`LocalDate` 的加减按月/年走日历规则（`plusMonths` 遇到 1 月 31 日会钳到 2 月最后一天），不涉及时区；需要「加 24 小时」的精确语义时用 `Instant` / `Duration`，而不是 `LocalDateTime.plusDays(1)`。

### ZonedDateTime and OffsetDateTime

`ZonedDateTime` = `LocalDateTime` + `ZoneId` + 实际生效的 `ZoneOffset`，用于表达「某时区当地几点」；`OffsetDateTime` 只带一个固定偏移，不带区域规则，更适合与只认 `ISO-8601` 偏移的协议/数据库交互。

时区转换围绕 `ZoneRules` 展开，有两类边界情况：

- **夏令时缺口（gap）**：当地时钟向前跳过一小时，该区间的本地时间不存在。`ZonedDateTime.of(...)` 会把本地时间**向后顺延缺口长度**；
- **夏令时重叠（overlap）**：时钟回拨，同一本地时间对应两个偏移。默认解析取**较早的偏移**（通常是夏令时的一侧），需要另一个时点用 `withLaterOffsetAtOverlap()`。

跨 DST 做「日历天」加减时，用 `ZonedDateTime.plusDays(1)`（保持当地钟面时间）；做「精确 24 小时」加减时，用 `Instant.plus(Duration.ofHours(24))`。两者在 DST 切换日的结果不同，这是排障时最常见的日期偏移来源。

### ZoneId, ZoneRules and TZDB

`ZoneId.of("Asia/Shanghai")` 得到区域时区（`ZoneRegion`），受 IANA 时区数据库（TZDB）的规则驱动；`ZoneOffset.ofHours(8)` 是固定偏移。`ZoneId.systemDefault()` 来自 `TimeZone.getDefault()`，可由 `-Duser.timezone=...` 覆盖。

JDK 自带一份 TZDB，`ZoneRulesProvider` 默认注册 `TzdbZoneRulesProvider` 读取 JDK 构建时写入的 `tzdb.dat`（源码在 `src/java.base/share/classes/java/time/zone/`，时区数据在 `src/java.base/share/data/tzdata/`）；也可以通过系统属性 `java.time.zone.DefaultZoneRulesProvider` 指定自定义 Provider，或用 `ServiceLoader` 注册。**时区规则随 JDK 更新走**：jdk-25.0.5 源码树内是 `tzdata2026e`，后续 CPU 更新仍可能升级；跨时区有合规要求时要在发布说明里记录所用 JDK 构建的 tzdata 版本，或用 `ZoneRulesProvider.getVersions("Asia/Shanghai")` 在运行时查看某时区的规则版本（返回 `NavigableMap<版本, ZoneRules>`）。

## Parsing and Formatting

`DateTimeFormatter` 是不可变、线程安全的格式化/解析器。优先用预定义常量，其次 `ofPattern`，复杂格式用 `DateTimeFormatterBuilder`：

```java
DateTimeFormatter f = DateTimeFormatter.ofPattern("uuuu-MM-dd HH:mm:ss");
LocalDateTime dt = LocalDateTime.parse("2026-12-24 09:30:00", f);
String text = dt.format(f);

DateTimeFormatter localized = DateTimeFormatter.ofLocalizedDateTime(FormatStyle.MEDIUM)
        .withLocale(Locale.SIMPLIFIED_CHINESE)
        .withZone(ZoneId.of("Asia/Shanghai"));
```

要点：

- **`uuuu` 与 `yyyy`**：`yyyy` 是「纪元年份」（year-of-era），严格解析时必须配合 `G`（era）；用公历年份写 `uuuu`，否则 `ResolverStyle.STRICT` 下解析 `yyyy` 可能失败或给出不同结果；
- **`ResolverStyle`**：默认 `SMART`（宽松解析，例如 2 月 30 日会被纠正），要严格校验日期用 `STRICT`；`LENIENT` 更宽松，常用于兼容脏数据；
- **Locale**：月份/星期名称与 `DecimalStyle` 由 `Locale` 决定，服务端解析外部输入时显式 `withLocale(Locale.ROOT)` 或目标 Locale，不要依赖 `Locale.getDefault()`；
- **时区**：`withZone(...)` 用于格式化时给没有时区的 `Instant` 补上时区；解析 `ZonedDateTime` 时文本自带偏移/区域，`withZone` 只作默认值。

## Conversion with Legacy Types

`java.util.Date` / `Calendar` 仍会出现在旧接口和 ORM 中，转换点集中在边缘：

```java
Instant i = date.toInstant();
Date d = Date.from(instant);

LocalDate ld = LocalDate.now();
java.sql.Date sqlDate = java.sql.Date.valueOf(ld);   // 数据库 DATE
java.sql.Timestamp ts = java.sql.Timestamp.from(Instant.now());
```

- `java.util.Date` 本质是毫秒时间戳，内部用系统默认时区做字符串转换，不承载时区语义；新代码不要在领域模型里存 `Date`；
- `Calendar` 可变且带时区，用 `Calendar.toInstant()` 或 `TimeZone.toZoneId()` 转换后丢弃；
- `java.sql.Date` / `Time` / `Timestamp` 继承自 `java.util.Date`，与 JDBC 驱动交互时保留驱动期望的类型，业务层转成 `LocalDate` / `LocalDateTime` / `Instant`；
- 不要再用 `SimpleDateFormat` 作为共享静态字段：它不是线程安全的；需要格式化时统一用 `DateTimeFormatter`。

## Version Baseline

| 版本 | 变化 |
| :-- | :-- |
| JDK 8 | JSR 310 引入 `java.time`（`Instant` / `LocalDate` / `ZonedDateTime` / `Period` / `Duration` / `DateTimeFormatter` 等）；`java.util.Date` 增加 `from(Instant)` / `toInstant()` |
| JDK 17 | 新增 `InstantSource` 接口（`Clock` 继承它，时间源可依赖注入）；`DateTimeFormatter` 无破坏性变化 |
| JDK 25 | `java.time` API 保持稳定；TZDB 随 JDK 构建更新；`Instant.now()` 走 `Clock.currentInstant()` 的纳秒级估算路径 |

本页以 **JDK 25 LTS** 为准；`java.time` 核心语义自 JDK 8 定型，没有移除计划，跨 8 → 11 → 17 → 21 → 25 的升级通常不需要改日期时间代码（但注意 `InstantSource` 需要 17+）。

## Common Pitfalls

- **`SimpleDateFormat` 线程不安全**：作为静态字段并发 `parse` / `format` 会产出错乱结果或抛异常；改为每线程新建或统一用 `DateTimeFormatter`。
- **`yyyy` 当公历年份**：严格解析配 `G` 或直接写 `uuuu`；跨年边界、公元前后日期容易踩。
- **`LocalDateTime` 跨时区直接比较**：它没有时区，比较前先转 `ZonedDateTime` / `Instant`，不要假设两个服务用同一时区。
- **DST 加减落错**：`ZonedDateTime.plusDays(1)` 保当地钟面时间，`Instant.plus(Duration.ofHours(24))` 保精确 24 小时；半夜业务任务在 DST 切换日要用前者并检查缺口/重叠。
- **`Duration` 与 `Period` 混用**：`Duration` 是精确秒/纳秒，`Period` 是日历年月日；`Duration.ofDays(1)` 是 24 小时，`Period.ofDays(1)` 是「加 1 个日历天」。
- **把 `Instant` 当单调时钟**：系统校时会让 `Instant` 回拨；测量耗时用 `System.nanoTime()`。
- **依赖系统默认时区**：服务器 `TZ` 或 `-Duser.timezone` 变化会让 `LocalDate.now()` 结果漂移；日志、存储、跨区调用显式指定 `ZoneId`。
- **忘记 `DateTimeFormatter` 的 Locale**：`MMM` 在 `Locale.US` 输出 `Dec`，在中文环境输出 `12月`；解析失败的报错往往只是 Locale 不匹配。

## Links

- [JDK basics](/docs/CS/Java/JDK/Basic/Basic.md)
- [JDK](/docs/CS/Java/JDK/JDK.md)
- [New](/docs/CS/Java/JDK/New.md) — `java.time` 的引入版本与后续 JEP
- [semantics](/docs/CS/Java/JDK/Basic/semantics.md) — 不可变对象与 `equals` / `hashCode` 语义
- [Concurrency](/docs/CS/Java/JDK/Concurrency/Concurrency.md) — 时间戳在并发/异步场景中的使用

## References

1. [JSR 310: Date and Time API](https://jcp.org/en/jsr/detail?id=310)
2. [Java SE 25 API: java.time](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/time/package-summary.html)
3. [Java SE 25 API: java.time.format.DateTimeFormatter](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/time/format/DateTimeFormatter.html)
4. [Oracle Java Tutorials: Date Time API](https://docs.oracle.com/javase/tutorial/datetime/)
5. [IANA Time Zone Database](https://www.iana.org/time-zones)
6. [Java SE 25 API: java.time.Clock](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/time/Clock.html)