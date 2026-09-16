# 转写后为什么会自动回车发送消息？

English version：<https://github.com/oldcai/LazyTyper-releases/wiki/Auto-Enter-Sends-Messages-After-Transcription>

## 现象

转写完成后，LazyTyper 插入文字并立即按下 **Enter**，消息在用户来得及检查或修改前就被发送了。

## 原因

快捷键高级设置里的 **`Auto Enter`** 开关处于开启状态。这是一个“插入后自动发送”的可配置动作，不是转写失败。

## 处理方法

1. 打开 LazyTyper **设置**。
2. 进入 **快捷键** 及其高级设置。
3. 关闭 **`Auto Enter`**。
4. 再转写一次；文字应该只会插入，不会自动发送。

如果开关已经关闭但仍然自动按 Enter，请按独立的输入/动作问题反馈，并附上系统、LazyTyper 版本、目标应用和相关快捷键设置。

## 平台与发布状态说明

这个答案属于设置问题。原始反馈没有证明是某个版本特有的回归；反馈者确认关闭 **`Auto Enter`** 后问题解决，因此不需要等待特定平台发版。

## 相关页面

- [微信输入框里文字异常 / 为什么新版本改用剪贴板模式](WeChat-Input-Issues-ZH) — 目标应用的文字输入问题，与开启 Auto Enter 是两类问题。

## 来源

- [LazyTyper-releases issue #224](https://github.com/oldcai/LazyTyper-releases/issues/224) — 反馈者确认关闭 **`Auto Enter`** 后问题已解决。
