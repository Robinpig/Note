## Introduction

本册只讲一件事：**`AgentState.context` 涨满时如何收敛，且不丢历史**。压缩是记忆子系统里唯一会"删现态"的动作，因此它的每一步都必须有保险丝——先抽记忆、先存全量、再蒸馏摘要、最后整体替换。

前置事实只有一条：短期上下文是唯一真源（见 [记忆总览](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Memory.md)）。压缩做的不是"把消息搬到别处"，而是**在把前缀移出 context 之前，先把它的两个副本（日账、归档）写出去**；理解这一点，时序上的所有怪设计都会变得自然。

阅读顺序：先看动机，再看窗口公式与四道裁剪机制，然后看 `summarizePrefix` 的真实 LLM 调用与 `applyToContext` 的整体替换，最后看 v2.0.5 补的推理期溢出恢复与摘要提示词。

## Compaction: 当 context 涨满时如何收敛

### Why Compaction（动机先行）

context 一旦接近窗口上限，继续追加就会截断或超预算。但被裁掉的往往是**用户偏好、关键决策、文件改动**这些高价值信息。压缩要解决的是一个看似矛盾的需求：**既要让窗口重新可用（裁剪），又不能真把信息弄丢（保留）**。AgentScope 的解法是一个三段式时序——

> **先抽记忆（flush）→ 先存全量（offload）→ 再蒸馏摘要（summarize）→ 最后替换 context（applyToContext）**

这套时序是整个压缩设计的灵魂，后面所有算法都是它的注脚。

### Dynamic Compaction Window: Trigger & Keep Resolution

压缩窗口如何"自适应模型"而非写死阈值？`CompactionMiddleware` 在每次 `onReasoning` 之前调用 `resolveEffectiveConfig()`，把 `CompactionConfig` 的"动态占位符"（`triggerTokens = 0`、`keepTokens = -1`）替换成基于模型上下文窗口的实值。

**默认配置（`CompactionConfig.Builder` 初始值）**

| 字段 | 默认值 | 语义 |
|------|--------|------|
| `triggerMessages` | 50 | 对话（非 SYSTEM）消息数达此即触发（0 = 关闭） |
| `triggerTokens` | 0 | 0 = 动态模式：用 `窗口 - reserved` |
| `reserved` | 20_000 | 留给 summary 提示词 + 输出的 token 预算（仅动态模式用） |
| `keepTokens` | -1 | -1 = 动态；0 = 用 `keepMessages`；>0 = 静态预算 |
| `keepTokensMin` | 2_000 | 动态 keep 下限 |
| `keepTokensMax` | 8_000 | 动态 keep 上限 |
| `keepTokensRatio` | 0.25 | 动态 keep 比例 |
| `keepMessages` | 20 | `keepTokens == 0` 时保留末 N 条 |

**解析公式（`resolveEffectiveConfig`）**

- 触发标记 `needsDynamic = (triggerTokens == 0) || (keepTokens == -1)`；默认两者都命中 → 必走动态。
- `effectiveTrigger`：
  - `triggerTokens == 0` 且模型报窗口（`contextWindow > 0`）：`effectiveTrigger = contextWindow - reserved`；若结果 `≤ 0`（reserved 超过窗口），clamp 到 `max(1, contextWindow / 2)` 并告警（否则会每次调用都触发、抖动）；
  - 模型不报窗口：`effectiveTrigger = FALLBACK_TRIGGER_TOKENS = 160_000`；
  - 否则（显式静态）`effectiveTrigger = triggerTokens`。
- `effectiveKeep`（仅当 `keepTokens == -1`）：
  - 模型报窗口：`usable = contextWindow - reserved`；`effectiveKeep = min(keepTokensMax, max(keepTokensMin, (int)(usable * keepTokensRatio)))`；
  - 模型不报窗口：`effectiveKeep = 0`（**退化为 `keepMessages` 模式**）。
- 最后 `config.withEffective(effectiveTrigger, effectiveKeep)`：返回一份**防御性副本**，仅替换 `triggerTokens`/`keepTokens` 两个字段，其余（summaryPrompt、prune、truncateArgs 等）完全沿用——动态解析不影响任何非窗口相关配置。

**消费侧（`ConversationCompactor.compactIfNeeded`）的两条触发路与两种保留模式**

- `shouldCompact` 是**两路 OR**，不是只有 token：
  - `triggerMessages > 0 && messages.size() >= 50` → 默认 50 条消息**必然**触发，与 token 估算无关；
  - `triggerTokens > 0 && totalTokens >= effectiveTrigger` → 动态 token 阈值。
- `determineCutoffIndex` 按 `keepTokens` 分派：
  - 动态解析后 `effectiveKeep ≥ keepTokensMin(2000) > 0` → **永远走 `findTokenBasedCutoff`**（token 预算二分）；
  - 静态 `keepTokens == 0`（含模型不报窗口的 fallback）→ `findMessageBasedCutoff`（保留末 `keepMessages = 20` 条）。

**关键校准与数值**

- **默认实为"token 保留模式"**：尽管 `keepTokens` 默认 `-1`，解析后恒 ≥2000，所以默认路径走 token 预算二分，而非 message 计数保留——`keepTokens == 0 退化 message` 仅对应显式静态或 fallback 场景。
- **动态 keep 在大模型上其实是"恒定 8k"**：`keepTokensMax = 8000` 锁顶，而 `usable * 0.25` 在窗口 ≥ ~52k 时就已超过 8000；因此常见大模型（窗口 ≥128k）的 keep 全部被夹到 8000，比例 `0.25` 只在小窗口（如 32k：`usable = 12k → 3k`）才生效。
- **fallback 不对称**：模型不报窗口时，trigger 仍用 160k fallback，但 keep 退化为 0（→ 末 20 条 message）——即"无法动态算 keep 预算"。
- **reserved 是 summary 自留地**：触发阈值与 keep 预算都从 `contextWindow - reserved` 切出，保证 `keep 尾 + 新摘要 + 即将生成的回复` 不挤占 summary 提示词 / 输出空间。

> 下面是可交互的动态窗口计算器（基于 v2.0.4 真实公式，已核对 `CompactionMiddleware.resolveEffectiveConfig` 与 `CompactionConfig`）。拖动窗口滑块或点预设，观察触发阈值、保留预算、保留占比与是否触发如何随模型上下文窗口变化。若你的阅读器未启用脚本，下方静态表提供相同数值。

<div class="cw-root">
<style>
.cw-root{--bg:#ffffff;--bg2:#f6f7f9;--fg:#1a1a1a;--fg2:#52525b;--bd:#e4e4e7;--red50:#fcebeb;--green50:#eaf3de;--green:#3b6d11;--blue:#185fa5;font-family:system-ui,-apple-system,sans-serif;color:var(--fg);}
@media (prefers-color-scheme: dark){.cw-root{--bg:#1e1e1e;--bg2:#27272a;--fg:#e4e4e7;--fg2:#a1a1aa;--bd:#3f3f46;--red50:#3a1f1f;--green50:#1f2f12;--green:#97c459;--blue:#85b7eb;}}
.cw-card{background:var(--bg2);border-radius:8px;padding:12px 14px;display:flex;flex-direction:column;gap:4px;}
.cw-card span{font-size:12px;color:var(--fg2);}
.cw-card b{font-size:22px;font-weight:500;color:var(--fg);}
.cw-preset{cursor:pointer;font-size:12px;padding:5px 10px;border-radius:8px;border:.5px solid var(--bd);background:var(--bg);color:var(--fg);}
.cw-preset:hover{border-color:var(--blue);}
.cw-lookup{width:100%;border-collapse:collapse;font-size:12px;margin-top:6px;}
.cw-lookup th,.cw-lookup td{border-bottom:.5px solid var(--bd);padding:6px 8px;text-align:left;color:var(--fg);}
.cw-lookup tbody tr{cursor:pointer;}
.cw-lookup tbody tr:hover{background:var(--bg2);}
.cw-lookup td:first-child{color:var(--fg2);}
</style>
<div style="display:flex;flex-wrap:wrap;gap:16px;align-items:flex-end;margin-bottom:14px;">
  <label style="display:flex;flex-direction:column;gap:6px;font-size:13px;color:var(--fg);min-width:240px;flex:1;">
    模型上下文窗口 W
    <input id="cw-win" type="range" min="4096" max="524288" step="1024" value="128000" style="width:100%">
    <span style="font-size:12px;color:var(--fg2);">当前：<b id="cw-winOut">128k</b> tokens</span>
  </label>
  <label style="display:flex;flex-direction:column;gap:6px;font-size:13px;color:var(--fg);min-width:150px;flex:1;">
    当前消息数
    <input id="cw-msg" type="range" min="1" max="120" step="1" value="60" style="width:100%">
    <span style="font-size:12px;color:var(--fg2);">当前：<b id="cw-msgOut">60</b> 条</span>
  </label>
  <label style="display:flex;flex-direction:column;gap:6px;font-size:13px;color:var(--fg);min-width:200px;flex:1;">
    当前累计 token
    <input id="cw-tok" type="range" min="0" max="128000" step="1024" value="128000" style="width:100%">
    <span style="font-size:12px;color:var(--fg2);">当前：<b id="cw-tokOut">128,000</b></span>
  </label>
</div>
<div style="display:flex;flex-wrap:wrap;gap:10px;margin-bottom:14px;">
  <button data-w="8192" class="cw-preset">8k</button>
  <button data-w="32000" class="cw-preset">32k</button>
  <button data-w="64000" class="cw-preset">64k</button>
  <button data-w="128000" class="cw-preset">128k</button>
  <button data-w="200000" class="cw-preset">200k</button>
  <button data-w="0" class="cw-preset">不报窗口</button>
</div>
<div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(150px,1fr));gap:12px;margin-bottom:16px;">
  <div class="cw-card"><span>有效触发阈值 T</span><b id="cw-trigger">108,000</b></div>
  <div class="cw-card"><span>有效保留预算</span><b id="cw-keep">8,000</b></div>
  <div class="cw-card"><span>保留占窗口比</span><b id="cw-ratio">6%</b></div>
  <div class="cw-card"><span>是否触发压缩</span><b id="cw-fire">—</b></div>
</div>
<div id="cw-bar" style="margin-bottom:12px;"></div>
<div style="display:flex;flex-wrap:wrap;gap:16px;font-size:12px;color:var(--fg2);margin-bottom:8px;">
  <span style="display:flex;align-items:center;gap:5px;"><span style="width:11px;height:11px;border-radius:2px;background:var(--red50);border:.5px solid var(--bd);"></span>压缩丢弃区（前缀被摘要后丢弃，原始由 offload 救回 JSONL）</span>
  <span style="display:flex;align-items:center;gap:5px;"><span style="width:11px;height:11px;border-radius:2px;background:var(--green50);border:.5px solid var(--bd);"></span>原样保留尾部（keep 预算 token / 末 20 条）</span>
  <span style="display:flex;align-items:center;gap:5px;"><span style="width:11px;height:11px;border-radius:2px;background:var(--blue);"></span>压缩触发门槛 T（累计 token 跨过即触发）</span>
</div>
<table class="cw-lookup">
  <thead><tr><th>窗口 W</th><th>effectiveTrigger</th><th>effectiveKeep</th><th>模式</th></tr></thead>
  <tbody id="cw-rows"></tbody>
</table>
<script>
(function(){
  var R={reserved:20000,min:2000,max:8000,ratio:0.25,fb:160000,tm:50,km:20};
  var fmt=function(n){return n.toLocaleString('en-US');};
  var pretty=function(w){ if(w===0) return '不报窗口'; if(w%1000===0) return (w/1000)+'k'; return w.toLocaleString(); };
  var $=function(id){return document.getElementById(id);};
  var win=$('cw-win'),msg=$('cw-msg'),tok=$('cw-tok');
  function compute(w){
    if(w===0) return {mode:'message',trigger:R.fb,keep:0,clamp:false};
    var rawT=w-R.reserved;
    var trigger= rawT<=0? Math.max(1,Math.floor(w/2)):rawT;
    var clamp= rawT<=0;
    var usable=w-R.reserved;
    var keep=Math.min(R.max,Math.max(R.min,Math.floor(usable*R.ratio)));
    return {mode:'token',trigger:trigger,keep:keep,clamp:clamp};
  }
  function draw(){
    var w=+win.value, m=+msg.value, t=+tok.value;
    var c=compute(w);
    $('cw-winOut').textContent=pretty(w);
    $('cw-msgOut').textContent=m;
    $('cw-tokOut').textContent=fmt(t);
    $('cw-trigger').textContent=fmt(c.trigger)+(c.clamp?' (clamp)':'');
    $('cw-keep').textContent= c.mode==='message'? '0 (末'+R.km+'条)': fmt(c.keep)+(c.keep>=R.max?' (锁顶)':'');
    var ratio= w>0? Math.round(c.keep/w*100):null;
    $('cw-ratio').textContent= c.mode==='message'?'— (按条数)': ratio+'%';
    var byMsg=m>=R.tm, byTok=t>=c.trigger, yes=byMsg||byTok;
    $('cw-fire').textContent= yes? (byMsg?'是 · 消息路(≥50)':(byTok?'是 · token 路(≥T)':'是')) : '否';
    var x0=36,x1=652,y=44,h=36;
    var s='';
    if(w>0){
      var xt=x0+(c.trigger/w)*(x1-x0);
      var xk=x0+((w-c.keep)/w)*(x1-x0);
      s+='<rect x="'+x0+'" y="'+y+'" width="'+(xk-x0)+'" height="'+h+'" fill="var(--red50)" stroke="var(--bd)"/>';
      s+='<rect x="'+xk+'" y="'+y+'" width="'+(x1-xk)+'" height="'+h+'" fill="var(--green50)" stroke="var(--bd)"/>';
      s+='<line x1="'+xt+'" y1="'+(y-8)+'" x2="'+xt+'" y2="'+(y+h+8)+'" stroke="var(--blue)" stroke-width="1.5" stroke-dasharray="4 3"/>';
      s+='<text x="'+(x0+(Math.min(xk,x1))/2)+'" y="'+(y+h/2+4)+'" font-size="11" fill="var(--fg2)" text-anchor="middle">前缀·压缩</text>';
      s+='<text x="'+((xk+x1)/2)+'" y="'+(y+h/2+4)+'" font-size="11" fill="var(--green)" text-anchor="middle">保留</text>';
      s+='<text x="'+xt+'" y="'+(y-12)+'" font-size="10.5" fill="var(--blue)" text-anchor="middle">T='+fmt(c.trigger)+(c.clamp?' (clamp)':'')+'</text>';
    } else {
      var xk2=x0+(x1-x0)*0.8;
      s+='<rect x="'+x0+'" y="'+y+'" width="'+(xk2-x0)+'" height="'+h+'" fill="var(--red50)" stroke="var(--bd)"/>';
      s+='<rect x="'+xk2+'" y="'+y+'" width="'+(x1-xk2)+'" height="'+h+'" fill="var(--green50)" stroke="var(--bd)"/>';
      s+='<text x="'+((x0+xk2)/2)+'" y="'+(y+h/2+4)+'" font-size="11" fill="var(--fg2)" text-anchor="middle">压缩丢弃 (无 token 标尺)</text>';
      s+='<text x="'+((xk2+x1)/2)+'" y="'+(y+h/2+4)+'" font-size="11" fill="var(--green)" text-anchor="middle">末 '+R.km+' 条</text>';
    }
    $('cw-bar').innerHTML='<svg viewBox="0 0 680 108" width="100%" role="img" aria-label="Dynamic compaction window bar"><title>动态压缩窗口条带</title><desc>横向表示上下文窗口，左红为被压缩前缀，右绿为原样保留尾部，蓝色虚线为触发门槛 T。</desc>'+s+'</svg>';
  }
  function syncTokMax(){
    tok.max = win.value==='0'? 200000 : win.value;
    if(+tok.value>+tok.max) tok.value=tok.max;
  }
  win.addEventListener('input',function(){ syncTokMax(); draw(); });
  msg.addEventListener('input',draw);
  tok.addEventListener('input',draw);
  var presets=document.querySelectorAll('.cw-preset');
  for(var i=0;i<presets.length;i++){ presets[i].addEventListener('click',function(){ win.value=this.dataset.w; syncTokMax(); tok.value=tok.max; draw(); }); }
  var rows=$('cw-rows');
  var data=[[8192,'8k'],[32000,'32k'],[64000,'64k'],[128000,'128k'],[200000,'200k'],[0,'不报窗口']];
  for(var j=0;j<data.length;j++){
    (function(w,lbl){
      var c=compute(w);
      var tr=document.createElement('tr');
      tr.innerHTML='<td>'+lbl+'</td><td>'+fmt(c.trigger)+(c.clamp?' (clamp)':'')+'</td><td>'+(c.mode==='message'?'0 (末'+R.km+'条)':fmt(c.keep)+(c.keep>=R.max?' (锁顶)':''))+'</td><td>'+c.mode+'</td>';
      tr.addEventListener('click',function(){ win.value=w; syncTokMax(); tok.value=tok.max; draw(); });
      rows.appendChild(tr);
    })(data[j][0],data[j][1]);
  }
  syncTokMax(); draw();
})();
</script>
</div>

| 模型上下文窗口 | effectiveTrigger（窗口 − 20k） | effectiveKeep（夹到 [2k, 8k]） |
|----------------|-------------------------------|--------------------------------|
| 200k | 180_000 | 8_000（锁顶） |
| 128k | 108_000 | 8_000（锁顶） |
| 32k | 12_000 | 3_000（比例生效） |
| 未报窗口 | 160_000（fallback） | 0 → 末 20 条 message |

### ConversationCompactor: Cutoff & Pruning Mechanics

`compactIfNeeded` 的算法骨架在概念六步之外，还有两段非 LLM 预处理和一套精确的 cutoff/pruning 机制——这是压缩"不破坏工具调用对、不爆上下文"的实现原理。

**Token 估算（`TokenCounterUtil`）**：所有 trigger / keep 预算都基于**字符近似**而非真实分词——常数 `CHARS_PER_TOKEN = 2.5`（≈1 token/2.5 字符，对中英文混合保守）、每条消息 `MESSAGE_OVERHEAD = 5`、每个 `ToolUseBlock` +10、每个 `ToolResultBlock` +8；文本按 `ceil(len/2.5)` 估算。因此触发/保留阈值都是**估算值**，并非模型的精确 token 数。

**Cutoff 二分（token 模式，`findTokenBasedCutoff`）**：在 `[0, n)` 上二分找"最早使后缀 token 数 ≤ `keepTokens` 的下标"——`left/right` 夹逼，循环上限 `32 - clz(n) + 1` 次；`keepTokens > 0` 走 token 预算，`keepTokens == 0` 退化 `findMessageBasedCutoff`（保留末 `keepMessages` 条）；末尾 `Math.min(candidate, n - 1)` 保证**至少留 1 条**。

**安全截断（`findSafeCutoffPoint`）**：若 `cutoff` 落在 `TOOL` 消息上，向前收集连续 TOOL 的 `tool_call_id`，再**向后回溯**找发出这些调用的 `ASSISTANT` 消息，把 cutoff 移到该 ASSISTANT 之前——**绝不拆散 ASSISTANT↔TOOL 对**。找不到对应 ASSISTANT 时，直接跳过所有 TOOL 消息。

**工具结果裁剪（`pruneToolResults`，默认启用）**：从后向前遍历 TOOL 消息，先累计保护最近 `protectTokens(40k)` 的工具输出；更老的、且单条输出 > `maxOutputChars(2000)` 的工具结果，换成 **head+tail 预览**（`buildPrunePreview`：前 `maxChars/2` + 后 `maxChars/2`，中间标 `(N chars pruned)`）；仅当"可剪总量 > `minimumTokens(20k)`"才执行（否则原样返回）。`read_file`/`memory_search`/`memory_get`/`session_search` 在 `excludedTools` 里，永不被剪。

**参数截断（`truncateArgs`，默认 `null` = 禁用）**：启用时触发 25 消息 / 40k token，保留最近 20 条，把 keep 窗口之前 `ASSISTANT` 消息里 > `maxArgLength(2000)` 字符的 `ToolUseBlock` 字符串参数**截成前 20 字符 + `...(argument truncated)`**（非 LLM、纯字符串 clip）。

> 这三道机制（token 估算 → 二分 cutoff → 安全截断 → 工具结果/参数裁剪）让压缩在"不丢工具调用语义"的前提下，把旧上下文压到 keep 预算内；再叠加 LLM summary 与 offload，形成"压缩前先抽记忆、先存全量"的时序。注意 `pruneToolResults` / `truncateArgs` 都返回**新消息对象**（不可变改造），而非原地修改 `AgentState.context`。

### Summarization: summarizePrefix Real LLM Call

`ConversationCompactor.summarizePrefix` 是压缩里唯一的 LLM 摘要调用。它与 flush / consolidation 两处不同——**没有 SYSTEM 消息，整段提示词塞进一条 USER 消息**，且走 `model.stream(...)` 流式聚合。

**调用骨架**

1. **空前缀短路**：`prefix.isEmpty()` → 直接 `Mono.just("No previous conversation history.")`，跳过 LLM。
2. **消息渲染**：`formatMessagesForSummary(prefix)` 先过滤 `SYSTEM`（SYSTEM 不进摘要），逐条 `renderMessageForSummary` 后用 `\n\n` 拼接：
   - 角色标签映射 `USER→Human` / `ASSISTANT→AI` / `TOOL→Tool`；
   - `TextBlock`：`strip()` 后原样；
   - `ToolUseBlock`：渲染为 `[tool_call: <name>]`——**只留工具名、丢弃参数**；
   - `ToolResultBlock`：渲染为 `[tool_result: <name>] ` + 文本；文本取自 `getOutput()` 里的 `TextBlock`，**超 500 字符截断为前 500 + "..."**。
3. **prompt 拼装**：`config.getSummaryPrompt().replace("{messages}", formatted)`——填入上轮收录的四级骨架（`SESSION INTENT / SUMMARY / ARTIFACTS / NEXT STEPS`）的 `{messages}` 占位符。
4. **真实 LLM 调用**：
   ```java
   model.stream(summarizationInput, null, null)   // 单条 USER 消息，无 system、无 options/rc
       .reduce(new StringBuilder(), (sb, resp) -> {
           for (ContentBlock b : resp.getContent())
               if (b instanceof TextBlock tb && tb.getText() != null) sb.append(tb.getText());
           return sb;
       })
       .map(StringBuilder::toString).map(String::strip)
       .filter(s -> !s.isBlank())
       .defaultIfEmpty("(Summary unavailable)")
       .onErrorResume(e -> {
           if (containsInterruptedException(e)) return Mono.error(e);   // 取消须传播
           return Mono.just("(Summarization failed: " + e.getMessage() + ")");
       });
   ```
   - 用 **`.stream()` 流式接口**（非 `chat`），第二/三参 `StreamOptions` / `RuntimeContext` 均传 `null`；
   - **`reduce` 流式聚合**：逐 chunk 把 `TextBlock` 文本追加进 `StringBuilder`，末尾 `strip`；
   - 聚合为空 → `defaultIfEmpty("(Summary unavailable)")`；非中断异常 → 返回带错误信息的降级串（摘要失败不阻断推理）。

**历史摘要滚动累积（关键实现原理）**

`compactIfNeeded` 里 `summaryInput = messages.subList(0, cutoff)`，而 `messages` 是运行时 `context`（去掉 SYSTEM）。因为上一轮 `applyToContext` 把 `summaryMsg`（`name = SUMMARY_MSG_NAME`）加回了 `context`，**本轮被压缩的前缀里天然包含上一轮的 summary 消息** → `summarizePrefix` 把这些旧摘要和本轮新增原始消息一起再喂给 LLM → **摘要增量累积、不丢历史，无需单独的"历史摘要存储"**。

但同一次调用内要区分两条消费路径：
- `summaryInput`（含旧 summary）喂给 `summarizePrefix` 做滚动汇总；
- `flushInput = filterSummaryMessages(summaryInput)` 喂给 `MemoryFlushManager`——`filterSummaryMessages` 用 `name == SUMMARY_MSG_NAME` 把旧摘要剔除，**避免把"摘要"当成"原始对话"重复抽取进长期记忆**。

**summary 消息构造与文件引用注入（`buildSummaryMessage`）**

- offload 成功（`filePath != null`）：正文把 offload 的 JSONL 路径**直接写进 summary 消息正文**，让模型"如需细节可回溯全量"；这是 offload 与 summary 的衔接点。
- offload 失败 / 关闭（`filePath == null`）：降级为简单串。
- 角色 `USER`、`name = SUMMARY_MSG_NAME`（供 hooks 识别），`id = buildSummaryMessageId(content)`。

**内容寻址 ID（`buildSummaryMessageId`）**：`UUID.nameUUIDFromBytes(content.getBytes(UTF_8))` → `"SUMMARY_MSG_NAME:" + uuid`。**相同摘要内容 → 相同 ID**，使"重复会话 offload / 重放"幂等——上下文里若已存在同内容 summary，ID 碰撞避免重复累加。

### Compaction Persistence: Offload Before Compact & In-Memory applyToContext

上一节讲清了 `summarizePrefix` 的 LLM 调用。但"压缩结果如何落盘、内存 context 如何回写"由 `ConversationCompactor.compactIfNeeded` 编排、`CompactionMiddleware.applyToContext` 收尾。两个关键事实：**offload 落的是被压缩掉的原始前缀、不是压缩结果；`applyToContext` 对 context 是整体替换、不是合并**。

**`compactIfNeeded` 四步编排**

![压缩四步时序](img/memory-compact-sequence.svg)

图读法：四个动作的顺序是硬约束——`flush`（抽记忆）与 `offload`（存全量）都排在 `applyToContext`（context 整体替换）**之前**。因为它们在 prefix 还是「现态真源」时把它派生出去；一旦先替换，抽取 LLM 看不到原文、全量原文也无从救回。底部三条持久化线互不重叠：offload 写被压掉的 prefix，transcript 写压缩后的 `[summary]+tail`，两者合起来才是全量历史；`AgentStateStore` 则是物理隔离的另一条线。

```
Step 1 flushStep  : MemoryFlushManager.flushMemories(rc, flushInput)
                    flushInput = filterSummaryMessages(summaryInput)   ← 剔旧摘要，只抽新增原始消息进日账
Step 2 (guard)    : onErrorResume → 抽记忆失败不阻断压缩
Step 3 offloadStep: if config.isOffloadBeforeCompact()  (默认 true)
                      flushManager.offloadMessages(rc, messages, agentId, sessionId)  ← messages = 完整 prefix（将被丢弃者）
                      path = resolveOffloadPath(...)                                  ← 工作区相对路径
                    else ""
                    offload 失败 → 降级 ""（summary 不带文件引用），压缩继续
Step 4 summarize  : summarizePrefix(summaryInput) → buildSummaryMessage(summary, filePath)
                    compacted = [summaryMsg(USER, name=__compaction_summary__)] + tail
                    return Optional.of(compacted)
```

- `messages`（offload 入参）= `conversation.subList(0, cutoff)`——**即将被压缩掉的前缀原始消息**，不是 summary、也不是 tail。
- `tail` = `conversation.subList(cutoff, size)`——保留窗口内的未压缩消息。
- `summaryMsg` 角色为 `USER`（非 ASSISTANT），正文含 offload 路径。

**offload 落盘：救回被丢弃的前缀（校正）**

`MemoryFlushManager.offloadMessages`（已 `@Deprecated`）是薄包装，委托 `new SessionTranscriptWriter(workspaceManager).appendMessages(...)`（差量幂等 append）。它写入的正是 **prefix 原始消息**——这是压缩的"保险"：**在 `applyToContext` 把 prefix 移出 `AgentState.context` 之前**，先把这部分即将丢失的对话原文追加进 `<sessionId>.jsonl` / `.log.jsonl`，保证即使 context 后续只剩 summary，全量历史仍可在 session 文件中回溯。

> ⚠️ 订正：既有 `CompactionEntry` 节称"被压缩掉的消息从不以 `MessageEntry` 形式再次落盘、offload 写的是 delta"——**需修正**。准确说法：prefix 只在 offload 这次以普通 `MessageEntry` 落盘**一次**；之后 `TranscriptMiddleware`（回合结束）写的是压缩后的 `context`（= summary + tail，已不含 prefix），自然不再重复写 prefix。两次 `appendMessages` 合起来才构成全量历史。

**`applyToContext`：内存态整体替换（非 merge）**

`CompactionMiddleware.applyToContext`：

```java
List<Msg> ctx = state.contextMutable();
ctx.clear();                 // ← 清空整个旧 context
ctx.addAll(compacted);       // ← 整体替换为 [summaryMsg] + tail
```

- **整体覆盖，不是合并、也不是"在头部插入摘要"**。压缩后持久态 `AgentState.context` = `[summaryMsg] + tail`（无 SYSTEM——见下）。
- 异常仅 `log.warn` 不抛，压缩失败则 context 维持原样。

**SYSTEM 消息的微妙点（观察）**：`compacted` 由 `conversation`（已剔除 SYSTEM）构造，故 `applyToContext` 之后持久态 `context` **不含 SYSTEM 消息**。SYSTEM 由 `CompactionMiddleware` 每轮从 `input.messages()[0]` 单独取出（`systemMsg = messages.get(0)`），并在 `next.apply(new ReasoningInput([sys] + compacted, ...))` 里手工拼回本轮推理输入——即它**不依赖 context 持久化 SYSTEM**，而是假设上游每轮把 SYSTEM 放在 input 第 0 位。若框架下轮从 `state.context()` 重建 input 且 SYSTEM 不在 context，则 SYSTEM 会丢失。这是压缩路径下 context 整体替换带来的隐含约束，分析会话恢复时需留意。

**持久化责任分离（三条互不重叠的线）**

| 写者 | 触发时机 | 写入内容 | 落点 |
| :--- | :--- | :--- | :--- |
| `offloadMessages`（压缩时） | `compactIfNeeded` Step 3，`applyToContext` **之前** | 被压缩掉的 **prefix 原始消息** | `<sessionId>.jsonl` + `.log.jsonl`（append） |
| `TranscriptMiddleware` | 回合结束（`onAgent` 串接尾部） | **压缩后** `AgentState.context`（= summary + tail） | 同上两文件（append） |
| `AgentStateStore`（JsonFile/Redis/JDBC/…） | 框架的 state flush 点 | `AgentState.context` 持久态（含 summary + tail） | 各自的 state 存储后端 |

- 前两者都走 `SessionTranscriptWriter.appendMessages`（同一差量幂等路径），但**写的不是同一份内容**：offload 救 prefix，transcript 写压缩结果。合起来 = 全量历史。
- **`AgentState.context` 的持久化独立于 session JSONL**：由 `AgentStateStore` 负责。session JSONL 是"会话级可检索归档"，二者物理隔离、职责正交。

**设计动机深析——为什么是"先抽、先存、再压缩"这个时序？** 注意三个动作的顺序是刻意的：`flush`（Step 1）和 `offload`（Step 3）都发生在 `applyToContext`（context 整体替换）**之前**。原因很直接：**一旦 prefix 被移出 `AgentState.context`，它就从"现态真源"里消失了**；如果先替换、后救回，那段对话就再也找不回来。所以"存全量"（offload）必须是保险丝，垫在"删现态"（applyToContext）之前；而"抽记忆"（flush）也必须在前缀还在 context 里时完成，否则抽取 LLM 看不到原始消息。这两道"前置"动作，正是"裁剪不丢历史"承诺的工程兑现点。

**与 `MemoryFlushMiddleware` 的分工（时序耦合）**：维护类注释原话——「When CompactionMiddleware is active, it handles flush/offload for the messages it summarizes; this middleware covers the remaining tail of messages that were kept verbatim.」即被 summarize 的 **prefix** 由 Compaction 负责 flush + offload；保留的 **tail** 由 `MemoryFlushMiddleware.doOnComplete` 负责 flush。因为 Compaction 触发时用 `applyToContext` 把 prefix 从 `AgentState` 上下文**移除**（替换为 `[summaryMsg]+tail`），所以同一次 call 结束时 `MemoryFlushMiddleware` flush 的是 `[summaryMsg]+tail`——**两段不重叠**，同一消息不会被 flush 两次。

## Emergency Compaction: Overflow Recovery Inside a Reasoning Round

![溢出紧急恢复](img/memory-emergency-recovery.svg)

图读法：预检式压缩只发生在推理**之前**；v2.0.5 补的是推理**中途**抛 context overflow 的情况。恢复有九道守卫（`attempt` 非空、有 emergency model、有中断控制、state 一致、没有部分输出、不是中断错误、确属溢出、`compareAndSet` 抢到一次性机会），任一不满足就把原错误原样抛回。注意 `partial` 这个标志：一旦下游吐出过 `ModelCallStartEvent` 之外的任何事件，**就不许重试**——不能把已经露给用户的一半输出偷偷换成一次「成功」的回复。

`partial` 的设置在包装流的最外层，判据刻意写得很保守：

```java
        return Flux.defer(() -> next.apply(input))
                .doOnNext(
                        event -> {
                            // A model-call start is harmless; any later event may expose partial
                            // text, thinking, a tool call, or a downstream stop request. Never hide
                            // that output by converting a failed round to a successful retry.
                            if (!(event instanceof ModelCallStartEvent)) {
                                partial.set(true);
                            }
                        })
```

九个守卫挤在一个 `if` 里；注意 `rc.getAgentState() != state` 这个引用比较——它要求恢复时拿到的还是**推理开始时那个 state 实例**，否则说明期间 state 已被换掉（例如并发的另一次调用），不能就地替换上下文：

```java
                            if (attempt == null
                                    || emergencyModel == null
                                    || control == null
                                    || state == null
                                    || rc.getAgentState() != state
                                    || partial.get()
                                    || ExceptionUtils.containsInterruptedException(error)
                                    || !isContextOverflowError(error)
                                    || !attempt.compareAndSet(false, true)) {
                                return Flux.error(error);
                            }
                            return emergencyCompact(rc, state, control, agentId, sessionId)
                                    .flatMapMany(
                                            result -> {
                                                if (control.isInterrupted()) {
                                                    return Flux.error(
                                                            new InterruptedException(
                                                                    "Agent execution interrupted"));
                                                }
                                                if (result.isEmpty()) {
                                                    return Flux.error(error);
                                                }
                                                // No reload or separate save: the existing call-end
                                                // and error paths persist this exact scoped state.
                                                state.contextMutable().clear();
                                                state.contextMutable().addAll(result.get());
                                                // Retry only the downstream model reasoning stage,
                                                // not normal compaction or input admission again.
                                                return Flux.defer(
                                                        () ->
                                                                next.apply(
                                                                        rebuildInput(
                                                                                input,
                                                                                systemMsg,
                                                                                result.get())));
                                            });
```

`attempt` 是一次性 CAS 槽——`compareAndSet(false, true)` 保证同一轮里只有第一次溢出触发恢复，重试再次溢出就直接抛错，不会无限套娃。它从 Reactor Context 里按 `this`（中间件实例）取，注释明确写着「Harness wiring 需要额外的私有 call-context opt-in」——即 `CompactionMiddleware` 的三参数构造器把 `emergencyModel` 置 null，恢复分支实际不可达；要启用必须走五参数构造器并由装配层把 `attempt` 槽写进 context。

`emergencyCompact` 用 `triggerMessages(1)` 强制压缩（跳过阈值判断），把压缩丢到 `boundedElastic`，并用 **25 ms 轮询**做协作式中断：

```java
        Mono<Void> interrupted =
                Flux.interval(Duration.ofMillis(25))
                        .concatMap(ignored -> checkInterrupted(control))
                        .then();
        return checkInterrupted(control)
                .then(
                        Mono.defer(
                                () -> {
                                    log.warn(
                                            "Context overflow detected, compacting in reasoning"
                                                    + " scope");
                                    List<Msg> conversation = List.copyOf(state.contextMutable());
                                    MemoryFlushManager fm =
                                            new MemoryFlushManager(
                                                    workspaceManager,
                                                    emergencyModel,
                                                    emergencyFlushPrompt);
                                    return new ConversationCompactor(emergencyModel, fm)
                                            .compactIfNeeded(
                                                    rc,
                                                    conversation,
                                                    CompactionConfig.builder()
                                                            .triggerMessages(1)
                                                            .build(),
                                                    agentId,
                                                    sessionId);
                                }))
                .subscribeOn(Schedulers.boundedElastic())
                // firstWithSignal cancels the losing summary publisher even when the interrupt
                // publisher fails; takeUntilOther does not cancel its source on an other-error.
                .or(interrupted.then(Mono.empty()));
```

末尾用 `Mono.or` 而不是 `takeUntilOther`，注释给了确切理由：即使中断发布者自己报错，`.or` 也会取消掉落败的摘要发布者。这个细节决定「用户点中断后，后台那次 LLM 摘要是否还在烧钱」。

`isContextOverflowError` 是纯字符串匹配，覆盖七种厂商措辞（`context_length_exceeded` / `context length` / `maximum context` / `token limit` / `too many tokens` / `exceeds the model's maximum` / `reduce the length`）——换成结构化错误码会更稳，但各家模型的异常封装没有统一契约，所以这里只能保守匹配。

**为什么是「就地重试一次」而不是「上报让用户重试」？** context overflow 是确定性错误：整轮重来会在同一位置、以同样的长度再次溢出。只有先缩小 context 再重试，才有出路。而那九道守卫的作用，是把这条捷径限制在「还没有把任何输出泄露给用户」的安全窗口内——一旦 `partial` 为真，宁可失败也不重试。

未决项：守卫里有 `control.isInterrupted()`，但 `PERMISSION_ASKING` 一类 HITL 暂停态是否会在恢复窗口内出现，本轮未实测；另外 `attempt` 槽（`AtomicBoolean`）在 `HarnessAgent` 默认装配下是否真的被注入，本轮未追到调用点，故该分支的默认可达性未证实。


## The Summary Prompt

SYSTEM 提示，含一个 `{messages}` 占位符（`summarizePrefix` 用 `replace("{messages}", ...)` 注入）。结构化 XML 风格指令，输出**四级固定骨架**（每项或写 "None"）：

- `## SESSION INTENT` — 用户首要目标/请求。
- `## SUMMARY` — 最重要的上下文、决策、推理、被否决选项。
- `## ARTIFACTS` — 创建/修改/访问的文件或资源（具体路径与改动）。
- `## NEXT STEPS` — 剩余任务。

> 三者关系：`summaryPrompt` 在**压缩前缀**时把对话蒸馏成一段结构化摘要（注入 `__compaction_summary__` 消息）；`flushPrompt` 把同一前缀里**剔除旧摘要的新原始消息**抽成日账条目；`consolidationPrompt` 周期把日账**合并裁剪**进 `MEMORY.md`。压缩 + flush 发生在推理前关键路径（同步等待），consolidation 在后台节流跑。所有 LLM 调用都用 `model.stream(...)` + `reduce(StringBuilder)` **流式聚合文本**，空白/失败即跳过——不阻塞主链路的语义在此体现。


## Links

- [记忆总览](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Memory.md)：五层模型与"单向派生"的总纲
- [长期记忆分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/LongTermMemory.md)：压缩前 flush 的写入方在这里
- [会话日志分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/SessionLog.md)：被压缩掉的 prefix 以 `MessageEntry` 形式救回到哪里
- [上下文分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Context.md)（`MemoryConfig` 字段默认值、开关）
- [执行内核分册](/docs/CS/AI/LLM/Agent/Product/AgentScopeJava/Execution.md)（推理输入如何重建、`SYSTEM` 的位置约束）
- [Compaction 理论](/docs/CS/AI/LLM/Agent/Theory/Compaction.md)

## References

- [AgentScope Java v2.0.5 — harness/CompactionMiddleware.java](https://github.com/agentscope-ai/agentscope-java/blob/v2.0.5/agentscope-harness/src/main/java/io/agentscope/harness/agent/middleware/CompactionMiddleware.java)
- [AgentScope Java 上下文管理](https://java.agentscope.io/v2/zh/docs/harness/context)
- [Compaction 理论](/docs/CS/AI/LLM/Agent/Theory/Compaction.md)
