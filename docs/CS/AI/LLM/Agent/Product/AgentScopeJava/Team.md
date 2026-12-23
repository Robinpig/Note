## Introduction

[技能分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Skill.md) 讲的子 agent 是**单向下派**：父 agent 派生一个子 agent、等它返回一条结果。团队（AgentTeams）是另一种形状——**一块共享任务板 + 一个邮箱**，多个成员各自占一个 session，互相看得见对方的工作，靠通知互相唤醒。

这不是"更复杂的子 agent"。两者最关键的差别在于**谁掌握全局**：子 agent 的执行栈归父所有，父天然知道一切；团队的成员是平级的独立会话，谁也不知道别人手里那条任务做到哪一步——所以它必须把"状态"外置成看板，把"事件"外置成邮箱。

## Why A Board, Not Shared Context

把多 agent 协作做成"共享一份对话上下文"看起来更简单，但会立刻撞上三个问题，看板把这三件事分别解掉：

- **容量**：context 里只放摘要（`boardDigest` 每条结果截断到 600 字符），全量在 store 里，随时可按需 `listTasks`。
- **并发**：每个状态迁移都是一次 `putIfVersion`，冲突抛 `TeamConflictException` 让调用方重读重试，而不是靠"大家小心点"。
- **恢复**：`TeamContext.RecoveryContext` 就是为崩溃重启准备的——它携带上一次的 `previousSessionId`、`restartCount`、崩溃前已完成的任务、被中断的那条任务、以及最近几条团队消息，让重开的成员不必从零猜。

一句话概括这套设计的取舍：**用一块带乐观锁的看板换掉共享内存**。本地实现只依赖 `BaseStore`（`putIfVersion`），因此不引入额外中间件就能多进程协作；代价是所有进度都得显式落板，没人能靠"我记得"推进工作。

## The Two Coordination Shapes

| 维度 | 子 agent（`task` / `agent_spawn`） | 团队（`team` 工具） |
| :--- | :--- | :--- |
| 形状 | 树，父 → 子，单向下派 | 图，lead + 若干 worker，共享板 |
| 结果如何回来 | 子 agent 返回一条 `Msg`，父在本次调用里拿到 | 成员 `completeTask`，lead 被**唤醒**后读板 |
| 会话 | 同一进程内派生，共享 agent 实例的上下文边界 | 每个成员独立 session，可能在不同副本/不同机器 |
| 全局状态 | 在父的 `AgentState.context` 里 | 在看板里（store 中），context 只放摘要 |
| 失败语义 | 异常冒泡给父 | 成员轮次结束即自动 `failTask`，lead 决定重试/转派/放弃 |
| 谁写最终答案 | 父 | lead（必须自己综合，不能只是转发） |

<div style="text-align: center;">

![两种协调形状](./img/team-two-shapes.svg)

</div>

<p style="text-align: center;">
图 1. 两种协调形状：左边是树，父在本次调用里同步拿到结果；右边是图，状态落在看板、事件落在邮箱，成员之间只通过 store 与唤醒间接相识。
</p>

因此团队能解决的问题是子 agent 结构上做不到的：**任务数超过一次上下文能装下的量、成员之间需要互相看进展、需要跨副本持续数小时**。

## Team Model: Board + Mailbox

模型只有两个原语，其余都是这两者的组合：

- **看板（board）**：每条任务是一个 `TeamTask` record——`taskId` / `teamName` / `namespace` / `subject` / `description` / `state` / `owner` / `blockedBy` / `result` / `version`。
- **邮箱（mailbox）**：每条消息是一个 `TeamMessage` record——`from` / `to` / `content` / `id`。

### Task State Machine

四个状态，只有两条合法入口、三条出口：

```
pending ──claim──> in_progress ──complete──> completed   （终态）
   ↑                   │
   └────unclaim────────┴─────fail────────> failed        （终态）
```

两条硬规则：

- **终态不可再变**：`TeamTask.isTerminal(state)` 只认 `completed` / `failed`，此后 `claimTask` 一定抛冲突。
- **依赖靠 `blockedBy` + completed 集合判定**，不是一个独立的依赖图。`claimableOf` 每次都用「这批任务里哪些已是 completed」现算，所以一个任务只要有一个前置没完成就不可领。

<div style="text-align: center;">

![任务状态机](./img/team-task-board.svg)

</div>

<p style="text-align: center;">
图 2. 任务状态机与命名空间：上半是四条边（claim / unclaim / complete / fail）与卡在 claim 上前置的三道校验，下半是一个团队在 store 里的四块家当。
</p>

```java
public static List<TeamTask> claimableOf(List<TeamTask> tasks, String forMember) {
    Map<String, Boolean> completed = new HashMap<>();
    for (TeamTask t : tasks) {
        if (COMPLETED.equals(t.state())) completed.put(t.taskId(), true);
    }
    ...
    for (String b : t.blockedBy() == null ? List.<String>of() : t.blockedBy()) {
        if (!Boolean.TRUE.equals(completed.get(b))) { blocked = true; break; }
    }
}
```

注意它对 `forMember` 的处理：**空串表示"公开板"**（只看无人认领的），非空表示"这个成员能领的"（含已指派给他的 pending）。这是 lead 视角与 worker 视角唯一的分叉点。

`blockedBy` 不维护反向索引还有个副作用值得知道：当前置被 `unclaim` 回 pending 时，依赖会自动重新变回阻塞态——因为"是否已完成"是每次从当前快照现算的，不是缓存的。

### Namespace Layout

团队的一切都挂在 store 的四个命名空间下，`namespace` 来自 `TeamContext.resolvedNamespace()`（空则为 `"default"`）：

| 命名空间 | key | 内容 |
| :--- | :--- | :--- |
| `teams/{ns}/{team}` | `meta` | 团队元数据：`name` / `objective` / `phase`（`Running` → `Completed`）/ `leadRef` |
| `teams/{ns}/{team}/tasks` | `task-1`、`task-2`… | 任务行，value 就是 `TeamTask.toMap()` |
| `teams/{ns}/{team}/members` | `lead`、`w1`… | 花名册，value 是 `TeamMemberInfo`（含 `sessionId` / `deployMode` / `isLead`） |
| `teams/{ns}/{team}/messages` | 自增 id | 邮箱，按 id 排序即为时序 |

`taskId` 不是 UUID，而是 `"task-" + max(已有序号) + 1`——**人可读、模型好引用**（提示词里就是要它把 `task-3` 传回来），代价是并发创建同名任务会撞 CAS，由 `TeamConflictException` 兜住。

## One Round, End To End

把一次完整协作摊成时间线，最容易看清"哪一步是谁写的、写完唤醒了谁"。下面这九步对应一个最小团队（lead + 一个 worker）：

| 步 | 谁 | 调用 | store 里变了什么 | 谁被唤醒 |
| :--- | :--- | :--- | :--- | :--- |
| 1 | lead | `createTeam` | `meta`：phase=Running、objective、leadRef | — |
| 2 | lead | `createTask` | `tasks/task-1`：state=pending、version=0 | 无 owner 则不发通知 |
| 3 | lead | `assignTask(task-1, w1)` | owner=w1（仍是 pending），version+1 | **w1**（含"先 claim 再干活"的提示） |
| 4 | w1 | `listClaimableTasks` | 只读 | — |
| 5 | w1 | `claimTask(task-1)` | state=in_progress、version+1 | — |
| 6 | w1 | 产品工具（可多轮） | 不碰团队 store | — |
| 7 | w1 | `completeTask(task-1, result)` | state=completed、result 写入 | **lead** |
| 8 | lead | 唤醒后自动刷 `boardDigest` | 只读 | — |
| 9 | lead | 综合答案 → `completeTeam` | `meta`：phase=Completed | — |

几个容易看漏的点：

- **第 3 步之后任务仍是 pending**。`assignTask` 只写 owner 不写状态，认领动作永远由 worker 自己做——否则"指派"就等于"替人开工"。
- **第 6 步可能很长**，而且这一轮里 store 上的任务一直停在 in_progress。这正是"沉默失败"最容易发生的位置，靠第五节的轮次末结算兜底。
- **第 8 步的刷新发生在 `onAgent` 开头**，所以 lead 这一轮里所有推理步看到的是同一份板面快照，不会被自己刚改的板反复扰动。
- 若 w1 在第 6 步之后没有 `completeTask` 就结束了这一轮，任务会以 `failed` 收场（理由取它最后一条 assistant 文本），lead 收到的通知与第 7 步同样格式——**"没干完"和"干失败"在协议上是同一件事**。

## TeamClient: One Interface, Two Implementations

接口注释写得很直白：`Client for AgentTeams coordination (Claude-parity task board + mailbox)`，实现有两种——`LocalTeamClient`（`BaseStore` CAS）与控制面 HTTP。

接口面按角色分组，读的时候按这个分组记比按字母序记要清楚：

- **看板**：`listTasks` / `createTask` / `assignTask` / `claimTask` / `unclaimTask` / `completeTask` / `failTask` / `listClaimableTasks`
- **邮箱**：`sendMessage` / `broadcastMessage` / `listMessages`
- **成员**：`listMembers` / `spawnMember` / `shutdownMember`
- **方案审批**：`submitPlan` / `approvePlan` / `rejectPlan`
- **团队生命周期**：`createTeam(TeamCreateSpec)` / `completeTeam`

### LocalTeamClient: BaseStore CAS

本地实现把每一次状态迁移都做成"读 → 校验 → `putIfVersion` → 失败抛冲突"，与 [工作区分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Workspace.md) 里 `BaseStore.putIfVersion` 的语义完全一致。`claimTask` 是最有信息量的一个，它把**五种失败**摆在同一个方法里：

```java
if (TeamTask.IN_PROGRESS.equals(cur.task().state())
        && claimedBy != null && claimedBy.equals(cur.task().owner())) {
    return cur.task();                                  // 幂等：自己已经开过了
}
long version = expectedVersion <= 0 ? cur.storeVersion() : expectedVersion;
if (cur.storeVersion() != version || !TeamTask.PENDING.equals(cur.task().state())) {
    throw new TeamConflictException("claim conflict for " + taskId);
}
if (cur.task().owner() != null && !cur.task().owner().isBlank()
        && !cur.task().owner().equals(claimedBy)) {
    throw new TeamConflictException("task owned by " + cur.task().owner());
}
if (isBlocked(namespace, teamName, cur.task())) {
    throw new TeamConflictException("task still blocked");
}
```

四个设计点值得单独记住：

- **`expectedVersion <= 0` 表示"按当前版本领"**。接口注释解释了原因：模型经常忘记带乐观锁 token，如果强制要求，worker 会在第一次 `claimTask` 就把自己卡死。这是一个"替模型兜底"而不是"替自己兜底"的决定。
- **幂等优先于严格**：同一个成员重复 claim 同一条 in_progress 任务，返回原任务而不是抛错——因为唤醒可能重复投递。
- **owner 只能是自己或空**：别人指派给自己的可以领，别人已领的不能抢。
- **版本自增写在数据里**：`new TeamTask(..., cur.storeVersion() + 1)`，业务版本号与存储版本号同步推进，方便回放与审计。

### What Local Fails Fast On

本地实现明确拒绝五种操作，异常消息就是它的能力边界：

```java
public Mono<Void> spawnMember(...) {
    return Mono.error(new UnsupportedOperationException(
            "spawnMember requires control-plane TeamClient"));
}
```

同样处理的是 `shutdownMember` / `submitPlan` / `approvePlan` / `rejectPlan`。原因不在实现偷懒，而在**这三类操作要动"别人的进程"**：动态拉起一个成员意味着要在某个运行时里创建一个 session 并启动它，停机意味着要杀掉它，方案审批意味着要在两轮之间挂起一个成员。本地 `BaseStore` 只能写数据，动不了运行时——所以这些能力天然属于控制面。

由此得到一个实操结论：**本地模式适合"成员已存在、各自独立启动"的协作**（例如多个 worker 各自被拉起，连同一个 store）；**"lead 动态拉人"只有接控制面才成立**。

## Task Lifecycle: Claim → Complete

### The Notification Rule

`createTask` 与 `completeTask`/`failTask` 除了改状态，还各做一次**同步投递**：

- `assignTask` / `createTask`（带 owner）→ 给 owner 发一条"你被指派了 task-N，先 claimTask 再干活"。
- `completeTask` / `failTask` → 给 lead 发一条"task-N 已完成/失败，结果是……"。

投递被刻意写成同步阻塞，源码注释给了理由：

> `Persists a notification synchronously. ... A fire-and-forget subscription raced with callers reading the inbox immediately afterwards.`

也就是说，"任务状态变了但没有通知"是比"慢一点"更严重的问题——因为团队里没有轮询兜底（提示词明确要求模型**不要**在循环里 `listTasks`），漏一条通知就等于丢一次唤醒。

`notifyMemberTaskAssigned` 有一段细节：owner 为空或是 `lead` 时不发通知——公开板上的任务由谁来看见谁领，不需要点名。

### Turn-End Settlement

worker 侧有一个容易被忽略的兜底，写在中间件而不是客户端里：

```java
return next.apply(input)
        .concatWith(Mono.<AgentEvent>fromRunnable(() -> settleOwnedTasks(agent, rc))
                .subscribeOn(Schedulers.boundedElastic()) ...);
```

意思是：**worker 这一轮结束时，凡它名下仍是 `in_progress` 的任务，一律 `failTask`，理由取它最后一条 assistant 文本**（截断到 4000 字符）。类注释把动机说得比任何解释都清楚：

> A worker's turn is its whole execution: it runs when woken and stops when the turn ends, with no human to answer it and no later round of its own. So a task it has not settled by then is not being worked on by anyone.

这条规则把"沉默失败"变成了"显式失败"：任务不会永远停在 `in_progress` 让 lead 空等，而是立刻变成 `failed` 并把 worker 的最后一句话交给 lead 判断。相应地，提示词里对 worker 的要求是「不要在轮次结束时还持有未结算的任务」。

注意它只处理 `in_progress`，不处理"已指派但还没领"的 pending——那条任务还在等它自己的下一次唤醒，不算这一轮没干完。另一处对称的例外是 **lead 的任务不被结算**：`settleOwnedTasks` 里 `LEAD.equals(me)` 直接返回，因为 lead 面对的是能催它的人类用户，把它的任务判死没有意义。

## Wakeups: 从成员名字到 session id

这是整套机制里最容易漏看的一环。`TeamClient` 只认识花名册里的名字（`lead`、`w1`），**它拿不到运行时 session id**，所以无法自己唤醒任何人。解法是一个进程级的桥：

```java
public final class TeamWakeups {
    @FunctionalInterface public interface Hook {
        boolean wake(String teamName, String memberName, String notice);
    }
    private static final AtomicReference<Hook> HOOK = new AtomicReference<>();
    public static void register(Hook hook) { HOOK.set(hook); }
}
```

`TeamsMiddleware` 在**类初始化时**就把自己注册进去（`TeamWakeups.register(TeamsMiddleware::wakeupTeamMember)`），因此任何 `TeamClient` 实现发完消息后调 `TeamWakeups.wake(team, to, content)` 即可，不需要依赖中间件包——这是一个刻意的反向依赖：**客户端不知道 session，中间件不知道业务**。

<div style="text-align: center;">

![唤醒链路](./img/team-wakeup-path.svg)

</div>

<p style="text-align: center;">
图 3. 一次唤醒的五段路：状态变更先落一条同步通知，再交给进程级 hook 翻译成会话，最后分两步推送正文与调度；右侧三条失败路径统一落到 pendingNotices，事件不丢只是晚一拍。
</p>

中间件内部再用两张静态表把名字翻译成会话：`BY_SESSION`（sessionId → 中间件）与 `BY_MEMBER`（`team|role` → 中间件）。后者是为了处理"事件先到、session 还没绑定"的竞态。

唤醒动作本身是两步：

```java
Map<String, String> hint = Map.of("type", "hint", "hint", text, "source", "team_event", ...);
bus.inboxPush(sid, hint)
        .then(bus.enqueueWakeup("", sid, agentId))
        .subscribe(null, err -> { ... pendingNotices.add(text); });
```

- `inboxPush` 把事件正文放进收件箱（[接入分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Channel.md) 里那套 `MessageBus` 的 inbox 通道），被唤醒的一轮**开局就能看到**事件内容，而不是被叫醒后面对一个空提示。
- `enqueueWakeup` 交给 gateway 去调度这一轮。
- **失败即缓存**：没有 `messageBus`、没有 sessionId、或者推送报错，通知进 `pendingNotices` 队列，在下一次 `onReasoning` 时随系统消息注入。这条兜底保证了"事件不会因为绑定晚了一拍而丢"。

这套"存 + 唤醒"而不是"直接调用对方"的选择，本质是**投递与执行解耦**：发消息时对方可能正忙、可能没启动、可能在另一台机器上，写入 store 再唤醒是唯一不依赖进程存活的做法；代价就是需要 `pendingNotices` 这样的补偿通道来处理"唤醒时对方还没绑定 session"。

## Team Context: 注入什么

团队信息不走"用户消息"，而是每次推理前拼进系统消息。`onReasoning` 只做一件事：

```java
String section = renderTeamSection(teamContext);
String buffered = drainPendingNotices();
List<Msg> rebuilt = prependToSystemMessage(input.messages(), section + boardDigest + buffered);
```

三段内容各有分工，值得分开记：

1. **`renderTeamSection`**：稳定的身份与规则——团队名、`objective`、花名册（含每个成员的 agentRef 与状态）、`availableActions`、以及 lead / worker 两套行为契约。它还明确禁止模型自造协议：「Never invent XML tags, ✿TEAM✿ markers, or prose-only fake calls — those are not executed.」
2. **`boardDigest`**：**每轮开头刷新一次**的看板快照。lead 的摘要包含每条任务的 id / 主题 / 状态 / owner，终态任务还带结果（截断到 600 字符）；末尾追加两句提示——「你还持有 N 条未结算任务」与「全部结算了就写最终答案并 completeTeam」。
3. **`pendingNotices`**：唤醒失败被缓存下来的事件，属于补偿通道。

`boardDigest` 是 `volatile` 字段、由 `refreshBoardDigest()` 在 `onAgent` 开头异步刷新后 `thenMany` 放行——**同一轮内所有推理步看到的是同一份快照**，避免模型在多步之间被自己刚改的板面反复扰动。worker 的 `boardDigest` 恒为空串：它只需要知道自己手里这一条，看全板反而会诱发越权。

## Tools: 一个工具，按角色裁剪

团队只暴露一个工具 `team`，靠 `action` 参数分派十八种动作。裁剪发生在两处：

```java
private boolean isAllowed(String action) {
    List<String> allowed = context.availableActions();
    if (allowed == null || allowed.isEmpty()) return true;
    ...
    if (("listclaimabletasks".equals(n) || "unclaimtask".equals(n)) && set.contains("claimtask")) {
        return true;
    }
    if ("listmessages".equals(n) && (set.contains("sendmessage") || set.contains("broadcastmessage"))) {
        return true;
    }
    if ("failtask".equals(n) && set.contains("completetask")) return true;
    return set.contains(n);
}
```

- **白名单来自 `TeamContext.availableActions`**，由控制面（或调用方）决定这个角色能做什么；为空则全放开（本地自测友好）。
- **别名按"能力族"折叠**：能 `claimTask` 就必然能看可领列表与撤销；能发消息就必然能读消息；能完成就必然能失败。注释说这是为了「让在动作被命名之前就已启动的会话继续可用」。
- 归一化会**去掉下划线与连字符并转小写**，所以 `list_claimable_tasks`、`list-claimable-tasks`、`ListClaimableTasks` 都能命中。

十八个动作按"谁用、本地能不能跑"排一遍，比读枚举快：

| 动作 | 语义 | 典型持有者 | 本地实现 |
| :--- | :--- | :--- | :--- |
| `listTasks` | 看全板 | 双方 | ✅ |
| `listClaimableTasks` | 我此刻能领什么 | worker | ✅ |
| `createTask` | 建一条任务 | lead | ✅ |
| `assignTask` | 指派给某人（不改状态） | lead | ✅ |
| `claimTask` | 认领 | worker | ✅ |
| `unclaimTask` | 放回板面 | worker | ✅ |
| `completeTask` | 交付结果 | worker | ✅ |
| `failTask` | 显式失败并说明理由 | worker | ✅ |
| `sendMessage` / `broadcastMessage` | 点对点 / 广播 | 双方 | ✅ |
| `listMessages` | 读邮箱 | 双方 | ✅ |
| `listMembers` | 读花名册 | 双方 | ✅ |
| `spawnMember` / `shutdownMember` | 动态拉起 / 停掉成员 | lead | ❌ 需控制面 |
| `submitPlan` | worker 提交方案待批 | worker | ❌ 需控制面 |
| `approvePlan` / `rejectPlan` | lead 批 / 驳 | lead | ❌ 需控制面 |
| `completeTeam` | 收尾，phase→Completed | lead | ✅ |

⚠️ 表里"典型持有者"只是提示词契约层面的建议，**真正的闸门是 `availableActions`**：只要控制面把某个动作写进白名单，worker 也能建任务。反过来说，本地自测时 `availableActions` 留空，十八个动作全开，这时候只能靠模型自觉。

## Wiring: 一行开启

团队模式由 builder 上的 `teamsMode` 打开，`build()` 里做四件事：

```java
if (teamsModeClient != null && teamsModeContext != null) {
    TeamsMiddleware teamsMw = new TeamsMiddleware(teamsModeClient, teamsModeContext);
    if (messageBus != null) teamsMw.wireMessageBus(messageBus, agentId != null ? agentId : name);
    teamsMw.bindSession(teamsModeSessionId);
    inner.middleware(teamsMw);
    for (Object t : teamsMw.getTools()) agentToolkit.registerTool(t);
    capturedTeamsMw = teamsMw;
}
```

- **`wireMessageBus`** 决定唤醒能不能落地；不传 `messageBus` 时通知只能走 `pendingNotices` 兜底（能工作，但成员不会被主动叫醒）。
- **`bindSession`** 让控制面的事件按 sessionId 找到这个中间件；`teamsMode(client, context)` 不传 sessionId 时，只能靠 `BY_MEMBER` 那条路径。
- **工具注册**：`getTools()` 只返回那一个 `team` 工具，它在 `build()` 里被显式 `registerTool`，因此不受 `disablePlatformTools` 之类的裁剪影响（平台工具属于另一条豁免线）。
- 还有一处联动容易被漏掉：`waitTool.setExternalWorkProbe(teamsForWait::hasOutstandingTeamWork)`——**阻塞等待的工具有办法知道"队友还在干活"**，否则它会在自己名下没有后台任务时立刻返回，让 lead 误以为活儿都干完了。

## Boundaries

- **与子 agent**：能用一个 `task` 解决就别开团队。团队的成本在于每次协作都要读写 store、每次唤醒都要跨会话，单机小任务纯属浪费。
- **与 Plan Mode**：`submitPlan` / `approvePlan` / `rejectPlan` 是**团队内部**的方案审批（worker 提、lead 批），与 [工具分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Tool.md) 里的 Plan Mode（agent 自审计划）不是同一件事；本地实现两者都不支持动态成员，因此这条链目前只在控制面可用。
- **与 HITL**：团队成员会话里**没有人类**。worker 的提示词写得很硬：「never ask the user a question, request documents or credentials, or say you will continue later」。缺信息只能两条路——把缺口写进 `completeTask` 结果，或 `failTask` 说明原因。
- **与记忆**：团队进度**不写长期记忆**。看板是权威，`MEMORY.md` 里不该出现任务状态（否则会出现两份互相矛盾的进度）。

## Not Verified

1. **控制面实现的具体行为**：`spawnMember` / `shutdownMember` / `submitPlan` / `approvePlan` / `rejectPlan` 在控制面侧的落点（服务层哪个 controller、如何拉起 session）本轮未追。
2. **`TeamWakeups` 的进程级单例在多团队场景的取舍**：`HOOK` 是全局一个，注释说由"hosting middleware"注册；同进程内多个团队同时运行时是否互相覆盖，未实测。
3. **`deployMode` 的取值语义**：本地创建时默认写 `byo`，其余取值未在源码中找到枚举约束。
4. **`listMessages` 的排序与截断边界**：接口给了 `limit`，本地实现依赖 `store.search` 的顺序，未验证是否严格按时序。

## Links

- [主笔记](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/AgentScopeJava.md)：子系统总览与阅读顺序
- [技能分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Skill.md)：子 agent 的单向下派，与本册对照读
- [接入分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Channel.md)：`MessageBus` 的 inbox 通道与唤醒投递
- [会话分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Session.md)：成员 session 与 turn 租约
- [工作区分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Workspace.md)：`BaseStore.putIfVersion` 的并发语义
- [执行内核分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Execution.md)：中间件与 agent 流的接线点
- [服务分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Service.md)：托管侧的会话与 turn

## References

- [AgentScope Java v2.0.5 — harness/agent/team/TeamClient.java](https://github.com/agentscope-ai/agentscope-java/blob/v2.0.5/agentscope-harness/src/main/java/io/agentscope/harness/agent/team/TeamClient.java)
- [AgentScope Java v2.0.5 — harness/agent/team/LocalTeamClient.java](https://github.com/agentscope-ai/agentscope-java/blob/v2.0.5/agentscope-harness/src/main/java/io/agentscope/harness/agent/team/LocalTeamClient.java)
- [AgentScope Java v2.0.5 — harness/agent/team/TeamTask.java](https://github.com/agentscope-ai/agentscope-java/blob/v2.0.5/agentscope-harness/src/main/java/io/agentscope/harness/agent/team/TeamTask.java)
- [AgentScope Java v2.0.5 — harness/agent/team/TeamWakeups.java](https://github.com/agentscope-ai/agentscope-java/blob/v2.0.5/agentscope-harness/src/main/java/io/agentscope/harness/agent/team/TeamWakeups.java)
- [AgentScope Java v2.0.5 — harness/agent/middleware/TeamsMiddleware.java](https://github.com/agentscope-ai/agentscope-java/blob/v2.0.5/agentscope-harness/src/main/java/io/agentscope/harness/agent/middleware/TeamsMiddleware.java)
- [AgentScope Java v2.0.5 — harness/agent/tool/TeamTool.java](https://github.com/agentscope-ai/agentscope-java/blob/v2.0.5/agentscope-harness/src/main/java/io/agentscope/harness/agent/tool/TeamTool.java)
