# 使用自定义 AI 模型名

LazyTyper 的 AI 润色 provider 设置支持添加自定义模型 ID，不必只使用内置下拉列表。

English: [Use custom AI model names](https://github.com/oldcai/LazyTyper-releases/wiki/Use-Custom-AI-Model-Names)

## 适用场景

- OpenAI 兼容 provider 提供了 LazyTyper 列表里没有的模型。
- Provider 刚发布新的模型 ID，LazyTyper 预设列表还没更新。
- 不同 provider 账号需要使用不同的自定义模型 ID。

## 操作思路

1. 打开 AI 润色 provider 配置。
2. 选择对应 provider，或使用 **OpenAI Compatible** 配置。
3. 在自定义模型输入框中添加准确的模型 ID，然后选中使用。
4. 先完成 provider 测试，再把它用于风格。

这里说的是 AI 润色模型名，不等同于在线 ASR 的模型 / provider 配置。

## 版本说明

公开的 macOS / Windows `v1.9.2-nightly.1` 已包含这项能力；Linux 需要等待对应公开构建。

## 相关页面

- [在所有场景使用默认 AI 润色风格](https://github.com/oldcai/LazyTyper-releases/wiki/Global-Default-AI-Polishing-Style-ZH)
- [每个风格可以单独设置不同的模型吗？](https://github.com/oldcai/LazyTyper-releases/wiki/Per-Style-Model-Config-ZH)
- 来源：[LazyTyper-releases#64](https://github.com/oldcai/LazyTyper-releases/issues/64)
