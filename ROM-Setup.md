# ROM Setup

Sightline ships no game assets and no ROM. Level data, models and textures
are read out of your own ROM at run time; nothing ROM-derived is committed or
distributed.

## The supported dump

The native build and the matching build target the NTSC-U cartridge:

| | |
|---|---|
| Region | USA / North America (`ge007.u.z64`) |
| Format | plain, uncompressed, big-endian `.z64` |
| Size | 12 582 912 bytes (12 MiB) |
| SHA-1 | `ABE01E4AEB033B6C0836819F549C791B26CFDE83` |

The matching build also targets the JP and PAL dumps upstream supports; the
native Windows launcher is documented against the US dump.

## Where to put it

Either of these works. Both are ignored by Git, and the ROM must never be
committed.

1. Copy the file to `baserom.u.z64` in the repository root, or
2. leave it where it is and point `SL_ROM` at its full path:

```powershell
$env:SL_ROM = "D:\Games\GoldenEye\baserom.u.z64"
```

`play.ps1`, `test.ps1` and `setup.ps1` all read `SL_ROM` first and fall back
to `baserom.u.z64`. No rename is needed when you use `SL_ROM`.

## If your dump came as an archive

If you have something like `007 - GoldenEye (USA).zip`:

- Extract it first (right-click → Extract All, or `Expand-Archive`).
  Sightline does not read archives.
- The extracted file is typically `007 - GoldenEye (USA).z64`. Copy it to
  `<repo>\baserom.u.z64`, or set `SL_ROM` to its full path.
- Windows Explorer hides known extensions by default, so a rename can
  silently produce `baserom.u.z64.z64`. Check with `Get-ChildItem` or `dir`
  in PowerShell, which shows the real name.

## Byte-swapped dumps

If the extracted file is `.n64` or `.v64`, it is byte-swapped. Convert it to
a big-endian `.z64` with a ROM tool (or re-dump) before use. **The native
launcher does not detect this and will not run correctly** with a swapped
file. The header magic tells the formats apart:

| Magic | Meaning |
|---|---|
| `80 37 12 40` | `.z64`, big-endian — correct |
| `37 80 40 12` | `.v64`, 16-bit byte-swapped |
| `40 12 37 80` | `.n64`, 32-bit word-swapped |

## Self-check in PowerShell

The native launcher does not verify the file for you, so check it yourself:

```powershell
(Get-Item .\baserom.u.z64).Length                    # 12582912
(Get-FileHash .\baserom.u.z64 -Algorithm SHA1).Hash  # ABE01E4AEB033B6C0836819F549C791B26CFDE83
```

Size and hash must both match. A wrong hash with the right size usually means
a byte-swapped or modified dump; a wrong size usually means an archive, a
different region, or a file with a header added.

## What `make verify-rom` checks

The matching build's Makefile (Linux) has a stricter gate, and `make matching`
runs it first and refuses to build on failure:

```
make verify-rom
```

It tests size, then the header magic, then the region byte at offset `0x3E`
(`E` = USA, `P` = Europe, `J` = Japan), then the SHA-1, and names the actual
cause — so a byte-swapped dump is reported as byte-swapped rather than as a
bare hash mismatch. Expected output for the US ROM:

```
size    12582912 bytes (12 MiB)
magic   0x80371240        (z64, big-endian)
region  country code 'E'  (USA / North America)
sha1    abe01e4aeb033b6c0836819f549c791b26cfde83
```

See [docs/toolchain.md](https://github.com/mscrnt/Sightline/blob/master/docs/toolchain.md)
for the full description.

## Related

- [[Getting Started|Getting-Started]]
- [[Troubleshooting|Troubleshooting]] — the "no ROM at …" message and the
  hidden-extension trap
