# Windows 睡眠唤醒后出现重复任务栏图标

[English](https://github.com/oldcai/LazyTyper-releases/wiki/Windows-Duplicate-Tray-Icons-After-Sleep)

## 症状

Windows **睡眠 → 唤醒** 后，任务栏或通知区域的溢出面板里可能出现两个 LazyTyper 图标。一个图标可以点击或右键，另一个没有反应。退出那个能响应的 LazyTyper 后，两个图标都会消失。正常启动和普通使用时可能没有问题。

这是**托盘图标状态异常**，不能仅凭图标数量认定程序启动了两次。应先查看任务管理器里的 LazyTyper 进程数量。

## 原因

已确认的来源环境是 Windows 11 25H2（OS build `26200.8875`）、LazyTyper `v1.9.1`；睡眠前后任务管理器都只有一个 LazyTyper 进程。因此更像是睡眠恢复过程中的失效托盘状态或托盘重建问题，而不是多开进程。

相关的 [Windows 重复托盘图标问题族](https://github.com/oldcai/LazyTyper-releases/issues/189) 也曾在没有明确睡眠触发条件时出现，所以不同报告的触发路径不一定完全相同。

## 临时办法 / 修复验证

1. 如果出现重复图标，退出那个能响应的 LazyTyper；失效图标应随之消失。
2. 当时曾请反馈者在公开 Windows `v1.9.2-nightly.5` 上复测；用户后来表示连续测试几次都未再出现，但没有重写实际测试的完整版本号。
3. 这只能作为该来源反馈中的有效验证信号，不保证所有旧版本或所有 Windows 生命周期路径都已解决。
4. 如果再次出现，先记录完整 LazyTyper 版本、Windows 版本/build、进程数量、触发前发生了什么，以及截图，再重启程序。

目前已有更新的公开 Windows [`v1.9.2-nightly.6`](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.2-nightly.6-windows)。issue #226 没有明确确认在 `.6` 上复测，因此不要把它说成该 issue 已单独验证过的版本。

## 平台

- 平台：Windows x64
- 生命周期：睡眠 → 唤醒
- 相关环境：Windows 11 25H2，OS build `26200.8875`
- 当时请求复测的构建：[`v1.9.2-nightly.5-windows`](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.2-nightly.5-windows)；用户未重述实际测试版本
- 更新的公开构建：[`v1.9.2-nightly.6-windows`](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.2-nightly.6-windows)；#226 未明确确认在此版本复测

## 相关来源 issue

- [LazyTyper-releases#226](https://github.com/oldcai/LazyTyper-releases/issues/226) — 睡眠唤醒后出现重复图标；用户后来表示多次复测未再出现。
- [LazyTyper-releases#189](https://github.com/oldcai/LazyTyper-releases/issues/189) — Windows 重复托盘图标问题族，触发条件不同或未知。

## 来源 / 状态

可复用的判断方法是：**唤醒后先区分失效托盘状态和多进程，再升级后复测；如果图标回来，记录进程数量和触发时机。**
