# Qwen3-ASR 输出重复或乱码

English: [Qwen3-ASR repeats or produces garbled text](Qwen3-ASR-Repeated-or-Garbled-Output)

快速导航：[症状](#症状) · [原因](#原因) · [修复与发布状态](#修复与发布状态) · [平台与设置](#平台与设置) · [相关问题族](#相关问题族)

## 症状

本地 Qwen3-ASR 1.7B 可能产生大量重复或无法理解的文字。下面的反馈中，同一台 AMD AI MAX+ 395 上的 SenseVoice Small 正常；对比用的 Intel Arc 140T 上，Qwen3-ASR 和 SenseVoice Small 也正常。原始反馈使用 LazyTyper `1.8.7`。

## 原因

`1.8.7` 之后，维护者修复了多个可能导致 Qwen3-ASR 重复或无关输出的路径，包括冷启动时回显热词/提示词，以及录音级 VAD 分块导致自回归解码退化。公开反馈没有定位 AI MAX+ 395 这一次具体命中了哪条路径；不能假设所有乱码都来自同一个原因。可从[症状](#症状)、[修复与发布状态](#修复与发布状态)和[来源 issue](https://github.com/oldcai/LazyTyper-releases/issues/152)相互核对。

## 修复与发布状态

目前 Windows 已发布正式版 [`v1.9.2-windows`](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.2-windows)，包含 Windows x64 安装包。此前维护者请用户在 Windows [`v1.9.2-nightly.6-windows`](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.2-nightly.6-windows) 复测后，用户回复“已修正”；回复没有再次明确填写实际安装版本，所以应记录为“在最新版复测对话中由用户确认修复”，不要扩大成所有平台或所有 Qwen3-ASR 问题都已解决。正式版 release notes 没有单独列出本故障，也没有该 issue 在 `v1.9.2-windows` 上的独立复测。

如果再次出现同样的重复/乱码，请在 [LazyTyper-releases#152](https://github.com/oldcai/LazyTyper-releases/issues/152) 更新或重开反馈，并注明当前版本、模型变体和一小段已脱敏的输出示例。

## 平台与设置

- 已确认的问题场景：Windows 本地识别、AMD AI MAX+ 395；未说明具体 Windows 版本。
- 用户对比称：同一设备上的 SenseVoice Small，以及 Intel Arc 140T 上的 Qwen3-ASR / SenseVoice Small，没有出现相同症状。
- 该反馈不能证明 Linux 或 macOS 上已复现或已验证。

## 相关问题族

- 更广泛的 [Qwen3-ASR 准确率与性能讨论 #179](https://github.com/oldcai/LazyTyper-releases/issues/179) 可作模型背景，但不能据此认定这条重复输出故障仍存在。
- [Windows AMD 本地模型启动/fallback 反馈 #153](https://github.com/oldcai/LazyTyper-releases/issues/153) 讨论的是 worker 加载和 CPU fallback，不是重复/乱码输出；应区分这些故障模式。

## 来源

- [LazyTyper-releases#152](https://github.com/oldcai/LazyTyper-releases/issues/152)
