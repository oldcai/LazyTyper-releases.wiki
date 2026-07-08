# Windows 启动报错 0xc0000142 / MSVCP140.dll

English version: <https://github.com/oldcai/LazyTyper-releases/wiki/Windows-Startup-Error-0xc0000142>

如果 LazyTyper 在 Windows 上一启动就报：

> 应用程序无法正常启动 (0xc0000142)

并且 Windows 事件查看器里的故障模块包含 `MSVCP140.dll`，常见原因是本机的 Microsoft Visual C++ 运行库过旧或损坏。

## 先怎么处理

1. 打开微软官方页面：<https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist>
2. 下载并安装最新的 **Microsoft Visual C++ Redistributable x64**。
3. 安装完成后重新启动 LazyTyper。
4. 如果仍然打不开，再重启 Windows 后试一次。

## 怎么确认是不是这个问题

在 Windows 事件查看器里查看 `Windows 日志` → `应用程序`，找到 LazyTyper 的错误记录。

如果能看到类似信息，基本可以先按 VC++ 运行库处理：

```text
Faulting application name: LazyTyper.exe
Faulting module name: MSVCP140.dll
Exception code: 0xc0000005
```

## 仍然失败时请补充什么

如果重装 VC++ 运行库后仍然报错，请在 issue 里补充：

- Windows 版本（例如 Windows 10 LTSC 21H2）
- LazyTyper 安装包文件名 / 版本
- 事件查看器里的完整错误信息，尤其是 `Faulting module name`
- 是否是第一次安装就失败，还是升级后才失败

## 来源

- 用户反馈并确认重装 VC++ 运行库后恢复：<https://github.com/oldcai/LazyTyper-releases/issues/194>
