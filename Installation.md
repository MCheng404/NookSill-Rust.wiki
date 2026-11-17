# Installation

## Portable

Download `NookSill-X.Y.Z-win64.exe` from the latest release. No installer, no
registry writes. Settings live next to the exe unless `APPDATA` is set.

Verify the download:

```powershell
sha256sum -c NookSill-X.Y.Z-win64.exe.sha256
```

## Setup.exe

`NookSill-X.Y.Z-Setup.exe` is built with [FluentSetup](https://github.com/MCheng404/FluentSetup).
It installs per user by default, registers Apps & features, adds a Start-menu
shortcut and offers a desktop shortcut. It adopts an existing install made by
the portable build or by an older installer.

```text
Setup.exe [/quiet | /S | /passive] [/uninstall] [/dir <path>]
          [/scope user|machine] [/desktop-shortcut yes|no]
          [/relaunch] [/log <file>] [/lang <language>]
uninstall.exe /check-update | /install-update
```

Exit code `0` means success. Logs and recovery codes are documented in the
FluentSetup diagnostics reference.

## Build from source

Windows, Rust stable, MSVC toolchain:

```bash
./scripts/build.sh --gate       # comments, size, fmt, clippy, full tests
./scripts/package.sh --release  # dist/NookSill-<ver>-win64.exe
```

`--gate` is the single quality command. It fails on non-ASCII comments, files
over 600 production lines, clippy warnings or any failed test.

## Uninstall

Run `uninstall.exe` from the install folder, or use Settings → Apps. User config
under `APPDATA\nooksill` is kept by default; delete it manually for a clean
start.
