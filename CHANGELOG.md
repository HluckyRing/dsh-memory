# 更新日志

**dsh-memory（工作区记忆）** —— 把同一工作区每一轮对话的关键信息写成本地 Markdown，并在新会话开始时把相关历史注入上下文。

本项目遵循 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/) 风格，版本号遵循 [语义化版本](https://semver.org/lang/zh-CN/)。

## [Unreleased]

## [1.5.0] - 2026-12-24

注入块里的 `.dsh-memory/MEMORY.md` / `PROGRESS.md` 条目改为按**新→旧**渲染：文件本身仍是追加式时间正序（写入/同名覆盖语义与旧文件都不动、无需迁移），只有注入时的渲染方向反过来，让最新条目排在最前。

### 变更
- **注入条目新→旧渲染（只改渲染方向）**：`pickEntries()` 新增选项 `newestFirst`（默认 `false`，行为与旧版一致）：挑选口径（`keepHead` / `keepTail` / 打分 / 剔除顺序 / `omitted` 计数）完全不变，只把 `render()` 拼好的输出行倒序（省略标记一起翻转，标记数字仍等于被跳过总数）；整份装得下时同样倒序（最常见的「文件没超预算」路径），此时首个条目前的用户手写非条目行（引用 / `##` 章节）留在最前。`buildDigest()` 的 `memory`、`progress` 两段传 `newestFirst: true`；`onDemand` 的匹配条目仍按相关度排序、不参与倒序。磁盘上的 `MEMORY.md` / `PROGRESS.md` 顺序不变（`memory_note` 仍追加到末尾、同名覆盖仍移到末尾），`lastEntryTimestamp()` / `memory_search` / `memory_compact` 等依赖文件顺序的逻辑不受影响。自检新增：`pickEntries` 倒序只反转渲染（含装得下路径与前置非条目行）、`buildDigest` 两段新→旧且磁盘文件保持正序、`onDemand` 仍按相关度排序。
- **onDemand 常驻小抄的钉住条目改为新→旧收集**：`buildOnDemandReserve()` 先按 `memoryEntries` → `progressEntries` 分组、组内倒序收集钉住条目（`entryIsPinned()` 判据与行内去重口径不变）；300 字上限不够时从最旧的开始裁并计入 `…另有 N 条钉住记忆未展示`——此前按文件顺序收集、从尾部裁，先丢的恰好是刚重新确认（同名覆盖挪到末尾）的最新条目。自检新增溢出用例锁定「保留最新连续后缀 + 新→旧显示顺序 + 省略计数 + MEMORY 组优先」。

## [1.4.0] - 2026-12-20

新增按需注入模式（`injectMode: 'onDemand'`）：每轮用本轮用户输入做纯本地关键词匹配，只注入命中的记忆；常驻小抄（提示行 + 待办一行 + 钉住条目）无命中时整块 ≤300 字符；无命中但有最新会话摘要时整块 ≤1000 字符。`relevance` / `recent` 默认行为不变。

### 新增
- **`injectMode: 'onDemand'`**：新增按需注入模式，`buildDigest()` 分流到 `buildOnDemandDigest()`。常驻小抄整块上限 `ONDEMAND_NO_MATCH_CAP = 300` 字符，无命中摘要兜底上限 `ONDEMAND_FALLBACK_CAP = 1000` 字符；防御性防误召回规则：查询拆出 ≥2 个不同词时至少命中 2 个不同词才允许入选，只有 1 个词时命中 1 个即可（`relevanceMinScore` 作为下限）。`onDemand` 下强制每轮重建（忽略 `injectRefresh`），不启用 `relevanceKeepRecent` / `relevanceAnchorTurns`。
- **按需挑选器**：`pickOnDemandEntries()`（条目，复用 `pickEntries()` 的装箱/裁剪/Omit 标记）、`pickOnDemandLines()`（索引/归档逐行）、`pickOnDemandSections()`（根 `MEMORY.md` 按 `##` 小节、只留命中行）、`formatOnDemandTodoLine()`（待办一行摘要）、`buildOnDemandReserve()`（常驻小抄）、`buildOnDemandNoMatch()`（兜底摘要装配）。
- **预算回流**：匹配预算沿用 `planBudget()` 配额与 `historyReserveRatio` 保底；历史轮次没用完的额度按各段下一候选分数回流给被初始上限挡住的固定段，总长硬收敛到 `maxInjectChars`。
- **`memory_status` 诊断**：新增只读字段 `injectSummary`（非 `onDemand` 模式为空串），在 `—— 注入内容 ——` 上一行显示常驻字符数、命中段、跳过段与是否走了摘要兜底。
- 自检新增配置/门槛/挑选器/常驻块/兜底/预算回流/刷新时机/状态诊断用例；`relevance` 与 `recent` 的既有断言保持通过。

### 修复
- **onDemand 终审修复波**：① 索引段按规格 §6 选行：只对 `- ` 行打分，同分选较新（`preferNewest`）、渲染恢复原时间顺序（`restoreOriginalOrder`）；归档段保持新→旧。② `buildOnDemandReserve()` 的提示行与待办一行受 300 字硬上限约束（先转义再裁剪，必要时丢待办保提示）。③ `relevance` 的 `user/message` 刷新仍要求已有本轮缓冲（`state.buffer !== null`），`onDemand` 不受此限。④ 单段失败隔离：`latestRecap()` 失败只丢摘要段并 `warn`；各段 `run()` 抛错按段 `warn` 一次并退化为空段。⑤ 根 `MEMORY.md` 仅标题命中的小节整节跳过（不输出裸标题、不保留首行正文）；`pickOnDemandEntries()` 先转义 `pinnedTitles` 再比较；缺失 recap 记入 `meta.skipped`；`memory_status.render` 对缺失 `injectSummary` 不 push 空行；清理 `buildFixed()` 未使用字段。文档同步 README / ARCHITECTURE / CONFIG / AGENTS（v1.4.0）。

## [1.3.4] - 2026-12-20

本轮长期可用性修复合集（版本 1.3.4）：`memory_note` 的 title 冒号规范化、`memory_search` 多词查询与相关度打分、`memory_status` 健康面板、`memory_compact` 归档瘦身、注入条目级长度归一与钉住语义、子代理写入归属（`noteFromSubagent`）、工具描述判据补齐。新增配置字段均有默认值，无破坏性配置变更。

### 新增
- **子代理写入归属（`noteFromSubagent`）**：新增配置字段 `noteFromSubagent`（默认 `tag`，取值 `tag` | `block`，非法/缺省值回退 `tag`）。子代理会话（判据 `state.isRoot === false`，与归属门控同口径：`origin: 'subagent'` / `parentSession` 非空 / `delegationDepth > 0` 任一显式标记，缺失标记按 root）调用 `memory_note` 时：`tag`（默认）在该条正文最末（`reason` 的 `（依据：…）` 之后；无 `reason` 直接跟在正文后；无 `title` 同理）追加 `（subagent）` 标记，标记不含冒号、不改变 `title` 键、`NOTE_TITLE` / `noteHygiene` 解析与 `titleNormalized` 返回值；`block` 在解析出会话状态之后、任何 note 文件读写之前抛出 `memory_note from subagent is blocked by noteFromSubagent=block`，不写盘（既不修改也不创建 `MEMORY.md` / `PROGRESS.md`）。root 调用不受影响、照常写入且不带标记；纯函数 `applySubagentTag(body, isSubagent)` 加入 `__test` 导出；`memory_note` 的 `output.schema` 与参数 schema 不变，其它工具不动。文档同步：`docs/CONFIG.md` 字段表与判定口径、`README.md` 配置示例 / 字段列表 / `memory_note` 说明、`docs/ARCHITECTURE.md` 归属小节与文件表。
- **注入条目级长度归一 + 钉住条目**：`pickEntries()` 打分改为 `scoreTerms(entry, terms) / Math.log2(entry.length + 2)`（`scoreTerms()` 契约不变，`terms` 为空记 0；`ranked` 与剔除顺序都按归一化分，同分按 index 升序），同样命中词数时短条目不再输给长条目。新增钉住语义：标题以 `★` 开头、kind 标签为 `[偏好]`、或标题精确命中新配置 `pinnedTitles`（默认 `[]`，上限 50 项；归一化：非数组 → `[]`、只留字符串、逐项 `collapse()`、空串丢弃、去重）的条目先进入 `chosen` 独立槽（不占 `keepHead` / `keepTail` / `scoreLimit`，不进入 `ranked` 与 `scoreTerms` 竞争），无关键词命中也会注入；预算不足时剔除顺序为「非锚点非钉住的打分子条目 → 非钉住尾锚点 → 非钉住头锚点 → 钉住条目（index 降序，越靠前留到最后）」，`charLimit` 硬上限与份额裁剪算法不变。`buildDigest()` 的 MEMORY / PROGRESS 两个 `pickEntries()` 调用都传 `pinnedTitles: config.pinnedTitles`；纯函数 `entryIsPinned()` 加入 `__test` 导出。
- **`memory_compact` 归档保留 `pinnedTitles`**：`shouldKeepEntry()` / `archivePlanFor(text, { now, pinnedTitles })` 的保留判据新增「标题非空且精确命中 `pinnedTitles`」（默认 `[]` 保持旧调用行为不变），`compactMemoryState()` 传入 `config.pinnedTitles`，旧月份里被钉住的条目不再被 `memory_compact` 归档。
- **`memory_compact` 归档瘦身工具**：显式工具（无会话结束自动钩子），参数为空对象，返回 `{ ok, archivedEntries, archivedFiles, sessionsArchived, sessionsKept }` 并同步 `output.schema`（基础类型、`additionalProperties: false`）。新增三个配置字段：`compactThresholdChars`（默认 12000，0–1000000，`0` = 不按字符触发）、`compactThresholdEntries`（默认 40，0–10000，`0` = 不按条数触发）、`sessionMaxAgeDays`（默认 30，0–3650，`0` = 不清理 sessions）。`MEMORY.md` / `PROGRESS.md` 各自按 `(compactThresholdChars > 0 && 文件字符数 > 阈值) || (compactThresholdEntries > 0 && 条目数 > 阈值)` 判断（严格 `>`，与 `maxInjectChars` 无关），把早于当前月的旧条目原样（含标题行与手工续行）移入 `.dsh-memory/archive/{memory,progress}-YYYY-MM.md`（新建带头 `# 记忆归档 · MEMORY / PROGRESS · YYYY-MM` + 空行，已有归档只追加不重写头）；当前月、未来月份、无时间戳、内容含 `当前状态`、kind 标签 `[偏好]`、标题以 `★` 开头（标题按 `] ` 后到第一个 `：`，与 `NOTE_TITLE` 同语义）的条目留在活动文件；活动文件保留骨架/表头/非条目行与所有保留条目，结尾单换行。`sessions/` 中超过 `sessionMaxAgeDays` 的日志：已有非空 `recaps/<同名>.md` 则不覆盖、直接删原日志；否则生成确定性 recap（`# 会话摘要 · <日期>`、`- 会话：…`、`- 轮数：N；状态：已归档（memory_compact）`、`- 首问 / 末问`、有则写 `- 最后结论`、`- 来源：sessions/<name>`）后删除原日志；无 `- 用户：` 行的超龄日志保留并计入 `sessionsKept`，单文件失败同样保留原文件并计 kept；绝不删除或覆盖任何已有 recap；归档/recap 写盘沿用按路径写锁 + 原子替换，归档目录 / `recaps/` 写入前按需 `mkdir`。`archivedFiles` 顺序固定为 memory 月份升序 → progress 月份升序（`displayPath` 展示路径）。内部纯函数 `extractEntryMonth()` / `archivePlanFor()` 加入 `__test` 导出。
- **`memory_search` 扫描内部归档并改为两层顺序**：无条件扫描 `.dsh-memory/archive/*.md`（即使 `archiveDirs` 为空，命中路径用 `displayPath` 如 `.dsh-memory/archive/memory-2026-10.md`）；文件顺序改为先精修层（根 `MEMORY.md`、`.dsh-memory/MEMORY.md`、`PROGRESS.md`、`TODOS.md`、`.dsh-memory/archive/*.md`、`recaps/*.md`、外部 `archiveDirs`）、再会话层（`sessions/*.md`）。层内仍按 `searchFileKey` 降序（差 `< SEARCH_FILE_TIE_EPSILON` 视为同分并保持发现顺序），两层列表拼接后再做 round-robin，因此会话文件即使 fileKey 更高也不会压过精修层，同时 round-robin 仍不会饿死会话层；返回契约、`limit` 语义、打分/片段逻辑不变。

### 修复
- **整分支终审修复波**：① `memory_compact.execute()` 在调用 `compactMemoryState()` 之前加 root 门控（`state.isRoot === false` 抛出 `memory_compact is root-only: subagent sessions must not modify workspace-level artifacts`），子代理不再能创建 `recaps/` 或删除 `sessions/*.md`；② `memory_compact` 新生成的 recap 改走 `utimes(recapPath, 原日志 mtime)`（仅锁内真的写盘时设置，已有非空 recap 不动 mtime），压缩老会话不再污染 `latestRecap()` 的「上次会话摘要」；③ `memory_search` 文件收集按规范化绝对路径去重（`rootMemory` / `MEMORY.md` / `PROGRESS.md` / `TODOS.md` / 内部 `archive/` / `recaps/` / 外部 `archiveDirs` / `sessions/` 共用同一 `seen`，保留首次出现的层与顺序），并把内部 `archive/` / `recaps/` 的 `readdir` 结果 `.sort()` 让层内同分发现顺序确定；④ 自检补 `SEARCH_FILE_TIE_EPSILON` 守卫（1 秒 mtime 差 ≈ 8e-7 < 1e-6 保持发现顺序）与 `searchFileKey` / `scoreSearchLine` 纯函数直接断言；另清理 `index.js` 注释里的内部编号 `R11`、同步台账规则 ② 与 KI-15 进展、文档补「仅 root 会话可调用；子代理调用会抛错」。
- **`memory_note` 的 `title` 含冒号时与其它键碰撞**：条目行解析（`NOTE_TITLE`）与同名覆盖标记（`upsertNoteEntry()` 的 `] <标题>：`）都以第一个冒号作为标题结束边界。标题里带全角 `：` 时，`截图提问确认态：代码审查修复完成` 会被读成 `截图提问确认态`，多条不同进度在 `memory_status` 里撞成一个重复键；旧 needle `] 部署：` 还会把 `] 部署：旧方案：` 当成同名条目覆盖掉。新增纯函数 `normalizeTitle(raw)`：对字符串先 `collapse()` 折叠空白，再把全角 `：` 与半角 `:` 统一替换为 `-`（空串/非字符串返回 `''`）；`memory_note` 写入前调用它，返回值新增 `titleNormalized: boolean`（折叠后的原 title 确实含冒号时为 `true`），`render` 在 `true` 时附一句「title 中的冒号已替换为 -」；`output.schema` 同步把 `titleNormalized` 加入 `properties` 与 `required`。**老条目不改写、不迁移**，`memory_status` 的 `noteHygiene` 重复键告警仍兜底提示人工合并。

### 变更
- **工具 description 补判据**：`memory_note` 的 `description` 与 `title` 参数 `description` 补上 title 冒号判据（不要含全角 `：` / 半角 `:`，写入时会被规范化为 `-`，历史上全角冒号会截断标题并撞键；建议用简短、无冒号的稳定标签）与两个例子（`默认值翻转 → decision`、`分支状态 / 做到哪了 → progress`）；`memory_search` 的 `description` 与 `query` 参数 `description` 从「literal keyword」改为与多词检索实现一致的口径（空格分隔多词 / 中文短语拆成 CJK 二字组 + 英文词；任意词命中即返回；按命中不同词数、全中、命中位置靠前 + 文件 mtime 衰减打分；同一文件内按分数降序、多文件按最高分排序并轮转返回），保留用途说明与 Triggers。仅文案变更：参数 schema 结构/类型/required、`output.schema`、`execute` / `render` 与其它工具均未改。
- **`memory_status` 新增健康面板**：输出新增 5 个字段并同步进 `output.schema` 的 `properties` 与 `required`（`required` / 返回值仍精确对齐，`additionalProperties: false` 不变）：① `memoryChars` / `progressChars` / `rootMemoryChars`（全文 `string.length`，缺失为 0；既有 `memoryBytes` / `progressBytes` 字节数保留——注入预算按字符算，中文下字节数会大 3 倍）；② `lastUpdateDays: { memory, progress, rootMemory }`（整数天 = `max(0, floor((now - t) / 86400000))`，`now` 每次调用只取一次；**文件缺失/不可读为 `-1`**，schema 只用基础类型、不含 `null` / union；`memory` / `progress` 从文件末尾向前找最后一条 `- YYYY-MM-DD HH:mm:ss ` 条目时间、解析不到退回该文件 mtime，`rootMemory` 用工作区根 `MEMORY.md` 的 mtime）；③ `warnings: string[]`（顺序固定：根 `MEMORY.md` / `MEMORY.md` / `PROGRESS.md` 超过 `planBudget(config.maxInjectChars, config.historyReserveRatio)` 缩放后的对应段配额（`rootMemory` / `memory` / `progress` 同一缩放比例，与 `buildDigest()` 的段配额同源，不硬编码 8000 / 0.3 / 2000；`config.includeWorkspaceMemoryDoc === false` 时根文件不进注入、不产生根告警，`rootMemoryChars` / `lastUpdateDays.rootMemory` 字段照常返回）→ `TODOS.md` 快照年龄 > `config.todoMaxAgeDays`（优先 `- 更新：`，解析不到退回 mtime；文件缺失/空不告警）→ 同名键重复（沿用既有重复键文案））。`render` 保留全部既有行与原文案，在字节行补字符数、另起一行「最近更新：… N 天前」（`-1` 显示「缺失」），并仅在 `warnings` 非空时于末尾追加一行 `⚠ 健康提示：…`（多条以 `；` 连接）；无告警不显示该行。健康计算抽成纯函数 `healthReport()`（连同 `lastEntryTimestamp()` / `todosUpdatedAt()` 进 `__test` 导出），重复键文案由 `duplicateTitleNotice()` 单点构造。
- **`memory_search` 支持多词查询与相关度排序**：查询改用 `queryTerms()` 拆成 CJK 二字组 + 英文词（全是停用词时退回折叠后的整条 query 作为唯一 term），逐行命中任意一个词即返回，不再要求整串字面量连续出现。同一文件内按行分降序（命中不同词数 ×2 优先 → 全中 +1 → 首个命中越靠前加权 0–0.5）再乘 `relevanceHalfLifeDays` 时间衰减，同分按原始行号升序；多文件轮转顺序改为按「该文件最高行分」降序（不含位置加权，差 < 1e-6 视为同分并保持原发现顺序），轮转与 `limit` 语义不变；片段以最早出现的命中词为中心。返回契约（`matches / truncated / totalMatches / files / dir`）不变。
- **台账落账**：`docs/KNOWN-ISSUES.md` 新增 KI-14 / KI-15（本轮审查新发现的边界，开放，M 级）与 KI-16（带日期存档的旧配额表述，文档类，不修（有意））；规则 ② 补「既有存量」口径与「当轮新记入的 M/L 级发现可同步上调机检期望值」，自检 `expectedOpenItems` 由 0 上调为 2（既有存量仍为 0）。

## [1.3.3] - 2026-12-13

台账收尾补丁：把 `docs/KNOWN-ISSUES.md` 里最后 4 条开放项（KI-2 / KI-11 / KI-12 / KI-13）全部关掉，「开放」存量归零；同时补上台账自身缺的两个设计维度（成本列、状态取值扩充）。**本版没有任何注入质量提升**，改动只有健壮性、测试守卫与文档治理——唯一可观察的输出差异是一处极端边界：历史块被前切时，若切口正好落在 `&lt;` / `&gt;` 这类转义实体内部，注入正文不再以半截实体开头——被切开的部分可能只剩 `t;`、`lt;`，也可能只有一个 `;`（安全上原本就不可利用，改的是上下文整洁度与记账一致性）。

### 修复
- **前切切口留下的转义实体残片**（KI-11）：`clipTail()` 是**前切**（保留尾部），转义后的 `&lt;` 会被切成 `t;` / `lt;`，切口正好落在实体的 `;` 上时更是只剩一个孤零零的 `;`（`;dsh_memory&gt;…`），于是 `selectHistoryBlocks()` 的返回值在省略标记之后紧跟半截实体。清理**不能靠「标记后面那截文本长什么样」去猜**（`[a-z]{1,6};` 这种宽判据会削掉正文里合法的 `use;` / `note;`，而只剩 `;` 的形态又匹配不到它），改成**按切口位置精确判定**：`clipTail()` 的返回值恒是块正文的后缀，切口 = `正文长度 - 裁剪结果正文长度`；从切口往回找 `&`、往后找 `;`，中间正好是**本插件真会产出的实体名**（`lt` / `gt`；`escapeMemoryTags()` 只产出这两个）时，只删 `body.slice(cutIndex, semi + 1)` 这一截。这样 `;` 残片一并覆盖，且对正文零误伤：`R&d;` / `AT&t;xyz` 这类 `&word;` 正文、以及切口前完整保留的实体都一个字不动（两者都有单元断言；实体名宽成 `[a-z]{1,8}` 时前者会把整块删空、后者会削掉 `t;`）。`clipTail()` 的签名没有动——它被 `clipDoc` 等多条路径共用，不该为这个局部需求改契约。记账仍按**清理后**的长度累加，`usedChars === renderHistorySections(groups).length` 不变。
- **`warnState` 只兜 `undefined`**（KI-12）：`renderHistorySection(..., null)` 会在 catch 里读 `warnState.warned` 抛 TypeError，等于给 KI-1 的「渲染绝不抛」开洞。改为体内 `const state = warnState ?? {}` 归一化；`null` 只表示「本次调用没有共享的节流状态」，不假装能跨调用去重。

### 变更
- **历史段的结构性回归守卫**（KI-2）：新增固定夹具用例——MEMORY.md 4 条 / PROGRESS.md 3 条 / TODOS.md / index.md / 3 个会话文件各 2~3 轮，正文互不相同，所有 mtime 用 `utimes()` 写死并用 `relevanceHalfLifeDays: 0` 关掉时间衰减（`todoMaxAgeDays: 0` + 2020 年的时间戳把待办快照钉在「已过期」一行上，digest 因此与运行时刻无关）。覆盖 `relevance` / `recent` × 1000 / 4000 / 8000 六种组合，逐项断言：① digest 不越预算；② 历史段存在性符合预期（1000 档允许缺席，存在时必须结构完整）；③ `## 第 N 轮` 条数等于写死的期望值；④ `usedChars === renderHistorySections(groups).length`，并用导出的选块器复算、与 digest 里那一段逐字符比对；⑤ 省略标记与「确有内容被省略」一致；⑥ 六组**归一化 digest 长度**等于写死的期望值（记忆目录路径先钉成定长再归一化，抓 `new Date()` 一类的时刻漂移——「连跑两次相等」是同一轮里的比较，两边会一起漂，抓不到这类回归）。守的是**结构性不变式**（历史段不静默消失 / 不静默变空 / 记账不漂移），不是 v1.3.1 那次重构的逐字节等价。
- **KI-13 的测试缺口与注释数字**：KI-1 的 warn 节流桩用例补一条「换一份新 state（模拟下一个 digest）会再报一次」的断言——否则把节流状态误写成模块级单例不会被测出；同一组桩用例注释里推得的数字按实测订正（`headCost` 32 是真实组标题 33 减去被 `trim()` 掉的换行，第一阶段 room 219、第二阶段 185），断言期望未动。
- **台账自身的设计缺陷**：`docs/KNOWN-ISSUES.md` 加「成本」列（`S` ≤ 15 分钟 / `M` ≤ 半天 / `L` 需要设计决策 / `—` 不适用），13 条全部补齐；状态取值改成三种且**只保留一个未关闭状态** —— `开放`（只允许 `M`/`L`，且必须写触发条件）/ `已关闭（<版本>）` / `不修（有意）`（原先设过一个「等条件再修」的同义状态，它会让「开放 = 0」被同义词绕过去，已删除）；KI-9 按它自己写的「故不修」改判为 `不修（有意）`；规则收紧为「`S` 类必须当场修或在本 patch 内关掉、只有 `M`/`L` 才允许写触发条件等下次、`开放` 只允许 `M`/`L` 使用」；维护约定补一句「台账里的『开放』永远是真正的设计级/大改债，`S` 类不允许在里面过夜」。
- **台账规则变成可执行断言**：新增一条直接读 `docs/KNOWN-ISSUES.md` 的自检——列必须齐全、ID 唯一且形如 `KI-<数字>`、级别/成本/状态取值合法、`开放` 条目必须是 `M`/`L` 且写了触发条件、`已关闭（vX.Y.Z）` 的版本必须在 `CHANGELOG.md` 里有对应小节，并且**开放条目数等于写死的期望值（现在 0，只允许单调下降）**。「S 不过夜」「只有 M/L 能开放」这类规则从此有闸门，不再靠人工自觉。
- **自检从 123 条增至 126 条**：新增「历史段结构跨模式×预算稳定」「前切残片不落在省略标记之后」「台账可机器校验且没有开放条目」三条用例；「历史段渲染失败只丢历史段」补上 KI-12（`null` warnState 不抛、只报一次）与 KI-13（新 state 再报一次）两组断言。

## [1.3.2] - 2026-12-13

v1.3.1 审查的「清账」补丁：建立仓库内的已知问题台账（`docs/KNOWN-ISSUES.md`），并关掉其中 8 条技术债。**本版没有任何用户可见的注入质量提升**，改动只有健壮性与记账精度——用户可见的差异仅两处：① 只跳过一个空块时不再追加一句实际什么都没省略的「更多历史记录已省略」；② 历史预算很小、且候选恰好全部装得下时，多出约 34 字符的历史额度（不再无条件为省略标记预留）。

### 修复
- **历史段渲染异常会拖垮整份 digest**（KI-1）：`renderHistory()` 的三个调用点（空工作区判定、收敛循环、最终装配）都在 `buildDigest()` 的 `try` 之外，渲染抛错会让 digest 整份不生成、连固定段一起消失。现在渲染出口 `renderHistorySection()` 自己兜住异常：渲染失败 = 历史段为空，其余照常；`warn` 按「一次 digest 装配」去重（收敛循环会反复重渲染同一份坏状态），同一个异常只报一次。
- **空块会让省略标记误触发**（KI-3）：`selectHistoryBlocks()` 的候选过滤新增 `item.text.trim() !== ''`，空块进不了 `passed`，既不产空组、也不把 `dropped` 记成 1 从而追加一句「更多历史记录已省略」；步骤 3 里那条 `body === ''` 的补丁随之删除（已由过滤器保证）。
- **尾裁可能切碎转义实体**（KI-5）：`clipTail()` 作用在已转义文本上，块尾带不完整实体时注入会以 `&lt` 这类残片收尾。现在裁剪后若结果以本插件真会产出的实体前缀结尾（`/&(l|lt|g|gt)?$/u`，只认 `&lt;` / `&gt;` 的不完整形态）就去掉这截残片；安全上原本就不可利用（不会重组出裸标签），改的是上下文整洁度与记账一致性。起点侧的残片本轮不修，记为 KI-11。
- **裸 config 的数字字符串被当成非有限值**（KI-6）：`relevanceAnchorTurns: '2'` 原先被 `Number.isFinite` 判否、静默回退默认 1。现在先 `Number()` 归一化再判有限性，非有限值仍回退 `DEFAULTS.relevanceAnchorTurns`，有限值取 `Math.max(0, Math.trunc(...))`。
- **CI action 的 Node 20 弃用警告**（KI-10）：`.github/workflows/ci.yml` 的 `actions/checkout` 与 `actions/setup-node` 从 `@v4` 升到 `@v5`（两个 action 的 v5 均为当前稳定 major，运行时为 Node 24）。matrix 与所有测试步骤未动。

### 变更
- **`### 历史会话` 标题收敛成单一构造点**（KI-4）：新增 `historyGroupHeading(file)`，渲染出口 `renderHistorySections()` 与选块器的 `headCost` 都调它，不再各拼一次转义串。`recent` 分支的整段转义保持不变（它转的是整段字符串，不是标题，复用 helper 会双重转义）。
- **`relevanceMinScore` 只在选块器施加**（KI-7）：`historyCandidates()` 不再过滤候选，只用门槛判分支——有块过门槛就返回**全量候选**（含零分块）并标 `related`，一个都没有才降级 `anchor`。过滤从两处合并到 `selectHistoryBlocks()` 一处；related 分支经同一门槛过滤后候选集与改前相同（零分块原先在 `historyCandidates()` 里被剔掉，现在改为在选块器里被剔掉）。
- **省略标记按需预留**（KI-8）：`selectHistoryBlocks()` 先按完整 `budget` 装箱，确认「有块被丢」且 `used + markerCost` 放不下时才按 `budget - markerCost` 重装一次（等于只把被裁的残块再收 34 字符）。重装只有在**仍然留下块**时才采纳：预算紧到重装后连一句残句都装不下（`room < MIN_HISTORY_TAIL`）就保留第一阶段成果、只是不挂标记——绝不为了挂标记把整块正文丢掉或让历史段整段消失。`dropped === 0` 时不再白空这段额度；`usedChars === renderHistorySections(groups).length` 仍是硬不变式。
- **自检从 117 条增至 123 条**：新增「渲染异常只丢历史段」「省略标记按需预留（含不牺牲整块）」「重装失败保留第一阶段」「尾裁不再留残缺实体」「合法 `R&d` 不被当成实体」「数字字符串锚点归一化」六条用例；「空块不产空组」改为断言「空块不进候选、不影响 `dropped`」，`historyCandidates` 的零分块断言从「候选里没有零分块」改为「注入结果里没有零分块」——都是语义有意变更，不是放宽。

### 文档
- 新增 `docs/KNOWN-ISSUES.md`：已知问题台账（ID / 级别 / 状态 / 问题 / 修它的触发条件），记入 10 条审查发现，本版关闭 8 条（KI-1/3/4/5/6/7/8/10，其中 KI-5 只覆盖结尾残片），KI-2（历史段渲染缺可提交的回归守卫）、KI-9（`docs/superpowers/` 历史存档的旧表述）与本轮新记的 KI-11（`clipTail` 起点侧残片）保持开放。
- `docs/ARCHITECTURE.md` §5 与 `docs/CONFIG.md` 的 `relevanceMinScore` 行同步改口径：门槛只用来判分支、候选返回全量，过滤统一由选块器施加；选块器小节补上「标题单点构造」「残缺实体收尾」「省略标记按需预留」。`docs/superpowers/` 下的带日期存档按 KI-9 保持原样。
- `README.md` 目录结构补上 `docs/KNOWN-ISSUES.md`。

## [1.3.1] - 2026-12-13

v1.3.0 最终审查里「延后 Minor」清单的清理补丁：文档口径与实现对齐，历史段内部状态收敛成单一来源，并给选块器 / 锚点补上防御性边界。无配置变更、无破坏性行为变更；用户可见变化只有两处：① `relevanceMinScore` 配得高于所有候选分时不再静默丢掉历史段（降级为锚点）；② 会话名显示修正——文件名里含多个 `_` 时不再被截断（如 `2026-11-01_my_session.md` 从 `（会话 my）` 变为 `（会话 my_session）`）。

### 修复
- **`relevanceMinScore` 高于所有候选分数时历史段静默消失**：过滤后为空原先会让 `related` 模式拿到空候选，历史段连锚点都没有；现在与「全零命中」同一兜底思路降级到 anchor 分支，至少注入最近 `relevanceAnchorTurns` 轮（`docs/CONFIG.md` 已同步说明）。
- **裸 config 缺 `relevanceAnchorTurns` 时锚点兜底被静默关掉**：`Math.max(0, undefined)` 是 `NaN`，`.slice(0, NaN)` 返回空数组；现在缺字段回退 `DEFAULTS.relevanceAnchorTurns`，显式 `NaN` / `Infinity` 等非有限值同样回退默认值。
- **会话文件名里的 `<dsh_memory>` 到不了转义这一步**：`### 历史会话 …` 标题改为经 `escapeMemoryTags()` 渲染，`selectHistoryBlocks()` 的 `headCost` 同步按转义后长度记账；`prettySessionName()` 不再丢弃文件名里第二个 `_` 之后的段（插件生成的 hex slug 不受影响），否则标签会被截断，转义这层纵深防御永远没机会生效。
- **畸形空块曾产出只有组标题的空组**：`selectHistoryBlocks()` 跳过 `body === ''` 的候选（仍按 `dropped` 的既有定义计入「通过门槛但未收入」），不再输出没有正文的 `### 历史会话 …`。

### 变更
- **`planBudget()` 的 `historyLimit` 字段改名 `unusedQuota`**：含义是「配额表没吃满、也没分给历史段」的剩余额度；`buildDigest()` 从来不用它当历史额度（按固定段真实占用实测重算）。旧名字正是 v1.2.0「额度被重复计入」bug 的根源，改名只为消除误导，返回值字段只被自检读取，不涉及用户配置。
- **`buildDigest()` 历史段状态收敛成单一来源**：只保留结构化 `historyGroups`（recent 分支保留一段已裁好的字符串），统一经 `renderHistory()` 现算历史段文本，去掉 `historyText` / `historyGroups` 双写与收敛循环里的模板重复。同一成熟夹具下输出与改动前逐字节相同。
- **`selectHistoryBlocks()` 容忍 `options` 为 `null`**：体内归一化为 `opts = options ?? {}`，与「纯函数不抛错」的契约对齐。
- **自检从 111 条增至 117 条**：新增文件名转义与记账一致、`null` 选项、空块不成组、裸 config 锚点默认值、显式 `NaN` 锚点回退、`relevanceMinScore` 过高降级六条用例。

### 文档
- `docs/ARCHITECTURE.md` §4：明确区分 `relevance` 与 `recent` 两条历史预算路径，修正「历史段在预算层面不再走 `clipDoc`」这句对 recent 已不成立的表述；转义承诺补上 `### 历史会话` 的会话文件名。
- `docs/ARCHITECTURE.md` §4.1：硬上限收敛改为「recent 按 `historyLimit` 用 `clipDoc` 两端裁剪 + 省略标记，整段让位只是最后兜底」，并改成「只要还有块保留，段标题就保留」（标题并非永远存在，anchor/recent 的标题也不是 `## 相关历史记录…`）；单真源说明同步改用 `plan.unusedQuota`。
- `docs/CONFIG.md`：夹取说明补上 `clampFloat`（`relevanceTemplatePenalty`）；`relevanceMinScore` 行补「门槛高于所有候选分数时降级到锚点分支」。

## [1.3.0] - 2026-12-13

`relevance` 模式从「打分后整段渲染再按字符串裁剪」改为「打分 → 门槛过滤 → 选块装箱 → 按组收敛」：零分块不再占历史预算，派发简报类块降权，历史段不再从块中间切断。无破坏性配置变更，三个新字段默认即推荐值；`relevanceKeepRecent` 语义收紧（见「变更」）。

### 新增
- `relevanceMinScore`（默认 1；`0` = 旧行为）：命中块入选的分数门槛，`score >= relevanceMinScore` 才进入候选。
- `relevanceTemplatePenalty`（默认 0.25；`1` = 关闭）：派发简报类轮次块的降权系数。块首条 `- 用户：` 行命中 `BRIEF_PATTERN`（任务板/子代理派发出来的简报原文）时，有效分 = 衰减分 × 该系数；只降权不删除。
- `relevanceAnchorTurns`（默认 1；`0` = 整段不注入）：全零命中时注入最近几轮作锚点，标题降级为 `## 最近历史记录（按时间）`。

### 修复
- **相关历史段不再注入零分块**：真实工作区 `D:\Python\ai_rag_project`、8000 预算、同一句提问下，历史段从 4 块（其中 3 块零分）变为 4 块全部为命中块；注入总长 7990 → **7905**，历史段字符 3312 → **3086**。基线 3312 是早先时点的记录值；今日用 v1.2.0 复跑结构一致（7990、4 块、3 块零分）但字符数偏低 4–6%，因为扫描窗口是「最新 21 个会话文件」、会随会话新增漂移。这是**同样预算内全部换成命中块**，不是把历史段压到某个固定长度。
- **派发简报块不再混进历史段**：同一工作区、同一提问下，窗口内 16 个派发简报候选全部被 `relevanceTemplatePenalty` 降权出局，派发简报块 有 → **0**；`MEMORY.md` 可见条目 3 / 21 → 3 / 21（**持平**）。历史段省下的 226 字符**没有回流给 `MEMORY.md`**：记忆段仍受 `planBudget` 配额表 × scale 约束，且剩余 95 字符 < `MIN_HISTORY_TAIL`（200），用不掉。
- **裁剪方向与排序方向相反**：原先用 `clipDoc()` 保头 30% / 尾 70%，而排序是「最相关在前」，导致 70% 预算给了排最后的最差块。改由 `selectHistoryBlocks()` 按名次贪心装箱；放不下时残量 ≥ `MIN_HISTORY_TAIL`（200）才 `clipTail` 收尾，否则整块放弃。
- **历史段不再从块中间切断**：`buildDigest()` 收敛时按**组**从尾丢弃。

### 变更
- **`relevanceKeepRecent` 语义变更**：最近块只在 `score >= relevanceMinScore` 时才无条件保留（原先无条件保留，实测会锁定一句 `先合并` 这类零信息量轮次、占 800+ 字符）；`0` = 不保留锚点。
- **历史段实现拆分**：`historyCandidates()`（只打分）→ `selectHistoryBlocks()`（过滤/排序/装箱，纯函数）→ `renderHistorySections()`（只拼不裁），`buildDigest()` 只做装配与防御性收敛；删除 `relevanceHistorySections()` 与 `shrinkHistory()`。related 模式下「零分块 0」是 `historyCandidates()` 与 `selectHistoryBlocks()` 双重过滤的结构性保证，不作为独立证据；真正的观测证据是派发简报块从「有」降到 0。

## [1.2.0] - 2026-12-10

两轮治理 + 一次记忆语义升级的合集：**记录归属与索引治理**（谁该被记录、写哪儿、索引怎么维护）、**注入预算与检索质量**（预算怎么花、返回什么片段）、**记忆条目可更新可审计**（`title` 即键、同名覆盖、条目卫生读数）。无破坏性配置变更，新增字段均有默认值；旧记忆目录会在下次装载时按 schema v2 原地迁移（`MEMORY.md` / `PROGRESS.md` 正文一律不动）。

### 新增
- **注入配额模型 `planBudget()` + `historyReserveRatio`（默认 0.3）**：预算先切出"相关历史"的保底，其余按固定段配额表（`DIGEST_SECTIONS`，合计 10000）等比缩放；段落没吃满的额度回流给历史段，仍超上限时逐轮收缩历史段正文。**注入总长严格不超过 `maxInjectChars`**（标题、段间空行、转义变长与省略标记都算在里面）。改造前实测：8000 预算下注入 8047 字符，而"相关历史""最近归档"两段都是 **0**。
- **条目级挑选 `pickEntries()`**：`MEMORY.md` / `PROGRESS.md` 不再按字符头尾硬剪，而是保留头锚点 + 最新 3 条 + 按本轮问题打分最高的几条；整条装不下时先按份额裁片段（命中条目的窗口对准命中词），份额短于 80 字符才整条剔除，被跳过的合并成 `…（另有 N 条记忆未注入…）…`。
- **`memory_note` 的 `title` 成为条目主键（同名覆盖）**：同一个 `title` 再写一次，旧条目整块替换（含手工写的续行）、时间戳与 `kind` 标签一起刷新、条目移到文件末尾——文件顺序即最近确认顺序，注入时的"最新 3 条"锚点也跟着对得上。键的作用域是单个文件，标题互为前缀不会误伤；同一句话一字不差地再写一遍返回 `duplicate` 且不写盘。不带 `title` 的条目仍是"只追加 + 同正文查重"的老语义。返回值新增 `action`（`created` / `updated` / `duplicate`）与 `updated`。
- **`memory_note` 新增可选 `reason`**：把"依据"（为什么、怎么验证的）和"结论"分开，渲染成 `（依据：…）` 跟着条目走；只改 `reason` 也算一次更新。
- **`memory_status` 增加条目卫生报告（`notes`）**：条目总数、带标题 / 无标题条数、以及"同名键重复"的标题清单（重复的键下次写入只会覆盖其中一条，需要手工合并）。无标题条目只追加、永远不被覆盖，所以这个数字是"标题这个键有没有被用起来"的直接读数。口径与 `upsertNoteEntry()` 一致（标题取到第一个冒号；键的作用域是单个文件，同名标题跨文件不算重复）。
- **`memory_search` 片段改造**：片段以命中词为中心（保证片段里看得见关键词）、多个文件轮转分配结果、返回命中总数。改造前从**行首**截 300 字符，而条目是 500–1000 字符整行，实测 20 条命中里 **10 条**片段看不到关键词。
- **索引注入保留最新会话**：`clipIndexForDigest()` 取尾部（最新会话），预算不足时折叠旧行——此前 `clipDoc` 先保最旧的行，正好相反。
- **待办快照降级（`todoMaxAgeDays`，默认 7）**：过期或全部 `[x]` 的 `TODOS.md` 只留一行提示（实测 419 → 53 字符）。
- **归档目录接入（`archiveDirs`）**：把 `docs/session-log/` 这类人工归档目录接入记忆——注入"最近归档"（文件名 + 标题）并让 `memory_search` 检索长文，`archiveRecent` 控制注入条数；绝对路径与含 `..` 的写法会被忽略。
- **会话结束摘要**：`agent/disposed` 时写 `recaps/<日期>_<会话>.md`（轮数、首末问、最后结论、状态、工具、错误），并把 `index.md` 的索引行升级为"首问 → 末问（N 轮，状态）"；新会话注入"上次会话摘要"。
- **待办快照**：收到 `todo/write` 时 root 会话覆盖写 `TODOS.md`，注入"待办快照"，开工即可看到手上还有什么。

### 变更
- **`maxInjectChars` 现在是严格上限**：各段先按配额表渲染、未用额度回流历史段、最后逐轮收敛；`historyReserveRatio: 0` = 退回旧行为（历史段可能为 0）。新增 `historyReserveRatio` / `todoMaxAgeDays` 两个配置项，默认值即推荐值。
- **一段里只允许一种省略语义**：渲染器产出的正文不再过 `clipDoc` 二次硬裁，只保留同语义的 `clip()` 兜底——条目不会被从中间切断，也不会同时出现两种省略标记。
- **会话归属改为显式标记判定**：只看会话记录里的 `origin` / `parentSession` / `delegationDepth`，`roots()` 仅用于正向确认 root；拿不到标记一律按 root（失败方向：宁可多记噪音，不静默丢根会话）。子代理日志头部写 `- 归属：subagent` + `- 父会话：<id>`，索引重建据此跳过并清理旧行。
- **`memory_status` 报告归属**：返回值与展示新增 `origin` / `delegationDepth`，用于排查"这个会话为什么被当成子代理"。
- **`index.md` 格式**：索引行为 `日期 + 会话短 id（slug）+ 完整会话 id + 首条用户输入摘要`，**完整 id 成为主键**、slug 只作历史遗留的第二标识与别名（表头说明与文档同步）；条数不再有 200 上限；索引仍是整份重建，自定义行会被丢弃（内容陈旧时删掉 `index.md` 即会重扫重建，时机见 `docs/CONFIG.md`）。
- **目录产物 schema 迁移到 v2**：记忆目录里的 `README.md` 按 schema 标记**整份重写**（用户写在该文件里的自定义段落会丢失），补齐 `index.md` / `TODOS.md` / `recaps/` 的说明；`MEMORY.md` / `PROGRESS.md` 只做表头改名——把插件自己生成的那行 `> 由 workspace-memory 维护：…` 换成 `> 由 dsh-memory 维护：…`，正文条目一律不动，用户写的引用块（`> 由 张三维护：…`、路径里带旧插件名的 `> 工作区：…`）也不动。
- **自检从 34 条增至 98 条**：归档目录注入/检索、会话摘要 + 待办快照桥接、归属判定与索引幂等重建、注入预算矩阵（1000–60000 扫描无越界）、条目级挑选与片段居中、`upsertNoteEntry()` 覆盖语义与 `noteHygiene()` 统计，以及"文档与实现不矛盾""返回值字段集合 = schema 声明集合"这类一致性守卫。

### 修复
- **相关历史永远进不了注入**：各段写死 2000/3000/1600/900/700/1200（和 ≈9400 > 8000），而循环是"顺序贪心"——前面吃满就 `break`，排在末尾的历史段恒为 0，`archiveDirs` 与 relevance 模式配了却一次没生效。改为配额驱动后，成熟工作区里相关历史第一次真的进得来（同一工作区实测 8047 → 5287，且历史段在位）。
- **预算越界的 13 个点**：历史额度曾重复计入（`plan.historyLimit` 已含"配额表没吃满"的部分，又叠一次 `docsBudget - fixedText.length`），大预算下总长被顶破（如 47000 → 47025、58400 → 58700）；现在历史额度只有一个真源，1000–60000 扫描无越界。
- **`memory_search` 命中却看不到关键词**：片段从行首截断导致关键词落在 300 字符之外，现在片段以命中词为中心。
- **子代理不再污染工作区级产物**：`index.md` / `recaps/` / `TODOS.md` 收归 root 会话独占。原先靠 `ctx.agents.roots()` 判归属，而该运行时对子代理也会返回 `true`，于是子代理的索引行、摘要、待办快照会混进工作区记忆。
- **索引永久留重复行**：插件换过 slug 算法，同一会话的两份日志曾各占一行且"幂等地保持错误"。现在只按**完整会话 id** 归并，slug 仅作别名，老格式（无 id）的行用 slug 反查补齐。
- **并发写 `index.md` 丢行 / 乱序**：索引重建与摘要落盘的读-改-写统一走按路径排队的串行锁 + 原子写，读者不会看到写了一半的文件。`recaps/<日期>_<会话>.md` 的整份重写同样走按路径写锁 + 原子写：同一会话二次 finalize（插件重载后 `agent/disposed`、同 session id 重新 install 再结束）时，并发读的 `latestRecap` / 注入 / `memory_search` 只会读到旧全文或新全文。
- **索引重建此前每次装载都全量重扫**：新增"是否需要"判据（只 `stat` / `readdir`，不读内容），索引比所有会话日志新时直接跳过；`index.md` 的 mtime 改为**水位**（已扫到的最晚日志 mtime，clamp 到墙钟 + 50ms 时间戳量化容差），并消掉"扫描窗口内落盘的日志永久缺席"的竞态。
- **Windows 上水位判据假红与 rename 重试预算不足**：水位 clamp 的 50ms 容差消掉时间戳量化误判；原子写的 rename 重试预算调足，慢盘 / 杀毒扫描下不再偶发失败。

## [1.1.0] - 2026-11-12

1.0.0 之后的加固版：修复注入上下文的模板插值/截断/边界问题，补齐会话索引、子代理注入开关、relevance 质量与 CI 密钥守卫，并迁移已弃用的运行时 API。无破坏性配置变更，新增字段均有默认值。

### 修复
- **记忆里的 `{{...}}` 会让整轮会话失败**：注入用的 `systemPrompt.context` 注册现在传 `interpolate: false`。`system-prompt` 默认对 context 文本做 `{{变量}}` 插值，MEMORY / PROGRESS / 历史会话里一旦出现成对 `{{...}}`（Vue/Handlebars 模板、GitHub Actions 的 `${{ }}`、代码片段），prompt 组装会抛 `unknown/malformed prompt variable`，该轮 turn 直接报错且不修文件就每轮复发；现在记忆文本一律按原文注入。自检新增两条断言锁定该行为。
- **截断方向导致新记忆静默失效**：`MEMORY.md` / 工作区根 `MEMORY.md` 超上限时改为保留「开头 + 最新部分」、`PROGRESS.md` 保留最新部分，并插入 `…（中间内容已省略，完整内容可用 memory_search 检索）…` 标记；历史轮次块同样保留两端（轮次标题 + 用户要点 / 助手结论 + 错误 + 状态）。此前只保开头，`memory_note` 追加在末尾的新条目永远进不了注入。
- **注入块边界可伪造**：digest 内来自记忆文件的内容会把 `<dsh_memory>` / `</dsh_memory>` 转义成 `&lt;…&gt;`，克隆来的仓库根 `MEMORY.md` 或手工编辑的文件不能再把伪造指令放到块外。

### 变更
- **`memory_note` 单条上限 2000 字符**：超出截断并在返回值里标记 `truncated: true`，避免一条超长 note 长期占满注入预算、挤掉其他记忆。
- **记忆路径报告改为真实路径**：工作区内仍返回 `.dsh-memory/...` 相对路径，fallback 目录则返回绝对路径（此前会报一个不存在的 `.dsh-memory/...`）；`memory_search` 的文件标签同步修正，fallback 目录现在也会创建 `.gitignore` 与 `README.md`。
- **轮次去重改用内存 `Set`**：首次写入时从已有会话文件恢复一次已写轮次，后续只查 `Set`；不再每轮读取整份会话日志（长会话下 O(n²) → O(1)），插件中途重载也能正确去重。自检新增 3 条（共 22 条）。
- **会话文件名改用 sha1 前缀**：`sessionSlug` 从“取会话 id 尾部 8 位”改为 sha1 前 10 位，避免不同 id 撞同一文件；当前会话日志改为按头部完整会话 id 排除（升级前旧命名的文件也能识别）。
- **`dirName` 校验**：只接受工作区内相对路径，绝对路径、盘符或含 `..` 的逃逸写法静默回退默认 `.dsh-memory`，避免把 `.gitignore` 与记忆文件写到工作区外。
- **CI 密钥守卫真正生效**：`check-secrets.mjs` 新增 `--all`（`git ls-files` 全量扫描），CI 与 `npm run check` 改用它；此前只查暂存区，干净 checkout 上恒过。自检新增 3 条（共 25 条）。

### 新增
- **会话索引 `index.md`**：会话首轮落盘时追加一行（日期 + 会话短 id + 首条用户输入摘要），并注入新会话上下文；老工作区首次加载时自动回填最近 200 个会话。解决“历史会话超过 `relevanceScanSessions` 后旧会话不可达”的问题，同时保持纯文本、零模型调用。

### 变更
- **子代理注入改为可选**：新增 `injectSubagents`（默认 `false`）。此前子代理虽然默认不记录，却仍会收到整段记忆上下文，白付 token；现在默认不注入，需要时显式打开。
- **已弃用 API 迁移**：相关度查询优先用 `session.deriveMessages()`（`user/message` 的 `data` 仍保留 `source.kind`），`snapshotEvents()` 只在旧运行时兜底；`systemPrompt` 改用 `agentCtx.get('systemPrompt')` 获取，不再依赖祖先 fiber 是否 inject。自检新增 4 条（共 29 条）。
- **相关度打分质量**：查询分词过滤中英文停用词；命中数再乘以基于文件 mtime 的时间衰减（`relevanceHalfLifeDays`，默认 30 天，0 = 不衰减），同分时新块优先。
- **`memory_note` 查重**：同一 `kind` 下正文完全相同的 note 不再重复写入，返回值增加 `duplicate: true` 并提示跳过。
- **注入刷新时机可配**：新增 `injectRefresh`（默认 `turn`；`session` 只在会话开始构建一次，省重算并利于 prompt 前缀缓存，代价是相关度不随本轮问题变化）。
- **错误文本脱敏**：工具错误写入会话日志前会遮蔽常见密钥串（`sk-`、`ghp_`、`AKIA` 等）与家目录路径（替换为 `~`），尽力减少日志里的敏感信息。
- **工具 execute 覆盖补齐**：新增 `memory_search` / `memory_status` 的离线测试，加上此前的 `memory_note`，三个工具的执行路径都有断言。自检新增 3 条（共 32 条）。

## [1.0.0] - 2026-11-08

首个公开版本。插件本身在本地已长期自用，这次整理成可上传 GitHub 的标准插件仓库：

### 新增
- **逐轮自动记录**：监听 `session/event`，在 `turn/end` 把该轮的用户要点、助手结论、调用过的工具、错误与 todo 进度追加进 `sessions/<日期>_<会话>.md`；会话中途接管时用 `recoverBuffer()` 从 `session.snapshotEvents()` 补记本轮。
- **新会话自动读取**：`agent/created` 时把 `MEMORY.md`、`PROGRESS.md` 与历史会话摘要组装成 `<dsh_memory>` 上下文注入（默认上限 8000 字符）。
- **三个模型工具**：`memory_note`（主动写事实/决定/偏好/进度/错误/待办）、`memory_search`（纯文本关键字检索，返回 `文件:行号: 内容`）、`memory_status`（显示记忆目录、会话数、以及新会话将看到的确切注入内容）。
- **`relevance` 注入模式**：用本轮用户输入在本地做关键词打分挑选历史块（中文二字组 + 英文词），不调用模型、不增加网络请求；最近 1 块始终保留，0 命中时退回 `recent`。
- **工作区不可写时自动兜底**：退回 `~/.dsh/dsh-memory/<工作区名>-<hash>`。
- **零依赖零构建**：纯 ESM，只依赖 `node:` 内置模块。

### 仓库与工程
- 补齐 GitHub 标准插件形态：`package.json`（`dsh.bundle.patch`、`exports`、`files`、`scripts`）、`cordis.patch.yml`、`LICENSE`（MIT）、`CHANGELOG.md`、`docs/`、`test/selftest.mjs`、`scripts/`。
- 隐私防线：`.gitignore` 排除 `.dsh-memory/`、`.env*`、密钥、日志与本机私有笔记；`.githooks/check-secrets.mjs` + `.githooks/pre-commit` 在提交前拦截密钥串、家目录路径与隐私文件名。
- 自检脚本 `npm run check` = 语法检查 + 密钥检查 + 离线自检。
