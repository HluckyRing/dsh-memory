# dsh-memory 注入预算与检索质量 实现计划

> **面向 AI 代理的工作者：** 必需子技能：使用 superpowers:subagent-driven-development（推荐）或 superpowers:executing-plans 逐任务实现此计划。步骤使用复选框（`- [ ]`）语法来跟踪进度。

**目标：** 让 8,000 字符的注入预算装到"最该看的东西"——按配额分配而不是按顺序贪心（相关历史不再被饿死），从 MEMORY/PROGRESS 里按相关度挑条目而不是按字符头尾剪，并让 `memory_search` 返回的片段一定包含关键词。

**架构：** 五处改动按依赖顺序叠加——①纯函数 `planBudget()` 把"各段配额 + 历史保底"算成一张表；②`buildDigest()` 改成"先算配额、再逐段渲染、未用满的额度回流给历史"；③新增 `stripScaffoldHeader()` 与 `pickEntries()`，让 MEMORY/PROGRESS 从"头尾剪"变成"条目级挑选"；④`todoSnapshotForDigest()` 与 `clipIndexForDigest()` 两个小渲染器分别修掉"过期待办"和"索引保留最旧行"；⑤`memory_search` 改成"两阶段收集 + 文件轮转 + 命中居中片段"。

**技术栈：** Node ≥20 ESM、`node:fs/promises`、`node:assert/strict`、离线自检 `node test/selftest.mjs`。

**前置：** 建议先完成 `2026-12-07-dsh-memory-record-ownership-and-index.md`（索引格式带完整 id、子代理不再污染窗口）。本计划不依赖它——`clipIndexForDigest()` 对两种索引行格式都成立——但两项都做完，相关历史窗口的噪音才会真正降下来。

---

## 背景：为什么必须改（执行者必读）

在真实工作区 `D:\Python\ai_rag_project` 用插件自己的 `__test.buildDigest` 复算（profile 实际配置 `maxInjectChars: 8000`、`archiveDirs: ["docs/session-log"]`）：

| 段 | 注入字符 | 说明 |
| --- | --- | --- |
| 根 `MEMORY.md` | 1,989 | 只有「开工/归档」进去了，`## 现状`、`## 待办` 被整段丢弃 |
| `.dsh-memory/MEMORY.md` | 2,928 | 21 条里只有 7 条可见 |
| `PROGRESS.md` | 1,634 | 43 条里只有 2 条可见 |
| `TODOS.md` | 419 | 3 天前、10 项全 `[x]` 的过期快照 |
| `recaps/` 最新一篇 | 668 | 只注入最新 1 篇 |
| `index.md` | 324 | 配额 1,200，只剩 324 |
| **最近归档** | **0** | `archiveDirs` 配了，一次没生效 |
| **相关历史轮次** | **0** | `relevance` 是默认模式，一次没生效 |
| 合计 | **8,047** | 已超 8,000 上限（溢出 marker 未计入预算） |

根因：`buildDigest()` 给各段写死 2000/3000/1600/900/700/1200 的配额，之和 ≈ 9,400 > 8,000，循环是"顺序贪心"，前面吃满后 `budget <= 0` 直接 `break`，排在最后的历史段永远为 0。

另外两个实测缺陷：

- **`memory_search` 的片段是坏的。** `index.js:1595` 用 `clip(collapse(lines[i]), 300)` 从**行首**截，而条目是 500–1,013 字符整行，关键词常在 300 之后。真实检索 `HyDE`：39 行命中返 20 行，其中 **10 行片段里看不到 "HyDE"**；`COVERAGE_SAMPLING` 10/13、`sources` 7/15 同样。
- **条目级相关度缺失。** `clipDoc()` 的头尾 30/70 剪法对"追加流水"是错的：给 `clipDoc` 2,000 字符的根 `MEMORY.md` 只保留了它首节（开工）和尾节（归档链接列表）。

---

## 文件结构

| 文件 | 职责 | 本计划的动作 |
| --- | --- | --- |
| `index.js` | 插件全部运行时逻辑 | 修改：新增 6 个纯函数、重写 `buildDigest()`、重写 `memory_search.execute` |
| `test/selftest.mjs` | 离线自检 | 修改：新增 6 个测试块、更新 2 处既有断言 |
| `docs/CONFIG.md` | 配置项权威说明 | 修改：新增 `historyReserveRatio` / `todoMaxAgeDays` |
| `README.md` | 用户文档 | 修改：配置示例与 `memory_search` 返回说明 |

`buildDigest()` 现在是 `index.js:829-937`（约 110 行），本计划把它重写成"配额驱动"版本，仍留在同一文件同一位置；不拆分文件，避免与另一份计划冲突。

---

### 任务 1：配额分配纯函数 `planBudget`

**文件：**
- 修改：`index.js:37-80`（`DEFAULTS` 增加 `historyReserveRatio`）
- 修改：`index.js:103-107`（新增 `clampFloat`）
- 修改：`index.js:144-170`（`resolveConfig` 接线）
- 修改：`index.js:825-829`（`buildDigest` 之前新增 `DIGEST_SECTIONS` / `MIN_SECTION_CHARS` / `planBudget`）
- 修改：`index.js:1764-1791`（`__test` 导出）
- 测试：`test/selftest.mjs`（新增测试块，放在 `injectRefresh defaults to turn…` 之前）

- [ ] **步骤 1：编写失败的测试**

在 `test/selftest.mjs` 里插入：

```javascript
  await test('planBudget reserves a floor for relevant history', () => {
    // 配额表之和 10000（2000+3000+1600+900+700+1200+600）> 预算，等比缩放
    const wide = t.planBudget(8000, 0.3)
    assert.deepEqual(
      wide.sections.map((section) => section.limit),
      [1120, 1680, 896, 504, 392, 672, 336],
    )
    assert.equal(wide.historyLimit, 2400)
    assert.equal(wide.docsBudget, 5600)

    // 12000 预算
    const bigger = t.planBudget(12000, 0.3)
    assert.deepEqual(
      bigger.sections.map((section) => section.limit),
      [1680, 2520, 1344, 756, 588, 1008, 504],
    )
    assert.equal(bigger.historyLimit, 3600)

    // 极小预算：等比缩到 1000，历史仍拿到 30%
    const tiny = t.planBudget(1000, 0.3)
    assert.deepEqual(
      tiny.sections.map((section) => section.limit),
      [140, 210, 112, 63, 49, 84, 42],
    )
    assert.equal(tiny.historyLimit, 300)

    // ratio=0 锁住旧语义：历史为 0
    const legacy = t.planBudget(8000, 0)
    assert.equal(legacy.historyLimit, 0)
    assert.deepEqual(
      legacy.sections.map((section) => section.limit),
      [1600, 2400, 1280, 720, 560, 960, 480],
    )

    // 非法输入不抛错
    assert.equal(t.planBudget(Number.NaN, 0.3).historyLimit, 0)
    assert.equal(t.planBudget(8000, 9).historyLimit, 6400)
  })
```

- [ ] **步骤 2：运行测试验证失败**

运行：`node test/selftest.mjs`
预期：FAIL，`TypeError: t.planBudget is not a function`

- [ ] **步骤 3：编写实现代码**

① `DEFAULTS`（`index.js:37`）里在 `maxInjectChars` 之后加：

```javascript
  /** 注入预算里给"相关历史轮次"留的保底比例；0 = 退回旧行为（历史段可能为 0） */
  historyReserveRatio: 0.3,
```

② `clampInt` 之后（`index.js:107`）加：

```javascript
const clampFloat = (value, fallback, min, max) => {
  const n = Number(value)
  if (!Number.isFinite(n)) return fallback
  return Math.min(max, Math.max(min, n))
}
```

③ `resolveConfig()` 的返回对象里、`maxInjectChars` 之后加一行：

```javascript
    historyReserveRatio: clampFloat(c.historyReserveRatio, DEFAULTS.historyReserveRatio, 0, 0.8),
```

④ 在 `buildDigest()` 之前（`index.js:829` 上方）插入：

```javascript
/**
 * 注入段落配额表。历史轮次不在表里：它拿"预算减去所有固定段实际用量"的剩余，
 * 并额外享有 historyReserveRatio 的保底——否则成熟工作区里它恒为 0。
 */
const DIGEST_SECTIONS = [
  { key: 'rootMemory', quota: 2000 },
  { key: 'memory', quota: 3000 },
  { key: 'progress', quota: 1600 },
  { key: 'todos', quota: 900 },
  { key: 'recap', quota: 700 },
  { key: 'index', quota: 1200 },
  { key: 'archives', quota: 600 },
]

/** 小于这个额度的段落不值得注入（只够装一个省略标记），直接跳过、把额度让给历史。 */
const MIN_SECTION_CHARS = 60

/**
 * 把总预算切成"每段上限 + 历史保底"。纯函数，方便自检锁定数字。
 * 规则：先按 ratio 扣出历史保底，剩余额度按配额表等比缩放（配额表之和大于额度时）。
 */
function planBudget(maxInjectChars, historyReserveRatio = 0.3) {
  const total = Math.max(0, Math.trunc(Number(maxInjectChars) || 0))
  const ratio = Math.min(Math.max(Number(historyReserveRatio) || 0, 0), 0.8)
  const reserve = Math.trunc(total * ratio)
  const docsBudget = Math.max(0, total - reserve)
  const quotaSum = DIGEST_SECTIONS.reduce((sum, section) => sum + section.quota, 0)
  const scale = quotaSum > 0 ? Math.min(1, docsBudget / quotaSum) : 0
  const sections = DIGEST_SECTIONS.map((section) => ({
    key: section.key,
    limit: Math.trunc(section.quota * scale),
  }))
  const used = sections.reduce((sum, section) => sum + section.limit, 0)
  return { sections, docsBudget, historyLimit: Math.max(0, total - used) }
}
```

- [ ] **步骤 4：导出到 `__test`**

`index.js:1764` 的 `__test` 对象里加：

```javascript
  planBudget,
  DIGEST_SECTIONS,
```

- [ ] **步骤 5：运行测试验证通过**

运行：`node test/selftest.mjs`
预期：PASS `planBudget reserves a floor for relevant history`

- [ ] **步骤 6：Commit**

```bash
git add index.js test/selftest.mjs
git commit -m "feat(memory): 注入配额模型 planBudget，为相关历史留保底"
```

---

### 任务 2：`buildDigest` 改为配额驱动，溢出标记计入预算

**文件：**
- 修改：`index.js:829-937`（整个 `buildDigest` 重写）
- 测试：`test/selftest.mjs`（新增 1 个测试块 + 更新 `digest is capped by maxInjectChars`）

- [ ] **步骤 1：编写失败的测试**

在 `test/selftest.mjs` 的 `digest is capped by maxInjectChars` 之前插入。这个测试用与真实工作区同量级的文件布局（根 MEMORY 10KB、插件 MEMORY 12KB、PROGRESS 24KB、一份过期 TODOS、一篇 recap、10 行索引），断言"相关历史必须出现"：

```javascript
  await test('mature workspace still injects relevant history', async () => {
    const cwd = join(root, 'mature-workspace')
    const dir = await t.ensureRoot({ cwd, dir: '' }, config)
    let rootMemory = '# MEMORY.md\n\n> 注入上限 2000 字符\n\n## 开工\n\n- 开工条目\n\n## 现状\n\n'
    rootMemory += `- 现状条目${'甲'.repeat(40)}\n\n## 待办\n\n- 待办条目\n\n## 详细历史\n\n`
    for (let i = 1; i <= 60; i += 1) rootMemory += `- 归档链接 ${i} ${'乙'.repeat(30)}\n`
    await writeFile(join(cwd, 'MEMORY.md'), rootMemory, 'utf8')

    let memory = '# 长期记忆\n\n'
    for (let i = 1; i <= 21; i += 1) memory += `- 2026-11-01 [事实] 第 ${i} 条事实 ${'丙'.repeat(180)}\n`
    await writeFile(join(dir, 'MEMORY.md'), memory, 'utf8')

    let progress = '# 任务进度\n\n'
    for (let i = 1; i <= 43; i += 1) progress += `- 2026-11-02 [进度] 第 ${i} 条进度 ${'丁'.repeat(180)}\n`
    await writeFile(join(dir, 'PROGRESS.md'), progress, 'utf8')

    await writeFile(join(dir, 'TODOS.md'), '# 当前待办\n\n- 会话：session-old\n- 更新：2026-11-20 10:00:00\n\n- [x] 旧待办\n', 'utf8')
    await mkdir(join(dir, 'recaps'), { recursive: true })
    await writeFile(join(dir, 'recaps', '2026-11-20_old00001.md'), '# 会话摘要 · 2026-11-20\n\n- 轮数：3\n', 'utf8')
    await writeFile(
      join(dir, 'index.md'),
      `${'# 会话索引\n\n> 自动维护\n\n'}${Array.from({ length: 10 }, (_, i) => `- 2026-11-0${(i % 9) + 1} slug000${i}：第 ${i} 个会话`).join('\n')}\n`,
      'utf8',
    )
    await writeFile(
      join(dir, 'sessions', '2026-11-05_history.md'),
      '# 会话记录\n\n- 会话：session-history-01\n\n## 第 1 轮 · 2026-11-05 10:00:00\n- 用户：如何做跨文件取样\n- 助手：按文件轮流取样\n- 状态：完成\n',
      'utf8',
    )

    const matureConfig = t.resolveConfig({ maxInjectChars: 8000, injectMode: 'relevance' })
    const digest = await t.buildDigest(
      {
        cwd,
        dir,
        sessionId: 'session-mature-0001',
        slug: t.sessionSlug('session-mature-0001'),
        agent: {
          session: {
            deriveMessages: () => [
              { role: 'user', source: { kind: 'user' }, content: [{ type: 'text', text: '跨文件取样怎么做' }] },
            ],
          },
        },
      },
      matureConfig,
    )
    assert.ok(digest.length <= matureConfig.maxInjectChars, `digest ${digest.length} must fit the budget`)
    assert.match(digest, /相关历史记录|最近历史记录/u, 'relevant history must not be starved')
    assert.match(digest, /跨文件取样/u, 'the picked history block must be the relevant one')
    // 固定段仍然都在
    assert.match(digest, /工作区根目录 MEMORY\.md/u)
    assert.match(digest, /长期记忆/u)
    assert.match(digest, /任务进度/u)
    assert.match(digest, /会话索引/u)
  })
```

- [ ] **步骤 2：更新既有的"上限"断言**

`test/selftest.mjs:945-949` 的 `digest is capped by maxInjectChars` 里，把宽松断言改严（这是本任务的交付标准之一）：

```javascript
    assert.ok(digest.length <= tiny.maxInjectChars, `digest ${digest.length} must not exceed ${tiny.maxInjectChars}`)
```

- [ ] **步骤 3：运行测试验证失败**

运行：`node test/selftest.mjs`
预期：FAIL `mature workspace still injects relevant history`，第一条为 `relevant history must not be starved`（当前实现历史段为 0）

- [ ] **步骤 4：编写实现代码（整体替换 `buildDigest`）**

把 `index.js:829-937` 的 `buildDigest` 整个替换为：

```javascript
async function buildDigest(state, config) {
  const { cwd, dir } = state
  const query = config.injectMode === 'relevance' ? latestHumanText(state.agent?.session) : ''
  const head = ['<dsh_memory>', HISTORY_NOTICE, '']
  const footer = `> 检索更多细节：memory_search；主动记录事实/决定/进度/错误：memory_note。记忆目录：${dir}`
  const tail = ['', footer, '</dsh_memory>']
  const overhead = head.join('\n').length + tail.join('\n').length
  const bodyBudget = Math.max(0, config.maxInjectChars - overhead)
  const plan = planBudget(bodyBudget, config.historyReserveRatio)
  const limitOf = new Map(plan.sections.map((section) => [section.key, section.limit]))
  const blocks = []
  const addBlock = (key, heading, body) => {
    const limit = limitOf.get(key) ?? 0
    if (body === '' || limit < MIN_SECTION_CHARS) return
    blocks.push(`## ${heading}\n${clipDoc(body, limit)}`)
  }

  try {
    if (config.includeWorkspaceMemoryDoc) {
      const rootMemory = await readIfExists(join(cwd, 'MEMORY.md'))
      if (docBody(rootMemory) !== '') {
        addBlock('rootMemory', '工作区根目录 MEMORY.md（既有约定）', clipDoc(rootMemory.trim(), limitOf.get('rootMemory') ?? 0))
      }
    }
    const memoryDoc = await readIfExists(join(dir, 'MEMORY.md'))
    const memoryBody = docBody(memoryDoc)
    if (memoryBody !== '') {
      addBlock('memory', `长期记忆（${config.dirName}/MEMORY.md）`, memoryBody)
    }
    const progressDoc = await readIfExists(join(dir, 'PROGRESS.md'))
    const progressBody = docBody(progressDoc)
    if (progressBody !== '') {
      addBlock('progress', `任务进度（${config.dirName}/PROGRESS.md）`, progressBody)
    }
    const todosBody = docBody(await readIfExists(join(dir, TODOS_FILE)))
    if (todosBody !== '') {
      addBlock('todos', `待办快照（${config.dirName}/TODOS.md）`, todosBody)
    }
    const recap = await latestRecap(state)
    if (recap !== null) {
      const recapBody = docBody(recap.text)
      if (recapBody !== '') addBlock('recap', `上次会话摘要（${recap.name}）`, recapBody)
    }
    const indexRaw = await readIfExists(join(dir, INDEX_FILE))
    if (docBody(indexRaw) !== '') {
      addBlock(
        'index',
        '会话索引（日期 会话短id：首条用户输入；细节用 memory_search 检索）',
        clipDoc(indexRaw, limitOf.get('index') ?? 0),
      )
    }
    if (config.archiveDirs.length > 0) {
      const archives = (await listArchiveFiles(state, config)).slice(0, config.archiveRecent)
      if (archives.length > 0) {
        const archiveLines = []
        for (const item of archives) {
          const text = await readIfExists(item.path)
          const title = text
            .split(/\r?\n/u)
            .map((line) => line.trim())
            .find((line) => line !== '') ?? ''
          archiveLines.push(
            `- ${dayStamp(new Date(item.mtime))} ${item.rel}：${clip(collapse(title.replace(/^#+\s*/u, '')), 100)}`,
          )
        }
        addBlock(
          'archives',
          `最近归档（${config.archiveDirs.join('、')}；细节用 memory_search 或读文件）`,
          archiveLines.join('\n'),
        )
      }
    }
  } catch (error) {
    warn(`读取工作区记忆失败：${error instanceof Error ? error.message : error}`)
  }

  const fixedText = blocks.join('\n\n')
  const overflowMarker = '…（更多历史记录已省略，可用 memory_search 检索）'
  const unusedDocQuota = Math.max(0, plan.docsBudget - fixedText.length)
  let historyLimit = Math.max(0, plan.historyLimit + unusedDocQuota - overflowMarker.length - 2)
  let historyText = ''
  try {
    if (historyLimit >= MIN_SECTION_CHARS) {
      if (config.injectMode === 'relevance') {
        const picked = await relevanceHistorySections(state, config, query)
        if (picked.sections.length > 0) {
          const heading = picked.mode === 'related' ? RELATED_HEADING : RECENT_HEADING
          historyText = `${heading}\n${picked.sections.join('\n\n')}`
        }
      } else {
        const sections = await recentHistorySections(state, config)
        if (sections.length > 0) historyText = `${RECENT_HEADING}\n${sections.join('\n\n')}`
      }
    }
  } catch (error) {
    warn(`挑选历史轮次失败：${error instanceof Error ? error.message : error}`)
  }

  if (fixedText === '' && historyText === '') {
    return [
      '<dsh_memory>',
      '本工作区暂无历史记忆（dsh-memory 已启用，本轮起自动记录每一轮关键信息）。',
      footer,
      '</dsh_memory>',
    ].join('\n')
  }

  let truncated = false
  if (historyText !== '') {
    const clipped = clipDoc(historyText, historyLimit)
    truncated = clipped.length < historyText.length
    historyText = clipped
  } else if (plan.historyLimit > 0 && historyLimit < MIN_SECTION_CHARS) {
    truncated = true
  }

  const render = () => {
    const body = escapeMemoryTags([fixedText, historyText].filter((text) => text !== '').join('\n\n'))
    const parts = [...head, body]
    if (truncated) parts.push(overflowMarker)
    parts.push(...tail)
    return parts.join('\n')
  }

  let digest = render()
  if (digest.length > config.maxInjectChars && historyText !== '') {
    const excess = digest.length - config.maxInjectChars
    historyText = clipDoc(historyText, Math.max(0, historyText.length - excess - 8))
    truncated = true
    digest = render()
  }
  return digest
}
```

- [ ] **步骤 5：运行测试验证通过**

运行：`node test/selftest.mjs`
预期：`mature workspace still injects relevant history` PASS，`digest is capped by maxInjectChars` PASS（严格上限），其余全部 PASS。

本任务刻意只用既有渲染器（`clipDoc`），因此不依赖后续任务的函数——这是一个可独立提交、可独立回滚的中间态。若失败信息是 `relevant history must not be starved`，回到步骤 4 检查 `unusedDocQuota` 那行：未用满的文档额度必须回流给历史段。

- [ ] **步骤 6：更新文档**

`docs/CONFIG.md` 的配置表里、`maxInjectChars` 之后加一行：

```markdown
| `historyReserveRatio` | number | `0.3` | 0–0.8 | 注入预算中给"相关历史轮次"留的保底比例。固定段落（两个 MEMORY / PROGRESS / TODOS / recap / index / 归档）按配额表等比缩放，剩余额度全给历史段。设 0 即退回旧行为（历史段可能被完全挤掉）。 |
```

`README.md` 的配置示例块（`maxInjectChars: 8000` 那行之后）加：

```yaml
    historyReserveRatio: 0.3   # 给"相关历史"留的预算保底（0 = 不给）
```

- [ ] **步骤 7：Commit**

```bash
git add index.js test/selftest.mjs docs/CONFIG.md README.md
git commit -m "fix(memory): 注入改为配额驱动，相关历史不再被饿死"
```

---

### 任务 3：MEMORY / PROGRESS 条目级相关度挑选

**文件：**
- 修改：`index.js:252-262`（`docBody` 之后新增 `stripScaffoldHeader`）
- 修改：`index.js:171-213`（`clipDoc` 之后新增 `splitMemoryEntries` / `pickEntries`）
- 修改：`index.js:1764-1791`（`__test` 导出）
- 测试：`test/selftest.mjs`（新增测试块 + 更新 `long memory/progress keep both ends` 的断言）

- [ ] **步骤 1：编写失败的测试**

在 `test/selftest.mjs` 里插入：

```javascript
  await test('pickEntries chooses relevant entries instead of clipping head and tail', () => {
    const entries = []
    for (let i = 1; i <= 21; i += 1) entries.push(`- 2026-11-01 [事实] 第 ${i} 条 ${'内'.repeat(280)}`)
    const body = entries.join('\n')

    const picked = t.pickEntries(body, '跨文件取样', { charLimit: 3000, keepHead: 2, keepTail: 3, scoreLimit: 3 })
    assert.ok(picked.text.length <= 3000 + 120, `picked ${picked.text.length}`)
    assert.match(picked.text, /第 1 条/u, 'head anchor must survive')
    assert.match(picked.text, /第 21 条/u, 'tail anchor must survive')
    assert.match(picked.text, /另有 \d+ 条记忆未注入/u, 'omitted entries must be announced')

    // 命中条目的那条必须被带进来
    const hitBody = `${entries.slice(0, 10).join('\n')}\n- 2026-11-02 [决定] 跨文件取样是关键决策 ${'内'.repeat(200)}\n${entries.slice(10).join('\n')}`
    const hit = t.pickEntries(hitBody, '跨文件取样', { charLimit: 3000, keepHead: 2, keepTail: 3, scoreLimit: 3 })
    assert.match(hit.text, /跨文件取样是关键决策/u)

    // 短文件原样返回，不插标记
    const short = t.pickEntries('- 只有一条\n', '任何查询', { charLimit: 3000 })
    assert.equal(short.text, '- 只有一条\n')
    assert.equal(short.omitted, 0)
  })

  await test('stripScaffoldHeader keeps markdown sections but drops the H1 and quote block', () => {
    const text = '# 长期记忆\n\n> 由 dsh-memory 维护\n> 工作区：D:\\x\n\n## 现状\n\n- 现状条目\n'
    const stripped = t.stripScaffoldHeader(text)
    assert.doesNotMatch(stripped, /# 长期记忆/u)
    assert.doesNotMatch(stripped, /由 dsh-memory 维护/u)
    assert.match(stripped, /## 现状/u, 'section headings must survive')
    assert.match(stripped, /现状条目/u)
  })
```

- [ ] **步骤 2：更新既有的"头尾都保留"断言**

`test/selftest.mjs:444` 的 `assert.match(digest, /中间内容已省略/u)` 改为（条目级挑选后不再产生"中间省略"标记，改为"另有 N 条"）：

```javascript
    assert.match(digest, /另有 \d+ 条记忆未注入|中间内容已省略/u)
```

同一测试里 `assert.match(digest, /早期事实条目 1 /u)` 保留（head 锚点），并在其后补一条锁定"最新条目在"（已有 `最新的关键决定XYZ` 断言，无需改）。

- [ ] **步骤 3：运行测试验证失败**

运行：`node test/selftest.mjs`
预期：FAIL，`TypeError: t.pickEntries is not a function`

- [ ] **步骤 4：编写实现代码**

① `docBody` 之后（`index.js:262`）加：

```javascript
/**
 * 去掉骨架头部（首个 H1 标题行与所有 `>` 说明行），但保留 `##` 章节标题。
 * 与 docBody 的区别：docBody 连 `##` 一起吃，用于判断"文件是否只有骨架"；
 * 注入时要用本函数，否则用户手工整理的章节结构会在注入里消失。
 */
function stripScaffoldHeader(text) {
  const lines = String(text ?? '').split(/\r?\n/u)
  const kept = []
  for (let i = 0; i < lines.length; i += 1) {
    const trimmed = lines[i].trim()
    if (trimmed === '') continue
    if (i === 0 && trimmed.startsWith('# ')) continue
    if (trimmed.startsWith('>')) continue
    kept.push(lines[i])
  }
  return kept.join('\n').trim()
}
```

② `clipTail` 之后（`index.js:213`）加：

```javascript
/** 把追加流水切成条目（以 `- ` 开头，缩进的续行并入上一条）。 */
function splitMemoryEntries(body) {
  const entries = []
  for (const line of String(body ?? '').split(/\r?\n/u)) {
    if (line.startsWith('- ')) entries.push(line)
    else if (entries.length > 0 && line.trim() !== '') entries[entries.length - 1] += `\n${line}`
  }
  return entries
}

/**
 * 条目级挑选：头部锚点 + 尾部锚点（保证"最新条目一定可见"）+ 按本轮问题打分最高的几条。
 * 取代"整份文档按字符头尾剪"——后者会把中间那些真正相关的条目和章节一起剪掉。
 */
function pickEntries(body, query, { charLimit = 3000, keepHead = 2, keepTail = 3, scoreLimit = 3 } = {}) {
  const entries = splitMemoryEntries(body)
  const total = entries.reduce((sum, entry) => sum + entry.length + 1, 0)
  if (entries.length === 0 || total <= charLimit) return { text: String(body ?? ''), omitted: 0 }
  const terms = queryTerms(query)
  const scored = entries.map((entry, index) => ({
    index,
    score: terms.length === 0 ? 0 : scoreTerms(entry, terms),
  }))
  const pinned = new Set()
  for (let i = 0; i < Math.min(keepHead, entries.length); i += 1) pinned.add(i)
  for (let i = Math.max(0, entries.length - keepTail); i < entries.length; i += 1) pinned.add(i)
  const chosen = new Set(pinned)
  const ranked = scored
    .filter((item) => item.score > 0 && !chosen.has(item.index))
    .sort((a, b) => b.score - a.score || b.index - a.index)
  for (const item of ranked.slice(0, scoreLimit)) chosen.add(item.index)
  // 超预算时从"分数最低且不是锚点"的条目开始剔除
  const droppable = [...chosen]
    .filter((index) => !pinned.has(index))
    .sort((a, b) => scored[a].score - scored[b].score || a - b)
  let size = [...chosen].reduce((sum, index) => sum + entries[index].length + 1, 0)
  for (const index of droppable) {
    if (size <= charLimit) break
    chosen.delete(index)
    size -= entries[index].length + 1
  }
  const lines = []
  let omitted = 0
  for (let i = 0; i < entries.length; i += 1) {
    if (chosen.has(i)) {
      if (omitted > 0) {
        lines.push(`…（另有 ${omitted} 条记忆未注入，可用 memory_search 检索）…`)
        omitted = 0
      }
      lines.push(entries[i])
    } else {
      omitted += 1
    }
  }
  if (omitted > 0) lines.push(`…（另有 ${omitted} 条记忆未注入，可用 memory_search 检索）…`)
  return { text: lines.join('\n'), omitted }
}
```

③ 接线：把任务 2 写进 `buildDigest` 的 memory / progress 两段渲染换成条目级挑选。找到 `addBlock('memory', …)` 与 `addBlock('progress', …)` 两处，替换为：

```javascript
    const memoryDoc = await readIfExists(join(dir, 'MEMORY.md'))
    if (docBody(memoryDoc) !== '') {
      addBlock(
        'memory',
        `长期记忆（${config.dirName}/MEMORY.md）`,
        pickEntries(stripScaffoldHeader(memoryDoc), query, {
          charLimit: limitOf.get('memory') ?? 0,
          keepHead: 2,
          keepTail: 3,
          scoreLimit: 3,
        }).text,
      )
    }
    const progressDoc = await readIfExists(join(dir, 'PROGRESS.md'))
    if (docBody(progressDoc) !== '') {
      addBlock(
        'progress',
        `任务进度（${config.dirName}/PROGRESS.md）`,
        pickEntries(stripScaffoldHeader(progressDoc), query, {
          charLimit: limitOf.get('progress') ?? 0,
          keepHead: 0,
          keepTail: 3,
          scoreLimit: 2,
        }).text,
      )
    }
```

同时把 `rootMemory` 那一段的 `clipDoc(rootMemory.trim(), …)` 换成 `stripScaffoldHeader(rootMemory)`（根 `MEMORY.md` 的 `# 标题` 与 `>` 说明行过去白占了约 280 字符），并让 `addBlock` 继续负责按额度截断。

- [ ] **步骤 5：导出到 `__test`**

`__test` 对象里加：

```javascript
  stripScaffoldHeader,
  splitMemoryEntries,
  pickEntries,
```

- [ ] **步骤 6：运行测试验证通过**

运行：`node test/selftest.mjs`
预期：新增两条 PASS；`long memory/progress keep both ends` 仍 PASS

- [ ] **步骤 7：Commit**

```bash
git add index.js test/selftest.mjs
git commit -m "feat(memory): MEMORY/PROGRESS 按条目相关度挑选，替代头尾硬剪"
```

---

### 任务 4：待办快照过期与全完成降级

**文件：**
- 修改：`index.js:37-80`（`DEFAULTS` 增加 `todoMaxAgeDays`）
- 修改：`index.js:144-170`（`resolveConfig`）
- 修改：`index.js:603-612`（`renderTodoLines` 之后新增 `todoSnapshotForDigest`）
- 修改：`index.js:1764-1791`（`__test` 导出）
- 测试：`test/selftest.mjs`（新增测试块）

- [ ] **步骤 1：编写失败的测试**

```javascript
  await test('stale or fully completed todo snapshots are downgraded to one line', () => {
    const fresh = [
      '# 当前待办（最近一次 todo_write 快照）',
      '',
      '- 会话：session-x',
      '- 更新：2026-12-06 10:00:00',
      '',
      '- [x] 已完成项',
      '- [ ] 未完成项',
      '',
    ].join('\n')
    const freshOut = t.todoSnapshotForDigest(fresh, { now: new Date('2026-12-07T10:00:00').getTime(), maxAgeDays: 7 })
    assert.match(freshOut, /未完成项/u, 'fresh snapshot with pending items must be injected verbatim')

    const allDone = fresh.replace('- [ ] 未完成项', '- [x] 另一个已完成项')
    const doneOut = t.todoSnapshotForDigest(allDone, { now: new Date('2026-12-07T10:00:00').getTime(), maxAgeDays: 7 })
    assert.match(doneOut, /已全部完成/u)
    assert.ok(doneOut.length < 60, 'fully completed snapshot must collapse to one short line')

    const stale = fresh.replace('2026-12-06', '2026-11-20')
    const staleOut = t.todoSnapshotForDigest(stale, { now: new Date('2026-12-07T10:00:00').getTime(), maxAgeDays: 7 })
    assert.match(staleOut, /已过期/u)
    assert.match(staleOut, /未完成 1 项/u)

    assert.equal(t.todoSnapshotForDigest('', {}), '')
  })
```

- [ ] **步骤 2：运行测试验证失败**

运行：`node test/selftest.mjs`
预期：FAIL，`TypeError: t.todoSnapshotForDigest is not a function`

- [ ] **步骤 3：编写实现代码**

① `DEFAULTS` 里加：

```javascript
  /** 待办快照超过这么多天就不原文注入，只留一行提示 */
  todoMaxAgeDays: 7,
```

② `resolveConfig()` 返回对象里 `archiveRecent` 之前加：

```javascript
    todoMaxAgeDays: clampInt(c.todoMaxAgeDays, DEFAULTS.todoMaxAgeDays, 0, 365),
```

③ `renderTodoLines` 之后（`index.js:612`）加：

```javascript
/**
 * 待办快照的注入形态：全完成 → 一行；过期 → 一行；否则原文。
 * 真实工作区里一份 3 天前、10 项全 [x] 的快照会白占 419 字符并误导"手上还有活"。
 */
function todoSnapshotForDigest(text, { now = Date.now(), maxAgeDays = 7 } = {}) {
  const body = docBody(text)
  if (body === '') return ''
  const items = body.split(/\r?\n/u).filter((line) => /^- \[[ x~]\] /u.test(line))
  const pending = items.filter((line) => !line.startsWith('- [x]'))
  if (items.length > 0 && pending.length === 0) {
    return `（上一会话的待办已全部完成：${items.length} 项，无未完成项）`
  }
  const stamped = /^- 更新：(\d{4})-(\d{2})-(\d{2}) (\d{2}):(\d{2}):(\d{2})$/mu.exec(String(text ?? ''))
  if (stamped !== null) {
    const at = new Date(
      Number(stamped[1]),
      Number(stamped[2]) - 1,
      Number(stamped[3]),
      Number(stamped[4]),
      Number(stamped[5]),
      Number(stamped[6]),
    )
    const ageDays = (now - at.getTime()) / 86400000
    if (Number.isFinite(ageDays) && ageDays > maxAgeDays) {
      return `（待办快照已过期：更新于 ${stamped[1]}-${stamped[2]}-${stamped[3]}，未完成 ${pending.length} 项）`
    }
  }
  return body
}
```

④ 接线：把 `buildDigest` 里 todos 段的 `addBlock('todos', …, todosBody)` 替换为：

```javascript
    const todosBody = docBody(await readIfExists(join(dir, TODOS_FILE)))
    if (todosBody !== '') {
      addBlock(
        'todos',
        `待办快照（${config.dirName}/TODOS.md）`,
        todoSnapshotForDigest(todosBody, { maxAgeDays: config.todoMaxAgeDays }),
      )
    }
```

- [ ] **步骤 4：导出到 `__test` 并运行**

`__test` 里加 `todoSnapshotForDigest,`，然后运行 `node test/selftest.mjs`。
预期：新增测试 PASS。

- [ ] **步骤 5：更新文档**

`docs/CONFIG.md` 配置表加一行：

```markdown
| `todoMaxAgeDays` | number | `7` | 0–365 | `TODOS.md` 快照超过这么多天就不再原文注入，只留一行「已过期」提示；全部 `[x]` 时无论多新都只留一行「已全部完成」。 |
```

`README.md` 配置示例加：

```yaml
    todoMaxAgeDays: 7          # 待办快照过期天数
```

- [ ] **步骤 6：Commit**

```bash
git add index.js test/selftest.mjs docs/CONFIG.md README.md
git commit -m "feat(memory): 过期待办与全完成待办降级为一行提示"
```

---

### 任务 5：会话索引注入取尾部（保留最新会话）

**文件：**
- 修改：`index.js:171-213` 之后（新增 `clipIndexForDigest`）
- 修改：`index.js:1764-1791`（`__test` 导出）
- 测试：`test/selftest.mjs`（新增测试块）

- [ ] **步骤 1：编写失败的测试**

```javascript
  await test('index injection keeps the newest sessions, not the oldest', () => {
    const header = '# 会话索引\n\n> 由 dsh-memory 自动维护。\n> 细节用 memory_search 检索。\n\n'
    const entries = Array.from({ length: 50 }, (_, i) => `- 2026-11-${String((i % 28) + 1).padStart(2, '0')} slug${String(i).padStart(4, '0')}：第 ${i} 个会话的问题`)
    const text = `${header}${entries.join('\n')}\n`

    const clipped = t.clipIndexForDigest(text, 600)
    // 输出长度 = 表头 + 提示行 + 装下的条目，可比 limit 多出表头长度
    assert.ok(clipped.length <= 700, `clipped ${clipped.length}`)
    assert.match(clipped, /第 49 个会话的问题/u, 'newest entry must be kept')
    assert.doesNotMatch(clipped, /第 0 个会话的问题/u, 'oldest entry must be dropped first')
    assert.match(clipped, /更早的 \d+ 个会话见 index\.md/u)
    assert.match(clipped, /# 会话索引/u, 'header must survive')

    // 额度够大时原样保留全部条目、不插提示
    const roomy = t.clipIndexForDigest(text, 100000)
    assert.equal((roomy.match(/^- /gmu) ?? []).length, 50)
    assert.doesNotMatch(roomy, /更早的/u)
  })
```

- [ ] **步骤 2：运行测试验证失败**

运行：`node test/selftest.mjs`
预期：FAIL，`TypeError: t.clipIndexForDigest is not a function`

- [ ] **步骤 3：编写实现代码**

在 `pickEntries` 之后加：

```javascript
/**
 * 索引注入：保留表头 + 从**尾部**（最新会话）往前装，装不下的旧行折叠成一行提示。
 * 索引是按时间正序追加的，用 clipDoc 会先保最旧的行，与"发现最近历史"的目的相反。
 */
function clipIndexForDigest(text, limit) {
  const lines = String(text ?? '').split(/\r?\n/u)
  const header = lines.filter((line) => line.startsWith('#') || line.startsWith('>'))
  const entries = lines.filter((line) => line.startsWith('- '))
  if (limit <= 0 || entries.length === 0) return ''
  const kept = []
  let size = header.join('\n').length
  for (let i = entries.length - 1; i >= 0; i -= 1) {
    if (size + entries[i].length + 1 > limit) break
    kept.unshift(entries[i])
    size += entries[i].length + 1
  }
  const dropped = entries.length - kept.length
  const body = [...header]
  if (dropped > 0) body.push(`…（更早的 ${dropped} 个会话见 index.md）…`)
  body.push(...kept)
  return body.join('\n')
}
```

④ 接线：把 `buildDigest` 里 index 段的 `clipDoc(indexRaw, limitOf.get('index') ?? 0)` 替换为 `clipIndexForDigest(indexRaw, limitOf.get('index') ?? 0)`。

- [ ] **步骤 4：运行测试验证通过**

`__test` 里加 `clipIndexForDigest,`，运行 `node test/selftest.mjs`。
预期：新增测试 PASS，`mature workspace still injects relevant history` 仍 PASS。

- [ ] **步骤 5：Commit**

```bash
git add index.js test/selftest.mjs
git commit -m "fix(memory): 索引注入改为保留最新会话"
```

---

### 任务 6：`memory_search` 命中居中 + 文件轮转 + 命中计数

**文件：**
- 修改：`index.js:171-213` 之后（新增 `snippetAround`）
- 修改：`index.js:1492-1530`（`memory_search` 的 `output.schema`）
- 修改：`index.js:1544-1605`（`memory_search.execute` 的收集与选取逻辑）
- 修改：`index.js:1764-1791`（`__test` 导出）
- 测试：`test/selftest.mjs`（新增 2 个测试块）

- [ ] **步骤 1：编写失败的测试（片段必须含关键词）**

```javascript
  await test('search snippets always contain the matched keyword', async () => {
    const cwd = join(root, 'snippet-workspace')
    const dir = await t.ensureRoot({ cwd, dir: '' }, config)
    const late = `- 2026-11-01 [事实] ${'填'.repeat(700)}关键词在很后面TAILKEY${'补'.repeat(100)}`
    await writeFile(join(dir, 'MEMORY.md'), `# 长期记忆\n\n${late}\n`, 'utf8')
    const tools = new Map()
    const agent = {
      id: 'agent-snippet-0001',
      session: { id: 'session-snippet-0001', header: { cwd, createdAt: Date.now() }, deriveMessages: () => [] },
      ctx: { on: () => () => {}, effect: (fn) => { fn(); return () => {} }, get: () => undefined },
    }
    const fakeCtx = {
      on: () => () => {},
      get: () => undefined,
      agents: { roots: () => [agent], currentInitiator: () => agent },
      tools: { register: (definition) => {
        tools.set(definition.name, definition)
        return () => {}
      } },
    }
    const dispose = mod.apply(fakeCtx, t.resolveConfig({}))
    try {
      const result = await tools.get('memory_search').execute({ query: 'TAILKEY' }, { agent })
      assert.equal(result.matches.length, 1)
      assert.match(result.matches[0].text, /TAILKEY/u, 'snippet must contain the keyword')
      assert.match(result.matches[0].text, /^…/u, 'snippet must show it is an excerpt')
      assert.equal(result.totalMatches, 1)
      assert.ok(result.files.some((item) => item.file.endsWith('MEMORY.md') && item.hits === 1))
    } finally {
      dispose()
    }
  })
```

- [ ] **步骤 2：编写失败的测试（文件轮转）**

```javascript
  await test('search rotates across files instead of dumping one file', async () => {
    const cwd = join(root, 'rotate-workspace')
    const dir = await t.ensureRoot({ cwd, dir: '' }, config)
    const sessionsDir = join(dir, 'sessions')
    for (let i = 1; i <= 30; i += 1) {
      await writeFile(
        join(sessionsDir, `2026-11-${String(i).padStart(2, '0')}_rot${String(i).padStart(5, '0')}.md`),
        `# 会话记录\n\n- 会话：session-rot-${i}\n\n## 第 1 轮 · 2026-11-01 10:00:00\n- 用户：ROTATEKEY 出现在第 ${i} 个会话\n`,
        'utf8',
      )
    }
    const tools = new Map()
    const agent = {
      id: 'agent-rotate-0001',
      session: { id: 'session-rotate-0001', header: { cwd, createdAt: Date.now() }, deriveMessages: () => [] },
      ctx: { on: () => () => {}, effect: (fn) => { fn(); return () => {} }, get: () => undefined },
    }
    const fakeCtx = {
      on: () => () => {},
      get: () => undefined,
      agents: { roots: () => [agent], currentInitiator: () => agent },
      tools: { register: (definition) => {
        tools.set(definition.name, definition)
        return () => {}
      } },
    }
    const dispose = mod.apply(fakeCtx, t.resolveConfig({}))
    try {
      const result = await tools.get('memory_search').execute({ query: 'ROTATEKEY', limit: 10 }, { agent })
      assert.equal(result.matches.length, 10)
      assert.equal(new Set(result.matches.map((match) => match.file)).size, 10, 'each round must come from a different file')
      assert.equal(result.totalMatches, 30)
      assert.equal(result.truncated, true)
    } finally {
      dispose()
    }
  })
```

- [ ] **步骤 3：运行测试验证失败**

运行：`node test/selftest.mjs`
预期：FAIL `search snippets always contain the matched keyword`（关键词在 offset 700，返回片段是行首 300 字符，看不到 `TAILKEY`）

- [ ] **步骤 4：编写实现代码**

① `clipIndexForDigest` 之后加：

```javascript
/** 截一段"关键词一定在里面"的片段：命中点向前 80、向后 220 字符。 */
function snippetAround(line, needleLower, { before = 80, after = 220 } = {}) {
  const collapsed = collapse(line)
  const index = collapsed.toLowerCase().indexOf(needleLower)
  if (index < 0) return clip(collapsed, before + after)
  const start = Math.max(0, index - before)
  const end = Math.min(collapsed.length, index + needleLower.length + after)
  return `${start > 0 ? '…' : ''}${collapsed.slice(start, end)}${end < collapsed.length ? '…' : ''}`
}
```

② `memory_search` 的 `output.schema`（`index.js:1492` 附近）在 `required` 里加 `'totalMatches'`、`'files'`，`properties` 里加：

```javascript
          totalMatches: { type: 'integer' },
          files: {
            type: 'array',
            items: {
              type: 'object',
              additionalProperties: false,
              required: ['file', 'hits'],
              properties: {
                file: { type: 'string' },
                hits: { type: 'integer' },
              },
            },
          },
```

③ 把 `execute` 里"从 `const files = []` 到 `return { matches, truncated, dir: state.dir }`"整段（`index.js:1544-1605`）替换为：

```javascript
      const files = []
      const rootMemory = join(state.cwd, 'MEMORY.md')
      if (config.includeWorkspaceMemoryDoc && (await exists(rootMemory))) files.push(rootMemory)
      for (const name of ['MEMORY.md', 'PROGRESS.md', TODOS_FILE]) {
        const path = join(state.dir, name)
        if (await exists(path)) files.push(path)
      }
      const recapsDir = join(state.dir, RECAP_DIR)
      try {
        for (const name of await readdir(recapsDir)) {
          if (name.endsWith('.md')) files.push(join(recapsDir, name))
        }
      } catch {
        /* ignore */
      }
      for (const file of await listSessionFiles(join(state.dir, 'sessions'))) files.push(file.path)
      if (config.archiveDirs.length > 0) {
        const archives = await listArchiveFiles(state, config)
        for (const item of archives.slice(0, 100)) files.push(item.path)
      }

      // 阶段一：逐文件收集全部命中（不提前截断，否则后面的文件永远轮不到）
      const perFile = []
      let totalMatches = 0
      for (const path of files) {
        let text = ''
        try {
          text = await readIfExists(path)
        } catch {
          continue
        }
        if (text === '') continue
        const file = displayPath(state.cwd, path)
        const lines = text.split(/\r?\n/u)
        const hits = []
        for (let i = 0; i < lines.length; i += 1) {
          if (!lines[i].toLowerCase().includes(needle)) continue
          hits.push({ file, line: i + 1, text: snippetAround(lines[i], needle) })
        }
        if (hits.length === 0) continue
        totalMatches += hits.length
        perFile.push({ file, hits })
      }

      // 阶段二：文件轮转（round-robin），每次每个文件取一条，保证多文件都能出头
      const matches = []
      for (let round = 0; matches.length < limit; round += 1) {
        let added = false
        for (const item of perFile) {
          if (matches.length >= limit) break
          if (round >= item.hits.length) continue
          matches.push(item.hits[round])
          added = true
        }
        if (!added) break
      }
      return {
        matches,
        truncated: totalMatches > matches.length,
        totalMatches,
        files: perFile.map((item) => ({ file: item.file, hits: item.hits.length })),
        dir: state.dir,
      }
```

④ `render` 里把空结果的提示补上总数信息（`index.js:1512` 附近）：

```javascript
          text:
            value.matches.length === 0
              ? `没有在工作区记忆中找到匹配项（${value.dir}）`
              : `${value.matches
                  .map((match) => `${match.file}:${match.line}: ${match.text}`)
                  .join('\n')}\n\n（共 ${value.totalMatches} 处命中，返回 ${value.matches.length} 处）`,
```

- [ ] **步骤 5：导出并运行测试**

`__test` 里加 `snippetAround,`，运行 `node test/selftest.mjs`。
预期：两条新增测试 PASS，既有 `archive dirs, session recap and todo snapshot are bridged into context` 里对 `memory_search` 的断言仍 PASS（它只检查 `matches.length >= 1` 与 `matches[0].file`）。

- [ ] **步骤 6：更新文档**

`README.md` 的模型工具表里 `memory_search` 一行改为：

```markdown
| `memory_search` | 在 MEMORY / PROGRESS / recaps / sessions / 归档目录里按关键字检索（大小写不敏感的子串匹配）。返回命中位置与**含关键词的上下文片段**，多个文件按轮转分配结果，并报告总命中数；`limit` 默认 20、上限 50 |
```

- [ ] **步骤 7：Commit**

```bash
git add index.js test/selftest.mjs README.md
git commit -m "fix(memory): memory_search 片段命中居中 + 多文件轮转 + 命中计数"
```

---

## 验收口径

| 检查项 | 期望 | 复算方式 |
| --- | --- | --- |
| `npm run check` | EXIT=0 | — |
| 真实工作区 digest 长度 | ≤ 8,000（当前 8,047） | 用 `__test.buildDigest` 跑真实 `.dsh-memory` |
| 真实工作区 digest 含相关历史 | 是（当前为 0 字符） | 同上，断言含 `## 相关历史记录` |
| 真实工作区含最近归档 | 是（当前为 0） | 同上，断言含 `## 最近归档` |
| MEMORY 可见条目 | 7/21 → ≥ 6 条**且包含与查询相关的那条** | 打条目计数 |
| 过期待办 | 由 419 字符降为一行 | 看 digest 里 `## 待办快照` 段 |
| `memory_search` 查 `HyDE` | 返回片段中关键词可见率 100%（当前 50%） | 跑一次搜索并逐条 `includes` |
| `planBudget(8000, 0)` | 历史段 0（旧语义可复现） | 自检 |

## 明确不做（留给后续计划）

- **`injectRefresh` 拆成"稳定段 + 相关段"两条注入通道。** 本计划修好预算后，相关历史会随本轮问题变化，`system prompt` 每轮都变、provider 前缀缓存每轮失效。要解决它需要改注入通道（把相关段放到消息位置而不是 system prompt），并需要量 cache hit 的手段，风险与验证成本都超出本计划。**做完本计划后应立刻量一次首字延迟与缓存命中率，作为下一份计划的输入。**
- **`sessions/` 归档与 `.bak-timestamps-*` 清理。** 需要先设计"归档目录 + `archiveDirs` 衔接 + 老会话可达性"。
- **`scoreTerms` 的长度归一化。** 修好预算后 44 轮 / 63.6KB 的长会话块会霸榜，但要在真实预算下量过再改（`hits / sqrt(block.length)`）。
