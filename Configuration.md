# Configuration

Config lives in `settings.ini`. The full key reference with defaults and ranges
is in [CONFIG.md](https://github.com/MCheng404/NookSill-Rust/blob/main/CONFIG.md).
This page covers the sections people actually edit.

## Sections

| Section | Purpose |
|---|---|
| `Settings` | Size, edge, opacity, behaviour switches |
| `Effect` | `BgMode`, `Blur`, `GlowStrength` |
| `Hotkeys` | `Toggle`, `Launchpad` |
| `widgets` | Widget strip, order, control-center tiles |
| `update` | Channel, mirror, proxy, last check |
| `plugins` | `Enabled`, `Base` |
| `Graphics` | Adapter, DPI and rendering |

## Material

Three keys control every surface (bar, menus, Launchpad, settings, popups):

| Key | Range | Meaning |
|---|---|---|
| `BgMode` | 0/1/2 | Solid / gradient / frosted |
| `Blur` | 1..14 | Capture texels for the blur kernel |
| `GlowStrength` | 0..100 | Soft-light strength on frosted surfaces |

Old per-surface frost keys are parsed for compatibility but no longer read.
Dock custom colour (`color1`) was removed; the bar follows the Windows accent.

## Hotkeys

```ini
[Hotkeys]
Toggle=Ctrl+Alt+D
Launchpad=Win+L
```

`Win+L` is reserved by Windows. When registration fails the app falls back to
`Ctrl+Alt+L`. The settings page displays the configured combination.

## Network proxy

```ini
[update]
NetProxy=0        ; 0 system, 1 custom, 2 direct
Proxy=http://127.0.0.1:7890
```

Custom proxy authentication is not supported. Use the system proxy for that.

## Update check

Stable builds resolve `/releases/latest` through a `302` redirect, which costs
no API quota. `UpdLast` stores a Unix hour count, not a day number. Mirrors are
limited to `gh-proxy.com` and `ghfast.top`; large files use four ranged
connections.

## Reset

Settings → About → Restore defaults. `Base` values captured for enabled plugins
are restored when a pack is disabled.
