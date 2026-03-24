# Why does AI polishing keep adding line breaks?

中文版本：<https://github.com/oldcai/LazyTyper-releases/wiki/Why-Does-AI-Polishing-Add-Line-Breaks-ZH>

If AI polishing keeps splitting your text into multiple paragraphs or inserting line breaks, that is usually **not a bug**. It is a feature called **Smart Line Breaks**.

## Where is this setting?

You can find it under:

- **Styles**
- usually named **Smart Line Breaks**

When enabled, LazyTyper will automatically split text at places it considers appropriate, so the result reads more like cleaned-up written text instead of one long spoken block.

## What if I do not want automatic line breaks?

Go to **Styles** and turn **Smart Line Breaks** off.

## Why does this exist?

Some users want polished text to be:

- easier to read
- more suitable for chat messages, notes, or documents
- automatically split when a long sentence ends or the topic shifts

So LazyTyper exposes this as a configurable feature.

But if your use case is closer to:

- continuous dictation
- no automatic paragraph splitting
- preserving the original spoken flow as much as possible

then you probably want it disabled.

## Notes

- This is a **feature**, not a recognition failure by itself.
- If text keeps getting split unexpectedly, the first thing to check is whether **Smart Line Breaks** is enabled in your current **Styles** configuration.
- If you already turned it off and the text is still being forcefully split, please open an issue and include:
  - operating system
  - app version
  - current style
  - a sample of raw transcription vs final polished output
