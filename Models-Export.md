# Models: Export a Model

Get a model out of a DAT and into Blender or Cinema 4D.

```bash
xi mesh export ROM/7/97
```

Writes to `exports/mesh/rom/7/97/`:

| File | What |
|---|---|
| `97.glb` | Geometry + skeleton + textures, one file |
| `*.png` | Each texture, decoded for editing |
| `97.json` | Sidecar — sections, LOD count, pose |

## For Cinema 4D, add FBX

```bash
xi mesh export ROM/7/97 --fbx
```

C4D's glTF importer silently drops materials. FBX carries them. Blender is fine with
the GLB.

## Paint the two sides differently

FFXI mirrors most models down the middle — both halves share one set of UVs, so
painting a scar on the left cheek puts one on the right too.

```bash
xi mesh export ROM/351/102 --split-tex --fbx
```

`--split-tex` doubles each texture into a stacked 2-up atlas (256x256 becomes
256x512; top half is the non-mirror side, bottom is the mirror side) and remaps the
UVs so each half samples its own copy. One texture, no overlapping UVs, and you can
repaint each side independently.

## Pick a different LOD

```bash
xi mesh export ROM/7/97 --lod 1
```

Entity DATs carry several mesh sections — progressively lower detail. LOD 0 is the
highest and the default. `lod_count` in the sidecar JSON says how many exist.

Merging LODs superimposes geometry, which is why only one is exported.

## Pose it like the game

```bash
xi mesh export ROM/5/3 --anim idl --frame 0
```

The bind pose is the neutral rest pose, which often looks nothing like how the model
appears in game. `--anim` bakes it into an animation pose instead. The rig still
animates afterwards.

## Fix washed-out textures

FFXI stores alpha at half scale, so a raw PNG reads as ~50% transparent in Blender.
The exporter doubles it by default. To override:

```bash
xi mesh export ROM/7/97 --alpha-scale 1.0     # raw FFXI alpha
xi mesh export ROM/7/97 --alpha-scale 3.0     # force more opacity
```

## Just the metadata

```bash
xi mesh json ROM/7/97
xi mesh json ROM/7/97 --output mesh.json
```

Mesh section info as JSON, without extracting anything.

## Notes

* No animation tracks are written here — this is the static mesh path. For editable
  animation use [Export an Animation](Anim-Export).
* Bones come out named `bone0000`, `bone0001`, ... under an `ffxi_root_correction`
  node that flips the model right-side-up. **Keep those names** — import matches by
  name.

## Next

* [Import a Custom Model](Models-Import)
* [Custom Mesh End-to-End](Models-Custom-Mesh-End-to-End)
