# macOS window stays white after launch

中文版本：[macOS 启动后窗口一直白屏](https://github.com/oldcai/LazyTyper-releases/wiki/macOS-White-Screen-After-Launch-ZH)

## Symptom

On macOS, LazyTyper creates a window after launch, but the content area stays white. The process keeps running. In the reported case, HTTP, audio, and transcription initialization still completed, yet the window could not be used. Relaunch, clearing cache and WebKit page data, regenerating config, and a full uninstall/reinstall did not clear it.

## Platform

Confirmed on one machine:

- macOS 26.6.2 (25G83), Apple Silicon / ARM64
- Reproduced on public macOS v1.9.2 (build `82651ecfc6cc`) and again after reinstall on public macOS `v1.9.3-nightly.0`
- The same reporter later said the problem was fixed on **1.9.4**

## What the logs support

Captured startup logs showed WebContent starting and requesting page navigation. Those navigations timed out after about 30 seconds. The captured range had no matching policy-decision return, page commit, or load-finished record, and no LazyTyper or WebKit crash report.

That supports a stalled first-screen navigation, not an audio or transcription initialization failure. It does **not** identify the root cause, and it does not say whether the cause was the app, WebKit, or the OS.

## Fix and release state

Install the public macOS universal build [v1.9.4](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.4) (`LazyTyper_1.9.4_universal.dmg`, published 2026-11-27).

The reporter closed [source issue #238](https://github.com/oldcai/LazyTyper-releases/issues/238) on 2026-12-14 after writing that 1.9.4 fixed the problem. That user confirmation is the evidence. The v1.9.4 release notes do **not** name a white-screen or WebKit-navigation fix, so the notes alone are not proof.

Do not treat these as a confirmed fix for this report:

- macOS `v1.9.3-nightly.0` still reproduced the white screen on this machine
- public notes for `v1.9.3-nightly.1`, `v1.9.3-nightly.2`, and stable v1.9.3 also do not name this fix
- the reporter did not post a separate retest for those builds before confirming v1.9.4

If v1.9.4 still shows a white window, include the About-page version and the tail of the startup log in a new public report.

## Not the Linux NVIDIA white screen

The [Debian 13.2 / KDE / X11 / NVIDIA white screen](https://github.com/oldcai/LazyTyper-releases/wiki/LazyTyper-X11-Debian-13.2-KDE-FAQ) is a different failure (`GBM-DRV error: nv_common_gbm_create_device failed`). Its `WEBKIT_DISABLE_COMPOSITING_MODE=1` workaround does not apply to this macOS report.

## Related

- [中文：macOS 启动后窗口一直白屏](https://github.com/oldcai/LazyTyper-releases/wiki/macOS-White-Screen-After-Launch-ZH)
- [Source feedback: macOS 26.6.2 white screen](https://github.com/oldcai/LazyTyper-releases/issues/238)
- [macOS v1.9.4](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.4)
- [Linux KDE/NVIDIA white screen (different cause)](https://github.com/oldcai/LazyTyper-releases/wiki/LazyTyper-X11-Debian-13.2-KDE-FAQ)
