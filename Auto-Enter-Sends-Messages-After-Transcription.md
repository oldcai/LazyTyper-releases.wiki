# Why does LazyTyper send messages automatically after transcription?

中文版本：<https://github.com/oldcai/LazyTyper-releases/wiki/Auto-Enter-Sends-Messages-After-Transcription-ZH>

## Symptom

After transcription, LazyTyper inserts the text and immediately presses **Enter**, so a message is sent before the user can review or edit it.

## Cause

The **`Auto Enter`** switch in the advanced hotkey settings is enabled. This is a configurable send-after-insertion action, not a transcription failure.

## Fix

1. Open LazyTyper **Settings**.
2. Open the **Hotkeys** section and its advanced settings.
3. Turn off **`Auto Enter`**.
4. Transcribe again; the text should be inserted without being sent automatically.

If the switch is already off and Enter is still sent, treat that as a separate input/action bug and report the operating system, LazyTyper version, target application, and the relevant hotkey settings.

## Platform and release-state note

This answer is setting-based. The source report did not establish a version-specific regression; the reporter confirmed that disabling **`Auto Enter`** resolved it. No particular platform build is required for this configuration fix.

## Related

- [Text behaves strangely in WeChat / Why newer versions use clipboard mode](WeChat-Input-Issues) — a target-application text-insertion issue is different from an enabled Auto Enter action.

## Source

- [LazyTyper-releases issue #224](https://github.com/oldcai/LazyTyper-releases/issues/224) — the reporter confirmed that disabling **`Auto Enter`** solved the problem.
