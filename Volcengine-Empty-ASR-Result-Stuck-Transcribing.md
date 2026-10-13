# Volcengine ASR stays in “Transcribing” after a silent recording

中文版本：[火山语音静音/空结果一直显示“转写中”或报错](Volcengine-Empty-ASR-Result-Stuck-Transcribing-ZH)

## Symptom

With Volcengine / Doubao streaming speech recognition, finishing a recording without speaking can leave the **Transcribing** animation running for a long time and then show a no-text recognition error. In the reported case, a recording with speech returned quickly; the delay happened on the silent take.

## Cause

The provider can return an empty final transcription for a silent recording. Older handling treated that empty result as a recognition failure or waited too long instead of ending through the no-speech path. This is different from pressing `Esc` **while recording**, which cancels the take.

## Fix and platform release state

- **Windows:** Public stable [`v1.9.2`](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.2-windows) is available. The reporter in the source issue confirmed that, on Windows `v1.9.2`, holding F3 without speaking no longer leaves the animation stuck; it closes quickly.
- **Linux:** Public stable [`v1.9.2`](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.2-linux) is available for DEB, RPM, AppImage, and tar.gz. The source reporter did not test Linux, so there is no Linux user confirmation in this report.
- **macOS:** Public universal [`v1.9.2`](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.2) is available, but inclusion of this exact empty-result handling has not been confirmed. Do not assume this fix is present on macOS based only on the version number.

If the problem still occurs after upgrading, include the OS, exact LazyTyper version, ASR provider/model, and whether the empty take ended with a timeout or an explicit error. Do not include API keys.

## Related

- [What does Esc do during recording?](What-Does-Esc-Do-During-Recording) — `Esc` cancels an active recording; it does not fix a completed silent take waiting on ASR.
- [OpenAI-compatible ASR, HTTP API, CLI and MCP](External-Recording-Control-with-CLI-and-MCP)

## Source

- [LazyTyper-releases issue #231](https://github.com/oldcai/LazyTyper-releases/issues/231) — the reporter confirmed the Windows `v1.9.2` result and closed the issue.
