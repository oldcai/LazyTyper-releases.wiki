# Linux 录音时内存持续暴涨并触发 OOM

[English](Linux-Recording-Memory-Growth-and-OOM)

## 现象

在 Linux 上开始录音 / 连续转写后，LazyTyper **主进程**可能在 30–60 秒内从几百 MB 增长到数 GB；如果继续录音，内核可能通过 OOM Killer 直接杀死 LazyTyper。停止录音后，内存又可能迅速回落。

一个已确认案例出现在 Ubuntu 24.04、GNOME Wayland、AMD Cezanne / Radeon Vega 环境；火山实时转写和本地 Paraformer 路径都能复现，因此并非单一 provider 的问题。报告者在 LazyTyper `1.8.9` 和 `v1.9.0-nightly.4-linux` 上均复现。

这不同于本地模型正常占用较大内存：正常模型内存不应随录音时长持续增长，直到耗尽整机内存。

## 解决方法

升级到公开 Linux 版 [`v1.9.2-nightly.2-linux`](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.2-nightly.2-linux) 或更新的官方 Linux 构建。

受影响用户升级后已明确确认问题修复，并关闭了原报告。

## 如果新版本仍然复现

先停止录音，避免内存压力影响整个系统。再次反馈时请附上：

- LazyTyper 准确版本和 Linux 安装包类型；
- 桌面会话、GPU 和驱动信息；
- provider / 模型及大致录音时长；
- LazyTyper 主进程与 WebKit 子进程各自的 RSS；
- 对应录音时段附近的日志。

这些信息可以帮助区分音频 / 会话缓冲回归，以及 WebKit 或图形进程的内存增长。

## 来源

- [LazyTyper-releases issue #212](https://github.com/oldcai/LazyTyper-releases/issues/212)
