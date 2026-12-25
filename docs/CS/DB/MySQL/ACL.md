## Introduction

MySQL 的权限模型只有三层构件：**账号**（`user@host`）、**作用域**（从全局到单列）、**角色**（权限的集合）。看起来简单，线上事故却集中在三处——账号建得太宽、角色授了没激活、`user@host` 匹配到了意料之外的那一行。

| 项 | 值 |
| :--- | :--- |
| 正文默认版本 | MySQL 9.7.x LTS（最新 9.7.3，2026-08-18） |
| 核实基线 | tag `mysql-9.7.2`（`sql/auth/`、`sql/sql_acl.cc`） |
| 次要兼容目标 | 8.4.x LTS |
| 已停止支持 | 8.0（EOL 2026-04-30）、5.7（EOL 2023-10）；`mysql_native_password` 已在 9.0 从服务端移除 |
| 核实日期 | 2026-10-08 |

## Mental Model

![图 1. 上半是五个作用域（全局、库、表、列、例程与代理）及动态权限的位置，中间说明角色如何把「N 个账号 × M 组权限」压成「N + M」，下半是一次连接的判定顺序（user@host 匹配 → 认证插件 → 角色激活 → 权限检查）。](img/mysql-acl-scope.svg)

读法：**权限是「作用域 × 操作」的乘积，角色把乘积拆成两层**。检查一个 `Access denied` 时按判定顺序逐环倒推，比盲猜快得多。

## Accounts

账号的唯一标识是 `user@host` 这一对，host 部分决定了「从哪连」：

| host 写法 | 匹配范围 |
| :--- | :-- |
| `'app'@'10.0.0.5'` | 只有这个 IP |
| `'app'@'10.0.0.%'` | 该网段 |
| `'app'@'localhost'` | 本机 socket 连接（不走 TCP） |
| `'app'@'%'` | 任意来源，含 TCP 的本机回环 |

匹配规则是**取最具体的那一行**，多个候选行同时命中时不会合并权限——只会用其中一行。这也解释了一类经典故障：`'app'@'localhost'` 与 `'app'@'%'` 同时存在，密码只改了后者，从本机连就报密码错。

创建账号时的默认认证插件是 `caching_sha2_password`。它要求首次认证走 TLS 或 RSA 公钥交换，老版本客户端如果只实现了 `mysql_native_password`，会直接连不上——而 9.0 起服务端已经不再提供 `mysql_native_password`，「升级客户端」变成唯一选项，见 [Version Migration](/docs/CS/DB/MySQL/Version_Migration.md)。

## Privilege Scopes

| 作用域 | 语法 | 典型用途 |
| :--- | :-- | :-- |
| 全局 | `ON *.*` | 运维、备份、复制账号 |
| 库 | `ON app_db.*` | 业务服务的读写账号 |
| 表 | `ON app_db.orders` | 少数表需要单独授权的场景 |
| 列 | `ON app_db.users (id, name)` | 遮蔽敏感列（如不给 `phone`） |
| 例程 | `ON PROCEDURE app_db.p` | 存储过程执行权 |
| 代理 | `ON 'other'@'%'` + `PROXY` | 代理认证 |

除这五层外，8.0 引入了**动态权限**：不属于任何作用域、本身就是一个具名的全局能力，例如 `BACKUP_ADMIN`（克隆）、`SYSTEM_VARIABLES_ADMIN`（改全局变量）、`REPLICATION_APPLIER`（控制 applier 线程）、`SESSION_VARIABLES_ADMIN`。配套变量 `partial_revokes`（默认 `OFF`）打开后，才允许从全局授权里**单独撤销**某个库——不开它，`ON *.*` 一旦给出就无法只收回一个库。

## Roles

角色是「可以 `GRANT` 给账号的一组权限」，它解决的是权限的**可维护性**，而不是安全性本身：

```sql
CREATE ROLE 'app_ro', 'app_rw';
GRANT SELECT ON app_db.* TO 'app_ro';
GRANT SELECT, INSERT, UPDATE, DELETE ON app_db.* TO 'app_rw';
GRANT 'app_rw' TO 'svc_order'@'10.0.0.%';
SET DEFAULT ROLE 'app_rw' TO 'svc_order'@'10.0.0.%';
```

四个容易踩的点：

1. **授了不激活等于没授**。登录后只激活默认角色；`SET DEFAULT ROLE` 漏配就必须手工 `SET ROLE`，否则权限检查不通过。
2. **`mandatory_roles` 是强制的**：写进这个变量的角色对所有账号生效，且无法被 `REVOKE` 掉，适合放审计、只读这类基线权限。
3. **角色可以授给角色**，形成继承链，但嵌套过深后排障成本上升，实际两层足够。
4. **`REVOKE` 要成对思考**：撤销角色的某个权限会立即影响所有持有该角色的账号——这是角色的收益，也是它的风险面。

## Authentication Hardening

| 目标 | 机制 | 默认值 |
| :--- | :-- | :-- |
| 密码强度 | `validate_password` 组件（`validate_password.policy` / `.length`） | 组件需显式安装；策略 `MEDIUM`、长度 8 |
| 密码历史 | `password_history` / `password_reuse_interval` | 0 / 0（不限制） |
| 强制过期 | `default_password_lifetime` / `ALTER USER ... PASSWORD EXPIRE` | 0（永不过期） |
| 失败锁定 | `FAILED_LOGIN_ATTEMPTS` / `PASSWORD_LOCK_TIME`（按账号） | 未设置即不锁定 |
| 暴力破解限速 | `CONNECTION_CONTROL` 插件 + `connection_control_failed_connections_threshold` | 插件需显式安装；阈值 3 |
| 账号停用 | `ALTER USER ... ACCOUNT LOCK` | 解锁状态 |

一条实用判断：**默认值全是「不限制」**。所以「密码策略没生效」几乎总是因为组件没装（8.0.25 起是 `component_validate_password`，不再是旧的 server plugin），而不是参数写错了。

## Observing

| 入口 | 看什么 |
| :--- | :-- |
| `SHOW GRANTS FOR 'u'@'h'` | 该账号的静态授权 + 已授角色；`USING` 子句可看角色展开后的完整权限 |
| `information_schema.APPLICABLE_ROLES` | 当前用户可激活的角色 |
| `information_schema.ENABLED_ROLES` | 当前**已激活**的角色（与上一条对照，能立刻发现「授了没激活」） |
| `mysql.user` / `mysql.role_edges` / `mysql.default_roles` | 账号、角色授受关系、默认角色的原始表 |
| `performance_schema.events_statements_history` | 谁在什么时候执行了什么（配合审计） |

排查 `Access denied` 的固定顺序：**用哪个 `user@host` 行连上的 → 认证插件与密码 → 角色是否激活 → 目标作用域是否有该权限**。前三步都不在 SQL 报错里体现，只能从上述视图看。

## Links

- [MySQL](/docs/CS/DB/MySQL/MySQL.md)
- [Database Standards](/docs/CS/DB/MySQL/Database_Standards.md)
- [Experiences](/docs/CS/DB/MySQL/Experiences.md)
- [Backup](/docs/CS/DB/MySQL/Backup.md)
- [Replication](/docs/CS/DB/MySQL/replica.md)
- [Version Migration](/docs/CS/DB/MySQL/Version_Migration.md)

## References

1. [MySQL 9.7 Reference Manual: Access Control and Account Management](https://dev.mysql.com/doc/refman/9.7/en/access-control.html)
2. [MySQL 9.7 Reference Manual: Using Roles](https://dev.mysql.com/doc/refman/9.7/en/roles.html)
3. [MySQL 9.7 Reference Manual: Dynamic Privileges](https://dev.mysql.com/doc/refman/9.7/en/privileges-provided.html#privileges-provided-dynamic)
4. [MySQL 9.7 Reference Manual: The Password Validation Component](https://dev.mysql.com/doc/refman/9.7/en/validate-password.html)
5. [MySQL 9.7 Reference Manual: Connection Control Plugins](https://dev.mysql.com/doc/refman/9.7/en/connection-control.html)
