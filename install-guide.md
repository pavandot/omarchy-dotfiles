# Install Guide for AI Agent

> **Use this on a fresh Omarchy install.** Feed the `customizations/*.md` files to your AI agent and have it apply changes one by one.

## Pre-Flight Checks

Before applying any customization, the agent should:

1. **Verify Omarchy is installed** and note the version. The docs were last verified against 4.5.0; on a newer version, expect defaults to have moved:
   ```bash
   omarchy version
   ```

2. **Check current defaults** (to avoid overwriting newer/better defaults):
   ```bash
   ls /usr/share/omarchy/config/hypr/
   cat /usr/share/omarchy/config/hypr/monitors.lua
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

Check the display matches (`hyprctl monitors all`). If it's a different panel, adapt or skip. Change only `omarchy_monitor_scale`; don't touch `GDK_SCALE`.

```bash
hyprctl reload && hyprctl configerrors
hyprctl monitors | grep scale
```

### 2. Input and Look/Feel: `customizations/input.md`, `customizations/looknfeel.md`

Append the documented blocks to the end of the default files.

```bash
hyprctl reload && hyprctl configerrors
```

### 3. Shell / Bar: `customizations/shell.md`

Edit `~/.config/omarchy/shell.json`: clock format and world-clock cities. Hot-reloads on save.

### 4. Plugins: `customizations/plugins.md`

- Polkit dialog: `omarchy plugin clone omarchy.polkit`, then graft the UI from `plugins/pavan.polkit/` as described. Test with `pkexec true`.
- Monitor presets: optional; recommended to skip.

### 5. Themes: `customizations/themes.md`

Install the Golden Gate theme from its repo, install `owe` and its theme-set hook.

### 6. Placeholders

`bindings.md` and `autostart.md` are ⬜ defaults. Skip unless the user asks.

## Post-Install Validation

```bash
hyprctl configerrors                 # Hyprland config is error-free
omarchy restart shell                # picks up rounding + plugin changes
omarchy-shell shell listPlugins | jq -c '.[] | {id, enabled}'
journalctl --user -b | grep omarchy-shell | grep -i -E "error|warn"
```

Then visually confirm: display scale, clock format, rounded corners, polkit dialog.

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
| `omarchy refresh shell` | Reset shell.json to defaults |
| `omarchy restart shell` | Restart the Omarchy shell/bar |
| `omarchy plugin clone <id>` | Clone a built-in shell plugin for editing |
| `omarchy plugin remove <id> --yes` | Remove a clone and restore the built-in |
| `omarchy plugin validate <folder>` | Validate a plugin folder |
| `omarchy hook install <event> <script>` | Install an automation hook |
| `hyprctl reload` / `hyprctl configerrors` | Reload Hyprland / check for errors |
| `hyprctl monitors all` | List all monitors and modes |
