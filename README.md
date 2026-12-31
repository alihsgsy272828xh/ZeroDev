<p align="center">
  <img src="assets/icon.png" width="88" alt="ZeroDev icon">
</p>

<h1 align="center">ZeroDev</h1>

<p align="center">
  <strong>A local-first desktop AI chat app for Roblox Studio on Windows and macOS.</strong>
</p>

<p align="center">
  <a href="https://github.com/alihsgsy272828xh/ZeroDev/releases/latest"><img src="https://img.shields.io/github/v/release/alihsgsy272828xh/ZeroDev?style=flat-square&amp;label=release&amp;color=8B5CF6" alt="Latest release"></a>
  <a href="https://github.com/alihsgsy272828xh/ZeroDev/releases"><img src="https://img.shields.io/github/downloads/alihsgsy272828xh/ZeroDev/total?style=flat-square&amp;label=downloads&amp;color=7C5CF0" alt="Downloads"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-8B5CF6?style=flat-square&amp;logo=windows&amp;logoColor=white" alt="Windows 10 and 11">
  <img src="https://img.shields.io/badge/macOS-13%2B-7C5CF0?style=flat-square&amp;logo=apple&amp;logoColor=white" alt="macOS 13 or newer">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-proprietary-2B293D?style=flat-square" alt="Proprietary license"></a>
</p>

<p align="center">
  <a href="#download">Download</a> ·
  <a href="#highlights">Highlights</a> ·
  <a href="#roblox-studio">Roblox Studio</a> ·
  <a href="#viewport">ViewPort</a> ·
  <a href="#updates">Updates</a> ·
  <a href="#troubleshooting">Troubleshooting</a>
</p>

ZeroDev lets you chat with the AI providers you already use — through their own websites or your own API keys — and bring the conversation into **Roblox Studio** through a local bridge. Everything runs on your PC.

## Download

| Platform | File | Install |
| :--- | :--- | :--- |
| Windows 10/11 (x64) | `ZeroDev-Setup-<version>.exe` | Run the installer. No admin rights needed. |
| macOS 13+ (Apple Silicon) | `ZeroDev-<version>-mac-arm64.zip` | Unzip, then drag `ZeroDev.app` to Applications. |
| macOS 13+ (Intel) | `ZeroDev-<version>-mac-x64.zip` | Unzip, then drag `ZeroDev.app` to Applications. |

Get the latest build and `SHA256SUMS.txt` from the [Releases page](https://github.com/alihsgsy272828xh/ZeroDev/releases/latest).

> **First launch:** Windows may show a SmartScreen warning — choose **More info → Run anyway**. macOS builds are ad-hoc signed, so allow ZeroDev once in **System Settings → Privacy & Security → Open Anyway**.

## Highlights

- **Your providers.** Sign in to provider websites in an isolated window or add your own API keys, encrypted by the operating system.
- **Roblox Studio, locally.** Connect through a loopback-only bridge for real reads, edits and verification inside Studio.
- **Studio Suite.** Review-before-apply tools for Live Sync and undo, codebase maps, game feel, game and asset generation, live ops and Python → Luau.
- **ViewPort.** A full-page 3D modeling stage powered by Sculta and an animation workbench powered by BoneDry.
- **In-app updates.** Windows builds update from GitHub Releases with verified checksums while keeping profiles, chats and settings.
- **New in 1.3.0:** a redesigned IDE-style interface with dark and light themes. See the [release notes](https://github.com/alihsgsy272828xh/ZeroDev/releases/tag/v1.3.0).

## Requirements

| | |
| :--- | :--- |
| Windows | Windows 10 or 11, x64, Microsoft Edge WebView2 Runtime |
| macOS | macOS 13 Ventura or newer, Apple Silicon or Intel |
| Roblox Studio | Required for the Studio connection |
| Internet | Required for provider websites and APIs |

## Providers & sign-in

- **Website sign-in** opens the provider's own login page in ZeroDev's private provider window with its own cookie jar. Your everyday browser profile is never read or changed.
- **API keys** are encrypted by the operating system (Windows DPAPI or the macOS Keychain through Electron `safeStorage`) and only sent to the endpoint you choose.
- **Human checks** are never solved or bypassed. If a site asks for one, finish it yourself in the provider window and ZeroDev continues.

## Roblox Studio

1. In Roblox Studio, open **Assistant settings → MCP Servers**.
2. In ZeroDev, go to **Settings → Engines** and press **Start**.
3. Press **Test connection** to run a real read-only check.

The bridge listens only on `127.0.0.1` and starts on demand. Provider traffic goes to the provider you chose; Studio traffic stays on your machine.

## ViewPort

ViewPort is a full-page workspace, not a side panel. Open it from the sidebar and switch between two tabs:

- **3D Modeling viewport** (Powered by Sculta) — orbit, zoom, frame and overlay controls, a version history strip, side-by-side compare and export.
- **Animation viewport** (Powered by BoneDry) — live samples, an editable script editor, contact sheets, run history and a WebGL playback preview.

BoneDry 0.2.0 is by [wrong-nebula](https://github.com/wrong-nebula/bonedry) and distributed under the MIT License.

## Updates

ZeroDev 1.0.0 and later check GitHub Releases at startup and from **Settings → About**.

- **Windows:** downloads the installer, verifies its SHA-256 checksum and size, then installs silently and restarts. Profiles, chats, keys and settings are kept.
- **macOS:** opens the release page for the matching zip.
- **Portable builds:** do not self-update; install the Setup EXE to receive updates.

## Troubleshooting

| Symptom | What to do |
| :--- | :--- |
| Bridge offline | **Settings → Diagnostics → Run checks**, then **Settings → Engines → Start** |
| Studio card says *No place open* | Open a place or a new baseplate in Studio |
| Studio card says *Connecting…* or *not registered* | Open **Assistant settings → MCP Servers** in Studio to re-register |
| Studio card says *command not found* | Fix the server command in `config.json`, then press **Start** |
| A site needs sign-in | **Settings → Providers → Sign in** and finish in the provider window |
| Google refuses embedded sign-in | Use the provider's API-key route |
| A human check appears | Finish it in the provider window; ZeroDev continues |
| Provider times out | Try another provider or an API key |

## Limits

- Windows builds are not code-signed; macOS builds are ad-hoc signed and not notarized. SmartScreen and Gatekeeper warnings are expected.
- Provider adapters are best effort and can break when a provider changes its website.
- Voice input uses the Windows speech engine and is Windows-only. Spoken replies work on Windows and macOS.
- Linux builds are not tested or supported.

## License

ZeroDev is proprietary software. See [LICENSE](LICENSE).

© ZeroDev. All rights reserved.
