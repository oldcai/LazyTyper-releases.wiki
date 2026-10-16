# Windows 本地模型很慢 / 没有用上独立显卡

[English](Windows-Local-Model-Slow-GPU-Not-Used)

## 现象

- 本地语音识别模型（FireRedASR2-AED、R2T2、Qwen3-ASR、Whisper 等）或本地润色模型非常慢。例如「识别测速」里 6.78 秒的内置样本要几十秒甚至 100 多秒。
- 任务管理器里独立显卡几乎没有占用，或者占用的是集成显卡。
- NVIDIA App 的「图形 → 程序设置」里，`lazytyper-*-worker.exe` 显示「程序不支持优化」。

## 先排除两件无关的事

- **「程序不支持优化」可以忽略。** NVIDIA App 的一键优化只适用于它游戏数据库里收录的游戏，LazyTyper 的 worker 不是游戏，所以都会显示这句话。它不能说明 GPU 能不能用。
- **不需要另外安装 Vulkan。** NVIDIA、AMD、Intel 的显卡驱动都自带 Vulkan 运行库（`vulkan-1.dll`）。装好显卡驱动就够了，LazyTyper 也不需要 Vulkan SDK。

## 1. 连续测两次，并插上电源

- 重启 LazyTyper 后，第一次识别会明显更慢，所以请以第二次的结果为准。一台 RTX 4060 Laptop 上的实测：R2T2 第一次 63 秒，第二次 1.1 秒；FireRedASR2-AED 第一次 89 秒，第二次 12 秒。首次变慢的确切原因还在调查。
- 笔记本请插上电源，并关闭「省电 / 电池优先」模式。
- 关掉其他占用大量显存的程序（如 ComfyUI、游戏），否则模型可能放不进独显显存。

## 2. 检查 Vulkan 相关环境变量（最常见的原因）

其他 AI 工具（llama.cpp、LM Studio、Ollama、ComfyUI 等）的教程，或者 AI 助手帮你排查问题时，可能在系统里设置过下面这些变量。它们会**绕过 LazyTyper 自己的显卡选择**：

| 变量 | 作用 | 会造成什么问题 |
|---|---|---|
| `GGML_VK_VISIBLE_DEVICES` | 按序号只保留某几块 Vulkan 设备 | 序号顺序取决于装了哪些驱动。序号指向一块不存在的设备时，一块 GPU 都不剩，模型全部退回 CPU，慢十几到几十倍。序号恰好指向集显时，模型就跑在集显上。 |
| `VK_DRIVER_FILES` / `VK_ICD_FILENAMES` | 只加载列出的显卡驱动清单 | 路径里带一段随机目录名（例如 `nvqusi.inf_amd64_390bf72f…`），显卡驱动升级后这个路径就会失效，到时候一块 GPU 都找不到。 |

**检查方法：**打开「命令提示符」（cmd），执行：

```
set GGML
set VK_
```

如果显示「环境变量 GGML 没有定义」或「环境变量 VK_ 没有定义」，说明没有设置这些变量，可以跳过这一步。

**删除方法：**

1. 打开「设置 → 系统 → 系统信息 → 高级系统设置 → 环境变量」。
2. 在上半部分「用户变量」和下半部分「系统变量」里，分别删除 `GGML_VK_VISIBLE_DEVICES`、`VK_DRIVER_FILES`、`VK_ICD_FILENAMES`（修改系统变量需要管理员权限）。
3. 点「确定」保存。
4. 从托盘图标**彻底退出** LazyTyper，再重新打开。程序只在启动时读取环境变量。

LazyTyper 会自动优先选择独立显卡，正常使用时**不需要**设置这些变量。

确实需要让 LazyTyper 固定用某一块显卡时（例如装了两块独显），请改用只对 LazyTyper 生效的 `LAZYTYPER_GGML_VK_VISIBLE_DEVICES`（需要 2026-10-16 之后发布的版本），不要设置全局的 `GGML_VK_VISIBLE_DEVICES`。

> 2026-10-16 之后发布的版本起，LazyTyper 启动本地模型时会自动忽略 `GGML_VK_VISIBLE_DEVICES`。如果 `VK_DRIVER_FILES` / `VK_ICD_FILENAMES` 列出的文件都已不存在，也会一并忽略。每个被忽略的变量都会在日志里留下一行 `Withholding a Vulkan environment variable from local-model workers`。不过仍然建议删掉这些变量，它们同样会影响其他软件。

## 3. 确认模型实际用的是哪块 GPU

**用任务管理器看：**识别时打开任务管理器：

- 在「进程」页的表头上右键，勾选「GPU 引擎」，看 `lazytyper-*-worker.exe` 显示的是哪块 GPU。在双显卡笔记本上，`GPU 0` 通常是集显，`GPU 1` 通常是独显。
- 在「性能」页选中独显，看 3D / Compute 占用是否升高，以及「共享 GPU 内存」是否大量增长。共享内存涨得多，通常说明独显显存不够用。

**用日志看（FireRedASR2-AED）：**在日志里搜索 `preflight_`：

| 日志内容 | 含义 |
|---|---|
| `preflight_backend=vulkan`，`preflight_device=` 后面是你的独显型号，`preflight_fallback_reason=none` | 正常，编码器跑在独显上 |
| `gpu_devices_total=0`、`vulkan_runtime_available=false`、`preflight_fallback_reason=compiled_gpu_device_unavailable` | worker 进程里一块 Vulkan 设备都没找到，已经退回 CPU。先按第 2 步检查环境变量，再更新显卡驱动。**这不代表你需要「安装 Vulkan」。** |
| `preflight_device=` 后面是 Intel / AMD 集显 | 跑在了集显上，请按第 2 步检查环境变量 |

## 4. 已经用上独显，但仍不够快

- **FireRedASR2-AED 的解码器按设计在 CPU 上运行**（日志里的 `preflight_decoder_residency=cpu_by_firered_design`），GPU 只加速编码器。即使独显正常工作，也大约只能做到接近实时：已观测到的热启动 RTF（识别耗时 ÷ 音频时长）在 0.8 到 2 之间。详见 [FireRedASR2-AED 页面的 GPU 边界说明](FireRedASR2-AED-Missing-libcrispasr-DLL-ZH#firered-q4_k-已知-gpu-边界)。
- 想要更快，可以在「本地模型」里换成 **SenseVoice** 或 **Paraformer 中文**。这类模型不是一个字一个字地生成，即使在 CPU 上通常也远快于实时。也可以换成 **R2T2** 或 **Whisper Turbo**，它们能整体跑在独显上。换完后用「识别测速」对比。

## 反馈时请附上

- 显卡和 CPU 型号、显卡驱动版本、LazyTyper 版本；
- 连续两次「识别测速」的耗时；
- `set GGML` 和 `set VK_` 的输出；
- 日志：在设置里导出「完整日志包」，或者在应用内反馈时勾选「附带最近日志」。

需要更详细的 worker 日志时，按第 2 步的方法新建用户变量 `LAZYTYPER_AED_WORKER_LOG=1`（FireRedASR2-AED），或 `LAZYTYPER_QWEN3ASR_WORKER_LOG=1`（R2T2 / Qwen3-ASR / FunASR / 本地润色），然后彻底退出并重开 LazyTyper，测速两次。日志会写到 `%APPDATA%\com.lazytyper.desktop\logs\` 下对应的子目录（`aed`、`qwen3asr` 等）。排查结束后记得删掉这些变量。

## 来源

- 一次 Windows 用户排查（RTX 4060 Laptop + Intel Iris Xe，NVIDIA 驱动 616.92）：`GGML_VK_VISIBLE_DEVICES=1` 指向了不存在的设备，所有模型因此退回 CPU（RTF 11–22）。修正后编码器回到 4060 上运行。
- 修复：LazyTyper 2026-10-16 之后的版本会自动忽略上述变量（见第 2 步）。
