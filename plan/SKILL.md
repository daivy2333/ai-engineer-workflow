---
name: plan
description: 为新功能、Bug 修复或重构完成需求与 BDD、方案选择、实现调查、设计、change 任务和逻辑 Iteration 规划，或 Review act 反馈并在 Iteration 内生成返工 Cycle；只调查、规划和 Review，不修改产品代码。
---

# Plan

完成需求确认、方案选择、实现调查、实施计划和 Cycle Review。不要在本 skill 中修改产品代码。

## 必读引用

- 制定计划前完整读取 [references/requirements.md](references/requirements.md)。下文“需求规则”指它。
- 制定 change 计划或 Review Cycle 前，完整读取 [references/iteration-planning.md](references/iteration-planning.md)。下文“Cycle 协议”指它。
- 创建 Cycle 文件前，完整读取 [references/cycle-template.md](references/cycle-template.md)。
- 规划验证分级或声明 Persisted Evidence 前，读取 `act` 技能的 `references/verification.md`（下文“act › 验证规则”）和 `references/evidence-format.md`（下文“act › Evidence 规则”）。
- Review 模式另读 `review` 技能的 `references/checklist.md`（下文“review › 清单”）。
- 需要专家咨询时读取 [references/expert-consultation.md](references/expert-consultation.md)，下文“专家咨询规则”指它。
- 涉及界面设计时读取 [references/ui-design.md](references/ui-design.md)，下文“界面设计参考”指它。

## 前置规则

1. 按公共规则 › 读取顺序 复用体系上下文，只补读当前模式缺失的体系文档；独立调用时按需建立。
2. 新计划先消费当前会话中的 Explorer 结论、相关 Analysis、模块条目，以及后继 Iteration 对应的前一 Iteration 最终 Act Response 和 accepted Review；检查捕获 revision、工作区变化、适用范围和未知项，只补查缺失或失效的实现事实。没有可沿用的输入时由 Plan 完成所需调查。已完成或归档 change 的 proposal、design、tasks、Cycle、Review 只作历史记录和解释，不作为新计划的输入约束、前提或执行依据；新计划只基于当前需求、当前代码/测试实际、active M 和模块当前行为边界。引用历史产物时须用当前代码和需求重新核实，不复制为其前提或 Preserve。
3. Review 模式只读取当前 Cycle、实际代码、diff、Act Response 和要求的 Evidence；发现涉及体系约束时才补读对应权威文档，不执行新计划模式的全量恢复。
4. 若项目缺少 `AGENTS.md` 或 `.agents/` 结构，先使用 `init`。
5. 使用当前环境的任务追踪能力记录 Phase、Gate 和跳过项。
6. change 用目录与文件表达：创建目录、写文件即完成 change 创建和检查，结构检查由本技能的步骤与自检项执行。
7. 不因任务小而裁剪用户需求；篇幅随任务伸缩，不取消需求扫描、完整性检查或变更追踪。
8. Skill 完成不构成下一阶段授权（公共规则 › 路由）。输出交接信息后终止，等待用户决定。
9. 用户或派发指令要求把新需求或已登记 Issue 并入活跃 change 时：更新 proposal、design 与 change `tasks.md` 的未完成 Iteration Plan，为并入工作建立 requirement 映射并规划新 Iteration；当前 Cycle 与已交接 Cycle 不改写，新 Iteration 按依赖顺序展开并通过 Gate 2。需求变更时重新核对受影响 design 选择的成立前提；前提不再成立或不再符合当前需求的选择重新评估，不默认继承旧选择。

## Phase 1：CLARIFY

按需求规则完成三步：

1. 重述目标，并标明请求属于延续还是调整。
2. 扫描场景并处理缺口，按需求规则向用户提交一次集中决策。
3. 生成场景草图。

### 确认需求并创建 change

创建 change 目录时同步建立并切换到分支 `changes/<change-name>`；分支已存在且由派发 worktree 检出时直接使用；派发指令指定 change 名称时使用该名称。基点默认主分支，依赖另一活跃 change 作为基点时提请用户决定。

创建 `.agents/changes/<change-name>/`，写入：

- `proposal.md`：目标、请求类别、需求、场景草图和明确不做的内容。
- `design.md` 与 `tasks.md` 此时只视为草稿。完成实现调查前，不得把设计、任务或 Gate 2 标记为 ready。

不要同步全局 tasks、milestones、SNAPSHOT 或模块条目，也不要调用 `docs-maintainer`。change 获批不等于用户授权更新项目现状。

## Gate 1：Requirements and Scope Approval

全部满足才能进入 Phase 2：

- 场景缺口扫描完成。
- 用户已处理场景缺口。
- 场景草图存在。
- change 目录存在。
- 用户批准需求和范围。

用户显式要求跳过 Gate 1 时，将原话和风险写入 proposal；不要静默跳过。

Gate 1 通过或显式跳过后，把 change 产物提交到 change 分支（Cycle 协议）。

## Phase 2：INVESTIGATE AND PLAN

### Step 1：初拟方案

仅调整类请求执行，且在调查现有实现之前：只根据目标和场景草图写一个从目标出发的方案，此时不读现有实现。延续类请求跳过。

### Step 2：调查当前实现

制定计划前，先按前置规则 2 整理可沿用的输入，再读取实际代码补齐本次需求所缺的 Current-State Evidence：

- 入口、目标符号、调用者与被调用者，数据流、状态变化。
- 错误和并发边界。
- 现有测试、夹具和验证命令。
- 存在 Lean 验证时，`formal/README.md` 中的目标映射、契约、假设、实现对齐和验证命令。
- 追踪动态调用边，记录状态所有权，检查取消、超时和资源生命周期。
- 读取适用的 active M 工作流行为约束、相关模块条目（以实际代码核实）和 I 条目；检查 references 外部指针、活跃 change 和兼容性约束。
- 修复已登记 Issue 时，按适用 active M（默认 `defect-policy`）执行同类排查：按根因模式检索全部出现点并逐个判定，结论记入 Current-State Evidence。
- 列出影响实现的未知项；只有实质未知项才阻塞（公共规则 › 实质问题）。

已有验证结果按适用 active M（默认 `verification-policy`）和公共规则 › 验证 沿用，只在缺少可沿用的结论时运行变更前验证，并记录命令与实际结果。

不得无条件重复 Explorer 已完成且仍有效的调用链或影响面调查。调查深度以支持本次修改为限；计划不得把定位必要调用者、判断实质影响范围、选择测试策略或决定接口语义留给 Act。

调查遇到影响实现选择、且无法从代码或已有资料确定的领域问题时，按专家咨询规则咨询对应专家，把结论纳入 Current-State Evidence 或 design。

### Step 3：选择方案

仅调整类请求执行：调查后补写沿用现有结构的方案，与 Step 1 的初拟方案一起按需求规则 › 选择方案 提交用户选择；选定后才拆任务。

延续类请求跳过；调查中发现既有结构不适合当前目标时，改为按调整类执行本步。

### Step 4：写设计

把调查结论写入 design：

- 描述当前行为和目标行为。
- 明确输入、输出、状态、错误和兼容性语义。
- 列出需要修改、保持和明确禁止修改的责任边界。
- 行为或职责边界变化时，写明受影响的模块条目及边界变化，供收尾同步。
- 记录需要写明前提的选择：成立前提、备选方案和取舍理由。前提写明该选择依赖的目标、约束或事实，且只对当前 change 有效；需求变更或新需求并入时重新核对受影响选择的前提，前提不成立时既有选择不保留，新计划重新选择方案，执行中的 change 走 replan。已完成或归档 change 的选择和前提只作历史记录，不继承为新计划前提。选择及其前提随 change 归档。
- design 推荐骨架：背景 / 目标与非目标 / 选择及前提 / 风险 / 回滚；结构随任务伸缩，不强制。
- 按条件处理并发、数据迁移、安全、性能和多平台风险。
- 接口、数据、测试策略、中间件与基础设施选型、Lean 形式化建模或高风险领域需要领域判断时，按专家咨询规则咨询对应专家；专家结论作为设计输入，采纳的选择和依据写入 design。
- 新增或修改用户可见界面时，按界面设计参考出方案；视觉、动效、可访问性、Web 性能和框架细节按专家咨询规则咨询 `frontend` 专家。界面方案作为 design 的一部分，经用户确认后再拆任务。
- 给出实现顺序及其依赖原因。
- 验证设计直接观察目标状态、输出或错误结果，逐 scenario 选择最简直接判定（公共规则 › 验证与适用 active M，默认 `verification-policy`），不建立身份证明机制或判定层（公共规则 › 行为约束）。
- 需要 Lean 形式化验证时，写明模块契约、定理范围、假设、实现对齐方式、受影响 Lean 目标和验证命令；没有形式化义务时写明 `None`。

影响接口或错误语义的选择不得留作 TBD。非实质选择可留给 Act；无法通过只读调查解决的实质问题才阻塞 Gate 2 并请求用户决定。

### Step 5：制定任务和 Iteration Plan

按 Cycle 模板为每个单一范围的任务填写 Task Definition：映射 requirement/scenario，明确依赖、目标位置、当前与目标行为、必须保持和禁止修改的边界、Test（RED/GREEN；形式化验证先写定理陈述）、Additional verification（含受影响 Lean 目标命令，适用时）和共享停止条件。默认用 Act Response 保存 Gate 结果；Gate、测试或 Review 的数量不能成为创建 Evidence 的理由。

执行依据只写一次：`tasks.md` 的任务只写编号、标题和 requirement 映射，Task Definition 只写在当前 Cycle。背景、调查证据和 Implementation Guidance 不得给出与 Task Definition 冲突的指令，也不规定非实质实现选择。

不得规划身份证明机制或判定层（公共规则 › 行为约束）。产品 requirement 明确要求的认证、完整性校验或多会话协议作为目标行为进入 requirement、scenario 和 Acceptance。

把全部任务写入 change 的 `tasks.md`，再规划逻辑 Iteration：

- 每个任务只归属一个 Iteration，并满足依赖顺序。
- 每个 Iteration 记录阶段结果、稳定结果、验证边界（含收尾验证分级，见 act › 验证规则）、诊断边界和 Non-goals。
- 对每个 Iteration 执行聚合和拆分审计，避免过碎或过重。
- 只展开第一个 Iteration 目录及其 `000-initial.md`；后续 Iteration 此时不创建目录或 Cycle 文件。

计划过长时分段写入，避免一次性覆盖整个文件。

### Step 6：完整性检查

生成 Requirements Traceability Matrix：

| Requirement | Task | Test |
|---|---|---|
| R1 | T1 | `test_name` |

Scenario、Design、代码位置和 Iteration 分别由场景草图、design、Task Definition 的 Targets 和 change `tasks.md` 承载，不进矩阵。需要 Lean 验证的 requirement，Test 列填写对应定理或 Lean 目标，并在 Task Definition 写明命令、假设和实现对齐方式。

任一 requirement 缺少 task 或先行测试映射即 Gate 2 失败；存在需求简化必须获得用户批准并标注在对应行内。

### Step 7：审查计划

依次检查：

1. 是否存在 TBD/TODO。
2. 是否有未批准的需求裁剪。
3. tasks、design 与当前 Cycle 是否互相一致，设计是否闭合（行为差异、接口、错误语义和关键选择明确）。
4. Current-State Evidence 是否来自实际代码和当次验证结果。
5. 每个任务是否包含完整的执行依据。
6. 调用者、影响范围和测试入口是否已经定位。
7. 是否修改了无关范围。
8. Iteration Plan 是否覆盖全部任务并通过平衡审计，收尾验证分级明确。
9. 只读取公共规则和当前 Cycle 的新 Act，是否无需回读 Assistant、Explorer、Analysis、前序 Cycle 或其他规划资料，无需重新调查或设计，就能建立第一个先行测试并执行。
10. 调整类请求的两案是否已由用户选定。
11. 非实质未知项是否留在 Risks and Notes，且不会迫使 Act 决定接口或错误语义。
12. 验证是否直接证明目标行为，跨特性或跨接口的 scenario 是否经真实入口验证，且没有身份证明机制、判定层或自引用验证，也没有为测试工具而写的工具测试。
13. 涉及 Lean 形式化验证时，模块契约、定理范围、假设、实现对齐、受影响目标和验证命令已明确；没有形式化义务时写明 `None`。

### Step 8：创建首个 Iteration 和 Cycle

按 Cycle 模板创建：

```text
.agents/changes/<change>/iterations/000-initial/000-initial.md
```

`Plan Context` 按 Cycle 模板写入：

- 状态先写为 `draft`。
- Cycle 范围、目标和背景。
- 适用的 active M 工作流行为约束（编号与规则正文；没有写 None），使 Act 无需回读全局 M。
- Investigation Facts：当前起点、Current-State Evidence（含代码与关键路径）。
- Task Definitions（含变更范围和行为变化）、共享不变量、RTM、Acceptance 和 Verification。
- Gate 2 结论、风险、`required` Evidence（如有）和后续任务边界。

Persisted Evidence 默认省略（`none`：命令、实际结果、修改文件和符号写入 Act Response 即可，无需论证）。只有满足 Evidence 白名单且能回答四问时才设 `required`（act › Evidence 规则），并按 Cycle 模板列出文件和通过条件。Plan 不创建 `evidence/` 或实际证据文件。

交接后不得改写 `Plan Context`。后续反馈使用 Cycle Review 流程。

## Gate 2：Execution Readiness

全部满足才能交给 `act`：

- Step 7 审查计划全部通过。
- RTM 无 `Missing`，所有 `Simplified` 已获用户批准。
- Persisted Evidence 默认省略（none）；设 `required` 的项满足白名单和四问（act › Evidence 规则），并映射到 Gate 和验收条件。
- 用户批准计划。

Gate 2 结论记一行；只逐项列 `BLOCKED` 或 `SKIPPED` 及证据。全部 `PASS`，或用户明确承担全部 `SKIPPED` 项的风险后，Gate 2 才能通过。

用户显式要求跳过 Gate 2 时，将原话和未检查风险写入 proposal。

Gate 2 全部 `PASS`，或用户明确承担全部 `SKIPPED` 项的风险并批准计划后，`Plan Context` 才能按 Cycle 模板 › 写入规则 离开 `draft`。Gate 未通过时不得交给 Act。

`Plan Context` 离开 `draft` 后，把 change 产物提交到 change 分支（Cycle 协议）。

## 实施反馈 Review

用户要求检查 Act 结果时：

1. 读取 `reported` 或 `blocked` Cycle 的 `Plan Context` 和 `Act Response`，确认其所属逻辑 Iteration 和 `Review Result` 仍为 `pending`。若中断前已写入后继 Cycle 或 Iteration，先验证并复用，不重复创建。
2. 独立阅读实际代码和 diff，diff 以 change 分支的 merge-base 到 HEAD 为界，核对 Act Response、自检和计划要求的 Evidence。
3. 按 review › 清单 的完整评审执行，覆盖 Gate 3 留下的命名、死代码、局部结构等表面检查。
4. Act 已报告且覆盖范围未失效的验证结论直接沿用并注明来源，Plan 只补跑 Act 未覆盖的检查；出现重查情形时按适用 active M（默认 `verification-policy`）和 act › 验证规则重跑，并把差异记入 Findings。Act 的自检只作为输入，不得代替 Plan 对代码和 Acceptance 的独立检查。
5. 状态为 `blocked` 时，已完成且验证结论未失效的任务直接沿用；审查集中在阻塞交接、部分实现、工作区状态和按需存在的 BLOCKED Evidence。
6. `required` 时检查 `evidence/<iteration>/<cycle>/README.md` 和所列文件；`none` 时不得仅因 Evidence 目录不存在提出问题。
7. 在 Findings 记录偏差原因：Plan 遗漏、Plan 错误、Act 偏离、现状变化或新证据。
   - 非实质 finding 不阻塞。
   - 实质问题或既有 Acceptance 未满足才构成阻塞 finding。
   - 当前 change 范围外的实质缺陷作为 Issue 候选报告，只报告不登记。
   - 执行中新的事实让 design 里某个选择的成立前提不再成立时，走 `replan-required`，不要求 Act 沿原选择修补。
   - 发现身份证明机制时，按 review › 清单 的身份证明机制一节列为阻断项，修复目标是删除机制并以目标行为重新验证。
8. 按 Cycle 协议判断当前 Cycle 修复或 `accepted | rework-required | replan-required`，并在 `Plan Review` 记录结论、证据和 Acceptance Gaps。
9. 有限修复受当前执行依据约束时，覆盖 Review 为最新完整反馈，保持 `Review Result: pending`，在 `Follow-up Decision` 明确要求当前 Cycle 修复，且不创建后继产物。否则按 Cycle 协议创建 rework/replan Cycle，或在 `accepted` 后展开下一 Iteration；`accepted` 且没有剩余 Iteration 时记录 `Next Iteration: None`。
10. 当前 Cycle 修复完成后重新 Review。`Review Result` 不再是 `pending`，或后继 Cycle 已创建后，不再恢复旧 Cycle；此前用户可要求 Act 恢复有明确当前 Cycle 反馈的 `reported` Cycle，或已解决阻塞的 `blocked` Cycle。
11. 在 change 分支上提交本次 Review 与后继产物（Cycle 协议）。
12. 输出结果后终止，等待用户审计和下一步指令。

不要为风格偏好、局部命名、等价实现方式、可直接修正的路径变化或不阻塞 Acceptance 的 Minor finding 创建修复。记录 finding 并返回 `accepted`。阻塞 Acceptance 但无需新执行依据的有限修复留在当前 Cycle。

`Plan Context` 始终不可改写。当前活跃 Cycle 的覆盖与冻结条件见 Cycle 协议。

## 输出与终止

交付：

- 目标重述和请求类别（延续或调整）；调整类附两案与用户选定结果。
- Approved Requirements List。
- Scenario Sketch。
- Current-State Evidence 和未确认项。
- Requirements Traceability Matrix。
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
- 在调整类请求的用户选定方案之前拆任务。
