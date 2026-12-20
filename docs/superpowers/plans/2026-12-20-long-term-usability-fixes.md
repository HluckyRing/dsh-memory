# 长期使用体验修复 实现计划（P0 / P1 / P2）

> **状态：** 已定范围，未开始实现（2026-12-20 留档）。
> **来源：** 2026-12-20 在 `D:\Python\ai_rag_project` 排查「两份 MEMORY.md 混淆」之后复盘出的长期使用摩擦，见下方「背景」。
> **用法：** 按 P0 → P1 → P2 顺序逐任务做，每任务一个提交；每完成一项把复选框勾上。
> **本轮执行范围（2026-12-20 裁定）：** 任务 4（TODOS 陈旧保护）已在 v1.3.3 实现（`todoMaxAgeDays` + `todoSnapshotForDigest` + 自检 + `docs/CONFIG.md`），从计划移除；任务 9（收尾提醒）可选且规格未定，延后。本轮执行任务 1、2、3、5、6、7、8。

**目标：** 用**纯本地规则**修掉长期使用里已经暴露的摩擦（同名键撞键、搜不到、文件只涨不缩、TODOS 过期、子代理乱写），保持插件**零外部服务、零 API Key、零模型调用**。

**非目标（明确不做，2026-12-20 决定）：**

- 跨工具出口（`memory_export` / 自动生成根 `MEMORY.md` 路牌）——先不做
- LLM 自动蒸馏 / 自动抽取、向量检索、知识图谱、侧栏面板、「全自动长期记忆」
- 不改注入预算与注入模式的既有默认值（除非某任务明确写）

**技术栈：** Node ≥ 20、纯 ESM 单文件插件（`index.js`，无依赖、无构建）、自研 `test()` 断言器（`test/selftest.mjs`）。
**当前版本：** 1.3.3（`index.js` 3211 行 / `test/selftest.mjs` 6102 行）。
**行号基准：** 下文行号均为 v1.3.3（commit `ee8bcd2`）的当前值，动手前先 `grep -n` 复核。

---

## 背景（为什么有这份计划）

2026-12-20 在 `D:\Python\ai_rag_project` 实际用下来发现：

1. **title 含全角冒号 → 静默截断撞键**：`NOTE_TITLE` 正则 `(.+?)：` 与 `upsertNoteEntry` 的 `] ${title}：` 都以**第一个** `：` 为界。`截图提问确认态：代码审查修复完成：…` 被切成 title=`截图提问确认态`，4 条不同进度撞成同名键（同名再写只会覆盖其中一条）。`memory_status` 当时报了 `PROGRESS.md：截图提问确认态（4 条）`。
2. **搜不到多词查询**：`memory_search` 是整串字面 `includes(needle)`（`needle = query.toLowerCase()`），查「限流 配额」这类多词/换序问题直接 0 命中，而注入打分用的 `queryTerms()` / `scoreTerms()` 同文件现成就有。
3. **只涨不缩、没有健康提示**：`PROGRESS.md` 57.6 KB / 56 条、`MEMORY.md` 27 KB / 29 条、`sessions/` 50 个文件；根 `MEMORY.md` 26 KB 但注入配额只有 2000 字符；`TODOS.md` 停在 2026-12-03 仍被注入成「当前待办」。`memory_status` 只报字节数，没有「最后更新多久前 / 超没超配额 / 快照过期」这类提示。
4. **子代理会写工作区记忆**：`captureSubagents: false` 只关会话记录；子代理调 `memory_note` 仍写进工作区（12-20 00:45 那条 `v1.4.0 延后项 A 组已结清` 就是子代理会话写的）。
5. **判据靠模型猜**：`memory_note` 的 description 没写「title 不要含冒号」也没举 decision / progress 的例子；该工作区 12-05 之后十来条 `memory_note` 全是 `kind=progress`，`MEMORY.md` 因此冻结三周。

> 复核口径：在工作区跑 `memory_status` 可看到 `MEMORY.md：N 字节；PROGRESS.md：N 字节`、注入内容、`同名键重复 N 个` 告警。

---

## 文件结构

| 文件 | 职责 | 本次改动 |
|---|---|---|
| `index.js` | 唯一实现文件（单文件插件，不拆分） | P0：`memory_search` 多词打分、`title` 规范化、`memory_status` 健康字段；P1：TODOS 年龄、`memory_compact`、注入钉住/长度归一、子代理归属；P2：工具 description |
| `test/selftest.mjs` | 唯一测试文件，`await test(label, fn)` 逐条打印 PASS/FAIL | 每个任务新增断言 |
| `docs/CONFIG.md` | 配置字段表 | 新增配置字段同步（若有） |
| `docs/KNOWN-ISSUES.md` | 已知问题台账 | 新发现的边界记账 |
| `docs/ARCHITECTURE.md` | 实现说明 | 涉及结构变化时同步 |
| `README.md` | 用户文档 | 工具/行为变化时同步 |
| `CHANGELOG.md` | 版本记录 | 新增 `[1.3.4]` |
| `package.json` | 版本号 | `1.3.3` → `1.3.4` |

**关键约定（贯穿所有任务）：**

- 新函数一律 `function` 声明（可被 `__test` 引用）；纯函数不读盘、不抛错。
- **长度按字符（JS `string.length`）记账，不要和 `Buffer.byteLength`（字节）混用**——中文 3 字节/字，`memoryBytes` 现为字节而注入配额是字符。
- 代码风格：2 空格缩进、无分号、单引号、中文注释解释「为什么」。
- 每个任务：先写会红的用例 → 改实现 → `npm run check` 全绿 → 补 `CHANGELOG.md`。
- 一轮做完：版本号升 `1.3.4` → 重装 profile → 在真实工作区跑 `memory_status` 复核注入。

---

## P0（先做，约 1 天）

### 任务 1：`title` 冒号规范化（撞键修复）

**文件：**
- 修改：`index.js:2727`（`memory_note` 取 title）、`index.js:304-305`（`upsertNoteEntry` 的 `] ${title}：` needle）、`index.js:3088`（`NOTE_TITLE` 正则）
- 测试：`test/selftest.mjs`（新增断言）

**改法：**
- 新增 `normalizeTitle(raw)`：把 `title` 里的全角 `：` 与半角 `:` 替换为 `-`（并 `collapse`），`memory_note` 写入前调用；
- `memory_note` 返回值增加 `titleNormalized: boolean`，`render` 在 true 时附一句提示；
- 老条目**不改写、不迁移**（`memory_status` 的 `noteHygiene` 重复键告警已能兜底提示人工合并）。

- [ ] **步骤 1：写会红的用例** —— `memory_note` 传 `title: '截图提问确认态：代码审查修复完成'`，断言写入行解析出的标题是 `截图提问确认态-代码审查修复完成`、与另一条 `截图提问确认态-定向复审修复完成` 不同键；返回 `titleNormalized === true`。
- [ ] **步骤 2：实现 `normalizeTitle` 并接进 `memory_note`**；单测覆盖：全角冒号、半角冒号、无冒号（`titleNormalized === false`）、title 为空（保持现有 append 语义）。
- [ ] **步骤 3：`npm run check` 全绿，补 CHANGELOG。**

### 任务 2：`memory_search` 多词 + 打分

**文件：**
- 修改：`index.js:2848`（`const needle = query.toLowerCase()`）、`index.js:2886`（`lines[i].toLowerCase().includes(needle)`）
- 复用：`index.js:1764` `queryTerms()`、`index.js:1782` `scoreTerms()`、`index.js:1791` `decayFactor()`
- 测试：`test/selftest.mjs`

**改法：**
- 用 `queryTerms(query)` 拆词（CJK bigram + 英文词），逐行打分：命中**不同词数**优先、全中优先、命中位置靠前略加权；再用文件 mtime 走 `decayFactor`（半衰期沿用 `relevanceHalfLifeDays`）；
- 保持现有**阶段二文件轮转**与返回契约不变（`matches / truncated / totalMatches / files / dir`），`limit` 语义不变；
- 排序：同一文件内按分数降序（同分按行号升序）；阶段二轮转顺序按文件最高分降序（而不是目录顺序）。

- [ ] **步骤 1：写用例** —— 查「限流 配额」能命中只含其中一个词的条目、两条都中的排前面；查「截图 冒烟」命中；只中一词也可命中；`limit` 截断时 `truncated`/`totalMatches` 正确；多文件时轮转不饿死后面的文件。
- [ ] **步骤 2：实现并把 `queryTerms/scoreTerms` 复用到位**（若需单独抽出 `scoreSearchLine()`，记得进 `__test`）。
- [ ] **步骤 3：`npm run check` 全绿，补 CHANGELOG。**

**验收：** 查「限流 配额」能命中 `图片端点限流口径` 那条记忆。

### 任务 3：`memory_status` 健康面板

**文件：**
- 修改：`index.js:3020-3024`（`memoryBytes`/`progressBytes`/`noteHygiene`）、`memory_status` 的 `output.schema` 声明、`render`
- 参考：`index.js:1890` `DIGEST_SECTIONS`、`index.js:1907` `planBudget()`
- 测试：`test/selftest.mjs`

**改法（新增字段）：**
- `memoryChars` / `progressChars` / `rootMemoryChars`（按字符，不只是字节）；
- `lastUpdateDays`：MEMORY.md / PROGRESS.md / 根 `MEMORY.md` 各自「最后一条（或文件 mtime）距今 N 天」；
- `warnings: string[]`，至少覆盖：
  - 根 `MEMORY.md` 字符数 > 2000（注入 `rootMemory` 配额 2000，超出会被裁）；
  - `MEMORY.md` / `PROGRESS.md` 字符数 > 注入配额（按 `planBudget(8000, 0.3)` 缩放后的 memory / progress 配额算）；
  - `TODOS.md` 快照年龄 > 7 天；
  - `noteHygiene.duplicateTitleCount > 0`（把现有重复键告警并进 warnings，render 保留原文案）；
- 保持向后兼容：现有输出字段全保留，`output.schema.required` 同步加新字段。

- [ ] **步骤 1：写用例** —— 构造超配额/超龄/根文件过大三种夹具，断言 `warnings` 各命中一条；正常夹具 `warnings` 为空。
- [ ] **步骤 2：实现 + render 输出**（建议 render 末尾加一行「⚠ 健康提示：…」，无告警时不显示）。
- [ ] **步骤 3：`npm run check` 全绿，补 CHANGELOG。**

---

## P1（约 1–2 天）

> **任务 4（已移除）**：`TODOS.md` 陈旧保护已由 v1.3.3 实现（`todoMaxAgeDays` 默认 7；`todoSnapshotForDigest()` 在快照过期或全部 `[x]` 时只留一行提示；自检与 `docs/CONFIG.md` 均已同步）。本轮不再重复实现。

### 任务 5：`memory_compact` 归档瘦身

**现状：** 只增不减（`PROGRESS.md` 57.6 KB / 56 条、`MEMORY.md` 27 KB / 29 条、`sessions/` 50 个文件）。

- [ ] **改法**：新工具（或会话结束钩子）——超阈值（配置 `compactThresholdChars`/条数）时，把旧条目按月份挪进 `.dsh-memory/archive/{memory,progress}-YYYY-MM.md`（保留标题行、原样文本；仍被 `memory_search` 扫到）；`当前状态` 与带 `title` 的活条目保留；`sessions/` 超龄（如 30 天）压缩进 `recaps/` 后删原文件。
- [ ] **搜索顺序**：`memory_search` 先扫 MEMORY/PROGRESS/archive/recaps，再扫 sessions（避免 50 个会话文件摊薄）。
- [ ] **测试**：阈值触发归档、活条目保留、search 仍能命中归档内容、sessions 清理不丢 recaps。
- [ ] `npm run check` 全绿，补 CHANGELOG。

### 任务 6：注入排序去长度偏差 + 钉住

**现状：** `scoreTerms` 只数命中词数（长条目天然占便宜）；29 条里只有头 2 尾 3 稳定可见（`pickEntries` `keepHead: 2 / keepTail: 3 / scoreLimit: 3`），中间 24 条只能靠碰巧命中关键词。

- [ ] **改法**：打分按命中词数 / 条目长度归一（至少除以 `log(长度)`）；支持「钉住」——`title` 以 `★` 开头、或 `kind=preference`、或配置 `pinnedTitles` 的条目永远注入（占独立槽，不参与 `scoreTerms` 竞争）。
- [ ] **测试**：长短两条都命中时短条目不输；钉住条目在无关键词命中时也进注入；`.pdf` 无关条目不受影响。
- [ ] `npm run check` 全绿，补 CHANGELOG。

### 任务 7：子代理写入归属

**现状：** `captureSubagents: false` 只关会话记录；子代理 `memory_note` 仍写工作区（12-20 00:45 那条即子代理会话写入）。

- [ ] **改法**：子代理（delegationDepth > 0）写入时行尾/标签打 `（subagent）` 标记；或加配置 `noteFromSubagent: 'tag' | 'block'`（默认 `tag`）。
- [ ] **测试**：子代理写入带标记；root 写入不带。
- [ ] `npm run check` 全绿，补 CHANGELOG。

---

## P2（可选，便宜的先留着）

### 任务 8：工具 description 补判据

- [ ] `memory_note` description 加两句：`title` 不要含 `：`/`:`（会截断撞键）；两个例子——「默认值翻转 → decision」「分支状态 / 做到哪了 → progress」。
- [ ] `memory_search` description 从「literal keyword」改成支持多词（与任务 2 同步）。
- [ ] 测试：断言 description 含关键字（防回退）；`npm run check` 全绿，补 CHANGELOG。

> **任务 9（延后）**：可选的收尾提醒，触发时机与注入形态未定，本轮不做；需要时另开计划。

---

## 不做（明确排除，别在实现时顺手加回来）

- ❌ 跨工具出口（`memory_export` / 自动生成根 `MEMORY.md` 路牌）
- ❌ LLM 自动蒸馏 / 自动抽取（有费用、有依赖，质量不如会话模型自己写）
- ❌ 向量库 / 知识图谱 / 侧栏面板 / 自动合并的 LLM 版
- ❌ 任何外部服务、API Key、Docker

---

## 验收清单（整轮）

- [ ] `npm run check` 全绿（syntax + secrets + selftest）
- [ ] 新增断言「先红后绿」（临时改坏实现能变红）
- [ ] `CHANGELOG.md` 新增 `[1.3.4]` 条目
- [ ] `docs/CONFIG.md` 同步新配置字段（若有）；`docs/ARCHITECTURE.md` 同步结构变化（若有）
- [ ] `docs/KNOWN-ISSUES.md` 记本轮新发现的边界
- [ ] `package.json` 版本 `1.3.4`
- [ ] 重装 profile 后，在真实工作区（如 `D:\Python\ai_rag_project`）跑 `memory_status` 复核：字段齐、告警对、注入正常

---

## 附：2026-12-20 在 `ai_rag_project` 已经做完的配套（不属于本仓改动）

- 根 `MEMORY.md` 缩成 5 行路牌（旧内容备份 `.agents/MEMORY.md.bak-20261220`；路牌照要含非 `#`/`>` 行，否则 `docBody()` 视为空）；`.dsh-memory/MEMORY.md` 首条加「开工归档约定」、补录 12-05 后的 7 条决定/事实；`PROGRESS.md` 尾条加覆盖式 `当前状态`；4 条 `截图提问确认态` 同名键改名。
- 约定：事实/决定 → `memory_note(kind=decision/fact)` → `.dsh-memory/MEMORY.md`；进度 → `progress` → `PROGRESS.md`；细节 → `docs/session-log/`。
