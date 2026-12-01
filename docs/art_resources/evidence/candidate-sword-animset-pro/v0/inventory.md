# candidate-sword-animset-pro v0 资源清单（inventory）

来源：`F:\download\One Handed Sword Animset Pro\SwordAnimsetPro.7z`（只读）。
副本：解压到 `D:\Temp\ue-inventory\sword\`（346 MB，由 bsdtar 解出，165 个文件，未执行任何内容；未复制到 source/ 或 staging/）。

## 压缩包信息

- 字节数：351,817,611
- SHA-256：`e302c7839252101d1b3192458cf46b48aeff2e22c775f38eabe5ef578e5dbd37`
- 读取工具：`C:\WINDOWS\System32\tar.exe`（bsdtar 3.8.9, libarchive 3.8.9）可读 .7z（已核实：`tar -tf` 列出 182 条，`tar -xf` 成功）。

## 文件统计（tar -tf 列表）

- 条目 182：目录 17，文件 165。
- 文件扩展名：`.uasset` 157，`.png` 6，`.mp4` 1，`.umap` 1。无 `.txt` / `.md` / `.pdf` 说明文件。
- 顶层：单一根目录 `SwordAnimsetPro/`。
- 二级目录：`Animations/` 110 个文件，`Demo/` 53 个，`Maps/` 2 个。
- 三级目录：`Animations/Root-Motion` 81，`Animations/In-Place` 29，`Demo/Character` 20，`Demo/AnimMontage` 13，`Demo/FX` 13，`Demo/Preview` 7。

## 动画分类（按文件名关键词，粗分）

| 类别 | In-Place (29) | Root-Motion (81) |
|---|---|---|
| Attack/Combo | 2 | 26 |
| Locomotion（Walk/Run/Sprint/Turn/Crouch） | 2 | 31 |
| Jump/Land | 5 | 8 |
| GetHit | 7 | 8 |
| Block | 4 | 1 |
| Dodge | 0 | 4 |
| Idle | 4 | 0 |
| Death | 0 | 1 |
| Draw/Sheathe/Equip | 1 | 1 |
| Buff/Getup/Other | 4 | 1 |
| 合计 | 29 | 81 |

- In-Place 目录 29 个，Root-Motion 目录 81 个（目录名即为分类依据，目录名由包作者提供）。
- `Demo/AnimMontage` 13 个 .uasset，名称含 Attack_Combo_01/02/03、Jump、Hit_Drop 等（Montage 类）。

## 骨架 / 网格 / 蓝图 / 说明文件

- 网格/骨架文件名：`Demo/Character/Mesh/SK_Mannequin.uasset`、`SK_Mannequin_PhysicsAsset.uasset`、`SK_Mannequin_Skeleton.uasset`，另有武器 `Weapon_Sword.uasset`、`Weapon_Sword_Skeleton.uasset`。仅文件名可见。
- 蓝图（BP_/ABP_/AM_）：列表中无。
- 说明文件：无 `.txt`/`.md`/`.pdf`。`Demo/Preview/` 含 6 张 .png 与 1 个 `SwordAnimsetPro.mp4`（演示素材，未读取内容）。

## 字符串 / 骨架绑定 / 根运动 / 引擎版本

- **未核实**：字符串提取步骤被自动权限审核拒绝（判定为未经用户直接确认的执行），尚未执行。因此以下均未核实：动画绑定的骨架路径、`bEnableRootMotion` 值、`SequenceLength`/`NumFrames`/`RateScale`、文件头 FileVersionUE4/UE5。
- 目录名 `Root-Motion` / `In-Place` 是包作者的命名，是否与 uasset 内属性一致：未核实。

## 主会话核验（2026-11-10）

骨架：抽查 Root-Motion/Attack_Combo_01_01_Anim、In-Place/Idle_Anim、Demo/AnimMontage/Attack_Combo_01_Anim，均引用包内 /Game/SwordAnimsetPro/Demo/Character/Mesh/SK_Mannequin_Skeleton（UE4 Mannequin 骨架，骨架资产在本包内）；另含 Weapon_Sword_Skeleton。文件头 LegacyFileVersion=-7、FileVersionUE4=513、无 UE5 版本字段，为 UE4 时代保存；对 UE5.8.4 的兼容性未核实。bEnableRootMotion 字符串在 In-Place 与 Root-Motion 文件中都出现，不能据此判断根运动；属性值仍未核实，仅有目录名线索。Demo/AnimMontage 13 个 Montage；无 ABP_/BP_。
