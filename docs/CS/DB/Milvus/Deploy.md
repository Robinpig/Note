## Introduction

本页回答一个很具体的问题：把 Milvus v3.0.8 按生产可用的方式跑起来，需要装哪些东西、先装哪个、每个开关的默认值是什么、以及踩坑时该看哪里。

> 基线与全目录一致：**Milvus v3.0.8**（`5cb562ac`，2026-12-16），依赖口径取 `go.mod` 与 `configs/milvus.yaml`——etcd **v3.5.33**、Woodpecker **v0.1.50**、Go 1.26.9。官方 standalone compose 钉的是 `milvusdb/milvus:v3.0.7`，落后基线一个补丁，下文会分别标注「compose 实际值」与「基线值」，不要混用。

2.4 时代的部署资料在 3.0 上会连组件数量都不对：`IndexCoord` / `IndexNode` 已并入 MixCoord / DataNode，落盘统一到 StreamingNode，四协调者合成一个进程。所以本页不给「照抄 2.x compose 改版本号」的路线，而是按 3.0 的角色模型重排。

## Deployment Matrix

| 形态 | 进程装配 | 外部依赖 | 适用 | 本页章节 |
| --- | --- | --- | --- | --- |
| Milvus Lite | Python 进程内嵌 | 仅本地文件 | 原型、Notebook | 不出现在这里 |
| Standalone | 全部角色一个容器 | etcd + 对象存储（WAL 可落 rocksmq） | 验证、小规模生产 | §1 |
| Cluster | 角色独立进程，可横向扩 | etcd + 对象存储 + 稳定 WAL 后端 | 生产 | §4 |

三条依赖的定位不要搞混：**etcd 存元数据**（collection、segment、channel、WAL 选择结果），**对象存储存字节**（binlog、索引、manifest），**WAL 后端存变更流**（可以是 rocksmq、Pulsar、Kafka、Woodpecker 四者之一）。三者缺一，Milvus 起不来；三者的容量与延迟分别决定协调者节奏、查询成本与写入吞吐。

## 1. Official Compose Walkthrough

v3.0.8 的官方单机编排有四个服务，顺序即依赖顺序：

| 服务 | 镜像（compose 实际值） | 作用 |
| --- | --- | --- |
| `milvus-volume-init` | `milvusdb/milvus:v3.0.7` | 一次性容器，修正 `/var/lib/milvus` 属主后退出 |
| `etcd` | `quay.io/coreos/etcd:v3.5.25` | 元数据 KV |
| `minio` | `milvusdb/minio:RELEASE.2024-12-18T13-15-44Z` | 对象存储 |
| `standalone` | `milvusdb/milvus:v3.0.7` | 全部角色 |

### 1.1 The Volume Init Container

这是 3.0 才出现的服务，值得单独说清楚：镜像现在以非 root 用户 `milvus` 运行，而宿主卷目录通常是 root 所有，直接启动会写不进去。`milvus-volume-init` 以 `user: "0:0"`、`network_mode: none`、`read_only: true` 跑一段 shell：

```yaml
uid="$(id -u milvus)"; gid="$(id -g milvus)"
marker="/var/lib/milvus/.milvus-volume-owner-${uid}-${gid}"
if [ ! -e "${marker}" ]; then
  chown -R "${uid}:${gid}" /var/lib/milvus
  touch "${marker}"; chown "${uid}:${gid}" "${marker}"
fi
```

两个工程含义：第一，属主修正**只做一次**，靠 marker 文件去重，所以从别的机器拷来的数据卷如果属主变了，要删掉 `.milvus-volume-owner-*` 让迁移重跑；第二，`standalone` 用 `depends_on: condition: service_completed_successfully` 等它跑完，手写 compose 时别漏这个条件，否则会出现「启动成功但建 collection 报权限错误」。

### 1.2 etcd

compose 只给了四个环境变量，它们对应 etcd 最容易踩的三件事：

| 变量 | 值 | 含义 |
| --- | --- | --- |
| `ETCD_AUTO_COMPACTION_MODE` | `revision` | 按版本号回收历史，而不是按时间 |
| `ETCD_AUTO_COMPACTION_RETENTION` | `1000` | 保留最近 1000 个 revision |
| `ETCD_QUOTA_BACKEND_BYTES` | `4294967296` | 后端配额 4 GiB，超了直接 NOSPACE 拒写 |
| `ETCD_SNAPSHOT_COUNT` | `50000` | 每 5 万次写入打一次快照 |

4 GiB 对单机验证够用，生产偏小：Milvus 把每条 segment、每次 binlog 落地都写成 etcd 键，段数量上去之后配额消耗是线性的（机制见 [Storage Layer](/docs/CS/DB/Milvus/Storage_Layer.md) 的 etcd 容量一节）。集群部署建议直接给 8–16 GiB，并把 etcd 单独放一块盘。

### 1.3 对象存储

compose 用的是 Milvus 官方维护的 MinIO 镜像 `milvusdb/minio`，不是 Docker Hub 的 `minio/minio`（后者在 2026-09 已下架）。如果所在环境拉不到该镜像，可用 S3 兼容的替代实现，例如本库记录过的 [Silo](/docs/CS/Distributed/Silo/Silo.md)（`pgsty/silo`，保持 S3 协议与磁盘格式兼容）。

生产上换云对象存储时，只改这几项：

```yaml
minio:
  address: oss-cn-hangzhou.aliyuncs.com
  port: 443
  accessKeyID: ...
  secretAccessKey: ...
  useSSL: true
  bucketName: milvus-prod
  rootPath: files
  useVirtualHost: true     # 阿里云 OSS / 腾讯云 COS 会被强制为 true
  region: cn-hangzhou
```

`bucketName` + `rootPath` 是隔离边界：同一 bucket 下用不同 `rootPath` 放多套集群是可行的，但**不要**让两套集群共享同一个 `rootPath`。

### 1.4 standalone 容器

```yaml
standalone:
  command: ["milvus", "run", "standalone"]
  security_opt: [seccomp:unconfined]
  environment:
    ETCD_ENDPOINTS: etcd:2379
    MINIO_ADDRESS: minio:9000
    MINIO_REGION: us-east-1
  healthcheck:
    test: ["CMD", "curl", "-f", "http://localhost:9091/healthz"]
  ports: ["19530:19530", "9091:9091"]
```

`seccomp:unconfined` 不是可选项：segcore 在 C++ 侧做 jemalloc 与 mmap 相关调用，默认 seccomp 配置会拦。健康检查打的是 9091 的 `/healthz`，不是 19530。

## 2. Message Queue Choice

四种后端在 3.0 里是平级实现，靠 `mq.type` 选择；不显式配置时按 `configs/milvus.yaml` 的注释规则推断：

| 形态 | 优先级 | 说明 |
| --- | --- | --- |
| standalone / local | rocksmq > Pulsar > Kafka > Woodpecker | RocksMQ 基于嵌入式 RocksDB，零外部依赖 |
| cluster | Pulsar > Kafka > Woodpecker | cluster 不支持 rocksmq |

三个必须记住的工程事实：

1. **选择结果在首次启动时写进 etcd，之后不可热换。** 想换后端只能换一套元数据目录（新集群或迁移），改 `mq.type` 重启无效。
2. **官方 yaml 里 Kafka 段整段是注释状态。** 注释里明确写着「要用 Kafka，必须同时把 pulsar 段注释掉」，否则按优先级会落到 Pulsar。
3. 官方注释给了新实例建议：**显式选 Woodpecker**，为的是运维简单与容量成本；存量实例保持原优先级以兼容。

| 后端 | 关键配置 | 代价 |
| --- | --- | --- |
| rocksmq | `rocksmq.path`（默认 `/var/lib/milvus/rdb_data`） | 单机，不可用于 cluster |
| Pulsar | `pulsar.address` / `pulsar.port` | 要维护一套 Pulsar |
| Kafka | `kafka.brokerList`、`kafka.producer.message.max.bytes`（10 MiB） | 要维护 Kafka，且注意多段消息体上限 |
| Woodpecker | `woodpecker.storage.type`、`woodpecker.meta.prefix` | 与对象存储或本地盘复用，见 §6 |

## 3. Cluster Layout

3.0 的集群只有五类进程，按「无状态多副本 / 有状态按负载扩」两分：

| 角色 | 建议副本 | 扩缩依据 | 备注 |
| --- | --- | --- | --- |
| Proxy | ≥2，前置 LB（F5 / Nginx / K8s Service） | QPS 与连接数 | 无状态，19530 对外 |
| MixCoord | 3，开启 `mixCoord.enableActiveStandby` | 一般不扩 | etcd 选主，同时只有一个在服务 |
| QueryNode | ≥3 | 加载的段数量与内存 | 内存大头，决定检索并发 |
| DataNode | ≥2 | compaction / 索引构建的 CPU 与 IO | 索引构建已并入这里，CPU 密集型 |
| StreamingNode | 每 PChannel 至少一个可承载实例 | WAL 分区数与写入吞吐 | 持有 WAL 分区，Term 栅栏防脑裂 |

`mixCoord.enableActiveStandby` 是 `refreshable:"false"` 的启动期参数（旧键 `rootCoord.enableActiveStandby` 作为 fallback），三副本起就把它打开；不开的话多副本会互相抢同一批元数据任务。

**网络模式**：官方 compose 用 bridge + 容器名互访；三节点裸机部署建议 `host` 网络，直接暴露宿主机端口，代价是端口必须自己规划：

| 端口 | 用途 | 冲突处理 |
| --- | --- | --- |
| 19530 | Proxy 入口 | 每节点一个 Proxy，前置 LB 统一入口 |
| 9091 | 指标 / 健康检查 / `/management/*` | host 模式下按角色改成 9991–9995 |
| 2379 / 2380 | etcd client / peer | 独占 |
| 9000 / 9001 | MinIO API / Console | 通常只在一台或独立机器 |

9091 在 v3.0.8 多了一层保护：`common.security.adminAuthEnabled` 打开后，`/management/*`、`/log/level`、`/debug/pprof/*` 与 Web 控制台要求 Root HTTP Basic 认证，探针与抓取仍开放；打开前要先升级 graceful-shutdown 与 profiling 客户端，因为 eventlog 的 gRPC 流会变成 loopback-only。

**资源规划**（单节点 32G 的参考值，按 3.0 角色重排）：

| 角色 | 内存 | CPU | 说明 |
| --- | --- | --- | --- |
| MixCoord | 2G | 1c | 四协调者合一，比 2.4 的四个进程省 |
| Proxy | 2G | 2c | 扇出与结果归并 |
| StreamingNode | 2G | 2c | WAL 消费与 flusher，磁盘 IO 敏感 |
| QueryNode | **8G** | **4c** | 段与索引常驻，检索计算 |
| DataNode | **4G** | **4c** | compaction + 索引构建（原 IndexNode 的 CPU 也在这里） |
| 合计 | 18G | 13c | 余量留给 OS、etcd、对象存储客户端缓存 |

与 2.4 的差异集中在两处：原 `indexnode` 的 4G/3c 并入 DataNode，原四个 coordinator 各 1G 合并成 MixCoord 2G；QueryNode 因为同时要服务 growing 与 sealed 两路，内存建议上调。

## 4. Rolling Upgrade from 2.6

3.0 不能原地热升：协调者进程模型与落盘路径都变了。可行路径只有两条——**新建 3.0 集群后用 CDC 追平**（变更流复制，见 [CDC and Replication](/docs/CS/DB/Milvus/CDC_and_Replication.md)），或在停机窗口内做元数据与存储迁移。v3.0.6 修过若干「2.6 → 3.0 滚动升级」相关缺陷，但那指的是工具链与兼容读取，不改变「进程模型不同、必须换集群」的结论。

升级评估要盯三件事：SDK 版本必须与 3.0 对齐（v3.0.8 对应 Python 3.0.5 / Node 3.0.12 / Java 3.0.15 / Go 3.0.1，Go SDK v3 明确声明**不保证兼容 2.6 服务端**）；`mq.type` 在新集群要重新选（旧集群的选择带不过去）；外部集合（external tables）是 3.0 新能力，2.6 的存量数据不会自动变成外部表。

旧方案没有删掉：2.4.11 + Kafka 三节点的完整流程（脚本清单、8 组件资源表、逐节点操作）保留在 [Deploy 2.x Archive](/docs/CS/DB/Milvus/Deploy_2x_Archive.md)，标注为「仅 2.4 有效」，其中 host 网络、etcd 参数、资源规划方法四块经验迁到 3.0 仍可照用。

## 5. Kafka Route

需要沿用既有 Kafka 资产的场景，按下面顺序做，漏一步就会静默落到 Pulsar：

1. **注释掉 `pulsar` 段**（`configs/milvus.yaml` 里 pulsar 默认开启，Kafka 段默认整段注释）。
2. 打开 `kafka` 段并填 `brokerList`。
3. `mq.type: kafka` 显式写死，别依赖推断。
4. Broker 侧确认 `message.max.bytes` 不小于 Milvus 的 `kafka.producer.message.max.bytes`（默认 10 MiB），否则大批量 insert 会被 broker 拒。

Kafka 自身用 KRaft 三节点 combined 模式（`broker,controller` 同进程）即可，不需要 ZooKeeper：三个节点各配 `node.id`、`controller.quorum.voters`、`log.dirs`，监听 9092（client）与 9093（controller），先在其中一个节点用 `--cluster-id` 格式化存储目录再启动。

## 6. Woodpecker Route

Woodpecker 是 3.0 自研的 WAL 实现，`woodpecker.storage.type` 有三个合法值，这是最容易看错的一处（老资料常写成「embedded / service 两模式」）：

| `storage.type` | 日志段落在哪 | 适用 |
| --- | --- | --- |
| `minio`（默认） | 对象存储，走 S3 路径 | 云上标准形态，与 binlog 共用一套对象存储 |
| `local` | 本地盘 `woodpecker.storage.rootPath` | 单机、边缘、无对象存储的场景 |
| `service` | 外部 Woodpecker logstore 集群 | 大规模、要独立扩缩容日志层 |

`service` 模式要额外配 quorum：`woodpecker.client.quorum.quorumBufferPools` 给种子节点，`quorumSelectStrategy.replicas` 只接受 **3 或 5**，`strategy` 可选 `random` / 单可用区 / 多可用区 / 跨地域等；`directRead.enabled` 默认 true，意味着已封口的日志段可以直接从对象存储读，不必回 logstore。

选 Woodpecker 的收益是摆脱 Kafka / Pulsar 的运维，代价是日志层变成 Milvus 自己的一部分：日志层的容量、compaction、卷管理与 Milvus 同生命周期。机制细节见 [Woodpecker](/docs/CS/DB/Milvus/Woodpecker.md)。

## 7. Monitoring

抓取点就是 9091（单机）或 9991–9995（host 网络多组件），路径 `/metrics`：

```yaml
scrape_configs:
  - job_name: milvus
    static_configs:
      - targets:
          - 192.0.2.57:9991   # proxy
          - 192.0.2.57:9992   # mixcoord
          - 192.0.2.58:9993   # querynode
          - 192.0.2.58:9994   # datanode
          - 192.0.2.59:9995   # streamingnode
```

四组指标值得先接告警，其余按需：

| 现象 | 指标线索 | 对应机制 |
| --- | --- | --- |
| 写入被拒 | Proxy 侧配额与内存水位（0.85 降速、0.95 拒写） | Deployment and Ops |
| 查询变慢 | QueryNode 加载段数、segcore 检索耗时 | Query Path |
| 落盘滞后 | DataCoord 待处理 compaction 任务数、L0 段堆积 | Compaction and Lifecycle |
| WAL 积压 | StreamingNode 消费滞后与 flusher 队列 | WAL and StreamingNode |

## 8. Acceptance and Pitfalls

启动验收只看三件事：`curl http://<host>:9091/healthz` 返回 200；建 collection 成功；insert 后立刻 search 能查到（不需要等 flush，这正是 WAL 双路消费的意义）。

按出现频率排的坑：

| 症状 | 根因 | 处置 |
| --- | --- | --- |
| etcd 报 `mvcc: database space exceeded` | 后端配额耗尽 | 扩容配额 + `etcdctl defrag`，并检查段数量是否失控 |
| 配了 Kafka 却连到 Pulsar | 未注释 pulsar 段，按优先级落到 Pulsar | 见 §5 的四步 |
| 改 `mq.type` 重启无效 | 选择结果首次启动即写入 etcd | 换元数据目录或重建集群 |
| 容器启动即退出、日志报 permission denied | 卷属主不是 `milvus` 用户 | 删除 `.milvus-volume-owner-*` 让 init 容器重跑 |
| 拉不到 `minio/minio` | Docker Hub 镜像已下架 | 用 `milvusdb/minio` 或 S3 兼容替代 |
| 9091 管理端点返回 401/407 | `adminAuthEnabled` 已开 | 带 Root Basic 认证，或改用可信网络 |
| 大批量写入报消息过大 | Kafka broker 的 `message.max.bytes` 小于 10 MiB | 抬高 broker 上限或调小 producer 批次 |

## Links

- [Milvus](/docs/CS/DB/Milvus/Milvus.md)
- [Deployment and Ops](/docs/CS/DB/Milvus/Deployment_and_Ops.md)
- [Woodpecker](/docs/CS/DB/Milvus/Woodpecker.md)
- [Storage Layer](/docs/CS/DB/Milvus/Storage_Layer.md)
- [CDC and Replication](/docs/CS/DB/Milvus/CDC_and_Replication.md)

## References

- [Milvus v3.0.8 standalone compose](https://github.com/milvus-io/milvus/blob/v3.0.8/deployments/docker/standalone/docker-compose.yml)
- [Milvus v3.0.8 configs/milvus.yaml](https://github.com/milvus-io/milvus/blob/v3.0.8/configs/milvus.yaml)
- [Milvus v3.0.8 go.mod](https://github.com/milvus-io/milvus/blob/v3.0.8/go.mod)
- [Milvus v3.0.8 Release](https://github.com/milvus-io/milvus/releases/tag/v3.0.8)
- [Milvus v3.0.8 mixCoord params](https://github.com/milvus-io/milvus/blob/v3.0.8/pkg/util/paramtable/component_param.go)
