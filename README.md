# AI Engineer Workflow Skills

一组可复用的 `SKILL.md`，分两类。项目工作流技能覆盖里程碑规划，变更的计划与实施，以及项目文档和工程经验的记录与归档。专项技能提供技术评审与质量/安全审查，可以单独调用，在流程内也有固定的运行点；界面设计流程并入 `plan`。

## 支持范围

技能正文使用 Agent Skills 的共同结构：

```text
<skill-name>/
├── SKILL.md
├── references/   # 可选，按需读取
├── scripts/      # 可选，确定性辅助工具
└── agents/       # 可选，平台 UI 元数据
```

每个 `SKILL.md` 的 frontmatter 只使用 `name` 和 `description`。这是 Claude Code、OpenCode 和 Codex 都能识别的公共字段。

三端差异只在技能发现目录。项目规则入口统一为 `AGENTS.md`，公共规则只保存这一份，不生成平台专属规则副本：

| 平台 | 用户技能目录 |
|---|---|
| Claude Code | `~/.claude/skills/` |
| Codex | `~/.agents/skills/` |
| OpenCode | `~/.config/opencode/skills/`，或复用上述任一目录 |

技能组是用户级资产，项目仓库只承载 `.agents/` 下的数据：`docs/`（SNAPSHOT、milestones、modules）、`memory/`（项目记忆）、`changes/`（变更，含 change 内 Evidence）、`analysis/`、`runbooks/`、`issues/`。初始化不向项目写入技能或模板副本；能运行体系技能即证明技能组已装载。

目标项目以 `AGENTS.md` 保存公共规则，首次初始化同时生成固定 topic 的默认 M 规范。change 的创建、验证和归档用目录与 git 操作完成；专家咨询、autopilot agent 派发和常驻流程监察共用 Orca 派发后端，默认可用。

参考：

- [Claude Code Skills](https://code.claude.com/docs/en/skills)
- [OpenCode Agent Skills](https://opencode.ai/docs/skills/)
- [Codex Skills](https://learn.chatgpt.com/docs/customization/overview#skills)

## 技能

### 项目工作流

| Skill | 职责 |
|---|---|
| `init` | 初始化规则、状态文档、模块条目目录、项目记忆结构和首次默认 M 规范；重新触发时按最新模板刷新 AGENTS.md |
| `assistant` | 只读查询规则、状态、项目记忆、模块条目和 active changes |
| `milestone-planner` | 规划工作量适中、可独立验证和排障的里程碑路线 |
| `plan` | 需求与方案选择、实现调查、设计、逻辑 Iteration 规划、Cycle 创建和实施反馈 Review；具体方法读取适用 active M |
| `act` | 执行当前 Cycle、Review、验证和反馈；测试与验证方法读取适用 active M |
| `experience-recorder` | 把已验证实施或运行经验记录为 Runbook、Issue（缺陷记录） |
| `docs-maintainer` | 维护状态、模块条目、M/I 条目、外部指针、change 结果同步和正常收尾 |
| `explorer` | 宏观或微观探索，输出即时回答或分析文档 |
| `compressor` | 活跃文档原地压缩，不改变状态 |
| `archivist` | 生命周期判断、无法正常收尾的 change 清理、归档和删除 |
| `autopilot` | 接收 goal 指令，读产物状态并派发白名单子代理或 agent worker 自动推进工作流；以常驻流程监察审查 change 调度和高成本操作 |

### 专项技能

| Skill | 职责 |
|---|---|
| `review` | 技术代码评审与质量/安全审查：对照需求和计划检查代码与 diff，判断技术正确性与质量/安全，输出阻断项与依据；只读，不承担流程与 M 合规检查 |

act 每个任务后按适用 active M（默认 review-policy）的任务级检查表自检。plan 评审实现结果时使用 `review-policy` 的完整评审；设计用户可见界面时按适用 active M（默认 design-policy）的界面设计方法执行，视觉和交互细节咨询 frontend 专家。流程与 M 规范合规由 autopilot 的流程监察角色检查，非 autopilot 流程由执行角色 Gate 自检和用户审计负责。

专家统一存放在用户级技能目录的 `expert` 技能中：`SKILL.md` 是只读路由壳，具体专家位于 `references/<key>/`：`backend`、`frontend`、`middleware`、`testing`、`lean`、`code-review`、`language`。由需要领域判断的角色按 `plan` 技能的 `references/expert-consultation.md` 只读咨询；默认 agent 为 `pi`。`middleware` 负责跨前端/后端场景的中间件与基础设施组件选型。`language` 合并原 betteroutput、comments、slop；输出与注释规范核心由默认 M `output-policy` 承载，详细规则、句式和示例通过语言专家按需咨询。项目 active M 条目可用自由文本覆盖或新增映射，不要求固定语法。

职责规则：

```text
assistant 只读
explorer 只写 analysis
milestone-planner 只规划 MSxx 路线
experience-recorder 只写 Runbook 和 Issue
maintainer 写状态、模块条目、项目记忆、references
compressor 只改表达密度
archivist 只处理生命周期
plan/act 维护当前 change
autopilot 只读状态并派发子代理或 agent worker，goal 指令即范围内阶段推进授权
流程监察（autopilot 派生）只读审查调度计划与流程/M 规范（含重复验证与重复复核），不写项目产物、不评技术设计
review 只读技术审查，不承担流程及 M 合规
统一 expert 技能只读咨询，不写产物、不推进流程
默认直接执行；用户指定或命中适用 active M（默认 confirmation-policy）的需确认情形才进入 plan-act
init 首次生成固定 topic 默认 M 规范（可按条目附带可选 `## 模板` 节），生成后与用户 M 同等，不覆盖、不补建已关闭或删除条目
历史 change/design 只作历史记录和解释，不作为新计划约束
实质缺陷登记后按最小成本修复：需 change 时同域并入活跃 change、异域入 fix-batch change
```

开发流程：

```text
milestone-planner
  → 读取项目目标、状态和已有分析
  → 建立阶段成果、依赖、稳定结果和故障边界
  → 聚合过细阶段，拆分过重阶段
  → 用户批准后写入 milestones 的 MSxx
  → 终止，不创建 change

plan
  → 复用 Explorer 已完成的代码调查，只补查缺失或失效事实；历史 change/design 只作历史记录，不作为新计划约束
  → 创建 change，同步建立并切换到 changes/<change-name> 分支
  → Gate 1：需求与范围批准
  → 调查实际代码、调用链、状态、测试和影响面
  → 定义行为变化、完整任务和 Iteration Plan
  → 按稳定结果、验证与诊断边界平衡每个逻辑 Iteration
  → 只写入当前 Cycle，Plan Context 先设为 draft，并声明 Persisted Evidence：none|required
  → Gate 2：Execution Readiness
  → Gate 通过或用户明确跳过且计划获批后，将 Plan Context 改为 ready
  → change 获批与置 ready 后分别把产物提交到 change 分支
  → 终止，等待用户审计
act
  → 直接消费 Plan Context，不重新建立计划
  → 每任务按 Task Definition 与适用 active M（默认 verification-policy）执行验证
  → Gate 3：每任务即时 Review（需求符合 + 会蔓延的缺陷）
  → Gate 4：Task Definition 验证全部满足
  → Gate 5：阻塞与三次失败反思
  → 计划偏差时写 blocked Response 和阻塞交接
  → 用户解决阻塞后记录阻塞恢复并继续当前 Cycle
  → 按需保存 act-added / BLOCKED Evidence
  → 修复计划内发现并重跑受影响 Gate
  → 按 Plan 要求或实际需要保存 change 内 Evidence
  → 填写 Act Response
  → 状态确定后在 change 分支提交本 Cycle 改动
  → 终止，等待用户审计
experience-recorder
  → 由用户单独请求，或在 Act 前预先授权串联
  → 读取 Act Response、Plan Review、Explorer 报告、Evidence 或外部运行证据
  → 创建、更新或恢复 Runbook、Issue
  → 终止，不修改 change 或项目记忆
plan
  → 检查实际代码、blocked/reported Response 和证据
  → 分类 Plan 遗漏、Plan 错误、Act 偏离、现状变化或新证据
  → 当前执行依据足以约束有限修复：覆盖 Review 并让 Act 继续当前 Cycle
  → accepted：完成当前逻辑 Iteration，按 Map 展开下一 Iteration
  → rework-required：需要新执行依据时，在同一 Iteration 目录创建 rework Cycle，不修改 Map
  → replan-required：更新 change 和 Iteration Plan，在同一 Iteration 创建 replan Cycle
autopilot
  → 解析 goal 与工作单元，涉及 change 或预计高成本操作时启动一个常驻流程监察 worker（Orca --keep-open，默认 agent codex）
  → 向监察提交每个 change 的初步调度计划（临时文件 + Orca 通知），按意见调整
  → 高成本操作（全量验证、change 收尾合并、重大或越界调度）派发前取得监察同意
  → 其余按状态路由派发；goal 完成或终止时释放监察并删除临时文件
  → 全量验证严格限额：默认受影响测试；单 change 最多一次，autopilot 单次 goal 全局最多一次，第二次须用户明确批准
docs-maintainer
  → 仅按用户指令同步或收尾
  → 收尾在 change 分支提交后，以 merge 合回主分支、删除分支，change 目录随 merge 退出主分支
```

技能完成不构成下一阶段授权。Plan 和 Act 交付后停止，只提示下一项能力。Explorer 和 Experience Recorder 交付后终止，不调用其他技能。

Assistant 只恢复项目体系文档上下文。当前会话已读取且未变化的信息由后续 Skill 复用；Explorer 调查实际代码，Plan 消化探索结论并补齐缺口，Act 只依据自包含 Plan Context、目标代码和测试实施，不沿引用链重建上游调查。发现的问题以最小成本直接修复，不设不阻塞接受的遗留级别；纯风格偏好和等价实现不列为问题。只有会改变行为、接口或错误语义、状态所有权、架构、范围、测试策略或 Acceptance 的问题才需要改变计划或新执行依据。

### 文档模型

| 类型 | 职责 | 编号或路径 |
|---|---|---|
| SNAPSHOT | 项目身份、技术栈及版本、支持的平台和交付形态等入口信息 | `.agents/docs/SNAPSHOT.md` |
| Project Model | 当前有效的工作流行为约束（含 init 首次生成的固定 topic 默认规范及可选 `## 模板` 节），一条目一文件 | `.agents/memory/project-model/Mxx-<topic>.md` |
| References | 只保存目录树之外的外部指针 | `.agents/memory/references.md` |
| Improvements | 用户提供的未来工作方向，一条目一文件 | `.agents/memory/improvements/Ixx-<topic>.md` |
| Milestones | 项目路线、稳定结果和阶段边界，一条目一文件 | `.agents/docs/milestones/MSxx-<topic>.md` |
| Modules | 模块职责与行为边界，一条目一模块 | `.agents/docs/modules/MODxx-<topic>.md` |
| Analysis | 调查、实验和评估正文 | `.agents/analysis/` |
| Runbooks | 已验证、可重复或高风险的操作 | `.agents/runbooks/` |
| Issues | 缺陷记录：发现、事件、处置与关闭 | `.agents/issues/` |
| Evidence | 按需保存某次 Cycle 无法充分摘要的决定性产物 | `.agents/changes/<change>/evidence/` |

条目文件标题后紧跟固定字段行，目录内容用 `ls` 列出，按主题和状态用 `grep`；归档即删除文件，git 历史保全全文。references 只保存目录树之外的外部指针，项目内产物不登记 R。

M 条目无来源区分：init 首次初始化生成固定 topic 后缀 `verification-policy`、`stop-policy`、`confirmation-policy`、`defect-policy`、`execution-policy`、`requirements-policy`、`design-policy`、`review-policy`、`output-policy`；需要骨架的规范可在条目内附带可选 `## 模板` 节。用户可修改、标为 `disabled` 或删除，技能只读取 active 条目，缺失或 disabled 不设隐藏默认回退（核心角色保留最小职责），后续 init 不补建。

Evidence 属于 change，不登记 R。普通验证结果写在 Act Response，保留能判断结果的部分。只有用户要求、结果无法重新采集（含一次性环境）或摘要会丢失决定性结构（含 Issue/Blocker 现场）才允许持久化；禁止完整日志目录、源码副本和完整测试输出。Evidence 随 change 归档，不创建空占位目录。

## 安装

技能装载到用户级目录，目标项目仓库不保存技能副本。在技能源目录执行：

```bash
cd ai-engineer-workflow
mkdir -p ~/.claude/skills ~/.agents/skills
for dir in */; do
  name="${dir%/}"
  ln -s "$PWD/$name" "$HOME/.claude/skills/$name"   # Claude Code
  ln -s "$PWD/$name" "$HOME/.agents/skills/$name"   # Codex；OpenCode 复用以上任一目录
done
```

OpenCode 官方要求技能名在所有发现目录中保持唯一。同一台机器同时向 `~/.claude/skills` 和 `~/.agents/skills` 装载时，OpenCode 可能发现两个同名入口；在 OpenCode 环境中只保留一个可发现入口。技能内容仍来自同一源目录。

## 设计约束

- 更新技能时优先精准修改现有规则和字段。现有结构能够表达目标时，不新增目录、文档、模板、协议、状态、Gate、状态迁移、授权例外或中间产物。
- 新结构必须解决现有文档无法表达的具体问题，并说明新增内容的职责、读取时机和验证收益；不能证明必要性时保持原结构。
- 非必要不增加流程。新增规则、Gate、状态、迁移或授权例外前，先说明删除它会导致哪个具体错误行为、它改变哪个决策；说明不了就不加。跨 Skill 生效的规则只在权威位置保留一份正文，其余位置按名引用。
- 体系更新无需兼容旧体系，按当前目标直接更新。
- 在职责边界清晰、功能正确的前提下，以最少必要的上下文、指令和流程表达目标。更新技能体系时优先合并、替换或删除重复内容，不叠加等价指令、Gate 或中间产物。
- 更新体系前按四类问题审计，任一无法回答不合并：职责——被改规则的触发情形是否仍有适用规则，被移除职责是否有承接者；文件——留存文件是否仍有不可替代职能和读取者；权责——规则正文是否只有一个权威位置且指针可检索；能力——被削弱的检查是否有其他角色检查点作为后备，语义变化是否与去重分离并声明损失。
- 体系更新按可独立回滚的批次提交；发现执行退化时，优先把检查点指针恢复为局部规则，不整体回退。
- change 的创建、验证和归档用目录与 git 操作完成，结构检查由技能内自检项执行；专家咨询、autopilot agent 派发和常驻流程监察共用 Orca 派发后端，默认可用；autopilot 实施类单元与流程监察使用 `codex`，`plan`（含 Review）与 milestone-planner 使用 `antigravity`，explorer、未列出情况的默认派发与专家咨询默认使用 `pi`，docs-maintainer 与 experience-recorder 使用 `minimax-code`，不传模型和 effort。
- 专家统一存放在用户级 `expert` 技能路由壳中，按专家键读取 `references/<key>/`；`language` 合并原 betteroutput、comments、slop；输出与注释规范核心由默认 M `output-policy` 承载，详细规则与示例在 `language` reference 按需咨询。专家是只读顾问，不进入 autopilot 派发白名单，不新增 Gate、状态或中间产物；默认映射和咨询规则在 `plan` 技能的 `references/expert-consultation.md`，项目 active M 条目可用现有自由文本字段覆盖或新增映射。
- 分支与合并、身份证明机制的规则正文在 `init/references/agents-template.md`；工作流规范（验证、停止、确认、缺陷、执行范围与方案、需求与方案选择、设计与界面设计、评审、输出与注释）正文及可选 `## 模板` 节在默认 M 规范，`init` 首次初始化按 `init/references/default-m-policies.md` 生成；本文件不重复正文。
- `AGENTS.md` 只保存角色职责、路由、产物权威、状态与授权语义和不可削弱的底线，不记录项目现状；由 `init` 按最新模板生成或刷新，其他流程不写。
- 历史 change 的 proposal、design、tasks、Cycle、Review 只作历史记录和解释，不作为新计划的输入约束、前提或执行依据；活跃 change 内的 design 仍是当前执行依据。
- SNAPSHOT 只记录项目身份、技术栈及版本、支持的平台和交付形态；模块职责与行为边界写模块条目；工作流行为约束写 M；工作状态写入 milestone 条目与活跃 change。
- `init` 不分析项目或规划路线；首次初始化按固定 topic 生成默认 M 规范（含默认 `## 模板` 节），再次触发时用最新模板整体刷新 `AGENTS.md`，已有 SNAPSHOT、M/I 和模块条目保留，不覆盖、不补建用户 `disabled` 或删除的 M 条目。
- 模块条目一条目一模块，只写当前职责、路径与行为边界，不写实现细节、需求场景、测试结果或历史；实现细节留在代码、README、design 或 analysis。
- 所有 M 条目同等，无默认/用户来源区分；M 承载工作流、需求、设计、验证与评审等可调规范，不写模块行为描述、接口 schema、产品需求、选择历史或项目事实；需要骨架的规范随 M 条目附带可选 `## 模板` 节；技能只读取 active 条目，`disabled` 或缺失视为未设置，核心角色保留最小职责，不设隐藏方法回退。
- 可复用的构建、测试和其他命令行操作流程写入 Runbook。
- 项目 Lean 代码与 Lake 配置统一放在仓库根目录 `formal/`；模块、目标、契约、假设和实现对齐的索引写 `formal/README.md`，不新增 `.agents` 文档类型；Lean 验证遵守现有测试的受影响集、并行度和全量验证锁规则。
- 全量验证严格限额：默认受影响回归集；全量仅在三类高成本情形预算，单 change 最多一次，autopilot 单次 goal 全局最多一次，第二次须用户明确批准；autopilot 高成本操作派发前须流程监察同意。全量验证的仓库级串行锁是运行时资源，不进入产物、Evidence 或提交；预算、上限和锁规则正文在默认 M `verification-policy`，流程细则在 `act/references/verification.md`。
- `review` 只做需求、代码、测试、质量、安全和易用性等技术评审；流程与 M 规范合规由 autopilot 的流程监察负责，非 autopilot 流程由执行角色 Gate 自检和用户审计负责，不新增持久化产物、状态或 Gate。
- 里程碑条目写入 `.agents/docs/milestones/`，一条目一文件，使用 `MSxx`，不与 change 数量绑定。
- change 的 `tasks.md` 预先规划全部逻辑 Iteration，Map 不记录执行尝试次数。
- 每个逻辑 Iteration 使用 `iterations/<III-title>/` 目录；首次执行写入 `000-initial.md`，后继执行写入同目录的 rework 或 replan Cycle。
- 有限修复沿用当前执行依据和 Cycle；需要新执行依据时使用 `rework-required`，且不修改 Iteration Map；`replan-required` 调整目标、范围、依赖、验证方式或验收边界。
- change 的按需证据写入 `evidence/<III-title>/<CCC-title>/`，与 Iteration/Cycle 层级对齐。
- `SKILL.md` 只保留自身流程和不可违反的差异。
- 核心流程的阈值表、模板和协议放入技能 `references/`，按需读取；可调规范的模板随 M 条目附带，不另建模板副本。
- 平台专属 frontmatter 不写入通用技能。
- 核心流程用能力语义描述，不写平台工具名；Orca 派发命令只放在 `autopilot` 技能的 `references/agent-dispatch.md`，作为专家咨询、agent 派发和常驻流程监察的共同后端；监察通过临时计划/报告文件与调度者交流，经 Orca 通知，不写项目产物。
- 核心流程只保留角色职责、流程、状态与 Gate；测试与验证、设计、评审等可调规范放在默认 M，不写进核心技能正文；模板只承载伸缩型文档骨架，不替换协议字段。
- 技能正文用能力语义描述流程，不写平台工具名：
  - 任务追踪
  - 用户决策
  - 文件读取
  - 精准编辑
  - 命令执行
  - 并行委托
  - 变更文件操作：用目录与 git 操作完成
- Git 署名偏好默认由 M `execution-policy` 承载；禁止 rebase、force-push 等历史改写正文在 AGENTS 任务与文件。

## License

MIT

## 备忘录

- agenteam
- 把模型映射统一到一个地方，而不是分散的