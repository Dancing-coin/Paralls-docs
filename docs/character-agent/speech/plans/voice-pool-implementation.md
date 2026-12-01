# 角色音色库批量分配 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 为大量已编写角色提供确定、可复用、固定的音色绑定，产出既有 TTS runtime 可读取的新版本资产。

**Architecture:** 首批做离线规划与发布，复用目录、候选排名与 bindings.v1。呈现同场组是明确输入，算法不读取私密关系。动态创建角色与线上资产发布接缝后续另做。

**Tech Stack:** 现有 Python、Pydantic、标准库 JSON/文件 I/O、pytest；无新增依赖。

**Spec:** [设计](../design/voice-pool.md)。状态：计划准备完成，代码未实施；源仓库只读基线为 `D:\cl-laya` 的 `8415bfde`，当前另有未提交出口保护改动，执行前刷新状态并避免混入。

## Global Constraints

- 执行仓库 `D:\cl-laya`；不修改模板/档案/候选/digest/执行合同，不启动 P3，不接 Vivix。
- 只复用现有 `tts_voice_catalog.v1`、`tts_voice_profile.v1`、`tts_voice_bindings.v1`、`tts_audio.v1`；新增 plan 是离线工具产物，不是公开 `/ws` 合同。
- 已有批准绑定不重排；普通角色可以复用；重要角色声音专属；同场避撞为偏好。
- 原始资产/现用 bindings 不覆盖；无热更新、网络调用、密钥读取、模型下载、语音试听或真实提供方调用。
- `candidate` 不自动变 `approved`；使用整批发布的 operator reference，不伪造试听记录。
- 沿用既有 feature flag 和 fallback；生产代码首批可保持 `tts_service.py`、`tts_voice_profiles.py` 与 `main.py` 不变。
- 不改既有测试；阶段提交只包含本任务文件，不推送；提交后 bundle 输出到 `D:\cl-laya-evidence\bundles\`。

## Review Focus

- 后加角色/分组不能让老角色改声；输入顺序变化不能引入随机结果。
- 专属音色已被普通角色使用时必须显式报错，不能偷偷修复旧绑定。
- 重叠同场组只计一次；池耗尽允许有原因的复用，语言不兼容不能冒充耗尽复用。
- 整批批准不修改旧条目的 approved_by；过期计划不能覆盖后来新增绑定。
- 工具产物需通过未修改的 runtime 校验；独占写盘失败不能影响现用文件或声称发布完成。

## 任务 1：离线输入与分配器

**Files:** 新建 `backend/app/services/tts_voice_allocation.py`、`backend/tests/test_tts_voice_allocation.py`。读取既有 `tts_voice_catalog_importer.py`、`tts_voice_profiles.py`，不改其语义。

**Interfaces:** Pydantic 输入 `VoiceAllocationPolicy`、`VoiceAllocationActor` 和结果 `VoiceAllocationPlan`，字段以规格为准。导出 `plan_voice_allocations(*, catalog: TTSVoiceCatalog, existing: TTSVoiceBindings, policy: VoiceAllocationPolicy, actors: tuple[VoiceAllocationActor, ...]) -> VoiceAllocationPlan`。失败用 `VoiceAllocationError(code: str)`；新分配必须是 candidate，保留 source bindings 的规范化 JSON SHA-256。

- [ ] 写测试并保存 RED：两个组各两人、每组相互避撞，允许跨组共享两种声音；重叠分组不重复计数；语言不兼容/空池显式失败；按规格精确验证排序元组。
- [ ] 写 RED：固定输入两跑及输入倒序结果相同；保存后增角色不改既有 binding 字段；缺少专属绑定和专属已共享分别报规定错误；所有普通候选排除专属音色。
- [ ] 实现纯函数，复用 `rank_voice_catalog_candidates`；按 actor_id 处理新角色，不导入运行时 main，不读取场景/关系数据库。
- [ ] GREEN 后增加“小库服务较大名单”夹具：例如 12 个普通角色、3 个同场组、4 个声音；断言完整分配、组内有足够兼容声音时无碰撞、跨组可复用。数字仅为测试，不是生产库规模承诺。
- [ ] 运行任务测试，审查 diff，独立提交并导出 bundle。

## 任务 2：可审查计划、candidate 资产与版本发布

**Files:** 同模块补充计划序列化/发布；新建 `scripts/tts/allocate_character_voices.py`、`backend/tests/test_tts_voice_allocation_publish.py`、`assets/tts/voice_allocation.example.json`。示例使用清楚标注的虚构 ID，只作测试输入格式参考。

**Interfaces:** `write_voice_allocation_plan(plan: VoiceAllocationPlan, output_path: Path) -> None`；`publish_voice_allocation_plan(plan: VoiceAllocationPlan, *, catalog: TTSVoiceCatalog, existing: TTSVoiceBindings, approval_ref: str, output_path: Path) -> TTSVoiceBindings`。发布先验证输入快照、provider/model/revision，完整构造并序列化后以新路径独占创建；不覆写生产文件，不修改 config。

- [ ] 写 RED：计划列出选中音色、特征分、冲突角色和占用；原绑定快照变化报 `allocation_plan_stale`；空 approval reference 拒绝；目标已存在拒绝，内容不变。
- [ ] 写 RED：批准只作用于本批新条目；旧条目的字段和 approved_by 不变；发布前任一条目无效则不创建输出；I/O 失败不声称成功，不触碰现用资产。
- [ ] 实现 CLI 的 `plan` 与 `publish` 两个子命令。`plan` 接收 `--catalog --bindings --policy --actors --output`；`publish` 接收 `--plan --catalog --bindings --approval-ref --output`。参数不接受密钥；错误输出结构化 code，CLI 非零退出。
- [ ] 用 tmp_path 的合成目录测试 CLI 两阶段 round-trip；只向新版本路径写入。记录单发布者限制与写入中断时不可部署残留文件的处理，不实现后台重试或热更新。
- [ ] GREEN、diff 审查、提交及 bundle。

## 任务 3：运行时兼容证明与操作说明

**Files:** 新建 `backend/tests/test_tts_voice_allocation_runtime.py`、`docs/character-agent/voice-pool-allocation.md`。文档引用设计中的三张图，并明确当下只有离线批量路径。

**Interfaces:** 消费任务 2 的 `TTSVoiceBindings`，通过既有配置加载 `TTSVoiceProfileResolver` / `TTSService`。生产 runtime 不新增音色分配副作用。

- [ ] 写测试：两个普通 actor 共享同一音色，各自可被 resolver 正确解析；一个专属 actor 使用独立音色；本地 TTS spy 分别收到预期 voice_id。验证读档等价的重新加载保留相同绑定。
- [ ] 测试未批准候选仍被既有 resolver 拒绝；feature flag 关闭保持既有行为；不同模型/目录版本不通过。若既有测试已覆盖的分支不新增重复测试，只引用其结果。
- [ ] 文档给出 plan/publish 命令、批量 approval reference 的含义、如何部署新版本/回退、普通撞音说明和动态人口尚未接线的边界；没有逐角色试听或真实 ASR/TTS 的前置步骤。
- [ ] 执行聚焦检查与 `python scripts/verification/harness.py --profile tts-voice-profile-adapter --export-evidence <本轮仓库外证据目录>`；该既有 profile 声明不需 Godot、不调用在线提供方。
- [ ] 执行全量 backend suite 并保存 JUnit XML；同一可复现环境下在实施前后分别运行，与实施前的 JUnit 按 classname/name 逐节点比较，列出缺失、新增失败及状态变化。独立 review 后失败按名字保留，不能只报告通过数。跨运行时广泛改动还需按仓库要求执行 harness all；不安装或启动缺失的引擎，不把未执行项目报通过。
- [ ] 提交文档/测试并导出 bundle，回传改动清单、RED/GREEN、离线产物、全量比较和剩余接缝。不要宣称“动态角色自动发声管理”或“真实音色质量”已经完成。

## 执行命令与证据

从仓库根使用 `D:\cl-laya-env\Scripts\python.exe`，`PYTHONUTF8=1`、`PYTHONPATH=D:\cl-laya\backend;D:\cl-laya`；pytest 带 `-c backend/pyproject.toml --rootdir=backend`，不加 `-I`。新测试聚焦命令：

```powershell
& D:/cl-laya-env/Scripts/python.exe -m pytest backend/tests/test_tts_voice_allocation.py backend/tests/test_tts_voice_allocation_publish.py backend/tests/test_tts_voice_allocation_runtime.py backend/tests/test_tts_voice_profiles.py -c backend/pyproject.toml --rootdir=backend -q
```

执行时新建仓库外证据目录，长测试前测磁盘；本计划没有执行测试。出口保护未收口与本任务分别记录，不能把其历史结果当成本任务基线，也不能混入其提交。
