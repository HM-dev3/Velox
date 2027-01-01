<p align="center">
  <img src="./logo.png" alt="Velox Logo" width="150" />
</p>

<h1 align="center">VELOX</h1>

<p align="center">
  <strong>The monochrome Liquid-Glass media downloader, torrent client, LAN sharer, and local FFmpeg studio — for Android &amp; Windows.</strong>
</p>

<p align="center">
  <a href="https://github.com/HM-dev3/Velox/releases/latest"><img src="https://img.shields.io/github/v/release/HM-dev3/Velox?style=flat-square&labelColor=0A0A0C&color=3A3A40" alt="Latest release" /></a>
  <img src="https://img.shields.io/badge/Android-7.0%2B-3A3A40?style=flat-square&labelColor=0A0A0C&logo=android&logoColor=white" alt="Android 7.0+" />
  <img src="https://img.shields.io/badge/Windows-10%20%2F%2011%20x64-3A3A40?style=flat-square&labelColor=0A0A0C&logo=windows11&logoColor=white" alt="Windows x64" />
  <img src="https://img.shields.io/badge/Ads-Zero-3A3A40?style=flat-square&labelColor=0A0A0C" alt="Zero ads" />
</p>

<p align="center">
  <a href="https://github.com/HM-dev3/Velox/releases/latest/download/Velox-Promo-v3.mp4">
    <img src="media/promo-poster.jpg" alt="Watch the Velox promo film" width="300" />
  </a>
  <br />
  <a href="https://github.com/HM-dev3/Velox/releases/latest/download/Velox-Promo-v3.mp4"><strong>▶ Watch the Velox promo film</strong></a>
</p>

---

## Download

| Platform | File | Notes |
|---|---|---|
| **Android** | [`Velox-v1.0.5-universal.apk`](https://github.com/HM-dev3/Velox/releases/latest/download/Velox-v1.0.5-universal.apk) | **Recommended.** One APK for every Android 7.0+ device (ARM64 + ARMv7). |
| **Android** | [`Velox-v1.0.5-arm64-v8a.apk`](https://github.com/HM-dev3/Velox/releases/latest/download/Velox-v1.0.5-arm64-v8a.apk) | 64-bit ARM devices (smaller download). |
| **Android** | [`Velox-v1.0.5-armeabi-v7a.apk`](https://github.com/HM-dev3/Velox/releases/latest/download/Velox-v1.0.5-armeabi-v7a.apk) | 32-bit ARM devices. |
| **Windows** | [`Velox-Setup-x64.exe`](https://github.com/HM-dev3/Velox/releases/latest/download/Velox-Setup-x64.exe) | Windows 10 / 11 x64 installer (Start Menu, optional `.torrent` / `magnet:` associations). |
| **Windows** | [`Velox-Windows-x64-Portable.zip`](https://github.com/HM-dev3/Velox/releases/latest/download/Velox-Windows-x64-Portable.zip) | Portable build — extract and run `velox.exe`, no installation required. |
| **All** | [`SHA256SUMS.txt`](https://github.com/HM-dev3/Velox/releases/latest/download/SHA256SUMS.txt) | SHA-256 checksums for every artifact above. |

**Requirements:** Android 7.0 (API 24) or newer · Windows 10/11 64-bit.

**Verify a download (PowerShell):**

```powershell
Get-FileHash .\Velox-v1.0.5-universal.apk -Algorithm SHA256
```

> The desktop build also ships with a signed integrity seal (`integrity.json` + `integrity.sig`) that Velox verifies at launch.

---

## Real App Footage

All screenshots below are captured from the live app.

<table>
  <tr>
    <td align="center"><img src="media/android-home.jpg" width="220" /><br /><sub><b>Home · download in seconds</b></sub></td>
    <td align="center"><img src="media/android-preview.jpg" width="220" /><br /><sub><b>Preview sheet · pick quality</b></sub></td>
    <td align="center"><img src="media/android-browser.jpg" width="220" /><br /><sub><b>Stream sniffer · media found</b></sub></td>
    <td align="center"><img src="media/android-studio.jpg" width="220" /><br /><sub><b>Studio · trim, compress, convert</b></sub></td>
  </tr>
  <tr>
    <td align="center"><img src="media/android-player.jpg" width="220" /><br /><sub><b>Offline pro player</b></sub></td>
    <td align="center"><img src="media/android-wifi-drop.jpg" width="220" /><br /><sub><b>Wi-Fi Drop · QR LAN share</b></sub></td>
    <td align="center"><img src="media/android-autopilot.jpg" width="220" /><br /><sub><b>Commute Autopilot</b></sub></td>
    <td align="center"><img src="media/windows-torrent.jpg" width="220" /><br /><sub><b>Windows · live torrent download</b></sub></td>
  </tr>
</table>

---

## What is Velox?

**Velox** is a unified media powerhouse built for speed and clean design. Grab a single clip, batch-download entire playlists, pull real torrents at full speed, share files across your LAN, or compress and convert videos locally — all inside a pure OLED Black &amp; Warm Pearl Liquid-Glass interface with zero ads and zero subscriptions.

### Highlights

- **One-tap downloads** — paste any link, tap download. YouTube, Instagram, TikTok, movies, real torrents, any website.
- **Full quality, instant** — up to 1280p / 4K where available, real-time progress from the first byte with tabular percentage, bytes, speed, and ETA.
- **Every quality & Universal MP4** — ready-to-share H.264/AAC MP4 for Gemini, Messenger and other apps, lower Full HD / HD / Data Saver tiers for social links, and clip-only downloads that fetch just the range you cut.
- **Built-in browser &amp; stream sniffer** — open private or login-required links with the encrypted Cookie Vault; Velox detects every media stream on the page and offers one-tap download.
- **Local FFmpeg Studio** — send-ready compression to a target size (Discord 10 MB, WhatsApp 16 MB, Telegram 50 MB, custom), MP3 320k / M4A audio extraction, EBU R128 loudness normalization, dead-air trimming, fast lossless trim, and animated GIF export — all on-device, no uploads.
- **Offline pro player &amp; library** — SQLite-backed library with search, folders, pinning, and batch actions. Media3 ExoPlayer on Android, media_kit on Windows, with variable playback speed and a full-bleed cinema player.
- **Real torrent client** — `.torrent` and `magnet:` support with live peers, speed, ETA, selective files, pause/resume, and speed limits on both Android and Windows.
- **Wi-Fi Drop** — a built-in Rust HTTP server with token auth and QR pairing to beam files phone ⇄ PC over local Wi-Fi, no cable or cloud.
- **Commute Autopilot** — scheduled playlist &amp; RSS monitoring that automatically queues new uploads while you charge on Wi-Fi.
- **Storage Guard** — smart auto-eviction rules that keep your library within your storage cap.
- **Liquid Optics monochrome design** — Pure OLED Black and Warm Pearl Light themes with liquid-glass buttons, dock, toggles, sliders and an etched-glass backdrop, tabular typography, English &amp; Afghan Dari (RTL).

---

## Architecture

- **UI:** Flutter + Riverpod — strict monochrome design system, English &amp; Afghan Dari RTL.
- **Shared Core:** Rust via `flutter_rust_bridge` — `rusqlite`, `rustls`, `librqbit`, custom LAN HTTP server, Ed25519 integrity &amp; update gates.
- **Media &amp; Sidecars:** `yt-dlp`, `FFmpeg` / `FFprobe`, ExoPlayer (Android), media_kit (Windows).

---

## Release Integrity

- Every release ships with SHA-256 checksums in [`SHA256SUMS.txt`](https://github.com/HM-dev3/Velox/releases/latest/download/SHA256SUMS.txt).
- The in-app update gate reads the Ed25519-signed manifest [`version.json`](./version.json) + [`version.sig`](./version.sig) from this repository.
- Windows builds carry a signed `integrity.json` / `integrity.sig` seal verified at startup; tampering locks the app.

---

## Support the Project

Velox is free, ad-free, and built independently. If it saves you time or you simply enjoy it, you can support development with a coffee — every contribution directly funds new features, testing, and maintenance.

<p align="center">
  <a href="https://buymeacoffee.com/Lite.Wallpaper">
    <img src=".github/support-banner.svg" alt="Buy me a coffee - support this project" width="900" />
  </a>
</p>

<p align="center">
  <a href="https://github.com/HM-dev3">GitHub</a> ·
  <a href="https://www.youtube.com/@Hasib_on">YouTube</a> ·
  <a href="https://www.instagram.com/hasib_on_/">Instagram</a> ·
  <a href="https://x.com/hasib_on">X</a> ·
  <a href="https://www.tiktok.com/@hasib_on">TikTok</a> ·
  <a href="https://buymeacoffee.com/Lite.Wallpaper">Buy Me a Coffee</a>
</p>

**Thank you to everyone who supports this work, shares it, reports issues, or leaves a star.**
