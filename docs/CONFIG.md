# 配置手册 · dsh-memory

插件行 id 是 `dsh-memory`。所有字段都是可选的，缺省值来自 `cordis.patch.yml`。

## 怎么改

**不要**改本仓库的 `cordis.patch.yml`（那是默认值，升级会被覆盖）。在 profile 的 `cordis.patch.yml` 里写一条**同名行**覆盖 `config` 即可：

```yaml
- id: dsh-memory
  name: dsh-memory
  config:
    maxInjectChars: 12000
    injectMode: recent
```

- 文件位置：`<DSH_HOME>/profiles/<profile>/cordis.patch.yml`（Windows 默认 `C:\Users\<你>\.dsh\profiles\desktop\cordis.patch.yml`）。
- 改完需要重载 / 重启 Harness 才会生效。
- 只覆盖想改的字段，其余沿用默认值。

## 字段

| 字段 | 类型 | 默认 | 取值范围 | 说明 |
| --- | --- | --- | --- | --- |
| `dirName` | string | `.dsh-memory` | 工作区内相对路径（可含子目录） | 记忆目录名，相对工作区根。绝对路径、盘符或含 `..` 的逃逸写法会被忽略并回退默认值。一般不需要改 |
| `capture` | boolean | `true` | — | 是否逐轮自动记录。关掉后只剩工具与注入 |
| `inject` | boolean | `true` | — | 是否把记忆注入会话上下文。关掉后只写不读 |
| `captureSubagents` | boolean | `false` | — | 是否记录**子代理**会话的逐轮日志。子代理只写自己的 `sessions/*.md`；三类工作区级产物（`index.md` / `recaps/` / `TODOS.md`）在任何路径下都不写（逐轮记录 / 会话摘要 / 待办快照 / 索引重建四处判据一致，重建时还会按日志头部的 `- 归属：subagent` 标记跳过该文件并清掉索引里已有的旧行）。**全新的记忆目录骨架仍可能由首次装载创建**（`ensureRoot()` 对 root 与子代理都跑）。判定只认会话记录里自带的 `origin` / `parentSession` / `delegationDepth`；拿不到显式标记时一律按 root（失败方向故意不对称：宁可多记噪音，不静默丢根会话）。**清理依赖日志仍在**：重建时用来判"这一行属于子代理"的 `subagentKeys` 由扫描 `sessions/*.md` 建立，所以一旦手工删掉了那个子代理日志，索引里它残留的那条行就再没有证据可依、会永久留存（要清就手工删掉那一行）。 |
| `injectSubagents` | boolean | `false` | — | 是否也向子代理会话注入记忆上下文（默认关，省 token；子代理默认也不记录） |
| `noteFromSubagent` | string | `tag` | `tag` \| `block` | 子代理调用 `memory_note` 时的处理（非法/缺省值回退 `tag`）：`tag`（默认）在该条正文最末追加 `（subagent）` 标记——位于 `reason` 的 `（依据：…）` 之后、整行最末；无 `reason` 直接跟在正文后；无 `title` 同理；标记不含冒号，不改变 `title` 键、`NOTE_TITLE` / `noteHygiene` 解析与 `titleNormalized` 返回值。`block` 直接抛错 `memory_note from subagent is blocked by noteFromSubagent=block`，不写盘（在解析出会话状态之后、任何 note 文件读写之前判定）。**判定口径：`state.isRoot === false`**（与归属门控同一判据：`origin: 'subagent'` / `parentSession` 非空 / `delegationDepth > 0` 任一显式标记；缺失标记按 root）。root 调用不受影响、照常写入且不追加标记 |
| `scaffoldDocs` | boolean | `true` | — | 新工作区自动创建 `MEMORY.md` / `PROGRESS.md` 骨架（只补缺失文件，绝不覆盖已有内容） |
| `includeWorkspaceMemoryDoc` | boolean | `true` | — | 是否把工作区根目录既有的 `MEMORY.md` 一并注入（给已经有自己约定的项目用） |
| `pinnedTitles` | string[] | `[]` | 字符串数组，最多 50 项 | 额外钉住的条目标题（**精确匹配**，不是前缀）：标题等于其中某项的条目在注入时占独立槽（不占头尾锚点与 `scoreLimit`、不参与打分竞争），`memory_compact` 归档时也会保留。归一化：非数组 → `[]`；只留字符串；每项 `collapse()` 折叠空白；折叠后为空丢弃；去重（保留首次出现顺序）；最多 50 项。与「标题以 `★` 开头」「kind 为 `[偏好]`」并列；后两者无需配置 |
| `injectMode` | string | `relevance` | `relevance` \| `recent` \| `onDemand` | 注入策略：`relevance` 按本轮问题给历史段打分、固定段照常注入；`recent` 固定取最近会话；`onDemand` 全量按需检索（常驻小抄 + 命中才注入，见下方「onDemand 模式」）。 |
| `maxInjectChars` | number | `8000` | 1000–60000 | 注入内容总上限（字符）。预算先切出 `historyReserveRatio` 的历史保底，其余按固定段配额表等比缩放；段落没吃满的额度回流给历史段。历史段超限时按模式收敛：`relevance` 由选块器按相关度名次装箱，超硬上限时按**会话组**从尾丢弃并提示可用 `memory_search` 检索；`recent` 在本字段剩余的历史额度内做**两端裁剪**（`clipDoc`），发生裁剪时同样留下「更多历史记录已省略」标记。**总长严格不超过这个值**（含所有边界、标题与省略标记） |
| `historyReserveRatio` | number | `0.3` | 0–0.8 | 注入预算中给"相关历史轮次"留的保底比例。固定段落（两个 MEMORY / PROGRESS / TODOS / recap / index / 归档）按配额表等比缩放，剩余额度全给历史段。设 `0` = **历史段不再有保底**，只吃固定段落没用完的额度（额度真被吃满时历史段仍是 0，这一点与旧行为一致，但不再保证为 0）。 |
| `recentSessions` | number | `2` | 0–10 | `recent` 模式：注入最近几个历史会话 |
| `recentTurns` | number | `3` | 1–10 | `recent` 模式：每个历史会话注入最近几轮 |
| `relevanceScanSessions` | number | `20` | 1–200 | `relevance` 模式：最多扫描多少个会话文件 |
| `relevanceKeepRecent` | number | `1` | 0–5 | `relevance` 模式：无条件保留的最近轮次块数量，保证上下文连贯。**语义变更（1.3.0）：仅当该块通过 `relevanceMinScore` 门槛时才无条件保留**；`0` = 不保留锚点。注意 `0` **不是**旧行为回退：要恢复旧口径（零分块也可能入选、最近块无条件保留）需同时设 `relevanceMinScore: 0` **且** `relevanceKeepRecent: 1` |
| `relevanceHalfLifeDays` | number | `30` | 0–3650 | `relevance` 注入打分与 `memory_search` 的时间衰减半衰期（天）；`0` = 不衰减。注入侧老块权重 = 命中数 × 0.5^(年龄天数 / 半衰期)；`memory_search` 侧用同一个 `decayFactor()` 乘在逐行命中分与跨文件排序键上（按文件 mtime 计的年龄）。 |
| `relevanceMinScore` | number | `1` | 0–50 | `relevance` 模式：命中块入选的分数门槛（`score >= 门槛` 才允许入选；过滤由 `selectHistoryBlocks()` 统一施加，`historyCandidates()` 只拿它判分支）；`0` = 旧行为（零分块也能入选，回退开关）。门槛高于所有候选的分数时降级到锚点分支（最近 `relevanceAnchorTurns` 轮照常注入），不会把历史段静默清空 |
| `relevanceTemplatePenalty` | number | `0.25` | 0–1 | `relevance` 模式：派发简报类轮次块的降权系数。块首条 `- 用户：` 行命中 `BRIEF_PATTERN`（任务板/子代理派发的简报原文）时，有效分 = 衰减分 × 该系数；`1` = 关闭降权。只降权不删除 |
| `relevanceAnchorTurns` | number | `1` | 0–10 | 无命中时（含「有命中但全部低于 `relevanceMinScore`」的情形）注入最近几轮作锚点（标题降级为 `## 最近历史记录（按时间）`）；`0` = 历史段整段不注入 |
| `injectRefresh` | string | `turn` | `turn` \| `session` | 注入刷新时机：`turn` 每轮重建（相关度跟随本轮问题）；`session` 会话开始构建一次（省重算、利于 prompt 前缀缓存，但相关度不随本轮问题变化）。**注意**：`session` 时历史段查询为空，`relevance` 模式因此恒走 anchor 分支，历史段恒为最近 `relevanceAnchorTurns` 块（默认 1）；需要更多上下文时建议同时调大该值 |
| `archiveDirs` | string[] | `[]` | 工作区内相对目录，最多 5 个 | 人工归档目录（如 `["docs/session-log"]`）：注入“最近归档”（文件名 + 标题）并纳入 `memory_search`；绝对路径与含 `..` 的写法会被忽略 |
| `archiveRecent` | number | `3` | 1–10 | “最近归档”注入的文件数 |
| `todoMaxAgeDays` | number | `7` | 0–365 | `TODOS.md` 快照超过这么多天就不再原文注入，只留一行「已过期」提示；`0` = 任何带更新时间的快照都算过期。全部 `[x]` 时无论多新都只留一行「已全部完成」。 |
| `compactThresholdChars` | number | `12000` | 0–1000000 | `memory_compact` 的字符触发阈值：`MEMORY.md` / `PROGRESS.md` **各自判断**，按文件全文 `string.length`，**严格大于**该值才触发条目归档；`0` = 不按字符触发。与 `maxInjectChars` 无关 |
| `compactThresholdEntries` | number | `40` | 0–10000 | `memory_compact` 的条目数触发阈值（`- ` 开头的条目数，两文件各自判断），**严格大于**才触发条目归档；`0` = 不按条数触发 |
| `sessionMaxAgeDays` | number | `30` | 0–3650 | `memory_compact` 清理 `sessions/` 超龄日志的天数：`now - mtime > 天数 × 86400000` 才算超龄；`0` = 不清理 sessions（不读写 `recaps/`） |
| `userTextLimit` | number | `500` | 80–4000 | 单条用户文本记录上限（字符） |
| `assistantTextLimit` | number | `700` | 80–8000 | 单条助手文本记录上限（字符） |
| `sessionTextLimit` | number | `900` | 120–8000 | 注入时每个历史会话块的上限（字符） |
| `fallbackDir` | string | `''` | 绝对路径或空 | 工作区不可写时的备用目录；留空 = `~/.dsh/dsh-memory/<工作区名>-<hash>` |

数值字段会被夹在给定区间内（整数走 `clampInt`，`relevanceTemplatePenalty` 这类浮点走 `clampFloat`），非法值回退默认值，不会让插件起不来。

## 注入截断策略

- `.dsh-memory/MEMORY.md` / `PROGRESS.md` 超过段额度时按**条目**挑选：保留开头锚点（MEMORY 2 条；PROGRESS 不保头部）与最新 3 条，再加按本轮问题打分最高的几条（MEMORY 3 条 / PROGRESS 2 条）。打分做**条目级长度归一**：`scoreTerms(entry, terms) / Math.log2(entry.length + 2)`（`terms` 为空记 0；`scoreTerms()` 本身的契约不变），同样命中词数时短条目不再输给长条目；`ranked` 与剔除顺序都按归一化分，同分按 index 升序。**钉住条目**（标题以 `★` 开头 / kind 为 `[偏好]` / 标题精确命中 `pinnedTitles`；标题口径为 `] ` 之后到第一个 `：` 之间、trim 后比较）先进入 `chosen` **独立槽**：不占 `keepHead` / `keepTail` / `scoreLimit`，也不进入 `ranked` 与 `scoreTerms` 竞争，因此无关键词命中也会注入。整条装不下时先按**份额**把每条裁成片段（命中条目把窗口对准命中词，保证片段里看得见关键词）；份额短于 80 字符才按「非锚点非钉住的打分条目（归一化分低的先走）→ 非钉住尾锚点（越旧越先走）→ 非钉住头锚点（越靠后越先走）→ 钉住条目（index 降序，越靠前留到最后）」的顺序整条剔除——钉住条目在极端预算下仍可被份额裁剪或最后剔除，`charLimit` 硬上限不破。**渲染方向**：文件本身保持追加式时间正序（写入与同名覆盖仍把新条目写到末尾，不迁移旧文件），注入块里 `.dsh-memory/MEMORY.md` / `PROGRESS.md` 的条目按**新→旧**输出（`pickEntries(..., newestFirst: true)`）：只反转渲染顺序（省略标记一起翻转），`keepHead` / `keepTail` / 打分 / 剔除顺序与 `omitted` 计数一律不变；整份装得下时同样倒序（此时首个条目前的用户手写非条目行留在最前）。`onDemand` 的匹配条目按相关度排序，不参与倒序。被跳过的条目合并成 `…（另有 N 条记忆未注入，可用 memory_search 检索）…` 标记。段内**只有这一种省略标记**（渲染结果不再叠 `中间内容已省略`），段落长度严格不超过该段可用额度（标记也算在里面）。工作区根 `MEMORY.md` 先剥掉插件生成的 `> 由 … 维护：` 行与首个 H1 标题（`##` 章节与**用户手写的引用行**保留），仍超限时保留**开头 + 最新部分**（中间省略处带 `…（中间内容已省略，完整内容可用 memory_search 检索）…` 标记）。
- 历史轮次块超过 `sessionTextLimit` 时单块保留**两端**：轮次标题 + 用户要点，以及助手结论 / 错误 / 状态。历史段的预算收敛按模式不同：`relevance` 模式由 `selectHistoryBlocks()` 按相关度名次贪心装箱，放不下时残量 ≥ `MIN_HISTORY_TAIL`（200）才 `clipTail` 收尾，否则整块放弃，超硬上限时按**组**从尾丢弃；`recent` 模式按 `historyLimit` 用 `clipDoc` 做**两端裁剪**（保留最早与最新两端），裁剪时留下「更多历史记录已省略」标记。
- 被省略的内容仍可用 `memory_search` 检索原始文件；注入块内来自文件的 `<dsh_memory>` / `</dsh_memory>` 会被转义成 HTML 实体，不能伪造块边界。

## `memory_search` 检索口径

- **扫描范围**：工作区根 `MEMORY.md`（`includeWorkspaceMemoryDoc` 开启且存在时）、`.dsh-memory/MEMORY.md` / `PROGRESS.md` / `TODOS.md`、**内部 `archive/*.md`（无条件扫描，不需要配置 `archiveDirs`）**、`recaps/*.md`、外部 `archiveDirs` 文件、`sessions/*.md`。展示路径用 `displayPath`（工作区内相对路径，如 `.dsh-memory/archive/memory-2026-10.md`）。
- **两层文件顺序**：先精修层（根 `MEMORY.md` → `.dsh-memory/MEMORY.md` → `PROGRESS.md` → `TODOS.md` → `.dsh-memory/archive/*.md` → `recaps/*.md` → 外部 `archiveDirs`），再会话层（`sessions/*.md`）。层间顺序固定：**即使某个会话文件的 fileKey 更高，精修层仍整体排在前面**；层内仍按「该文件最高行分」降序（差 `< 1e-6` 视为同分并保持发现顺序）；两层拼接后再做每轮每文件一条的 round-robin。这样 50 个会话文件不会把 `MEMORY.md` / `PROGRESS.md` / 归档 / recaps 摊薄。
- **拆词**：查询用 `queryTerms()` 拆成「中文相邻二字组 + 英文词」（已小写、去停用词）；拆不出词（纯停用词）时退回 `collapse(query).toLowerCase()` 作为唯一 term。
- **命中与打分**：行（小写后）包含任意一个 term 即命中；逐行分 = `命中不同词数 × 2 + (全中 ? 1 : 0) + 位置加权(0–0.5)`，再乘文件 mtime 的 `decayFactor(mtime, now, relevanceHalfLifeDays)`（`0` = 不衰减，见字段表 `relevanceHalfLifeDays`）。
- **排序**：同一文件内按分数降序、同分按原始行号升序；多文件在**各自层内**按「该文件最高行分」降序（不含位置加权，差 `< 1e-6` 视为同分并保持原文件发现顺序），两层拼接后再按每轮每个文件取一条的 round-robin 分配，直到 `limit`。
- **返回**：`matches`（`file` / `line` / `text`，片段围绕最早出现的命中词）、`truncated`、`totalMatches`、`files`（`file` / `hits`，hits 之和 = `totalMatches`）、`dir`；`limit` 默认 20、上限 50，只影响返回条数，不影响 `totalMatches` 与 `truncated`。

## `memory_compact` 归档与清理口径

- **仅 root 会话可调用；子代理调用会抛错**：`memory_compact` 会写工作区级产物（创建 `recaps/`、删除 `sessions/*.md`），只允许 root 会话调用；子代理（`state.isRoot === false`）调用时在 `compactMemoryState()` 之前直接抛错（`memory_compact is root-only: subagent sessions must not modify workspace-level artifacts`），不产生任何写盘副作用。
- **条目触发**（`MEMORY.md` 与 `PROGRESS.md` 各自判断）：`(compactThresholdChars > 0 && fileChars > compactThresholdChars) || (compactThresholdEntries > 0 && entryCount > compactThresholdEntries)`；全部**严格大于**才触发，`fileChars` 是文件全文 `string.length`，`entryCount` 是以 `- ` 开头的条目数；两个阈值都为 `0` 时不归档条目。阈值未触发或没有可归档条目时不改写文件。
- **保留判据**（满足任一即留在活动文件）：① 月份 == 当前月（`now` 本地年月）；② 月份晚于当前月（未来时间）；③ 解析不到时间戳（条目首行需匹配 `- YYYY-MM-DD HH:mm:ss `，也容忍 `- YYYY-MM-DD `）；④ 条目内容含 `当前状态`（标题或正文）；⑤ kind 标签为 `[偏好]`；⑥ 标题以 `★` 开头（标题按 `] ` 之后到第一个 `：` 之间取，与 `NOTE_TITLE` 同语义）；⑦ 标题非空且精确等于 `pinnedTitles` 中某一项（`pinnedTitles` 缺省 `[]` 时该项不生效，行为与旧调用一致）。其余早于当前月的条目原样移入归档。
- **归档文件**：`.dsh-memory/archive/memory-YYYY-MM.md` / `progress-YYYY-MM.md`。新建时带头 `# 记忆归档 · MEMORY · YYYY-MM`（PROGRESS 同理）+ 空行；已有归档只追加、不重写头。被归档条目原样保留标题行与手工续行；活动文件保留原骨架 / 表头 / 非条目行与所有保留条目（被归档条目连同续行整体移除），结尾保持单个换行。
- **返回**：`{ ok, archivedEntries, archivedFiles, sessionsArchived, sessionsKept }`。`archivedEntries` = 本次归档条目总数；`archivedFiles` = 本次触碰的归档文件展示路径（去重，顺序固定为 memory 月份升序 → progress 月份升序）；`sessionsArchived` = 本次删除的超龄会话日志数；`sessionsKept` = 超龄但因无法生成 recap（如无 `- 用户：` 行）或写盘/删除失败而保留原文件的日志数（新鲜会话不计入）。
- **sessions 清理**（仅 `sessionMaxAgeDays > 0`）：`listSessionFiles(sessions/)` 中 `now - mtime > sessionMaxAgeDays × 86400000` 的日志超龄。目标 recap 为 `recaps/<与会话日志同名>.md`：
  - 已存在且非空 → **不覆盖**，直接删除原会话日志；
  - 不存在（或为空）→ 从日志生成确定性 recap 后删除原日志：`# 会话摘要 · <日期>`、`- 会话：<id>`、`- 轮数：N；状态：已归档（memory_compact）`、`- 首问：…`、`- 末问：…`、`- 最后结论：…`（有则写）、`- 来源：sessions/<name>`；
  - 无任何 `- 用户：` 行 / 无有效轮次 → 跳过（保留原文件、计 `sessionsKept`），不写空 recap；
  - 写 recap 或删原日志失败 → 保留原文件并计 `sessionsKept`，不中断整次压缩；
  - 绝不删除或覆盖任何已有 recap；`recaps/` 不存在时按需创建。
- **并发**：活动文件、归档文件与 recap 写盘沿用 `withPathLock(path, ...)` 串行 + `writeFileAtomic` 原子替换；归档目录 / `recaps/` 写入前 `mkdir(..., { recursive: true })`。

## `memory_status` 健康面板口径

- **字符数**：`memoryChars` / `progressChars` / `rootMemoryChars` 是文件全文的 `string.length`（缺失为 0）；`memoryBytes` / `progressBytes` 保留 UTF-8 字节数。
- **最近更新天数**：`lastUpdateDays: { memory, progress, rootMemory }`，整数天 = `max(0, floor((now - t) / 86400000))`（`now` 每次调用只取一次）；**文件缺失/不可读为 `-1`**（`output.schema` 只用基础类型，不用 `null`）。`MEMORY.md` / `PROGRESS.md` 从文件末尾向前找最后一条 `- YYYY-MM-DD HH:mm:ss ` 条目时间（本地时间解析，与 `todoSnapshotForDigest()` 同口径），找不到则退回该文件 mtime；`rootMemory` 直接用工作区根 `MEMORY.md` 的 mtime。
- **告警**（`warnings`，顺序固定）：根 `MEMORY.md` / `MEMORY.md` / `PROGRESS.md` 超过 `planBudget(maxInjectChars, historyReserveRatio)` 里对应段（`rootMemory` / `memory` / `progress`）的**缩放后配额**（随 `maxInjectChars` / `historyReserveRatio` 缩放，不硬编码 8000 / 0.3 / 2000——根段与其它段同一 scale，与 `buildDigest()` 的段配额同源（实际注入还会扣 `<dsh_memory>` 边框开销、裁剪边界略早于该配额）；`includeWorkspaceMemoryDoc: false` 时根文件不进注入、不产生根告警，字段照常返回；文案含文件名与配额数字）→ `TODOS.md` 快照年龄超过 `todoMaxAgeDays`（优先解析 `- 更新：`，解析不到退回 mtime；文件缺失/空不告警；文案含 `TODOS.md` 与“过期”）→ 同名键重复（沿用 `notes` 的重复键文案）。所有阈值都是**严格大于**才告警，等于阈值不告警。
- **render**：既有行与原文案保留；字节行补字符数、另起一行「最近更新：… N 天前」（`-1` 显示「缺失」），仅当 `warnings` 非空时在末尾追加一行 `⚠ 健康提示：…`（多条以 `；` 连接），无告警不显示该行。

## onDemand 模式

- **常驻小抄**：每轮必带，由一句记忆提示、待办一行摘要、钉住条目（`★` 标题 / `[偏好]` / `pinnedTitles`）组成；无命中且无摘要兜底时整块 `<dsh_memory>` ≤ 300 字符（常量 `ONDEMAND_NO_MATCH_CAP`，不可配）。钉住条目按**新→旧**收集（`memoryEntries` 整组先于 `progressEntries`，组内倒序）：预算不够时从最旧的开始裁，被略过的条数写进 `…另有 N 条钉住记忆未展示`。
- **兜底摘要**：本轮所有匹配段都为空且存在最新一份 `recaps/` 摘要时，注入该摘要；整块 ≤ 1000 字符（常量 `ONDEMAND_FALLBACK_CAP`）。有任意匹配段时不额外塞兜底摘要；摘要自己过门槛时作为普通匹配段出现一次。
- **门槛**：所有来源按原始命中词数判断；`effectiveMinHits = max(relevanceMinScore, terms.length >= 2 ? 2 : 1)`。查询拆出 ≥2 个不同词时至少命中 2 个不同词才入选，只有 1 个词时命中 1 个即可。时间衰减 `relevanceHalfLifeDays` 与派发简报降权只影响排序。
- **挑选粒度**：`MEMORY.md`/`PROGRESS.md` 按条目（排除已在常驻小抄里的钉住条目）；根 `MEMORY.md` 按 `##` 小节并只留命中词数 ≥1 的行（仅标题命中、正文没有命中行的小节整节跳过，不输出裸标题）；`index.md`/归档只对 `- ` 行打分（索引过门槛的行按「命中词数降序、较新优先」选入并恢复原时间顺序渲染，归档保持新→旧）；历史轮次复用 `historyCandidates()` + `selectHistoryBlocks()` 但 `keepRecent: 0` 且不走 `anchor` 分支。
- **预算**：匹配预算 = `maxInjectChars` 减去边框与常驻小抄；固定段初始上限由 `planBudget(matchBudget, historyReserveRatio)` 缩放；固定段没用完的额度给历史段，历史段没用完的额度按下一候选分数回流给被初始上限挡住的固定段；总长严格 ≤ `maxInjectChars`。
- **固定口径**：`onDemand` 强制每轮重建（`injectRefresh` 不生效）；不启用 `relevanceKeepRecent` / `relevanceAnchorTurns`；不新增打分参数；`memory_status` 的 `injectSummary` 报告常驻字符数、命中段、跳过段与是否走摘要兜底。

```yaml
- id: dsh-memory
  name: dsh-memory
  config:
    injectMode: onDemand
    maxInjectChars: 4000
```

## 典型组合

### 1. 长项目，历史很多

```yaml
- id: dsh-memory
  name: dsh-memory
  config:
    injectMode: relevance
    relevanceScanSessions: 50
    maxInjectChars: 12000
```

同样的字符预算装更相关的历史；扫描 50 个会话文件仍是纯本地读文本，开销可以忽略。

### 2. 会话之间强连续，想完全可预测

```yaml
- id: dsh-memory
  name: dsh-memory
  config:
    injectMode: recent
    recentSessions: 3
    recentTurns: 5
```

### 3. 只记录不注入（当审计日志用）

```yaml
- id: dsh-memory
  name: dsh-memory
  config:
    inject: false
```

### 4. 关掉自动记录，只用 `memory_note` 手动记

```yaml
- id: dsh-memory
  name: dsh-memory
  config:
    capture: false
    scaffoldDocs: true
```

### 5. 记忆放到工作区之外

```yaml
- id: dsh-memory
  name: dsh-memory
  config:
    fallbackDir: 'D:\dsh-memory-store'
```

## 记忆目录的文件约定

| 文件 | 内容 | 谁写 |
| --- | --- | --- |
| `MEMORY.md` | 长期事实 / 决定 / 偏好 | `memory_note`（`kind` = note/fact/decision/preference）或人手改 |
| `PROGRESS.md` | 任务进度 / 错误 / 待办 | `memory_note`（`kind` = progress/error/todo）或人手改 |
| `archive/{memory,progress}-YYYY-MM.md` | `memory_compact` 的月度归档（旧条目原样保留，含标题行与手工续行；仍被 `memory_search` 扫描） | 插件 `memory_compact` 自动追加（不重写已有内容与归档头） |
| `index.md` | 会话索引（日期 + **会话短 id（slug）** + **完整会话 id** + 首条用户输入摘要；完整 id 才是主键，slug 是历史遗留的第二标识。新写入的行必带完整会话 id；极老的行在对应日志已不存在时可能只有 slug，那种行不会被自动修复，只能手工删掉那一行；这类孤儿 slug 行对应的会话若后来结束并写了 recap（索引行按完整 id 升级），索引里会看到两行（一行无 id、一行带 id），插件不会自动收拾，手工删掉无 id 那行即可）。**整份由插件重建**：以完整会话 id 为键、按会话开始时间升序重写，手工加进去的行会被丢弃 | 插件自动维护（**会话首轮落盘** + **会话结束**时按需重建；装载路径只在同一进程内对该工作区的**第一个**会话重建一次；没有条数上限，也不再只回填 200 个旧会话） |
| `TODOS.md` | 最近一次 `todo_write` 的待办快照 | 插件自动（仅 root 会话写入；每次 todo 更新覆盖） |
| `recaps/<日期>_<会话>.md` | 会话结束时的确定性摘要（轮数 / 首末问 / 最后结论 / 状态 / 错误） | 插件自动（`agent/disposed` 时写入，下一次会话注入“上次会话摘要”） |
| `sessions/<日期>_<会话id>.md` | 每轮记录 | 插件自动 |
| `README.md` | 目录说明 | 插件生成：首次自动创建，schema 升级时**整份重写**该文件（升级会覆盖你对这段说明的修改） |
| `.gitignore` | 内容为 `*` | 首次自动创建，保证数据不进 git |

`memory_note` 单条文本上限为 2000 字符，超出会截断并在工具返回值里标记 `truncated: true`，避免一条超长 note 长期占满注入预算。子代理调用 `memory_note` 时按 `noteFromSubagent` 处理：`tag`（默认）在条目正文最末追加 `（subagent）`，`block` 直接拒绝且不写盘。fallback 目录同样会写 `.gitignore`（内容 `*`）与 `README.md`；工具与检索结果里的路径在工作区内是相对路径（`.dsh-memory/...`），在 fallback 目录下则返回绝对路径。

### 记忆条目的键：`title`

条目格式固定为 `- <时间> [<kind 标签>] <标题>：<结论>（依据：<…>）`（`title` / `reason` 缺省时对应片段整体不出现）。**`title` 就是这一条的主键**，作用域是**单个文件**（`MEMORY.md` / `PROGRESS.md` 各自独立）：

| 写入情况 | 结果 | 返回值 |
| --- | --- | --- |
| 文件里没有这个标题 | 追加到末尾 | `action: "created"` |
| 已有同名标题、内容有变化 | 旧条目（含手工写的续行）整块替换，条目移到末尾，时间戳刷新 | `action: "updated"`、`updated: true` |
| 已有同名标题、内容一字不差 | 不写盘、不挪位置 | `action: "duplicate"`、`duplicate: true` |
| 不带 `title` | 只追加；同一份正文出现过就跳过 | `created` / `duplicate` |

“内容”包含 `kind` 标签、正文与 `reason`——只改 `reason` 也算更新。标题互为前缀不会误伤（`部署` ≠ `部署流程`）。文件读写与迁移共用按路径排队的写锁，写回走原子替换，所以覆盖和并发追加不会互相抹掉。


只有 Markdown 正文（去掉 `#` 标题行与 `>` 说明行后仍非空）才会被注入；空的骨架模板不会占上下文。注意「是否算空」与「注入时剥什么」是两条口径：注入只剥掉首个 H1 与插件自己生成的那行 `> 由 … 维护：`，用户写在文件头部的手工引用块（项目定位、开工指引等）照常注入。

### `index.md` 的新鲜度语义与逃生口

- **整份重建**：`index.md` 每次都由插件按 `sessions/*.md` **整份重写**（原子替换），你手工加的行、改的顺序、调的格式都会在下次重建时丢失。想留自定义笔记请写 `MEMORY.md` / `PROGRESS.md`——这两份不会被整份重建；唯一的整份写回是 `memory_note` 按同名 `title` 覆盖时定点替换那一条（见上一节「记忆条目的键」），你的其他条目不受影响。
- **重建有"是否需要"判据**：判据只读 `stat` / `readdir` 与索引自身的几百字节文本 —— 索引不存在、**为零字节**、**只有表头而 `sessions/` 里已有日志**，或 `sessions/` 里存在比索引 mtime 更新的日志时才重建；**索引比所有会话日志都新时不重建**，省掉一次全量扫描（这是子代理反复装载也不会白扫的原因之一）。注意判据是 `size === 0` **加上**"没有会话行但有日志"这两条空索引分支：只有表头、且 `sessions/` 里确实没有日志（新工作区的正常产物）时**不会**被重建，但一旦有了日志就一定要补行。另外，**刚写过日志的两条路径（首轮 `turn/end` 落盘、会话结束）不咨询判据**，直接整份重建：判据按 mtime 比较，日志与索引落在同一毫秒时它会给出"新鲜"的假答案。
- **索引 mtime 是水位**：`index.md` 的 mtime 不是"最后写盘时刻"，而是"上一次扫到的最晚日志时间"（并 clamp 到墙钟 + 50ms 时间戳量化容差）。所以同一会话后续轮次只追加日志、索引内容不变时，判据不会恒为真。
- **逃生口（唯一需要记住的一条）**：若索引内容陈旧 —— 例如手工删过日志、或从备份恢复了更旧的日志 —— **删掉 `index.md` 即可**，它会在**下一次 root 会话的首次落盘（首轮 `turn/end`）或该会话结束（`agent/disposed`）**时按现有 `sessions/*.md` 重建（子代理会话两条都不触发：`index.md` 本来就归 root 所有）。删掉不会丢任何会话记录，日志本体在 `sessions/` 里。
- **重建时机（容易误解，先看这里）**：同一进程内，**装载路径只对该工作区的第一个会话**重建一次（记忆目录在进程内有缓存，只在插件卸载时清），所以"删掉 `index.md` 后紧接着开一个新会话"不会立刻重建；想马上恢复又不想等落盘，重启 Harness 让缓存失效即可。这次缓存是**尽力而为**的：`install()` 是"先查缓存、miss 再 `ensureRoot()` 后写回"，两个会话在同一 tick 各自 `agent/created` 时可能双双 miss、各跑一次 `ensureRoot`，于是多扫一次——只影响性能，正确性由路径写锁与幂等重建保证。`capture: false` 或整场没有真人轮次时，"首轮落盘"与"会话结束"这两条都不会触发，同样要靠重启。

## 隐私相关

- 记录内容只截断文本，不含图片、附件、工具原始输出与会话 JSON。
- 记忆目录整体在仓库 `.gitignore` 里（`.dsh-memory/`），插件自己也会写 `.gitignore = *`。
- 提交前的密钥守卫：`node .githooks/check-secrets.mjs`（`git config core.hooksPath .githooks` 后自动生效）。
