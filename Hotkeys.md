# Hotkeys

## Global combinations

| Purpose | Default | Config key |
|---|---|---|
| Show / hide the Dock | `Ctrl+Alt+D` | `[Hotkeys] Toggle` |
| Open Launchpad | `Win+L` → fallback `Ctrl+Alt+L` | `[Hotkeys] Launchpad` |

Syntax: one or more modifiers (`Ctrl`, `Alt`, `Shift`, `Win`) plus a key.
Examples: `Ctrl+Alt+D`, `Win+Shift+F8`, `Alt+Space`. Modifier order does not
matter; the canonical form is written back to the ini.

`Win+L` is reserved by Windows for locking the session. `RegisterHotKey`
refuses it, so the app registers `Ctrl+Alt+L` instead. The settings page shows
the configured value; the fallback is documented there.

Registration can also fail when another process owns the combination. The
toggle hotkey rolls back to the previous one and logs the conflict. Plugins may
contribute hotkeys; the pre-plugin pair is restored when the pack is disabled.

## Dock interactions

| Input | Action |
|---|---|
| Hover | Magnify icons; bubble shows the name |
| Click | Launch the item, or open the widget panel |
| Middle click | Force a new instance |
| Drag | Reorder, or drop onto a group to merge |
| Drag from Explorer | Insert at the landing index |
| Tray click | Toggle visibility; right click opens the menu |

## Launchpad

| Input | Action |
|---|---|
| Wheel | Next / previous page |
| `Ctrl` + wheel | Change icon density |
| Arrow keys / Home / End / PageUp / PageDown | Move selection |
| Enter | Open the selected item |
| Esc | Close Launchpad, or cancel the active popup |

`Ctrl` + wheel changes columns and rows together, clamped to 3..12 columns and
2..8 rows. The new grid is written to `LpCols` / `LpRows` and reused on the next
open.
