# 云端 ASR 的词表与上下文提示

English version: <https://github.com/oldcai/LazyTyper-releases/wiki/Cloud-ASR-Vocabulary-and-Context-Hints>

## 有什么变化

从 `v1.9.2-nightly.2` 开始，LazyTyper 会把词表和上下文提示传给支持该能力的云端 ASR provider。发送前会按 provider 上限处理，并进行确定性排序、忽略大小写去重和屏蔽过滤。

这可以提高专有名词、领域词汇被正确识别的概率，但不同 provider 支持的提示字段并不完全相同，也不能保证服务端每次都采用提示。

## 如果热词仍然不生效

请在新 issue 中附上：

- 操作系统和 LazyTyper 完整版本号；
- ASR provider 与模型；
- 词表中的目标词和最小语音例句；
- 原始识别结果与期望结果。

## 相关页面

- [火山引擎 / 豆包语音识别提示 API credentials 无效](Volcengine-Doubao-ASR-Invalid-Credentials-ZH) — 凭据校验与词表提示注入是不同阶段。
- [为什么第一次识别错，重新识别后又变对？](AI-Polishing-Can-Change-Recognition-Results-ZH) — 先区分原始 ASR 与后续文本处理。

## 来源

- [LazyTyper-releases issue #43](https://github.com/oldcai/LazyTyper-releases/issues/43)
