# Linux terminal: recognition succeeds but text is not inserted

中文版本：<https://github.com/oldcai/LazyTyper-releases/wiki/Linux-Terminal-Text-Insertion-ZH>

If LazyTyper recognizes speech and shows the result in History or the copy bubble, but nothing appears in a Linux terminal, separate **recognition** from **text delivery** first.

## Fastest checks

1. Paste ordinary text manually into the same terminal. If manual paste also fails, fix the terminal or remote-session clipboard path first.
2. Check the terminal's paste shortcut. Many Linux terminals, including the Ubuntu terminal path reported below, use **`Ctrl+Shift+V`**, not `Ctrl+V`.
3. Check LazyTyper's output mode (clipboard vs simulated keyboard) and whether the problem is limited to terminals.
4. If the log says `[LinuxTerminal] xdotool not available`, install the missing Linux input dependency. On Debian/Ubuntu, the usual packages are:

   ```bash
   sudo apt install xdotool xclip
   ```

   Do not treat this command as a universal fix: a shortcut mismatch and a missing dependency are separate failure modes.

## Confirmed Ubuntu example

A public Ubuntu 26.04 report initially described the symptom as “the terminal cannot input”. The user confirmed that changing the paste shortcut fixed it; Ubuntu's terminal paste shortcut was **`Ctrl+Shift+V`**. This is a terminal-delivery/configuration workaround, not evidence that speech recognition failed.

## What the result means

- **History/copy bubble contains the text, but the terminal is empty:** recognition succeeded; investigate terminal focus, clipboard forwarding, paste shortcut, or simulated-keyboard delivery.
- **Manual paste works, but LazyTyper does not:** compare the configured output mode and the shortcut used by the terminal.
- **No text appears in History/copy bubble either:** this is an ASR/model or recording problem, not just terminal insertion.

If the problem remains, include the LazyTyper version and package type, terminal name, `echo $XDG_SESSION_TYPE`, output mode, whether manual paste works, and the relevant log lines.

## Related

- [LazyTyper X11 Debian/KDE FAQ](https://github.com/oldcai/LazyTyper-releases/wiki/LazyTyper-X11-Debian-13.2-KDE-FAQ)
- [Remote desktop recognizes speech but does not insert text](https://github.com/oldcai/LazyTyper-releases/wiki/Remote-Desktop-Recognition-Succeeds-But-Text-Is-Not-Inserted)
- [Text behaves strangely in WeChat / why newer versions use clipboard mode](https://github.com/oldcai/LazyTyper-releases/wiki/WeChat-Input-Issues)

## Source

- [LazyTyper-releases #217](https://github.com/oldcai/LazyTyper-releases/issues/217)
