# Troubleshooting

The problems the scripts in `tools\windows` already diagnose, and what each
message means. If a message is not listed here, the script that printed it
usually explains itself in the lines that follow.

## `sightline: no ROM at '...'`

`play.ps1` and `test.ps1` look for the ROM at `SL_ROM`, falling back to
`baserom.u.z64` in the repository root, and stop with this message when
neither exists. Nothing ROM-derived ships in the repository, so there is no
fallback. Either copy your dump to `baserom.u.z64` or set `SL_ROM`:

```powershell
$env:SL_ROM = "D:\Games\GoldenEye\baserom.u.z64"
```

`setup.ps1` reports the ROM too (`ROM (for play.ps1)`), but a missing ROM is
not a build failure — `build.ps1` does not read it. See
[[ROM Setup|ROM-Setup]].

## The file is there but the game does not run correctly

The native launcher does not validate the ROM. Check it yourself:

```powershell
(Get-Item .\baserom.u.z64).Length                    # 12582912
(Get-FileHash .\baserom.u.z64 -Algorithm SHA1).Hash  # ABE01E4AEB033B6C0836819F549C791B26CFDE83
```

- **Wrong size** — usually still a zip (Sightline does not read archives;
  extract it first), a different region, or a file with a header added.
- **Right size, wrong hash** — usually a byte-swapped (`.n64` / `.v64`) or
  modified dump. Convert it to a big-endian `.z64` with a ROM tool, or
  re-dump. A swapped file will not run correctly and the launcher will not
  tell you why.

On Linux, `make verify-rom` tests size, magic, region and hash separately
and names the actual cause.

## `baserom.u.z64.z64` — the hidden-extension trap

Windows Explorer hides known extensions by default, so renaming an extracted
`007 - GoldenEye (USA).z64` to `baserom.u.z64` in Explorer can silently
produce `baserom.u.z64.z64`, which the scripts do not find. Check the real
name in PowerShell:

```powershell
Get-ChildItem .\baserom*
```

Or skip the rename entirely and point `SL_ROM` at the file where it is.

## `setup.ps1` reports `MISS` on a toolchain component

`setup.ps1` without arguments only reports. Each `MISS` line names what is
missing and the summary lists the packages that would fix it:

```powershell
.\tools\windows\setup.ps1 -Install       # installs them with pacman
.\tools\windows\setup.ps1 -Install -Yes  # without prompting
```

If MSYS2 itself is not found, install it (`winget install --id
MSYS2.MSYS2`) or name where it lives with `-Msys2Root <path>` or
`SL_MSYS2_ROOT`. A named root is authoritative; the script will not fall
back to another installation.

## `matching-build map  build\u\ge007.u.map is absent` / `build.ps1: missing ...ge007.u.map`

`build.ps1` needs the linker map from the matching build to place the
ROM-flavoured symbols. `-Install` cannot provide it: the map is produced by
`make matching`, which needs the MIPS/IDO toolchain on Linux. Run the
matching build once (WSL2 or the repository's Docker image, on a real Linux
filesystem) so that `build/u/ge007.u.map` exists, then build on Windows.
See [[Building|Building]].

## `sightline: no Python to resolve the level name with`

`play.ps1 -Level <name>` and `test.ps1` resolve the level name through
`tools\native\levelstage.py`, so they need a Python interpreter:
`.venv\Scripts\python.exe`, the path in `SL_PYTHON`, or `python.exe` on
PATH. Create the repository venv with `python -m venv .venv`, or set
`SL_PYTHON`. `setup.ps1` reports which Python it found under `python`.

## `sightline: unknown level '<name>'`

The name is not one the resolver knows. Use the harness names — `facility`,
`dam`, `runway`, `surface`, `bunker1`, `silo`, `archives`, and so on; the
full list is in [[Running the Game|Running-the-Game]].

## The mouse does not look around

In play the pointer is not captured until you **click in the window**. That
first click only captures; it does not fire. Alt-tabbing away releases the
pointer until you come back, and opening the watch (Tab or Esc) gives it
back on purpose. If you want the pointer never taken at all — for example to
play on the keyboard alone — set:

```powershell
$env:SL_MOUSE = "0"
```

## Esc does not quit

By design. Tab and Esc open the watch; closing the window (Alt+F4) is the
way out.

## `test.ps1` fails with no `survived` line

The headless acceptance passes only when the binary itself prints
`sightline native: survived <N> pumped frames` and exits 0. A run that
exits 0 without that line, or that has not exited within `-TimeoutSeconds`
(default 180), is reported as a failure. On failure `test.ps1` prints the
tail of the run's output and the path of the full log under
`build\win32\tmp\`.

## Related

- [[Getting Started|Getting-Started]]
- [[Running the Game|Running-the-Game]]
