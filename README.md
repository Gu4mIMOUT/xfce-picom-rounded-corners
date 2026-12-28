# XFCE Picom Rounded Corners

![XFCE panel preview 1](panel-preview1.png)

A working `picom` configuration tested on **XFCE** for rounded corners (`corner-radius = 10`) with basic exclusions (`Conky`, `Plank`, `xfwm4`, `Xfce4-screenshooter`).

> **Note:** Shared as-is (untrimmed). Removing blocks like `blur-*`, opacities, or `wintypes` broke the setup in testing, so the full configuration is kept intact.

## Requirements
- A `picom` version/fork supporting `corner-radius` and `blur-method = "dual_kawase"`.
- **Disable XFCE's built-in compositor** (*Settings → Window Manager Tweaks → Compositor*).

## Installation & Usage
```bash
mkdir -p ~/.config/picom
cp picom.conf ~/.config/picom/picom.conf
pkill -x picom 2>/dev/null || true
picom --config ~/.config/picom/picom.conf -b
```

![XFCE panel preview 2](panel-preview2.png)
