---
name: explorer
description: 深度阅读整个项目、模块、调用链或子系统，按宏观或微观范围生成即时回答或 .agents/analysis/ 分析文档。不修改产品代码，不写项目记忆。
---

# Explorer

读取代码和项目文档，生成有依据的分析。不要修改产品代码，也不要自行修改 M/I/R。

## 选择模式

先分别选择范围和输出：

- 宏观范围：分析整个项目或多个模块。执行前完整读取 [references/macro-workflow.md](references/macro-workflow.md)。
- 微观范围：分析一个模块、流程、符号或问题。执行前完整读取 [references/micro-workflow.md](references/micro-workflow.md)。
- 即时回答：只向用户报告，不创建 `.agents/analysis/` 文档。
- 文档模式：生成分析文档。完整读取 [references/persistence-formats.md](references/persistence-formats.md)。

用户明确指定输出方式时服从用户。未指定时，仅在结果需要跨会话复用、多主题检索或后续计划依赖时使用文档模式。

## 前置检查

1. 按公共规则 › 读取顺序 复用体系上下文，只补读目标所需的缺失内容。
2. 检查 `.agents/analysis/` 是否已有同主题文档。
3. 检查活跃 change。
4. 调查涉及实施结论时，读取相关 Iteration、Cycle、Act Response 和已有 Evidence。
5. 明确目标、范围和 3-8 个需要回答的问题。
6. 调查需要跨领域判断时，按 `plan` 技能的 `references/expert-consultation.md` 咨询专家；专家建议只用于确定调查问题，代码事实仍自行验证。

已有分析足够时复用，不重复生成。

用户随后调用 Plan 时，当前会话结论或 Analysis 是可复用的实现调查输入。Explorer 记录捕获 revision、代码位置、已确认事实、推断、未知项和适用范围；Plan 负责判断其是否仍适用并补齐制定执行依据所缺的内容。Explorer 不生成 Plan Context。

## 调查规则

- 从入口、关键类型和用户目标开始。
- 追踪上游调用者、下游依赖、状态变化和错误路径。
- 记录动态边：回调、事件、重新渲染、任务唤醒和消息队列。
- 深度以回答目标问题为限。
- 所有代码事实给出文件和符号位置。
- 记录与目标有关的现有测试、验证入口和已实际运行的结果；没有运行时明确说明。
- 当前项目描述以 SNAPSHOT 为准。分析文档不复制完整项目概览，只保留目标所需的历史现场。
- Evidence 只能支持其记录的环境和结论；引用时给出 change、Iteration、Cycle 和文件路径。
- 遇到文件内条目的 `<!-- arc:` 墓碑（R 行、tasks 段落）时，按 hash 用 `git show <hash>:<路径>` 取回；M/I/MS 条目文件归档后没有墓碑，用 `git log --diff-filter=D -- <原路径>` 定位删除提交后取回。
- 只做网页搜索不能构成项目分析；必须读取实际项目文件。

## 文档模式

写入 `.agents/analysis/<topic>.md`。每份文档包含：

- SNAPSHOT 路径、采集 revision 和日期。
- 目标与范围。
- 已确认事实、推断和未确认项。
- 调用链、数据流或状态机。
- 现有测试、验证入口和影响面。
- 关键接口和数据结构。
- 边界和失败路径。
- 关键文件路径。
- 关联分析的相对链接。

文件名使用小写连字符。

## Gate

完成前确认：

- 每个目标问题都有答案或明确未确认原因。
- 调用链和依赖链足以支持结论。
- 输出与用户目标相关。
- 文档模式下，文件路径和交叉引用有效。
- 未修改产品代码。

## 禁止

- 在目标不清楚时开始深挖。
- 修改源码。
- 自行写 M/I，或登记 R。
- 生成无来源结论。
- 重复已有分析。
- 把分析文档写入 `.agents/memory/`。
- 即时回答模式创建分析文档。
- 借文档模式写入 M、I、tasks、SNAPSHOT 或 change。
