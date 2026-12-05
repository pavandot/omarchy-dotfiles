# Look and Feel

## Status

✅ **Customized (via official Omarchy 4.6 toggles — no `looknfeel.lua` edits needed).** Last checked against Omarchy 4.6.0 (2026-12-05).

## Changes from Default

Both look-and-feel customizations previously maintained in `~/.config/hypr/looknfeel.lua` now have official Omarchy toggles under *Appearance › Windows*:

### 1. All windows fully opaque

Omarchy makes some windows slightly transparent by default (tagged `transparent-window`). Use the built-in toggle instead of an `o.window(...)` rule in `looknfeel.lua`:

```bash
omarchy hyprland window transparency opaque
```

This enables `~/.local/state/omarchy/toggles/hypr/window-opaque.lua`.

### 2. Rounded corners

Keep window corners on `theme` so Golden Gate's 12px squircle corners apply cleanly (or use `rounded` for Omarchy's built-in 6px corners when using another theme):

```bash
omarchy hyprland corners theme
```

Leave `~/.config/hypr/looknfeel.lua` at Omarchy's default.

## How to Apply

```bash
omarchy hyprland window transparency opaque
omarchy hyprland corners theme
hyprctl reload && hyprctl configerrors
omarchy restart shell   # so shell panels pick up corner rounding
```

## Rollback

```bash
omarchy hyprland window transparency transparent
omarchy hyprland corners sharp
omarchy refresh config hypr/looknfeel.lua
```

## References

- `omarchy hyprland --help`
- Toggle definitions: `/usr/share/omarchy/default/hypr/toggles/`
