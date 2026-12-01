# 规格：角色表达闭环 v1（交流候选 → 台词 → 出声 → 接收方资格）

- 日期：2026-11-15
- 状态：**2026-11-18 对账：P1–P3 已有代码与离线收口记录；完整产品验收仍未完成。** 历史 P1/E3/P2/P3 阶段状态不再代表当前进度；依据 [P3 收口报告](D:/cl-laya/docs/character-agent/expression-loop-p3-closeout-20261117.md)，真实音频/引擎、个性化风格、事实披露及恢复边界仍按各自证据验收。本次仅更新状态，不补造运行证据。
- 性质：规格（合同与验收），不是实施记录，也不是任务清单（任务在配套 plan 里）。
- 所属线：线 1（角色智能体与 Laya）。
- 上级路线：[总路线](../roadmap/completion.md)
- 配套计划：[表达闭环执行计划](../plans/expression-loop-implementation.md)

证据标记：**[证实]** 我读过代码或原始文件；**[推断]** 我的判断；**[未核实]** 由 Codex 查明后才可依赖。

---

## 一、要解决的问题

三个角色在所有已测事件里**没有出现过任何交流类候选**（speak_public / speak_private / share_info / withhold），而角色设定的核心就是说话。这意味着 `communication` 技能族在运行时完全无效，Laya 实际只在"观察 / 移动 / 自保"里选。

已查清**三个**叠加原因 [证实，我读过 l3_planner.py 与 model_provider.py]：

1. **目标目录无人声明交流意图**：`share_info`、`speak_private`、`withhold` 属 `target_required`（`l3_planner.py:428-432` 集合），需要目标目录条目声明 `supported_intents`；后端三种构造器（社交 `execution/social_target_catalog.py:77`、战斗 `combat_target_catalog.py:57`、ESM 对象 `esm_service.py:1125`）都没有声明交流类。
2. **排序 + 截断**：候选上限 3（`cognitive_limits.max_candidate_intents` 默认 3）；排序为 observe(0) → self_protect(1) → 有目标无诊断(2) → 其余(3)，同档按 `candidate_id` 字母序（`l3_planner.py:520-535`）；截断在 `l3_planner.py:282-285`。
3. **机会门槛的来源把上限压死**：`speak_public` 需要 `opportunity_level ∈ {medium, high}`（`l3_planner.py:1589-1590`），而 `opportunity_level` 在 `gateway/model_provider.py:566` 只在"最近有世界变化"或"有司命催化"时为 `medium`，否则 `low`；`elevated` 警戒只做一次 `low→medium` 提升（`:567-568`）。**第三个原因是我在本规格写作时才查到的，此前遗漏。**

即使候选进来，还有两条断点：

4. **台词来源未核实**：说话意图的 `content` 取自 `interpretation.interpreted_summary`，或 `speech_state.utterance_request`，再兜底到 `expected_observation["summary"]`。Laya 只选"说哪类话"。若台词最终来自内部摘要，TTS 会念出内部文字——**这是产品级缺陷，不只是缺口**。
5. **接收方"资格"没实现**：`per_character_percept_filter` 不使用角色档案；距离在生产调用里默认 0（`main.py` 传的 context 只有 `is_facing_target` 与 `now_ts`）。用户已定：角色不是"听"，而是按**设定与情况条件的信息筛选**获得信息。

## 二、目标（验收层面）

一次成功后必须能证明：

| # | 可证伪的验收项 |
|---|---|
| A1 | 三个角色（林月、乔任、沈墨）各自至少在一个真实回合里出现 ≥1 个交流类候选，且该候选在 `presented` 里（不是只在 `universe` 或 `pruned`） |
| A2 | 至少一次 Laya 真实选择交流类意图；若未选中，证据必须记录其概率与未选中原因，不得静默跳过 |
| A3 | 选中后的契约能走到说话执行路径，产生一句**人可读**的台词；台词**不含任何内部标记**（见 §四 E6 的禁止串表） |
| A4 | 台词能经 TTS 服务产生音频（用 stub 或假适配器即可，不要求真实提供方） |
| A5 | 接收方在资格满足时获得 percept，资格不满足时**不**获得；两种情况都有测试 |
| A6 | 上述全部可用固定 UUID 复现：重跑两次，证据 JSON 的 hash 相同 |
| A7 | 全量测试逐节点对比，**无新增失败**；原有 6 个早已失败项保持失败 |

## 三、不变量（违反即停）

| # | 不变量 |
|---|---|
| I1 | 冻结 seam 不变：descriptor 五元组、`candidate_digest` 四键口径、floor 不进 digest。**新增 descriptor 字段不算破坏五元组，但必须证明既有消费者忽略未知字段**；若必须改五元组，停下问 |
| I2 | **无交流候选时，呈现集合与摘要逐字节不变**（哨兵测试：一个完全没有交流候选的事件，改前改后 `candidate_digest` 与 `presented` 完全一致） |
| I3 | Laya 的 wire 只依赖既有字段；不得为了让 Laya"更容易选说话"而在 `instructions` 里夹带倾向性措辞 |
| I4 | 说话本阶段**不做世界事实结算**（用户已定 C）；不新建 Owner；信息传播 Owner（B）留给后续 |
| I5 | 角色档案（`assets/characters/profiles|dossiers`）不改；确需改时提交首行标 `[shared-asset]` 并单独提交 |
| I6 | 不把内部诊断、认知兜底原因、provider 元数据当成台词素材发送给 TTS |
| I7 | 不改既有测试；确需改时先问 |

## 四、决定（Codex 按此实现，不再逐条回来问）

### E1 交流目标的声明归属
**角色侧**新建 `character_agent/execution/communication_target_catalog.py`，从现有社交目录相同的证据源（空间 scope、可见性、存活、场景实例与修订一致）派生，只声明 `supported_intents ∈ {speak_private, share_info, withhold}`，`owner_route = "character_expression_dispatch"`，`affordance_result.status = "available"`。
- 不新建 Owner；不做世界事实结算；能力只表示"该接收方有资格获得信息"（E7 定义资格）。
- 复用社交目录已有的过滤条件，**不复制一份判断逻辑**：把共用的准入判断抽成同一函数，两处调用；若抽取会改动社交目录行为，停下问。

### E2 合同与摘要
五元组不变。新增字段（如 `information_eligibility`）放在 descriptor 内部，属于可忽略的扩展。必须扩合同测试：断言既有消费者在遇到新字段时行为不变。

### E3 候选供给
- **全局排序与默认上限都不改。**
- 新增"交流保留位"：在 observe / self_protect 之后、其余 targeted 记录之前，为 `communication` 动作族保留至多 `communication_candidate_reservation` 个名额（配置项，默认 `1`，范围 0–2）。实现位置在 `_candidate_records` 的排序与 `CandidateCompiler.compile` 的截断之间，且不改变其他条目的相对顺序。
- 无交流候选时：**逐字节无变化**（I2）。
- **【2026-11-16 修订，P1 核验发现缺陷后补】越过上限时的优先级（硬规则）：**
  1. `observe`、`self_protect`（"安全地板"）只要在 universe 里且未被 affordance 阻断，**任何情况下都不得被保留位挤掉**，与保留数配置无关。
  2. 实际保留数 = `min(配置值, max_count − 安全地板候选数)`，下限 0。上限太小放不下时，保留位自动让位，宁可没有交流候选也不丢地板。该钳制必须在 `CandidateCompiler.compile` 内部完成，不能只靠配置范围（0–2）兜底，因为 `compile` 的参数可被直接调用。
  3. 保留位只对交流目录产生的候选（`owner_route=character_expression_dispatch`）生效；无目标 `speak_public` 不享有保留位（P1 已定，用户知情）。
  4. 验收：`max_candidate_intents=3`、保留数 5/2/1/0、universe 含 observe+self_protect+多个交流候选 → presented 必含 observe 与 self_protect；上限 1 时 presented 只有 observe。

### E4 `speak_public` 的机会门槛
- **【2026-11-16 用户决定（选 A），取代原文】** 不动任何 `opportunity_level` 生产点，也不动 `interpretation.opportunity_level`。原文"在唯一生产点修正机会来源"作废：P1 查明生产点至少四类（真实 L2 输出、离线桩 `model_provider.py:566`、连续性兜底固定 `low`、`l4_adapter`/`writeback_policy` 写死 `low`），不存在唯一生产点。
- 现行规则：`_generate_candidates` 里 `speak_public` 的放行条件 = 原 `opportunity_level ∈ {medium, high}` **或** 交流目录已为该角色声明至少一个受众（可见、同场景、存活的非自身角色，由 E1 共用准入判断得出）。这是**唯一**的受众门槛位置，对真实 L2、离线桩、连续性兜底都生效；无受众时行为不变（I2）。
- 证据里记录改前改后的 `opportunity_level` 分布（P1 已记录：三角色均为 `low`，无变化）。

### E5 台词来源
- **禁止**把 `interpreted_summary`、`speech_state.utterance_request`、`expected_observation["summary"]` 直接当台词发送（现状兜底链在 `l4_adapter.py:716-750`、`l4_executor.py:876-971`，[证实，接受核查回传]）。
- 新增 `character_agent/expression/utterance_composer.py`：输入意图 + 感知事实 + 角色表达风格，输出一句台词。**确定性**，不调用任何模型。
- 模板存 `assets/dialogue/utterance_templates.example.yaml`，契约名 `utterance_templates.v1`，字段：`template_id`、`intent`、`language`、`body`（带具名占位）、`required_facts`、`status`。Codex 只写中性的示例模板（≤ 8 条），`status: example`，实际文字由用户审阅。
- `share_info` 最低信息线：至少传达一项具体、对接收者有用且能追溯到角色已感知/已提交/获准使用证据的信息，回答发生了什么、在哪里、针对谁、当前状态、风险或需要之一。泛化占位句如“我有一件事要告诉你”不合格。推断必须标明不确定性，不能说成已确认事实；内容还须通过受众、隐私与时效检查。
- 失败语义：`share_info` 无符合条件的信息或所需事实缺失时拒绝该候选内容，允许改选其他合法意图或沉默；不得降级到空泛模板。其他模板意图可按各自合同使用更泛模板；连合法模板都没有则拒绝并记录原因码。

### E6 无事实不编造 + 内部标记禁止
- 模板只能引用 `required_facts` 里列出的感知事实字段；字段缺失即不可用。
- 台词发生前做一次出口检查：命中禁止串表即拒绝。禁止串表至少含：`cognition_unavailable`、`continuity_floor`、`diagnostic`、`fallback`、`truncated`、`unknown`、`None`、`观察`/`observe` 之类内部意图名作为整句主干。表放常量模块，测试锁定。

### E7 接收方资格
- 新增 `information_eligibility(actor, receiver, situation)` 纯函数：同场景、存活、可见/在场、关系档位（从既有档案字段取，取不到用"无限制"并在证据里标 `unknown`）。
- 本阶段**不改扇出路由**（仍为 `targeted_actor_only`），只是把"资格"作为目录条目与 percept 生成的条件；把 B（信息传播 Owner）的接缝写成规格文档段落，**不写代码 TODO 注释**。

### E8 证据与可复现
固定 UUID；每角色一次成功回合；证据 JSON 含：`universe`、`presented`、`pruned`、`diagnostics`、`chosen`、`probabilities`、`utterance`、`utterance_template_id`、`tts_digest`、`receiver_percept_present`、`eligibility`。重跑两次 hash 相同。

## 五、验收方法（Codex 自证）

1. 三个角色各跑一次，产出 §四 E8 的证据 JSON，归档到 `D:\cl-laya-evidence\expression-loop-<日期>\`。
2. 哨兵测试：无交流候选事件，改前改后 `presented` 与 `candidate_digest` 逐字节一致（先跑改前，存 hash，再跑改后比较）。
3. 全量 `backend/tests` 逐节点对比基线：无新增失败。
4. 每个新增行为都有 RED 与 GREEN 原始输出。
5. 回传里单列"没有被真实验证的部分"。假 provider 通过不等于真实可用。

## 六、不在本规格内

- 信息传播 Owner（B 方案）。
- score/noul 合同统一位于[快慢思考总体规格 §10.1–10.5](fast-thinking-chain.md)，实施拆分见[typed cognition 子计划](../plans/typed-cognition-implementation.md)：S1 改为情境评价，首批为 S4 动态状态/N1 信念。相关非语音任务可独立推进，不等待完整音频/引擎验收；表达 consumer 必须复用本规格的内容、时效和接收边界。typed consumer 仍 planned，不是 P3 已实现内容。
- 音色管理 / 复刻 / 设计（SPEECH-IO 第二阶段，已暂停）。
- 概率性失误、高阶记忆结构化、ThoughtMode、学习、口癖快路径、流式 TTS 取消。
- Godot 端麦克风采集与 UE 侧接入。

被动短声/自动应声和过渡态言语族的新增设计合同见[快慢思考总体规格 §7.1/§11.1](fast-thinking-chain.md)。本表达闭环规格的 P1–P3 不包含这些自动触发能力；其模板、speech lease、播放和接收方感知基础不能被视为被动言语已接通。

## 七、留给 Codex 查明的问题（查不到就写 [未核实] 并停）

| # | 问题 | 为什么必须先查 |
|---|---|---|
| Q1 | `opportunity_level` 有几个生产点？生产环境走哪个？ | E4 改错位置就是无声的空改 |
| Q2 | 说话意图 `content` 的实际来源链，是否真的会落到内部摘要？ | 决定 E5 是"补"还是"替换" |
| Q3 | `CharacterExecutionContract.admission` 内部是否校验 `owner_route` 取值白名单？ | 决定 E1 的 `character_expression_dispatch` 能否直接放行 |
| Q4 | descriptor 新增字段的既有消费者是否会因未知字段报错？ | I1 的前提 |
| Q5 | 三份真实档案里 `cognitive_limits.max_candidate_intents` 的实际值 | E3 保留位是否可能与上限冲突 |
