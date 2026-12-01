# 交接提示词：玩家控制角色垂直切片（suggestion 合同 + 触觉投影 + 微表现 consumer）

- 日期：2026-11-19
- 交给：Codex 实施线程。**自主展开、自主核验，只在末尾回传一次；不要一步一确认。**
- 性质：**实施 + 自证。** 合同依据是 `docs/character-agent/` 下的当前文档，不是 `docs/superpowers/` 里的历史 handoff。
- 合同真源：`docs/character-agent/design/fast-thinking-chain.md` §7.1、§7.2、§14；实施载体：`docs/character-agent/plans/fast-thinking-chain-implementation.md` Task 6（本任务只做 Task 6 中与玩家/微表现相关的部分，**不做**其余 Task）。
- 需求索引：`docs/character-agent/requirements/thread-design-requirements.md` R12–R14（已追加 2026-11-19 补充）。
- 产品代码仓库：`D:/cl-laya`。**开工前必读该仓库 `AGENTS.md`**，并按 §四的 Step 0 处理分支与工作区。

## 一、已核实的现状（我读过代码；可抽查，不必重新论证）

### 分支
- `character-line/laya-completion` = `96fc7a1d`；`character-line/expression-loop` = `ed1e840f`。
- 后者是前者的**直接后继**（`laya-completion` 是 `expression-loop` 的祖先，独有提交 0 个），可**纯快进**，不产生合并提交。
- `laya-completion` 当前没有被任何 worktree 占用。

### 三处缺口的代码事实
1. **suggestion 是单向的。** 后端只有 `runtime_loop.drain_suggestion_packets`（约 `:3623`）与 `main._as_character_agent_suggestion_envelopes`（约 `:8122`）下发；**没有 accept/reject/expire 处理**。`cognition_coordinator.accept_suggestion`（约 `:300`）是"认知提供方结果接纳"，**不是玩家接受**，不要把它当现成实现。Godot 侧 `character_agent_suggestion` **零命中**，无消费端。模型：`backend/app/models/character_agent_runtime.py` 的 `CharacterSuggestionPacket`，`control_mode` 字段被类型限定为 `player_priority_assisted`。
2. **触觉链路止于角色私有。** `backend/app/services/candidate_percept_service.py:116-124` 把 `olfactory_fact`/`thermal_fact`/`tactile_fact` 映射为对应 `percept_channel`；`backend/tests/test_visual_fact_pipeline.py:499` 证明触觉 fact 进入 actor-private 输入。**没有任何把 percept 呈现给玩家的位置。** Godot 中 `olfactory/tactile/thermal` 只出现在发射端（`scripts/phase0/MainDemoController.gd:416-423`，固定参数演示）。
3. **微表现只有生成、没有消费。** `backend/app/character_agent/execution/l4_executor.py:860` 的 `_micro_expression_plan` 产出 `brow_tension`/`eye_narrow`/`lip_press`/`neutral_hold`，在 `:447-454` 组装、写入执行计划的两处（`:480-481`、`:539-540`）。**仓库内无任何消费者**（`micro:` 前缀与 `micro_expression_plan` 在 `l4_executor.py` 之外零命中）。所以"玩家可关闭自动小动作"目前**无对象可关**。

### 可用的 Godot 接口（供你接线时优先复用，路径相对 `D:/cl-laya`）
- `scripts/character/CharacterPresentationAdapter.gd`：`apply_presentation_input(input: Dictionary) -> Dictionary`、`play_semantic_action(...) -> Dictionary`、`play_qualified_profile(...)`。
- `scripts/character/ActorActionArbiter.gd`：`static func resolve(physics_tick, leases, actions, runtime) -> Dictionary`。
- `scripts/character/CharacterControlMode.gd`（`human_controlled`/`agent_controlled`/`program_controlled`）、`HumanControllerAdapter.gd`、`AgentControllerAdapter.gd`。
- `scripts/ui/CharacterObserverPanel.gd`（显示"看到了什么"与 `perception_summary`）——**[未核实]：这是导演/观测面板，未必是玩家 UI。你要先确认玩家端到底是哪个节点/场景，再决定触觉提示挂在哪。**

## 二、本任务范围（只做这三件事）

### S1 suggestion 的玩家侧合同
1. 定义终态：`accepted` / `rejected` / `expired` / `superseded`，含幂等键（建议由 `causation_id` + 玩家会话 + suggestion 版本构成，具体由你定并写明理由）。
2. **拒绝、过期、被取代：零副作用**——不产生命令、不产生语音、不写状态。接受：仍走原 L3/L4 与 owner 回执，**suggestion 自身不能直接变成命令**（规格 §7.2）。
3. **不得把 suggestion 的接受记录成玩家已下达的命令**；两者在证据上必须可区分。
4. 重复接受幂等；超过 expiry 的接受必须被拒并返回原因码。
5. 若必须新增公开 `/ws` 消息：按线 1 约定**带 pydantic 模型**，并在回传里单列；先确认能否复用既有 `character_agent_execution`/确认通路（我不确定 Godot 侧发送路径，`[未核实]`，你先查）。

### S2 触觉 percept 的玩家投影（只做触觉一路）
1. 新增一条"角色可感知 → 玩家可接收"的投影，**字段白名单**：只投该角色实际感知到的强度档与可知性；`unknown` 保持 `unknown`，不得转成默认值或 0。
2. **不投**：对象/角色 ref、证据 ref、全局事实、其它角色私有状态、任何世界 truth。
3. 无 percept、权限不足、过期：**不显示任何东西**（不是显示"无"）。
4. 呈现媒介本切片只做**屏幕提示**；空间音效与手柄震动写成合同字段但**不实现**。
5. 嗅觉、热觉、味觉**不在本项范围**；味觉通道本身仍缺，不要顺手补。

### S3 微表现 consumer + 偏好门控
1. 让 `micro_expression_plan` 从产生端进入本地面部表情或动作/动画适配器，**实际驱动已绑定资源**，并回传 `started` / `completed` / `interrupted` / `suppressed` / `unsupported`。
2. 缺消费端、资源未绑定、引擎不支持时**不得报告成功**。
3. Godot 至少完成**一个可观察的微表情**垂直切片（例如 `brow_tension` 触发一个可见的面部/姿态变化），并留下运行证据。
4. 以上接通后，再接玩家偏好门控：关闭时断言 consumer 不再收到该条目、未开始的条目被取消；**身体事实、受击、正式 gameplay action、玩家主动命令仍然有效**。"关闭自动表现"不得等于"停止生成身体状态"。
5. 偏好粒度、默认值、settings owner 与持久化位置**仍未冻结**——你可以提出建议，但**不得自行把某个存储位置写成既定合同**；在回传里单列为需要用户决定的点。

## 三、全局约束

- **AGENTS.md 优先。** 尤其：改持久化事件类型/字段前先列出 reader；未知不转默认；不要加分层兜底与"just in case"分支；不要在没要求时扩大范围。
- **不改既有测试**。确需改先停并报告。新测试放 `backend/tests/test_*` 新建文件。
- **不改角色档案**（`assets/characters/profiles|dossiers`）。确需改时首行标 `[shared-asset]` 并单独提交。
- **不新增第三方依赖。** 测试不访问真实网络、不读密钥。
- **不碰受保护分支**：`codex/g0-b3-ingress-20261109`、`codex/g0-blockers-20260916`（实为 `backup/pre-large-file-cleanup-20260916`）与 `codex/g0-blockers-20261109`。不推送。
- **不删、不改、不重置**工作区里已有的 9 个未提交 `docs/10月分析/` 修改（它们是用户的文档改动）。
- 每个提交后导出 `git bundle` 到 `D:/cl-laya-evidence/bundles/`。
- 结论只写 `[证实]` / `[未核实]`；不得编造行号、行为或测试结果。被权限分类器拦截时停下如实报告，不换方式绕过。
- **验收分层，不许混称**：合同测试 ≠ focused 测试 ≠ Godot 运行证据 ≠ 真实模型/音频。Godot 没有运行证据就写"静态/未验证"。

## 四、Step 0：分支与工作区（先做，做完在回传里报告结果）

1. `git -C D:/cl-laya status --short`，记录当前改动（预期 9 个 `docs/10月分析/` 文件）；**确认它们与两个分支的共同祖先一致**（我已核过两分支上这些文件 blob 相同，但你仍要自己确认一次）。
2. 若快进安全（`git merge-base --is-ancestor character-line/laya-completion character-line/expression-loop` 为真），执行：
   `git -C D:/cl-laya branch -f character-line/laya-completion character-line/expression-loop`
   然后在 `character-line/laya-completion` 上工作。
3. `character-line/expression-loop` **保留不删**（用户未定是否删除）；不要对它做任何改写。
4. 若快进不安全或工作区状态与预期不符：**停下报告**，不要自行解决。
5. 记录基线：`python -m pytest -q` 全量结果或目标仓库要求的等价命令，保存原始输出（`AGENTS.md` 指定 `python -m pytest -v`）。

## 五、自证清单（逐条给原始输出）

1. **RED**：S1/S2/S3 每一项先写失败测试并保存原始输出。
2. **GREEN**：通过后的原始输出。
3. S1：四态状态机测试（accepted/rejected/expired/superseded 各一）+ 幂等 + 超期拒绝 + "拒绝零副作用"（断言无命令、无语音、无状态写入）。
4. S2：字段白名单测试——对每个**被禁字段**写断言（refs、全局事实、他人状态）；`unknown` 保持 `unknown`；无 percept / 权限不足 / 过期三种情形都不显示。
5. S3：consumer 回执五种状态各一；资源未绑定/引擎不支持时**不报成功**；偏好关闭时 consumer 收不到、未开始条目被取消、身体事实与正式动作仍有效。
6. **Godot 运行证据**：至少一个可观察微表情；记录场景、节点、触发输入、运行日志或截图路径。**没有就跑不了，写"未验证"，不要用离线桩冒充。**
7. 受影响回归：`backend/tests/test_visual_fact_pipeline.py`、`test_expression_loop_exit_guard.py`、`test_expression_loop_speech.py`、`test_character_execution_contract.py`、`test_character_agent_l4_execution.py`（按需增补），以及目标仓库要求的全量。
8. 全量结果与基线逐节点比较：无新增失败；已存在的失败必须同名同因，列出清单。

## 六、停止条件（碰到就停，回传说明）

1. 需要新增公开 `/ws` 消息，而既有通路不足以承载。
2. 需要改既有测试、角色档案或持久化事件 schema。
3. 需要改 descriptor 五元组、`candidate_digest` 口径或 `CharacterExecutionContract` 字段。
4. 玩家端 UI 归属无法确认（`CharacterObserverPanel` 是否玩家可见）。
5. Godot 无法运行或没有 MCP，导致运行证据不可得——**停下并报告，不要改用静态断言冒充**。
6. 需要新增第三方依赖。
7. 磁盘写满或环境异常导致结果不可信。
8. **发现文档与代码不一致**：报差异，不要按自己理解改文档。

## 七、回传格式（一次）

1. Step 0 的执行结果：分支快进是否完成、前后 SHA、工作区状态、基线数字。
2. 提交哈希与 bundle 路径。
3. S1/S2/S3 逐条结果，附证据路径与原始输出片段（RED 与 GREEN 都要）。
4. **Godot 运行证据单独成节**：跑到了什么、怎么触发、日志/截图在哪；没跑成就写"未验证 + 原因"。
5. 全量逐节点对比结果（新增失败、缺失节点、状态变化，空也要写）。
6. **需要用户决定**的点：偏好粒度/默认值/settings owner、UI 归属、以及你在实现中发现的其它合同空白。
7. 所有 `[未核实]` 项。
8. 明确列出**没有被真实验证的部分**（真实 TTS/音频、真实模型、UE、玩家主观体验等）。

**为本任务新增的文档改动只有**：若你在实现中发现与 `docs/character-agent/` 文档不一致，**只报告，不改文档**；文档更新由我统一处理。
