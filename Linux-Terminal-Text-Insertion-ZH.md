# Linux 终端：已识别但文字没有输入

English version: <https://github.com/oldcai/LazyTyper-releases/wiki/Linux-Terminal-Text-Insertion>

如果 LazyTyper 已经识别出语音，历史记录或复制气泡里也有结果，但 Linux 终端里没有出现文字，先把**识别**和**文字上屏**分开排查。

## 最快检查

1. 在同一个终端里手动粘贴普通文字。如果手动粘贴也失败，先检查终端或远程会话的剪贴板链路。
2. 检查终端的粘贴快捷键。很多 Linux 终端（包括下面提到的 Ubuntu 终端场景）使用 **`Ctrl+Shift+V`**，而不是 `Ctrl+V`。
3. 检查 LazyTyper 的输出模式（剪贴板 / 模拟键盘），以及问题是否只发生在终端。
4. 如果日志出现 `[LinuxTerminal] xdotool not available`，再安装缺失的 Linux 输入依赖。Debian/Ubuntu 通常是：

   ```bash
   sudo apt install xdotool xclip
   ```

   不要把这条命令当成所有问题的通用修复：快捷键不匹配和依赖缺失是两种不同的故障。

## 已确认的 Ubuntu 示例

一条公开的 Ubuntu 26.04 反馈最初描述为“终端无法输入”。用户后来确认，修改粘贴快捷键后问题解决；该 Ubuntu 终端场景使用的粘贴快捷键是 **`Ctrl+Shift+V`**。这说明是终端上屏/配置兼容问题，并不表示语音识别失败。

## 如何理解结果

- **历史记录/复制气泡里有文字，但终端为空：**识别成功，应检查终端焦点、剪贴板转发、粘贴快捷键或模拟键盘上屏。
- **手动粘贴正常，但 LazyTyper 不行：**对比当前输出模式和终端实际使用的快捷键。
- **历史记录/复制气泡里也没有文字：**这是 ASR/模型或录音问题，不只是终端上屏问题。

如果问题仍然存在，请提供 LazyTyper 版本和包格式、终端名称、`echo $XDG_SESSION_TYPE` 输出、当前输出模式、手动粘贴是否正常，以及相关日志行。

## 相关页面

- [LazyTyper X11 Debian/KDE FAQ](https://github.com/oldcai/LazyTyper-releases/wiki/LazyTyper-X11-Debian-13.2-KDE-FAQ)
- [远程桌面下能识别，但文字无法上屏](https://github.com/oldcai/LazyTyper-releases/wiki/Remote-Desktop-Recognition-Succeeds-But-Text-Is-Not-Inserted-ZH)
- [微信输入框里文字异常 / 为什么新版本改用剪贴板模式](https://github.com/oldcai/LazyTyper-releases/wiki/WeChat-Input-Issues-ZH)

## 来源

- [LazyTyper-releases #217](https://github.com/oldcai/LazyTyper-releases/issues/217)
