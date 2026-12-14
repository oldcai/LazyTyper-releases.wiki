# macOS 启动后窗口一直白屏

English: [macOS window stays white after launch](https://github.com/oldcai/LazyTyper-releases/wiki/macOS-White-Screen-After-Launch)

## 症状

在 macOS 上，LazyTyper 启动后能创建窗口，但内容区一直是白屏。进程仍在运行。已报告的案例里，HTTP、音频和转写初始化可以完成，但窗口无法使用。重新打开、清理缓存和 WebKit 页面数据、重建配置、完全卸载重装，都没有消除白屏。

## 平台

目前只在一台机器上确认：

- macOS 26.6.2（25G83），Apple Silicon / ARM64
- 公开 macOS v1.9.2（构建 `82651ecfc6cc`）可复现；完全重装后的公开 macOS `v1.9.3-nightly.0` 仍可复现
- 同一位用户后来说明，**1.9.4** 上这个问题已修复

## 日志能支持什么

已采集的启动日志显示 WebContent 已启动并发起页面导航，这些导航大约 30 秒后超时。采集范围内没有对应的策略决定返回、页面提交或加载完成记录，也没有 LazyTyper 或 WebKit 崩溃报告。

这支持“首屏导航停住”，而不是音频或转写初始化失败。它**不能**确定根因，也不能判断原因在应用、WebKit 还是系统。

## 处理办法与发布状态

请安装公开的 macOS Universal 版 [v1.9.4](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.4)（`LazyTyper_1.9.4_universal.dmg`，发布于 2026-11-27）。

用户于 2026-12-14 关闭了[公开反馈 #238](https://github.com/oldcai/LazyTyper-releases/issues/238)，并写明 1.9.4 已修复。证据是这次用户确认。v1.9.4 的发行说明**没有**点名白屏或 WebKit 导航修复，因此不能只凭发行说明认定已修复。

以下版本不能当作这次报告的已确认修复：

- 这台机器在 macOS `v1.9.3-nightly.0` 上仍然白屏
- `v1.9.3-nightly.1`、`v1.9.3-nightly.2` 和稳定版 v1.9.3 的公开说明同样没有点名这项修复
- 用户在确认 v1.9.4 之前，没有单独回报过这些版本的复测结果

如果 v1.9.4 仍然白屏，请在新的公开反馈里附上“关于”页版本号和启动日志末尾。

## 不是 Linux NVIDIA 白屏

[Debian 13.2 / KDE / X11 / NVIDIA 白屏](https://github.com/oldcai/LazyTyper-releases/wiki/LazyTyper-X11-Debian-13.2-KDE-FAQ) 是另一件事（日志为 `GBM-DRV error: nv_common_gbm_create_device failed`）。那边的 `WEBKIT_DISABLE_COMPOSITING_MODE=1` 不适用于这次 macOS 报告。

## 相关链接

- [English: macOS window stays white after launch](https://github.com/oldcai/LazyTyper-releases/wiki/macOS-White-Screen-After-Launch)
- [公开反馈：macOS 26.6.2 持续白屏](https://github.com/oldcai/LazyTyper-releases/issues/238)
- [macOS v1.9.4](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.4)
- [Linux KDE/NVIDIA 白屏（不同原因）](https://github.com/oldcai/LazyTyper-releases/wiki/LazyTyper-X11-Debian-13.2-KDE-FAQ)
