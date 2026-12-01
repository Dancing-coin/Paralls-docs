# 执行计划：角色表达闭环 v1

> **2026-11-18 状态对账：P1–P3 已有实现与离线验收，完整真实产品链仍未验收。** [P3 收口报告](D:/cl-laya/docs/character-agent/expression-loop-p3-closeout-20261117.md)为阶段状态来源，下文是历史执行计划，不再要求重做已完成代码。score/noul 的后续执行入口为 [两阶段实施计划](typed-cognition-implementation.md)，不因真实音频/引擎尾项而阻塞独立认知任务。

- 日期：2026-11-15
- 性质：执行计划（阶段、交付物、自证清单、停止条件）。任务细节由 Codex 在阶段内自行展开，不在本文件逐条铺开。
- 规格：[表达闭环规格](../design/expression-loop.md)（**唯一合同依据**，与本文件冲突时以规格为准）
- 工作树：`D:\cl-laya`。从 `6643792e`（`character-line/speech-io`）新建分支 `character-line/expression-loop`。
- 基线：全量 `backend/tests` **10127 通过 / 6 失败**（Task45、F064、calibration_preclosure、ws_protocol、缺 tokenizers、Task8 Godot）。逐节点证据 `D:\cl-laya-evidence\speech-io-20261114\full-complete.xml`。

## 工作方式（与以往的差别）

1. **Codex 自主展开**：本文件只给阶段目标、交付物、自证清单。阶段内的任务拆分、测试清单、实现顺序由 Codex 自己定，不再逐条回传确认。
2. **只在阶段边界回传**：每个阶段结束回传一次（证据路径 + 提交 + 自证结果 + 未核实项）。
3. **核验下放**：Codex 必须自己执行 §四的自证清单并给出原始输出；我只在阶段结束后抽查关键结论的行号与证据文件。
4. **停止条件优先**：碰到 §五停止条件就停，不得自行绕过；不碰停止条件之外的设计细节，自行决定即可。

## 阶段划分

三个阶段，纵向切片，每阶段结束系统都处于可验证状态。

### 阶段 P1 —— 候选供给（让交流候选真的出现）

交付物：
- 交流目标目录（规格 E1）与共用准入判断的抽取；
- 保留位（E3）；
- 机会来源修正（E4）；
- 规格 §七 Q1–Q5 的答案（查完写进 `docs/character-agent/expression-loop-findings.md`，仓库内）。

自证清单：
1. 三个角色各一次真实回合，证据 JSON 归档，含 `universe` / `presented` / `pruned` / `diagnostics`，且能看出交流候选进入 `presented`。
2. **哨兵测试**：完全无交流候选的事件，改前改后 `presented` 与 `candidate_digest` 逐字节一致（贴改前 hash 与改后 hash）。
3. 改前改后的 `opportunity_level` 分布对比。
4. 全量逐节点对比，无新增失败。
5. 每个新行为有 RED 与 GREEN 原始输出。

**P1 结束停下回传，等我看过再进 P2。** 这一阶段决定后面两阶段有没有意义。

### 阶段 P2 —— 台词与出口检查（说得像人话）

交付物：
- `utterance_composer`（E5）+ 模板库示例；
- 出口检查与禁止串表（E6）；
- 说话路径接线：选中交流意图时优先用 composer 的台词，不再走摘要兜底。

自证清单：
1. 每个交流意图至少一条可产出台词的路径，附实际台词样例。
2. 事实缺失时的降级链与拒绝路径，各有测试。
3. 禁止串表命中测试（把每个禁止串注入候选台词，断言被拒）。
4. 台账：改前从摘要兜底产生的台词 vs 改后 composer 台词，各列 3 条对照，供用户判断是否可接受。
5. 全量逐节点对比，无新增失败。

### 阶段 P3 —— 出声与接收方资格（对方能收到，且不该收到就收不到）

交付物：
- 选中交流意图 → TTS 服务产音频（用 stub 或假适配器）→ 音频摘要进证据；
- `information_eligibility` 纯函数（E7）及其在目录条目与 percept 生成处的接入；
- B 方案（信息传播 Owner）的接缝规格段落，写进 `docs/character-agent/expression-loop-findings.md`，**不写代码 TODO**。

自证清单：
1. 一次完整链路：选意图 → 台词 → 音频摘要 → 接收方 percept 存在。
2. 资格不满足的四种情形各一个测试（不同场景、未存活、不可见、关系档位不足），断言**不产生** percept。
3. 固定 UUID 重跑两次，证据 JSON hash 相同。
4. 全量逐节点对比，无新增失败。

## 全局约束（每阶段都适用）

- 保护分支不得 rebase / squash / 改写 / 删除；不推送；每阶段提交导出 `git bundle` 到 `D:\cl-laya-evidence\bundles\`。
- 不改既有测试；确需改先停。
- 角色档案不改；确需改时首行标 `[shared-asset]` 并单独提交。
- 测试不得访问真实网络；不得读取任何密钥。
- 结论只写 `[证实]` 或 `[未核实]`；不得编造行号、行为或测试结果。
- 被权限分类器拦截时停下如实报告，不换方式绕过。
- 允许改的文件范围：`backend/app/character_agent/{execution,planning,expression,gateway}/`、`backend/app/services/`（新增）、`assets/dialogue/`、`assets/tts/`、`backend/tests/test_expression_loop_*.py`、`docs/character-agent/`。超出范围先停。

## 停止条件（碰到就停，回传说明）

1. 必须改 descriptor 五元组、`candidate_digest` 四键口径，或既有合同测试的语义。
2. 抽取共用准入判断会改变社交目录既有行为。
3. `opportunity_level` 存在多个生产点且无法统一。
4. `CharacterExecutionContract.admission` 对 `owner_route` 有白名单，而 `character_expression_dispatch` 不在其中（需要用户决定是否加）。
5. 无交流候选时呈现集合无法保持逐字节不变。
6. 需要新增第三方依赖。
7. 发现规格与代码不一致：停下报差异，不要按自己理解改规格。

## 回传格式（每阶段一次）

1. 提交哈希与 bundle 路径；
2. 自证清单逐条结果，每项附证据文件路径与原始输出片段；
3. 规格 §七 Q1–Q5 的答案（P1 起）；
4. 本阶段**没有被真实验证的部分**；
5. 所有 `[未核实]` 项；
6. 下一阶段是否需要用户先做决定。
