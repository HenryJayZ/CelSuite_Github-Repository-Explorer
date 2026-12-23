<p align="center">
  <img src="https://raw.githubusercontent.com/HenryJayZ/CelSuite_Github-Repository-Explorer/main/icon.webp" width="130" alt="CelSuite Repo Explorer" />
</p>
<h1 align="center">CelSuite Repo Explorer · v2612.23.0</h1>
<p align="center"><b>Native Kotlin + Compose on Android · Native PySide6 + Nuitka on desktop</b></p>
<p align="center">
  <img src="https://img.shields.io/badge/RELEASE-v2612.23.0-ff4d4d?style=for-the-badge" alt="release"/>
  <img src="https://img.shields.io/badge/PLATFORM-ANDROID%20%7C%20WINDOWS%20%7C%20LINUX-0067c0?style=for-the-badge" alt="platform"/>
</p>
<img src="https://raw.githubusercontent.com/HenryJayZ/CelSuite_Github-Repository-Explorer/main/banner.webp" width="100%" alt="CelSuite Repo Explorer banner" />

---

## v2612.23.0 — Releases, links & polish

- **Open in Browser / Copy GitHub Link** in the file long-press menu.
- **Releases browser** with notes, assets and download links for any repo.
- **Return to repo picker** from the account menu.
- **Marquee repo names** on the picker when they overflow.

---

## CelSuite Repo Explorer v2612.21.1 — Native at Last

The single-file HTML explorer grows up into two truly native editions: a **Kotlin + Jetpack Compose Android app** and a **PySide6 desktop workspace frozen with Nuitka**.

### 📱 Android APK (small release build)
- `CelSuite-RepoExplorer-v2612.21.1.apk` is the **R8-minified, resource-shrunk release build (2.1 MB)** instead of the 18 MB debug APK.
- Package `HenryJayZ.CelSuite.RepoExplorer`, launcher label **Cel.Repo Exp**, version `v2612.21.1` (versionCode 2612211), minSdk 24 / targetSdk 36.
- Signed with the CelSuite debug certificate so it sideloads cleanly; it is not a Play Store upload key.
- Adaptive launcher icon per the CelSuite spec: 512×512 artwork, solid `#120B24` background, 92dp foreground inside the 108dp canvas, plus 48/72/96/144/192px legacy mipmaps.
- OkHttp GitHub REST + Git Data API client, Android Keystore AES-GCM token storage, content-addressed local cache, nine themes + Liquid Glass + wallpaper engine.

### 🖥️ Native PC (Nuitka)
| Platform | Asset | Type |
| :-- | :-- | :-- |
| 🐧 Linux | `Cel.RepoExp-PC-v2612.21.1-linux-x86_64` | Nuitka onefile (`chmod +x` and run) |
| 🐧 Linux | `Cel.RepoExp-PC-v2612.21.1-linux-x86_64.tar.xz` | Nuitka standalone |
| 🪟 Windows | `Cel.RepoExp-PC-v2612.21.1-windows-x64.exe` | Nuitka onefile |
| 🪟 Windows | `Cel.RepoExp-PC-v2612.21.1-windows-x64.zip` | Nuitka standalone |

No WebView2/Tauri/Electron anywhere: real Qt widgets via PySide6.

### Included features
Encrypted saved accounts, repo picker with favourites/branches/new repo/open other, tabs, split vertical/horizontal panes, icons/details browsers, breadcrumbs, sidebar quick/recent/bookmarks/info, previews (text, sanitized SVG, image, media info), inline editing, atomic commits (new folder/upload/rename/delete/copy/cut/paste/move/edit), Replace/Keep both/Skip conflict resolution, whole-repo search, properties, logs, help, nine themes, wallpaper engine and per-repo cache pins with offline fallback.

### Verification
- Android release APK: Firebase Test Lab Robo on Android 16 / API 36 — **passed**. (The FTL instrumentation harness cannot run against an R8-minified APK; the debug build's 16-screen walkthrough passed earlier.)
- Android unit + Robolectric tests: passed.
- PC: `pytest` 15 passed; `--smoke-test` passed in source, Nuitka Linux standalone/onefile and Nuitka Windows standalone/onefile builds.

### SHA-256
```
b32da9a3eb87385ea690f892f38b06891842eacd6549f03d8d2ca10a7eec3873  CelSuite-RepoExplorer-v2612.21.1.apk
3c2d837e49df5d8fc016d76e6c67f2eada6782676e858fee99fe438cdc82d66c  Cel.RepoExp-PC-v2612.21.1-windows-x64.exe
42b674cc27ef79f75f1f6926caefe81d7f8f71ef6b2bcdffdd89ecd37a1141a4  Cel.RepoExp-PC-v2612.21.1-windows-x64.zip
40475b36ee151c3534f5bfc3e48f34daab1de1fdc7220221369211804f07c50a  Cel.RepoExp-PC-v2612.21.1-linux-x86_64
8c3507d5191ef08205fd6150896ae8d8a0ea512b35e37776e691d77d60d38f29  Cel.RepoExp-PC-v2612.21.1-linux-x86_64.tar.xz
```

See [CHANGELOG.md](https://github.com/HenryJayZ/CelSuite_Github-Repository-Explorer/blob/main/CHANGELOG.md) and [RELEASE_NOTES.md](https://github.com/HenryJayZ/CelSuite_Github-Repository-Explorer/blob/main/RELEASE_NOTES.md).

---

<img src="https://raw.githubusercontent.com/HenryJayZ/CelSuite_Github-Repository-Explorer/main/banner_footer.webp" width="100%" alt="CelSuite Repo Explorer footer" />

<p align="center"><sub>Part of the <b>CelSuite</b> family — programs you didn't know you needed. Built with love by HenryJayz.</sub></p>


---

<img src="https://raw.githubusercontent.com/HenryJayZ/CelSuite_Github-Repository-Explorer/main/banner_footer.webp" width="100%" alt="CelSuite Repo Explorer footer" />

<p align="center"><sub>Part of the <b>CelSuite</b> family — programs you didn't know you needed. Built with love by HenryJayz.</sub></p>
