# Linux 发布包文件名区分大小写

English: [Linux release package filenames are case-sensitive](Linux-Release-Asset-Filenames)

## 症状

照抄 `sudo dpkg -i lazytyper_*.deb` 之类的安装命令后，可能提示“找不到文件”，即使 DEB 已经下载。这是因为 shell 通配符没有匹配到实际文件名中的大写字母，例如发布附件名是 `LazyTyper_1.9.2_amd64.deb`。

## 原因

常见 Linux 文件系统上的 shell 文件名匹配区分大小写。`lazytyper_*.deb` 和 `LazyTyper_*.deb` 是不同的模式；RPM 附件也以 `LazyTyper-` 开头，而不是 `lazytyper-`。

## 修复：使用发布附件的准确文件名

公开 Linux [`v1.9.2` 版本](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.2-linux)的附件包括：

- DEB：`LazyTyper_1.9.2_amd64.deb`
- RPM：`LazyTyper-1.9.2-1.x86_64.rpm`
- Tarball：`LazyTyper-1.9.2-linux-x64.tar.gz`

在已下载安装包所在目录中，使用准确的大小写：

```bash
sudo dpkg -i ./LazyTyper_1.9.2_amd64.deb
sudo apt-get install -f
```

Fedora/RHEL 系统可用：

```bash
sudo dnf install ./LazyTyper-1.9.2-1.x86_64.rpm
```

其他版本请从对应 release 的附件列表复制文件名，不要猜测名称或版本号。若使用通配符，也要保留附件的大小写（例如 `LazyTyper_*.deb` 或 `LazyTyper-*.rpm`）。

## 发布说明状态

公开 issue #99 指出，Linux DEB/RPM 安装说明中的小写文件名模式无法匹配实际发布的附件名。此前修正过旧版说明后，后续稳定版 `v1.9.2-linux` 又出现了小写模式；现已将命令更正为上面列出的准确附件名。当前说明与可下载文件一致。

## 相关页面

- [Linux tar.gz 缺少本地模型 worker](Linux-Tarball-Missing-Local-Model-Workers-ZH) — 这是另一类打包问题；旧版 tarball 即使文件名正确，也可能缺少 worker 可执行文件。

## 来源

- [LazyTyper-releases issue #99](https://github.com/oldcai/LazyTyper-releases/issues/99)
