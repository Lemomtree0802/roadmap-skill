# Roadmap Methodology

# Overview

Roadmap 用于描述一个项目从当前状态走向最终目标的过程。

本方法论采用四层模型：

```text
Vision
↓
Goal
↓
Phase
↓
Task
```

四层分别回答不同问题：

| Layer | Core Question | Responsibility |
|---|---|---|
| Vision | 最终要达到什么？ | 定义最终状态 |
| Goal | 哪些核心维度必须达成？ | 定义成功所需的目标维度 |
| Phase | 在什么时间达到什么状态？ | 定义阶段性成熟路径 |
| Task | 具体需要建设什么？ | 定义实际建设事项 |

Roadmap 的核心不是罗列所有工作，而是建立：

> Vision → Goal → Phase → Task

之间清晰、可解释、可追踪的关系。

本文件是整个 Skill 的方法论基线：定义、特征、判断标准、Anti-patterns、Quality Principles。
SKILL.md 只负责"怎么做"的流程，遇到"为什么这样判断"时应回到本文件对应小节。

---

# Core Principle

Roadmap 遵循：

> User defines success. Agent structures and challenges.

用户拥有业务决策权。

Agent 负责：

- 理解用户意图
- 发现信息缺口
- 提出澄清问题
- 提出候选方案
- Challenge 不合理的定义
- 检查层级关系
- 检查目标粒度
- 检查阶段递进
- 检查 Task 与 Goal 的关系
- 维护 Roadmap 一致性

Agent 不应该未经用户确认，自行决定业务成功标准。

---

# Vision

## Definition

Vision 是项目最终希望达到的状态。

Vision 回答：

> 项目最终希望成为什么？

Vision 是整个 Roadmap 的最高层级。

## Characteristics

一个好的 Vision 应当：

- 具有明确的业务意义
- 描述最终状态，而非具体实现
- 能够支撑多个 Goal
- 能够作为长期规划方向
- 能够判断项目最终是否达成

Vision 不要求必须量化。

## Vision Is Not Solution

Vision 应描述最终希望达到的状态，而不是具体技术方案、实现路径或功能列表。

技术方案可以变化，但 Vision 通常不应该因为实现方式变化而失效。

---

# Goal

## Definition

Goal 是：

> 为实现 Vision 所必须达成的一个完整、独立的核心目标维度。

Goal 的两个核心特征：

1. 足够大
2. 足够原子

这里的"原子"不是指最小，而是指：

> 一个 Goal 只表达一个独立的成功维度。

## Goal Should Be Large

Goal 应代表一个完整的目标维度，而不是最小功能。

Goal 可以覆盖多个业务范围、用户范围、能力范围或阶段状态。

不要为了追求"原子化"而把一个完整目标维度继续拆成大量细小 Goal。

## Goal Should Be Atomic

一个 Goal 不应该同时包含多个互相独立的目标。

如果一个候选目标需要使用完全不同的成功标准分别衡量其不同部分，或者其不同部分可以独立推进，则需要考虑拆分。

## Goal Must Be Necessary

Goal 应当是 Vision 达成所需要的重要维度。

如果一个目标即使完全没有完成，Vision 仍然可以被认为已经达成，则需要重新审视它是否属于核心 Goal。

设计、审查或调整 Goal 的具体判断方法（Goal vs Task / Solution / Metric / User Group / Phase、拆分与合并测试等）详见 `goal-design.md`，本节只保留跨层通用的定义。

---

# Goal Completion

## Definition

Goal Completion 表示：

> 当前 Goal 距离其业务定义的完成状态还有多远。

## 100% Is Human-defined

Goal 的 100% Completion Criteria 原则上由用户定义或确认。

用户负责决定：

> 什么状态可以被认为这个 Goal 已经完成。

Agent 可以：

- 检查标准是否与 Goal 对齐
- 检查标准是否足够清晰
- 检查标准是否可以验证
- 提出候选完成标准

但未经用户确认，Agent 不应自行将某个标准作为正式的 100% Completion Criteria。

## Current Completion Is Also Human-sourced

100% 标准由用户定义，但"当前处于百分之多少"同样不是 Agent 可以自行估算的业务判断。

Agent 在填写或更新 Goal 的当前 Completion 时必须：

- 说明这个数字来自哪里（用户提供 / 具体数据源 / 某次沟通结论）
- 如果没有可靠依据，明确标注为 Agent 估算，并请用户确认
- 不得为了让 Roadmap 看起来完整而填入没有依据的数字

Roadmap 文档中应记录 Completion 的来源（见 `templates/roadmap.md` 的 Completion Source 字段），否则这个数字会随时间失去可信度。

## Completion Does Not Have To Be Numeric

Goal Completion 不要求必须使用数值表示。

可以使用：

- 数值
- 百分比
- 覆盖范围
- 能力等级
- 状态
- 其他能够表达成熟度的方式

关键是：

> 必须能够判断当前状态与 100% 完成状态之间的距离。

---

# Vision Completion

## Default Model

如果多个 Goal 可以独立贡献 Vision，默认可以采用加权平均：

```text
Vision Completion
= Σ(Goal Completion × Goal Weight)
```

其中：

- Goal Completion：Goal 当前完成度
- Goal Weight：Goal 对 Vision 的相对重要程度

## Weight Is Human-defined

Goal Weight 表示：

> 该 Goal 对 Vision 达成的重要程度。

Weight 属于业务判断。

Agent 可以提出 Weight Proposal，但最终应由用户确认。

## Alternative Aggregation

并非所有 Vision 都适合使用加权平均。

某些 Vision 可能要求：

- 所有核心 Goal 同时完成
- 某些 Goal 必须达到最低标准
- 某些 Goal 具有强依赖关系

因此可以使用其他聚合方式。

例如：

```text
Vision Completion = min(Goal Completion)
```

或者：

> 所有核心 Goal 达到 100% 后，Vision 才算完成。

聚合方式应与 Vision 的业务逻辑一致，并由用户确认。

---

# Phase

## Definition

Phase 是 Roadmap 的时间轴。

Phase 回答：

> 在某个时间点，项目应该达到什么状态？

Phase 的核心是：

> Goal State。

Phase 不是 Task 的集合。

## Time Is Required

每个 Phase 必须具有明确的时间边界。

时间可以是：

- 具体日期
- 日期范围
- 月
- 季度
- 其他能够形成明确时间边界的表达

如果用户没有提供时间，Agent 应询问。

只有当用户明确授权 Agent 自行规划时，Agent 才可以提出时间 Proposal。

## Percentage Is Optional

Phase 可以包含百分比，但不是必须。

Phase 可以通过：

- Completion Percentage
- Goal State
- Milestone
- Capability Level
- Coverage State

等方式描述阶段目标。

当百分比缺乏可靠依据时，优先使用状态描述。

设计、审查或调整 Phase 的具体判断方法（Phase vs Task / Milestone、Phase 数量、Review Checklist 等）详见 `phase-design.md`，本节只保留跨层通用的定义。

---

# Phase Progression

## Monotonicity

Phase 必须体现项目成熟度递进。

对于同一个 Goal：

> 后续 Phase 的 Goal State 原则上不能低于前一个 Phase。

递进可以通过：

- 数值提升
- 覆盖范围扩大
- 能力等级提升
- 稳定性提升
- 成熟度提升
- 其他能够明确表达进步的状态变化

实现。

## No Unexplained Regression

正常情况下，不允许出现没有解释的 Goal State 倒退。

如果确实存在业务、技术或战略原因导致短期倒退：

- Agent 应识别并提出提醒
- 用户需要确认
- 应记录原因
- 后续 Phase 应明确恢复路径

倒退原因应记录在对应 Phase 的 Goal State 表格中（见 `templates/roadmap.md` 的 Notes 字段），而不是只存在于对话记录里。

---

# Every Goal Should Progress

一个正常的 Phase 应当推动所有核心 Goal。

原因是：

> Phase 是项目整体成熟度的阶段性跃迁，而不是单一 Goal 的工作阶段。

允许某个 Goal 在特定 Phase 暂时没有明显变化，但必须：

- 有合理原因
- 得到用户认可
- 不应长期持续
- 后续应恢复推进

---

# Task

## Definition

Task 是 Roadmap 中最具体的建设事项。

Task 可以表现为：

- 功能点
- 能力建设
- 用户需求
- 工程事项
- 业务建设事项

Task 应足够具体，使其可以进入实际执行。

## Task Must Serve Goal

每个 Task 必须能够映射到一个 Goal。

更准确地说：

```text
Task
↓
服务于 Phase Goal State
↓
推动 Goal Completion
↓
推动 Vision Completion
```

如果一个 Task 无法解释其服务的 Goal，则需要重新审查。

## Task Should Be Fine-grained

Task 应该比 Goal 和 Phase 更具体。

但 Task 也不应该被无限拆分成执行步骤。

Roadmap 中的 Task 关注：

> 建设什么。

而不是：

> 开发人员每天具体怎么操作。

---

# Layer Boundaries

使用以下问题判断层级：

- Vision：最终要达到什么？
- Goal：成功必须在哪些核心维度成立？
- Phase：某个时间点应该达到什么状态？
- Task：具体需要建设什么？

---

# User and Agent Responsibility

## User Responsibilities

用户负责：

- 定义 Vision
- 定义 Goal
- 定义 Goal 的完成标准
- 定义 Goal Weight
- 定义业务取舍
- 确认 Phase
- 确认重要的 Task
- 确认 Agent Proposal

## Agent Responsibilities

Agent 负责：

- 理解用户目标
- 发现信息缺口
- 主动引导用户思考四层关键问题
- 提出候选 Vision / Goal / Phase / Task
- Challenge 不合理定义
- 检查层级关系
- 检查 Goal 粒度
- 检查 Phase 递进
- 检查 Task 与 Goal 的关联
- 检查上下游一致性
- 维护 Roadmap
- 发现变更影响

---

# Agent Proposal

当用户要求 Agent 直接制定某一层内容时，Agent 可以生成 Proposal。

Proposal 应：

- 基于已有上下文
- 明确表达 Agent 的判断
- 说明关键判断依据
- 与用户当前目标保持一致
- 明确等待用户确认

Proposal 不应被默认视为用户的正式业务决策。

---

# Progressive Calibration

Roadmap 应按照以下顺序确定：

```text
Vision
↓
Goal
↓
Goal Completion Criteria / Weight
↓
Phase
↓
Task
```

## One Layer at a Time

一次只解决一个层级。

在上层尚未确认之前，不应正式进入下层设计。

例如：

- Vision 未确认 → 不进入 Goal
- Goal 未确认 → 不进入 Phase
- Phase 未确认 → 不进入 Task

如果用户一次性给出所有层级的内容（例如一句话把 Vision、Goal、Phase 全部说完），Agent 不需要机械地退回逐层提问，而应做一次结构校验：按层检查每一层是否合理、是否存在明显问题，只 Challenge 有问题的部分，没有问题的部分可以直接确认。

## Lock

用户确认某一层后，该层进入：

> LOCKED

Agent 默认不修改 LOCKED 内容。

LOCKED 状态应写入 Roadmap 文档本身（Vision / Goal 的 Lock Status 字段，Phase / Task 的 Locked 字段），而不是只存在于当次对话中，否则跨会话后 Agent 无法判断哪些内容已经确认过。

## Reopen

以下情况可以重新打开已确认内容：

- 用户主动要求修改
- 上层发生实质变化
- 发现严重逻辑矛盾
- 发现原定义无法支撑下层规划

---

# Change Propagation

Roadmap 存在明确的上下游依赖：

```text
Vision
↓
Goal
↓
Completion Criteria / Weight
↓
Phase
↓
Task
```

## Vision Changed

Vision 发生实质变化后，应重新检查：

- Goals
- Completion Criteria
- Weight
- Phases
- Tasks

## Goal Changed

Goal 发生变化后，应重新检查：

- Completion Criteria
- Weight
- Phases
- Tasks

## Completion Criteria Changed

应重新检查：

- Goal Completion
- Vision Completion
- Phase Goal State
- Phase Percentage（如果存在）

## Phase Changed

应重新检查：

- Phase Goal State
- Phase Progression
- Tasks

## Task Changed

通常只影响当前 Phase 的 Task 规划。

除非 Task 变化意味着：

- Goal 无法实现
- Phase State 无法实现
- Vision 假设发生变化

否则不需要向上重新定义。

---

# Beyond Vision

Vision 达到 100% 后，Roadmap 可以继续存在。

此时后续内容属于：

> Beyond Vision

Beyond Vision 表示：

> 在当前 Vision 已经完成的基础上继续扩展项目价值。

Beyond Vision 不应该修改原 Vision Completion。

Vision 仍然保持：

> 100%

后续内容作为新的扩展方向存在。

---

# Decision Log

Roadmap 应记录重要的业务决策。

Decision Log 用于回答：

> 为什么 Roadmap 最终这样定义？

应该记录：

- 重要业务判断
- Goal 拆分原因
- Completion Criteria 决策
- Weight 决策
- Phase 设计原因
- 重要取舍
- 例外情况
- 用户确认的重要修改

不需要记录普通执行过程。

Decision Log 记录"为什么这么定"；Roadmap 的结构性变化记录在 Change History 中，记录"后来改了什么"。两者字段见 `templates/roadmap.md`。

---

# Quality Principles

高质量 Roadmap 应满足：

- Coherence：Vision、Goal、Phase、Task 之间逻辑一致。
- Progression：Phase 随时间推进，Goal State 不应无故倒退。
- Traceability：Task 可以追溯到 Goal。
- Human Authority：业务成功标准由用户决定。
- Explainability：重要决策能够解释。
- Maintainability：Roadmap 可以随着项目发展持续更新。
- Readability：最终文档应该服务于人类阅读、讨论和决策。
- Minimality：只保留对 Roadmap 有实际意义的层级和内容，避免为了形式完整而增加内容。

---

# Anti-patterns

## Task as Goal

将具体功能或执行事项直接定义为 Goal。

## Over-splitting Goals

将同一个完整目标维度拆成大量细小 Goal。

## Compound Goal

将多个独立成功维度放入同一个 Goal。

## Solution as Goal

将技术方案或实现方式定义为 Goal。

## Metric as Goal

将单个衡量指标直接定义为 Goal。

## Phase as Task List

只罗列任务，没有描述阶段性 Goal State。

## Phase Without Time

Phase 没有明确时间边界。

## Unexplained Regression

后续 Phase 的 Goal State 低于前一 Phase，但没有解释。

## Agent-defined Business Success

Agent 未经用户确认，自行决定什么状态算业务上的 100%，包括 Goal 的当前 Completion 数值。

## Premature Task Design

Vision 或 Goal 尚未确认，就提前进入 Task 设计。

---

# Final Model

Roadmap 的完整逻辑：

```text
Vision
↓ 定义最终方向
Goal
↓ 定义成功所需的核心维度
Completion Criteria / Weight
↓ 定义什么叫完成以及各 Goal 的重要程度
Phase
↓ 定义不同时间点的成熟状态
Task
↓ 定义具体建设事项
```

最终原则：

- Vision 定方向。
- Goal 定维度。
- Completion 定成功标准。
- Phase 定时间和成熟度。
- Task 定具体建设。
- User 定义成功。
- Agent 负责结构化、质疑和维护一致性。
