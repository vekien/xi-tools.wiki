# Anim: Import a Layered Blend Animation

## What layering means here

Take one clip and put **part of another clip on top of it**.

Say you want a talking idle. You already have `idl` (the character breathing and
shifting weight) and `yap` (a jaw flapping). You don't want to re-animate the whole
body — you want the idle to keep running everywhere except the jaw.

So: `idl` is the **base**, `yap` is the **layer**, and `--bones` picks which bones the
layer is allowed to drive. Everything else keeps the base's live motion.

```
base  idl   →  whole body, still moving
layer yap   →  only bone0007 + bone0009 (the jaw)
result tlk  →  idle body + talking jaw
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
