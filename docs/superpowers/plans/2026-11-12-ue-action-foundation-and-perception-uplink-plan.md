# UE 端动作底座与感知事实上抛方案

- 日期：2026-11-12
- 状态：**草案，待用户确认**。方案与规格，不表示任何代码或引擎资产已修改。
- **2026-11-12 用户已决定 U3、U9、U10，并搁置拆分仓库方案，见 §十一。**
- 上级：[总路线](2026-11-11-character-agent-completion-master-roadmap.md)、[UE 接入规格](../../architecture-v2/05-运行时接入/01-UE接入规格.md)、[Agent 接入规格](../../architecture-v2/05-运行时接入/02-Agent接入规格.md)
- 依据（本方案的事实来源，均已读）：
  - [动作底座设计初衷研究](research/2026-11-11-action-foundation-design-intent.md)
  - [感知上抛设计初衷研究](research/2026-11-11-perception-uplink-design-intent.md)
  - [MetaHuman 骨骼树](research/bonetreemetahuamn.md)（用户提供）
  - [AGLS 接口评估](../../art_resources/evidence/candidate-agls/v2.0-ue5.8/interface-review.md)
- 本方案取代 [移动执行层选型标尺](../../architecture-v2/05-运行时接入/03-移动执行层选型标尺.md) 草案中的 H1–H11（见 §六）。

## 0. 方法与约束

用户要求：**目的是对的，具体实现不足或不对就提出来**。所以本方案的顺序是：先写 Godot 设计**要达成什么**，再判断 Godot 实现哪里偏离，最后定 UE 怎么做。UE 不照抄 Godot 的实现。

每条结论标注来源等级：

| 标记 | 含义 |
|---|---|
| **[证实]** | 我读过原文或代码，或在本会话中实测 |
| **[研究]** | 来自子智能体的研究稿，我抽查过部分，未逐条核对 |
| **[推断]** | 我的判断，没有直接证据 |
| **[待定]** | 必须用户决定 |

## 一、已确定的事实

### 1.1 MetaHuman 骨架（用户提供的骨骼树，我已解析）[证实]

| 项 | 结果 |
|---|---|
| 骨骼总数 | 342，**0 个重名**（2026-11-12 用户更新文档后重新解析；此前版本有 4 个重复的 `upperarm_twist_0N`，已消除） |
| 顶层 | `root` → `pelvis`，**`root` 下只有 `pelvis` 一个子骨**；`pelvis` 的子骨为 `spine_01`、`thigh_l`、`thigh_r` |
| **头部** | **`head` 是叶子节点，下面没有任何骨。面部关节不在这个骨架里**（面部骨名数为 0），面部是另一个资产 |
| 手/腿规模 | 左手子树 108 骨；左腿含脚 33 骨；左右完全对称，中线骨只有 10 个 |
| 脊柱 | `spine_01` 到 `spine_05`，颈 `neck_01`、`neck_02`，`head` |
| 腿 | `thigh` → `calf` → `foot` → `ball` |
| **没有** | `center_of_mass`、`interaction`、`ik_foot_root/l/r`、`ik_hand_root`、`ik_hand_gun`、`ik_hand_l/r`——**共 9 个，全部缺失** |
| 额外的骨 | 相对 UE5 Manny 多出 262 个：扭转骨（26）、修正骨（约 142，含 `bulge/half/slide/mcp/pip/dip/palm`）、手指（222，含各指多段）、脚趾（`bigtoe/indextoe/littletoe`）、膝与踝修正（`calf_knee`、`ankle_fwd/bck`）、`clavicle_pec` 等 |
| 与 Manny 的关系 | Manny 的 89 个骨名里，80 个在 MetaHuman 里存在；缺的就是上述 9 个 |

> 这印证了我此前两个独立来源（动画文件字符串、搜索摘要）的结论：**MetaHuman 默认骨架没有 Manny 的 IK 辅助骨**。现在是用户提供的原始骨骼树，证据等级最高。

### 1.2 对 AGLS 的直接影响 [证实 + 推断]

- **[证实]** AGLS 源码写死了 `ik_foot_l`、`ik_foot_r`、`root`（`AGLS_AI_AnimInstanceBase.cpp:502-503`、`AGLS_AI_AnimInstanceSimpleCore.cpp:222-238`）、`ik_hand_gun`（`CombatAnimSetup.h:63`）。
- **[证实]** MetaHuman 没有这些骨。
- **[推断]** 因此 AGLS 直接套在 MetaHuman 上，脚部 IK 与持枪相关逻辑会失效。可行的做法有两种：(a) 把 `ik_*` 骨补进 MetaHuman 骨架；(b) 用 AGLS 的另一条不依赖 `ik_*` 的路径。哪条可行**我没读蓝图，不知道**。
- **[待定]** 补骨会修改共享的 MetaHuman 骨架资产，与"骨架注册为新配置"的原则有张力（见 §四）。

### 1.3 两个引擎的现状对照 [证实/研究]

| | Godot | UE |
|---|---|---|
| 动作底座 | 已有：`CharacterActor`、`ControllerPort`、`Arbiter`、`MotionContributionComposer`、`CharacterMotor`、`RoleAnimationController`、资产注册表 | **零实现** |
| 感知上抛 | `raw_fact_event` 链路已通；`embodied_spatial_sample` 后端有接收端、**Godot 没发送方** | **零实现，且没有连接后端的代码** |
| 后端接收 | 同一套 `/ws` | 同一套 `/ws`，不分引擎 |

## 二、感知事实上抛

### 2.1 设计初衷 [研究，核心引文已抽查属实]

设计把链路分成三段：

| 段 | 谁做 | 责任 |
|---|---|---|
| 产事实 | 引擎（L1 发射器） | 报"光、声、状态、位置、接触发生了什么变化"。**不得说谁确定感知到了** |
| 运输 | 事件总线 | `raw_fact_event` 单一出口，按 `fact_family` 路由 |
| 高阶推断 | 后端 | 编译候选，做逐角色过滤（Stage B），决定每个角色知道什么 |

**原文禁令**（已核对）：
- full-phase1 设计：L1 "must not say who definitely perceived the event"；禁止 "directly generating candidate percepts in Godot" 与 "character-private perception in Godot"。
- Stage B 设计：禁止 "push filtering back into Godot"。
- 对齐迁移设计把"最终遮挡与感官置信度的数学"列为 **Do Not Freeze Yet**——**有意留空，不是遗漏**。

> **纠正我此前的说法**：我曾说"引擎只报测量、后端算可见性"是设计初衷。**设计里没有这条正向条文**，那是我加的。禁令是真的，正向的"引擎报什么"并没有写。

### 2.2 Godot 实现偏离了初衷的地方

| # | 偏离 | 等级 | 证据 |
|---|---|---|---|
| D1 | **Godot 在本地做视锥加射线，判定"看见"之后才发事实；没看见就什么也不发**。这实质上是引擎决定了谁看见，且后端收不到"没看见"的信息 | **[证实]** | `CharacterActor.gd:811-847`：`visible.is_empty()` 直接 `return` |
| D2 | **更正（2026-11-12，已读 `288d91d6` 全文与测试）**：此前概括为"让视觉事实只投 source，第三方永远收不到"，**抓住了结果、漏了动机**。该提交修的是一个**方向错误**：`char_c` 注视 `char_a` 的事实原先被投给了被看者 `char_a`，等于把"有人看我"当成 `char_a` 自己看到的。提交改投观察者，并新增测试 `test_visual_candidate_is_not_delivered_to_its_target_actor`。**真正的缺口**是另一类：世界可见变化（挥剑、说话）没有分发给旁观者的机制 | **[证实]** 已读提交 diff 与测试 | `288d91d6`：`main.py`、`per_character_percept_filter.py`、两个测试文件 |
| D3 | 过滤空转：朝向恒 `True`，清晰度恒 1.0，不读 `observability` | [证实] | `per_character_percept_filter.py:27,33`；`main.py` 硬编码 |
| D4 | `occluded` 一个字段三种语义 | [研究] | 未逐处核对 |
| D5/D6 | 时钟与 TTL 用客户端时钟：Godot 只发 `Time.get_ticks_msec()`，后端同时当单调 tick 和墙钟 | [研究] | `raw_fact.py:96-103` |
| D7 | `raw_fact` 没有 `event_id`，后端不做幂等 | **[证实]** | `raw_fact.py` 无 `event_id` |
| D8 | `raw_fact_event` 主连接路径不校验 session 绑定 | [研究] | `main.py:4314`，**我未核对；若属实是安全问题，需要单独核实** |

另：**空间采样没有发送方是设计有意延后**（10-20 设计写 "Godot work remains last"；G1 列为 B3 未验收）。不是遗漏。

### 2.3 UE 方案

**原则（来自设计原文）：引擎报"世界发生了什么"，后端决定"谁知道什么"。**

#### 2.3.1 引擎端做什么

| 做 | 不做 |
|---|---|
| 在场景里做**物理测量**：视锥、射线、距离、夹角、遮挡物类型、声源可达、接触 | **不判断"某角色是否看见"**，不在本地裁剪事实 |
| 把测量**作为事实上抛**，**包括"没看见"的情形**，并对所有潜在观察者上抛 | 不生成候选感知、不生成角色私有感知、不发社交解释字段 |
| 声明时钟域与引擎帧号 | 不用引擎时钟决定世界时间 |

> D1 在这里被**反转**：UE 不学 Godot 的"看见了才发"。要发的是"观察者 A 与目标 B 之间的测量结果"，无论后端最终是否算作看见。**[推断]** 这是对设计原文的合理读法，但设计没有写成正向条文，所以 §七 把它列为需要你确认的设计修订。

#### 2.3.2 信封与分类

用已有 `raw_fact_event`，**不新增消息类型**（见 §七 对此前建议的更正）：

| 类 | 内容 | 频率 | 消息 |
|---|---|---|---|
| 语义事实 | 到达、被阻挡、接触、开门、说话 | 事件触发 | `raw_fact_event`（有） |
| 持续状态 | 可见性变化、占据 | `effect_kind` set/clear/replace，带 `ttl_ms` | `raw_fact_event`（有） |
| 空间采样 | 位置、朝向 | **低频或语义点，不逐帧** | `embodied_spatial_sample`（后端有，客户端缺） |

**引擎无关的最小合同** [研究，来自 `raw_fact.py` 等]：
- `raw_fact_event` 必填：`fact_family`、`fact_type`、`producer_ts`、`room_id/scene_id/zone_id`、`source.system`、`targets`。
- 鉴权：`websocket_session_bind`（每连接一次，返回 `allowed_actor_refs` 与租约）；`embodied_controller_bind`（返回 `connection_epoch`）。
- 空间采样：先 `embodied_spatial_resume_request`；`physics_tick` 严格递增；新绑定的第一个样本必须等于上次已接纳位置；位移按后端单调时间限速；幂等键 `(进程, 绑定, tick)`。

**带 Godot 假设、UE 必须重新定义的**：

| 项 | Godot | UE |
|---|---|---|
| 时钟 | `Time.get_ticks_msec()` | 声明 `clock_domain`，后端接收时间为准 |
| 物理步 | `Engine.get_physics_frames()` | UE 的固定步计数，**需声明 tps**；**[待定]** UE 默认可变帧率，是否启用固定步长要决定 |
| 前向 | `-Z` | UE 为 +X 前、Z 上、cm（**[推断]**，需查官方文档），后端按米，需转换 |
| 眼高常量 | 1.4/0.8 | 由角色资产声明，不写死 |
| 引用格式 | `res://`、`node_path` | UE 资产路径，**不能进合同**，用 ID |
| 凭证 | 环境变量 | UE 宿主约定，机制可沿用 |

#### 2.3.3 UE 里的落点 [推断，未验证]

- 每个角色一个**感知测量组件**：对周围潜在观察目标做视锥与射线，按节奏产出测量；
- 一个**事实上抛子系统**：统一收集、批量构造信封、经**单一连接**发送，带 `actor_id`、`connection_epoch`、`event_id`；
- 断线重连按 revision 对账，未决结果不猜。

**具体用 UE 的哪些类、C++ 还是蓝图，我不写。** 该交 Codex 经 UE MCP 在编辑器里确认。

### 2.4 必须同步修订的后端合同

这些是"多引擎合同统一"线的第一批，不修则 UE 与 Godot 都会学到缺陷：

| # | 修订 | 对应偏离 |
|---|---|---|
| C-P1 | `raw_fact` 加 `event_id`，后端幂等 | D7 |
| C-P2 | 引擎声明 `clock_domain`、`source_frame_index`；`monotonic_tick` 与 TTL 截止改用**后端接收时间** | D5/D6 |
| C-P3 | **区分两类视觉事实，给第二类补分发机制（不是撤掉 `288d91d6`）**：① 观察者视角事实（如 `fixed_gaze_on_target`，`source` 是看的人）只投给 `source`，这是 `288d91d6` 修对的；② 世界可见变化（挥剑、说话、开门）分发给所有在可见范围内的潜在观察者，现在缺这条路径（`PerActorPerceptionContext` 设计了没实现） | D2（已更正，见下） |
| C-P4 | `observability` 收窄为"事实理论上能被哪些通道感知"；`occluded` 改为带观察者维度的结构 | D4 |
| C-P5 | `raw_fact_event` 主路径校验 session 绑定与 actor 授权 | D8 |
| C-P6 | 空间采样的触发条件定下：语义点或限频，与 v2"不逐帧入账"对齐 | 研究 §5.3 冲突 1 |

**C-P3 会改一个 10-22 的有意提交，需要用户确认。**

## 三、动作底座

### 3.1 设计初衷 [研究，抽查 5 条代码断言全部属实]

底座要解决四件事：

| 问题 | 做法 |
|---|---|
| player、NPC、agent 各自长出一套身体 | **换源不换身**：三种来源只是 adapter，身体、装备绑定、授权路径不变 |
| 认知泄漏进引擎，或后端假设自己知道逐帧物理 | 引擎只管本地执行，后端只管语义与结算 |
| 并发动作没有唯一协调者 | 每角色每 tick **一个仲裁结果** |
| 动画时机与世界事实脱节 | marker 只是候选，须与同 tick 接触证据合并后才发 `ActionAttempt` |

**明确不解决**：世界结算、Mode C（身体流、回滚、权威物理）、刚体确定性、运行时 IK。

### 3.2 Godot 实现偏离设计的地方

| 偏离 | 等级 | 证据 |
|---|---|---|
| 同一 tick 仲裁两次，移动路径用空占用表 | **[证实]** | `CharacterActor.gd:302/1056`、`CharacterMotor.gd:29` |
| `streetdemo.gd` 仍直接调 `move_and_slide()` | **[证实]** | `streetdemo.gd:58` |
| 两套权威协议并存：`ActionAttempt` 与 `EmbodiedActionRequest` | **[证实]** 两个类都存在 | `embodied_interaction.py:88,266` |
| 重定向器把脚、手、武器挂点、根运动、marker 五项资格写死为通过 | **[证实]** | `MotionRetargeter.gd:99-103` |
| 取消、恢复落在动画控制器的墙钟计时器上，而非仲裁器 | [研究] | |
| 街战 marker 用墙钟，接触证据来自自写射线而非 Motor | [研究] | |
| 设计了没实现：根运动校准、通用权威恢复与回放、binding revision、上半身并发 | [研究] | |
| 三个街战包的近战动作目前都不可执行 | [研究] | 缺 target_refs、owner 回执、接触证据 |

### 3.3 UE 动作底座的 10 条不变量 [研究，出处可回溯]

这是 UE 方案的**合同**。AGLS 与自研 Motor 都要通过同一张检查表。

| # | 不变量 |
|---|---|
| I1 | **一角色一宿主，换源不换身** |
| I2 | **一个语义意图入口**：只接受语义，不接受 Transform、骨骼、clip；引擎自带的 AI/行为树/感知不得成为第二决策源 |
| I3 | **每角色每 tick 一个仲裁结果**；引擎内 ability/montage 系统不得自行准入动作 |
| I4 | **一个身体写者**：位移、重力、碰撞、朝向、根运动消费只有一个组件；根运动、冲量、修正先成为候选，再合成一条命令，单次消费 |
| I5 | **表现跟随身体**：动画系统只消费运动状态，不写位移与世界事实 |
| I6 | **marker 是候选不是接触**：同 tick 与接触证据合并后才发尝试 |
| I7 | **本地完成 ≠ 权威结果**：intent/request/execution/result 四态分开；预测不得冒充已提交 |
| I8 | **不逐帧入账**：位置、骨骼、动画状态不进账，只在语义点提交 |
| I9 | **语义 id 稳定、资产可替换且先资格化**；不合格资产 fail-closed |
| I10 | **运行模式显式声明**；联网身体同步（物理权威）单独决策，**不能随引擎默认网络移动自动启用** |

### 3.4 UE 特有的两个风险（标尺此前遗漏）[研究 + 推断]

1. **GAS 能力和 Montage 可能成为第二个动作调度者**（违反 I3）。AGLS 自带 `IWALS_AbilitySystem` 与 `CombatCore`。
2. **UE 的 CharacterMovement 默认带网络复制和客户端预测，会成为隐性的物理权威**（违反 I10）。设计明确写了"不能让插件顺便启用 Mode C"。

### 3.5 骨架方案

#### 3.5.1 设计允许吗

**允许**。研究稿 §4.3 引了三处原文：10-02 spec §9 "骨架拓扑不同但可建立稳定 canonical mapping → 独立 profile + 共享语义目录"；AD 工作流 §2.4 "一个项目可以注册多个中介骨架"；9 月通用化 §6.2 "极端差异 → 独立 skeleton profile 或独立动作族"。

条件（研究稿归纳）：新 profile 有稳定 ID、canonical 映射、层级摘要、rest pose、单位、**前向轴只在一处定义**、root motion 规则、挂点；每个动作过资格报告；跨 profile 共享走**离线**重定向。

#### 3.5.2 三个骨架 profile 并存 [证实 + 推断]

| profile（拟） | 来源 | 骨数 | IK 辅助骨 | 在手的动画 |
|---|---|---|---|---|
| `ue.manny5.v1` | UE5 Manny | 89 | 有 | 弓箭手包（500 序列）、Smart Locomotion |
| `ue.mannequin4.v1` | UE4 Mannequin | 68 | 有（但与 UE5 的 IK 命名不同，**未核实**） | 剑包、3583 包 |
| `ue.metahuman.v1` | MetaHuman | 342 | **无** | Locomotion 8 个（文件里有，但骨架资产不在包内） |

**[推断]** 三个 profile 共用同一套**语义动作目录**（`idle`、`walk_forward` 等），各自登记自己的动作库。

#### 3.5.2a 规范骨词表与 MetaHuman 的实测对照 [证实：2026-11-12 解析骨骼树与 `humanoid.v1.json`]

Godot 的 `humanoid.v1` 有**两层口径**，此前我没区分：

| 层 | 内容 | 来源 |
|---|---|---|
| 最小必需集 | 17 个语义名（`pelvis`、`spine`、`chest`、`left_upper_arm`…），**不含 `heel`** | `CanonicalSkeletonProfile.gd` 的 `REQUIRED_BONES` |
| 完整词表 | 68 个带侧后缀的名（`spine_lower/mid/upper`、`upper_arm_l`…） | `assets/skeleton_profiles/humanoid.v1.json` |

对 MetaHuman（342 骨）：

- **最小必需集的 17 个全部能映射**（`upperarm_l`、`lowerarm_l`、`thigh_l`、`calf_l`、`foot_l` 等；`chest` 选哪一节脊柱需决策）。
- **完整词表 68 个：43 个同名，25 个不匹配**：

| 类别 | 规范骨 | MetaHuman | 处理 |
|---|---|---|---|
| 命名不同 | `upper_arm`、`lower_arm`、`shoulder` | `upperarm`、`lowerarm`、`clavicle` | 一一映射 |
| **节数不同** | `spine_lower/mid/upper`（3 节） | `spine_01..05`（5 节） | **须定折叠规则** |
| 节数不同 | `neck`（1 节） | `neck_01`、`neck_02` | 须定 |
| 一对多 | `forearm/upperarm/thigh/calf_twist` | 各有 `twist_01`、`twist_02` | 须定 |
| 概念不同 | `toe_l/r` | `ball_l/r`，其下另有 5 个脚趾骨 | 须定 |
| **缺失** | `heel_l/r` | 无脚跟骨 | 须判断必需性；`REQUIRED_BONES` 不含它，故倾向可选（**只核对了两处，未搜遍所有使用点**） |
| **在另一资产** | `jaw`、`eye_l/r` | 面部骨架，不在 `metahuman_base_skel` | 见 §九 U9 |

两个细节：
- `humanoid.v1.json` 自己已经把 `spine_lower→spine_01`、`spine_mid→spine_02`、`spine_upper→spine_03`，即**3 节脊柱约定**。UE5 Manny 与 MetaHuman 都是 5 节，所以**两个 UE 骨架与规范词表之间都需要 5→3 折叠**，不是只有 MetaHuman。
- 包 manifest（如 `female_t_external`）用的是第三种写法：语义键映射到 Blender 骨名（`arm_stretch.l` 等）。这印证了研究稿所说"同一 `humanoid.v1` 三套词表"。

**结论**：Godot 现有 `humanoid.v1` 的**动作库 clip 无法直接播在 MetaHuman 上**（clip 轨道使用规范骨键）。UE 端要**为 UE 骨架单独登记一份动作库**，与 Godot 只共享语义动作目录。这正是"独立 profile + 共享语义目录"的实际含义。

**Godot 重定向器对 MetaHuman 无用**：`MotionRetargeter._infer_canonical` 是硬编码别名表，全是 Blender/Rigify 命名（`arm_stretch_l`、`c_index1_base_l`），没有任何 UE 命名；而且它把脚、手、武器挂点、根运动、marker 五项资格项写死为 `accepted: true`。

#### 3.5.2b Locomotion 8 个动画与 MetaHuman 骨架的对照 [证实：字符串核对]

- 342 个 MetaHuman 骨名在 `MM_Idle` 里**全部出现**（7 个序列文件结果一致）。说明这批动画确实建立在这个骨架上。
- 它们**不含** Manny 特有的 9 个骨（`ik_*`、`center_of_mass`、`interaction`）。
- **边界**：这只是字符串出现，不证明每个骨都有有效曲线，也不说明质量或根运动。
- **含义**：UE 官方 MetaHuman 动画本身不依赖 `ik_*` 骨。所以 U7 不一定要"补骨"，也可能是"AGLS 去适配 MetaHuman"。哪个代价小，**没有证据**。

#### 3.5.2c UE 内部本身有两种脊柱 [证实：2026-11-12 实测骨名]

| 骨架 | 脊柱 | 颈 |
|---|---|---|
| UE4 Mannequin（剑包、3583 包） | `spine_01..03`（**3 节**） | `neck_01`（1 节） |
| UE5 Manny（弓箭手包、Smart Locomotion、AGLS） | `spine_01..05`（**5 节**） | `neck_01`、`neck_02` |
| MetaHuman | `spine_01..05`（**5 节**） | `neck_01`、`neck_02` |

所以"UE 用 5 节词表"**不能覆盖 UE4 那批资源**。用户决定（2026-11-12）：**脊柱折叠不可接受，不能兼容就分开做**。落地方式见 §九 U10。

#### 3.5.3 MetaHuman 作主骨架的三个问题

| # | 问题 | 等级 |
|---|---|---|
| M1 | **没有 `ik_*` 辅助骨**，AGLS 的脚部 IK 与持枪逻辑依赖它们 | [证实] |
| M2 | **规模**：342 骨对近场约 30 个角色（用户数字）。MetaHuman 还有面部骨架（单独资产，数百关节）。是否全员用 MetaHuman，需要性能数据 | [推断]，**无任何数据** |
| M3 | **Manny 的动画不能直接用在 MetaHuman 上**：骨名重合 80/89，但比例、rest pose、扭转骨、修正骨不同；跨骨架共享要走离线重定向，不是"骨名一样就能播" | [推断] |

**我的倾向（[推断]，非结论）**：焦点角色用 MetaHuman，成群士兵用更轻的骨架（Manny）。**依据只有一个：规模**。这需要 UE-7 的实测来确认。

### 3.6 身体执行层：AGLS、自研 Motor、或混合

| 项 | AGLS | 自研 Motor（plan B） |
|---|---|---|
| 位移核心 | 继承 UE `CharacterMovementComponent` [证实] | 同样基于 CMC 还是自写，**待定** |
| 意图入口 | 接口为"设步态、姿态、旋转模式"这类状态写入 [证实]，不是带优先级的仲裁 | 按 I1–I10 自定 |
| 本地事实权威 | 有生命、伤害、GAS 属性集 [证实]，需旁路 | 无 |
| 自带决策 | StateTree AI、视觉感知、近战 AI [证实]，**需整体停用** | 无 |
| MetaHuman 兼容 | **脚部 IK 假设不成立** [证实 + 推断]；283 个 Pose Search 库按骨架构建，多半要重建 [推断] | 取决于设计 |
| 根运动 | 自定义移动下同时播放根运动的功能标注 "(NOT FINISHED)" [证实] | 取决于设计 |
| 成本 | 直接用，但要适配与旁路 | 从零写，UE 里目前**零实现** |

**[推断]** 仲裁与合成层（I3、I4）AGLS 没有对应物，**这一层无论选哪个都要自己写**。所以实际的结构更可能是：

```
后端意图 → [自写] 意图接收 + 仲裁 + 合成 → [AGLS 或自研] 身体执行 → UE 物理/动画
```

这把"AGLS vs 自研"的选择**缩小**为"身体执行这一层用谁"。仲裁合成层不是二选一。**[待定]** 你需要确认这个理解。

## 四、一处必须先决的设计张力

**"Godot 永不承载世界真相"在 UE 上要改写。** [研究]

- Godot 时期 Mode B 的前提是"后端是唯一权威"。
- v2 UE 接入规格 §三允许 UE 作为 Body、Equipment、Status、LifeState、城门机械、Presence 位置承认的 `authoritative` 宿主，前提是有 commit store、canonical writer、epoch fencing。
- 所以不变量应改成"**身体执行层不写事实，事实由登记过的 Owner 写**"。

这就是 D4（UE 是否承载 Owner）。**它直接决定**：
- 空间采样入账谁当权威（研究稿 §5.3 冲突 2）；
- `ActionAttempt` 的 `authority_route` 要不要从 `esm|gameplay|composite` 扩展；
- I7 怎么写死。

**我的倾向（[推断]）：UE 端先不承载 Owner。** 理由：UE 端零实现，承载 Owner 等于在 UE 里做第二份后端。但这是你的决定。

## 五、运行时重定向（待你决定）[研究，未替用户定]

设计初衷是"未经资格化的输出不得进入运行时"，**不是**"运行时一定不能算"。

- 现状：设计把运行时重定向列为 `deferred`。
- UE 的重定向可以确定性执行。若要支持"约 30 近场、多骨架家族、MetaHuman 主骨架"，可改为"**按（源 profile、目标 profile、重定向资产版本）资格化，通过的组合允许运行时执行**"。
- 这直接影响 M3：不允许运行时重定向，则 Manny 动画给 MetaHuman 必须离线预烘焙全部动作；允许，则可以复用 UE 的 IK Retargeter。

## 六、对 03 标尺的重写

研究稿评审了 H1–H11，我核对了条文，**六处成立**，下面按它改：

| 原 | 问题 | 改为 |
|---|---|---|
| H2 | 写成"决策只来自角色智能体"。设计里 player/program 也是合法来源，"单一推进者"指同一时刻只有一个，可切换 | 同一角色同一时刻只有一个推进者，来源可为 player/agent/program |
| H4 | 拒绝码绑在引擎物理帧上；UE 有子步与可变帧率 | 码名保留，键改为**动作底座自有的命令序号** |
| H5 | 照抄 Godot 字段；`gait_actual` 是速度阈值推断，`support_ref` 只是 `"floor"` | 按语义列字段，`support_ref` 须为真实支撑物引用 |
| H6 | 把"hold/零包络"这个 Godot 过渡策略写成硬要求；UE 现成动作大量依赖根运动 | 策略可声明、单次消费、不双重位移 |
| H7 | 没区分世界时钟与动作底座自有 tick | 世界时钟来自 WRK；动作底座用自有固定步长 tick；引擎渲染帧、Timer、AnimNotify 都不是这两者 |
| 遗漏 | 单一仲裁者；marker/证据同 tick 升为硬项；四态分离与生命周期回传；网络移动的隐性物理权威；控制租约；资产准入 fail-closed；确定性回放的层级 | 全部补入，对应 I1–I10 |

**六处我认同，没有再核对每一处的原文行号**；若你要追究其中某一条，我可以回溯到研究稿引的章节。

## 七、对此前说法的更正

| 此前我说 | 更正 |
|---|---|
| "引擎只报测量、后端算可见性"是设计初衷 | **设计里没有这条正向条文**，只有禁令。这是我提出的修订，不是恢复 |
| 客户端声明 `occluded`/`visual` 违反设计 | 字段合规（适配器被授权填写）；违反的是把它当"某角色看见了"的结论来用 |
| 应新增"感知测量"消息类型 | **不必新增**，`raw_fact_event` 已能承载（有 `world.distance_m`、`observability`、`acoustics`），问题在字段语义与分发规则 |
| 标尺 H2/H4/H5/H6/H7 | 见 §六 |

## 八、实施顺序（UE 为重点）

```
A. 后端合同修订（C-P1…C-P6）──┐
B. 多引擎合同统一（X1…X7，见总路线 §六）──┤
                               ├─→ C. Godot 快速验证（含 D1 修正）──→ D. UE
```

UE 阶段：

| 步 | 内容 | 谁 | 前置 |
|---|---|---|---|
| UE-A | 在 UE 项目里**实际打开** MetaHuman 骨架（已有骨骼树）：确认 `ik_*` 补法、是否有重名骨 | Codex（UE MCP） | 无 |
| UE-B | AGLS E1：单独运行，关掉自带 AI/StateTree，用最小控制器驱动 | Codex | UE-A |
| UE-C | 写仲裁与合成层（I3、I4）的规格；**不管选 AGLS 还是自研都要做** | Claude 出规格，Codex 写 | 无 |
| UE-D | 感知测量组件 + 事实上抛子系统 | Codex | A 的合同修订 |
| UE-E | 后端连接（session bind、controller bind、`connection_epoch`） | Codex | A |
| UE-F | 身体执行层：AGLS 过检查表，不过则自研 | Codex | UE-B、UE-C |
| UE-G | 双角色同场景验收 | Codex + Claude 审查 | Godot 阶段的用例 |
| UE-H | 近场 30 角色规模验证 | Codex | UE-G |

## 九、待用户决定

| # | 问题 | 我的倾向 | 依据等级 |
|---|---|---|---|
| **U1** | 感知：引擎上抛含"没看见"的物理测量，后端裁判？（对设计原文的合理读法，不是原文条文） | 同意 | 推断 |
| **U2** | C-P3 撤掉"只投 source"，改一个 10-22 的有意提交 | 同意 | 研究 |
| **U3** | **D4：UE 是否承载 Owner/权威逻辑** | 先不承载 | 推断 |
| **U4** | 运行时重定向：资格化通过的组合是否允许运行时执行 | 允许，但按组合资格化 | 研究，未替你定 |
| **U5** | 仲裁合成层自写，AGLS/自研只决定"身体执行层"。是否接受这个结构 | 接受 | 推断 |
| **U6** | MetaHuman 是否全员使用，还是焦点角色用 | 先不下结论，UE-H 实测后定 | 推断 |
| **U7** | 补 `ik_*` 骨进 MetaHuman 骨架，还是 AGLS 另走不依赖 `ik_*` 的路径 | UE-B 之后定 | 无依据 |
| **U8** | 用 03 标尺重写版（§六）替换原草案 | 同意 | 研究 |
| **U9** | **面部**：`metahuman_base_skel` 不含面部骨，而语言表达需要口型与表情。动作底座是否管面部？ | 不管：面部走表情与口型通道，动作底座只管位移与全身动作。**这是新增设计决策，无原文依据** | 推断 |
| **U10** | **脊柱折叠**：规范词表是 3 节脊柱，UE 两个骨架都是 5 节。升规范到 5 节（影响 Godot 现有动作库），还是在 UE profile 里写折叠规则 | 在 UE profile 里写折叠，不动 Godot（用户要求 Godot 不删） | 推断 |

## 十一、用户决定记录（2026-11-12）

以下决定**优先于**本文前文中与之冲突的倾向和表述。

| 编号 | 决定 | 对本文的影响 |
|---|---|---|
| U3 | **UE 承载 Owner/权威逻辑**。用户明确接受"后端、Godot、UE 多仓库并行维护"的代价 | §四 的倾向作废。UE 接入规格 §四 的 8 项本地提交能力（revision/CAS、幂等 receipt、可靠持久化、outbox、稳定排序、checkpoint/replay、崩溃恢复、epoch fencing）在 UE 端全部要自建；§八 要求每个托管 Owner 至少 20 组固定向量，C++ 与 Python 逐字节相同、禁止浮点。**先搬哪个 Owner 尚未定**，我建议从 Presence 位置承认开始，**待用户确认** |
| U9 | 动作底座暂不管面部 | 口型与表情另设通道，不在动作底座合同内，本阶段不设计 |
| U10 | 脊柱不折叠；不兼容就分开做。**不支持 UE5 以下版本，UE5 是标配引擎，UE6 会兼容 UE5** | 见下 |
| — | **拆分仓库方案搁置**。当前优先：各自做好 Godot 与 UE，之后再谈抽出公共后端统一维护 | 拆分方案中的合同目录布局、共享资产归属、D0 到 D10 暂不处理 |

### U10 的推论（我的解读，**待用户确认**）

1. **UE 端只需要一个骨架家族（5 节脊柱）**。§3.5.2 表中的 `ue.mannequin4.v1`（UE4，3 节脊柱）**不再是目标 profile**。UE 的 profile 为 UE5 Manny 与 MetaHuman；两者脊柱、颈的命名一致（`spine_01..05`、`neck_01/02`），MetaHuman 在 Manny 的基础上多出身体修正骨、扭转骨、手指脚趾，并缺少 Manny 的 9 个辅助骨。
2. **"每新增一个骨架家族要为每个引擎各登记一次"的维护面翻倍**，现在只发生在 Godot（3 节）与 UE（5 节）之间，UE 内部不再翻倍。
3. **UE4 骨架的资源（剑包、3583 包）的去向未定**：它们仍是可用资产，但不再有对应 profile。可行的是离线重定向到 UE5 Manny：弓箭手包里有 `RTG_UE4Manny_UE5Manny` 重定向器，Smart Locomotion 里有两个方向 [证实：文件名与字符串]，这类离线重定向符合设计"跨 profile 共享走离线、缓存、失败不注册"的要求。重定向后的质量**没有验证**。
4. 引擎版本只到 UE5 起步，所以前文"UE 版本差异"相关的待查项不再需要覆盖 UE4。UE6 兼容性是用户的预期，**没有任何证据**，本文不对它做设计。

## 十二、骨架与资产处置方案（用户已决定，2026-11-12）

### 12.1 核心结构：Manny 是身体，MetaHuman 是外观

| 层 | 骨架 | 责任 |
|---|---|---|
| **身体** | `ue.manny5.v1`（UE5 Mannequin，**唯一**） | 位移、碰撞、根运动、脚部 IK、marker、接触证据；AGLS 或自研 Motor 跑在这里 |
| **表现** | MetaHuman 或 Manny 网格 | 只消费身体姿态，不写任何事实。MetaHuman 每帧从 Manny **运行时重定向** |
| **契约** | 语义动作 id（引擎无关） | 与骨架解耦 |

**这改了用户 2026-11-10 的"MetaHuman 作主骨架"**：MetaHuman 不再拥有自己的动画库与身体 profile，只是一个**表现绑定**。用户已明确接受（D5）。

### 12.2 用户决定

| 编号 | 决定 | 影响 |
|---|---|---|
| D2 | **Locomotion 8 不使用** | 不再需要 MetaHuman→Manny 的反向重定向；`candidate-ue-locomotion-mm` 不进动作库 |
| D3 | **焦点角色用 MetaHuman，其余用 Manny 网格**（同意） | 近场约 30 个里，MetaHuman 只给焦点角色；具体焦点数量未定 |
| D4 | **3583 包不处理，用户之后自行整理，我不需要管** | 方案里不含 3583 |
| D5 | **接受 Manny 为身体、MetaHuman 为外观的重定位** | 本节 12.1 |

### 12.3 资产处置（定稿）

| 资产 | 骨架 | 处置 |
|---|---|---|
| 弓箭手包（500 序列） | UE5 Manny | 直接进 Manny 动作库 |
| Smart Locomotion | UE5 Manny + UE4 | UE5 部分直接用；UE4 部分离线重定向；也是新移动系统的参考部件库 |
| AGLS（283 PSD、移动系统） | UE5 Manny | 直接跑在 Manny 上，**无需补 `ik_*` 骨**（脚部 IK 在 Manny 上算） |
| 剑包（110 动画） | UE4 Mannequin | **离线批量重定向到 Manny**，借用弓箭手包里的 `RTG_UE4Manny_UE5Manny`（剑包自身没有 IK/RTG） |
| Locomotion 8 | MetaHuman | **不使用**（D2） |
| 3583 包 | UE4 Mannequin | **不处理**（D4） |

### 12.4 这一方案关闭或改变的此前待决项

| 项 | 变化 |
|---|---|
| U4（运行时重定向） | **采纳其中一种用法**：运行时重定向**只用于**"MetaHuman 跟随 Manny"这一个场景；UE4 资源走离线。是否扩大用途，另议 |
| U6（MetaHuman 是否全员使用） | 已定：焦点角色用，其余 Manny（D3） |
| U7（补 `ik_*` 还是 AGLS 适配 MetaHuman） | **消解**：不需要补骨，也不需要适配，MetaHuman 不在身体链路上 |
| U9（面部） | 不变：动作底座不管面部 |
| §3.5.2a 里 MetaHuman 的规范词表映射（25 个不匹配、`heel` 缺失等） | **不再是动作库的问题**：动作库只登记 Manny profile。MetaHuman 的骨名对应关系改由重定向器负责，不进规范词表 |
| §3.5.3 的 M1（缺 `ik_*`） | 消解 |
| §3.5.3 的 M3（Manny 动画不能直接用在 MetaHuman 上） | 变为运行时重定向的责任，质量**未验证** |

### 12.5 这一方案仍然悬着的风险（没有数据）

1. **30 个 MetaHuman 同时运行时重定向的开销**：完全没有数据，是本方案唯一的硬风险。缓解思路（来自二手资料，**未读官方原文**）：按 LOD 关闭重定向、非焦点角色直接用 Manny 网格（已由 D3 纳入）。
2. **UE4→UE5 离线重定向的质量**，尤其脊柱（3 节到 5 节是沿链按比例分配，不会增加信息）、手指、手臂。二手资料称默认设置在手指手臂上有已知问题。
3. **剑包 UE4 格式动画在 UE 5.8.4 里的加载表现**，未核实。
4. **官方有没有 Manny→MetaHuman 的重定向器资产**：没查到，不能否定其存在。
5. 运行时重定向要求场景里同时存在一个隐形的 Manny 源网格，**与"每角色一个身体写者"的关系**需要在规格里写清：隐形网格是表现层的驱动源，不是第二个身体。

## 十、未核实项

1. MetaHuman 骨骼树里 `upperarm_twist_0N_l/r` 为何各出现两次。
2. D4、D8 的研究稿结论，我只核对了 D1/D2/D7，其余为研究稿报告。
3. 研究稿中读取范围之外的文档（动作底座研究 §0 列出）：`RootMotionSampler`、`RuntimeState`、`IntentFrame` 等正文，09-14 各子 plan 正文。
4. UE 5.8.4 的前向轴、单位、固定步长、IK Retargeter 的运行时行为，**全部没有查官方文档**。
5. AGLS 蓝图：我只读了 C++ 头文件。
6. MetaHuman 面部骨架的规模与成本。
7. UE4 Mannequin 与 UE5 Manny 的 IK 骨命名差异。
8. 近场 30 角色的任何性能数据。
