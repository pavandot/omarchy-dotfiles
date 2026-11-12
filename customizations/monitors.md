# Display / Monitor Scaling

## Status

✅ **Customized.** Last checked against Omarchy 4.5.0 (2026-11-12).

## Intent

Set display scaling to **1.5x (150%)** for a 1920×1080 14" laptop panel. This matches the standard Windows scaling tier. Omarchy's default is `"auto"`, which doesn't pick 1.5 on a 1080p panel.

## Hardware Context

- **Panel:** 1920×1080 @ 60 Hz
- **Size:** ~14" (310×170 mm)
- **Output:** `eDP-1`
- **Make/Model:** BOE 0x07F6

## Rationale

| Scale | Effective UI Size | Notes |
|-------|-------------------|-------|
| auto | varies | Omarchy default; doesn't land on 1.5 here |
| 1.6 | Very large | Too big |
| **1.5** | **Medium** | **Chosen: matches Windows 150%** |
| 1.25 | Compact | Windows default for this panel |

### GDK_SCALE: leave at the default

Do **not** override `GDK_SCALE`. Omarchy's default is `2`, which is what this laptop uses.

`GDK_SCALE` only sizes X11/XWayland windows. Omarchy sets `xwayland.force_zero_scaling = true`, so those apps aren't stretched by the compositor and draw themselves at `GDK_SCALE` instead. Native Wayland GTK apps follow the monitor scale and ignore it. GTK only accepts whole numbers, so the nearest integer to 1.5 is used (Omarchy's default comment in `monitors.lua` recommends this).

An earlier version of this repo set `GDK_SCALE = 1`. That is no longer needed.

## File to Edit

`~/.config/hypr/monitors.lua`

## Change

In Omarchy's default `monitors.lua`, change only the scale value:

```lua
-- default: local omarchy_monitor_scale = "auto"
local omarchy_monitor_scale = 1.5
```

Leave the rest of the file (including `omarchy_gdk_scale = 2` and the `hl.monitor(...)` line) as Omarchy ships it.

## How to Apply

```bash
# Validate config
hyprctl reload
hyprctl configerrors

# Verify scale is applied
hyprctl monitors | grep scale
```

## Rollback

```bash
omarchy refresh config hypr/monitors.lua
```

## References

- Hyprland monitors docs: https://wiki.hypr.land/Configuring/Basics/Monitors/
- Check current monitors: `hyprctl monitors all`
