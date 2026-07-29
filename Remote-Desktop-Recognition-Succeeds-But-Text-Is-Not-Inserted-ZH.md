# 远程桌面下能识别，但文字无法上屏

English version: <https://github.com/oldcai/LazyTyper-releases/wiki/Remote-Desktop-Recognition-Succeeds-But-Text-Is-Not-Inserted>

如果通过 ToDesk 等远程桌面使用 LazyTyper 时，语音已经识别成功，历史记录或复制气泡里也能看到文字，但远端光标处没有内容，应先把**语音识别**和**文字上屏**分开排查。

## 先确认这些信息

1. 控制端系统、被控端系统、LazyTyper 版本，以及 LazyTyper 运行在哪一端。
2. 分别测试**剪贴板粘贴**和**模拟键盘输入**。
3. 在同一个远端目标应用里测试手动粘贴。
4. 确认 LazyTyper 历史记录或复制气泡里是否已经有识别文字。

这些信息可以帮助区分：语音识别失败、远端窗口焦点、剪贴板转发、模拟键盘传输，还是目标应用上屏路径的问题。

## 已确认解决的案例

一个公开案例中，控制端和被控端都是 Windows 11，LazyTyper 1.8.x 运行在被控端。问题出现时：

- 剪贴板粘贴和模拟键盘输入都失败；
- 被控端测试的不同目标应用都无法上屏；
- 手动粘贴也失败；
- 但 LazyTyper 历史记录或复制气泡里能看到识别文字。

用户确认从 1.8.x 升级到抢先版后，上屏恢复正常。当前公开的 Windows 抢先版可见：[LazyTyper v1.9.0-nightly.4 (Windows)](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.0-nightly.4-windows)。

这只能证明升级解决了该次 Win11 到 Win11 的 ToDesk 案例，**不能说明所有远程桌面不上屏问题都有同一个原因**。

## 最新版本仍然复现时

请在 issue 中补充：

- 控制端和被控端系统；
- LazyTyper 精确版本，以及运行在哪一端；
- 输出模式和切换模式后的结果；
- 目标应用及手动粘贴结果；
- 历史记录或复制气泡里是否有识别文字。

相关文字上屏排查：[微信输入问题](https://github.com/oldcai/LazyTyper-releases/wiki/WeChat-Input-Issues-ZH)。

## 来源

- [LazyTyper-releases #206 — ToDesk 远程连接后能识别但无法上屏](https://github.com/oldcai/LazyTyper-releases/issues/206)
