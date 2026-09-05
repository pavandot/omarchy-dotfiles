# Omarchy Laptop Dotfiles

> **Machine:** Lenovo laptop (1920x1080, 14", BOE panel)
> **OS:** Omarchy (Arch Linux + Hyprland)
> **Approach:** Markdown-driven, agent-friendly. No brittle scripts.

## Philosophy

Instead of storing shell scripts that go stale when Omarchy updates, this repo documents every customization in plain Markdown. On a fresh install, feed these files to an AI agent (like this one) and it will apply changes using the current Omarchy tooling and config paths.

## How to Use on Fresh Install

1. Install Omarchy on the new machine
2. Clone this repo: `git clone https://github.com/YOUR_USERNAME/omarchy-dotfiles.git`
3. Give the AI agent the files in `customizations/` and `install-guide.md`
4. The agent reads the intent, checks current defaults, and applies only the deltas

## Customizations

| File | What It Controls | Status |
|------|------------------|--------|
| [`customizations/monitors.md`](customizations/monitors.md) | Display scaling for 1920x1080 14" panel | ✅ Customized |
| [`customizations/shell.md`](customizations/shell.md) | Bar layout, clock format, idle timers | ✅ Customized |
| [`customizations/bindings.md`](customizations/bindings.md) | Keybindings | ⬜ Default (placeholder) |
| [`customizations/looknfeel.md`](customizations/looknfeel.md) | Window gaps, borders, animations | ⬜ Default (placeholder) |
| [`customizations/input.md`](customizations/input.md) | Keyboard, mouse, touchpad (natural scroll) | ✅ Customized |
| [`customizations/autostart.md`](customizations/autostart.md) | Startup applications | ⬜ Default (placeholder) |

## Omarchy Reference

- [Omarchy docs](https://omarchy.org/)
- [Hyprland Wiki](https://wiki.hypr.land/)
- `omarchy commands` — list all available commands
- `omarchy refresh <component>` — reset to defaults (creates backup)

## License

Public domain. Use however you want.
