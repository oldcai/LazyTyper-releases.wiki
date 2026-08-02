# 火山引擎 / 豆包语音识别提示 API credentials 无效

[English](Volcengine-Doubao-ASR-Invalid-Credentials)

## 现象

LazyTyper 的 **火山引擎（豆包语音）** 听写模型在“测试并保存”时提示类似错误：

> Invalid VolcanoEngine API credentials

即使已经在火山引擎控制台创建应用、填写凭据，也可能出现这个提示。

## 先检查服务是否真正开通

1. 打开[豆包语音新版语音识别体验/开通页面](https://console.volcengine.com/speech/new/experience/asr?ResourceID=volc.seedasr.auc&projectName=default)，并选择 LazyTyper 所用的同一个火山引擎项目。
2. 在 **语音识别** 中开通所需资源，例如 **流式文件识别**，或与当前豆包录音/流式识别模型对应的服务。
3. 确认资源实例显示为已开通、运行中，再回到 LazyTyper。
4. 凭据类型要和 LazyTyper 当前配置页一致：
   - 如果配置页要求 **APP ID + Access Token**，应使用对应旧版服务接口的凭据；
   - 如果配置页要求 **API Key**，应使用新版控制台的 API Key 接入方式。
   不要把两套凭据混用。
5. 重新点击 **测试并保存**。

只有豆包模型权限、旧版控制台应用或已填写凭据，并不一定代表当前项目下所需的语音识别资源已经开通。

## 新旧控制台凭据不要混用

豆包语音新版控制台已明确区分两套接入方式：**新版 API 使用 API Key，旧版接口使用 APP ID（及对应的 Access Token）**。如果旧 APP ID / Access Token 已过期或返回“无权限”：

- 不要把新版 API Key 直接填进旧版 APP ID / Access Token 字段；
- 先确认 LazyTyper 当前 provider 配置页要求哪一种凭据；
- 如果 LazyTyper 只提供旧版凭据字段，而你的账户已经迁移到新版 API Key 接入，请在 issue 中提供系统、LazyTyper 版本、provider/model 和打码后的报错。这可能需要新版接口适配，而不是重复申请旧凭据。

参见[豆包流式语音识别 WebSocket 文档](https://docs.volcengine.com/docs/6561/1354869?lang=zh)。

## 新版 API Key / Agent Plan 支持

Windows 公共版 [`v1.9.0-nightly.5-windows`](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.0-nightly.5-windows) 已明确加入火山引擎新版 **API Key** 和 **Agent Plan** 认证方式。

如果你在 Windows 10/11 上仍使用 LazyTyper `1.8.9` 或更早版本，并且旧 APP ID / Access Token 已过期：

1. 先升级到上述 Windows 版本或更新版本；
2. 在火山引擎 provider 设置中选择与账户一致的新版 API Key / Agent Plan 路径；
3. 不要继续复用已过期的旧版 APP ID / Access Token，也不要把 API Key 填入旧版字段。

这里的已发布结论只针对已核实的 Windows 资产；其他平台仍应以对应平台的公开 release 说明和安装资产为准。

## 仍然失败时

请在 GitHub issue 里补充：

- 完整报错原文；
- 选择的 provider / model，以及配置页要求 APP ID 还是 API Key；
- 系统平台和准确的 LazyTyper 版本。

请勿公开未打码的 Key、Token 或 Secret。

## 来源

- [LazyTyper-releases issue #57](https://github.com/oldcai/LazyTyper-releases/issues/57)
- [LazyTyper-releases issue #203](https://github.com/oldcai/LazyTyper-releases/issues/203) — Windows 10 / LazyTyper 1.8.9；旧 APP ID + Access Token 过期后返回无权限，控制台截图提示新版 API 使用 API Key。
