# 生命周期判断规则

## 目录

- 动作定义
- 分目录规则
- 条目边界

## 动作定义

**Archive（文件内条目）**

源条目移除并留墓碑 `<!-- arc: <短hash> -->`，完整内容在被删前所在提交的 git 历史中，用 `git show <hash>:<路径>` 取回。用于 references 行和 tasks 段落。

**Archive-File（条目文件）**

删除文件即归档。git 历史已保留全文，主分支不再出现该条目；恢复用 `git log --diff-filter=D -- <原路径>` 定位删除提交后 `git show <提交>:<路径>` 取回。用于 M/I/MS/MOD 条目文件、analysis、runbook、issue。

归档判据是状态：条目已完成、已失效、被替代或不再被引用即归档，不看存在时长。误录和空占位文件同样删除——git 历史保全一切，删除与归档的物理动作相同。

**Keep**

用于活跃、未解决、当前有效或受保护内容。

**Stale**

状态无法确认时标记：

```text
⚠️ STALE [YYYY-MM-DD] — 状态无法确认，建议确认、更新或归档
```

状态判定依据内容、代码、活跃 change 和交叉引用，不用存在时长推断。

**Promote**

当条目职责改变时迁移到目标类型：

- I 获准实施时，纳入 change 或 milestone，并把原条目状态改为 `promoted`。

提升写入交给 Maintainer。原条目保留编号或路径。

**Merge**

两个以上条目内容重叠超过 60% 时合并：选定保留条目（优先编号较小、内容最完整者），把其余条目的独有信息并入保留条目；被合并条目按 Archive（文件内条目）或 Archive-File（条目文件）处理，并保留恢复方式。

## 分目录规则

**milestones**

- `planned`、`ready`、`active`：Keep。
- `completed`：归档（状态已确定，Exit criteria 有验证结果）。
- `superseded`：归档，保留替代编号在 `Superseded by`。

**project-model**

- 当前有效的工作流行为约束：Keep。
- `disabled`：用户显式关闭的条目，Keep 保留用户决定，不重新启用；用户明确要求清理时按 Archive-File 处理。
- 已失效或被替代：归档。
- 模块行为描述、接口 schema、产品需求、选择历史、项目事实或其他不是工作流规范的内容：不保留在 M，提示交 Maintainer 按模块条目、README、design 或归档处理。
- 与当前用户指令或工作流冲突但无法判定：Stale。

**references**

- 有效且仍使用：Keep。
- 失效链接：Archive（删除行并留墓碑）。
- 重复登记同一目标：Merge。
- 目标路径已变化：先更新路径。
- 登记了项目内产物：改由 `ls`/`grep` 检索，删除该行并留墓碑。

**improvements**

- 未承诺且仍相关：Keep。
- 已批准：纳入 change 或 milestone，状态改 `promoted`。
- 对应 change 已归档：归档。
- 无法判断：Stale。

**Runbook**

- 仍可执行且验证有效：Keep。
- 命令或环境疑似过时：Stale。
- 被新版替代：归档。

**Issue**

- open：Keep。
- closed 且关闭指针已记录：归档。
- closed (scheduled) 的 MSxx 被 superseded：Stale，提示交 Recorder 重开。

Issue 的 M 或 Runbook 候选由 `experience-recorder` 在创建或更新时列出。Archivist 只检查引用是否存在，不在清理阶段总结缺陷经验，也不改写 Issue 状态或执行 reopen。

**analysis**

- 仍被引用或结论仍有效：Keep。
- 不再被引用且结论已进入代码、design 或 Runbook：归档。

**modules**

- 路径有效且描述当前行为边界：Keep。
- 模块已删除或被替代：归档。
- 与代码或已接受行为不一致但无法判定：Stale，提示交 Maintainer 更新或归档。
- 内容重叠或同模块重复条目：Merge，保留完整条目和各自独有的行为边界。

**SNAPSHOT**

- 符合项目入口范围（项目身份、技术栈及版本、支持的平台和交付形态）的当前项目描述：Keep。
- `stale` 状态：保留并交给 Maintainer 刷新。
- 工作状态、操作流程、工作流约束、模块、目录、功能清单、原因或历史记录：不保留在 SNAPSHOT，由 Maintainer 刷新时移出并交对应权威处理。

**tasks**

- 路线叙述、依赖图、平衡审计和同步规则：Keep。
- `MSxx` 条目本身按 milestones 规则判断。
- 未批准想法：迁移到 I 或删除误录。

**AGENTS.md**

由 `init` 按最新模板生成或刷新；Archivist 永不修改或归档，只能报告 `SUGGEST-REVIEW`。

**changes**

- 活跃：Keep。
- 满足 Maintainer 正常收尾条件：交给 Maintainer 收尾。
- 无法满足正常收尾条件且不再进行：提交用户判定，包括废弃和 legacy 非标准 change。
- 空 change：提交用户判定。
- change 内 Evidence 随 change 处理，不单独判断或归档。

## 条目边界

- 编号注释到下一个同类编号，包括 `MSxx`。
- 同级条目标题到下一个同级标题。
- 表格中每个数据行为独立条目。
- checkbox 每行为独立任务。
- 条目文件整个文件为一条目。
- 编号唯一且递增；无编号条目在写入前分配编号。
