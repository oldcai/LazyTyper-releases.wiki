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

## 来源

- [LazyTyper-releases issue #200](https://github.com/oldcai/LazyTyper-releases/issues/200)
