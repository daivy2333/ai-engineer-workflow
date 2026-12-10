# Milestone 条目格式

每个 milestone 一个文件，位于 `.agents/docs/milestones/MSxx-<topic>.md`。`tasks.md` 只保留路线叙述、依赖关系图、平衡与拆分审计和同步规则。

```markdown
# MSxx <阶段成果>

- Status: planned | ready | active | completed | superseded
- Outcome: <完成后项目具备的结果>
- Rationale: <为何形成独立阶段>
- Dependencies: <硬前置 MSxx 或 None；建议执行序写在路线叙述，不入此字段>
- Scope: <包含的能力范围与工作类别>
- Non-goals: <推迟到其他阶段的内容>
- Stable result: <后续工作可依赖的状态>
- Exit criteria: <完成后可逐条验证的条件>
- Related changes: <已有 change 或 None>
- Consumes: <本阶段消耗的 ISSxx / Ixx 或 None>
- Split signals: <执行中触发拆分或并回的信号>
- Superseded by: <替代它的 MSxx；无则省略本行>
```

条目只使用上述字段，不新增模板之外的字段或小节（公共规则 › 信息路由）。

## 状态

- `planned`：路线已接受，前置条件尚未满足。
- `ready`：依赖已满足，可以选择后续工作。
- `active`：已有相关工作正在进行。
- `completed`：Exit criteria 逐条有验证结果。
- `superseded`：被其他 milestone 替代，保留替代编号在 `Superseded by`。

阻塞由所属 change 的 Cycle 状态承载，MS 层不设 `blocked`。

## D-candidates（可选）

不归入任何 milestone 的候选池写在 `tasks.md` 的对应小节：标题、不建议现在做的原因、何时重评。已被路线吸收的行迁入对应 `MSxx` 的 Consumes，不在两处保留。

规划者创建和调整 `planned`、`ready`。Maintainer 按用户指令同步运行状态和关联 change。

## 编号与依赖

- 使用递增 `MSxx`，位数不足时继续扩展；编号读取现有文件名和 git 历史的最大值后递增，不复用已删除编号。
- 依赖必须指向已有 milestone；禁止循环依赖。
- 依赖跨文件表达，`grep -h '^- Dependencies' .agents/docs/milestones/*.md` 可一次取出全部依赖。

## 内容限制

- `Scope` 列能力范围和工作类别，不写 change tasks；验证与诊断边界由所属 Iteration Plan 承载。
- `Related changes` 只记录已有关系，不预先绑定数量。
- 不新增跨条目汇总段；路线级叙述、依赖图和审计留在 `tasks.md`。
