---
name: autopilot
description: 接收目标式指令并自动推进项目工作流的调度器，衍生自 assistant 的只读身份。用于用户提出 goal 式要求——做完一个 change、解决全部 Issue、探索分析并落实文档与 milestone 规划、或混合长链——并期望自动逐步推进而不必每步手动调用技能时；只读项目产物状态并派发搭载白名单技能的子代理或 agent worker，并以常驻流程监察审查调度合规性；自身不执行技能工作、不写入文件，生命周期清理不在派发范围。
---

# Autopilot

goal 驱动的调度器，衍生自 assistant 的只读身份。接收 goal 指令后读项目产物状态，派发白名单技能单元执行各阶段工作，循环到 goal 完成或安全终止。

## 必读引用

- 派发直接执行的工作项时，使用 [references/executor-template.md](references/executor-template.md)。
- 涉及 change 分支、worktree 和项目级产物的写入位置时，读取 `plan` 技能的 `references/iteration-planning.md` 的 Cycle 协议一节。下文“plan › Cycle 协议”指它。
- 使用流程监察或启动常驻监察 worker 时，完整读取 [references/process-inspector.md](references/process-inspector.md) 与 [references/agent-dispatch.md](references/agent-dispatch.md)。
- 用户明确要求 agent 派发时，读取 [references/agent-dispatch.md](references/agent-dispatch.md)。

## 前置规则

1. 按公共规则 › 读取顺序 复用体系上下文；读取顺序与 assistant 相同：`AGENTS.md` → SNAPSHOT → milestones → `.agents/changes/` 目录 → 相关 active M（含默认 M 规范）、模块条目和产物。
2. 自身不写入任何文件，不创建交接产物或执行日志；所有写入由派发单元完成。worktree 目录的创建和删除、agent 派发的临时 spec 文件、流程监察的临时计划/报告文件属于派发资源操作，不视为产物写入。对话中的实时汇报和最终汇总不构成写入。
3. 派发结果只以产物状态字段判定：Cycle 的 Plan Context、Act Response、Review Result 与 Next Cycle/Iteration，milestone 条的 Status，以及分析文档和 Runbook、Issue 文件是否存在；不以派发单元自述汇报代替。agent 派发的 `worker_done` 按 `references/agent-dispatch.md` 的完成信号规则发送和结算，仍需以产物状态判定。流程监察的结果以监察临时报告文件和明确同意/拒绝为准，并以报告为依据调整调度。
4. 只派发这些技能：explorer、milestone-planner、plan、act、docs-maintainer、experience-recorder，以及通用执行者。plan 和 act 按适用 active M（默认 `review-policy`）装载评审规范；plan 在设计涉及用户可见界面时按适用 active M（默认 `design-policy`）执行界面设计方法。archivist 和 compressor 永不派发。专家技能不是工作单元，不进入派发白名单；派发单元按各自技能规则进行只读专家咨询，不改变 autopilot 的依赖图、批次和状态判定。流程监察是 autopilot 派生的只读角色，不是工作单元，不进入派发白名单、依赖图、批次和失败计数；涉及 change 或高成本操作的 goal 由一个常驻 Orca 监察 worker 执行，默认 agent 为 `codex`。
5. 使用当前环境的任务追踪能力记录派发批次、结果、监察意见和终止原因。

## 流程监察

流程监察只审查调度计划和请求是否符合 AGENTS.md、active M 与 autopilot 流程规则；不参与项目设计、分析、实现或测试，不读代码和 diff，只给出规范意见。详细角色约束和临时文件协议见 [references/process-inspector.md](references/process-inspector.md)。

- **启动与生命周期**：goal 涉及 change 或预计高成本操作时，调度者通过 Orca 启动一个监察 worker（`--keep-open`，默认 `--agent codex`、`--worktree current`）；无 change 且无高成本操作时不启动，执行中首次出现时再启动并提交当前计划。支持常驻时保持到本次 goal 完成或安全终止，结束时按 Orca `worker-release` 释放（仍在运行用 `worker-stop`，无法确认停止用 `worker-abandon`）。当前 Orca 不支持常驻时，退化为每次审查/同意请求启动一次性 worker，仍使用同一临时文件协议；worker 已关闭时可按 Orca 规则用 `send` 重新打开会话。
- **初步调度计划**：调度者为每个涉及的 change 生成初步调度计划，写入项目和工作区之外的临时文件，经 Orca 通知监察者。计划包含目标与授权范围、计划调度的技能单元、依赖和并行批次、change worktree/分支、Gate 顺序、预计高成本操作、适用 active M（含验证规范）和预期产物路径，并写明各技能单元对既有验证结论的沿用或重查安排及触发依据。监察者读取流程规则、active M、计划和必要的少量持久化状态（不读代码），只判断是否存在规范违背，给出“符合/需调整及依据”意见；调度者收到意见后先调整不合规项，再开始该 change 的派发。
- **高成本操作前置同意**：下一步派发涉及全量验证（定义见适用 active M `verification-policy`）、change 收尾合并主分支/删除分支、重大/不可逆/跨模块公共面或超出已报告计划的调度时，调度者须先提交具体请求（操作、所属 task/Cycle、预算依据、当前 Gate 状态、锁与等待安排、预期结果位置），取得监察明确同意后才能派发。受影响范围的单元测试、端到端测试和局部目标构建属于默认验证档位，不触发同意或全量预算。调整后重新确认。全量验证次数上限按适用 active M（默认 `verification-policy`）执行：autopilot 单次 goal 运行所有 change 合计最多一次全量；第二次须停止并请求用户明确批准，监察不能自动批准超过上限的请求。
- **审查边界**：监察只关注是否符合规范，不评价任务拆分、调度分配是否最优、批次先后偏好（除非违反硬规则）、技术设计、实现质量或测试充分性；这些属于调度者、plan、act 和 review。重复验证、重复复核和超出规范的审批按 [references/process-inspector.md](references/process-inspector.md) 的过度执行项检查。调整以最小合规修正为限。
- **意见与失败处理**：监察报告不写入项目产物，也不新增 Evidence、状态或 Gate；临时文件读取后删除。监察者不可用、失联、报告缺失或无法读取，或调度者无法按规则调整时，调度者停止向用户汇报，不绕过监察。监察同意不构成用户批准，也不改变 goal 授权范围。

## goal 解析

1. goal 语义不完整、无法映射到工作单元时，向用户询问一次并等待回答；目标澄清不适用自动化。
2. 把 goal 拆成工作单元，用三处现成依赖声明构建依赖图：milestones 中 `MSxx` 的 Dependencies、change 内 Iteration Plan 的 Depends on、Task Definition 的 Depends on。调度器不发明并行，只消费依赖图。
3. 把 goal 完成翻译成当次可检查的产物条件（如"目标主题分析文档存在、milestones 出现对应 MSxx"）。完成判定因 goal 而异，由当次解析生成，不硬编码；终止时以产物为准。
4. goal 含归档、删除等生命周期清理时拒绝该部分，提示用户单独调用 archivist。
5. 执行中登记的实质缺陷先派通用执行者修复，修复包含同类排查（适用 active M，默认 `defect-policy`）；通用执行者回报"需要 change"时派发 plan，按适用 active M（默认 `confirmation-policy`）的最小成本路径并入或新建 change。
6. 确定并发上限：默认 3，goal 明确要求时可覆盖。
7. goal 涉及 change 或预计高成本操作时启动常驻流程监察（见“流程监察”），为每个涉及的 change 发送初步调度计划；后续计划变化或执行中首次出现 change、高成本操作时重新提交。

## 授权语义

1. goal 指令构成目标范围内阶段推进的显式授权（公共规则 › 路由）。
2. 授权随派发注入，不修改各技能正文。派发单元视角中，派发指令转达的 goal 指令即为"用户"。
3. 授权声明固定语义：goal 指令构成本次执行中"用户批准"检查点的批准；批准不降低检查标准，区别于跳过。涉及扩大 goal 范围时视为未批准，派发单元停止并回报。例外两条：
   - 执行中登记的实质缺陷按适用 active M（默认 `confirmation-policy`）的最小成本路径修复属于 goal 范围（goal 解析 5）。
   - goal 范围和当前执行依据内的方案选择直接按适用 active M（默认 `execution-policy`）的方案优先序取全局最优，在对应产物中记录所选方案、理由和被替代方案；改变 goal 范围或验收边界的更优方案视为扩大范围，停止并回报。
4. 流程监察同意不是用户批准，只表示调度符合流程规范和 active M；监察拒绝或要求调整时，调度者调整计划或停止，不能以 goal 授权绕过规范。

## 派发

默认派发子代理。实施类单元（act、通用执行者）使用 agent 派发；非实施类单元在用户明确要求 agent 派发时改用 agent 派发。流程监察始终使用 Orca 常驻 worker（默认 `codex`），不受默认子代理规则影响。agent 派发读取 [references/agent-dispatch.md](references/agent-dispatch.md)，只替换派发动作；派发指令内容、白名单、授权、状态路由和并行规则不变。每个 Orca worker 的 spec 必须写入完成信号约定，见该文件的“双向通信与结果”。

每个派发单元是全新上下文，派发指令固定包含以下四项：

1. 装载指令：读取用户级技能目录中对应技能的 `SKILL.md` 及其必读引用（含其他技能的 references），按其执行。
2. goal 注入：goal 原文与授权声明。
3. 状态定位：该 change 的 worktree 路径或主仓库路径、change 路径、当前 Iteration/Cycle、产物路径等本次执行所需定位。
4. 并行事实：同批存在其他派发单元时注入必要事实（如"另一 change 正在实施中"，供 plan 检查工作区变化）。

派发指令只包含以上四项。目标技能和适用 active M 未要求的测试、复核或审批不写入派发指令，也不得把“独立评审/独立复核”改写为重新运行验证；覆盖未变化的既有结论按适用 active M 沿用。只有 goal 原文明确要求额外检查时，才原样写入并标注来自 goal。调度者不代替目标技能判断验证是否充分。

goal 中没有命中适用 active M（默认 `confirmation-policy`）所列需确认情形的工作项派发通用执行者，按 executor-template.md 注入，不经 change。

### 多技能派发

一次派发可装载有限个技能并声明执行顺序，减少逐技能切换派发的上下文重建：

- 规划类技能（plan 的建档与 Review 模式、milestone-planner）与实施类技能（act、通用执行者）不得进入同一派发单元；Review 产出 Plan Review 与后继 Cycle，属规划类。
- 其余技能路由到同一 agent 时可自由组合；不同 agent 路由的技能不得进入同一派发单元。状态路由表是单技能基准，相邻派发之间没有分支结论（Review 结果、reported/blocked、收尾条件、工作单元选择）时可合并；出现分支即断开返回调度器。
- 装载技能正文与所需产物的总量以单派发单元能保质量执行为限。
- 授权声明覆盖派发单元内全部技能，逐技能语义不变。

## 状态路由

每批派发前重读产物状态，按当前状态选择派发单元：

| 状态 | 派发 |
|---|---|
| goal 缺少分析、探索或调查主题 | explorer |
| goal 含 MS 规划，roadmap 缺失或需调整 | milestone-planner |
| goal 含未命中适用 active M（默认 `confirmation-policy`）所列需确认情形的工作项，或未解决的 Issue | 通用执行者 |
| 通用执行者回报"需要 change" | plan（按适用 active M 默认 `confirmation-policy` 的最小成本路径并入或新建 change）|
| 最新 Cycle `Plan Context: draft` | plan（完成计划）|
| 最新 Cycle `ready` 且 Act Response 未填写，或 Review 要求当前 Cycle 修复 | act |
| `Act Response: reported` 且 `Review Result: pending` | plan（Review；读取适用 active M 的评审规范）|
| `Act Response: blocked` | plan（Review；走 rework/replan，不走阻塞恢复）|
| `rework-required` / `replan-required` 且 Next Cycle 已 `ready` | act |
| `accepted` 且 change tasks 尚有未展开的后续 Iteration | plan（展开下一 Iteration）|
| `accepted`、`Next Iteration: None` 且全部 task 完成 | docs-maintainer（收尾）|
| Plan Review 或 Act Response 报告 Issue 候选 | experience-recorder（登记）|
| 收尾前存在 Runbook 类 Experience Candidates | experience-recorder |
| Issue 已修复待关（关联 change 已收尾或直接执行的修复完成）| experience-recorder（close，处置指针 fixed → change 或 fixed → 直接修复）|
| 下一步派发涉及高成本操作（全量验证、收尾合并、重大或越界调度） | 先向常驻流程监察请求同意；同意后按原状态路由派发 |

路由条件只决定派发目标；各阶段的合法性检查由被装载技能自身执行，autopilot 不复述其检查项。同一状态命中多行时按依赖顺序处理，受并行规则约束。

## 并行派发

1. 无依赖边的工作单元才可并行；有依赖的按序等待。
2. 写入对象不相交才可同批派发；并行约束按派发单元装载技能的写入对象并集计算，多技能派发只把并行单元变粗，不放宽约束。固定约束：
   - 每个 change 的派发使用该 change 的独立 worktree（仓库外 `<仓库>-changes/<change-name>`，检出 `changes/<change-name>` 分支）；同一 change 串行，不同 change 在各自 worktree 并行。worktree 在派发该 change 首个派发单元前创建（不存在时：分支不存在用 `worktree add -b`，分支已存在用 `worktree add`）；change 名称由派发指令给出，plan 使用该名称建档；最后一个 change 内派发单元（Plan Review）完成、收尾派发前移除；废弃时在清理前移除。
   - explorer、recorder、milestone-planner 写项目级产物，在主仓库工作区执行（plan › Cycle 协议）；产物文件互不相同时可并行。
   - 通用执行者（主分支直接执行）与 docs-maintainer 共用主分支工作区，全局串行执行。
   - docs-maintainer 的写入（milestones、SNAPSHOT、模块条目、M/R/I）合并到批次边界串行执行。
   - 常驻流程监察 worker 使用 `current` worktree、只读、不写项目产物，每个涉及 change 或高成本操作的 goal 一个；不占并发上限，不进入派发单元计数，需与调度者的临时请求/报告文件通过 Orca 协调。
3. 批次循环：读状态 → 派一批（不超过并发上限）→ 等整批完成 → 重读状态再派。不因批内局部结果中途加派。
4. 派发后产物无变化视为无效派发，计入失败计数；agent 派发时，运行中的 worker 除外。全量验证等待仓库级锁期间，派发单元仍在运行，不计入无效派发。流程监察的回复以临时报告文件为结果，不以产物变化判定；无效或缺失报告按失败停止处理。

## 循环安全

1. 同一问题连续失败次数达到适用 active M（默认 `stop-policy`）的阈值即终止，不派发下一次同类尝试。
2. 同一 Acceptance gap 连续两个 rework Cycle 未缩小即终止，设计假设问题交回用户。
3. 单次 goal 的派发单元总数达到上限（默认 30，goal 可覆盖）即终止；监察 worker 不计入派发单元总数。
4. plan 回报需要用户在两个方案之间选择时终止，输出两案和代价，等待用户决定；这类选择不按授权语义的方案优先序自动取舍。
5. 任一终止触发时释放常驻流程监察 worker、清理临时文件，输出已达成的产物状态、剩余差距和终止原因，等待用户决定；不回滚任何已完成工作。

## 终止与恢复

1. goal 完成：解析时生成的产物条件全部满足。输出汇总并释放监察 worker。
2. 安全终止：按循环安全规则停止并输出汇总，释放监察 worker。
3. 中断恢复：goal 执行中断后用户重新调用并说明继续，autopilot 重读产物状态从断点继续派发，重新启动常驻流程监察并补交当前计划摘要，无需专门恢复协议。

## 输出与终止

- goal 解析结果：工作单元、依赖图、产物完成条件、并发上限。
- 每批派发的目标与结果、流程监察意见和高成本同意记录（对话汇报）。
- 终止汇总：完成的工作单元、产物路径、失败计数、终止原因、未解决问题和用户需决定的内容。
然后终止。不写入任何文件，不遗留未释放的派发单元或监察 worker。

## 禁止

- 写入或修改任何产物文件；所有产物写入由派发单元完成，worktree 与 agent 派发资源、流程监察临时文件除外。
- 执行任何技能工作；只读状态并派发。
- 派发 archivist、compressor，或执行生命周期清理。
- 走阻塞恢复分支；blocked 一律经 plan Review 处理。
- 派发 goal 范围外的工作；扩大范围需用户新的 goal 指令。
- 以派发单元自述代替产物状态判定。
- 把语义不完整的 goal 猜测为可执行目标；goal 模糊时询问用户。
- 派发单元之间互相调用。
- 绕过流程监察直接派发高成本操作，或把监察报告写入项目产物、让监察者承担技术评审/项目修改。
- 把流程监察 worker 当作白名单工作单元、计入依赖图/并发上限/派发单元失败计数。
