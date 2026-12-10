<p align="center">
  <img src="./logo.png" alt="Velox Logo" width="160" />
</p>

<h1 align="center">Velox — Cross-Platform Media Downloader &amp; Studio</h1>

<p align="center">
  <strong>Fast, monochrome Liquid-Glass media downloader, torrent client, LAN sharer, and local FFmpeg studio for Android &amp; Windows.</strong>
</p>

---

<p align="center">
  <a href="https://buymeacoffee.com/Lite.Wallpaper">
    <img src="https://img.shields.io/badge/Buy%20Me%20a%20Coffee-Support%20this%20project-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=black&labelColor=0b0b0b" alt="Buy Me a Coffee" height="48" />
  </a>
  <br />
  <sub>Free and open source. If this project helps you, a coffee keeps it growing. Thank you!</sub>
</p>

---

## What is Velox?

**Velox** is a unified media powerhouse built for speed and clean design. Whether you're grabbing a single clip, batch-downloading entire playlists, managing torrents on Windows, or compressing videos locally before sharing—Velox handles it all inside a pure OLED Black & Warm Pearl Liquid-Glass interface.

---

## Key Capabilities

- **Smart Media Extraction & Multi-Queue Downloads**
  - Single-link analysis, quick-peek metadata, format/quality selection, playlist batch fetching, and drag-and-drop / Share Sheet integration.
  - Multi-concurrent download queue with pause/resume, staging recovery across restarts, and real-time byte/speed/ETA tracking.
- **Built-in Media Player & Library**
  - SQLite-backed library with search, folder groups, pinning, and batch actions—paired with an integrated mini-player & full player (**Media3 ExoPlayer** on Android, **media_kit** on Windows).
- **Local FFmpeg Studio**
  - Six one-tap local processing presets: **Send-Ready Compress** (target MB), **Extract Audio**, **Loudness Normalize**, **Trim Silence**, **Animated GIF**, and **Fast Lossless Trim**.
- **Autopilot & Storage Guard**
  - Scheduled RSS & Playlist monitoring that auto-queues new releases, paired with smart Storage Guard eviction rules.
- **Wi-Fi Drop (LAN Sharing)**
  - Built-in Rust HTTP server with token auth and QR code pairing to share your library over local Wi-Fi in seconds.
- **Torrents (Windows) & Network Resilience**
  - Full `.torrent` and `magnet:` support via `librqbit` with selective file downloads and speed limits.
  - Built-in TLS ClientHello fragmentation bypass proxy, DoH resolution, and encrypted Cookie Vault.

---

## Architecture

- **UI:** Flutter + Riverpod (English & Afghan Dari RTL)
- **Shared Core:** Rust (`flutter_rust_bridge`, `rusqlite`, `rustls`, `librqbit`, custom LAN HTTP server)
- **Media & Sidecars:** `yt-dlp`, `FFmpeg` / `FFprobe`, `ExoPlayer` (Android), `media_kit` (Windows)

---

## Support the Project

This project is free and open source, built and maintained independently. If it saves you time or you simply enjoy it, you can support its development with a coffee. Every contribution, big or small, directly funds new features, testing and maintenance.

<p align="center">
  <a href="https://buymeacoffee.com/Lite.Wallpaper">
    <img src="https://img.shields.io/badge/Buy%20Me%20a%20Coffee-Support%20this%20project-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=black&labelColor=0b0b0b" alt="Buy Me a Coffee" height="52" />
  </a>
</p>

**Thank you very much to everyone who supports this work, shares it, reports issues or leaves a star. You make it possible.**
