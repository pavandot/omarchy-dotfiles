# Look and Feel

## Status

✅ **Customized.** Last checked against Omarchy 4.5.0 (2026-11-12).

## File

`~/.config/hypr/looknfeel.lua`

## Changes from Default

Append both blocks to the end of Omarchy's default `looknfeel.lua`.

### 1. All windows fully opaque

Omarchy makes some windows slightly transparent: terminals, Nautilus, Omawrite and 1Password, tagged `transparent-window`. Force everything opaque:

```lua
-- Disable window transparency: make every app fully opaque (active and inactive).
o.window(".*", { opacity = "1 1" })
```

> **Note:** the live config still has the older form `o.window(".*", { tag = "-default-opacity", opacity = "1 1" })`. The `default-opacity` tag no longer exists in Omarchy, so that part does nothing; the `opacity = "1 1"` is what matters. Use the simpler form above on a fresh install.

### 2. macOS-like rounded corners

Omarchy's default is `rounding = 0`.

```lua
-- macOS-like rounded corners (~10px radius, squircle-style curve).
-- The Omarchy shell (menus, popups, notifications) mirrors decoration.rounding,
-- but only reads it at startup: run `omarchy restart shell` after changing it.
hl.config({
  decoration = {
    rounding = 10,
    rounding_power = 3.0,
  },
})
```

## How to Apply

```bash
hyprctl reload
hyprctl configerrors
omarchy restart shell   # so shell panels pick up the new rounding
```

## Rollback

```bash
omarchy refresh config hypr/looknfeel.lua
```

## References

- https://wiki.hypr.land/Configuring/Basics/Variables/#decoration
- Helpers: `o.window`, `o.transparent_window` in `/usr/share/omarchy/default/hypr/helpers.lua`
