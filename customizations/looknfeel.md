# Look and Feel

## Status

⬜ **No custom look/feel yet.** Using Omarchy defaults.

## File

`~/.config/hypr/looknfeel.lua`

## Common Customizations

```lua
-- Gaps and borders
hl.config({
  general = {
    gaps_in = 5,
    gaps_out = 10,
    border_size = 2,
  },
})

-- Rounded corners
hl.config({
  decoration = {
    rounding = 8,
    dim_inactive = true,
    dim_strength = 0.15,
  },
})

-- Disable animations
hl.config({
  animations = {
    enabled = false,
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

- https://wiki.hypr.land/Configuring/Basics/Variables/#general
- https://wiki.hypr.land/Configuring/Basics/Variables/#decoration
- https://wiki.hypr.land/Configuring/Basics/Variables/#animations
