# Agent 派发

autopilot 的 agent 派发后端，也是专家咨询和常驻流程监察的 Orca 派发规则来源。autopilot 的实施类单元派发、流程监察和用户明确要求 agent 派发时读取本文件；非实施类单元默认仍使用子代理。专家咨询按 `plan` 技能的专家咨询规则使用本文件的启动和结果读取方式，不进入 autopilot 调度。除本文件列出的派发动作外，`SKILL.md` 的 goal 解析、授权语义、状态路由、并行规则、循环安全和终止规则全部不变。

## 适用

- autopilot 派发：实施类单元（act、通用执行者）始终使用 agent 派发；非实施类单元在用户说 `/orchestration`、`Orca worker`、`agent 派发`，或明确要求把工作交给独立 agent 时使用，未指定时按子代理处理；流程监察始终使用 Orca 常驻 worker（见 [process-inspector.md](process-inspector.md)）。
- 专家咨询默认使用 Orca 派发；专家不是 autopilot 工作单元。

## 路由

autopilot 派发单元按工作类型路由 agent ID：

| 派发单元 | agent ID |
|---|---|
| act、通用执行者 | `codex` |
| 流程监察（autopilot 派生，只读常驻） | `codex` |
| `plan`（含 Review）、milestone-planner | `antigravity` |
| explorer | `pi` |
| 其他未列出情况（默认、失败场景） | `pi` |
| docs-maintainer、experience-recorder | `minimax-code` |

专家咨询仍使用专家映射中的 agent（默认 `pi`）。均只传 `--agent`，不传 `--model` 和 `--effort`；模型和 effort 由 agent 自身配置决定。

- archivist、compressor 不在 autopilot 白名单，不派发。
- review 等技能由 plan/act 装载；专家技能不是工作单元，不单独派发，由调用方按专家咨询规则发起只读咨询。
- agent ID 以 `orca agent installed` 为准；缺失时终止并报告，不静默替换。

## 启动

把 `SKILL.md` 规定的派发指令内容写成自包含 spec 文件（位于项目和工作区之外）；spec 遵守 `SKILL.md` 派发节要求，不追加额外要求。然后启动（spec 参数按已安装 Orca CLI 使用 `--spec-file <临时文件>` 或等价的 `--spec` 形式；以下示例使用 `--spec-file`）：

```text
orca orchestration worker-start --environment local --spec-file <临时文件> --worktree <current|path:<change-worktree>> --agent <id> --task-title <工作单元> --json
```

- change 内的 plan/act 和实施工作使用 `path:<change-worktree>`；直接执行、explorer、milestone-planner、docs-maintainer、experience-recorder 使用 `current`。
- 流程监察使用 `current`（只读；change 产物状态可由调度者在临时计划中提供或按可访问路径读取）。涉及 change 或高成本操作的 goal 启动一个常驻 worker，追加 `--keep-open`：
  `orca orchestration worker-start --environment local --spec-file <临时文件> --worktree current --agent codex --task-title 流程监察 --keep-open --json`
- 已经启动的 worker 可用 `orca orchestration worker-keep-open --dispatch <dispatch_id>` 设为常驻；用 `--worktree new-child` 或 `--worktree new-top-level` 新建 worktree 时 worker 默认常驻（receipt 的 `keepOpenByDefault`）。不加 `--keep-open` 的 worker 报告完成后自动关闭。
- 临时 spec 文件、流程监察的临时计划/报告文件和专家咨询的临时报告文件属于派发资源，位于项目和工作区之外，不写入项目产物；调用方读取结果后删除。
- 每个 worker 的 spec 必须写入完成信号约定：只有分配工作真正完成后才按本文的“双向通信与结果”发送 `worker_done` 完成信号，带任务与派发标识；后台验证、重负载批次或等待完成通知期间工作尚未完成，不得发送，也不得提前结束回合，等待其结束并读取结果后再继续；不依赖 worker 自行记忆或沿用上一会话经验。
- 不传 `--model`、`--effort`。
- 没有绑定 Run 时，`worker-start` 会创建并绑定一个 Run；receipt 会给出 Run 和 dispatch ID。
- 记录 receipt 中的 dispatch ID。同一 change 串行；主分支工作按 `SKILL.md` 与 docs-maintainer 的串行约束。
- 派发本批后结束回合，等 Orca 唤醒；不要轮询。

## 双向通信与结果

- 向 worker 发送消息（任何状态都可以）：

```text
orca orchestration send --to dispatch:<dispatch_id> --subject <主题> --body <内容>
```

  - 默认 `--delivery queue`：worker 支持 mid-turn 时即时 steer，否则排队到当前 turn 结束；`--interrupt` 打断当前 turn 并作为下一条输入；`--delivery immediate` 在 worker 忙或结束时直接拒绝，不排队。
  - 即使 worker 已关闭，`send` 可重新打开其保存的会话或线程作为 follow-up Task；常驻 worker 对话不会因完成自动关闭。
- 被 Orca 唤醒时按 Orca 给出的 `check` 命令执行；没有给出时用 `orca orchestration check`，返回 question、escalation 等邮件时按对应规则处理。
- 分配工作真正完成后必须显式发送完成信号：`orca orchestration send --from <terminal_handle> --type worker_done --subject "<短状态>" --body "<一句话状态>" --task-id <task_id> --dispatch-id <dispatch_id> --outcome <succeeded|failed>`。命令必须带任务与派发标识，缺失会被 Orca 拒收。后台验证或重负载批次仍在运行、等待完成通知时工作尚未完成，不得发送 `worker_done`，也不得提前结束回合；等待其结束并读取结果后再发送。不得以结束回合等待下一个请求代替完成信号。
- 读取 worker 输出：`orca orchestration worker-read --dispatch <dispatch_id>`（`--source auto|transcript|terminal`）；worker 列表用 `orca orchestration worker-list --environment local`，dispatch 详情用 `orca orchestration dispatch-show --environment local --task <task_id>`。不要依赖 terminal 读写，统一用 orchestration verbs（`send`、`worker-read`、`worker-show` 等）交互。
- `worker_done` 的 `failed` 只表示 worker 无法完成，不表示结果质量差，按 `SKILL.md` 失败计数处理。完成信号表示 worker 侧任务完成并结算，不构成 Gate、状态或产物判定依据；产物状态字段仍是唯一判据。
- worker 可以调用 `ask` 向 coordinator 提问；coordinator 用 `orca orchestration reply --id <message_id> --body <回复内容>` 回答。`--type status` 不会唤醒对方；需要对方行动或传递决定时用 `question` 或 `handoff`。`worker_done` 是显式发送的消息类型，收到表示该 worker 报告任务完成并结算，keep-open worker 仍保持会话。
- 流程监察与专家咨询使用临时报告文件：调度者在临时请求文件中提供唯一报告路径，worker 写完整报告到该文件并通知 coordinator；coordinator 醒来读取文件、删除临时请求/报告文件。临时报告缺失、为空或无法读取按无效结果处理。
- 专家咨询复用本文件的启动与结果读取流程：`--worktree` 使用调用方当前 worktree，`--agent` 使用专家映射（默认 `pi`），spec 按专家咨询规则装载统一 `expert` 技能和指定 reference；专家不属于 autopilot 派发单元，不进入依赖图、批次和失败计数。
- 结束与失败：普通 worker 结束后按 receipt 和 Orca 规则用 `worker-release` 释放终端；流程监察常驻 worker 在 goal 完成或终止时，已 settled 用 `worker-release`，仍在运行或失败/失联用 `worker-stop`，无法确认停止时用 `worker-abandon`。
- 运行中的 worker 不因产物暂时无变化判为无效派发；全量验证等待仓库级锁期间同样不计。权限提示原样上报用户，不自动 `approve` 或 `deny`；worker 的 `ask` 涉及用户决策时终止并上报。worker 处于等待态或重负载验证进行中时，不发送会打断执行的 steer 消息。
- 工作单元之间不互相调用；autopilot 工作单元由 autopilot 派发。专家咨询是调用方内部的只读能力，不是工作单元之间的业务派发；流程监察只审查规范，不派发工作单元。
