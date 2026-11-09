# macOS Zen Browser 文字重复插入

旧版 macOS LazyTyper 在 Zen Browser / Gecko 输入框中可能把同一次识别结果插入两遍：剪贴板模式会几乎同时粘贴两份；键盘模拟模式可能先粘贴一份，再逐字输入第二份。原报告中的 Chrome / Safari 正常。

English: [macOS Zen Browser inserts dictation text twice](https://github.com/oldcai/LazyTyper-releases/wiki/macOS-Zen-Browser-Double-Insertion)

## 解决方法

升级到 [macOS v1.9.2-nightly.1](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.2-nightly.1) 或更新版本。

如果新版仍会重复插入，请补充 LazyTyper、macOS、Zen / Firefox 版本、输出模式，以及原版 Firefox 是否也复现。

## 相关页面

- [macOS 非中英文键盘布局下剪贴板输入异常](https://github.com/oldcai/LazyTyper-releases/wiki/macOS-Non-Latin-Keyboard-Layout-Paste-Issue-ZH)
- [macOS cmux 开启“锁定消息窗口”后文字重复插入](https://github.com/oldcai/LazyTyper-releases/wiki/macOS-cmux-Double-Insertion-ZH) 是另一个独立的应用兼容案例，不能据此推断 Zen Browser 的修复也覆盖 cmux。
- [微信输入框异常](https://github.com/oldcai/LazyTyper-releases/wiki/WeChat-Input-Issues-ZH)
- 来源：[LazyTyper-releases#185](https://github.com/oldcai/LazyTyper-releases/issues/185)
