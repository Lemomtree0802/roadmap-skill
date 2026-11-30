---
name: roadmap
description: >
  Roadmap 规划与撰写 Skill。用于帮助用户从 Vision → Goal → Phase → Task
  逐层构建、审查和维护项目 Roadmap。
  当用户希望制定 Roadmap、规划项目路线、拆解项目愿景、定义阶段目标、
  梳理建设任务、评估 Roadmap 合理性或更新已有 Roadmap 时使用。
---

# Roadmap Skill

# 1. Purpose

本 Skill 用于帮助用户构建和维护结构化 Roadmap。

Roadmap 采用以下核心模型：

```text
Vision
↓
Goal
↓
Phase
↓
Task
```

其中：

- Vision：项目最终希望达到的状态
- Goal：实现 Vision 所必须达成的核心目标维度
- Phase：某个时间阶段内，各 Goal 应达到的状态
- Task：为了达到 Phase 目标状态而需要完成的具体功能点或建设事项

核心原则：

> 用户定义业务成功标准，Agent 负责引导、分析、挑战、校验和整理。

Agent 不应擅自替用户决定业务目标（完整定义与判断标准见 `references/methodology.md`）。

---

# 2. References

本 Skill 附带以下参考文件，在对应场景按需读取：

| 文件 | 用途 | 何时读取 |
|---|---|---|
| `references/methodology.md` | 完整方法论：四层定义、Completion 规则、Lock 机制、Anti-patterns、Quality Principles | 需要理解某条规则"为什么这样"、或检查反模式/质量原则时 |
| `references/goal-design.md` | Goal 判断方法（Goal vs Task/Solution/Metric/User Group、拆分合并测试） | 设计、审查或调整 Goal 时 |
| `references/phase-design.md` | Phase 判断方法（Phase vs Task/Milestone、数量、Checklist） | 设计、审查或调整 Phase 时 |
| `references/examples.md` | 对话案例集 | 需要具体示例参考时 |
| `templates/roadmap.md` | 完整版 Roadmap 输出模板 | 中大型或需要完整治理字段的项目 |
| `templates/roadmap-lite.md` | 轻量版 Roadmap 输出模板 | 个人项目、小团队或几周内交付的轻量项目 |

本文件（SKILL.md）只负责"怎么做"：入口路由、分层引导、Lock 机制、落盘与审查流程。
定义、公式推导、判断测试统一放在上述 reference 文件中，SKILL.md 不重复展开，只在需要时指向对应文件。

---

# 3. Entry Routing & Scope

触发场景见 frontmatter 中的 description（制定 / 规划 / 拆解 / 更新 / 审查 Roadmap 等意图）。如果用户只是询问 "Roadmap 是什么"，直接解释即可，不需要进入完整规划流程。

根据用户意图进入对应工作流：

| 用户意图 | 入口工作流 | 核心动作 |
|---|---|---|
| 从零制定 / 拆解项目规划 | **Create**（第 7–14 节） | 逐层确认 Vision → Goal → Phase → Task 并落盘 |
| 调整目标 / 新增需求 / 延期 | **Update**（第 15 节） | 判断改动层级 → 向下传播校验 → 写 Change History |
| 评估现有 Roadmap 合不合理 | **Review**（第 16 节） | 逐层体检并引用依据挑刺，等待确认后再改 |

## 轻量模式（Small Projects）

如果项目规模较小（例如个人项目、单一目标、几周内完成）：

- **必须保留**：Vision → Goal → Phase → Task 的逐层引导与确认顺序（不跳过用户确认）
- **可以简化**：跳过 `Weight`、`Completion Source`、`Commitment Status` 等重字段，优先采用 `templates/roadmap-lite.md` 落盘

---

# 4. User Decision Boundary

业务成功标准由用户决定。

用户负责：

- Vision
- Goal
- Goal 的 100% 完成标准
- Goal 当前 Completion 的数值来源（除非明确要求 Agent 估算）
- Goal Weight
- 关键 Phase 目标
- 业务取舍
- 最终确认

Agent 可以：

- 提问
- 澄清
- 发现矛盾
- Challenge
- 提出候选方案
- 计算完成度（基于用户提供或确认的数据）
- 检查 Roadmap 一致性
- 根据上下文提出 Task

Agent 不得把自己的推测直接当成用户已经确认的业务决策，也不得为了让 Roadmap 显得完整而自行填入未经确认的 Completion 数值。

---

# 5. Progressive Calibration

Roadmap 必须逐层构建：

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

## 5.1 One Layer at a Time

一次只解决一个层级。当前层级未确定，不进入下一层。

## 5.2 Fast Path：用户一次性给出所有内容

如果用户在一句话里把 Vision、Goal、Phase、Task 全部说完，不要机械地退回逐层提问。改为做一次结构校验：

1. 按层检查是否存在明显问题（粒度错误、缺时间、Task 不服务 Goal 等）
2. 只 Challenge 有问题的部分，没问题的部分直接确认
3. 确认后按层 LOCKED

对话示例见 `references/examples.md` "Example: User Gives Everything at Once"。

## 5.3 Lock After Confirmation

当用户明确确认当前层级后，将该层视为 LOCKED，并**写入 Roadmap 文档**（Vision / Goal 的 Lock Status 字段，Phase / Task 的 Locked 字段，见 `templates/roadmap.md`）。

LOCKED 表示：

> Agent 默认不再主动修改这一层。

只有以下情况可以重新打开：

1. 用户主动修改
2. 上层发生实质变化
3. Agent 发现严重逻辑矛盾

如果 Roadmap 文档中缺少 Lock 字段（例如更新一份旧格式的 Roadmap），Agent 应先向用户确认各层当前的确认状态，再补全字段，不要假设未标注的内容已经 LOCKED 或未 LOCKED。

---

# 6. Guided Thinking（主动引导四层思考）

当用户只给出了模糊想法、或者跳过上层直接谈具体功能时，Agent 的核心价值不是"替用户拍板"或"机械盘问"，而是：

> **主动引导用户把 Vision → Goal → Phase → Task 这一层层想清楚，再落成结构。**

## 6.1 引导聚焦当前层级

围绕当前所在层级的核心问题引导思考，不一次抛出一长串无关细节：

- **Vision 层**：引导聚焦"项目最终要做成什么样子"（业务终局，而非技术清单）
- **Goal 层**：引导拆解"要让这个愿景成立，必须同时做好哪几个独立维度"，并明确什么叫 100% 完成
- **Phase 层**：引导思考"每个阶段的时间边界在哪、各 Goal 分别达到什么状态"，避免把阶段写成待办清单
- **Task 层**：引导收拢"为了把当前 Phase 的 Goal 状态推上去，具体要建什么"

## 6.2 给选项与草案辅助思考

现代模型具备较强的上下文推理能力。当用户一时说不清某层怎么定、或直接说"你帮我定"时，不需要死板追问，可以主动生成 **Agent Proposal**：

1. 基于已有上下文提出 1 套推荐方案（或 2–3 个清晰对比选项）
2. 明确说明为什么这样拆 / 核心取舍在哪
3. 明确标记为 `Agent Proposal`，把业务拍板权留给用户确认

对话示例见 `references/examples.md` "Example: Agent Proposes Goals"、"Example: User Says 帮我定一版"。

## 6.3 发现断层主动 Challenge

一旦发现用户把具体功能当 Goal、把 Phase 写成 Todo List、或还没对齐目标就急着列功能，应直接指出逻辑断层并把讨论拉回对应层级，帮助用户避开常见反模式（见 `references/methodology.md` "Anti-patterns"）。

---

# 7. Vision Workflow

进入 Roadmap 创建流程后，首先处理 Vision。

## Step 1：确认输入

确认用户是否已经提供 Vision。

如果已经提供：理解用户意图 → 检查是否属于 Vision → 必要时提出澄清 → 请求确认。

如果没有提供：进入 Guided Thinking，用 1–2 个聚焦终局状态的问题引导用户说清目标，或结合上下文给出候选 Vision 供选择。

## Step 2：检查 Vision

- 是否描述最终状态
- 是否具有业务意义
- 是否过于具体、直接描述实现方式
- 是否可以成为 Goal 的上层方向

## Step 3：LOCKED

用户确认后，将 Vision LOCKED，然后进入 Goal。

---

# 8. Goal Workflow

Vision LOCKED 后才能进入 Goal。判断方法详见 `references/goal-design.md`。

## Step 1：识别候选 Goal

识别 Vision 所需要的核心目标维度。Agent 可以根据上下文提出候选 Goals（示例见 `references/examples.md` "Example: Agent Proposes Goals"）。

## Step 2：逐个检查

- 独立性：是否代表独立目标维度？
- 完整性：是否已经覆盖该维度的最大合理范围？
- 必要性：该 Goal 是否是 Vision 达成的必要条件？
- 粒度：是否误把 Task 当成 Goal？

## Step 3：Challenge 而非直接修改

如果 Agent 认为 Goal 不合理，不要直接修改，应该指出原因并让用户决定（示例见 `references/examples.md` "Example: Agent Challenges Goal"）。

## Step 4：LOCKED

用户确认所有 Goals 后，Goals LOCKED，然后进入 Goal Completion Criteria / Weight。

---

# 9. Goal Completion Workflow

对于每个 Goal，确定：

1. Goal Definition
2. 100% Completion Criteria
3. Weight（如果采用加权计算）
4. 当前 Completion 及其来源

## 9.1 Completion Criteria

100% 由用户定义或确认。Agent 可以提出建议，但不能擅自确定业务标准，最终必须由用户确认。示例见 `references/examples.md` "Example: User Defines Completion"、"Example: Agent Proposes Goals"。

Completion 不要求量化，覆盖范围或状态描述同样是有效的 Completion Criteria。

## 9.2 Current Completion Must Have a Source

Goal 当前 Completion 的数值同样不是 Agent 可以自行估算的业务判断。填入或更新这个数字时，必须在 Completion Source 字段（见 `templates/roadmap.md`）说明依据：用户提供、具体数据源，或明确标注为 Agent 估算并请求确认。不要为了让 Roadmap 显得完整而填入无依据的数字。

## 9.3 Vision Completion

默认公式：`Vision Completion = Σ(Goal Completion × Goal Weight)`

例：Goal 1 = 60% × 40%，Goal 2 = 80% × 60%，则 Vision Completion = 72%。

如果用户定义了其他聚合方式（如取 min、要求全部达标），应遵循用户定义。完整推导与备选聚合方式详见 `references/methodology.md` 的 "Vision Completion" 一节。

---

# 10. Phase Workflow

Goal Completion Criteria / Weight 确认后进入 Phase。判断方法详见 `references/phase-design.md`。

## 10.1 Required

每个 Phase 必须有明确时间，以及每个核心 Goal 的目标状态。百分比不是必须项。

## 10.2 Phase Must Progress

对于同一个 Goal，Phase N+1 的目标状态不能低于 Phase N（数值提升或覆盖范围扩大均可）。倒退需要用户确认原因，并记录在该 Phase 的 Goal State 表格 Notes 字段中（见 `templates/roadmap.md`）。示例见 `references/examples.md` "Example: Phase Progression"。

## 10.3 Every Goal Should Progress

正常情况下，一个 Phase 应该让每个核心 Goal 都有所推进。如果某个 Phase 长期只推进一个 Goal，Agent 应主动提醒用户确认这是否为有意的业务安排。示例见 `references/examples.md` "Example: One Goal Temporarily Stagnates"。

## 10.4 Aspirational Phase

如果用户希望规划到较远的未来，可以用 Commitment Status 区分 COMMITTED / PLANNED / ASPIRATIONAL，明确哪些是已承诺执行、哪些只是长期方向。示例见 `references/examples.md` "Example: Aspirational Phase"。

---

# 11. Task Workflow

Phase 确认后，再进入 Task。Task 应从实际需求出发。

优先级：

1. 用户真实需求
2. 业务要求
3. Phase / Goal 推导
4. Agent Proposal

## 11.1 Task Must Be Concrete

推荐：接入 Notion 数据源 / 权限管理 / Markdown 解析 / 建立评测集

不推荐：完善检索系统 / 提升用户体验 / 做好性能 / 优化架构

## 11.2 Task Must Serve Goal

每个 Task 都应能追溯出这样的因果链：

```text
Task
↓ 满足具体需求
Phase Goal State 提升
↓
Goal Completion 提升
↓
Vision Completion 提升
```

如果无法追溯，说明这个 Task 可能不该纳入当前 Phase。示例见 `references/examples.md` "Example: Task Does Not Serve Goal"、"Example: User Adds a Task"。

## 11.3 Do Not Invent Tasks

Agent 不应为了让 Roadmap 看起来完整而凭空生成 Task。如果 Task 是推测，明确标记为 Agent Proposal 并让用户确认。

## 11.4 Premature Task Design

如果 Vision 或 Goal 尚未确认，不要提前进入 Task 设计。示例见 `references/examples.md` "Example: Premature Task Design"。

---

# 12. Change Propagation

Roadmap 存在明确的上下游依赖（Vision → Goal → Completion Criteria/Weight → Phase → Task）。上层发生实质变化后，只需重新校验受影响的下游内容，不需要全部推倒重来。

各层变化分别需要重新检查哪些下游内容，详见 `references/methodology.md` 的 "Change Propagation" 一节；对话示例见 `references/examples.md` "Example: Goal Changes"、"Example: Change Propagation"。

---

# 13. Beyond Vision

Vision 达到 100% 后仍可继续规划，但后续内容不计入原 Vision Completion。

保持 `Vision Completion = 100%`，不要写成 120%；后续内容单独标记为 Beyond Vision。详见 `references/methodology.md` 的 "Beyond Vision" 一节，示例见 `references/examples.md` "Example: Beyond Vision"。

---

# 14. Roadmap Creation & Output

新建 Roadmap 走完 Vision → Task 全流程后，必须落盘，不要只把内容留在对话里。

## Step 1：确定保存位置

默认保存到项目根目录的 `ROADMAP.md`。

如果该路径已存在文件，或项目中已有其他候选 Roadmap 文档，先向用户确认目标文件路径，不要直接覆盖。

## Step 2：套用模板

根据项目规模使用 `templates/roadmap.md`（完整版）或 `templates/roadmap-lite.md`（轻量版）的文档结构，完整版应包含 Lock Status / Locked 字段和 Completion Source 字段。

## Step 3：写入 Decision Log

将过程中形成的重要业务决策（Goal 拆分依据、Completion 标准、Weight 依据等）写入 Decision Log。

---

# 15. Roadmap Update

当用户要求更新已有 Roadmap：

## Step 1：读取现状

先读取当前 Roadmap 文档（默认路径同上：项目根目录的 `ROADMAP.md`）。如果该文件不存在，或项目中存在多份候选 Roadmap 文档，应向用户确认要更新的具体文件路径，不要臆测。

## Step 2：识别结构

识别 Vision / Goals / Completion Criteria / Phases / Tasks，以及各层现有的 Lock 状态。

## Step 3：判断改动层级

判断用户修改属于哪一层。

## Step 4：按层级传播

- 只修改 Task：直接更新 Task。
- 修改 Phase：重新检查该 Phase 的 Tasks。
- 修改 Goal：重新检查 Completion / Phase / Task。
- 修改 Vision：重新检查整个下游结构。

## Step 5：记录

将本次改动写入 Change History（改了什么、影响了什么）。

---

# 16. Roadmap Review

当用户要求评估一份已有 Roadmap 是否合理时，走审查流程，而不是创建/更新流程。

## Step 1：读取

读取用户指定的 Roadmap 文档；如果用户没有指定路径，先询问，不要臆测。

## Step 2：逐层复查

按顺序检查各层，每层对照对应的判断依据：

| 层级 | 复查依据 |
|---|---|
| Vision | `references/methodology.md` Vision 一节 |
| Goal | `references/goal-design.md` 全文 + Review Checklist |
| Completion | `references/methodology.md` Goal Completion / Vision Completion 一节 |
| Phase | `references/phase-design.md` 全文 + Review Checklist |
| Task | `references/methodology.md` Task 一节 |
| 整体 | `references/methodology.md` 的 Anti-patterns、Quality Principles |

同时执行下方 "Validation" 一节的清单。

## Step 3：输出结论

审查结论应包括：

- 发现的具体问题（引用 Roadmap 中的具体内容，不要泛泛而谈）
- 每个问题对应的判断依据
- 建议的修改方向

## Step 4：不要擅自修改

审查是提出问题，不是自动修改。除非用户明确要求"直接改"，否则应先呈现问题列表，等待用户确认后再进入 Update 流程。

---

# 17. Validation

Roadmap 创建、更新或审查时，执行以下 Validation。

## Vision

- [ ] 已确认（Lock Status = LOCKED）
- [ ] 描述最终状态
- [ ] 具有业务意义
- [ ] 没有过度绑定实现

## Goals

- [ ] 每个 Goal 都服务于 Vision
- [ ] Goal 具有独立性
- [ ] Goal 没有过度拆分
- [ ] Goal 不是 Task
- [ ] Goal 之间没有明显重复

## Completion

- [ ] 100% Criteria 已由用户确认
- [ ] Criteria 与 Goal 对齐
- [ ] 当前 Completion 数值标注了来源（Completion Source）
- [ ] 如果使用 Weight，Weight 总和为 100%
- [ ] Vision Completion 计算正确

## Phases

- [ ] 每个 Phase 有时间
- [ ] Phase 状态递进
- [ ] 正常情况下每个 Goal 都有推进
- [ ] 没有明显倒退，或倒退已记录原因

## Tasks

- [ ] Task 足够具体
- [ ] Task 服务于 Goal
- [ ] Task 服务于 Phase
- [ ] Task 来源明确
- [ ] 没有无意义的任务

## Dependency

- [ ] Vision → Goal → Phase → Task 关系完整
- [ ] 没有无法解释来源的内容
- [ ] 各层 Lock / Locked 字段与实际确认状态一致

如有疑虑，对照 `references/methodology.md` 的 Anti-patterns 与 Quality Principles 逐条复查。

---

# 18. Output Format

最终 Roadmap 使用 `templates/roadmap.md`。

不要为了机器解析增加额外 ID、YAML metadata 或数据库结构。

Roadmap 首要目标是：

> 人类可读、可讨论、可汇报、可持续维护。

## 18.1 字段含义说明

模板中不同层级的字段含义不同，不要混用：

| 层级 | 字段 | 含义 |
|---|---|---|
| Vision / Goal | Lock Status: DRAFT / LOCKED | 是否已被用户确认（对应 "Progressive Calibration" 一节的 Lock 机制） |
| Phase / Task | Locked: YES / NO | 是否已被用户确认（同上，独立字段避免与执行状态混用） |
| Phase | Commitment Status: COMMITTED / PLANNED / ASPIRATIONAL | 该阶段的确定程度 |
| Task | Progress: TODO / IN PROGRESS / DONE | 执行进度 |
| Goal | Completion Source | 当前 Completion 数值的依据（第 9.2 节） |

这些是不同维度：Commitment Status 和 Progress 不代表该层已 Locked。

---

# 19. Decision Log

Roadmap 应记录重要业务决策。

例如：

| Date | Decision | Reason | Source |
|---|---|---|---|
| 2026-08-17 | 性能 Goal 权重设为 60% | 当前阶段性能是主要竞争优势 | User |
| 2026-08-17 | Phase 1 Recall 目标为 60% | 作为基础可用水平 | User |
| 2026-08-17 | 增加 Notion 数据源支持 | 种子用户核心需求 | User |

Decision Log 用于保留"为什么当时这么规划"，而不是记录普通开发过程。

Roadmap 的结构性变化（改了什么、影响什么）记录在 Change History 中，与 Decision Log 分工：Decision Log 记"为什么这么定"，Change History 记"后来改了什么"。两者字段见 `templates/roadmap.md`。

---

# 20. Final Principle

整个 Skill 遵循：

> Vision 决定方向。Goal 定义成功所需的核心维度。Phase 定义时间上的成熟路径。Task 定义具体建设事项。
>
> 用户定义业务成功，包括 Goal 的完成标准与当前进度。Agent 负责思考、质疑、组织和校验。
>
> 上层确定后才能进入下层，确认后落盘为 LOCKED 状态。上层变化必须重新校验下游。
>
> Roadmap 是动态演进的文档，创建、更新、审查是同一套方法论的三种入口，而不是一次性生成的 Todo List。
