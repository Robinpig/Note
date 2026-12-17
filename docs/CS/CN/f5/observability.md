## Introduction

BIG-IP 的可观测性分三层，与 nginx 的「access_log + error_log + stub_status」是**不同的切分方式**：nginx 按日志文件切，BIG-IP 按**模块**切，每层的能力与采集方式都不同。这一页给出一份可直接落地的采集方案。

## Three Layers

| 层 | 数据源 | 内容 | 典型消费方 |
| :-- | :-- | :-- | :-- |
| **Syslog** | `/var/log/<module>` | 事件与错误日志 | ELK / Loki / Splunk |
| **Statistics** | `tmsh show sys traffic` 等 | 计数器、连接数、速率 | Prometheus exporter / 监控 |
| **iStats** | HTTP API | 细粒度时间序列计数器 | 长期趋势分析 |

在 **BIG-IP Next** 上这三层被统一到 **OpenTelemetry 遥测流**——原生支持 Splunk、Grafana 等第三方后端，无需额外部署采集器。

## Syslog

### Module Log Files

| 路径 | 内容 |
| :-- | :-- |
| `/var/log/ltm` | LTM 主日志（virtual server、pool、profile 相关事件） |
| `/var/log/apm` | APM 会话与策略日志 |
| `/var/log/asm` | ASM 攻击与学习日志 |
| `/var/log/afm` | AFM 防火墙日志 |
| `/var/log/httpd` | Web 管理界面与 iControl REST 访问日志 |
| `/var/log/guts` | 内部框架日志（排障时偶尔有用） |
| `/var/log/syslog` | 系统级消息 |

### Remote Syslog

```shell
tmsh create sys syslog remote-server 10.0.0.10 remote-port 514
tmsh modify sys syslog syslog-settings include remote
```

> [!NOTE]
> **`/var/log/ltm` 默认不记全量流量事件**——它记的是状态变化与错误。要看请求级别的流量，得看 APM 的访问日志（`apm-profile access-log`）或 ASM 的请求日志，而不是 `ltm`。这与 nginx 的 access_log 是完全不同的位置。

### Log Filters

新一代 TMOS 支持 **Log Manager** 角色与 log filter / destination / publisher 三层对象，可以按条件过滤后再外发，避免无用日志淹没 SIEM。**17.0.0 新增了 Log Manager 角色**——它类似 Auditor（可查看所有配置数据），但额外允许修改系统日志配置（创建 filter、destination、publisher），且可访问所有 partition。

## Statistics

```shell
# 系统级：连接数、CPS、流量
tmsh show sys traffic

# LTM：每个 virtual server / pool 的统计
tmsh show ltm stat

# 单个对象
tmsh show ltm stat virtual vs_https
tmsh show ltm stat pool pool_app

# 硬件与性能
tmsh show sys hardware
tmsh show sys performance
```

`show sys traffic` 的关键字段：

| 字段 | 含义 |
| :-- | :-- |
| `Current Connections` | 当前连接数 |
| `Connections Per Second` | CPS |
| `Bits Per Second` | 吞吐 |
| `Total Connections` | 累计连接 |
| `Persistence Entries` | 持久化表条目数 |
| `Syncookies Accepted` | SYN cookie 触发次数（说明 SYN flood 防护在起作用） |

> [!TIP]
> **`Persistence Entries` 是个被忽视但极有价值的指标**：它持续增长说明持久化表在膨胀（内存增长 + 命中率下降），需要检查 timeout 配置。

## iStats

iStats 是 HTTP API 暴露的细粒度统计接口：

```bash
# 启用
tmsh modify sys sysdb setting sysdb.stats.memlimit 256

# 取样（返回 JSON 计数器树）
curl -k -u admin:password \
  "https://bigip.example.com/mgmt/tm/sys/stats?$select=..."
```

iStats 适合**高频采样 + 长期趋势**场景：每秒或每分钟拉一次，写入时序库。它的价值在于颗粒度远超 `show sys traffic` 的聚合值。

> [!WARNING]
> **iStats 采样本身有开销**（`stats.memlimit` 限制了内存占用）。高频采样会影响控制面性能，生产环境要设定采样间隔与 memlimit 的平衡。

## Prometheus Integration

F5 官方提供 Prometheus exporter（GitHub 上的 `F5Networks/f5-bigip-exporter`），把 BIG-IP 指标转成 Prometheus 格式：

```yaml
scrape_configs:
  - job_name: 'bigip'
    static_configs:
      - targets: ['bigip-a.example.com', 'bigip-b.example.com']
```

它采集的指标来源就是 iStats 与 `show sys traffic` 的等价数据。

**BIG-IP Next 侧**不需要 exporter——OpenTelemetry 遥测流可以直接推到 Grafana 等后端。

## APM Session Reporting

APM 有独立的报表体系，不在 syslog 里：

- **Session Reports**（`apm report`）——按用户、策略、时间统计会话数与时长；
- **Session Record**——每次访问的详细记录（哪个 policy item、哪个分支、什么结果）；
- **Access Log**——可配置字段的访问日志，是 APM 场景下最接近 nginx access_log 的东西。

排障「用户为什么被踢回登录页」时，看 Session Record 比看 syslog 有效得多。

## ASM Reporting

ASM 的观测同样独立：

- **Charts / Violations**——按 violation 类型统计攻击与合法流量；
- **Traffic Learning** 界面——学习建议的接受/拒绝历史；
- **`/var/log/asm`**——攻击事件明细，含 Support ID。

**Support ID 是排障的钥匙**：客户端被阻断时页面上的 Support ID 对应服务端日志里的同一条记录，能直接定位到具体 violation 与具体请求。

## NGINX 对照

| 维度 | nginx | BIG-IP |
| :-- | :-- | :-- |
| 访问日志 | `access_log`（格式可自定义） | APM access-log / ASM 请求日志（按模块） |
| 错误日志 | `error_log`（级别可控） | `/var/log/<module>` 多个文件 |
| 状态指标 | `stub_status`（仅 7 个计数器） | `show sys traffic` + iStats（数百计数器） |
| 长期趋势 | 需外接 exporter | iStats / Prometheus exporter / OTel 流 |
| 会话级可观测 | 无（需日志分析） | APM Session Record（内置） |
| 攻击可观测 | 无（需外接 WAF 日志） | ASM Charts + Support ID |

**结论**：nginx 的可观测性是「日志 + 少量计数器」，BIG-IP 是「事件 + 计数器 + 会话记录 + 报表」四层。代价是配置复杂度与资源开销。

## Practical Setup

一套够用的采集方案：

```
1. 远程 syslog → 所有 /var/log/ltm、apm、asm 事件
2. Prometheus exporter → 指标（连接数、CPS、吞吐、持久化条目数）
3. APM Session Report → 用户侧排障
4. iStats（低频）→ 长期趋势与容量分析
```

告警项建议：

| 指标 | 阈值参考 | 含义 |
| :-- | :-- | :-- |
| `Current Connections` | 设备额定值的 70% | 容量逼近 |
| `Connections Per Second` | 持续高位 | 吞吐压力 |
| `Persistence Entries` | 持续单调增长 | 持久化表膨胀 |
| `Syncookies Accepted` | 突然升高 | 正在遭受 SYN flood |
| ASM `Block` 事件数 | 突增 | 正在被攻击 |

## Links

- [F5 目录枢纽](/docs/CS/CN/f5/f5.md)
- [API and Automation](/docs/CS/CN/f5/api.md)
- [Troubleshooting](/docs/CS/CN/f5/troubleshooting.md)
- [nginx log](/docs/CS/CN/nginx/log.md)

## References

1. [New Features in BIG-IP Version 17.0.0](https://www.f5.com/v170)
2. [BIG-IP Next — Next-Generation Application Services (F5 PDF)](https://www.f5.com/content/dam/f5/corp/global/pdf/company/federal-symposium-2024-track5-f5-next-gen-application-services-with-big-ip-next.pdf)
3. [BIG-IP LTM Concepts — Local Traffic Manager](https://support.f5.com/kb/en-us/products/big-ip_ltm/manuals/product/ltm-concepts-11-6-0/)
4. [BIG-IP ASM — Learning and Blocking Settings](https://support.f5.com/kb/en-us/products/big-ip_asm/manuals/product/asm-implementations-13-0-0/)
