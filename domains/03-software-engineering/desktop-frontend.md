# 03c · 桌面端前端 (Desktop Frontend: Electron / Tauri / Native)

> 桌面应用不是「套了壳的网页」。懂下面这些词，AI 写出来的才像 Linear / Raycast / VS Code，而不是一个卡顿的浏览器标签页。

---

## 一、进程架构与系统桥接 (Process Architecture & OS Integration)

| 英文术语 | 中文 | 一句话解释 | Vibe Coding 实战用法 |
|---|---|---|---|
| **Main vs Renderer Process** | 主进程 vs 渲染进程 | 桌面壳里管理原生能力/文件系统的主进程与跑 UI 的渲染进程分离 | 「把耗时文件扫描放到独立 Worker/Main Process，绝对不要阻塞 Renderer」 |
| **IPC (Inter-Process Communication)** | 进程间通信 | 主进程与渲染进程之间安全传递消息/命令的通道 | 「用类型安全的 IPC Contract 定义前后端命令，禁止暴露裸 Node API」 |
| **Context Isolation & Sandboxing** | 上下文隔离与沙箱 | 隔离网页脚本和底层系统权限，防止 XSS 直接变 RCE | 「开启 Context Isolation 和 Sandbox，只通过 `preload` 暴露最小白名单接口」 |
| **FFI / Native Bridge** | 原生外部函数接口 | 调用 Rust / C++ / Swift / Win32 系统 API 获得原生能力与性能 | 「通过 Tauri Rust Command / N-API Native Bridge 调用系统级文件索引」 |
| **System Tray / Menubar App** | 系统托盘 / 菜单栏常驻 | 关窗口不退出，常驻顶部菜单栏或右下角托盘随时唤起 | 「做一个支持全局快捷键唤起的 Menubar App，关闭窗口时最小化到托盘」 |
| **Deep Linking / Custom URL Scheme** | 深度链接 / 自定义协议 | 通过 `myapp://open/...` 从浏览器或终端直接唤起桌面客户端并传参 | 「注册 Custom URL Scheme 实现 OAuth 回调自动拉回桌面端」 |
| **Auto-Updater & Delta Update** | 自动更新与增量更新 | 后台静默下载差量包，下次重启无缝升级 | 「集成签名校验的 Auto-Updater，优先支持 Delta Update 减小升级包体积」 |
| **Code Signing & Notarization** | 代码签名与公证 | macOS 公证 / Windows EV 签名，消除「未知开发者/拦截弹窗」 | 「补齐 GitHub Actions 的 macOS Code Signing & Notarization 打包流程」 |

---

## 二、桌面级交互与离线体验 (Desktop-Class UX & Local-First)

| 英文术语 | 中文 | 一句话解释 | Vibe Coding 实战用法 |
|---|---|---|---|
| **Command Palette (`Cmd+K`)** | 命令面板 | 键盘党无需鼠标即可直达所有功能、搜索与页面跳转 | 「内置一个模糊匹配的 Command Palette，所有操作都支持纯键盘完成」 |
| **Global Hotkey / Keybinding Chord** | 全局快捷键 / 组合键 | 应用在后台也能响应的热键，以及类似 VS Code 的多段快捷键 | 「支持可自定义的 Global Hotkey，并做好与系统热键的冲突检测」 |
| **Frameless Window & Traffic Lights** | 无边框窗口与红绿灯 | 隐藏原生丑陋标题栏，把窗口控制按钮优雅融入自绘顶栏 | 「做 macOS 风格的 Frameless Window，正确预留 Traffic Lights 区域和可拖拽 `-webkit-app-region: drag`」 |
| **Multi-Window State Sync** | 多窗口状态同步 | 主窗口与独立浮窗/设置窗口之间实时同步状态 | 「用 BroadcastChannel / 主进程状态中心实现 Multi-Window State Sync」 |
| **Window State Persistence** | 窗口位置尺寸记忆 | 下次打开记住用户上次的窗口大小、位置和所在显示器 | 「实现 Window State Persistence，并在外接显示器拔掉后自动钳制回可见屏幕」 |
| **Local-First & CRDT** | 本地优先与无冲突复制数据类型 | 所有操作先写本地数据库零延迟生效，联网后自动无冲突同步 | 「按 Local-First 架构设计笔记应用：本地 SQLite 写入 + 后台增量同步」 |
| **File System Watcher (`fsevents`/`inotify`)** | 文件系统监听 | 实时感知本地目录增删改，自动刷新索引 | 「监听工作区目录变更时加 Debounce 和 `.gitignore` 过滤，避免 CPU 飙升」 |
| **Native Menu Bar & Context Menu** | 原生菜单栏与右键菜单 | 遵守 macOS / Windows 各自习惯的原生菜单体验 | 「按平台差异配置 Native Menu Bar，别把 Windows 风格的菜单硬搬到 macOS」 |
| **HiDPI / Retina Scaling** | 高分屏适配 | Canvas、图标和窗口截图按 `devicePixelRatio` 精确缩放防发糊 | 「Canvas 渲染按 `devicePixelRatio` 做 HiDPI 适配，避免 Retina 屏模糊」 |
| **Drag-and-Drop File Proxy** | 原生文件拖拽 | 从 Finder/资源管理器拖入文件，或把应用内条目直接拖出到桌面 | 「支持拖拽本地文件夹直接导入，并展示明确的拖拽落点高亮」 |
