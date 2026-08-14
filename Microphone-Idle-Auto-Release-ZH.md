# 保持麦克风响应，同时在空闲后自动释放

English version: <https://github.com/oldcai/LazyTyper-releases/wiki/Microphone-Idle-Auto-Release>

## 为什么需要这个设置

保持麦克风活跃可以缩短下一次录音的启动延迟，对部分蓝牙麦克风很有用；但长时间保持蓝牙麦克风活跃会增加耗电。

该设置已进入当前 `v1.9.2` nightly（macOS/Windows 从 `nightly.1` 开始，Linux 从 `nightly.2` 开始）。LazyTyper 在 **保持麦克风活跃** 下提供 **空闲自动释放**。超过所选空闲时长后会释放麦克风；下一次录音会重新激活，因此可能有轻微启动延迟。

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
