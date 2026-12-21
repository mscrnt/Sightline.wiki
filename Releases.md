# Releases

Sightline is released for Windows on the GitHub [Releases](https://github.com/mscrnt/Sightline/releases) page. You need your own compatible GoldenEye 007 (USA) ROM; see [[ROM Setup|ROM-Setup]]. The downloads contain no GoldenEye ROM, XBLA archive or ROM-derived game assets.

## Getting a release

The current release is **v0.6.1** for 64-bit Windows 10 and 11. Most players should download `Sightline-v0.6.1-setup.exe` from the [v0.6.1 release](https://github.com/mscrnt/Sightline/releases/tag/v0.6.1). It provides a guided installer and shortcuts. The same page also has a portable ZIP that keeps its saves and settings in the extracted folder, plus a plain Win64 game ZIP for advanced setups.

The release includes a `.sha256` file for each download and `SHA256SUMS.txt`. Compare a download with the hash shown there. For example:

```powershell
(Get-FileHash .\Sightline-v0.6.1-setup.exe -Algorithm SHA256).Hash
```

The expected v0.6.1 installer SHA-256 is `500f69f51bf5d6aa89dfaa1618d7e246971d134863a6b0e8f96e81111b70de68`. The portable ZIP is `0c325492a59428d21e68263c4f592cae6dc9ba9894eb108c1615dbefb77a3799`; the plain Win64 ZIP is `7255c910fad4156d9d2bfe141c766e2c5eb9252b6830fe3ef0f336011ed6dc9e`.

## v0.6.1 installer, portable and plain game packages

The game and launcher are native 64-bit Windows programs. The installer can upgrade an earlier installation while preserving the selected ROM path, saves and settings. It offers Original, optional Community HD and user-supplied XBLA artwork preparation. The Sightline Launcher includes settings presets and optional signed update checks. v0.6.1 improves host audio playback and adds volume controls, fixes the Boris weapon-load crash and repeated tank crush sounds, and makes Space crouch during play.

For portable play, extract `Sightline-v0.6.1-win64-portable.zip` and run `Sightline.exe`. Its saves and settings stay in the extracted folder. The portable copy does not update itself. The separate `Sightline-v0.6.1-win64.zip` contains the game and `Sightline.cmd` for advanced setups; run the command file after extracting the whole ZIP. Both ZIPs include a `README.txt` and `VERSION.txt`. See [[Getting Started|Getting-Started]] for setup steps and the [v0.6.1 release notes](https://github.com/mscrnt/Sightline/releases/tag/v0.6.1) for changes and limits.

## Historical v0.5.0 installer and portable package

Run the installer and choose your ROM. You may leave it where it is or have setup copy or move it into Sightline. Setup can prepare Community HD from its maintainers and XBLA artwork from your own remaster archive; both are optional. Start the installed game from its shortcut. The Sightline Launcher offers display and starting options and optional update checks. Updates currently download and verify the full signed installer.

For portable play, extract `Sightline-v0.5.0-portable.zip` and run `Sightline.exe`. Read its `README.txt` for ROM placement and Community HD setup. The portable package keeps saves and settings in its folder. [[Getting Started|Getting-Started]] has the short setup steps.

## Classic ZIP contents and first run

This section describes the historical v0.5.0 `win32.zip` package. The current v0.6.1 plain ZIP has a 64-bit game and its own `README.txt`.

| File | What it is |
|---|---|
| `sightline.exe` | the game: a 32-bit (i686, PE32) Windows executable |
| `SDL2.dll`, `libwinpthread-1.dll` | the runtime DLLs the executable imports (read off its import table at packaging time, not a hand-kept list) |
| `Sightline.cmd` | the launcher: finds your ROM, sets the launch environment and runs `sightline.exe` |
| `Get-Textures.cmd` | optional, since v0.3.0: fetches the Community HD texture pack from its maintainers and converts it for the COMMUNITY HD presentation (see [Classic ZIP first run](#classic-zip-first-run)) |
| `tools\get-textures.ps1`, `tools\community-source.json`, `tools\mapping\community.json` | what `Get-Textures.cmd` runs: the fetcher and converter, the pinned release's identity (repository, tag, asset name, size, SHA-256), and the texture-number mapping — identities only, no pixels |
| `data\asset-overrides\boot\*.slmodel` | the four Sightline-authored boot-screen models (CC0) |
| `data\asset-overrides\controllers\*.slmodel` | the Xbox and DualSense controller models drawn on the watch's controller page (third-party CC-BY-4.0 work, modified; see [[Custom Boot Models|Custom-Boot-Models]]) |
| `LICENSES\` | the Sightline code (0BSD) and artwork (CC0) grants, the inventory `README.md`, `asset-overrides-LICENSE.md`, and `third-party\controllers\<name>\ATTRIBUTION.md` for each controller model |
| `README.txt` | the ROM requirement, quick start, the optional Community HD textures, where files are written, how to verify the download |
| `VERSION.txt` | provenance: version, source commits and tags, build date, toolchain identity, build flags, and the SHA-256 of every file in the package (v0.3.0's also recorded the link-map input's hash) |

The package is built by `tools\windows\build.ps1` from a clean checkout of
the tagged commit and staged, validated and zipped by
`tools\windows\package-release.ps1` / `validate-package.ps1` — see
[[Building|Building]].

## Classic ZIP first run

1. Extract the whole ZIP to a folder of your choice. Running `sightline.exe`
   on its own is not the supported path: without the launcher's environment
   it opens no window and finds no ROM.
2. Give it your ROM — a plain, uncompressed, big-endian `.z64` dump of
   GoldenEye 007 (USA), 12582912 bytes, SHA-1
   `abe01e4aeb033b6c0836819f549c791b26cfde83`. `Sightline.cmd` looks, in
   order, at:
   - the `SL_ROM` environment variable, if it names a file;
   - the first `*.z64` beside `Sightline.cmd` — the simplest setup is to
     copy your dump into the extracted folder;
   - the path remembered from a previous run;
   - otherwise it asks you for the path **once** and remembers it in
     `%LOCALAPPDATA%\sightline\rom-path.txt`.
3. Double-click `Sightline.cmd`. It opens a 960x720 window (`SL_WINDOW_SIZE`
   overrides the initial size; the aspect-ratio setting then decides the
   width — see [[Running the Game|Running-the-Game]]).

The launcher checks the file's size; the game itself checks the `.z64`
magic and a checksum of the audio microcode segment at start-up, and refuses
a byte-swapped (`.n64` / `.v64`), patched or truncated ROM with the reason
on the console. See [[Troubleshooting|Troubleshooting]].

### Optional: the Community HD textures

Double-click `Get-Textures.cmd` once. It downloads the pinned official
release of the [GoldenEye 007 HD](https://github.com/GhostlyDark/GoldenEye-007-HD)
texture pack (created by intermissionfb, font textures by GhostlyDark)
straight from its maintainers, checks it against the size and SHA-256 in
`tools\community-source.json`, and converts it into
`%LOCALAPPDATA%\sightline\assets\texpacks\community`. It needs nothing but the
Windows PowerShell that ships with Windows; re-running it costs one hash
check. Then choose **OPTIONS → SETTINGS → DISPLAY → PRESENTATION = COMMUNITY
HD**, or press **F5** in a level. Sightline redistributes no part of the pack.

The XBLA presentation is not set up by the package: its texture pack and
world assets are prepared from your own copy of the remaster with a source
checkout — see [Running the Game → Presentation](Running-the-Game#presentation).

Nothing inside the extracted folder is written to. The package writes only
under `%LOCALAPPDATA%\sightline`:

| File | What |
|---|---|
| `eeprom.bin` | the cartridge save, created on first run |
| `config.ini` | the native settings (controls, bindings, display, presentation) |
| `rom-path.txt` | the ROM path, only if the launcher asked for it |
| `assets\texpacks\community\` | the converted Community HD textures, only if you ran `Get-Textures.cmd` |
| `cache\` | the downloaded pack archive, kept so a second run needs no network |

## System requirements

Windows 10 or 11 (x64) with OpenGL drivers. The build is 32-bit. No other
platform is supported.

## Versions

### v0.5.0 — Easier Setup and Updates

The [v0.5.0 release](https://github.com/mscrnt/Sightline/releases/tag/v0.5.0)
adds the signed Windows installer, Sightline Launcher and portable ZIP.
Setup can use your compatible ROM in place or copy or move it into Sightline.
It can prepare optional Community HD artwork from its maintainers or XBLA
artwork from your own archive. The launcher offers window, aspect,
presentation, sprint and Optimized Rendering choices. Update checks are
optional; updates download and verify the full signed installer.

The installer, game, launcher and uninstaller were signature-checked. The
installer passed an install/uninstall test, and existing saves and settings
were preserved. An intermittent NVIDIA OpenGL first-frame crash remains
under investigation; v0.5.0 does not claim to fix it.

### v0.4.1 — Save Persistence

`Sightline-v0.4.1-win32.zip`, SHA-256
`e6a0858b4929c41e4727e5727d9044c649588cb04c809a3adee0bc6fe6d24b0c`.
The [v0.4.1 release](https://github.com/mscrnt/Sightline/releases/tag/v0.4.1)
fixes the cartridge save failing to load after quitting and reopening.
Intact saves from older native builds are converted on first load; progress
already overwritten by a prior reset cannot be reconstructed. Keep your
`%LOCALAPPDATA%\sightline\eeprom.bin` when updating.

The presentation controls skip modes whose required assets are missing, so
F5 stays on ORIGINAL with only the base game. The file-select difficulty and
mission labels are centered in both 4:3 and 16:9. See the
[release notes](https://github.com/mscrnt/Sightline/blob/v0.4.1/docs/releases/v0.4.1.md)
for the validation scope and the known NVIDIA OpenGL fault.

### v0.4.0 — Optimized Rendering

`Sightline-v0.4.0-win32.zip`, SHA-256
`7c523780d46234e1f09425929ea558a5629f961a21d56a16045f0889b6788efb`. Notes:
the [v0.4.0 release page](https://github.com/mscrnt/Sightline/releases/tag/v0.4.0)
and [readme.md — Optimized rendering](https://github.com/mscrnt/Sightline/blob/master/readme.md#optimized-rendering).
It changes how the game is drawn, never how it plays: the simulation, the
controls and every timer are the same in both positions of the new setting.

- **OPTIMIZED RENDERING — OFF / ON, on by default:** indexed submission of
  the skydome's cloud draws, a GPU prepass for the background's clip
  positions, and a per-vertex CPU loop that skips the vertices no mesh of
  the frame reads. OFF draws all three through the original paths. In
  **OPTIONS → SETTINGS → DISPLAY** and the watch's **SIGHTLINE → GRAPHICS**;
  stored as `optimized_rendering` in `config.ini`, and a config written
  before this setting existed reads as on.
- **What was measured:** with the setting off for one start and on for the
  next, nine frame-matched moments across Runway, Frigate and Facility were
  byte-identical at 640×480. A four-start Runway comparison at 640×480 found
  no material regression under the project's narrow relative screen, which
  returned no optimization verdict. This is **not** a speed-up claim, not a
  1080p60 claim and not a promise about other scenes or resolutions.

Known issue: an intermittent first-frame fault inside the NVIDIA OpenGL
driver was observed during validation, including starts with the setting
off; its cause is unresolved (see [[Troubleshooting|Troubleshooting]]). The
gun-barrel / sniper intro's widescreen composition (internal #67) is still
open. Not in this release: modern lighting.

### v0.3.0 — Visual Fidelity

`Sightline-v0.3.0-win32.zip`, SHA-256
`ac2e621dcad78aeb72f8e8a1adcf8c6f3609a644001a9ac7da969cb252f0a554`. Notes:
[docs/releases/v0.3.0.md](https://github.com/mscrnt/Sightline/blob/master/docs/releases/v0.3.0.md).
Everything new changes how the game is drawn, never how it plays: the
simulation is the game's own in every setting, and every new setting
defaults to the v0.2.0 rendering.

- **PRESENTATION — ORIGINAL / COMMUNITY HD / XBLA:** one setting that moves
  the texture and world-asset providers together. COMMUNITY HD draws the
  GoldenEye 007 HD texture pack where it covers a texture (fetched by
  `Get-Textures.cmd`); XBLA draws the Xbox 360 remaster's textures,
  backgrounds, skies, characters, props and first-person models across all
  20 campaign missions, prepared from your own sources with a source
  checkout. Where the remaster and the game disagree, the difference is a
  numbered entry in `docs/divergences.md` that applies only under XBLA.
  F5, or View / Create on a controller, cycles it in a level.
- **WORLD DETAIL — ORIGINAL / ENHANCED:** props and characters are no longer
  withheld by the near-fog visibility range at the render seam. Render only.
- **FRAME RATE** (ORIGINAL, 30, 60, 120, 144, 165, 240, UNLIMITED) and
  **SHOW FPS:** frames presented between game frames with a blended camera;
  the simulation's rate and its per-tick traces are unchanged.
- **Fixes:** the model-code crashes when shooting guards (a byte-order
  defect in the native model loader, under every presentation); dynamic
  doors drawn at the game's own live box; destroyed objects kept;
  renderer repairs under XBLA.

Known and deferred: the gun-barrel / sniper intro's widescreen composition
(internal #67) is still open. XBLA frame time in dense views is open, and an
XBLA view too heavy for an extra frame is presented at the game's own rate
whatever the FRAME RATE row says; per-stage XBLA items are listed in
`docs/backlog.md`. XBLA preparation needs a source checkout; the package
carries no XBLA tooling. Not in this release: modern lighting.

### v0.2.0 — QoL Phase 1 (first Windows binary)

The first release with a downloadable binary, `Sightline-v0.2.0-win32.zip`.
Notes:
[docs/releases/v0.2.0.md](https://github.com/mscrnt/Sightline/blob/master/docs/releases/v0.2.0.md).

- **Controls:** semantic keyboard / mouse / controller controls — physical
  inputs bind to game actions (fire, aim, reload, interact, weapon cycle,
  zoom, crouch, sprint) rather than to N64 pad positions — with
  **persistent remapping** in the native settings.
- **Controller layouts and models:** the pad is a modern dual-stick
  controller with BUTTON LAYOUT presets (DEFAULT, SOUTHPAW, GREEN THUMB) and
  STICK LAYOUT presets; the watch's controller page draws the attached Xbox
  or DualSense controller with the family's own button names and the
  actions bound to them (a control bound to nothing reads UNBOUND). The
  bumpers mirror the triggers (RB / R1 fire, LB / L1 aim); the d-pad carries
  the weapon cycle and the zoom.
- **Mouse:** a sensitivity setting and a separate scoped (sniper / camera)
  sensitivity; invert mouse Y. Controller look sensitivity and stick
  deadzones.
- **Hold / Toggle** for crouch and for sprint.
- **Widescreen:** 4:3 / 16:9 / 21:9 / 32:9 aspect ratios (a wider view at
  the same height, never a stretch) with a FIELD OF VIEW setting; the
  widescreen cursor repair, so the game's pointer reaches the whole frame.
- **Display modes:** resolution, windowed / borderless / fullscreen, VSync.
- **Native SETTINGS pages** in the front end (OPTIONS → SETTINGS) and in the
  watch's SIGHTLINE page, persisted in `config.ini`.
- **4. QUIT GAME** on the main menu.
- **Nothing ROM-derived ships:** the two audio-microcode tables the v0.1.0
  executable compiled in are now derived from your own ROM at start-up.

Known and deferred: the gun-barrel / sniper intro's widescreen composition
is misaligned (internal #67), accepted as outstanding for v0.2.0 and
deferred to the next visual-fidelity release. Not in this release: world
detail profiles, Community HD / XBLA texture sets, modern lighting.

### v0.1.0 — pre-QoL native source checkpoint

A source-only tag: **no Windows binary is attached.** It marks the native
build as it stood after the full-campaign acceptance and before the QoL
line was integrated. No binary was published because that revision compiled
528 bytes of ROM-derived audio-microcode tables into its executable, and
Sightline does not distribute ROM-derived data. Notes:
[docs/releases/v0.1.0.md](https://github.com/mscrnt/Sightline/blob/master/docs/releases/v0.1.0.md).

## Related

- [[Getting Started|Getting-Started]]
- [[Running the Game|Running-the-Game]]
- [[Troubleshooting|Troubleshooting]]
- [readme.md — Start playing](https://github.com/mscrnt/Sightline/blob/master/readme.md#start-playing)
