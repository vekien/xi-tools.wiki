# Anim: Chain Clips in One Schedule

One routine can play several clips in sequence. That's how you get **transition, then
loop** — the thing a single clip can't do.

Retail does this everywhere: the sit routine plays the sit-*down* clip once, then the
*sitting* idle forever. A tiger's `dead` plays the die clip, then holds the corpse
pose.

## Interactive

```bash
xi anim schedule create rom9/25/40
```

Asks for the routine tag, then clips in play order (Enter to finish), whether the last
one loops, and offers a per-clip tuning pass.

## Direct

```bash
xi anim schedule create rom9/25/40 --tag sit0 --clip sitd --clip siti
```

Order matters — that's play order. `sitd` (sit down) runs once, then `siti` (sitting
idle) loops forever.

## Options

| Option | Default | Description |
|---|---|---|
| `--tag NAME` | wizard prompts | Routine tag the cutscene fires, up to 4 chars. **Required** with `--clip` |
| `--clip NAME` | wizard prompts | A clip to chain, in play order. Repeat once per clip |
| `--loop-last` / `--no-loop-last` | `--loop-last` | Loop the final clip forever, vs play once and hold |
| `--blend N` | `15` | Crossfade into the first clip and out of the last, in frames (30/s) |

`--tag` is the 4-character routine name — a digit-less short name is slot-numbered
(`sit` becomes `sit0`). See [Edit a Schedule](Anim-Schedule-Edit#the-two-arguments).

## What it decides for you

| | |
|---|---|
| **Timing** | Each clip starts when the previous one's window ends. Auto-chained |
| **Duration** | 2x clip length each — one natural-speed play-through |
| **Loops** | Earlier clips play once and hold; the **last** clip loops forever |
| **Blend** | Fades in on the first clip, out on the last. Joins between clips hard-cut |

The hard-cut joins are deliberate — chained poses already align by construction.
Retail's sit routine is `10/0` into `0/20`.

## Don't loop the last clip

```bash
xi anim schedule create rom9/25/40 --tag bow0 --clip bowd --clip bowu --no-loop-last
```

Plays through and holds the final frame.

## Set the crossfade

```bash
xi anim schedule create rom9/25/40 --tag sit0 --clip sitd --clip siti --blend 20
```

## Afterwards

`schedule edit` can still change the blend on a chain, but not `--dur`, `--loop` or
`--loops` — those are per-clip and ambiguous across a chain. To change them, re-run
`create`.

## Gotcha

**The editor's 3D preview only plays the first clip.** The full chain runs in game.

## Next

* [Edit a Schedule](Anim-Schedule-Edit)
* [List Schedules](Anim-Schedule-List)
