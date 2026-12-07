# 熟人型 ChatBot 工程架构与实战方案

> 版本基准：2026-12（基于 OneBot v11 协议与插件化 Agent 运行时，线上持续演进版本）  
> 适用对象：希望从「调 API 回话的简单机器人」进阶为「具备人格边界、长期记忆、克制主动发言、低成本长上下文与高可用运维的群聊/私聊 Agent 系统」的工程团队与独立开发者。  
> 脱敏说明：本文档已移除全部密钥、Token、真实账号、群号、本机路径与私聊原文；展示的源码片段均摘自真实生产代码并做通用角色占位处理。

---

## 1. 定位与核心设计哲学

大多数聊天机器人上线一周后会被群友嫌弃，通常不是因为底层模型不够聪明，而是因为工程链路缺失导致五个典型问题：

1. **客服味 / AI 腔**：动辄总结场面、复述对方、长篇大论、句尾盖章点评。
2. **群聊乱插嘴或彻底装死**：要么热群刷屏被禁言，要么为了防刷屏把阈值拉死，或者每次唤醒昂贵主模型后 88% 选择跳过空烧 Token。
3. **记忆要么遗忘要么乱串**：聊“今晚吃啥”把去年的代码报错翻出来，或者把私聊隐私泄露到公开群。
4. **长会话费用爆炸**：在 1M 上下文窗口模型上放任历史膨胀，一旦跨过服务端隐式缓存失效窗口（约 30 分钟），单次对话背着 80k~100k 上下文全价重算。
5. **跨会话与并发竞态**：连发消息触发多回合打架、主动发言撞上被唤醒提问、跨群转达消息退化成生硬的机器播报。

本系统的核心定位是：**把 ChatBot 当成一个正在运行的、带人格与记忆的熟人系统，而不是无状态问答接口。** 整个架构建立在 6 条不可妥协的工程不变量之上：

| 编号 | 架构不变量 | 工程落地方式 |
|---|---|---|
| I-1 | **工具唯一出站** | 模型输出纯文本绝不发往聊天软件，必须显式调用 `send_bubbles` / `send_message` 出站，从根源消灭内心独白与系统提示词泄露。 |
| I-2 | **After-Send 才算发送成功** | 主动发言扣次、最后一句记录、接续窗口开启全部挂在协议端确认发送成功后的 `onAfterSend` 钩子，绝不把 `onOutbound` 预检当成已发送。 |
| I-3 | **本地零成本前置过滤优先** | 凡是规则、正则、结构化协议段或局部状态机能拦截的噪声，绝不叫轻量模型；轻量模型能初筛拦截的，绝不唤醒高价主模型。 |
| I-4 | **辅助链路 Fail-Open** | 视觉识图、本地 GPU Rerank、完整度辅助判定、主动前置初筛任一环节超时或异常，均安全降级放行，绝不阻塞正常聊天。 |
| I-5 | **隐私与作用域硬边界** | 公开群聊严禁注入私聊记忆；工具能力按 `owner / friend / group` 三级作用域动态分发；写配置、敏感运维走两步确认与主人私聊隔离。 |
| I-6 | **源码单一事实源与门禁闭环** | 所有内核与插件改动统一落在源码仓，通过部署脚本、哈希校验、安装自检与分层回归门禁闭环验证后才上线。 |

---

## 2. 整体系统拓扑与模块分层

### 2.1 系统运行拓扑

```mermaid
flowchart TB
    subgraph IM["消息接入层"]
        Client["IM 客户端"]
        Proto["OneBot v11 协议端<br/>WS / HTTP"]
        Client <--> Proto
    end

    subgraph Host["插件化宿主与内核管线 (50 插件 / 24 线上工具)"]
        Adapter["协议适配器 & 归一化"]
        InGate["入站门禁<br/>好友门 / 唤醒门 / 接续窗 / 静默熔断"]
        Pacing["动态合批 & 串行队列 & 流式打断"]
        Context["提示词编排<br/>首轮能力索引 / 预算优先级 / 记忆注入"]
        OutGate["出站管线<br/>单次引用 / 去 AI 味护栏 / 复读熔断 / 发送延迟"]
        Adapter --> InGate --> Pacing --> Context
        OutGate --> Adapter
    end

    subgraph Runtime["模型运行时与路由"]
        Agent["Agent Session Runtime<br/>对话历史 / 压缩器 / 工具结果裁剪"]
        Router["Model Router<br/>主模型熔断 / 半开探活 / 降级兜底"]
        Primary["主聊天模型<br/>长上下文 + 隐式缓存"]
        Fallback["兜底 / 异步轻量模型"]
        Agent <--> Router
        Router --> Primary
        Router -.-> Fallback
    end

    subgraph Async["异步旁路与数据层"]
        MemDB[("SQLite + WAL<br/>512维向量 + FTS5")]
        Rerank["本地 GPU Rerank"]
        Jobs["异步任务<br/>记忆判定 / 窗口抽取 / 候选整理 / 审计 / 备份 / 存储守护"]
        Relay["跨会话内部信封中继"]
        Jobs <--> MemDB
        Context <--> MemDB
        Context -.-> Rerank
        Relay <--> Pacing
    end

    subgraph Ops["运维与观测"]
        CC["Web 控制中心<br/>热配 / 启停 / 路由恢复 / 配额重置"]
        Panel["只读记忆面板 & 3D 关系星图"]
        Logs["结构化 JSONL 日志 + gzip 归档"]
        CC -.-> Host
        Panel -.-> MemDB
        Host --> Logs
    end

    Proto <--> Adapter
    Context --> Agent
    Agent --> OutGate
```

### 2.2 模块规模与工具收敛设计

工具过多会显著膨胀每轮 System/Tools Schema 的 Token 成本，还会诱发模型在相似工具间犹豫误调。本系统通过门面模式（Facade Pattern）将线上原生工具收敛到 **24 个**（覆盖 50 个底层插件），并由 `kernel/tool-index.js` 在每个会话的**首轮**按权限作用域动态注入一次精简索引（持久化记录已问候会话，后续轮次不再重复消耗上下文）：

| 能力分组 | 线上原生工具 | 权限作用域 | 收敛设计说明 |
|---|---|---|---|
| 发送与收口 (6) | `send_bubbles`、`send_message`、`skip_reply`、`recall_message`、`end_turn`、`reset_session` | 全会话 | `send_bubbles` 一次传多气泡数组；内核 `onSkip` 钩子吸收所有后台/主动跳过逻辑，统一为 `skip_reply`。 |
| 记忆与经验 (3) | `memory`、`rules`、`meme_search` | 全会话 | `memory` 门面统一承载写入、检索、按 ID 展开（原 `memory_read`）与修正。 |
| 表达与媒体 (5) | `sticker`、`image`、`send_image`、`poke_back`、`qzone` | 前 4 全会话，`qzone` 仅私聊 | `sticker` 统一查库与发送；`qzone` 合并发动态与回复评论。 |
| 个人事务 (5) | `diary`、`note`、`alarm`、`follow_up`、`repo` | 后 2 仅私聊 | 群聊读写日记自动去隐私；定时提醒优先走内部信封派发。 |
| 查资料与跨聊 (2+2) | `contacts`、`ask_master` + 内置联网 `web_search`/`web_fetch` | 全会话 | `contacts` 统一查本会话/跨会话历史、好友列表与跨会话内部中继（`relay`/`relay_reply`），取代独立盯回话插件。 |
| 主动与运维 (3) | `proactive`、`usage_report`、`ops` | `ops` 仅主人私聊 | `proactive` 合并意图管理与会话意愿调节；`ops` 合并只读自检与带二次 `nonce` 确认的受控写配置。 |

---

## 3. 消息主链路：入站门禁、合批节奏与出站护栏

### 3.1 完整入站到出站流水线

```mermaid
sequenceDiagram
    participant U as 群友 / 好友
    participant G as 门禁层 (gate-wake / reply-window)
    participant P as 合批与串行 (pacing / stream-reply)
    participant M as 模型回合 (Agent Runtime)
    participant O as 出站门 (quote / style-guard / timing)

    U->>G: 入站消息 (归一化 + rawSegments)
    alt 非唤醒消息
        G-->>P: 仅写入 qq_chat 归档 & 喂给 proactive-watch 观察
    else 显式唤醒 / 补正文 / 接续窗口放行
        G->>P: 进入动态合批队列
        Note over P: 本地 completionScore 打分<br/>冷清 2~3s / 连发 4~5s / 必要时轻量兜底
        P->>M: 串行队列出队 + 拼装分级预算提示词
        Note over P,M: 若旧回合流式输出中收到打断<br/>取消旧回合并携带已完成工具结果进入新回合
        M->>O: 调用 send_bubbles(texts=[...])
        O->>O: 整批去 AI 味预检 -> 单次引用认领 -> 防复读 -> 逐泡打字延迟
        O-->>U: 依次发出多条自然气泡
        O->>G: onAfterSend 登记接续窗口 / 主动扣次 / 最后一句
    end
```

### 3.2 动态合批与「话说完了吗」本地打分

真实人类聊天习惯把一句话拆成两三段连发。如果每收到一条就立刻调模型，不仅浪费 Token，还会出现“刚说完前半句就被机器人抢答”的割裂感；反之如果一律死等 8 秒，私聊单句提问又显得反应迟钝。

系统将合批拆为**冷清窗口**（私聊 3s / 群聊 2s）与**在聊窗口**（私聊 5s / 群聊 4s），并在本地零成本执行 `completionScore(text)` 评估语句是否未完结，只有中置信度且有延长价值时才按需触发极小模型辅助判断（将外部辅助调用率压低到极低水平）。

核心源码摘录（`qq-extras/profile/kernel/pacing.js`）：

```javascript
const COMPLETE_SAMPLES = new Set([
  '嗯', '嗯嗯', '好', '好的', '行', '行吧', '可以', '收到', '明白', '知道了',
  '谢谢', '哈哈', '笑死', '确实', '真的', '对的', 'ok', 'OK',
  '在吗', '在呢', '你好', '晚上好', '早安', '晚安', '回来了', '睡了', '拜拜',
  '怎么了', '你说', '然后呢', '真的假的', '不知道', '好累', '困了', '饿了', '？', '?',
])

const INCOMPLETE_TAILS = [
  '但是', '但', '然后', '而且', '因为', '所以', '就是', '我想', '我觉得', '不过', '可是',
  '如果', '虽然', '还有', '或者', '以及', '那个', '我跟你说', '不是', '其实', '话说', '我今天',
]

export function completionScore(text) {
  const t = String(text || '').trim()
  const plain = t.replace(/\[[^\]]{1,40}\]/g, '').trim()
  if (!plain) return { pIncomplete: 0.12, confidence: 0.76, reason: t ? 'media-only' : 'empty' }
  let p = 0.5
  const reasons = []
  if (/[。！？!?～~]\s*$/.test(plain)) { p -= 0.28; reasons.push('terminal') }
  if (/[，,、…—\-]\s*$/.test(plain)) { p += 0.28; reasons.push('soft-end') }
  if (/(?:但是|然后|而且|因为|所以|就是|我想|我觉得|不过|可是|如果|虽然|还有|或者|以及|那个|我跟你说|不是)\s*$/.test(plain)) {
    p += 0.28
    reasons.push('connector-tail')
  }
  if (COMPLETE_SAMPLES.has(plain)) { p -= 0.30; reasons.push('complete-sample') }
  if (INCOMPLETE_TAILS.some((s) => plain.endsWith(s) && plain.length <= s.length + 8)) {
    p += 0.18
    reasons.push('incomplete-sample')
  }
  if (!reasons.includes('soft-end') && !reasons.includes('connector-tail') && !reasons.includes('incomplete-sample')
    && plain.length >= 4 && /(?:吗|嘛|么|呢|吧|呀|啊|哦|啦|咯|了|哒|哈|诶|欸)$/.test(plain)) {
    p -= 0.28
    reasons.push('particle-end')
  }
  if (plain.length <= 3) { p -= 0.10; reasons.push('short') }
  p = Math.max(0.05, Math.min(0.95, p))
  return { pIncomplete: p, confidence: Math.min(1, Math.abs(p - 0.5) * 2), reason: reasons.join(',') || 'neutral' }
}

export const MERGE_DEFAULTS = {
  enabled: true,
  windowMs: 2000,         // 群聊冷清窗口
  windowActiveMs: 4000,   // 群聊对话中窗口
  activeGapMs: 15000,
  maxWaitMs: 6000,
  privateEnabled: true,
  privateWindowMs: 3000,  // 私聊冷清快回
  privateActiveMs: 5000,  // 私聊连发合批
  privateMaxWaitMs: 10000,
  skipIfSlowMs: 30000,
}
```

### 3.3 接续窗口收紧与负反馈静默熔断

多轮群聊如果只靠每次 `@` 机器人会非常出戏，但如果接续窗口太松，群友顺手发个表情包或者路人插句话就会误唤醒机器人。我们在 `reply-window` 中设计了四重防护：

1. **必须命中入站相关性信号**：仅靠机器人上一句是问句不再足以过线，必须命中同人、直接指向、词面咬合、实体延续或主动锚定中的至少一项。
2. **定向窗口单次消费**：非主动定向回复被原对话人接走后，在机器人发出下一条回复前不再放行其他账号重复消费同一窗口。
3. **过滤纯表情占位符与图片表情**：拦截纯动画表情、纯表情图片占位符以及标记为表情包的图片，只保留同发言人 60 秒内的非表情普通照片或截图（带文字的表情消息仍放行）。
4. **负反馈静默熔断**：检测到明确的“闭嘴/别说了/安静/打住”等负反馈时，立即对该会话进入 20 分钟静默熔断，并跨插件同步静默主动观察器；仅当用户再次显式 `@` 或点名唤醒时提前解除。

### 3.4 同一消息单次引用与结构化去 AI 味护栏

在多气泡发送或自动补引用场景下，最常见的一个体验瑕疵是对同一条群消息连续引用两三次，或者出现模型固有套话（例如“前半句概括 + 逗号 + 绝活/我服/我认了”的盖章点评结构）。

1. **单次引用认领器（`qq-extras/profile/kernel/send-quote.js`）**：明确区分 `undefined/null`（未传，交由自动引用钩子按需决定）与 `0`（显式禁用引用），并在回合与会话两级维护有界 `Set`，保证同一目标消息最多引用一次，重复引用自动剥离且不阻断正文发送：

```javascript
const MAX_CHAT_QUOTED_IDS = 200

function toValidQuoteId(value) {
  if (value === undefined || value === null || value === '') return null
  const id = Number(value)
  if (!Number.isInteger(id)) return null
  return id
}

export function hasQuoted(turnCtx, value, chatState = null) {
  const id = toValidQuoteId(value)
  if (id === null || id === 0) return false
  if (turnCtx?.__quotedReplyIds instanceof Set && turnCtx.__quotedReplyIds.has(id)) return true
  const chatSet = chatState?.quotedReplyIds instanceof Set ? chatState.quotedReplyIds : null
  return Boolean(chatSet && chatSet.has(id))
}

export function claimQuote(turnCtx, value, chatState = null) {
  const id = toValidQuoteId(value)
  if (id === null) return { replyTo: null, dropped: false }
  if (id === 0) return { replyTo: 0, dropped: false }
  if (hasQuoted(turnCtx, id, chatState)) return { replyTo: 0, dropped: true }
  if (turnCtx && typeof turnCtx === 'object') {
    if (!(turnCtx.__quotedReplyIds instanceof Set)) turnCtx.__quotedReplyIds = new Set()
    turnCtx.__quotedReplyIds.add(id)
  } else if (chatState && typeof chatState === 'object') {
    if (!(chatState.quotedReplyIds instanceof Set)) chatState.quotedReplyIds = new Set()
    chatState.quotedReplyIds.add(id)
    while (chatState.quotedReplyIds.size > MAX_CHAT_QUOTED_IDS) {
      chatState.quotedReplyIds.delete(chatState.quotedReplyIds.values().next().value)
    }
  }
  return { replyTo: id, dropped: false }
}
```

2. **结构化去 AI 味预检（`qq-extras/profile/kernel/style-guard.js`）**：对 `send_bubbles` 在发送前做整批预检，命中套话结构时返回分类化的保人设重写引导（每回合最多重写一次，绝不洗成客服腔，且放行引号内的元讨论）：

```javascript
const QUOTED_SPAN_RE = /[“"「『'][^”"」』'\n]{1,20}[”"」』']/g

// 拦截“前半句概括 + 逗号 + 2~4 字盖章评价尾巴”以及句尾认账腔
const STAMP_TAIL_RE = /^[^，,\n]{3,40}[，,]\s*(?:(?:真|好|大)?绝活|我?服了?|真服了?|我?服气|算?我?认(?:了|栽了?|账了?)?|真行|可真行|真有你的|有一手|(?:[一-龥]{1,3}得)?(?:不冤|不亏|很稳|到位|漂亮)|稳了|妥了|齐活|没毛病|够(?:饿|狠|绝|惨|卷|拼|快|猛|野|抽象|离谱|折腾|实在|硬核|真实|扎心|顶)的)[吧啊呀呢啦。！!~～]*$/
const REN_ZHANG_TAIL_RE = /(?:(?:^|[，,。！？!?\s])(?:那|好吧|行吧|算了|算)?我认(?:了|栽(?:了)?|账(?:了)?)?|[一-龥]{1,8}(?:也|都|只能|只好|算是|就是)认(?:了|栽了?))[吧啊呀呢啦。！!~～]*$/

export function classifyStyleCliche(text) {
  const trimmed = String(text || '').replace(/^\[CQ:at,[^\]]+\]\s*/g, '').trim()
  const unquoted = trimmed.replace(QUOTED_SPAN_RE, '').trim()
  if (/(?:^|[，,])\s*这波.{1,40}$/.test(trimmed)) return 'commentary'
  if (unquoted && !/[?？]\s*$/.test(unquoted)) {
    if (STAMP_TAIL_RE.test(unquoted)) return 'stamp-tail'
    if (REN_ZHANG_TAIL_RE.test(unquoted)) return 'ren-zhang'
  }
  return ''
}
```

---

## 4. 主动发言治理：从高价空转到克制自然

主动发言是熟人感的核心，也是最容易失控烧钱的模块。我们在真实群聊中曾观察到：**未经治理的主动观察器有 88% 以上的唤醒最终被主模型 `skip_reply`**，主要原因是把群友互 `@`、约局组队、已有群友解答的提问、两人私事对线送进了昂贵主模型。

本系统建立了**四层漏斗治理架构**：

```mermaid
flowchart LR
    A["群聊入站消息流"] --> B["L1 本地零成本规则直拦<br/>结构化@他人 / 引用他人 / 约局扫码 / 单人独白"]
    B -->|通过| C["L2 热度分级 & 令牌桶 & 全局配额<br/>热/温/冷三档 + 双时段全局上限 15 次"]
    C -->|过线| D["L3 轻量模型前置初筛<br/>带真实昵称、定向标签与后续群友接话数"]
    D -->|pass=true| E["L4 唤醒主聊天模型<br/>会话发前预轮换 + 自主决定发或跳过"]
    E -->|onAfterSend 实发| F["扣减群令牌 1.0 & 全局配额 1 次"]
    E -->|skip_reply| G["仅扣令牌 0.15 + 指数退避<br/>连续 6 次跳过触发防污染轮换"]
```

### 4.1 四条主动通道的分工

| 通道 | 触发场景 | 关键控频与边界 |
|---|---|---|
| `group-mention`（弱提及） | 群友未正式 `@` 但提及角色简称、泛指群内 AI 或 10 分钟内顺着机器人刚说的话回指 | 10 秒快速排期，显式排除外部 AI 工具讨论（如代码助手类产品名），消耗全局配额。 |
| `group-watch`（开放问题） | 面向群里的生活/常识/趣事开放问句 | 本地直拦结构化 `@他人` 与 `引用他人`；若提问后已有群友接话，前置初筛直接拦截。 |
| `group-ambient`（群聊气氛） | 多人热聊形成可接梗或吐槽的语境切片 | 180 秒最大防抖封顶防热群饿死；末尾夹图或短水词时回退有效切片评分。 |
| `group-topic`（冷场起话头） | 群静默超时后主动开新话头 | **默认关闭**（实测冷场硬起话题 96% 遭模型放弃且易接旧话，仅允许按需显式开启）。 |

### 4.2 长短结合热度画像与双时段全局配额

单个热群日消息量可达上千条，冷群可能只有二三十条。如果只看近 10 分钟流速，冷群偶尔聊几句会被误判为热群。系统启动时自动尾读近 48 小时本地归档预热小时桶，以 `0.80 * log24h + 0.20 * burst` 计算平滑热度，并把全局主动配额设计为**多时段自然时间窗**（默认 `09:00,19:00` 各重置一次，每周期硬上限 15 次），即便主机夜间关机跨过重置点也不会漏重置。

核心源码摘录（`qq-extras/plugins/proactive-watch/group-pacing.js`）：

```javascript
export const DEFAULT_GLOBAL_CAP = 15
export const DEFAULT_RESET_TIME = '09:00,19:00'

/** 计算给定时间戳所属的重置周期（支持单点或多点，如每天 09:00 与 19:00；不依赖开机时刻） */
export function dailyResetWindow(at = Date.now(), resetTime = DEFAULT_RESET_TIME) {
  const ts = Number.isFinite(Number(at)) ? Number(at) : Date.now()
  const times = normalizeResetTimes(resetTime, DEFAULT_RESET_TIME)
  const d = new Date(ts)
  const [y, mo, da] = [d.getFullYear(), d.getMonth(), d.getDate()]
  const todayPoints = times.map((slot) => {
    const [h, m] = slot.split(':').map(Number)
    return { slot, ts: new Date(y, mo, da, h, m, 0, 0).getTime() }
  })

  let idx = -1
  for (let i = 0; i < todayPoints.length; i += 1) {
    if (ts >= todayPoints[i].ts) idx = i
  }

  let cycleStart, cycleSlot, nextResetAt, nextResetSlot
  if (idx >= 0) {
    cycleStart = todayPoints[idx].ts
    cycleSlot = todayPoints[idx].slot
    if (idx + 1 < todayPoints.length) {
      nextResetAt = todayPoints[idx + 1].ts
      nextResetSlot = todayPoints[idx + 1].slot
    } else {
      const [h0, m0] = times[0].split(':').map(Number)
      nextResetAt = new Date(y, mo, da + 1, h0, m0, 0, 0).getTime()
      nextResetSlot = times[0]
    }
  } else {
    const lastSlot = times[times.length - 1]
    const [hl, ml] = lastSlot.split(':').map(Number)
    cycleStart = new Date(y, mo, da - 1, hl, ml, 0, 0).getTime()
    cycleSlot = lastSlot
    nextResetAt = todayPoints[0].ts
    nextResetSlot = todayPoints[0].slot
  }

  return {
    resetTime: times.join(','),
    cycleSlot,
    nextResetSlot,
    cycleKey: `${localDayOf(cycleStart)}@${cycleSlot}`,
    cycleStart,
    nextResetAt,
    msUntilReset: Math.max(1000, nextResetAt - ts),
  }
}

/** 计算长短结合的群热度画像：24h 滚动量占 80%，短时突发占 20% */
export function computeGroupHeat(st = {}, at = Date.now()) {
  const ts = Number(at) || Date.now()
  const recent = Array.isArray(st.recent) ? st.recent : []
  const recent10m = recent.filter((x) => x && ts - Number(x.ts || 0) <= 10 * 60_000).length
  const hourCounts = st.hourCounts && typeof st.hourCounts === 'object' ? st.hourCounts : {}
  const slots = Object.keys(hourCounts)
  const hasHistory = slots.length > 0

  const curSlot = Math.floor(ts / 3600_000)
  const fracInHour = (ts - curSlot * 3600_000) / 3600_000
  let msgs24h = 0
  if (hasHistory) {
    for (const k of slots) {
      const s = Number(k)
      if (Number.isFinite(s) && s > curSlot - 24 && s <= curSlot) {
        msgs24h += Number(hourCounts[k]) || 0
      }
    }
  }
  const msgs1h = Math.max(
    recent10m,
    Math.round((Number(hourCounts[String(curSlot)]) || 0) + (Number(hourCounts[String(curSlot - 1)]) || 0) * (1 - fracInHour)),
  )
  const effective24h = Math.max(msgs24h, st.inboundDay === localDayOf(ts) ? (Number(st.dayInbound) || 0) : 0, recent10m)

  // 对数归一化：20 条/24h -> 0.00，100 条 -> 0.47，300 条 -> 0.78，1000+ 条 -> 1.00
  const longHeat = clamp01((Math.log10(Math.max(1, effective24h)) - 1.3) / 1.5)
  const burstHeat = clamp01(Math.max((recent10m - 2) / 6, (msgs1h - 6) / 30))
  const heat = hasHistory ? clamp01(0.80 * longHeat + 0.20 * burstHeat) : clamp01((recent10m - 2) / 4)
  const tier = heat >= 0.70 ? 'hot' : heat >= 0.30 ? 'warm' : 'cold'

  return { heat: Number(heat.toFixed(3)), tier, msgs24h: effective24h, msgs1h, recent10m, hasHistory }
}
```

### 4.3 带说话人线索的轻量模型前置初筛

早期初筛虽然极便宜（十几次调用不到 0.004 美元），但因为近期缓存没记录发言人昵称与结构化指向标签，送给初筛器的文本每行都写成「群友: ...」，导致模型分辨不出谁问谁答、拦截率为 0%。

改造后，`st.recent` 保留匿名化/昵称标签及 `[艾特他人]`、`[引用他人]` 标记，并自动统计触发问句后其他群友的接话条数一并交给低价模型判断（核心源码摘录自 `qq-extras/plugins/proactive-watch/index.js`）：

```javascript
// 组装带真实说话人区分与定向标签的最近群聊上下文
const recent = rawRecent.map((x) => {
  const txt = String(x?.text || '').replace(/\s+/g, ' ').trim().slice(0, 120)
  if (!txt) return ''
  const who = speakerOf(x)
  const tags = []
  if (x?.atOther) tags.push('艾特他人')
  if (x?.replyOther) tags.push('引用他人')
  else if (x?.directedOther && !x?.atOther) tags.push('指向他人')
  const tagStr = tags.length ? `[${tags.join('/')}]` : ''
  return `${who}${tagStr}: ${txt}`
}).filter(Boolean)

// 统计开放提问之后是否已有其他群友接话
let afterRepliesNote = ''
if (source === 'group-watch' && rawRecent.length) {
  const afterRows = matchIdx >= 0
    ? rawRecent.slice(matchIdx + 1)
    : (createdAt > 0 ? rawRecent.filter((x) => Number(x?.ts || 0) > createdAt) : [])
  const otherAfter = afterRows.filter((x) => (askQq && x?.qq ? Number(x.qq) !== askQq : x?.name !== askName))
  if (otherAfter.length > 0) {
    afterRepliesNote = `注意：触发提问之后已有其他群友发言 ${otherAfter.length} 条，若已有人接话解答或话题已转走请判 false。`
  }
}

const sysPrompt =
  '你是群聊主动插话的前置省费初筛器，负责在唤醒昂贵主模型前拦掉不适合插嘴的场景。' +
  '命中以下任一情况必须判 false：1)群友互@、引用他人或指名问特定某人；' +
  '2)两人私事对话或约组队/约玩/扫码；3)问题已有其他群友接话解答或话题已转走；' +
  '4)政治/民族/政策等敏感话题或情绪发泄刷屏；5)极垂直冷门的游戏配装/数值/内部八卦且已有玩家在聊。' +
  '严格输出单行JSON：{"pass":true或false,"reason":"不超过12字"}'
```

---

## 5. 长期记忆工程：相关性门控与多级遗忘

### 5.1 存储与生命周期闭环

记忆底层使用单文件 SQLite（WAL 模式，配合本地 `bge-small-zh-v1.5` 512 维向量 + FTS5 全文索引 + 本地 GPU Rerank 服务），包含六张核心业务表：

- `memories`：已转正长期事实/偏好/人物/事件/群规/梗，含 `source_scope`、`eff_weight`、`health_grade`、`raw` 原话标记。
- `memory_candidates`：证据尚弱或待整理候选，由 `memory-triage` 单源负责过期、延迟与晋升。
- `memory_claims`：带稳定属性键 `attr_key`（如口味、忌口、作息、偏好）的原子断言，支持冲突检出与安全合并。
- `memory_edges`：实体与记忆之间的关联边（`confirmed / expired / rejected`），驱动只读 3D 记忆星图。
- `narratives` & `promises`：阶段性叙事与待履约承诺，严格按当前会话 `selfScope` 隔离。

核心写入护栏包括：

1. **证据门（Evidence Gate）**：每条自动写入必须绑定当前可定位原话证据；纯寒暄无共同关键词时拒绝直接入库，转入候选队列。
2. **泛用第一人称归一化**：所有写入与抽取统一将机器人自称归一化为「我/自己」，即使未来更换人设名称也不污染历史记忆库。
3. **群/私聊隐私硬隔离**：公开群聊自动注入时硬性剔除所有 `chat:private:*` 私聊记忆及关联图谱邻居。
4. **两级遗忘闭环**：一级遗忘基于 `activation` 30 天闲置半衰 + 类型分级半衰期（原话 14 天、事件 21 天、低重要度事实 30 天，核心人物与群规豁免）；二级遗忘通过 `sweepForgetting` 对超期原话与冷存记忆做软失效，并把零成本本地维护与大模型异步审计解耦，即使电脑不固定时间开机也能白天/晚间有界补跑。

### 5.2 14 维话题域 + 四通道相关性自动注入门控

单纯依赖向量相似度或 2-gram 字面重合，极易发生两类误注入：一是“晚上好”靠「晚上」捞出一堆无关旧事；二是“今晚吃啥”因为字面上没提“海鲜”，把“对海鲜过敏”这条关键偏好漏掉或被表面重排误杀。

系统在 `memory-v2/relevance.js` 实现了一套纯函数相关性引擎：

1. **纯寒暄拦截**：剥离唤醒词与标点后若整句仅为问候/应答，跳过长期事实自动注入，也不继承上轮旧话题。
2. **短接续上下文继承**：清洗群聊上文中的昵称、时间戳、消息 ID 及系统截断提示语，并维护每会话 20 分钟内最近 6 条对话窗口，让“帮我挑一个吧”自然继承上轮“吃啥”的话题域。
3. **14 维生活话题域 + 反例净化**：覆盖饮食、作息、游戏二次元、影视阅读、工作学习、技术数码、健康运动、出行天气、消费购物、情绪安慰、宠物动物、人物社交、日程约定、互动规则；对饮食域显式排除“吃瓜/吃惊/吃鸡/肉鸽”等伪命中词。
4. **四通道联合判定 + 域冲突拦截**：综合直接实体、共享话题域（同域偏好额外亲和保护，不被低重排分误杀）、显式回忆问句、向量/重排语义，并对单 2 字弱字面匹配叠加文档频次（DF）门控；聊饮食时严禁注入作息或游戏偏好。

核心源码摘录（`qq-extras/plugins/memory-v2/relevance.js`）：

```javascript
/** 识别对话上下文激活的话题域：当前句权重 1.0，近期上下文 0.65（短接续 0.85） */
export function detectDialogTopics(dialogCtx) {
  const ctx = typeof dialogCtx === 'string' ? buildDialogContext({ text: dialogCtx }) : (dialogCtx || {})
  const active = new Map()
  const recentWeight = ctx.isShortFollowup ? 0.85 : 0.65
  for (const topic of MEMORY_TOPICS) {
    const inCurr = testTopicQuery(topic, ctx.currentText)
    const inRec = testTopicQuery(topic, ctx.recentText)
    if (!inCurr && !inRec) continue
    const source = inCurr && inRec ? 'both' : (inCurr ? 'current' : 'recent')
    active.set(topic.id, { id: topic.id, label: topic.label, weight: inCurr ? 1.0 : recentWeight, source })
  }
  return active
}

/** 计算话题域匹配与同域偏好亲和加分（防“吃啥”vs“海鲜过敏”因无字面重合被误杀） */
export function computeTopicMatch(dialogTopics, row = {}) {
  const memTopics = detectMemoryTopics(row)
  const shared = []
  let bestWeight = 0
  let strongMem = false

  if (dialogTopics && dialogTopics.size) {
    for (const [tid, dInfo] of dialogTopics.entries()) {
      const mInfo = memTopics.get(tid)
      if (!mInfo) continue
      shared.push(tid)
      if (dInfo.weight > bestWeight) bestWeight = dInfo.weight
      if (mInfo.strong) strongMem = true
    }
  }

  const cat = String(row.category || '')
  const attrKey = String(row.attr_key || '')
  const isPref = cat === '偏好' || ['喜欢', '讨厌', '忌口', '口味', '爱好'].includes(attrKey)
  const prefAffinity = shared.length > 0 && isPref ? (strongMem ? 0.14 : 0.10) : 0

  const topicScore = shared.length > 0
    ? Math.min(0.85, 0.34 * bestWeight + (strongMem ? 0.12 : 0) + (shared.length >= 2 ? 0.08 : 0) + prefAffinity)
    : 0

  return { shared, topicScore, prefAffinity, isPref, memTopics }
}
```

---

## 6. 跨会话「类子代理」内部通信范式

当用户在私聊里说“帮我去某个群问一下今晚几点开黑，有消息告诉我”，传统做法是会话 A 直接调用接口往群 B 发一段生硬文本，再额外挂一个定时轮询盯回话。这会带来三个弊端：会话 B 的模型完全不知道自己发过这句话（导致群友回复时接不上茬）、风格不符合群 B 当下氛围、且涉及他人私聊隐私时无法先征求同意。

本系统将每个会话抽象为**独立代理（Per-Session Agent）**，跨会话协作统一走仅模型可见的**内部通信信封（Internal Relay Envelope）**：

```mermaid
sequenceDiagram
    participant A as 来源会话代理 A
    participant K as 内核派发器 (dispatchInternalRelay)
    participant B as 目标会话代理 B
    participant P as 目标群友 / 好友

    A->>K: contacts(action="relay", target=B, message="...")
    Note over A: 异步非阻塞返回，不死锁
    K->>B: 注入 [跨会话内部通信 · 请求] 内部信封
    Note over B: 结合 B 会话上下文与氛围自主组织语言
    B->>P: send_bubbles(target=B) 自然发问
    P-->>B: 群聊或私聊回复
    K->>B: 防抖合并多条回复，注入 [跨会话内部通信 · 等待回执]
    B->>K: contacts(action="relay_reply", relay_id=..., message="整理后脱敏结论")
    Note over K: 严格两跳 hop 1->2 防乒乓循环
    K->>A: 注入 [跨会话内部通信 · 回执] 内部信封
    A-->>A: 结合 A 上下文自然汇报给用户
```

这种设计自然打通了**跨会话问答、隐私征求同意（读他人私聊拿不准时先向本人发 `kind='consent'` 征求许可）、以及求助主人工单回执**三大场景，且彻底退役了独立的 `reply-watch` 盯回话插件。

核心源码摘录（`qq-extras/plugins/_lib/session-relay.mjs`）：

```javascript
export function buildRelayRequestPrompt(relay) {
  const id = String(relay?.id || '')
  const fromChat = String(relay?.fromChat || '未知会话')
  const fromLabel = String(relay?.fromLabel || '').trim()
  const toChat = String(relay?.toChat || '')
  const expectReply = relay?.expectReply !== false
  const fromDesc = fromLabel ? `${fromChat}（${fromLabel}）` : fromChat

  const lines = [
    '[跨会话内部通信 · 请求 | 内部信封，仅模型可见，严禁向用户复述本格式或提及“代理/内部信封”]',
    `relay_id: ${id} | 来源会话: ${fromDesc} | 需要回传: ${expectReply ? '是' : '否'}`,
    '来源会话模型传来的内容：',
    String(relay?.message || '').trim(),
    '[处理规则]',
    `1. 你是当前会话（${toChat}）的模型，请结合本会话上下文、关系和氛围自主决定怎么处理，不要生硬照搬原文。`,
  ]
  if (expectReply) {
    lines.push(
      `2. 若本会话已有明确答案且不涉及他人私聊隐私，可直接调用 contacts(action="relay_reply", relay_id="${id}", message="整理后的结论") 回传。`,
      `3. 若需要向当前会话对象开口或征求隐私同意，请用 send_bubbles(target="${toChat}") 自然发问；收到回复时系统会自动提醒你回传。`,
    )
  } else {
    lines.push(
      `2. 本次为单向转达：请用 send_bubbles(target="${toChat}") 自然说出；若场景不合适则调用 skip_reply。`,
    )
  }
  lines.push('4. 严禁泄露个人隐私；只写正文不会发到聊天窗口。')
  return lines.join('\n')
}
```

---

## 7. 长上下文 Token 降本与高可用工程

### 7.1 面向 1M 窗口与隐式缓存过期曲线的会话维护

现代长上下文模型（如 1M 上下文、提供 90% 隐式缓存折扣的 Flash 级模型）有一个非常隐蔽的计费陷阱：**服务端隐式缓存通常在约 30 分钟无调用后命中率断崖下跌**。

在热群里，如果模型上下文已经攒到 70k~100k tokens，哪怕群友一直在聊、但过了 40 分钟才再次叫机器人，这一轮请求就会在缓存失效的状态下背着 90k 上下文全价重算，单轮成本飙升 10 倍。

我们的优化组合拳包含四个协同环节：

1. **压低双水位与就地发前预轮换（`session-maint`）**：
   - 将高压/临界水位从 `90k/145k` 压至 `45k/65k`（`0.045/0.065`），既吃满 90% 隐式缓存红利，又把单次全价重算封死在低成本区。
   - 新增 **缓存过期轻量化（`cacheStaleMin=40m` & `cacheStaleMinTokens=28000`）**：只看上一次模型调用时间（不被群友闲聊刷新），一旦满 40 分钟且上下文达到 28k，在发给主模型**之前**就地轮换干净新会话，并自动注入一份优先级配额交接卡（上限 1200 字，优先保住时间锚点、最后多条气泡与最近原话）。
2. **双端同步压缩器与工具结果裁剪**：
   - 将主包与工具门（`opsgate`）两处的压缩配置同步压紧至 `thresholdRatio=0.065`、`retainTokens=16000`，工具返回体裁剪阈值为 `3072 / 1800 / 600`，避免旧工具输出在历史里长期占坑。
3. **精简工具面与返回值**：
   - 合并冗余工具（30 -> 24），瘦身 `send_bubbles` 成功返回值与常规后续轮提示词模板。
4. **前置拦截高价空转**：
   - 通过上述结构化定向直拦、轻量模型初筛和纯图片表情接续拦截，削减无效唤醒。

**生产环境实测对比（同等约 82~84 轮日聊天量）**：

| 指标 | 优化前基线 | 优化落地后 | 变化幅度 |
|---|---|---|---|
| 日均总费用（USD） | \$7.95 | \$3.29 | **-58.6%** |
| 均次上下文提示词（Tokens） | 63,372 | 22,770 | **-64.1%** |
| 均次未命中缓存输入（Tokens） | 12,005 | 4,698 | **-60.9%** |
| 异步辅助任务全天总费用（135 次） | — | \$0.1035 | 占比约 3% |

核心源码摘录（`qq-extras/plugins/session-maint/index.js` 发前预轮换决策）：

```javascript
// 缓存过期轻量化：隐式缓存约 30 分钟后失效，只看上一次模型调用时间 (prevLast)，不受人类闲聊刷新
const cacheStaleMin = isGroup ? Math.max(0, Number(cfg()?.cacheStaleMin ?? 40)) : 0
const cacheStaleMinTokens = Math.max(8000, Number(cfg()?.cacheStaleMinTokens ?? 28000) || 28000)
const cacheStaleMinTurns = Math.min(minTurns, 6)

const dueByCacheStale = Boolean(
  isGroup
  && cacheStaleMin > 0
  && prevLast > 0
  && now - prevLast >= cacheStaleMin * 60000
  && hasPressure
  && pressureTokens >= cacheStaleMinTokens
  && count >= cacheStaleMinTurns,
)

const criticalHit = (criticalTokens > 0 && hasPressure && pressureTokens >= criticalTokens)
  || (contextRatio != null && contextRatio >= critical)
const preRotate = Boolean(isGroup && (dueByCacheStale || (contextDue && criticalHit)))

// 在拉起主模型前调用 maybePreRotateGroup(chatKey)：
// 若 policy.due && policy.preRotate 为真，则先归档旧会话、写入交接卡、清映射，再以轻量新会话进入本轮
```

### 7.2 多模型自动路由与半开探活熔断

跨国 API 链路难免遇到 429 限流、502/503 过载或代理瞬断。如果直接把异常吞掉会丢消息，如果盲目永久切模型又需要人工干预恢复。

`kernel/model-router.js` 实现了一套跨进程共享状态的熔断状态机：

- **精准故障分类**：仅对 `429 / 5xx / timeout / transport / proxy / resource_exhausted / 401 / 403` 触发熔断；明确排除 `content_filter / safety / unknown_tool / session/not-found / agent-busy / images_too_large` 等业务或输入错误，绝不误切。
- **当轮无感兜底**：单轮主模型不可用且尚未出站时，自动降级至兜底快速模型当轮补发一轮，用户几乎无感知。
- **指数冷却 + 单路半开探活**：按 `10m -> 20m -> 30m` 冷却，到期后仅允许显式开启 `allowProbe: true` 的真实回合放行一次探活（避免会话初始化或模型校正二次调用自抢占探活名额）；探活成功立即切回主模型，且绝不覆盖用户保存的主模型配置文件。
- **异步层共享感知**：异步任务层通过读取同一份磁盘状态 `model-router.json`，在主服务商冷却期间直接走兜底模型，避免并发撞墙。

核心源码摘录（`qq-extras/profile/kernel/model-router.js`）：

```javascript
const NON_ROUTABLE_RE = /(?:session\/not-found|agent-busy|prompt rejected|tool input is invalid json|malformed_response|unknown_tool|content_filter|safety|prohibited_content|context_length|too many tokens|images_too_large|unsupported_reasoning_effort|cancelled|aborted by user)/i

const UNAVAILABLE_RE = /(?:transport|econnreset|econnrefused|etimedout|enotfound|fetch failed|network(?:\s+error)?|socket hang up|tls|ssl|proxy|timeout|timed out|\b429\b|rate[ _-]?limit|too many requests|quota|resource_exhausted|overloaded|\b500\b|\b502\b|\b503\b|\b504\b|service unavailable|bad gateway|gateway timeout|model[ _-]?not[ _-]?found|unauthorized|\b401\b|\b403\b)/i

export function classifyModelFailure(input) {
  if (!input) return { unavailable: false, code: '', reason: '' }
  const parts = extractErrorParts(input) // 兼容 Error、字符串及运行时 attempt/turn/end 事件对象
  const combined = parts.filter(Boolean).join(' | ')
  if (!combined) return { unavailable: false, code: '', reason: '' }
  if (NON_ROUTABLE_RE.test(combined)) return { unavailable: false, code: '', reason: combined.slice(0, 200) }
  if (UNAVAILABLE_RE.test(combined)) {
    return { unavailable: true, code: 'MODEL_UNAVAILABLE', reason: combined.slice(0, 200) }
  }
  return { unavailable: false, code: '', reason: combined.slice(0, 200) }
}
```

---

## 8. 运维、可观测性与质量门禁体系

### 8.1 可观测性：拒绝盲调，一切靠结构化日志说话

主进程控制台日志没有统一结构，难以统计漏斗转化率。本系统把每一条关键决策拆分为独立的 JSONL 审计流：

| 日志文件 | 核心观测价值 |
|---|---|
| `logs/qq_chat/<chatKey>.jsonl` | 入站/出站完整归档，供分块逆扫查旧记录、重启交接卡兜底与热度预热。 |
| `logs/tool-calls.jsonl` | 工具名、参数、返回状态与耗时，排查工具误调第一入口。 |
| `logs/proactive-decisions.jsonl` & `proactive-sent.jsonl` & `proactive-outcomes.jsonl` | 完整串联「本地过滤 -> 初筛 -> 主模型决策 -> 实际发送 -> 群友是否回应」漏斗。 |
| `logs/wake-decisions.jsonl` & `skip-decisions.jsonl` | 量化每次唤醒原因与模型跳过理由。 |
| `logs/memory-injections.jsonl` | 记录激活话题域、共享话题、字面/向量/重排分数，回放调优记忆精准度。 |

同时，`log-retention` 插件每 6 小时自动巡检全部 JSONL，超期聊天记录按月 gzip 归档（`contacts(action="history")` 支持 128 KB 分块逆扫并在需要更早记录时按需读取 `.jsonl.gz` 归档），自动回收残留临时图与过旧备份，严禁触碰活跃记忆库、日记本、人设与已入库表情包。

### 8.2 四级自动化质量门禁

任何源码修改在提交前都必须跑通四级校验：

1. **部署与哈希一致性校验（`deploy` + `verify-deploy --check`）**：同步源码至运行副本，自动清理已退役插件目录，校验 105 个部署文件整包 SHA-256 严格一致。
2. **450 项安装与契约自检（`verify-install`）**：校验补丁锚点、工具面清单、压缩配置（含 `opsgate` 覆盖检查）、安全门与备份存在性。
3. **110+ 套分层生产回归门禁（`quality-gate`）**：按 `config/test-layers.json` 批量覆盖记忆遗忘/相关性、主动配额/初筛/弱提及、流式合批打断防自锁、跨会话中继、单次引用、存储守护、模型路由熔断与故障演练。
4. **运行包稳定测试（`run-stable`，77 项）**：直接面向已部署运行包执行端到端加载与核心不变量测试。

---

## 9. 生产踩坑速查表（避坑经验汇总）

以下 8 条均来自真实线上事故复盘，是同类 ChatBot 项目最容易反复踩中的深坑：

1. **未唤醒消息跑完所有 `before-turn` 钩子**：活跃群 98% 的入站消息不会唤醒模型。如果记忆检索、Rerank 或一次性提示插件漏写 `if ('wake' in ev && !ev.wake) return`，不仅会把本地 GPU Rerank 压爆超时，还会提前消耗 6 小时去重冷却和提醒额度。
2. **连续 `skip_reply` 引发的会话自我强化锁定**：热群长期只靠主动试探唤醒且模型连续选择 `skip_reply` 时，如果会话维护不统计主动跳过轮次，上下文会堆满几十轮“这轮不接”样本，后续无论群里聊什么模型都会模仿历史继续跳过。解法：连续 6 轮群主动跳过强制轮换清理。
3. **Overlay 配置被下游插件静默覆盖**：修改主包的上下文压缩阈值后迟迟不生效，排查发现下游工具门插件的同级 `cordis.patch.yml` 在加载顺序上覆盖了主包参数。解法：补丁脚本与自检必须同时校验两个包。
4. **流式合批写入空 `turnKey` 毒丸导致自锁**：无活跃流时写入合成记录，连发合批误判打断并置 `stop: true`，新回合首帧又因旧 `turnKey === ''` 继承了停发标记，造成连续被扣死。解法：无流不写合成状态，新回合启动立即显式登记并免疫空 `turnKey`。
5. **SQLite WAL 在 Windows 下直接打包失败**：活跃数据库不能直接 `Compress-Archive` 或 `cp` 备份，会触发文件共享冲突或损坏快照。解法：备份前先执行 `VACUUM INTO '<snapshot>'` 生成一致性快照，打包完成后删除临时快照。
6. **热重启后内存态间隔丢失**：主动私聊或冷却计算若仅读内存 `ChatState`，进程重启后间隔永远归零。解法：与持久化状态合并取较大值，重启时从日志尾部预热当周期配额。
7. **工具返回与上文截断提示污染检索查询**：群聊上文里附带的 `[更早 N 条未纳入，可调用工具回看]` 系统提示若未在记忆检索前剥离，会被当成用户对话关键词反复命中无关记忆。解法：所有系统注入标签统一在检索入口清洗。
8. **同一消息被显式参数与自动钩子双重引用**：把省略的 `reply_to` 提前转成 `0` 会误杀自动引用，不做去重又会重复引用。解法：严格区分 `null`（未传）与 `0`（显式不引），通过统一的 `claimQuote` / `hasQuoted` 在工具入口与出站终审两处去重。
