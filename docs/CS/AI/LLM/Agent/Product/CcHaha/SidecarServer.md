## Introduction

> 版本基线：v0.9.6（本地源码 `E:/Projects/cc-haha-0.9.6`），与 v0.7.7 的差异见 Version Check 一节。

[RuntimeTopology](/docs/CS/AI/LLM/Agent/Product/CcHaha/RuntimeTopology.md) 把 cc-haha 拆成五层进程，其中第三层是**合并 sidecar**：一个跑在 `127.0.0.1:3456` 上的 `Bun.serve`。它同时是三样东西——桌面 UI 的后端（HTTP REST + WebSocket）、CLI 子进程的宿主（spawn 与 `/sdk/` 通道）、以及手机 H5、远端桌面设备、桌宠、用量挂件的入口。

这一页只回答一个问题：**一个请求进来，先被谁拦、按什么顺序拦、拦不住时回什么**。

**它不是一个「本地就安全」的服务**。环回地址只说明「只有本机能连」，不说明「连上来的是自己人」——同一台机器上的任何进程、任何浏览器标签页都能往 `127.0.0.1:3456` 发请求。所以四个能力面各带一道门，控制面还额外上锁。

## Where The Gates Sit

<div style="text-align: center;">

![](./img/cchaha-sidecar-gates.svg)

</div>

<p style="text-align: center;">图 1. 一条 fetch 里的四段门：先答特例、再定身份、再过 CORS、最后按前缀分派能力面；右栏是六个身份来源、控制面加锁与三条失败出口。</p>

左列是一条请求的固定路径，右栏是它可能用到的凭证与出口。**顺序是硬的**：特例必须先答（Electron 靠 `/health` 判断 sidecar 是否就绪，不能等鉴权与索引），身份必须在 CORS 之前（CORS 的放行条件依赖「是不是远端桌面客户端」），能力面分派必须在最后（每个分支自己再校验一次）。

## The Order Of The Gates

整个 handler 在 `src/server/index.ts` 的 `startServer()` 里（该文件 1,337 行），`fetch` 按下面的次序展开：

| # | 位置 | 做什么 | 为什么不放在后面 |
| :--- | :--- | :--- | :--- |
| 1 | `isMigrationRuntimePath` | 迁移校验专用路径 | 数据迁移期间要让维护进程还能操作这个 server |
| 2 | `/api/public-access/p2p/endpoint` | 桌面 WebRTC 隐藏窗口的 P2P 通道 | 它有自己的每次启动令牌，且必须校验来源是环回 |
| 3 | `/health` | 探活 | Electron 用它判断 sidecar 起没起；不能依赖鉴权、配置与索引 |
| 4 | `/api/server-pair/claim` | 配对码领取 | 领取时手机**还没有**令牌，只能靠「一次性 80 位码 + 5 次锁死」保护 |
| 5 | 工具桥 | `/api/scheduled-task-tools`、`/api/theme-diy-tools`、会话协作、Browser Use 工具动作、`/api/computer-use/live-preview` | 这些是 CLI 里的模型反向调服务，凭 session credential，不是用户令牌 |
| 6 | 身份与 CORS | `classifyH5Request` + `resolveCors` | 之后所有分支都要用这两份结果 |
| 7 | 能力面分派 | `/ws/`、`/ws/browser-use-live/`、`/sdk/`、`/preview-fs/`、`/local-file/`、`/api/`、`/proxy/`、静态 H5 | 命中即处理，都没命中回 404 |

第 3 步的 `/health` 是三行硬编码，连 CORS 都是写死的：

```typescript
        if (url.pathname === '/health') {
          return Response.json(
            { status: 'ok', timestamp: new Date().toISOString(),
              protocolVersion: SERVER_PROTOCOL_VERSION, serverMode },
            { headers: { 'Access-Control-Allow-Origin': '*', 'Cache-Control': 'no-store' } },
          )
        }
```

`Access-Control-Allow-Origin: *` 在这里不是疏忽：探活不返回任何会话数据，而 Electron 的探测请求带的是一个不稳定 origin。

第 4 步的配对领取有个反向设计——**主动拒绝陌生浏览器 origin**：

```typescript
          const isForeignBrowserOrigin =
            Boolean(pairOrigin) && pairOrigin !== 'file://' && pairOrigin !== 'null' && pairOrigin !== url.origin
          if (isForeignBrowserOrigin) {
            return Response.json({ error: 'Cross-origin browser pairing claim is not allowed',
              code: 'PAIRING_ORIGIN_FORBIDDEN' }, { status: 403 })
          }
```

理由写在注释里：领取码是一次性 80 位码、只有 5 次尝试机会（`ServerPairingService` 里的 5-attempt lockout）。如果任意网页都能触发一次尝试，恶意页面就能在你打开配对窗口的那几分钟里把机会打光。

## Four Identities

身份判定只有一个函数：`h5AccessPolicy.ts` 的 `classifyH5Request`，返回值是一个四值联合类型。

| 档位 | 判据 | 谁落到这里 |
| :--- | :--- | :--- |
| `local-trusted` | 请求来自环回，且 Origin 是 `file://`、`localhost`、`127.x`、`::1`，或就是本 server 自己的 origin | 桌面渲染进程、内置浏览器预览、本机脚本 |
| `remote-desktop` | 持有 Remote Desktop 管理员令牌，或一次性 WS ticket | 另一台电脑上的桌面客户端（Host Mode / 独立 remote 模式） |
| `h5-browser` | 以上都不是 | 扫码进来的手机浏览器 |
| `internal-sdk` | pathname 是 `/sdk/`，且本地可信或 session credential 有效 | 自己 spawn 出来的 CLI 子进程 |

`/local-file/` 与 `/preview-fs/` 这两个文件系统能力面被判成「文件能力路径」，逻辑单独走一遍：本地可信就是 `local-trusted`，否则一律 `h5-browser`——**它们不允许被当成远端桌面**，因为读文件比读会话更敏感。

## Six Tokens

身份最终落在「手上有没有令牌」上。六个来源，全部走同一条比较函数（`timingSafeEqual`，长度不等直接 false）：

| 令牌 | 环境变量 / 位置 | 能开什么 | 额外限制 |
| :--- | :--- | :--- | :--- |
| 本地访问令牌 | `CC_HAHA_LOCAL_ACCESS_TOKEN` | 全部本地 API、`/api`、`/ws`、`/sdk` 之外的本地面 | 由桌面进程注入；没有它时本地请求靠「环回 + 本机 origin」判可信 |
| 桌宠令牌 | `CC_HAHA_PET_ACCESS_TOKEN` | 只读投影：会话列表、当前会话消息 | 只允许 query 传令牌（浏览器 WS 不能设头），且**仅 `/ws/` 允许**；REST 侧仍只认 Bearer |
| 用量挂件令牌 | `CC_HAHA_USAGE_WIDGET_ACCESS_TOKEN` | 用量摘要 | `isUsageWidgetHttpRequestAllowed` 白名单之外一律 403 |
| P2P 端点令牌 | `CC_HAHA_P2P_ENDPOINT_TOKEN` | WebRTC 隐藏窗口的中继通道 | 必须 `isLoopbackHost(address)`；变量不存在则链路关闭 |
| H5 访问令牌 | `settings` 里存 `token` + `tokenHash` + `tokenPreview` | 手机侧 `/api` 与 `/ws` | 明文是真相，`sha256` 与预览是派生；界面只显示前 7 后 4（`createTokenPreview`） |
| 会话凭证 | `sessionId` + `token` | `/sdk/` 与工具桥 | `conversationService.authorizeSdkConnection(sessionId, token)` |

H5 令牌的存储方式值得单说：v0.7.x 之前令牌只显示一次，丢了只能重配（issue #767）；现在**持久化**，`token` 是源、`tokenHash` 是派生，所以手工在 `settings.json` 里改 `token` 就等于钉住一个自定义令牌。格式约束 `^[\x21-\x7e]{16,512}$`——必须能塞进 URL query 与 Authorization 头，同时不许短于 16 位。

## The Control Plane Is Locked Separately

「谁能连这台机器」这件事，环回还不够。`h5AccessPolicy.ts` 里两条常量把控制面与普通面分开：

```typescript
const LOCAL_CREDENTIAL_ONLY_PATHS: ReadonlySet<string> = new Set([
  '/api/settings/session-cleanup',
  '/api/adapters/runtime/restart',
  '/api/server-pair/create',
  '/api/server-pair/status',
  '/api/server-pair/cancel',
])
```

- **改门的人**：`/api/server-auth*`、`/api/server-pair/create|status|cancel`——开远端访问、签发与吊销令牌。
- **一次就毁数据的人**：`session-cleanup`（清历史）、`adapters/runtime/restart`（重启全部 IM 通道）。

判据是 `requiresLocalAccessCredential(pathname, context)`：远端桌面令牌**不豁免**这些路径，必须握着桌面进程注入的令牌。注释把两个方向都写了——「同机的另一个浏览器不能替你把会话发布到网上」，「被偷的 H5 令牌不能顺手抹掉这台机器的历史」。

## CORS

`middleware/cors.ts` 的 `resolveCors(origin, requestOrigin, options)` 是四段判定，不是白名单查表：

1. **没有 Origin** → 放行（原生客户端、curl、Electron IPC 转发）。
2. **h5 没开**，或 origin 是本机的（`file://`、`localhost`、`127.x`、`::1`）→ 放行。
3. **命中 `publicBaseUrl` 或 H5 白名单**（`isOriginAllowed`）→ 放行。
4. 其余 → `rejected: true`，调用方回 403。

三个细节决定了它的行为边界：

- `h5Enabled` 不是「H5 开关」，而是「这次请求要不要真的按浏览器规则拦」：`h5Settings.enabled && !remoteDesktopAuthorized && !isRemoteDesktopPreflight`。远端桌面客户端已经过了令牌校验，再按浏览器 origin 拦它没有意义。
- **预检必须放行**：远端桌面客户端发 `OPTIONS` 时不带 `Authorization`（浏览器规范），所以 `isRemoteDesktopPreflight` 命中时直接把 `allowNullOrigin` 打开，让后面的真实请求自己去过令牌校验。
- 响应头固定带 `Vary: Origin`，并 `Expose-Headers: Server-Timing, X-Request-Id`——前端要靠这两个头读性能与请求 id。

## Errors And Aborts

三条出口，都在 `middleware/errorHandler.ts` 与 `requestLifecycle.ts` 里：

| 情形 | 结果 | 谁记日志 |
| :--- | :--- | :--- |
| 主动抛 `ApiError` | `{ error: code, message }` + 对应状态码（400 / 403 / 404 / 409 / 500） | 不记，属于预期内 |
| 未知异常 | `{ error: 'INTERNAL_ERROR', message: 'An unexpected error occurred' }` + 500 | 记 `api_unhandled_error`，`details` 带原始 error |
| 请求被 abort | **499**，空响应体 | 不记 |

499 在 `requestLifecycle.ts` 里实现成「两个 promise 赛跑」：请求的 abort 信号与业务操作，谁先到谁说话。这样客户端刷新页面不会让服务端把半截响应写进一个已经断掉的 socket。

`/api/` 与 `/proxy/` 还有各自的 catch，把异常折成各自协议的错误形状——`/api` 是 `{ error: 'Internal server error' }`，`/proxy` 必须是 Anthropic 的形状 `{ type: 'error', error: { type: 'api_error', ... } }`，因为对面是 Claude Code 内核。

## Response Decoration

所有装饰（CORS、安全头、计时头）都经过 `setResponseHeaders`，而它是**就地 set**，不是重建 `Response`：

```typescript
export function setResponseHeaders(response: Response, headers: Record<string, string>): Response {
  try {
    for (const [key, value] of Object.entries(headers)) {
      response.headers.set(key, value)
    }
    return response
  } catch { /* 头不可变时才重建 */ }
}
```

头注释写了一个很具体的代价：`new Response(Bun.file(path))` 本来由 Bun 边读边发，一旦从 `response.body` 重建，文件就变成 JavaScript 流、被提前读完并缓冲——**一个 300 MiB 的文件在客户端只读了 4 MiB 时，服务端已经持有三份。**

远端访问的响应另有一层 `secure()` 五件套：

```typescript
function secure(response: Response): Response {
  return setResponseHeaders(response, {
    'Cache-Control': 'no-store',
    'Referrer-Policy': 'no-referrer',
    'X-Content-Type-Options': 'nosniff',
    'X-Frame-Options': 'DENY',
    'Content-Security-Policy': "frame-ancestors 'none'; object-src 'none'; base-uri 'self'",
  })
}
```

## The Public Gateway

手机不是直接连 `3456`。`publicAccess.ts` 里的 `PublicAccessServer` 自己起监听，主 server 只保留 `/api/public-access/*` 这组控制接口（`enable` / `disable` / 配对审批）：

| 面 | 绑定 | 说明 |
| :--- | :--- | :--- |
| 网关 | `127.0.0.1:port ?? 0` | 只走环回，外网靠隧道/反代进来；`maxRequestBodySize` 16 MiB，WS 单帧上限 1 MiB |
| LAN 发现 | `0.0.0.0:(port+1)` | **只做地址查询**，供手机在同一网段找回网关；固定 `port+1` 是为了让代理上游不变 |

设备模型是「配对一次、长期持有」：领取码 5 分钟过期（`PAIR_TTL`），设备会话 30 天（`SESSION_TTL`），凭证存 `sha256`，cookie 名 `__Host-haha-remote`（`__Host-` 前缀强制 secure + 无 Domain）。设备证明用 HMAC（`deviceMac(tokenHash, message)`），手机用它自己的凭证算出同一把钥匙——所以中继来的应答伪造不了。

业务面是**默认拒绝**的白名单：`isPublicBusinessPathAllowed(url, method)` 明确列出手机能碰的路径与方法（会话与对话、模型与 effort 读取、计划审批等），不在表里的一律 403。远端投影还叠一层：`/api/settings`、`/api/providers`、`/api/browser-use`、`/api/connectors` 在 `remoteBrowser` 上下文里被 `router.ts` 拦成 `Desktop-only capability`，允许的那几个也只回投影后的字段（`projectRemoteSettings`、`projectRemoteProvider`）。

## Startup Order

`startServer()` 里有一条反直觉的次序：**先 bind，再建索引**。

```
    server = Bun.serve<WebSocketData>({ port, hostname: host, idleTimeout: 0, ... })
    // ...
    if (!migrationMaintenance.isActive) beginBackgroundIndexStartup()
```

注释给了事故编号（#1746）：`localIndexCoordinator.start()` 在第一个 `await` 之前会开 SQLite、扫 `source_files`，如果放在 `Bun.serve` 前面，整个同步扫描期间端口都没绑定，宿主的每次探活都像 sidecar 已死。`idleTimeout: 0` 同理——Chromium 会复用 HTTP/1.1 长连接，Bun 抢先关掉会让渲染进程干等响应头直到 120 秒超时。

迁移维护期则是另一个极端：`migrationMaintenance.isActive` 时，除 `/health` 与 `/sdk/` 之外全部回 `migrationUnavailableResponse()`，理由是这时候磁盘在做数据搬迁，任何写都可能撞上。

## Version Check (v0.9.6)

这套门在 v0.7.7 就已经存在（`middleware/` 四个文件、`publicAccess.ts`、`h5AccessPolicy.ts`）。v0.9.x 没有重写它，而是**加宽了信任域**：

| 维度 | v0.7.7 | v0.9.6 |
| :--- | :--- | :--- |
| `middleware/auth.ts` | 2.9 KB，本地 API Key + H5 两条路 | 3.9 KB，多出远端桌面令牌与独立 remote 模式的分叉 |
| `localAccessAuth.ts` | 1.8 KB，本地令牌一个 | 3.2 KB，加桌宠、用量挂件、P2P 端点三个作用域令牌 |
| `publicAccess.ts` | 25.9 KB | 39.2 KB，设备配对、HMAC 证明、LAN 发现、业务白名单 |
| `router.ts` | 9.8 KB | 13.1 KB，加 `remoteBrowserPolicy` 的远端投影与桌面独占拦截 |
| `src/server/p2p/` | 无 | 新增 broker / mux，WebRTC 中继与隧道复用 |
| `/ws/browser-use-live/` | 无 | 新增：Browser Use 实时画面，只给本地可信与远端桌面 |
| WS ticket | 无 | 新增 `serverWsTicketService`：一次性票据换升级，避免把长期令牌放进 URL |
| `index.ts` | 846 行 | 1,337 行 |

一句话总结：**门的位置没变，门的数量翻了一倍**——从「本地 / 手机」两档，变成四档身份 + 六个令牌 + 一条独立的对外网关。

## Not Verified

- `shouldRequireH5Token` 与 `shouldBlockDisabledH5Access` 的路径白名单（`isH5BrowserCapabilityPath` / `isH5ProtectedCapabilityPath`）只核了函数体，未逐一列举所有前缀。
- `resolveAdminTokenId` 与 `serverAdminAuthService` 的令牌生成、过期、吊销策略未读实现，只确认了「远端桌面靠它」。
- `serverWsTicketService` 的票据有效期与单次消费语义只看到 `consumeTicket` 的调用点，未读实现。
- WS 断线续传的具体语义（`RESUME_WINDOW_MS = 180_000`、关闭码 4000 / 4001）属 [StreamProtocol](/docs/CS/AI/LLM/Agent/Product/CcHaha/StreamProtocol.md) 与 [RemoteAccess](/docs/CS/AI/LLM/Agent/Product/CcHaha/RemoteAccess.md) 的取证范围，本页未重复核对。
- 隧道具体形态（Cloudflare / 自建 relay）只看到 `TunnelGateway` 接口与 `remoteAccessConnectivity` 的诊断上下文，未跑通一次真实外网连接。

## Links

- [CcHaha 主枢纽](/docs/CS/AI/LLM/Agent/Product/CcHaha/CcHaha.md)
- [RuntimeTopology](/docs/CS/AI/LLM/Agent/Product/CcHaha/RuntimeTopology.md)
- [RemoteAccess](/docs/CS/AI/LLM/Agent/Product/CcHaha/RemoteAccess.md)
- [StreamProtocol](/docs/CS/AI/LLM/Agent/Product/CcHaha/StreamProtocol.md)
- [Permission](/docs/CS/AI/LLM/Agent/Product/CcHaha/Permission.md)
- [Observability](/docs/CS/AI/LLM/Agent/Product/CcHaha/Observability.md)

## References

- [src/server/index.ts（v0.9.6）](https://github.com/NanmiCoder/cc-haha/blob/v0.9.6/src/server/index.ts)
- [src/server/middleware/auth.ts（v0.9.6）](https://github.com/NanmiCoder/cc-haha/blob/v0.9.6/src/server/middleware/auth.ts)
- [src/server/middleware/cors.ts（v0.9.6）](https://github.com/NanmiCoder/cc-haha/blob/v0.9.6/src/server/middleware/cors.ts)
- [src/server/middleware/errorHandler.ts（v0.9.6）](https://github.com/NanmiCoder/cc-haha/blob/v0.9.6/src/server/middleware/errorHandler.ts)
- [src/server/middleware/responseHeaders.ts（v0.9.6）](https://github.com/NanmiCoder/cc-haha/blob/v0.9.6/src/server/middleware/responseHeaders.ts)
- [src/server/h5AccessPolicy.ts（v0.9.6）](https://github.com/NanmiCoder/cc-haha/blob/v0.9.6/src/server/h5AccessPolicy.ts)
- [src/server/localAccessAuth.ts（v0.9.6）](https://github.com/NanmiCoder/cc-haha/blob/v0.9.6/src/server/localAccessAuth.ts)
- [src/server/publicAccess.ts（v0.9.6）](https://github.com/NanmiCoder/cc-haha/blob/v0.9.6/src/server/publicAccess.ts)
- [src/server/requestLifecycle.ts（v0.9.6）](https://github.com/NanmiCoder/cc-haha/blob/v0.9.6/src/server/requestLifecycle.ts)
- [src/server/router.ts（v0.9.6）](https://github.com/NanmiCoder/cc-haha/blob/v0.9.6/src/server/router.ts)
