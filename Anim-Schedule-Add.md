# Anim: Add a Schedule

Wrap an imported clip in a routine so a cutscene can play it.

```bash
xi anim schedule add ROM9/25/40.DAT --clip sit0 --loop
```

The clip must already be in the DAT. This adds the routine that plays it.

## The tag

`--tag` is the **routine tag** — the 4-character name a cutscene fires and the editor
lists. It defaults to the clip name.

A digit-less short name gets slot-numbered rather than space-padded, because the padded
form breaks exact tag matching in the editor:

```
tlk  ->  tlk0
sit  ->  sit0
```

A longer name is **silently truncated** to 4 characters — `specialmove` becomes
`spec`. Check the result with `xi anim schedule list`.

## Options

| Flag | Default | What it does |
|---|---|---|
| `--clip NAME` | required | The clip to play |
| `--tag NAME` | the clip name | The routine tag the cutscene fires. Up to 4 chars |
| `--loop` / `--no-loop` | `--loop` | Loop forever, or play once and hold |
| `--loops N` | — | Exact count. `0` is forever. Overrides `--loop` |
| `--blend N` | `15` | Crossfade in and out, in frames |
| `--trans-in N` / `--trans-out N` | — | Override one side of `--blend` |
| `--dur N` | 2x clip length | Playback window |

## Examples

```bash
# loop forever (default) — an idle, a sitting pose
xi anim schedule add rom9/25/40 --clip sit0 --loop

# play once and hold the last frame — a gesture
xi anim schedule add rom9/25/40 --clip tlk0 --no-loop

# a different tag from the clip name
xi anim schedule add rom9/25/40 --clip tlk0 --tag talk

# retail-style cast: 28 plays then hold
xi anim schedule add rom9/25/40 --clip cast --loops 28

# snappy in, slow release
xi anim schedule add rom9/25/40 --clip tlk0 --blend 8 --trans-out 20
```

## Do it during the import instead

```bash
xi anim import rom9/25/40 tlk yap.gltf --static-base --add-schedule --blend 12
```

One step. The routine tag defaults to the clip name; `--schedule-tag`, `--loop`,
`--no-loop`, `--loops` and `--blend` all work here too.

## How it works

It clones the model's cleanest single-clip routine, renames it to your tag, points it
at your clip, and sizes the playback window. The clone is spliced in beside the donor
so the clip reference resolves the same way.

**If it refuses**, the model has no clean donor — only complex routines with
sub-routines, sounds or VFX attached. It won't drag those along rather than guess.

## Notes

* It works on the DAT **as-is** — it does not restore `.base` first, so your imported
  clip survives.
* Re-running with the same `--tag` replaces that routine.
* Then hard-refresh the editor (**Ctrl+Shift+R**).

## Next

* [Edit a Schedule](Anim-Schedule-Edit)
* [Chain Clips in One Schedule](Anim-Schedule-Chain)
