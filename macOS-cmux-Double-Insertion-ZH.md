# macOS cmux 开启“锁定消息窗口”后听写内容重复插入

在 macOS 上，开启 LazyTyper 的“锁定消息窗口”后，同一句听写可能会在 cmux 输入框中完整出现两遍。原报告中，听写历史和输出日志都只记录了一份识别结果和一次输出流程，但 cmux 中出现了两份完整文本；报告者在其他常用软件里没有观察到同样现象。

English: [macOS cmux inserts dictated text twice with “Lock message window” enabled](https://github.com/oldcai/LazyTyper-releases/wiki/macOS-cmux-Double-Insertion)

## 受影响环境

- macOS 27.0.1 (26A434)
- LazyTyper 1.9.2 Universal
- cmux 0.65.2 (111)，commit `9d01f956c`
- Qwen `qwen3-asr-flash-realtime`
- 开启“锁定消息窗口”；默认剪贴板输出（`⌘V`）；鼠标中键录音

## 临时规避方法

关闭“设置 → 文本输出 → 锁定消息窗口”。报告者确认，关闭后同样的录音方式只插入一份文字；无需更改剪贴板输出模式或录音快捷键，也无需重启 LazyTyper。

## 原因与修复状态

日志显示辅助功能（AX）直接写入成功。报告者推测 cmux 可能已经收到直接写入文本，但随后又触发了后备粘贴；这个过程尚未得到确认。当前只能归类为 macOS 直接写入 / 应用兼容问题，具体原因仍未知。

报告者在相同 cmux 环境、开启该设置的情况下，用 [macOS Universal v1.9.3-nightly.2](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.3-nightly.2) 复测一次，听写只插入一份；同条件下 v1.9.2 仍会插入两遍。报告者说明当时只快速测试了一次，并表示“看起来已修复”，因此这是积极的用户验证，但还不能证明多次使用或其他应用都正常。之后 [macOS Universal v1.9.3 正式版](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.3) 已发布并提供 Universal DMG；其发行说明没有明确列出 cmux 修复。

如果仍遇到重复插入，可先关闭“锁定消息窗口”，并反馈 LazyTyper、macOS、cmux 版本及该设置是否开启。

## 相关

- [macOS Zen Browser 文字重复插入](https://github.com/oldcai/LazyTyper-releases/wiki/macOS-Zen-Browser-Double-Insertion-ZH) 是另一个独立的应用兼容案例，不能据其修复推断 cmux 问题也已解决。
- 来源：[LazyTyper-releases#241](https://github.com/oldcai/LazyTyper-releases/issues/241)
