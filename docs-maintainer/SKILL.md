---
name: docs-maintainer
description: 维护 SNAPSHOT、模块条目、milestone 状态、M/I 条目和外部指针，同步指定 change 结果，或收尾最终 Review Result 为 accepted 的 change。用户直接调用时默认刷新 SNAPSHOT。
---

# Docs Maintainer

负责状态、项目记忆、外部指针、指定 change 结果同步和正常收尾。无法满足正常收尾条件的 change 由 `archivist` 处理；查询交给 `assistant`，工程经验正文交给 `experience-recorder`，表达压缩交给 `compressor`。

## 写入范围

| 文档 | 编号 |
|---|---|
| `.agents/docs/tasks.md` | 已有 `MSxx` 的状态和 change 引用 |
| `.agents/docs/milestones/MSxx-<topic>.md` | 已有 `MSxx` 的状态和 change 引用 |
| `.agents/docs/SNAPSHOT.md` | 无 |
| `.agents/docs/modules/MODxx-<topic>.md` | `MODxx` |
| `.agents/memory/project-model/Mxx-<topic>.md` | `Mxx` |
| `.agents/memory/references.md` | `Rxx`（外部指针） |
| `.agents/memory/improvements/Ixx-<topic>.md` | `Ixx` |

## 约束

1. 用户直接调用时默认刷新 SNAPSHOT；不涉及 change 收尾时，除 SNAPSHOT 外只修改用户点名的内容。
2. 写入前用 `grep` 和 `ls` 搜索重复条目。
3. 编号读取现有文件名和 git 历史的最大值后递增，不复用已删除编号。
4. 直接调用时 SNAPSHOT 默认增量更新；其他已有文档只做精准修改。
5. 不删除或归档 M/I/MS/MOD 条目和 references 行；这类操作交给 archivist。
6. 不改变 Explorer、Recorder 管理的持久化产物正文。
7. change 通过 `.agents/changes/<change>/` 目录表达，目录建立和删除即 change 生命周期。
8. 同步不隐含归档，归档不隐含其他清理。
9. Plan 和 Act 的完成报告不是写入授权。
10. Change Evidence 属于 change，不登记 R。
11. milestone-planner 负责 `MSxx` 的路线结构，本技能只同步其运行状态和 change 引用。
12. 模块条目只描述当前职责与行为边界，不写实现细节、需求场景、测试结果或历史；不凭猜测补写未确认行为。
13. `AGENTS.md` 不在本技能写入范围。

## 工作流

### 1. LOAD

- 确定写入类型和目标文件。
- 体系上下文按公共规则 › 读取顺序 复用，只补读支持本次写入所缺的信息。
- 读取本次实际写入目标；如果目标在当前会话中已完整读取且之后未变化，直接复用。写入前发现目标可能变化时重新读取。
- 直接调用时按 公共规则 › 信息路由 刷新 SNAPSHOT；分支和工作区状态直接读 Git，不写入 SNAPSHOT。
- 用 `ls` 列出目录内容、用 `grep` 按主题和状态取命中条目，只读取命中文件和必要邻近上下文。
- 涉及 change 时读取 `.agents/changes/` 目录内容和对应 tasks。
- 涉及模块条目或 change 收尾时，读取 `.agents/docs/modules/`、accepted design、Act Response 和相关代码。
- 列出本次允许修改的文件。

### 2. UPDATE

- 任务：维护 MSxx 运行状态和 change 来源；完成叙事只写对应 `MSxx` 文件的 Status。
- Milestone 状态：按用户指令同步 `active`、`completed`、`superseded` 和已有 change 引用，不拆分、合并或重写路线。
- 快照：只刷新项目身份、技术栈及版本、支持的平台和交付形态三个固定小节；不写模块、目录、功能清单、操作流程、工作流约束、状态、历史、仓库现场或同步时间。
- 工作流行为约束：按用户指令创建、修改或关闭 M 条目，记录范围、规则、依据和状态；可按用户指令保留或修改条目内的 `## 模板` 节；`init` 首次生成的默认 M 与用户条目同等，无来源区分，不覆盖已有或补建被 `disabled`/删除的条目；不写模块行为描述、接口 schema、产品需求、选择历史或项目事实。
- 模块条目：按用户指令或 change 收尾创建或更新受影响条目，写清状态、路径、职责、行为和边界；路径指向实际代码，只有行为边界变化才更新，纯实现调整不改。
- 参考：只登记外部指针的类型、路径或 URL、版本或日期、用途和状态；项目内产物不登记。
- 改进：记录用户提供的方向、依据、影响和状态。
- change 同步：仅在用户明确要求时，同步指定 propose、apply 或 archive 结果。
- change 收尾：用户明确要求收尾或归档即构成该动作授权。只处理全部 tasks 完成、Iteration Plan 无剩余任务，最新 Cycle 同时满足 `Plan Context Status: ready`、`Act Response Status: reported`、`Review Result: accepted`、`Next Cycle: None` 和 `Next Iteration: None`，且按 `act` 技能验证规则分级的收尾验证已通过或档位调整已记入 Iteration Plan 的正常完成 change；其他 change 清理由 `archivist` 判断。收尾前确认该 change 的 worktree 已移除，change 分支未被其他 worktree 检出。确认全部合法 `required` Evidence 存在后，在主工作区检出该 change 分支，同步 tasks、milestones、SNAPSHOT，并更新受影响的模块条目（无行为边界变化则不改）后提交收尾改动，再 `git rm -r .agents/changes/<name>` 提交删除；随后以 `--no-ff` merge 合回主分支并删除该分支，收尾授权覆盖 merge 动作。change 目录由此退出主分支：删除提交在 change 分支上，merge 的第二父是删除提交，全文保留在第二父的父提交中（`git show <merge>^2^:.agents/changes/<name>/<file>`）。Evidence 随 change 删除，不单独移动或登记 R。前置条件不满足或任一 git 操作失败（worktree 仍被检出、分支不符、合法 `required` Evidence 缺失、merge 冲突、分支受保护或删除分支失败）时停止收尾，不使用 force 或绕过保护，中止未完成的 merge（如 `git merge --abort`），保留当前分支和现场并向用户报告，由用户决定或交 `archivist` 处理。

路由规则：

- 当前项目描述写 SNAPSHOT，只包括项目身份、技术栈及版本、支持的平台和交付形态，不复制其他文档的内容概要。
- 已承诺工作写 tasks 或 change。
- 工作流、需求、设计、验证与评审规范写 M；模块行为描述、接口 schema、产品需求、选择历史和项目事实不写 M。
- 模块职责、路径与对外行为边界写模块条目（MODxx）；同一模块只保留一个条目。
- 选择及其成立前提保留在 change 的 design，随 change 归档。
- 目录树之外的外部指针写 R。
- 用户提供且未承诺的方向写 I；批准后纳入 change 或 milestone，状态改为 `promoted`。
- 可复用的构建、测试和其他命令行操作流程写 Runbook。
- Runbook 和 Issue 正文交给 `experience-recorder`。

### 3. VERIFY

- 运行 `git diff --check`。
- 直接调用时检查 SNAPSHOT 只含项目身份、技术栈及版本、支持的平台和交付形态三节，无模块、目录、功能清单、状态、历史或仓库现场。
- 涉及模块条目时检查字段完整、路径存在、无模板外小节，行为边界与 accepted change、Act Response 或用户指令一致；无依据时不补写。
- 检查编号唯一且与 git 历史不冲突。
- 检查 I 与 tasks/change 没有重复活跃工作。
- 检查 references 只登记外部指针，没有登记项目内产物。
- 对照模板检查小节和字段，确认没有模板之外的小节：M/I 条目、MOD 条目、SNAPSHOT 和 tasks 对照 `init` 技能的 `references/memory-templates.md`，`MSxx` 对照 `milestone-planner` 技能的 `references/milestone-template.md`；M 条目可含可选的 `## 模板` 节及命名模板，除此之外不得新增小节；M 状态只为 `active`、`disabled` 或 `superseded-by <Mxx>`。
- 收尾 change 的 Plan Review 或 Act Response 存在未处理 Issue 候选时报告（不阻塞、不写入）。
- 检查每个仍有效的 `required` Iteration/Cycle Evidence 目录和 Cycle README 可定位。被后续 `replan-required` Review 明确替代的无效 `required` 不要求 Evidence 目录，但必须能从父 Cycle 定位偏差分类和 `Next Cycle`。`none` 的 Cycle 不要求 Evidence 目录。
- 收尾后检查 change 分支已删除，`.agents/changes/` 下不再有该 change 目录。
- 报告修改文件、编号和条目。

## 恢复归档条目

条目文件（M/I/MS、MOD、Analysis）：

1. `git log --diff-filter=D --oneline -- <原路径>` 定位删除提交。
2. `git show <提交>:<原路径>` 读回内容，写回原路径。
3. 检查同名冲突和交叉引用。

文件内条目（references 行、tasks 段落）：从源文档的 `<!-- arc:` 墓碑定位 hash，`git show <hash>:<路径>` 读取归档前内容，按原位置精准插回并删除墓碑行。

Runbook 和 Issue 的正文恢复交给 `experience-recorder`。

## 禁止

- 无需求写入。
- 重复记录。
- 编号冲突。
- 在 SNAPSHOT 刷新以外全量覆盖已有文档。
- 向模块条目写入实现细节、需求场景、测试结果或变更历史。
- 修改 `AGENTS.md`。
- 删除或归档文档条目。
- 压缩活跃文档。
- 手工移动或删除 change 目录以模拟收尾。
- 修改 change 内 Plan Context、Act Response 或 Review 正文。
- 根据 Plan 或 Act 的完成声明自动写入或归档。
- 创建、修改或恢复 Runbook 和 Issue 正文。
- 把已承诺工作继续作为活跃 I 保留。
- 创建、拆分、合并或重排 `MSxx`。
- 在 R 中登记项目内产物或复制目标文档正文。
- 用户只要求同步时顺带归档。
- 用户只要求归档时顺带清理分支或无关文档。
- 为 change 内 Evidence 创建 R、独立归档或补写实际证据。
- 在持久化文档里新增模板之外的小节。
- 在收尾前提不满足或 git 操作失败时强行合并、使用 force 删除分支或绕过分支保护。
