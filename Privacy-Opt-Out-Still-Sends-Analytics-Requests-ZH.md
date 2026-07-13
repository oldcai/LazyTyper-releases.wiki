# 关闭隐私/统计后仍有分析请求

English version: <https://github.com/oldcai/LazyTyper-releases/wiki/Privacy-Opt-Out-Still-Sends-Analytics-Requests>

## 现象

旧版本中有用户反馈：即使已经关闭 **Usage Analytics（使用统计）** 和 **Crash Artifacts（崩溃数据）**，使用本地模型听写时仍能观察到 LazyTyper 尝试连接 `www.google-analytics.com`。

已知反馈环境包括：

- Windows 11，`v1.8.9-nightly.6 (Windows)`
- macOS，`v1.8.9-nightly.7`

## 修复状态 / 先怎么处理

维护者已确认该问题处理完成，并建议升级到 `v1.8.9` 正式版：

- [macOS：LazyTyper v1.8.9](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.8.9)
- [Windows：LazyTyper v1.8.9](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.8.9-windows)

升级后建议：

1. 在 **Privacy & Analytics / 隐私与统计** 中关闭 **Usage Analytics** 和 **Crash Artifacts**。
2. 重新启动 LazyTyper。
3. 使用本地模型听写，并通过防火墙或网络监控工具再次确认。

## 之前的证据能说明什么

防火墙/网络监控证据能说明 LazyTyper 曾尝试连接 `www.google-analytics.com`，其中一份反馈还包含 `POST /mp/collect` 请求信息；但这些证据本身**不能证明**请求载荷里具体包含什么，也不能证明被拦截的请求成功上传了数据。

## v1.8.9 或更新版本仍然复现时

请在原 issue 中补充：

- 操作系统和 LazyTyper 完整版本号
- 隐私设置开关状态
- 请求目标域名和路径
- 脱敏后的防火墙/代理截图或日志
- 请求是否被拦截、是否有实际传输字节

请勿公开未脱敏的 API secret、token 或其他凭据。

## 来源

- 用户反馈、跨平台证据与维护者处理结论：<https://github.com/oldcai/LazyTyper-releases/issues/175>
