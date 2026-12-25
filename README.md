# K+

**K+** is a fork of [Kototoro](https://github.com/Kototoro-app/Kototoro) focused on polishing and expanding the **iOS** app — starting with full English localization across every screen, extension list, and system shortcut, and adding new K+ features on top of Kototoro's embedded OpenJDK Mobile Zero extension runtime.

![App Icon](metadata/en-US/icon.png)

[![Releases](https://img.shields.io/github/v/release/benjamin-brinkerhoff/k-plus?include_prereleases&label=K%2B%20Releases)](https://github.com/benjamin-brinkerhoff/k-plus/releases)
[![Upstream](https://img.shields.io/badge/upstream-Kototoro-blue)](https://github.com/Kototoro-app/Kototoro)
[![Docs](https://img.shields.io/badge/docs-hub-blue)](https://kototoro-app.github.io/Kototoro/)

> [!NOTE]
> **Project status:** K+ is based on [Kototoro](https://github.com/Kototoro-app/Kototoro) (Apache 2.0). Originally derived from Kotatsu, Kototoro is an independent, Compose-first multi-format reading and playback platform supporting manga, novels, and video. A shared Kotlin Multiplatform core also powers the **Windows** and **iOS** apps.

## Why K+ / Core Features

- **English-first iOS experience** — removes hardcoded Chinese language names (`ExtensionLanguage` uses your device locale), fixes mistranslated labels (such as "Apply" → "App"), and adds 210+ English translations across `Localizable.xcstrings` and `AppShortcuts.xcstrings`
- **One app for manga, novels, and video** — with an embedded OpenJDK Mobile Zero JVM on iOS to run Mihon, Tsundoku / NovelSourcery, and Aniyomi extensions directly
- **Local automatic OCR + translation** directly inside the reader
- **Video super-resolution** (Anime4K / NCNN), DLNA casting, subtitle and audio track selection
- **Tracking discovery** across MAL, Kitsu, AniList, Bangumi, Shikimori, and MangaUpdates
- **Broad source support:** Mihon, Aniyomi, IReader, Legado, TVBox, CloudStream3 extensions + dynamic parsers
- **Custom media Spaces** — built-in Manga, Novel, and Anime spaces, plus user-defined scopes filtered by content type, language, and source
- **Local file import:** CBZ, EPUB, TXT, MKV, MP4 and more
- **Built-in browser** with Cloudflare challenge handling
- **Reading statistics, quick-access widget, LAN pairing, WebDAV sync, and backups**

## Platforms

| Platform | Status | Package |
| --- | --- | --- |
| iOS / iPadOS | Primary K+ focus | Unsigned IPA for sideloading (AltStore / SideStore) |
| Android | Upstream (Kototoro) | APK |
| Windows x64 | Upstream (Kototoro) | Portable ZIP, per-user MSI |

Windows and iOS share Android's database, backup format, source protocol, and reader logic. Both run Mihon, Tsundoku, and Aniyomi extensions plus kototoro / kotatsu / UMA parser plugins in a JVM — bundled with the Windows app and embedded (OpenJDK Mobile Zero) in the iOS app. iOS also runs Apple CMS / TVBox sources natively. See [Windows & iOS](https://kototoro-app.github.io/Kototoro/platforms) for full details.

## Start Here

- Download the latest **K+** iOS build from [Releases](https://github.com/benjamin-brinkerhoff/k-plus/releases)
- Read the upstream [Documentation Website](https://kototoro-app.github.io/Kototoro/)
- Follow [Getting Started](https://kototoro-app.github.io/Kototoro/getting-started) for setup instructions
- Learn the core product surface in [Reader Features](https://kototoro-app.github.io/Kototoro/reader-features)
- Set up [Automatic Translation](https://kototoro-app.github.io/Kototoro/automatic-translation)
- Set up [Source Integrations](https://kototoro-app.github.io/Kototoro/source-integrations)
- Set up [WebDAV Sync](https://kototoro-app.github.io/Kototoro/webdav-sync)
- Check [FAQ](https://kototoro-app.github.io/Kototoro/faq) and [Troubleshooting](https://kototoro-app.github.io/Kototoro/troubleshooting) if something does not work
- See [Development](https://kototoro-app.github.io/Kototoro/development) and [Contributing](https://kototoro-app.github.io/Kototoro/contributing) if you want to build or contribute

## External Source Ecosystems

K+ supports several external source ecosystems: Mihon, Aniyomi, IReader, Legado, TVBox, and CloudStream. The app does not ship or recommend any specific third-party repository.

To add a repository, open `Settings -> Content Sources` and use the repository / import JSON flow described in [Source Integrations](https://kototoro-app.github.io/Kototoro/source-integrations).

## Screenshots

### iOS

<div align="center">
    <img src="./docs/public/screenshots/ios/1.png" alt="iOS library" width="190"/>
    <img src="./docs/public/screenshots/ios/2.png" alt="iOS details page" width="190"/>
    <img src="./docs/public/screenshots/ios/3.png" alt="iOS manga reader" width="190"/>
    <img src="./docs/public/screenshots/ios/4.png" alt="iOS novel reader" width="190"/>
    <br/>
    <img src="./docs/public/screenshots/ios/5.png" alt="iOS video player" width="600"/>
</div>

### Android

<div align="center">
    <img src="./metadata/en-US/images/phoneScreenshots/1.png" alt="Favorites shelf" width="190"/>
    <img src="./metadata/en-US/images/phoneScreenshots/2.png" alt="Details page" width="190"/>
    <img src="./metadata/en-US/images/phoneScreenshots/3.png" alt="Manga reader" width="190"/>
    <img src="./metadata/en-US/images/phoneScreenshots/4.png" alt="Novel reader" width="190"/>
    <br/>
    <img src="./metadata/en-US/images/phoneScreenshots/5.png" alt="Video player with subtitles" width="600"/>
</div>

### macOS

<div align="center">
    <img src="./docs/public/screenshots/macos/1.png" alt="macOS favourites shelf" width="800"/>
    <br/>
    <img src="./docs/public/screenshots/macos/2.png" alt="macOS details page" width="398"/>
    <img src="./docs/public/screenshots/macos/3.png" alt="macOS manga reader" width="398"/>
</div>

*All titles, covers, pages, text, and video in these screenshots are fictional demo content generated by [`scripts/readme_screenshots`](scripts/readme_screenshots/README.md).*

## Contributing

Issues and pull requests are welcome.

## Disclaimer

The developer(s) of this open-source application have no affiliation with any content providers, nor do they maintain or govern any extension repositories. This application hosts and bundles zero content. All content parsing is strictly provided by user-installed, third-party extensions and sources. The developers assume no liability or responsibility for any content accessed through user-configured endpoints.

## License

```text
Copyright © 2024-2026 Kototoro Open Source Project

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
```

## Acknowledgements

- [Kototoro-app/Kototoro](https://github.com/Kototoro-app/Kototoro) — upstream project K+ is forked from
- [Mihon](https://github.com/mihonapp/mihon)
- [Yomihon](https://github.com/yomihon/yomihon)
- [KotatsuApp/Kotatsu](https://github.com/KotatsuApp/Kotatsu) as the original source/UI base that Kototoro was initially derived from
- [kotatsu-redo](https://github.com/Kotatsu-Redo/Kotatsu-Redo) for automatic background handling of Cloudflare detection and e-ink reading mode
- [Venera](https://github.com/venera-app/venera)
- [Kazumi](https://github.com/Predidit/Kazumi)
- [Light Novel Yuedu Source](https://github.com/ZWolken/Light-Novel-Yuedu-Source)
- [legado-with-MD3](https://github.com/HapeLee/legado-with-MD3)
- [RealCUGAN-ncnn-Android](https://github.com/omeshi1/RealCUGAN-ncnn-Android)
- [manga-translator-ui](https://github.com/hgmzhn/manga-translator-ui)
- [BiliPai](https://github.com/jay3-yy/BiliPai) for inspiring video super-resolution
- [DropSauce](https://github.com/HuzaifaKhalid1311/DropSauce) for inspiring Google Drive sync
- [AndroidLiquidGlass](https://github.com/Kyant0/AndroidLiquidGlass) for the liquid glass (backdrop) effect
- [Futon](https://github.com/AppFuton/Futon) for inspiring the global tag blacklist feature

## Contact

- K+ Issues: [Issue Tracker](https://github.com/benjamin-brinkerhoff/k-plus/issues)
- Upstream Kototoro Discord: [Join Server](https://discord.gg/xBXvPz7tr7)
- Upstream Kototoro Issues: [Issue Tracker](https://github.com/Kototoro-app/Kototoro/issues)
