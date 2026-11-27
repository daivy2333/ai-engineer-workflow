# 项目记忆模板

记忆文件使用扁平 markdown 台账。初始化后按项目事实填充，不创建占位条目。

## 目录

- Project Model
- References
- Improvements
- 状态文档

## Project Model

路径：`.agents/memory/project-model.md`

项目规范：用户发布、约束 agent 在本项目工作方式与倾向的规则（如全量测试分批串行执行），不是产品行为描述。新 M 由用户指令建立或修订，agent 只在结果中列候选。速查索引、路径表等检索元数据属 R，不设 M。

分类：architecture、domain、quality、security、compatibility、runtime。

条目字段：分类、范围、不变量、证据、状态。

## References

路径：`.agents/memory/references.md`

只记录检索元数据，不复制目标正文。条目使用 `Rxx`。

类型：analysis、external-doc、dependency、schema、benchmark、runbook、issue、change-archive（归档 change 的检索指针）。

条目字段：类型、路径或 URL、版本或日期、用途、状态。

Change Evidence 位于所属 change 内，随 change 归档，不登记 R。

## Improvements

路径：`.agents/memory/improvements.md`

记录用户主动提供的模块级未来方向，agent 不产生 I 候选。条目使用 `Ixx`。

条目字段：方向、依据、影响、状态。批准实施时纳入 change 或 milestone，并把原条目标记 `promoted`。

## 状态文档

`SNAPSHOT.md` 记录：

- 项目名称、用途和范围。
- 技术栈及版本。
- 主要模块、组件和职责边界。
- 源码、测试、文档等关键目录。
- 支持的平台和交付形态。
- 当前分支和工作区状态。
- 其他权威文档的链接，不复制其摘要。

SNAPSHOT 只描述项目现在是什么。工作状态、操作流程、约束、原因和历史记录由对应文档保存；其他文档的内容清单同样不入 SNAPSHOT，只留链接。

`tasks.md` 记录：

- milestone roadmap，使用 `MSxx`，含成果、稳定结果和依赖。
- 与 change 的同步规则。

tasks 只承载路线和承诺状态：完成叙事只写在对应 `MSxx` 的 Status；进行中、待办和阻塞由 MSxx Status 与活跃 change 表达，不设独立段或文件级汇总段。

Milestone 与 change 数量不绑定。路线规划由 `milestone-planner` 负责，运行状态由 `docs-maintainer` 按用户指令同步。

未批准的想法不进入 tasks。AGENTS.md 不记录项目事实。
