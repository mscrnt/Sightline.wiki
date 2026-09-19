# Building

Two builds exist, and they are different things:

- the **native Windows build** — `build\win32\sightline.exe`, produced by
  `tools\windows\build.ps1`. This is what you play.
- the **matching build** — the original decomp compiled to a byte-identical
  N64 ROM with the IDO compiler, driven by `make` on Linux. This is the
  correctness oracle and is kept buildable permanently.

The native build depends on one output of the matching build (its linker
map), so read the prerequisite note below before starting from a bare
Windows machine.

## The Windows workflow

Three commands and one gate, all from an ordinary Windows PowerShell prompt
at the repository root:

```powershell
.\tools\windows\setup.ps1     # check the toolchain (add -Install to fix it)
.\tools\windows\build.ps1     # build build\win32\sightline.exe
.\tools\windows\play.ps1      # launch the game
.\tools\windows\test.ps1      # headless Facility acceptance
```

### `setup.ps1` — what it checks and installs

`setup.ps1` reports; `setup.ps1 -Install` installs what is missing with
MSYS2's `pacman`. MSYS2 is used purely as a **toolchain provider** — nothing
asks you to open an MSYS2 shell, and nothing is downloaded into the
repository. If you do not have MSYS2:

```powershell
winget install --id MSYS2.MSYS2
.\tools\windows\setup.ps1 -Install
```

Every requirement is validated by querying the executable, and the last check
compiles and links a real SDL2 program and reads its PE header back, so
"Toolchain satisfied" means the toolchain actually produced a 32-bit,
large-address-aware image with SDL2 linked. The checks:

| Check | Package installed by `-Install` |
|---|---|
| `i686-w64-mingw32-gcc` (targets i686) | `mingw-w64-i686-gcc` |
| binutils (`as`, `ld`, `objdump`, `nm`) | `mingw-w64-i686-gcc` / `mingw-w64-i686-binutils` |
| `pkgconf` (asked for the SDL2 flags) | `mingw-w64-i686-pkgconf` |
| SDL2 development files and a 32-bit `SDL2.dll` | `mingw-w64-i686-SDL2` |
| `sed` (applies `tools/native/aiprint.sed`) | `sed` |
| Python — `.venv\Scripts\python.exe`, or `python.exe` on PATH | not installed; create the venv yourself with `python -m venv .venv` |
| the matching build's map, `build\u\ge007.u.map` | not installable — see below |
| a ROM at `SL_ROM` or `baserom.u.z64` | reported, but not a build requirement |

Parameters: `-Install`, `-Yes` (do not prompt before installing), and
`-Msys2Root <path>` (or the `SL_MSYS2_ROOT` environment variable) when MSYS2
is not in one of the usual places. An explicitly named root is
authoritative; the script will not quietly fall back to another
installation.

### Prerequisite: the matching build's linker map

`build.ps1` refuses to run without `build\u\ge007.u.map`. The build's
`gen_segments.py` reads that map to place the ROM-flavoured symbols. The map
is produced by the matching build (`make matching`), which needs the
MIPS/IDO toolchain on Linux and is not part of the Windows workflow. A fresh
clone on a Windows-only machine therefore needs the matching build run once
(for example under WSL2 or in the repository's Docker image) to produce the
map before `build.ps1` can link.

### `build.ps1` — output

```powershell
.\tools\windows\build.ps1           # incremental
.\tools\windows\build.ps1 -Clean    # delete build\win32 first
```

Objects and the executable land in `build\win32\` (git-ignored). The script
stages the non-system runtime DLLs next to the exe — read out of the PE
import table rather than guessed — so a launch needs nothing on PATH. It also
converts the committed boot-model source packages under
`data\asset-overrides\source\` into `build\win32\data\asset-overrides\`
(see [[Custom Boot Models|Custom-Boot-Models]]).

`build.ps1` does not read the ROM; the ROM is read at run time. The build
flags (`-mno-ms-bitfields`, `-fno-common`, `-Wl,--large-address-aware`,
`-mconsole`, `-DSDL_MAIN_HANDLED`) are each there for a measured reason and
are documented in
[tools/windows/README.md](https://github.com/mscrnt/Sightline/blob/master/tools/windows/README.md).

Environment overrides: `SL_MSYS2_ROOT`, `SL_PYTHON`, `SL_TRACE_DEFS` (extra
`-D` flags; changing it invalidates all objects), `SL_SDL_CFLAGS` and
`SL_SDL_LIBS`.

### `test.ps1` — headless Facility acceptance

```powershell
.\tools\windows\test.ps1
.\tools\windows\test.ps1 -Runs 2
```

Boots the level with no window, pumps a fixed number of frames, and passes
only when the binary itself prints `sightline native: survived <N> pumped
frames` and exits 0. Anything else is a failure, including a zero exit with
no line. Parameters: `-Level` (default `facility`), `-Frames` (default 300),
`-Runs` (default 1), `-TimeoutSeconds` (default 180 — a hang is a failure
with evidence, not a test that never returns). It needs the ROM, and builds
first if the executable is missing.

## The matching build (Linux, `make`)

```
make verify-rom          # check the ROM before anything else
make venv                # Python tooling in .venv
make matching            # build tools, extract assets, build the ROM
make trace-verify        # replay every recorded trace, diff state hashes
```

`make matching` ends with `MATCH!` and writes `build/u/ge007.u.z64`, which is
bit-for-bit identical to the base ROM. It also produces
`build/u/ge007.u.map`, the map the Windows build needs.

The environment, package list, the vendored IDO recompiler, the two-phase
build (asset extraction writes source files that the main dependency graph
then globs, so it runs to completion first) and the known sharp edges are in
[docs/toolchain.md](https://github.com/mscrnt/Sightline/blob/master/docs/toolchain.md);
the upstream decomp's setup, including the Docker route, is in
[docs/SetupGuide.md](https://github.com/mscrnt/Sightline/blob/master/docs/SetupGuide.md).
Keep the repository on a real Linux filesystem under WSL2 (not `/mnt/c`):
the case-insensitive DrvFs mangles generated symbol files.

`make trace-verify` and the rest of the harness are described in
[[Trace Harness|Trace-Harness]].
