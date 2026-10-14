# Linux release package filenames are case-sensitive

中文说明：[Linux 发布包文件名区分大小写](Linux-Release-Asset-Filenames-ZH)

## Symptom

A copied install command such as `sudo dpkg -i lazytyper_*.deb` can fail with “file not found” even though the DEB was downloaded. The shell wildcard does not match when the published filename uses uppercase letters, such as `LazyTyper_1.9.2_amd64.deb`.

## Cause

Linux shell filename matching is case-sensitive on common filesystems. `lazytyper_*.deb` and `LazyTyper_*.deb` are different patterns; likewise, the RPM assets begin with `LazyTyper-`, not `lazytyper-`.

## Fix: use the exact published asset name

For the public Linux [`v1.9.2` release](https://github.com/oldcai/LazyTyper-releases/releases/tag/v1.9.2-linux), the assets include:

- DEB: `LazyTyper_1.9.2_amd64.deb`
- RPM: `LazyTyper-1.9.2-1.x86_64.rpm`
- Tarball: `LazyTyper-1.9.2-linux-x64.tar.gz`

From the directory containing the downloaded package, use its exact case:

```bash
sudo dpkg -i ./LazyTyper_1.9.2_amd64.deb
sudo apt-get install -f
```

For Fedora/RHEL-based systems:

```bash
sudo dnf install ./LazyTyper-1.9.2-1.x86_64.rpm
```

For another release, copy the filename from that release's asset list rather than assuming names or version numbers. If using a wildcard, preserve the asset's capitalization (for example, `LazyTyper_*.deb` or `LazyTyper-*.rpm`).

## Release-note status

Public issue #99 identified lowercase DEB/RPM install patterns that did not match the published Linux asset names. After the earlier release-note correction, the later stable `v1.9.2-linux` notes again contained lowercase patterns; those commands have now been corrected to the exact asset names listed above. The current instructions therefore match the downloadable files.

## Related

- [Linux tar.gz missing local-model worker binaries](Linux-Tarball-Missing-Local-Model-Workers) — a separate packaging issue; the filename may match even when an older tarball lacks worker executables.

## Source

- [LazyTyper-releases issue #99](https://github.com/oldcai/LazyTyper-releases/issues/99)
