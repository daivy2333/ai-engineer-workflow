---
name: act
description: 按已批准的计划和当前 Cycle 上下文执行先行测试、Gate 验证、任务自检、全量 diff Review，并记录实现反馈和工程经验候选。用于存在获批 change 和待执行 Cycle，且用户要求实现或验证本次执行时；不归档、不维护全局状态。
---

# Act

完成当前逻辑 Iteration 中当前 Cycle 的实施、验证和反馈。前置条件是 `plan` 的 Gate 1、Gate 2 已通过，或用户已明确跳过并留下记录。

## 必读引用

- `Persisted Evidence` 为 `required`，或 Act 计划新增证据时，执行前完整读取 [references/evidence-format.md](references/evidence-format.md)，下文称 Evidence 规则；`none` 时只读取 Cycle 的声明。
- Cycle 级验证前完整读取 [references/verification.md](references/verification.md)，下文称验证规则。
- 涉及状态流转、覆盖与冻结时，读取 `plan` 技能的 `references/iteration-planning.md` 的 Cycle 协议一节。
- 需要咨询专家时，读取 `plan` 技能的 `references/expert-consultation.md`，下文称专家咨询规则。
- 任务自检读取 `review` 技能的 `references/checklist.md`，下文称 review › 清单。

## 前置规则

1. 按公共规则 › 读取顺序 复用体系上下文；公共规则缺失时先读取 `AGENTS.md`。
2. 找到当前逻辑 Iteration 中最新且 `Plan Context` 为 `ready`、`Review Result` 为 `pending`、没有后继 Cycle 的 Cycle，完整读取当前 Cycle。Act Response 应尚未填写、为有明确当前 Cycle 修复意见的 `reported`，或为已获用户恢复指令的 `blocked`。
3. 实施在 change 分支上进行；不在该分支时先切换。派发指令指定工作区路径时以指令为准。
4. 只执行当前 Plan Context 列出的 task、repair item，或 Plan Review 明确要求且仍受当前执行依据约束的有限修复。按 Plan Context 的 Applicable M 执行；不要为实施重新读取 SNAPSHOT、模块条目、全局 tasks、M/I 条目、references、Explorer Analysis、change 计划产物或 Cycle 模板。触发专家咨询时，只读取专家咨询规则及相关 active M 条目，不恢复其他项目记忆。
5. 按 Task Definition 读取目标代码和测试所需的局部上下文；不重新调查调用链、影响范围或 Current-State Evidence。
6. 读取 `Persisted Evidence` 模式和全部 `required` 项；`none` 时不读取 Evidence 规则，除非计划新增证据。
7. 使用当前环境的任务追踪能力记录每个 Phase、Task、Gate 和跳过项。
8. 修改产品代码前建立先行测试。
9. Skill 完成不构成下一阶段授权（公共规则 › 路由）。写入反馈后终止。

Plan Review 明确要求当前 Cycle 修复时，Act 恢复当前 Cycle，只消费最新 Review，不恢复已被覆盖的文字历史。缺少具体修复目标、Acceptance gap、证据或验证依据时不恢复，返回 Plan 补全 Review。

## Phase 3：EXECUTE

`Plan Context: ready` 即执行授权。Act 不制定或复核计划，直接按 ready 的 Plan Context 建立先行测试并实施。对每个 task 或 repair item 执行：

1. 标记任务进行中。
2. 按 Task Definition 的 Test 和适用 active M（默认 `verification-policy`）的测试政策建立先行测试（按任务类型观察 RED 或变更前 GREEN）；形式化验证先写定理陈述并确认未证明状态失败，再完成证明。
3. 遇到当前执行依据未覆盖的框架、工具或实现机制问题，按专家咨询规则咨询专家（Lean 模型或证明问题咨询 `lean` 专家）；建议不得改变当前 Task Definition、不变量或 Acceptance。
4. 按 Task Definition 做满足当前任务的最小改动。
5. 运行并验证 GREEN，必要时重构并保持 GREEN。
6. 执行 Gate 3 和 Gate 4。
7. Gate 4 通过后才能标记完成。
8. 无法按 Task Definition 建立或运行先行测试，或先行测试不能证明目标且必须改变测试策略时，执行阻塞交接并返回 Plan。

不要修改计划范围外的代码。目标文件或符号发生可直接定位的移动、等价局部实现与计划建议不同，或验证命令可作等价调整时，只要不构成公共规则 › 实质问题 定义的实质问题，即可在执行依据范围内处理并记录到与计划的偏差。

只有差异使 Task Definition 无法执行，或继续工作会构成实质问题时，才执行阻塞交接并终止。

## Gate 3：Task Review

每个任务完成 GREEN 后，按 review › 清单 的任务级短表执行一次 review，拦住需求偏离和会蔓延的缺陷。

命名、局部结构、死代码、重复实现等不蔓延的表面问题由 Plan Review 统一终审。

计划范围内的 Critical 和 Important 问题必须立即修复。修复后重跑受影响验证和 Gate 3；未受影响且覆盖范围未变化的验证结论继续有效。实质问题按 Gate 5 阻塞。Minor 问题可以记录并继续，不得伪装成已解决。

## Gate 4：Verified Completion

Gate 4 的判据：Task Definition 的 Test 和 Additional verification 全部满足，完成声明基于真实运行或沿用未失效结论（公共规则 › 验证与适用 active M，默认 `verification-policy`）。

任一验证失败或无法运行时，任务不得标记完成；可修复的回到 Phase 3 循环，其余按 Gate 5 处理。

验证范围按变更选择：

- 测试。
- Lean 验证（受影响目标构建、定理与实现对齐检查）。
- 格式化和静态分析。
- 构建。
- CLI 实际运行。
- API 调用。
- UI 检查。
- 配置加载。

`none` 时把验证摘要写入 Act Response；`required` 时还要保存 Plan 指定的最小文件。

## 按需 Evidence

Evidence 使用 `.agents/changes/<change>/evidence/<iteration>/<cycle>/`。只有满足 Evidence 规则的白名单才创建。

Gate 数量、以后可能有用、便于审计、输出较长或 Plan 单纯写了 `required` 都不能单独构成保存理由。`required` 不满足白名单要求、必要性不成立或当前采集不到时，不收集；按 Gate 5 填写阻塞交接，把 Act Response 改为 `blocked` 并交给 Plan Review。

不得为 Evidence 新增身份证明机制（公共规则 › 行为约束）。Evidence 输出改变 worktree 或现场时，只记录该限制。

决定保存 Evidence 后，完整读取并遵守 Evidence 规则的目录、记录和归档规则。没有保存需要时不创建目录；计划外 Evidence 在 Act Response 说明理由。

计划偏差可复现或可简短说明时，只在 Act Response 记录。只有实质 Blocker 满足白名单时才创建 `act-added / BLOCKED` Evidence。

## Gate 5：Stop on Blocker

遇到以下情况停止当前路径并记录：

- 缺失依赖：按适用 active M（默认 `stop-policy`）处理；可按项目声明的方式本地补齐（lockfile、包管理器、项目文档步骤）时先补一次，补齐失败或涉及系统状态、全局工具链、项目未声明的依赖时阻塞。
- 当前状态验证失败，完成定向排查后原因仍未知。
- Task Definition 无法覆盖达到既有 Acceptance 所需的工作。
- 实际代码与 Task Definition 存在实质冲突，或继续实施会构成实质问题。
- 专家建议要求改变当前 Task Definition、不变量或 Acceptance。
- `required` Evidence 不再满足白名单要求、必要性不成立或当前采集不到。
- 达到适用 active M（默认 `stop-policy`）的同一验证点连续失败次数阈值。
- 达到适用 active M（默认 `stop-policy`）的同一问题连续修复次数阈值。

达到阈值后按公共规则 › 停止条件和适用 active M（默认 `stop-policy`）反思，不开始下一次同类尝试。

非实质差异不命中 Gate 5。Act 在执行依据范围内处理并记录，不建立阻塞交接。

### 阻塞交接

命中 Gate 5 时：

1. 停止计划外修改，不回滚用户或既有工作。
2. 记录发现偏差的 task、step 和 Gate。
3. 对比 Plan 预期与实际情况，并说明影响。
4. 列出已完成、部分完成和未开始的任务。
5. 记录修改文件、工作区状态和已通过的 Gate。
6. 按需保存 `act-added / BLOCKED` Evidence；简单偏差写 `None required`。
7. 填写 Act Response 的阻塞交接和证据引用。
8. 将 Act Response 状态改为 `blocked`。
9. 在 change 分支上提交当前全部改动。
10. 终止并说明恢复条件。用户可以解决阻塞，或调用 `plan`。

**恢复阻塞**

blocked 的常规出路是 Plan Review（rework/replan）。仅当用户直接给出事实、办法或接受风险并明确要求继续当前 Cycle 时才走恢复：

1. 确认当前 Cycle 没有后继 Cycle，`Review Result` 仍为 `pending`。
2. 在 Act Response 追加阻塞恢复，记录用户指令、恢复点和需重跑的验证；保留原阻塞交接。
3. 对恢复点之后将要修改且既有先行测试已失效的 task 重新建立先行测试；工作区自阻塞前结论产生后未变化的部分直接沿用既有先行测试并注明来源，再从恢复点继续。

不得只因 Cycle 曾被标记为 `blocked` 而拒绝恢复。用户指令改变目标、范围、requirement、设计或测试策略时，说明 Plan 无法覆盖的差异并交回 Plan；阻塞状态本身不是拒绝理由。

## Phase 4：REPORT

当前 Cycle 的全部 task 或 repair item 正常完成后：

1. 对照当前 Cycle 的 requirements、scenarios、Task Definitions、Invariants 和 Non-goals。
2. 修复计划范围内的 Critical 和 Important 问题；对每项修复重跑受影响的 Gate 3 和 Gate 4，未受影响且覆盖范围未变化的验证结论引用上一轮 Response。
3. 实质问题按 Gate 5 阻塞并返回 Plan；其他局部问题在执行依据范围内处理或记录。
4. Cycle 级验证按公共规则 › 验证、适用 active M（默认 `verification-policy`）和验证规则执行：默认受影响回归集，单元与受影响范围随时，高开销验证只按 Iteration Plan 记录的档位执行；全量或同等高开销验证遵守适用的次数上限和仓库级锁，等待策略或无法加锁按 Gate 5 处理；覆盖未变化的既有结论直接沿用。autopilot 流程中高成本验证在派发前由调度者取得流程监察同意。
5. 按验证规则 › 结构自检 检查 change 结构。
6. initial 或 replan Cycle 在 Act Response 中列出完成的 task；rework Cycle 列出完成的 repair item。不新增计划外 task，不维护独立的 Iteration 状态。
7. 首次报告填写当前 Cycle 的 `Act Response`；当前 Cycle 修复后覆盖整个 Response，使其成为包含原实施和最新修复的完整当前状态，不追加逐轮历史：
   - 实际改动，含文件和符号。
   - 与计划的偏差及原因。
   - 自检发现、已修复内容和遗留 Minor 问题。
   - 验证命令与实际结果。
   - Persisted Evidence 路径；未设 required 时整节省略。
   - Experience Candidates；没有则写 `None`。
   - 未解决问题。
8. 将 `Act Response` 状态改为 `reported`。
9. 在 change 分支上提交本 Cycle 的全部改动。
10. 终止并等待用户审计。

不得填写 `Plan Review`，不得创建下一 Cycle 或下一 Iteration。

Experience Candidates 只记录可能满足以下条件的实施经验：

- Runbook：已经端到端验证成功，且可重复或风险较高的操作路径。
- Issue：当前 change 范围外、有证据的实质缺陷（公共规则 › 缺陷与适用 active M，默认 `defect-policy`）。

候选必须引用 Act Response 或 Evidence。普通测试失败、预期 RED、一次性命令和未验证建议不构成候选。Act 不创建持久化产物；用户可以随后调用 `experience-recorder`，或预先明确授权串联执行。

## 完成前检查

公共规则 › 任务与文件 覆盖任务状态、跳过原因、完成声明证据和最终报告检查；本 skill 另查：

1. `Act Response` 是否与实际代码和证据一致？
2. 所有 `required` Evidence 是否存在，或对应 Gate 已明确阻塞？
3. Experience Candidates 是否已记录证据，或在没有候选时写了 `None`？

任一答案为否，不得声明完成。

## 输出与终止

- 已完成任务。
- 修改文件。
- 任务级 Review 与自检结果。
- 已修复发现和遗留 Minor 问题。
- 验证命令与实际结果摘录。
- 当前 Iteration、Cycle 路径和 Act Response 状态。
- `blocked` 时的阻塞交接和 Evidence，或无。
- 恢复过阻塞时的阻塞恢复记录和重跑 Gate。
- Persisted Evidence 路径，或未创建的原因。
- Experience Candidates 及其证据，或 `None`。
- 跳过项和阻塞项。

然后终止。提醒用户：

- 实现反馈已等待审计。
- 需要检查或修订时调用 `plan`。
- 调用 `plan` Review 当前 Cycle；有限修复按 Review 继续当前 Cycle，`rework-required` 或 `replan-required` 时由 Plan 创建对应后继 Cycle，`accepted` 且没有剩余 Iteration 后才调用 `docs-maintainer` 收尾。
- 未归档 change，未同步全局文档，未清理分支。

## 禁止

- 自检存在未解决的 Critical 或 Important 问题时标记 `reported`。
- 用户已解决阻塞并要求继续时，仅因旧状态为 `blocked` 而拒绝恢复。
- 修改全局 tasks、SNAPSHOT、模块条目或项目记忆。
- 调用 Maintainer、Plan 或 Archivist。
- 未经用户明确授权调用 Experience Recorder。
- 归档 change、清理分支或执行其他生命周期收尾。
- 覆盖 Plan Context 或填写 Plan Review。
- 自行补全 Plan 遗漏的设计或扩大变更范围。
- 接受会改变当前 Task Definition、不变量或 Acceptance 的专家建议。
