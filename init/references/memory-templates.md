# 项目持久化文档模板

M、I、里程碑和模块条目各用一个文件，字段行使文件可被 grep 检索。初始化只生成目录、固定文档骨架和首次初始化的默认 M 规范，其他内容由后续流程按事实填充，不创建占位条目。

## 目录

- Project Model
- References
- Improvements
- Milestones
- Modules
- 状态文档

## 条目文件通用规则

- 文件名：`<编号>-<主题>.md`，主题用小写连字符。
- 编号：读取现有文件名和 git 历史取得最大编号后递增，删除过的编号不复用。
- 标题后紧跟字段行（`- **字段**：值` 或 `- Status: 值`），目录内容用 `ls` 列出，按状态和主题用 `grep`（如 `grep -l 'active' .agents/docs/milestones/*.md`、`grep -l '<主题>'`）。
- 归档即删除文件，git 历史保全全文；恢复用 `git log --diff-filter=D -- <路径>` 定位删除提交后 `git show <提交>:<路径>`。
- 条目文件只使用下文模板的字段和小节，不新增模板之外的内容（公共规则 › 信息路由）。

## Project Model

路径：`.agents/memory/project-model/Mxx-<topic>.md`

工作流行为约束：本项目中工作流行为的规则，包括 `init` 首次初始化生成的默认规范和用户建立或修改的条目（如测试与验证规范、停止阈值、需确认情形、缺陷排查、方案范围、需求分析与方案选择、设计与界面设计、评审规范）。所有 M 条目同等，不区分默认或用户来源；生成后由用户决定修改、标为 `disabled` 或删除。`init` 的默认生成使用固定 topic 后缀：`verification-policy`、`stop-policy`、`confirmation-policy`、`defect-policy`、`execution-policy`、`requirements-policy`、`design-policy`、`review-policy`，正文见 `init` 技能的 `references/default-m-policies.md`。后续 init 不覆盖已有条目，也不补建被删除或 `disabled` 的条目。

用户通过 `docs-maintainer` 按用户指令建立、修改或关闭 M；agent 只在结果中列候选（`init` 首次默认生成除外）。M 不保存模块行为描述、接口 schema、产品需求、选择历史或项目事实；速查路径和路径表属 R，不设 M。

M 承载本项目的公共工作流规范；与当前用户明确指令冲突时以用户指令为准；多条 active M 冲突或无法确定时询问用户。各 skill 只读取与当前阶段或场景匹配的 active M；`disabled` 条目忽略；缺失或 `disabled` 视为该规范未设置，不设隐藏默认回退，核心流程按 skill 的最小职责执行。

M 条目可附带可选的 `## 模板` 节，用于承载伸缩型文档的骨架，其下每个 `### <模板名>` 对应一个模板。技能只读取适用 active M 中对应名称的模板；模板缺失或对应 M 被 `disabled` 时使用核心最小产物骨架，不设隐藏默认模板。多个 active M 提供同名模板且内容冲突时，按用户指令处理；仍无法确定时询问用户。模板只作用于 `proposal`、`design`、评审检查表等伸缩型文档，不改变 Cycle、tasks、Act Response、Review Result 等协议文件的结构和字段。

````markdown
# Mxx <标题>

- **范围**：<适用的 skill、流程阶段或工作场景>
- **规则**：<工作流行为规范>
- **依据**：<用户指令、证据或原因>
- **状态**：active | disabled | superseded-by <Mxx>

## 模板

### <模板名>
```markdown
<可选：模板正文；仅伸缩型文档使用>
```
````

## References

路径：`.agents/memory/references.md`

文件以 `# References` 开头。只登记目录树之外的外部指针：外部文档、URL、上游依赖，以及仓库外的产物。项目内已有路径的产物不登记 R，包括 analysis、Runbook、Issue、change 和 M/I/MS/MOD 条目，这些用 `ls` 和 `grep` 检索。

```markdown
## Rxx <标题>

- **类型**：external-doc | dependency
- **路径或 URL**：<位置>
- **版本或日期**：<版本或日期>
- **用途**：<检索线索，不复制正文>
- **状态**：active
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

## Modules

路径：`.agents/docs/modules/MODxx-<topic>.md`

模块条目描述项目当前按模块划分的职责与行为边界，供快速了解模块负责什么、不负责什么。不保存需求场景、实现细节、接口 schema、测试结果或变更历史；模块变复杂时拆分条目或把细节留在对应文档，不扩写单条。条目由 `docs-maintainer` 或直接执行按事实创建和更新。

```markdown
# MODxx <模块名>

- **状态**：active | superseded-by <MODxx>
- **路径**：`<顶层路径>`（可多个）
- **职责**：<一句话说明模块存在目的>
- **行为**：<当前对外可观察行为、状态变化与失败语义；2–4 条短句>
- **边界**：<明确不负责的内容与相邻模块分工；1–2 条短句>
- **关联**：<相关 MODxx、`formal/README.md` 或对应 Lean 模型；可选>
```

- 路径写仓库内顶层目录或入口文件；内部文件、测试辅助、注入点、生成物和本地目录不单列。
- 条目只使用上述字段，不新增其他小节；`关联` 可省略。
- 需要定位形式化模型时，可在 `关联` 中填写 `formal/README.md` 或对应 Lean 模型路径；证明范围和假设由 `formal/README.md` 及对应 change 记录。
- 写入前核对实际代码或 accepted 的 change 结论，不凭猜测补写行为。

## 状态文档

`SNAPSHOT.md` 只保存项目入口信息，只使用以下固定三节，不新增或删除小节：

```markdown
# SNAPSHOT

## 项目身份

- **名称**：<项目名>
- **用途**：<一两句说明项目解决的问题>
- **范围**：<项目边界与明确不做的内容>

## 技术栈及版本

- **<技术层>**：<主要语言、运行时、框架、存储；版本只写影响兼容判断的>

## 支持的平台和交付形态

- **交付形态**：<库、CLI、服务、Web 应用等>
- **支持平台**：<操作系统或运行环境>
```

SNAPSHOT 不保存模块、目录、功能清单、工作状态、操作流程、工作流约束、原因、历史记录、仓库现场或文档地图。这些内容按类型写入对应产物：模块职责与路径写模块条目，工作流行为约束写 M，产品能力与使用写 README 或产品文档，操作流程写 Runbook，工作状态写 milestones、tasks 或 change。SNAPSHOT 只在项目身份、技术栈或交付形态变化时刷新。

默认 M 条目使用固定 topic 后缀，编号 `Mxx` 按现有文件名和 git 历史的最大编号递增；默认条目和用户条目使用同一模板（含可选 `## 模板` 节），不添加来源字段。

`tasks.md` 只设四个小节和可选的候选池：

```markdown
# Tasks

## 路线叙述

## 依赖关系图

## 平衡与拆分审计

## 与 change 的同步规则
```

候选池（D-candidates）：不归入任何 milestone 的候选，写法见 `milestone-planner` 技能的 `references/milestone-template.md`。

`MSxx` 条目本身在 `.agents/docs/milestones/` 下各自成文，不进 tasks。

Milestone 与 change 数量不绑定。路线规划由 `milestone-planner` 负责，运行状态由 `docs-maintainer` 按用户指令同步。

未批准的想法不进入 tasks。AGENTS.md 不记录项目事实，由 `init` 按最新模板生成或刷新。
