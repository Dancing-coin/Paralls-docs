# S1 复杂度评估器：分量等级设计（草案，待用户审核）

> **2026-11-18 状态：`historical / superseded-for-routing / not-implemented`。** 本文保留历史等级讨论和审计，不再作为同步复杂度路由的实施依据。承接至[统一总体规格 §10.1–10.5](../../character-agent/design/fast-thinking-chain.md)和[typed 实施子计划](../../character-agent/plans/typed-cognition-implementation.md)。新 S1 使用新 task revision，负责情境评价；情绪/需求由 S4/S5 承担。本文“事实缺失取 0”、去角色化输入、前置评分和回退手工复杂度的决定不适用于新合同；输入未知保持 unknown。下文历史批准、行号和推算均保留原时点含义。

- 日期：2026-11-17
- 状态：**第八节七项已于 2026-11-17 由用户按倾向批准（见第九节）。** 仍不是实现规格，只讨论"等级描述、映射、失败回退"。不是实现规格，不含任何代码改动。
- 上级：[总路线 §四](../plans/2026-11-11-character-agent-completion-master-roadmap.md)（S1）
- 原始设计依据（已读原文）：`docs/architecture-v2/05-运行时接入/02-Agent接入规格.md` §4.4、`docs/参考快照/角色智能体/分析稿-10月/角色/13-角色能力图谱、认知包络与动态算力设计.md` §7。

标记：**[证实]** 读过原文或代码；**[推断]** 我的判断；**[未核实]** 必须实测后才能依赖。

## 一、从原始设计得到的约束 [证实]

1. 复杂度衡量"这个情形有多难判断"，**与角色无关**。
2. 各分量取值 ∈ [0,1]，**由 L2 的解释结果给出，不由模型自由发挥**。
3. 六项含义：`ambiguity` 证据的模糊程度；`risk` 判断错误的后果严重度；`goal_conflict` 当前目标之间的冲突程度；`actor_count` 涉及的主体数量；`domain_crossing` 跨越的领域数；`causal_distance` 与已知信息的因果距离。
4. 线 1 既有约束：`score` 的输出是概率加权期望，**不得四舍五入冒充 argmax**；输出只作路由输入，不写世界、不替代决策。

## 二、两个与"复用 L3 的 state"不同的设计决定 [推断，需你审核]

**决定 A：S1 的 state 不含角色档案摘要。** L3 的 `choice` 请求带 `effective_profile_summary`；S1 若也带，复杂度就会随角色人格变化，违反约束 1。所以 S1 单独构造 state，只含事实。

**决定 B：S1 的 state 不含 L2 已经给出的 `ambiguity_level` / `risk_level`，也不含 `interpreted_summary`。** 两个原因：
- 这两个等级正是 S1 要取代的手工映射的来源，放进去会变成模型复述它，评估循环自证。
- 三个角色在 Laya 路线下 L2 目前是连续性兜底，`interpreted_summary` 是固定文字 `model cognition unavailable; continuity floor active`，没有信息量 [证实，P1.6 证据]。

S1 的 state 因此改取一手事实（下表）。**这意味着 S1 不依赖 L2 是否真实输出**，这一点同时回答了我之前提的"垃圾进垃圾出"前置：只要事实来源可用，S1 就有意义。

| 分量 | state 里放什么 | 来源（我读过的字段，名称以代码为准，实现时核对） |
|---|---|---|
| ambiguity | 感知事件的通道、来源、`clarity_score`、`certainty_score`、感知摘要原文、最近世界变化与异常 | `CharacterPerceivedEvent`、`snapshot.recent_world_changes`、`snapshot.active_anomalies` |
| risk | 同上，加受约束结果与在场角色 | `snapshot.recent_constraint_results`、`visible_target_refs` |
| goal_conflict | 当前目标组合与阻塞项 | `active_goal_frame.goal_portfolio`、`blockers`（L3 现已构造） |
| causal_distance | 感知事实 + 已召回的相关记忆条目 | `memory`（L3 现有召回结果） |

**[未核实]** 以上字段在各角色真实回合里是否都有值；若某字段为空，该分量如何处理见第五节。

## 三、等级设计

### 3.1 级数：统一 5 级（0–4）

理由 [推断]：总路线已倾向 0–4；已实测的一个 5 级 score 样本给出了分散的分布（各级概率 0.07–0.46），期望值有分辨率 [证实，`laya-verify-20261113/report.md`]。3 级会让期望值只在 0–2 间移动，分辨率更低。**代价：** 等级描述更长，state 与 criteria 的 token 略增。备选：3 级与现有 low/medium/high 对齐，便于对照。

### 3.2 等级描述的写作原则

1. **只描述可观察的情形，不描述感受或建议。**
2. **相邻等级之间只差一个可判别的特征**，且单调递增。
3. **不出现下游用途**：不写 fast/deep、不写"需要更多思考"、不写"应当谨慎"。（与规格 I3 同源：不夹带倾向性措辞。）
4. **不出现角色名、人格词、立场词。**
5. **各等级句子长度、句式尽量对称**，避免模型靠长度猜等级。
6. 语言：**英文**，与现有候选 criteria 保持一致 [推断]。**[未核实]** 中英文描述对 Laya 的影响；正式落地前需做一次中英对照实测，并保留中文对照稿供你审阅。

### 3.3 草案描述（四个分量；`instructions` 是提给模型的问题，`criteria` 按下标 0→4）

**ambiguity**
- instructions：How unclear is the evidence about what is happening in this event?
- 0 The evidence is direct and complete; nothing needed to understand what happened is missing.
- 1 The evidence is mostly direct; one minor detail is missing and it does not change the reading.
- 2 The evidence supports more than one reading, but one reading is clearly better supported.
- 3 The evidence supports several readings about equally, and key details are missing.
- 4 The evidence is fragmentary or contradictory; what happened cannot be established from it.

**risk**
- instructions：How severe would the consequences be for those involved if this event were misjudged?
- 0 There would be no consequence for anyone's safety, position, relationships, or resources.
- 1 There would be a minor inconvenience that is easily reversed.
- 2 There would be a noticeable loss or strain on resources or a relationship, recoverable with effort.
- 3 There would be serious harm to safety, standing, or a relationship, hard to reverse.
- 4 There would be severe or irreversible harm to a person's safety or life, or to something that cannot be replaced.

**goal_conflict**
- instructions：How strongly do the actor's currently active goals conflict with each other in this event?
- 0 Only one goal is active, or every active goal is served by the same action.
- 1 Several goals are active; they compete only for time or attention.
- 2 Two goals favor different actions, and both can still be partly satisfied.
- 3 Two important goals require incompatible actions; serving one sets the other back.
- 4 Central goals are mutually exclusive; any action gives up one of them entirely.

**causal_distance**
- instructions：How many causal steps separate this event from what the actor already knows?
- 0 The event is a direct, expected continuation of something already known.
- 1 One known fact explains the event.
- 2 Explaining the event takes a short chain of two known facts.
- 3 Explaining the event takes a long chain, or a fact the actor does not currently know.
- 4 No known fact connects to the event; its cause lies entirely outside what the actor knows.

**我对这份草案的已知弱点 [推断]：**
- `risk` 的 0–1 级与 2–4 级衡量的是"后果的种类"和"可逆性"两个维度混在一起；若实测发现 Laya 对 2/3 区分不稳，应改为单一维度（只按可逆性）。
- `goal_conflict` 的 state 若没有目标信息（连续性兜底下目标是 `goal_preserve_continuity` 单目标，见 P1.6 证据），恒落在 0 级，这是**合理结果**，不是缺陷。

## 四、映射

- `x = E / 4`，E 为响应 `score`（概率加权期望，0–4），x ∈ [0,1]，**不取整**。
- 四个分量的 x 直接填入 `event_complexity` 对应键；`actor_count`、`domain_crossing` 由确定性计数给出（**另议，本草案不定义**，需单独的计数规则）。
- **不改 `resolve()` 的权重与分档线（0.33 / 0.66）。** 理由：改阈值需要分布证据，而当前没有；先让 S1 产生真实分数，再看 tier 分布，必要时单独提阈值调整。
- **[推断] 已知现象：** 概率加权期望很少接近端点，四个分量全满时最大为 0.70（两个确定性分量为 0），所以 `deep` 仍可能很少出现。这是否可接受要看实测分布，而不是现在定。

## 五、失败与回退

任一情形，**该分量回退到现有手工映射**，并在 `policy.reasons` 记录 `s1_fallback:<原因码>`；不静默：
- HTTP 非 200、超时、响应缺该问题的答案；
- `usage.truncated` 为真或 `state_tokens_dropped > 0`（沿用线 1 规则：所有新增 Laya 请求必须读 `usage.truncated`，为真则拒绝）；
- 该分量所需事实缺失（例如无目标信息）：**不是失败**，按事实缺失处理并记录 `s1_inputs_unavailable:<分量>`，由 Laya 在空证据上评分是不可取的，建议直接取 0 级对应的 x=0 并记录。**[需你确认]**：事实缺失时取 0 还是回退到手工映射？

## 六、验收思路（不是实现，供审核方向）

1. **协议性质（先于语义）**：同请求体三次逐字相同；固定 UUID 重跑 hash 相同；`usage.truncated` 为假。多问题同请求的独立性与顺序效应由 A2 的 M6 给出。
2. **单调性**：构造若干**人工梯度事件**（同一场景只改一个因素，例如逐步增加证据缺失），断言 E 随梯度单调不降。这些是探针输入，明确标注为人工构造，不是评测集，也不拿来证明"语义正确"。
3. **与角色无关**：同一事实对三个角色各发一次，x 应逐字相同（因为 state 不含档案）。
4. **等级描述敏感性**：同一事件，把 criteria 换成中文对照稿，比较 x，报告差异幅度。
5. **tier 分布**：在若干真实回合上记录 S1 前后的 tier 与召回条数。**注意 [证实]：S1 会改变所有角色的召回条数与 Laya 输入，评估必须固定 UUID 并带噪声对照。**
6. **回退路径**：注入 HTTP 错误、截断、缺答案，断言回退到手工映射并记录原因码。

## 七、本草案没有解决、实现规格前必须查清的事 [未核实]

1. **S1 请求放在哪个阶段。** `CognitionPolicy.resolve` 在 `_compile_capability_contracts` 里被调用，属于 L3 准备阶段；运行时用生成器 `yield CognitionRequest(...)` 做异步认知请求。S1 的结果必须在 `resolve` 之前拿到，所以大概率需要一个新的前置 `CognitionRequest`。我没读过这条链路的全部细节。
2. **provider 分支限制。** `model_provider.py` 的 `laya` 分支对非 `l3_planning` 任务直接抛 `ValueError`；S1 需要新增任务种类或扩展该分支。
3. **多个 `score` 同请求**的独立性、顺序效应与大 state 延迟：等 A2 的 M6。
4. **各事实字段在三个角色真实回合里是否有值。**
5. **延迟预算。** 已有数据：单个 score 在小 state 上约 50 ms；`choice` 在约 3875 token state 上 6375 ms（单样本）。S1 的 state 比 L3 小，但未测。

## 八、请你审核的决定

| # | 决定 | 我的倾向 |
|---|---|---|
| 1 | 级数 | 5 级统一（备选 3 级） |
| 2 | criteria 语言 | 英文，并做中英对照实测 |
| 3 | S1 的 state 不含档案摘要、不含 L2 的 `ambiguity_level`/`risk_level`/`interpreted_summary` | 同意 |
| 4 | 事实缺失时该分量取 x=0 并记录，还是回退到手工映射 | 取 0 并记录（但这是你的产品判断） |
| 5 | 不改 `resolve()` 的权重与分档线 | 同意，先看分布 |
| 6 | `risk` 是否拆成单一维度（只按可逆性） | 先按草案实测，不稳再拆 |
| 7 | 等级描述文字本身 | 你审阅，尤其是 `risk` 与 `goal_conflict` |

## 九、用户决定（2026-11-17，"没有意见，按你的倾向来"）

第八节七项全部按"我的倾向"通过：5 级统一；英文 criteria 并做中英对照实测；S1 state 不含档案摘要、不含 L2 的 `ambiguity_level`/`risk_level`/`interpreted_summary`；**事实缺失时该分量取 x=0 并记录 `s1_inputs_unavailable:<分量>`**；不改 `resolve()` 权重与 0.33/0.66 分档线；`risk` 先按草案实测、不稳再拆；等级描述文字按草案进入实测（用户未提出修改）。
**注意：** "批准草案文字进入实测"不等于"文字已验证"。语义是否可分辨只有 Laya 实测能回答，实测前不得宣称等级描述有效。

## 十、第七节第 1 项的查证结果（S1 请求放在哪一步）[证实，读 runtime_loop.py]

- `resolve()` 在 `_compile_capability_contracts` 里被调用，而它是 `L3.prepare_intent_plan` 的**同步内部步骤**（`l3_planner.py:614`）。`prepare_intent_plan` 先于 `yield CognitionRequest("l3_planning", …)` 执行（`runtime_loop.py:4997-4998`、`:5754`）。所以 **S1 的结果必须在 `prepare_intent_plan` 被调用之前拿到**，否则 tier 已经定了。
- `prepare_intent_plan` 在 `runtime_loop.py` 至少有 5 个调用点（`:811`、`:1212`、`:1509`、`:3401`、`:5690`），其中 `yield` L3 请求的生成器至少有两个（`_select_intent_with_continuity_floor` `:4985`、建议路径 `:5745`）。**不是所有调用点都会 yield**，其余是同步准备或只构造请求。
- `_run_with_memory_recall`（`:2373`）可能在"召回被推迟"时用 `memory_override` **重新调用** prepare，所以 `resolve()` 在同一回合内**可能执行多次**。S1 结果必须按回合缓存，不能每次 resolve 都发一次请求。
- **含义：** 合理的做法是在进入 `_run_with_memory_recall` 之前，增加一个前置 `yield CognitionRequest("s1_complexity", …)`，把结果以参数形式传入 `prepare_intent_plan`（新增可选参数，缺省时保持现状）。**这会改动 L3 准备的签名与至少两个生成器，属于对 Owner 侧接缝不明的范围，实现前必须先让 Codex 读清全部 5 个调用点各自走哪条路径、哪些必须带 S1、哪些保持手工映射。** 我没有读完这条链路，**[未核实]**。
- **[未核实]** `cognition_continuation.py` 的 `CognitionRequest`/`PendingCognitionTurn` 机制是否按 `task_kind` 分发；`model_provider.py:89` 对非 `l3_planning` 抛错，需新增任务种类。

## 十一、对第十节的更正与新证据（2026-11-17，读 `s1-wiring-audit-20261117/report.md` 并核对 `runtime_loop.py`、`l3_planner.py`、A2 收口报告）

**更正 1：第十节"S1 必须在 `prepare_intent_plan` 之前"不准确，实际要更早。** [证实，我核对原文]
- 规范事件路径里 policy 在 **L2 之前**就已冻结：`runtime_loop.py:1452-1456` 的 `_freeze_turn_cognition_contract` 调用 `CognitionPolicy.resolve(event_complexity={'ambiguity': 1.0 - snapshot.certainty_score})`；之后 `prepare_intent_plan` 收到已冻结的 envelope+policy，只做校验（`l3_planner.py:720-731`），**不再调用 `resolve()`**。`l3_planner.py:611-619` 那条"ambiguity+risk 手工映射"只在没有传入冻结契约的旧路径（同步 `build_intent_plan` 与其包装）里执行。
- 所以 S1 的接入点是 `_freeze_turn_cognition_contract` 之前，而不是 L3 准备之前。这与决定 B（S1 不依赖 L2 的输出）一致，而且是**必须**的：S1 运行时 L2 还没发生。

**新事实：规范路径上 tier 实际恒为 `fast`。** [证实 + 算术]
- 规范路径 `event_complexity` 只有 `ambiguity = 1.0 - certainty_score`；`certainty_score` 默认 1.0（`models/character_agent_runtime.py:77`），范围 0–1。`resolve()` 里 ambiguity 权重 0.20，故分数 ≤ 0.20 < 0.33，**永远是 fast**（审计确认两处调用都不传 `requested_tier`）。
- 即：当前生产的召回条数与各类输出预算，对所有事件、所有角色都按 fast（recall 4、l2 500、l3 700、dialogue 120 token）。S1 生效后这是一次**全局行为变化**。

**新证据（A2/M6）：S1 的延迟成本由"题目数 × state token 数"决定，合并请求没有收益。** [证实，真实 Laya，固定 UUID，三次逐字相同]
- 在约 3900 token 的 state 上（3 个角色一致）：1 个 score ≈ 6.1 s；2 个 ≈ 11.0 s；4 个 ≈ 23 s；`choice`+4 个 score ≈ 29 s；`choice` 单独 ≈ 6.4 s。input tokens 恰为 state 的 n 倍（3933 / 7867 / 15732），**state 按每题计一次**。
- 同组响应逐字一致；4 个 score 倒序后各题答案不变；加入 score 后 `choice` 的答案与单独 `choice` 逐字相同。**协议层的独立性和无顺序效应在这批占位题上成立**（占位题不代表 S1 语义）。
- **含义：** 四个分量一次请求与四次请求耗时相当；降低成本只有两条路：①缩小 S1 的 state；②减少题目数。
- **[推断，未实测]** 按 token 线性外推（约 1.55 ms/token）：若 S1 state 约 800 token，则 4 题约 5 s。S1 state 的实际大小要等实现后才知道。**[未核实]** 这是 CPU 离线服务的数据，目标部署的硬件未知。

**新事实：Laya 适配器完全不读 `usage`。** [证实，审计 W5] `laya_provider.py:271-280` 构造证据时不含 `usage`，且 `laya_provider.py:59-63` 也限制只支持 `l3_planning`。线 1 的"所有 Laya 请求必须读 `usage.truncated`"规则**目前没有被生产代码执行**，`choice` 也没有。S1 之前或同时必须补上。

**审计给出的接入建议 [采纳其方向，细节待实现规格]：**
1. 在 `_freeze_turn_cognition_contract` 之前 `yield CognitionRequest('s1_complexity', …)`，结果作为 `event_complexity` 传入契约冻结；同一回合内 L2 与 L3 共用这一份 policy。
2. 新增前置 `yield` 的路径：感知事件、自体事件；背景认知与司命需要**持久化阶段**（`cognition_coordinator.py:255-288,400-419`），不能靠生成器 yield 保证崩溃恢复。
3. 同步 `build_intent_plan` 及其包装保持手工映射（无挂起点）。
4. 缓存键 `(actor_id, turn_id, source_event_ref, scorer_revision)`；`_run_with_memory_recall` 最多调用 prepare 两次，重试时 turn 对象不变。
5. 回退写入 `policy.reasons`：它**进入 `policy_digest` 与持久化的冻结 JSON**，但**不进入 `candidate_digest`**（后者只算 universe/presented/pruned/diagnostics）；测试里没有断言 `reasons` 精确元组或字面 `policy_digest`。

**未解决、需用户决定：**
- 范围：S1 第一版是否**只做感知事件与自体事件的临时生成器路径**，持久化阶段（背景/司命）后做？我倾向前者（范围小，风险低），代价是背景/司命回合仍恒 fast。
- 延迟预算：见上，四题×state 大小。
- `actor_count`/`domain_crossing`：审计查到模型里**没有 domain 字段**，`domain_crossing` 没有可直接数的来源；`actor_count` 只能数 `visible_target_refs` 等，且是否有值未核实。

## 十二、用户决定（2026-11-17，"1 和 2 都采纳你的倾向"）

1. **S1 第一版范围：** 只做感知事件与自体事件的临时生成器路径；背景认知与司命（需要持久化阶段）后做，这两类回合第一版仍按现状（恒 fast）。
2. **第一版题目数：** 我把"采纳倾向"理解为**先只评 `ambiguity` 与 `risk` 两题**；`goal_conflict`、`causal_distance` 的等级描述保留在第三节，待第一版的真实 S1 state 大小与延迟实测后再决定是否加入。**这是我对"倾向"的解读，若用户的本意是四题全做，需更正。**
3. **补充（来自 M6）：** 单题延迟 ≈ state token 数 × 约 1.55 ms（推断，3 个角色在 ~3900 token 上一致），所以 S1 state 必须单独瘦身，不得复用 L3 的完整 state。
4. **【2026-11-17 更正】撤回"生产里真实 L2 由哪个 provider 提供"这个问题，它不是 S1 或 A2 的阻塞项。** 依据设计原文（`docs/10月分析/角色/01-角色心智模型与模型驱动运行时设计.md` 的架构图、`02-Laya快循环与快慢思考战斗设计.md` §1）：Laya 是**快思考**，目标是"不等待慢思考"；慢思考由普通模型异步承担，结果经检查后更新状态；图中 `LAYA -.快循环驱动.-> L2/L3` 是**规划能力**（planned），L2 接口尚未落地。当前实现里 L2 是普通回合中先于 L3 的**同步**步骤（`runtime_loop.py:4957`），Laya 适配器只实现 L3 选择（`laya_provider.py:61`）。所以"缺真实 L2"描述的是当前实现的结构，不是 Laya 快循环的验收前提。
   **取而代之的开放问题（设计决定，不阻塞 S1 第一版）：** 近期是否让快循环在不等待 L2 的情况下运行（Laya 直接基于可感知状态与上一次的解释选择动作），L2 改为异步更新？这会改变 Laya state 的组成（目前 `laya_provider._state` 把 L2 的 interpretation 放进 wire）。

## 十三、S1 的位置需随快慢协作设计重新确定（2026-11-17）

读 `02-Agent接入规格` §10.8 发现：设计的路由发生在 L2 **之前**，complexity 必须便宜（§4.2/§10.8），而 §4.4 又写"由 L2 的解释结果给出"，二者不一致（已记入 `2026-11-17-fast-slow-collaboration-design.md` §二）。第一版 S1 的"同步 Laya `score` 作为路由前置"会把 6 s（CPU，约 3900 token）级别的成本直接加在快路径上，**暂不实现**。S1 的位置（同步路由器 / 规则路由+异步 S1 / 只在慢路径）待用户在快慢协作文档 §八 决定后再定。第三节的等级描述与第四、五节的映射与回退仍有效，只是消费方式要随之调整。第十二节的"第一版范围"与"两题"决定暂时搁置。
