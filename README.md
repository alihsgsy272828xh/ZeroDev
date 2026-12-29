# ZeroDev

ZeroDev is a desktop AI chat app for Windows and macOS. You talk to a model through a provider you already use — the
provider's own website, or your own API key — and ZeroDev can carry that conversation into **Roblox Studio** through a
local bridge. Everything runs on your PC.

- **Self-contained.** The Windows installer and the macOS `.app` bundles ship the runtime, Python and Sculta, so there is
  nothing else to install.
- **Your accounts.** Website sessions and API keys are both supported; ZeroDev never creates accounts for you.
- **Studio, locally.** The bridge is a loopback-only process; Roblox Studio is reached through its MCP server.

---

## Requirements

| Requirement | When |
|---|---|
| Windows 10 or 11, x64 | On Windows |
| macOS 13 Ventura or newer, Apple Silicon or Intel | On macOS (use the `arm64` zip on M1–M4, `x64` on Intel) |
| Microsoft Edge WebView2 Runtime | Provider sign-in windows on Windows (ships with Microsoft Edge on Windows 10/11) |
| Roblox Studio | To use the Studio connection |

An internet connection is needed for the provider sites and APIs you use.

---

## Run it

On first launch ZeroDev asks you to sign in with Discord: ZeroDev is available to members of the ZeroDev Discord server.

### Download and install

_This repository publishes the ZeroDev installers and release notes. The application source is not published here._

**Windows.** Download the latest `ZeroDev-Setup-<version>.exe` from the
[GitHub Releases page](https://github.com/alihsgsy272828xh/ZeroDev/releases/latest) and run it. It installs for the current user, so no
administrator rights are needed. SmartScreen may warn on first run because the build is not code-signed: choose
**More info → Run anyway**.

**macOS.** From the same Releases page pick `ZeroDev-<version>-mac-arm64.zip` for Apple Silicon or `ZeroDev-<version>-mac-x64.zip` for Intel, unzip it and
drag `ZeroDev.app` onto the Applications folder next to it. The Python runtime, ZeroDev engine and Sculta binaries are
inside the app; no Homebrew, Python or Xcode install is needed.

The macOS build is ad-hoc signed and not notarized with an Apple Developer ID, so Gatekeeper blocks the first launch.
Allow it once: open **System Settings → Privacy & Security**, click **Open Anyway** next to ZeroDev, and confirm. Or run
`xattr -dr com.apple.quarantine /Applications/ZeroDev.app` in Terminal. Later launches open normally. The app also
verifies its signed integrity manifest at every start; if a shipped file was edited it refuses to run — reinstall from
the zip to repair it.

---

## Signing in

ZeroDev supports two ways to reach a provider.

**Sign in inside ZeroDev.** Settings → Providers → *Sign in* opens the provider's own login page in ZeroDev's private
provider window, which has its own cookie jar. On Windows that window runs in Microsoft's WebView2 engine — the Chromium
engine Edge ships — with its own data folder inside the profile, so Google sign-in and Cloudflare human checks behave as
they do in Edge; no installed browser is started and no external browser profile is used. On macOS, provider windows run
in an isolated Electron partition. Use your normal email/password there; ZeroDev notices when the provider's chat loads,
hides the window and verifies the chat before calling it signed in. Your password is typed into the provider's page and
is not seen or stored by ZeroDev.

**API keys.** Settings → API keys lets you paste a key (OpenAI, Anthropic, Gemini, OpenRouter, or any OpenAI-compatible
endpoint). Keys are encrypted by the operating system for your user account (Windows DPAPI or the macOS Keychain through
Electron `safeStorage`) and are only sent to the endpoint you selected.

### Your everyday browser is not used for sign-in

ZeroDev never reads your browser profile. Chrome, Edge and Vivaldi encrypt their cookie stores, and recent versions bind
that encryption to the browser itself — the data is not readable by another program, and ZeroDev does not attempt to
read or work around it. Sign-in happens in ZeroDev's own provider window (the built-in WebView2 engine on Windows), so
your everyday browser profile is neither read nor changed. **Website ↗** is separate: it hands the provider's URL to the
operating system, so the page opens in your real default browser, and ZeroDev gets no access to that browser or its
cookies.

If a provider refuses sign-in even inside WebView2 (for example some Google-only accounts), ZeroDev says so and points
at the provider's own API-key route instead of attempting a workaround. On builds without the WebView2 helper, provider
windows fall back to Electron and Google may refuse embedded sign-in there. ZeroDev never solves or bypasses a CAPTCHA
or human check; if a site asks for one, finish it yourself in the provider window and ZeroDev continues.

---

## Connecting Roblox Studio

1. Open Roblox Studio and turn on **Assistant settings → MCP Servers**. This step is manual and stays manual.
2. In ZeroDev, open **Settings → Engines** and press **Start**. ZeroDev checks that Studio is installed, opens it when
   needed, and waits for the bridge to attach.
3. Press **Test connection** to run a real read-only call through the bridge. The card reports the truthful state:
   bridge running, Studio open, Studio attached, MCP settings ready.

The bridge only listens on loopback (127.0.0.1) and starts on demand. Nothing is sent to a ZeroDev server: provider
traffic goes to the provider you chose, and Studio traffic stays on your machine.

---

## ViewPort: 3D Modeling and Animation

**ViewPort is a full page, not a side panel.** Open it from the **ViewPort** entry in the sidebar (the topbar cube
button, the Agent workspace header button and the command palette's *Open ViewPort* action do the same). It replaces
chat inside the main area while keeping the app shell. **Back to chat** — or Escape when no dialog is open — returns to
your conversation.

Two tabs sit at the top middle of the page, and the app remembers which one you used last:

| Tab | Badge | What it runs |
|---|---|---|
| **3D Modeling viewport** | Powered by Sculta | The live Sculta model stage |
| **Animation viewport** | Powered by BoneDry | The vendored BoneDry 0.2.0 engine |

**3D Modeling viewport.** The full-width Sculta stage draws the live model with drag-to-orbit, wheel zoom, a Frame
button, double-click framing, and wireframe / normals / grid overlay toggles. Below it, a newest-first version strip
shows the live model card and earlier builds: click an older card to compare it side by side with the live canvas,
then **Back to live**. The side panel shows Sculta's status and On/Off switch, export format picker and **Export**
(GLB, OBJ and the other formats Sculta supports), a button to open the Sculta folder, the model/export history, Clear
(disabled while the list is empty), and inline error handling with Retry when Sculta is missing. When Sculta is Off,
its reason wraps in full and both the stage and an empty Models card point at the On switch. With no model yet and
Sculta on, the stage says: *Ask the AI to build a model with Sculta, or describe one in chat.*

**Animation viewport.** The workbench embeds the real BoneDry 0.2.0 WebAssembly engine and keeps one stateful session
per profile. It ships three one-click samples — **Oak wind sway**, **Biped walk cycle** and **Robot arm IK** — and an
editable script box with **Run script**; both evaluate the script live in BoneDry. Each run renders BoneDry's real
1280×480 contact-sheet preview, shows links / joints / loops / mass / clip / lint stats, lists its artifacts, and joins
the run history (newest first, up to 20 runs, persisted across reloads); **Clear** is disabled when the list is empty. Selecting an earlier script run
reloads its script, preview and stats (if you edited the script since it was loaded or run, a confirmation asks before replacing it); selecting an export run lists its files and says it has no contact sheet. A
failed evaluation shows BoneDry's error inline, keeps your script in the editor, and leaves history untouched. Runs and
artifacts are written only under the profile's `bonedry/` workspace (`<profile>/bonedry/runs/<run-id>/`, history in
`<profile>/bonedry/history.json`). Clearing the history or removing one entry only edits that list: run folders and
exported files stay in the workspace. Escape inside the script editor leaves the editor, not the ViewPort page.

**Live animation playback.** Every script run also writes a real `preview.glb` (glTF 2.0 binary) beside the
`preview.png` contact sheet, and the preview plays that clip live in an in-app WebGL player like a short video. Skinned
meshes (oak, biped) and rigid animated nodes (robot arm) are decoded, lit and animated from the run's own GLB with no new
dependency and no network. Playback autoplays muted and looped on a single `requestAnimationFrame` loop, and draws
nothing while paused or while you are on the 3D Modeling tab. Controls: **Play/Pause** (or click the canvas, or press
Space or K when the player is focused), a timeline scrubber with current and total time (`0.00 / 2.00 s`; Left/Right
seek 0.1 s, Home/End jump to the ends), **Loop**, and a speed control cycling 0.5× / 1× / 2×. The readout chip names the
clip with its duration, track count and joints or nodes; a long clip name truncates inside the chip and keeps the full
name in its tooltip. A GLB with several clips shows `clip 1/N` in the readout and plays only its first clip (a clip
switcher is not built yet). With `prefers-reduced-motion: reduce` each new run opens paused
on its first frame; Play still animates on request. If a run has no `preview.glb` (older history), the GLB is missing,
corrupt or over the 8 MB preview cap, WebGL is unavailable, or the GL context is lost or a frame fails mid-playback, the
preview shows the contact sheet with a visible reason note and the transport controls stay visible but disabled. The
contact sheet stays as an artifact, the history thumbnail and the fallback.

Evaluations run in a dedicated worker thread, so the app window and its IPC stay responsive while BoneDry works. Every
eval has a 120-second timeout; if it expires the worker is stopped, the session resets, and the next eval starts fresh.
A driver used outside the main process (such as a test fixture) runs the same runtime inline.

**The AI's BoneDry tools.** The model sees exactly BoneDry's four upstream MCP tools — no renamed aliases and no extra
tools — with the input schemas and descriptions BoneDry itself publishes:

- `eval` — evaluate a BoneDry-Pipe script transactionally (optional `out` files, `strict` mode, `deny_warnings`)
- `inspect` — read the current rig, joints, closed loops, clips, checkpoints and addons
- `tx` — transactional state control: `checkpoint`, `rollback`, `undo`, `reset`
- `export` — export the active rig and clip (`.glb`, `.png`, `.puffer.py`, `.mjcf`, `.urdf`, `.usda` and more)

They are offered in both chat and Studio modes unless BoneDry is switched off, dispatch to the same persistent
session the Animation viewport uses, and a successful `eval` updates the Animation viewport immediately.

**BoneDry attribution and license.** BoneDry 0.2.0 is by wrong-nebula (<https://github.com/wrong-nebula/bonedry>) and is
distributed under the MIT License. ZeroDev vendors the upstream release WASM, the runtime wrapper, the skill notes and
the license under `vendor/bonedry/` (`bonedry.wasm`, `runtime.cjs`, `SKILL.md`, `LICENSE-MIT`, `UPSTREAM.json`; the exact
release tag, commit and SHA-256 are pinned in `UPSTREAM.json`). Nothing is downloaded at run time and no npm package is
needed.

**Rendering performance.** The modeling canvas uses WebGL with cached vertex buffers, per-triangle colour and normal
lines, GPU depth testing and dirty-frame `requestAnimationFrame` scheduling; when WebGL is unavailable it falls back to
an allocation-light Canvas2D renderer with the same overlay toggles. The info line under the stage shows the triangle
count, the active renderer mode and the last frame time.

---

## Architecture

```
src/main/       Electron main process — windows, profiles, provider sessions, key storage, agent loop, bridge client, updater,
                BoneDry WASM driver (bonedry.js) and Sculta driver
src/renderer/   The UI (chat, full-page ViewPort, provider picker, settings, diagnostics)
engine/         Provider adapters and the prompt/parser core the agent loop uses
native/wv2host/ Windows WebView2 host (C#) that runs provider pages in Microsoft's WebView2 engine
vendor/         Vendored local bridge runtime (Python) and the BoneDry 0.2.0 WASM engine (MIT)
overlay/        Additions applied to that runtime at build time
tools/          Build scripts, packaging and tests
```

**Main process.** Owns every window and every session. On Windows each website provider runs in its own isolated
WebView2 profile (inside the profile folder, driven through the bundled `native/wv2host` sidecar), so two providers
never share a session and a provider page never gets Node access; other builds fall back to an isolated Electron
partition. Signed-in sessions, API keys and settings live in the app's profile folder (`data` for the portable layout on
Windows, `%APPDATA%\ZeroDev` for the installed Windows app, `~/Library/Application Support/ZeroDev` on macOS); keys are
encrypted with the OS key store. The main process also owns the agent loop, the bridge client and the update check.

**Renderer.** A sandboxed, context-isolated UI. It has no Node access and talks to the main process only through a
narrow preload API.

**Bridge.** A local Python process started by the main process when something needs Studio. It speaks MCP to Roblox
Studio and returns real results (script read-back, Output, errors) to the agent loop. When it is not needed it is not
running.

---

## Updates

ZeroDev 1.0.0 and later include an in-app updater that reads the public GitHub release feed
(`https://api.github.com/repos/alihsgsy272828xh/ZeroDev/releases/latest`; `update-config.json` ships with
`"enabled": true` and the `stable` channel). Settings → About and the quiet startup check open an update popup when a
newer release exists.

- **What it accepts:** only a published, non-draft, non-prerelease GitHub Release whose version is strictly newer than
  the installed app (`major.minor.patch`), with the exact `ZeroDev-Setup-<version>.exe` asset attached.
- **What it verifies:** the release's published SHA-256 checksum (`ZeroDev-Setup-<version>.exe.sha256` or
  `SHA256SUMS.txt`) and the file size before running anything; a missing or mismatched checksum refuses automatic
  installation.
- **What it does:** downloads the Setup EXE to a temporary folder, verifies it, then hands a silent in-place install
  (`/S --updated`) to a Windows helper after the app exits and restarts ZeroDev on the new version. Profiles, chats,
  keys and settings live in `%APPDATA%\ZeroDev` and are kept. A status record makes the next launch show whether the
  install succeeded or failed, and the same version is never installed in a loop.
- **macOS:** the popup offers the release page for the signed-manifest macOS zip (automatic install is Windows-only).
- **Portable builds:** the portable EXE does not self-update; install the Setup EXE to receive updates.

The updater never bundles a GitHub token and never accepts a feed or download link from the renderer. To publish a
future version, bump `version` in `package.json`, rebuild with `npm run release:win` and `npm run release:mac`, then
create a GitHub Release tagged `v<version>` with `ZeroDev-Setup-<version>.exe`, the macOS zips and their `.sha256`
files (or `SHA256SUMS.txt`) attached. Versions older than or equal to the running app are ignored.

---

---

## Troubleshooting

| Symptom | What to do |
|---|---|
| Bridge offline | Settings → Diagnostics → Run checks; then Settings → Engines → Start |
| Studio card says *No place open* | Open a place (or a new baseplate) in Studio — the AI works in the open place |
| Studio card says *Connecting…* or *not registered* | In Studio: Assistant settings → MCP Servers. Opening that panel makes the server re-register; the app reconnects by itself |
| Studio card prints *could not start … command not found* | The command for that server in `config.json` is missing or not on PATH — fix it and press Start |
| A site says it needs sign-in | Settings → Providers → *Sign in*, and finish the sign-in in the provider window |
| Google refuses embedded sign-in | Use the provider's API-key route; this is the provider's policy, not a ZeroDev error |
| A human check appears | Finish it in the provider window; ZeroDev resumes by itself |
| Provider times out | Try another provider or an API key |

---

## Limits you should know

- Windows builds are not code-signed, and macOS builds are ad-hoc signed but not notarized; SmartScreen (Windows) and
  Gatekeeper (macOS, one-time **Open Anyway**) warnings are expected.
- Provider adapters are best effort: sites change their pages, and an adapter can break until it is updated.
- Some providers restrict accounts that look automated; the provider's official API is the safe route for heavy use.
- Windows and macOS (13 Ventura or newer, Apple Silicon and Intel) are the supported platforms. Voice input uses the
  Windows speech engine and is Windows-only; spoken replies work on both (Windows SAPI, macOS `say`). Linux targets in
  the build configuration are not tested or supported.

## Copyright

© ZeroDev. All rights reserved.
