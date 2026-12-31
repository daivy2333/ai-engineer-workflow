# Change Cycle 模板

Plan 创建 Cycle 文件时使用本模板。每个 Cycle 文件位于 change 的 `iterations/<III-title>/` 下。模板随 plan 技能分发，不生成项目级副本。

```markdown
# Iteration <III> / Cycle <CCC>: <TITLE>

## Plan Context

- Status: draft
- Cycle Type: initial | rework | replan

**Cycle Scope**

- Change tasks: <本逻辑 Iteration 的 task ID>
- Acceptance gaps: <仅 rework/replan 写：本 Cycle 必须关闭的既有验收缺口；initial 省略本行>
- Repair items: <仅 rework 写：T2-R1 等本地 repair item；initial 和 replan 省略本行>
- Inherited scope: <继续有效的 requirement、task 和约束>
- Excluded scope: <不属于当前 Iteration 的新需求、清理或其他工作>
- Applicable M: <本 Cycle 必须遵守的 active M 编号与规则正文；Act 执行所需的模板内容（如任务级检查表）一并写入；没有则写 None>

**Objective**

<本 Cycle 完成后应达到的可验证结果；rework 仍服务于原 Iteration Acceptance>

**Background**

<仅 rework 和 replan 写：需求来源、历史问题和本 Cycle 原因；initial 不设本节>

**Investigation Facts**

- Starting point: <revision、当前实现、已有能力、已知限制和变更前的验证结果；revision 仅用于定位现场和判断适用性，不作 Acceptance 或匹配条件；可引用未失效的既有结论并注明来源>
- Current-State Evidence: <Plan 已确认且与实施直接相关的文件、模块、符号及职责，入口、目标符号、调用者、被调用者、调用链、数据流、状态、错误路径和测试入口；只写跨任务共享的事实，单个任务的当前行为、目标行为只写在它的 Task Definition；可引用 Explorer 来源，但不得要求 Act 回读才能执行>

**Implementation Guidance**（可选）

<只在存在 Task Definition 未覆盖的顺序、禁令或关键取舍时写；没有则整节省略>

**Task Definitions**

Task Definition 是 Act 的任务级执行依据，其 Targets、Current/Required behavior 和 Preserve/Forbidden 共同表达变更范围与责任边界。对每个 initial/replan task 或 rework repair item 使用：

### <Task/Repair ID>: <可验证结果>

- Requirement: <映射；适用需求规范要求场景时一并写场景>
- Depends on: <依赖或 None>
- Targets: <path::symbol，可多项>
- Current behavior: <当前可观察行为>
- Required behavior: <完成后可观察行为，含必须完成的接口、状态或错误语义变化>
- Preserve: <必须保持的约束>
- Forbidden: <不得修改或扩大的范围>
- Test: <需新写的测试（类型、位置、最小用例集）或复用的既有测试，或明确不新增测试及替代验证方式；验证位置、命令与通过条件；失败含义；适用 active M 要求的先行观察、形式化验证或附加步骤一并写明>
- Additional verification: <仅写 Test 未覆盖的人工步骤、边界或端到端检查；没有则省略>

变量名、辅助函数拆分和等价局部控制流不写入 Task Definition，除非它们影响可观察行为或责任边界。

**Invariants**

<不得破坏的行为、兼容性和架构约束；执行依据失效、实际代码与 Task Definition 冲突或命中 Gate 5 时停止当前任务并返回 Plan>

**Acceptance**

<可观察验收条件及对应的 requirement（及适用需求规范要求的场景）；task、代码和测试的映射由 Task Definition 和需求映射承载；跨任务判定由 Verification 承载，不在这里重复；跨任务行为语义写在此处或 Invariants>

**Verification**

<按适用 active M（默认 `verification-policy`）写跨任务或端到端的验证判定：自动命令或人工步骤与通过依据；任务内验证由 Task Definition 的 Test 覆盖，不重复；不得使用身份证明机制或判定层替代行为验证>

**Gate 2 Readiness**

<一行结论；只逐项列 BLOCKED/SKIPPED 及证据。检查项见 plan 的 Gate 2>

**Persisted Evidence**（可选）

- Mode: required

<默认省略本节（Act Response 足以承载验证结果，无需论证）。只有满足 Evidence 白名单且能回答四问（见 `act` 技能的 `references/evidence-format.md`）时才设为 required，并逐项列出文件和通过条件>

**Risks and Notes**

<条件性风险、非实质未知项、跳过项和额外注意事项；不得把需要 Act 决定接口或错误语义的问题留在此处>

## Act Response

- Status: <reported | blocked>

### 实际改动

<实际完成内容；含修改的文件、符号和作用>

### 与计划的偏差

<偏差、原因和影响；计划外新增的测试及必要性写在此处；没有则整节省略>

### 阻塞交接

<正常完成整节省略；blocked 时填写：>

- Discovered at: <task / repair item / step / Gate>
- Expected vs Actual: <Plan 预期与实际情况>
- Impact: <为何不能按当前 Cycle 继续>
- Remaining work: <已完成与未开始任务、工作区状态一行>
- Resume condition: <当前 Cycle 可恢复的条件；需 Review 时说明>

### 阻塞恢复

<常规出路是 Plan Review（rework/replan）。仅当用户直接给出事实、办法或接受风险并明确要求继续当前 Cycle 时追加：记录用户指令、恢复点和需重跑的验证；保留原阻塞交接>

### 自检

<自检发现、已修复内容和遗留 Minor 问题；没有发现则整节省略>

### 验证

<命令或操作、实际结果、支持的 Acceptance 和结论；沿用既有结论时注明来源>

### Persisted Evidence

<默认整节省略；设为 required 时写 `../../evidence/<III-title>/<CCC-title>/README.md` 及所列文件>

### Experience Candidates

<有候选时记录类型、主题、证据和满足产物门槛的原因；没有则写 `None`>

### 未解决问题

<未解决问题；没有则整节省略>

## Plan Review

- Review Result: pending

**Findings**

<基于代码、diff 和验证证据的发现；区分阻塞 Acceptance 与非阻塞 Minor finding，偏差原因（Plan 遗漏、Plan 错误、Act 偏离、现状变化或新证据）并入本节>

**Acceptance Gaps**

<未满足的既有 Acceptance 及证据；没有则整节删除，不写"无">

**Evidence**

<文件、符号、命令和输出；沿用 Act Response 未失效结论时注明来源>

**Follow-up Decision**

<为何接受、为何留在当前 Cycle 修复、为何创建 rework Cycle，或为何必须重新规划>

**Iteration Plan Update**

<仅 `replan-required` 填写目标、范围、依赖、验证方式或验收边界变化；没有则整节省略>

**Next Cycle**

<`rework-required` 或 `replan-required` 创建的同一 Iteration 后继 Cycle；当前 Cycle 修复或没有后继时写 None>

**Next Iteration**

<仅在当前 Iteration 被接受后记录下一逻辑 Iteration 路径；没有则写 None>
```

## 写入规则

模板结构与目录命名：

- Plan 创建 Iteration 目录和 Cycle 文件；Iteration 目录使用 `<III-title>/`，Cycle 文件使用 `<CCC-title>.md`，两级编号都从 `000` 递增。
- Plan 创建文件时把 `Plan Context` 状态设为 `draft`；Gate 2 全部通过或被用户明确跳过且计划获批后，最后改为 `ready`。未通过时保持 `draft`，不得交给 Act。
- Plan 在 change `tasks.md` 中规划全部逻辑 Iteration，但只展开当前 Iteration 和当前 Cycle。
- Plan Context 必须自包含 Act 所需的实现事实和执行依据，不以 Assistant、Explorer、Analysis 或前序 Cycle 的引用代替必要正文；引用可以保留证据来源，但 Act 不得被要求沿引用链回读。适用的 active M 工作流行为约束及 Act 执行所需的模板内容写入 `Applicable M`，Act 以 Plan Context 为准，不要求回读 M 条目。

Cycle 的状态迁移、覆盖与冻结、Review Result 最终结论与重入、rework 与 replan 边界，按 [iteration-planning.md](iteration-planning.md) 执行；阻塞恢复和 Experience Candidates 授权见 `act` 技能正文；Persisted Evidence 规则见 `act` 技能的 `references/evidence-format.md`。本文件不重复协议正文。
