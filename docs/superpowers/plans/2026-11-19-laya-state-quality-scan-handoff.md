# 交接提示词：Laya state 长度 × 选择质量 × 延迟扫描（只测量）

- 日期：2026-11-19
- 交给：Codex 测量线程。**只测量，不改产品代码、不改测试、不改文档。** 自主展开，末尾回传一次。
- 目的：整套快思考设计建立在一个未验证的假设上——**Laya 在短 state 上既快、又仍能区分候选**。本任务用一次扫描回答它。
- 目标仓库 `D:/cl-laya`，分支 `character-line/laya-completion`，HEAD `c7e94dc9`。工作区必须保持干净，结束时 `git status` 为空。
- 证据目录（新建）：`D:/cl-laya-evidence/laya-state-scan-20261119/`。
- 结论只写 `[证实]` / `[未核实]`，附原始输出。**不得外推、不得插值、不得把两点连线的斜率当结论。**

## 一、已知实测（两组，state 差约 90 倍，不能混用）

| 条件 | choice | score | noul |
|---|---|---|---|
| 微型 state（**44 字符**），热请求，2026-11-13 | 约 43–51 ms（首次 542 ms 预热） | 约 49–50 ms | 约 35–38 ms |
| 真实回合 state（**约 3875–3992 token**），2026-11-17（A2/M6） | 约 6.3–7.2 s | 1 题约 6.1–6.8 s | **未测** |

中间段（约 100–3000 token）**完全没有数据**。多题同请求时 input tokens 恰为 state 的 n 倍，合并请求无收益；4 题倒序答案不变、加 score 不扰动 choice（占位题，仅协议层）。

## 二、服务

- 启动：`wsl -- bash /mnt/d/laya-probe-cache/start-october-laya-18765.sh`，端点 `http://127.0.0.1:18765/v1/systemone`。
- 脚本内 `LAYA_DEVICE=cpu`；`health` 应报 `device: cpu`。**目标是 CPU，不许改 GPU。**
- 用户已允许放宽内存门槛（此前实测 16–18 GiB 可用）。启动前记录一次可用内存与 D 盘空间。
- 只回收自己启动的进程；不联网、不装 tokenizers。

## 三、被测样本（固定 UUID，可复现）

用 2026-11-17 的 A2 真实回合作为底本：`D:/cl-laya-evidence/expression-a2-20261117/current/{char_a,char_b,char_c}/request.json`（各约 3875–3992 token，已固定 UUID）。

1. 先确认这三个 request 今天仍能重现（同请求体重放三次，响应逐字相同、HTTP 200、`usage.truncated=false`）。不能重现就**停下报告**，不要换样本。
2. 记录的基线选择与概率直接引用 A2 报告，不要重算。

## 四、state 消融阶梯（累积削减，从完整到极简）

按下面的顺序**逐级累加削减**，每级产出一份 state。级与级之间只差被移除的那一组字段，这样能知道每个字段组的代价。字段名以实际 request 的 `state` JSON 顶层键为准，实现时先打印键与各自字节数。

| 级 | 名称 | 移除 | 预期剩余 |
|---|---|---|---|
| L0 | full | 无（原始 state） | ~3898 token |
| L1 | no_governance | `supervision_state`、`capability_envelope`、`cognition_policy` | ~2600 |
| L2 | no_profile_state | 再加 `effective_profile_summary`、`dynamic_state`、`need_tension_state` | ~1900 |
| L3 | no_memory | 再加 `memory` | ~1200 |
| L4 | no_goal | 再加 `active_goal_frame`、`active_goal_tags`、`current_goal_state`、`unresolved_tensions`、`background_agenda_state` | ~700 |
| L5 | fact_only | 再加 `interpretation`、`snapshot` 中的治理类字段，只保留本轮事实、对象引用、时间/位置/距离、承诺与能力摘要 | **尽可能小，实际值以测量为准** |

**硬约束：**
- 削减**只删字段，不改语义、不改候选集合、不改 `questions.choice.criteria`**。候选必须与 L0 完全一致（同一组 `candidate_id` 与同一段 description 文本），否则质量对比无意义。
- 不得为了让 state 变短而删除**决定合法性所需**的条件（例如候选的 `requires:` 段、可见性、能力约束）。L5 也要保留候选定义。
- 每级保存完整 request 体与 state 长度（字符数 + `usage` 里的 token 数）。

## 五、每级测什么

对 char_a / char_b / char_c × L0–L5：

1. **延迟**：同一请求体发三次，记录三次 latency、`usage`（含 `truncated`、`state_tokens_dropped`）。三次响应必须逐字相同，否则该级判失败并记原因。
2. **选择**：`choice` 选中项、各候选 `probabilities`。
3. **区分度指标**（在报告里算，不改产品代码）：
   - 最大概率 `p_max`；
   - 概率熵（以候选数为底归一化到 0–1）；
   - 与 L0 的**一致率**：L1–L5 的选择是否等于 L0 的选择；
   - **跨级稳定性**：同 actor 在相邻两级选择是否相同。
4. **score / noul 的延迟**（只测 char_a、只测 L0 与 L5、各 1 题）：用于确认三元输出在短 state 上的成本量级。题目用中性协议占位（如"event clarity" + 3 级 criteria；noul 用一句可判真的中性命题），**不得写进仓库，不得当成 S1/N1 语义验证**。

**报告必须回答：**
1. 延迟随 token 数是什么形状？给出 6 个实测点，说明是否单调、是否有台阶。**不要给出拟合公式当结论**，只报点与观察。
2. 质量在哪一级开始塌？定义"塌"为：`p_max` 低于 0.40、或归一化熵高于 0.95、或与 L0 选择不一致。逐级给出三项数值。
3. 三个角色的塌陷点是否一致？
4. 若存在"既快又保持选择"的区间，**它的 token 上限是多少**，以及该级移除了哪些字段。
5. 若不存在这样的区间（短 state 就随机、长 state 就慢），**明确写出来**，这是本任务最有价值的负面结论。

## 六、停止条件

1. A2 底本无法重现（响应不一致、`truncated` 为真）。
2. 服务起不来或 `device` 不是 cpu。
3. 任一级三次响应不一致且查不出噪声来源。
4. 删字段导致候选集合或 criteria 改变（对比 L0 的候选 ID 与 description 文本即知）。
5. 被权限分类器拦截：如实报告，不绕过。
6. 磁盘写满。

## 七、回传格式（一次）

1. 证据目录与文件清单。
2. 一张主表：角色 × 级 → state token / 三次延迟 / p_max / 归一化熵 / 选中项 / 与 L0 一致 / `truncated`。
3. 六个问题的答案，每条 `[证实]` / `[未核实]`。
4. **一句话结论**：短 state 下 Laya 是否仍能区分候选；若能，可达的最短 token 档是多少。
5. 没有被真实验证的部分（真实部署硬件不同、真实 TTS、目标场景事件与探针事件不同等）。
6. 所有 `[未核实]` 项。

**不要改产品代码，不要提优化建议，不要动文档。只给数据和结论。**
