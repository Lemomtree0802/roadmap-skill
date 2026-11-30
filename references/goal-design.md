# Goal Design Guide

本文用于指导 Agent 识别、设计、审查和调整 Roadmap 中的 Goal。

Goal 是 Roadmap 中最容易设计错误的一层。

常见错误包括：

- 把 Task 当成 Goal
- Goal 拆得过细
- Goal 包含多个独立目标
- Goal 只是技术实现
- Goal 与 Vision 重复
- Goal 并不是 Vision 的必要条件
- Goal 之间存在严重重叠

本文件重点解决：

> 一个东西到底应不应该成为 Goal？

Goal 的基础定义（足够大、足够原子）见 `methodology.md` Goal 一节，本文件不重复，只展开判断方法与测试。

---

# 1. Goal vs Task

这是 Goal Design 最重要的判断。

使用以下问题：

> 如果把这个内容继续拆成多个具体功能，这些功能是否都服务于同一个目标维度？

如果答案是"是"，它更可能是 Goal。

如果答案是"这个本身就是一个具体功能"，它更可能是 Task。

## Example

候选：

> 支持 Notion 数据源

继续问：

> 它是否只是为了满足某一类用户的具体需求？

是。

因此：

> Task：支持 Notion 数据源

而不是 Goal。

---

另一个候选：

> 用户覆盖

继续拆：

- 种子用户
- 核心试点团队
- 全量目标用户
- 外部 Agent 调用方

这些都是这个目标维度下的不同阶段。

因此：

> Goal：用户覆盖

---

# 2. Goal vs Capability

不要把某一个技术能力直接当成 Goal。

例如：

> 向量检索

> Rerank

> 权限管理

> Markdown 解析

这些通常都是 Capability / Task。

除非用户明确把某个能力本身定义为业务最终目标。

---

# 3. Goal vs Solution

Goal 描述：

> 想达到什么。

Solution 描述：

> 准备用什么方式达到。

例如：

Vision：

> 让文档检索助手成为 Agent 获取项目上下文的重要入口。

Goal：

> 内容覆盖能力。

Solution：

> 使用向量数据库。

不要把：

> 使用 Milvus

定义成 Goal。

技术方案可以变化，而 Goal 不应该因为实现方式变化而失效。

---

# 4. Goal vs Metric

Metric 是衡量 Goal 的指标。

Goal 是：

> 检索工具性能。

Metrics 可以是：

- Recall
- Precision
- MRR
- Latency

因此：

> Recall 不是 Goal。

而是 Goal Completion 的衡量依据之一。

---

# 5. Goal vs User Group

用户群体通常不是 Goal。

例如：

> 研发用户

> 测试用户

> 产品用户

如果它们都属于：

> 用户覆盖

这个目标维度，则应该统一为：

> Goal：用户覆盖

具体用户群体应该成为：

- Phase State
- Coverage Scope
- Task
- Completion Criteria

中的一部分。

---

# 6. Goal vs Phase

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

（Phase 自身的设计规则见 `phase-design.md`。）

---

# 7. Goal Independence

多个 Goal 应尽可能相互独立。

例如：

Vision：

> 让文档检索助手成为团队日常开发的默认入口。

Candidate Goals：

A. 用户覆盖

B. 工具性能

C. Notion 数据源支持

其中：

C 通常不是独立 Goal。

因为：

> Notion 数据源支持

本质上可以作为用户覆盖 Goal 下的具体 Task。

---

# 8. Goal Necessity Test

判断一个候选 Goal 是否必要：

问：

> 如果这个 Goal 完全没有完成，Vision 是否仍然可以认为已经实现？

如果答案是：

> 是。

则这个 Goal 可能不是核心 Goal。

## Example

Vision：

> 让文档检索助手成为团队日常开发的默认入口。

Candidate：

> UI 美观程度。

如果 UI 一般，但：

- 用户覆盖完成
- 工具性能完成
- 用户能够有效使用

Vision 仍然可以认为达成。

因此：

> UI 美观程度

通常不是核心 Goal。

---

# 9. Goal Completeness Test

判断 Goal 是否拆得过细：

问：

> 这个 Goal 是否可以覆盖该维度的完整范围？

例如：

> Goal：研发用户覆盖

如果项目 Vision 是：

> 让文档检索助手覆盖全部目标研发用户

那么：

> 研发用户覆盖

可能只是 Coverage Goal 的一个子集。

更合理：

> Goal：用户覆盖

然后：

> 研发用户

作为 Coverage Scope / Phase State。

---

# 10. Goal Merge Test

如果两个 Goal：

- 使用相同的完成标准
- 服务同一类业务结果
- 后续 Phase 几乎总是一起推进
- Task 高度重叠

应该考虑合并。

例如：

> Goal A：用户数量增长

> Goal B：用户覆盖率提升

如果本质上都是：

> 扩大产品用户覆盖范围

可以考虑合并为：

> Goal：用户覆盖

---

# 11. Goal Split Test

如果一个 Goal：

- 有多个完全不同的完成标准
- 不同部分由不同业务结果决定
- Phase 可以独立推进
- Task 几乎没有交集

则可能应该拆分。

例如：

> Goal：产品用户增长和检索性能提升

应该拆成：

> Goal 1：用户覆盖

> Goal 2：检索工具性能

---

# 12. Goal Dimension Test

可以使用以下问题帮助发现 Goal：

> Vision 要成立，必须在哪些不同维度同时成立？

常见维度包括：

- 用户覆盖
- 产品能力
- 性能
- 质量
- 稳定性
- 成本
- 生态
- 业务覆盖
- 使用深度
- 自动化程度

但这些只是思考方向。

不要机械地要求每个项目都包含这些 Goal。

---

# 13. Do Not Force Standard Goals

不同项目的 Goal 数量和维度可以完全不同。

例如：

Project A：

Vision：

> 建立团队统一的研发文档检索中心。

Goals：

1. 用户覆盖
2. 内容覆盖
3. 检索质量

---

Project B：

Vision：

> 建立统一 Agent 调试平台。

Goals：

1. 调试能力
2. 用户覆盖
3. 数据可观测性

---

Project C：

Vision：

> 将某项能力从实验阶段推向生产。

可能只有：

1. 稳定性
2. 规模化能力

不要为了模板完整而强行增加 Goal。

---

# 14. Goal Count

Goal 没有固定数量。

Agent 应优先考虑：

> Vision 所需的最少完整维度集合。

而不是：

> 尽可能列更多 Goal。

## 14.1 Too Few

如果只有一个 Goal：

> 项目做好。

通常说明拆解不足。

应继续分析：

> 做好的不同必要维度是什么？

## 14.2 Too Many

如果出现十几个 Goal：

通常说明 Goal 被拆得过细。

Agent 应主动 Challenge：

> 这些 Goal 是否其实属于同一个更大的目标维度？

---

# 15. Goal Proposal

当用户没有定义 Goal 时：

Agent 可以根据 Vision 提出候选。

例如：

Vision：

> 让文档检索助手成为团队日常开发的默认入口。

Agent：

> 我建议拆成两个 Goal：
>
> 1. 用户覆盖
> 2. 检索工具性能
>
> 理由：
>
> - 用户覆盖决定工具是否真正进入日常使用范围
> - 工具性能决定用户是否愿意持续使用
>
> 两者代表独立的成功维度。
>
> 这是 Agent Proposal，请确认。

---

# 16. Goal Challenge

Agent 不应该只负责"整理"。

如果发现 Goal 存在问题，应主动 Challenge。

例如用户说：

> Goal 1：支持 Notion
> Goal 2：支持 Markdown
> Goal 3：支持 GitHub Issues

Agent 应指出：

> 这三个更像具体能力，而不是独立 Goal。
>
> 它们是否都是为了实现某个更大的目标，例如：
>
> "内容覆盖能力"？
>
> 如果是，可以将它们下沉为 Task。

---

# 17. Goal Completion Alignment

每个 Goal 必须能够定义一个合理的 100% Completion Criteria。

如果无法回答：

> 什么情况下这个 Goal 算完成？

说明 Goal 可能：

- 太模糊
- 太大
- 不是 Goal
- 需要进一步澄清

Agent 应停止继续拆 Phase / Task，并先解决 Goal 定义。

Goal 当前 Completion 数值的来源要求（谁给出、依据什么）见 `methodology.md` Goal Completion 一节。

---

# 18. Goal Weight

如果 Vision 使用加权完成度：

每个 Goal 可以设置 Weight。

Weight 表示：

> Goal 对 Vision 的相对重要程度。

例如：

| Goal | Weight |
|---|---:|
| 用户覆盖 | 40% |
| 工具性能 | 60% |

## 18.1 Weight Is Not Priority

Weight 和开发优先级不是同一个概念。

例如：

Goal A：

> 用户覆盖

Weight = 40%

Goal B：

> 工具性能

Weight = 60%

并不意味着：

> Goal B 一定比 Goal A 先做。

Weight 只表示：

> Vision 完成度计算时，两者的相对贡献。

---

# 19. Goal Review Checklist

Agent 在确认 Goals 前检查：

- [ ] 每个 Goal 都服务于 Vision
- [ ] 每个 Goal 都是必要的
- [ ] Goal 不是 Task
- [ ] Goal 不是 Metric
- [ ] Goal 不是 Solution
- [ ] Goal 不是单个用户群体
- [ ] Goal 不是单个 Phase
- [ ] Goal 足够大
- [ ] Goal 足够原子
- [ ] Goal 之间没有明显重复
- [ ] 每个 Goal 都能定义 100% Completion Criteria
- [ ] Goal 数量没有明显过多
- [ ] 没有为了模板完整而强行添加 Goal

---

# 20. Final Principle

判断一个东西是不是 Goal，最终只问三个问题：

### Question 1

> 它是不是一个完整的成功维度？

如果不是，不是 Goal。

### Question 2

> 它是不是 Vision 达成所必需的？

如果不是，不是核心 Goal。

### Question 3

> 它是不是还能拆成很多具体 Task，而这些 Task 都服务于同一个目标？

如果是，它很可能就是一个 Goal。

最终：

> **Goal 不是最小目标，而是最小的完整目标维度。**
