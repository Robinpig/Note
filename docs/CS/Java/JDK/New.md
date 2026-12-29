## Introduction

自 JDK 9 起，Java 进入**每半年一个特性发布**的节奏（3 月 / 9 月），长期支持（LTS）版本为 **JDK 8 → 11 → 17 → 21 → 25**。新能力通过 **JEP（JDK Enhancement Proposal）** 引入：预览（Preview）特性需 `--enable-preview`，孵化器（Incubator）特性在独立模块中，二者都可能在后续版本调整或撤回。

本页按版本梳理关键特性，作为 [Upgrade](/docs/CS/Java/JDK/Upgrade.md) 升级路径的事实底稿；专项机制请转对应子页。JDK 25 的 API 口径以 `jdk-25.0.5-ga` 源码为准，更早版本只按 JEP 与 release notes 记录。

## Java 8 (2014)

现代 Java 的起点：Lambda 表达式与方法引用（JSR 335）、`java.util.stream`（函数式管道）、`java.time` 日期时间 API（JSR 310）、接口 `default`/`static` 方法、Nashorn JavaScript 引擎、`PermGen` 被 `Metaspace` 取代（JEP 122）。并发侧引入 `CompletableFuture` 与 `StampedLock`（JEP 155 的并发更新），字符串拼接仍由编译器展开为 `StringBuilder`。

## Java 9 (2017)

- **JPMS 模块系统**（JEP 261）：最强的结构性变更，强封装与反射边界见 [module](/docs/CS/Java/JDK/Basic/module.md)。
- **jshell**（JEP 222）：交互式 REPL，`jlink`（JEP 282）裁剪运行时镜像。
- **接口私有方法**（JEP 213）：支撑 `default` 方法复用。
- **G1 成为默认 GC**（JEP 248）；**统一日志**（JEP 271）：`-Xlog` 取代 `-XX:+PrintGC*` 系列。
- **VarHandle**（JEP 193）：类型安全、支持内存屏障的字段/数组访问，是 [unsafe](/docs/CS/Java/JDK/Basic/unsafe.md) 内存访问的现代替代之一。
- **Compact Strings**（JEP 254）：`String` 内部改为 `byte[] + coder`；**字符串拼接改走 `invokedynamic`**（JEP 280，`StringConcatFactory`）。
- **集合工厂方法** `List.of`/`Set.of`/`Map.of`（JEP 269）；**Flow** 响应式流接口（JEP 266 并发更新的一部分）；增强废弃标注（JEP 277）；HTTP/2 客户端孵化（JEP 110）；`Process` API 更新（JEP 102）；`Thread.onSpinWait`（JEP 285）。

## Java 10 (2018)

- **局部变量类型推断 `var`**（JEP 286）：仅限局部变量，编译期推断，非动态类型。
- **G1 Parallel Full GC**（JEP 307）：并行执行 Full GC，缓解 G1 回退单线程停顿的问题；**应用类数据共享** AppCDS（JEP 310）；**Thread-Local Handshakes**（JEP 312）；**移除 `javah` 工具**（JEP 313，改用 `javac -h` 生成 native 头文件）。

## Java 11 (2018, LTS)

- **标准 HTTP Client**（JEP 321，`java.net.http`）：支持 HTTP/1.1、HTTP/2、WebSocket，替代 `HttpURLConnection`，机制与默认值见 [HttpClient](/docs/CS/Java/JDK/Basic/HttpClient.md)。
- **Java Flight Recorder 开源**（JEP 328）：低开销事件型性能剖析，JFR 与 JMC 分离。
- **ZGC 实验性引入**（JEP 333）、**TLS 1.3**（JEP 332）、**Epsilon 无操作 GC**（JEP 318）。
- **移除 Java EE 与 CORBA 模块**（JEP 320）：`java.xml.bind` / `javax.annotation` 等不再随 JDK 发布。
- `var` 可用于 lambda 参数（JEP 323）；单文件源码直接启动（JEP 330）。

## Java 12 (2019)

- **Shenandoah 实验性 GC**（JEP 189）：低延迟并发压缩收集器，最初仅限 Linux/x86_64。
- **Switch Expressions 首轮预览**（JEP 325）：`case ->` 箭头语法与表达式形式。
- **G1 空闲时归还已提交内存**（JEP 346）；**默认 CDS 归档**（JEP 341）。

## Java 13 (2019)

- **Switch Expressions 第二轮预览**（JEP 354）；**Text Blocks 预览**（JEP 355，`"""` 多行字符串）。
- **重写 Socket API**（JEP 353）：`Socket` / `ServerSocket` 底层改由 NIO `SocketChannel` 实现，为后续虚拟线程/Socket 统一铺路。
- **动态 CDS 归档**（JEP 350）；**ZGC 归还未提交内存**（JEP 351）。

## Java 14 (2020)

- **Switch Expressions 终版**（JEP 361）：`switch` 可作表达式，`yield` 产出值。
- **Helpful NullPointerExceptions**（JEP 358）：JVM 生成精确的 null 变量提示信息。
- **Records 预览**（JEP 359）、**Pattern Matching for `instanceof` 预览**（JEP 305）。
- **JFR 事件流**（JEP 349）：`RecordingStream` 实时消费 JFR 事件；**非易失性映射字节缓冲**（JEP 352，`MappedByteBuffer.force()` 语义与跨进程可见性）；**G1 NUMA 感知内存分配**（JEP 345）。
- **移除 CMS 收集器**（JEP 363）；**移除 Pack200 工具**（JEP 367）；**Foreign-Memory Access API 孵化**（JEP 370），后续演化为 FFM。

## Java 15 (2020)

- **Text Blocks 终版**（JEP 378）。
- **ZGC / Shenandoah 脱离实验**（JEP 377 / JEP 379）：转为产品特性。
- **Sealed Classes 预览**（JEP 360）、**Hidden Classes**（JEP 371，为动态代理/框架生成不可发现类）。
- **Records 第二轮预览**（JEP 384）；**移除 Nashorn**（JEP 372）；**弃用并默认禁用偏向锁**（JEP 374）。
- **重写 DatagramSocket API**（JEP 373）；**Edwards-Curve 数字签名算法**（JEP 339）。

## Java 16 (2021)

### Record

Records 终版（JEP 395）：透明不可变数据载体，编译器自动生成 `equals`/`hashCode`/`toString` 与访问器，可与模式匹配、密封类组合。

```java
public record Demo(String username, String password) {}
```

- **Pattern Matching for `instanceof` 终版**（JEP 394）。
- **默认强封装 JDK 内部 API**（JEP 396）：未显式 `--add-opens` 时拒绝非法反射访问（JDK 17 彻底移除 `--illegal-access`，见 [module](/docs/CS/Java/JDK/Basic/module.md)）。
- 打包工具 `jpackage` 终版（JEP 392）；**Unix-Domain Socket Channels**（JEP 380）。
- **Elastic Metaspace**（JEP 387）：类元数据空间按需收缩归还；**ZGC 并发栈处理**（JEP 376）。
- **Vector API 首次孵化**（JEP 338，`jdk.incubator.vector`）；**Foreign Linker API 孵化**（JEP 389）。

## Java 17 (2021, LTS)

- **Sealed Classes 终版**（JEP 409）：`sealed`/`permits`/`non-sealed` 约束子类型，配合模式匹配实现穷尽处理。
- **强封装 JDK 内部 API**（JEP 403）：`--illegal-access` 选项被**移除**，仅能逐包 `--add-opens`。
- **上下文反序列化过滤**（JEP 415）：`jdk.serialFilterFactory` 按线程/调用栈动态选过滤，详见 [serialize](/docs/CS/Java/JDK/Basic/serialize.md)。
- **增强伪随机数发生器**（JEP 356）：`RandomGenerator` 接口族；**`HexFormat`** 进入 `java.util`。
- **弃用 Security Manager**（JEP 411）、**弃用 Applet API**（JEP 398）；**macOS AArch64 移植**（JEP 391）。
- **Pattern Matching for `switch` 预览**（JEP 406）；**Foreign Function & Memory API 孵化**（JEP 412）。

## Java 18 (2022)

- **UTF-8 成为默认字符集**（JEP 400）：`file.encoding` 默认 UTF-8，编码属性与 `native.encoding` 边界见 [CharsetI18n](/docs/CS/Java/JDK/Basic/CharsetI18n.md)。
- **简易 Web 服务器**（JEP 408）；**Javadoc 代码片段**（JEP 413）。
- **用 Method Handles 重实现 Core Reflection**（JEP 416，呼应 [Reflection](/docs/CS/Java/JDK/Basic/Reflection.md)）：反射调用路径改为 method handle 组合，降低启动与调用开销。
- **弃用 Finalization**（JEP 421）：`finalize` 与清理器机制进入移除路线。
- **Pattern Matching for `switch` 第二轮预览**（JEP 420）；**FFM API 第二轮孵化**（JEP 419）。

## Java 19 (2022)

- **虚拟线程首轮预览**（JEP 425）：轻量线程，由 JVM 而非 OS 调度，终版见 JDK 21，机制见 [Loom](/docs/CS/Java/JDK/Loom.md) 与 [VirtualThread](/docs/CS/Java/JDK/Concurrency/VirtualThread.md)。
- **Structured Concurrency 孵化器**（JEP 428）、**Record Patterns 预览**（JEP 405）、**Pattern Matching for `switch` 第三轮预览**（JEP 427）。
- **FFM API 预览**（JEP 424，从孵化转预览）；**Linux/RISC-V 移植**（JEP 422）；**Vector API 第四轮孵化**（JEP 426）。

## Java 20 (2023)

- **Scoped Values 孵化器**（JEP 429）：线程内 / 子线程只读上下文，后续在 21 转预览、25 转正（见 [ScopedValues](/docs/CS/Java/JDK/Concurrency/ScopedValues.md)）。
- **虚拟线程第二轮预览**（JEP 436）、**Structured Concurrency 第二轮孵化**（JEP 437）。
- **Record Patterns 第二轮预览**（JEP 432）、**Pattern Matching for `switch` 第四轮预览**（JEP 433）。
- **FFM API 第二轮预览**（JEP 434）；**Vector API 第五轮孵化**（JEP 438）。

## Java 21 (2023, LTS)

- **虚拟线程终版**（JEP 444）：高吞吐并发的范式转变；`Thread.ofVirtual()` / `Builder` 等 API 转正。
- **Sequenced Collections**（JEP 431）：引入 `SequencedCollection` / `SequencedSet` / `SequencedMap`，统一首尾访问与反向视图，详见 [Collection](/docs/CS/Java/JDK/Collection/Collection.md)。
- **分代 ZGC**（JEP 439）、**Record Patterns 终版**（JEP 440）、**Pattern Matching for `switch` 终版**（JEP 441）。
- **KEM API**（JEP 452）；**Scoped Values / Structured Concurrency / String Templates 预览**（JEP 446 / 453 / 430）；**Unnamed Classes 与实例主方法预览**（JEP 445）。
- **准备禁止动态加载 Agent**（JEP 451）：动态挂载 agent 会告警，与 [Instrumentation](/docs/CS/Java/JDK/Basic/Instrumentation.md) / [Agent](/docs/CS/Java/JDK/Agent.md) 的运行时增强路径相关。
- **Vector API 第六轮孵化**（JEP 448）。

## Java 22 (2024)

- **FFM API 终版**（JEP 454）：安全调用 native 函数与访问堆外内存，是 [JNI](/docs/CS/Java/JDK/Basic/JNI.md) 的现代替代，经 `Linker` / `MemorySegment` / `Arena` 暴露，完整机制见 [FFM](/docs/CS/Java/JDK/Basic/FFM.md)。
- **未命名变量与模式终版**（JEP 456，`_` 占位）；**G1 Region Pinning**（JEP 423，缓解 JNI 临界区 GC 停顿）；**多文件源码启动**（JEP 458）。
- **Class-File API 预览**（JEP 457，与 [ASM](/docs/CS/Java/JDK/ASM.md) 同领域，后续在 [ClassFileAPI](/docs/CS/Java/JDK/ClassFileAPI.md) 展开）、**Stream Gatherers 预览**（JEP 461）。
- **Scoped Values 第三轮预览**（JEP 464）、**Structured Concurrency 第二轮预览**（JEP 462）；**Statements before `super(...)` 预览**（JEP 447）。

## Java 23 (2024)

- **模式中的基本类型预览**（JEP 455）、**模块导入声明预览**（JEP 476）、**Markdown 文档注释**（JEP 467）。
- **ZGC 默认分代模式**（JEP 474）：`-XX:+UseZGC` 默认启用分代，非分代模式待移除。
- **终止式弃用 `sun.misc.Unsafe` 内存访问方法**（JEP 471，详见 [unsafe](/docs/CS/Java/JDK/Basic/unsafe.md)）；**Class-File API 第二轮预览**（JEP 466）。
- **Stream Gatherers / Structured Concurrency / Scoped Values 继续预览**（JEP 473 / 480 / 481）；**Vector API 第八轮孵化**（JEP 469）。

## Java 24 (2025)

- **永久禁用 Security Manager**（JEP 486，自 JDK 17 弃用后彻底移除）。
- **使用 `Unsafe` 内存访问方法时发出警告**（JEP 498）：配合 `--sun-misc-unsafe-memory-access`，推动迁移到 VarHandle / MemorySegment。
- **JNI 使用受限告警**（JEP 472）：`--enable-native-access` 为模块放行；**Class-File API 终版**（JEP 484）；**Stream Gatherers 终版**（JEP 485）；**AOT 类加载与链接**（JEP 483）。
- **紧凑对象头实验性**（JEP 450，对象头缩至 64 位，见 [Object_Header](/docs/CS/Java/JDK/JVM/Object_Header.md)）、**分代 Shenandoah 实验性**（JEP 404）、**虚拟线程同步不再 pinning**（JEP 491，见 [VirtualThread](/docs/CS/Java/JDK/Concurrency/VirtualThread.md)）。
- **G1 延迟屏障展开**（JEP 475）；**移除分代以外的 ZGC 模式**（JEP 490）。
- **Scoped Values 第四轮预览**（JEP 487）、**Structured Concurrency 第四轮预览**（JEP 499）。

## Java 25 (2025, LTS)

- **Scoped Values 终版**（JEP 506）：线程内与子线程间共享不可变数据，替代 ThreadLocal，详见 [ScopedValues](/docs/CS/Java/JDK/Concurrency/ScopedValues.md)。
- **Structured Concurrency 第五轮预览**（JEP 505）：将相关任务组视为单一工作单元，详见 [StructuredTaskScope](/docs/CS/Java/JDK/Concurrency/StructuredTaskScope.md)。
- **模块导入声明终版**（JEP 511）、**紧凑源文件与实例主方法终版**（JEP 512）、**灵活构造器体终版**（JEP 513）。
- **稳定值预览**（JEP 502）、**紧凑对象头产品化**（JEP 519，默认仍关闭）、**分代 Shenandoah 转正**（JEP 521）、**移除 32 位 x86 端口**（JEP 503）。
- **PEM 编码预览**（JEP 470）与 **KDF API**（JEP 510）；**Vector API 第十轮孵化**（JEP 508）；**`java.lang.IO`** 提供 `IO.println` / `IO.readln`。

## Preview and Incubator Track

跨版本跟踪预览 / 孵化特性时，以下主线最容易在升级时踩到 API 形状变化：

| 特性 | 起点 | 关键版本 | JDK 25 状态 |
| :-- | :-- | :-- | :-- |
| Virtual Threads | 19 预览（JEP 425） | 20 第二轮（436）→ 21 终版（444） | 已转正 |
| Structured Concurrency | 19 孵化（JEP 428） | 20 孵化（437）→ 21 预览（453）→ 22/23/24 预览（462/480/499）→ 25 第五轮（505） | 仍为预览，需 `--enable-preview` |
| Scoped Values | 20 孵化（JEP 429） | 21 预览（446）→ 22（464）→ 23（481）→ 24（487）→ 25 终版（506） | 已转正 |
| FFM API | 14 孵化（JEP 370） | 16 孵化（389）→ 17 孵化（412）→ 18 孵化（419）→ 19 预览（424）→ 20/21 预览（434/442）→ 22 终版（454） | 已转正 |
| Class-File API | 22 预览（JEP 457） | 23 第二轮（466）→ 24 终版（484） | 已转正 |
| Stream Gatherers | 22 预览（JEP 461） | 23 第二轮（473）→ 24 终版（485） | 已转正 |
| Vector API | 16 孵化（JEP 338） | 后续每版继续孵化（19 的 426、20 的 438、21 的 448、22 的 460、23 的 469、24 的 489）→ 25 第十轮（508） | 仍为孵化模块 [jdk.incubator.vector](/docs/CS/Java/JDK/Basic/VectorAPI.md) |

## Links

- [JDK](/docs/CS/Java/JDK/JDK.md)
- [Upgrade](/docs/CS/Java/JDK/Upgrade.md) — 按 LTS 跳变组织的升级检查清单与命令
- [ModernLanguage](/docs/CS/Java/JDK/Basic/ModernLanguage.md) — record / sealed / 模式匹配的机制页
- [Loom](/docs/CS/Java/JDK/Loom.md) — 虚拟线程、结构化并发、Scoped Values 总览

## References

1. [OpenJDK JDK 17 JEPs since JDK 11](https://openjdk.org/projects/jdk/17/jeps-since-jdk-11)
2. [OpenJDK JDK 21 JEPs since JDK 17](https://openjdk.org/projects/jdk/21/jeps-since-jdk-17)
3. [OpenJDK JDK 25 JEPs](https://openjdk.org/projects/jdk/25/)
4. [Java Version Almanac](https://javaalmanac.io/jdk/)
5. [OpenJDK JEP Index](https://openjdk.org/jeps/0)