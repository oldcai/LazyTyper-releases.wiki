# 完全本地润色模型

**完全本地润色**用 LazyTyper 内置的推理引擎，在你自己的电脑上完成 AI 润色：不需要 API Key，文字也不会离开本机。可选的模型是一组固定的、经过测试并锁定版本的模型。

## 在哪里设置

1. 打开 **设置 → 思考模型**。
2. 在 **提供商** 列表里选择 **完全本地润色**。
3. 在 **模型** 列表里，对想用的模型点 **使用此模型**；模型文件不在本机时会自动下载。每行也有下载按钮可以提前下载，用垃圾桶按钮删除已下载的模型。

## 可选模型

| 模型 | 下载大小 | 运行占用 | 推荐配置 | 思考 | 视觉 | 说明 |
| --- | --- | --- | --- | --- | --- | --- |
| Qwen2.5-1.5B | 1.1 GB | 约 1.5 GB | 2 GB 显存 / 8 GB Mac | – | – | 最轻最快，润色质量明显偏弱 |
| Gemma3-4B | 2.5 GB | 约 3.5 GB | 4 GB 显存 / 8 GB Mac | – | – | 多语言均衡，适合一般配置 |
| **Qwen3-4B**（默认） | 2.5 GB | 约 3.5 GB | 4 GB 显存 / 8 GB Mac | ✓ | – | 推荐默认，质量和速度均衡，中文强 |
| Gemma 4 E2B | 3.4 GB | 约 3.5 GB | 4 GB 显存 / 8 GB Mac | – | ✓ | 多语言润色强，8 GB 机器也能跑 |
| Qwen3.5-4B | 2.7 GB | 约 3.9 GB | 4 GB 显存 / 12 GB Mac | ✓ | – | 写得比 Qwen3-4B 好，速度相近 |
| Qwen3-8B | 5.0 GB | 约 5.9 GB | 8 GB 显存 / 16 GB Mac | ✓ | – | 润色更细腻，速度较慢 |
| Gemma 4 E4B | 5.3 GB | 约 5.6 GB | 8 GB 显存 / 16 GB Mac | – | ✓ | 这组里质量最好，多语言 |
| Qwen3.5-9B | 5.7 GB | 约 6.5 GB | 8 GB 显存 / 16 GB Mac | ✓ | – | 中文润色比 Qwen3-8B 更强 |

- **推荐配置**：Windows / Linux 看独立显卡显存，Apple silicon Mac 看统一内存总量。Mac 的内存要和系统共用，所以门槛更高。
- 模型列表会按你的硬件排序，超出本机配置的模型会有标记。
- 全部是 4-bit（Q4_K_M）GGUF 量化。

## 思考模式

Qwen3 和 Qwen3.5 系列有真正的思考模式，可以在模型设置（该行的齿轮图标）里打开，**默认关闭**。日常润色开思考一般提升不大，但会明显变慢，参见 [AI 润色太慢 / 怎么关闭思考模式](https://github.com/oldcai/LazyTyper-releases/wiki/AI-Polishing-Is-Too-Slow-ZH)。

Qwen2.5 和 Gemma 没有思考模式，开关会保持关闭。

## 视觉（仅 Gemma 4）

Gemma 4 E2B / E4B 可以读截图。在模型设置里打开视觉后，LazyTyper 会额外下载约 1 GB 的视觉组件；下载失败时开关会自动关回去。视觉关闭或模型不支持时，LazyTyper 会先用本地 OCR 识别截图，只把文字交给模型。

## 能不能添加自己的模型（比如 Hugging Face 模型 ID）？

**目前不能。** 完全本地润色只运行上表里的模型：每个都锁定到具体的 Hugging Face commit，下载后逐个文件校验，并配好了针对该模型调过的提示词参数。

模型列表下面的 **添加自定义模型 ID** 输入框来自云端提供商的界面布局，在完全本地润色里不会下载或运行任何东西：添加的条目无法下载，测试时会报 `Unknown fully-local polishing model`。用垃圾桶按钮把它从列表里删掉即可。

同样，单把任意 `.gguf` 文件放进本地模型目录，或在 `custom_models` 加一项，也不会把模型接入完全本地润色的 worker pool；Windows 11、`v1.9.3-nightly.0` 的报告 [#242](https://github.com/oldcai/LazyTyper-releases/issues/242) 记录了这一限制。公开的 `v1.9.3-nightly.1` 发布说明没有宣布直接导入 GGUF；后续版本明确加入该功能前，请使用下面的本地推理服务器方案。

想用不在列表里的模型，可以先在本地推理服务里跑起来，再在 **思考模型** 里接入：

- **Ollama**：用内置的 **Ollama (Local)** 提供商（`http://localhost:11434`），添加模型名，比如 `qwen3:8b`。
- **LM Studio、llama.cpp `llama-server` 或其他 OpenAI 兼容服务**：用 **自定义 / Custom** 提供商，把接口地址填成该服务的 `/v1/chat/completions`，再添加该服务给出的模型名。

## 系统要求

- 需要 GPU：Apple silicon 用 Metal，Windows / Linux 用 Vulkan。设置时没检测到兼容 GPU 的话，本地润色会保持关闭，可以改选云端提供商。
- Intel Mac 不支持。
- 模型存放在本地模型目录，可以换到其他磁盘，参见 [修改本地模型存储路径](https://github.com/oldcai/LazyTyper-releases/wiki/Change-Local-Model-Storage-Path-ZH)。

## Related

- English: [Fully Local AI Polishing Models](https://github.com/oldcai/LazyTyper-releases/wiki/Fully-Local-AI-Polishing-Models)
- [批量对比 AI 润色模型](https://github.com/oldcai/LazyTyper-releases/wiki/Batch-Compare-AI-Polishing-Models-ZH)
