# XFCE Picom Rounded Corners

<p align="center">
  <img src="https://img.shields.io/badge/Optimized%20For-Linux%20Rice-2496ED?style=for-the-badge&logo=linux&logoColor=white" alt="Linux">
</p>

![XFCE panel preview 1](panel-preview1.png)

A working `picom` configuration tested on **XFCE** for rounded corners (`corner-radius = 10`) with exclusions for `Conky`, `Plank`, `xfwm4`, and `Xfce4-screenshooter`.

> **Note:** Shared as-is (untrimmed). Removing blocks like `blur-*`, opacities, or `wintypes` broke this setup during testing, so the full configuration is kept intact.

## Requirements
- A `picom` build/fork that supports `corner-radius` and `blur-method = "dual_kawase"` (GLX backend).
- **Disable XFCE's built-in compositor** (*Settings -> Window Manager Tweaks -> Compositor*).

## Installation & Usage
```bash
mkdir -p ~/.config/picom
cp picom.conf ~/.config/picom/picom.conf
pkill -x picom 2>/dev/null || true
picom --config ~/.config/picom/picom.conf -b
```

## Autostart on XFCE
`picom` does not start automatically on login just by placing the config file. To make it start with your session:

1. Make sure XFCE's built-in compositor is **disabled** (*Settings → Window Manager Tweaks → Compositor*).
2. Open **Settings → Session and Startup → Application Autostart**.
3. Click **Add** and fill in:
   - **Name:** `picom`
   - **Command:** `picom --config ~/.config/picom/picom.conf -b`
4. Log out and log back in (or run `pgrep -a picom` to verify it is running).


![XFCE panel preview 2](panel-preview2.png)
