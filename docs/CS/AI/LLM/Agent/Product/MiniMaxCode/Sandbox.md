## Introduction

MiniMax Code 的沙箱是「权限之后的第二层」：权限判定决定「该不该」，沙箱后端决定「能不能」——把配置好的文件系统白名单、网络策略、本地访问级别编译成 OS 级强制。v2 的实现把这块抽象成可替换的 platform backend，但**当前只注册了 macOS 一个**。

> 版本基线：v0.7.2（`E:/Projects/minimax-code-v0.7.2`）

几个反直觉的点：

- `SandboxBackendId` 的类型字面量只有 `'srt-macos'`；测试环境额外允许 `'fake'`。
- vendored 的 `third_party/sandbox-runtime` 里虽有 Linux（bwrap/seccomp）与 Windows（ACL/WFP）代码路径，但它们**没有注册为 v2 backend**。
- 默认配置在所有平台都是 `enabled: false, filesystemMode: 'full_access'`；在 Windows/Linux 上强制启用会因无 descriptor 报 `SANDBOX_UNSUPPORTED_PLATFORM`。

## Backend Contract

抽象定义在 `sandbox/backend/types.ts`。`SandboxPlatformBackend` 规定了一组方法：validatePolicy / initialize / updateConfig / prepareNetworkPolicy / publishNetworkPolicy / wrap / onInvocationEnd / onProcessCleanup / reset。能力矩阵 `SandboxBackendCapabilities` 则声明后端支持到什么程度：

```typescript
export type SandboxBackendCapabilities = {
  /** Whether the backend supports per-call filesystem overrides. */
  perCallFilesystem: boolean;
  /** Whether rename/unlink sources can be independently restricted. */
  operationScopedDelete: 'source-unlink' | 'unsupported';
  /** Whether network policy can be swapped without restarting the proxy. */
  liveNetworkRuleSwap: boolean;
  filesystemModes: ReadonlyArray<SandboxFilesystemPolicy['mode']>;
  networkModes: ReadonlyArray<SandboxNetworkPolicy['mode']>;
  localAccessLevels: ReadonlyArray<SandboxLocalAccess>;
  credentialFileMask: 'mask' | 'deny-only' | 'unsupported';
  /**
   * `per-invocation` cleanup affects only the completed invocation.
   * `process-wide` cleanup must wait until every invocation releases the backend handle.
   */
  cleanupGranularity: 'per-invocation' | 'process-wide';
};

export type SandboxBackendId = 'srt-macos';
export type SandboxBackendIdForTest = SandboxBackendId | 'fake';
```

这份能力矩阵决定了策略编译器能不能把某个配置落地——比如后端不支持 `operationScopedDelete`，就只能放弃「只限制 unlink 源」的细粒度。

## Selection and Registration

默认描述符注册在 `sandbox/initialize.ts`，platform 是 `darwin`、priority 100：

```typescript
const SRT_MACOS_BACKEND_DESCRIPTOR: SandboxBackendDescriptorForTest = Object.freeze({
  id: 'srt-macos',
  platform: 'darwin',
  priority: 100,
  create: () => createSrtMacosBackend(),
});
```

`selectSandboxBackendCandidate()` 按 platform 与可选的 `requestedBackendId`（来自受信任的 control-plane）过滤，按 priority 降序、id 升序排序，取第一个；无候选直接抛：

```typescript
export function selectSandboxBackendCandidate(
  input: SelectSandboxBackendInput,
): SandboxPlatformBackend {
  const candidates = input.descriptors.filter(
    (descriptor) =>
      descriptor.platform === input.platform &&
      (input.requestedBackendId === undefined || descriptor.id === input.requestedBackendId),
  );
  candidates.sort(
    (left, right) => right.priority - left.priority || left.id.localeCompare(right.id),
  );
  const descriptor = candidates[0];
  if (!descriptor) {
    throw new SandboxError(
      'SANDBOX_UNSUPPORTED_PLATFORM',
      'init',
      'No sandbox backend is registered for this platform',
    );
  }
  const backend = descriptor.create();
  if (backend.id !== descriptor.id) {
    throw new SandboxError(
      'SANDBOX_CONFIG_INVALID', 'parse',
      'Sandbox backend descriptor identity mismatch',
    );
  }
  return backend;
}
```

选中后还要经 `assertSandboxBackendCapabilities()` 校验策略里用到的能力是否被后端支持。

## What srt-macos Enforces

`srt-macos.ts` 把 `SandboxEffectivePolicy` 编译成 vendored SRT 的 `SandboxRuntimeConfig`：

- **filesystem**：`allowRead` / `allowWrite` / `unlinkAllowOnly` / `denyRead` / `denyWrite` / `allowGitConfig`，每次 invocation 再注入当次路径白名单。
- **network**：`deniedDomains` / `allowAll` / `strictAllowlist` / `disabled`；`enforce === false` 时整个网络子系统关闭，初始 `restrictiveRuntimeConfig()` 是 `deniedDomains: ['*']`。
- **localAccess**：映射为 `allowAppleEvents` / `allowSecurityServer` / `allowPty` / `allowLocalBinding` / `allowUnixSockets`。
- `wrap()` 调 `SandboxManager.wrapWithSandbox()`，由 SRT 施加 macOS seatbelt + MITM proxy，并注入 `MAVIS_TRASH_FORCE_MV=1` 保证可恢复删除留在 cage 内。

这个后端是 [工具执行](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/ToolExecution.md) 里权限通过之后的最后一道物理约束：权限判「允许读这个文件」，沙箱才真正把它变成 OS 级的目录白名单。

## Links

- [沙箱](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/Sandbox.md)
- [工具执行](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/ToolExecution.md)
- [插件系统](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/PluginSystem.md)
- [能力装配](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/CapabilityAssembly.md)
- [前端形态](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/Frontends.md)
- [枢纽](/docs/CS/AI/LLM/Agent/Product/MiniMaxCode/MiniMaxCode.md)

## References

- [MiniMax Code harness techblog](https://code.minimax.io/docs/techblog/minimax-code-harness)
- [sandbox/backend/types.ts (v0.7.2)](https://github.com/MiniMax-AI/minimax-code/blob/v0.7.2/packages/local-runtime-v2/src/service/sandbox/backend/types.ts)
- [sandbox/backend/selector.ts (v0.7.2)](https://github.com/MiniMax-AI/minimax-code/blob/v0.7.2/packages/local-runtime-v2/src/service/sandbox/backend/selector.ts)
- [sandbox/backend/srt-macos.ts (v0.7.2)](https://github.com/MiniMax-AI/minimax-code/blob/v0.7.2/packages/local-runtime-v2/src/service/sandbox/backend/srt-macos.ts)
