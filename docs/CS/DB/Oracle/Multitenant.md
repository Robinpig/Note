> [!IMPORTANT]
> 基线：Oracle AI Database 26ai（文档 Release 26，2026-10 更新）。

## 一个实例，多个「数据库」

多租户（multitenant）把「实例」和「数据库」解耦成三层：

- **CDB（container database）**：一个实例 + 一套 SGA + 一套后台进程 + 一套数据文件。
- **CDB$ROOT**：容器根，存共用的数据字典与公共对象。
- **PDB$SEED**：只读模板，`CREATE PDB ... SEED` 时拷贝它。
- **PDB（pluggable database）**：真正承载业务的那一层，用户连的是 PDB。

从 21c 起 Oracle 不再支持非 CDB 架构，所以 26ai 里「数据库」默认就是多租户形态。对应用来说，连 PDB 与连一个独立库几乎没有区别（SID/service name 不同），但运维视角完全变了：**一个实例的内存与 CPU 是所有 PDB 共享的**。

## 数据字典的两套前缀

这是多租户最容易踩的坑：同名视图有两份。

| 前缀 | 范围 | 例子 |
|------|------|------|
| `DBA_` / `USER_` / `ALL_` | **当前容器内**可见的对象 | `DBA_TABLES` 只列当前 PDB 的表 |
| `CDB_` | **跨所有容器**（需在 root 或对应用户有权限） | `CDB_TABLES` 列出全部 PDB 的表 |

所以「在 root 里执行 `DBA_TABLES` 看不到业务表」不是权限问题，而是容器上下文不对：要么 `ALTER SESSION SET CONTAINER = pdb1`，要么改用 `CDB_` 视图。同理，脚本里写死 `DBA_` 前缀的巡检 SQL，在多租户下会静默少算。

`V$` 视图也有对应关系：`V$DATAFILE` 是当前容器，`V$CONTAINERS` / `CDB_` 系列才是全局。

![图 7. CDB 的三层与字典分层：读法——一个实例一套 SGA 与进程，下面挂 root、seed 与多个 PDB，`DBA_` 落在当前容器、`CDB_` 穿透全部容器](./img/oracle-multitenant.svg)

## 用户：公共用户与本地用户

| 类型 | 命名 | 作用域 | 典型用途 |
|------|------|--------|----------|
| 公共用户（common user） | 必须 `C##` 前缀 | 所有容器（在 root 建） | DBA 运维账号、跨 PDB 的统一管理账号 |
| 本地用户（local user） | 任意名字 | 只在所属 PDB | 业务应用账号 |
| 应用公共用户 | 在应用容器内建 | 该应用下的所有 PDB | 一套代码部署多个租户 |

关键约束：**公共用户必须用 `C##` 前缀**（或由 `COMMON_USER_PREFIX` 改），且只能在 root 里创建。业务账号几乎都应该是本地用户——一个 PDB 被拔插到别的 CDB 时，本地用户跟着走，公共用户不会。

## PDB 的生命周期操作

| 操作 | 命令要点 | 注意事项 |
|------|----------|----------|
| 创建 | `CREATE PLUGGABLE DATABASE pdb1 ADMIN USER ...` | 从 seed 拷贝，可指定 `FILE_NAME_CONVERT` |
| 打开/关闭 | `ALTER PLUGGABLE DATABASE pdb1 OPEN [READ ONLY]` | 未打开的 PDB 不占服务资源，只占空间 |
| 克隆（本地） | `... FROM pdb0` | 支持热克隆（源 PDB 只读打开） |
| 克隆（远端） | `... FROM pdb0@dblink` | 跨库迁移主力，需 `CREATE PLUGGABLE DATABASE` 权限 |
| 拔插 | `UNPLUG INTO 'pdb1.xml'` + `CREATE PLUGGABLE DATABASE ... USING 'pdb1.xml'` | 元数据在 XML 里，数据文件要一起搬 |
| 搬迁 | `RELOCATE` | 结合 `CREATE_FILE_DEST` 在线搬，停机窗口极短 |
| 快照 | `ALTER PLUGGABLE DATABASE ... SNAPSHOT` | 快照轮转有上限，适合「升级前留一手」 |
| 切容器 | `ALTER SESSION SET CONTAINER = pdb1` | 只影响当前会话 |

克隆与拔插的价值在于**把「建库」变成「拷目录」**：同一个 PDB 可以在测试库、生产库之间以文件为单位搬来搬去，不需要 expdp/impdp 这种逻辑搬运（虽然也支持）。

## 资源隔离：共享实例下的公平性

因为 SGA 与后台进程是共享的，一个 PDB 的坏 SQL 会拖垮整台实例。可用手段只有三层，且都很粗：

1. **资源计划（resource plan）**：给 PDB 分配 CPU 份额（shares）与并行度上限、限制 PGA 与 idle 时间。基于份额而非硬上限，空闲时其他 PDB 可以用满。
2. **`SGA_TARGET` + PDB 级内存上限**：PDB 可设 `SGA_TARGET` 上限，防止单一 PDB 吃光 buffer cache。
3. **连接与会话限制**：`ALTER SYSTEM SET SESSIONS` 是实例级，PDB 级靠 profile 限制每用户会话数。

换句话说，多租户做的是**成本分摊**，不是硬隔离。要硬隔离（独立内存、独立故障域）只能拆成多个实例，或上 Exadata 的隔离资源组。

## 安全边界：lockdown profile 与权限收敛

- **lockdown profile** 用来禁止某些「DBA 才该有」的操作，比如禁止在 PDB 内改 `ALTER SYSTEM`、禁用作曲危险的包。可以绑到 PDB 或用户。
- **schema 级权限**（23ai 起）：可以一次性授予某 schema 下所有对象的权限，不必逐表授权——这是历史上最繁琐的运维动作之一。
- **SQL Firewall**（23ai 起）：在库内核里做 SQL 允许清单，只放行「学习期见过的 SQL 形态」，对注入类攻击是应用层之外的又一道闸。

## 备份与恢复的粒度

RMAN 支持整库、root、单个 PDB、乃至 PDB 内的表空间级备份与 **PDB 级时间点恢复**（PITR）。这一点比「整库回退」实用得多：某个 PDB 被误删数据，可以只把它恢复到 10 分钟前，其余 PDB 完全不受影响。

前提是开了 **local undo**（每个 PDB 有自己的 undo 表空间）。默认在 12.2 之后新建的 CDB 就是 local undo；shared undo（全库共用一套 undo）虽然省空间，但 PDB 无法独立闪回与 PITR，也不能单独拔插——这是选型时必须确认的一项。
