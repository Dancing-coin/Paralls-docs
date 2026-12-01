# 角色智能体补全总路线（Laya、断点、Godot 端、UE 端）

- 日期：2026-11-11
- 状态：**2026-12-01 复核**：产品分支 `character-line/laya-completion` 的阶段一 Task 1–8 已有后端实现和合同回归，但阶段一整体未通过验收。Task 5 的独立/盲评质量、生产公平负载、正式预算/TTL政策和 provider actual effort 未验收；Task 6/7 的宿主能力来源、执行/播放及接收端感知交由线 2/3；Task 8 全后端为 `10,926 passed, 3 failed, 2 skipped, 2 xfailed`，Harness 因 Godot 执行环境缺失整体未通过。嗅觉/触觉/热觉有部分角色内通路，味觉和玩家感官呈现未实现；`micro_expression_plan` 尚无已验收表现闭环；数值 SLO 保持开放。其他 G 项继续保留各自状态，不把文档或后端测试记作引擎验收。**
- 快慢思考入口：[总体规格](../design/fast-thinking-chain.md)、[总体两阶段计划](../plans/fast-thinking-chain-implementation.md)。第一阶段先并行当前决策与完整认知/Deep，第二阶段再接 Laya 工具循环；主动/被动行为资源和 UE/Godot/言语接缝见总体规格 §7.1、§11.1 及总计划 Task 6–8。此顺序覆盖本路线涉及旧阈值分流的安排，不改变其他 owner/引擎任务的独立验收。
- 注意资源设计真源也在总体规格 §6.1–6.3：profile 中的稳定能力、动态负荷、运行时精力与 task reservation 分开；休息/药物/环境可经外部恢复倍率影响后续恢复速率，由总计划 Task 2 的 attention owner 结算。Task 8 对酒楼四类角色做同轨迹对比。现有 dynamic/affect/need/admission 部件不代表资源账本已实现。
- 上级：[Agent 接入规格](../../architecture-v2/05-运行时接入/02-Agent接入规格.md)、[UE 动作底座规格](../../architecture-v2/05-运行时接入/04-UE动作底座规格.md)（取代原 03 移动执行层选型标尺）
- 工作树：`D:\cl-laya`，分支 `character-line/laya-completion`，起点 `4a0205cb`
- 分工：**Claude 写规格、审查、核验证据；Codex 写代码；Godot/UE 里的操作经各自 MCP 由 Codex 执行，Claude 指导**。
- 编号约定：本路线图 §2.1 的历史缺口编号为 `G1–G26`；[线程需求追踪](../requirements/thread-design-requirements.md) 的 `R1–R16` 是另一套需求编号。引用时必须带上文件或编号前缀，不能只说“R13”。

## 一、两个目标

| 目标 | 完成的定义 |
|---|---|
| **G-A 补全角色智能体与 Laya** | 本文 §三 的缺口清单全部关闭或被明确裁定为不做，每项有测试与证据。 |
| **G-B 两个引擎都能被后端驱动** | **Godot 与 UE 各自**：后端的角色智能体产生语言、动作、社交行为，引擎里的角色真实执行并回传；**至少两个角色在同一场景同时运行**，各有独立身份、独立感知、独立回合。 |

G-B 的顺序：先 Godot，再 UE。UE 阶段复用 Godot 阶段沉淀的合同与验收用例。

## 二、对话要点回溯清单

按你要求回溯整个线程。**我没有时间戳**，下面按话题而非时刻组织，并标出每条的出处与当前状态。请核对有无遗漏。

### 2.1 角色智能体与 Laya

| # | 要点 | 出处 | 状态 |
|---|---|---|---|
| G1 | 补全 Laya，含 `score`/`noul` 与战斗快循环 | 你选"后者" | **本线：** 总计划 Task 1–11；阶段一 Task 1–8 已在产品分支形成后端实现与回归证据，Task 5/8 和跨线验收仍开放；typed 子计划后续消费者/校准与阶段二工具循环仍未完成。 |
| G2 | 盘点十月分析里角色智能体全部未完成设计，结合差距文档定范围 | 你的要求 | **独立维护：** 盘点已完成；路线图继续承载快慢思考范围以外的缺口，不由本线替代。 |
| G3 | 解决断点：`_activation_world_ref` 硬编码 `world:default` | 缺口核对 | **独立项：** 未做；另行进入 world identity/runtime 任务，不阻塞本线。 |
| G4 | `thinking_effort` 传给 provider（DeepSeek 现恒 `disabled`） | 同上 | **本线部分 + 独立验收：** Task 5/8 只提供配置和测量接缝；provider 实际支持性须另查官方合同并实测，未关闭。 |
| G5 | 保留认知预算治理；撤销以复杂度阈值作为本专项快慢分流前置，Laya 按输入决策并按需协作普通/Deep 模型 | 2026-11-18 本轮需求 | **已替代并承接：** 旧复杂度阈值路由不再适用；预算治理归 Task 2，输入唤醒/并行归 Task 1/4，阶段二协作归 Task 9。 |
| G6 | 缺认知层必须拒绝，修 `preferred_effort` 默认 `"balanced"` | 规格 §4.9 | **已修，待回归复核：** 代码曾确认修复；Task 8/11 重跑相关拒绝回归，不重复实现。 |
| G7 | 感知朝向与清晰度由常量变函数（`is_facing_target=True`、`clarity=1.0`） | 规格 §六 | **独立项：** 未做；转感知/引擎工作，本线输入投影不关闭此缺口。 |
| G8 | 记忆召回裁掉新证据（F043） | 基线文档 | **独立修复 + 本线消费：** 修复仍未核实；Task 8 只可用已批准夹具验收，不刷新 hash、不替代召回修复。 |
| G9 | 概率性失误（确定性种子） | 角色13 §8、§16 | **独立项：** 未做；转角色行为/学习工作，本线不引入失误机制。 |
| G10 | 高阶记忆结构化（算子、嵌套、证据、修订） | 差距文档 01 | **独立项，typed 部分承接：** N4 只做有限高阶信念 consumer；完整结构化 schema/修订仍另行规划。 |
| G11 | ThoughtMode 接线与仲裁，信息需求 intent | 角色05/12 | **独立项：** 未做；本线不以 ThoughtMode 恢复快慢路由，也不取消其余模式职责。 |
| G12 | 评测夹具修复；`char_a` pin 刷新（你已确认） | 你确认第 3 点 | **独立夹具任务 + 本线依赖：** 夹具修复/pin 刷新按原任务完成；Task 8 只消费批准后的夹具。 |
| G13 | 各 owner 垂直切片：Social、Combat、Soul、Speech | 差距文档 02 | **本线部分 + 独立部分：** Task 6/7 覆盖动作/表达接缝；Social、Combat、Soul 完整 owner slice 仍独立推进。 |
| G14 | 语音：口癖快路径、流式 TTS、取消、played/heard 回执 | 角色04 | **本线部分 + 语音线剩余：** Task 7 接 producer/lease/取消；完整流式、被动口癖和 played/heard 闭环按表达/语音计划验收。 |
| G15 | 协同信号与短期协同契约（消费者缺失） | 角色03 | **独立项：** 当前部分实现；需补 owner consumer 闭环，Deep/工具循环不代替。 |
| G16 | 学习：mastery、技能形成、teacher/time/resource/revoke | 角色14 | **独立项：** 当前部分实现；转学习/技能生命周期工作。 |
| G17 | 内容级感知失真（3000 看成 5000） | 规格 §6.3 | **独立项：** 未做；本线不模拟感知失真，转感知/记忆工作。 |
| G18 | 司命侧：激活 API 消费者、过期租约清理、交接包缺三项 | 规格 §11.4 | **独立项：** 未做；转 Siming/owner 接缝任务。 |
| G19 | 感知 fan-out 给第三方旁观者 | 规格 §11.3 | **独立项：** 未做；转 observer 感知分发工作。 |
| G20 | 三时间 `known_time`/`presented_time` | 规格 §11.3 | **独立项，只标接缝：** 未做，归 Owner/G2 时间语义，不纳入本线实现。 |
| G21 | `presentation_plan` 与 `semantic_action_id` 两套路径合并 | 规格 §11.4 | **独立项：** 未做；Task 6 只对齐能力合同，不合并两条既有路径。 |
| G22 | 动作承诺字段已部分存在（`commitment_ms`、`preconditions`、`abort_conditions`、`fallback`） | 本线程核查 | **本线验收 + 历史差异独立核对：** Task 6/8 验证新合同；现有字段兼容差异未自动关闭。 |
| G23 | 被动反应、过渡态动作族与过渡态言语族需区分资源类别、逐条触发模式和效应类型 | 2026-11-18 本轮附件 | **本线：** Task 6/7/8 定义与验收；runtime、entry binding、UE/Godot/音频回执仍未完成。 |
| G24 | 玩家控制改变角色主动命令来源，不替换角色底座；保留角色私有感知、系统补全及自动表现 | `cl-laya` 既有共享底座/玩家接管设计 | **玩家切片部分承接：** S1/S3 与 Task 6P/8 验证；完整 Phase 1 控制权/建议/执行一致性仍未验收。 |
| G25 | 玩家角色保留嗅觉、触觉、热觉、味觉等非视听感知，并能获得受权限约束的反馈 | 本线程需求；现有 L1 fact/percept 体系 | **玩家切片部分承接：** S2 只覆盖触觉投影；嗅觉、热觉、味觉和完整玩家呈现留在独立感知/表现工作。 |
| G26 | 玩家可以关闭自然化的小动作、微表情和小口癖 | 本线程明确要求；旧玩家设计已有自动微表现原则 | **玩家切片部分承接：** S3/Task 6P 定义 consumer 与门控；真实执行、抑制和回执尚未验收。 |

### 与快慢思考计划的范围关系

本路线图覆盖完整角色智能体、双引擎、owner 与历史缺口；新两阶段计划只负责快慢思考架构迁移和明确列出的动作、表达、玩家切片。它是路线图的一个有界实施批次，不取代本表。G1–G26 的当前去向已逐项写在状态列；“部分承接”只表示表中所列接缝进入本线，不关闭独立剩余范围。任何 G 项只有在其原 owner/spec/plan 对应的验收证据齐全后才能标记关闭。

重点边界：新 typed N4 仅承接有限高阶信念评估/写回，不覆盖 G10 的结构化高阶记忆 schema；新计划不覆盖 G3/G7/G9/G11/G15/G16/G17/G18/G19/G20/G21 等独立领域的完整闭环。G5 的复杂度阈值路由被替代，不等于认知预算治理被取消。

### 2.2 与 Owner 线的关系

| # | 要点 | 出处 | 状态 |
|---|---|---|---|
| O1 | 角色线与 Owner 改造分开推进，独立分支 | 你的决定 | 分支已建 |
| O2 | 冻结接缝合同：descriptor 五元组、`candidate_digest`、L4 出口命令格式 | 我的约束 | 未做，**P-1** |
| O3 | 候选集不得静默为空的哨兵测试 | 同上 | 未做 |
| O4 | 不碰三个受保护分支，不 rebase/squash；每阶段导出 `git bundle` | 拆分同步 | 约束 |
| O5 | 新增公开 `/ws` 消息要带 pydantic 模型；改共享档案标 `[shared-asset]` | 拆分同步 | 约束 |
| O6 | 拆分仓库在 G2 验收之后，现在不执行；不等它 | 你的决定 | 已定 |

### 2.3 动作底座、Godot、UE、Blender

| # | 要点 | 出处 | 状态 |
|---|---|---|---|
| E1 | 目标是适配更多引擎，**不是换引擎**；Godot 端动作底座不得删除 | 你的要求 | 约束 |
| E2 | UE 5.8.4；UE 现成资源（含骨架、动作）直接用，骨架注册进现有底座，不强求重定向 | 你的要求 | 进行中 |
| E3 | **（2026-11-12 修订）UE5Mannequin 是唯一人形身体 profile `ue.mannequin5.v1`，MetaHuman 只是外观**（运行时从 Mannequin 重定向，焦点角色 3 到 5 个用）；UE4Mannequin 资源离线重定向 | 你的决定 D3、D5 | 已定，见 [04 规格](../../architecture-v2/05-运行时接入/04-UE动作底座规格.md) §三 |
| E4 | AGLS 作 UE 端移动系统首选；Smart Locomotion 参考后做成新的；**自研 Motor 作 plan B**；仲裁与合成层自写，AGLS/自研只管身体执行层（2026-11-12 确认） | 你的要求 | 评估中，标尺已由 04 规格取代 |
| E5 | 近场约 30 个角色 | 你的数字 | 待性能实测 |
| E6 | 合同统一（digest 改 sha256、forward_axis 冲突、骨词表三套、`res://` 与相对路径分离、坐标系与 tick 声明）**单独一条线** | 你的决定 | 未做，见 §六 |
| E7 | Blender/GLB 新资格化暂停已解除；Blender 线与 UE 资源线并存 | 你的决定 | 已记录 |
| E8 | 资源已登记：8 个 manifest，授权一律 `unknown`；AGLS 你称已购买，凭证待补 | 资源登记 | 已做 |
| E9 | 双角色同场景至少验证一次（Godot 与 UE 都要） | 你的要求 | §五、§七 |
| E10 | `CharacterTask45Probe.gd:85` 报找不到 `CharacterMotor`：Godot 端已有失败 | 基线发现 | 待修，属 Godot 阶段 |
| E11 | MCP：Godot 与 UE 都已接，Codex 已用；Claude 这边**2026-11-12 起要接 UE MCP**（UE 内置 ModelContextProtocol 插件，`http://127.0.0.1:8000/mcp`，需先在 UE 执行 `ModelContextProtocol.StartServer`） | 你的说明 | §七、§九 |

### 2.4 流程与约束

| # | 要点 | 出处 |
|---|---|---|
| C1 | 分主题讨论，先讨论后动手 | 你的偏好 |
| C2 | 我出规格，Codex 写代码 | 你的决定 |
| C3 | 评测夹具哈希不得静默刷新，必须记录旧哈希、新哈希、来源提交 | 基线文档与你的确认 |
| C4 | 不使用镜像站或第三方中转推送；公开仓库推送即发布，备份用 `git bundle` | 拆分同步 |
| C5 | `AGENTS.md`：点击类操作由你执行；批量导入前小样本；无证据不标记完成；PIE 截图不得用桌面截图冒充 | `AGENTS.md` |

## 三、角色智能体缺口：实施顺序

依赖决定顺序，不由难度决定。

```
P-1 地基：分支（已建）、基线（已跑）、冻结接缝合同、哨兵测试
 ├─ P0  评测夹具修复 ─────────────→ 给后面所有改动提供量化标尺
 ├─ P1  地基缺陷：G3、G6、G8
 │       └─ P2  智力调节：G4 → G5 → G9
 ├─ P3  Laya score/noul（§四；依赖现有 gateway/状态/写回，不再以前置 R5 阈值路由为条件）
 ├─ P4  感知通路：G7、G17、G19（后端先行，引擎后接）
 └─ P5  Owner 垂直切片：G13（Social、Combat、Soul、Speech）
        └─ P6  表达与协同：G14、G15、G16、G10、G11
```

P0 与 P1 可并行。P5 开工前，每个切片先和 Owner 线确认合同。

| 阶段 | 内容 | 验证 | 依赖引擎 |
|---|---|---|---|
| P-1 | 接缝合同测试 + 哨兵 | 合同测试通过；Owner 侧改动使候选集为空时测试失败 | 否 |
| P0 | 见 P0 任务书 | 15 个夹具失败转通过，其余节点不变 | 否 |
| P1 | G3 世界标识取自世界模式；G6 缺认知层拒绝；G8 召回不裁掉更新证据 | 用 `bakery-district` 实测锁互相可见；F043 转通过 | 否 |
| P2 | G4 provider effort；G5 按本轮协作边界重写路由；G9 概率性失误 | 原验收与新专项分别核验，不沿用旧阈值结论 | 否 |
| P3 | `score`/`noul` | 见 §四 | 否 |
| P4 | G7 朝向与清晰度；G17 内容级失真；G19 旁观者 fan-out | 规格 §12.2 的 P1–P5 | **是**（要引擎给视线与遮挡） |
| P5 | 每个 owner 一个垂直切片：意图 → L4 → owner 回执 → 回写 → 恢复（G13） | 真实 owner receipt，不以前端 signal 替代 | 部分 |
| P6 | 语音、协同、学习、高阶记忆、ThoughtMode（G14–G16、G10–G11） | 各自的验收 | 语音与协同依赖引擎 |

## 四、Laya `score` / `noul` 任务承接（2026-11-18 修订）

状态：`requirements-adopted / design-revised / implementation-planned / runtime-unverified`。合同见[快慢思考总体规格 §10.1–10.5](../design/fast-thinking-chain.md)，执行拆分见[总体计划](../plans/fast-thinking-chain-implementation.md)与[typed 实施子计划](../plans/typed-cognition-implementation.md)。这里的 P3 是本总路线的 typed 工作，不是表达闭环的 P3。

| ID | 当前任务与消费者 | 状态 |
|---|---|---|
| S1 v2 | 情境显著性/主观风险/机会/模糊度 → L2 评价提案；不再前置决定快慢路由 | 原同步复杂度方案被替代；新任务 planned |
| S2 | 候选风险/目标贡献 → 模型方案评价，不按最高分自动行动 | planned |
| S3 | 目标紧迫度 → 原目标 owner 的更新提案，不直接改目标 | planned |
| S4 | 情绪/张力/注意状态 → CharacterDynamicStateDelta，首批 fear/stress_load | planned |
| S5 | 需求压力/满足 → 原 need-tension 路径 | planned |
| S6 | 关系评价 → social-memory；区别瞬时感受与长期关系基线 | planned |
| S7 | 主观复盘 → 认知提案，保留客观 BehaviorEvaluation | planned |
| N1 | 普通信念 P(true) → 来源/极性明确的信念提案 | planned |
| N2 | 可见性主观诊断；不得改变 visible_target_refs 或动作准入 | planned，非首批 |
| N3 | 他人陈述可信程度 → 信念/社交解释提案，不等于长期 trust | planned |
| N4 | 有限高阶信念 → 现有 higher-order memory；结构化高阶记忆仍依赖 G10 | planned |
| N5 | 计划所依赖的假设 → 取证/规划输入，不替代执行前置条件 | planned |

两阶段：第一阶段复用现有 gateway/ledger/writeback，先接 S4/N1，再补其余任务；第二阶段再让普通模型/Deep Model 在工具循环里调用 Laya。typed 第一阶段不依赖旧 R5 阈值公式。所有任务按需评估，不把三类输出或所有维度固定放在每次 choice 前。

硬边界：score 保留期望与分布，不 round 冒充 choice；noul 不直接变布尔或事实；缺输入为 unknown，不取 0/low；不直接映射到现有 confidence；同事件不重复累加。Laya、普通模型、Deep 共享原认知提交入口，按原来源、版本、expiry、取消与幂等校验，迟到结果不覆盖新状态。旧 S1 等级文件的“无输入取 0、同步前置评分、所有任务去角色化”不再适用。

已有基础：动态/需求状态、AffectEngine、NeedTensionEngine、有限记忆与 MindDeltaLedger/写回路由已有实现，不能重列为整套待开发；缺的是 typed 任务、producer 交接、实际接线、异步准入及验收。历史真实协议探针不等于生产消费已完成，模型服务本轮是否运行未核实。

验收按任务单列 schema/usage、量表或概率校准、CPU 时延、取消/过期/stale、consumer acceptance、恢复和后续回合消费；choice 命中率不能代替。动作仍只用实际可用能力，动态组合按底座登记规则校验；纯认知写回不伪装成 L4 身体动作。

## 五、G-B：两个引擎都能被后端驱动

### 5.1 共同的完成定义（两个引擎一致）

后端驱动下，**两个角色在同一场景**，各自：

| 维度 | 验收 |
|---|---|
| **身份独立** | 各有 `actor_id`，各自独立 L1 感知、独立回合，不共享"团队脑" |
| **动作** | 后端意图 → 语义动作 → 引擎里本地执行（位移由单一写者）→ 回传 `motion_state` 与执行结果；结果经 owner 回执才算事实 |
| **语言** | 一个角色说话（含取消），另一个角色经感知链"听到"后才产生反应，**生成音频不等于听见** |
| **社交** | 一方行为被另一方感知并影响其后续意图；至少一次协同信号，经各自 owner 回执 |
| **感知限制** | 背对不可见、被遮挡只剩模糊线索；表现层不显示未感知信息 |
| **拒绝与恢复** | 过期/重复输入有拒绝码；暂停表现冻结；断线按 revision 对账 |
| **证据** | 编辑器或 PIE 截图（**不用桌面截图冒充**）+ 日志 + 后端回执；无证据不标记完成 |

### 5.2 Godot 阶段（先做）

**现状**：Godot 端已有 `CharacterActor`（唯一宿主）、`CharacterMotor`、`ActorActionArbiter`、`MotionContributionComposer`、一批探针场景（`CharacterAgentExecutionProbe`、`AutonomousSocialContactProbe`、`EmbodiedHandoffProbe`……）。设计文档规定的验证顺序是 **A 跨情境 → B 连续 Boss → C 双角色协同**，B/C 要用**新的隔离场景**，不得借用 `StreetCombatDemo`。

**已知阻塞**：`test_task45_headless_probe…` 失败，`CharacterTask45Probe.gd:85` 报"找不到类型 CharacterMotor"（Godot 4.6.3）。这是 G-B 的第一个要修的点。

| 步 | 内容 | 谁做 | 依赖 |
|---|---|---|---|
| GD-0 | 修 `CharacterMotor` 类型解析；恢复 Godot 探针基线 | Codex（Godot MCP） | 无 |
| GD-1 | 重新测量 Godot 端验证基线（各探针逐个结果） | Codex | GD-0 |
| GD-2 | **A**：单角色跨情境闭环（沿用已有 worktable 切片，补语言与社交） | Codex | P1、P2 |
| GD-3 | 感知通路：把朝向与遮挡从引擎回传到后端（对应 P4） | Codex | P4 |
| GD-4 | **C 先于 B 吗？**：用户要求"至少两个角色同场景"，所以**把 C（双角色）提前到 GD-4**，B（连续 Boss）放在其后 | Codex | GD-2、GD-3 |
| GD-5 | 双角色同场景：独立 identity、局部输入、协同信号、各自 receipt | Codex + Claude 审查 | P5、P6 |

> **一处与设计文档的差异**：设计文档规定 B 通过之后才进 C。你的要求是"至少两个角色同场景"，没有要求 Boss。我建议**把 C 提前，B 后置**，但这改变了设计文档的顺序，需要你确认。

### 5.3 UE 阶段（在 Godot 之后）

**现状（2026-11-12 修订）**：UE 端**目前没有连接后端的代码**。设计见 [04 规格](../../architecture-v2/05-运行时接入/04-UE动作底座规格.md) 与子设计 A、B；AGLS 只做了静态阅读（E0），无一项硬性检查达到"通过"。

**范围（用户决定 2026-11-12）：补全周期的 UE 阶段只做 A（身体与外观）、B（仲裁与合成）和地面移动，验证双角色同场景。扩展移动（骑乘、攀爬、梯子、云梯、游泳）不在本周期内，C 子设计作设计储备，排期归 Demo 线。**

| 步 | 内容 | 谁做 | 依赖 |
|---|---|---|---|
| UE-0 | **前置**：多引擎合同统一（§六），否则两端合同分叉 | Codex，Claude 出规格 | 无 |
| UE-1 | 已完成：骨架策略定为 UE5Mannequin 身体 + MetaHuman 外观（E3） | — | — |
| UE-1b | UE 5.8.4 实测：固定步长与角色移动组件/Mover 的关系；位移路径枚举（B 子设计 7.3） | Codex（UE MCP），Claude 核验 | 无 |
| UE-2 | AGLS E1（地面移动）：关掉自带 AI/StateTree，用最小控制器驱动 | Codex（UE MCP） | UE-1b |
| UE-2b | UE4→UE5Mannequin 离线重定向小样本，过资格化（A 子设计 第五章） | Codex，用户看效果 | 无 |
| UE-3 | UE 端后端连接：协议客户端，收意图、发 `motion_state`、回执（第一阶段"仅后端 store"） | Codex | UE-0 |
| UE-4 | 身体执行层适配：按 04 规格 H1–H16 中地面移动相关项；AGLS 不满足则 plan B（自研 Motor） | Codex | UE-2、UE-3 |
| UE-5 | 感知回传（朝向、遮挡） | Codex | P4、UE-3 |
| UE-6 | 双角色同场景，复用 Godot 阶段的验收用例 | Codex + Claude 审查 | GD-5、UE-4 |
| UE-7 | 近场约 30 角色规模验证（E3 证据等级，其中 3 到 5 个 MetaHuman） | Codex | UE-6 |

**骨架策略**已由用户决定（E3），不再是待处理张力；仍无数据的是约 25 个 Mannequin 网格角色的开销，由 UE-7 实测。

## 六、多引擎合同统一（单独一条线）

你已决定单独一条。这是 UE-0 的内容，也直接影响 Godot 阶段，因为合同要在两端同时成立。盘点出的五处 Godot 假设：

| # | 问题 | 位置 | 处理方向 |
|---|---|---|---|
| X1 | digest 用 GDScript `hash()` 的 63 位值，跨引擎不可复现 | `CharacterControlIntent.gd:61-62` | 改 sha256 规范 JSON |
| X2 | `forward_axis` 自相矛盾：`humanoid.v1.json` 写 `+Z`，包 manifest 写 `-z` 加 `visual_yaw_degrees:180` | 两个 JSON | 统一语义，声明坐标系 |
| X3 | 三套骨词表：17 个规范骨、`humanoid.v1.json` 混合名、UE 的 `upperarm_l` 风格 | `CanonicalSkeletonProfile.gd:7` 等 | 一张映射表，按骨架家族分别登记 |
| X4 | tick 取 `Engine.get_physics_frames()`，帧号语义绑定引擎 | `CharacterControlIntent.gd:36` | 明确 `physics_tick` 的跨引擎语义 |
| X5 | float 进摘要，而 UE 接入规格要求跨宿主逐字节一致且禁浮点 | `embodied_interaction.py:97` | 固定精度或整数化 |
| X6 | `res://` 路径与相对路径混用 | 包 manifest | 分离引擎路径与资产相对路径 |
| X7 | UE 的 `authoritative / predicted / presentation_only` 与 Godot 的 Mode B/C 没有映射 | 两份规格 | 补映射表 |

约束：**Godot 端动作底座不删**，合同变更必须让 Godot 适配新合同，而不是丢弃。

## 七、MCP 使用安排（指导 Codex 用）

- **Codex 已接**：`godot-mcp-pro`（`.codex/config.toml` 里有）。UE 的 MCP 我在 Codex 项目配置里**没有看到**，**不知道 Codex 用的是哪一个**，需要你告知。
- **Claude 这边（2026-11-12 修订）**：用户要求接入 UE MCP（内置 ModelContextProtocol 插件）。此前我的全局 MCP 只有 playwright、context7、puppeteer、fetch、github、filesystem、serena、memory、everything、git、xmind，无 UE。
- **安排**：Godot 与 UE 里的所有读写操作由 Codex 经 MCP 完成；我写**操作清单与验收标准**，Codex 回传**日志、截图、节点清单**，我据此核验。
- **要不要给我也接**：**建议接，但只读用途**。理由：我要核验 Codex 的结论（骨骼树、场景树、蓝图结构），靠它转述会再次引入误差，就像这次资源登记里 haiku 的两处误报。你决定。若接，我建议先接 UE 的 MCP（因为我读不了蓝图和 `.uasset`，这是我最大的盲区）。

## 八、验证与证据规则

沿用 G0/G1 的方法，并加三条：

1. **逐节点对照**：每次提交前后对 `failed-nodeids.txt` 比较；既有通过节点不得变失败；已记录失败的名称与签名不变。
2. **同口径重跑**：同一环境（`D:\Temp\paralls-g0-py312`）、同一启动方式（仓库根、`PYTHONPATH`、`PYTHONUTF8=1`、**不用 `python -I`**）。
3. **分类文档会过时**：基线分类文档日期早于当前代码，不能直接当现状（v4 runner 的 18 项已被 `ace35ff3` 修复就是例子）。**每个阶段开工前先重新测基线。**
4. 引擎侧证据：编辑器或 PIE 截图，不得用桌面截图；`AGENTS.md` 的内存栅栏（可用内存低于 8GB 停止大型导入）适用。
5. 每个阶段性提交导出 `git bundle` 到 `D:\cl-laya-evidence\bundles\`。

## 九、风险与未核实项

| # | 风险 | 说明 |
|---|---|---|
| K1 | 本地 Laya 服务现在是否可用 | 本轮未启动、未核实在线状态；已有真实三类型协议探针记录，后续仍需实际任务的 CPU/语义/consumer 验收，不能将旧探针拒绝说成协议尚未测过 |
| K2 | Codex 与我并行改同一仓库 | Codex 仍在 `codex/g0-b3-ingress-20261109` 上提交；P4 会碰 `main.py`，合并时冲突风险高 |
| K3 | 基线环境在 `D:\Temp` | 被清理则基线无法复现；建议你把 `paralls-g0-py312` 复制到非 Temp 位置 |
| K4 | AGLS 授权 | 你称已购买，凭证与条款原文待补；条款是否允许团队共享源码未核实 |
| K5 | 蓝图不可读 | AGLS 与 Smart Locomotion 的核心逻辑在蓝图里，我只能经 Codex 的 MCP 间接核验 |
| K6 | 30 角色性能 | 无数据；MetaHuman 加 AGLS 的 Pose Search 在 30 个角色下的表现完全未知 |
| K7 | 5.8.4 行为 | MetaHuman 流程我只查到 5.6/5.7；AGLS 5.8 构建的小版本未核实 |
| K8 | 设计文档顺序与你的要求有差异 | B/C 顺序，见 §5.2 |

## 十、需要你确认

1. §二 的要点回溯清单有无遗漏？尤其是你记得但我没列的。
2. §四已于 2026-11-18 承接：先接 S4/N1，分批补全其余 typed 任务，第二阶段接模型协作循环；不再等待确认旧 S1 路由方案。
3. §5.2：把"双角色（C）"提前到"连续 Boss（B）"之前，同意吗？
4. §七：给我也接 UE 的 MCP（只读）？另外请告知 Codex 用的是哪个 UE MCP。
5. K3：把专用 Python 环境复制出 Temp。
