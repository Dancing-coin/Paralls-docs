# Character Agent Documentation

角色智能体当前设计真源、实施计划和历史资料入口。当前合同以设计文档为准；计划状态不代替代码、真实模型或引擎验收。

## Current Design

| Topic | Authority | Scope |
|---|---|---|
| 快慢思考与共享角色底座 | [Fast Thinking Chain](design/fast-thinking-chain.md) | L1–L4、Laya/普通/Deep、注意资源、玩家控制角色、非视听感知、被动/过渡行为与双引擎边界 |
| 表达闭环 | [Expression Loop](design/expression-loop.md) | 主动交流候选、台词内容、安全、speech lease、TTS 与接收方感知合同 |
| UE ↔ 角色智能体接口 | [UE Character Agent Bridge](design/ue-character-agent-bridge.md) | 场景 session、多角色身份/身体绑定、感知/动作消息、回执与恢复边界 |

## Speech Assets And Integration

| Work | Entry | Status |
|---|---|---|
| 本地 ASR 与角色语音完整接入 | [ASR and Speech Integration](speech/design/asr-and-speech-integration.md) | Design drafted; implementation and runtime verification remain open |
| 大量角色的稳定音色分配 | [Voice Pool Design](speech/design/voice-pool.md) and [Implementation Plan](speech/plans/voice-pool-implementation.md) | Rules adopted; implementation not started |

## Plans And Roadmap

| Work | Entry | Status |
|---|---|---|
| 两阶段快慢思考迁移 | [Fast Thinking Chain Implementation](plans/fast-thinking-chain-implementation.md) | 2026-11-30 产品 HEAD `b9fc0cdb`：Task 1–8 均有线 1 后端实现或合同证据；Task 5、8 整体未验收，Task 6/7 引擎接线交线 2/3 |
| 线 2 · UE 角色智能体接入 | [线 2 文档入口](lines/line-2-ue/README.md) · [UE Character Agent Integration](plans/ue-character-agent-integration.md) | 设计与计划已编写；Task 6/7 的 UE 本地 adapter、资源接线和 Guoshang 运行验收待实施 |
| Typed cognition 子任务 | [Typed Cognition Implementation](plans/typed-cognition-implementation.md) | 部分合同、原 owner 收据与 S4 写回已实现；自动调度、正式校准/资源门槛及具名消费者验收仍开放 |
| 表达闭环历史执行计划 | [Expression Loop Implementation](plans/expression-loop-implementation.md) | P1–P3 have code/offline evidence; full product acceptance remains open |
| 角色智能体总体路线 | [Completion Roadmap](roadmap/completion.md) | Cross-cutting roadmap; each item retains its own evidence/status |

## Requirements Traceability

- [Thread Design Requirements](requirements/thread-design-requirements.md) tracks the user's requirements, proposed/adopted solutions, implementation status, and source locations. It also records the player-controlled character perception and behavior requirements that are not yet integrated into the main design.

## Related Records

- 仍在讨论或已被替代的草案、审计交接和测量记录保留在 `docs/superpowers/specs/` 与 `docs/superpowers/plans/`；其中历史内容不会覆盖上面的当前设计真源。
- ASR 实现研究、旧 SPEECH-IO 任务书、审计和 handoff 继续保留在 `docs/superpowers/`；其领域设计与计划入口见上方“Speech Assets And Integration”。
- 引擎契约与实现证据继续由 [UE action foundation specification](../architecture-v2/05-运行时接入/04-UE动作底座规格.md) 及 Godot 只读参考快照维护；此处不复制引擎规格。

`docs/superpowers/specs/` 和 `docs/superpowers/plans/` 中旧的角色智能体主文档路径保留为迁移入口，以兼容既有链接。请从本页进入当前文档。
