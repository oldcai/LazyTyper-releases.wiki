# Remove Punctuation by Replacing with Spaces

中文：[用空格替换 / 去掉标点符号](https://github.com/oldcai/LazyTyper-releases/wiki/Remove-Punctuation-ZH)

Sometimes you want the output to contain no punctuation marks (commas, periods, etc.).  The built‑in **Smart Punctuation** toggle only *enables* or *disables* automatic punctuation; it does not offer a way to strip punctuation out completely.  You can accomplish this with the **Text Replacement** feature in the Styles panel.

## How to set it up

1. Open the **Styles** panel and choose the style you want to modify.
2. Click the **Text Replacement** button (or go to Settings → Text Replacement).
3. Add a replacement rule:
   - **Find**: `[,.!?]` (a character class that matches common punctuation)
   - **Replace with**: a single space (` `)
4. Save the rule and apply the style.

Now any punctuation produced by the transcription will be substituted with spaces, giving you a punctuation‑free output.

## Tips

* Use the `g` modifier in the regex if you want to replace **all** occurrences in a line.
* Combine multiple characters in the find pattern (`[,.!?;:]`) to cover more symbols.
* Remember that this will also affect punctuation in text that is manually typed or pasted into the editor.

If you later decide you need punctuation again, simply delete the replacement rule.
