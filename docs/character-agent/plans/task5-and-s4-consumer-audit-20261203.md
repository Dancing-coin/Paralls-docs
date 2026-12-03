# Laya 非 UE 进展复核计划记录（2026-12-03）

产品基线为 `D:/cl-laya` 的 `character-line/laya-completion`，提交 `c3d4b450ea1ca14dbf4bec8f668d6481404a6b06`。本记录补充[快慢思考总体实施计划](../plans/fast-thinking-chain-implementation.md)的当前复核状态。该总体计划工作区已有差异，本记录独立保存，避免混入或覆盖已有编辑。

## 承诺中止消费者合同

现行来源为[快慢思考总体规格](../design/fast-thinking-chain.md) §8、§9 第 5 项和 §10.1，以及[typed cognition 实施计划](typed-cognition-implementation.md) Task 1 的 S4 下游读取合同。它们规定动作承诺 owner 在已登记 `abort_conditions` 匹配且原取消窗口有效时读取已提交 fear/stress，并提出 cancel/revise。取消由原 owner 接受后才改变承诺。

这些来源没有定义 `abort_conditions` 的表达语法、允许的数据/状态引用、条件与 cancel/revise 的映射、取消窗口的权威来源，也没有给出当前 Character owner 的 evaluator/回执接口。产品代码搜索未发现生产 evaluator。实现者无法据此形成可判定、可复现的失败测试，因此本轮保持开放决策，没有添加产品代码或条件阈值。

继续实现前需要产品合同给出可执行条件表示、受信状态来源与版本绑定、窗口判断来源，以及原 owner 的提交/终态回执边界。合同确定后从 evaluator 的拒绝、匹配、过期窗口和回执恢复用例开始 TDD。

## Task 5 当前 HEAD 复核

总体计划 Task 5/Task 6 与 Task 5 的历史产品记录保持 `in progress`。本轮没有发起新的模型请求，复用 F 盘已有的 attempt 样本，避免把增加调用次数误作质量证据。

产品当前 HEAD 定向回归采用计划中的 Deep/admission/coordinator/slow-goal/attention/budget/recovery 测试文件，完整 node-id 共 363 个，结果 `363 passed, 11 warnings`。JUnit、原始日志、命令清单和完整 node-id 位于 `F:/LayaCompletionEvidence/task5-audit-c3d4b450-20261203/`。

该目录的只读 SQLite 审计重核 `attempt-03`、`attempt-04` 和 `attempt-05`。attempt-03 的终态为 stale，持久 terminal receipt 一致，未发现 Deep proposal receipt 和该作业领域事件。attempt-04、attempt-05 的终态均为 completed，terminal receipt、Deep proposal receipt 和 owner-result 中的事件行均与 SQLite 记录完全一致。两条成功样本中 ordinary provider 报告 `deepseek-flash`，Deep provider 报告 `deepseek-v4-pro`；provider 没有提供 actual reasoning effort。

attempt-02 在 provider 调用前因夹具缺失 `roster.json` 结束。该证据目录未包含 attempt-01 原始文件，先前对其 Python fixture 导入错误的分类没有在本轮重验。attempt-02 与 stale 终态均继续保留，成功样本没有覆盖它们。

本轮两次 pytest 启动错误均未进入产品测试。首次错误收集日志仍在 F 盘目录。第二次启动错误的原始 `task5-regression.log` 被后续成功运行覆盖，依据终端输出重建的记录单独命名为 `task5-invocation-error-reconstructed.log`，不作为原始日志。

独立或盲评的跨场景质量、代表性多角色公平负载、预算与 TTL 稳定性、正式 attention/resource 政策及 provider actual reasoning effort 没有获批的通过值或完整验收证据，全部维持 `unknown`。attempt 中的 TTL、容量和输出上限仅是试验配置。

## 本轮证据边界

先前 `10,956 passed, 3 skipped, 2 xfailed` 全量 backend 结果和 `backend-contract` Harness 结果只做证据文件、node-id/JUnit、manifest 与哈希核验，没有在本轮重跑或作为新成果登记。核验摘要保存在 `F:/LayaCompletionEvidence/task5-audit-c3d4b450-20261203/baseline-evidence-recheck.json`。

本轮未运行 UE、Godot 或 live combat。UE 工作保持暂停。

产品阶段报告为 `D:/cl-laya/docs/10月分析/回写/laya-stage1-backend-closure-20261203.md`。
