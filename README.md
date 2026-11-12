# Omarchy Laptop Dotfiles

> **Machine:** Lenovo laptop (1920x1080, 14", BOE panel)
> **OS:** Omarchy (Arch Linux + Hyprland)
> **Last verified against:** Omarchy 4.5.0 (2026-11-12)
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
| [`customizations/monitors.md`](customizations/monitors.md) | Display scale 1.5x for the 14" 1080p panel | ✅ Customized |
| [`customizations/shell.md`](customizations/shell.md) | Clock format, world-clock cities | ✅ Customized |
| [`customizations/plugins.md`](customizations/plugins.md) | macOS-style polkit dialog; optional monitor presets | ✅ Customized |
| [`customizations/looknfeel.md`](customizations/looknfeel.md) | Opaque windows, rounded corners | ✅ Customized |
| [`customizations/input.md`](customizations/input.md) | Natural touchpad scrolling | ✅ Customized |
| [`customizations/themes.md`](customizations/themes.md) | Golden Gate theme, custom themes, owe wallpaper hook | ✅ Customized |
| [`customizations/bindings.md`](customizations/bindings.md) | Keybindings | ⬜ Default (placeholder) |
| [`customizations/autostart.md`](customizations/autostart.md) | Startup applications | ⬜ Default (placeholder) |

## No Longer Needed

Dropped after checking against Omarchy 4.5.0:

- **`GDK_SCALE = 1` override**: Omarchy's default `2` is correct for this panel (see `monitors.md`).
- **`pavan.notifications` clone**: Omarchy's rewritten notifications replace it.
- **`~/.config/omarchy/shell.toml` (`base-size = 12`)**: equals the default.
- **`"transparent": false` / `centerAnchor` in `shell.json`**: obsolete keys.

## Omarchy Reference

- [Omarchy docs](https://omarchy.org/)
- [Hyprland Wiki](https://wiki.hypr.land/)
- `omarchy commands`: list all available commands
- `omarchy refresh <component>`: reset to defaults (creates backup)

## License

Public domain. Use however you want.
