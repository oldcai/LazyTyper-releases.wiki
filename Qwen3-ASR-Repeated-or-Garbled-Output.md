# Qwen3-ASR repeats or produces garbled text

[中文说明](Qwen3-ASR-Repeated-or-Garbled-Output-ZH)

Quick links: [Symptom](#symptom) · [Cause](#cause) · [Fix and release state](#fix-and-release-state) · [Platform and settings](#platform-and-settings) · [Related issue family](#related-issue-family)

## Symptom

A local Qwen3-ASR 1.7B transcription can produce large amounts of repeated or unintelligible text. In the report below, SenseVoice Small worked on the same AMD AI MAX+ 395 system, and Qwen3-ASR also worked on an Intel Arc 140T comparison. The original report used LazyTyper `1.8.7`.

## Cause

After `1.8.7`, maintainers identified and fixed multiple Qwen3-ASR failure paths that could produce repeated or unrelated output, including cold-start hotword/prompt echo and recording-level VAD chunking that degraded autoregressive decoding. The public report does not isolate which failure path caused the AI MAX+ 395 example; do not assume that every garbled result has the same cause. See the [reported symptom](#symptom), the [fix and release state](#fix-and-release-state), and the [source issue](https://github.com/oldcai/LazyTyper-releases/issues/152).

## Fix and release state

The current public Windows stable release is [`v1.9.2-windows`](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.2-windows), with the x64 installer available. The reporter replied “已修正” after being asked to retest Windows [`v1.9.2-nightly.6-windows`](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.2-nightly.6-windows). They did not restate the exact installed version, so record this only as user-confirmed fixed in that retest thread, not proof that all platforms or all Qwen3-ASR errors are fixed. The stable release notes do not name this specific issue, and no separate retest on `v1.9.2-windows` is recorded.

If the same repeated/garbled output returns, update or reopen [LazyTyper-releases#152](https://github.com/oldcai/LazyTyper-releases/issues/152) with the current app version, model variant, and a short redacted output example.

## Platform and settings

- Confirmed report family: Windows local ASR on AMD AI MAX+ 395; exact Windows edition was not stated.
- Comparison reported: SenseVoice Small on the same system and Qwen3-ASR/SenseVoice Small on Intel Arc 140T did not show the same symptom.
- No Linux or macOS reproduction/verification is established by this report.

## Related issue family

- The broader [Qwen3-ASR accuracy and performance discussion in #179](https://github.com/oldcai/LazyTyper-releases/issues/179) is related model context, but it is not evidence that this specific repeated-output symptom persists.
- The [Windows AMD local-model bootstrap/fallback report #153](https://github.com/oldcai/LazyTyper-releases/issues/153) concerns worker loading and CPU fallback, not repeated/garbled output; keep those failure modes separate.

## Source

- [LazyTyper-releases#152](https://github.com/oldcai/LazyTyper-releases/issues/152)
