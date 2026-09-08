# Anim: Import an Animation

Push a glTF back into a DAT — replacing a track, or adding a new one.

## Replace an existing track

```bash
xi anim import rom9/25/40 idl
```

Finds the clip you exported for that DAT automatically.

## Add a new track

```bash
xi anim import rom9/25/40 tlk yap.gltf
xi anim import rom9/25/40 --add tlk yap.gltf     # same thing
```

A bare glTF name is looked up inside the DAT's export folder, so the file doesn't
need to be in your working directory.

## Only some bones should move

```bash
xi anim import rom9/25/40 tlk yap.gltf --static-base
```

Holds every bone your glTF doesn't drive perfectly still. Without this, the base
clip's own motion — an idle bob, usually — leaks through and everything looks bouncy.

## Keep an imported mesh

```bash
xi anim import rom9/25/40 idl --no-base
```

By default import restores the `.base` DAT first, which would throw away a mesh you
just imported. `--no-base` keeps it.

## Smoother interpolation

```bash
xi anim import rom9/25/40 idl --fps 30
```

Denser keyframes. Costs file size.

## Import and make it playable in one step

```bash
xi anim import rom9/25/40 tlk yap.gltf --static-base --add-schedule --blend 12
```

A freshly imported clip **plays nothing on its own** — a cutscene can only fire
scheduled routines. `--add-schedule` wraps it. See
[What Is a Schedule?](Anim-What-Is-a-Schedule).

## Full round trip with a mesh

```bash
xi mesh import rom9/25/40                    # restores baseline, writes the mesh
xi anim import rom9/25/40 idl --no-base      # writes the animation, keeps the mesh
xi anim export rom9/25/40 --anim idl         # re-export to confirm
```

Order matters. Mesh first, then animation with `--no-base`.

## Gotchas

**Animate with bone ROTATIONS.** Translating or scaling bones in Blender is ignored on
import — translation and scale come from the template, because they're rig structure.

**Bouncy motion on bones you didn't touch** means you want `--static-base`.

**Wrong-looking monster** usually means a partial clip was full-imported. Use
[layer mode](Anim-Layered-Blend) instead.

## Next

* [Layered Blend Animation](Anim-Layered-Blend)
* [Add a Schedule](Anim-Schedule-Add)
