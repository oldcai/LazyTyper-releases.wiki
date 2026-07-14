# AI 润色结果出现 � / ��� 异常字符

English version: <https://github.com/oldcai/LazyTyper-releases/wiki/AI-Polishing-Replacement-Characters>

## 现象

在 `v1.8.9-nightly.8` 中，部分用户使用 AI 润色后，正常中文文本里会偶发插入 `�` 或 `���` 异常字符。

一组已确认的环境是：

- Windows
- 听写模型：火山引擎 / 豆包流式识别 2.0
- AI 润色模型：`deepseek-v4-flash`
- 风格：`Default`

最关键的截图证据显示：**原文**正常，但**润色后 / 对比**结果里出现了 `���`。因此问题更像发生在润色或后处理链路，而不是原始语音识别阶段。

## 修复状态 / 先怎么处理

维护者已将该问题标记为处理完成，并建议升级到 `v1.8.9` 正式版。

对于已确认的 Windows 场景，请安装：

- [Windows：LazyTyper v1.8.9](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.8.9-windows)

公开 release notes 内容较宽泛，没有单独写明这条 `deepseek-v4-flash` 异常字符修复；这里的已解决状态来自维护者在 source issue 里的明确更新。

## v1.8.9 或更新版本仍然复现时

请在原 issue 中补充：

- 操作系统和 LazyTyper 完整版本号
- 听写服务/模型与 AI 润色模型
- **原文、润色后、最终插入结果**三处截图
- 一组能看出 `�` 出现位置的最小文本例子

临时可以关闭 AI 润色或更换润色模型。如果原文正常、只有润色后文本损坏，请在反馈中明确写出这个区别。

## 相关页面

- [为什么第一次识别错，重新识别后又变对？](AI-Polishing-Can-Change-Recognition-Results-ZH)
- [AI 润色太慢 / 怎么关闭思考模式](AI-Polishing-Is-Too-Slow-ZH)

## 来源

- 原始反馈与维护者解决结论：<https://github.com/oldcai/LazyTyper-releases/issues/188>
- 带完整 Windows 诊断信息的重复反馈：<https://github.com/oldcai/LazyTyper-releases/issues/196>
