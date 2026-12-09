# Windows 鼠标侧键录音后 Esc 被卡住

English version: <https://github.com/oldcai/LazyTyper-releases/wiki/Windows-Esc-Stuck-After-Mouse-Button-Recording>

## 现象

在 Windows 上，用鼠标侧键触发录音并结束后，系统级 `Esc` 可能仍被捕获。旧版本中可能要再次按鼠标侧键并配合 `Esc`，才能让 `Esc` 恢复。

一个已确认环境是 Windows 11、LazyTyper `v1.8.8`、Logitech M585/M590 + Unifying Receiver、Logitech Options 9.40.86。

## 修复

升级到 Windows `v1.9.2-nightly.1` 或更高版本。修复会在正常结束和取消后正确释放快捷键 / hook 状态；原报告用户已确认升级后不再复现。

如果再次出现，请附上：

- Windows 与 LazyTyper 完整版本；
- 鼠标型号、接收器/连接方式和驱动软件；
- 是正常结束、取消，还是快速连续多轮后出现；
- 裸 `Esc` 是否在其他应用中也失效。

## 相关页面

- [录音过程中按 Esc 会发生什么？](What-Does-Esc-Do-During-Recording-ZH) — 录音进行中 `Esc` 的预期行为。
- [鼠标中键变成短按唤醒](Disable-Middle-Mouse-Short-Press-Wake-ZH) — 怎么关掉被藏起来的中键快捷键。这不是 Esc 被卡住。

## 来源

- [LazyTyper-releases issue #171](https://github.com/oldcai/LazyTyper-releases/issues/171)
