# Leo 的 Scoop 软件源 / Leo's Scoop Bucket

[![Tests](https://github.com/leozhaozheng/scoop-bucket/actions/workflows/ci.yml/badge.svg)](https://github.com/leozhaozheng/scoop-bucket/actions/workflows/ci.yml) [![Excavator](https://github.com/leozhaozheng/scoop-bucket/actions/workflows/excavator.yml/badge.svg)](https://github.com/leozhaozheng/scoop-bucket/actions/workflows/excavator.yml)

[中文](#中文) · [English](#english)

## 中文

我的个人 [Scoop](https://scoop.sh) 软件源（bucket），用于分发我维护的 Windows 应用清单。清单由 Excavator 自动跟随上游新版本更新。

### 如何安装这些应用？

添加软件源并安装应用：

```pwsh
scoop bucket add leo https://github.com/leozhaozheng/scoop-bucket
scoop install leo/<app>
```

例如：

```pwsh
scoop install leo/textus
scoop install leo/winshun
```

### 当前收录的应用

- [ait](bucket/ait.json) —— 轻量级 AI 划词翻译，内存占用极低（<10 MB）。
- [argus](bucket/argus.json) —— 快速、现代、信息丰富的 Windows 任务管理器。
- [arke](bucket/arke.json) —— 不会卡死的 Windows 文件管理器。
- [deepseek-harness](bucket/deepseek-harness.json) —— DeepSeek 开源 agent harness 的桌面版。
- [ekko-studio](bucket/ekko-studio.json) —— Ekko Studio 桌面应用。
- [fastsh](bucket/fastsh.json) —— 原生 Windows 命令执行器、网页内容提炼工具与 MCP 服务器，单个 Rust exe。
- [frame-player](bucket/frame-player.json) —— 基于 libmpv 的视频播放器：本地文件、链接、磁力流媒体、投屏与同步观影（beta，便携版）。
- [make-look-scanned](bucket/make-look-scanned.json) —— 让 PDF 看起来像扫描件（CLI，或在浏览器里通过 WASM 运行）。
- [opencode-desktop2](bucket/opencode-desktop2.json) —— OpenCode v2 桌面版，开源 AI 编程 agent。
- [opentaskbar](bucket/opentaskbar.json) —— macOS 风格的悬浮 Dock 与任务栏替代，适用于 Windows 10 / 11。
- [optimizerduck](bucket/optimizerduck.json) —— 免费开源的 Windows 优化工具，专注性能、隐私与简洁（需管理员权限）。
- [pixpin](bucket/pixpin.json) —— 功能强大、使用简单的截图 / 贴图工具。
- [quiet-md](bucket/quiet-md.json) —— Quiet：Rust + GPUI 原生本地笔记，无 WebView，笔记就是你自己的纯文件（beta，便携版）。
- [sshyard](bucket/sshyard.json) —— 桌面 SSH / SFTP 客户端，将终端、文件管理与 AI 助手集成于一体。
- [swiftpad](bucket/swiftpad.json) —— Rust 写的快速 Notepad++ 替代品，兼容许多 Notepad++ 插件，能处理超大文件（离线版，无自带更新器）。
- [textus](bucket/textus.json) —— 下一代 Markdown 编辑器，内置 AI 写作助手。
- [wabi](bucket/wabi.json) —— Wabi 桌面客户端，帮你整理生活的 AI。
- [winshun](bucket/winshun.json) —— 免费开源的 Windows 搜索启动器：拼音文件搜索、全文搜索、剪贴板历史与 MCP 服务。
- [wxcleaner](bucket/wxcleaner.json) —— 微信重复文件清理工具：智能哈希、视觉预览、安全删除到回收站。

### 如何贡献新的清单？

如需贡献新的应用清单，请阅读 [Contributing Guide](https://github.com/ScoopInstaller/.github/blob/main/.github/CONTRIBUTING.md) 和 [App Manifests](https://github.com/ScoopInstaller/Scoop/wiki/App-Manifests) wiki 页面。

## English

My personal [Scoop](https://scoop.sh) bucket for the Windows app manifests I maintain. Manifests are kept up to date with upstream releases automatically by Excavator.

### How do I install these apps?

Add the bucket and install an app:

```pwsh
scoop bucket add leo https://github.com/leozhaozheng/scoop-bucket
scoop install leo/<app>
```

For example:

```pwsh
scoop install leo/textus
scoop install leo/winshun
```

### Apps in this bucket

- [ait](bucket/ait.json) — Lightweight AI select-to-translate tool with extremely low memory usage (<10 MB).
- [argus](bucket/argus.json) — Fast, modern and informative Windows task manager.
- [arke](bucket/arke.json) — A file explorer for Windows that never freezes.
- [deepseek-harness](bucket/deepseek-harness.json) — The open-source agent harness from DeepSeek, as a desktop app.
- [ekko-studio](bucket/ekko-studio.json) — Ekko Studio desktop application.
- [fastsh](bucket/fastsh.json) — Fast native Windows command runner, smart web distiller, and MCP server in a standalone Rust exe.
- [frame-player](bucket/frame-player.json) — Video player built on libmpv: local files, links, torrent streaming, casting and watching together in sync (beta, portable build).
- [make-look-scanned](bucket/make-look-scanned.json) — Makes PDFs look scanned (CLI, or in the browser via WASM).
- [opencode-desktop2](bucket/opencode-desktop2.json) — OpenCode v2 desktop app, the open source AI coding agent.
- [opentaskbar](bucket/opentaskbar.json) — Lightweight macOS-inspired floating dock and taskbar replacement for Windows 10 and 11.
- [optimizerduck](bucket/optimizerduck.json) — Free, open-source Windows optimization tool focused on performance, privacy, and simplicity (requires administrator rights).
- [pixpin](bucket/pixpin.json) — Powerful yet simple screenshot and pin-to-screen tool.
- [quiet-md](bucket/quiet-md.json) — Quiet: native Rust + GPUI local notes with no WebView; your notes are plain files you own (beta, portable build).
- [sshyard](bucket/sshyard.json) — Native desktop SSH / SFTP client that brings terminals, file management and AI assistance into one app.
- [swiftpad](bucket/swiftpad.json) — Fast Notepad++ alternative made in Rust; runs many Notepad++ plugins and handles very large files (offline build, no built-in updater).
- [textus](bucket/textus.json) — The next-generation Markdown editor, with an AI writing assistant.
- [wabi](bucket/wabi.json) — Wabi desktop client, the AI that organizes your life.
- [winshun](bucket/winshun.json) — Free and open-source Windows search launcher: pinyin file search, full-text search, clipboard history, and MCP server.
- [wxcleaner](bucket/wxcleaner.json) — WeChat duplicate file cleaner: smart hashing, visual preview, safe delete to the recycle bin.

### How do I contribute a new manifest?

To contribute a new app manifest, please read the [Contributing Guide](https://github.com/ScoopInstaller/.github/blob/main/.github/CONTRIBUTING.md) and the [App Manifests](https://github.com/ScoopInstaller/Scoop/wiki/App-Manifests) wiki page.
