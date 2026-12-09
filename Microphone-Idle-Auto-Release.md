# Keep the microphone responsive without leaving it active forever

中文版本：<https://github.com/oldcai/LazyTyper-releases/wiki/Microphone-Idle-Auto-Release-ZH>

## Why this setting exists

Keeping a microphone active reduces startup delay for the next recording, which is useful for some Bluetooth microphones. Leaving a Bluetooth microphone active indefinitely can consume extra battery.

This setting is included in current `v1.9.2` nightly builds (macOS/Windows from `nightly.1`, Linux from `nightly.2`). LazyTyper provides **Idle auto release** under the **Keep microphone active** setting. After the selected idle period, the microphone is released; the next recording activates it again and may have a small startup delay.

## What “active” means — and what it does not mean

**Keep microphone active** keeps the input audio stream/device warm after a recording so the next recording can start faster, especially with Bluetooth microphones. The operating system may therefore show that the microphone is in use even while the user is not speaking.

This is different from a logical LazyTyper recording. An idle warm stream should not enter the `recording` state, show a live recording waveform, append audio to a new history item, or produce transcription text. If those happen while the user is idle, treat it as a separate recording-state/privacy bug rather than normal keep-microphone behavior.

When triaging a report, first ask one minimal discriminator: **does the user see only the OS microphone-use indicator, or does LazyTyper also show an active recording/waveform or create audio/history?**

If **Keep microphone active** is already off and the OS indicator still turns on when the Shortcuts page opens, that is not this setting. The device list warms the primary input stream without checking the setting, and that stream is released only when the next dictation ends or is cancelled. There is no recording waveform and no new history. See [LazyTyper-releases issue #250](https://github.com/oldcai/LazyTyper-releases/issues/250). Public macOS `v1.9.4` notes do not list a fix.

## Recommended setup

1. Open **Settings → Data & Privacy → Performance**.
2. Enable **Keep microphone active**.
3. Choose an **Idle auto release** duration, such as 15 minutes.
4. Verify that the microphone releases after the idle period and reconnects on the next recording.

A reporter confirmed the 15-minute setting works in practice.

## Related

- [Recording disappears after an audio-device change](Recording-Disappears-After-Audio-Device-Change) — releasing an idle microphone is expected; losing an active recording during a device transition is not.

## Source

- [LazyTyper-releases issue #158](https://github.com/oldcai/LazyTyper-releases/issues/158)
- [LazyTyper-releases issue #222](https://github.com/oldcai/LazyTyper-releases/issues/222) — example of distinguishing an OS microphone-use indicator from unintended logical recording.
