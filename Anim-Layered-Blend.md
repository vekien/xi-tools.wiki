# Anim: Import a Layered Blend Animation

## What layering means here

Layering puts **part of one clip on top of another**, writing the result as a new
track. The base clip keeps running on every bone the layer doesn't drive.

* `--anim` is the **base** — copied whole.
* `--layer` is the **overlay**.
* `--bones` picks which bones the overlay is allowed to drive.

Example — a talking idle built from `idl` (breathing, shifting weight) and `yap` (jaw
motion), without re-animating the body:

```
base  idl   ->  whole body, still moving
layer yap   ->  only bone0007 + bone0009 (the jaw)
result tlk  ->  idle body + talking jaw
```

## The command

```bash
xi anim import rom9/25/40.dat --anim idl --add tlk --layer yap.gltf --bones bone0007,bone0009 --add-schedule --blend 12
```

| Flag | Meaning |
|---|---|
| `--anim idl` | The **base** clip, copied |
| `--add tlk` | The **new** track being written |
| `--layer yap.gltf` | The **overlay** clip |
| `--bones` | Which bones the overlay drives |
| `--add-schedule` | Also wrap it in a routine so a cutscene can play it |
| `--blend 12` | Crossfade in and out, in frames |

## Layer everything the overlay animates

```bash
xi anim import rom9/25/40 --anim idl --add tlk --layer yap.gltf
```

Omit `--bones` and every bone the layer animates gets used.

## Layer over part of the clip

```bash
xi anim import rom9/25/40 --anim idl --add tlk --layer yap.gltf --frames 0-35 --bones bone0007,bone0009
```

Omit `--frames` and it covers the whole base clip.

## Layer vs `--static-base`

| You want | Use |
|---|---|
| Base keeps moving, overlay drives some bones | **Layer mode** (this page) |
| Body completely still, only your bones move | A full import with `--static-base` |

## Finding the bone numbers

Export the clip and open it in Blender — bones are named `bone0000`, `bone0001` and
so on. Find the ones you care about there, then pass those exact names.

```bash
xi anim export rom9/25/40 --anim idl --mesh
```

`--mesh` dresses the rig in a body so you can tell which bone is the jaw.

## Next

* [What Is a Schedule?](Anim-What-Is-a-Schedule)
* [Edit a Schedule](Anim-Schedule-Edit) — tune the blend after the fact
