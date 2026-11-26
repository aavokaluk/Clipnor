# ClipNor (Windows Desktop)

**ClipNor** is a fast, edge-docked manager for notes, checklists, code snippets, links, and screenshots on Windows, built with **Tauri v2**, **TypeScript**, and **Rust**, with optional cloud sync.

## Key Features

- **Edge-Docked Drawer & Global Hotkey**: Stays tucked at the edge of your screen (`left`, `right`, or `top`), expands on hover or via global shortcut, and hides cleanly to the Windows system tray (`Close` / `Alt+F4` hides to tray; full exit is in the tray context menu).
- **Multi-Monitor & DPI Awareness**: Automatically clamps drawer geometry to the active monitor's work area and DPI scale, and resets off-screen saved positions to the primary monitor on startup.
- **Google OAuth & Offline-First Cloud Sync**: Sign in via Google OAuth and sync projects, tabs, checklists, and images with Cloudflare D1 + R2. Local edits and checkbox toggles are persisted immediately with dirty-entity tracking so offline changes are pushed first on reconnect without being overwritten by stale server snapshots.
- **Native Image Drag & Drop**: Drag screenshots directly from ClipNor cards into any Windows application, chat, or browser window via native shell drag (`tauri-plugin-drag`), plus clipboard image copy and local ZIP backup export/import.
- **Checklists, Snippets & Rich Cards**: Interactive checklists with progress badges, syntax-highlighted code snippets, multi-link preview cards, color swatches, pinned cards, and persistent expanded-card + scroll state across re-renders.
- **Built-in Feedback Form**: Send bug reports or feature requests directly from Settings (`POST /api/feedback`) with dynamic client version reporting (`@tauri-apps/api/app`).

## Download & Installation

- **Windows Installer / Releases**: [GitHub Releases](https://github.com/aavokaluk/Clipnor/releases/latest/download/clipnor.exe)
- **Web App & PWA**: [https://clipnor.pages.dev](https://clipnor.pages.dev)
