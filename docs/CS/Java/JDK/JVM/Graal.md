## Introduction

GraalVM 是以 JVM 为基础、以 Graal 编译器为核心、支持多语言与多种执行模式的技术栈。它不只是「比 C2 更快的 JIT」：同一套 Graal 编译器同时服务于三条路线——经 JVMCI 接入 HotSpot 的 JIT、运行 Truffle 语言实现的部分求值、以及 Native Image 的闭世界 AOT 编译。

理解 GraalVM 的关键是把它拆成三层：

- **宿主运行时**：HotSpot 解释器、C1、C2、JVMCI 接口、CodeCache 与反优化机制
- **编译器**：Graal 用 Java 实现，经 JVMCI 读写宿主元数据并输出机器码；可运行在 JVM 上，也可 AOT 成 `libgraal` 原生库
- **消费方**：JIT 模式替换 C2；Truffle 用 Graal 特化 AST 解释器；Native Image 在构建期把整程序编译成可执行文件

图 1 给出三者的关系与各自位置。

![graalvm-stack](./img/graalvm-stack-sketch.svg)

图 1. GraalVM 分层：读法是从左侧 HotSpot 的 L4 插槽经 JVMCI 进入 Graal 编译器，再看 Truffle 与 Native Image 如何复用同一编译器。

## Version Baseline

> [!WARNING]
> **GraalVM 与 Oracle JDK 是两条独立发布线，不要按 JDK 版本推断 GraalVM 版本。**
>
> - 主线是 **GraalVM for JDK 25**（25.0.x 为 LTS 线，25.1+ 走月度创新节奏，季度 CPU 穿插其中）。它与 JDK 25 不是同一回事：JDK 25 是 LTS 基线，GraalVM 25 是 Oracle 的独立产品线。
> - JDK 21 / 17 是较老的 LTS 线，21.x 与 17.x 仍在维护。
> - GraalVM for JDK 24 是最后一版以「Oracle Java SE 产品的一部分」身份获得许可与支持的版本；此后 GraalVM 脱离 Java SE 发布列车。
> - macOS x64（Intel Mac）支持已终止：GraalVM 25 只支持 Linux/Windows x64 与 Linux/macOS AArch64。
> - 授权统一到 **GFTC（GraalVM Free Terms and Conditions）**，可用于生产；旧的 Community Edition / Enterprise Edition 购买方案已不存在。

HotSpot 侧的 JVMCI 接口以 **JDK 25 LTS**（`jdk-25.0.5-ga`）源码口径为准；Graal 编译器本身的实现不在 OpenJDK 仓库内，具体优化细节以 GraalVM 对应版本源码为准。

## JVMCI: Exposing the Compiler Interface

[JEP 243](https://openjdk.org/jeps/243)（JDK 9）引入 **JVM Compiler Interface（JVMCI）**，把 HotSpot 的编译器从内部私有实现变成可替换插件；[JEP 317](https://openjdk.org/jeps/317)（JDK 10）让 Graal 作为实验性 JIT 编译器进入 JDK。JDK 25 中相关实现位于 `src/hotspot/share/jvmci/`：

| 组件 | 职责 |
| --- | --- |
| `jdk.internal.vm.ci` 模块 | 定义 `CompilerToVM`、`HotSpotJVMCIRuntime`、`HotSpotCodeCacheProvider` 等 Java 侧接口 |
| `JVMCICompiler` | HotSpot 侧的编译器代理，把 L4 编译请求转给 Java 世界的 Graal |
| `JVMCIRuntime` | JVMCI 运行时，管理 Java 编译线程、编译队列与编译环境 |
| `CodeInstaller` | 把 Graal 产出的代码、OopMap、异常表等安装成 HotSpot 的 `nmethod` |

启用方式：

```shell
# GraalVM 发行版内置 Graal；标准 OpenJDK 需额外的 jvmci 组件
java -XX:+UnlockExperimentalVMOptions -XX:+UseJVMCICompiler ...
```

在 JDK 25 中还需要同时满足 `EnableJVMCI` 与 `UseJVMCICompiler`。`JVMCICompiler::initialize` 的条件就是三者同时成立：

```cpp
void JVMCICompiler::initialize() {
  assert(!CompilerConfig::is_c1_or_interpreter_only_no_jvmci(), "JVMCI is launched, it's not c1/interpreter only mode");
  if (!UseCompiler || !EnableJVMCI || !UseJVMCICompiler || !should_perform_init()) {
    return;
  }
  compiler_stubs_init(true /* in_compiler_thread */); // generate compiler's intrinsics stubs
  set_state(initialized);
}
```

### Bootstrapping

JVMCI 编译器本身也是 Java 代码，需要先被编译才能编译别人。`JVMCICompiler::bootstrap` 的做法是：

1. 把 `Object` 类的一部分非 native、非构造器方法以 `CompLevel_full_optimization` 塞进 L4 队列
2. 等待队列清空，由解释器/C1 先跑出 JVMCI 自身所需的代码
3. 完成后标记 `_bootstrapping = false`

在这期间 `force_comp_at_level_simple` 对 JVMCI 相关模块的处理会影响「是否强制用 C1 编 JVMCI 自身」；`UseJVMCINativeLibrary` 打开时（使用 AOT 编译的 `libgraal`），JVMCI 编译器不需要再被 JIT 编译，启动路径更短。

JIT 模式并没有取代解释器与 C1：冷方法、启动阶段仍由 L0/L1/L3 处理，JVMCI 编译器只占据 L4 插槽。分层策略、队列与阈值见 [JIT](/docs/CS/Java/JDK/JVM/JIT.md)。

## How Graal Compiles

Graal 编译器把字节码转成 **Sea-of-Nodes** 的 IR（节点图而非基本块列表），主要阶段：

1. **解析与建图**：内联字节码，建立控制流、数据流、内存依赖与异常边
2. **高阶优化**：
   - 方法内联、去虚拟化（基于类型 profile 把虚调用改成直接调用或内联）
   - 逃逸分析与部分逃逸分析（Partial Escape Analysis）：只在部分路径逃逸的对象可延迟分配
   - 循环变换、向量化、常量折叠、全局值编号
3. **低阶优化与代码生成**：指令选择、投机 guard 插入、调度、寄存器分配、汇编输出
4. **安装**：通过 JVMCI 的 `CodeInstaller` 把代码、栈映射、异常处理表写回 HotSpot，生成 `nmethod`

与 C2 的对比不是「Graal 一定更快」：两者优化能力都很深，差异在工程取舍。Graal 用 Java 编写、迭代与扩展更灵活，Truffle 又能直接复用其 IR；C2 与 HotSpot 集成更紧、长期稳定运行的表现成熟。是否启用应以实际 workload 的启动与峰值测试为准。

## Truffle: Language Implementation Framework

Truffle 让语言实现者只写一个自优化 AST 解释器，再由 Graal 把解释器针对具体程序「部分求值」成机器码：

- 节点用 `@NodeChild` / `@Specialization` 声明多种类型特化
- 运行时观测到实际类型后，节点自改写为专用版本；遇到新类型再新增或回退
- 热点节点被 Graal 部分求值时，解释器自身的分派、虚调用、节点对象分配被常量折叠与内联消去，留下接近手写编译器的代码

典型语言实现：GraalJS、GraalPy、TruffleRuby。它们与 JVM 上的 Java 代码共存于同一进程，可经 Truffle Interop 互操作。相比自己写编译器或字节码生成器，Truffle 用运行时 JIT 的代价换开发复杂度，适合动态语言与需要热特化的场景。

## Native Image: Closed-World AOT

Native Image 在构建期把应用连同依赖库编译成独立可执行文件，核心前提是 **closed-world assumption**：构建期必须能确定所有可能被执行的代码。

流程大致是：

1. **Points-to 可达性分析**：从入口方法出发，找出所有可达类与方法
2. **初始化类**：按配置决定哪些类在构建期初始化，哪些延迟到运行时
3. **整程序编译**：用 Graal 直接生成目标平台代码与镜像堆
4. **输出可执行文件**：包含代码、静态数据、运行时支持（Substrate VM）

闭世界假设的代价是动态特性需要显式声明：

| 动态特性 | 需要的配置 |
| --- | --- |
| 反射 | `reflect-config.json` 或运行时注册 |
| 动态代理 | `proxy-config.json` |
| JNI | `jni-config.json` |
| 资源 | `resource-config.json` |
| `ServiceLoader` | `services` 配置或自动分析 |

框架如 [Quarkus](/docs/CS/Java/Quarkus/NativeImage.md)、Micronaut、Spring AOT 会把这些配置自动化；没有框架支持时，维护反射配置是主要工程成本。

## When to Use GraalVM

| 场景 | 建议 |
| --- | --- |
| 短生命周期进程（Serverless、CLI、快速扩容容器） | 优先评估 Native Image：启动时间与内存占用直接决定成本 |
| 长时间运行、追求峰值吞吐 | 先测 C2 与 Graal JIT 的实际差异，不预设 Graal 更快 |
| 多语言嵌入同一进程 | Truffle 语言（JS/Python/Ruby）是 GraalVM 的独特能力 |
| 重度反射/动态代理且不想维护配置 | 慎用 Native Image；JIT 模式不受闭世界限制 |
| Intel Mac 构建 | GraalVM 25 已不支持，需 Apple Silicon 或 Linux/Windows runner |

## Links

- [JIT](/docs/CS/Java/JDK/JVM/JIT.md)
- [c2](/docs/CS/Java/JDK/JVM/c2.md)
- [interpreter](/docs/CS/Java/JDK/JVM/interpreter.md)
- [ExecutionEngine](/docs/CS/Java/JDK/JVM/ExecutionEngine.md)
- [ClassFile](/docs/CS/Java/JDK/JVM/ClassFile.md)
- [JMH](/docs/CS/Java/JDK/JVM/JMH.md)

## References

1. [JEP 243: Java-Level JVM Compiler Interface](https://openjdk.org/jeps/243)
2. [JEP 317: Experimental Java-Based JIT Compiler](https://openjdk.org/jeps/317)
3. [Understanding How Graal Works - a Java JIT Compiler Written in Java](https://chrisseaton.com/truffleruby/jokerconf17/)
4. [Oracle GraalVM 下载页](https://www.oracle.com/downloads/graalvm-downloads.html)
5. [endoflife.date — Oracle GraalVM 支持周期](https://endoflife.date/oracle-graalvm)
6. [OpenJDK source: jvmciCompiler.cpp](https://github.com/openjdk/jdk/blob/jdk-25.0.5-ga/src/hotspot/share/jvmci/jvmciCompiler.cpp)