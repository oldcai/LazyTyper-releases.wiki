# Privacy opt-out still sends analytics requests

中文版本：<https://github.com/oldcai/LazyTyper-releases/wiki/Privacy-Opt-Out-Still-Sends-Analytics-Requests-ZH>

## Symptom

On older builds, users reported that LazyTyper still attempted requests to `www.google-analytics.com` during local-model dictation even after disabling **Usage Analytics** and **Crash Artifacts**.

Reports covered:

- Windows 11 with `v1.8.9-nightly.6 (Windows)`
- macOS with `v1.8.9-nightly.7`

## Fix / what to try

The maintainer marked this as handled and asked users to upgrade to stable `v1.8.9`:

- [LazyTyper v1.8.9 for macOS](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.8.9)
- [LazyTyper v1.8.9 for Windows](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.8.9-windows)

After upgrading:

1. Disable **Usage Analytics** and **Crash Artifacts** under **Privacy & Analytics**.
2. Restart LazyTyper.
3. Test local-model dictation again with your network monitor or firewall.

## What the earlier evidence did and did not prove

Firewall/network-monitor evidence showed attempted connections to `www.google-analytics.com`, including a reported `POST /mp/collect` request. It did **not** by itself prove what payload data was sent or whether a blocked request uploaded anything successfully.

## If it still happens on v1.8.9 or newer

Reply on the source issue with:

- OS and exact LazyTyper version
- privacy toggle states
- destination hostname and request path
- a redacted firewall/proxy screenshot or log
- whether the request was blocked and whether any bytes were transferred

Do not post unredacted API secrets, tokens, or other credentials.

## Source

- User reports, cross-platform evidence, and maintainer resolution: <https://github.com/oldcai/LazyTyper-releases/issues/175>
