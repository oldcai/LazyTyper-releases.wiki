# Middle-click starts recording instead of the normal middle-click action

中文版本：<https://github.com/oldcai/LazyTyper-releases/wiki/Disable-Middle-Mouse-Short-Press-Wake-ZH>

## Symptom

On Windows, the mouse middle button starts LazyTyper recording after the app is installed. The usual middle-click action (open a link in a new tab, autoscroll, and so on) no longer happens. The simple Shortcuts page does not show a middle-click binding, so it looks like there is nothing to turn off.

## Cause

LazyTyper seeds a built-in **MouseMiddle** shortcut. It uses short-press / long-press and starts recording with auto-enter. That binding is hidden while **Advanced mode** is off.

Advanced mode defaults to off. Its control is a switch, so the off position looks like “middle-click wake is already disabled.” It only means the extra bindings are hidden.

## Fix

1. Open **Settings → Shortcuts**.
2. Turn on **Advanced mode**. The switch looking off does not mean the mouse binding is disabled.
3. Find the **MouseMiddle** row and clear it, or change it to a key you do not use.
4. Middle-click a link or the page again and confirm the normal mouse action is back.

## Platform

Reported on Windows. The same Shortcuts → Advanced mode path is where the binding is edited on other platforms.

## Related

- [Windows Esc stays stuck after mouse-button recording](Windows-Esc-Stuck-After-Mouse-Button-Recording) — a different problem: Esc stays captured after a mouse-button recording, not “middle-click starts recording.”
- [What does Esc do during recording?](What-Does-Esc-Do-During-Recording) — Esc during an active recording cancels it.

## Source

- [LazyTyper-releases issue #252](https://github.com/oldcai/LazyTyper-releases/issues/252)
