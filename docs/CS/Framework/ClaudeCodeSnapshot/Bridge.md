## Introduction

Bridge 是 Claude Code CLI 与 IDE 扩展（VS Code、JetBrains）之间的双向通信层，协议是 WebSocket + JWT 认证 + SDKMessage 消息类型。它让 IDE 把用户在编辑器里的上下文（当前文件、选区、terminal 状态）注入到 CLI 会话里，同时把 CLI 的消息流（assistant 回复、tool_use/result、权限请求）实时回推到 IDE UI。

## 架构分层

```text
  IDE Extension
       │ WebSocket (JWT auth)
       ▼
  bridgeMain.ts ──▶ bridgeMessaging.ts ──▶ sessionRunner.ts ──▶ REPL.tsx (QueryEngine)
       │
       ├── inboundMessages.ts     (IDE → CLI 消息分发)
       ├── bridgePermissionCallbacks.ts  (CLI → IDE 权限请求)
       └── bridgeConfig.ts        (配置、JWT key、remote vs local)
```

## 消息协议

SDKMessage 是 discriminated union（按 `type` 字段判别），主要消息类型：

| 类型 | 方向 | 说明 |
| :--- | :--- | :--- |
| `user` | IDE → CLI | 用户输入，可选 contentBlock 附带图片/文件 |
| `assistant` | CLI → IDE | 模型回复（含 content blocks） |
| `tool_use` | CLI → IDE | 模型发起的工具调用 |
| `tool_result` | CLI → IDE | 工具执行结果 |
| `progress` | CLI → IDE | 工具执行中的进度更新 |
| `status` | CLI → IDE | 会话状态（streaming / idle / error / permission_pending） |
| `system` | CLI → IDE | 系统消息（compact summary、session start 等） |
| `permission_request` | CLI → IDE | 权限请求（CLI 等待 IDE 回复） |
| `permission_response` | IDE → CLI | 权限判定结果 |
| `control_request` | 双向 | 控制消息（session 管理、设置变更） |
| `control_response` | 双向 | 控制回复 |

`bridgeMessaging.ts` 提供三个纯函数 type guard（`isSDKMessage` / `isSDKControlResponse` / `isSDKControlRequest`）和一个 eligibility filter（`isEligibleBridgeMessage`——判断哪些 CLI 内部消息需要转发给 IDE）。Eligibility 规则：只转 user/assistant 消息 + system/local_command 事件，tool_result 和 progress 是 REPL 内部 chatter，虚拟消息（REPL inner calls）也过滤掉。

## JWT 认证

`jwtUtils.ts` 处理 bridge 的双向 JWT 认证：
- Session 启动时生成 sessionId + JWT secret
- IDE 扩展启动 sessionRunner 时通过 WebSocket 握手带上 JWT
- Bridge 验证 JWT 有效期 + sessionId 匹配后接受连接
- Remote bridge（远程开发机场景）额外用 `workSecret.ts` 做第二道验证

## 会话 Runner

`sessionRunner.ts` 管理 bridge 模式下的 QueryEngine 生命周期：
- 接收 IDE 的 `init` control_request → 启动 QueryEngine，回发 `session_started`
- 收到 `user` message → 调 `query()`，把 generator 产出的 SDKMessage 全部推到 WebSocket
- 收到 `control_request`（permission_request、cancel、resume）→ 执行相应控制

Session 可以是 persistent（长连接，IDE 断开后 session 存活、重连时用同一个 sessionId 恢复）或 transient（一次性请求-响应）。

## 权限回调

Bridge 模式下 `canUseTool` 的 UI 层替换成 IDE 返回通道：

1. CLI 检测到 bridge 模式 → `canUseTool` 内部走 `bridgePermissionCallbacks.onPermissionRequest(tool, input, resolve, reject)`
2. Bridge 把 `permission_request` 消息推给 IDE，内部阻塞等 `resolve()` 被调用
3. IDE 弹出审批 UI，用户决定后发 `permission_response` 回 CLI
4. `resolve({ behavior: 'allow' | 'deny', justification })` 唤醒 CLI 继续执行

这让 CLI 在 headless 场景下也能有交互式权限审批——只要有 IDE 前端。

## IDE 上下文注入

`useIDEIntegration.tsx` hook 把 IDE 侧上下文注入到 CLI：
- `useIDEAtMentioned.ts`：用户在编辑器里 @ 文件 → CLI 收到 IDE 推送的文件路径列表
- `useIDEConnectionStatus.ts`：IDE 连接/断开时的状态同步
- `fileSuggestions.ts`：IDE 的文件建议补全
- `idePathConversion.ts`：远程开发机场景下的路径转换（本地路径 ↔ 远程路径）

`bridgeMessaging.ts` 里 `extractTitleText()` 从 user message 里提取 session 标题时会过滤掉 `<ide_opened_file>` 等 display tag——这些 tag 是 IDE 注入的元信息，不应该变成标题。

## Env-Less Bridge

`initReplBridge.ts` 和 `initEnvLessBridgeCore.ts` 是两套初始化路径：
- Env-based：从环境变量读 bridge 配置（默认）
- Env-less：remote session 场景（`envLessBridgeConfig.ts`），避免环境变量依赖、用文件或 stdin 传递配置

两者共享 `bridgeMessaging.ts` 的纯函数（消息解析、type guard、echo 去重），只在 transport 层不同。

## Links

- [Engine](/docs/CS/Framework/ClaudeCodeSnapshot/Engine.md)
- [Tool_System](/docs/CS/Framework/ClaudeCodeSnapshot/Tool_System.md)
- [Permission_System](/docs/CS/Framework/ClaudeCodeSnapshot/Permission_System.md)
- [Agent_Swarm](/docs/CS/Framework/ClaudeCodeSnapshot/Agent_Swarm.md)

## References

- [VS Code Extension API](https://code.visualstudio.com/api)
- [JetBrains Platform SDK](https://plugins.jetbrains.com/docs/intellij/welcome.html)
- [JWT](https://jwt.io/)
