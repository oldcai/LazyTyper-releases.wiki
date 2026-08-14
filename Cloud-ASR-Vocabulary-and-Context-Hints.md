# Cloud ASR vocabulary and context hints

中文版本：<https://github.com/oldcai/LazyTyper-releases/wiki/Cloud-ASR-Vocabulary-and-Context-Hints-ZH>

## What changed

Starting with `v1.9.2-nightly.2`, LazyTyper can pass vocabulary and context hints to supported cloud ASR providers. The app applies provider-specific limits, deterministic ordering, case-insensitive deduplication, and filtering before sending hints.

This improves the chance that proper nouns and domain terms from your vocabulary are recognized correctly. It does not guarantee that every provider supports the same hint fields or that a provider will always obey them.

## If hints still seem ineffective

Include these facts in a new issue:

- OS and exact LazyTyper version;
- ASR provider and model;
- the vocabulary term and a minimal spoken example;
- raw recognition result and expected result.

## Related

- [Volcengine / Doubao ASR says API credentials are invalid](Volcengine-Doubao-ASR-Invalid-Credentials) — credentials and hint injection are separate stages.
- [AI polishing can change recognition results](AI-Polishing-Can-Change-Recognition-Results) — distinguish raw ASR output from later text processing.

## Source

- [LazyTyper-releases issue #43](https://github.com/oldcai/LazyTyper-releases/issues/43)
