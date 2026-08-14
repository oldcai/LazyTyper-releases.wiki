# Keep the microphone responsive without leaving it active forever

中文版本：<https://github.com/oldcai/LazyTyper-releases/wiki/Microphone-Idle-Auto-Release-ZH>

## Why this setting exists

Keeping a microphone active reduces startup delay for the next recording, which is useful for some Bluetooth microphones. Leaving a Bluetooth microphone active indefinitely can consume extra battery.

This setting is included in current `v1.9.2` nightly builds (macOS/Windows from `nightly.1`, Linux from `nightly.2`). LazyTyper provides **Idle auto release** under the **Keep microphone active** setting. After the selected idle period, the microphone is released; the next recording activates it again and may have a small startup delay.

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
