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
2. The reporter was asked to retest on public Windows `v1.9.2-nightly.5`; after several cycles, they said it did not recur, but did not restate the exact tested build.
3. Treat that as a useful validation signal for the source report, not a guarantee for older builds or every Windows lifecycle path.
4. If it recurs, record the exact LazyTyper version, Windows version/build, process count, lifecycle trigger, and a screenshot before restarting.

A newer public Windows [`v1.9.2-nightly.6` build](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.2-nightly.6-windows) is available. Issue #226 does not explicitly confirm a retest on `.6`, so do not attribute a separate `.6` validation to that report.

## Platform

- Platform: Windows x64
- Lifecycle: sleep → wake
- Related environment: Windows 11 25H2, OS build `26200.8875`
- Retest requested at the time: [`v1.9.2-nightly.5-windows`](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.2-nightly.5-windows); the user did not restate the exact tested build.
- Newer public build: [`v1.9.2-nightly.6-windows`](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.2-nightly.6-windows); not explicitly confirmed in issue #226.

## Related source reports

- [LazyTyper-releases#226](https://github.com/oldcai/LazyTyper-releases/issues/226) — duplicate icons after sleep/wake; the reporter later said several retests did not reproduce it.
- [LazyTyper-releases#189](https://github.com/oldcai/LazyTyper-releases/issues/189) — recurring Windows duplicate-tray-icon family with a different or unknown trigger.

## Source / status

The reusable lesson is: **after resume, distinguish stale tray state from multiple processes, upgrade before retesting, and capture the process count if the icon returns.**
