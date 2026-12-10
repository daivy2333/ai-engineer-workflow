# Agent 派发

autopilot 的可选派发后端。仅在用户明确要求 agent 派发时读取；默认仍使用子代理。除本文件列出的派发动作外，`SKILL.md` 的 goal 解析、授权语义、状态路由、并行规则、循环安全和终止规则全部不变。

## 适用

用户说 `/orchestration`、`Orca worker`、`agent 派发`，或明确要求把工作交给独立 agent 时使用。未指定时按子代理处理。

## 路由

按派发单元选择 agent ID。只传 `--agent`，不传 `--model` 和 `--effort`；模型和 effort 由 agent 自身配置决定。

| 派发单元 | agent ID |
|---|---|
| plan、act、explorer、milestone-planner | `opencode` |
| 通用执行者：代码、测试、缺陷修复 | `opencode` |
| docs-maintainer、experience-recorder | `minimax-code` |
| 通用执行者：纯文档、注释、格式、重命名 | `minimax-code` |
| 无法归类 | `opencode` |

- 多技能派发按其中最高强度项选择：包含 plan、act、explorer、milestone-planner 或代码类执行者时用 `opencode`，否则用 `minimax-code`。
- archivist、compressor 不在 autopilot 白名单，不派发。
- review、quality-review、ui-design 由 plan/act 装载，不单独派发。
- agent ID 以 `orca agent installed` 为准；缺失时终止并报告，不静默替换。

## 启动

把 `SKILL.md` 的四要素写成自包含 spec 文件，技能路径使用绝对路径，然后启动：

```text
orca orchestration worker-start --spec-file <临时文件> --worktree <current|path:<change-worktree>> --agent <id> --task-title <工作单元> --json
```

- change 内的 plan/act 和实施工作使用 `path:<change-worktree>`；直接执行、explorer、milestone-planner、docs-maintainer、experience-recorder 使用 `current`。
- 临时 spec 文件属于派发资源，不写入项目产物；派发后删除。
- 不传 `--model`、`--effort`。
- 没有绑定 Run 时，`worker-start --spec` 会创建并绑定一个 Run；receipt 会给出 Run 和 dispatch ID。
- 记录 receipt 中的 dispatch ID。同一 change 串行；主分支工作按 `SKILL.md` 与 docs-maintainer 的串行约束。
- 派发本批后结束回合，等 Orca 唤醒；不要轮询。

## 结束与结果

- `worker_done` 是 `send` 的消息类型，不是命令；收到 `worker_done` 只表示 worker 结束，结果仍以产物判定。
- 被唤醒时按 Orca 给出的 `check` 命令执行；没有给出时用 `orca orchestration check`。`check` 返回 question、escalation 等邮件时按对应规则处理。
- 用 `worker-read --dispatch <id>` 读取证据，再重新读取 change 产物，以产物状态判定结果。
- `worker_done` 的 `failed` 只表示 worker 无法完成，不表示结果质量差；按 `SKILL.md` 的失败计数处理。
- 运行中的 worker 不因产物暂时无变化判为无效派发。
- 失败或失联时用 `worker-stop`；无法证明停止时用 `worker-abandon`；结束后用 `worker-release` 释放终端。
- 权限提示原样上报用户，不自动 `approve` 或 `deny`；worker 的 `ask` 涉及用户决策时终止并上报。
- worker 之间不互相调用；所有派发由 autopilot 发起。
