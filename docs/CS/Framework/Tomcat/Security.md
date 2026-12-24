## Introduction

Tomcat 的容器级认证授权由三层拼成：部署期把 `web.xml` 与注解中的安全约束解析成 `SecurityConstraint` 数组挂在 `Context` 上；运行期由 `AuthenticatorBase` 这个 Valve 逐请求判断「要不要认证、认证方式是什么、角色够不够」；把凭据换成 `Principal` 的活交给 `Realm`。跨 Context 的单点登录由 `SingleSignOn` Valve 维护一张以 cookie 值为键的会话表。

> 源码基准：`E:\Projects\apache-tomcat-11.0.26`（11.0.26 源码树；文中路径相对其 `java/` 根，不标行号）。

版本基线 **Tomcat 11.0.26**。下文路径缩写：

| 缩写 | 实际目录 |
| :--- | :--- |
| `CAT` | `tomcat-catalina-11.0.26/org/apache/catalina` |
| `COY` | `tomcat-coyote-11.0.26/org/apache/tomcat` |

11 里两处让旧资料失效的改动：SecurityManager 彻底移除（`CAT/realm`、`CAT/authenticator`、`CAT/core` 全树 grep 不到 `AccessController` / `doPrivileged` 调用，只剩两处历史注释），以及 `AuthenticatorBase` 把 JASPIC 前置、SSO 再认证模式、CORS 预检放行提升成了一等公民。

## Parsing security constraints

解析入口在 `ContextConfig`，它监听 Context 的生命周期事件（`CAT/startup/ContextConfig.java`），`CONFIGURE_START_EVENT` 触发 `configureStart()`，顺序是：先 `webConfig()`把 globalWebXml、conf/web.xml、`WEB-INF/web.xml`、碎片与注解解析成同一个 `WebXml` 对象，再由 `configureContext(WebXml)`写进 `Context`。

安全模型类在 11 里位于 `org.apache.tomcat.util.descriptor.web` 包（`CAT/startup/ContextConfig.java` 的 import 可证），`SecurityConstraint` / `SecurityCollection` / `SecurityRole` / `SecurityRoleRef` / `LoginConfig` 都是这一族，不再从 `org.apache.catalina.deploy` 取。

```java
boolean allAuthenticatedUsersIsAppRole =
        webxml.getSecurityRoles().contains(SecurityConstraint.ROLE_ALL_AUTHENTICATED_USERS);
for (SecurityConstraint constraint : webxml.getSecurityConstraints()) {
    if (allAuthenticatedUsersIsAppRole) {
        constraint.treatAllAuthenticatedUsersAsApplicationRole();
    }
    context.addConstraint(constraint);
}
```

两个角色通配符容易看混：`"*"`（`ROLE_ALL_ROLES`）表示所有角色，`"**"`（`ROLE_ALL_AUTHENTICATED_USERS`）表示所有已认证用户，两者都在 `util/descriptor/web/SecurityConstraint.java` 里定义。`ContextConfig` 里，`**` 在应用自己声明了同名角色时会被降级成普通角色名，这是 `treatAllAuthenticatedUsersAsApplicationRole()` 存在的原因。

注解路径独立于 web.xml：`applicationAnnotationsConfig()`（由 `configureStart()` 在调用）→ `WebAnnotationSet.loadApplicationAnnotations()`（`CAT/startup/WebAnnotationSet.java`）→ `@ServletSecurity` 转成 `ServletSecurityElement` 后交给 `context.addServletSecurity(...)`。`CAT/core/StandardContext.java` 里的实现按 URL pattern 逐个比对：只要该 pattern 上已有 `isFromDescriptor()` 为真的集合就判定冲突并跳过（同一 pattern 不允许描述符与注解混用），否则先删掉注解来源的旧 pattern 再装换后的新约束（`SecurityConstraint.createConstraints`，`CAT/core/StandardContext.java`）。`@DeclareRoles` 在这一层直接展开成 Context 的角色表，`@RunAs` 则记进 `LoginConfig`，真正生效要等 `run-as` 的 principal 被 Realm 认出来。

约束解析完，`validateSecurityConstraints()` 那一段（`CAT/startup/ContextConfig.java`）会把约束里引用到、但 `<security-role>` 没声明的角色名补成 Context 角色，`run-as` 与 `security-role-ref` 的 link 目标同样纳入检查。

最后 `authenticatorConfig()`（`CAT/startup/ContextConfig.java`）按 `login-config` 的 `auth-method` 自动装 Valve：映射表不是外部配置文件，而是 `ContextConfig` 从**类路径**读的 `org/apache/catalina/startup/Authenticators.properties`（打在 `tomcat-catalina` jar 里），想换默认实现只能改 `customAuthenticators`。没有 Realm 直接报 `contextConfig.missingRealm` 并让部署失败。

| auth-method | Authenticator 实现 |
| :--- | :--- |
| BASIC | `org.apache.catalina.authenticator.BasicAuthenticator` |
| CLIENT-CERT | `org.apache.catalina.authenticator.SSLAuthenticator` |
| DIGEST | `org.apache.catalina.authenticator.DigestAuthenticator` |
| FORM | `org.apache.catalina.authenticator.FormAuthenticator` |
| NONE | `org.apache.catalina.authenticator.NonLoginAuthenticator` |
| SPNEGO | `org.apache.catalina.authenticator.SpnegoAuthenticator` |

注意 11 已无 `JAASAuthenticator`，JAAS 只剩 `JAASRealm` 一侧。没有 `<login-config>` 时 `ContextConfig` 会塞一个 `DUMMY_LOGIN_CONFIG`（auth-method 为 `NONE`，`CAT/startup/ContextConfig.java`），目的是让 `HttpServletRequest.login()` 在无认证配置的上下文里也可用。

## Realm contract

`CAT/Realm.java` 把职责切成两组：认证 `authenticate(...)` 六个重载（ 用户名、 用户名加口令、 Digest、 GSSContext、 GSSName、 X509 证书链）与授权 `findSecurityConstraints()`、`hasResourcePermission()`、`hasUserDataPermission()`，再加口令散列入口 `getCredentialHandler()`。

Authenticator 只负责「按 auth-method 把客户端凭据取出来」，取出来之后调哪个 `authenticate` 重载由凭据形态决定；反过来 `RealmBase` 完全不懂 HTTP 握手。这条边界是排查「为什么 401 变 403」的前提。

`RealmBase.findSecurityConstraints()`（`CAT/realm/RealmBase.java`）按四轮匹配挑出适用约束，先命中先返回：

| 轮次 | 模式形态 | 要点 |
| :--- | :--- | :--- |
| 1 | 精确路径 | 空 pattern 特判为 Context 根 |
| 2 | `/xxx/*` 前缀 | 取**最长**匹配，更长者会清空已收集结果 |
| 3 | `*.ext` 扩展名 | 点后缀长度必须与 pattern 一致 |
| 4 | `/` | 命中即收集，不再校验 HTTP method |

第 4 轮不查 method 是刻意的，但也是坑：给 `/` 加 `user-data-constraint` 等于对全部方法生效。

Realm 的选取是就近原则：`CAT/core/ContainerBase.java` 的 `getRealm()` 先看自己身上，没有就递归问父容器，所以 Engine 上一份 Realm 会被全部 Context 共享，Context 内的 `<Realm>` 只覆盖自己。`server.xml` 里 `<Realm>` 可嵌套（`CAT/startup/RealmRuleSet.java`）：最外层走 `setRealm`，内层走 `addRealm`，这正是 `CombinedRealm` / `LockOutRealm` 包裹子 Realm 的配置形态。

| Realm | 用途与关键事实 |
| :--- | :--- |
| `MemoryRealm` | 读 `tomcat-users.xml`，`getPassword()` / `getPrincipal()` 查两张内存表（`CAT/realm/MemoryRealm.java`） |
| `UserDatabaseRealm` | 通过 JNDI `UserDatabase` 读同一份文件，`resolveNames` 决定是否用静态 Principal（`CAT/realm/UserDatabaseRealm.java`） |
| `JNDIRealm` | LDAP，六个 `authenticate` 重载全接（`CAT/realm/JNDIRealm.java`） |
| `DataSourceRealm` | JDBC，`dataSourceName` + `userTable` / `userRoleTable` 等列名（`CAT/realm/DataSourceRealm.java`） |
| `JAASRealm` | 委托 LoginModule，`appName` / `userClassNames` / `roleClassNames`（`CAT/realm/JAASRealm.java`） |
| `CombinedRealm` | 按配置顺序逐个试，任一跳成功即通过，要求用户名全局唯一（`CAT/realm/CombinedRealm.java`） |
| `LockOutRealm` | 继承 `CombinedRealm`，只包装其它 Realm；`failureCount` 默认 5、`lockOutTime` 默认 300 秒（`CAT/realm/LockOutRealm.java`） |
| `NullRealm` | 永远返回 null，作为未配置 Realm 时的兜底 |
| `AuthenticatedUserRealm` | 只按用户名造 `GenericPrincipal`，不校验凭据，配 NonLogin 之外的 Authenticator 不安全 |

## Stacking Realms

单个 Realm 只解决「凭据存哪」，多 Realm 才解决「凭据存好几处怎么办」「怎么防爆破」。Tomcat 只提供两种组合器，且它们的位置不能互换。

<div style="text-align: center;">

![Realm 的嵌套与认证路径](./img/realm-stack.svg)

</div>

<p style="text-align: center;">图 1. 左边是 server.xml 的嵌套形态（外层 setRealm、内层 addRealm），右边是同一次认证依次经过的四个环节；底部两块注是顺序写反的后果与两个容易漏的默认值。</p>

### CombinedRealm asks in order

`CombinedRealm` 的语义很朴素：`addRealm()` 只是往 `List` 里加，认证时按配置顺序逐个问，**第一个返回非 null 的 principal 胜出**：

```java
// java/org/apache/catalina/realm/CombinedRealm.java
for (Realm realm : realms) {
    principal = realm.authenticate(username, credentials);
    if (principal != null) {
        return principal;
    }
}
```

由此得出三条硬约束：

1. **用户名必须全局唯一**。同一个用户名在两个 Realm 里角色不同时，命中哪个只取决于书写顺序，权限会随机漂移；
2. **顺序就是优先级**，没有「更具体优先」之类的额外规则；
3. **子 Realm 启动失败会被静默摘掉**——`startInternal()` 里 `catch (LifecycleException)` 之后 `iter.remove()` 并打一条 `combinedRealm.realmStartFail`。LDAP 挂了、本地 `tomcat-users.xml` 还能登录，就是这个机制在兜；反过来「配了 LDAP 却走了本地库」，第一现场也在启动日志里那条 error。

还有一个容易被忽略的细节：`CombinedRealm` 自己不持有口令散列算法。子 Realm 的 handler 可能各不相同（LDAP 不校验、数据库用 SHA-256），所以没有显式配置时它会装一个 `CombinedRealmCredentialHandler`，把 digest 类校验转发给嵌套 Realm 各自的 handler。

### LockOutRealm must be outermost

`LockOutRealm` 继承 `CombinedRealm`，做的事只有一件：把六个 `authenticate(...)` 重载全部套上 `filterLockedAccounts()`——先查失败记录，锁住就直接返回 `null`，不往下问。

判断条件在源码里是连在一起的两个 AND：

```java
// java/org/apache/catalina/realm/LockOutRealm.java
return lockRecord.getFailures() >= failureCount &&
        (System.currentTimeMillis() - lockRecord.getLastFailureTime()) / 1000 < lockOutTime;
```

`failureCount` 默认 **5**、`lockOutTime` 默认 **300** 秒，且 `caseSensitive` 默认 **false**——`Admin` 与 `admin` 共用同一份计数，这一点在「明明只试了两次就被锁」时经常被忽略。

失败记录存在 `failedUsers`（一个重写了 `removeEldestEntry` 的 `LinkedHashMap`）：条目超过 `cacheRemovalWarningTime`（默认 **3600** 秒）没更新就会被移除，同时打一条 warning。所以它**不是**无限增长的内存泄漏点，但也意味着「一年前失败过 4 次」的记录早已不在。

位置是唯一的硬要求：**`LockOutRealm` 必须在最外层**。写成 `CombinedRealm` 包 `LockOutRealm` 时，只有被包住的那一个 Realm 的失败被计数，外层 Realm 的拒绝不累计，爆破永远锁不住；而 `LockOutRealm` 包 `CombinedRealm` 才能覆盖所有子 Realm。

最后区分一下职责边界：`LockOutRealm` 按**用户名**计数，按 IP 限流是 `RateLimitFilter`（见 [Filters](/docs/CS/Framework/Tomcat/Filters.md?id=rate-limiting)），二者不重叠、也不互相兜底——被爆破的是「一个账号被猜」还是「一台机器在扫」，用的是两套配置。


## AuthenticatorBase.invoke chain

一条请求进入 `AuthenticatorBase.invoke()` 之后按固定顺序过下面几步，任何一步 `return` 都不会再回到链上：

```java
// Have we got a cached authenticated Principal to record?
if (cache) {
    Principal principal = request.getUserPrincipal();
    if (principal == null) {
        Session session = request.getSessionInternal(false);
        if (session != null) {
            principal = session.getPrincipal();
            ...
```

`CAT/authenticator/AuthenticatorBase.java` 里，SSO Valve 或上游组件已经放过 Principal 时，这里直接复用会话里缓存的 Principal 与 authType。

1. `isContinuationRequired(request)`：FORM 用它把「提交 `j_security_check`」和「登录后重定向回原请求」两类续传请求拉进认证流程（`CAT/authenticator/FormAuthenticator.java`）。
2. `realm.findSecurityConstraints(request, context)`取约束。
3. `getJaspicContextState()`：只要 Context 配了 JASPIC，`authRequired` 无条件为真，即使没有任何安全约束。
4. 无约束且未开 `preemptiveAuthentication` 且不需要认证 → 直接 `getNext().invoke()` 放行。
5. `disableCaching()` 给受约束资源加 `Cache-Control: private`（`securePagesWithPragma` 默认已是 false，不再发 `Pragma: No-cache`）。
6. `checkUserDataConstraints()`→ `RealmBase.hasUserDataPermission()`（`CAT/realm/RealmBase.java`）执行 `transport-guarantee`：非 secure 请求先问 `redirectPort`，`<=0` 直接 403，否则按 `transportGuaranteeRedirectStatus` 重定向，默认 302。
7. 扫一遍约束算出 `hasAuthConstraint`：只有 `auth-constraint` 存在且列了角色（或 `allRoles` / `authenticatedUsers`）才算需要身份。

这段扫描的语义比描述更严：它**要求所有命中的约束都需要身份**，只要有任意一条不需要，就把 `hasAuthConstraint` 否掉：

```java
// authenticator/AuthenticatorBase.java
boolean hasAuthConstraint = false;
if (constraints != null) {
    hasAuthConstraint = true;
    for (int i = 0; i < constraints.length && hasAuthConstraint; i++) {
        if (constraints[i].getAllRoles() || constraints[i].getAuthenticatedUsers()) {
            // NO-OP - has hasAuthConstraint
        } else if (!constraints[i].getAuthConstraint()) {
            hasAuthConstraint = false;
        } else {
            String[] roles = constraints[i].findAuthRoles();
            if (roles == null || roles.length == 0) {
                hasAuthConstraint = false;
            }
        }
    }
}

if (!authRequired && hasAuthConstraint) {
    authRequired = true;
}
```

所以「同一个 URL 既有需要角色的约束、又有一条不带 `auth-constraint` 的约束」时，认证**不会**触发，`hasAuthConstraint` 直接是 false——这和很多人「加了约束就会要求登录」的直觉相反。
8. `allowCorsPreflightBypass(request)`：`allowCorsPreflight` 取 `NEVER`/`FILTER`/`ALWAYS`（默认 `NEVER`），OPTIONS 预检可在认证前放行。
9. `authRequired` 为真时走 `doAuthenticateExtended()`，基类只是包一层 `doAuthenticate()`；返回值三态见 `AuthenticationResult`，`PASSED_CONSTRAINTS_NEED_REFRESH` 会重算约束、重做缓存禁用与用户数据约束检查。
10. 有约束则 `realm.hasResourcePermission(...)`做角色判定。
11. 全部通过后放行，并在 JASPIC 生效时调用 `secureResponseJaspic()`。

<div style="text-align: center;">

![认证链的判据顺序](./img/auth-invoke-chain.svg)

</div>

<p style="text-align: center;">图 2. 认证链的判据顺序：先看约束、再看已认证状态，最后才决定 401 还是 403；左列是 invoke 里的判据顺序，右列按「谁产生这个状态码」分类。</p>

> [!TIP]
> 没配任何 `auth-constraint` 时认证根本不会发生，除非开了 `preemptiveAuthentication` 或配了 JASPIC。

## 401 or 403

判断口径很简单：**401 由 Authenticator 决定（凭据没拿到或不对），403 由 Realm 决定（身份没问题但角色不够、或 `redirectPort` 被禁用）**。

| 状态 | 产生点 | 位置 |
| :--- | :--- | :--- |
| 401 | BASIC 无有效 `Authorization` | `CAT/authenticator/BasicAuthenticator.java` |
| 401 | DIGEST nonce/校验失败 | `CAT/authenticator/DigestAuthenticator.java` |
| 401 | CLIENT-CERT 无证书 / Realm 不认识 | `CAT/authenticator/SSLAuthenticator.java`、 |
| 401 | SPNEGO 各阶段 | `CAT/authenticator/SpnegoAuthenticator.java` |
| 403 | 角色不匹配 | `CAT/realm/RealmBase.java` |
| 403 | `confidential` 但 `redirectPort <= 0` | `CAT/realm/RealmBase.java` |
| 403 | FORM 待存请求体超 `maxSavePostSize` | `CAT/authenticator/FormAuthenticator.java` |
| 400 | FORM 还原请求失败 / 非 POST 打 `j_security_check` | `CAT/authenticator/FormAuthenticator.java`、 |
| 408 | FORM 登录成功但会话已过期且无 `landingPage` | `CAT/authenticator/FormAuthenticator.java` |
| 500 | JASPIC 已配置但 `ServerAuthConfig` 初始化失败 | `CAT/authenticator/AuthenticatorBase.java` |

`RealmBase.hasResourcePermission()` 内部对 `denyfromall` 用 `break` 提前结束（`CAT/realm/RealmBase.java`），即某条约束 `auth-constraint` 存在但角色列表为空就是彻底拒绝，后续约束不再看。`allRolesMode` 默认 `STRICT_MODE`，`role-name="*"` 只在 `AUTH_ONLY_MODE` / `STRICT_AUTH_ONLY_MODE` 下会放宽。

## Handshake semantics per Authenticator

`CAT/authenticator/AuthenticatorBase.java` 定义 `AUTH_HEADER_NAME = "WWW-Authenticate"`，四个产生挑战的实现各有取舍。

BASIC 直接解析 `Authorization` 头（`CAT/authenticator/BasicAuthenticator.java`），解析器是内部类 `BasicCredentials`，失败即造 `Basic realm="...", charset=UTF-8`（字符集由 `setCharset` 控制 ）。凭据在链路上是 base64，因此 `sendAuthInfoResponseHeaders`向后转发时要格外小心。

FORM 是唯一会改写请求语义的实现，`doAuthenticate()` 直接抛 `UnsupportedOperationException`（`CAT/authenticator/FormAuthenticator.java`），全部逻辑在 `doAuthenticateExtended()`：

- 非登录动作请求 → `saveRequest()` 存原始请求→ `forwardToLoginPage()` 转发到 `<form-login-page>`。
- 命中 `j_security_check` 常量（`CAT/authenticator/Constants.java`）→ 读 `j_username` / `j_password`（`Constants.java`）→ `realm.authenticate(username, password)`（`FormAuthenticator.java`）。
- 口令错 → `forwardToErrorPage()`，**不发 401**。
- 成功 → `register()` 后 303（HTTP/1.1）或 302 重定向回原 URI。

还原阶段 `restoreRequest()`把方法、头、cookie、请求体整体回填，若 HTTP method 被换掉则返回 `PASSED_CONSTRAINTS_NEED_REFRESH`——因为 GET 与 POST 可能落在不同约束上。`changeSessionIdOnAuthentication`（`AuthenticatorBase.java`，默认 true）与 `Constants.SESSION_ID_NOTE` 的组合用于阻断会话固定：登录时比对预期会话 ID，不符就作废（`FormAuthenticator.java`）。`cache=false` 时用户名口令被写进会话 note 以便逐请求再认证，这是一份真实的明文口令驻留。

DIGEST 的 11 版有几点与旧资料不同：挑战算法列表默认 `[SHA-256, MD5]`，会为每个算法各发一条 `WWW-Authenticate`（`CAT/authenticator/DigestAuthenticator.java`），`userhash` 明确不支持；nonce 用 `SHA-256(clientIP:timestamp:key)` 生成；`nonceValidity` 默认 5 分钟、nonce 缓存 1000 条 FIFO、`nc` 窗口 100、`validateUri` 默认开；构造器里 `setCache(false)`——服务端不缓存 DIGEST 认证结果，因为它拿不到明文口令。`checkForCachedAuthentication(request, response, false)` 也拒绝用 SSO 缓存的口令重放。安全性判断留给读者：Digest 的 H(A1) 等价于口令替代品，服务端一旦按 `{MD5}` 之类存 H(a1:realm:a2)，拿到库就等于拿到口令。

CLIENT-CERT 见下一节。SPNEGO 走 `GSSContext.acceptSecContext`（`CAT/authenticator/SpnegoAuthenticator.java`），响应体里带 `Negotiate` token，JaaS 配置缺省时指向 `conf/jaas.conf`、Kerberos 配置缺省 `conf/krb5.ini`（`CAT/authenticator/Constants.java`）。NONE 即 `NonLoginAuthenticator`，任何情况下都「认证成功」但不给角色（`CAT/authenticator/NonLoginAuthenticator.java`），作用是让 SSO 与 `HttpServletRequest.login()` 在同一 Host 内共用会话。

## SingleSignOn mechanism and placement

`CAT/authenticator/SingleSignOn.java` 的 `cache` 是 `ConcurrentHashMap<String,SingleSignOnEntry>`，键就是 cookie 值；cookie 名 `JSESSIONIDSSO`（`CAT/authenticator/Constants.java`），path 固定 `/`，`secure`/`httpOnly`/`Partitioned` 跟随会话 cookie 规则（`AuthenticatorBase.java`）。

`invoke()`（`SingleSignOn.java`）只做两件事：请求已有 Principal 就直接放行；否则拿 cookie 查 `SingleSignOnEntry`，命中则写 `REQ_SSOID_NOTE`，并且在 `requireReauthentication` 为 false 时直接把缓存的 Principal 与 authType 挂到请求上；查不到就下发一个 `Max-Age=0` 的删除 cookie。

条目本身记录 Principal、authType、用户名、口令，以及一组 `SingleSignOnSessionKey`（`CAT/authenticator/SingleSignOnEntry.java`、`SingleSignOnSessionKey.java` 的 `sessionId` + `contextName` + `hostName`）。`addSession()` 首次绑定时给会话挂 `SingleSignOnListener`（`SingleSignOnEntry.java`），会话销毁即回调 `sessionDestroyed()`（`SingleSignOn.java`）；`deregister()` 则遍历所有 key 调 `expire()`，`expire()` 沿 `engine.findChild(hostName)` → `host.findChild(contextName)` → `manager.findSession(sessionId)` → `session.expire()` 逐级找回来。这条链解释了为什么 key 里要存 host 与 context 名：**SSO 表是跨 Context 的，注销必须能定位到任意 Context 的会话**。

放置位置决定作用域。`AuthenticatorBase.startInternal()` 从自己的父容器开始逐级向上找 `SingleSignOn` Valve（`CAT/authenticator/AuthenticatorBase.java`），Context 级 pipeline 只有本 Context 的 Authenticator 能看到，因此要跨 Context 共享必须把 `<Valve className="org.apache.catalina.valves.SingleSignOn" />` 挂在 `<Host>` 或 `<Engine>` 上；实践上 Engine 是唯一能覆盖同 Host 全部 Context 又只装一份的位置。

再认证语义在 11 变复杂了。`requireReauthentication`（`SingleSignOn.java`）为 true 时 SSO 不代填 Principal，`AuthenticatorBase.checkForCachedAuthentication()`按 `ssoReauthenticationMode`（`DEFAULT`/`PRINCIPAL`/`PASSWORD`/`FULL`）决定用缓存 Principal 还是用缓存用户名口令去 `sso.reauthenticate()`。类注释列出了五种 auth-method 的回退方式，并点明 CLIENT-CERT 与 SPNEGO 场景下只缓存 Principal 不够用（`SingleSignOn.java`）。

跨节点的 SSO 表共享由集群模块的 `ClusterSingleSignOn` 承担（把注册/注销动作变成 tribes 消息广播），机制与放置约束见 [Cluster](/docs/CS/Framework/Tomcat/Cluster.md)。

## Credential storage and CredentialHandler

`CAT/CredentialHandler.java` 只有两个方法：`matches(input, stored)` 与 `mutate(input)`（生成存储值）。`RealmBase.authenticate(username, credentials)`（`CAT/realm/RealmBase.java`）先查存储值，查不到时仍调用 `getCredentialHandler().mutate(credentials)` 消耗一次散列时间，避免通过响应时延枚举用户；比对命中才 `getPrincipal(username)`。

| 实现 | 关键默认值 | 位置 |
| :--- | :--- | :--- |
| `MessageDigestCredentialHandler` | `DEFAULT_ITERATIONS = 1`，无 salt 无迭代时输出旧格式裸散列；支持 `{MD5}` / `{SHA}` 前缀 | `CAT/realm/MessageDigestCredentialHandler.java`、 |
| `SecretKeyCredentialHandler` | `DEFAULT_ITERATIONS = 20000`（PBKDF2，带密钥） | `CAT/realm/SecretKeyCredentialHandler.java` |
| `DigestCredentialHandlerBase` | `DEFAULT_SALT_LENGTH = 32` 字节，存储格式 `hexSalt$iterations$digest` | `CAT/realm/DigestCredentialHandlerBase.java`、、 |
| `NestedCredentialHandler` | `matches` 逐个尝试，`mutate` 只用第一个 | `CAT/realm/NestedCredentialHandler.java` |

Realm 未显式配置 handler 时，`startInternal()` 兜底 `new MessageDigestCredentialHandler()`（`CAT/realm/RealmBase.java`）。升级口令策略的正解是 `NestedCredentialHandler`：新算法放第一个，旧算法留在后面兜底，`mutate` 只按首个 handler 写新值，于是存量口令在用户下次改密时自然迁移。`<CredentialHandler>` 元素在 XML 里可嵌套（`CAT/startup/CredentialHandlerRuleSet.java`，层数上限由系统属性控制，默认 3）。注意 11 已经没有 `SHA256WithSaltCredentialHandler`（全树 grep 无匹配），旧文档里的类名要换。

生成散列值可直接用 RealmBase 自带的命令行工具（`CAT/realm/RealmBase.java`），它会依次试 `credentialHandlerClasses` 里登记的 `MessageDigestCredentialHandler` 与 `SecretKeyCredentialHandler`。

## User database: the built-in account store

`conf/tomcat-users.xml` 是 Tomcat 自带的账号库，它的装配是两个 XML 元素配一次 JNDI 查找：

```xml
<Resource name="UserDatabase" auth="Container"
          type="org.apache.catalina.UserDatabase"
          description="User database that can be updated and saved"
          factory="org.apache.catalina.users.MemoryUserDatabaseFactory"
          pathname="conf/tomcat-users.xml" />
<Realm className="org.apache.catalina.realm.UserDatabaseRealm" resourceName="UserDatabase" />
```

<div style="text-align: center;">

![tomcat-users.xml 到一次 isUserInRole](./img/userdatabase-identity.svg)

</div>

<p style="text-align: center;">图 3. 从 tomcat-users.xml 到一次 isUserInRole：文件由 Digester 解析一次进三张表，角色则在每次判定时回表里现查；下方两块是热加载的触发链与"为什么 11 里写不进去"。</p>

### Lookup timing

`UserDatabaseRealm.getUserDatabase()`（`CAT/realm/UserDatabaseRealm.java`）不是简单地 `lookup(resourceName)`，而是先 `context.lookup("comp/env")` 拿到 Context 私有命名上下文再查。源码里那句注释解释了为什么不放在 `startInternal()` 早段：**本地 JNDI 上下文那时还没初始化**。所以首次真正取库发生在 `startInternal()` 的最后（只是为了校验存在性），之后每次认证都重新 `lookup`——JNDI 缓存让这个动作很便宜，但也意味着换库时要重建 Realm。

`global` 属性决定查的是全局 JNDI 还是 `comp/env`；`resourceName` 默认就是 `"UserDatabase"`，改名字要同时改 `<Resource name>` 与 Realm 的 `resourceName`。

### MemoryUserDatabase in three maps

`MemoryUserDatabase`（`CAT/users/MemoryUserDatabase.java`）内部只有三张并发表加一把读写锁：

```java
    protected final Map<String,Group> groups = new ConcurrentHashMap<>();
    protected final Map<String,Role> roles = new ConcurrentHashMap<>();
    protected final Map<String,User> users = new ConcurrentHashMap<>();
    private final ReentrantReadWriteLock dbLock = new ReentrantReadWriteLock();
```

读路径（`findUser` / `findRole`）走读锁，`open()` / `save()` 走写锁。`open()` 的第一件事是把三张表清空再解析，解析失败会 `throws` 并把表清空（fail safe），文件不存在则只记一条 error 并把 `lastModified` 归零——后者是"文件缺失却在反复报错"的防护，避免每轮后台周期都刷一遍日志。

`save()` 的第一句是：

```java
        if (getReadonly()) {
            log.error(sm.getString("memoryUserDatabase.readOnly"));
```

而 `readonly` 的**默认值是 `true`**。也就是说，即使你自己写了代码调 `createUser()` + `save()`，默认配置下也只会拿到一条 error 日志。11 里 `manager` webapp 已被移除，运行时根本没有写入口——这个文件现在是纯配置，要改就改文件再让它热加载。

`MemoryUserDatabaseFactory`（`CAT/users/MemoryUserDatabaseFactory.java`）在 `readonly=false` 时会故意多走一步：

```java
        database.open();
        // Don't try something we know won't work
        if (!database.getReadonly()) {
            database.save();
        }
```

目的是把"不可写"这件事暴露在启动期，而不是等某次运行期写用户时才失败。

### Hot reload without a watcher

热加载不是文件监听器，是容器后台周期任务：

1. `ContainerBase` 的后台线程调 `Realm.backgroundProcess()`（默认周期由容器层级决定，常见 10 秒）；
2. `UserDatabaseRealm.backgroundProcess()` 直接转给 `database.backgroundProcess()`；
3. `MemoryUserDatabase.backgroundProcess()` 比对一个刚取的 `lastModified`，并且要求"距最后修改至少 2 秒"才真正 `open()`：

```java
                        if (this.lastModified != detectedLastModified &&
                                detectedLastModified + 2000 < System.currentTimeMillis()) {
```

那 2 秒是为了避开文件系统 1 秒精度导致的"读到写了一半的文件"。`watchSource` 默认 `true`，设成 `false` 则整个方法第一句就 return。热加载只影响**解析结果**：`Principal` 不缓存角色（见下文），所以权限判定立刻按新表走；但密码校验只在登录那一刻做一次，不会因为改了口令就踢掉已登录会话。

### Groups are a Tomcat extension

Servlet 规范只有 user 与 role。Tomcat 的 `catalina/users` 多了一层 Group：角色可以直接挂在 user 上，也可以挂在 group 上再由 user 继承。`UserDatabaseRealm.getRoles(user)` 与 `UserDatabasePrincipal.hasRole(role)` 都是**两处都查**——先 `user.getRoles()`，再遍历 `user.getGroups()` 逐个取 group 的角色。所以"把用户加进组"和"给用户直接加角色"在授权上等价，区别只在管理粒度。

`UserDatabasePrincipal` 是这里最反直觉的一处：它在构造时**只记住用户名**，每次 `getRoles()` / `hasRole()` 都回库现查（源码注释写明 roles are fetched from the database on each call rather than cached at construction time）。两个后果：

- 改表后权限立即生效，这是热加载有意义的前提；
- 每次 `request.isUserInRole(...)` 都是一次 map 查找，把角色判断写进内层循环会有可观测开销。

还有一条纯粹的坑：`hasRole("*")` 直接 `return true`。所以用 `request.isUserInRole("*")` 判断"是否已登录"会恒真——未认证的请求也返回 true。要判登录态应该看 `request.getUserPrincipal() != null` 或 `request.getRemoteUser()`。

### DataSourceUserDatabase

账户放到数据库时用 `DataSourceUserDatabase`（`CAT/users/DataSourceUserDatabase.java`，只有它才是真正的 JDBC 实现，其余 `users` 包下的类都是内存模型的零件）。它与内存版的差别全在表名列名可配：`userTable` / `userRoleTable` / `userGroupTable` / `groupTable` / `roleTable` / `groupRoleTable` 六张表名，`userNameCol` / `userCredCol` / `userFullNameCol` / `groupNameCol` / `roleNameCol` / `roleAndGroupDescriptionCol` 六个列名，外加 `dataSourceName` 指向一个 JNDI `DataSource`。它**不支持热加载**（没有 `backgroundProcess` 那套），改库立即对下一次查询生效，因为每次判定都发 SQL。

## Client certificate authentication

链路起点在握手期：`certificateVerification` 决定 JSSE 侧的 `setNeedClientAuth` / `setWantClientAuth`（`COY/util/net/AbstractEndpoint.java`），详见 [TLS](/docs/CS/Framework/Tomcat/TLS.md)。

证书到手有两种姿势：`SSLAuthenticator.getRequestCertificates()`（`CAT/authenticator/SSLAuthenticator.java`）先看 `jakarta.servlet.request.X509Certificate` 属性（`COY/util/net/SSLSupport.java`），没有就触发 `ActionCode.REQ_SSL_CERTIFICATE` 惰性向连接要。后者要求请求体尚未被消费，且受 `maxSavePostSize`（默认 4 KiB，`COY/org/apache/coyote/http11/AbstractHttp11Protocol.java`）限制，超量会抛 `IllegalStateException` 并被吞成认证失败。

Realm 侧 `RealmBase.authenticate(X509Certificate[])`（`CAT/realm/RealmBase.java`）在 `validate`（默认 true）打开时逐张 `checkValidity()`，然后 `getPrincipal(certs[0])`把 Subject DN 变成用户名，可换 `X509UsernameRetriever` / `X509SubjectDnRetriever` 定制取值。注意这一步只做有效期检查，**签名链的信任校验在握手期由 TLS 层完成**，把 `certificateVerification` 配成 `none` 时 Realm 拿到的是未经信任校验的自报证书。

`SSLAuthenticator.startInternal()`会主动体检并在两种情况下告警：Connector 上存在 `h2` ALPN（HTTP/2 既不允许重协商也不支持 PHA），或某个 `SSLHostConfig` 启用了 TLSv1.3 而 `isTls13RenegotiationAvailable()` 为 false（JSSE 无 PHA）。结论是：CLIENT-CERT 只有在所有虚拟主机都 `certificateVerification="required"` 时才可靠。

## JASPIC pre-processing

`AuthenticatorBase` 用 `JaspicContextState`（`CAT/authenticator/AuthenticatorBase.java`，一个 `AuthConfigProvider` + `ServerAuthConfig` 的 record）缓存模块发现结果，`getJaspicContextState()`经 `AuthConfigFactory.getFactory()` 取工厂，再以 `layer="HttpServlet"`、`appContext = virtualServerName + " " + contextPath`注册监听并 `getConfigProvider(...)`。`RegistrationListener.notify()`把缓存置空，配合读写锁保证并发请求看到一致的 JASPIC 状态。

请求期 `getJaspicRequestState()`造 `MessageInfoImpl` 并 `getServerAuthContext`，`authenticateJaspic()`调 `validateRequest`，成功后从 `Subject` 造 `GenericPrincipal`，并读取 map 里的 `jakarta.servlet.http.registerSession` 与 `jakarta.servlet.http.authType` 决定 `register()` 的 `alwaysUseSession` / `cache` 实参，最后把 `Subject` 存进 `REQ_JASPIC_SUBJECT_NOTE`。响应侧由 `secureResponseJaspic()`调 `secureMessageResponse`。`jaspicCallbackHandlerClass` 默认 `org.apache.catalina.authenticator.jaspic.CallbackHandlerImpl`。

`CAT/authenticator/jaspic/` 下 Tomcat 自带的实现是 `AuthConfigFactoryImpl`、`SimpleAuthConfigProvider`、`SimpleServerAuthConfig`、`SimpleServerAuthContext`、`MessageInfoImpl`、`CallbackHandlerImpl`、`PersistentProviderRegistrations`；持久注册写在 `conf/jaspic-providers.xml`（`CAT/authenticator/jaspic/AuthConfigFactoryImpl.java`）。`AuthConfigFactoryImpl` 本身由 JASPIC API 的工厂发现机制装载，与 Tomcat 的 `<Realm>` 体系完全平行：JASPIC 生效时模块自己负责挑战与响应，容器只做约束匹配与角色判定。

## Common Pitfalls

| 改了 `tomcat-users.xml` 权限没变 | 默认要走后台周期（`watchSource=true`，且要求文件改动 ≥2 秒前）才会重新解析；`watchSource=false` 则永远不重载 | `CAT/users/MemoryUserDatabase.java` 的 `backgroundProcess()` |
| 代码里 `createUser()` + `save()` 无声失败 | `readonly` 默认 `true`，`save()` 只打一条 error；要可写必须显式 `readonly="false"` | `CAT/users/MemoryUserDatabase.java` |
| `request.isUserInRole("*")` 恒为 true | `UserDatabasePrincipal.hasRole("*")` 直接返回 true；判登录态要用 `getUserPrincipal()` | `CAT/realm/UserDatabaseRealm.java` |

| 现象 | 根因 | 定位 |
| :--- | :--- | :--- |
| Realm 配在 Context 上却不生效 | 找 Realm 是就近向上递归，先看父级 | `CAT/core/ContainerBase.java` |
| SSO 只在一个应用里有效 | Valve 挂在 Context 上，其它 Context 的 Authenticator 找不到它 | `CAT/authenticator/AuthenticatorBase.java` |
| 登录后 403 而不是回到原页 | 原请求 method 与 GET 不同，重算约束后角色不再匹配 | `CAT/authenticator/FormAuthenticator.java` |
| `transport-guarantee="CONFIDENTIAL"` 直接 403 | `redirectPort` 未配或为 0 | `CAT/realm/RealmBase.java` |
| 反向代理终结 TLS 后约束判定异常 | `request.isSecure()` 为 false，需要 `RemoteIpValve` 改写 | `CAT/realm/RealmBase.java` |
| `<security-role-ref>` 像是没起作用 | 它只作用于 `isUserInRole()`，约束授权走 Realm 角色名 | `CAT/connector/Request.java` 对 `CAT/realm/RealmBase.java` |
| 角色别名生效路径不清 | `hasRole()` 会先查 Context 级 role mapping（来自 `PropertiesRoleMappingListener`） | `CAT/core/StandardContext.java` |
| 加了 `auth-constraint` 却全都拒绝 | 角色列表为空即 `denyfromall`，直接 break | `CAT/realm/RealmBase.java` |
| 无 `<login-config>` 却能用 `req.login()` | 容器补了 `DUMMY_LOGIN_CONFIG`（NONE） | `CAT/startup/ContextConfig.java` |
| 改密后旧散列无法校验 | 单一 handler 只认自己格式，需 `NestedCredentialHandler` | `CAT/realm/NestedCredentialHandler.java` |
| DIGEST 换算法后部分客户端失败 | 服务端会发多条 `WWW-Authenticate`，旧客户端只认 MD5 | `CAT/authenticator/DigestAuthenticator.java` |
| 会话固定防护误伤 | `SESSION_ID_NOTE` 与 `changeSessionIdOnAuthentication` 联动 | `CAT/authenticator/FormAuthenticator.java` |
| 爆破怎么试都锁不住 | `LockOutRealm` 被写在 `CombinedRealm` 里面，外层 Realm 的失败不计数 | `CAT/realm/LockOutRealm.java` |
| 只试两次就被锁 / 换个大小写又能试 | `caseSensitive` 默认 false，`Admin` 与 `admin` 共用计数 | `CAT/realm/LockOutRealm.java` |

`Authenticator` 与框架自身安全层（如 Spring Security 的过滤器链）是两套并行机制：容器认证发生在进入 Servlet 之前，框架认证发生在过滤器链内，二者对 `isUserInRole`、`authenticate()` 的语义并不等价，选型时只保留一层为主。

## Links

- [TLS](/docs/CS/Framework/Tomcat/TLS.md)
- [Tomcat](/docs/CS/Framework/Tomcat/Tomcat.md)
- [Connector](/docs/CS/Framework/Tomcat/Connector.md)
- [Start](/docs/CS/Framework/Tomcat/Start.md)
- [Spring Security](/docs/CS/Framework/Spring/Security.md)
- [Jetty Security](/docs/CS/Framework/Jetty/Security.md)

## References

- [Apache Tomcat 11.0 Realm Configuration](https://tomcat.apache.org/tomcat-11.0-doc/config/realm.html)
- [Apache Tomcat 11.0 Valve Configuration](https://tomcat.apache.org/tomcat-11.0-doc/config/valve.html)
- [Apache Tomcat 11.0 HTTP Connector Configuration](https://tomcat.apache.org/tomcat-11.0-doc/config/http.html)
- [RFC 7617 - The HTTP Basic Authentication Scheme](https://www.rfc-editor.org/rfc/rfc7617)
- [RFC 7616 - HTTP Digest Access Authentication](https://www.rfc-editor.org/rfc/rfc7616)
