## Version Baseline

> [!NOTE]
>
> 本篇及整个 `JVM/` 子树的**版本口径**：默认以 **JDK 25 LTS**（源码基线 `jdk-25.0.5-ga`，Premier 至 2030-09）为准；最新非 LTS 是 **JDK 27**（2026-09-15 GA），27 的变化只作前瞻；下个 LTS 是 JDK 29。子树的整体版本基线见 [JDK 枢纽页](/docs/CS/Java/JDK/JDK.md?id=version-baseline)，尚未回核的页面清单见 [Known Drift](/docs/CS/Java/JDK/JDK.md?id=known-drift-and-follow-up)。

读到旧口径表述时以本基线为准（标 27 的行是前瞻，不在 25 上生效）。JVM 域最容易被写错的默认行为变化：

| JEP | Release | 变化 |
| :-- | :-- | :-- |
| [JEP 523](https://openjdk.org/jeps/523) | 27 | **G1 成为所有环境的默认 GC**，废止了「受限环境（单 CPU / 堆 < 1792 MB）回落 Serial」这条自 JDK 9 起的老规则 |
| [JEP 534](https://openjdk.org/jeps/534) | 27 | **紧凑对象头默认启用**（96→64 bit）。履历：JEP 450（24 引入）→ JEP 519（25 转正式）→ 534（27 默认） |
| [JEP 363](https://openjdk.org/jeps/363) | 14 | **移除 CMS**（`gc/cms` 目录删除）。弃用见 [JEP 291](https://openjdk.org/jeps/291)（9） |
| [JEP 377](https://openjdk.org/jeps/377) | 15 | ZGC 由实验特性转为**产品特性**（不再需要 `-XX:+UnlockExperimentalVMOptions`） |
| [JEP 439](https://openjdk.org/jeps/439) | 21 | **分代 ZGC**；后续非分代模式在 24 移除 |
| JDK-8256425 | 18 | **偏向锁彻底移除**（`UseBiasedLocking` 连 obsolete 表条目都不剩）；弃用与默认禁用见 [JEP 374](https://openjdk.org/jeps/374)（15）。旧书里的 `[threadId\|epoch\|1\|01]` 位布局在 27 已无处可寻 |

其他跨版本易错点：**JEP 214**（9）移除了 CMS 的年轻代组合，`ParNew` 与 CMS 的搭配从此不再可选；`-XX:+PrintGCDetails` 自 **JEP 271**（9）起被统一的 `-Xlog:gc*` 取代；**永久代（PermGen）自 JDK 8 起移除**，代之以 [Metaspace](/docs/CS/Java/JDK/JVM/Metaspace.md)；`-XX:MaxPermSize` / `-XX:PermSize` 在 JDK 8 是「ignoring option ... support was removed in 8.0」告警，后续版本才作为未识别选项报错。

⚠️ **已弃用的旧建议**：`UseCompressedClassPointers` 在 JDK 25 仍默认 `true`，但已弃用（deprecated=25、obsolete 计划=26；`runtime/arguments.cpp`），网上"关掉 `-XX:-UseCompressedClassPointers` 可以怎样怎样"的说法在 JDK 25 上会触发弃用告警、在 JDK 26 起成为无效开关；JDK 27 已进 obsolete 表。同理已 obsolete 的还有 `MetaspaceReclaimPolicy`（21）。紧凑对象头的三个真实代价（堆超上限被自动关闭、与 `-UseObjectMonitorTable` 不兼容、identity hash 与 klass 抢位）见 [Object Header](/docs/CS/Java/JDK/JVM/Object_Header.md)。

> [!WARNING]
>
> **诊断命令名不存在 `VM.` → `GC.` 迁移**。JDK 25 的 metaspace / NMT 命令仍是 `VM.metaspace`、`VM.classloaders`、`VM.classloader_stats`、`VM.native_memory`；`GC.` 前缀只属于本来就管堆的 `GC.heap_info` / `GC.run` 等。踩坑根因：dcmd 的**名字**定义在 `.hpp` 的 `static const char* name()` 里，而 `.cpp` 构造函数开头那串字符串是**参数名**（`metaspaceDCmd.cpp` 的 `basic` / `show-loaders` / `by-spacetype` / `by-chunktype` / `vslist`），把后者当命令名会造出 `GC.metaspace_dump` 这类根本不存在的条目。详见 [Serviceability](/docs/CS/Java/JDK/JVM/Serviceability.md)。


## Introduction

JVM 是 Java 平台的运行时底座：`.java` 先由 [Javac](/docs/CS/Java/JDK/JVM/Javac.md) 编译成平台无关的 `.class`，再由 JVM 负责把类装载进内存、为对象分配空间、把字节码变成机器码并管理内存生命周期。它把「一次编写，到处运行」拆成了两层：**规范层**由 JVMS 定义 class 文件格式、指令集与运行时抽象；**实现层**由具体虚拟机（HotSpot、GraalVM、OpenJ9 等）决定解释器、JIT、GC 与线程模型如何落地。

本文是 `JVM/` 子树的枢纽页，按「架构分区 → 字节码与分派 → 运行时 → 对象分配 → 垃圾回收 → 线程与内存模型 → 原生接口 → 实现生态 → 调优与版本差异」组织。初读建议先抓住三条主线：

1. **一个类怎么进来**：类文件格式见 [ClassFile](/docs/CS/Java/JDK/JVM/ClassFile.md)，加载/链接/初始化见 [ClassLoader](/docs/CS/Java/JDK/JVM/ClassLoader.md)，方法元数据见 [Method](/docs/CS/Java/JDK/JVM/Method.md)。
2. **一个对象怎么活**：对象头与 oop/klass 二分见 [Object_Header](/docs/CS/Java/JDK/JVM/Object_Header.md) 与 [Oop-Klass](/docs/CS/Java/JDK/JVM/Oop-Klass.md)，分配快慢路径见本文「Object Allocation」与 [TLAB](/docs/CS/Java/JDK/JVM/TLAB.md)。
3. **一段代码怎么跑**：类文件与字节码模型见 [ClassFile](/docs/CS/Java/JDK/JVM/ClassFile.md) 与本文「Bytecode and Method Dispatch」，字节码分派见 [interpreter](/docs/CS/Java/JDK/JVM/interpreter.md)，分层编译见 [JIT](/docs/CS/Java/JDK/JVM/JIT.md)、[c1](/docs/CS/Java/JDK/JVM/c1.md) 与 [c2](/docs/CS/Java/JDK/JVM/c2.md)，回退见 [Deoptimization](/docs/CS/Java/JDK/JVM/Deoptimization.md)。

> [!TIP]
>
> 读本篇前最好先有 [ClassFile](/docs/CS/Java/JDK/JVM/ClassFile.md) 与 [Javac](/docs/CS/Java/JDK/JVM/Javac.md) 的上下文；遇到集中出现的类名，可在 [This Directory Navigation](#this-directory-navigation) 里按主题跳到对应子册。

## Architecture

![JVM 架构：类加载、运行时数据区与执行引擎](./img/jvm-architecture-sketch.svg)

<p style="text-align: center;">图 1. JVM 架构：读法是左侧 ClassLoader 子系统完成 Loading/Linking/Initialization；中间运行时数据区包含共享的 Metaspace/Heap 与线程私有的 JVM Stack/Native Stack/PC；右侧执行引擎列出解释器、JIT、GC 与 JNI/JavaCalls</p>

从 HotSpot 的实现看，JVM 可以分成七块互相咬合的部分：

| 子系统 | 核心职责 | 主要入口 / 关键数据结构 | 深入阅读 |
| :-- | :-- | :-- | :-- |
| ClassLoader Subsystem | 读取 `.class`、解析常量池、定义 Klass、链接与初始化 | `ClassFileParser`、`SystemDictionary`、`InstanceKlass` | [ClassLoader](/docs/CS/Java/JDK/JVM/ClassLoader.md) |
| Runtime Data Area | 管理堆、元空间、代码缓存、线程栈、PC、TLAB | `Universe`、`JavaThread`、`ThreadLocalAllocBuffer` | [Runtime_Data_Area](/docs/CS/Java/JDK/JVM/Runtime_Data_Area.md) |
| Execution Engine | 解释执行、分层编译、OSR 与反优化 | `TemplateInterpreter`、`CompileBroker`、`nmethod` | [ExecutionEngine](/docs/CS/Java/JDK/JVM/ExecutionEngine.md) |
| Memory Management | 分配对象、触发并执行 GC、回收类元数据 | `CollectedHeap`、`MemAllocator`、各收集器 | [GC](/docs/CS/Java/JDK/JVM/GC/GC.md) |
| Threading & Safepoint | Java 线程生命周期、状态切换、安全点与栈遍历 | `JavaThread`、`SafepointSynchronize`、`VMThread` | [Thread](/docs/CS/Java/JDK/JVM/Thread.md)、[Safepoint](/docs/CS/Java/JDK/JVM/Safepoint.md) |
| Native Interface | Java 与 C/C++ 双向调用、句柄与引用管理 | `JNIEnv`、`JavaCalls`、`JavaCallWrapper` | [JNI](/docs/CS/Java/JDK/Basic/JNI.md)、[JavaCall](/docs/CS/Java/JDK/JVM/JavaCall.md) |
| Runtime Support | 内存原语、TOS 缓存、平台抽象与诊断基础设施 | `os`、`CHeapObj`、`LogTag`、`AttachListener` | [RuntimeSupport](/docs/CS/Java/JDK/JVM/RuntimeSupport.md)、[Serviceability](/docs/CS/Java/JDK/JVM/Serviceability.md) |

### Class Loader Subsystem

Java 的动态类加载器在运行期「首次主动使用时」才加载类，而不是编译期一次性链接。完整的委托模型、`BuiltinClassLoader` 体系与验证/准备/解析细节见 [ClassLoader](/docs/CS/Java/JDK/JVM/ClassLoader.md)，这里只保留与架构图对应的三级关系：

![JDK 17 及以后内置类加载器：Boot → Platform → App 三级委派](./img/classloader-hierarchy-sketch.svg)

<p style="text-align: center;">图 2. JDK 17+ 内置类加载器三级关系：读法是 Bootstrap（以 null 表示）加载核心模块，PlatformClassLoader 承接原 JDK 8 的 ExtClassLoader，AppClassLoader 加载 classpath/module path，自定义加载器默认把请求向上委派</p>

JDK 9 引入 JPMS 后，`ExtClassLoader` 与 `sun.misc.Launcher` 已从 JDK 源码树移除，三个内置加载器统一继承 `jdk.internal.loader.BuiltinClassLoader`。类加载的产物不是「一段字节码」，而是 Metaspace 中的 `InstanceKlass` 及其方法、常量池和字段元数据，这部分与 [Metaspace](/docs/CS/Java/JDK/JVM/Metaspace.md)、[Method](/docs/CS/Java/JDK/JVM/Method.md) 直接衔接。

### Runtime Data Area

![运行时数据区：共享区与线程私有区](./img/jvm-runtime-areas-sketch.svg)

<p style="text-align: center;">图 3. 运行时数据区：读法是左侧为进程共享的 Heap、Metaspace、CodeCache 与其他表，右侧为每个线程私有的 JVM Stack、Native Stack、PC 与 TLAB；排查时先分清共享还是线程私有，再决定用堆转储、元空间命令还是线程栈分析</p>

按 JVMS 的抽象定义，运行时数据区包含方法区、堆、Java 虚拟机栈、本地方法栈、程序计数器；HotSpot 的落地方式如下：

| 区域 | 共享性 | 存放什么 | 生命周期 / 限制 | 常见排查 |
| :-- | :-- | :-- | :-- | :-- |
| Heap（堆） | 所有线程共享 | 对象实例（oop）、数组、JDK 7 起的字符串常量池、JDK 8 起的静态字段镜像 | JVM 启动创建；`-Xms/-Xmx` 控制上限 | `jcmd <pid> GC.heap_info`、堆转储 |
| Metaspace（元空间） | 所有线程共享 | `InstanceKlass`、方法字节码、常量池、注解等类元数据 | 默认不设硬上限，由 `-XX:MaxMetaspaceSize` 限制 | `jcmd <pid> VM.metaspace` |
| CodeCache（代码缓存） | 所有线程共享 | C1/C2 生成的 `nmethod`、解释器桩、i2c/c2i 适配器、OSR 代码 | `-XX:ReservedCodeCacheSize`，满后停止编译并告警 | `jcmd <pid> Compiler.codecache` |
| JVM Stack（Java 栈） | 每个 Java 线程私有 | 栈帧：局部变量表、操作数栈、动态链接、返回地址 | 线程创建时分配，`-Xss` 控制单线程栈大小 | 线程转储 `jstack` / `jcmd Thread.print` |
| Native Stack（本地栈） | 每个线程私有 | JNI / native 方法进入 C/C++ 后的平台栈帧 | 随 native 调用增长 | 原生崩溃日志、`pstack`/`lldb` |
| PC 寄存器 | 每个线程私有 | 当前执行字节码或机器码的地址 | 随线程创建/销毁 | 线程转储中的当前帧 |
| TLAB | 每个 Java 线程私有 | 年轻代分配区（G1 为 Eden region）中的线程私有分配缓冲区 | 随线程分配/退役，详见 [TLAB](/docs/CS/Java/JDK/JVM/TLAB.md) | `-Xlog:gc+tlab=debug`、JFR |

几个容易踩的口径：

- **方法区是逻辑概念**：规范只要求有方法区，不规定实现；HotSpot 在 JDK 8 起把方法区元数据放进 Metaspace（本地内存），而字符串常量池与静态字段存放在堆中。
- **CodeCache 不在 JVMS 定义里**：它是 HotSpot 为 JIT 代码准备的区域，但排查「CodeCache is full」或「compilation disabled」时必须看它。
- **直接内存（Direct Memory）**不属于运行时数据区：`ByteBuffer.allocateDirect` 走 `Unsafe.allocateMemory`，FFM 的 `MemorySegment` 走 FFM 内部 native 分配与 `Arena` 生命周期管理，二者都在堆外，计入 NMT 的 `Other`/`Internal` 等堆外分类。
- **线程栈大小不是堆参数**：`-Xss` 过小会 `StackOverflowError`，过大则大量线程时可能耗尽进程地址空间或容器内存。

### Execution Engine

![执行分派链路：解释器、热度事件、C1/C2 与 Deopt](./img/execution-engine-dispatch-sketch.svg)

<p style="text-align: center;">图 4. 执行引擎分派：读法是字节码先由模板解释器分派并累计方法入口/回边计数，越过阈值后提交 C1/C2 编译，生成的 nmethod 安装到 Method 上；推测失败时经 uncommon trap 反优化回解释器</p>

HotSpot 的执行引擎不是「只有解释器」或「全是 JIT」，而是三层协作：

1. **模板解释器**：启动时用宏汇编模板为每条字节码生成入口，再通过分派循环执行。每条指令在 `TemplateTable` 中对应一个模板，解释器真正执行的是模板生成的机器码，因此比纯 C++ switch 解释器快得多，并且能在方法入口与向后分支处收集计数。
2. **分层编译**：方法入口计数与回边计数共同驱动热度决策；默认 Tier 0（解释器）→ Tier 1/2/3（C1，带不同 profiling 级别）→ Tier 4（C2，做激进优化）。OSR 用于在长循环中把解释栈帧替换为编译栈帧；完整队列与阈值见 [JIT](/docs/CS/Java/JDK/JVM/JIT.md)。
3. **GC 与 Safepoint**：执行引擎在方法入口、回边、native 返回等安全点轮询，主动挂起线程；GC 需要停止世界时由 `VMThread` 发起 safepoint 操作，见 [Safepoint](/docs/CS/Java/JDK/JVM/Safepoint.md)。
4. **反优化**：类加载改变 CHA 假设、字段/方法依赖失效、uncommon trap 触发时，编译帧在 safepoint 被改回解释帧，见 [Deoptimization](/docs/CS/Java/JDK/JVM/Deoptimization.md)。

早期论文里的「server compiler 阶段」「methodOop」等叫法只适合理解历史；JDK 25 中应分别读 [C2](/docs/CS/Java/JDK/JVM/c2.md) 的 Ideal 图管线、[CodeCache](/docs/CS/Java/JDK/JVM/CodeCache.md) 的分段管理，以及 `Method` 上的 `nmethod` 安装逻辑。

### Java Native Interface

有时必须调用 native 代码：访问被 Java 还未覆盖的硬件/系统能力，复用已有 C/C++ 库，或者实现 JVM TI agent。JNI 是 Java 与本地代码互操作的官方标准，入口与引用语义见 [JNI](/docs/CS/Java/JDK/Basic/JNI.md)，HotSpot 侧调用链见 [JavaCall](/docs/CS/Java/JDK/JVM/JavaCall.md)；JDK 22 起新代码优先考虑 [FFM](/docs/CS/Java/JDK/Basic/FFM.md)（JEP 454）。

### Native Method Libraries

Native Method Libraries 是用 C/C++/汇编编写的 `.so` / `.dll` / `.dylib` 动态库，通过 `System.loadLibrary` 或 `System.load` 显式加载；`native` 方法声明本身不会自动链接库，方法首次调用时由 `NativeLookup::lookup` 走 `os::dll_lookup`（Linux `dlsym`）解析符号并绑定到 `Method::native_function`。声明 `native` 方法本身只是符号约定；JDK 24+ 上在未授予 native access 时首次调用 JNI（绑定 native 方法或加载本地库等受限操作）会触发 [JEP 472](https://openjdk.org/jeps/472) 的告警，显式授权用 `--enable-native-access`。

## Bytecode and Method Dispatch

![字节码与方法分派：.class 结构、指令与五类 invoke](./img/jvm-bytecode-dispatch-sketch.svg)

<p style="text-align: center;">图 5. 字节码与方法分派：读法是左侧 .class 的常量池、字段、方法与属性，右侧 Code 属性保存指令与异常表；下方五类 invoke 区分静态解析与动态分派，invokedynamic 通过引导方法链接 CallSite</p>

[ClassFile](/docs/CS/Java/JDK/JVM/ClassFile.md) 给出完整格式，这里补上从「文件格式」到「执行分派」的桥：

- **常量池是符号引用中心**：`CONSTANT_Class`、`Fieldref`、`Methodref`、`InterfaceMethodref` 保存名字与描述符索引，类加载解析后把槽位替换为运行时元数据指针；`InvokeDynamic` 额外指向 `BootstrapMethods` 中的引导方法。
- **方法表与属性**：每个 `method_info` 带访问标志、名称、描述符和属性表；可执行代码放在 `Code` 属性中，包含 `max_stack`、`max_locals`、字节码数组、异常表和 `StackMapTable`。
- **验证不是可选项**：类加载验证通过 `StackMapTable` 检查类型状态，保证字节码不会越界访问局部变量/操作数栈或破坏类型安全；详情见 [ClassLoader](/docs/CS/Java/JDK/JVM/ClassLoader.md)。

### Instruction Set and Operand Stack

Java 字节码是**基于栈**的指令集：JVM 栈帧里有局部变量表和操作数栈，大多数指令从栈顶弹出操作数、把结果压回栈顶；`long`/`double` 在局部变量表和操作数栈都按两个 32 位槽计，验证时按值类型类别区分。指令大致分为：

| 类别 | 代表指令 | 说明 |
| :-- | :-- | :-- |
| 常量加载 | `aconst_null`、`ldc`、`bipush` | 把常量池条目或立即数压栈 |
| 局部变量 | `iload`/`istore`、`aload`/`astore` | 读写当前栈帧局部变量槽 |
| 栈操作 | `dup`、`swap`、`pop` | 调整操作数栈；`new` 后编译器用 `dup` 保留一份引用给 `<init>` |
| 字段访问 | `getfield`/`putfield`、`getstatic`/`putstatic` | 实例字段需对象引用；静态字段按类解析 |
| 方法调用 | 五类 `invoke*` | 见下节，差异在解析时机与目标选择 |
| 控制转移 | `ifeq`、`goto`、`tableswitch` | 条件分支、无条件跳转、`switch` 跳转表 |
| 对象与数组 | `new`、`newarray`、`anewarray`、`arraylength` | 创建对象/数组与访问数组元素 |
| 监视器 | `monitorenter`、`monitorexit` | 进入/退出对象 monitor，实现 `synchronized` |
| 异常处理 | `athrow` | 显式抛出异常，触发异常表查找与栈展开 |
| 返回 | `ireturn`、`areturn`、`return` | 把返回值交给调用者并弹出当前帧 |

### Method Invocation

五类调用指令的关键区别在于「**何时选目标**」与「**按什么选目标**」：

| 指令 | 典型场景 | 目标选择 |
| :-- | :-- | :-- |
| `invokestatic` | 静态方法与静态工具方法 | 链接期解析目标，直接调用 |
| `invokespecial` | 构造方法 `<init>`、`private` 方法、`super` 调用 | 按符号引用静态解析到具体方法，不参与虚分派 |
| `invokevirtual` | 普通实例方法（含被重写的方法） | 按接收者实际类型查 vtable 动态分派 |
| `invokeinterface` | 接口方法调用 | 按接收者类对接口的实现查 itable 分派 |
| `invokedynamic` | Lambda、字符串拼接策略、脚本语言运行器 | 首次执行运行引导方法，返回 `CallSite` / `MethodHandle`，之后按调用点链接结果执行 |

几点值得记清楚：

- **符号引用到直接引用**：常量池里的 `Methodref` / `InterfaceMethodref` 先解析、做访问检查，再得到方法元数据；`invokevirtual` / `invokeinterface` 的分派发生在解析之后。
- **动态分派与内联**：`invokevirtual` 依赖 vtable，`invokeinterface` 依赖 itable；JIT 通过类层次分析（CHA）和单态/双态内联缓存把动态分派优化成直接调用或守卫内联，假设失效时触发去优化，见 [Deoptimization](/docs/CS/Java/JDK/JVM/Deoptimization.md)。
- **`invokedynamic` 与 Lambda**：Lambda 表达式在 javac 中通常编译为 `invokedynamic`，引导方法 `LambdaMetafactory` 返回一个 `CallSite`，调用点只链接一次；方法句柄语义见 [MethodHandle](/docs/CS/Java/JDK/Basic/MethodHandle.md)，Lambda 细节见 [Lambda](/docs/CS/Java/JDK/Basic/Lambda.md)。

### Exception Handling

方法级异常表由若干 `(start_pc, end_pc, handler_pc, catch_type)` 条目组成：字节码抛出异常时，当前帧先按程序计数器匹配区间与异常类型，命中则跳到 `handler_pc`；否则弹出当前帧、回到调用者继续查找，直到栈空或到达未捕获处理器。`finally` 在 javac 中通常被展开成正常路径与异常路径上的重复清理代码；`synchronized` 块由 `monitorenter`/`monitorexit` 与隐式异常处理器成对保证解锁。语言层语义见 [Throwable](/docs/CS/Java/JDK/Basic/Throwable.md)。

## Runtime

运行时基础设施围绕「启动 → 线程 → 退出」三件事展开：

- 启动路径：`java` 启动器 → `JNI_CreateJavaVM` → `Threads::create_vm` → 初始化栈/堆/编译器，见 [start](/docs/CS/Java/JDK/JVM/start.md)；JDK 25 的高频启动加速机制（CDS、动态归档、AOT）见 [Startup_Acceleration](/docs/CS/Java/JDK/JVM/Startup_Acceleration.md)。
- 线程模型：每个 Java 线程对应 `JavaThread` 与 OS 线程，状态机、生命周期与锁/唤醒见 [Thread](/docs/CS/Java/JDK/JVM/Thread.md)；虚拟线程的载体线程与挂载/卸载见 [Loom](/docs/CS/Java/JDK/Loom.md)。
- 退出路径：有序销毁（`DestroyJavaVM`）、`halt` 与崩溃终止见 [destroy](/docs/CS/Java/JDK/JVM/destroy.md)。

虚拟机和 Java 层之间有两条相反方向的桥：**JNI 下行**由 Java 调 native 走 JNI，**JavaCalls 上行**由 HotSpot 主动调用 Java 方法（如 `main` 启动、类初始化 `<clinit>`、反射调用）走 `JavaCalls`。两者最终都会落在栈帧适配与线程状态切换上：

![Java 与 VM 的双向桥：JNI 下行，JavaCalls 上行](./img/jvm-jni-javacalls-sketch.svg)

<p style="text-align: center;">图 6. Java 与 VM 的双向桥：读法是 Java 调 native 通过 JNIEnv 进入本地栈，HotSpot 调 Java 通过 JavaCalls 进入解释器/编译代码；i2c/c2i 适配器与 native wrapper 负责栈帧转换</p>

## Object Allocation

Java 里 `new` 一个对象表面只有一行代码，底层却横跨模板解释器、运行时入口、Klass、堆分配器、TLAB 与 GC。完整流程可以压缩成五步，但每一步的「快/慢」分叉才是有意思的地方：

1. **解析并检查类**：常量池索引必须已解析为 `JVM_CONSTANT_Class`；类已初始化则走快路径，未初始化或抽象类/接口等非法目标则走慢路径触发 `<clinit>` 或抛出异常。
2. **确定对象大小**：从 `Klass::layout_helper` 取实例大小，检查慢路径标记位（畸形或特殊类）。
3. **分配内存**：优先在线程私有 TLAB 内做指针加法；失败则走 `MemAllocator` 的慢路径，再退到堆的 `CollectedHeap::mem_allocate`。
4. **初始化内存**：字段清零、设置对象头（mark word 与 klass / 紧凑头）。
5. **执行构造方法**：`new` 只分配并初始化到「零值 + 对象头」，随后字节码中的 `invokespecial` 调用 `<init>` 才执行字段赋值与父类构造。

![对象创建全链路：new → 分配 → 零值 → 头初始化 → <init>](./img/jvm-object-alloc-flow-sketch.svg)

<p style="text-align: center;">图 7. 对象创建全链路：读法是先看模板解释器内的 TLAB 快路径，再看类未初始化或 TLAB 失败时进入的 InterpreterRuntime / MemAllocator 慢路径，最后看对象头初始化与 &lt;init&gt; 的分界</p>

### Bytecode Entry: TemplateTable::_new

解释执行 `new` 时执行的是 `TemplateTable::_new` 生成的机器码。JDK 25 的快路径先用 `clinit_barrier` 判断类是否已初始化，再从 `layout_helper` 取大小并尝试 `tlab_allocate`：

```cpp
void TemplateTable::_new() {
  transition(vtos, atos);
  __ get_unsigned_2_byte_index_at_bcp(rdx, 1);
  Label slow_case;
  Label slow_case_no_pop;
  Label done;
  Label initialize_header;

  __ get_cpool_and_tags(rcx, rax);

  // Make sure the class we're about to instantiate has been resolved.
  // This is done before loading InstanceKlass to be consistent with the order
  // how Constant Pool is updated (see ConstantPool::klass_at_put)
  const int tags_offset = Array<u1>::base_offset_in_bytes();
  __ cmpb(Address(rax, rdx, Address::times_1, tags_offset), JVM_CONSTANT_Class);
  __ jcc(Assembler::notEqual, slow_case_no_pop);

  // get InstanceKlass
  __ load_resolved_klass_at_index(rcx, rcx, rdx);
  __ push(rcx);  // save the contexts of klass for initializing the header

  // make sure klass is initialized
  // init_state needs acquire, but x86 is TSO, and so we are already good.
  assert(VM_Version::supports_fast_class_init_checks(), "must support fast class initialization checks");
  __ clinit_barrier(rcx, nullptr /*L_fast_path*/, &slow_case);

  // get instance_size in InstanceKlass (scaled to a count of bytes)
  __ movl(rdx, Address(rcx, Klass::layout_helper_offset()));
  // test to see if it is malformed in some way
  __ testl(rdx, Klass::_lh_instance_slow_path_bit);
  __ jcc(Assembler::notZero, slow_case);
```

快路径继续做 `__ tlab_allocate`、按对象大小清零字段（`ZeroTLAB` 时跳过）、写对象头；只要任一检查失败就跳到 `slow_case`，调用 `InterpreterRuntime::_new`：

```cpp
JRT_ENTRY(void, InterpreterRuntime::_new(JavaThread* current, ConstantPool* pool, int index))
  Klass* k = pool->klass_at(index, CHECK);
  InstanceKlass* klass = InstanceKlass::cast(k);

  // Make sure we are not instantiating an abstract klass
  klass->check_valid_for_instantiation(true, CHECK);

  // Make sure klass is initialized
  klass->initialize(CHECK);

  oop obj = klass->allocate_instance(CHECK);
  current->set_vm_result_oop(obj);
JRT_END
```

`InterpreterRuntime::_new` 做三件快路径不做的事：`check_valid_for_instantiation` 拒绝抽象类/接口等非法实例化，`klass->initialize` 触发 `<clinit>`，最后通过 `InstanceKlass::allocate_instance` 进入通用分配器：

```cpp
instanceOop InstanceKlass::allocate_instance(TRAPS) {
  assert(!is_abstract() && !is_interface(), "Should not create this object");
  size_t size = size_helper();  // Query before forming handle.
  return (instanceOop)Universe::heap()->obj_allocate(this, size, CHECK_NULL);
}
```

### Allocation Core: MemAllocator

`InstanceKlass::allocate_instance` 调用 `Universe::heap()->obj_allocate`；`CollectedHeap::obj_allocate` 构造 `ObjAllocator`（`MemAllocator` 的子类）并调用 `allocate()`：

```cpp
inline oop CollectedHeap::obj_allocate(Klass* klass, size_t size, TRAPS) {
  ObjAllocator allocator(klass, size, THREAD);
  return allocator.allocate();
}
```

`MemAllocator::allocate` 把「拿内存」与「初始化内存」拆开：先在 `mem_allocate(allocation)` 中拿到一块 `HeapWord*`，再调用多态的 `initialize(mem)`（普通对象是 `ObjAllocator::initialize`，数组是 `ObjArrayAllocator::initialize`）：

```cpp
oop MemAllocator::allocate() const {
  oop obj = nullptr;
  {
    Allocation allocation(*this, &obj);
    HeapWord* mem = mem_allocate(allocation);
    if (mem != nullptr) {
      obj = initialize(mem);
    } else {
      // The unhandled oop detector will poison local variable obj,
      // so reset it to null if mem is null.
      obj = nullptr;
    }
  }
  return obj;
}
```

`mem_allocate` 的分层很清晰：先试已有 TLAB 的快路径，再试 TLAB 慢路径（补齐/更换新 TLAB），最后才落到堆共享区 `mem_allocate_outside_tlab`：

```cpp
HeapWord* MemAllocator::mem_allocate(Allocation& allocation) const {
  if (UseTLAB) {
    // Try allocating from an existing TLAB.
    HeapWord* mem = mem_allocate_inside_tlab_fast();
    if (mem != nullptr) {
      return mem;
    }
  }

  // Allocation of an oop can always invoke a safepoint.
  DEBUG_ONLY(allocation._thread->check_for_valid_safepoint_state());

  if (UseTLAB) {
    // Try refilling the TLAB and allocating the object in it.
    HeapWord* mem = mem_allocate_inside_tlab_slow(allocation);
    if (mem != nullptr) {
      return mem;
    }
  }

  return mem_allocate_outside_tlab(allocation);
}
```

### TLAB Refill and Retire

当 TLAB 剩余空间不足以容纳当前对象时，`mem_allocate_inside_tlab_slow` 先判断剩余空间是否「大到不该浪费」：若 `tlab.free() > tlab.refill_waste_limit()`，记录本次慢分配并返回 `nullptr`，让本次对象直接从共享区分配，旧 TLAB 继续留给后续小对象使用；否则退役旧 TLAB（尾部填充 filler 对象，通常是 `int[]` 数组，保证 Eden 线性遍历可直接跳过空洞），计算新 TLAB 大小并向堆申请：

```cpp
HeapWord* MemAllocator::mem_allocate_inside_tlab_slow(Allocation& allocation) const {
  HeapWord* mem = nullptr;
  ThreadLocalAllocBuffer& tlab = _thread->tlab();

  if (JvmtiExport::should_post_sampled_object_alloc()) {
    // When sampling we artificially set the TLAB end to the sample point.
    // When we hit that point it looks like the TLAB is full, but it's
    // not necessarily the case. Set the real end and retry the allocation.

    // Undo previous adjustment of end.
    // Note that notify_allocation_jvmti_sampler will set a new sample point.
    tlab.set_back_allocation_end();

    // Retry the TLAB allocation with the proper end
    mem = tlab.allocate(_word_size);

    if (mem != nullptr) {
      return mem;
    }
  }

  // Retain tlab and allocate object in shared space if
  // the amount free in the tlab is too large to discard.
  if (tlab.free() > tlab.refill_waste_limit()) {
    tlab.record_slow_allocation(_word_size);
    return nullptr;
  }

  // Discard tlab and allocate a new one.

  // Record the amount wasted
  tlab.record_refill_waste();

  // Retire the current TLAB
  _thread->retire_tlab();

  // To minimize fragmentation, the last TLAB may be smaller than the rest.
  size_t new_tlab_size = tlab.compute_size(_word_size);

  if (new_tlab_size == 0) {
    return nullptr;
  }

  // Allocate a new TLAB requesting new_tlab_size. Any size
  // between minimal and new_tlab_size is accepted.
  size_t min_tlab_size = ThreadLocalAllocBuffer::compute_min_size(_word_size);
  mem = Universe::heap()->allocate_new_tlab(min_tlab_size, new_tlab_size, &allocation._allocated_tlab_size);
  if (mem == nullptr) {
    assert(allocation._allocated_tlab_size == 0,
           "Allocation failed, but actual size was updated. min: %zu"
           ", desired: %zu, actual: %zu",
           min_tlab_size, new_tlab_size, allocation._allocated_tlab_size);
    return nullptr;
  }
  assert(allocation._allocated_tlab_size != 0, "Allocation succeeded but actual size not updated. mem at: "
         PTR_FORMAT " min: %zu, desired: %zu",
         p2i(mem), min_tlab_size, new_tlab_size);

  // ...and clear or zap just allocated TLAB, if needed.
  if (ZeroTLAB) {
    Copy::zero_to_words(mem, allocation._allocated_tlab_size);
  } else if (ZapTLAB) {
    // Skip mangling the space corresponding to the object header to
    // ensure that the returned space is not considered parsable by
    // any concurrent GC thread.
    size_t hdr_size = oopDesc::header_size();
    Copy::fill_to_words(mem + hdr_size, allocation._allocated_tlab_size - hdr_size, badHeapWordVal);
  }

  _thread->fill_tlab(mem, _word_size, allocation._allocated_tlab_size);

  return mem;
}
```

这里的 `refill_waste_limit`、`compute_size` 都来自 [TLAB](/docs/CS/Java/JDK/JVM/TLAB.md) 中 `ThreadLocalAllocBuffer` 的历史分配统计：年轻线程分配快，TLAB 可以大一些；分配慢或突然出现大对象时，避免每次都为小对象换一整块 TLAB。`retire_tlab` 调用 `ThreadLocalAllocBuffer::retire` → `insert_filler` 填 filler 对象，原因是 GC 在 Eden 中按地址顺序线性扫描对象，不能遇到未使用的空洞就停下来逐字节猜。

![TLAB 分配慢路径：refill_waste_limit 与 retire 决策](./img/jvm-tlab-lifecycle-sketch.svg)

<p style="text-align: center;">图 8. TLAB 慢路径决策：读法是先比较剩余空间与 refill_waste_limit；超过阈值只记慢分配并从共享区分配，不超过则退役旧 TLAB、填 filler 对象、计算并申请新 TLAB</p>

### Outside TLAB and G1 Allocation

TLAB 分配失败后进入 `Universe::heap()->mem_allocate`。当前默认收集器 G1 的实现把大对象与普通对象分开处理：普通对象先走 `G1Allocator` 的 `MutatorAllocRegion` 无锁/低锁开销切分；失败后在 `Heap_lock` 下重试，仍失败则触发一次 Young GC 后循环重试：

```cpp
inline HeapWord* G1CollectedHeap::attempt_allocation(size_t min_word_size,
                                                     size_t desired_word_size,
                                                     size_t* actual_word_size,
                                                     bool allow_gc) {
  assert_heap_not_locked_and_not_at_safepoint();
  assert(!is_humongous(desired_word_size), "attempt_allocation() should not "
         "be called for humongous allocation requests");

  // Fix NUMA node association for the duration of this allocation
  const uint node_index = _allocator->current_node_index();

  HeapWord* result = _allocator->attempt_allocation(node_index, min_word_size, desired_word_size, actual_word_size);

  if (result == nullptr) {
    *actual_word_size = desired_word_size;
    result = attempt_allocation_slow(node_index, desired_word_size, allow_gc);
  }

  assert_heap_not_locked();
  if (result != nullptr) {
    assert(*actual_word_size != 0, "Actual size must have been set here");
    dirty_young_block(result, *actual_word_size);
  } else {
    *actual_word_size = 0;
  }

  return result;
}
```

G1 的分配路径有三个值得记住的分界点：

- **Humongous 对象**：大小达到 Region 一半及以上的对象走 `attempt_allocation_humongous`，不经过普通 TLAB 路径；分配前会按策略检查是否需要启动并发标记周期。
- **`allocate_new_tlab` 不允许触发 GC**：内部调用 `attempt_allocation(..., false /* allow_gc */)`，避免 TLAB 申请过程中吞掉超过 GC 开销上限的信号；TLAB 申请失败会回到 `mem_allocate_outside_tlab`，由真正分配对象时决定是否 GC。
- **失败后循环**：`attempt_allocation_slow` 在锁内重试 → `do_collection_pause` → 若另一个线程已经完成 GC 则直接重试；直到成功、达到 `gc_overhead_limit_exceeded` 返回 `nullptr`，最终抛 `OutOfMemoryError`。

### Object Initialization

拿到内存后由 `ObjAllocator::initialize` 完成「清零 + 对象头」：

```cpp
void MemAllocator::mem_clear(HeapWord* mem) const {
  assert(mem != nullptr, "cannot initialize null object");
  const size_t hs = oopDesc::header_size();
  assert(_word_size >= hs, "unexpected object size");
  if (oopDesc::has_klass_gap()) {
    oopDesc::set_klass_gap(mem, 0);
  }
  Copy::fill_to_aligned_words(mem + hs, _word_size - hs);
}

oop MemAllocator::finish(HeapWord* mem) const {
  assert(mem != nullptr, "null object pointer");
  // Need a release store to ensure array/class length, mark word, and
  // object zeroing are visible before setting the klass non-null, for
  // concurrent collectors.
  if (UseCompactObjectHeaders) {
    oopDesc::release_set_mark(mem, _klass->prototype_header());
  } else {
    oopDesc::set_mark(mem, markWord::prototype());
    oopDesc::release_set_klass(mem, _klass);
  }
  return cast_to_oop(mem);
}

oop ObjAllocator::initialize(HeapWord* mem) const {
  mem_clear(mem);
  return finish(mem);
}
```

两个关键点：

1. **清零范围**：`mem_clear` 保留对象头区域（`hs`）不直接写，先把 klass gap 清零（压缩指针下用于对齐），再清零实例字段；随后 `finish` 写对象头。若使用 `UseCompactObjectHeaders`（JDK 24 引入、JDK 25 转产品但默认关闭），对象头压缩为 64 位，`finish` 直接通过 `release_set_mark(mem, _klass->prototype_header())` 一次性写入 mark 与 klass 信息。
2. **发布顺序**：`release_set_klass` 使用 release 语义，确保对象清零、数组长度等写入在 klass 变为非空之前对所有并发 GC 线程可见；否则并发标记线程可能看到半初始化对象。

`<init>` 是分配之后由字节码解释执行的独立步骤；构造方法抛出异常或调用 `this`/`super` 链失败时，已分配的对象不会回滚为「未分配」，只是引用不会从栈帧发布出去，最终由 GC 回收。

### Allocation Path Summary

| 场景 | 路径 | 关键条件 / 源码入口 |
| :-- | :-- | :-- |
| 普通对象 + TLAB 有空间 | 模板解释器内联快路径 | `TemplateTable::_new` → `tlab_allocate` |
| TLAB 不足 / 类未初始化 | C++ 慢路径 → `MemAllocator` | `InterpreterRuntime::_new` → `MemAllocator::allocate` |
| TLAB 剩余可用但不足 | 直接从共享区分配，保留旧 TLAB | `free > refill_waste_limit` |
| TLAB 需要更换 | 退役 + 申请新 TLAB | `retire_tlab` → `allocate_new_tlab` |
| 大对象（G1） | Humongous 分配 | `G1CollectedHeap::attempt_allocation_humongous` |
| 堆空间不足 | 加锁重试 → Young GC → 再次尝试 | `G1CollectedHeap::attempt_allocation_slow` |

## GC

自动内存管理由 [GC](/docs/CS/Java/JDK/JVM/GC/GC.md) 统一展开；从 JVM 枢纽视角记住各收集器的定位即可：

| 收集器 | 回收范围 | 特点与典型场景 | 基线口径 |
| :-- | :-- | :-- | :-- |
| Serial / Serial Old | 新生代 + 老年代，单线程 | 小堆、容器受限、启动阶段；实现简单，停顿随堆大小线性增长，适合小堆而不是吞吐瓶颈场景 | JDK 25 仍在，受限环境可能回退 Serial |
| Parallel / Parallel Old | 新生代 + 老年代，多线程 | 吞吐优先、批量离线任务 | JDK 25 可用 |
| G1 | 全堆 Region 化，分代收集 | 默认收集器，停顿可控、混合回收 | JDK 25 默认：`gc/g1` |
| ZGC | 全堆并发标记/并发重定位 | 大堆、低延迟；JDK 21 引入分代（JEP 439）、JDK 23 默认分代（JEP 474）、JDK 24 移除无分代模式（JEP 490） | JDK 25 产品特性 |
| Shenandoah | 全堆并发压缩 | 低延迟、低暂停；分代模式在 JDK 25 转正（JEP 521），仍可选非分代 | JDK 25 产品特性 |
| Epsilon | 不做回收 | 性能测试、短生命周期无 GC 场景 | 实验特性 |

- GC 根包括线程栈帧中的局部变量/操作数栈引用、静态字段、JNI 全局/局部引用、类元数据里的镜像引用与 monitor 等。
- `System.gc()` 在规范层面没有强制回收保证，只是建议；HotSpot 默认会触发一次 Full GC，但可用 `-XX:+DisableExplicitGC` 禁用，收集器实现也可能调整其行为，生产代码不要依赖它做内存管理。
- 对象分配失败是 GC 的主要触发源；G1 会把分配失败、Humongous 分配、并发标记周期与停顿预测模型联动，细节见 [G1](/docs/CS/Java/JDK/JVM/GC/G1.md)。

### Deoptimization

当类加载使内联假设失效或编译代码触发 uncommon trap 时，依赖该优化的方法会被标记为不可用；当前正在执行的线程在下一个 safepoint「滚动」到安全位置，把编译栈帧转成解释器栈帧，再从解释器继续执行。无效类加载在该线程到达 safepoint 之前对它不可见。完整状态迁移与重编译策略见 [Deoptimization](/docs/CS/Java/JDK/JVM/Deoptimization.md)。

## Threading, Locks and Memory Model

![线程、锁与 Java 内存模型：从 JavaThread 到 happens-before](./img/jvm-thread-memory-model-sketch.svg)

<p style="text-align: center;">图 9. 线程、锁与内存模型：读法是左侧平台线程经 JavaThread 映射到 OS 线程，虚拟线程靠 Continuation/StackChunk 在载体线程上挂载/卸载；右侧对象头与 ObjectMonitor 构成锁膨胀链；下方 happens-before 规则约束跨线程可见性与重排序</p>

### Java Thread and Virtual Thread

在 HotSpot 中，Java 平台线程由 Java 层 `Thread` 对象、VM 层 `JavaThread` 和操作系统线程三者组成，三者状态并不等同：`Thread.State` 是 Java API 视角，`JavaThreadState` 是 VM 视角，线程状态切换还要配合 safepoint。线程状态机、生命周期与锁/唤醒见 [Thread](/docs/CS/Java/JDK/JVM/Thread.md) 与 [Safepoint](/docs/CS/Java/JDK/JVM/Safepoint.md)。

虚拟线程由 [Loom](/docs/CS/Java/JDK/Loom.md) 引入，多个虚拟线程复用少量载体线程（默认 `ForkJoinPool` 调度）。阻塞时虚拟线程把栈帧冻到堆上的 `StackChunk`（[Continuation](/docs/CS/Java/JDK/JVM/Continuation.md) / [StackChunk](/docs/CS/Java/JDK/JVM/StackChunk.md)）并从载体线程卸载，恢复时再 thaw 回来；因此**不要用线程本地变量、线程池大小或栈深度直觉去套虚拟线程**。JDK 24 的 [JEP 491](https://openjdk.org/jeps/491) 让 `synchronized` 内阻塞不再 pin 住载体线程；但 JNI 调用、部分本地阻塞仍可能造成 pinning。

### Object Monitor and Locking

`monitorenter`/`monitorexit` 操作的是对象头 mark word 关联的 monitor。HotSpot 的锁状态沿「无锁 → 轻量级锁 → 重量级 `ObjectMonitor`」膨胀：JDK 25 默认 `LockingMode=LM_LIGHTWEIGHT`，轻量级 fast-locking 通过对象头 lock 位与栈上 `BasicLock` 记录持有者，竞争失败则膨胀成重量级锁；竞争线程进入入口队列，调用 `wait()` 的线程进入等待集，`notify()` 后回到入口队列重新竞争。偏向锁在 JDK 15 默认禁用、JDK 18 移除（JDK-8256425），旧资料里的「对象头前 23 位装 threadId」不能再作为 JDK 25 口径；mark word 位布局与紧凑对象头见 [Object_Header](/docs/CS/Java/JDK/JVM/Object_Header.md)。

Java 层还有一条不依赖 monitor 的同步路线：`AbstractQueuedSynchronizer`（[AQS](/docs/CS/Java/JDK/Concurrency/AQS.md)）之上的 `ReentrantLock`、`ReadWriteLock`、`Semaphore`，以及无锁的 `Atomic`/`VarHandle`/`StampedLock`。二者的可见性保证都落在 JMM 的 happens-before 上，但调度公平性、条件队列、可中断性与虚拟线程适配不同，详见 [Lock](/docs/CS/Java/JDK/Concurrency/Lock.md)、[synchronized](/docs/CS/Java/JDK/Concurrency/synchronized.md)、[ReentrantLock](/docs/CS/Java/JDK/Concurrency/ReentrantLock.md)。

### Java Memory Model

JMM 由 Java 语言规范（JLS 第 17 章）定义、由 JVM 实现落地，约定**可见性、原子性与有序性**，核心是 happens-before 偏序：同一线程内的程序次序、监视器解锁先于后续加锁、`volatile` 写先于后续读、线程 `start()`/`join()` 建立的跨线程边界、`final` 字段构造结束的冻结规则，以及传递性。未建立 happens-before 的读写可以重排，也不保证另一线程立刻可见。

- `volatile` 保证可见性与有序性，但对 `i++` 这类「读-改-写」复合操作不保证原子性；需要 CAS 用 `Atomic*` 或 [VarHandle](/docs/CS/Java/JDK/Concurrency/VarHandle.md)。
- 安全发布要求对象引用在构造完成前不逸出 `this`，`final` 字段的初始化安全依赖构造结束的冻结与引用的正确发布；单例、延迟初始化与双重检查锁要配 `volatile` 或 `final` 语义。
- 底层内存屏障、acquire/release 与硬件内存模型的关系见 [JMM](/docs/CS/Java/JDK/Concurrency/JMM.md)、[volatile](/docs/CS/Java/JDK/Concurrency/volatile.md)；`Unsafe` 的裸内存访问绕开这些保证，见 [unsafe](/docs/CS/Java/JDK/Basic/unsafe.md)。

## Native Method Interface

Java 调用本地方法的完整链路（`JavaCalls` → `JavaCallWrapper` → `call_stub` → 本地函数 → 返回并处理栈帧）见 [JavaCall](/docs/CS/Java/JDK/JVM/JavaCall.md)；JNI API 语义、`JNIEnv` 与引用生命周期见 [JNI](/docs/CS/Java/JDK/Basic/JNI.md)；新代码的现代替代方案见 [FFM](/docs/CS/Java/JDK/Basic/FFM.md)。

底层支撑内容已按主题拆出，不在本页展开：

- 堆创建与 `Universe::initialize_heap` → [Heap Initialization](/docs/CS/Java/JDK/JVM/GC/HeapInitialization.md)
- TOS 缓存、`os` 抽象与 C 堆分配基类 → [RuntimeSupport](/docs/CS/Java/JDK/JVM/RuntimeSupport.md)

## JVM Implementations and Language Ecosystem

JVM 规范定义的是**类文件格式、指令集、验证规则与运行时抽象**，不是某一份实现；读源码时必须先确认自己读的是哪家虚拟机、哪个版本。常见实现与生态边界如下：

| 实现 | 定位 | 核心特征 | 读源码注意 |
| :-- | :-- | :-- | :-- |
| HotSpot（OpenJDK） | 默认参考实现 | 模板解释器 + C1/C2 分层编译，GC 齐全（Serial/Parallel/G1/ZGC/Shenandoah/Epsilon） | 本子树除特别说明外均以 HotSpot JDK 25 为准 |
| GraalVM | Oracle 高性能 JDK 发行版 | 可用 Graal 替代 C2 作为 JIT（经 JVMCI），或用 Native Image 做关闭世界（closed-world）AOT 编译 | [Graal](/docs/CS/Java/JDK/JVM/Graal.md)；Native Image 无动态类加载且需反射/资源/JNI 配置 |
| Eclipse OpenJ9 | 另一套 JVM 实现 | 共享类、专有 GC 与线程实现，强调低内存占用 | HotSpot 内部类名/路径不适用，不能混读 |
| ART（Android Runtime） | Android 运行时 | 执行 DEX 字节码，支持 AOT、JIT 与混合编译；不是 HotSpot，也不直接加载标准 `.class` | 与 JVM 共享 Java 语言语义，但类文件格式/运行时不同 |

**JVM 语言与 Java 语言解耦**：Kotlin、Scala、Groovy、Clojure 等都能编译为 `.class` 运行在 JVM 上，依赖 `invokedynamic`、`MethodHandle`、注解处理与运行时库；它们引入自己的元数据属性与标准库，排查类加载/反射/代理问题时需区分语言层与 JVM 层，参见 [ModernLanguage](/docs/CS/Java/JDK/Basic/ModernLanguage.md)。

**规范与实现的边界**：class 文件版本（major 52/55/61/65/69）、字节码语义、验证规则、`ClassLoader` 委派与异常语义由 JVMS 约束；而 GC 算法、JIT 何时编译、对象头布局、TLAB、safepoint、线程调度、元空间/代码缓存实现均属实现细节。排查问题时前者按规范推理，后者以对应版本源码为准。

## Tuning

### Cloud-Native Pressure

云原生环境把 JVM 的四个历史包袱放大了：

- **启动慢**：类加载、解释执行、C1/C2 预热都需要时间；无服务器与弹性扩缩容要求秒级启动，因此需要 CDS/动态归档/AOT 等启动加速（见 [Startup_Acceleration](/docs/CS/Java/JDK/JVM/Startup_Acceleration.md)）。
- **预热期性能低**：刚启动时解释执行 + C1 为主，峰值吞吐往往要运行数分钟才达到；把流量直接压到刚启动实例会被慢启动拖垮。
- **运行时自重**：即使只做加减法，JVM 也要携带解释器、JIT、GC 与运行时元数据；与静态编译语言相比，基础内存开销更高。
- **对象头与分配开销**：32 位 `Integer` 在 64 位压缩指针下通常占 16 字节（12 字节对象头 + 4 字节 int，对齐到 8 字节），还不算分配器、GC 与并发结构成本；该问题由紧凑对象头（JEP 519/534）缓解。

![云原生 JVM：容器约束、观测面与调优顺序](./img/jvm-container-tuning-sketch.svg)

<p style="text-align: center;">图 10. 云原生 JVM 调优地图：读法是先确认容器内存/CPU 配额与默认堆计算，再用 GC 日志、JFR、NMT 取证据，最后才调堆大小、收集器与 OOM 留证参数</p>

### Container Awareness

HotSpot 通过 `UseContainerSupport`（JDK 25 默认 `true`）读取 cgroup 的 CPU/内存限制并参与默认值计算：

- 内存：未显式设置 `-Xmx` 时，默认最大堆按物理内存或容器 `Memory.max`/`limit_in_bytes` 的 `1/4` 估算（`-XX:MaxRAMPercentage=25`，默认值）；`-Xms` 初始为 `1/64`。若容器限制 1GB，默认最大堆约 256MB，容易「看起来没超但频繁 GC」。
- CPU：容器 CPU 配额（`cpu.max` / `cpuset`）影响 `ActiveProcessorCount`，进而影响 `ParallelGCThreads`、`ConcGCThreads`、ForkJoinPool 并行度等默认值；需要显式覆盖时用 `-XX:ActiveProcessorCount=N`。
- 容器里的大坑：`-Xmx` 设得接近甚至超过容器内存限制时，堆实际使用叠加 Metaspace、直接内存、线程栈与 CodeCache 会触发 cgroup OOMKiller 直接杀进程，表现不是 Java 堆 OOM，而是退出码 137；应给堆以外部分留出余量（通常堆占容器内存 60%–75%）。

### Observability First

先测量再调参，常用命令与开关如下：

| 目的 | 命令 / 开关 |
| :-- | :-- |
| 查看最终生效的 VM flag | `java -XX:+PrintFlagsFinal -version`（可配合 `grep`）或 `jcmd <pid> VM.flags -all` |
| 查看实际堆配置与使用 | `jcmd <pid> GC.heap_info`；旧脚本里的 `jmap -heap <pid>` 已逐步被 `jcmd` 取代 |
| 持续 GC 日志 | `-Xlog:gc*,gc+phases=debug:file=/var/log/app/gc.log:time,uptime,level,tags:filecount=5,filesize=50m` |
| 运行时采样 | `-XX:StartFlightRecording=filename=app.jfr,duration=60s` 或 `jcmd <pid> JFR.start duration=60s` |
| 堆外内存追踪 | `-XX:NativeMemoryTracking=summary`，运行中 `jcmd <pid> VM.native_memory summary` |
| 元空间与类加载 | `jcmd <pid> VM.metaspace`、`jcmd <pid> VM.classloader_stats` |
| 线程栈 | `jstack <pid>` 或 `jcmd <pid> Thread.print -l` |

`-Xlog` 的统一日志语法按 `tag-set:output:decorators` 组织，例如完整的调试日志可写成：

```text
-Xlog:codecache+sweep*=trace,class+unload,class+load,os+thread,safepoint,gc*,gc+stringdedup=debug,gc+ergo=trace,gc+age=trace,gc+phases=trace,gc+humongous=trace,jit+compilation=debug:file=/path_to_logs/app.log:level,tags,time,uptime,pid:filesize=104857600,filecount=5
```

日志标签的具体含义与 dcmd 列表见 [Serviceability](/docs/CS/Java/JDK/JVM/Serviceability.md)。

### OOM and Heap Dump

生产环境建议默认开启 OOM 时自动转储，方便事后用 Eclipse MAT / JProfiler 分析：

```shell
java -XX:+HeapDumpOnOutOfMemoryError \
  -XX:HeapDumpPath=/var/log/app/heapdump.hprof \
  -jar app.jar
```

注意事项：

- `HeapDumpPath` 指向的目录必须存在且 JVM 进程有写权限，否则 OOM 时还会叠一个 `FileNotFoundException` 导致没有堆转储；容器里要挂载可写卷并预留磁盘空间。
- 写 hprof 会暂停应用并占用与堆大小相当的磁盘与 IO；长停顿可能触发健康检查失败与重启，建议按需手工 `jcmd <pid> GC.heap_dump /path/dump.hprof`。
- 容器中还需区分「Java 堆 OOM」与「容器内存超限被 Kill」：前者通常有 `OutOfMemoryError` 与 heap dump，后者只在 `dmesg`/Kubernetes event 里看到 OOMKilled，堆内一切正常。
- 常见 OOM 文案定位：`Java heap space`（堆不足/泄漏）、`Metaspace`（类加载泄漏或上限过小）、`Direct buffer memory`（直接内存/Netty 池泄漏）、`unable to create native thread`（线程数或栈空间耗尽）、`GC overhead limit exceeded`（回收效率过低）。

## LTS Differences

JVM 层跨 LTS 的差异集中在 class 文件版本、默认 GC 与默认关闭的开关、被移除的 VM flag。收集器算法与默认值细节以 [GC](/docs/CS/Java/JDK/JVM/GC/GC.md) 的 LTS 差异表为准，本表只列 JVM 主干视角的清单；JDK 25 列的 flag/行为来自 `jdk-25.0.5-ga` 源码（`runtime/globals.hpp`、`runtime/arguments.cpp`）与 [New](/docs/CS/Java/JDK/New.md)。

| LTS | class major | 默认与结构性变化 | 已移除 / 失效的开关与选项 |
| :-- | :-- | :-- | :-- |
| 8 | 52 | 永久代（PermGen）移除，改为元空间 Metaspace（JEP 122）；Server 级机器默认 GC 为 Parallel（Parallel Scavenge + Parallel Old）；分层编译 `TieredCompilation` 默认开启；压缩指针 `UseCompressedOops` / `UseCompressedClassPointers` 在堆小于 32 GB 时默认开启 | `-XX:MaxPermSize` / `-XX:PermSize` 在 JDK 8 告警忽略（support was removed in 8.0），高版本变为不识别选项（Unrecognized VM option） |
| 11 | 55 | 9 起 G1 成为默认 GC（JEP 248），单核或极小堆的受限环境仍回退 Serial（这条回退规则到 JDK 27 才被 JEP 523 废止）；9 统一日志 `-Xlog:gc*` 取代旧的 GC 打印（JEP 271）；11 起 ZGC（JEP 333）与 Epsilon（JEP 318）为实验特性 | 9 起 CMS 被弃用（JEP 291）；`-XX:+PrintGCDetails` 等旧 GC 日志开关按 JEP 271 迁移到 `-Xlog` |
| 17 | 61 | 14 移除 CMS（JEP 363）；15 ZGC、Shenandoah 由实验转产品（JEP 377 / JEP 379）；15 偏向锁废弃并默认禁用（JEP 374）；16 默认强封装 JDK 内部 API（JEP 396），17 强封装（JEP 403，`--illegal-access` 被移除） | `-XX:+UseConcMarkSweepGC` 等 CMS 相关开关在 14 起不再可用；`-XX:+UseBiasedLocking` 自 15 起废弃、默认关闭 |
| 21 | 65 | 18 彻底移除偏向锁（JDK-8256425，`UseBiasedLocking` 连 obsolete 表条目都不剩）；18–21 默认 GC 仍是 G1 + 受限环境回退规则；21 分代 ZGC（JEP 439，非分代模式在 24 移除）；21 虚拟线程（JEP 444）上线，JVM 侧引入载体线程与挂载/卸载 | 17→21 区间没有新的「必删」JVM 主开关；老文档里的偏向锁 `-XX:+UseBiasedLocking` 已失效 |
| 25 | 69 | 24 紧凑对象头实验（JEP 450）→ 25 转产品（JEP 519，但默认仍关闭，默认开启要等 27 的 JEP 534）；24 虚拟线程在 `synchronized` 内阻塞不再 pinning 载体线程（JEP 491）；24 永久禁用 Security Manager（JEP 486）；25 分代 Shenandoah 转正（JEP 521）；25 移除 32 位 x86 端口（JEP 503）；默认 GC 仍是 G1 + 受限环境回退 Serial | `UseCompressedClassPointers` 在 25 标注 deprecated（计划 26 obsolete、27 进 obsolete 表），而 `UseCompressedOops` / `UseCompressedClassPointers` 默认仍为 `true`（堆 < 32 GB）；`UseBiasedLocking`、`UseConcMarkSweepGC`、`MaxPermSize` 均已不存在 |

升级检查要点：

- **class major 是最硬的门槛**：52 / 55 / 61 / 65 / 69 向下不兼容——高版本编译的 class 不能被低版本 JVM 加载（`UnsupportedClassVersionError`），低版本升到 25 时用 `javac --release` / `jdeps` 把字节码目标统一到 25。
- **默认 GC 不能只看版本名**：9–25 都是「G1 默认 + 受限环境回退 Serial」；容器里只分到 1 核或堆很小的时候，实际默认可能不是 G1，用 `-Xlog:gc*` 或 `jcmd <pid> GC.heap_info` 确认实际收集器，别按「9 以后就是 G1」直接推理。
- **老调优脚本里的已删开关**：`-XX:MaxPermSize`（8 移除）、`-XX:+UseConcMarkSweepGC`（14 移除）、`-XX:+UseBiasedLocking`（18 移除）会在启动时告警或报错；25 的 `UseCompressedClassPointers` 还能用但已带弃用告警，26 起不要再依赖。
- **25 的新默认行为要回归**：紧凑对象头默认关闭，开了 `-XX:+UseCompactObjectHeaders` 才生效（且堆超上限、与 `-UseObjectMonitorTable` 不兼容等代价见 [Object Header](/docs/CS/Java/JDK/JVM/Object_Header.md)）；24 起 `synchronized` 不再 pinning 载体线程，旧版为规避 pinning 改写的 `ReentrantLock` 代码可以按需评估回退。

## This Directory Navigation

JVM 笔记沿「类加载 → 运行时数据区 → 执行引擎 → 对象分配 → 运行时支撑 → 垃圾回收」展开，本子树页面已按 **`jdk-25.0.5-ga`** 回核过一轮（清单与剩余 P2 项见 [Known Drift](/docs/CS/Java/JDK/JDK.md?id=known-drift-and-follow-up)）：

- 类加载与元数据：[ClassFile](/docs/CS/Java/JDK/JVM/ClassFile.md)（class 文件格式、常量池与属性表全集）、[ClassLoader](/docs/CS/Java/JDK/JVM/ClassLoader.md)、[Method](/docs/CS/Java/JDK/JVM/Method.md)、[Oop-Klass](/docs/CS/Java/JDK/JVM/Oop-Klass.md)（oop / klass 二分）、[Metaspace](/docs/CS/Java/JDK/JVM/Metaspace.md)（弹性 Metaspace 的 chunk 树）、[SymbolTable](/docs/CS/Java/JDK/JVM/SymbolTable.md)（interned 符号与 StringTable 的分界）
- 对象与栈的内存布局：[Runtime Data Area](/docs/CS/Java/JDK/JVM/Runtime_Data_Area.md)、[Object_Header](/docs/CS/Java/JDK/JVM/Object_Header.md)（`markWord` 位布局、压缩指针与 JEP 534 紧凑对象头）、[Stack](/docs/CS/Java/JDK/JVM/Stack.md)（线程栈这块内存本身）、[frame](/docs/CS/Java/JDK/JVM/frame.md)（如何解读其中一段）、[TLAB](/docs/CS/Java/JDK/JVM/TLAB.md)（分配 fast path，写下去的第一个字就是对象头）
- 执行引擎与编译：[ExecutionEngine](/docs/CS/Java/JDK/JVM/ExecutionEngine.md)（入口分派与四条执行路径的导览）、[ClassFile](/docs/CS/Java/JDK/JVM/ClassFile.md)（class 文件格式）、[MethodHandle](/docs/CS/Java/JDK/Basic/MethodHandle.md)（`invokedynamic` 的目标抽象）、[interpreter](/docs/CS/Java/JDK/JVM/interpreter.md)（模板解释器）、[c1](/docs/CS/Java/JDK/JVM/c1.md)、[c2](/docs/CS/Java/JDK/JVM/c2.md)（server 层优化编译器：Ideal 图、各优化阶段与 Chaitin-Briggs 寄存器分配的完整管线）、[JIT](/docs/CS/Java/JDK/JVM/JIT.md)（分层编译）、[Deoptimization](/docs/CS/Java/JDK/JVM/Deoptimization.md)（推测破产时把编译帧退回解释帧）、[CodeCache](/docs/CS/Java/JDK/JVM/CodeCache.md)、[Javac](/docs/CS/Java/JDK/JVM/Javac.md)
- 线程、锁与内存模型：[Thread](/docs/CS/Java/JDK/JVM/Thread.md)、[Safepoint](/docs/CS/Java/JDK/JVM/Safepoint.md)、[JMM](/docs/CS/Java/JDK/Concurrency/JMM.md)、[volatile](/docs/CS/Java/JDK/Concurrency/volatile.md)、[synchronized](/docs/CS/Java/JDK/Concurrency/synchronized.md)、[AQS](/docs/CS/Java/JDK/Concurrency/AQS.md)；运行时支撑见 [Handles](/docs/CS/Java/JDK/JVM/Handles.md)（GC 会移动对象，所以热路径上拿的是句柄而非裸 `oop`；含 JNI 引用表的内部实现）、[JavaCall](/docs/CS/Java/JDK/JVM/JavaCall.md)、[RuntimeSupport](/docs/CS/Java/JDK/JVM/RuntimeSupport.md)、[Heap Initialization](/docs/CS/Java/JDK/JVM/GC/HeapInitialization.md)
- 虚拟线程的机制层：[Loom](/docs/CS/Java/JDK/Loom.md) 是枢纽；[Continuation](/docs/CS/Java/JDK/JVM/Continuation.md)（一次性续延：三个对象、两段汇编桩、freeze / thaw 快慢路径与抢占）、[StackChunk](/docs/CS/Java/JDK/JVM/StackChunk.md)（堆上栈段：字段与字尺、帧读取器、flags 与 GC 协议）
- native 互操作实现层：[FFM 实现层](/docs/CS/Java/JDK/JVM/FFM.md)（`Linker` 入口校验 → `CallArranger` 的 `CallingSequence` / `Binding` 配方 → `DowncallLinker` / `UpcallLinker` → HotSpot `nep_invoker_blob` 与 `upcall_stub` 的生成、线程状态切换和 `critical` 的真实代价）
- 生命周期与启动加速：[start](/docs/CS/Java/JDK/JVM/start.md)（构建与 `create_vm`）、[Startup_Acceleration](/docs/CS/Java/JDK/JVM/Startup_Acceleration.md)（CDS / 动态归档 / AOT class linking / AOT method / final image）、[destroy](/docs/CS/Java/JDK/JVM/destroy.md)（有序、`halt` 与崩溃三条终止路径）
- 可观测性与性能：[Serviceability](/docs/CS/Java/JDK/JVM/Serviceability.md)（统一日志、NMT、dcmd 与 attach 这套底座）、[JVMTI](/docs/CS/Java/JDK/JVM/JVMTI.md)（agent 接口本体：环境、能力集、事件控制器与虚拟线程支撑）、[JMH](/docs/CS/Java/JDK/JVM/JMH.md)、[Graal](/docs/CS/Java/JDK/JVM/Graal.md)
- 垃圾回收：[GC](/docs/CS/Java/JDK/JVM/GC/GC.md) 及其收集器分页，其中 [CardTable](/docs/CS/Java/JDK/JVM/GC/CardTable.md) 是跨代引用粗筛的通用机制（G1 的 RSet 与它的分工见该页）

## Links

- [JDK](/docs/CS/Java/JDK/JDK.md)
- [GC](/docs/CS/Java/JDK/JVM/GC/GC.md)
- [ExecutionEngine](/docs/CS/Java/JDK/JVM/ExecutionEngine.md)
- [RuntimeSupport](/docs/CS/Java/JDK/JVM/RuntimeSupport.md)
- [Heap Initialization](/docs/CS/Java/JDK/JVM/GC/HeapInitialization.md)
- [ClassLoader](/docs/CS/Java/JDK/JVM/ClassLoader.md)

## References

1. [The Java Virtual Machine Specification, Java SE 25 Edition](https://docs.oracle.com/javase/specs/jvms/se25/html/)
2. [OpenJDK 25: templateTable_x86.cpp](https://github.com/openjdk/jdk/blob/jdk-25.0.5-ga/src/hotspot/cpu/x86/templateTable_x86.cpp)
3. [OpenJDK 25: interpreterRuntime.cpp](https://github.com/openjdk/jdk/blob/jdk-25.0.5-ga/src/hotspot/share/interpreter/interpreterRuntime.cpp)
4. [OpenJDK 25: instanceKlass.cpp](https://github.com/openjdk/jdk/blob/jdk-25.0.5-ga/src/hotspot/share/oops/instanceKlass.cpp)
5. [OpenJDK 25: memAllocator.cpp](https://github.com/openjdk/jdk/blob/jdk-25.0.5-ga/src/hotspot/share/gc/shared/memAllocator.cpp)
6. [OpenJDK 25: collectedHeap.inline.hpp](https://github.com/openjdk/jdk/blob/jdk-25.0.5-ga/src/hotspot/share/gc/shared/collectedHeap.inline.hpp)
7. [OpenJDK 25: g1CollectedHeap.cpp](https://github.com/openjdk/jdk/blob/jdk-25.0.5-ga/src/hotspot/share/gc/g1/g1CollectedHeap.cpp)
8. [HotSpot Glossary of Terms](https://openjdk.org/groups/hotspot/docs/HotSpotGlossary.html)
9. [JEP 454: Foreign Function & Memory API](https://openjdk.org/jeps/454)
10. [深入理解 Java 虚拟机（第3版）- 周志明](https://book.douban.com/subject/34907497/)
11. [深入解析 Java 虚拟机 HotSpot](https://book.douban.com/subject/30335188/)
12. [深入探索 JVM 垃圾回收](https://book.douban.com/subject/35727672/)
