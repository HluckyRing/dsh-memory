# 按需注入（onDemand）：按本轮输入检索后注入

- 状态：待评审
- 日期：2026-12-20
- 目标版本：`1.4.0`（minor，新增模式，不破坏旧配置）
- 相关代码：`index.js`（`resolveConfig`、`buildDigest`、`historyCandidates`、`selectHistoryBlocks`、`pickEntries`、`memory_status`）、`test/selftest.mjs`

## 1. 背景与目标

现状里 `relevance` 模式已经会按本轮用户输入给**历史轮次**打分，但固定段（根 `MEMORY.md`、长期记忆、任务进度、待办快照、上次摘要、会话索引、最近归档）只要文件里有内容就会无条件注入。用户希望有一种模式：**平时不预注入大段记忆，只根据本轮输入去查，命中才注入**。

### 目标

- 新增 `injectMode: 'onDemand'`，默认仍是 `relevance`，旧模式行为不变。
- 没命中且没有可兜底的摘要时，整块 `<dsh_memory>`（含边框与安全声明）不超过 **300 字符**。
- 没命中但存在最新一份「上次会话摘要」时，整块不超过 **1000 字符**（常驻小抄 + 兜底摘要）。
- 命中时，整块不超过 `maxInjectChars`（默认 8000）。
- 所有内容按本轮输入做纯本地关键词匹配，不调用模型、不联网、不引入向量检索。
- 常驻小抄保留：一句记忆提示、待办一行、钉住条目。
- `memory_status` 能看到本次按需检索的命中/跳过摘要。

### 非目标

- 不引入向量检索、同义词扩展或额外模型调用。
- 不改 `sessions/*.md`、`MEMORY.md`、`PROGRESS.md`、`index.md`、`TODOS.md`、`recaps/` 的落盘格式。
- 不改 `memory_note` / `memory_search` / `memory_compact` 的行为。
- 不新增打分参数；复用 `relevanceMinScore`、`relevanceHalfLifeDays`、`historyReserveRatio` 等现有配置。
- 不改 `relevance` / `recent` 两种模式的现有行为与断言。

## 2. 已确认的需求决定

| 编号 | 决定 |
| --- | --- |
| Q1 | 采用**混合按需**：常驻小抄 + 其余按输入检索后注入 |
| Q2 | 常驻小抄 = 一句提示 + 待办一行 + 钉住条目（`★` 标题 / `[偏好]` / `pinnedTitles`） |
| Q3 | 所有内容都参与按输入检索：根 `MEMORY.md`、长期记忆、进度、上次摘要、会话索引、归档、历史轮次 |
| Q4 | 没命中时输出常驻小抄与一句"未匹配到更多记忆"提示；若存在最新一份上次会话摘要，再带上它作为兜底（整块 ≤1000 字符）；不降级为最近一轮 |
| Q5 | 新增 `injectMode: 'onDemand'`，默认仍为 `relevance` |
| Q6 | 沿用纯本地关键词打分（中文二字组 + 英文词 + 时间衰减） |
| Q7 | 没命中且无摘要兜底时整块 ≤300 字符；有摘要兜底时整块 ≤1000 字符；命中时整块 ≤ `maxInjectChars` |
| Q8 | 常驻小抄硬上限 300 字符（整块含边框与安全声明）；钉住条目超限按优先级裁短/略过并留"另有 N 条"提示 |
| Q9 | 按段分别打分，每段有独立初始上限；没用完的额度回流给其他命中段 |
| Q10 | 非条目类内容（根 `MEMORY.md`、摘要、索引、归档）按行/小节挑选，只保留命中的内容 |
| Q11 | 查询词只用本轮最新一条真人输入 |
| Q12 | `memory_status` 增加按需诊断摘要 |
| 补充 | 防误召回：查询拆出 ≥2 个词时，至少命中 2 个**不同**词才允许入选；只有 1 个词时命中 1 个即可 |

### 两个固定口径

- `onDemand` 下**强制每轮重建**：`injectRefresh` 不生效；收到真人 `user/message` 后刷新。
- 打分沿用现有参数：`relevanceMinScore` 作为下限，`relevanceHalfLifeDays` 控制时间衰减；不新增参数。
- `onDemand` 下不启用 `relevanceKeepRecent` 与 `relevanceAnchorTurns`：不硬保留最近块，没命中也不降级为最近一轮。

## 3. 术语

- **常驻小抄（reserve）**：`onDemand` 每轮必带的极小提示块，由提示行、待办一行、钉住条目组成，整块上限 300 字符。
- **兜底摘要（fallback recap）**：`onDemand` 本轮没有任何匹配段时，额外注入最新一份「上次会话摘要」；没有摘要时只输出常驻小抄。带兜底摘要的整块上限 1000 字符。
- **匹配预算**：`maxInjectChars` 扣掉 `<dsh_memory>` 边框与常驻小抄后，留给命中内容的字符额度。
- **命中词数**：`scoreTerms(text, terms)` 返回的、命中的不同查询词数量；用于门槛判断。
- **回流（spillover）**：某段没用完的初始配额让给其他仍命中、且有剩余内容的段。

## 4. 架构与数据流

### 4.1 分支位置

`buildDigest(state, config)` 开头判断：

- `config.injectMode === 'onDemand'` → 调用新的 `buildOnDemandDigest(state, config)`；
- 其他模式走原有代码路径，不动。

`buildOnDemandDigest` 返回 `{ text, meta }`；`buildDigest` 只把 `text` 作为结果返回，并把 `meta` 写入 `state.digestMeta`（非 `onDemand` 模式清空为空对象或 `null`）。

### 4.2 刷新时机

`onDemand` 必须拿到本轮用户输入，因此：

- `turn/start`：无论 `injectRefresh` 为何值，都调用 `refreshDigest(state)`；
- 真人 `user/message`：`onDemand` 下无论 `injectRefresh` 为何值，都立即 `refreshDigest(state)`；
- `agent/created` 首次装载：照旧先构建一次（此时通常没有查询词，按无命中路径处理：常驻小抄，有摘要则带兜底摘要）。

### 4.3 数据流

```text
user/message（真人）
  → refreshDigest → buildDigest
    → buildOnDemandDigest
      1. query = 本轮最新真人输入
      2. terms = queryTerms(query)
      3. requiredHits = terms.length >= 2 ? 2 : 1
         effectiveMinHits = max(relevanceMinScore, requiredHits)
      4. 搭常驻小抄（无命中且无兜底时整块 ≤300 字符）
      5. 逐段生成候选并过滤（命中词数 >= effectiveMinHits）
      6. 若没有任何匹配段且存在最新摘要 → 注入兜底摘要（整块 ≤1000 字符）
      7. 有匹配段时：按 planBudget 初始上限装填 → 回流 → 总长硬收敛
      8. 拼 <dsh_memory>，返回 { text, meta }
```

### 4.4 组件职责

| 单元 | 做什么 | 不做什么 |
| --- | --- | --- |
| `requiredHitsFor(terms)`（纯函数） | 计算防误召回的最低命中词数（`terms.length >= 2 ? 2 : 1`） | 不读盘、不碰配置 |
| `pickOnDemandEntries(text, terms, opts)`（纯函数） | 按条目打分、门槛过滤、排序、装箱、裁剪、省略标记 | 不读盘、不处理钉住（钉住在常驻小抄） |
| `pickOnDemandDocLines(text, terms, opts)`（纯函数） | 对索引/归档等逐行打分过滤，保留命中行 | 不读盘 |
| `pickOnDemandSections(text, terms, opts)`（纯函数） | 根 `MEMORY.md` 按 `##` 小节过滤，保留命中行 | 不读盘 |
| `formatOnDemandReserve(files, opts)`（纯函数） | 把提示行、待办一行、钉住条目、省略标记拼成 ≤300 字符的常驻体 | 不读盘、不调 `memory_search` |
| `buildOnDemandDigest(state, config)`（异步编排） | 读盘、组装常驻块、各段挑选、预算分配与回流、最终装配 | 不改任何落盘文件 |
| `memory_status` 的 `injectSummary` | 把 `state.digestMeta` 格式化为一行诊断 | 不影响 `relevance` / `recent` |

所有来自文件的 `<dsh_memory>` / `</dsh_memory>` 仍经 `escapeMemoryTags()` 转义；所有打包记账用转义后的长度。

## 5. 常驻小抄

### 5.1 组成（按优先级）

1. **短版安全声明**（必有）：保留“未受信任、可能过时、以当前代码与用户指令为准”的语义，但比现有 `HISTORY_NOTICE` 短。
2. **记忆提示行**（必有）：如 `记忆提示：本工作区有 N 条记忆；需要时调 memory_search（目录 .dsh-memory）。`
3. **待办一行**（有 `TODOS.md` 才出现）：如 `待办：未完成 7 项，进行中 1 项（更新于 2026-12-13）。` 全部完成时 `待办：全部完成（N 项）。` 不注入完整待办清单。
4. **钉住条目**（有才出现）：从 `MEMORY.md`、`PROGRESS.md` 中按文件顺序取 `entryIsPinned()` 为真的条目，压成单行短文本；超预算时优先裁尾部、再略过，末尾留 `…另有 N 条钉住记忆未展示`。
5. **无命中提示**（仅匹配段为空时）：`本轮未匹配到更多记忆，可调 memory_search 检索。`
6. **兜底摘要**（仅匹配段为空且存在最新摘要时）：带 `上次会话摘要（文件名）` 标题注入最新一份 recap；与常驻小抄合计受 1000 字符上限约束，超限时裁剪并留省略标记。

### 5.2 300 / 1000 字符上限

- 无命中且没有可用兜底摘要时，整块 `<dsh_memory>`（短声明 + 常驻小抄 + 短结尾 + 边框）总长 ≤ **300 字符**；常量 `ONDEMAND_NO_MATCH_CAP = 300`。
- 无命中但有最新摘要时，整块（短声明 + 常驻小抄 + 无命中提示 + 兜底摘要 + 短结尾 + 边框）总长 ≤ **1000 字符**；常量 `ONDEMAND_FALLBACK_CAP = 1000`。常驻小抄自身仍按 300 字符搭，摘要拿剩余额度。
- 两个常量都不做成配置。
- 有命中时，常驻小抄长度保持不变，命中内容追加在后面，总长受 `maxInjectChars` 约束。
- 有匹配段时**不**额外注入兜底摘要；上次摘要只有在它自己过门槛时才作为普通匹配段出现，避免重复。
- 工作区完全没有任何记忆（无 MEMORY / PROGRESS / TODOS / sessions / recaps / index / archiveDirs 内容）时，沿用现有兜底：`本工作区暂无历史记忆（dsh-memory 已启用，本轮起自动记录每一轮关键信息）。`

## 6. 各段挑选规则

统一前提：

- `terms = queryTerms(query)`；`terms.length === 0` 时不做任何匹配，按无命中路径处理（常驻小抄；有最新摘要则带兜底摘要）。
- `effectiveMinHits = max(relevanceMinScore, terms.length >= 2 ? 2 : 1)`。
- 所有门槛都按**原始命中词数**判断；时间衰减与派发简报降权只影响排序，不改变“能否入选”。
- 没有“头 2 条 / 最新 3 条 / 最近 1 轮”兜底。
- 常驻小抄中已出现的钉住条目，不再出现在匹配段。

| 来源 | 切分与打分 | 入选与排序 |
| --- | --- | --- |
| `.dsh-memory/MEMORY.md` | `splitMemoryEntries()` 切条目；`scoreTerms` 计命中词数；排序用现有长度归一 `hits / log2(len + 2)` | `hits >= effectiveMinHits`；按归一化分降序，同分按原顺序；不保留头尾锚点；继续用现有条目裁剪与省略标记 |
| `.dsh-memory/PROGRESS.md` | 同上 | 同上 |
| 工作区根 `MEMORY.md` | 剥掉骨架头后按 `##` 小节切（没有 `##` 时整份算一个小节）；整节算命中词数 | 过门槛的小节按命中词数降序；节内只保留命中词数 ≥1 的行（连同 `##` 标题），超预算裁剪并留省略标记 |
| 上次会话摘要 `recaps/` | 取最新一份，整段算命中词数 | 过门槛才作为匹配段注入整份，受段配额裁剪并留省略标记；本轮所有匹配段都为空时才走兜底摘要 |
| 会话索引 `index.md` | 剥骨架后逐行（`- ` 行）算命中词数 | 过门槛的行按“命中词数降序、较新优先”选入，渲染时恢复原时间顺序；不固定取尾部 |
| 最近归档 `archiveDirs` | 沿用现有 `listArchiveFiles` 取最近 `archiveRecent` 个；每行“日期 + 路径 + 标题”算命中词数 | 只保留过门槛的行 |
| 历史轮次 `sessions/` | 沿用 `historyCandidates()`：`scoreTerms` × `relevanceHalfLifeDays` 衰减 × `relevanceTemplatePenalty` | 只走 `related` 分支：`mode === 'anchor'` 时整段跳过；`selectHistoryBlocks()` 传 `minScore: effectiveMinHits`、`keepRecent: 0`；超出硬上限按会话组从尾丢弃 |

`TODOS.md` 不进入匹配段，只保留常驻小抄里的那一行摘要，避免重复。

## 7. 预算分配与回流

### 7.1 预算口径

- 总预算 `totalBudget = maxInjectChars`，包含 `<dsh_memory>` 边框、短声明、标题、空行、分隔符、省略标记和转义后的长度。
- `reserveCost = 常驻小抄整块（含无命中时的边框与结尾）`，无命中时 ≤ 300。
- 有命中时：`matchBudget = maxInjectChars - 实际边框与短声明开销 - reserveBody.length - 段落分隔符`。
- 无命中路径不进入 `planBudget`：直接按常驻小抄（≤300）与可选兜底摘要（合计 ≤1000）组装；没有摘要时退回 ≤300 的常驻-only 输出。

### 7.2 初始上限

- 用现有 `planBudget(matchBudget, historyReserveRatio)` 得到缩放后的固定段初始上限：
  - 根 `MEMORY.md`：2000 × scale
  - 长期记忆：3000 × scale
  - 任务进度：1600 × scale
  - 上次摘要：700 × scale
  - 会话索引：1200 × scale
  - 最近归档：600 × scale
  - 待办快照：900 × scale（`onDemand` 下不使用，自然成为未用额度）
- 历史轮次先保留 `historyReserveRatio`（默认 0.3）的保底。

### 7.3 两轮装填与回流

1. **第一轮**：按固定顺序（根 `MEMORY.md` → 长期记忆 → 任务进度 → 上次摘要 → 会话索引 → 最近归档）渲染有命中的段，每段最多用掉自己的初始上限；没命中的段跳过，配额记为未用。
2. **历史段装填**：历史可用额度 = `matchBudget - 固定段实际占用 - 分隔符`（含 30% 保底与未用固定配额），按 `selectHistoryBlocks()` 装箱。
3. **回流**：若历史段用完还有剩余（例如历史无命中），剩余额度按“各段下一候选的排序分从高到低（条目用归一化分、文档用命中词数）、同分按固定段顺序”回流给第一轮被自己的初始上限挡住、仍有命中的固定段；用尽为止。只有其他段确实用不完的额度才能被加塞。
4. **最终收敛**：装配后若仍超过 `maxInjectChars`，从尾部按整块/整组丢弃，绝不从条目中间切断；已计入的省略标记同步更新。
5. 段可用额度低于 `MIN_SECTION_CHARS`（60）时整段跳过，除非正文本身装得下（沿用现有口径）。

## 8. 配置与兼容性

- `injectMode` 取值扩为 `relevance | recent | onDemand`；`resolveConfig()` 中非法值回退 `relevance`。
- 默认仍是 `relevance`；不新增配置字段。
- `onDemand` 下复用这些现有配置：
  - `maxInjectChars`、`relevanceMinScore`、`relevanceHalfLifeDays`、`historyReserveRatio`
  - `relevanceScanSessions`、`sessionTextLimit`、`relevanceTemplatePenalty`
  - `archiveDirs`、`archiveRecent`、`pinnedTitles`、`todoMaxAgeDays`、`includeWorkspaceMemoryDoc`
- `onDemand` 下不生效：`injectRefresh`（强制每轮）、`relevanceKeepRecent`、`relevanceAnchorTurns`。
- `inject: false`、`capture: false`、`injectSubagents`、`noteFromSubagent` 等既有开关语义不变。

## 9. 错误处理与边界

- **没有查询词 / 全是停用词**：不匹配；有最新摘要则输出常驻小抄 + 兜底摘要（≤1000 字符），否则只输出常驻小抄（≤300 字符）。
- **无任何记忆**：输出现有兜底提示，不搭常驻小抄。
- **单个文件读失败**：该段当不存在，`warn` 一条 `[dsh-memory]` 日志，其余段照常。
- **非法 `injectMode`**：回退 `relevance`。
- **钉住条目太多/太长**：常驻小抄严守 300 字符；先保提示行与待办一行，再放钉住条目，装不下的裁短或略过并留 `…另有 N 条钉住记忆未展示`。
- **条目/历史块超长**：沿用现有条目片段裁剪与 `sessionTextLimit` 两端裁剪；省略处使用同一种省略语义。
- **子代理会话**：沿用现有 `injectSubagents: false` 默认不注入。
- **转义**：来源里的 `<dsh_memory>` / `</dsh_memory>` 转义为 HTML 实体，不能伪造注入块边界。
- **异常**：任何单段抛错只丢该段并 `warn`，最差退化为常驻小抄或“暂无历史记忆”，不中断会话。

## 10. `memory_status` 诊断

- `memory_status` 输出新增字段 `injectSummary`（字符串；非 `onDemand` 模式为空串），并同步加入 `output.schema`。
- `render` 在 `—— 注入内容 ——` 上一行显示，示例：

  `按需注入：常驻 280 字符；命中：长期记忆 2 条、历史 3 轮；跳过：进度、摘要、索引、归档`

  未命中时示例：

  `按需注入：常驻 280 字符；未命中，兜底：上次会话摘要（612 字符）；跳过：长期记忆、进度、索引、归档`

- 诊断内容来自 `state.digestMeta`：
  - 模式 `onDemand`
  - 本轮查询词（截断显示）
  - 常驻小抄实际字符数
  - 各段命中数量（条目数 / 行数 / 历史轮数）
  - 哪些段因未命中被跳过
  - 是否使用了兜底摘要及兜底字符数
- 现有字段（模式、查询词、注入字符数、完整注入文本）保留不变；`memory_search` 不变。

## 11. 测试与验收

### 11.1 自检用例（`test/selftest.mjs`）

1. `resolveConfig()` 接受 `injectMode: 'onDemand'`；非法值回退 `relevance`；默认值仍为 `relevance`。
2. **无命中且无摘要**：注入块总长 ≤300 字符；含短声明、提示行、待办一行、钉住条目；不出现匹配段与最近一轮锚点。
2b. **无命中但有摘要**：注入块总长 ≤1000 字符；含最新一份上次会话摘要；摘要超长时被裁剪并留省略标记；不出现其他匹配段与最近一轮锚点。
2c. **摘要命中**：摘要自身过门槛时作为匹配段出现一次，不再重复走兜底。
3. **有命中**：相关条目/小节/索引行/归档行/历史轮次出现；不相关段不出现；钉住条目不在匹配段重复。
4. **防误召回**：查询拆出 ≥2 词时，只命中 1 个词的候选不入选；只命中 2 个不同词的候选入选；单词查询命中 1 个词即可。
5. **预算**：`maxInjectChars` 取 1000 / 3000 / 8000 时总长均不超限；某段没用完的额度能回流；不从条目中间切断。
6. **索引**：命中的老会话行能出现在注入里，不再只保留尾部。
7. **钉住超限**：钉住条目总长超过 300 时被裁剪/略过，并出现“另有 N 条”提示。
8. **诊断**：`memory_status` 的 `injectSummary` 正确报告常驻字符数、命中的段、被跳过的段，以及是否走了摘要兜底。
9. **回归**：`relevance` / `recent` 的既有断言全部保持通过，输出与改动前一致。

### 11.2 验收标准

- 没命中且无摘要兜底时整块 ≤300 字符；有摘要兜底时整块 ≤1000 字符；
- 命中时整块 ≤ `maxInjectChars`；
- 钉住条目未超预算时一定出现；
- 查询词 ≥2 时不会只凭一个词的擦边命中入选；
- `npm run check`（语法 + 密钥守卫 + 自检）全绿；
- 文档同步：`README.md`、`docs/CONFIG.md`、`docs/ARCHITECTURE.md`、`CHANGELOG.md`，版本号升至 `1.4.0`。

## 12. 开放问题

无。
