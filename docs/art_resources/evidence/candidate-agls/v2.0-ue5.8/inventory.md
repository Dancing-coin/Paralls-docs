# Adventure Game Locomotion System / AGLS v2 清单（candidate-agls）

登记日期：2026-11-10。本清单只列出压缩包信息。**未解压大包、未导入、未复制到 source/ 或 staging/。**
仅解压了两个小文件到 `D:/Temp/ue-inventory/`（不在本目录内）：`AGLS-5.8-small/.../AGLS.uproject`（1851 字节）和 `AGLS-5.7-small/.../UE57_MIGRATION.md`（5907 字节）。

## 工具检查

| 工具 | 结果 |
|---|---|
| `C:/Program Files/WinRAR/UnRAR.exe` | 可用，用于 `v`（列清单）与 `x`（仅解压上述两个小文件） |
| `C:/Program Files/WinRAR/Rar.exe` | 存在，本次未用 |
| Python 标准库 `zipfile` | 用于列出 demo zip 清单，未解压 |

所有 RAR 清单均由 UnRAR 5.01 生成，包内中文路径在控制台编码下显示为乱码，清单中的中文目录名以"[中文]"代替，不影响扩展名和资源前缀统计。

## 一、构建清单（全部为 RAR 或 ZIP，合计约 17GB + 5GB）

| # | 文件（相对 `F:/download/...`） | 字节数 | 声称的 UE 版本 | 产品版本（包内/文件名） | 包内文件数 | 解压后体积（字节） | 形态 |
|---|---|---|---|---|---|---|---|
| 1 | `AGLS/5.8 AGLS v2.rar` | 2527217809 | 5.8（目录 `UE5.8`，uproject `EngineAssociation: 5.8`） | AGLS v2.0.0 | 10560 | 6420967471 | 完整 UE 项目（含 `AGLS.uproject`、Content、Plugins、Source） |
| 2 | `AGLS/5.7 AGLS v2.rar` | 2738228628 | 5.7（目录 `AGLS_UE5.7`） | AGLS v2（与 #1 同源，见下文迁移说明） | 8985 | 9178765965 | 完整 UE 项目（含 Binaries/Intermediate/Saved） |
| 3 | `Adventure Game Locomotion System/【5.4 - 向上兼容】AdventureGameLocomotionSystem AGLS V1.1.rar` | 2191639134 | 5.4 | AGLS v1.1（包内 INFO.pdf 描述为 V1.0.2） | 7305 | 5285158809 | 完整 UE 项目 |
| 4 | `…/【5.5-向上兼容】Adventure Game Locomotion System v1.5.0.rar` | 2132861476 | 5.5 | v1.5.0 | 6613 | 5281552548 | 完整 UE 项目 |
| 5 | `…/【5.6-向上兼容】Adventure Game Locomotion System v1.4.2.rar` | 2145749546 | 5.6 | v1.4.2 | 7104 | 5256105689 | 完整 UE 项目（含 Binaries） |
| 6 | `…/【UE5.6以上通用】Adventure Game Locomotion System v1.6.rar` | 2075114825 | 5.6 及以上（通用） | v1.6 | 7251 | 5114981451 | 完整 UE 项目 |
| 7 | `…/V1.6.1/【5.6】Adventure Game Locomotion System v1.6.1.rar` | 2208423497 | 5.6 | v1.6.1 | 7123 | 5443808629 | 完整 UE 项目（含 Binaries） |
| 8 | `…/V1.6.1/【5.7】Adventure Game Locomotion System v1.6.1.rar` | 2235347013 | 5.7 | v1.6.1 | 7899 | 5722701828 | 完整 UE 项目（含 Binaries/Intermediate） |
| 9 | `…/V1.7/【5.6】Adventure Game Locomotion System v1.7.0.rar` | 2190413594 | 5.6 | v1.7.0 | 8121 | 5637315444 | 完整 UE 项目（含 Binaries） |
| 10 | `…/V1.7/【5.7】Adventure Game Locomotion System v1.7.0.rar` | 2202596030 | 5.7 | v1.7.0 | 8111 | 5840610396 | 完整 UE 项目（含 Binaries） |
| 11 | `…/教程demo/AdventureGameLocomotionSystem V1.5.0 DEMO.zip` | 659784727 | 未核实（zip 内无 .uproject，无版本号） | V1.5.0 DEMO | 34 | 805318664 | **打包后的 Windows 成品**（`AGLS.exe`、`Windows/AGLS/Binaries/Win64/AGLS-Win64-Shipping.exe`、`Content/Paks/AGLS-Windows.pak`、Engine 运行库 DLL），无 Source，无 .uplugin |

`F:/download/AGLS/` 与 `F:/download/Adventure Game Locomotion System/` 中的 .rar 为同一产品的不同引擎版本构建；`V1.6.1/`、`V1.7/` 子目录中的 .rar 亦归入同一 asset_id。

## 二、各构建的资源前缀统计（按文件名前缀，未打开资产核实类型）

| 构建 | SK_ | SKM_ | ABP_ | AM_ | IK_ | CR_ | PSD_ | PSS_ | MM_ | ALS_ | .uplugin | Source 下 .h/.cpp/.cs |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 5.8 AGLS v2 | 65 | 15 | 4 | 15 | 4 | 4 | 283 | 6 | 1653 | 646 | ≥7 | 329 |
| 5.7 AGLS v2 | 65 | 15 | 4 | 15 | 4 | 4 | 283 | 6 | 1653 | 618 | ≥7 | 335 |
| 5.4 V1.1 | 66 | 8 | 4 | 5 | 4 | 2 | 92 | 0 | 878 | 701 | ≥5 | 148 |
| 5.5 v1.5.0 | 74 | 15 | 4 | 15 | 4 | 2 | 130 | 6 | 1323 | 572 | ≥6 | 227 |
| 5.6 v1.4.2 | 74 | 11 | 4 | 15 | 4 | 2 | 123 | 6 | 1294 | 540 | ≥6 | 223 |
| 通用 v1.6 | 74 | 15 | 4 | 15 | 4 | 2 | 130 | 6 | 1343 | 588 | ≥6 | 241 |
| V1.6.1 · 5.6 | 46 | 15 | 4 | 15 | 4 | 2 | 130 | 6 | 1343 | 547 | ≥6 | 241 |
| V1.6.1 · 5.7 | 46 | 15 | 4 | 15 | 4 | 2 | 130 | 6 | 1343 | 589 | ≥6 | 241 |
| V1.7.0 · 5.6 | 57 | 15 | 3 | 15 | 4 | 2 | 147 | 6 | 1485 | 580 | ≥6 | 241 |
| V1.7.0 · 5.7 | 57 | 15 | 3 | 15 | 4 | 2 | 147 | 6 | 1485 | 580 | ≥6 | 241 |

注意：
- `MM_` 前缀在实际文件中多为 Finisher/战斗蒙太奇（如 `MM_Finisher_Axe_Back_01_Att.uasset`），**不能据此判定为 Motion Matching**。
- `PSD_`/`PSS_` 是 Pose Search 数据库/模式的命名惯例（如 `PSD_Cover_Crouch_Idles_L`、`PSS_Zombie_Default`），可作为 Motion Matching 的文件名证据；实际资产类型未核实。
- 动画序列（Animation Sequence）数量未能可靠统计：文件名无统一前缀，仅粗略统计含 Anim/Idle/Walk/Attack 等词的 .uasset 约 1077（5.8），**未核实**。
- 5.8 包中 `.uasset` 合计 7744 个；各构建分类均按路径关键字，不代表资产类型。
- `.uplugin` 数量只记录到"≥"，因为清单只展示了前若干条。

## 三、各构建的关键结构（来自清单）

- **插件（项目内 Plugins/）**：ClimbingNavigation、CombatCore、GraphDebbuger、HelpfulFunctions、IWALS_AbilitySystem、JakubAnimNodes、JakubCableComponent 等（5.8 构建中出现的 Plugins 目录还包含 MetaHuman、PCG、Mutable 等 Epic 或其他来源的插件，**来源未核实**）。
- **Mannequin 骨架**：包内存在 `UE5_Mannequins`（约 71–90 个条目）与 `UE4_Mannequin`（约 20–21 个条目）目录，并有 `IK_UE5_Mannequin_Retarget`、`CR_Mannequin_Body`、`ABP_Manny_PostProcess`、`ABP_Quinn_PostProcess` 等。**是否依赖 UE 自带 Mannequin 还是包内自带，未核实。**
- **C++ 源码**：各构建都有 `Source/`（大多在插件下），5.8 构建 329 个 .h/.cpp/.cs。
- **二进制**：5.7/5.6 构建含 Binaries 与 Intermediate（插件 .dll 等）；5.8 构建含部分插件 .dll（约 10 条记录）。引擎版本与二进制一致性：**未核实**。
- **Pose Search 资源**：`PSD_Cover_*`、`PSS_Zombie_*`、`PSD_Zombie_*` 等，说明包内含 Cover 与 Zombie 的 Motion Matching 数据库。

## 四、5.8 构建（主用版本）的 uproject 信息

来自已解压的 `AGLS.uproject`：
- `EngineAssociation`: `"5.8"`（未给出小版本号，与我方 UE 5.8.4 的匹配：**未核实**）
- 已启用插件包括 AnimationWarping、PoseSearch、AnimationLocomotionLibrary、MotionWarping、Chooser、GameplayAbilities、Mover、ContextualAnimation、StateTree、SmartObjects、GameplayInteractions、CurveExpression 等；`TrajectoryGenerator` 为 `Enabled: false`。
- `TargetPlatforms`: Windows、Linux、LinuxArm64。

## 五、5.7 构建的迁移说明（来自已解压的 `UE57_MIGRATION.md`）

- 该文档说明 5.7 包是从 5.8 项目复制后适配的：插件二进制原先来自 5.8，36 个 5.8 资源被替换为"旁边原生 5.7 项目"中的对应资源；其中包括 `ALS_Base_CharacterBP`、`BP_TraversalActionsComponent`、`ALS_Character_BPI`、`AGLS_Zombie_AnimBP`、若干 `PSD_Zombie_SlowSprint_*`、3 张地图等。
- 文档称已用 UE 5.7.4 编译 7 个自带插件并做无界面加载验证（退出码 0，42 个警告），但**未做 PIE 与打包验证**。
- 文档中含有个人电脑路径（如 `F:\UEXiongmao\...`、`C:\Users\admin\Desktop\...`）与两个 Marketplace 插件的停用记录（`AscentCombatFramework.uplugin`、`NinjaInteraction.uplugin` 被改名为 `.disabled-for-agls57`）。这些是原作者的本地记录，**不代表我方环境**；Marketplace 插件的授权未核实。
- 结论：5.7 构建不是 5.8 构建的无损移植件，应以 5.8 为准做我方验证。

## 六、AGLS V1.0.2 说明书（来自教程demo/Document/AdventureGameLocomotionSystem v1 INFO.pdf）

该 PDF 标题为"UE 5.4 - AdventureGameLocomotionSystem V1.0.2（EXPERIMENTAL）（Project Files）[No Replication, only Windows]"。要点：
- 功能：基于 IWALS v3.4 改造，引入 Motion Matching（部分借鉴 Epic GASP）、Predictable Jumps（按计算出的落点选择跳跃动画）、Enhanced Input、Foot Placement 足部 IK（攀爬改用 Control Rig）、ALS 风格三档步态与 Overlay（异步类加载）、基于 GAPS 的 Traversal Actions、Ability System（C++ 类）、攀爬/窄边行走/游泳等（输入表见 `Default_Inputs_Bind v1.5.txt`）。
- 不支持（V1.0.2）：Cover 系统、Crawling、Zombies AI（作者表示计划在后续版本加入；5.8 包中已出现 Cover/Zombie 资源，实际支持情况未核实）。
- 骨架：UE4 Mannequin 为主，附带 UE5 Mannequin（SKM_Manny/SKM_Quinn）的 retarget 资产；作者声明 UE5 骨架与 UE4 骨架层级不完全兼容，手部需手动调整。
- 限制：**仅 Windows**，原因是包含需编译的 C++ 二进制；打包前需禁用 `TrajectoryGenerator` 插件（仅编辑器功能）。
- 动画：未包含 Stealth Finishers、Brutal Finishers、Ultimate Traversal Anims 等 Marketplace 动画包，需用户自行购买并按说明重新导入（BF_H2H/BF_Knife 命名）。不含这些动画时"项目可正常运行"。
- 性能（作者自述）：无 AI 场景下 80–95 FPS（RTX 3060、Ryzen 7 3800X）。

## 七、授权与使用限制（来自教程demo/Document/AGLS & IWALS projects Licence terms.pdf，原文摘要）

文件标题为"AGLS v1.0+ & IWALS v3.0+ License for Unreal Engine 5+"，正文以 AGLS v1.3 为例，并声明其内容"applies to both previous versions and future ones"（即理论上覆盖 v2 系列，**需作者确认**）。
- 1.1 非独占、不可转让的许可，用于 UE5 开发。
- 1.2 只能以打包形式（如 .exe）分发；**禁止分发单独资产、代码片段或未编译工程文件**，除非作者书面同意。
- 2.1 商业使用仅限于最终构建包含 AGLS 内容的打包项目；**禁止直接提供原始资产或代码（包括源文件或部分工程文件）**。
- 3.1–3.2 允许用于作品集、教程、视频，但须明确说明非唯一作者并在显著位置署名原作者。
- 4.1–4.3 作者保留 C++/蓝图代码、特定动画序列、部分静态网格与材质、攀爬/跳跃预测/绳索等自定义实现的全部权利；**不得提取、修改后当作自有作品**。
- 5.1 禁止：提供未编译或原始文件访问、转售/转授权可被提取的内容、删除版权声明。
- 6.1–6.2 不确定时需书面联系作者（邮箱见原文）。
- 7.1 包含其他创作者内容：Epic GameAnimationSampleProject、LongmireLocomotion 的 AdvancedLocomotionSystemV4（FAB）、Quixel 纹理、部分 Sketchfab CC-BY 模型。
- 8.1 违反条款即终止使用权。
- 10 摘要：商业使用允许但需打包发布；作者声明"存在受版权保护的自定义实现"；作者为单人开发，可能有缺陷。

**对我方的含义（需决策，不在本次登记范围）**：若用于 Paralls 的 Demo，只能以打包形式交付，不能把 AGLS 源工程或资产提交到仓库或分享给他人；需署名；需确认 v2 是否受同一许可约束。

## 八、其他文件

- `UE常见资源通用使用说明.txt`（605 字节，各包通用）：说明插件可"把 Plugins 目录放到引擎的插件目录下"（即 `Engine\Plugins\`）。**我方不建议安装到引擎目录**，应放入项目 `Plugins/`，以免影响 UE 5.8.4 引擎安装。Content 覆盖导入时须保持路径不变，不能在资源管理器中改名。
- `云桥网CG资源站-收集整理分享更多资源.url`：指向 `https://www.yunqiaowang.cn/`（第三方整理站）。**不能据此认定已获得作者授权**。本次未访问该网址。
- `教程demo/NotIncludedAnimationsList/NotIncludedAnimationsList.png`：列出未包含的 Marketplace 动画（Stealth Finishers、Brutal Finishers、Ultimate Traversal Anims，作者 RamsterZ），需另行购买。
- `教程demo/UE4 - How to reimport animations ... .mp4`（92MB）：教学视频，未查看内容。
- `教程demo/Document/Link to Discord server.pdf`：指向第三方 Discord 社区（未访问）。
- `教程demo/Document/Default_Inputs_Bind v1.5.txt`：输入绑定表（Move WASD、Jump 空格、Sprint Shift、Crouch 左 Alt 等，以及攀爬、游泳、抓人质、手雷等）。

## 九、SHA-256

| 文件 | 字节数 | SHA-256 |
|---|---|---|
| `AGLS/5.8 AGLS v2.rar` | 2527217809 | 892423e0afb61b696b39285c9e7b65b87a6fb43b8fa003efc55149bdbbbafb62 |
| 其余 10 个 RAR/ZIP | — | pending(体量大,未计算) |

计算方式：`python -I D:/Temp/ue-scripts/sha256_file.py`，分块 16MB 读取，耗时 3.3 秒，字节数与文件大小一致。

## 十、待核实

1. 5.8 构建是否与 UE 5.8.4 完全兼容（当前仅 `EngineAssociation: 5.8`）。
2. 5.8 包中 `MM_` 前缀资产的实际类型（Montage 或 Animation Sequence）与 PSD_/PSS_ 的类型。
3. Mannequin 骨架的来源（包内自带或依赖 UE 自带）。
4. 插件 Epic/第三方来源与授权（MetaHuman、PCG、Mutable、Marketplace 插件）。
5. demo zip 对应的 UE 版本（zip 内未见 .uproject）。
6. v2 系列是否受 AGLS v1.3 许可条款约束（需作者确认）。
