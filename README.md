# Omarchy Laptop Dotfiles

> **Machine:** ASUS VivoBook 14 X421IAY (1920x1080, 14", BOE 0x07F6 panel, ELAN 04f3:0903 fingerprint reader)
> **OS:** Omarchy (Arch Linux + Hyprland)
> **Last verified against:** Omarchy 4.6.0 (2026-12-05)
> **Approach:** Markdown-driven, agent-friendly. No brittle scripts.

## Philosophy

Instead of storing shell scripts that go stale when Omarchy updates, this repo documents every customization in plain Markdown. On a fresh install, feed these files to an AI agent (like this one) and it will apply changes using the current Omarchy tooling and config paths.

Each file records only the **delta from Omarchy's defaults**, so new defaults are picked up automatically. The one exception is the polkit dialog: its custom UI is real code, so a reference snapshot lives in [`plugins/`](plugins/).

## How to Use on Fresh Install

1. Install Omarchy on the new machine
2. Clone this repo: `git clone https://github.com/pavandot/omarchy-dotfiles.git`
3. Give the AI agent the files in `customizations/` and `install-guide.md`
4. The agent reads the intent, checks current defaults, and applies only the deltas

## Customizations

| File | What It Controls | Status |
|------|------------------|--------|
| [`customizations/monitors.md`](customizations/monitors.md) | Display scale 1.5x for the 14" 1080p panel (persisted via 4.6 monitor settings) | ✅ Customized |
| [`customizations/shell.md`](customizations/shell.md) | Clock format, world-clock cities, dock hidden | ✅ Customized |
| [`customizations/plugins.md`](customizations/plugins.md) | macOS-style polkit dialog (rebased on Omarchy 4.6) | ✅ Customized |
| [`customizations/looknfeel.md`](customizations/looknfeel.md) | Opaque windows & theme corners via official 4.6 toggles | ✅ Customized |
| [`customizations/input.md`](customizations/input.md) | Natural touchpad scrolling | ✅ Customized |
| [`customizations/themes.md`](customizations/themes.md) | Golden Gate theme (and Cupertino) | ✅ Customized |
| [`customizations/bindings.md`](customizations/bindings.md) | Keybindings | ⬜ Default (placeholder) |
| [`customizations/autostart.md`](customizations/autostart.md) | Startup applications | ⬜ Default (placeholder) |

## Hardware Fix (External Repo)

- **ELAN `04f3:0903` fingerprint reader**: Uses custom [`libfprint-elan0903`](https://github.com/pavandot/libfprint-elan0903) built via [`omarchy-vivobook-setup`](https://github.com/pavandot/omarchy-vivobook-setup/tree/main/fixes/elan-0903-fingerprint). Starting in Omarchy 4.6, `omarchy setup security fingerprint` (including the new full-screen fingerprint panel) detects and preserves custom `libfprint` packages instead of overwriting them with `libfprint-git`.

## No Longer Needed (Now Supported Officially by Omarchy)

Dropped after checking against Omarchy 4.6.0:

- **`pavan.monitor` clone**: Omarchy 4.6 rebuilt `omarchy.monitor` with per-monitor brightness, scale, resolution, refresh rate, drag-and-snap display map, and per-physical-monitor persistence. Run `omarchy hyprland monitor scaling 1.5` instead.
- **`~/.config/hypr/looknfeel.lua` manual opacity & rounding overrides**: Replaced by official `omarchy hyprland window transparency opaque` and `omarchy hyprland corners theme` (keeps Golden Gate's 12px squircle corners).
- **`~/.config/hypr/monitors.lua` edits (`omarchy_monitor_scale`)**: Omarchy 4.6 stores per-monitor choices in `~/.local/state/omarchy/monitors/settings` via `omarchy hyprland monitor scaling`.
- **`~/.config/omarchy/hooks/theme-set.d/10-owe-sync`**: Omarchy 4.6 ships and drives `owe` natively during theme and wallpaper switches.
- **`icons.theme` (`Yaru-blue`) & `unlock.png`**: Omarchy 4.6 replaced Yaru with color-synced icon sets (*Appearance › Icons*) and replaced Plymouth with its own `colors.toml`-tinted boot splash and `greetd` login screen.

Dropped in Omarchy 4.5.0:

- **`GDK_SCALE = 1` override**: Omarchy's automatic `GDK_SCALE` handling matches the panel.
- **`pavan.notifications` clone**: Omarchy's rewritten notifications replace it.
- **`~/.config/omarchy/shell.toml` (`base-size = 12`)**: Equals the default.
- **`"transparent": false` / `centerAnchor` in `shell.json`**: Obsolete keys (`bar.background = "none"` is now the 4.6 default).

## Omarchy Reference

- [Omarchy docs](https://omarchy.org/)
- [Hyprland Wiki](https://wiki.hypr.land/)
- `omarchy commands`: list all available commands
- `omarchy refresh <component>`: reset to defaults (creates backup)

## License

Public domain. Use however you want.
