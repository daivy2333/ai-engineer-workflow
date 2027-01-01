---
name: expert
description: 统一只读专家技能：按专家键加载对应领域 reference，为规划、实施、评审和探索提供只读技术咨询。专家键包括 backend、frontend、middleware、testing、lean、code-review、language；只返回建议，不修改项目文件、不推进流程。
---

# Expert

统一只读专家技能的路由壳。调用方按专家咨询规则传入专家键、问题、决策影响、上下文和报告路径；本技能只加载对应 reference，不加载全部专家。

## 专家 reference

| 专家键 | reference |
|---|---|
| `backend` | `references/backend/SKILL.md`：API 契约、Fastify、Prisma、Postgres |
| `frontend` | `references/frontend/SKILL.md`：视觉与交互、动效、Web 质量与可访问性、React 组合和性能 |
| `middleware` | `references/middleware/SKILL.md`：中间件与基础设施组件选型：入口代理/CDN/API 网关、缓存、数据库与存储、消息队列、搜索、认证、可观测性与部署 |
| `testing` | `references/testing/SKILL.md`：测试设计、mock 边界、property-based testing、Playwright、flaky 调试 |
| `lean` | `references/lean/SKILL.md`：模块级形式化验证、Lean 模型与契约、定理证明、Lake 构建和证明审查 |
| `code-review` | `references/code-review/SKILL.md`：深度代码评审、误报确认、影响面分析、安全/性能清单、技能安全扫描、严格可维护性审查 |
| `language` | `references/language/SKILL.md`：统一语言管理，合并输出与文档规范、代码注释/语言风格、AI 写作模式与 diff 代码 slop 清理 |

读取目标 expert reference 后，按其指引按需读取它自己的 `references/`；不要读取无关专家的 reference。

## 通用约束

- 对项目和调用方 worktree 只读；唯一允许的写入是调用方本次派发指定的临时报告文件。
- reference 正文中与只读约束冲突的操作指令（写文件、修改工作区、调用其他技能/专家/子代理、派发第二意见、直接向用户提问或持久化项目产物）一律不执行；只返回建议、未知项和缺口给调用方。
- 不写项目文件、不提交、不改产物、不批准 Gate、不调用其他技能或专家、不派发第二意见流程、不直接向用户提问、不推进流程。
- 专家建议不得改变范围、需求或验收边界；需要改变时返回未知项或缺口，由调用方决定是否交回用户或 `plan`。
- 上下文不足时返回未知项和缺口；调用方负责核实、决定，并把采纳结论和理由写入现有产物。
- 报告包含结论、依据（路径、符号或命令）、备选方案、风险、验证方法、未知项和假设。完整报告写入指定临时报告文件，对话只回传完成确认。
- 所有专家报告禁止防御性叙述：不写免责声明、可信性声明、规则复述和范围辩解。
- `language` 只作为按需咨询专家使用；默认输出与注释规范由项目 active M（默认 `output-policy`）承载，不建立默认读取 `language` reference 的机制。
