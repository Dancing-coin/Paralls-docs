# ASR 成熟开源实现参考与接入建议

- 日期：2026-11-16；性质：源码/官方文档研究，不是部署验收或模型横评。
- 用户要求：优先参考成熟开源实现，减少自建、下载模型和逐项实测成本。本轮未安装依赖、下载模型、录音、调用识别服务或访问密钥。
- 既有国内/国外 DeepSeek/MiniMax 方案保留；以下是开源参考与可选本地后端，不替换现有默认配置，不扩展公开消息。
- 音色规划在[独立计划](../../../character-agent/speech/plans/voice-pool-implementation.md)，不与 ASR 模型选型绑成一个工程。

## 结论与分工

**初轮研究建议 FunASR 的完整句服务＋SenseVoiceSmall，Windows/C++/CPU 打包参考 sherpa-onnx。** 用户随后要求补本地 ASR 与完整语音链路；新的[完整接入设计](../../../character-agent/speech/design/asr-and-speech-integration.md)提出 **whisper.cpp 独立 CPU 服务作为首版主线**，FunASR/SenseVoice 保留为中文识别备选。这是依据现有整句接口、Windows 部署与 UE 资源隔离作出的设计建议，用户尚未确认具体模型；不代表本机准确率、延迟或资源占用已经比较。

| 项目 | 已读的成熟能力 | 可复用的部分与限制 |
|---|---|---|
| [FunASR](https://github.com/modelscope/FunASR) | 模型推理、FSMN-VAD、标点、流式 Paraformer、WebSocket offline/online/2pass、OpenAI 风格整句服务 | 适合中文服务端；模型、SDK、示例服务器、打包服务器的功能/字段不同，不能混称一个合同 |
| [SenseVoice](https://github.com/FunAudioLLM/SenseVoice) | 公开 Small checkpoint 覆盖普通话、粤语、英/日/韩；有语言/情绪/音频事件标记 | 可用于完整句 ASR；Small 本体不等于原生逐 token 流式，也不直接识别游戏角色身份 |
| [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) | ONNX 多平台运行；C/C++/Python 等 API；流式 Zipformer/Paraformer、非流式 SenseVoice、VAD | 可参考本地 CPU/Windows 和未来 C++ 接缝；其 C++ 可用性不等于已完成 UE 麦克风接线 |
| [faster-whisper](https://github.com/SYSTRAN/faster-whisper) | CTranslate2 推理、CPU/GPU INT8 路线、Silero VAD、批量与时间戳 | 是推理库；分块/批量接口不自动等于原生在线识别。GPU 方案涉及 CUDA/cuDNN 兼容 |
| [Speaches](https://github.com/speaches-ai/speaches) | 基于 faster-whisper 的 OpenAI 风格服务，README 说明 SSE 转写输出 | 比自己给推理库搭服务省；已上传整段音频的 SSE 输出与边录边传是不同功能 |
| [whisper.cpp](https://github.com/ggml-org/whisper.cpp) | C/C++、多后端、CPU 推理、VAD、HTTP server 和滑窗 stream 示例 | 适合独立本地进程；官方 server 文档默认 `/inference`，不能直接当现有提供方接口 |
| [Silero VAD](https://github.com/snakers4/silero-vad) | ONNX/PyTorch 语音活动检测；8k/16k 采样率路线 | 用于判断何时有人说话，不承担转写、回声消除或角色身份认证 |

## 对照当前项目

[证实，静态源码] `D:\cl-laya\backend\app\services\asr_service.py` 已有 `ASRProvider.transcribe(audio, audio_format, sample_rate_hz, language_hint) -> ASRResult`、WAV 边界校验、DeepSeek/MiniMax 适配器。`DialogueAudioSubmit` 经 `main._audio_submit_to_dialogue` 转为既有 `DialogueSubmit`。当前是完整音频请求，不是公开的逐帧流式协议。

因此短期采用“完成一段录音→现有入口→独立 ASR 后端→最终文本→既有对话”最少改接缝。识别模型可常驻独立进程，不需要为每个 NPC 加载模型；真正决定 ASR 负载的是麦克风输入和并发语音会话，而非世界角色总数。当前不部署，亦不把历史机器内存余量当运行保证。

```mermaid
flowchart LR
  M[客户端采集：需后续接线] --> W[现有完整 WAV 输入]
  W --> A[现有 ASRService / 计划新增的适配器]
  A --> S[可选独立 FunASR 或 sherpa 服务]
  S --> F[规范化最终文本]
  F --> D[现有 DialogueSubmit / 会话鉴权]
```

## 已查到的具体兼容陷阱

1. **返回时长语义不同。** 当前 `_HttpASRProvider` 强制读取 `duration_ms` 或 `duration`。FunASR 的 `examples/openai_api/server.py` 默认只返回 `{"text":...}`；verbose 里的 `duration` 是 `generate()` 推理耗时，而非录音长度。打包版 `funasr-server` 又有不同定义。新增适配器应使用本地 `validate_audio()` 算出的真实录音时长，耗时另计；不能只替换 URL 后沿用 MiniMax 解析器。
2. **语言提示字段不同。** 当前 MiniMax 适配器放 header；FunASR 示例使用 multipart `language`。示例响应 `language` 还可能只是回显 hint；不能伪装成检测结果。现有 `ASRResult.language` 为 None，本轮不设计扩展它。
3. **SDK 支持不等于 HTTP 支持。** FunASR 模型/SDK 有 hotword 等能力，但所读 OpenAI 示例只接受 file/model/language/response_format，不能假设可直接传人名热词。具体选定服务后才能映射它实际支持的字段。
4. **转写内容需清理模型标签。** SenseVoice 的 `<|...|>` 标签不应进入玩家正文；所读 FunASR 示例已有 `clean_text`。情绪/音频事件和匿名 speaker 标签不构成游戏事实、玩家授权或角色身份。
5. **临时文本不能执行。** 将来流式 partial 只用于展示，最终结果才生成 DialogueSubmit；需要明确 request/session、取消和最终确认。不要把 FunASR 的 WebSocket 协议直接透传为项目新公开 `/ws` 消息。
6. **分段、噪声和回声分开处理。** 优先按键说话沿用整句入口；自动分段后续参考 FSMN/Silero VAD。VAD 不会消除扬声器回声，不照搬 Lumeet 将“谢谢”等合法短句直接丢弃的固定过滤表。

## 可推进的补全顺序

- **A：接口补全。** 在独立任务中增加开源 ASR HTTP/本地进程适配器，复用现有 Provider 协议、WAV 校验、最终文本入口与错误回执。明确选用示例服务器还是打包服务器；固定源码、依赖和模型版本，不追随浮动 main 自动更新。不改原有提供方解析器来容纳所有 JSON。
- **B：客户端收音。** 沿用现有音频提交模型接按键录音；后续再增加 VAD 分段。UE/Godot 输入端由其 owner 接线，不在本研究冒充已完成。
- **C：持续流式。** 明确用户需要边说边显字/插话后，再参考 FunASR streaming/2pass 或 sherpa online recognizer。SSE 展示、录音分块、真正流式模型、插话取消分别定义；涉及公开协议则另写接缝设计。

本轮仅研究。后续写适配器时，可用固定 JSON/WAV 合同夹具验证本地转换、空文本/错误/时长/取消，不要求先做多个模型的真实声学横评。服务自然语音质量和本机性能保持未核实，不能用 upstream benchmark 冒充本机结果。

## 可复查的官方来源

- [FunASR README](https://github.com/modelscope/FunASR/blob/main/README.md)：模型/部署选项；[整句 API 说明](https://github.com/modelscope/FunASR/blob/main/examples/openai_api/README.md)；[服务代码](https://github.com/modelscope/FunASR/blob/main/examples/openai_api/server.py)：`clean_text`、`transcribe` 与 duration 字段；[WebSocket 说明](https://github.com/modelscope/FunASR/blob/main/runtime/python/websocket/README.md)：online/offline/2pass 与最终确认。
- [SenseVoice README](https://github.com/FunAudioLLM/SenseVoice/blob/main/README.md)：公开 checkpoint 语言范围、模型标签与分块替代路线；[sherpa 官方 SenseVoice 文档](https://k2-fsa.github.io/sherpa/onnx/sense-voice/index.html)：ONNX API 与平台。
- [faster-whisper README](https://github.com/SYSTRAN/faster-whisper/blob/master/README.md)：推理库、量化、VAD 以及对 Speaches/Whisper-Streaming 的引用；[Speaches README](https://github.com/speaches-ai/speaches/blob/master/README.md)：服务与 SSE 输出。
- [whisper.cpp server](https://github.com/ggml-org/whisper.cpp/blob/master/examples/server/README.md)：WAV multipart 与 `/inference`；[Silero README](https://github.com/snakers4/silero-vad/blob/master/README.md)：采样率与检测职责。

资料获取说明：GitHub 搜索 API 查到了上述官方仓库；随后 contents/commits API 达到未认证速率上限，改读公开 raw README、服务器代码与官网文档，没有读取凭据。来源是检索当日分支快照，未对全部仓库锁定 commit；不把滚动文档当成固定版本接口合同。一个 sherpa Python 示例 URL 返回404，未作为结论依据；后续使用官网 SenseVoice 文档。
