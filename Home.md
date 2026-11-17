# NookSill

A Windows desktop Dock. Rust rewrite of MiniDock, with a WinUI-style frosted bar,
widget strip, Launchpad and a self-updater.

## Start here

| Page | Contents |
|---|---|
| [Installation](Installation) | Builds, portable exe, Setup.exe, CLI flags |
| [Configuration](Configuration) | ini sections, hotkeys, network proxy, colours |
| [Plugins](Plugins) | Manifest format, all `contributes`, official packs |
| [Hotkeys](Hotkeys) | Global combinations, Ctrl+wheel density |
| [Launchpad](Launchpad) | Grid, categories, drag/drop, label colours |

## Editions

| Channel | Tag | Asset |
|---|---|---|
| Stable | `vX.Y.Z` | `NookSill-X.Y.Z-win64.exe`, `NookSill-X.Y.Z-Setup.exe` |
| Development | `dev` (rolling) | `NookSill-X.Y.Z-win64-debug.exe` |

The `dev` release is deleted and recreated on every default-branch push, so its
publish date and notes always match the newest build.

## Requirements

Windows 10 1809 or later. x64. No .NET, WebView2 or VC++ runtime needed at
install time for the portable build.

## Source

https://github.com/MCheng404/NookSill-Rust
