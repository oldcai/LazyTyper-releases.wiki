# macOS clipboard insertion fails with a non-Latin keyboard layout

On older macOS builds, LazyTyper clipboard-mode insertion could fail when the active keyboard layout was neither Chinese nor English, such as a Russian layout. Keyboard simulation could still work.

中文版本：[macOS 非中英文键盘布局下剪贴板输入异常](https://github.com/oldcai/LazyTyper-releases/wiki/macOS-Non-Latin-Keyboard-Layout-Paste-Issue-ZH)

## Fix

Upgrade to [macOS v1.9.2-nightly.1](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.2-nightly.1) or newer. The paste shortcut is now sent independently of the current keyboard layout.

If it still reproduces, include:

- macOS and LazyTyper versions;
- active keyboard layout;
- output mode (clipboard or keyboard simulation);
- affected target app.

## Related

- [macOS Zen Browser inserts text twice](https://github.com/oldcai/LazyTyper-releases/wiki/macOS-Zen-Browser-Double-Insertion)
- [WeChat input issues](https://github.com/oldcai/LazyTyper-releases/wiki/WeChat-Input-Issues)
- Source: [LazyTyper-releases#169](https://github.com/oldcai/LazyTyper-releases/issues/169)
