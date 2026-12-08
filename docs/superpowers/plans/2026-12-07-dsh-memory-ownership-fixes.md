# dsh-memory 审查修复计划（归属语义 · 写入安全 · 性能 · 文档/测试补齐）

> **面向 AI 代理的工作者：** 必需子技能：使用 superpowers:subagent-driven-development 逐任务实现此计划。步骤使用复选框（`- [ ]`）语法来跟踪进度。

**目标：** 修掉两路独立审查在 PR #1（`fix/record-ownership`）上确认的 4 个 P1 与一批 P2：子代理日志不再进入索引、同一会话只留一行、记忆文件迁移不再吞并发写入、索引重建不再每次装载全量重扫。

**架构：** 核心是把 `reconcileSessionIndex()` 从"扫文件 + 逐条命中就 continue"重写成两阶段合并（先扫出 `slug → {id, start, isSubagent}`，再按 `会话 id` 单一主键归并所有既有行），并给会话日志加一行人类可读的归属标记；写入侧引入通用的按路径写锁 + 原子写；触发侧加"是否需要重建"的判据。

**技术栈：** Node ≥20 ESM、`node:fs/promises`、`node:assert/strict`、离线自检 `node test/selftest.mjs`。

**规格来源（本计划的权威）：** 两份独立审查报告 —`review-spec` 与 `review-quality`，结论落在 PR #1 的审查轮里。计划只负责把它们翻译成任务；两份报告与计划冲突时以报告为准（它们来自真实数据实测）。

---

## 全局约束

1. **不得回退已验证正确的设计**：`resolveSessionOrigin()` 的"拿不到标记一律 root"失败方向、`withIndexLock` 按路径排队、按会话开始时间排序、`parseIndexEntries` 惰性正则——这四处已被独立验证，改动只允许在其之上叠加。
2. **任何"重写文件"必须是原子的**：先写 `*.tmp` 再 `rename`；任何"读-改-写"必须持有该路径的写锁。
3. **失败方向仍偏向"多记"**：判定不出归属时按 root；清理子代理行时只删有明确 `- 归属：subagent` 证据的行，不许按"看起来像简报"猜。
4. **不许放宽任何既有断言**。既有测试若要改，只能因为行为被本计划显式改变，且必须在报告里逐条说明。
5. **不许新增占位符**：所有测试代码、断言与预期值必须可直接运行。
6. 每次提交前跑 `node test/selftest.mjs` 与 `npm run check`，必须 EXIT=0。
7. 提交信息用 UTF-8 文件 + `git commit -F`（PowerShell 直接 `-m` 会把中文弄成乱码）；**bash 在本机不可用**，一律用 `pwsh`；PowerShell 5.1 不支持 `&&`。

---

## 文件结构

| 文件 | 职责 | 本计划动作 |
| --- | --- | --- |
| `index.js` | 插件全部运行时逻辑（约 1,993 行） | 重写 `reconcileSessionIndex` 的合并算法、新增归属标记、新增写锁/原子写、加重建判据、删死代码 |
| `test/selftest.mjs` | 离线自检（41 条） | 新增约 10 条、强化 4 条既有断言 |
| `docs/CONFIG.md` | 配置权威说明 | 修正三处与实现矛盾的描述 |
| `docs/ARCHITECTURE.md` | 设计说明 | 补充归属标记与合并算法 |
| `README.md` | 用户文档 | 说明 `index.md` 为整份重建、`README.md` 由插件生成 |
| `CHANGELOG.md` | 变更日志 | 补 `[Unreleased]` |

---

### 任务 1：`reconcileSessionIndex` 重写——归属过滤 + 别名行合并 + 历史清理

**问题（来自两份审查，已实测复现）**
- P1-A：子代理日志会被重建路径扫进 `index.md`，所以"子代理不拥有工作区产物"只在直写路径成立。
- P1-B：老格式（无完整 id）行与同 session id 但 slug 不同的新行永不合并，同一会话永久留两行。实证：`index.md` 里 `- 2026-11-08 6de9bb05：…` 与 `- 2026-11-08 36c2af6a77 session-55d1d06f-…：完成p2` 属于同一会话，跑 `reconcileSessionIndex` 后仍是 2 行且逐字节幂等（"幂等地保持错误"）。

**文件**
- 修改：`index.js` — `sessionHeader()`（约 L1265）、`install()` 的 state（约 L1465）、`reconcileSessionIndex()`（约 L577-660）、常量区（约 L33-36）
- 测试：`test/selftest.mjs`

**要求的实现**

1. 常量区新增：
```javascript
/** 会话日志里的归属标记：只有明确带这行才判定为子代理，绝不靠内容猜测。 */
const SUBAGENT_MARKER = '- 归属：subagent'
```

2. `sessionHeader(state)` 在 `- 开始：…` 之后、`- 说明：…` 之前插入（仅子代理会话）：
```javascript
  if (state.isRoot === false) {
    lines.push(SUBAGENT_MARKER)
    if (state.parentSession !== '') lines.push(`- 父会话：${state.parentSession}`)
  }
```

3. `install()` 的 state 字面量新增 `parentSession`（放在 `delegationDepth` 之后）：
```javascript
        parentSession: str(session?.parentSession, str(session?.header?.parentSession, '')),
```

4. `reconcileSessionIndex(dir)` 整体重写为**两阶段合并**（删掉现有的 `byId ?? bySlug` + `continue` 逻辑）：

```javascript
/**
 * 索引重建：以**完整会话 id** 为唯一主键，把 sessions/ 里所有日志合并进 index.md。
 *
 * 两阶段：①先扫全部日志，得到 slug → {id, start, isSubagent, firstUser}；
 * ②再按 id 归并既有行（老格式无 id 的行用 slug 反查 id 补齐），最后按开始时间升序渲染。
 *
 * 三个已知坑（都被真实数据踩过）：
 *  - 子代理日志也曾被扫进索引 → 有 SUBAGENT_MARKER 的文件跳过，并清掉它已在索引里的行；
 *  - 插件换过 slug 算法，同一会话会有两份不同 slug 的日志 → 只按 id 归并，slug 只作别名；
 *  - 老格式行没有 id → 用 slug→id 映射就地补齐，而不是留在文件里当第二行。
 */
async function reconcileSessionIndex(dir) {
  const indexPath = join(dir, INDEX_FILE)
  return withIndexLock(indexPath, async () => {
    const previousText = await readIfExists(indexPath)
    const files = (await listSessionFiles(join(dir, 'sessions')))
      .slice()
      .sort((a, b) => a.name.localeCompare(b.name))

    // 阶段一：扫日志，建立 slug/id/开始时间/归属 的映射
    const scanned = []
    const slugToId = new Map()
    const startedAt = new Map()
    const subagentKeys = new Set()
    for (const file of files) {
      const text = await readIfExists(file.path).catch(() => '')
      if (text.trim() === '') continue
      const id = sessionIdOf(text)
      const slug = file.name.replace(/^\d{4}-\d{2}-\d{2}_/u, '').replace(/\.md$/u, '')
      const isSubagent = text.includes(SUBAGENT_MARKER)
      scanned.push({ id, slug, isSubagent, firstUser: firstUserLine(text), date: file.name.slice(0, 10) })
      if (id !== '') {
        slugToId.set(slug, id)
        if (!subagentKeys.has(`id:${id}`)) startedAt.set(`id:${id}`, sessionStartOf(text))
      }
      if (isSubagent) {
        subagentKeys.add(`id:${id}`)
        subagentKeys.add(`slug:${slug}`)
      }
    }

    // 阶段二：把既有行按 id 归并（无 id 的用 slug 反查）
    const merged = new Map()
    for (const entry of parseIndexEntries(previousText)) {
      const resolvedId = entry.id !== '' ? entry.id : (slugToId.get(entry.slug) ?? '')
      if (resolvedId !== '' && subagentKeys.has(`id:${resolvedId}`)) continue
      if (resolvedId === '' && subagentKeys.has(`slug:${entry.slug}`)) continue
      const key = resolvedId === '' ? `slug:${entry.slug}` : `id:${resolvedId}`
      const existing = merged.get(key)
      // 同一会话多行时保留"信息更全"的那条：带 recap 升级摘要的（含「N 轮，」）优先，
      // 否则保留手写摘要（更长的那条）。
      if (existing === undefined || preferSummary(entry.summary, existing.summary)) {
        merged.set(key, {
          date: existing === undefined ? entry.date : earlierDate(existing.date, entry.date),
          slug: entry.slug,
          id: resolvedId,
          summary: existing === undefined ? entry.summary : pickSummary(entry.summary, existing.summary),
        })
      }
    }

    // 补齐日志里有、索引里没有的会话
    for (const item of scanned) {
      if (item.isSubagent) continue
      const key = item.id === '' ? `slug:${item.slug}` : `id:${item.id}`
      if (merged.has(key)) continue
      merged.set(key, {
        date: item.date,
        slug: item.slug,
        id: item.id,
        summary: clip(collapse(item.firstUser), 80) || '（无文本）',
      })
    }

    // 渲染：按开始时间升序（拿不到开始时间就用 date，字符串前缀比较天然同日靠前）
    const ordered = [...merged.values()].sort((a, b) => {
      const ka = startedAt.get(a.id === '' ? `slug:${a.slug}` : `id:${a.id}`) || a.date
      const kb = startedAt.get(b.id === '' ? `slug:${b.slug}` : `id:${b.id}`) || b.date
      return ka === kb ? 0 : ka < kb ? -1 : 1
    })
    const lines = ordered.map(renderIndexEntry)
    const next = `${sessionIndexHeader()}${lines.length > 0 ? `${lines.join('\n')}\n` : ''}`
    if (next !== previousText) await writeFile(indexPath, next, 'utf8')
    return next
  })
}
```

5. 新增三个小助手（放在 `renderIndexEntry` 附近），语义写清楚：
```javascript
/** 摘要"信息量"排序：带 recap 升级的（`（N 轮，状态）`）优先，其次更长的那条。 */
function preferSummary(candidate, current) {
  if (current === undefined || current === '') return true
  const upgraded = /（\d+ 轮，/u
  if (upgraded.test(candidate) !== upgraded.test(current)) return upgraded.test(candidate)
  return String(candidate).length > String(current).length
}

function pickSummary(candidate, current) {
  return preferSummary(candidate, current) ? candidate : current
}

function earlierDate(a, b) {
  return String(a) <= String(b) ? a : b
}
```

6. 会话日志的 `- 开始：` 由 `sessionStartOf(text)` 已存在的函数解析（任务 3 引入），签名保持 `(text) => string`。

**测试（`test/selftest.mjs` 新增，逐条都要先红后绿）**
- `T1a 子代理日志永不进入索引，且既有行会被清掉`：造 1 个 root 日志 + 1 个带 `- 归属：subagent` 的子代理日志，且 `index.md` 预置一条该子代理 id 的旧行 → 跑 `reconcileSessionIndex` → 断言索引里既没有子代理 id 行、也没有子代理首问文本，且 root 行仍在。
- `T1b 同一会话的别名行合并成一行`：造两个日志文件（`2026-11-08_6de9bb05.md` 与 `2026-11-08_36c2af6a77.md`），头部 `- 会话：` 相同、`- 开始：` 不同；`index.md` 预置老格式行（无 id、slug `6de9bb05`，摘要"手动摘要"）+ 新格式行（有 id、slug `36c2af6a77`）→ 断言结果**恰好 1 行**、`id` 为该会话 id、`date` 为较早那天、摘要为信息量更大的那条（此处断言含"手动摘要"或含"轮，"之一，并用 `assert.equal(entries.length, 1)` 卡死行数）。
- `T1c 重建对真实形状幂等`：仓库自身 `.dsh-memory` 的形态（同一 id 两个 slug + 一条无 id 老行）连跑 5 次，断言每次输出逐字节相同且该会话只有 1 行。

**验收**
- `node test/selftest.mjs` 全绿（≥ 44 条），`npm run check` EXIT=0。
- 把 `D:\vibe-coding\plugin\dsh-memory\.dsh-memory` 拷到 `%TEMP%` 后跑 `reconcileSessionIndex`：同一会话行数从 2 变 1，`session-55d1d06f-…` 只出现一次。

---

### 任务 2：记忆文件写入安全——按路径写锁 + 原子写

**问题（质量审查实测）**：`syncScaffoldFiles()` 是"整份读 → 整份写回"，与 `memory_note` 的 `appendFile` 竞争时静默丢数据。实测：60005 行 `MEMORY.md` + 并发追加 400 条唯一标记 → 只剩 397 条。

**文件**
- 修改：`index.js` — `indexWriteChains`/`withIndexLock` 区（约 L546）、`syncScaffoldFiles()`（约 L452-478）、`memory_note.execute` 的写入段（约 L1670-1690）
- 测试：`test/selftest.mjs`

**要求的实现**

1. 把写锁泛化成按路径的通用锁（保留 `withIndexLock` 名字与语义，内部改为复用）：
```javascript
/** 按文件路径排队的写锁：同一路径的读-改-写串行，不同路径互不阻塞。 */
const pathWriteChains = new Map()
function withPathLock(path, fn) {
  const previous = pathWriteChains.get(path) ?? Promise.resolve()
  const next = previous.then(fn, fn)
  pathWriteChains.set(
    path,
    next.then(
      () => {},
      () => {},
    ),
  )
  return next
}
const withIndexLock = withPathLock
```

2. 新增原子写：
```javascript
/** 原子写：先写同目录临时文件再 rename，避免"写一半"被读走。 */
async function writeFileAtomic(path, text) {
  const temp = `${path}.tmp-${process.pid}-${Date.now()}`
  await writeFile(temp, text, 'utf8')
  await rename(temp, path)
}
```
（`rename` 需从 `node:fs/promises` 导入。）

3. `syncScaffoldFiles()` 的两处写改为 `withPathLock(path, async () => { … writeFileAtomic(path, migrated) … })`，并在锁内**重新读一次**再计算迁移文本（锁外读到的可能是旧内容）：
```javascript
    await withPathLock(path, async () => {
      const current = await readIfExists(path)
      if (current === '' || !current.includes('workspace-memory')) return
      const migrated = current
        .split(/\r?\n/u)
        .map((line) => (isGeneratedHeaderLine(line) ? line.replace(/workspace-memory/gu, 'dsh-memory') : line))
        .join('\n')
      if (migrated === current) return
      await writeFileAtomic(path, migrated)
    })
```
4. 新增 `isGeneratedHeaderLine(line)`：只认插件自己生成的两类说明行，**不再按 `>` 前缀一刀切**（审查指出 `>` 是合法 Markdown 引用，会把用户的历史备注改成语义错误）：
```javascript
/** 只匹配插件自己生成的说明行：`> 由 … 维护：…` 与 `> 工作区：…`。 */
function isGeneratedHeaderLine(line) {
  const trimmed = line.trimStart()
  return /^> 由 .*维护：/u.test(trimmed) || /^> 工作区：/u.test(trimmed)
}
```
5. `memory_note` 的追加改为在同一把锁里做"读-查重-追加"，并把 `appendFile` 保留（追加本身不会覆盖，锁是为了不和整份重写交错）：
```javascript
      const added = await withPathLock(file, async () => {
        const current = await readIfExists(file)
        if (current.trim() === '') await writeFile(file, docHeader(target, state), 'utf8')
        const duplicate = current
          .split(/\r?\n/u)
          .some((line) => line.startsWith('- ') && line.includes(marker))
        if (duplicate) return false
        await appendFile(file, line, 'utf8')
        return true
      })
```
（返回值语义：`added === false` 即 `duplicate: true`。）

**测试**
- `T2a 迁移不会吞掉并发追加的 note`：造一个 `MEMORY.md`（`> 由 workspace-memory 维护：…` + 一条正文条目），然后**同时**启动 `syncScaffoldFiles(dir, config)` 与 200 次 `appendFile` 唯一标记（用 `Promise.all` 混合调度），结束后断言 200 个标记**一个不少**，且头部已迁移为 `dsh-memory`。
- `T2b 只改插件生成的说明行`：`MEMORY.md` 里放 `> 历史备注：workspace-memory 时代的约定，部署走蓝绿` → 迁移后该行**原样保留**（不被改写），而 `> 由 workspace-memory 维护：…` 被改成 `dsh-memory`。
- `T2c 原子写不留半成品`：迁移后目录里没有残留 `*.tmp-*` 文件。

**验收**：`node test/selftest.mjs` 全绿；`npm run check` EXIT=0。

---

### 任务 3：`reconcileSessionIndex` 的触发判据（消除每次装载全量重扫）

**问题（质量审查实测）**：`ensureRoot` 无条件重建，子代理装载也跑，一个会话生命周期 3+ 次；800 个会话文件 / 2.3 MB 时单次 216 ms，且在 `install()` 的 await 路径上。旧实现是"只回填一次 + 上限 200"。

**文件**
- 修改：`index.js` — `reconcileSessionIndex()`、`ensureRoot()`（约 L410/L424）
- 测试：`test/selftest.mjs`

**要求的实现**

1. `reconcileSessionIndex(dir)` 加廉价的前置判断（不读文件内容，只 stat）：
```javascript
/**
 * 需要重建的三种情况：索引不存在 / 索引为空 / sessions/ 里存在比索引更新的日志。
 * 只做 readdir + mtime 比较，不读文件内容——重建本身是 O(所有日志)，不能每轮都付。
 */
async function indexNeedsRebuild(dir) {
  const indexPath = join(dir, INDEX_FILE)
  const indexText = await readIfExists(indexPath)
  if (indexText.trim() === '') return true
  let indexMtime = 0
  try {
    indexMtime = (await stat(indexPath)).mtimeMs
  } catch {
    return true
  }
  const files = await listSessionFiles(join(dir, 'sessions'))
  return files.some((file) => file.mtime > indexMtime)
}
```
2. `reconcileSessionIndex(dir)` 开头：`if (!(await indexNeedsRebuild(dir))) return readIfExists(indexPath)`（在锁**外**做判断即可，锁内还会再读一次；判断只是省事）。
3. `ensureRoot()` 增加 `isRoot` 参数（默认 `true`），子代理装载时**不触发**重建：
```javascript
async function ensureRoot(state, config) {
  ...
    await syncScaffoldFiles(local, config)
    if (state.isRoot !== false) await reconcileSessionIndex(local)
```
（fallback 分支同样处理。`install()` 里调用处无需改动：`state.isRoot` 已在 state 上。）
4. `appendTurn()` 里的 `state.indexed` 逻辑保持：首轮仍会重建一次（此时索引 mtime 落后于刚写的日志，`indexNeedsRebuild` 为真，行为不变）。

**测试**
- `T3a 索引新鲜时不重建`：建 1 个会话 → 跑一次 reconcile → 记录 `index.md` 的 mtime → 再跑 3 次 → 断言 mtime **未变**且内容逐字节相同。
- `T3b 新增日志后重建`：再写一个新会话文件并 `utimes` 到"未来 1 秒"→ 跑 reconcile → 断言新会话进索引。
- `T3c 子代理装载不触发重建`：用 fake ctx 造一个子代理会话（header 带 `origin: 'subagent'`）+ 预置一个"陈旧"的 `index.md`（mtime 比某个日志旧）→ 装载后断言 `index.md` **未被重写**（mtime 不变）。

**验收**：`node test/selftest.mjs` 全绿；`npm run check` EXIT=0；用 200 个假日志测一次 `ensureRoot` 的耗时并记进报告（对比：重建 vs 跳过）。

---

### 任务 4：文档与实现对齐 + 删除死代码

**问题（两份审查共 7 处）**

| # | 位置 | 现状 | 应为 |
| --- | --- | --- | --- |
| 1 | `docs/CONFIG.md:28` | "子代理……任何情况下都不写 `index.md`" | 成立的前提是本任务 1 已修；改为"直写路径与重建路径都不会写入（重建时按 `- 归属：subagent` 标记跳过并清理旧行）" |
| 2 | `docs/CONFIG.md:28` | "取不到时退回 agent 树" | 与实现相反：`roots()` 只用于正向确认 root。改为"拿不到显式标记一律按 root（失败方向：宁可多记噪音，不静默丢根会话）" |
| 3 | `docs/CONFIG.md:115` | "日期 + 会话**短** id""最多回填 200 个旧会话" | 完整 id；回填已改为按需增量重建、无 200 上限 |
| 4 | `index.js` `sessionIndexHeader()` | "日期 会话**短** id" | "日期 会话 id：" |
| 5 | `index.js` state | `origin` / `delegationDepth` 只写不读 | 在 `memory_status` 输出里展示（`output.schema` 增加两个可选字段并返回），用于排查"这个会话为什么被当成子代理" |
| 6 | `index.js` `reconcileSessionIndex` | 第二形参 `sessionFiles` 无调用方 | 删除该形参 |
| 7 | `CHANGELOG.md` | `[Unreleased]` 未记录本批变更 | 补条目：会话归属判定、子代理不写工作区级产物、索引幂等重建（全 id/时间正序/写锁）、schema 版本迁移、自检条数 |

**文件**：`index.js`、`docs/CONFIG.md`、`docs/ARCHITECTURE.md`、`README.md`、`CHANGELOG.md`

**另外两条硬要求**
- `README.md` 与 `docs/CONFIG.md` 必须写明两件事：①`index.md` 由插件**整份重建**（自定义行会被丢弃）；②`README.md` 由插件生成，升级时会重写。
- `docs/ARCHITECTURE.md` 补一小段说明"两阶段合并 + 归属标记 + 只按 id 归并"。

**测试**
- `T4a memory_status 报告归属`：造一个子代理 agent → 调 `memory_status` → 断言返回值里 `origin === 'subagent'` 且 `delegationDepth === 1`。
- `T4b 文档不再自相矛盾`：读 `docs/CONFIG.md` 与 `index.js`，断言 `CONFIG.md` 不含"任何情况下都不写"与"退回 agent 树"，`sessionIndexHeader()` 不含"会话短id"。

**验收**：`node test/selftest.mjs` 全绿；`npm run check` EXIT=0。

---

### 任务 5：测试补强——让既有修复真正被锁住

**问题（质量审查逐条变异验证）**：把锁删掉 41 条仍全绿；`roots()` 三条断言恒真；表头计数零断言；幂等只验 2 次；迁移的"正文保护"无测试。

**文件**：`test/selftest.mjs`

**要新增/强化的断言（每条都必须"回退实现就变红"，报告中贴出变异验证）**

1. **锁的真竞态**：8 次 `finalizeRecap` 与 8 次 `reconcileSessionIndex` 交叉并发写同一个 `index.md` → 断言索引里 8 个会话**一个不少**且摘要都升级为含"（N 轮，"的形态。变异验证：把 `withPathLock` 改成直通 `fn()`，这条必须变红。
2. **表头唯一**：既有"索引写入一次"测试补 `assert.equal((indexText.match(/^# 会话索引/gmu) ?? []).length, 1)`。
3. **`roots()` 断言不再恒真**：改为断言 `origin` 标签——`resolveSessionOrigin({}, child, () => [child]).origin === 'root'`、`resolveSessionOrigin({}, child, () => []).origin === 'unknown'`。
4. **幂等跑 10 次**：`T1c` 已含；另把 `reconcileSessionIndex backfills missing sessions idempotently` 的"跑两次"改为循环 10 次。
5. **README 六行都断言**：迁移测试断言 `README` 同时含 `MEMORY.md`/`PROGRESS.md`/`index.md`/`TODOS.md`/`recaps/*.md`/`sessions/*.md`。
6. **正文保护**：`T2b` 已含（用户引用行不被改写）。
7. **两处 `isRoot === false` 守卫分别覆盖**：单独删 `finalizeRecap` 内的、或 `agent/disposed` 内的守卫，都必须各有一条测试变红（分别构造：直接调 `finalizeRecap({isRoot:false,…})`；以及驱动一个子代理 `agent/disposed` 后断言无 recap 文件）。
8. **`updateIndexLine` 直接测试**：命中替换、未命中追加、表头唯一、老行（无 id）被补 id 四种情况。

**验收**：`node test/selftest.mjs` ≥ 50 条全绿；报告中给出每条的变异验证结果（回退实现 → 变红）。

---

## 验收口径（全部任务完成后）

| 检查项 | 期望 |
| --- | --- |
| `npm run check` | EXIT=0 |
| 真实 `.dsh-memory` 副本（插件仓库自身那份）跑 `reconcileSessionIndex` | 同一会话只有 1 行、条目数不增、幂等 |
| 子代理会话（`captureSubagents: true`）在之后任意一次 root 重建后 | `index.md` 里**不出现**其 session id 或首问文本 |
| `MEMORY.md` 并发 200 条 `memory_note` + 同时迁移 | 200 条全在 |
| 索引新鲜时 `install()` | 不重写 `index.md` |
| 变异检查 | 删除 `withPathLock` / 删除归属过滤 / 删除别名合并 → 各自都有测试变红 |
