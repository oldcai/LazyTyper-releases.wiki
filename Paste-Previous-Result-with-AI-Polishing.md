# Paste the previous result with AI polishing

中文版本：<https://github.com/oldcai/LazyTyper-releases/wiki/Paste-Previous-Result-with-AI-Polishing-ZH>

## Workflow

A useful low-latency workflow is:

1. Dictate with a shortcut that skips AI polishing.
2. If the raw result needs improvement, use a second shortcut configured as **Paste previous result + After polishing**.
3. LazyTyper polishes the stored raw transcript on demand, then outputs the polished text.

Older builds could paste the raw previous result even when the second shortcut requested polished output. This behavior is fixed in `v1.9.2-nightly.2` and later.

## Related

- [AI polishing is too slow](AI-Polishing-Is-Too-Slow)
- [Where is the minimum length threshold for AI polishing?](Where-Is-The-Minimum-Length-Threshold-For-AI-Polishing)

## Source

- [LazyTyper-releases issue #197](https://github.com/oldcai/LazyTyper-releases/issues/197)
