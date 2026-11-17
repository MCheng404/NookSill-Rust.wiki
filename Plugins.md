# Plugins

Plugins are declarative folders. **No code, DLL or script is ever loaded.** A
malformed or hostile pack can only change values the Dock already validates.

## Install

Copy a folder containing `plugin.json` into either:

- `%APPDATA%\nooksill\plugins\<id>\`
- `<install dir>\plugins\<id>\`

Then enable it in Settings → Extensions → Plugins. The scan cache refreshes
within five seconds; Settings → Extensions → Rescan forces it.

A valid id uses ASCII letters, digits, `.`, `_` and `-`. Only the first folder
with a given id is used, with `%APPDATA\` taking priority.

## Minimal manifest

```json
{
  "schema": "mc.dock-plugin/v1",
  "plugin": {
    "id": "com.example.theme",
    "name": "My Theme",
    "version": "1.0.0",
    "author": "me",
    "homepage": "https://example.com",
    "description": "Short description"
  },
  "contributes": {
    "settings": { "GlowStrength": 20, "Blur": 8 }
  }
}
```

`id`, `name`, `version` and the schema are required. Everything else is
optional.

## Contributions

| Key | Type | Effect |
|---|---|---|
| `settings` | object of numbers | Numeric keys, clamped to their legal range |
| `text` | object of strings | Whitelisted string fields (see below) |
| `accent` | `[r,g,b]` | Runtime accent colour, 0..255 |
| `labelColors` | object | Palette plus name rules for Launchpad labels |
| `dockItems` | array | Dock entries added while enabled |
| `iconPack` | object | Icon overrides from the pack's `icons/` folder |
| `hotkeys` | object | Toggle and Launchpad combinations |

### settings

Any key in `CONFIG.md` with a numeric range. Unknown keys reject the whole
manifest. Conflicts with another enabled pack are shown in the settings page;
the later pack wins.

### text

Whitelist: `Adapter`, `Language`, `ResOrder`, `CcOrder`, `Proxy`. Each value is
sanitised by the same routine the ini reader uses. Overrides are runtime-only
and never written back to `settings.ini`.

```json
"text": { "Language": "zh-CN", "Proxy": "http://127.0.0.1:7890" }
```

### accent

```json
"accent": [64, 128, 255]
```

Three numbers in 0..255. Overrides the system accent while enabled.

### labelColors

```json
"labelColors": {
  "palette": [
    { "name": "Coral", "rgb": [255, 112, 112] },
    { "name": "Sky", "rgb": [96, 165, 250] }
  ],
  "rules": [
    { "match": "Game", "rgb": [255, 112, 112] }
  ]
}
```

`palette` (max 16) populates the Launchpad right-click → Label colour menu.
`rules` (max 128) auto-colour labels whose name starts with `match`,
case-insensitive. Manual choices always win over rules. Colours persist in
`launchpad.dat` as `K\t<name>\t<RRGGBB>` lines.

### dockItems

```json
"dockItems": [
  { "name": "Terminal", "path": "C:/Windows/System32/cmd.exe", "kind": 0 }
]
```

`kind` is the `ItemKind` code: `0` file, `1` folder, `2` URL, `3` separator,
`4` group, `5` Recycle Bin, `6` Notes. Up to 32 entries. Entries are in-memory
only; disabling the pack removes them without touching user items.

### iconPack

```json
"iconPack": { "Terminal": "terminal.png" }
```

Keys match an app name or path. Values are file names under `<pack>/icons/`;
path separators are rejected. Up to 256 entries. Missing files are ignored.

### hotkeys

```json
"hotkeys": { "toggle": "Ctrl+Alt+T", "launchpad": "Ctrl+Alt+L" }
```

Both strings use `Modifier+Key` form. Reserved combinations such as `Win+L`
fall back to the built-in working combination.

## Disabling a pack

Numeric, string, accent and hotkey overrides are restored to the values
captured before the pack was enabled. Launchpad colours and user Dock items
are never removed.

## Official pack

`plugins/official-colors` ships with the repository: six palette colours, two
name rules and a sample Dock entry.
