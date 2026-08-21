# Group vocabulary and text replacements into termbases

中文版本：<https://github.com/oldcai/LazyTyper-releases/wiki/Group-Vocabulary-and-Text-Replacements-ZH>

## What is available

Starting with `v1.9.2-nightly.3`, LazyTyper can organize both **Vocabulary / error-prone words** and **Text Replacements** into reusable groups:

- create and rename groups;
- keep vocabulary and replacement rules inside the selected group;
- enable or disable a whole group;
- enable more than one group when a workflow needs several termbases;
- migrate existing flat vocabulary and text-replacement entries into a default group.

Only enabled groups participate in recognition hints and text processing.

## How to use it

1. Open LazyTyper settings and go to the vocabulary / text-replacement section.
2. Use the group selector above the two tabs to create or select a group.
3. Enable the groups needed for the current scenario.
4. Add vocabulary or replacement rules to the selected group.

## Current limitation

Automatic per-application group activation is **not included yet**. Groups are switched manually in the current version.

## Public builds

- [macOS `v1.9.2-nightly.3`](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.2-nightly.3)
- [Windows `v1.9.2-nightly.3-windows`](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.2-nightly.3-windows)
- [Linux `v1.9.2-nightly.3-linux`](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.2-nightly.3-linux)

## Related

- [Cloud ASR vocabulary and context hints](https://github.com/oldcai/LazyTyper-releases/wiki/Cloud-ASR-Vocabulary-and-Context-Hints)
- [Chinese version / 中文版本](https://github.com/oldcai/LazyTyper-releases/wiki/Group-Vocabulary-and-Text-Replacements-ZH)

## Sources

- [Feature request: grouped vocabulary/text-replacement termbases](https://github.com/oldcai/LazyTyper-releases/issues/162)
