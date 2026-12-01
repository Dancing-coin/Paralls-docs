# 大量角色的音色库与稳定分配

- 日期：2026-11-16。
- 状态：用户已确认总体规则；本文件为补全设计，尚未实现。
- 用户决定：重要角色专属；不常同场的普通角色允许复用；分配后固定，偶遇撞音时不临时换声。
- 执行仓库：`D:\cl-laya`。本轮仅形成方案，不修改当前未提交的出口保护实现，不启动 P3。
- 计划：[实施计划](../plans/voice-pool-implementation.md)。ASR 分开研究：[开源实现参考](../../../superpowers/plans/research/2026-11-16-asr-open-source-reference.md)。
- 完整接入的后续设计：[本地 ASR、会话取消与角色 TTS 播放闭环](asr-and-speech-integration.md)；音色池继续作为独立的资产准备/发布步骤。

## 已有能力与缺口

[证实，静态源码] `backend/app/services/tts_voice_profiles.py` 已有目录、provider/model/revision 校验、actor 绑定和审批状态；绑定列表只要求 actor 唯一，没有要求 voice 唯一，因此已能表达普通角色共享声音。`tts_voice_catalog_importer.py` 已支持 XLSX 导入，并按语言、trait、usage、年龄感和性别表现进行确定性候选排序。`tts_voice_enrollment.py` 有克隆登记框架，具体实现为 DashScope；它不是 MiniMax 批量克隆实现。

[证实，静态源码] 当前排名是建议工具，没有同场避撞、专属音色预留、批量稳定分配、分配结果说明或批量发布工具。`TTSVoiceProfileResolver` 缓存加载后的资产，不提供热更新；运行时默认使用单个已配置 provider/model，不能将多提供方音色 ID 混在一个目录里调用。

## 目标与范围

首批交付面向一个版本的角色名单，在资产准备/发布阶段自动规划音色，输出可审查、可保存的绑定文件；运行时继续读取既有 `tts_voice_bindings.v1`。新增角色再次运行规划时，只补新角色，保留已有绑定。动态人口创建的在线发布接缝后续单独接入，本阶段不在 `synthesize()` 内分配或改写文件。

不预设“每 N 个角色必须有 M 种声音”；先统计常见同场分组的需求和各类可用音色，再形成库规模建议。同场避撞是偏好，不保证任意未来组合声音唯一。语速/音高变化不计作新音色。

本轮不部署提供方，不录音、不试听、不下载模型；真实语音验证不作为这份方案及离线分配器的前置。音色来源与正式目录仍由资产发布方提供，不编造生产 voice ID。不涉及 Vivix。

## 边界与输入

沿用 `2026-07-31-tts-voice-profile-adapter-design.md` 的呈现边界：分配器不读取记忆、私密关系、玩家内容、当前情绪或司命输出。这里的“交往圈”具体实现为**单独编写的呈现同场分组**，如 `scene:gate_watch`、`cast:officer_dialogue`；它是发布输入，不是从私密关系推断的事实。若后续需要读取真实组织/人口数据，另行确定公开投影与 owning domain，不能直接遍历其私有表。

新增离线 `VoiceAllocationPolicy`：`policy_ref`、provider/model/catalog_revision、`shared_pools: dict[pool_id, tuple[voice_id,...]]`、`dedicated_actor_ids`。池内音色来自现有目录，按目标声音类型组织；专属声音可不在共享池中，分配时始终排除它。

新增离线 `VoiceAllocationActor`：actor_id、pool_id、复用现有 `VoiceCatalogCandidateRequest` 的 request、`co_presence_groups`。年龄感和性别表现必须是明确编写的呈现选择，不反写角色身份档案。需要保持已有避撞信息时，发布输入应包含已绑定角色的分组；未提供分组不能视为证明从不相遇。

## 分配规则 v1

1. 校验 actor 唯一、目录/策略的 provider/model/revision 一致、池内 ID 存在、引用的池存在。已有 binding 必须 approved，且与当前目录一致；不得自动批准 candidate/retired。
2. 所有已有绑定按原字段保留。重要角色通过 `dedicated_actor_ids` 指定，须已有明确绑定；缺少时返回 `dedicated_binding_required`。其音色如果已经被其他 actor 占用，返回 `dedicated_voice_already_shared`，不擅自挪动旧角色。
3. 未绑定普通角色按 actor_id 排序处理。候选限于指定共享池、兼容语言的音色，并排除全部专属声音；候选的特征分沿用已有排名函数。
4. 候选依次按以下元组升序比较：`(同组同音色的已分配角色数, -特征分, 全局已绑定该音色的角色数, voice_id)`。同一角色经多个组相遇只计一次；全局占用是复用平衡项，不代表音色已满。相同输入不使用随机数、时间或 UUID。
5. 全部候选都有撞音时，选上述排序最优项并记录 `co_presence_voice_reuse`；零兼容候选时返回 `no_compatible_voice`，整批不发布，不偷偷换 provider/模型或默认声音。
6. 既有两角色后来同场，或新增分组暴露旧撞音，只在报告里记录，不改旧绑定。重新分配必须成为显式迁移；目录升级也不自动重排。

结果必须附每个新角色的候选/选择、特征分、同组冲突角色、音色占用、策略/目录版本，以及输入绑定快照摘要。重复输入与名单重排输出相同；新增角色不改变已保存的绑定。报告不包含密钥或角色私密内容。

## 发布方式

先输出 `tts_voice_allocation_plan.v1` 与 candidate bindings，新条目仍是 `selection_status=candidate`。发布命令对整批接受明确的 operator approval reference，将**本批新条目**转 approved，`approved_by` 记录该 reference；不得伪造逐角色试听记录。本设计将普通角色的逐项选声改为“审核音色池/分配政策后整批发布”，重要角色仍使用明确的专属绑定。已有批准条目不改审批引用。

发布仅生成**新的版本文件**，不覆盖现用 bindings、不自动修改配置、不热更新 runtime。目标文件存在则失败；输入快照、目录版本已变化则要求重新规划。产物先完整序列化并用 `TTSVoiceBindings` 校验，再以独占创建方式写入新路径；写入失败不得标记可部署，现用配置不受影响。部署仍由既有配置加载路径读取新版本，rollback 使用旧文件与旧 revision。v1 为单发布者工具，不宣称支持并行写入/CAS。

```mermaid
flowchart LR
  C[现有音色目录/排名] --> A[计划新增：离线分配器]
  P[编写的分组/共享池/专属名单] --> A
  B[已有固定绑定] --> A
  A --> R[候选绑定与冲突报告]
  R --> U[计划新增：整批发布工具]
  U --> V[新版本 bindings.v1]
  V --> T[现有 Resolver/TTSService]
```

```mermaid
sequenceDiagram
  participant O as 发布方
  participant A as 离线分配器（计划）
  participant F as 版本文件
  participant T as 现有 TTS runtime
  O->>A: 目录、策略、名单、已有绑定
  A-->>O: 确定性计划与候选/冲突说明
  O->>A: 带 approval reference 的整批发布
  A->>F: 校验后生成新版本；不覆盖现用文件
  Note over O,T: 部署配置加载新版本；无自动热更新
  T->>F: 读取批准绑定
  T->>T: actor_id 解析为固定 voice_id
```

```mermaid
flowchart LR
  I[明确编写的呈现输入] --> E[池/语言/专属资格筛选]
  E --> S[同场冲突/匹配/占用排序]
  S --> D[固定分配记录]
  D --> O[既有批准绑定结构]
  X[私密关系/记忆/情绪] -. 禁止输入 .-> E
```

## 验收与后续

无真实语音服务的测试应证明：少量音色服务更多角色；不同常见同场组可复用、同组有替代时避撞；多个重叠组不重复计数；重要声音不被普通角色占用；输出确定；补角色不改旧绑定；撞音可观察且不临时换声；空池/不兼容/未批准/过期计划不发布；新版本失败不影响现用配置。发布结果须被未修改的 Resolver 接受，并可让本地 TTS spy 收到预期 voice_id。

后续接缝是：动态角色创建时如何触发这同一分配算法、谁持久化绑定，以及怎样提供合规的同场组投影。它们不属于当前 TTS runtime 的隐式职责。真实音色自然度、账号可用音色数量及限额保持未核实，不阻碍本阶段算法与资产工具开发。
