# 鼠标中键变成短按唤醒，找不到关闭入口

English version: <https://github.com/oldcai/LazyTyper-releases/wiki/Disable-Middle-Mouse-Short-Press-Wake>

## 现象

在 Windows 上安装 LazyTyper 后，鼠标中键会开始录音，原来的中键操作（新标签打开链接、自动滚动等）不再生效。普通的快捷键页看不到中键绑定，所以会以为没有可关的开关。

## 原因

LazyTyper 会预置一个 **鼠标中键（MouseMiddle）** 快捷键，短按/长按都会开始录音，并在结束后自动回车。这个绑定只在 **高级模式** 打开后才显示。

高级模式默认是关的。它的控件是一个开关，关掉时看起来像「中键唤醒已经关闭」，实际只是把额外绑定藏起来了。

## 处理

1. 打开 **设置 → 快捷键**。
2. 打开 **高级模式**。开关看起来是关的，并不等于中键绑定已经禁用。
3. 找到 **鼠标中键** 那一行，清掉或改成不会误触的按键。
4. 再按一次中键，确认原来的鼠标操作已经回来。

## 平台

这条反馈来自 Windows。其他平台也是在 **设置 → 快捷键 → 高级模式** 里编辑这个绑定。

## 相关页面

- [Windows 鼠标侧键录音后 Esc 被卡住](Windows-Esc-Stuck-After-Mouse-Button-Recording-ZH) — 另一件事：用鼠标键录音结束后 Esc 仍被占用，不是「中键会唤醒」。
- [录音过程中按 Esc 会发生什么？](What-Does-Esc-Do-During-Recording-ZH) — 录音进行中按 Esc 是取消。

## 来源

- [LazyTyper-releases issue #252](https://github.com/oldcai/LazyTyper-releases/issues/252)
