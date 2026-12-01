# 交接提示词：A2 真实 Laya 验证（只测量，不改产品代码）

> **2026-11-18 状态说明：`historical-measurement-handoff / not-a-production-plan`。** 历史 A2/M6 结果已在 S1 等级设计 §十一及快思考讨论任务 §4.2 引用；本轮没有重跑，既有探针不能替代 score/noul 的生产 consumer 或语义验收。[统一总体规格 §10.1–10.5](../../character-agent/design/fast-thinking-chain.md)按需复用原证据，不再执行旧“复杂度路由前置四题”设计。

- 日期：2026-11-17
- 交给：Codex 新线程。**自主展开，只在末尾回传一次。**
- 目的：规格 A2——交流类候选进入 presented 之后，**真实 Laya 是否会选中它们**。这是表达闭环至今唯一没有真实证据的验收项。
- 性质：**只测量。** 不改产品代码、不改既有测试、不改档案。发现问题只记录。新增的探针脚本放证据目录，不进仓库。
- 工作树 `D:\cl-laya`，分支 `character-line/expression-loop`，HEAD `ed1e840f`（P3 完成）。基线对照点 `6643792e`（P1 之前）。受保护分支与 `character-line/speech-io` 不得改动；不推送。
- 环境：Python `D:\cl-laya-env\Scripts\python.exe`，从仓库根，`PYTHONUTF8=1`，`PYTHONPATH=D:\cl-laya\backend;D:\cl-laya`，`-c backend/pyproject.toml --rootdir=backend`，**不加 `-I`**。临时 worktree 放 `D:\cl-w-*`，用完自删；被权限分类器拦就列出路径，不绕过。
- 证据目录（新建）：`D:\cl-laya-evidence\expression-a2-20261117\`。

## 一、已知事实（来自线 1 既有实测，直接用，不必重新论证）

- 服务：官方离线 multilingual CPU，端点 `http://127.0.0.1:18765/v1/systemone`。启动：`wsl -- bash /mnt/d/laya-probe-cache/start-october-laya-18765.sh`。**启动前可用物理内存必须 > 8 GB**（用户已腾出，我测得约 18.8 GB；你仍要在启动前自己记录一次）。只回收自己启动的进程；不联网，不装 tokenizers。
- 现成探针：`D:\cl-laya-evidence\laya-p16-20261114\probe_social_fixture.py`（参数：仓库路径、角色、输出目录；环境变量 `PROBE_ALLOW_NO_LAYA`、`CHARACTER_LAYA_ENDPOINT`、`CHARACTER_LAYA_INPUT_MAX_LEN=8192`；固定 UUID；发一次真实请求并对同一请求体重放两次）。**P1 阶段我为它加过交流目录接入的变体：`D:\cl-laya-evidence\expression-loop-20261115\probe_turn.py`**，可作起点，但必须核对它在 `ed1e840f` 上仍能运行（目录构造器签名在 P3 变了：`social_memories`、`private_talk_threshold` 等新参数）。
- **Laya 超长输入返回 200，只在 `usage.truncated` / `state_tokens_dropped` 报截断，`laya_provider.py` 不读 usage。所有请求必须自己读 `usage.truncated`，为真则判该次失败。**
- 三个角色在 P1.6 的社交事件里，L2 都是**连续性兜底**（`cognition_unavailable`，`continuity_floor:agent_full_auto:ValueError`）。所以本次证明的是"L3 选择路径能走通"，**不是完整 L2→L3 链路**，结论里必须写这条限定，沈墨尤其。
- `confidence` ≠ `answer_confidence`，`x_jev_confidence` 含义未知，不得依赖。
- P1 前后 presented 已知（离线，固定 UUID）：改前 char_a/char_c = observe, approach:char_b, break_contact:char_b；char_b = observe, self_protect, approach:char_a。改后第三项变为 `share_info:<对方>`（P3 起还受资格过滤，**以你在 HEAD 上实测为准，不要沿用这段**）。
- **噪声对照规则**：任何"Laya 输出变化"结论必须用固定 UUID，同代码两次重跑 hash 相同才有效；P1.6 实测固定 UUID 下同版本差为 0。

## 二、任务

### M0 起飞检查
1. 记录可用内存、D 盘空间；`wsl` 可用；启动脚本存在。
2. 确认 HEAD 与工作树干净；确认受保护分支 SHA 未变（记录当前值）。
3. 内存 ≤ 8 GB 则停下回传，不降低门槛。

### M1 启动服务并验证
启动、轮询 `health`，保存启动日志与进程信息（只回收自己启动的进程）。

### M2 三角色 × 两版本 的真实回合
对 char_a / char_b / char_c，各在**两个版本**上跑一次真实回合：
- 基线 `6643792e`（独立短路径 worktree）：作为"改前"，presented 无交流候选。
- 当前 `ed1e840f`：presented 含交流候选。

每次都固定 UUID，**同一请求体向服务发三次**，三次响应必须逐字相同；另在当前版本上把整个回合**再跑一遍**，请求体 hash 与首次相同（证明可复现）。保存：请求体、三份响应、`usage`（读 `truncated`、`state_tokens_dropped`）、`criteria` 标签与概率、选中项、wire 字节数。

### M3 必须回答的问题（逐条给原始证据）
1. 当前版本三个角色，presented 里分别有哪些交流候选？`usage.truncated` 是否为真？（为真则该次判失败并停下列出原因，不要继续解读。）
2. Laya 选了什么？是否选到交流类意图（`speak_private`/`share_info`/`withhold`/`speak_public`）？
3. 交流候选的概率各是多少？与被选中项的差距是多少？
4. 改前改后，选择是否变化？概率分布变化多大？**只在两次同版本重跑 hash 相同的前提下才下"变化"结论。**
5. wire 字节数与 state token 数相对基线增加多少（候选变多的代价）？
6. 沈墨：其 `communication` 技能族是否第一次在运行时被真实检验？结果如何？

### M4 若 Laya 一次都没选交流类
这是**允许且需要如实记录的结果**，不要为了"让它选上"调任何东西。只做两件事：
1. 列出每个候选的 `criteria` 描述原文（我们发给 Laya 的 `communication` 描述长什么样），因为那是 Laya 唯一能看到的信息。
2. 回答：描述里除了动作族和 `target:`，还有没有任何能让模型区分"说话"与"观察"的语义？**只陈述事实，不要提出修改 instructions 的建议并实施**（规格 I3：不得为让 Laya 更易选说话而夹带倾向性措辞）。

### M6 多个 `score` 问题能否同请求（S1 设计的前置测量，协议层，不评价语义）

背景：S1 要在 L3 之前评四个复杂度分量。已知事实 [证实，`laya-verify-20261113/report.md`]：`questions` 是按 id 命名的字典，已测过 `choice`+`score`+`noul` 各一个同请求，HTTP 200，`score`/`noul` 的 answer 与单独请求相同，三次逐字相同；单个 `score` 在小 state 上延迟约 50 ms。**未测：同一请求里多个 `score`；大 state 下 `score` 的延迟；问题顺序是否影响答案。** 另外：P1.6 中 `choice` 在约 3875 state token 上延迟为 6375 ms（单次样本），所以延迟代价必须在**真实大小的 state** 上测，不能用小 state 外推。

**探针用的题目只是协议占位，不是 S1 的正式设计**：用中性的、与角色无关的占位 `instructions` 与 3 级/5 级的占位 `criteria`（例如"事件有多含糊"+ `["clear","somewhat unclear","very unclear"]`）。**不要评价答案是否"合理"，只测协议性质。** 不得把占位题目写进仓库。

请用 M2 中当前版本（`ed1e840f`）三角色各自的**真实 state**（即真实回合产生的 `state` 字符串，原样复用），分别构造：
1. A 组：1 个 `score`。
2. B 组：2 个 `score`（不同 id、不同 criteria）。
3. C 组：4 个 `score`。
4. D 组：C 组的问题**倒序**排列（id 与内容不变，只改字典顺序）。
5. E 组：`choice`（M2 的真实候选）+ 4 个 `score`。
6. F 组：M2 的 `choice` 单独（对照）。

每组同一请求体各发三次。必须回答：
1. 多个 `score` 是否被接受（HTTP 200）？响应里每个 id 是否都有 `score`/`legend`/`probabilities`？有没有被静默丢弃的问题？
2. **独立性**：C 组中每个问题的答案，与它在 A 组/B 组里单独出现时是否逐字相同？D 组倒序后每个问题的答案是否与 C 组逐字相同？若不同，列出差异幅度，**这就是顺序/共存效应，S1 设计必须知道**。
3. **延迟**：A/B/C/E/F 组各三次的延迟，以及 `usage` 的 token 数。延迟是随问题数近似线性、近似常数还是别的？state 处理是一次还是每题一次？
4. E 组里的 `choice` 答案与 F 组是否逐字相同？（回答"在同一请求里加 score 问题会不会扰动 choice"。）
5. 每次的 `usage.truncated`、`state_tokens_dropped`；任一为真则该次判失败并写明。
6. 同版本同请求体三次是否逐字相同。

任何不一致都**先查噪声来源**（固定 UUID、同请求体），不要在有噪声的数据上下结论。

### M5 收尾
停止并确认只回收了自己启动的进程；删除自己建的 worktree（被拦就列路径）；记录开始/结束的 D 盘空间；确认没有新增依赖、没改既有测试、没改档案、没提交产品代码。

## 三、停止条件

1. `usage.truncated` 为真：记录并停下，不得继续解读选择结果。
2. 内存 ≤ 8 GB、WSL 或服务无法启动：记录原因，停下。
3. 同版本同请求体三次响应不一致，或固定 UUID 下重跑 hash 不同：停下，先查噪声来源，**不得用有噪声的数据下任何结论**。
4. 需要改产品代码才能继续：停，记录。
5. 被权限分类器拦截：如实报告，不绕过。
6. 服务返回非 200、响应缺 `choice`、或选中项不在候选内：记录原文，停下。

## 四、回传格式（一次）

1. 证据目录路径与关键文件清单。
2. M0–M5 逐条结果，附原始输出片段。
3. M3 六个问题的答案，每条标 [证实]/[未核实]，并带"L2 为连续性兜底，非完整 L2→L3 链路"的限定。
4. 一张表：角色 × 版本 → presented、选中项、各候选概率、truncated、wire 字节数。
5. **M6 六个问题的答案**（独立性与顺序效应、延迟随问题数的变化、choice 是否被扰动），附原始输出。
6. **没有被真实验证的部分**（单列）：真实 TTS 与音频、角色个性化风格、真实事实文本、真实 L2（非兜底）、动作底座。
7. 所有 [未核实] 项。

**只测量，完成后停下。不要实现 S1/N1，不要改产品代码里的 instructions，不要调候选描述。M6 的占位题目只用于协议探针，不得写进仓库。**
