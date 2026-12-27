## Introduction

> 版本基线：v2026.12.20（commit `23b5b23`）。路径相对 `E:/Projects/openclaw-2026.12.20`。

这一页是 OpenClaw 的**多模态 I/O**：图像 / 视频 / 音乐生成、入站附件理解、语音输出与实时转写、会议机器人、以及网页抓取搜索。它是 [Runtime](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Runtime.md)「四类 tool 来源」里**内置 tools 的实体部分**——那页讲工具如何被调用，这一页讲工具都有哪些、边界在哪。全部遵循「精简 core」原则：vendor 与协议 adapter 都在插件侧，core 只留契约与护栏。

先纠正两处常见猜测：生成与理解**不是干净二分**（生成侧的下载 helper 反而 import 自理解侧的 shared 模块）；agent 侧工具名是 `image_generate` / `video_generate` / `music_generate`（`*_generation` 是 task / catalog kind，不是工具名）。

<div style="text-align: center;">

![](./img/openclaw-media.svg)

</div>

<p style="text-align: center;">图 1. Media 全景：左侧是三层结构与各层目录规模，中间是生成 / 理解两条互不相同的调用路径（capability-provider vs 入站能力回退），右侧是共享底座的四组硬预算与两道 SSRF / offload 护栏，底部是语音与会议的两对 owner。</p>

## Three-Layer Structure

| 层 | 位置 | 规模（全部 `.ts` / 非测试） | 职责 |
| :--- | :--- | :--- | :--- |
| 共享底座 | `src/media/` | 124 / **67** | modality-agnostic：probe / transcode / inline-image / attachment + **ffmpeg 沙箱** + media store；被生成与理解两侧**同时**复用 |
| 生成侧 | `media-generation/`（11 / 7，共享）+ `image-generation/`（15）`video-generation/`（17）`music-generation/`（11） | 54 | 生成 provider registry + 有序候选 fallback / 几何归一；各模态 runtime 与 capability 契约；vendor 在 `extensions/*` |
| 理解侧 | `media-understanding/` | 93 / **45** | 入站附件理解（image→caption、audio→transcript、document→text） |
| 语音 | `tts/`（66）、`realtime-transcription/`（6）、`talk/`（94）、`meeting-bot/`（105 / **69**） | 271 | 输出 TTS、入站实时 STT、唤醒词交互、会议与会者 |
| 网页 | `web-fetch/`（4）、`web-search/`（7）、`link-understanding/`（5） | 16 | 抓取 / 搜索 / 链接富化（前两者只是 provider 选择层，工具本体在 core） |

数字说明一件事：**core 里真正「薄」的只有 provider 选择层（web-fetch 4 个文件、link-understanding 5 个），其余都不是薄封装**——媒体理解 93 个文件、语音 271 个文件，都是实打实的机制。

## Generation Side

一个反直觉事实：**生成不走 LLM 的 `streamText` provider 调用，而是独立的 capability-provider 契约**——`provider.generateImage/Video/Music()` 直接执行，与 [Runtime](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Runtime.md) 的 chat stream loop 是两条路。

- **共享注册**：一个 factory `createMediaProviderRegistry` 建三模态 provider registry；`withImage/Video/MusicGenerationProviders` 包在 acquisition-scoped 生命周期里。fallback 引擎 `runMediaGenerationCandidates` 按序尝试候选（prepare → skip/invoke → 收集 `FallbackAttempt[]` → 抛）；候选来自 `agents.defaults.mediaModels.<modality>` + override + 跨 provider auto fallback。model-ref 直连 `@openclaw/model-catalog-core`。
- **模态契约一致**（`Provider = {id, aliases, defaultModel, models, capabilities, generateX()}`）；video 有三道 pre-I/O guard（mode / reference capability、providerOptions schema、duration cap）。
- **compat provider = core factory 供 extensions 用**：OpenAI 式 `/images/generations` + `/images/edits`、DashScope 式 submit→poll→bounded-download，都从 plugin-sdk 导出；**vendor（OpenAI / Google / fal / 阿里百炼等）是 `extensions/*` 插件**，经 `registerImageGenerationProvider` 一类 API 注册。
- **工具暴露**：`image_generate` / `video_generate` / `music_generate` 注册时经 `resolveOptionalMediaToolFactoryPlan`——**没有配置对应能力模型时 creator 返回 null，工具根本不注册**。任务状态是进程内 Map（不进 SQLite），**输出落文件 media store**（`<configDir>/media` 下按工具分子目录），SQLite 只记引用。

## Understanding Side

理解侧自动按 provider / model 理解入站 turn 的附件（image→caption、audio→transcript、document→text/images），入口 `applyMediaUnderstanding` 按 `CAPABILITY_ORDER=["image","audio","video"]` 经 `pMap` 并发。

门控大脑是 `runCapability`，其中最反直觉的一条：**native-vision skip**——活跃 chat 模型本身支持视觉时**跳过 image 理解**，图直接进模型上下文。**理解是回退而非默认**：只在模型不具备该能力时才发生。audio 有早转写（mention check 先转写再判定），document 抽取是 **plugin-owned**（core 仅 dispatch）。

两种理解模式并存：上述自动入站理解，与模型主动拉的读取工具 `view_image` / `pdf`（复用同一 provider 注册表）。

## Media Foundation

`src/media/` 是共享底座，护栏不是零散 if，而是四组具名常量：

| 组 | 常量 | 值 | 为什么是这个数 |
| :--- | :--- | :--- | :--- |
| ffmpeg 沙箱 | `MEDIA_FFMPEG_MAX_BUFFER_BYTES` | 10 MiB | 单次转码的输出缓冲上限，超了宁可失败也不吃内存 |
| | `MEDIA_FFPROBE_TIMEOUT_MS` | 10 s | 探测只读元数据，超过就是文件有问题 |
| | `MEDIA_FFMPEG_TIMEOUT_MS` | 45 s | 转码必须在上限内完成，否则说明参数不对 |
| | `MEDIA_FFMPEG_MAX_AUDIO_DURATION_SECS` | 20 min | 语音转写只对「一段话」有意义 |
| 远程抓取 | `DEFAULT_MEDIA_TOTAL_TIMEOUT_MS` | 15 min | 大文件整体预算，不是单请求 |
| | `DEFAULT_INPUT_MAX_REDIRECTS` | 3 | 重定向链上限，配合 SSRF 校验 |
| | `DEFAULT_INPUT_TIMEOUT_MS` | 10 s | 单跳输入超时 |
| 图像归一 | `MAX_IMAGE_INPUT_PIXELS` | 25 MP | 可接受的输入像素（超了先缩） |
| | `MAX_IMAGE_DOWNSCALE_SOURCE_PIXELS` | 64 MP | 允许被缩小的源图上限 |
| | `IMAGE_REDUCE_QUALITY_STEPS` | `[85,75,65,55,45,35]` | 逐档降质，不用一次砍到底 |
| | `DEFAULT_INPUT_IMAGE_MAX_BYTES` | 10 MiB | 单图输入上限 |
| 内联 / 卸载 | `MAX_INLINE_MEDIA_BYTES` | **4 MiB** | 网关输入里允许内联的媒体上限 |
| | `ATTACHMENT_OFFLOAD_THRESHOLD_BYTES` | 2 MB | 超过就 offload 成引用，不再随消息走 |
| | `WEBCHAT_LOCAL_MEDIA_MAX_BYTES` | 4 GiB | webchat 本地媒体上限（另一个量级） |

`IMAGE_REDUCE_QUALITY_STEPS` 那六档是「优雅降级」的写法：先 85 质量试，不行再 75，逐级到 35 才放弃——**用户宁可要一张压过的图，也不要一句「图片太大」**。

四组里的代表常量长这样：

```ts
// src/media/ffmpeg-limits.ts
export const MEDIA_FFMPEG_MAX_BUFFER_BYTES = 10 * 1024 * 1024;
export const MEDIA_FFMPEG_TIMEOUT_MS = 45_000;
export const MEDIA_FFPROBE_TIMEOUT_MS = 10_000;

// src/media/attachment-processor.runtime.ts
export const ATTACHMENT_OFFLOAD_THRESHOLD_BYTES = 2_000_000;

// src/media/image-ops.ts
export const IMAGE_REDUCE_QUALITY_STEPS = [85, 75, 65, 55, 45, 35] as const;
```

一个容易看漏的细节：offload 阈值写的是 **`2_000_000`（十进制 2 MB）而不是 `2 * 1024 * 1024`**。同一个文件体系里其余上限几乎都用 `1024 * 1024`（10 MiB 缓冲、4 MiB 内联），唯独这一个用十进制——因为它是「附件多大就该别再随消息走」的产品阈值，对着的是上传体积显示（用户看到的 MB），不是内存分配。

另外要留意 `MAX_INLINE_MEDIA_BYTES` **不在 `src/media/` 里**：它属于 Gateway 的输入校验（网关收请求时判内联），media 侧只管附件如何落盘与 offload。同名概念分居两处，改阈值时要同时想到这两道。

- **claim-check URI**：读侧 hydrate 出不透明的 `media://inbound/<id>`（Gateway offload 写出），**媒体不直接内联进存储**；`ATTACHMENT_OFFLOAD_THRESHOLD_BYTES = 2 MB` 就是这道阀。

边界上，渠道扩展**不得直接 import `src/media`**，只走 plugin-sdk 的 `core.channel.media.*`——与 [Channels](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Channels.md) 的「插件不碰核心机制层」同构。Anthropic inline image block 的归一（10MB 解码上限）由 provider transport host 消费。

## Voice: TTS and Realtime Transcription

语音是 Channels 之外的另一 I/O 模态，输出 / 输入两侧是**对偶的两个 owner**：

- **`src/tts/` 是 reply→audio 的输出 owner**，被 talk / meeting-bot 与渠道 reply 共享。三个入口：`synthesizeSpeech`（公开）、`synthesizeTalkSpeech`（host-only，`assertSecretOwnerAvailable("capability","talk:speech")`）、`textToSpeechTelephony`（telephony target）。auto-mode gate 是 `off|tagged|inbound` 三档；输出落 media store（`tool-speech-synthesis` 子目录）。`[[tts …]]` directive DSL 是**过渡态**，canonical 是结构化 `voiceText/voiceProvider/voiceId`。
- **`realtime-transcription/` 是入站 streaming STT 的 owner**（providers 是 extensions，非本地实现）：会话契约 `{connect, sendAudio, close, isConnected}`，WebSocket 实现带 RetrySupervisor 重连 + 有界 queued audio + generation guard。talk 经 Gateway-owned relay 消费它（g711_ulaw 8kHz），meeting-bot 的实时引擎也走这条。

TTS-supplement 的显示投影挂在 [Gateway](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Gateway.md) 的 chat display projection 上（`mergeTtsSupplementMessages` 把音频块回贴到目标文本消息）。

## Meetings and Talk

**meeting-bot**（`src/meeting-bot/`）让 agent 作为「与会者」进入在线会议，听、说、记：

- **三种模式** `agent | bidi | transcribe`（默认 `agent`）。`transcribe` 只转录不发言；`agent`/`bidi` 为 talkback，且「能不能开口」被做成**显式健康断言**（`isMeetingRealtimeRouteReady`：inCall && !micMuted && 音频输入输出已路由 && 无 manualAction），而非尽力而为。
- **浏览器驱动层**：CDP 驱动真实浏览器入会（`chrome-transport` / `browser-controller`），音频捕获、会话控制 + 动作锁（防并发操作同一浏览器）。
- **语音网关**：`createMeetingVoiceCallGateway` / `joinMeetingViaVoiceCallGateway` / `speakMeetingViaVoiceCallGateway` / `endMeetingVoiceCallGatewayCall` 四件套。
- **转录桥**：`transcripts-bridge.runtime.ts` 每 5s 轮询把字幕桥进 [Observability](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Observability.md) 的 `TranscriptsStore`；store 的捕获生命周期在该页。
- **复用主线**：经 `register(api)` 注册转录源 provider、用多个 `api.registerGatewayMethod` 挂 Gateway RPC——直接复用 [Plugins](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Plugins.md) 的 register 契约，不另立运行时。

**talk**（`src/talk/`）是唤醒词 / 语音转录 / 语音确认的实时交互层：激活名最多 2 词（`REALTIME_VOICE_ACTIVATION_NAME_MAX_WORDS`）；语音转录有有界待处理队列（防无界堆积）；语音 turn 保留**有界近期上下文**（`DEFAULT_REALTIME_VOICE_TURN_CONTEXT_LIMIT = 32`）——与 [Runtime](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Runtime.md) 的 token 预算同思路，但独立且小得多（语音 turn 短、实时性优先）。

## Web I/O

网页侧有两条内置 tool 与一个非工具富化环节，边界先分清：**`src/web-*` 是 provider 选择 / 执行层，不是工具本体**——工具是 `web_fetch` / `web_search`。

- **`web_fetch`**：**默认引擎在 tool 内**（core 直取 + Readability），`src/web-fetch/` 只负责 provider fallback 选择。执行流：cache → SSRF-guarded fetch → 内容整形（cf-markdown 直通 / HTML 经 `extractReadableContent` → provider fallback → 基本 HTML / JSON pretty）→ **untrusted 包裹** + 有界截断 + 私域内容 temp spill。两个「唯一」：readability 的唯一 registrant 是 `extensions/web-readability`，唯一 fetch provider 是 `extensions/firecrawl`。
- **`web_search`**：候选序 explicit → metadata → configured/auto，且**额外 consult provider auth profile**——用 codex / xai 时无需单独配 web key。provider（brave / perplexity / duckduckgo / exa / tavily 等）都是 extension 插件，经 manifest 的 `webSearchProviders` capability 注册。一个易冲突点：host `web_search` 与 provider-hosted `web_search` 服务工具不能撞车，靠 `allowedHostedToolTypes` 过滤。
- **`link-understanding` 不是 tool**，是入站消息的**链接富化**：先去 markdown-link span、用 `isBlockedHostnameOrIp` 预筛、默认 cap 3 条，然后严格 SSRF fetch + CLI processors，结果写进入站上下文；时机是媒体理解之后、agent dispatch 之前。

**SSRF 只有一个 owner**：`src/infra/net/ssrf.ts`（`SsrFBlockedError` / `isBlockedHostnameOrIp` / `createPinnedDispatcher`）加 guard `fetch-guard.ts`（三档 strict / trusted_env_proxy / trusted_explicit_proxy），web tool 与 link-understanding 共用。一处事实修正：文档里写的 `src/browser/src/infra/net/ssrf.ts` **不存在**——browser 插件只留一个 re-export shim，core owner 就是 `src/infra/net/ssrf.ts`。guard 还会在 debug 开关打开时 lazy-import [Observability](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Observability.md) 的 proxy-capture 做抓取。

## Corrections

本轮（2026-12-25）按 v2026.12.20 回核：

| 旧口径 | 实际 |
| :--- | :--- |
| `MEDIA_MAX_BYTES = 5MB` | **该常量在 `src/` 中不存在**；实际是 `MAX_INLINE_MEDIA_BYTES = 4 MiB`（Gateway 输入校验）与 `ATTACHMENT_OFFLOAD_THRESHOLD_BYTES = 2_000_000`（offload 阈值），另有 `WEBCHAT_LOCAL_MEDIA_MAX_BYTES = 4 GiB`（webchat 本地） |
| 底座只有 ffmpeg 沙箱两道护栏 | 实为四组：ffmpeg 沙箱（4 个常量）、远程抓取（3 个）、图像归一（4 个，含六档降质）、内联 / 卸载（3 个） |
| 生成侧「共享 + 三模态」一笔带过 | 逐目录可数：media-generation 7（非测试）+ image 15 + video 17 + music 11，合计 54（全 `.ts`） |
| 三层结构表的规模列只有一个数字 | 那是**全部 `.ts`**；非测试分别是 `media` 67、`media-understanding` 45、`meeting-bot` 69、`media-generation` 7 |
| 四组预算只给数值 | 补代表常量的文件归属（`ffmpeg-limits.ts` / `attachment-processor.runtime.ts` / `image-ops.ts`），并指出 offload 阈值用 `2_000_000` 十进制 |
| 无代码块 | 补三段真实声明与六档降质常量 |

## 读这一册要记住的三件事

1. **生成不走 `streamText`。** `provider.generateImage/Video/Music()` 是独立的 capability-provider 契约，与 chat stream loop 是两条路；没配对应能力模型时工具**根本不注册**。
2. **理解是回退而非默认。** `runCapability` 的 native-vision skip 让支持视觉的模型直接吃图，只有模型不具备该能力时才发生 caption 化。
3. **十进制的那个数是有意的。** `ATTACHMENT_OFFLOAD_THRESHOLD_BYTES = 2_000_000` 对齐用户看到的 MB，其余 `1024 * 1024` 对齐内存分配——同一个文件里两种进制不能互相「修正」。

## Links

- [OpenClaw](/docs/CS/AI/LLM/Agent/Product/OpenClaw/OpenClaw.md)
- [Runtime](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Runtime.md) / [Plugins](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Plugins.md)
- [Channels](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Channels.md) / [Gateway](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Gateway.md)
- [Observability](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Observability.md) / [Security](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Security.md)
- [MCP](/docs/CS/AI/LLM/Protocol/MCP.md)

## Source Map

| 文件 | 内容 |
| :--- | :--- |
| `src/media/ffmpeg-limits.ts` | `MEDIA_FFMPEG_MAX_BUFFER_BYTES = 10 * 1024 * 1024`、`MEDIA_FFMPEG_TIMEOUT_MS = 45_000`、`MEDIA_FFPROBE_TIMEOUT_MS = 10_000`、`MEDIA_FFMPEG_MAX_AUDIO_DURATION_SECS` |
| `src/media/attachment-processor.runtime.ts` | `ATTACHMENT_OFFLOAD_THRESHOLD_BYTES = 2_000_000` 与 claim-check URI 的写出侧 |
| `src/media/image-ops.ts` | `IMAGE_REDUCE_QUALITY_STEPS = [85, 75, 65, 55, 45, 35] as const`、`MAX_IMAGE_INPUT_PIXELS`、`MAX_IMAGE_DOWNSCALE_SOURCE_PIXELS` |
| `src/media-understanding/`（45 个非测试文件） | `applyMediaUnderstanding`、`CAPABILITY_ORDER`、`runCapability` 的 native-vision skip |
| `src/meeting-bot/`（69 个非测试文件） | 三模式 `agent \| bidi \| transcribe`、`isMeetingRealtimeRouteReady`、`transcripts-bridge.runtime.ts` 的 5s 轮询 |
| `src/infra/net/ssrf.ts` / `fetch-guard.ts` | `SsrFBlockedError`、`isBlockedHostnameOrIp`、`createPinnedDispatcher` 与三档 guard |
| `extensions/web-readability` / `extensions/firecrawl` | readability 与 fetch provider 的唯一 registrant（本地 sparse 未检出 `extensions/`，未实测） |

## References

- [FFmpeg 文档（`ffmpeg` 的输入输出与转码参数）](https://ffmpeg.org/ffmpeg.html)
- [ffprobe 文档（媒体探测的 JSON 输出面）](https://ffmpeg.org/ffprobe.html)
- [OWASP：Server-Side Request Forgery（抓取前的 URL 校验目标）](https://owasp.org/www-community/attacks/Server_Side_Request_Forgery)
- [Mozilla Readability（正文抽取的上游实现）](https://github.com/mozilla/readability)
- [OpenClaw 官方文档：多媒体与附件](https://github.com/openclaw/openclaw/tree/v2026.12.20/docs/media)
