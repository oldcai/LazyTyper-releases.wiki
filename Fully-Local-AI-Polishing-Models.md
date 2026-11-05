# Fully Local AI Polishing Models

**Fully local polishing** runs AI polishing on your own machine using LazyTyper's bundled inference engine. You don't need an API key, and your text never leaves your device. You can choose from a fixed set of models that LazyTyper has tested and pinned to specific versions.

## Where to find it

1. Open **Settings → Thinking Model**.
2. In the **Providers** list, select **Fully local polishing**.
3. In the **Models** list, click **Use this model** on the model you want. If its files aren't on disk yet, they download automatically. You can also use the download button on each row to fetch a model ahead of time, and the trash button to delete it.

## Available models

| Model | Download | Memory in use | Recommended machine | Thinking | Vision | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| Qwen2.5-1.5B | 1.1 GB | ~1.5 GB | 2 GB VRAM / 8 GB Mac | – | – | Lightest and fastest. Polish quality is noticeably weaker. |
| Gemma3-4B | 2.5 GB | ~3.5 GB | 4 GB VRAM / 8 GB Mac | – | – | Multilingual all-rounder for modest hardware. |
| **Qwen3-4B** (default) | 2.5 GB | ~3.5 GB | 4 GB VRAM / 8 GB Mac | ✓ | – | Recommended default. Balanced, and strong at Chinese. |
| Gemma 4 E2B | 3.4 GB | ~3.5 GB | 4 GB VRAM / 8 GB Mac | – | ✓ | Strong multilingual polish that fits 8 GB machines. |
| Qwen3.5-4B | 2.7 GB | ~3.9 GB | 4 GB VRAM / 12 GB Mac | ✓ | – | Writes better than Qwen3-4B at a similar speed. |
| Qwen3-8B | 5.0 GB | ~5.9 GB | 8 GB VRAM / 16 GB Mac | ✓ | – | Stronger, more nuanced polishing. Slower. |
| Gemma 4 E4B | 5.3 GB | ~5.6 GB | 8 GB VRAM / 16 GB Mac | – | ✓ | Best quality in the set, multilingual. |
| Qwen3.5-9B | 5.7 GB | ~6.5 GB | 8 GB VRAM / 16 GB Mac | ✓ | – | Stronger Chinese polish than Qwen3-8B. |

- **Recommended machine** means dedicated GPU memory on Windows/Linux, or total unified memory on Apple silicon Macs. Macs need more headroom because macOS shares that memory.
- The model list is sorted by what fits your hardware. Models that are too large for your machine are marked.
- All models are 4-bit (Q4_K_M) GGUF quantizations.

## Thinking mode

Qwen3 and Qwen3.5 models have a real thinking mode. You can turn it on in the model's settings (the gear icon on its row). It's **off by default**. Thinking usually doesn't improve everyday polishing much and makes it noticeably slower. See [AI polishing is too slow / How to disable thinking mode](https://github.com/oldcai/LazyTyper-releases/wiki/AI-Polishing-Is-Too-Slow).

Qwen2.5 and Gemma models have no thinking mode, so the switch stays off for them.

## Vision (Gemma 4 only)

Gemma 4 E2B and E4B can read screenshots. To use this, turn on vision in the model's settings. LazyTyper then downloads an extra vision component of about 1 GB. If that download fails, the switch turns itself back off. When vision is off, or the model doesn't support it, LazyTyper reads the screenshot with local OCR and sends only the text to the model.

## Can I add my own model (e.g. a Hugging Face model ID)?

**Not currently.** Fully local polishing only runs the models listed above. Each one is pinned to a specific Hugging Face commit, checked file by file after download, and paired with prompt settings tuned for it.

The **Add custom model id** box under the model list comes from the cloud-provider layout. For Fully local polishing it doesn't download or run anything. A model added there can't be downloaded, and testing it fails with `Unknown fully-local polishing model`. Delete it from the list with the trash button.

The same limitation applies to arbitrary `.gguf` files placed in the local model directory: in a Windows 11 `v1.9.3-nightly.0` report, neither a local file nor a `custom_models` entry registered a worker pool ([source report #242](https://github.com/oldcai/LazyTyper-releases/issues/242)). The public `v1.9.3-nightly.1` release notes do not announce direct GGUF import. Unless a later release explicitly adds it, use one of the local-server workarounds below.

If you want to run a model that isn't on this list, run it in a local server and connect LazyTyper to it in **Thinking Model**:

- **Ollama**: use the built-in **Ollama (Local)** provider (`http://localhost:11434`), then add the model name, for example `qwen3:8b`.
- **LM Studio, llama.cpp `llama-server`, or any other OpenAI-compatible server**: use the **Custom** provider, set the endpoint to that server's `/v1/chat/completions` URL, then add the model name that server reports.

## Requirements

- A GPU: Metal on Apple silicon, Vulkan on Windows/Linux. If setup finds no compatible GPU, local polishing stays off, and you can pick a cloud provider instead.
- Not available on Intel Macs.
- Models are stored in the local model folder. You can move it: see [Change local model storage path](https://github.com/oldcai/LazyTyper-releases/wiki/Change-Local-Model-Storage-Path).

## Related

- 中文: [完全本地润色模型](https://github.com/oldcai/LazyTyper-releases/wiki/Fully-Local-AI-Polishing-Models-ZH)
- [Batch compare AI polishing models](https://github.com/oldcai/LazyTyper-releases/wiki/Batch-Compare-AI-Polishing-Models)
