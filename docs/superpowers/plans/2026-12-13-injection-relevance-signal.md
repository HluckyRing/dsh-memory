# 注入相关性优化 实现计划

> **面向 AI 代理的工作者：** 必需子技能：使用 superpowers:subagent-driven-development（推荐）或 superpowers:executing-plans 逐任务实现此计划。步骤使用复选框（`- [ ]`）语法来跟踪进度。

**目标：** 让「按相关度挑选历史」名副其实——零分块不再挤占历史预算，最近块只在命中门槛内才无条件保留，派发简报类块降权。

**架构：** 把现在纠缠成一坨的「打分 → 渲染成 58K 字符串 → 字符串层裁剪」拆成四个单元：`historyCandidates()` 只打分产出候选，`selectHistoryBlocks()` 纯函数做过滤/排序/装箱，`renderHistorySections()` 纯函数拼形状，`buildDigest()` 只做装配与防御性收敛。历史段不再调用 `clipDoc()`。

**技术栈：** Node ≥ 20、纯 ESM 单文件插件（`index.js`，无依赖、无构建）、`node:test` 之外的自研 `test()` 断言器。

**规格：** `docs/superpowers/specs/2026-12-13-injection-relevance-signal-design.md`

---

## 文件结构

| 文件 | 职责 | 本次改动 |
|---|---|---|
| `index.js` | 唯一实现文件（单文件插件，不拆分） | 见下 5 处 |
| `test/selftest.mjs` | 唯一测试文件，`await test(label, fn)` 逐条打印 PASS/FAIL | 新增 11 条断言、改 1 条既有断言 |
| `docs/ARCHITECTURE.md` | 设计说明 | §4.1、§5 改写 |
| `docs/CONFIG.md` | 配置字段表 | 3 个新字段 + 1 处语义变更 |
| `README.md` | 用户文档 | 注入说明表、`relevance`/`recent` 对比表 |
| `CHANGELOG.md` | 版本记录 | 新增 `[1.3.0]` |
| `package.json` | 版本号 | `1.2.0` → `1.3.0` |

`index.js` 内的 5 处改动（行号为改动前的当前值）：

1. `DEFAULTS`（`index.js:78` 之后）—— 3 个新配置默认值
2. `resolveConfig()`（`index.js:179` 之后）—— 3 个新配置归一化
3. 相关度区（`index.js:1532-1614`）—— 新增 `MIN_HISTORY_TAIL`、`BRIEF_PATTERN`、`templateWeight()`、`selectHistoryBlocks()`、`renderHistorySections()`、`historyCandidates()`；保留 `recentHistorySections()` 供 `injectMode: 'recent'` 使用；**删除** `relevanceHistorySections()`
4. `buildDigest()`（`index.js:1801-1858`）—— 历史段改为选块器产物 + 按组丢弃的收敛；**删除** `shrinkHistory()`（`index.js:1867-1872`）
5. `__test`（`index.js:2861-2906`）—— 导出 3 个新函数

**关键约定（贯穿所有任务）：**

- 新函数一律 `function` 声明（可被 `__test` 引用），纯函数不读盘、不抛错。
- 记账长度一律用 `escapeMemoryTags()` 之后的长度：注入前还会全文转义一次，`&lt;` 比 `<` 长，先按转义后记账，装配阶段就不可能溢出。
- 代码风格：2 空格缩进、无分号、单引号、中文注释解释「为什么」。

---

### 任务 1：三个配置项与它们的归一化

**文件：**
- 修改：`index.js:78`（`DEFAULTS`）、`index.js:179`（`resolveConfig`）
- 测试：`test/selftest.mjs`（新增一条断言）

- [ ] **步骤 1：编写失败的测试**

在 `test/selftest.mjs` 里 `await test('relevance scoring decays older blocks by half-life', ...)` 这条之后，插入：

```js
  await test('relevance config exposes min score, template penalty and anchor turns', () => {
    const defaults = t.resolveConfig({})
    assert.equal(defaults.relevanceMinScore, 1, 'zero-score blocks must be gated by default')
    assert.equal(defaults.relevanceTemplatePenalty, 0.25)
    assert.equal(defaults.relevanceAnchorTurns, 1)
    // 回退杠杆：minScore 0 恢复旧行为，penalty 1 关闭降权，anchorTurns 0 关掉锚点段
    const loose = t.resolveConfig({ relevanceMinScore: 0, relevanceTemplatePenalty: 1, relevanceAnchorTurns: 0 })
    assert.equal(loose.relevanceMinScore, 0)
    assert.equal(loose.relevanceTemplatePenalty, 1)
    assert.equal(loose.relevanceAnchorTurns, 0)
    // 越界一律夹取，不抛错
    const clamped = t.resolveConfig({ relevanceMinScore: -3, relevanceTemplatePenalty: 9, relevanceAnchorTurns: -1 })
    assert.equal(clamped.relevanceMinScore, 0)
    assert.equal(clamped.relevanceTemplatePenalty, 1)
    assert.equal(clamped.relevanceAnchorTurns, 0)
  })
```

- [ ] **步骤 2：运行测试验证失败**

运行：`node test/selftest.mjs 2>&1 | grep -E "^(PASS|FAIL) relevance config"`
预期：FAIL，`assert.equal(received: undefined, expected: 1)`

- [ ] **步骤 3：编写最少实现代码**

`index.js:78`，在 `relevanceHalfLifeDays: 30,` 之后插入：

```js
  /** relevance 模式：块入选的分数门槛；0 = 零分块也入选（旧行为，回退开关） */
  relevanceMinScore: 1,
  /** relevance 模式：派发简报类轮次块的降权系数（0~1）；1 = 关闭降权 */
  relevanceTemplatePenalty: 0.25,
  /** 无命中时注入最近几轮作锚点；0 = 历史段整段不注入 */
  relevanceAnchorTurns: 1,
```

`index.js:179`，在 `relevanceHalfLifeDays:` 那一行之后插入：

```js
    relevanceMinScore: clampInt(c.relevanceMinScore, DEFAULTS.relevanceMinScore, 0, 50),
    relevanceTemplatePenalty: clampFloat(c.relevanceTemplatePenalty, DEFAULTS.relevanceTemplatePenalty, 0, 1),
    relevanceAnchorTurns: clampInt(c.relevanceAnchorTurns, DEFAULTS.relevanceAnchorTurns, 0, 10),
```

- [ ] **步骤 4：运行测试验证通过**

运行：`node test/selftest.mjs 2>&1 | grep -E "^(PASS|FAIL) relevance config"`
预期：`PASS relevance config exposes min score, template penalty and anchor turns`

- [ ] **步骤 5：Commit**

```bash
git add index.js test/selftest.mjs
git commit -m "feat(memory): 新增 relevanceMinScore / relevanceTemplatePenalty / relevanceAnchorTurns 配置"
```

---

### 任务 2：`templateWeight()` —— 派发简报块降权

**文件：**
- 修改：`index.js:1443`（相关度区开头，`/* ── 相关度挑选 ── */` 注释之后）、`index.js:2906`（`__test`）
- 测试：`test/selftest.mjs`

**背景：** 任务板/子代理派发产生的 root 会话，首条用户输入就是任务简报原文（`你正在审查一个任务的实现…`），每块 900~1000 字符。它们是**合法会话**，记录端过滤会误杀，所以只在注入端降权。

- [ ] **步骤 1：编写失败的测试**

在任务 1 新增的那条之后插入：

```js
  await test('templateWeight down-weights dispatched-brief blocks only', () => {
    const brief = '## 第 1 轮 · 2026-12-01 00:03:27\n- 用户：你正在审查一个任务的实现：先看它是否与需求匹配\n- 助手：审查通过\n'
    const brief2 = '## 第 1 轮 · 2026-12-01 00:19:45\n- 用户：你正在复审一个任务的一轮修复。之前的审查产生了一批发现\n- 助手：已修复\n'
    const normal = '## 第 1 轮 · 2026-12-01 00:03:27\n- 用户：数据库迁移时连接池报错\n- 助手：把连接池上限调小后解决\n'
    const noUserLine = '## 第 1 轮 · 2026-12-01 00:03:27\n- 助手：只有助手内容的块\n'

    assert.equal(t.templateWeight(brief, 0.25), 0.25)
    assert.equal(t.templateWeight(brief2, 0.25), 0.25)
    assert.equal(t.templateWeight(normal, 0.25), 1, 'real user questions must keep full weight')
    assert.equal(t.templateWeight(noUserLine, 0.25), 1, 'blocks without a user line keep full weight')
    assert.equal(t.templateWeight(brief, 1), 1, 'penalty 1 disables down-weighting')
    assert.equal(t.templateWeight(brief, 0), 0, 'penalty 0 is honoured, not treated as falsy')
  })
```

- [ ] **步骤 2：运行测试验证失败**

运行：`node test/selftest.mjs 2>&1 | grep -E "^(PASS|FAIL) templateWeight"`
预期：FAIL，`TypeError: t.templateWeight is not a function`

- [ ] **步骤 3：编写最少实现代码**

`index.js:1443` 的 `/* ── 相关度挑选：纯本地关键词打分，不调用模型 ── */` 之后插入：

```js
/** 装箱后剩余额度低于此值时不再塞残块：半句话不如让 memory_search 去取。 */
const MIN_HISTORY_TAIL = 200

/**
 * 派发简报类轮次的特征：任务板 / 子代理派发出来的 root 会话，首条用户输入就是任务简报原文。
 * 这类块字符多、信息密度低，且会稳定挤占历史预算。
 */
const BRIEF_PATTERN =
  /你正在(审查|复审|实现|读|验收).{0,6}任务|这是一份任务简报|You are (reviewing|implementing)|Your task is to/u

/**
 * 块首条 `- 用户：` 行若命中派发简报特征，返回降权系数，否则 1。
 * 只降权、不硬删：查询真命中简报内容时它仍能入选，只是排在真结论之后。
 */
function templateWeight(blockText, penalty = 0.25) {
  const firstUserLine = String(blockText ?? '')
    .split(/\r?\n/u)
    .find((line) => line.startsWith('- 用户：'))
  if (firstUserLine === undefined) return 1
  return BRIEF_PATTERN.test(firstUserLine) ? penalty : 1
}
```

`__test` 对象里（`index.js:2906` 的 `DIGEST_SECTIONS,` 之后）加一行：

```js
  templateWeight,
```

- [ ] **步骤 4：运行测试验证通过**

运行：`node test/selftest.mjs 2>&1 | grep -E "^(PASS|FAIL) templateWeight"`
预期：`PASS templateWeight down-weights dispatched-brief blocks only`

- [ ] **步骤 5：Commit**

```bash
git add index.js test/selftest.mjs
git commit -m "feat(memory): 新增 templateWeight，派发简报类轮次块降权"
```

---

### 任务 3：`selectHistoryBlocks()` —— 选块与装箱

**文件：**
- 修改：`index.js`（任务 2 插入的代码之后）、`index.js:2906`（`__test`）
- 测试：`test/selftest.mjs`

这是本轮的核心。`selectHistoryBlocks()` 是纯函数，「零分块不得入选」「命中块优先占满预算」这两条硬指标直接对它断言。

- [ ] **步骤 1：编写失败的测试**

在任务 2 新增的那条之后插入：

```js
  await test('selectHistoryBlocks gates zero-score blocks and reports what it dropped', () => {
    const hit = '## 第 1 轮 · 2026-12-01 00:00:00\n- 用户：数据库迁移时连接池报错\n- 助手：调小上限\n'
    const mk = (over) => ({
      file: '2026-12-01_aaaa0001.md',
      index: 0,
      mtime: 0,
      text: hit,
      score: 0,
      decayed: 0,
      effective: 0,
      ...over,
    })
    const candidates = [
      mk({ index: 0, score: 3, decayed: 3, effective: 3 }),
      mk({ index: 1, file: '2026-12-02_bbbb0002.md', text: '## 第 1 轮 · x\n- 用户：先合并\n' }),
      mk({ index: 0, file: '2026-12-03_cccc0003.md', text: '## 第 1 轮 · x\n- 用户：今天几号\n' }),
    ]
    const picked = t.selectHistoryBlocks(candidates, {
      limit: 4000,
      heading: '## 相关历史记录（按本轮问题相关度挑选）',
      marker: '…（更多历史记录已省略，可用 memory_search 检索）',
      sessionTextLimit: 900,
      minScore: 1,
      keepRecent: 1,
    })
    const body = t.renderHistorySections(picked.groups)
    assert.match(body, /连接池/u, 'the only matching block must survive')
    assert.doesNotMatch(body, /先合并/u, 'zero-score newest block must not be kept as an anchor')
    assert.doesNotMatch(body, /今天几号/u)
    assert.equal(picked.groups.length, 1)
    assert.equal(picked.dropped, 0, 'filtered-out blocks are not counted as dropped')
    assert.equal(picked.includeMarker, false)
    assert.ok(picked.usedChars > 0)
  })

  await test('selectHistoryBlocks keeps a newer block only when it passes the score gate', () => {
    // 块必须足够长，否则两个块都装得下，「只够装一块」的前提不成立、断言就白写。
    const long = `## 第 1 轮 · x\n- 用户：数据库迁移时连接池报错\n- 助手：${'填充'.repeat(150)}\n`
    const mk = (over) => ({
      file: '2026-12-01_aaaa0001.md',
      index: 0,
      mtime: 0,
      text: long,
      score: 1,
      decayed: 1,
      effective: 1,
      ...over,
    })
    // 最近块分数最低（effective 0.1），另一块是命中、分高的老块；预算只够装一块。
    const candidates = [
      mk({ index: 0, file: '2026-11-01_old00001.md', score: 5, decayed: 5, effective: 5, mtime: 1 }),
      mk({ index: 0, file: '2026-12-05_new00002.md', score: 1, decayed: 1, effective: 0.1, mtime: 9999 }),
    ]
    const anchored = t.selectHistoryBlocks(candidates, {
      limit: 400,
      heading: '## 相关历史记录',
      sessionTextLimit: 900,
      minScore: 1,
      keepRecent: 1,
    })
    assert.equal(anchored.groups.length, 1)
    assert.equal(anchored.groups[0].file, '2026-12-05_new00002.md', 'the anchor wins the only slot')

    const unanchored = t.selectHistoryBlocks(candidates, {
      limit: 400,
      heading: '## 相关历史记录',
      sessionTextLimit: 900,
      minScore: 1,
      keepRecent: 0,
    })
    assert.equal(unanchored.groups[0].file, '2026-11-01_old00001.md', 'without an anchor the best score wins')
  })

  await test('selectHistoryBlocks ranks by effective score so penalised briefs sink', () => {
    // 同样要够长：预算只够装下排名第一的那一块。
    const real = `## 第 1 轮 · x\n- 用户：数据库迁移时连接池报错\n- 助手：${'填充'.repeat(150)}\n`
    const brief = `## 第 1 轮 · x\n- 用户：你正在审查一个任务的实现\n- 助手：${'填充'.repeat(150)}\n`
    const mk = (over) => ({
      file: '2026-12-01_aaaa0001.md',
      index: 0,
      mtime: 0,
      text: real,
      score: 2,
      decayed: 2,
      effective: 2,
      ...over,
    })
    const candidates = [
      mk({ index: 0, file: '2026-12-03_brief003.md', effective: 0.5, text: brief }),
      mk({ index: 0, file: '2026-12-02_real0002.md', effective: 2 }),
    ]
    const picked = t.selectHistoryBlocks(candidates, {
      limit: 400,
      heading: '## 相关历史记录',
      sessionTextLimit: 900,
      minScore: 1,
      keepRecent: 0,
    })
    assert.equal(picked.groups.length, 1)
    assert.equal(picked.groups[0].file, '2026-12-02_real0002.md', 'the down-weighted brief must not win')
    assert.ok(picked.dropped >= 1)
  })

  await test('selectHistoryBlocks never exceeds its limit and clips the last block tail', () => {
    const long = `## 第 1 轮 · x\n- 用户：数据库迁移时连接池报错\n- 助手：${'填充'.repeat(400)}\n`
    const mk = (over) => ({
      file: '2026-12-01_aaaa0001.md',
      index: 0,
      mtime: 0,
      text: long,
      score: 2,
      decayed: 2,
      effective: 2,
      ...over,
    })
    const candidates = [
      mk({ index: 0, file: '2026-12-01_aaaa0001.md' }),
      mk({ index: 1, file: '2026-12-01_aaaa0001.md', effective: 1.5 }),
      mk({ index: 2, file: '2026-12-01_aaaa0001.md', effective: 1 }),
    ]
    const picked = t.selectHistoryBlocks(candidates, {
      limit: 1400,
      heading: '## 相关历史记录（按本轮问题相关度挑选）',
      marker: '…（更多历史记录已省略，可用 memory_search 检索）',
      sessionTextLimit: 900,
      minScore: 1,
      keepRecent: 0,
    })
    const body = t.renderHistorySections(picked.groups)
    assert.ok(
      picked.usedChars <= 1400 - '## 相关历史记录（按本轮问题相关度挑选）'.length - 2,
      `usedChars ${picked.usedChars} must fit the post-heading budget`,
    )
    assert.ok(body.length > 0)
    assert.equal(picked.includeMarker, true, 'dropped blocks must be announced')
    assert.match(body, /省略/u, 'the partially fitted block must be tail-clipped with a marker')
  })
```

- [ ] **步骤 2：运行测试验证失败**

运行：`node test/selftest.mjs 2>&1 | grep -E "^(PASS|FAIL) selectHistoryBlocks"`
预期：4 条全部 FAIL，`TypeError: t.selectHistoryBlocks is not a function`

- [ ] **步骤 3：编写最少实现代码**

在 `templateWeight()` 之后插入：

```js
/**
 * 把选中的分组渲染成注入形状；不做任何裁剪（裁剪责任在 selectHistoryBlocks）。
 */
function renderHistorySections(groups) {
  const list = Array.isArray(groups) ? groups : []
  return list
    .map(({ file, blocks }) => `### 历史会话 ${prettySessionName(file)}\n${blocks.join('\n\n')}`)
    .join('\n\n')
}

/**
 * 从候选块里选出真正要注入的那些：零分过滤 → 排序 → 贪心装箱。
 * 纯函数：不读盘、不抛错、不碰 maxInjectChars（只认传进来的 limit）。
 * 记账一律用 escapeMemoryTags() 之后的长度——装配阶段还会全文转义一次，
 * 先按转义后记账，总长就不可能溢出。
 */
function selectHistoryBlocks(candidates, options = {}) {
  const {
    limit = 0,
    heading = '',
    marker = '',
    sessionTextLimit = 900,
    minScore = 1,
    keepRecent = 0,
  } = options
  const result = { groups: [], usedChars: 0, dropped: 0, includeMarker: false }
  const total = Math.max(0, Math.trunc(Number(limit) || 0))
  // 省略标记的空间先留出来：装不下时反正要写这句，先扣掉比事后补救简单、也可预测。
  const markerCost = marker === '' ? 0 : escapeMemoryTags(String(marker)).length + 2
  const budget = Math.max(0, total - escapeMemoryTags(String(heading)).length - 2 - markerCost)
  if (budget < MIN_SECTION_CHARS) return result

  const list = Array.isArray(candidates) ? candidates.filter((item) => item && typeof item.text === 'string') : []
  const passed = list.filter((item) => (Number(item.score) || 0) >= minScore)
  if (passed.length === 0) return result
  result.dropped = passed.length

  const keyOf = (item) => `${item.file}#${item.index}`
  // 锚点：最近 N 块跳过排名强制入选（仍需先过 minScore 门槛，零分最近块正是要挡掉的那类噪音）
  const anchors = passed
    .slice()
    .sort((a, b) => b.mtime - a.mtime || a.index - b.index)
    .slice(0, Math.max(0, Math.trunc(keepRecent) || 0))
  const anchorKeys = new Set(anchors.map(keyOf))
  const ranked = passed
    .filter((item) => !anchorKeys.has(keyOf(item)))
    .sort(
      (a, b) =>
        (b.effective ?? b.decayed ?? 0) - (a.effective ?? a.decayed ?? 0) ||
        b.mtime - a.mtime ||
        a.index - b.index,
    )
  const ordered = [...anchors, ...ranked]

  const groups = new Map()
  let used = 0
  let stopped = false
  for (const item of ordered) {
    if (stopped) break
    const known = groups.has(item.file)
    const headCost = known ? 0 : `### 历史会话 ${prettySessionName(item.file)}\n`.length
    const groupGap = groups.size === 0 || known ? 0 : 2
    const blockGap = known && groups.get(item.file).length > 0 ? 2 : 0
    const room = budget - used - groupGap - headCost - blockGap
    if (room <= 0) break
    const body = escapeMemoryTags(clipDoc(String(item.text).trim(), sessionTextLimit))
    if (body.length <= room) {
      const blocks = groups.get(item.file) ?? []
      blocks.push(body)
      groups.set(item.file, blocks)
      used += groupGap + headCost + blockGap + body.length
      result.dropped -= 1
      continue
    }
    // 放不下：残量还够装半句就收个尾，否则整块放弃（不塞碎句，也不跳过它去找更小的块）
    if (room >= MIN_HISTORY_TAIL) {
      const blocks = groups.get(item.file) ?? []
      blocks.push(clipTail(body, room))
      groups.set(item.file, blocks)
      used += groupGap + headCost + blockGap + room
      result.dropped -= 1
    }
    stopped = true
  }

  result.groups = [...groups.entries()].map(([file, blocks]) => ({ file, blocks }))
  result.usedChars = used
  result.includeMarker = result.dropped > 0 && marker !== ''
  return result
}
```

`__test` 里加两行：

```js
  renderHistorySections,
  selectHistoryBlocks,
```

- [ ] **步骤 4：运行测试验证通过**

运行：`node test/selftest.mjs 2>&1 | grep -E "^(PASS|FAIL) selectHistoryBlocks"`
预期：4 条全部 PASS

> 注意：本步骤之后 `node test/selftest.mjs` 的**全量**运行可能仍有旧断言失败（旧逻辑还没接线，`relevanceHistorySections` 仍在用），这是预期的中间状态，任务 6 结束时全绿。

- [ ] **步骤 5：Commit**

```bash
git add index.js test/selftest.mjs
git commit -m "feat(memory): 新增 selectHistoryBlocks 选块器与 renderHistorySections 渲染器"
```

---

### 任务 4：`historyCandidates()` —— 打分与分支

**文件：**
- 修改：`index.js:1554-1614`（用新函数替换 `relevanceHistorySections()`）
- 测试：`test/selftest.mjs`

- [ ] **步骤 1：编写失败的测试**

在任务 3 新增的最后一条之后插入：

```js
  await test('historyCandidates gates zero-score blocks and anchors one recent turn when nothing matches', async () => {
    const cwd = join(root, 'candidates-workspace')
    const dir = await t.ensureRoot({ cwd, dir: '' }, config)
    const sessions = join(dir, 'sessions')
    const hitFile = join(sessions, '2026-11-01_aaaa0001.md')
    const zeroFile = join(sessions, '2026-11-02_bbbb0002.md')
    const briefFile = join(sessions, '2026-11-03_cccc0003.md')
    await writeFile(hitFile, '# 会话记录\n\n## 第 1 轮 · 10:00\n- 用户：数据库迁移时连接池报错\n- 助手：把连接池上限调小后解决\n', 'utf8')
    await writeFile(zeroFile, '# 会话记录\n\n## 第 1 轮 · 11:00\n- 用户：先合并\n- 助手：合并完成\n', 'utf8')
    await writeFile(briefFile, '# 会话记录\n\n## 第 1 轮 · 12:00\n- 用户：你正在审查一个任务的实现：先看它是否与需求匹配\n- 助手：审查通过\n', 'utf8')
    for (const [file, stamp] of [
      [hitFile, '2026-11-01T10:00:00Z'],
      [zeroFile, '2026-11-02T11:00:00Z'],
      [briefFile, '2026-11-03T12:00:00Z'],
    ]) {
      await utimes(file, new Date(stamp), new Date(stamp))
    }
    const state = { cwd, dir, sessionId: 'session-cand0001', sessionFile: '' }
    const cfg = t.resolveConfig({ relevanceScanSessions: 10, relevanceHalfLifeDays: 0 })

    const picked = await t.historyCandidates(state, cfg, '数据库连接池报错怎么办')
    assert.equal(picked.mode, 'related')
    assert.ok(picked.candidates.length > 0)
    assert.equal(picked.candidates.every((item) => item.score > 0), true, 'zero-score blocks must not survive')
    assert.equal(picked.candidates.some((item) => item.file === '2026-11-02_bbbb0002.md'), false)
    // 每个候选都带 templateWeight 与 effective，供选块器排序
    assert.equal(typeof picked.candidates[0].effective, 'number')
    assert.equal(typeof picked.candidates[0].templateWeight, 'number', 'the penalty must be attached to every candidate')

    const anchor = await t.historyCandidates(state, cfg, '今天几号')
    assert.equal(anchor.mode, 'anchor', 'no match at all must fall back to the anchor branch')
    assert.equal(anchor.candidates.length, 1, 'exactly one recent turn is kept as the anchor')
    assert.equal(anchor.candidates[0].file, '2026-11-03_cccc0003.md', 'the anchor is the most recent file')

    const off = await t.historyCandidates(state, t.resolveConfig({ relevanceScanSessions: 10, relevanceAnchorTurns: 0 }), '今天几号')
    assert.equal(off.candidates.length, 0, 'relevanceAnchorTurns: 0 disables the anchor branch')
  })
```

- [ ] **步骤 2：运行测试验证失败**

运行：`node test/selftest.mjs 2>&1 | grep -E "^(PASS|FAIL) historyCandidates"`
预期：FAIL，`TypeError: t.historyCandidates is not a function`

- [ ] **步骤 3：编写最少实现代码**

把 `index.js:1554-1614` 整段（从 `/**` 注释 `relevance 模式：把所有历史轮次块…` 到 `relevanceHistorySections` 函数结束的 `}`）替换为：

```js
/**
 * relevance 模式第一步：打分产出候选，不做任何裁剪与渲染。
 * 有命中 → mode 'related'，只留过门槛（score >= minScore）的块；
 * 全零命中 → mode 'anchor'，降级成最近 relevanceAnchorTurns 块，免得冷启动工作区历史段整段消失。
 */
async function historyCandidates(state, config, query) {
  // 多扫一个文件：当前会话自己的日志会占用一个名额，随后按会话 id 过滤掉。
  const files = (await listSessionFiles(join(state.dir, 'sessions'))).slice(
    0,
    config.relevanceScanSessions + 1,
  )
  const terms = queryTerms(query)
  const now = Date.now()
  const candidates = []
  for (const file of files) {
    const text = await readIfExists(file.path)
    if (text.trim() === '') continue
    if (isOwnSessionLog(text, state.sessionId)) continue
    splitTurnBlocks(text).forEach((block, index) => {
      const score = scoreTerms(block, terms)
      const decayed = score * decayFactor(file.mtime, now, config.relevanceHalfLifeDays)
      const weight = templateWeight(block, config.relevanceTemplatePenalty)
      candidates.push({
        file: file.name,
        mtime: file.mtime,
        index,
        text: block,
        score,
        decayed,
        templateWeight: weight,
        effective: decayed * weight,
      })
    })
  }
  if (candidates.length === 0) return { candidates: [], mode: 'related' }
  const maxScore = candidates.reduce((best, item) => Math.max(best, item.score), 0)
  if (maxScore > 0) {
    return { candidates: candidates.filter((item) => item.score >= config.relevanceMinScore), mode: 'related' }
  }
  const anchor = candidates
    .slice()
    .sort((a, b) => b.mtime - a.mtime || a.index - b.index)
    .slice(0, Math.max(0, config.relevanceAnchorTurns))
  return { candidates: anchor, mode: 'anchor' }
}
```

`__test` 里加一行：

```js
  historyCandidates,
```

- [ ] **步骤 4：运行测试验证通过**

运行：`node test/selftest.mjs 2>&1 | grep -E "^(PASS|FAIL) historyCandidates"`
预期：PASS

- [ ] **步骤 5：Commit**

```bash
git add index.js test/selftest.mjs
git commit -m "refactor(memory): relevanceHistorySections 拆成 historyCandidates，只打分不渲染"
```

---

### 任务 5：接入 `buildDigest()`，删掉历史段的字符串裁剪

**文件：**
- 修改：`index.js:1801-1858`（历史段装配与收敛）、`index.js:1867-1872`（删除 `shrinkHistory`）
- 测试：`test/selftest.mjs`（新增 2 条端到端断言 + **修改 1 条既有断言**）

- [ ] **步骤 1：修改既有断言（行为变更的显式登记）**

`test/selftest.mjs:336-337`，把：

```js
    // 最近一块始终保留，保证上下文连贯
    assert.match(relevance, /样式再调一下/)
```

改为：

```js
    // 语义变更（1.3.0）：最近的块只有过了分数门槛才无条件保留。
    // 本条夹具里「样式再调一下」与本轮提问零相关，按新语义必须被挡掉。
    assert.doesNotMatch(relevance, /样式再调一下/)
```

- [ ] **步骤 2：编写失败的测试**

在任务 4 新增的那条之后插入：

```js
  await test('injected history never carries zero-score blocks end to end', async () => {
    const cwd = join(root, 'no-noise-workspace')
    const dir = await t.ensureRoot({ cwd, dir: '' }, config)
    const sessions = join(dir, 'sessions')
    const hitFile = join(sessions, '2026-11-01_aaaa0001.md')
    const noiseFile = join(sessions, '2026-11-02_bbbb0002.md')
    await writeFile(hitFile, '# 会话记录\n\n## 第 1 轮 · 10:00\n- 用户：数据库迁移时连接池报错\n- 助手：把连接池上限调小后解决\n', 'utf8')
    await writeFile(noiseFile, '# 会话记录\n\n## 第 1 轮 · 11:00\n- 用户：先合并\n- 助手：合并完成\n', 'utf8')
    for (const [file, stamp] of [[hitFile, '2026-11-01T10:00:00Z'], [noiseFile, '2026-11-02T11:00:00Z']]) {
      await utimes(file, new Date(stamp), new Date(stamp))
    }
    const digest = await t.buildDigest(
      {
        cwd,
        dir,
        sessionId: 'session-noise-0001',
        agent: {
          session: {
            deriveMessages: () => [
              { role: 'user', source: { kind: 'user' }, content: [{ type: 'text', text: '数据库连接池报错怎么办' }] },
            ],
          },
        },
      },
      t.resolveConfig({ maxInjectChars: 4000, injectMode: 'relevance' }),
    )
    assert.match(digest, /## 相关历史记录/u)
    assert.match(digest, /连接池/u, 'the matching block must be injected')
    assert.doesNotMatch(digest, /先合并/u, 'the zero-score newest block must not be injected')
    assert.ok(digest.length <= 4000)
  })

  await test('no match at all injects exactly one anchor turn under the recent heading', async () => {
    const cwd = join(root, 'anchor-workspace')
    const dir = await t.ensureRoot({ cwd, dir: '' }, config)
    const sessions = join(dir, 'sessions')
    const first = join(sessions, '2026-11-01_aaaa0001.md')
    const second = join(sessions, '2026-11-02_bbbb0002.md')
    await writeFile(first, '# 会话记录\n\n## 第 1 轮 · 10:00\n- 用户：第一次会话的问题\n- 助手：第一次回答\n', 'utf8')
    await writeFile(second, '# 会话记录\n\n## 第 1 轮 · 11:00\n- 用户：第二次会话的问题\n- 助手：第二次回答\n', 'utf8')
    for (const [file, stamp] of [[first, '2026-11-01T10:00:00Z'], [second, '2026-11-02T11:00:00Z']]) {
      await utimes(file, new Date(stamp), new Date(stamp))
    }
    const state = {
      cwd,
      dir,
      sessionId: 'session-anchor-0001',
      agent: {
        session: {
          deriveMessages: () => [
            { role: 'user', source: { kind: 'user' }, content: [{ type: 'text', text: '今天几号' }] },
          ],
        },
      },
    }
    const digest = await t.buildDigest(state, t.resolveConfig({ maxInjectChars: 4000, injectMode: 'relevance' }))
    assert.match(digest, /## 最近历史记录（按时间）/u)
    assert.doesNotMatch(digest, /## 相关历史记录/u)
    assert.equal((digest.match(/^## 第 \d+ 轮/gmu) ?? []).length, 1, 'exactly one anchor turn')
    assert.match(digest, /第二次会话的问题/u, 'the anchor is the most recent turn')

    const off = await t.buildDigest(
      { ...state, sessionId: 'session-anchor-0002' },
      t.resolveConfig({ maxInjectChars: 4000, injectMode: 'relevance', relevanceAnchorTurns: 0 }),
    )
    assert.doesNotMatch(off, /最近历史记录|相关历史记录/u, 'anchorTurns 0 must drop the history section entirely')
  })
```

- [ ] **步骤 3：运行测试验证失败**

运行：`node test/selftest.mjs 2>&1 | grep -E "^(PASS|FAIL)" | grep -E "zero-score blocks end to end|one anchor turn|picks a matching older session"`
预期：前两条 FAIL（零分块仍被注入 / 仍走旧 fallback），第三条 FAIL（旧断言已改，先看它是否按新语义失败）

- [ ] **步骤 4：编写最少实现代码**

**4a. 替换历史段装配（`index.js:1801-1818`）**

把：

```js
  const historyLimit = Math.max(0, bodyBudget - fixedText.length - 2)
  let historyText = ''
  try {
    if (historyLimit >= MIN_SECTION_CHARS) {
      if (config.injectMode === 'relevance') {
        const picked = await relevanceHistorySections(state, config, query)
        if (picked.sections.length > 0) {
          const heading = picked.mode === 'related' ? RELATED_HEADING : RECENT_HEADING
          historyText = `${heading}\n\n${picked.sections.join('\n\n')}`
        }
      } else {
        const sections = await recentHistorySections(state, config)
        if (sections.length > 0) historyText = `${RECENT_HEADING}\n\n${sections.join('\n\n')}`
      }
    }
  } catch (error) {
    warn(`挑选历史轮次失败：${error instanceof Error ? error.message : error}`)
  }
```

替换为：

```js
  const historyLimit = Math.max(0, bodyBudget - fixedText.length - 2)
  let historyText = ''
  let historyHeading = ''
  let historyGroups = []
  let historyMarker = false
  try {
    if (historyLimit >= MIN_SECTION_CHARS) {
      if (config.injectMode === 'relevance') {
        const picked = await historyCandidates(state, config, query)
        const anchor = picked.mode === 'anchor'
        historyHeading = anchor ? RECENT_HEADING : RELATED_HEADING
        const selected = selectHistoryBlocks(picked.candidates, {
          limit: historyLimit,
          heading: historyHeading,
          marker: overflowMarker,
          sessionTextLimit: config.sessionTextLimit,
          // 锚点分支不做分数过滤：它的全部意义就是"没有命中时也给一句上下文"
          minScore: anchor ? 0 : config.relevanceMinScore,
          keepRecent: anchor ? 0 : config.relevanceKeepRecent,
        })
        historyGroups = selected.groups
        historyMarker = selected.includeMarker
        const rendered = renderHistorySections(historyGroups)
        if (rendered !== '') historyText = `${historyHeading}\n\n${rendered}`
      } else {
        const sections = await recentHistorySections(state, config)
        if (sections.length > 0) {
          historyHeading = RECENT_HEADING
          historyText = `${RECENT_HEADING}\n\n${sections.join('\n\n')}`
        }
      }
    }
  } catch (error) {
    warn(`挑选历史轮次失败：${error instanceof Error ? error.message : error}`)
  }
```

**4b. 替换收敛段（`index.js:1829-1858`）**

把从 `let truncated = false` 到 `return digest` 之前那段（含 `shrinkHistory` 调用与 `while` 循环）整段，替换为：

```js
  // 历史段已在 selectHistoryBlocks() 里按转义后长度装箱，这里的收敛只是防御：
  // 万一固定段被转义撑长而越界，整组丢弃（绝不从块中间切断——那正是本 bug 的老形态）。
  const assemble = () => {
    const body = [fixedText, historyText].filter((text) => text !== '').join('\n\n')
    const parts = [...head, body]
    if (historyMarker) parts.push(overflowMarker)
    parts.push(...tail)
    return parts.join('\n')
  }

  let digest = assemble()
  while (digest.length > config.maxInjectChars && historyGroups.length > 0) {
    historyGroups = historyGroups.slice(0, -1)
    const rendered = renderHistorySections(historyGroups)
    historyText = rendered === '' ? '' : `${historyHeading}\n\n${rendered}`
    if (rendered === '') historyMarker = false
    digest = assemble()
  }
  // injectMode: 'recent' 不经过选块器、没有可丢的组：兜底整段让位，保证硬上限不被破。
  if (digest.length > config.maxInjectChars) {
    historyText = ''
    historyMarker = false
    digest = assemble()
  }
```

同一步骤里删除 `shrinkHistory()` 整个函数（`index.js:1862-1872`，含它上方那段解释性注释）。

**4c. 确认没有残留引用**

运行：`grep -n "shrinkHistory\|relevanceHistorySections\|truncated" index.js`
预期：无输出（`truncated` 变量已随旧收敛段一起删除）

- [ ] **步骤 5：运行测试验证通过**

运行：`node test/selftest.mjs 2>&1 | grep -E "^(PASS|FAIL)" | grep -E "zero-score blocks end to end|one anchor turn|picks a matching older session|budget"`

预期：全部 PASS

- [ ] **步骤 6：全量回归**

运行：`npm test 2>&1 | tail -5`
预期：`FAIL` 计数为 0（形如 `98 PASS / 0 FAIL` 的汇总行）。若有失败，逐条判断是断言需要按新语义更新，还是实现有 bug——**不许用放宽断言的方式让它变绿**。

- [ ] **步骤 7：Commit**

```bash
git add index.js test/selftest.mjs
git commit -m "feat(memory): 历史段改由选块器装载，按组丢弃收敛，删除 clipDoc/shrinkHistory 路径"
```

---

### 任务 6：真实工作区复核

**文件：**
- 不改代码。产出复核数字（写进 commit message 与后续 CHANGELOG）。

- [ ] **步骤 1：跑改造前基线（如尚未记录）**

用 `git stash` 或 `git show HEAD:index.js` 取改造前版本，对一个成熟工作区跑探针，记录：注入总长、历史段字符、零分块数、`MEMORY.md` 可见条目数。

- [ ] **步骤 2：跑改造后对照**

```bash
node -e "
const mod = await import('file:///D:/vibe-coding/plugin/dsh-memory/index.js')
const { buildDigest, resolveConfig } = mod.__test
const cwd = 'D:/Python/ai_rag_project'
const config = resolveConfig({ dirName: '.dsh-memory' })
const q = '这个项目的检索链路是怎么做的，召回效果不好该改哪里'
const state = { cwd, dir: cwd + '/.dsh-memory', sessionId: 'session-probe-0001', sessionFile: '',
  agent: { session: { deriveMessages: () => [{ role: 'user', source: { kind: 'user' }, content: [{ type: 'text', text: q }] }] } } }
const d = await buildDigest(state, config)
console.log('total', d.length, '/', config.maxInjectChars)
console.log((d.slice(d.indexOf('## 相关历史') ).match(/^## 第 \d+ 轮/gmu) ?? []).length, 'history blocks')
" --input-type=module
```

预期：`total ≤ 8000`；历史块只含命中块；`grep` 不到 `你正在审查一个任务` 这类简报块。

- [ ] **步骤 3：核对三条判据**

对着步骤 2 的输出逐条确认，任何一条不满足就回任务 5 修实现，不要改判据：

1. `total ≤ 8000`
2. 历史段里的块全部是命中块——把输出粘出来 `grep -E "你正在(审查|复审|实现)一个任务|^## 第 \d+ 轮"`，不该出现简报块
3. `MEMORY.md` 可见条目数相比改造前不下降、实测持平——历史段省下的额度**不会回流**给它（记忆段仍受 `planBudget` 配额表 × scale 约束）

- [ ] **步骤 4：把复核结论写进任务 7 的 CHANGELOG body**

任务 7 的 commit message body 里用一句实测对照收尾，例如：

```
复核（ai_rag_project, 8000 预算）：注入总长 7990 → 7905，历史段 3312 → 3086 字符（基线为早先时点记录值；扫描窗口随会话新增漂移，今日 v1.2.0 复跑结构一致但字符数偏低 4–6%）；同样预算内 4 块全部换成命中块，派发简报块 有 → 0（窗口内 16 个简报候选全部降权出局），`MEMORY.md` 可见条目 3 / 21 → 3 / 21 持平（省下的额度没有回流）。
```

计划里的基线常量（3312、4 块中 3 块等）是早先时点的记录值；引用基线字符数时必须带上窗口漂移注。

---

### 任务 7：文档同步与版本

**文件：**
- 修改：`docs/ARCHITECTURE.md:57`（§4 第三条）、`docs/ARCHITECTURE.md:59-67`（§4.1）、`docs/ARCHITECTURE.md:80-88`（§5）
- 修改：`docs/CONFIG.md`（配置字段表）
- 修改：`README.md`（注入说明表、`relevance`/`recent` 对比表）
- 修改：`CHANGELOG.md`（新增 `[1.3.0]`）
- 修改：`package.json:version`

- [ ] **步骤 1：`docs/ARCHITECTURE.md` §4 第三条**

把「工作区根 `MEMORY.md` 与历史轮次块仍保留两端（`clipDoc`）」改为说明历史段已不参与 `clipDoc`：

```markdown
工作区根 `MEMORY.md` 仍保留两端（`clipDoc`），中间省略处插入明确标记；**历史轮次段不再走 `clipDoc`**——它是有序列表，该按名次取舍而不是保两端，详见 §5。
```

- [ ] **步骤 2：`docs/ARCHITECTURE.md` §5 改写**

整节替换为：

```markdown
### 5. `relevance` 打分与选块（纯本地）

- `queryTerms()` 把本轮用户输入切成「中文相邻二字组 + 英文词」，剔除中英文高频停用词；`scoreTerms()` 统计命中**不同**词的个数；再乘基于文件 mtime 的时间衰减（`relevanceHalfLifeDays`，默认 30 天）。
- **派发简报降权**：块首条 `- 用户：` 行命中 `BRIEF_PATTERN`（任务板/子代理派发出来的简报原文）时，有效分乘 `relevanceTemplatePenalty`（默认 0.25）。只降权不删除。
- **两条分支**：有命中 → `related`，候选只留 `score >= relevanceMinScore`（默认 1，`0` 恢复旧行为）；全零命中 → `anchor`，降级成最近 `relevanceAnchorTurns`（默认 1，`0` 关闭）块。
- **选块器 `selectHistoryBlocks()`**：纯函数，零分过滤 → 按 `effective` 排序（锚点块跳过排名但仍受门槛约束）→ 贪心装箱，放不下时残量 ≥ `MIN_HISTORY_TAIL`（200）才 `clipTail` 收尾，否则整块放弃。记账用 `escapeMemoryTags()` 之后的长度，所以装配阶段不会溢出。
- **收敛**：`buildDigest()` 若仍越界，按**组**从尾丢弃，绝不从块中间切断。
```

- [ ] **步骤 3：`docs/CONFIG.md` 与 `README.md`**

在配置表里加三行（字段名 + 默认值 + 说明 + 回退语义），并在 `relevanceKeepRecent` 那一行补一句语义变更说明：**「仅当该块通过 `relevanceMinScore` 门槛时才无条件保留」**。README 的注入说明表把「按相关度挑选」一行改为「按相关度挑选 + 零分过滤 + 简报降权」。

- [ ] **步骤 4：`CHANGELOG.md` 新增 `[1.3.0]`**

```markdown
## [1.3.0] - 2026-12-13

### 新增
- `relevanceMinScore`：命中块入选的分数门槛（默认 1；`0` = 旧行为）
- `relevanceTemplatePenalty`：派发简报类轮次块的降权系数（默认 0.25；`1` = 关闭）
- `relevanceAnchorTurns`：无命中时注入最近几轮作锚点（默认 1；`0` = 整段不注入）

### 修复
- 相关历史段不再注入零分块（实测成熟工作区 4 块中 3 块为零分、占历史段 84% 字符）
- 相关历史段的裁剪方向与排序方向相反：原先用 `clipDoc()` 保头 30% / 尾 70%，而排序是「最相关在前」，导致 70% 预算给了排最后的最差块。改由选块器按名次分配预算
- 历史段不再从块中间切断

### 变更
- **`relevanceKeepRecent` 语义变更**：最近块只在 `score >= relevanceMinScore` 时才无条件保留（原先无条件保留，实测会锁定一句 `先合并` 这类零信息量轮次、占 800+ 字符）
```

- [ ] **步骤 5：版本号**

`package.json` 的 `"version": "1.2.0"` → `"1.3.0"`。

- [ ] **步骤 6：验证**

运行：`npm run check`
预期：`check:syntax` 通过、`check:secrets` 通过、自检全 PASS

- [ ] **步骤 7：Commit**

```bash
git add docs README.md CHANGELOG.md package.json
git commit -m "docs(release): v1.3.0 注入相关性优化（零分块过滤 + 选块器 + 简报降权）"
```

---

## 完成判据

- [ ] `npm run check` 全绿（语法 + 密钥扫描 + 自检）
- [ ] `grep -n "relevanceHistorySections\|shrinkHistory" index.js` 无输出
- [ ] 真实工作区复核：历史段只剩通过门槛的命中块（零分块为 0 是双重过滤的结构性保证，不作为独立证据），派发简报块 = 0，总长 ≤ `maxInjectChars`；`MEMORY.md` 可见条目持平（历史段省下的额度没有回流）
- [ ] `relevanceMinScore: 0` 能把行为切回旧口径（零分块重新入选）
- [ ] `CHANGELOG.md` 里 `relevanceKeepRecent` 的语义变更被显式登记
