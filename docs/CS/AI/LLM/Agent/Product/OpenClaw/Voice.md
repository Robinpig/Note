> 本文对应三个目录：`src/talk/`（94 个 `.ts`，其中 47 个非测试，实时语音会话）、`src/tts/`（66 / 41，语音合成）、`src/realtime-transcription/`（6 / 5，流式转写通道），以及 `docs/nodes/talk.md`、`docs/tools/tts.md` 两棵官方文档树所描述的运行时形态。阈值以 v2026.12.20（commit `23b5b23`）源码为准。

## Introduction

语音在 OpenClaw 里**不是「一个功能」，而是三条各自独立的链路**：

| 链路 | 方向 | 目录 | 失败后的后果 |
| :--- | :--- | :--- | :--- |
| 听（STT / 转写） | 音频 → 文本 | `src/realtime-transcription/`、客户端原生识别 | 说了没听见：用户会重复说一遍 |
| 想（agent turn） | 文本 → 回复 | 走 [Runtime](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Runtime.md) 与 [ContextEngine](/docs/CS/AI/LLM/Agent/Product/OpenClaw/ContextEngine.md) | 听见了但答错：这是模型问题，不是语音问题 |
| 说（TTS） | 文本 → 音频 | `src/tts/` | 答对了但听不到：最伤体验，且最难排查 |

把这三条链混成一个「语音功能」来设计，就会出现典型故障：**转写延迟被当成模型慢**、**TTS 合成失败被当成回复失败**、**打断失效被当成 VAD 不灵敏**。本页的目的就是把它们拆开讲清。

## Mental Model: Two Ownership Axes

语音形态再多，也只是两条轴上的坐标：

- **轴一：音频连接归谁**——客户端自有（client-owned，如 iOS 的 `webrtc`）还是 Gateway 中继（`gateway-relay`）。前者省一跳延迟、但工具与会话在 Gateway；后者延迟多一跳、但中断与工具调用都在一处。
- **轴二：声音由谁合成**——实时 provider 内部合成（provider-native realtime）还是走 `src/tts/` 的合成路径（`stt-tts` 模式）。两者的话术、音色、字幕行为都不一样。

于是四种组合就是四个产品形态：

| 形态 | 音频连接 | 谁合成 | 典型场景 |
| :--- | :--- | :--- | :--- |
| `stt-tts`（native talk） | 客户端 | `src/tts/` | macOS / iOS / Android 原生连续对话 |
| provider-native realtime | `webrtc`（client-owned）或 `gateway-relay` | 实时 provider | 低延迟对话、Watch 独立通话 |
| `transcription` | `gateway-relay` + `brain: "none"` | 不说话 | 字幕、听写 |
| `managed-room` | Gateway 交接 | 由房间决定 | 对讲与多人房间 |

<div style="text-align: center;">

![](./img/openclaw-voice.svg)

</div>

<p style="text-align: center;">图 1. 语音三条链路与两条所有权轴：左侧「听」的两条通道（客户端原生识别 / Gateway 转写 WebSocket），中间 agent turn 与会话所有权，右侧「说」的 TTS 合成与按渠道分发的输出格式，底部是音频管线的四组预算与打断参数。</p>

## Method Surface: Four `talk.*` Groups

`talk.*` 近 60 个字符串常量，按职责分四组：

1. **配置与目录**：`talk.config` / `talk.catalog` / `talk.providers` / `talk.realtime.providers` —— 告诉客户端「这次能用什么」。`talk.catalog` 报出的分组是否 ready，直接决定 Android 走 relay 还是退回原生识别。
2. **会话控制（Gateway-owned）**：`talk.session.create` / `appendAudio` / `steer` / `cancelOutput` / `submitToolResult` / `acknowledgeMark` / `close`。这套方法是「中继形态」的全部接口面。
3. **客户端自有（client-owned）**：`talk.client.create` / `say` / `steer` / `toolCall` / `transcript` / `close`。`create` 的返回按 `transport` 分成 `webrtc` / `provider-websocket` / `gateway-relay` / `managed-room` 四支，每支带的字段不同（`voiceSessionId` 只在 Gateway 侧存在）。
4. **即时动作**：`talk.speak`（单次朗读，`stt-tts` 与聊天指令都走它）、`talk.ptt.start|stop|once|cancel`（按键说话）、`talk.voice.get|set|change|complete`（音色切换）。

一条容易踩的规则：**`talk.catalog` ready ≠ 鉴权通过**。能力广播只说明「这台 Gateway 支持 relay」，具体账号能不能用仍要在 `talk.session.create` 时按所选账号再校验一次。

## Session Ownership: Who Decides Tool Access

- `brain` 取值决定「这次有没有脑子」：`brain: "none"` 的 `transcription` 会话只有转写、不产生助手语音，用于字幕与听写。
- 会话创建后，**工具结果必须由客户端回填**（`talk.session.submitToolResult` / `talk.client.toolCall`）；不回填，模型侧就会一直等一个永远不来的结果。
- `acknowledgeMark` 是「这段音频已处理」的水位线。没有它，重连后就无法区分「已转写但未确认」与「没转写」，只能重放。
- `close` 是幂等收尾：客户端与 Gateway 两端都要能独立关闭，且关闭后不再产生新的 assistant 音频。

## Four Budgets Along the Audio Pipeline

| 位置 | 常量 | 值 | 为什么是这个数 |
| :--- | :--- | :--- | :--- |
| 中继待发队列 | `REALTIME_VOICE_MAX_PENDING_AUDIO_CHUNKS` | 320 块 | 按 ~20 ms 一块算约 6 秒余量，够扛一次 GC 抖动 |
| 中继待发队列 | `REALTIME_VOICE_MAX_PENDING_AUDIO_BYTES` | 1 MiB | 超限即丢弃，防「网络慢 → 内存涨」 |
| 电话音频重采样 | `TELEPHONY_SAMPLE_RATE` / `RESAMPLE_FILTER_TAPS` / `RESAMPLE_CUTOFF_GUARD` | 8,000 Hz / 31 抽头 / 0.94 | 8 kHz 是 PSTN 的事实标准；31 抽头是质量与 CPU 的折中；0.94 是对 Nyquist 留保护带，防混叠 |
| 转写 WebSocket | `DEFAULT_CONNECT_TIMEOUT_MS` / `DEFAULT_CLOSE_TIMEOUT_MS` / `DEFAULT_MAX_RECONNECT_ATTEMPTS` / `RECONNECT_STABLE_RESET_MS` | 10 s / 5 s / 5 / 30 s | 连接 10 s 是「网络能通」的经验上限；重连 5 次；连接稳定 30 s 后才把重连计数清零 |
| 转写 WebSocket | `DEFAULT_MAX_QUEUED_BYTES` / `REALTIME_TRANSCRIPTION_WS_MAX_BUFFERED_BYTES` | 2 MiB / 1 MiB | 发送缓冲超 1 MiB 直接断开这条 stalled 连接——宁可断，不可无界积压 |
| 转写帧上限 | `REALTIME_TRANSCRIPTION_WS_MAX_PAYLOAD_BYTES` | 16 MiB | 单帧上限，防超大 payload 打爆解析 |

这里有一条贯穿全篇的原则：**音频是有时限的数据，宁可丢，不可积**。所有队列都有上限，且超限动作是「丢 / 断」而不是「等」。

四个最关键的常量，写法都是「两个维度成对」：

```ts
// src/talk/realtime-session-lifecycle.ts
const REALTIME_VOICE_MAX_PENDING_AUDIO_CHUNKS = 320;
const REALTIME_VOICE_MAX_PENDING_AUDIO_BYTES = 1024 * 1024;

// src/talk/activation-name.ts
const REALTIME_VOICE_ACTIVATION_NAME_MAX_WORDS = 2;

// src/realtime-transcription/websocket-session.ts
const REALTIME_TRANSCRIPTION_WS_MAX_BUFFERED_BYTES = 1024 * 1024;

// src/talk/audio-codec.ts
const TELEPHONY_SAMPLE_RATE = 8000;
```

**块数与字节数必须成对存在**：只限块数，一小段高码率音频就能撑爆内存；只限字节数，碎片化的小块又能把队列对象撑爆。两个 1 MiB 撞在一起不是巧合——中继待发队列与转写 WS 缓冲都取 1 MiB，是同一个「一跳网络抖动可承受」的量级判断。

## TTS: Three Orthogonal Configurations

`tts` 配置块看起来字段很多，实际只有三条正交轴：

1. **什么时候说**：`auto` ∈ `off` / `always` / `inbound` / `tagged`。
   - `off`：从不说；`always`：每条回复都说；`inbound`：只在收到语音消息时回语音；`tagged`：只读模型显式打了 `[[tts:...]]` 指令的段落。
   - 与 `mode`（`final` / `all`）配合：`final` 只念最终回复，`all` 连中间段也念。**默认行为是「念最终、且只在被要求时念」**——这是唯一不会淹没用户的组合。
2. **用什么嗓子**：`provider` + `persona` + `personas` + `modelOverrides`。
   - `persona` 是「一个稳定的口播身份」，`fallbackPolicy` 三值：`preserve-persona`（换 provider 也保住音色特征）、`provider-defaults`（用新 provider 默认音色）、`fail`（宁可不说也不换嗓）。
   - `modelOverrides` 控制模型能不能临时改文本或 provider（`allowText` / `allowProvider`），默认应关——否则一条注入即可改掉你的品牌声音。
3. **输出成什么**：`summaryModel` 决定「长回复要不要先摘要再念」。飞书 / Matrix / Telegram / WhatsApp 收**原生语音消息**，其他渠道收**音频附件**，电话与 Talk 收 **PCM / Ulaw 流**。

两个工程细节：

- **代码块处理**：回复以大段 fenced code 为主时，`talk.speak` 会念一句「请看屏幕」，而不是逐字念代码；行内 code 与普通散文照常念。这条规则在 `talk` 侧而不是 `tts` 侧，因为它是「怎么念」而不是「怎么合成」。
- **流式合成**：`tts-streaming.ts` 支持边合成边下发；`tts-synthesis-support.ts` 负责失败回退链。回退链的顺序由 provider 列表决定，**不是按延迟排序**。

## Barge-In and VAD: Five Parameters Decide Conversational Feel

| 参数 | 作用 | 默认取向 |
| :--- | :--- | :--- |
| `talk.interruptOnSpeech` | 用户开口即打断当前朗读 | 开——否则会出现「两个人同时说话」 |
| `talk.realtime.vadThreshold` | 语音活动检测灵敏度 | 偏高，宁可漏判也不误判为说话 |
| `talk.realtime.silenceDurationMs` | 静音多久算「说完了」 | 数百毫秒量级；太短会截断句子 |
| `talk.realtime.prefixPaddingMs` | 保留说话前的音频前缀 | 防「第一个字被切掉」 |
| `talk.silenceTimeoutMs` | 长时间无语音后的兜底 | 会话回收，不是立即断开 |

打断的难点不在检测，而在**取消已经下发的音频**：`talk.session.cancelOutput` 必须能截断客户端缓冲区里未播完的帧，否则「打断了但还在响」。

## Wake Words and the Phone Path

- **唤醒词**：`REALTIME_VOICE_ACTIVATION_NAME_MAX_WORDS = 2`。两词上限不是随意定的——唤醒词越长，误唤醒率越低但召回越差，两词是消费级产品的经验折中。相关实现在 `activation-name.ts`，mac 端的浮层与唤醒在 `docs/platforms/mac/voicewake.md`、`docs/nodes/voicewake.md`。
- **电话（PSTN）**：不在 `src/` 里，而在 `extensions/voice-call`。它复用 TTS 的合成路径与转写的输入路径，但**呼叫控制是独立状态机**（拨号、振铃、DTMF、挂断），不要把电话当成「一种渠道」。

## Corrections

本轮（2026-12-25）按 v2026.12.20 回核：

| 旧口径 | 实际 |
| :--- | :--- |
| `talk` 94 / `tts` 66 / `realtime-transcription` 6「文件」 | 94 / 66 / 6 是**全部 `.ts`**；非测试分别 47 / 41 / 5 |
| 只给阈值，不给源码形态 | 补五个常量的文件归属与写法，并说明「块数 + 字节数」为何必须成对 |
| 标题用 `# Voice（Talk / TTS / 转写）` | 与全树一致，去掉 H1（页面由 `## Introduction` 起） |

## 读这一册要记住的三件事

1. **先分清失败发生在哪条链路**。听不清（转写）、答不对（模型）、听不到（TTS）三种现象对应三套日志与三套参数，混着查一定查不出来。
2. **谁拥有音频连接，决定中断与工具在哪实现**。client-owned 要在客户端做截断与工具回填，`gateway-relay` 则两者都在 Gateway。
3. **所有音频队列的上限都是产品决策**。看到「丢帧 / 断连」先想清楚这是不是有意为之，再去调大。

## Links

- [OpenClaw](/docs/CS/AI/LLM/Agent/Product/OpenClaw/OpenClaw.md) / [Media](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Media.md)（媒体总层与生成契约）
- [Channels](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Channels.md)（语音消息落到哪个渠道） / [Runtime](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Runtime.md)
- [ContextEngine](/docs/CS/AI/LLM/Agent/Product/OpenClaw/ContextEngine.md)（语音 turn 的有界上下文） / [Sessions](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Sessions.md)
- [Observability](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Observability.md) / [Security](/docs/CS/AI/LLM/Agent/Product/OpenClaw/Security.md)

## Source Map

| 文件 | 内容 |
| :--- | :--- |
| `src/talk/realtime-session-lifecycle.ts` | `REALTIME_VOICE_MAX_PENDING_AUDIO_CHUNKS = 320`、`REALTIME_VOICE_MAX_PENDING_AUDIO_BYTES = 1024 * 1024` |
| `src/talk/activation-name.ts` | `REALTIME_VOICE_ACTIVATION_NAME_MAX_WORDS = 2` |
| `src/talk/audio-codec.ts` | `TELEPHONY_SAMPLE_RATE = 8000`、`RESAMPLE_FILTER_TAPS`、`RESAMPLE_CUTOFF_GUARD` |
| `src/talk/provider-types.ts` | transport 四支（`webrtc` / `provider-websocket` / `gateway-relay` / `managed-room`） |
| `src/realtime-transcription/websocket-session.ts` | `REALTIME_TRANSCRIPTION_WS_MAX_BUFFERED_BYTES = 1024 * 1024`、连接 / 关闭 / 重连超时与 `RECONNECT_STABLE_RESET_MS` |
| `src/tts/tts-streaming.ts` / `tts-synthesis-support.ts` | 边合成边下发与失败回退链 |
| `src/talk/`（47 个非测试文件）/ `src/tts/`（41 个非测试文件） | 两条链路的实现主体 |
| `docs/nodes/talk.md` / `docs/tools/tts.md` / `docs/nodes/voicewake.md` | 官方运行时形态说明 |
| `extensions/voice-call` | PSTN 呼叫控制状态机（本地 sparse 未检出 `extensions/`，未实测） |

## References

- [W3C WebRTC 1.0（`RTCPeerConnection` 与音频轨的传输面）](https://www.w3.org/TR/webrtc/)
- [RFC 3550：RTP（实时音频的打包与时间戳）](https://www.rfc-editor.org/rfc/rfc3550)
- [RFC 4733：RTP Payload for DTMF（电话链路的按键事件）](https://www.rfc-editor.org/rfc/rfc4733)
- [Silero VAD（端点检测的开源实现对照）](https://github.com/snakers4/silero-vad)
- [Twilio Programmable Voice（PSTN 呼叫控制与媒体流）](https://www.twilio.com/docs/voice)
- [OpenClaw 官方文档：语音与通话](https://github.com/openclaw/openclaw/tree/v2026.12.20/docs/nodes/talk)
