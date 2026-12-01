# Laya typed 认知任务两阶段实施计划

> **For agentic workers:** Use `superpowers:executing-plans` for an authorized implementation turn. Native subagents are optional only when separately applicable; this document does not dispatch agents. Unchecked steps are planned work, not execution evidence.

**Goal:** 承接 S1–S3/N1–N3，扩展动态状态、需求、关系与反思任务；先接认知写回，第二阶段再接普通模型/Deep Model 工具循环。

**Architecture:** 复用现有 Character gateway、coordinator/driver、provider slots、MindDeltaLedger、memory/state stores 与 L3/L4。typed 结果为提案，原 owner 持有唯一提交权，不新增调度器或平行存储。

**Tech Stack:** 现有 Python、Pydantic、pytest 和验证工具；CPU；无新依赖。

**Spec:** [快慢思考总体规格](../design/fast-thinking-chain.md) 是唯一设计真源：§6.1–6.3 定义注意力、精力、流体/晶体能力及 typed cognition 边界；§10.1–10.5 定义 task、consumer、解码、写回与验收合同。本子计划不另行定义资源或 typed cognition 语义。

**Parent:** [总体两阶段计划](fast-thinking-chain-implementation.md)。子 Task 1–4 归总体阶段一；子 Task 5 归总体阶段二 Task 9，并由 Task 10 覆盖取消、恢复和执行窗口；子 Task 6 的分类质量/时延证据供总体 Task 8 与 Task 11 验收。上下文冻结、认知准入/提交和模型循环共用总体实现，不新增第二套服务。首版遵循严格 read-set，过期提案不自动重基或按字段绕过校验。

**Status（2026-12-01，产品线 1 复核）** `requirements-adopted / plan-revised / partially-implemented / consumer-and-calibration-unverified`。Typed 请求/提案、Laya provider/gateway、原 Character owner 收据与 S4 写回已有产品提交和定向回归；自动调度、正式尺度校准、生产资源准入及全部具名消费者尚未验收。产品证据与剩余项以总体计划及本文件产品提交记录为准。目标工作区为 `D:/cl-laya`；`paralls-phase-0-demo` 仅作参考，不自动双仓复制产品改动。

## Global Constraints

- CPU，不设计依赖 CUDA 的方案；每个输入可唤醒 Laya，不等于无界并发或全题重算。
- 不增加外置复杂度路由器；不将 score/noul 固定串在 choice 前。
- 保留 L2 全部职责、原 owner、原状态/记忆、原 L3/L4 和实际动作能力校验。
- 真实 wire 来自冻结样本；全请求检查 usage；unknown 不变成 0/false；不 round score。
- 取消/过期/stale 零新增效应；恢复幂等；模型概率不是事实、权限或伤害结算。
- 所有有意识 typed task 的 admission/reservation/settlement/cancel/recovery 复用总计划 Task 2 的 attention owner 与 receipt；typed 模型输出不得写精力、注意余额、并发槽、环境负荷或恢复倍率。
- 已登记 passive reaction/transition entry 不触发 typed cognition task；active 行为的选择或临场生成按其真实决策/生成任务复用总计划 Task 2 admission，不按每个原子过渡额外问 Laya。
- 主观 `score` S8 没有实名后续 consumer 前保持 deferred；不得为证明账本有效而把账本本身登记成 S8 consumer。
- 不改参考快照、角色 authored 档案、UE/Godot/动画资产或历史原始证据。不以旧计划未勾选复选框重做已完成基础。

## Review Focus

- 任务输入缺失或截断：保留原状态、明确 unknown/rejection，不伪造低压力或低风险（Task 1/2）。
- 同事件重试及跨模型重复评价：认知只提交一次，不累加情绪（Task 3）。
- 迟到 Deep 与新回合状态竞争：原 read-set 不匹配则零写，不能刷新版本绕过（Task 3/5）。
- 冻结中的动作窗口和必需参数：提案不改承诺，缺参数不执行（Task 4/5）。
- 有评分无实际消费：证据必须证明新状态进入后续决策，不能仅检查 JSON 字段（Task 4/6）。

## 文件责任与实施入口

以下路径相对 `D:/cl-laya`，Create 都是 planned 文件，不声称当前存在。扩展已有服务优先；不为登记表每行创建一个类。

| 责任 | 文件 |
|---|---|
| 新的内部任务/结果/提案合同与任务登记 | Create `backend/app/character_agent/models/typed_cognition.py`、`backend/app/character_agent/reasoning/typed_cognition_tasks.py` |
| wire、usage、任务路由和输出校验 | Modify `gateway/laya_provider.py`、`gateway/model_provider.py`、`gateway/model_gateway.py`、`gateway/prompt_policy.py`、`gateway/output_validator.py`（前缀均为 `backend/app/character_agent/`） |
| 状态映射和唯一写回 | Modify `reasoning/l2_reasoner.py`、`mind/delta_ledger.py`、`mind/writeback_policy.py`、`logic/need_tension_engine.py`、`logic/affect_engine.py`、`runtime/runtime_loop.py`，按实际消费者扩展 `models/mind_frame.py` |
| 冻结/准入/恢复及第二阶段协作 | Modify `services/cognition_admission.py`、`services/cognition_coordinator.py`、`services/cognition_driver.py`、`storage/session_store.py`，沿现有任务机制接入 |
| 主观复盘隔离 | 复用 `models/behavior_evaluation.py` 和 `services/character_behavior_evaluation.py` 的证据边界；主观结果留在 typed 提案中，不替换原证据分数 |

## 阶段一：typed 认知与实际写回

### Task 1：登记任务和冻结合同

**Interfaces（planned 内部 API，不是上游 wire）：** `TypedCognitionTask` 定义规格 §4 的 task/scale/input/consumer；`TypedCognitionRequest` 固定身份、source/read-set、业务时间与 expiry；`TypedCognitionResult` 保留原值、分布、usage、pins 与 unknown/rejection；`TypedCognitionProposal` 引用原请求、目标字段/命题、提案身份与相关版本。`build_typed_request(task, context)` 不联网、不写状态、不做策略选择。Pydantic 字段命名可随既有协议对齐，但不得省略上述语义。

**S4 下游读取合同（planned，不能用写入路径充当 consumer）：** 第一批 `fear`/`stress_load` 只有在写回后被实际读取，才算接通。需要覆盖三个具名消费点：

1. 后续 `DecisionContext`/Laya choice 读取已提交的 fear/stress，并在当前合法候选说明中表达角色风险评价；不得新增或删除未经底座投影的候选。
2. 动作承诺 owner 在评估已登记的 `abort_conditions` 时读取已提交的 fear/stress；只有条件匹配且原承诺窗口允许时才产生取消/修订提案，情绪变化本身不直接取消动作。
3. 普通模型的台词生成读取已提交的 fear/stress，以角色当前状态调整表达强度/节奏；不得改写事实、立场或权限，TTS 只消费最终通过出口校验的文本。

这三项是要实现和验证的消费者，不是当前实现声明。S4 的写入测试通过而下游没有真实读取/效果证据时，仍标为 `writeback-only / consumer-unverified`，不得作为 1a 的 typed 骨架通过条件。

**Files:** 上表两个 Create 文件；Create `backend/tests/test_typed_cognition_tasks.py`。

- [ ] 写失败用例并运行：未知任务/字段拒绝；S4 缺相关角色/原状态不评分；N1 必须带命题、极性和来源；新旧 S1 task revision 不混用；隐藏信息拒绝；unknown 不转换为 0。
- [ ] 为 S4 三个读取点写消费者级用例：提交 fear/stress 后下一 DecisionContext 能读取并影响风险评价；承诺 abort evaluator 按登记条件读取且不越过取消窗口；台词生成接收状态并调整表达属性而不改变语义事实。用反向用例确认值缺失时保持 unknown、不替换成低恐惧/低压力。
- [ ] 实现登记表与冻结请求。登记全部 S/N 任务的消费者和状态；先开放 S4 fear/stress_load 与 N1，其余有界分批接入，不默认每轮执行。
- [ ] 运行 `python -m pytest -q backend/tests/test_typed_cognition_tasks.py`，验收为通过；记录实际输出，再提交该任务的自有文件。

### Task 2：真实 typed 协议、解码与预算

**Interfaces:** 现有 `prepare_run_request` / `complete_prepared_request` 承接独立 typed task，返回 `TypedCognitionResult`；不得将 score/noul 伪装成 l3_planning 的 selected_intent。

**Files:** 上表 gateway 文件；Create `backend/tests/test_laya_typed_cognition_provider.py`；回归 `backend/tests/test_character_laya_provider.py`。

- [ ] 从历史实际样本冻结 checkpoint、问题类型和 wire 形状；先写失败用例：非整数期望值保留、概率极性、缺答案/错误类型、NaN/越界、截断或缺必需 usage 拒绝；choice 同样报告 usage。
- [ ] 按冻结样本扩展 provider、gateway、budget 和 validator 的任务分发；复用 HTTP 路径。每题单独语义投影、只传必需上下文，不假设多题合并能省计算。
- [ ] 运行 `python -m pytest -q backend/tests/test_laya_typed_cognition_provider.py backend/tests/test_character_laya_provider.py`；确认旧 choice 候选映射和约束未退化，再提交。

### Task 3：认知映射、生产权交接与幂等提交

**Interfaces:** `map_typed_result(task, request, result)` 只产生 `TypedCognitionProposal`；原 Character owner 校验后映射到已有 dynamic/belief/social/higher-order/need 合同。S5 使用已有 need 更新路径，不冒充 CharacterDynamicStateDelta。新增异步准入与持久 receipt 放在原 store/owner，不在映射函数直接写状态。

**Files:** 上表认知/写回和 admission/coordinator/session 文件；Create `backend/tests/test_typed_cognition_writeback.py`；回归 `test_character_mind_delta_ledger.py`、`test_character_mind_writeback_policy.py`、`test_cognition_completion_revision.py`。

- [ ] 写并运行失败用例：部分替换不累加；精确重试返回原结果；Laya/普通/Deep 同事件不双计；stale/cancelled/expired 零写；A 脱险后旧恐惧提案拒绝；close/reopen 不重复认知事件；不同关系对象不串写。
- [ ] 定义 N1 的 P(true)/极性到现有 state/confidence 的适配：保留原概率与来源，不自动授予 confirmed/事实；对原命题为假和 unknown 分别测试。校准未完成时不伪装成校准置信度。
- [ ] 实现原 owner 的原子准入/提交。S4/S5 按维度显式交接现有引擎的生产权，保留其他维度；不采用最后返回覆盖或相加。沿用严格 read-set；需要更宽重基规则时另修合同，不隐式放宽。
- [ ] 运行新用例及上列三个回归文件；实际通过后提交。测试旧行为已保证的边界，不重写已有测试来适配失败。

### Task 4：补齐其余消费者与后续回合消费

**Interfaces:** S1/S3 进入 L2/目标提案，S6/N3 进入关系与陈述解释，N4 进入有限高阶记录，N5/S2 进入计划评价，S7 保留主观反思。N2 仅诊断，不能放宽目标可见性。生成文本、递归高阶图和领域事实仍由原模块负责。

**Files:** 任务登记、L2 映射、ledger、现有目标/记忆消费者；Create `backend/tests/test_typed_cognition_consumers.py`；回归 `test_need_tension_engine.py`、`test_affect_engine.py`、`test_character_behavior_evaluation.py`。

- [ ] 为每个 consumer 写一个从冻结评估到原消费者的失败用例：状态提交后进入后续模型上下文；需求影响动机/情绪但不双计；trust 感受不覆盖 trust_baseline；S1/S3 枚举映射保留原分布；N4 不假装支持任意递归；N5 不替代动作前置条件；S7 不改客观结算分。
- [ ] 分批接入登记的消费者，未接通任务返回明确 not-enabled，不创建空壳成功结果。相关状态更新成功不等于模型语义质量验收。
- [ ] 验证待评估期间合法动作继续，不能让全套 S/N 问题串行阻塞 choice。运行新文件及上述引擎/复盘回归，记录结果再提交。

## 阶段二：接入普通模型 / Deep Model 的工具循环

### Task 5：有界多轮协作与提案汇合

**Interfaces:** 复用阶段一 `TypedCognitionRequest/Result/Proposal`；允许的逻辑操作为查询已登记只读能力、请求 Laya choice/score/noul、请求普通模型补充、提交认知/计划提案及报告完成/部分完成。具体内部操作 ID 在原 gateway 任务表登记，不新增公开 WS 协议或另一套模型 HTTP API。

**Files:** 原 coordinator/driver、gateway 和 runtime；Create `backend/tests/test_cognition_model_collaboration.py`。

- [ ] 写失败用例：Deep 读取 noul 结果后继续取证；普通模型可补参数；同目标委托合并；不同目标有界排队；预算耗尽明确 partial；禁止递归 Deep；旧 worker 返回不写状态。
- [ ] 接入协作循环，模型身份与逻辑角色分开配置。Laya 可以选择“当前动作＋Deep 委托”候选，但不能生成任意参数/脚本；不把每个原子动作或每轮工具调用都强制送 Laya。
- [ ] 验证普通模型建议、Deep 当前行动提案只在有效决策窗口进入 L3/L4；已关闭窗口只保留仍有效的认知用途。动作只用实际能力，组合由底座校验；缺必需参数不执行。沿用台词出口检查和 TTS 时效，不改引擎资产。
- [ ] 运行 `python -m pytest -q backend/tests/test_cognition_model_collaboration.py backend/tests/test_cognition_completion_revision.py`；记录有界并发、取消/恢复与 fast 工作继续的证据再提交。

### Task 6：分类型质量、CPU 时延与收口

**Files:** 原 `backend/app/character_agent/evaluation/` 工具及独立证据目录；本规格、计划、总路线及十月差距/进度记录。

- [ ] 在开发测量前登记真实任务、测量起止点、token/队列预算、单题/多题时延与取消率、语义质量标准；正式验收前冻结数值通过线。不得将未定义预算或外推性能判为通过。
- [ ] 用隔离轨迹测试 score 的 ordinal/尺度稳定性及 noul 的概率校准；主观情绪按评价一致性报告，不虚构客观标签；保留 checkpoint/task/criteria/model/context/pins、usage 和原始结果。固定 UUID 双跑是复现证据，不代替质量。
- [ ] 在不启用 CUDA 的条件下验证同一输入缺失、截断、超时、重复、取消、stale 与恢复，及两个模型角色竞争时的下一回合消费。真实引擎/音频未验证时单列，不借后端通过声明 UE/Godot 通过。
- [ ] 仅按实际证据更新任务状态：design-revised → implemented-focused-verified → real-provider-verified → consumer-accepted；缺任何层级则保留对应未完成状态。运行相关 focused/contract 检查，广泛测试仅在变更范围或失败风险要求时执行，不为文档状态机械重跑全库。

## 回退与交接

新增任务按登记维度关闭，保留现有已提交状态、原 choice、原认知引擎及历史 receipt。撤回新增 producer 时显式交回该维度，不双写、不删除事件、不回滚世界。执行阶段沿用现有取消/连续性兜底并记录原因，不能把离线桩或 unknown 当真实模型成功。

历史状态（截至 2026-11-18）：上述任务当时尚未执行。本文件提供后续实施合同与证据要求；此历史记录不代表当前产品实现状态。


**2026-11-25 CPU wire 续验**

固定 checkpoint `1720e3e3357cfe1e281542e223f8273b0890ca34` 运行三个受控样本。N1 明示真命题返回 `0.2673`，明示假命题返回 `0.1444`，S4 fear 五级试行题返回原始期望值 `1.0402`。输入分别 67/68/84 tokens，输出均 0，无截断。S4 未标定且无目标分数。N1 真例暴露偏差，尚不支持信念置信度映射。仅完成实际 wire 与 usage 证据，未写入状态，尚无 typed 原 owner 准入、写回和具名 consumer 证据。原始请求、回包、健康检查及校验脚本见 `F:/cl-laya-evidence/task8-20261125/typed-cpu-60d96bb8/`。


**2026-11-25 typed 协议进展（产品 `f1ce61eb`）**

- 独立 gateway 调用接入 S4 fear/stress_load 和 N1。Pydantic 保留角色、来源、read-set、有效期、原命题和极性。校验分布档位、类型、范围、usage 及截断。试行尺度为五档，provider 输入上限 8192 tokens，输出上限 0。后端当前检查 provider 回报，还缺发送前 tokenizer 包络与真实角色状态来源校验。
- 真实 CPU checkpoint `1720e3e3357cfe1e281542e223f8273b0890ca34` 通过新 gateway 复现 N1 0.2673 / 0.1444、S4 fear 1.0402。输入 67/68/84 tokens，输出均为 0，无截断。明示真例偏差仍待标定。现场输出位于 F:/cl-laya-evidence/task8-20261125/typed-gateway-live/cpu-live/，provider 已退出。
- 12 个协议红测和 2 个预算红测。七文件 168 项通过，compileall 和 diff 检查通过。修改 `backend/app/character_agent/gateway/laya_provider.py`、`backend/app/character_agent/gateway/model_gateway.py`、`backend/app/character_agent/gateway/model_provider.py`、`backend/app/character_agent/models/typed_cognition.py`、`backend/tests/test_laya_typed_cognition_provider.py`。尚未接入持久准入、原 owner 写回及后续三个 S4 消费者。


**Typed 输入预检（2026-11-25，产品 `4334715f`）**

- 修改 `backend/app/character_agent/gateway/laya_provider.py` 与 `backend/tests/test_laya_typed_cognition_provider.py`。配置固定 tokenizer 时，照源 pin 的 question、label 和状态渲染预检完整输入。命题头过长与总序列超限的红测均在发包前修复。无 tokenizer 的直接调用仍按 provider 回包的 usage 校验。
- 五文件 145 项通过，compileall 与 diff 检查通过。日志 F:/cl-laya-evidence/task8-20261125/typed-preflight-{red,green}.log。配置固定真实 tokenizer 的 CPU 三案例复跑成功，进程已退出，原始结果位于 typed-preflight-live/cpu-live/。

**原角色 owner 的版本摘要（产品 `38b21eb0`）**

- `TypedCognitionRequest.read_set` 接受原角色 owner 的 SHA-256 摘要并兼容旧整数 revision。测试以实际 runtime 捕获的版本作为输入，经 gateway 冻结后原样随结果返回。摘要留在宿主，模型只收语义投影。五文件 171 项通过，日志 F:/cl-laya-evidence/task8-20261125/typed-owner-pins-{red,green}.log。待原 owner 接入正式的可见证据选择、提交核验和后续消费者。

**2026-11-25 typed 回包与校准复核**

- 产品 `2d2a161b` 校验 S4 原状态值，`7a67a2f8` 将原值带入 wire 并计入输入预算，`cc0b5333` 按固定 decoder 的四位小数精度校验概率质量和期望值。最后一项 216 个定向回归通过，五份真实 CPU 回包原值重放通过。
- S4 固定 prior fear 为 0.25 的五档合成诊断出现两处期望值倒序。N1 新增六条有真值的合成样本按 0.5 分界全部一致，Brier 0.028694。缺证据样本返回 P(true)=0.0941，另有历史明示真例 0.2673。正式校准、原 owner 写回和三类 S4 消费验收仍开放。记录见 F:/cl-laya-evidence/task8-20261125/ 下的 typed-fear-anchors-7a67a2f8 和 typed-noul-2154d9c8。

- `e4d15667` 冻结证据引用和 read-set，保留 JSON 形状，比较调用前的请求快照与回包。四条红测和 242 项回归通过。原 owner 持久准入、状态写回和三个 S4 消费者仍开放。

- `f5bc93df` 接通台词生成对原 Character owner 动态状态事件的读取，保留缺失和显式零的区别。115 项定向回归通过。S4 来源的生产写回、表现质量与其余消费点仍待验。

- S4 stress_load 固定 prior 0.25 的五条合成 CPU 样本保持期望排序，最高两档仅差 0.0004。该结果和 fear 倒序共同保留为校准诊断，生产写回仍待验证。证据 `F:/cl-laya-evidence/task8-20261125/typed-stress-f5bc93df-retry/cpu-live/`。

- **Task 3 快决策风险消费（产品 `24d569a2`）** 普通感知快通道复用原角色 `dynamic_state_event` 读取，冻结已提交的 fear/stress 并在 Laya choice 指示中用于评价现有候选的主观风险。缺失保持 unknown，显式零保留，其他角色与其他情绪字段不进入该投影。复用原候选与预算检查，新增指示计入 token。六个文件 185 passed、1 skipped，产品 compileall 与 diff --check 通过。真实 CPU 两条请求输入 3939/3886 tokens、输出 0、无截断，均选 observe，原账本各结算 1 单位，SQLite 重开一致。该样本验证传输和结算，行为效果、S4 生产写回和承诺 abort 仍开放。证据位于 `F:/cl-laya-evidence/task8-20261125/task3-risk-cpu/` 和 `F:/cl-laya-evidence/task8-20261125/task3-risk-wire/`。

- **Task 3 串行与并行的风险投影（产品 `bb13226f`）** 串行普通 L2 已提交的 fear/stress 此前未进入后续 Laya 请求。红测复现，原角色状态读取口现由生产 L3 统一使用。已冻结的请求继续按原字节重放。155 项定向通过，compileall 与产品 diff 检查通过。Harness 五项通过，Godot 执行环境延期。执行承诺的 abort 字段现有生产 owner 尚无可信取消窗口、登记的 affect 条件和取消回执，相关实际行为仍待验。


**Task 3 L2 回包幂等重放（产品 `cff0bd60`）** 原 Character owner 在 L2 已冻结或提交、当前进度仍属于 L2 且准入有效时返回相同进度。不同模型或内容仍报冲突。SQLite 重开测试检查零写。185 项定向回归通过。

**Task 3 Typed Laya 提案结构（产品 `5c77ff9b`）** N1/S4 回包绑定冻结请求、任务和 adapter 版本。四条红测覆盖布尔及越界概率、错版本和额外动态状态字段。109 项定向回归通过。adapter 版本来自本地注册值，远端 checkpoint 仍依据独立 CPU 运行证据核对。

**Task 3 Typed Laya 原 owner 提案收据（产品 `bc80b38b`）** 在原有效 L2 生命周期内，Character coordinator 先冻结宿主提交的 N1/S4 请求，再使用同一 session store 的 cognition_stage 事务保存结果。当前只接受父 admission 的单一来源，每个父任务各允许一条 N1 命题及每个登记 S4 维度一条请求。保存原概率、极性、分布与版本证据。177 项定向回归通过，覆盖 SQLite 重开精确重试、错误角色和来源、改题、取消、过期、stale 零写，以及 S4 缺少已提交 prior。N1 端到端测试仅替换 HTTP transport。自动调度、资源结算、领域状态写回及正式校准待完成。

日志位于 F:/cl-laya-evidence/task8-20261125/，文件为 task3-l2-result-retry-{red,green}.log、task3-typed-completion-{red,green}.log 和 task3-typed-receipt-{red,final}.log。compileall 与产品 diff 检查通过。Harness 五项通过，character-agent-execution 因缺 Godot executable 交线 3。


**Task 3 provider 结果准入事务（产品 `882b88fd`）** 原 coordinator 在同一 session transaction 内读取进度、校验冻结 read-set 和原 L2 attention reservation，并持久化结果。红测在进入事务前推进时间线，原实现将 stale 输出持久化为 result_ready。修复后保留原 provider_pending 进度，未新增 effects receipt。88 项定向通过，compileall 与产品 diff 检查通过。改动为 backend/app/character_agent/services/cognition_coordinator.py 和 backend/tests/test_cognition_proposal_ordering.py。证据见 task3-l2-accept-atomic-{red,green}.log。

**Task 3 真实 N1 CPU 到原 owner 收据（产品 `bc80b38b`）** 固定 checkpoint 1720e3e3357cfe1e281542e223f8273b0890ca34，两次真实调用各耗 67、68 个输入 token，输出均为 0，无截断，P(true) 为 0.2673、0.1444。通过受控 L2 父流程发起，SQLite 重开后用原结果重放，零新增领域事件。真实模型的内容标定、自动触发和状态写回仍待完成。原始和离线重放证据在 typed-owner-cpu-bc80b38b/ 与 typed-owner-cpu-replay/，CPU 服务与监听端口已关闭。


**Task 3 S4 维度写回（产品 `48aeecbf`）** 原 L2 提案提交接受宿主显式传入、按 provider 和维度绑定的版本化标尺。仅用符合冻结 read-set 且在有效期内的 S4 收据替换指定维度，其他普通 L2 结论继续由原 owner 处理，合并为原 dynamic_state_event。冻结之后过期的未提交计划零写。SQLite 重开可重放已提交效果。186 项定向回归通过，compileall 与产品 diff 检查通过。改动文件为 backend/app/character_agent/models/typed_cognition.py、backend/app/character_agent/services/cognition_coordinator.py 与 backend/tests/test_typed_cognition_writeback.py。日志 task3-s4-calibrated-owner-{red,final}.log。正式标尺、自动工作准入与台词和承诺消费验收仍开放。

**Task 3 S4 CPU 消费证据（产品 `48aeecbf`）** 固定 checkpoint 1720e3e3357cfe1e281542e223f8273b0890ca34。在两个明确标注的合成场景中，由原 owner 分别应用试行线性标尺 0、0.25、0.5、0.75、1。fear 原始期望 1.7297 写入 0.432425，stress_load 原始期望 1.2089 写入 0.302225，另一维度由普通 L2 夹具保留。SQLite 重开读到同一状态。真实 L3 请求读取修改后的主观风险提示，各输入 2193 tokens，输出为 0，无截断，均返回 defer。本次明确把输入 token 上限临时配置为 8192。两个结果只证明该消费者确实读取 S4 写回，行为效果、自动触发、危急承诺取消及正式量表仍未验收。两组五档受控标尺诊断均保序，fear 后两级间距约 0.13，且此前另组样本有倒序。证据为 typed-owner-s4-882b88fd/ 与 typed-s4-consumer-48aeecbf/。CPU 服务已退出。

**全后端与 Harness 记录** cff0bd60 起跑的全量结果为 10844 passed、1 failed、3 skipped、2 xfailed。失败为 backend/tests/test_population_process_outbox_recovery.py::test_original_owner_outbox_recovers_after_hard_kill[before_done]，Windows 读取已出现的 baseline.json 时返回 PermissionError，未进入恢复断言。原节点在当前 HEAD 定向复跑通过。历史 34 个失败对应 30 个原节点与 4 个现行替代用例均通过。48aeecbf 的 Harness 五个 profile 通过，character-agent-execution 缺 Godot executable，交线 3。证据 backend-cff0bd60.log、outbox-before-done-retry.log、baseline34-cff0bd60-triage.md、harness-48aeecbf-export/。
