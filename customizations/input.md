# Input (Keyboard, Mouse, Touchpad)

## Status

✅ **Customized** — inverted (natural) touchpad scrolling enabled.

## Intent

Enable inverted / natural touchpad scrolling (two-finger swipe up shows content above, like macOS). Omarchy default is `natural_scroll = false`.

## File to Edit

`~/.config/hypr/input.lua`

## Config Snippet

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

## Common Customizations

```lua
hl.config({
  input = {
    -- Multiple keyboard layouts
    kb_layout = "us,dk,eu",
    kb_options = "compose:caps,shift:both_capslock_cancel,grp:alts_toggle",

    -- Keyboard repeat speed
    repeat_rate = 40,
    repeat_delay = 250,

    -- Numlock on by default
    numlock_by_default = true,

    -- Mouse sensitivity (0 = default)
    sensitivity = 0.35,

    -- Disable mouse acceleration
    accel_profile = "flat",

    touchpad = {
      -- Natural (inverse) scrolling
      natural_scroll = true,

      -- Two-finger right-click
      clickfinger_behavior = true,

      -- Scroll speed
      scroll_factor = 0.4,

      -- Keep touchpad active while typing
      disable_while_typing = false,

      -- Three-finger drag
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
omarchy refresh hyprland
```

## References

- https://wiki.hypr.land/Configuring/Basics/Variables/#input
