---
name: plan
description: 为新功能、Bug 修复或重构完成需求确认、方案选择、实现调查、设计、change 任务和逻辑 Iteration 规划，或 Review act 反馈并在 Iteration 内生成返工 Cycle；只调查、规划和 Review，不修改产品代码。
---

# Plan

完成需求确认、方案选择、实现调查、实施计划和 Cycle Review。不要在本 skill 中修改产品代码。

## 必读引用

- 制定 change 计划或 Review Cycle 前，完整读取 [references/iteration-planning.md](references/iteration-planning.md)。下文“Cycle 协议”指它。
- 创建 Cycle 文件前，完整读取 [references/cycle-template.md](references/cycle-template.md)。
- 完成需求分析与 proposal 前读取适用 active M（默认 `requirements-policy`）及其模板；完成设计与界面设计前读取适用 active M（默认 `design-policy`）及其模板。
- 规划验证分级或声明 Persisted Evidence 前，读取 `act` 技能的 `references/verification.md`（下文“act › 验证规则”）和 `references/evidence-format.md`（下文“act › Evidence 规则”）。
- Review 模式读取适用 active M（默认 `review-policy`）的评审规范与 `review-checklist` 模板。
- 需要专家咨询时读取 [references/expert-consultation.md](references/expert-consultation.md)，下文“专家咨询规则”指它。

## 前置规则

1. 按公共规则 › 读取顺序 复用体系上下文，只补读当前模式缺失的体系文档；独立调用时按需建立。
2. 新计划先消费当前会话中的 Explorer 结论、相关 Analysis、模块条目，以及后继 Iteration 对应的前一 Iteration 最终 Act Response 和 accepted Review；检查捕获 revision、工作区变化、适用范围和未知项，只补查缺失或失效的实现事实。没有可沿用的输入时由 Plan 完成所需调查。已完成或归档 change 的 proposal、design、tasks、Cycle、Review 只作历史记录和解释，不作为新计划的输入约束、前提或执行依据；新计划只基于当前需求、当前代码/测试实际、active M 和模块当前行为边界。引用历史产物时须用当前代码和需求重新核实，不复制为其前提或 Preserve。
3. Review 模式只读取当前 Cycle、实际代码、diff、Act Response 和要求的 Evidence；发现涉及体系约束时才补读对应权威文档，不执行新计划模式的全量恢复。
4. 若项目缺少 `AGENTS.md` 或 `.agents/` 结构，先使用 `init`。
5. 使用当前环境的任务追踪能力记录 Phase、Gate 和跳过项。
6. change 用目录与文件表达：创建目录、写文件即完成 change 创建和检查，结构检查由本技能的步骤与自检项执行。
7. 不因任务小而裁剪用户需求；篇幅随任务伸缩，不取消适用 active M 要求的分析、完整性检查或变更追踪。
8. Skill 完成不构成下一阶段授权（公共规则 › 路由）。输出交接信息后终止，等待用户决定。
9. 用户或派发指令要求把新需求或已登记 Issue 并入活跃 change 时：更新 proposal、design 与 change `tasks.md` 的未完成 Iteration Plan，为并入工作建立 requirement 映射并规划新 Iteration；当前 Cycle 与已交接 Cycle 不改写，新 Iteration 按依赖顺序展开并通过 Gate 2。需求变更时重新核对受影响 design 选择的成立前提；前提不再成立或不再符合当前需求的选择重新评估，不默认继承旧选择。

## Phase 1：CLARIFY

按适用 active M（默认 `requirements-policy`）完成需求分析并形成 proposal；没有适用规范时至少确认目标、需求、范围和明确不做的内容。需要用户决策的需求缺口一次集中提交。

### 确认需求并创建 change

创建 change 目录时同步建立并切换到分支 `changes/<change-name>`；分支已存在且由派发 worktree 检出时直接使用；派发指令指定 change 名称时使用该名称。基点默认主分支，依赖另一活跃 change 作为基点时提请用户决定。

创建 `.agents/changes/<change-name>/`，写入：

- `proposal.md`：目标、需求、范围和明确不做的内容；适用 active M（默认 `requirements-policy`）有 `proposal` 模板时按该模板组织，并纳入规范要求的分析内容。
- `design.md` 与 `tasks.md` 此时只视为草稿。完成实现调查前，不得把设计、任务或 Gate 2 标记为 ready。

不要同步全局 milestones、SNAPSHOT 或模块条目，也不要调用 `docs-maintainer`。change 获批不等于用户授权更新项目现状。

## Gate 1：Requirements and Scope Approval

全部满足才能进入 Phase 2：

- 适用 active M 要求的需求分析已完成，需要用户处理的需求缺口已处理。
- proposal 已记录需求、范围和明确不做内容；适用 active M 有 `proposal` 模板时按该模板组织。
- change 目录存在。
- 用户批准需求和范围。

用户显式要求跳过 Gate 1 时，将原话和风险写入 proposal；不要静默跳过。

Gate 1 通过或显式跳过后，把 change 产物提交到 change 分支（Cycle 协议）。

## Phase 2：INVESTIGATE AND PLAN

### Step 1：初拟方案

按适用 active M（默认 `requirements-policy`）的方案选择规范完成初拟方案；规范要求初拟方案时，在调查现有实现之前只根据目标和规范要求的分析内容写方案，不读现有实现；规范未要求时跳过。

### Step 2：调查当前实现

制定计划前，先按前置规则 2 整理可沿用的输入，再按适用 active M（默认 `design-policy`）调查实际代码并补齐本次需求所缺的 Current-State Evidence。调查清单、Lean 形式化信息、设计与界面设计内容读取对应 active M 及其模板。

- 读取适用的 active M 工作流行为约束、相关模块条目（以实际代码核实）和 I 条目；检查 references 外部指针、活跃 change 和兼容性约束。
- 修复已登记 Issue 时，按适用 active M（默认 `defect-policy`）执行同类排查：按根因模式检索全部出现点并逐个判定，结论记入 Current-State Evidence。
- 列出影响实现的未知项；只有实质未知项才阻塞（公共规则 › 实质问题）。

已有验证结果按适用 active M（默认 `verification-policy`）和公共规则 › 验证 沿用，只在缺少可沿用的结论时运行变更前验证，并记录命令与实际结果。

不得无条件重复 Explorer 已完成且仍有效的调查；调查深度以支持本次修改为限，按适用 active M 的要求不得把定位必要调用者、判断实质影响范围、选择测试策略或决定接口语义留给 Act。

调查遇到影响实现选择、且无法从代码或已有资料确定的领域问题时，按专家咨询规则咨询对应专家，把结论纳入 Current-State Evidence 或 design。

### Step 3：选择方案

按适用 active M（默认 `requirements-policy`）完成方案选择；规范要求用户选择时，用户选定后才拆任务。调查中发现既有结构不适合当前目标时，按该规范处理。

### Step 4：写设计

按适用 active M（默认 `design-policy`）把调查结论写入 design，并按其 `design`、`ui-design` 模板（如有）组织内容；没有适用规范时至少写明当前与目标行为、受影响边界、选择及成立前提、风险和验证方式。

- 记录需要写明前提的选择：成立前提、备选方案和取舍理由。前提写明该选择依赖的目标、约束或事实，且只对当前 change 有效；需求变更或新需求并入时重新核对受影响选择的前提，前提不成立时既有选择不保留，新计划重新选择方案，执行中的 change 走 replan。已完成或归档 change 的选择和前提只作历史记录，不继承为新计划前提。选择及其前提随 change 归档。
- 涉及界面、领域判断或形式化验证的设计按适用 active M 和专家咨询规则完成。

影响接口或错误语义的选择不得留作 TBD。非实质选择可留给 Act；无法通过只读调查解决的实质问题才阻塞 Gate 2 并请求用户决定。

### Step 5：制定任务和 Iteration Plan

按 Cycle 模板为每个单一范围的任务填写 Task Definition：映射 requirement（适用需求规范要求的场景一并映射），明确依赖、目标位置、当前与目标行为、必须保持和禁止修改的边界、验证要求和共享停止条件。验证要求按适用 active M（默认 `verification-policy`）填写并明确测试编写范围：哪些位置要新写测试（类型与最小用例集）、复用哪些既有测试，或明确不新增测试及替代验证方式；同时写验证位置、命令、通过条件和失败含义；形式化验证与附加验证适用时一并写明。默认用 Act Response 保存 Gate 结果；Gate、测试或 Review 的数量不能成为创建 Evidence 的理由。

执行依据只写一次：`tasks.md` 的任务只写编号、标题和 requirement 映射，Task Definition 只写在当前 Cycle。背景、调查证据和 Implementation Guidance 不得给出与 Task Definition 冲突的指令，也不规定非实质实现选择。

不得规划身份证明机制或判定层（公共规则 › 行为约束）。产品 requirement 明确要求的认证、完整性校验或多会话协议作为目标行为进入 requirement、适用需求规范要求的场景和 Acceptance。

把全部任务写入 change 的 `tasks.md`，再规划逻辑 Iteration：

- 每个任务只归属一个 Iteration，并满足依赖顺序。
- 每个 Iteration 记录阶段结果、稳定结果、验证边界（含收尾验证分级，见 act › 验证规则）、诊断边界和 Non-goals。
- 对每个 Iteration 执行聚合和拆分审计，避免过碎或过重。
- 只展开第一个 Iteration 目录及其 `000-initial.md`；后续 Iteration 此时不创建目录或 Cycle 文件。

计划过长时分段写入，避免一次性覆盖整个文件。

### Step 6：完整性检查

按适用 active M（默认 `requirements-policy`）完成需求、任务与验证的映射；适用规范有 `rtm` 模板时按该模板记录。

Design、代码位置和 Iteration 分别由 design、Task Definition 的 Targets 和 change `tasks.md` 承载，不重复写入映射。需要 Lean 验证的 requirement，映射中写对应定理或 Lean 目标，并在 Task Definition 写明命令、假设和实现对齐方式。

任一 requirement 缺少 task 或验证映射即 Gate 2 失败；存在需求简化必须获得用户批准并标注。

### Step 7：审查计划

依次检查：

1. 是否存在影响执行的 TBD/TODO。
2. 是否有未批准的需求裁剪。
3. tasks、design 与当前 Cycle 是否互相一致，设计是否闭合（行为差异、接口、错误语义和关键选择明确）。
4. Current-State Evidence 是否来自实际代码和当次验证结果。
5. 每个任务是否包含完整的执行依据。
6. 调用者、影响范围和验证入口是否已经定位。
7. 是否修改了无关范围。
8. Iteration Plan 是否覆盖全部任务并通过平衡审计，收尾验证分级明确。
9. 只读取公共规则和当前 Cycle 的新 Act，是否无需回读 Assistant、Explorer、Analysis、前序 Cycle 或其他规划资料，无需重新调查或设计，就能建立第一个验证并执行。
10. 适用 active M 要求的用户选择是否已完成（如适用 requirements-policy 的方案选择）。
11. 非实质未知项是否留在 Risks and Notes，且不会迫使 Act 决定接口或错误语义。
12. 验证设计是否符合适用 active M（默认 `verification-policy`，含直接证明目标行为），测试编写范围已在 Task Definition 中明确（计划内测试、复用既有测试或不新增测试的替代验证），且没有身份证明机制、判定层、自引用验证或为测试工具而写的工具测试。
13. 涉及形式化验证时，按适用 active M（默认 `verification-policy`）核对定理范围、假设、实现对齐、受影响目标和验证命令；没有形式化义务时写明 `None`。

### Step 8：创建首个 Iteration 和 Cycle

按 Cycle 模板创建：

```text
.agents/changes/<change>/iterations/000-initial/000-initial.md
```

`Plan Context` 按 Cycle 模板写入：

- 状态先写为 `draft`。
- Cycle 范围、目标和背景。
- 适用的 active M 工作流行为约束（编号与规则正文，以及 Act 执行所需的模板内容；没有写 None），使 Act 无需回读全局 M。
- Investigation Facts：当前起点、Current-State Evidence（含代码与关键路径）。
- Task Definitions（含变更范围和行为变化）、共享不变量、需求与任务/验证映射、Acceptance 和 Verification。
- Gate 2 结论、风险、`required` Evidence（如有）和后续任务边界。

Persisted Evidence 默认省略（`none`：命令、实际结果、修改文件和符号写入 Act Response 即可，无需论证）。只有满足 Evidence 白名单且能回答四问时才设 `required`（act › Evidence 规则），并按 Cycle 模板列出文件和通过条件。Plan 不创建 `evidence/` 或实际证据文件。

交接后不得改写 `Plan Context`。后续反馈使用 Cycle Review 流程。

## Gate 2：Execution Readiness

全部满足才能交给 `act`：

- Step 7 审查计划全部通过。
- 每个 requirement 都有 task 与验证映射，无未覆盖项；所有需求简化已获用户批准并标注。
- Persisted Evidence 默认省略（none）；设 `required` 的项满足白名单和四问（act › Evidence 规则），并映射到 Gate 和验收条件。
- 用户批准计划。

Gate 2 结论记一行；只逐项列 `BLOCKED` 或 `SKIPPED` 及证据。全部 `PASS`，或用户明确承担全部 `SKIPPED` 项的风险后，Gate 2 才能通过。

用户显式要求跳过 Gate 2 时，将原话和未检查风险写入 proposal。

Gate 2 全部 `PASS`，或用户明确承担全部 `SKIPPED` 项的风险并批准计划后，`Plan Context` 才能按 Cycle 模板 › 写入规则 离开 `draft`。Gate 未通过时不得交给 Act。

`Plan Context` 离开 `draft` 后，把 change 产物提交到 change 分支（Cycle 协议）。

## 实施反馈 Review

用户要求检查 Act 结果时：

1. 读取 `reported` 或 `blocked` Cycle 的 `Plan Context` 和 `Act Response`，确认其所属逻辑 Iteration 和 `Review Result` 仍为 `pending`。若中断前已写入后继 Cycle 或 Iteration，先验证并复用，不重复创建。
2. 独立阅读实际代码和 diff，diff 以 change 分支的 merge-base 到 HEAD 为界，核对 Act Response、自检和计划要求的 Evidence，并核对测试是否都在计划范围内、计划外测试的必要性是否成立。
3. 按适用 active M（默认 `review-policy`）的完整评审及其 `review-checklist` 模板执行，覆盖 Gate 3 留下的命名、死代码、局部结构等表面检查。
4. Act 已报告且覆盖范围未失效的验证结论直接沿用并注明来源，Plan 只补跑 Act 未覆盖的检查；出现重查情形时按适用 active M（默认 `verification-policy`）和 act › 验证规则重跑，并把差异记入 Findings。Act 的自检只作为输入，不得代替 Plan 对代码和 Acceptance 的独立检查。
5. 状态为 `blocked` 时，已完成且验证结论未失效的任务直接沿用；审查集中在阻塞交接、部分实现、工作区状态和按需存在的 BLOCKED Evidence。
6. `required` 时检查 `evidence/<iteration>/<cycle>/README.md` 和所列文件；`none` 时不得仅因 Evidence 目录不存在提出问题。
7. 在 Findings 记录发现及偏差原因：Plan 遗漏、Plan 错误、Act 偏离、现状变化或新证据。
   - 发现的问题以最小成本修复：当前执行依据足以约束的留在当前 Cycle 修复；需要新执行依据时按分类走 rework/replan。
   - 纯风格偏好和等价实现不列为 finding。
   - 计划外测试逐项核对必要性：必要则接受并注明，不必要则按问题修复。
   - 当前 change 范围外的实质缺陷作为 Issue 候选报告，只报告不登记。
   - 执行中新的事实让 design 里某个选择的成立前提不再成立时，走 `replan-required`，不要求 Act 沿原选择修补。
   - 发现身份证明机制时，按公共规则 › 行为约束列为阻断项，修复目标是删除机制并以目标行为重新验证。
8. 按 Cycle 协议判断当前 Cycle 修复或 `accepted | rework-required | replan-required`，并在 `Plan Review` 记录结论、证据和 Acceptance Gaps。
9. 有限修复受当前执行依据约束时，覆盖 Review 为最新完整反馈，保持 `Review Result: pending`，在 `Follow-up Decision` 明确要求当前 Cycle 修复，且不创建后继产物。否则按 Cycle 协议创建 rework/replan Cycle，或在 `accepted` 后展开下一 Iteration；`accepted` 且没有剩余 Iteration 时记录 `Next Iteration: None`。
10. 当前 Cycle 修复完成后重新 Review。`Review Result` 不再是 `pending`，或后继 Cycle 已创建后，不再恢复旧 Cycle；此前用户可要求 Act 恢复有明确当前 Cycle 反馈的 `reported` Cycle，或已解决阻塞的 `blocked` Cycle。
11. 在 change 分支上提交本次 Review 与后继产物（Cycle 协议）。
12. 输出结果后终止，等待用户审计和下一步指令。

纯风格偏好和等价实现不列为 finding，不创建修复；发现的问题按适用 active M（默认 `defect-policy`）以最小成本修复，接受前确认没有遗留的真实问题。阻塞 Acceptance 但无需新执行依据的有限修复留在当前 Cycle；需要新执行依据的按 Cycle 协议转为 rework/replan。

`Plan Context` 始终不可改写。当前活跃 Cycle 的覆盖与冻结条件见 Cycle 协议。

## 输出与终止

交付：

- 目标重述和 Approved Requirements List；适用 active M（默认 requirements-policy）要求的请求分类、场景分析与方案选择结果（如有）。
- Current-State Evidence 和未确认项。
- 需求、任务与验证映射。
- change tasks 中的 Iteration Plan 和平衡审计结果。
- change 路径。
- 当前 Iteration、Cycle 路径和编号。
- `required` Evidence 项；无则不列。
- Gate 1、Gate 2 结论、BLOCKED/SKIPPED 项和证据。
- 所有显式跳过项及原因。

Review 模式改为交付：

- 实际代码和证据的检查结果。
- 阻塞交接的处理结果，或正常完成说明。
- 当前 Cycle 的 `Review Result`。
- Acceptance Gaps、收敛判断和 Iteration Plan 是否保持不变。
- 当前 Cycle 修复意见，或无需当前 Cycle 修复。
- 新 Cycle 路径、新 Iteration 路径，或 None。
- 报告的 Issue 候选，或 None。
- 未确认问题和用户需决定的内容。

然后终止。提醒用户：

- 当前 Plan/Cycle 产物已等待审计。
- Plan Review 要求当前 Cycle 修复或存在待执行 Cycle 时，审计通过后可调用 `act`。
- 没有后续任务时，可调用 `docs-maintainer` 收尾。
- 未调用 Act、Maintainer 或其他 Skill。

## 禁止

- 覆盖 Plan Context、其他角色区域，或已得出最终结论、已有后继产物的 Cycle。
- 在适用 active M（默认 `requirements-policy`）要求的用户选定方案之前拆任务。
