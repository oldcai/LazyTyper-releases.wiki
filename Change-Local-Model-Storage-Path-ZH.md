# 修改本地模型存储路径

如果本地 ASR 模型占用 C 盘 / 系统盘空间，可以在新版 LazyTyper 里把本地模型目录改到其它磁盘。

## 适用场景

- Windows C 盘空间不足。
- 下载 Qwen3-ASR / FunASR / SenseVoice 等本地模型后，想把模型放到 D 盘或其它大容量磁盘。
- 需要迁移已经下载过的 `local-models` 目录。

## 操作步骤

1. 先升级到较新的 LazyTyper 版本；旧的 `v1.8.8` 包里可能还没有这个设置入口。
2. 打开 **设置 → Data & Privacy / 数据与隐私**。
3. 找到 **Model Storage / 模型存储路径**。
4. 选择新的目录，例如 `D:\LazyTyperModels`。
5. 迁移完成后，重启 LazyTyper 再测试本地模型下载 / 加载。

## 注意

- 这是“本地模型存储路径”，不等同于应用安装目录。
- 即使模型已迁到 D 盘，系统盘上的应用数据根目录仍可能为了保存设置、日志和其它数据而继续存在；这属于正常情况。请检查旧路径的 `local-models` 下面是否仍有大体积模型文件，而不是只看 `com.lazytyper.desktop` 根目录是否存在。
- 如果选择的目标目录不可写，或者目标目录里已有不相关文件，LazyTyper 可能会拒绝迁移以避免覆盖用户数据。
- 如果迁移后模型仍然下载到旧位置，请在 issue 里补充 LazyTyper 版本号、系统、你设置的新路径，以及截图。

## Related

- English: [Change Local Model Storage Path](https://github.com/oldcai/LazyTyper-releases/wiki/Change-Local-Model-Storage-Path)
- Sources: [LazyTyper-releases#143](https://github.com/oldcai/LazyTyper-releases/issues/143), [#213](https://github.com/oldcai/LazyTyper-releases/issues/213)
- Related feature request: [Portable / no-install package with colocated data and models](https://github.com/oldcai/LazyTyper-releases/wiki/Portable-LazyTyper-ZH)（如果页面不存在，以主仓库便携版需求为准）
