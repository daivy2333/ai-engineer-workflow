# Agent 派发

autopilot 的 agent 派发后端，也是专家咨询的 Orca 派发规则来源。autopilot 的实施类单元派发和用户明确要求 agent 派发时读取本文件；非实施类单元默认仍使用子代理。专家咨询按 `plan` 技能的专家咨询规则使用本文件的启动和结果读取方式，不进入 autopilot 调度。除本文件列出的派发动作外，`SKILL.md` 的 goal 解析、授权语义、状态路由、并行规则、循环安全和终止规则全部不变。

## 适用

autopilot 派发：实施类单元（act、通用执行者）始终使用 agent 派发；非实施类单元在用户说 `/orchestration`、`Orca worker`、`agent 派发`，或明确要求把工作交给独立 agent 时使用，未指定时按子代理处理。专家咨询默认使用 Orca 派发。

## 路由

autopilot 派发单元按工作类型路由 agent ID：

| 派发单元 | agent ID |
|---|---|
| 实施类：act、通用执行者 | `pi` |
| 非实施类：explorer、milestone-planner、plan、docs-maintainer、experience-recorder | `omp` |

专家咨询仍使用专家映射中的 agent（默认 `omp`）。均只传 `--agent`，不传 `--model` 和 `--effort`；模型和 effort 由 agent 自身配置决定。

- archivist、compressor 不在 autopilot 白名单，不派发。
- review 等技能由 plan/act 装载；专家技能不是工作单元，不单独派发，由调用方按专家咨询规则发起只读咨询。
- agent ID 以 `orca agent installed` 为准；缺失时终止并报告，不静默替换。

## 启动

把 `SKILL.md` 的四要素写成自包含 spec 文件，技能路径使用绝对路径，然后启动：

```text
orca orchestration worker-start --spec-file <临时文件> --worktree <current|path:<change-worktree>> --agent <id> --task-title <工作单元> --json
```

- change 内的 plan/act 和实施工作使用 `path:<change-worktree>`；直接执行、explorer、milestone-planner、docs-maintainer、experience-recorder 使用 `current`。
- 临时 spec 文件和专家咨询的临时报告文件属于派发资源，位于项目和工作区之外，不写入项目产物；调用方读取结果后删除。
- 不传 `--model`、`--effort`。
- 没有绑定 Run 时，`worker-start --spec` 会创建并绑定一个 Run；receipt 会给出 Run 和 dispatch ID。
- 记录 receipt 中的 dispatch ID。同一 change 串行；主分支工作按 `SKILL.md` 与 docs-maintainer 的串行约束。
- 派发本批后结束回合，等 Orca 唤醒；不要轮询。
- 专家咨询复用同一启动与结果读取流程：`--worktree` 使用调用方当前 worktree，`--agent` 使用专家映射（默认 `omp`），spec 使用专家咨询规则定义的只读查询格式；专家不属于 autopilot 派发单元，不进入依赖图、批次和失败计数。

## 结束与结果

- `worker_done` 是 `send` 的消息类型，不是命令；收到 `worker_done` 只表示 worker 结束，结果仍以产物判定。
- 被唤醒时按 Orca 给出的 `check` 命令执行；没有给出时用 `orca orchestration check`。`check` 返回 question、escalation 等邮件时按对应规则处理。
- 用 `worker-read --dispatch <id>` 读取证据，再重新读取 change 产物，以产物状态判定结果。
- `worker_done` 的 `failed` 只表示 worker 无法完成，不表示结果质量差；按 `SKILL.md` 的失败计数处理。
- 运行中的 worker 不因产物暂时无变化判为无效派发。
- 失败或失联时用 `worker-stop`；无法证明停止时用 `worker-abandon`；结束后用 `worker-release` 释放终端。
- 权限提示原样上报用户，不自动 `approve` 或 `deny`；worker 的 `ask` 涉及用户决策时终止并上报。
- 工作单元之间不互相调用；autopilot 工作单元由 autopilot 派发。专家咨询是调用方内部的只读能力，不是工作单元之间的业务派发。
