# Shell Plugins

## Status

✅ **Customized.** Last checked against Omarchy 4.6.0 (2026-12-05).

## Overview

| Plugin | Replaces | Keep? | Why |
|--------|----------|-------|-----|
| `pavan.polkit` | `omarchy.polkit` | ✅ Yes | macOS Touch ID-style password dialog (rebased on 4.6 with agent icons, `expect` reasons, and drive unlock) |
| ~~`pavan.monitor`~~ | `omarchy.monitor` (bar) | ❌ Removed 2026-12-05 | Omarchy 4.6 completely rebuilt `omarchy.monitor` (display map, per-monitor settings); `omarchy hyprland monitor scaling 1.5` persists 1.5x natively |
| ~~`pavan.notifications`~~ | `omarchy.notifications` | ❌ Removed 2026-11-12 | Omarchy's rewritten notifications replace it |

Clones live in `~/.config/omarchy/plugins/<id>/` and hot-reload on save.

## `pavan.polkit`

A clone of `omarchy.polkit` that redesigns the authentication prompt as a macOS Touch ID sheet while keeping **all** of Omarchy 4.6's backend features:

- `ShellIpc` target `"omarchy.polkit"` supporting both `expect(program, label)` (caller-provided human-readable reason) and `unlockDrive(device, label)` (encrypted drive passphrase card)
- Agent attribution via `requester.py`: shows the coding agent's SVG icon (Claude, Codex, Antigravity, etc.) in the top badge and names the agent in the heading, falling back to the padlock icon
- Shows the `pkexec` command line in dimmer monospace beneath the title
- Immediate `dismissed` teardown (no 300ms exclusive grab linger)
- Fingerprint mode (`fingerprintMode`): pink-red Touch ID glyph (`#ff375f`) with halo + Cancel button
- Password/passphrase mode: rounded macOS input field with blue focus ring + Cancel / OK buttons
- Live-watches `/etc/pam.d/polkit-1` and lid state (`omarchy-hw-laptop-closed`)

A reference copy verified against Omarchy 4.6.0 lives in [`../plugins/pavan.polkit/`](../plugins/pavan.polkit/).

### Installing on a fresh machine

```bash
# 1. Clone from the current installed Omarchy first (updates shell.json cleanly)
omarchy plugin clone omarchy.polkit

# 2. Check whether /usr/share/omarchy/shell/plugins/polkit/ changed since 4.6.0
diff -u /usr/share/omarchy/shell/plugins/polkit/PolkitModel.js plugins/pavan.polkit/PolkitModel.js

# 3. Copy the customized files into the clone (if PolkitModel.js changed, rebase first)
cp plugins/pavan.polkit/PolkitAgent.qml ~/.config/omarchy/plugins/pavan.polkit/
cp /usr/share/omarchy/shell/plugins/polkit/PolkitModel.js ~/.config/omarchy/plugins/pavan.polkit/

# 4. Validate and restart the shell
omarchy plugin validate ~/.config/omarchy/plugins/pavan.polkit
omarchy restart shell
```

### Rollback

```bash
omarchy plugin remove pavan.polkit --yes
```
