# Where is the minimum length threshold for AI polishing?

中文版本：<https://github.com/oldcai/LazyTyper-releases/wiki/Where-Is-The-Minimum-Length-Threshold-For-AI-Polishing-ZH>

## Q
Has the setting for “only trigger AI polishing after a minimum number of characters/words” been removed?

## A
No.

It is now configured in the **global style settings**.

Look for:
- **Minimum chars/words**
- In the current Chinese UI, this appears as **最少字/词数**

## Behavior
- If the recognized text is shorter than this value, **AI polishing will not run**
- For Chinese, it is counted by **character count**
- Setting it to **0** means **no limit**
