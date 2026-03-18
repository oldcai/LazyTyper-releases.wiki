# AI polishing is too slow / How to disable thinking mode

中文版本：<https://github.com/oldcai/LazyTyper-releases/wiki/AI-Polishing-Is-Too-Slow-ZH>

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
