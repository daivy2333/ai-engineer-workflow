# Lean 项目、构建和资源规则

## 统一目录

每个项目只保留一个根目录 `formal/` 作为 Lean 工作区，不为每个模块建立独立 Lake 项目：

```text
formal/
  lean-toolchain
  lakefile.toml
  lake-manifest.json
  Formal/
  README.md
```

- `lean-toolchain` 固定 Lean 版本；`lakefile.toml` 和 `lake-manifest.json` 随仓库提交。
- `.lake/` 是本地构建缓存，不提交；Mathlib 等依赖的缓存获取和离线方式写入项目 Runbook。
- elan 安装在用户环境，工具链二进制不进入仓库。
- `formal/README.md` 记录模块与 Lean 目标的映射：

| 项目模块 | Lean 目标 | 契约或定理 | 假设 | 实现对齐 | 检查命令 |
|---|---|---|---|---|---|

## 目标与受影响集

- 每个需要验证的项目模块对应一个稳定的 Lean 目标，例如 `Formal.<Module>`；模块路径和 `MODxx` 的映射写入 `formal/README.md`。
- 受影响集由 Plan 按映射和 Lean 依赖关系确定：改动模块对应的目标、依赖被修改共享定义或 import 的目标，以及与其他模块共享的 Lean 目标。范围写入 Task Definition 或 Iteration Plan。
- 局部检查用 `lake build Formal.<Module>`；只有受影响目标需要运行时，不运行全部目标。
- 完整 `lake build`、全部目标、工具链或 `lake-manifest.json` 变化、Mathlib 重构建，以及项目标记为高开销的构建，按全量验证处理。

## 并行与全量串行

- 并行度遵循项目声明的测试并行策略；未声明时为 1。多个 Lean 目标按多个验证目标分批执行，批内与批间顺序进行。
- Lake 内部 job 并发计入同一上限；通过项目 Runbook 或 Lake 配置限制，不因缩短耗时临时提高。
- 完整 Lean 构建在启动前获取仓库级锁 `<git-common-dir>/full-test.lock`，遵守项目 Runbook 的等待策略；无法加锁时按阻塞处理，不启动第二个全量。
- 低开销的受影响目标构建不触发全量锁。全量构建结果在 Act Response 按全量验证的格式记录。
- 使用本地 `.lake/` 缓存避免重复计算；缓存失效或代码、契约、依赖、工具链变化时按受影响集重新检查。

## 失败条件与判定

- 以 Lake 原生命令的退出状态和输出确定结果；使用项目原生的 Lean 配置把 `sorry`、未完成证明或未批准警告作为失败条件。
- `sorry`、`admit`、未批准的自定义 `axiom` 和绕过内核的证明不能报告为通过；审查时核对定理的可信依赖。
- 不新增包装脚本、专用判定层或身份证明机制；检查命令和失败条件由项目 Runbook 声明。
- 通过一次即通过；覆盖范围未变化时沿用结果。普通 Lean 结果写 Act Response，完整构建输出不转为 Evidence，除非满足现有 Evidence 白名单。
