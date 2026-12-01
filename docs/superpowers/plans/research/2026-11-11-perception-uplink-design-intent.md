# 感知上抛链路设计初衷研究（Godot 实现对照，供 UE 方案前置）

- 日期：2026-11-11
- 性质：只读研究。没有修改代码，也没有运行测试、Godot 或服务。
- 代码与文档根：`D:/cl-laya`（分支 `character-line/laya-completion`，HEAD `4a0205cb`）。下文路径都相对这个根；Paralls-docs 和主项目 `D:/Projects/Paralls` 的路径写全。
- 证据标注：`文件:行` 指本次读到的行号；`§` 指文档章节。没有读到原文的结论标“未核实”。

---

## 0. 结论摘要

1. **设计初衷**：链路分成三段，“产事实 → 运输 → 高阶推断”。引擎端只负责“某个低层事实在本地成立了”，并把它结构化上抛；“谁看见/听见”由后端 System L2 决定，具体是候选编译和 Per-Character 过滤。多份设计都写了禁令：不得把过滤推回 Godot，System L1 不得声明“谁确实感知到”。
2. **没有找到**“引擎只报测量、后端算可见性”这样的正向条文。设计只写了反方向的禁令。可见性判断所需的几何输入从哪里来，设计没有定死。2026-06-29 的空间底座设计把 LOS/遮挡归入“L1 世界事实层”，由空间模型和占据场投影得出，属于粗粒度的 zone 级判断。
3. **当前实现最大的偏离**：Godot 角色在本地用视锥加射线判断“看见了”，然后发 `fixed_gaze_on_target`。后端把这条视觉事实只投递给 `source.actor_id`（观察者），Per-Character 过滤里朝向恒为真、清晰度恒为 1.0。实际效果是“谁看见”由引擎决定，后端只是转发，第三方旁观者收不到。
4. **时间契约基本没有落到引擎侧**。Godot 只发 `producer_ts = Time.get_ticks_msec()`。后端把它同时当作 `monotonic_tick` 和 `wall_clock_ts`，`clock_domain` 记为 `legacy_producer_ts`。这与 2026-07-05 时钟契约“墙钟不得用于同拍判定”的要求相悖。TTL 过期也用客户端时钟推进。
5. **空间采样没有发送方**。这是设计明文安排的结果，10-20 设计写了“Godot work remains last”。但 `embodied_spatial_sample` 的逐样本入账，与 v2《UE接入规格》§五“Actor 坐标不得每帧写账”存在张力，需要先裁决再接 UE。

---

## Q1 设计初衷：各层的责任与边界

### 1.1 总体分段

| 层 | 负责 | 不负责 | 证据 |
|---|---|---|---|
| 引擎端发射器（Sampler → Adapter → RawFactEmitter） | 判断某个低层事实是否成立；把本地运行时值规范化成结构化事实；去重、节流、经 Bridge 发送 | 会话成员、互知、排除；叙事意义；证据解读 | `docs/superpowers/specs/2026-06-06-l1-raw-fact-emitter-design.md` §2.1、§4.2 |
| 后端 L1 事实基础（ingress + fact_router + family handler + 低层投影） | 按 `fact_family` 路由；用 set/clear/replace/pulse 维护低层投影状态；支持失效、替换和重放 | 社交推断、互知、成员关系、角色级解释 | 06-06 §4.2、§8；`2026-06-07-l1-state-projection-hardening-design.md` §Boundary |
| System L2 候选编译 | 判断“原则上可被感知的是什么”，生成 `CandidatePerceptEvent` | 判断某个角色确实感知到；角色私有的确定度、显著度 | `2026-06-08-l1-main-project-alignment-migration-design.md` §2、§Stage-A Deliverables |
| System L2 Per-Character 过滤（Stage B） | 第一个出现“私有世界版本”的地方。依据距离、LOS/遮挡策略钩子、朝向、zone/privacy、注意力和感官开关裁剪，输出 0 或 1 个 `CharacterPerceivedEvent` | 记忆、信念、规划、社交解释 | alignment §3（“This layer should be able to apply … line-of-sight or occlusion policy hooks”）；`2026-06-08-stage-b-per-character-filtering-design.md` §Minimum Filtering Dimensions |
| 角色智能体 L1 | 只消费私有的 `CharacterPerceivedEvent`，不读全量原始事实或候选流 | — | alignment §4；`2026-06-08-system-l1-to-l2-interface-design.md` Interface Rules 4 |
| 空间底座（Scene 3D Space Model / Spatial Occupancy Field / Environment Field / Fact Projection Layer） | 把 Godot 场景中的几何、碰撞、导航和区域汇总成可计算的空间底稿；从统一底座投影 LOS、可达性、可供性和负事实 | 没有自己的主循环、调度器或 authority，也不另建平行事实总线；不输出角色私有理解 | `docs/superpowers/specs/current-project-intelligence-upgrade/2026-06-29-current-project-l1-world-fact-and-space-foundation-design.md` §2–§7（第73行） |

主项目上位规范（`D:/Projects/Paralls/docs/phase1/core/01-运行时核心/事件总线/04-感知链路与候选事件设计.md`）给出的固定主链是：
`L1/ESM 上抛原始事实 -> 可感知信息编译层生成候选感知事件 -> Per-Character 感知过滤器裁剪 -> 角色感知事件 -> 角色 L1`（§3，第79行）。理由是：“没有私有过滤层，角色就会默认看到同一份世界”（第84行）。§4 列出过滤器的考虑项：感官启用、距离、遮挡、当前朝向、环境噪音、身体与心智状态、注意力（第95–103行）。

### 1.2 谁决定“某角色是否看见/听见”

**设计答案：后端，即 System L2 的 Per-Character 过滤器。引擎不决定。** 原文如下：

- `2026-06-08-system-l1-full-phase1-implementation-design.md` §System L1 Fact-Production Principle：L1 “must not say: … who definitely perceived the event”（第100–105行）；§System L1 To System L2 Boundary：“System L1 must not bypass that chain by: directly generating candidate percepts in Godot / directly generating character-private perception in Godot”（第213–216行）。
- `2026-06-08-system-l1-to-l2-interface-design.md` Interface Rules：“1. System L1 must not emit CharacterPerceivedEvent. 2. System L1 must not emit role-private conclusions.”（第57–58行）
- `2026-06-08-system-l1-visual-fact-system-design.md` §Role：视觉事实“does not answer: who definitely perceived it”（第26–30行）。
- `2026-06-08-system-l1-spatial-audio-auditory-facts-design.md` §What It Must Not Do：不得产出“role-private ‘this character definitely heard X’ outputs”（第38–44行）。
- `2026-06-08-stage-b-per-character-filtering-design.md` §What Stage B Remaining Must Not Do：“push filtering back into Godot”（第240行）。
- alignment migration §What This Migration Must Not Do：“move candidate filtering back into Godot”（第343行）。
- 主项目 `视觉事实系统/12-M1-M2 Godot端类接口契约.md` §4.11 `CharacterVisualFactEmitter` 禁止：“不做 PerceptibleCandidateEvent / 不做角色私有过滤”（第373–377行）。
- 10月 `docs/10月分析/角色/09-L1多源感知与信息入口设计.md` §5：“L1：执行可感知性、权限、空间、时间和角色私有过滤；模型：只能消费 L1 投影”。这里的 L1 指后端 L1 服务，不是引擎。
- 新上位约束 Paralls-docs `architecture-v2/05-运行时接入/02-Agent接入规格.md` §6.1 定义了三道过滤（目标、通道、质量），并说明“第 2、3 道必须真实生效”。§11.2 点名了“`main.py` 硬编码 `is_facing_target=True`”和“`clarity` 恒为 1.0”。

**有没有“引擎只报测量、后端算可见性”的明文？没有找到。** 设计只写了反向禁令。过滤所需的几何输入从哪里来，设计没有定死：

- alignment §3 只写了“line-of-sight or occlusion **policy hooks**”。alignment §Do Not Freeze Yet 第2条明确把“Final occlusion or sensory-confidence math”列为不冻结。
- Stage B 设计把“complete line-of-sight simulation”排除在范围外（第74行），朝向用“coarse facing rule”（第154行）。
- 2026-06-29 空间底座设计把“遮挡/LOS/可达性事实”放进 L1 世界事实层的 Fact Projection Layer（§6，第108行），也就是从空间模型和占据场投影，而不是由引擎按观察者射线得出。
- 主项目 `事件总线/04` §2.1 写到原始世界事实可包含“哪些感官在**理论上**可以感知到”（第44行）。这说明 `observability` 的原意是事实的“理论可感通道”，不是某个观察者的可见结论。

**本研究的推断（非原文）**：设计的分工是“引擎报事实及事实本身的理论可感性，后端按每个角色裁剪”。至于朝向、视线这类测量值由谁提供、以什么格式提供，设计留空。所以 Godot 现在的做法（本地射线后直接发“看见”）不算违反某一条测量合同，但违反了“不在 Godot 产出谁感知到”的禁令（见 Q4）。

### 1.3 各子组件的定位（空间模型）

| 组件 | 设计定位 | 实现现状 | 证据 |
|---|---|---|---|
| `SceneSpaceModelExtractor.gd` | 静态空间底稿，由命名、节点树、碰撞和导航扫描生成，“人工仅审核” | 按节点名启发式抽取（pillar/wall/interactiveobject），只写本地 artifact | 06-29 §3；`scripts/l1/space/SceneSpaceModelExtractor.gd:47-78,27-36` |
| `RuntimeOccupancySampler.gd` | 动态占据层，“不得拥有自己的主循环/authority”，事件驱动增量更新 | 只在 Godot 本地维护字典，只被 affordance bridge 和验证 probe 使用，不上抛后端 | 06-29 §4；`scripts/l1/space/RuntimeOccupancySampler.gd:56-78`；引用方见 `scripts/interaction/*AffordanceBridge.gd:5-6` |
| `FactProjectionBridge.gd`（Godot） | 由 occupancy 投影 LOS/可达/可供性事实 | 只在 `L1WorldFactRuntimeProbe.gd` 中使用（验证用途），生产路径未调用；`room_id/scene_id` 硬编码 | `scripts/l1/space/FactProjectionBridge.gd:29-30`；引用方 `scripts/verification/L1WorldFactRuntimeProbe.gd:8` |
| 后端 `FactProjectionLayer` | 同上（后端版本） | 生产路径在用：spatial_access 事实进入 `l1_occupancy_service` 后，投影出 zone 级 `line_of_sight_blocked/restored`、`target_unreachable` 等，再回送 candidate 链 | `backend/app/world_runtime/l1_fact_projection.py:14-116`；`backend/app/main.py:8091-8147` |

---

## Q2 事实家族与消息清单

### 2.1 设计冻结的家族

| 时期 | 家族与 fact_type | 证据 |
|---|---|---|
| 06-06 初版（仅冻结三族） | `visual_fact`：`fixed_gaze_on_target`、`spatial_relation`、`light_level_drop`。`spatial_access_fact`：`actor_entered_zone/left_zone/proximity_changed`、`privacy_boundary_changed`、`occlusion_boundary_changed`、`door_state_changed`。`environment_execution_fact`：`object_state_changed`、`environment_state_changed`、`interaction_blocked` | 06-06 §5 |
| 06-07 加固 | 新增 `actor_left_actor_range`（clear） | state-projection-hardening §actor_left_actor_range |
| 06-08 Phase1 | 八类发射器：视觉、听觉、触觉、热感、嗅觉、生理、社交距离/空间行为、角色状态；视觉又分 character/object/environment/spatial_relation 四个源域，外加派生的 evidence_projection | full-phase1 §The Eight Raw Fact Emitter Classes；visual-fact-system §Required Source Domains |
| 06-08 听觉 | `speaker_active`、`auditory_reachability_changed`、`ambient_noise_changed`（仅限 L1，不进候选） | `docs/system-l1-current-implementation-summary.md` §3.3；auditory-domain-completion 第65–66行 |
| 06-29 空间底座 | 投影族：环境变化、遮挡/LOS/可达性、对象可供性、失败与负事实 | 06-29 §6 |

后端注册表的实际路由：`visual / auditory / spatial_access / role_state / physiology_state / tactile / thermal / olfactory / raw` 九类（`backend/app/world_runtime/fact_registry.py:3-11`）。06-06 设计中的 `environment_execution_fact` 在注册表里**不存在**；环境变化改由 `visual_fact/light_level_drop`（set）和 ESM 的 `world_result` 表达。

### 2.2 离散事件和持续状态

设计用 `effect_kind` 区分（06-07 §Shared Raw Fact Contract）：

- `pulse`：离散事件，默认“不作为投影状态持久”，由 handler 决定是否临时使用。
- `set / clear / replace`：持续状态槽。`subject_key` 指明槽名（例：`nearby_actor_refs`、`privacy_band`、`environment_state/env_lamp`、`current_zone_id`）。
- `ttl_ms`：可选新鲜度窗口。设计说明它是“future-compatible hook… allows later families to express freshness limits”。06-07 TTL 专题只把它用在 `nearby_actor_refs`，作为“fallback safety net, not the main path”，显式 clear 优先（`2026-06-07-l1-ttl-nearby-actor-expiry-design.md` §Behavioral Rule）。

当前 Godot 各发射器的取值：

| 事实 | effect_kind / subject_key / ttl | 证据 |
|---|---|---|
| `actor_entered_zone` | set / current_zone_id | `scripts/l1/facts/emitters/SpatialAccessFactEmitter.gd:15-30` |
| `actor_approached_actor` | replace / nearby_actor_refs / 1500 | 同上 `:33-51` |
| `actor_left_actor_range` | clear / nearby_actor_refs | 同上 `:54-69` |
| `privacy_boundary_changed` | set / privacy_band | 同上 `:72-94` |
| `light_level_drop` | set / environment_state/<id> | `EnvironmentVisualFactEmitter.gd:23-30` |
| 听觉、触觉、热感、嗅觉、生理、角色状态 | 全部 pulse | `AuditoryFactEmitter.gd:43,92,140`；其余 emitter 第38/40行 |

设计意图归纳：06-07 的“Why This Exists”说明，三个缺陷（陈旧 nearby、环境告警只能触发一次、重连不能重播）都源于“facts do not clearly describe how they should affect projected state”。由此得出两条规则：L1 只抑制“相同状态的重复转移”，不抑制“合法地再次进入同一状态”；bootstrap 事实必须能重放（06-07 §Environment State Behavior、§Reconnect）。

后端只在 `spatial_access_fact_handler.py:78-121` 中真正执行 set/clear/replace；TTL 只作用于 `nearby_actor_refs`（`:95-96`）。其他族的 effect_kind 实际上没有消费者。

---

## Q3 时间与顺序

| 字段 | 设计职责 | 证据 |
|---|---|---|
| `producer_ts` | 公共信封里的生产时刻（主项目已用它取代 `world_ts`） | 主项目 `事件总线/05` §3（第59–63行） |
| `capture_root_id` | 一次共享世界采样窗口的根身份，表示“同一世界状态采样时刻” | `docs/superpowers/specs/current-project-intelligence-upgrade/2026-07-05-current-project-perception-capture-clock-contract-design.md` §3 |
| `capture_id` | 面向某个 consumer scope 或 actor 投影的输入身份，由 root + scope + subject 派生；A/B 在同一 root 下应有不同的 capture_id | 同上 §3、§7 |
| `clock_domain` | 同拍判定要求时钟域相同 | 同上 §5 |
| `monotonic_tick` | **用于同拍与排序，必须来自同一单调时钟域** | 同上 §4.1 |
| `source_frame_index` | Godot 本地帧级对齐，**不能单独代替后端单调时钟** | 同上 §4.1 |
| `wall_clock_ts` | 只用于证据、日志和外部对照，**不用于同拍判定** | 同上 §4.1 |

禁令：同拍不能只凭 started/ended 窗口重叠判定，也不能只凭墙钟秒级相等判定（同上 §5）。VLA 慢路径跨拍返回的结果只能作为“后补 advisory”（§6.4）。

**引擎时钟和世界时钟的关系**：

- 10月规格09 §3：“物理 step、输入、网络、render、角色唤醒经获准 mapping 进入世界时间；render 掉帧不推进世界，**客户端时间戳不决定权威结算**”（`docs/10月分析/规格/09-通用时间权限投影与领域服务接入规格.md:51`）。第38行：“Godot 表现和 preview 不成为推进或事实提交点”。
- 10-20 空间源设计：样本的物理 tick “cannot buy more movement than elapsed **backend monotonic time**”；“producer_ts is not interpreted as backend wall time”（`2026-10-20-embodied-spatial-source-design.md:7,104`）。
- v2 UE 规格 §十：“UE 的 Tick、Timer、AnimNotify 都不是世界时间的来源”；§五：画面帧、模型评估、事件提交、投影同步、Agent 决策是五个不同的节奏。
- v2 Agent 规格 §11.3：`event_time/known_time` 尚未分离，“现有 `producer_ts`/`world_ts`/`observed_at` 语义未分”。

**实现情况**：Godot 侧任何 `.gd` 都没有出现 `capture_root_id/clock_domain/monotonic_tick/source_frame_index`（grep 在 `scripts/` 下零命中）。后端 `RawFactEvent` 在缺省时用 `producer_ts` 同时填 `monotonic_tick` 和 `wall_clock_ts`，`clock_domain = "legacy_producer_ts"`，root 由 `clock_domain:room:scene:zone:tick` 拼成（`backend/app/models/raw_fact.py:95-111`；`backend/app/models/capture_clock.py:7,14-23`）。`same_capture_tick` 的容差默认为 0（`capture_clock.py:52-65`），所以 Godot 事实基本上一条一个 root，同拍判定实际上不可用。

---

## Q4 偏离与不足

### 4.1 偏离初衷

| # | 偏离 | 证据 | 违反的设计 |
|---|---|---|---|
| D1 | **视觉“谁看见”由 Godot 决定**：`_sample_actor_local_perception` 先在本地用视锥（`forward.dot ≥ 0.2`，`range 28m`）和射线 LOS 判定可见，再发 `fixed_gaze_on_target` | `scripts/character/CharacterActor.gd:810-847`；`scripts/character/ActorPerceptionSampler.gd:8-42`；LOS `CharacterActor.gd:726-743`（眼高1.4→目标0.8） | full-phase1 §Principle（“must not say who definitely perceived”）；Stage B 第240行 |
| D2 | **后端把视觉事实只投给 source 观察者**（2026-10-22 修复 `288d91d6`），过滤器拒绝 source 以外的所有角色 | `backend/app/main.py:8507-8513`；`backend/app/services/per_character_percept_filter.py:11-13` | 设计中的视觉事实是“世界可见变化”（gaze 是 A 的可见行为），候选层应面向全部潜在观察者裁剪；v2 Agent §12.2 P4“第三方旁观若在视线内应能感知（fan-out）” |
| D3 | **过滤维度空转**：`is_facing_target` 默认为 True，调用点硬编码 True；`distance_m` 不从事实读取，默认0；`clarity_score=1.0`；`certainty` 只有 `>3m → 0.6`；`observability.visual/occluded` 根本不读 | `per_character_percept_filter.py:27-34`；`main.py:8518-8525` | Stage B §Required Behavioral Upgrade 1（“must stop being a target-id gate only”）；v2 Agent §6.1–6.2 |
| D4 | **`observability` 语义漂移**：设计把它定义为事实的“理论可感通道”。Godot 视觉族全部填空字典（全 false），只有 `FactProjectionBridge.gd` 和后端投影层把 `occluded` 当成“这个 actor→target 被遮挡”的单一布尔值，没有观察者维度 | `scripts/visual/VisualFactEmitter.gd`（`_build_visual_fact_payload` 第86–87行传 `{}`、`{}`）；`FactProjectionBridge.gd:47-51`；`l1_fact_projection.py:142` | 主项目 `事件总线/04` §2.1 第44行 |
| D5 | **时钟合同没有落到引擎**：`producer_ts=Time.get_ticks_msec()`（引擎进程启动后的毫秒数）同时充当单调 tick 和墙钟 | `scripts/l1/facts/FactEnvelopeBuilder.gd:36`；`raw_fact.py:96-103` | 07-05 时钟契约 §4.1 |
| D6 | **TTL 由客户端时钟驱动**：过期截止时间 = `producer_ts + ttl_ms`，修剪发生在下一条事实到达时，用的也是 `producer_ts` | `backend/app/services/fact_handlers/spatial_access_fact_handler.py:20,41-52,95-96` | 规格09 §3“客户端时间戳不决定权威结算” |
| D7 | **raw_fact_event 没有事件身份和幂等**：信封没有 `event_id/dedupe_key`，只有客户端时间窗去重（`FactDeduper`，窗口默认 0 = 不去重） | `FactEnvelopeBuilder.gd:37-80`；`scripts/l1/facts/FactDeduper.gd:11-13`；`RawFactEmitter.gd:22` | 主项目 `事件总线/05` §2/§4 要求 `event_id`；`dedupe_key` 为可选扩展 |
| D8 | **raw_fact_event 主连接路径不要求 session 绑定**：主循环收到后直接 ack 并异步跟进，只有 `coordination_signal` 会按绑定被剥离 | `main.py:4314-4320, 5565-5608, 4541-4568` | 只有 `runtime_enqueue` 路径会校验 `_cognition_origin_current`（`main.py:4176-4190, 649-656`）。设计文档里没有找到对 raw_fact 鉴权的明文要求，这一条是实现层面的不一致，不是条文违反 |

### 4.2 设计了但没实现

| # | 项 | 证据 |
|---|---|---|
| N1 | Stage B 的 `PerActorPerceptionContext`（zone/privacy/focus/position/facing）没有建成，过滤上下文只有 `is_facing_target`、`now_ts` | Stage B §Recommended New Objects；`main.py:8521-8524` |
| N2 | 引擎侧 capture 身份（`capture_root_id` 等）和 `source_frame_index` 不上报 | Q3 |
| N3 | 空间采样发送方：后端已有 `embodied_spatial_sample/resume`，Godot 零发送 | `main.py:5194-5220`；`scripts/` grep 零命中。**原因是设计有意延后**：10-20 设计第3行“Godot work remains last”，第56行“planned last: Godot sample producer”；plan 第4步“Defer all Godot modification…” |
| N4 | `RuntimeOccupancySampler` 和 Godot 端 `FactProjectionBridge` 不上抛后端；后端占据场只靠 spatial_access 事实增量更新 | `main.py:8091-8147`；Godot 引用方只有 affordance bridge 和 probe |
| N5 | 06-06 的 `environment_execution_fact`、`fact_handlers/` 的 environment handler；`occlusion_boundary_changed`、`door_state_changed` 发射器 | 注册表 `fact_registry.py:3-11` 中没有这些；Godot emitter 方法清单中没有 |
| N6 | 听觉的完整私有化：`ambient_noise_changed` 仍仅限 L1；听觉可达性 `reachability` 由客户端声明 | `candidate_percept_service.py:8-12`；`AuditoryFactEmitter.gd:19,66` |
| N7 | 内容级感知失真（L1 中“3000 看成 5000”） | v2 Agent §6.3、§11.3 |
| N8 | 主项目设计的 Godot 本地视觉链 `Raw Pose → Canonical Projection → Temporal Sampler → Delta → Semantic Feature → Resolver → Emitter`；当前是直接调用发射器，没有 Sampler/SemanticFrame | 主项目 `事件总线/04` §7（第145行）；`12-M1-M2 Godot端类接口契约.md` §4.10–4.11 |

### 4.3 实现了但设计没要求（或设计之外的旁路）

| # | 项 | 证据 |
|---|---|---|
| X1 | 视觉事实的收件人语义改成“source=观察者”，这是在 10-22 修复中裁定的（为了让观察者 cognition 拿到输入），早期设计没有这个规定 | commit `288d91d6`；`docs/10月分析/回写/october-stages-1-3-acceptance-20261020.md`（该次提交的 diff） |
| X2 | 旧的 `visual_fact_event` 顶层消息仍然保留（`PlayerIntentMapper.emit_visual_fact_event` 发扁平字段） | `scripts/player/PlayerIntentMapper.gd:156-173`；`main.py:5530-5563`。06-07 设计要求“legacy ingress should remain supported during this hardening pass”，但没有规定退场时间点 |
| X3 | `LayaCharacterRuntimeDemo.gd` 直接构造 `raw_fact_event`，用扁平的 `actor_id/target_actor_id`，没有 `source/targets` 对象。按 `RawFactEvent` 模型，`source/targets` 是必填项，**推测会校验失败（未运行，未核实）** | `scripts/phase0/LayaCharacterRuntimeDemo.gd:47-51`；`raw_fact.py:76-77` |
| X4 | `l1_provider_refs/provider_refs` 可以附在 raw_fact payload 里进入多模态链 | `main.py:8170-8246` |
| X5 | 后端 `FactProjectionLayer` 把 zone 级 `visibility` 当作 LOS 的依据（同 zone 内所有 actor/target 共享） | `l1_fact_projection.py:46-49` |

### 4.4 专项核对

- **客户端声明 `occluded/visual` 是否违反设计？** 字段本身不违反：06-06 §4.2 规定 Adapter 负责“fill source/target/world/observability payloads”，§6 的规范信封包含 `observability`。违反的是**语义**。设计中 `observability` 是事实的理论可感通道（主项目 `04` §2.1）。如果客户端用它表达“某观察者被遮挡/看见”，就成了 Godot 产出私有感知结论，违反 full-phase1 第100–105行和 interface Rules 1–2。当前视觉发射器根本没有填 `observability`（D4），所以“声明”问题实际上出现在 D1：Godot 不是通过字段，而是通过“是否发出事实”来表达可见性。
- **空间采样为什么没有发送方？** 10-20 设计和 plan 都把 Godot 生产者放在最后（plan 第4步）。G1 状态把它列为 B3 未验收（Paralls-docs `docs/architecture-v2/09-验收/G1-status-2026-11-10.md:36`）。这是有意的延期，不是遗漏。

---

## Q5 对 UE 的含义：最小接入合同

### 5.1 必需消息（引擎无关部分）

| 消息 | 必填 | 约束 | 证据 |
|---|---|---|---|
| `raw_fact_event` | 外层 `{message_type, payload}`；payload 中 `fact_family`、`fact_type`、`producer_ts:int`、`room_id`、`scene_id`、`zone_id`、`source{system 必填; layer/actor_id/object_id/environment_id}`、`targets{…}` | 可选：`relation_type`、`world{position[3],distance_m,state_before/after}`、`observability`、`acoustics`、`effect_kind∈{set,clear,replace,pulse}`、`subject_key`、`ttl_ms`、`causation_id/correlation_id`、capture 七个字段、`source_ref_lineage`、`l1_provider_refs` | `raw_fact.py:21-85` |
| `websocket_session_bind` | `credential_kind∈{trusted_local_launch,authenticated_session}`、`credential`、`protocol_version≥1`、`capability_offer?` | 每个连接只能绑定一次；返回 `allowed_actor_refs` 和 lease | `backend/app/services/websocket_session_auth_service.py:27-35`；`main.py:5250-5282` |
| `embodied_controller_bind` | `credential_kind`、`credential`、`actor_id`、`controller_instance_id`、`protocol_version`（`extra=forbid`） | 返回 `embodied_controller_bound`，包含 `connection_epoch` | `embodied_controller_auth_service.py:13-23`；`main.py:5222-5248` |
| `embodied_spatial_resume_request` | 只有 `{actor_id}` | 需要已绑定的 controller；返回 scope 身份、`connection_epoch` 和应从哪个位置续接 | `main.py:5194-5204`；`embodied_spatial_source.py:161-174` |
| `embodied_spatial_sample` | `actor_id, room_id, scene_id, scene_instance_id, zone_id, scene_revision≥1, connection_epoch≥1, physics_tick≥1, position[3]`（strict，禁止多余字段） | scope 只能由后端内部写定，客户端不能注册；同一 binding 内 `physics_tick` 严格递增；**新 binding 的首个样本必须等于上次已接纳位置**；位移不得超过 `max_speed × min(后端经过时间, tick差/tps)`；幂等键是 `(process_epoch, binding_id, physics_tick)`，完全重复返回原 receipt，内容变化的重复被拒；后端重启后旧样本作废 | `embodied_spatial_source.py:39-82,176-232`；10-20 设计第7–9行 |
| `runtime_enqueue`（如果走认知排队路径） | 包装后的 command | 校验 binding pin 和 `character:<actor>` 是否属于 `allowed_actor_refs` | `main.py:4176-4190, 649-656` |
| `coordination_signal`（可选） | — | 只有绑定活跃、actor 获准、`source.system == "character_actor"` 时才保留，否则剥离 | `main.py:4541-4568` |

### 5.2 引擎无关和带 Godot 假设的部分

| 引擎无关（UE 照搬） | 带 Godot 假设（UE 必须重定义） |
|---|---|
| raw_fact 信封结构、family/effect_kind 语义、TTL 语义 | `producer_ts = Time.get_ticks_msec()`（引擎进程启动后的毫秒数，`FactEnvelopeBuilder.gd:36`） |
| 鉴权三件套：session bind、controller bind、connection_epoch | `physics_tick` 来自 `Engine.get_physics_frames()` 或 actor 自增计数（`CharacterActor.gd:194,281`）；UE 需要给出对应的物理步计数并声明 tps |
| spatial sample 的连续性和幂等规则 | 前向为 `-global_basis.z`（`CharacterActor.gd:548`）；UE 是 +X 前、Z 上，左手系，单位 cm；后端 `position` 默认按米，需要显式转换 |
| capture 时钟契约（字段已在后端模型里） | 眼高 1.4 / 目标 0.8 的 LOS 常量（`CharacterActor.gd:731-732`） |
| | `res://` artifact 路径、`node_path:` 和 `runtime://node` 引用格式（`SceneSpaceModelExtractor.gd:27-36,92-95`） |
| | `/root/BackendBridge`、`/root/LocalPresentationBus` 单例路径（`RawFactEmitter.gd:16-17`） |
| | 节点名启发式（pillar/wall/greybox/interactiveobject）与 `obj_letter` 回退（`SceneSpaceModelExtractor.gd:47-78`） |
| | 默认 `room_demo/scene_demo/zone_focus` 被硬编码在 Godot 与后端投影层（`FactProjectionBridge.gd:29-30`；`l1_fact_projection.py:136-137`） |
| | 信任凭证经环境变量 `PARALLS_EMBODIED_CONTROLLER_ENROLLMENT_JSON` 注入（`scripts/autoload/BackendBridge.gd:131-152`）——机制可沿用，变量名属于 Godot 宿主约定 |

### 5.3 与 v2 UE 规格的冲突点（需先裁决）

1. **坐标入账节奏**：`embodied_spatial_sample` 每个已接纳样本都 append 到 `GameplayEventStore`（`embodied_spatial_source.py:221-231`）。v2《UE接入规格》§五要求 Actor 坐标“绝对不能每帧写账”，位置只在 `step`（语义点）提交。设计没有规定采样频率。UE 接入前必须定下采样触发条件（语义点或限频）。
2. **Presence 位置承认的宿主**：v2 §三把“Presence 的位置承认”列为 UE 托管 Owner（authoritative）。10-20 设计则是“后端 admission 把已鉴权样本变成有界证据”，后端是写入方。两者的 authority 位置不同，需要在 Owner Manifest 里明确。
3. v2 UE 规格**没有任何感知/可见性章节**（全文 grep“感知/可见/视线”只命中无关条目）。感知上抛在 v2 中的上位约束只有《02-Agent接入规格》§三、§六。

---

## Q6 建议保留与修正

### 应当保留

1. **“产事实/运输/推断”三段和 Per-Character 必须在后端的禁令**（full-phase1 第213–216行；interface Rules）。理由：这是信息不对称和“不允许全知”（v2 Agent §6.4）唯一的工程落点。换引擎不应改变它。
2. **单一 `raw_fact_event` 出口，按 `fact_family` 路由**（06-06 §6、验收2–4）。理由：UE 只需实现一个序列化面，新增家族不必新增顶层消息。
3. **`effect_kind/subject_key/ttl_ms` 状态语义，以及“显式 clear 优先、TTL 只做兜底”**（06-07、06-07 TTL）。理由：解决陈旧状态和重连重播是引擎无关的需求；UE 断线重连（v2 §六）可以直接复用。
4. **spatial sample 的鉴权与连续性模型**（scope 由后端内部写定、首样本必须等于上次位置、后端单调时间限速、精确幂等）。理由：它把“客户端报位置”约束成有界证据，满足 v2“断线不放宽权限”的要求（§六禁止降级）。
5. **capture 时钟契约的字段分工**（07-05 §4.1）。理由：这是 v2“五个节奏不混”的具体化，只是还没落地。

### 应当修正

1. **明确测量与判定的分工**：引擎只上报测量（观察者姿态、目标点、射线结果和遮挡物引用、距离、光照采样），也可以只上报事实，由后端在空间模型上计算；“谁看见/清晰度/确定度”由后端过滤器决定。理由：设计目前只有禁令，没有正向合同（Q1.2）；D1 和 D3 都源于这个空白。UE 方案要先写出这份正向合同。
2. **视觉事实恢复成“世界可见变化 + fan-out 到全部潜在观察者”**，撤回“只投给 source”的特例，或把它拆成“A 的注视行为”事实加上“观察者是谁”的过滤结果。理由：v2 Agent §12.2 P4 要求第三方感知；当前设计下，旁观者永远收不到。
3. **引擎上报的时间改成显式 `clock_domain = <engine>_physics` + `source_frame_index`，由后端在接收时打 `monotonic_tick`（后端单调时间）**；`wall_clock_ts` 不再由 `producer_ts` 填充；TTL 截止改用后端接收时间。理由：规格09 规定客户端时间戳不决定权威结算，10-20 已经用后端单调时间限速，raw_fact 应当一致。
4. **给 raw_fact 加 `event_id`（或 `dedupe_key`）和后端幂等，并要求 session 绑定、source actor 在 `allowed_actor_refs` 内**。理由：主项目信封要求 `event_id`；目前主路径对 raw_fact 不鉴权（D8）。UE 作为另一个宿主接入后，伪造来源的风险会扩大。
5. **把 `observability` 收窄为“事实的理论可感通道”，并删除或重命名单布尔的 `occluded`**，改为带观察者维度的结构（或者只出现在“测量”消息里）。理由：现在同一个字段在 Godot、后端投影层和设计文本中有三种含义（D4）。

---

## 证据表（汇总）

| 编号 | 断言 | 证据 |
|---|---|---|
| E1 | L1 不得声明谁确实感知到 | `docs/superpowers/specs/2026-06-08-system-l1-full-phase1-implementation-design.md:100-105` |
| E2 | 不得在 Godot 生成候选或私有感知 | 同上 `:213-216`；`2026-06-08-system-l1-to-l2-interface-design.md:57-58` |
| E3 | 不得把过滤推回 Godot | `2026-06-08-stage-b-per-character-filtering-design.md:240`；`2026-06-08-l1-main-project-alignment-migration-design.md:343` |
| E4 | 过滤器应考虑 LOS/遮挡钩子、朝向、距离、zone | alignment `:152-158`；主项目 `事件总线/04` `:95-103` |
| E5 | 遮挡数学没有冻结 | alignment `:332` |
| E6 | observability 原意是理论可感通道 | 主项目 `事件总线/04` `:44` |
| E7 | 规范信封含 observability，由 Adapter 填写 | 06-06 `:119-125, 250-286` |
| E8 | effect_kind/subject_key/ttl_ms 的设计意图 | 06-07 `:44-130` |
| E9 | 时钟字段的职责 | 07-05 时钟契约 §4.1、§5 |
| E10 | 客户端时间戳不决定权威结算 | `docs/10月分析/规格/09-…规格.md:51` |
| E11 | 空间采样 Godot 生产者有意延后 | `2026-10-20-embodied-spatial-source-design.md:3,56`；plan 第4步 |
| E12 | Godot 本地视锥 + LOS 后发 gaze | `scripts/character/CharacterActor.gd:810-847,726-743`；`ActorPerceptionSampler.gd:36-42` |
| E13 | 后端视觉只投 source | `backend/app/main.py:8507-8513`；`per_character_percept_filter.py:11-13`；commit `288d91d6` |
| E14 | 朝向恒真、clarity 恒为 1 | `per_character_percept_filter.py:27-34`；`main.py:8522` |
| E15 | producer_ts 兼作单调 tick 和墙钟 | `backend/app/models/raw_fact.py:96-103`；`FactEnvelopeBuilder.gd:36` |
| E16 | TTL 用客户端时钟 | `spatial_access_fact_handler.py:20,41-52,95-96` |
| E17 | raw_fact 主路径不校验绑定 | `main.py:4314-4320,5565-5608` |
| E18 | 空间样本合同 | `backend/app/world_runtime/embodied_spatial_source.py:39-82,176-232` |
| E19 | 控制器绑定合同 | `embodied_controller_auth_service.py:13-23`；`main.py:5222-5248` |
| E20 | v2 三道过滤，第2、3道须真实生效 | Paralls-docs `architecture-v2/05-运行时接入/02-Agent接入规格.md` §6.1–6.2、§11.2、§12.2 |
| E21 | v2：坐标不每帧写账；UE Tick 不是世界时间 | 同目录 `01-UE接入规格.md` §五、§十 |
| E22 | G1：Godot 空间采样未验收 | Paralls-docs `docs/architecture-v2/09-验收/G1-status-2026-11-10.md:36` |

## 未核实项

- `LayaCharacterRuntimeDemo.gd` 的扁平 payload 是否真的被 `RawFactEvent` 拒绝（未运行）。
- `BackendBridge.gd` 收到 `embodied_controller_bound` 后是否保存 `connection_epoch`，供样本使用（只读了第1–160行和第448–460行附近的发送逻辑）。
- `docs/10月分析/角色/05/06/07/12` 只按关键词抽读了相关段落，没有通读全文；其中没有发现与本结论冲突的条文，但不保证没有遗漏。
- 06-08 子计划（visual-fact-system、spatial-audio、runtime-wired-remaining-emitters 等 plan）只读了 Stage B plan，其余 plan 没有逐份读；结论以对应 spec 为准。
- 2026-09-23 计划（982 行）没有读，只读了对应 spec 的所有权表和输入冲突规则。
- 主项目 `视觉事实系统/12` 只读了 §4.9–4.12，`事件总线/07` 没有读到可见性相关条文。
- `l1_perception.py` 对 clarity/certainty 的下游使用只用 grep 看过阈值（第70–79行），没有核对完整逻辑。
