# Omarchy Shell / Bar Configuration

## Status

✅ **Customized.** Last checked against Omarchy 4.5.0 (2026-11-12).

## File to Edit

`~/.config/omarchy/shell.json` (hot-reloads on save)

Compare against the default first: `cat /usr/share/omarchy/config/omarchy/shell.json`

## Changes from Default

Only these differ from Omarchy's default. Everything else (bar position, background, idle timers, widget order) is stock.

### 1. Clock format

| Format | Value | Example |
|--------|-------|---------|
| Default | `dddd HH:mm` | `Monday 14:30` |
| **Custom** | **`ddd d MMM h:mm AP`** | **`Mon 5 Jan 2:30 PM`** |

- `ddd`: short weekday (Mon, Tue...)
- `d`: day of month
- `MMM`: short month name
- `h:mm AP`: 12-hour time with AM/PM

In `bar.layout.center`, set the `omarchy.clock` entry's `format`. Keep `formatAlt` and `verticalFormat` at their defaults.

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

### 3. Plugin swaps

Two built-in plugins are replaced by personal clones. See [`plugins.md`](plugins.md). Use `omarchy plugin clone` rather than editing `shell.json` by hand: it writes the `plugins`, `disabledPlugins` and `cloneSourceRestores` entries for you.

## Obsolete Keys (don't copy from old notes)

| Old | Now |
|-----|-----|
| `"transparent": false` | `"background": "opaque"` (the default, so omit it) |
| `"centerAnchor": "omarchy.clock"` | Removed. Layout is split into `centerBegin`, `center`, `centerEnd` |

`~/.config/omarchy/shell.toml` with `[font] base-size = 12` is not needed either: 12 is the default. It only matters if you want a size different from the theme's.

## How to Apply

The Omarchy shell hot-reloads `shell.json` on save. No restart needed.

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
- Bar commands: `omarchy bar --help`
