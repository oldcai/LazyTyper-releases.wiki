# 为什么 Windows 安全软件会把 LazyTyper 当成病毒？

English version: <https://github.com/oldcai/LazyTyper-releases/wiki/Why-Does-Windows-Security-Flag-LazyTyper>

有些 Windows 安全软件偶尔会拦截 LazyTyper 安装包或可执行文件。部分反馈可能属于 **误报 / 信誉问题**，但不能默认每条警报都是误报；应先核对具体检测名和受影响项目。下面有一条 Windows Defender 高危防护篡改检测，其原因和解决状态尚未确认。

## 先怎么处理

1. 先确认文件是不是来自 LazyTyper 官方 release 页面。
2. 看清楚到底是 **哪个安全产品** 在报，以及它给出的 **具体检测名**。
3. 再确认被拦的是：
   - 你手动下载的安装包
   - 软件内更新器下载下来的文件
   - 还是安装后的 `LazyTyper.exe`
4. 不要仅因文件来自官方 release，就恢复已隔离项目或添加排除项。对于高危或涉及防护篡改的检测，应保持 Defender 开启，并向安全厂商确认。

## 重要：Windows 11 上报告的 Defender 高危防护篡改检测

[公开 issue #137](https://github.com/oldcai/LazyTyper-releases/issues/137) 中的 Windows Security 保护历史截图显示：检测名 `VirTool:Win32/DefenderTamperingRestore`，严重级别为 **严重**，状态为 **已隔离**，时间为 2026-04-11；受影响项目显示为注册表值 `HKLM\Software\Policies\Microsoft\Windows Defender\Real-time Protection\DisableOAVProtection`。报告涉及 `v1.8.8-nightly.4`；另一张截图显示启动时提示缺少 `sherpa-onnx-c-api.dll`。

报告者后来关闭了 issue，但公开线程没有记录已确认的原因、误报结论或修复方案。这是值得调查的安全信号；截图本身既不能证明 LazyTyper 修改了该注册表值，也不能证明这是误报。不要根据本 FAQ 恢复已隔离项目或关闭防护；请保留 Defender 历史记录并向安全厂商确认。该历史报告不能代表当前 release 的状态。

## CrowdStrike Falcon EDR 报告（尚未解决）

在[公开 issue #23](https://github.com/oldcai/LazyTyper-releases/issues/23)中，CrowdStrike 截图显示安装后的 `LazyTyper.exe`（路径为 `\Device\HarddiskVolume3\Program Files\LazyTyper\LazyTyper.exe`）被拦截。截图显示该可执行文件的 SHA-256 为 `3f239baee509463196f65eadde55879e4c1a9cfbbe3ba91cdf70d18df816a7e2`。

报告列出的检测包括 `Parent Process Mismatch` / 可能的父进程 PID 欺骗、`Directory Traversal`、`Timestomping`，以及 `Remote Injection Target` / 进程注入。反馈未提供 LazyTyper 的准确版本和发布来源。这些检测属于安全产品信号，但单凭标签既不能证明存在恶意行为，也不能证明是误报。请保持安全防护开启，不要仅凭本 FAQ 恢复或排除被拦截的文件。

相关反馈：[火绒 #3](https://github.com/oldcai/LazyTyper-releases/issues/3)。

## 为什么会这样

这类误报通常和下面几类因素有关：
- 新发布的 Windows 二进制文件信誉还不够
- 安装包还没有建立足够的签名 / 信誉积累
- 更新器或打包方式触发了启发式检测
- 不同安全厂商的机器学习策略比较激进

## 如果还要继续反馈，最有用的信息是什么

请尽量补这几项：
- 软件版本号
- 安全产品名字（比如 Windows Defender、CrowdStrike、火绒）
- 具体检测名
- 被拦的是安装包、更新下载文件，还是安装后的 exe
- 如果方便，补一张截图或完整文件路径

## 说明

- 这个问题目前已经在主仓库按发布流程 / 安全信誉方向持续跟进。
- 多个厂商都报毒这件事本身有参考价值，但真正有用的是 **具体产品名 + 检测名**。
- 如果文件不是从官方页面下载的，不要信任那个文件。
