## Introduction

OpenJDK 自 JDK 9 起固定 **6 个月一个特性版本**的发布节奏（3 月 / 9 月），并以约两年为间隔从特性版本中选出 **LTS（Long-Term Support）**：8 → 11 → 17 → 21 → 25。跨 LTS 升级是周期性工程，难点不在于「升一个大版本」，而在于一次跨过多个特性版本后，被悄悄改掉的默认行为、被禁用的旧开关与被强封装的内部 API。

本页按升级路径组织：先判断这次跳变会踩哪些雷，再按目标版本走检查清单、命令与回退流程。逐版本 JEP 细节见 [New](/docs/CS/Java/JDK/New.md)，各模块的版本差异见对应子树枢纽的 `LTS Differences`（[Basic](/docs/CS/Java/JDK/Basic/Basic.md)、[Collection](/docs/CS/Java/JDK/Collection/Collection.md)、[Concurrency](/docs/CS/Java/JDK/Concurrency/Concurrency.md)、[IO](/docs/CS/Java/JDK/IO/IO.md)、[JVM](/docs/CS/Java/JDK/JVM/JVM.md)、[GC](/docs/CS/Java/JDK/JVM/GC/GC.md)）。

## Upgrade Ladder

| 跳变 | 跨度 | 主要风险 | 必查主题 |
| :-- | :-- | :-- | :-- |
| 8 → 11 | 3 个特性版 | 移除的 Java EE / CORBA 模块、内部 API 依赖、GC 切换 | 模块缺包、`--add-opens`、G1 默认、Compact Strings |
| 11 → 17 | 6 个特性版 | 强封装彻底生效、CMS / Nashorn 移除、`--illegal-access` 消失 | `--add-opens`、GC 选项、废弃 API 清理 |
| 17 → 21 | 4 个特性版 | 虚拟线程引入、动态加载 agent 告警、ZGC 分代 | agent 启动方式、并发模型改造、ZGC 选项 |
| 21 → 25 | 4 个特性版 | SecurityManager 永久禁用、Unsafe 内存方法告警、32 位 x86 移除 | `Unsafe` / JNI 迁移、`--enable-native-access`、紧凑对象头 |
| 8 → 25（直达） | 12+ 个特性版 | 以上全部叠加，且跳过了所有中间类的行为变更 | 不建议一步到位；至少按 8 → 11 → 17 → 21 → 25 分阶段 |

## What to Check

| 关注点 | 典型风险 | 对应 JDK 变化 |
| :-- | :-- | :-- |
| 移除 / 废弃 API | 编译失败或运行时 `NoSuchMethodError` | 9 起每个特性版都会移除旧 API；如 `finalize` 在 18 被弃用（JEP 421）、Applet API 在 17 弃用（JEP 398） |
| 移除的模块 | `NoClassDefFoundError`、`ClassNotFoundException` | 9–11 移除 Java EE / CORBA 模块（JEP 320），`java.xml.bind`、`javax.annotation` 等需要自带依赖或用 Jakarta 坐标 |
| 模块强封装 | 反射访问 JDK 内部包抛 `InaccessibleObjectException` | 16 默认拒绝非法访问（JEP 396），17 移除 `--illegal-access`（JEP 403），内部包只能逐项 `--add-opens` / `--add-exports` |
| class 文件版本 | 旧工具（ASM、旧编译器、旧字节码库）读不懂新 major version | 每个特性版 major version +1：52 / 55 / 61 / 65 / 69（8 / 11 / 17 / 21 / 25） |
| GC 默认与参数 | 默认收集器或已移除开关启动失败 | 9 起默认 G1（受限环境回落 Serial）；CMS 9 弃用、14 移除（JEP 363）；ZGC 11 实验、15 产品、21 分代（JEP 439）、23 默认分代（JEP 474）、24 移除分代以外模式；Shenandoah 15 产品、24 分代实验、25 转正 |
| 默认行为变化 | 看似无害的语义漂移 | 18 默认字符集改为 UTF-8（JEP 400）；9 Compact Strings（JEP 254）与字符串拼接 `invokedynamic`（JEP 280）；17 上下文反序列化过滤（JEP 415）；随机数算法（JEP 356） |
| 安全 / 加密 | 算法、协议或安全管理器被禁用 | TLS 1.3（11，JEP 332）；SecurityManager 17 弃用（JEP 411）、24 永久禁用（JEP 486）；25 PEM 编码预览（JEP 470）与 KDF API（JEP 510） |
| 原生边界 | JNI / `sun.misc.Unsafe` 访问受限或告警 | FFM 22 终版（JEP 454）取代大部分 JNI；24 JNI 受限告警（JEP 472）；`Unsafe` 内存访问方法 23 弃用（JEP 471）、24 默认告警（JEP 498） |
| 平台支持 | 硬件架构被砍 | 32 位 x86 在 25 移除（JEP 503） |
| 第三方兼容性 | 依赖库不支持新字节码或新 JDK API | 框架 / 构建插件 / 字节码库需要与目标 JDK 匹配，见下方 Compatibility Matrix |

## 8 → 11 Checklist

1. **清点移除的 Java EE / CORBA 模块（JEP 320）**：8 自带的 `java.xml.bind`（JAXB）、`java.xml.ws`（JAX-WS）、`javax.annotation`、`javax.activation`、`java.corba` 等不再随 JDK 发布。用 `jdeps --jdk-internals` 或编译错误定位，引入对应的独立依赖（如 `jakarta.xml.bind` / `jakarta.annotation`），并确认包名迁移是 `javax.*` 还是 `jakarta.*`。
2. **内部 API 依赖普查**：`jdeps --jdk-internals` 列出 `sun.*` / `jdk.internal.*` 引用；8 → 11 阶段部分非法访问仍可通过 `--illegal-access=permit` 临时放行（9–15 默认 permit），但这只是缓冲，必须在 11 → 17 前改成 `--add-opens` 或正式 API。
3. **GC 选项重审**：9 起 G1 为默认收集器（单 CPU 或物理内存 < 1792 MB 时仍回落 Serial）；如果生产显式使用 `-XX:+UseConcMarkSweepGC`，CMS 在 11 还可运行但已弃用（JEP 291），后续到 17 会直接启动失败，应在本阶段规划迁移到 G1 / ZGC / Parallel。
4. **字符串与字符集边界**：Compact Strings 后 `String` 内部由 `char[]` 变为 `byte[] + coder`（Latin-1 单字节），反射读 `String.value` 的旧代码会拿到 `byte[]`；`+` 拼接改走 `invokedynamic` 的 `StringConcatFactory`，依赖 `StringBuilder` 优化假设的代码需回归。
5. **被弃用的附属模块**：Nashorn 在 11 弃用（JEP 335），15 移除（JEP 372）；11 上还可运行，但新代码应规划迁移到 GraalJS 或其他引擎。
6. **编译器与构建**：用 `javac --release 11` 编译（而不是只切 `JAVA_HOME`），防止误用 11 之后才有的 API；确认构建插件（Maven Compiler Plugin / Gradle toolchain）识别 11。

```shell
# 依赖与内部 API 扫描
jdeps --jdk-internals --multi-release 11 app.jar
jdeps --multi-release 11 --print-module-deps app.jar
# 废弃 API 扫描与编译期提示
jdeprscan --release 11 app.jar
javac --release 11 -Xlint:deprecation,removal -d out $(find src -name '*.java')
# 运行时确认实际生效的 GC 与参数
java -XX:+PrintFlagsFinal -version | grep -E "UseG1GC|UseConcMarkSweepGC|MaxHeapSize"
```

## 11 → 17 Checklist

1. **强封装彻底落地（JEP 403）**：`--illegal-access` 在 16 默认拒绝非法访问（JEP 396），17 直接移除该选项。所有对 `jdk.internal.*` / `sun.*` 的反射、`Unsafe` 之外的非公开访问，要么改公开 API，要么精确增加 `--add-opens <module>/<package>=<target-module>` / `--add-exports`；不要无脑 `--add-opens java.base/java.lang=ALL-UNNAMED`，应逐项收敛。
2. **移除的收集器与引擎**：CMS 14 移除（JEP 363），`-XX:+UseConcMarkSweepGC` 在 17 直接报错；Nashorn 15 移除（JEP 372），`javax.script` 调用 Nashorn 的代码需要替换引擎。
3. **`SecurityManager` 退场路径**：17 弃用 `SecurityManager`（JEP 411），旧应用若依赖 `-Djava.security.manager` 或 `System.setSecurityManager`，应转向前置网关 / 模块强封装 / 最小权限运行；24 起其被永久禁用（JEP 486）。
4. **语言特性升级带来的字节码与 API**：14 Switch Expressions 终版（JEP 361）、15 Text Blocks 终版（JEP 378）、16 Records（JEP 395）与 `instanceof` 模式匹配（JEP 394）、17 Sealed Classes（JEP 409）；同时检查 ASM / 字节码增强库对 class major 61 的支持。
5. **库与默认行为**：17 新增 `HexFormat` 与 `RandomGenerator` 接口族（JEP 356）；反序列化过滤可由 `jdk.serialFilterFactory` 按上下文动态选择（JEP 415）；依赖旧默认随机算法的测试要重新核对。
6. **移除的旧工具入口**：不再使用 `javah`（10 移除，JEP 313，改用 `javac -h`）、`pack200` 相关工具已移除（14，JEP 367）；构建脚本里残留的调用需要清理。

## 17 → 21 Checklist

1. **虚拟线程（21，JEP 444）按场景引入**：先用基准测试确认瓶颈在 I/O 等待而不是 CPU，再采用「一请求一虚拟线程」；21 上 `synchronized` 内阻塞仍会 pinning carrier（24 的 JEP 491 才修复），在 21 上不要盲目把 `ReentrantLock` 全部换回 `synchronized`，也不要让虚拟线程长跑 CPU 密集计算。
2. **动态加载 agent 告警（21，JEP 451）**：21 起在运行时动态加载 agent 会告警；需要显式 `-XX:+EnableDynamicAgentLoading` 才不告警（并计划在后续版本收紧）。排查 APM / 字节码增强 agent 的启动方式：优先 `-javaagent` 静态加载。
3. **Sequenced Collections（21，JEP 431）与语言特性**：`SequencedCollection` / `SequencedSet` / `SequencedMap` 在 21 进入 JDK；Record Patterns（JEP 440）与 `switch` 模式匹配（JEP 441）转正；旧代码里依赖 `Collections.unmodifiableList` 返回类型或 `List.get(0)` 的封装需回归。
4. **GC 选项收敛**：17 上若用 `-XX:+UseZGC`（非分代），21 引入分代 ZGC（JEP 439，`-XX:+ZGenerational` 分代）；23 起默认分代模式（JEP 474），24 移除非分代模式。升级时不要继续沿用旧 ZGC 参数组合，先看 `-XX:+PrintFlagsFinal` 确认。
5. **废弃与移除清单**：`Thread.getId()` 在 19 起被 `threadId()` 取代；`Thread.stop` / `suspend` / `resume` 已废弃且调用会抛 `UnsupportedOperationException`，不得使用。
6. **构建与运行基线**：Spring Boot 3.2+ 才开始官方支持 JDK 21；确认框架、IDE、GraalVM / 字节码库对 class major 65 的支持。

## 21 → 25 Checklist

1. **SecurityManager 永久禁用（24，JEP 486）**：`-Djava.security.manager`、`System.setSecurityManager`、`AccessController` 的旧保护逻辑不再生效或直接报错；转为模块强封装、最小权限进程与网络隔离，并清理 `SecurityManager` 相关测试与断言。
2. **`sun.misc.Unsafe` 内存访问迁移**：23 终止式弃用（JEP 471），24 起使用其内存访问方法默认告警（JEP 498，`--sun-misc-unsafe-memory-access=warn|debug|deny|allow` 可调策略）；应迁移到 `VarHandle`（堆内字段）或 FFM 的 `MemorySegment` / `Arena`（堆外内存，22 终版 JEP 454）。仅依赖 `Unsafe` 做 CAS / 原子操作的代码同样建议改为 `VarHandle`。
3. **JNI 与 native access 边界（24，JEP 472）**：JNI 调用会提示受限告警，建议为对应模块加 `--enable-native-access=<module>`；能改用 FFM 的下沉逻辑尽量改为 `Linker` + `MemorySegment`，减少 `jni.h` 维护成本。
4. **平台与工具链收窄**：25 移除 32 位 x86 端口（JEP 503）；`javac` 产出 class major 69，确认 ASM / Byte Buddy / Kotlin / Groovy 等对 69 的支持；移除对 32 位本地库与安装包的依赖。
5. **对象头与压缩指针**：25 紧凑对象头产品化但默认仍关闭（JEP 519，需 `-XX:+UseCompactObjectHeaders` 显式开启）；`UseCompressedClassPointers` 在 25 已 deprecated、26 obsolete、27 移除。开启紧凑头前检查依赖 `markWord`/narrowKlass 布局的 agent、JFR 字段、`Unsafe` 偏移假设以及堆大小与 `UseObjectMonitorTable` 的兼容性。
6. **新语言与并发能力**：25 `ScopedValue` 转正（JEP 506），`ThreadLocal` 的请求上下文可逐步替换；Structured Concurrency 仍是第五轮预览（JEP 505，需 `--enable-preview`，不可作为对外库 API）；模块导入声明（JEP 511）、紧凑源文件与实例主方法（JEP 512）、灵活构造器体（JEP 513）转正；25 起 `java.lang.IO` 提供 `IO.println` / `IO.readln` 面向脚本与教学。
7. **安全 / 加密**：25 交付 PEM 编码（JEP 470，预览）与 KDF API（JEP 510）；TLS 1.3 与 `SSLContext` 默认算法套件核对；若使用第三方 Provider（BouncyCastle 等），确认其支持 25 的模块与算法名。

## Compatibility Matrix

| 目标 JDK | class major | 代表框架基线 | 构建 / 字节码库注意点 |
| :-- | :-- | :-- | :-- |
| 8 | 52 | Spring Boot 2.x | 老版本 ASM / CGLIB / 编译器插件需确认支持 52；升级高版本框架时注意 Boot 3 已要求 17 |
| 11 | 55 | Spring Boot 2.3+；Spring Boot 3.x 起要求 17+ | ASM / Byte Buddy / Lombok 等需支持 class 55；`--add-opens` 预留窗口有限 |
| 17 | 61 | Spring Boot 3.x 最低基线（Spring Framework 6） | ASM / 字节码增强库需支持 class 61；`--illegal-access` 已不可用 |
| 21 | 65 | Spring Boot 3.2+ 官方支持 | 字节码库需支持 class 65；虚拟线程、分代 ZGC 按需启用 |
| 25 | 69 | 以 Spring Framework / Spring Boot 当前大版本的 release notes 为准 | ASM / Byte Buddy / Kotlin / Groovy 需支持 class 69；核对 `Unsafe`、JNI、紧凑对象头相关依赖 |

## Compatibility Verification Flow

1. **静态扫描**
   - `jdeps --jdk-internals --multi-release <target> app.jar`：列出对 JDK 内部 API 的非法引用。
   - `jdeprscan --release <target> app.jar`：扫描 deprecated-for-removal API。
   - `javac --release <target> -Xlint:deprecation,removal`：在编译期暴露废弃调用与选项。
2. **依赖与构建矩阵**：确认 Spring / 框架 / 中间件 / 构建插件的目标 JDK 支持（如 Spring Boot 3.2+ 才官方支持 21，Spring Framework / Boot 更高大版本按各自 release notes 核对基线）；在 CI 中按目标 LTS 增加独立 job，保留旧 LTS job 直到下线。
3. **参数审计**：用 `java -XX:+PrintFlagsFinal -version | grep -i <flag>` 对比升级前后默认值；重点看 `UseG1GC` / `MaxRAMPercentage` / `UseCompressedClassPointers` / `UseCompactObjectHeaders` / `FlightRecorder`；移除已废弃或已删除的 GC 选项。
4. **逐级推进**：8 → 11 → 17 → 21 → 25 逐级升级，不建议跨级直达；每一级先通过编译和单元测试，再跑集成测试与压测，把大版本差异拆成可回滚的小步。
5. **运行时回归**：对比 GC 日志（`-Xlog:gc*`）、JFR 录制、启动耗时、堆外内存（NMT `jcmd VM.native_memory summary`）；虚拟线程 / G1 / ZGC 等新机制先在灰度实例验证。
6. **回滚与发布**：保留一套旧 JDK 镜像与旧 class 产物；通过 Feature Flag / 流量切换控制升级范围；不要在同一个发布窗口同时升级 JDK 与业务代码。

## Tooling

| 工具 | 用途 | 典型命令 |
| :-- | :-- | :-- |
| `jdeps` | 分析 jar 的包/模块依赖，定位 JDK 内部 API 引用 | `jdeps --jdk-internals --multi-release 25 app.jar` |
| `jdeprscan` | 扫描对废弃 / 即将移除 API 的使用 | `jdeprscan --release 25 app.jar` |
| `javac --release` | 用目标版本 API 表编译，避免高版本 API 混入 | `javac --release 17 -d out ...` |
| `jlink` / `jpackage` | 裁剪运行时镜像 / 打原生安装包 | `jlink --add-modules java.base --output runtime-min` |
| `jcmd` | 看运行中进程的 flags、GC、NMT、JFR | `jcmd <pid> VM.flags -all`；`jcmd <pid> GC.heap_info` |
| `jfr` | 录制与回放事件型剖析 | `jcmd <pid> JFR.start duration=60s filename=rec.jfr` |
| `keytool` / `jarsigner` | 签名与证书库管理（安全合规升级） | `keytool -list -v -keystore truststore.jks` |
| `javap -v` | 查看 class major 与常量池，确认编译产物版本 | `javap -v out/Hello.class \| grep major` |

## Migration Pitfalls

- **只换 `JAVA_HOME` 不用 `--release`**：高版本编译器会把新 API 编进字节码，回退到旧 JDK 运行时抛 `NoSuchMethodError`；始终用 `--release` 或 toolchain 固定目标 API。
- **用全局 `--add-opens` 糊住强封装**：`--add-opens java.base/java.lang=ALL-UNNAMED` 会扩大攻击面，且 17+ 上 `--illegal-access=permit` 已失效；应按模块逐项授权并尽快替换内部 API 调用。
- **忽略默认 GC 与默认选项变化**：9 起 G1 默认；`MaxRAMPercentage` 默认值随版本与容器感知逻辑变化；升级后一定要对比 `-XX:+PrintFlagsFinal` 输出。
- **以为预览特性跨版本兼容**：`--enable-preview` 的 API 只保证同一版本内稳定，预览特性跨 LTS 常改名甚至重做（如虚拟线程、Structured Concurrency 的 API 调整），不要把预览 API 暴露给第三方依赖。
- **只跑单测不做运行时回归**：`Unsafe` / 序列化 / JNI / GC 的问题通常只在运行时暴露；至少补一次 GC 日志与 JFR 录制对比，以及长时间浸泡测试。
- **忽略框架引导**：Spring Boot 2.7 → 3.x 从 `spring.factories` 转向 `AutoConfiguration.imports`，同时 `javax.*` → `jakarta.*` 全面改名；这部分工作量和 JDK 升级往往同时发生，要拆成独立 PR。

## Links

- [JDK](/docs/CS/Java/JDK/JDK.md)
- [New](/docs/CS/Java/JDK/New.md) — 逐版本 JEP 与关键特性
- [module](/docs/CS/Java/JDK/Basic/module.md) — 强封装与 `--add-opens` / `--add-exports` 迁移开关
- [VirtualThread](/docs/CS/Java/JDK/Concurrency/VirtualThread.md) — JDK 21 起的并发模型变更
- [Tools](/docs/CS/Java/JDK/Basic/Tools.md) — `jdeps` / `jdeprscan` / `jlink` / `jpackage` 等工具链

## References

1. [JEP 403: Strongly Encapsulate JDK Internals](https://openjdk.org/jeps/403)
2. [JEP 396: Strongly Encapsulate JDK Internals by Default](https://openjdk.org/jeps/396)
3. [JEP 411: Deprecate the Security Manager for Removal](https://openjdk.org/jeps/411)
4. [JEP 486: Permanently Disable the Security Manager](https://openjdk.org/jeps/486)
5. [JEP 503: Remove the 32-bit x86 Port](https://openjdk.org/jeps/503)
6. [JEP 320: Remove the Java EE and CORBA Modules](https://openjdk.org/jeps/320)
7. [JEP 421: Deprecate Finalization for Removal](https://openjdk.org/jeps/421)
8. [JEP 472: Prepare to Restrict the Use of JNI](https://openjdk.org/jeps/472)
9. [JEP 498: Warn upon Use of Memory-Access Methods in sun.misc.Unsafe](https://openjdk.org/jeps/498)
10. [JEP 454: Foreign Function & Memory API](https://openjdk.org/jeps/454)
11. [JEP 491: Synchronize Virtual Threads without Pinning](https://openjdk.org/jeps/491)
12. [Jakarta EE 9 Release Notes (javax → jakarta)](https://jakarta.ee/release/9/)
13. [Spring Boot 3.0 Migration Guide](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-3.0-Migration-Guide)