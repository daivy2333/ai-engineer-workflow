# 项目记忆模板

M、I 和里程碑条目各用一个文件，字段行使文件可被 grep 检索。初始化后按项目事实填充，不创建占位条目。

## 目录

- Project Model
- References
- Improvements
- Milestones
- 状态文档

## 条目文件通用规则

- 文件名：`<编号>-<主题>.md`，主题用小写连字符。
- 编号：读取现有文件名和 git 历史取得最大编号后递增，删除过的编号不复用。
- 每个文件以字段行开头（`- **字段**：值`），目录内容用 `ls` 列出，按状态和主题用 `grep '^\- \*\*Status\*\*'`、`grep -l '<主题>'`。
- 归档即删除文件，git 历史保全全文；恢复用 `git log --diff-filter=D -- <路径>` 定位删除提交后 `git show <提交>:<路径>`。
- 条目文件只使用下文模板的字段和小节，不新增模板之外的内容（公共规则 › 信息路由）。

## Project Model

路径：`.agents/memory/project-model/Mxx-<topic>.md`

项目规范：用户发布、约束 agent 在本项目工作方式与倾向的规则（如全量测试分批串行执行），不是产品行为描述。新 M 由用户指令建立或修订，agent 只在结果中列候选。速查路径和路径表属 R，不设 M。

分类：architecture、domain、quality、security、compatibility、runtime。

```markdown
# Mxx <标题>

- **分类**：architecture | domain | quality | security | compatibility | runtime
- **范围**：<适用的模块或工作方式>
- **不变量**：<规则正文>
- **证据**：<来源与落点>
- **状态**：active | superseded-by <Mxx>
```

## References

路径：`.agents/memory/references.md`

只登记目录树和 SNAPSHOT 之外的外部指针：外部文档、URL、上游依赖，以及仓库外的产物。项目内已有路径的产物不登记 R，包括 analysis、Runbook、Issue、change 和 M/I/MS 条目，这些用 `ls` 和 `grep` 检索。

```markdown
## Rxx <标题>

- **类型**：external-doc | dependency
- **路径或 URL**：<位置>
- **版本或日期**：<版本或日期>
- **用途**：<检索线索，不复制正文>
- **状态**：active | [ARCHIVED YYYY-MM-DD]
```

## Improvements

路径：`.agents/memory/improvements/Ixx-<topic>.md`

记录用户主动提供的模块级未来方向，agent 不产生 I 候选。批准实施时纳入 change 或 milestone，并把原条目状态改为 `promoted`。

```markdown
# Ixx <标题>

- **方向**：<要做什么>
- **依据**：<为什么>
- **影响**：<影响面>
- **状态**：proposed | promoted | declined
```

## Milestones

路径：`.agents/docs/milestones/MSxx-<topic>.md`

单条目模板与拆分规则见 `milestone-planner` 技能的 `references/milestone-template.md`。`tasks.md` 只保留路线叙述、依赖图、平衡审计和同步规则。

## 状态文档

`SNAPSHOT.md` 记录：

- 项目名称、用途和范围。
- 技术栈及版本。
- 主要模块、组件和职责边界。
- 源码、测试、文档等关键目录。
- 支持的平台和交付形态。
- 当前分支和工作区状态。
- 其他权威文档的链接，不复制其摘要。

SNAPSHOT 只包含上述七项内容，不新增其他小节。它只描述项目现在是什么。工作状态、操作流程、约束、原因和历史记录由对应文档保存；其他文档的内容概要同样不入 SNAPSHOT，只留链接。

`tasks.md` 只设四个小节和可选的候选池：

- 路线叙述、依赖关系图、平衡与拆分审计、与 change 的同步规则。
- 候选池（D-candidates）：不归入任何 milestone 的候选，写法见 `milestone-planner` 技能的 `references/milestone-template.md`。

`MSxx` 条目本身在 `.agents/docs/milestones/` 下各自成文，不进 tasks。

Milestone 与 change 数量不绑定。路线规划由 `milestone-planner` 负责，运行状态由 `docs-maintainer` 按用户指令同步。

未批准的想法不进入 tasks。AGENTS.md 不记录项目事实。
