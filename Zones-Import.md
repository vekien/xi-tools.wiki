# Zones: Import a Zone

Write an edited GLB back into a zone DAT — moved, rotated, scaled or deleted
placements, plus merged geometry.

```bash
xi zone import ROM/1/41
xi zone import ROM/1/41 edited.glb
```

With no model it uses the newest `.glb` in that zone's export folder.

## GLB only

FBX is rejected. If you work in Cinema 4D:

```
C4D  --(FBX)-->  Blender  --(GLB)-->  xi zone import
```

Blender's GLB gives a clean identity axis frame. C4D's direct glTF export bakes a 90°
frame and an odd scale. The importer auto-calibrates for placements, but the Blender
path is the verified one for mesh-merge.

## The one rule that matters

**A placement only imports if its node is a descendant of `ffxi_root_correction`.**

Nodes left at the scene root are skipped, with a yellow warning. Drag them back into
the group.

## Options

| Flag | Effect |
|---|---|
| *(none)* | Placement transforms **and** automatic mesh-merge |
| `--prune` | Delete placements whose node is missing from the GLB |
| `--rebuild` | Patch vertices in place |
| `--placement MESH` | Append a new instance of an existing mesh |
| `--add-collision OBJ` | Append collision blockers — see [Collision mesh](Zones-Collision) |

## Only what you changed gets written

Records you didn't touch stay byte-identical to the pristine backup. That's deliberate,
and it protects **mirrored** (negative-scale) objects: a DCC drops the reflection from
the node and bakes it into geometry, so a blind overwrite would flip the object to the
wrong side.

Moved more than 0.5, rescaled, or non-mirror-rotated counts as changed.

## Stacking rules are not uniform

| What you run | Starts from |
|---|---|
| GLB import (placements, mesh-merge, `--prune`, `--rebuild`, `--placement`) | Always `<dat>.base` — recomputed from pristine, never stacked |
| `--add-collision` alone | The **current** DAT — re-running appends again |
| Both together | GLB first, then collision — so one-shot works |

That last row is why you combine them rather than running the GLB import after a
collision edit: it would reset from `.base` and wipe the collision.

## Output

```
Placements: 12 of 1834 updated
```

Plus `deleted` / `added` / `Rebuilt` / `Mesh-merged` counts when those apply.

## Start over

```bash
xi zone reset ROM/1/41
```

## Next

* [Apply editor changes](Zones-Editor-Changes) — the GUI route
* [Add a prop to a zone](Objects-Add-a-Prop)
* [Reset or delete a zone](Zones-Reset-and-Delete)
