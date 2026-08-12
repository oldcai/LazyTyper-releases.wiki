# Change Local Model Storage Path

If local ASR models are filling the system drive, newer LazyTyper builds let you move the local model storage directory to another disk.

## When this applies

- The Windows `C:` drive or system disk is running out of space.
- Downloaded local models such as Qwen3-ASR, FunASR, or SenseVoice should live on another drive.
- You want LazyTyper to migrate the existing `local-models` directory.

## Steps

1. Upgrade to a recent LazyTyper build; older `v1.8.8` builds may not expose this setting yet.
2. Open **Settings → Data & Privacy**.
3. Find **Model Storage / Model Storage Path**.
4. Choose a new folder, for example `D:\LazyTyperModels` on Windows.
5. After migration completes, restart LazyTyper and test local model download / loading again.

## Notes

- This setting controls local model storage, not the application install directory.
- The main app-data directory may still be created on the system drive for settings, logs, and other app data. That is expected; check whether the large model files themselves remain under the old `local-models` directory.
- LazyTyper may reject a target directory if it is not writable or already contains unrelated files, to avoid overwriting user data.
- If models still download to the old path after changing the setting, reply with the LazyTyper version, OS, chosen path, and a screenshot.

## Related

- 中文: [修改本地模型存储路径](https://github.com/oldcai/LazyTyper-releases/wiki/Change-Local-Model-Storage-Path-ZH)
- Sources: [LazyTyper-releases#143](https://github.com/oldcai/LazyTyper-releases/issues/143), [#213](https://github.com/oldcai/LazyTyper-releases/issues/213)
