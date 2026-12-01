# candidate-ue-3583-animations v0 资源清单（inventory，仅列表）

来源：`F:\download\UE4UE5 3583个人物常用动画动作动捕角色素材集合\UE4_3583Animations Pack.rar`（只读，未解压，未复制到 source/）。
检查方式：Python `hashlib` 分块计算 SHA-256；`UnRAR.exe vb` / `UnRAR.exe v` 列出条目；文件名归类为基于文件名关键词的粗分，不代表动画内容。
结论只写列表直接支持的内容；无法确认的写"未核实"。

## 压缩包信息

- 字节数：1,226,223,637（约 1.14 GiB）
- SHA-256：`ded062999ef081c24903254b7b65e2086b50157a543839a39919bd7447bc182a`
- 格式：RAR（UnRAR.exe 可列出）；版本号未核实
- 解包后总字节数（UnRAR 汇总行）：1,884,910,710
- 条目：3629 行，其中带扩展名的文件 3608 个（.uasset 3601、.ini 5、.umap 1、.uproject 1），其余 21 行为目录条目（由列表推断）
- 本次未解压（任务约定只列清单），D:/Temp/ue-inventory/ 下未创建本包目录，占用 0

## 同目录附件：中文目录表.xls

- 字节数：245,760
- SHA-256：`39a5077443a723583e09d441f2c68b2baaa2c4f924429c09e759a4e7c538978c`
- 读取结果：无工具读取 xls（环境中未安装 xlrd / openpyxl，未安装任何包）。中文目录内容未核实。

## 顶层结构（列表）

```
Config\            DefaultEditor.ini, DefaultEditorPerProjectUserSettings.ini, DefaultEngine.ini, DefaultGame.ini, DefaultInput.ini
UE4_3583.uproject
Content\3583AnimationsPack\
  Map\             AnimationPack.umap
  Character\       Mesh (3 个 .uasset), Materials (6), Textures (8)
  Animations\      见下表
```

## 文件统计（.uasset 按所在目录）

| 目录（Content\3583AnimationsPack\Animations\ 下） | .uasset 数 |
|---|---|
| MocapCMU-InPlace | 2548 |
| NPC | 464 |
| Sword | 164 |
| ExtremeCombat | 126 |
| Bow | 98 |
| ExtremeLocomotion | 79 |
| Unarmed | 69 |
| CoverEyes | 15 |
| GetHit | 7 |
| Death | 6 |
| Jump | 6 |
| GetUp | 1 |
| （Character\Mesh 3 / Character\Materials 6 / Character\Textures 8 / Map 1，非动画目录） | 18 |
| **合计 .uasset** | **3601** |

扩展名计数：`.uasset` 3601，`.ini` 5，`.umap` 1，`.uproject` 1。无 `.txt` / `.md` / `.pdf` / `.doc*` / `.xls*` 文件。

## 动画分类（基于文件名关键词，首匹配归类，仅作粗分）

| 类别 | 数量 | 说明 |
|---|---|---|
| Death（死亡） | 7 | 名称含 death / deah / ko / die |
| GetHit（受击） | 3 | 名称含 gethit / hit / gh |
| Jump/Land（跳跃·落地） | 13 | 名称含 jump / ju / land / fall |
| Dodge（闪避） | 12 | 名称含 dodge |
| Block（格挡） | 39 | 名称含 block / bl / csbl / blst |
| Attack（攻击·连击） | 5 | 名称含 attack / combat / combo / slash / heavy / csat |
| Draw/Sheathe/Equip（拔收武器） | 11 | 名称含 draw / sheath / equip / eq / uneq |
| Aim/Shoot/Bow（瞄准·射击·弓） | 87 | 名称含 aim / shoot / bow |
| Locomotion（移动·转身） | 25 | 名称含 walk / run / sprint / locomotion / jog / strafe / turn / fwd / bwd / cr |
| Idle（待机） | 31 | 名称含 idle / idl |
| 未归类 | 3368 | 大量为数字编号（如 `013_36`）或缩写名（如 `TA_N_COM_01`），无法从名称判断 |
| **合计** | **3601** | |

注：缩写（CS、CSBL、CSAT、TA、SC 等）的含义未核实。大部分文件（约 94%）无法由名称判断动作类型。列表中未出现名称含 Montage 的文件（名称层面）。

## 骨架 / 网格 / 蓝图 证据（仅文件名）

- 文件名含骨架/网格关键字：`Content\3583AnimationsPack\Character\Mesh\SK_Mannequin.uasset`、`SK_Mannequin_PhysicsAsset.uasset`、`UE4_Mannequin_Skeleton.uasset`。
- 这些仅说明压缩包内存在名为 Mannequin 骨架/网格的文件名；**文件内容、动画实际绑定的骨架未核实**（未提取二进制字符串）。
- 蓝图：列表中未发现 `BP_` / `ABP_` / `AM_` 前缀的 .uasset。
- 无 `.txt` / `.md` / `.pdf` 说明文件。

## 字符串证据（未提取）

- 本次只列清单，未解压，未提取 .uasset 内 `/Game/`、`Skeleton`、`RootMotion`、`SequenceLength`、`NumFrames`、`RateScale`、`/Engine/` 等字符串。绑定骨架、根运动、引擎版本：**未核实**。
- 目录名 `MocapCMU-InPlace`（2548 个文件，占 71%）含 "InPlace" 字样，可能表示原地动画；是否无根运动、是否启用 bEnableRootMotion：**未核实**。
- `UE4_3583.uproject` 文件名含 UE4；其 `EngineAssociation` 未读取，引擎版本：**未核实**（不以文件名下结论）。

## 事实性结论（仅列表直接支持）

- 包内含动画文件 3601 个（.uasset），以 Mocap / NPC / Sword / Bow / 近战连招等为主要目录。
- 包内含名为 SK_Mannequin / UE4_Mannequin_Skeleton 的文件，因此"没有骨架/没有网格"的结论**不成立**（文件名层面）；内容有效性未核实。
- 包内无蓝图（BP_/ABP_/AM_）文件名，无文本说明文件。
- 未核实：压缩包版本、许可证、来源、中文目录表内容、动画与骨架绑定关系、根运动、引擎版本。

## 完整 .uasset 清单

见同目录 `uasset_list.txt`（UTF-8，3601 行，路径相对压缩包内根目录）。

## 主会话核验（2026-11-10）

骨架：抽查 ExtremeLocomotion/Anim_Dash_Run、Anim_Idle1、MocapCMU-InPlace/001_01，均引用包内 /Game/3583AnimationsPack/Character/Mesh/UE4_Mannequin_Skeleton（UE4 Mannequin 骨架，在本包内）。文件头 LegacyFileVersion=-7、FileVersionUE4=516、无 UE5 版本字段，为 UE4 时代保存；对 UE5.8.4 的兼容性未核实。部分动画的源 FBX 路径指向 NinjaCombatAnimset/Locomotion，说明包内混有其他动画包的重导出，来源与授权需另查。根运动仍未核实（仅 MocapCMU-InPlace 目录名线索）。已解出 4 个代表文件到 D:/Temp/ue-inventory/anim3583/（约 452KB），未解压整包。
