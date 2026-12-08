# dsh-memory 记录归属与索引治理 实现计划

> **面向 AI 代理的工作者：** 必需子技能：使用 superpowers:subagent-driven-development（推荐）或 superpowers:executing-plans 逐任务实现此计划。步骤使用复选框（`- [ ]`）语法来跟踪进度。

**目标：** 让 dsh-memory 只记录"该记录的会话"、只在"该写的地方"写导航产物，并让 `index.md` 从"一次性回填 + 无锁追加"变成"幂等重建 + 全 id 去重"。

**架构：** 三件事按依赖顺序落地——①新增纯函数 `resolveSessionOrigin()` 从会话记录判定 root/subagent，替换现在失效的 `ctx.agents.roots()` 判定；②用判定结果把 `index.md` / `recaps/` / `TODOS.md` 收归 root 会话独占，子代理只留自己的 `sessions/*.md`；③把索引维护统一成 `reconcileSessionIndex()`：以完整会话 id 为键、每次调用幂等重建、写入走按路径排队的串行锁。

**技术栈：** Node ≥20 ESM、`node:fs/promises`、`node:assert/strict`、`node:test` 风格的离线自检（`node test/selftest.mjs`）。

**前置：** 建议在独立分支上执行（`git switch -c fix/record-ownership`）。本计划不触碰 `buildDigest` 的注入预算逻辑，那部分在另一份计划里。

---

## 背景：为什么必须改（执行者必读）

真实工作区实测（`D:\Python\ai_rag_project`，47 个会话日志）：

1. **`captureSubagents` 开关失效。** profile 未设置该字段（默认 `false`），但 27 个子代理会话照样被记录。证据：解压 Harness 会话记录 `~/.dsh/sessions/<proj>/<id>/session.v4.jsonl.zstd` 的首行 JSON 含 `"origin":"subagent","delegationDepth":1,"parentSession":"session-…"`；插件侧 `index.js:1259` 用 `ctx.agents.roots().includes(agent)` 判定，在该运行时对子代理返回了 true。
2. **子代理也写了工作区级产物。** 27 个子代理会话进了 `index.md`、`recaps/`；其中一个子代理发过 `todo/write`（`2026-12-01_4ebf1002a8` 有 `- 进度：` 行），即存在子代理覆盖 `TODOS.md` 的真实路径。
3. **索引覆盖率 8/47。** `ensureSessionIndexFile()` 只在 `index.md` 不存在时回填一次；`index.md` 建在 12-01，此前 40 个会话永久缺失。另有 2 个短 slug 各重复 2 行（`7318808081`、`084396c8c7`），根因是 `appendIndexLine()`（`index.js:468`）与 `finalizeRecap()`（`index.js:572`）两条读-改-写路径无锁、可交错。

**本计划完成后的可观测结果**：新开的子代理会话不再产生 `index.md` 行/`recaps/` 文件；老的 40 个缺失会话在下次任意会话启动时被补进索引；同一会话在索引里只有一行且带完整 id。

---

## 文件结构

| 文件 | 职责 | 本计划的动作 |
| --- | --- | --- |
| `index.js` | 插件全部运行时逻辑（单文件，1,791 行） | 修改：新增 4 个纯函数、重写索引维护三函数、改 `install()` 的归属判定 |
| `test/selftest.mjs` | 离线自检（1,000+ 行，`test(label, fn)` 风格） | 修改：新增 5 个测试块、更新 2 处既有断言 |
| `docs/CONFIG.md` | 配置项权威说明 | 修改：`captureSubagents` 语义澄清 |
| `docs/ARCHITECTURE.md` | 设计说明 | 修改：新增"会话归属与索引重建"小节 |

`index.js` 已接近 1,800 行。**本计划不做拆分重构**（会淹没信号），但每个新函数放在职责相邻的现有函数旁，并在函数上方写明它替代谁。

---

### 任务 1：会话来源判定纯函数 `resolveSessionOrigin`

**文件：**
- 修改：`index.js:274-286` 之后（紧接 `sessionSlug`，新增函数）
- 修改：`index.js:1764-1791`（`__test` 导出）
- 测试：`test/selftest.mjs`（新增测试块，放在 `injectRefresh defaults to turn…` 之前）

- [ ] **步骤 1：编写失败的测试**

在 `test/selftest.mjs` 里、`await test('injectRefresh defaults to turn and accepts session', …)` 之前插入：

```javascript
  await test('resolveSessionOrigin distinguishes subagent sessions from roots', () => {
    // Harness 会话记录的真实形状：origin / parentSession / delegationDepth
    assert.deepEqual(t.resolveSessionOrigin({ header: { origin: 'subagent', delegationDepth: 1 } }), {
      isRoot: false,
      origin: 'subagent',
      delegationDepth: 1,
    })
    assert.deepEqual(t.resolveSessionOrigin({ origin: 'subagent', parentSession: 'session-parent' }), {
      isRoot: false,
      origin: 'subagent',
      delegationDepth: 0,
    })
    assert.deepEqual(t.resolveSessionOrigin({ header: { origin: 'root' } }), {
      isRoot: true,
      origin: 'root',
      delegationDepth: 0,
    })
    // 取不到来源信息且 roots 为空 → 按 root 处理（宁可多记，绝不静默丢根会话）
    const child = { id: 'agent-child' }
    assert.equal(t.resolveSessionOrigin({}, child, () => []).isRoot, true)
    assert.equal(t.resolveSessionOrigin({}, child, () => [{ id: 'agent-root' }]).isRoot, true)
    // 只有"能正向确认在 roots 里"才被采信，其余一律 root
    assert.equal(t.resolveSessionOrigin({}, child, () => [child]).isRoot, true)
    // 真实根会话形状：无 origin / 无 parentSession / depth 0
    assert.equal(t.resolveSessionOrigin({ header: { delegationDepth: 0 } }).isRoot, true)
    // 真实子代理形状：三项显式标记任一命中即 subagent
    assert.equal(t.resolveSessionOrigin({ header: { origin: 'subagent' } }).isRoot, false)
    assert.equal(t.resolveSessionOrigin({ header: { parentSession: 'session-parent' } }).isRoot, false)
    assert.equal(t.resolveSessionOrigin({ header: { delegationDepth: 2 } }).isRoot, false)
    // 什么都不知道 → 按 root 处理，宁可多记也不静默丢
    assert.deepEqual(t.resolveSessionOrigin({}, undefined, () => []), {
      isRoot: true,
      origin: 'unknown',
      delegationDepth: 0,
    })
  })
```

- [ ] **步骤 2：运行测试验证失败**

运行：`node test/selftest.mjs`
预期：FAIL，报错 `TypeError: t.resolveSessionOrigin is not a function`

- [ ] **步骤 3：编写最少实现代码**

在 `index.js` 的 `sessionSlug` 函数之后插入：

```javascript
/**
 * 会话来源判定：子代理会话只落自己的 sessions/*.md，不写工作区级产物
 * （index.md / recaps/ / TODOS.md）。
 *
 * Harness 的会话记录带 origin / parentSession / delegationDepth 三个字段
 * （见 session.v4.jsonl 首行），但不同版本挂载位置不同，所以两处都读。
 * 拿不到显式的子代理标记时一律按 root 处理：真实根会话记录只有
 * delegationDepth:0、既无 origin 也无 parentSession，全靠 agent 树推断会把根
 * 会话误判成子代理，那是静默丢失记忆；判成 root 最多是噪音，看得见也能回滚。
 */
function resolveSessionOrigin(session, agent, rootsOf) {
  const header = session?.header ?? {}
  const origin = str(session?.origin, str(header.origin, '')).toLowerCase()
  const parent = str(session?.parentSession, str(header.parentSession, ''))
  const depth = Number(session?.delegationDepth ?? header.delegationDepth ?? 0) || 0
  if (origin === 'subagent' || parent !== '' || depth > 0) {
    return { isRoot: false, origin: 'subagent', delegationDepth: depth }
  }
  if (origin === 'root' || origin === 'main' || origin === 'session') {
    return { isRoot: true, origin: 'root', delegationDepth: 0 }
  }
  // 只在能正向确认「这是 root」时才采信 agent 树；绝不用它推断 subagent。
  // 真实根会话记录没有 origin/parentSession，若 roots() 瞬时返回空数组就据此
  // 判成 subagent，会让根会话静默停止记录——失败方向不对称，宁可多记。
  if (typeof rootsOf === 'function' && agent !== undefined && agent !== null) {
    try {
      const roots = rootsOf()
      if (Array.isArray(roots) && roots.length > 0 && roots.includes(agent)) {
        return { isRoot: true, origin: 'root', delegationDepth: depth }
      }
    } catch {
      /* ignore */
    }
  }
  return { isRoot: true, origin: 'unknown', delegationDepth: depth }
}
```

在 `index.js:1764` 的 `__test` 对象里，`sessionSlug,` 之后加一行：

```javascript
  resolveSessionOrigin,
```

- [ ] **步骤 4：运行测试验证通过**

运行：`node test/selftest.mjs`
预期：PASS `resolveSessionOrigin distinguishes subagent sessions from roots`，其余测试全部 PASS

- [ ] **步骤 5：Commit**

```bash
git add index.js test/selftest.mjs
git commit -m "feat(memory): 新增会话来源判定 resolveSessionOrigin"
```

---

### 任务 2：子代理不写工作区级产物，`captureSubagents` 真正生效

**文件：**
- 修改：`index.js:1252-1290`（`install()` 里的 `isRoot` 判定与 `state` 构造）
- 修改：`index.js:1232-1246`（`state.recap` 构造，加 `isRoot`）
- 修改：`index.js:1133-1139`（`appendTurn()` 里写索引的分支）
- 修改：`index.js:1390-1402`（`agent/disposed` → `finalizeRecap`）
- 测试：`test/selftest.mjs`（新增测试块，放在 `session index is backfilled for existing logs` 之后）

- [ ] **步骤 1：编写失败的测试**

在 `test/selftest.mjs` 的 `await test('session index is backfilled for existing logs', …)` 之后插入。这个测试复用既有 `fakeCtx` 模式，用两个 harness 分别验证 `captureSubagents: false` 与 `true`：

```javascript
  await test('subagent sessions never write index, recap or todo snapshot', async () => {
    const makeHarness = (rawConfig) => {
      const ownCwd = join(root, `sub-workspace-${Object.keys(rawConfig).join('')}`)
      const tools = new Map()
      const listeners = new Map()
      const rootAgent = {
        id: 'agent-root-0001',
        session: {
          id: 'session-root-0001',
          header: { cwd: ownCwd, createdAt: Date.now(), origin: 'root' },
          deriveMessages: () => [],
        },
        ctx: {
          on: () => () => {},
          effect: (fn) => {
            fn()
            return () => {}
          },
          get: (name) => (name === 'systemPrompt' ? { context: () => () => {} } : undefined),
        },
      }
      const subAgent = {
        id: 'agent-sub-0001',
        session: {
          id: 'session-sub-0001',
          header: {
            cwd: ownCwd,
            createdAt: Date.now(),
            origin: 'subagent',
            delegationDepth: 1,
            parentSession: 'session-root-0001',
          },
          deriveMessages: () => [],
        },
        ctx: rootAgent.ctx,
      }
      const fakeCtx = {
        on: (event, listener) => {
          listeners.set(event, listener)
          return () => {}
        },
        get: () => undefined,
        agents: { roots: () => [rootAgent], currentInitiator: () => undefined },
        tools: {
          register: (definition) => {
            tools.set(definition.name, definition)
            return () => {}
          },
        },
      }
      const dispose = mod.apply(fakeCtx, t.resolveConfig(rawConfig))
      const waitFor = async (fn) => {
        for (let i = 0; i < 120; i += 1) {
          if (await fn()) return true
          await new Promise((resolve) => setTimeout(resolve, 10))
        }
        return false
      }
      const playTurn = (agent, turn, userText) => {
        listeners.get('session/event')(agent.session, { type: 'turn/start', data: { turn }, time: Date.now() })
        listeners.get('session/event')(agent.session, {
          type: 'user/message',
          data: { source: { kind: 'user' }, content: [{ type: 'text', text: userText }] },
        })
        listeners.get('session/event')(agent.session, {
          type: 'todo/write',
          data: { todos: [{ content: `${userText} 的待办`, status: 'pending' }] },
        })
        listeners.get('session/event')(agent.session, { type: 'turn/end', data: { turn, reason: { kind: 'completed' } } })
      }
      // install() 是异步的：agent/created 之后状态未必就绪，重复驱动同一轮即可
      // （appendTurn 按轮次号去重，重复驱动不会写重复内容）。
      const drive = async (agent, turn, userText, rounds = 20) => {
        for (let i = 0; i < rounds; i += 1) {
          playTurn(agent, turn, userText)
          await new Promise((resolve) => setTimeout(resolve, 25))
        }
      }
      return { ownCwd, listeners, rootAgent, subAgent, dispose, waitFor, playTurn, drive }
    }

    // ① captureSubagents 默认 false：子代理完全不留痕
    const off = makeHarness({})
    try {
      await off.waitFor(() => exists(join(off.ownCwd, '.dsh-memory', 'sessions')))
      off.listeners.get('agent/created')({ agent: off.subAgent })
      await off.drive(off.rootAgent, 1, '根会话问题')
      await off.drive(off.subAgent, 1, '子代理简报')
      const names = await readdir(join(off.ownCwd, '.dsh-memory', 'sessions')).catch(() => [])
      assert.equal(names.length, 1, 'subagent log must not be captured when captureSubagents is false')
      assert.match(names[0], /^\d{4}-\d{2}-\d{2}_[0-9a-f]{10}\.md$/u, 'the captured log must be a session log file')
      const indexText = await readFile(join(off.ownCwd, '.dsh-memory', 'index.md'), 'utf8').catch(() => '')
      assert.match(indexText, /根会话问题/u)
      assert.doesNotMatch(indexText, /子代理简报/u)
      const todosText = await readFile(join(off.ownCwd, '.dsh-memory', 'TODOS.md'), 'utf8').catch(() => '')
      assert.match(todosText, /根会话问题 的待办/u)
      assert.doesNotMatch(todosText, /子代理简报 的待办/u)
    } finally {
      off.dispose()
    }

    // ② captureSubagents:true：子代理留 sessions/*.md，但仍不写 index / recap / TODOS
    const on = makeHarness({ captureSubagents: true })
    try {
      await on.waitFor(() => exists(join(on.ownCwd, '.dsh-memory', 'sessions')))
      on.listeners.get('agent/created')({ agent: on.subAgent })
      await on.drive(on.subAgent, 1, '子代理简报')
      const subNames = await readdir(join(on.ownCwd, '.dsh-memory', 'sessions')).catch(() => [])
      assert.equal(subNames.length, 1, 'subagent log must be captured when captureSubagents is true')
      const indexText = await readFile(join(on.ownCwd, '.dsh-memory', 'index.md'), 'utf8').catch(() => '')
      assert.doesNotMatch(indexText, /子代理简报/u, 'subagent must not own the workspace index')
      const todosText = await readFile(join(on.ownCwd, '.dsh-memory', 'TODOS.md'), 'utf8').catch(() => '')
      assert.doesNotMatch(todosText, /子代理简报 的待办/u, 'subagent must not own the todo snapshot')
      on.listeners.get('agent/disposed')({ agent: on.subAgent })
      await new Promise((resolve) => setTimeout(resolve, 120))
      const recaps = await readdir(join(on.ownCwd, '.dsh-memory', 'recaps')).catch(() => [])
      assert.equal(recaps.length, 0, 'subagent must not write a workspace recap')
    } finally {
      on.dispose()
    }
  })
```

- [ ] **步骤 2：运行测试验证失败**

运行：`node test/selftest.mjs`
预期：FAIL `subagent sessions never write index, recap or todo snapshot`，**最先红的是 `subagent must not own the workspace index`**。

为什么不是 `subagent log must not be captured`：fake harness 的 `roots()` 返回 `[rootAgent]`，旧代码 `roots().includes(agent)` 在这里已经把子代理排除了，所以 ① 用例（`captureSubagents` 默认 false）本来就是绿的——它锁的是"别回退"；真正没被守住的是 ② 用例：`captureSubagents: true` 时子代理被捕获后，`appendTurn()` 完全无视 `isRoot` 照写 `index.md`、`finalizeRecap()` 照写 `recaps/`。（真实 Harness 里 `roots()` 会误判子代理为 root，那是 ① 在真实环境失效的原因，与 fake harness 的行为不同。）

- [ ] **步骤 3：编写最少实现代码**

① 替换 `index.js:1257-1262` 的判定块：

```javascript
      const originInfo = resolveSessionOrigin(session, agent, () => ctx.agents.roots())
      const isRoot = originInfo.isRoot
```

② 在 `state` 字面量（`index.js:1265` 附近）里 `isRoot,` 之后加两行：

```javascript
        origin: originInfo.origin,
        delegationDepth: originInfo.delegationDepth,
```

③ 在 `state.recap` 字面量（`index.js:1232` 附近）里 `human: false,` 之前加一行：

```javascript
        isRoot: state.isRoot,
```

④ `appendTurn()` 里（`index.js:1133-1139`）把索引写入改成"只有非子代理才写"。**注意保留 `!== false` 而不是 `=== true`**：自检里手工构造的 `state` 没有 `isRoot` 字段，旧语义必须继续可用。

```javascript
      if (state.isRoot !== false && state.indexed !== true) {
        await appendIndexLine(state, buffer)
        state.indexed = true
      }
```

⑤ `agent/disposed` 处理（`index.js:1390` 附近）在 `void finalizeRecap(recap)` 之前加守卫：

```javascript
      if (recap.isRoot === false) return
```

⑥ `finalizeRecap()` 函数体开头（`index.js:572`）再加一道防线：

```javascript
  if (recap === null || recap === undefined || recap.human !== true) return
  if (recap.isRoot === false) return
```

（原来的 `human !== true` 守卫保留，新守卫紧跟其后。）

- [ ] **步骤 4：运行测试验证通过**

运行：`node test/selftest.mjs`
预期：PASS；同时确认既有 `archive dirs, session recap and todo snapshot are bridged into context` 仍 PASS（它走 root 路径）

- [ ] **步骤 5：更新文档**

`docs/CONFIG.md` 里 `captureSubagents` 一行改为：

```markdown
| `captureSubagents` | boolean | `false` | — | 是否记录**子代理**会话的逐轮日志。子代理会话只写自己的 `sessions/*.md`，任何情况下都不写 `index.md` / `recaps/` / `TODOS.md`（工作区级产物由 root 会话独占）。判定依据是会话记录的 `origin`/`parentSession`/`delegationDepth`，取不到时退回 agent 树。 |
```

- [ ] **步骤 6：Commit**

```bash
git add index.js test/selftest.mjs docs/CONFIG.md
git commit -m "fix(memory): 子代理不写工作区级产物，captureSubagents 真正生效"
```

---

### 任务 3：索引重建 `reconcileSessionIndex`（全 id + 去重 + 串行写）

**文件：**
- 修改：`index.js:427-480`（`sessionIndexHeader` / `ensureSessionIndexFile` / `appendIndexLine` → 替换为 `parseIndexEntries` / `renderIndexEntry` / `withIndexLock` / `reconcileSessionIndex`）
- 修改：`index.js:559-601`（`updateIndexLine` / `finalizeRecap` 的索引部分）
- 修改：`index.js:376`、`index.js:388`（`ensureRoot` 里的两处 `ensureSessionIndexFile(local)` 调用）
- 修改：`index.js:1764-1791`（`__test` 导出 `parseIndexEntries`、`reconcileSessionIndex`）
- 测试：`test/selftest.mjs`（更新 2 处既有断言 + 新增 2 个测试块）

- [ ] **步骤 1：更新会被格式变更打破的既有断言**

`index.md` 行格式从 `- <date> <slug>：<summary>` 变为 `- <date> <slug> <fullSessionId>：<summary>`，因此 `test/selftest.mjs` 里"written once"那条的计数断言要改（约 L771）：

```javascript
    assert.equal((indexText.match(new RegExp(` ${idxState.slug} `, 'gu')) ?? []).length, 1)
```

紧随其后再加一条，锁住"完整 id 也在行里"：

```javascript
    assert.match(indexText, new RegExp(` ${idxState.sessionId}：`, 'u'))
```

- [ ] **步骤 2：编写失败的测试（索引重建）**

在 `test/selftest.mjs` 的 `session index is backfilled for existing logs` 之后插入：

```javascript
  await test('reconcileSessionIndex backfills missing sessions idempotently', async () => {
    const cwd = join(root, 'reconcile-workspace')
    const dir = join(cwd, '.dsh-memory')
    const sessionsDir = join(dir, 'sessions')
    await mkdir(sessionsDir, { recursive: true })
    const logs = [
      ['2026-10-01_aaaa0001.md', 'session-aaaa-0001', '第一个会话的问题'],
      ['2026-10-02_bbbb0002.md', 'session-bbbb-0002', '第二个会话的问题'],
      ['2026-10-03_cccc0003.md', 'session-cccc-0003', '第三个会话的问题'],
    ]
    for (const [name, id, ask] of logs) {
      await writeFile(join(sessionsDir, name), `# 会话记录\n\n- 会话：${id}\n\n## 第 1 轮 · 10:00\n- 用户：${ask}\n`, 'utf8')
    }
    // 已有一行（旧格式、无完整 id）+ 一行重复
    await writeFile(
      join(dir, 'index.md'),
      [
        '# 会话索引',
        '',
        '> 由 dsh-memory 自动维护。',
        '',
        '- 2026-10-01 aaaa0001：旧的手写摘要',
        '- 2026-10-01 aaaa0001：重复行',
        '',
      ].join('\n'),
      'utf8',
    )

    await t.reconcileSessionIndex(dir)
    const first = await readFile(join(dir, 'index.md'), 'utf8')
    const entries = t.parseIndexEntries(first)
    assert.equal(entries.length, 3, 'all three session logs must be indexed exactly once')
    assert.deepEqual(
      entries.map((entry) => entry.id),
      ['session-aaaa-0001', 'session-bbbb-0002', 'session-cccc-0003'],
    )
    assert.match(first, /旧的手写摘要/u, 'existing hand written summary must be preserved')
    assert.match(first, /第三个会话的问题/u, 'missing session must be backfilled')

    // 幂等：再跑一次不增行、不改摘要
    await t.reconcileSessionIndex(dir)
    const second = await readFile(join(dir, 'index.md'), 'utf8')
    assert.equal(second, first, 'reconcile must be idempotent')
  })
```

- [ ] **步骤 3：编写失败的测试（并发写不丢行）**

继续在同一个测试块之后插入：

```javascript
  await test('concurrent index writes never lose or duplicate lines', async () => {
    const cwd = join(root, 'index-race-workspace')
    const dir = join(cwd, '.dsh-memory')
    const sessionsDir = join(dir, 'sessions')
    await mkdir(sessionsDir, { recursive: true })
    for (let i = 1; i <= 6; i += 1) {
      const id = `session-race-000${i}`
      await writeFile(
        join(sessionsDir, `2026-11-0${i}_race000${i}.md`),
        `# 会话记录\n\n- 会话：${id}\n\n## 第 1 轮 · 10:00\n- 用户：并发会话 ${i}\n`,
        'utf8',
      )
    }
    // 六个并发调用（模拟 6 个会话同时首次落盘）
    await Promise.all(
      Array.from({ length: 6 }, () => t.reconcileSessionIndex(dir)),
    )
    const text = await readFile(join(dir, 'index.md'), 'utf8')
    const entries = t.parseIndexEntries(text)
    assert.equal(entries.length, 6, 'every session must appear exactly once')
    assert.equal(new Set(entries.map((entry) => entry.id)).size, 6, 'ids must be unique')
  })
```

- [ ] **步骤 3b：编写失败的测试（索引按开始时间正序）**

紧接着插入。真实工作区演练暴露过：老索引行整体排前、回填行按文件名接后，最新的会话会落在中间。注入侧的契约是「索引时间正序，取尾部即最新」，所以这里用**文件名顺序与开始时间顺序相反**的数据锁住时序，再加一份「文件名日期最大但开始时间最早」的日志，确保排的是开始时间而不是文件名。

```javascript
  await test('index lines are ordered by session start time, not by write or file name order', async () => {
    const cwd = join(root, 'index-order-workspace')
    const dir = join(cwd, '.dsh-memory')
    const sessionsDir = join(dir, 'sessions')
    await mkdir(sessionsDir, { recursive: true })
    // 写入顺序故意与时间顺序相反（listSessionFiles 按 mtime 倒序，最晚写的排最前）
    const logs = [
      ['2026-11-03_ccc0003.md', 'session-ccc-0003', '2026-11-03 09:00:00', '第三个问题'],
      ['2026-11-01_aaa0001.md', 'session-aaa-0001', '2026-11-01 09:00:00', '第一个问题'],
      ['2026-11-02_bbb0002.md', 'session-bbb-0002', '2026-11-02 09:00:00', '第二个问题'],
    ]
    for (const [name, id, started, ask] of logs) {
      await writeFile(
        join(sessionsDir, name),
        `# 会话记录\n\n- 会话：${id}\n- 开始：${started}\n\n## 第 1 轮 · 10:00\n- 用户：${ask}\n`,
        'utf8',
      )
    }
    await t.reconcileSessionIndex(dir)
    const entries = t.parseIndexEntries(await readFile(join(dir, 'index.md'), 'utf8'))
    assert.deepEqual(
      entries.map((entry) => entry.date),
      ['2026-11-01', '2026-11-02', '2026-11-03'],
      'index must be time ascending regardless of file write order',
    )
    // 文件名日期最大、开始时间最早：只有「按开始时间排序」才会把它排到最前，
    // 「按文件名排序」会把它排到最后，所以这条锁住的是真正的时序而不是文件名顺序。
    await writeFile(
      join(sessionsDir, '2026-11-04_ddd0004.md'),
      '# 会话记录\n\n- 会话：session-ddd-0004\n- 开始：2026-10-31 08:00:00\n\n## 第 1 轮 · 10:00\n- 用户：最早开始的会话\n',
      'utf8',
    )
    await t.reconcileSessionIndex(dir)
    const reordered = t.parseIndexEntries(await readFile(join(dir, 'index.md'), 'utf8'))
    assert.deepEqual(
      reordered.map((entry) => entry.id),
      ['session-ddd-0004', 'session-aaa-0001', 'session-bbb-0002', 'session-ccc-0003'],
      'start time, not the file name date, decides the position',
    )
  })
```

- [ ] **步骤 3c：编写失败的测试（同一 session id 跨日两文件只留一条）**

```javascript
  await test('one session id split across two day files keeps a single index line', async () => {
    const cwd = join(root, 'index-split-workspace')
    const dir = join(cwd, '.dsh-memory')
    const sessionsDir = join(dir, 'sessions')
    await mkdir(sessionsDir, { recursive: true })
    const id = 'session-split-0001'
    // 同一个会话跨日写了两个文件：文件名不同、开始时间不同、会话 id 相同
    await writeFile(
      join(sessionsDir, '2026-12-04_split0001b.md'),
      `# 会话记录\n\n- 会话：${id}\n- 开始：2026-12-04 09:00:00\n\n## 第 1 轮 · 10:00\n- 用户：跨日的第二段\n`,
      'utf8',
    )
    await writeFile(
      join(sessionsDir, '2026-12-03_split0001a.md'),
      `# 会话记录\n\n- 会话：${id}\n- 开始：2026-12-03 09:00:00\n\n## 第 1 轮 · 10:00\n- 用户：跨日的第一段\n`,
      'utf8',
    )
    await t.reconcileSessionIndex(dir)
    const entries = t.parseIndexEntries(await readFile(join(dir, 'index.md'), 'utf8'))
    assert.equal(entries.length, 1, 'the same session id must not produce two index lines')
    assert.equal(entries[0].id, id)
    assert.equal(entries[0].date, '2026-12-03', 'the earliest day of the session is kept')
  })
```

- [ ] **步骤 4：运行测试验证失败**

运行：`node test/selftest.mjs`
预期：FAIL，报错 `TypeError: t.reconcileSessionIndex is not a function`

- [ ] **步骤 5：编写实现代码（替换索引维护三函数）**

把 `index.js:447-480` 的 `ensureSessionIndexFile` 与 `appendIndexLine` 整段删除，替换为下列代码。`sessionIndexHeader()` 保持不动。

```javascript
/** 索引行解析：`- <date> <slug>[ <fullSessionId>]：<summary>`（完整 id 可缺省，兼容旧文件）。 */
function parseIndexEntries(text) {
  const entries = []
  for (const line of String(text ?? '').split(/\r?\n/u)) {
    if (!line.startsWith('- ')) continue
    const match = /^- (\d{4}-\d{2}-\d{2}) (\S+?)(?: ([0-9a-zA-Z-]{8,}))?：(.*)$/u.exec(line)
    if (match === null) continue
    entries.push({
      date: match[1],
      slug: match[2],
      id: match[3] ?? '',
      summary: match[4],
    })
  }
  return entries
}

function renderIndexEntry(entry) {
  const id = entry.id === '' ? '' : ` ${entry.id}`
  return `- ${entry.date} ${entry.slug}${id}：${entry.summary}`
}

/**
 * 索引写入串行锁：appendIndexLine（首轮）与 finalizeRecap（会话结束）过去各自
 * 读-改-写 index.md，交错时会把对方的行覆盖掉，这就是索引里同一会话出现两行的原因。
 * 现在所有写入都排进同一条按路径的 Promise 队列。
 */
const indexWriteChains = new Map()
function withIndexLock(path, fn) {
  const previous = indexWriteChains.get(path) ?? Promise.resolve()
  const next = previous.then(fn, fn)
  indexWriteChains.set(
    path,
    next.then(
      () => {},
      () => {},
    ),
  )
  return next
}

/** 从会话日志头部取完整会话 id。 */
function sessionIdOf(text) {
  const match = /^- 会话：(.+?)\r?$/mu.exec(String(text ?? ''))
  return match === null ? '' : match[1].trim()
}

/** 从会话日志头部取开始时间（`sessionHeader()` 写的是 `- 开始：YYYY-MM-DD HH:mm:ss`）。 */
function sessionStartOf(text) {
  const match = /^- 开始：(\d{4}-\d{2}-\d{2} \d{2}:\d{2}:\d{2})\r?$/mu.exec(String(text ?? ''))
  return match === null ? '' : match[1]
}

/**
 * 索引重建：以完整会话 id 为键，把 sessions/ 里所有日志合并进 index.md。
 * 幂等——同样的输入跑一次和跑十次结果相同；老格式行（无完整 id）按 slug 匹配升级。
 * 这替代了旧的两条路径：ensureSessionIndexFile（只在文件缺失时回填一次）与
 * appendIndexLine（只追加不校验）。
 */
async function reconcileSessionIndex(dir, sessionFiles) {
  const indexPath = join(dir, INDEX_FILE)
  return withIndexLock(indexPath, async () => {
    const previousText = await readIfExists(indexPath)
    const existing = parseIndexEntries(previousText)
    // 去重时保留**首次出现的那个对象引用**：下面的文件回填会原地升级它的 id，
    // 输出顺序必须看到升级后的对象，否则升级结果会丢（老行永远补不上完整 id）。
    const byKey = new Map()
    const order = []
    for (const entry of existing) {
      const key = entry.id === '' ? `slug:${entry.slug}` : `id:${entry.id}`
      if (byKey.has(key)) continue
      const kept = { ...entry }
      byKey.set(key, kept)
      order.push(kept)
    }
    // 按会话文件名（日期 + slug）排序：listSessionFiles 按 mtime 倒序，同一秒写入的
    // 多个文件顺序不稳定，会让索引行顺序和测试断言都变成抽奖。
    const files = (sessionFiles ?? (await listSessionFiles(join(dir, 'sessions'))))
      .slice()
      .sort((a, b) => a.name.localeCompare(b.name))
    const appended = []
    // 索引顺序的契约是「按会话开始时间升序」，注入侧取尾部即最新。所以扫描时顺手记下
    // 每份日志头部的开始时间（完整 id 为主键，slug 兜底）：文件名的日期是归档日，
    // 不等于会话真正开始的时间，光靠文件名排不出正确的时序。
    const starts = new Map()
    const rememberStart = (key, value) => {
      if (value === '') return
      const previous = starts.get(key)
      // 同一 session id 跨日落了两份文件时取最早的那次，和索引行里保留的 date 对齐。
      if (previous === undefined || value < previous) starts.set(key, value)
    }
    for (const file of files) {
      const text = await readIfExists(file.path)
      if (text.trim() === '') continue
      const id = sessionIdOf(text)
      const slug = file.name.replace(/^\d{4}-\d{2}-\d{2}_/u, '').replace(/\.md$/u, '')
      const started = sessionStartOf(text)
      if (started !== '') {
        if (id !== '') rememberStart(`id:${id}`, started)
        rememberStart(`slug:${slug}`, started)
      }
      const byId = id === '' ? undefined : byKey.get(`id:${id}`)
      const bySlug = byKey.get(`slug:${slug}`)
      const hit = byId ?? bySlug
      if (hit !== undefined) {
        // 老行没有完整 id：补上，摘要保留（手写摘要比自动摘要更值钱）
        if (hit.id === '' && id !== '') {
          byKey.delete(`slug:${slug}`)
          hit.id = id
          byKey.set(`id:${id}`, hit)
        }
        continue
      }
      const entry = {
        date: file.name.slice(0, 10),
        slug,
        id,
        summary: clip(collapse(firstUserLine(text)), 80) || '（无文本）',
      }
      byKey.set(id === '' ? `slug:${slug}` : `id:${id}`, entry)
      appended.push(entry)
    }
    // 拿不到开始时间的老索引行（没有对应日志文件）退回自己的 date，相当于当天 00:00:00：
    // `YYYY-MM-DD` 是 `YYYY-MM-DD HH:mm:ss` 的前缀，字符串比较天然排在同日带时刻之前。
    const startKey = (entry) => starts.get(`id:${entry.id}`) ?? starts.get(`slug:${entry.slug}`) ?? entry.date
    // 稳定升序：同键保持原有相对顺序（已有行在前、回填行在后），不靠 V8 的稳定性保证。
    const ordered = [...order, ...appended]
      .map((entry, index) => ({ entry, index, key: startKey(entry) }))
      .sort((a, b) => (a.key === b.key ? a.index - b.index : a.key < b.key ? -1 : 1))
      .map((item) => item.entry)
    const lines = []
    const seen = new Set()
    for (const entry of ordered) {
      const key = entry.id === '' ? `slug:${entry.slug}` : `id:${entry.id}`
      if (seen.has(key)) continue
      seen.add(key)
      lines.push(renderIndexEntry(entry))
    }
    const next = `${sessionIndexHeader()}${lines.length > 0 ? `${lines.join('\n')}\n` : ''}`
    if (next !== previousText) await writeFile(indexPath, next, 'utf8')
    return next
  })
}
```

- [ ] **步骤 6：把 `appendIndexLine` 的调用点改为走重建**

`appendTurn()` 里（任务 2 改过的那段）替换为：

```javascript
      if (state.isRoot !== false && state.indexed !== true) {
        await reconcileSessionIndex(state.dir)
        state.indexed = true
      }
```

`ensureRoot()` 里两处 `await ensureSessionIndexFile(local)` / `await ensureSessionIndexFile(fallback)` 改为 `await reconcileSessionIndex(local)` / `await reconcileSessionIndex(fallback)`。

- [ ] **步骤 7：改造 `updateIndexLine` 与 `finalizeRecap` 的索引部分**

`finalizeRecap()` 里（`index.js:591-599`）原来的"读 index → updateIndexLine → 写"整段替换为：

```javascript
  const indexPath = join(recap.dir, INDEX_FILE)
  await reconcileSessionIndex(recap.dir)
  await withIndexLock(indexPath, async () => {
    const text = await readIfExists(indexPath)
    const updated = updateIndexLine(text, recap.slug, buildIndexSummary(recap), recap.sessionId)
    if (updated !== text) await writeFile(indexPath, updated, 'utf8')
  })
```

`updateIndexLine()` 整段替换为（保持签名向后兼容，新增第 4 参数）：

```javascript
/**
 * 把某个会话的索引行摘要换成带末轮/轮数/状态的版本；按完整 id 优先匹配。
 * 注意：入参是**整份 index.md**（含表头），所以返回值也必须恰好带一份表头，
 * 否则 finalizeRecap 会把表头重复写进文件。
 */
function updateIndexLine(text, slug, summary, sessionId = '') {
  const entries = parseIndexEntries(text)
  let found = false
  const next = entries.map((entry) => {
    if (found) return entry
    const matches = sessionId !== '' && entry.id !== '' ? entry.id === sessionId : entry.slug === slug
    if (!matches) return entry
    found = true
    return {
      date: entry.date,
      slug: entry.slug,
      id: entry.id === '' ? sessionId : entry.id,
      summary,
    }
  })
  if (!found) next.push({ date: dayStamp(new Date()), slug, id: sessionId, summary })
  return `${sessionIndexHeader()}${next.length > 0 ? `${next.map(renderIndexEntry).join('\n')}\n` : ''}`
}
```

`buildIndexSummary()` 返回值改为"纯摘要"（去掉 `- <date> <slug>：` 前缀，因为渲染已由 `renderIndexEntry` 负责）。把 `index.js:549-557` 的返回行改成：

```javascript
  return `${parts.join(' ') || '（无文本）'}（${recap.turns} 轮，${recap.lastStatus}）`
```

- [ ] **步骤 8：导出到 `__test`**

`index.js:1764` 的 `__test` 对象里加：

```javascript
  parseIndexEntries,
  reconcileSessionIndex,
```

- [ ] **步骤 9：运行测试验证通过**

运行：`node test/selftest.mjs`
预期：全部 PASS，包含新增四条（重建幂等、并发写不丢行、开始时间正序、同 id 跨日只留一条）与更新过的 "written once"

- [ ] **步骤 10：在真实工作区做一次只读演练（可选但强烈建议）**

先复制一份真实索引出来，避免污染工作区：

```powershell
Copy-Item "D:\Python\ai_rag_project\.dsh-memory\index.md" "$env:TEMP\index-before.md"
node -e "import('file:///D:/vibe-coding/plugin/dsh-memory/index.js').then(async (m) => { const dir = 'D:/Python/ai_rag_project/.dsh-memory'; const t = m.__test; const text = await t.reconcileSessionIndex(dir); console.log(t.parseIndexEntries(text).length, 'entries'); })"
Compare-Object (Get-Content "$env:TEMP\index-before.md" -Encoding UTF8) (Get-Content "D:\Python\ai_rag_project\.dsh-memory\index.md" -Encoding UTF8) | Select-Object -First 10
```

预期：条目数从 8 个唯一会话涨到 40+；`Compare-Object` 只显示"新增行"与两处重复行被消除。**跑完确认无误后，把这步产生的 `.dsh-memory/index.md` 改动提交或还原由你决定（它被 `.gitignore` 排除了，不影响仓库）。**

- [ ] **步骤 11：Commit**

```bash
git add index.js test/selftest.mjs
git commit -m "fix(memory): 索引改为幂等重建，全 id 去重并串行写入"
```

---

### 任务 4：目录产物版本化（`README` / 记忆文件头不再永久陈旧）

**文件：**
- 修改：`index.js:28-35`（新增 `SCHEMA_VERSION` 常量）
- 修改：`index.js:362-390`（`ensureRoot` 里接入 `syncScaffoldFiles`）
- 修改：`index.js:392-425`（`scaffoldDocs` / `scaffoldReadme`）
- 测试：`test/selftest.mjs`（新增 1 个测试块）

- [ ] **步骤 1：编写失败的测试**

在 `test/selftest.mjs` 的 `ensureRoot scaffolds .dsh-memory with sessions, gitignore and doc skeletons` 之后插入：

```javascript
  await test('stale scaffold files are migrated to the current schema', async () => {
    const cwd = join(root, 'stale-workspace')
    const dir = join(cwd, '.dsh-memory')
    await mkdir(join(dir, 'sessions'), { recursive: true })
    await writeFile(
      join(dir, 'README.md'),
      '# 工作区会话记忆（workspace-memory）\n\n本目录由 workspace-memory 插件维护。\n',
      'utf8',
    )
    await writeFile(
      join(dir, 'MEMORY.md'),
      '# 长期记忆\n\n> 由 workspace-memory 维护：跨会话的长期事实。\n> 工作区：D:\\old\n\n- 2026-10-01 [事实] 必须保留的旧条目\n',
      'utf8',
    )
    await t.ensureRoot({ cwd, dir: '' }, t.resolveConfig({}))
    const readme = await readFile(join(dir, 'README.md'), 'utf8')
    assert.match(readme, /dsh-memory:schema 2/u, 'README must carry the schema marker')
    assert.match(readme, /`index\.md`/u, 'README must document index.md')
    assert.match(readme, /`TODOS\.md`/u, 'README must document TODOS.md')
    assert.match(readme, /`recaps\/\*\.md`/u, 'README must document recaps')
    const memory = await readFile(join(dir, 'MEMORY.md'), 'utf8')
    assert.doesNotMatch(memory, /workspace-memory/u, 'stale plugin name must be rewritten')
    assert.match(memory, /由 dsh-memory 维护/u)
    assert.match(memory, /必须保留的旧条目/u, 'note body must survive the migration')
  })
```

- [ ] **步骤 2：运行测试验证失败**

运行：`node test/selftest.mjs`
预期：FAIL，第一条为 `README must carry the schema marker`（当前 `ensureRoot` 只在文件缺失时才写 README）

- [ ] **步骤 3：编写实现代码**

① `index.js:35` 附近（`TODOS_FILE` 之后）加常量：

```javascript
const SCHEMA_VERSION = 2
const SCHEMA_MARKER = `<!-- dsh-memory:schema ${SCHEMA_VERSION} -->`
```

② `scaffoldReadme()` 返回数组的第 2 项插入 marker 行。把开头两行改为：

```javascript
    '# 工作区会话记忆（dsh-memory）',
    '',
    SCHEMA_MARKER,
    '',
```

③ `scaffoldDocs()` 之后新增：

```javascript
/**
 * 迁移陈旧产物：README 与记忆文件头由插件生成，但旧版只在"文件缺失"时写，
 * 升级后永久陈旧（真实工作区里 README 还写着已废弃的 workspace-memory，
 * 且缺 index.md / TODOS.md / recaps 三行）。这里按 schema 标记做原地升级，
 * 只重写头部说明区块，正文条目一律不动。
 */
async function syncScaffoldFiles(dir, state, config) {
  const readmePath = join(dir, 'README.md')
  const readme = await readIfExists(readmePath)
  if (!readme.includes(SCHEMA_MARKER)) {
    await writeFile(readmePath, scaffoldReadme(config), 'utf8').catch((error) => {
      warn(`重写记忆目录说明失败：${error instanceof Error ? error.message : error}`)
    })
  }
  for (const target of ['MEMORY.md', 'PROGRESS.md']) {
    const path = join(dir, target)
    const text = await readIfExists(path)
    if (text === '' || !text.includes('workspace-memory')) continue
    const migrated = text.replace(/workspace-memory/gu, 'dsh-memory')
    await writeFile(path, migrated, 'utf8').catch((error) => {
      warn(`迁移记忆文件头失败（${target}）：${error instanceof Error ? error.message : error}`)
    })
  }
}
```

④ `ensureRoot()` 里在 `await scaffoldDocs(local, state, config)` 之后、`await reconcileSessionIndex(local)` 之前插入：

```javascript
    await syncScaffoldFiles(local, state, config)
```

备用目录分支（`index.js:385` 附近）同样在 `await scaffoldDocs(fallback, state, config)` 之后插入一行 `await syncScaffoldFiles(fallback, state, config)`。

- [ ] **步骤 4：运行测试验证通过**

运行：`node test/selftest.mjs`
预期：全部 PASS

- [ ] **步骤 5：Commit**

```bash
git add index.js test/selftest.mjs
git commit -m "feat(memory): 目录产物按 schema 版本原地迁移"
```

---

## 验收口径

计划完成后，在与真实工作区同规格的环境下应满足：

| 检查项 | 期望 |
| --- | --- |
| `npm run check` | EXIT=0（语法 + 密钥守卫 + 全部自检） |
| 新开一个子代理会话 | 不产生 `index.md` 行、不产生 `recaps/*.md`、不改 `TODOS.md` |
| 子代理会话在 `captureSubagents:false` 下 | `sessions/` 里不出现新文件 |
| `index.md` 条目数 | 等于 `sessions/*.md` 有效文件数，无重复 id |
| 连续跑 10 次 `reconcileSessionIndex` | 文件内容逐字节不变 |
| 旧工作区升级后 | `README.md` 含 `dsh-memory:schema 2` 与全部 6 个文件说明；记忆条目正文未丢 |

## 明确不做（留给后续计划）

- 注入预算与相关度挑选（`buildDigest`）——见 `2026-12-07-dsh-memory-injection-budget-and-search.md`
- 老 `.bak-timestamps-*` 残留清理与 `sessions/` 归档（需要单独设计归档目录与 `archiveDirs` 的衔接）
- `index.md` 的条目上限裁剪：本计划只保证"不重复、不缺项"。真实工作区 47 条尚可，等条目数破 200 再设计轮转。
