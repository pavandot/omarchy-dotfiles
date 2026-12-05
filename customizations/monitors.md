# Display / Monitor Scaling

## Status

✅ **Customized.** Last checked against Omarchy 4.6.0 (2026-12-05).

## Intent

Set display scaling to **1.5x (150%)** for a 1920×1080 14" laptop panel. This matches the standard Windows scaling tier. Omarchy's default is `"auto"`, and its rebuilt Display panel presets (`1`, `1.25`, `1.6`, `2`, `3`, `4`) don't include a `1.5` button, but the CLI accepts and persists any valid scale between `1` and `4`.

## Hardware Context

- **Panel:** 1920×1080 @ 60 Hz
- **Size:** ~14" (310×170 mm)
- **Output:** `eDP-1`
- **Make/Model:** `BOE 0x07F6`

## Rationale

| Scale | Effective UI Size | Notes |
|-------|-------------------|-------|
| auto | varies | Omarchy default; doesn't land on 1.5 here |
| 1.6 | Very large | Too big |
| **1.5** | **Medium** | **Chosen: matches Windows 150%** |
| 1.25 | Compact | Windows default for this panel |

### What changed in Omarchy 4.6

- **Per-physical-monitor persistence:** Omarchy 4.6 replaced `local omarchy_monitor_scale` in `~/.config/hypr/monitors.lua` with `~/.local/state/omarchy/monitors/settings`, keyed by monitor identity (`BOE 0x07F6`) instead of port name.
- **`GDK_SCALE`:** Leave at Omarchy's default. Omarchy sets `GDK_SCALE` automatically from the lowest active monitor scale (rounded to an integer).
- **Display panel (`omarchy.monitor`):** Rebuilt with per-monitor brightness, scale, resolution, refresh rate, and a drag-and-snap display map. Keep the built-in `omarchy.monitor` instead of cloning it (`pavan.monitor` has been retired).

## How to Apply

```bash
omarchy hyprland monitor scaling 1.5

# Verify scale is active and persisted
hyprctl monitors | grep scale
cat ~/.local/state/omarchy/monitors/settings
```

Leave `~/.config/hypr/monitors.lua` at Omarchy's default.

## Rollback

Pick another scale in the Display bar panel, or run:

```bash
omarchy hyprland monitor scaling 1.25
```

## References

- Hyprland monitors docs: https://wiki.hypr.land/Configuring/Basics/Monitors/
- Check current monitors: `hyprctl monitors all`
