# paper-writing-codex-skill

[English](./README.md)

`paper-writing-codex-skill` 是一个面向 Codex、Cursor、Claude Code 及类似助手的开源 skill，用于对 LaTeX 论文做最小化、可复核、尽量编译安全的修订。它不是论文代写工具。

## 这个 Skill 的核心承诺

- 做最小化学术修订，而不是整篇重写
- 在涉及结构修改时优先保证 LaTeX 编译安全
- 提升方法、实验、图注表达，但不改变科学含义
- 规范公式表达与符号一致性
- 让作者始终掌控范围和验收标准
- 不臆造实验、数字、引用或结论
- 能局部修就不做大改
- 要求在真实环境中进行独立复核

## 适合谁使用

这个仓库适合以下用户：

- 使用 LaTeX 写论文，希望获得更稳妥的 AI 辅助
- 想润色方法部分，但不希望技术含义被改写
- 想优化实验表述，但不能接受虚构结果
- 想把图注、公式、符号和 rebuttal 文本写得更清楚
- 更偏好可审阅的小 diff，而不是不透明的整篇重写

## 这个仓库包含什么

这是一个面向学术论文修订的可复用 skill 与内容库。核心说明文件是 [SKILL.md](./SKILL.md)，其中定义了：

- 安全边界
- 操作流程
- 多 agent 的角色分工
- 最终输出格式

仓库还提供 prompts、guides、workflows、checklists 和 toy examples，方便你在 GitHub 上快速理解、试用和扩展这个 skill。

## 核心工作流

这个 skill 围绕以下流程设计：

`Plan -> Execute -> Review`

1. 先规划最小可行的修改范围。
2. 再只对目标文件做基于源内容的修订。
3. 最后在独立上下文里检查真实文件、真实 diff、真实路径和真实验证结果。

Reviewer 不应相信 Executor 的自我总结。如果复核失败，修复任务应交给新的 Executor，并进一步缩小范围。

## 它能帮你做什么

- 方法部分润色
- 公式规范化
- 实验部分措辞优化
- 图注改写与补强
- LaTeX 编译问题修复
- 投稿前自查
- 基于论文和审稿意见起草回复

## 它明确不做什么

- 从零开始写论文
- 编造实验、数据集、基线、指标或数字
- 捏造引用或结论
- 在局部修订就够的时候重写整篇论文
- 未经明确要求就改动作者的论点、结构或符号体系

## 快速开始

1. 先阅读 [SKILL.md](./SKILL.md)。
2. 从 [prompts/](./prompts/README.md) 里选一个任务 prompt。
3. 如有需要，再看 [examples/](./examples/README.md) 里的示例。
4. 给助手提供真实的 LaTeX 源文件、目标段落、编译日志或审稿意见。
5. 明确要求助手严格遵循本仓库定义的工作流。
6. 在接受结果前，要求独立 reviewer 再过一遍。

示例请求：

```text
请使用 $paper-writing-codex-skill 润色方法部分并规范公式表达。
保持论文结构不变，避免不被原文支持的结论，并遵循 Plan -> Execute -> Review in a Real Environment。
```

## 仓库结构

```text
.
|-- .github/
|-- agents/
|-- checklists/
|-- examples/
|   |-- formula-normalization/
|   |-- latex-compile-fix/
|   `-- method-section-revision/
|-- guides/
|-- prompts/
|-- references/
|   `-- style-notes/
|-- workflows/
|-- README.md
|-- README.zh-CN.md
`-- SKILL.md
```

## 如何使用这个仓库

- 把 [SKILL.md](./SKILL.md) 当作交给助手的核心说明文件。
- 用 [prompts/](./prompts/README.md) 作为不同任务的起始 prompt。
- 用 [guides/](./guides/README.md) 查看编辑原则和写作规则。
- 用 [workflows/](./workflows/README.md) 查看多 agent 执行模式。
- 用 [checklists/](./checklists/README.md) 做复核和验收。
- 用 [examples/](./examples/README.md) 理解这个仓库倡导的“改动小，但收益大”的修订风格。


## 多 Agent 设计

这个仓库强调角色分离：

- Planner Agent：定义最小可行的修改计划
- Executor Agent：只在批准范围内执行修改
- Independent Reviewer Agent：在新上下文里检查真实仓库状态

复核必须基于真实环境：

- 真实文件
- 真实 diff
- 真实路径
- 可获得的真实编译或验证输出
- 是否真正符合仓库承诺的内容质量

## 贡献说明

欢迎贡献，尤其欢迎能提升安全性、清晰度和可复核性的改进。

- 提交 PR 前先阅读 [CONTRIBUTING.md](./CONTRIBUTING.md)。
- 不要提交真实未公开论文 PDF 或私有稿件材料。
- 优先贡献小而清晰、便于检查的 prompts、guides、workflows、checklists 和 examples。
- 保持仓库“不是论文代写工具”的定位不变。

## 许可证

本项目采用 [MIT License](./LICENSE)。
