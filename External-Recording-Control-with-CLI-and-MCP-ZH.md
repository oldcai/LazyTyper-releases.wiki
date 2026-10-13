# OpenAI 兼容 ASR、对外 HTTP API、CLI 与 MCP

English version: <https://github.com/oldcai/LazyTyper-releases/wiki/External-Recording-Control-with-CLI-and-MCP>

LazyTyper 支持三个不同方向的集成，不要把它们混在一起。

## 1. 让 LazyTyper 调用你自建的 ASR 服务

在 LazyTyper 的语音识别服务商中选择 **OpenAI 兼容渠道**，然后填写：

- **API Endpoint**：完整的转写地址，例如 `http://192.168.0.183:52718/v1/audio/transcriptions`
- **模型**：自建服务接受的模型 ID
- **API 密钥**：只有自建服务要求鉴权时才需要填写

此时 LazyTyper 是客户端，会把录音发送到这个 endpoint。

**模型** 栏已经可以填自定义 ID，默认值只是 `whisper-1`。把服务要求的模型名填进去即可。这和 [自定义 AI 润色模型名](Use-Custom-AI-Model-Names-ZH) 不是同一项设置。如果对方接口其实是 Chat Completions（`/v1/chat/completions`）而不是 `/v1/audio/transcriptions`，只改模型名还是会对不上。

来源：[LazyTyper-releases#227](https://github.com/oldcai/LazyTyper-releases/issues/227)

### SiliconFlow 配置指南

内置的 **配置指南** 链接曾经打开 404 页面。公开的 Windows `v1.9.2` 已改为正确的官方文档链接，反馈者也确认现在可以打开。查看当前请求格式时，请使用 [SiliconFlow 音频转写 API 文档](https://docs.siliconflow.cn/docs/api/audio-transcriptions-post)，并以服务商最新的 endpoint 和模型要求为准。

来源：[LazyTyper-releases#230](https://github.com/oldcai/LazyTyper-releases/issues/230)

## StepFun / 阶跃星辰语音转写

StepFun 文档中的同步音频转写接口为 `POST https://api.stepfun.com/v1/audio/transcriptions`，当前推荐模型是 `stepaudio-2.5-asr`（文档也列出旧模型名 `step-asr`）。可先在 LazyTyper 的 **OpenAI 兼容渠道**中尝试配置：

- **API Endpoint**：`https://api.stepfun.com/v1/audio/transcriptions`
- **模型**：`stepaudio-2.5-asr`
- **API 密钥**：StepFun 平台密钥

这是一条配置建议，不代表已在所有 LazyTyper 版本/渠道组合上完成实测。若请求失败，请提供 LazyTyper 版本和脱敏后的错误文本；不要公开 API 密钥。StepFun 的 `/v1/audio/asr` 与 `/v1/audio/asr/sse` 是不同接口，除非请求格式也匹配，否则不要直接替换此 multipart 转写地址。

来源：[LazyTyper-releases#235](https://github.com/oldcai/LazyTyper-releases/issues/235)；[StepFun 音频转写文档](https://platform.stepfun.com/docs/zh/api-reference/audio/transcriptions)。

## 2. 让其他程序通过 HTTP 调用 LazyTyper

LazyTyper 也能把当前配置的转写流程作为 OpenAI 兼容 HTTP API 提供给外部程序。进入 **设置 → 系统 → MCP Server**，安装或更新 companion，然后使用页面显示的 Base URL。

已支持的接口包括：

- `GET /v1/models`
- `POST /v1/audio/transcriptions`

默认只监听本机 loopback。如需让同一局域网的其他设备调用，必须显式打开 **局域网访问**。

[Issue #218](https://github.com/oldcai/LazyTyper-releases/issues/218) 最终确认需要的是这个方向：让其他程序调用 LazyTyper，而不是让 LazyTyper 调用另一台 ASR 服务。

### Windows 版本说明

Issue #218 的截图是 Windows 稳定版 `v1.9.1`。该版本的 MCP 页面只有 companion 安装与 Claude/Codex 配置，看不到 **OpenAI API** 标签、HTTP Server 端口和 Base URL；这并不代表端口监听失败。

这些控件已包含在公开的 [Windows `v1.9.2-nightly.3`](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.2-nightly.3-windows) 及后续版本中。升级后进入 **设置 → MCP 服务器**，安装或更新 companion；页面应显示：

- `HTTP 服务器：端口 …`
- **OpenAI API** 标签
- Base URL
- **局域网访问**开关

如果升级后页面显示 `HTTP Server: not running`，再查看 **日志与诊断**中的端口绑定错误。仅以管理员身份重开旧版 `v1.9.1` 不会增加缺失的 OpenAI API 控件。

### Windows：`52718-52727` 没有可用端口

companion 可能已经安装成功，但录音控制和 OpenAI API listener 仍然启动失败。完整错误可能是：

```text
MCP installed but recording controls could not be enabled: No available port found on 127.0.0.1 in range 52718-52727; listener convergence failed: No available port found on 127.0.0.1 in range 52718-52727
```

这表示 LazyTyper 当前尝试的端口全部不可用。在 Windows 上，即使没有普通进程正在监听，端口也可能被 WinNAT、Hyper-V、WSL、Docker、VPN/网络软件或系统动态端口策略加入 **excluded port range（排除端口范围）**。

可以先用这个只读 PowerShell 命令检查：

```powershell
netsh interface ipv4 show excludedportrange protocol=tcp
```

如果排除范围完整覆盖 `52718-52727`，就能解释这个错误。[Issue #218 的用户](https://github.com/oldcai/LazyTyper-releases/issues/218#issuecomment-5379927408) 通过停止 WinNAT 并移动整台机器的动态 TCP 端口范围恢复了服务，但这是**影响全局网络的高级 workaround**，不是普通安装步骤；可能影响 WSL、Hyper-V、Docker、VPN 等组件。除非清楚影响并知道如何恢复，否则不要直接照抄停止 WinNAT 或重写动态端口范围的命令。

优先处理占用普通端口的具体应用或冲突网络策略；也可以升级到后续支持更宽且持久化端口选择的 LazyTyper 版本。冲突解除后，重启 LazyTyper，再安装或更新 MCP companion。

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
- [LazyTyper-releases issue #235](https://github.com/oldcai/LazyTyper-releases/issues/235)
- [StepFun 音频转写文档](https://platform.stepfun.com/docs/zh/api-reference/audio/transcriptions)
