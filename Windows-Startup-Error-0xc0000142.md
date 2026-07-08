# Windows startup error 0xc0000142 / MSVCP140.dll

中文版本：<https://github.com/oldcai/LazyTyper-releases/wiki/Windows-Startup-Error-0xc0000142-ZH>

If LazyTyper fails immediately on Windows with:

> The application was unable to start correctly (0xc0000142)

and Windows Event Viewer shows `MSVCP140.dll` as the faulting module, the usual cause is an outdated or broken Microsoft Visual C++ runtime on the machine.

## What to try first

1. Open the official Microsoft page: <https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist>
2. Download and install the latest **Microsoft Visual C++ Redistributable x64**.
3. Start LazyTyper again.
4. If it still fails, reboot Windows once and try again.

## How to confirm this is likely the same issue

Open Windows Event Viewer → `Windows Logs` → `Application`, then find the LazyTyper crash record.

If it contains something like this, try reinstalling the VC++ runtime first:

```text
Faulting application name: LazyTyper.exe
Faulting module name: MSVCP140.dll
Exception code: 0xc0000005
```

## What to include if it still fails

If reinstalling the VC++ runtime does not fix it, please include:

- Windows version, for example Windows 10 LTSC 21H2
- LazyTyper installer filename / version
- full Event Viewer error details, especially `Faulting module name`
- whether it failed on first install or only after an upgrade

## Source

- User report and confirmation that reinstalling VC++ fixed startup: <https://github.com/oldcai/LazyTyper-releases/issues/194>
