# 角色智能体补全线 · P1：地基缺陷任务书（R3、R6、R8）

- 日期：2026-11-13
- 状态：**R3、R8、R6 均可交付 Codex 执行。** D1、D2、沈墨数值已由用户决定（2026-11-13，见 §五）。顺序约束：R6-4、R6-5 必须在 P0 提交之后做（§七）。
- 性质：任务书，不是实施记录。本文不表示代码已修改。
- 工作树：`D:\cl-laya`（起点 `4a0205cb`）。**分支见 §七。**
- 基线证据：`D:\cl-laya-evidence\` 下 `baseline-4a0205cb-newenv\`（`run.log`、`junit.xml`），环境与启动方式同 [P0 §二](2026-11-11-character-agent-completion-p0-eval-fixture.md)。
- 上级：[总路线](2026-11-11-character-agent-completion-master-roadmap.md) §三 P1
- 与 P0 的关系：**P0 尚未交付**（用户 2026-11-13 确认）。P1 与 P0 触碰的文件不重叠（见 §七），可并行。

证据标记：**[证实]** 本次读过代码或日志；**[推断]** 我的判断；**[未核实]** 没读到，需 Codex 确认。行号均为 HEAD `4a0205cb` 工作树上的行号。

---

## 一、这份任务书要解决什么

总路线 P1 列了三项"地基缺陷"。我逐项回到代码核对后，三项的现状**和路线文档的写法都不一样**：

| 项 | 路线文档的写法 | 核对后的现状 |
|---|---|---|
| R3 | `_activation_world_ref` 硬编码 `world:default` | **属实**，且有测试在迁就它（§二） |
| R6 | 缺认知层必须拒绝；修 `preferred_effort` 默认 `"balanced"` | **比写的更大**：词汇不一致，档案根本没有这一层（§五） |
| R8 | F043：召回裁掉新证据 | **F043 的测试在基线里是通过的**（§四）。缺陷是否仍存在，要先复现 |

**P1 不改变冻结的接缝合同**（见 §六"禁止改动"）。

## 二、R3：激活锁的世界标识硬编码

### 2.1 证据

| 事实 | 出处 | 状态 |
|---|---|---|
| 运行时构造时把世界标识写死 | `backend/app/character_agent/runtime/runtime_loop.py:194`：`self._activation_world_ref = "world:default"` | [证实] |
| 该值被用于：读锁、判锁、拿锁、生成 stream 名与锁标识 | 同文件 1843、1905、1963、1970（`population:{ref}`）、1972、1978（`lock:{ref}:{profile_ref}`）、2834 | [证实] |
| 种群侧用的是另一个世界 | `population_continuity/vertical.py` 大量使用 `world:bakery-district`（如 stream `population:world:bakery-district`、锁 `lock:world:bakery-district:character:char_a`）；`main.py:2697` 的 `_bakery_population_mode()` 返回 `world_ref="world:bakery-district"` | [证实] |
| 运行时构造时没有传世界给激活权威 | `main.py:1497-1509` 构造 `CharacterAgentRuntime`，传了 `learning_world_ref=_bakery_population_mode().world_ref`，**没有传激活用的世界**；激活权威之后由 `main.py:1917` 的 `set_activation_authority(...)` 注入 | [证实] |
| 构造函数已有一个同类参数 | `learning_world_ref`（`runtime_loop.py:155`），并有"权威与世界必须同时给"的校验（168） | [证实] |
| **现有测试在迁就这个硬编码** | `backend/tests/test_population_handoff_continuity.py:21`：`self.mode = self.mode.model_copy(update={"world_ref": "world:default"})`；同文件 29、32、76、81、99、103 都显式用 `world:default`。`test_character_continuity_lock_credentials.py` 也是 | [证实] |
| 种群侧与角色侧的锁互不可见 | 由以上推出 | **[推断]，必须先用测试证实或推翻（Task R3-1）** |

### 2.2 要做什么

**Task R3-1（RED）：先复现。** 用 `ProfileActivationAuthority`（`population_continuity/activation.py:158`）和一个绑定 `world:bakery-district` 的世界模式，经运行时拿一把激活锁，然后断言：
- `authority.active_lock(world_ref="world:bakery-district", profile_ref="character:char_a")` 能看到这把锁；
- 现状下它**看不到**，锁落在 `world:default`。

复现不出来（比如激活权威内部有映射）：**停下来报告**，不要继续改。

**Task R3-2（GREEN）：让世界标识成为显式输入。**
1. `CharacterAgentRuntime.__init__` 增加可选参数 `activation_world_ref: str | None = None`；`set_activation_authority(authority, *, world_ref: str | None = None)` 同样可选。
2. **`None` 时保持现状 `"world:default"`**，使所有现有测试不改动即通过。
3. 给定值时，所有用到 `_activation_world_ref` 的位置（上表）使用它。
4. 已有激活句柄未清理时，**不得更换世界标识**（与 `set_activation_authority` 现有的 `cannot replace authority while activation cleanup is pending` 守卫同风格，抛明确错误，不静默）。
5. 空字符串、非 `world:` 前缀的值：抛 `ValueError`，不静默回退到默认值。

**Task R3-3（已放行，见 §六）：接线，独立提交，在 R3-1 证实不匹配之后、P4 之前做。** `main.py` 的两处 `set_activation_authority` 调用（1917、4599）、`population_continuity/vertical.py:740、1293`、`flood_vertical.py:103` 传入与种群侧**同一个** `WorldModeProfile.world_ref`。

**接线后必须做全量逐节点对比。** 种群侧与角色侧的锁第一次真正互相可见，原先静默的重复激活可能变成 `activation_lock_conflict` 或 `requeued`。**若有节点状态变化：不要改测试去迁就，也不要改权威本体，把变化的节点清单与原因贴回来，由我与用户判断**。4599 处是否属于另一条路径（不是生产激活路径）**[未核实]**，由 Codex 先确认再改。

### 2.3 验收

| 用例 | 要求 |
|---|---|
| 复现 | R3-1 的测试在改动前失败，失败信息显示锁落在 `world:default` |
| 兼容 | 不传新参数时，`test_population_handoff_continuity.py`、`test_character_continuity_lock_credentials.py` 及全部现有节点**逐节点结果不变** |
| 隔离 | 传 `world:bakery-district` 后，锁只在该世界可见、在 `world:default` 不可见；两个世界各拿一把锁互不冲突 |
| 失败 | 换世界标识时有未清理句柄 → 抛明确错误；空串或非法前缀 → `ValueError` |
| 哨兵 | 新增测试：`main.py` 构造的运行时的 `_activation_world_ref` 等于 `_bakery_population_mode().world_ref`（R3-3 放行后才能写） |

## 三、不得夹带的变更（R3）

不得改 `ProfileActivationAuthority`、锁的数据结构、stream 命名规则、`ActivationHandle` 字段。只改运行时对**世界标识来源**的处理。

## 四、R8：召回裁掉新证据（F043）

### 4.1 证据

| 事实 | 出处 | 状态 |
|---|---|---|
| G0 分类文档记 F043 为已知缺陷：新知识 `valid_at=4` 被 480 token / 4 条的召回预算裁掉，L3 看不到比失败张力更晚的证据，旧 `recheck_reason` 不清除 | `docs/verification/g0-939c6746/original-failure-classification.md:401-408` | [证实]（文档内容）；**文档日期早于当前 HEAD** |
| 该测试在**基线里是通过的** | `baseline-4a0205cb-newenv\run.log:1861`：`PASSED … test_actual_interaction_failure_reaches_l3_and_new_evidence_clears_recheck_reason` | [证实] |
| 结构性成因在代码里仍然存在 | `planning/l3_planner.py:733-737`：`self._verification_context(interpretation, normalized_snapshot, recall.memory, …)` 用的是**召回后**（已被预算裁剪）的 memory，而 `_verification_context`（1790-1818）靠 `knowledge_memories` 里"更晚的 `high_confidence_believed`"来决定是否清除 `failed_interaction` | [证实]（代码）；是否仍会触发 **[未核实]** |
| 召回后还会被语义召回服务替换 | `l3_planner.py:727-732` | [证实] |

**所以 F043 的测试通过，不等于缺陷不存在。** 测试通过可能是预算或召回逻辑后来变了，也可能是测试场景刚好放进预算。

### 4.2 要做什么

**Task R8-1（先复现）：** 构造 F043 的场景（沿用 `test_character_memory_consistency_flow.py:255` 的 `pending_recheck` 与 `plan()` 辅助），把召回预算**压到会裁掉新知识条目**（原失败是 480 token / 4 条；预算的调节入口由 Codex 在 `cognition_policy.py` / 召回服务里定位，**不要改默认值**）。在压缩预算下断言：
- 召回结果里确实**没有**那条新知识（证明裁剪发生了，输出裁剪元数据）；
- `plan()["verification"]` 是否仍为 `{}`（应当为 `{}`）。

分两种结果：
- **能复现**（verification 仍是 `failed_interaction`）→ 做 R8-2。
- **复现不了**（verification 正确）→ **R8 用证据关闭**：用 `git log -S` 找到使它不再失败的提交，写进回传报告；仍保留下面的回归哨兵测试。

**Task R8-2（修复，仅当复现成功）：** `_verification_context` 的输入改为**未裁剪**的 actor 自身记忆（`normalized_memory_bundle` 或等价物，**由 Codex 确认其确为全量**），模型可见的 `recalled_memory_bundle` 仍保持裁剪后的样子。理由：`verification` 是内部判定信号（原因、来源引用、建议意图），不是把记忆原文送给模型。

**回归哨兵（无论复现与否都加）：** 同一场景在**三种预算**（默认、压缩、极小）下，`verification` 的结果必须相同。

### 4.3 验收

| 用例 | 要求 |
|---|---|
| 复现结论 | 回传里明确写"复现 / 未复现"，附压缩预算下的裁剪元数据 |
| 隐私 | 只用 actor 自己的记忆，不引入其他 actor 或不可见条目（新增测试） |
| 范围 | 冻结请求里**只有 `verification` 字段**允许因本改动而变化；`candidate_digest`、候选集、描述符五元组不变 |
| 回归 | `test_character_memory_consistency_flow.py`、`test_character_memory_recall_policy.py`（含 `test_l3_uses_accessible_failed_interaction_for_verification_reason`）全部不变 |

## 五、R6：认知层与 effort（D1、D2 已决定，可实施）

### 5.1 证据

| 事实 | 出处 | 状态 |
|---|---|---|
| 默认 `preferred_effort` 是 `"balanced"` | `cognition/cognition_policy.py:130` | [证实] |
| 合法 effort 取值是 `low / medium / high / deep` | 同文件 132 `levels = {...}` | [证实] |
| `"balanced"` 是**档位名**（`fast / balanced / deep`，126、150-153），**不在** effort 取值里 → 走 `unknown_requested_effort` 分支，被改成 `"medium"` | 同文件 133-136 | [证实] |
| `maximum_effort` 同样问题：`max_level = levels.get(maximum, 3)`，档案写 `"balanced"` 时**查不到，默认 3（deep），即上限形同虚设** | 同文件 131、137 | [证实] |
| 档案词汇与代码词汇不一致 | 规格示例 `preferred_effort: balanced`（`分析稿-10月/规格/05-…规格.md:47`，**注明数值仅为原文夹具**）；测试 `test_character_evaluation_preparation.py:100` 里 `source_caps` 为 `preferred_effort: fast, maximum_effort: balanced`；而 `test_character_cognition_plans.py:161-162` 用 `fast` 与 `medium` 混搭 | [证实] |
| 缺认知层被静默当成空 | `cognition_policy.py:119`、`capability_envelope.py:122`：`p.get("cognitive_capability_layer") or {}`。**`capability_envelope.py:123-125` 的注释写明：生产档案目前早于这一层，这些值是设计的显式基线，在档案 schema 准入之前保留** | [证实]。缺层用基线是**有意的过渡设计**，不是意外；缺陷只在"默认 effort 词汇无效"一处 |
| **档案 schema 不接受这一层** | `character_agent/profile/models.py:8-9`：`StrictProfileModel` 为 `extra="forbid"`；`CharacterProfile`（278-294）没有 `cognitive_capability_layer` 字段；整个 `backend/app` 只有上述两处用 `p.get(...)` 读它 | [证实]。**直接往 `char_a/b/c.yaml` 写这一层会让档案加载失败**，必须先做 schema 准入 |
| **真实档案里没有这一层** | 在工作树里对 `*.yaml/yml/json` 搜 `cognitive_capability_layer\|compute_defaults`，只命中 5 个**测试夹具**文件，`assets/characters/` 下一个都没有 | [证实] |
| 因此真实回合的实际行为 | 每个真实 actor 的每个回合：`effort="medium"` 且 `reasons` 含 `unknown_requested_effort`；`runtime_loop.py:1429` 调用时没有传 `requested_effort` | [推断]，R6-1 用测试证实 |
| "缺失字段不得用产品默认值填充" | `分析稿-10月/规格/05-…规格.md:91`、`规格/01-…总规格.md:278`；**这两处的上下文都是 `char_d` 评估夹具**。路线文档所称"规格 §4.9"，我没有在快照里定位到 | [证实]（两处原文）；§4.9 **[未核实]** |

### 5.2 要做什么

按顺序做，每个 Task 一个提交。**R6-1 到 R6-3 不依赖 P0；R6-4、R6-5 在 P0 提交之后做。**

**Task R6-1（特征化测试，不改产品代码）：** 新增测试**钉住当前行为**，测试名带 `current_behavior`，注释写明"R6-2 后翻转"：
1. 不带 `compute_defaults` 的档案：`resolve` 的 `provider_thinking_effort == "medium"`，`reasons` 含 `unknown_requested_effort`；
2. 档案 `maximum_effort="balanced"` / `"fast"`：**不产生任何上限**（对比 `maximum_effort="medium"` 时确实被限制）；
3. 缺 `cognitive_capability_layer`：`resolve` 不报错、不留任何"缺失"标记；
4. 走 `runtime_loop.py:1429` 路径的真实 `char_a` 回合：策略里 `unknown_requested_effort` 出现。

这些测试通过即证实了 §5.1 的 [推断]；**任何一条不成立，在回传里指出，我会改文档**。

**Task R6-2（D1=c：按设计的映射翻译档位词）：** 改 `cognition/cognition_policy.py` 的 `resolve`：
1. 档案里的 `preferred_effort` / `maximum_effort` 是**档位词**，按角色 13 §7 的固定表翻译：`fast→low`、`balanced→medium`、`deep→high`。
2. **"deep"规则（我的规格决定）：** 档案字段里的 `deep` **一律指档位 deep，即 `high`**。第四级 effort `deep` 只作为 `requested_effort` 参数的取值、以及"档案没有 `maximum_effort` 时的基线上限"保留，行为不变。**这不改变任何生产可达的行为**：两个生产调用点（`runtime_loop.py:1429`、`l3_planner.py:567`）都没有传 `requested_effort`。
3. 档案值不在 `{fast, balanced, deep}` 内：抛 `ValueError("cognition_effort_invalid:<字段>=<值>")`，**不再静默回退到 `medium`**。`requested_effort` 参数的既有语义（未知值回退 `medium` 并记 `unknown_requested_effort`）**不改**。
4. 默认 `preferred_effort="balanced"` 在新规则下是合法档位词，**不用改**。
5. 效果：`maximum_effort` 为 `fast` / `balanced` 时**第一次真正生效**（此前被忽略）。
6. 更新既有测试 `test_character_cognition_plans.py::test_cognition_policy_clamps_effort_budgets_and_preserves_revision_pins`：它的档案里 `maximum_effort: "medium"` 是努力度词汇，改为 `"balanced"`。**断言不用改**（我已推演：请求 `deep`、上限 `balanced`→等级 1，档位下限 2，结果 `medium`，且 `tier_effort_clamped_by_profile` 仍出现；Codex 以实际运行为准）。R6-1 的特征化测试在此提交里**翻转**为新行为。

**Task R6-3（档案 schema 准入）：** 改 `backend/app/character_agent/profile/models.py`（2026-11-13 更正：原写作 `backend/app/profile/models.py`，路径有误，该文件不存在）：
1. 新增 `CognitiveCapabilityLayer(StrictProfileModel)`，**只准入运行时实际消费的字段**：
   - `hard_limits`：`max_context_items`、`max_active_hypotheses`、`max_reasoning_hops`、`max_candidate_intents`、`max_concurrent_goals`、`planning_horizon`、`confidence_ceiling_without_evidence`（取值范围与 `capability_envelope.py` 的 `CognitiveLimits` 一致；`planning_horizon` 的取值集与 `PlanningHorizon` 一致，**若直接 import 会造成循环依赖，就复制并加一条测试断言两者相等**）；
   - `compute_defaults`：`preferred_effort`、`maximum_effort`（只接受 `fast / balanced / deep`）、`memory_recall_limit`、`memory_token_budget`、`l2_max_tokens`、`l3_max_tokens`、`dialogue_max_tokens`；
   - `expression_constraints`：只有 `explanation_depth`。
   - `general_facets`、`vocabulary_band`、`uncertainty_style` **不准入**（全仓无消费者）；写了就按 `extra="forbid"` 报错。
2. `CharacterProfile` 增加 `cognitive_capability_layer: CognitiveCapabilityLayer | None = None`。**默认 `None`，不改变任何现有档案的加载与行为。**
3. 不变量：`preferred_effort` 的等级不得高于 `maximum_effort`，违反则加载失败。
4. **必须确认**该字段会经 `effective_profile` 的 `model_dump` 一路到达 `CapabilityEnvelope.compile` 与 `CognitionPolicy.resolve`（它们用 `p.get("cognitive_capability_layer")` 读取）。**[未核实]**：这条路径有没有丢字段，由 Codex 用测试证明。
5. 测试：带层加载成功；未知键（如 `general_facets`）拒绝；非法 effort 词拒绝；preferred 高于 maximum 拒绝；不带层仍加载为 `None`；带层的档案经运行时到达包络与策略。

**Task R6-4（写入数值，需 P0 已提交）：** 把 §5.5 的数值写入 `assets/characters/profiles/char_a.yaml`、`char_b.yaml`、`char_c.yaml`。
- 提交说明**首行**标 `[shared-asset]`。
- 这会改变 `char_a/b/c` 的文件哈希，所以**同一提交里**按 [P0 §三.1](2026-11-11-character-agent-completion-p0-eval-fixture.md) 的规则刷新它们在 `development-policy.yaml` 里的 source_pin，并记录旧哈希、新哈希与来源提交。**不得静默刷新。**
- **P0 尚未提交时：停下来报告，不要继续做 R6-4、R6-5。**

**Task R6-5（收紧：缺层拒绝）：**

> **2026-11-13 修订（据 Codex 回传与我读 `cognition_driver.py:162-167`、`cognition_coordinator.py:255-284`）：** 有两条运行时路径，失败形态不同。
> - **同步回合**（`runtime_loop.py`，策略在 `_interpret_with_continuity_floor` 的 `try` 之前冻结）：缺层异常会直接抛出，**不会**进入 `cognition_unavailable`。
> - **持久化回合**（`CognitionCoordinator.prepare_l2` 经 `_freeze_siming_l2_request`，在 `provider_pending` 之前抛 `ValueError`）：被 `CognitionDriver._prepare` 的 `except ValueError` 捕获，调用 `_stale` 把该回合写成 `stale` 终态并释放。**这不是崩溃也不是静默，但终态叫 `stale`，原因码在 `reason` 字段里。**
> - **裁定：缺层在持久化路径落成"带原因码的 `stale` 终态"即可接受，不要求改造成 `cognition_unavailable`**（那会改驱动器的状态机，超出本任务）。**同步路径**则必须被包进既有的连续性兜底，不能让异常逃出回合。
> - 因此 R6-5 **不需要改 `cognition_coordinator.py` 与 `cognition_driver.py`**，Codex 提的授权请求不批准。

1. 在两个生产调用点（`runtime_loop.py` 约 1423-1433、`l3_planner.py` 约 567）之前，用一个共用的小函数检查：真实 actor 的 `effective_profile` 没有 `cognitive_capability_layer` 就抛 `ValueError("cognition_capability_layer_missing:<actor_id>")`。
2. **`CapabilityEnvelope.compile` 与 `CognitionPolicy.resolve` 本身继续接受缺层**，它们的单元测试靠这一点。拒绝只发生在运行时边界。
3. **持久化路径**：不改协调器与驱动器。用测试断言：缺层时该回合的终态是 `stale`，且 `reason` 含 `cognition_capability_layer_missing:<actor_id>`；**没有**崩溃、没有 `provider_pending`、没有任何模型调用。
4. **同步路径**：缺层时回合进入 `cognition_unavailable` 的连续性兜底（`runtime_loop.py:4930-4946` 的 `except Exception` 分支；`CHARACTER_MODEL_REQUIRE_ONLINE=1` 时按既有行为直接抛出）。需要把策略冻结放进该 `try` 之内，或在冻结处自己捕获并走同一兜底函数。**只允许改 `runtime_loop.py` 中对应调用点**，不得改兜底函数本身。
5. **已知相关缺陷：** 基线里已记录的失败 `test_character_agent_runtime.py::…continuity_floor…`（F007）。Codex 回传称它是 `observe_target` 与 `observe` 的断言不一致。R6-5 动手前先读它，回传里说明两者是否相互影响，**不要为了让它通过而改它**。
6. 既有的、使用无层档案的测试：**给测试档案补上层，不得削弱检查**，并在回传里列出这些测试。

**不属于 R6：** 提供给 DeepSeek 等 provider 的 effort 参数怎么映射（路线里的 R4，需先查官方文档）。

### 5.3 决定记录（用户 2026-11-13）

| # | 决定 |
|---|---|
| **D1** | **(c)：档案用档位词（`fast / balanced / deep`），代码按角色 13 §7 的表翻译为 effort。** 理由：贴设计；三个评测夹具里的 `fast / balanced` 恰好是 §12 给阿博的值，**无需迁移，也不触发 P0 的夹具哈希刷新**。"deep"一词的歧义按 R6-2 的规则处理 |
| **D2** | **同意 §5.4 的三步，且数值不需要用户审批。** 先 schema 准入，再写数值，最后收紧为拒绝 |
| **沈墨数值** | **用户授权"合理编造"。** 由我按角色设定拟定，见 §5.5；这些值是授权拟定值，**无设计原文**，档案里加注释写明 |

### 5.4 D2 的实际路径（用户同意，无需审批）

`char_a/b/c` 要获得各自的认知层，不能"直接写数值"，需要三步，顺序不可颠倒：
1. **schema 准入**：给 `CharacterProfile` 加可选字段 `cognitive_capability_layer`（默认 `None`，不改变任何现有行为）。只准入运行时**实际消费**的子集：`hard_limits`、`compute_defaults`、`expression_constraints.explanation_depth`。`general_facets` 在 `backend/app` 里**没有消费者**，暂不准入。**[证实：对字段名的全仓搜索]**
2. **写入数值**：见 §5.5，**用户已授权，无需再审批**。写入 `char_a/b/c.yaml`（共享档案，提交首行标 `[shared-asset]`，且需在 P0 提交之后，并再次记录旧/新哈希）。
3. **收紧**：数值就位后，把"缺层用基线"改为"缺层拒绝"。

**Laya 输入只变一次：** `cognition_policy` 的 `provider_thinking_effort` 与 `reasons` 都在发给 Laya 的 `state` 里（`laya_provider.py:340`），所以**任何** effort 词汇、理由码或上限的改动都会改变 Laya 输入。因此 R6 的实现应当**一次性**完成（词汇修复 + 数值写入 + 收紧），之后重做一次 Laya 基线，而不是改三次。

### 5.5 `char_a/b/c` 认知层数值（定稿，由 R6-4 写入）

角色对应：`char_a`=林月、`char_b`=乔任、`char_c`=沈墨（`assets/characters/profiles/*.yaml` 的 `canonical_name`）。来源：角色 13 §5.1、§7、§12；规格 05 §2 的 `char_b` 包络示例。**规格明说示例数值"不是产品默认阈值"**，所以每项都标出处。

| 项 | 林月 char_a | 乔任 char_b | 沈墨 char_c |
|---|---|---|---|
| `preferred_effort` / `maximum_effort` | balanced / deep [§12 原文] | balanced / deep [§12 原文] | **fast / balanced** [§12 写"fast/balanced"，顺序按阿博"fast，最高 balanced"的同一写法解读；**用户授权拟定**] |
| `max_context_items` | 8 | 6 [规格 05 char_b 示例] | 8 [拟定] |
| `max_active_hypotheses` | 3 | 2 [同上] | 3 [拟定] |
| `max_reasoning_hops` | 2 | 1 [同上] | 2 [拟定] |
| `max_candidate_intents` | 3 | 3 [同上] | 3 [拟定] |
| `max_concurrent_goals` | 2 | 2 [同上] | 2 [拟定] |
| `planning_horizon` | short | immediate [同上] | short [拟定] |
| `confidence_ceiling_without_evidence` | 0.68 | 0.55 [同上] | **0.50** [拟定] |
| 来源说明 | §5.1 的示例层**没标角色**；它的 facets（证据辨识 .86、社会推理 .82、工作记忆 .74）与 §12 对林月的描述吻合，所以我把它归给林月，**[推断]**。**这些值恰好等于代码里的基线默认值**，所以林月采用它是零行为变化 | 规格 05 里**明确写给 `char_b` 的示例** | **整列无设计原文，用户授权"合理编造"，由我据 §12 的角色设定拟定**（理由见下）。档案里在该层上方加一行注释：`# authored 2026-11-13 under user authorization; no design source` |

**沈墨拟定理由：** §12 写沈墨"社会推理和抽象联想强；正式证据链弱"，行为要求是"识别关系压力、调解和询问，**不把情绪当事实**"。所以：
- **推理宽度**（上下文、假设数、推理跳数、候选数）与林月持平：社会推理与抽象联想强，不应比林月窄；
- **`confidence_ceiling_without_evidence` 取 0.50**：低于林月的 0.68 与乔任的 0.55，对应"正式证据链弱""不把情绪当事实"；
- **effort `fast → balanced`**：§12 原文，也是三者里最低的上限，与"不展开长链推理"一致；
- 视野 `short`，与林月同。

`compute_defaults` 里的 token 与召回数不另写，沿用各档位的默认值（`cognition_policy.py:150-153`），避免多写没人定的数。

**这些值的实际影响：** 林月只有 effort 上限由第四级 `deep` 变为 `high`（不可达，见 R6-2 第 2 点），其余为零；乔任的上限收窄为 6/2/1/3/immediate/0.55；沈墨的 effort 偏好为 `low`、上限 `medium`，置信上限 0.50。

**阿博（`char_d`）不在此列：** 它是隔离的评估夹具，`profile.yaml` 自己写着 `unresolved_fields: hard_limits、compute_defaults`（`runtime_admission: false`）。

## 六、边界与约束

### 允许修改的文件
- `backend/app/character_agent/runtime/runtime_loop.py`（R3 的世界标识处理；R6-5 的缺层检查调用点）
- `backend/app/character_agent/planning/l3_planner.py`（R8-2，且**仅** `_verification_context` 的输入来源；R6-5 的缺层检查调用点）
- `backend/app/character_agent/cognition/cognition_policy.py`（仅 R6-2）
- `backend/tests/` 下新增测试文件（命名 `test_p1_*.py`）与上述范围内既有测试的追加或最小修改（R6-2 第 6 点、R6-5 第 5 点）

### 已放行的共享文件（用户 2026-11-13 同意，仅限 R3-3，且**必须是独立提交**）
`backend/app/main.py`（`set_activation_authority` 两处：约 1917、4599）、`backend/app/population_continuity/vertical.py`（约 740、1293）、`backend/app/population_continuity/flood_vertical.py`（约 103）。只改"向运行时传入与种群侧同一个 `WorldModeProfile.world_ref`"，不改其他逻辑。提交说明首行写 `fix(character): bind activation world ref (cross-line)`，正文列出被改的调用点。

### R6 涉及的共享文件（用户 2026-11-13 已同意 D2 三步，数值无需再审批）
`backend/app/character_agent/profile/models.py`（R6-3；路径已更正）；`assets/characters/profiles/char_a.yaml`、`char_b.yaml`、`char_c.yaml`（R6-4，提交首行标 `[shared-asset]`）。**`dossiers` 不动。** 被权限分类器拦截时，**停下来问，不要换方式绕过**。

### 禁止改动（冻结接缝）
descriptor 五元组（`supported_intents / required_conditions / affordance_result.status / owner_route / target_revision_vector`）；`candidate_digest` 的四键口径（`runtime_trace_export.py:78-82`）；`floor` 不进 `digest`；`CognitionPolicy` 默认预算表；`laya_provider.py`（P0 的 source_pin 之一）。**不得夹带语义变更。**

### 跨线说明
R3 属于跨线问题（激活权威属于 Owner/种群线）。只改角色侧的世界标识来源，不动权威本体。

## 七、分支、提交与验证

- **分支：** P0 若已提交，在 `character-line/laya-completion` 头上继续；P0 未提交时，从 `4a0205cb` 开 `character-line/p1-foundation-defects`，两者之后再合并。**不得对三个受保护分支做 rebase、squash、改写或删除**（`codex/g0-b3-ingress-20261109`、`codex/g0-blockers-20261109`、`backup/pre-large-file-cleanup-20260916`）。
- **P0 与 P1 的顺序：** P0 改测试夹具、评测脚本与 pin；P1 的 R3、R8、R6-1 到 R6-3 改运行时、规划器、策略与 schema，**与 P0 不重叠，可并行**。**R6-4 改 `char_a/b/c` 档案，会改变它们在 P0 夹具里的 pin，所以 R6-4、R6-5 必须在 P0 提交之后做**；P0 未提交就停在 R6-3 并报告。
- **提交：** 每个 Task 一个提交，conventional commits；R3-1 的 RED 测试单独提交（便于核对"改动前失败"）。
- **每个阶段性提交：** 导出 `git bundle` 到 `D:\cl-laya-evidence\bundles\`。不推送，不用镜像站。
- **验证（逐节点，不是只看总数）：**
  1. 改动前后对基线 `failed-nodeids` 逐节点比较：既有通过节点**不得**变失败，已记录失败的名称与签名不变；
  2. 先跑新增与相关测试文件，再从仓库根按 P0 §二的启动方式跑全量（`PYTHONUTF8=1`，不加 `-I`）；
  3. 全量结果与基线对比，**新增失败必须为 0**；
  4. 先写测试看它失败，再改代码看它通过，两次输出都要贴进回传。

## 八、回传要求

Codex 回传：
1. 每个 Task 的提交哈希与 bundle 路径；
2. R3-1、R8-1 的**改动前**失败输出，与改动后的通过输出；
3. R8-1 的结论："复现 / 未复现"，附压缩预算下的裁剪元数据；
4. 全量逐节点对比结果（新增失败数、状态变化的节点清单）；
5. §二到§五里所有 **[未核实]** 项的结论，以及与本文不一致的地方（我会据此改文档）；
6. R3-3 接线后全量对比里**状态变化的节点清单与原因**（若有）；
7. **R6 的前后对照：** 对 `char_a`、`char_b`、`char_c` 各取一个真实回合，打印改动前、R6-2 后、R6-4 后的 `cognition_policy`（`provider_thinking_effort`、`reasons`、`policy_digest`）与 `capability_envelope.cognitive_limits`。这些会改变发给 Laya 的输入，**我据此决定何时重做 Laya 基线**；
8. R6-5 的异常是否走到 `cognition_unavailable` 的既有路径，以及与 F007 的关系。

我据原始输出核验，不据转述。
