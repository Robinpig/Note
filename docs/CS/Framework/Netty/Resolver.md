## Introduction

Netty 的地址解析分两层：

- **`resolver` 模块**：通用抽象。`NameResolver<InetAddress>` 负责「名字 → 地址」，`AddressResolver<InetSocketAddress>` 负责「`SocketAddress` → `InetSocketAddress`」，两者都是**异步接口**，结果写进 `Promise`，回调调度在传入的 `EventExecutor` 上
- **`resolver-dns` 模块**：在前者之上实现完整 DNS 客户端 `DnsNameResolver`，支持 A/AAAA/CNAME/PTR/SRV/MX 等记录、EDNS0、TTL 缓存、多服务器轮询、search domain 与 TCP 回退

两层的价值分工很明确：`Bootstrap` 只和 `AddressResolver` 打交道，**换掉解析实现就等于换一个 `NameResolver`**，上层代码一行不用改。

## The Chain

<div style="text-align: center;">

![解析链主干与分叉](./img/resolver-chain.svg)

</div>

<p style="text-align: center;">图 1. 解析链主干：自上而下是 Group → AddressResolver → NameResolver，`HostsFileEntriesResolver` 只是 `AddressResolver` 里的一个短路分支。</p>

| 层 | 职责 | 是否可替换 |
| :--- | :--- | :--- |
| `AddressResolverGroup` | 按 `EventExecutor` 缓存 resolver 实例，随其终止而销毁 | 可整体替换（换一个 group 子类） |
| `AddressResolver<InetSocketAddress>` | 类型判定、已解析判定、hosts 短路 | 基本固定（`InetSocketAddressResolver` 就够） |
| `NameResolver` | 真正查名字 | **这一层才是扩展点** |

## AddressResolverGroup

`AddressResolverGroup` 是「resolver 的容器 + 生命周期管理者」。它的核心是一个按 `EventExecutor` 索引的 map：

```java
    public AddressResolver<T> getResolver(final EventExecutor executor) {
        ObjectUtil.checkNotNull(executor, "executor");

        if (executor.isShuttingDown()) {
            throw new IllegalStateException("executor not accepting a task");
        }

        AddressResolver<T> r;
        synchronized (resolvers) {
            r = resolvers.get(executor);
            if (r == null) {
                final AddressResolver<T> newResolver;
                try {
                    newResolver = newResolver(executor);
                } catch (Exception e) {
                    throw new IllegalStateException("failed to create a new resolver", e);
                }

                resolvers.put(executor, newResolver);

                final FutureListener<Object> terminationListener = future -> {
                    synchronized (resolvers) {
                        resolvers.remove(executor);
                        executorTerminationListeners.remove(executor);
                    }
                    newResolver.close();
                };

                executorTerminationListeners.put(executor, terminationListener);
                executor.terminationFuture().addListener(terminationListener);

                r = newResolver;
            }
        }

        return r;
    }
```

四个必须知道的行为：

- **一个 executor 一个 resolver**。同一个 `EventLoop` 上的所有 channel 共享同一个 resolver 与其缓存；不同 loop 各自一份。**缓存不跨 loop 共享**，这是无锁设计的前提
- **executor 已在关闭中会抛 `IllegalStateException("executor not accepting a task")`**，不是返回 null
- **`resolvers` 是普通 `HashMap` + 方法内 `synchronized`**，只在这一处加锁；解析热路径不碰它
- **terminationFuture 监听器负责 close**：executor 关掉时自动 `newResolver.close()`。所以**不要手动 close 单个 resolver**，那会与缓存语义打架；要关就关整个 group

默认实现只有一个公开单例：

```java
public final class DefaultAddressResolverGroup extends AddressResolverGroup<InetSocketAddress> {

    public static final DefaultAddressResolverGroup INSTANCE = new DefaultAddressResolverGroup();

    private DefaultAddressResolverGroup() { }

    @Override
    protected AddressResolver<InetSocketAddress> newResolver(EventExecutor executor) throws Exception {
        return new DefaultNameResolver(executor).asAddressResolver();
    }
}
```

`newResolver` 的返回值是 **`DefaultNameResolver` 包成 `AddressResolver`**（`asAddressResolver()` 就是 `new InetSocketAddressResolver(executor, this)`）。也就是说：**不显式配置 DNS 时，`Bootstrap` 用的是 JDK 的阻塞查询**。生产环境要异步解析必须显式指定 `DnsAddressResolverGroup`。

`NoopAddressResolverGroup` 是另一个极端：不解析，原样返回；`resolve` 只在地址本来就已解析时成功。适合「确定传进来的都是 IP」的压测场景。

## AddressResolver Contract

`AbstractAddressResolver` 把模板方法铺好了，子类只实现三个钩子（`doIsResolved`、`doResolve`、`doResolveAll`）：

```java
    @Override
    public final Future<T> resolve(SocketAddress address) {
        if (!isSupported(checkNotNull(address, "address"))) {
            // Address type not supported by the resolver
            return executor().newFailedFuture(new UnsupportedAddressTypeException());
        }

        if (isResolved(address)) {
            // Resolved already; no need to perform a lookup
            @SuppressWarnings("unchecked")
            final T cast = (T) address;
            return executor.newSucceededFuture(cast);
        }
```

三条短路规则，顺序不能换：

1. **类型不支持 → 失败 future**，错误是 `UnsupportedAddressTypeException`。所以让 `AddressResolver<InetSocketAddress>` 去解 `DomainSocketAddress` 会得到失败，不是异常抛出
2. **已解析 → 直接成功**。`InetSocketAddress` 的「已解析」判据是 `!isUnresolved()`，即 `InetAddress` 非空。这也是为什么传 `InetSocketAddress.createUnresolved(...)` 才会触发真正查询
3. **否则建 promise 并调 `doResolve`**，异常转成失败 future

`resolve(address, promise)` 是同一套逻辑的「外部 promise」版本，失败时会 `promise.setFailure(...)` 而**不会**动 executor 的 future——这个重载是为了让调用方能复用已有 promise，省一次分配。

## Hosts File Shortcut

`InetSocketAddressResolver` 在交给 `NameResolver` 之前，先问一遍 hosts 文件：

- `HostsFileEntriesResolver` 的默认实现 `DefaultHostsFileEntriesResolver` 解析 `/etc/hosts`（Windows 为 `%SystemRoot%\System32\drivers\etc\hosts`）
- 命中则直接返回对应 `InetAddress`，**不发任何 DNS 查询**
- hosts 文件被修改时靠文件 mtime 检测重载，不需要重启

这也是排查「DNS 改了不生效」的第一现场：先看 hosts 里有没有那条记录。

## NameResolver Implementations

### DefaultNameResolver

```java
    @Override
    protected void doResolve(String inetHost, Promise<InetAddress> promise) throws Exception {
        try {
            promise.setSuccess(SocketUtils.addressByName(inetHost));
        } catch (UnknownHostException e) {
            promise.setFailure(e);
        }
    }
```

它的 javadoc 写得很直白：`Note that this resolver performs a blocking name lookup from the caller thread.`——**在调用线程上阻塞**。如果这个调用发生在 `EventLoop` 线程（`Bootstrap.resolve` 默认就在 loop 里），那么整个 loop 会被 DNS 卡住，同一 loop 上的所有连接一起停摆。

所以 `DefaultNameResolver` 是「能跑通」的实现，不是「能上生产」的实现。`doResolveAll` 对称，用 `SocketUtils.allAddressesByName`。

### RoundRobinInetAddressResolver

包装另一个 `NameResolver`，在 `resolveAll` 的多条结果上做**轮询**，用于简单客户端负载均衡。注意它只能解决「同一域名多 A 记录」的分散，**管不了健康检查**——一条挂掉的地址仍会被轮到。

`CompositeNameResolver` 则按顺序组合多个 resolver，**第一个成功即返回**，可实现「先查内网 DNS，失败再查公网」的降级链。

## DnsNameResolver

### What Makes It Different

`DnsNameResolver` 自己就是 DNS 客户端：自建 channel 发 DNS 报文、自己解析响应、自己做缓存。相对于 JDK 的 `getByName`：

- **不阻塞调用线程**，查询结果以 future 形式回来
- **能控制**超时、重试次数、服务器列表、EDNS0 载荷、search domain
- **CNAME 链、TTL 缓存、负数缓存**都由自己管

### Defaults

```java
    static {
        if (NetUtil.isIpV4StackPreferred() || !anyInterfaceSupportsIpV6()) {
            DEFAULT_RESOLVE_ADDRESS_TYPES = ResolvedAddressTypes.IPV4_ONLY;
        } else {
            if (NetUtil.isIpV6AddressesPreferred()) {
                DEFAULT_RESOLVE_ADDRESS_TYPES = ResolvedAddressTypes.IPV6_PREFERRED;
            } else {
                DEFAULT_RESOLVE_ADDRESS_TYPES = ResolvedAddressTypes.IPV4_PREFERRED;
            }
        }
```

默认地址族是**从 JVM 属性推出来的**：`java.net.preferIPv4Stack` 为真、或本机没有任何 IPv6 接口时是 `IPV4_ONLY`；`preferIPv6Addresses` 为真时 `IPV6_PREFERRED`；否则 `IPV4_PREFERRED`。

同一段静态块还做两件事：

- **search domain 从 `/etc/resolv.conf` 读**（Windows 走 `getSearchDomainsHack()`），失败就空数组
- **`UnixResolverOptions` 也来自 `/etc/resolv.conf` 的 `options` 行**，失败则用默认 builder

构造器里把「没配」的参数落到这些系统默认上：

```java
        this.queryTimeoutMillis = queryTimeoutMillis >= 0
            ? queryTimeoutMillis
            : TimeUnit.SECONDS.toMillis(DEFAULT_OPTIONS.timeout());
        this.resolvedAddressTypes = resolvedAddressTypes != null ? resolvedAddressTypes : DEFAULT_RESOLVE_ADDRESS_TYPES;
        this.recursionDesired = recursionDesired;
        this.maxQueriesPerResolve = maxQueriesPerResolve > 0 ? maxQueriesPerResolve : DEFAULT_OPTIONS.attempts();
```

注意 `maxQueriesPerResolve` **默认等于 `resolv.conf` 的 `attempts`**（通常 2），不是无限。也就是说 A + AAAA 双查时，总查询次数很快见底——这是「明明配了双栈却只查了一条」的常见原因。

`DnsNameResolverBuilder` 的其他默认值：

| 参数 | 默认 | 说明 |
| :--- | :--- | :--- |
| `recursionDesired` | `true` | 置 RD 位，让递归服务器代为追查 |
| `maxPayloadSize` | `4096` | EDNS0 UDP 载荷上限 |
| `optResourceEnabled` | `true` | 是否带 OPT 记录 |
| `decodeIdn` | `true` | 允许非 ASCII 域名转 punycode |
| `datagramChannelStrategy` | `ChannelPerResolver` | 见下文 |
| `queryTimeoutMillis` | `-1`（取 resolv.conf） | 单次查询超时 |

### The Resolve Path

```java
        final InetAddress address = NetUtil.createInetAddressFromIpAddressString(inetHost);
        if (address != null) {
            // The inetHost is actually an ipaddress.
            promise.setSuccess(address);
            return;
        }

        final String hostname = hostname(inetHost);

        InetAddress hostsFileEntry = resolveHostsFileEntry(hostname);
        if (hostsFileEntry != null) {
            promise.setSuccess(hostsFileEntry);
            return;
        }

        if (!doResolveCached(hostname, additionals, promise, resolveCache)) {
            ChannelFuture f = resolveChannelProvider.nextResolveChannel(promise);
            if (f.isDone()) {
                doResolveNow(f, hostname, additionals, promise, resolveCache);
            } else {
                f.addListener((ChannelFutureListener) f1 ->
                        doResolveNow(f1, hostname, additionals, promise, resolveCache));
            }
        }
    }
```

短路顺序是**逐层变便宜**：

1. **空 host → loopback**，与 `InetAddress.getByName("")` 行为对齐
2. **本来就是 IP 字面量 → 直接成功**，连 hosts 都不查
3. **hosts 文件命中 → 成功**
4. **缓存命中 → 成功**（`doResolveCached` 按「优先地址族」的顺序挑一条）
5. **才去建通道发查询**

第 5 步在 4.2 里改成了 `resolveChannelProvider.nextResolveChannel(promise)`——**通道由策略决定，可能复用也可能新建**，建通道本身是异步的（因此要 `isDone()` 分流，再加监听器）。

`doResolveCached` 的细节值得一提：缓存里可能同时有 A 和 AAAA 两条，它不是「随便返回一条」，而是**按 `resolvedInternetProtocolFamilies` 的顺序找第一个匹配类型的条目**；若缓存条目带 cause（负数缓存），则直接 `tryFailure`。

### Cache

缓存实现是 `DefaultDnsCache`，三个 TTL 参数都有上限保护：

```java
    public DefaultDnsCache(int minTtl, int maxTtl, int negativeTtl) {
        this.minTtl = Math.min(Cache.MAX_SUPPORTED_TTL_SECS, checkPositiveOrZero(minTtl, "minTtl"));
        this.maxTtl = Math.min(Cache.MAX_SUPPORTED_TTL_SECS, checkPositiveOrZero(maxTtl, "maxTtl"));
        if (minTtl > maxTtl) {
            throw new IllegalArgumentException(
                    "minTtl: " + minTtl + ", maxTtl: " + maxTtl + " (expected: 0 <= minTtl <= maxTtl)");
        }
        this.negativeTtl = Math.min(Cache.MAX_SUPPORTED_TTL_SECS, checkPositiveOrZero(negativeTtl, "negativeTtl"));
    }
```

- **`minTtl`**：服务端给的 TTL 太小时抬到这个值，防抖
- **`maxTtl`**：太大时压下来，防止改了记录长时间不生效
- **`negativeTtl`**：负数缓存（NXDOMAIN / 查询失败）的存活时间。**默认 0，即不缓存失败**——所以解析失败会在每次连接时重查，这也是故障时 QPS 打满 DNS 的原因
- 三个值都 `checkPositiveOrZero`，负数直接抛

`DnsCache` 是接口，要接本地缓存（比如 Caffeine）可以实现自己的；`NoopDnsCache` 用于「每次都必须查」的场景。

### Server Address Providers

`DnsServerAddressStreamProvider` 决定「问谁」。默认 `DnsServerAddressStreamProviders.platformDefault()`：

- **macOS 特殊处理**：若 classpath 上有 `netty-resolver-dns-native-macos`，加载 `MacOSDnsServerAddressStreamProvider` 走系统解析器；没有则打 warn 并退回系统默认。日志原文是 `Can not find ... in the classpath, fallback to system defaults. This may result in incorrect DNS resolutions on MacOS.`
- **其他平台**：读 `/etc/resolv.conf`（`UnixResolverDnsServerAddressStreamProvider`），Windows 走系统 API

`DnsServerAddressStream` 是「一次解析要依次问的服务器序列」，`RotationalDnsServerAddressStream` 在多次解析间轮转起始服务器，起到分散负载的作用。

### Channel Strategy

```java
public enum DnsNameResolverChannelStrategy {
```

两个值的取舍都在**源端口随机性**上：

- **`ChannelPerResolver`（默认）**：整个 resolver 用一个 channel，所有查询共用同一个源端口。javadoc 直接点出风险：`To minimize the risk of spoofing integrators should ideally use multiple resolvers randomly`，并引用 RFC 5452 第 9.2 节
- **`ChannelPerResolution`**：每次解析新建 channel，**源端口天然随机**，抗欺骗最好，也最适合 Kubernetes 这类 DNS 频繁变化的环境；代价是每次解析都要开/关 socket

选型建议：**长跑服务用默认 + 多个 resolver 实例随机取用**，或直接 `ChannelPerResolution`；短命客户端无所谓。

### Query Protection

4.2 新增了查询防护，`DnsNameResolverBuilder` 上有两个开关：

- **大小写随机化**：把查询名里的字母随机改大小写，服务器回显必须一致，能挡掉一部分伪造响应
- **DNS Cookie**：按 RFC 7873 在请求里带 cookie，服务器回显校验

两者任一开启就构造 `DnsQueryProtection`，否则为 `null`（零额外开销）。这两个机制挡的是**响应伪造**，不是加密——DNS over TLS/HTTPS 不在本模块能力内。

## Tuning and Pitfalls

- **`Bootstrap` 不显式配置就用 JDK 阻塞解析**：`DefaultAddressResolverGroup` 的默认实现是 `DefaultNameResolver`，在 loop 线程上阻塞
- **`maxQueriesPerResolve` 默认取 `resolv.conf` 的 `attempts`**：双栈查询很快用尽，看到「只解析出一族地址」先查这里
- **`negativeTtl` 默认 0**：故障域下每次连接都重查 DNS，容易把 DNS 打挂；生产建议给个 10~30 秒
- **`ChannelPerResolver` 单实例 = 单源端口**：有抗欺骗要求时要么多实例随机，要么换 `ChannelPerResolution`
- **`DefaultAddressResolverGroup.INSTANCE` 是全局单例**：它的 resolver 缓存挂在各自 executor 上，不能用来做「每个业务独立 DNS 配置」
- **手动 `close()` 单个 resolver**：会与 group 缓存冲突，下次 `getResolver` 拿到的是已关闭实例
- **hosts 文件优先于 DNS**：调试时「DNS 明明改了却不生效」，先看 hosts
- **解析成功不等于可连接**：`resolve` 只保证拿到 `InetAddress`，可达性由后续 connect 决定

## Links

- [Netty](/docs/CS/Framework/Netty/Netty.md)
- [Bootstrap](/docs/CS/Framework/Netty/Bootstrap.md?id=resolve)
- [Channel](/docs/CS/Framework/Netty/Channel.md)
- [EventLoop](/docs/CS/Framework/Netty/EventLoop.md)
- [Framework 总索引](/docs/CS/Framework/README.md)

## References

1. [Netty 4.2 Javadoc - AddressResolverGroup](https://netty.io/4.2/api/io/netty/resolver/AddressResolverGroup.html)
2. [Netty 4.2 Javadoc - DnsNameResolver](https://netty.io/4.2/api/io/netty/resolver/dns/DnsNameResolver.html)
3. [Netty 4.2 Javadoc - DnsNameResolverBuilder](https://netty.io/4.2/api/io/netty/resolver/dns/DnsNameResolverBuilder.html)
4. [RFC 5452 - DNS Spoofing Countermeasures](https://www.rfc-editor.org/rfc/rfc5452)
5. [RFC 7873 - DNS Cookies](https://www.rfc-editor.org/rfc/rfc7873)
