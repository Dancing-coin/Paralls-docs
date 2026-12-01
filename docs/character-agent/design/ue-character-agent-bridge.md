# UE 与角色智能体接入合同

- 状态：线 1/线 2 联调设计草案。本文提出的新字段和消息不是现有生产合同。
- 静态核对基线：2026-12-01 只读核对产品仓库 HEAD `b9fc0cdb`。范围包括 `backend/app/main.py`、`backend/app/models/raw_fact.py`、`backend/app/services/websocket_session_auth_service.py`、`backend/app/character_agent/models/character_execution.py`、`models/action_capability.py`、`execution/l4_adapter.py`、`runtime/runtime_loop.py` 和 `models/speech_lifecycle.py`。这是接口代码核查，不代表运行验收。
- 目标：同一 UE 场景可并行承载多个角色智能体，每条消息能追溯到获准角色、当前身体、有效期及真实执行结果。
- 边界：UE 负责具身、传感、资源准入、本地仲裁与现场证据。线 1 负责认知、私有 percept admission、L3/L4 与 shared wire。领域 owner 负责游戏事实提交。

## 1. 传输层约定

协作的核心是 actor 级语义合同和证据闭环，scene WebSocket 只是承载方式。现有 websocket session binding 可以携带服务端授权的多个 allowed_actor_refs，所以建议一个场景会话复用连接，消息和队列仍按 actor_ref 隔离。

此决定依赖部署凭证确实授权该场景中的多个 agent actor。不能由 UE 在 session bind payload 里自行扩大范围。若部署凭证按角色签发，允许使用多条连接，但 actor/runtime、observer、capability、execution、feedback、clock 与 authority 语义不变。当前无需为连接复用单独新建 broker。

## 2. 身份与激活

| 字段/引用 | 所属边界 | 规则 |
|---|---|---|
| actor_ref | 角色身份 owner | 稳定身份，沿用 character:<id>。不使用 UObject 指针、Actor 名或场景序号 |
| session_ref / connection_epoch / allowed_actor_refs | 后端 session auth | 连接、代次、授权 actor 集由后端凭证决定，客户端不能扩大 |
| runtime_id | 后端角色 runtime | 当前角色运行实例。能力投影与 CompositeActionPlan 已使用 |
| scene_id / scene_instance_ref | UE 场景 owner | raw fact 已含 scene_id；一次运行的 scene instance 引用待统一 |
| Pawn 弱引用 / spawn_generation | UE 本地 registry | 当前物理身体及其生成代次，不上 wire |
| binding_revision | UE/角色绑定 owner | Pawn 绑定、重生或换绑后变化。旧消息必须因 stale binding 被拒绝 |
| controller binding / control_generation | controller auth / UE 仲裁 | controller binding 只证明人类控制授权。control generation 标识当前主动命令源 |

UE 场景 registry 维护 actor_ref → runtime_id + Pawn + spawn_generation + binding_revision + control mode/generation。一份 session 可承载多个 actor，但其每条消息都必须按 actor_ref 再授权，角色状态不得存在共享的“当前 actor”字段。

现有 websocket_session_bind 建立 session 和 actor scope。embodied_controller_bind 建立玩家 controller 授权。查到的一般路由没有“agent runtime 已激活并绑定到当前 UE Pawn”的握手。玩家输入路径能内部触发激活，不等同通用 UE 接口。线 1 需复用并说明现有 activation service，或定义 typed actor-runtime bind 返回 actor_ref、runtime_id、active state、runtime lease 与 epoch。Pawn bind、玩家 controller bind 和 agent activation 是独立状态。

## 3. 当前消息地图与实际缺口

当前外层 envelope 是 {message_type, payload}，parser 严格验证。保持外层结构，新增字段必须进入显式版本化的 payload 模型。

| 方向 | 当前合同 | 当前证据 | 待接内容 |
|---|---|---|---|
| UE → Backend session | websocket_session_bind / websocket_session_bound | protocol_version、credential、session_ref、allowed_actor_refs、connection_epoch、lease | 多角色 credential 签发和续期范围由部署 owner 确认 |
| UE → Backend 观测 | raw_fact_event / RawFactEvent；embodied_spatial_sample | raw fact 有 scene、source/target、时钟、capture/sample refs、effect_kind/TTL。spatial sample 用于既有移动/恢复路由 | RawFactEvent 没有 typed observer actor、sensor channel/result、observation schema version 或显式 event_id。感知设计字段尚未进入生产 admission |
| UE → Backend 能力 | ActionCapabilityProjection / ActionCapability | 结构模型有 actor/runtime、projection revision/expiry、capability status、typed params、targets、claims、realization ref；runtime 暴露 capability reader setter | 当前未发现生产宿主注册可信 UE reader 的路径。现有 setter 调用来自测试；能力投影不能据此视为生产候选来源 |
| Backend → UE 单项动作 | character_agent_execution / CharacterExecutionContract | 下行 route 有消息；合同含语义 intent/action、target refs、claims、commitment、revision vectors、idempotency/correlation；Task 6 已有冻结 L3 candidate digest/revision 与 L4 复核证据 | UE 仍需在入队与启动时核验本地 capability revision、资源、目标和取消代次，并回报真实 consumer lifecycle |
| Backend → UE 复合动作 | CompositeActionPlan、step/edge、验证器 | 模型在 models/action_capability.py | 模型不等同 production producer、WS route、UE consumer。具体下行 payload 尚待两线冻结 |
| Backend → UE cancel | commitment window / cancel_generation | 复合模型有 cancel_generation | 未确认统一 cancel route、作用域和回执，需要线 1/2 定合同 |
| UE → Backend 执行反馈 | CharacterExecutionFeedback；l4_adapter.accept_execution_feedback | 模型和原 L4 adapter admission method 存在 | 当前未发现通用 execution feedback WebSocket ingress。feedback identity、plan/step 关联、幂等、过期/取消 admission 与持久回执仍须线 1 接通 |
| UE → domain owner | raw fact / embodied lifecycle/outcome | 领域事实及局部交互模型存在 | 各领域 commit 由原 owner 承认。动画 completed 不等于 gameplay committed |
| UE → Backend 播放回执 | character_agent_speech_playback_receipt / SpeechPlaybackReceipt | 当前入口字段是 speech_ref、speaker、receiver、stage、receipt_id、producer_ts；双方都须在 session scope | 分布式场景的唯一播放观测节点未定。设备/解码失败没有上述 stage |
| UE → Backend 玩家决议 | character_agent_suggestion_decision | 已有接受/拒绝入口 | 接受后须以 player 命令源重新 admission，不能伪报 agent 执行 |

### Observer payload

感知设计建议沿用 raw_fact_event，但当前 RawFactEvent 未声明 observer 字段。按其 Pydantic 默认 extra 规则，未声明字段可能在通用编译前丢弃。线 1 应显式扩展 RawFactEvent，并在通用 fact/percept compiler 之前完成观测准入。

版本化 observer evidence 至少包含 observation schema version、event_id、phenomenon_ref、observer_actor_ref、binding_revision、connection_epoch、observer stream sequence、sensor_channel、sample_result、capture/sample ref 与 source clock。一次世界现象对应多份独立 observer measurement。同一现象只有经过各自 admission 后才能进入各角色 private context。重复上报复用首次 admission 和 deadline。视野 clear 后迟到的旧 visible 样本不得复活视野，墙后实时位置不得随丢失事件泄露。具体视听语义沿用[UE 角色感知设计](ue-character-perception.md)。

## 4. 推荐的多角色场景桥接

~~~mermaid
flowchart LR
  SC["UE scene bridge / session"] --> A["actor A binding + private queue"]
  SC --> B["actor B binding + private queue"]
  A --> AS["A sensors + projection + action"]
  B --> BS["B sensors + projection + action"]
  SC <-->|"actor scoped messages"| AUTH["backend session auth"]
  AUTH --> AR["actor A private runtime"]
  AUTH --> BR["actor B private runtime"]
  AS --> AUTH
  BS --> AUTH
  AS --> OWN["existing domain owners"]
  BS --> OWN
~~~

场景级 transport 只共享网络。消息进队后须同时通过 session actor scope、UE binding revision、runtime_id、控制代次、目标/状态 revision 与 expiry。Pawn、AnimInstance、AudioComponent 与仲裁器只在规定的 UE 线程访问。Pawn 失效后不得按 Actor 名重新查找并把旧请求投递给同名新 Pawn。

### 主要往返

~~~mermaid
sequenceDiagram
  participant U as UE scene bridge
  participant S as session auth
  participant R as actor runtime
  participant X as UE adapter/arbiter
  participant O as domain owner
  U->>S: websocket_session_bind(credential)
  S-->>U: websocket_session_bound(actor scope, epoch, lease)
  U->>R: actor runtime/Pawn bind (contract to define)
  R-->>U: actor_ref, runtime_id, active, lease
  U->>R: actor capability projection
  U->>R: versioned observer evidence
  R-->>U: character_agent_execution
  U->>X: actor/time/capability/target admission
  X-->>U: real local lifecycle feedback
  X->>O: registered domain action/evidence
  O-->>U: authority receipt or rejection
  U->>R: execution feedback + authority reference
  R-->>U: speech response + lease
  U->>U: playback at authorized audio owner
  U->>R: receiver playback receipt
~~~

## 5. 时效、执行与结果

### 时钟

producer_ts 存在于 raw fact、execution 和 speech receipt，但字段同名不代表时钟域相同。UE 与后端 monotonic tick 不可直接比较。双方需声明 clock_domain，以 session calibration 的偏移界计算最坏样本年龄和剩余期限。UE 用收到的剩余时长建立本地 monotonic deadline。重复消息重用首次 deadline，不得续期。

CharacterExecutionContract 用 producer_ts + commitment_ms 得到期限，但模型中没有 clock domain。SpeechLease.expires_at_monotonic 属于后端 runtime，UE 不能与本地 clock 比较。线 1 需冻结转换/剩余期限语义后，才可把它用于 UE admission。

### 动作执行与双轴回执

单项 L4 流程是身份、控制权和幂等校验，检查时效及 capability revision，检查 target/state/preconditions，把语义请求交唯一仲裁和身体入口，启动前二次复核，再由真实 consumer 驱动 qualified asset。语义 ID 映射到 UE 本地 realization ref。wire 不传 Transform、骨骼、Montage 名或任意 Blueprint function。

组合计划按 plan_ref + step_ref 记录。每步启动时再检查 capability、目标、claims 和取消代次；fallback 重新 admission。共享门、物件、梯格还需要领域 reservation/authority。不同角色本地各自仲裁通过不等于跨角色提交成功。

| 轴 | 含义 |
|---|---|
| local lifecycle | queued/accepted/startup/active/recovery/completed/interrupted/failed/blocked/cancelled/expired。completed 只表示 UE 实现结束 |
| domain authority | pending/predicted/committed/rejected 或领域 owner 的已登记结果。仅 owner receipt 能承认世界效果 |

现有 CharacterExecutionFeedback 无显式 feedback ID、plan/step ref、binding revision 和 clock domain。建议线 1 在 l4_adapter admission 后发布 versioned feedback ingress，冻结逐步关联和幂等后再让 UE 实现 serializer。UE 不应先自行扩 JSON。

### 语音

speech lease 确认 speaker/request/audience 和后端时效。真实播放才报 started，实际完成/中断才报 corresponding receipt。现有服务要求 session 授权 speaker 与 receiver。listen server、dedicated server 与 owning client 中谁是播放 observer 尚须冻结。服务器播放回调不证明客户端玩家听见；playback receipt 不等于 receiver 理解内容。每个 listener 的空间可达性与台词权限分别准入。设备失败需要映射至已登记 failure result。

## 6. 激活、接管与恢复

- agent runtime activation 表示后端是否调度认知；Pawn binding 表示 UE 身体映射；controller binding 表示人类授权，三者互不推导。
- 玩家接管先递增 control generation、关掉 agent 主动 admission，再按安全点中断或结束 in-flight action。玩家接受 suggestion 后，命令以 player source 重新验证。
- 断线后停止新远端 action/lease。本地已接纳且未过期的动作按本地 policy 收束。身体反应仍经过同一仲裁，不产生领域 authority。
- 重连先获得新 session/epoch 与 actor scope，再核对 runtime/Pawn binding，对账动作/authority 终态，然后提交有效终态与当前观测基线，刷新能力 projection 后才开放新远端命令。
- 旧 epoch 的 action、sample 或 audio 不得恢复执行、视野或 lease。未知的领域效果由领域 owner 对账，不能由 UE 推定成功。

## 7. 线 1 与线 2 的协作方式

两线并行实现，但不分别定义共享 wire。建议工作节奏是：线 1 冻结语义、schema 和后端 admission；线 2 从 UE 当前角色、传感器和合格资源实现 adapter；双方用同一组 JSON fixtures 和版本化状态轨迹联调。

| 接口 | 线 1 交付 | 线 2 交付 | 联合验收 |
|---|---|---|---|
| runtime/Pawn binding | 指定 activation owner/接口，说明 actor、runtime、lease、撤销、epoch | actor_ref 绑定当前 Pawn incarnation，控制源切换 | 重生/接管后旧消息被拒绝，其他角色不受影响 |
| observation | typed observer schema、private admission、来源白名单、TTL/时钟、重复/乱序判定 | UE Sight/hearing/玩法事件按 observer 采样并序列化 | 同一现象 A 看见、B 墙后，各自只获准入后的证据 |
| capability → L4 | 将 projection 接入 production candidate/L3/L4 admission，让合同 pin actor/runtime/projection revision/expiry | 从实际资源资格和角色状态发布能力，消费语义动作与复合步骤 | 资源变化后旧 revision 被拒绝；projection 确实影响后端候选与执行准入 |
| execution feedback | 提供 WebSocket ingress、l4_adapter admission/idempotency、step 引用和终态语义 | 从真实执行器/动画/运动/Owner receipt 生成反馈 | 可追踪 accepted、真实消费、打断和领域 committed/rejected |
| speech | 合法受众内容/lease、播放回执和接收者 private percept 路由 | 选择实际音频 owner，回传真实播放状态和 receiver 可达测量 | 分辨合成、起播、完成、打断、听见和获得词句 |

### 先闭合 production admission，再让新 projection 控制认知

Task 6 已沿原 candidate/L4 owner 验证冻结候选及 digest/revision 复核。当前缺口集中在可信宿主 capability reader 的生产注册、逐步 UE execution feedback ingress 与真实引擎 consumer。生产单动作 candidate 仍由既有宿主目录/DecisionContext 提供，runtime reader setter 尚无生产来源。合作应保持单一准入 owner：

1. 线 1 维护现有冻结 candidate 与 L4 admission owner，并发布 reader 注册、快照字段、revision/expiry/cancel pins 和拒绝结果。
2. 线 2 可立即用固定 fixture 驱动 UE adapter，验证语义 action 到本地 realization、claims、真实资源、启动复核和本地 lifecycle。fixture 通过仅是 UE adapter 证据。
3. 线 1 接通生产可信 capability source 后，联合验证投影确实约束现有 candidate/L3/L4 admission。不得另建可绕过原 owner 的候选 writer，也不得把模型字段存在视为生产接线。
4. 线 1 发布 feedback ingress 与 step identity 后，线 2 才接入线上逐步回执、复合动作取消/fallback 和持久对账。

### 按接口一起交付

- **感知**　线 2 报世界现象与逐观察者测量。线 1 校验来源、版本、actor binding、顺序和 TTL，才写角色私有 percept。UE 本地 Boss 反应可以在后端 admission 等待期间依有效采样运行。线 2 不把隐藏 World 状态直接投进某个角色输入，线 1 不由共享 raw fact 推断所有角色都知道。
- **动作**　线 2 是当前 UE 能力与本地结果的事实来源，线 1 冻结能力/组合语义并让 L3/L4 使用。L4 只发语义 action、typed params、targets、revision、claims、expiry/cancel/fallback；UE 不接收任意函数、clip、骨骼或 transform。UE 在入队和启动时重验后，以现有 action owner 提交 gameplay effect。
- **回执**　线 2 按真实 consumer 生命周期报 started/completed/interrupted/failed/suppressed/unsupported 等已登记状态，并关联 contract/plan/step。线 1 负责身份、去重、时效与状态机 admission；领域 owner 单独承认最终世界效果。测试 fixture 通过不算 production feedback route 已接通。
- **共用变更控制**　任何 schema 变化由一方提案，逐字段确认后由线 1 发布模型、样例和拒绝码，线 2 使用同一样例验证 UE reader/writer。字段兼容由模型和版本明确实现，不能依赖未声明字段恰好被忽略。
- **端到端对照**　固定一条 trace 同时记录 actor/runtime/binding、观测、projection、L4、UE admission、执行 lifecycle、domain receipt 和新 percept。后端聚焦测试由线 1 签收；UE automation/PIE 和 Guoshang 5.8.4 运行由线 2 签收；全链路证据由双方共同签收。

### 推荐联调顺序

1. 最小 actor/runtime/Pawn identity fixture 与 control generation。
2. Task 6 优先交付一个合格资源、一个 semantic action、UE capability adapter、本地仲裁与 lifecycle 证据。
3. Task 7 并行交付两份登记音频、真实本地播放 owner、lease fixture 和播放阶段记录。
4. 线 1 注册可信 capability reader 与 feedback ingress 后，联调 Task 6 的 candidate/L4 pins、authority receipt，再开放复合动作、取消和 fallback。
5. Observer schema/private percept 与 Task 7 接收者可达性，先做遮挡、错角色、墙后及过期负测。
6. 扩展到第二个 UE 角色、parallel claims、玩家接管、断连与恢复，完成 U2-09。
7. 扩展动作/表现、容量、打包与 Presence 按 U2-10–U2-12 分别验收。

感知本地墙测可并行开发，但“UE 采样成功”和“角色智能体获得私有 percept”是不同门。复合计划在单步 feedback、step identity 和 production L4 consumer 接通后再开放，以免计划状态无法逐步对账。

仍需线 1/2 冻结的具体项包括 runtime activation 接口、observer schema、projection 发布与 revision pin、composite/cancel/feedback payload、clock/lease 剩余期限以及不同网络部署下的 playback observer。线 1 后端测试不替代 UE 验收。完整任务见[线 2 UE 接入计划](../plans/ue-character-agent-integration.md)。
