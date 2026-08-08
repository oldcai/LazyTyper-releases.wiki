# Recording disappears after an audio-device change

[中文说明](Recording-Disappears-After-Audio-Device-Change-ZH)

## Symptom

During an active recording, an input device is connected or disconnected—for example, a wireless microphone receiver is turned on or off. LazyTyper then stops or loses the session, and older builds may show all of these symptoms:

- transcription and AI polishing never start;
- Home/history has no recording entry;
- restart shows no pending or recovery item;
- the UI had said that local backup was ready, but no recoverable recording is visible.

This is a data-preservation defect, not the expected result of changing microphones.

## Verified Windows fix

A confirmed Windows 11 case used middle-mouse-button toggle recording with a DJI Mic Mini receiver. The failure reproduced on stable `1.8.9` and `v1.9.0-nightly.4/.5`.

The public Windows build [`v1.9.0-nightly.7-windows`](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.0-nightly.7-windows) changed the audio-device transition path. The reporter then verified several one-minute recordings and one 21-minute recording while turning off the receiver before ending:

- audio spoken after the receiver was off was not captured, and the waveform correctly stopped;
- the recording made before disconnection remained available;
- ending the recording still produced normal transcription and polishing.

Upgrade to the latest Windows release (at least `v1.9.0-nightly.7-windows`) before retesting this exact failure.

## If it still happens

1. Do not clear app data or reinstall before checking recovery evidence.
2. Reproduce first with a short, non-important recording.
3. Report the exact LazyTyper version, recording shortcut/mode, device-change action, and logs around the failure.
4. State whether Home/history or restart shows any pending/recovery record.

## Related

- [What does Esc do during recording?](What-Does-Esc-Do-During-Recording) — pressing `Esc` during recording deliberately cancels the take; an audio-device change should not silently destroy the recorded session.

## Source

- [LazyTyper-releases issue #208](https://github.com/oldcai/LazyTyper-releases/issues/208)
