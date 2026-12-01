# Smart Locomotion 结构评估 (v0, 只读)

- 来源: `F:/download/Smart Locomotion/【5.2-5.5】SmartLocomotion.7z` (只读, 未修改)
- 解压目录: `D:/Temp/ue-inventory/smart/` (解压后约 437MB, 363 个文件, 其中 357 个 .uasset/.umap)
- 字符串提取脚本: `D:/Temp/ue-scripts/extract_strings.py` (以 `python -I` 运行; 输出在 `D:/Temp/ue-scripts/out/strings/`, 不在数据目录内)
- 方法局限: .uasset 为二进制, 本评估仅依据可打印字符串 (ASCII 与 UTF-16LE, 长度>=4). 蓝图图表逻辑、数值、连接关系均未核实.
- 工程文件: `SmartLocomotion.uproject` 声明 `EngineAssociation: 5.2`, 未列出 Plugins 数组. 压缩包名为 5.2-5.5, 其兼容范围未核实.
- 未发现 README/说明文档.

## 1. 目录与资源清单

| 目录 | 文件数 | 说明 |
|---|---|---|
| Content/SmartLocomotion/Characters | 285 | UE4Mannequin / UE5Mannequin 角色、动画、骨骼、材质 |
| Content/SmartLocomotion/Audio | 33 | Cue_ 与 Wav_ |
| Content/SmartLocomotion/Blueprints | 19 | BP_/AC_/Enum_/Interface |
| Content/SmartLocomotion/Assets | 8 | 梯子、手枪、剑 |
| Content/SmartLocomotion/Geometry | 9 | 网格、水体材质 |
| Content/SmartLocomotion/Maps | 2 | Level_Demo |
| Content/__ExternalActors__/ThirdPerson | 1 | 外部 Actor |
| Config | 4 | DefaultEditor/Engine/Game/Input.ini |

前缀清单 (按文件名):
- **BP_**: BP_Character, BP_Gamemode, BP_WaterVolume, BP_Anim_Character_UE4, BP_Anim_Character_UE5, BP_Master, BP_Sword, BP_Pistol, BP_CameraShake_Idle/Jump/Run/Walk
- **ABP_**: ABP_Manny_PostProcess, ABP_Quinn_PostProcess
- **BS_**: UE5 三个 (BS_Stand, BS_Crouch, BS_Swimming) + UE4 三个 (同名)
- **CR_**: CR_Mannequin_BasicFootIK, CR_Mannequin_Body, CR_Mannequin_Procedural
- **IK_**: IK_Mannequin (UE5), IK_UE4_Mannequin (UE4)
- **RTG_**: RTG_Mannequin, RTG_UE5Manny_UE4Manny, RTG_UE4Manny_UE5Manny
- **AC_**: AC_Camera, AC_CombatStances, AC_Movement, AC_Parkour, AC_Ragdoll, AC_Swimming
- **Enum_**: Enum_CombatStance (注意: 前缀为 Enum_, 不是 E_)
- **Interface_**: Interface_SmartLocomotion
- **IA_ / IMC_ / E_ / S_ / ST_ / PSD_ / PSS_ / PS_**: 均无文件 (0 个)

## 2. 引擎模块引用 (/Script/ 字符串统计)

- 基础: /Script/Engine, /Script/CoreUObject, /Script/UnrealEd (仅编辑器), /Script/AnimationModifiers, /Script/BlueprintGraph
- 动画: /Script/AnimGraph, /Script/AnimGraphRuntime, /Script/Engine.AnimInstance, /Script/Engine.AimOffsetBlendSpace
- Control Rig: /Script/ControlRig, /Script/ControlRigDeveloper, /Script/ControlRigSpline, /Script/RigVM, /Script/RigVMDeveloper (RigUnit_TwoBoneIKSimple, RigUnit_AimBone 等)
- IK: /Script/IKRig (5 处), /Script/PBIK (4 个文件中出现 PBIK 字样)
- 相机: /Script/GameplayCameras.MatineeCameraShake
- 角色移动: /Script/Engine.Character, CharacterMovementComponent 字样 (BP_Character)
- 输入: /Script/InputCore (旧版输入, 见第 Q3)
- 无: /Script/EnhancedInput, /Script/PoseSearch, /Script/Mover, /Script/MotionWarping (字符串中未出现)

## 3. 各资产字符串证据

### BP_Character
- 变量/函数: OnMovementModeChanged, Event_NewMovementMode, Event_PrevMovementMode, Event_NewCustomMode, EMovementMode, Walking, Falling, Swimming, Stance, Aiming, Sprint, Crouch, Velocity, MaxWalkSpeed, MaxWalkSpeedCrouched, MaxSwimSpeed, BrakingDecelerationSwimming, CameraRotationLagSpeed, bCanCrouch, bCanFly, bCanWalkOffLedgesWhenCrouching, CharacterMovementComponent, AddMovementInput, AddControllerYawInput, AddControllerPitchInput
- 输入事件: InpActEvt_Aiming / Crouch / Default Stance / FreeLook / Jump / Lean Left / Lean Right / Pistol Stance / Ragdoll / Sprint / Switch Camera Mode / Sword Stance; InpAxisEvt_LookUp / MoveForward / MoveRight / Turn / Swimming Up
- 引用的 /Game/ 资源: AC_Camera, AC_CombatStances, AC_Movement, AC_Parkour, AC_Ragdoll, AC_Swimming, BP_CameraShake_Jump, BP_Pistol, BP_Sword, Enum_CombatStance, Interface_SmartLocomotion, Widget_Cursor, BS_Crouch (UE4 路径), BP_Anim_Character_UE5, SKM_Manny

### BP_Anim_Character_UE5 / BP_Anim_Character_UE4 (两者字符串结构几乎相同)
- 变量/节点: Speed, Direction, Velocity, Rotation, Turn, Turn_Axis, Aim, AimOffset_X, AimOffset_Y, Base Aim Rotation, BaseRotation_Roll, Movement, Air, Swimming, Crouch, CrouchLocomotion
- 调用/Getter: `Get_Character_Variables_` 系列: Capsule_Half_Height, Is_Aiming, Is_Climbing, Is_Ragdolling, Is_Rolling, Is_Stopped, Is_in_Free_Look, Turn_Axis; CalculateDirection; Calculate Foot Displacement; Get_Distance_Under_Foot_* (脚部射线); CallFunc_IsCrouching / IsFalling / IsSwimming / GetVelocity / TryGetPawnOwner
- 动画资源引用: AimOffsets/AO_Main, AO_UpDown, BS_Crouch, BS_Swimming, Crouch/AS_Crouch_Turn_L90/R90, Idle/AS_FallLoop, Idle/AS_Jump, Idle/AS_Stand_Turn_L90/R90
- 节点类型: AnimNode_BlendListByBool, AnimNode_SaveCachedPose / UseCachedPose / PoseSnapshot, AnimNode_Slot, AnimNode_SequencePlayer, AimOffsetBlendSpace1D, EBlendListTransitionType
- 注释片段: "CrouchLocomotion to Swimming will never be taken, please connect something to Can Enter Transition" (字符串级证据显示一处未完成的过渡, 仅为字符串)

### BS_Stand / BS_Crouch / BS_Swimming (UE5 与 UE4 各一份)
- 参数: Speed, Direction (仅此两个轴名)
- 引用的 AnimSequence: BS_Stand -> Idle/Walk/Run 系列 (AS_Idle, AS_Walk*, AS_Run*); BS_Crouch -> AS_Crouch_Idle/Walk/Walk_Left/Walk_Right/Backward; BS_Swimming -> AS_Swimming_Idle/Front/Backward

### IK_Mannequin (UE5) / IK_UE4_Mannequin (UE4) / CR_Mannequin_BasicFootIK
- 骨名 (字符串): root, pelvis, thigh_l, thigh_r, calf_l, calf_r, foot_l, foot_r, ball_l, ball_r, ik_foot_root, IK_foot_L, IK_foot_R, ik_hand_root, ik_hand_l, ik_hand_r, ik_hand_gun, IK_Hand_L_chestSpace, IK_Hand_L_weaponSpace, IK_Hand_R_chestSpace, IK_C
- 变量/函数: Trace, TraceByTraceChannel, TraceTypeQuery, Offset_L, Offset_R, Offset_L_Target, Offset_R_Target, Offset_Pelvis
- 依赖: /Script/IKRig, /Script/ControlRig (RigUnit_TwoBoneIKSimple, RigUnit_AimItem_Target 等)
- CR_Mannequin_Body, CR_Mannequin_Procedural: 仅有名称, 未做字符串分析 (未核实内容)

### RTG_ 重定向器
- RTG_UE5Manny_UE4Manny: 引用 IK_UE4_Mannequin, IK_Mannequin, RTG_UE5Manny_UE4Manny (方向: UE5 Manny -> UE4)
- RTG_UE4Manny_UE5Manny: 引用 IK_UE4_Mannequin, IK_Mannequin (方向: UE4 -> UE5)
- RTG_Mannequin: 仅引用 IK_Mannequin (方向未核实)

### BP_Gamemode
- 引用 BP_Character; 配置 GlobalDefaultGameMode=/Game/SmartLocomotion/Blueprints/BP_Gamemode.BP_Gamemode_C; GameDefaultMap=Level_Demo. 无其他函数名。

### BP_Sword / BP_Pistol / BP_Master
- BP_Master 为父类, BP_Sword 与 BP_Pistol 分别引用 SK_Sword/SK_Pistol 与 BP_Master。未见 Socket 名称字符串 (未核实)。

### BP_WaterVolume
- 引用 MI_Water (Geometry/Water)。未见体积或 Physics Volume 类的 /Script 引用 (未核实)。

### AC_ 组件
- AC_Movement: 仅名称与自身引用, 无变量串 (未核实)
- AC_Swimming: 引用 BS_Swimming 系列 (推断)
- AC_Ragdoll: 引用 Montage_Backward_Get_Up, Montage_Forward_Get_Up
- AC_Parkour: 引用 Montage_Climbing_High, Montage_Climbing_Low_Right, Montage_Roll
- AC_CombatStances: 引用 Enum_CombatStance 与 UE4 的 Montage_Aiming / Montage_Sword
- AC_Camera: 引用 BP_CameraShake_Idle/Run/Walk, Montage_Leaning_Left

## 4. 与 pose / search / motion 相关文件 (用户给出的 "59 条" 未能复现)

- 路径级匹配 (路径中含 pose / search / trajectory / motionmatch, 不区分大小写): **56 条**
- 文件名级匹配 (basename 含 pose/search/trajector/motion): 31 条, 其中 `motion` 误中 `Locomotion` (Interface_SmartLocomotion) 1 条, 另有 .uproject 与 .png 2 条非 uasset.
- 实际 `*_pose.uasset` 共 28 个:
  - Manny (UE5 骨骼): Manny_{calf,clavicle,foot,hand,lowerarm,thigh,upperarm}_{l,r}_pose (14 个)
  - Quinn: Quinn_{calf,clavicle,foot,hand,lowerarm,thigh,upperarm}_{l,r}_pose (14 个)
  - 路径位于 Characters/UE5Mannequin/Rigs/Poses/{Manny,Quinn}/ 下
- 对应 `*_anim.uasset` 共 28 个 (同名后缀 `_anim`), 与 pose 成对.
- 结论: 这 56 条路径匹配几乎全部是骨骼分段姿态资产 (每根骨骼一对 anim/pose), 而不是 Pose Search 数据库.
- 字符串中无 /Script/PoseSearch, 无 PSD_/PSS_ 资产, 无 "MotionMatch" 字样. 字符串级证据不支持 Motion Matching.

## 5. 结论

### Q1 驱动机制
- 移动层: 基于 UE 自带 CharacterMovementComponent (字符串: CharacterMovementComponent, OnMovementModeChanged, MaxWalkSpeed, MaxSwimSpeed, Walking/Falling/Swimming, AddMovementInput). 未见 Mover 插件引用.
- 动画层: 以 BlendSpace (BS_Stand / BS_Crouch / BS_Swimming, 参数 Speed + Direction) 为主, 配合 AimOffset (AO_Main / AO_UpDown) 与 Anim Sequence 状态机. 未见 Pose Search 或 Motion Matching.
- "59 条 pose/search" 的说法未能复现; 实际为 28 对 bone-level pose/anim 资产, 与运动匹配无关.

### Q2 动画蓝图变量
- 驱动 BlendSpace 的输入名字符串仅为 Speed 与 Direction (两个 BlendSpace 共享).
- ABP 内部还计算: Velocity (GetVelocity), Direction (CalculateDirection), AimOffset X/Y, Base Aim Rotation, Foot displacement / 脚下距离 (射线).
- 状态来源: 通过 `Get_Character_Variables_*` 系列 (Is_Aiming, Is_Climbing, Is_Ragdolling, Is_Rolling, Is_Stopped, Is_in_Free_Look, Turn_Axis, Capsule_Half_Height) 从角色读取, 并由 IsCrouching / IsFalling / IsSwimming 等引擎函数判断.
- 字符串中无 Gait、Overlay 字样 (计数均为 0). 步态与叠加层不是以这些名字实现的.
- 推断: Speed/Direction 在 BlendSpace 中是 ABP 内部计算后传入的值, 并非外部直接赋值 (字符串未能确认赋值路径).

### Q3 输入
- **不是 Enhanced Input**: 无 IA_/IMC_ 资产, 无 /Script/EnhancedInput.
- 使用旧版 Action/Axis Mapping (DefaultInput.ini):
  - Action: Aiming, Crouch, Default Stance, FreeLook, Jump, Lean Left, Lean Right, Pistol Stance, Ragdoll, Sprint, Switch Camera Mode, Sword Stance
  - Axis: MoveForward, MoveRight, Turn, LookUp, Swimming Up (以及 Mouse/Gamepad 变体)

### Q4 骨架与重定向
- UE5 侧: Manny (SKM_Manny, Manny_* 骨段) 与 Quinn (Quinn_* 骨段) 均有.
- UE4 侧: UE4Mannequin 目录, 骨架路径 `/Game/SmartLocomotion/Characters/UE4Mannequin/Character/Mesh/Skeleton_Mannequin`; 存在 IK_UE4_Mannequin 与 BP_Anim_Character_UE4.
- RTG_ 重定向器: 三个, 方向分别为 UE5Manny->UE4Manny (RTG_UE5Manny_UE4Manny), UE4Manny->UE5Manny (RTG_UE4Manny_UE5Manny), 以及 RTG_Mannequin (方向未核实).
- 脚部 IK: CR_Mannequin_BasicFootIK 存在, 依赖 /Script/ControlRig 与 /Script/IKRig (含 TwoBoneIK 类 RigUnit). 骨名: ik_foot_root, IK_foot_L/R, foot_l/r, ball_l/r, calf_l/r, thigh_l/r, pelvis, ik_hand_*.
- 同时在 IK 文件中出现 /Script/PBIK (物理驱动 IK 插件) 字样, 具体用途未核实.

### Q5 模块拆分 (推断, 基于名称与引用关系)
- **较独立, 可拆 (推断)**:
  - 动画资产: AS_* 序列、BS_Stand/Crouch/Swimming (依赖骨架与 Speed/Direction 两个参数)
  - AimOffset: AO_Main, AO_UpDown
  - 脚部 IK: CR_Mannequin_BasicFootIK (依赖骨名, 可移植到同骨架)
  - 相机抖动: BP_CameraShake_Idle/Jump/Run/Walk (仅依赖相机类)
  - 音效: Cue_ 与 Wav_ 系列
  - 水体: BP_WaterVolume + MI_Water (依赖水体碰撞)
  - 装备: BP_Master 及 BP_Sword / BP_Pistol (依赖 Socket 名, 未核实)
  - 梯子: SM_Ladder, M_Ladder
- **与 BP_Character 深度耦合 (推断)**:
  - BP_Character 直接引用全部 6 个 AC_ 组件、Interface、Enum、两把武器
  - ABP 通过 Get_Character_Variables 接口读取角色状态
  - AC_Movement 为中枢, 状态机依赖 Movement Mode 事件
  - Montage 类 (Parkour/Ragdoll/CombatStances) 与对应 AC_ 组件绑定
- 若用于新的移动系统: 最可能直接借用的是 BlendSpace 与动画序列、脚部 IK 的 CR 图与骨名约定; 状态机与输入事件需要重写. 本结论未经运行验证.

## 6. 未核实项
- 所有蓝图图表连接、变量默认值、数值 (如 MaxWalkSpeed 的具体值)
- Interface_SmartLocomotion 的函数名: 多数字符串被位移编码 (如 DmbttObnf 形式), 仅 "Get Character Variables" 可直接读出
- CR_Mannequin_Body / CR_Mannequin_Procedural 内容
- RTG_Mannequin 方向
- Equipable 的 Socket 名称
- AC_Movement 的变量内容
- PBIK 的实际使用位置与用途
- 5.2 以外版本的兼容性 (压缩包名 5.2-5.5 与 uproject 5.2 不一致)
- 用户给出的 "59 条 pose/search 文件名" 无法复现 (本次得到 56 条路径匹配, 28 个 *_pose.uasset)
