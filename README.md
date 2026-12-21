# Arch Browser

A lightweight browser made to be good, fast, and usable.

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
- **Snap! support**: allows viewing `snap://` URLs and interacting with the Snap! Network.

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
