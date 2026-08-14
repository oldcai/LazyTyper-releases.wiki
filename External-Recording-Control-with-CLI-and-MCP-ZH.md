# 使用 CLI 和 MCP 外部控制录音

English version: <https://github.com/oldcai/LazyTyper-releases/wiki/External-Recording-Control-with-CLI-and-MCP>

## 已支持的能力

从 `v1.9.2-nightly.2` 开始，安装后的 `lazytyper-mcp` companion 同时通过 CLI 与 MCP 提供明确的录音动作：

- `start` / `recording_start`
- `stop` / `recording_stop`
- `cancel` / `recording_cancel`
- `status` / `recording_status`

请在 **设置 → 系统 → MCP Server** 中安装或更新 companion，启用录音控制，并保持 LazyTyper 桌面应用运行。

## CLI 示例

```bash
lazytyper-mcp record status --json
lazytyper-mcp record start --json
lazytyper-mcp record stop --session <session-id> --json
lazytyper-mcp record cancel --session <session-id> --json
```

自动化时应先调用 `status`，保存返回的应用实例和录音 session ID；只有重试同一个超时操作时才复用同一个 request ID。`start / stop / cancel` 具有幂等与 session guard，旧录音的延迟重试不会误停后来的新录音。

如果物理硬件能分别发出按下/松开事件，可以把按下映射到 `start`，松开映射到带 session guard 的 `stop`，不需要 LazyTyper 直接依赖硬件私有 SDK。

## 安全边界

录音控制只接受 loopback，并要求进程级本地 capability 和设置页中的显式授权；它不会通过局域网听写 API 暴露麦克风控制。

## 相关页面

- [录音过程中按 Esc 会发生什么？](What-Does-Esc-Do-During-Recording-ZH)

## 来源

- [LazyTyper-releases issue #198](https://github.com/oldcai/LazyTyper-releases/issues/198)
- [LazyTyper-releases issue #210](https://github.com/oldcai/LazyTyper-releases/issues/210)
