操作系统: Debian 13.2

内核版本: 6.12.57+deb13-amd64

显示协议: X11

桌面环境: KDE Plasma

音频后端: PulseAudio (PipeWire 1.4.2 )

显卡型号: NVIDIA GeForce RTX 4070

问题反馈

1\. GPU 渲染冲突

问题描述： 程序启动后界面为纯白色，无法交互。

日志特征： GBM-DRV error: nv\_common\_gbm\_create\_device failed。

原因分析： WebKit 渲染层与 NVIDIA 驱动的 GBM 缓冲区分配冲突。

当前解决方案： 必须使用环境变量启动：export WEBKIT\_DISABLE\_COMPOSITING\_MODE=1。

2\. 音频引擎崩溃

问题描述： 录音时程序崩溃并转储核心。

日志特征： Sample format 'f32' is not supported by hardware 紧接着触发 there is no reactor running。

技术细节： 程序在 ALSA 物理层尝试硬请求 f32 格式，被物理声卡 (ALC897) 拒绝。随后在 cpal\_alsa\_in 非异步线程中处理错误引发 Panic。

配置文件干扰： ~/.local/share/com.lazytyper.desktop/device\_priorities.json 若将物理声卡设为首选，会导致启动即陷入初始化死循环。

解决方案： 必须手动修改 JSON 将 pulseaudio\_sound\_server 优先级置顶，并安装 libasound2-plugins。

3\. 终端自动上屏失效

问题描述： 语音识别成功（日志显示文字内容正确），但在终端窗口无法自动打字/粘贴。

日志特征： \[LinuxTerminal\] xdotool not available。

根本原因： 1. 缺少物理依赖 xdotool 导致模拟按键失败。 2. 程序默认发送 Ctrl+V，但在大多数 Linux 终端（KDE Konsole 等）中，粘贴快捷键通常为 Ctrl+Shift+V。

解决方案： 安装 xdotool 和 xclip 后解决。

Contributor: 炳金