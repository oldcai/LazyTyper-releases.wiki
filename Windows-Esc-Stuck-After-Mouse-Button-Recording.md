# Windows Esc key stays stuck after mouse-button recording

中文版本：<https://github.com/oldcai/LazyTyper-releases/wiki/Windows-Esc-Stuck-After-Mouse-Button-Recording-ZH>

## Symptom

On Windows, a recording triggered by a mouse side button can finish, but the system-wide `Esc` key remains captured. Older affected builds may require another mouse-button + `Esc` gesture before `Esc` works again.

A confirmed environment used Windows 11, LazyTyper `v1.8.8`, a Logitech M585/M590 through a Unifying Receiver, and Logitech Options 9.40.86.

## Fix

Upgrade to Windows `v1.9.2-nightly.1` or later. The fix releases shortcut/hook state correctly after normal completion and cancellation. The reporter confirmed the problem no longer reproduced after upgrading.

If it returns, include:

- exact Windows and LazyTyper versions;
- mouse model, receiver/connection, and driver software;
- whether it follows normal completion, cancellation, or rapid repeated recordings;
- whether bare `Esc` fails in other applications.

## Related

- [What does Esc do during recording?](What-Does-Esc-Do-During-Recording) — expected Esc behavior while a recording is in progress.
- [Middle-click starts recording](Disable-Middle-Mouse-Short-Press-Wake) — how to clear the hidden MouseMiddle shortcut. That is not an Esc-stuck bug.

## Source

- [LazyTyper-releases issue #171](https://github.com/oldcai/LazyTyper-releases/issues/171)
