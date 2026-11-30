# roadmap

一个帮助 AI Agent 和人类协作制定、审查与维护项目路线图的 Skill，把事情从 **Vision → Goal → Phase → Task** 逐层想透、再落盘推进。

很多时候让 AI 写 Roadmap，最后都会变成一长串彼此孤立的 Todo List——跳过“为什么要做”和“怎么算成功”，直接列功能清单。本 Skill 通过**分层引导 + 逐层 Lock + 反模式体检**，让 AI 主动引导你把四层逻辑理顺，同时把业务拍板权牢牢留在你手里。

## 核心模型

```text
Vision   ──► 项目最终要达到什么状态？
  ↓
Goal     ──► 要让 Vision 成立，必须达成哪几个独立核心维度？
  ↓
Phase    ──► 在什么时间点，各 Goal 分别推进到什么状态？
  ↓
Task     ──► 为了把 Phase 推到目标状态，具体要建设什么？
```

**核心原则**：用户定义业务成功标准，Agent 负责引导思考、分析挑战、校验一致性和结构化落盘。

## 为什么不是一段普通 Prompt？

1. **逐层校准 + Lock 机制**：上层未确认落盘为 `LOCKED`，不提前设计下层 Task；一旦上层调整，自动触发下游校验（Change Propagation）。
2. **主动引导四层思考（Guided Thinking）**：当你只给了一句模糊想法时，Agent 会围绕当前层级最关键的未知点发问、给出 `Agent Proposal` 供你拍板，而不是替你做业务决定。
3. **内置反模式体检**：专治“把具体功能当 Goal”、“把 Phase 写成 Todo List”、“Phase 缺少时间边界”、“凭空编造完成度”等常见规划陷阱。
4. **Create / Update / Review 三合一**：新建规划、中途变更传播、审查已有 Roadmap 合理性，共用同一套方法论。
5. **轻重两套模板**：既有面向中大型团队的完整版 [`templates/roadmap.md`](./templates/roadmap.md)，也有适合个人/小项目的轻量版 [`templates/roadmap-lite.md`](./templates/roadmap-lite.md)。

## 快速上手

### 1. 安装 Skill

**Claude Code（全局安装，所有项目可用）：**

```bash
git clone https://github.com/Lemomtree0802/roadmap-skill.git ~/.claude/skills/roadmap
```

**Claude Code（仅当前项目可用）：**

```bash
git clone https://github.com/Lemomtree0802/roadmap-skill.git .claude/skills/roadmap
```

> 本 Skill 遵循标准 `SKILL.md` 规范，也可直接放入支持 Skill 的 Agent 工具目录（如 Cursor、Codex、Antigravity 等）中使用。

### 2. 直接对 Agent 这样说

- **从零新建**：`我想做一个 [项目/想法]，用 roadmap skill 帮我一起理一份 Roadmap。`
- **体检审查**：`帮我审查一下根目录的 ROADMAP.md 合不合理，先列出问题别直接改。`
- **变更更新**：`Phase 2 延后两周，而且 Goal 1 的范围要收窄，帮我评估下游影响并更新 ROADMAP.md。`

### 3. 交互示例

```text
User:   我想做个 AI 文档检索工具，第一阶段先接入 Notion 和 Markdown。
Agent:  在列具体数据源之前，我们先对齐上两层：
        1. Vision：你希望它最终成为团队或个人怎样的入口？
        2. Goal：要达成这个 Vision，除了"内容/数据源覆盖"，是否还有"检索准确率"或"用户覆盖"这类独立维度？
        如果你希望我先给一版草案，我也可以出 Agent Proposal 供你拍板。
```

最终产物会落盘到项目根目录的 `ROADMAP.md`，包含各层结构、状态与 `Decision Log` / `Change History`，人类可读、可讨论、可汇报、可持续维护。

## 文件结构

| 文件 | 用途 |
|---|---|
| `SKILL.md` | Skill 入口，定义入口路由、分层引导、Lock 机制、落盘与审查流程 |
| `references/methodology.md` | 完整方法论：四层定义、Completion 规则、Lock 机制、Anti-patterns、Quality Principles |
| `references/goal-design.md` | Goal 判断方法（Goal vs Task / Solution / Metric / User Group、拆分合并测试） |
| `references/phase-design.md` | Phase 判断方法（Phase vs Task / Milestone、时间边界、Checklist） |
| `references/examples.md` | 对话案例集（涵盖逐层引导、快车道、Challenge 与变更传播） |
| `templates/roadmap.md` | 完整版 Roadmap 输出模板 |
| `templates/roadmap-lite.md` | 轻量版 Roadmap 输出模板 |

## License

[MIT](./LICENSE)
