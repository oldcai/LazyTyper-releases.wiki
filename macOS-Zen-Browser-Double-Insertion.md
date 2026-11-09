# macOS Zen Browser inserts dictation text twice

Older macOS builds could insert one LazyTyper result twice in Zen Browser / Gecko input fields. Clipboard mode could paste two copies immediately; keyboard-simulation mode could paste once and then type a second copy. Chrome and Safari were not affected in the reported case.

中文版本：[macOS Zen Browser 文字重复插入](https://github.com/oldcai/LazyTyper-releases/wiki/macOS-Zen-Browser-Double-Insertion-ZH)

## Fix

Upgrade to [macOS v1.9.2-nightly.1](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.2-nightly.1) or newer.

If duplicate insertion remains, include the LazyTyper, macOS, Zen/Firefox versions, selected output mode, and whether original Firefox also reproduces.

## Related

- [macOS clipboard insertion with non-Latin layouts](https://github.com/oldcai/LazyTyper-releases/wiki/macOS-Non-Latin-Keyboard-Layout-Paste-Issue)
- [macOS cmux double insertion with “Lock message window” enabled](https://github.com/oldcai/LazyTyper-releases/wiki/macOS-cmux-Double-Insertion) is a separate app-specific report; do not assume this Zen Browser fix covers it.
- [WeChat input issues](https://github.com/oldcai/LazyTyper-releases/wiki/WeChat-Input-Issues)
- Source: [LazyTyper-releases#185](https://github.com/oldcai/LazyTyper-releases/issues/185)
