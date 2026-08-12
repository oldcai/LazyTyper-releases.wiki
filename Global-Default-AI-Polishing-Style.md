# Use one default AI polishing Style everywhere

LazyTyper can use a built-in **Default** Style as the universal fallback when no app/window-specific Style matches.

中文版本：[在所有场景使用默认 AI 润色风格](https://github.com/oldcai/LazyTyper-releases/wiki/Global-Default-AI-Polishing-Style-ZH)

## How it works

- Open **Styles** and configure the Style marked **Default**.
- A Style with a specific trigger still takes priority when it matches.
- When nothing else matches, the Default Style supplies the fallback AI-polishing behavior.
- A shortcut can also be assigned to one specific Style instead of **Auto** when you need deterministic routing.

## Version note

This behavior is available in public macOS and Windows `v1.9.2-nightly.1` builds or newer:

- [macOS v1.9.2-nightly.1](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.2-nightly.1)
- [Windows v1.9.2-nightly.1](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.2-nightly.1-windows)

Linux needs its own matching public build before this page should be used as Linux release evidence.

## Related

- [Use custom AI model names](https://github.com/oldcai/LazyTyper-releases/wiki/Use-Custom-AI-Model-Names)
- [Can each Style use a different model?](https://github.com/oldcai/LazyTyper-releases/wiki/Per-Style-Model-Config)
- Source: [LazyTyper-releases#64](https://github.com/oldcai/LazyTyper-releases/issues/64)
