# FX: Edit an Effect

```bash
xi fx set ROM/1/41 tki --color 00FF00 --scale-mul 4 --range 100 500
```

## Names match by prefix

```bash
xi fx set ROM/1/41 tki ...        # hits tki1, tki2, tki3, tki4, tki5
xi fx set ROM/1/41 tki5 ...       # just that one
xi fx set ROM/1/41 tki awa grid   # several at once
```

Pass an exact FourCC for one, a prefix for the whole family.

## Options

| Option | What it changes |
|---|---|
| `--pos X Y Z` (alias `--at-pos`) | Local position |
| `--scale X Y Z` | Scale — width, height, depth |
| `--scale-mul F` | Multiply current scale by F |
| `--color RRGGBB` | Tint colour. Also accepts `r,g,b` |
| `--range NEAR FAR` | Draw distance. FAR is the one that matters; NEAR is unused |
| `--spawn-interval FRAMES` | Frames between spawns. **Lower = denser** |
| `--count N` | Particles per spawn, 0–255 |
| `--autorun` / `--no-autorun` | Auto-spawn, vs waiting to be triggered |
| `--flow F` | Multiply texture/position flow speed |

## Examples

```bash
# denser, faster-spawning fountain
xi fx set ROM/1/41 tki --spawn-interval 2 --count 40

# move the water surface
xi fx set ROM/1/41 grid --pos -16 -0.4 5

# make a torch spawn on its own instead of waiting for a trigger
xi fx set ROM/1/41 fir0 --autorun
```

## Remember which way is up

`--pos` is raw effect space, where **`−Y` is up**. `-0.4` is slightly above `0`.
Positive Y buries it.

## Draw distance

```bash
xi fx set ROM/1/41 tki --range 100 500
```

An effect that vanishes when you back away has a short FAR. Raise it. This is the same
distance-cull idea as a placement's draw distance, but stored on the generator.

## Undo

Restore `<dat>.base`, or `xi zone reset ROM/1/41`.

## Next

* [Copy an effect](FX-Copy-an-Effect)
* [Delete an effect](FX-Delete-an-Effect)
