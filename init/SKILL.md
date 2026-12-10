---
name: init
description: 初始化或升级项目规则、状态、change 和项目记忆体系。用于新项目创建 AGENTS.md 公共规则、.agents/ 文档结构和 memory 项目记忆；技能由用户级装载，Cycle 模板随 plan 技能分发，均不生成项目级副本。
---

# Init

初始化项目规则和文档结构。生成内容使用通用能力术语，不把 Claude Code、OpenCode 或 Codex 的专属工具写成流程前提。

## 必读引用

- 生成 `AGENTS.md` 前完整读取 [references/agents-template.md](references/agents-template.md)。
- 生成 memory 记忆文件前完整读取 [references/memory-templates.md](references/memory-templates.md)。

## Phase 0：环境检查

使用任务追踪能力为每个 Step 单独记录状态和证据。

1. 分别检查：
   - `.agents/`
   - `AGENTS.md`
2. 检查 Git 状态和现有用户修改。
3. 任一目标已存在时先确定处理策略。AGENTS 和 SNAPSHOT 可重建；其他文档不覆盖原内容。

## Phase 1：项目分析

记录：

- 项目类型、语言和版本。
- 主要模块、组件和职责边界。
- 源码、测试和文档目录。
- 支持的平台和交付形态。
- Git 分支和工作区状态。
- 现有规则文件。
- Claude Code、OpenCode、Codex 中需要支持的平台。

## Phase 2：项目记忆

按 [references/memory-templates.md](references/memory-templates.md) 创建或合并：

- `.agents/memory/project-model/`：一条目一文件，`Mxx-<topic>.md`
- `.agents/memory/references.md`：外部指针条目
- `.agents/memory/improvements/`：一条目一文件，`Ixx-<topic>.md`

已有内容时合并，保留有效条目和编号；编号读取现有文件名和 git 历史的最大值后递增，不复用已删除编号。条目文件以模板定义的字段行开头。

公共规则只存在于 `AGENTS.md`，不创建单独的规则文件。

`.agents/analysis/`、`.agents/runbooks/` 和 `.agents/issues/` 是按需产物目录。没有内容时不创建占位文件。

Analysis 由 `explorer` 创建。Runbook 和 Issue 由 `experience-recorder` 根据已发生且有证据的过程创建。

## Phase 3：状态文档

按职责处理：

- 重建 `.agents/docs/SNAPSHOT.md`。
- 创建或合并 `.agents/docs/tasks.md` 的路线叙述、依赖图和同步规则。
- 创建 `.agents/docs/milestones/` 目录，一条目一文件。

SNAPSHOT 记录当前项目描述，不记录工作状态、操作流程、约束、原因或历史，不复制其他文档的内容概要。milestone 条目使用 `MSxx`，tasks 承载路线叙述、依赖图和 `Txx` 任务。

Cycle 文件由 `plan` 按其技能内模板创建，`.agents/docs/` 下不设 templates 目录，不生成模板副本。change 位于 `.agents/changes/<change>/`，Evidence 在 change 内按 Iteration/Cycle 分层并由 Act 按需创建；初始化时不创建占位目录。

## Phase 4：公共规则

按 [references/agents-template.md](references/agents-template.md) 的模板目录生成全部章节。已有 `AGENTS.md` 时按模板合并，保留项目原有说明。禁止把任何平台专属任务 API、agent 配置或工具名写成唯一合法实现。

## Gate

完成前逐项验证：

- `AGENTS.md` 只有一个公共规则来源，章节与模板目录一致。
- `AGENTS.md` 不包含项目名称、技术栈、分支、路径现状或具体命令。
- 公共读取规则要求复用当前会话中来源明确且未变化的体系上下文，并明确 Assistant 不替代代码调查或实际操作对象检查。
- 默认工作模式已生成：默认直接执行，需要用户确认的四种情形齐全。
- 路由表包含 `review`、`quality-review` 和 `ui-design`，这三个技能与 plan、act 一样存在于用户级技能目录。
- `AGENTS.md` 里的规则引用都能定位：`公共规则 › 小节` 对应模板里的章节名。
- 当前项目描述只位于 SNAPSHOT。
- 可复用的构建、测试和其他命令行操作流程进入 Runbook。
- SNAPSHOT 不包含工作状态、操作流程、约束、原因或历史。
- 持久化文档只用模板定义的小节和字段；各文档模板已写明这条限制。
- assistant 是只读角色。
- Maintainer 是日常状态和项目记忆写入者，负责指定 change 结果同步和正常收尾；无法满足正常收尾条件的 change 由 Archivist 处理。
- experience-recorder 是 Runbook 和 Issue 正文的唯一写入者。
- milestone-planner 负责 `MSxx` 的路线结构，Maintainer 只同步其运行状态；milestone 条目含退出标准字段。
- 活跃项目记忆使用 `M`、`R`、`I` 编号：M 和 I 为目录下的条目文件，R 为 references.md 的条目行。
- 记忆目录与 references.md 存在且字段结构完整，`ls` 与 `grep` 可检索条目。
- skill frontmatter 只使用三端共同字段 `name` 和 `description`。
- 所有引用文件存在。
- 本 skill 能运行即证明技能组已装载；项目内不生成技能副本，装载入口由 README 的安装说明提供。
- Cycle 文件由 plan 按技能内模板创建，`.agents/docs/` 下无 templates 目录。
- change 目录支持逻辑 Iteration Plan；`rework-required` 和 `replan-required` 在同一 Iteration 内创建对应后继 Cycle，只有后者修改未完成计划。
- tasks 承载路线叙述、依赖图和 `Txx` 任务，milestone 条目各自成文，且 milestone 与 change 数量不绑定。
- Cycle 格式默认省略 Persisted Evidence 节，设 `required` 须满足白名单并回答 Evidence 规则的四问；Evidence 按需创建且不登记 R，无效 `required` 进入 blocked Plan Review。
- 身份证明机制的禁令已生成，Gate 只由目标行为、状态、输出或错误结果通过。
- Issue 同类排查规则已生成。
- Cycle 格式能记录 `Review Result: pending → accepted | rework-required | replan-required`、Acceptance gap 和收敛状态。
- Cycle 格式能记录 Experience Candidates，没有候选时写 `None`，且候选不构成 Recorder 授权。
- 活跃 change 通过 `.agents/changes/` 目录存在性表达。
- Git diff 没有覆盖用户无关内容。

## 输出

- 检测结果。
- 创建和合并的文件。
- 记忆条目编号。
- 按需产物目录的支持状态。
- 跳过项及原因。
- 需要用户决定的冲突。

## 禁止

- 把 AI 工具列为 Git co-author。
- 覆盖用户无关的已有文档；AGENTS 和 SNAPSHOT 的重建除外。
- 创建重复规则文件。
- 只检查一个目录就推断初始化完成。
- 使用某个平台专属 frontmatter 破坏其他平台解析。
- 把平台专属任务 API、agent 配置或工具名写成唯一合法实现。
