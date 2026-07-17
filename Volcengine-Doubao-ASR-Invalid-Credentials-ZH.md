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

## 仍然失败时

请在 GitHub issue 里补充：

- 完整报错原文；
- 选择的 provider / model，以及配置页要求 APP ID 还是 API Key；
- 系统平台和准确的 LazyTyper 版本。

请勿公开未打码的 Key、Token 或 Secret。

## 来源

- [LazyTyper-releases issue #57](https://github.com/oldcai/LazyTyper-releases/issues/57)
