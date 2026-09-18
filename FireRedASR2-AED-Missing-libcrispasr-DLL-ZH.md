# Windows 上 FireRedASR2-AED 找不到 `libcrispasr.dll`

[English](FireRedASR2-AED-Missing-libcrispasr-DLL)

## 现象

在 Windows 上选择或启动 **FireRedASR2-AED** 时弹出系统错误：

> `lazytyper-aed-worker.exe - 系统错误`
>
> 由于找不到 `libcrispasr.dll`，无法继续执行代码。重新安装程序可能会解决此问题。

模型还没有开始加载，原生 worker 就因缺少 DLL 而退出。

## 这代表什么

这个现象通常指向 FireRedASR2-AED worker / 安装包缺少原生依赖。一个已确认案例发生在 Windows 上从旧版覆盖升级到 LazyTyper `v1.9.0-nightly.1` 后。

它不同于 [Windows 启动报错 0xc0000142 / MSVCP140.dll](Windows-Startup-Error-0xc0000142-ZH)；后者通常与 Microsoft Visual C++ 运行库有关。不要从非官方网站单独下载 DLL 文件。

## 处理方法

1. 完全退出 LazyTyper。
2. 使用最新的官方 Windows 安装包升级。
3. 再次启动 FireRedASR2-AED。

一名受影响用户确认：原先在 `v1.9.0-nightly.1` 出现缺 DLL 报错，升级到公开 Windows 版 [`v1.9.0-nightly.2-windows`](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.0-nightly.2-windows) 后，模型可以正常启动。

如果新版本仍出现相同弹窗，请补充：

- LazyTyper 准确版本；
- 是全新安装还是覆盖升级；
- 完整报错文字或截图。

## 模型能启动，但速度很慢

这是另一类性能 / 后端选择问题，不再属于缺 DLL 的安装包故障。请记录 CPU / GPU 型号、普通版与 Lite 版处理时间，以及日志中的 backend / device / fallback 信息。Windows `v1.9.0-nightly.5-windows` 已加入 FireRedASR2-AED Lite，但这本身不能证明 Vulkan 或后端吞吐问题已经解决。

## FireRed Q4_K 已知 GPU 边界

CrispASR 的 ggml runtime 支持 GPU 后端，但 FireRedASR2-AED Q4_K 当前并不是全阶段 GPU 路径。上游 CrispASR 提交 [`d6e2ad85`](https://github.com/oldcai/CrispASR/commit/d6e2ad8551b3636d5313e1e1670b7bb4f740249c) 为 FireRed **encoder** 增加了 split-loading 到 GPU，并报告 Metal 上约 2.3×、Vulkan/MoltenVK 上约 2.1× 的 encoder 加速。但同一个上游提交明确说明：由于 Q4_K SIMD vecmat decoder 路径，`dec.*` 仍然留在 CPU；所以 decoder 仍是主要瓶颈。

因此：

- `GPU available` 或 `n_gpu_layers=-1` 不代表 FireRed 的每个阶段都在 GPU 上运行；
- 日志显示选择了 GPU，仍然可以同时存在 CPU decoder 工作；
- Windows 上接近实时的速度可能是当前模型/量化路径的已知边界，不能单凭速度判断 NVIDIA/Vulkan 没有使用；
- backend/device/fallback 诊断仍然有价值，可以识别真正的 CPU fallback 或 encoder 被关闭的情况。

LazyTyper 当前诊断会把 encoder GPU intent 和预期的 `decoder_residency=cpu_by_firered_design` 分开记录。未来要实现全流水线加速，需要上游提供 decoder GPU/Q4_K kernel 路径，或改用不同模型/量化路径；目前不是简单设置开关可以解决的问题。

## 最新 Windows 诊断例子

一次公开的 Windows [`v1.9.2-nightly.5-windows`](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.2-nightly.5-windows) 复测使用 RTX 3060 Laptop，日志显示：

- `preflight_backend=vulkan`，选择了 RTX 3060，并且 `preflight_encoder_gpu_enabled=true`；
- `preflight_decoder_residency=cpu_by_firered_design`，`preflight_fallback_reason=none`；
- 同一个 6.78 秒样本，warm 运行的 decode 耗时为 5.26–5.86 秒（RTF 0.777–0.865）。

这确认了 encoder 可以选择 GPU，但不会让 Q4_K decoder 也变成 GPU 路径。因此，接近实时的性能问题仍是吞吐 / 后端调查，不应误判为显卡完全没有使用，也不等同于缺 DLL。复测日志见[这里](https://github.com/oldcai/LazyTyper-releases/issues/214#issuecomment-5710307033)。

这条性能 / 后端调查最初来自 [issue #214](https://github.com/oldcai/LazyTyper-releases/issues/214)。上游实现细节见公开的 [FireRed encoder GPU A/B harness](https://github.com/oldcai/CrispASR/blob/main/tools/kaggle/firered-enc-gpu-ab/crispasr-firered-enc-gpu-ab.py)。

## 来源

- [LazyTyper-releases issue #200](https://github.com/oldcai/LazyTyper-releases/issues/200)
- [LazyTyper-releases issue #214](https://github.com/oldcai/LazyTyper-releases/issues/214#issuecomment-5665297883)
- [LazyTyper-releases issue #214 最新 Windows 复测](https://github.com/oldcai/LazyTyper-releases/issues/214#issuecomment-5710307033)
