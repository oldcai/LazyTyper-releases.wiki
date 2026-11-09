# macOS cmux inserts dictated text twice with “Lock message window” enabled

A single dictation can appear twice in a cmux input field on macOS when LazyTyper’s **Lock message window** setting is enabled. In the reported case, LazyTyper’s history and output log showed one recognized result and one output operation, while cmux received the complete text twice; other commonly used apps did not show the same behavior.

中文版本：[macOS cmux 开启“锁定消息窗口”后听写内容重复插入](https://github.com/oldcai/LazyTyper-releases/wiki/macOS-cmux-Double-Insertion-ZH)

## Affected setup

- macOS 27.0.1 (26A434)
- LazyTyper 1.9.2 Universal
- cmux 0.65.2 (111), commit `9d01f956c`
- Qwen `qwen3-asr-flash-realtime`
- **Lock message window** enabled; clipboard output with the default `⌘V`; middle-mouse recording shortcut

## Workaround

Turn off **Settings → Text Output → Lock message window**. In the report, this stopped the duplicate insertion without changing the clipboard output mode or recording shortcut and without restarting LazyTyper.

## Cause and fix status

The logs showed an Accessibility (AX) direct-insertion success. The reporter suspected that cmux might receive the direct insertion and then a fallback paste, but that sequence was not confirmed. Treat this as a macOS direct-insertion / application-compatibility issue; the precise cause is unknown.

The reporter tested the same cmux setup with the setting enabled on [macOS Universal v1.9.3-nightly.2](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.3-nightly.2): one dictation inserted once, while v1.9.2 still inserted twice. This was one quick test and was described as “looks fixed,” so it is promising user verification, not proof across repeated runs or other apps. The later [stable macOS v1.9.3 Universal release](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.3) includes a Universal DMG, but its release notes do not specifically identify a cmux fix.

If the issue still occurs, keep **Lock message window** off as a workaround and report the LazyTyper, macOS, and cmux versions and whether the setting was enabled.

## Related

- [macOS Zen Browser double insertion](https://github.com/oldcai/LazyTyper-releases/wiki/macOS-Zen-Browser-Double-Insertion) is a separate app-specific report; its fix should not be assumed to cover cmux.
- Source: [LazyTyper-releases#241](https://github.com/oldcai/LazyTyper-releases/issues/241)
