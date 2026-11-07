# 转写后只复制到剪贴板，不自动输入

English version: [Keep transcription in the clipboard without automatically inserting it](https://github.com/oldcai/LazyTyper-releases/wiki/Copy-Transcription-to-Clipboard-Without-Auto-Paste)

## 现象

语音转写后，文字会复制到剪贴板并自动粘贴到当前输入框；你希望先保留结果，之后再自行决定粘贴到哪里。

## 当前行为与临时处理方法

在本文核查的公开版本中，尚未确认有独立的 **“仅复制、不自动输入”** 输出模式。维护者在[公开反馈 issue #236](https://github.com/oldcai/LazyTyper-releases/issues/236) 提出过以下临时绕过方法：

1. 使用剪贴板输出方式。
2. 在 LazyTyper 设置中，将它使用的粘贴快捷键改为一个少用、且没有被其他应用或系统动作占用的组合（issue 中举例 `Ctrl+Shift+Y`）。
3. 先用无关紧要的文字测试。如果自动粘贴动作不再触发，转写结果应仍在剪贴板中；需要时再手动粘贴。

这只是通过快捷键绕过自动粘贴，不是正式的“仅复制”设置。反馈者没有确认该方法有效，因此请先在自己的环境中验证，再依赖它。

## 原因与限制

剪贴板输出会通过粘贴动作把识别结果插入当前光标位置。更改配置的粘贴快捷键可能阻止自动输入，但不会提供独立的全局或按应用设置的“仅复制”模式。

## 平台与发布状态

原始反馈使用 `v1.9.0-nightly.2`，没有说明操作系统。本文核查的最新公开稳定版为 [macOS v1.9.2](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.2)、[Windows v1.9.2](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.2-windows) 和 [Linux v1.9.2](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.2-linux)；最新公开抢鲜版为 [macOS v1.9.3-nightly.2](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.3-nightly.2)、[Windows v1.9.3-nightly.1](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.3-nightly.1-windows) 和 [Linux x64 v1.9.3-nightly.2](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.3-nightly.2-linux)。这些版本的发布说明都没有确认新增独立的“仅复制”设置；目前没有核实到任何平台已发布专门修复。

## 相关页面

- [微信输入框里文字异常 / 为什么新版本改用剪贴板模式](WeChat-Input-Issues-ZH)
- [macOS 非中英文键盘布局下剪贴板输入异常](macOS-Non-Latin-Keyboard-Layout-Paste-Issue-ZH)

## 来源

- [LazyTyper-releases issue #236](https://github.com/oldcai/LazyTyper-releases/issues/236)
