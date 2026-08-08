# What does Esc do during recording?

中文版本：<https://github.com/oldcai/LazyTyper-releases/wiki/What-Does-Esc-Do-During-Recording-ZH>

## Q
Can I press `Esc` to stop recording and keep/transcribe what has already been recorded?

## A
In current LazyTyper versions, pressing `Esc` **while recording** cancels that recording. The captured audio is not transcribed or inserted. This is the built-in behavior, not a setting that can be enabled or disabled.

To stop and keep the recording:
- **Hold mode:** release the configured recording shortcut.
- **Toggle / Smart mode:** press the configured recording shortcut again.

`Esc` can behave differently after recording has already stopped—for example, during an optional AI-processing stage it may skip that stage and output the current text. That is a different phase from cancelling an active recording.

## Related
- [Recording disappears after an audio-device change](Recording-Disappears-After-Audio-Device-Change) — an audio-device transition should not silently destroy the recorded session.

## Source
- [LazyTyper-releases issue #204](https://github.com/oldcai/LazyTyper-releases/issues/204)
