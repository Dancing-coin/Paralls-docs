# 角色智能体补全线 · P0：评测夹具修复任务书

- 日期：2026-11-12（初稿 2026-11-11，已按用户决定与新基线更新）
- 状态：**可交付 Codex 执行**（用户 2026-11-11 已答复三项待决，2026-11-12 确认交付）
- 性质：任务书，不是实施记录。本文不表示代码已修改。
- 工作树：`D:\cl-laya`（分支 `character-line/laya-completion`，起点 `4a0205cb`）
- 基线证据：`D:\cl-laya-evidence\`
  - `baseline-4a0205cb-newenv\`：**以此为准**（`run.log`、`junit.xml`；新环境，`PYTHONUTF8=1`）
  - `baseline-4a0205cb-utf8\`：旧环境同口径对照，与上一项失败集合逐节点一致（差异 0）
  - `baseline-4a0205cb\failed-nodeids.txt`：未设 UTF-8 的 19 个失败（多出的 1 个是编码假失败，见 §六）
  - `ENVIRONMENT.md`：环境与运行方式
- 上级：[总路线](2026-11-11-character-agent-completion-master-roadmap.md)

---

## 一、这份任务书要解决什么

角色智能体补全需要一把可量化的尺子：Laya 的 `choice` 选对率、慢思考触发、effort 效果。这把尺子由评测夹具提供，而它现在**坏了**：基线 18 个失败里有 15 个来自评测夹具与评测工具。不修复它们，后面所有改动都无法量化。

**P0 不修改任何产品行为，只修测试、夹具、评测工具与其输入的 pin。**

## 二、运行环境与基线（已核实）

**环境**：`D:\cl-laya-env\Scripts\python.exe`（项目外、不在 Temp；由 G0 记录的依赖清单重建，与 G0 环境逐包版本一致，差异 0）。清单在 `D:\cl-laya-evidence\env-requirements.txt`。

**启动方式（必须照做）**，从仓库根 `D:\cl-laya`：

```
set PYTHONUTF8=1
set PYTHONPATH=D:\cl-laya\backend;D:\cl-laya
D:\cl-laya-env\Scripts\python.exe -m pytest -q -p no:cacheprovider -c backend/pyproject.toml --rootdir=backend <测试文件或节点>
```

1. **必须 `PYTHONUTF8=1`**：中文 Windows 下子进程默认 GBK，测试按 UTF-8 读取会使 `stdout` 为 `None`，造成假失败（已实测：设置后 `test_cli_exports_raw_diagnosis_and_cleans_owned_scope` 通过）。
2. **不要加 `-I`**：`-I` 忽略 `PYTHONPATH`，会导入环境 site-packages 里的旧 `app` 拷贝，测到的不是工作树代码（已用 `app.__file__` 实测）。
3. **必须从仓库根启动**：在 `backend/` 下启动，4 个文件会因 `No module named 'scripts'` 在收集阶段失败。
4. 系统自带 Python 缺 `zlib-ng`，不可用。

**基线**（HEAD `4a0205cb`，角色线相关 227 个测试文件）：

```
收集 2193 节点；2175 passed，18 failed，约 233 s
```

### 18 个失败的分类

| 类别 | 数量 | 节点 | 原因 |
|---|---|---|---|
| **A 夹具 pin 与当前文件不一致** | 15 | `test_character_evaluation_preparation.py`（11）、`test_character_development_runner.py`（4） | 见 §三 |
| **C 已记录、不在 P0 范围** | 2 | `test_character_agent_runtime.py::…continuity_floor…`（F007）、`test_mind_frame_turn_boundary.py::…legacy_diagnostic_frame…`（F064） | 见 §五 |
| **D 环境，与本线无关** | 1 | `test_character_task45_behavior.py::test_task45_headless_probe…` | 真实 Godot 4.6.3 在 `CharacterTask45Probe.gd:85` 报"找不到类型 CharacterMotor"。属 Godot 端，**P0 不处理**，只记录 |

**不再是失败的两项**（旧文档里记为失败，**不要处理**）：
- `test_character_development_v4_runner.py` 21 个节点**全部通过**。G0 分类文档（早于当前 HEAD）记的 F014–F031 已被提交 `ace35ff3`（2026-11-09）修复。见 §四。
- `test_cli_exports_raw_diagnosis_and_cleans_owned_scope`：编码假失败，设 `PYTHONUTF8=1` 后通过，不是缺陷，**不需要修**。

## 三、类别 A：夹具 `source_pins`

夹具 `backend/tests/fixtures/character_evaluation/four_role_preparation/development-policy.yaml` 有 9 个 `source_pins`。`scripts/verification/prepare_character_evaluation.py:25-27` 对每个 pin 算当前文件的 SHA-256，**不一致即抛 `source_changed`**。逐个对当前文件与全部 git 历史（含 LF/CRLF 变体）核对的结果：

| 文件 | 与 pin 的关系 | 性质 | 处理 |
|---|---|---|---|
| `assets/characters/profiles/char_a.yaml`、`char_b.yaml`、`char_c.yaml` | pin 等于 **`19551f49`（2026-07-14）** 的 LF 版本；当前文件已被 `8af22a6a`（2026-10-20，"admit authored resource genesis"）有意更新 | 有意的内容变化，pin 没同步 | **§三.1** |
| `backend/tests/fixtures/character_evaluation/four_role_preparation/development.yaml` | pin 等于**当前文件的 CRLF 版本**；磁盘（LF）不一致 | **只是换行符**，内容未变。仓库 `.gitattributes` 为 `* text=auto eol=lf`，而本机 `core.autocrlf=true`，pin 是在 CRLF 工作区算的 | **§三.2** |
| `docs/10月分析/角色/13-角色能力图谱、认知包络与动态算力设计.md` | 不匹配任何历史版本、任何换行变体 | 无法归因 | **§三.3** |
| `backend/app/character_agent/gateway/laya_provider.py` | 同上（历史有 4 个提交，最近 `b4a57414`） | 无法归因 | **§三.3** |
| `char_d_authored/profile.yaml`、`dossier.yaml`、`sources.yaml` | 一致 | 正常 | 不动 |

### 三.1 char_a/b/c（有意变化）

1. 先读 `git diff 19551f49 8af22a6a -- assets/characters/profiles/char_{a,b,c}.yaml`，确认变化内容与"资源创世准入"一致，且**不改变评测所依赖的字段**（性格、需求、气质等被评测的角色事实）。
2. 若确认不影响评测：更新 pin，并在夹具旁新增变更记录 `pin-changes.md`，写明**每个文件的旧哈希、新哈希、旧来源提交 `19551f49`、新来源提交 `8af22a6a`、判断依据**。
3. 若影响评测：**停止并报告**，不要更新 pin。
4. 提交说明首行带 `[shared-asset]`（这三个文件是共享档案，**不要修改它们本身**，只改对它们的 pin）。

### 三.2 development.yaml（换行）与全体 pin 的口径 [用户已决定]

**哈希前规范化为 LF**：把 `\r\n` 统一为 `\n` 后再算 SHA-256。

- 作用于 `prepare_character_evaluation.py` 的 `_sha`，以及**所有读取这些 pin 的位置**（先 grep 确认全部位置，不要只改一处）。
- `development.yaml` 的 pin 改为其 **LF 规范化后的哈希**。
- 加测试证明：同一文件的 LF 与 CRLF 两种形态哈希相同；规范化后内容改变则哈希改变。
- **不改**证据压缩包等其他字节哈希的用途（`evolution.py`、`build_development_reviewer_package.py`、`harness.py` 里的 `read_bytes()` 哈希用于不同目的，不在此范围，**先确认再决定是否一并改，不要擅自扩大**）。
- 原因：本机 `core.autocrlf=true`，同一份提交在不同检出里字节不同，字节哈希使夹具结果依赖检出者的 git 配置。

### 三.3 无法归因的两个 pin [用户已决定]

**接受当前文件为新基准，但必须留取证记录。**

- 我已查过：所有分支、reflog、stash 关联提交、144 个悬空 blob，对每个版本试了 LF/CRLF/原样三种变体，**均无匹配**。pin 写入于提交 `666bbcdd`（2026-10-21，"consolidate October mainline workspace"），很可能算于一份未提交的工作区状态，**无法还原**。
- Codex 要写 `pin-forensics.md`（放在夹具同目录），内容：查找范围、无匹配的结论、**旧哈希、新哈希（按 §三.2 口径）、新基准所在提交**，并声明：

  > **10 月那一轮评测的输入版本不可验证，引用其数字须带此说明。不得声称"当前文件就是当时的输入"。**

- **Codex 不需要重做我已做的查找**，只需把上述结论与证据位置写成文档；若想复核，可对 `git log --all --reflog` 重跑，不要求。

## 四、v4 runner：已不是失败，不要改

G0 分类文档把 `test_character_development_v4_runner.py` 的 18 个节点记为 F014–F031 失败，原因是 `run_character_development_v4.py` 传 `cognition_policy={}`，而 `CognitionPolicy` 有 9 个必填字段。

**在当前 HEAD 上这 21 个节点全部通过**（`junit.xml` 实测）。`run_character_development_v4.py:124` 至今仍传 `'cognition_policy': {}`，所以**不是工具被改成构造完整策略**。修复来自提交 `ace35ff3`（"fix(evaluation): prepare historical v4 recall explicitly"），它改的是 v4 历史召回准备路径。**我没有读它的 diff，不能说明它具体如何使这些节点通过。**

对 Codex：
- **不要修改** `run_character_development_v4.py` 里的 `cognition_policy`，也不要放宽 `CognitionPolicy` 的必填校验。
- 只做一件事：读 `git show ace35ff3`，用一两句话说明这 18 个节点为什么现在通过、`cognition_policy={}` 为什么不再触发校验失败。**若发现 `{}` 仍会在真实路径上触发校验失败，只是被测试侧绕过了，要报告，不要自行处理。**

> 教训：分类文档日期早于当前 HEAD，不能直接当作当前事实。本任务书所有"失败"均以 §二 的新基线为准。

## 五、类别 C：不在 P0 范围

- F007：`runtime_loop.py` 发布的语义意图已归一化为 `observe_target`，旧断言要求 `observe`。**P0 不改**；若 Codex 发现它阻塞 P0，报告。
- F064：legacy payload 在 `model_gateway.py:55` 被强制要求 `frame_digest` 与 `turn_id`。同上。

## 六、约束

1. **不改产品行为**：P0 不修改 `backend/app/` 下任何产品代码。若必须改，先停下并报告。
2. **不碰受保护分支**：`codex/g0-b3-ingress-20261109`、`codex/g0-blockers-20261109`、`backup/pre-large-file-cleanup-20260916` 不得 rebase、squash、改写、删除。只在 `character-line/laya-completion` 上做普通提交。
3. **每个阶段性提交导出 `git bundle`**：`git bundle create D:\cl-laya-evidence\bundles\<提交短号>.bundle character-line/laya-completion`。不推送到公开远端，不使用镜像站或第三方中转。
4. **不使用 `python -I` 跑测试**。
5. **共享资产标注**：对 `assets/characters/profiles` 或 `dossiers` 的任何改动，提交说明首行带 `[shared-asset]`。本任务**不应修改它们本身**，只更新对它们的 pin。
6. **与 `/ws` 相关的改动**：P0 不应涉及；若涉及，标 `[ws]` 并停下。
7. **结构与语义不混提交**：pin 更新、哈希口径改动、取证文档分成独立提交。
8. **不得静默刷新语料哈希**：任何 pin 的更新都必须有记录（旧哈希、新哈希、来源提交、依据）。
9. **回归口径**：对照 `baseline-4a0205cb-newenv` 的失败集合逐节点比较。P0 完成后，**类别 A 的 15 个节点应转为通过；类别 C、D 的 3 个节点结果不得变化；其余 2175 个已通过节点不得变为失败。**
10. **核对再动手**：本任务书里凡标注"我没有读"的地方（如 `ace35ff3` 的 diff），先自己核对，不要采信。

## 七、完成判据

- [ ] 类别 A 的 15 个节点转为通过。
- [ ] `char_a/b/c` 的 pin 已更新，并附 `pin-changes.md`（旧哈希、新哈希、来源提交、依据）；或已停下报告。
- [ ] 哈希口径已改为规范化 LF，覆盖全部读取这些 pin 的位置，附 LF/CRLF 等价测试。
- [ ] `development.yaml` 的 pin 为 LF 规范化哈希。
- [ ] `pin-forensics.md` 已交付：含新旧哈希、新基准提交、"10 月评测输入不可验证"声明。
- [ ] `ace35ff3` 的作用已说明；`run_character_development_v4.py` 与 `CognitionPolicy` **未被修改**。
- [ ] 用同一环境、同一启动方式重跑，提供**逐节点前后对照表**。
- [ ] 每个阶段性提交已导出 bundle。
- [ ] 没有修改 `backend/app/` 与受保护分支。

## 八、之后的步骤（不在本任务书内）

P1 地基缺陷（`_activation_world_ref`、缺认知层必须拒绝、F043 召回预算裁掉新证据）、P2 智力调节、P3 `score`/`noul`（先 S1、N1）、P4 感知通路、P5 各 Owner 垂直切片，见[总路线](2026-11-11-character-agent-completion-master-roadmap.md)。P0 结果出来后再逐个出任务书。

---

## 附：用户决定记录

| 日期 | 决定 |
|---|---|
| 2026-11-11 | pin 口径：哈希前规范化为 LF |
| 2026-11-11 | 无法归因的两个 pin：接受当前文件为新基准，留取证记录 |
| 2026-11-11 | `test_cli_exports_raw_diagnosis_and_cleans_owned_scope`：不纳入 P0，环境加 `PYTHONUTF8=1` |
| 2026-11-12 | 交付 Codex 执行 |
