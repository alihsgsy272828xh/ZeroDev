# Changelog

## 1.2.0 (2026-12-30)

**Studio Suite**
- **UI Atelier removed.** The UI Atelier panel, Settings row, generator recipes, IPC handlers, preload API, agent
  tool and craft guide are gone. Game Feel, Game Forge, Asset Forge, Live Ops, Python → Luau, Live Sync and Codebase
  Brain are unchanged, and Studio Suite now lists seven tools.
- **Asset Forge rebuilt around a bundled real-asset library.** 777 licensed assets ship inside the app with a
  machine-readable `manifest.json`, `CREDITS.md` and `LICENSES/`: 28 Poly Haven CC0 textures (1024² JPEG with
  suggested Roblox Material/Color/Reflectance), 6 Poly Haven CC0 HDRIs converted to 512² cubemap faces with Lighting
  mood presets, 80 Kenney CC0 particle sprites, 105 Kenney CC0 white UI icons, 79 game-icons.net CC BY 3.0 icons with
  editable SVG sources and 256² PNGs, and 479 Kenney CC0 OGG sounds. Browse by kind, category, source and license,
  search, preview images, play sounds, read author/license/attribution, copy attribution or usage notes, export files
  and view the full credits.
- **Asset Forge stages real Studio changes.** Textures update `Material`/`Color`/`Reflectance` on an existing part (or
  create a `Forge` part) without any upload; skyboxes update the `Lighting` mood. With **Upload & stage**, files are
  uploaded through Studio MCP's Open Cloud helper (approved upload folder + `asset:read`/`asset:write` scopes) and
  staged as a `Texture`, a six-face `Sky` with `StarCount`, an `ImageLabel` or `Decal`, a `ParticleEmitter` on a host
  part, or a `Sound`. Upload is also available to the AI through the `asset_forge` tool. When an upload is not
  possible, Asset Forge stages nothing: it exports the real files and returns manual Studio steps instead.
- **Live Sync panel refresh.** Reopening Live Sync after an AI tool or another panel stages changes now refreshes
  the staged queue, so new changes appear without a manual refresh.

**Agent and AI tools**
- The `asset_forge` agent tool now exposes `catalog`, `search`, `info`, `export` and `apply` (including `upload` and
  immediate `apply: true`) with the full bundled-library prompt and the rewritten `asset-forge` guide; icons, sprites
  and sounds upload via Open Cloud or fall back to exported files with manual steps. `studio_stage` applies the staged
  changes as before. The Studio Suite prompt and guides no longer mention UI Atelier.

## 1.1.0 (2026-12-30)

**Studio Suite (Settings → Studio Suite)**
- **Live Sync + Staged Apply** — reads the live Roblox Studio place hierarchy, current selection and a viewport snapshot,
  and lets you attach parts, scripts, models or the snapshot to the chat context. AI edits (and edits from the other
  Studio Suite tools) are staged as reviewable batches with script hunks and instance operations; review the diff,
  tick changes, then **Apply selected**, **Apply all** or **Undo** from the result. Failed changes stay in the queue with
  their error and a **Retry** action, and every applied script change is read back to verify it.
- **Undo Timeline** — applied batches and direct AI writes are recorded as checkpoints with visual diffs and
  one-click rollback. Undo deletes newly created scripts, restores replaced script text verbatim, and reverses
  instance operations when a backup was captured.
- **Codebase Brain** — indexes scripts, hierarchy, remotes, DataStores and `require()` dependencies into a project map.
  Includes a remote traffic map (senders, handlers, direction and risk), impact analysis for changing an instance,
  script or remote, project-wide search and safe refactor suggestions that are only ever staged for review.
- **UI Atelier (Prompt-to-UI)** — five screen recipes (login, shop, HUD, quests, reward), four locked palettes, a
  brief auditor, sandboxed live previews and generated responsive Luau `ScreenGui` code with states, animation and
  accessibility. Includes a curated **Bad vs Good** reference gallery with ten UI craft rules and a design history.
  Generated screens are staged as a `LocalScript` for review before Studio is touched.
- **Game Feel / Juice Studio** — analyses your game or script for feel signals and generates a procedural Roblox
  module with the effect layers you pick: camera shake, hit-stop, pooled particle bursts, floating damage numbers,
  screen flash, UI tweens, trails and sound cue hooks. Includes a before/after preview and stages as a `ModuleScript`.
- **Game Forge (Template Forge)** — one-prompt playable game kits for obstacle courses, pet simulators, tycoons,
  arena PvP and round arenas. Generates Luau scripts, UI, saving, monetization hooks, map and sound plans plus a Rojo
  project, runs the generated tests through the bundled Luau runner, and stages files into Studio by scope.
- **Asset Forge** — local procedural textures, skyboxes, SVG UI icons, VFX sprite sheets and synthesized WAV sounds,
  generated from code with no copyrighted material. Exports are saved to the profile's Studio Suite folder and can be
  previewed in place.
- **Live Ops Copilot** — themed live-ops plans with daily and weekly quests, a headline event, store rotation, promo
  codes, a 7-day calendar, markdown patch notes and a `LiveOpsConfig` Luau module that can be staged into Studio.
- **Python → Luau** — a Python-to-Luau translator with a warnings panel (classes to metatables, comprehensions,
  weighted random picks and more) and a ten-lesson field guide with side-by-side examples you can load into the
  translator. Output can be staged as a `ModuleScript`, `Script` or `LocalScript`.

**Agent and Studio integration**
- The AI agent can use every Studio Suite tool through the local bridge and sees the attached Live Sync context, so
  it can work from the real place hierarchy, selection and screenshots instead of guessing.
- Studio Suite lives in its own **Studio Suite** group in Settings with Live Sync as the entry point and the other
  seven tools as sub-tabs. Existing Settings tabs and labels are unchanged.
- **Python → Luau** improvements: Python classes with `__init__` translate to metatable `.new` classes with colon
  methods, list comprehensions translate inline, and `random.choices` with weights gets a faithful inline picker.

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
