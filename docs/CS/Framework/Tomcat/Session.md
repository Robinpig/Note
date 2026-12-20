## Introduction

`HttpSession` 是 Servlet 规范里唯一由**容器**（而不是应用）持有的服务端状态：应用只拿到一个 ID 与一个 Map，谁创建、谁过期、谁在停机时把它写盘、谁在集群里复制，全在容器侧。所以「session 丢了」「session 打满内存」「改了 cookie 属性没生效」这些问题，基本都要落到 Tomcat 的 `Manager` 上才解释得清。

> 源码基准：`E:\Projects\apache-tomcat-11.0.26`（11.0.26 源码树；文中路径相对其 `java/` 根，不标行号）。

本文覆盖 session 的创建与 ID 下发、`Manager` 的层次、过期与持久化的真实节奏、以及 cookie 属性由谁决定。事实基于 **Tomcat 11.0.26**。

## Creation and ID

`request.getSession()` 第一次被调用时，`Request` 走到 `Context` 的 `Manager`，由它创建 `StandardSession` 并登记；同一个请求内再取返回同一实例。ID 由 `SessionIdGenerator` 用 `SecureRandom` 生成——这也解释了为什么熵源会拖慢启动：JVM 卡在 `/dev/random` 上时，第一个 session 的创建会跟着卡住。

ID 的下发有两条路：默认走 `Set-Cookie: JSESSIONID=...`；另一条是 URL 重写（`;jsessionid=...`），但**只有应用显式调用 `response.encodeURL()` / `encodeRedirectURL()` 时才会出现**，不是容器自己偷偷加的。这条路径是「URL 里带 jsessionid 会泄露 session」的来源，不确定有没有被用到时，按「日志里 grep `jsessionid`」验证最快。

## Where the State Lives

应用拿到的 `HttpSession` 不是 `StandardSession` 本身，而是一层 `StandardSessionFacade`：两者实现同一个接口，facade 只是把调用转发给内部的 `StandardSession`，同时挡住 `instanceof StandardSession` 这种往容器实现里的强转。所以「注入一个 mock session」在 Tomcat 上总能成，而「把 session 强转成 Tomcat 的类」在跨容器代码里必然炸。

`StandardSession` 里放属性的是一张并发 Map（`ConcurrentHashMap`），这是「多线程同时 `setAttribute` 不会损坏结构」的来源——但**它保证的只是 Map 本身**，存进去的对象是不是线程安全，容器不管。

时间戳有两个，语义不同：

- `thisAccessedTime`：当前这次请求的时间，每次 `access()` 刷新
- `lastAccessedTime`：上一次请求的时间（`access()` 里先把 `thisAccessedTime` 挪过来，再写入当前时间）

`access()` 由 `Request` 在请求回收时触发一次，不是每次 `getAttribute` 都刷新；`accessCount` 统计的是访问次数，MBean 上的 `sessionMaxAliveTime` 之类统计都建立在这两个时间戳上。并发请求打到同一个 session 时，这两个值会互相追赶，所以拿它们做「用户最后活跃时间」的精确判断并不可靠。

## Manager Hierarchy

`Manager` 是一个接口，实现分三族，选哪一族决定了「session 存在哪、怎么容错」：

| 实现 | 位置 | 适用 |
| :-- | :-- | :-- |
| `StandardManager` | 默认，纯内存 + 停机落盘 | 单机；重启后 session 是否还在取决于 `pathname` |
| `PersistentManager` + `Store` | 内存 + 换出到 `FileStore` / `JDBCStore` | 需要限制内存占用或跨重启保留 |
| `DeltaManager` / `BackupManager` | `ClusterManager`，走 tribes 复制 | 多节点会话复制，见 [Cluster](/docs/CS/Framework/Tomcat/Cluster.md) |

三族共享 `ManagerBase` 的过期逻辑与统计（`activeSessions`、`sessionCounter`、`expiredSessions`），差异在「session 实例的生命周期挂在哪」。

## Expiry

`maxInactiveInterval` 默认 **1800 秒**（`web.xml` 的 `<session-config>` 可以覆盖；`ManagerBase` 建 session 时按 `context.getSessionTimeout() * 60` 换算，也就是 Context 的 `sessionTimeout` 属性以**分钟**计）。关键点是**过期不是每个请求检查一遍**，而是两级节流：

```java
// org/apache/catalina/session/ManagerBase.java
@Override
public void backgroundProcess() {
    count = (count + 1) % processExpiresFrequency;
    if (count == 0) {
        processExpires();
    }
}

public void processExpires() {
    long timeNow = System.currentTimeMillis();
    Session[] sessions = findSessions();
    int expireHere = 0;
    for (Session session : sessions) {
        if (session != null && !session.isValid()) {
            expireHere++;
        }
    }
    ...
}
```

`backgroundProcess()` 并不是每次都扫，而是每 `processExpiresFrequency` 次才真正跑一轮 `processExpires()`；而 `backgroundProcess()` 自己由容器后台线程按 `backgroundProcessorDelay`（默认 10 秒）驱动。两级相乘，默认节奏是**约 60 秒扫一遍**，一轮里对每个 session 调 `isValid()` 判定是否超时。所以：

- 实际过期时刻会比 `maxInactiveInterval` 晚一点，最多晚一个扫描周期——写「30 分钟准点踢人」的验收用例会因此失败
- `backgroundProcess()` 自身的驱动者是容器的后台线程，它被卡住则过期整体停摆（线程侧的细节见 [threads](/docs/CS/Framework/Tomcat/threads.md)）
- 每次扫描是 `findSessions()` 全量遍历，session 数量上十万时这一步本身要考虑代价
- 反代或客户端仍持有旧 `JSESSIONID` 时，`getSession(false)` 返回 `null`、`getSession()` 新建一个，表现为「偶发掉登录」

## Persistence

`StandardManager` 的 `pathname` 指向跨重启持久化的文件（相对该 Context 的 `work` 目录），但它的**默认值是 `null`——11 默认不做任何持久化**，这是「改了配置重启后 session 还是全丢」最常见的原因：`pathname` 没配，重启即清空。把它设成非空路径后，停机时 session 被序列化写入、启动时读回；attribute 里只要有一个不可序列化的对象，整条 session 会被丢弃并打 WARN——这是「重启后一部分用户掉登录」的另一个根因。

`PersistentManager` 走的是另一套：`maxIdleSwap`（空闲多久换出）、`maxIdleBackup`（空闲多久备份）、`minIdleSwap` 配合 `Store` 决定换出策略，内存里只留活跃 session。

## ID Change and Fixation

「登录前后换一个 session id」是防 session fixation 的标准动作，Tomcat 侧有两层：

- **框架自动做**：`FormAuthenticator` 在认证成功后调用 `request.changeSessionId()`，所以表单登录不用自己写
- **应用自己做**：Servlet 3.1 起 `HttpServletRequest.changeSessionId()` 是规范方法，自定义登录逻辑里要显式调它

`changeSessionId()` 换的是 id 与 cookie，`StandardSession` 的属性和 `creationTime` 都保留——这正是它和「旧 session 失效 + 新建一个」的区别，后者会把用户刚填的状态一起丢掉。集群下换 id 还要广播一次 `EVT_CHANGE_SESSION_ID`（见 [Cluster](/docs/CS/Framework/Tomcat/Cluster.md)），否则其他节点还拿着旧 id。

## Monitoring

`Manager` 在 JMX 上注册为 `Catalina:type=Manager,context=<path>,host=<host>`，常用的属性：

| 属性 | 含义 | 怎么读 |
| :-- | :-- | :-- |
| `activeSessions` | 当前登记的 session 数 | 含尚未被扫描到的过期项，不等于在线人数 |
| `sessionCounter` | 累计创建过的 session 数 | 与 `activeSessions` 的比值约等于「用户回访率」 |
| `expiredSessions` | 累计过期数 | 长期为 0 通常是扫描没跑或超时配得太长 |
| `sessionMaxAliveTime` | 历史最长存活秒数 | 判断 `maxInactiveInterval` 是否配得过长 |
| `processingTime` | 累计过期扫描耗时 | 上量后能看出 `findSessions()` 的代价 |

## Cookie Attributes

`JSESSIONID` 的 `HttpOnly` / `Secure` / `SameSite` 不是 Session 代码硬编码的，而是由 Context 的 `CookieProcessor` 与 `useHttpOnly` 决定：

- `useHttpOnly` 默认 `true`，即默认就挡住 JS 读取
- `Secure` 取决于请求是否走 TLS（或显式配置），在 TLS 终结于反代时必须让 Tomcat 知道这是 https，否则 cookie 不带 `Secure`
- `SameSite` 由 `CookieProcessor` 的 `sameSiteCookies` 控制，默认不设置；跨站场景（前后端不同域）漏配它，表现是「登录接口 200 但后续请求 401」

## Common Pitfalls

- **热部署会清空 session**：`autoDeploy` 销毁整个 `Context`，`Manager` 跟着销毁；只有 `reloadable=true` 的热加载（新建 `WebappClassLoader` 而 Context 不销毁）才保留 session
- **session 里放大对象**：`Manager` 只负责持有引用，不负责压缩；复制族还会把它序列化后广播，直接把网络与 GC 拖下水
- **`StandardManager` 不清理 attribute**：应用 `removeAttribute` 之外没有任何「自动瘦身」，长期存活的 session 会持续持有引用链，进而钉住 classloader（见 [memory](/docs/CS/Framework/Tomcat/memory.md)）
- **`activeSessions` 不等于在线用户数**：它包含所有未过期的 session，包括过期扫描还没跑到的那些
- **`maxActiveSessions` 默认 `-1`（不限）**：一旦设成正数，触顶后 `createSession` 直接抛 `IllegalStateException`，表现是「随机一部分用户登录失败」，日志里只有一句 `createSession: Too many active sessions`
- **把容器对象塞进 session**：`HttpServletRequest`、`ServletContext` 这类引用既不可序列化、也会把容器内部结构钉住；持久化族直接丢弃整条 session，复制族在序列化处报错
- **用共享文件系统放 `pathname`**：`SESSIONS.ser` 是「单机重启快照」，不是共享存储；多节点指向同一文件会互相覆盖，且写入不是原子的
- **`sessionCookiePath` 配小**：默认是 Context path，改写成 `/` 会在同域多应用间共享 cookie，多个应用各有一套 session 时表现为「互相踢下线」

## Links

- [Tomcat](/docs/CS/Framework/Tomcat/Tomcat.md)
- [Container](/docs/CS/Framework/Tomcat/Container.md)
- [Security](/docs/CS/Framework/Tomcat/Security.md)

## References

- [Jakarta Servlet 6.1 Specification](https://jakarta.ee/specifications/servlet/6.1/)
- [The Manager Component](https://tomcat.apache.org/tomcat-11.0-doc/config/manager.html)
- [Apache Tomcat 11.0.26 源码](https://github.com/apache/tomcat/tree/11.0.26)
