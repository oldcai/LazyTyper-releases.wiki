# Use custom AI model names

LazyTyper's AI-polishing provider settings support custom model IDs instead of limiting you to the built-in dropdown.

中文版本：[使用自定义 AI 模型名](https://github.com/oldcai/LazyTyper-releases/wiki/Use-Custom-AI-Model-Names-ZH)

## When this applies

- Your OpenAI-compatible provider exposes a model that is not in LazyTyper's built-in list.
- A provider releases a new model ID before the LazyTyper preset list is updated.
- Different provider accounts need different custom model IDs.

## What to do

1. Open the AI-polishing provider configuration.
2. Select the intended provider or **OpenAI Compatible** configuration.
3. Add the exact custom model ID in the custom-model field and select it for use.
4. Test the provider before relying on it in a Style.

Custom AI-polishing model names are separate from online ASR model/provider configuration.

## Version note

Public macOS and Windows `v1.9.2-nightly.1` builds include this capability. Linux needs a matching public release before assuming coverage.

## Related

- [Use one default AI polishing Style everywhere](https://github.com/oldcai/LazyTyper-releases/wiki/Global-Default-AI-Polishing-Style)
- [Can each Style use a different model?](https://github.com/oldcai/LazyTyper-releases/wiki/Per-Style-Model-Config)
- Source: [LazyTyper-releases#64](https://github.com/oldcai/LazyTyper-releases/issues/64)
