# 验证规则

plan-act 流程的验证机制。始终适用的真实验证底线见 公共规则 › 验证；可调的验证政策、阈值、预算和上限在适用 active M（默认 `verification-policy`），本文件不重复其正文，只写流程内追加的机制和领域细则。

## 分级

- 验证分级和全量/高成本验证的触发条件、次数上限、用户或流程监察同意按适用 active M（默认 `verification-policy`）执行。
- 收尾验证按改动面分级，由 Plan 写入最后一个 Iteration 的 Iteration Plan：默认档为受影响回归集：本 change 新增或修改的测试、改动所在模块与其他模块共享的单元测试目标，以及经过改动模块真实入口的端到端测试；范围外目标不运行。
- 中途调整档位时，Plan 在对应 Iteration Plan 记录理由；replan 修订验证方式时重新分级。
- 异常定向审计和用户显式要求复现不受档位限制。现有结果足以判断 Acceptance 后停止。

## Lean 验证

Lean 验证是模块级形式化验证，与单元测试、端到端验证并列；不新增 Gate 或状态。目标映射和命令见项目 `formal/README.md` 与 Runbook。

- 受影响集：Plan 按 `formal/README.md` 的模块映射和 Lean 依赖关系选择目标；改动模块契约、模型、共享定义或 Lake 配置时纳入对应目标。默认只运行受影响目标（如 `lake build Formal.<Module>`），不运行全部目标。
- 全量构建：完整 `lake build`、全部目标、工具链或 `lake-manifest.json` 变更、Mathlib 重构建及项目标记为高开销的构建，按适用 active M（默认 `verification-policy`）的全量验证预算、次数上限和仓库级锁处理；局部目标构建不触发锁。
- 并行：并行度、多目标分批和 Lake 内部并发按适用 active M（默认 `verification-policy`）执行，不临时提高。
- 定理先行：先写定理陈述并确认未证明状态失败，再完成证明；使用项目原生 Lean 配置将 `sorry` 等未完成证明作为失败条件，不新增包装判定脚本。通过条件和禁止的未完成手段按适用 active M（默认 `verification-policy`）。
- 普通 Lean 验证结果写 Act Response，不转为 Evidence，除非满足 Evidence 白名单。
- 实现对齐：模型定理不覆盖生产实现本身；按 `formal/README.md` 运行差分/属性测试、测试向量或其他约定的对齐验证。未检查的对齐范围不得声称为已验证。

## 全量验证串行

- 触发、锁路径、获取、等待、持有和释放按适用 active M（默认 `verification-policy`）。本流程内由 Act 执行；锁是运行时资源，不写入工作区、版本库或 Evidence。
- 在 Act Response 的验证节写一行“全量验证：直接获得锁 / 等待后获得锁；结果……”。不新增字段、心跳、租约或 PID 文件。
- autopilot 流程中的全量或同等高成本验证，派发前由调度者按 autopilot 流程监察规则取得同意；等待仓库级锁期间 worker 仍在运行，不计入无效派发。

## 端到端验证

端到端验证单独成类：输入由系统真实产生（上游产物、磁盘文件、stdin），断言用户实际所见（退出码、输出、磁盘状态）；单元测试自己构造输入、观察单元内部。触发条件涉及两个以上特性、经过至少一层外部接口、或跨越多步状态转换的 scenario，验证必须走真实入口；其余行为类 scenario 优先真实入口。Iteration 是否把端到端纳入完成判据，由 Plan 按项目成本决定并写入 Iteration Plan。

## 判定细则

- 实际输出需要过滤时使用现成通用工具的单步管道；判定逻辑不得放在项目测试框架之外。
- 人工验证由执行人以一句话记入验证记录，不要求填表、截图保存或汇总工具。
- 发现判定层时删除该层、改为直接判定并重新运行验证；产品 requirement 明确要求的自检或校验输出属于目标行为，不适用。

## 流程内追加的重查情形

重查情形按 公共规则 › 验证 和适用 active M（默认 `verification-policy`）执行；流程内不新增重查条件。沿用既有结论时 Gate 按默认结论通过，不逐项记录证据；在自己的 Review 或 Response 中注明来源和结论，不复制长输出，不创建 Evidence。修改前的先行测试按同一规则沿用：覆盖未变化时，既有结论就是变更前的合法观察，恢复阻塞和 rework 场景按此沿用。

两道检查不可默认：完成声明背后至少有一次真实运行（先行测试的 GREEN 即是）；Plan Review 独立阅读完整 diff，核对 Act 声明与代码一致，不以 Act 自检代替。

## 不稳定验证

按适用 active M（默认 `verification-policy`）的不稳定验证重复规则执行。命令顺序由当前工作流状态和实际结果表达，时间戳只能辅助诊断。分支、merge 和 commit 状态不能使 Gate 通过；没有目标状态、输出或错误结果等实际行为证据时，验证结论为失败。

## 结构自检

change 结构自检覆盖：tasks 状态与实际完成一致，design 与已实现行为一致，Iteration 与 Cycle 文件齐全，`Review Result` 与流程状态一致。
