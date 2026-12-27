## Introduction

`packages/openclaw-id-protocol` 是 OpenClaw ID 远程访问（Linear 计划 I-8）的**共享契约包**：**48 个源文件**，加 `docs/` 七份文档（约 130 KB）与 `fixtures/v1-draft/statements.json`（86 KB 跨语言测试向量）。

三条硬约束写在 `package.json` 与 `docs/README.md` 里：

- **直接导出 TypeScript 源码**：`"." → "./src/index.ts"`、`"./testing" → "./src/testing.ts"`，没有构建产物、没有 `dist`。
- **零运行时依赖，只用 WebCrypto**（不 import `node:crypto`），因此同一份代码跑在 Node ≥ 24、浏览器与 Workers 里。
- **语言库锁 ES2023**：canonicalization 与快照排序用到 `Array.toSorted`；`tsconfig.portable.json` 专门用来在没有 Node 环境类型、没有 `DOM.Iterable` 的情况下检查可移植性。

状态是 **`v1-draft`**：`PROTOCOL_STATUS = "v1-draft"`，语句版本 `SUPPORTED_STATEMENT_VERSIONS = [1]`，描述符版本 `[1]`。文档第一句话就是"这里没有任何稳定或已发布的契约"。

### Six Invariants

`docs/README.md` 用一节列出"每个消费者都依赖的不变式"，这六条是本册全部机制的目的：

| # | 不变式 | 代码落点 |
| :--- | :--- | :--- |
| 1 | **Gateway 是成员权威，Discovery 只是镜像与信箱**。Discovery 返回的任何东西都不可信，安全事实必须是签名语句，由消费方拿自己的 pin 验 | `statements/verify.ts`、`statements/pin.ts` |
| 2 | **Discovery 不能伪造被接受的语句**。它没有 owner 私钥、没有 K_gw、没有设备私钥；它能扣留、延迟、重放、重排，但不能新增成员/设备/节点/邀请/绑定，**重放的撤销也不能移除"之后又被批准"的密钥** | `authority/revocation.ts` 的 `listed_seq` 覆盖判定 |
| 3 | **验证前不发凭据**。只连已验证 `ServerBinding` 里的 K_srv，之后才释放已存 token | `statements/pin.ts` |
| 4 | **审批直达**。成员变更与邀请审批走 tunnel 或 loopback，永不经过信箱；信箱只承载请求与 root 签名语句（kit enrollment、revocation） | `authority/apply.ts` 的 `mailboxAllows` |
| 5 | **只有本机能替换 claw 的 root**。R 在 linking 时 pin，只由本地操作员在 loopback 上设置；机器上的 owner reset 用 K_gw 作证替换，**客户端永不迁移 pin，而是重新 enrollment** | `linkClaw` 只接受 `local_operator`；`verifyBindingForPin` 返回 `owner_reset` |
| 6 | **Node 是独立密钥类**。节点 W 没有 owner/member 权限；每次 node 准入都要 owner 或 R 签名；兑换只是 pending；密钥留在本地，join link 只带短期邀请与 pin | `applyTarget` 的 `add_node` 分支、`NodeInviteCap` / `NodeRedemption` |

七个问题分派出去：

| 你想知道的事 | 落点 |
| :--- | :--- |
| 一条语句的签名到底覆盖了哪些字节 | `statements/envelope.ts`：域分隔 + JCS |
| 有 11 种语句，谁签哪一种 | `statements/types.ts` + `verify.ts` 的 `REQUIRED_CAPABILITY` |
| 成员变更是怎么被"执行"的 | `authority/apply.ts`：reducer 只产出事件 |
| 为什么旧撤销打不掉新批准 | `authority/allowlist.ts` 的 `listed_seq` |
| 客户端凭什么信一个 claw | `statements/pin.ts`：`ClawPin` 与三条分支 |
| Discovery 能拖多久 | `freshness/freshness.ts`：3 小时 / 1 小时 / 300 秒 |
| 配对码为什么是 6 位就够 | `enrollment/sas.ts`：commitment + transcript + HKDF |

## Mental Model

三层，边界很清楚：

1. **语句层**：11 种签名语句，加上域分隔与 JCS，让"同一份 body 在任何语言里都签出同一串字节"。
2. **权威层**：`AuthorityState` 是一个 reducer 的状态；`submitStatement` / `registerInvite` / `submitRedemption` 是它仅有的三个写入口，每次返回新状态加一组**事件**——reducer 不执行副作用，断连、失效 token、取消运行都交给宿主。
3. **传输层**：`tunnel/` 的线格式常量与 `discovery/` 的镜像/信箱 API。这一层只搬字节，不做判断。

<div style="text-align: center;">

![](./img/openclaw-id-protocol.svg)

</div>

<p style="text-align: center;">图 1. IdProtocol 的三层与四道闸：语句层（域分隔 + JCS + 11 种类型）→ 验证层（签名、能力、pin、新鲜度）→ reducer（seq 严格递增 + listed_seq 撤销覆盖 + 信箱白名单）→ 事件；右侧是三个写入口与 node/invite 的 pending 语义。</p>

一条贯穿的判据：**这个包里几乎没有"信任"，只有"可验证"。** 每一处看起来像信任的地方（Discovery 的响应、快照的新旧、撤销的顺序）都换成了"用自己手里的东西算一遍"。

## The Boundary of One Statement: Domain Separation and JCS

```ts
const DOMAIN_TAG: Record<StatementVersion, string> = { 1: "v1" };

export function statementDomain(type: StatementType, version = STATEMENT_VERSION): string {
  return `openclaw/${type}/${DOMAIN_TAG[version]}\0`;
}

export function signingInput(type, body, version = STATEMENT_VERSION): Bytes {
  return concatBytes(utf8(statementDomain(type, version)), utf8(canonicalize(body)));
}
```

被签的字节**不是**语句 JSON，而是"带 `\0` 结尾的域前缀 + JCS 规范化后的 body"。三个后果：

1. **类型不可混淆**。`MembershipChange` 的 body 与 `Revocation` 的 body 即使字段撞了，域前缀也不同，一条语句的签名不能当另一条用。
2. **版本不可重放**。`/v1\0` 在字节流里，未来 `/v2\0` 的语句不会被 v1 验签器当成合法。
3. **枚举里的每个字段都进签名**。JCS 保证键序与数字格式唯一，所以 `body` 里加字段就是"新语句"，不是"兼容扩展"。

`hasValidSignature` 只做两件事：`base64urlToBytes` 失败返回 `false`（不抛），然后 `verifyEd25519(rawPublicKey(signer), signingInput(...), sig)`。**签名验证失败从不抛异常**，一律返回布尔——因为调用方全是"判定 + 拒绝"的路径。

## Eleven Statement Types and Who Signs Them

```ts
export const STATEMENT_TYPES = [
  "OwnerDeviceCert", "ServerBinding", "InviteCap", "MembershipChange", "Revocation",
  "MembershipSnapshot", "InviteRedemption", "RootReset", "NodeInviteCap",
  "NodeRedemption", "ClawUnlink",
] as const;
```

| 语句 | 签名者 | 验证函数 | 权威类型 |
| :--- | :--- | :--- | :--- |
| `ServerBinding` | 只能是 R | `verifyOwnerStatement` | `root` |
| `OwnerDeviceCert` | R 或 owner 设备 | 同上（需 `approve_device`） | `root` / `owner_device` |
| `InviteCap` / `NodeInviteCap` | R 或 owner 设备 | 同上（需 `invite`） | 同上 |
| `MembershipChange` | R / owner 设备（需 `manage_members`）/ member device / recovery kit | 同上（按 op 细化） | 四种 |
| `Revocation` | R 或 owner 设备（不需能力） | 同上 | `root` / `owner_device` |
| `MembershipSnapshot` | 绑定的 K_gw | `verifyMembershipSnapshot` | `gateway` |
| `RootReset` | 绑定的 K_gw | `verifyRootResetSignature` | `gateway` |
| `InviteRedemption` | **自己的** device key | `verifyInviteRedemptionSignature` | `self` |
| `NodeRedemption` | **自己的** peer key | `verifyNodeRedemptionSignature` | `self` |

两个"自签"值得单独看，因为它们的信任来源不是别人，而是"这条语句关于我自己"：

```ts
if (statement.signer !== statement.body.device_pub) {
  return failure("wrong_signer", "redemption must be signed by its own device key");
}
…
if (statement.signer !== formatEd25519PublicKey(rawPublicKey(statement.body.peer_key))) {
  return failure("wrong_signer", "node redemption must be signed by its own peer key");
}
```

节点那条更绕：`peer_key` 是 iroh endpoint key，要转成 Ed25519 公钥格式再比对——**节点没有独立设备密钥，它的身份就是它的 endpoint key**。

## verify: What Else Beyond the Signature

`verifyOwnerStatement` 的顺序是"先签后权"：

```ts
if (!(await hasValidSignature(statement))) return failure("bad_signature", …);
if (statement.signer === anchor.root_pub) return { ok: true, statement, authority: { kind: "root" } };
if (statement.type === "ServerBinding") return failure("wrong_signer", "a server binding must be signed by R");
const caps = options.owners?.(statement.signer);
if (!caps) { /* 尝试 member device / recovery kit 的三条自服务分支 */ }
```

四类判定：

**① 能力闸**。`REQUIRED_CAPABILITY` 是张表，外加一条特例：

```ts
OwnerDeviceCert: "approve_device"
InviteCap:       "invite"
NodeInviteCap:   "invite"
MembershipChange:"manage_members"
Revocation:      null            // 撤销不需要能力

// 特例：add_owner_device 需要 approve_device，而不是 manage_members
```

**② 不得提权**。签发证书的人不能给出自己没有的能力：

```ts
if (!granted.every((cap) => caps.includes(cap))) {
  return failure("caps_escalation", "certificate grants capabilities its signer does not hold");
}
```

`apply.ts` 里还有第二道：重加一个已存在的 owner 设备同样不能提权，注释写得很直白——`only the recovery kit can`。

**③ 会员自服务**。不是 owner 的签名者只被允许三种 op：

```ts
member && !member.recovery_only &&
(op === "add_member_device" || op === "revoke_device" || op === "set_member_recovery_kit")
  → authority: { kind: "member_device", … }
```

恢复包更窄：`recovery_only` 只能做 `add_member_device`。

**④ 归属闸**。快照与 root reset 必须由绑定里的 K_gw 签、且 `claw_id` 一致；绑定必须由 R 签。

失败码是封闭集合（16 个），覆盖 `malformed` / `unsupported_version` / `bad_signature` / `wrong_signer` / `not_an_owner` / `missing_capability` / `caps_escalation` / `not_yet_valid` / `root_mismatch` / `owner_reset` / `reset_mismatch` / `wrong_claw` / `host_mismatch` / `rollback` / `bad_proof` / `expired` / `audience_mismatch`。

## reducer: Exactly Two Write Paths

```ts
export async function submitStatement(state, input, context): Promise<AuthorityResult> {
  const parsed = parseStatement(input);
  if (!parsed.ok) return refuse(state, parsed.code, parsed.detail);
  switch (parsed.statement.type) {
    case "MembershipChange":
    case "Revocation":  return applyOwnerStatement(state, statement, context);
    default:            return refuse(state, "unsupported", `${type} is not written through submitStatement`);
  }
}
```

`AuthorityState` 只有五个集合，全部按自然键索引：

```ts
{ claw_id, anchor, seq,
  owner_devices: Record<KeyFingerprint, OwnerDeviceRecord>,
  members: Record<account_id, MemberRecord>,
  invites: Record<invite_id, InviteRecord>,
  nodes: Record<IrohEndpointKey, NodeRecord>,
  node_invites: Record<invite_id, NodeInviteRecord> }
```

### Two Asymmetric Rules for seq

```ts
// MembershipChange：必须正好 +1
if (body.seq !== state.seq + 1) return refuse(state, "seq_conflict", `expected seq ${state.seq + 1}`);

// Revocation：允许落后，只拒超前
if (body.seq > state.seq) return refuse(state, "seq_conflict", `revocation seq is ahead of the claw's seq ${state.seq}`);
```

原因在两条语句的语义上：成员变更是**有序日志**，跳过一条就说明有语句被扣留了；撤销是**迟到也有效的事实**——一张签于 seq 5 的撤销，在 seq 20 的状态上仍然该生效，只要它覆盖的密钥在 5 之后没有被重新批准。

### Mailbox Gate: Three Passes, One Permanent Rejection

```ts
function mailboxAllows(statement, authority): boolean {
  return statement.type === "Revocation"
    || authority.kind === "root"
    || (authority.kind === "member_recovery_kit"
        && statement.type === "MembershipChange"
        && body.target.op === "add_member_device");
}
```

再叠加一条独立拒绝：

```ts
if (context.channel === "mailbox" &&
    (statement.type === "MembershipChange" && body.target.op === "set_member_recovery_kit")) {
  return refuse(state, "not_direct", "device-signed changes must reach the Gateway directly, not through Discovery");
}
```

读法是：**root 签的一切可以过信箱**（root 本来就是本机密钥），**撤销可以过信箱**（撤销天然需要能穿透被扣留的路径），**恢复包只能加设备**（这是"找回账号"的唯一合法动作），**装恢复包本身必须直达**（否则 Discovery 可以替你换掉恢复密钥，等于接管账号）。

### Side Effects Are Events, Not Actions

```ts
export type AuthorityEvent =
  | { type: "disconnect"; peer_keys: IrohEndpointKey[] }
  | { type: "invalidate_tokens"; peer_keys: IrohEndpointKey[] }
  | { type: "remove_node_pairings"; peer_keys: IrohEndpointKey[] }
  | { type: "cancel_runs"; account_id: string }
  | { type: "notify_owners"; event: "kit_used" | "redemption_pending" | "redemption_resolved" | "rebind" | "member_device_added"; ref: string }
  | { type: "publish_snapshot" };
```

连"删成员"这种动作也拆成四件事：`disconnect`（断连接）、`invalidate_tokens`（作废令牌）、`cancel_runs`（取消在跑的任务）、`publish_snapshot`（广播新状态）。reducer 保持纯函数，宿主决定怎么落。

## Invites: Three Phases, and Redemption Ends at pending

```ts
registerInvite(state, input, proofKey, context)   // 建邀请（直达通道）
submitRedemption(state, input, identity, now)     // 兑换 → pending
// 批准走 MembershipChange 的 add（带 invite_id），拒绝走 deny_invite
```

三道闸在 `registerInvite`：

```ts
if (context.channel === "mailbox") return refuse(state, "not_direct", "invites are registered directly at the Gateway");
if ((await inviteSecretHash(proofKey)) !== cap.secret_hash) return refuse(state, "bad_proof", "proof key does not match secret_hash");
const lifetime = inviteLifetimeError(cap.expires_at, context.now);
if (lifetime) return refuse(state, lifetime.code, lifetime.detail);
```

邀请里存的是 `secret_hash`，**明文密钥只在链接里**；注册时用 `proofKey` 复算哈希比对，服务器永远不知道那个 secret。

额度是合并计算的：

```ts
if (Object.keys(kept.invites).length + Object.keys(kept.node_invites).length >= MAX_INVITES) {
  return refuse(state, "limit_reached", `a claw keeps at most ${MAX_INVITES} invites; wait for one to expire`);
}
```

### Why Redemption Ends at pending

```ts
return {
  ok: true,
  status: "pending",
  state: { … status: "pending", pending: { account_id, device_pub, label, peer_key, requested_at: now } },
  events: [{ type: "notify_owners", event: "redemption_pending", ref: body.invite_id }],
};
```

`AuthorityResult.status` 有 `"applied"` 与 `"pending"` 两个值，兑换用后者：**它没有改变成员表**，只是把申请挂到邀请上等人批准。批准时才真正入会，并且要在 `add` 里逐项对齐：

```ts
if (pending.account_id !== target.account_id || !target.peer_keys.includes(pending.peer_key))
  return refuse(state, "target_mismatch", "approval does not match the pending redemption");
if (target.role !== invite.cap.role)
  return refuse(state, "target_mismatch", "approval's role differs from the invite's");
if (peerKeyListedSeq(state, pending.peer_key) !== undefined)
  return refuse(state, "target_mismatch", "redemption peer key is already listed");
if (deviceSigningKeyListed(state, pending.device_pub) || isMemberRecoveryKey(state, pending.device_pub))
  return refuse(state, "target_mismatch", "device signing key is already listed");
```

也就是说**邀请只承诺"人 + 角色"，不承诺"设备"**：批准的 `peer_keys` 必须包含兑换时申请的那把 key，角色必须与邀请一致，且这把 key 和这台设备都不能已被别的记录占用。

### Idempotent Redemption

```ts
if (invite.status === "consumed") {
  const keysMatch = invite.approved?.device_pub === body.device_pub && invite.approved.peer_key === body.peer_key;
  if (… account 一致、keysMatch、成员里确有这把 peer key) return applied(state, []);   // 幂等成功
  return refuse(state, "invite_used", `invite already redeemed: …`);
}
```

已消费的邀请再提交，只有"同一个人、同一台设备、而且确实已经在成员表里"才返回空事件的成功——这是在容错（网络重试），不是放宽。

## Devices and Capabilities: Trees and Closures

`approvalDescendants` 沿 `approved_by` 走传递闭包：

```ts
const found = new Set<KeyFingerprint>([fp]);
let grew = true;
while (grew) {
  grew = false;
  for (const [candidate, record] of Object.entries(state.owner_devices)) {
    if (!found.has(candidate) && record.approved_by !== "root" && found.has(record.approved_by)) {
      found.add(candidate); grew = true;
    }
  }
}
```

这是一个**没有深度上限的不动点循环**，因为审批链本身没有深度限制——A 批准 B、B 批准 C，撤销 A 必须连带 B、C。`memberDeviceDescendants` 是同一形状的会员版，沿 `approved_by.device_fp` 走。

重加旧设备的规则：

```ts
const existing = state.owner_devices[fp];
if (existing && !(await mayReAdd(state, authority, fp)))
  return refuse(state, "target_mismatch", "an owner device may re-add only itself or a device it approved");
```

`mayReAdd` = root 随便，owner 设备只能重加自己或自己批准过的 subtree。再叠一条：重加不能提权（`caps_escalation`）。

重加时**掉出的 peer key 立即失效**：

```ts
const dropped = (existing?.cert.body.peer_keys ?? []).filter((key) => !cert.body.peer_keys.includes(key));
// → { disconnect: dropped }, { invalidate_tokens: dropped }
```

因为证书是"设备的当前状态"，不是"追加"。新 cert 没列出的 key 就等于被除名，且不需要单独的撤销语句。

### Quotas Are Six Numbers

```ts
MAX_OWNER_DEVICES = 20;  MAX_OWNER_DEVICE_PEER_KEYS = 10;
MAX_MEMBERS = 256;       MAX_MEMBER_PEER_KEYS = 10;
MAX_INVITES = 100;       MAX_NODES = 256;
```

另有 `CERT_CLOCK_SKEW_SECONDS = 300`：证书 `issued_at` 超出现在 5 分钟即 `not_yet_valid`（防"预签的未来证书"），`expires_at <= now` 即 `expired`；`expires_at` 可以是 `null`（不过期），文档也明说"证书默认不过期，除非显式录入"。

## Revocation and listed_seq: Why Old Revocations Miss New Approvals

这是本册最需要说清的一处。`applyRevocation` 只拒"超前"，然后按目标类型找匹配：

```ts
type RevocationMatch =
  | { kind: "owner_device"; fp: KeyFingerprint; listedSeq: number }
  | { kind: "node"; key: IrohEndpointKey; listedSeq: number }
  | { kind: "member_browser"; account: string; key: IrohEndpointKey; listedSeq: number };

const covered = matches.filter((match) => match.listedSeq <= body.seq);
if (matches.length > 0 && covered.length === 0) {
  return refuse(state, "seq_conflict", `the key was listed again after seq ${body.seq}; sign a new revocation`);
}
```

`listedSeq` 是"这个 key 是在哪个 seq 被写进状态的"。每条记录都保留这个数字：

```ts
ownerDeviceListedSeq(record)              // record.listed_seq ?? 0
ownerPeerListedSeq(record, key)           // peer_listed_seq[index] ?? 0   按位置对齐
memberPeerListedSeq(member, key)          // listed_seq[index] ?? 0        按位置对齐
peerKeyListedSeq(state, key)              // 三类来源取 min
```

于是"删除后又被加回来"这套攻击失效了：一张 seq 5 的撤销在 seq 20 上找不到"listedSeq ≤ 5"的匹配，返回 `seq_conflict`，而不是"撤销成功"。**必须重新签一张覆盖新 seq 的撤销。**这就是不变式 2 里那句"replayed revocation cannot remove a key that was approved again"的实现。

`peerKeyListedSeq` 取 `Math.min` 而不是 `max`，也是有意的：一把 key 可能同时出现在 owner 证书和成员记录里，撤销需要覆盖**最早**那次出现才算有效。

撤销 owner 设备会连带一大片：

```ts
const devices = new Set(covered.flatMap((m) => m.kind === "owner_device" ? approvalDescendants(state, m.fp) : []));
const owners = withoutOwnerDevices(state, [...devices]);   // 同时清掉它创建的 open invites 与它批准的 nodes
```

`withoutOwnerDevices` 里还顺手处理了邀请：`created_by` 落在被撤销集合里的**未使用**邀请一并删掉（已消费的保留，因为它是历史）。

## pin and rollback: The Client's Only Trust Anchor

```ts
export type ClawPin = {
  claw_id: string | null;
  root_fp: KeyFingerprint;
  binding_seq: number;
  k_gw?: Ed25519PublicKey;
};
```

`verifyBindingForPin` 只有三个出口：

```ts
if ((await fingerprint(evidence.root_pub)) === pin.root_fp) return verifyUnderPin(evidence, pin, context);
const reset = evidence.reset;
if (!reset) return failure("root_mismatch", "descriptor root is not the pinned root");
…
return failure("owner_reset", "the owner reset access to this claw");
```

注意最后一行：**即使整条 reset 链验通了，结果仍然是失败**。`owner_reset` 的语义是"这台机器换了 root，你的 pin 已经过时，请重新 enrollment"——客户端不做 pin 迁移，这正是不变式 5。

reset 链要验四件事：前序 root 的指纹等于 pin、前序绑定的 `k_gw` 等于 `pin.k_gw`、前序绑定本身能过 pin、`verifyRootReset` 通过。任何一步不合就报 `root_mismatch`，并把内层错误码拼进 detail。

`verifyUnderPin` 的三条检查：

```ts
if (pin.claw_id !== null && binding.claw_id !== pin.claw_id) return failure("wrong_claw", …);
if (binding.hostname !== context.host) return failure("host_mismatch", "binding hostname is not this origin");
if (binding.binding_seq < pin.binding_seq) return failure("rollback", `binding_seq ${binding.binding_seq} < pinned ${pin.binding_seq}`);
```

**`binding_seq` 必须单调不减**，hostname 必须等于当前 origin——绑定不能被搬去别的域名用。

## freshness: How Long Discovery May Lag

```ts
export const SNAPSHOT_MAX_AGE_SECONDS = 3 * 3600;      // 3 小时
export const SNAPSHOT_REPUBLISH_SECONDS = 3600;        // 1 小时建议重发
export const SNAPSHOT_CLOCK_SKEW_SECONDS = 300;
```

判定分两层。**拒绝层**（`ok: false`）三个码：

| 码 | 条件 |
| :--- | :--- |
| `snapshot_ahead` | 快照里的 `binding_seq` 比 Discovery 这次给的绑定还新——镜像跑到了绑定前面 |
| `stale_binding` | 本地曾验证过更高的 `binding_seq`，这次给的更低 |
| `freshness_unavailable` | 有 gap 且 `policy === "enforce"` |

**gap 层**（`ok: true, fresh: false`）六个值，按顺序判：`snapshot_missing` → `snapshot_future`（`issued_at > now + 300`）→ `snapshot_stale`（早于 3 小时）→ `snapshot_replayed`（同 K_gw 下更旧）→ `snapshot_lagging`（`binding_seq` 落后）。

`policy` 只有 `enforce` / `report` 两个值：前者把 gap 升级成拒绝，后者只报状态——**同一份逻辑，两种严格度**。

合并与夹取两个纯函数也值得记：

```ts
// 同 K_gw → 取较新的快照；换了 K_gw → 取 binding_seq 更大的那个
const sameKey = (before.k_gw ?? next.k_gw) === next.k_gw;
// 没有 k_gw 的历史状态：把 binding_seq 夹到已验证值，seq/issued_at 归零
clampFreshnessState(state, verifiedBindingSeq)
```

`mergeFreshnessState` 里 `binding_seq: Math.max(before.binding_seq, next.binding_seq)` 是刻意的保守：即使采纳了旧快照，也不会让已见过的 `binding_seq` 倒退。

## SAS Pairing: Six Digits and a Sealed Handshake

`enrollment/sas.ts` 是一条完整的短认证串（Short Authentication String）握手，只用 X25519 + HKDF + AES-GCM：

1. **承诺先行**：`sasCommitment = sha256(eph_pub_N ‖ JCS(start))`，`start` 里含 `request_id` / `claw_id` / `device_pub` / `peer_key` / `label`。
2. **交换临时公钥**，算 `X25519` 共享密钥。
3. **transcript**：`sha256(JCS{ start, commit, eph_e, eph_n, device_pub_e })`——五个字段全部入摘要。
4. **6 位码**：`HKDF(sharedSecret, "", "openclaw/sas/v1" + hex(transcript), 4)` 取 `uint32 % 10^6`，补零到 6 位。
5. **封印**：同一共享密钥再派生 `"openclaw/sas-mac/v1" + hex(transcript)` 的 AES-GCM key，12 字节随机 nonce，把 handoff 密文交给对方。

为什么先发承诺：如果两端直接交换临时公钥，中间人可以各自换一把，两边算出的 6 位码仍然相同。**先承诺后揭示**让中间人必须在不知道对方临时公钥时就锁定自己的公钥，替换立刻导致两端的码不一致。

X25519 私钥的 PKCS#8 前缀是硬编码的：

```ts
const X25519_PKCS8_PREFIX = hexToBytes("302e020100300506032b656e04220420");
```

因为 WebCrypto 只认 PKCS#8，而协议要能从 32 字节裸私钥导入（测试向量用得上）。

## Tunnel Wire Format: A Table of Numbers

```ts
export const TUNNEL_ALPN = "openclaw/tunnel/1";

export const FRAME_HEADER_BYTES = 4;
export const MAX_FRAME_BYTES = 32 * 1024 * 1024;
export const MAX_HTTP_DATA_FRAME_BYTES = 1024 * 1024;
export const MAX_HEAD_FRAME_BYTES = 64 * 1024;

export const MAX_CONCURRENT_STREAMS = 64;
export const HEAD_TIMEOUT_MS = 10_000;
export const HTTP_STREAM_IDLE_TIMEOUT_MS = 120_000;

export const CLIENT_KEEP_ALIVE_MS = 1_000;
export const LIVENESS_SILENCE_MS = 3_000;
export const LIVENESS_PROBE_TIMEOUT_MS = 5_000;
export const LIVENESS_REPROBE_MS = 5_000;
export const ADMISSION_WAIT_MS = 500;
export const RELAY_DENIAL_BACKOFF_INITIAL_MS = 10_000;
export const RELAY_DENIAL_BACKOFF_MAX_MS = 120_000;
export const SHUTDOWN_GRACE_MS = 2_000;
```

| 类别 | 值 |
| :--- | :--- |
| 关闭码 | `shutdown 0` / `not_a_member 1` / `revoked 2` / `claw_lost 10` |
| 流重置 | `gateway_unreachable 3` / `bad_request 4` |
| WS 操作码 | `text 1` / `binary 2` / `close 8` |

关闭码的语义与 reducer 的事件一一对应：`not_a_member`、`revoked`、`claw_lost` 正是 `disconnect` / `invalidate_tokens` 之后会发生的事。

还有一个隐写式的小常量：

```ts
export const SYNTHETIC_PEER_PREFIX = "fd69:726f:6800";
```

`0x69 0x72 0x6f 0x68` 就是 ASCII 的 `iroh`——合成对端地址的前缀里藏着后端名字。

## Pure-Function Discipline and Portability

- **只用 WebCrypto**：`crypto.subtle` 的 `importKey` / `deriveBits` / `sign` / `verify` / `encrypt` / `decrypt`，加上 `getRandomValues`。没有 `node:crypto`，所以能在 Workers 里跑。
- **ES2023 是下限**，因为 `canonicalize` 与快照排序用了 `Array.toSorted`（会复制，不原地改）。
- **不 import `DOM.Iterable`**：即使本机编译器能从 `DOM` 里看到迭代器，vendored 的下游可能只有 `DOM`。这条限制写在文档里，靠 `tsconfig.portable.json` 机器检查。
- **fixtures 是跨语言契约**：`fixtures/v1-draft/statements.json` 86 KB，`src/testing/` 提供确定性向量构造器（`./testing` 导出）。别的语言要证明自己兼容，验这份 JSON 比读代码便宜。
- **`parseStatement` 是唯一入口**：所有 reducer 写路径都先过它，`refuse(state, parsed.code, parsed.detail)` 直接透传错误码，所以结构校验的错误码与验签错误码共享同一个 `AuthorityErrorCode` 联合类型。

## Corrections

| 常见读法 | 源码实际 |
| :--- | :--- |
| 包导出的是编译产物 | `exports` 直接指向 `./src/index.ts` 与 `./src/testing.ts`，没有 `dist` |
| Discovery 返回的就算数 | 一切安全事实都是签名语句，消费方用自己的 pin 复算；Discovery 只是镜像与信箱 |
| 撤销 = 删掉记录 | 撤销按 `listedSeq <= body.seq` 覆盖；覆盖不到就 `seq_conflict`，旧撤销对"重新批准"无效 |
| 合法 root reset 后客户端换 pin | 永不迁移；`verifyBindingForPin` 对合法 reset 也返回 `owner_reset`，要求重新 enrollment |
| 成员一变就直接断连 | reducer 只产出六种事件，断连 / 失效 token / 取消运行由宿主执行 |
| 邀请兑换即入会 | 兑换只到 `pending`；入会要 `MembershipChange` 的 `add` 批准，且角色与 key 必须对齐 |
| 邀请可以走信箱 | 信箱只允许撤销、root 签名语句、恢复包 `add_member_device`；`set_member_recovery_kit` 一律 `not_direct` |
| 快照越新越好 | `binding_seq` 比绑定还新是 `snapshot_ahead`（拒绝）；"更新"只在同 K_gw 下比较 |
| seq 只能单调加 | `Revocation` 允许落后（只拒超前），因为它可能迟到 |
| 6 位码是弱密码 | 它是绑定 transcript 的 SAS 校验值，配合先承诺后揭示使用，不是可爆破的口令 |
| 节点和成员是一类身份 | Node 是独立密钥类：无 owner/member 权限，每次准入都要 owner 或 R 签名 |

## 读这一册要记住的三件事
1. **语句的边界是"域前缀 + JCS body"**：类型与版本都进了被签字节，所以既不能混用也不能跨版本重放；`body` 加字段等于新语句。
2. **权威层是 reducer + 事件**：三个写入口、六个事件、`seq` 两条不对称规则、信箱三条放行一条永久拒绝。
3. **防重放的锚是 `listed_seq`**：撤销必须覆盖密钥"被写入时"的 seq 才生效；这把"删除后重加"从时间攻击降级成一次显式的重新签名。

## Links

- [OpenClaw](/docs/CS/AI/LLM/Agent/Product/OpenClaw/OpenClaw.md)
- [Security](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Security.md)
- [Secrets](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Secrets.md)
- [Multiplayer](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Multiplayer.md)
- [NativeApps](/docs/CS/AI/LLM/Agent/Product/OpenClaw/NativeApps.md)
- [GatewayClient](/docs/CS/AI/LLM/Agent/Product/OpenClaw/GatewayClient.md)
- [WorkerRuntime](/docs/CS/AI/LLM/Agent/Product/OpenClaw/WorkerRuntime.md)

## References

- [OpenClaw v2026.12.20 source](https://github.com/openclaw/openclaw/tree/v2026.12.20)
- [RFC 8785 JSON Canonicalization Scheme](https://www.rfc-editor.org/rfc/rfc8785)
- [RFC 8032 Ed25519](https://www.rfc-editor.org/rfc/rfc8032)
- [RFC 7748 X25519](https://www.rfc-editor.org/rfc/rfc7748)
- [WebCrypto API](https://www.w3.org/TR/WebCryptoAPI/)
- [iroh](https://www.iroh.computer/)
