# 角色动作底座：设计初衷、实现偏离与对 UE 的含义（研究稿）

- 日期：2026-11-11
- 性质：只读研究；不授权实现，不修改 Godot 仓库
- 证据来源仓库：`D:/cl-laya`（分支 `character-line/laya-completion`），下文路径均相对该根；UE 上位约束在本仓库 `docs/architecture-v2/05-运行时接入/`
- 证据记法：`文件:行` 或 `文档 §章节`。没读到或没核实的，写"未核实"。

---

## 0. 读了什么、没读什么

| 类别 | 已读 | 部分读 / 只看结构 | 未读 |
|---|---|---|---|
| 09-14 主 spec 与 4 个子 spec | 全文 | — | — |
| 09-28 系列完成 spec、09-29 退役收口 spec、10-02 统一动作库 spec | 全文 | — | — |
| 06-12 unification / control-locomotion | 全文 | — | — |
| 06-12 runtime-boundary | 1–580 行 | 580–636（Phase 1 FACS/Binder 兼容段） | — |
| 06-15 architecture-optimization | 全文 | — | — |
| 06-05 player-root-motion | 1–60 行 + 标题 | 其余为旧根运动调参 | — |
| plans | 09-29 退役计划 Task 5/6 全文、Task 结构 | 其他同名 plan 只看文件存在 | 09-14 各子 plan 正文未读 |
| docs/9月分析 4 份 | 统一底座与 Replica 退出、streetdemo 修订、通用化方案 1–350/430–710、统一动作库讨论 1–150 + 标题 | 统一动作库讨论 150–768 | — |
| docs/10月分析 | 规格07、规格16、角色/11、审查/09 全文；动作工作流/01 1–90 + 标题；角色/06 仅关键句 | — | 动作工作流/00-README、AGENTS.md 只看行数 |
| docs/character | action-foundation-series-status、current-state、final-convergence-target 11–160、actor-architecture 120–209、action-asset-interface 1–60 | control-chain 只看标题 | — |
| UE 上位约束 | 01-UE接入规格、03-移动执行层选型标尺全文；02-Agent接入规格 §1、§7 | 02 其余章节只看标题 | — |
| 代码 | CharacterMotor、MotionContributionComposer、ActorActionArbiter、ResourceClaimScheduler、CharacterControlIntent、CharacterControllerPort、ContinuousControlLease、PhysicsContactEvidence、CanonicalSkeletonProfile、MotionRetargeter 30–165、RoleAnimationController 50–125、CharacterActor 268–490 / 987–1085 / 1473–1495、StreetCombatCoordinator 85–160 / 234–245、embodied_interaction.py 70–370、character_execution.py 28–117 / 340–384 | CharacterEmbodimentAssetRegistry 仅 grep 函数表 | RootMotionSampler 正文、CharacterRuntimeState、CharacterIntentFrame、IntentProposal |

---

## Q1 设计目的：要解决什么、不解决什么

### 1.1 要解决的问题（按出现顺序）

1. **防止"身体物种分裂"**。06-12 unification 的问题陈述：仓库有滑回 player body / NPC body / agent body / presentation body 四种运行时物种的风险，"That drift would break the intended project direction where every dramatic character is an embodied actor and only the command source changes"（`2026-06-12-character-actor-unification-design.md` §Problem，5–12 行）。核心决定："Human control changes the command source, not the actor substrate."（同文 §Umbrella Decision 25 行；runtime-boundary §Core Decision 50 行；06-15 §Core Decisions 1）。
2. **防止三类泄漏**。runtime-boundary §Problem："future work can easily leak cognition into Godot, leak frame-perfect physical assumptions into backend logic, or preserve special-case player/NPC body paths"（`2026-06-12-character-actor-runtime-boundary-design.md:17`）。
3. **位移真相的唯一归属**。06-15 §Problem 列出的漂移风险之一是 "presentation-owned movement truth"（06-15 26–29 行）；control-locomotion 目标是 "motor ownership is unambiguous / animation follows physics rather than replacing it"（`...control-and-locomotion-design.md:18-21`）。
4. **外部资产可接入而不污染运行时**。09-14 主 spec：第一里程碑"deliberately asset-driven: external rigged models and animations are imported, qualified, retargeted, and played through one shared actor runtime"（09-14 主 spec §Purpose 14–17 行）。06-15 §Core Decisions 5："Asset Generalization Must Be Explicit"。
5. **把"动画/接触时机"和"世界真相"之间的缺口闭上**。ESM 子 spec §Purpose："It closes the gap between animation/contact timing and world truth."（ESM 子 spec 14–15 行）
6. **多动作并发时有确定的仲裁**。current-state 记录的已确认缺陷第 2 条："The parallel-state concept has no single coordinator defining priority, occupancy, cancellation, death override, or same-frame write order."（`character-action-foundation-current-state.md:344-345`）。主 spec 因此设 Arbiter "single owner of admission, canonical resource claims, preemption, cancellation, queueing, and recovery"（09-14 主 spec §Actor Action Arbitration 257–259 行）。

### 1.2 明确不解决的问题

| 不解决 | 证据 |
|---|---|
| 世界真相 / 伤害 / 库存结算（交给 ESM/Gameplay/Composite） | 09-14 主 spec §Non-Negotiable Ownership 70–71 行；物理子 spec §Purpose 16–18 行 |
| 多人物理权威、回滚、原始姿态复制（Mode C） | 连接子 spec §Mode C 34–38、§Physical Authority Gate 190–193；主 spec 538–541 |
| 任意 RigidBody 场景的确定性 / 逐位回放 | 主 spec 404–408、592–595；物理子 spec §Replay 200–204 |
| 动画内容制作、完整武器系统、连招库 | 主 spec §Explicit Deferrals 842–849 |
| 运行时通用 IK、运行时未经验证的重定向 | 10-02 spec §7.3；规格16 §1 `[deferred]` |
| 角色认知（"Godot does not become the character brain"） | runtime-boundary 557–562 行 |

### 1.3 为什么要这几层、各层不变量

| 层 | 为什么存在（原文） | 不变量（必须永远成立） | 证据 |
|---|---|---|---|
| **CharacterActor（唯一宿主）** | "the actor remains the local embodiment host. The brain-side source of commands may differ, but the body, interaction, presentation, and authority path must converge" | ① 所有角色（traveler / agent_player / npc）是同一宿主；② 切换控制源时保留"same actor body / same visible role / same role state / same equipment-skeleton-binding / same authority path"；③ 宿主是编排器，不是事实 owner | unification 34 行；06-15 §Switching Rule 218–224；9 月通用化 §2.3A（要求收敛为编排器） |
| **ControllerPort** | "stop PlayerShell, agent output consumers, and harness/program entry points from each inventing separate direct actor mutation paths" | ① 是 human/agent/program 唯一长期入口族；② 来源差异只允许体现在 control mode、adapter、policy arbitration；③ 禁止 player-only body、agent-only embodiment path、harness-only direct mutation | final-convergence-target §ControllerPort Role 75–88、§Unification Rule 138–154 |
| **ActorActionArbiter** | 并发动作缺"single coordinator" | ① 唯一 admission/claim/preemption/cancel/queue/recovery owner；② Locomotion/Combat/Interaction/Status 是提案源，"not four competing body FSMs"；③ 优先级永不覆盖物理资源冲突，"never … two final writers for one channel"；④ 每 tick 产出唯一 `CharacterIntentFrame`，"Downstream components cannot replace it with a second frame in the same tick" | 主 spec 257–264、196–199 |
| **MotionContributionComposer** | 把 locomotion / root / impulse / correction 多源候选合成一条命令 | ① 每 tick 产出**一条**确定性、已限幅的 `PhysicsMotionCommand`；② 固定合成顺序；③ 冲量按 action_instance_id 稳定排序；④ root delta 绝不 `global_position +=`，只转成速度/扫掠候选交给 Motor；⑤ 不能为 `root_translation` / `physics_body` 造第二个最终写者 | 主 spec 379–386；物理子 spec 94–104 |
| **CharacterMotor** | "physics remains authoritative for locomotion displacement" | 唯一 velocity / gravity / collision / facing / world displacement / `move_and_slide()` owner；产出碰撞后的 `PhysicsContactEvidence(T)`，`local_only=true` | 主 spec 69；物理子 spec §Ownership 22–33、126–134；control-locomotion §CharacterMotor Ownership |
| **RoleAnimationController** | 9 月 pilot 发现 Skin 和 controller 双重 lock/recovery | 唯一动画状态 / lock / hold / cancel / recovery owner；动作结束后恢复到"当前有效 locomotion，而不是固定回 idle"；不写身体、不结算 | 09-28 spec §2、阶段 3 退出条件 175–177；9 月通用化 §4.2 表 |

### 1.4 三个"为什么"的直接回答

**为什么 Player / Agent / Program 走同一入口？**
- 原文理由是"物种不分裂"：控制源只是 adapter 差异，身体/表现/权威路径必须收敛（unification 34 行；final-convergence-target 138–154）。
- 第二个理由是**控制权切换**：断线时 traveler 从 human 切到 agent、npc 被接管、回放用 program——切换时身体、角色状态、装备绑定和 authority path 必须不变（06-15 §Switching Rule 211–224）。只有同一入口才可能"切源不换身"。
- 第三个理由是**公平**："Agent target_id is a request, not authority … prevents both player and agent from interacting through walls"（runtime-boundary 399–423）。同一入口意味着同一可行性闸门，不给任何一方特权。
- 09-28 的验收把它写成可检验的"行为等价"：同一 intent 对三种来源产生一致的 locomotion state / action state / facing / velocity / lock-recovery / Motor command（09-28 spec §6.2）。

**为什么位移只有 Motor 一个写者？**
- 位移是碰撞、接地、支撑、接触证据的来源。若动画、场景、Agent 都能写位置，就产生不了可信的 `PhysicsContactEvidence`，也无法做"同一 tick marker + 证据"的对齐（主 spec §Tick Ordering 第 6–7 步）。
- 它也是"表现跟随物理"的前提：control-locomotion 的帧序是 Motor 先算、再发布 `CharacterMotionState`、表现消费状态（control-locomotion §Per-Frame Order 159–176："This order ensures that presentation follows motor state rather than raw input guesses"）。
- 退役 spec 把"双写、双 Motor、双 animation owner"列为 hard failure（09-29 spec §8）。

**为什么本地表现完成不能代替 authority 结果？**
- ESM 子 spec："Local animation completion, a contact marker, or a positive collider flag is never a settlement result. The authority may reject an attempt even when the local animation looked correct."（ESM 子 spec §Settlement Pipeline 131–133）
- 规格07 §2："必须区分 intent、request、execution、result；本地表现完成不能代替 authority result。"角色/11 §4 把四者定义为"我想做什么 / 是否被执行层接受 / 身体做到哪一步 / authority 最终确认的结果"。
- 联网时客户端证据只是 advisory telemetry，"A client cannot manufacture an ESM hit … by sending a positive collider flag"（主 spec 419–423）。
- 后端 `CharacterExecutionFeedback` 把 `animation_completed` 与 `authority_receipt_ref` 分成两个字段（`backend/app/character_agent/models/character_execution.py:344-361`），是这条原则在合同里的落点。

---

## Q2 设计目的 vs Godot 实现细节（分层表）

| 层 | 设计目的 | Godot 实现 | UE 里应满足的"合同" | 备注 |
|---|---|---|---|---|
| 来源适配 / ControllerPort | 多源归一、源可切换、不给任何源直写身体 | `CharacterControllerPort.gd`（静态函数）、`CharacterControlIntent.gd`（Dictionary） | 一个语义意图入口；带 `source_kind` 与 control mode；输入是移动方向/步态/姿态/动作 id/目标，不含 Transform/骨骼；入口可被外部完全驱动 | `SOURCE_KINDS` 含 `compatibility`（`CharacterControlIntent.gd:10`）是迁移残留，UE 不需要 |
| 意图摘要 | 可关联、可回放 | `hash()` 63 位（`CharacterControlIntent.gd:61-62`） | 跨语言稳定摘要（sha256 或规范化 JSON 摘要） | 已知事实 3；GDScript `hash` 不可在 C++/Python 复现，不应照搬 |
| 本地 tick | 仲裁、证据、尝试的同一时间坐标 | `Engine.get_physics_frames()` | 动作底座自有的单调 `physics_tick`（固定步长）；与世界时钟（WRK）分离 | 见 Q6 对 H7 的说明 |
| 控制租约 | 连续控制可过期、可暂停、按 revision 恢复 | `ContinuousControlLease`，每帧新建，revision 恒 0（`ContinuousControlLease.gd:6-18`；`CharacterActor.gd:1033-1040`） | 租约有 revision、有到期、停止续租即失效；动作 drive/replace locomotion 时租约暂停而非丢弃 | 设计见物理子 spec §Root Motion And Locomotion 177–179；Godot 实现是退化形式 |
| Arbiter | 每 tick 唯一 IntentFrame、claim 冲突确定性裁决 | `ActorActionArbiter.resolve` + `ResourceClaimScheduler.decide`（只有 accept/queue/reject） | 每角色每 tick 一个仲裁结果；canonical claim 词表；确定性排序键；抢占/取消/死亡覆盖/恢复 | UE 侧 GAS/Ability/Montage 若自行启动动作，即第二个仲裁者 |
| Composer | 多源 → 一条限幅命令 | `MotionContributionComposer.compose`（静态） | 一条命令/角色/tick，含 desired velocity、root delta、impulse、correction、facing、consumption token、source digest；固定合成顺序与限幅 | — |
| Motor | 唯一身体写者 + 碰撞证据源 | `CharacterBody3D.move_and_slide()` | 唯一位移/碰撞/根运动消费组件；拒绝过期与重复命令；回传碰撞后状态与接触证据 | 可由 AGLS 的移动组件或自研实现，只要满足合同 |
| 动画控制 | 唯一动画状态/锁/恢复 owner；表现跟随运动状态 | `RoleAnimationController`（AnimationTree 状态机、0.18s 交叉淡入） | 动画系统只消费语义状态；锁/恢复唯一 owner；Montage/AnimNotify 只产生 marker 观察，不产生玩法事件 | — |
| marker / 证据 | marker 是候选，不是接触；同 tick 与 Motor 证据合并成 ActionAttempt | `PhysicsContactEvidence.create/join_same_tick`；街战用射线 | marker 观察带 tick 与 action_instance_id；接触证据来自身体执行层/传感器；有界、`local_only` | UE 的 AnimNotify 时间轴与物理子步不同步，需要适配层把 notify 归到 tick |
| ActionAttempt / AuthorityResult | 本地动作 → 权威后果的唯一桥 | `backend/app/models/embodied_interaction.py:88-197` | 引擎无关的语义 schema；幂等键、expected revisions、canonical payload 排除 `submitted_at`；结果 committed/rejected/unknown | 与 v2 的 Command/Receipt 合同需要对齐（见 Q7） |
| 资产 | 语义 id 稳定；骨架/clip 可替换并经资格化 | `CharacterEmbodimentAssetRegistry`、manifest JSON、`res://` 路径 | 版本化 SkeletonProfile + MotionLibrary + package binding（带 revision）+ qualification report；fail-closed | `res://` 路径、Godot AnimationLibrary 资源格式、三套骨词表都是实现细节 |
| 运行模式 | 分清"本地具身 + 语义权威"与"物理权威" | Mode B 启用、Mode C 禁用 | 显式声明：执行宿主、执行模式、提交 owner 三个字段（v2 01 §三"不存在 hybrid"） | 见 Q7：v2 允许 UE 承载 authoritative Owner，这改变了 Godot 时期的前提 |

---

## Q3 动作生命周期与回传

### 3.1 各对象的设计意图

| 对象 | 意图 | 关键字段 / 规则 | 证据 |
|---|---|---|---|
| `CharacterExecutionContract` | 后端 → 引擎的**语义承诺**；只说"想做什么、对谁、在什么 revision 下"，禁止任何身体/世界字段 | 递归禁止 `move_local / facing / gait / pose / velocity / transform / animation / clip / result / authority_result / controller_source …` | `character_execution.py:32-79`；规格07 §2 |
| `ActionAttempt` | 一个动作实例在一个接触点上的**权威请求**；"a proposal until authority settlement commits" | `attempt_id / action_instance_id / semantic_action_id / target_refs / contact_marker_id / physics_tick / physics_evidence_refs / physics_evidence_digest / authority_route(esm|gameplay|composite) / expected_revisions / idempotency_key / connection_epoch / client_sequence`；禁止 `damage / hit / ammo / pose / transform / velocity / raw_clip_filename`；`submitted_at` 不进 canonical payload；32 KiB、各列表上限 | `embodied_interaction.py:77-171`；ESM 子 spec §ActionAttempt Contract |
| `AuthorityResult` | 权威回执；只有它能更新 `CharacterRuntimeState` 投影 | `outcome ∈ committed/rejected/unknown`、`transaction_id`、`resulting_revisions`、`failed_stage`、`recovery_action`；`unknown` 时必须用**原幂等键**查询，不得换键重试 | `embodied_interaction.py:180-197`；ESM 子 spec 135–157 |
| `LocalExecutionOutcome` | ESM 交互（ArchiveDoor 类）路径上的**本地执行观察**，"auditable but cannot assert world truth" | 绑定 `controller_grant_id`、一次性 `outcome_nonce`、`connection_epoch`、`terminal_sequence`；含 contact/object/body 观察 | `embodied_interaction.py:347-383` |
| `PhysicsContactEvidence` | Motor/传感器的本地临时证据 | `physics_tick / body_revision / action_instance_id / contact_marker_id / collider_refs / contact_points / motion_command_digest / local_only:true`；超限丢弃不截断 | 物理子 spec 106–134；`PhysicsContactEvidence.gd:3-20` |
| `CharacterExecutionFeedback` | 生命周期回传，与承诺分离 | `lifecycle ∈ queued/accepted/startup/active/recovery/completed/interrupted/failed/blocked/cancelled/expired`；`animation_completed` 与 `authority_receipt_ref` 分列 | `character_execution.py:344-361`；角色/11 §4 |

注意：`LocalExecutionOutcome`/`EmbodiedActionRequest`（grant + nonce 路线）与 `ActionAttempt`（marker + 接触证据路线）是**两条并存的协议**。主 spec 要求 coordinator "maps ActionAttempt to the existing EmbodiedActionRequest … rather than introducing a second protocol"（主 spec 481–483），current-state 承认 embodied 结算仍是 Phase 0 兼容路径（current-state 332–336）。见 Q5。

### 3.2 引擎要回传什么、后端怎么用

| 回传 | 何时 | 后端用途 | 证据 |
|---|---|---|---|
| `ActionAttempt`（含 marker + 证据摘要） | 在 contact marker 所在 tick，与同 tick Motor 证据合并后 | 路由到 ESM/Gameplay/Composite，重验目标 revision、范围、占用、状态，再提交或拒绝 | 主 spec §Tick Ordering 第 7 步；ESM 子 spec §Settlement Pipeline |
| 生命周期反馈（queued…completed/interrupted/failed/blocked） | 阶段变化时 | 进入 EmbodiedEpisode → L1 私有证据 → L3 重规划 | 规格07 §3.1 图、§5；runtime-boundary §Command Lifecycle Feedback |
| 失败原因（`target_not_reacquired`、`out_of_range` …） | 本地可行性失败时 | 更新 L2 不确定性 | runtime-boundary 473–519、455 行 |
| 语义事实（到达、注意到、空间访问） | 语义点 | L1 事实 | `CharacterActor.gd` `_emit_arrival_fact`、`_emit_actor_notice_fact`（函数表 765–792 行） |
| 姿态快照 `street_combat_pose` | 发攻击尝试的同一 tick | 后端用于范围重验 | `StreetCombatCoordinator.gd:51-57, 105-107` |

### 3.3 physics_tick 与 contact marker 的对齐要求

- 固定物理 tick 是唯一模拟时钟，渲染帧只读快照（主 spec §Tick Ordering 346–348）。
- 第 4 步：执行器推进并"record marker observations with the same tick and action-instance identity; a presentation marker alone is not a contact"。
- 第 7 步：Motor 产出 `PhysicsContactEvidence(T)` 后，在**同一 tick 的结算边界**把 marker 与证据合成 `ActionAttempt(T)`；不需要物理证据的 marker 可以在观察后直接发（主 spec 360–364；资产子 spec 263–266）。
- 第 8 步：T 之后收到的结果"never retroactively re-run the completed tick"。
- 失败表：有 marker 无物理支撑 → attempt 带 failed/uncertain 证据，由权威重验；有接触无有效 marker → 只是证据，不发 attempt（物理子 spec §Failure Semantics 189–190）。
- marker 时间以秒存储，"time-based, not inferred from a fixed frame number"（资产子 spec 规则 15）。

### 3.4 "不逐帧入账"

- Godot 时期的设计：`CharacterMotionState` "is the Godot-local movement result for the current frame, not backend world truth"（control-locomotion 180 行）；Gameplay 投影不能用来重建身体运动，身体快照也不是游戏事件（连接子 spec 121–122）；Mode B 下没有身体流。
- v2 上位约束把它写成硬规则：Actor 坐标、骨骼变换、动画状态、物理速度、UI 数值"绝对不能每帧写账"；"位置 step（近场）语义点提交，不逐帧"；判据是"若某个量在两次语义提交点之间变化多次但语义不变，它不该每帧入账"（01-UE接入规格 §五）。验收 U8。
- 两者一致：Godot 设计从未让后端逐帧接收位置事实；`street_combat_pose` 只在攻击尝试时发一次，作为重验输入而非事实。

---

## Q4 资产与骨架

### 4.1 设计目的

| 部件 | 目的 | 证据 |
|---|---|---|
| canonical skeleton | 让"语义骨骼 ID"成为运行时资源 ID，外部骨名只留在 mapping；允许复杂 authoring rig，只要 deform→canonical 映射完整 | 资产子 spec §Authoring rig 64–87、§Canonical Skeleton 167–201；主 spec 699–701 |
| qualification | 在构建/导入期证明安全；运行时只吃已登记 profile，"must not inspect arbitrary tracks and decide at play time"；报告是构建产物，"Runtime does not infer missing claims from animation curves" | 资产子 spec 60–62、373–374、规则 24 |
| realization profile | 同一语义动作可有多种实现（native/derived upper body、full-body exclusive、drive_locomotion、additive）；选择是本地资格化决定 | 资产子 spec 316–319 |
| MotionLibrary | 一个骨架标准绑定一个主动作库，减少数据重复；`shared_library → retargeted_library → package_native → declared fallback` 的解析顺序 | 10-02 spec §4.2、§8.1；9 月动作库讨论 28–32 |
| retarget | 构建期/缓存，可重复（cache key 含 solver 版本）；失败不注册；"不在游戏关键帧中临时生成未经验证的骨骼轨道" | 10-02 spec §7 |
| package binding | 角色身份、语义 id、owner route 稳定；GLB/骨架/库/clip/marker 是**带独立 revision**的可替换绑定；动作开始时固定 revision，终态后才生效；失败保留旧绑定 | 审查/09 §2、§5；规格07 §11；规格16 §7 |

### 4.2 "骨架可替换而语义动作 id 不变"如何保证

1. 业务层只按 `semantic_action_id` 请求；Agent/INF/网络"do not select raw clip names or send bone poses"（资产子 spec 316–319；10-02 spec §1 设计原则第 1 条）。
2. `CharacterExecutionContract` 递归禁止 `clip / animation / raw_animation / pose`（`character_execution.py:32-79`），从合同层面堵住上游绕过。
3. Registry 按 `package_id + semantic_action_id + claims` 解析 realization（10-02 spec §8.1）；数字索引只能作缓存（09-28 spec 阶段 5）。
4. "动作名称相同不是兼容证明；复制 GLB 轨道也不是重定向完成证明"（10-02 spec §9）；skeleton profile 版本变化必须重新资格化（10-02 spec §4.1）。
5. 角色差异只能来自 manifest / mapping / body profile / motion style / realization profile / capability，不能来自 `if package_id == …`（9 月通用化 §8.3）。

**当前缺口**：第 6 条"binding revision + 动作固定 revision"在审查/09 中是 `[planned]`，"当前所查 binding/manifest 没有统一独立 binding revision"（审查/09 §5 表第 4 行）。所以"可替换"目前只在静态合同层成立，运行时替换事务未实现。

### 4.3 "UE 骨架直接注册为新骨架配置"是否允许

**允许，设计本身预留了这条路**：
- 10-02 spec §9 兼容矩阵："骨架拓扑不同但可建立稳定 canonical mapping → 独立 profile + 共享语义目录"；"任何新增骨架标准都必须复用本 spec 的 profile、library、realization 和证据契约"（§12）。
- AD 工作流 01 §2.4："一个项目可以注册多个中介骨架"；§2.1 "未注册或结构不确定的标准必须为 `unknown`，不得自动归入某个 humanoid Profile"。
- 9 月通用化 §6.2："极端差异 → 独立 skeleton profile 或独立动作族"。

**必须满足的条件**（从上述文档归纳）：
1. 新 profile（例如 `ue.metahuman.v1`、`ue.manny.v1`）有稳定 ID、版本、canonical bone 映射、层级摘要、rest pose、单位、前向/上向、root motion 规则、挂点（10-02 spec §4.1；AD 01 §2.1）。
2. 前向轴只有一处定义。Godot 现状 `humanoid.v1.json` 写 `+Z`、包 manifest 写 `-z` 加 `visual_yaw_degrees: 180`（已知事实 3），而 06-12 unification 要求端到端一个前向约定（§Shared Input And Facing Invariant）、9 月退出方案要求"若某个 GLB 确实需要修正，将其写入 manifest/binding profile，而不是散落在场景节点"（9 月退出方案 Task 6）。UE 端应在 profile 上一次性声明。
3. UE 现成动画以 `package_native`（该 profile 原生动作）或该 profile 的主 `MotionLibrary` 登记；每个动作仍要有资格报告、marker、cancel window、root policy、slots、physics claims、authority route（资产子 spec 规则 10、15–22）。
4. 跨 profile 共享（如 Manny 动作给 MetaHuman）走 `retargeted_library`：离线/缓存、cache key 含 solver 版本、失败不注册（10-02 spec §7.4）。UE 的离线 IK Retargeter 批处理符合这一形态；**运行时**重定向（Retarget Pose From Mesh 一类）按现行设计属于 deferred（10-02 §7.3、规格16 §1），要用必须先改设计。
5. 语义 id 不随 profile 变。C3 中 `idle / walk_forward / run_forward / jump_start / jump_land` 来自 `CanonicalSkeletonProfile.gd:15-17`，是 Godot `humanoid.v1` 的 locomotion 标签，应提升为引擎无关的语义目录，而不是挂在某个骨架 profile 上。
6. 绑定 revision、动作固定 revision、失败保留旧绑定（审查/09 §3、§11）。

---

## Q5 偏离与不足

### 5.1 偏离（实现与设计意图不一致）

| # | 偏离 | 设计要求 | 实现证据 | 影响 |
|---|---|---|---|---|
| D1 | **同一 tick 多次仲裁**：移动路径一次、动作路径一次，且移动路径用空 occupancy | 每 tick 唯一 IntentFrame，下游不得替换（主 spec 196–199） | `CharacterActor.gd:1056`（`{"occupancy": {}}`）；`CharacterActor.gd:302`（动作单独 resolve）；`CharacterMotor.gd:29`（Motor 内部也调 Arbiter） | 移动与动作的 claim 冲突不在一次裁决里；Motor 承担仲裁属层次倒置 |
| D2 | **Arbiter 只有 claim 冲突** | Arbiter 拥有抢占、取消、恢复、死亡覆盖，Status 产生约束（主 spec 257–264） | `ResourceClaimScheduler.decide` 只返回 accept/queue/reject（ResourceClaimScheduler 20–40 行）；`ActorActionArbiter.gd:11-34` | 取消/恢复实际落在 `RoleAnimationController` 与 `CharacterActor` 的计时器里 |
| D3 | **动作 claim 靠字符串猜** | claims 来自描述符，"A boolean such as `claims_weapon = true` is insufficient"（资产子 spec 规则 20） | `CharacterActor.gd:295-297`：一律 `upper_body`，名字含 `sword` 才加 `weapon_hit_volume:sword` | 与 manifest 声明的 `replace_locomotion`/full-body exclusive 不一致（manifest 143–144 行写 `replace_locomotion`） |
| D4 | **租约退化** | 租约有 revision、到期、按 revision 暂停/恢复（物理子 spec 177–179） | 每帧新建、revision 恒 0、到期 = 下一 tick（`CharacterActor.gd:1033-1040`；`CharacterMotor.gd:23`） | "停止续租即失效"在语义上成立，但无法表达暂停/恢复 |
| D5 | **`move_local` 语义混用** | 项目本地 `move_local.y > 0` 为前向，Motor 用 `-basis.z` 解算（control-locomotion §Movement Vector） | `CharacterControlIntent.gd:28` 把世界方向的 (x,z) 存入 `move_local`；`ContinuousControlLease.gd:14` 把参数 `world_motion` 存成 `move_local`；Composer 直接当世界速度（`MotionContributionComposer.gd:18`）；而 `CharacterMotor.apply_intent_frame` 又按本地解算（`CharacterMotor.gd:22`） | 同名字段两种坐标系，是 06-12 明确拒绝过的"前向约定分裂"的变体 |
| D6 | **Composer 限幅不全** | 限幅速度、加速度、冲量、垂直起跳、修正距离（主 spec 382–385；物理子 spec 100） | 只限 `MAX_ROOT_DELTA`、`MAX_CORRECTION`（`MotionContributionComposer.gd:5-6,35,37`）；加速度在 Motor 里（`CharacterMotor.gd:59-60`）；跳跃冲量在 Actor 里直接加到命令上（`CharacterActor.gd:1069-1070`） | 冲量不经 Composer 排序/限幅 |
| D7 | **`root_policy` 由数值反推** | policy 由描述符声明（主 spec 234–235） | `MotionContributionComposer.gd:44`：delta 为零即标 `hold`，否则 `bounded_continue`；Actor 端把 root 条目写死 `hold`（`CharacterActor.gd:1059`） | 标签不反映资产声明 |
| D8 | **marker 时间用墙钟、证据不来自 Motor** | marker 观察记在 physics tick；证据来自 Motor/传感器；同 tick 合并 | `StreetCombatCoordinator.gd:99-100` 用 `create_timer(contact_time)`；`:105` 再取 tick；`:151-159` 自行射线检测作证据；`CharacterMotor.collect_contact_evidence` 与 `join_same_tick` 只在探针里被调用（grep：`CharacterTask45Probe.gd:103-105`） | "同 tick 对齐"在街战主路径上是近似的；证据源不是身体执行层 |
| D9 | **动画锁用墙钟、动作 id 硬编码** | 动作由描述符/realization 驱动；时间以 tick/marker 为准 | `RoleAnimationController.gd:53,124` 用 `Time.get_ticks_msec()`；`:76-83` 只认 boxing/sword 两个 id | 暂停、降级、回放时锁与 tick 脱钩；新增动作要改代码 |
| D10 | **重定向器按名字猜骨、资格项写死通过** | "按名称猜骨骼并静默补映射"被明确禁止（9 月通用化 §4.2 表）；脚/手/武器/marker 必须资格化 | `MotionRetargeter.gd:121-123` 映射缺失时 `_infer_canonical` 按名推断；`:99-103` foot/hand/weapon_slot/markers 一律 `accepted: true` | current-state 称探针另外检查脚接触与挂点（current-state 89–90），探针是否独立测量**未核实**；仅就 Retargeter 本身而言，资格项是占位 |
| D11 | **两条权威协议并存** | ActionAttempt 映射到既有 EmbodiedActionRequest，不新增第二协议（主 spec 481–483） | `ActionAttempt`（`embodied_interaction.py:88`）与 `EmbodiedActionRequest/ControllerExecutionGrant/LocalExecutionOutcome`（`:266-383`）各自独立；current-state 332–336 承认后者是兼容路径 | 角色/11 指出 ActionAttempt "要求物理接触证据，不能用于非物理维修"（角色/11 2026-10-16 段） |
| D12 | **宿主仍是大宿主** | 宿主收敛为编排器（9 月通用化 §2.3A、§4.1） | `CharacterActor.gd` 1567 行，含感知、巡逻、对话、事实发射、IK reach、ArchiveDoor 专用方法（函数表 336–366、793–870） | `begin_archive_door_reach_modifier` 一类专用方法违反"不让通用 Actor 知道 ArchiveDoor"（9 月通用化 §7.2） |

### 5.2 设计了没实现

| # | 项 | 证据 |
|---|---|---|
| N1 | Task 5：真实 root motion 校准（hold → zero envelope → 单次采样/去重/消费 → walking/running 校准 → 单一 profile 开启） | 09-28 spec §4 阶段 6；09-29 plan Task 5 全部 `[ ]`；series-status 表 Task 8"calibration is not complete; drive_locomotion remains disabled" |
| N2 | Task 6：通用 ActionAttempt 权威与 Mode B 恢复/回放 | 09-29 plan Task 6 全部 `[ ]`；series-status 闭合阻断 3 |
| N3 | Task 9：仓库级闭合门 blocked（严格 Phase 0 的 5 个 Observatory Siming 标记缺失） | series-status 表 Task 9；current-state 39–42 |
| N4 | binding revision、动作固定 revision、替换事务 | 审查/09 §5、§11 |
| N5 | 运行时 Debug Overlay / Test Panel / Animation Debugger / Performance Monitor（主 spec §Engineering Support Surfaces） | 本次未见对应文件；**未核实**是否存在 |
| N6 | `SelfStateSnapshot` / `SelfStateNormalizer` | 规格07 §3："不证明统一自身状态读模型已实现" |
| N7 | 统一承诺字段（`commitment_ms / preconditions / abort_conditions / fallback`）映射到 `CharacterExecutionContract` | 规格07 §2 `[planned]` |
| N8 | `CharacterPresentationRuntime / SkeletonBinding / PoseLayerStack / MarkerObserver / ModifierStack / Capability` 拆分；Knight 降级为 package/capability | 9 月通用化 §4.2、§7、§9 |
| N9 | 可执行动作：三个街战包近战动作缺 `target_refs`、owner receipt、实际接触证据，"允许作为 A 阶段执行资产：无" | 审查/09 §9 |
| N10 | 上半身并发（derived_upper_body）：当前全部 full-body exclusive | 9 月通用化 §8.2；manifest `fallback_policy=queue_until_compatible` |
| N11 | locomotion 方向全集（strafe/backpedal/diagonal） | control-locomotion §Locomotion Animation Target；`RoleAnimationController.apply_presentation_state` 只认 idle/walk/run/jump（`:62-63`） |
| N12 | 控制/动作消息的独立传输（`ActorControlIntent` 消息） | 连接子 spec §Control Message；本次只看到 `street_combat_attempt` 与 `street_combat_pose`；通用控制消息**未核实** |

### 5.3 实现了设计没要求（或超出 Mode B）

| # | 项 | 证据 | 评价 |
|---|---|---|---|
| X1 | `street_combat_pose` 后端位置消息 | `StreetCombatCoordinator.gd:51-57` | 设计未定义此消息；用途是权威重验，不违反"不逐帧入账"，但应纳入 ActionAttempt 证据或正式 schema |
| X2 | `ActionAttempt` 增加 `connection_epoch / client_sequence / action_descriptor_digest / committed_projection` | `embodied_interaction.py:104-108, 194` | 前两者是连接子 spec 要求的传输字段，放进 canonical payload 意味着同一业务请求换连接后摘要不同——与"重连后创建新 attempt"一致，可接受；`action_descriptor_digest` 是合理补强 |
| X3 | `consumption_token` 与三种拒绝码 | `CharacterMotor.gd:39-44` | 设计只说"每 tick 单次消费"，实现给出了可检验形式；值得保留为合同 |
| X4 | `runtime_correction` 在拒绝时反向回退（`recovery_reverse_delta`） | `MotionContributionComposer.gd:75-84` | 对应 `reversible_continue`，符合设计；但目前无调用者使用该策略 |

### 5.4 CharacterReplica 退出后的残留

- 兼容命名的方法仍在 Actor 上：`perform_compatibility_action`、`play_compatibility_reviewed_action_atom`、`apply_compatibility_pose_sync`、`apply_compatibility_presentation_asset_binding`、`get_compatibility_diagnostics`、`begin_embodied_control_frame`（`CharacterActor.gd` 函数表 258、321、332、422、489、1332、1506）。
- `source_kind` 默认值仍是 `compatibility`（`CharacterControlIntent.gd:4,10`），等于保留了一个"无来源"入口。
- `begin_embodied_control_frame` / `_stage_embodied_control_frame` 直接把 `driver_mode` 设成 PLAYER 并缓存外部传入的 world_position/velocity 作为 shell pose（`CharacterActor.gd:385-421`）——这是旧 PlayerShell 双壳结构的遗留，身体状态来自外部而非 Motor 的回传。
- `consume_player_root_motion_request` 仍计算 `current_velocity = requested_step / delta`（`CharacterActor.gd:429-481`），是旧"根运动驱动玩家壳"路线（06-05 spec）的残留函数；它不调用 `move_and_slide`，是否仍有调用方**未核实**。
- `scripts/street_combat/streetdemo.gd:58` 仍有 `actor.move_and_slide()`。09-28 spec 把 streetdemo 定为"行为参考，不再作为正式入口"。它是否仍被活动场景加载**未核实**；若被加载，"Motor 是唯一调用者"的静态门禁就不严格成立。
- Knight 专用逻辑（ArchiveDoor reach、右手 IK）仍以 Actor 方法暴露（`CharacterActor.gd:336-366`）。

### 5.5 Mode B 之外

- Mode A（本地具身，离线用注册测试权威）：设计存在（连接子 spec §Mode A），实现状态**未核实**。
- Mode C：禁用，且设计明确"cannot be enabled by merely installing a networking or animation plugin"（连接子 spec 37–38）。**这一点对 UE 尤其重要**：UE 的 CharacterMovementComponent 自带客户端预测 + 服务器校正的网络移动，本质上是一种物理权威；按 Godot 设计，它不能被默认当作 Mode B 的一部分（见 Q6）。

---

## Q6 对 UE 动作底座的含义

### 6.1 最小不变量清单（基于设计目的，不基于 Godot 实现）

| # | 不变量 | 来源 |
|---|---|---|
| I1 | **一角色一宿主，换源不换身**：player/agent/program 只是 adapter 差异；切换控制源保留身体、角色状态、装备/骨架绑定和 authority 路径 | unification §Umbrella Decision；06-15 §Switching Rule；final-convergence-target §Unification Rule |
| I2 | **一个语义意图入口**：入口只接受语义（方向/步态/姿态/动作 id/目标），不接受 Transform、骨骼、clip；引擎端自带的 AI/行为树/感知不得成为第二决策源 | 主 spec §Non-Negotiable Ownership；`character_execution.py:32-79`；02-Agent §1.1 单一推进者、§7.3 |
| I3 | **每角色每 tick 一个仲裁结果**：canonical claim 词表、确定性排序；优先级不覆盖物理资源冲突；引擎内的 ability/montage 系统不得自行准入动作 | 主 spec 196–199、257–264 |
| I4 | **一个身体写者**：位移、重力、碰撞、朝向、根运动消费只有一个组件；根运动、冲量、修正都先成为候选，再合成一条命令，单次消费 | 主 spec 69、379–386；物理子 spec 94–104 |
| I5 | **表现跟随身体**：动画系统消费运动状态与语义动作状态；唯一的动画锁/恢复 owner；动画层不写位移与世界事实 | control-locomotion §Per-Frame Order；09-28 spec 阶段 3；9 月通用化 §3.4 |
| I6 | **marker 是候选不是接触**：marker 观察带 tick 和动作实例 id；接触证据来自身体执行层或传感器；需要证据的 marker 只在同 tick 合并后发尝试 | 主 spec §Tick Ordering 4、7；资产子 spec §Marker 229–266 |
| I7 | **本地完成 ≠ 权威结果**：intent / request / execution / result 四态分开；预测不得冒充已提交；未知结果按原幂等键查询 | ESM 子 spec 131–157；规格07 §2；01-UE接入 §四 |
| I8 | **不逐帧入账**：位置、骨骼、动画状态、速度不进账；只在语义点（到达、被阻挡、命中候选…）提交；引擎 Tick/Timer/AnimNotify 不是世界时间，暂停时不产生玩法事件 | 01-UE接入 §五、§十；U7、U8 |
| I9 | **语义 id 稳定、资产可替换且先资格化**：骨架/库/clip/marker 是带 revision 的绑定；动作开始时固定 revision；不合格资产 fail-closed；运行时不推断 claims | 资产子 spec 规则 14、22–24；审查/09 §5；10-02 §9 |
| I10 | **运行模式显式声明**：执行宿主、执行模式、提交 owner 分开登记；联网身体同步（物理权威）必须单独决策，不能随引擎默认网络移动自动启用 | 连接子 spec §Physical Authority Gate；01-UE接入 §三"不存在 hybrid"、§九 |

### 6.2 AGLS 或自研 Motor 成为"身体执行层"必须通过的检查

按 I1–I10 映射到可执行的检查，并与 03 标尺 H1–H11 对照：

| 检查 | 对应 H | 说明 |
|---|---|---|
| 枚举所有能改位置/朝向的路径：CMC 速度、根运动（Montage/AnimBP）、Motion Warping、能力任务"按输入移动"、Teleport/SetActorLocation、CMC 网络校正，证明同一帧只有一条生效 | H1 | 标尺已有；需补"CMC 网络校正"这一路 |
| 停用候选自带 StateTree/AI/感知后，角色仍能被外部语义意图完整驱动（移动到点、注视、步态、姿态、动作） | H2 | 标尺已有 |
| 枚举候选里会启动动作的系统（GAS ability、Montage 直接播放、输入映射），证明它们只能经我们的仲裁入口被调用 | **缺** | 对应 I3 |
| 根运动：Montage 根运动是否能改成"采样 → 候选 → 单次消费"，或在 drive 模式下普通速度清零 | H6 | 见 6.3 对 H6 的修正 |
| AnimNotify → marker 观察：能拿到所属动作实例与所在模拟 tick；不直接触发伤害/命中 | C8（应升为 H） | 对应 I6 |
| 碰撞后能回传 grounded、支撑物 id、碰撞法线、接触点；有界 | H5 部分 | 对应 I4/I6 |
| 本地生命/伤害/属性可旁路或只读 | H3 | 标尺已有 |
| 暂停冻结；远场降级语义不变；Timer 不产生玩法事件 | H7、C10 | 标尺已有 |
| 骨架从 Manny 换 MetaHuman 时语义层零改动；Pose Search 数据库、脚部 IK 辅助骨的替换代价 | H8、C2 | 标尺已有；03 §五已点出 `ik_foot_*` 与 283 个 Pose Search 库风险 |
| 网络移动：在单机/近场设定下关闭或声明 CMC 复制与客户端预测，不让它成为隐性物理权威 | **缺** | 对应 I10 |

### 6.3 对 03 标尺 H1–H11 的评审

**不当之处**

1. **H2"决策只来自角色智能体"表述过窄**。设计中 player 与 program 也是合法的决策源（06-15 §Runtime ControlMode）；02-Agent 的"单一推进者"是"同一角色同一时刻只有一个决策源"，不是"只能是智能体"。建议改为"同一角色同一时刻只有一个推进者，来源可为 player/agent/program，并可切换"。
2. **H4 把 Godot 拒绝码当成合同**。`stale_physics_tick / duplicate_consumption / duplicate_physics_tick`（`CharacterMotor.gd:39-44`）的语义值得保留（过期、重复消费、同 tick 重复），但它们以"引擎物理帧"为键；UE 有子步、可变帧率、异步物理。合同应以**动作底座自有的命令序号/模拟 tick**定义，码名可以保留，键不能绑定引擎帧。
3. **H5 照抄了 Godot 字段集**。`gait_actual` 在 Godot 里是按速度阈值推断的（`CharacterMotor.gd:76`），`support_ref` 只是字符串 `"floor"`。这些是实现的近似，不是设计目的。设计要的是"碰撞后状态 + 有界接触证据"（物理子 spec §PhysicsContactEvidence），建议 H5 按语义列字段，并要求 `support_ref` 是真实支撑物引用。
4. **H6 把临时策略写成了硬性要求**。"当前策略是 hold / 零包络"是 Godot 的过渡状态（series-status："temporary qualified capability boundary, not calibrated production locomotion"）。设计目的是：根运动只是候选；按 `hold / bounded_continue / reversible_continue` 与权威状态挂钩（`MotionContributionComposer.gd:57-85`；物理子 spec §Root Motion）；单次消费。UE 端大量现成动作依赖根运动，H6 应要求"策略可声明、单次消费、不双重位移"，而不是要求 hold。
5. **H7"时间不由引擎决定"需要分层**。世界时间不由引擎决定（对）；但动作底座**需要**一个本地确定性 tick 来对齐仲裁、marker 和证据（主 spec §Tick Ordering）。H7 应写成"世界时钟来自 WRK；动作底座使用自有固定步长 tick；引擎渲染帧/Timer/AnimNotify 都不是这两者"。
6. **H8 的来源在 Godot 侧本身未实现**。binding revision 是 `[planned]`（审查/09 §5）。作为 UE 的硬要求可以，但不能以"Godot 已有"作为依据。

**遗漏**

1. **单一仲裁者**（I3）。标尺只管位移写者，不管"谁准入动作"。AGLS 若带 ability/动作系统，可能成为第二个动作调度者。
2. **marker/证据同 tick 合并**（I6）目前只在 C8，属于"能力"。它是 ActionAttempt 能否成立的前提，应为 H。
3. **四态分离与生命周期回传**（I7）。H3 只管"不写世界事实"，没要求执行层回传 queued…completed/interrupted/failed/blocked，以及"动画完成 ≠ 回执"。C9 只列了生命周期。
4. **网络移动 / 隐性物理权威**（I10）。UE 的 CMC 默认带复制与客户端预测；Godot 设计明确 Mode C 不能由插件"顺便"启用。
5. **租约语义**：控制源停止续租时意图失效、断线时阻止新权威尝试（主 spec 531–532）。标尺只在 C11 提断线对账。
6. **资产准入 fail-closed**：不合格包不得进入运行时注册表（资产子 spec 规则 23）。H8 只讲替换，没讲准入。
7. **可回放的确定性层级**：仲裁、准入、尝试排序要逻辑确定；运动按容差比较（主 spec §Replay And Determinism）。C12 只讲可观测。

---

## Q7 应当保留与应当修正

### 7.1 应当保留

1. **"换源不换身"**。它同时解决了物种分裂、控制权切换（断线接管、回放）和公平性三个问题（Q1.4）。v2 的 02-Agent §7.1"只能有一条从意图到动画的路径"与之同向。
2. **唯一身体写者 + 多源候选合成一条命令**。这是接触证据可信、根运动不双重位移、回放可比对的共同前提（主 spec §Tick Ordering 5–7；X3 的 consumption token 是可检验的落地形式）。
3. **marker 是候选、权威重验、四态分离**。这条在 v2 里被再次确认（01-UE接入 §十"用动画完成替代 Owner receipt"列为不做），在 UE 承载 authoritative Owner 时同样适用：Owner 是另一个组件，不是动画层。
4. **语义 id 稳定 + 构建期资格化 + fail-closed**。它把"资产好不好"变成可审计的报告，而不是运行时猜测（资产子 spec 规则 22–24；10-02 §9）。对"UE 现成资源直接用"尤其有价值：直接用可以，但要过同一张资格表。
5. **运行模式显式化（Mode A/B/C）与"插件不能顺便启用物理权威"**。UE 自带网络移动，这条约束在 UE 上比在 Godot 上更关键。

### 7.2 应当修正

1. **"Godot 永不承载世界真相"需要改写为"身体执行层永不写事实；事实由登记过的 Owner 写"**。理由：v2 01-UE接入 §三允许 UE 作为 Body/Equipment/Status/LifeState、弹药药品子流、城门机械、Presence 位置承认的 `authoritative` 宿主，前提是有 commit store、canonical writer、epoch fencing。Godot 时期的 Mode B 假设"后端是唯一权威"（连接子 spec §Mode B），直接搬到 UE 会和 v2 冲突。修正后：Motor/动画/marker 仍不写事实；UE 内的 Owner 组件通过 v2 的 Command → 提交端写事实。ActionAttempt 的 `authority_route` 也应从 `esm|gameplay|composite` 扩展为指向 v2 的 Owner/Command 路由。
2. **把"每 tick 唯一 IntentFrame"落成实际约束，并把仲裁扩展到取消/抢占/恢复/状态覆盖**（D1、D2）。Godot 实现把仲裁拆成移动与动作两次、取消/恢复落在动画控制器的墙钟计时器上。UE 方案应在设计层直接规定：一次仲裁、一张 occupancy、一个恢复 owner，并以模拟 tick 计时。
3. **统一权威协议，并让 ActionAttempt 不再隐含"必须有物理接触"**（D11）。现在有 ActionAttempt（接触型）与 EmbodiedActionRequest/grant/LocalExecutionOutcome（交互型）两套；角色/11 已指出非物理动作（维修）无处可去。建议一个尝试类型、证据作为可选的类型化附件（接触证据、交互观察、无证据），由 Owner 声明所需证据。
4. **把引擎相关的身份与摘要从合同里拿掉**：`hash()` 摘要、`Engine.get_physics_frames()`、`res://` 路径、`visual_yaw_degrees:180` 与三套骨词表（已知事实 3；D5）。合同层应规定：sha256/规范化 JSON 摘要、动作底座自有 tick、按 ID 而非路径引用资产、每个 skeleton profile 只在一处声明前向轴、一个语义骨词表。
5. **运行时重定向的边界需要重新决策，而不是沿用"一律 deferred"**。设计初衷是"未经资格化的输出不得进入运行时"（10-02 §7.3），不是"运行时一定不能算"。UE 的 IK Retargeter/IK Rig 在运行时可以确定性执行；若要支持"约 30 个近场角色、多骨架家族、MetaHuman 主骨架"，可以把规则改为"按（源 profile、目标 profile、retarget 资产版本）资格化，资格化通过的组合允许运行时执行"。这是一项需要用户决定的设计修订，本研究不替用户决定。

---

## 附：证据表（关键引文索引）

| 编号 | 断言 | 证据 |
|---|---|---|
| E1 | 换源不换身 | `2026-06-12-character-actor-unification-design.md` §Umbrella Decision；`...runtime-boundary-design.md:50` |
| E2 | Motor 唯一写者 | 09-14 主 spec §Non-Negotiable Ownership；物理子 spec §Ownership |
| E3 | 每 tick 唯一 IntentFrame | 09-14 主 spec §CharacterIntentFrame（196–199 行） |
| E4 | Arbiter 职责 | 09-14 主 spec §Actor Action Arbitration（257–264 行） |
| E5 | 同 tick marker+证据合并 | 09-14 主 spec §Tick Ordering 第 4、7 步；资产子 spec §Marker |
| E6 | 本地完成 ≠ 结算 | ESM 子 spec §Settlement Pipeline（131–133 行）；规格07 §2 |
| E7 | 资格化在构建期、运行时不推断 | 资产子 spec 60–62、373–374、规则 24 |
| E8 | 新骨架 = 新 profile，复用证据合同 | 10-02 spec §9、§12 |
| E9 | 不逐帧入账 | 01-UE接入规格 §五 |
| E10 | UE 可承载 authoritative Owner | 01-UE接入规格 §三 |
| E11 | Task 5/6 未完成、Task 9 blocked | 09-29 plan Task 5/6；`action-foundation-series-status.md` Task 表 |
| E12 | 双仲裁 | `CharacterActor.gd:302, 1056`；`CharacterMotor.gd:29` |
| E13 | marker 墙钟 + 射线证据 | `StreetCombatCoordinator.gd:99-109, 151-159` |
| E14 | 重定向按名推断 + 资格项写死 | `MotionRetargeter.gd:99-103, 121-123` |
| E15 | 两条权威协议 | `embodied_interaction.py:88, 266, 347`；09-14 主 spec 481–483 |
| E16 | binding revision 未实现 | 审查/09 §5 |
| E17 | streetdemo.gd 仍调用 `move_and_slide` | `scripts/street_combat/streetdemo.gd:58`（是否被活动场景加载未核实） |

## 未核实项

1. `streetdemo.gd` 是否仍被任何活动场景加载；`consume_player_root_motion_request` 是否仍有调用方。
2. 运动库重定向探针是否独立测量脚接触/挂点，还是读取 `MotionRetargeter` 的占位报告。
3. 主 spec §Engineering Support Surfaces 的四个调试/监控工具是否已实现。
4. 通用 `ActorControlIntent` 控制消息是否已在传输层实现。
5. Mode A（离线测试权威）实现状态。
6. `CharacterEmbodimentAssetRegistry` 正文（仅看了函数表）、`RootMotionSampler`、`CharacterRuntimeState`、`CharacterIntentFrame` 正文未读。
7. 09-14 各子 plan 正文、统一动作库讨论 150 行之后、AD 工作流 01 第 90 行之后、02-Agent 规格 §3–§6 与 §8–§13 未读。
8. AGLS 的全部判断只依赖 03 标尺 §五转述的 E0 评估，本研究未读 AGLS 源码或其评估原文。
