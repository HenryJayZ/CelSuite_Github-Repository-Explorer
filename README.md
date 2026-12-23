<p align="center">
  <img src="icon.webp" width="120" style="border-radius: 28px" alt="CelSuite Repo Explorer"/>
</p>
<h1 align="center">CelSuite — GitHub Repository Explorer</h1>
<p align="center"><b>Windows-Explorer-grade file management for GitHub repos — now rebuilt as a native Kotlin + Jetpack Compose Android app and a native PySide6/Nuitka desktop edition. Upload, move, rename, delete, preview, edit — every action lands as a single clean atomic commit.</b></p>
<p align="center">
  <img src="https://img.shields.io/badge/RELEASE-v2612.21.1-ff4d4d?style=for-the-badge" alt="release"/>
  <img src="https://img.shields.io/badge/PLATFORM-WINDOWS%20%7C%20LINUX%20%7C%20ANDROID-0067c0?style=for-the-badge" alt="platform"/>
  <img src="https://img.shields.io/badge/STACK-KOTLIN%20COMPOSE%20%7C%20PYSIDE6%20%2B%20NUITKA-6ccb5f?style=for-the-badge" alt="stack"/>
  <img src="https://img.shields.io/badge/LICENSE-PROPRIETARY-8a8a8a?style=for-the-badge" alt="license"/>
</p>
<img src="banner.webp" width="100%" style="border-radius: 14px" alt="banner"/>

## Overview

**CelSuite GitHub Repository Explorer** is now a native repo workspace — Kotlin + Jetpack Compose on Android, Python + PySide6/Nuitka on desktop (the original HTML app remains in the legacy release):

- **Explorer Shell:** Tabs, Nemo-style split panes (F3/F4), breadcrumbs, sidebar rails, marquee + touch selection, context menus, icons/details views.
- **Real Git Writes:** Uploads, moves, renames, deletes & text edits compile into atomic blob → tree → commit → ref transactions; name conflicts ask instead of guessing.
- **Local Cache:** Trees, text blobs & thumbnails live in a content-addressed local cache; cached repos open instantly and only refresh on Retry/Refresh.
- **Preview Pipeline:** Images, sanitized SVG rendering, audio/video/font info cards and an inline text editor.
- **Safety Rails:** Encrypted token at rest, password-manager login, READ ONLY mode, full system logs.

## Downloads & Releases

Two generations are available on the Releases tab:

### Native Edition — `v2612.23.0` (Latest)
| Platform | Download Asset | Type | Description |
| :-- | :-- | :-- | :-- |
| 📱 **Android** | `CelSuite-RepoExplorer-v2612.23.0.apk` | Native Kotlin + Jetpack Compose | **2.1 MB R8-minified release build**; package `HenryJayZ.CelSuite.RepoExplorer`, launcher label **Cel.Repo Exp**; adaptive `#120B24` icon + legacy mipmaps |
| 🐧 **Linux** | `Cel.RepoExp-PC-v2612.23.0-linux-x86_64.tar.xz` | Nuitka standalone | Extract and run `Cel.RepoExp.dist/Cel.RepoExp` |
| 🐧 **Linux** | `Cel.RepoExp-PC-v2612.23.0-linux-x86_64` | Nuitka onefile | `chmod +x` and launch directly |
| 🪟 **Windows** | `Cel.RepoExp-PC-v2612.23.0-windows-x64.exe` / `.zip` | Nuitka | Windows onefile and standalone builds |

Native edition highlights:
- **Android:** Kotlin + Compose, OkHttp GitHub REST/Git Data API, Android Keystore AES-GCM token storage, content-addressed local cache, nine themes + Liquid Glass + wallpaper engine, releases browser, marquee repo picker, file GitHub-link actions, adaptive icon per the CelSuite specification (512px artwork, `#120B24` background, 92dp foreground in 108dp canvas, 48–192px legacy fallbacks).
- **Desktop:** Python + PySide6 native widgets (no WebView), slim Nuitka standalone/onefile builds, same atomic commit + preview/edit + cache + themes feature set.
- **Verified:** Android Gradle unit/Robolectric tests, Firebase Test Lab instrumentation walkthrough (18 screens) + Robo suite on Android 16 (API 36), PC pytest suite (16 passed), PC offscreen smoke test, and Nuitka Linux/Windows smoke tests.

### Legacy HTML / WebView Edition — `v269.28.0`
| Platform | Download Asset | Type | Description |
| :-- | :-- | :-- | :-- |
| 📱 **Android** | `CelSuite-RepoExplorer-v269.28.0.apk` | WebView shell | Previous HTML-wrapper APK |
| 🪟 **Windows** | `CelSuite-RepoExplorer-Windows-Portable.exe` | Single File | WebView2 portable executable |
| 🪟 **Windows** | `CelSuite-RepoExplorer-Windows-Standalone.zip` | Standalone Folder | WebView2 standalone folder |
| 🐧 **Linux** | `CelSuite-RepoExplorer-Linux-Portable.bin` | AppImage | Previous Tauri/AppImage build |
| 🐧 **Linux** | `CelSuite-RepoExplorer-Linux-Standalone.deb` | Debian Package | Previous Tauri/deb build |
| 📄 **Any OS** | `CelSuite-RepoExplorer-v269.28.0.html` | Single File | Original obfuscated HTML app |
| 🗜️ **Any OS** | `CelSuite-RepoExplorer-v269.28.0-Portable.zip` | Web Pack | Original html + assets pack |

👉 **[Download the Latest Native Release (v2612.23.0)](https://github.com/HenryJayZ/CelSuite_Github-Repository-Explorer/releases/tag/v2612.23.0)**

---

## Key Features

- **Atomic Commits:** Every mutation is one clean Git commit via the Git Data API — no force-pushes, no mess.
- **Tabs & Split Panes:** Windows 11 tabs with Linux-Mint-Nemo instant split (F3 / F4), drag between panes.
- **Desktop-Grade Selection:** Marquee draw-box, Shift ranges, Ctrl combos, long-press hold-drag on touch.
- **Cache Cloud:** Per-repo pinning; retry-only updates; commits refresh the cache themselves.
- **Nine Themes:** Dark, OLED Dark, Light, CelSuite Red, Sunset, Ocean, Violet, Forest, Matrix + Liquid Glass modifier.
- **Wallpaper Engine:** Custom image behind every theme with tint slider or full disable.
- **Encrypted Credentials:** Token encrypted at rest; login form speaks to your browser's password manager.
- **READ ONLY Mode:** Any public repo opens browsable; writes disable themselves without push rights.
- **System Logs:** Every API call, error and stack trace inspectable in-app.

## How It Works

    Android (Kotlin + Compose) / PC (PySide6 + Nuitka)      GitHub Git Data API
               │                                                     │
               ├──── GET tree (recursive, cached) ─────────────────>│  Instant open / offline
               ├──── POST blobs (base64 upload) ────────────────────>│  Uploads
               ├──── POST tree (base_tree + deltas) ───────────────>│  Move / rename / delete
               ├──── POST commit + PATCH ref ──────────────────────>│  Atomic save
               └──── local cache ← trees / blobs / thumbs ──────────┘

## Quick Setup

### Android
1. Install `CelSuite-RepoExplorer-v2612.21.1-debug.apk` (allow unknown sources once).
2. Open **Cel.Repo Exp**, sign in with username + PAT, pick a repo. Done.

### PC (Windows / Linux)
1. Download the Nuitka onefile binary or the standalone archive from Releases.
2. Run `Cel.RepoExp` / `Cel.RepoExp.exe` (no WebView, no browser runtime required).
3. Sign in with a classic `repo` token or fine-grained **Contents: Read & write**.

### Developer build
- Android: `gradle :app:assembleDebug :app:testDebugUnitTest`
- PC: `cd "PC Version" && python3 -m pytest tests -q && python3 build_nuitka.py --target standalone --upx --jobs 4`

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for full version history and release notes, including the native `v2612.21.1` conversion.

## License

Proprietary — © 2026 HenryJayz. All rights reserved. This repository contains documentation and release artifacts only; all build machinery lives in a private factory. Redistribution of unmodified binaries is welcome, claiming them as yours is not.

<img src="banner_footer.webp" width="100%" style="border-radius: 14px" alt="footer"/>
<p align="center"><sub>Part of the <b>CelSuite</b> family — programs you didn't know you needed. Built late-night by HenryJayz with an AI co-dev who negotiated her credit into the About dialog.</sub></p>
