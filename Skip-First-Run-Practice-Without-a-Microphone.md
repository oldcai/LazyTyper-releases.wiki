# Skip first-run practice when no microphone is available

中文版本：[没有麦克风时跳过首次设置实操演练](https://github.com/oldcai/LazyTyper-releases/wiki/Skip-First-Run-Practice-Without-a-Microphone-ZH)

## Symptom

On first launch, onboarding asks the user to complete a live dictation practice. A desktop without a microphone—or a user who cannot speak aloud—may be unable to advance, even when they only want to use file transcription.

## Cause

The practice step previously depended on completing a successful microphone recording before setup could continue. That blocked users who had no input device or could not use live dictation.

## Fix

The public `v1.9.3-nightly.0` builds provide a way to skip the practice when no microphone is available. The reporter confirmed the flow worked in [source issue #234](https://github.com/oldcai/LazyTyper-releases/issues/234) after testing a corresponding build. The reporter did not state which operating system they tested.

Choose the build for your platform:

- [macOS universal build](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.3-nightly.0)
- [Windows x64 build](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.3-nightly.0-windows)
- [Linux x64 builds](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.3-nightly.0-linux)

## Platform and release state

These are public prereleases, not stable releases. The newest stable LazyTyper builds remain `v1.9.2` for macOS, Windows, and Linux; the public release notes do not explicitly describe the no-microphone skip change. If you need this path now, use the matching `v1.9.3-nightly.0` platform build and treat it as prerelease software. Do not assume a stable `v1.9.2` installation contains the change.

If the practice still blocks setup, include your operating system, exact LazyTyper version, and whether the skip/back control is visible in a new public report.

## Related

- [中文：没有麦克风时跳过首次设置实操演练](https://github.com/oldcai/LazyTyper-releases/wiki/Skip-First-Run-Practice-Without-a-Microphone-ZH)
- [Source feedback: no microphone blocks first-run setup](https://github.com/oldcai/LazyTyper-releases/issues/234)
- [macOS stable v1.9.2](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.2) · [Windows stable v1.9.2](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.2-windows) · [Linux stable v1.9.2](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.2-linux)
