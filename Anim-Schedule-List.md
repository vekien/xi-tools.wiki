# Anim: List Schedules

See every routine a model can play — exactly what the cutscene author's "Anim"
dropdown shows.

```bash
xi anim schedule list rom9/25/40
```

```
 routine  plays clip  blend in/out  loops
 ----------------------------------------
     ati0  at00        10/10f        x1
     dead  ded0-cor0   20/0f         inf
     tlk0  tlk         10/10f        x1
```

## Reading it

| Column | Meaning |
|---|---|
| **routine** | The 4-char tag a cutscene fires |
| **plays clip** | The clip(s) it plays. An arrow means a chain |
| **blend in/out** | Crossfade frames — first clip's fade-in, last clip's fade-out |
| **loops** | `x1` plays once and holds, `inf` loops forever |

## If your clip isn't listed

It's a clip, not a routine. Wrap it:

```bash
xi anim schedule add rom9/25/40 --clip tlk0
```

See [What Is a Schedule?](Anim-What-Is-a-Schedule) for why this is necessary.

## Compare with the raw clips

```bash
xi anim list rom9/25/40
```

That lists every clip in the DAT. `schedule list` lists only the ones a cutscene can
reach. The gap between the two is what needs scheduling.

## Next

* [Add a Schedule](Anim-Schedule-Add)
* [Edit a Schedule](Anim-Schedule-Edit)
