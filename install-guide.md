# Install Guide for AI Agent

> **Use this on a fresh Omarchy install.** Feed the `customizations/*.md` files to your AI agent and have it apply changes one by one.

## Pre-Flight Checks

Before applying any customization, the agent should:

1. **Verify Omarchy is installed** and note the version. The docs were last verified against 4.6.0; on a newer version, expect defaults to have moved:
   ```bash
   omarchy version
   ```

2. **Check current defaults** (to avoid overwriting newer/better defaults):
   ```bash
   ls /usr/share/omarchy/config/hypr/
   cat /usr/share/omarchy/config/omarchy/shell.json
   ```

3. **Back up existing user configs:**
   ```bash
   ts=$(date +%s)
   for f in monitors input looknfeel; do cp ~/.config/hypr/$f.lua ~/.config/hypr/$f.lua.bak.$ts; done
   cp ~/.config/omarchy/shell.json ~/.config/omarchy/shell.json.bak.$ts
   ```

## Apply Customizations

Pattern for every file: **read → compare with default → backup → edit → validate.** If a documented change now matches Omarchy's default, skip it and note that in the doc.

### 1. Display Scaling: `customizations/monitors.md`

Check the display matches (`hyprctl monitors all`). If it's a 14" 1080p panel, set and persist 1.5x using Omarchy 4.6's CLI (do not edit `monitors.lua` or `GDK_SCALE`):

```bash
omarchy hyprland monitor scaling 1.5
hyprctl monitors | grep scale
cat ~/.local/state/omarchy/monitors/settings
```

### 2. Input & Look/Feel: `customizations/input.md`, `customizations/looknfeel.md`

- Append `natural_scroll = true` to `~/.config/hypr/input.lua`.
- Apply opaque windows and theme corners via official Omarchy 4.6 toggles (no `looknfeel.lua` edits needed):

```bash
omarchy hyprland window transparency opaque
omarchy hyprland corners theme
hyprctl reload && hyprctl configerrors
```

### 3. Shell / Bar / Dock: `customizations/shell.md`

Edit `~/.config/omarchy/shell.json` (or use `omarchy bar` / `omarchy dock`):
- Clock format (`omarchy.clock`): `ddd d MMM h:mm AP`
- World clock cities (`omarchy.elsewhen`)
- Dock visibility: `hidden` (`omarchy dock visibility hidden`)
- Keep `bar.background` at Omarchy 4.6's default `"none"` and keep all default 4.6 right-side widgets (`omarchy.camera`, `omarchy.mv7plus`, `omarchy.monitor`, etc.).

### 4. Theme: `customizations/themes.md`

Install and apply [Golden Gate](https://github.com/pavandot/omarchy-golden-gate-theme):

```bash
omarchy theme install https://github.com/pavandot/omarchy-golden-gate-theme
~/.config/omarchy/themes/golden-gate/extras/install-glass.sh
omarchy theme set golden-gate
```

### 5. Plugins: `customizations/plugins.md`

Only `pavan.polkit` is cloned now (`pavan.monitor` was retired in favor of Omarchy 4.6's rebuilt display panel):

```bash
omarchy plugin clone omarchy.polkit
```

Then compare the fresh clone against `plugins/pavan.polkit/` in this repo before porting the macOS Touch ID UI, so newer Omarchy backend features (`expect`, `requester.py`, `unlockDrive`, etc.) are preserved. Validate with:

```bash
omarchy plugin validate ~/.config/omarchy/plugins/pavan.polkit
```

### 6. Hardware Fix (if ELAN `04f3:0903` present)

Check `lsusb | grep 04f3:0903`. If present, build and install `libfprint-elan0903` from [omarchy-vivobook-setup](https://github.com/pavandot/omarchy-vivobook-setup/tree/main/fixes/elan-0903-fingerprint), then enroll via Omarchy 4.6's built-in `omarchy setup security fingerprint` (4.6 preserves custom `libfprint` packages automatically).

### 7. Placeholders

`bindings.md` and `autostart.md` are ⬜ defaults. Skip unless the user asks.

## Post-Install Validation

```bash
hyprctl configerrors                 # Hyprland config is error-free
omarchy restart shell                # picks up rounding + plugin changes
omarchy-shell shell listPlugins | jq -c '.[] | {id, enabled}'
journalctl --user -b | grep omarchy-shell | grep -i -E "error|warn"
```

Then visually confirm: display scale (`1.5`), clock format, rounded corners, and polkit dialog.

## Adding New Customizations

When you make new customizations on your laptop:

1. Edit the relevant `customizations/*.md` file
2. Change the status from ⬜ to ✅
3. Document the **intent**, **file**, **delta from default**, and **how to apply**
4. Commit and push

## Omarchy Commands Reference

| Command | Purpose |
|---------|---------|
| `omarchy refresh config <path>` | Reset one file under `~/.config/` to default |
| `omarchy refresh hyprland` | Reset all Hyprland Lua configs to defaults |
| `omarchy refresh shell` | Reset `shell.json` to defaults |
| `omarchy restart shell` | Restart the Omarchy shell/bar |
| `omarchy hyprland monitor scaling <scale>` | Set & persist per-monitor display scale |
| `omarchy hyprland window transparency <mode>` | Set `opaque`, `transparent`, or `glassy` |
| `omarchy hyprland corners <mode>` | Set `theme`, `sharp`, or `rounded` |
| `omarchy plugin clone <id>` | Clone a built-in shell plugin for editing |
| `omarchy plugin remove <id> --yes` | Remove a clone and restore the built-in |
| `omarchy plugin validate <folder>` | Validate a plugin folder |
| `omarchy hook install <event> <script>` | Install an automation hook |
| `hyprctl reload` / `hyprctl configerrors` | Reload Hyprland / check for errors |
| `hyprctl monitors all` | List all monitors and modes |
