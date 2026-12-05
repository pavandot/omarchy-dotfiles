# Omarchy Shell / Bar / Dock Configuration

## Status

✅ **Customized.** Last checked against Omarchy 4.6.0 (2026-12-05).

## File to Edit

`~/.config/omarchy/shell.json` (hot-reloads on save)

Compare against the default first: `cat /usr/share/omarchy/config/omarchy/shell.json`

## Changes from Default

Only these differ from Omarchy 4.6's default. Everything else (bar position `"top"`, bar background `"none"`, idle timers, and right-side widgets including `omarchy.camera`, `omarchy.mv7plus`, and the rebuilt `omarchy.monitor`) stays stock.

### 1. Clock format

| Format | Value | Example |
|--------|-------|---------|
| Default | `dddd HH:mm` | `Monday 14:30` |
| **Custom** | **`ddd d MMM h:mm AP`** | **`Mon 5 Jan 2:30 PM`** |

```bash
omarchy bar set omarchy.clock format "ddd d MMM h:mm AP"
```

Keep `formatAlt` and `verticalFormat` at their defaults.

### 2. World clock cities (`omarchy.elsewhen`)

`omarchy.elsewhen` is already in `bar.layout.centerEnd` by default. Add a `cities` list to it:

```json
{
  "id": "omarchy.elsewhen",
  "cities": [
    { "name": "Kolkata", "zone": "Asia/Kolkata" },
    { "name": "Tokyo", "zone": "Asia/Tokyo" },
    { "name": "Los Angeles", "zone": "America/Los_Angeles" },
    { "name": "New York", "zone": "America/New_York" },
    { "name": "London", "zone": "Europe/London" }
  ]
}
```

### 3. Dock visibility

Omarchy 4.6 shows the dock on every workspace by default. Hide it until hovered at the edge:

```bash
omarchy dock visibility hidden
```

### 4. Plugin swap (`pavan.polkit`)

Only `omarchy.polkit` is replaced by a personal clone (`pavan.polkit`). See [`plugins.md`](plugins.md). Use `omarchy plugin clone omarchy.polkit` rather than editing `shell.json` by hand.

## Obsolete Keys (don't copy from old notes)

| Old | Now (4.6) |
|-----|-----------|
| `"transparent": false` | `"background": "none"` (now the 4.6 default: transparent bar with adaptive contrast) |
| `"centerAnchor": "omarchy.clock"` | Removed. Layout is split into `centerBegin`, `center`, `centerEnd` |
| `pavan.monitor` | Retired. Use built-in `omarchy.monitor` (rebuilt in 4.6) |

`~/.config/omarchy/shell.toml` with `[font] base-size = 12` is not needed either: 12 is the default.

## How to Apply

The Omarchy shell hot-reloads `shell.json` on save.

```bash
# If changes don't appear immediately:
omarchy restart shell
```

## Rollback

```bash
omarchy refresh shell
```

## References

- Clock format uses Qt `QDateTime::toString()` syntax: https://doc.qt.io/qt-6/qdatetime.html#toString
- Bar & dock commands: `omarchy bar --help`, `omarchy dock --help`
