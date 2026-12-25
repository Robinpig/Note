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

## p4: One Pi per Person

p3 被删之后，接棒的不是 p3 的延续，而是 `apps/p4`——仓库里体量最大的应用（2,174 个 `.ts`/`.tsx`、约 36 万行）。它的定位一句话：**一个人一个 Pi** —— 在你自己机器上跑一个 server，每个会话一个 worker 进程，命令是 `p4`，底座是 Chord（对象、准入、表、列表、reload）与 Durable（agent 运行时）。

先分清三层，这是读 p4 的唯一入口：

| 层 | 位置 | 改它要什么 |
| :--- | :--- | :--- |
| base | `src/`（`bin.ts` / `server.ts` / `worker.ts` / `supervisor.ts`、`files.ts`、`local-socket.ts`、`app.ts`、`src/api/v1/`、`src/things/`） | **只能重启**：`p4 apply` 会把这些文件列成 "restart needed" |
| plugin | `plugins/<name>/`，一个目录一个插件 | `p4 apply` 构建改动过的插件并 rollout，**不重启、不刷新页面** |
| data | 各 store、签名、socket | 两种方式都存活 |

这条分界就是 p3 文档里那句 "What decides whether an edit is a quiet plugin reload or a restart is only which file it touches" 的正式落地——**p4 没有 dev mode**，手机、桌面壳、测试跑的是同一条代码路径。

### The Command and the Layout

```text
p4            后台起 server 并打印端口（有登录插件时再给一个 owner link）
p4 server     前台跑 server
p4 status     端口、pid、data 目录、版本、启动时间、会话 worker 列表
p4 stop       停掉（--wait 秒后强杀它和它点名的 worker）
p4 restart    stop 再后台 start
p4 apply      构建改动的插件并 rollout；把改动的 base 文件点名（"restart needed"）
p4 list       本机所有 Pi 及其状态
p4 paths      每个 Pi 的文件在哪（--json 给一整个对象）
```

`--pi <name>` 指定实例，缺省叫 `default`、端口 **8799**；其它 Pi 首次启动抓一个空闲端口并记住（写进 `pi.json`）。目录按各系统的规矩分四类（config / data / state / cache）：Linux 跟 `XDG_*`，macOS **一个变量都不读**（从 Finder 启动的 app 看不到 shell 变量，且命令与 Mac app 必须在同一处找到同一个 Pi）。`--dir <path>` 把整个 Pi 收进一个目录。

一个容易踩的运行细节：**socket 路径有长度上限**（macOS 103 字节、Linux/Android 108）。data 目录里的 `supervisor.sock` 是最长的那个，超了就通过临时目录（macOS）或 `$XDG_RUNTIME_DIR`（其它）里的短链接去 bind 和 connect；没有 `$XDG_RUNTIME_DIR` 时这种 data 目录会被**拒绝**。

### Trust Boundary Is the OS User

命令与 server 之间**走 data 目录里的 unix socket，不走 HTTP，也不带 token**：信任边界就是操作系统用户。所以 owner 的任何进程（自己的终端、插件、agent 的工具）都能 stop 或 apply，别的用户不能。

这条边界也是 p4 **至今不在 Windows 上跑**的原因（ERNDL-1059）：Windows 上对应的东西是命名管道，本机每个用户都能连。同理，每次启动都会把 Pi 的每个目录设成私有，并在父目录不属于自己/root、或对所有人可写且没 sticky bit 时拒绝启动；config 目录或插件根**只要其他人可写（不只是同组）就拒绝**——那里面是 server 要执行的代码。

### Session Workers

worker 不是常驻的：**有人持有某个 session host 上的对象、且路由准入通过时**才起。准入分两种——server 自己的代码永远可以；其他人只有在会话的 agent thing 放行时才行（`SessionAccess`，由 base 声明、sessions 插件提供）。硬约束是 **worker 永远到不了另一个会话的 worker**。

`runner` 插件负责一份进程一会话：空闲超时后停掉；worker 崩了或丢了 link，该会话进入失败态，直到重试或一次 apply；被停掉的会话保持停止，apply 也不会把它拉起来。

### What the Base Gives, What Plugins Add

base 只放「插件加载前必须存在」的东西：进程入口、Pi 与 data 目录、作为锁与命令通道的 socket、`app.ts`（p4 是什么：API、kind、principal）、`src/api/v1/`、以及 `src/things/`（things 层：kind、workspace、人与组、tick、World、列表、页面的注册表/视图宿主/视图顺序，由核心 facet `pi.things` 提供）。

其余 30 来个内建插件各管一段，读它们比读文档快：

- **跑起来**：`runner`（一会话一进程）、`control`（命令的 apply 与 owner 的 `ControlPlugins`）
- **主体与准入**：`sign-in`（token 登录，从不用 cookie；owner link 与邀请页）、`auth`（外部登录流程、attempts 与表单、浏览器回跳）、`things`（things 层的页面：Settings、Share、增删改移对话框、人与组页）
- **对话面**：`sessions`（会话 workspace kind 与其 agent thing）、`transcript`（会话与页面上的 transcript/composer、按钮与补全、文件拖放）、`mentions`（`@` 类型，人与 agent 是头两种）、`notes`（model kind）
- **能力面**：`harness`（会话 worker 上的 agent 运行时：Durable + kind 的 parts/tools、`thingHarness` / `thingTools`）、`tools`（read/write/edit/bash 与文件卡片）、`files`（机器文件、上传下载路由、文件面板与预览器）、`terminals`（会话终端由 pi-env daemon 持有，能活过页面、apply 与重启）、`prompt`（指令、AGENTS.md、skills、prompt 模板，各带开关）、`environments` / `ssh`（机器接口与 SSH 机器 kind）、`mcp`（MCP server kind + `mcp.json` 文件 kind）、`codemode` 侧的工具入口在 harness 里
- **账号与运维**：`radius`、`providers`、`login-import`（接管服务器机器上已有的 API key）、`shell-env`（跟随登录 shell 的环境）、`secrets`（加密值与启动恢复）、`backup`（备份目标、上传、还原）
- **壳与外观**：`layout`（面板网格）、`preferences`、`chrome`（页面框架、app 切换器、`/me`、外观与语言）、`home`（新 Pi 的首页与首启卡片）、`host-bridge`（页面与桌面壳/Radius shell 之间的通道，含无登录页面要跑的 `signed-out.ts` 与测试用 fixture）、`coding`（编码 app 与 workspace kind）、`translations-de`

`p4 apply` 只加载**改动的插件**；base 的改动（含 API 模块）永不热加载。supervisor 负责在 server 崩溃后把它拉起来，并在 owner 点 Restart 时立刻重启；它打印的东西在 `logs/server.log`。

### The Three Shells

| 壳 | 技术栈 | 现状 |
| :--- | :--- | :--- |
| `p4-mac` | SwiftUI + SwiftUI `WebView`，macOS 26.2+（首个带 WebKit 26.2 / Navigation API 的版本），仅 Apple Silicon | 显示本机运行中的 Pi 的页面，按 owner 登录，窗口按钮浮在页面之上并把安全区告诉页面；File > New Pi Window 开第二个；Debug 构建不带运行时，没人应答时等 `p4` 起来 |
| `p4-windows` | C# + WinUI 3（Windows App SDK 2.7）+ WebView2，unpackaged、self-contained、Native AOT，Win11 x64/ARM64，MSIX 分发 + Windows 自带更新 | **目前 Pi 还是 stand-in**：显示 host-bridge 的共享 stand-in 页面（ERNDL-1474），由 `Pi/StandInChannel.cs` 应答；远程 Pi 优先，本机 Pi 等 p4 的命令通道在 Windows 上变安全后才接 |
| `p2` / `p2-mac` | p2 是自托管 Durable UI（约 175k 行），p2-mac 是 Swift 壳 | p2 README 顶部就写着 **EXPERIMENTAL / "It will be gone soon"**，数据格式与 API 不保证 |

p2 与 p4 的取向差异值得记一笔：p2 明说 owner 在 server 与其 worker 上有完整 agent 与 shell 控制权、**不是服务端文件系统隔离**，下载来的 TUI facet 在访客机器的受限 worker 里跑；p4 则把「一个人一个 Pi、实例即信任边界」当前提，靠操作系统用户与私有目录守边界，没有另造一套应用层鉴权。

<div style="text-align: center;">

![](./img/pi-p4-topology.svg)

</div>

<p style="text-align: center;">图 1. p4 的形状：一个 supervisor 看住 server，server 按会话 fork worker，命令走私有 socket，三个壳都只是页面的容器。</p>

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
| p4 是「p3 的下一版」，仍是设计文档 | p4 是 36 万行代码的实装（base + 30 余个内建插件 + 三个壳），p3 才是被删掉的设计笔记 |
| p4 用 HTTP + token 做命令鉴权 | 命令走 data 目录里的 unix socket，不带 token；信任边界是 OS 用户（这也是它暂不支持 Windows 的原因） |
| p4 的每个会话都有常驻 worker | worker 在「有人持有该 session host 上的对象且准入通过」时才起，空闲超时即停 |
| 改 p4 的任何代码都能热替换 | 只有 `plugins/` 能 apply 热换；`src/`（base 与 API）必须重启，apply 会把它们点名 |
| 三个壳共用一套实现 | macOS 是 SwiftUI+WebView，Windows 是 C#+WinUI3+WebView2 且 Pi 仍是 stand-in，p2 系列是另一条实验线 |

## Links

- [Pi 枢纽](/docs/CS/AI/LLM/Agent/Product/Pi/Pi.md)
- [Chord：组合运行时](/docs/CS/AI/LLM/Agent/Product/Pi/Chord.md)
- [Telemetry：遥测契约](/docs/CS/AI/LLM/Agent/Product/Pi/Telemetry.md)
- [Evals：行为评测](/docs/CS/AI/LLM/Agent/Product/Pi/Evals.md)
- [Security：项目信任与隔离](/docs/CS/AI/LLM/Agent/Product/Pi/Security.md)

## References

- [p2 乐观 UI 模式（v1.10.0，仍存在）](https://github.com/earendil-works/pi/blob/v1.10.0/apps/p2/docs/optimistic-ui.md)
- [p2 开发与安全边界（v1.10.0，仍存在）](https://github.com/earendil-works/pi/blob/v1.10.0/apps/p2/DEV.md)
- [p4 总览与命令（v1.10.0）](https://github.com/earendil-works/pi/blob/v1.10.0/apps/p4/README.md)
- [p4 target API v3.5（v1.10.0）](https://github.com/earendil-works/pi/blob/v1.10.0/apps/p4/docs/target-api.md)
- [p4 文档入口与任务表（v1.10.0）](https://github.com/earendil-works/pi/blob/v1.10.0/apps/p4/docs/README.md)
- [p4 macOS 壳（v1.10.0）](https://github.com/earendil-works/pi/blob/v1.10.0/apps/p4-mac/README.md)
- [p4 Windows 壳（v1.10.0）](https://github.com/earendil-works/pi/blob/v1.10.0/apps/p4-windows/README.md)
- [p3 reload loop（v1.5.2；v1.10.0 已删除，链接仅作历史存档）](https://github.com/earendil-works/pi/blob/v1.5.2/apps/p3/docs/reload-loop/book.md)
- [p3 决策日志（v1.5.2；v1.10.0 已删除，链接仅作历史存档）](https://github.com/earendil-works/pi/blob/v1.5.2/apps/p3/docs/decisions.md)
- [Pi Roam 方向讨论（v1.5.2；v1.10.0 已删除，链接仅作历史存档）](https://github.com/earendil-works/pi/blob/v1.5.2/apps/p3/docs/direction-pi-roam.md)
