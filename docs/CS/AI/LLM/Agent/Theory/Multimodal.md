## Introduction

前面几篇把 Agent 当作「读文本、调工具、写文本」的循环；这一篇补上另一半：**当观测是截图、屏幕、语音流或视频，动作是点击、输入、说话与打断时，循环发生了什么变化**。结论先说：循环本身没有变，变的只是「观测怎么进来」与「动作怎么落地」——以及随之而来的接地误差、时延预算、隐私与信任问题。

五个反直觉的结论先行给出：

1. **多模态不是换一套 Agent，而是换观测与动作的表示**。Reason → Act → Observe 仍在，只是观测从 token 变成图像块、UI 树或音频流，动作从文本变成坐标点击、键盘输入或流式语音。
2. **Computer Use 真正的难点是接地（grounding）与验证**。看懂了不等于点到对的位置，点到了不等于操作生效；高分辨率专业软件的坐标误差会被放大，所以「执行 → 看新截图 → 确认」比一次性长计划更可靠。
3. **语音的难点不是识别，而是轮次与时延**。管线式 ASR → LLM → TTS 简单但延迟叠加；端到端全双工模型能打断、能同时听与说，但状态机、重连与工具调用要重新设计。
4. **屏幕与语音是更敏感的数据**。截图里有密钥与客户信息，录音里有人声与背景对话；它们进入上下文、记忆、回放与遥测时，需要单独的门控。
5. **多模态内容同样是不可信输入**。屏幕上的网页、邮件、图片文字都可能携带指令；不能因为「是像素不是文本」就放松 [Security](/docs/CS/AI/LLM/Agent/Theory/Security.md) 里的信任边界。

<div style="text-align: center;">

![多模态 Agent 循环](./img/multimodal-loop.svg)

</div>

<p style="text-align: center;">图 1. 多模态 Agent 循环：文本、截图、屏幕、语音与视频进入模型，动作变成 GUI 操作、工具调用、语音回复或媒体发送；环境状态再变成下一步观测，底部是 Computer Use 与 Realtime Voice 各自的难点与隐私提醒。</p>

## Modalities and Action Spaces

不同模态进入循环的方式不同，能做的动作也不同：

| 模态 | 怎么进入上下文 | 动作空间 | 主要难点 |
| :--- | :--- | :--- | :--- |
| 文本 / 文件 / 代码 | 直接 token 化；文件按需读入 | 编辑、执行、调用工具 | 上下文容量与压缩（见 [Compaction](/docs/CS/AI/LLM/Agent/Theory/Compaction.md)） |
| 截图 / 图像 | 图像分块 + VLM token；必要时先 OCR / caption | 理解、定位、生成图像 | 分辨率与 token 成本；小字与密集界面 |
| 屏幕 / GUI | 截屏，辅以可访问性树 / UI 树 | 点击、双击、输入、滚动、快捷键、拖拽 | 坐标接地误差；窗口状态不可见；破坏性操作 |
| 语音 | ASR 转文本，或原生音频 token 流 | 语音回复、打断、调用工具 | 轮次判断、端到端时延、识别错误 |
| 视频 / 媒体 | 抽帧、字幕、媒体模型理解 | 生成 / 发送图像、视频、音乐；转写 | 成本高；时间对齐；版权与隐私 |

一个常见的架构选择是：**理解尽量交给模型原生能力，工具只在能力缺失时兜底**。OpenClaw 的媒体理解就是这个思路——活跃 chat 模型本身支持视觉时直接跳过图片理解；只有模型不具备该模态能力时，才按 image → audio → video 的顺序调用理解 provider（图片转 caption、音频转 transcript、文档转文本/图片）。这避免了对同一张图做两遍昂贵的描述。

## Perception, Grounding, and Action

Computer Use 把操作对象从「文件与 shell」扩展到「屏幕上的任意 GUI 应用」：Agent 在授权后截屏、点击、输入并控制桌面应用。工程上通常分三层：

1. **工具与参数校验**：把点击、输入、滚动等动作暴露成受约束的工具，校验坐标与文本参数。
2. **会话授权与安全调度**：哪些应用/操作允许自动执行，危险动作是否要人批；这一层要和 [Permission](/docs/CS/AI/LLM/Agent/Theory/Permission.md) 的权限模型对齐。
3. **平台运行组件**：操作系统级的截屏与输入注入。例如 cc-haha 在 macOS 走签名的 Swift 守护进程，Windows / Linux 用随安装包分发的原生 `agent-desktop` 组件，避免要求用户单独装 Python。

接地（grounding）是多模态 Agent 最像「具身智能」的地方：模型要把「点保存按钮」映射到屏幕上的一个坐标或控件。常见做法与权衡：

| 观测表示 | 优点 | 代价 |
| :--- | :--- | :--- |
| 纯截图 | 通用，任何应用都能用 | 分辨率高时 token 贵；小控件与专业软件容易读错 |
| 截图 + 可访问性树 | 控件有角色、名称与层级，定位更稳 | 不是所有应用都暴露；树可能巨大，需要裁剪 |
| 纯 UI 树 / DOM | 精确、可脚本化 | 只覆盖暴露接口的应用；跨应用工作流不通用 |
| 截图 + OCR | 对文字型界面友好 | 布局与图标理解弱；OCR 错误会污染判断 |

高分辨率专业 GUI 是明显的难点：ScreenSpot-Pro 专门评估专业高分辨率屏幕上的 GUI grounding，说明「看得清」和「点得准」仍是独立能力。工程上更稳的做法不是一次规划几十步点击，而是**小步执行 + 每步验证**：动作后重新截屏或读取界面状态，确认生效再继续；失败时重试或换路径，而不是沿着错误状态硬走。

此外，**屏幕上的内容是不可信输入**。一个网页、一封邮件或一份文档里的文字可能诱导 Agent 点击、复制或外发数据；Computer Use 的权限边界必须独立于模型判断，危险操作（删除、支付、发送、修改系统设置）要走审批与沙箱/账户隔离。

## Realtime and Full-Duplex

语音 Agent 有两条实现路线：

| 路线 | 结构 | 优点 | 代价 |
| :--- | :--- | :--- | :--- |
| 管线式 | ASR → 文本 LLM → TTS，逐段串行 | 每段可替换、可观测、易接现有工具 | 端到端延迟叠加；轮次判断靠 VAD；打断处理粗糙 |
| 端到端 / 实时模型 | 音频或音频+文本 token 直接进模型，流式输出语音 | 低延迟、保留韵律与情绪线索、可全双工 | 状态机复杂；工具调用与文本协议要另设计；可观测性更弱 |

Moshi 是后者的代表：作为实时全双工语音模型，它同时处理听与说，论文报告理论延迟约 160ms、实际约 200ms，并支持流式语音识别与合成。但「模型能实时」不等于「产品能实时」：真实系统还要处理打断（barge-in）、模型断线重连、工具调用期间的话术、噪声与多人说话。

AgentScope 的 `RealtimeAgent` 是一个值得读的工程样本：它不继承普通 Agent 类，而是把 **turn-taking 状态机**夹在实时模型与 transport 之间；有活跃回复流时禁止再开第二条，transport 是借用的、不由 Agent 关闭；模型断线时下行泵不退出，而是标记 disconnected，等下一句用户音频再重连。早期版本尝试用 `truncate()` 处理打断，后来把 `TruncationSupport` 枚举与 `model.truncation` 一起删掉，barge-in 收敛为更简单的三步——说明实时语音的复杂度往往来自状态同步，而不是模型能力本身。

语音评测不能只看转写准确率。至少还要看：**端到端延迟分布**（首字/首音、轮次响应）、**打断响应**（用户抢话后多久停止、是否错误继续）、**轮次判断**（该听时听、该说时说）、**工具调用的参数正确率**（ASR 错字会污染参数）以及**任务完成率**。

## Memory, Privacy, and Trust

多模态数据进入 [Memory](/docs/CS/AI/LLM/Agent/Theory/Memory.md) 与 [Observability](/docs/CS/AI/LLM/Agent/Theory/Observability.md) 时，风险比纯文本更高：

- **留存面更大**：截图包含未聚焦的窗口、通知、密钥与客户信息；录音包含背景对话。写入长期记忆或回放记录前，要明确哪些帧/片段可以留、留多久、谁能看。
- **脱敏更难**：文本可以用正则脱敏，图像与音频需要 OCR/转写后再脱敏，或直接不入库、只存摘要与引用。
- **观测与回放要分级**：调试需要完整截图/音频，但导出、共享与训练使用要另设门控；这和 [Observability](/docs/CS/AI/LLM/Agent/Theory/Observability.md) 里「观测面不能绕过权限」是同一条原则。
- **供应链与工具**：媒体生成与理解常调用第三方 provider；把 ffmpeg、转码、下载、模型 API 放进沙箱或边界进程，避免「理解一个附件」变成任意代码执行或任意 URL 下载。OpenClaw 把共享的 `src/media/`（probe / transcode / inline-image / attachment + ffmpeg 沙箱 + media store）与生成、理解两侧解耦，就是这种边界意识。

## Evaluation

多模态评测同样遵循 [Evaluation](/docs/CS/AI/LLM/Agent/Theory/Evaluation.md) 的原则：轨迹 + 环境终态，确定性判分优先，同预算比较。区别在于任务往往需要真实或高保真的环境：

| 评测面 | 代表基准 | 看什么 |
| :--- | :--- | :--- |
| 真实桌面 / 系统 | OSWorld（369 项真实桌面任务，覆盖 Ubuntu / Windows / macOS） | 跨应用工作流是否真的改变了文件与系统状态；执行脚本判分 |
| Web 长程操作 | WebArena（电商、论坛、协作开发、内容管理四类站点） | 浏览、登录、多页操作与表单提交的端到端完成度 |
| GUI grounding | ScreenSpot-Pro | 高分辨率专业软件界面上的点击定位准确率 |
| 多模态通用助理 | GAIA | 需要图像/多模态理解、浏览与工具使用的真实问题 |
| 语音与实时 | 自建任务集为主 | 端到端延迟、打断、轮次、ASR 对工具参数的影响、任务成功率 |

公开基准的分数仍是「模型 × 感知管线 × harness × 环境」的组合；例如 OSWorld 的脚本判分依赖初始状态与系统版本，复现时要固定镜像与依赖。

## Product Implementations

| 产品 / 框架 | 多模态能力 | 机制要点 |
| :--- | :--- | :--- |
| [cc-haha](/docs/CS/AI/LLM/Agent/Product/CcHaha/ComputerUse.md) | Computer Use（桌面 GUI） | 工具与参数校验 → 会话授权与安全调度 → 平台运行组件；macOS 用签名 Swift 守护进程，Windows / Linux 用原生 `agent-desktop`；支持截屏、点击、输入与控制桌面应用 |
| [OpenClaw](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Media.md) | 图像 / 视频 / 音乐生成，附件理解，TTS 与实时转写，网页抓取 | 共享 media 底座（ffmpeg 沙箱、media store）；生成走独立 provider 契约与候选 fallback；理解按能力顺序并在 native-vision 时跳过 |
| [AgentScope](/docs/CS/AI/LLM/Agent/Product/AgentScope/VoiceStack.md) | 语音三栈（ASR / TTS / Realtime）+ WebRTC transport | 三套子系统低耦合；`RealtimeAgent` 独立于普通 Agent，状态机处理轮次、打断与重连，细节见 [Realtime](/docs/CS/AI/LLM/Agent/Product/AgentScope/Realtime.md) |
| [Pi](/docs/CS/AI/LLM/Agent/Product/Pi/AuthAndImages.md) | 图像生成 | 独立模型类型与 API 注册表，不复用 chat 的流式事件；鉴权契约 provider 中立 |
| [Claude Code](/docs/CS/AI/LLM/Agent/Product/ClaudeCode/ClaudeCode.md) | 图片输入 | 输入侧把图片与 prompt、附加目录、CLAUDE.md、MCP 工具并列；模型原生消费图像，不额外走 OCR 管线 |
| [Hermes](/docs/CS/AI/LLM/Agent/Product/Hermes/Tools.md) | 视觉、语音、图像/视频生成、computer use | 作为 toolset 挂进核心循环：`vision_analyze`、`computer_use`、`image_gen`、`tts`、`video` 等；能力按 ladder 外移 |

## Design Checklist

1. **先选观测表示**：纯截图、截图+UI 树、OCR、DOM 各有利弊；按目标应用决定，不要假设一个表示通吃。
2. **小步动作 + 每步验证**：动作后重新观测确认生效；失败可重试或换路径，避免长计划在错误状态上硬走。
3. **权限独立于模型**：危险 GUI 操作要审批；GUI 自动化在隔离账户或沙箱中运行；屏幕内容按不可信输入处理。
4. **语音先算延迟预算**：明确首音、轮次与打断的目标；管线式要串行优化，端到端要设计 turn-taking 状态机与断线重连。
5. **工具参数防 ASR 错误**：语音触发的写操作回读确认；关键参数（金额、时间、收件人）二次校验。
6. **媒体处理进沙箱**：转码、下载、生成与第三方 provider 调用设边界与超时；避免任意 URL/任意文件执行。
7. **隐私分级**：截图、录音、视频的留存、脱敏、导出与训练使用分别设门；长期记忆只存必要摘要或引用。
8. **评测看真实终态**：桌面与 Web 任务用环境状态判分；语音测延迟、打断与任务完成率，不只测 WER。
9. **降级路径明确**：模型不支持某模态时走理解 provider 兜底；provider 不可用时如何回退、如何告知用户。

## Links

- [Agent 目录](/docs/CS/AI/LLM/Agent/README.md)
- [Agent](/docs/CS/AI/LLM/Agent/Theory/Agent.md) / [Harness](/docs/CS/AI/LLM/Agent/Theory/Harness.md) / [Permission](/docs/CS/AI/LLM/Agent/Theory/Permission.md)
- [Memory](/docs/CS/AI/LLM/Agent/Theory/Memory.md) / [Security](/docs/CS/AI/LLM/Agent/Theory/Security.md) / [Evaluation](/docs/CS/AI/LLM/Agent/Theory/Evaluation.md)
- [cc-haha ComputerUse](/docs/CS/AI/LLM/Agent/Product/CcHaha/ComputerUse.md) / [OpenClaw Media](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Media.md)
- [AgentScope Realtime](/docs/CS/AI/LLM/Agent/Product/AgentScope/Realtime.md) / [VoiceStack](/docs/CS/AI/LLM/Agent/Product/AgentScope/VoiceStack.md)
- [Pi AuthAndImages](/docs/CS/AI/LLM/Agent/Product/Pi/AuthAndImages.md) / [Hermes Tools](/docs/CS/AI/LLM/Agent/Product/Hermes/Tools.md)

## References

1. [OSWorld: Benchmarking Multimodal Agents for Open-Ended Tasks in Real Computer Environments](https://arxiv.org/abs/2404.07972)
2. [WebArena: A Realistic Web Environment for Building Autonomous Agents](https://arxiv.org/abs/2307.13854)
3. [ScreenSpot-Pro: GUI Grounding for Professional High-Resolution Computer Use](https://arxiv.org/abs/2504.07981)
4. [GAIA: A Benchmark for General AI Assistants](https://arxiv.org/abs/2311.12983)
5. [Moshi: a speech-text foundation model for real-time dialogue](https://arxiv.org/abs/2410.00037)
6. [Building effective agents](https://www.anthropic.com/research/building-effective-agents)