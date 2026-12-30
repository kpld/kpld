# Li Bo — Streaming, Android TV & C/C++/Rust Software Engineer

20 years of commercial software development — C/C++ at the core, plus Android native (NDK/JNI, Kotlin), Qt/Rust desktop applications, audio/video communication, and embedded Linux / set-top box platforms. Based in Beijing, working with clients worldwide.

## What I build

**Streaming players & diagnostics (FFmpeg / ijkplayer / Media3 / Flutter)**

- [Private Protocol Player Demo](https://github.com/kpld/private-protocol-player-demo) — adds a fictional private protocol (KDSP: TCP + custom frame header + raw H.264) to ijkplayer (FFmpeg 3.4) as a custom URLProtocol, with a Python test-stream server (weak-network simulation included) and an Android demo app, verified on real hardware.
- [KDSP for AndroidX Media3](https://github.com/kpld/kdsp-media3-demo) — the same private protocol implemented on Media3/ExoPlayer with a custom `DataSource` and `Extractor`, decoding via system MediaCodec. One protocol, three player stacks.
- [KDSP on GSYVideoPlayer](https://github.com/kpld/kdsp-gsy-demo) — the same protocol ported into the FFmpeg inside GSYVideoPlayer's ijkplayer fork (FFmpeg 5.1), with the patch points, a demo module and the test server. Verified on a real device.
- [StreamProbe](https://github.com/kpld/flutter-stream-probe) — a Flutter streaming player and diagnostics tool for Android phones and Android TV. The UI is Flutter; playback runs on a hand-written Kotlin Media3 layer bridged via Platform Channels — no player plugin. RTSP/HLS/DASH/MP4 playback with a live diagnostics HUD (first-frame latency, codec, bitrate, dropped frames, rebuffering), M3U import, auto-reconnect, and full D-pad remote navigation. Verified on an HK1 BOX set-top box (S905X3, Android 9) and an Android phone; release APKs for armeabi-v7a / arm64-v8a / x86_64.

These mirror real work: for a private-cloud video communication product I architected the server services and led the PC and mobile clients end to end — protocol adaptation, multi-protocol streaming, audio/video capture and encode/decode, echo cancellation, NAT traversal, RTP/RTSP/RTMP alongside WebRTC — and customized ijkplayer with proprietary-protocol support.

**Android TV / set-top box & device tools (Kotlin / Android Enterprise)**

- [BoxAdbTool](https://github.com/kpld/BoxAdbTool) — a developer-focused ADB debugging assistant for Android TV / set-top boxes: LAN ADB connection, live logcat with filtering, preset shell diagnostics (storage, memory, network, device info), APK install/uninstall and app management. Verified against an HK1 BOX (S905X3, Android 9).
- [KioskDemo](https://github.com/kpld/KioskDemo) — an Android Enterprise device-owner / kiosk lockdown demo in Kotlin: lock task mode, PIN exit, user-restriction toggles, boot auto-start. Verified in screen-pinning mode on Android 15; full device-owner provisioning is documented for a spare/factory-reset device.

**Desktop tools (C++ / Qt / Rust / MFC)**

- [HexEditor](https://github.com/kpld/HexEditor) — an HxD-style hex editor built for very large files: memory-mapped I/O opens multi-GB files instantly, and a piece-table editing model keeps memory use flat regardless of file size. One codebase on Windows, Linux and macOS, with an 8-platform CI matrix. The work produced bug fixes that were merged upstream into the SOUI UI framework it builds on.
- [CodeEditor2](https://github.com/kpld/CodeEditor2) — a C++ text editor (SOUI + Scintilla) with tree-sitter syntax highlighting for 322 languages, grammar libraries runtime-loaded per language (the full grammar set is ~259 MB — coverage has a size cost).
- [CodeEditor](https://github.com/kpld/CodeEditor) — its lightweight sibling: the same SOUI + Scintilla editor shell with Scintilla lexers (71 languages), shipping as a 1.3 MB executable plus the SOUI framework DLLs (~6.5 MB in total). Same editor, two highlighting architectures, opposite ends of the size/coverage trade-off.
- [QSSEditor](https://github.com/kpld/QSSEditor) — a Qt stylesheet (QSS) editor with live preview, hand-ported from a PyQt original to C++/Qt.
- [FileCensus](https://github.com/kpld/FileCensus) — a strictly read-only metadata census for large file systems (C++17 + Qt 6): scans local drives and UNC shares without ever opening a scanned file, with extension/category rollups, Top-50 folders, Top-100 files and CSV/JSON reports. A real scan covered 847,137 files / 93.27 GB in 23.79 s.
- [CodeAny fork](https://github.com/kpld/codeany) — actively maintained fork of CodeAny, a desktop AI client built in Rust with GPUI — AI product work on a modern Rust stack, released for six platforms. Root-caused streaming-reply CPU at 95.8–98.6% on a 2013 4 GB MacBook Air (infinite repeat animations forcing full-window redraws every frame) and cut it to 2.8–3.8%, WindowServer ~21% → 1.8%. [Write-up](https://kpld.github.io/2026/12/26/the-spinner-was-the-bug/).
- [QGroundControl custom overlay](https://github.com/kpld/qgroundcontrol-custom-overlay) — QGroundControl built from source (Qt 6.12.0, MSVC 2022), customized through upstream's `custom/` mechanism, and verified against PX4 SITL with a five-waypoint autonomous mission and auto-landing.
- Production Qt software for managing wireless mesh-network (ad-hoc) devices — sole designer/developer, cross-platform, multi-language UI, used by non-developer operators (company-internal, not public).

## Background in brief

- **2026–present** — Freelance software engineer: streaming players, Android TV / native Android, and C++/Qt/Rust desktop work for clients worldwide
- **2023–2026** — Qt software engineer: mesh-network (ad-hoc) management software and internal tools
- **2018–2023** — Senior engineer, private-cloud video communication: server service architecture, PC client lead, then mobile port lead
- **2010–2018** — Client department manager, Android set-top boxes & TVOS: NDK/Java players, streaming download proxy, Android framework and OS customization, Linux kernel configure/compile/trim, GStreamer pipeline work
- **Earlier** — SCADA client software for oil & gas pipeline monitoring (Windows/Linux); CAD software for computer-controlled cutting machines; embedded platform work on AT91RM9200 (ARM9)

## Core skills

C/C++ · FFmpeg internals · ijkplayer · AndroidX Media3 / ExoPlayer · RTSP / RTP / RTCP · HLS / DASH · Android NDK / JNI · Kotlin · Flutter / Dart · Android TV · Qt / QML · Rust · CMake · GitHub Actions CI · Linux user-space · MFC · Free Pascal / Delphi

## Work with me

Available for freelance projects — [Upwork profile](https://www.upwork.com/freelancers/~0176a0ae7100731865) · Writing on streaming-player engineering at [kpld.github.io](https://kpld.github.io/)
