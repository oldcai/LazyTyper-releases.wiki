# 录音过程中按 Esc 会发生什么？

English version: <https://github.com/oldcai/LazyTyper-releases/wiki/What-Does-Esc-Do-During-Recording>

## 问
录音过程中按 `Esc`，能不能结束录音并保留、转录已经录下的内容？

## 答
当前版本中，在**录音阶段**按 `Esc` 会取消本次录音，已录音频不会转录或插入。这是内置行为，不是需要在设置里单独打开或关闭的选项。

如果要结束录音并保留内容：
- **长按模式：**松开已配置的录音快捷键。
- **切换 / 智能模式：**再次按下已配置的录音快捷键。

录音已经结束后，`Esc` 在可选 AI 处理阶段可能用于跳过当前处理并输出已有文字；这和“录音中按 Esc 取消录音”是不同阶段。

## 相关页面
- [切换音频设备后录音记录消失](Recording-Disappears-After-Audio-Device-Change-ZH) — 音频设备变化不应把已经录下的会话静默删除。

## 来源
- [LazyTyper-releases issue #204](https://github.com/oldcai/LazyTyper-releases/issues/204)
