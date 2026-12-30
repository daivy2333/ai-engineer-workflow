---
name: compressor
description: 原地压缩活跃文档，在不移动、不归档、不删除有效信息、不改变规则或状态的前提下减少重复表达。用于精简 SNAPSHOT、tasks、模块条目、M/I 条目、references 和 analysis；不处理 AGENTS、Runbook、Issue 或 change Evidence。
---

# Compressor

只改变表达密度，不改变信息、状态、编号或生命周期。

## 边界

- `assistant`：只读查询。
- `docs-maintainer`：日常状态、项目记忆和 references 写入。
- `explorer`：生成分析文档。
- `experience-recorder`：生成和更新 Runbook、Issue。
- `compressor`：原地压缩表达。
- `archivist`：归档、删除和墓碑。

## Phase 1：SCAN

1. 读取用户指定文档；未指定时检查常见目标是否存在。
2. 查找重复背景、同义句、过细过程和无事实过渡。
3. 标记风险：
   - LOW：删除重复修饰。
   - MEDIUM：压缩过程但保留结论和约束。
   - HIGH：可能改变规则、工作流行为约束、模块行为边界、决策或任务意图。

HIGH 风险项必须获得用户确认。

## Phase 2：PLAN

对每个候选说明：

- 文件与条目。
- 压缩方式。
- 必须保留的信息。
- 风险级别。

## Phase 3：COMPRESS

使用精准替换。条目文件的字段行是 `grep` 的检索关键词，压缩时字段名不改。优先结构：

- 工作流行为约束：范围 / 规则 / 依据 / 状态；可选 `## 模板` 节。
- 模块条目：状态 / 路径 / 职责 / 行为 / 边界 / 关联。
- 改进：方向 / 依据 / 影响 / 状态。
- Milestone：Status / Outcome / Scope / Stable result / Non-goals。
- 参考：类型 / 位置 / 日期或版本 / 用途 / 状态。

必须保留：

- `Mxx/Rxx/Ixx/MSxx/MODxx`。
- 路径、命令、版本、日期和阈值。
- 模块条目的路径、职责、行为边界和关联。
- 失败症状和根因。
- 约束、例外和风险。
- 未解决问题。
- M 条目 `## 模板` 节及其模板正文、标题、占位符和结构。

Change Evidence 只保存无法由 Act Response 充分表达的决定性产物，不属于活跃文档压缩范围。不要压缩、改写或删除 `evidence/` 中的文件。

Runbook 和 Issue 保存已验证操作与缺陷记录，由 `experience-recorder` 精准更新。不要压缩或改写其正文。

## Phase 4：VERIFY

1. `git diff --check`
2. 检查编号和字段行仍可 `grep`。
3. 审查 diff，确认状态和意图未变；SNAPSHOT 保留固定三节，模块条目字段和行为边界未变。

## 禁止

- 删除完整条目。
- 移动内容到 archive。
- 合并不同编号的独立条目。
- 改变任务状态、工作流行为约束、模块行为边界、任务意图或规则含义。
- 删除 milestone 条目的稳定结果。
- 删除或改写 SNAPSHOT 的固定三节、模块条目的字段、路径或行为边界。
- 压缩或改写 `AGENTS.md`。
- 删除未解决问题。
- 压缩或改写 change 内 Evidence。
- 压缩或改写 Runbook、Issue。
- 压缩或改写 M 条目的 `## 模板` 节。
