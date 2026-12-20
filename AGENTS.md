# AGENTS.md

## 1. 项目意图（30 秒背景）

- **一句话**：DSH 工作区记忆插件——同一工作区每轮对话自动记成 Markdown，新会话自动注入相关历史，并提供 `memory_note` / `memory_search` / `memory_status` 工具。
- **交付物 / 不做的**：单文件 Host 插件 `index.js`（纯 ESM、零依赖、无构建，Node ≥ 20，当前 v1.4.0）+ 离线自检 `test/selftest.mjs`；不做数据库、向量检索、知识图谱、LLM 蒸馏/模型调用、外部服务/API Key、侧栏面板；不拆 `index.js`。
- **领域词**：`root` / `subagent`（会话归属，仅 root 写 `index.md` / `recaps/` / `TODOS.md`）；`title`（`memory_note` 条目主键，作用域单文件，同名再写 = 覆盖）；`digest`（注入的 `<dsh_memory>` 文本，默认上限 8000 字符）；`relevance` / `recent` / `onDemand`（注入模式）；`KI-x`（`docs/KNOWN-ISSUES.md` 条目）。

## 2. 环境与入口

- **环境 / 命令**：Node ≥ 20（CI 20/22/24），Windows，零依赖无需 `npm install`。一键验证 `npm run check`（语法 + 密钥守卫 + 离线自检）；只跑自检 `npm test`；密钥全扫 `node .githooks/check-secrets.mjs --all`。
- **已知环境坑**：
  - `bash` 不可用（`SUBPROCESS_EXECUTABLE_NOT_FOUND`），用 `pwsh`（不支持 `&&`；中文先设 `[Console]::OutputEncoding = [System.Text.Encoding]::UTF8`）；行号用 `Select-String`/node 读（`Get-Content` 在本仓库不可靠）。
  - `pwsh` 报 Win32 5 或 `win_bash` 报 `SANDBOX_UNSUPPORTED`：按提示用 `danger-full-access` 重试一次，别反复重试同一沙箱命令。
  - MSYS `sh.exe` 起不来时 pre-commit 会失败：手动跑 `node .githooks/check-secrets.mjs` 通过后再 `git commit --no-verify`。

## 3. 什么算完成（Definition of Done）

- [ ] `npm run check` 退出码 0 且输出 `ALL SELFTESTS PASSED`（含语法、密钥守卫、台账机检）；没绿不许说"完成"
- [ ] 新/改用例在旧实现上**真红**、新实现上真绿（必要时变异验证）；没有新增未说明的 TODO / 跳过 / 放宽断言
- [ ] 文档同步：行为/配置 → `docs/CONFIG.md`、`docs/ARCHITECTURE.md`、`README.md`；新发现 → `docs/KNOWN-ISSUES.md`；版本 → `CHANGELOG.md` + `package.json`

## 4. 工作方式（Agent 的固定动作）

1. **先跑 `npm run check` 确认起点是绿的**；小步改 → 立刻再跑 → 红则诊断根因、修、重跑。
2. **测试只测行为，不抄实现**：换个写法这个断言还会挂吗？不会就是同义反复；断言要能抓到旧实现的缺陷。
3. 需求不确定或影响面大：先做最小改动，回复里列「**待确认：…**」，不猜大方向。
4. 执行实现计划用 `subagent-driven-development`：每任务全新实现者 + 独立任务审查者（规格 + 质量），收尾整分支宽范围审查；不并行派多个实现者（都改同一对文件）。
5. 同一错误出现第 2 次：停下来升级成检查（selftest / 脚本），并在 §8 记一行。

## 5. 约定（只写代码里看不出来的）

- `index.js` 单文件不拆；可测纯函数放顶层并进 `__test` 导出；断言只写在 `test/selftest.mjs`；`scripts/` 不参与插件运行时。
- 插件本体只用 `node:` 内置模块；2 空格、无分号、单引号、LF、UTF-8（`.editorconfig`）；注释只写「为什么」，预算/不变式数字写清推导。
- 注入长度按字符（`string.length`），别和 `Buffer.byteLength` 混用；`usedChars === 渲染文本长度` 是硬不变式。
- 只有 root 写工作区级产物（`index.md` / `recaps/` / `TODOS.md`），子代理只写自己的 `sessions/*.md`。
- 一个任务一个提交，`<type>(memory): <做了什么>`；`.dsh-memory/`、`.superpowers/` 永不入库；`docs/superpowers/` 是带日期存档，旧表述不改（KI-9）。

## 6. 红线（做了就回滚）

- 不删/不跳过/不放宽自检断言来让 `npm run check` 变绿；不 mock 掉被测对象本身。
- 不把 `.dsh-memory/`、`.superpowers/`、密钥、家目录绝对路径提交进库；不拿 `--no-verify` 绕过真实告警。
- 不在 `main` 上直接实现计划：先建 worktree；已有 worktree `dsh-memory-injection-budget` 不属于当前工作，别动。
- 不为错误做法写辩解，也不因一次小纠正新增"铁律"。

## 7. 出问题时的处置

- 环境/依赖报错：先对照 §2；`node -v` 确认 Node ≥ 20。
- 验证失败：只跑 `npm test` 定位 `FAIL` 标签；Windows 偶发 `EPERM` / 时间戳失败先连跑几次区分 flaky 与真红，真红按根因修。
- 要人决定的事（改需求、删数据、动公开接口/配置默认值、发布/合并/推送）→ 停下来问；找不到信息按 `docs/ARCHITECTURE.md` → `docs/CONFIG.md` → `docs/KNOWN-ISSUES.md` → `git log` / `CHANGELOG.md` 查，不编造。

## 8. 踩过的坑（规则从这里长出来）

| 日期 | 现象 / 错误 | 根因 | 已升级为 |
|---|---|---|---|
| 2026-11-08 | 记忆含 `{{...}}` 致整轮会话失败；工具参数被当 JSON Schema 关键字 | 上下文默认插值；`tools.register()` 用简写 DSL | `interpolate: false` + 原生 JSON Schema + 自检 |
| 2026-12-07 | 27 个子代理被误判 root 写脏索引；Windows CI 偶发 EPERM / 水位失败 | agent 树推断归属；时间戳 50ms 量化 + 等待过短 | `resolveSessionOrigin()` + 水位 clamp + 自检 |

> 提醒：这里只留"还没被自动化吃掉"的经验；已经被检查覆盖的，写一行留痕即可。
> 本文件不设变更记录——历史看 `git log -p AGENTS.md`；项目要写史就写进 `docs/`。
