# Where is the minimum length threshold for AI polishing?

## Q
Has the setting for “only trigger AI polishing after a minimum number of characters/words” been removed?

## A
No.

It is now configured in the **global style settings**.

Look for:
- **最少字/词数**

Behavior:
- If the recognized text is shorter than this value, **AI polishing will not run**
- For Chinese, it is counted by **character count**
- Setting it to **0** means **no limit**

## 中文说明

**问：** “超过多少字符才激活润色”的配置没了吗？

**答：** 没有，在 **风格全局设置** 里面。

对应的设置项是：
- **最少字/词数**

规则是：
- 少于这个字/词数时，**不会启动 AI 润色**
- 中文按**字数**计算
- 设为 **0** 表示**不限制**
