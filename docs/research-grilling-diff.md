# fore vs 上游 grilling 技能差异分析（main / 0.3.0 / 0.3.1 三分支对照）

日期：2026-12-16
基准：
- 上游：mattpocock/skills `main`（/tmp/matt-grilling-upstream.md，30 行）
- fore `release/0.3.0`（21 行）、fore `feature/0.3.1`（39 行）、fore `origin/main`（24 行，66b416a）
- 范围：仅 `skills/productivity/grilling/SKILL.md` 技能本体改动；插件工程、路径命名、其他技能、docs 页面不在本分析内
- 行号：U=上游 main，03x=对应分支版本

## 0. 总览

| 机制点 | 上游 main | 0.3.0 | 0.3.1 | main |
|---|---|---|---|---|
| rounds 整轮批量提问（Q1/Q2 编号、`---` 分隔） | 有 | 无（单问） | 无（单问） | 无（单问） |
| "Never batch" 禁令 | 无 | 有 | 有 | 有 |
| "Word each question so 'yes' accepts…" | 有 | **无** | 有 | 有 |
| facts 派 sub-agent "with a fresh context window" | 有 | **无**（只写 dispatch a sub-agent） | 有 | 有 |
| facts 段 "Don't block on it" 尾句 | **无**（#1553 删除） | 有（改写） | 有（改写） | 有（改写） |
| horizontal/vertical 边界机制段 | 无 | 无 | 有 | **无**（66b416a 移除） |
| 收口句 "every fact looked up"（#1574） | 有 | 无 | 无 | 无 |
| frontmatter | — | 逐字相同 | 逐字相同 | 逐字相同 |

## 1. 0.3.0 vs 上游

1. **单问模式替换 rounds 批量**（最大分歧，主动改动）：上游 "Work the tree in **rounds**... Ask the whole frontier in one round: number each question"（U L8）+ Q1/Q2 编号格式（U L13-22）→ 单问 "Ask **one question at a time**... Never batch several questions into a single message"（03x L8），格式删编号与分隔线。
2. **"Never batch" 禁令为 fore 新增**，上游任何版本没有。
3. **删去 yes 句**：上游有 "Word each question so 'yes' accepts your recommended answer"（U L24），0.3.0 无——0.3.1 才恢复，属 0.3.0 的回退性缺失。
4. **"Don't block on it" 保留并改写**：上游固定提交版为 "ask the rest of the frontier now"，main 已删（#1553）；0.3.0 保留机制并按单问模式改写为 "ask the next answerable question now"（03x L20）。
5. **"fresh context window" 措辞缺失**：上游 "dispatch a sub-agent **with a fresh context window**"（U L28），0.3.0 只写 "dispatch a sub-agent"（0.3.1 补回）。
6. 收口句无 "every fact looked up"（#1574 在 0.3.0 时点后上游才加，属未跟进而非删改）。

## 2. 0.3.1 vs 上游（= 0.3.0 差异 + 边界机制 + 三处回补）

在 0.3.0 全部差异基础上：

1. **恢复 yes 句**（031 L18）——0.3.0 的缺失被补回。
2. **补回 "with a fresh context window"**（031 L22）。
3. **新增 horizontal/vertical 边界机制段**（031 L22-38，472b1b6 引入，上游从未存在，见 `research-matt-upstream-grilling-boundary.md`）：horizontal 模块边界 + architecture baseline gate、跨界问题三分表、vertical 管理决策 + pending precondition、out-of-scope list、收尾确认覆盖 out-of-scope list。
4. 其余同 0.3.0（单问模式、Never batch、Don't-block 改写、无 "every fact looked up"）。

## 3. main vs 上游（= 0.3.1 差异 − 边界机制）

1. 边界机制段已由 66b416a（2026-12-16）整体移除，治理归位 Makeshift steer 编排层；移除时 rebase 过 PR #69 的 `fence-wright` 改名冲突。
2. 保留差异与 0.3.1 相同四处：单问模式、Never batch 禁令、Don't-block 改写、未跟 #1574。
3. frontmatter 与上游逐字相同。

## 4. 结论

- fore 对上游的**主动机制分歧**只有一个：单问模式 vs rounds 批量（含 Never batch 禁令），三个分支一致。
- **0.3.0 独有回退**：缺 yes 句、缺 fresh context window，0.3.1 均已补回。
- **0.3.1 独有**：边界机制段（main 已移除）。
- **全分支有意不跟上游**：#1553（删 Don't-block 句）、#1574（收口加 "every fact looked up"）。
