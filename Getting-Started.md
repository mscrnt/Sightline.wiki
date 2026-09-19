# Getting Started

The Windows quick start, condensed from
[readme.md](https://github.com/mscrnt/Sightline/blob/master/readme.md). Every
command runs from an ordinary Windows PowerShell prompt at the repository
root — no MSYS2 shell, no Git Bash, no WSL. You need Git for Windows to
clone. The landing page and short docs at
[sightline.loadbearing.games](https://sightline.loadbearing.games) cover the
same steps in brief.

Sightline does not include a GoldenEye ROM. You need your own dump of the
NTSC-U cartridge; see [[ROM Setup|ROM-Setup]] for the supported dump and how
to check it.

## 1. Clone the repository

```powershell
git clone https://github.com/mscrnt/Sightline.git sightline
cd sightline
```

## 2. Supply your ROM

Sightline reads a plain, uncompressed, big-endian `.z64` dump of GoldenEye
007 (USA). Either place it at `baserom.u.z64` in the repository root, or point
`SL_ROM` at it:

```powershell
$env:SL_ROM = "D:\Games\GoldenEye\baserom.u.z64"
```

Both locations are ignored by Git; the ROM must never be committed. If your
dump came as a zip, or as a `.n64` / `.v64` file, read [[ROM Setup|ROM-Setup]]
before going further — the native launcher does not check the file for you.

## 3. Set up the Windows toolchain

```powershell
.\tools\windows\setup.ps1            # diagnose what is present
.\tools\windows\setup.ps1 -Install   # install the missing MSYS2 packages
```

`setup.ps1` uses MSYS2 purely as a toolchain provider (`winget install --id
MSYS2.MSYS2` if you do not have it) and installs the 32-bit mingw packages
the build needs: the i686 compiler and binutils, pkgconf and SDL2. It also
checks for Python and for the matching build's linker map, which `build.ps1`
requires — see [[Building|Building]] for that prerequisite.

## 4. Build

```powershell
.\tools\windows\build.ps1
```

produces `build\win32\sightline.exe` with its runtime DLLs staged next to it.
`build.ps1` does not read the ROM; the ROM is read at run time.

## 5. Run

```powershell
.\tools\windows\play.ps1                        # the game's own front end
.\tools\windows\play.ps1 -Level dam -Difficulty 2   # straight into a level
```

`play.ps1` builds first if the executable is missing, and prints the
controls. Mouse and keyboard work out of the box; the front end is driven by
pointing and clicking. See [[Running the Game|Running-the-Game]] for every
option, the controls table and the environment tweaks.

## 6. Optional smoke test

```powershell
.\tools\windows\test.ps1
```

runs the headless Facility acceptance (300 pumped frames, no window) and
reports the result through its exit code.

## What else is in `tools\windows`

- `package-demo.ps1 -Rom <path> -OutFile <path>` bundles a build with a ROM
  you supply into a single private, local executable. Its output contains
  your ROM and is not something the repository ships or that you may
  redistribute.
- `asset-import.ps1` installs your own glTF model as a boot-screen
  replacement — see [[Custom Boot Models|Custom-Boot-Models]].

The matching build and the trace tooling are driven through `make` on Linux
(`make matching`, `make trace-verify`); see [[Building|Building]] and
[[Trace Harness|Trace-Harness]].
