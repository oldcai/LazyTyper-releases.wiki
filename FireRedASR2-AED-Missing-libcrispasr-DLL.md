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

## Known GPU boundary for FireRed Q4_K

CrispASR supports GPU backends for its ggml runtime, but FireRedASR2-AED Q4_K is not currently a full-stage GPU path. Upstream CrispASR commit [`d6e2ad85`](https://github.com/oldcai/CrispASR/commit/d6e2ad8551b3636d5313e1e1670b7bb4f740249c) added split-loading of the FireRed **encoder** onto the GPU and reports about 2.3× encoder speedup on Metal and 2.1× on Vulkan/MoltenVK. The same upstream change explicitly says that `dec.*` remains on the CPU for the Q4_K SIMD vecmat decode path; decoder work then remains the main bottleneck.

Therefore:

- `GPU available` or `n_gpu_layers=-1` does not mean every FireRed stage runs on the GPU;
- a log showing GPU selection can still be consistent with CPU decoder work;
- near-real-time Windows throughput can be a known model/quantization boundary, not proof that the NVIDIA/Vulkan driver is unused;
- backend/device/fallback diagnostics are still useful to detect a genuine CPU fallback or a disabled encoder path.

LazyTyper's current diagnostics distinguish encoder GPU intent from the expected `decoder_residency=cpu_by_firered_design`. Future full-pipeline acceleration would require an upstream decoder GPU/Q4_K kernel path or a different model/quantization route; it is not a simple settings toggle today.

## Latest Windows diagnostic example

A public Windows [`v1.9.2-nightly.5-windows`](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.2-nightly.5-windows) retest on an RTX 3060 Laptop reported:

- `preflight_backend=vulkan`, the RTX 3060 selected, and `preflight_encoder_gpu_enabled=true`;
- `preflight_decoder_residency=cpu_by_firered_design` and `preflight_fallback_reason=none`;
- a 6.78-second sample taking 5.26–5.86 seconds to decode on warm runs (RTF 0.777–0.865).

This confirms that the encoder GPU path can be selected without making the Q4_K decoder GPU-accelerated. The near-real-time performance report therefore remains open as a throughput/backend investigation, not a missing-GPU or missing-DLL diagnosis. See the source retest log [here](https://github.com/oldcai/LazyTyper-releases/issues/214#issuecomment-5710307033).

The continuing performance/backend investigation originated from [issue #214](https://github.com/oldcai/LazyTyper-releases/issues/214). See the public upstream implementation notes in the [FireRed encoder GPU A/B harness](https://github.com/oldcai/CrispASR/blob/main/tools/kaggle/firered-enc-gpu-ab/crispasr-firered-enc-gpu-ab.py).

## Source

- [LazyTyper-releases issue #200](https://github.com/oldcai/LazyTyper-releases/issues/200)
- [LazyTyper-releases issue #214](https://github.com/oldcai/LazyTyper-releases/issues/214#issuecomment-5665297883)
- [LazyTyper-releases issue #214 latest Windows retest](https://github.com/oldcai/LazyTyper-releases/issues/214#issuecomment-5710307033)
