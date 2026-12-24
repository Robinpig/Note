# Dubbo QoS: The In-Process Command Console

## Introduction

QoS 是 Dubbo 进程内的运维控制台：一个独立端口、两种接入协议（HTTP 与 Telnet）、一套 SPI 命令。
它不属于业务链路，也不属于 Metrics——它只负责「让人能在进程外问一句、改一下」。

<div style="text-align: center;">

![QoS 控制台的起停与分流](./img/dubbo-qos-topology.svg)

</div>

<p style="text-align: center;">图 1. QoS 控制台：Protocol 包装器起服务，首字节决定走 HTTP 还是 Telnet，两条管线汇到同一套命令。</p>

## Source Baseline

| 模块 | 内容 |
| :--- | :--- |
| `dubbo-qos-api` | 契约：`BaseCommand`、`Cmd`、`CommandContext`、`PermissionLevel`、`QosConfiguration` |
| `dubbo-qos` | 实现：Netty server、两条管线、41 个命令、探针、`QosProtocolWrapper` |
| 命令扩展文件 | `META-INF/dubbo/internal/org.apache.dubbo.qos.api.BaseCommand`，命令名即扩展名 |

`QosProtocolWrapper` 是 `Protocol` 的包装器（`@Activate(order = 200)`），它不改变任何 RPC 行为，只在 `export` / `refer` 时顺手把控制台拉起来。

## Startup: Started by the First export / refer

```java
private void startQosServer(URL url, boolean isServer) throws RpcException {
    boolean qosCheck = url.getParameter(QOS_CHECK, false);

    try {
        if (!hasStarted.compareAndSet(false, true)) {
            return;
        }

        boolean qosEnable = url.getParameter(QOS_ENABLE, true);
        if (!qosEnable) {
            logger.info("qos won't be started because it is disabled. "
                    + "Please check dubbo.application.qos.enable is configured either in system property, "
                    + "dubbo.properties or XML/spring-boot configuration.");
            return;
        }

        String host = url.getParameter(QOS_HOST);
        int port = url.getParameter(QOS_PORT, QosConstants.DEFAULT_PORT);
        boolean acceptForeignIp = Boolean.parseBoolean(url.getParameter(ACCEPT_FOREIGN_IP, "false"));
        String acceptForeignIpWhitelist = url.getParameter(ACCEPT_FOREIGN_IP_WHITELIST, StringUtils.EMPTY_STRING);
        String anonymousAccessPermissionLevel =
                url.getParameter(ANONYMOUS_ACCESS_PERMISSION_LEVEL, PermissionLevel.PUBLIC.name());
        String anonymousAllowCommands = url.getParameter(ANONYMOUS_ACCESS_ALLOW_COMMANDS, StringUtils.EMPTY_STRING);
        Server server = frameworkModel.getBeanFactory().getBean(Server.class);

        if (server.isStarted()) {
            return;
        }

        server.setHost(host);
        server.setPort(port);
        server.setAcceptForeignIp(acceptForeignIp);
        server.setAcceptForeignIpWhitelist(acceptForeignIpWhitelist);
        server.setAnonymousAccessPermissionLevel(anonymousAccessPermissionLevel);
        server.setAnonymousAllowCommands(anonymousAllowCommands);
        server.start();
```

这段代码决定了四条行为特征：

1. **只启动一次**：`hasStarted.compareAndSet(false, true)`，之后任何 `export` / `refer` 都直接返回。
2. **默认开启**：`qos.enable` 不配就是 `true`——很多团队以为它默认关闭，其实是「默认开、但只监听本地」。
3. **默认只允许本机**：`qos.accept.foreign.ip` 默认 `false`，远程访问要显式打开或配白名单。
4. **`qos.check` 决定失败姿态**：`false` 时启动失败只打警告；`true` 时在 `export` 阶段直接抛 `RpcException`。

Spring Boot 应用还有第二个入口：`/actuator/dubbo/{command}` 把同一套命令搬到 HTTP 上，但只放行 `management.endpoint.dubbo.<command>.enabled` 白名单里的命令，默认只有 `ready` / `startup` / `live`。装配与白名单细节见 [SpringBoot](/docs/CS/Framework/Dubbo/SpringBoot.md)。

## One Port, Two Protocols

控制台只有一个端口（默认 22222）。连接进来后先读一个字节判断协议，再二选一挂管线：

```java
final int magic = in.getByte(in.readerIndex());

ChannelPipeline p = ctx.pipeline();
p.addLast(new ForeignHostPermitHandler(qosConfiguration));
if (isHttp(magic)) {
    // no welcome output for http protocol
    if (welcomeFuture != null && welcomeFuture.isCancellable()) {
        welcomeFuture.cancel(false);
    }
    p.addLast(new HttpServerCodec());
    p.addLast(new HttpObjectAggregator(1048576));
    p.addLast(new HttpProcessHandler(frameworkModel, qosConfiguration));
    p.remove(this);
```

```java
private static boolean isHttp(int magic) {
    return magic == 'G' || magic == 'P';
}
```

两条管线的差别不只是编解码：

| 维度 | HTTP | Telnet |
| :--- | :--- | :--- |
| 命令怎么传 | 路径段即命令名，GET 用查询参数、POST 用 body | 一行一条命令，空格分参数 |
| 帧限制 | `HttpObjectAggregator(1MB)` | `LineBasedFrameDecoder(2048)` |
| 空闲处理 | 执行完即断开 | 5 分钟空闲断开 |
| 欢迎语 | 不输出 | 500ms 后输出 welcome 与 `dubbo>` |

## Command Model

命令是 `BaseCommand` 的 SPI 扩展，名字就是扩展名。完整清单如下：

```properties
online=org.apache.dubbo.qos.command.impl.Online
onlineApp=org.apache.dubbo.qos.command.impl.OnlineApp
onlineInterface=org.apache.dubbo.qos.command.impl.OnlineInterface
help=org.apache.dubbo.qos.command.impl.Help
quit=org.apache.dubbo.qos.command.impl.Quit
ls=org.apache.dubbo.qos.command.impl.Ls
offline=org.apache.dubbo.qos.command.impl.Offline
offlineApp=org.apache.dubbo.qos.command.impl.OfflineApp
offlineInterface=org.apache.dubbo.qos.command.impl.OfflineInterface
ready=org.apache.dubbo.qos.command.impl.Ready
startup=org.apache.dubbo.qos.command.impl.Startup
live=org.apache.dubbo.qos.command.impl.Live
version=org.apache.dubbo.qos.command.impl.Version
publishMetadata=org.apache.dubbo.qos.command.impl.PublishMetadata
cd=org.apache.dubbo.qos.command.impl.ChangeTelnet
count=org.apache.dubbo.qos.command.impl.CountTelnet
pwd=org.apache.dubbo.qos.command.impl.PwdTelnet
invoke=org.apache.dubbo.qos.command.impl.InvokeTelnet
select=org.apache.dubbo.qos.command.impl.SelectTelnet
ps=org.apache.dubbo.qos.command.impl.PortTelnet
shutdown=org.apache.dubbo.qos.command.impl.ShutdownTelnet
enableDetailProfiler=org.apache.dubbo.qos.command.impl.EnableDetailProfiler
disableDetailProfiler=org.apache.dubbo.qos.command.impl.DisableDetailProfiler
enableSimpleProfiler=org.apache.dubbo.qos.command.impl.EnableSimpleProfiler
disableSimpleProfiler=org.apache.dubbo.qos.command.impl.DisableSimpleProfiler
setProfilerWarnPercent=org.apache.dubbo.qos.command.impl.SetProfilerWarnPercent
getRouterSnapshot=org.apache.dubbo.qos.command.impl.GetRouterSnapshot
getEnabledRouterSnapshot=org.apache.dubbo.qos.command.impl.GetEnabledRouterSnapshot
enableRouterSnapshot=org.apache.dubbo.qos.command.impl.EnableRouterSnapshot
disableRouterSnapshot=org.apache.dubbo.qos.command.impl.DisableRouterSnapshot
getRecentRouterSnapshot=org.apache.dubbo.qos.command.impl.GetRecentRouterSnapshot
loggerInfo=org.apache.dubbo.qos.command.impl.LoggerInfo
switchLogger=org.apache.dubbo.qos.command.impl.SwitchLogger
switchLogLevel=org.apache.dubbo.qos.command.impl.SwitchLogLevel
serializeCheckStatus=org.apache.dubbo.qos.command.impl.SerializeCheckStatus
serializeWarnedClasses=org.apache.dubbo.qos.command.impl.SerializeWarnedClasses
getConfig=org.apache.dubbo.qos.command.impl.GetConfig
getAddress=org.apache.dubbo.qos.command.impl.GetAddress
gracefulShutdown=org.apache.dubbo.qos.command.impl.GracefulShutdown
metrics_default=org.apache.dubbo.qos.command.impl.DefaultMetricsReporterCmd
getOpenAPI=org.apache.dubbo.qos.command.impl.GetOpenAPI
```

命令的元信息写在 `@Cmd` 注解上：`name`、`summary`、`example`、`sort`，以及最关键的 `requiredPermissionLevel`（默认 `PROTECTED`）。

`PermissionLevel` 是四级枚举：`PUBLIC(1)`、`PROTECTED(2)`、`PRIVATE(3)`、`NONE`（保留值，表示任何命令都不许访问）。等级按数值比较：匿名等级大于等于命令所需等级才放行。

## Permission Model

鉴权只在「允许匿名访问」时才走检查器，检查器本身也是 SPI（`qosPermissionChecker`），默认实现看两件事：匿名等级与显式允许的命令清单。

```java
if (commandContext.isAllowAnonymousAccess()) {
    PermissionChecker permissionChecker = DefaultAnonymousAccessPermissionChecker.INSTANCE;
    try {
        permissionChecker = frameworkModel
                .getExtensionLoader(PermissionChecker.class)
                .getExtension(QosConstants.QOS_PERMISSION_CHECKER);
    } catch (Throwable throwable) {
        // can't find valid custom permissionChecker
    }

    final Cmd cmd = command.getClass().getAnnotation(Cmd.class);
    final PermissionLevel cmdRequiredPermissionLevel = cmd.requiredPermissionLevel();

    if (!permissionChecker.access(commandContext, cmdRequiredPermissionLevel)) {
        logger.info(
                "[Dubbo QoS] Command Deny to access. Command: " + commandContext.getCommandName() + ", Args: "
                        + Arrays.toString(commandContext.getArgs()) + ", Required Permission Level: "
                        + cmdRequiredPermissionLevel + ", Remote Address: "
                        + remoteAddress);
        throw new PermissionDenyException(commandContext.getCommandName());
```

配置项（新旧两套名字都认）：

```java
String QOS_ENABLE = "qos.enable";

String QOS_CHECK = "qos.check";

String QOS_HOST = "qos.host";

String QOS_PORT = "qos.port";

String ACCEPT_FOREIGN_IP = "qos.accept.foreign.ip";

String ACCEPT_FOREIGN_IP_WHITELIST = "qos.accept.foreign.ip.whitelist";

String ANONYMOUS_ACCESS_PERMISSION_LEVEL = "qos.anonymous.access.permission.level";

String ANONYMOUS_ACCESS_ALLOW_COMMANDS = "qos.anonymous.access.allow.commands";

String QOS_ENABLE_COMPATIBLE = "qos-enable";

String QOS_HOST_COMPATIBLE = "qos-host";

String QOS_PORT_COMPATIBLE = "qos-port";

String ACCEPT_FOREIGN_IP_COMPATIBLE = "qos-accept-foreign-ip";

String ACCEPT_FOREIGN_IP_WHITELIST_COMPATIBLE = "qos-accept-foreign-ip-whitelist";

String ANONYMOUS_ACCESS_PERMISSION_LEVEL_COMPATIBLE = "qos-anonymous-access-permission-level";
```

| 配置 | 默认 | 语义 |
| :--- | :--- | :--- |
| `qos.enable` / `qos-enable` | `true` | 是否启动控制台 |
| `qos.check` | `false` | 启动失败是否让 export 失败 |
| `qos.host` / `qos-host` | 空 | 监听地址 |
| `qos.port` / `qos-port` | `22222` | 监听端口 |
| `qos.accept.foreign.ip` | `false` | 是否接受非本机来源 |
| `qos.accept.foreign.ip.whitelist` | 空 | 支持单个 IP 与 CIDR |
| `qos.anonymous.access.permission.level` | `PUBLIC` | 匿名访问可达的最高等级 |
| `qos.anonymous.access.allow.commands` | 空 | 匿名可执行命令白名单 |

## Probes

`ready` / `live` / `startup` 三个命令背后是两组探针扩展点：

- `ReadinessProbe`：`deployer`（部署器是否就绪）、`provider`（是否有服务在提供）。
- `StartupProbe`：`bootstrap`（启动流程是否走完）。

HTTP 模式下路径就是命令名，所以 `/ready`、`/live`、`/startup` 可以直接给 Kubernetes 探针用；返回体是纯文本，不要指望 JSON。

<div style="text-align: center;">

![命令清单的五组](./img/dubbo-qos-commands.svg)

</div>

<p style="text-align: center;">图 2. 命令清单：生命周期、观测、诊断、集成、交互五组，名字即扩展名。</p>

## Command Inventory

| 组 | 命令 | 用途 |
| :--- | :--- | :--- |
| 生命周期 | `offline` / `online`（含 `App` / `Interface` 变体） | 摘流与恢复，按应用或按接口粒度 |
| 生命周期 | `ready` / `live` / `startup` | 探针 |
| 生命周期 | `shutdown` / `gracefulShutdown` | 直接停 / 优雅停 |
| 观测 | `ls` / `ps` / `getConfig` / `getAddress` / `version` / `loggerInfo` | 看服务、看端口、看配置、看版本 |
| 诊断 | `enableSimpleProfiler` / `enableDetailProfiler` / `setProfilerWarnPercent` | 调用耗时采样 |
| 诊断 | `enableRouterSnapshot` / `getRouterSnapshot` / `getRecentRouterSnapshot` | 路由快照，定位「为什么选不到实例」 |
| 诊断 | `serializeCheckStatus` / `serializeWarnedClasses` | 序列化白名单状态与告警类 |
| 集成 | `metrics_default` / `publishMetadata` / `getOpenAPI` | 对接 Metrics、元数据、OpenAPI |
| 交互 | `help` / `quit` / `cd` / `pwd` / `count` / `invoke` / `select` | Telnet 时代的交互命令 |
| 交互 | `switchLogger` / `switchLogLevel` | 运行期换日志实现与级别 |

## Boundaries

- **与 Metrics 的边界**：QoS 只「给数」，不做聚合；`metrics_default` 是把当前指标打出来，采集仍在 `dubbo-metrics`。
- **与 Governance 的边界**：`offline` 只改注册状态，真正排空在途请求靠停机流程；`gracefulShutdown` 才是把两者串起来的入口。
- **与 Auth 的边界**：QoS 的权限模型只保护命令台本身，不参与业务鉴权。

## Pitfall List

| 常见说法 | 3.3.6 的真实情况 | 后果 |
| :--- | :--- | :--- |
| 「QoS 默认关闭」 | `qos.enable` 默认 `true`，只是默认只监听本机 | 以为没开，其实端口已在 |
| 「QoS 会另起一个 Dubbo 端口」 | 它是独立 Netty server，与业务端口无关 | 端口规划漏算 22222 |
| 「打开 `accept.foreign.ip` 就安全了」 | 还要看匿名等级与命令白名单 | 远程可执行 `shutdown` |
| 「`qos.check` 是检查命令权限」 | 它是「启动失败是否抛异常」 | 配错后启动期直接失败 |
| 「`offline` 会等在途请求结束」 | 只改注册状态，不等 | 摘流后仍有请求打进来 |
| 「HTTP 访问要带 JSON body」 | 命令名走路径，参数走查询串或表单 | 请求被当成未知命令 |
| 「`ready` 返回 JSON」 | 纯文本 | 探针解析失败 |

## Links

- [Dubbo](/docs/CS/Framework/Dubbo/Dubbo.md)
- [Governance](/docs/CS/Framework/Dubbo/Governance.md)
- [Metrics](/docs/CS/Framework/Dubbo/Metrics.md)
- [Auth](/docs/CS/Framework/Dubbo/Auth.md)
- [Rest](/docs/CS/Framework/Dubbo/Rest.md)
- [Protocol](/docs/CS/Framework/Dubbo/Protocol.md)

## References

1. [Apache Dubbo 3 官方文档](https://cn.dubbo.apache.org/zh-cn/overview/what/)
2. [dubbo-qos 源码](https://github.com/apache/dubbo/tree/3.3/dubbo-plugin/dubbo-qos)
