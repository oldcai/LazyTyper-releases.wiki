# Linux recording memory grows by gigabytes and can trigger OOM

[中文说明](Linux-Recording-Memory-Growth-and-OOM-ZH)

## Symptom

While a recording / continuous transcription session is active on Linux, the LazyTyper **main process** can grow from a few hundred MB to several GB within 30–60 seconds. If recording continues, the kernel may kill LazyTyper through the OOM killer. Memory may fall again as soon as the recording stops.

One confirmed report reproduced this on Ubuntu 24.04, GNOME Wayland, and AMD Cezanne / Radeon Vega. It affected both Volcano live transcription and a local Paraformer path, so it was not limited to one provider. The reporter reproduced it on LazyTyper `1.8.9` and `v1.9.0-nightly.4-linux`.

This is different from normal local-model memory use: model memory can be large but should not keep growing with recording duration until the system runs out of memory.

## Fix

Upgrade to public Linux [`v1.9.2-nightly.2-linux`](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.2-nightly.2-linux) or a newer official Linux build.

The affected reporter verified that the issue was fixed in the latest build and closed the source report after upgrading.

## If it happens again

Stop the recording before memory pressure affects the whole system. When reporting a recurrence, include:

- exact LazyTyper version and Linux package type;
- desktop session and GPU/driver details;
- provider/model and approximate recording duration;
- separate RSS for the LazyTyper main process and WebKit child processes;
- logs around the affected recording session.

These details help distinguish an audio/session buffer regression from WebKit or graphics-process memory growth.

## Source

- [LazyTyper-releases issue #212](https://github.com/oldcai/LazyTyper-releases/issues/212)
