# AI polishing is too slow / How to disable thinking mode

If AI polishing feels very slow, the most common reason is that the selected model is running in **thinking / reasoning** mode.

## What to do

Open **AI Polishing** settings and turn **Reasoning / Thinking** **Off** for the current model.

For supported providers/models, LazyTyper will then use the provider-specific non-thinking mode, which is usually much faster for voice polishing.

## Why this happens

Reasoning models may spend a lot of time in hidden thinking before returning visible output.
That is often fine for complex problem solving, but it is usually a bad fit for latency-sensitive voice cleanup.

## Notes

- Some models have thinking **always on**. In that case the toggle may be locked.
- Turning thinking off is usually the better default for fast polishing.
- If a specific provider/model still behaves like thinking is enabled after you turned it off, please open an issue and include:
  - provider
  - model name
  - app version

## 中文说明

如果 **AI 润色很慢**，最常见的原因是当前模型开启了 **思考 / Reasoning** 模式。

处理方法：
- 打开 **AI 润色** 设置
- 把当前模型的 **思考 / Reasoning** 开关关掉

说明：
- 对支持的提供商 / 模型，LazyTyper 会走对应的非思考模式，所以通常会明显更快。
- 有些模型本身就是 **强制思考**，这种情况下开关可能会锁住，不能关闭。
- 如果你已经关闭了开关，但某个具体 provider / model 还是明显在走思考模式，请提 issue，并附上 provider、模型名、版本号。
