# ZeroDev

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

**ZeroDev** is a local-first Windows desktop AI chat app built for working with **Roblox Studio**. Talk to an AI model through the provider account you already use — your own API key or a signed-in provider session — and ZeroDev can carry that conversation into Studio through a loopback-only local bridge.

Everything runs on your PC: profiles, chats, keys, and the local runtime stay in one `data` folder beside the executable.

## Highlights

- **Local-first and portable** — unpack and run. Profiles, chats, API keys, and the local runtime live in one folder beside the app; move or delete that folder to move or delete your data.
- **Bring your own provider** — use your own API keys (OpenAI, Anthropic, Gemini, OpenRouter, or any OpenAI-compatible endpoint) or sign in through the provider's own page in an isolated session.
- **Roblox Studio integration** — a local Python bridge speaks MCP to Roblox Studio and returns real results (script read-back, Output, errors) to the agent loop. The bridge listens on loopback only and starts on demand.
- **Isolated sessions** — each website provider runs in its own profile with its own cookie jar, separate from your everyday browser. ZeroDev never reads your normal browser profile.
- **Encrypted key storage** — API keys are encrypted with the operating system's key store for your Windows account.
- **Sandboxed UI** — the renderer is context-isolated with no Node access and talks to the main process through a narrow preload API.
- **No account servers** — provider traffic goes directly to the provider you choose; Studio traffic stays on your machine.

## How it works

| Component | Role |
|---|---|
| **Desktop app** | Electron-based main process that owns windows, profiles, provider sessions, key storage, the agent loop, bridge client, and updater. |
| **Renderer** | Sandboxed, context-isolated chat and settings UI. |
| **Provider engine** | Provider adapters plus the prompt/parser core used by the agent loop. |
| **Local bridge** | Loopback-only Python process that connects to Roblox Studio over MCP when Studio tools are needed. |
| **WebView2 host** | Windows helper that runs provider sign-in pages in isolated WebView2 profiles. |

## Requirements

| Requirement | When |
|---|---|
| Windows 10 or 11, x64 | Always |
| Microsoft Edge WebView2 Runtime | Provider sign-in windows on Windows (included with Windows 10/11) |
| Roblox Studio | To use the Studio connection |
| Node.js 20 or newer | Running or building from source |
| Python 3.9 or newer | Local Roblox Studio bridge |

An internet connection is required for whichever provider sites and APIs you use.

## Getting started

The public source tree and release builds are being prepared. Build and run instructions will be published here alongside the source.

## Security and privacy

- ZeroDev does not read Chrome, Edge, Vivaldi, or other everyday browser profiles. Sign-in happens in ZeroDev's own isolated provider session.
- API keys are encrypted using the OS key store and are only sent to the endpoint you select.
- The Roblox Studio bridge is a loopback-only process on `127.0.0.1`; provider traffic goes to the provider you chose.
- ZeroDev does not solve or bypass CAPTCHAs or human-verification checks.

## License

ZeroDev is open source under the [MIT License](LICENSE).
