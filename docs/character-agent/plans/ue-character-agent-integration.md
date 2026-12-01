# 线 2 · UE 角色智能体接入实施计划

状态为实施计划，UE adapter、资源接线与运行验收仍待实施。本文负责 UE 端任务顺序、跨线依赖和验收。共享角色语义、感知、动作底座、表达及世界事实的权威定义由所链接的设计规格负责。正式交付工程为 Guoshang，目标引擎版本为 UE 5.8.4。

## 1. 产品目标与交付范围

在同一 UE 场景激活多个角色。每个角色拥有独立的身份、感知、决策上下文、身体和声音。一个已激活的角色智能体只向它绑定的角色提交主动行为。角色能根据自己看到、听到、接触到的事情主动接近、回避、战斗、交互、说话，借语气、视线、表情和手势表现意图。模型思考期间，身体持续执行已接纳的动作，并对有证据的身体事件及时反应。玩家可以接管同一具身体，也可以把控制权交回。

“支持言行举止”落实为按角色登记的能力目录。每项能力要有语义、参数、可用条件、所需资源、执行方式、可中断点和可核验的结果。智能体可以用已登记的能力组合新行为。角色因装备、伤势、环境或资源变化而失去能力时，下一份投影反映变化，待执行步骤重新准入。新增一种动作、感官或表现时，沿同一登记和验证路径接入。

| 交付阶段 | 角色体验 | 最小运行证据 |
|---|---|---|
| A · 本地具身 | 有独立身体和视角，能看见、失去、再发现玩家，能追踪、转身、移动、接触、受击及中断 | Guoshang 隔离测试图。玩家绕墙时角色搜索最后确认位置，有效动作经单一身体入口 |
| B · 双角色在线闭环 | 两名激活 NPC 同场，能各自感知、行动、交流，玩家能接管其中一名 | 生产会话下的身份、能力、percept、L4、实播及回执全链。两者并行动作与交流，彼此获得各自的证据 |
| C · 完整能力与产品化 | 县城角色能感知军情、传令、操作场景和参与攻防。按角色配备扩展移动、语音输入、表情及玩家感官反馈 | Guoshang 正式代表场景、产品目标平台、并发与恢复实测。每项能力有登记、绑定与运行证据 |
| D · Presence 权威迁移 | 合格的近场位置承认可在 UE 宿主提交，并能与远场或后端交接 | B4 前置与恢复条件通过，位置流完成等价性、单 writer、断线和交接验收 |

阶段 A 包含 U2-01 至 U2-06 的 Guoshang 本地范围和 U2-07 的最小音频样例，可使用固定输入或夹具跑通真实 UE 身体、动作资源和播放。阶段 B 使用真实线 1 会话及决策接缝。阶段 C 由 U2-08、U2-10、U2-11 交付，可按动作族逐批接入。阶段 D 独立执行。县城切片的玩法范围使用现行 PRD。Boss 是可独立测试的角色行为模板，测试图可复用同一套感知和执行接缝。 [县城守城 PRD](../../PRD/玩法系统/05-第一阶段县城守城Demo设计与执行路线.md) · [角色智能体总体路线](../roadmap/completion.md)

## 2. 当前基线

| 对象 | 已有证据 | 线 2 接缝 |
|---|---|---|
| Guoshang 5.8.4，静态核查提交 4cdb3a4 | Source/mcp/Variant_Strategy/ 中 BattlePlayerController.cpp 直接发移动和冲锋，BattleRiderCharacter.cpp 持有冲锋，BattleUnit.cpp 引用现有 AnimBP | 接入通用角色绑定、单一动作入口、感知采样、能力投影、资源绑定和回执。迁入口时保留现有玩家移动与冲锋体验 |
| 当前连接的 projecttestmeta 5.9 | PIE 模板中有玩家与敌人 Pawn、StateTree、寻路、战斗 AnimBP 和 Montage。观察到敌人可通过玩家 Pawn 选目标，现有 Montage 回调合并中断与正常结束。样本敌人无 AIPerceptionComponent | 可验证工具与模板路径。Guoshang 的 C++、动画、物理步长和能力接入需独立运行 |
| 线 1 产品仓库 HEAD `b9fc0cdb`（2026-12-01 只读复核） | 已有 session/controller bind、spatial sample/resume、raw fact、L4 execution、suggestion decision、speech playback receipt。Task 6 已绑定冻结 L3 candidate digest/revision 并由原 L4 路径复核；`ActionCapabilityProjection`、`CompositeActionPlan`、`CharacterExecutionFeedback` 结构与部分 owner admission 已存在 | runtime capability reader 只有 setter 与测试注入，尚无生产注册的可信 UE 能力源。observer schema 尚未进入 `RawFactEvent` 正式 admission。通用 execution feedback WebSocket ingress 尚缺。复合合同的 UE consumer、逐步领域回执、真实 TTS/UE 播放及听者感知待跨线实施与运行验收 |
| Godot 线 3 | 有 actor、adapter、仲裁、表现等垂直切片及事实上抛实践 | 复用共享语义和经确认的合成测试向量。UE 使用自身传感、移动、动画和音频实现，各引擎独立记录验收 |

线 1 的语义与阶段状态以总计划最新记录及其指定产品分支为准，联调时将实际提交写入证据。后端聚焦测试属于合同证据。Task 6 的 L3 candidate/L4 线 1 owner 路径已有验证，生产 UE capability source、feedback ingress 和引擎执行仍待接线。Task 7 的线 1 内容/lease/TTS 接缝有 focused 证据，实际 provider 内容质量、UE 播放及接收者感知仍待验证。 [总实施计划 Task 6](fast-thinking-chain-implementation.md#task-6实际动作能力动态组合与本地执行边界线-1-后端合同) · [Task 7](fast-thinking-chain-implementation.md#task-7台词tts-与动作并行的接缝线-1-服务端范围) · [UE 动作与感知先行记录](../../superpowers/plans/2026-11-12-ue-action-foundation-and-perception-uplink-plan.md)

## 3. 系统职责与两条闭环

| 系统 | 持有职责 | 接口交付 |
|---|---|---|
| 线 1 角色智能体 | 私有感知准入与认知上下文，Laya/普通/Deep，提案、L3/L4、speech lease、suggestion 和共享 wire 合同 | 给 UE 已绑定、带时效的语义执行与表达请求。消费能力投影、观测、执行反馈、实际播放及建议决议 |
| 线 2 UE | 场景和 Pawn 绑定、空间采样、玩法现象对接、实时身体反应、动作执行与仲裁、动画与音频、端侧证据 | 上行观测与端侧执行证据，接入领域提交接口。按已资格化的资源把语义落到此角色身体 |
| 世界领域 Owner | Presence、Body/LifeState、Equipment、Status、Damage、城门或器物状态、军情送达等事实的最终承认 | 领域命令、revision、事实或拒绝、authority receipt。阶段 A–C 走既有后端 store |
| 线 3 Godot | Godot 侧对应的具身、感知和表现 | 与 UE 使用共享语义和可复用合同样例，各自验收 |

    UE 领域现象 / 逐观察者视听接触采样
      → 会话绑定与事实上抛 → 线 1 准入与角色私有 percept
      → Laya / 普通 / Deep → L3 动作提案 → L4 承诺
      → UE 角色 adapter → 本地仲裁与合成 → 身体与表现
      → 执行反馈、播放回执、领域提交证据 → 下一轮已准入证据

    UE 已登记的碰撞 / 受击 / 失衡等事件
      → 该角色本地被动反应请求 → 同一仲裁与身体入口 → 执行证据
      → 合格现象再按观察者上行

固定模拟 tick 管动作仲裁和本地运动次序。世界语义、合同到期及领域提交按相应 Owner 的时钟约定。渲染、动画事件、音频播放分别提供现场观测。角色身份和控制栅栏贯穿所有路径。 [快慢思考总体规格](../design/fast-thinking-chain.md) · [UE 接入规格](../../architecture-v2/05-运行时接入/01-UE接入规格.md) · [UE 动作底座规格](../../architecture-v2/05-运行时接入/04-UE动作底座规格.md)

## 4. UE 端实施任务

以下路径和组件名用于分配责任，拟建部分以实际实现确认。先复用项目已有入口。Guoshang C++ 新实现拟置于 Source/mcp/CharacterAgent/，引擎自动化用 Source/mcp/Tests/。Blueprint 子类、绑定资产及隔离测试图随各任务建立，实际包路径登记在证据中。每个任务按通过条件选择可复现的自动化或现场用例。下表给出拟实施的位置和输出。

| 实施位置 | 主要职责 | 对应任务 |
|---|---|---|
| 场景级 registry 与后端桥接 | UWorld 生命周期、激活与角色绑定、消息路由和恢复。优先扩展项目已有连接 owner | U2-01、U2-02 |
| Pawn 或 AIController 上的角色感知与 adapter | 原生视听采样、读取玩法事实、能力投影、L4 接收和逐步反馈。Pawn 销毁时清理观察者和动作资源 | U2-03、U2-05、U2-06 |
| 现有 Pawn、Controller、运动组件及 AnimBP | 单一动作入口、claims 和合成、Motor、资源绑定、动作和表现生命周期 | U2-04、U2-05、U2-06、U2-08、U2-10 |
| Source/mcp/Speech/ 及项目输入/音频路径 | 音频播放、采集、PCM/WAV 处理及空间声源。场景桥接复用会话边界 | U2-07、U2-08 |
| Source/mcp/Tests/、隔离测试图及执行证据 | 测试固定输入、观察者隔离、故障恢复、真实资源和产品容量 | U2-00、U2-09、U2-11、U2-12 |

### U2-00 · 锁定集成基线和跨线样例

依赖为现有规格。交付由线 2 集成负责人维护，线 1 对其合同项确认。阶段 A 可用样例数据并行开发。

- [ ] 记录 Guoshang 与线 1 提交、UE 版本、实际 Pawn 类与 Controller、移动及动画入口、关卡类型和清单。创建隔离测试图，保留正式关卡的改动边界。
- [ ] 按下表逐项记录 wire 版本、请求与回执字段、认证范围、时效由谁计算、稳定 ID、拒绝码及兼容策略。使用实际序列化器生成共享样例，至少有有效、过期、错角色、重复四类。需扩展的 wire 由线 1 定义和发布。
- [ ] 选择首个角色身体、两套可区分声音和动作集。单个实现任务标注使用夹具或生产接缝，记录版本和证据输出位置。

逐消息现状和缺口见[UE 与角色智能体接入合同](../design/ue-character-agent-bridge.md)。下表作为阶段任务摘要。

| 方向 | 现有入口或模型 | 联调交付 |
|---|---|---|
| 双向会话与控制 | websocket_session_bind、embodied_controller_bind、embodied_spatial_resume_request | 确认 Guoshang 凭证、场景和多 actor 绑定方式。明确 bind、激活、续租、取消、恢复及 revocation 的语义与来源 |
| UE 上行事实与样本 | raw_fact_event、embodied_spatial_sample、per-character filter | 确认观察者测量事实类型、逐观察者绑定及 clock/TTL admission。现有 spatial sample 按移动和恢复用途复用 |
| UE 上行能力、后端下行动作 | ActionCapabilityProjection、character_agent_execution、CharacterExecutionContract、CompositeActionPlan | 动态投影发布及消费路由，L3/L4 对生产能力和组合计划的准入，由线 1 接通 |
| UE 上行执行与决议 | CharacterExecutionFeedback、l4_adapter.accept_execution_feedback、character_agent_suggestion_decision、现有 embodied 生命周期消息 | 明确通用 L4 feedback 和逐步结果如何入站，接入已存在的领域证据路由。按模型映射 lifecycle |
| 双向语音与表现 | L4 speech lease、character_agent_speech_playback_receipt、micro_expression_plan | 演示音频资源与真实 TTS 引用各走已确认的交接，确认每个 receiver 的可达证据和微表现回执的承载 |

通过条件为两端解出同一组样例，身份错配和过期样例得到相同判定。附工程基线与可复现的线 1 联调版本。 [Task 6 / 7 交接](fast-thinking-chain-implementation.md) · [表达闭环设计](../design/expression-loop.md)

### U2-01 · 角色实例、激活和控制权

依赖 U2-00 的身份样例。拟在场景级 registry 和角色 adapter 落地，按 UWorld 隔离注册。

- [ ] 将稳定 actor_ref 与该次生成的 Pawn、world/scene、runtime_id、绑定 revision 关联。临时 Actor 名、类名和迭代顺序只用于调试。实体销毁或重生时更新 incarnation/绑定，复用持久角色身份须经正式绑定。
- [ ] 实现 Inactive、Binding、Active、Suspended 和释放流程。Pawn 就绪、资源可用、身份与角色授权通过后启用控制。每个角色在当前绑定上只有一个主动输入源。角色实例、可绑定 Pawn、控制租约分别记录，激活请求幂等。
- [ ] 用同一控制模式切换入口接收 AI、玩家、已有脚本以及显式配置的保守挂机策略。玩家接管先撤销原主动准入，递增控制代次，按承诺和安全中断点取消或收束在途动作，再开放玩家输入。玩家控制模式的 agent 建议经确认后走玩家请求，建议自身不产生身体命令。交回时重新核验新绑定、能力和证据。
- [ ] 处理 EndPlay、检查点恢复、死亡、跨关卡和流式卸载。注销观察和目标引用，释放对话/动作资源，给在途动作保留可对账的终态。死亡后由 Body/LifeState 投影驱动可用能力。权威 UE 宿主在 B 阶段可以是 standalone，在联机模式落在 UE 游戏服务器，客户端持有输入和表现，跨线凭证留在宿主。

通过条件为同时激活 A 和 B、重复激活 A、错绑 A→B、玩家接管 A、重生与关卡切换可复测。B 的命令、私有感知与语音在 A 切换时独立运行。用旧绑定向新 Pawn 发送动作应有明确拒绝证据。 [玩家控制角色需求](../requirements/thread-design-requirements.md#玩家控制角色的设计判定)

### U2-02 · 传输、时钟与恢复

依赖 U2-00 与 U2-01 的身份接口。场景级连接承载多个角色的消息。可在切片中按现有协议采用多连接，仍使用相同身份与隔离约束。

- [ ] 用连接鉴权限制角色及场景，来信在边界反序列化并校验版本、binding/epoch、重复和有效期。将可执行的类型化消息在固定 tick 进入游戏线程，异步回调通过绑定代次返回。每个角色有独立队列及回执关联。
- [ ] 明确模拟 tick、观察者采样序列和后端时效域。按共享时钟协议映射源时间和剩余 TTL。已排队动作与样本按合同计时，跨进程单调时间用已校验的偏移界处理。控制代次、连接 epoch、绑定及领域 Owner epoch 分别承担各自栅栏。
- [ ] 复用合格消息和回执的稳定引用与幂等规则。关键命令、取消及终态可按合同补传；高频观测按类型合并，持续状态的失效边沿与事件证据保留。限制队列长度并记录拥塞、拒绝和丢弃原因。
- [ ] 断线时暂停接纳新的远端承诺。依据本地已接纳的有效承诺及其风险、取消窗和 Owner 路由收束动作。本地身体反应持续通过仲裁。重连按有效凭证、epoch 和绑定恢复，先对账终态和权威状态，再刷新能力及私有采样基线，最后开放新承诺。

通过条件为注入断网、延迟、乱序、重复、旧 epoch 和恢复，零跨角色、零重复落地、零过期动作复活。带目标或状态变更的动作可关联到原请求和领域结果，重传沿用首次处理。 [UE 接入规格](../../architecture-v2/05-运行时接入/01-UE接入规格.md) · [感知设计](../design/ue-character-perception.md)

### U2-03 · UE 原生感知与角色私有上行

依赖 U2-00 的采样样例和 U2-01 的观察者身份。先用本地感知验证行为，再接 U2-02 和线 1 私有准入。感知配置随角色状态与感官能力生效。

- [ ] 视觉以 AI Perception Sight 或经目标版本验证的等价候选查询缩小集合，用角色眼位、视野、距离、碰撞视线做最终采样。控制器、远端执行目标解析和本地 StateTree 只读取授权目标或最近有效估计。遮挡到丢失通知之间也冻结坐标，复见须有一次新采样。AI Perception 的 listener 丢失位置与最后有效视线位置用墙后移动样例比对。
- [ ] 玩家与 NPC 的行动由同一类语义源报告。移动/姿态取实际运动状态，攻击前摇、持械、转体、交互等由执行、动画和玩法事件 owner 提供有可见条件的线索。采样按可见部位和时段投影。Boss 能知道“看见玩家靠近”“看见他抬手进入可见前摇”，看不清的姿态保留为不确定。输入按键、HUD、镜头、队列中的秘密计划和墙后实时位置不进角色证据。
- [ ] 听觉以脚步、碰撞和实际说话事件为声源，按距离、遮挡与角色状态得出各 listener 的结果。只听见脚步时使用粗略搜索区域。触觉取本角色接触/受力和领域回执。热觉、嗅觉、味觉按已有或待登记的来源、可达关系、受体及置信度扩展。战场号角、消息和传令按声学线索或领域送达分别入账。
- [ ] 同一现象可产生多个观察结果。发给后端的观测带观察者、角色 binding、现象引用、频道、样本和有效性、采样时钟与序列。后端建立该角色私有 percept。通过移动编辑器相机、放入第三观察者和读取 A/B/C 各自上下文验证视角隔离。VLA/VLM 可接角色可见采样做异步补充解释，保留来源和不确定性。
- [ ] 增加按角色切换的调试视图，呈现视锥、命中/遮挡点、当前与最后所见、动作线索来源、听觉范围和已准入 revision。玩家 HUD 只订阅其角色获准的私有反馈。

通过条件为 E1–E3。另加一条红测，在 Sight 丢失事件到达前移动墙后的玩家，移动或瞄准读取的仍是上一有效样本。 [UE 角色感知设计与验收矩阵](../design/ue-character-perception.md)

### U2-04 · 身体、Motor 与资源资格化

依赖 U2-00 的资产小样和 U2-01 的角色入口。拟由角色运动 C++ 和资产 owner 共同交付。最先接当前 CharacterMovement 路径并实测固定步长，对照既有候选选型，使用能满足底座的单一 Motor。

- [ ] 迁移 BattlePlayerController 的移动/冲锋请求与 BattleRiderCharacter 的冲锋执行接缝。玩家输入、路径跟随、角色 agent、脚本、根运动与外部冲量进入三层底座，对同一具身体每 tick 产生一条合成命令和一个运动写者。
- [ ] 以 UE5Mannequin 身体 profile 验证碰撞、脚部 IK、根运动、动作 marker、接触取样和退出。MetaHuman 消费 Manny 姿态，测试外观替换对身体碰撞和事实写入的影响。马使用契约中的独立 profile，接入 U2-10。
- [ ] 建立语义 ID 到合格 action binding 的登记。每项登记 profile、资源/section、可选参数、适用装备及环境、根运动策略、接触 marker、slot 与中断规则、结果举证和报告。资格报告记录资源来源、授权和 UE 实测。缺资源或错骨架时降级能力可用性，保留可诊断原因。表现绑定及物理写入须走各自既有接口。
- [ ] 在 5.8.4 实测暂定 60 TPS。覆盖多个渲染帧率、碰撞、路径跟随、变帧速及卡顿下的根运动与冲量。若候选 Motor 无法满足固定步长约束，按同一接口更换 Motor 并记录比较证据。把 Montage 正常结束、中断、启动失败和资源缺失分别映射回实际执行。

通过条件为 E4、E5。当前玩家移动、转向和冲锋有前后对照。两种外观能复用同一语义动作。每个被启用的资源在目标引擎和测试图实际运行。 [动作底座 · 身体与外观](../../architecture-v2/05-运行时接入/04-UE动作底座/A-身体与外观.md) · [动作底座 · 仲裁与合成](../../architecture-v2/05-运行时接入/04-UE动作底座/B-仲裁与合成.md)

### U2-05 · 动态能力、L4 和逐步回执

依赖 U2-00、U2-01、U2-04，观测目标使用 U2-03 的采样接口。先接单步与回执夹具，再加组合计划及线 1 生产联调。在线请求经过 U2-02 入站边界。

- [ ] 由合格动作注册表、角色状态、装备、环境、可达目标和本地占用生成每角色 ActionCapabilityProjection。投影使用已批准的语义 ID、状态条件、类型参数、目标引用、claims、可用性、revision、expiry 和组合运算。装备或资源变化触发 revision，部分变化按发布策略合并。
- [ ] 目标由稳定 ref、已准入的观察/任务知识以及目标与世界的现值共同解析。可访问的语义目标和服务器内部 Actor 查询分别控制。对看不见的动态实体，执行使用有效的最后估计或已授权目标规则，避免寻路、命中预测和转向侧信道泄露实时位置。
- [ ] 消费 CharacterExecutionContract 并验证角色、承诺窗口、版本、目标与状态。仲裁器以每 tick 一次的确定顺序调度已登记来源，使用一张占用表。跨角色共享门、座位或物体用目标级 reservation 和领域准入。路径、资源、动作和装备可在准入和真正启动间变化，启动以现实状态复核。
- [ ] 组合计划按已登记的 then、parallel 等运算执行。每步启动前重检能力和目标，组内并行动作校验跨槽 claims。按步骤记录等待、启动、结果、回退选择与计划终态，fallback 重新准入，已完成步骤去重。cancel generation、expiry 与不可中断阶段按照合同收束。
- [ ] 生命周期反馈使用 CharacterExecutionFeedback 允许值及约定的计划/步骤引用。受理、启动、活动、恢复与终态按实际情况报告。动画是否结束用 animation_completed，身体与本地结果用 local_feedback_ref，领域变更用 authority_receipt_ref 和状态。在后端 store 模式，UE 的预测或本地反馈可先用于表现，领域结果由 Owner 提交。中断后保留已经承认的接触或作用。

通过条件为 E4–E6。退场路径释放占用，陈旧 revision 与作废 fallback 有明确结果。Register→投影→L4→执行→领域回执能对齐到所用资源和 tick。 [Task 6 合同及交接](fast-thinking-chain-implementation.md)

### U2-06 · 本地反应、过渡动作和玩家辅助

依赖 U2-03、U2-04、U2-05 的单步入口。生产联调时加 U2-02。

- [ ] 为碰撞、受击、失衡、失足及生存反应登记触发、优先级、打断点、持有与恢复。角色在后端 pending 时仍可用有效本地证据做反应。战术反应的自主范围按角色政策登记。原有 AIController、StateTree 或 BT 消费感知与动作结果，主动输出受同一控制权和仲裁约束。
- [ ] 过渡动作和表现请求覆盖停止、恢复、注视、等待以及可选小动作。与玩家输入、当前承诺、讲话或装备操作冲突时按登记规则排队、让出或抑制。取消跨 policy、adapter、动作、表演与语音传播。
- [ ] 玩家辅助接 suggestion 展示、接受、拒绝、取消与过期。接受时由玩家源提交并复核当前条件。按现有私有 percept 投影先验证触觉 HUD、空间音效或手柄反馈，热觉、嗅觉、味觉随合格事实逐类启用。自动小动作、微表情和非命题口癖接玩家偏好开关，必要的身体反应保持可用。

通过条件为 E7。模型延迟时触发有效的本地反应，原承诺的继续/取消有唯一可追踪结果。玩家接管时建议保持建议生命周期。 [快慢思考总体设计](../design/fast-thinking-chain.md) · [玩家控制角色需求](../requirements/thread-design-requirements.md)

### U2-07 · 说话、听见及接收证据

依赖 U2-00、U2-01、U2-02。阶段 A 可使用两套已登记音频夹具验证 UE。阶段 B 接线 1 的 speech lease、音色与真实 TTS。ASR 为 U2-08。

- [ ] 绑定角色 profile、voice_ref 和该角色的空间声源。收齐 audio ref 并验证 speech lease、会话、speaker、目标 receiver、版本和时效后进入按角色/会话的播放调度。实际发声前复核，禁止 late 音频在撤销后启动。取消与卸载通过真实 AudioComponent 或项目所用音频 owner 处理。
- [ ] 接现有 tts_audio.v1 的 ready、stub 和 fallback 状态，按语音规格验证 payload 大小、PCM/WAV 参数与队列预算。UE 可先用短句夹具验证解码与声源。实际 TTS 验收启用语音规格的真实音频配置。播放和接收角色分属不同客户端时，分别记录授权播放节点的观测回执和宿主的接收者可达结果。
- [ ] 按真实播放阶段发回执。回执关联 speech_ref、speaker、receiver、stage、receipt_id，并按共享合同消费其余字段。共享回执仅使用 playback_started、playback_completed、playback_interrupted，沿用 producer_ts 和双方 actor id。启动前的解码或设备失败作为本地结果走已确认的失败路径。现有入口要求会话同时授权 speaker 和 receiver，在 U2-00 确认宿主绑定范围。讲话生命周期、接收者可达以及内容送达分别记录。
- [ ] UE 以角色耳位、声音传播和实际播放片段判断每个接收者。录入可听、不可听或不确定，已播片段与截止时间可追踪。由线 1 按其范围生成接收者的感知和内容可用性。字幕与角色知道的台词按接收权限处理。接收者处在墙后、距离外、播放未启、迟到或中途离开时，保留各自结果。
- [ ] 对同一角色、会话及音频通道执行既有 lease 和冲突约束。跨角色并发与动作并行按动作/音频资源规则验证。真实声源驱动说话状态、口型同步起点和听觉，不用字幕时钟代替播放时钟。

通过条件为 E8。两名 NPC 用稳定且可区分的音色交流。实播、打断、TTS 失败、错 speaker、会话缺任一方授权和墙后接收均有记录。 [表达闭环设计](../design/expression-loop.md) · [ASR 与语音完整接入](../speech/design/asr-and-speech-integration.md) · [音色池设计](../speech/design/voice-pool.md)

### U2-08 · 玩家语音输入与脸、眼、手表现

依赖 U2-06、U2-07。以真实播放和动作资源验证，脸部绑定可与语音接入并行准备。

- [ ] PTT/收音接 UE 输入与音频采集，推送到已配置的 ASR 接缝。录音 session 绑定玩家、角色、world 和当次发话。明确开始、停止、取消、迟到的 final 和文本输入并存语义。临时识别结果可显示，角色交流消费合格的最终文本。测试设备缺失与 ASR 超时，并保留可用的文字交互。
- [ ] 建表现映射表，覆盖说话口型/音轨、视线眼位、表情、点头和挥手、姿态/手势、微表情及过渡小口癖。优先用现有 AnimBP 分层及真实脸部资源。角色朝向和身体姿势经底座，脸、眼和上身分别按绑定及本地表现占用工作。局部表现资源占用留在 UE，按共享 contract 表达对应的语义 claims。
- [ ] 接 micro_expression_plan 及其 started、completed、interrupted、suppressed、unsupported 回执。以真实动画/表情 consumer 检查偏好关闭、无脸部资源、台词中断、身体切换和降级。口型与有效音轨同起停。眼神和手势目标按角色可见范围和交互语义约束。

通过条件为 E9。为同一台词保存接收者视角、音轨起停时间、口型/表情证据和偏好切换结果。 [表达闭环设计](../design/expression-loop.md) · [ASR 与语音完整接入](../speech/design/asr-and-speech-integration.md)

### U2-09 · 两名 NPC 在线验收与回归夹具

依赖 U2-01 至 U2-07。选用两名 NPC 和玩家只是首个切片，额外角色用于验证不同视角及并发。

- [ ] 建一张有可遮挡墙、门或器物、可走路径和音频衰减区域的测试图。一名智能体按所见迎接或防守，另一名依据自己感知接近、回应或互动。玩家执行靠近、可见动作、藏到墙后、出声和重现。脚本/夹具只设定初始条件、确定输入与故障注入。动作和台词起因需在各自决策轨迹中看到。
- [ ] 依次验证可复现夹具、共享合同样例与线 1 实际 runtime。正式双角色用例需有从刺激到私有输入、决策、L4、实体执行、空间播放和声学证据的链路。再加入玩家接管 A、旧消息晚到、B 继续及第三观察者被遮挡。
- [ ] 导出同一 run 的角色绑定、各自感知、动作和语音队列、动画及领域回执关联，录制玩家视角和场景音频。固定一份可回放输入供 engine/end-to-end 对照。记录实际使用的模型、引擎、资源与配置。

通过条件为 E1–E8、E10 在 Guoshang 有独立证据。另跑一轮断网和对账。后端夹具、5.9 原型与 Guoshang 运行分别登记。

### U2-10 · 扩展动作族、世界交互和县城切片

依赖 U2-03 至 U2-09 对应的基础路径。按场景所需能力批次上架。每批都有可见资源、明确领域 Owner 和两角色共享对象测试。

- [ ] 先登记地面移动（靠近/退开/导航/跑停/静止姿态）、瞄准与防守、项目所需攻击/回避、受击与死亡、交互/拾取/放置、开门/操作器械、装备变化和场景传令。将任务、几何、身体和领域提交前置条件写到各项注册与样例。移动目标或 nav 失效报告真实结果。
- [ ] 接入自由攀爬、梯子、云梯、游泳和骑乘。对每种移动模式登记 entry、exit、中断与冲量、占用点、防卡死行为和能力挂载。骑乘分清骑手与马的运动/碰撞和装备 claim。把绑定、梯格或装备的位置和失效报告到已登记的 Owner，等待上游承认。无现成动作映射的模式先资格化，再进入角色投影。
- [ ] 用县城场景跑一条“发现或收到军情→按权限传令或建议→实际移动/守备/操作→其他角色或领域收到结果”的业务路径。角色收到的信息依赖可见、可听或明确送达。共享的城门、梯格、器械和座位对竞争者返回各自结果。加入主动巡逻、等候和主动交谈用例，检查线 1 可用的角色目标或事件触发，与 UE 实际发起和结束的动作能关联起来。
- [ ] 既有受控资产逐类接入并保留姿态、Marker、槽、根运动和领域效果验证。按角色模板填写可用动作族及实际绑定，确认同一 actor 在人控/智能体模式可消费共用身体能力。

通过条件为 E11 与县城 PRD 对应业务验收。用下表在 U2-00 建初始能力清单，按角色和资源逐次标明已通过、缺资源、缺领域路由或能力未开放。

| 能力族 | 首次验证 | 上线需具备的证据 |
|---|---|---|
| 感知与主动注意 | A 验证 sight、动作线索、丢失/复见和最小听触；B 验证各角色私有认知 | 能复现每个角色知道什么及其来源。C 逐类接传令和可支持的非视听线索 |
| 地面行为与身体反应 | A 验证移动、停步、转身、碰撞、打断；B 验证自主发起和组合 | 绑定报告、路径和身体结果、必要的领域回执 |
| 战斗、器物及共享交互 | A 验证基础动作和真实接触；C 按产品场景扩展 | 可视动作、前置和占用、命中或交互的领域结果。两个角色竞争有明确结果 |
| 言语与表现 | B 验证真实 TTS 与逐听者感知；C 接玩家语音、脸、眼、手和自动微表现 | 台词内容、播放和接收证据可相互关联。语音与表现可取消，脸部资源和偏好决定可用项 |
| 扩展移动 | C 按动作族逐项接入 | 每种模式有进入、退出、中断、占用和跨实例证据 |

[动作底座 · 扩展移动](../../architecture-v2/05-运行时接入/04-UE动作底座/C-扩展移动.md) · [县城守城执行计划](../../production/县城守城Demo执行计划.md)

### U2-11 · 多角色容量、状态隔离与发布

依赖 U2-09 和用于产品的 U2-08、U2-10 批次。近场和远场按各自角色表现与模拟预算执行。

- [ ] 在同一 session 以 2、5、约 30 近场角色逐级测量，保留焦点 MetaHuman 3–5 个的目标配比与单独基线。每个测量档记录同时激活、可见、说话或执行的数量、对象复杂度、帧时、采样成本、音频与动画成本、内存、回执积压、单向及端到端延迟 p50/p95/p99。与线 1 分别记录后端推理排队和 UE 本地反应耗时。
- [ ] 感知先过滤候选、按状态改变与限频上报，近场按负载分配射线、动画与声音预算。同一角色的密集事件应可合并。测试高流量角色下其他角色的最低服务和关键边沿、取消、终态的处理。距离分层允许调节采样和表现，降级结果保留置信度和时效边界。
- [ ] 验证多人会话的身份权限、复制与客户端相关性。玩家所属角色的私有 HUD、ASR 文本和接收内容由获准端读取。连接切换、流式卸载与后端失联后可观察到降级和恢复。将构建、cook、打包、上线配置和回滚方式写进 Guoshang 运行说明。
- [ ] 在目标版本实测后确定容量、过载策略、预算和正式阈值，记录被场景复杂度、平台和真实模型约束的部分。以固定硬件、版本、可重放输入和录制证据复测。定义能力扩展清单的持续回归入口。

通过条件为 E10、E12。约 30 是底座设计规模，支持数量和质量用目标场景的实际测量发布。 [UE 动作底座能力要求](../../architecture-v2/05-运行时接入/04-UE动作底座规格.md)

### U2-12 · Presence 先行迁移准备和独立验收

依赖 U2-02、U2-11，以及 B4 前置设计的提交、handoff 与恢复能力。能力和运行时准备可独立推进，阶段 B 沿用后端 store。

- [ ] 当前阶段把 UE 位置样本、预测反馈和后端 commit 的关联保留在既有接缝。所需事实及 semantic commit point 按 v2 接入规格登记。
- [ ] 准备 Presence 宿主切换向量、Owner Manifest、CAS 与 canonical writer、稳定序/幂等、outbox、checkpoint/replay、epoch fencing 和恢复证据。按 v2 规定至少 20 组固定向量，C++ 与 Python 规范序列比较，跨宿主的规范化提交数据按规格排除浮点。
- [ ] 先证明后端和 UE 在同一分区/事实流只能有一个 canonical writer，再验近远场切换、断线后重连、pending/reconcile/activate、崩溃、陈旧凭证及重复回放。Presence 通过后按 Owner 逐项推进。

通过条件为 E13。每个实际启用的 Owner 或支持的断线模式均提供独立证据。 [UE 接入规格](../../architecture-v2/05-运行时接入/01-UE接入规格.md) · [B4 与 U3 依赖](../../superpowers/specs/2026-11-09-architecture-v2-execution-spec.md)

## 5. 验收矩阵

下表中的检查点用于测试名称和证据索引。UE 自动化覆盖纯合同、仲裁和状态转换，PIE 与目标环境覆盖角色实际执行。验收指定使用 Guoshang 5.8.4、相应 UE/线 1 提交和真实资源。每条记录其前置条件、版本、是否含夹具、采样时间、归属角色、现象、执行和回执引用，必要时附 PIE 录音、截图或视频以及领域状态对照。

| 检查 | 场景与操作 | 通过条件 |
|---|---|---|
| E1 | 玩家从正前靠近，做可见前摇，进墙后横移，复见 | 命中视线时才有位置与动作线索。遮挡帧后仍用最后确认位置，复见样本更新。认知和本地追踪均验证 |
| E2 | A 可见、B 被遮挡、C 超距或背身。变更相机方向，再延迟/重复旧观测 | 三个角色获得各自证据，镜头无影响。旧证据不复活或续期 |
| E3 | 墙后脚步、声源停止、局部接触、传令抵达 | 可听角色取得各自粗略线索，只有接触角色接收触觉，传令按实际送达 |
| E4 | 玩家及 AI 同场移动、追踪、转身、冲锋；合成根运动与冲量 | 单一动作入口、每 tick 一次仲裁和一个身体写者。不同渲染帧率能复现约定的行为，碰撞与 marker 证据一致 |
| E5 | 动作准入后卸装备、换骨架配置、抽动画资源、变更目标或阻塞路径 | 能力 revision 变化，后续尝试拒绝或重选已登记动作。实播中断与正常完成可区分。唯一的领域成功有 authority receipt |
| E6 | 两步串行、兼容并行、冲突并行、取消、超时及已完成的 fallback | 依赖、claims 和取消正确，步骤终态可对账。旧步骤不执行两次，失败无伪完成 |
| E7 | Laya pending、角色遭碰撞或受击，玩家接管/交回，再投递旧请求 | 反应和动作冲突有一次仲裁结果。旧控制请求拒绝，已合法发生的领域事实可对账，B 独立继续 |
| E8 | 两个 NPC 回话，动作与台词并行，同一 lease 重传，听者隔墙或离开，再取消音频 | 空间声源和真实音色正确，实际播放回执与不同接收者感知对应。缺音频、已取消或未听见均有相应结果 |
| E9 | 玩家 PTT 开始与取消，过期 final，脸部资源缺失，玩家关闭自动表现 | 只有已承诺的最终文本进入角色交流，口型随真实播放，接收者可见表现和严格回执一致，必要身体反应可用 |
| E10 | 两名 NPC 在线并发，让 A 退场/换绑，注入断网、重连及旧消息 | 绑定、私有证据、动作、回执和音频按角色隔离。恢复对账完成后开放新承诺，多个角色均完成闭环 |
| E11 | 产品代表流程及各扩展移动模式，两个角色竞争同一物件或占用点 | 已启用动作与其资格报告一致，主张和领域结果相符，传令、交互和占用无重复提交 |
| E12 | 多档规模、过载、长时运行、打包环境与场景流式切换 | 并发表、成本及正式阈值有测量，关键时序在预算内，压力下保留身份和回执一致性。版本可复现 |
| E13 | Presence 双宿主固定向量，离线与重连、在线 handoff、故障注入 | 规范化结果等价，权威提交只由有效 epoch 的 writer 完成，恢复和重复投递不重复写 |

### 证据格式

每个运行用例登记 UE 和线 1 的 commit、引擎版本、配置、测试图与资源清单。使用同一关联 ID 串联角色绑定、现象、采样、私有输入、决策、承诺、动作步骤、播放和领域回执，记录各方原始时间及校准后时间。按测试环境标记合同夹具、本地 UE、Guoshang 联调或打包环境。性能记录附机器、场景负载、样本量及输入脚本。

### 交付判定

- 阶段 A 收口需 U2-01 至 U2-06 的本地范围和最小音频样例在 Guoshang 跑通。记录编译、automation、PIE 与所用资源。
- 阶段 B 收口需 U2-09 及其完整在线依赖通过。同一运行中至少两名已激活 NPC 具有可归因的自主行为、真实空间对白、逐角色感知与回执，且玩家接管用例通过。
- 阶段 C 收口需 U2-08、U2-10、U2-11 及正式业务路径。以按角色登记的能力矩阵、资源资格报告、发布场景证据和容量测量标记当前实装范围。
- 阶段 D 收口需 U2-12 的实际 Owner 栅栏、既有 B4 前置设计和恢复验收全部闭合。

## 6. 待联调确认的参数与实现选择

| 事项 | 责任方与确定依据 | 影响 |
|---|---|---|
| 首测关卡、Pawn、动作与音色绑定 | 线 2 运行与资源 owner，在 U2-00 选定两角色和玩家组合，完成 U2-04 与 U2-07 小样验证 | 影响切片资产接入及证据路径 |
| Motor 实现与暂定 60 TPS | 线 2 运动 owner，在 Guoshang 5.8.4 用 U2-04 固定步长样例决定 | 影响移动、根运动、扩展移动与容量 |
| 生命周期 wire、时效与 actor 绑定 | 线 1 合同 owner 与线 2 联调，按 U2-00 样例冻结版本。共享协议扩展按总计划和动作底座采用的先行路线安排 | 影响 U2-09 在线验收 |
| 感知、并发、语音及动作性能预算 | 线 2 负责现场开销，线 1 负责认知排队与模型耗时，共同记录端到端分布 | 影响阶段 C 容量与 SLO |
| 热/嗅/味觉来源、共享对象的领域命令、脸部和音色资源 | 各领域 owner、线 1 合同和线 2 资源 owner，按 U2-03、U2-08、U2-10 逐项确认 | 对应能力逐项开放和验收 |

## 7. 线 1 阶段一、二的 UE 推进安排（2026-12-01）

本节用于排线 2 的短期工作和联合验收。阶段出口和 Task 9 → 10 → 11 的依赖以[线 1 主计划](fast-thinking-chain-implementation.md#阶段一三档出口)为准。线 1 管共享协议、后端 admission、owner 与可复现样例。线 2 管 Guoshang 的 Pawn、动画、感知、执行、播放和运行证据。线 3 复用同一语义及样例，独立交付 Godot adapter 与运行证据。

### 当前生产基线

产品核查点为 `b9fc0cdb`。U2-00 开工和联调时各自记录实际的两仓提交与 UE 版本。

| 接缝 | 已存在 | 联调前缺口 |
|---|---|---|
| Task 6 能力和复合动作 | 冻结 L3 candidate 及 digest/revision 绑定到 L4，已有复合计划及派发前校验路径 | 宿主读取器默认未注册，现有注入来自测试。需用认证的宿主实时投影覆盖实际 L3 候选供给、L4 派发及步骤启动复核。缺快照时维持拒绝。 |
| 逐观察者感知 | `raw_fact_event` WebSocket 路由及 `RawFactEvent` 已有 capture/sample、时钟、observability 和 TTL | typed observer evidence 尚未进入模型与正式准入，因而 UE 本地采样与后端角色私有 percept 需分别举证。 |
| 通用执行反馈 | `CharacterExecutionFeedback` 与 `L4Adapter.accept_execution_feedback` 已存在 | 缺通用 WebSocket ingress 及其生产身份、逐步骤关联、重放和持久对账证据。 |
| Task 7 播放 | 已有现行 speech lease、`tts_audio.v1` 接缝及 `character_agent_speech_playback_receipt`，回执会话同时授权 speaker 与 receiver | Guoshang 的真实音频播放、播放节点授权及逐听者感知接线仍待验。合成 ready、播放阶段、接收者听见及内容可用分别举证。 |

### 第一批执行顺序

| 顺序 | U2 项 | 现在可交付 | 后续生产依赖 |
|---|---|---|---|
| 1 | U2-00 最小基线 → U2-01 所需身份绑定 | 只先锁定支撑 Task 6/7 的 Guoshang/UE 基线、隔离图、角色/Pawn/Controller、音频和动作入口，以及有效/过期/错角色/重复的版本化 fixture。实现 actor/runtime/Pawn binding、spawn/EndPlay 和控制代次的最小部分，自动化覆盖旧绑定拒绝。 | 完整 session activation、网络恢复及双角色故障覆盖留待 U2-02。 |
| 2 | **优先支撑 Task 6：U2-04 → U2-05 单步 → U2-06 必要本地反应和建议入口** | 先做一个身体和至少一项真实合格动作资源，交付能力 projection 的 UE adapter、claims/资源占用、单步启动/完成/中断与本地 receipt。用 fixture 验 schema 映射、重复和陈旧 revision 拒绝；动作启动前读取当下本地资格。接入与该动作冲突的碰撞/受击反应及玩家接管仲裁，证明两者不会双写身体。fixture 同时验证建议的显示、拒绝和接受入口，接受只能调用玩家控制入口，不直接执行建议动作。没有真实资源的动作明确 unavailable。 | 可先完成 UE 本地 source 和 fixture adapter。生产 L3/L4 接纳、suggestion deadline 和原 owner receipt 等待线 1 的可信能力读取、candidate pins、suggestion/feedback admission。在线复合步骤、取消及 fallback 在单步 feedback 可持久对账后再启用。 |
| 3 | **并行支撑 Task 7：U2-07 speech/audio** | 用两份已登记短音频完成真实 UE AudioComponent/项目音频 owner 播放、空间声源、lease 本地去重、动作并行、停止/中断和阶段回执 adapter。先用 fixture 验序列化和迟到/重复拒绝；确认 speaker、receiver 和播放节点身份。 | 真实 TTS/线上播放等待线 1 冻结生产 speech lease、音频引用、播放 observer 授权及失败映射。逐听者感知还需 observer/percept 接缝，播放回执自身不证明听见。 |
| 4 | U2-02/03 生产接入 → U2-09 | 在上述 Task 6/7 本地路径可重放后，补齐 session/时钟/恢复、UE observer 上行和角色私有 percept，再把动作、建议及语音整合进双 NPC 固定轨迹。Sight 遮挡/复见和墙后听觉可在本地阶段先准备，线上证据与动作/语音优先级分开登记。 | 等线 1 发布 observer admission、可信能力读取、feedback ingress 和 speech lease 生产接口，再跑在线 E1–E8、E10。 |

首批 Guoshang 证据采用 UE 5.8.4、项目编译、自动化与隔离图 PIE，Task 6/7 的本地交付优先。U2-04 同时维护资源资格清单，含实际资产路径、授权、身体 profile、slot、root motion/marker、接触及中断结果。资源不足时将相应能力记为 unavailable。fixture adapter 证据只证明映射与本地行为，不标成 production admission 或线上回执通过。UE 计划阶段 A 的完整本地范围仍须按原本 U2-01 至 U2-06 和最小音频范围收口。

### 线 1 须发布的接口与样例

各接缝发布同一套版本化 schema、由实际序列化器生成的 JSON fixtures、消息方向及认证范围、允许状态/拒绝结果和期望副作用。线 2、线 3 用同一组样例做解码与判定对照。下表的待定字段由线 1 发布后启用，UE 可先通过本地 adapter 映射已有字段。

| 合同和 owner 入口 | 线 1 发布内容 | 最小联合负测 |
|---|---|---|
| 身份、时钟、撤销、恢复。现有 `websocket_session_bind`、`embodied_controller_bind`、`embodied_spatial_resume_request` | 冻结凭证可用的 scene/actor、runtime/binding revision、连接 epoch、控制/取消代次、领域 owner epoch 的区别，以及当前激活、续租、撤销及先对账后开放的协议。定义源 clock/tick、校准与后端 deadline/剩余窗口的映射。 | 错角色、旧绑定、旧 epoch、断连后收到旧取消、重连后旧提交回放。 |
| Observer：`backend/app/models/raw_fact.py`、`backend/app/main.py` 的 raw-fact ingress → 原 fact/percept owner | 冻结观察 schema version、event/phenomenon ID、observer actor/runtime/binding、连接 epoch、observer sequence、sensor channel/result、capture/sample refs、源时钟和有效期。入口检查场景、来源白名单、顺序及 deadline，正式准入后才生成该 observer 的私有 percept。保持现有非 observer raw fact 路径兼容。 | A 可见、B 遮挡、C 超距；同一现象独立采样；clear 后迟到 visible、重复、过期、错获权 viewer。 |
| Capability 与 L4：`action_capability.py`、`runtime_loop.py` 原 capability reader、candidate owner 与 `character_agent_execution` | 冻结可信 UE producer 的投影发布及认证，原子读取 actor/runtime、capability revision、可用语义 ID、资源/参数/目标/claims 及同域 tick/expiry/cancel generation。说明从原 L3 候选冻结到 L4 contract 的 ID/digest/revision pins 和本地逐步复核条件。复合合同携带计划/步骤身份、已登记算子、依赖、claims 和声明的 fallback。 | 无资源、替换装备或目标、陈旧 revision、跨角色投影、两步 claims 竞争、取消点前后、fallback 依赖未满足。 |
| 执行反馈：`character_execution.py` → `L4Adapter.accept_execution_feedback` 及原 receipt/store owner | 发布版本化通用 WebSocket 消息名及 response，冻结 feedback ID、contract/plan/step ID、turn、actor/runtime/binding、clock/tick、控制/取消代次、允许生命周期、local feedback、authority receipt/status 及错误码。领域成功保留原 authority 引用，动画完结使用独立标记。明确 late terminal 的对账条件。 | 原 ID 同 payload 重放、原 ID 变体冲突、错 step、终态后迟到 lifecycle、commit-before-response 后重连和恢复。 |
| 台词与感知：speech lease、`tts_audio.v1`、`character_agent_speech_playback_receipt` | 冻结 speech/audio/lease 的关联、期限、撤销、播放节点权属和 speaker/receiver 授权。使用现有 `playback_started`、`playback_completed`、`playback_interrupted` 三种 stage；明确启动前失败的映射、每位 listener 的可达证据和内容准入。线 1 提供符合 Task 7 的有依据/具体/对接收者有用的 `share_info` 用例，以及无实质信息改意图或沉默用例。 | 同一 lease 重传、过期/撤销后音频到达、设备失败、墙后与离开听者、两角色动作与语音并发。 |
| 玩家切片：`character_agent_suggestion_decision`、私有触觉投影及 `micro_expression_plan` | 沿用建议四终态、角色与候选 pins、服务端 deadline 和原 L3/L4 接受复核。接受保留 suggestion 来源，身体控制走独立控制权入口。触觉只发布获权 viewer 的强度档和可知性。线 1 冻结表现包、偏好作用域和回执承载，UE 从实际资源及 consumer 报 lifecycle。 | 建议重复/过期/superseded 零新增动作，同听触事件的私有 viewer 隔离，表现偏好关闭、缺资源、中断及实际完成。 |

同一稳定 ID 重放保留首次 admission 和 deadline。首次接受与稳定回执由原 owner 持久记录；身份错配、时效不足及变体重放按已登记拒绝语义处理。控制权切换或撤销后旧代次不得开启新步骤、fallback 或播放。已开始动作按资源登记的安全中断点收束，fallback 单独复核当前依赖、claims、revision 与时效。有效旧承诺的终态对账保留已经获原领域 owner 承认的效果。时效窗口及性能阈值引用现行已发布策略，未冻结值保留待定。

### 联合验收与阶段出口

| 阶段 | 线 2 交付 | 线 1 与联合证据 | 对线 1 阶段出口 |
|---|---|---|---|
| UE A，Task 6/7 优先本地与夹具 | 先交 U2-00 最小基线、U2-01 身份绑定、U2-04/05/06 的单步动作与仲裁，以及 U2-07 最小音频播放。完成后补足 U2-01 至 U2-06 的阶段 A 本地范围。逐项标出 E4–E8 的本地子用例和 production-only 部分。 | 线 1 签收共享 fixtures、Task 6 candidate/L4/feedback owner 行为及 Task 7 内容/lease/receipt 接缝。线 2 签收 UE 编译、自动化、PIE、资源资格和真实本地播放。 | 直接支撑线 1 Task 6/7 的引擎侧交付。只完成夹具时，Task 6/7 的 production ingress 与跨端门仍开放，1c 不得宣称完整通过。 |
| UE B，生产双角色 | U2-02/03/05/06/07 生产接线后执行 U2-09，跑 E1–E8、E10。记录错绑、过期、重复、取消、玩家接管、断开和恢复的真实结果。 | 同一个 run/trace 串联现象、observer sample、私有 percept、decision、L3/L4 pins、UE step/占用、local lifecycle、authority receipt、speech lease/实播、逐听者感知。线 2 签运行、资源和录音，线 1 签服务端状态及回执，用同一批事件对账。 | 支撑 Task 6 动作与感知、Task 7 UE 音频，以及 Task 8 UE 运行证据。Task 8 另记录真实 CPU/checkpoint、输入输出分布、模型与环境；引擎结果与后端基线分别报告。完整 1c 还需主计划其余适用门。 |
| 阶段二 Task 9 → 10 → 11 | Task 9 复用 A/B 样例。Task 10 用 U2-02/05/06/07 实测执行窗口、取消点、播报撤销、在途动作与断线/重连对账。Task 11 用 U2-09 测试图重放固定轨迹。 | Task 9 后端 operation/typed-result 循环可在原阶段入口后独立推进。Task 10 联签执行提交后恢复、无重复发言/动作/领域效果。Task 11 对照旧同步、阶段一并行与阶段二循环的同一固定输入；线 2 提供 UE 时序及资源、线 3 提供 Godot 结果、线 1 提供 CPU/provider 分布及质量和回归证据。 | Task 10 后端恢复先验，UE 在途恢复单列待验。Task 11 总体验收须合并各适用门的真实证据。 |
| UE C / D | U2-08 的表现子集可提前备样，E9 完整验收保留玩家 ASR/PTT、偏好和真实表现。U2-10/11 分批交 E11/E12，U2-12 按 B4 独立交 E13。 | Task 6/7 玩家切片所需的表现、触觉或建议证据按实际启用范围补齐。容量由 UE 与后端分开测量。Presence 迁移独立签收。 | 首轮 Task 8 双 NPC 证据不依赖完整 C/D 阶段；已启用玩法的适用验收仍需在相应出口交付。 |

U2-09 为 Task 8 保存普通回合、连续输入、玩家接管、取消/过期、重连及并发的固定输入。加跑一条 Deep pending 时已有有效承诺或本地反应继续的用例，标出 Deep 完成状态、L3/L4 准入结果和 UE 是否收到执行合同。受控 Deep 结果可重放验证合同，真实 provider 的成功与质量由线 1 独立验收。

每份运行记录注明场景和硬件、Guoshang/后端 commit、UE 版本、模型及配置、资产和复现入口。分别登记 serializer fixture、本地 UE、Guoshang 在线和其他原型的证据等级；没有对应运行记录的门维持待验。
