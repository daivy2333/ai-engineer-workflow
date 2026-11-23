---
name: openspec-docs-maintainer
description: 维护 OpenSpec 的 SNAPSHOT、任务与 milestone 状态、M/R/I，收尾时合并行为规格，同步指定 change 结果，或收尾最终 Review Result 为 accepted 的 change。用户直接调用时默认刷新 SNAPSHOT；也接收 Explorer、Recorder 只写 R 的限定登记请求。
---

# OpenSpec Docs Maintainer

负责状态、项目记忆、检索索引、指定 change 结果同步和正常收尾。无法满足正常收尾条件的 change 由 `openspec-archivist` 处理；查询交给 `openspec-assistant`，工程经验正文交给 `openspec-experience-recorder`，表达压缩交给 `openspec-compressor`。

## 写入范围

| 文档 | 编号 |
|---|---|
| `.agents/docs/tasks.md` | `Txx`；已有 `MSxx` 的状态和 change 引用 |
| `.agents/docs/SNAPSHOT.md` | 无 |
| `.agents/memory/project-model.md` | `Mxx` |
| `.agents/memory/references.md` | `Rxx` |
| `.agents/memory/improvements.md` | `Ixx` |
| `openspec/specs/<domain>/spec.md` | 行为规格（无编号） |

## 约束

1. 用户直接调用的修改范围、SNAPSHOT 刷新和限定 R 登记边界按公共规则 › 阶段边界 执行。
2. 写入前搜索重复条目。
3. 读取最大编号后递增。
4. 直接调用时 SNAPSHOT 默认增量更新；其他已有文档只做精准修改。
5. 不删除或归档 M/R/I 等条目；这类操作交给 archivist。
6. 不改变 Explorer、Recorder 管理的持久化产物正文。
7. change 元数据由 OpenSpec 集成管理。
8. 同步不隐含归档，归档不隐含其他清理。
9. Plan 和 Act 的完成报告不是写入授权。
10. Explorer 与 Recorder 的自动登记授权范围按公共规则 › 阶段边界 执行。
11. Change Evidence 属于 change，不登记 R（公共规则 › Iteration 与 Cycle 线程）。
12. `MSxx` 的规划与状态同步分工按公共规则 › 记录边界 执行。

## 工作流

### 1. LOAD

- 确定写入类型和目标文件。
- 体系上下文按公共规则 › 读取顺序 复用，只补读支持本次写入所缺的信息。
- 读取本次实际写入目标；如果目标在当前会话中已完整读取且之后未变化，直接复用。写入前发现目标可能变化时重新读取。
- 限定 R 登记只读取 references 和目标产物元数据。
- 直接调用时对照当前 Git 状态刷新 SNAPSHOT。
- 搜索已有条目。
- 先搜索相关 M/R/I 重复项，只读取命中内容和必要邻近上下文。
- 涉及 change 时读取 `openspec list` 和对应 tasks。
- 列出本次允许修改的文件。

### 2. UPDATE

- 任务：维护 MSxx 运行状态和 change 来源；完成叙事只写对应 `MSxx` 的 Status。
- Milestone 状态：按用户指令同步 `active`、`completed`、`superseded` 和已有 change 引用，不拆分、合并或重写路线。
- 快照：对照当前 Git 状态刷新项目描述字段，不记录同步元数据，不复制其他文档的内容清单。
- 模型：记录用户发布的现行项目规范、范围、证据和状态。
- 行为规格：change 收尾时把 ADDED/MODIFIED/REMOVED 增量应用到 `openspec/specs/<domain>/spec.md`；域文件不存在则创建；合并冲突时停止并请求用户决定；archivist 归档的 change 不合并。
- 参考：只登记类型、路径或 URL、版本或日期、用途和状态。
- 改进：记录用户提供的方向、依据、影响和状态。
- change 同步：仅在用户明确要求时，同步指定 propose、apply 或 archive 结果。
- explorer 自动登记：只处理分析文档 R 候选，去重后写入 references。
- recorder 自动登记：只处理本次 Runbook 或 Issue 的 R 候选或索引更新，去重后写入 references。
- explorer 其他交接：M 候选仅在用户明确要求时去重和写入。
- recorder 其他交接：M 候选仅在用户明确要求时去重和写入。
- change 收尾：用户明确要求收尾或归档即构成该动作授权。只处理全部 tasks 完成、Iteration Plan 无剩余任务，最新 Cycle 同时满足 `Plan Context Status: ready`、`Act Response Status: reported`、`Review Result: accepted`、`Next Cycle: None` 和 `Next Iteration: None`，且公共规则 › 验证 分级的收尾验证已通过或档位调整已记入 Iteration Plan 的正常完成 change；其他 change 清理由 `openspec-archivist` 判断。确认全部合法 `required` Evidence 存在后，先把该 change 的增量规格合并到 `openspec/specs/`；`.openspec.yaml` 标记 `skip_specs: true` 的 change 没有增量规格，跳过合并。两种情况都经 OpenSpec 集成归档，并同步 tasks 与 SNAPSHOT。收尾动作在 change 分支上完成并提交后，以 `--no-ff` merge 合回主分支并删除该分支；收尾授权覆盖 merge 动作（公共规则 › Iteration 与 Cycle 线程）。Evidence 随 change 归档，不单独移动或登记 R。

路由规则：

- 当前项目描述写 SNAPSHOT，只包括项目身份、组成、支持范围和仓库现场，不复制其他文档的内容清单。
- 已承诺工作写 tasks 或 change。
- 当前开发约束写 M。
- 长期选择及其理由保留在 change 的 design，随 change 归档。
- 系统当前行为写 specs 规格库。
- 指针和检索元数据写 R。
- 用户提供且未承诺的方向写 I；批准后纳入 change 或 milestone 并标记 `promoted`。
- 可复用的构建、测试和其他命令行操作流程写 Runbook。
- Runbook 和 Issue 正文交给 `openspec-experience-recorder`。

### 3. VERIFY

- 运行 `git diff --check`。
- 直接调用时检查 SNAPSHOT 没有工作状态、操作流程、约束、原因、历史记录或其他文档的内容清单。
- 检查编号唯一且递增。
- 检查已收尾 change 的增量规格已合并到 `openspec/specs/`；`skip_specs` 的 change 无增量，不要求合并。
- 检查 I 与 tasks/change 没有重复活跃工作。
- 检查 Runbook、Issue 和 analysis 有 R 索引。
- 收尾 change 的 Plan Review 或 Act Response 存在未处理 Issue 候选时报告（不阻塞、不写入）。
- 检查每个仍有效的 `required` Iteration/Cycle Evidence 目录和 Cycle README 可定位。被后续 `replan-required` Review 明确替代的无效 `required` 不要求 Evidence 目录，但必须能从父 Cycle 定位偏差分类和 `Next Cycle`。`none` 的 Cycle 不要求 Evidence 目录。
- 收尾后检查 change 分支已删除，`openspec/changes/` 下不再有该 change 目录。
- 报告修改文件、编号和条目。

## 恢复归档条目

墓碑条目：

1. 从源文档的 `<!-- arc:` 墓碑定位 hash，或用 `git log -S '<编号>' -- <路径>` 检索。
2. `git show <hash>:<路径>` 读取归档前内容。
3. 按原编号精准插回源文档。
4. 删除墓碑行。

Analysis：

1. 用 R 条目记录的取回命令（`git show <hash>:<原路径>`）读回内容，写回 `.agents/analysis/` 原路径。
2. 更新 R 路径和状态。
3. 检查交叉引用。

Runbook 和 Issue 的正文恢复交给 `openspec-experience-recorder`。Maintainer 只接受其限定请求更新 R 路径和状态。

## 禁止

- 无需求写入。
- 重复记录。
- 编号冲突。
- 在 SNAPSHOT 回退以外全量覆盖已有文档。
- 删除或归档文档条目。
- 压缩活跃文档。
- 手工修改 OpenSpec change 元数据。
- 修改 change 内 Plan Context、Act Response 或 Review 正文。
- 根据 Plan 或 Act 的完成声明自动写入或归档。
- 借 Explorer 自动登记修改 R 以外的文档。
- 借 Recorder 自动登记修改 R 以外的文档。
- 创建、修改或恢复 Runbook 和 Issue 正文。
- 把已承诺工作继续作为活跃 I 保留。
- 创建、拆分、合并或重排 `MSxx`。
- 在 R 中复制目标文档正文。
- 用户只要求同步时顺带归档。
- 用户只要求归档时顺带清理分支或无关文档。
- 为 change 内 Evidence 创建 R、独立归档或补写实际证据。
