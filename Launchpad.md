# Launchpad

A full-screen application grid opened by the Dock icon, the tray/context menu,
or the global hotkey. It takes focus so the search box can receive text directly.

## Grid

Default 7 columns × 4 rows. `Ctrl` + wheel changes both axes together; the
result is saved in `LpCols` / `LpRows`. Folder contents are flattened into the
same page flow, and each page holds `columns × rows` cells.

## Data

`launchpad.dat` lives next to the config. Line types:

| Tag | Meaning |
|---|---|
| `T` | Top-level app: path, name |
| `F` / `f` / `E` | Folder, member, end |
| `H` | Hidden app path |
| `G` | Tag group name |
| `C` | App name → category number |
| `K` | App name → label colour (`RRGGBB`) |

Malformed lines are skipped. Fields are tab separated; tabs, CR and LF from
renames are replaced with spaces on write.

## Categories

Three groups ship by default: Office, System, Tools. Right-click an app and
choose Move to tag group to assign one. The category bar filters the grid;
search also filters, and both hide folders. Category assignments are keyed by
name rather than path so a reinstall does not lose them.

## Rename and colours

Right-click → Rename works on both apps and folders. Chinese input is accepted
through IME commit.

Right-click → Label colour opens the palette contributed by enabled plugins.
Names matching a plugin rule are coloured automatically on open; an explicit
choice always wins. Reset colour clears the override and lets the rule apply
again on the next open.

## Drag and drop

- Drag one app onto another to create a folder.
- Drag an app out of a folder to return it to the top level.
- Remove from Launchpad writes an `H` line; the scanner skips it from then on.
- Add to Dock pins the app to the bar.
- Dropping files from Explorer absorbs them into the grid.
