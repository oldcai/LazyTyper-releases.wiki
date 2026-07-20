# Why does the first recognition look wrong, but re-recognition fixes it?

[中文](AI-Polishing-Can-Change-Recognition-Results-ZH)

## Short answer

This usually does not mean the same ASR model randomly became more accurate. The first recognition and the “re-recognize / correction” action may not run through exactly the same post-processing path.

The first result may still pass through **AI polishing / style processing / text replacement**. Re-recognition is closer to using the raw recognition result, or it may skip part of the style-processing path. That is why the first result can contain simplified/traditional Chinese mix-ups or wording changes, while re-recognition looks correct.

## What to try first

1. Turn off **AI polishing / style processing** and try the same dictation again.
2. If the first-pass result becomes much better, the style/polishing path is likely affecting the output.
3. If it still reproduces with polishing disabled, please add one concrete before/after example: first output, re-recognized output, and the ASR model/provider used.

## Related

If the polished result **answers a question in the transcript** instead of cleaning the text, see: [AI polishing answers the transcript instead of cleaning it](AI-Polishing-Answers-the-Transcript)

If your main issue is that polishing adds too many line breaks, see: [Why does AI polishing add line breaks?](Why-Does-AI-Polishing-Add-Line-Breaks)
