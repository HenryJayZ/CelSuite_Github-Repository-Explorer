## v2612.21.1 — "Native at Last"

The single-file HTML explorer grows up into two truly native editions: a Kotlin + Jetpack Compose Android app and a PySide6 desktop workspace frozen with Nuitka.

- **Android:** package `HenryJayZ.CelSuite.RepoExplorer`, launcher label `Cel.Repo Exp`, `v2612.21.1` (2612211), adaptive `#120B24` icon with 92dp foreground in 108dp canvas + legacy mipmaps, Material3/Compose Liquid Glass chrome, nine themes, wallpaper engine, local cache, Keystore-backed token storage.
- **PC:** Python 3 + PySide6 native widgets (no embedded browser), Nuitka slim standalone and onefile builds; Windows/Linux CI workflow included in source.
- **Core:** every HTML feature ported — atomic Git Data API commits, conflict Replace/Keep both/Skip, previews (text/SVG/image/media), editor, search, properties, logs, help, sidebar rails, split panes, shortcuts.
- **Verification:** Android 6 unit tests + FTL instrumentation (16 screens) + FTL Robo on Android 16; PC 15 pytest tests + smoke test in source and frozen builds.

### Assets
| Platform | Asset | Type |
| :-- | :-- | :-- |
| 📱 Android | `CelSuite-RepoExplorer-v2612.21.1.apk` | Native Kotlin APK — 2.1 MB R8 release build |
| 🐧 Linux | `Cel.RepoExp-PC-v2612.21.1-linux-x86_64` | Nuitka onefile |
| 🐧 Linux | `Cel.RepoExp-PC-v2612.21.1-linux-x86_64.tar.xz` | Nuitka standalone |
| 🪟 Windows | `Cel.RepoExp-PC-v2612.21.1-windows-x64.exe` / `.zip` | Nuitka onefile / standalone |
| 📄 Docs | `README.md`, `CHANGELOG.md`, `RELEASE_NOTES.md` | Updated |


One pass, four wounds closed: native shells for the whole matrix, obfuscated shipping, a sibling-exact README, and the wallpaper fix retained.

- **Native shells:** Windows portable exe + standalone zip (WebView2), Linux AppImage + deb (Tauri v2), Android signed APK (WebView) — built by Actions on every tag
- **Obfuscated shipping:** the repo and every release asset now carry obfuscated bytes; the readable master stays local-only
- **README:** rebuilt to the exact CelSuite sibling template (icon/badge header removed — siblings don't ship one)
- **Wallpaper:** `file://` probe retained so the single-file build renders its wallpaper straight from disk
- **Version:** strings bumped to 269.26.3, SALT untouched (saved logins stay valid)

### Assets

| Platform | Download Asset | Type | Description |
| :-- | :-- | :-- | :-- |
| 📱 **Android** | `CelSuite-RepoExplorer-v269.26.3.apk` | Mobile App | WebView shell, works offline, tiny |
| 🪟 **Windows** | `CelSuite-RepoExplorer-Windows-Portable.exe` | Single File | WebView2 portable executable (zero install, double-click to run) |
| 🪟 **Windows** | `CelSuite-RepoExplorer-Windows-Standalone.zip` | Standalone Folder | Unzip and run for instant cold-boot startup |
| 🐧 **Linux** | `CelSuite-RepoExplorer-Linux-Portable.bin` | AppImage | `chmod +x` and launch directly |
| 🐧 **Linux** | `CelSuite-RepoExplorer-Linux-Standalone.deb` | Debian Package | `sudo dpkg -i` and go |
| 📄 **Any OS** | `CelSuite-RepoExplorer-v269.26.3.html` | Single File | The entire app, obfuscated, double-click anywhere |
| 🗜️ **Any OS** | `CelSuite-RepoExplorer-v269.26.3-Portable.zip` | Web Pack | html + icon + wallpaper for your own server |
