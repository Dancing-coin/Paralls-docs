# 角色智能体补全线 · SPEECH-IO：ASR 新增与 TTS 第二、三提供方任务书

- 日期：2026-11-14
- 状态：**可交付 Codex 执行。** 用户决定（2026-11-14）：ASR 与 TTS 都采用 **DeepSeek 与 MiniMax 双方案**；ASR 没做就补。
- 性质：任务书，不是实施记录。
- 工作树：`D:\cl-laya`；从 `96fc7a1d` 新建分支 `character-line/speech-io`（只允许一个 Codex 线程同时使用该工作树）。
- 基线：全量 `backend/tests` 为 10084 通过 / 6 失败（P1.5 终态；失败为 Task45、F064、calibration_preclosure、ws_protocol、缺 tokenizers、Task8 Godot）。逐节点证据 `D:\cl-laya-evidence\p1-5-char-c-skills-20261113\T7c\full.xml`。
- 上级：[总路线](2026-11-11-character-agent-completion-master-roadmap.md)

证据标记：**[证实]** 我或只读核查读过代码；**[研究]** 搜索摘要，未读原文；**[推断]** 我的判断；**[未核实]** 需 Codex 确认。

## 一、现状

| 项 | 事实 | 状态 |
|---|---|---|
| ASR | `backend/app` 里对 asr、speech_to_text、transcrib、recogni 的搜索**零匹配**。玩家说话入口只有文本：`DialogueSubmit(target_actor_id, content, context_hint)`（`backend/app/models/player_input.py`） | [证实] |
| TTS | 已有。`services/tts_service.py` 的 `TTSProvider` 协议：`synthesize(*, content, voice_id, presentation_instruction) -> bytes`。已有适配器：OpenAI 兼容、DashScope（只认模型 `qwen-audio-3.0-tts-flash`）。`config.py:72` 的 `tts_mode` 取值 `stub / openai_compatible / dashscope_http`；配置走 `TTS_PROVIDER_ENDPOINT / API_KEY / MODEL / TIMEOUT_SECONDS`，密钥字段 `repr=False, exclude=True`；`TTS_REQUIRE_REAL=1` 时禁用 stub 兜底 | [证实] |
| TTS 输出约束 | 文件里有 `_inspect_pcm_wav(wav_bytes, expected_sample_rate_hz)` 和 `tts_output_sample_rate_hz`（默认 24000），推断适配器须返回 PCM WAV 且采样率一致 | [推断]，Codex 先确认校验的确切行为 |
| 说话执行路径 | 说话类意图经 `build_commands_from_execution_plan` → `main.py` 的 `character_agent_execution` → `_handle_character_agent_speech_action`（约 7457）→ `character_service.tts.synthesize` → `record_dialogue_response` | [证实，核查子智能体回传] |
| 玩家文本进入角色信息 | `main.py` `_dialogue_submit_to_character_perceived_event`（约 7531）把 `DialogueSubmit` 变成 `perceived_summary = 'X对你说："…"'`、通道 `auditory` 的 `CharacterPerceivedEvent` | [证实，同上] |

## 二、提供方（全部是线索，不是合同）

- **MiniMax** [研究]：搜索结果指向官方文档页面。ASR 模型 `asr-1.0`，`POST https://api.minimax.io/v1/speech_to_text`，multipart（`model`、`file`、`response_format`、`timestamp_level`、`stream`），Bearer 鉴权。T2A 同步 `POST https://api.minimax.io/v1/t2a_v2`，模型 `speech-2.8-hd/turbo`、`speech-2.6-*`、`speech-02-*`，格式 mp3/pcm/flac/wav，单次不超过 10000 字符。**文档内部不一致：** 指南代码示例用 `api.minimax.cn`，参考页用 `api.minimax.io`，区域/账号决定用哪个。
- **DeepSeek** [研究，来源弱]：只在二手报道里看到"约 2026-11-13 发布独立 ASR、TTS API"（输入 WAV 或 Ogg Opus，输出 wav 或 pcm）。**官方文档我没读到。** 端点、模型名、鉴权、限额、计费全部未核实，**不得照二手来源写代码**。

## 三、设计默认（我定，用户可改）

| # | 决定 |
|---|---|
| D1 | "双方案" = 两个提供方都实现，**按配置选择**；**不做跨提供方自动故障转移**，失败就显式失败（TTS 沿用既有 stub 兜底行为不变）。理由：与项目的失败关闭风格一致，也避免静默换了声音或识别结果 |
| D2 | 范围 = 后端服务、协议、测试。**不含** Godot 麦克风采集（线 3 暂停）、流式 ASR/TTS。**声音克隆、音色设计、声音管理原先排除，现已由 §十 取代，作为第二阶段（Task 5 至 9）纳入，先研究后停下确认** |
| D3 | ASR 结果**走现有的 `DialogueSubmit` 路径**，不新增感知路径。即：音频 → ASR → `DialogueSubmit(content=转写文本)` → 既有流程 |
| D4 | 隐私：**不落盘原始音频**；日志不写音频字节与完整转写文本，只写长度和摘要哈希 |
| D5 | 失败语义：转写失败、空文本、超限、格式不符都明确拒绝并带原因码，**不得伪造文本，也不得回退成 stub 文本** |
| D6 | 密钥只经环境变量或 `.env.*` 文件，字段 `repr=False, exclude=True`，不提交、不进日志。**Codex 不索取、不读取密钥值**；真实调用的冒烟由用户自己执行 |

## 四、任务（每个 Task 一个提交，RED 与 GREEN 的原始输出都贴）

**Task 0（先研究，再决定能不能继续）：** 阅读 DeepSeek 与 MiniMax 的**官方**文档，把 ASR、TTS 的端点、鉴权、请求与响应格式、音频格式、限额、错误码、区域/域名摘录存到 `D:\cl-laya-evidence\speech-io-20261114\docs\`，附 URL 与读取时间。
- DeepSeek 的 ASR/TTS 官方文档读不到，或与上面的线索矛盾：**停下来报告**，不要凭二手来源实现，不要用第三方封装当依据。
- MiniMax 的 `.cn` 与 `.io` 取哪个：端点作为配置项，不写死；报告里写清两个域名各自对应的账号区域。
- 产出一页 `design-note.md`：两个提供方在 `TTSProvider` 与新 `ASRProvider` 下各自的映射、需要的新配置项、音频格式转换需求（例如 PCM 加 WAV 头）。**写完停下，等我确认再做后面的 Task。**

**Task 1（TTS 适配器）：** `tts_service.py` 新增 `DeepSeekHttpTTSProvider`、`MiniMaxHttpTTSProvider`，遵循 `TTSProvider` 协议；`config.py` 的 `tts_mode` 增加 `deepseek_http`、`minimax_http`；端点、密钥、模型沿用 `TTS_PROVIDER_*`，不新增密钥配置。
- 返回值必须通过既有的 PCM WAV 与采样率校验。需要转换时只用标准库，**新增第三方依赖先问**。
- 每个适配器至少 3 个测试：正常（假 HTTP 响应）、边界（超长文本、空文本）、失败（4xx、5xx、超时、畸形响应、缺密钥）。**测试不得访问真实网络。**
- 不改 `DashScope`、`OpenAI 兼容` 适配器与 `TTSService` 既有行为。

**Task 2（ASR 服务）：** 新增 `services/asr_service.py`：`ASRProvider` 协议（输入音频字节、格式、采样率、语言提示；返回文本、语言、提供方、模型、耗时），`ASRService`，以及 `DeepSeekHttpASRProvider`、`MiniMaxHttpASRProvider`。`config.py` 新增 `asr_mode`（`disabled / deepseek_http / minimax_http`，默认 `disabled`）、`asr_provider_endpoint`、`asr_provider_api_key`、`asr_provider_model`、`asr_provider_timeout_seconds`、`asr_max_audio_bytes`、`asr_max_audio_seconds`。环境变量命名与加载方式照 TTS 的写法（`ASR_*`）。
- `disabled` 时调用即显式报错，不得返回空文本。
- 同样 3 类测试，假 HTTP，用标准库 `wave` 生成合成音频。

**Task 3（协议与接线）：** 新增公开 `/ws` 消息，**必须带 pydantic 模型**（仓库规则）：`DialogueAudioSubmit`，继承 `PlayerInputBase`，字段含 `target_actor_id`、`audio_base64`、`audio_format`（本阶段只接受 `wav`）、`sample_rate_hz`、`language_hint`、`context_hint`。
- 在 `_parse_player_input`（`main.py` 约 7247）注册新的 `intent_type`；先校验大小与格式，再调用 ASR，成功后构造 `DialogueSubmit` 交给既有处理路径。
- 回给客户端的 ack 带转写文本与提供方元数据。失败时带原因码。
- **不得改动 `DialogueSubmit` 的字段与既有路径的行为。**
- 测试：正常（假 ASR 提供方→文本→进入既有对话流程，断言生成的 `CharacterPerceivedEvent` 与同文本的 `DialogueSubmit` 一致）、边界（超限、空音频、采样率不符）、失败（ASR 失败、`disabled`、空转写）。

**Task 4（全量对比与文档）：** 对整个 `backend/tests` 全量运行，与基线逐节点比较：不得有新增失败，剩余失败恰为那 6 个。更新一份仓库内的说明文档（位置由你选，回传里说明）：新增配置项、环境变量、如何自行做真实冒烟、未做的范围。

## 五、边界与约束

- 允许改：`services/tts_service.py`、新增 `services/asr_service.py`、`config.py`、`models/player_input.py`（只新增模型）、`main.py`（只在 `_parse_player_input` 与对话提交入口接线）、`backend/tests/` 下新增 `test_speech_io_*.py`、一份说明文档。
- 需要先问：改任何既有测试；新增第三方依赖；改 `DashScope`/`OpenAI 兼容` 适配器；改 `character_service`、`runtime_loop.py`、候选与 L4 相关代码；改 `DialogueSubmit` 字段。
- 不 rebase、squash、改写、删除三个受保护分支（`codex/g0-b3-ingress-20261109`、`codex/g0-blockers-20261109`、`backup/pre-large-file-cleanup-20260916`）；不推送，不用镜像站；每个阶段性提交导出 `git bundle` 到 `D:\cl-laya-evidence\bundles\`。
- 被权限分类器拦截时，停下来说明，不换方式绕过。结论只写 [证实] 或 [未核实]。

## 六、回传要求

1. Task 0：官方文档摘录路径、每个提供方的端点与格式事实、`design-note.md`，以及与本文线索不一致之处；
2. 每个 Task 的提交哈希与 bundle；RED 与 GREEN 原始输出；
3. 全量逐节点对比结果；
4. 明确列出**没有被真实调用验证过的部分**（假 HTTP 通过不等于真实提供方可用）；
5. 所有 [未核实] 项的结论。

## 七、不在本任务内（记录）

- Godot 端麦克风采集与音频发送（线 3，暂停）。
- 流式 ASR、流式 TTS（两家都有流式接口，v2 再做）。
- **谁来写说话内容**：核查子智能体回传里，说话意图的 `content` 取自 `interpretation.interpreted_summary`，以及 `speech_state.utterance_request`，再兜底到 `expected_observation["summary"]`。Laya 只选"说什么类型的话"，**具体台词由谁生成，我没核实**。这不影响本任务，但会影响交流候选的设计，另行处理。
- 信息筛选按角色设定与情况条件判断"谁获得什么信息"：当前实现的 `per_character_percept_filter` 并不使用角色档案，距离在生产调用里默认 0。另行处理，未来新建信息传播 Owner 时一并设计。

## 八、Task 0 结论与决定（2026-11-14）

Task 0 已完成：DeepSeek 与 MiniMax 国际站的官方文档已读（`D:\cl-laya-evidence\speech-io-20261114\docs\`，DeepSeek 两份我读了原文，MiniMax 国际站我用关键词核对了设计说明里的断言）。**用户补充：应用会在国内和国外分别使用，两个区域都需要。**

### 8.1 地域

| 提供方 | 国际 | 国内 |
|---|---|---|
| DeepSeek | `https://api.deepseek.com`，ASR `POST /v1/tools/asr`，TTS `POST /v1/tools/tts` [证实，官方文档] | 同一端点；有没有区域限制未见官方说明 [未核实] |
| MiniMax | `https://api.minimax.io`（可选 `api-uw.minimax.io`），ASR `POST /v1/speech_to_text`，TTS `POST /v1/t2a_v2` [证实，官方文档] | **未核实。** 国内平台域名是 `platform.minimaxi.com`（我用浏览器打开，页面与备案信息确认，邮箱 `api@minimaxi.com`），但这是脚本渲染的单页应用，文档正文读不到。国内 API 主机、鉴权、请求是否多出额外参数，一概没有官方证据 |

- **我的疑虑，来自记忆，未核实：** 国内 API 域名族似乎是 `minimaxi.com`，而早先搜索摘要说指南示例用 `api.minimax.cn`，两者矛盾；MiniMax 国内接口历史上似乎要求额外的账号参数（我记得叫 GroupId）。**不得据此写代码**，必须有国内官方文档原文。
- **部署模型（我的理解，待用户确认）：** 国内、国外是**分别部署**，一个后端实例使用一套区域配置，不是同一个实例按玩家区域切换。因此端点、鉴权等都是**配置项**，不需要每请求选择提供方。
- **范围：** DeepSeek 两项（TTS、ASR）与 MiniMax 国际版（TTS、ASR）可以实现。**MiniMax 国内版先留出配置位，不实现、不猜**，等用户提供国内官方文档原文（用户在国内账号的控制台文档页复制 T2A 与语音转文字两页的请求/响应说明即可）。

### 8.2 决定（Codex 按此实现，不再另问）

| # | 决定 |
|---|---|
| R1 | **MiniMax TTS 文本长度严格小于 10000 字符**（官方参考页写 "less than"，另一页写 "up to"，取保守的）；≥10000 拒绝 |
| R2 | **DeepSeek TTS 文本按计费字符数限制**：汉字计 2，其他字符计 1，≤10000；请求体 ≤64 KiB。超限拒绝，不截断 |
| R3 | **DeepSeek TTS 请求 `format=pcm`**（官方明确为 24 kHz、16 位、单声道），用标准库加 WAV 头。构造适配器时要求 `tts_output_sample_rate_hz == 24000`，否则配置错误，**不做重采样**。DeepSeek TTS **不要求 `TTS_PROVIDER_MODEL`**（官方请求没有模型字段）。`voice_id` 只允许 `stella`、`tide`，其他显式拒绝，不得静默用默认声音 |
| R4 | **MiniMax TTS 非流式**，`output_format=hex`，`audio_setting` 请求 wav、单声道、采样率取配置值；hex 解码后必须通过既有的 PCM WAV 校验，位深等不符就显式失败；`base_resp.status_code != 0` 显式失败 |
| R5 | **截断即失败**：DeepSeek 官方说合成中途失败时响应会被截断，网络层读不完整（如 IncompleteRead）视为失败；PCM 长度为 0 或不是 2 的倍数视为失败。干净截断无法检测，写进说明为 [未核实] |
| R6 | **内容审核拒绝**（DeepSeek TTS 的 400 `Content Exists Risk`）：原因码 `provider_content_rejected`，不重试、不跨提供方切换。`TTSService` 既有的 stub 兜底行为不变。**这是产品风险：** 战争题材的台词可能被审核拒绝，需要用户知道 |
| R7 | v1 **不自动重试** 429、503、504，直接带原因码失败 |
| R8 | **ASR 协议只接受 WAV：16 位 PCM、单声道、采样率 ∈ {8000, 16000, 22050, 24000, 32000, 44100, 48000}。** 立体声一律拒绝（DeepSeek 对立体声只识别左声道，会静默丢掉右声道） |
| R9 | **语言提示：** MiniMax 走 `language` 请求头（BCP-47）；DeepSeek 没有语言参数，提示被忽略，ack 里带 `language_hint_applied=false`，不装作生效 |
| R10 | **`ASRResult`：** `text`、`provider`、`duration_ms`、`request_id`（DeepSeek 的 `request_id` 或 MiniMax 的 `trace_id`，可为 `None`）、`language`（**两家都不返回识别出的语言，一律 `None`，不得把提示当结果**）、`model`（配置值，DeepSeek 无模型概念则 `None`） |
| R11 | **`ASR_MAX_AUDIO_BYTES`、`ASR_MAX_AUDIO_SECONDS` 默认取两家文档中较严者：8 MiB、120 秒**；配置可调低，不得超过所选提供方的文档上限（DeepSeek 8 MiB/120 秒，MiniMax 50 MB/500 秒），超过则构造时配置错误 |
| R12 | 日志只记 `request_id`/`trace_id`、音频字节数与时长、耗时，不记音频与完整转写文本 |

### 8.3 产品备注（用户知晓即可）

- DeepSeek TTS 只有两个声音（`stella` 女、`tide` 男），而近场角色约 30 个，角色区分度有限；MiniMax 官方称 300 多个系统声音。这会影响 `tts_voice_map`。
- ASR 转写结果没有置信度字段（两家文档均未提供），所以本阶段**不做低置信度处理**，也不得自己发明阈值。

## 九、MiniMax 国内版（用户 2026-11-14 提供国内文档，我读了语音识别与同步语音合成两页的 OpenAPI 原文）

**本节取代 §8.1 表格里 MiniMax 国内一列和"国内版先留位置不实现"的范围决定。国内版现在要实现。** 用户确认：国内、国外分别部署，**接入方案和价格不同**（价格不进代码）。

### 9.1 国内版事实 [证实：官方国内文档页 `platform.minimax.cn/docs/api-reference/...`，用浏览器读取纯文本版]

| 项 | 国内 | 与国际版对照 |
|---|---|---|
| 主机 | `https://api.minimax.cn`（OpenAPI `servers` 字段） | 国际是 `https://api.minimax.io`（可选 `api-uw.minimax.io`） |
| 鉴权 | `Authorization: Bearer`，**没有 GroupId 或其他账号参数**（我之前的 GroupId 疑虑没有被这两页支持，撤回） | 相同 |
| ASR | `POST /v1/speech_to_text`，multipart，`model`、`file` 必填；`language` 走请求头（BCP-47，支持 20 种）；`wav/aiff/flac/alac/mp3/aac/opus/ogg`；≤500 秒、≤50 MB，超时长返回 400、超大小返回 413；**不支持裸 PCM**；`json` 响应含 `text`、`duration`、`trace_id` | 关键字段一致 |
| TTS | `POST /v1/t2a_v2`，JSON，`model`、`text` 必填，`voice_setting.voice_id` **必填**；`text` 长度**小于 10000 字符**；非流式 `output_format` 默认 `hex`；`audio_setting.sample_rate` 取值 {8000, 16000, 22050, 24000, 32000, 44100}，`format` 请求侧取值含 `wav`、`pcm`、`mp3` 等，`channel` 为 1 或 2；`base_resp.status_code` 非 0 为业务失败，已列 1004 鉴权失败、1039 TPM 限流、1042 非法字符超 10%、2013 参数错误 | 关键字段一致 |

- **[未核实] 逐字段对照没有做完整**：我只对了上面这些关键字段。`aigc_watermark`、`voice_modify`、`timbre_weights` 等是否两边都有，未对照。**Codex 要做一次国内页与国际页的逐字段 diff，列出差异。**
- **文档内部不一致：** 响应侧 `extra_info.audio_format` 的取值只列了 `mp3/pcm/flac`，没有 `wav`，而请求侧 `audio_setting.format` 列了 `wav`。**不得相信响应里的 `audio_format` 字段**，只信既有的 PCM WAV 校验；真实是否返回 16 位 PCM WAV 只能由用户真实调用确认。
- **读取方式：** 抓取工具每次先请求 `robots.txt`，在国内站点上不稳定。用浏览器打开页面地址加 `.md`（例如 `.../speech-to-text.md`）能读到纯文本。**读不到就停下来，不要凭记忆。**
- 国内页还有"华北地区建议接入地址"的说明，指向 `platform.minimaxi.com/docs/guides/speech-t2a-websocket.md` 的"接入地址"一节。端点是配置项，不写死。

### 9.2 新增决定

| # | 决定 |
|---|---|
| R13 | **MiniMax 只写一套适配器**，区域差异只在端点配置（`TTS_PROVIDER_ENDPOINT`、`ASR_PROVIDER_ENDPOINT`）。国内、国际各给一份示例环境文件（不含密钥）放进说明文档 |
| R14 | MiniMax TTS 的采样率配置必须在 {8000, 16000, 22050, 24000, 32000, 44100} 内，否则构造时配置错误；请求 `channel=1` |
| R15 | **MiniMax 的 `voice_id` 必填且没有默认值。** 既有默认 `TTS_DEFAULT_VOICE=default` 对 MiniMax 无效：解析结果为空或是占位的 `default` 时，构造或合成时显式报配置错误，**不得静默回退**。是否是有效音色只能靠真实调用确认，不在代码里伪造白名单 |
| R16 | **错误码映射：** `base_resp.status_code` 1004 → 鉴权失败，1039 → 限流，1042 → 非法字符，2013 → 参数错误，各自一个原因码；其他非 0 → 通用提供方错误，带 `status_code` 与 `status_msg`；HTTP 429、5xx 按 R7（不重试，直接失败） |
| R17 | **时长单位：** MiniMax ASR 的 `duration` 是**秒**（浮点，如 26.325），DeepSeek 的 `duration_ms` 是**毫秒**。`ASRResult.duration_ms` 统一为毫秒整数（MiniMax 四舍五入），转换处必须有测试 |
| R18 | MiniMax TTS 国内版请求体里**不要带** `aigc_watermark`，除非用户另行要求（见 9.3） |

### 9.3 需要用户判断的合规事项（不是技术决定）

国内页的 TTS 有 `aigc_watermark` 参数："在合成音频末尾添加音频节奏标识"，默认 false，只对非流式生效。**国内部署是否需要给 AI 合成语音加标识，由你判断**（我不替你做合规结论）。要的话，加一个配置开关即可，只有几行改动，告诉我。

### 9.4 用户列出的其他 MiniMax 能力（流式、双向流式、异步长文本本任务不做；音色复刻、设计、声音管理已由 §十 纳入第二阶段）

流式合成（WSS）、双向流式、异步长文本、音色快速复刻（上传复刻音频、上传示例音频、快速复刻）、音色设计、声音管理（查询可用音色、删除音色）。其中**音色设计与复刻、声音管理**对"约 30 个角色各有不同声音"有价值（DeepSeek 只有 2 个声音），**未来**可作为单独任务；v1 只做同步 HTTP 合成与非流式语音识别。

## 十、音色管理、复刻、设计（用户 2026-11-14："很重要，最好能实现"）与水印开关

**用户回答：** 国内合成音频要加标识（水印开关"要"）；真实调用冒烟"做完再说"。

### 10.1 项目里已有的机制，新功能必须接进去 [证实：我读了 `services/tts_voice_enrollment.py` 与 `assets/tts/README.md`]

- **受控、仅表现层的复刻登记**已经存在：`CharacterVoiceSourceAsset`（`rights_status` 取 `pending / authorised / revoked`、`consent_ref`、`retention_policy`、素材只用 `secure_asset://` 引用）、`VoiceEnrollmentProvider` 协议（`create_voice(source_url, target_model, prefix) -> voice_id`）、`VoiceCloneEnrollmentService`（**未授权或无 `consent_ref` 即拒绝**）、`VoiceEnrollmentRecord`（产物只是 `selection_status="candidate"`、`approved_by=None`）。已有 `DashScopeVoiceEnrollmentProvider`。
- **音色目录与绑定**：`voice_catalog.json`（每个目录只对一个提供方加一个模型有效）、`voice_bindings.json`（每个角色一个已批准绑定）；`selection_status` 必须是 `approved` 才能用于合成；**必须人工试听后批准**；目录里不得放密钥、提供方临时链接、原始音频、未授权声音样本。`tts_voice_catalog_importer.py` 能从 XLSX 生成目录，**只产候选清单，不创建也不批准绑定**。
- 这些是**表现配置**，不改角色档案、对话生成、权威、世界事实与司命。

### 10.2 MiniMax 接口事实 [证实：国内文档 `platform.minimax.cn/docs/api-reference/...` 的 OpenAPI 原文，我读了前 2600 到 5200 字符；国际版这几页**没读**]

| 能力 | 接口 | 要点 |
|---|---|---|
| 上传复刻音频 | `POST /v1/files/upload`，multipart，`purpose=voice_clone` | mp3/m4a/wav，**10 秒到 5 分钟，≤20 MB**；返回整数 `file_id` |
| 上传示例音频 | 同上，`purpose=prompt_audio` | **<8 秒**，≤20 MB |
| 快速复刻 | `POST /v1/voice_clone` | `file_id`、`voice_id` 必填。**`voice_id` 须自定义：长度 8 到 256、首字符必须是字母、仅字母数字 `-` `_`、末位不能是 `-` `_`、不得与已有重复。** 可选 `clone_prompt`、试听 `text`（≤1000 字符，**按 T2A 计费**）加 `model`、`text_validation`（ASR 相似度校验，错误码 1043）、`need_noise_reduction`、`aigc_watermark` 等。**复刻前须先完成个人或企业认证。复刻得到的音色 7 天内未正式调用会被系统删除** |
| 音色设计 | `POST /v1/voice_design` | `prompt`（音色描述）、`preview_text`（≤500 字符，**试听按 2 元/万字符收费**）必填；`voice_id` 可选（不传则自动生成）；返回 `voice_id` 与 `trial_audio`（hex）；可选 `aigc_watermark` |
| 查询可用音色 | `POST /v1/get_voice`，`voice_type` ∈ `system / voice_cloning / voice_generation / all` | **快速复刻和文生音色在"成功用于语音合成"之后才能查到**（未激活查不到） |
| 删除音色 | `POST /v1/delete_voice`，`voice_type` ∈ `voice_cloning / voice_generation`，`voice_id` | **只能删这两类，系统音色不可删；删除后该 voice_id 不可再用** |

### 10.3 与既有协议的不匹配（Codex 在设计说明里提方案，**不得自行改既有协议**）

1. 既有 `create_voice(source_url, ...)` 是"给一个 URL"，MiniMax 是"先上传文件取 `file_id` 再复刻"。适配器需要把签发的 HTTPS 地址下载到**内存**（不落盘）再上传。
2. 既有 `prefix` 规则是 1 到 48 位字母数字连字符，**可数字开头、可连字符结尾、可短于 8 位**，而 MiniMax 要求 8 到 256 位、首字符字母、末位不得 `-` `_`。`voice_id` 的生成规则要在设计说明里给出，并说明碰到不满足时怎么处理。如果必须改既有协议或 `prefix` 校验，**停下来问**。
3. "7 天未正式调用即删除"与"未激活查不到"，与"必须人工试听后批准"之间有时间窗口冲突：复刻出来的音色要在 7 天内被正式调用一次，否则消失。设计说明里要给出工作流。

### 10.4 决定（Task 5 之后的 Task 6 至 9 按此做，不再另问）

| # | 决定 |
|---|---|
| V1 | **形态：库加运维命令行**（放 `scripts/`，风格参照现有 `verify_*` 脚本），**不新增任何公开 `/ws` 消息，不对玩家暴露。** 理由：与既有"受控、仅表现层"的登记设计一致，并避免玩家触发计费和删除 |
| V2 | **复刻必须走既有 `VoiceCloneEnrollmentService`**：`rights_status == "authorised"` 且有 `consent_ref` 才允许；产物只是 `candidate`，**不得自动批准、不得写入已批准绑定**；不改既有 DashScope 适配器与服务的既有校验 |
| V3 | **默认干跑：** 复刻、设计、删除、试听合成都是有费用或不可逆的命令，默认 `--dry-run`：只打印将发送的请求摘要（不含密钥、不含音频字节），不联网；真实执行要显式 `--execute`。试听文本（复刻的 `text`、设计的 `preview_text`）**默认不发送**（按字符收费），要用时显式传入 |
| V4 | **删除的约束：** 只允许 `voice_cloning`、`voice_generation`；**只允许删除本系统登记记录里由我们创建的 `voice_id`**，不得删除账号里别处创建的音色；需要同时给 `--execute` 与 `--confirm-voice-id=<id>`；系统音色直接拒绝；若有已批准绑定指向它则拒绝并列出绑定；删除后把记录标为 `deleted` |
| V5 | **时效与对账：** 记录里保存创建时间与"尚未激活"状态；提供 `reconcile` 子命令，对比登记记录与 `get_voice` 的结果，标出"已过期或缺失"。**只报告，不自动改目录或绑定** |
| V6 | **音色设计：** 输入 `prompt`、`preview_text`、可选 `voice_id`，输出 `voice_id` 与试听音频；试听音频只写到运维指定的**仓库外**目录，不得写入仓库或 `assets/`；产物同样只是 `candidate` |
| V7 | **目录生成：** 用 `get_voice` 的结果生成 `tts_voice_catalog.v1` 目录（系统、复刻、设计），显式传入 provider、model、catalog_revision，输出与既有目录同一 schema，**只产候选清单，不创建或批准绑定**（与既有 XLSX 导入器同一边界）。schema 以 `tts_voice_catalog_importer.py` 与 `assets/tts/voice_catalog.example.json` 为准 |
| V8 | **试听：** 提供 `audition` 子命令，用普通 TTS 服务以指定音色合成一句固定试听语，写到仓库外目录。它同时就是"正式调用"，能激活复刻音色。默认干跑 |
| V9 | **素材与同意：** 不得把任何真人音频提交进仓库；复刻只用已登记 authorised 的素材；测试一律用标准库 `wave` 生成的合成音频加假 HTTP，不得访问真实网络 |
| V10 | **区域：** 国内页写"复刻前须先完成个人或企业认证"，这是用户的账号动作，不是代码问题。国际版同样的接口是否一致、是否有同样前置，**Codex 读国际文档逐接口 diff 并按区域差异记录**，端点仍然只是配置 |
| V11 | **水印开关（用户要求）：** 新增配置 `TTS_AIGC_WATERMARK`（布尔，**代码默认 false**）。为 true 时，MiniMax 的**非流式**合成、复刻试听、设计试听请求带 `aigc_watermark: true`（国内文档写明该参数仅对非流式合成生效）。**国内示例环境文件设为 true，国际示例设为 false。** **DeepSeek 没有此参数：开关为 true 时 DeepSeek 适配器构造即配置错误，不得静默忽略**（否则运维会误以为已加标识）。国际 MiniMax 是否有该参数 [未核实]：Codex 读国际文档确认，国际端点不支持而开关为 true 时由提供方的错误如实暴露（映射为原因码），不做按域名猜测。**它会在音频末尾追加标识，对音频长度与 PCM WAV 校验的影响未核实**，Codex 先看官方说明，判断不了就记 [未核实]，由用户真实调用确认 |
| V12 | **TTS 适配器必须声明 `TTSProviderCapabilities`**（参照 DashScope 适配器 `tts_service.py` 约 115 到 122 行：`supported_models`、`supported_catalog_contracts`、`catalog_revision_policy`、`supports_presentation_instruction`），否则音色档案机制用不了新适配器。两家都不支持 `presentation_instruction`，传入时显式报错，与 DashScope 一致 |

### 10.5 新增任务（接在 Task 4 之后，同一分支，同样每个 Task 一个提交）

- **Task 5（先研究，写完停下等确认）：** 读 MiniMax **国内与国际**两个站点上这些接口的官方文档（上传复刻音频、上传示例音频、快速复刻、音色设计、查询音色、删除音色，以及它们依赖的文件管理上传接口），把摘录存到 `D:\cl-laya-evidence\speech-io-20261114\docs\`，做逐接口 diff；写 `design-note-voice.md`：§10.3 三个不匹配各自的方案、复刻到批准的工作流（含 7 天窗口）、新增配置项、`voice_id` 生成规则。**读不到就停下来，不要凭记忆。DeepSeek 文档里有无复刻或设计能力也请一并说明（我读到的只有两个固定声音）。**
- **Task 6（声音管理）：** MiniMax 客户端：`get_voice`、`delete_voice`；`reconcile`；目录生成（V7）；删除的全部约束（V4）。
- **Task 7（音色设计）：** V6。
- **Task 8（音色复刻）：** 上传两个音频、`voice_clone`；以 `VoiceEnrollmentProvider` 接入既有登记服务（V2、V3）；若 §10.3 的不匹配需要改既有协议，**停下来问**。
- **Task 9（命令行、试听、文档、全量对比）：** `scripts/` 下的运维命令行（子命令：`list`、`catalog`、`design`、`clone`、`delete`、`reconcile`、`audition`，默认干跑）；说明文档补充：配置项、国内与国际示例环境文件、复刻与设计的计费提示、7 天窗口、水印开关、如何自行真实冒烟；再对 `backend/tests` 全量逐节点对比基线，不得有新增失败。

测试：每个新接口至少正常、边界、失败各一个；**假 HTTP，不访问真实网络**；删除与复刻的约束（V2、V4）各至少一个"被拒绝"的失败测试。真实调用的冒烟用户"做完再说"，Codex 回传里要明确列出**所有没被真实调用验证的接口**。

### 10.6 本节没有核实的

- 国际版这几页文档。
- 复刻、设计、查询响应的完整结构：我读的是前 2600 到 5200 字符，响应部分（试听链接、敏感内容字段等）被截断。
- DeepSeek 是否有复刻或设计能力：我读的文档里没有。
- `aigc_watermark` 对音频格式的影响。

## 十一、音色设计的提示词来源（用户 2026-11-14：允许打开"从角色档案自动生成描述"的功能；默认为预设加编辑；国内认证"不急"）

本节补充并修订 §十 的 Task 7（音色设计）。

### 11.1 决定

| # | 决定 |
|---|---|
| V13 | **提示词来源有三种，由 `design` 命令的 `--prompt-source` 选择：** `preset`（默认）、`file`（人工编辑后的文本文件）、`profile`（从角色档案自动生成，**功能开关**）。**默认流程 = 预设加编辑：** 从预设库选一条，导出为可编辑文本，运维修改后用 `--prompt-source file` 提交。`profile` 来源只有 `VOICE_DESIGN_PROFILE_GENERATION_ENABLED=true`（代码默认 false）时才可用，未开启时拒绝并给出原因码 |
| V14 | **预设库：** 新增预设文件的 schema 与示例文件 `assets/tts/voice_design_presets.example.yaml`（契约名与风格照既有 `tts_voice_catalog.v1` 的写法）。每条含 `preset_id`、`label`、`prompt`、`language`、`status`。Codex 只写 3 到 4 条**中性的示例**（不涉及任何真实人物、不涉及本项目角色设定），`status` 为 `example`，文字由用户审阅修改。不替用户写角色专属的预设 |
| V15 | **自动生成（开关打开时）用确定性模板，不调用任何模型。** 理由：可测试、可复现、不花钱、不把角色设定发给对话模型的提供方。**如果将来要用大模型生成描述，是单独的任务**（涉及隐私、成本和非确定性），不在本任务内 |

### 11.2 自动生成器的约束

- **只读白名单字段：** `identity_core.occupation_role`、`style_expression_bias_layer.speech_style`、`style_expression_bias_layer.silence_pattern`。**不读** `gesture_bias`、`posture_bias`（那是肢体而不是声音）、**不读** dossier、私有记忆、世界状态、`canonical_name`。
- **档案里没有性别与年龄字段 [证实：档案模型与 `char_c.yaml`]。生成器不得推断**，不得根据名字、职业或任何其他字段去猜。**`--gender` 与 `--age-band` 必须由运维显式传入，缺失则拒绝生成。**
- **生成物只是草稿：** 打印出来，并写到运维指定的**仓库外**目录的文本文件里；**不自动发送**。真正发送仍要走 `design --prompt-source file --execute`。每次 `design` 的干跑都要把**最终将发给提供方的完整提示词**打印出来，并提示"此内容将发送给第三方"。
- **语言：** 模板为中文，档案字段原文**原样引用**，不做自动翻译。档案字段目前是英文（如 `speech_style: bright and teasing`），**英文描述对 MiniMax 音色设计的效果 [未核实]**，需要真实调用才知道，用户可以在草稿里手工改。
- **隐私与内容审核：** 生成的提示词含角色设定文字，会发送到第三方。提供方可能对内容审核拒绝，按原因码处理，不重试。

### 11.3 测试（Task 7 增加）

- 模板确定性：同样的输入，两次生成逐字相同。
- 缺 `--gender` 或 `--age-band` 时拒绝，且**不产生任何输出文件**。
- 开关关闭时 `--prompt-source profile` 被拒绝。
- 白名单之外的字段不会出现在生成物里：构造一个档案，在 dossier、`canonical_name`、`gesture_bias` 里放可辨认的标记串，断言生成物不含它们。
- 预设库的 schema 校验：缺字段、重复 `preset_id` 都拒绝。
- 默认路径（`preset` 加 `file`）与 `profile` 路径最终发出的请求体字段一致，只有 `prompt` 内容不同。
