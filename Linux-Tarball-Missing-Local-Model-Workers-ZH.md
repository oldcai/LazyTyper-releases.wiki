# Linux tar.gz 缺少本地模型 worker 可执行文件

English: [Linux tar.gz is missing local-model worker binaries](Linux-Tarball-Missing-Local-Model-Workers)

## 症状

手动解压 Linux **二进制 tar.gz** 后，本地模型转写失败，报错类似：

```text
Failed to spawn worker: Unable to locate worker binary: lazytyper-aed-worker
Unable to locate worker binary: lazytyper-llama-worker
```

`lazytyper-clear-worker` 和 `lazytyper-whisper-worker` 也可能同样找不到。这不是权限问题，也不是模型没下载完：解压后的目录里本来就没有这些 worker 文件。

## 原因

公开 Linux tarball 声称支持本地模型，但实际发布的 tar.gz 没有打进 worker 可执行文件。核对 [`v1.9.2-nightly.5-linux`](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.2-nightly.5-linux) 的 `LazyTyper-1.9.2-nightly.5-linux-x64.tar.gz` 后，包内有主程序、库、脚本、图标和提示音，但没有上述 worker。

**同一版 DEB** 则包含：

- `/usr/bin/lazytyper-aed-worker`
- `/usr/bin/lazytyper-llama-worker`
- `/usr/bin/lazytyper-clear-worker`
- `/usr/bin/lazytyper-whisper-worker`

## 临时办法 / 发布状态

目前最新的公开 Linux 版本是 [`v1.9.2-nightly.6-linux`](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.2-nightly.6-linux)。它的二进制 tar.gz **仍未修复**：检查 `LazyTyper-1.9.2-nightly.6-linux-x64.tar.gz` 后，仍找不到 `lazytyper-aed-worker`、`lazytyper-llama-worker`、`lazytyper-clear-worker`、`lazytyper-whisper-worker` 和 `lazytyper-mcp`。

Debian/Ubuntu 可改用同一版本的 [v1.9.2-nightly.6 DEB](https://github.com/oldcai/LazyTyper-releases/releases/download/v1.9.2-nightly.6-linux/LazyTyper_1.9.2-nightly.6_amd64.deb)。已检查该 DEB 的包内容，确认包含这五个 worker 可执行文件。

因此当前 Linux 修复是**按发布包部分可用**：DEB 包含 worker，tar.gz 仍缺少；RPM / AppImage 是否修复这一问题尚未单独核实。不要只根据 release notes 推断 tar.gz 已修复。

## 相关页面

- 这和 [Windows 上 FireRedASR2-AED 找不到 libcrispasr.dll](FireRedASR2-AED-Missing-libcrispasr-DLL-ZH) 不是同一类问题：后者是 worker 已存在、缺 Windows 原生 DLL。
- 相关 Linux 打包问题：[Linux 录音时内存持续暴涨并触发 OOM](Linux-Recording-Memory-Growth-and-OOM-ZH)

## 来源

- [LazyTyper-releases#225](https://github.com/oldcai/LazyTyper-releases/issues/225)
