# 03c · Desktop Frontend (Electron / Tauri / Native)

> Foundation words keep your desktop shell stable. Mastery words give your app the native soul of Raycast, Zed, Arc, and Linear.
>
> - **🟢 Foundation Tier**: IPC, sandboxing, command palettes, multi-window & local-first basics
> - **🔥 Mastery Tier**: Sub-frame latency, zero-copy GPU compositing, keymap tries & native OS integration

---

## 🟢 Foundation Tier

| Term | Plain-English Meaning | How to Use in Vibe Coding |
|---|---|---|
| **Main vs Renderer Process** | Isolate privileged OS/FS operations from UI rendering | "Move heavy file indexing off the renderer into a worker or main process." |
| **IPC & Context Isolation** | Typed allowlisted `preload` bridge preventing web XSS from becoming local RCE | "Enable Context Isolation and Sandbox with a strictly typed IPC contract." |
| **FFI / Native Bridge** | Call Rust / C++ / Swift / Win32 APIs for native speed and OS access | "Bridge native file search via a Tauri Rust command or N-API module." |
| **Command Palette (`Cmd+K`)** | Fuzzy keyboard launcher reaching every action and view without a mouse | "Ship a fuzzy Command Palette so every core workflow is keyboard-first." |
| **Global Hotkey & System Tray** | Wake the app from anywhere; minimize cleanly to menubar/tray on close | "Build a menubar app with customizable global hotkeys and OS conflict detection." |
| **Frameless Window & Traffic Lights** | Seamless custom titlebar aligned cleanly with macOS window controls | "Use a frameless macOS window with proper traffic-light inset and drag regions." |
| **Multi-Window & Window State Persistence** | Sync pop-out windows live and restore bounds safely if monitors unplug | "Persist window bounds and clamp back onto visible displays when external monitors disconnect." |
| **Auto-Updater / Signing / Notarization** | Signed delta background updates + macOS notarization removing Gatekeeper warnings | "Wire signed delta auto-updates and macOS notarization into release CI." |
| **Local-First & File Watcher** | Instant local SQLite writes + debounced `.gitignore`-aware FS watching | "Write locally to SQLite first and debounce directory watchers with `.gitignore` filtering." |

---

## 🔥 Mastery Tier (Principal-Level Unlocks)

| Term | Why It's Jaw-Dropping | How to Use in Vibe Coding |
|---|---|---|
| **Vibrancy / Mica / Acrylic Backdrop** | Real OS compositor materials (`NSVisualEffectView` / Windows 11 Mica) optically blending desktop wallpaper — never fake CSS blur | "Apply native macOS Vibrancy / Windows Mica to sidebars and palettes, dimming cleanly on window blur." |
| **Zero-Copy Texture Compositing (`IOSurface` / `DXGI`)** | Share GPU texture handles directly across processes for video/3D/screen streams with zero per-frame CPU copies | "Composite live video/screen frames via macOS `IOSurface` or Windows `DXGI Shared Texture`." |
| **Sub-Frame Input Latency** | Zed-level <10ms keypress-to-pixel latency by bypassing heavy DOM reflow straight to a GPU glyph atlas | "Profile keypress-to-photon latency and keep hot typing paths strictly sub-frame." |
| **Keymap Trie & Modal Editing** | Context-aware multi-key chords (`Cmd+K Cmd+S`) and clean prefix conflict resolution like VS Code and Vim | "Manage shortcuts with a context-aware Keymap Trie supporting multi-key chords and user overrides." |
| **Transactional Undo/Redo Stack (Command / Persistent Tree)** | Coalesces rapid typing into one undo step, groups multi-file refactors atomically, and preserves undo history cleanly | "Implement a transactional Command-Pattern undo/redo stack with input coalescing." |
| **Native Accessibility Tree (`AXUIElement` / UIA)** | Not just for screen readers — the official high-speed API that Raycast, Copilot, and screen agents use to inspect and drive desktop UIs | "Expose accurate native Accessibility Tree roles and bounds on custom Canvas/Webview controls." |
| **Native File Coordination (`NSFileCoordinator`)** | Safely handles simultaneous edits from VS Code, iCloud Drive, and your app without corrupting user files | "Coordinate workspace reads/writes via `NSFileCoordinator` and atomic temp-file replacement." |
| **Embedded Full-Text Search (SQLite FTS5 / Tantivy)** | <5ms highlighted, typo-tolerant local search across 100k+ docs with zero network round-trips | "Back local search with SQLite FTS5 + BM25 (or Rust Tantivy) for sub-5ms results." |
| **Crashpad Minidump & Automatic Symbolication** | Native C++/Rust crashes bypass JS error trackers — Minidumps + uploaded dSYM/PDB symbols give exact native stack traces | "Integrate Crashpad minidump capture and upload dSYM/PDB symbols in CI for auto-symbolication." |
| **Memory-Mapped Workspace Snapshot (`mmap`)** | Cold-start 2GB indexes in 50ms by mapping zero-copy binary structs directly into virtual memory | "Store workspace caches in zero-copy FlatBuffers/rkyv format and load via `mmap`." |
| **Hardened Runtime & Entitlements Minimization** | Mandatory for macOS notarization and security: request the absolute minimal OS permissions | "Minimize `entitlements.plist` to strictly required capabilities and enable macOS Hardened Runtime." |
