# AI 润色太慢 / 怎么关闭思考模式

English version: <https://github.com/oldcai/LazyTyper-releases/wiki/AI-Polishing-Is-Too-Slow>

如果 **AI 润色很慢**，最常见的原因是当前模型开启了 **思考 / Reasoning** 模式。

## 怎么处理

打开 **AI 润色** 设置，把当前模型的 **思考 / Reasoning** 开关关掉。

对支持的提供商 / 模型，LazyTyper 会走对应的非思考模式，所以通常会明显更快。

## 为什么会这样

思考模型往往会先进行一段隐藏推理，然后才返回可见输出。
这对于复杂推理可能有用，但对追求低延迟的语音润色来说，通常并不合适。

## 说明

- 有些模型本身就是 **强制思考**，这种情况下开关可能会锁住。
- 对语音润色来说，默认关闭思考通常更合适。
- 如果你已经关闭了开关，但某个具体 provider / model 还是明显在走思考模式，请提 issue，并附上：
  - provider
  - 模型名
  - 版本号
