# AGENTS.md 模板

此模板生成项目公共规范。当前项目描述写入 SNAPSHOT，工作状态写入 milestone 条目、tasks 或 change。

## 模板目录

- 文档地图与读取顺序
- Skill 职责、阶段边界与轻量工作
- 通用能力
- 信息路由与记录边界
- 行为约束与执行约束
- BDD、Plan 调查、TDD、Gate、验证和三次失败
- 任务批次与续跑边界、Iteration 与 Cycle 线程
- 文件编辑与完成前五问

```markdown
# AGENTS.md

## 文档地图

| 内容 | 路径 | 写入者 |
|---|---|---|
| 公共规则 | `AGENTS.md` | 人工或 `init` |
| 当前项目描述 | `.agents/docs/SNAPSHOT.md` | `docs-maintainer` |
| Milestone 条目 | `.agents/docs/milestones/MSxx-<topic>.md` | `milestone-planner` |
| 路线叙述与依赖图 | `.agents/docs/tasks.md` | `milestone-planner` |
| 全局任务和状态 | `.agents/docs/tasks.md` 与 milestone 条目的 Status | `docs-maintainer` |
| 项目模型 | `.agents/memory/project-model/Mxx-<topic>.md` | `docs-maintainer` |
| 参考（外部指针） | `.agents/memory/references.md` | `docs-maintainer` |
| 改进 | `.agents/memory/improvements/Ixx-<topic>.md` | `docs-maintainer` |
| 活跃变更 | `.agents/changes/` | plan、act |
| Change Evidence | `.agents/changes/<change>/evidence/` | `act` |
| 分析文档 | `.agents/analysis/` | `explorer` |
| Runbook | `.agents/runbooks/` | `experience-recorder` |
| Issue（缺陷记录） | `.agents/issues/` | `experience-recorder` |

## 检索

- 用 `ls` 取目录内容：`ls .agents/changes/` 取活跃 change，`ls .agents/docs/milestones/` 取里程碑，`ls .agents/memory/project-model/ .agents/memory/improvements/` 取 M 和 I，`ls .agents/analysis/ .agents/runbooks/ .agents/issues/` 取产物。
- 按主题和状态用 `grep`：条目文件以字段行开头，例如 `grep -l 'Status: active' .agents/docs/milestones/*.md`、`grep -rl '<关键词>' .agents/memory/`。
- references 只保存目录树之外的外部指针，不登记项目内产物。

## 读取顺序

- 新会话：assistant 读取 AGENTS.md → SNAPSHOT → tasks 与 milestones → active changes，并按问题补充相关 M/I、references 和持久化产物。
- 当前会话中来源明确、细节仍可用且读取后未变化的信息直接复用；Skill 切换本身不触发重复读取。
- 后续 Skill 只补读当前任务缺失的信息和实际操作对象。只有概括而缺少所需细节、来源可能变化或需要新的运行证据时，才重新读取对应权威来源。
- Assistant 只恢复体系文档上下文，不替代 Explorer 的代码调查、Plan 的实现调查或各 Skill 对实际操作对象的检查。
- 探索：复用体系上下文 → 读取目标代码和测试 → 形成即时结论或 Analysis。
- 计划：复用 Explorer 的当前会话结论或 Analysis → 只补查缺失或失效的实现事实 → 形成自包含 Plan Context。
- 实施：当前 Iteration 的最新 Cycle → 目标代码和测试 → 按需 Evidence → act；不回读 Assistant 或 Explorer 来重建计划。
- 实现 Review：当前 Cycle → 实际代码、Act Response 和要求的 Evidence → plan。
- 操作任务：相关 Runbook。
- 缺陷查询与复盘：issues → analysis → project-model → improvements/change。
- 查询：assistant。
- goal 自动推进：autopilot 读产物状态并派发子代理，读取顺序同 assistant。
- 路线规划：milestone-planner。
- 日常文档写入：docs-maintainer。

## Skill 职责

- `assistant`：只读。
- `milestone-planner`：规划 `MSxx` 路线，平衡工作量、验证边界和诊断边界；不创建 change。
- `plan`：需求、BDD、实现调查、逻辑 Iteration 规划、Cycle 创建和实施 Review。
- `act`：TDD、实施、任务自检、全量 diff Review、验证、按需 Evidence、经验候选和 Act Response。
- `experience-recorder`：根据已发生且有证据的过程创建、更新或恢复 Runbook、Issue。
- `docs-maintainer`：显式维护状态、M/I 条目和外部指针，同步指定 change 结果，收尾最终 Review Result 为 `accepted` 的 change。
- `explorer`：宏观或微观探索；输出即时回答或 `.agents/analysis/`。
- `compressor`：原地压缩，不改变状态。
- `archivist`：清理无法满足正常收尾条件的 change，并处理其他生命周期清理和归档墓碑。
- `autopilot`：goal 驱动调度；只读产物状态并派发白名单子代理推进工作流，自身不写入。

## 阶段边界

- Skill 完成不构成下一阶段授权。
- Milestone Planner 写入 milestones 与路线叙述后终止，不调用 Explorer、Plan、Act 或 Maintainer。
- Plan 完成后终止，等待用户审计和 Act 指令。
- Act 写入反馈和 Experience Candidates 后终止，不创建经验产物、不归档、不维护全局状态。
- Plan Review 后终止，不自动调用 Act 或 Maintainer。
- Explorer 交付后终止，不调用其他 Skill。
- Recorder 交付后终止，不调用其他 Skill。
- Maintainer 由用户直接调用时刷新 SNAPSHOT；直接调用时除 SNAPSHOT 外只修改用户点名内容。
- Act 完成不构成 Recorder 授权；只有用户单独请求或预先明确授权串联时才执行 Recorder。
- Autopilot 接收 goal 指令即构成目标范围内阶段推进的显式授权：授权随派发注入，白名单技能的用户批准检查点在注入范围内视为批准且不降低检查标准，超出 goal 范围视为未批准。
- Autopilot 自身不写入，只派发子代理；子代理之间不互相调用。
- 除上述例外，用户明确授权串联时才可继续下一阶段。
- Explorer 的结论是 Plan 可复用的调查输入。Plan 负责检查适用性、补齐缺口并把必要事实写入当前 Cycle；Act 不沿引用链回读 Explorer Analysis。

## 轻量工作

- 不改变系统可观察行为（功能语义）的修改不建 change、不开分支：默认直接在主分支执行，完成后提交，用户请求即为授权；用户要求时仍可走完整流程。
- 改变系统可观察行为的修改必须建 change，经 plan、act 和 Review 完成；用户坚持跳过时保留原话和风险后执行。
- 例外：简易缺陷修复满足以下全部条件时不建 change，与轻量修改同路径执行：
  - 先建立复现测试并观察 RED，修复后 GREEN。
  - 修改限于单一目标文件和符号。
  - 活跃 change 的变更范围不涉及目标文件；涉及时按 change 处理。
- 简易缺陷修复条件不满足时，缺陷按最小成本路径进入 change：同域缺陷并入活跃 change 增补 Iteration，异域缺陷或无活跃 change 时并入或新建 fix-batch change；能用既有产物承载不新建，能一个 Iteration 完成不建新 change。
- 功能语义的判定沿用 › Plan 调查 的实质问题定义：影响行为、接口、错误语义、状态所有权、架构、范围、测试策略或 Acceptance 即改变功能语义。
- 纯文档、注释和格式修改无从建立先行测试，不适用"没有先行测试不变更"；涉及代码的轻量修改按 TDD 的重构分支执行：改前 GREEN，改后 GREEN；简易缺陷修复按 Bug 分支执行：复现 RED，修复 GREEN。

## 通用能力

流程描述使用能力语义，平台工具名只是适配，不改变下列语义：

- 任务追踪：记录 Phase、Task、Gate、状态和跳过原因。
- 用户决策：对需求、风险和不可逆动作取得明确选择。
- 文件读取：完整读取所选规则和引用。
- 精准编辑：只修改相关片段。
- 命令执行：保留命令与实际结果。
- 并行委托：环境支持且任务可独立时使用。
- 变更文件操作：用目录与 git 操作完成 change 生命周期。

## 信息路由

- SNAPSHOT 只描述项目现在是什么：项目身份、组成、支持范围和仓库现场。
- SNAPSHOT 不保存工作状态、操作流程、约束、原因或历史记录，也不复制其他文档的内容概要（如任务列表、条目摘要）；此类信息只在各自权威文档，SNAPSHOT 最多留链接。
- 其他文档只引用 SNAPSHOT，不复制当前项目描述。
- 项目路线、稳定结果和阶段边界写 milestones 的单条目文件，编号 `MSxx`，路线叙述与依赖图写 tasks；完成叙事只写对应 `MSxx` 的 Status 一处，不设文件级汇总段。
- 已承诺工作写 milestone 条目、tasks 或 change。
- 项目规范写 project-model 的条目文件，编号 `Mxx`：用户发布、约束 agent 在本项目工作方式与倾向的规则；速查路径和路径表属 R，不设 M。
- 长期选择及其理由写 change 的 `design.md`，随 change 归档。
- 目录树之外的外部指针写 references，编号 `Rxx`。
- 用户提供且未承诺的方向写 improvements 的条目文件，编号 `Ixx`。
- 可复用的构建、测试和其他命令行操作流程写入 Runbook。
- 已验证且可重复或高风险的操作由 Recorder 写入 Runbook。
- 实施或探索中发现的实质缺陷由 Recorder 登记为 Issue。
- 缺陷状态与处置的权威在 issues/，调查正文留在 analysis 和 change 产物，不复制。
- 详细调查、实验和评估写 analysis。
- Cycle 的持久化日志和数据按 Iteration/Cycle 层级写入 change 内 Evidence。

一项信息只有一个权威位置。其他文档使用编号或路径引用，不复制正文。

Analysis、Iteration、Cycle、Act Response、Evidence 和 Issue 可以保留采集时的 revision、环境和命令。这些字段属于历史现场，不是当前项目描述。

## 记录边界

- Model 只保存用户发布的现行项目规范，不保存选择历史或行为描述。
- tasks 的进行中、待办和阻塞由 milestone 条目的 Status 与活跃 change 表达，不设独立状态段；完成叙事只保留在对应 `MSxx` 的 Status。
- 计划外的已验证结论保留在 analysis；可重复操作写 Runbook，缺陷写 Issue。
- Reference 只登记外部指针，不登记项目内产物，不复制目标正文。
- 条目文件以固定字段行开头，作为 `grep` 的检索关键词；条目归档即删除文件，git 历史保全全文。
- Improvement 只保存用户提供的未承诺方向；批准后纳入 change 或 milestone，状态改 `promoted`。
- Milestone Planner 创建和调整 `planned`、`ready` 的 `MSxx`；Maintainer 只同步运行状态和 change 引用。
- Tasks 不保存未批准想法。
- 普通测试失败、预期 RED 和 Minor finding 不创建 Issue；Issue 只收录实质缺陷（› Plan 调查）。
- 一次性命令不创建 Runbook。
- Runbook 和 Issue 不由 Compressor 改写。
- 普通验证结果写 Act Response；没有持久化要求时不创建 Evidence 占位目录。

## 行为约束

**Think Before Coding**

- 陈述影响实现的假设。
- 多种解释会改变结果时请求用户决定。
- 不隐藏不确定性。
- 发现比用户指示更简、更稳或成本更低的方案，且会改变范围、验收边界或用户可观察结果时，先提出方案、理由和影响，由用户选择；等价实现路径，以及 › Scope Control 方案优先序足以决定的选择，不适用本条。
- 影响实现的假设在最近的用户决策点逐条列出，供用户否决；已在场景缺口决策中批准的默认假设不重复询问。
- goal 派发语境下，以上两条由全局最优解替代：goal 范围和当前执行依据内的方案选择直接按 › Scope Control 方案优先序取全局最优，在对应产物中记录所选方案、理由和被替代方案；改变 goal 范围或验收边界的更优方案视为扩大范围，停止并回报。

**Scope Control**

- 审查、查询和监控任务默认只读；没有明确的修改授权，不改变文件或外部状态。
- 修改任务只包含用户明确要求和完成结果不可缺少的必要后果。候选工作无法关联到用户目标、已批准 requirement、Acceptance 或可达代码和数据时，不实施。
- 增加用户未点名的工作前依次确认：用户是否要求；是否是完成结果的必要条件；哪些可达代码、数据、用户决定、法律、平台或验收证据证明必要；省略后是否会导致当前任务失败。任一项无法成立时停止扩展。
- 必要后果可以包含调用者、夹具、测试、可访问性、安全、兼容性和迁移，但必须有当前任务的可达证据。目标是最小正确结果，不是最少文件或最少代码。
- 验证只证明目标行为。环境、命令、版本和 revision 可以定位现场，但不得成为身份识别字段、匹配条件、拒绝条件或 Acceptance 的替代证据。
- 禁止为构建、测试、鉴定测试、Evidence 或运行归属新增 Hash/指纹、revision pin、run-id、session/execution ID、peer/host pin、source/index/worktree freeze、artifact manifest、日志 Hash 链、`TIME_ORDER` 时间证明及其采集、审计、鉴定工具和专用测试。不得叠加多个身份机制证明同一次运行，也不得为证据工具自身造成的变化增加排除路径或二级验证。验证辅助代码一旦需要独立协议、CLI、fixture、负向测试或审计器，即按身份证明机制处理。
- 发现身份证明机制时，删除机制及其专用协议字段、CLI、构建宏、fixture、测试和工具，再运行目标行为验证；不得通过补测试或补审计链保留它。产品 requirement 明确要求的认证、完整性校验或多会话协议属于目标行为，不适用本条。
- 跨 Skill 生效的规则只在本文件保留一份正文，其他位置按名引用。
- 对已确认需要实施的工作，在同样满足 Acceptance 的方案中，依次优先复用项目已有实现、使用语言或平台原生能力、使用已有依赖，最后才新增最小必要代码或依赖；不为尚未发生的需求扩大当前实现。
- 证据足以支持当前结论后停止搜索、测试和 Review。可选改进仅在有助于用户决策时报告，不纳入当前实现。

**Surgical Changes**

- 只修改需求需要的内容。
- 不清理无关代码。
- 清理由本次改动产生的孤儿。

**Requirements Integrity**

- 用户明确要求必须全部覆盖。
- 实现简单不能成为裁剪需求的理由。
- 任何简化先写入 RTM 并取得批准。

## 执行约束

1. 不探索清楚不实现。
2. 不计划清楚不实现。
3. 不完整覆盖需求不实现。
4. 不测试通过不提交。
5. 不验证成功不声明。
6. 三次失败必须反思。
7. 没有先行测试不变更。
8. 不见场景缺口扫描不进设计。

## BDD

需求设计前扫描：

- Happy Path。
- Sad Path。
- Edge Case。
- 组合路径：两个以上特性的组合、声明与消费的配对、多步状态转换。
- 错误、超时、取消和兼容性。

输出场景草图：前置状态、动作、结果和失败边界。用户显式接受的缺口写入 proposal。

## Plan 调查

Plan 在制定任务前读取实际代码并记录：

- 入口、目标符号、调用者和被调用者。
- 数据流、状态变化、错误和并发边界。
- 现有测试、验证命令和已有验证结果；Explorer 或前序 Iteration 已实际运行且覆盖范围未变化的结果直接引用，只在缺少可沿用的结论时运行变更前验证。
- 当前行为、目标行为和影响范围。

影响行为、接口或错误语义、状态所有权、架构、范围、测试策略或 Acceptance 的问题属于实质问题；局部命名、辅助函数拆分、等价控制流、可直接定位的路径变化和非阻塞 Minor finding 不属于实质问题。Plan 通过 Gate 2 阻塞实质未知项，非实质选择可留给 Act。

## TDD

铁律：先有测试，再有变更（NO CHANGE WITHOUT A PRIOR TEST）。

- 新功能：测试定义期望，观察 RED，再实现 GREEN。
- Bug：测试复现问题，观察 RED，再修复 GREEN。
- 重构：先观察 GREEN，重构后保持 GREEN。

每次变更执行：

1. 定位范围。
2. 建立测试。
3. 验证当前状态。
4. 修改。
5. 验证新状态。
6. Review。

## Gate

- Gate 1：需求、BDD、场景、范围和 change 获批。
- Gate 2：调查、设计、任务分轮、追踪和当前轮验证均达到执行就绪；非实质未知项不阻塞。
- Gate 3：每任务即时 Review，拦住需求偏离和会蔓延的缺陷；表面质量由 Plan Review 终审。
- Gate 4：Task Definition 的验证全部满足，完成声明基于真实运行或沿用未失效结论。
- Gate 5：阻塞即停；三次失败后反思。

Gate BLOCK 必须记录原因。用户显式跳过必须保留原话和风险。

## 任务批次与续跑边界

- 每个 Phase 和可验证 Step 有状态。
- 任务列表只保存当前已授权且可执行的工作；完整状态以 change 产物为准。
- 跳过项标记 `SKIPPED: <reason>`。
- 只有验证通过后才能标记完成。
- 最终报告前检查全部任务状态。

按当前 skill 识别三类边界：

- 授权边界：下一步需要用户批准、选择或接受风险。
- 能力边界：下一步由用户或外部环境执行，或 agent 无法安全执行。
- 停止边界：当前 skill 要求停止、交接、阻塞或终止。

每批任务只覆盖当前位置到最近边界之前的工作。边界和等待事项不作为可执行任务。等待原因、证据要求和恢复条件写入权威产物；没有持久化产物时保留在当前对话。

没有后续任务不表示 change、Iteration、Cycle 或当前阶段已经完成。恢复执行时重新检查最近边界。用户或外部环境提交结果后，只有审核结果为 `PASS`，才能生成下一批任务。

agent 可执行的测试和 Review 不形成边界。验证失败时保留当前任务，不执行下游任务；重试和阻塞遵守当前 skill 的规则。

## Iteration 与 Cycle 线程

- Iteration 是 change Map 中的逻辑工作单元；Cycle 是该 Iteration 内一次 Plan、Act、Review 的完整执行。
- change 目录创建时同步建立并切换到分支 `changes/<change-name>`，change 的全部产物和代码只在分支上演进；基点默认主分支，依赖另一活跃 change 时由用户显式决定。
- 在 change 分支上写入产物的角色，交付时把本次写入提交到该分支；Act 在 Act Response 状态确定后提交本 Cycle 的全部改动。
- Maintainer 在 change 分支上同步状态并提交收尾改动，`git rm -r .agents/changes/<name>` 提交删除后，以 `--no-ff` merge 合回主分支并删除该分支；收尾授权覆盖 merge 动作。change 目录由此退出主分支，全文保留在 merge 提交的第二父中（`git show <merge>^2:.agents/changes/<name>/<file>`）。
- 无法正常收尾的 change，Archivist 分支仍在时先把 change 文档取到主分支，再删除该分支；内容留在 git 历史中，代码不进入主分支，提交由用户完成。
- analysis、Runbook、Issue、M/I 条目，以及 tasks、milestones 和 SNAPSHOT，均为项目级产物，其独立写入发生在主分支；change 分支上只写 change 自身产物与收尾同步。
- 分支操作不使用 rebase、force-push 等历史改写。
- Plan 在 change `tasks.md` 中把全部任务分配到工作量适中、可独立验证和诊断的 Iteration，只展开当前 Iteration 目录和当前 Cycle。
- 每个 change 从 `iterations/000-initial/000-initial.md` 开始；每个后续 Iteration 也从本目录的 `000-initial.md` 开始。
- 每个任务只归属一个 Iteration；首个与后续 Iteration 使用相同的聚合、拆分标准。
- Rework Cycle 使用 `001-rework.md` 等本地编号完成既有 Acceptance，不修改 Iteration Map；Replan Cycle 使用同一目录的后继编号执行修订后的计划。两者都不占用全局 Iteration 编号。
- Plan 只写 Cycle 的 `Plan Context` 和 `Plan Review`。
- Plan Context 包含所属 Iteration、Cycle 类型、Investigation Facts（当前起点、Current-State Evidence、代码与关键路径）、行为变化、任务或 repair item 执行依据（含变更范围）和停止条件；状态在创建时为 `draft`，Gate 2 通过或用户明确跳过且计划获批后才改为 `ready`。
- Plan Context 必须自包含 Act 所需的实现事实和执行依据，不以 Assistant、Explorer、Analysis 或前序 Cycle 的引用代替必要正文；引用可以保留证据来源，但 Act 不得被要求沿引用链回读。
- Task Definition 是 Act 的任务级执行依据；背景和调查证据不得给出与 Task Definition 冲突的重复指令。
- Plan 把 Persisted Evidence 明确设为 `none` 或 `required`；`required` 项映射到 Gate 和通过条件。
- Act 只写当前 Cycle 的 `Act Response`。
- Act 每个 task 或 repair item 完成后执行 Gate 3；完整 diff 终审由 Plan Review 独立承担。
- Act 不制定或复核计划；直接按 ready 的 Plan Context 建立先行测试并实施。
- Act 可处理非实质局部差异并在 Response 记录；实质问题返回 Plan。
- Act 修复当前 Cycle 计划范围内的问题；新设计或范围问题返回 Plan。
- Act Response 记录自检发现、已修复内容和遗留 Minor 问题；没有发现时省略。
- Act Response 记录有证据的 Runbook、Issue 候选；没有则写 `None`。
- 当前 change 范围外的实质缺陷，Plan 在 Plan Review 或计划交付中、Act 在 Act Response 中作为 Issue 候选报告，只报告不登记；Issue 的建立、关闭与重开由 Recorder 按用户指令执行。
- Act Response 状态为 `reported` 或 `blocked`；blocked 经用户解除后继续，完成时改为 `reported`。
- 计划偏差或 `required` Evidence 不再满足白名单要求、必要性不成立或当前采集不到时，Act 写阻塞交接，将 Response 改为 `blocked`，并按需保存 `act-added / BLOCKED` Evidence。
- 用户解决阻塞并要求继续时，Act 追加阻塞恢复，保留原阻塞交接，再恢复当前 Cycle。
- Review 保持 `pending` 且没有后继 Cycle 时，Plan 和 Act 可分别覆盖自己的区域为最新完整状态；得出最终结论或创建后继 Cycle 后，Cycle 冻结。Plan Context 始终不可改写。
- Act 只在用户明确要求、结果无法低成本复现、一次性环境即将消失、Issue/Blocker 需要保留现场，或摘要会丢失决定性结构时创建 `evidence/<iteration>/<cycle>/`。
- Evidence 目录与 Iteration/Cycle 层级一致，随 change 归档，不登记 R。
- Act 不得创建下一 Cycle 或下一 Iteration。
- Plan Review 必须检查代码和证据，不以 Act 自检代替独立检查；独立检查指独立阅读代码与 diff、核对 Act Response 声明与代码一致，不包含重复运行已沿用的验证（公共规则 › 验证）。
- Plan Review 把偏差分类为 Plan 遗漏、Plan 错误、Act 偏离、现状变化或新证据，并区分阻塞 Acceptance 与非阻塞 Minor finding。
- 既有 Acceptance 的有限修复仍受当前执行依据约束时，Plan 保持 Review Result 为 `pending` 并要求 Act 继续当前 Cycle；需要新执行依据时才创建 rework Cycle。
- Review Result 的最终结论为 `accepted | rework-required | replan-required`；Plan 写完 Review 和后继产物后最后更新。`rework-required` 不修改 Map；`replan-required` 调整计划并创建同一 Iteration 的 replan Cycle。
- 连续两个 rework Cycle 未缩小同一 Acceptance gap 时重新检查 Plan、设计和需求假设；同一问题三次失败后不得创建第四次同类 Cycle。
- 当前 Iteration 只有在 Review Result 为 `accepted` 后才能完成并展开 Map 中的下一 Iteration。
- 展开后继 Iteration 时，Starting point 优先引用前一 Iteration 最终 Act Response 的改动、验证结论和 accepted Review，只补查本次需求新涉及的代码。

## 验证

完成声明基于真实运行：写明执行的命令或操作，以及实际观察到的结果；输出长时只保留能判断结果的部分。

单元测试与受影响范围的验证随时进行。收尾验证按改动面分级，由 Plan 写入最后一个 Iteration 的 Iteration Plan：

- 默认档为受影响回归集：本 change 新增或修改的测试、改动所在模块与其他模块共享的单元测试目标，以及经过改动模块真实入口的端到端测试；范围外目标不运行。
- 全量套件、真机端到端等高开销验证只在三类情形下预算：改动触及跨模块公共面，如数据格式、编码或并发与生命周期原语；到达发布或迁移门槛；用户显式要求。
- 中途调整档位时，Plan 在对应 Iteration Plan 记录理由；replan 修订验证方式时重新分级。
- 异常定向审计和用户显式要求复现不受档位限制。现有结果足以判断 Acceptance 后停止。

所有测试串行执行，任一档位不放宽：测试框架提供并行度控制时设为 1，多个测试目标分批执行，批内与批间都顺序进行；串行命令按 › 信息路由 进入 Runbook 并沿用，不为缩短耗时恢复并行。

端到端验证单独成类：输入由系统真实产生（上游产物、磁盘文件、stdin），断言用户实际所见（退出码、输出、磁盘状态）；单元测试自己构造输入、观察单元内部。触发条件涉及两个以上特性、经过至少一层外部接口、或跨越多步状态转换的 scenario，验证必须走真实入口——实际运行命令、实际调用或实际启动；其余行为类 scenario 优先真实入口。Iteration 是否把端到端纳入完成判据，由 Plan 按项目成本决定并写入 Iteration Plan。

一切判定以实际为准：结论来自被测对象真实运行的可观察结果，不来自叙述；不得为判定新增脚本、封装命令、专用参数或判定层，实际输出需要过滤时使用现成通用工具的单步管道。在同样满足判定的方案中依次选择：已有测试命令 > 项目原生能力 > 通用工具单步管道 > 在项目测试框架内新增测试代码；判定逻辑不得放在项目测试框架之外。人工验证仅用于自动命令无法判定的情形：计划写明最短操作步骤和每步直接可观察的结果，所见即判定；结果由执行人以一句话记入验证记录，不要求填表、截图保存或汇总工具；未执行的人工项不得计入完成声明。发现判定层时删除该层、改为直接判定并重新运行验证；产品 requirement 明确要求的自检或校验输出属于目标行为，不适用本句。

上下文和环境默认可信：本会话真实运行过、或产生后覆盖范围未变化的验证结论直接沿用；Gate 按默认结论通过，不逐项记录证据。沿用时在自己的 Review 或 Response 中注明来源和结论，不复制长输出，不创建 Evidence。

出现以下异常时，只针对疑点定向审计，不重跑全量：

- 结论与代码、diff 或其他证据矛盾，或输出可疑。
- 被覆盖的代码在结论产生后发生变化（只读 git 检查）。
- 当前步骤失败或行为偏离执行依据。
- 用户显式要求独立复现。
- 同一问题第三次失败。
- 进入 rework 或 replan 时受影响的范围。

两道检查不可默认：完成声明背后至少有一次真实运行（TDD 的 GREEN 即是）；Plan Review 独立阅读完整 diff，核对 Act 声明与代码一致，不以 Act 自检代替。修改前的先行测试按同一规则沿用既有结论：覆盖未变化时，既有结论就是变更前的合法观察，恢复阻塞和 rework 场景按此沿用。

验证通过一次即为通过；禁止自行重复运行已通过的验证以增强可靠性或信心，禁止重试直至通过。同一验证的重复仅适用于两种情形：计划在通过条件中写明判定方式的不稳定验证（时序、并发或已知不稳定类，如固定重复次数取结果），以及失败后判定是否偶发错误的一次复核；复核通过按通过处理，并在验证记录注明首跑失败。

命令顺序由当前工作流状态和实际结果表达，时间戳只能辅助诊断。Hash、revision、run-id、peer、manifest、时间顺序一致以及分支、merge、commit 状态均不能使 Gate 通过；没有目标状态、输出、错误结果等实际行为证据时，验证结论为失败。

Persisted Evidence 默认省略（`none`，无需论证）。设为 `required` 前四问必须有答案：支持哪个 Acceptance、Act Response 为何不够、为何无法低成本重跑、缺失会阻止哪个决定；任一项无法回答时保持省略。禁止保存完整日志目录、源码副本或完整测试套件输出。

禁止使用“应该、大概、基本完成”替代证据。

change 结构自检覆盖：tasks 状态与实际完成一致，design 与已实现行为一致，Iteration 与 Cycle 文件齐全，`Review Result` 与流程状态一致。

## 三次失败

同一问题连续失败 3 次：

1. 停止当前修复。
2. 记录三次尝试和症状。
3. 检查共享状态、耦合和需求假设。
4. 返回设计或需求阶段。
5. 不开始第四次同类盲试。

## 文件编辑

- 已有文件只做精准修改。
- 新文件才允许整体创建。
- 不覆盖用户无关改动。
- 移动或删除前检查引用。

## 完成前五问

1. 每一步是否有状态？
2. 跳过项是否有原因？
3. Gate 是否逐项通过或阻塞？
4. 完成声明是否有当次运行的证据？
5. 最终报告前是否检查任务状态？
```

平台可以另外提供入口配置，但不得复制并改写这些规则。
