# Why does Windows security / antivirus flag LazyTyper?

中文版本：<https://github.com/oldcai/LazyTyper-releases/wiki/Why-Does-Windows-Security-Flag-LazyTyper-ZH>

Some Windows security products may occasionally flag LazyTyper installers or binaries as malware.
In the current reports, this looks like a **false positive / reputation problem**, not a confirmed malicious bundle.

## What to do first

1. Make sure the file came from the official LazyTyper release page.
2. Check **which security product** flagged it and the **exact detection name**.
3. Check whether it blocked:
   - the installer you downloaded manually
   - the file downloaded by in-app updater
   - or the installed `LazyTyper.exe`
4. If you trust the official download source, add it to the allowlist / restore it temporarily.

## Why this can happen

This kind of warning is often caused by:
- new Windows binaries with low reputation
- unsigned / newly signed installers
- updater / packaging behavior that heuristic scanners dislike
- different AV vendors using aggressive machine-learning detection

## What information is helpful if you still want to report it

Please include:
- app version
- security product name (for example Windows Defender, CrowdStrike, 火绒)
- exact detection name
- whether it was the installer, updater download, or installed exe
- screenshot or full file path if possible

## Notes

- This issue is being tracked for release/process hardening in the main repo.
- Repeated reports from different vendors are useful, but the **exact product + detection label** matters more than a generic “it says virus”.
- If you downloaded from an unofficial mirror, do not trust that file.
