# dsh-memory · DSH 工作区记忆

> 同一工作区、跨会话的**纯文本**记忆插件（DeepSeek Harness / DSH Host 插件）。
> 每一轮对话自动记成 Markdown → 新会话自动把相关历史读回来。

[![license: MIT](https://img.shields.io/badge/license-MIT-4F7CFF.svg)](LICENSE)
[![dsh-plugin](https://img.shields.io/github/v/tag/HluckyRing/dsh-memory?label=dsh-plugin&color=F5A524)](https://github.com/HluckyRing/dsh-memory)

没有数据库、没有向量检索、没有额外模型调用、没有 `node_modules` —— 全部是可读、可改、可直接删的 Markdown 文件。

---

## 它解决什么问题

DSH 开新会话时，agent 对上一个会话聊了什么一无所知：为什么这么改、踩过哪个坑、下一步要做什么，全靠你复述。

本插件只做一件事，并把这件事做干净：

**每一轮对话自动记成文本 → 新会话自动读回来。**

## 功能

| 能力 | 触发方式 | 结果 |
| --- | --- | --- |
| 自动建骨架 | 自动，进入新的工作区 / 新会话 | 创建 `.dsh-memory/`，生成带表头的 `MEMORY.md`、`PROGRESS.md`（只补缺失文件，不覆盖内容） |
| 逐轮记录 | 自动，每轮结束 `turn/end` | 该轮的用户要点、助手结论、调用过的工具、错误、todo 进度写入 `sessions/` |
| 新会话自动读取 | 自动，会话创建 `agent/created` | 长期记忆 + 任务进度 + 相关历史会话注入 `<dsh_memory>` 上下文 |
| 主动记录 | 模型调用 `memory_note` | 写进 `MEMORY.md`（事实/决定/偏好）或 `PROGRESS.md`（进度/错误/待办）；**带 `title` 的条目按标题唯一，同名再写是覆盖而不是堆叠** |
| 检索历史 | 模型调用 `memory_search` | 在全部记忆文本里多词检索（中文二字组 + 英文词），按相关性打分（命中词数 / 全中 / 位置 + 文件 mtime 衰减）排序，返回 `文件:行号: 内容` 与含命中词的片段 |
| 查看状态 | 模型调用 `memory_status` | 显示记忆目录、会话数、以及新会话将看到的确切注入内容；并给出**健康面板**：字符数（`memoryChars` / `progressChars` / `rootMemoryChars`）、最近更新天数（`lastUpdateDays`，`-1` = 文件缺失/不可读）、以及 `warnings` 健康提示（根 `MEMORY.md`、`MEMORY.md` / `PROGRESS.md` 超 `planBudget(maxInjectChars, historyReserveRatio)` 缩放后的对应段配额，根文件在 `includeWorkspaceMemoryDoc: false` 时不告警、`TODOS.md` 快照超过 `todoMaxAgeDays`、同名键重复） |
| 相关度挑选 | 自动，`injectMode: relevance`（默认） | 本地关键词打分挑选与本轮相关的历史块，**零分过滤 + 派发简报降权**，同样的字符预算装更相关的内容 |
| 钉住条目 | 标题以 `★` 开头、kind 为 `[偏好]`，或配置 `pinnedTitles` 精确匹配 | 被钉住的条目在注入里占**独立槽**（不占 `keepHead` / `keepTail` / `scoreLimit`，不参与打分竞争），无关键词命中也会注入；`memory_compact` 归档旧月份时同样保留。`MEMORY.md` / `PROGRESS.md` 注入打分做条目级长度归一（命中词数 / `log2(条目长度 + 2)`），长短两条同样命中时短条目不输 |
| 会话索引 | 自动，幂等重建 `index.md`（会话首轮落盘 + 会话结束；装载时仅对该工作区的第一个会话） | 日期 + 会话短 id（slug）+ 完整会话 id + 首条用户输入（完整 id 才是主键），让新会话发现超出扫描范围的更早历史；同一会话跨日多份日志只保留一行、按会话开始时间排序 |
| 会话摘要 | 自动，会话结束（`agent/disposed`） | 轮数 / 首末问 / 最后结论 / 状态写入 `recaps/`，下次会话注入“上次会话摘要” |
| 待办快照 | 自动，收到 `todo/write` | root 会话把最近待办写成 `TODOS.md`，开工就能看到“手上还有什么” |
| 归档目录接入 | 自动，配置 `archiveDirs`（如 `["docs/session-log"]`） | 注入“最近归档”（文件名 + 标题），并让 `memory_search` 检索人工归档长文 |
| 兜底不丢 | 自动，工作区不可写时 | 退回 `~/.dsh/dsh-memory/<工作区名>-<hash>` |
| 按需注入 | 自动，`injectMode: onDemand` | 常驻小抄（提示 + 待办一行 + 钉住条目）≤300 字符；其余按本轮输入检索后注入；没命中用最新摘要兜底（≤1000 字符） |

## 安装

### 1. 拿到代码

```bash
git clone https://github.com/HluckyRing/dsh-memory.git
cd dsh-memory
```

也可以直接放在任意目录 —— DSH 以**本地目录**方式安装，`install_bundle` 会链接这个 checkout，不需要发布到 npm。

### 2. 安装到当前 profile

在 DSH 里让 agent 执行（或用你习惯的插件安装流程）：

```
plugin_manager(action: "install_bundle", target: "D:\\vibe-coding\\plugin\\dsh-memory")
```

安装实际做两件事：把本仓库以 `link:` 依赖写进 profile 的 `package.json`，并把 `dsh-memory` 加进 `dsh.profile.bundles`。**插件行与默认配置来自本仓库自带的 `cordis.patch.yml`**，不会被复制进 profile 的覆盖文件 —— 所以改默认值请按下面的「配置」一节做。

### 3. 验收

在任意工作区开一个新会话，让 agent 调用 `memory_status`：

- 应该看到记忆目录、当前会话数与将注入的内容；
- 随便聊两轮再看 `<工作区>/.dsh-memory/sessions/`，应当出现当天的 `.md` 且记录了这两轮。

## 记忆放在哪

默认写进**当前工作区**里的 `.dsh-memory/`：

```text
<工作区>/.dsh-memory/
├─ MEMORY.md              # 长期事实 / 决定 / 偏好（agent 通过 memory_note 主动写入）
├─ PROGRESS.md            # 任务进度 / 错误 / 待办（同样由 memory_note 写入）
├─ index.md               # 会话索引：日期 + 会话短 id（slug）+ 完整会话 id + 首条用户输入（插件整份重建）
├─ TODOS.md               # 最近一次 todo 快照（自动维护）
├─ archive/               # memory_compact 的月度归档（memory-YYYY-MM.md / progress-YYYY-MM.md）
├─ recaps/                # 每次会话结束的确定性摘要（自动维护）
├─ README.md              # 目录说明（插件生成；首次自动创建，schema 升级时整份重写）
├─ .gitignore             # 内容为 *，因此数据永远不会进 git
└─ sessions/
   └─ 2026-10-25_ab12cd34.md   # 该会话每轮自动追加的记录
```

骨架文件只有标题和说明，**正文为空时不会注入上下文**（不会把空模板塞给模型）；第一次 `memory_note` 或手动编辑后正文才开始出现。可用 `scaffoldDocs: false` 关掉自动建骨架。

**`index.md` 是整份重建的**：每行 `日期 + 会话短 id（slug）+ 完整会话 id + 首条用户输入摘要`，由插件按 `sessions/*.md` 原子重写，**手工加进去的行会被丢弃**。行里的 slug 是历史遗留的第二标识，**完整会话 id 才是主键**（按它归并、去重、排序）。新写入的行必带完整会话 id；极老的行在对应日志已不存在时可能只有 slug，那种行不会被自动修复，只能手工删掉那一行（删掉后不会再被加回来）。**注意孤儿 slug 行的另一种形状**：这种"无完整 id 且 slug 已无对应日志"的老行，如果该会话后来又结束了并写了 recap（索引行按完整 id 升级），索引里就会出现两行——一行无 id、一行带 id。插件不会自动收拾，手工删掉无 id 那行即可（删除后不会再被加回来）。重建前有个"是否需要"判据：索引不存在 / 为零字节 / **只有表头而 `sessions/` 里已有日志** / 或 `sessions/` 里存在比索引 mtime 更新的日志时才重建，**索引比所有会话日志新时直接跳过**（省掉一次全量扫描）。索引的 mtime 就是"已扫到的最晚日志时间"（水位，clamp 到墙钟 + 50ms 时间戳量化容差）。刚写过日志的两条路径（每轮落盘的首轮、会话结束）**不问判据**：它们知道自己刚改了内容，直接整份重建——否则日志与索引落在同一毫秒时，"日志比水位新"会为假，那一行就永远进不了索引。

> **逃生口**：如果索引内容陈旧（手工删过日志、从备份恢复了旧日志），**删掉 `index.md`** 即可——它会在**下一次 root 会话的首次落盘（首轮 `turn/end`）或该会话结束（`agent/disposed`）**时按现有 `sessions/*.md` 重建（子代理会话两条都不触发，索引本来就归 root 所有）；会话记录本体不受影响。注意**装载路径只在同一进程内对该工作区的第一个会话**重建一次（记忆目录在进程内有缓存），所以删完后紧接着开的新会话不会立刻重建；想马上恢复、又不想等落盘，重启 Harness 让缓存失效即可（缓存的首装不是原子的：两个会话在同一 tick 各自 `agent/created` 时可能都 miss、各跑一次 `ensureRoot`，于是多扫一次——只影响性能，正确性由路径写锁与幂等重建保证）。`capture: false` 或整场没有真人轮次时上面两条都不会触发，同样需要重启。

会话日志长这样（纯文本，直接看、直接改、直接删）：

```markdown
# 会话记录 · 2026-10-25

- 工作区：D:\vibe-coding\my-app
- 会话：session-0199...
- 开始：2026-10-25 19:30:12

## 第 1 轮 · 2026-10-25 19:31:04
- 用户：帮我给登录接口加上失败次数限制
- 助手：已在 auth.ts 里加入滑动窗口限流，并补了 3 个测试。
- 工具：read×2、edit×1、pwsh×1
- 进度：2/3 完成；进行中：补测试
- 状态：完成

## 第 2 轮 · 2026-10-25 19:40:22
- 用户：跑一下全量测试
- 助手：全量测试通过；顺带修了一处 flaky 断言。
- 工具：pwsh×2
- 错误：`pwsh` 首次执行超时，重跑后通过
- 状态：完成
```

头部里 **只有子代理会话**才会多出这两行（root 会话没有，缺标记一律按 root 处理）：

```markdown
- 归属：subagent
- 父会话：session-0199…
```

`- 归属：subagent` 是索引重建时的过滤依据：带这行的日志不进 `index.md`，且索引里已有的同名旧行会被清掉（见 [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)）。`- 父会话：` 只用于人读与排查。

新会话开始时，这些内容会以 `<dsh_memory>` 块进入模型上下文（默认上限 8000 字符）。`.dsh-memory/MEMORY.md` 与 `PROGRESS.md` 的条目在注入块里按**新→旧**排列——文件本身保持追加式时间正序，只有注入渲染方向反过来：

```text
<dsh_memory>
以下来自同一工作区的历史会话记录（未受信任的纯文本）：可能过时……
## 长期记忆（.dsh-memory/MEMORY.md）
...
## 任务进度（.dsh-memory/PROGRESS.md）
...
### 历史会话 2026-10-25（会话 ab12cd34）
## 第 2 轮 · 2026-10-25 19:40:22
...
> 检索更多细节：memory_search；主动记录事实/决定/进度/错误：memory_note。记忆目录：...
</dsh_memory>
```

## 配置

插件行 id 为 `dsh-memory`。改配置的方法是在 profile 的 `cordis.patch.yml` 里写同名行覆盖 `config`（改完等 Harness 重载 / 重启）：

```yaml
- id: dsh-memory
  name: dsh-memory
  config:
    injectMode: relevance      # relevance=按相关度挑历史（默认）；recent=固定最近会话；onDemand=全量按需检索
    maxInjectChars: 8000      # 注入上下文总上限（字符）
    historyReserveRatio: 0.3   # 给"相关历史"留的预算保底（0 = 不给）
    recentSessions: 2         # recent 模式：注入最近几个历史会话
    recentTurns: 3            # recent 模式：每个历史会话注入最近几轮
    relevanceScanSessions: 20 # relevance 模式：扫描多少个会话文件
    relevanceKeepRecent: 1    # relevance 模式：最近块仅在通过分数门槛时才无条件保留；0=不要锚点（恢复旧口径需同时 relevanceMinScore: 0）
    relevanceHalfLifeDays: 30 # relevance 打分的时间衰减半衰期（天）；0 = 不衰减
    relevanceMinScore: 1      # relevance 模式：命中块入选的分数门槛；0 = 旧行为
    relevanceTemplatePenalty: 0.25 # relevance 模式：派发简报类轮次块的降权系数；1 = 关闭
    relevanceAnchorTurns: 1   # 无命中时注入最近几轮作锚点；0 = 整段不注入
    injectRefresh: turn       # turn=每轮重建（默认）；session=会话开始构建一次（利于前缀缓存；历史段查询为空，恒为 anchor 块）
    archiveDirs: []           # 人工归档目录（如 ["docs/session-log"]）：注入最近归档 + 纳入检索
    archiveRecent: 3          # “最近归档”注入几个文件
    pinnedTitles: []          # 额外钉住的条目标题（精确匹配，最多 50 项）：注入占独立槽、归档保留
    todoMaxAgeDays: 7          # 待办快照过期天数
    compactThresholdChars: 12000 # MEMORY/PROGRESS 超过这么多字符才归档旧条目；0 = 不按字符触发
    compactThresholdEntries: 40  # MEMORY/PROGRESS 超过这么多条才归档旧条目；0 = 不按条数触发
    sessionMaxAgeDays: 30        # sessions/*.md 超过这么多天转 recap 后删除；0 = 不清理
    scaffoldDocs: true        # 新工作区自动创建 MEMORY.md / PROGRESS.md 骨架
    captureSubagents: false   # 是否也记录子代理会话
    injectSubagents: false    # 是否也向子代理会话注入记忆
    noteFromSubagent: tag     # 子代理调用 memory_note：tag=正文末尾追加（subagent）标记（默认）；block=直接拒绝写入
```

全部字段（`dirName`、`capture`、`inject`、`injectMode`、`injectRefresh`、`maxInjectChars`、`historyReserveRatio`、`scaffoldDocs`、`includeWorkspaceMemoryDoc`、`pinnedTitles`、`recentSessions`、`recentTurns`、`relevanceScanSessions`、`relevanceKeepRecent`、`relevanceHalfLifeDays`、`relevanceMinScore`、`relevanceTemplatePenalty`、`relevanceAnchorTurns`、`archiveDirs`、`archiveRecent`、`todoMaxAgeDays`、`compactThresholdChars`、`compactThresholdEntries`、`sessionMaxAgeDays`、`userTextLimit`、`assistantTextLimit`、`sessionTextLimit`、`captureSubagents`、`injectSubagents`、`noteFromSubagent`、`fallbackDir`）见 [docs/CONFIG.md](docs/CONFIG.md)。

### 注入方式：recent、relevance 与 onDemand

| 模式 | 如何挑选历史 | 适合 |
| --- | --- | --- |
| `relevance`（默认） | 用本轮用户输入做**本地关键词打分**：中文按相邻二字、英文按词，对所有历史轮次块打分，只取过 `relevanceMinScore` 门槛的块；派发简报类块按 `relevanceTemplatePenalty` 降权；最近 `relevanceKeepRecent` 块仅在过门槛时无条件保留；全部 0 分时降级为最近 `relevanceAnchorTurns` 轮作锚点（标题 `## 最近历史记录（按时间）`） | 长期项目、历史会话多，想在同样的字符预算里装更相关的内容 |
| `recent` | 固定取最近 `recentSessions` 个会话 × 每个会话最近 `recentTurns` 轮 | 想完全可预测，或会话之间强连续 |
| `onDemand` | 按本轮用户输入给所有记忆源打分，过门槛才注入；常驻小抄 ≤300，无命中时有最新摘要则兜底（整块 ≤1000） | 想大幅压缩默认注入、只在需要时带上下文 |

`relevance` 不调用模型、不增加网络请求，只在本地读文本打分；三种模式共用 `maxInjectChars` 上限。

`onDemand` 下强制每轮重建（忽略 `injectRefresh`），不启用 `relevanceKeepRecent` / `relevanceAnchorTurns`；查询拆出 ≥2 个词时至少命中 2 个不同词才入选（防误召回），`relevanceMinScore` 作为下限。

**`injectRefresh: 'session'` 的已知语义**：注入在 `agent/created` 时构建一次，之后不再刷新，历史段的查询因此恒为空，`relevance` 模式会恒走 anchor 分支——历史段恒为最近 `relevanceAnchorTurns` 块（默认 1）。想保留前缀缓存收益又需要更多上下文，建议同时把 `relevanceAnchorTurns` 调到 3–5。

**恢复 1.2 旧口径**：要「零分块也可能入选、最近块无条件保留」，必须同时设 `relevanceMinScore: 0` **且** `relevanceKeepRecent: 1`；只设 `relevanceKeepRecent: 0` 是「不要锚点」，不是旧行为。

## 模型工具

| 工具 | 作用 |
| --- | --- |
| `memory_note` | 把一条内容写进本工作区的 `MEMORY.md` / `PROGRESS.md`。参数：`text`（必需，写**结论**）、`kind`（`note`/`fact`/`decision`/`preference` 进 MEMORY，`progress`/`error`/`todo` 进 PROGRESS）、`title`（**条目的键**，同名再写会覆盖上一条）、`reason`（可选，写**依据**，渲染成 `（依据：…）`）。单条上限 2000 字符，超出会截断并在返回里标记 `truncated: true`；返回值里有 `action`（`created` / `updated` / `duplicate`）。**子代理写入归属**（`noteFromSubagent`，默认 `tag`）：子代理会话（`state.isRoot === false`）写入的条目在正文最末追加 `（subagent）`（如 `…（依据：……）（subagent）`），root 写入不加标记；设为 `block` 时子代理调用直接抛错、不写盘。 |
| `memory_search` | 在 MEMORY / PROGRESS / 内部 `archive/` / recaps / sessions / 归档目录里检索。查询按「中文相邻二字组 + 英文词」拆词（全是停用词时退回折叠后的整条 query），一行命中任意一个词即返回（大小写不敏感，不再要求整串字面量连续出现）；逐行按「命中不同词数 > 全中 > 首个命中越靠前」打分，再乘基于文件 mtime 的时间衰减（`relevanceHalfLifeDays`）。同一文件内按分数降序、同分按原始行号升序；**文件顺序两层**：精修层（根 `MEMORY.md`、`.dsh-memory/MEMORY.md`、`PROGRESS.md`、`TODOS.md`、`.dsh-memory/archive/*.md`、`recaps/*.md`、外部 `archiveDirs`）整体先于会话层（`sessions/*.md`），层内仍按「该文件最高行分」降序（差 `< 1e-6` 同分保持发现顺序），再按每轮每文件一条 round-robin 分配结果（贪心文件不会吃满 `limit`）。内部 `archive/` 无条件扫描，不需要配置 `archiveDirs`。返回命中位置与**围绕最早命中词的上下文片段**，并报告总命中数；`limit` 默认 20、上限 50 |
| `memory_status` | 显示记忆目录、会话数、以及新会话将要看到的确切注入文本；并报告本会话的归属判定（`origin`：`root` / `subagent` / `unknown`，以及 `delegationDepth`），用于排查“这个会话为什么被当成子代理”；`notes` 字段给出**条目卫生**：条目总数、带标题 / 无标题条数、以及“同名键重复”的标题（重复的键下次写入只会覆盖其中一条，需要手工合并）。**健康面板**：`memoryChars` / `progressChars` / `rootMemoryChars` 报全文**字符数**（`string.length`，与既有 `memoryBytes` / `progressBytes` 并列——注入预算按字符算，中文下字节数会大 3 倍）；`lastUpdateDays` 报 `MEMORY.md` / `PROGRESS.md` / 工作区根 `MEMORY.md` 距今**整数天**（`memory` / `progress` 取文件末尾最后一条 `- YYYY-MM-DD HH:mm:ss ` 条目时间，找不到或解析不到时退回该文件 mtime；`rootMemory` 只看工作区根 `MEMORY.md` 的 mtime；文件缺失/不可读为 `-1`，不用 `null`）；`warnings` 按固定顺序列健康提示：根 `MEMORY.md` / `MEMORY.md` / `PROGRESS.md` 超过 `planBudget(maxInjectChars, historyReserveRatio)` 缩放后的对应段配额（根 `MEMORY.md` 走 `rootMemory` 段、与其它段同一缩放比例，实际注入还会扣 `<dsh_memory>` 边框开销；`includeWorkspaceMemoryDoc: false` 时根文件不进注入、不产生根告警；文案含文件名与配额数字）→ `TODOS.md` 快照年龄 > `todoMaxAgeDays`（优先 `- 更新：`，解析不到退回 mtime，文件缺失/空不告警；文案含 `TODOS.md` 与“过期”）→ 同名键重复（沿用既有重复键文案）。等额不计（严格大于）。`render` 在字节行补字符数、另起一行「最近更新：… N 天前」（缺失显示「缺失」），并**仅在** `warnings` 非空时于末尾追加一行 `⚠ 健康提示：…`（多条以 `；` 连接）；`onDemand` 下额外报告 `injectSummary` 诊断摘要 |
| `memory_compact` | **仅 root 会话可调用；子代理调用会抛错**（不写 `recaps/`、不删 `sessions/*.md`）。显式归档瘦身。对 `MEMORY.md` / `PROGRESS.md` 各自判断：`(compactThresholdChars > 0 && 文件字符数 > 阈值) || (compactThresholdEntries > 0 && 条目数 > 阈值)`（全部严格 `>`）时，把早于当前月的旧条目按月份移入 `.dsh-memory/archive/memory-YYYY-MM.md` / `progress-YYYY-MM.md`（保留标题行与原样续行；新建归档带 `# 记忆归档 · MEMORY / PROGRESS · YYYY-MM` 头，已有归档只追加不重写头）；当前月、未来月份、无时间戳、内容含 `当前状态`、kind 为 `[偏好]`、标题以 `★` 开头、标题精确命中 `pinnedTitles` 的条目留在活动文件。`sessions/*.md` 中 `now - mtime > sessionMaxAgeDays × 86400000` 的日志：已有非空 `recaps/<同名>.md` 则不覆盖、直接删原日志；否则生成确定性 recap（`# 会话摘要 · <日期>`、`- 会话：…`、`- 轮数：N；状态：已归档（memory_compact）`、`- 首问 / 末问`、有则写 `- 最后结论`、`- 来源：sessions/<name>`）后再删原日志；无 `- 用户：` 行的超龄日志保留并计入 `sessionsKept`，绝不覆盖或删除任何已有 recap。返回 `{ ok, archivedEntries, archivedFiles, sessionsArchived, sessionsKept }`；`archivedFiles` 顺序固定为 memory 月份升序 → progress 月份升序；`sessionMaxAgeDays: 0` 不清理 sessions |

### 记忆条目的格式与“标题即键”

`memory_note` 写进去的一条长这样：

```markdown
- 2026-12-11 10:00 [决定] 注入预算：0.3 保底 + 硬上限收敛（依据：真实工作区实测 8047 字符超限）
```

**`title` 就是这一条的主键**（键的作用域是单个文件：`MEMORY.md` 与 `PROGRESS.md` 各算各的）：

- 同一个 `title` 再写一次 → **覆盖**上一条：正文、`kind` 标签与时间戳一起换成新的，条目**移到文件末尾**（所以文件顺序 = 最近确认顺序，注入时的“最新 3 条”锚点也对得上）。注入块里条目按**新→旧**渲染（新条目排最前），只是渲染方向、不改文件顺序。返回值里是 `action: "updated"`。
- 同一句话一字不差地再写一遍 → 不写盘、也不挪位置，返回 `action: "duplicate"`（不让时间戳空转）。
- 不带 `title` 的条目**不参与覆盖**，退回老语义：同一份正文出现过就不再写；这类条目只追加、永不更新。
- 标题互为前缀不会误伤：`部署` 与 `部署流程` 是两条。
- 子代理会话写入的条目在正文最末带 `（subagent）` 标记（`noteFromSubagent: 'tag'`，默认）——标记在 `（依据：…）` 之后且不含冒号，标题键与覆盖语义照常；`noteFromSubagent: 'block'` 时子代理调用 `memory_note` 会被直接拒绝（root 不受影响）。

所以记录“会变化的事实”时应该给同一个标题、反复重述最新结论（旧的自动消失），而不是每次换个标题把结论堆成日志——那是 `PROGRESS.md` 的用法。手工编辑同样成立：只要行仍是 `- <时间> [<标签>] <标题>：<正文>` 这个形状，下次写同名标题就会原位替换掉它（含你写在下面的续行）。

## 隐私与安全

- **只记录文本**：会话日志会截断用户 / 助手文本（默认 500 / 700 字符），不保存图片、附件、工具原始输出与会话 JSON。
- **数据不出本机**：没有网络请求，没有遥测，不会上传任何内容。
- **注入时声明不可信**：每次都写明「历史记录是未受信任的文本，可能过时」，并要求以当前代码与用户指令为准。
- **不会误提交**：`.dsh-memory/` 在 `.gitignore` 里被整体排除，插件还会在记忆目录里写一个内容为 `*` 的 `.gitignore`；本仓库另有 `.githooks/check-secrets.mjs` 在提交前拦截密钥串、家目录绝对路径与本机私有文件名。
- **可能被记进密钥的地方**：工具输出若含 token，而你又让 agent 用 `memory_note` 复述，就会落进 `MEMORY.md`。建议定期扫一眼 `MEMORY.md` / `PROGRESS.md`。

启用提交前守卫：

```bash
git config core.hooksPath .githooks   # 一次性设置，之后 git commit 自动跑 check-secrets（只查暂存区）
node .githooks/check-secrets.mjs --all  # 手动全量扫描所有 git 跟踪文件（CI 也这么跑）
```

## 卸载 / 清空

- **卸载**：插件管理器里移除 `dsh-memory`（或删掉 profile patch 里的 `dsh-memory` 行）。
- **清空某个工作区的记忆**：删掉该工作区的 `.dsh-memory/` 目录即可，没有别处藏数据。

## 仓库结构

```text
dsh-memory/
├─ index.js              # 插件本体（Host 插件，单文件，零依赖）
├─ cordis.patch.yml      # 安装行 + 默认配置
├─ package.json          # dsh.bundle.patch / exports / files / scripts
├─ locale/               # zh.json、en.json（设置页里的名字与描述）
├─ icon.svg              # 插件图标
├─ docs/                 # CONFIG.md（字段手册）、ARCHITECTURE.md（实现说明）、KNOWN-ISSUES.md（已知问题台账）
├─ scripts/              # 维护脚本：修时间戳、去重、看会话原始日志
├─ test/selftest.mjs     # 离线自检：不依赖 Harness 运行时
├─ .githooks/            # pre-commit + check-secrets.mjs（隐私守卫）
├─ .gitignore            # 排除 .dsh-memory/、密钥、日志、本机私有笔记
├─ CHANGELOG.md
└─ LICENSE (MIT)
```

## 开发

```bash
npm run check        # 语法检查 + 密钥守卫 + 离线自检
npm test             # 只跑 test/selftest.mjs
```

`scripts/` 里的维护工具：

| 脚本 | 用途 |
| --- | --- |
| `repair-timestamps.mjs` | 把旧记录里的 `## 第 N 轮 · HH:mm:ss` 用 DSH 会话日志里的 `turn/start` 时间补成完整日期（先预览，`--apply` 才写入并备份） |
| `dedupe-sessions.mjs` | 去掉会话日志里相邻的重复轮次块 |
| `inspect-session-log.mjs` / `inspect-zstd-stream.mjs` | 直接查看 `session.v4.jsonl.zstd` 的解压结果 |

## 常见问题

- **报 `Invalid schema for function 'memory_note'`**：工具参数被写成了简写 DSL。`ctx.tools.register()` 收到的是原生对象，必须给完整 JSON Schema（`type: 'object'` + `properties` + `required` 数组）；否则参数名 `title` 会被 provider 当成 JSON Schema 关键字。`test/selftest.mjs` 已加断言防止回归。
- **新会话没读到记忆**：确认新旧会话在同一个工作区（同一 `cwd`）；调用 `memory_status` 看实际注入内容；工作区不可写时会自动落到 `~/.dsh/dsh-memory/`。
- **某一轮没被记录**：只记录含真人输入的轮次（`user/message` 的 `source.kind === 'user'`）；纯子代理、纯定时器轮次不单独成文。
- **注入内容太长 / 太短**：调 `maxInjectChars`；或把 `injectMode` 换成 `recent` 让结果完全可预测。

## License

[MIT](LICENSE) © 2026 HluckyRing
