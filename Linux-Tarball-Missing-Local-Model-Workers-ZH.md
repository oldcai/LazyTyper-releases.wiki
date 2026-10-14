# Linux tar.gz 缺少本地模型 worker 可执行文件

English: [Linux tar.gz is missing local-model worker binaries](Linux-Tarball-Missing-Local-Model-Workers)

## 症状

手动解压 Linux **二进制 tar.gz** 后，本地模型转写失败，报错类似：

```text
Failed to spawn worker: Unable to locate worker binary: lazytyper-aed-worker
Unable to locate worker binary: lazytyper-llama-worker
```

`lazytyper-clear-worker` 和 `lazytyper-whisper-worker` 也可能同样找不到。这不是权限问题，也不是模型没下载完：解压后的目录里本来就没有这些 worker 文件。

## 原因与受影响的 nightly

公开 Linux [`v1.9.2-nightly.5`](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.2-nightly.5-linux) tarball 缺少本地模型 worker，但同一版本的 DEB 包含这些文件。后续 [`v1.9.2-nightly.6`](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.2-nightly.6-linux) tarball 也缺少 `lazytyper-aed-worker`、`lazytyper-llama-worker`、`lazytyper-clear-worker`、`lazytyper-whisper-worker` 和 `lazytyper-mcp`。这些旧版附件仍受影响。

## 当前稳定版核验

公开 Linux 稳定版 [`v1.9.2`](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.2-linux) 于 2026-10-12 发布。我们独立下载并列出了发布附件 `LazyTyper-1.9.2-linux-x64.tar.gz`：共 43 个条目，包含全部五个必需 sidecar：

- `lazytyper-aed-worker`
- `lazytyper-llama-worker`
- `lazytyper-clear-worker`
- `lazytyper-whisper-worker`
- `lazytyper-mcp`

已核验附件 SHA-256：`72ce5371731457b4663efddccca1888c43c8f72e3bdffce850d1fce89c6ee20c`。

因此稳定版 `v1.9.2` tarball 在**包内容层面已修复**。这只确认 worker 文件已随包提供，不代表所有 Linux 发行版的运行时依赖都已满足。较早的来源反馈 [#225](https://github.com/oldcai/LazyTyper-releases/issues/225) 在该稳定版发布前就已关闭，因此该关闭不能算作用户在 `v1.9.2` 上的实测。仍使用受影响的 `.5` / `.6` nightly 的 Debian/Ubuntu 用户，可用对应版本的 DEB 作为临时办法。

## 相关页面

- [Linux 发布包文件名区分大小写](Linux-Release-Asset-Filenames-ZH) — 文件名/通配符不匹配和包内缺少 worker 是两种不同问题。
- 这和 [Windows 上 FireRedASR2-AED 找不到 libcrispasr.dll](FireRedASR2-AED-Missing-libcrispasr-DLL-ZH) 不是同一类问题：后者是 worker 已存在、缺 Windows 原生 DLL。
- 相关 Linux 打包问题：[Linux 录音时内存持续暴涨并触发 OOM](Linux-Recording-Memory-Growth-and-OOM-ZH)

## 来源

- [LazyTyper-releases#225](https://github.com/oldcai/LazyTyper-releases/issues/225)
