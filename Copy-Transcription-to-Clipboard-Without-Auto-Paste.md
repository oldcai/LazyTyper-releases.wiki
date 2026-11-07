# Keep transcription in the clipboard without automatically inserting it

中文版本：[转写后只复制到剪贴板，不自动输入](https://github.com/oldcai/LazyTyper-releases/wiki/Copy-Transcription-to-Clipboard-Without-Auto-Paste-ZH)

## Symptom

After dictation, the recognized text is copied and automatically pasted into the focused application. You want to keep the result on the clipboard and decide where to paste it yourself.

## Current behavior and workaround

A dedicated **copy-only** output mode is not confirmed in the public builds checked for this article. The maintainer suggested this temporary workaround in [public feedback issue #236](https://github.com/oldcai/LazyTyper-releases/issues/236):

1. Use the clipboard-based output mode.
2. In LazyTyper's settings, change its paste shortcut to an uncommon combination that is not used by another app or system action (the issue suggested `Ctrl+Shift+Y` as an example).
3. Test with harmless text. If the automatic paste action no longer fires, the result should remain available on the clipboard; paste it manually when needed.

This is a shortcut workaround, not a first-class copy-only setting. The reporter did not confirm the workaround, so verify it in your own setup before relying on it.

## Cause and limitation

Clipboard-based output uses a paste action to insert the recognized text at the current caret. Changing the configured paste shortcut can prevent that automatic insertion, but it does not add a separate global or per-application copy-only mode.

## Platform and release state

The original report used `v1.9.0-nightly.2`; its operating system was not stated. The latest public stable releases checked are [macOS v1.9.2](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.2), [Windows v1.9.2](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.2-windows), and [Linux v1.9.2](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.2-linux); the latest public prereleases checked are [macOS v1.9.3-nightly.2](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.3-nightly.2), [Windows v1.9.3-nightly.1](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.3-nightly.1-windows), and [Linux x64 v1.9.3-nightly.2](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.3-nightly.2-linux). These release notes do not confirm a dedicated copy-only setting; no platform-specific shipped fix is verified.

## Related

- [Text behaves strangely in WeChat / why newer versions use clipboard mode](WeChat-Input-Issues)
- [macOS clipboard insertion fails with a non-Latin keyboard layout](macOS-Non-Latin-Keyboard-Layout-Paste-Issue)

## Source

- [LazyTyper-releases issue #236](https://github.com/oldcai/LazyTyper-releases/issues/236)
