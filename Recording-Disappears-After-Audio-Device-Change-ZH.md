# 切换音频设备后录音记录消失

[English](Recording-Disappears-After-Audio-Device-Change)

## 现象

录音过程中连接或断开输入设备，例如打开/关闭无线麦克风接收器。LazyTyper 随后停止或丢失当前会话；旧版本可能同时出现：

- 没有开始转录和 AI 润色；
- 首页/历史记录里没有本次录音；
- 重启后也没有“待转录”或恢复记录；
- 界面曾提示“本地备份已就绪”，但实际找不到可恢复录音。

这是录音持久化缺陷，不是切换麦克风时应有的正常结果。

## 已验证的 Windows 修复

一个已确认案例使用 Windows 11、鼠标中键单击切换录音，以及 DJI Mic Mini 接收器。稳定版 `1.8.9` 和 `v1.9.0-nightly.4/.5` 均可复现。

Windows 公共版 [`v1.9.0-nightly.7-windows`](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.0-nightly.7-windows) 调整了录音中的音频设备变化逻辑。用户随后验证了多次 1 分钟录音和一次 21 分钟录音，并在结束前关闭接收器：

- 接收器关闭后的声音不会被录入，波形也正确停止；
- 断开前已经录下的内容仍被保留；
- 再用快捷键结束录音后，可以正常转录和润色。

复测此问题前，请先升级到最新 Windows 版本（至少 `v1.9.0-nightly.7-windows`）。

## 如果最新版仍然出现

1. 暂时不要清理应用数据或重装，以免覆盖恢复线索。
2. 先用一段很短、非重要的录音复现。
3. 提供准确 LazyTyper 版本、录音快捷键/模式、设备变化动作，以及故障时间附近的日志。
4. 说明首页/历史记录或重启后是否出现待处理/恢复记录。

## 相关页面

- [录音过程中按 Esc 会发生什么？](What-Does-Esc-Do-During-Recording-ZH) — 录音中按 `Esc` 会主动取消；音频设备变化不应把已录会话静默删除。

## 来源

- [LazyTyper-releases issue #208](https://github.com/oldcai/LazyTyper-releases/issues/208)
