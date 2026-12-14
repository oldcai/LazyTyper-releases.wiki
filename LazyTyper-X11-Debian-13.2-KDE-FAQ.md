# LazyTyper on X11 Debian 13.2 KDE - FAQ

This page documents known issues and solutions when running LazyTyper on Debian 13.2 with KDE Plasma desktop under X11.

## System Environment

| Item | Value |
|------|-------|
| Distro | Debian 13.2 |
| Kernel | `6.12.57+deb13-amd64` |
| Display Protocol | X11 |
| Desktop | KDE Plasma |
| Audio Backend | PulseAudio (PipeWire 1.4.2) |
| GPU | NVIDIA GeForce RTX 4070 |

---

## Issue 1: GPU Rendering Conflict (White Screen)

**Symptom**: After launch, the app window shows a blank white screen and cannot be interacted with.

**Log**: `GBM-DRV error: nv_common_gbm_create_device failed`

**Cause**: WebKit's rendering layer conflicts with NVIDIA driver's GBM buffer allocation.

**Solution**: Launch LazyTyper with the following environment variable:

```bash
export WEBKIT_DISABLE_COMPOSITING_MODE=1
```

You can add this to your shell profile (`~/.bashrc` / `~/.zshrc`) or create a wrapper script to make it permanent.

This GBM workaround is only for that Debian / KDE / NVIDIA setup. A macOS Apple Silicon white screen with WebKit navigation timeouts is a different report; the reporter confirmed that symptom was gone on public macOS v1.9.4. See [macOS window stays white after launch](https://github.com/oldcai/LazyTyper-releases/wiki/macOS-White-Screen-After-Launch).

---

## Issue 2: Audio Engine Crash During Recording

**Symptom**: The app crashes with a core dump when recording starts.

**Log**:
```
Sample format 'f32' is not supported by hardware
→ followed by: there is no reactor running
```

**Cause**: LazyTyper requests `f32` audio format at the ALSA physical layer, which is rejected by the hardware sound card (ALC897). The error handling then triggers a panic in the `cpal_alsa_in` non-async thread.

**Additional Issue**: If `~/.local/share/com.lazytyper.desktop/device_priorities.json` sets the physical sound card as preferred, LazyTyper enters an initialization loop on startup.

**Solution**:

1. Install ALSA plugins for format conversion:
   ```bash
   sudo apt install libasound2-plugins
   ```
2. Edit `~/.local/share/com.lazytyper.desktop/device_priorities.json` and set `pulseaudio_sound_server` to the highest priority

---

## Issue 3: Text Injection Not Working in Terminal

**Symptom**: Speech recognition succeeds (correct text appears in logs), but text is not typed/pasted into terminal windows.

**Log**: `[LinuxTerminal] xdotool not available`

**Cause**:
1. Missing `xdotool` dependency - simulated keystrokes fail without it
2. LazyTyper sends `Ctrl+V` to paste, but most Linux terminals (KDE Konsole, etc.) use `Ctrl+Shift+V` instead

**Solution**:

```bash
sudo apt install xdotool xclip
```

For cross-distribution guidance, including the confirmed Ubuntu 26.04 `Ctrl+Shift+V` workaround, see [Linux terminal: recognition succeeds but text is not inserted](https://github.com/oldcai/LazyTyper-releases/wiki/Linux-Terminal-Text-Insertion).

---

*Contributor: 炳金*
