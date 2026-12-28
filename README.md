# D4Mac

> Free, open-source Battle.net launcher for Apple Silicon Macs. Run Diablo IV
> and other Blizzard games natively. No CrossOver licence. No subscription.

🌐 [d4mac.com](https://d4mac.com) · 📥 [Download latest](https://github.com/MichaelLod/D4Mac/releases/latest) · 🐛 [Report an issue](https://github.com/MichaelLod/D4Mac/issues/new/choose) · 🍺 [Buy me a beer](https://d4mac.com/#beer)

**🆕 World of Warcraft: Forever runs on D4Mac.** It launched on Nov 4, 2026
and is playable through the same Battle.net client as Diablo IV.
[Tell us how it plays](https://github.com/MichaelLod/D4Mac/issues/new/choose).

---

## What it is

A native macOS `.app` that wraps a self-contained Wine 11.0 + Apple Game
Porting Toolkit 3.0 stack, set up specifically to run Battle.net and
Diablo IV on Apple Silicon. Drag-to-Applications, double-click, log into
Battle.net, play.

The launcher itself is MIT-licensed open source. The `.app` bundle ships
third-party binaries (Wine, GPTK, DXMT, MoltenVK, MS VC++ Redist, Adobe
Source Han Sans) — see [`THIRD_PARTY_LICENSES.md`](./THIRD_PARTY_LICENSES.md)
for the full breakdown.

## Status

| Game / app | Status |
|---|---|
| Battle.net | ✓ launches, login + chat work, keyboard works |
| Diablo IV | ✓ playable; ⚠ see [Known issues](#known-issues) for in-game hangs |
| Diablo II: Resurrected | ✓ playable on macOS 26.5+; ⚠ can occasionally crash after ⌘-Tab ([known upstream bug](https://www.codeweavers.com/blog/mjohnson/2026/5/18/finally-diablo-iv-and-overwatch-are-playable-with-crossover-261-macos-265)) — avoid app-switching mid-run |
| World of Warcraft: Forever | ✓ playable (macOS 27, M4 Max); ⚠ MSAA or CMAA 2 anti-aliasing can garble the login screen — see [Known issues](#wow-forever-garbled-login-screen-after-raising-graphics). Blizzard also ships a native Mac client; D4Mac runs the Windows build instead, an alternative if the native one gives you trouble |
| Other Blizzard titles | not tested — try and [open an issue](https://github.com/MichaelLod/D4Mac/issues/new/choose) |

## Known issues

### Mid-game freeze on macOS < 26.5 (Rosetta 2 deadlock)

After anywhere from a few minutes to several hours of play, the game can
freeze unrecoverably and macOS shows a persistent beachball. This is a
**Rosetta 2 deadlock** — the wedged thread parks on
`os_sync_wait_on_address` inside Apple's `libd3dshared.dylib`, triggered
when Blizzard's anti-cheat reads translated x86_64 code pages. CodeWeavers
[confirmed](https://www.codeweavers.com/blog/mjohnson/2026/5/18/finally-diablo-iv-and-overwatch-are-playable-with-crossover-261-macos-265)
that both its Wine 26.1 changes and the Rosetta changes in macOS 26.5 are
required.

**Fix: upgrade to macOS 26.5 Tahoe or later.** D4Mac already bundles a
Wine 11.0 runtime based on the required CodeWeavers 26.1 sources. On 26.5
and later, D4Mac also disables its legacy wait-kick automatically because
the Rosetta workaround is no longer needed.

If you can't upgrade yet, these mitigations reduce — but do not cure —
the freeze frequency:

- Run the game in **Windowed** or **Borderless Windowed** mode (not Fullscreen)
- D4 Graphics → disable **FSR**; set **Background FPS** to 30
- Keep **Settings → General → Synchronisation** on **None** (the default); ESync and MSync can themselves freeze the game

### First-launch shader compile hang

About half the time, the very first launch hangs during the initial
Metal pipeline shader compile — a race in Apple's D3DMetal pipeline
state object creation. Force-quit (`⌘⌥⎋`) and relaunch; the second
launch always works because the shader cache is now warm.

### Spaces / Mission Control freeze

Switching macOS Spaces or invoking Mission Control while D4 is running
in fullscreen can wedge the game's main window thread (an AppKit
busy-spin variant). Running in **Borderless Windowed** mode avoids this
entirely.

### WoW Forever: garbled login screen after raising graphics

With **Multisample Anti-Aliasing** (MSAA) or **CMAA 2** anti-aliasing
switched on, the next launch can hang the GPU on the login screen. WoW
then resets its graphics device and the screen turns white with coloured
squares. The same settings work fine in-world; only the login screen is
affected.

Seen during the beta; not yet re-tested on the release build.

Switch both off in-game before you quit. If you're already stuck, quit
the game and edit `WTF/Config.wtf` in the game folder (the game installs to
`drive_c/Program Files (x86)/World of Warcraft/_forever_/` inside the
bottle, by default `~/Library/Application Support/D4Mac/Bottle/`):

```
SET MSAAQuality "0"
SET ffxAntiAliasingMode "0"
```

Every other graphics setting can stay as high as you like.

## Requirements

- Apple Silicon Mac (M1, M2, M3, M4 — any)
- macOS 14 (Sonoma) or later — **macOS 26.5 Tahoe strongly recommended** for D4 stability (see [Known issues](#known-issues))
- Rosetta 2 — D4Mac checks for it on launch and offers to install it (asks for an administrator password). Manual install: `softwareupdate --install-rosetta --agree-to-license`
- ~2.1 GB free for the `.app` bundle (~850 MB download), plus space for the Battle.net + game install (Diablo IV is ~80 GB)
- Apple ID (only if Gatekeeper prompts you to verify the bundle on first launch)

Intel Macs are not supported and will not be — Apple's GPTK is Apple-Silicon-only.

## Install

1. Grab the latest signed `D4Mac.dmg` from the [Releases page](https://github.com/MichaelLod/D4Mac/releases/latest).
2. Open it, drag `D4Mac.app` to `/Applications`.
3. Launch it and click **Install Battle.net**. D4Mac downloads Blizzard's installer, sets up its Wine bottle (~2 minutes on the first run) and opens Battle.net Setup — click through its prompts. If Rosetta 2 isn't installed yet, D4Mac offers to install it first.
4. Log in to Battle.net, install your game, play.

If a launch ever gets weird (Battle.net hangs, login fails repeatedly, a game
is stuck on "Update — Queued"), quit Battle.net first, or force-quit it with
`⌘⌥⎋` if it hangs; the button below is disabled while it runs. Then open
**Settings → Advanced** and try **Reset launcher state**. It keeps your login
and all installed games.

If that doesn't help, use **Reset bottle…** and set Battle.net up again.

> ⚠️ **Reset bottle deletes Battle.net and every game installed in the
> bottle**, so you'll have to download them again. `D4Mac.app` itself stays
> untouched.

## Why this exists

Battle.net + Diablo IV on Apple Silicon already work via CrossOver, but
CrossOver is $74 and bundles features most users don't need. Apple's GPTK
is free for non-commercial redistribution, and Wine has been LGPL since
forever. There was no reason this had to cost anything — so it doesn't.

D4Mac is funded entirely by [beer tips](https://d4mac.com/#beer).
Optional, never gated, no nag.

## Build from source

```bash
git clone https://github.com/MichaelLod/D4Mac.git
cd D4Mac
Resources/Fonts/fetch.sh   # downloads MS Core Fonts (one-time)
Prereqs/fetch.sh           # downloads VC++ Redistributable (one-time)
# build.sh also auto-runs Prereqs/fetch-wine-libs.py to stage the x86_64
# FreeType/GnuTLS/SDL2 chain into the Wine runtime (one-time, ~10 MB from GHCR).
./build.sh                 # debug build
./build.sh --release       # optimised
./build.sh --release --notarize --dmg   # full release pipeline
```

You'll also need a built Wine 11.0 runtime staged at `../wine-cx26.1/`.
See [`THIRD_PARTY_LICENSES.md`](./THIRD_PARTY_LICENSES.md) for sources, or
the LGPL CodeWeavers release at [media.codeweavers.com/pub/crossover/source/](https://media.codeweavers.com/pub/crossover/source/).

`build.sh --release --notarize --dmg` produces a signed + notarised DMG ready for distribution. Notarisation requires:

- Developer ID Application certificate installed in your keychain
- Apple notarytool credentials saved as profile name `D4Mac` (`xcrun notarytool store-credentials D4Mac …`)

## Architecture

```
   ┌──────────────────────┐
   │   D4Mac.app (Swift)  │   SwiftUI launcher: bottle manager,
   │                      │   first-run installer, Battle.net launcher
   └──────────┬───────────┘
              │ spawns
              ▼
   ┌──────────────────────┐
   │   Wine 11.0 (LGPL)   │   PE loader, kernel32, ntdll, …
   │  + Apple GPTK 3.0    │   D3D12 / D3D11 (64-bit) → Metal forwarders
   │  + DXMT v0.72        │   D3D11 / DXGI (32-bit, BNet CEF) → Metal
   │  + MoltenVK          │   Vulkan fallback
   └──────────────────────┘
```

The whole runtime lives inside the `.app` bundle at
`Contents/SharedSupport/Wine/`. No system-wide install, no PATH
manipulation, no admin password.

## Repository layout

| Path                         | Purpose                                                                                              |
| ---------------------------- | ---------------------------------------------------------------------------------------------------- |
| `Sources/D4Mac/`             | SwiftUI launcher source                                                                              |
| `Resources/`                 | App icon, `Info.plist`, fonts, entitlements                                                          |
| `Resources/Fonts/fetch.sh`   | One-time fetch of MS Core Fonts For The Web                                                          |
| `Prereqs/fetch.sh`           | One-time fetch of VC++ Redistributable installers                                                    |
| `Prereqs/fetch-wine-libs.py` | Stages the x86_64 FreeType/GnuTLS/SDL2 chain into Wine's `lib/external` (GHCR bottles)               |
| `web/`                       | The [d4mac.com](https://d4mac.com) Next.js site (download landing page, BMC tip checkout, dashboard) |
| `build.sh`                   | Build / notarise / DMG packaging                                                                     |
| `THIRD_PARTY_LICENSES.md`    | Per-component licence breakdown                                                                      |
| `LICENSE`                    | MIT — for the launcher source only                                                                   |

## Reporting issues

Use [GitHub Issues](https://github.com/MichaelLod/D4Mac/issues/new/choose).
Include:

- macOS version (e.g. _14.5 Sonoma_)
- Mac model (e.g. _MacBook Pro M3 Pro_)
- D4Mac version (bottom right of the main window)
- D4Mac's log. Right after the problem happens, run this in Terminal and attach `D4Mac.log` from your Desktop:
  ```bash
  /usr/bin/log show --last 1h --info --predicate 'subsystem == "com.d4mac.app"' > ~/Desktop/D4Mac.log
  ```
  File paths in the log can include your macOS user name, so check it before you post it.
- Screenshots if you have them

## Licence

Launcher source: **MIT** — see [`LICENSE`](./LICENSE).

The `.app` bundle ships third-party binaries with their own licences.
Most importantly, **Apple's GPTK is redistributable for non-commercial
use only**, which means D4Mac itself can be freely distributed for
download but **may not be sold** while GPTK is bundled. See
[`THIRD_PARTY_LICENSES.md`](./THIRD_PARTY_LICENSES.md) for every
component and its terms.

## Not affiliated

D4Mac is a community project. Not affiliated with, endorsed by, or
sponsored by Blizzard Entertainment, Apple Inc., or CodeWeavers Inc.
"Diablo", "World of Warcraft" and "Battle.net" are trademarks of Blizzard Entertainment.
