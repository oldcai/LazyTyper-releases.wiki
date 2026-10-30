# Why does Windows security / antivirus flag LazyTyper?

中文版本：<https://github.com/oldcai/LazyTyper-releases/wiki/Why-Does-Windows-Security-Flag-LazyTyper-ZH>

Some Windows security products may occasionally flag LazyTyper installers or binaries. Some reports may be **false positives / reputation problems**, but do not assume that every alert is benign: evaluate the exact detection name and affected item. One Windows Defender report below contains a high-severity tampering detection whose cause and resolution have not been confirmed.

## What to do first

1. Make sure the file came from the official LazyTyper release page.
2. Check **which security product** flagged it and the **exact detection name**.
3. Check whether it blocked:
   - the installer you downloaded manually
   - the file downloaded by in-app updater
   - or the installed `LazyTyper.exe`
4. Do not restore a quarantined item or add an exclusion solely because the file came from the official release page. For high-severity or protection-tampering detections, keep Defender enabled and ask the security vendor to confirm the result.

## High-severity Defender tampering alert reported on Windows 11

In [public issue #137](https://github.com/oldcai/LazyTyper-releases/issues/137), a Windows Security Protection History screenshot shows `VirTool:Win32/DefenderTamperingRestore`, severity **Severe**, status **Quarantined**, dated 2026-04-11. The affected item shown is the registry value `HKLM\Software\Policies\Microsoft\Windows Defender\Real-time Protection\DisableOAVProtection`. The report concerns `v1.8.8-nightly.4`; another screenshot shows a startup error saying `sherpa-onnx-c-api.dll` is missing.

The reporter later closed the issue, but the public thread does not document a confirmed cause, false-positive determination, or fix. The screenshot is a useful security signal; it does **not** prove that LazyTyper changed the registry value, nor that the alert was a false positive. Do not restore the quarantined item or disable protection based on this FAQ. Preserve Defender history and seek vendor confirmation. This historical report does not establish the status of current releases.

## CrowdStrike Falcon EDR report (unresolved)

In [public issue #23](https://github.com/oldcai/LazyTyper-releases/issues/23), a CrowdStrike screenshot shows the installed `LazyTyper.exe` under `\Device\HarddiskVolume3\Program Files\LazyTyper\LazyTyper.exe` being blocked. The screenshot displays executable SHA-256 `3f239baee509463196f65eadde55879e4c1a9cfbbe3ba91cdf70d18df816a7e2`.

The report lists `Parent Process Mismatch` / possible parent PID spoofing, `Directory Traversal`, `Timestomping`, and `Remote Injection Target` / process injection. The exact LazyTyper version and release provenance are not stated. These detections are a security-product signal, but they do not by themselves establish either malicious behavior or a false positive. Keep security protection enabled and do not restore or exclude a blocked file based only on this FAQ.

Related reports: [Huorong #3](https://github.com/oldcai/LazyTyper-releases/issues/3).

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
