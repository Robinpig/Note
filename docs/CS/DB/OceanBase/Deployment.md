# Deployment

> [!IMPORTANT]
> 本文以 **OceanBase 社区版 4.4.2 LTS** 为基线。

## Two Routes

![图 5. 两条部署路线：读法——先确认端口与用户名写法正确，再去查参数与资源](./img/ob-deployment.svg)

| 路线 | 用途 | 形态 |
|---|---|---|
| Docker 镜像 | 快速起测试环境 | 单实例集群，不适用生产与 K8s |
| OBD | 生产与多节点集群 | 按 YAML 拓扑拉起 |

如果是 K8s，两条都不用：用 [ob-operator](https://github.com/oceanbase/ob-operator)。

## Docker

官方镜像 `oceanbase/oceanbase-ce` 定位是**快速起测试环境**：仅单实例集群、仅测试用途、不适用于 Kubernetes。主机建议至少 2 物理核 + 8 GB 内存。镜像同时发布在 dockerhub、quay.io 与 ghcr.io。

```shell
# mini 最省资源；normal 尽量吃满容器资源；
# slim 只启动 observer 并走快速启动（租户名 test，集群/租户资源变量不生效）
docker run -p 2881:2881 --name oceanbase-ce -e MODE=mini -d oceanbase/oceanbase-ce

# 起实例并同时建好密码与初始化 SQL（改 root 密码请用环境变量，不要在 init SQL 里改）
docker run -p 2881:2881 --name oceanbase-ce \
  -e OB_SYS_PASSWORD=yourpassword -e OB_TENANT_PASSWORD=yourpassword \
  -v "$PWD/init.d":/root/boot/init.d -d oceanbase/oceanbase-ce
```

启动最长约 5 分钟，看到 `boot success!` 才算就绪：

```shell
docker logs oceanbase-ce | tail -1
```

连接（用户名是 `用户@租户`，默认租户为 `test`，默认空密码）：

```shell
docker exec -it oceanbase-ce obclient -h127.0.0.1 -P2881 -uroot        # sys 租户
docker exec -it oceanbase-ce obclient -h127.0.0.1 -P2881 -uroot@test   # 默认 MySQL 租户
```

镜像内可用 `obd test sysbench obcluster` 直接跑基准测试。需要持久化时挂载 `/root/ob`（程序与数据）与 `/root/.obd/cluster`（配置）；排错时保留 `enable_rich_error_msg`（默认开启）并用 `trace` 拿详细信息。

## OBD

生产形态用 OBD（OceanBase Deployer，all-in-one 工具集，仅 Linux）：

```shell
bash -c "$(curl -s https://obbusiness-private.oss-cn-shanghai.aliyuncs.com/download-center/opensource/oceanbase-all-in-one/installer.sh)"
source ~/.oceanbase-all-in-one/bin/env.sh
obd demo            # 单机最小集群，快速体验
```

正经部署写 YAML 拓扑（`servers` + `global`：`devname`、`mysql_port: 2881`、`rpc_port: 2882`、`zone`、`cluster_id`、`memory_limit`、`system_memory` 等），再执行：

```shell
obd cluster autodeploy mycluster -c distributed.yaml
obd cluster list
obd cluster status mycluster
```

observer 必须以非 root 用户（惯例 `admin`）运行——这是「装完起不来」最常见的原因。

## Ports and Naming

| 端口 | 归属 | 用途 |
| :-- | :-- | :-- |
| 2881 | OBServer | MySQL 协议 SQL 端口（直连节点） |
| 2882 | OBServer | 节点间 RPC 通信 |
| 2883 | OBProxy | 应用统一入口 |
| 2884 | OBProxy | Prometheus 监控指标 |

```shell
# 直连 OBServer：用户名@租户
mysql -h10.0.0.1 -P2881 -uroot@my_tenant -p
# 经 OBProxy：用户名@租户#集群名
mysql -h10.0.0.1 -P2883 -uroot@my_tenant#obcluster -p
```

两种写法不能混用。经代理却写成 `user@tenant`，或直连却带 `#cluster`，都会得到「认证失败」而不是「连不上」，容易误判成密码问题。

## Topology Design

拓扑不是「填够参数」，而是把容灾目标翻译成 Zone 布局：

| 目标 | 拓扑 | 副本数 |
|---|---|---|
| 开发测试 | 单 Zone 单节点 | 1 |
| 抗节点故障 | 单 Zone 多节点 | 3（同 Zone 内） |
| 抗机房故障 | 同城三 Zone | 3（跨 Zone） |
| 抗城市故障 | 两地三中心 | 5 副本或 3+2 |

写 YAML 时三件事必须核对：`zone` 名称与后续资源池的 `ZONE_LIST` 一致；`cluster_id` 唯一；`memory_limit` 与 `system_memory` 之间留够 observer 自身开销。

## Post-Install Checks

| 检查项 | 命令 | 期望 |
|---|---|---|
| 集群状态 | `obd cluster status <name>` | 各节点 observer active |
| 副本健康 | `SELECT * FROM oceanbase.DBA_OB_SERVERS;` | status 为 ACTIVE |
| 租户存在 | `SELECT * FROM oceanbase.DBA_OB_TENANTS;` | 业务租户状态 NORMAL |
| 单元落地 | `SELECT * FROM oceanbase.DBA_OB_UNITS;` | 各 Zone 的 Unit 均 ACTIVE |
| 连通性 | `obclient -h.. -P2881 -uuser@tenant -p` | 能建库建表 |

## Common Failures

| 表象 | 原因 | 处理 |
|---|---|---|
| 启动卡住不出 `boot success!` | 资源不足或端口占用 | 加到 8G 内存，查 2881/2882 占用 |
| observer 起不来 | 用 root 运行 | 换成 `admin` 等非 root 用户 |
| 能连 sys、连不上业务租户 | 租户白名单 | 设 `ob_tcp_invited_nodes='%'` |
| 认证失败但密码正确 | 用户名写法与入口不匹配 | 按直连 / 经代理改写法 |
| 重启后数据丢 | 未挂载持久化目录 | 挂 `/root/ob` 与 `/root/.obd/cluster` |
| 集群读写慢 | 合并窗口与业务重叠 | 调合并时间到低峰 |
