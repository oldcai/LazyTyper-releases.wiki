# 火山语音静音/空结果一直显示“转写中”或报错

English: [Volcengine ASR stays in “Transcribing” after a silent recording](Volcengine-Empty-ASR-Result-Stuck-Transcribing)

## 现象

使用火山引擎 / 豆包流式语音识别时，一段录音没有说话，结束后“转写中”动画可能长时间不消失，随后还会出现“没有识别到文本”等错误。原反馈中，有语音的录音能很快返回；延迟发生在静音录音。

## 原因

静音录音可能让服务端返回空的最终转写结果。旧版处理会把这个空结果当作识别失败，或等待过久，而不是尽快进入“无语音”结束路径。这与**录音过程中**按 `Esc` 取消录音是不同问题。

## 修复与各平台发布状态

- **Windows：**公开稳定版 [`v1.9.2`](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.2-windows) 已发布。原 issue 的反馈者确认，在 Windows `v1.9.2` 上按住 F3 不说话后，动画会很快关闭，不再长时间卡住。
- **Linux：**公开稳定版 [`v1.9.2`](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.2-linux) 已提供 DEB、RPM、AppImage 和 tar.gz。原反馈者没有在 Linux 上测试，因此这条反馈没有 Linux 用户侧验证。
- **macOS：**公开通用版 [`v1.9.2`](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.2) 已发布，但尚未确认该构建是否包含这项具体的空结果处理；不要仅凭版本号就断言 macOS 已修复。

升级后仍复现时，请附上系统、LazyTyper 完整版本号、ASR 服务/模型，以及静音录音最后是超时还是明确报错。不要附 API 密钥。

## 相关页面

- [录音过程中按 Esc 会发生什么？](What-Does-Esc-Do-During-Recording-ZH) — 录音中按 `Esc` 会取消当前录音；它不能解决录音结束后等待 ASR 空结果的问题。
- [OpenAI 兼容 ASR、对外 HTTP API、CLI 与 MCP](External-Recording-Control-with-CLI-and-MCP-ZH)

## 来源

- [LazyTyper-releases issue #231](https://github.com/oldcai/LazyTyper-releases/issues/231) — 反馈者确认 Windows `v1.9.2` 已解决，并关闭了 issue。
