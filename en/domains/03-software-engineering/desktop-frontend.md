# 03c · Desktop Frontend (Electron / Tauri / Native)

> A great desktop app is not a website stuffed into a window. These terms make an LLM build apps that feel like Linear, Raycast, or VS Code instead of a sluggish browser tab.

---

## 1. Process Architecture & OS Integration

| Term | Plain-English Meaning | How to Use in Vibe Coding |
|---|---|---|
| **Main vs Renderer Process** | Isolate privileged OS/file-system work from UI rendering | "Move heavy file indexing off the renderer onto a worker or main process so UI stays 60fps." |
| **IPC (Inter-Process Communication)** | Typed message bridge between UI and privileged native backend | "Define a strictly typed IPC contract — never expose raw Node/OS APIs to the webview." |
| **Context Isolation & Sandboxing** | Prevent web XSS from escalating into full local RCE | "Enable Context Isolation and Sandbox; expose only a minimal allowlisted `preload` bridge." |
| **FFI / Native Bridge** | Calling Rust / C++ / Swift / Win32 APIs for native speed and OS capabilities | "Bridge Spotlight / native file search via a Tauri Rust command or N-API module." |
| **System Tray / Menubar App** | Lives quietly in the OS menubar/tray even when windows close | "Build a menubar app with global hotkey toggle and minimize-to-tray on close." |
| **Deep Linking / Custom URL Scheme** | Launch and route directly into the app via `myapp://open/...` | "Register a custom URL scheme to complete OAuth callbacks seamlessly in the desktop client." |
| **Auto-Updater & Delta Update** | Signed background updates downloading only binary diffs | "Wire up a signed auto-updater with delta updates to keep downloads tiny." |
| **Code Signing & Notarization** | macOS notarization and Windows EV signing so OS Gatekeeper/SmartScreen doesn't block users | "Add macOS code signing and notarization steps to the release CI workflow." |

---

## 2. Desktop-Class UX & Local-First

| Term | Plain-English Meaning | How to Use in Vibe Coding |
|---|---|---|
| **Command Palette (`Cmd+K`)** | Keyboard-first fuzzy launcher for every command, search, and route | "Add a fuzzy-searchable Command Palette so power users never have to touch the mouse." |
| **Global Hotkey / Keybinding Chord** | System-wide shortcuts plus multi-key chords like VS Code | "Support customizable global hotkeys with OS shortcut conflict detection." |
| **Frameless Window & Traffic Lights** | Seamless custom titlebar integrated cleanly with macOS window controls | "Use a frameless macOS window with proper traffic-light inset and `-webkit-app-region: drag`." |
| **Multi-Window State Sync** | Keep main workspace, pop-out panels, and settings windows instantly consistent | "Sync state across windows via the main-process store or BroadcastChannel." |
| **Window State Persistence** | Restore last window bounds and monitor cleanly on relaunch | "Persist window size/position and clamp back onto visible screens if an external monitor disconnects." |
| **Local-First & CRDT** | Zero-latency local SQLite/storage writes with conflict-free background sync | "Architect this note app local-first: instant local SQLite writes + CRDT background sync." |
| **File System Watcher (`fsevents`/`inotify`)** | React immediately to external file edits in a workspace | "Watch the workspace with debounce and `.gitignore` filtering to prevent CPU spikes." |
| **Native Menu Bar & Context Menu** | Follow macOS vs Windows platform conventions rather than cloning one onto the other | "Configure platform-idiomatic native menu bars and context menus." |
| **HiDPI / Retina Scaling** | Scale canvases and bitmap surfaces by `devicePixelRatio` for razor-sharp rendering | "Scale Canvas backing stores by `devicePixelRatio` so graphics aren't blurry on Retina screens." |
| **Drag-and-Drop File Proxy** | Drag local files straight into the app or drag items out to Finder/Explorer | "Support native folder drag-and-drop import with clear drop-zone highlighting." |
