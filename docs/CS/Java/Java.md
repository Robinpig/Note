## Introduction

Java 是**跑在 JVM 上的静态强类型、面向对象、名义类型**语言：源码经 `javac` 编成 class 文件（字节码），由 JVM 解释 + JIT 执行，靠 GC 管理内存。它的核心竞争力不在语法精巧，而在**一套稳定的字节码契约 + 跨平台运行时 + 成熟可观测性 + 企业级生态厚度**——Spring、Netty、Kafka、Flink、Hadoop 都构建其上；逐门语言的适用场景与横向对比见 [编程语言横向对比](/docs/CS/Languages.md)。

本页是 `docs/CS/Java/` 的**语言入口与目录地图**：上半页讲这门语言的形状与主线，下半页给目录分区入口。JDK 的内部机制（类加载、运行时数据区、GC、JIT、模块、版本基线…）由 [JDK/JDK.md](/docs/CS/Java/JDK/JDK.md) 展开，本页只指路、不重述。

Java 的语言形状是被下面几条约束推出来的，每一条同时是承诺和代价：

| 设计 | 带来的后果 |
| :-- | :-- |
| 一次编写、到处运行（class 文件 + JVM 规范） | 字节码是唯一跨平台契约；JVM 是可替换的实现层（HotSpot / GraalVM / OpenJ9） |
| 静态、强、名义类型；单一继承 + 接口默认方法 | 编译期兜住大量错误；泛型靠**类型擦除**实现，运行时 `List<String>` 与 `List<Integer>` 共享同一个类 |
| 自动内存管理（GC） | 不用手动 `free`；代价是对象头开销、GC 停顿与常驻内存，调参见 GC 入口 |
| 向后兼容是硬承诺 | 旧 class 永远能跑在新 JVM 上；新 API 先加后弃用，升级靠 `--release` / `jdeprscan` 这类工具兜底 |
| 类加载器 + 类路径 / 模块路径 | 依赖隔离靠 ClassLoader；同名类多版本冲突是运行时故障的主要来源之一 |
| 标准库大而全（`java.base` 为根，70 个模块） | 不引第三方依赖就能干大多数事；可 jlink 裁剪，但 JDK 17 起强封装默认打开 |
| 并发以 OS 线程为基础（平台线程 1:1；21 起另有虚拟线程） | 同步阻塞写法可读性好；高并发要么调线程池、要么换虚拟线程 / 异步模型 |

读之前先校准几处直觉：

- **Java 不是「纯解释执行」**：`javac` 产出的是字节码；运行时解释器与 C1/C2 分层编译并存，热点方法被编译成本地代码，推测失败时去优化回退
- **Java 是值传递**：对象引用本身也按值传入方法，「Java 传引用」是常见误称
- **泛型是编译期擦除**：类型参数不进入运行期，所以不能 `new T[]`、不能 `instanceof List<String>`；桥方法用来维持重写多态
- **`==` 比较引用，`equals` 才是值相等**；重写 `equals` 必须同时重写 `hashCode`，否则哈希集合行为错误
- **`String` 不可变**：JDK 9 起内部改成 `byte[]` + coder（Compact Strings）；循环里拼接要换 `StringBuilder`
- **受检异常是 Java 的特色而非通则**：只有 `Error` / `RuntimeException` 之外的 `Exception` 子类被编译器强制处理，别用它控制流程
- **默认字符集自 JDK 18 起是 UTF-8**（JEP 400）；但 `native.encoding` 与终端编码仍随平台，跨平台读写文件应显式指定字符集，详见 [CharsetI18n](/docs/CS/Java/JDK/Basic/CharsetI18n.md)
- **虚拟线程不是新的 OS 线程**（JDK 21 终版，JEP 444）：它是 JVM 调度的轻量任务，复用少量 carrier 线程；`ThreadLocal` 在虚拟线程时代是成本项，JDK 25 起 Scoped Values（JEP 506）提供了不可变上下文的替代

## Version Baseline

与 JDK 子树同一口径：默认 **JDK 25 LTS**（源码基线 `jdk-25.0.5-ga`，class major 69），8 / 11 / 17 / 21 的差异按版本显式标注；完整 LTS 阶梯、支持期与已知漂移见 [JDK/JDK.md 的版本基线](/docs/CS/Java/JDK/JDK.md?id=version-baseline)。语言侧只需记住这几个转折点：

- **8 → 11**：Lambda / Stream（8）、`var`（10）、标准 HTTP Client（11）、单文件源码启动（11）；同时 JPMS（9）落地并开始移除 Java EE / CORBA 模块
- **11 → 17**：Records、Sealed Classes、模式匹配 `instanceof`、文本块、Switch 表达式；强封装默认打开（JEP 403），`--illegal-access` 被移除
- **17 → 21**：虚拟线程（JEP 444）、Sequenced Collections（JEP 431）、模式匹配 `switch`（441）、Record Patterns（440）
- **21 → 25**：Scoped Values 终版（506）、模块导入声明（511）、紧凑源文件与实例 `main`（512）、灵活构造器体（513）；移除 32 位 x86 端口（503）
- **25 → 27（前瞻）**：G1 全环境默认（523）、紧凑对象头默认开启（534）；下一个 LTS 是 29（2027-09）

逐版本特性见 [New](/docs/CS/Java/JDK/New.md)，升级检查表见 [Upgrade](/docs/CS/Java/JDK/Upgrade.md)。

## Quick Start

JDK 25 起支持**紧凑源文件与实例 `main`**（JEP 512，21 起预览）：

```java
// Hello.java
void main() {
    System.out.println("Hello, Java 25");
}
```

```shell
java Hello.java            # 单文件源码直接运行（JDK 11+；25 的紧凑写法无需 class 与 static main）
javac -d out Hello.java    # 传统两步：编译成 out/Hello.class（major 69）
java -cp out Hello         # 运行编译产物
jshell                     # 交互式 REPL（9+）
```

旧书写法 `public class Hello { public static void main(String[] args) { ... } }` 在 25 上照常合法；正式项目仍由构建工具（Maven / Gradle）调 `javac` 产出 class。工具链、模块、jlink 与诊断命令的完整清单见 [JDK/JDK.md 的 Quick Start](/docs/CS/Java/JDK/JDK.md?id=quick-start)。

## Language Model

语言主线按「类型与对象 → 泛型与函数式 → 异常 → 并发 → I/O → 模块 → 运行时」展开。以下每节只给本质与落点，机制细节由对应分区入口承担。

### Types and Object Model

Java 的类型只有两族：**基本类型**（primitive，值语义）与**引用类型**（class / interface / array / type variable；变量里存的是对象引用）。所有对象的根是 `Object`（identity、`equals` / `hashCode` / `toString`、`clone` / `finalize` 契约）；`String` 不可变且常量池化；`enum` 是编译器生成的特殊 class；`record` 是透明数据载体（JDK 16 终版）；`sealed` 约束子类型（JDK 17 终版）。值与引用语义、装箱拆箱、对象头与内存布局分属 Basic 与 JVM 两处入口。

### Generics, Lambdas and Streams

泛型在字节码层面被擦除，类型参数只保留在签名属性里供编译器使用；通配符（PECS）与桥方法是擦除的产物。Lambda 不是匿名内部类，而是 `invokedynamic` + `LambdaMetafactory` 生成的函数式接口实例；Stream 把外部迭代变成内部迭代，分中间操作与终端操作。集合接口与实现（List / Set / Queue / Map，JDK 21 起有 SequencedCollection）从 Collection 入口进入。

### Exceptions and Resources

`Throwable` 分为 `Error`（JVM 层面问题）与 `Exception`；`RuntimeException` 及其子类是非受检异常。try-with-resources 依赖 `AutoCloseable`，关闭时的新异常不会吞掉原始异常（`addSuppressed` 保留上下文）。异常是昂贵且破坏控制流的，不要拿它做正常分支。

### Concurrency and Memory Model

**JMM** 用 happens-before 定义可见性与有序性：`volatile` 保可见与有序，`synchronized` 兼有互斥与可见性，`final` 字段有安全发布语义，`VarHandle` 提供更细粒度的内存序。同步器由 AQS 统一排队（ReentrantLock、Semaphore、CountDownLatch…）；执行框架是 ThreadPoolExecutor / ForkJoinPool，异步组合是 CompletableFuture；JDK 21 起有虚拟线程，StructuredTaskScope（25 仍为预览）把并发的生命周期收进作用域。并发集合（ConcurrentHashMap、BlockingQueue…）归 Collection 入口的 Concurrent 一节。

### I/O and Native Boundary

`java.io` 是阻塞流（BIO），`java.nio` 是 Buffer / Channel / Selector 的多路复用（Linux 下 Selector 底层仍是 epoll），NIO.2 统一文件与异步通道；Direct Buffer 走堆外内存，受 `-XX:MaxDirectMemorySize` 约束；JDK 主线至今没有内置 io_uring Selector，需要 Netty incubator 或 JUring 这类第三方。JNI 是传统 native 边界，[FFM API](/docs/CS/Java/JDK/Basic/FFM.md)（JDK 22 终版）用 `Linker` / `MemorySegment` / `Arena` 覆盖它，细节见 [IO](/docs/CS/Java/JDK/IO/IO.md) 与 [Basic](/docs/CS/Java/JDK/Basic/Basic.md) 入口；HTTP 客户端、XML 与字符集/国际化分别见 [HttpClient](/docs/CS/Java/JDK/Basic/HttpClient.md)、[JAXP](/docs/CS/Java/JDK/Basic/JAXP.md)、[CharsetI18n](/docs/CS/Java/JDK/Basic/CharsetI18n.md)。

### Modules

JPMS（JDK 9）把代码分成模块：`module-info.java` 声明 requires / exports / opens / uses / provides。JDK 17 起默认强封装，反射访问 `jdk.internal.*` 要逐包 `--add-opens` / `--add-exports`；运行时镜像可用 jlink 按模块闭包裁剪。模块语法、封装边界与迁移开关见 Basic 入口的 module 篇。

### Runtime in One Paragraph

class 文件经三层类加载器装载 → 链接（校验 / 准备 / 解析）→ 初始化，进入运行时数据区（堆、Metaspace、线程栈、本地方法栈、PC）；执行引擎是解释器 + C1/C2 分层编译；GC 默认 G1（仅 server-class 机器，否则回落 Serial），可选 ZGC / Shenandoah / Parallel / Serial / Epsilon。整条链路的默认值与源码坐标都在 [JDK/JDK.md](/docs/CS/Java/JDK/JDK.md) 及其子入口 JVM / GC。

## Directory Map

<div style="text-align: center;">

![Java 语言地图：语法本体 → 标准库 → 运行时 → 生态](./img/java-language-map-sketch.svg)

</div>

<p style="text-align: center;">
图 1. Java 四层语言地图：从上到下是「语法本体 → 标准库 → 运行时 → 生态」，每块只标入口页，更深导航在各入口页内部。
</p>

本目录按「**语言本体（JDK 子树）→ 生态库（同级）**」组织。下表的入口页各自承担本分区的完整导航：

| 分区 | 入口 | 收什么 |
| :-- | :-- | :-- |
| JDK 与 JVM（核心） | [JDK/JDK.md](/docs/CS/Java/JDK/JDK.md) | 语言基础 Basic、集合 Collection、并发 Concurrency、I/O IO、虚拟机 JVM、垃圾回收 GC，以及 New / Upgrade / Loom / Valhalla / Servlet / ASM / ClassFileAPI / Agent / JMX / sche |
| 面向对象基础 | [OOP.md](/docs/CS/Java/OOP.md) | 封装 / 继承 / 多态与 Java 对象模型（Core Java 摘录，兼与 C++ 对照） |
| 连接池 | [ConnectionPool](/docs/CS/Java/ConnectionPool/ConnectionPool.md) | HiKariCP、Druid、DBCP 的架构、配置、监控与性能（Druid 另有安全一篇） |
| 工具与诊断 | [Tools](/docs/CS/Java/Tools/Tools.md) | Arthas、JFR、Lombok，以及 GCEasy / GCViewer / MAT 等诊断工具入口 |
| 生态与框架（单篇） | AspectJ、Codec、Disruptor、Ehcache、Guava_Cache、JCache、Gson、Jackson、Log4j、JUnit、Quarkus、Retrofit | AOP、编解码、环形队列、缓存、JSON、日志、测试、云原生框架、HTTP 客户端 |

生态单篇的检索索引：JSON 看 **Jackson**（Spring Boot 默认）与 **Gson**；缓存看 **JCache**（JSR-107 标准 API）与 **Ehcache** / **Guava_Cache**；二进制与文本编解码看 **Codec**；AOP 看 **AspectJ**；类型安全 HTTP 客户端看 **Retrofit**；云原生框架看 **Quarkus**（与 Spring Boot 走相反路线）；测试看 **JUnit 5**；日志看 **Log4j 2**；无锁流水线看 **Disruptor**。

## How to Read This Directory

Java 的内容分两条线。**语言线**回答「这门语言是什么、怎么写」：从对象模型与类型（Basic）出发，经集合（Collection）、并发（Concurrency）、I/O（IO），一路下到 JVM（JVM）与 GC（GC）——这是本仓库最深的一条线，也是面试与线上排障的公共底座。**生态线**回答「工程上怎么选、怎么用」：连接池、诊断工具、JSON、缓存、日志、测试、AOP 与框架，按问题查即可，不必顺序读。

如果只读最短路径：先看 [JDK/JDK.md](/docs/CS/Java/JDK/JDK.md) 的 Introduction 与 Version Baseline，建立版本与默认值口径；再按需进入 Basic / Concurrency / JVM。版本演进与升级分别看 New 与 Upgrade；想提前知道语言往哪走，看 Loom 与 Valhalla。

带着具体目的进来时：

| 目的 | 起点 |
| :-- | :-- |
| 系统学 Java 语言基础 | Basic → Collection → Concurrency → IO |
| 面试八股到源码级 | Basic → Concurrency → JVM → GC |
| 线上排查内存 / CPU / 停顿 | JDK 枢纽页的 Troubleshooting → GC → Tools |
| 选连接池或排查数据库连接 | ConnectionPool 入口 |
| 升级 JDK（8 / 11 / 17 / 21 / 25） | JDK 枢纽页的 Version Baseline → Upgrade → New |
| JSON 序列化选型 / 使用 | Jackson / Gson |
| 云原生、低内存启动 | Quarkus |

## Links

- [编程语言横向对比](/docs/CS/Languages.md)
- [Spring Boot](/docs/CS/Framework/Spring_Boot/Spring_Boot.md)
- [Netty](/docs/CS/Framework/Netty/Netty.md)
- [Tomcat](/docs/CS/Framework/Tomcat/Tomcat.md)
- [Kafka](/docs/CS/MQ/Kafka/Kafka.md)
- [JVM](/docs/CS/Java/JDK/JVM/JVM.md)

## References

1. [The Java Language Specification, Java SE 25 Edition](https://docs.oracle.com/javase/specs/jls/se25/html/)
2. [The Java Virtual Machine Specification, Java SE 25 Edition](https://docs.oracle.com/javase/specs/jvms/se25/html/)
3. [Java SE 25 API Specification](https://docs.oracle.com/en/java/javase/25/docs/api/)
4. [OpenJDK JEP Index](https://openjdk.org/jeps/0)
5. [Java SE Documentation](https://docs.oracle.com/en/java/)
6. [Effective Java, Third Edition](https://www.oreilly.com/library/view/effective-java/9780134686097/)
7. [Java Concurrency in Practice](https://jcip.net/)