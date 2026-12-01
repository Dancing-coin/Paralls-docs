# 交接提示词：表达闭环 P1 收口（E3 修复）+ P2 台词与出口检查

- 日期：2026-11-16
- 交给：新线程（Codex）。**本任务由你自主展开、自主核验，只在末尾回传一次；不要中途逐步找我确认。**
- 合同依据：`docs/superpowers/specs/2026-11-15-character-agent-expression-loop-spec.md`（唯一合同；与本文件冲突以规格为准）。2026-11-16 已修订 E3、E4，务必读修订后的版本。
- 配套计划：`docs/superpowers/plans/2026-11-15-character-agent-expression-loop-plan.md`（阶段、全局约束、停止条件仍有效）。
- 线 1 背景：`docs/character-agent/expression-loop-findings.md`（P1 的查明结果与证据说明）。

## 一、现状（我读过原始文件后确认的事实）

- 工作树 `D:\cl-laya`，分支 `character-line/expression-loop`，HEAD `7901619c`（P1：交流目录、受众门槛、保留位）。bundle：`D:\cl-laya-evidence\bundles\expression-loop-p1.bundle`。
- 工作树有两处**未提交改动**，来自上一轮核验线程：`backend/tests/test_expression_loop_candidates.py`（新增边界测试）与 `docs/character-agent/expression-loop-findings.md`（更新）。其中一个边界测试**故意是红的**（见 R0），它是 E3 缺陷的证据，不要删、不要放宽。
- P1 证据与核验日志：`D:\cl-laya-evidence\expression-loop-20261115\`（A1–A10 日志、`full-p1-run1.xml` 基线对比等）。
- 全量基线：本分支当前 10142 通过 / 6 失败（Task45、F064、calibration_preclosure、ws_protocol、缺 tokenizers、Task8 Godot，逐节点与 `speech-io-20261114\full-complete.xml` 一致，新增的只有表达闭环测试节点）。

## 二、先做 R0：修 E3 实现缺陷（P2 的前置）

**缺陷（已证实）：** `l3_planner.py` 的 `CandidateCompiler.compile` 里 `reserved_ids = admitted_comm[:min(communication_reservation, max_count)]` 只钳制到 `max_count`，不保护 `observe`/`self_protect`。上限 3、保留数 5 时 presented 变成 `observe + 两个交流候选`，`self_protect` 被挤掉（日志 `A6-final-boundaries.log`）。配置范围虽是 0–2，但保留数 2 配上限 3 也会丢 `self_protect`，且 `compile` 可被直接调用。

**规格 E3 已补硬规则**（读规格原文）：安全地板（`observe`、`self_protect`，在 universe 且未被 affordance 阻断）任何情况下不被挤掉；实际保留数 = `min(配置值, max_count − 安全地板候选数)`，下限 0；钳制写在 `compile` 内部。

**要求：**
1. 先确认那个红测试在 HEAD 上失败（保存 RED 原始输出），再修，再 GREEN。
2. 补齐边界测试：上限 3 × 保留数 {5,2,1,0}；上限 1；上限 2；只有 observe 没有 self_protect；self_protect 被 affordance 阻断；多个交流候选；无交流候选（逐字节不变，沿用 `probe_sentinel.py` 的固定 UUID 方法，改前 `25e8bac4…dd61a`）。
3. **不改既有测试。** 只改 `compile` 的保留位逻辑，不动排序、不动其他条目相对顺序。
4. 全量逐节点对比通过后，**单独提交**（提交首行 `fix(expression): keep safety floor ahead of communication reservation`），并把上一轮未提交的测试与 findings 作为独立提交先落（首行 `test(expression): add P1 verification boundary tests`）。

## 三、再做 P2（台词与出口检查）

目标与交付物见规格 E5、E6 与计划 P2 节。以下是我替你定死的决定，不要回来问：

- **D1 台词来源：** 新增 `character_agent/expression/utterance_composer.py`，**确定性、不调模型**。输入：选中的意图 + 目标 + 感知事实 + 角色表达风格；输出一句台词与 `template_id`。模板库 `assets/dialogue/utterance_templates.example.yaml`（契约名 `utterance_templates.v1`，字段见规格 E5），**≤ 8 条中性示例，`status: example`，不写成真实台词，最终文字由用户审阅。**
- **D2 替换而不是补：** `l4_executor.py` 里 `interpretation.interpreted_summary` 作为 `content` 的四处（约 909/918/927/936 行）、`speech_channel.utterance_request`（约 454、530 行）、`expected_observation["summary"]`（约 307 行）**不得再被当台词发出**。连续性兜底时该值是 `model cognition unavailable; continuity floor active`，这是产品缺陷。选中交流意图时 content 必须来自 composer；composer 拒绝则**该动作不产生说话**，不回退到摘要。
- **D3 `speak_public`（P1 核验发现）：** 无目标候选选中后，L4 现在得到 `requested_actions=[]`（日志 `A-p2-speak-public-precheck.log`；`l4_executor.py:903` 要求 `target_ref` 以 `char_` 开头）。决定：`speak_public` 要能产生说话动作，`target_actor_id` 为空表示面向同场景受众；受众判定沿用 E1 的共用准入，不另起一套。若让它进入合同必须改 `CharacterExecutionContract` 五元组、`candidate_digest` 四键口径或需要 `target_refs` 为空的特例，**触发停止条件 1，停下回传**，不要自己绕。
- **D4 出口检查：** 禁止串表放常量模块并用测试锁定；至少含规格 E6 列的串；另加：`model cognition unavailable`、`continuity floor`、`local_only_stub`、`reasoning_trace`、`candidate`、`owner_route`、形如 `intent:target` 的候选 ID。命中即拒绝该台词，记录原因码，不降级成别的内部文字。
- **D5 降级链：** 精确模板 → 更泛的同意图模板 → 拒绝（记录原因码，不编造）。模板只能引用 `required_facts` 列出的感知事实字段，缺失即不可用。
- **D6 不做：** 不接真实 TTS 提供方、不改扇出路由、不实现 `information_eligibility`（属 P3）、不改角色档案。

**P2 自证清单**（原始输出都要保存到 `D:\cl-laya-evidence\expression-loop-20261116\`）：
1. 每个交流意图（`speak_private`/`share_info`/`withhold`/`speak_public`）至少一条产出台词的路径，附实际台词样例与 `template_id`。
2. 事实缺失的降级链与拒绝路径，各有测试。
3. 禁止串表：把每个禁止串注入候选台词，断言被拒；再断言正常台词不被误杀。
4. **对照台账：** 改前（摘要兜底产生的台词）与改后（composer 台词）各 3 条，供用户判断是否可接受。改前台词必须用 `7901619c` 的独立短路径 worktree（如 `D:\cl-w-*`）实际跑出，不得凭代码推测。
5. 说话路径接线测试：选中交流意图 → composer 台词 → `_handle_character_agent_speech_action` 的 `content`，断言**不含**摘要原文。
6. 全量逐节点对比：无新增失败；6 个早已失败节点保持失败。
7. 每个新行为有 RED 与 GREEN 原始输出；这是上一轮缺的，本轮必须补齐。

## 四、全局约束（沿用，重点重申）

- **环境：** Python 用 `D:\cl-laya-env\Scripts\python.exe`，从仓库根，`PYTHONUTF8=1`，`PYTHONPATH=D:\cl-laya\backend;D:\cl-laya`，`-c backend/pyproject.toml --rootdir=backend`，**不加 `-I`**。临时 worktree 放短路径 `D:\cl-w-*`，不用 `.worktrees/`、不放 Temp。
- 三个受保护分支（`codex/g0-b3-ingress-20261109`、`codex/g0-blockers-20261109`、`backup/pre-large-file-cleanup-20260916`）不得 rebase/squash/改写/删除。不推送。每个提交后导出 `git bundle` 到 `D:\cl-laya-evidence\bundles\`。
- 不改既有测试；确需改先停。角色档案不改；确需改时首行 `[shared-asset]` 并单独提交。
- 测试不得访问真实网络、不得读密钥。结论只写 [证实]/[未核实]，不得编造行号、行为或测试结果。被权限分类器拦截时停下如实报告。
- **Laya 相关：** 任何"Laya 输出变化"的结论必须带同代码换 UUID 的噪声对照，或固定 UUID（噪声可压到 0）。所有 Laya 请求必须读 `usage.truncated`，为真则拒绝。**真实 Laya 调用有硬前置：启动前可用内存 > 8 GB（上一轮只有约 1.14 GB，没有启动）。本任务 P2 不需要真实 Laya；内存不足就跳过并在回传里写明未验证，不要降低门槛。**
- 磁盘：D 盘上次写满过。每次长任务前看 `df`，证据只留必要文件。
- 允许改的文件范围：`backend/app/character_agent/{execution,planning,expression,gateway}/`、`backend/app/services/`（新增）、`assets/dialogue/`、`assets/tts/`、`backend/tests/test_expression_loop_*.py`、`docs/character-agent/`。`main.py`/`config.py` 只允许 P1 已有的接线，新增须先说明理由；超出范围先停。

## 五、停止条件（碰到就停，回传说明，不要绕）

1. 必须改 descriptor 五元组、`candidate_digest` 四键口径，或既有合同测试语义（D3 的 `speak_public` 很可能碰到这条）。
2. R0 的钳制无法在不改既有测试的前提下完成。
3. 无交流候选时呈现集合无法保持逐字节不变。
4. 需要新增第三方依赖。
5. 规格与代码不一致：报差异，不要按自己的理解改规格。
6. 磁盘写满或环境异常导致结果不可信。

## 六、回传格式（只回传一次，R0 与 P2 都完成后）

1. 提交哈希、bundle 路径。
2. R0 与 P2 自证清单逐条结果，每条附证据文件路径与原始输出片段（含 RED 与 GREEN）。
3. 对照台账（3 条改前 / 3 条改后）。
4. **本轮没有被真实验证的部分**（单列）。
5. 所有 [未核实] 项。
6. P3 开工前是否需要我或用户先做决定；若 D3 触发停止条件，写明具体冲突点与可选方案。

**P2 结束后停下，不要直接进入 P3。**
