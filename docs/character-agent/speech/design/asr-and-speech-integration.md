# 本地 ASR 与角色语音完整接入设计

- 日期：2026-11-16；状态：**设计草案，未实施**。
- 用户要求：增加本地 ASR；参考成熟实现补全 ASR/TTS 接入；Vivix 不考虑；不以真实提供方测试或模型横评作为设计、适配开发及 P3 启动的统一前置。
- 已定音色规则：重要角色专属；不常同场的普通角色允许复用；分配后固定。见[音色池设计](voice-pool.md)及[分配计划](../plans/voice-pool-implementation.md)。
- 原任务书：[SPEECH-IO](../../../superpowers/plans/2026-11-14-character-agent-speech-io-asr-tts-task.md)。其中“客户端收音不在范围”由本次**设计范围**扩展；提供方、区域、音色资产与权威边界继续沿用。本文不表示原任务书 Task 5–9 已完成，也不启动 P3。
- 实施位置：后端与 Godot 参考端在 `D:\cl-laya`；产品 UE 端在 `D:\Users\User\Documents\Unreal Projects\Guoshang`。当前后端另有未提交的 E6 出口保护工作，本设计不修改或收口那批代码。

## 1. 目标与成功标准

玩家按住说话键，向选定角色说一段话；松开后得到最终识别文本，角色沿既有认知与表达路径回应，使用固定音色合成，并从角色所在位置播放。录音、识别、对话、合成、播放分别有明确状态；用户可以取消，过期结果不会重新发声或触发角色回合。

首版采用整句、半双工。自动开麦、边说边出字、边生成边合成、AEC 回声消除及全双工插话属于后续独立增量。这里的“完整”指首版每一段都有 owner、接缝和失败处理，不表示首版包含所有实时语音能力。

设计交付标准：接口和缺口可定位，实施有顺序，无需先部署多个模型比较。运行交付另区分“离线合同通过”“真实服务接通”“真实麦克风及空间播放通过”；前一种证据不替代后一种。

## 2. 当前已有与尚缺

以下为 2026-11-16 静态源码核查；没有运行模型、录音或调用提供方。

| 段 | 当前代码 | 本次要补的接缝 |
|---|---|---|
| 音频输入 | `backend/app/models/player_input.py` 已有 `DialogueAudioSubmit`；`main._audio_submit_to_dialogue` 校验完整 WAV 后转成 `DialogueSubmit` | 客户端录音生产者；请求生命周期；ASR 前后连接/身份复核 |
| ASR | `services/asr_service.py` 有 disabled、DeepSeek/MiniMax HTTP 适配器与 WAV 校验 | 独立的本地适配器，不能只替换云端 URL |
| 会话/认知 | 既有 DialogueSubmit、dialogue coordinator、activation 与取消路径 | ASR 最终结果只交付给仍有效的会话；识别成功不等于角色接纳 |
| 台词 | P2 composer/模板已有；E6 全出口补全另有未提交工作 | 集成前引用 E6 的最终结论，不把当前未提交实现当已验收 |
| TTS | `tts_service.py` 已有 OpenAI 兼容、DashScope、DeepSeek、MiniMax，返回完整 PCM WAV；支持档案/目录/批准绑定 | 音色池发布、MiniMax 管理任务；真实失败与 stub 区分；有界调度 |
| Godot 播放 | `scripts/audio/SpatialVoiceController.gd` 可用 AudioStreamPlayer3D 播放；`scripts/autoload/BackendBridge.gd` 接收对话 | 收音、重采样、排队、停止、完成回调和日志脱敏。当前 play() 后的日志及 stub auditory fact 都不能证明真实听见 |
| UE | 搜索 `Source/Config` 未发现 AudioCapture/AudioMixer/ASR/TTS/WS 的 C++ 接入 | 必须先查既有 Blueprint/插件与后端桥接，再接 UE 音频适配；本次未检查实时编辑器，不能据 C++ 零匹配断言整个工程没有桥接 |

另外两处已定位的问题：`main.py` 在接收循环内 `await asyncio.to_thread(_audio_submit_to_dialogue, ...)`，同一连接此时无法继续读取取消消息；ASR ack 里的 `request_id` 是提供方 ID，不保证等于玩家请求 ID。`BackendBridge.gd` 对非 dialogue_response 消息直接记录 raw_text，会把含 transcript 的 ASR ack 写入普通日志。

## 3. 方案比较与本次建议

以下选型为执行者建议，用户尚未确认具体模型或实现。

| 方案 | 价值与代价 | 本轮定位 |
|---|---|---|
| **whisper.cpp 独立本地服务** | Windows/C++/CPU 路线，直接复用整句 HTTP 示例；与后端 Python、UE 解耦。仍需转换音频、固定服务版本与模型 | **首版主线** |
| FunASR + SenseVoiceSmall，或 sherpa-onnx SenseVoice | 中文短句、CPU/ONNX 或服务部署的成熟备选；模型/SDK/示例服务器字段不同，需要单独适配 | 主线准确率/资源不适合时显式换配；本轮不同时实施第二套 |
| faster-whisper + Speaches | 现成 Python 服务和 OpenAI 风格接口；GPU 部署需考虑 CUDA/cuDNN 与 UE 资源共用 | 未来已有 Python/GPU 服务部署环境时替换，不在主后端装一套重推理依赖 |

首版建议 `whisper.cpp + 多语 small 的 Q5_1 量化模型`，CPU、4 个推理线程、单模型常驻、单个在途识别。不是 `.en` 英语专用模型。该型号是起步配置，**不是已经验证的中文效果或实时性能结论**；操作者可显式换成其他已适配的多语模型，不做自动降级或下载。

保留 `disabled / deepseek_http / minimax_http`，新增 `whisper_cpp_http`；一个后端实例按配置选一种。国内外部署仍各自配置账号区域。没有“本地失败自动上传云端”行为。

“本地”指模型运行在后端同机的 sidecar，首批 UE 与后端同机时即为本机识别。若以后后端部署到远端，音频仍会从客户端传到后端，不能宣传为端侧离线识别。真正端侧 ASR 的上传文本合同另行设计。ASR 本地也不代表角色认知或 TTS 都在本地；它们仍可调用所选云端服务。

## 4. 分层与职责

```mermaid
flowchart LR
  subgraph Client[客户端呈现 owner]
    M[计划：PTT 收音和 PCM 编码]
    U[计划：录音/识别/播放状态]
    P[Godot 已有 clip 播放；UE 计划接入]
  end
  subgraph Backend[既有后端 owner]
    I[现有 DialogueAudioSubmit；计划补生命周期]
    A[现有 ASRService；计划新增 whisper 适配]
    D[现有 DialogueSubmit / 会话 / 角色认知]
    E[P2 表达已有；E6 另线收口]
    T[现有 TTSService / 固定音色 resolver]
  end
  S[计划：whisper.cpp CPU sidecar]
  V[计划：目录与音色池发布工具]
  C[现有配置的云端 TTS 适配器]
  X[后续：VAD / AEC / 流式]
  M --> I --> A --> S
  S --> A --> D --> E --> T --> C
  V --> T
  T --> P --> U
  X -. 后续扩展 .-> M
```

客户端只采集、提交、呈现与停止本地声音；后端仍负责鉴权、角色认知、表达、提供方与世界权威。ASR 不判断“谁有指挥权”，TTS 不决定“说什么”，音色与声音听感不参与角色身份认证或世界事实写入。

## 5. 本地 ASR 合同与部署

### 5.1 复用接口

保持 `ASRProvider.transcribe(*, audio, audio_format, sample_rate_hz, language_hint) -> ASRResult`。新增 `WhisperCppHttpASRProvider`，复用 `multipart_form.encode_multipart`，不继承要求云端 API key/时长字段的 `_HttpASRProvider`。可独立放 `backend/app/services/asr_whisper_cpp.py`，Settings 与工厂最小接线。

| 输入/输出 | 设计映射 |
|---|---|
| 输入 | 16 kHz、16 位 little-endian PCM、单声道 WAV；当前公共输入模型仍可接受既有采样率，本地适配器只接规范化后的 16 kHz，其他采样率明确拒绝，不冒写文件头 |
| 请求 | `POST http://127.0.0.1:指定端口/inference`；multipart `file=audio.wav`、`response_format=json`、`language`、`translate=false`、`temperature=0`、`temperature_inc=0`；不发送角色档案/私密记忆作 prompt |
| 语言 | 无 hint 传 `auto`；`zh`/`zh-CN`/`zh-TW`/`zh-Hans`/`zh-Hant` 映射 `zh`，`en`/`en-US`/`en-GB` 映射 `en`；首版其余 hint 明确 `language_hint_unsupported`，以后按固定模型能力显式扩表 |
| 返回 | JSON 对象含非空字符串 `text`；去首尾空白，不改写合法“谢谢”等短句。空文本、畸形 JSON、HTTP 错误和连接失败带现有风格的原因码 |
| 元数据 | `provider=whisper_cpp_http`；model 为配置中的模型标识；`duration_ms` 从已校验 WAV 帧数计算，`elapsed_ms` 单独计单调时钟；没有提供方 ID 则 `request_id=None`，`language=None` 保持现有合同，不把 hint 当检测结果 |

首版不把 Whisper 幻觉过滤简化为固定词黑名单。PTT 限时、输入能量/纯静音检查与模型无语音能力用于减少空输入，不能保证所有噪声不产字；重要命令仍受既有权限与角色/世界执行合同限制。自动 VAD 以后接，不以“有 VAD”宣称能去回声。

### 5.2 部署产物

模型只装一份，不按 NPC 数量复制。应用运行不自动下载或更新。部署清单至少记录：whisper.cpp 精确 commit/release、构建后端、可执行文件 SHA-256、模型文件名/来源 URL/SHA-256、语言能力、启动参数与资源配置。实施时从本次读过的上游版本选择固定快照，再存最小请求/响应夹具；不把本文滚动 master URL 当版本锁。

建议独立 `scripts/asr/` 启动/探测工具，默认仅输出配置检查结果，服务启动由显式动作执行。复用 `ASR_PROVIDER_ENDPOINT`、`ASR_PROVIDER_MODEL`、`ASR_PROVIDER_TIMEOUT_SECONDS`；本地无需 API key。默认配置仍是 disabled，启用本地必须显式选择；local 模式只接受 loopback URL，拒绝跳转，避免把音频随重定向发出。容器/远端私网拓扑以后单独配置，不把任意地址叫本地。

服务启动 CPU 模式（上游参数 `--no-gpu`），关闭 `--convert`、debug、realtime transcript 日志；只接已编码 WAV。所读 `server.cpp` 在未开启 convert 时直接从请求内存读音频，convert 分支会写临时文件并启动 ffmpeg，因此本方案不走该分支。默认不跨请求沿用音频上下文，部署时核对固定版本的 no_context 行为；不将 `/load` 或服务端口暴露给游戏客户端或公网。普通日志仅保留请求 ID、长度、阶段、原因码、耗时，不写音频或完整转写。

模型缺失、服务不可达、配置不符就明确不可用；玩家仍可使用既有文字输入。首版不自动拉进程、重试或换云端。首次启动再测 RAM/VRAM，遵守宿主项目的资源门槛；本次不加载模型。CPU 方案减少 GPU 竞争，但不承诺没有 CPU/RAM 开销。

## 6. 收音、取消和最终文本

### 6.1 客户端 PTT

首版目标交互：`空闲 → 按住录音 → 松开识别 → 等待角色 → 播放 → 空闲`。按键名称由客户端输入映射配置，不硬编码角色或关卡路径。

- 打开设备失败/无权限：显示录音不可用，保留文本输入。只在按住期间采集，不常开麦。
- 录音开始固定当前 actor、target、房间与场景；录音中切换目标或离开场景则取消该段，不把已经说出的话悄悄发给新目标。
- 对硬件真实采样率/声道做**实际低通重采样与下混**，再量化为 16 kHz mono PCM s16le，不只改 WAV header。跨帧保持重采样状态；捕获线程只入有界缓冲，不联网或写文件。
- 首版每段最长 **15 秒**，达到上限自动完成同一段并提示。最多约 480044 字节 WAV、640060 字符 base64；音频留内存，用后释放。后端部署限额取 15 秒/500000 字节，既有默认值和云端能力不被全局改写。实际 WS/引擎包预算应覆盖 JSON 头，按至少 1 MiB 单条传输预算验证。
- 零帧/纯零 PCM 不提交；能量门限作为可调输入质量提示，不用它删掉低音量但有效的词。焦点丢失/设备断开/取消键丢弃尚未提交的缓冲。
- 首版每个连接最多一个语音回合。等待时普通按键不再创建第二个请求；明确“取消当前并重新说”才创建新 request_id。
- 播放角色声音时不开麦。明确打断后停止本地角色对白、清空旧对白队列，在音频设备回调确认停止并经过可调尾音等待（初值 200 ms）后录音；录音期间本机角色对白不播放，收到的新 clip 走有界等待队列。耳机优先。此策略不消除环境音/扬声器尾音，不宣称 AEC 或全双工。

### 6.2 后端生命周期

新增的 ASR admission/lifecycle 是后端内部能力，复用现有对话 owner，不建第二个角色回合调度器。

1. 接入时校验消息模型、现有连接身份、房间/scene/受控 actor 与目标可用性，拒绝未授权输入后才做识别。冻结 connection generation、身份绑定 pin、客户端 request_id、actor/target；不能只相信 payload.player_id。
2. 单个后端进程允许一个在途本地 ASR、不设等待队列；忙时明确 `asr_capacity_exceeded`。按连接登记 pending request；在途重复 request_id 不再次调用，完成后重放沿既有幂等约束不得重复触发角色回合。此记录跨 `_audio_submit_to_dialogue` 的瞬时 ASRService 实例共享，不能把并发闸放到每次新建的 provider 实例里。
3. 请求在独立受控任务/worker 执行，WS 接收循环继续工作。ASR 阶段总截止时间建议 30 秒，借用现有可配置 timeout。取消/断连立即失效交付 token；**线程或远端 HTTP 没有实际退出前不释放工作容量**。不能用 cancel Future 冒充底层推理已停；超时关闭连接是否中断模型由固定版本行为决定。
4. 复用已有 `dialogue_stream_cancel`，使其覆盖 pending ASR 和已交付的 dialogue；取消仅针对当前连接名下同一 request_id。ASR 结束后，在同一 owner 接缝内复核连接/授权、generation、目标与 deadline；无效结果直接丢弃，不创建 DialogueSubmit。
5. 有效最终文本沿既有 `DialogueSubmit`；保持 player/actor/target/room/context/request_id，不修改候选 digest、执行合同或世界权限。识别阶段成功回执只代表 ASR 成功；角色回合是否接纳仍看既有对话/执行回执。

ASR 回执拟**新增** `client_request_id` 对齐入站请求；现有 ack.request_id 保留提供方 ID 语义，不静默改义。成功、失败、busy 与 cancelled 都需要客户端关联；`DialogueResponse.request_id` 和既有 stream_end.request_id 继续作为对话关联。应在现有模型目录补 typed ASR ack/cancel payload 并核对读者；这是**待审阅的合同补充**，当前实现并没有这些保证，不新增裸字典公开消息。

可观察阶段分开：ASR 已识别、dialogue 已接纳/完成、audio ready/fallback、客户端播放开始/结束/拒绝。后两者首版是客户端本地状态和证据，不新增播放回执公开消息。客户端停止播放不能撤销已经发生的世界命令；取消后只禁止尚未提交的结果和后续呈现，已提交的事实沿既有规则保留。

## 7. TTS、音色与空间播放

### 7.1 复用提供方与音色资产

运行时继续走 `TTSService.synthesize(actor_id, content) -> DialogueAudio`。音色资产准备与在线合成分开：

1. 优先从已有目录/提供方系统声音建立共享池；重要角色有明确专属绑定。
2. 按[音色池计划](../plans/voice-pool-implementation.md)离线分配、输出撞音报告、整批发布新版本。候选/模型/目录 revision 不一致时不合成；运行时不按同场临时换音色。
3. 库不够再补 MiniMax 查询/设计/克隆/对账工具，沿用原 SPEECH-IO §10–11 Task 5–9，不重写成另一套登记系统。真实接口研究、区域差异和默认 dry-run 保持原任务约束；查询不到未激活声音不直接判已删除。具体时效按固定版官方接口说明落实，不在这里假设管理接口已经实现。
4. 预设加人工编辑仍是音色设计默认；档案生成是默认关闭的确定性白名单投影，不是把完整角色档案上传。通用候选声不是每个普通角色都要克隆一个声音。

TTS provider/model/catalog 仍是一个实例的一致配置。只有两个可用声音的部署不能承诺很多角色同时声音各异；切换到更大音色库必须作为显式资产/配置迁移，不凭空生成可用 voice_id。不添加 ElevenLabs/MOSS 适配器作为首版完成条件。

### 7.2 台词与失败

所有需要发声的路径都应消费完成 E6 检查的最终文本。先拒绝内部摘要、后调用 TTS；不能合成完再删字幕。被 E6 拒绝的回合无发声且带原因码，表现动作沿出口保护任务的既有决定，语音层不新增动作/世界合同。

沿用现有 provider slots、speech lease 与 dialogue coordinator 做 TTS 调度/失效检查，不叠加一个独立的角色调度器。TTS 进行中取消，底层调用可能继续计费；返回时再次检查 lease/token 后才交付 clip。

`tts_audio.v1` 已有 ready/stub/fallback，保留其区别。普通开发模式允许现有 fallback；客户端显示“字幕可用、语音不可用”，不得把 stub 当真实播放通过。需要真实语音演示的配置显式 `TTS_REQUIRE_REAL=1`，不改变所有既有部署默认。

### 7.3 播放预算与队列

现有 base64 payload 最大 1000000 字节：24 kHz、16bit、mono 时，扣除 WAV 头约可容纳 **15.6 秒**。因此首版目标短句，不把提供方的“可发上万字”误当游戏端能播长篇。

- 客户端在解码前检查 payload 预算；解码后验证 PCM/声道/真实采样率/帧数。畸形 WAV 拒绝，不把 24 kHz 数据按 16 kHz 播，也不截断字节凑预算。超预算沿既有 TTS 原因码失败，下一阶段如需分句再定义音频顺序/中断合同。
- 每 actor 最多一个正在播放、两个等待 clip；全客户端最多四个同时播放、八个等待 clip。每 actor FIFO，在全局有空位时按最早有效等待 clip 调度。已获授权的发声到达才参与队列；满时拒绝新等待 clip 并记录 `playback_queue_full`，不抢切正在播的声音。用单调时钟计等待，超过 10 秒丢弃为 `playback_expired`；数字是初版可调预算，不是性能实测。
- 使用现有 response 的 request_id/causation_id 加 actor_id/audio.sequence 作为稳定播放键；取消、场景 generation 变化或目标 Actor 被移除，停止相应播放、清空等待并记原因。重复消息不重复播；场景切换后旧返回不能挂到同名新 Actor 上。去重记录按连接/场景生命周期有界保留，不新增持久化“听过”权威。
- started 只在真实播放器启动后记，finished 由真实播放完成回调记；解码失败/设备失败/取消与 finished 区分。stub 不产生真实播放完成证据。
- 发声/可听范围仍由既有 auditory fact 与权威边界处理；**播放回调不是世界“听见并理解”事实**。现有 Godot stub auditory fact 属既有演示行为，单独标注，不拿它替代真实声学验证，也不在本任务中改其世界语义。

## 8. UE 与 Godot 的实际落点

Godot 端已有桥接与 WAV 播放，可作为后端接缝的参考/合同测试端，但不作为 UE 产品完成的替身。新增 PTT 控制器、PCM 处理与 playback lifecycle；仅最小接入现有 BackendBridge/CharacterActor，避免重写整套输入系统。

UE 产品端按以下边界接入，文件名是拟议落点，先检查实际模块与局部 AGENTS 再确定：

- `Source/mcp/Speech/`：PTT capture component、纯 PCM/WAV codec、speech playback component；UI 经已有输入映射/本地状态订阅，不自行发世界成功。
- AudioCapture/AudioMixer/Procedural SoundWave 或现有项目音频方案负责采集和播放；启用哪些**引擎内建**模块/插件由实施时实际 `.uproject`/Build.cs 与 Blueprint 检查决定。此轮没有启用插件、加依赖、构建或导入。
- 网络层消费同一 `DialogueAudioSubmit`、ASR ack 和 DialogueResponse，不把模型/云端密钥放进 UE。**若后端桥接已有 owner，扩展它；若不存在，先交付 session/身份绑定与 `/ws` 的最小桥接接缝**，不能让音频组件绕过绑定直接请求云 ASR/TTS。
- PCM 缓冲从捕获线程安全交给任务线程，UObject/场景 Actor/音频组件只在规定线程操作；AudioComponent 绑定真实 Actor transform，完成/停止回调更新本地状态，不直接调用角色权威。
- 设备/关卡切换释放本轮音频资源；遵守受保护路径与单 UE 实例规则。不操作 `Saved/`、原始 World Partition 或 `/Game/TopDown/Lvl_TopDown`。

## 9. 主流程与数据边界

```mermaid
sequenceDiagram
  participant U as 玩家/客户端（收音计划新增）
  participant B as 后端入口（现有+计划补生命周期）
  participant A as 本地 ASR（计划）
  participant D as 既有角色对话 owner
  participant T as 既有 TTS/音色绑定
  participant P as 客户端播放（UE 计划）
  U->>U: 按住录音；松开；真实转为 16k mono WAV
  U->>B: DialogueAudioSubmit + 客户端 request_id
  B->>B: 身份/限额/容量校验，冻结连接与绑定
  B->>A: multipart WAV；独立任务，不阻塞接收取消
  alt 取消、失效或识别失败
    B->>B: 失效 token；实际工作结束后释放容量
    B-->>U: 可关联的拒绝/取消；不创建对话
  else 得到有效最终文本
    A-->>B: text
    B->>B: owner 内复核 session/generation/deadline
    B-->>U: ASR ack（不是世界执行成功）
    B->>D: 既有 DialogueSubmit
    D->>D: 认知/表达与 E6（另线收口）
    D->>T: 最终台词 + actor_id
    T->>T: 固定批准 voice_id；合成/校验 WAV
    T-->>D: ready clip 或明确失败/fallback
    D-->>P: 既有 DialogueResponse/audio
    P->>P: 校验有效性/预算；入队；空间播放
    P-->>U: 本地 started/finished/rejected 状态
  end
```

```mermaid
flowchart LR
  I[计划：设备 PCM] --> C[计划：下混/重采样/WAV]
  C --> V[已有输入校验+计划身份 pin]
  V --> ASR[计划：本地识别]
  ASR --> F[最终文本：仍是不可信玩家输入]
  F --> D[既有角色 owner / 权限 / 世界执行合同]
  D --> E[最终表达文本；E6 另线]
  E --> T[已有 TTS：只生成声音]
  B[批准的固定音色资产] --> T
  T --> W[PCM WAV / tts_audio.v1]
  W --> P[客户端本地播放状态]
  P -. 不直接写入 .-> X[世界听见/理解/命令生效]
  H[私密记忆/关系/司命真值] -. 不输入选声或 ASR prompt .-> ASR
```

## 10. 接入顺序与各段完成证据

本节是实施分解建议，未执行；后续按确认后的设计形成逐任务实施计划。新公开字段或取消语义属于明确接缝评审，不能借本文件悄悄扩充当前受限的 E6 任务。

| 顺序 | 具体工作与拟议落点 | 无真实服务时先证明什么 | 真实接通的独立证据 |
|---|---|---|---|
| S1 本地适配 | 新建 `backend/app/services/asr_whisper_cpp.py`；最小改 `asr_service.py`/`config.py`；新增 `test_speech_io_local_asr.py`；部署清单与启动说明 | 固定 multipart/JSON 夹具；16k/错误采样率/空文本/坏响应/时长与耗时区别；不需 key；非 loopback/跳转拒绝；云模式不变 | 指定版本服务+模型的一次输入输出，资源测量；可由用户执行，不要求模型横评 |
| S2 会话与取消 | 在既有 services/WS owner 处增加 audio pending lifecycle；`main.py` 最小接线；typed ack/cancel payload；新增 `test_speech_io_lifecycle.py` | 延迟假 ASR 下接收取消；重复/busy；未授权不调用；断连/重绑/目标失效不进 DialogueSubmit；worker 未退不释放容量；ack 对应客户端 ID；日志脱敏 | 一次真实边界消息与断连/取消演示，保留阶段时间戳 |
| S3 客户端链路 | Godot `scripts/audio/` 的 PTT/PCM/队列与 BackendBridge 接线；UE `Source/mcp/Speech/` 及已有桥接 owner 接线 | 合成 PCM 的重采样时长/音高/边界连续性；codec 不改头冒充转换；15秒上限；同一 WAV 通过后端；坏音频/迟到/重复/队满不播 | **目标 UE** 中按键录音、可见 transcript/角色、空间位置声音、结束/取消的 PIE 证据；Godot 结果单列 |
| S4 音色资产 | 执行既有[音色池计划](../plans/voice-pool-implementation.md)，按需要补原任务书的 MiniMax Task 5–9 | 小库多角色/同场避撞/旧绑定稳定/专属不复用/候选不直接上线；TTS spy 收到真实绑定的测试 ID | 真实账号声音可用、音色自然度由独立试听记录证明，不伪造逐角色审核 |
| S5 TTS 出口与播放闭环 | 引用 E6 最终结果；复用 `dialogue_continuation.py` lease；播放器生命周期、包预算、状态脱敏 | 三类出口内部文本不进 spy；正常中英文本保留；取消不回播；ready/stub/fallback 分清；输出采样率/预算拒绝；播放器回调不写世界成功 | 一次真实模型/提供方输出到 UE 角色位置的音频证据；未做就标未核实 |
| S6 交付 | 两仓库最小 diff、操作文档、配置样例、回退清单与证据索引 | 后端聚焦检查+全量逐节点比较实施前后；不照抄旧通过数；引擎代码另做构建/运行检查 | 真实麦克风→本地 ASR→角色→固定音色 TTS→UE 播放的完整 trace |

S1/S2 与音色资产工作在接口固定后可分别推进；S3 的录音编码不依赖云端服务；S5 的完整语音展示依赖 E6 收口和目标客户端生命周期。没有真实账号或引擎时仍可完成相应离线部分，但交付报告必须保留缺项。

S2 还要覆盖 `BackendBridge` 的 ASR ack/语音对话日志脱敏：显示 transcript 的 UI 不等于允许 raw_text 日志复制，禁止音频/base64/完整转写进入普通日志。后端 worker 日志也采用同一原则。

首版回退：ASR 改回 disabled 或已配置的云端模式；音色指向旧版本 bindings；关闭新增客户端语音输入，保留文本对话；不删除模型/旧资产/证据，不自动回写活跃配置。多仓库部署记录兼容的 backend/client/目录版本，先发布能兼容旧客户端的后端接缝，再启用新客户端功能。

## 11. P3 与证据边界

ASR/TTS 真实调用不是 P3 一概必须先过的门槛。本地适配器和音色池能在离线夹具下开发；P3 是否能开工仍以[表达闭环规格](../../design/expression-loop.md)及[出口保护交接](../../../superpowers/plans/2026-11-16-expression-exit-guard-handoff.md)要求的代码/合同收口为准，本设计不解除既有停止条件。

本次只完成设计：没有安装依赖、下载/启动模型、录音、读密钥、调用真实 ASR/TTS、构建 UE、进入 P3、提交或推送。真实识别质量、延迟、内存、提供方账号/音色可用性、UE 实际桥接与声学效果均未核实。

## 12. 借鉴来源与使用范围

- [Lumeet README](https://github.com/yuhannnhong/Lumeet-V1/blob/main/README.md)：语音识别/回复/TTS 分层、提供方与 voice ID 配置、播放时不收音及明确打断的交互。其 README 的 Whisper 配置指向 Groq/OpenAI 云服务，**不能据此说它已经给我们提供本地 Whisper 部署**。不移植其单角色直连模型链路；不接 Vivix、TRTC 或 MCP 对话桥。
- [whisper.cpp server 文档](https://github.com/ggml-org/whisper.cpp/blob/master/examples/server/README.md)与[服务源码](https://github.com/ggml-org/whisper.cpp/blob/master/examples/server/server.cpp)：`/inference`、multipart、CPU/语言参数、JSON、无 convert 的内存音频分支、请求模型 mutex 和连接断开 abort。本文按所读源码区分 README 与实际参数，不承诺取消线程就能停止所有版本推理。
- [ASR 开源研究](../../../superpowers/plans/research/2026-11-16-asr-open-source-reference.md)：FunASR/SenseVoice、sherpa、faster-whisper/Speaches、Silero 的能力与字段陷阱，作为替换和下一阶段参考，不复制未核实的性能数字。
- [原 SPEECH-IO 任务书](../../../superpowers/plans/2026-11-14-character-agent-speech-io-asr-tts-task.md) §10–11 与[音色池设计](voice-pool.md)：现有登记/候选/批准边界、MiniMax 管理任务和大量角色的稳定分配，继续使用同一资产体系。

上游资料为读取当日的滚动分支文档，未对服务执行部署验证；实施阶段的版本清单才是可复现合同。

设计审阅：独立 builder check 已完成，未发现影响实施计划的重要待答问题；固定上游版本与查明 UE 桥接作为 S1/S3 的实施前调查，不要求用户重复回答已定范围。审阅结论不等于用户已批准具体选型或运行验收通过。
