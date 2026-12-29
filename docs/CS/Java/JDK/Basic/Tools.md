## Introduction

`$JAVA_HOME/bin` 下的命令构成 JDK 的「工具链」，覆盖编译、归档、模块链接、原生打包、依赖分析、运行时诊断、飞行记录与交互式求值。JDK 9 模块化之后，这些工具**不再是零散的可执行文件**：每一个都归属某个 JDK 模块、有明确的 Java 入口类。

- 一部分工具通过 `java.util.spi.ToolProvider`（或 `javax.tools.Tool` / `javax.tools.DocumentationTool`）暴露进程内调用能力，`jar`、`jlink`、`jmod`、`jpackage`、`javadoc`、`javap`、`jdeps`、`jnativescan` 属于此类：既可以从命令行调用，也可以用 `ToolProvider.findFirst("jdeps")` 拿到同一个实现。
- 另一部分（`jcmd`、`jps`、`jstat`、`jmap`、`jstack`、`jinfo`、`jhsdb`、`jfr`、`jarsigner`、`jdeprscan`、`jimage` 等）只作为启动器存在，背后是 Attach API、JVMstat（PerfData）、Serviceability Agent、JFR 或 JShell。
- 诊断类工具的关键差别不在命令名字，而在**它们走哪条通道读 JVM 状态**：Attach API（目标 JVM 内的 attach listener 线程）、PerfData（`hsperfdata` 共享内存）、Serviceability Agent（读进程内存或 core 文件）。理解这三条通道，就能解释为什么 `jstat` 看得到数据而 `jcmd` 连不上、为什么 `jmap -F` 在 JDK 25 直接报错、为什么 `jhsdb` 能离线分析 core。

本页以 `jdk-25.0.5-ga` 源码为基线，先给工具与模块/入口的对照，再按「编译与打包 → 依赖分析 → 运行时诊断三条通道 → JFR → jshell」讲机制。`javac` 的编译管线见 [Javac](/docs/CS/Java/JDK/JVM/Javac.md)，模块系统见 [module](/docs/CS/Java/JDK/Basic/module.md)，这里不重复。

<div style="text-align: center;">

![JDK 工具链：左侧为编译打包链路，右侧为运行时三条诊断通道](./img/tools-lifecycle-sketch.svg)

</div>

<p style="text-align: center;">图 1. JDK 工具链：左侧是源码经 javac 到 jar / jmod，再由 jlink / jpackage 生成运行时镜像与安装包；右侧是从运行中的 JVM 读取状态的三条通道（Attach、PerfData、Serviceability Agent）。</p>

## Tool Modules and Entry Points

| 工具 | 所在模块 | 入口类 / 注册的服务 | 所属通道或说明 |
| :-- | :-- | :-- | :-- |
| `java` / `javaw` | `java.base` | native launcher（`src/java.base/share/native/launcher/main.c`） | 启动 JVM 与应用主类 |
| `javac` | `jdk.compiler` | `com.sun.tools.javac.Main` | 编译管线见 [Javac](/docs/CS/Java/JDK/JVM/Javac.md) |
| `jar` | `jdk.jartool` | `sun.tools.jar.Main`，`ToolProvider` 名 `jar` | 模块同时容纳 `jarsigner` |
| `jarsigner` | `jdk.jartool` | `sun.security.tools.jarsigner.Main` | 只作启动器；模块导出 `jdk.security.jarsigner` |
| `keytool` | `java.base` | `sun.security.tools.keytool.Main` | 密钥/证书管理 |
| `jmod` | `jdk.jlink` | `jdk.tools.jmod.Main`，`ToolProvider` 名 `jmod` | `jmod` 不是独立模块，寄居在 `jdk.jlink` |
| `jlink` | `jdk.jlink` | `jdk.tools.jlink.internal.Main`，`ToolProvider` 名 `jlink` | 链接自定义运行时镜像 |
| `jimage` | `jdk.jlink` | `jdk.tools.jimage.Main` | 只作启动器，检查 `lib/modules` 容器 |
| `jpackage` | `jdk.jpackage` | `jdk.jpackage.main.Main`，`ToolProvider` 名 `jpackage` | 内部调用 `jlink` 生成运行时 |
| `javadoc` | `jdk.javadoc` | `JavadocToolProvider` / `DocumentationTool` | Doclet API 在 `jdk.javadoc.doclet` |
| `javap` | `jdk.jdeps` | `com.sun.tools.javap.Main`，`ToolProvider` 名 `javap` | 类文件反汇编 |
| `jdeps` | `jdk.jdeps` | `com.sun.tools.jdeps.Main`，`ToolProvider` 名 `jdeps` | 依赖 / 模块分析 |
| `jnativescan` | `jdk.jdeps` | `com.sun.tools.jnativescan.Main`，`ToolProvider` | 扫描 native 访问 |
| `jdeprscan` | `jdk.jdeps` | `com.sun.tools.jdeprscan.Main` | 只作启动器，扫描已弃用 API 用法 |
| `jcmd` | `jdk.jcmd` | `sun.tools.jcmd.JCmd` | Attach（HotSpot DiagnosticCommand） |
| `jmap` | `jdk.jcmd` | `sun.tools.jmap.JMap` | Attach（`inspectheap` / `dumpheap`） |
| `jstack` | `jdk.jcmd` | `sun.tools.jstack.JStack` | Attach（`remoteDataDump`） |
| `jinfo` | `jdk.jcmd` | `sun.tools.jinfo.JInfo` | Attach（`VM.flags` / `setFlag`） |
| `jps` | `jdk.jcmd` | `sun.tools.jps.Jps` | JVMstat（PerfData） |
| `jstat` | `jdk.jcmd` | `sun.tools.jstat.Jstat` | JVMstat（PerfData） |
| `jhsdb` | `jdk.hotspot.agent` | `sun.jvm.hotspot.SALauncher` | Serviceability Agent：读进程或 core |
| `jfr` | `jdk.jfr` | `jdk.jfr.internal.tool.Main` | 只处理已有 `.jfr` 文件 |
| `jshell` | `jdk.jshell` | `JShellToolProvider`，`javax.tools.Tool` 名 `jshell` | 执行引擎默认走 `jdi` |

「是否提供 `ToolProvider`」由模块描述符的 `provides` 决定，不能按命令名猜。`jdk.jlink` 一个模块同时提供 `jlink` 与 `jmod` 两个工具，还通过 `provides jdk.tools.jlink.plugin.Plugin` 注册全部链接期插件（`DefaultStripDebugPlugin`、`ExcludePlugin`、`IncludeLocalesPlugin`、`GenerateJLIClassesPlugin`、`SystemModulesPlugin`、`DefaultCompressPlugin` 等）；模块 Javadoc 还特意说明 *jimage only exists as a command-line tool, and does not provide any direct API*：

```java
module jdk.jlink {
    requires jdk.internal.opt;
    requires jdk.jdeps;

    uses jdk.tools.jlink.plugin.Plugin;

    provides java.util.spi.ToolProvider with
        jdk.tools.jmod.Main.JmodToolProvider,
        jdk.tools.jlink.internal.Main.JlinkToolProvider;

    provides jdk.tools.jlink.plugin.Plugin with
        jdk.tools.jlink.internal.plugins.DefaultStripDebugPlugin,
        ...
```

`jdk.jdeps` 的声明同样直白：`javap`、`jdeps`、`jnativescan` 走 `ToolProvider`，`jdeprscan` 不在其中；`jdk.jartool` 的模块注释写明它定义「the jar and jarsigner tools」，但只注册 `jar`：

```java
provides java.util.spi.ToolProvider with
    sun.tools.jar.JarToolProvider;
```

```java
provides java.util.spi.ToolProvider with
    com.sun.tools.javap.Main.JavapToolProvider,
    com.sun.tools.jdeps.Main.JDepsToolProvider,
    com.sun.tools.jnativescan.Main.Provider;
```

`jdk.javadoc` 同时注册三种 SPI（`ToolProvider("javadoc")`、`DocumentationTool`、`Tool`），`jdk.jshell` 只注册 `javax.tools.Tool` 并提供三个 `ExecutionControlProvider` 实现（`JdiExecutionControlProvider`、`LocalExecutionControlProvider`、`FailOverExecutionControlProvider`）。这种模块化设计有两个实用后果：一是 `ToolProvider` 工具可以在同进程内调用（构建脚本、IDE 不必 fork），二是用 `jlink --add-modules jdk.jlink,jdk.jdeps` 可以把工具本身打进裁剪镜像，构建脚本可以脱离完整 JDK 运行。

## Compile, Archive and Package

### jar: Archives and Multi-Release

`jar` 在 `jdk.jartool` 中实现，`main` 调用 `Main.run` 后 `System.exit`，`JarToolProvider` 把同一实现包成 `ToolProvider`。JDK 9 之后 `jar` 承担了与模块系统对接的职责：

- 打包与查询 `module-info.class`（`--describe-module`、`--main-class`）；
- `--release N` 写入多版本 JAR（`META-INF/versions/N/`）；
- `--module-version`、`--hash-modules` 写入模块版本与依赖哈希（供 `jlink` 校验）；
- 经典选项 `jar cvf app.jar -C classes/ .`、`jar xf`、`jar i` 生成索引等保持不变。

### jmod: Intermediate Format for JDK Modules

`.jmod` 是 JDK 构建和 `jlink` 的输入（位于 `$JAVA_HOME/jmods/`），**不是**应用运行时可直接放到 classpath / module path 的格式。它本质是带特殊文件头的 ZIP，文件头魔数与版本定义在 `java.base` 的 `jdk.internal.jmod.JmodFile`：

```java
public class JmodFile implements AutoCloseable {
    // jmod magic number and version number
    private static final int JMOD_MAJOR_VERSION = 0x01;
    private static final int JMOD_MINOR_VERSION = 0x00;
    private static final byte[] JMOD_MAGIC_NUMBER = {
        0x4A, 0x4D, /* JM */
        JMOD_MAJOR_VERSION, JMOD_MINOR_VERSION, /* version 1.0 */
    };
```

`JmodFile.checkMagic` 会拒绝主版本高于 1.0 的文件（`Unsupported jmod version`）。jmod 内部按七个 section 分目录，正好对应模块在运行时镜像中的布局：

```java
public static enum Section {
    CLASSES("classes"),
    CONFIG("conf"),
    HEADER_FILES("include"),
    LEGAL_NOTICES("legal"),
    MAN_PAGES("man"),
    NATIVE_LIBS("lib"),
    NATIVE_CMDS("bin");
```

`jmod create` 把已编译模块的 class、配置、头文件、native 库、命令、man 页、法律声明打成一个 `.jmod`；`jmod extract` 解包检查；`jmod describe` 打印模块描述符；`jmod list` 列出条目；`jmod hash` 生成依赖哈希。

### jlink: Linking Modules into a Runtime Image

`jlink` 的入口 `jdk.tools.jlink.internal.Main.run` 创建 `JlinkTask` 并执行。真正的构建在 `Jlink.build`：先把 `PluginRepository` 中所有「自动启用」插件按空配置加入插件列表，再交给 `JlinkTask.createImage`：

```java
public void build(JlinkConfiguration config, PluginsConfiguration pluginsConfig) {
    Objects.requireNonNull(config);
    if (pluginsConfig == null) {
        pluginsConfig = new PluginsConfiguration();
    }

    // add all auto-enabled plugins from boot layer
    pluginsConfig = addAutoEnabledPlugins(pluginsConfig);

    try {
        JlinkTask.createImage(config, pluginsConfig);
    } catch (Exception ex) {
        throw new PluginException(ex);
    }
}
```

`addAutoEnabledPlugins` 遍历 `PluginRepository.getPlugins(ModuleLayer.boot())`，对 `Utils.isAutoEnabled(bp)` 的插件调用 `bp.configure(Collections.emptyMap())` 并加入列表——这就是不写 `--compress`、`--strip-debug` 也会生效的那批默认插件。自定义插件通过 `--plugin-module-path` 放入 `ModuleLayer`，由 `PluginRepository.getPlugin(name, layer)` 按名称加载，通过 `ResourcePool` 管道对输入资源逐个变换，最终由 `ImageFileCreator` 写出 `$IMAGE/lib/modules`。

该文件是 jimage 格式，`ImageFileCreator` 的类注释给出了它的二进制布局（`jimage`、`jlink` 与 JVM 启动读取镜像共用这一契约）：

```java
/**
 * An image (native endian.)
 * <pre>{@code
 * {
 *   u4 magic;
 *   u2 major_version;
 *   u2 minor_version;
 *   u4 resource_count;
 *   u4 table_length;
 *   u4 location_attributes_size;
 *   u4 strings_size;
 *   u4 redirect[table_length];
 *   u4 offsets[table_length];
 *   u1 location_attributes[location_attributes_size];
 *   u1 strings[strings_size];
 * ...
```

因此 `jlink` 的约束都来自源码本身：输入必须是同一版本的 jmod（`--module-path $JAVA_HOME/jmods`），`--add-modules` 的依赖必须闭合（工具模块 `jdk.*` 不会因为选了 `java.se` 就自动进入），`--output` 目标目录必须不存在或为空。典型命令：`jlink --add-modules java.base,java.sql --output myruntime`；要连同诊断工具一起打包可 `--add-modules jdk.jcmd,jdk.jfr`。

### jpackage: Building Native Installers

`jpackage`（[JEP 343](https://openjdk.org/jeps/343)，JDK 14 孵化、JDK 16 转正）把「应用 JAR + 运行时镜像」打成本机原生包（Linux：`deb` / `rpm` / app-image；macOS：`dmg` / `pkg` / app-image；Windows：`exe` / `msi` / app-image）。源码里它是一个 Bundler 插件框架：

- `Bundler` 接口定义 `getID()`、`getBundleType()`、`validate(params)`、`execute(params, outputParentDir)`；
- `Bundlers.createBundlersInstance()` 返回 `BasicBundlers`，后者用 `ServiceLoader<Bundler>` 加载平台相关的 bundler 实现；
- 所有平台先由 `AppImageBundler` 拼出 app-image（`getID()` 为 `"app"`、`getBundleType()` 为 `"IMAGE"`），再在其上生成 `deb`/`dmg`/`msi`；
- app-image 内的运行时镜像不是自己造的，而是由 `RuntimeBuilder` 完成——默认实现 `JLinkRuntimeBuilder` **直接调用 jlink 工具**：

```java
public void createRuntime(AppImageLayout appImageLayout) throws PackagerException {
    var args = new ArrayList<String>();
    args.add("--output");
    args.add(appImageLayout.runtimeDirectory().toString());
    args.addAll(jlinkCmdLine);

    StringWriter writer = new StringWriter();
    PrintWriter pw = new PrintWriter(writer);

    int retVal = LazyLoad.JLINK_TOOL.run(pw, pw, args.toArray(String[]::new));
    String jlinkOut = writer.toString();

    args.add(0, "jlink");
    Log.verbose(args, List.of(jlinkOut), retVal, -1);
    if (retVal != 0) {
        throw new PackagerException("error.jlink.failed", jlinkOut);
    }
}
```

其 `createModuleFinder` 用 `ModuleFinder.compose(ModulePath.of(...), ModuleFinder.ofSystem())` 把应用的模块路径与 JDK 系统模块图合并，从而算出 jlink 需要哪些模块。`jpackage` 不编译代码、不生成 JAR，它只负责「组装」：启动器配置、应用布局、文件关联、把 jlink 产出的运行时放进 `app-image/runtime`，再由平台工具（`dpkg`/`rpmbuild`/`hdiutil`/WiX 等）封装成安装包。

## Dependency and Upgrade Analysis

### javap: Class File Disassembly

`javap` 的 `main` 创建 `JavapTask` 并调用 `run`，`JavapToolProvider` 包装同一入口。常用组合：

- `javap -p -c Foo`：包含 private 成员与方法字节码；
- `javap -v Foo`：完整 verbose（常量池、`BootstrapMethods`、行号表、`NestHost` 等属性）；
- `javap --module java.base java.util.Optional`：查看模块内类的公开签名。

排查 `invokedynamic` 的引导方法（见 [MethodHandle](/docs/CS/Java/JDK/Basic/MethodHandle.md)）、检查 record / sealed 生成的类文件属性、确认编译器是否生成桥方法，都靠 `javap -v` 的常量池与属性表。

### jdeps: Package- and Module-Level Dependencies

`jdeps` 的主类是 `com.sun.tools.jdeps.Main`，核心逻辑在 `JdepsTask`，用 `ClassFile` 读取 class / jar / module 常量池中的类型引用。源码类注释列出了核心选项语义：默认是包级依赖（`-v` 才到类级），`-e regex` 过滤包（与 `-p` 互斥），`-r` / `--recursive` 递归传递依赖，`-classpath` 指定类文件位置，`-all` 处理 classpath 上全部类文件。升级 JDK 时最有用的两种用法：

- `jdeps --jdk-internals app.jar`：列出对 JDK 内部 API（`sun.*`、`jdk.internal.*`）的引用并给出替代建议——强封装下这些访问在运行时会失败，见 [module](/docs/CS/Java/JDK/Basic/module.md)；
- `jdeps --module-path ... --check <module>`：检查模块图闭环与依赖是否可用。

### jdeprscan and jnativescan

`jdeprscan` 是「升级前静态扫描」：它先从 JDK 镜像（或 `--release` 指定的版本目录）加载「标记为弃用（尤其 forRemoval）」的 API 清单，再扫描目标 class/jar 常量池中的方法引用并列出命中的用法。源码类注释的定位是：「Loads API deprecation information from the JDK image, or optionally, from a jar file or class hierarchy. Then scans a class library for usages of those APIs.」常用 `jdeprscan --release 25 app.jar`、`--for-removal`、`--list`。

`jnativescan` 在 `jdk.jdeps` 中，是 [JEP 472](https://openjdk.org/jeps/472)（限制 native 访问）配套的扫描工具，接受 `--class-path`、`--module-path`、`--add-modules`、`--release`、`--print-native-access` 等选项，扫描应用用到的 native 方法声明与调用，提前告诉你哪些库在未 `--enable-native-access` 时会触发受限访问问题。分工是：`jnativescan` 看「谁在调 native / JNI」，`jdeps --jdk-internals` 看「谁引用了 JDK 内部 API」。

## Runtime Diagnostics: Three Channels

| 通道 | 工具 | 数据来源 | 关键限制 |
| :-- | :-- | :-- | :-- |
| Attach API | `jcmd`、`jmap`、`jstack`、`jinfo` | 通过 `VirtualMachine.attach(pid)` 连到目标 JVM 的 **Attach Listener** 线程，由它执行 HotSpot DiagnosticCommand 或专用 attach 命令 | 目标进程必须存活且与操作者同用户（或显式放开 attach 权限）；每次 attach 会在目标进程创建/唤醒 Attach Listener 线程 |
| PerfData（JVMstat） | `jps`、`jstat`、`jcmd -l` | 目标 JVM 写入的共享内存文件 `hsperfdata_<user>/<pid>` | 只读计数器；文件残留会让 `jps` 显示已死进程；按用户目录隔离 |
| Serviceability Agent | `jhsdb` | 通过 `libsaproc` / `sa-jdi` 的 HotSpot 调试符号模型读**存活进程内存**（`--pid`）或 **core 文件 + 可执行文件**（`--core --exe`） | 对二进制版本与符号严格匹配；不需要目标 JVM 配合，可离线分析 core |

### Attach Channel: jcmd / jmap / jstack / jinfo

`jcmd` 是这条通道的通用入口。`JCmd.main` 解析参数后，带 `-l` 时走 JVMstat 列计数器；否则 `executeCommandForPid` 先 `VirtualMachine.attach(pid)`，强转成 HotSpot 实现 `HotSpotVirtualMachine`，把命令按行拆开逐条交给 `hvm.executeJCmd(line)`：

```java
private static void executeCommandForPid(String pid, String command)
    throws AttachNotSupportedException, IOException,
           UnsupportedEncodingException {
    VirtualMachine vm = VirtualMachine.attach(pid);

    // Cast to HotSpotVirtualMachine as this is an
    // implementation specific method.
    HotSpotVirtualMachine hvm = (HotSpotVirtualMachine) vm;
    String lines[] = command.split("\\n");
    for (String line : lines) {
        if (line.trim().equals("stop")) {
            break;
        }

        InputStream is = hvm.executeJCmd(line);

        if (PrintStreamPrinter.drainUTF8(is, System.out) == 0) {
            System.out.println("Command executed successfully");
        }
    }
    vm.detach();
}
```

`executeJCmd` 请求的是 HotSpot 的 DiagnosticCommand 框架，`jcmd <pid> help` 列出的 `VM.*`、`GC.*`、`Thread.*`、`JFR.*`、`Compiler.*`、`ManagementAgent.*` 都来自那里（注意 `jcmd` 不加参数和 `<pid> help` 是两件事：前者列出本机 JVM 与可用命令，后者问目标 JVM 支持哪些命令）。

`jmap` 与 `jstack` 在 JDK 25 里已是 Attach 命令的薄封装，不再自带 SA 实现。`JMap.histo` 直接委托 attach 命令 `inspectheap`，源码注释提醒它与 `jcmd GC.class_histogram` 并非同一实现：

```java
// inspectHeap is not the same as jcmd GC.class_histogram
executeCommandForPid(pid, "inspectheap", liveopt, filename, parallel);
```

同理 `-dump` 对应 `dumpheap`（注释同样说明与 `GC.heap_dump` 不同），`-finalizerinfo` / `-clstats` 转成 `jcmd` 的 `GC.finalizer_info` / `VM.classloader_stats`。老版本依赖 SA 的选项已经废弃：`JMap.checkForUnsupportedOptions` 对 `-F`、`-heap` 报错，`SAOptionError` 的提示是「Cannot connect to core dump or remote debug server. Use jhsdb jmap instead」。

`jstack` 同理：`runThreadDump` 通过 `HotSpotVirtualMachine.remoteDataDump(args)` 取线程栈（`-l` 追加 `-l` 输出锁信息、`-e` 追加 `-e` 输出扩展信息）；`-F` / `-m` 在 JDK 25 被 `checkForUnsupportedOptions` 拒绝，错误信息是「Cannot connect to core dump or remote debug server. Use jhsdb jstack instead」——想用 SA 抓僵死进程或 core，改走 `jhsdb jstack`。

`jinfo` 的 `flags` 走 `VM.flags`，`sysprops` 走 `VM.system_properties`，`commandLine` 走 `VM.command_line`；单 flag 读取走 `vm.printFlag(flag)`，写入走 `vm.setFlag(flag, value)`（只允许 `manageable` 级别的 flag，其它会被 JVM 拒绝）：

```java
private static void flags(String pid) throws IOException {
    HotSpotVirtualMachine vm = (HotSpotVirtualMachine) attach(pid);
    InputStream in = vm.executeJCmd("VM.flags");
    System.out.println("VM Flags:");
    drain(vm, in);
}
```

### PerfData Channel: jps / jstat

`jps` 与 `jstat` 不 attach 目标进程，而是读 `hsperfdata` 共享内存。`Jps.main` 的主路径：

```java
HostIdentifier hostId = arguments.hostId();
MonitoredHost monitoredHost =
        MonitoredHost.getMonitoredHost(hostId);

// get the set active JVMs on the specified host.
Set<Integer> jvms = monitoredHost.activeVms();
```

拿到 `MonitoredVm` 后，用 `MonitoredVmUtil.mainClass` / `mainArgs` / `jvmArgs` 读 `sun.rt.javaCommand` 等计数器拼出主类与启动参数。`jstat` 通过 `JStatLogger` 包装 `MonitoredVm`：`printNames` / `printSnapShot` 用 `monitoredVm.findByPattern(names)` 找到计数器再排序打印，`-gc`、`-gcutil`、`-class`、`-compiler`、`-printcompilation` 等视图就是这样从 PerfData 计数器里取出来的。PerfData 的优势是**不需要目标进程配合、读取开销极低**，适合秒级轮询；局限是只有 JVM 主动暴露的计数器，且按用户名隔离。

### Serviceability Agent：jhsdb

`jhsdb` 是 SA 的统一启动器 `sun.jvm.hotspot.SALauncher`，把多个旧 SA 工具合并成一个命令。源码的帮助输出列出各模式：

```java
System.out.println("    clhsdb       \tcommand line debugger");
System.out.println("    hsdb         \tui debugger");
System.out.println("    debugd --help\tto get more information (deprecated)");
System.out.println("    jstack --help\tto get more information");
System.out.println("    jmap   --help\tto get more information");
System.out.println("    jinfo  --help\tto get more information");
System.out.println("    jsnap  --help\tto get more information");
```

连接方式有三类（`--core`、`--pid`、`--connect` 三者互斥）：

- `--pid <pid>`：SA 读活进程内存，不依赖目标 JVM 的 Attach 机制，适合 `jcmd` attach 不上的僵死进程；
- `--core <corefile> --exe <executable>`：离线分析 core dump——这是 SA 相对 Attach 通道不可替代的能力；
- `--connect ...`：连接远程 `debugd` 调试服务，源码已标注「The --connect option is deprecated and will be removed in a future release」。

典型命令：`jhsdb jstack --pid 1234`、`jhsdb jmap --heap --core core.1234 --exe ./java`、`jhsdb jinfo --flags --pid 1234`。SA 依赖 HotSpot 的调试符号与类型数据库，JDK 版本或二进制（栈上、core 对应的 libjvm）不一致时会报类型错配或找不到符号，务必用生成 core 的同一 JDK 的 `jhsdb` 去读。

## JFR

Java Flight Recorder 是 JVM 内建的低开销事件记录器，JDK 11 起随 OpenJDK 开源（[JEP 328](https://openjdk.org/jeps/328)），JDK 14 起事件流消费 API 转正（[JEP 349](https://openjdk.org/jeps/349)）。JDK 25 源码里有两个容易写错的点：

1. `-XX:+FlightRecorder` 已经是**过时的弃用 flag**，不需要它来「开启 JFR」。`globals.hpp` 中它的注释写着 `(Deprecated) Enable Flight Recorder`，默认 false；`arguments.cpp` 的 `special_jvm_flags` 把它登记为 since JDK 13 的 deprecated flag（只剩兼容性，会被打印 deprecated 警告）；
2. 真正的记录开关是 `-XX:StartFlightRecording`（可选 `-XX:FlightRecorderOptions`），或者运行中的 `jcmd <pid> JFR.start` / `JFR.dump` / `JFR.stop`。

```cpp
JFR_ONLY(product(bool, FlightRecorder, false,                             \
        "(Deprecated) Enable Flight Recorder"))                           \

JFR_ONLY(product(ccstr, FlightRecorderOptions, nullptr,                   \
        "Flight Recorder options"))                                       \

JFR_ONLY(product(ccstr, StartFlightRecording, nullptr,                    \
        "Start flight recording with options"))                           \
```

```cpp
// -------------- Deprecated Flags --------------
// --- Non-alias flags - sorted by obsolete_in then expired_in:
{ "AllowRedefinitionToAddDeleteMethods", JDK_Version::jdk(13), JDK_Version::undefined(), JDK_Version::undefined() },
{ "FlightRecorder",               JDK_Version::jdk(13), JDK_Version::undefined(), JDK_Version::undefined() },
```

Java 侧记录 API 在 `jdk.jfr` 模块：`Recording`（`new Recording()`、`start()`、`stop()`、`dump(Path)`、`setSettings(Map)`、`setDestination(Path)`、`getState()`）、`FlightRecorder` 单例、事件定义用 `@Name` / `@Label` / `@Category` / `@Enabled` / `@Period` 注解标注并继承 `jdk.jfr.Event`。命令行 `jfr`（`jdk.jfr.internal.tool.Main`）只处理已有的 `.jfr` 文件，`Command.createCommands()` 注册的子命令是 `print`、`view`、`configure`、`metadata`、`scrub`、`summary`、`assemble`、`disassemble`、`version`、`help`；`query` 仅在非 product 构建中注册：

```java
public static final String title = "Tool for working with Flight Recorder files";
...
commands.add(new Print());
if (!JVM.isProduct()) {
    commands.add(new Query());
}
commands.add(new View());
commands.add(new Configure());
commands.add(new Metadata());
commands.add(new Scrub());
commands.add(new Summary());
commands.add(new Assemble());
commands.add(new Disassemble());
commands.add(new Version());
commands.add(HELP);
```

实用组合：`java -XX:StartFlightRecording=filename=rec.jfr,duration=30s -jar app.jar` 启动即录；运行中 `jcmd <pid> JFR.start name=rec settings=profile filename=rec.jfr`；事后 `jfr summary rec.jfr`、`jfr view gc rec.jfr`、`jfr print --events jdk.GarbageCollection rec.jfr`、`jfr print --json rec.jfr`。图形化分析由独立分发的 JMC（Java Mission Control）完成。

## jshell

`jshell` 是 [JEP 222](https://openjdk.org/jeps/222) 引入的交互式 REPL（JDK 9），实现分两层：

**1. 编译与状态机（`jdk.jshell` API）。** `JShell` 对外暴露 `eval`、`status`、`variables`、`methods`、`snippets` 等；内部 `TaskFactory` 用 `ToolProvider.getSystemJavaCompiler()` 拿到 javac，再用 `MemoryFileManager` 把 snippet 编译到内存（不落盘）。因此 jshell 必须运行在带 `jdk.compiler` 的完整 JDK 上，裁剪到只有 `java.base` 的镜像里没有它：

```java
TaskFactory(JShell state) {
    this.state = state;
    this.compiler = ToolProvider.getSystemJavaCompiler();
    if (compiler == null) {
        throw new UnsupportedOperationException("Compiler not available, must be run with full JDK 9.");
    }
    Version current = Version.parse(System.getProperty("java.specification.version"));
    if (INITIAL_SUPPORTED_VER.compareToIgnoreOptional(current) > 0)  {
        throw new UnsupportedOperationException("Wrong compiler, must be run with full JDK 9.");
    }
    this.fileManager = new MemoryFileManager(
            compiler.getStandardFileManager(null, null, null), state);
    initTaskPool();
}
```

**2. 执行引擎（`ExecutionControl` SPI）。** 编译出的类放到独立执行环境里运行，避免 snippet 的 `System.exit`、静态状态或类加载污染 jshell 自身。默认实现是 JDI 引擎——`JdiDefaultExecutionControl` 的类注释写明它会启动一个 remote agent 进程，并通过 socket + JDI 与之交互：

```java
/**
 * The implementation of {@link jdk.jshell.spi.ExecutionControl} that the
 * JShell-core uses by default.
 * Launches a remote process -- the "remote agent".
 * Interfaces to the remote agent over a socket and via JDI.
 * Designed to work with {@link RemoteExecutionControl}.
 */
public class JdiDefaultExecutionControl extends JdiExecutionControl {
```

`JShell.Builder.build()` 在没有显式指定 `executionEngine(...)` 时，默认生成一个 `failover` 规格串，按顺序尝试三种 JDI 连接方式：

```java
String loopback = InetAddress.getLoopbackAddress().getHostAddress();
String spec = b.executionControlSpec == null
        ? "failover:0(jdi:hostname(" + loopback + ")),"
          + "1(jdi:launch(true)), 2(jdi)"
        : b.executionControlSpec;
executionControl = ExecutionControl.generate(new ExecutionEnvImpl(), spec);
```

- `failover:` 对应 `FailOverExecutionControlProvider`：前一个引擎失败就换下一个；
- `jdi` 对应 `JdiExecutionControlProvider`（`name()` 返回 `"jdi"`），依次尝试通过 loopback 调试端口连接、`launch(true)` 启动 `RemoteExecutionControl` 作为 remote agent、以及普通 `jdi` 连接；
- 命令行 `--execution local` 改用 `LocalExecutionControlProvider`，在同一 JVM 的独立类加载器里执行，启动快但隔离性弱。

这也解释了 jshell 的两个常见现象：出现「Remote VM 启动失败」基本是 JDI 端口、防火墙或临时目录问题；默认 `jdi` 模式下 snippet 的 `System.getProperty("java.class.path")` 来自 remote agent 的启动参数，而不是 jshell 自己的。

## Version Changes

| 版本 | 变化 |
| :-- | :-- |
| JDK 9 | 模块化工具链：`jlink`、`jmod`、`jshell`（JEP 222）、`jhsdb`、`ToolProvider` SPI；`jar` 支持模块描述文件 |
| JDK 11 | JFR 随 OpenJDK 开源（JEP 328），并入 `jdk.jfr` 模块 |
| JDK 13 | `-XX:+FlightRecorder` 登记为 deprecated flag（`special_jvm_flags`） |
| JDK 14 | `jpackage` 孵化（JEP 343）；JFR 事件流 API 转正（JEP 349） |
| JDK 16 | `jpackage` 转正（JEP 392） |
| JDK 25 | `jnativescan` 随 JEP 472 的受限 native 访问推进提供；`jmap -F` / `jstack -F` / `jstack -m` 已报错并指向 `jhsdb`；基线 `jdk-25.0.5-ga` |

## Common Pitfalls

- **把残留的 PerfData 当活进程**：JVM 正常退出才删除 `hsperfdata_<user>/<pid>`，被 `kill -9` 或崩溃后会残留，`jps` 仍列出该 pid（显示 `-- process information unavailable`）。清理 `/tmp/hsperfdata_$USER/<pid>` 即可。
- **跨用户 / 跨容器诊断失败**：Attach 依赖目标进程的 attach 套接字与操作者同一 UID（或同一 PID namespace）；`jps`/`jstat` 读 `hsperfdata_<user>` 也按用户隔离。容器内诊断需进入同一容器或共享 `/tmp`。
- **`jmap -F`、`jstack -F`、`jstack -m` 已不可用**：JDK 25 的 `jmap` / `jstack` 是 Attach 命令封装，这些 SA 选项直接报错，替代是 `jhsdb jmap` / `jhsdb jstack --pid ...` 或 `--core ... --exe ...`。
- **`jhsdb` 二进制不匹配**：用 `--core` 分析时，`--exe` 必须是生成该 core 的同一 `java` 可执行文件，且 `jhsdb` 来自同版本 JDK，否则 SA 类型数据库加载失败。
- **`jlink` 用错 jmod 或依赖不闭合**：`--module-path` 必须指向当前 JDK 的 `jmods/`（或相同版本 jmod），`--add-modules` 依赖必须完整；`jdk.*` 工具模块不会因选了 `java.se` 自动进入。
- **`jpackage` 缺平台打包工具**：只有 app-image 不需要额外工具；`deb` 要 `dpkg`/`fakeroot`，`rpm` 要 `rpmbuild`，`dmg` 要 `hdiutil`，`exe`/`msi` 要 WiX Toolset。
- **在裁剪运行时里找 `jshell` / `javac`**：它们依赖 `jdk.compiler` / `jdk.jshell`，`jlink --add-modules java.base` 的镜像里没有。
- **把 `-XX:+FlightRecorder` 当开关**：JDK 13+ 会打印 deprecated 警告，记录是否开始取决于 `-XX:StartFlightRecording` 或 `jcmd JFR.start`。
- **用 `jfr` 命令开始记录**：`jfr` 只操作 `.jfr` 文件；开始/转储/停止要走目标 JVM 的 `-XX:StartFlightRecording`、`Recording` API 或 `jcmd JFR.*`。

## Links

- [Basic](/docs/CS/Java/JDK/Basic/Basic.md)
- [module](/docs/CS/Java/JDK/Basic/module.md)
- [JMX](/docs/CS/Java/JDK/JMX.md)
- [Serviceability](/docs/CS/Java/JDK/JVM/Serviceability.md)
- [Javac](/docs/CS/Java/JDK/JVM/Javac.md)
- [Upgrade](/docs/CS/Java/JDK/Upgrade.md)

## References

1. [JDK 25 Tools and Utilities (Oracle Docs)](https://docs.oracle.com/en/java/javase/25/docs/specs/man/)
2. [JEP 222: jshell: The Java Shell (Read-Eval-Print Loop)](https://openjdk.org/jeps/222)
3. [JEP 343: Packaging Tool (Incubator)](https://openjdk.org/jeps/343)
4. [JEP 328: Flight Recorder](https://openjdk.org/jeps/328)
5. [JEP 472: Prepare to Restrict the Use of JNI](https://openjdk.org/jeps/472)
6. [JDK 25 jlink - Java Static Linker](https://docs.oracle.com/en/java/javase/25/docs/specs/man/jlink.html)