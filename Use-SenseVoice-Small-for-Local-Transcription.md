# Use SenseVoice Small for local transcription

**中文版本:** [在 LazyTyper 中使用 SenseVoice Small 进行本地转录](https://github.com/oldcai/LazyTyper-releases/wiki/Use-SenseVoice-Small-for-Local-Transcription-ZH)

## Symptom

You want to use a smaller, quantized SenseVoice Small model (the source reporter estimated roughly 300 MB), or a manually replaced model file no longer loads in LazyTyper.

## Current answer

LazyTyper already offers the standard **SenseVoice Small** as a built-in local transcription model. Download and select it through the app's built-in local-model controls. Do not replace files in its model directory by hand.

The maintainer explained that model files, their manifest, and runtime validation must match. Replacing only a model file is not a supported way to install another variant and can leave the model unable to load.

## Quantized / lower-memory variant

A quantized SenseVoice Small is a separate model option, not a drop-in replacement for the existing model. The public feedback thread does not confirm that the requested lower-memory variant shipped or give a release date. Check the public release notes for a confirmed update; do not infer support from a third-party model file or from the standard SenseVoice option.

## Platform and release state

The source report did not specify an operating system or hardware, so it does not establish platform-specific compatibility or a memory target. The public stable [v1.9.2 release](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.2) and [v1.9.3-nightly.0](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.3-nightly.0) describe local transcription support but do not name a quantized SenseVoice option. No public release confirmation or ETA for that variant was found in the cited thread or those release notes.

If you only need to move model files off a full drive, see [Change local model storage path](https://github.com/oldcai/LazyTyper-releases/wiki/Change-Local-Model-Storage-Path). Moving the files changes their location, not the model's size or runtime memory use.

## Related

- [Change local model storage path](https://github.com/oldcai/LazyTyper-releases/wiki/Change-Local-Model-Storage-Path) — storage location is different from model quantization.
- [中文：在 LazyTyper 中使用 SenseVoice Small 进行本地转录](https://github.com/oldcai/LazyTyper-releases/wiki/Use-SenseVoice-Small-for-Local-Transcription-ZH)

## Sources

- [LazyTyper-releases issue #139](https://github.com/oldcai/LazyTyper-releases/issues/139) — maintainer clarified that standard SenseVoice Small is already available locally and manual model-file replacement is unsupported; the reporter asked about a lower-memory quantized variant.
- [LazyTyper v1.9.2 release notes](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.2)
- [LazyTyper v1.9.3-nightly.0 release notes](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.3-nightly.0)
