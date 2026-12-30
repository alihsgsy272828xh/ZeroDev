# Changelog

## 1.0.2 (2026-12-30)

**In-app updater fix (Windows)**
- Fixed the silent in-app update failing to install: on Windows, Windows PowerShell exited immediately without running
  the downloaded helper script when started as a detached process. The helper is now launched through a hidden
  WScript wrapper that keeps running after ZeroDev quits.
- The app waits for the helper to confirm it has started before closing. If the launcher fails, ZeroDev stays open,
  reports the error and leaves the existing installation untouched.

## 1.0.1 (2026-12-30)

**Bug fixes**
- ChatGPT OAuth sign-in now finishes reliably after the browser flow. The issued client ID is saved and reused,
  concurrent or mismatched sign-in attempts are rejected without touching the existing account, model loading no
  longer blocks sign-in, and accounts without direct-plan scope get a clear plan-usage notice.
- The provider model selector now refreshes live models and falls back to the active model after a restart, so
  connected providers no longer show an empty/default selection.
- Send-acknowledgement fixes across ChatGPT, Claude, Gemini, Arena, GLM, Kimi, Qwen, Meta, Copilot, Freebuff, DeepSeek
  and DOM-chat providers: cleared or replaced composers, new turns and native Stop are recognised, dead clicks report
  an uncertain state instead of a false success, and ZeroDev's own sends no longer trigger user-send hooks. Qwen also
  refuses to send while Stop is visible or when an image attachment was not staged.
- macOS builds no longer report "ZeroDev is damaged": the Ed25519 integrity manifest is written before signing and
  excludes Mach-O binaries and `_CodeSignature` folders, then is verified again after signing.
- Setup, engine and bridge fixes for other machines: bundled Python is preferred, per-user Python packages work with
  the embedded runtime, Linux/macOS dependency install switches the running app to its private venv, Python/package
  detection is more reliable, and downloads handle redirects and failures without leaving partial files. The setup
  smoke test now drives the real setup controls.
- Local bridge runtime hardening: MCP server config validation, initialization timeouts/errors, manager lock and
  state handling, restart errors, Studio reconnect/watch guards and disconnect-safe plugin HTTP handling.
- Main-process stability: profile cleanup failures roll back cleanly, imported chats are sanitized, MCP connector
  unmounts stop without persisting ephemeral ports, Discord RPC advances/reconnects correctly, and stale-profile,
  agent-emit, notification and voice-token guards prevent post-switch errors.

## 1.0.0 (2026-10-29)

**In-app updates from GitHub Releases**
- The packaged Windows app checks `https://api.github.com/repos/alihsgsy272828xh/ZeroDev/releases/latest`, accepts only
  published stable versions newer than the installed app, requires the exact `ZeroDev-Setup-<version>.exe` asset and
  verifies its published SHA-256 checksum before running it.
- A polished update popup shows real release notes, download progress, checksum verification and install/restart
  states, with retry/error handling and a post-restart result; Settings → About opens the same flow manually.
- Silent in-place install (`/S --updated`) keeps profiles, chats and settings in `%APPDATA%\ZeroDev`; startup and
  periodic checks stay quiet and a dismissed version is not prompted again.
**ViewPort workbench**
- Added a full-page ViewPort inside `#main` with two top-middle tabs: **3D Modeling viewport** powered by Sculta and
  **Animation viewport** powered by the vendored BoneDry 0.2.0 WASM engine.
- The 3D Modeling stage renders with WebGL and a Canvas 2D fallback, with orbit, wheel zoom, Frame, wireframe/normals/grid
  toggles, a version strip, side-by-side compare and a Sculta engine card (On/Off, export formats, folder, model history).
- The Animation workbench includes three live samples (Oak wind sway, Biped walk cycle, Robot arm IK), an editable
  script, real 1280×480 contact sheets, rig stats, artifacts and run history. The AI reaches the same local engine through
  BoneDry's four upstream MCP tools: `eval`, `inspect`, `tx` and `export`.
- Live animation preview: every eval also exports `preview.glb` (glTF 2.0 binary) beside `preview.png`, and an in-app
  WebGL player (no new dependency) plays the run's real clip like a video — skinned meshes and rigid animated nodes,
  material colors and auto-framed camera — with Play/Pause, a timeline scrubber (`0.00 / 2.00 s`), Loop, 0.5×/1×/2× speed,
  a clip readout chip, Space/K and arrow-key shortcuts and `prefers-reduced-motion` support.
- Missing, corrupt, legacy or over-8-MB preview GLBs, WebGL-unavailable launches and a lost GL context or failed frame
  during playback fall back to the contact sheet with a visible "Live playback unavailable" note and disabled transport
  controls; the player runs one rAF loop only while playing and visible and draws 0 frames while paused or hidden.

**ZeroDev rebrand**
- The app is now **ZeroDev**. Product name, window titles, installer and shortcut names, build artifact names, the
  update feed and user-facing text all use the new name.
- New package identity: `zerodev` / `com.zerodev.app`, with the app owned by ZeroDev instead of the previous project.
- The Windows launcher is now a small Go executable, `ZeroDev.exe`, which starts the app and keeps the data folder
  beside it.
- `BUILD-INFO.json`, `update-config.json`, the release workflow and the packaging scripts follow the new product name
  and artifact naming (`ZeroDev-Studio-<version>-App-<build>.zip`).

**Roblox Studio focus**
- The README, setup and diagnostics lead with Roblox Studio through the local bridge: bridge running, Studio open,
  Studio attached.

**Sign-in**
- Settings → Providers → *Sign in* opens the provider's own login page in ZeroDev's private provider window, on that
  provider's own cookie jar, and verifies the session before marking the provider signed in.
- The everyday browser profile is never read. Chrome, Edge and Vivaldi profile cookies are encrypted and ZeroDev does
  not attempt to read or work around that.
- *Open website* hands the URL to the operating system, so the page opens in the real default browser.
- API keys remain supported and stay encrypted by the operating system for the current Windows account.
- No CAPTCHA or human check is solved or bypassed; when a provider asks for one, it is handed to the user.
