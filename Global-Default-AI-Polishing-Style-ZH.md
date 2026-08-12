# 在所有场景使用默认 AI 润色风格

LazyTyper 可以把内置的 **Default / 默认风格** 作为全局兜底：没有命中某个应用或窗口专用风格时，就使用它。

English: [Use one default AI polishing Style everywhere](https://github.com/oldcai/LazyTyper-releases/wiki/Global-Default-AI-Polishing-Style)

## 使用方式

- 打开 **风格 / Styles**，配置带有 **Default** 标记的风格。
- 如果某个应用或窗口命中了专用风格，专用风格仍然优先。
- 没有其它风格命中时，Default 风格负责兜底润色。
- 如果希望某个快捷键始终走指定风格，也可以把快捷键的风格从 **自动** 改为指定风格。

## 版本说明

公开的 macOS / Windows `v1.9.2-nightly.1` 或更新版本已经包含这项能力：

- [macOS v1.9.2-nightly.1](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.2-nightly.1)
- [Windows v1.9.2-nightly.1](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.2-nightly.1-windows)

Linux 仍需等待对应的公开构建，不能仅凭 macOS / Windows 版本判断已发布。

## 相关页面

- [使用自定义 AI 模型名](https://github.com/oldcai/LazyTyper-releases/wiki/Use-Custom-AI-Model-Names-ZH)
- [每个风格可以单独设置不同的模型吗？](https://github.com/oldcai/LazyTyper-releases/wiki/Per-Style-Model-Config-ZH)
- 来源：[LazyTyper-releases#64](https://github.com/oldcai/LazyTyper-releases/issues/64)
