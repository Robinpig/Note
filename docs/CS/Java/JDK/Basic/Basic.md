## Introduction

`Basic` 子树覆盖 **Java 语言基础与 JVM 运行时边界**：从对象与类型模型、语言语义、现代语言特性，到标准库常用能力（日期时间、正则、安全、进程、HTTP、XML、字符集与国际化）与反射/`Unsafe`/`JNI`/FFM 等底层互操作，再到 JDK 工具链与企业集成。它与 `Collection`/`Concurrency`/`JVM` 三个已实现子树互补——`JVM` 偏 HotSpot 实现，`Basic` 偏语言层事实与可观察行为。

## Object and Type Model

Java 的类型体系只有两族：**[primitive types](/docs/CS/Java/JDK/Basic/PrimitiveType.md)** 与 **[reference types](/docs/CS/Java/JDK/Basic/Ref.md)**，引用又细分为 class、interface、type variable、array 四类。所有对象的统一入口是 **[Object](/docs/CS/Java/JDK/Basic/Object.md)**（identity、header、clone、`equals`/`hashCode` 契约）；`String` 的不可变与字符串内联、`enum` 的编译器生成（`values()`/`valueOf()` 与单例安全性）、`record` 的透明载体语义（见 [New](/docs/CS/Java/JDK/New.md?id=record) 的 JDK 16 条目）都是对象模型的延伸。

## Language Semantics

声明式语言机制成体系展开：**[semantics](/docs/CS/Java/JDK/Basic/semantics.md)** 记录 Effective Java 中易被忽略的语义规则（求值顺序、`==` vs `equals`、异常屏蔽）；**[Generics](/docs/CS/Java/JDK/Basic/Generics.md)** 讲类型擦除、桥方法与 PECS；**[Annotation](/docs/CS/Java/JDK/Basic/Annotation.md)** 覆盖元注解、重复注解（JEP 120）与类型注解（JEP 104）；**[SPI](/docs/CS/Java/JDK/Basic/SPI.md)** 是 `ServiceLoader` 驱动的服务加载，与模块系统的 `provides`/`uses` 衔接。

## Modern Language Features

JDK 14–25 的语言层演进集中在 **[ModernLanguage](/docs/CS/Java/JDK/Basic/ModernLanguage.md)**：Records 的透明载体语义与 `ObjectMethods` 引导方法、Sealed Classes 的 `PermittedSubclasses` 校验与穷尽性检查、`instanceof` / `switch` / Record Patterns 的匹配规则，以及 Switch 表达式、文本块、未命名变量与 JDK 25 的模块导入 / 紧凑源文件 / 灵活构造器体。页面按「语法 → 编译器生成什么 → 运行时兜底」组织；逐版本 JEP 编年史仍在 [New](/docs/CS/Java/JDK/New.md)。

## Standard Library Essentials

集合、并发、I/O 各有独立子树；`java.base` 里另外七组高频能力留在 `Basic`，按问题直达：

- **[DateTime](/docs/CS/Java/JDK/Basic/DateTime.md)**（`java.time`）：机器时间线（`Instant` / `Duration` / `Clock`）与日历时间（`LocalDate` / `ZonedDateTime`）的分工、TZDB 与 DST 边界、`DateTimeFormatter` 的严格解析。
- **[Regex](/docs/CS/Java/JDK/Basic/Regex.md)**（`java.util.regex`）：`Pattern` / `Matcher` 的状态模型、递归回溯引擎与 `Node` 树、替换/分割 API，以及面向不可信输入的 ReDoS 防护。
- **[Security](/docs/CS/Java/JDK/Basic/Security.md)**（JCA / JCE / JSSE）：Provider 与 SPI 机制、摘要/签名/加密/KDF、`KeyStore` 与 `keytool`、TLS 1.3 默认值，以及 SecurityManager 退场后的模块与输入边界。
- **[Process](/docs/CS/Java/JDK/Basic/Process.md)**（`ProcessBuilder` / `ProcessHandle`）：子进程启动、管道死锁与重定向、Unix `posix_spawn + jspawnhelper` 路径，以及退出通知的 reaper 机制。
- **[HttpClient](/docs/CS/Java/JDK/Basic/HttpClient.md)**（`java.net.http`）：客户端复用、连接池与 HTTP/2 多路复用、同步/异步与 `BodyHandler`、超时默认值与 WebSocket 背压。
- **[JAXP](/docs/CS/Java/JDK/Basic/JAXP.md)**（`java.xml`）：SAX/DOM/StAX 解析模型、XSLT/XPath/Schema、工厂发现链与线程安全边界，以及 XXE 加固和 JDK 25 默认实体限制。
- **[CharsetI18n](/docs/CS/Java/JDK/Basic/CharsetI18n.md)**（`java.nio.charset` / `java.text`）：JDK 18 UTF-8 默认与 `native.encoding` 边界、REPORT/REPLACE、`Locale` 与 `ResourceBundle`、排序与 Unicode 归一化。

## Runtime Boundary and Interop

突破语言层进入 JVM 边界的主题群：**[Reflection](/docs/CS/Java/JDK/Basic/Reflection.md)** 与 **[Ref](/docs/CS/Java/JDK/Basic/Ref.md)**（四种引用与 GC 交互）；**[unsafe](/docs/CS/Java/JDK/Basic/unsafe.md)** 提供字段偏移与堆外内存（JEP 471 起弃用内存访问方法）；native 边界的现代入口是 **[FFM](/docs/CS/Java/JDK/Basic/FFM.md)**（`java.lang.foreign`，JDK 22 终版），旧 **[JNI](/docs/CS/Java/JDK/Basic/JNI.md)** 仍保留 `JNIEnv`/`jvmti` 专属能力；字节码增强链路 **[ASM](/docs/CS/Java/JDK/ASM.md)** / **[Class-File API](/docs/CS/Java/JDK/ClassFileAPI.md)** → **[Agent](/docs/CS/Java/JDK/Agent.md)** → **[Instrumentation](/docs/CS/Java/JDK/Basic/Instrumentation.md)**；JVM 内建函数见 **[Intrinsics](/docs/CS/Java/JDK/Basic/Intrinsics.md)**；模块化边界见 **[module](/docs/CS/Java/JDK/Basic/module.md)**；对象图持久化见 **[serialize](/docs/CS/Java/JDK/Basic/serialize.md)**。

## Tools and Operations

面向工程化：命令行工具链见 **[Tools](/docs/CS/Java/JDK/Basic/Tools.md)**（编译/诊断/JFR/jshell）；运行时管理接口见 **[JMX](/docs/CS/Java/JDK/JMX.md)**；企业集成见 **[JDBC](/docs/CS/Java/JDK/Basic/JDBC.md)** 与 **[JNDI](/docs/CS/Java/JDK/Basic/JNDI.md)**；版本迁移见 **[Upgrade](/docs/CS/Java/JDK/Upgrade.md)**；定时任务总览见 [sche](/docs/CS/Java/JDK/sche.md)；异常体系见 **[Throwable](/docs/CS/Java/JDK/Basic/Throwable.md)**。

## JVM Internals Sketch

`Basic` 也收纳少量 HotSpot 实现视角，作为通向 `JVM` 子树的入口。`java` launcher 启动分五步：取参 → 预置环境 → 加载 `libjvm` → 解析参数/路径 → 建线程创建 VM 并调 `main`。JVM 子系统可粗分为 Runtime（Thread/Arguments/Frame/VmThread/VmOperation）、Memory/GC、Compiler（C1/Opto）、Interpreter、Code、Oops，以及服务于 JMX 的 Management 层（MemoryService/MemoryPool/ThreadService 等）。这些更偏实现细节，深挖请转 [JVM](/docs/CS/Java/JDK/JVM/JVM.md)。

## This Directory Navigation

按「对象与类型 → 语言语义 → 现代语言 → 标准库 → 运行时边界 → 工具」六组组织：

- 对象与类型：[Object](/docs/CS/Java/JDK/Basic/Object.md)、[PrimitiveType](/docs/CS/Java/JDK/Basic/PrimitiveType.md)、[String](/docs/CS/Java/JDK/Basic/String.md)、[enum](/docs/CS/Java/JDK/Basic/enum.md)、[Generics](/docs/CS/Java/JDK/Basic/Generics.md)、[Lambda](/docs/CS/Java/JDK/Basic/Lambda.md)、[Annotation](/docs/CS/Java/JDK/Basic/Annotation.md)
- 语言语义与演进：[semantics](/docs/CS/Java/JDK/Basic/semantics.md)、[ModernLanguage](/docs/CS/Java/JDK/Basic/ModernLanguage.md)、[Reflection](/docs/CS/Java/JDK/Basic/Reflection.md)、[Ref](/docs/CS/Java/JDK/Basic/Ref.md)、[serialize](/docs/CS/Java/JDK/Basic/serialize.md)、[Throwable](/docs/CS/Java/JDK/Basic/Throwable.md)、[SPI](/docs/CS/Java/JDK/Basic/SPI.md)、[module](/docs/CS/Java/JDK/Basic/module.md)
- 标准库：[DateTime](/docs/CS/Java/JDK/Basic/DateTime.md)、[Regex](/docs/CS/Java/JDK/Basic/Regex.md)、[Security](/docs/CS/Java/JDK/Basic/Security.md)、[Process](/docs/CS/Java/JDK/Basic/Process.md)、[HttpClient](/docs/CS/Java/JDK/Basic/HttpClient.md)、[JAXP](/docs/CS/Java/JDK/Basic/JAXP.md)、[CharsetI18n](/docs/CS/Java/JDK/Basic/CharsetI18n.md)
- 运行时边界：[unsafe](/docs/CS/Java/JDK/Basic/unsafe.md)、[JNI](/docs/CS/Java/JDK/Basic/JNI.md)、[FFM](/docs/CS/Java/JDK/Basic/FFM.md)、[JDBC](/docs/CS/Java/JDK/Basic/JDBC.md)、[JNDI](/docs/CS/Java/JDK/Basic/JNDI.md)、[Instrumentation](/docs/CS/Java/JDK/Basic/Instrumentation.md)、[Intrinsics](/docs/CS/Java/JDK/Basic/Intrinsics.md)、[Direct Buffer](/docs/CS/Java/JDK/IO/Direct_Buffer.md)
- 工具与调度：[JDK 命令行工具](/docs/CS/Java/JDK/Basic/Tools.md)、[JMX](/docs/CS/Java/JDK/JMX.md)、[Class-File API](/docs/CS/Java/JDK/ClassFileAPI.md)、[定时任务总览](/docs/CS/Java/JDK/sche.md)、[升级迁移](/docs/CS/Java/JDK/Upgrade.md)

## Links

- [JDK](/docs/CS/Java/JDK/JDK.md)
