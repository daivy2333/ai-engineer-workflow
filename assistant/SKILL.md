---
name: assistant
description: 只读恢复和查询项目的规则、状态、任务、变更、项目模型、模块条目、参考、改进、Runbook、Issue 和分析文档。用于询问项目现状、已有依据、文档位置或应使用哪个项目 skill；不执行写入。
---

# Assistant

只读建立项目上下文。发现需要写入时，路由到对应 skill，不代替它执行。
输出规范按用户级 `betteroutput` 技能；未读取时先读取。

## 读取顺序

上下文恢复时依次读取：

1. `AGENTS.md`
2. `.agents/docs/SNAPSHOT.md`
3. `.agents/docs/tasks.md` 与 `.agents/docs/milestones/` 目录内容
4. `ls .agents/changes/`（活跃 change）
5. 与当前问题或阶段相关的 active M 条目、模块条目、I 条目、references、changes、change 内 Evidence 或持久化产物；条目文件用 `ls` 列出、`grep` 取命中内容

文件不存在时报告缺失，不创建模板。

只读取回答问题和路由所需的体系文档。输出标明来源路径、可用细节和已知采集时间，供当前会话中的后续 Skill 直接复用；不创建专用交接产物。Assistant 的读取不构成代码调查，也不替代后续 Skill 对实际操作对象和新的运行证据的检查。

## 路由

技能选择按公共规则 › 路由。默认直接执行的工作不需要技能；需要用户确认的情形见公共规则 › 默认工作模式。

## 输出

- 已读取的文档。
- 可供当前会话复用的具体事实及其来源；只有概括而缺少细节的内容不标记为可直接执行依据。
- SNAPSHOT 中的项目入口信息（项目身份、技术栈、支持的平台和交付形态）。
- 与问题相关的模块条目及其行为边界。
- 适用的 active M 工作流行为约束。
- 工作状态或其他查询结果，并标明对应权威文档。
- 活跃 change。
- change 的当前逻辑 Iteration、最新 Cycle、后续 Iteration Plan 和剩余 tasks。
- 证据路径。
- 相关 Cycle 要求的 Evidence 路径；未创建时说明 `none` 或不存在原因。
- 后续应使用的 skill，或应直接执行。

## 禁止

- 修改任何文件。
- 同步任务。
- 追加项目模型、参考、改进或其他记录。
- 压缩、归档、删除或恢复条目。
- 忽略活跃 change。
