# 资源清单：candidate-archinteriors-vol1-scene4 / v0

登记日期：2026-11-10。本清单仅由 Python zipfile 读取中央目录生成，未解压、未导入 UE、未渲染验证。

## 1. 基本信息

- 源文件：`F:\download\Archinteriors Vol 1 Scene 4.zip`（只读，未复制到 source/）
- 文件大小：875,649,871 字节（约 835 MiB）
- SHA-256：`366043c367895c062bbe22043e4970c350108fe3ee2582e0d064aecbb97280b8`
- 中央目录条目：649（文件 639，目录 10）
- 压缩前总大小：1,018,229,216 字节（约 971 MiB）；压缩包内成员压缩后合计 875,496,017 字节
- 形态：**UE Content 包**（所有内容位于 `Content/AIUE_V01_004/`，另有根目录一张 PNG）
- 说明文件：无 .txt/.md/.pdf/.docx；未发现 .uproject / .uplugin

## 2. 扩展名计数

| 扩展名 | 数量 | 压缩前大小（字节） |
|---|---|---|
| .uasset | 636 | 595,292,459 |
| .umap | 2 | 420,385,756 |
| .png | 1 | 2,551,001（根目录 `Archinteriors Vol 1 Scene 4.png`） |

无 .fbx / .obj / .blend / .max 等通用 3D 格式。

## 3. 目录结构

- 顶层：`Content/`（638 文件）、根目录 PNG（1 文件）
- 第二层：`Content/AIUE_V01_004/`（638 文件）
- 第三层（按 .uasset 计数）：`Meshes/` 259、`materials/` 180、`Textures/` 178、`Blueprints/` 8、`Animations/` 7、`Character/` 3、`Audio/` 1

## 4. 地图

- `Content/AIUE_V01_004/Maps/AIUE_V01_004.umap`：约 398 MB（压缩前）
- `Content/AIUE_V01_004/Maps/Overview_map_04.umap`：约 22 MB（压缩前）

## 5. 资产命名归类（仅依据文件名，粗略）

- 主体前缀 `AIUE_V01_004_` 的 .uasset：616 个
- 第一人称模板残留（`FirstPerson_*`、`FirstPersonCharacter/GameMode/HUD/Projectile/Crosshair`、`FirstPersonCube_*` 等）：约 20 个
- 带 `_MAT` 的材质类：174 个；`_SK`/`_SM`/`_MI`：各 2 个；`_Montage`：1 个
- 文件名中未见标准 `SM_`/`SK_`/`M_`/`MI_`/`T_`/`BP_` 前缀的主体资产，纹理以 `_color_`、`_normal_`、`_mask_` 等后缀命名（文件名层面判断，未核实其实际类型）
- 未见 `T_` 前缀纹理

## 6. 版本与技术线索

- UE 版本：未核实（未读取 uasset 包头，按约定只做 zipfile 列表）
- 纹理分辨率（2k/4k/8k）：文件名中未见，未核实
- Nanite / Lumen：文件名与说明中均未见线索，未核实
- 碰撞、LOD、三角面数、材质槽数：未核实

## 7. 备注

- 包内 `FirstPerson_*` 与 `FirstPersonCharacter` 等文件名指向 UE 第一人称模板内容，与建筑场景本体的关系未核实。
- 前缀 `AIUE_V01_004` 与包名一致，但作者、授权条款：未核实。
