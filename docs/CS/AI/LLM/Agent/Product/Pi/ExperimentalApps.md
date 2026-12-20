# Pi Experimental Apps

> 版本基线：本文按 **v1.10.0**（commit `23b38e60`，2026-12-11 发布）源码核验。重要现状变化：**`apps/p3` 在 v1.10.0 已整体移除**，`apps/` 现为 `p2` / `p2-mac` / `p4` / `p4-mac` / `p4-windows`；本文引用的 p3 三份设计文档（decisions / direction-pi-roam / reload-loop book）在 v1.10.0 不复存在，只能保留 v1.5.2 的历史引用，不能改成 v1.10.0 tag。其余 p2 文档（`optimistic-ui.md` / `DEV.md`）仍在。

## Introduction

`apps/p2` 与（v1.5.2 时的）`apps/p3` 不是产品，而是 Pi 作者用来把 [Chord](/docs/CS/AI/LLM/Agent/Product/Pi/Chord.md) 的插件热替换模型推到极限的实验场。这里的设计文档记录的是**方向、决策与待办**，不是已交付功能：p2 是一个带 web/TUI 双前端的服务器实验，p3 是「reload loop」与资源模型的下一轮构想。读这些文档的正确姿势是先分清「已经写进代码的机制」与「owner 拍板但仍在纸上的决策」——把后者写成已实现是这一 subtree 最容易犯的错。

## Evals-Facing Evidence vs Design Vision

有趣的是，这些实验文档的一部分已经被 [Evals](/docs/CS/AI/LLM/Agent/Product/Pi/Evals.md) 反过来当成测试素材：`evals/*.docs.eval.ts` 用「有文档 / 无文档」两臂对比，测量模型读到这些设计文档后行为是否改善。也就是说，p2/p3 文档既是设计意图的载体，也是评测用的语料。

> 现状提示（v1.10.0）：`apps/p3` 已删除，其文档不再随仓库分发；下面关于 p3 的章节是对 v1.5.2 当时文档内容的历史记录，用来解释设计脉络与评测语料的来源，不代表 v1.10.0 仍可在仓库中打开这些文件。v1.10.0 的 `evals/lab/` 与新增的 `codemode-tools.eval.ts` 已改用工具目录语料（见 [Evals](/docs/CS/AI/LLM/Agent/Product/Pi/Evals.md)）。

## Optimistic UI: The One Pattern Actually Written Down

`apps/p2/docs/optimistic-ui.md` 是少数给出了可操作规则的文档。它规定：用户等待结果的动作必须立刻显示效果（开关翻转、行改名、消息进 transcript），而乐观值之所以能在调用结算时安全丢掉，靠两条规则——**方法要等到自己的效果落定才返回**，且**服务端在发 `result` 之前先发已提交的 `state`**：

```markdown
1. **A method that should feel instant awaits its own effects** and keeps them on the host that answers (Chord's
   guide; decision "App authoring rules confirmed by the p2 audit"). `Sessions.rename` commits the catalog before it
   returns; `ChatMode.set` returns once the followed Durable document changed.
2. **A call's answer follows its state** (Chord decision of 2026-11-05): before a host sends a `result`, it sends the
   page the `state` it committed. When the call resolves on the page, the new value is already there.
```

结果是页面不需要任何「猜测值 vs 服务端值」的对账逻辑：成功时真值在同一帧替换猜测，失败时真值就是旧值，猜测自然回滚，只需显示错误。反过来，如果某个方法在效果完成前就返回（后台任务、延迟上报的 native），规则要求显示 **pending state** 而不是猜测——这条边界是乐观 UI 不被误用的关键。

## The Reload Loop

`apps/p3/docs/reload-loop/book.md` 用一段具体场景开场：Agent 在手机上编辑 `apps/p3/plugins/hello/server.ts`，页面只显示「1 plugin changed」，用户点 Apply 后那个插件换新代码，页面不刷新、滚动位置和半输入文本都在；若编辑的是 `apps/p3/src/api/v1/index.ts`，提示变成「restart needed」，只能重启整个进程。文档明确：

```markdown
This is the loop for development and production alike: p3 has no dev mode. The phone, slayer and a test run the same
code paths. What decides whether an edit is a quiet plugin reload or a restart is only which file it touches.
```

它把代码分三类：base code（启动脚本、API、entries、Chord、React）只在启动时加载或打包；plugin code 按插件构建、运行时替换；data（store、文件）永远不是代码，两种方式都存活。这与 [Chord](/docs/CS/AI/LLM/Agent/Product/Pi/Chord.md) 的 facet / host-keyed / 旧 attempt 排空机制是同一设计在应用层的体现，但注意：**p3 的这些描述是实验文档中的目标形态，不是 `packages/` 已发布的能力**。

## Decisions as a Living Log

`apps/p3/docs/decisions.md` 是 owner 决策的时间顺序日志（最新的在最后），不是规格说明书。里面既有已定的原则，也有明确标注「to be specified」「out of scope」的意向。例如「reloads first」被定成第一优先级、要求每一步都要在「编辑插件时不丢状态、restart mark 保持 false」才算完成；「baby steps」要求从 kit server + 一个页面插件开始逐步加；principal 集合暂定 `server` / `worker` / `user` / `guest`。而关于 UI 归属的判断给了理由：

```markdown
**UI is contributed from a plugin's facet (owner, 2026-11-06: "A"):** a page or terminal plugin contributes its
components from its facet's setup; objects in a page supply data (held with `useHold`), never the UI itself. Reason:
a facet's contribution is swapped in one update on a reload, always styled; an object's UI stays old until its
successor is live and can show unstyled meanwhile
```

这解释了为什么 facet 在 Chord 里被设计成「只声明、setup 结束即失效」——实验应用的需求直接反过来塑造了底座。

## Direction Under Discussion

`apps/p3/docs/direction-pi-roam.md` 的标题就写着 **"Direction under discussion"**，开头第一句："Notes only, nothing decided." 它畅想个人 Pi 实例、通过 Radius 做备份与远程访问、一键云主机，并且把「实例就是信任边界」当作推论——权限与资源机器大部分被推出 Pi 之外。这类文档的价值在于暴露权衡（例如「实例内多人协作并未解决」），而不在于描述现有功能。

## Security Boundary in p2

`apps/p2/DEV.md` 相对更像工程纪律：它明确规定不要把认证、socket、原始终端管理、机器访问挪进可下载代码；trusted Worker bootstrap 必须在**任何下载模块求值之前**丢掉 `fs.read` / `fs.write` / `worker` / `net` / `child` / `addon` / `wasi` / `inspector` 权限。理由写得很具体：Node permission-mode worker 在显式丢弃之前有隐式的模块读授权，且继承的数字 fd 能绕过基于路径的检查。这与 [Security](/docs/CS/AI/LLM/Agent/Product/Pi/Security.md) 里「Pi 本体无内置沙箱」形成对照——p2 是在实验一个比生产 CLI 更硬的隔离姿态。

## Corrections

| 常见误述 | 源码事实 |
| :--- | :--- |
| `apps/p2` / `apps/p3` 是 Pi 的下一版产品 | 它们是实验应用与设计笔记；`direction-pi-roam.md` 明写 "nothing decided" |
| reload loop 已经是 `packages/` 的发布能力 | 它是 p3 实验文档描述的目标形态，底座机制来自 Chord，但 p3 本身不是发布产物 |
| 乐观 UI 靠页面端的对账逻辑 | 靠「方法等效果完成 + 真值先于 result 送达」，页面只负责丢弃猜测 |
| 任何方法都能用乐观猜测 | 效果晚于返回的工作必须显示 pending state，不显示猜测 |
| p3 有 dev mode 与生产路径之分 | 文档明确 "p3 has no dev mode"，手机、测试与生产走同一条路径 |
| p2 的安全边界等同于生产 CLI | p2 文档要求在下载模块求值前丢弃多种 Node 权限，姿态比生产 CLI 更硬 |
| v1.10.0 仓库里仍有 `apps/p3` 及其三份设计文档 | v1.10.0 已整体删除 `apps/p3`；本文相关引用保留 v1.5.2 tag 作为历史记录，不代表新版仍可取用 |
| v1.10.0 的 `apps/` 还是 p2/p3 两个实验 | 现为 `p2` / `p2-mac` / `p4` / `p4-mac` / `p4-windows`，p3 被 p4 系列取代 |

## Links

- [Pi 枢纽](/docs/CS/AI/LLM/Agent/Product/Pi/Pi.md)
- [Chord：组合运行时](/docs/CS/AI/LLM/Agent/Product/Pi/Chord.md)
- [Telemetry：遥测契约](/docs/CS/AI/LLM/Agent/Product/Pi/Telemetry.md)
- [Evals：行为评测](/docs/CS/AI/LLM/Agent/Product/Pi/Evals.md)
- [Security：项目信任与隔离](/docs/CS/AI/LLM/Agent/Product/Pi/Security.md)

## References

- [p2 乐观 UI 模式（v1.10.0，仍存在）](https://github.com/earendil-works/pi/blob/v1.10.0/apps/p2/docs/optimistic-ui.md)
- [p2 开发与安全边界（v1.10.0，仍存在）](https://github.com/earendil-works/pi/blob/v1.10.0/apps/p2/DEV.md)
- [p3 reload loop（v1.5.2；v1.10.0 已删除，链接仅作历史存档）](https://github.com/earendil-works/pi/blob/v1.5.2/apps/p3/docs/reload-loop/book.md)
- [p3 决策日志（v1.5.2；v1.10.0 已删除，链接仅作历史存档）](https://github.com/earendil-works/pi/blob/v1.5.2/apps/p3/docs/decisions.md)
- [Pi Roam 方向讨论（v1.5.2；v1.10.0 已删除，链接仅作历史存档）](https://github.com/earendil-works/pi/blob/v1.5.2/apps/p3/docs/direction-pi-roam.md)
