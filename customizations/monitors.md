# Display / Monitor Scaling

## Intent

Set display scaling to **1.5x (150%)** for a 1920×1080 14" laptop panel. This matches the standard Windows scaling tier and is more comfortable than the Omarchy default (which was 1.6x with GDK_SCALE=2).

## Hardware Context

- **Panel:** 1920×1080 @ 60 Hz
- **Size:** ~14" (310×170 mm)
- **Output:** `eDP-1`
- **Make/Model:** BOE 0x07F6

## Rationale

| Scale | GDK_SCALE | Effective UI Size | Notes |
|-------|-----------|-------------------|-------|
| 1.6 | 2 | Very large | Original setting; too big |
| **1.5** | **1** | **Medium** | **Chosen: matches Windows 150%** |
| 1.25 | 1 | Compact | Windows default for this panel |

`GDK_SCALE` is kept at `1` because fractional scaling in Hyprland handles GTK apps well at 1.5x without needing integer-only GDK scaling.

## File to Edit

`~/.config/hypr/monitors.lua`

## Config Snippet

```lua
local omarchy_gdk_scale = 1
local omarchy_monitor_scale = 1.5

hl.env("GDK_SCALE", tostring(omarchy_gdk_scale))
hl.monitor({ output = "", mode = "preferred", position = "auto", scale = omarchy_monitor_scale })
```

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
omarchy refresh hyprland
```

This restores all Hyprland Lua configs from Omarchy defaults.

## References

- Hyprland monitors docs: https://wiki.hypr.land/Configuring/Basics/Monitors/
- Check current monitors: `hyprctl monitors all`
