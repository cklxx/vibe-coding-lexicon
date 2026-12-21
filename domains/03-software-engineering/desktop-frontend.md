# 03c · 桌面端前端 (Desktop Frontend: Electron / Tauri / Native)

> 基础词让你把桌面壳跑稳；高阶词让你的客户端像 Raycast、Zed、Arc、Linear 一样拥有"原生灵魂"。
>
> - **🟢 基础组**：进程通信、安全沙箱、桌面常规交互
> - **🔥 高阶提升组**：亚帧延迟、零拷贝合成、模态键位树与工业级本地引擎

---

## 🟢 基础组（Foundation）

| 英文术语 | 中文 | 一句话解释 | Vibe Coding 实战用法 |
|---|---|---|---|
| **Main vs Renderer Process** | 主进程 vs 渲染进程 | 原生文件/系统权限进程与 UI 渲染进程彻底解耦 | 「耗时目录扫描放到独立 Worker/Main Process，绝不阻塞 Renderer」 |
| **IPC & Context Isolation** | 进程间通信与上下文隔离 | 通过类型安全的白名单 `preload` 通信，防止 XSS 直接变本地 RCE | 「开启 Context Isolation 和 Sandbox，定义类型安全的 IPC Contract」 |
| **FFI / Native Bridge** | 原生外部接口 | 桥接 Rust / C++ / Swift / Win32 API 获取原生性能与系统能力 | 「通过 Tauri Rust Command / N-API Native Bridge 调用系统级文件索引」 |
| **Command Palette (`Cmd+K`)** | 命令面板 | 键盘党模糊搜索直达所有动作与页面 | 「内置模糊匹配 Command Palette，高频动作全支持纯键盘完成」 |
| **Global Hotkey & System Tray** | 全局热键与托盘常驻 | 后台随时一键唤起，关窗口最小化到菜单栏不退出 | 「做 Menubar App，支持可自定义 Global Hotkey 与冲突检测」 |
| **Frameless Window & Traffic Lights** | 无边框窗口与红绿灯 | 隐藏原生标题栏，优雅融合自绘顶栏与窗口按钮 | 「做 macOS Frameless Window，精确预留 Traffic Lights 区域和拖拽区」 |
| **Multi-Window & Window State Persistence** | 多窗口同步与位置记忆 | 多浮窗实时一致，下次打开恢复上次尺寸位置并防外接屏拔出跑飞 | 「实现 Window State Persistence，并在显示器变动时自动钳制回可见区」 |
| **Auto-Updater / Signing / Notarization** | 增量自动更新与签名公证 | 签名差量静默升级 + macOS 公证消除"未知开发者"拦截 | 「补齐签名校验的 Delta Auto-Updater 和 macOS Notarization CI 流程」 |
| **Local-First & File Watcher** | 本地优先与文件监听 | 本地 SQLite 零延迟写入 + 监听磁盘变动（带 Debounce 与 `.gitignore` 过滤） | 「按 Local-First 设计本地 SQLite 引擎，目录监听做好 Debounce 防 CPU 飙升」 |

---

## 🔥 高阶提升组（Mastery · 一词封神）

| 英文术语 | 中文 | 为什么惊艳（认知跃迁） | Vibe Coding 实战用法 |
|---|---|---|---|
| **Vibrancy / Mica / Acrylic Backdrop** | 系统级原生毛玻璃材质 | 别用 CSS 假模糊糊弄——调用 macOS `NSVisualEffectView` Vibrancy / Windows 11 Mica 与桌面壁纸实时光学融合 | 「侧边栏和命令面板接入原生 macOS Vibrancy / Windows Mica 材质，并随窗口失焦自动退灰」 |
| **Zero-Copy Texture Compositing (`IOSurface` / `DXGI`)** | 零拷贝 GPU 纹理合成 | 视频预览、3D 视口或本地屏幕流直接跨进程共享 GPU 显存句柄，彻底省掉每帧 CPU 拷贝 | 「实时画面预览走 macOS `IOSurface` / Windows `DXGI Shared Texture` 零拷贝合成」 |
| **Sub-Frame Input Latency** | 亚帧输入延迟 | 编辑器（如 Zed）敲击键盘到像素点亮压到 <10ms：绕过 DOM 重排直绘 GPU 文本图集（Glyph Atlas） | 「审视敲字到上屏全链路耗时，把高频输入路径控制在单帧以内（Sub-Frame Latency）」 |
| **Keymap Trie & Modal Editing** | 键位前缀树与模态编辑 | 像 VS Code / Vim 一样支持上下文感知的多段组合键（`Cmd+K Cmd+S`），并精准解决键位前缀冲突 | 「用上下文感知的 Keymap Trie 管理快捷键，支持多段 Key Chord 和用户自定义覆盖」 |
| **Transactional Undo/Redo Stack (Command / Persistent Tree)** | 事务级撤销重做栈 | 连续打字自动合并成一次撤销（Coalescing），复杂多文件重构可一步原子回滚，多分支撤销不丢历史 | 「实现支持操作合并（Coalescing）和分组事务的 Command Pattern Undo/Redo 栈」 |
| **Native Accessibility Tree (`AXUIElement` / UIA)** | 系统无障碍树集成 | 不仅服务读屏软件，更是桌面 Copilot、Raycast、屏幕 Agent 精准读懂和操控窗口的官方高速公路 | 「确保自绘 Canvas/Webview 控件正确暴露原生 Accessibility Tree 语义角色与坐标」 |
| **Native File Coordination (`NSFileCoordinator`)** | 系统级文件协调器 | 当用户同时用 VS Code、iCloud Drive 和你的 App 改同一个文件时，优雅处理原子替换与云端按需下载，绝不损坏数据 | 「读写用户本地工作区文件接入 `NSFileCoordinator` / 原子临时文件替换，防多应用并发写坏」 |
| **Embedded Full-Text Search (SQLite FTS5 / Tantivy)** | 嵌入式毫秒全文检索 | 在本地百万条笔记/代码里实现 <5ms 带高亮、中文分词和模糊容错的即时搜索，零网络依赖 | 「本地搜索用 SQLite FTS5 + BM25 排序（或 Rust Tantivy），做到 10 万文档 5ms 内出结果」 |
| **Crashpad Minidump & Automatic Symbolication** | 崩溃转储与自动符号化 | 原生桌面客户端在用户电脑闪退不会报 Sentry JS 错——必须靠 Minidump + dSYM/PDB 自动还原 C++/Rust 调用栈 | 「集成 Crashpad 捕获原生进程崩溃 Minidump，并在 CI 上传 dSYM/PDB 自动符号化」 |
| **Memory-Mapped Workspace Snapshot (`mmap`)** | 内存映射冷启动加速 | 打开 2GB 项目/索引文件不逐行解析，直接 `mmap` 进虚拟地址空间实现 50ms 瞬时冷启动 | 「把大型索引与缓存改造成零拷贝二进制格式（FlatBuffers/rkyv）+ `mmap` 实现秒开」 |
| **Hardened Runtime & Entitlements Minimization** | 加固运行时与最小权限声明 | macOS 公证强制门槛：只申请精确需要的最小系统权限（摄像头/辅助功能/网络），否则审核与安全双挂 | 「精简 macOS `entitlements.plist` 到最小集，开启 Hardened Runtime 并正确处理 JIT/动态库签名」 |
