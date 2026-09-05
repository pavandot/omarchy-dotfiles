# Autostart Applications

## Status

⬜ **No custom autostart apps yet.** Using Omarchy defaults.

## File

`~/.config/hypr/autostart.lua`

## How to Add Startup Apps

```lua
-- Start a service on login
o.launch_on_start("my-service")

-- Start hyprsunset for night light (needs hyprsunset.conf profiles)
o.launch_on_start("hyprsunset")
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
