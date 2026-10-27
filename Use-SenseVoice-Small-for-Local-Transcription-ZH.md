# 在 LazyTyper 中使用 SenseVoice Small 进行本地转录

**English:** [Use SenseVoice Small for local transcription](https://github.com/oldcai/LazyTyper-releases/wiki/Use-SenseVoice-Small-for-Local-Transcription)

## 现象

想使用更小的 SenseVoice Small 量化模型（反馈者估计约 300 MB），或者手动替换模型文件后 LazyTyper 无法加载模型。

## 当前可用方案

LazyTyper 已内置标准版 **SenseVoice Small** 本地转录模型。请通过应用内的本地模型下载和切换流程使用，不要手动替换模型目录中的文件。

维护者说明，模型文件、对应的 manifest 和运行时校验必须匹配。只替换其中一个文件不是受支持的安装方式，可能导致模型无法加载。

## 量化 / 低内存版本

量化版 SenseVoice Small 是一个单独的模型选项，不是现有模型的可直接替换文件。公开反馈帖没有确认所请求的低内存版本已经发布，也没有给出发布时间。请以公开 Release 说明中的明确更新为准；不能根据第三方模型文件或标准版 SenseVoice 已存在，就推断应用已支持量化版。

## 平台与发布状态

反馈没有说明操作系统或硬件，因此无法据此确认特定平台的兼容性或实际内存占用。公开稳定版 [v1.9.2](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.2) 和 [v1.9.3-nightly.0](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.3-nightly.0) 说明支持本地转录，但没有列出量化版 SenseVoice。引用的反馈帖与这两份 Release 说明均未确认该变体已发布或提供 ETA。

如果只是需要把模型移出空间不足的磁盘，可参阅[修改本地模型存储路径](https://github.com/oldcai/LazyTyper-releases/wiki/Change-Local-Model-Storage-Path-ZH)。更改路径只会移动文件，不会减小模型体积或运行时内存占用。

## 相关页面

- [修改本地模型存储路径](https://github.com/oldcai/LazyTyper-releases/wiki/Change-Local-Model-Storage-Path-ZH) — 存储位置与模型量化是不同问题。
- [English: Use SenseVoice Small for local transcription](https://github.com/oldcai/LazyTyper-releases/wiki/Use-SenseVoice-Small-for-Local-Transcription)

## 来源

- [LazyTyper-releases issue #139](https://github.com/oldcai/LazyTyper-releases/issues/139) — 维护者说明标准版 SenseVoice Small 已支持本地使用，并不支持手动替换模型文件；反馈者随后询问的是低内存量化版。
- [LazyTyper v1.9.2 Release 说明](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.2)
- [LazyTyper v1.9.3-nightly.0 Release 说明](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.3-nightly.0)
