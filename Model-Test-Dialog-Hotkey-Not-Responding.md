# Model-test dialog hotkey does not respond

中文版本：<https://github.com/oldcai/LazyTyper-releases/wiki/Model-Test-Dialog-Hotkey-Not-Responding-ZH>

## Symptom

The speech-model test dialog shows the configured shortcut (for example `RightControl`) but pressing or holding it leaves the dialog waiting for speech. Normal dictation outside the dialog may still work.

## Fix

Upgrade to `v1.9.2-nightly.2` or later for your platform, then test both the hold and short-press/toggle modes in the model-test dialog.

If it still fails, include your OS, exact LazyTyper version, configured shortcut, and whether both modes fail.

## Related

- [What does Esc do during recording?](What-Does-Esc-Do-During-Recording) — recording controls can behave differently across active-recording and processing stages.

## Source

- [LazyTyper-releases issue #182](https://github.com/oldcai/LazyTyper-releases/issues/182)
