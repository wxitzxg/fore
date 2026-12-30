# 调研：Superpowers 6.3.0 brainstorming 是否包含代码层面讨论

- 调研日期：2026-11-17
- 调研问题：`brainstorming` 是否只有需求讨论，还是也讨论代码架构、模块、数据流、接口、文件与测试，以及它同 `writing-plans` 的边界。
- 调研方法：以本机 6.3.0 原始技能文件为主，逐行对照官方仓库固定 commit 的原文，未采用博客或二手总结。

## 结论

**有，而且覆盖得很明确。** `brainstorming` 不只讨论需求，还要求讨论代码架构、组件、数据流、错误处理、测试、单元边界、接口、依赖、文件职责以及现有代码结构。bounded 路径的短设计也明确包括 `approach, files touched, testing`。[B:L87-L92](https://github.com/obra/superpowers/blob/b36e0829c6d0140e93cfef2ca599b1b07d4a7797/skills/brainstorming/SKILL.md#L87-L92)、[B:L181-L200](https://github.com/obra/superpowers/blob/b36e0829c6d0140e93cfef2ca599b1b07d4a7797/skills/brainstorming/SKILL.md#L181-L200)

更准确的划分是：需求与代码设计讨论都在 `brainstorming`；architectural 路径把批准后的 spec 交给 `writing-plans`，后者再展开 exact paths、exact signatures、具体测试代码、实现步骤、运行命令与 commit。bounded 路径批准后直接进入正常开发流程，不写 plan document。[B:L149-L154](https://github.com/obra/superpowers/blob/b36e0829c6d0140e93cfef2ca599b1b07d4a7797/skills/brainstorming/SKILL.md#L149-L154)、[P:L82-L129](https://github.com/obra/superpowers/blob/b36e0829c6d0140e93cfef2ca599b1b07d4a7797/skills/writing-plans/SKILL.md#L82-L129)

## 第一方来源与版本核验

| 代号 | 本机 primary source | 官方固定版本 primary source |
| --- | --- | --- |
| B | `/home/zxg/.claude/plugins/cache/superpowers-marketplace/superpowers/6.3.0/skills/brainstorming/SKILL.md` | [obra/superpowers，commit `b36e0829c6d0140e93cfef2ca599b1b07d4a7797`，`skills/brainstorming/SKILL.md`](https://github.com/obra/superpowers/blob/b36e0829c6d0140e93cfef2ca599b1b07d4a7797/skills/brainstorming/SKILL.md) |
| P | `/home/zxg/.claude/plugins/cache/superpowers-marketplace/superpowers/6.3.0/skills/writing-plans/SKILL.md` | [同 commit，`skills/writing-plans/SKILL.md`](https://github.com/obra/superpowers/blob/b36e0829c6d0140e93cfef2ca599b1b07d4a7797/skills/writing-plans/SKILL.md) |

本机插件 manifest 声明版本 `6.3.0`，仓库为 `https://github.com/obra/superpowers`。官方 [`v6.3.0` release](https://github.com/obra/superpowers/releases/tag/v6.3.0) 对应 commit [`b36e0829c6d0140e93cfef2ca599b1b07d4a7797`](https://github.com/obra/superpowers/commit/b36e0829c6d0140e93cfef2ca599b1b07d4a7797)。本机 B、P 与官方固定 commit 原文逐字节一致，因此本文行号同时适用于本机和官方文件。所有官方链接固定到 commit，不使用会变化的 `main`。

## brainstorming 自身覆盖的代码层次

| 层次 | 原文要求与判断 | Source |
| --- | --- | --- |
| 需求讨论 | `Understanding the idea` 聚焦 `purpose, constraints, success criteria`。这是需求层，但不是技能的全部。 | [B:L164-L173](https://github.com/obra/superpowers/blob/b36e0829c6d0140e93cfef2ca599b1b07d4a7797/skills/brainstorming/SKILL.md#L164-L173) |
| 架构、组件、数据流、错误处理、测试 | `Presenting the design` 逐项列出 `architecture, components, data flow, error handling, testing`，所以这些都是 brainstorming 自身的正式设计内容。 | [B:L181-L187](https://github.com/obra/superpowers/blob/b36e0829c6d0140e93cfef2ca599b1b07d4a7797/skills/brainstorming/SKILL.md#L181-L187) |
| 模块边界与接口 | 每个 unit 应有单一清晰职责，通过 well-defined interfaces 通信，可独立理解和测试；还要回答用途、使用方式、依赖，以及 internals 变化是否会破坏 consumers。这已经是代码模块与接口设计。 | [B:L189-L194](https://github.com/obra/superpowers/blob/b36e0829c6d0140e93cfef2ca599b1b07d4a7797/skills/brainstorming/SKILL.md#L189-L194) |
| 文件与测试 | bounded 的短设计明确要求 `approach, files touched, testing`。architectural 的单元设计还指出，文件过大通常表示职责过多，focused files 更可靠。 | [B:L87-L92](https://github.com/obra/superpowers/blob/b36e0829c6d0140e93cfef2ca599b1b07d4a7797/skills/brainstorming/SKILL.md#L87-L92)、[B:L189-L194](https://github.com/obra/superpowers/blob/b36e0829c6d0140e93cfef2ca599b1b07d4a7797/skills/brainstorming/SKILL.md#L189-L194) |
| 现有代码结构 | 先探索 current structure 并遵循 existing patterns。现有问题影响当前工作时，把 targeted improvements 纳入设计，但不做无关重构。 | [B:L196-L200](https://github.com/obra/superpowers/blob/b36e0829c6d0140e93cfef2ca599b1b07d4a7797/skills/brainstorming/SKILL.md#L196-L200) |

## 三条路径中的代码讨论深度

### Bounded

Bounded 是对当前 repo 已有代码的 well-scoped change，例如 new flag、small endpoint、one-file fix。判定关键是现有 flow 必须在 repo 中可读，不是任务听起来简单。[B:L35-L44](https://github.com/obra/superpowers/blob/b36e0829c6d0140e93cfef2ca599b1b07d4a7797/skills/brainstorming/SKILL.md#L35-L44)

它要求：

1. 检查 `files, docs, recent commits`。
2. 一次只问一个关键问题。
3. 在聊天中给出短设计，包含 `approach, files touched, testing`。
4. 用户明确批准后才实现，不写 spec file 或 implementation plan document。[B:L87-L92](https://github.com/obra/superpowers/blob/b36e0829c6d0140e93cfef2ca599b1b07d4a7797/skills/brainstorming/SKILL.md#L87-L92)

所以 bounded 不是“不做代码设计”，而是“代码设计产物短，不另写文档”。

### Architectural

Architectural 包括新项目、新 subsystem、重组 components 的连接方式、修改其他代码依赖的 interfaces。分类条件本身就包含代码结构与接口影响。[B:L45-L48](https://github.com/obra/superpowers/blob/b36e0829c6d0140e93cfef2ca599b1b07d4a7797/skills/brainstorming/SKILL.md#L45-L48)

它要求：

1. 检查 `files, docs, recent commits`。
2. 讨论目的、约束和成功标准。
3. 提出 2-3 个 approaches，说明 trade-offs，先给推荐项与理由。
4. 分节展示设计，逐节确认，覆盖 architecture、components、data flow、error handling、testing。
5. 写出 design spec，自审并由用户审阅。
6. 用户批准后进入 `writing-plans`。[B:L94-L103](https://github.com/obra/superpowers/blob/b36e0829c6d0140e93cfef2ca599b1b07d4a7797/skills/brainstorming/SKILL.md#L94-L103)、[B:L174-L187](https://github.com/obra/superpowers/blob/b36e0829c6d0140e93cfef2ca599b1b07d4a7797/skills/brainstorming/SKILL.md#L174-L187)

### Spike

Spike 的产物是答案，不是保留代码。它只要求提出问题和 probe plan，得到同意后以尽可能低的成本调查。代码若产生，保持 throwaway 标记。[B:L29-L34](https://github.com/obra/superpowers/blob/b36e0829c6d0140e93cfef2ca599b1b07d4a7797/skills/brainstorming/SKILL.md#L29-L34)

## Approval gate 与代码讨论的关系

1. 全局 `HARD-GATE` 禁止在告知人类意图并获得批准前调用 implementation skill、写代码、建 scaffold 或采取其他 implementation action，适用于每条路径。[B:L14-L20](https://github.com/obra/superpowers/blob/b36e0829c6d0140e93cfef2ca599b1b07d4a7797/skills/brainstorming/SKILL.md#L14-L20)
2. Bounded 的短设计也必须得到明确同意，展示设计后必须停止等待，不能一边展示一边开始。简化的是设计产物，不是审批要求。[B:L41-L44](https://github.com/obra/superpowers/blob/b36e0829c6d0140e93cfef2ca599b1b07d4a7797/skills/brainstorming/SKILL.md#L41-L44)、[B:L54-L61](https://github.com/obra/superpowers/blob/b36e0829c6d0140e93cfef2ca599b1b07d4a7797/skills/brainstorming/SKILL.md#L54-L61)
3. Architectural 除了逐节确认设计，还要完成书面 spec、自审和用户书面 spec review。只有用户批准 spec 后，才进入 implementation plan。[B:L94-L103](https://github.com/obra/superpowers/blob/b36e0829c6d0140e93cfef2ca599b1b07d4a7797/skills/brainstorming/SKILL.md#L94-L103)、[B:L221-L226](https://github.com/obra/superpowers/blob/b36e0829c6d0140e93cfef2ca599b1b07d4a7797/skills/brainstorming/SKILL.md#L221-L226)

因此，`brainstorming` 的关键机制不是单纯多问问题，而是：**先调查真实代码，再形成具体代码设计，用户批准设计后才允许实现。**

## 与 writing-plans 的精确边界

| 问题 | brainstorming | writing-plans |
| --- | --- | --- |
| 主要产物 | bounded 是聊天中的短设计；architectural 是已批准 design spec。[B:L35-L48](https://github.com/obra/superpowers/blob/b36e0829c6d0140e93cfef2ca599b1b07d4a7797/skills/brainstorming/SKILL.md#L35-L48) | 详细 implementation plan，并引用它实现的 spec。[P:L54-L80](https://github.com/obra/superpowers/blob/b36e0829c6d0140e93cfef2ca599b1b07d4a7797/skills/writing-plans/SKILL.md#L54-L80) |
| 文件与接口粒度 | bounded 说 files touched；architectural 讨论 units、interfaces、dependencies、文件职责。[B:L87-L92](https://github.com/obra/superpowers/blob/b36e0829c6d0140e93cfef2ca599b1b07d4a7797/skills/brainstorming/SKILL.md#L87-L92)、[B:L189-L194](https://github.com/obra/superpowers/blob/b36e0829c6d0140e93cfef2ca599b1b07d4a7797/skills/brainstorming/SKILL.md#L189-L194) | 列出 Create、Modify、Test 的 exact paths，Interfaces 精确到 function names、parameter 和 return types。[P:L82-L97](https://github.com/obra/superpowers/blob/b36e0829c6d0140e93cfef2ca599b1b07d4a7797/skills/writing-plans/SKILL.md#L82-L97) |
| 测试与实现粒度 | 设计覆盖 testing，bounded 短设计也要说 testing，但未要求逐条实施脚本。[B:L181-L187](https://github.com/obra/superpowers/blob/b36e0829c6d0140e93cfef2ca599b1b07d4a7797/skills/brainstorming/SKILL.md#L181-L187) | 每个 task 展开 failing test、运行并预期失败、minimal implementation、运行并预期通过、commit，代码步骤必须给出实际内容。[P:L98-L139](https://github.com/obra/superpowers/blob/b36e0829c6d0140e93cfef2ca599b1b07d4a7797/skills/writing-plans/SKILL.md#L98-L139) |

边界不是绝对互不重叠。`writing-plans` 的 `File Structure` 也会设计 unit boundaries 与 well-defined interfaces，并明确说这是 decomposition decisions 被锁定的位置。差别在于 `brainstorming` 先形成和验证设计，`writing-plans` 再把文件分解及跨 task 接口固定为可执行计划。[P:L25-L34](https://github.com/obra/superpowers/blob/b36e0829c6d0140e93cfef2ca599b1b07d4a7797/skills/writing-plans/SKILL.md#L25-L34)

## 最终回答

**有代码层面的讨论，而且是 `brainstorming` 自己明确要求的内容。** 它覆盖代码勘探、方案权衡、架构、组件、接口、数据流、错误处理、文件职责和测试，并要求用户批准设计。它只是把 architectural 的详细 implementation plan 交给 `writing-plans`，并没有把代码设计排除在头脑风暴之外。[B:L181-L200](https://github.com/obra/superpowers/blob/b36e0829c6d0140e93cfef2ca599b1b07d4a7797/skills/brainstorming/SKILL.md#L181-L200)、[B:L228-L231](https://github.com/obra/superpowers/blob/b36e0829c6d0140e93cfef2ca599b1b07d4a7797/skills/brainstorming/SKILL.md#L228-L231)
