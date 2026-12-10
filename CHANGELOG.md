# 更新日志

**dsh-memory（工作区记忆）** —— 把同一工作区每一轮对话的关键信息写成本地 Markdown，并在新会话开始时把相关历史注入上下文。

本项目遵循 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/) 风格，版本号遵循 [语义化版本](https://semver.org/lang/zh-CN/)。

## [Unreleased]

### 新增
- **`memory_note` 的 `title` 成为条目主键（同名覆盖）**：同一个 `title` 再写一次，旧条目整块替换（含手工写的续行）、时间戳与 `kind` 标签一起刷新、条目移到文件末尾——文件顺序即最近确认顺序，注入时的"最新 3 条"锚点也跟着对得上。键的作用域是单个文件，标题互为前缀不会误伤；同一句话一字不差地再写一遍返回 `duplicate` 且不写盘。不带 `title` 的条目仍是"只追加 + 同正文查重"的老语义。返回值新增 `action`（`created` / `updated` / `duplicate`）与 `updated`。
- **`memory_note` 新增可选 `reason`**：把"依据"（为什么、怎么验证的）和"结论"分开，渲染成 `（依据：…）` 跟着条目走；只改 `reason` 也算一次更新。
- **`memory_status` 增加条目卫生报告（`notes`）**：条目总数、带标题 / 无标题条数、以及"同名键重复"的标题清单（重复的键下次写入只会覆盖其中一条，需要手工合并）。无标题条目只追加、永远不被覆盖，所以这个数字是"标题这个键有没有被用起来"的直接读数。口径与 `upsertNoteEntry()` 一致（标题取到第一个冒号；键的作用域是单个文件，同名标题跨文件不算重复）。自检从 97 条增至 98 条，并用变异守卫锁住"键必须带文件名"这一点。
- **`upsertNoteEntry()` 纯函数**：把上面这套写入语义从工具 handler 里提出来，整份文本进、整份文本出，自检直接锁 `created` / `updated` / `duplicate`、多行条目、前缀标题与无标题回退。自检从 95 条增至 97 条。
- **归档目录接入（`archiveDirs`）**：把 `docs/session-log/` 这类人工归档目录接入记忆——注入“最近归档”（文件名 + 标题）并让 `memory_search` 检索长文，`archiveRecent` 控制注入条数；绝对路径与含 `..` 的写法会被忽略。
- **会话结束摘要**：`agent/disposed` 时写 `recaps/<日期>_<会话>.md`（轮数、首末问、最后结论、状态、工具、错误），并把 `index.md` 的索引行升级为“首问 → 末问（N 轮，状态）”；新会话注入“上次会话摘要”。
- **待办快照**：收到 `todo/write` 时 root 会话覆盖写 `TODOS.md`，注入“待办快照”，开工即可看到手上还有什么。

### 变更
- **会话归属改为显式标记判定**：只看会话记录里的 `origin` / `parentSession` / `delegationDepth`，`roots()` 仅用于正向确认 root；拿不到标记一律按 root（失败方向：宁可多记噪音，不静默丢根会话）。子代理日志头部写 `- 归属：subagent` + `- 父会话：<id>`，索引重建据此跳过并清理旧行。
- **`memory_status` 报告归属**：返回值与展示新增 `origin` / `delegationDepth`，用于排查"这个会话为什么被当成子代理"。
- **`index.md` 格式**：索引行为 `日期 + 会话短 id（slug）+ 完整会话 id + 首条用户输入摘要`，**完整 id 成为主键**、slug 只作历史遗留的第二标识与别名（表头说明与文档同步）；条数不再有 200 上限；索引仍是整份重建，自定义行会被丢弃（内容陈旧时删掉 `index.md` 即会重扫重建，时机见 `docs/CONFIG.md`）。
- **目录产物 schema 迁移到 v2**：记忆目录里的 `README.md` 按 schema 标记**整份重写**（用户写在该文件里的自定义段落会丢失），补齐 `index.md` / `TODOS.md` / `recaps/` 的说明；`MEMORY.md` / `PROGRESS.md` 只做表头改名——把插件自己生成的那行 `> 由 workspace-memory 维护：…` 换成 `> 由 dsh-memory 维护：…`，正文条目一律不动，用户写的引用块（`> 由 张三维护：…`、路径里带旧插件名的 `> 工作区：…`）也不动。
- **自检从 34 条增至 76 条**：新增归档目录注入/检索、会话摘要 + 待办快照 + 归档目录的端到端桥接，以及本轮的 `memory_status` 报告归属（含 schema 字段声明与"返回值字段集合 = schema 声明集合"的一致性）、"文档与实现不再自相矛盾"、"recap 整份重写持锁 + 并发读者看不到半份"与"归属门控/迁移说明与实现同一口径"。

### 修复
- **子代理不再污染工作区级产物**：`index.md` / `recaps/` / `TODOS.md` 收归 root 会话独占。原先靠 `ctx.agents.roots()` 判归属，而该运行时对子代理也会返回 `true`，于是子代理的索引行、摘要、待办快照会混进工作区记忆。
- **索引永久留重复行**：插件换过 slug 算法，同一会话的两份日志曾各占一行且"幂等地保持错误"。现在只按**完整会话 id** 归并，slug 仅作别名，老格式（无 id）的行用 slug 反查补齐。
- **并发写 `index.md` 丢行 / 乱序**：索引重建与摘要落盘的读-改-写统一走按路径排队的串行锁 + 原子写，读者不会看到写了一半的文件。`recaps/<日期>_<会话>.md` 的整份重写同样走按路径写锁 + 原子写：同一会话二次 finalize（插件重载后 `agent/disposed`、同 session id 重新 install 再结束）时，并发读的 `latestRecap` / 注入 / `memory_search` 只会读到旧全文或新全文。
- **索引重建此前每次装载都全量重扫**：新增"是否需要"判据（只 `stat` / `readdir`，不读内容），索引比所有会话日志新时直接跳过；`index.md` 的 mtime 改为**水位**（已扫到的最晚日志 mtime，clamp 到墙钟），并消掉"扫描窗口内落盘的日志永久缺席"的竞态。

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
