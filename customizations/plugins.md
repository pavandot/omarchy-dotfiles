# Shell Plugins

## Status

✅ **Customized.** Last checked against Omarchy 4.5.0 (2026-11-12).

## Overview

| Plugin | Replaces | Keep? | Why |
|--------|----------|-------|-----|
| `pavan.polkit` | `omarchy.polkit` | ✅ Yes | macOS Touch ID-style password dialog |
| `pavan.monitor` | `omarchy.monitor` (bar) | ⚠️ Optional | Only adds 1.33 and 1.5 to the scale presets |
| ~~`pavan.notifications`~~ | `omarchy.notifications` | ❌ Removed 2026-11-12 | Omarchy's rewritten notifications are good now |

Clones live in `~/.config/omarchy/plugins/<id>/` and hot-reload on save.

## How Cloning Works

```bash
omarchy plugin clone omarchy.polkit   # creates <username>.polkit and switches to it
omarchy plugin remove <id> --yes      # backs up the clone and restores the built-in
omarchy plugin validate <folder>      # check a plugin folder
omarchy-shell shell listPlugins       # see what's enabled
```

A clone does **not** receive upstream fixes. After a big Omarchy update, re-clone and re-apply the customization (see below) instead of keeping an old copy.

---

## pavan.polkit: macOS Touch ID-style authentication dialog

### Intent

Replace Omarchy's compact password bar with a macOS-style sheet:

- A padlock badge at the top
- A bold title naming the action (e.g. "Authorize running '/usr/bin/true'")
- A one-line instruction ("Touch the fingerprint sensor to allow this." / "Enter your password to allow this.")
- **Fingerprint mode:** a large pink-red (`#ff375f`) fingerprint glyph with a soft halo
- **Password mode:** a rounded text field with an accent-coloured focus ring and a "Password" placeholder
- Cancel / OK buttons along the bottom (OK hidden in fingerprint mode)
- `Adwaita Sans` for text, card corner radius at least 14px, smooth height animation between modes

### Reference snapshot

[`../plugins/pavan.polkit/`](../plugins/pavan.polkit/) is the working copy, built on top of Omarchy 4.5.0's `omarchy.polkit`.

Only `PolkitAgent.qml` is customized. `PolkitModel.js` is identical to upstream.

### How to apply on a fresh install

Don't copy the snapshot blindly: upstream may have moved on. Instead:

1. `omarchy plugin clone omarchy.polkit` (creates `<username>.polkit`).
2. Diff the new clone's `PolkitAgent.qml` against `/usr/share/omarchy/shell/plugins/polkit/PolkitAgent.qml` and the snapshot.
3. Keep **upstream's** logic (everything above the `PanelWindow`: flow handling, PAM/fingerprint detection, i18n, `Style.duration`, right-to-left bindings).
4. Graft the **snapshot's** UI:
   - The `uiFamily`, `touchIdColor`, `errorColor`, `instruction` properties and the `SheetButton` component (block starting at the `// macOS Touch ID-style sheet` comment).
   - Everything inside the `BorderSurface { id: card ... }` (the `Column { id: sheet }` layout) in place of upstream's card contents, plus the card's `width`/`height`/`radius`/`padding`.
   - Drop upstream's separate justification-label `Rectangle` under the card; the title inside the sheet replaces it.
5. If the user's id isn't `pavan`, the folder name differs. That's fine.
6. `omarchy plugin validate ~/.config/omarchy/plugins/<id>`, then `omarchy restart shell`.
7. Test with `pkexec true` and press Escape (or wait) to cancel.

---

## pavan.monitor: extra scale presets (optional)

### Intent

The display panel's scale picker offers `1, 1.25, 1.6, 2, 3, 4`. Add `1.33` and `1.5` so 1.5 is one click away.

The clone used to also carry a fix for toggling monitors under the Lua config (`hyprctl eval hl.monitor(...)`). **That fix is now upstream**, and upstream's version is better: it keeps the existing mode/scale when re-enabling a display.

### Recommendation

The scale is already set to 1.5 in `monitors.lua`, so this clone is mostly redundant. Prefer removing it:

```bash
omarchy plugin remove pavan.monitor --yes
```

Then make sure `shell.json` lists `omarchy.monitor` in `bar.layout.right` instead of `pavan.monitor`.

### If you do want it

```bash
omarchy plugin clone omarchy.monitor
```

Then in the clone's `Panel.qml`, change one line:

```qml
readonly property var scalePresets: ["1", "1.25", "1.33", "1.5", "1.6", "2"]
```
