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

## If it still fails

Reply to the GitHub issue with:

- the exact error text;
- the selected provider/model and whether the screen asks for APP ID or API Key;
- OS and exact LazyTyper version.

Do not post unredacted keys or tokens.

## Source

- [LazyTyper-releases issue #57](https://github.com/oldcai/LazyTyper-releases/issues/57)
