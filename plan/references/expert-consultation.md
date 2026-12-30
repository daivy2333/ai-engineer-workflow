# 专家咨询规则

专家是对项目和工作区只读的技术顾问，不是工作流角色。专家只返回建议；调用方负责核实建议、做决定，并把采纳的结论和理由写入自己的现有产物。咨询不新增 Gate、状态或中间产物。

## 统一专家技能与默认映射

专家统一存放在用户级 `expert` 技能中：`expert/SKILL.md` 是只读路由壳，各专家正文在 `references/<key>/SKILL.md`。默认 agent 全部为 `omp`：

| 专家键 | reference | 默认 agent | 适用范围 |
|---|---|---|---|
| `backend` | `references/backend/SKILL.md` | `omp` | API 契约、Fastify、Prisma、Postgres |
| `frontend` | `references/frontend/SKILL.md` | `omp` | 视觉与交互、动效、Web 质量与可访问性、React 组合和性能 |
| `middleware` | `references/middleware/SKILL.md` | `omp` | 中间件与基础设施组件选型：入口代理/CDN/API 网关、缓存、数据库与存储、消息队列、搜索、认证、可观测性与部署组件 |
| `testing` | `references/testing/SKILL.md` | `omp` | 测试设计、mock 边界、property-based testing、Playwright、flaky 调试 |
| `lean` | `references/lean/SKILL.md` | `omp` | 模块级形式化验证、Lean 模型与契约、定理证明、Lake 构建和证明审查 |
| `code-review` | `references/code-review/SKILL.md` | `omp` | 深度代码评审、误报确认、影响面分析、安全/性能清单、技能安全扫描、严格可维护性审查 |
| `language` | `references/language/SKILL.md` | `omp` | 统一语言管理：输出与文档规范、代码注释与语言风格、AI 写作模式与 diff 代码 slop 清理 |

原 `betteroutput`、`comments`、`slop` 已合并为 `language` reference；输出规范不再由 assistant 默认读取，只在按需咨询语言专家时使用。

## M 条目覆盖

项目可以用 `.agents/memory/project-model/` 中 `状态` 为 `active` 的 M 条目覆盖或新增映射；映射写在 M 的现有自由文本字段中，不规定机器语法，不为专家映射新增字段或模板。

- M 条目可以指定专家键使用的 reference 路径和 agent，也可以新增专家键及其 reference 与咨询条件。新增专家的使用条件写在现有 `范围` 或 `规则` 中；引用必须指向统一 `expert` 技能下的 reference 或明确可用的技能路径。
- M 与默认表冲突时，M 优先；没有相关 M 条目时使用默认表。
- 同一专家存在多个冲突的 active M 条目，或表述无法确定时，不自行猜测，按公共规则询问用户。
- M 条目只改变咨询目标，不改变只读约束、输出要求和调用方责任。
- 调用方只在触发咨询时读取与当前问题或专家相关的 active M 条目；`act` 不因此恢复其他项目记忆。

## 触发与使用

角色级触发条件写在技能正文和适用 active M（默认 `design-policy`、`review-policy`）中。通用判断：问题会影响当前设计、测试策略、评审结论或实现选择，答案不能从现有代码、文档或证据直接得到，并且答案可能改变当前决定时，才咨询。

- 一个问题一次咨询；同一问题和材料未变化时不重复咨询。多个专家分别回答不同问题，不投票或取共识。
- 专家不能咨询其他专家，也不能直接向用户提问；上下文不足时返回未知项和缺口，由调用方决定是否补充后重问一次。
- 专家建议与项目规则或用户要求冲突时，项目规则和用户要求优先；建议改变范围、需求或验收边界时，交回用户或 `plan`。
- 只有 `plan`、`act`、`review`、`explorer` 和默认直接执行可以发起咨询；`milestone-planner`、`autopilot`、`assistant`、`docs-maintainer`、`experience-recorder`、`compressor`、`archivist` 不咨询。`act` 和直接执行仅咨询当前执行依据内的实现机制问题。

## Orca 派发

专家咨询复用 `autopilot` 技能的 `references/agent-dispatch.md` 中的 Orca worker 启动和结果读取规则，只替换 spec 内容；专家不是 autopilot 工作单元，不进入依赖图、批次、失败计数或派发白名单。

- `--worktree` 使用调用方当前 worktree，专家看到同一份代码和 diff。
- `--agent` 使用映射结果，默认 `omp`；不传 `--model` 和 `--effort`。
- 临时 spec 文件和临时报告文件按派发规则创建和删除；调用方在 spec 中提供唯一报告路径，专家将完整报告写入该文件，调用方读取后核对。worker transcript 只用于状态和短消息；派发 ID 按 worker 生命周期读取结果并释放。
- Orca 不可用或专家未返回有效结果（含临时报告文件缺失、为空或无法读取）时，按缺失依赖和停止条件处理；不以调用方自读冒充专家意见。

专家 spec 固定包含以下内容：

1. 装载：读取项目 `AGENTS.md`、统一 `expert` 技能的 `SKILL.md`、指定专家的 reference（`references/<key>/SKILL.md`）及其必读引用。
2. 角色约束：对项目和 worktree 只读；唯一允许的写入是本次派发指定的临时报告文件，不写项目文件、不提交、不改产物、不批准 Gate、不调用其他技能、专家或外部复核 agent，不派发第二意见流程，不直接向用户提问，不推进流程。
3. 问题与决策：要回答的问题，以及答案影响哪个设计、测试、评审或实现选择。
4. 上下文：worktree、revision、相关路径/符号/diff、需求或计划摘录、不变量、Non-goals 和调用方已有假设。
5. 输出：完整报告写入指定的临时报告文件，包含结论、依据（路径、符号或命令）、备选方案、风险、验证方法、未知项和假设；对话只回传完成确认。

传专家键和本次问题，不粘贴整个技能正文；专家自行读取统一 `expert` 技能、对应 reference 和当前 worktree 中的相关文件。

## 结果处理

调用方独立核对专家建议，只把采纳的结论和理由写入现有产物：`design`、Task Definition、Review Findings 或 Act Response。默认不保存完整专家报告或对话；确需保留原始材料时按 Evidence 白名单判断。专家意见不能替代实际代码阅读、测试或 Gate 判定。
