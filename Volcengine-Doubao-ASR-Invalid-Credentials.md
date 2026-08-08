# Volcengine / Doubao ASR says API credentials are invalid

[中文说明](Volcengine-Doubao-ASR-Invalid-Credentials-ZH)

## Symptom

LazyTyper's **Volcengine (Doubao Speech)** ASR test reports an error similar to:

> Invalid VolcanoEngine API credentials

This can happen even when an application exists in the Volcengine console and credentials have already been entered.

## What to check

1. Open the [new Doubao Speech ASR experience/activation page](https://console.volcengine.com/speech/new/experience/asr?ResourceID=volc.seedasr.auc&projectName=default) and select the same Volcengine project used by LazyTyper.
2. Under **Speech Recognition**, activate the required resource, such as **Streaming File Recognition** or the matching Doubao recording/streaming ASR service.
3. Confirm the resource instance is shown as active/running before returning to LazyTyper.
4. Make sure the credential type matches the LazyTyper provider screen:
   - a screen asking for **APP ID + Access Token** expects the corresponding legacy-service credentials;
   - a screen asking for an **API Key** expects the new-console API-key method.
   Do not mix the two credential schemes.
5. Run **Test & Save** again.

Having access to a Doubao model or an old console application does not necessarily mean the required ASR resource is active for the current project.

## Do not mix the new and legacy credential paths

The current Doubao Speech console explicitly distinguishes two access paths: **the new API uses an API Key, while the legacy API uses an APP ID (and its corresponding Access Token)**. If the old APP ID / Access Token has expired or returns a permission error:

- do not paste the new API Key into legacy APP ID / Access Token fields;
- first check which credential type the current LazyTyper provider screen expects;
- if LazyTyper only offers legacy credential fields while your account has moved to the new API-key path, report the OS, exact LazyTyper version, provider/model, and redacted error. This may require support for the current API path rather than another legacy credential application.

See the [Doubao Streaming ASR WebSocket documentation](https://docs.volcengine.com/docs/6561/1354869?lang=zh).

## Current API Key / Agent Plan support

The public Windows release [`v1.9.0-nightly.5-windows`](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.0-nightly.5-windows) first added Volcengine's current **API Key** and **Agent Plan** authentication methods.

If you are on Windows 10/11 with LazyTyper `1.8.9` or older and your legacy APP ID / Access Token has expired:

1. Upgrade to the latest Windows release.
2. In the Volcengine provider settings, choose the current API Key / Agent Plan path that matches your account.
3. Do not reuse expired legacy APP ID / Access Token credentials or paste an API Key into legacy fields.

## Transcription works, but **Test & Select** still says `resourceId ... is not allowed`

Windows `v1.9.0-nightly.5` had a narrower failure mode: **Streaming Recognition 2.0 could transcribe successfully, while Test & Select still returned `resourceId volc.seedasr.auc is not allowed`, and a replacement API Key appeared not to save.**

That combination does not necessarily mean the service is inactive. The old test path incorrectly used the HTTP recording-file/batch permission check for a streaming model. A failed test then blocked saving, creating all three symptoms at once: working transcription, failed testing, and an apparently unsaved key.

The public Windows build [`v1.9.0-nightly.7-windows`](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.0-nightly.7-windows) includes the corrected setup path. After upgrading:

1. Select **Streaming Recognition 2.0**.
2. Run **Test & Select** again.
3. Try replacing and saving the redacted API Key.

If the same error remains, report the exact version and complete error text. Never post an unredacted key.

This shipped-status statement is limited to the verified Windows asset. For other platforms, check the matching platform's public release notes and installer assets before assuming coverage.

## If it still fails

Reply to the GitHub issue with:

- the exact error text;
- the selected provider/model and whether the screen asks for APP ID or API Key;
- OS and exact LazyTyper version.

Do not post unredacted keys or tokens.

## Source

- [LazyTyper-releases issue #57](https://github.com/oldcai/LazyTyper-releases/issues/57)
- [LazyTyper-releases issue #170](https://github.com/oldcai/LazyTyper-releases/issues/170) — original request for the current Volcengine API access path; the reporter uses Windows 11 and macOS. The source was closed after the maintainer confirmed API Key / Agent Plan support was implemented and tested, but the thread did not independently confirm successful macOS use.
- [LazyTyper-releases issue #203](https://github.com/oldcai/LazyTyper-releases/issues/203) — Windows 10 / LazyTyper 1.8.9; the expired legacy APP ID + Access Token returned a permission error, while the current console screenshot directs new API access to API Keys.
- [LazyTyper-releases issue #207](https://github.com/oldcai/LazyTyper-releases/issues/207) — Windows 10 / `v1.9.0-nightly.5`; streaming transcription worked, but Test & Select used the wrong batch-permission path and blocked saving, with `v1.9.0-nightly.7-windows` providing the upgrade-verification path.
