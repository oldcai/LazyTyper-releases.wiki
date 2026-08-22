# OpenAI-compatible ASR, HTTP API, CLI and MCP

中文版本：<https://github.com/oldcai/LazyTyper-releases/wiki/External-Recording-Control-with-CLI-and-MCP-ZH>

LazyTyper supports three different integration directions. Do not confuse them.

## 1. Let LazyTyper call your self-hosted ASR service

Choose the **OpenAI-compatible channel** in LazyTyper's speech-recognition provider settings and configure:

- **API Endpoint**: the complete transcription URL, for example `http://192.168.0.183:52718/v1/audio/transcriptions`
- **Model**: the model ID accepted by that server
- **API key**: only when the server requires one

LazyTyper acts as the client and sends recorded audio to that endpoint.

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
