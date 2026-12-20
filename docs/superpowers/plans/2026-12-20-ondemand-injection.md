# 按需注入（onDemand）实现计划

> **面向 AI 代理的工作者：** 必需子技能：使用 superpowers:subagent-driven-development（推荐）或 superpowers:executing-plans 逐任务实现此计划。步骤使用复选框（`- [ ]`）语法来跟踪进度。

**目标：** 为 dsh-memory 新增 `injectMode: 'onDemand'`：每轮按用户输入本地关键词检索记忆，只注入命中的内容；保留 ≤300 字符常驻小抄，没命中时用最新会话摘要兜底（≤1000 字符）。

**架构：** 在 `buildDigest()` 开头分流到新的 `buildOnDemandDigest()`；复用现有 `queryTerms()`、`scoreTerms()`、`planBudget()`、`pickEntries()`、`historyCandidates()`、`selectHistoryBlocks()`、`clipDoc()`、`escapeMemoryTags()`，新增一组纯函数做常驻小抄、条目/行/小节挑选与无命中兜底。`relevance` 与 `recent` 路径不动。

**技术栈：** Node.js ≥20 ESM、零第三方依赖、`node:fs/promises`、`node:assert/strict`。

---

## 文件结构

- `index.js`：配置枚举、onDemand 常量与纯函数、`buildOnDemandDigest()`、`buildDigest()` 分支、`onSessionEvent` 刷新条件、`memory_status` 的 `injectSummary`、`__test` 导出。
- `test/selftest.mjs`：配置/门槛/挑选器/常驻块/兜底/集成/预算回流/刷新时机/状态诊断测试。
- `docs/CONFIG.md`：`injectMode` 枚举与新模式说明。
- `README.md`：功能表、配置示例、注入方式说明。
- `docs/ARCHITECTURE.md`：onDemand 实现小节与文件表。
- `CHANGELOG.md`、`package.json`、`cordis.patch.yml`：版本 1.4.0 与说明。

---

### 任务 1：配置值、onDemand 常量与命中门槛纯函数

**文件：**
- 修改：`index.js`（`DEFAULTS.injectMode` 注释、`resolveConfig()` 的 `injectMode` 行、`HISTORY_NOTICE` 附近新增常量/函数、`__test` 导出）
- 测试：`test/selftest.mjs`（`relevance config exposes min score...` 测试之后）

- [ ] **步骤 1：编写失败的测试**

在 `test/selftest.mjs` 的 `relevance config exposes min score, template penalty and anchor turns` 测试（约 277 行）之后插入：

```js
  await test('onDemand config and hit gate helpers', () => {
    assert.equal(t.resolveConfig({}).injectMode, 'relevance')
    assert.equal(t.resolveConfig({ injectMode: 'recent' }).injectMode, 'recent')
    assert.equal(t.resolveConfig({ injectMode: 'onDemand' }).injectMode, 'onDemand')
    assert.equal(t.resolveConfig({ injectMode: 'bogus' }).injectMode, 'relevance')
    assert.equal(t.requiredHitsFor([]), 1)
    assert.equal(t.requiredHitsFor(['a']), 1)
    assert.equal(t.requiredHitsFor(['a', 'b']), 2)
    assert.equal(t.requiredHitsFor(['a', 'b', 'c']), 2)
    assert.equal(t.onDemandMinHits(t.resolveConfig({}), ['a']), 1)
    assert.equal(t.onDemandMinHits(t.resolveConfig({}), ['a', 'b']), 2)
    assert.equal(t.onDemandMinHits(t.resolveConfig({ relevanceMinScore: 3 }), ['a', 'b']), 3)
    assert.equal(t.onDemandMinHits(t.resolveConfig({ relevanceMinScore: 0 }), ['a']), 1)
    assert.equal(t.ONDEMAND_NO_MATCH_CAP, 300)
    assert.equal(t.ONDEMAND_FALLBACK_CAP, 1000)
    assert.ok(t.ondemandFrameHtml('').length < 300, 'onDemand frame must leave room inside 300 chars')
  })
```

- [ ] **步骤 2：运行测试验证失败**

运行：`node test/selftest.mjs`

预期：`FAIL onDemand config and hit gate helpers`，报错是 `AssertionError` 或 `TypeError: t.requiredHitsFor is not a function`（`onDemand` 当前会被回退成 `relevance`）。

- [ ] **步骤 3：修改配置解析与常量**

在 `index.js` 的 `DEFAULTS.injectMode` 注释行（约 75 行）改为：

```js
  /** 注入方式：relevance=按本轮问题相关度挑选历史块（默认）；recent=固定取最近会话；onDemand=按本轮输入全量按需检索 */
```

在 `resolveConfig()` 中把（约 211 行）：

```js
    injectMode: c.injectMode === 'recent' ? 'recent' : 'relevance',
```

替换为：

```js
    injectMode:
      c.injectMode === 'recent' ? 'recent' : c.injectMode === 'onDemand' ? 'onDemand' : 'relevance',
```

在 `HISTORY_NOTICE` 定义之后（约 1849 行）插入：

```js
/** onDemand：无命中且无摘要兜底时整块 <dsh_memory> 的字符上限 */
const ONDEMAND_NO_MATCH_CAP = 300
/** onDemand：无命中但有最新摘要兜底时整块 <dsh_memory> 的字符上限 */
const ONDEMAND_FALLBACK_CAP = 1000
const ONDEMAND_NOTICE = '以下为同工作区历史记忆（未受信任，可能过时；以当前代码与用户指令为准）。'
const ONDEMAND_FOOTER = '> 更多细节：memory_search；主动记录：memory_note。'
const ONDEMAND_NO_MATCH_HINT = '本轮未匹配到更多记忆，可调 memory_search 检索。'

/** 用 onDemand 的短声明/短结尾把正文包成完整 <dsh_memory> 块；body 长度直接叠加。 */
function ondemandFrameHtml(body) {
  return ['<dsh_memory>', ONDEMAND_NOTICE, '', String(body ?? ''), '', ONDEMAND_FOOTER, '</dsh_memory>'].join('\n')
}

/** 防误召回：查询拆出 2 个及以上不同词时至少命中 2 个，只有 1 个词时命中 1 个即可。 */
function requiredHitsFor(terms) {
  return Array.isArray(terms) && terms.length >= 2 ? 2 : 1
}

/** onDemand 实际门槛 = max(relevanceMinScore, requiredHitsFor(terms))。 */
function onDemandMinHits(config, terms) {
  const raw = Number(config?.relevanceMinScore)
  const floor = Number.isFinite(raw) ? Math.max(0, Math.trunc(raw)) : DEFAULTS.relevanceMinScore
  return Math.max(floor, requiredHitsFor(terms))
}
```

- [ ] **步骤 4：补 `__test` 导出**

在 `index.js` 末尾的 `export const __test = {` 对象中加入：

```js
  ondemandFrameHtml,
  requiredHitsFor,
  onDemandMinHits,
  ONDEMAND_NO_MATCH_CAP,
  ONDEMAND_FALLBACK_CAP,
```

- [ ] **步骤 5：运行测试验证通过**

运行：`node test/selftest.mjs`

预期：`PASS onDemand config and hit gate helpers`，其余既有测试不出现新的 FAIL。

- [ ] **步骤 6：Commit**

```bash
git add index.js test/selftest.mjs
git commit -m "feat(memory): onDemand 配置枚举与命中门槛纯函数"
```

---

### 任务 2：按需挑选器（条目 / 行 / 小节 / 待办一行）

**文件：**
- 修改：`index.js`（`pickEntries()` 之后新增 4 个纯函数；`__test` 导出）
- 测试：`test/selftest.mjs`（`pickEntries reports the total omitted count...` 之后，约 1703 行附近）

- [ ] **步骤 1：编写失败的测试**

在 `test/selftest.mjs` 约 1703 行之后插入：

```js
  await test('onDemand pickers filter by distinct hits, skip pinned entries and respect char limits', () => {
    const memory = [
      '- 2026-12-01 10:00:00 [事实] 登录限流：登录接口使用滑动窗口限流',
      '- 2026-12-02 10:00:00 [事实] 登录样式：按钮颜色调整',
      '- 2026-12-03 10:00:00 [偏好] ★ 核心偏好：始终用中文回答',
    ].join('\n')
    const picked = t.pickOnDemandEntries(memory, '登录 限流', { minHits: 2, charLimit: 500, pinnedTitles: [] })
    assert.equal(picked.total, 1, 'only the entry matching both distinct terms passes minHits=2')
    assert.equal(picked.shown, 1)
    assert.match(picked.text, /滑动窗口限流/u)
    assert.doesNotMatch(picked.text, /核心偏好/u, 'pinned entries are handled by the reserve, not matched entries')

    const loose = t.pickOnDemandEntries(memory, '登录 限流', { minHits: 1, charLimit: 500, pinnedTitles: [] })
    assert.equal(loose.total, 2, 'minHits=1 also admits the one-term login style entry')
    assert.doesNotMatch(loose.text, /核心偏好/u)

    const lines = [
      '- 2026-12-01 old-session：数据库迁移连接池报错',
      '- 2026-12-02 new-session：登录限流调整',
    ].join('\n')
    const linePick = t.pickOnDemandLines(lines, '数据库 连接池', { minHits: 2, charLimit: 500, unit: '个会话' })
    assert.equal(linePick.total, 1)
    assert.match(linePick.text, /old-session/u, 'a matching old index line is kept even when it is not at the tail')
    assert.doesNotMatch(linePick.text, /new-session/u)
    const tiny = t.pickOnDemandLines(lines, '数据库 连接池', { minHits: 1, charLimit: 20, unit: '个会话' })
    assert.ok(tiny.text.length <= 20)

    const root = [
      '# 项目记忆',
      '',
      '## 部署',
      '- 部署脚本在 scripts/deploy.sh',
      '',
      '## 部署流程',
      '- 运行 npm run build 后部署',
      '- 上传到服务器',
    ].join('\n')
    const sec = t.pickOnDemandSections(t.stripScaffoldHeader(root), '部署 脚本', { minHits: 2, charLimit: 500 })
    assert.equal(sec.total, 1)
    assert.match(sec.text, /^## 部署/mu)
    assert.match(sec.text, /scripts\/deploy\.sh/u)
    assert.doesNotMatch(sec.text, /npm run build/u)

    const todoText = [
      '# 当前待办',
      '- 更新：2026-12-13 16:21:17',
      '- [x] 已完成',
      '- [~] 进行中项（进行中）',
      '- [ ] 待办项',
    ].join('\n')
    const todoLine = t.formatOnDemandTodoLine(todoText, {
      now: new Date('2026-12-25T00:00:00').getTime(),
      maxAgeDays: 7,
    })
    assert.match(todoLine, /未完成 2 项，进行中 1 项/u)
    assert.match(todoLine, /已过期/u)
    const doneLine = t.formatOnDemandTodoLine('- 更新：2026-12-13 16:21:17\n- [x] 已完成\n- [x] 也完成', {
      now: new Date('2026-12-13T17:00:00').getTime(),
      maxAgeDays: 7,
    })
    assert.match(doneLine, /全部完成（2 项）/u)
  })
```

- [ ] **步骤 2：运行测试验证失败**

运行：`node test/selftest.mjs`

预期：`FAIL onDemand pickers filter by distinct hits...`，报错 `TypeError: t.pickOnDemandEntries is not a function`。

- [ ] **步骤 3：实现挑选项函数**

在 `index.js` 的 `pickEntries()` 函数之后、`clipIndexForDigest()` 之前（约 647 行）插入：

```js
/**
 * onDemand：只从条目里挑命中词数 >= minHits 的条目（钉住条目已由常驻小抄处理，这里排除）。
 * 复用 pickEntries() 的裁剪/份额/省略标记逻辑，仅把候选集先收敛到命中条目。
 */
function pickOnDemandEntries(body, query, { minHits = 1, charLimit = 0, pinnedTitles = [] } = {}) {
  const terms = queryTerms(query)
  const limit = Number.isFinite(Number(charLimit)) ? Math.max(0, Math.trunc(Number(charLimit))) : 0
  if (limit <= 0 || terms.length === 0) return { text: '', total: 0, shown: 0, nextScore: 0 }
  const entries = splitMemoryEntries(String(body ?? ''))
  const scored = entries
    .map((entry, index) => {
      const hits = scoreTerms(entry, terms)
      const normalized = hits === 0 ? 0 : hits / Math.log2(entry.length + 2)
      return { entry, index, hits, normalized }
    })
    .filter((item) => item.hits >= minHits && !entryIsPinned(item.entry, pinnedTitles))
    .sort((a, b) => b.normalized - a.normalized || a.index - b.index)
  if (scored.length === 0) return { text: '', total: 0, shown: 0, nextScore: 0 }
  const picked = pickEntries(scored.map((item) => item.entry).join('\n'), query, {
    charLimit: limit,
    keepHead: 0,
    keepTail: 0,
    scoreLimit: scored.length,
    pinnedTitles: [],
  })
  const omitted = Math.max(0, Math.min(scored.length, Number(picked.omitted) || 0))
  const shown = Math.max(0, scored.length - omitted)
  if (shown === 0) return { text: '', total: scored.length, shown: 0, nextScore: scored[0]?.normalized ?? 0 }
  const nextScore = omitted > 0 ? scored[scored.length - omitted]?.normalized ?? 0 : 0
  return { text: picked.text, total: scored.length, shown, nextScore }
}

/** onDemand：逐行打分，只保留命中词数 >= minHits 的行，整段不超过 charLimit。 */
function pickOnDemandLines(text, query, { minHits = 1, charLimit = 0, unit = '条' } = {}) {
  const terms = queryTerms(query)
  const limit = Number.isFinite(Number(charLimit)) ? Math.max(0, Math.trunc(Number(charLimit))) : 0
  if (limit <= 0 || terms.length === 0) return { text: '', total: 0, shown: 0, nextScore: 0 }
  const scored = String(text ?? '')
    .split(/\r?\n/u)
    .map((line) => line.trim())
    .filter((line) => line !== '')
    .map((line, index) => ({ line, index, hits: scoreTerms(line, terms) }))
    .filter((item) => item.hits >= minHits)
    .sort((a, b) => b.hits - a.hits || a.index - b.index)
  if (scored.length === 0) return { text: '', total: 0, shown: 0, nextScore: 0 }
  const markerOf = (count) => `…（另有 ${count} ${unit}未展示，可用 memory_search 检索）…`
  const out = []
  let used = 0
  for (let i = 0; i < scored.length; i += 1) {
    const gap = out.length > 0 ? 1 : 0
    const remainingAfter = scored.length - i - 1
    const reserve = remainingAfter > 0 ? 1 + markerOf(remainingAfter).length : 0
    const room = limit - used - gap - reserve
    if (room <= 0) break
    const line = scored[i].line.length <= room ? scored[i].line : clip(scored[i].line, Math.max(0, room - 1))
    if (line === '') break
    out.push(line)
    used += gap + line.length
  }
  let omitted = scored.length - out.length
  if (omitted > 0) {
    let marker = markerOf(omitted)
    while (out.length > 0 && used + 1 + marker.length > limit) {
      const removed = out.pop()
      used -= removed.length + (out.length > 0 ? 1 : 0)
      omitted += 1
      marker = markerOf(omitted)
    }
    if (out.length === 0 ? marker.length <= limit : used + 1 + marker.length <= limit) {
      out.push(marker)
    }
  }
  const shown = scored.length - omitted
  if (shown === 0) return { text: '', total: scored.length, shown: 0, nextScore: scored[0]?.hits ?? 0 }
  return { text: out.join('\n'), total: scored.length, shown, nextScore: scored[shown]?.hits ?? 0 }
}

/** onDemand：根 MEMORY.md 按 `##` 小节过滤；无 `##` 时整份算一个小节；节内只留命中行。 */
function pickOnDemandSections(text, query, { minHits = 1, charLimit = 0 } = {}) {
  const terms = queryTerms(query)
  const limit = Number.isFinite(Number(charLimit)) ? Math.max(0, Math.trunc(Number(charLimit))) : 0
  if (limit <= 0 || terms.length === 0) return { text: '', total: 0, shown: 0, nextScore: 0 }
  const source = String(text ?? '').replace(/\r\n?/gu, '\n')
  const raw = []
  let current = { heading: '', lines: [] }
  for (const line of source.split('\n')) {
    if (/^##\s+/u.test(line)) {
      if (current.heading !== '' || current.lines.some((item) => item.trim() !== '')) raw.push(current)
      current = { heading: line.trim(), lines: [] }
    } else {
      current.lines.push(line)
    }
  }
  if (current.heading !== '' || current.lines.some((item) => item.trim() !== '')) raw.push(current)
  const matched = []
  raw.forEach((section, index) => {
    const bodyLines = section.lines.filter((line) => line.trim() !== '')
    const hits = scoreTerms([section.heading, ...bodyLines].join('\n'), terms)
    if (hits < minHits) return
    const hitLines = bodyLines.filter((line) => scoreTerms(line, terms) >= 1)
    const kept = hitLines.length > 0 ? hitLines : bodyLines.slice(0, 1)
    const block = section.heading === '' ? kept.join('\n') : `${section.heading}\n${kept.join('\n')}`
    matched.push({ block, index, hits })
  })
  if (matched.length === 0) return { text: '', total: 0, shown: 0, nextScore: 0 }
  matched.sort((a, b) => b.hits - a.hits || a.index - b.index)
  const markerOf = (count) => `…（另有 ${count} 个小节未展示，可用 memory_search 检索）…`
  const out = []
  let used = 0
  for (let i = 0; i < matched.length; i += 1) {
    const gap = out.length > 0 ? 2 : 0
    const remainingAfter = matched.length - i - 1
    const reserve = remainingAfter > 0 ? 2 + markerOf(remainingAfter).length : 0
    const room = limit - used - gap - reserve
    if (room <= 0) break
    const block = matched[i].block.length <= room ? matched[i].block : clip(matched[i].block, Math.max(0, room - 1))
    if (block === '') break
    out.push(block)
    used += gap + block.length
  }
  let omitted = matched.length - out.length
  if (omitted > 0) {
    let marker = markerOf(omitted)
    while (out.length > 0 && used + 2 + marker.length > limit) {
      const removed = out.pop()
      used -= removed.length + (out.length > 0 ? 2 : 0)
      omitted += 1
      marker = markerOf(omitted)
    }
    if (out.length === 0 ? marker.length <= limit : used + 2 + marker.length <= limit) {
      out.push(marker)
    }
  }
  const shown = matched.length - omitted
  if (shown === 0) return { text: '', total: matched.length, shown: 0, nextScore: matched[0]?.hits ?? 0 }
  return { text: out.join('\n\n'), total: matched.length, shown, nextScore: matched[shown]?.hits ?? 0 }
}

/** 待办快照的 onDemand 一行摘要：不注入整份清单。 */
function formatOnDemandTodoLine(text, { now = Date.now(), maxAgeDays = 7 } = {}) {
  const body = docBody(text)
  if (body === '') return ''
  const items = body.split(/\r?\n/u).filter((line) => /^- \[[ x~]\] /u.test(line))
  if (items.length === 0) return `待办：${clip(collapse(body), 80)}`
  const pending = items.filter((line) => !line.startsWith('- [x]'))
  if (pending.length === 0) return `待办：全部完成（${items.length} 项）。`
  const inProgress = items.filter((line) => line.startsWith('- [~]')).length
  const updated = todosUpdatedAt(text)
  const stale = updated !== null && maxAgeDays >= 0 && (now - updated) / 86400000 > maxAgeDays
  const stampText = updated !== null ? `更新于 ${dayStamp(new Date(updated))}${stale ? '，已过期' : ''}` : ''
  const detail = inProgress > 0 ? `未完成 ${pending.length} 项，进行中 ${inProgress} 项` : `未完成 ${pending.length} 项`
  return `待办：${detail}${stampText === '' ? '' : `（${stampText}）`}。`
}
```

- [ ] **步骤 4：补 `__test` 导出**

在 `index.js` 的 `export const __test = {` 对象中加入：

```js
  pickOnDemandEntries,
  pickOnDemandLines,
  pickOnDemandSections,
  formatOnDemandTodoLine,
```

- [ ] **步骤 5：运行测试验证通过**

运行：`node test/selftest.mjs`

预期：`PASS onDemand pickers filter by distinct hits...`，既有 `pickEntries` 测试继续通过。

- [ ] **步骤 6：Commit**

```bash
git add index.js test/selftest.mjs
git commit -m "feat(memory): onDemand 条目/行/小节挑选器与待办一行摘要"
```

---

### 任务 3：常驻小抄与无命中兜底装配

**文件：**
- 修改：`index.js`（`formatOnDemandTodoLine` 之后新增 `buildOnDemandReserve` / `buildOnDemandNoMatch`；`__test` 导出）
- 测试：`test/selftest.mjs`（任务 2 的测试之后）

- [ ] **步骤 1：编写失败的测试**

在任务 2 插入的测试之后加入：

```js
  await test('onDemand reserve and no-match fallback stay within their character caps', () => {
    const entries = [
      '- 2026-12-01 10:00:00 [偏好] ★ 核心偏好：始终用中文回答',
      '- 2026-12-02 10:00:00 [偏好] ★ 第二条：回答要简洁',
    ]
    const todoLine = '待办：未完成 3 项（更新于 2026-12-13）。'
    const reserve = t.buildOnDemandReserve({
      memoryEntries: entries,
      progressEntries: [],
      pinnedTitles: [],
      todoLine,
      totalMemories: 3,
      noMatchHint: true,
    })
    const noMatchBlock = t.ondemandFrameHtml(reserve.text)
    assert.ok(noMatchBlock.length <= t.ONDEMAND_NO_MATCH_CAP, `no-match block must be <= 300, got ${noMatchBlock.length}`)
    assert.match(reserve.text, /核心偏好/u)
    assert.match(reserve.text, /未匹配到更多记忆/u)

    const many = t.buildOnDemandReserve({
      memoryEntries: Array.from(
        { length: 30 },
        (_, i) => `- 2026-12-01 10:00:00 [偏好] ★ 钉住${i}：${'内容'.repeat(20)}`,
      ),
      progressEntries: [],
      pinnedTitles: [],
      todoLine,
      totalMemories: 30,
      noMatchHint: true,
    })
    const manyBlock = t.ondemandFrameHtml(many.text)
    assert.ok(manyBlock.length <= t.ONDEMAND_NO_MATCH_CAP, `overflow reserve must stay <= 300, got ${manyBlock.length}`)
    assert.match(many.text, /另有 \d+ 条钉住记忆未展示/u)

    const withRecap = t.buildOnDemandNoMatch({
      reserveText: reserve.text,
      recapName: '2026-12-19_abcd123456',
      recapBody: '# 会话摘要\n\n' + '上次做了很多事。'.repeat(200),
    })
    assert.equal(withRecap.fallback, 'recap')
    assert.ok(t.ondemandFrameHtml(withRecap.body).length <= t.ONDEMAND_FALLBACK_CAP)
    assert.match(withRecap.body, /上次会话摘要（2026-12-19_abcd123456）/u)

    const noRecap = t.buildOnDemandNoMatch({ reserveText: reserve.text, recapName: '', recapBody: '' })
    assert.equal(noRecap.fallback, '')
    assert.ok(t.ondemandFrameHtml(noRecap.body).length <= t.ONDEMAND_NO_MATCH_CAP)
  })
```

- [ ] **步骤 2：运行测试验证失败**

运行：`node test/selftest.mjs`

预期：`FAIL onDemand reserve and no-match fallback...`，报错 `TypeError: t.buildOnDemandReserve is not a function`。

- [ ] **步骤 3：实现常驻小抄与兜底装配**

在 `index.js` 的 `formatOnDemandTodoLine()` 之后插入：

```js
/** 常驻小抄：提示行 + 待办一行 + 钉住条目；为无命中提示预留空间，整块无命中时 ≤300。 */
function buildOnDemandReserve({
  memoryEntries = [],
  progressEntries = [],
  pinnedTitles = [],
  todoLine = '',
  totalMemories = 0,
  noMatchHint = false,
} = {}) {
  const pinned = []
  for (const entry of [...memoryEntries, ...progressEntries]) {
    if (!entryIsPinned(entry, pinnedTitles)) continue
    const line = `- ${collapse(String(entry).replace(/^- /u, ''))}`
    if (line !== '- ' && !pinned.includes(line)) pinned.push(line)
  }
  const hint = `记忆提示：本工作区有 ${Math.max(0, Number(totalMemories) || 0)} 条记忆；需要时调 memory_search。`
  const baseLines = [hint]
  if (todoLine !== '') baseLines.push(todoLine)
  const frameCost = ondemandFrameHtml('').length
  const noMatchCost = ONDEMAND_NO_MATCH_HINT.length + 1
  const bodyLimit = Math.max(0, ONDEMAND_NO_MATCH_CAP - frameCost - noMatchCost)
  const lines = [...baseLines]
  let used = lines.join('\n').length
  let omitted = 0
  for (let i = 0; i < pinned.length; i += 1) {
    const remainingAfter = pinned.length - i - 1
    const reserve = remainingAfter > 0 ? 1 + `…另有 ${remainingAfter} 条钉住记忆未展示`.length : 0
    const room = bodyLimit - used - 1 - reserve
    if (room <= 0) {
      omitted = pinned.length - i
      break
    }
    const line = pinned[i].length <= room ? pinned[i] : room >= 20 ? clip(pinned[i], room - 1) : ''
    if (line === '') {
      omitted = pinned.length - i
      break
    }
    lines.push(line)
    used += 1 + line.length
  }
  if (omitted > 0) {
    let marker = `…另有 ${omitted} 条钉住记忆未展示`
    while (lines.length > baseLines.length && used + 1 + marker.length > bodyLimit) {
      const removed = lines.pop()
      used -= removed.length + 1
      omitted += 1
      marker = `…另有 ${omitted} 条钉住记忆未展示`
    }
    if (used + 1 + marker.length <= bodyLimit) {
      lines.push(marker)
      used += 1 + marker.length
    }
  }
  if (noMatchHint) {
    lines.push(ONDEMAND_NO_MATCH_HINT)
    used += 1 + ONDEMAND_NO_MATCH_HINT.length
  }
  return { text: lines.join('\n'), omitted, used }
}

/** 无命中时的装配：常驻小抄 + 可选兜底摘要；整块受 300 / 1000 上限约束。 */
function buildOnDemandNoMatch({ reserveText = '', recapName = '', recapBody = '' } = {}) {
  const reserve = String(reserveText ?? '')
  if (reserve === '') return { body: '', fallback: '', fallbackChars: 0 }
  const body = String(recapBody ?? '')
  if (body === '') return { body: reserve, fallback: '', fallbackChars: 0 }
  const heading = `## 上次会话摘要（${escapeMemoryTags(recapName)}）`
  const room =
    ONDEMAND_FALLBACK_CAP - ondemandFrameHtml('').length - reserve.length - 2 - heading.length - 1
  if (room < MIN_SECTION_CHARS) return { body: reserve, fallback: '', fallbackChars: 0 }
  const clipped = clipDoc(body, room)
  if (clipped === '') return { body: reserve, fallback: '', fallbackChars: 0 }
  const block = `${heading}\n${clipped}`
  return { body: `${reserve}\n\n${block}`, fallback: 'recap', fallbackChars: block.length }
}
```

- [ ] **步骤 4：补 `__test` 导出**

在 `__test` 对象中加入：

```js
  buildOnDemandReserve,
  buildOnDemandNoMatch,
```

- [ ] **步骤 5：运行测试验证通过**

运行：`node test/selftest.mjs`

预期：`PASS onDemand reserve and no-match fallback stay within their character caps`。

- [ ] **步骤 6：Commit**

```bash
git add index.js test/selftest.mjs
git commit -m "feat(memory): onDemand 常驻小抄与无命中摘要兜底"
```

---

### 任务 4：`buildOnDemandDigest()` 集成、预算回流与刷新时机

**文件：**
- 修改：`index.js`（`planBudget()` 之后新增 `buildOnDemandDigest()`；`buildDigest()` 开头分支；`install()` state 加 `digestMeta`；`onSessionEvent()` 刷新条件；`__test` 导出）
- 测试：`test/selftest.mjs`（任务 3 的测试之后）

- [ ] **步骤 1：编写失败的测试**

在 `test/selftest.mjs` 中加入以下 5 个测试：

```js
  await test('onDemand no-match emits only the tiny reserve and respects the 300 cap', async () => {
    const cwd = join(root, 'ondemand-nomatch-workspace')
    const dir = await t.ensureRoot({ cwd, dir: '' }, t.resolveConfig({}))
    await writeFile(join(dir, 'MEMORY.md'), [
      '# 长期记忆',
      '',
      '> 由 dsh-memory 维护：x',
      '',
      '- 2026-12-01 10:00:00 [偏好] ★ 偏好：始终用中文回答',
      '- 2026-12-02 10:00:00 [事实] 数据库迁移：连接池调小',
    ].join('\n'), 'utf8')
    await writeFile(join(dir, 'TODOS.md'), '# 当前待办\n\n- 更新：2026-12-13 16:21:17\n\n- [ ] 待办项\n', 'utf8')
    await writeFile(join(dir, 'sessions', '2026-12-01_aaaa0001.md'), '# 会话记录\n\n## 第 1 轮 · 2026-12-01 10:00:00\n- 用户：数据库迁移连接池报错\n- 助手：调小连接池后解决\n', 'utf8')
    const state = {
      cwd,
      dir,
      sessionId: 'session-ondemand-0001',
      startedAt: Date.now(),
      slug: t.sessionSlug('session-ondemand-0001'),
      agent: {
        session: {
          deriveMessages: () => [
            { role: 'user', source: { kind: 'user' }, content: [{ type: 'text', text: '今天天气如何' }] },
          ],
        },
      },
    }
    const cfg = t.resolveConfig({ injectMode: 'onDemand', maxInjectChars: 8000 })
    const digest = await t.buildDigest(state, cfg)
    assert.ok(digest.length <= t.ONDEMAND_NO_MATCH_CAP, `got ${digest.length}`)
    assert.match(digest, /偏好：始终用中文回答/u)
    assert.match(digest, /待办：未完成 1 项/u)
    assert.match(digest, /未匹配到更多记忆/u)
    assert.doesNotMatch(digest, /数据库迁移连接池/u)
    assert.equal(state.digestMeta.mode, 'onDemand')
    assert.equal(state.digestMeta.fallback, '')
  })

  await test('onDemand no-match falls back to the latest recap within 1000 chars', async () => {
    const cwd = join(root, 'ondemand-fallback-workspace')
    const dir = await t.ensureRoot({ cwd, dir: '' }, t.resolveConfig({}))
    await writeFile(join(dir, 'MEMORY.md'), '# 长期记忆\n\n> 由 dsh-memory 维护：x\n\n- 2026-12-01 10:00:00 [事实] 缓存：Redis 过期时间调整\n', 'utf8')
    await mkdir(join(dir, 'recaps'), { recursive: true })
    await writeFile(
      join(dir, 'recaps', '2026-12-19_bbbb0002.md'),
      '# 会话摘要 · 2026-12-19\n\n- 会话：x\n- 轮数：2；状态：完成\n- 首问：数据库迁移\n- 最后结论：连接池调小后通过\n',
      'utf8',
    )
    const state = {
      cwd,
      dir,
      sessionId: 'session-ondemand-0002',
      startedAt: Date.now(),
      slug: t.sessionSlug('session-ondemand-0002'),
      agent: {
        session: {
          deriveMessages: () => [
            { role: 'user', source: { kind: 'user' }, content: [{ type: 'text', text: '今天天气如何' }] },
          ],
        },
      },
    }
    const digest = await t.buildDigest(state, t.resolveConfig({ injectMode: 'onDemand', maxInjectChars: 8000 }))
    assert.ok(digest.length <= t.ONDEMAND_FALLBACK_CAP, `got ${digest.length}`)
    assert.match(digest, /上次会话摘要（2026-12-19_bbbb0002）/u)
    assert.match(digest, /数据库迁移/u)
    assert.equal(state.digestMeta.fallback, 'recap')
    assert.ok(state.digestMeta.fallbackChars > 0)
  })

  await test('onDemand injects only query matching entries and enforces the multi-term rule', async () => {
    const cwd = join(root, 'ondemand-hit-workspace')
    const dir = await t.ensureRoot({ cwd, dir: '' }, t.resolveConfig({}))
    await writeFile(join(dir, 'MEMORY.md'), [
      '# 长期记忆',
      '',
      '> 由 dsh-memory 维护：x',
      '',
      '- 2026-12-01 10:00:00 [事实] 登录限流：登录接口使用滑动窗口限流',
      '- 2026-12-02 10:00:00 [事实] 登录样式：按钮颜色调整',
      '- 2026-12-03 10:00:00 [事实] 缓存：Redis 缓存过期时间调整',
      '- 2026-12-04 10:00:00 [偏好] ★ 核心偏好：始终用中文回答',
    ].join('\n'), 'utf8')
    await writeFile(join(dir, 'sessions', '2026-12-01_aaaa0001.md'), '# 会话记录\n\n## 第 1 轮 · 2026-12-01 10:00:00\n- 用户：登录限流怎么做的\n- 助手：用滑动窗口限流\n', 'utf8')
    const state = {
      cwd,
      dir,
      sessionId: 'session-ondemand-0003',
      startedAt: Date.now(),
      slug: t.sessionSlug('session-ondemand-0003'),
      agent: {
        session: {
          deriveMessages: () => [
            { role: 'user', source: { kind: 'user' }, content: [{ type: 'text', text: '登录限流怎么做的' }] },
          ],
        },
      },
    }
    const digest = await t.buildDigest(state, t.resolveConfig({ injectMode: 'onDemand', maxInjectChars: 8000, relevanceHalfLifeDays: 0 }))
    assert.match(digest, /登录接口使用滑动窗口限流/u)
    assert.doesNotMatch(digest, /登录样式：按钮颜色调整/u, 'single-term entry must be filtered when query has >=2 terms')
    assert.doesNotMatch(digest, /Redis 缓存过期/u)
    assert.match(digest, /相关历史记录/u)
    assert.equal((digest.match(/核心偏好/u) ?? []).length, 1, 'pinned entry appears once via the reserve')
    assert.ok(digest.length <= 8000)
  })

  await test('onDemand reflows unused quota and never exceeds maxInjectChars', async () => {
    const cwd = join(root, 'ondemand-budget-workspace')
    const dir = await t.ensureRoot({ cwd, dir: '' }, t.resolveConfig({}))
    const lines = ['# 长期记忆', '', '> 由 dsh-memory 维护：x', '']
    for (let i = 0; i < 12; i += 1) {
      lines.push(`- 2026-12-${String(i + 1).padStart(2, '0')} 10:00:00 [事实] 限流条目${i}：登录限流方案 ${'细节'.repeat(20)}`)
    }
    await writeFile(join(dir, 'MEMORY.md'), lines.join('\n'), 'utf8')
    const state = {
      cwd,
      dir,
      sessionId: 'session-ondemand-0004',
      startedAt: Date.now(),
      slug: t.sessionSlug('session-ondemand-0004'),
      agent: {
        session: {
          deriveMessages: () => [
            { role: 'user', source: { kind: 'user' }, content: [{ type: 'text', text: '登录限流方案' }] },
          ],
        },
      },
    }
    for (const budget of [1000, 3000, 8000]) {
      const digest = await t.buildDigest(state, t.resolveConfig({ injectMode: 'onDemand', maxInjectChars: budget, relevanceHalfLifeDays: 0 }))
      assert.ok(digest.length <= budget, `digest ${digest.length} exceeds ${budget}`)
    }
    const digest = await t.buildDigest(state, t.resolveConfig({ injectMode: 'onDemand', maxInjectChars: 3000, relevanceHalfLifeDays: 0 }))
    assert.equal((digest.match(/限流条目\d+/gu) ?? []).length, 12, 'unused history quota must reflow to matching MEMORY entries')
  })

  await test('onDemand refreshes on each human message even when injectRefresh is session', async () => {
    const cwd = join(root, 'ondemand-refresh-workspace')
    const dir = await t.ensureRoot({ cwd, dir: '' }, t.resolveConfig({}))
    await writeFile(join(dir, 'MEMORY.md'), [
      '# 长期记忆',
      '',
      '> 由 dsh-memory 维护：x',
      '',
      '- 2026-12-01 10:00:00 [事实] 登录限流：登录接口滑动窗口限流',
      '- 2026-12-02 10:00:00 [事实] 数据库迁移：连接池调小后通过',
    ].join('\n'), 'utf8')
    const listeners = new Map()
    let userText = '登录限流'
    let digestText = null
    const agent = {
      id: 'agent-ondemand-refresh',
      session: {
        id: 'session-ondemand-refresh-0001',
        header: { cwd, createdAt: Date.now() },
        deriveMessages: () => [{ role: 'user', source: { kind: 'user' }, content: [{ type: 'text', text: userText }] }],
      },
      ctx: {
        on: () => () => {},
        effect: (fn) => {
          fn()
          return () => {}
        },
        get: (name) =>
          name === 'systemPrompt'
            ? {
                context: (options) => {
                  digestText = options.text
                  return () => {}
                },
              }
            : undefined,
      },
    }
    const fakeCtx = {
      on: (event, listener) => {
        listeners.set(event, listener)
        return () => {}
      },
      get: () => undefined,
      agents: { roots: () => [agent], currentInitiator: () => undefined },
      tools: { register: () => () => {} },
    }
    const dispose = mod.apply(fakeCtx, t.resolveConfig({ injectMode: 'onDemand', injectRefresh: 'session' }))
    const waitFor = async (fn) => {
      for (let i = 0; i < 200; i += 1) {
        if (fn()) return true
        await new Promise((resolve) => setTimeout(resolve, 10))
      }
      return false
    }
    try {
      assert.ok(await waitFor(() => typeof digestText === 'function' && /登录限流/u.test(digestText())), 'initial digest should match the first query')
      userText = '数据库迁移'
      listeners.get('session/event')(agent.session, {
        type: 'user/message',
        data: { source: { kind: 'user' }, content: [{ type: 'text', text: userText }] },
      })
      assert.ok(await waitFor(() => /数据库迁移/u.test(digestText())), 'human message must refresh digest even with injectRefresh=session')
    } finally {
      dispose()
    }
  })
```

- [ ] **步骤 2：运行测试验证失败**

运行：`node test/selftest.mjs`

预期：`onDemand` 相关集成测试失败（`onDemand` 仍走旧 `relevance` 分支，注入块超 300 / 兜底缺失 / 断言不匹配）。

- [ ] **步骤 3：实现 `buildOnDemandDigest()`**

在 `index.js` 的 `planBudget()` 之后、`buildDigest()` 之前插入：

```js
/**
 * onDemand 模式：先搭 300 字符常驻小抄，再按本轮输入给各段打分，
 * 只装过门槛的内容；没命中时用最新摘要兜底（≤1000）。总长不超过 maxInjectChars。
 */
async function buildOnDemandDigest(state, config) {
  const { cwd, dir } = state
  const query = latestHumanText(state.agent?.session)
  const terms = queryTerms(query)
  const minHits = onDemandMinHits(config, terms)
  const frameCost = ondemandFrameHtml('').length
  const now = Date.now()
  const meta = {
    mode: 'onDemand',
    query: clip(collapse(query), 60),
    terms: terms.length,
    minHits,
    reserveChars: 0,
    hits: {},
    skipped: [],
    fallback: '',
    fallbackChars: 0,
  }
  const safeRead = (path) =>
    readIfExists(path).catch((error) => {
      warn(`读取工作区记忆失败：${error instanceof Error ? error.message : error}`)
      return ''
    })
  let rootDoc = ''
  let memoryDoc = ''
  let progressDoc = ''
  let todosDoc = ''
  let indexDoc = ''
  let sessionFiles = []
  let recap = null
  let archives = []
  try {
    ;[rootDoc, memoryDoc, progressDoc, todosDoc, indexDoc, sessionFiles, recap, archives] = await Promise.all([
      config.includeWorkspaceMemoryDoc ? safeRead(join(cwd, 'MEMORY.md')) : Promise.resolve(''),
      safeRead(join(dir, 'MEMORY.md')),
      safeRead(join(dir, 'PROGRESS.md')),
      safeRead(join(dir, TODOS_FILE)),
      safeRead(join(dir, INDEX_FILE)),
      listSessionFiles(join(dir, 'sessions')),
      latestRecap(state),
      config.archiveDirs.length > 0 ? listArchiveFiles(state, config) : Promise.resolve([]),
    ])
  } catch (error) {
    warn(`读取工作区记忆失败：${error instanceof Error ? error.message : error}`)
  }
  const archiveLines = []
  for (const item of archives.slice(0, config.archiveRecent)) {
    const text = await safeRead(item.path)
    const title = text.split(/\r?\n/u).map((line) => line.trim()).find((line) => line !== '') ?? ''
    archiveLines.push(`- ${dayStamp(new Date(item.mtime))} ${item.rel}：${clip(collapse(title.replace(/^#+\s*/u, '')), 100)}`)
  }
  const memoryEntries = splitMemoryEntries(stripScaffoldHeader(memoryDoc))
  const progressEntries = splitMemoryEntries(stripScaffoldHeader(progressDoc))
  const totalMemories = memoryEntries.length + progressEntries.length + sessionFiles.length
  const todoLine = formatOnDemandTodoLine(todosDoc, { now, maxAgeDays: config.todoMaxAgeDays })
  const hasAnyMemory =
    docBody(rootDoc) !== '' ||
    docBody(memoryDoc) !== '' ||
    docBody(progressDoc) !== '' ||
    docBody(todosDoc) !== '' ||
    docBody(indexDoc) !== '' ||
    sessionFiles.length > 0 ||
    recap !== null ||
    archiveLines.length > 0
  if (!hasAnyMemory) {
    meta.skipped = ['rootMemory', 'memory', 'progress', 'recap', 'index', 'archives', 'history']
    return {
      text: ondemandFrameHtml('本工作区暂无历史记忆（dsh-memory 已启用，本轮起自动记录每一轮关键信息）。'),
      meta,
    }
  }
  const reserve = buildOnDemandReserve({
    memoryEntries,
    progressEntries,
    pinnedTitles: config.pinnedTitles,
    todoLine,
    totalMemories,
    noMatchHint: false,
  })
  const reserveNoMatch = buildOnDemandReserve({
    memoryEntries,
    progressEntries,
    pinnedTitles: config.pinnedTitles,
    todoLine,
    totalMemories,
    noMatchHint: true,
  })
  meta.reserveChars = reserve.text.length
  const fixedDefs = [
    {
      key: 'rootMemory',
      heading: '工作区根目录 MEMORY.md（既有约定）',
      run: (room) => pickOnDemandSections(stripScaffoldHeader(rootDoc), query, { minHits, charLimit: room }),
    },
    {
      key: 'memory',
      heading: `长期记忆（${config.dirName}/MEMORY.md）`,
      run: (room) =>
        pickOnDemandEntries(stripScaffoldHeader(memoryDoc), query, {
          minHits,
          charLimit: room,
          pinnedTitles: config.pinnedTitles,
        }),
    },
    {
      key: 'progress',
      heading: `任务进度（${config.dirName}/PROGRESS.md）`,
      run: (room) =>
        pickOnDemandEntries(stripScaffoldHeader(progressDoc), query, {
          minHits,
          charLimit: room,
          pinnedTitles: config.pinnedTitles,
        }),
    },
    {
      key: 'recap',
      heading: recap === null ? '' : `上次会话摘要（${recap.name}）`,
      run: (room) => {
        if (recap === null || room <= 0) return { text: '', total: 0, shown: 0, nextScore: 0 }
        const body = docBody(recap.text)
        if (body === '' || scoreTerms(body, terms) < minHits) return { text: '', total: 0, shown: 0, nextScore: 0 }
        const clipped = clipDoc(body, room)
        return { text: clipped, total: 1, shown: clipped === '' ? 0 : 1, nextScore: 0 }
      },
    },
    {
      key: 'index',
      heading: '会话索引（命中会话；细节用 memory_search 检索）',
      run: (room) => pickOnDemandLines(docBody(indexDoc), query, { minHits, charLimit: room, unit: '个会话' }),
    },
    {
      key: 'archives',
      heading: `最近归档（${config.archiveDirs.join('、')}；细节用 memory_search 或读文件）`,
      run: (room) => pickOnDemandLines(archiveLines.join('\n'), query, { minHits, charLimit: room, unit: '条归档' }),
    },
  ]
  const active = []
  for (const def of fixedDefs) {
    if (def.heading === '') continue
    const probe = def.run(1_000_000)
    if (probe.total > 0) {
      active.push({ ...def, headingPrefix: `## ${escapeMemoryTags(def.heading)}`, probe })
    } else {
      meta.skipped.push(def.key)
    }
  }
  const matchBudget = Math.max(0, config.maxInjectChars - frameCost - reserve.text.length - 2)
  const plan = planBudget(matchBudget, config.historyReserveRatio)
  const limitOf = new Map(plan.sections.map((section) => [section.key, section.limit]))
  const caps = new Map(active.map((item) => [item.key, limitOf.get(item.key) ?? 0]))
  const latestRes = new Map(active.map((item) => [item.key, item.probe]))
  const buildFixed = () => {
    const blocks = []
    let used = 0
    for (const item of active) {
      const cap = caps.get(item.key) ?? 0
      const gap = blocks.length === 0 ? 0 : 2
      const room = Math.max(0, cap - gap - item.headingPrefix.length - 1)
      const res = room > 0 ? item.run(room) : { text: '', total: item.probe.total, shown: 0, nextScore: item.probe.nextScore }
      latestRes.set(item.key, res)
      if (res.text === '') continue
      const block = `${item.headingPrefix}\n${res.text}`
      blocks.push(block)
      used += gap + block.length
    }
    return { text: blocks.join('\n\n'), used }
  }
  let fixed = buildFixed()
  let fixedText = fixed.text
  let historyGroups = []
  let historyText = ''
  let historyMarker = false
  const historyMarkerText = '…（更多历史记录已省略，可用 memory_search 检索）'
  const warnState = { warned: false }
  try {
    if (terms.length > 0) {
      const picked = await historyCandidates(state, config, query)
      if (picked.mode !== 'anchor') {
        const historyBudget = Math.max(0, matchBudget - fixedText.length - (fixedText === '' ? 0 : 2))
        if (historyBudget >= MIN_SECTION_CHARS) {
          const selected = selectHistoryBlocks(picked.candidates, {
            limit: historyBudget,
            heading: RELATED_HEADING,
            marker: historyMarkerText,
            sessionTextLimit: config.sessionTextLimit,
            minScore: minHits,
            keepRecent: 0,
          })
          historyGroups = selected.groups
          historyMarker = selected.includeMarker
          historyText = renderHistorySection(historyGroups, RELATED_HEADING, '', warnState)
        }
      }
    }
  } catch (error) {
    warn(`挑选历史轮次失败：${error instanceof Error ? error.message : error}`)
    historyGroups = []
    historyText = ''
    historyMarker = false
  }
  const renderHistoryPart = () =>
    historyText === '' ? '' : historyMarker ? `${historyText}\n\n${historyMarkerText}` : historyText
  let historyPart = renderHistoryPart()
  let used = fixedText.length + historyPart.length + (fixedText !== '' && historyPart !== '' ? 2 : 0)
  let leftover = Math.max(0, matchBudget - used)
  while (leftover >= MIN_SECTION_CHARS) {
    const candidates = active
      .filter((item) => {
        const res = latestRes.get(item.key)
        return res !== undefined && res.total > res.shown
      })
      .sort((a, b) => {
        const sa = latestRes.get(a.key)?.nextScore ?? 0
        const sb = latestRes.get(b.key)?.nextScore ?? 0
        return sb - sa || active.indexOf(a) - active.indexOf(b)
      })
    if (candidates.length === 0) break
    let accepted = false
    for (const item of candidates) {
      const before = new Map(caps)
      caps.set(item.key, (caps.get(item.key) ?? 0) + leftover)
      const nextFixed = buildFixed()
      const nextUsed =
        nextFixed.text.length + historyPart.length + (nextFixed.text !== '' && historyPart !== '' ? 2 : 0)
      if (nextUsed <= matchBudget && nextFixed.text.length > fixedText.length) {
        fixedText = nextFixed.text
        leftover = Math.max(0, matchBudget - nextUsed)
        accepted = true
        break
      }
      for (const [key, value] of before) caps.set(key, value)
      buildFixed()
    }
    if (!accepted) break
  }
  let matchedText = [fixedText, historyPart].filter((text) => text !== '').join('\n\n')
  if (matchedText === '') {
    const fallback = buildOnDemandNoMatch({
      reserveText: reserveNoMatch.text,
      recapName: recap?.name ?? '',
      recapBody: recap === null ? '' : docBody(recap.text),
    })
    meta.reserveChars = reserveNoMatch.text.length
    meta.fallback = fallback.fallback
    meta.fallbackChars = fallback.fallbackChars
    for (const item of active) meta.skipped.push(item.key)
    meta.skipped.push('history')
    meta.skipped = [...new Set(meta.skipped)]
    return { text: ondemandFrameHtml(fallback.body), meta }
  }
  for (const item of active) {
    const res = latestRes.get(item.key)
    if (res !== undefined && res.shown > 0) meta.hits[item.key] = res.shown
    else meta.skipped.push(item.key)
  }
  if (historyGroups.length > 0) {
    meta.hits.history = historyGroups.reduce((sum, group) => sum + group.blocks.length, 0)
  } else {
    meta.skipped.push('history')
  }
  meta.skipped = [...new Set(meta.skipped)]
  let text = ondemandFrameHtml(`${reserve.text}\n\n${matchedText}`)
  while (text.length > config.maxInjectChars && historyGroups.length > 0) {
    historyGroups = historyGroups.slice(0, -1)
    const nextHistory = historyGroups.length > 0 ? renderHistorySection(historyGroups, RELATED_HEADING, '', warnState) : ''
    historyPart = nextHistory === '' ? '' : historyMarker ? `${nextHistory}\n\n${historyMarkerText}` : nextHistory
    matchedText = [fixedText, historyPart].filter((value) => value !== '').join('\n\n')
    text = ondemandFrameHtml(`${reserve.text}\n\n${matchedText}`)
  }
  return { text, meta }
}
```

- [ ] **步骤 4：接入 `buildDigest()`、state 与刷新时机**

在 `buildDigest()` 开头（`const { cwd, dir } = state` 之前）加入：

```js
  if (config.injectMode === 'onDemand') {
    const result = await buildOnDemandDigest(state, config)
    state.digestMeta = result.meta
    return result.text
  }
  state.digestMeta = null
```

在 `install()` 的 `state` 对象中、`digest: '',` 后面加入：

```js
        digestMeta: null,
```

在 `onSessionEvent()` 的 `turn/start` 分支把：

```js
        if (config.injectRefresh !== 'session') void refreshDigest(state)
```

替换为：

```js
        if (config.injectMode === 'onDemand' || config.injectRefresh !== 'session') void refreshDigest(state)
```

把 `onSessionEvent()` 的真人消息刷新块：

```js
      if (
        config.injectRefresh !== 'session' &&
        config.injectMode === 'relevance' &&
        event.type === 'user/message' &&
        event.data?.source?.kind === 'user'
      ) {
        void refreshDigest(state)
      }
```

替换为：

```js
      const refreshOnHumanMessage =
        config.injectMode === 'onDemand' ||
        (config.injectRefresh !== 'session' && config.injectMode === 'relevance')
      if (
        refreshOnHumanMessage &&
        event.type === 'user/message' &&
        event.data?.source?.kind === 'user'
      ) {
        void refreshDigest(state)
      }
```

- [ ] **步骤 5：补 `__test` 导出**

在 `__test` 对象中加入：

```js
  buildOnDemandDigest,
```

- [ ] **步骤 6：运行测试验证通过**

运行：`node test/selftest.mjs`

预期：5 个新增 onDemand 集成测试全部 PASS；`relevance` / `recent` 原有测试无新增失败。

- [ ] **步骤 7：Commit**

```bash
git add index.js test/selftest.mjs
git commit -m "feat(memory): onDemand 按需注入编排、预算回流与刷新时机"
```

---

### 任务 5：`memory_status` 的 `injectSummary` 诊断

**文件：**
- 修改：`index.js`（新增 `formatOnDemandSummary()`；`memory_status` 的 `output.schema`、`render`、`execute`；`__test` 导出）
- 测试：`test/selftest.mjs`（任务 4 的测试之后；另修改 `memory_status output schema...` 测试约 6558 行）

- [ ] **步骤 1：编写失败的测试**

在 `test/selftest.mjs` 中新增两个测试：

```js
  await test('formatOnDemandSummary formats hits, skips and recap fallback', () => {
    const hit = t.formatOnDemandSummary({
      mode: 'onDemand',
      reserveChars: 280,
      hits: { memory: 2, history: 3 },
      skipped: ['progress', 'index'],
      fallback: '',
      fallbackChars: 0,
    })
    assert.match(hit, /^按需注入：常驻 280 字符；命中：长期记忆 2 条、历史 3 轮；跳过：进度、索引/u)
    const fallback = t.formatOnDemandSummary({
      mode: 'onDemand',
      reserveChars: 120,
      hits: {},
      skipped: ['memory'],
      fallback: 'recap',
      fallbackChars: 300,
    })
    assert.match(fallback, /未命中，兜底：上次会话摘要（300 字符）/u)
    assert.equal(t.formatOnDemandSummary(null), '')
    assert.equal(t.formatOnDemandSummary({ mode: 'relevance' }), '')
  })

  await test('memory_status expose the onDemand injectSummary in schema, execute and render', async () => {
    const cwd = join(root, 'ondemand-status-workspace')
    const tools = new Map()
    const fakeCtx = {
      on: () => () => {},
      get: () => undefined,
      agents: { roots: () => [], currentInitiator: () => undefined },
      tools: {
        register: (definition) => {
          tools.set(definition.name, definition)
          return () => {}
        },
      },
    }
    const agent = {
      id: 'agent-ondemand-status',
      session: {
        id: 'session-ondemand-status-0001',
        header: { cwd, createdAt: Date.now() },
        deriveMessages: () => [
          { role: 'user', source: { kind: 'user' }, content: [{ type: 'text', text: '登录限流' }] },
        ],
      },
      ctx: {
        on: () => () => {},
        effect: (fn) => {
          fn()
          return () => {}
        },
        get: () => undefined,
      },
    }
    const dispose = mod.apply(fakeCtx, t.resolveConfig({ injectMode: 'onDemand' }))
    try {
      let status
      for (let i = 0; i < 200; i += 1) {
        try {
          status = await tools.get('memory_status').execute({}, { agent })
          if (status.dir !== '') break
        } catch {
          /* wait for install */
        }
        await new Promise((resolve) => setTimeout(resolve, 25))
      }
      assert.ok(status, 'memory_status must return a status object')
      assert.equal(status.injectMode, 'onDemand')
      assert.match(status.injectSummary, /^按需注入：常驻 \d+ 字符；/u)
      const schema = tools.get('memory_status').output.schema
      assert.ok('injectSummary' in schema.properties, 'injectSummary must be declared')
      assert.ok(schema.required.includes('injectSummary'), 'injectSummary must be required')
      assert.deepEqual(schema.properties.injectSummary, { type: 'string' })
      const rendered = tools
        .get('memory_status')
        .output.render({}, status)
        .map((part) => part.text)
        .join('\n')
      assert.match(rendered, /按需注入：常驻/u, 'render must show the onDemand summary above the injection')
    } finally {
      dispose()
    }
  })
```

同时修改既有 `memory_status output schema declares the health fields without union or null types` 测试中的 `newFields`：

```js
      const newFields = ['memoryChars', 'progressChars', 'rootMemoryChars', 'lastUpdateDays', 'warnings', 'injectSummary']
```

- [ ] **步骤 2：运行测试验证失败**

运行：`node test/selftest.mjs`

预期：`FAIL formatOnDemandSummary...`（`t.formatOnDemandSummary is not a function`）以及 schema 断言失败（`injectSummary` 未声明）。

- [ ] **步骤 3：实现 `formatOnDemandSummary()`**

在 `index.js` 的 `buildOnDemandNoMatch()` 之后插入：

```js
/** memory_status 的 onDemand 诊断摘要（其他模式返回空串）。 */
function formatOnDemandSummary(meta) {
  if (meta === null || meta === undefined || meta.mode !== 'onDemand') return ''
  const labels = {
    rootMemory: '根 MEMORY',
    memory: '长期记忆',
    progress: '进度',
    recap: '摘要',
    index: '索引',
    archives: '归档',
    history: '历史',
  }
  const hits = meta.hits && typeof meta.hits === 'object' ? meta.hits : {}
  const hitParts = Object.entries(hits)
    .filter(([, count]) => Number(count) > 0)
    .map(([key, count]) => `${labels[key] ?? key} ${count} ${key === 'history' ? '轮' : '条'}`)
  const fallbackText =
    meta.fallback === 'recap'
      ? `未命中，兜底：上次会话摘要（${meta.fallbackChars ?? 0} 字符）`
      : '未命中'
  const hitText = hitParts.length > 0 ? `命中：${hitParts.join('、')}` : fallbackText
  const skipped = Array.isArray(meta.skipped)
    ? [...new Set(meta.skipped)].map((key) => labels[key] ?? key)
    : []
  const skippedText = skipped.length > 0 ? `；跳过：${skipped.join('、')}` : ''
  return `按需注入：常驻 ${meta.reserveChars ?? 0} 字符；${hitText}${skippedText}`
}
```

- [ ] **步骤 4：把 `injectSummary` 接入 `memory_status`**

在 `memory_status` 的 `output.schema.required` 数组中加入 `'injectSummary'`（放在 `'query'` 之后）：

```js
          'injectMode',
          'query',
          'injectSummary',
          'origin',
```

在 `properties` 中 `query: { type: 'string' },` 之后加入：

```js
          injectSummary: { type: 'string' },
```

在 `execute()` 返回对象中 `query: ...,` 之后加入：

```js
        injectSummary: formatOnDemandSummary(state.digestMeta),
```

在 `render` 中，把原来的：

```js
          '—— 注入内容 ——',
          value.digest,
        ]
```

替换为：

```js
        ]
        if (value.injectSummary !== '') lines.push(value.injectSummary)
        lines.push('—— 注入内容 ——', value.digest)
```

- [ ] **步骤 5：补 `__test` 导出**

在 `__test` 对象中加入：

```js
  formatOnDemandSummary,
```

- [ ] **步骤 6：运行测试验证通过**

运行：`node test/selftest.mjs`

预期：`PASS formatOnDemandSummary...`、`PASS memory_status expose the onDemand injectSummary...`，既有 `T4a memory_status reports session ownership` 与 schema 测试继续通过。

- [ ] **步骤 7：Commit**

```bash
git add index.js test/selftest.mjs
git commit -m "feat(memory): memory_status 输出 onDemand 注入诊断摘要"
```

---

### 任务 6：文档、版本号与最终验证

**文件：**
- 修改：`package.json`、`CHANGELOG.md`、`README.md`、`docs/CONFIG.md`、`docs/ARCHITECTURE.md`、`cordis.patch.yml`

- [ ] **步骤 1：升级版本号与更新日志**

把 `package.json` 的 `"version"` 从 `1.3.4` 改为 `1.4.0`。

在 `CHANGELOG.md` 的 `## [Unreleased]` 之后插入：

```markdown
## [1.4.0] - 2026-12-20

新增按需注入模式（`injectMode: 'onDemand'`）：每轮用本轮用户输入做纯本地关键词匹配，只注入命中的记忆；常驻小抄（提示行 + 待办一行 + 钉住条目）无命中时整块 ≤300 字符；无命中但有最新会话摘要时整块 ≤1000 字符。`relevance` / `recent` 默认行为不变。

### 新增
- **`injectMode: 'onDemand'`**：新增按需注入模式，`buildDigest()` 分流到 `buildOnDemandDigest()`。常驻小抄整块上限 `ONDEMAND_NO_MATCH_CAP = 300` 字符，无命中摘要兜底上限 `ONDEMAND_FALLBACK_CAP = 1000` 字符；防御性防误召回规则：查询拆出 ≥2 个不同词时至少命中 2 个不同词才允许入选，只有 1 个词时命中 1 个即可（`relevanceMinScore` 作为下限）。`onDemand` 下强制每轮重建（忽略 `injectRefresh`），不启用 `relevanceKeepRecent` / `relevanceAnchorTurns`。
- **按需挑选器**：`pickOnDemandEntries()`（条目，复用 `pickEntries()` 的装箱/裁剪/Omit 标记）、`pickOnDemandLines()`（索引/归档逐行）、`pickOnDemandSections()`（根 `MEMORY.md` 按 `##` 小节、只留命中行）、`formatOnDemandTodoLine()`（待办一行摘要）、`buildOnDemandReserve()`（常驻小抄）、`buildOnDemandNoMatch()`（兜底摘要装配）。
- **预算回流**：匹配预算沿用 `planBudget()` 配额与 `historyReserveRatio` 保底；历史轮次没用完的额度按各段下一候选分数回流给被初始上限挡住的固定段，总长硬收敛到 `maxInjectChars`。
- **`memory_status` 诊断**：新增只读字段 `injectSummary`（非 `onDemand` 模式为空串），在 `—— 注入内容 ——` 上一行显示常驻字符数、命中段、跳过段与是否走了摘要兜底。
- 自检新增配置/门槛/挑选器/常驻块/兜底/预算回流/刷新时机/状态诊断用例；`relevance` 与 `recent` 的既有断言保持通过。
```

- [ ] **步骤 2：更新 `cordis.patch.yml` 注释**

把：

```yaml
        # 注入方式：relevance=按本轮问题本地关键词打分挑选历史块；recent=固定取最近会话。
        injectMode: relevance
```

替换为：

```yaml
        # 注入方式：relevance=按本轮输入挑历史块（默认）；recent=固定取最近会话；onDemand=全量按需检索。
        injectMode: relevance
```

- [ ] **步骤 3：更新 `README.md`**

在功能表（约 25-36 行）末尾加入一行：

```markdown
| 按需注入 | 自动，`injectMode: onDemand` | 常驻小抄（提示 + 待办一行 + 钉住条目）≤300 字符；其余按本轮输入检索后注入；没命中用最新摘要兜底（≤1000 字符） |
```

在「配置」示例的 `injectMode` 行注释改为：

```yaml
    injectMode: relevance      # relevance=按相关度挑历史（默认）；recent=固定最近会话；onDemand=全量按需检索
```

把「### 注入方式：recent 与 relevance」小节标题改为：

```markdown
### 注入方式：recent、relevance 与 onDemand
```

并在该节表格中追加一行：

```markdown
| `onDemand` | 按本轮用户输入给所有记忆源打分，过门槛才注入；常驻小抄 ≤300，无命中时有最新摘要则兜底（整块 ≤1000） | 想大幅压缩默认注入、只在需要时带上下文 |
```

在该节末尾（`relevance` 与 `recent` 共用 `maxInjectChars` 那段之后）补一句：

```markdown
`onDemand` 下强制每轮重建（忽略 `injectRefresh`），不启用 `relevanceKeepRecent` / `relevanceAnchorTurns`；查询拆出 ≥2 个词时至少命中 2 个不同词才入选（防误召回），`relevanceMinScore` 作为下限。
```

在 `memory_status` 工具表描述中补上 `injectSummary`（在该行文字里加一句“`onDemand` 下额外报告 `injectSummary` 诊断摘要”）。

- [ ] **步骤 4：更新 `docs/CONFIG.md`**

把 `injectMode` 行改为：

```markdown
| `injectMode` | string | `relevance` | `relevance` \| `recent` \| `onDemand` | 注入策略：`relevance` 按本轮问题给历史段打分、固定段照常注入；`recent` 固定取最近会话；`onDemand` 全量按需检索（常驻小抄 + 命中才注入，见下方「onDemand 模式」）。 |
```

在「## 典型组合」之前插入新小节：

```markdown
## onDemand 模式

- **常驻小抄**：每轮必带，由一句记忆提示、待办一行摘要、钉住条目（`★` 标题 / `[偏好]` / `pinnedTitles`）组成；无命中且无摘要兜底时整块 `<dsh_memory>` ≤ 300 字符（常量 `ONDEMAND_NO_MATCH_CAP`，不可配）。
- **兜底摘要**：本轮所有匹配段都为空且存在最新一份 `recaps/` 摘要时，注入该摘要；整块 ≤ 1000 字符（常量 `ONDEMAND_FALLBACK_CAP`）。有任意匹配段时不额外塞兜底摘要；摘要自己过门槛时作为普通匹配段出现一次。
- **门槛**：所有来源按原始命中词数判断；`effectiveMinHits = max(relevanceMinScore, terms.length >= 2 ? 2 : 1)`。查询拆出 ≥2 个不同词时至少命中 2 个不同词才入选，只有 1 个词时命中 1 个即可。时间衰减 `relevanceHalfLifeDays` 与派发简报降权只影响排序。
- **挑选粒度**：`MEMORY.md`/`PROGRESS.md` 按条目（排除已在常驻小抄里的钉住条目）；根 `MEMORY.md` 按 `##` 小节并只留命中行；`index.md`/归档逐行；历史轮次复用 `historyCandidates()` + `selectHistoryBlocks()` 但 `keepRecent: 0` 且不走 `anchor` 分支。
- **预算**：匹配预算 = `maxInjectChars` 减去边框与常驻小抄；固定段初始上限由 `planBudget(matchBudget, historyReserveRatio)` 缩放；固定段没用完的额度给历史段，历史段没用完的额度按下一候选分数回流给被初始上限挡住的固定段；总长严格 ≤ `maxInjectChars`。
- **固定口径**：`onDemand` 强制每轮重建（`injectRefresh` 不生效）；不启用 `relevanceKeepRecent` / `relevanceAnchorTurns`；不新增打分参数；`memory_status` 的 `injectSummary` 报告常驻字符数、命中段、跳过段与是否走摘要兜底。

```yaml
- id: dsh-memory
  name: dsh-memory
  config:
    injectMode: onDemand
    maxInjectChars: 4000
```
```

- [ ] **步骤 5：更新 `docs/ARCHITECTURE.md`**

在 §5.3 之后新增小节：

```markdown
### 5.4 `onDemand`：按本轮输入全量按需检索

- **分支**：`buildDigest()` 开头遇到 `config.injectMode === 'onDemand'` 时调用 `buildOnDemandDigest(state, config)`；`buildDigest()` 仍返回字符串，并把 `{ mode, query, terms, minHits, reserveChars, hits, skipped, fallback, fallbackChars }` 写入 `state.digestMeta`；其他模式把 `state.digestMeta` 清空。`relevance` / `recent` 代码路径不动。
- **刷新**：`turn/start` 与真人 `user/message` 在 `onDemand` 下无条件 `refreshDigest(state)`（忽略 `injectRefresh`）；查询词只用 `latestHumanText()` 拿到的本轮最新一条真人输入。
- **门槛**：`queryTerms(query)` 拆词；`effectiveMinHits = max(relevanceMinScore, terms.length >= 2 ? 2 : 1)`；所有来源按 `scoreTerms()` 的原始命中词数判定，时间衰减与 `templateWeight()` 只影响排序。
- **常驻小抄**：`buildOnDemandReserve()` 生成提示行 + 待办一行（`formatOnDemandTodoLine()`）+ 钉住条目（`entryIsPinned()`，排除匹配段重复）；无命中且无摘要兜底时整块 ≤ `ONDEMAND_NO_MATCH_CAP`（300）。`buildOnDemandNoMatch()` 在没有任何匹配段时尝试带上最新 `recaps/` 摘要，整块 ≤ `ONDEMAND_FALLBACK_CAP`（1000）。
- **段挑选**：`MEMORY.md`/`PROGRESS.md` 走 `pickOnDemandEntries()`（先按原始命中词数过滤、排除钉住、长度归一排序，再复用 `pickEntries()` 的装箱/裁剪/omit 逻辑）；根 `MEMORY.md` 走 `pickOnDemandSections()`（`##` 小节、只留命中行）；`index.md` 与归档走 `pickOnDemandLines()`；历史轮次走 `historyCandidates()`，仅接受 `related` 分支并 `selectHistoryBlocks({ minScore: effectiveMinHits, keepRecent: 0 })`；`TODOS.md` 只出常驻一行。
- **预算与回流**：`matchBudget = maxInjectChars - 边框 - 常驻小抄 - 分隔符`；用 `planBudget(matchBudget, historyReserveRatio)` 得固定段初始上限；固定段先用各自上限装，历史段拿剩余额度；历史段没用完的额度再按各段下一候选分数从高到低回流给仍被初始上限挡住的固定段；最终装配超 `maxInjectChars` 时按会话组从尾丢弃，不从条目中间切。
- **诊断**：`memory_status` 的 `injectSummary` 由 `formatOnDemandSummary(state.digestMeta)` 生成，非 `onDemand` 模式为空串；字段同时加入 `output.schema.properties` 与 `required`。
```

在文件表（约 174-197 行）追加一行：

```markdown
| `ondemandFrameHtml()` / `requiredHitsFor()` / `onDemandMinHits()` / `pickOnDemandEntries()` / `pickOnDemandLines()` / `pickOnDemandSections()` / `formatOnDemandTodoLine()` / `buildOnDemandReserve()` / `buildOnDemandNoMatch()` / `buildOnDemandDigest()` / `formatOnDemandSummary()` | `onDemand` 模式的常量、命中门槛、各来源按需挑选、常驻小抄、无命中摘要兜底、总编排与 `memory_status` 诊断 |
```

- [ ] **步骤 6：运行全量检查**

运行：`npm run check`

预期：`check:syntax`、`check:secrets`、`test/selftest.mjs` 全部通过（退出码 0）。

- [ ] **步骤 7：Commit**

```bash
git add package.json CHANGELOG.md README.md docs/CONFIG.md docs/ARCHITECTURE.md cordis.patch.yml
git commit -m "docs(memory): 发布 onDemand 按需注入 1.4.0"
```

---

## 自检记录

- 规格覆盖：第 1–5 节（配置/常驻块/各段挑选）→ 任务 1–3；第 6–9 节（预算回流/边界/兜底）→ 任务 3–4；第 10 节（`memory_status` 诊断）→ 任务 5；第 11 节（测试与验收）→ 任务 1–6；第 8 节（配置兼容）→ 任务 1、6。
- 类型一致性：`pickOnDemand*` 统一返回 `{ text, total, shown, nextScore }`；`buildOnDemandReserve` 返回 `{ text, omitted, used }`；`buildOnDemandNoMatch` 返回 `{ body, fallback, fallbackChars }`；`buildOnDemandDigest` 返回 `{ text, meta }`。
- 占位符扫描：无“待定 / TODO / 后续实现 / 类似任务 N”。
