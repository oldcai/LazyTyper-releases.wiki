# 录音过程中按 Esc 会发生什么？

English version: <https://github.com/oldcai/LazyTyper-releases/wiki/What-Does-Esc-Do-During-Recording>

## 问
录音过程中按 `Esc`，能不能结束录音并保留、转录已经录下的内容？

## 答
当前版本中，在**录音阶段**按 `Esc` 会取消本次录音，已录音频不会转录或插入。这是内置行为，不是需要在设置里单独打开或关闭的选项。

如果要结束录音并保留内容：
- **长按模式：**松开已配置的录音快捷键。
- **切换 / 智能模式：**再次按下已配置的录音快捷键。

如果只是误触、**不需要**转写结果，请在录音过程中按 `Esc` 取消，不要松开或再次按下录音快捷键。这样会立刻结束本次录音。

录音已经结束后，`Esc` 在可选 AI 处理阶段可能用于跳过当前处理并输出已有文字；这和“录音中按 Esc 取消录音”是不同阶段。

按 `Esc` 不能改变“已经结束一段无语音录音、正在等云端 ASR”的后续等待。这与录音中取消是两条不同路径；修复和各平台发布状态见[火山语音静音/空结果一直显示“转写中”](Volcengine-Empty-ASR-Result-Stuck-Transcribing-ZH)。

## 相关页面
- [切换音频设备后录音记录消失](Recording-Disappears-After-Audio-Device-Change-ZH) — 音频设备变化不应把已经录下的会话静默删除。

## 来源
- [LazyTyper-releases issue #204](https://github.com/oldcai/LazyTyper-releases/issues/204)
- [LazyTyper-releases issue #231](https://github.com/oldcai/LazyTyper-releases/issues/231) — 误触录音可用 `Esc` 取消；结束无语音录音后等待空结果是另一条缺陷。
