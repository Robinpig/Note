## Introduction

Docker 的日志只有一个来源：**应用写到 stdout/stderr 的字节流**。容器不负责落盘、不负责轮转，日志由 shim 的 stdio 管道收走，交给 dockerd 的 logger 按驱动分发——默认落到宿主机的 json-file。因此"日志丢了"与"磁盘爆了"是同一套机制的两个方向：应用不写文件，daemon 负责一切。

> [!NOTE]
> 版本基线：Docker Engine **29**（29.10.2）；源码片段取自 moby 模块快照 `v2.0.0-beta.31`（Engine 29 线）。日志驱动接口与默认驱动以该版本为准。

## Two Layers: Application vs Container Logs

![日志：应用写 stdout，谁负责落盘](img/logging-pipeline.svg)

<p style="text-align: center;">图 1. 从左到右：应用写 fd 1/2 → containerd shim 收管道并把输出交给 dockerd → logger 拆行加标签 → 按所选 driver 落盘或转发。</p>

- **应用日志**：进程写 `stdout`/`stderr`。容器不该自己写 `/var/log` 再挂卷——那是虚拟机的习惯，会绕开 `docker logs` 与平台采集。
- **容器日志（daemon 侧）**：shim 持有管道，把每条输出带上时间戳与流（stdout/stderr）交给 logger；logger 做拆行、加"部分日志"标记（单行超过 16KB 时），再写后端。**一个容器只能配一个日志驱动**，但默认驱动可以和 `--log-driver` 逐容器覆盖。
- **TTY 模式**：`-t` 时没有单独 stderr，stdout/stderr 合并走 pty；日志里部分消息不再带流标记。

## Log Drivers

| 驱动 | 落点 | `docker logs` 可读 | 轮转 |
| :-- | :-- | :-- | :-- |
| `json-file`（默认） | `/var/lib/docker/containers/<id>/<id>-json.log` | 是 | 需配 `max-size`/`max-file`，**默认不轮转** |
| `local` | 同上目录的二进制格式 | 是 | 默认 20MB × 5，可配 |
| `journald` | systemd journal | 是 | 由 journald 管 |
| `syslog` | 远端/本地 syslog | 否 | 由 syslog 管 |
| `fluentd` / `gelf` / `awslogs` / `splunk` 等 | 远端 | 否 | 由远端管 |
| `none` | 丢弃 | 否 | — |

`docker logs` 只对"支持读日志"的驱动有效（json-file、local、journald 以及支持 dual logging 的驱动）。用远端驱动后 `docker logs` 为空是预期行为，不是 bug。

除内置驱动外，日志驱动也可以是 v1/v2 插件：daemon 把日志写进 `/run/docker/logging/<id>` 的 FIFO，由插件进程读取并转发；插件读得慢或不读，FIFO 写满后容器写 stdout/stderr 会被阻塞。插件模型与排障见 [Docker 插件](/docs/CS/Container/Docker/plugins.md)。

## Rotation: Configure It or Disk Fills

默认 json-file **不轮转**，长期运行的容器会把 `/var/lib/docker` 写满。两种配法：

```json
// /etc/docker/daemon.json —— 对之后新建的容器生效
{
  "log-driver": "json-file",
  "log-opts": { "max-size": "50m", "max-file": "3" }
}
```

```bash
# 逐容器覆盖
docker run -d --log-driver local --log-opt max-size=20m --log-opt max-file=3 nginx
```

- `max-size` 是单文件上限，`max-file` 是文件数（含当前文件）；轮转时旧文件被截断或删除。
- 改 `daemon.json` 需要重启 dockerd，且**只影响之后创建的容器**；已有容器要重建。
- `local` 驱动更省 inode、默认就带轮转，新环境可以优先考虑。

## Dual Logging

对支持"读日志"的驱动（json-file、local、journald 及部分插件），dockerd 在送往远端的同时保留一份本地缓存：`docker logs` 直接读本地，日志系统故障时仍能排障。这是 `daemon/logger` 里 proxy 驱动做的事——把远端驱动包一层，内部的 ring buffer 承接读请求。日志消息对象本身来自池化复用，避免高频日志时反复分配：

```go
// moby daemon/logger/logger.go
// PutMessage puts the specified message back n the message pool.
// The message fields are reset before putting into the pool.
func PutMessage(msg *Message) {
	msg.reset()
	messagePool.Put(msg)
}
```

（原注释中的 "n" 为上游原文拼写。）

## Inside json-file: Line Framing

json-file 驱动把每条 `Message` 序列化成一行 JSON（`log`/`stream`/`time` + 自定义标签），写完把消息还给内存池：

```go
// moby daemon/logger/jsonfilelog/jsonfilelog.go
func (l *JSONFileLogger) Log(msg *logger.Message) (err error) {
	defer func() {
		if err == nil {
			logger.PutMessage(msg)
		}
	}()

	buf := buffersPool.Get().(*bytes.Buffer)
	buf.Reset()
	defer buffersPool.Put(buf)

	if err := marshalMessage(msg, l.extra, buf); err != nil {
		return err
	}

	return l.writer.WriteLogEntry(msg.Timestamp, buf.Bytes())
}

func marshalMessage(msg *logger.Message, extra json.RawMessage, buf *bytes.Buffer) error {
	logLine := msg.Line
	if msg.PLogMetaData == nil || (msg.PLogMetaData != nil && msg.PLogMetaData.Last) {
		logLine = append(msg.Line, '\n')
	}
	err := (&jsonlog.JSONLogs{
		Log:      logLine,
		Stream:   msg.Source,
		Created:  msg.Timestamp,
		RawAttrs: extra,
	}).MarshalJSONBuf(buf)
	if err != nil {
		return errors.Wrap(err, "error writing log message to buffer")
	}
	err = buf.WriteByte('\n')
	return errors.Wrap(err, "error finalizing log buffer")
}
```

两个细节值得记住：`PLogMetaData` 非空表示这是被切分的超长行，只有最后一段补换行；`WriteLogEntry` 由 `loggerutils` 的写文件器负责，**轮转判定就在每次写入里**（所以 `max-size` 没有独立线程，不写日志就不轮转）。`msg.Line` 是直接追加的切片，因此消息对象必须池化复用并 `reset`。

## Reading and Troubleshooting

```bash
docker logs --tail 100 -f --timestamps <c>
docker inspect <c> --format '{{.HostConfig.LogConfig.Type}} {{.HostConfig.LogConfig.Config}}'
docker info --format '{{.LoggingDriver}}'
ls -lh /var/lib/docker/containers/<id>/*-json.log
```

- **`docker logs` 报 "configured logging driver does not support reading"**：驱动是远端类型；要读本地就去宿主文件，或在部署时启用支持缓存的驱动。
- **日志重复**：应用自己写文件又同时写 stdout，或重定向配置错误（`2>&1` 重复）。容器里只保留一条输出路径。
- **日志截断**：单行超 16KB 会被拆成 partial 消息，`docker logs` 会拼回去，但直接读 json 文件时能看到 `"partial":true` 的中间行。
- **时间戳来源不同**：docker logs 的 `--timestamps` 是 daemon 收到日志的时间，不是应用写的业务时间；跨机排障请应用侧自带时间。

## Production Practices

**driver 选型**：

| 场景 | 推荐 | 理由 |
| :-- | :-- | :-- |
| 单机 / 小规模、需 `docker logs` | `json-file`（带轮转）或 `local` | `local` 更省空间与 inode，默认自带轮转；`json-file` 文本可读可直接 grep |
| 宿主已有 systemd 日志栈 | `journald` | 统一 `journalctl -u docker` 与容器日志，集中转发由 journald 做 |
| 已有日志平台（ELK/Loki/云日志） | 远端驱动，或干脆只读 stdout 由节点采集器（Fluent Bit/Vector/promtail）抓 | 远端驱动把网络故障风险带进日志写入路径；节点采集器与容器解耦 |
| 性能敏感、不需要 `docker logs` | `none` 或节点采集器 | 去掉落盘与 JSON 序列化开销 |

**防阻塞**：远端驱动（fluentd/syslog/gelf）在接收端不可用时会让写入阻塞，进而反压应用进程的 `write(1)`。生产若用远端驱动，给容器加阻塞保护的参数或改用节点采集器：

```json
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "50m",
    "max-file": "5",
    "mode": "non-blocking",
    "max-buffer-size": "8m",
    "tag": "{{.Name}}|{{.ImageName}}"
  }
}
```

- **`mode=non-blocking` + `max-buffer-size`**：daemon 侧缓冲满了就丢日志，而不是卡住应用；代价是可能丢日志，要配合平台侧日志量告警。
- **`tag`**：多容器集中收集时给日志打来源标签；不要用 `{{.FullID}}` 这类难读字段。
- **轮转基线**：所有节点统一在 `daemon.json` 里设 `max-size`/`max-file`，只对之后新建的容器生效，存量容器要重建；`local` 驱动默认 20MB×5，可显式写成 `max-size=20m`。

**格式约定**：应用输出单行 JSON（每条日志一行），时间戳用 UTC ISO-8601，级别/请求 ID 作为字段；多行堆栈通过结构化字段而非物理多行输出，否则 JSON 文件的每行一条与采集器的多行合并规则都会出问题。不要把密钥、Cookie、完整请求体写进 stdout——日志一旦离开容器就可能进入不可控的采集链路。

**容量与告警**：`/var/lib/docker/containers` 体积纳入监控；`docker info` 看当前默认 driver；daemon 自身日志走 `journalctl -u docker`，用它排查日志驱动报错（驱动初始化失败时容器会创建失败而不是静默丢弃）。

**集中采集的两种拓扑**：节点采集器（DaemonSet / systemd 服务读 `/var/lib/docker/containers/*/*-json.log` 或 journald）不侵入容器运行，换采集端不用重建容器；驱动直连远端少一跳但把可用性耦合进容器生命周期。K8s 环境统一走节点采集 + OTLP 上报，见 [k8s Observability](/docs/CS/Container/k8s/Observability.md)。

## Pitfalls

- **日志驱动不可热切换**：容器创建时定死，换驱动=重建容器。
- **`docker logs` 不是持久化方案**：只保留在本地（或缓存），机器重建即丢；合规与审计要接远端或日志平台。
- **容器日志与 K8s 的关系**：K8s 下 kubelet 读 `/var/log/pods`（由 CRI 写，runc 以外运行时路径不同），`kubectl logs` 背后是同一类 stdout 约定，见 [k8s Observability](/docs/CS/Container/k8s/Observability.md)。

## Reading Order

- 占盘与清理：读 [Docker 存储](/docs/CS/Container/Docker/storage.md)。
- 接收端与平台侧：读 [k8s Observability](/docs/CS/Container/k8s/Observability.md)。
- 日志里的敏感信息：读 [Docker 安全](/docs/CS/Container/Docker/security.md) 的 secret 一节。

## Links

- [容器化枢纽页](/docs/CS/Container/Container.md)
- [Docker 存储](/docs/CS/Container/Docker/storage.md)
- [Docker CLI](/docs/CS/Container/Docker/cli.md)
- [Docker 性能](/docs/CS/Container/Docker/performance.md)
- [k8s Observability](/docs/CS/Container/k8s/Observability.md)
- [Docker 安全](/docs/CS/Container/Docker/security.md)

## References

1. [Logging — Docker Docs](https://docs.docker.com/engine/logging/)
2. [Configure logging drivers — Docker Docs](https://docs.docker.com/engine/logging/configure/)
3. [Docker Engine 29 release notes](https://docs.docker.com/engine/release-notes/29/)
4. [moby/moby daemon/logger](https://github.com/moby/moby/tree/master/daemon/logger)
5. [12-Factor App: Logs](https://12factor.net/logs)