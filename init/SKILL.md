---
name: init
description: 初始化项目规则、状态文档、模块条目目录和项目记忆结构；重新触发时按最新模板刷新 AGENTS.md。不分析项目，不规划路线。
---

# Init

初始化项目持久化结构和公共规则。只生成模板和目录，不读取项目代码或文档，不分析项目，也不规划里程碑、模块条目或 change。

## 必读引用

- 生成或刷新 `AGENTS.md` 前完整读取 [references/agents-template.md](references/agents-template.md)。
- 创建项目文档骨架前完整读取 [references/memory-templates.md](references/memory-templates.md)。
- 首次初始化生成默认 M 前完整读取 [references/default-m-policies.md](references/default-m-policies.md)。

## Phase 0：环境检查

使用任务追踪能力为每个 Step 单独记录状态和证据。

1. 分别检查 `.agents/` 和 `AGENTS.md` 是否存在。
2. 检查 Git 状态和现有用户修改。
3. 检查用户级技能目录是否包含所需技能；缺失时在输出中报告，不阻塞初始化。

## Phase 1：生成持久化产物

只执行以下操作：

1. 按 [references/agents-template.md](references/agents-template.md) 用最新模板整体生成或刷新 `AGENTS.md`。已有 `AGENTS.md` 直接覆盖为最新模板，不合并旧内容。
2. 确保以下目录存在：
   - `.agents/docs/milestones/`
   - `.agents/docs/modules/`
   - `.agents/memory/project-model/`
   - `.agents/memory/improvements/`
3. 以下文件缺失时按 [references/memory-templates.md](references/memory-templates.md) 创建；已存在时保留，不覆盖、不合并：
   - `.agents/docs/SNAPSHOT.md`：固定三节模板。
   - `.agents/memory/references.md`：以 `# References` 开头的空文档，不创建占位 R 条目。
4. 首次初始化（Phase 0 检测到 `.agents/` 与 `AGENTS.md` 均不存在）时，按 [references/default-m-policies.md](references/default-m-policies.md) 生成九个默认 M 条目，topic 固定为 `verification-policy`、`stop-policy`、`confirmation-policy`、`defect-policy`、`execution-policy`、`requirements-policy`、`design-policy`、`review-policy`、`output-policy`；文件名 `<Mxx>-<topic>.md`，编号按现有文件名和 git 历史的最大编号递增，正文标题中的 `<Mxx>` 替换为分配编号，`状态` 写 `active`；条目内的可选 `## 模板` 节按原文生成。生成后即为普通 M，不添加来源标记。项目已存在时不生成或补建默认 M。
5. 不读取项目代码、README 或历史文档，不生成项目描述、用户自定义 M/I 条目或模块条目，不规划里程碑。
6. 已有 M/I/R、里程碑、模块条目和 change 内容保留，不覆盖、不合并、不重新编号；用户修改、`disabled` 或删除的 M 条目不恢复。

`.agents/analysis/`、`.agents/runbooks/` 和 `.agents/issues/` 是按需产物目录；没有内容时不创建占位文件。change 位于 `.agents/changes/<change>/`，Evidence 在 change 内按 Iteration/Cycle 分层并由 Act 按需创建；初始化时不创建占位目录。

Cycle 文件由 `plan` 按其技能内模板创建，`.agents/docs/` 下不设 templates 目录，不生成模板副本。

## Gate

完成前逐项验证：

- `AGENTS.md` 为最新模板的完整生成结果，章节与模板目录一致，无旧项目内容残留。
- `AGENTS.md` 不包含项目名称、技术栈、分支、路径现状或项目专属的构建、测试、部署命令。
- 公共读取规则要求复用当前会话中来源明确且未变化的体系上下文，并明确 Assistant 不替代代码调查或实际操作对象检查。
- 默认工作模式已生成：默认直接执行；进入 plan-act 的两种来源、需确认情形和最小成本路径引用适用 active M（默认 `confirmation-policy`）；直接执行包含模块行为边界变化时同步模块条目的规则。
- 路由表包含 `review`，界面设计指向 `plan`。
- 行为约束包含只读专家咨询原则、统一 `expert` 引用和直接执行限制，并指向可定位的专家咨询规则。
- `AGENTS.md` 里的规则引用都能定位：`公共规则 › 小节` 对应模板里的章节名。
- 缺失时创建的 SNAPSHOT 只含项目身份、技术栈及版本、支持的平台和交付形态三节；已有文件未被覆盖。
- 模块条目目录存在；初始化不生成模块条目占位文件。
- 里程碑目录存在；初始化不创建 `.agents/docs/tasks.md`。
- 固定模板文档只用模板定义的小节和字段；design、proposal 等伸缩型文档按对应技能和适用 active M 模板定义的结构展开。
- 首次初始化按 [references/default-m-policies.md](references/default-m-policies.md) 生成九个固定 topic 的默认 M 条目（含文件定义的条目内 `## 模板` 节）；已有项目不生成或补建，不覆盖已有条目或恢复用户 `disabled`/删除的条目；M 条目无默认/用户来源区分。
- 可调工作流规范只写默认 M 或用户 M，不在 AGENTS 重复正文；`AGENTS.md` 只含角色职责、路由、产物权威、状态/授权语义和不可削弱的底线。
- 活跃项目记忆使用 `M`、`R`、`I` 编号：M 和 I 为目录下的条目文件，R 为 references.md 的条目行。
- 记忆目录与 references.md 存在；references.md 只含标题或合法 R 条目，无占位条目；`ls` 与 `grep` 可检索条目；M 模板包含 `disabled` 状态。
- Cycle 文件由 plan 按技能内模板创建，`.agents/docs/` 下无 templates 目录。
- change 目录支持逻辑 Iteration Plan；`rework-required` 和 `replan-required` 在同一 Iteration 内创建对应后继 Cycle，只有后者修改未完成计划。
- milestone 条目各自成文，且 milestone 与 change 数量不绑定。
- Cycle 格式默认省略 Persisted Evidence 节，设 `required` 须满足白名单并回答 Evidence 规则的四问；Evidence 按需创建且不登记 R，无效 `required` 进入 blocked Plan Review。
- 身份证明机制的禁令已生成，Gate 只由目标行为、状态、输出或错误结果通过。
- 默认 M `verification-policy` 包含全量验证条件、次数上限、仓库级串行锁和无法加锁时的停止处理；AGENTS 只保留真实验证底线并引用适用 M。
- 默认 M `defect-policy` 包含 Issue 登记门槛、同类排查与跨模块确认；AGENTS 保留 Recorder 权责。
- 默认 M `requirements-policy`、`design-policy`、`review-policy` 分别包含需求与方案选择、设计与界面设计、评审与检查表及各自 `## 模板` 节；对应 M 缺失或 `disabled` 时，核心流程按最小职责仍可运行。
- 默认 M `output-policy` 包含核心输出规则、禁止防御性叙述和注释规则；`AGENTS.md` 行为约束包含输出与注释遵守适用 active M（默认 `output-policy`）的指针，不重复规则正文。
- Cycle 的 Findings 和 Follow-up Decision 能记录 `Review Result: pending → accepted | rework-required | replan-required`、Acceptance gap 和收敛判断。
- Cycle 格式能记录 Experience Candidates，没有候选时写 `None`，且候选不构成 Recorder 授权。
- 活跃 change 通过 `.agents/changes/` 目录存在性表达。
- Git diff 没有覆盖用户无关内容（`AGENTS.md` 的模板刷新除外）。

## 输出

- 检测结果。
- 生成、刷新和保留的文件。
- 按需产物目录的支持状态。
- 跳过项及原因。
- 需要用户决定的冲突。

## 禁止

- 在初始化时分析项目、读取项目代码或文档、生成用户自定义 M/I 条目、生成里程碑或填充模块条目。
- 合并旧 `AGENTS.md` 内容而不是替换为最新模板。
- 覆盖用户无关的已有文档；`AGENTS.md` 的模板刷新除外。
- 覆盖已有 M 条目，或补建/恢复被用户删除或 `disabled` 的默认 M。
- 创建重复规则文件。
- 只检查一个目录就推断初始化完成。
- 把可调工作流规范正文写进 AGENTS 或在 AGENTS 与 M 重复保存。
- 使用某个平台专属 frontmatter 破坏其他平台解析。
- 把平台专属任务 API、agent 配置或工具名写成唯一合法实现。
