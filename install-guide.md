# Install Guide for AI Agent

> **Use this on a fresh Omarchy install.** Feed the `customizations/*.md` files to your AI agent and have it apply changes one by one.

## Pre-Flight Checks

Before applying any customization, the agent should:

1. **Verify Omarchy is installed:**
   ```bash
   omarchy version
   ```

2. **Check current defaults** (to avoid overwriting newer/better defaults):
   ```bash
   # Read Omarchy's default configs
   cat /usr/share/omarchy/config/hypr/monitors.lua
   cat /usr/share/omarchy/config/omarchy/shell.json
   ```

3. **Back up existing user configs:**
   ```bash
   cp ~/.config/hypr/monitors.lua ~/.config/hypr/monitors.lua.bak.$(date +%s)
   cp ~/.config/omarchy/shell.json ~/.config/omarchy/shell.json.bak.$(date +%s)
   ```

## Apply Customizations

### 1. Display Scaling

**Read:** `customizations/monitors.md`

**Check:** Does the new machine have the same display? Run `hyprctl monitors all` and compare resolution, physical size, and model.

**Apply:** Edit `~/.config/hypr/monitors.lua` with the scaling values from the markdown. If the display is different (e.g., external monitor), the agent should adapt or skip.

**Validate:**
```bash
hyprctl reload
hyprctl configerrors
hyprctl monitors | grep scale
```

### 2. Shell / Bar

**Read:** `customizations/shell.md`

**Check:** Does the current `shell.json` already have the same or better defaults? Compare with `/usr/share/omarchy/config/omarchy/shell.json`.

**Apply:** Edit `~/.config/omarchy/shell.json` with the clock format change.

**Validate:** The shell hot-reloads on save. If not, run `omarchy restart shell`.

### 3. Other Customizations

For `bindings.md`, `looknfeel.md`, `input.md`, `autostart.md`:

- If the status is ⬜ (default/placeholder), **skip** unless the user explicitly wants those changes.
- If the user has added content, apply using the same pattern: read → backup → edit → validate.

## Post-Install Validation

After all changes:

```bash
# Check Hyprland config is error-free
hyprctl configerrors

# Restart components if needed
omarchy restart shell

# Verify visual changes (display scale, clock format, etc.)
```

## Adding New Customizations

When you make new customizations on your laptop:

1. Edit the relevant `customizations/*.md` file
2. Change the status from ⬜ to ✅
3. Document the **intent**, **file**, **snippet**, and **how to apply**
4. Commit and push

## Omarchy Commands Reference

| Command | Purpose |
|---------|---------|
| `omarchy refresh hyprland` | Reset all Hyprland Lua configs to defaults |
| `omarchy refresh shell` | Reset shell.json to defaults |
| `omarchy restart shell` | Restart the Omarchy shell/bar |
| `omarchy restart terminal` | Reload terminal configs |
| `hyprctl reload` | Reload Hyprland config |
| `hyprctl configerrors` | Check for config errors |
| `hyprctl monitors all` | List all monitors and modes |
