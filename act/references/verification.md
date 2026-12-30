# 验证规则

plan-act 流程的验证机制。始终适用的真实验证底线见 公共规则 › 验证；可调的验证规范、方法、预算、阈值和上限在适用 active M（默认 `verification-policy`），本文件不重复其正文，只写流程内追加的机制和领域细则。

## 分级

- 收尾验证分级方法按适用 active M（默认 `verification-policy`）执行；Plan 在最后一个 Iteration 的 Iteration Plan 记录分级结果。
- 中途调整档位时，Plan 在对应 Iteration Plan 记录理由；replan 修订验证方式时重新分级。
- 异常定向审计和用户显式要求复现不受档位限制。现有结果足以判断 Acceptance 后停止。

## Lean 验证

- 目标映射和命令见项目 `formal/README.md` 与 Runbook；受影响目标、全量构建、并行、定理先行、通过条件和禁止的未完成手段按适用 active M（默认 `verification-policy`）执行。
- 普通 Lean 验证结果写 Act Response，不转为 Evidence，除非满足 Evidence 白名单。

## 全量验证串行

- 触发、锁路径、获取、等待、持有和释放按适用 active M（默认 `verification-policy`）。本流程内由 Act 执行；锁是运行时资源，不写入工作区、版本库或 Evidence。
- 在 Act Response 的验证节写一行“全量验证：直接获得锁 / 等待后获得锁；结果……”。不新增字段、心跳、租约或 PID 文件。
- autopilot 流程中的全量或同等高成本验证，派发前由调度者按 autopilot 流程监察规则取得同意；等待仓库级锁期间 worker 仍在运行，不计入无效派发。

## 端到端验证

- 端到端定义、触发条件和进入完成判据的方式按适用 active M（默认 `verification-policy`）。
- Iteration 是否把端到端纳入完成判据，由 Plan 按项目成本决定并写入 Iteration Plan。

## 流程内追加的重查情形

重查情形按 公共规则 › 验证 和适用 active M（默认 `verification-policy`）执行；流程内不新增重查条件。沿用既有结论时 Gate 按默认结论通过，不逐项记录证据；在自己的 Review 或 Response 中注明来源和结论，不复制长输出，不创建 Evidence。修改前的验证按同一规则沿用：覆盖未变化时，既有结论就是变更前的合法观察，恢复阻塞和 rework 场景按此沿用。

两道检查不可默认：完成声明背后至少有一次真实运行（变更前基线或完成后验证的实际运行均是）；Plan Review 独立阅读完整 diff，核对 Act 声明与代码一致，不以 Act 自检代替。独立评审与独立检查指自行阅读代码、diff 和验证记录，不包含重新运行验证；沿用与重查按适用 active M 和本文件的重查情形。

## 不稳定验证

按适用 active M（默认 `verification-policy`）的不稳定验证重复规则执行。命令顺序由当前工作流状态和实际结果表达，时间戳只能辅助诊断。分支、merge 和 commit 状态不能使 Gate 通过；没有目标状态、输出或错误结果等实际行为证据时，验证结论为失败。

## 结构自检

change 结构自检覆盖：tasks 状态与实际完成一致，design 与已实现行为一致，Iteration 与 Cycle 文件齐全，`Review Result` 与流程状态一致。
