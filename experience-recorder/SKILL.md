---
name: experience-recorder
description: 根据已经发生且有证据的实施或运行过程，创建、更新或恢复 Runbook 和 Issue（缺陷记录）。用于 act 完成或阻塞后记录可重复操作、登记缺陷与故障事件，也用于根据外部日志、命令、时间线和既有产物独立维护工程经验；不预先探索、不实施、不修改 change、模块条目或项目记忆。
---

# Experience Recorder

把已验证的实施或运行经验写成持久化产物。Recorder 可以读取 Act 结果，但不依赖 Act，也不是 Act 的完成阶段。

创建或更新产物前完整读取 [references/artifact-formats.md](references/artifact-formats.md)。

## 职责

- 创建、更新和恢复 `.agents/runbooks/` 中的 Runbook。
- 创建、更新和恢复 `.agents/issues/` 中的 Issue。
- 从 Act Response、Plan Review、Explorer 报告、Evidence、命令输出、日志、时间线或现有产物提取事实。
- 区分事实、推断和未确认项。

Experience Candidates 和 Issue 候选可以出现在 Act Response、Plan Review 和 Explorer 报告中，但候选不构成创建授权，也不证明产物门槛已经满足。用户可以单独调用 Recorder，或预先明确授权 `Act → Recorder` 串联。

## 输入与模式

先确定本次模式：

- `runbook-create`：把已跑通路径记录为 Runbook。
- `runbook-update`：用新的执行证据更新已有 Runbook。
- `issue-create`：为有证据的实质缺陷开 Issue，分配 ISSxx。
- `issue-update`：补充缺陷描述、事件段或同类排查结论，或按用户指令执行 close、reopen。
- `restore`：按用户明确要求恢复已归档的 Runbook 或 Issue。

来源可以是：

- `reported` 或 `blocked` Cycle。
- Act Response、Plan Review 和 Explorer 报告中的 Issue 候选，以及 change 内 Evidence。
- 用户提供的命令、日志、截图、时间线或环境信息。
- 已有 Runbook 和 Issue（`ls .agents/runbooks/ .agents/issues/`）。

缺少 Act 或 change 不是阻塞条件。缺少支持目标内容的证据时停止，不通过重新实施或主动探索补造事实。

## 产物门槛

Runbook 必须同时满足：

- 操作已经端到端执行成功。
- 路径可重复，或操作风险需要固定步骤。
- 适用范围、前置条件和环境可定位。
- 成功判据有执行证据。
- 失败停止点和回滚方式已知；不可回滚时明确说明。

一次性命令、计划中的步骤、未验证建议和仅在错误原因下通过的操作不得创建 Runbook。

只有有证据的实质缺陷才创建 Issue（公共规则 › 实质问题与适用 active M，默认 `defect-policy`）。普通测试失败、预期的失败验证、已知且无额外影响的错误不得创建 Issue。

事件段在缺陷实际引发故障时补记，至少满足一项：

- 造成用户、数据、服务、硬件或交付影响。
- 暴露跨模块或系统性失效。
- 需要异常恢复、回滚或人工介入。
- 现场难以复现，需要保留时间线和证据。
- 同一问题三次失败后停止，并形成可复用诊断信息。

根因未确认时允许记录，但必须标记 `unconfirmed`。

## 1. LOAD

1. 按公共规则 › 读取顺序 复用体系上下文；读取格式规则和同主题持久化产物。
2. 涉及 Act 时优先读取 Act Response 和实际存在的 Evidence；只有范围、前置条件或环境无法由这些来源确定时，才补读 Plan Context 的相关部分。
3. 记录来源 revision、环境、命令、结果和证据路径。
4. 用 `ls` 和 `grep` 搜索同主题 Runbook、Issue，避免重复；同类缺陷并入已有 Issue 追加 occurrence，不新开文件。

## 2. QUALIFY

1. 选择 Runbook 或 Issue，不把同一正文混为两类。
2. 对照产物门槛逐项判断。
3. 标记证据支持的事实、合理推断和未知项。
4. 证据不足时报告缺口并停止。

`reported` Act 中通过 Gate 4 的路径可以支持 Runbook。`blocked` Act 通常只支持 Issue；其中独立验证成功的恢复路径可以支持 Runbook。

## 3. WRITE

按格式文件精准创建或更新：

- Runbook：`.agents/runbooks/<topic>.md`
- Issue：`.agents/issues/ISSxx-<topic>.md`，ISSxx 读取现有文件名和 git 历史的最大编号后递增，不复用已删除编号

更新 Runbook 时保留仍有效的边界和失败处理，并刷新验证日期、环境与证据。更新 Issue 时追加事件段和状态迁移记录（日期、原因、指针），不改写已发生的历史；close 和 reopen 只按用户指令执行。修复 Issue 的同类排查结论（适用 active M，默认 `defect-policy`，与公共规则 › 缺陷）取自 Act Response 或直接执行的报告，写入处置一节；Recorder 不自行排查。

Recorder 只记录来源能够支持的内容；外部长日志只引用位置，并摘录支持结论的最小片段，不复制或重新收集完整日志。

## 4. RESTORE

只在用户明确要求时执行：

1. `git log --diff-filter=D --oneline -- <原路径>` 定位删除提交。
2. `git show <提交>:<原路径>` 读回产物正文。
3. 检查活动目录没有同名冲突。
4. 恢复到对应活动目录，保留正文和历史状态，记录恢复日期。

归档即删除文件，由 `archivist` 负责；Recorder 不自行判断或执行归档。

## Gate

完成前确认：

- 产物类型和门槛匹配。
- 每项操作或事件事实有证据。
- 推断和未知项已标明。
- 产物按格式文件的小节完整。
- 路径与交叉引用有效。
- 未修改产品代码、change、Evidence、模块条目或项目记忆。

## 输出

- 模式和来源。
- 创建、更新或恢复的产物路径。
- 门槛判断和证据。
- 未确认项。
- 未登记的 M 候选。

## 禁止

- 为生成产物而重新实施或主动探索。
- 根据计划或猜测创建 Runbook。
- 把未确认根因写成事实。
- 修改 Act Response、Plan Review、change tasks 或 Evidence。
- 创建、修改或归档 M、I、tasks、SNAPSHOT、模块条目或 change。
- 自动归档产物。
- 调用 Compressor 改写 Runbook 或 Issue。
