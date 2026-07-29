# Remote desktop: recognition succeeds but text is not inserted

中文版本：<https://github.com/oldcai/LazyTyper-releases/wiki/Remote-Desktop-Recognition-Succeeds-But-Text-Is-Not-Inserted-ZH>

If LazyTyper recognizes speech and shows the text in History or the copy bubble, but nothing reaches the remote cursor through ToDesk or another remote-desktop tool, separate **recognition** from **text delivery** first.

## First things to check

1. Record the controller OS, remote OS, LazyTyper version, and which endpoint runs LazyTyper.
2. Try both **Clipboard paste** and **Simulated keyboard input**.
3. Try manual paste in the same remote target application.
4. Confirm whether the recognized text is visible in LazyTyper History or the copy bubble.

These checks distinguish an ASR failure from remote focus, clipboard forwarding, simulated-keyboard transport, or target-application delivery problems.

## Known resolved case

One public report used Windows 11 on both endpoints, with LazyTyper 1.8.x running on the controlled endpoint. Recognition succeeded, but:

- Clipboard paste and simulated-keyboard input both failed.
- Every tested remote target application was affected.
- Manual paste also failed.
- The recognized text was still visible in LazyTyper History or the copy bubble.

The reporter confirmed that upgrading from 1.8.x to a preview build restored insertion. For a current public Windows preview, see [LazyTyper v1.9.0-nightly.4 (Windows)](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.0-nightly.4-windows).

This proves the upgrade resolved that specific Win11-to-Win11 ToDesk case; it does **not** prove that every remote-desktop insertion failure has the same cause.

## If it still happens on the latest version

Open or reply to an issue with:

- both endpoint operating systems;
- exact LazyTyper version and which endpoint runs it;
- output mode and whether switching modes changes anything;
- target application and manual-paste result;
- whether History/copy bubble contains the recognized text.

Related text-delivery troubleshooting: [WeChat input issues](https://github.com/oldcai/LazyTyper-releases/wiki/WeChat-Input-Issues).

## Sources

- [LazyTyper-releases #206 — ToDesk remote connection recognizes text but cannot insert it](https://github.com/oldcai/LazyTyper-releases/issues/206)
