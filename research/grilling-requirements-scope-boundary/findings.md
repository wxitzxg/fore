# 调研：grilling 的需求范围、代码勘探与问题准入

- 调研日期：2026-11-17
- 调研问题：需求讨论超出当前任务、询问代码可回答的事实、讨论无关的非代码需求、替其他模块做决定，分别对应哪一层规则缺口。
- 当前快照：HEAD 为 `0c44ea3edbd6e2a55fd7b15fcf6314e5c6e02f99`，本地 `main` 为 `0cc6e7230b1de34a85edf90aba6e9cf6a150c5fa`，`origin/main` 为 `4b06cdbca7893623732ad516e228fc809c7576ee`。
- 证据口径：仓库当前文件只说明当前规则；issue 正文和 comments 只证明有人报告或提议，不证明规则已经生效；分支、commit 和 open PR 只说明存在实现提案，不说明已经合并。

## 结论

**主要缺口是通用 `grilling` 没有按任务范围、模块所有权和决策权限做问题准入，加上直接入口 `grill-with-docs` 没有向 primitive 提供这些边界。代码勘探规则并非缺失，但它是问题出现后的按需事实查询，不是首次提问前的统一代码勘探。**

| 候选解释 | 判定 |
| --- | --- |
| 缺少 scope 定义 | 在当前 HEAD 是“有抽象定义，没有接入提问机制”；在 `main` 连 `CONTEXT.md` 的抽象定义也尚未进入。当前定义见 `CONTEXT.md:3-21`，引入 commit 为 `0c44ea3edbd6e2a55fd7b15fcf6314e5c6e02f99`。 |
| 缺少代码勘探 | 不是完全缺失。`grilling` 明确禁止询问可从环境查出的事实，`triage` 和 `improve-codebase-architecture` 也有提问前勘探；缺的是 primitive 与直接入口的强制前置勘探。`skills/productivity/grilling/SKILL.md:22`、`skills/engineering/triage/SKILL.md:68-76`、`skills/engineering/improve-codebase-architecture/SKILL.md:18-33,60-66`。 |
| 缺少问题准入 | 是核心缺口。当前 frontier 只检查 prerequisites 是否 settled，不检查问题是否属于当前任务、是否由当前模块拥有、是否属于管理决策、是否值得占用用户一轮。`skills/productivity/grilling/SKILL.md:6-8,20-24`。 |
| wrapper 没传范围 | 对 `grill-me`、`grill-with-docs` 成立，对所有 wrapper 不成立。`wayfinder` 有 destination，`triage` 有具体 issue，`improve-codebase-architecture` 有用户选定的 candidate。`skills/productivity/grill-me/SKILL.md:7`、`skills/engineering/grill-with-docs/SKILL.md:7-17`、`skills/engineering/wayfinder/SKILL.md:101-107,124-129`、`skills/engineering/triage/SKILL.md:68-76`、`skills/engineering/improve-codebase-architecture/SKILL.md:60-66`。 |

未合并的 `92c38f0` 恰好完整提出“其他模块既有事实、当前模块 seam 决策、改变其他模块”的三分法，但它只处理横向模块边界，不处理纵向管理决策、一般低价值问题或统一的前置代码勘探，而且尚未进入 HEAD、`main`、`origin/main` 或任何 tag。[固定版本提案，`SKILL.md:L28-L36`](https://github.com/wxitzxg/fore/blob/92c38f05b8382b261e2623fd387c85734343c6a6/skills/productivity/grilling/SKILL.md#L28-L36)、[open PR #22](https://github.com/wxitzxg/fore/pull/22)。

## 一、当前实际规则

### 1. `grilling` primitive：只有依赖准入和事实查询，没有范围准入

当前规则做了三件事：

1. 把主题展开为 design tree。`skills/productivity/grilling/SKILL.md:6`。
2. 只允许询问 prerequisites 已解决的 frontier decision，并且一次问一个。`skills/productivity/grilling/SKILL.md:8,20`。
3. 把 facts 与 decisions 分开：环境可查的 fact 由 agent 查询，decision 交给用户。`skills/productivity/grilling/SKILL.md:22`。

因此，“代码能回答的事实却仍问用户”直接违反现有规则，不应诊断成“完全没有 fact 规则”。但该规则是 `When a question needs a fact` 的惰性触发，没有要求先理解当前任务涉及的代码再开始访谈，也没有定义要读哪些模块。`skills/productivity/grilling/SKILL.md:22`。

当前 frontier 的准入条件只有依赖关系。文件没有要求命名 session 拥有的 requirement/module，没有模块 ownership 表，没有任务相关性检查，没有 management decision 检查，也没有 out-of-scope list。结束条件反而是“每个 branch 都访问过”，在没有外围边界时，这不能阻止 tree 向外扩张。`skills/productivity/grilling/SKILL.md:6-8,20-24`。

文档只给出事后的人工控制：“如果 session 很长，通常是 scope 太大，应拆开再 grill”，没有给 agent 可执行的 admission test。`docs/productivity/grilling.md:57-58`。

### 2. wrapper 和支持技能：能力不一致，不能统一归因于 wrapper 没传 scope

| 技能 | 当前实际提供的范围或勘探 | 仍然缺少什么 |
| --- | --- | --- |
| `grill-me` | 仅调用 `grilling`。`skills/productivity/grill-me/SKILL.md:7`。 | 没有任务范围、模块所有权、前置勘探或额外问题准入。 |
| `grill-with-docs` | 仅同时调用 `grilling` 与 `domain-modeling`，其余规则处理 session 关闭和后续分支。`skills/engineering/grill-with-docs/SKILL.md:7-17`。 | 没有把当前 requirement/module 或 architecture baseline 交给 primitive，也没有要求先读代码。它是主流程的直接入口，`skills/engineering/guide/SKILL.md:15-26`。 |
| `domain-modeling` | 多 context 时可由 `GLOSSARY-MAP.md` 定位 context；当用户陈述现有行为时，要求与代码交叉核对。`skills/engineering/domain-modeling/SKILL.md:24-40,56-58`。 | context map 不是任务 scope 或模块 ownership；代码核对只在用户陈述现有行为后触发，不是访谈前勘探，也没有 frontier admission。 |
| `to-spec` | 要求探索 repo、尊重 ADR，模板包含 modules、interfaces 和 `Out of Scope`。`skills/engineering/to-spec/SKILL.md:11-19,43-69`。 | 它明确不再 interview，只综合此前对话，主流程也在 grilling 之后运行，所以这些规则无法防止前序 grilling 越界。`skills/engineering/to-spec/SKILL.md:3-7`、`skills/engineering/guide/SKILL.md:19-26,42-46`。 |
| `wayfinder` | destination 固定 scope；map 有 `Out of scope`；ticket 有 decision-vs-implementation admission test；越界 ticket 关闭并记录。`skills/engineering/wayfinder/SKILL.md:52-55,75-77,101-107`。 | 这是 effort/destination 范围，不是模块事实、local seam、修改邻模块的分类。最初命名 destination 本身也调用 `grilling`，primitive 仍无通用边界。`skills/engineering/wayfinder/SKILL.md:124-129`。 |
| `triage` | 在 grilling 前读取完整 issue、探索 codebase、检查既有实现和 prior rejection，并先验证 claim。`skills/engineering/triage/SKILL.md:68-76`。 | 具体 issue 提供主题边界，但没有跨模块 ownership 分类或通用低价值决策准入。 |
| `improve-codebase-architecture` | 扫描前先按用户方向或热点限定范围，读 glossary/ADRs 并派 subagent 读代码；用户选择 candidate 后才 grilling。`skills/engineering/improve-codebase-architecture/SKILL.md:18-33,60-66`。 | candidate 限定架构主题，但没有规定跨模块问题如何移出当前 session。 |

所以，不能把现象统一解释成“所有 wrapper 都没给 scope”。更准确的判断是：**通用 primitive 没有 scope contract，最常用直接入口没有补上它；部分专用 wrapper 各自提供了主题或代码上下文，但协议并不一致。**

### 3. `CONTEXT.md`、`GLOSSARY.md` 与 ADR：已有术语，不等于已生效的访谈规则

当前 HEAD 的 `CONTEXT.md` 已定义两条独立边界：

- 横向：session 可以决定如何消费邻模块已有能力，不能修改拥有该能力的邻模块。`CONTEXT.md:7-10`。
- 纵向：开发设计把已解决的 management decision 当输入，把未解决的 management decision 记为显式假设，而不是替管理层决定。`CONTEXT.md:11-17`。
- `Architecture baseline` 被定义为当前模块边界、职责和架构限制的共享陈述。`CONTEXT.md:19-21`。

这正好提供“其他模块决策”和“优先级、排期、人员、团队 ownership、business acceptance”两个分类维度。但有三个限制：

1. 该文件由 `0c44ea3edbd6e2a55fd7b15fcf6314e5c6e02f99` 引入，只存在于当前 `chore/merge-upstream-v1.3.2` HEAD 及其 origin 分支；本地 `main` 和 `origin/main` 均无此文件。[commit `0c44ea3`](https://github.com/wxitzxg/fore/commit/0c44ea3edbd6e2a55fd7b15fcf6314e5c6e02f99)。
2. `grilling`、`grill-with-docs`、`domain-modeling` 都没有引用这些 scope 条款或要求据此过滤 frontier。相应完整流程见 `skills/productivity/grilling/SKILL.md:6-24`、`skills/engineering/grill-with-docs/SKILL.md:7-17`、`skills/engineering/domain-modeling/SKILL.md:42-74`。
3. `Architecture baseline` 目前只是术语定义，不是任何目标项目的实际模块清单或 ownership 数据。没有 baseline 时，“这是谁的模块”仍可能无法从环境直接判定。`CONTEXT.md:19-21`。

`GLOSSARY.md` 当前只定义 issue tracker、issue、decision ticket、spec、triage role，没有 scope boundary 或模块 ownership 约定。`GLOSSARY.md:5-36`。三个现有 ADR 分别讨论 setup 依赖、插件分发和 fork 身份，也没有设计 session 的 scope 约定：`.agents/adr/0001-explicit-setup-pointer-only-for-hard-dependencies.md:3-10`、`.agents/adr/0002-ship-as-a-claude-code-plugin.md:19-34`、`.agents/adr/0003-fork-as-fore.md:19-33`。

另一个需要保持一致的事实是：`setup` 把 `CONTEXT.md` 称为 legacy domain doc，并建议迁到 `GLOSSARY.md`，而当前 HEAD 又把 scope 定义放入 `CONTEXT.md`。它是术语归属和加载约定的既有张力，不能默认所有项目都会把这份文件当作 grilling 的规范输入。`skills/engineering/setup/SKILL.md:21-26`、`CONTEXT.md:3-21`。

## 二、真实 issue 报告与提案，不能混作当前行为

### 1. fork #21：跨模块越界有直接证据

[wxitzxg/fore #21](https://github.com/wxitzxg/fore/issues/21) 标题为 `grilling: cross-module questions leak outside the session's scope`，创建于 2026-10-23，当前 open，comments 为 0。

正文的真实报告是：为其他应用提供新接口时，session 连续追问独立 auth 模块拥有的 caller authentication，扩大当前 session 并重新争论其他模块的决策。这直接支持本次观察中的“询问应由其他模块决定的问题”，也只直接支持这一类越界。

同一 issue 的 `Expected` 是提案：首轮前命名唯一 requirement/module；提问前区分 facts、local seam、改变其他模块；越界项另开 issue 或放入 out-of-scope list。它不是当前规则。#21 没有 comments，因此没有额外讨论、maintainer 采纳结论或多用户复现证据。[issue #21](https://github.com/wxitzxg/fore/issues/21)。

[PR #22](https://github.com/wxitzxg/fore/pull/22) 与 issue 同名，来源 `grilling-scope-boundary`，目标 `main`，当前 open、`merged: false`、`merge_commit_sha: null`，唯一 commit 是 `92c38f05b8382b261e2623fd387c85734343c6a6`。所以 `Closes #21` 只是待合并关联，不表示已经修复。[PR #22](https://github.com/wxitzxg/fore/pull/22)、[commit `92c38f0`](https://github.com/wxitzxg/fore/commit/92c38f05b8382b261e2623fd387c85734343c6a6)。

### 2. upstream #1112：低价值问题与 sensible default 有直接证据

[mattpocock/skills #1112](https://github.com/mattpocock/skills/issues/1112) 当前 open，label 为 `ready-for-human`。报告者描述一次 4 轮 22 问的 session，事后自评约 5 问改变架构、1 问是真实领域决策，其余为 conventional defaults、implementation details 或已经回答过的内容。这直接证明“低价值或重复问题”有真实报告，但不等于证明“代码可回答的事实”这一精确子类。[issue #1112](https://github.com/mattpocock/skills/issues/1112)。

其提案是在 fact/decision 外增加“有合理默认值的决策”：只有答案会改变交付物，且无法从上下文、codebase 或 convention 确定时才问；其余公开列为 `Assumed (override if wrong)`。这与当前“所有 decisions 都交给用户”的规则不同，仍是 open proposal，不是已生效行为。[issue #1112](https://github.com/mattpocock/skills/issues/1112)、当前规则 `skills/productivity/grilling/SKILL.md:22`。

两条 comments 是更多用户报告，不是 maintainer 决策：一人报告约 40 次 session 中反复添加“显而易见就记录并允许否决”的限定；另一人报告 DNS cutover 单轮 12 问大多有显然答案，并强调问题应与项目规模和风险成比例。[comment `6186224765`](https://github.com/mattpocock/skills/issues/1112#issuecomment-6186224765)、[comment `6775669769`](https://github.com/mattpocock/skills/issues/1112#issuecomment-6775669769)。

### 3. upstream #362：技术设计产物不匹配，不是跨模块范围证据

[mattpocock/skills #362](https://github.com/mattpocock/skills/issues/362) 当前 open，标题为 `` `to-spec` may not fit implementation-heavy design discussions ``。真实报告是：架构、重构和代码设计为主的 grilling，被写入 user-story-led 的 `to-spec` 后，module boundaries、invariants、data/control flow、test seams、migration/rollout 等技术决策被稀释。[issue #362](https://github.com/mattpocock/skills/issues/362)。

它证明 implementation-heavy discussion 是合法且重要的使用场景，不能用来支持“grilling 应只谈非代码需求”或“代码细节都应排除”。它关注访谈后的设计产物，不直接提出跨模块 admission 或 issue-first handling。maintainer triage 也明确把开放问题表述为：给 `to-spec` 增加技术设计指导，还是把决策放到其他环节。[maintainer comment](https://github.com/mattpocock/skills/issues/362#issuecomment-6016364481)。

comments 中的 `to-architecture`、`to-design`、`to-slices` 和附件都是用户提案或示例，不是 upstream 当前实现。[comment `4778400412`](https://github.com/mattpocock/skills/issues/362#issuecomment-4778400412)、[comment `4784366482`](https://github.com/mattpocock/skills/issues/362#issuecomment-4784366482)、[comment `5787634141`](https://github.com/mattpocock/skills/issues/362#issuecomment-5787634141)。

### 4. 本次四类现象的证据归属

| 本次观察 | 已有 issue 证据 | 可得结论 |
| --- | --- | --- |
| 需求讨论经常超出当前任务 | #21 精确覆盖跨模块扩界；#1112 覆盖低价值、重复和不成比例的问题，但不直接定义任务边界。[fore #21](https://github.com/wxitzxg/fore/issues/21)、[upstream #1112](https://github.com/mattpocock/skills/issues/1112)。 | 一般性的“经常超出当前任务”仍是本次用户观察，不能仅凭这两个 issue 推断频率或所有原因。 |
| 本应先读代码，却询问代码能回答的事实 | 核查的 #21、#1112、#362 没有直接报告这个精确子类；当前规则已明确禁止。`skills/productivity/grilling/SKILL.md:22`。 | 现象本身目前只有本次用户观察；若发生，属于违反现有 fact 规则。是否由缺少前置勘探导致，没有 session transcript 就不能确定。 |
| 问与当前代码改造无关的非代码需求问题 | #1112 支持低价值问题过滤，但不专指非代码需求；#362 反而说明产品需求与技术设计都有合法场景。[upstream #1112](https://github.com/mattpocock/skills/issues/1112)、[upstream #362](https://github.com/mattpocock/skills/issues/362)。 | “无关”需要按当前 artifact、任务和决策权限判断，不能把“非代码”本身当作越界标准；精确现象目前只有本次用户观察。 |
| 问应由其他模块决定的问题 | #21 的 auth 例子直接报告同一现象。[fore #21](https://github.com/wxitzxg/fore/issues/21)。 | 有直接 issue 证据，且有未合并的针对性设计；不能称为已修复。 |

这些 issue 都是报告与讨论，不是运行日志或统计研究。本调研也没有本次观察的 transcript，因此能定位规则缺口，不能证明每次偏离由哪条缺失规则造成。

## 三、`92c38f0` 的未落地设计究竟覆盖什么

### 状态

- commit：`92c38f05b8382b261e2623fd387c85734343c6a6`，parent 为 `c5b9f821c985d8ce5498e0d1d841fea069a0ee7a`。[commit](https://github.com/wxitzxg/fore/commit/92c38f05b8382b261e2623fd387c85734343c6a6)。
- 只出现在本地和 origin 的 `grilling-scope-boundary` 分支；git ancestry 检查显示它不属于当前 HEAD、本地 `main` 或 `origin/main`，也没有 tag 包含它。
- PR #22 当前 open 且未合并，因此下文全部是历史提案，不是当前实际规则。[PR #22](https://github.com/wxitzxg/fore/pull/22)。
- 提案基于当时的 round-based grilling；当前 HEAD 已改为一次一问。历史文本可见 [`SKILL.md:L8-L24`](https://github.com/wxitzxg/fore/blob/92c38f05b8382b261e2623fd387c85734343c6a6/skills/productivity/grilling/SKILL.md#L8-L24)，当前文本见 `skills/productivity/grilling/SKILL.md:8-20`。比较设计时不能把两份节奏规则混为同一版本。

### 设计内容

提案在首次 round 前命名 session 拥有的唯一 requirement/module，frontier 只接纳其中的 decisions。跨模块问题在提问前分成三类：[`SKILL.md:L28-L32`](https://github.com/wxitzxg/fore/blob/92c38f05b8382b261e2623fd387c85734343c6a6/skills/productivity/grilling/SKILL.md#L28-L32)。

| 类型 | 提案中的处理 |
| --- | --- |
| 其他模块如何工作的既有事实 | agent 查询，不问用户。 |
| 当前模块拥有的 local seam 决策 | 留在当前 session，例如消费哪个已有能力、在边界上采用什么假设。 |
| 会改变或扩展其他模块的决策 | 不在此处 grilling；立即询问是否在该模块 tracker 另开 issue。同意则创建，拒绝或无 tracker 则放入 out-of-scope list，当前设计只记录边界假设并继续。 |

提案还要求 out-of-scope list 增长时展示、结束时重述，且这些项目不阻塞 frontier。[`SKILL.md:L34-L38`](https://github.com/wxitzxg/fore/blob/92c38f05b8382b261e2623fd387c85734343c6a6/skills/productivity/grilling/SKILL.md#L34-L38)。

### 覆盖与空白

**它确实精确覆盖“其他模块事实 vs 当前模块 seam 决策 vs 改变其他模块”的分类。** 这是本次核查中最直接、最完整的已有设计。[`SKILL.md:L28-L34`](https://github.com/wxitzxg/fore/blob/92c38f05b8382b261e2623fd387c85734343c6a6/skills/productivity/grilling/SKILL.md#L28-L34)。

它没有解决：

- 优先级、排期、staffing、团队 ownership、business acceptance 等纵向 management decision；这些定义到 2026-11-17 的 `0c44ea3` 才进入当前分支的 `CONTEXT.md`。`CONTEXT.md:11-17`。
- 与模块无关但仍低价值的 conventional defaults 或 implementation details；#1112 的 `Assumed (override if wrong)` 是另一条未落地政策。[upstream #1112](https://github.com/mattpocock/skills/issues/1112)。
- 首次提问前统一的 scope-directed code exploration；它沿用“问题需要事实时再查”的机制。[`SKILL.md:L26-L32`](https://github.com/wxitzxg/fore/blob/92c38f05b8382b261e2623fd387c85734343c6a6/skills/productivity/grilling/SKILL.md#L26-L32)。
- 如何判断一个非代码需求问题与当前代码改造相关；它的边界单位是 requirement/module，没有进一步定义 requirement 相关性或 vertical authority。[`SKILL.md:L28-L32`](https://github.com/wxitzxg/fore/blob/92c38f05b8382b261e2623fd387c85734343c6a6/skills/productivity/grilling/SKILL.md#L28-L32)。

## 四、后续讨论真正需要决定的关键分叉

### 1. Scope 由谁命名，wrapper 与 primitive 如何交接

需要决定是由 primitive 在首次提问前自行命名唯一 requirement/module，还是由 wrapper 显式提供，primitive 只执行准入。前者对应 #21/#22，后者更符合 `wayfinder` 的 destination、`triage` 的 issue、`improve-codebase-architecture` 的 candidate 已有分工。直接入口 `grill-with-docs` 是当前最明显的空缺。[fore #21](https://github.com/wxitzxg/fore/issues/21)、`skills/engineering/grill-with-docs/SKILL.md:7-17`、`skills/engineering/wayfinder/SKILL.md:101-107,124-129`。

还需要明确 scope 是“一个 requirement”“一个 module”还是两者可同时成立，以及需求跨模块时由谁拥有 seam 两侧的决策。#22 把 requirement/module 写成二选一式边界，但没有给出复杂需求的 ownership 判定算法。[`SKILL.md:L28-L34`](https://github.com/wxitzxg/fore/blob/92c38f05b8382b261e2623fd387c85734343c6a6/skills/productivity/grilling/SKILL.md#L28-L34)。

### 2. 问题准入要增加哪些彼此独立的维度

当前只有 dependency readiness。后续至少要区分：

1. **Fact or decision**：能否从代码、环境或已有记录查出。当前已有规则，`skills/productivity/grilling/SKILL.md:22`。
2. **Task relevance**：答案是否改变当前 artifact 或交付物。#1112 把这个条件用于低价值问题过滤，但尚未采纳。[upstream #1112](https://github.com/mattpocock/skills/issues/1112)。
3. **Horizontal ownership**：当前模块决定、邻模块既有事实、当前模块 seam、修改邻模块。#22 已有完整分类。[PR #22](https://github.com/wxitzxg/fore/pull/22)。
4. **Vertical authority**：开发设计可以决定，还是 priority、schedule、staffing、business acceptance 等 management decision。当前 HEAD 只有抽象定义。`CONTEXT.md:11-17`。
5. **Defaultable decision**：没有合理默认值而必须问，还是有 sensible default、可以公开假设并允许否决。它与“所有 decisions 都问用户”的现行政策存在真实分叉。[upstream #1112](https://github.com/mattpocock/skills/issues/1112)、`skills/productivity/grilling/SKILL.md:22`。

不能用其中一维替代其他维度。例如“技术问题”可能属于当前模块且非常关键，也可能是邻模块事实或低价值默认值；“非代码问题”可能是当前需求的核心，也可能是管理决策。

### 3. 非代码需求与代码设计各自在哪一层合法

需要决定当前 session 的 artifact 和决策类型，而不是简单选择“只谈代码”或“只谈需求”。#362 说明技术架构、refactoring、seam、invariants 等讨论有合法且未被很好记录的需求；当前 `to-spec` 又同时包含 user stories、Implementation Decisions 和 Testing Decisions。[upstream #362](https://github.com/mattpocock/skills/issues/362)、`skills/engineering/to-spec/SKILL.md:23-69`。

因此，真正要判定的是“这个问题是否改变当前工作、是否由本 session 决定”，不是“它是不是非代码”或“它是不是 implementation detail”。#1112 对低价值 implementation details 的报告与 #362 对关键技术设计被稀释的报告必须同时成立。[upstream #1112](https://github.com/mattpocock/skills/issues/1112)、[upstream #362](https://github.com/mattpocock/skills/issues/362)。

### 4. 代码勘探是统一前置，还是保持按需触发

当前 primitive 选择按需 fact lookup；`triage` 和 `improve-codebase-architecture` 选择 grilling 前先探索。后续需要明确直接入口是否也要求 scope-directed reconnaissance，以及勘探深度如何随任务规模调整。`skills/productivity/grilling/SKILL.md:22`、`skills/engineering/triage/SKILL.md:68-76`、`skills/engineering/improve-codebase-architecture/SKILL.md:18-33`。

这不能仅靠“先读整个 repo”解决，因为 scope 本身可能尚不清楚，且 #1112 已报告问题数量和项目规模不成比例。需要决定的是勘探与问题准入的顺序，而不是把更多工具调用当成目标。[upstream #1112 comment](https://github.com/mattpocock/skills/issues/1112#issuecomment-6775669769)。

### 5. 越界项的统一处置语义

现有材料出现三种不同处置：

- 横向邻模块变更：#22 提议先问是否另开 issue，否则 park，并记录 seam assumption。[PR #22](https://github.com/wxitzxg/fore/pull/22)。
- 纵向未决 management decision：当前 `CONTEXT.md` 要求记为显式假设，而不是在本 session 决定。`CONTEXT.md:11-17`。
- 有 sensible default 的低价值决策：#1112 提议放入 `Assumed (override if wrong)`，不单独占用一问。[upstream #1112](https://github.com/mattpocock/skills/issues/1112)。

需要决定哪些项目应该另开 issue、哪些只需 out-of-scope list、哪些应成为 assumption，以及是否所有越界项都值得再问一次“是否开 issue”。否则修复一类低价值问题可能引入另一类流程性低价值问题。

### 6. Scope 定义存放在哪里，模块所有权从哪里获得

当前 `CONTEXT.md` 有横向和纵向术语，但只在当前分支，且 `setup` 把 `CONTEXT.md` 当 legacy domain doc；`GLOSSARY.md` 和现有 ADR 没有接替这套定义。后续需要先确定哪个文件是规范来源，以及 agent 在 grilling 前如何被保证读到它。`CONTEXT.md:3-21`、`skills/engineering/setup/SKILL.md:21-26`、`GLOSSARY.md:5-36`。

同时，`Architecture baseline` 的定义不是实际 baseline。跨模块分类要可执行，还需要知道目标项目的模块边界、职责、已有能力和限制；没有这些事实时，agent 应该把 ownership 当作待查事实、显式假设还是用户决策，也是一个必须单独决定的边界。`CONTEXT.md:19-21`。

## 最终回答

当前不是单纯“缺代码勘探”，也不能笼统归因于“wrapper 都没传 scope”。**现行 primitive 有 fact lookup，却没有任务、模块和决策权限的 admission；`grill-with-docs` 又没有补传这些边界。** 当前 HEAD 的 `CONTEXT.md` 已补上横向与纵向抽象定义，但未进入 `main`，也未接入技能流程。#21 是跨模块现象的直接真实报告，#1112 是低价值问题与 defaults 的直接真实报告，#362 是技术设计产物不匹配的直接真实报告；“代码可回答事实仍被询问”和“无关非代码需求问题”这两个精确现象，在本次核查的 issue 中没有直接报告，仍属于本次用户观察。

已有最针对性的未落地设计是 #22/`92c38f0` 的横向三分法；#1112 另有未采纳的默认假设分类，#362 另有未落地的技术设计 artifact 提案。后续关键不是立即再写一个技能，而是先决定 scope 来源、五类问题准入、非代码与技术设计的合法边界、勘探时机、越界项处置，以及规范与 architecture baseline 的存放和消费方式。

本调研未展开 Superpowers 对照，因为当前仓库规则、fork issue/PR 与 upstream 一手 issue 已足以定位上述缺口，额外比较不会直接回答这些分叉。
