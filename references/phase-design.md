# Phase Design Guide

本文用于指导 Agent 识别、设计、审查和调整 Roadmap 中的 Phase。

Phase 是 Roadmap 中容易被设计成"任务清单"的一层。

常见错误包括：

- 把 Phase 当成 Task 的集合
- Phase 没有明确时间边界
- Phase 没有描述 Goal State
- Phase 之间没有递进
- 每个 Phase 只推进某一个 Goal
- 用百分比替代了真正的状态描述
- Phase 划分与业务节奏脱节

本文件重点解决：

> 一个 Phase 到底应该长什么样？

Phase 的基础定义、时间要求、递进要求见 `methodology.md` Phase 一节，本文件不重复，只展开判断方法、示例与 Checklist。

---

# 1. Phase Is Goal State

每个 Phase 至少回答一个问题：

> 在这个阶段结束时，每个核心 Goal 分别达到什么状态？

例如：

| Goal | Phase 1 State | Phase 2 State | Phase 3 State |
|---|---|---|---|
| 用户覆盖 | 种子用户 | 主力试点团队 | 全部目标用户 |
| 工具性能 | Recall 60% | Recall 75% | Recall 80% |

如果某个 Phase 只写了 Task，却没有 Goal State，那么这个 Phase 设计不完整。

---

# 2. Phase vs Goal

Goal 是：

> 长期需要达到的目标维度。

Phase 是：

> 某个时间点这个 Goal 应达到的状态。

例如：

Goal：

> 用户覆盖

Phase 1：

> 种子用户

Phase 2：

> 主力试点团队

Phase 3：

> 全部目标用户

不要把：

> 种子用户

定义成 Goal。

（Goal 自身的设计规则见 `goal-design.md`。）

---

# 3. Phase vs Task

Phase 不是 Task 的集合。

错误示例：

Phase 1：

- 开发权限管理
- 接入 Notion 数据源
- 支持 Markdown

正确示例：

Phase 1：

> 种子用户内测

其中用户覆盖 Goal 达到"种子用户"状态，工具性能 Goal 达到"基础可用"状态。

Task 属于 Phase 之下的执行细节，不是 Phase 本身的定义。

---

# 4. Phase vs Milestone

Milestone 是：

> 一个具体的时间节点或交付物。

Phase 是：

> 一段有明确时间边界、有目标状态的成熟度区间。

一个 Phase 内可以有多个 Milestone，但 Phase 本身表达的是状态跃迁，而不是单个交付。

---

# 5. Phase Count

Phase 没有固定数量。

Phase 的数量应该由业务节奏决定，而不是为了形式完整而强行划分。

## 5.1 Too Few

如果只有一个 Phase：

> 直接完成全部。

通常说明：

- 成熟度路径没有被拆解
- 或者项目本身确实只需要一步

Agent 应确认这是否真实。

## 5.2 Too Many

如果 Phase 过多且每个阶段变化很小，通常说明：

- 划分过细
- 或者在用 Phase 代替 Task 管理

Agent 应主动 Challenge。

---

# 6. Common Mistakes

设计 Phase 时常见错误：

- Phase 是 Task 清单
- Phase 没有时间
- Phase 没有 Goal State
- Phase 之间没有递进
- 后续 Phase 倒退且无解释
- 每个 Phase 只推进一个 Goal
- 用无法解释的百分比装点门面
- Phase 与业务节奏脱节

---

# 7. Phase Proposal

当用户没有定义 Phase 时，Agent 可以提出候选。

Agent 提出 Phase 时，应明确：

- 每个 Phase 的时间边界
- 每个 Phase 中每个核心 Goal 的目标状态
- 递进逻辑

例如：

> 我建议分成三个 Phase：
>
> Phase 1（当前季度）：种子用户内测，Recall 60%
> Phase 2（下季度）：扩展至主力试点团队，Recall 75%
> Phase 3（半年内）：覆盖全部目标用户，Recall 80%
>
> 这是 Agent Proposal，请确认。

---

# 8. Phase Challenge

如果发现 Phase 设计有问题，Agent 应主动 Challenge。

例如用户说：

> Phase 1：做完所有功能。

Agent 应指出：

> 这更像一个 Task 集合，而不是 Phase。
>
> 建议先确定：这个阶段结束时，各 Goal 分别达到什么状态？

---

# 9. Phase Completion Alignment

每个 Phase 必须能够回答：

> 这个阶段结束时，怎么判断各 Goal 是否达到了目标状态？

如果无法回答，说明 Phase 的 Goal State 定义不清晰。

Agent 应停止继续拆 Task，先解决 Phase 定义。

---

# 10. Phase Review Checklist

Agent 在确认 Phase 前检查：

- [ ] 每个 Phase 有明确时间边界
- [ ] 每个 Phase 描述了各核心 Goal 的目标状态
- [ ] Phase 不是 Task 的集合
- [ ] Phase 之间体现递进
- [ ] 没有无解释的倒退
- [ ] 正常情况下每个 Goal 都有推进
- [ ] 百分比（如使用）可以解释且递增
- [ ] Phase 数量符合业务节奏
- [ ] 每个 Phase 都能判断 Goal State 是否达成

---

# 11. Final Principle

判断一个 Phase 是否设计正确，最终只问三个问题：

### Question 1

> 它有没有明确的时间边界？

如果没有，不是合格的 Phase。

### Question 2

> 它有没有描述每个核心 Goal 的目标状态？

如果没有，它只是一个 Task 列表。

### Question 3

> 它相比前一 Phase 有没有实质递进？

如果没有，它可能不需要单独成为一个 Phase。

最终：

> **Phase 是时间轴上的 Goal State 跃迁，而不是任务清单。**
