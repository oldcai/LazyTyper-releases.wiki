# External recording control with CLI and MCP

中文版本：<https://github.com/oldcai/LazyTyper-releases/wiki/External-Recording-Control-with-CLI-and-MCP-ZH>

## What is available

Starting with `v1.9.2-nightly.2`, the installed `lazytyper-mcp` companion exposes explicit recording actions through both CLI and MCP:

- `start` / `recording_start`
- `stop` / `recording_stop`
- `cancel` / `recording_cancel`
- `status` / `recording_status`

Install or update the companion from **Settings → System → MCP Server**, enable recording controls, and keep the LazyTyper desktop app running.

## CLI examples

```bash
lazytyper-mcp record status --json
lazytyper-mcp record start --json
lazytyper-mcp record stop --session <session-id> --json
lazytyper-mcp record cancel --session <session-id> --json
```

For automation, call `status` first, retain the returned app instance and recording session IDs, and reuse the same request ID only when retrying the same timed-out operation. Start/stop/cancel are idempotent and session-guarded, so a delayed retry for an older recording cannot stop a newer one.

Physical hardware that emits separate press/release events can map press to `start` and release to guarded `stop` without requiring a direct hardware dependency inside LazyTyper.

## Security

Recording controls are loopback-only and require a process-scoped local capability plus the explicit Settings grant. They do not expose microphone control over the LAN transcription API.

## Related

- [What does Esc do during recording?](What-Does-Esc-Do-During-Recording)

## Sources

- [LazyTyper-releases issue #198](https://github.com/oldcai/LazyTyper-releases/issues/198)
- [LazyTyper-releases issue #210](https://github.com/oldcai/LazyTyper-releases/issues/210)
