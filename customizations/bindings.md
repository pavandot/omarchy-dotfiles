# Keybindings

## Status

⬜ **No custom bindings yet.** Using Omarchy defaults.

## File

`~/.config/hypr/bindings.lua`

## How to Customize

```lua
-- Add a new binding
o.bind("SUPER + SHIFT + R", "SSH", "alacritty -e ssh your-server")
o.bind("SUPER + B", "Browser", { launch = "google-chrome-stable" }) -- wraps with uwsm-app
o.bind("SUPER + M", "Theme menu", { menu = "theme" })               -- open an Omarchy menu route
o.bind("SUPER + N", "Network", { panel = "omarchy.network" })       -- toggle a shell panel

-- Replace an existing binding (same arguments as o.bind)
o.rebind("SUPER + F", "File manager", { launch = "folio" })

-- Remove a default binding without replacing it
hl.unbind("SUPER + SHIFT + B")
```

## Important Notes

- Check existing bindings first: `omarchy menu keybindings --print`
- Use `o.rebind(...)` to replace a key. The old `hl.unbind()` + `o.bind()` pattern is no longer needed.
- Prefer `{ menu = ... }` / `{ panel = ... }` over shelling out to `omarchy-menu toggle ...` or `omarchy-shell shell toggle ...`
- Hyprland auto-reloads on save; validate with `hyprctl reload && hyprctl configerrors`

## Rollback

```bash
omarchy refresh config hypr/bindings.lua
```
