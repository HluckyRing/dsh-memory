# 注入相关性：把「按相关度挑选」变成真的

- 状态：待评审
- 日期：2026-12-13
- 版本目标：`1.3.0`（minor，含一处配置项语义变更）
- 相关代码：`index.js`（`buildDigest`、`relevanceHistorySections`、`recentHistorySections`、`clipDoc`、`clipTail`、`resolveConfig`）、`test/selftest.mjs`

## 1. 问题：文档说按相关度挑，实现却不是

`docs/ARCHITECTURE.md` §5 声明「对所有历史轮次块按衰减后的得分排序」。实测（真实工作区 `D:\Python\ai_rag_project`，8000 预算，73 个候选块、其中 17 块命中）：

| 观察 | 实测值 |
|---|---|
| 注入历史段字符 | 3312 |
| 其中零分块 | 3 / 4 块，占 2788 字符 = **84%** |
| 唯一命中块 | 1 块，463 字符（`score = 3`） |
| 换一个完全无关的问题（`今天几号`） | **注入的还是同样 4 块**，3 块零分 |

两个结构性原因：

1. **零分块不设门槛**。`relevanceHistorySections()` 里 `ordered = [...keepRecent, ...ranked]`，`ranked` 只按 `decayed` 排序，没有任何 `score > 0` 过滤。`maxScore > 0` 时零分块照样进入候选序列，靠后面的预算裁剪兜底。
2. **裁剪方向和排序方向相反**。`buildDigest()` 用 `clipDoc()` 裁历史段，而 `clipDoc()` 保**头 30% + 尾 70%**；历史段却是「最相关在前、最差在后」的有序列表。结果 70% 的历史预算稳定喂给排最后、零分、最旧的块，真正命中的块落在被「中间省略」吃掉的区间里。

次生噪音源：

- `relevanceKeepRecent: 1` 无条件保留最近一块。真实项目里保住的是一句 `先合并`，占 811 字符。
- 任务板/派发产生的 root 会话首条用户输入就是任务简报原文（`你正在审查一个任务的实现…`），每块 900~1000 字符。47 个会话日志里 24 个含此类简报。它们是**合法会话**，记录端过滤会误杀，只能在注入端降权。

## 2. 目标与非目标

**目标**

- 同样的 `maxInjectChars` 预算下，历史段只装真正相关的内容：零分块不得入选。
- 取消「有序列表 + 保两端裁剪」这个组合，让最终注入哪几块由选块器显式决定，可断言。
- 产出一组可复算的验收数字，并写进 `selftest` 作回归。

**非目标**

- 不动配额配比（`DIGEST_SECTIONS`、`maxInjectChars`、`historyReserveRatio` 全部保持原值）。
- 不引入语义检索/向量召回，不调用模型。
- 不改变 `sessions/*.md`、`MEMORY.md`、`index.md` 的落盘格式。
- 不重新设计 `pickEntries()`（`MEMORY.md` / `PROGRESS.md` 的条目级挑选）与 `clipIndexForDigest()`。

## 3. 被否决的方案

**A. 只修两处 bug（过滤 + 换 `clipTail`）**：改动最小，但「有序列表用 `clipTail`」仍把裁剪决策留在 `buildDigest` 的字符串层，块边界不可控（可能从块中间切断），且无法对「最终注入哪几块」写断言。

**C. 块信息量向量**（unique 词数、模板占位符密度、短句占比加权）：模板简报能自然沉底，但可调参数由 2 个涨到 6 个，断言只能写相对排序；当前噪音源只有派发简报一类，一条正则足够。YAGNI。

## 4. 架构：把「挑」和「切」拆开

现状是「打分 → 渲染成 58K 字符串 → 字符串层裁剪」三者纠缠，没有一处代码对「最终注入哪几块」负责。拆成四个职责单一的单元：

```
relevanceHistorySections()  → 候选（打分，不渲染、不裁剪）
        ↓  candidates: { file, index, text, score, decayed, templateWeight, effective }[]
selectHistoryBlocks()       → 纯函数：选块 + 装箱（不读盘、不抛错、不碰总预算）
        ↓  groups: { file, blocks[] }[]、usedChars、dropped
renderHistorySections()     → 纯函数：拼 ### 历史会话 / ## 第 N 轮 形状
        ↓  text
buildDigest()               → 只做装配与硬上限收敛
```

| 单元 | 做什么 | 不做什么 |
|---|---|---|
| `relevanceHistorySections()` | 扫盘、`queryTerms()`/`scoreTerms()`/`decayFactor()` 打分、按会话 id 过滤自己、算 `templateWeight` 与 `effective` | 不裁剪、不渲染、不做预算决策 |
| `selectHistoryBlocks()` | 零分过滤、排序、贪心装箱、单块 `clipTail` 收尾 | 不读盘、不抛错、不碰 `maxInjectChars` |
| `renderHistorySections()` | 会话分组、`### 历史会话 …` 标题、块拼接 | 不做任何字符裁剪 |
| `buildDigest()` | 把历史段当一块「固定大小的输入」放进总装配，超限时按块从尾丢弃 | 不再对历史段调 `clipDoc()` |

**为什么不是给 `clipDoc()` 加参数**：历史段是**有序列表**（该丢尾部、该按名次取舍），`MEMORY.md` 是**追加流**（该保两端，否则新追加的条目永远进不来）。让同一个函数服务两种省略语义，就是本 bug 的来源。

## 5. 数据流与算法

### 5.1 打分（`relevanceHistorySections` 改造）

1. 候选块打分沿用现状：`scoreTerms()` 命中**不同**词数 × `decayFactor()`（`relevanceHalfLifeDays`，默认 30 天）。
2. 每块算 `templateWeight`：取该块**首条 `- 用户：` 行**，命中派发简报特征则乘 `relevanceTemplatePenalty`（默认 `0.25`），否则 `1.0`。正则：

   ```
   /你正在(审查|复审|实现|读|验收).{0,6}任务|这是一份任务简报|You are (reviewing|implementing)|Your task is to/u
   ```

   只降权、不硬删：查询真命中简报内容时它仍可入选，只是排在真结论之后。
3. `effective = decayed × templateWeight`。
4. 分两条分支：
   - `maxScore > 0` → `mode: 'related'`，候选只留 `score >= relevanceMinScore`（默认 1），标题 `## 相关历史记录（按本轮问题相关度挑选）`。
   - `maxScore === 0` → `mode: 'anchor'`，候选降级为**最近 `relevanceAnchorTurns`（默认 1）块**，不做分数过滤，标题 `## 最近历史记录（按时间）`。

### 5.2 装箱（`selectHistoryBlocks`，纯函数）

签名：`selectHistoryBlocks(candidates, { historyLimit, sessionTextLimit, minScore, keepRecent }) → { groups, usedChars, dropped }`

1. 断言/夹取入参：`historyLimit <= 0` 或候选为空 → 返回空结果，绝不抛。
2. 零分过滤：`score < minScore` 的候选剔除（`minScore = 0` 即关闭，恢复旧行为）。**锚点块不豁免此项**——零分的最近块正是要挡掉的那类噪音。
3. 锚点：通过过滤的最近 `relevanceKeepRecent` 块**跳过排序、强制入选**（"无条件保留"指不受分数排名影响，不是不受门槛约束）。`relevanceKeepRecent = 0` 或 `minScore = 0` 时此步为空操作。
4. 按 `effective` 降序；同分按 `mtime` 新→旧、`index` 小→大。
5. 逐块遍历：每块先按 `sessionTextLimit`（900）截断；记账 = 块字符 + **首次加入该会话时**的组标题 `### 历史会话 …` 字符。
   - 放得下 → 整块收入。
   - 放不下且剩余额度 `>= MIN_HISTORY_TAIL`（200）→ 该块 `clipTail()` 收尾后停止。
   - 放不下且剩余额度 `< 200` → 直接停止（不塞碎句，也不跳过它去找更小的块——保持结果可预测）。
6. `dropped` = **通过零分过滤后**未被收入的候选数，供渲染层决定省略标记。

`MIN_HISTORY_TAIL = 200`：低于此值的残块往往只剩半句用户话，注进去不如让 `memory_search` 去取。

### 5.3 渲染（`renderHistorySections`，纯函数）

保持现有输出形状，既有断言（`/相关历史记录/`、`/### 历史会话/`、`/## 第 \d+ 轮/`）继续成立：

```
## 相关历史记录（按本轮问题相关度挑选）
### 历史会话 2026-12-04（会话 6ae3bef978）
## 第 4 轮 · 2026-12-04 21:43:50
- 用户：…
```

组顺序 = 该会话**首个被选中块**在排序中的名次。

### 5.4 装配与收敛（`buildDigest` 改造）

- 删除历史段上的 `clipDoc()` 调用与 `shrinkHistory()` 函数。
- `escapeMemoryTags()` 会把 `&lt;` 撑长，所以仍保留收敛循环；但改为**按块从尾丢弃**（每轮丢最后一块并复核 `usedChars`），必然收敛且不会把块从中间切断。
- 发生丢块或 `dropped > 0` 时，末尾追加 `…（更多历史记录已省略，可用 memory_search 检索）`。
- `historyLimit < MIN_SECTION_CHARS`（60）→ 历史段整段不注入（沿用现状）。

## 6. 配置

`resolveConfig()` 里全部走 `clampInt`/`clampFloat`：

| 配置 | 默认 | 语义 | 回退杠杆 |
|---|---|---|---|
| `relevanceMinScore` | `1` | 命中块入选门槛 | `0` = 旧行为（零分块也能入选） |
| `relevanceTemplatePenalty` | `0.25` | 派发简报类块降权系数（0~1） | `1` = 关闭降权 |
| `relevanceAnchorTurns` | `1` | 无命中时注入最近几轮作锚点 | `0` = 整段不注入 |
| `relevanceKeepRecent` | `1`（值不变） | **语义变更**：仅当该块 `score >= relevanceMinScore` 时才无条件保留 | `0` = 不保留锚点 |

`relevanceKeepRecent` 的语义变更属于行为变更，`CHANGELOG.md` 中显式写明；版本记 `1.3.0`。

## 7. 测试

`__test` 新增导出：`selectHistoryBlocks`、`renderHistorySections`、`templateWeight`。新增断言：

| # | 断言 | 锁住什么 |
|---|---|---|
| 1 | 3 个会话中仅 1 块命中 → 注入只含命中块，零分块 0 个 | 零分过滤 |
| 2 | 最近块零分、次近块命中 → 不保留零分锚点 | `keepRecent` 条件化 |
| 3 | 同分两块、其一为派发简报、预算只够一块 → 选非简报块 | 模板降权 |
| 4 | 全零命中 → 标题 `## 最近历史记录`、恰好 1 块、字符数 < 1200 | anchor 模式 |
| 5 | `relevanceAnchorTurns: 0` → 历史段消失且总长仍合法 | anchor 可关 |
| 6 | 预算够装 3 块命中时实际装载 3 块 | 命中块优先占满 |
| 7 | 多预算（1000~60000）扫描下总长 ≤ `maxInjectChars` | 收敛不破 |

第 1~6 条直接对纯函数断言，不必造完整 agent 会话。

## 8. 验收

在真实工作区 `D:\Python\ai_rag_project`（73 候选块、17 命中、8000 预算）跑改造前后对比，同一句提问：

| 指标 | 现状 | 目标 |
|---|---|---|
| 历史段零分块 | 3 / 4 块（84% 字符） | **0 块** |
| 历史段字符 | 3312 | ≤ 2000，且全部为命中块 |
| `MEMORY.md` 可见条目 | 3 / 21 | 上升（记录实测值，不设阈值） |
| 注入总长 | 7990 / 8000 | ≤ 8000 |

> **脚注（2026-12-13 最终审查实测与裁定）**：上表是早期估计。实际复算（同一真实工作区、8000 预算）为：历史段 3312 → **3086** 字符、零分块 3/4 → **0**、`MEMORY.md` 可见条目 3/21 → **3/21（持平）**、注入总长 7990 → **7905/8000**。裁定：保留原目标不删，登记「早期估计 vs 实测」；历史段没有压到 ≤ 2000 是因为选块器把可用历史预算装满 4 个命中块——预算花在相关内容上优于空着。

只读方式复核：`memory_status` 打印注入全文与 `digestChars`；或按 `__test.buildDigest` + 假 `deriveMessages` 的探针脚本复算。

## 9. 文档同步

- `docs/ARCHITECTURE.md` §4.1（历史段不再走 `clipDoc()`）、§5（打分口径 + 三条新配置 + 零分过滤）
- `docs/CONFIG.md`（三个新字段 + `relevanceKeepRecent` 语义变更）
- `README.md`（注入说明表与 `relevance` / `recent` 模式对比表）
- `CHANGELOG.md`（`[1.3.0]`）

## 10. 风险

| 风险 | 缓解 |
|---|---|
| 零分过滤后历史段在冷启动工作区为空 | `anchor` 分支保证无命中时仍有最近 1 轮；`relevanceMinScore: 0` 可回退 |
| 派发简报被误降权（用户真的在追问那条简报） | 只乘 0.25 不删除；分数足够高时仍排前 |
| 中文二字组词面匹配的本质局限仍在 | 属非目标，本轮只消除「零分块挤占预算」这一层 |
| `relevanceKeepRecent` 语义变更影响存量用户 | `CHANGELOG` 写明；回退到旧口径需同时设 `relevanceMinScore: 0` **且** `relevanceKeepRecent: 1`（只设 `relevanceKeepRecent: 0` 是「不要锚点」，不是旧观感） |
