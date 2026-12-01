# candidate-archer-animations-pack v0 资源清单（inventory）

来源：`F:\download\Archer Animations Pack\Archer.7z`（只读）。
副本：解压到 `D:\Temp\ue-inventory\archer\`（575 MB，637 个文件，未执行任何内容；未复制到 source/ 或 staging/）。

## 压缩包信息

- 字节数：330,217,250
- SHA-256：`11e837faf69703a191eec31e3d5ce837582bcea15a31b1e4fe28eaa6acc501ff`
- 读取工具：`C:\WINDOWS\System32\tar.exe`（bsdtar 3.8.9）。`tar -tf` 列出 807 条，`tar -xf` 成功。

## 文件统计（tar -tf 列表）

- 条目 807：目录 170，文件 637。
- 扩展名：`.uasset` 636，`.umap` 1。无 `.txt` / `.md` / `.pdf` / `.png` 说明文件。
- 顶层：单一根目录 `Archer/`；二级：`Animation/`（500 个 .uasset）、`Demo/`（136 个文件）。
- 动画目录 `Animation/Sequence/` 下一级：

| 目录 | .uasset 数 | 说明（按目录名） |
|---|---|---|
| 01_Idle | 31 | 待机、战斗待机、偏移待机、瞄准偏移 |
| 02_Attack | 86 | 连击攻击 01–05、技能攻击、空中连击、终结、格挡反击等 |
| 03_Walk | 92 | 行走（前/后/侧 45/90/180 度）、战斗行走、格挡行走 |
| 04_Run | 92 | 跑步、战斗跑、快跑 |
| 05_Jump | 42 | 跳跃、战斗跳、二段跳 |
| 06_Dodge | 50 | 闪避、空中闪避、闪避转跑 |
| 07_Roll | 34 | 翻滚、战斗翻滚 |
| 08_Hit | 57 | 受击、击倒、起身、格挡受击 |
| 09_Turn | 16 | 转身、战斗转身、格挡转身、瞄准转身 |

- `Demo/Characters/` 下 133 个 .uasset（Mannequin 网格、骨架绑定、动画蓝图相关资源），`Demo/Material/` 3 个，`Demo/Maps/` 1 个 .umap（`Demo_Map.umap`）。
- In-Place / Root-Motion：**包内无此两级目录**，名称中也无该标识。两者各多少：**未核实**（需读取 uasset 内根运动属性）。

## 骨架 / 网格 / 蓝图 / 说明文件

- 网格/骨架文件名：`Demo/Characters/Mannequins/Meshes/SK_Mannequin.uasset`、`Bow.uasset`、`Bow_Skeleton.uasset`、`Arrow.uasset`，`Demo/Characters/Mannequin_UE4/Meshes/SK_Mannequin.uasset`、`SK_Mannequin_PhysicsAsset.uasset`、`SK_Mannequin_Skeleton.uasset`；Rigs 下有 `CR_Mannequin_Body`、`IK_Mannequin`、`PA_Mannequin`、`RTG_Mannequin` 等。仅文件名可见。
- 蓝图：前缀统计含 `ABP_` 2 个（具体文件名未逐一核对），无 `BP_`、`AM_`。
- 说明文件：无。

## 字符串 / 骨架绑定 / 根运动 / 引擎版本

- **未核实**：字符串提取步骤被自动权限审核拒绝（判定为未经用户直接确认的执行），尚未执行。因此以下均未核实：动画绑定的骨架路径、`bEnableRootMotion` 值、`SequenceLength`/`NumFrames`/`RateScale`、文件头 FileVersionUE4/UE5。

## 主会话核验（2026-11-10）

骨架：抽查 AS_Idle/Combo_Attack_01_01/Run_F_0_Loop/Jump_Loop_0/Hit_B 共 5 个序列，均引用 /Game/Archer/Demo/Characters/Mannequins/Meshes/SK_Mannequin（UE5 Manny；骨名 root、pelvis、spine_01–05、ik_foot_*、ik_hand_*、*_twist_*、*_metacarpal_*、Weapon_Bow_R、Bow_String）。文件头 LegacyFileVersion=-8、FileVersionUE4=522、FileVersionUE5=1004，含 ++UE5+Release-5.0 标记，为 UE5 保存，小版本未核实。包内另含 UE4 Mannequin 骨架、IK_Mannequin、IK_UE4_Mannequin、RTG_UE4Manny_UE5Manny 重定向器、CR_Mannequin_* Control Rig、ABP_Manny/Quinn_PostProcess、Bow_Skeleton（弓骨架）。目录没有 In-Place/Root-Motion 区分，根运动未核实。
