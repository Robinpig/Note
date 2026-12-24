## Introduction

**JMX（Java Management Extensions，`javax.management`）** 是 JDK 自带的资源管理接口：把可观测/可操作的对象包装成 **MBean** 注册到 **MBeanServer**，客户端既可以在本地直接调用，也可以经 RMI 等连接器远程读写属性、调用操作、订阅通知。它不是性能剖析工具（JFR 负责事件录制），也不是 JVM 内部诊断命令（`jcmd`/dcmd 负责），但两者都常被包装成 MBean 暴露出来。

日常最容易混淆的是三层：

- **平台 MXBean**：JDK 已经为运行时/线程/内存/GC/类加载/操作系统注册好的标准 MBean，`java.lang:type=Memory`、`java.lang:type=Threading` 等；
- **HotSpot / JFR MXBean**：`com.sun.management:type=DiagnosticCommand`、`com.sun.management:type=HotSpotDiagnostic`、`jdk.management.jfr:type=FlightRecorder`，把 dcmd、堆转储、JFR 录制映射到 JMX；
- **业务 MBean**：应用自己注册，拿来暴露队列深度、缓存命中率、配置刷新等管理面。

<div style="text-align: center;">

![JMX 三层结构：MBean 注册到 MBeanServer，本地与远程连接器共用同一套管理模型](./img/jmx-architecture-sketch.svg)

</div>

<p style="text-align: center;">图 1. JMX 三层结构：MBean 注册到 MBeanServer，本地与远程连接器共用同一套管理模型：Instrumentation、Agent、Distributed 三层，平台 MXBean 与业务 MBean 走同一套 ObjectName 寻址。</p>

## Architecture

JMX 规范分成三层，JDK 的模块也按这三层拆分：

| 层 | 职责 | JDK 模块 / 包 |
| :-- | :-- | :-- |
| Instrumentation | 定义与实现 MBean（资源 → 属性/操作/通知） | `java.management`（`javax.management`）、`java.management.rmi` |
| Agent | MBeanServer 注册表、生命周期、平台 MXBean 与本地连接器 | `java.management`、`jdk.management`、`jdk.management.agent`、`jdk.management.jfr` |
| Distributed | 远程连接器与协议适配（RMI、本地 JMX 协议） | `java.management.rmi`（`javax.management.remote.rmi`）、`jdk.management.agent` |

`MBeanServer` 是 Agent 层的核心注册表：所有 MBean 以 `ObjectName` 为唯一键注册，客户端通过 `MBeanServerConnection` 接口做同一组操作——`getAttribute` / `setAttribute` / `invoke` / `queryNames` / `addNotificationListener`。本地直接持有 `MBeanServer`，远程持有 `JMXConnector.getMBeanServerConnection()`，两者对客户端是同一套 API。

## MBean Model

### Standard MBean vs MXBean vs DynamicMBean

- **Standard MBean**：一个接口 + 一个实现类，接口名必须是 `XxxMBean`，实现类叫 `Xxx`；属性由 `getXxx` / `setXxx` 推导，操作是接口里的非 getter/setter 方法。类型受限于 JMX 开放类型，自定义类会按序列化方式传输，远程场景有兼容性风险。
- **MXBean**：接口名 `XxxMXBean`（或实现类用 `@MXBean` 注解），JVM 自动把 Java 类型映射成**开放类型**：基本类型/`String` 直接映射，数组 ↔ `CompositeData[]`，`List`/`Map` ↔ `TabularData` 等，客户端不需要加载 MBean 的实现类。平台 MXBean 全部是这一类，跨 JVM 版本更稳定。
- **DynamicMBean**：实现 `DynamicMBean` 接口，自己在运行期返回 `MBeanInfo`、按名字处理属性/操作；`ModelMBean`（`javax.management.modelmbean`）是它的通用实现，可把任意 Java 对象包装成 MBean，适合框架集成但可读性和类型安全较弱。

`ObjectName` 的格式是 `domain:key1=value1,key2=value2`，例如 `app.queue:name=requests`。`ObjectName` 支持 `*` / `?` 通配用于 `queryNames`，但**注册时必须给出唯一、无通配的完整名字**；重复注册同名 MBean 抛 `InstanceAlreadyExistsException`。

### Lifecycle and Notifications

- `MBeanRegistration` 接口提供 `preRegister` / `postRegister` / `preDeregister` / `postDeregister` 钩子，可以在注册时校验依赖、注册成功后发布通知、注销时清理资源。
- 通知模型是 `NotificationBroadcaster` / `NotificationEmitter` + `Notification`；常用 `NotificationBroadcasterSupport` 作为基类，`sendNotification` 的序列号用于客户端去重与排序。
- 监听器在服务端线程（或调用 `sendNotification` 的线程）里同步回调，**回调里不要做慢 I/O**；`NotificationFilter` 在服务端过滤，减少远程传输。

### Registering a Custom MBean

```java
public interface QueueMetricsMBean {
    int getDepth();
    void clear();
}

public class QueueMetrics implements QueueMetricsMBean {
    private final AtomicInteger depth = new AtomicInteger();
    public int getDepth() { return depth.get(); }
    public void clear() { depth.set(0); }
}

MBeanServer mbs = ManagementFactory.getPlatformMBeanServer();
ObjectName name = new ObjectName("app.queue:name=requests");
mbs.registerMBean(new QueueMetrics(), name);

int depth = (int) mbs.getAttribute(name, "Depth");       // 由 getDepth 推导
mbs.invoke(name, "clear", new Object[0], new String[0]);
```

同一 JVM 里多个应用共享平台 MBeanServer 时，建议在 `ObjectName` 的 domain 或 property 里加应用/实例前缀，避免冲突；应用关闭时调用 `unregisterMBean`，否则 MBean 引用会一直被服务器持有，类加载器无法释放（容器/热部署场景尤其要注意）。

## Platform MXBeans

`ManagementFactory.getPlatformMBeanServer()` 返回的平台 MBeanServer 自动注册了 JDK 的 MXBean；也可以通过 `ManagementFactory.getPlatformMXBean(Class)` 直接拿到接口（本地调用，类型安全），或通过 `ManagementFactory.newPlatformMXBeanProxy(MBeanServerConnection, ObjectName, Class)` 在远程客户端拿到代理。

| ObjectName | 接口 | 看什么 |
| :-- | :-- | :-- |
| `java.lang:type=Runtime` | `RuntimeMXBean` | 启动时间、uptime、输入参数、系统属性 |
| `java.lang:type=Memory` | `MemoryMXBean` | 堆/非堆用量、`gc()`、内存通知阈值 |
| `java.lang:type=MemoryPool,name=...` | `MemoryPoolMXBean` | 各内存池的用量与阈值 |
| `java.lang:type=GarbageCollector,name=...` | `GarbageCollectorMXBean` | GC 次数、累计耗时、`GcInfo` 通知 |
| `java.lang:type=Threading` | `ThreadMXBean` | 线程数、死锁检测、CPU 时间、线程栈 |
| `java.lang:type=ClassLoading` | `ClassLoadingMXBean` | 已加载/卸载类数 |
| `java.lang:type=OperatingSystem` | `OperatingSystemMXBean` | 负载、CPU、内存、进程 CPU 时间（com.sun 扩展接口） |
| `com.sun.management:type=DiagnosticCommand` | `DiagnosticCommandMBean` | 包装 `jcmd` 诊断命令（挂在 `jdk.management`） |
| `com.sun.management:type=HotSpotDiagnostic` | `HotSpotDiagnosticMXBean` | VM 选项查询、`dumpHeap` |
| `jdk.management.jfr:type=FlightRecorder` | `FlightRecorderMXBean` | JFR 录制控制（挂在 `jdk.management.jfr`） |

几个使用边界：

- `ThreadMXBean.getThreadInfo`/`dumpAllThreads` 需要到达安全点，**频繁全量 dump 会拉高停顿**；`getAllThreadIds` + 按需查询更稳。
- `ThreadMXBean`/`OperatingSystemMXBean` 的扩展指标在 `com.sun.management` 包下（如 `getProcessCpuTime`），跨厂商 JVM 不保证存在，读取前用接口/能力判断。
- `HotSpotDiagnosticMXBean.dumpHeap` 会写盘并可能 STW，`DiagnosticCommandMBean` 的常用 dcmd 也有成本；不要把它们当低开销指标轮询。
- 平台 MXBean 的 **MBeanServer 接口与直接接口调用**共享同一份注册表；`ManagementFactory.getPlatformMBeanServer()` 第一次调用才创建，在此之前注册的业务 MBean 不受影响。

## Remote JMX

### Enabling the Agent

默认 JVM **不会**启远程 JMX。需要启动参数：

```shell
java \
  -Dcom.sun.management.jmxremote \
  -Dcom.sun.management.jmxremote.port=9999 \
  -Dcom.sun.management.jmxremote.rmi.port=9999 \
  -Dcom.sun.management.jmxremote.host=127.0.0.1 \
  -Dcom.sun.management.jmxremote.authenticate=true \
  -Dcom.sun.management.jmxremote.ssl=true \
  -jar app.jar
```

- **两个端口**：`jmxremote.port` 是 RMI Registry 的端口，`jmxremote.rmi.port` 是导出的 RMI 连接器对象端口；不固定 `rmi.port` 时会随机分配，防火墙/NAT 场景必须同时放行并配合 `-Djava.rmi.server.hostname=<外部可达地址>`。
- **默认值**：在 `ConnectorBootstrap` 的 `DefaultValues` 里，`com.sun.management.jmxremote.ssl=true`、`authenticate=true`、`local.only=true`。只写 `-Dcom.sun.management.jmxremote` 不开 port 时是本地管理代理；开了 port 却关掉认证/SSL 的写法只适合隔离网络里的临时调试。
- **口令与权限**：默认认证使用 `$JAVA_HOME/conf/management/jmxremote.password` 与 `jmxremote.access`（旧路径在 `lib/management/`）；JDK 25 支持 `com.sun.management.jmxremote.password.toHashes=true` 存哈希口令。`authenticate=true` 时缺少可读口令文件会导致 agent 启动失败。
- **配置集中管理**：`$JAVA_HOME/conf/management/management.properties` 集中放注释与默认值，`com.sun.management.config.file` 可指定自定义文件。

### Client Side

```java
JMXServiceURL url = new JMXServiceURL("service:jmx:rmi:///jndi/rmi://127.0.0.1:9999/jmxrmi");
try (JMXConnector conn = JMXConnectorFactory.connect(url, Map.of(
        JMXConnector.CREDENTIALS, new String[]{"monitorRole", "secret"}))) {
    MBeanServerConnection remote = conn.getMBeanServerConnection();
    Object v = remote.getAttribute(new ObjectName("java.lang:type=Memory"), "HeapMemoryUsage");
}
```

本地进程不需要远程连接器：`jconsole` / `jcmd` / `jstatd` 走 Attach API 或平台 MBeanServer；远程客户端必须能连到 RMI Registry 与 RMI 对象两个端口，且 `JMXServiceURL` 里的 host 是 registry 地址。

### Security Boundaries

- **认证 + TLS + 网络隔离**：JMX 远程开放的是任意 MBean 操作和通知，等于管理面；生产至少 `authenticate=true` + `ssl=true`，不要把端口暴露到公网。
- **反序列化过滤**：JMX RMI 传输的参数会反序列化，JDK 自带默认过滤器（`com.sun.management.jmxremote.serial.filter.pattern`，白名单 `java.lang.*` / `javax.management.*` 等并以 `!*` 拒绝未匹配项）。传入自定义类型做 MBean 参数时会被过滤拒绝，必须显式在 pattern 中放行；编程式 `RMIConnectorServer` 用 `jmx.remote.rmi.server.serial.filter.pattern` 配置。
- **MBean 操作本身要限权**：`MBeanPermission`/`MBeanServerPermission` 在 SecurityManager 退场后不再由 JVM 强制执行（见 [Security](/docs/CS/Java/JDK/Basic/Security.md)），访问控制要靠网络层、认证账号与 `jmxremote.access` 的 read/write 权限文件。
- **JMXMP / IIOP**：JDK 只随附 RMI 连接器与本地连接器；JMXMP 属于可选协议，需要第三方实现，IIOP 相关支持随 CORBA 在 JDK 11 移除（JEP 320）。跨防火墙需求通常用 SSH 隧道或第三方连接器，或改走管理 HTTP 接口。

## JMX vs JFR vs jcmd

| 问题 | 推荐入口 | 说明 |
| :-- | :-- | :-- |
| 现在堆用了多少、线程数、GC 次数 | 平台 MXBean（JMX） | 拉取式、低到中等频率指标，可远程 |
| 启动参数、VM 版本、某个 dcmd 输出 | `HotSpotDiagnosticMXBean` / `DiagnosticCommandMXBean` 或 `jcmd` | 本地 `jcmd` 最直接；JMX 便于集成到管理平台 |
| 低开销事件级性能剖析 | JFR（`FlightRecorderMXBean` 或 `jcmd JFR.*`） | 事件录制，不是轮询指标 |
| 自定义业务指标 | 业务 MBean | 与平台 MBean 同服务器，统一通过 JMX 客户端读取 |

## Version Baseline

- **JDK 5**：JMX 1.2 进入 JDK，`javax.management` 与平台 MBeanServer 可用；**JDK 6**：`java.lang.management` 平台 MXBean 与 `ManagementFactory` 完善。
- **JDK 9**：模块化拆分为 `java.management`、`java.management.rmi`、`jdk.management`、`jdk.management.agent`、`jdk.management.jfr`；配置文件迁到 `conf/management/`。
- **JDK 17**：SecurityManager 弃用（JEP 411），JMX 的 `MBeanPermission` 不再作为可靠沙箱边界；`jdk.management.agent` 仍随 JDK 提供。
- **JDK 25**：远程 JMX 仍默认关闭，默认 `ssl=true` / `authenticate=true` / `local.only=true`；`management.properties` 内置 RMI 反序列化白名单；JFR 与 `DiagnosticCommandMBean` 通过独立模块加载。

## Common Pitfalls

- **开了 `jmxremote.port` 就以为只开了一个端口**：RMI 还会导出随机对象端口；没设 `jmxremote.rmi.port` 时防火墙只放行 9999 会连不上，容器里还要设置 `java.rmi.server.hostname`。
- **把 `authenticate=false` / `ssl=false` 带进生产**：JMX 能调用 MBean 任意操作，等于远程管理权限；至少走内网 + 认证 + TLS，或者用隧道/只读代理。
- **自定义 MBean 参数被序列化过滤器拒绝**：默认 JMX RMI 过滤器只放行白名单包，需要把参数类型加入 `com.sun.management.jmxremote.serial.filter.pattern`，并确认 `!*` 拒绝规则。
- **ObjectName 注册冲突 / 未注销**：多实例共享平台 MBeanServer 时用实例前缀；热部署容器里不 `unregisterMBean` 会让类加载器泄漏。
- **在通知回调或 MBean 操作里做慢活**：`invoke` 在调用线程同步执行，通知回调也在发送线程；长操作会阻塞管理调用甚至业务线程，重活应异步化。
- **依赖 `com.sun.management` 扩展做跨 JVM 指标**：其他厂商/轻量 JVM 可能没有该 MXBean；用 `ManagementFactory.getPlatformMXBean` 或 `MBeanServer.isRegistered` 探测后再读。
- **把 JMX 指标当高频采样源**：`ThreadMXBean` 全量 dump、`HotSpotDiagnosticMXBean.dumpHeap`、dcmd 都有安全点/磁盘成本；高频指标用 JFR 或轻量计数器。

## Links

- [Serviceability](/docs/CS/Java/JDK/JVM/Serviceability.md) — dcmd、Attach、JFR 与 HotSpot 诊断命令
- [Security](/docs/CS/Java/JDK/Basic/Security.md) — SecurityManager 退场后的认证/反序列化边界
- [serialize](/docs/CS/Java/JDK/Basic/serialize.md) — JMX RMI 依赖的原生序列化与过滤
- [JDK](/docs/CS/Java/JDK/JDK.md) — 模块总览与版本基线
- [Tools](/docs/CS/Java/JDK/Basic/Tools.md) — `jcmd` / `jconsole` / `jstat` 等命令行工具
- [New](/docs/CS/Java/JDK/New.md) — 各版本 JEP 与模块变化

## References

1. [Java SE 25 API: javax.management](https://docs.oracle.com/en/java/javase/25/docs/api/java.management/javax/management/package-summary.html)
2. [Java SE 25 API: ManagementFactory](https://docs.oracle.com/en/java/javase/25/docs/api/java.management/java/lang/management/ManagementFactory.html)
3. [JMX Specification, Version 1.4](https://docs.oracle.com/javase/8/docs/technotes/guides/jmx/JMX_1_4_specification.pdf)
4. [Java SE 25 Management Guide](https://docs.oracle.com/en/java/javase/25/management/overview.html)
5. [OpenJDK jdk25u: jdk.management.agent](https://github.com/openjdk/jdk25u/tree/jdk-25.0.5-ga/src/jdk.management.agent/share/classes/sun/management/jmxremote)