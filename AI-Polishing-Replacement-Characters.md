# AI polishing output contains � / ��� replacement characters

中文版本：<https://github.com/oldcai/LazyTyper-releases/wiki/AI-Polishing-Replacement-Characters-ZH>

## Symptom

On `v1.8.9-nightly.8`, some users saw `�` or `���` inserted into otherwise normal Chinese text when using AI polishing.

One confirmed combination was:

- Windows
- ASR: Volcano Engine / Doubao Streaming Speech Recognition 2.0
- AI polishing model: `deepseek-v4-flash`
- Style: `Default`

In the strongest screenshot evidence, the **Original** transcript was clean while the **Polished / Comparison** result contained `���`. This points to the polishing or post-processing path rather than the raw ASR result.

## Fix / what to try

The maintainer marked this issue as handled and asked users to upgrade to stable `v1.8.9`.

For the confirmed Windows case, install:

- [LazyTyper v1.8.9 for Windows](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.8.9-windows)

The public release notes are broad and do not independently name this exact `deepseek-v4-flash` replacement-character fix; the resolved status comes from the maintainer's source-thread update.

## If it still happens on v1.8.9 or newer

Please reply on the source issue with:

- OS and exact LazyTyper version
- ASR provider/model and polishing model
- screenshots of **Original**, **Polished**, and final inserted output
- a minimal text example showing where `�` appeared

As a temporary workaround, disable AI polishing or switch polishing models. If the Original text is clean but the Polished text is corrupted, include that distinction in the report.

## Related pages

- [Why does the first recognition look wrong, but re-recognition fixes it?](AI-Polishing-Can-Change-Recognition-Results)
- [AI polishing is too slow / How to disable thinking mode](AI-Polishing-Is-Too-Slow)

## Sources

- Original report and maintainer resolution: <https://github.com/oldcai/LazyTyper-releases/issues/188>
- Confirmed Windows duplicate with diagnostics: <https://github.com/oldcai/LazyTyper-releases/issues/196>
