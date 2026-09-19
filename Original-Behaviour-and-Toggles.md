# Original Behaviour and Toggles

## The rule

When the native build and the cartridge disagree, the cartridge is right.
Original behaviour — including Rare's bugs — is preserved by default. The
decomp's bugs are Rare's bugs, faithfully reproduced; changing them alters
game feel and breaks parity with how the game is remembered.

Only three kinds of defect are fixed outright: crashes, AI stalls and
softlocks, and anything blocking a roadmap phase. Any other intentional
change to behaviour goes behind a **runtime toggle that defaults to the
original behaviour**, and is recorded in
[docs/divergences.md](https://github.com/mscrnt/Sightline/blob/master/docs/divergences.md)
before the trace baseline is touched — with the tick, the affected fields,
the toggle name and its default. That file is append-only, and it is the
authority on what has been changed on purpose.

The rule itself is number 5 of the project's non-negotiables in
[docs/project-rules.md](https://github.com/mscrnt/Sightline/blob/master/docs/project-rules.md).

## Documented toggles

These are the toggles `docs/divergences.md` documents as of the current
public tree. Each is an environment variable read by the native build; set
it in the shell before launching `play.ps1`.

| Toggle | Default | What it controls |
|---|---|---|
| `SL_PROP_FADE` | `0` | Distance fade of props. With the default, props are fully visible until the near-fog visibility cull, and the translucent distance-fade band Rare's code applies is removed. `SL_PROP_FADE=1` restores Rare's translucent fade exactly. **This is the documented exception to the default-original rule**, an explicit project-owner decision (D-004). |
| `SL_VISRANGE_LEVELSCALE` | `0` (Rare's behaviour) | On Dam, Surface and Surface 2 only. `=1` divides the near-fog visibility triple by the level visibility scale, as its two sibling values already are, so small props on those three levels stop vanishing far nearer than their neighbours. Off by default because the asymmetry is the cartridge's own (D-003). |
| `SL_MOUSE_LINEAR_LOOK` | `1` (on) | Mouse look is derived linearly from mouse counts instead of through the stick's squared response curve, which made the same physical sweep turn by different amounts depending on speed. `=0` restores the previous routing. Affects a live, captured mouse only; the gamepad keeps Rare's stick model. The cartridge had no mouse, so there is no original mouse behaviour being overridden. |

Two further entries (D-001 and D-002) change how a live keyboard and mouse
drive look-ahead auto-centring and aim mode. They have no environment
variable: the changed code runs only when a live keyboard/mouse is the input
producer, so a gamepad, every headless run and every recorded replay take
the original path by construction.

```powershell
$env:SL_PROP_FADE = "1"            # Rare's translucent distance fade
$env:SL_VISRANGE_LEVELSCALE = "1"  # scaled near-fog thresholds on Dam/Surface
$env:SL_MOUSE_LINEAR_LOOK = "0"    # the old squared mouse-look routing
.\tools\windows\play.ps1 -Level dam
```

## What a divergence entry contains

Every entry in `docs/divergences.md` records the date and phase, the levels
and the first tick affected, which hashed state fields differ, the toggle and
its default, what changed in terms a reader can verify against the game, why
it was worth breaking parity for, and why it is safe — which other levels
were replayed and what did not move. Unintentional divergences are bugs and
never go in the file; the code is fixed, not the baseline.

## Related

- [[Trace Harness|Trace-Harness]] — how divergences are detected
- [[Running the Game|Running-the-Game]] — the other environment tweaks
