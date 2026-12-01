# Laya 角色智能体快慢思考总体规格

- 日期：2026-11-19。
- 状态：`requirements-adopted / overall-design-drafted / two-phase-plan-drafted / attention-contract-proposed / behavior-family-contract-proposed / player-control-evidence-added / sensory-presentation-open / values-open / implementation-in-progress`。
- 性质：总体目标设计；不表示链路、UE 动作底座或 score/noul 已实现。
- `choice/score/noul` 任务、消费者和 wire/认知提交合同见本规格 §10.1–10.5，不再维护单独专项规格。
- 执行计划：[总体两阶段实施计划](../plans/fast-thinking-chain-implementation.md)；typed 子任务计划：[typed cognition plan](../plans/typed-cognition-implementation.md)。
- 证据标记：`[证实]` 当前代码或原文已查；`[推断]` 本规格的工程安排；`[未核实]` 需实现测量或用户继续定值。

## 1. 目标与边界

让一个角色智能体在同一条可重放的心智与执行主链中，接收高频私有输入、快速选择当前可行行动，并持续完成完整理解、情绪与信念更新、目标/策略重估、对话和执行结果学习。角色之间可呈现不同的流体推理、晶体化经验、注意容量和可恢复精力特征；认知工作受角色资源与运行时账本约束，计算可以快慢并行，角色不能因此出现多个互相覆盖的状态写者或动作控制者。

本设计保留 L1 感知、L2 理解与认知更新、L3 意图/方案选择、L4 执行合同和原领域 authority。Laya 是 typed 决策器；普通生成式模型负责生成解释、台词、方案及补充认知；Deep Model 负责完整慢思考。普通与 Deep 是逻辑职责，可以是同一 provider/model 的不同 reasoning effort，也可以是同一系列的不同型号，不要求三套服务。

`[deferred]` 本规格不冻结具体模型厂牌、各角色数值/量表、注意力成本公式、游戏时间恢复率、任务并行上限、最终毫秒 SLO、最终 token 上限、每个动作脚本/动画资产，也不宣称 UE/Godot 动作底座已经收口。上述内容按对应 owner/spec 和真实验收决定。

## 2. 当前与目标

| 能力 | 当前实现 `[current]` | 目标 `[planned]` |
|---|---|---|
| L1 输入 | 有私有感知事件、快照和部分输入整理 | 只做无判断的数据投影；所有合法输入都可唤醒 Laya |
| 普通回合 | `runtime_loop.py` 先发 `l2_reasoning` 请求，再准备 L3；L2 同步等待 | 快速决策与完整认知不互相阻塞；慢提案异步且仍经过 owner 写回 |
| Laya | `laya_provider.py` 限于 `l3_planning` 的 `choice` | 保留 choice；逐步接入登记过的 score/noul 与第二阶段协作循环 |
| L2 能力 | interpretation 可输出摘要、风险/模糊度、belief/social/higher-order/dynamic deltas、goal hints | 全部保留；异步化并增加提案来源、版本、取消、过期和去重 |
| Deep | 有独立的慢目标提案路径；不等于完整 L1-L2-L3-L4 Deep 链路 | 全面慢思考：多轮取证、假设比较、情绪/信念/关系/目标/策略分析、行动提案 |
| 写回 | Character 认知写回、状态、记忆、DeltaLedger 已有部分/主干 | 汇聚所有模型提案，经单一 owner、read-set、expiry 和幂等门提交 |
| 注意/精力 | `dynamic_state.py` 有 vigilance/distraction/stress 等字段；profile 有认知能力层及 effort/token bounds；另有 cognition admission/job 生命周期。没有流体/晶体智力、精力余额、注意容量/负荷的权威合同或 reservation ledger。上述字段、provider 限额与 job admission 不是注意账本 | Profile 稳定能力 + 动态负荷 + owner 的精力/reservation ledger；按登记 task 成本 admission、结算、取消和恢复 |
| 复杂度 tier | `CognitionPolicy.resolve` 当前计算复杂度并可选 fast/balanced/deep tier；本轮核查中 production tier 固定为 `fast`。这是真实现状，不是目标架构 | 移除其快慢分档职责；保留确有用途的 provider budget/policy 校验，但不再由复杂度 tier 决定走快或慢 |
| 动作 | 有语义动作、技能路径、L4 合同及 Godot 局部动作基础；覆盖不完整 | 引擎无关的动作能力合同；UE 与 Godot 各自实现执行/动画 adapter |
| 玩家控制角色 | `cl-laya` 有共享角色底座/控制模式设计；Godot Phase 0.5 有 `CharacterBase` 场景和 human adapter；backend `player_priority_assisted` 会运行感知/推理/规划并把自主命令转成建议 | 玩家控制只改变主动命令来源，不产生 player-only actor；玩家保有主动选择权，角色的身体、私有感知、自动生理/微表现保持连续；辅助建议不能冒充执行 |
| 非视听感知 | `cl-laya` 有嗅觉/触觉/热觉 raw fact 与 candidate percept 通道，L1 可累积角色私有 olfactory/thermal/tactile percept；触觉和热觉有私有输入/快照证据。未发现味觉通道或把这些 percept 呈现给玩家的链路 | 保留角色视角嗅觉/触觉/热觉/味觉感知；把可向玩家公开的结果映射为其可接收的视听/设备提示，且保留权限、来源和不确定性；不得把世界 raw fact 直接泄漏成玩家已知 |
| TTS | 提供方/对白入口已存在一定实现 | 普通模型生成台词；TTS 表达当前状态；检查过期、取消与播放/感知边界 |

从旧架构迁移时，保留的是 L1–L4 职责与领域 owner，改变的是调用和提交顺序：旧普通回合等待本轮完整 L2，再进入 L3；阶段一允许 Laya 基于本轮事实和之前已提交的认知先作选择，完整 L2/Deep 继续分析并提出后续更新；阶段二再增加工具结果返回 Laya 的多步循环。旧 L2 的理解、记忆与状态更新能力不删除，L3 的目标/候选/约束也不删除。

现有 L2 的功能不因快循环而删除。当前“完整 L2 后再 L3/Laya”是同步现状，不是目标顺序；当前慢目标异步路径也不能证明完整 Deep 思考已完成。[证实：`D:/Users/User/Documents/paralls-phase-0-demo/backend/app/character_agent/runtime/runtime_loop.py:4867`；Laya adapter `.../gateway/laya_provider.py:59-63,127`；`CharacterInterpretation` 在 `.../backend/app/models/character_agent_runtime.py:81`]。

注意力相关现状依据 2026-11-18 对 `D:/cl-laya` 的静态核查：`profile/models.py` 有 `cognitive_capability_layer` 与 effort/token limits；`models/dynamic_state.py` 有 vigilance/distraction/stress/affect/tension/motivation；`mind/regulation_projection.py` 的 `attention_stability` 是可选投影，`mental_resource_summary` 为空；AffectEngine、NeedTensionEngine、MindDeltaLedger、认知 admission/progress/job recovery 各自存在。它们不构成精力余额或 reservation ledger。`CharacterDynamicStateStore` 是内存 store，不能据此推断持久账本。实施前需核验可复用的 session event/progress/receipt 的 reader、持久化与恢复合同。

## 3. 核心决定

1. **不设内部快慢分档器。** 不由 L1、复杂度公式或另一套规则先判“该走快/慢”。L1 只投影事实。输入可唤醒 Laya；Laya 在冻结的合法候选中作 typed 选择。
2. **快慢不是互斥模式。** 高速决策和生成式解释/Deep 分析可以重叠。区别是调用耗时、模型深度和工作范围，不是角色脑切到两个互不相干的系统。
3. **高频输入不等于每个原子动作调用模型。** 输入允许唤醒 Laya；已选承诺由动作脚本/状态机/执行器持续推进。局部物理本能不等 Agent。
4. **一次 Laya 决策可同时选立即行动及委托 Deep。** 阶段二再允许 Laya 在有界工具循环中逐步选择已登记操作。普通/Deep 模型不能绕过 Laya 的选择合同或生成任意脚本。
5. **慢思考可全面，但不能越权。** 模型可多轮取证和比较；结果仍是认知、目标或执行提案，世界事实由原 owner 结算。
6. **状态共享同一版本化提交边界。** 不按“快/慢”给写者特权。新输入、取消、重复、迟到及重启均由 source/read-set、expiry、revision、idempotency 控制。
7. **实际动作能力优先于动作设想。** 计划每一步都必须由该 actor、该时刻、该引擎的可用能力投影支持。

## 4. 总体架构与 owner

```mermaid
flowchart LR
  W["World / owner results"] --> L1["L1 private perception + no-judgment input projection"]
  A["Actor body / engine sensors"] --> L1
  L1 --> T["Character turn + frozen context / revisions"]
  T --> LY["Laya typed decision: current action and optional delegation"]
  LY --> L3["L3 lawful candidate and composite validation"]
  L3 --> L4["L4 semantic execution commitment"]
  L4 --> X["Godot or UE action foundation"]
  X --> OW["Existing domain owner / execution receipt"]
  OW --> T
  T --> LM["Ordinary model: interpretation, language, proposal"]
  LY -. bounded async delegation .-> DM["Deep Model: full slow cognition/tool loop"]
  PROF["Profile: fluid reasoning / attention capacity / experience"] --> AR["Attention owner: admission / reservations / settle / recovery"]
  T --> AR
  AR -->|admitted work only| LY
  AR -->|admitted work only| LM
  AR -->|admitted work only| DM
  LM --> P["Typed cognition / goal / action proposals"]
  DM --> P
  P --> WB["Single Character admission + ledger/writeback owner"]
  WB --> T
  AR --> T
  X -. motion / action feedback .-> L1
```

```mermaid
sequenceDiagram
  participant E as Engine / source owner
  participant P as L1 input projection
  participant C as Character coordinator
  participant Y as Laya
  participant G as L3/L4
  participant X as UE/Godot action base
  participant M as Ordinary / Deep model
  participant A as Attention ledger
  participant W as Character writeback owner
  E->>P: admitted event, body or authority feedback
  P->>C: private projected facts + source refs (no route judgment)
  C->>C: freeze turn, prior committed cognition, capabilities and revisions
  C->>A: reserve registered task cost / concurrency
  A-->>C: admitted / queued / rejected by current resources
  C->>Y: admitted typed decision over frozen legal candidates
  Y-->>C: current action + optional Deep delegation
  C->>G: semantic proposal; validate before commitment
  G->>X: action contract / composite plan
  X-->>E: execution and domain receipts; local reaction stays local
  C-)M: admitted ordinary/Deep cognition work from same permitted context
  M-->>C: text or typed state/goal/action proposal with original pins
  M-->>A: task usage/terminal receipt; settle consumed and release unused reservation
  A-->>C: current energy/load revision
  C->>W: validate source, owner, expiry, revision, cancellation and idempotency
  W-->>C: committed revision or explicit rejection; later decisions see accepted state
```

```mermaid
flowchart TD
  IN["permitted percept + memory/profile + current committed state + actual ability projection"] --> FP["frozen input projection and revision pins"]
  PROF["authored capacity / fluid reasoning / skill evidence"] --> ATT["runtime attention admission / reservation / energy ledger"]
  STATE["dynamic affect / tension / unresolved load"] --> ATT
  FP --> ATT
  ATT -->|only admitted work| Y
  ATT -->|only admitted work| M
  Y --> ACT["semantic action + registered target/parameters or delegation"]
  ACT --> VAL["L3/L4 and action-base step admission"]
  VAL --> ENG["engine-local script, Motor, animation and body execution"]
  ENG --> AUTH["domain owner result / execution feedback"]
  M --> PROP["cognition, relationship, need, goal or action proposal"]
  Y --> PROP
  AUTH --> OBS["new private evidence"]
  PROP --> GATE["single owner: source + revision + expiry + duplicate + cancellation"]
  OBS --> GATE
  GATE --> STATE["committed character state / memory / goal revisions"]
  STATE --> FP
  M -->|usage / completion / cancel receipt| ATT
  Y -->|usage / completion / cancel receipt| ATT
  H["hidden facts, model confidence as truth, arbitrary scripts"] -. forbidden .-> FP
  PROP -. cannot settle .-> AUTH
```

## 5. 每次输入的主流程

短上下文按下表投影；这是字段职责合同，具体编码与 token 上限待 CPU/质量测量冻结。完整治理字段仍由宿主保留和执行，不能用删掉校验来压缩输入。

| 信息 | Laya 语义 state | 宿主完整上下文 |
|---|---|---|
| 本轮事实 | 角色许可的新增事件、对象引用、时间关系、位置/距离/遮挡等决策必要事实；缺失明确 unknown | 原 source/evidence refs、权限和原始回执 |
| 既有认知 | 已提交的相关信念/情绪/需求、目标、角色倾向与必要记忆摘要；不等待本轮完整解释 | 完整 state/memory/profile 和各自 revision |
| 当前承诺与能力 | 当前正在做什么、允许的取消/修订、可用语义动作/目标/参数档与公开约束 | 原 commitment、能力投影版本、claims、绑定和校验依据 |
| 候选 | 冻结候选 ID、含义及选择所需区别；委托/工具操作也须有明确定义 | 精确候选映射、schema、参数、操作权限和有效窗口 |
| 技术治理 | 不原样塞入 lease、预算记账、幂等元数据、完整 supervision/policy/envelope；其中影响合法选择的语义条件仍需投影 | turn/job/proposal pins、read-set、expiry、cancel、idempotency、usage 与预算证据全部保留 |

### 阶段一：共享合同，快决策与慢认知并行

1. 引擎/owner 输入经 L1 权限和隐私过滤，形成短上下文投影。投影只整理事实、来源、时效和相关已提交角色状态，不计算复杂度、不替模型解释动机、不挑策略。
2. 原 Character coordinator 冻结 turn/source、前一已提交状态版本、当前可见证据、当前有效动作承诺和本时刻可用动作投影。Laya 不读取隐藏世界状态。
3. 每个合法输入可触发 Laya typed decision。候选可以是：继续/取消/更改当前承诺、已登记语义动作与目标、已登记组合候选，或“立即行动＋启动异步 Deep 委托”的合法组合。Laya 仍只返回受约束输出，不产生自由文本或任意参数。
4. L3/L4 检查能力、参数、目标、资源/claims、权限、前置条件、承诺及 revision，然后交动作底座执行。原承诺仍有效时，普通观察输入不得自动取消或重新播放动作。
5. 完整 L2/普通模型可并行解释事件、提出情绪/信念/社交/高阶信念/动态状态/目标变化；Deep 可承担更长链的取证、假设比较和整体规划。异步不阻塞已合法提交的当前动作。
6. 所有模型输出先成为有来源、有效期、read-set 的提案。单一 Character owner 做准入/幂等/版本校验后才写回；后续输入读取最新成功提交的 revision。陈旧结果保留诊断，不覆盖更新状态。
7. 执行/authority 回执形成新的 L1 可见证据，再驱动下一次输入和决策。

### 阶段二：Laya 进入 Agnes 式工具协作循环

同一运行时链和同一状态 owner 不变。新增有界决策/工具往返：Laya 从登记候选中选择下一步操作；普通/Deep 模型生成该操作允许的解释、台词或分析；只读工具/owner 提供带来源结果；结果返回冻结 loop，Laya 再选择继续取证、调用模型、请求 Deep、采用/修订行动提案或结束当前循环。候选为空、预算耗尽、取消/过期都明确结束或返回 partial，不猜一个成功动作。

阶段二不是“每一步原子动作问 Laya”。原子节奏由脚本/行为树/状态机和专用执行器控制；Laya 介入的是需要新的主观策略选择、脚本/承诺选择或协作循环节点。循环可以在动作承诺期间运行；对动作的修改只能在承诺合同允许的取消/修订窗口进入 L3/L4。

## 6. L1、L2、L3、L4 与三类模型

| 层/角色 | 输入与职责 | 输出和禁止事项 |
|---|---|---|
| L1 感知与投影 | 接受引擎/owner 感知；按角色视角筛隐私；组织流式短上下文、来源与 revision | 证据投影；不做复杂度分类、快慢路由、意图解释或策略选择 |
| L2 理解/认知 | 使用完整生成式认知能力理解事件，更新情绪/需求/信念/记忆/社交/高阶信念/目标提示；可持续受后续事件修订 | typed cognition proposals 与可审计解释；不等于世界 truth |
| L3 选择/规划 | 使用合法候选、角色目标、承诺和可用能力形成当前意图；Laya 可选冻结候选或在阶段二选 loop 操作 | 受约束选择/方案；本地校验权限、能力和硬约束，不替模型创造策略 |
| L4 执行合同 | 把语义 intent 规范为 target、参数、承诺、preconditions、abort/fallback、revision 和 claims | 只发提案/合同；领域事实由原 owner receipt 确定 |
| Laya | CPU 上本地 typed `choice/score/noul`，具体消费者按专项登记 | 不能生成文本、任意 JSON、脚本或世界事实；不存在的输出类型不得假定已接线 |
| 普通生成式模型 | 单步解释补充、关系/情绪推理、台词生成、参数化方案/工具结果解释 | 提案/文本；使用出口审查和 L2/L3/L4 原 owner；不是第二状态 writer |
| Deep Model | 完整慢思考：多轮读证据/调用普通模型、比较假设、修订认知与目标、形成复合行动提案；支持 partial | 受原预算、expiry、可见性、工具 registry 限制；不得递归启动 Deep，不结算领域事实 |

普通/Deep 可以同 provider 不同 model 或同 model 不同 effort；必须把实际 provider/model/reasoning configuration pin 到请求证据。Effort 表示 provider 的计算请求级别，不等于角色流体智力、角色精力或注意占用。角色账本限制工作是否能被启动/继续；provider 实际 CPU/GPU 服务时延独立测量。TTS 不属于第四个思考模型：它将经过出口检查的普通模型文本按稳定 voice profile 合成为音频。

### 6.1 注意力、智力与精力术语

以下资源细化为本轮的 `[proposed]` 设计合同，不代表已实现。

| 概念 | 定义与作用 | 不代表 |
|---|---|---|
| 流体智力（fluid reasoning） | 稳定的陌生问题推理倾向/能力描述；影响新规则归纳、假设比较、跨域推断的质量和可达深度。 | 可用推理 token、provider effort、注意能量或对客观结论正确的保证。 |
| 晶体智力（crystallized competence） | 通过经历、训练和记忆形成的领域知识、熟练动作、战术习惯、情境线索和表达习惯；按具体领域分别积累。 | 单一全局智力分数、任意脚本授权、当前引擎动作一定可用。 |
| 注意容量（attention capacity） | 角色稳定特征中的可同时承载有意识任务和冲突负荷的上限特征。 | 动态剩余精力、CPU 并发槽位或并行任务必定成功。 |
| 认知精力（cognitive energy） | 用于持续有意识认知工作的可消耗、按游戏时间/状态条件恢复的角色资源；与物理 stamina、mana、action points 分账。 | 现实推理服务延迟、模型 token 或世界物理资源。 |
| 活动占用（reserved task load） | 已 admission 的 Laya 主观选择、生成式理解/表达、主动感知、计划比较或 Deep 工作预留的资源与并行名额。由运行时核算。 | 模型自报的“正在思考”，或动作承诺每个 tick 的自动推进。 |
| 环境/未决负荷（ambient cognitive load） | 有证据的未解决事项、冲击输入、冲突情绪/目标形成的额外工作负担；按来源项目追踪，由登记政策影响可承载容量。 | 已消耗精力；每收到一个事件就固定扣点；命中、伤害或可见性事实。 |

**稳定设定 `[proposed]`：** 在现有 `cognitive_capability_layer` 下登记可选、版本化的认知资源/能力合同：流体推理 profile、注意容量特征、最大有意识并行任务数、基础恢复倾向/允许恢复条件、认知 task class 的成本倾向，以及领域经验引用。字段与数值域待定。晶体化能力优先由现有 skill/evidence、记忆及已登记动作路径表示，不另加缺乏证据来源的全局经验分。旧 profile 缺字段保持 unknown/legacy-compatible，不能解释成低能力、零成本或自动化。此设计不授权修改 authored profiles。

稳定特征之间不互相推导：流体推理影响陌生问题的推理质量/可达深度；领域经验决定某个熟悉任务是否能走已验证的低成本路径；注意容量限制同时承载的有意识工作与负荷；精力余额及恢复政策限制工作能持续多久。高流体推理不能凭空增加容量或免费工作，经验不能自动扩大并发，精力充足也不代表善于陌生推理。

**动态认知状态 `[proposed]`：** actor 运行态/账本持有当前精力余额和状态 revision；每项运行中的有意识任务保留 job/source/read-set、任务类别、已预留/消耗/未结算成本、priority、effort/工作预算、started/expiry、cancel generation 和 partial receipt。并行任务数由未终态 reservation 派生，避免模型重复写一个冲突计数。环境负荷按来源分解，引用现有 `unresolved_conflicts`、Affect/Tension、感知冲击和目标冲突；只有 registry policy 可把合格负荷项折算成 capacity demand。当前可用容量从 profile 上限、有效 reservations 和登记负荷得出；它与精力余额分开。精力恢复记录基础恢复政策、当前有效 `recovery_rate_multiplier`、修正来源/有效期及恢复 receipt；倍率是恢复速率输入，不是余额或立即恢复指令。

面向角色状态读取者可提供当前精力、占用/负荷概况、活动任务、有效恢复倍率及恢复阶段的只读动态投影，以便后续决策和表达读取；权威余额、reservation、倍率应用和 receipt 仍属于 attention owner，不交给普通 `CharacterDynamicStateDelta` 或模型自由写入。投影如何持久化或从 session receipts 重建，必须按实际 reader/recovery contract 选定，不把现有内存 dynamic-state store 当作账本。

| 维度 | 唯一 owner 与时间行为 | 超限/缺失语义 |
|---|---|---|
| 稳定能力与任务成本政策 | authored profile/技能/任务 registry 持有；profile revision 进入请求 pins。 | 缺值保持 unknown/未登记，不默认为低能力、免费成本或自动化。 |
| 精力余额 | Character runtime/attention ledger 持有；按已登记游戏时间和状态规则恢复，按认知任务 receipt 结算。 | 不足则拒绝、排队、缩小有界工作或保留 partial；不改动作 authority 资源。 |
| 容量、占用、环境负荷 | ledger 派生 occupied/available load；policy 映射负荷项；concurrent cap 由 profile/runtime 合同执行。 | 容量不足限制新开或继续有意识任务，不阻止运动、本能和有效动作承诺。 |
| 情绪/需求 | AffectEngine、NeedTensionEngine 与原认知 owner 持有有意义/情绪状态；注意政策可读取但不取得写权。 | 同一事件不可双重相加；观察输入不自动产生分析成本。 |
| Provider 计算 | gateway/provider 记录真实 usage、effort 与时延。 | 服务耗时不恢复游戏精力；角色精力不能代理 CPU 延迟。 |

成本量表、task 权重、容量折算、并行上限、恢复率/条件和 profile 标定均为 `[deferred / values-open]`。冻结这些值需要任务轨迹、开发者标注及玩家/专家对照评审；本规格不虚构数字或公式。

### 6.2 认知任务成本与活动分类

**核心原则 `[proposed]`：** owner runtime 的任务 registry 定义每种有意识活动的 `task_class`、基础成本/容量需求、允许 effort/work budget、可暂停/可合并语义、优先级范围、允许熟练度折扣引用、usage/receipt 结算点和验收 consumer。actor runtime 在派发前原子预留资源与并行名额；同一 source/job 幂等。模型可提出需要做的工作或主观负荷，但不能提供折扣、改余额、把工作声明为免费或创建未登记 task class。

任务完成时，以登记的工作收据结算实际消耗并释放未使用预留；取消后已消耗部分不返还，未消耗预留归还；部分结果及已产生的认知事件按 receipt 保留。成本和执行结果跨 session 恢复，不能因 worker 重启重复扣费或重复得到免费工作。计量单位、预留/结算粒度和进程崩溃前尚未结算工作的处置须通过 Task 3 的失败注入测试后冻结。

| 活动 | 注意/精力合同 |
|---|---|
| UE/Godot 强制反应、本能、碰撞与受击局部处理 | `[proposed]` 不等待 Laya/Deep，也不占 agent 有意识任务精力；局部算法可产生需要的结构化反馈。领域 owner 仍结算体力、受击和世界结果。 |
| 已接纳动作承诺的脚本/BT/状态机原子节奏 | 自动执行与动画播放不作为持续思考扣费。角色另行选择策略、监控不确定情势或主动修订承诺时，按其独立 task 记账。 |
| 熟练的晶体化动作/习惯/口癖 | 已登记的自动化规则可用低成本或无需模型/有意识 task 执行；熟练度来源于角色实际技能/evidence，且不得超过当前 action capability projection。未获自动化资格仍按普通认知任务计。 |
| 普通 Laya choice | 每次实际发起的合法决策按 registered `laya_choice` task admission 计费；输入可唤醒调度不等于一定有足够预算执行，也不等于把未发起任务记账。 |
| 完整 L2 解释与 typed score/noul | 按各自认知 task class 记账；只请求有明确 consumer 且输入齐备的任务，不将全部 S/N 题串在每次 choice 前。 |
| 主动感知 | 感知采样/请求与结果分析分开：引擎提供的本地传感本身不自动扣 agent 精力；角色主动决定询问、搜索、检验假设的 task 按注册合同计费。 |
| Deep 多轮分析/计划比较 | 按有界分析 job 和各 work unit 预留/结算；预算或并行超限时暂停、partial 或拒绝新的工作。 |
| 口癖/固定短句、本地模板 | 登记模板命中及播放不调用生成模型，不创建生成任务；实际 TTS/provider 计算单独记服务 usage。 |
| 临场斟酌、生成或改写台词 | 由语义交流意图触发 `dialogue_generation`/必要的解释 task；模型 generation 占用角色认知预算，TTS 计算、音频播放与接收感知分别计其各自系统成本。 |
| 感知事件、情绪/目标冲突、未决事项 | 输入事件只在来源 owner 登记为冲击或冲突后才形成 ambient load；事件到达不自动消耗一次 task。问题被 owner 确认解决、转交长期计划或状态消退时，可释放对应环境负荷；只有实际恢复条件推进精力余额。 |

世界/角色运行时记账、角色主观体验、引擎表现三者分开。Laya 的 `score` 可在真实需要评价“角色主观费力/压迫感”且有 consumer 时形成 L2 主观认知提案，但它不能改变账本、job admission 或 energy debit。首批不增加该 score task：账本已有可验证的成本、容量与负荷来源；若暂时没有面向后续理解/角色表达/复盘的实名 consumer，额外提问只会叠加成本并制造自我反馈循环。后续若建立 consumer，登记为 `[proposed] S8 subjective cognitive effort`，仅进入主观体验/解释，不作为 runtime 记账输入。

恢复按游戏时间和 registry 中的活动状态条件推进，例如低认知负荷间歇、安全休息或睡眠；按游戏 tick 采样、幂等回放。恢复 owner 暴露 `recovery_rate_multiplier` 接缝，供休息/睡眠系统、药物/治疗效果、环境状态等外部系统影响角色当前有效恢复速率。合同为“基础恢复政策 × 当前有效倍率”，外部来源提交带 source/effect ID、actor、有效区间和 revision 的倍率修正；attention owner 校验时效并结算实际余额变化。外部系统不能直接写精力余额、伪造已恢复 receipt，或绕过游戏时间/状态条件。倍率范围、多个来源的组合方式、上限及是否允许暂时抑制恢复仍 `[deferred / values-open]`，须由效果系统与角色资源 owner 共同冻结。

休息、药物或有利环境可使恢复快于基础状态；加速只改变之后有效游戏时间内的恢复速率，不自动补满、返还已消耗任务成本或清除环境/未决负荷。现实模型请求等待、CPU 调度空闲或返回一段分析文本都不自动恢复精力。结论、假设淘汰或把问题交给记忆/长期计划，可以由相应 owner receipt 解除部分未决负荷；思考消耗仍按任务结算，精力恢复另由时间/状态系统完成，模型不能靠输出文字拿回资源。

过载时 runtime 优先拒绝/排队新有意识工作，并按明确优先级暂停低优先任务、保存 partial，或在原任务注册了多个 effort/work 级别时选择资源能支持的级别。这里是资源 admission，不是 Laya 内部快慢分档器，也不按复杂度决定角色“切换脑模式”。流体智力可影响被准入推理的表现，不能越过资源限制或消除工作成本。高优先输入可取消/暂停较低优先 Deep；按 receipt 只退回未消耗预留，保留 partial；取消状态传播到 provider/工具。过期或 read-set 失效的提案不写回。已提交动作承诺、authority receipt 与世界事实不因认知任务取消而回滚。

高速移动只说明自动化路径可释放注意：如果角色晶体化技能、动作合同、执行器及当前能力投影都支持该路径，则脚本可本地持续运行，角色可把注意资源用于其他已准入工作；如果技能陌生、动作未注册或环境要重新作战术判断，模型/运行时不能因“角色智力高”跳过重新选择或动作底座验证。高速速度本身不参与成本公式，也不要求所有角色边高速运动边深思。

### 6.2.1 酒楼战斗中的角色差异

以下是同一遭遇的目标行为推演，不是现有运行证据。设玩家角色 A 在酒楼遇到仇家，智能体角色 B 既可能协助 A，也可能保护自己；四种角色都只能使用当前感知投影、实际动作能力和有效承诺。任何推断都不能把 Laya/模型主观判断变成命中、伤害、遮挡、可见性或他人意图的世界事实。

| 角色组合 | 仇家现身、抬刀时自动与有意识工作 | 高速行动与 Deep 并行 | 过载、整理与恢复后的变化 |
|---|---|---|---|
| 经验丰富、流体推理普通、注意/精力一般 | 若角色对“酒楼近身威胁—护住同伴/退向出口”已有技能/evidence，且动作注册、当前能力投影与脚本均支持，B 可自动执行已熟练的格挡、侧身、呼喊或承诺内的连续节奏。是否转而护 A、是否利用桌椅或窗口仍是需评估的新策略，按 Laya/L2/Deep 各自登记任务计费。 | 可在已承诺动作执行期间处理一项已准入短任务；不能仅凭经验断言可维持多分支 Deep。 | 精力或容量不足时不再开低优先级比较，保留安全承诺/本能，待新证据后再决策。风险已由 owner 解决可释放相应未决负荷；只有经过登记的游戏时间/休息状态才恢复精力。 |
| 经验不足、流体推理强、注意/精力一般 | 没有可自动化的战斗路径时，不获得经验折扣；本地受击反应和已有基础动作仍能运行。有资源时可以较好比较“护 A、挡刀、找出口”等陌生方案，但相应 Laya choice、分析和 Deep work 仍计费，推理强不等于本地动作权限。 | 高速动作由底座继续；是否还能同时进行 Deep 取决于剩余容量、精力、并发名额和该任务注册的工作预算，不由 fluid profile 单独决定。一般资源被占满时 Deep 排队/暂停。 | 过载时保留 partial 与可用证据，减少新分支/新工作；梳理出敌人方位或撤离假设可经 owner receipt 降低未决负荷，但不返还已消耗精力。休息/低负荷时段再按游戏时间恢复。 |
| 经验丰富、流体推理强、容量大且恢复快 | 已有熟练路径可低成本本地执行；面对“仇家封门、A 转向窗口”等新变化，也有较大机会在资源允许时并行分析多个假设、请求 Deep 并更新计划。Deep 输出仍是提案，动作仍需 L3/L4/底座准入。 | 可以边高速执行已登记且自动化的动作边进行 Deep，条件是该动作确实不持续占用有意识任务预算，且 ledger admission 证明尚有容量、精力及并发名额；任何条件不满足就不能假设并行可行。 | 较大容量容纳更多已准入工作，较快恢复只在政策指定的低负荷/休息状态及游戏时间推进时生效。负荷解除与精力恢复分开结算。 |
| 流体推理强，但当前被恐惧、突发冲击或多项未决任务占满 | “强推理”仍在 profile 中，但当前 task reservation 与有来源的 ambient load 可能使 available capacity 为零或精力不足。新 Deep 可被拒绝/排队，低优先 Deep 可暂停并留 partial；局部闪避、碰撞响应、现有动作承诺继续。 | 不能因为角色聪明而在当前过载时继续开 Deep。只有仍有可用资源且该任务获 admission 才并行；快速身体反应不占 agent 有意识任务名额。 | 先由 owner 回执解决/转交部分未决问题或让冲击负荷按已登记政策消退，可释放容量；这不是恢复精力。随后满足休息/低负荷时间条件才恢复精力，再重新 admission。S8 若未来有主观表达 consumer，只能描述主观体验，不能解除账本负荷。 |

这些对比中的“速度更快”只指采用有证据的熟练路径时减少角色认知任务或降低注册成本，不是修改世界模拟速度；“推理更深”只影响已准入任务的推理表现，不豁免资源账本。任何自动化路径必须用角色/领域 evidence、注册任务、动作能力投影和执行回执证明，禁止由模型回答文本现场创造脚本。

### 6.3 与现有认知输出及状态边界

- 流体推理特征不改变 `choice/score/noul` schema，也不提高 belief 的世界真实性。晶体化经验使用 task/skill-specific evidence；只有 policy 明确注册可复用路径时才产生成本折扣或本地自动化。
- `score` 的 S4 可提出 fear/stress 的主观变化；注意账本另以可审计成本记录 task occupation、energy debit 和 release。不能让 S4 自己写 energy；`S8` 暂不启用。
- `noul` 可用于带来源的信念/计划假设；belief uncertainty 不等于注意容量、energy、job 是否运行或世界对象可见。
- L2 的 interpretation、risk/ambiguity、attention targets、belief/social/higher-order/dynamic deltas 和 goal hints 全部保留。attention targets 仍是关注对象，不与注意力资源数值混同。
- L4/action base 持有身体承诺与执行状态；attention ledger 不扣身体 stamina，不取消有效动作，不向世界 authority 提交命中/伤害。
- TTS 只消费出口已审查的表达文本/voice profile。语句的斟酌成本、provider 合成成本、实际播放以及他人听见各由不同 owner 证据表示。

## 7. 动作能力与 UE/Godot 兼容合同

**共同合同是语义动作、来源、目标、参数、承诺和结果；不是共享脚本 API 或动画 clip。** UE 与 Godot 各维护引擎本地执行器、动作脚本、动画绑定、物理与呈现。只有该 actor 当前投影为可用的能力，才可进入 Laya/生成模型候选。

动作底座登记至少四层：

| 层 | 责任 | 模型可见部分 |
|---|---|---|
| 原子/语义能力定义 | action ID/version、语义、target 类型、参数 schema/单位/限制、前置/取消/风险和可组合规则 | ID、含义、允许的参数档和公开条件 |
| Actor×runtime 能力投影 | 根据技能、装备、状态、绑定资产、执行器、权限、场景/设备及 revision 计算实际可调用能力 | 当前可用项、参数取值、阻塞原因（按角色许可投影） |
| 复合方案定义/校验 | 步骤依赖、顺序/并行、resource claims、分支/可取消窗口、已声明 fallback；校验静态组合约束 | 有限的复合候选或已验证的组合计划摘要 |
| 本地执行与回执 | script/state machine/BT 驱动原子节奏；Motor/物理、动画与平台表现；返回 started/progress/completed/failed/cancelled | 语义结果和足以继续规划的可见反馈，不开放 clip/API |

允许底座规则内动态组合已登记能力，不限于预设组合脚本；模型不能生成任意脚本、任意顺序、无限循环、raw pose、clip 名、变换或物理命令。组合只能由能力定义许可的 operators/constraints 构成，计划准入时及每一步开始时均要校验实际可用性。底座可做路径、碰撞、动作节奏等实现级技术调整；改变掩护谁、追谁、撤退等战术目的须由模型选择。

语义示例（合同示意，非已发布 API）：`move_to(destination, gait=run)` 与 `communicate(recipient=A, intent=warn)` 可以并行，只有二者资源 claims 兼容时成立；`move_to(door_side) THEN guard(target=attacker)` 要由真实到达回执满足步骤依赖。若 `guard` 需要不在场的剑，则该能力不能进入当前可用投影。`noul` 对“敌人未发现侧门”的高概率判断不能替代可达性/视线 owner 的事实。

Godot 已有 semantic proposal、claims arbiter、CharacterMotor 与本地动画/asset registry 的基础；其 `CharacterActionAssetDescriptor.validate_phase1` 会拒绝 `atomic_sequence`，资产 descriptor 不能充当复合计划 schema。[证实：`D:/cl-laya/scripts/character/CharacterActionAssetDescriptor.gd`、`ActorActionArbiter.gd`、`CharacterMotor.gd`、`backend/app/character_agent/skills/models.py`、`skills/service.py:402`]。[UE 动作底座基础规格](../../architecture-v2/05-运行时接入/04-UE动作底座规格.md)已经存在；本轮要求的能力投影、动态组合和模型接缝仍须按该线设计补充与实现。总体实施计划先冻结引擎无关合同，再分别接入 UE 和 Godot adapter；不声称现有 Godot pilot 或 UE 文档是完整通用底座的运行证据。

### 7.1 行为资源族与主动/被动合同

**适配结论 `[proposed]`：** 将这些内容并入现有动作能力、动作资产注册和表达模板合同，不新建行为调度器、第二个 L4、第二套 speech lease 或独立状态 writer。`family` 表示资源用途，`activation_mode` 表示该条目的触发方式，两者分开登记：过渡态动作族和过渡态言语族都可含主动/被动条目；强制反应是只能被动触发的本地反应条目。

| 正交字段 | 语义 | 当前/目标边界 |
|---|---|---|
| `family` | `forced_reaction`、`transition_action`、`transition_utterance` 等资源用途分类 | 不代表权限、动作能力或是否消耗模型资源 |
| `activation_mode` | `passive`（事件/身体/交流状态自动触发）或 `active`（由既有决策有意选择/发起） | 必须逐条登记；L1 不判断，Laya 不做族级快慢路由 |
| `effect_class` | `presentation_only`、`formal_gameplay_action`、`active_communication` 或受限 `passive_vocalization` | 决定后续必须复用的正式动作/言语检查和 owner，不由 “transition/passive” 名称决定 |
| `realization` | 语义条目在 UE/Godot/表达层的本地实现与版本引用 | 资产 manifest 管具体 animation/audio/script 引用；不把引擎私有 API 暴露给模型 |

一个行为条目的最小必需字段为：稳定 `entry_id`/`revision`、`family`、`activation_mode`、语义用途、`effect_class`、触发条件/事件类型、允许的源/目标状态、适用与禁止条件、角色绑定引用、可用 realization 引用/引擎支持状态，以及中断/结束结果如何映射回现有合同。可选字段包括 priority、重复/冷却策略、表现变体和角色偏好。已有 L4 action ID/target/params/preconditions/abort/fallback/claims/revisions/commitment、speech lease 的 actor/target/expiry/cancel pins、owner receipt、资产 clip/audio 引用继续沿用；行为条目只引用它们，不复制第二份生命周期或回执 schema。若某类无目标声响无法由现有 speech lease 表示，应扩展原 lease owner 的受限 audience/scope 合同；未扩展前不得绕过 lease 播放。

资源库定义不等于角色拥有该行为。角色档案需显式绑定专属/共享资源及可选偏好；运行时再以档案绑定、skill/evidence、当前状态与承诺、受众/权限、实际能力投影、资源版本和引擎支持共同求可用性。新增或模型生成的动作/言语只能成为待审提案；经内容审核和版本化绑定后才可成为持久行为。此合同不授权本轮修改任何 authored profile、动作/动画/音频资产。

**执行规则 `[proposed]`：**

- `passive` 由本地输入、身体状态、承诺阶段或明确登记的交流状态触发，不调用 Laya/普通/Deep 模型，不消耗角色主动注意力。它仍使用动作仲裁/语音许可，遵守优先级、claims、取消/过期和资源准入；引擎计算、动画、音频合成/播放仍有各自系统成本。
- `active` 由既有 Laya/普通模型决策或已批准的预案有意选择。它复用当前决策的 attention reservation，不为同一承诺中的每个原子衔接、短语或 animation state 额外唤醒一次模型；若要临场判断/构思/改写，则按已有登记 task 计费。
- `transition_action` 若只是起步、收势、恢复姿势或等待小动作等表现衔接，可按当前动作阶段/状态机本地驱动。若会改变位移、朝向、格挡/攻击窗口、碰撞/命中候选、资源、目标、权限或战术结果，必须作为正式语义动作/有效承诺的一部分，经 L3/L4/动作底座和相应领域 owner 结算；不能以“被动”绕过。
- `transition_utterance` 的被动条目只输出审核过的预录音频或受限短模板，不带新命题/策略，也不执行命令、警告、欺骗、承诺、谈判立场或有意影响他人的社交行为。需要模型实时构思内容即转为主动交流；构成有意义言语行为也必须进入主动交流合同。发声、合成、播放、受众听见和理解仍是独立状态。
- `forced_reaction` 必须由 UE/Godot 本地执行器处理，不等模型；实际 gameplay 效果仍需对应正式动作能力、执行合同与 owner receipt。播放/动作结束只证明本地执行阶段，不证明世界结果成立。
- 触发条件不满足、角色未绑定、版本/资产/引擎不支持、权限/受众/lease 缺失、动作 claims 冲突、承诺不允许中断或条目过期时，明确抑制/拒绝并返回原因；禁止静默改用未登记资源。

**实现现状 `[current]`：** `CharacterExecutionContract` 已有 semantic action、承诺时限、前置/中止条件、fallback、claims 与 revision；Godot 已有 `CharacterActor`、`ActorActionArbiter`、动作资产注册和本地动画状态控制；表达链已有 `utterance_templates.v1` 确定性模板、安全检查及 `SpeechLease(actor,target,expiry)`。这些没有共同的 `family/activation_mode/effect_class` 行为条目合同。现有 speech lease 要求 target，不能据此声称非定向身体发声已获许可。UE 动作底座规格仍标为草案且没有 UE 实现证据。静态核查发现 `micro_expression_plan` 有生成端、没有消费端；计划生成不能证明微表情或小动作已实际表现，也不是可关闭门控已生效的证据。

**微表现消费合同 `[required / incomplete]`：** 微表现只有在角色本地 consumer 接收并成功驱动已绑定资源后才算发生。引擎无关条目语义进入对应本地适配器：面部表情由 expression adapter 消费；呼吸、紧绷、颤抖、眼神及小动作由 action/animation adapter 消费。适配器须检查 actor 绑定、资源/引擎支持、当前状态、取消代次与玩家偏好；身体动作复用既有动作仲裁，涉及玩法效果时升级为正式 L4/owner 合同，不得由表现适配器直接改写世界状态。执行结果至少区分 `started`、`completed`、`interrupted`、`suppressed`、`unsupported`，并带 entry、revision 和原因。计划生成、排队或送达都不等同于表现成功。Godot 可作为首个垂直切片；UE 需消费同一语义合同并独立提供运行证据，不以 Godot 结果代替 UE 验收。此合同不表示本轮已实现任何 consumer。

```mermaid
sequenceDiagram
  participant S as Body/input/commitment source
  participant R as Registered entry + runtime eligibility
  participant Y as Existing Laya/model decision
  participant A as Existing action capability/L4/arbiter
  participant P as Existing speech permission/template/TTS path
  participant O as Existing domain owner / receiver perception
  S->>R: event or state transition with source/revision
  alt passive reaction or passive transition
    R->>A: eligible local entry, no model call
  else active action transition
    S->>Y: permitted decision input
    Y->>R: selected registered entry
    R->>A: semantic action or presentation stage
  end
  A-->>O: execution evidence; owner settles gameplay effects
  alt passive utterance
    R->>P: registered non-propositional asset/template, valid permission
  else active communication
    Y->>P: selected speech intent and reviewed content
  end
  P-->>O: synth/playback receipt; receiver perception remains independent
```

图中 registry/runtime eligibility 表示既有注册表和能力/lease 检查的合同接缝，不代表已经实现一个新 dispatcher。Passive 路径绕过的是模型决策，不绕过本地仲裁、表达许可、owner 结算或接收方感知。

### 7.2 玩家控制角色的共享底座与感官边界

**已有设计 `[current design]`：** `cl-laya` 的角色基座统一计划明确：人类控制改变命令来源，不改变角色 actor substrate；玩家角色仍保留私有感知、主观解释、自动表现、生理和保守连续性。玩家/旅人/剧中角色边界设计采用“玩家真实认知回路 + 剧中角色补全回路”，玩家主动控制 L3/L4，系统保留角色化补全。Phase 0.5 的 Godot `CharacterBase.tscn` 已成为玩家场景底座并内含 `CharacterActor`；`HumanControllerAdapter` 标记 human command source。Backend `player_priority_assisted` 则仍运行 perception/reasoning/planning，但把自主命令转成 structured suggestions。它们证明共享底座/玩家优先控制已有设计和基础实现，不证明完整 Phase 1 dual-control 或本快慢思考改造已验收。

这两种边界不能混为一谈：Human local control 是引擎输入来源；`player_priority_assisted` 是 backend cognition policy。采用哪种组合由运行配置和场景决定。任何 agent suggestion 都不能被记录成玩家已接受或动作已执行；玩家有效命令和角色身体状态仍沿既有输入/执行/owner 回执路径。

**感官现状 `[current implementation]`：** 四种非视听通道为嗅觉、触觉、热觉、味觉。`cl-laya` 已有 `OlfactoryFactEmitter`、`TactileFactEmitter`、`ThermalFactEmitter`；fact router 识别相应事实，candidate percept compiler 将 `olfactory_fact`、`tactile_fact`、`thermal_fact` 编成对应 percept channel，L1 snapshot 有 `olfactory_entities`、`tactile_entities`、`thermal_entities`。证据包括 `test_candidate_percept_service.py::test_compile_thermal_fact_to_candidate_percept`、`test_character_agent_runtime_memory_integration.py` 对 `thermal_entities` 的断言，以及触觉进入角色私有输入的 focused test。它们支持前三种通道存在部分事实→角色私有 percept 路径，不证明每个引擎 sensor 已真实采样，也不证明玩家已获得这些感受。当前未发现 taste/gustatory fact family，也未发现把这些 percept 呈现给玩家的 HUD/提示或设备反馈接线。

**目标合同 `[required / incomplete]`：** 角色的私有感知能力不应因 human control 被移除。视听仍由玩家主要通过屏幕/音频直接接收；嗅觉、触觉、热觉、味觉均先按角色身体、位置、能力和证据来源形成角色自己的 percept，再仅把该角色实际能感知且允许呈现的结果映射给玩家。映射必须保留 unknown/模糊/置信度，不可从全局 raw fact 直接泄漏隐藏事实。味觉尚无代码通道；四种非视听感知到玩家的具体呈现方式和 owner 接缝仍待设计与实现。

玩家角色应复用 §7.1 的被动/过渡动作和言语条目合同。玩家明确要求可以关闭自动的小动作/小口癖；关闭设置只抑制对应表现性条目，不能改写身体状态或停用必要身体反应、正式 gameplay action 或玩家主动输入。由于当前 `micro_expression_plan` 尚无消费端，在 consumer 接通前，偏好门控没有可证明的实际效果；设置的粒度、默认值、持久化与网络同步仍待实现决策，不宣称当前已支持关闭。

**证据指针：** `D:/cl-laya/docs/superpowers/plans/2026-06-11-character-base-player-unification-plan.md`（Confirmed Design Decisions）；`D:/cl-laya/docs/reference/phase1-character-agent/08-玩家接管、挂机接管与旅人-角色边界设计.md` §§4–7；`D:/cl-laya/scenes/phase0/CharacterBase.tscn`、`scripts/character/CharacterControlMode.gd`、`scripts/character/HumanControllerAdapter.gd`；`D:/cl-laya/scripts/l1/facts/emitters/ThermalFactEmitter.gd`；`D:/cl-laya/backend/app/services/fact_router.py`、`candidate_percept_service.py`、`backend/app/character_agent/reasoning/l1_perception.py`；`backend/tests/test_candidate_percept_service.py::test_compile_thermal_fact_to_candidate_percept`、`backend/tests/test_character_agent_runtime_memory_integration.py`。代码/计划静态核查，不代表本轮重跑了 runtime。

## 8. 承诺、动作节奏与新输入

L4 action commitment 绑定 semantic intent/action、targets、typed params、commitment window、preconditions、abort conditions、fallback、context/read-set revisions、resource/physics claims、idempotency/causation/correlation。至少支持 admitted → running → completed/failed/cancelled/expired；每一步和外部效果关联原 owner receipt。

新输入不直接重开承诺。动作底座继续已接纳计划中的原子节奏；技术阻塞在声明范围内本地处理，失败/不可达反馈 Laya。攻击、受击等极短本能由 UE/Godot 局部执行器处理，不等待模型。较复杂但可提前建模的本能可以成为 Laya 可选择/委托的算法或脚本计划，不能反过来要求每帧调用模型。

## 9. 认知状态、先后次序与冲突处理

1. 当前输入开始时固定 `turn/source/context_revision` 及当时的已提交认知。Laya 即时选择可并行于普通/Deep 认知请求，但所有选择都注明其基于哪个状态 revision。
2. 模型产出 state proposal，不直接改内存/current state。动态状态使用既有部分字段替换语义，不因输入重复而增量累加；belief/social/goal 保持各自 owner 和来源事件。
3. 状态提案按 actor/字段/命题关联 source event、evidence refs、producer、task/model/schema revision、created/expiry、base read-set、proposal ID。相同来源/任务重试幂等，跨模型重复计算不作为独立证据。
4. 同一 owner 提交时重新检查当前版本。首版严格验证提案声明的全部 read-set；版本过期即拒绝，不自动重基，也不因字段不同而绕过过期检查。一次有效提案内部的相关更新由原 owner 原子提交；同字段冲突要求新评估，不按 HTTP 返回先后覆盖。Deep 不因推理更深天然覆盖新结论。后续如放宽合并，必须另有明确的字段/read-set 合同和测试。
5. 动作已提交后的新认知不回滚已发生动作或 owner receipt。它影响后续动作；若仍在允许取消窗口内，Laya 可提出 cancel/revise，经 L3/L4 和执行 owner 接受后才改变承诺。
6. 纯认知写回走原 Character owner，不假造 L4 身体命令。发言/动作/资源/身体/世界结果仍经过对应执行/authority owner。

其中可无损合并哪些认知字段、持久事件/回放如何复用，是实现前需按现有 store 事务和 read-set 证据逐项落地的合同细节；当前不能假定所有状态更新可任意 merge。

## 10. `choice` / `score` / `noul` 和台词

| 输出 | 总体 consumer | 限制 |
|---|---|---|
| `choice` | L3 选择冻结候选中的 action/target/工具/委托组合 | 不解冻候选、不生成缺失参数、不替代承诺、L4 或 owner receipt |
| `score` | 已登记的 typed cognition consumers：情境/风险/目标评价、动态情绪/压力、需求、关系、主观复盘等 | 保留期望/legend/distribution；不 round 成 argmax，不自动当事实或调用权限 |
| `noul` | 已登记命题消费者：普通信念、意图假设、有限高阶信念、计划前提等 | 原命题/极性/来源与 P(true) 保留；不直接 boolean，不自动当已有 `confidence` 或领域 truth |

任一输入可唤醒 Laya，但不要求每轮都并发全部 score/noul 问题。任务消费者、wire 合同和状态映射见本规格 §10.1–10.5。

普通模型按选择的语义交流意图生成台词；内容先过出口/事实/受众检查，再交现有 TTS adapter；voice profile/情绪表达是受控制的 presentation input。过期、取消或承诺改变时取消/抑制过时对白。TTS 成功只代表合成，不代表播放或接收方听到；真实音频播放与接收感知继续按现有链路证据验收。

### 台词内容的信息量与证据边界

`share_info` 必须传达至少一项具体、对接收者有用、且说话角色有依据的信息。最低可回答“发生了什么、在哪里、针对谁、当前状态、风险或需要”之一；泛化占位句（如“我有一件事要告诉你”）和缺少明确上下文对象的“小心点”不算达标。事实与推断必须区分：推断以“我听见……但还没看清”“我怀疑……”等不确定表达呈现，不能升级为已确认事实。

内容只能来自角色已感知、已提交或获准使用的记忆/推断，并经过接收者资格、隐私和时效校验。没有可分享的实质信息时，不得硬生成 `share_info`；改选其他合法意图或保持沉默。最低验收线是单句含一项具体、可追溯或明确标为推测的信息；质量验收还要检查同一事件下不同角色能依各自证据给出有差异、无矛盾的内容，以及无有效内容时会沉默。不能为追求角色差异而编造事实或建议。

### 10.1 Laya typed 任务登记与消费者

以下是 `score`/`noul` 的实名任务合同。任务消费者是 planned 职责，复用现有 L2 映射、ledger 与原 owner 写回，不要求每个 ID 新建服务。所有新增任务当前均为 `planned / unwired / unverified`。没有题目、来源和实际消费者的任务不启用；任意深度递归高阶心智不由本规格承诺。

| ID | 输出与任务 | 题目/对象来源 | Consumer 与去向 | 旧任务关系 |
|---|---|---|---|---|
| S1 | `score`：情境显著性、主观风险、机会、模糊度 | 许可事件与任务要求的角色上下文 | L2 情境评价提案，供理解、注意和规划；不作为路由器 | v2 替代旧复杂度路由 |
| S2 | `score`：候选方案主观风险/目标贡献 | 冻结合法候选或已校验组合方案 | 方案评估提案供模型比较；不按分数自动执行或删候选 | 候选风险评价 |
| S3 | `score`：目标紧迫度 | 现有目标、证据和角色背景 | 目标评价提案，原目标 owner 决定提交；枚举映射单独登记 | 原紧迫度任务 |
| S4 | `score`：情绪、张力、注意状态 | 当前事件、角色经历/倾向及原状态 | `CharacterDynamicStateDelta` → 原认知写回；首批 `fear`、`stress_load` | 新任务，承接现有动态字段 |
| S5 | `score`：需求压力/满足度 | 事件意义、需求权重、原需求状态 | `NeedTensionDelta` → 既有 need-tension 更新；不伪装为情绪字段 | 新任务，承接需求引擎 |
| S6 | `score`：关系评价 | 指定对象、已有关系、来源事件与时间 | `CharacterSocialDelta` → social-memory；瞬时感受与长期 `trust_baseline` 分开 | 新任务，承接社交更新 |
| S7 | `score`：角色主观复盘 | 本角色可见的行动结果和目标 | 主观评价提案供后续认知；不覆盖证据型 `BehaviorEvaluation` | 新任务，承接反思 |
| N1 | `noul`：普通信念/局面假设 | 事件断言或普通/Deep 模型提出的有来源命题 | 信念评估提案 → knowledge 写回；保留极性、来源和概率含义 | 原信念证据任务 |
| N2 | `noul`：目标可见性的主观判断 | 角色最近感知 | 认知诊断；不得改变 `visible_target_refs` 或候选准入 | 旧诊断用途，非首批 |
| N3 | `noul`：他人陈述可信程度 | 说话者、陈述内容与来源时间 | 信念/社交解释；不等于长期 trust 或已证实事实 | 原社交可信度任务 |
| N4 | `noul`：有限高阶信念 | 明确主体及 meta-belief 命题 | `CharacterHigherOrderDelta` → higher-order memory；不承诺任意递归 | 复用既有有限记录 |
| N5 | `noul`：计划所依赖的假设 | 普通/Deep 模型或登记方案提出的命题 | 计划假设提案，供模型决定取证/改计划；不替代执行前置条件 | 新任务，承接组合计划 |

S1/S4/S5/S6 的主观评价需要相关角色背景，不能沿用旧 S1“所有评估一律去角色化”。与角色无关的证据模糊度若有消费者，应另登记 task/revision，不得和角色感受混成同一题。

S4 的 `CharacterDynamicStateDelta` 是生产/写入接缝，不是行为 consumer。首批 `fear`/`stress_load` 计划由三处读取：后续 `DecisionContext`/Laya choice 对当前合法候选做风险评价；动作承诺 owner 在已登记的 `abort_conditions` 与有效取消窗口内判断是否提出修订；普通模型在台词生成中调整表达强度/节奏但不改变事实或立场。三处均未有证据前，S4 只能标 `writeback-only / consumer-unverified`，不能称为已形成行为闭环。

### 10.2 typed 请求、结果与解码

每个 task 登记 `task_id`/`task_revision`、`output_kind`、语义维度/命题、对象和极性、所需输入与角色可见性、问题/量表文字及语言、checkpoint、consumer、字段白名单、expiry、预算、解码/校准版本、失败码和验收方法。

请求固定 actor/turn/source、evidence refs、原状态/目标/关系 revision、task/schema/model revision、业务创建时间和原始 expiry。题目只能来自登记任务，或普通/Deep 模型提交后经 schema 校验的结构化命题；Laya 本身不生成新命题文本。问题保持中性，不注入期望动作、隐藏事实或预设答案。

`score` 保存原始 legend、probabilities 与期望值；验证有限值、范围和分布，不四舍五入冒充 argmax。0–4 五级只是候选量表；每个维度须有单调且可区分的锚点。只有登记等距编码/映射后才可做 `E/4`，不把所有期望值无条件缩放为情绪值。S1/S3 的旧字符串 consumer 须明确适配并保留分布，不得静默塞进枚举。

`noul` 保存原命题、极性和 `P(true)`，不直接转布尔。`P(true)=0.1` 表示倾向原命题为假，不表示缺少判断；现有 belief `confidence`、状态和模型概率并非天然同义，N1 接线时须登记映射，禁止把高概率自动写为已证实事实。同证据重复推理不能作为独立证据累乘。角色主观信心、命题概率、模型输出不确定性分开记录。

所有 Laya 请求（choice 也包括在内）读取并保留 usage。截断或 dropped state 使该请求结果无效；缺必需 usage/答案、类型错误或值越界时显式拒绝，不以 HTTP 200 作为有效性证据。wire schema 只按真实冻结样本实现。输入缺失、超时或 provider 不可用时保留 unknown/未更新和失败原因；未知不写作 0、low、false。仍有效的已提交状态及 continuity floor 按其原合同工作。

score/noul 不替代 choice，也不直接选最高分行动；不得写生命、体力、命中、伤害、可见性、权限、技能晋升或 authored profile truth。主观疲惫可形成认知提案，但不能扣真实体力。

### 10.3 typed 提案与认知生产权

1. typed 结果先经任务白名单、来源/可见性、expiry、取消、模型/任务版本和相关 read-set 校验，再进入原 Character owner 的 ledger/writeback；现有写回存在不表示新增异步准入已实现。
2. 动态 delta 沿用部分字段替换语义，不因推理次数累加。同 event/task/proposal 重试幂等；Laya、L2、普通模型和 Deep 对同一证据的重复分析不双计情绪或关系影响。
3. 对每个字段/任务登记 producer，复用一个提交入口。接通 S4/S5 维度时，显式交接该维度现有 producer，或登记需求到情绪的有向转换；不得由两路独立覆盖、相加或按返回顺序决胜。
4. 首版严格验证提案声明的全部 read-set，过期即拒绝，不自动 rebase，也不因字段不同绕过校验。Deep 不因模型深度获得覆盖权；需要基于新状态重算时创建新提案和新 pins。
5. 已承诺或执行的动作不因后续认知写回而被追溯改写。认知只影响后续决策；动作变更仅在原承诺取消/修订窗口开放时进入 L3/L4。纯认知写回不伪装成身体动作经过 L4。

### 10.4 typed 能力的两阶段落点

阶段一：保留现有 Laya choice；score/noul 为独立、按需触发的 typed 任务。首批接 S4（`fear`/`stress_load`）和 N1，随后分批接 S5、S1、S3、S6、N3/N4/N5、S2/S7；N2 先保持诊断用途。任务来源、状态映射、原 owner 写回和下一回合消费均须各有测试；不得把整批评分串到每次 choice 之前。

阶段二：score/noul 成为普通/Deep 模型协作循环可选操作。Laya 按登记候选逐步选择 tool/model/task 后读取 typed 结果，可以继续评估、取证或结束；单个高阶循环仍必须受 budget、权限、来源、可见性、取消与 expiry 约束。Deep 可以执行完整慢思考，但不能递归启动 Deep；只读取证不给写权限。阶段二复用同一 typed 合同和 Character owner，不新增状态库或第二写者。

具体文件分工与测试清单见[总体两阶段实施计划](../plans/fast-thinking-chain-implementation.md)。

### 10.5 统一验收要求

各 task 分别验收 schema/usage、解码、来源与可见性、量表单调性/一致性或概率校准、CPU 时延分布、超时、取消/expiry/stale、实际 consumer acceptance、幂等/恢复，以及后续回合是否真的消费了提交状态。情绪人工一致性不等于客观世界真值；Noul 的可核验标签仅用于隔离评测，不得泄漏到角色输入。

必测反例：输入缺失不更新；同事件重评不累加；false 与 unknown 不混；Laya/普通/Deep 不双写；玩家已脱险后迟到 fear proposal 不能覆盖新状态；恢复不重复认知事件；score 不放宽动作准入；typed 工作 pending 时有效动作继续。固定 UUID 双跑可证明复现，不替代质量标准或真实 provider/consumer 验收。

CPU 现有数据覆盖微型输入和约 3900-token 输入的有限点，不能线性外推成预算保证；多题同请求也没有已证实的成本摊薄。先登记 measurement endpoints、语义质量线和负载，再由用户冻结数值 SLO/token/并发通过线。未冻结前只报告测量，不宣称性能已通过。

## 11. 普通回合和酒楼战斗示例

玩家 A 在酒楼遇到仇家并开始战斗；角色 B 是智能体。

| 时点 | Laya /生成模型的职责 | UE/Godot / 底座与 owner 的职责 |
|---|---|---|
| 仇家出现或玩家发话等输入 | L1 投影 B 实际看见/听到的对象、距离、遮挡、A 的许可可见状态、B 当前承诺和实际能力。Laya 可选择掩护 A、呼叫、撤至合法位置、继续原动作，或同时委托 Deep 分析 | 感知来源负责可见/可听证据；底座编译当前能做的语义能力及目标 |
| 敌人抬刀 | 若需战术重选，Laya 在冻结合法候选中选择掩护/防守/撤离；主观风险可按需 score | 近身受击/闪避反应由局部执行器立即处理；动作脚本控制预备、判定窗、恢复，不逐原子问 Laya |
| B 决定移至门侧并提醒 A | Laya 选“门侧掩护＋委托 Deep 检查撤离路径”；普通模型可生成提醒台词；方案列出 `move THEN guard` 与可并行 warning | 底座按能力合同执行路径与动作并提供回执；TTS 播放必须过检查，移动/语音并行需 claims 许可 |
| A 突然改从窗口离开 | 新输入唤醒 Laya；它可以提出换位/停止掩护。Deep 可继续给走廊和敌人行为分析；旧结果按版本检查 | 已有动作保持承诺直到授权取消/窗口；到达结果不是由模型声明 |
| B 看见敌人追 A | `noul` 可以评估“敌人在追 A”；`score` 可提出 fear/stress/relief 更新；普通模型解释 A 的行为 | 所见追逐仍是感知证据，生命/体力/命中仍由领域 owner；Character owner 幂等提交状态 |
| A 脱险 | 新证据触发释然/策略更新提案；Deep 的旧“危险仍迫近”分析若基于老 revision 则 stale | 释放动作 claims/完成 receipt；后续回合使用新状态。

所有动作替换均受实际能力与当前 revision 限制；没有“破桌掩护”能力就不能执行，Deep 也不能用文字模拟成功。

### 11.1 被动动作与过渡态行为推演

以下逐项验证资源类别与主动/被动模式的区别。条目假设已审核并有版本，是否能实际运行仍以角色绑定、当前能力/lease 和引擎支持为准。

| 场景 | 触发/选择与模型、注意力 | 执行路径与证据 | 不得视为成功的情况 |
|---|---|---|---|
| 1. B 遭受仇家攻击，触发强制动作 | 输入/身体 owner 提供攻击或受击事实；UE/Godot 本地执行器依被动反应条目和当前身体/动作约束触发，不等 Laya/模型，不占主动注意力。若反应需要新的战术判断，另发普通输入唤醒后续决策。 | 经本地动作仲裁、已注册能力和有效承诺/取消条件；回传 accepted/active/interrupted 等执行状态。实际命中、伤害、格挡结果仍需物理证据与领域 owner receipt。 | 动画播完、闪避姿势出现或模型预测到攻击，都不能证明攻击已躲开、伤害已发生/未发生或目标可见。 |
| 2. 主要动作间执行被动过渡动作 | 如格挡承诺进入 `recovery` 后自动回到恢复姿势，按阶段/状态机本地触发，不做新的策略选择、不调用模型、不增加注意力任务。 | 作为当前承诺的 `presentation_only` 阶段由本地动画状态机实现；沿用原动作实例和中断结果。 | 若该姿势改变碰撞、格挡窗口或移动能力，它就不再是纯表现过渡，须按场景 8 接正式动作合同。 |
| 3. B 主动选择过渡动作表现 | Laya 在一次有效决策中有意选择“转身面向 A 后进入戒备”等已登记条目，或当前 action commitment 已含该衔接；不为每个原子过渡另调模型。若选择需要分析/斟酌，使用该决策的 attention reservation。 | 纯表现效果沿现有承诺执行；若条目语义含 gameplay 效果，则候选和参数须作为正式 action/commitment 交 L3/L4，再由底座执行。 | Laya 仅选择不存在的 entry、引擎无实现、条件失效或 claims 冲突时，不能用相似动画冒充已执行。 |
| 4. B 因疼痛、惊吓或用力发出短声 | 只有对应 body/owner 状态事件或已登记身体状态条件可触发被动 vocalization；选用预录声或受限模板，不等待模型、不占主动注意力。 | 经登记资源与适用范围播放；需要受众范围的音频仍走原 speech permission/lease owner，播放和接收方听见分别记录。 | 任意角色状态估算、模型文本、没有有效发声资源/许可或过期事件不能触发；音频播放不证明任何人听见或理解。 |
| 5. B 自动应声或使用预设短语 | 只有直接呼唤等精确登记条件，且响应属于无新命题的简短确认/习惯短语时，被动触发；不调用 Laya/生成模型，不占主动注意力。 | 使用已审核短语/预录音频；确认目标、audience scope 和 lease 有效后输出。接收方是否听到由其私有感知判断。 | “我知道侧门无人”这类命题、战术承诺或需判断是否透露信息的内容不属于自动应声；无 target/scope 时现有 target-bound lease 不许可输出。 |
| 6. B 主动警告 A、下令或临场组织台词 | Laya/既有普通或 Deep 协作流程有意选择交流语义；临场生成/改写按 dialogue/analysis task 计入注意力预算。不得从 passive utterance 入口发起。 | 使用现有交流候选、内容/事实/受众审查、speech lease、TTS 和播放路径；必要时关联动作 commitment 与 claims。回执区分提案、文本通过、合成、播放、听见、理解。 | 台词文本通过、TTS 成功或声波播放都不能证明命令被执行、A 听懂/相信或社交意图达成；缺事实/权限/有效 lease 时不输出。 |
| 7. 新输入或状态变化使被动表现被抑制 | 新受击、承诺取消、目标离开、状态不再匹配、受众失效或条目过期时，runtime 重新校验 trigger/revision/cancel generation；无需再调用模型决定“不要播”。 | 未启动则抑制；已启动且可中断则通过原 action/speech cancellation contract 中断并记 status；不可逆的已播放片段只保留实际播放事实。 | 旧 trigger、旧 target 或已取消 lease 不能继续启动新表现；取消不删除已经发生的动作/声音/owner 事实。 |
| 8. 过渡动作可能影响战术结果 | 发现条目会改变步位、格挡/攻击时窗、碰撞、资源或目标时，在设计/准入阶段分类为 gameplay action，而非运行时从 passive 临时升级。新的策略选择由 Laya/合法模型决策发起并计费。 | 正式语义 action、当前 capability projection、L4 commitment、动作仲裁和领域 owner receipt 形成完整路径；transition 表现只能作为其中的实现阶段。 | 不可因名称含 `transition`/`passive`、动画 marker 或本地动作完成而跳过权限、物理证据、领域结算或回执。 |

## 12. 时延、负载与调度

用户定的目标是 CPU，且快思考响应速度以“人类快思考”作方向；目前没有被用户批准的毫秒数，也没有最终计时边界。故本规格不虚构阈值或 token 上限。

待冻结的度量至少分开：`input received → Laya decision ready`、`input received → L4/action-base accepted`、`commitment start`；TTS/首段音频单独计，不混入战术决策数值。每项需报 p50/p95/p99、冷启动/热运行、固定 checkpoint、CPU/内存、state token 数、队列等待、单请求题数和截断/取消率。先以 CPU 实际扫描测输入长度与时延，不以两个已知样本线性外推质量或预算。

运行证据位于宿主侧 `laya_evidence.measurement`，时间值使用同一进程的 monotonic ns；字段为 `input_received_monotonic_ns`、`decision_ready_monotonic_ns`、`l4_accepted_monotonic_ns`、`commitment_started_monotonic_ns`、`queue_wait_ms`、`state_tokens`、`usage`、`cold_start`、`model`、`checkpoint_revision`、`device`、`provider_latency_ms`。当前 provider 可提供决策完成时点、provider latency、checkpoint 和响应中明确返回的 usage/model/queue/device/cold-start；仅 pinned tokenizer 可产生 state token 数。输入到达、L4 接受和承诺启动由 runtime/原 L4 owner 补齐，不能用模型响应时点或 producer/game clock 代替。任何 provider/运行时未报告的字段保持 null；此 measurement 不进入 Laya 语义 state，也不作为未校准质量门槛。

可执行原则：输入唤醒事件具备有界 admission；相同角色/来源的可合并重复工作合并、不可覆盖的事件保留；每 actor 至少保证已提交动作的执行与高频 Laya 决策不被 Deep worker 占满。具体上限、SLO 和“什么时候丢弃或合并输入”仍为 `[未核实 / 待定值]`，在冻结前不得宣称快思考达标。

## 13. 异常、取消、升级与降级

| 情况 | 目标行为 |
|---|---|
| Laya 超时/不可用/截断 | 不接受半截或空 choice；保留当前有效承诺与局部本能；走既有可观测 continuity floor/错误回执，不谎报模型认知 |
| 战术选择质量低或尚未验证 | 保留当前有效动作承诺和 UE/脚本本地反应；质量证据不足时，只允许经过宿主能力、事实、风险和可撤销性校验的低风险可撤销动作进入受限执行。高风险、不可逆或会破坏现有承诺的战术变更须补足相关证据或完成更完整分析，再由原 owner 接纳。不得仅凭未校准的 `p_max`/熵决定风险级别或动作准入；没有有效承诺时的保守行为另需按玩法合同定义 |
| 普通模型失败 | 当前动作不因台词失败而失败；对白不播放；需要参数时等待补齐/留待下一合法决策，不提交不完整动作 |
| Deep 预算用尽/失败 | 回传 partial/failed 与已支持的证据；不自动把部分分析说成定论；已提交动作继续 |
| 输入冲突/旧状态返回 | 原 read-set/revision 不匹配则 stale/reject；新状态不被迟到 Deep 覆盖 |
| 当前动作局部执行失败 | 回传 typed failure；只执行合同已声明 fallback，策略改变再由 Laya 决定 |

### 快路径质量不足时的产品策略（用户已决定，2026-11-20）

2026-11-19 CPU 消融扫描使用固定 A2 三角色、固定候选和 criteria。按扫描交接中的判据，char_a/b/c 的完整 L0 都已触发质量塌陷条件（至少归一化熵高于 0.95）；没有一个共同的短 state 档能对三角色同时通过。char_b 的 L2 与 char_c 的 L3/L4 是孤立通过点，不能据此冻结通用 token 上限。原始请求、响应、指标和限制见仓库外 [扫描报告](F:/cl-laya-evidence/laya-state-scan-20261119/report.md)。

因此这次扫描不能证明“删字段导致质量塌陷”，因为完整 L0 基线本身就未达到扫描阈值；它只说明模型分布/选择对输入变化敏感，不证明长 state 正确，也不证明增加 state 必然改善质量。用户决定采用分级连续性策略：保留有效承诺和本地身体反应；质量证据不足时，只有经宿主合同确认低风险且可撤销的动作可进入受限执行，高风险、不可逆或会破坏承诺的战术变更须补充能改变判断的证据，或等待更完整分析。`p_max`、熵和与 L0 一致率是扫描观察量，不是校准置信度，也不能单独作为自动动作门槛。扩大 state 只针对可能改变决策的缺失信息，并须在带可审查选择标准的同一场景评测中验证；不得把背景字段堆量等同质量提升。没有有效承诺时的保守行为、安全/风险/可撤销的游戏语义、正式质量通过线及进入更完整分析的触发条件仍需在对应 owner/评测任务中冻结。当前代码没有统一动作承诺读取/保持 owner，也没有风险分类合同；Task 1 当前 host-side 单一 quality gate 只是临时框架，Task 3/4 必须将其改为有证据、可审计的分级准入，不能把文档决策误报为运行时已实现。
| 输入高频重复 | 依同一 event/source/proposal id 合并或去重；不得重复写压力、信念事件、发言或动作 |
| 强制身体反应 | 本地执行器立即处理并产生反馈；模型不会在反应闭环上阻塞 |

升级不再是“复杂度公式命中 slow tier”的模式切换。新错误证据、重复失败、假设冲突、目标张力、跨时段分析需求可以作为普通输入/提案唤醒 Laya；Laya 在合法候选中选择立即处理或委托 Deep。有哪些触发器与观察窗口仍需结合产品场景登记，不引入隐藏规则路由。

## 14. 当前差距和范围映射

| 接缝 | 当前证据 | 目标改动边界 |
|---|---|---|
| 普通回合顺序 | `runtime_loop.py:4867` 等待 `l2_reasoning` 后继续 | 现有 turn/context 保留；形成 Laya 即时决策和 L2/Deep 异步提案的可恢复并行阶段 |
| Laya provider | `laya_provider.py:59-63,127` 仅 choice/l3；`model_provider.py:89-90` 非 L3 拒绝 | 注册 score/noul 与 phase2 loop task schema；读 usage；不混淆生成式 output validator |
| cognition state | `CharacterInterpretation`、`CharacterDynamicState`、belief/social/higher-order models、DeltaLedger/writeback 存在 | 统一 proposal pins、single-writer、任务生产权交接、异步过期/取消、冲突政策和 recovery receipts |
| Deep model | 有 `goal_proposal_trigger` 一类异步慢目标路径，不是完整多工具 Deep | 复用原 provider slots/coordinator/session，允许只读取证、普通模型调用、多轮分析和 bounded partial |
| 动作合同 | `CharacterExecutionContract` 已有 semantic action、commitment、preconditions/abort/fallback、revision/claims；Godot 有局部 Motor/anim/registry | 冻结 cross-runtime capability projection 与 composite schema；UE base spec 和 Godot adapter closure 分开实施 |
| 玩家控制底座 | `cl-laya` 有 player/actor shared-substrate 设计；Phase 0.5 `CharacterBase`/human adapter 存在；backend assisted mode 会产建议并抑制自主命令 | 将 human/agent/assisted 控制权与同一角色能力、身体和感知合同对齐；单独验收 player override、suggestion 与执行回执，不能把旧 Phase 0.5 证据当 Phase 1 完成 |
| 角色非视听感知 | 嗅觉/触觉/热觉 emitter、candidate percept 与 L1 channel 存在部分通路；味觉及玩家呈现未发现 | 补足味觉及玩家可感知的投影；按 actor-local evidence、权限、unknown/置信度逐段验收，内部 percept 不等于玩家收到反馈 |
| TTS / speech | 生成、提供方、percept 链路存在局部实现；产品闭环还有待验收项 | 普通模型文本、受控表达和实际播放/接收回执分开 |
| 行为资源族 | L4 action contract、Godot action registry/arbiter/animation state、`utterance_templates.v1` 各自存在；统一 `family/activation_mode/effect_class` 与角色绑定未定义 | 被动强制反应、主动/被动 transition entries 分别投影至现有能力/表达路径； gameplay effects 仍走 L4/owner |
| 微表现生成与消费 | `micro_expression_plan` 有生成、无消费；不能证明表现发生或可关闭 | 接通面部与动作/动画 consumers，提供真实执行回执后再验收偏好门控；presentation-only 不改玩法状态 |
| 玩家关闭自动表现 | 未发现偏好配置或 runtime gate；当前又没有微表现 consumer，因此无实际表现可由该 gate 抑制 | 将偏好接到 §7.1 条目资格检查和 consumer；关闭舒适性小动作/口癖不改身体事实或正式动作，按 Task 6/8 验收 |
| Passive speech permission | `SpeechLease` 当前绑定 actor、target、request、expiry；模板 composer 与内容安全已存在 | 为无明确 target 的被动 vocalization 定义受限 audience/scope 与取消 pins，或抑制该条目；不做无 lease 播放旁路 |
| 运维验收 | 既有 CPU 延迟点只覆盖微型与约 3900-token 输入；score/noul 生产消费者无完整证据 | 固定 UUID/revision、分类质量/时延/恢复/双引擎逐项验收；不能用协议探针代替 |
| 注意资源接缝 | Profile 能力层、动态压力/注意相关字段、Affect/Need 引擎、admission/job 生命周期分别存在；无角色精力余额、reservation/settlement/recovery ledger；可选注意稳定性投影和空 mental resource summary 不是资源合同 | Profile schema、dynamic projection、task cost registry、唯一资源 owner、session receipt/recovery reader、S4/S8 边界与 replay；先盘点持久 reader，不能把内存 dynamic store 当账本 |
| 复杂度与资源准入 | `CognitionPolicy.resolve` 有复杂度计算和 fast/balanced/deep tier 选择；现有普通生产 tier 当前固定 fast。它不是注意力 ledger，也不是目标架构的路由器 | 移除 tier 路由职责；独立 admission 只裁定登记工作能否启动/继续，不裁定角色要走快脑或慢脑 |

本表的快慢链路/动作基线为 2026-11-18 静态核查，依据 `D:/Users/User/Documents/paralls-phase-0-demo` 普通回合代码及 `D:/cl-laya` action model；玩家底座与感知行于 2026-11-19 对 `D:/cl-laya` 补充静态核查。均未在本轮重跑 runtime。产品实施目标为 `D:/cl-laya`，Task 1 开工前须在该工作区刷新实现映射，不默认两仓状态相同。参考材料：[01 心智设计](../../参考快照/角色智能体/分析稿-10月/角色/01-角色心智模型与模型驱动运行时设计.md)、[02 快循环](../../参考快照/角色智能体/分析稿-10月/角色/02-Laya快循环与快慢思考战斗设计.md)、[11 动作承诺](../../参考快照/角色智能体/分析稿-10月/角色/11-跨玩法动作承诺协议设计.md)、[07 感知](../../参考快照/角色智能体/分析稿-10月/角色/07-传统游戏AI感知与Boss战思考模式设计.md)、[08 L1-L4](../../参考快照/角色智能体/分析稿-10月/角色/08-游戏AI启发下L1-L4架构增强设计.md)、[12 ThoughtMode](../../参考快照/角色智能体/分析稿-10月/角色/12-传统游戏AI与ThoughtMode设计.md)、[Agent 接入规格](../../architecture-v2/05-运行时接入/02-Agent接入规格.md)、[UE 动作底座规格](../../architecture-v2/05-运行时接入/04-UE动作底座规格.md)、Godot [动作底座当前状态参考快照](../../参考快照/角色智能体/动作底座-Godot实现/说明文档/character-action-foundation-current-state.md) 和[已登记动作族投影参考快照](../../参考快照/角色智能体/动作底座-Godot实现/规格/2026-10-22-registered-action-family-projection.md)（均只读、历史快照）。这些均为来源，不以历史分析稿自动覆盖新边界。

## 15. 总体验收门

1. **普通输入/连续输入：** 每个有效 input 可以唤醒 Laya；低频与高频输入都不丢有效 source；同事件去重；普通回合不必等完整 Deep 才产生可执行 action。
2. **L2 保留：** 原 L2 能力矩阵逐项有 typed consumer 和回归证据；心智理解、情绪、信念、社交、高阶信念、动态状态和目标提示不因 fast path 丢失。
3. **并行/先后：** 人工控制 slow worker pending 时，合法 fast action 与本地本能仍能前进；迟到、取消、重复、旧 revision 零新增写；最终状态回放与单 owner receipt 一致。
4. **注意资源与恢复：** profile 稳定能力、只读动态投影、task reservation、ambient load、energy debit/recovery 各有唯一 owner 和可回放 receipt；未知 task 不免费，负荷释放不返还已消耗精力，provider wait/模型文本不恢复精力。
5. **工具循环：** Laya 可以逐步选择已登记的 Laya/ordinary/Deep/read-only tool/action candidates；参数不完整、空候选、预算耗尽和 recursive Deep 均明确拒绝/结束。
6. **动作底座：** 同一语义 proposal 在 Godot 与 UE 的 capability/parameter contract 可解释；各端不支持的能力不进入候选；复合步骤依赖、claims、实际执行结果和 fallback 有 contract tests 与 runtime evidence；脚本/动画是本地 realization。
7. **主观认知：** `score/noul` 各有实名 consumer、来源、时间、revision、校准/质量指标；unknown/false/low 可区分；没有输出直接改世界事实或权限。
8. **表达与回执：** 台词出口检查、TTS 时效、播放和接收方 L1 perception 分开验收；不把合成音频说成已听见。
9. **性能：** 在用户批准 latency boundary/数值线后，以目标 CPU 和正式 state token 包络测试分布；此前只记录测量，不声明符合“人类快思考”。

## 16. 待定值与实现拆分

必须继续讨论/测量：快决策 latency start/end 与数字通过线；输入投影字段/token 上限；CPU 冷启动/热启动和多 actor 容量；Laya 每输入 admission、合并/去重和 outstanding Deep 数；精确 Deep 工具集与每项预算；外部恢复倍率的范围、来源组合/上限与效果时效；各动作承诺默认值以及两引擎的接口细节。各项缺省保持未定，不阻断总体架构边界或阶段顺序。

本规格接受的实现顺序见总体两阶段计划。所有 `[planned]` 项在相应独立证据通过前都保持未验收。
