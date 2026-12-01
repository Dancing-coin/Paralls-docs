# 交接提示词：S1 接入点只读核查（不改任何代码）

> **2026-11-18 状态：`historical-audit / routing-proposal-superseded`。** 接线事实和历史审计证据保留；“前置 yield S1 再 freeze policy”不再是实施指令。本轮未重跑 W1–W8，也不以文档存在宣称核查完成。后续执行依[统一总体规格 §10.1–10.5](../../character-agent/design/fast-thinking-chain.md)与[typed 实施子计划](../../character-agent/plans/typed-cognition-implementation.md)，复用原 gateway/coordinator，不重做旧路由审计。

- 日期：2026-11-17
- 交给：Codex 新线程（可与 A2 并行；不需要 Laya 服务，不需要内存门槛）。**自主展开，只在末尾回传一次。**
- 性质：**只读核查。不改产品代码、不改测试、不提交、不新建分支。** 允许新增只读脚本，放证据目录，不进仓库。
- 背景：S1 要在 L3 之前用 Laya `score` 评复杂度，结果喂给 `CognitionPolicy.resolve()` 的 `event_complexity`。我读过一部分链路并留下了几条**未核实**的判断，本任务把它们查实。设计依据：`docs/superpowers/specs/2026-11-17-s1-complexity-scorer-grade-design.md`（尤其第十节）。
- 工作树 `D:\cl-laya`，只读，HEAD `ed1e840f`。工作树必须保持干净，结束时 `git status` 为空。
- 证据目录（新建）：`D:\cl-laya-evidence\s1-wiring-audit-20261117\`。
- 结论只写 [证实]/[未核实]；每条结论带文件:行号和一小段原文；**不得凭记忆写行号，不得编造**。读不到就写 [未核实]。

## 我已读到的事实（可抽查，不必重新论证）

- `resolve()` 在 `l3_planner.py` 的 `_compile_capability_contracts` 里被调用（约 `:614`），该函数被 `prepare_intent_plan` 同步调用。
- `runtime_loop.py` 里 `prepare_intent_plan` 的调用点至少在约 `:811`、`:1212`、`:1509`、`:3401`、`:5690`。
- 会 `yield CognitionRequest("l3_planning", …)` 的位置约 `:4998`（`_select_intent_with_continuity_floor`）、`:5754`（建议路径）。L2 的 yield 约 `:4957`。
- `_run_with_memory_recall`（约 `:2373`）在召回被推迟时可能带 `memory_override` 重新调用 prepare。
- `CognitionRequest` 定义在 `runtime/cognition_continuation.py`（`task_kind`、`request_json`、`policy_id`）。
- `model_provider.py` 的 `laya` 分支对非 `l3_planning` 任务抛 `ValueError("laya provider only supports l3_planning")`（约 `:89`）。
- 当前 `event_complexity` 只填 `ambiguity`、`risk`（`l3_planner.py` 约 `:614`），`runtime_loop.py` 约 `:1454` 另一处只填 `ambiguity`。

## 任务（逐条给证据）

### W1 `prepare_intent_plan` 的全部调用点
对**每一个**调用点（不止上面列的，请 grep 全仓 `backend/app`，含测试夹具之外的所有生产调用，以及 `prepare_intent_plan` 的间接包装如 `build_intent_plan`、`_prepare_*`）：
1. 所在函数、行号、触发场景（感知事件 / 建议 / 慢目标 / 司命 / 回放…）。
2. 之后是否会 `yield` 一个 L3 `CognitionRequest`？还是只同步构造请求、或只用于诊断/回放？
3. 它是否会调用到 `CognitionPolicy.resolve()`（直接或经 `_compile_capability_contracts`）？
4. 表格化输出：调用点 | 场景 | 是否 yield L3 | 是否 resolve | 是否应带 S1（你的判断，并写理由）。

### W2 `resolve()` 的全部调用点与 `event_complexity` 来源
1. grep 全仓 `CognitionPolicy.resolve`、`CognitionPolicy.compile`、`.resolve(` 指向该类的调用；逐个列出传入的 `event_complexity` 是什么。
2. 是否存在**不经过 L3 prepare** 就构造策略的路径（例如 L2 阶段、对话阶段、回放）？它们的 `tier` 现在从哪来？
3. `tier` 的下游读取方：已知 `memory_recall.py` 的 `recall_limit`/`token_budget` 与 `model_provider.py` 的 `_frozen_output_budget`。请**穷尽**其他读取 `policy.tier`、`policy.memory`、`policy.reasoning`、`policy.dialogue`、`provider_thinking_effort`、`policy.reasons` 的位置，列表给出（我之前只搜过 `.effort`，漏过 tier，被更正过一次）。

### W3 同回合多次 resolve
`_run_with_memory_recall` 与 `MissingRequiredMemoryEvidence` 路径：
1. 同一 turn 内 `prepare_intent_plan` 最多会被调用几次？每次 `resolve()` 的输入是否相同？
2. 召回被推迟后重试，`turn_context` / `turn_id` 是否保持不变？（S1 结果要按回合缓存，需要稳定的缓存键。）
3. 给出你认为稳定的缓存键候选（如 `turn_id`、`source_event_ref`），并证明它在重试中不变。

### W4 异步认知请求的分发机制
1. 读 `cognition_continuation.py`、`cognition_coordinator.py`、`dialogue_continuation.py` 中与 `CognitionRequest`、`PendingCognitionTurn` 相关的全部逻辑：`task_kind` 是否被**按值分发**？新增一个 `task_kind` 会触碰哪些位置？
2. 在恢复（`resume`/`send`）时，生成器的状态如何持久化？新增一次前置 `yield` 会不会破坏**已持久化的待处理回合**（崩溃恢复、重放）？给出具体机制与风险，不要泛泛而谈。
3. `policy_id` 字段在 `CognitionRequest` 里的作用是什么？

### W5 provider 层
1. `model_provider.py` 的 `laya` 分支：新增 `task_kind`（如 `s1_complexity`）要改哪几处？`_requires_model_semantic_ownership`、`_frozen_output_budget`（它按 `task_kind` 取预算，未知 kind 会 `raise`）都要核对。
2. `laya_provider.py` 的 `complete`/`_state`/请求构造：当前是否只能构造 `choice` 问题？构造 `score` 问题需要改哪些函数？**注意线 1 既有规则：所有 Laya 请求必须读 `usage.truncated`，`laya_provider.py` 现在不读 usage**——核实它现在对 `choice` 是否读 usage，并指出读取应放在哪。
3. `request` 的 `route`、`policy`（`validate_proposal_request`）对新 `task_kind` 的校验要求。

### W6 回退与可观测
1. `policy.reasons` 是否被持久化、是否进 `candidate_digest` 或任何摘要？（我计划在回退时写 `s1_fallback:<原因码>`，要知道它会不会改变既有摘要。）
2. 全仓有没有测试**断言 `policy.reasons` 的精确内容**或 `policy_digest` 的具体值？列出文件与行号（改动会触碰它们）。
3. `tier` 变化会改变召回条数 → 改变 Laya `state` → 改变 `candidate_digest`？沿数据流给出路径证明或反例。

### W7 现有测试对 S1 的敏感度
1. 列出**直接或间接依赖 `event_complexity` / `tier` / `recall_limit` 具体数值**的既有测试（文件+行号）。
2. 估计：若 S1 默认关闭（缺省保持手工映射），这些测试是否完全不受影响？给出依据（例如"新增参数缺省 None，未传入时走原路径"需要在哪一行成立）。

### W8 其余 `event_complexity` 分量的事实来源（为确定性计数做准备）
`actor_count`、`domain_crossing` 将由确定性计数给出。请查：
1. 在**感知事件、快照、目标框架、候选目录**里，哪些字段可以直接数出"涉及的主体数"与"跨越的领域数"？列字段名、类型、是否总有值。
2. 只陈述事实与候选字段，**不设计计数规则**。

## 回传格式（一次）

1. 证据目录路径与文件清单。
2. W1–W8 逐条结论，表格 + 原文片段 + [证实]/[未核实]。
3. **推荐的 S1 接入方案**：前置 `yield` 放哪几个位置、哪些调用点保持手工映射、缓存键、新增参数的签名建议。**只写建议，不实现。**
4. **风险清单**：会触碰的既有测试、持久化兼容、接缝文件（Owner 侧/角色侧）、需要用户决定的点。
5. 所有 [未核实] 项，以及你认为必须靠真实 Laya 实测才能回答的问题。
6. 确认 `git status` 为空、没有提交、没有新分支。

**完成后停下，不要开始实现 S1。**
