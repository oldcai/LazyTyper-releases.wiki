# Linux tar.gz is missing local-model worker binaries

[中文说明](Linux-Tarball-Missing-Local-Model-Workers-ZH)

## Symptom

After extracting the Linux **binary tarball**, local-model transcription fails with:

```text
Failed to spawn worker: Unable to locate worker binary: lazytyper-aed-worker
Unable to locate worker binary: lazytyper-llama-worker
```

The same lookup can also fail for `lazytyper-clear-worker` and `lazytyper-whisper-worker`. This is not a permissions problem and not an incomplete model download: the worker files are absent from the extracted tree.

## Cause

The public Linux tarball claims to support local models, but the published tar.gz does not bundle the worker executables. Independently listing [`v1.9.2-nightly.5-linux`](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.2-nightly.5-linux) asset `LazyTyper-1.9.2-nightly.5-linux-x64.tar.gz` shows the main executable, libraries, scripts, icons, and sounds, but no worker binaries.

The **same release's DEB** does include:

- `/usr/bin/lazytyper-aed-worker`
- `/usr/bin/lazytyper-llama-worker`
- `/usr/bin/lazytyper-clear-worker`
- `/usr/bin/lazytyper-whisper-worker`

## Workaround / release state

On Debian/Ubuntu, install the matching DEB from the same Linux release instead of the tar.gz:

```bash
sudo dpkg -i LazyTyper_1.9.2-nightly.5_amd64.deb
sudo apt-get install -f
```

This is a **Debian/Ubuntu workaround only**. It does **not** mean the tarball is fixed. Until a later Linux release includes the workers in the tar.gz, treat the tarball as **not yet published as fixed**. AppImage/RPM were not independently verified for this packaging gap.

## Related

- Different from [FireRedASR2-AED missing `libcrispasr.dll` on Windows](FireRedASR2-AED-Missing-libcrispasr-DLL): that is a Windows native-DLL packaging failure after the worker already exists.
- Related Linux packaging family: [Linux recording memory grows until OOM](Linux-Recording-Memory-Growth-and-OOM)

## Source

- [LazyTyper-releases#225](https://github.com/oldcai/LazyTyper-releases/issues/225)
