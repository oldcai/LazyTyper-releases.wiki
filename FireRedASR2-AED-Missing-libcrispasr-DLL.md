# FireRedASR2-AED cannot start: `libcrispasr.dll` is missing on Windows

[中文说明](FireRedASR2-AED-Missing-libcrispasr-DLL-ZH)

## Symptom

When selecting or starting **FireRedASR2-AED** on Windows, a system dialog appears:

> `lazytyper-aed-worker.exe - System Error`
>
> The code execution cannot proceed because `libcrispasr.dll` was not found. Reinstalling the program may fix this problem.

The model cannot start because its native worker exits before model initialization.

## What this means

This symptom points to a missing native dependency in the FireRedASR2-AED worker/package. One confirmed case occurred after an in-place upgrade to LazyTyper `v1.9.0-nightly.1` on Windows.

It is different from [Windows startup error 0xc0000142 / MSVCP140.dll](Windows-Startup-Error-0xc0000142), which usually points to the Microsoft Visual C++ runtime. Do not download individual DLL files from unofficial websites.

## Fix

1. Exit LazyTyper.
2. Upgrade with the newest official Windows installer.
3. Start FireRedASR2-AED again.

An affected reporter confirmed that public Windows [`v1.9.0-nightly.2-windows`](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.0-nightly.2-windows) starts the model successfully after `v1.9.0-nightly.1` had shown the missing-DLL error.

If the same dialog still appears on a newer build, report:

- exact LazyTyper version;
- whether this was a fresh install or an in-place upgrade;
- the full dialog text or screenshot.

## If the model starts but is slow

That is a separate performance/backend problem, not the missing-DLL packaging failure. Record the CPU/GPU model, regular-vs-Lite processing time, and any backend/device/fallback log. The Windows `v1.9.0-nightly.5-windows` release added FireRedASR2-AED Lite, but that alone does not prove Vulkan/backend throughput is fixed.

## Source

- [LazyTyper-releases issue #200](https://github.com/oldcai/LazyTyper-releases/issues/200)
