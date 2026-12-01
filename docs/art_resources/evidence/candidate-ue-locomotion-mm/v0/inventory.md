# candidate-ue-locomotion-mm v0 资源清单（inventory）

来源：`F:\download\Locomotion`（只读）；副本：`source/candidate-ue-locomotion-mm/v0/`。
检查方式：Python `hashlib` 计算 SHA-256；从二进制提取 ASCII（长度>=6）与 UTF-16LE（长度>=6）字符串，按关键词过滤并去重，字符串原样记录。
结论只写字符串直接支持的内容；无法从字符串判断的写“未核实”。

## 批次共性

- 文件头（8 个文件一致）：Tag `0x9E2A83C1`；LegacyFileVersion `-8`；LegacyUE3Version `864`；FileVersionUE4 `522`；FileVersionUE5 `1004`；FileVersionLicenseeUE `0`。
- 引擎版本：由 FileVersionUE5=1004 可判断为 UE5 系列；具体引擎小版本（如 5.x）未核实。
- 骨架：8 个文件均引用 `/Game/MetaHumans/Common/Female/Medium/NormalWeight/Body/metahuman_base_skel`。字符串中未出现 `SK_` 前缀或 `SK_Mannequin` 字样；Mannequin 仅出现在 FBX 源路径中。该骨架资源不在本批 8 个文件内，依赖未满足。
- RootMotion：所有 AnimSequence 文件含 `bEnableRootMotion` 属性名，但字符串无法给出属性值；RootMotion 是否实际启用：未核实。
- 关键字未命中：`SK_`、`NumFrames` 在 8 个文件中均未出现；`RateScale` 仅在 BS_MM_WalkRun 中出现。

## BS_MM_WalkRun.uasset

- 字节数：8294
- SHA-256：`61da1bba896a2536e14b9337be56b7f99755148bb6740bc950c67b50211442b8`
- 提取到的关键字字符串（原样，去重）：
```text
BlendSpaceData
BlendSpaceSegment
RateScale
Skeleton
/Game/Animation/Locomotion/BS_MM_WalkRun
/Game/Animation/Locomotion/MM_Run_Fwd
/Game/Animation/Locomotion/MM_Walk_Fwd
/Game/Animation/Locomotion/MM_Walk_InPlace
/Game/MetaHumans/Common/Female/Medium/NormalWeight/Body/metahuman_base_skel
/Script/BlendSpaceMotionAnalysis
/Script/CoreUObject
/Script/Engine
/Script/UnrealEd
AnimSequence
BlendSpace1D
Skeleton'/Game/MetaHumans/Common/Female/Medium/NormalWeight/Body/metahuman_base_skel.metahuman_base_skel'
```
- 客观结论（仅来自字符串）：
  - 类名字符串含 `BlendSpaceData`、`BlendSpace1D`、`BlendSpaceSegment`，文件为 1D BlendSpace 结构。
  - 引用动画 `/Game/Animation/Locomotion/MM_Run_Fwd`、`MM_Walk_Fwd`、`MM_Walk_InPlace`（三者均在本批 8 个文件内）。
  - 引用骨架 `/Game/MetaHumans/Common/Female/Medium/NormalWeight/Body/metahuman_base_skel`（字符串直接支持；骨架资源本身不在本批文件内）。
  - 字符串中有 `/Script/BlendSpaceMotionAnalysis` 模块名，表明编辑器侧使用过该模块；用途未核实。
  - RootMotion 相关：字符串中未出现 `bEnableRootMotion` 以外的 RootMotion 字段；本文件无 AnimSequence 属性值，RootMotion 启用状态未核实。

## MM_Fall_Loop.uasset

- 字节数：1480558
- SHA-256：`a6f72fbadd4669a218501347a3bc2fc0472707078046841bbffc534e75802c5b`
- 提取到的关键字字符串（原样，去重）：
```text
/Game/MetaHumans/Common/Common/m_med_nrw_body_preview.m_med_nrw_body_preview
/Script/Engine.IntegerAnimationAttribute
AnimNotifyTrack
AnimNotifyTracks
AttributeCurve
AttributeCurves
CurveCompressionSettings
RawAnimSequenceTrack
SequenceLength
Skeleton
/Engine/Animation/DefaultAnimBoneCompressionSettings
/Engine/Animation/DefaultAnimCurveCompressionSettings
/Game/Animation/Locomotion/MM_Fall_Loop
/Game/MetaHumans/Common/Common/m_med_nrw_body_preview
/Game/MetaHumans/Common/Female/Medium/NormalWeight/Body/metahuman_base_skel
/Script/AnimationModifiers
/Script/CoreUObject
/Script/Engine
/Script/UnrealEd
AnimCurveCompressionSettings
AnimSequence
DefaultAnimCurveCompressionSettings
FbxAnimSequenceImportData
AdditiveAnimType
bEnableRootMotion
bUseNormalizedRootMotionScale
Skeleton'/Game/MetaHumans/Common/Female/Medium/NormalWeight/Body/metahuman_base_skel.metahuman_base_skel'
CurveNameList
```
- 客观结论（仅来自字符串）：
  - 类名含 `AnimSequence`、`RawAnimSequenceTrack`、`SequenceLength`，为单个 AnimSequence。
  - 引用骨架 `/Game/MetaHumans/Common/Female/Medium/NormalWeight/Body/metahuman_base_skel`（骨架不在本批文件内）。
  - 引用 `/Game/MetaHumans/Common/Common/m_med_nrw_body_preview`（关系未核实）。
  - 字符串含 `AdditiveAnimType`、`bEnableRootMotion`、`bUseNormalizedRootMotionScale` 属性名；属性值未核实。
  - 关键字字符串中未找到 FBX 源文件路径（`RelativeFilename`）。

## MM_Idle.uasset

- 字节数：3354676
- SHA-256：`0865cf88553ad3ec5c8859154d15774fb471d835022373363db2ec74b5c3a1b4`
- 提取到的关键字字符串（原样，去重）：
```text
/Game/MetaHumans/Common/Common/m_med_nrw_body_preview.m_med_nrw_body_preview
/Script/Engine.IntegerAnimationAttribute
AnimNotifyTrack
AnimNotifyTracks
AttributeCurve
AttributeCurves
CurveCompressionSettings
RawAnimSequenceTrack
SequenceLength
Skeleton
/Engine/Animation/DefaultAnimBoneCompressionSettings
/Engine/Animation/DefaultAnimCurveCompressionSettings
/Game/Animation/Locomotion/MM_Idle
/Game/MetaHumans/Common/Common/m_med_nrw_body_preview
/Game/MetaHumans/Common/Female/Medium/NormalWeight/Body/metahuman_base_skel
/Script/AnimationModifiers
/Script/CoreUObject
/Script/Engine
/Script/UnrealEd
AnimCurveCompressionSettings
AnimSequence
DefaultAnimCurveCompressionSettings
FbxAnimSequenceImportData
AdditiveAnimType
bEnableRootMotion
bUseNormalizedRootMotionScale
Skeleton'/Game/MetaHumans/Common/Female/Medium/NormalWeight/Body/metahuman_base_skel.metahuman_base_skel'
CurveNameList
```
- 客观结论（仅来自字符串）：
  - 类名含 `AnimSequence`、`RawAnimSequenceTrack`、`SequenceLength`，为单个 AnimSequence。
  - 引用骨架 `/Game/MetaHumans/Common/Female/Medium/NormalWeight/Body/metahuman_base_skel`（骨架不在本批文件内）。
  - 引用 `/Game/MetaHumans/Common/Common/m_med_nrw_body_preview`（字符串直接支持；资源关系与用途未核实，不在本批文件内）。
  - 字符串含 `bEnableRootMotion`、`bUseNormalizedRootMotionScale` 属性名；属性值未核实，RootMotion 启用状态未核实。
  - 关键字字符串中未找到 FBX 源文件路径（`RelativeFilename`）。
  - 字符串含 `AnimNotifyTrack(s)` 与 `AttributeCurve(s)`，表明含 Notify 轨道与曲线轨道；具体内容未核实。

## MM_Jump.uasset

- 字节数：604820
- SHA-256：`c287c64893cfcf8157699ba115cf05ef08d59fc78f650184574602d79359115d`
- 提取到的关键字字符串（原样，去重）：
```text
/Game/MetaHumans/Common/Common/m_med_nrw_body_preview.m_med_nrw_body_preview
/Script/Engine.IntegerAnimationAttribute
AnimNotifyTrack
AnimNotifyTracks
AttributeCurve
AttributeCurves
CurveCompressionSettings
RawAnimSequenceTrack
SequenceLength
Skeleton
/Engine/Animation/DefaultAnimBoneCompressionSettings
/Engine/Animation/DefaultAnimCurveCompressionSettings
/Game/Animation/Locomotion/MM_Jump
/Game/MetaHumans/Common/Common/m_med_nrw_body_preview
/Game/MetaHumans/Common/Female/Medium/NormalWeight/Body/metahuman_base_skel
/Script/AnimationModifiers
/Script/CoreUObject
/Script/Engine
/Script/UnrealEd
AnimCurveCompressionSettings
AnimSequence
DefaultAnimCurveCompressionSettings
FbxAnimSequenceImportData
AdditiveAnimType
bEnableRootMotion
bUseNormalizedRootMotionScale
Skeleton'/Game/MetaHumans/Common/Female/Medium/NormalWeight/Body/metahuman_base_skel.metahuman_base_skel'
CurveNameList
```
- 客观结论（仅来自字符串）：
  - 类名含 `AnimSequence`、`RawAnimSequenceTrack`、`SequenceLength`，为单个 AnimSequence。
  - 引用骨架 `/Game/MetaHumans/Common/Female/Medium/NormalWeight/Body/metahuman_base_skel`（骨架不在本批文件内）。
  - 引用 `/Game/MetaHumans/Common/Common/m_med_nrw_body_preview`（关系未核实）。
  - 字符串含 `AdditiveAnimType` 属性名；是否为 Additive 动画未核实。
  - 字符串含 `bEnableRootMotion`、`bUseNormalizedRootMotionScale` 属性名；属性值未核实。
  - 关键字字符串中未找到 FBX 源文件路径（`RelativeFilename`）。

## MM_Land.uasset

- 字节数：605591
- SHA-256：`7a9735006b118ad93ead9eabb7f43704a71e7d59760eb6c95e75753cd7635ce4`
- 提取到的关键字字符串（原样，去重）：
```text
/Game/MetaHumans/Common/Common/m_med_nrw_body_preview.m_med_nrw_body_preview
/Script/Engine.IntegerAnimationAttribute
AdditiveAnimType
AnimNotifyTrack
AnimNotifyTracks
AttributeCurve
AttributeCurves
CurveCompressionSettings
EAdditiveAnimationType
EAdditiveBasePoseType
RawAnimSequenceTrack
SequenceLength
Skeleton
/Engine/Animation/DefaultAnimBoneCompressionSettings
/Engine/Animation/DefaultAnimCurveCompressionSettings
/Game/Animation/Locomotion/MM_Land
/Game/MetaHumans/Common/Common/m_med_nrw_body_preview
/Game/MetaHumans/Common/Female/Medium/NormalWeight/Body/metahuman_base_skel
/Script/AnimationModifiers
/Script/CoreUObject
/Script/Engine
/Script/UnrealEd
AnimCurveCompressionSettings
AnimSequence
DefaultAnimCurveCompressionSettings
FbxAnimSequenceImportData
bEnableRootMotion
bUseNormalizedRootMotionScale
Skeleton'/Game/MetaHumans/Common/Female/Medium/NormalWeight/Body/metahuman_base_skel.metahuman_base_skel'
CurveNameList
MM_Unarmed_Jump_RecoveryAdditive
```
- 客观结论（仅来自字符串）：
  - 类名含 `AnimSequence`、`RawAnimSequenceTrack`、`SequenceLength`，为单个 AnimSequence。
  - 字符串含 `EAdditiveAnimationType`、`EAdditiveBasePoseType`、`AdditiveAnimType`，表明该文件含 Additive 设置相关字段；具体取值未核实。
  - 字符串含裸名 `MM_Unarmed_Jump_RecoveryAdditive`（无路径前缀）；是否为同名资源引用未核实，不在本批文件内。
  - 引用骨架 `/Game/MetaHumans/Common/Female/Medium/NormalWeight/Body/metahuman_base_skel`（骨架不在本批文件内）。
  - 引用 `/Game/MetaHumans/Common/Common/m_med_nrw_body_preview`（关系未核实）。
  - 字符串含 `bEnableRootMotion`、`bUseNormalizedRootMotionScale` 属性名；属性值未核实。

## MM_Run_Fwd.uasset

- 字节数：1062787
- SHA-256：`c6dd077089acdcb459078955f4b3450d1ac93dee0f38e3d53f484076c2d69764`
- 提取到的关键字字符串（原样，去重）：
```text
/Game/MetaHumans/Common/Common/m_med_nrw_body_preview.m_med_nrw_body_preview
/Script/Engine.IntegerAnimationAttribute
AnimNotifyTrack
AnimNotifyTracks
AttributeCurve
AttributeCurves
CurveCompressionSettings
RawAnimSequenceTrack
SequenceLength
Skeleton
/Engine/Animation/DefaultAnimCurveCompressionSettings
/Engine/Animation/DefaultRecorderBoneCompression
/Game/Animation/Locomotion/MM_Run_Fwd
/Game/MetaHumans/Common/Common/m_med_nrw_body_preview
/Game/MetaHumans/Common/Female/Medium/NormalWeight/Body/metahuman_base_skel
/Script/CoreUObject
/Script/Engine
/Script/UnrealEd
AnimCurveCompressionSettings
AnimSequence
DefaultAnimCurveCompressionSettings
FbxAnimSequenceImportData
[{ "RelativeFilename" : "../../../../depot/depot/ArtSource/UE5/Characters/Mannequin/Manny/Animation/Templates/MM_Unarmed_Jog_Fwd_530.fbx", "Timestamp" : "1646246152", "FileMD5" : "f80668f8e36d5e411815446a44c1d318", "DisplayLabelName" : "" }]
AdditiveAnimType
bEnableRootMotion
bUseNormalizedRootMotionScale
Skeleton'/Game/MetaHumans/Common/Female/Medium/NormalWeight/Body/metahuman_base_skel.metahuman_base_skel'
CurveNameList
```
- 客观结论（仅来自字符串）：
  - 类名含 `AnimSequence`、`RawAnimSequenceTrack`、`SequenceLength`，为单个 AnimSequence。
  - 引用骨架 `/Game/MetaHumans/Common/Female/Medium/NormalWeight/Body/metahuman_base_skel`（骨架不在本批文件内）。
  - 引用 `/Game/MetaHumans/Common/Common/m_med_nrw_body_preview`（关系未核实）。
  - 字符串中的 FBX 导入信息指向 `../../../../depot/depot/ArtSource/UE5/Characters/Mannequin/Manny/Animation/Templates/MM_Unarmed_Jog_Fwd_530.fbx`（路径字符串直接支持；该 FBX 不在本地，未核实）。
  - 字符串含 `AdditiveAnimType`、`bEnableRootMotion`、`bUseNormalizedRootMotionScale` 属性名；属性值未核实。

## MM_Walk_Fwd.uasset

- 字节数：1372493
- SHA-256：`d0110c6982279e14bd1506d42d3fb3469be2bb011f08b96fb48d8c08e8a8444a`
- 提取到的关键字字符串（原样，去重）：
```text
/Game/MetaHumans/Common/Common/m_med_nrw_body_preview.m_med_nrw_body_preview
/Script/Engine.IntegerAnimationAttribute
AnimNotifyTrack
AnimNotifyTracks
AttributeCurve
AttributeCurves
CurveCompressionSettings
RawAnimSequenceTrack
SequenceLength
Skeleton
/Engine/Animation/DefaultAnimBoneCompressionSettings
/Engine/Animation/DefaultAnimCurveCompressionSettings
/Game/Animation/Locomotion/MM_Walk_Fwd
/Game/MetaHumans/Common/Common/m_med_nrw_body_preview
/Game/MetaHumans/Common/Female/Medium/NormalWeight/Body/metahuman_base_skel
/Script/AnimationModifiers
/Script/CoreUObject
/Script/Engine
/Script/UnrealEd
AnimCurveCompressionSettings
AnimSequence
DefaultAnimCurveCompressionSettings
FbxAnimSequenceImportData
[{ "RelativeFilename" : "../../../../depot/depot/ArtSource/UE5/Characters/Mannequin/Manny/Animation/Templates/MM_Unarmed_Walk_Fwd_240.fbx", "Timestamp" : "1646246608", "FileMD5" : "713798f9e7b77e4b8b93612a0b163a49", "DisplayLabelName" : "" }]
AdditiveAnimType
bEnableRootMotion
bUseNormalizedRootMotionScale
Skeleton'/Game/MetaHumans/Common/Female/Medium/NormalWeight/Body/metahuman_base_skel.metahuman_base_skel'
CurveNameList
```
- 客观结论（仅来自字符串）：
  - 类名含 `AnimSequence`、`RawAnimSequenceTrack`、`SequenceLength`，为单个 AnimSequence。
  - 引用骨架 `/Game/MetaHumans/Common/Female/Medium/NormalWeight/Body/metahuman_base_skel`（骨架不在本批文件内）。
  - 引用 `/Game/MetaHumans/Common/Common/m_med_nrw_body_preview`（关系未核实）。
  - 字符串中的 FBX 导入信息指向源文件 `../../../../depot/depot/ArtSource/UE5/Characters/Mannequin/Manny/Animation/Templates/MM_Unarmed_Walk_Fwd_240.fbx`（路径字符串直接支持；该 FBX 不在本地，未核实）。
  - 字符串含 `AdditiveAnimType`、`bEnableRootMotion`、`bUseNormalizedRootMotionScale` 属性名；属性值未核实。

## MM_Walk_InPlace.uasset

- 字节数：1370782
- SHA-256：`d053909c65ba27ab83f911f26e42d1a40f1daf4ff9b73677d4074a349bed1930`
- 提取到的关键字字符串（原样，去重）：
```text
/Game/MetaHumans/Common/Common/m_med_nrw_body_preview.m_med_nrw_body_preview
AnimNotifyTrack
AnimNotifyTracks
CurveCompressionSettings
RawAnimSequenceTrack
SequenceLength
Skeleton
/Engine/Animation/DefaultAnimCurveCompressionSettings
/Engine/Animation/DefaultRecorderBoneCompression
/Game/Animation/Locomotion/MM_Walk_InPlace
/Game/MetaHumans/Common/Common/m_med_nrw_body_preview
/Game/MetaHumans/Common/Female/Medium/NormalWeight/Body/metahuman_base_skel
/Script/AnimationModifiers
/Script/CoreUObject
/Script/Engine
/Script/UnrealEd
AnimCurveCompressionSettings
AnimSequence
DefaultAnimCurveCompressionSettings
FbxAnimSequenceImportData
[{ "RelativeFilename" : "D:/Builds/Ed.Fornoles_L2171_Depot/depot/ArtSource/UE5/Characters/Mannequin/Manny/Animation/Templates/MM_Unarmed_Walk_Fwd_240.fbx", "Timestamp" : "1646419290", "FileMD5" : "0466659b92d4966987de2c9c88f12dfe", "DisplayLabelName" : "" }]
AdditiveAnimType
bEnableRootMotion
bUseNormalizedRootMotionScale
Skeleton'/Game/MetaHumans/Common/Female/Medium/NormalWeight/Body/metahuman_base_skel.metahuman_base_skel'
CurveNameList
```
- 客观结论（仅来自字符串）：
  - 类名含 `AnimSequence`、`RawAnimSequenceTrack`、`SequenceLength`，为单个 AnimSequence。
  - 引用骨架 `/Game/MetaHumans/Common/Female/Medium/NormalWeight/Body/metahuman_base_skel`（骨架不在本批文件内）。
  - 引用 `/Game/MetaHumans/Common/Common/m_med_nrw_body_preview`（关系未核实）。
  - 字符串中的 FBX 导入信息指向 `D:/Builds/Ed.Fornoles_L2171_Depot/depot/ArtSource/UE5/Characters/Mannequin/Manny/Animation/Templates/MM_Unarmed_Walk_Fwd_240.fbx`（路径字符串直接支持；该 FBX 不在本地，未核实）。
  - 字符串含 `AdditiveAnimType`、`bEnableRootMotion`、`bUseNormalizedRootMotionScale` 属性名；属性值未核实。
