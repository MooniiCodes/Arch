# Arch Browser

A lightweight desktop browser written in Rust. Uses WebView2 on Windows and WebKitGTK on Linux, with a minimal UI that stays out of the way.

## Features

- **Three layouts**: collapsible vertical sidebar (with a 52px favicon rail when collapsed), compact top bar, or frameless Zen mode (`Ctrl+Shift+U`).
- **Command palette**: `Ctrl+K` or `Ctrl+L` to jump to URLs, search, switch tabs, or run commands.
- **Built-in blocking**: separate toggles for ads, trackers, and known malware/phishing domains, plus per-site whitelisting.
- **Extensions & themes**: installs JS/CSS extensions and JSON themes from GitHub (`MooniiCodes/ArchExtensions` by default) and auto-updates them on startup.
- **Built-in tools**:
  - `arch://store` — Extension & theme store
  - `arch://passwords` — Local password manager
  - `arch://permissions` — Per-site camera, mic, location, notification, and clipboard controls
  - `arch://bookmarks` — Bookmarks & pinned sidebar tiles
  - `arch://settings` — Themes, accent colors, fonts, sidebar position, custom Chrome CSS
  - Docked DevTools (`F12`) — DOM tree with live element editing, console + JS REPL, network log, storage, and performance
- **Snap! support**: resolves `snap://` URLs against a local or remote SNAP/1.0 server (`http://127.0.0.1:8080` by default).

## Install

### Windows
Download and run `ArchBrowser-Setup.exe` from [Releases](../../releases). It installs to `%LOCALAPPDATA%\ArchBrowser` and handles updates and uninstalls.

### Linux
Download `ArchBrowser-x86_64.AppImage` from [Releases](../../releases):

```bash
chmod +x ArchBrowser-x86_64.AppImage
./ArchBrowser-x86_64.AppImage
```

To install it to `~/.local/bin` with a desktop entry:

```bash
./packaging/linux/install.sh
```

## Building from source

### Windows
```powershell
cargo build --release
```

To build the Windows installer (`target/ArchBrowser-Setup.exe`):
```powershell
cargo build --release --manifest-path packaging\windows\installer\Cargo.toml
```

### Linux
Install GTK3 and WebKitGTK 4.1 dev packages first (Ubuntu/Debian example):
```bash
sudo apt-get install -y build-essential pkg-config libssl-dev libgtk-3-dev libwebkit2gtk-4.1-dev libayatana-appindicator3-dev librsvg2-dev wget
./packaging/linux/build-appimage.sh
```

## Shortcuts

| Key | Action |
| --- | --- |
| `Ctrl+K` / `Ctrl+L` | Command palette |
| `Ctrl+T` / `Ctrl+W` | New tab / Close tab |
| `Ctrl+Shift+T` | Reopen closed tab |
| `Ctrl+Shift+N` | New private tab |
| `Ctrl+S` | Collapse sidebar to favicon rail |
| `Ctrl+Shift+S` | Toggle split view |
| `Ctrl+Shift+U` | Cycle UI layout |
| `F11` | Toggle Zen mode |
| `F12` | Toggle DevTools |
| `Ctrl+D` | Bookmark current tab |
| `Ctrl+F` | Find in page |
