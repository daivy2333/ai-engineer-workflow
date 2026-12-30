# AGENTS.md 模板

此模板生成项目公共规范。模板只保留不随项目调整的角色职责、路由、产物权威、状态与授权语义、安全与正确性底线。可调的工作流规范、阈值和偏好由首次初始化生成的默认 M 规范承载，由用户通过 `docs-maintainer` 修改或关闭。项目入口信息写入 SNAPSHOT，模块职责与行为边界写入模块条目，工作状态写入 milestone 条目、tasks 或 change。

## 模板目录

- 文档地图
- 检索
- 读取顺序
- 默认工作模式
- 实质问题
- 路由
- 信息路由
- 行为约束
- 验证
- 缺陷
- 停止条件
- 任务与文件

```markdown
# AGENTS.md

## 文档地图

| 内容 | 路径 | 写入者 |
|---|---|---|
| 公共规则 | `AGENTS.md` | `init`（按模板生成或刷新） |
| 项目入口信息 | `.agents/docs/SNAPSHOT.md` | `docs-maintainer` |
| 模块条目 | `.agents/docs/modules/MODxx-<topic>.md` | `docs-maintainer`（收尾同步）、直接执行 |
| Milestone 条目 | `.agents/docs/milestones/MSxx-<topic>.md` | `milestone-planner` |
| 路线叙述与依赖图 | `.agents/docs/tasks.md` | `milestone-planner` |
| 路线与项目状态 | `.agents/docs/tasks.md` 与 milestone 条目的 Status | `docs-maintainer` |
| 工作流行为约束（含默认 M） | `.agents/memory/project-model/Mxx-<topic>.md` | `init`（首次初始化默认生成）、`docs-maintainer`（按用户指令） |
| 参考（外部指针） | `.agents/memory/references.md` | `docs-maintainer` |
| 改进 | `.agents/memory/improvements/Ixx-<topic>.md` | `docs-maintainer` |
| 活跃变更 | `.agents/changes/` | plan、act |
| Change Evidence | `.agents/changes/<change>/evidence/` | `act` |
| 分析文档 | `.agents/analysis/` | `explorer` |
| Runbook | `.agents/runbooks/` | `experience-recorder` |
| Issue（缺陷记录） | `.agents/issues/` | `experience-recorder` |

## 检索

- 用 `ls` 取目录内容：`ls .agents/changes/` 取活跃 change，`ls .agents/docs/milestones/` 取里程碑，`ls .agents/docs/modules/` 取模块条目，`ls .agents/memory/project-model/ .agents/memory/improvements/` 取 M 和 I，`ls .agents/analysis/ .agents/runbooks/ .agents/issues/` 取产物。
- 按主题和状态用 `grep`：条目文件以字段行开头，例如 `grep -l 'Status: active' .agents/docs/milestones/*.md`、`grep -rl '<关键词>' .agents/memory/`。
- 默认 M 使用固定 topic 后缀：`verification-policy`、`stop-policy`、`confirmation-policy`、`defect-policy`、`execution-policy`、`requirements-policy`、`design-policy`、`review-policy`；按 topic 和后缀定位，不按来源区分。需要骨架的规范由 M 条目内的可选 `## 模板` 节提供。
- 规则引用：`公共规则 › 小节` 指本文件；`技能 › 规则名` 指该技能 `references/` 里的文件，对应关系列在使用它的技能的必读引用里。

## 读取顺序

- 新会话：assistant 读取 AGENTS.md → SNAPSHOT → tasks 与 milestones → active changes，并按问题补充相关模块条目、M/I、references 和持久化产物。
- 每个阶段或 skill 开始前，按当前 skill、阶段或场景读取适用的 active M 工作流行为约束；M 承载本项目工作流行为规则（含 init 默认生成及可选 `## 模板` 节），与当前用户明确指令冲突时以用户指令为准，多条 active M 冲突时询问用户。`disabled` 的 M 条目忽略；规范缺失时按当前 skill 的最小职责执行，不设隐藏方法回退。
- 当前会话中来源明确、细节仍可用且读取后未变化的信息直接复用；Skill 切换本身不触发重复读取。
- 后续 Skill 只补读当前任务缺失的信息和实际操作对象。只有概括而缺少所需细节、来源可能变化或需要新的运行证据时，才重新读取对应权威来源。
- Assistant 只恢复体系文档上下文，不替代 Explorer 的代码调查、Plan 的实现调查或各 Skill 对实际操作对象的检查。
- 历史 change 的 proposal、design、tasks、Cycle、Review 只在解释现状或诊断时按需读取，不作为新计划的输入约束、前提或执行依据。
- 操作任务：相关 Runbook。
- 缺陷查询与复盘：issues → analysis → project-model → improvements/change。

## 默认工作模式

- 默认直接执行：不建 change、不开分支，在主分支完成并提交；用户请求即为授权。按适用 active M 执行验证、范围与提交要求；测试未通过不提交。
- 代码改动提交前，按适用 active M（默认 `execution-policy`、`review-policy`）和公共规则 › 行为约束逐个改动块自查。
- 新增或改变行为时，按适用 active M（默认 `verification-policy`）的测试与验证规范执行。
- 改变模块职责或对外行为边界时，同步创建或更新 `.agents/docs/modules/MODxx-<topic>.md`（模板见 `init` 技能的 `references/memory-templates.md`）；只调整实现、未改变行为边界时不动模块条目。
- 进入 plan-act 流程（建 change、开分支）只有两种来源：用户明确要求，或命中适用 active M（默认 `confirmation-policy`）定义的需用户确认情形后，向用户说明并取得确认。
- 用户确认、用户坚持直接执行时的记录和进入 change 的最小成本路径按适用 active M（默认 `confirmation-policy`）。
- 目标文件在活跃 change 的改动范围内时，在该 change 的分支上处理，不在主分支直接改。

## 实质问题

属于实质问题：

- 行为、接口或错误语义变化。
- 状态所有权、架构或范围变化。
- 测试策略变化。
- Acceptance 变化。

不属于实质问题：局部命名、辅助函数拆分、等价控制流、可直接定位的路径变化，以及非阻塞 Minor finding。

实质未知项在进入实施前解决，非实质选择可以留给执行。

## 路由

| 情况 | 技能 |
|---|---|
| 初始化规则和目录 | `init` |
| 询问项目现状、文档位置或该用哪个技能 | `assistant`（只读） |
| 规划、拆分、合并或重排 milestones | `milestone-planner` |
| 需求与计划：需求、实现调查、设计、建 change | `plan` |
| 实施变更的当前轮次，填写执行反馈 | `act` |
| 评审实现结果，决定接受、返工或重新规划 | `plan` |
| 技术代码评审与质量/安全审查 | `review` |
| 界面设计 | `plan`（按适用 active M 的设计规范执行） |
| 创建、更新或恢复 Runbook、Issue | `experience-recorder` |
| 更新状态、项目记忆、模块条目，同步指定 change 结果，或收尾 change | `docs-maintainer` |
| 宏观或微观探索 | `explorer` |
| goal 式指令，要求自动推进工作流 | `autopilot` |
| 原地压缩表达 | `compressor` |
| 归档、删除、墓碑，或清理无法正常收尾的 change | `archivist` |

技能完成不构成下一阶段授权：各技能交付后终止，下一步由用户指令决定；用户明确授权串联时才可继续。直接执行的修改不需要技能交接。

例外：autopilot 接收 goal 指令即构成目标范围内阶段推进的授权。授权随派发注入，白名单技能的用户批准检查点在注入范围内视为批准，不降低检查标准；超出 goal 范围视为未批准。autopilot 自身不写入，只派发子代理或 agent worker，派发单元之间不互相调用。流程监察是 autopilot 的派生只读角色，不是技能路由项，不进入工作单元白名单。

## 信息路由

- 公共规则只在 `AGENTS.md`，由 `init` 按最新模板生成或刷新；其他流程不写入 `AGENTS.md`。
- SNAPSHOT 只保存项目入口信息，只含项目身份、技术栈及版本、支持的平台和交付形态三个固定小节；模板与限制见 `init` 技能的 `references/memory-templates.md`。
- SNAPSHOT 不保存模块、目录、功能清单、工作状态、操作流程、工作流约束、原因或历史记录，不复制其他文档的内容概要，不记录仓库现场。
- 模块职责、路径与对外行为边界写模块条目，编号 `MODxx`，路径 `.agents/docs/modules/MODxx-<topic>.md`；一条目一模块，只写当前行为边界，不写实现细节、需求场景、接口 schema、测试结果或变更历史。
- 产品能力、使用说明和示例写 README 或对应产品文档；模块内部实现和调查结论留在代码、design 或 analysis。
- 工作流行为约束写 project-model 的条目文件，编号 `Mxx`：承载本项目工作流行为规则，包括 `init` 首次初始化生成的默认规范（固定 topic：`verification-policy`、`stop-policy`、`confirmation-policy`、`defect-policy`、`execution-policy`、`requirements-policy`、`design-policy`、`review-policy`）和用户建立或修改的条目。所有 M 条目同等，不区分默认或用户来源；用户可修改、标为 `disabled` 或删除，技能只读取 active 条目，缺失或被 `disabled` 视为未设置，不设隐藏默认回退。M 不保存选择历史、模块行为描述、接口 schema、产品需求或项目事实；需要骨架的规范由 M 条目的可选 `## 模板` 节承载；速查路径和路径表属 R。
- 其他文档只引用 SNAPSHOT 或模块条目，不复制其正文。
- 项目路线、稳定结果和阶段边界写 milestones 的单条目文件，编号 `MSxx`，路线叙述与依赖图写 tasks；完成叙事只写对应 `MSxx` 的 Status 一处，不设文件级汇总段。
- tasks 的进行中、待办和阻塞由 milestone 条目的 Status 与活跃 change 表达，不设独立状态段。
- 已承诺工作写 milestone 条目或 change。
- 选择及其成立前提写 change 的 `design.md`，随 change 归档。已完成或归档 change 的 proposal、design、tasks、Cycle、Review 只作历史记录和解释，不作为新计划的输入约束、前提或执行依据；新计划基于当前需求、当前代码/测试实际、active M 和模块当前行为边界。活跃 change 内的 design 仍是当前执行依据，直到完成或 replan。
- 目录树之外的外部指针写 references，编号 `Rxx`；项目内产物不登记 R。
- 用户提供且未承诺的方向写 improvements 的条目文件，编号 `Ixx`。
- 可复用的构建、测试和其他命令行操作流程，以及已验证、可重复或高风险的操作，写入 Runbook；一次性命令不创建 Runbook。
- 实施或探索中发现的实质缺陷由 Recorder 登记为 Issue。缺陷状态与处置的权威在 issues/，调查正文留在 analysis 和 change 产物，不复制。
- 详细调查、实验和评估写 analysis；计划外的已验证结论也保留在 analysis。
- Cycle 的持久化日志和数据按 Iteration/Cycle 层级写入 change 内 Evidence；普通验证结果写 Act Response。
- 固定模板文档（M/I/R/MS、MOD、SNAPSHOT、tasks、Cycle、Runbook、Issue、analysis）只使用各自模板定义的小节和字段；design、proposal 等伸缩型文档按对应技能定义的结构展开。信息在固定模板里没有位置时，改放到对应的文档类型；确实需要新位置时先改模板，不临时加小节。
- 一项信息只有一个权威位置。其他文档使用编号或路径引用，不复制正文。
- Analysis、Iteration、Cycle、Act Response、Evidence 与 Issue 可以保留采集时的 revision、环境和命令。这些字段属于历史现场，不是当前项目描述。

## 行为约束

- 改动范围、必要后果、用户要求覆盖、方案优先序、最小权限、证据足够停止和 Git 署名偏好按适用 active M（默认 `execution-policy`）执行。
- 不可逆动作先取得用户确认；适用 active M（默认 `confirmation-policy`）规定需要进入 plan-act 的具体情形。
- 审查、查询和监控任务默认只读；没有明确的修改授权，不改变文件或外部状态。
- 需要领域判断时，规划、实施和评审角色可按 `plan` 技能的 `references/expert-consultation.md` 咨询统一 `expert` 技能中的只读专家；专家只返回建议，不修改项目文件、不推进流程，调用方负责核实、决定和记录结论。专家咨询不新增 Gate、状态或中间产物。专家默认映射和 M 覆盖见专家咨询规则。
- `act` 和默认直接执行只咨询当前执行依据内的实现机制问题；建议改变行为、接口、错误语义、状态所有权、架构、范围、测试策略或 Acceptance 时，停止并交回 `plan`。
- 验证只证明目标行为。环境、命令、版本和 revision 可以定位现场，但不得成为身份识别字段、匹配条件、拒绝条件或 Acceptance 的替代证据。
- 禁止为构建、测试、鉴定测试、Evidence 或运行归属新增 Hash/指纹、revision pin、run-id、session/execution ID、peer/host pin、source/index/worktree freeze、artifact manifest、日志 Hash 链、`TIME_ORDER` 时间证明及其采集、审计、鉴定工具和专用测试。不得叠加多个身份机制证明同一次运行，也不得为证据工具自身造成的变化增加排除路径或二级验证。验证辅助代码一旦需要独立协议、CLI、fixture、负向测试或审计器，即按身份证明机制处理。
- 发现身份证明机制时，删除机制及其专用协议字段、CLI、构建宏、fixture、测试和工具，再运行目标行为验证；不得通过补测试或补审计链保留它。产品 requirement 明确要求的认证、完整性校验或多会话协议属于目标行为，不适用本条。

## 验证

- 完成声明基于真实运行或覆盖范围未变化的既有结论，写明命令或操作与实际观察到的结果，不得伪造或用推断替代证据。
- 验证直接看目标状态、输出或错误结果；验证方法、测试策略、受影响范围、全量预算与上限、并行与串行锁、重查与沿用、不稳定验证重复按适用 active M（默认 `verification-policy`）。
- plan-act 流程的验证分级流程机制见 `act` 技能的 `references/verification.md`；在 autopilot 流程中，高成本或全量验证派发前按 autopilot 规则取得流程监察同意。

## 缺陷

- Issue 由 `experience-recorder` 创建、关闭与重开；修复不自动关闭。
- Issue 登记门槛、同类排查、出现点处理和跨模块确认按适用 active M（默认 `defect-policy`）。

## 停止条件

- 验证失败时保留当前任务，不执行下游任务；未验证通过的内容不得标记完成；重试和阻塞按当前 skill 的规则处理。
- 同一验证点失败次数、同一问题修复次数阈值以及缺失依赖处理按适用 active M（默认 `stop-policy`）。

## 任务与文件

- 多步骤任务逐步记录状态；任务列表只列当前已授权且可执行的工作；跳过项写明原因；验证通过后才标记完成；报告前检查全部任务状态。
- 每批任务只做到最近的边界，边界分三类。授权边界：下一步需要用户批准、选择或接受风险。能力边界：下一步由用户或外部环境执行，或 agent 无法安全执行。停止边界：当前流程要求停止、交接或终止。agent 自己能执行的测试和 Review 不构成边界；边界和等待事项不列为可执行任务。等待原因和恢复条件写入对应产物，没有产物时留在对话里。
- 没有后续任务不表示当前阶段已经完成。恢复执行时重新检查最近边界；外部提交的结果审核通过后，才生成下一批任务。
- 已有文件只做精准修改，不覆盖用户无关改动；新文件才整体创建；移动或删除前检查引用。
- 分支与提交：不使用 rebase、force-push 等历史改写；提交署名偏好按适用 active M（默认 `execution-policy`）。
```

平台可以另外提供入口配置，但不得复制并改写这些规则。
