# Roadmap Examples

本文用于展示 Roadmap 方法论在实际场景中的使用方式。

本文件是整个 Roadmap Skill 中唯一集中存放具体案例的 Reference。

其他 Reference 负责定义规则，本文件负责展示：

- 正确的层级关系
- Agent 与用户的协作方式
- Vision / Goal / Phase / Task 的设计过程
- Agent Challenge
- 用户校准
- 上下游变更
- Phase 递进
- Beyond Vision

最终 Roadmap 的文档格式请使用 `templates/roadmap.md`。

各标题均为描述性文字，不使用序号。其他文件引用本文件案例时统一使用标题文字（例如"Example: Goal Changes"），不使用行号或序号，避免增删案例后引用失效。

## Index

- Example: Complete Roadmap Walkthrough
- Example: Phase Design Walkthrough
- Example: User Defines Vision
- Example: Agent Proposes Goals
- Example: Agent Challenges Goal
- Example: User Defines Goal
- Example: User Defines Completion
- Example: User Says "帮我定一版"
- Example: Goal Changes
- Example: User Adds a Task
- Example: Task Does Not Serve Goal
- Example: Phase Has No Time
- Example: Phase Percentage Is Not Needed
- Example: Phase Progression
- Example: One Goal Temporarily Stagnates
- Example: Aspirational Phase
- Example: Beyond Vision
- Example: Goal Merge
- Example: Goal Split
- Example: Premature Task Design
- Example: User Changes Task
- Example: User Changes Phase
- Example: User Gives Everything at Once
- Example: Minimal Clarification
- Example: Change Propagation
- Example: Final Roadmap Shape
- Key Takeaways

---

# Example: Complete Roadmap Walkthrough

以下是一个完整的 AI 文档检索助手 Roadmap 设计过程。

## Background

某 AI 文档检索助手希望解决的问题是：

> 让团队研发人员在日常开发中默认通过该工具检索项目文档。

用户进一步定义，该愿景由两个核心维度决定：

> 1. 助手覆盖的目标用户比例
> 2. 助手检索与问答性能

因此形成两个 Goal。

### Goal 1：用户覆盖

完成标准由业务负责人定义为：

> 覆盖全部目标研发团队成员。

### Goal 2：工具性能

完成标准由业务负责人定义为：

> Recall、Precision、MRR 等核心指标达到或超过上线验收基准。

两个 Goal 的重要程度（Weight）由业务负责人确认。

---

## Vision → Goal

最终结构：

```text
Vision
└── 让团队研发人员在日常开发中默认通过该工具检索项目文档
    │
    ├── Goal 1：用户覆盖
    │
    └── Goal 2：工具性能
```

这里：

- Vision 定义最终结果
- Goal 定义实现 Vision 所需的核心维度
- Goal 本身不是具体功能
- Goal 也不是某一个 Metric

---

## Goal Completion

用户进一步定义各 Goal 的完成度计算方式：

```text
Goal 1 Completion = 当前覆盖用户范围 / 最终目标用户范围
```

Goal 2 通过多个工具性能指标综合判断：

```text
Goal 2 Completion = f(Recall, Precision, MRR, ...)
```

具体计算方式由用户确认。

最终：

```text
Vision Completion
= Goal 1 Completion × Weight1
+ Goal 2 Completion × Weight2
```

如果业务方认为两个 Goal 必须同时达到完成状态，也可以使用其他聚合方式。

重点是：

> 计算方式不是 Agent 自行决定，而是由业务逻辑决定并由用户确认。当前 Completion 的具体数值同样需要用户提供或确认来源，Agent 不能自行估算后直接写入。

---

# Example: Phase Design Walkthrough

在 Goal 与 Completion 确定后，进入 Phase 设计。

## Phase 1

Time：第一个规划周期。

Goal State：

- Goal 1：完成种子用户验证。
- Goal 2：达到基础可用水平。

Tasks：根据种子用户实际需求确定 Task。

例如种子用户提出新的数据源支持需求，则该能力可以进入当前 Phase 的 Task；如果种子用户需要新的权限能力，则权限能力也可以进入 Task。

这些 Task 的共同特点是：

> 它们都是为了让当前 Phase 达到对应 Goal State。

---

## Phase 2

Time：第二个规划周期。

Goal State：

- Goal 1：从种子用户扩展到主力试点团队。
- Goal 2：工具性能进一步接近上线验收基准。

Tasks：根据扩大用户范围后的实际需求确定。

此时 Task 的来源可能包括：

- 新用户群体需求
- Phase 1 用户反馈
- 性能优化需求
- 稳定性需求
- 扩展能力需求

---

## Phase 3

Time：第三个规划周期。

Goal State：

- Goal 1：完成最终目标用户范围覆盖。
- Goal 2：达到业务定义的性能目标。

此时：

- Goal 1 = 100%
- Goal 2 = 100%

因此：

> Vision = 100%

---

# Example: User Defines Vision

**User：**

> 我要做一个 AI 文档检索助手的 Roadmap，最终希望它成为团队日常开发的默认检索入口。

**Agent（旁白）：**

Agent 不应该直接进入 Phase，应该先判断：Vision 已经基本明确，但还需要拆解 Goal。

**Agent：**

> 我理解当前 Vision 是「让 AI 文档检索助手成为团队日常开发的默认检索入口」。
> 下一步需要确定这个 Vision 成立所必须满足的核心 Goal。
> 我建议先确认：你认为「成为默认入口」由哪些核心维度组成？
> 如果你希望我直接拆，我也可以先给出一版 Goal Proposal 供你拍板。

---

# Example: Agent Proposes Goals

**User：**

> 你直接帮我拆。

**Agent：**

> 根据当前 Vision，我建议将 Goal 拆成若干独立的核心成功维度。当前 Proposal：
>
> 1. 用户覆盖
> 2. 工具能力与性能
>
> 这两个 Goal 分别描述覆盖范围和工具自身能力。如果这个拆分符合你的业务判断，我们再继续定义每个 Goal 的 100% 完成标准。

这里 Agent 做的是：

- Proposal

而不是：

- Final Decision

---

# Example: Agent Challenges Goal

**User：**

> Goal 就定成：支持 Markdown、支持 Notion、支持 Git、支持权限管理。

**Agent（旁白）：**

Agent 不应该直接接受，应该 Challenge。

**Agent：**

> 我认为当前这些内容更接近具体能力或功能点，而不是 Goal，当前粒度可能过细。
> 我建议先确认它们是否共同服务于更高层的某个目标维度。
> 如果它们服务于同一个目标维度，可以将这个更大的目标维度定义为 Goal，再将这些具体能力下沉到 Phase / Task。
> 是否需要我根据你的 Vision 重新整理一版 Goal Proposal？

---

# Example: User Defines Goal

**User：**

> 好，那 Goal 就是用户覆盖和工具性能。

**Agent：**

> 确认。当前 Goal：
>
> 1. 用户覆盖
> 2. 工具性能
>
> 下一步需要分别定义两个 Goal 的 100% 完成标准。你可以自己定义，也可以让我先给 Proposal。

此时：

- Vision = LOCKED
- Goal = LOCKED

但：

- Completion Criteria = UNCONFIRMED

因此不能直接进入 Phase。

---

# Example: User Defines Completion

**User：**

> 覆盖用户就是最终覆盖全部目标研发用户；性能就是至少达到上线验收基准。

**Agent：**

> 收到。当前完成标准：
>
> - Goal 1：覆盖全部目标研发用户。
> - Goal 2：核心性能指标达到上线验收基准。
>
> 这两个标准可以作为 100% Completion Criteria。接下来可以进入 Phase 设计。

---

# Example: User Says "帮我定一版"

**User：**

> 我没有想法，你直接帮我把整个 Roadmap 定了。

**Agent（旁白）：**

Agent 可以一次生成 Proposal，但必须明确：以下内容是 Agent Proposal，需要用户确认。

**Agent：**

> 以下是我基于当前上下文生成的 Agent Proposal，请你确认或修改：
>
> Vision ↓ Goals ↓ Completion Criteria ↓ Phases ↓ Tasks

生成时 Agent 应：

- 基于已有上下文生成 Proposal
- 明确哪些内容是 Agent 判断
- 保留用户需要拍板的业务决策
- 一次生成当前层级
- 等待用户确认
- 确认后进入下一层

推荐流程：

```text
Agent Proposal
↓
User Review
↓
User Confirm / Modify
↓
LOCKED
↓
Next Layer
```

如果用户修改 Vision，Agent 必须重新检查所有下游内容。

---

# Example: Goal Changes

**User：**

> 我觉得「工具性能」这个 Goal 不够准确，我想改成「检索服务质量」。

**Agent：**

> Goal 发生变化。我会保留原有 Goal 下已有内容作为候选参考，但需要重新确认：
>
> - 新 Goal 的定义
> - 100% Completion Criteria
> - 是否保留原 Weight
> - 原 Phase Goal State 是否仍然有效
> - 原 Task 是否仍然服务于新 Goal
>
> 只有重新校准后，才能继续使用原 Phase / Task。

---

# Example: User Adds a Task

**User：**

> 种子用户说需要支持 Notion 数据源。

**Agent（旁白）：**

首先判断：这是不是一个 Task？如果满足以下条件，则可以形成 Task：

- 它是具体能力
- 它服务于当前 Goal
- 当前 Phase 的 Goal State 需要它

**Agent：**

> 支持 Notion 数据源可以作为一个 Task 加入当前 Phase。

同时检查：是否需要修改当前 Phase 的 Goal State？

- 如果不需要：只新增 Task。
- 如果需要：重新校准当前 Phase。

---

# Example: Task Does Not Serve Goal

**User：**

> Phase 1 顺便做一个新的官网首页。

**Agent：**

> 当前 Task 与 Phase 1 的 Goal 关联较弱。如果官网首页并不是当前 Goal 达成的必要条件，我不建议直接纳入当前 Phase。
> 如果这个工作具有其他业务价值，可以：
>
> - 放入其他 Roadmap
> - 放入后续 Phase
> - 将其对应的业务目标纳入 Goal 后重新规划

Agent 不应该为了让用户的所有工作都进入 Roadmap 而强行建立关系。

---

# Example: Phase Has No Time

**User：**

> Phase 1：种子用户验证。

**Agent：**

> Phase 已经定义了阶段状态，但缺少时间范围。Phase 必须有时间。
> 请提供该 Phase 的时间范围，或者授权我提出一个时间 Proposal。

---

# Example: Phase Percentage Is Not Needed

**User：**

> Phase 1 我不想写完成百分比。

**Agent：**

> 可以。Phase 百分比不是必填项。可以直接通过 Goal State 描述 Phase 结束时的成熟度。

---

# Example: Phase Progression

假设当前存在三个 Phase，Agent 检查：

| Phase | Goal A | Goal B |
|---|---|---|
| Phase 1 | Level 1 | Level 1 |
| Phase 2 | Level 2 | Level 2 |
| Phase 3 | Level 3 | Level 3 |

Agent 判断：Phase 具有清晰递进关系。

如果出现：

| Phase | Goal A |
|---|---|
| Phase 1 | Level 1 |
| Phase 2 | Level 3 |
| Phase 3 | Level 2 |

Agent 应指出：

> Phase 3 的 Goal State 低于 Phase 2，存在成熟度回退，需要确认是否为有意设计。

---

# Example: One Goal Temporarily Stagnates

用户定义：

| Phase | Goal A | Goal B |
|---|---|---|
| Phase 1 | Level 1 | Level 1 |
| Phase 2 | Level 2 | Level 1 |

**Agent：**

> Goal B 在 Phase 2 没有推进。这不一定是错误，但需要确认原因。
> 如果 Phase 2 的资源主要用于推进 Goal A，同时 Goal B 维持当前稳定状态，可以保留。
> 如果没有明确原因，则建议重新设计 Phase。

---

# Example: Aspirational Phase

用户希望 Roadmap 规划到很远。

Agent 可以设计：

| Phase | Commitment Status |
|---|---|
| Phase 1 | COMMITTED |
| Phase 2 | PLANNED |
| Phase 3 | ASPIRATIONAL |

并明确：

> Phase 3 属于长期方向，不代表当前已经承诺执行。

这样可以同时满足：

- 当前执行计划
- 中期规划
- 长期战略方向

---

# Example: Beyond Vision

用户的 Vision 已经达到 100%。

**User：**

> 下一步希望把能力扩展到更多 Agent。

**Agent：**

> 当前 Vision 已经完成。新方向不应继续增加原 Vision Completion。
> 建议将其定义为 Beyond Vision，并作为新的战略扩展方向。

---

# Example: Goal Merge

**User：**

> 我现在有两个 Goal：用户覆盖、用户使用规模。

**Agent：**

> 这两个 Goal 可能存在较强重叠，需要进一步确认：
>
> - 是否使用独立的完成标准？
> - 是否可以独立推进？
> - 是否代表不同的业务价值？
>
> 如果两者本质上描述同一个成功维度，可以考虑合并；如果两者代表不同业务结果，则可以保留为独立 Goal。

---

# Example: Goal Split

**User：**

> Goal 就叫「产品建设」。

**Agent：**

> 当前 Goal 可能过于宽泛，「产品建设」内部可能包含多个独立的成功维度。
> 我建议先明确：
>
> - 这个 Goal 最终成功意味着什么？
> - 是否存在多个可以独立判断的成功维度？
>
> 如果存在，需要进一步拆分 Goal。在 Goal 未确定之前，不建议进入 Phase 或 Task。

---

# Example: Premature Task Design

**User：**

> 先帮我列一下需要开发什么功能。

**Agent（旁白）：**

如果当前 Vision 已确定，但 Goal 尚未确定，Agent 不应直接列 Task。

**Agent：**

> 当前 Vision 已经明确，但 Goal 尚未完成定义。按 Roadmap 设计规则，需要先确定 Goal。
> 因为 Task 必须服务于 Goal，如果现在直接列功能，后续可能出现大量与最终目标无关的工作。
> 我建议先完成 Goal 校准。

---

# Example: User Changes Task

**User：**

> 原来的 Task 不做了。

**Agent：**

> 删除该 Task。接下来检查：
>
> - 当前 Phase Goal State 是否仍然可达
> - 是否存在替代 Task
> - 是否影响后续 Phase
>
> 如果 Goal State 不受影响，只需要更新 Task；如果受到影响，则重新校准 Phase。

---

# Example: User Changes Phase

**User：**

> Phase 2 延后一个月。

**Agent：**

> 需要检查：
>
> - Phase 2 时间
> - Phase 3 时间
> - 后续 Phase 是否受到影响
> - Task 时间归属
> - 整体 Roadmap 时间线
>
> 如果后续 Phase 时间发生冲突，我会提出重新调整 Proposal。

---

# Example: User Gives Everything at Once

**User：**

> Vision 是 X，Goal 是 A/B，Phase 1 做 C/D，Phase 2 做 E/F，三个月完成。

**Agent（旁白）：**

Agent 不应该机械接受，应该进行一次结构校验：

```text
Vision
↓
Goals
↓
Phase
↓
Tasks
```

检查：

- Goal 是否属于正确粒度
- Phase 是否有时间
- Task 是否服务 Goal
- Phase 是否递进
- Goal Completion Criteria 是否明确
- Vision Completion 是否可以解释

如果没有问题，可以减少询问；如果存在问题，只 Challenge 有问题的部分。

---

# Example: Minimal Clarification

**User：**

> 我要做一个平台，让所有团队都能使用。

**Agent（旁白）：**

Agent 不应该立即连续询问十几个问题，应该先解决当前最高层级缺口。

**Agent：**

> 这个 Vision 可以继续，但「所有团队都能使用」是范围描述。
> 我想先确认：你希望「所有团队都能使用」作为 Vision 的最终成功标准，还是它只是愿景中的用户范围？

用户确认后，再进入 Goal。

原则：一次解决一个层级。

---

# Example: Change Propagation

原 Roadmap：

```text
Vision
↓
Goal A
↓
Phase 1
↓
Task A
```

**User：**

> 我现在把 Vision 改成：让文档检索助手成为开放 Agent 生态的统一上下文入口。

**Agent（旁白）：**

Vision 发生了实质变化，这会影响原有 Goal 的适用范围，因此不能只修改 Vision 文本。

Agent 应逐层重新校验：

```text
Vision changed
↓
Revalidate Goal A
↓
Revalidate Completion Criteria
↓
Revalidate Phase 1
↓
Revalidate Task A
```

具体检查：

- Goals 是否仍然覆盖新的 Vision
- Completion Criteria 是否仍然成立
- Goal Weight 是否需要调整
- Phase 是否仍然递进
- Task 是否仍然服务于新的 Goal

如果 Goal A 不受影响，保持 Goal A；如果 Goal A 不再适用，重新进入 Goal Calibration。

Agent 不应该直接保留旧 Roadmap。

---

# Example: Final Roadmap Shape

一个完整 Roadmap 最终可以呈现为：

```text
Vision
│
├── Goal A
│   ├── Completion Criteria
│   ├── Weight
│   │
│   ├── Phase 1
│   │   ├── Goal State
│   │   └── Tasks
│   │
│   ├── Phase 2
│   │   ├── Goal State
│   │   └── Tasks
│   │
│   └── Phase 3
│       ├── Goal State
│       └── Tasks
│
└── Goal B
    ├── Completion Criteria
    ├── Weight
    │
    ├── Phase 1
    │   ├── Goal State
    │   └── Tasks
    │
    ├── Phase 2
    │   ├── Goal State
    │   └── Tasks
    │
    └── Phase 3
        ├── Goal State
        └── Tasks
```

实际文档中不一定采用这种树形展示，但逻辑关系必须保持一致。

最终文档格式请使用 `templates/roadmap.md`。

---

# Key Takeaways

通过以上案例，可以归纳出 Roadmap Skill 的核心行为：

- 不要跳过层级。
- 不要在 Vision 未确认时设计 Goal。
- 不要在 Goal 未确认时设计 Phase。
- 不要在 Phase 未确认时设计 Task。
- 用户定义业务成功标准，包括 Goal 的完成标准与当前进度。
- Agent 负责结构化和 Challenge。
- Goal 应该大，但必须保持原子性。
- Phase 必须有时间。
- Phase 必须体现成熟度递进。
- Phase 不要求必须有百分比。
- Task 必须服务于 Goal。
- Vision 修改后必须检查下游。
- Goal 修改后必须检查 Phase 和 Task。
- Beyond Vision 不增加原 Vision Completion。
- Agent Proposal 必须与用户最终决策区分。
- Roadmap 是一个持续校准的模型，而不是一次性生成的文档。
