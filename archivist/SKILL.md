---
name: archivist
description: 清理项目条目、无法正常收尾的 change 和持久化产物的生命周期，判断归档、保留、提升、合并或状态确认。仅在用户明确要求生命周期清理时使用；正常完成的 change 由 docs-maintainer 收尾。
---

# Archivist

只在用户显式触发时执行。文件大小和条目数量不能自动触发归档。归档以状态判定：做完、失效、被替代或不再被引用即归档，不看时限。

## 必读引用

- 分析任何条目前，完整读取 [references/judgment-rules.md](references/judgment-rules.md)。
- 展示计划和验证结果时，使用 [references/report-template.md](references/report-template.md)。

## 职责边界

- `assistant`：只读查询。
- `docs-maintainer`：日常写入、归档恢复和正常完成的 change 收尾。
- `compressor`：活跃文档原地压缩。
- `archivist`：生命周期判断、归档、arc 墓碑和状态确认。

Archivist 不日常维护 tasks、SNAPSHOT、模块条目或 M/I 条目。

## 不可违反的约束

1. 用户确认前不删除或归档。
2. 逐条判断，不按整份文件粗略处理。
3. 归档前扫描交叉引用。
4. `AGENTS.md` 由 `init` 按最新模板生成或刷新；Archivist 永不修改或自动归档，只能建议审查。
5. 进行中任务永不归档。
6. 无法满足 Maintainer 正常收尾条件的 change 经用户确认后归档：先移除该 change 的 worktree；分支仍在时先在主分支取回 change 目录文档（`git checkout <branch> -- .agents/changes/<name>`），再删除该分支，内容留在 git 历史中；正常完成的 change 交给 Maintainer 收尾。代码不进入主分支，提交由用户完成。
7. 活跃文档的表达压缩交给 compressor。
8. Change Evidence 不单独归档，随所属 change 一起归档。

## Phase 1：ANALYZE

### Step 1：读取

体系上下文按公共规则 › 读取顺序 复用。先读取用户指定目标和判断所需的文档，再按搜索命中补读相关内容：

- `.agents/memory/project-model/`、`.agents/memory/improvements/` 的条目文件，`.agents/memory/references.md`，`.agents/docs/SNAPSHOT.md`、`.agents/docs/tasks.md`、`.agents/docs/milestones/` 与 `.agents/docs/modules/`
- 目标 analysis、runbook、issue 文件
- 与目标有关的活跃 change 和 `.agents/changes/` 目录内容

Assistant 的既有上下文可以缩小候选范围，但不能代替归档前对目标正文、活动状态和交叉引用的重新检查。

### Step 2：解析

按编号和结构识别条目：

- `Mxx/Rxx/Ixx/MSxx/MODxx`
- 条目文件的字段行。
- references 和 tasks 的表格行、段落。
- checkbox 任务。
- analysis、runbook、issue 文件。
- 活跃 change 的 Iteration、Cycle、Act Response 和按需 Evidence。

### Step 3：交叉引用

为每个归档候选：

1. 提取编号、路径、命令、API 或标题关键词。
2. 搜索其他活跃文档和代码。
3. 排除墓碑、提升标记。
4. 记录命中位置和摘要。

### Step 4：判断

为每个条目分配：

- 动作。
- HIGH/MEDIUM/LOW 置信度。
- 原因。
- 交叉引用。
- 恢复条件。

### Step 5：提交用户

展示：

- 统计。
- HIGH 置信度候选。
- MEDIUM/LOW 候选。
- 交叉引用警告。
- change 建议。

用户只需判定不确定项，也可以限制动作类型或文件范围。没有用户确认时停止。

## Gate 1：用户判定

接受：

- 全部确认。
- 只执行 HIGH。
- 按动作确认。
- 按文件确认。
- 逐条覆盖建议。

争议条目最多修订 3 轮。仍无共识时保留该条目，执行其余已确认项。

## Phase 2：EXECUTE

按顺序执行：

1. 处理用户批准且无法满足正常收尾条件的 change。
2. Promote：只报告已获批准实施的 I 条目和建议承接的 change 或 milestone，不改写 I 条目或目标文档；状态与纳入写入交给 Maintainer。
3. Merge：按判断规则选定保留条目并并入独有信息；被合并的文件内条目按以下 Archive 步骤移除并留墓碑，被合并的条目文件按以下 Archive-File 步骤删除。无法确定保留条目时交用户判定。
4. 预检活跃 changes。
5. Archive（文件内条目）：确认条目内容与最近提交一致，精准移除 references 行或 tasks 段落，原位追加墓碑 `<!-- arc: <短hash> -->`，hash 取移除前包含该条目的最近提交。
6. Archive-File（条目文件）：删除文件。git 历史保全全文，主分支不再出现该条目。
7. Stale：状态无法确认的条目在原位标记。

git 操作限定为只读命令（`rev-parse`、`diff`、`show`）、废弃 change 的文档取回和 worktree 释放；归档动作是文件删除和墓碑，不执行提交，由用户自己的提交保留在历史中。条目内容与最近提交不一致时，先请用户提交再归档。

## Gate 2：验证

确认：

- 执行队列全部有结果。
- 每条墓碑 hash 指向的提交包含被归档条目（`git show <hash>:<路径>` 抽查）。
- 删除的条目文件没有活跃引用。
- 源文档结构完整。
- change 归档后，其已有 Evidence 随 change 可定位。

## 恢复

M/I/MS/MOD 条目、tasks 段落、references 行和 Analysis 的恢复请求交给 `docs-maintainer`。Runbook 和 Issue 的正文恢复交给 `experience-recorder`。

- 条目文件：`git log --diff-filter=D --oneline -- <原路径>` 定位删除提交，`git show <提交>:<原路径>` 取回，按原路径和原编号写回，检查同名冲突。
- 文件内条目：从 `<!-- arc:` 墓碑 hash 取回内容，按原位插回，删除墓碑行。

## 禁止

- 未确认就执行。
- 归档进行中任务。
- 改写或归档 `AGENTS.md`。
- 手工移动 change 目录。
- 把 Analysis、Runbook 或 Issue 放进 change。
- 脱离所属 change 单独归档 Evidence。
- 全量覆盖源文档。
- 执行 git 提交，或 rebase、force-push 等历史改写操作。
