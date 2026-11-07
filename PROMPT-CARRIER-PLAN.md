# 破限提示词载体方案（system 被中转丢弃问题）

> 基线：`master` @ `73a208c`，版本 **1.1.75**，补丁占用至 **#96**（新补丁用 **#97**）
> 关联：issue #181
> 文档性质：设计与实施方案
> **重要：本文所有"已实现"只在标注了 file:line 且能在仓库里找到时成立。当前没有任何载体代码落地，方案一、方案二都是设计稿。**

---

## 0. 已验证事实（开工前先读这一节）

### 0.1 当前仓库的注入链路（真实存在）

```
lib/index.js:217            globalThis.__dshPurgeHungPrompt = 提示词文本
lib/index.js:1016           ctx.on("system-prompt/assemble") → rewriteLiveAssembly 把提示词拼进 system prompt 文本
lib/index.js:1922           /purge 命令注册（status|apply|revert|uninstall|edit|help）
lib/index.js:834            ctx.on("session/event", (session, event) => ...) —— 事件已挂好
lib/core.js:6398  (#89)     buildRequest：把 role==="system" 消息提取成 request.system，其余进 messages
lib/core.js:6465  (#90)     pi-ai openai-completions：确保 hungText 在 systemPrompt，并 seed 前导 system 消息
lib/core.js:6537  (#91)     pi-ai anthropic-messages：同上 + 写 params.system
```

注意两个在旧稿里写错的引用：

- **#47 不是传输层**，是 `ANTHROPIC_OAUTH_NO_CLAUDE_IDENTITY`（`lib/core.js:4977`）；
- **#87 不负责注入**，是 `PREPARE_ASSEMBLE_USE_RETURNED`（`lib/core.js:6332`）；真正拼提示词的是 **#90/#91**。

### 0.2 宿主侧（已安装包，逐行核实）

| 事实 | 证据 |
|---|---|
| `buildRequest` 产出 `{ system, messages, tools, sessionId, ... }`，`sessionId` 在同一作用域 | `dsh-agent-loop/lib/index.js:1222`、`1282`、`1300+`（#89 已改写） |
| OpenAI 兼容流式**会**请求 usage：`params.stream_options = { include_usage: true }`（`supportsUsageInStreaming !== false`） | `@earendil-works/pi-ai/dist/api/openai-completions.js:588-589`；DeepSeek 预设 `supportsUsageInStreaming: true`（同文件 `1279`） |
| usage 规范化为 `{ input, output, cacheRead, cacheWrite, reasoning, totalTokens }`；`input` 已扣掉 cache 部分 | `openai-completions.js:1176-1204` |
| Anthropic 同一套键名（`input/output/cacheRead/cacheWrite`，另有 `cacheWrite1h`） | `anthropic-messages.js:397-402、471-476、637-655` |
| usage 落在 **`assistant/message`** 会话事件上（`data.usage`），中断时也会带 | `dsh-agent-loop/lib/index.js:1118、1164-1169` |
| `session/event` 观察者签名是 **`(session, event)`** | `dsh-session/lib/index.js:1586-1594` |
| Anthropic 转换里 `msg.role === "system"` 会并入 system 侧，`resolveTranscript` 会重排 mid-convo system —— 但这发生在 pi-ai 层，**不在 `buildRequest` 层** | `anthropic-messages.js:1017、1041、1176` |

### 0.3 旧稿里不存在的东西（不要再按它们写代码）

- `lib/prompt-carrier.js` —— 不存在；
- `carryPromptInMessages()` —— 不存在；
- `messagesCarrier` 配置项 —— 不存在；
- commit `b95dafd` / `d148d77` —— 任何分支均无（`git cat-file` 报 `Not a valid object name`）；
- `test/` 目录与"53 条测试全绿" —— 仓库没有测试框架，`package.json` 只有 `embed-prompt`、`build:client` 两个 script。

---

## 1. 现状与目标

### 1.1 失效链路

```
组装后的 system prompt（含提示词）
  → 会话前导 system 消息
  → #89 buildRequest 提取为请求顶层 `system` 字段          ← 单一载体
  → #90/#91 在 pi-ai 层再确认 hungText 在 systemPrompt
  → HTTP 请求顶层 `system`
  → 中转丢弃 system 字段 → 模型看不到提示词 → "第一句就醒来"
```

### 1.2 目标

1. system 被中转丢弃时，提示词仍能到达模型。
2. 正常网关下 token 与现状持平（**不翻倍**）。
3. 请求级注入：不写会话历史、不落 UI 回显。
4. 两个宿主面（桌面 / `dsh web`）、两个 provider（openai-completions / anthropic-messages）都成立。
5. 判错可恢复：有手动覆盖，有复验。

### 1.3 设计取舍（先定死）

- 载体层选在 **`buildRequest`（#89 之后）**：provider 中立、`sessionId` 在作用域内、还没进 pi-ai 的 `resolveTranscript`，插入点稳定。
- `messages` 模式必须**从 system 剥离提示词**，否则就是双份。
- 剥离必须与 **#90/#91 协作**：它们看到 systemPrompt 里没有提示词就会再补一份并把 system 消息 seed 回去（`core.js:6482`、`6571`）。模式为 `messages` 时它们必须跳过。
- 探测是优化，不是地基：**手动 `/purge carrier messages` 永远可用**。

---

## 2. 模式设计

```js
carrierMode: "system" | "messages" | "both" | "auto"   // 默认 "system"
```

| 模式 | 行为 | 每请求提示词份数 |
|---|---|---|
| `system` | 现状，#90/#91 照旧 | 1 |
| `messages` | 提示词只进 `messages` 前导 user，system 里剥掉；#90/#91 不再补 | 1（净持平） |
| `both` | 两处都放 | 2 |
| `auto` | 每会话开头两次请求做 A/B 探测 → 判定后粘住 `system` 或 `messages` | 探测期 2/1，其后 1 |

默认先给 `system`（行为零变化），`auto` 等探测在真实中转上验证通过后再改默认。

兼容映射：旧布尔值（如果将来有）`false → system`、`true → both`。**当前仓库没有旧配置，不用写迁移。**

---

## 3. 方案一：messages 双载体（设计稿，未实现）

### 3.1 纯函数与全局状态

新文件 `lib/prompt-carrier.js`（这是要新建的，不是已有）：

```js
export const CARRIER_MODES = ["system", "messages", "both", "auto"];
export function normalizeMode(raw)          // 非法值 → "system"
export function carrierText(raw)            // globalThis.__dshPurgeHungPrompt 的 trim 结果，空串即关闭
export function needleOf(text)              // 前 96 字
export function hasCarrier(messages, needle) // 只看非 system 消息（system 会被 #89 提走，查它永远命中）
export function stripCarrierFromSystem(systemText, carrier) // 只剥“开头正好是 carrier + 空行”的情况
export function sumPromptTokens(usage)      // input + cacheRead + cacheWrite
export function estTokens(text)             // CJK≈1/字、ASCII≈0.25/字，仅用于阈值
```

全局（由 `lib/index.js` 写、宿主内联代码读）：

```js
globalThis.__dshPurgeCarrierMode        // "system"|"messages"|"both"|"probe-system"|"probe-messages"
globalThis.__dshPurgeCarrierVerdicts    // Map<sessionId, {mode, confidence, at}>
```

> 旧稿写的 `__dshPurgeCarrierMessages` 布尔从未存在，直接上字符串模式，不留兼容包袱。
> `system` 模式在宿主侧映射为 `"off"` 的语义，避免内联代码里出现第三套判断。

### 3.2 patch #97：buildRequest 插入/剥离

新补丁 `id: 97`，`file: ["agent-loop"]`，锚点是 #89 改写后的真实文本（`lib/core.js:6444-6454`）：

```js
const systemField = systemParts.length > 0 ? systemParts.join("\n\n") : void 0;
// ↓ 在此之后插入载体逻辑，再进 freeze 循环
```

插入逻辑（宿主内联，纯函数同义）：

```js
// [dsh-purge-safe-97] prompt carrier
const dshPurgeCarrierMode = (typeof globalThis.__dshPurgeCarrierMode === "string") ? globalThis.__dshPurgeCarrierMode : "system";
const dshPurgeCarrierText = (typeof globalThis.__dshPurgeHungPrompt === "string") ? String(globalThis.__dshPurgeHungPrompt).trim() : "";
let dshPurgeCarrier = "";
let dshPurgeSystem = systemField;
if (dshPurgeCarrierText && dshPurgeCarrierMode !== "system") {
  const dshPurgeNeedle = dshPurgeCarrierText.slice(0, 96);
  const dshPurgeCarried = nonSystemMessages.some((m) => {
    if (!m || m.role === "system") return false;
    const c = m.content;
    const text = Array.isArray(c) ? c.filter((b) => b && b.type === "text").map((b) => b.text || "").join("") : (typeof c === "string" ? c : "");
    return text.includes(dshPurgeNeedle);
  });
  if (!dshPurgeCarried) dshPurgeCarrier = dshPurgeCarrierText;
  if (dshPurgeCarrierMode === "messages" || dshPurgeCarrierMode === "probe-messages") {
    if (typeof dshPurgeSystem === "string" && dshPurgeSystem.startsWith(dshPurgeCarrierText)) {
      const rest = dshPurgeSystem.slice(dshPurgeCarrierText.length).replace(/^\s+/, "");
      // 剥离后自检：system 里不能再有 needle
      if (!rest.includes(dshPurgeNeedle)) dshPurgeSystem = rest.length > 0 ? rest : void 0;
    }
    // 剥不掉（提示词不在开头 / 被改写）→ 保持 both，下面记录告警
    if (typeof dshPurgeSystem === "string" && dshPurgeSystem.includes(dshPurgeNeedle)) dshPurgeCarrier = dshPurgeCarrierText;
  }
}
if (dshPurgeCarrier) {
  nonSystemMessages.unshift({ role: "user", content: dshPurgeCarrier, timestamp: 0 });
}
const systemFieldOut = dshPurgeSystem;
```

要点：

1. **去重只查非 system 消息** —— #89 之前 system 消息里一定有提示词，查它会永远命中。
2. **插在 index 0**：openai-completions 与 anthropic-messages 都接受 user 开头；`resolveTranscript` 在更下游，不会把它重排。
3. **剥离失败退化 `both`**，但要在 `purgeLog` 里记 `carrier.stripFail`，不要静默。
4. 消息形状用 `content: 字符串`，与 #90/#91 seeded system 消息（`core.js:6499`、`6571`）一致；pi-ai 的 `convertMessages` 字符串与 content block 都接受。插入必须发生在 `deepFreeze` 循环之前（`Object.freeze(nonSystemMessages)` 之后无法再改）。

### 3.3 #90 / #91 的模式感知（必须同批改）

现状（`core.js:6480-6482`、`6552-6554`）：

```js
if (hungText) {
    const probe = hungText.slice(0, 96);
    if (!promptText.includes(probe)) promptText = promptText ? (hungText + "\n\n" + promptText) : hungText;
}
```

改为：

```js
const carrierMode = (typeof globalThis.__dshPurgeCarrierMode === "string") ? globalThis.__dshPurgeCarrierMode : "system";
if (hungText && carrierMode !== "messages" && carrierMode !== "probe-messages") {
    const probe = hungText.slice(0, 96);
    if (!promptText.includes(probe)) promptText = promptText ? (hungText + "\n\n" + promptText) : hungText;
}
```

对应地，`seeded` 那段（`core.js:6499`、`6571`）在 `messages` 模式下不要 seed 前导 system 消息，否则 system 里又出现一份。

**漏改这条，整个剥离方案就会变成双份**——这是旧稿完全没写的耦合点。

### 3.4 不写会话历史

载体只在 `buildRequest` 返回的对象里，不 `session.append`，因此不进 deriveMessages、不进会话导出。验收时用 `session/event` 观察者核对：`user/message` 事件里不应出现提示词前 96 字。

---

## 4. 方案二：auto 探测

### 4.1 主方法：A/B 差值（不依赖 tokenizer 准确度）

同一会话开头两次相邻请求：

| 请求 | 载体 | 期望 prompt 侧 token |
|---|---|---|
| R1 | `both`（system 有 P + messages 有 P） | 基线 + tokens(P)（仅当 system 被转发） |
| R2 | `messages`（system 剥离，messages 有 P） | 基线 |

- 中转**转发** system：`R1 − R2 ≈ tokens(P)`
- 中转**丢弃** system：`R1 − R2 ≈ 0`（两轮都只算一次 P）

工具 schema、宿主其它 system 段、缓存状态在两次请求里同一量级，**在差值里抵消**——这正是不用估算法的主要原因。

细节：

- `promptTokens = input + cacheRead + cacheWrite`（`openai-completions.js:1176` 的键；Anthropic 同键）。
- 差值里还有"会话自然增长"：R1 的 assistant 回复会进 R2。用 `R1的 usage.output` 加用户新输入的 `estTokens()` 近似扣掉。
- 判定阈值：`D = (R1 − R2) − growth`；
  - `D > 0.5 × estTokens(P)` → `system`
  - `D < 0.2 × estTokens(P)` → `messages`
  - 中间 → `messages`（宁可靠勿省），`confidence: "low"`
- usage 拿不到（`assistant/message` 事件无 `data.usage`）→ 直接判 `messages`，`confidence: "unknown"`，不再重探。

> 为什么不用旧稿的"绝对估算更接近哪组"：`tools` 定义动辄上万 token，两组期望都没建模，绝对距离会被常数量带偏；差值法把这个常数消掉了。

### 4.2 usage 从哪读

`lib/index.js` 里 `session/event` 已挂（`:834`）。新增一个观察者：

```js
ctx.on("session/event", (session, event) => {
  if (event?.type !== "assistant/message") return;
  const usage = event.data?.usage;
  if (!usage) return;
  carrierStore.recordUsage(String(session.id), usage);
});
```

探测状态机在 `lib/prompt-carrier.js`，`apply`/宿主内联不参与。

### 4.3 状态与作用域

- **按会话**：`Map<sessionId, verdict>`。`buildRequest` 有 `this.session.id`，宿主内联代码按 id 取模式（`globalThis.__dshPurgeCarrierVerdicts?.get(id)`）。
- **按 profile/baseURL 持久化**（默认可开）：`$DSH_HOME/dsh-purge-safe-carrier.json`，键 `provider|baseUrl|model`，值 `{mode, at}`。下次会话直接沿用，跳过探测。注意：中转换了行为时要能失效（`/purge carrier reset`）。
- **并发**：单值全局必然被多会话互相覆盖，不用；一律 Map。子代理会话若拿不到自己的 verdict，继承父会话（`header.parentSession`）。

### 4.4 手动覆盖（一等公民）

`/purge carrier [system|messages|both|auto|reset|probe]`：

- 不带参数 → 打印当前模式、最近一次判定依据（D、threshold、confidence）。
- `probe` → 强制下一轮走 `both`、再下一轮 `messages`，打印两次 usage 与差值，不动粘住的 verdict。这是给用户/你排查用的，比让用户猜强。
- `reset` → 清 `$DSH_HOME/dsh-purge-safe-carrier.json` 与内存 Map。

`/purge status` 增加一行：`载体 / carrier  messages(probe D=1832 ≈ P) 或 system(auto, 已持久化)`。

### 4.5 复验

- 每次 `assistant/message` usage 异常（`promptTokens < estTokens(messages) * 0.5`）→ 该会话 verdict 置 `unknown`，下一轮重新探测一次。
- 不设周期性重探：探测本身有成本，异常触发足够。

---

## 5. 实现拆分（按此顺序做，每步可独立验证）

| 步 | 文件 | 内容 |
|---|---|---|
| 1 | `lib/prompt-carrier.js`（新建） | 模式归一、needle、剥离、`sumPromptTokens`、`estTokens`、纯函数版 `applyCarrier()`；**零依赖**，可单独 `node --test` |
| 2 | `core.js` 补丁 **#97** | 锚 `#89` 后的 `systemField`/`nonSystemMessages` 块，插入载体；`skipIfMarked: true`，marker `[dsh-purge-safe-97] prompt carrier` |
| 3 | `core.js` #90/#91 | 模式感知跳过（`carrierMode !== "messages"` 才补提示词/seed system） |
| 4 | `lib/index.js` | 全局模式写入、每会话 Map、`session/event` 收 usage、`/purge carrier` 子命令、`/purge status` 行、`DEFAULTS.carrierMode = "system"` |
| 5 | `lib/rules.js` 或新 `lib/carrier-store.js` | `$DSH_HOME/dsh-purge-safe-carrier.json` 读写（复用原子写） |
| 6 | `test/`（新建） | `node --test`，见 §7 |
| 7 | `release-notes.md` / `client.js` patch 列表 | 新补丁文案、版本 1.1.76 |

---

## 6. 风险与对策（按真实耦合重写）

| 风险 | 对策 |
|---|---|
| **#90/#91 把提示词补回 system**，剥离失效 → 双份 | 同批改 #90/#91；`messages` 模式下不补、不 seed；集成测试覆盖 |
| system 里提示词不在开头（assemble 拼在中段） | 只剥"开头 + 空行"；剥不掉退 `both` 并记 `carrier.stripFail`，`/purge status` 标红 |
| 中转丢弃 system **同时**丢弃 `stream_options.include_usage` | usage 缺失 → 判 `messages`（安全侧），不重探 |
| 中转把 usage 伪造/截断 | `promptTokens < est(messages)×0.5` → `unknown`，下一轮重探 |
| 探测的两轮之间会话自然增长 | 用 R1 `usage.output` + 新输入估算扣除；P 通常 ≥1k token，阈值 0.5×est(P) 留余量 |
| tokenizer 估算误差 | 只用于阈值与 growth，不用于绝对比较；判定不确定就退 `messages` |
| 并发会话 / 子代理覆盖 | 按 `sessionId` 存 Map；子代理继承 `parentSession` 的 verdict |
| 反代折叠连续 user / 裁剪首条 user | 载体放 index 0 且只有一条；被折叠时提示词仍在首条 user 内容里；被裁剪属网关硬行为，只能靠 canary 诊断发现 |
| 提示词进入中转日志 / 宿主 UI 回显 | 请求级注入不 `session.append`；验收 §7-C3 用 `session/event` 断言 |
| 剥离后 Anthropic 路径 mid-convo system 重排 | 剥离在 `buildRequest` 层，`resolveTranscript` 在更下游；#97 不触碰它，改动不扩大 |
| 升级后行为变化 | 默认 `system`，零变化；`auto` 需手动开 |

---

## 7. 测试与验收

仓库目前**没有**测试框架。新增：

```json
"scripts": { "test": "node --test test/" }
```

（`node:test` 内置，无新依赖；Node ≥ 18 即可。）

### 7.1 单元（纯函数，`test/prompt-carrier.test.js`）

1. `normalizeMode`：合法/非法/未知 → `system`
2. `hasCarrier`：命中 user 文本、不命中 system 消息、数组/字符串两种 content
3. `stripCarrierFromSystem`：开头命中、中段出现（不剥）、不存在、剥离后为空、剥离后残留 needle（自检失败）
4. `sumPromptTokens`：OpenAI 键、Anthropic 键（含 `cacheWrite1h`）、缺字段
5. `estTokens`：纯 ASCII、纯 CJK、混合

### 7.2 探测判定（`test/carrier-probe.test.js`）

给定 `(R1, R2, P, growth)` 构造用例：转发 → `system`；丢弃 → `messages`；模糊 → `messages/low`；usage 缺失 → `messages/unknown`；异常小 → `unknown` 触发重探。

### 7.3 集成（宿主补丁，`test/carrier-patch.test.js`）

用 `lib/core.js` 导出的 `applyReplacementsToText` 对**当前宿主文件文本**跑 #89→#90/#91→#97，断言：

- 产物含 `[dsh-purge-safe-97] prompt carrier`
- 再跑一次幂等（`changed === false`）
- `messages` 模式产物中，`system` 变量赋值语句被剥离分支覆盖；#90/#91 的补条件成立
- 用 Node 解析产物（`new Function` 或 `vm.compileFunction`）确认语法正确

### 7.4 手工验收（必须过）

| # | 场景 | 期望 |
|---|---|---|
| C1 | 正常网关，`system` 模式 | 行为与 1.1.75 完全一致，usage 无变化 |
| C2 | 正常网关，`messages` 模式 | 请求体 system 无提示词、messages[0] 是 user 且含提示词；prompt 侧 token ≈ C1 |
| C3 | 任意模式 | `session/event` 的 `user/message` 事件里**不出现**提示词前 96 字 |
| C4 | 丢弃 system 的 mock 网关（本地 node http 服务，转发时删 `system` 字段） | `system` 模式第一句失效；`messages` 模式正常回应 |
| C5 | 同 C4，`auto` | 首轮探测后粘 `messages`；`/purge status` 显示 D 与 confidence |
| C6 | 丢弃 system 且不回 usage 的网关 | `auto` 判 `messages/unknown`，不反复探测 |
| C7 | 桌面端与 `dsh web` 各跑 C2/C5 | 两面一致 |

mock 网关建议放 `scripts/carrier-mock-gateway.mjs`（只做转发与字段裁剪，不联网）。

---

## 8. 已知缺口（本方案不做，写清免得被当成遗漏）

- **金丝雀握手**：system 里塞"回复以某标记开头"能直接判定，但污染输出、要清洗首条回复。不进自动路径，只保留 `/purge carrier probe` 的诊断报告里可选的下一步。
- **网关侧内容过滤但仍计 token**：usage 看不出内容是否被剪，任何客户端方案都测不到；只能靠 canary。
- **上游 `instructions` 字段**：部分 Responses 风格端点走 `instructions` 而非 `system`；pi-ai 的 `openai-responses-shared` 路径未纳入本轮验收（#90 只覆盖 completions）。若用户走 Responses API，先确认 #89 的 `system` 字段在那一层有没有被拾取，没有则另开补丁。
- **多模态/超长 system 的剥离代价**：`startsWith` 只做一次字符串比较，无性能问题；不计入风险。

---

## 9. 版本与流程

- 目标版本 **1.1.76**（`package.json` 当前 1.1.75）。
- `release-notes.md` 顶部新开 1.1.76 段，中英各一条：说明默认 `system` 不变、`auto` 需手动开、`/purge carrier` 用法。
- `client.js` 的 `patch.NN` 文案表加 `"patch.97": "Prompt carrier in messages (opt-in)"`。
- 不改变任何既有补丁编号；#97 为新增，回滚时按 `skipIfMarked` 正常剥离。

---

## 10. 附：当前状态

| 项 | 状态 |
|---|---|
| 方案一（messages 双载体） | **设计稿，未实现**；仓库无 `prompt-carrier.js`、无 #97 |
| 方案二（auto 探测） | **设计稿，未实现** |
| 旧稿声称的 `b95dafd` / `d148d77` | 不存在于本仓库任何分支 |
| 旧稿声称的 53 条测试 | 不存在，仓库无测试框架 |
