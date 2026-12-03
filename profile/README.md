<p align="center">
  <img src="./assets/banner.png" alt="oh my oops! — Ship it. Break it. Fix it. Open-source it." width="100%">
</p>

<p align="center">
  <b>Small, sharp, self-hosted tools — built by a dev who says “oops” a lot.</b><br>
  <sub>Every project here started as a bug in someone's day. Mostly mine.</sub>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/made%20in-Vi%E1%BB%87t%20Nam%20%F0%9F%87%BB%F0%9F%87%B3-FFB703?style=for-the-badge&labelColor=111827" alt="Made in Việt Nam">
  <img src="https://img.shields.io/badge/self--hosted-first-4ADE80?style=for-the-badge&labelColor=111827" alt="Self-hosted first">
  <img src="https://img.shields.io/badge/bugs-fixed%20eventually-FF4D6D?style=for-the-badge&labelColor=111827" alt="Bugs fixed eventually">
</p>

<p align="center">
  <a href="https://ohmyoops.org"><b>ohmyoops.org</b></a> ·
  <a href="https://pkg.ohmyoops.org">Linux packages</a> ·
  <a href="https://github.com/oh-my-oops/homebrew-tap">Homebrew tap</a>
</p>

---

## 🧰 What's in the toolbox

| | Project | What it does | Stack |
|:-:|---|---|---|
| <img src="./assets/icons/vgo.png" width="40" height="40" alt=""> | **[vgo](https://github.com/oh-my-oops/vgo)** | Vietnamese input method (Telex + VNI) with smart English/Vietnamese detection — fcitx5 on Linux and a Gboard-style keyboard on Android | C++ · Kotlin |
| <img src="./assets/icons/autosync.png" width="40" height="40" alt=""> | **[AutoSync](https://github.com/oh-my-oops/auto-sync)** <sup>new</sup> | Peer-to-peer clipboard sync and file sending between your own devices — macOS, Linux, Windows and Android, no cloud in between | Tauri · Rust |
| <img src="./assets/icons/velox.png" width="40" height="40" alt=""> | **[Velox](https://github.com/oh-my-oops/Velox)** | Lightweight self-hosted media server for movies and TV — think Jellyfin, but faster and simpler | Go |
| <img src="./assets/icons/shotr.png" width="40" height="40" alt=""> | **[shotr](https://github.com/oh-my-oops/shotr)** | Screenshot beautifier: capture, compose, annotate, redact, export — all on-device | Rust · egui |
| <img src="./assets/icons/nxbackup.png" width="40" height="40" alt=""> | **[nxbackup](https://github.com/oh-my-oops/nxbackup)** <sup>new</sup> | Full-system Linux backup to your NAS — btrfs snapshots + restic, with a tray app | Rust · Tauri |
| <img src="./assets/icons/ppm-android.png" width="40" height="40" alt=""> | **[ppm-android](https://github.com/oh-my-oops/ppm-android)** | Native Android client for PPM — chat, terminal, files and git on phone and tablet | Kotlin · Compose |
| <img src="./assets/icons/capybara.png" width="40" height="40" alt=""> | **[Capybara](https://github.com/oh-my-oops/capybara)** <sup>new</sup> | Debug React Native, Flutter and web apps from one place — logs, network, storage, state and why a web page is slow, live in a local UI | TypeScript · Electron |

### 🤖 MCP servers — let your AI assistant run the homelab

| | Project | Talks to |
|:-:|---|---|
| <img src="./assets/icons/cloudflare-mcp.png" width="40" height="40" alt=""> | **[cloudflare-mcp](https://github.com/oh-my-oops/cloudflare-mcp)** | Cloudflare — DNS records, SSL certificates, zones (MCP + CLI) |
| <img src="./assets/icons/npm-mcp-server.png" width="40" height="40" alt=""> | **[npm-mcp-server](https://github.com/oh-my-oops/npm-mcp-server)** | Nginx Proxy Manager — proxy hosts, streams, certificates |
| <img src="./assets/icons/uptime-kuma-mcp.png" width="40" height="40" alt=""> | **[uptime-kuma-mcp](https://github.com/oh-my-oops/uptime-kuma-mcp)** | Uptime Kuma — monitors, status pages, live events (MCP + CLI) |

---

## 📦 Install

Add our repo once — updates then come with the rest of your system.

| Platform | How |
|---|---|
| Arch · Ubuntu · Debian · Fedora | Signed pacman / apt / dnf repo — instructions at **[pkg.ohmyoops.org](https://pkg.ohmyoops.org)** |
| macOS | `brew tap oh-my-oops/tap && brew trust oh-my-oops/tap && brew install --cask autosync` (or `velox`, `shotr`) |
| Android, Windows | APK / installer on each project's GitHub Releases; Android apps update themselves |

---

## 🧭 House rules

```text
1. Make it small.        If it needs a manual, it's too big.
2. Make it yours.        Self-hosted, on-device, no telemetry.
3. Make it work.         Then make it pretty. Then say "oops" and fix it again.
```

<p align="center">
  <img src="./assets/logo.png" alt="omo!" width="72"><br>
  <sub>Found a bug? That's the spirit. <a href="https://github.com/oh-my-oops">Open an issue</a> — we collect them.</sub>
</p>
