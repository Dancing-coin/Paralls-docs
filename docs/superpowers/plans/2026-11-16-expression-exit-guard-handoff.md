# 交接提示词：表达出口保护（E6 补全）+ 拒绝时的自然行为 + 补完核验

- 日期：2026-11-16
- 交给：Codex 新线程。**你自主展开、自主核验，只在末尾回传一次；不要一步一确认。**
- 合同依据：`docs/superpowers/specs/2026-11-15-character-agent-expression-loop-spec.md`（E5/E6 与 I6）。本文件对 E6 做补充；与规格冲突以规格为准，冲突要报告，不要自行改规格。
- 背景：独立核验（报告 `D:\cl-laya-evidence\expression-loop-verify-20261116\verification-report.md`，我已对照代码复核）触发停止条件 3：**出口保护覆盖不全**。本任务就是修它，并补完核验中断的项。
- 工作树 `D:\cl-laya`，分支 `character-line/expression-loop`，HEAD `8415bfde`。受保护分支与 `character-line/speech-io` 不得改动；不推送；每个提交导出 `git bundle` 到 `D:\cl-laya-evidence\bundles\`。
- 环境：Python `D:\cl-laya-env\Scripts\python.exe`，从仓库根，`PYTHONUTF8=1`，`PYTHONPATH=D:\cl-laya\backend;D:\cl-laya`，`-c backend/pyproject.toml --rootdir=backend`，**不加 `-I`**。临时 worktree 放短路径 `D:\cl-w-*`。D 盘曾写满，长任务前先 `df`。
- 证据目录（新建）：`D:\cl-laya-evidence\expression-exit-guard-20261116\`。

## 一、已复核的事实（我读过代码，不必重新论证）

- **三个未保护的 TTS 出口** [证实]：`backend/app/main.py:7462`（`_direct_dialogue_response`，`character_service.tts.synthesize`）；`backend/app/services/character_service.py:53`（`handle_dialogue` 里的 `self.tts.synthesize`，内容来自模型自由文本）；`backend/app/services/dialogue_continuation.py:342`（`run_dialogue_provider` 的 `tts` 阶段，`provider.synthesize(request['actor_id'], request['content'])`）。唯一有检查的是 `main.py:7532`（`_handle_character_agent_speech_action`）。统一的 `tts_service.py:284` 没有检查。
- 玩家对话主路径有两条 [证实，`main.py:7377-7384`]：有 agent 说话指令走 `_direct_dialogue_response`；否则走 `character_service.handle_dialogue`（模型自由生成，**含英文**）。所以出口保护必须同时考虑"模板中文台词"和"模型自由文本"。
- 当前 canonical L4 路径安全，缺口是"出口没有兜底"，**不是已证实的自然泄漏**。核验的泄漏样本全是边界注入。自然泄漏是否存在，本任务要单独证明（见 §三 G6）。
- **安全表有误杀** [证实，我直接调用 `utterance_rejection_reason` 得到]：`I have an unknown friend`→拒绝（`unknown`）、`I am not truncated`→拒绝、`Fallback plan, sir`→拒绝、`He lives in Paris:France`→拒绝（候选引用正则）、中文句子里夹 `none`/`candidate`→拒绝。`Meet at 10:30` 通过。核验线程测的 12 条正常样本全是中文，所以没发现。**一旦检查扩到模型自由文本，这会变成用户可见的缺陷。**

## 二、用户已定的决定（不要回来问）

- **D1 范围 = A 全面兜底**：三个出口都加检查。
- **D2 两档表**：
  - **强标记**（任何出口、任何文本都拒绝，大小写不敏感）：`cognition_unavailable`、`continuity_floor`、`local_only_stub`、`model cognition unavailable`、`continuity floor`、`reasoning_trace`、`owner_route`，以及你查代码后发现的其他**确属内部专用、不会出现在自然语言里**的标记（加之前先证明它不会误杀正常句子）。
  - **弱词**（只对 composer 的模板台词生效，**不对模型自由文本生效**）：`unknown`、`none`、`fallback`、`candidate`、`truncated`、`diagnostic` 等普通英文词，以及"整句就是内部意图名"和"候选 ID 形态 `intent:target`"的判断。
  - 模型自由文本出口：只用强标记；并且"候选 ID 形态"的正则**不得**对 `Paris:France`、`10:30` 这类自然文本生效（可限定为"整句等于候选 ID"或"以已知意图名开头的 `intent:target`"）。
- **D3 拒绝时的行为（用户采纳我的建议，并追加"要保证自然"）**：**静默不说话 + 记录原因码**，与现有 composer 拒绝一致。追加要求：被拒时不要让角色"僵住"，要**触发一个默认动作**，让角色看上去自然。
  - 这里的"默认动作"指向**动作底座**（UE/Godot 端动作层）。**我没有查到现成的"说话被拒后触发默认动作"接口，不要编造。** 你的任务是先查清：①动作底座规格（`docs/architecture-v2/05-运行时接入/04-UE动作底座规格.md` C3 列了必需语义动作 `idle`/`walk_forward`/`run_forward`/`jump_start`/`jump_land`；B 规格 `04-UE动作底座/B-仲裁与合成.md` 第八章规定**"拒绝不得静默成功或静默回退"**）；②后端现在能向动作层发出的语义动作有哪些；③被拒的说话请求当前走到哪里就结束了。**注意张力：B 规格禁止静默回退，所以"被拒后换默认动作"必须是显式的、带原因码的、可观测的，不能是悄悄替换。**
  - 若后端到动作层**没有**可用的发送通路（只能发 `idle` 这类已有语义动作，或根本没有），则本任务只做：保留原因码、产出一个**明确的"本回合无发声"结果**供上层使用，并在回传里写清楚缺什么、需要用户决定什么。**不要自己设计新的 `/ws` 消息或动作底座合同。** 需要新增公开 `/ws` 消息时先停（线 1 约束：必须带 pydantic 模型，且属接缝）。
- **D4 不改**：不改 composer 的模板文字、不改角色档案、不动保留位与候选层逻辑、不改既有测试（确需改先停，授权记录见下）。
- 授权记录：用户已授权**上一轮**实现线程改既有测试契约（六个文件，因台词不再等于内部摘要）。**本任务没有新的改既有测试的授权。**

## 三、交付物与自证（原始输出都要保存，RED 与 GREEN 都要有）

**G1 统一出口检查函数**：把检查收敛到一个位置，供三个出口共用，位置要**最接近 TTS**（尽量在 `synthesize` 调用的前一行，而不是更上游）。两档表按 D2 实现；表放常量模块，测试锁定。

**G2 三个出口接线**：`main.py` 直接对话出口、`character_service.handle_dialogue`、`dialogue_continuation` 的 tts 阶段。被拒时不调用 `synthesize`、不返回带内部文字的 `DialogueResponse`、记录原因码。`main.py` 新增接线必须在提交说明里写**为什么必须改它**（上轮缺这条）。

**G3 误杀回归**：构造不少于 40 条正常句子（中文、英文、中英混合、带冒号与时间、带 `unknown`/`none`/`candidate`/`fallback`/`truncated` 作为普通词的英文），断言模型自由文本出口**全部通过**；再构造强标记注入，断言**全部拒绝**。两个方向都要有 RED。

**G4 composer 台词不退化**：现有 composer 的中文模板台词与弱词规则不变；原有 49 个 P2 测试与表达闭环测试保持通过。

**G5 拒绝时的自然性（D3）**：完成上面 D3 的查证，写成一页报告（`docs/character-agent/expression-rejection-behavior.md`）：当前通路、缺口、可选方案（至少两个）、你的推荐、需要用户决定的点。**能接线的部分才接线；通路不存在的部分只出报告。** 无论哪种，被拒后必须有可观测的"本回合无发声"结果与原因码，并有测试。

**G6 自然泄漏的独立证明**：不用注入。用真实 L2→L4 路径（沿用核验线程的 `V7-exits-probe.py` 的内存 spy 方法，但不得把内部摘要手工塞进 plan 或 model output），分别在：①canonical 路径；②`character_agent_execution` legacy 分支；③玩家对话直接路径；④`handle_dialogue` 的离线桩（`model_provider.py` 的 `_offline_dialogue_output` 只会产出两句固定英文，确认它们**不被误杀**）；⑤continuation worker，各跑一遍，记录到 TTS spy 的 `content`。**结论只许两种：[证实] 自然路径会/不会泄漏，附原始输出；做不到就写 [未核实]。**

**G7 补完被中断的核验项**（独立核验线程停在 69%）：
1. **全量独立复现**：`8415bfde` 与你的最终 HEAD 各跑一次全量 `backend/tests`，输出 junit xml，与 `D:\cl-laya-evidence\speech-io-20261114\full-complete.xml` 逐节点比较，列出新增失败、缺失节点、状态变化（空也要写出）。6 个早已失败节点必须同名同失败。
2. **冻结接缝跨版本字节对照**：固定 UUID，在 `6643792e` 与最终 HEAD 的独立短路径 worktree 上，对一个**既有的有目标候选**（如社交目录 `approach:char_b`）各算 `candidate_digest` 与 `execution_contract`，逐字节比较。
3. **I2 哨兵补全**：战斗目录（非空夹具）、ESM 对象目录、社交目录，在 `6643792e` 与最终 HEAD 的 `presented`/`candidate_digest` 逐字节一致；保留位 0/1/2 且无交流条目时摘要不变。固定 UUID，同版本两次一致。
4. **四意图台词前后台账**：`7901619c` 与最终 HEAD 的独立 worktree 上实际跑出 speak_public/speak_private/share_info/withhold 的台词。
5. **三角色回合**：复跑 `run_turns.py`，并走通"选中交流意图→合同→说话执行→TTS spy"。沈墨（char_c）限定：其 L2 在真实 Laya 配置下是连续性兜底，只证明 L3 路径，不是完整 L2→L3 链路。
6. **真实 Laya（有硬前置）**：启动前可用内存 > 8 GB 才做（上次 4.20 GiB，没启动）。不满足就跳过并写"未验证"，**不降低门槛**。满足时：固定 UUID、三次响应逐字相同、必须读 `usage.truncated`（为真则失败）、记录选择与概率与 wire 字节数变化。

## 四、全局约束与停止条件

- 允许改的范围：`backend/app/character_agent/{execution,planning,expression,gateway}/`、`backend/app/services/`、`assets/dialogue/`、`backend/tests/test_expression_loop_*.py`、`docs/character-agent/`，加 `main.py` 的最小接线（须说明理由）。超出先停。
- 测试不得访问真实网络、不得读密钥；结论只写 [证实]/[未核实]，不得编造行号、行为或测试结果；被权限分类器拦截时停下如实报告。
- **停止条件**：①需要改 descriptor 五元组、`candidate_digest` 口径或 `CharacterExecutionContract` 字段；②需要新增公开 `/ws` 消息或新的动作底座合同；③需要改既有测试；④需要新增第三方依赖；⑤规格与代码不一致；⑥磁盘写满或环境异常导致结果不可信；⑦G6 发现**自然路径确实会泄漏**：先完成记录，再继续修，但在回传里置顶。

## 五、回传格式（一次）

1. 提交哈希与 bundle 路径（建议至少两个提交：出口保护；补验与文档）。
2. G1–G7 逐条结果，每条附证据文件路径与原始输出片段（含 RED、GREEN）。
3. **G5 报告摘要**：当前通路、缺口、方案、你的推荐，以及需要用户决定的点。
4. **G6 的结论**（自然泄漏：有/无/未核实）。
5. **没有被真实验证的部分**（单列）：真实 Laya、真实 TTS 与音频、角色个性化风格、真实事实文本接线、动作底座真实接线。
6. 所有 [未核实] 项。
7. **P3 能否开工**的一句话结论；若不能，列出必须先解决的项。

**完成后停下，不要启动 P3。**
