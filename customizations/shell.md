# Omarchy Shell / Bar Configuration

## Intent

Customize the top bar clock format to a more readable style.

## File to Edit

`~/.config/omarchy/shell.json`

## Changes from Default

### Clock Format

| Format | Value | When |
|--------|-------|------|
| Default | `dddd HH:mm` | e.g. `Monday 14:30` |
| **Custom** | **`ddd d MMM h:mm AP`** | e.g. `Mon 5 Jan 2:30 PM` |

The custom format shows:
- `ddd` — short weekday (Mon, Tue...)
- `d` — day of month
- `MMM` — short month name
- `h:mm AP` — 12-hour time with AM/PM

### Full Config Snippet (relevant parts)

```json
{
  "version": 1,
  "idle": {
    "screensaver": 150,
    "lock": 300
  },
  "bar": {
    "position": "top",
    "transparent": false,
    "centerAnchor": "omarchy.clock",
    "layout": {
      "left": [
        { "id": "omarchy.menu" },
        { "id": "omarchy.workspaces" }
      ],
      "center": [
        { "id": "omarchy.indicators" },
        {
          "id": "omarchy.clock",
          "format": "ddd d MMM h:mm AP",
          "formatAlt": "d MMMM 'W'ww yyyy",
          "verticalFormat": "HH\n—\nmm"
        },
        { "id": "omarchy.keyboard-layout" },
        { "id": "omarchy.weather" },
        { "id": "omarchy.system-update" }
      ],
      "right": [
        { "id": "omarchy.tray" },
        { "id": "omarchy.agents" },
        { "id": "omarchy.bluetooth" },
        { "id": "omarchy.network" },
        { "id": "omarchy.audio" },
        { "id": "omarchy.monitor" },
        { "id": "omarchy.power" }
      ]
    }
  },
  "plugins": []
}
```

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
- Omarchy shell docs: `omarchy bar --help`
