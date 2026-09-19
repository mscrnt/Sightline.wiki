# Running the Game

`tools\windows\play.ps1` launches the native Windows build as something you
can play: a window, real-time pacing at 60 fps, live keyboard and mouse. Run
it from an ordinary PowerShell prompt at the repository root. It needs a ROM
([[ROM Setup|ROM-Setup]]) and builds first if `build\win32\sightline.exe` is
missing.

```powershell
.\tools\windows\play.ps1                             # the game's own front end
.\tools\windows\play.ps1 -Level dam -Difficulty 2    # straight into a level
```

## What to expect

This is the native Windows build: the game code compiled as a 32-bit Windows
executable against a thin SDL2 platform layer and an OpenGL renderer, reading
level data, models and textures out of your own ROM at run time. No emulator
is involved. Original behaviour — Rare's bugs included — is preserved by
default; the few intentional changes sit behind toggles that default to the
original ([[Original Behaviour and Toggles|Original-Behaviour-and-Toggles]]).

With no `-Level`, the game boots the way the cartridge does: the boot
sequence, then file select, mission select and difficulty select. Naming a
level skips all of that and loads the stage directly.

The cartridge save lives outside the repository at
`%LOCALAPPDATA%\sightline\eeprom.bin` (override with `SL_SAVE`), so options
and progress survive between launches. Each launch also records its input
stream and log under `%USERPROFILE%\.sightline\runs` (the last five are kept;
`SL_RUN=0` turns this off).

## Options

| Parameter | Effect |
|---|---|
| `-Level <name>` | Direct boot into a level instead of the front end. See the level names below. Overridable with `SL_LEVEL`. |
| `-Difficulty <0..3>` | 0 Agent, 1 Secret Agent, 2 00 Agent, 3 007. Direct boot only (the front end has its own difficulty select). Default 1. Overridable with `SL_DIFFICULTY`. |
| `-Size WxH` | Window size. Default `960x720`. Overridable with `SL_WINDOW_SIZE`. |
| `-Cheats <list>` | Developer: switch on the game's own cheats for a direct-boot level, by the cheat menu's names (`allguns`, `maxammo`, `invincible`, `infammo`, `2xhealth`, `dkmode`, `paintball`, `tiny`, `turbo`, …) or by number. A cheated mission is not recorded as completed — the cartridge's own rule. |
| `-Weapon <name>` | Developer: the item Bond holds once the level is in first person (`pp7`, `dd44`, `klobb`, `kf7`, `zmg`, `d5k`, `phantom`, `ar33`, `rcp90`, `shotgun`, `autoshotgun`, `sniper`, `cougar`, `goldengun`, `laser`, `grenadelauncher`, `rocketlauncher`, `grenade`, `timedmine`, `proximitymine`, `remotemine`, `taser`, …). Added to the inventory with a full load if the level did not hand it out. Direct boot only. |
| `-TeleportMark <file>` | Developer: start at a viewpoint saved in a mark file from an earlier run. Direct boot only. |
| `-Quiet` | Skip the controls summary. |
| `-NoConsoleCapture` | A low-overhead launch with no run capture and no extra console. Not recorded. |
| `-MeasurementMode` | The canonical measurement launch (fixed window, scratch save, exits at frame 1600, spawns its own console window by design). Not for playing. |

Example:

```powershell
.\tools\windows\play.ps1 -Level surface -Cheats allguns,maxammo -Weapon sniper
```

Level names are resolved through `tools\native\levelstage.py`, so `play.ps1`
needs Python (`.venv\Scripts\python.exe`, `SL_PYTHON`, or `python.exe` on
PATH) whenever `-Level` is given.

## Controls

As printed by `play.ps1`:

| Action | Keyboard / mouse | Gamepad |
|---|---|---|
| capture the pointer | click in the window | — |
| move | W A S D | left stick |
| look | mouse | right stick |
| fire | left mouse (F on the keyboard also fires) | R1 or R2 |
| aim | right mouse, or Q | L1 or L2 |
| use / reload | E or Space | A or B |
| next weapon | R | X |
| watch / pause | Tab or Esc | Start |
| d-pad | arrow keys | — |
| menus | move the mouse to point, left click to select; W A S D or the arrows move, the wheel steps up and down, Enter selects, Esc backs out | |
| intros | left click, or any button, skips one screen | |
| quit | close the window (Alt+F4) | |

**Esc does not quit.** Tab and Esc open the watch; closing the window is the
way out.

### The front end is pointed at with the mouse

GoldenEye's own menus have always worked from a cursor. The mouse moves that
cursor, so the highlight you see is the game's, and left click is its A
button. The pointer is confined to the window there but stays visible. The
whole front end is playable with the mouse alone: click through the intros
one screen per click, then point and click your way to a level.

### Pointer capture in play

In play the pointer is not taken until you click in the window. That first
click only captures — it does not fire, and neither does the click that
started the level. Opening the watch gives the pointer back and closing it
takes it again with no second click; alt-tabbing away releases it until you
come back. `SL_MOUSE=0` disables capture entirely and leaves the keyboard
working.

Keyboard and mouse feel the same whichever in-game control style is
selected; they do not go through the N64 stick for movement. The gamepad is
unchanged and follows the in-game control style — for modern twin-stick on a
pad pick **2.2 Galore**.

## Level names

Names accepted by `-Level`, in campaign order. They are the keys of the
trace harness's own level table (`tools/trace/sltrace/levelboot.py`), which
`play.ps1` resolves through `tools/native/levelstage.py`.

| Name | Mission | | Name | Mission |
|---|---|---|---|---|
| `dam` | Dam | | `archives` | Archives |
| `facility` | Facility | | `streets` | Streets |
| `runway` | Runway | | `depot` | Depot |
| `surface` | Surface 1 | | `train` | Train |
| `bunker1` | Bunker 1 | | `jungle` | Jungle |
| `silo` | Silo | | `control` | Control |
| `frigate` | Frigate | | `caverns` | Caverns |
| `surface2` | Surface 2 | | `cradle` | Cradle |
| `bunker2` | Bunker 2 | | `aztec` | Aztec |
| `statue` | Statue | | `egypt` | Egyptian |

The table also carries three non-campaign keys — `citadel`, `complex` and
`temple` — which the harness excludes from its gate. They resolve, but the
public tree makes no claim about how they behave natively.

## Saves and other files

The native build keeps everything it writes outside the repository:

| What | Where | Override |
|---|---|---|
| The cartridge save (EEPROM) | `%LOCALAPPDATA%\sightline\eeprom.bin` | `SL_SAVE` |
| Run capture: each launch's input stream, log and crash report (last five kept) | `%USERPROFILE%\.sightline\runs\` | `SL_RUN_DIR`; `SL_RUN=0` disables |
| Boot models you install with `asset-import.ps1` | `%LOCALAPPDATA%\sightline\assets\` | `SL_ASSET_OVERRIDE_DIR` |

`play.ps1` creates the save directory if it is missing. Because the save
lives outside the tree, pulling a new version or deleting the checkout does
not touch it. In-game options (control style, look inversion for the pad,
and so on) are the cartridge's own and are stored in that save; the public
tree has no separate native settings file.

## Environment tweaks

Set these in the shell before launching:

```powershell
$env:SL_MOUSE_SENS = "10"     # faster look (default 6)
$env:SL_MOUSE_INVERT = "1"    # invert mouse pitch
$env:SL_MOUSE = "0"           # never capture the pointer
$env:SL_LOOK_INVERT = "1"     # invert pitch on every device
$env:SL_FPS = "30"            # pace to something other than 60
```

Other variables `play.ps1` honours: `SL_ROM`, `SL_LEVEL`, `SL_DIFFICULTY`,
`SL_WINDOW_SIZE`, `SL_SAVE`, `SL_PYTHON`. Everything else in the environment
is passed through to the game untouched.

## Related

- [[Getting Started|Getting-Started]]
- [[Troubleshooting|Troubleshooting]]
- [tools/windows/README.md](https://github.com/mscrnt/Sightline/blob/master/tools/windows/README.md)
