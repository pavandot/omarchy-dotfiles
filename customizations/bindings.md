# Keybindings

## Status

⬜ **No custom bindings yet.** Using Omarchy defaults.

## File

`~/.config/hypr/bindings.lua`

## How to Customize

```lua
-- Add a new binding
o.bind("SUPER + SHIFT + R", "SSH", "alacritty -e ssh your-server")

-- Rebind an existing key (must unbind first!)
hl.unbind("SUPER + F")
o.bind("SUPER + F", "File manager", { launch = "nautilus" })

-- Disable a default binding
hl.unbind("SUPER + SHIFT + B")
```

## Important Notes

- Always check existing bindings before rebinding: `omarchy menu keybindings --print`
- Must call `hl.unbind()` BEFORE `o.bind()` when overriding existing keys
- Hyprland auto-reloads on save; validate with `hyprctl reload && hyprctl configerrors`

## Rollback

```bash
omarchy refresh hyprland
```
