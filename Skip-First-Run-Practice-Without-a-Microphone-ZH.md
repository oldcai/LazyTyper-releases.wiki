# 没有麦克风时跳过首次设置实操演练

English: [Skip first-run practice when no microphone is available](https://github.com/oldcai/LazyTyper-releases/wiki/Skip-First-Run-Practice-Without-a-Microphone)

## 症状

首次启动时，设置流程会要求完成实时语音实操演练。没有麦克风的台式机，或不方便开口说话的用户，可能无法继续，即使只想使用文件转录也会被卡住。

## 原因

此前实操步骤依赖成功录制一次麦克风输入才能继续设置；没有输入设备或不能使用实时语音时，首次设置就会受阻。

## 解决办法

公开抢鲜版 `v1.9.3-nightly.0` 提供了无麦克风时跳过实操演练的路径。用户在[公开反馈 #234](https://github.com/oldcai/LazyTyper-releases/issues/234) 中确认，测试对应版本后流程已可继续；但用户没有说明具体测试平台。

请按平台选择对应版本：

- [macOS Universal 版](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.3-nightly.0)
- [Windows x64 版](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.3-nightly.0-windows)
- [Linux x64 版](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.3-nightly.0-linux)

## 平台与发布状态

以上均为公开抢鲜版，尚非稳定版。目前最新稳定版仍是 macOS、Windows、Linux 的 `v1.9.2`；公开发布说明没有明确列出无麦克风跳过实操这一改动。现在需要此功能时，请使用对应平台的 `v1.9.3-nightly.0`，并将其视为抢鲜版。不要默认稳定版 `v1.9.2` 已包含此改动。

如果该实操步骤仍阻塞设置，请在新的公开反馈中提供操作系统、LazyTyper 完整版本号，以及是否显示跳过/返回控件。

## 相关链接

- [English: Skip first-run practice when no microphone is available](https://github.com/oldcai/LazyTyper-releases/wiki/Skip-First-Run-Practice-Without-a-Microphone)
- [公开反馈：没有麦克风导致首次设置无法继续](https://github.com/oldcai/LazyTyper-releases/issues/234)
- [macOS 稳定版 v1.9.2](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.2) · [Windows 稳定版 v1.9.2](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.2-windows) · [Linux 稳定版 v1.9.2](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.2-linux)
