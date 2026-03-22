# Text behaves strangely in WeChat / Why newer versions use clipboard mode

中文版本：<https://github.com/oldcai/LazyTyper-releases/wiki/WeChat-Input-Issues-ZH>

If LazyTyper behaves strangely in the **WeChat input box**, for example:

- duplicated punctuation
- missing characters
- the final inserted text does not match the transcription result

then the usual cause is **WeChat's input box handling for simulated keyboard input**, not the speech recognition result itself.

## Current handling

In newer versions, LazyTyper will **switch to clipboard mode automatically** when typing into WeChat, in order to **work around** those issues.

So the practical situation is:

- the issue is not fully “fixed” inside WeChat itself
- LazyTyper avoids it by inserting text through **clipboard paste** instead of direct simulated typing

## What to do

- **Update to a newer version**
- Prefer the version that already uses **clipboard mode** in WeChat
- If you are still on an older version using direct simulated typing, this is a known limitation in WeChat

## Notes

- This issue mainly shows up in the **WeChat desktop input box**
- Just because other apps work fine does not mean WeChat will behave the same way
- The current conclusion is: **the workaround is effective, but the underlying behavior is not fully controllable from LazyTyper's side**

If you can still reproduce the issue in a **newer version** with clipboard mode already being used in WeChat, please open an issue and include:

- operating system
- LazyTyper version
- WeChat version
- exact reproduction steps
- a sample of the final inserted text vs the transcription result
