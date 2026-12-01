# 线 2 · UE 角色智能体

截至 2026-12-01，本页是线 2 的导航和状态摘要，不另立一套共享语义或 wire 合同。UE 产品实现目标为 Guoshang、UE 5.8.4。静态核对显示 Guoshang main HEAD 为 4cdb3a4，现有工作区改动与本线无关且未修改。检查的 Source/mcp 已有 BattleRiderCharacter、mcpCharacter 等角色入口，未发现角色智能体 capability adapter、composite action consumer、typed observer uplink 或通用 execution-feedback adapter。此项是静态源码核查，不是 UE 编译或运行验收。

## 文档权威关系

| 文档 | 负责内容 | 状态 |
|---|---|---|
| [UE 接入计划](../../plans/ue-character-agent-integration.md) | U2-00–U2-12 的实施次序、UE 阶段 A–D、E1–E13 验收和线间责任。计划记录状态，不定义共享语义 | 已有计划。UE adapter、资源接线和运行验收待实施 |
| [UE 与角色智能体接入合同](../../design/ue-character-agent-bridge.md) | actor/runtime/Pawn 身份、observer、capability、execution feedback、speech lease 和恢复的共享消息边界 | 设计合同。新增 observer 与 feedback 字段尚非生产 wire |
| [UE 角色感知设计](../../design/ue-character-perception.md) | 视听/身体线索、逐观察者测量、最后目击、过期与私有 percept 的 UE 语义 | 已编写并复核。实现与 Guoshang 运行验收开放 |
| [UE 动作底座规格](../../../architecture-v2/05-运行时接入/04-UE动作底座规格.md) | 身体、仲裁、资源和扩展移动的 UE 底座语义 | UE 动作底座的详细规格入口 |
| [表达闭环设计](../../design/expression-loop.md) 与 [语音接入设计](../../speech/design/asr-and-speech-integration.md) | 台词、内容准入、lease、TTS、播放和接收者证据 | 共享表达合同；UE 播放和接收端实现仍待验 |
| [线 1 快慢思考总计划](../../plans/fast-thinking-chain-implementation.md) | 线 1 Task 6–8 与 Task 9–11 阶段出口、共享后端 owner 和状态 | 线 1 状态以该计划及其引用的产品提交为准 |

线 1 总体规格和计划定义共享角色语义与产品阶段出口。UE 动作底座及感知设计补充引擎语义。接入合同只提出跨线 wire 和 owner 边界。U2 计划负责线 2 怎么实施和如何提供证据。Godot 复用共享语义，不复用 UE 实现，也不以 UE 证据代替自身运行验收。

## 当前接缝状态

产品仓库在 2026-12-01 只读核对的基线为 HEAD b9fc0cdb。

| 接缝 | 已有线 1 证据 | 仍需联合完成 |
|---|---|---|
| Task 6 capability/L3/L4 | 冻结 L3 candidate、digest/revision 与原 L4 复核路径有验证。结构模型和 runtime reader setter 存在 | 注册可信生产 UE capability source，接入 UE 本地 adapter、真实资源、单步/复合 consumer 及 authority receipt |
| Observer admission | raw_fact_event 路由和 RawFactEvent 基础模型存在 | typed observer schema 尚未进入正式 RawFactEvent admission。UE 本地采样成功不能证明角色获得私有 percept |
| Execution feedback | CharacterExecutionFeedback 模型及 L4Adapter.accept_execution_feedback 存在 | 通用 WebSocket ingress、逐步 identity、幂等/时效 admission 和持久 receipt 未闭合 |
| Task 7 speech | speech lease、TTS seam 和 character_agent_speech_playback_receipt 路由存在 | UE 的实际音频 owner、播放授权、真实播放阶段与逐听者可达性尚未运行验收 |
| UE 工程 | 角色/Pawn、移动和现有玩法入口可供复用 | 角色智能体 adapter、资格化资源绑定和 Guoshang PIE/automation 证据待实施 |

## 规格就绪度

线 2 已有完整的 U2 任务框架与阶段验收矩阵，足以启动本地隔离图、真实资源小样和 fixture adapter。它还不是逐条接口均可直接生产联调的冻结规格。跨线合同冻结前，任何本地 fixture 只验证 UE 映射和行为，不得充当服务端准入或在线 wire 证据。

| 尚待冻结的生产接口 | 需要线 1 提供 | 冻结前可做 |
|---|---|---|
| actor/runtime activation 与 Pawn binding | activation owner/消息、actor/runtime/scene scope、binding revision、lease、epoch、撤销和拒绝结果 | UE 本地 registry、Pawn incarnation 和控制代次；用明确标为 test-only 的 binding fixture 验错绑/旧绑定 |
| Observer 上行 | RawFactEvent 扩展 schema/version、observer 与 binding identity、event/sequence、channel/result、source clock、TTL、来源白名单和 admission response | UE Sight/hearing/玩法采样、遮挡/复见逻辑、serializer adapter；不宣称已生成角色私有 percept |
| Capability 与单步/复合执行 | 当前 runtime reader 是进程内 callable，而 UE 是独立引擎进程。线 1 需明确是认证 UE projection ingress 加宿主 snapshot owner，还是其他受信宿主拓扑；同时冻结 candidate/capability revision pins、plan/step wire、claims、expiry/cancel generation 和 fallback admission | 真实 UE 资源资格化、projection adapter、单步本地仲裁和 fixture lifecycle；生产 candidate admission 保持关闭 |
| Execution feedback | WebSocket message/response、feedback/contract/plan/step ID、binding 与 clock、状态机、幂等、超时/取消和持久 receipt 的 owner 规则 | 从真实 UE consumer 发本地 lifecycle，验证 adapter 映射和本地稳定 ID；不得报告线上反馈已准入 |
| Clock 与时效 | clock domain/calibration、源样本年龄和剩余承诺窗口的换算、expiry 的唯一计算方、重放沿用首次 deadline 规则 | 以固定源时间夹具验证转换输入输出；不自行设置产品 TTL、容忍区间或延长重试期限 |
| Task 7 speech | 生产 lease/audio ref、撤销 deadline、实际播放观测节点、启动前失败映射及逐 receiver 可达性承载 | 两份批准音频的本地播放 owner、真实起停/中断记录和 lease fixture；播放不等价于听见或听清 |

这些项由线 1 按其现有主计划先后完成 schema、后端 admission 和 fixtures。线 2不另定义共享 wire，也不因等待生产合同而暂停上述本地 work。

## 当前优先次序

1. 先完成 U2-00 的最小 Guoshang 基线和跨线 fixtures，以及支撑动作、语音的 U2-01 actor/runtime/Pawn 身份绑定。
2. 优先交付线 1 Task 6 的 U2-04/05/06 本地动作资源、capability adapter、单步 lifecycle、玩家建议入口与本地反应仲裁。fixture 验证只作为 adapter 证据。
3. 并行交付线 1 Task 7 的 U2-07 本地音频播放 owner、lease fixture、播放阶段和停止/中断证据。
4. 线 1 发布生产 capability reader、feedback ingress、observer admission 和 speech lease 所需字段后，再做在线 owner 联调。之后推进 U2-02/03 与 U2-09 双 NPC 闭环。
5. U2-08、U2-10–U2-12 按其独立阶段和资源条件推进。它们不阻塞先完成的 Task 6/7 本地 UE 证据。

## 验收口径

- 线 2 负责 Guoshang 编译、UE automation、隔离图 PIE、真实资源资格报告、音频播放及运行记录。记录 UE/Guoshang commit、配置、资源和复现步骤。
- 线 1 负责后端 schema、admission、原 owner 持久性与拒绝/重放行为。共享 fixture 由双方使用同一版本。
- 联合验收用同一 trace 串起绑定、输入证据、决策、L3/L4 contract、UE 本地 lifecycle、领域 receipt、speech playback 和逐听者感知。
- fixture、静态源码检查、UE 5.9 原型和 Guoshang 5.8.4 运行证据分开登记。前几者不能标记为 Guoshang 引擎验收通过。
- 线 1 阶段一的完整出口仍按 1c 适用门判定。线 2 的局部测试通过不代表 Task 6/7 跨线完成，也不代替 Task 8 的引擎运行证据。
