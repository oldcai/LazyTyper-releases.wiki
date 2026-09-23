# Windows shows duplicate tray icons after sleep and wake

[中文说明](https://github.com/oldcai/LazyTyper-releases/wiki/Windows-Duplicate-Tray-Icons-After-Sleep-ZH)

## Symptom

After Windows **sleep → wake**, two LazyTyper icons can appear in the taskbar or notification-area overflow. One icon responds to clicks or right-clicks; the other is inert. Exiting the responsive LazyTyper instance removes both icons. Normal startup and ordinary use may remain unaffected.

This is a **tray-icon symptom**, not proof that two LazyTyper processes are running. Check the process count before assuming that the application was launched twice.

## Cause

The confirmed source case used Windows 11 25H2 (OS build `26200.8875`), LazyTyper `v1.9.1`, and one LazyTyper process before and after resume. That points to stale tray state or tray recreation during the sleep/resume lifecycle rather than a second process.

The related [Windows duplicate-tray-icon issue family](https://github.com/oldcai/LazyTyper-releases/issues/189) has also appeared outside sleep/wake, so the trigger is not necessarily identical in every report.

## Workaround / fix check

1. If the duplicate appears, exit the responsive LazyTyper instance; the stale icon should disappear with it.
2. Upgrade to the current public [Windows `v1.9.2-nightly.5` build](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.2-nightly.5-windows), then test another sleep → wake cycle.
3. If the symptom does not recur after several cycles, treat that as a useful validation signal for the tested build. It is not a guarantee for older builds or every Windows lifecycle path.
4. If it recurs, record the exact LazyTyper version, Windows version/build, process count, lifecycle trigger, and a screenshot before restarting.

The public Windows release includes the x64 installer, signature, and symbols. The current source report's user said the symptom did not recur after several attempts, but did not restate the exact build in that final confirmation.

## Platform

- Platform: Windows x64
- Lifecycle: sleep → wake
- Related environment: Windows 11 25H2, OS build `26200.8875`
- Public test build: [`v1.9.2-nightly.5-windows`](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.2-nightly.5-windows)

## Related source reports

- [LazyTyper-releases#226](https://github.com/oldcai/LazyTyper-releases/issues/226) — duplicate icons after sleep/wake; the reporter later said several retests did not reproduce it.
- [LazyTyper-releases#189](https://github.com/oldcai/LazyTyper-releases/issues/189) — recurring Windows duplicate-tray-icon family with a different or unknown trigger.

## Source / status

The reusable lesson is: **after resume, distinguish stale tray state from multiple processes, upgrade before retesting, and capture the process count if the icon returns.**
