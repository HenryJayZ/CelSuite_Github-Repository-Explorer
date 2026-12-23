# Changelog

## v2612.23.0 — Releases, links & polish
- **File context menu:** Open in Browser and Copy GitHub Link for the selected file/folder on its current branch.
- **Releases browser:** explore any repository's GitHub releases with notes, tags, asset list/sizes and download links, plus an open-release-page shortcut.
- **Return to repository picker** from the Android account menu and the PC account menu.
- **Marquee repo names** on the Android repository picker (and desktop picker rows) when the text overflows.
- Version bumped to v2612.23.0 (Android versionCode 2612230, PC internal 2612.23.0); release APK is R8-minified (2.1 MB) and Robo-verified.
- **Verified:** Android Gradle unit/Robolectric tests, FTL instrumentation walkthrough (18 screens) + Robo on Android 16 (API 36), PC pytest (16 passed), PC smoke test (11 dialogs), Nuitka Linux/Windows smoke tests.

## v2612.21.1 — Native Kotlin + Nuitka Edition
- **Android rewritten natively** in Kotlin + Jetpack Compose (no WebView): package `HenryJayZ.CelSuite.RepoExplorer`, launcher label `Cel.Repo Exp`, version `v2612.21.1` (versionCode 2612211). Release APK is R8-minified/resource-shrunk to **2.1 MB** and Robo-verified on Android 16.
- **Adaptive launcher icon** following the CelSuite spec: 512×512 `drawable-nodpi/ic_cellium_brand.png` from `icon.webp`, solid `#120B24` background shape, `<layer-list>` foreground placing artwork at 92dp×92dp inside the 108dp canvas, `<adaptive-icon>` XML for both launcher variants, and 48/72/96/144/192px legacy PNG fallbacks in `mipmap-mdpi`…`xxxhdpi`.
- **Native desktop rewritten** in Python + PySide6 with slim **Nuitka** standalone/onefile packaging (no WebView2/Tauri/Electron); Linux and Windows binaries are attached to the release.
- **Full feature parity:** encrypted saved accounts, repo picker with favourites/branches/new repo/open other, tabs, split vertical/horizontal panes, icons/details browsers, breadcrumbs, sidebar quick/recent/bookmarks/info, previews (text, SVG, image, media info), inline editing, atomic Git Data API commits (new folder/upload/rename/delete/copy/cut/paste/move/edit), conflict resolution, whole-repo search, properties, logs, help, nine themes + Liquid Glass + wallpaper engine, content-addressed cache with per-repo pins and offline fallback.
- **Verified:** Gradle unit/Robolectric tests, Firebase Test Lab instrumentation walkthrough (16 screens) + Robo suite on Android 16 (API 36), PC pytest suite (15 passed), PC offscreen smoke test, Nuitka Linux standalone/onefile smoke tests.

## v269.26.3
- Native shells added to the asset matrix: Windows single-file portable exe (WebView2), Linux AppImage + deb (Tauri v2), Android signed APK — all produced by Actions on every tag
- Shipping builds are now obfuscated (control-flow flattening + base64 string array); the readable master stays local-only and is never committed
- README rebuilt to the exact CelSuite sibling template (icon/badge header dropped — siblings don't have one)
- Wallpaper `file://` probe retained (`new Image()` instead of `fetch`) so the single-file build shows its wallpaper straight from disk
- Version strings bumped to 269.26.3 (SALT untouched — saved logins stay valid)

## v269.26.2
- Finalized shipping build: wallpaper engine (tint / change / disable), Liquid Glass modifier (Dark, Light, OLED only), professional About & credits
- Fixed: marquee listener leak, OS file-drop on empty panes, sort desync across split panes, stale branch cache on Retry
- Perf: Web Worker base64 encoding, 400-node render cap with "Show more", thumbnail LRU prune, live API rate-limit chip

## v269.26.1
- Tabs + Nemo-style split view, READ ONLY mode, favourites, recents rail, global repo search, internal clipboard (copy/cut/paste), properties dialog, live animated SVG preview, OLED Dark theme, password-manager login form, encrypted token store v3

## v269.26.0
- Cache cloud (trees / blobs / thumbs / meta) with per-repo pins and retry-only refresh, 3-way conflict dialog (replace / keep both / skip), touch long-press drag with stacked-cards ghost, mobile shell + hamburger

## v269.22.0
- Explorer core: atomic commit engine (blob → tree → commit → ref), preview pipeline incl. font type-specimens, shimmer loaders, context menus, bookmarks

## v0
- The 2am prototype that started all of this, built in one late-night session with an AI co-dev. She insists on the record; the record complies.
