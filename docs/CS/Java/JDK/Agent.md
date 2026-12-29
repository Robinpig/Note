## Introduction

Java Agent（Java 代理）是 JDK 1.5 引入、位于 `java.lang.instrument` 包下的字节码增强机制。它在 **JVM 启动前（`premain`）或启动后（`agentmain`）** 介入类加载/重定义过程，修改方法字节码——类似于 AOP，但发生在 JVM 层面、对应用代码完全无侵入。

一个 Agent 本质上是一个符合约定结构的 **jar 包**：包含 `premain`/`agentmain` 入口方法、一个 manifest 描述符，以及（通常）实现 `ClassFileTransformer` 的字节码转换器。运行时由 `Instrumentation` 实例驱动（详见 [Instrumentation](/docs/CS/Java/JDK/Basic/Instrumentation.md)）。

## Lifecycle

Agent 有两条加载时机，对应两套入口方法：

| 加载时机 | 入口方法 | 触发方式 | 约束 |
| --- | --- | --- | --- |
| **静态**（JVM 启动早期，`main` 之前） | `public static void premain(String args, Instrumentation inst)` | 命令行 `-javaagent:/path/to/agent.jar` | 启动即加载，可截获所有后续类加载 |
| **动态**（运行中 JVM） | `public static void agentmain(String args, Instrumentation inst)` | 通过 **Attach API** 向目标 JVM 注入 | 目标 JVM 需开启 `com.sun.management` 且支持 attach |

> `premain`/`agentmain` 的 **单参数重载**（`(String)`）也存在：当 manifest 未声明对应双参方法时 JVM 会回退调用单参版本。`premain` 必须在 `main` 之前返回，否则应用不会启动；`agentmain` 在 attach 线程中执行，失败仅记录异常、不影响目标 JVM。

同一个 agent jar **可以同时实现 `premain` 与 `agentmain`**（双入口），从而既支持启动加载也支持运行时注入。

## How The Agent Gets Loaded

`premain` / `agentmain` 不是由启动器直接反射调用的。两路都先进 `libinstrument` 的 `JPLISAgent`，再由它把控制权交给 Java 侧：

| 环节 | 启动期（`-javaagent`） | 运行期（Attach） |
| :-- | :-- | :-- |
| 本地入口 | `Agent_OnLoad`，阶段为 `JVMTI_PHASE_ONLOAD` | `Agent_OnAttach`，阶段为 `JVMTI_PHASE_LIVE` |
| 建 JVMTI 环境 | `createNewJPLISAgent` → `GetEnv` | 同左，但不再注册 `VMInit` |
| Java 实例创建时机 | `VMInit` 回调里的 `processJavaStart` | `Agent_OnAttach` 里直接创建 |
| 回调换装 | `setLivePhaseEventHandlers` 把 `VMInit` 换成 `ClassFileLoadHook` | 同样换装，只是本来就没有 `VMInit` |
| jar 的位置 | system class path（`Boot-Class-Path` 另外进 boot 层） | system class path |
| 入口方法 | `premain`，在 `main` 之前返回 | `agentmain`，在 attach 线程里执行 |

两条路都有一个「先注册、后启用」的细节：`ClassFileLoadHook` 在入口方法执行前就装好回调，但只有第一次 `addTransformer` 才真正打开事件。所以没注册转换器的 agent 对类加载没有额外开销。

动态挂载还有一道闸门，写在 `invoke_Agent_OnAttach` 里：

```cpp
  if (!EnableDynamicAgentLoading) {
    st->print_cr("Dynamic agent loading is not enabled. "
                 "Use -XX:+EnableDynamicAgentLoading to launch target VM.");
    return false;
  }
```

JDK 25 中该开关默认仍为 `true`，但只要命令行没显式写过，加载后就会打印「未来版本将默认禁止」的警告。生产环境依赖 attach 时，显式加 `-XX:+EnableDynamicAgentLoading` 既消警告也把行为钉死。失败时三个返回码分别对应「jar 或 manifest 有问题」「无法加入 class path」「入口方法调用失败」，在宿主侧表现为 `AgentLoadException` 的三条不同文案。

## Manifest Attributes

Agent jar 的 `META-INF/MANIFEST.MF` 通过以下属性声明行为（`Instrumentation.md` 已逐条对应到 `Instrumentation` API）：

| 属性 | 含义 |
| --- | --- |
| `Premain-Class` | 含 `premain` 的类；声明了才可被 `-javaagent` 加载 |
| `Agent-Class` | 含 `agentmain` 的类；声明了才可被 Attach 注入 |
| `Can-Redefine-Classes` | 是否允许 `Instrumentation.redefineClasses`（默认 `false`） |
| `Can-Retransform-Classes` | 是否允许 `Instrumentation.retransformClasses`（默认 `false`） |
| `Can-Set-Native-Method-Prefix` | 是否允许 `setNativeMethodPrefix`（默认 `false`） |
| `Boot-Class-Path` | 追加到 Bootstrap 类加载器搜索路径的 jar/目录，用于增强 JDK 核心类 |
| `Launcher-AllPermissions` *(已废弃)* | 旧版授予 AllPermission，模块化后由 `--add-opens` 取代 |

> 增强 JDK 内部类（如 `java.lang.String`）必须 `Boot-Class-Path` + 对应 `--add-opens`，否则受 [module](/docs/CS/Java/JDK/Basic/module.md) 强封装拦截。

## Bytecode Modification Chain

```text
-javaagent / Attach
      │
      ▼
premain / agentmain(String, Instrumentation)
      │  inst.addTransformer(transformer, canRetransform)
      ▼
ClassFileTransformer.transform(...)  ← 每次类加载 / retransform 回调
      │  返回修改后的 byte[]（或 null 表示不修改）
      ▼
JVM 定义增强后的类
```

转换器通常会借助 **[ASM](/docs/CS/Java/JDK/ASM.md)**（或 Byte Buddy、Javassist）解析并改写 class 文件。基于这套链路，应用生态得以在不改业务源码的前提下注入监控、诊断与逻辑。

## Use Cases

| 场景 | 典型代表 | 说明 |
| --- | --- | --- |
| APM / 链路追踪 | SkyWalking、Pinpoint、Elastic APM | 在方法出入口插桩采集耗时与调用链 |
| 诊断 / 运行时观测 | **Arthas**、btrace | attach 后动态增强，打印参数、调用栈 |
| 字节码增强框架 | Byte Buddy、CGLIB、PowerMock | 运行时代理/子类化/Mock |
| 热更新 | JRebel、Spring Loaded | `redefineClasses` 替换方法体 |
| 安全 / 防护 | RASP | 在危险 API 前插入校验逻辑 |

## Relationship with Instrumentation

这条链分三层，相邻两层之间只隔一次函数调用：

| 层 | 承载页 | 回答的问题 |
| :-- | :-- | :-- |
| Agent | 本篇 | 怎么打包、怎么被装进来、入口方法何时执行 |
| Instrumentation | [Instrumentation](/docs/CS/Java/JDK/Basic/Instrumentation.md) | 装进来之后能做什么：转换器表、重定义/重转换、类路径增强 |
| JVMTI | [JVMTI](/docs/CS/Java/JDK/JVM/JVMTI.md) | 底下靠什么：环境、能力集、事件控制器 |

本篇聚焦第一层。`Instrumentation` 的 API 细节、JVM TI 对重定义的硬限制、模块化下的改写约束，都在第二层那一页；第三层则是这本笔记里 `JVM/` 下的独立分册，因为它的消费方远不止 agent。

## Links

- [JDK](/docs/CS/Java/JDK/JDK.md)
- [ASM](/docs/CS/Java/JDK/ASM.md)
- [Instrumentation](/docs/CS/Java/JDK/Basic/Instrumentation.md)
- [JVMTI](/docs/CS/Java/JDK/JVM/JVMTI.md)
- [Java Agent 示例](/docs/CS/Java/JDK/Extension/AgentDemoExample.md)
- [Project Loom](/docs/CS/Java/JDK/Loom.md)
- [Serviceability](/docs/CS/Java/JDK/JVM/Serviceability.md)

## References

1. [JEP 159: Enhanced Class Redefinition](https://openjdk.org/jeps/159)
2. [Package java.lang.instrument](https://docs.oracle.com/en/java/javase/25/docs/api/java.instrument/java/lang/instrument/package-summary.html)
3. [The Attach API (com.sun.tools.attach)](https://docs.oracle.com/en/java/javase/25/docs/api/jdk.attach/com/sun/tools/attach/package-summary.html)
4. [JEP 451: Prepare to Disallow the Dynamic Loading of Agents](https://openjdk.org/jeps/451)
