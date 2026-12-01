# 交接提示词：表达出口保护提交 + 补完验收（P3 前置门）

- 日期：2026-11-16
- 交给：Codex 新线程。**自主展开、自主核验，只在末尾回传一次；不要一步一确认。**
- 合同依据：`docs/superpowers/specs/2026-11-15-character-agent-expression-loop-spec.md`（E5/E6、I6）；上轮提示词 `docs/superpowers/plans/2026-11-16-expression-exit-guard-handoff.md`。
- 上一轮状态：出口保护**已实现但未提交**，停在 G7 与权限分类器边界。停点报告 `D:\cl-laya-evidence\expression-exit-guard-20261116\STOP-report.md`。本任务：把已实现的东西落地，补完验收，然后交回。
- 工作树 `D:\cl-laya`，分支 `character-line/expression-loop`，HEAD `8415bfde`。受保护分支与 `character-line/speech-io` 不得改动；不推送；每个提交导出 `git bundle` 到 `D:\cl-laya-evidence\bundles\`。
- 环境：Python `D:\cl-laya-env\Scripts\python.exe`，从仓库根，`PYTHONUTF8=1`，`PYTHONPATH=D:\cl-laya\backend;D:\cl-laya`，`-c backend/pyproject.toml --rootdir=backend`，**不加 `-I`**。临时 worktree 放短路径 `D:\cl-w-*`。D 盘剩余约 39 GB。
- **临时 worktree 已由我清理**（`D:\cl-w-exit-base`、`D:\cl-w-exit-ledger`、`D:\cl-w-g7-b664` 在删除前确认无未提交改动）。你新建的 worktree 用完自己删；如果被权限分类器拦住，**不要绕过**，在回传里列出路径，由用户处理。
- 证据目录（新建）：`D:\cl-laya-evidence\expression-exit-guard-20261116-final\`。

## 一、用户已定的决定（不要回来问）

1. **D-A 五处合同差异可接受。** 现状（`targeted-contract.json` 相对 `6643792e`）：`allowed_realization_hints.expression_plan.speech_channel.utterance_request` 与 `presentation.speech_state.utterance_request` 由 `"ctx"` 变为 `""`；同路径下新增 `utterance_template_id`、`rejection_reason_code` 两个键，值为 `""`。**这是 P2 的 D2 生效，不是回归。** 处理要求见 G3。
2. **D-B 拒绝行为 = 静默 + 原因码，P3 不接默认动作。** 动作底座的恢复动作单独立项，不在本任务、也不在 P3 范围。已有实现（复用回执/`stream_end` 的 failed/no_speech 结果）符合此决定。
3. **D-C 临时目录**：由我清理；你不再创建长期目录。

## 二、任务（按顺序）

### G0 先把已实现的出口保护落地
当前工作树有未提交改动：`utterance_safety.py`、`main.py`、`character_service.py`、`dialogue_continuation.py`（4 个修改）与 `test_expression_loop_exit_guard.py`、`docs/character-agent/expression-rejection-behavior.md`（2 个新增）。按以下拆分提交，**每个提交后导出 bundle**：

1. `feat(expression): guard every TTS exit with strong free-text policy` —— 产品代码 + 新增测试。
2. `docs(expression): record rejection behavior and P3 handoff` —— 两份文档。

提交说明必须写明 `main.py` 与 `services/` 的改动**为什么必须改它们**（上两轮缺这条）。

### G1 全量最终结果与逐节点对比（硬门槛）
1. 在提交后的 HEAD 与 `6643792e` 各跑一次**完整** `backend/tests`（约 22 分钟/次），各自输出 junit xml 与 log。
2. 与 `D:\cl-laya-evidence\speech-io-20261114\full-complete.xml` 逐节点比较：新增失败、缺失节点、状态变化，**空也要写出**。6 个早已失败节点（Task45、F064、calibration_preclosure、ws_protocol、缺 tokenizers、Task8 Godot）必须同名同失败。
3. 前两轮都停在约 70%，这次**必须跑完**。若中途异常，记录完整报错，不要用"初步"代替结论。

### G2 冻结接缝在最终提交上的字节对照
固定 UUID，用 `6643792e` 与最终 HEAD 的独立 worktree：
1. 社交目录、战斗目录（非空夹具）、ESM 对象目录的 `presented` 与 `candidate_digest` 逐字节一致。
2. 既有有目标候选（社交 `approach:char_b`）的 `candidate_digest` 字节一致。
3. 其 `execution_contract`：允许仅 D-A 的五处差异；其余任何差异都算新问题，逐条列出。
4. 同版本两次结果一致（固定 UUID 下噪声应为 0）。

### G3 D-A 差异定性并加锁（必做，用户已认可）
1. **穷尽消费者**：grep 出所有读 `allowed_realization_hints`、`expression_plan.speech_channel`、`presentation.speech_state`、`utterance_request`、`utterance_template_id`、`rejection_reason_code` 的位置，逐条说明"读空值后行为如何"。**不能只看测试。**
2. **整字典比较的消费者**：检查有没有对这几个 map 做等于比较、严格 schema 校验或序列化签名的代码（含 `candidate_digest`、合同摘要、trace 导出）。有则说明是否受影响。
3. **加锁定测试**（放 `backend/tests/test_expression_loop_*.py`，不改既有测试）：
   - 非说话意图：`utterance_request`、`utterance_template_id`、`rejection_reason_code` 恒为空。
   - 说话意图：`utterance_request` 来自 composer，且**不等于** `interpreted_summary`。
   - 这三个键存在（不是缺失）——防止有人"修回去"时静默恢复摘要。
4. 结论写进 `docs/character-agent/expression-loop-findings.md` 新增一节，标 [证实]。

### G4 补跑玩家感知增强后的探针
停点报告写明：guarded 输出早于"玩家感知转换"探针增强，增强脚本没重跑。重跑 G6 五条路径（含玩家对话直接路径与 `handle_dialogue` 离线桩），结论只许 [证实] 会/不会泄漏 或 [未核实]。注意离线桩 `_offline_dialogue_output` 只产出两句固定英文（`I saw something move near the desk.` / `I am here. What do you need?`），必须确认它们**不被出口检查误杀**。

### G5 最终四意图台词台账
在最终 HEAD 的独立 worktree 上，实际跑出 speak_public / speak_private / share_info / withhold 的台词与 `template_id`，与 `7901619c` 的历史台账并列。沈墨（char_c）限定：其 L2 在真实 Laya 配置下是连续性兜底，只证明 L3 路径。

### G6 三角色回合
复跑 `run_turns.py`：presented 与历史 summary 一致、同版本两次一致；并各走一次"选中交流意图 → 合同 → 出口检查 → TTS spy"链路。

### G7 真实 Laya（硬前置）
启动前可用物理内存 **> 8 GB** 才做（上两次为 2.89 / 3.06 GiB，均跳过）。不满足就跳过并写 [未核实]，**不降低门槛**。满足时：固定 UUID、三次响应逐字相同、必须读 `usage.truncated`（为真判失败）、记录选择/概率/wire 字节数。

### G8 收尾
1. 删除你新建的全部临时 worktree；被拦就列出路径，不绕过。
2. 记录开始与结束的 D 盘可用空间。
3. 确认没有新增依赖、没改角色档案、没改既有测试。

## 三、全局约束与停止条件

- 允许改的范围：`backend/app/character_agent/{execution,planning,expression,gateway}/`、`backend/app/services/`、`assets/dialogue/`、`backend/tests/test_expression_loop_*.py`、`docs/character-agent/`，加 `main.py` 最小接线。超出先停。
- 测试不访问真实网络、不读密钥；结论只写 [证实]/[未核实]；不得编造行号、行为或测试结果；被权限分类器拦截时停下如实报告。
- **停止条件**：①需要改 descriptor 五元组、`candidate_digest` 口径或 `CharacterExecutionContract` 字段；②需要新增公开 `/ws` 消息或动作底座合同；③需要改既有测试；④需要新增第三方依赖；⑤规格与代码不一致；⑥磁盘写满或环境异常；⑦G4 发现自然路径确实泄漏（先记录，再修，回传置顶）；⑧G3 发现除 D-A 五处之外还有合同差异（停下报告，不要自行接受）。

## 四、回传格式（一次）

1. 提交哈希与 bundle 路径。
2. G0–G8 逐条结果，附证据路径与原始输出片段（RED、GREEN 都要）。
3. **G3 的消费者清单与结论**（含是否有除 D-A 之外的差异）。
4. **G4 的自然泄漏结论**（有/无/未核实）。
5. **没有被真实验证的部分**（单列）：真实 Laya、真实 TTS 与音频、角色个性化风格（三角色同意图台词是否仍完全相同）、真实事实文本接线、动作底座恢复动作。
6. 所有 [未核实] 项。
7. **P3 能否开工**一句话结论；若不能，列出必须先解决的项。

**完成后停下，不要启动 P3。**
