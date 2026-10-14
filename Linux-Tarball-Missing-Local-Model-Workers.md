# Linux tar.gz is missing local-model worker binaries

[中文说明](Linux-Tarball-Missing-Local-Model-Workers-ZH)

## Symptom

After extracting the Linux **binary tarball**, local-model transcription fails with:

```text
Failed to spawn worker: Unable to locate worker binary: lazytyper-aed-worker
Unable to locate worker binary: lazytyper-llama-worker
```

The same lookup can also fail for `lazytyper-clear-worker` and `lazytyper-whisper-worker`. This is not a permissions problem and not an incomplete model download: the worker files are absent from the extracted tree.

## Cause and affected nightly releases

The public Linux tarball in [`v1.9.2-nightly.5-linux`](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.2-nightly.5-linux) omitted the local-model worker executables, although the same release's DEB included them. The later [`v1.9.2-nightly.6-linux`](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.2-nightly.6-linux) tarball also lacked `lazytyper-aed-worker`, `lazytyper-llama-worker`, `lazytyper-clear-worker`, `lazytyper-whisper-worker`, and `lazytyper-mcp`. Those older assets remain affected.

## Current stable release verification

Public Linux stable [`v1.9.2`](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.2-linux) was published on 2026-10-12. The published `LazyTyper-1.9.2-linux-x64.tar.gz` asset was independently downloaded and listed: it has 43 entries and includes all five required sidecars:

- `lazytyper-aed-worker`
- `lazytyper-llama-worker`
- `lazytyper-clear-worker`
- `lazytyper-whisper-worker`
- `lazytyper-mcp`

Verified asset SHA-256: `72ce5371731457b4663efddccca1888c43c8f72e3bdffce850d1fce89c6ee20c`.

The stable `v1.9.2` tarball is therefore **fixed at the package-content level**. This confirms that the worker files are present; it does not claim every Linux distribution's runtime dependencies are satisfied. The earlier source report [#225](https://github.com/oldcai/LazyTyper-releases/issues/225) was closed before this stable release, so that closure was not a user-side test of `v1.9.2`. For Debian/Ubuntu users of the affected `.5`/`.6` nightlies, the same-version DEB remains a workaround.

## Related

- [Linux release package filenames are case-sensitive](Linux-Release-Asset-Filenames) — a filename/glob mismatch is separate from missing worker contents.
- Different from [FireRedASR2-AED missing `libcrispasr.dll` on Windows](FireRedASR2-AED-Missing-libcrispasr-DLL): that is a Windows native-DLL packaging failure after the worker already exists.
- Related Linux packaging family: [Linux recording memory grows until OOM](Linux-Recording-Memory-Growth-and-OOM)

## Source

- [LazyTyper-releases#225](https://github.com/oldcai/LazyTyper-releases/issues/225)
