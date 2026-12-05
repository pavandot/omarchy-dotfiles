# Input (Keyboard, Mouse, Touchpad)

## Status

✅ **Customized.** Last checked against Omarchy 4.6.0 (2026-12-05).

## File

`~/.config/hypr/input.lua`

## Change from Default

Natural (inverted) touchpad scrolling. Append to the end of Omarchy's default `input.lua`:

```lua
-- Inverted / natural touchpad scrolling.
hl.config({
  input = {
    touchpad = {
      natural_scroll = true,
    },
  },
})
```

Everything else stays at Omarchy defaults.

> **Note (Omarchy 4.6):** Three- and four-finger touchpad gestures are now enabled by default (workspaces, agent console, Omarchy menu, move window, fullscreen). They work alongside `natural_scroll = true`. To disable default gestures, set `omarchy_default_gestures = false` in `~/.config/hypr/hyprland.lua`.

## Other Options (not applied, for reference)

```lua
hl.config({
  input = {
    kb_layout = "us,dk,eu",
    kb_options = "omarchy:shift_caps_compose,grp:alts_toggle",
    repeat_rate = 40,
    repeat_delay = 250,
    numlock_by_default = true,
    sensitivity = 0.35,       -- mouse, 0 = default
    accel_profile = "flat",   -- no mouse acceleration
    touchpad = {
      clickfinger_behavior = true,
      scroll_factor = 0.4,
      disable_while_typing = false,
      drag_3fg = 1,
    },
  },
})
```

## How to Apply

```bash
hyprctl reload
hyprctl configerrors
```

## Rollback

```bash
omarchy refresh config hypr/input.lua
```

## References

- https://wiki.hypr.land/Configuring/Basics/Variables/#input
