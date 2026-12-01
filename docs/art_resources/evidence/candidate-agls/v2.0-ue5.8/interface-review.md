# AGLS v2（UE 5.8 构建）接口评估

- 日期：2026-11-10
- 对象：`candidate-agls/v2.0-ue5.8`（`F:\download\AGLS\5.8 AGLS v2.rar`）
- 方法：只读阅读从该压缩包解出的 `Plugins/*/Source`、`.uplugin`、`AGLS.uproject`、`Config/*.ini`（343 个文件，约 3.4MB，解到 `D:/Temp/ue-inventory/agls-src/`，可丢弃暂存）。
- **限制**：只读了 C++ 头文件与少量实现，**没有读蓝图（`Content/`）**，没有编译，没有运行。角色类的大部分逻辑在蓝图里，下面所有"能/不能"都是对接口的静态判断，不是运行证据。
- 路径简写：`HF` = `Plugins/HelpfulFunctions/Source/HelpfulFunctions/Public/`，`GAS` = `Plugins/IWALS_AbilitySystem/Source/IWALS_AbilitySystem/Public/`，`CC` = `Plugins/CombatCore/Source/`。

## 一、总体形态

| 项 | 事实 | 证据 |
|---|---|---|
| 位移核心 | `UAGLS_CharacterMovementComponent` 继承 UE 自带 `UCharacterMovementComponent`，重写 `GetMaxSpeed`、`CalcVelocity`、`PhysCustom` | `HF/AGLS_CharacterMovementComponent.h:13,20-23` |
| 移动参数管理 | `UMovementParamsControlComponent`（Actor 组件），管理步态、姿态、旋转模式与移动预设 | `HF/MovementParamsControlComponent.h:28` |
| 动作库 | Pose Search（Motion Matching）；数据资产 `UPoseSearchAllMovementCollector` 自述 "highly EXPERIMENTAL" | `HF/PoseSearchAllMovementCollector.h:14` |
| 工程引擎 | `EngineAssociation 5.8`，小版本未核实 | `AGLS.uproject` |
| 启用的引擎插件 | PoseSearch、AnimationWarping、MotionWarping、AnimationLocomotionLibrary、Chooser、GameplayAbilities、StateTree、GameplayStateTree、SmartObjects、ContextualAnimation、GameplayInteractions、**Mover**、ChaosVehiclesPlugin、RigLogic、HairStrands；`TrajectoryGenerator`、`UdpMessaging` 关闭 | `AGLS.uproject` |
| 版权 | 头文件标注 "Copyright Jakub W, All Rights Reserved"、"AGLS v1.9 \| JakubW 2026" | `HF/ALS_HumanAI_InterfaceCpp.h:1`、`HF/MovementParamsControlComponent.h:1` |

插件依赖（按 `*.Build.cs` 中出现的模块名）：

- `HelpfulFunctions`（移动、AI 基类、状态枚举所在）：依赖 CombatCore、BlendStack、PoseSearch、StateTreeModule、GameplayStateTreeModule、AIModule、NavigationSystem。**不依赖 GameplayAbilities。**
- `IWALS_AbilitySystem`：依赖 HelpfulFunctions 与 GameplayAbilities，即 GAS 层在移动层之上。
- 推论：移动核心与 AI 基类不需要 GAS 即可编译使用。这是对 Build.cs 的静态推论，未编译验证。

## 二、对五个问题的回答

### Q1 能否由外部给出"身体意图"

**初步结论：接口上可行，但驱动方式是"AI 控制器加接口"，不是直接喂一个速度向量。**

| 能力 | 接口 | 证据 |
|---|---|---|
| 设置步态 | `BPI_AI_Set_Gait`、`BPI_AI_Set_DesiredGait` | `HF/AGLS_AI_CharacterInterface.h:138,141` |
| 设置姿态 | `BPI_AI_CrouchOrUncrouch(CALS_Stance)` | 同上 `:173` |
| 设置旋转模式 | `BPI_AI_Set_RotationMode` | 同上 `:135` |
| 设置移动状态与动作 | `BPI_AI_Set_MovementState`、`BPI_AI_Set_MovementAction` | 同上 `:127,131` |
| 按名切换移动参数 | `BPI_AI_Set_MovementSettingsByName` | 同上 `:162` |
| 锁定/解锁朝向更新 | `BPI_AI_Set_LockRotationUpdate` | 同上 `:190` |
| 沿路径移动 | `BPI_AI_Set_PathFollowActor` / `GetPathFollowActor` | 同上 `:221,225` |
| 读取状态 | `BPI_AI_Get_CurrentStates`（含 PawnMovementMode、移动状态、步态、姿态、OverlayState）、`BPI_AI_Get_EssentialValues`（含速度、加速度、MovementInput、IsMoving、Speed、AimingRotation） | 同上 `:40-50,82-91` |
| 移动方向来源 | `GetMovementInput()` 的注释写明：返回 AI 控制器的期望移动方向（若有效），否则是玩家的输入方向 | `HF/MovementParamsControlComponent.h:190-192` |
| 自动走向目标 | `IsStartedMovementOnTargetC`："用于交互的自动移动模式" | `GAS/GAS_MainCharacterCpp.h:82-86` |

- 这些接口是 `BlueprintNativeEvent`，具体实现在角色类（蓝图或 C++ 子类）里。**接口存在不等于已实现**，需要看角色蓝图。
- 本类接口注释说明它设计给"最初由 AI 控制器控制的角色"（`:12-15`）。
- `ALS_HumanAI_InterfaceCpp` 自述在 v2.0 中"heavily deprecated"，只有部分函数仍有效（`HF/ALS_HumanAI_InterfaceCpp.h:17`）。

### Q2 本地事实权威（生命、伤害、弹药）

**结论：存在，需要旁路。**

| 位置 | 事实 | 证据 |
|---|---|---|
| GAS 属性集 | `Health`、`Armor`、`AttackMultiply`、`Experience`，均带网络复制 | `GAS/IWALS_BaseAttributeSet.h:30-55` |
| AI 角色基类 | `CurrentHealthPoints = 1000`；`CheckHealthPerFrame`（每帧检查生命）；`ApplyDamageValue(DamageCauser, HitInfo, DamageValue, ...)` | `HF/AGLS_HumanAI_CharacterBase.h:118,262,418` |
| 伤害配置 | `MaxHealth = 100`；`DamageEquation`（伤害公式名） | `HF/ALS_DamageConfigData.h:49,84` |
| 受击传递 | `BPI_AI_Set_StruckCharacter(From, To, Damage, HitInfo)` | `HF/AGLS_AI_CharacterInterface.h:169` |
| 仅特效 | `BPI_AI_TryOnlyRunDamageFX`："只触发特效，不扣真实生命值" | 同上 `:302-308` |

- 生命与伤害逻辑在 `HelpfulFunctions` 里，而不只在 GAS 层，所以"不装 GAS"不能避开它。
- `ApplyDamageValue`、`CheckHealthPerFrame` 是 `BlueprintNativeEvent`，**子类可以覆盖**；`TryOnlyRunDamageFX` 说明作者设计了"只播特效、不改生命"的路径。这是旁路的现成入口，但没运行验证。
- 近战伤害由谁调用（`AGLS_AIsMeleeFightCore`、`CombatCore`）未读，未核实。

### Q3 骨架假设（对 MetaHuman 主骨架的影响）

源码里出现的骨名字面量：

| 骨名 | 位置 | 备注 |
|---|---|---|
| `ik_foot_l`、`ik_foot_r`、`root` | `HF/Private/AGLS_AI_AnimInstanceBase.cpp:502-503`、`AGLS_AI_AnimInstanceSimpleCore.cpp:222-238` | 动画实例里的脚部 IK |
| `foot_l`、`foot_r`、`root` | `CC/CombatCoreEditor/Public/FootContactAnimModifier.h:17-23` | 编辑器工具的默认值，成员可编辑 |
| `hand_l`、`hand_r`、`calf_l`、`calf_r` | `ClimbingNavigation/Private/AISense_BetterSight.cpp:169-179` | AI 视觉检测点 |
| `head` | `HF/AGLS_Human_ControllerCoreAI.h:186` | 默认值 |
| `ik_hand_gun` | `CC/CombatCore/Public/CombatAnimSetup.h:63` | 攻击肢体默认值 |
| 插槽 `Head`、`Muzzle`、`Socket01` | `HF/AGLS_HumanAI_CharacterBase.h:451-452`、`AGLS_GunsFunctionalityHelper.h:71` | |

- 命名全部是 UE Mannequin 风格。**`ik_foot_*`、`ik_hand_*` 是 Manny 的辅助 IK 骨**。此前我核对 MetaHuman 的 `MM_Idle` 动画文件，里面没有出现这几个 IK 骨名。
- 所以 AGLS 移植到 MetaHuman 骨架，**至少脚部 IK 要核对**。MetaHuman 骨架本体是否带 `ik_foot_*` 还没有核实，需要看骨架资产本身。
- `PoseSearch` 数据库（283 个）是按骨架与 Schema 构建的，换骨架多半要重建，这是推断，未验证。

### Q4 对外暴露的移动状态（对应我们的 `motion_state`）

来自 `HF/ALS_StructuresAndEnumsCpp.h`：

| 枚举 | 取值（读到的） | 行 |
|---|---|---|
| `CALS_Gait` | Walking、Running、Sprinting | 168-172 |
| `CALS_MovementState` | Grounded、InAir、Mantling、Ragdoll（可能还有 None，未全读） | 176-182 |
| `CALS_RotationMode` | VelocityDirection、LookingDirection、Aiming | 209-213 |
| `CALS_Stance` | Standing、Crouching | 227-230 |
| `CALS_MovementAction` | 含 Rolling 等，未全读 | 234-239 |
| `CALS_GroundedMoveMode`、`CALS_OverlayState`、`AGLS_MovementDirectionState` | 取值未读 | 217、188、156 |

- 与我们 Godot 端 `motion_state` 字段（`position`、`velocity_world`、`facing_yaw`、`move_local_actual`、`gait_actual`、`grounded`、`support_ref`、`support_loss`、`collision_count`、`collision_normals`、`body_revision`、`physics_tick`）对比：步态、着地、速度、朝向可以直接对应；**`body_revision`、`physics_tick`、`support_ref`、碰撞法线需要适配层补**，AGLS 没有同名概念。
- `LocomotionMode` 以 int/byte/名称三种形式传出，因为它的枚举是蓝图资产，C++ 看不到（`HF/AGLS_AI_CharacterInterface.h:200-210`）。说明**部分状态定义在蓝图里**。

### Q5 依赖与形态

- 引擎依赖是 UE 自带的较新系统（Pose Search、StateTree、SmartObjects、Mover 等），其中 PoseSearch 的部分功能在注释里被标为实验性。
- `bApplyRootMotionForCustomMove` 的注释写着 "(NOT FINISHED)"，即自定义移动模式下同时播放根运动动画的功能未完成（`HF/AGLS_CharacterMovementComponent.h:30-32`）。这和我们的根运动策略直接相关。
- 授权文本：头部版权声明为 "All Rights Reserved"。此前读到的授权摘要（仅允许分发打包成品、禁止分发原始资产与代码、需署名）来自说明文档，不在源码里。用户称已购买，凭证与条款原文待补。

## 三、AI 决策层耦合

| 事实 | 证据 |
|---|---|
| AI 控制器基于 StateTree（引入 `StateTreeAIComponent` 等头文件，有 `ST_SetParameterAsObject`） | `HF/AGLS_Human_ControllerCoreAI.h:13-17,110` |
| 视觉感知用 `UAIPerceptionComponent` | `HF/ALS_HumanAI_ControllerCpp.h:50` |
| 注释说明默认 PathFollowing 不考虑动态障碍，AGLS 自己做了处理 | `HF/AGLS_Human_ControllerCoreAI.h:152` |
| 另有近战 AI 核心、僵尸控制器、"Warden" 全局 AI | 文件名：`AGLS_AIsMeleeFightCore.h`、`AGLS_Zombie_ControllerAI.h`、`AGLS_GlobalHumanAI_WardenCore.h` |

**含义**：AGLS 自带"感知、StateTree 决策、近战"的完整 AI。我们的角色智能体必须是唯一决策源，所以这一层要整体不用，改为我们自己的控制器通过接口驱动身体。这不是接口缺失，而是**要主动关掉的部分**。

## 四、未核实项

1. 全部蓝图逻辑（角色类、动画蓝图、移动预设数据、枚举资产）。
2. 外部意图是否能在**不触发**自带 AI 与 StateTree 的情况下驱动角色，需要实际运行。
3. 近战伤害结算的调用链。
4. MetaHuman 骨架本体是否带 `ik_foot_*`。
5. 5.8.4 小版本下能否编译与加载。
6. 30 个角色同时运行的性能。
7. 授权条款对团队协作共享源码的影响。
