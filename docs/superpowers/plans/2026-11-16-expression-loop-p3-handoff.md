# 交接提示词：表达闭环 P3（出声 + 接收方资格 + B 方案接缝段落）

> **2026-11-18 状态：`implemented / offline-verified / full-product-unverified`。** P3 按[收口报告](D:/cl-laya/docs/character-agent/expression-loop-p3-closeout-20261117.md)完成代码与离线验收，不重复执行本交接。末尾“不要进入 S1/N1”仅描述 P3 当轮停点；本次已授权承接 typed 规格/计划，见 [两阶段实施计划](2026-11-18-laya-typed-cognition-implementation-plan.md)，尚未授权在本次文档轮实现产品代码。

- 日期：2026-11-16
- 交给：Codex 新线程。**自主展开、自主核验，只在末尾回传一次；不要一步一确认。**
- 合同依据：`docs/superpowers/specs/2026-11-15-character-agent-expression-loop-spec.md`（E7、A4、A5、A6、I4）。规格是唯一合同，冲突以规格为准；发现冲突要报告，不要自行改规格。
- 前序：P1 `7901619c`、R0 `c284251a`、P2 `8415bfde`、出口保护 `2e7db7e1` + 文档 `025cd6fe`。P1–P2 前置门已满足。
- 工作树 `D:\cl-laya`，分支 `character-line/expression-loop`，HEAD `025cd6fe`。受保护分支与 `character-line/speech-io` 不得改动；不推送；每个提交导出 `git bundle` 到 `D:\cl-laya-evidence\bundles\`。
- 环境：Python `D:\cl-laya-env\Scripts\python.exe`，从仓库根，`PYTHONUTF8=1`，`PYTHONPATH=D:\cl-laya\backend;D:\cl-laya`，`-c backend/pyproject.toml --rootdir=backend`，**不加 `-I`**。临时 worktree 放 `D:\cl-w-*`，用完自删；被权限分类器拦住就列出路径，不绕过。D 盘剩余约 39 GB。
- 证据目录（新建）：`D:\cl-laya-evidence\expression-p3-20261116\`。

## 一、已查明的事实（我读过代码；不必重新论证，但可抽查）

1. **说话目前不给任何听者产生 percept。** `main.py` 的 `_handle_character_agent_speech_action`（约 `:7534`）只做 `tts.synthesize` → `DialogueResponse` → `record_dialogue_response`，没有任何 `CharacterPerceivedEvent` 生成。玩家对角色说话会走 `_dialogue_submit_to_character_perceived_event`（约 `:7609`，`perceived_summary` 是 `'{actor}对你说："{content}"'`），但角色说话没有对应的对向通路。
2. **扇出语义**：`services/per_character_percept_filter.py` 的 `filter_candidate_for_actor` 只对 `visual` 用 `source_actor_id`，其他通道要求 `target_actor_id == actor_id`。生产调用默认 `distance_m=0`、`is_facing_target=True`（线 1 旧结论）。规格 E7 要求**本阶段不改扇出路由**。
3. **没有"关系档位"字段。** 全仓无 `relationship_tier`/`relation_tier`。可用的是 `dynamic_state.trust`（0–1，默认 0）、`cognition_delta.trust_baseline`（默认 0.5）、`social_memory` 的 `trust_baseline`。规格 E7 写"取不到用无限制并在证据里标 `unknown`"。
4. **无目标 `speak_public`**：P2 起 `target_actor_id` 为空串。接收方必须从受众集合解析。
5. **TTS stub 可用**：`tts_service.synthesize` 在 `tts_mode == "stub"` 时返回 `DialogueAudio`（`contract=tts_audio.v1`, `mode=stub`）；设 `TTS_REQUIRE_REAL=1` 会抛错。**本任务只用 stub，不联网。**
6. **`information_eligibility` 不能挂在 descriptor 上**：`_candidate_records` 只按名取键，descriptor 的新字段进不了 candidate record，也进不了 `candidate_digest`（P1 [证实]）。

## 二、用户已定的决定（不要回来问）

- **D1 资格函数一份、两处调用。** 新增纯函数 `information_eligibility(actor, receiver, situation)`：
  - 调用点一：交流目录投影时（决定某个听者能否成为候选的目标）。
  - 调用点二：percept 生成时（决定该听者能否收到）。
  - 两处调用同一个函数，不复制判断逻辑。
- **D2 资格判据**：同场景实例与修订、双方存活、听者可见或在场的既有证据。不得自行发明新档位枚举或新档案字段。
- **D2b 关系判据（2026-11-16 预检后修订，取代原"用 dynamic_state.trust"）**：
  - **不用** `dynamic_state.affect_state.trust`——它是整体情绪分量，没有实体维度，不能表示"对某位听者的信任"。
  - **用** `CharacterSocialMemoryRecord.trust_baseline`（`character_agent/models/social_memory.py:12`，带 `entity_id`，是"说话者对某实体"的信任）。
  - **阈值用档案既有字段** `conversation_personality_layer.trust_threshold_for_private_talk`（`profile/models.py:147`；实际值 char_a `0.66`、char_b `0.77`、char_c `0.38`）。**不得自创阈值或新字段。**
  - 仅 `speak_private` 做该比较：`trust_baseline < trust_threshold_for_private_talk` → 不合格，原因码 `relation_threshold_unmet`。
  - 说话者对该听者**没有** social memory 记录 → 按规格 E7 返回"无限制"，证据里标 `relation_tier: "unknown"`，原因码 `relation_unknown`。
  - `share_info` 不复用 `trust_threshold_for_private_talk`。该字段只约束私聊意愿，不能代表具体信息的披露权限。本阶段生产 `share_info` 保持泛模板，不接入具体事实正文；接收方仍必须满足场景、修订、存活及可见/在场资格。后续接入具体信息时，必须根据该信息的披露条件判断接收资格，关系信任可作为条件之一；该判断应发生在台词进入 TTS 之前，不能仅通过不生成 percept 来阻止披露。此处不构成敏感信息保护已完成的证明。`withhold` / `speak_public` 同样不套用私聊关系门槛；不能通过更换意图绕过未来的信息披露条件。理由写进 findings。
- **D3 无目标 `speak_public` 的接收方 = 同场景、资格合格的全部非自身角色**（不是取一个）。逐个产生 percept；数量设上限（配置项，默认 4，范围 1–8），超出按 `target_ref` 排序截断并记录原因码。**这是产品决定，已定。**
- **D3b `config.py` 允许最小改动（2026-11-16 用户批准）**：只允许新增这一个接收方上限字段及其环境变量读取（命名沿用既有习惯，如 `CHARACTER_SPEECH_RECEIVER_LIMIT`），不许顺手改其他配置。提交说明必须写明理由。这是 P1 之后第二次动 `config.py`，同样要单列。
- **D4 扇出路由不改。** 仍然只给"解析出的接收方"产生 percept，不改成广播。
- **D5 不做**：不接真实 TTS 提供方、不改角色档案、不新建 Owner、不动动作底座、不写 B 方案的代码 TODO（B 只写规格段落，见 G5）。

## 三、交付物

### G1 `information_eligibility` 纯函数
- 放 `backend/app/character_agent/expression/information_eligibility.py`（与 composer 同层）。
- 纯函数、确定性、不读时钟、不写状态、不联网。输入只含资格判据所需事实，不得传入原始感知正文。
- 返回结构化结果：`eligible`、`reason_code`、`relation_tier`（值或 `"unknown"`）、`evidence_refs`。
- 强约束：**不得把资格判断写成"默认全放行"**；前提缺失时必须显式返回 `unknown` 并让调用方按 D2 处理。

### G2 目录侧接入（调用点一）
- 交流目录投影时过滤掉资格不合格的听者，不合格不得生成条目。
- `information_eligibility` 的结果**不进 descriptor 顶层字段**（会丢），只用于过滤；如需要留痕，写进既有的 `source_refs` 或日志，不新增 descriptor 键。
- 哨兵：资格全合格时，交流候选与 P2 现状逐字节一致（固定 UUID）。

### G3 percept 生成（调用点二）+ 出声链路
1. 选中交流意图、台词经出口检查通过、TTS 产出 `DialogueAudio`（stub）后，为每个合格接收方生成 `CharacterPerceivedEvent`（`percept_channel="auditory"`，`source_actor_id`=说话者，`target_actor_id`=接收方，`source_ref_lineage` 带说话动作 id），并走**既有** `character_perceived_input_service` / `record_character_perceived_event` 通路，不新建公开 `/ws` 消息。
2. `perceived_summary` 用与玩家对角色说话对称的形态（`'{说话者}对你说："{台词}"'`），**台词必须已经过出口检查**，不得把 `interpreted_summary` 或诊断写进去。
3. 无目标 `speak_public` 按 D3 解析接收方；有目标 `speak_private`/`share_info`/`withhold` 的接收方是该目标（`withhold` 也产生 percept？**行为待定，见 G4**）。

### G4 `withhold` 的语义（先查再定，不要猜）
`withhold` 在 P2 里会产出一句"这件事我暂时不能告诉你。"。请先判断：这句话是否应该作为 percept 发给听者（即"听者听到了对方拒绝"），还是不应产生任何 percept。**给出你的推荐与理由，写进 findings；除非推荐明显唯一，否则按"产生 percept"实现并在回传里标出这是可改的决定。**

### G5 B 方案（信息传播 Owner）接缝段落
写进 `docs/character-agent/expression-loop-findings.md`：信息传播 Owner 的接缝（谁声明、谁结算、资格如何成为 Owner 输入、口头信息与既有 `social_spatial_owner` 的关系）。**只写规格段落，不写代码、不写 TODO。**

### G6 证据（规格 E8 / A6）
固定 UUID，每角色一次成功回合，证据 JSON 含：`universe`、`presented`、`pruned`、`diagnostics`、`chosen`、`probabilities`、`utterance`、`utterance_template_id`、`tts_digest`（`DialogueAudio` 的稳定摘要）、`receiver_percept_present`、`eligibility`。重跑两次 hash 相同。

## 四、自证清单（原始输出都要保存，RED 与 GREEN 都要有）

1. 一次完整链路：选意图 → 台词 → 出口检查 → stub 音频 → 接收方 percept 存在；保存 `tts_digest` 与 percept 摘要。
2. **资格不满足的四种情形各一个测试**（规格 A5）：不同场景、未存活、既不可见也无在场证据、真实关系值低于私聊阈值，断言**不产生** percept。另测关系未知：其他资格满足时**产生** percept，证据标 `relation_tier: "unknown"`、`relation_unknown`。不得把关系未知当作其他资格默认通过，也不得造不存在的档位字段。
3. 合格时产生、不合格时不产生，两条路径都有测试。
4. 固定 UUID 重跑两次，证据 JSON hash 相同。
5. 接收方数量上限（D3）：1 人、正好上限、超出上限三种情况各一个测试，记录截断原因码。
6. 出口检查仍在最接近 TTS 的位置，且**percept 里的台词与 TTS 收到的台词完全相同**（不允许两条路径各算一次台词）。
7. 全量逐节点对比：无新增失败；6 个既有失败保持（Task45、F064、calibration_preclosure、ws_protocol、缺 tokenizers、Task8 Godot）。
8. `main.py`/`services/` 若有新增改动，提交说明写明理由。

## 五、全局约束与停止条件

- 允许改的范围：`backend/app/character_agent/{execution,planning,expression,gateway}/`、`backend/app/services/`、`assets/dialogue/`、`backend/tests/test_expression_loop_*.py`、`docs/character-agent/`，加 `main.py` 最小接线。超出先停。
- 测试不访问真实网络、不读密钥；结论只写 [证实]/[未核实]；不得编造行号、行为或测试结果；被权限分类器拦截时停下如实报告。
- **停止条件**：①需要改 descriptor 五元组、`candidate_digest` 口径或 `CharacterExecutionContract` 字段；②需要新增公开 `/ws` 消息（G3 若必须新增，先停并向用户说明为什么既有通路不够）；③需要改既有测试；④需要新增第三方依赖；⑤规格与代码不一致（尤其是 E7 的"关系档位"与代码里不存在该字段这一处，必须报告而不是造字段）；⑥磁盘写满或环境异常；⑦发现必须改扇出路由（与 D4 冲突）：停下报告。

## 六、回传格式（一次）

1. 提交哈希与 bundle 路径。
2. 三、四两节逐条结果，附证据路径与原始输出片段（RED、GREEN）。
3. **G4 `withhold` 的推荐与理由**。
4. **没有被真实验证的部分**（单列）：真实 Laya、真实 TTS 与音频（只有 stub）、角色个性化风格（三角色同意图台词是否仍完全相同）、真实事实文本、动作底座恢复动作、交互式引擎表现。
5. 所有 [未核实] 项。
6. **表达闭环 P1–P3 是否可宣布收口**的一句话结论；若不能，列出剩余项。

**P3 完成后停下，不要进入 S1/N1，也不要动音色管理。**
