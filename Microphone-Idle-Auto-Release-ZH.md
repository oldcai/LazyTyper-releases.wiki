# 保持麦克风响应，同时在空闲后自动释放

English version: <https://github.com/oldcai/LazyTyper-releases/wiki/Microphone-Idle-Auto-Release>

## 为什么需要这个设置

保持麦克风活跃可以缩短下一次录音的启动延迟，对部分蓝牙麦克风很有用；但长时间保持蓝牙麦克风活跃会增加耗电。

该设置已进入当前 `v1.9.2` nightly（macOS/Windows 从 `nightly.1` 开始，Linux 从 `nightly.2` 开始）。LazyTyper 在 **保持麦克风活跃** 下提供 **空闲自动释放**。超过所选空闲时长后会释放麦克风；下一次录音会重新激活，因此可能有轻微启动延迟。

## “活跃”代表什么，不代表什么

**保持麦克风活跃** 会在录音结束后保留输入 audio stream / 设备，使下一次录音更快启动，蓝牙麦克风尤其明显。因此，即使用户没有说话，操作系统也可能显示麦克风正在使用。

这和 LazyTyper 逻辑上的“正在录音”不同。空闲 warm stream 不应该进入 `recording` 状态、不应该显示实时录音波形、不应该向新的历史记录持续追加音频，也不应该产生转写文字。如果用户空闲时出现这些现象，应当作为独立的录音状态/隐私问题处理，而不是正常的保持麦克风行为。

排查此类反馈时，先只问一个最小区分问题：**用户看到的只是操作系统麦克风占用提示，还是 LazyTyper 也显示正在录音/出现波形，或者产生了新的音频/历史记录？**

如果 **保持麦克风活跃** 已经关闭，但一打开快捷键页，系统麦克风指示仍会亮起，那就不是这个设置。设备列表会直接拉起主采集流，而且不检查这个开关；这条流要到下一次听写结束或取消才释放。这时没有录音波形，也没有新的历史记录。见 [LazyTyper-releases issue #250](https://github.com/oldcai/LazyTyper-releases/issues/250)。公开的 macOS `v1.9.4` 说明没有列出这项修复。

## 推荐设置

1. 打开 **设置 → 数据与隐私 → 性能优化**。
2. 开启 **保持麦克风活跃**。
3. 在 **空闲自动释放** 中选择时长，例如 15 分钟。
4. 验证空闲到时后麦克风会释放，下一次录音能重新激活。

已有用户确认 15 分钟设置可以正常使用。

## 相关页面

- [切换音频设备后录音记录消失](Recording-Disappears-After-Audio-Device-Change-ZH) — 空闲释放麦克风是预期行为；录音中切换设备导致会话丢失不是。

## 来源

- [LazyTyper-releases issue #158](https://github.com/oldcai/LazyTyper-releases/issues/158)
- [LazyTyper-releases issue #222](https://github.com/oldcai/LazyTyper-releases/issues/222) — 区分系统麦克风占用指示和意外进入逻辑录音状态的案例。
