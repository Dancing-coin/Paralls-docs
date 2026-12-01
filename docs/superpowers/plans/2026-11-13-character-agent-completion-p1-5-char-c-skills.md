# 角色智能体补全线 · P1.5：沈墨技能与技能诊断任务书

- 日期：2026-11-13
- 状态：**可交付 Codex 执行。** 设计由我按用户授权拟定（用户 2026-11-13：选 B、"你替我设计就行"、静默跳过由我判断、P1 收口由我判断）。动作族分配用户可事后改。
- 性质：任务书，不是实施记录。本文不表示代码已修改。
- 工作树：`D:\cl-laya`，分支 `character-line/laya-completion`，起点 `c9173e05`（P1 完成）。
- 基线：P1 完成后的全量 `2195 节点，2192 通过，3 失败`（F007、F064、Task45）。证据 `D:\cl-laya-evidence\p1-final-comparison.txt`。环境与启动方式同 [P0 §二](2026-11-11-character-agent-completion-p0-eval-fixture.md)。
- 上级：[总路线](2026-11-11-character-agent-completion-master-roadmap.md)；前序：[P1](2026-11-13-character-agent-completion-p1-foundation-defects.md)

证据标记：**[证实]** 我读过代码或 Codex 回传的原始文件；**[推断]** 我的判断；**[未核实]** 需 Codex 确认。

---

## 一、这份任务书要解决什么

P1 的测量发现：**沈墨（`char_c`）在生产里没有 Laya 回合。**

| 事实 | 出处 | 状态 |
|---|---|---|
| 技能注册表只有 6 个技能 | `backend/app/character_agent/skills/catalog.py`：observation、mediation、procedural recall、threat assessment、command presence、perimeter discipline | [证实] |
| 林月、乔任的档案技能逐字等于注册 ID；沈墨的 `social probing`、`improvisation`、`attention shifting` 一个都不在注册表 | `assets/characters/profiles/char_{a,b,c}.yaml` 的 `capability_constraint_layer.skills` | [证实] |
| 沈墨 `skill_states=[]`，六个动作族全部 blocked，14 个候选全部以 `action_family_blocked` 被剪光，换事件也一样 | Codex 回传 `D:\cl-laya-evidence\laya-noise-charc-20261113\report.md` 任务 2 | [证实]（Codex 原始输出；我核对了注册表与档案文本） |
| 未知技能被**静默跳过**：`initial_skill_states` 对解析失败 `except ValueError: continue`；严格检查在 `compile_stable_snapshot`（`service.py:129-133`，抛 `unknown_skill`），但**第一层已把未知技能过滤掉，严格层在真实回合里碰不到** | `backend/app/character_agent/skills/service.py:54-60`、`129-133` | [证实] |
| **"宽松投影"是被测试锁定的合同** | `test_character_skill_catalog.py:42`（`test_unknown_authored_profile_skills_do_not_crash_projection_or_evaluation`）、`test_character_skill_service.py:143`（`test_service_skips_unknown_authored_profile_skills`） | [证实]，**这两个测试必须继续通过** |
| `StableAbilitySnapshot.diagnostics` **没有任何运行时消费者** | 对 `backend/app/character_agent` 搜 `.diagnostics`，仅 `frame_builder.py:269` 一处且属于无关对象 | [证实] |
| R6-4 给沈墨写的认知层数值因此目前**无运行时效果** | 由上推出 | [推断] |

**P1.5 不改认知策略、不改候选编译、不改 Laya 适配器。** 只补技能目录和让"技能名解析失败"变得可见。

## 二、设计

### 2.1 沈墨的三个技能（我拟定，用户可改）

动作族只有六个：`observation`、`communication`、`movement`、`combat`、`procedure`、`protection`（`skills/models.py:108`）。现有每个技能一个组合动作，全部 `required_rank="basic"`。

沈墨的设定：社会推理与抽象联想强；正式证据链弱；缺乏单独裁定争端的正式权威（档案 `social_constraints`）；行为要求是"识别关系压力、调解和询问，不把情绪当事实"（角色 13 §12）。所以**开放交流、移动、观察，刻意不开放战斗、保护、程序**。

| 技能 skill_id | display_name | 动作 action_id | 动作族 | settlement_categories | domains | role_tags |
|---|---|---|---|---|---|---|
| `social probing` | Social Probing | `probe_social_dynamics` | `communication`、`observation` | `["social", "cognitive"]` | `["social"]` | `["probing", "social-inference"]` |
| `improvisation` | Improvisation | `improvise_response` | `communication`、`movement` | `["social"]` | `["social"]` | `["improvisation"]` |
| `attention shifting` | Attention Shifting | `redirect_attention` | `communication`、`movement`、`observation` | `["social", "cognitive"]` | `["social"]` | `["de-escalation", "redirection"]` |

- 动作的 `kind` 为 `composite`，`target_types` 取 `["actor", "group"]`（`improvise_response` 另加 `"room"`），`primitive_sequence_templates` 与 `realization_keys` 仿照现有动作的写法各写一组，**键名用 `<skill>_to_<action>` 的现有命名规则**（如 `social_probing_to_probe_social_dynamics`）。
- 绑定 `binding_id` 为 `social_probing_to_probe_social_dynamics`、`improvisation_to_improvise_response`、`attention_shifting_to_redirect_attention`；`skill_path_tags` 仿现有；`eligibility={"required_rank": "basic"}`。
- **具体 `primitive_sequence_templates` 与 `realization_keys` 的文字由 Codex 按现有六个动作的风格拟定**（每个动作 3 个原语步骤、2 个 realization key），不属于设计决定；回传里列出来我审阅。
- **后果（用户已知）：** 沈墨的动作族并集 = `{communication, movement, observation}`，是林月（还有 `procedure`）的子集。

### 2.2 诊断（保持宽松，让失败可见）

**不得改成抛异常**（两个既有测试锁定宽松合同）。要做的是让"档案写了技能但没解析出来"**有记录、有出口**：

1. `CharacterSkillService.initial_skill_states` 的返回类型**保持不变**（`list[CharacterSkillState]`），不破坏 20 多个调用点（`runtime_loop.py` 4 处、测试若干处）。
2. 新增一个**并行的只读方法** `unresolved_profile_skills(self, *, profile) -> list[str]`：返回档案 `capability_constraint_layer.skills` 里**无法解析为注册技能**的名字（保持档案顺序，去重）。内部复用同一解析逻辑，**不抛异常**。
3. 把这个结果接进真实回合**可被读到的地方**。`StableAbilitySnapshot.diagnostics` 没有消费者，所以只写进去还是静默。要求：在 `runtime_loop.py:1413-1423` 附近（真实回合编译包络之前），对未解析的名字**记录一条 `logging` 警告**（`logger.warning`，内容含 actor_id 与技能名列表），并把它写进该回合的 `CapabilityEnvelope.degradation_reasons`（形如 `profile_skill_unresolved:<名字>`）。`degradation_reasons` 已是包络的字段，且会随 `capability_envelope` 进入发给 Laya 的 `state`，所以**这是一个会改变 Laya 输入的改动**，见 §五。
4. **范围：只在没有任何技能解析成功、或有任一技能解析失败时记录。** 全部解析成功的角色（林月、乔任、修好后的沈墨）**不产生任何新字段**，所以它们的 wire 请求逐字节不变。

> 为什么不用 `diagnostics`：它的唯一用途是内部审计，没有消费者；`degradation_reasons` 已经走通到 wire。**[推断]**：是否要让 Laya 看到"该角色有技能名未解析"本身是个设计问题，我倾向于让它**只在出错时出现**，正常角色零变化。若 Codex 发现 `degradation_reasons` 另有语义冲突（例如被某处当作"能力降级"的信号做了别的处理），**停下来报告，不要自行换字段**。

### 2.3 哨兵测试

对 `assets/characters/profiles/` 下所有以 `char_` 开头的真实档案，断言每个 `capability_constraint_layer.skills` 里的名字都能被 `create_runtime_skill_registry()` 解析。这是**提交时**抓住下一个沈墨的防线。**不得**用跳过或宽松匹配让它通过。

## 三、任务

按顺序，每个 Task 一个提交，RED 与 GREEN 分开贴。

**T1（RED，复现）：** 新增 `backend/tests/test_p15_skill_registry_coverage.py`：
- 用真实 `char_c.yaml` 经 `CharacterSkillService(registry=create_runtime_skill_registry()).initial_skill_states` 得到的技能集合应非空；**改动前该断言失败**（贴失败输出：`skill_states == []`）。
- 同一档案编译 `compile_stable_snapshot` 后 `allowed_action_families` 应为 `["communication", "movement", "observation"]`；改动前为空。

**T2（诊断，不改变任何既有行为）：**
1. 实现 `unresolved_profile_skills`。
2. 单元测试：全解析 → `[]`；混入未知名 → 只返回未知名且顺序、去重正确；缺 `capability_constraint_layer` 或 `skills` 非列表 → `[]`；**不抛异常**。
3. 两个既有的"宽松合同"测试必须保持通过，且不得修改。
4. 暂不接入运行时（那是 T4）。

**T3（新增三个技能）：** 改 `skills/catalog.py` 的 `create_core_skill_registry`（照 §2.1）。
- 保持**既有六个技能、动作、绑定的所有字段逐字不变**。
- `test_character_skill_catalog.py` 里 `<=` 子集断言应仍然通过；若有断言**精确等于**集合的测试失败，列出清单，**不要改测试迁就**，先贴回来。
- 预期：`registry.revision()` 改变（它由目录内容哈希而来，`registry.py:49-56`）。

**T4（接入运行时）：** 按 §2.2 第 3、4 点接线。红测先行：构造一个技能名写错的档案，断言 (a) 日志有警告，(b) 包络的 `degradation_reasons` 含 `profile_skill_unresolved:<名字>`；再构造全解析的档案，断言包络**不含**这个理由，且 wire 请求与改动前逐字节相同。

**T5（哨兵）：** 按 §2.3。

**T6（沈墨回归）：** 用 P1 噪声报告里使用的同一条事件（`test_character_agent_runtime_passes_profile_into_l3_decision_path` 的事件，`producer_ts=302`，actor 换成 `char_c`），断言：
- 沈墨的候选数大于 0；
- 候选的动作族只在 `{communication, observation, movement}` 内，**不含** `combat`、`protection`、`procedure`；
- 沈墨的认知层（`preferred_effort=fast`、`maximum_effort=balanced`、`confidence_ceiling_without_evidence=0.5`）确实出现在她的 `cognition_policy` 与 `capability_envelope` 里（证明 R6-4 的数值现在有运行时效果）。

**T7（全量逐节点对比）：** 全量运行，与 P1 基线（2195 节点）逐项比较。预期会有变化，来源是 `registry.revision()` 改变。要求：
- 列出**每个**状态变化的节点，逐个归因（是修订号变化、新增技能的副作用，还是别的）；
- **不得为了让测试通过而改它们**；变化的节点若少于等于 5 个且都能明确归因为修订号变化，可在回传里说明并**停下等我确认**再改；多于 5 个或有无法归因的，停下报告；
- 既有的 3 个失败的名称与签名不得变化。

## 四、边界与约束

### 允许修改的文件
- `backend/app/character_agent/skills/catalog.py`（T3）
- `backend/app/character_agent/skills/service.py`（T2，**仅新增方法，不改既有方法**）
- `backend/app/character_agent/runtime/runtime_loop.py`（T4，**仅 `_compile_cognition_context` 一带，约 1408-1437**；该函数名我未核实，以 1413 行 `require_cognitive_capability_layer` 所在函数为准）
- `backend/tests/` 下新增测试，命名 `test_p15_*.py`

### 需要停下来问
改动任何既有测试；改 `assets/characters/profiles|dossiers`（本任务**不改档案**，沈墨的档案文本保持原样，这是设计的一部分：档案描述角色，目录承认她的技能）；改 `laya_provider.py`、`candidate` 编译、`CognitionPolicy`；`runtime_loop.py` 其他位置；`diagnostics` 以外的字段承载诊断。被权限分类器拦截时，**停下来说明，不要换方式绕过**。

### 禁止改动（冻结接缝）
descriptor 五元组、candidate_digest 四键口径、floor 不进 digest、`CognitionPolicy` 默认预算表。既有六个技能、动作、绑定的字段。

## 五、对 Laya 输入的影响（必须在回传里量化）

| 角色 | 预期变化 |
|---|---|
| 林月、乔任 | **wire 请求逐字节不变**（技能全解析 → 不产生新字段；既有技能不变）。**T4 要用测试证明这一点**，不是只靠推理。注意：新增技能会改 `registry.revision()`，若 `registry_revision` 会进入 wire，则 wire 会变——**[未核实]**，Codex 查 `laya_provider._state` 是否序列化该字段，并在回传里给出结论 |
| 沈墨 | 从"无 Laya 请求"变为"有 Laya 请求"。回传里给出她的 wire 请求原文，供我审阅 |

> 上面的"逐字节不变"是 P1 噪声报告的教训：事件 UUID 每次不同，所以**必须固定同一个 runtime 内的比较方式**，或排除 `state.memory` 里已知的 UUID 字段后再比。Codex 沿用 `D:\cl-laya-evidence\laya-baseline-20261113\compare_runs.py` 的做法。

## 六、分支、提交与验证

- 分支 `character-line/laya-completion`，每个 Task 一个提交，conventional commits。**T3 改动共享的技能目录，提交说明首行写 `feat(character): register char_c authored skills (shared catalog)`。**
- 每个阶段性提交导出 `git bundle` 到 `D:\cl-laya-evidence\bundles\`。不推送，不动三个受保护分支。
- 验证：先测后改，RED 与 GREEN 的原始输出都贴；全量对比按 T7；启动方式同 P0 §二（`PYTHONUTF8=1`，不加 `-I`，从仓库根）。

## 七、回传要求

1. 每个 Task 的提交哈希与 bundle 路径；
2. T1 的 RED 输出（改动前 `skill_states == []`）与改动后的 GREEN；
3. T3 的三个新技能的 `primitive_sequence_templates` 与 `realization_keys` 全文（我审阅）；
4. T4 的 wire 不变证明（林月、乔任）与沈墨的 wire 请求原文；`registry_revision` 是否进入 wire 的结论；
5. T6 沈墨的候选清单（候选 ID、动作族）与认知策略原始输出；
6. T7 的全量逐节点对比与每个变化节点的归因；
7. 所有 **[未核实]** 项的结论，以及与本文不一致之处。

我据原始输出核验，不据转述。

## 八、不在本任务内（记录，不做）

- 沈墨的 Laya **选择质量**：本任务只让她"有候选"，不评价她选得对不对。
- `StableAbilitySnapshot.diagnostics` 无消费者这件事本身：除沈墨外，其他诊断项（`revoked_grant:*` 等）也同样没人读。这是更大的设计问题，**不在 P1.5 范围**，仅记录。
- 沈墨的档案文本与技能名的对应关系是否要写成 alias：我选择"目录承认她的技能"而非"改档案或加别名"，原因见用户 2026-11-13 的 B 决定。

## 九、执行结果（2026-11-13，Codex 回传；T1–T6 已提交，T7 按停止条件停在 `50dc8731`）

提交：T1 `7effcaaf`、T2 `32858c95`、T3 `932fa54f`、T4 `b9e35e08`、T5 `84e99a12`、T6 `50dc8731`。我核对了每个提交的文件范围（`git show --stat`），均在 §四允许范围内：T3 只改 `skills/catalog.py`（+87），T2 只在 `skills/service.py` 新增方法，T4 只改 `runtime_loop.py`（+19），档案未改。

T7 全量范围扩大为整个 `backend/tests`（10094 节点，P1 基线 2195 是其子集）：`10081 passed、9 failed`。

| 类别 | 节点 | 我的判断 |
|---|---|---|
| 目录枚举断言（明确由 T3 造成） | `test_development_inventory_exposes_registered_actions_and_explicit_owner_gates`、`test_runtime_shadow_frame_projects_compressed_skill_affordance_summary`：断言输出的多出项恰为三个新动作 | **批准最小修改**：只把期望集合加上三个新动作，不改逻辑（任务书 T7 规则：≤5 且归因明确） |
| F007 由失败转通过 | `test_character_agent_runtime_player_suggestion_path_uses_continuity_floor_under_local_only_planner` | **该测试用的是 `char_c`**（`test_character_agent_runtime.py:363-386`，我读了）。F007 很可能一直是沈墨无技能的症状，不是独立缺陷。机制 [推断]，演员 [证实] |
| 基线内仍失败 | Task45、F064 | 与 P1 签名一致，未变 |
| 非基线失败，疑似环境 | `test_calibration_repair_contracts::…22_repaired…`（缺 `tokenizers`）、`test_role_presentation_adapter_contract::…task8_headless…`（Godot 解析错误） | 属已知环境类；**但未在 `c9173e05` 上验证过它们当时是否已失败** |
| 非基线失败，**未归因** | `test_visual_fact_pipeline::…raw_visual_fact_matches_legacy…`（char_c 决策事件在第 15 条消息处不一致）、`test_calibration_preclosure::…offline_wire…`（`laya provider requires frozen candidates`）、`test_ws_protocol::…scheduling_round_trace`（5 秒超时） | **这是本任务最大的缺口**：Codex 没有在 `c9173e05` 上跑这些节点，7899 个非基线节点从来没有对照基线 |

流程缺口：T5、T6 没有保存 RED 原始输出（任务书要求 RED 与 GREEN 都贴）。T6 改了 T2 的测试，我读了 diff，只是把"未知技能"示例名从 `improvisation` 换成 `another custom skill`（T3 之后 `improvisation` 已是已知技能），合理。

另一个必须记录的事实：`registry_revision` 会进入 wire（`skills:113640ef50376a7f`），所以任何技能目录改动都会改变**所有角色**的 Laya 输入，包括林月和乔任。因此 P1→T3 对这两个角色并非逐字节不变，只有 T3→T4 是。Laya 基线需要重做并带噪声对照。

下一步 **T7b**（只测量，不改产品代码）：①在 `c9173e05` 的短路径 worktree 上跑上述 5 个非基线失败节点，区分"早已失败"与"T3/T4 引入"；②对 ws 超时节点在 HEAD 上重跑 3 次判断是否抖动；③补跑 T5、T6 的 RED（在 `32858c95` 检出上运行 HEAD 的两个测试文件）；④对 `visual_fact_pipeline` 用 `-vv` 给出第 15 条消息的完整差异。

## 十、T7b 结果（2026-11-13，Codex 回传；我读了差异文件与测试源码）

| 节点 | c9173e05 | HEAD | 分类 |
|---|---|---|---|
| visual_fact 消息对照 | 通过 ×3 | 失败 ×3 | **P1.5 引入**（T3 起即失败）；但见下，**不是产品缺陷，是测试对每次运行都变的字段过严** |
| calibration_preclosure（`requires frozen candidates`） | 失败 | 失败，消息相同 | 早已失败 |
| ws_protocol（5 秒超时） | 失败 | 失败，消息相同 | 早已失败；是否抖动 [未核实] |
| calibration budgets（缺 `tokenizers`） | 失败 | 失败，消息相同 | 早已失败（环境） |
| Task8 Godot 探针 | 失败 | 失败 | 早已失败（环境，与 Task45 同类） |

**visual_fact 的因果（我读了三份完整差异）：** 两条消息在 `envelope_digest`、`policy_digest`、`registry_revision`、`turn_id`、`memory_revision_vector`、`candidate_id` 上完全一致，只有 `candidate_digest` 与 `candidate_revision_pins.frame_digest` 不同。这两个值**三次运行三次都不同**（`candidate_digest` 左侧依次为 `6316ca53…`、`75bb3923…`、`49f90908…`），同一次运行里两条路径也不同。测试（`test_visual_fact_pipeline.py:295-328`）对两条路径各调用一次 `_reset_runtime_state_with_local_character_model()`，即各用一个全新运行时。**这与 P1 噪声报告里发现的"每个新运行时的事件 ID 带随机 UUID"一致 [推断，未直接证明]**。它之前通过，只是因为沈墨没有候选，调试事件里根本没有这两个字段。**所以这不是 T3 造成了新缺陷，而是 T3 让一个潜伏的"摘要含每运行时随机成分"暴露在一个对它过严的测试里。**

同时发现：F007 与 visual_fact 两个测试用的都是 `char_c`，一个转通过、一个转失败 —— 基线里与沈墨有关的测试，一直在把"沈墨没有候选"编码成预期。

下一步 **T7c**：①先证明因果（逐字段比较两条路径的冻结 frame；并把 uuid 固定成确定序列后重跑，摘要应当相等）；②证明后对该测试做最小规范化（比较前剔除这两个字段，但断言两边都存在且为合法 sha256 格式，不让测试变盲）；③补做 B、D、E；④再次全量对比。
