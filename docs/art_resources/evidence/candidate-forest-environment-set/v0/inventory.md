# 资源清单：candidate-forest-environment-set / v0

登记日期：2026-11-10。本清单仅由 Python zipfile 读取中央目录生成，未解压、未导入 UE、未渲染验证。

## 1. 基本信息

- 源文件：`F:\download\Forest - Environment Set.zip`（只读，未复制到 source/）
- 文件大小：2,983,557,340 字节（约 2.78 GiB）
- SHA-256：`daca05f21952e07505689953fc374b566bf5e9dca701bbc290d3cdacd7709b1f`
- 中央目录条目：720（文件 669，目录 51）
- 压缩前总大小：3,190,759,905 字节（约 2.97 GiB）；压缩包内成员压缩后合计 2,983,348,420 字节
- 形态：**UE Content 包**（所有内容位于 `Content/Forest_Environment_Set/`）
- 说明文件：无 .txt/.md/.pdf/.docx；未发现 .uproject / .uplugin

## 2. 扩展名计数

| 扩展名 | 数量 | 压缩前大小（字节） |
|---|---|---|
| .uasset | 664 | 3,156,702,229 |
| .umap | 4 | 17,280,416 |
| .tga | 1 | 16,777,260（`Environment/Landscape/Textures/T_beech_forest_moss_02_BC_SM.tga`） |

无 .fbx / .obj / .blend / .max 等通用 3D 格式。

## 3. 目录结构

- 顶层：`Content/`（669 文件）
- 第二层：`Content/Forest_Environment_Set/`（669 文件）
- 第三层（按 .uasset 计数，`Environment/` 下子目录）：`Roots_Slopes_Trunks` 212、`Foliage` 207、`Landscape` 64、`Small_Architecture` 54、`Rocks` 52、`Mushrooms` 21、`Roads` 17、`Water` 14、`Details` 13
- `Maps/` 下 sharedassets 与 BuiltData 相关文件 10

## 4. 地图

- `Maps/Forest_Environment_Set_Map.umap`：约 16.3 MB（压缩前）
- `Maps/Forest_Environment_Set_Map_Overview_Map.umap`：约 1.0 MB
- `Maps/Park_Overview_Map1.umap`：约 1 KB
- `Maps/Environment_Set_Map.umap`：740 字节（体量极小，用途未核实）

## 5. 资产命名归类（仅依据文件名）

- `T_` 纹理类：210
- `SM_` 静态网格：182
- `BP_` 蓝图：155
- `MI_` 材质实例：82（另 `Mi_` 5）
- `M_` 材质母版：17
- `Layer_` 地形图层：8
- `beech_` 树模型：3；`Forest_` 前缀：2

以上合计 664 个 .uasset，与扩展名统计一致。

## 6. 版本与技术线索

- UE 版本：未核实（未读取 uasset 包头，按约定只做 zipfile 列表）
- 纹理分辨率（2k/4k/8k）：文件名中未见，未核实
- Nanite / Lumen：文件名中未见线索，未核实
- 碰撞、LOD、三角面数、材质槽数：未核实
- 名称中含 `LOD`（如 `M_leaves_LOD`）、`BuiltData`，表明包内含 LOD 与已构建地图数据的迹象，仅文件名层面，未核实

## 7. 备注

- 包内 `BuiltData` 与 `sharedassets` 文件为地图构建产物，是否可安全迁移到其他项目：未核实。
- 作者、授权条款：未核实。
