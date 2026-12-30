# 调研：`grill`、`grill-me`、`grill-with-docs` 的区别

- 调研日期：2026-11-17
- 当前仓库：`/home/zxg/workspace/wxitzxg/fore`
- 当前 commit：`0c44ea3edbd6e2a55fd7b15fcf6314e5c6e02f99`
- 取证顺序：以各技能自己的 `SKILL.md` 和 `agents/openai.yaml` 为实际指令，以 `docs`、`guide`、`README.md` 为设计说明。`guide` 自己也要求在描述另一技能前先读其 `SKILL.md`，且文档明确说 router 是 secondary source，冲突时以 `SKILL.md` 为准。`skills/engineering/guide/SKILL.md:11`，`docs/engineering/guide.md:91`

## 结论

**当前仓库没有名为 `grill` 的独立 skill 或已注册命令；精确名称是 `grilling`。`grilling` 是可由模型自动调用、也可由用户直接调用的访谈 primitive；`grill-me` 是只委托给 `grilling` 的 user-invoked 薄入口；`grill-with-docs` 则组合 `grilling` 与 `domain-modeling`，并额外规定 closing classification 和后续分支。** `.claude-plugin/plugin.json:22-50`，`skills/productivity/grilling/SKILL.md:2-8`，`skills/productivity/grill-me/SKILL.md:2-7`，`skills/engineering/grill-with-docs/SKILL.md:2-17`，`.agents/invocation.md:5-10`

**已经在代码 repo 中做需求分析时很少使用 `grill-me`，完全符合当前设计预期。** `guide` 把 `grill-with-docs` 设为有 working directory 时的默认主流程入口，并明确说此时它因留下 paper trail 而是更好的选择；`grill-me` 的默认路由是没有 working directory 的计划、设计、写作或其他主题。`skills/engineering/guide/SKILL.md:19`，`skills/engineering/guide/SKILL.md:87-92`

这不表示 `grill-me` 更低级或没有必要。它与 `grill-with-docs` 使用同一个访谈 primitive，独立价值是 portable、stateless、无 repo 假设、主题不限于软件，而不是访谈能力较弱。`docs/productivity/grill-me.md:66-72`，`docs/productivity/grilling.md:76-78`

## 1. 名称与调用入口

### 没有独立的 `grill`

Plugin manifest 注册了 `grilling`、`grill-me`、`grill-with-docs`，没有 `grill`。`grilling` 的 description 会让模型在任何 “grill” trigger phrase 下考虑调用它，所以口语里的 “grill 一下”通常是在触发 `grilling` 访谈，不是在调用另一个同名技能。`.claude-plugin/plugin.json:22-50`，`skills/productivity/grilling/SKILL.md:2-3`

| 名称 | 谁可以调用 | 实际入口与定位 |
| --- | --- | --- |
| `grilling` | model 或 user | 没有 `disable-model-invocation` 或 `allow_implicit_invocation: false`，按仓库约定属于 model-invoked。用户也可直接输入 `/grilling`，得到没有 wrapper 的 plain interview。`skills/productivity/grilling/SKILL.md:1-4`，`skills/productivity/grilling/agents/openai.yaml:1-4`，`.agents/invocation.md:5-10`，`docs/productivity/grilling.md:7-11` |
| `grill-me` | 仅 user | Claude Code 与 Codex 配置都禁止模型自行调用；用户输入 `/grill-me`。`skills/productivity/grill-me/SKILL.md:1-5`，`skills/productivity/grill-me/agents/openai.yaml:1-5`，`docs/productivity/grill-me.md:7-10` |
| `grill-with-docs` | 仅 user | 两种 harness 的配置同样禁止模型自行调用；用户输入 `/grill-with-docs`。`skills/engineering/grill-with-docs/SKILL.md:1-5`，`skills/engineering/grill-with-docs/agents/openai.yaml:1-5`，`docs/engineering/grill-with-docs.md:7-10` |

`grilling` 的 primitive 定位是复用访谈机制，而不是只能供其他技能内部调用。文档同时明确列出用户直接运行它的方式，以及 `grill-me`、`grill-with-docs` 两个人工入口。`docs/productivity/grilling.md:9-19`，`docs/productivity/grilling.md:76-78`

## 2. 各技能的实际指令

### `grilling`：唯一的访谈机制本体

`SKILL.md` 实际要求：

1. 把主题映射成 design tree，持续访谈到 shared understanding。`skills/productivity/grilling/SKILL.md:6`
2. 每次只问一个 frontier question，给出推荐答案，等待用户回答，不能批量提问。`skills/productivity/grilling/SKILL.md:8`
3. 使用 `❓` 标题和 `➡️` 推荐答案格式；当前工作区还要求问题措辞使用户回答 “yes” 即接受推荐。`skills/productivity/grilling/SKILL.md:10-18`
4. 每个答案都会重算 frontier，依赖未决答案的问题必须稍后再问。`skills/productivity/grilling/SKILL.md:20`
5. 环境事实由 agent 查找，必要时启动 fresh-context subagent，不把可查事实推给用户；决策则必须由用户回答。`skills/productivity/grilling/SKILL.md:22`
6. frontier 为空后仍需用户确认 shared understanding，确认前不能据访谈结果行动。`skills/productivity/grilling/SKILL.md:24`

它没有规定写文件、生成 spec、closing classification 或自动进入实现流程，也没有要求开场全面扫描代码库。直接调用它，得到的就是这套访谈循环，不应把 wrapper 的文档或路由行为算到它身上。`skills/productivity/grilling/SKILL.md:6-24`，`docs/productivity/grilling.md:11-19`

### `grill-me`：只有一行实质委托的薄包装

除 frontmatter 外，它的全部指令是 `Call the Skill tool with "grilling"`。因此它确实只是 `grilling` 的人工调用入口，没有第二套访谈算法，也没有自己的 closing classification 或后续分支。`skills/productivity/grill-me/SKILL.md:1-8`

需要区分文档契约与指令字面保证：

- **Stateless、无文件产物**是文档的明确定位：不写文件、不留下 workspace，结果留在对话和用户理解中。`docs/productivity/grill-me.md:3-5`，`docs/productivity/grill-me.md:66-70`
- 实际 `grill-me/SKILL.md` 只委托 `grilling`，两者都没有写文件步骤；但它们也没有一句独立的 “never write any file” 硬性禁令。因此可以准确说“设计上 stateless，指令未安排文件产物”，不宜进一步声称存在防止任何文件写入的技术保证。`skills/productivity/grill-me/SKILL.md:7`，`skills/productivity/grilling/SKILL.md:6-24`
- “在 fresh conversation 开始”是 docs 的使用建议，不是 `grill-me/SKILL.md` 中的前置检查。`docs/productivity/grill-me.md:9`，`skills/productivity/grill-me/SKILL.md:7`

它特别适合尚未成形的 loose idea，而不只是已有完整计划的复核。文档列出的典型主题包括 feature、product direction、business call、piece of writing，以及任何没有 repo、主题甚至不是软件的决定。已经能精确描述方案时，文档反而认为不必再 grill。`docs/productivity/grill-me.md:3-17`，`docs/productivity/grill-me.md:66-72`

如果最后确实形成软件工作，docs 建议保留同一对话并手动交给 `to-spec`，这是可选后续，不是 `grill-me` 自己的自动收尾。`docs/productivity/grill-me.md:60-61`，`docs/productivity/grill-me.md:72`

### `grill-with-docs`：组合两个 primitive，并增加显式收尾

它的第一条实质指令是分两次调用 Skill tool，加载 `grilling` 和 `domain-modeling`。所以它不是在 `grill-me` 上再包一层，也不是重新实现访谈，而是直接组合两个 model-invoked skills。两次调用是为了每个 Skill call 加载一个技能，原文没有规定必须完整结束一个技能后才加载另一个。`skills/engineering/grill-with-docs/SKILL.md:7`，`.agents/invocation.md:14-22`

写文档的职责来自被加载的 `domain-modeling`，不是 `grill-with-docs` 自己另有一套格式指令：

- 术语解决后，agent 立即更新对应 `GLOSSARY.md`，不能批量拖到结尾；文件只在有内容时 lazy create。`skills/engineering/domain-modeling/SKILL.md:40`，`skills/engineering/domain-modeling/SKILL.md:60-64`
- 单 context 默认写根目录 `GLOSSARY.md` 和 `docs/adr/`；存在 `GLOSSARY-MAP.md` 时按 map 写各 context 的 glossary 和 ADR。`skills/engineering/domain-modeling/SKILL.md:10-40`
- ADR 的实际指令是仅在 **hard to reverse、surprising without context、real trade-off** 三项全部满足时 **offer to create**，不是每个决定都自动写，也不是满足三项就保证无需确认地落盘。`skills/engineering/domain-modeling/SKILL.md:66-74`
- `GLOSSARY.md` 只收词汇，不收 implementation details、spec 或 scratch notes。普通决定若没有形成 ADR，并不会因此自动变成另一份完整规格文档。`skills/engineering/domain-modeling/SKILL.md:60-74`，`docs/engineering/grill-with-docs.md:29-39`

它的 closing classification 是自身 `SKILL.md` 的明确指令：

| Classification | 实际收尾 |
| --- | --- |
| **Decision** | 结论已在会话中落为 ADR 或 `CONTEXT.md` update 时，指向该记录，告知不需要 `/to-spec`，然后停止。这里识别的是已经发生的记录，不是新增一个自动写 `CONTEXT.md` 的步骤。`skills/engineering/grill-with-docs/SKILL.md:11-13` |
| **Small change** | 对可在当前 context window 完成的小改动，带理由推荐 `/implement`。`skills/engineering/grill-with-docs/SKILL.md:14` |
| **Multi-session build** | 每次只打印一个人工 prompt，先 `/to-spec`，再 `/to-tickets`；提醒在清空 context 前完成两者，因为 `/to-spec` 会综合当前对话；不得自行串联调用。`skills/engineering/grill-with-docs/SKILL.md:15` |

Agent 必须说明分类理由，用户可以推翻分类；`/implement` 与 `/to-spec` 之间由用户显式选择，agent 只能推荐并等待，不能自行进入任一路径。`skills/engineering/grill-with-docs/SKILL.md:11-17`

## 3. 六维对比

| 维度 | `grilling` | `grill-me` | `grill-with-docs` |
| --- | --- | --- | --- |
| **入口** | `/grilling` 可由用户直接输入，也可由模型根据 trigger 自动调用。`skills/productivity/grilling/SKILL.md:1-4`，`docs/productivity/grilling.md:7-11` | 只能由用户输入 `/grill-me`，随后调用 `grilling`。`skills/productivity/grill-me/SKILL.md:2-7`，`skills/productivity/grill-me/agents/openai.yaml:4-5` | 只能由用户输入 `/grill-with-docs`，随后分别调用 `grilling` 与 `domain-modeling`。`skills/engineering/grill-with-docs/SKILL.md:2-7`，`skills/engineering/grill-with-docs/agents/openai.yaml:4-5` |
| **访谈机制** | design tree、frontier、一次一问、推荐答案、事实与决策分离、末尾确认。`skills/productivity/grilling/SKILL.md:6-24` | 完全复用 `grilling`，没有额外访谈规则。`skills/productivity/grill-me/SKILL.md:7` | 核心访谈仍来自 `grilling`；`domain-modeling` 另外要求挑战模糊术语、用具体场景探测边界，并在用户陈述运行机制时对照代码。`skills/engineering/grill-with-docs/SKILL.md:7`，`skills/engineering/domain-modeling/SKILL.md:42-58` |
| **代码库上下文** | 没有全面读库步骤；只在问题需要环境事实时自行查找，可派 fresh-context subagent。`skills/productivity/grilling/SKILL.md:22` | 与 primitive 相同，没有专门 codebase alignment 指令；docs 的推荐场景是无 repo 或主题不为代码。`skills/productivity/grill-me/SKILL.md:7`，`docs/productivity/grill-me.md:13-17` | 文档宣称 reads code / codebase alignment；实际依据是 `grilling` 的按需事实查找，加上 `domain-modeling` 在用户陈述现状时检查代码是否一致。没有“先完整扫描整个 repo”的明确保证。`docs/productivity/grill-me.md:15-16`，`skills/engineering/domain-modeling/SKILL.md:56-58`，`skills/productivity/grilling/SKILL.md:22` |
| **产物** | 指令规定的是对话中的 shared understanding，未规定文件产物。`skills/productivity/grilling/SKILL.md:6-24` | 文档定义为 stateless、不写文件；实际 wrapper 没有新增任何文件步骤。`docs/productivity/grill-me.md:5`，`skills/productivity/grill-me/SKILL.md:7` | 术语即时写入 `GLOSSARY.md`；符合三 gates 的决策由 agent 提议写 ADR；其他决定主要留在对话。不是每次都会同时产生 glossary 和 ADR，也不会自动产生完整 spec。`skills/engineering/domain-modeling/SKILL.md:40-74`，`docs/engineering/grill-with-docs.md:31-39` |
| **后续流程** | frontier 清空且用户确认后停止等待，不自动行动；没有自己的 build-flow 分流。`skills/productivity/grilling/SKILL.md:24` | 指令只继承 `grilling` 的结束条件；docs 另建议软件结果可在同一对话手动接 `/to-spec`，不是自动链接。`skills/productivity/grill-me/SKILL.md:7`，`docs/productivity/grill-me.md:60-61` | 显式分为 Decision 停止、Small change 推荐 `/implement`、Multi-session build 人工 `/to-spec` 后 `/to-tickets`；用户决定分支，绝不自动进入实现或 spec。`skills/engineering/grill-with-docs/SKILL.md:9-17` |
| **典型使用时机** | 只要裸访谈，或其他技能需要复用访谈 primitive；用户说 “grill” 也可能让模型自动选中它。`skills/productivity/grilling/SKILL.md:3`，`docs/productivity/grilling.md:11-19` | loose idea 的早期，无 working directory、非代码、写作、商业决定，或明确需要不留下本地文档的可移植访谈。`docs/productivity/grill-me.md:3-17`，`docs/productivity/grill-me.md:66-72` | 在 repo 中开始一个单次会话可澄清的 change，计划和领域词汇仍模糊；也可面向没有领域文档的现有 repo 本身。`docs/engineering/grill-with-docs.md:11-21`，`docs/engineering/grill-with-docs.md:69-70` |

## 4. 为什么 repo 内少用 `grill-me` 是设计预期

`guide` 的路由不是按技能能力强弱排序，而是先问有没有 working directory：

- 有 working directory：默认 `/grill-with-docs`，因为同一个访谈之外还能保留 `GLOSSARY.md` 和 ADR paper trail，并进入主 build flow。`skills/engineering/guide/SKILL.md:15-25`
- 没有 working directory：用 `/grill-me`，主题可以是 plan、design、writing 或其他无 repo 事项。`skills/engineering/guide/SKILL.md:87-92`
- 只想直接运行 primitive：用 `/grilling`，不带 wrapper。`skills/engineering/guide/SKILL.md:92`

因此，在典型 coding-agent 使用场景中，用户本来就在 repo 内做需求分析，`grill-me` 较少出现是入口分工的结果，不是它被弃用，也不是它只能处理“简单”问题。它处理非代码主题的广度反而更大；`grill-with-docs` 增加的是 repo 内的领域建模、持久化和流程收尾。`docs/productivity/grill-me.md:66-72`，`docs/engineering/grill-with-docs.md:88-96`

`grill-me` 的 “Anything, anywhere” 意味着它并非在 repo 中不能运行。只是当前 router 在 repo 场景默认优先 paper trail；若用户有意选择 stateless 访谈，这是不同的产物偏好，不是访谈质量降级。`docs/productivity/grill-me.md:13-16`，`skills/engineering/guide/SKILL.md:91-92`

## 5. 文档宣称与实际指令的差异

### 5.1 “会读代码、对齐 codebase”不是全面代码审查保证

Docs 多次把 `grill-with-docs` 描述为 “reads your code” 或 “codebase to align against”。实际组合指令确实支持代码对照，但触发点是：用户陈述某事如何工作时，`domain-modeling` 检查代码是否同意；事实需要时，`grilling` 自行查环境。两者都没有明确要求会话开始先读完整个代码库，也没有保证所有相关模块都会被发现。`docs/productivity/grill-me.md:15-16`，`docs/engineering/grill-with-docs.md:69-70`，`skills/engineering/domain-modeling/SKILL.md:56-58`，`skills/productivity/grilling/SKILL.md:22`

### 5.2 “通过三 gates 就写 ADR”应精确理解为“提议创建”

`grill-with-docs` docs 的概览容易读成术语和 ADR 都会自动落盘，但 `domain-modeling/SKILL.md` 对 ADR 的原文是 `Only offer to create an ADR when all three are true`。Glossary 的即时更新是明确指令，ADR 则是满足条件后的 offer，二者不能等同。`docs/engineering/grill-with-docs.md:3-5`，`skills/engineering/domain-modeling/SKILL.md:60-74`，`docs/engineering/domain-modeling.md:31-42`

### 5.3 `grill-me` 的 stateless 和 fresh conversation 是文档契约，不是 wrapper 自检逻辑

`grill-me` 的实际技能体只有一行委托，没有检查当前目录、检查是否 fresh conversation、阻止写文件或清理 workspace 的逻辑。Stateless、不写文件、建议 fresh conversation 都来自 docs 的使用契约；可确认的是组合后的指令没有文件产出步骤，不应虚构额外运行时保证。`skills/productivity/grill-me/SKILL.md:1-8`，`docs/productivity/grill-me.md:5-10`

### 5.4 当前 `grilling` 的推荐答案措辞与 docs 有一处直接冲突

当前 `grilling/SKILL.md` 要求问题措辞使用户回答 “yes” 就接受推荐答案；`grilling.md` 却仍说推荐有时会反对问题的措辞，此时应回答 “no”。按本仓库的 source precedence，应以当前 `SKILL.md` 的 “yes 接受推荐”为准，docs 这段已不同步。`skills/productivity/grilling/SKILL.md:18`，`docs/productivity/grilling.md:27`，`docs/engineering/guide.md:91`

### 5.5 加载依赖是明确指令，但 docs 记录了实际加载失败

两个 wrapper 都依赖其他技能存在，且文档记录模型可能只加载 `grilling`、漏掉 `domain-modeling`，从而有访谈却没有 paper trail。这属于 docs 报告的已知运行问题，不应把“调用了入口”当作“两个依赖必然成功加载”的保证。`docs/productivity/grilling.md:60-64`，`docs/engineering/grill-with-docs.md:60-64`

## 6. 当前工作区与本机 fore 0.3.0 缓存

当前 manifest 版本仍为 `0.3.0`，缓存位于 `/home/zxg/.claude/plugins/cache/wxitzxg/fore/0.3.0`。`.claude-plugin/plugin.json:2-4`

逐项 diff 后，`grill-me`、`grill-with-docs`、`domain-modeling` 的技能体与 invocation 配置，以及三者 docs 和 plugin manifest，在工作区与缓存之间没有会改变本文入口选择和产物结论的差异。

与本回答有关的实质差异只有当前 `grilling/SKILL.md` 新增两点：

1. 新增 “yes” 接受推荐答案的措辞要求，见当前 `skills/productivity/grilling/SKILL.md:18`；缓存 `/home/zxg/.claude/plugins/cache/wxitzxg/fore/0.3.0/skills/productivity/grilling/SKILL.md:15-18` 没有此句。
2. 事实查找 subagent 在当前版本必须使用 fresh context window，见当前 `skills/productivity/grilling/SKILL.md:22`；缓存 `/home/zxg/.claude/plugins/cache/wxitzxg/fore/0.3.0/skills/productivity/grilling/SKILL.md:20` 只说 dispatch a sub-agent。

这解释了 5.4 的文档冲突：缓存版尚未有 “yes” 规则，当前工作区已有。它不改变三个入口的选择规则，但会改变实际访谈时推荐答案的应答约定。

## 最实用的选择规则

1. **只要裸访谈，或希望模型在 “grill” 类请求下自动复用访谈：用 `grilling`。不要寻找不存在的独立 `/grill`。** `docs/productivity/grilling.md:7-19`
2. **没有 repo、讨论非代码或纯想法，并且不想留下本地文档：用 `grill-me`。** `docs/productivity/grill-me.md:13-17`，`docs/productivity/grill-me.md:66-72`
3. **已经在 repo 中做需求分析，希望对照代码、沉淀词汇与合格 ADR，并明确接 `/implement` 或 `/to-spec` 分支：用 `grill-with-docs`。** `skills/engineering/guide/SKILL.md:19-25`，`skills/engineering/grill-with-docs/SKILL.md:7-17`
4. **问题大到单次会话装不下时，三者之间的选择不再是重点，当前 router 会改荐 `wayfinder`。** `docs/engineering/grill-with-docs.md:11-21`，`skills/engineering/guide/SKILL.md:58-60`
