# OpenAI-compatible ASR, HTTP API, CLI and MCP

中文版本：<https://github.com/oldcai/LazyTyper-releases/wiki/External-Recording-Control-with-CLI-and-MCP-ZH>

LazyTyper supports three different integration directions. Do not confuse them.

## 1. Let LazyTyper call your self-hosted ASR service

Choose the **OpenAI-compatible channel** in LazyTyper's speech-recognition provider settings and configure:

- **API Endpoint**: the complete transcription URL, for example `http://192.168.0.183:52718/v1/audio/transcriptions`
- **Model**: the model ID accepted by that server
- **API key**: only when the server requires one

LazyTyper acts as the client and sends recorded audio to that endpoint.

The **Model** field already accepts a custom ID. The default is `whisper-1`, but you can replace it with the ID required by your server. This is separate from [custom AI polishing model names](Use-Custom-AI-Model-Names). If the remote service uses Chat Completions (`/v1/chat/completions`) instead of `/v1/audio/transcriptions`, changing the model ID alone is not enough.

Source: [LazyTyper-releases#227](https://github.com/oldcai/LazyTyper-releases/issues/227)

### SiliconFlow documentation

The built-in **Configuration Guide** link previously opened a 404 page. The public Windows `v1.9.2` build now opens the corrected official guide, and the reporter confirmed that it works. For current request details, use [SiliconFlow's audio-transcription API documentation](https://docs.siliconflow.cn/docs/api/audio-transcriptions-post); follow the provider's current endpoint and model requirements.

Source: [LazyTyper-releases#230](https://github.com/oldcai/LazyTyper-releases/issues/230)

## StepFun audio transcription

StepFun's documented synchronous audio-transcription endpoint is `POST https://api.stepfun.com/v1/audio/transcriptions`; its current recommended model is `stepaudio-2.5-asr` (the docs also list the legacy `step-asr` ID). Try it through LazyTyper's **OpenAI-compatible channel** with:

- **API Endpoint**: `https://api.stepfun.com/v1/audio/transcriptions`
- **Model**: `stepaudio-2.5-asr`
- **API key**: your StepFun platform key

This is a configuration path, not a claim that every LazyTyper build/provider combination has been tested. If the request fails, report the LazyTyper version and sanitized error text; never post the API key. StepFun's `/v1/audio/asr` and `/v1/audio/asr/sse` are separate APIs and should not be substituted for this multipart transcription endpoint without matching request support.

Source: [LazyTyper-releases#235](https://github.com/oldcai/LazyTyper-releases/issues/235); [StepFun audio transcription docs](https://platform.stepfun.com/docs/zh/api-reference/audio/transcriptions).

## 2. Let other applications call LazyTyper over HTTP

LazyTyper also exposes its configured transcription pipeline through an OpenAI-compatible HTTP API. In **Settings → System → MCP Server**, install/update the companion and use the displayed base URL.

Supported routes include:

- `GET /v1/models`
- `POST /v1/audio/transcriptions`

The API binds to loopback by default. Enable **LAN access** explicitly only when another device on the same network must call it.

[Issue #218](https://github.com/oldcai/LazyTyper-releases/issues/218) ultimately confirmed this direction: another application should call LazyTyper, rather than LazyTyper calling a separate ASR server.

### Windows version note

The screenshot in issue #218 shows Windows stable `v1.9.1`. Its MCP page has companion installation and Claude/Codex setup, but no **OpenAI API** tab, HTTP Server port, or base URL. That absence does not prove a port-binding failure.

The controls are present in the public [Windows `v1.9.2-nightly.3`](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.2-nightly.3-windows) and later builds. After upgrading, open **Settings → MCP Server** and install/update the companion. The page should show:

- `HTTP Server: port …`
- the **OpenAI API** tab
- a base URL
- the **LAN access** toggle

If the upgraded build says `HTTP Server: not running`, inspect **Logs & Diagnostics** for a bind error. Running the older `v1.9.1` as administrator will not add controls that are not present in that version.

### Windows: no available port in `52718-52727`

The companion can install successfully while recording controls and the OpenAI API listener still fail to start. The exact error may be:

```text
MCP installed but recording controls could not be enabled: No available port found on 127.0.0.1 in range 52718-52727; listener convergence failed: No available port found on 127.0.0.1 in range 52718-52727
```

This means every port in LazyTyper's current candidate range is unavailable. On Windows, a port can be blocked by an **excluded port range** maintained by WinNAT, Hyper-V, WSL, Docker, VPN/networking software, or system dynamic-port policy even when no ordinary listening process appears.

Use this read-only PowerShell check:

```powershell
netsh interface ipv4 show excludedportrange protocol=tcp
```

If an excluded range covers all of `52718-52727`, that explains the failure. A user in [issue #218](https://github.com/oldcai/LazyTyper-releases/issues/218#issuecomment-5379927408) restored service by stopping WinNAT and moving the machine-wide dynamic TCP range, but that is an **advanced, system-wide workaround**, not a general installation step. It can affect WSL, Hyper-V, Docker, VPNs, and other networking components. Do not copy commands that stop WinNAT or rewrite the dynamic range unless you understand and can reverse their effect.

Prefer closing the application that owns a normal port, correcting the specific conflicting networking policy, or upgrading to a LazyTyper build with wider persistent port selection when available. After the conflict is resolved, restart LazyTyper and install/update the MCP companion again.

## 3. Let AI assistants use LazyTyper through MCP or CLI

The installed `lazytyper-mcp` companion provides:

- `transcribe`: transcribe an audio file path or base64-encoded audio through LazyTyper's configured STT provider
- `recording_status`
- `recording_start`
- `recording_stop`
- `recording_cancel`

CLI recording commands are also available:

```bash
lazytyper-mcp record status --json
lazytyper-mcp record start --json
lazytyper-mcp record stop --session <session-id> --json
lazytyper-mcp record cancel --session <session-id> --json
```

Keep the LazyTyper desktop app running while using the HTTP API, CLI, or MCP companion.

## Security boundaries

- The transcription API is loopback-only by default; LAN exposure requires explicit opt-in.
- Recording controls remain loopback-only and require an explicit Settings grant plus a process-scoped local capability.
- Enabling LAN transcription access does not expose microphone recording controls to the LAN.

## Related

- [What does Esc do during recording?](What-Does-Esc-Do-During-Recording)

## Sources

- [LazyTyper-releases issue #218](https://github.com/oldcai/LazyTyper-releases/issues/218)
- [LazyTyper-releases issue #198](https://github.com/oldcai/LazyTyper-releases/issues/198)
- [LazyTyper-releases issue #210](https://github.com/oldcai/LazyTyper-releases/issues/210)
- [LazyTyper-releases issue #235](https://github.com/oldcai/LazyTyper-releases/issues/235)
- [StepFun audio transcription docs](https://platform.stepfun.com/docs/zh/api-reference/audio/transcriptions)
