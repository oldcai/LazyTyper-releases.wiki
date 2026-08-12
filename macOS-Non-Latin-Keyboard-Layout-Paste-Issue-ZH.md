# macOS 非中英文键盘布局下剪贴板输入异常

旧版 macOS LazyTyper 在当前键盘布局不是中文或英文（例如俄语布局）时，剪贴板模式可能无法正常上屏；同一环境下键盘模拟模式可能正常。

English: [macOS clipboard insertion fails with a non-Latin keyboard layout](https://github.com/oldcai/LazyTyper-releases/wiki/macOS-Non-Latin-Keyboard-Layout-Paste-Issue)

## 解决方法

升级到 [macOS v1.9.2-nightly.1](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.2-nightly.1) 或更新版本。新版会用不受当前键盘布局影响的方式发送粘贴快捷键。

如果新版仍能复现，请补充：

- macOS 和 LazyTyper 版本；
- 当前键盘布局；
- 输出模式（剪贴板 / 键盘模拟）；
- 出问题的目标应用。

## 相关页面

- [macOS Zen Browser 文字重复插入](https://github.com/oldcai/LazyTyper-releases/wiki/macOS-Zen-Browser-Double-Insertion-ZH)
- [微信输入框异常](https://github.com/oldcai/LazyTyper-releases/wiki/WeChat-Input-Issues-ZH)
- 来源：[LazyTyper-releases#169](https://github.com/oldcai/LazyTyper-releases/issues/169)
