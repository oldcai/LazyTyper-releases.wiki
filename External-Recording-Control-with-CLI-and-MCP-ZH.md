# OpenAI 兼容 ASR、对外 HTTP API、CLI 与 MCP

English version: <https://github.com/oldcai/LazyTyper-releases/wiki/External-Recording-Control-with-CLI-and-MCP>

LazyTyper 支持三个不同方向的集成，不要把它们混在一起。

## 1. 让 LazyTyper 调用你自建的 ASR 服务

在 LazyTyper 的语音识别服务商中选择 **OpenAI 兼容渠道**，然后填写：

- **API Endpoint**：完整的转写地址，例如 `http://192.168.0.183:52718/v1/audio/transcriptions`
- **模型**：自建服务接受的模型 ID
- **API 密钥**：只有自建服务要求鉴权时才需要填写

此时 LazyTyper 是客户端，会把录音发送到这个 endpoint。这个就是 [issue #218](https://github.com/oldcai/LazyTyper-releases/issues/218) 用户需要的用法，不需要新增功能。

## 2. 让其他程序通过 HTTP 调用 LazyTyper

LazyTyper 也能把当前配置的转写流程作为 OpenAI 兼容 HTTP API 提供给外部程序。进入 **设置 → 系统 → MCP Server**，安装或更新 companion，然后使用页面显示的 Base URL。

已支持的接口包括：

- `GET /v1/models`
- `POST /v1/audio/transcriptions`

默认只监听本机 loopback。如需让同一局域网的其他设备调用，必须显式打开 **局域网访问**。

## 3. 让 AI 助手通过 MCP 或 CLI 使用 LazyTyper

安装后的 `lazytyper-mcp` companion 提供：

- `transcribe`：传入音频文件绝对路径或 base64 音频，使用 LazyTyper 当前配置的 STT 服务转写
- `recording_status`
- `recording_start`
- `recording_stop`
- `recording_cancel`

也可以使用 CLI 录音控制：

```bash
lazytyper-mcp record status --json
lazytyper-mcp record start --json
lazytyper-mcp record stop --session <session-id> --json
lazytyper-mcp record cancel --session <session-id> --json
```

使用 HTTP API、CLI 或 MCP companion 时，需要保持 LazyTyper 桌面应用运行。

## 安全边界

- 转写 API 默认只监听 loopback；局域网访问必须显式开启。
- 录音控制始终限制在 loopback，并要求设置页显式授权及进程级本地 capability。
- 打开局域网转写 API 不会把麦克风录音控制暴露到局域网。

## 相关页面

- [录音过程中按 Esc 会发生什么？](What-Does-Esc-Do-During-Recording-ZH)

## 来源

- [LazyTyper-releases issue #218](https://github.com/oldcai/LazyTyper-releases/issues/218)
- [LazyTyper-releases issue #198](https://github.com/oldcai/LazyTyper-releases/issues/198)
- [LazyTyper-releases issue #210](https://github.com/oldcai/LazyTyper-releases/issues/210)
