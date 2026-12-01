# 交接提示词：表达闭环 P1 + R0 + P2 全面独立核验（只测量，不改产品代码）

- 日期：2026-11-16
- 交给：新线程。**与实现线程不同，你是独立核验者，不要采信实现线程的任何结论，只信你自己跑出的原始输出。**
- 性质：只测量。发现问题就记录并回传，**不要修**。可新增核验用测试，但必须放在单独提交里，且不改既有测试、不改任何产品代码。
- 合同依据：`docs/superpowers/specs/2026-11-15-character-agent-expression-loop-spec.md`（已于 2026-11-16 修订 E3、E4）；计划 `docs/superpowers/plans/2026-11-15-character-agent-expression-loop-plan.md`；上轮提示词 `docs/superpowers/plans/2026-11-16-expression-loop-p1-closeout-and-p2-handoff.md`。
- 工作树 `D:\cl-laya`，分支 `character-line/expression-loop`，HEAD `8415bfde`。提交链：`7901619c`（P1）→ `c70715f8`（核验边界测试）→ `c284251a`（R0，安全地板）→ `8415bfde`（P2）。基线起点 `6643792e`。
- 证据目录（新建）：`D:\cl-laya-evidence\expression-loop-verify-20261116\`。实现线程的证据在 `...\expression-loop-20261115\` 与 `...\expression-loop-20261116\`，只作对照，不作依据。

## 一、已知背景（先读，避免重复踩坑）

- 用户已确认：①实现线程改既有测试的授权来自用户；②三句台词可接受：speak_public「各位，请听我说。」、speak_private「我有件事想单独和你谈谈。」、share_info「我有一件事需要告诉你。」，withhold 为「这件事我暂时不能告诉你。」；③**P3 在本次核验通过后才考虑，你不要启动 P3。**
- 实现线程自述全量 10205 通过、6 个既有失败（Task45、F064、calibration_preclosure、ws_protocol、缺 tokenizers、Task8 Godot），与原基线 `speech-io-20261114\full-complete.xml` 逐节点比较无缺失、无状态变化。**这条需要你独立复现。**
- 已证实的历史教训：①`candidate_digest` 不固定 UUID 时每次都变，所以任何"摘要相等"结论必须固定 UUID；②Laya 输出比较必须有噪声对照；③D 盘曾写满，长任务前看 `df`；④P1 曾缺 RED 原始输出，补过。
- 环境：Python `D:\cl-laya-env\Scripts\python.exe`，从仓库根，`PYTHONUTF8=1`，`PYTHONPATH=D:\cl-laya\backend;D:\cl-laya`，`-c backend/pyproject.toml --rootdir=backend`，**不加 `-I`**。临时 worktree 放短路径 `D:\cl-w-*`。三个受保护分支与 `character-line/speech-io`（HEAD `6643792e`）不得改动、删除、rebase。不推送。测试不访问真实网络，不读密钥。

## 二、核验项（逐条做，每条保存原始输出，结论只写 [证实]/[未核实]）

### V1 复现提交链与 bundle
1. `git log`、`git status` 确认 HEAD 与工作树干净。
2. 三个 bundle（`c70715f8.bundle`、`c284251.bundle`、`expression-loop-p2.bundle`，在 `D:\cl-laya-evidence\bundles\`）各 `git bundle verify`；再确认 `expression-loop-p1.bundle` 仍有效。
3. 三个受保护分支与 `character-line/speech-io` 的 SHA 与上轮记录一致（用 `git rev-parse`，记录当前值；没有历史值就只记录当前值并写 [未核实] 是否变过）。

### V2 全量独立复现与逐节点对比
1. 在 `8415bfde` 干净工作树跑全量 `backend/tests`，输出 junit xml 与 log 到你的证据目录。
2. 与 `speech-io-20261114\full-complete.xml` 逐节点比较：新增失败、缺失节点、状态变化都要列出，哪怕是空。
3. 6 个早已失败节点必须与基线同名同失败。若出现第 7 个失败，在回传里单列，不要自行归因。

### V3 既有测试改动的合法性审计
对 `git diff 7901619c 8415bfde -- backend/tests`，逐个既有测试文件审计（实现线程改了六个：`test_character_agent_action_request_routing.py`、`test_character_agent_execution_channels.py`、`test_character_agent_l4_execution.py`、`test_character_agent_l4_skill_shadow.py`、`test_character_execution_contract.py`、`test_character_skill_runtime_shadow.py`）：
1. 每处改动归类：A=断言只因"台词不再等于内部摘要"而改；B=行为变化（例如 speak_public 的 `target_actor_id` 由 `char_a` 变空、`commands[0].target_actor_id` 变 `None`）；C=其他。
2. **B 类逐条列出旧合同与新合同的差异，并说明是否影响其他消费者**（用 grep/调用点证明，不要只看测试）。
3. 确认没有测试被删除、跳过、放宽到无意义（例如把 `==` 改成 `in`、把断言删掉）。
4. 用户已授权改这些测试契约，所以 A 类、B 类本身不算违规，**要报告的是授权范围之外的改动**。

### V4 冻结接缝是否真的没动（规格 I1）
1. `git diff 6643792e 8415bfde` 中，检查 descriptor 五元组、`candidate_digest` 四键口径、floor 不进 digest 相关代码有无变化。给出具体检查方法与输出，不要只写"没变化"。
2. D3：无目标 `speak_public` 进入合同时，`target_refs`、`CharacterExecutionContract` 是否有任何字段、校验器或 `candidate_digest` 计算被改。列出涉及的行。
3. 用固定 UUID 对一个**既有的有目标候选**（例如社交目录的 `approach:char_b`）在 `6643792e` 与 `8415bfde` 各算一次 `candidate_digest` 和 `execution_contract`，逐字节比较。

### V5 I2 哨兵（无交流候选时逐字节不变）
1. 复跑实现线程的 `probe_sentinel.py`（社交目录场景，固定 UUID），前后 SHA256 应相同；同版本两次也相同。
2. 补充两个**没有被覆盖的目录**：战斗目录、ESM 对象目录。各自的 `presented`、`candidate_digest` 在 `6643792e` 与 `8415bfde` 是否逐字节一致。
3. 补一个"保留位配置 0/1/2 且完全没有交流条目"的场景，摘要与保留位取值无关。

### V6 E3 安全地板与保留位
1. 复跑上限 3 × 保留数 {5,2,1,0}、上限 0/1/2/None、只有 observe、self_protect 被 affordance 阻断、多个交流候选、交流候选被 affordance 阻断。
2. **新增**：`compile` 被直接调用（绕过配置范围）且保留数为负数、超大数、非整数时的行为，记录结果，不修。
3. 实际核对规格 E3 的硬规则：`实际保留数 = min(配置值, max_count − 安全地板候选数)`，下限 0；无目标 `speak_public` 不享有保留位。给出对应代码行与测试。

### V7 E5/E6：台词是否真的不再来自内部摘要（核心）
**这是产品级缺陷的修复，要从"所有出口"角度找，不要只看实现线程改的那几处。**
1. 全仓搜索所有把 `interpreted_summary`、`utterance_request`、`expected_observation["summary"]`、`dialogue_text`、`content` 送往 `tts.synthesize`、`DialogueResponse.content`、`record_dialogue_response` 的路径。**列出全部路径**，逐条标注：①是否经过 composer；②是否经过出口检查；③出口检查是否位于最接近 TTS 的位置。
2. 特别查：`l4_adapter.py` 的 `build_commands_from_execution_plan` 兜底链（`speech_state.utterance_request` → `dialogue_text`）、`command_to_execution_payload`、`main.py` 的 `_handle_character_agent_speech_action`、`character_agent_execution` 的 legacy 路径（`legacy_social_spatial_source_unavailable` 一带）、`_dialogue_submit_to_character_perceived_event`。**任何一条能让内部摘要到达 TTS 的路径都必须记录。**
3. 禁止串表：读常量模块，核对规格 E6 与上轮提示词 D4 列的每一项都在；逐项注入候选台词，断言被拒；再用至少 10 条正常中文台词（含包含"观察""未知""注意"这类**非内部语义的普通词**的合法句子）检验是否被误杀，记录误杀。
4. composer 拒绝时是否真的"不产生说话、不回退到摘要"：构造一个所有模板都不可用的场景，端到端断言没有 `DialogueResponse`、没有 TTS 调用、有原因码。
5. 降级链：精确模板→泛模板→拒绝，三个分支各有测试且可证伪（把代码改坏一处看测试是否红，改完立即还原；还原后 `git diff` 必须为空）。
6. composer **确定性**：同输入重复 100 次输出相同；不 import 任何模型/网络模块（用 grep 与 import 检查证明）。
7. 模板文件 `assets/dialogue/utterance_templates.example.yaml`：核对契约名 `utterance_templates.v1`、字段齐全、条数 ≤ 8、全部 `status: example`、`required_facts` 引用的字段在 composer 里真实存在。
8. 台词对照：在 `7901619c` 与 `8415bfde` 各取一个独立短路径 worktree，对 speak_public / speak_private / share_info / withhold 实际跑出改前改后台词，与实现线程的对照台账比对。

### V8 生产路径只用 neutral 泛模板的后果（需要量化）
实现线程说生产路径当前只用 neutral 泛模板，避免把快照里的内部事件当事实朗读。请回答：
1. 8 条模板中，生产路径实际会用到几条？列出不会被用到的模板及原因。
2. 三个角色（char_a/char_b/char_c）的台词是否完全相同？（若相同，说明"角色表达风格"这条输入目前没有生效，写进回传，**不要修**。）
3. 台词里是否有任何占位符未被替换就发出的路径。

### V9 `main.py` / `config.py` 改动审计
1. `git diff 7901619c 8415bfde -- backend/app/main.py`（实现线程新增 26 行）：逐行说明做了什么、是否超出"最小接线"。
2. 提示词要求"新增须先说明理由"，检查实现线程是否留下说明（commit message、收口报告、代码注释）。没有就在回传里单列。
3. 是否有任何改动落在计划允许范围之外（`backend/app/character_agent/{execution,planning,expression,gateway}/`、`backend/app/services/`、`assets/dialogue/`、`assets/tts/`、`backend/tests/test_expression_loop_*.py`、`docs/character-agent/`，外加已声明的 `main.py`/`config.py` 最小接线）。

### V10 三角色真实回合（不接 Laya）
1. 复跑实现线程的 `run_turns.py`，确认 presented 与其 `turns-summary.json` 一致，同版本两次一致。
2. 在新代码上对三个角色各跑一次**选中交流意图后走到说话动作**的链路（可用固定的决策桩选中 `share_info`，但要走真实的 `build_execution_contract` → 说话执行路径），保存 `content`、`template_id`、是否经过出口检查、是否调用 TTS（用既有 stub 或假适配器，不联网）。
3. **沈墨（char_c）限定**：其 L2 在真实 Laya 配置下是连续性兜底（`cognition_unavailable`），所以此处证明的是"L3 选择与表达路径能走通"，不是完整 L2→L3 链路。写进结论，不要夸大。

### V11 真实 Laya（有硬前置，条件不满足就跳过）
1. 启动前可用内存必须 > 8 GB；上次只有约 1.14 GB 没启动。先测内存，写 `df`/内存日志。**不满足就跳过，写"未验证"，不要降低门槛。**
2. 满足时才启动：`wsl -- bash /mnt/d/laya-probe-cache/start-october-laya-18765.sh`，端点 `http://127.0.0.1:18765/v1/systemone`，只回收自己启动的进程，不联网、不装 tokenizers。
3. 对三个角色各发一次真实回合，固定 UUID，重复三次响应应逐字相同；**必须读 `usage.truncated`，为真则判失败**；记录选了什么、各候选概率、是否选到交流类、wire 字节数相对 `6643792e` 的变化。任何"变化"结论必须带固定 UUID 的噪声对照。

### V12 范围、秘密、网络
1. 确认没有新增第三方依赖（对比 `requirements*`/`pyproject.toml`）。
2. 全仓（仅限本次改动的文件）grep 密钥形态字符串，确认没有。
3. 确认新增测试不访问网络（grep `urlopen`、`requests`、`httpx`、socket）。
4. 确认没有改角色档案（`assets/characters/profiles|dossiers`）。
5. 磁盘：开始与结束各记录一次 D 盘可用空间。

## 三、停止条件

1. 发现需要改产品代码才能继续核验：停，记录，不改。
2. 发现冻结接缝（五元组、`candidate_digest` 口径）被改：立即停下回传。
3. 发现内部摘要仍能到达 TTS 的路径：记录全部路径后回传，不要修。
4. 磁盘写满或环境异常导致结果不可信：停下。
5. 被权限分类器拦截：如实报告，不换方式绕过。

## 四、回传格式（一次）

1. 你的核验提交（若有）哈希与 bundle 路径；若没有新增提交则写"无"。
2. V1–V12 逐条结果，每条给证据文件路径与原始输出片段。
3. **问题清单**，按严重度分三档：①阻塞 P3 的；②应修但可并行的；③观察项。每条写：现象、复现方式、涉及文件行、证实程度。
4. **没有被真实验证的部分**（单列）：真实 Laya、真实 TTS 与音频、角色个性化风格、真实事实文本接线，逐项说明状态。
5. 所有 [未核实] 项。
6. 结论一句话：P3 能否开工；若不能，列出必须先解决的项。

**核验完成后停下，不要启动 P3，不要修任何问题。**
